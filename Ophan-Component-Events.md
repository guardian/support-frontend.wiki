The following component events were recorded between 01/01/2023 and 31/01/2023.

### **Route:** https://support.theguardian.com/contribute

**Component:** Stripe Payment Request Button

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|StripeApplePay-displayed                                           |VIEW  |
|StripeApplePay-loaded                                              |VIEW  |
|StripePaymentRequestButton-displayed                               |VIEW  |
|StripePaymentRequestButton-loaded                                  |CLICK |
|StripePaymentRequestButton-loaded                                  |VIEW  |
|apple-pay-clicked                                                  |CLICK |
|applePay-paymentAuthorised                                         |CLICK |
|browserCard-paymentAuthorised                                      |CLICK |
|googlePay-paymentAuthorised                                        |CLICK |

**Component:** Amazon Pay

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|amazon-pay-login-click                                             |CLICK |
|amazon-pay-login-loaded                                            |VIEW  |
|amazon-pay-wallet-loaded                                           |VIEW  |

**Component:** Recaptcha

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|contributions-recaptcha-client-token-received                      |VIEW  |

**Component:** Amount button clicked

`REGION` can be `AUDCountries`, `Canada`, `EURCountries`, `GBPCountries`, `International`, `NZDCountries` or 'UnitedStates`.

`FREQUENCY` can be "ANNUAL", "MONTHLY" or "ONE_OFF".

`AMOUNT` is a number or "other".

Example: `npf-contribution-amount-toggle-AUDCountries-ANNUAL-120`, `npf-contribution-amount-toggle-AUDCountries-ANNUAL-other`

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|npf-contribution-amount-toggle-[`REGION`]-[`FREQUENCY`]-[`AMOUNT`] |CLICK |

**Component:** Frequency tab clicked

`REGION` can be `AUDCountries`, `Canada`, `EURCountries`, `GBPCountries`, `International`, `NZDCountries` or 'UnitedStates`.

`FREQUENCY` can be "ANNUAL", "MONTHLY" or "ONE_OFF".

Example: `npf-contribution-type-toggle-AUDCountries-ANNUAL`

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|npf-contribution-type-toggle-[`REGION`]-[`FREQUENCY`]              |CLICK |

**Component:** Send to MMA link clicked on validation error for existing recurring contributors

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|send-to-mma-already-contributor                                    |CLICK |

**Component:** Stripe 3ds Modal

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|stripe-3ds                                                         |VIEW  |
|stripe-3ds-failure                                                 |CLICK |
|stripe-3ds-success                                                 |CLICK |

**Component:** Country Dropdown

`REGION` can be `AUDCountries`, `Canada`, `EURCountries`, `GBPCountries`, `International`, `NZDCountries` or 'UnitedStates`.

Example: `toggle_country: AUDCountries `

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|toggle_country: [`REGION`]                                         |CLICK |

**Component:** TBD

Need to confirm which components trigger these events.

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|None-MONTHLY-submit                                                |CLICK |
|PayPal-ANNUAL-submit                                               |CLICK |
|PayPal-MONTHLY-submit                                              |CLICK |

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|contribution-thankyou-aus-map                                      |VIEW  |
|contribution-thankyou-aus-map                                      |CLICK |
|contribution-thankyou-read-more-sign-in                            |CLICK |
|contribution-thankyou-return-to-guardian                           |CLICK |
|contribution-thankyou-social                                       |VIEW  |
|contribution-thankyou-social-email                                 |CLICK |
|contribution-thankyou-social-facebook                              |CLICK |
|contribution-thankyou-social-linked-in                             |CLICK |
|contribution-thankyou-social-twitter                               |CLICK |
|contribution-thankyou-survey                                       |CLICK |
|contribution-thankyou-survey                                       |VIEW  |

|id                                                                 |action|
|-------------------------------------------------------------------|------|
|open_mobile_menu                                                   |CLICK |
|marketing-permissions                                              |VIEW  |
|marketing-permissions                                              |CLICK |
|reminder-test-link-clicked                                         |VIEW  |
|reminder-test-link-clicked                                         |CLICK |
|set-password                                                       |VIEW  |
|sign-into-the-guardian-link                                        |CLICK |
|sign-into-the-guardian-link                                        |VIEW  |
|supporter-plus-thankyou-app-store                                  |CLICK |
|supporter-plus-thankyou-google-play                                |CLICK |
