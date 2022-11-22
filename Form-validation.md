This page pertains to the form validation system in place for the supporter plus product checkout released in November 2022.

## But why?

We need to perform as much validation as possible client-side in order to prevent failures in the back end, whether on the support-frontend server or in the step functions. These failures can be frustrating and confusing to the user, and cause us to lose revenue. It's much better to enable the user to correct any bad data client-side before they submit the form, to make the resulting transaction as quick and easy as possible.

## What do we need to validate?

The core things we need to validate are:
* Personal details, including an email address that looks reasonably valid
* String inputs do not contain emojis
* Any custom amount entered is a valid numeric amount between the maximum and minimum
* Required address details are present
* A payment method has been selected
* Any specific details required for that payment method are correct

We need to validate this information regardless of whether it's been entered by the user or provided by an integration, eg. Apple/Google Pay.

## How do we validate?

There are three key pieces of the form validation system on the checkout:

### Schemas

Any Redux slice that stores user input should have a schema against which that input can be validated. Currently we use [zod](https://github.com/colinhacks/zod) to create schemas and inferred types from those schemas. The schema defines the rules for that input in a single place that's easy to understand and amend, and easy to use to check data validity. Schemas should cover as much of the potential user input as possible, even if some of it won't be entered in certain circumstances- for example, the user details schema has rules for first name and last name, despite these fields not being requested when making a one-off contribution.

See the [SEPA schema](https://github.com/guardian/support-frontend/blob/main/support-frontend/assets/helpers/redux/checkout/payment/sepa/state.ts#L4) for an example.

### The validateForm action

Most actions in our Redux store are tied to a specific slice, and the action creator functions are created automatically by Redux Toolkit based on that slice's reducers. However Redux Toolkit also enables us to define action creators independent of specific slices, and `validateForm` is such an action creator. It should be dispatched, with an optional `PaymentMethod` payload, when you want to perform validation across the whole form.

Every slice that needs to perform validation should listen for `validateForm` in its `extraReducers`, and perform whatever validation is required for that specific slice in order to display any errors to the user. In most cases this will involve attempting to parse the slice state against its associated schema, but it might require parsing only one field, or doing something else entirely.

### Error selectors

Selectors are functions which accept the Redux state as an argument and return some information derived from that state. When performing form validation, selectors enable us to translate between the very general-purpose schemas- and the errors they generate- and the specific needs of the actual checkout the user is completing. So, for example, after dispatching `validateForm` on a one-off contribution checkout the schema will have generated errors for a missing first name, last name, email confirmation, etc, but we know that for that specific product we don't need them and so can use the selector to choose to display only the errors that are relevant.