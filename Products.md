![Archway](https://archwayportal.com/images/Archway_Logo_v3_Banner_White_On_Black.svg)

# Products

Your products are what your customers buy. They live in your tenancy's **Available Products** section in
**Tenant Center** - and products you have taken off sale move to **Unavailable Products**.

This is part of the [Getting started guide](https://github.com/AdaptableApps/archway/wiki/Getting-Started) - step 5.

---

## Publish a product and its price

1. Create a **product** - name, description and image.

   <!-- SCREENSHOT NEEDED: images/getting-started/10-create-product.png - the Product form filled in with an example product. -->

2. Add a **price** to it: the amount, the currency and how often it recurs.

   <!-- SCREENSHOT NEEDED: images/getting-started/11-create-price.png - the Product Price form filled in. -->

3. **Approve** the price. A price is not offered for sale until it has been approved - so a half-finished price
   is never visible to a customer.

   <!-- SCREENSHOT NEEDED: images/getting-started/12-approve-price.png - the approval step, or the price showing as approved. -->

4. Open the **Plans and Pricing** page at your tenancy's address and check your product and price appear exactly as you intended -
   especially the amount, the currency and the decimal point.

---

## What a product holds

Open a product to see its own sections:

- **Plans** - available and unavailable.
- **Prices** - available and unavailable.
- **Features** - available and unavailable. Each feature has its own **Feature Properties**, and each feature
  property its **Plan Feature Properties**.
- **Purchased Subscription Plans** - the subscriptions your customers have bought.

<!-- TODO: how to set up plans, features, feature properties and plan feature properties. -->

---

## Help for your customers

Give the product a **Help Url** - its documentation or wiki. Your customers then get a **?** button on their
subscription to it, which opens that page in a new tab. Leave it empty and there is no button.

---

## Identifiers for your own software

If your software checks subscriptions through the
[API](https://github.com/AdaptableApps/archway/wiki/API-Integration), it needs the product's and the plan's
identifiers. Open the product, or the plan, and choose **Copy Identifier** from the **⋮** menu at the top right.

---

## Getting help

See [Getting help](https://github.com/AdaptableApps/archway/wiki/Getting-Started#getting-help) in the Getting
started guide.
