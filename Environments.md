| Support Frontend |   Is test user?   | Stripe | PayPal NVP | Go Cardless | Support Workers | Zuora | Salesforce | Payment API |
|:-------:|:-----------------:|:------:|:------:|:------:|:---------------:|:-----:|:-----:|:-----:|
|   `Dev`   |        `true`       |   `Dev`  | `Dev`    | `Dev`    |       `Code`      | `UAT`   | `UAT`   |       `Code`      |
|   `Dev`   |       `false`       |   `Dev`  | `Dev`    | `Dev`    |       `Code`      | `Dev`   | `Dev`   |       `Code`      |
|   `Code`  |        `true`       |   `Dev`  | `Dev`    | `Dev`    |       `Code`      | `UAT`   | `UAT`   |       `Code`      |
|   `Code`  |       `false`       |   `Dev`  | `Dev`    | `Dev`    |       `Code`      | `Dev`   | `Dev`   |       `Code`      |
|   `Prod`  |        `true`       |   `Dev`  | `Dev`    | `Dev`    |       `Prod`      | `UAT`   | `UAT`   |       `Prod`      |
|   `Prod`  | `false` (real user) |  `Prod`  | `Prod`   | `Prod`    |       `Prod`      | `Prod`  | `Prod`  |       `Prod`      |