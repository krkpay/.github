<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="krkpay-lockup-on-dark.svg">
    <img alt="KRKPay" src="krkpay-lockup-on-light.svg" height="40">
  </picture>
</p>

Payment infrastructure for marketplaces.

A marketplace payment usually has more than two parties: the customer who pays, the platform that runs the marketplace, and the sellers or service providers who are owed a share. KRKPay gives the platform one API for that whole flow: card payments, saved cards, holds, and split payouts to every party in the transaction.

> **The sandbox is open.** Live payments aren't available yet. The [docs](https://krkpay.xyz/docs/intro) say plainly what is built and what is still a plan.

### What works in the sandbox today

- **Checkouts** that send the customer to a hosted checkout page and back to your app or site. In the sandbox, that page is a test page where you choose the outcome.
- **Payment status:** a signed webhook each time a payment's status changes, a feed of every change to catch up from, a lookup by `order_id`, and a list for reconciliation.
- **Test cards** for each outcome: an approval, specific declines, a 3-D Secure step, and an approval that arrives after the customer is back.
- **A dashboard** where your team creates sandbox keys, sets the webhook endpoint and sees payments and webhook deliveries.

Saved cards, holds, split payouts and refunds are specified in the docs and marked as planned.

### Start building

- [Getting access](https://krkpay.xyz/docs/getting-access): how a company gets into the sandbox
- [Quickstart](https://krkpay.xyz/docs/quickstart): one checkout from start to finish
- [Testing in the sandbox](https://krkpay.xyz/docs/testing-in-the-sandbox): the test cards, one per outcome
- [OpenAPI spec](https://krkpay.xyz/docs/openapi): the built endpoints and the webhook, machine-readable
- [API changelog](https://krkpay.xyz/docs/changelog): every change to the API, newest first

### How KRKPay is built

- **Card data never touches KRKPay.** Customers enter cards on the payment processor's own page.
- **A redirect is never proof of payment.** Your server learns the outcome from a verified webhook, or by reading the payment from the API.
- **Amounts are exact.** Decimal strings such as `"45.50"`, never floating point, in GEL, USD or EUR.
- **Retries are safe.** An `Idempotency-Key` makes a retried checkout return the first one instead of starting another.

### Contact

Sandbox access and questions: [hello@krkpay.xyz](mailto:hello@krkpay.xyz) · Data requests: [privacy@krkpay.xyz](mailto:privacy@krkpay.xyz) · [Sandbox terms](https://krkpay.xyz/legal/sandbox-terms) · [Privacy notice](https://krkpay.xyz/legal/privacy)

KRKPay is founded and built in Georgia. [krkpay.xyz](https://krkpay.xyz)
