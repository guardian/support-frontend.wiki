| Support |   Is test user?   | Stripe | PayPal | Support Workers | Zuora |
|:-------:|:-----------------:|:------:|:------:|:---------------:|:-----:|
|   `Dev`   |        `true`       |   `Dev`  | `Dev`    |       `Code`      | `UAT`   |
|   `Dev`   |       `false`       |   `Dev`  | `Dev`    |       `Code`      | `Dev`   |
|   `Code`  |        `true`       |   `Dev`  | `Dev`    |       `Code`      | `UAT`   |
|   `Code`  |       `false`       |   `Dev`  | `Dev`    |       `Code`      | `Dev`   |
|   `Prod`  |        `true`       |   `Dev`  | `Dev`    |       `Prod`      | `UAT`   |
|   `Prod`  | `false` (real user) |  `Prod`  | `Prod`   |       `Prod`      | `Prod`  |