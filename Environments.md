| Support Frontend |   Is test user?   | Stripe | PayPal NVP | Go Cardless | Support Workers | Zuora | Salesforce | Payment API |
|:---------:|:------------------:|:------:|:------:|:------:|:---------------:|:-----:|:-----:|:-----:|
|   `DEV`   |        `true`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `UAT`   | `UAT`   | `CODE` |
|   `DEV`   |       `false`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `DEV`   | `DEV`   | `CODE` |
|   `CODE`  |        `true`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `UAT`   | `UAT`   | `CODE` |
|   `CODE`  |       `false`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `DEV`   | `DEV`   | `CODE` |
|   `PROD`  |        `true`       |   `Test`  | `Dev`    | `Sandbox`    |       `PROD`      | `UAT`   | `UAT`   | `PROD` |
|   `PROD`  |       `false`       |   `Prod`  | `Prod`   | `Prod`       |       `PROD`      | `PROD`          | `PROD`          | `PROD` |