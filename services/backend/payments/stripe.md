# Stripe

Players pay on Stripe's checkout page in their browser: cards, Apple Pay, Google Pay, PayPal and local methods, whatever your Stripe account has on.

| | |
| --- | --- |
| You need | a Stripe account and its secret key |
| Where | web and desktop builds. Not Steam, iOS or Android: those stores require their own payments |
| Per product in Stripe | nothing: your product's own `prices` are charged |
| Refunds and chargebacks | taken back automatically (a chargeback once you lose the dispute) |
| Tested with a real account | yes, in test mode: pay, grant and refund |

## Setting it up

1. Sign up at [stripe.com](https://stripe.com). A new account starts in test mode (a "sandbox").
2. In Stripe, **Developers → API keys**: copy the **Secret key** (`sk_test_...` in test mode, `sk_live_...` once live).
3. On your project's dashboard, **In-game purchases → Stores → Stripe** in your test scope (`staging`): paste the key, tick **On** and save. Saving creates the webhook in your Stripe account for you: there is nothing else to paste.
4. **Test settings** checks the key and says whether it is in test or live mode.
5. Under **Products**, tick Stripe for each product (or give a `price_...` id to charge a price you made in Stripe).

**Restricted keys.** A restricted key (`rk_...`) works too, and can do less if it ever leaks. It needs **Checkout Sessions: Write**, **Webhook Endpoints: Write** and **Balance: Read**. A key without them is refused with `settings_refused`.

**Stripe as merchant of record.** Set **Stripe as merchant of record** to Yes and Stripe sells to the player for you, handling sales tax and VAT worldwide, for an extra 3.5% (Stripe's Managed Payments). Stripe decides which products qualify.

## Testing in the sandbox

1. In your game (or the sample's Store page, started with `-purrScope staging`), buy a product through Stripe: it opens Stripe's page.
2. Pay with the test card `4242 4242 4242 4242`, any future expiry date, any CVC. Stripe lists more test cards (declines, 3-D Secure) on [its testing page](https://docs.stripe.com/testing).
3. The player lands on a page that says "Back to the game" (or on your own **Return page**), and the order turns `granted` within a few seconds.
4. To try a refund: in Stripe, **Payments**, open the payment, **Refund**. The order turns `refunded` and the product is taken back.

## Going live

Activate your Stripe account, then save the live key (`sk_live_...`) in your `production` scope the same way. Test-mode payments never grant in `production`, and live ones are never mixed up with test ones.
