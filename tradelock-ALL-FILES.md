# جميع ملفات مشروع TradeLock Backend — انسخ كل قسم إلى الملف المطابق له

أنشئ هذا الهيكل من المجلدات على جهازك أولاً:

```
tradelock-backend/
├── netlify.toml
├── package.json
├── supabase-schema.sql
├── README.md
├── frontend-changes.md
└── netlify/
    └── functions/
        ├── stripe-webhook.js
        └── check-subscription.js
```

ثم انسخ كل قسم أدناه إلى الملف المطابق لاسمه.

---

## 📄 الملف: `netlify.toml`

```toml
[build]
  functions = "netlify/functions"
  publish = "."

[functions."stripe-webhook"]
  # Stripe needs the raw, unparsed body to verify the signature
  node_bundler = "esbuild"
```

---

## 📄 الملف: `package.json`

```json
{
  "name": "tradelock-backend",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "stripe": "^16.0.0",
    "@supabase/supabase-js": "^2.45.0"
  }
}
```

---

## 📄 الملف: `supabase-schema.sql`

```sql
-- Run this once in the Supabase SQL editor (Project > SQL Editor > New query)

create table if not exists subscribers (
  id uuid primary key default gen_random_uuid(),
  email text unique not null,
  stripe_customer_id text,
  stripe_subscription_id text,
  status text not null default 'inactive',   -- 'inactive' | 'active' | 'canceled'
  updated_at timestamptz not null default now()
);

-- Lets the webhook (using the service_role key) write freely.
-- Lets the public check-subscription endpoint read via the anon key is NOT needed,
-- since we do that read server-side too (see check-subscription.js) — table stays private.
alter table subscribers enable row level security;
```

---

## 📄 الملف: `netlify/functions/stripe-webhook.js`

```js
// netlify/functions/stripe-webhook.js
//
// Receives Stripe webhook events. Verifies the signature using your
// webhook signing secret (STRIPE_WEBHOOK_SECRET), so a forged request
// from someone who is NOT Stripe will be rejected here — this is the
// piece that makes activation trustworthy instead of a fake button.
//
// Set these in Netlify: Site settings > Environment variables
//   STRIPE_SECRET_KEY       (starts with sk_live_ / sk_test_)
//   STRIPE_WEBHOOK_SECRET   (starts with whsec_, from Stripe Dashboard > Webhooks)
//   SUPABASE_URL
//   SUPABASE_SERVICE_ROLE_KEY   (service role, NOT the anon/public key)

const Stripe = require('stripe');
const { createClient } = require('@supabase/supabase-js');

const stripe = Stripe(process.env.STRIPE_SECRET_KEY);
const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_SERVICE_ROLE_KEY
);

exports.handler = async (event) => {
  const sig = event.headers['stripe-signature'];
  let stripeEvent;

  try {
    // event.body must be the RAW request body (Netlify gives this to us
    // un-parsed as long as we don't JSON.parse it ourselves first).
    stripeEvent = stripe.webhooks.constructEvent(
      event.body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET
    );
  } catch (err) {
    console.error('Webhook signature verification failed:', err.message);
    return { statusCode: 400, body: `Webhook Error: ${err.message}` };
  }

  try {
    switch (stripeEvent.type) {
      case 'checkout.session.completed': {
        const session = stripeEvent.data.object;
        const email = session.customer_details?.email;
        if (!email) break;

        await supabase.from('subscribers').upsert(
          {
            email: email.toLowerCase(),
            stripe_customer_id: session.customer,
            stripe_subscription_id: session.subscription || null,
            status: 'active',
            updated_at: new Date().toISOString(),
          },
          { onConflict: 'email' }
        );
        break;
      }

      // Keep status in sync if the subscription later lapses or is canceled
      case 'customer.subscription.deleted':
      case 'customer.subscription.updated': {
        const sub = stripeEvent.data.object;
        const customer = await stripe.customers.retrieve(sub.customer);
        const email = customer.email;
        if (!email) break;

        const status = sub.status === 'active' || sub.status === 'trialing'
          ? 'active'
          : 'canceled';

        await supabase.from('subscribers').upsert(
          {
            email: email.toLowerCase(),
            stripe_customer_id: sub.customer,
            stripe_subscription_id: sub.id,
            status,
            updated_at: new Date().toISOString(),
          },
          { onConflict: 'email' }
        );
        break;
      }

      default:
        // Ignore other event types
        break;
    }

    return { statusCode: 200, body: JSON.stringify({ received: true }) };
  } catch (err) {
    console.error('Error handling webhook event:', err);
    // Return 500 so Stripe retries the event
    return { statusCode: 500, body: 'Internal error' };
  }
};
```

---

## 📄 الملف: `netlify/functions/check-subscription.js`

```js
// netlify/functions/check-subscription.js
//
// Frontend calls: GET /.netlify/functions/check-subscription?email=user@example.com
// Returns: { status: "active" | "inactive" | "canceled" }
//
// This is the ONLY source of truth the frontend should trust for
// subscription state — never a locally-stored flag the user can flip.

const { createClient } = require('@supabase/supabase-js');

const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_SERVICE_ROLE_KEY
);

exports.handler = async (event) => {
  const email = (event.queryStringParameters?.email || '').trim().toLowerCase();

  if (!email) {
    return { statusCode: 400, body: JSON.stringify({ error: 'email is required' }) };
  }

  const { data, error } = await supabase
    .from('subscribers')
    .select('status')
    .eq('email', email)
    .maybeSingle();

  if (error) {
    console.error(error);
    return { statusCode: 500, body: JSON.stringify({ error: 'lookup failed' }) };
  }

  return {
    statusCode: 200,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ status: data?.status || 'inactive' }),
  };
};
```

