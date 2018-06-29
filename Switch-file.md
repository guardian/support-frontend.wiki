### Note: If you change the name of this page, please update the 24/7 Runbook


This project has a number of feature switches which determine whether a feature should be `On ` or `Off`.

These switches are configured on a per environment basis in the public config files for [PROD](https://github.com/guardian/support-frontend/blob/master/conf/PROD.public.conf), [CODE](https://github.com/guardian/support-frontend/blob/master/conf/CODE.public.conf) and [DEV](https://github.com/guardian/support-frontend/blob/master/conf/DEV.public.conf).

In addition switches can be overridden on a local development machine by adding the appropriate config into your private config file at `/etc/gu/support-frontend.private.conf`

Currently, we support switching payment methods on or off for each of the contribution types:

* One-off contribution
* * Stripe
* * PayPal
* Recurring contribution
* * Stripe
* * PayPal
* * Direct Debit

There is also a switch to control whether or not we include [Google Optimize](https://www.google.com/analytics/optimize/) tags on the site. This is particularly useful as it allows us to switch Optimize off during local development to avoid confusion, whilst still allowing developers who are using Optimize to enable it.

For changes to PROD or CODE be effective you need to merge a PR that updates the appropriate config file and then deploy this via RiffRaff.
