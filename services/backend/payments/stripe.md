---
description: Sell your products through Stripe's checkout page in web and desktop builds, from the test mode to live payments.
---

# Stripe

Players pay on Stripe's page in their browser, with cards, Apple Pay, Google Pay, PayPal and whatever else your Stripe account has switched on. Use it for web and desktop builds. Steam, iOS and Android require their own payments.

## Set it up

1. Sign up at [stripe.com](https://stripe.com). A new account starts in test mode.
2. In Stripe, open **Developers → API keys** and copy the **Secret key** (`sk_test_…`).
3. On the dashboard, open **In-game purchases**, choose the scope you test in and click **Stripe**.
4. Paste the key into **Secret key**, tick **On** and press **Save**. This also creates the webhook in your Stripe account.
5. Press **Test settings**. It says whether the key works, and whether it is in test or live mode.
6. On the **Products** tab, tick Stripe under **Sold through** for each product.

You don't create products in Stripe. The page charges the prices of [your products](products.md).

## Buy

Use the [`Buy` method](README.md#buy) from the Payments page with the store `"stripe"`.

## Test it

1. Buy a product in your game. Stripe's page opens.
2. Pay with the card `4242 4242 4242 4242`, any date in the future and any CVC. Stripe has [more test cards](https://docs.stripe.com/testing).
3. The player is sent to a page that says to return to the game, and the order is `granted` a few seconds later.
4. To try a refund, open the payment under **Payments** in Stripe and press **Refund**.

## Go live

Activate your Stripe account, then save the live key (`sk_live_…`) in the `production` scope the same way.

## Good to know

* **Let Stripe handle taxes.** With **Stripe as merchant of record**, Stripe sells to the player for you and takes care of sales tax and VAT, for an extra 3.5% of each payment. Stripe decides which products qualify.
* **Your own page after the payment:** enter its address in **Return page**.
* **To charge a price you made in Stripe,** enter its id (`price_…`) in the product.

## Next

* [Orders & refunds](orders.md): what happens on a refund or a chargeback.
* [Product settings](products.md): prices in several currencies.
