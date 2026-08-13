# Chalk — AI quoting for trades

A real Next.js app: dictate a job, get an AI-priced work order, save it to
job history, and let customers subscribe through real Stripe checkout.

Two things to be upfront about, since this now handles real money and a
real API key:

1. **You need your own Anthropic API key and your own Stripe account.**
   I can't create those or hold funds for you — they have to be yours.
2. **This is an MVP, not a finished multi-tenant SaaS.** Job history is
   saved in the browser (localStorage), not a shared database, so it's
   personal to whoever's browser is using it. There's no login system yet
   and Stripe isn't wired back to unlock features after payment — see
   "What's not included yet" below before you charge real customers.

## 1. Get your keys

**Anthropic (powers the AI quoting):**
1. Go to https://console.anthropic.com/settings/keys
2. Create a key, copy it.

**Stripe (powers the subscriptions):**
1. Go to https://dashboard.stripe.com and sign up / log in.
2. Go to **Developers → API keys**, copy your **Secret key** (starts with `sk_test_` while testing).
3. Go to **Product catalog → + Add product**. Create three products, each with
   a **recurring monthly price**:
   - Solo — $25/month
   - Crew — $59/month
   - Shop — $149/month
4. Click into each product and copy its **Price ID** (starts with `price_`).

## 2. Configure the app

```bash
cp .env.example .env.local
```

Open `.env.local` and fill in:

```
ANTHROPIC_API_KEY=sk-ant-...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PRICE_SOLO=price_...
STRIPE_PRICE_CREW=price_...
STRIPE_PRICE_SHOP=price_...
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## 3. Run it locally

```bash
npm install
npm run dev
```

Open http://localhost:3000 — dictate a job on the "New quote" screen, and
click through to `/pricing` to test a real Stripe checkout (use Stripe's
test card `4242 4242 4242 4242`, any future expiry, any CVC, while your key
is in test mode).

## 4. Put it on the web

The easiest path is Vercel (made by the creators of Next.js, free to start):

1. Push this folder to a GitHub repo.
2. Go to https://vercel.com, click **Add New → Project**, and import that repo.
3. In the project's **Settings → Environment Variables**, add the same five
   variables from `.env.local` — for `NEXT_PUBLIC_APP_URL`, use the
   `https://your-project.vercel.app` URL Vercel gives you (you can update
   it after the first deploy once you know the URL).
4. Click **Deploy**. You'll get a live URL — that's your app, on the web.
5. Once you're ready for real customers, switch your Stripe key from
   `sk_test_...` to your live `sk_live_...` key and update the Price IDs
   to the live-mode versions.

## What's not included yet (next steps for a real launch)

- **User accounts / login.** Right now anyone who opens the app sees their
  own browser's local history, not a shared team workspace.
- **A real database.** Swap `localStorage` in `app/ChalkApp.jsx` for
  something like Supabase or Postgres so history survives across devices
  and browsers.
- **A Stripe webhook.** Right now checkout succeeds but nothing in the app
  actually "knows" a customer paid. Add a `/api/webhook` route listening
  for `checkout.session.completed` to unlock paid features per account.
- **WhatsApp Business API integration**, if you want the original
  "customer texts, AI replies" flow rather than the in-app dictation box.

None of that is required to get the app live and testable today — it's
what stands between this MVP and something you'd charge strangers for.
