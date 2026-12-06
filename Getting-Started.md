![Archway](https://archwayportal.com/images/Archway_Logo_v3_Banner_White_On_Black.svg)

# Getting started

Welcome to Archway. This guide takes you from nothing to a working storefront that sells **your** product
subscriptions to **your** customers, with the payments going straight into your own Stripe account.

> ### 👉 [https://adaptableapps.live.us.app.archwayportal.com](https://adaptableapps.live.us.app.archwayportal.com)
>
> Start here. This is where you create your account and subscribe to Archway.

**The steps at a glance:**

1. [Create your account](#step-1---create-your-account)
2. [Subscribe to Archway](#step-2---subscribe-to-archway)
3. [Create your Subscription Store](#step-3---create-your-subscription-store) - your company's own space, with its own address
4. [Connect your Stripe account](#step-4---connect-your-stripe-account)
5. [Publish your products and prices](#step-5---publish-your-products-and-prices)
6. [Try your store as a customer, then go live](#step-6---try-your-store-as-a-customer-then-go-live)
7. [Optional extras](#step-7---optional-extras) - sign-in options, a second administrator, connecting your own
   software

Allow about **30-45 minutes** for steps 1-6. You can stop after any step and pick up where you left off.

---

## Before you start

**You will need:**

- A modern browser - Chrome, Edge, Safari or Firefox, kept up to date.
- An email address you can receive mail at.
- A card to pay for your Archway subscription.
- A **[Stripe](https://stripe.com) account** for your company, **activated for live payments** - that is, with
  your business details and the bank account your customers' payments should be paid out to. Stripe walks you
  through this when you activate the account. You can set Archway up with Stripe's **test** keys first and
  switch to live ones when you are ready (step 6).

---

## Step 1 - Create your account

1. Open the Archway address above. The first thing you are asked for is your **region** - choose the one your
   company is based in.

   <!-- SCREENSHOT NEEDED: images/getting-started/01-region-select.png - the region selection page, before any account exists. -->

   > **About the list.** The regions on offer are the ones where our payment provider supports business bank
   > accounts, because that is what decides where a company can actually be *paid*. It governs where
   > **your company** can be based - not where your customers can be. They can be anywhere.
   >
   > If your country is not listed, please [get in touch](#getting-help) - more regions are being added.

2. Choose **Sign Up** and fill in your name, email address, password, time zone and language.

   <!-- SCREENSHOT NEEDED: images/getting-started/02-sign-up.png - the completed sign-up form with example details. -->

3. Sign in with the email address and password you just used.

---

## Step 2 - Subscribe to Archway

Your Archway subscription is what lets you open a storefront of your own.

1. Open the **Plans and Pricing** page. You will see the products on offer with their plans and prices.

   <!-- SCREENSHOT NEEDED: images/getting-started/03-store.png - the Plans and Pricing page showing a product with its plans and prices. -->

2. Choose an **Archway** plan, add it to your **Cart** and check out. You are handed to Stripe's secure payment
   page to pay.

   <!-- SCREENSHOT NEEDED: images/getting-started/04-checkout.png - the cart immediately before checkout. -->

3. After paying you are returned to Archway. Open **My Subscriptions** and check your new subscription is listed
   and active. Keep this page open - the next step starts from it.

   <!-- SCREENSHOT NEEDED: images/getting-started/05-my-subscriptions.png - My Subscriptions listing one active subscription. -->

---

## Step 3 - Create your Subscription Store

A **Subscription Store** is your company inside Archway. It owns your workspaces, your products and your customers - and it gets its own address, which is where your customers will shop.

1. On your **Archway subscription**, choose **Create Subscription Store**.

   The button appears on the **Archway** subscription only - if it seems to be missing, check which subscription
   you are looking at.

   <!-- SCREENSHOT NEEDED: images/getting-started/06-create-subscription-store-button.png - the Archway subscription and its Create Subscription Store button. -->

2. Fill in the details it asks for. One of them is your **subdomain**, and it decides your address:

   > a subdomain of `yourcompany` gives you
   > **`https://yourcompany.live.us.app.archwayportal.com`**

   Choose it carefully - short, lowercase and recognisably yours. It is the address you will give your
   customers, and the name your own software uses to talk to Archway.

   <!-- SCREENSHOT NEEDED: images/getting-started/07-create-subscription-store-dialog.png - the input dialog, filled in, with the subdomain field visible. -->

3. Archway creates the Subscription Store, refreshes the subscription, and gives you a **button to open your new Subscription Store**.
   Click it - that takes you to your own address, and everything from here happens there.

   <!-- SCREENSHOT NEEDED: images/getting-started/08-open-subscription-store.png - the refreshed subscription showing the button that opens the Subscription Store. -->

4. Your new address asks you to **choose a region** first. That is expected - the region is recorded per Subscription Store,
   because your storefront serves your customers from it.

   > **If you briefly see a "maintenance" message while your Subscription Store is being created**, that is expected too.
   > Archway is preparing your Subscription Store's own database. It clears itself within moments - there is nothing to do
   > but wait.

5. **Sign in again** at your new address, with the same email address and password. You are the Subscription Store's
   **owner**. Your sign-in does not follow you from one address to another - each Subscription Store is its own storefront,
   which is exactly how your customers will experience yours.

---

## Step 4 - Connect your Stripe account

Archway takes payments through **your** Stripe account, so your customers' money goes straight to you.

Everything you set up as an owner lives in **Subscription Stores**, reachable from the menu once you are signed in at your Subscription Store's address: your payment provider, your products and your prices.

👉 **[Payment providers](https://github.com/AdaptableApps/archway/wiki/Payment-Providers)** - add your Stripe
account for each region you sell into, with its test and live keys. Leave **Live Mode** off for now.

> **This step is what opens your store.** Until a payment provider is linked and active for a region, your
> storefront will not open for visitors in it.

---

## Step 5 - Publish your products and prices

Products and prices live in **Subscription Stores** too.

👉 **[Products](https://github.com/AdaptableApps/archway/wiki/Products)** - create a product, add a price, approve
it, and check it on your **Plans and Pricing** page.

---

## Step 6 - Try your store as a customer, then go live

Before you send customers to your store, buy from it yourself.

1. Sign out.

2. Go to **your own address** - `https://yourcompany.live.us.app.archwayportal.com` - and sign up there with a
   **different email address**, as a plain customer.

3. Buy one of your products. With **Live Mode** still off, use one of Stripe's test cards - no real money moves:

   | Purpose | Card number | Expiry | CVC |
   |---|---|---|---|
   | Payment succeeds | `4242 4242 4242 4242` | any future date | any 3 digits |
   | Payment is declined | `4000 0000 0000 0002` | any future date | any 3 digits |

4. Check the subscription appears under that customer's **My Subscriptions**, and the payment appears in your
   Stripe dashboard's **test** data.

5. **Go live.** Sign back in as the owner and switch your payment provider's **Live Mode** on - see
   **[Go live](https://github.com/AdaptableApps/archway/wiki/Payment-Providers#go-live)**. From now on your store
   takes real payments, paid out to your Stripe account.

Your store is open. Share your address - `https://yourcompany.live.us.app.archwayportal.com` - with your customers.

---

## Step 7 - Optional extras

### Let customers sign in with Google, GitHub and others

👉 **[Authentication providers](https://github.com/AdaptableApps/archway/wiki/Authentication-Providers)** - let
people sign in to your store with another service instead of a password.

### Add a Tenant Admin

The Subscription Store **owner** - you - can hand day-to-day administration to someone else. On your Subscription Store in **Subscription Stores**, choose **Change Admin** and enter the email address the person uses for their Archway account - they
need to have signed up already. They get administrator access to the Subscription Store; ownership stays with you.

### Connect your own software

If your product is software, it can check for itself whether a customer's subscription is active - when they sign
in, when it starts, or a few times a day.

Every **customer account** and every **subscription** in Archway has a **secret key**. Your customer can copy both
at once with **Copy Keys** at the top left of the subscription (or the account's alone with **Copy Key** on their
customer account), and enter them into your software. See the **[API integration guide](https://github.com/AdaptableApps/archway/wiki/API-Integration)** for the details, with examples in
many programming languages and for no-code tools such as Zapier.

---

## Good to know

- **Finding things in long lists.** Sections that can hold many rows - subscriptions, products, customers - have a
  **search button beside the expander arrow**. Type a few letters and press **Enter**; clearing the box brings the
  full list back. A section shows up to **100** entries, so on a long list search is the way to reach the rest.
- **Lists keep the order you set.** Rows that have an order of their own - a product's plans, prices and features -
  are listed in that order, not the order they were added in.
- **Help.** Where a screen has a help page, a **?** button at the top right opens it in a new tab. On a subscription
  it opens the help for that subscription's product.
- **Cancelling takes up to an hour to take effect.** A subscription shows as cancelled straight away, but what it
  paid for can keep working for up to an hour.
- **Error messages are deliberately brief.** If something goes wrong you will usually see *"Something went wrong.
  Please try again."* rather than technical detail - that belongs in our logs, not on your screen. If it keeps
  happening, [get in touch](#getting-help) and tell us the time you saw it.
- **On a phone or tablet** - Archway works in any modern mobile browser too.

---

## Getting help

Email **[support@archwayportal.com](mailto:support@archwayportal.com)**. A couple of sentences is fine.

**To help us help you quickly, include:**

1. **What you did** - the steps, in order.
2. **What happened**, and **what you expected** instead.
3. **When** it happened, with your time zone - "about 14:35, SAST" is enough. This is the most important line,
   because the time is how we find the details in our logs.
4. **A screenshot**, if the problem is something you can see.
5. **Your browser and device** - "Chrome on Windows", "Safari on iPhone".

**Never include your password or your Stripe secret keys.** We will never need either of them to look into
something.
