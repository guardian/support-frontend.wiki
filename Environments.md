| Support Frontend |   Is test user?   | Stripe | PayPal NVP | Go Cardless | Support Workers | Zuora | Salesforce | Payment API |
|:-------:|:-----------------:|:------:|:------:|:------:|:---------------:|:-----:|:-----:|:-----:|
|   `Dev`   |        `true`       |   `Dev`  | `Dev`    | `Sandbox`    |       `CODE`      | `UAT Sandbox`   | `UAT Sandbox`   |       `CODE`      |
|   `Dev`   |       `false`       |   `Dev`  | `Dev`    | `Sandbox`    |       `CODE`      | `DEV Sandbox`   | `DEV Sandbox`   |       `CODE`      |
|   `Code`  |        `true`       |   `Dev`  | `Dev`    | `Sandbox`    |       `CODE`      | `UAT Sandbox`   | `UAT Sandbox`   |       `CODE`      |
|   `Code`  |       `false`       |   `Dev`  | `Dev`    | `Sandbox`    |       `CODE`      | `DEV Sandbox`   | `DEV Sandbox`   |       `CODE`      |
|   `Prod`  |        `true`       |   `Dev`  | `Dev`    | `Sandbox`    |       `PROD`      | `UAT Sandbox`   | `UAT Sandbox`   |       `PROD`      |
|   `Prod`  | `false` (real user) |  `Prod`  | `Prod`   | `Prod`    |       `PROD`      | `PROD`  | `PROD`  |       `PROD`      |