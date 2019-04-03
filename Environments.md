| Support Frontend |   Is test user?   | Stripe | PayPal NVP | Support Workers | Zuora | Payment API |
|:-------:|:-----------------:|:------:|:------:|:---------------:|:-----:|:-----:|
|   `Dev`   |        `true`       |   `Dev`  | `Dev`    |       `Code`      | `UAT`   |       `Code`      |
|   `Dev`   |       `false`       |   `Dev`  | `Dev`    |       `Code`      | `Dev`   |       `Code`      |
|   `Code`  |        `true`       |   `Dev`  | `Dev`    |       `Code`      | `UAT`   |       `Code`      |
|   `Code`  |       `false`       |   `Dev`  | `Dev`    |       `Code`      | `Dev`   |       `Code`      |
|   `Prod`  |        `true`       |   `Dev`  | `Dev`    |       `Prod`      | `UAT`   |       `Prod`      |
|   `Prod`  | `false` (real user) |  `Prod`  | `Prod`   |       `Prod`      | `Prod`  |       `Prod`      |