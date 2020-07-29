| Support Frontend |   Is test user?   | Stripe | PayPal NVP | Go Cardless | Support Workers | Zuora | Salesforce | Payment API |
|:---------:|:------------------:|:------:|:------:|:------:|:---------------:|:-----:|:-----:|:-----:|
|   `DEV`   |        `true`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `UAT Sandbox`   | `UAT Sandbox`   | `CODE` |
|   `DEV`   |       `false`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `DEV Sandbox`   | `DEV Sandbox`   | `CODE` |
|   `CODE`  |        `true`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `UAT Sandbox`   | `UAT Sandbox`   | `CODE` |
|   `CODE`  |       `false`       |   `Test`  | `Dev`    | `Sandbox`    |       `CODE`      | `DEV Sandbox`   | `DEV Sandbox`   | `CODE` |
|   `PROD`  |        `true`       |   `Test`  | `Dev`    | `Sandbox`    |       `PROD`      | `UAT Sandbox`   | `UAT Sandbox`   | `PROD` |
|   `PROD`  |       `false`       |   `Prod`  | `Prod`   | `Prod`       |       `PROD`      | `PROD`          | `PROD`          | `PROD` |