---

## 📄 الملف: `frontend-changes.md`

```md
# Frontend changes to tradelock.html

## 1. Collect the user's email before checkout (needed to match them to the webhook)

If you don't already ask for an email in the account/profile section, add a
small prompt before opening Stripe — the webhook identifies people by email,
so the same email must be used at checkout.

## 2. Replace the payment functions

Find this block near the bottom of your `<script>` (around where
`openStripeCheckout` / `activateSubscription` are defined) and replace it
with:

```js
const CHECK_SUB_ENDPOINT = 'https://YOUR-SITE.netlify.app/.netlify/functions/check-subscription';

function getUserEmail(){
  return (store.account && store.account.email || '').trim();
}

function openStripeCheckout(){
  const email = getUserEmail();
  if(!email){
    alert(t('please_add_email') || 'Please add your email in Account first, so we can confirm your payment.');
    document.querySelector('[data-page="account"]').click();
    return;
  }
  // Prefill email on Stripe's checkout page + tie the session to this user.
  const url = new URL(STRIPE_LINK);
  url.searchParams.set('prefilled_email', email);
  window.open(url.toString(), '_blank', 'noopener');

  // Start polling — most people complete checkout and tab back within a minute or two.
  pollSubscriptionStatus();
}

async function checkSubscriptionStatus(){
  const email = getUserEmail();
  if(!email) return 'inactive';
  try{
    const res = await fetch(`${CHECK_SUB_ENDPOINT}?email=${encodeURIComponent(email)}`);
    const data = await res.json();
    return data.status || 'inactive';
  }catch(err){
    console.error('Subscription check failed', err);
    return null; // network error — don't downgrade the user on a blip
  }
}

let pollHandle = null;
function pollSubscriptionStatus(){
  if(pollHandle) return;
  let attempts = 0;
  pollHandle = setInterval(async () => {
    attempts++;
    const status = await checkSubscriptionStatus();
    if(status === 'active'){
      store.subscribed = true;
      saveState();
      updatePaywall();
      render();
      clearInterval(pollHandle);
      pollHandle = null;
    }
    if(attempts >= 40){ // ~ a few minutes, then give up quietly
      clearInterval(pollHandle);
      pollHandle = null;
    }
  }, 4000);
}

// Re-check on load and whenever the tab regains focus, in case the webhook
// landed while the user was away (or they paid on another device).
async function refreshSubscriptionFromServer(){
  const status = await checkSubscriptionStatus();
  if(status === 'active' && !store.subscribed){
    store.subscribed = true;
    saveState();
    updatePaywall();
    render();
  } else if(status === 'canceled' && store.subscribed){
    store.subscribed = false;
    saveState();
    updatePaywall();
    render();
  }
}
document.addEventListener('visibilitychange', () => {
  if(document.visibilityState === 'visible') refreshSubscriptionFromServer();
});
refreshSubscriptionFromServer();
```

## 3. Remove the manual "I paid" buttons

Delete (or hide) `confirmPaidBtn` / `confirmPaidBtn2` and their old
`activateSubscription` click handlers — those are exactly the "fake it by
clicking a button" path you're trying to close. In their place, show a
"Waiting for payment confirmation…" spinner while `pollSubscriptionStatus()`
is running, driven by `store.subscribed` as before.

## 4. Cancel button

Your existing `cancelBtn` handler just flips a local flag — for a truly
correct cancel flow, point users to the Stripe customer portal instead
(Stripe Dashboard > Settings > Customer portal, get a portal link) so
Stripe stays the source of truth in both directions.
```

---

## 📄 الملف: `README.md`

```md
# TradeLock — Real Stripe Subscription Activation

## Setup steps

1. **Deploy this folder to Netlify**
   - Push to a GitHub repo, connect it in Netlify, or run `netlify deploy` from the CLI.

2. **Create a Supabase project** (free tier is fine)
   - Run `supabase-schema.sql` in the SQL editor to create the `subscribers` table.
   - Copy your Project URL and the **service_role** key (Settings > API) — keep this secret, never put it in frontend code.

3. **Set environment variables in Netlify** (Site settings > Environment variables)
   - `STRIPE_SECRET_KEY`
   - `STRIPE_WEBHOOK_SECRET` (see step 4)
   - `SUPABASE_URL`
   - `SUPABASE_SERVICE_ROLE_KEY`

4. **Register the webhook in Stripe**
   - Stripe Dashboard > Developers > Webhooks > Add endpoint
   - URL: `https://YOUR-SITE.netlify.app/.netlify/functions/stripe-webhook`
   - Events to send: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`
   - Copy the signing secret (`whsec_...`) into `STRIPE_WEBHOOK_SECRET`.

5. **Update your Payment Link**
   - In your Payment Link settings, turn on "Collect customer email" (should already be on by default).
   - Optionally set a redirect URL back to your app after payment.

6. **Update tradelock.html**
   - Follow `frontend-changes.md` — set `CHECK_SUB_ENDPOINT` to your real Netlify URL, and wire in the polling/refresh logic in place of the manual "confirm paid" buttons.

## How it becomes trustworthy

- The webhook only accepts events signed with your Stripe webhook secret — nobody can fake a `checkout.session.completed` call without that secret, which never leaves your server.
- The frontend never sets `subscribed = true` itself anymore; it only reflects whatever `check-subscription` reports, and that in turn only reflects what the verified webhook wrote to the database.
```
