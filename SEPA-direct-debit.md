## What is it?

SEPA stands for [Single Euro Payments Area](https://www.ecb.europa.eu/paym/integration/retail/sepa/html/index.en.html), which is a European Union system enabling Euro payments to be made more easily within EU countries and participating third countries.

## How do we use it?

We allow users in the EU to pay for recurring contributions with a SEPA direct debit. Users provide their account holder name, IBAN, and basic address details, and we use these to set up a recurring payment mandate with Stripe. As these details are not sensitive in the same way as credit or debit card details we handle the values directly and validate them against [our schema](https://github.com/guardian/support-frontend/blob/main/support-frontend/assets/helpers/redux/checkout/payment/sepa/state.ts).

## Specific concerns

- We do not currently accept SEPA payments for subscription products