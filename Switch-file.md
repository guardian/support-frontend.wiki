### Note: If you change the name of this page, please update the 24/7 Runbook


Inside `support-frontend` project there is a switch file, i.e. a file where we express if a feature should be `ON ` or `OFF`.

The file is located [here](https://github.com/guardian/support-frontend/blob/master/assets/helpers/switch.js). 

Currently, we support switching the following five payment methods on or off:

* Stripe - one-off contribution.
* PayPal - one-off contribution.
* Stripe - recurring contribution.
* PayPal - recurring contribution.
* Direct Debit - recurring contribution.

For the change to be effective you need to merge a PR that updates the switch status in the aforementioned file.
