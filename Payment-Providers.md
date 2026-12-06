![Archway](https://archwayportal.com/images/Archway_Logo_v3_Banner_White_On_Black.svg)

# Payment providers

Archway takes payments through **your own** payment provider account, so your customers' money goes straight to
you. Your Subscription Store's **Payment Providers** section is where you connect it.

- **Stripe** - most regions. The steps below use Stripe.
- **Paystack** - for stores in Nigeria, Ghana, Kenya and South Africa. See [Paystack](#paystack) for what is
  different.

This is part of the [Getting started guide](https://github.com/AdaptableApps/archway/wiki/Getting-Started) - step 4,
and the go-live part of step 6.

---

## Add a payment provider

Everything you set up as an owner lives in **Subscription Stores**, reachable from the menu once you are signed in at
your Subscription Store's address.

1. In **Subscription Stores**, open your Subscription Store and add a **Payment Provider**.

2. Choose the **region** it serves. You add the provider **once per region** - if you sell into two regions,
   that is two entries, each with its own keys. Adding the same provider twice for the same region is refused on
   purpose.

3. Enter your Stripe keys. There are two sets - **test** keys for trying things out and **live** keys for real
   payments - and each set has two values:

   | Field in Archway | What to enter | Where to find it in Stripe |
   |---|---|---|
   | **Sandbox Payment Provider Account Key** | Your Stripe **account ID** - starts with `acct_` | Dashboard → **Settings** → **Business** → *Account details* |
   | **Sandbox Payment Provider Private Api Key** | Your **test** secret key - starts with `sk_test_` | Dashboard → **Developers** → **API keys**, with test mode on |
   | **Live Payment Provider Account Key** | Your Stripe **account ID** - starts with `acct_` | as above |
   | **Live Payment Provider Private Api Key** | Your **live** secret key - starts with `sk_live_` | Dashboard → **Developers** → **API keys**, with test mode off |

   The keys are hidden on screen once entered, to keep them safe.

4. Leave **Live Mode** switched **off** for now. While it is off, Archway uses your test keys and no real money
   moves - see [Go live](#go-live) below for when to switch it on.

   <!-- SCREENSHOT NEEDED: images/getting-started/09-payment-provider.png - the Tenant Payment Provider screen, with the key values blurred. -->

> **This is what opens your store.** Until a payment provider is linked and active for a region, your
> storefront will not open for visitors in it - there would be no way to take their money. If your store will
> not open for a signed-out visitor, come back here first.

**Treat the secret keys like passwords.** Never send them by email or paste them anywhere other than these fields.
If you think one has been exposed, roll it in your Stripe dashboard and enter the new one here.

---

## Go live

Once you have [tried your store as a customer](https://github.com/AdaptableApps/archway/wiki/Getting-Started#step-6---try-your-store-as-a-customer-then-go-live)
with Live Mode off:

1. Sign in as the owner and open your Payment Provider in **Subscription Stores**.
2. Make sure the **live** keys are entered.
3. Switch **Live Mode** on. From now on your store takes real payments, paid out to your Stripe account.

> **Tip:** after switching Live Mode on, a single small real purchase - refunded afterwards from your Stripe
> dashboard - is a good final check that everything is connected.

---

## Paystack

You add Paystack the same way as Stripe - once per region, in **Subscription Stores** - with these keys instead. Find
them in your Paystack dashboard under **Settings** → **API Keys & Webhooks**:

| Field in Archway | What to enter |
|---|---|
| **Sandbox Payment Provider Account Key** | Your **test** public key - starts with `pk_test_` |
| **Sandbox Payment Provider Private Api Key** | Your **test** secret key - starts with `sk_test_` |
| **Live Payment Provider Account Key** | Your **live** public key - starts with `pk_live_` |
| **Live Payment Provider Private Api Key** | Your **live** secret key - starts with `sk_live_` |

Archway refuses a test key while **Live Mode** is on, and a live key while it is off, so a mix-up cannot take real
money by accident.

**Currency:** your Paystack account can only charge in its own currency (a South African account charges ZAR). If
a price is in a currency your account does not support, Archway shows Paystack's message when you try to sell it.

### How Paystack differs for you and your customers

- **Your customers manage their subscriptions in Archway, not Paystack.** Cancelling and changing the card both
  happen in your store. Paystack's own subscription emails are switched off, because they include a link that would
  let a customer cancel on Paystack's side without your store knowing. Archway sends its own messages instead.
- **Each subscription has its own plan in Paystack.** Paystack allows a customer only one active subscription per
  plan, so Archway creates a plan for every purchase. It is named after the product with a reference in brackets,
  for example *Photoshop (1 Device) (2b3841a2-...)*, and its description is the plan and price variant (for example
  *Standard (1 Device)*), so you can still group your sales.
- **Changing the card costs the customer nothing.** Paystack saves a new card by charging 1.00 in your currency,
  which Archway refunds straight away. Your customer may see the charge and its refund on their statement. Behind
  the scenes the old Paystack subscription is stopped and a new one starts on the new card, with the same next
  payment date - so in Paystack you will see a new subscription code for that customer.

### Reading your Paystack dashboard

Paystack shows a subscription's status as a **coloured dot only** - there is no text in the list or on the plan
page. Hover over the dot for a tooltip, or open the subscription to see the status in words.

| Dot | Status | What it means |
|---|---|---|
| Green | **Active** | The subscription renews and will be charged on its next payment date. |
| Orange | **Non-Renewing** | The subscription has been cancelled. It stays usable until the end of the period already paid for, and will **not** be charged again. |

An orange subscription also has **no next charge date** - that is the quickest way to spot one. Plans that show two
subscriptions for the same customer are usually one cancelled (orange) and one active (green) - for example after a
card change.

> **Archway is the place to check a subscription's status.** It shows the status in words, for example
> *Cancelled - ends at the end of the paid period*. Use your Paystack dashboard for payments, refunds and payouts.

**Never include your Paystack secret keys** in a message to us - we will never need them.

---

## Getting help

See [Getting help](https://github.com/AdaptableApps/archway/wiki/Getting-Started#getting-help) in the Getting
started guide. **Never include your Stripe secret keys** in a message to us - we will never need them.
