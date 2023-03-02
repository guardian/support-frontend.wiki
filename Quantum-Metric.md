Quantum Metric is an analytics and design platform for digital products. We (the Supporter Revenue Optimisation team) use it to better understand the customer journeys through our support.theguardian.com website. Quantum Metric have their own JavaScript SDK that runs on the support site, on condition a user has consented to this.

## Initialisation
The module [quantumMetric.ts](https://github.com/guardian/support-frontend/blob/main/support-frontend/assets/helpers/tracking/quantumMetric.ts) contains the logic to add the script to the page. This logic checks a user's consent status and the `enableQuantumMetric` feature switch, if both conditions pass we add the script to the page.

When adding the script to the page we define a [Script Integrity prop](https://www.w3schools.com/tags/att_script_integrity.asp) that instructs the browser to check the fetched script to ensure that the code is never loaded if the source has been manipulated.

Once the script has been loaded we are ready to track the events below.

## Events
We can send custom events to Quantum Metric using the `window.QuantumMetricAPI.sendEvent` interface. The arguments passed to `sendEvent` are agreed in advance with Quantum Metric. 

We can't guarantee Quantum Metric's script will be ready to accept `sendEvent` calls, so we have code to check it is ready before calling ``window.QuantumMetricAPI.sendEvent`. 

### sendEventABTestParticipations 
Send AB test participations.

### sendEventSubscriptionCheckoutStart
Paper/Guardian Weekly checkout has begun.

### sendEventSubscriptionCheckoutConversion
Paper/Guardian Weekly checkout has completed with a conversion.

### sendEventContributionCheckoutConversion
Contribution/Supporter + checkout has completed with a conversion.

### sendEventContributionCartValue
Sent on:
- Contribution/Supporter + page load to indicate "cart value" at the start of the checkout.
- Amount button click to indicate a change in "cart value".

### sendEventContributionPaymentMethod
A user has selected a payment method on the checkout. 

### sendEventConversionPaymentMethod
Notifies QM of the payment method used for a conversion.