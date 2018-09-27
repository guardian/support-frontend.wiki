# Settings

__Note:__ if you change the name of this page, please update the 24/7 Runbook.

## Overview

This project has a number of feature switches which determine whether a feature should be `On ` or `Off`. Here is a JSON encoding of the current switches available:

```json
{
  "switches": {
    "oneOffPaymentMethods": {
      "stripe": "On",
      "payPal": "Off"
    },
    "recurringPaymentMethods": {
      "stripe": "On",
      "payPal": "On",
      "directDebit": "On"
    },
    "experiments": {
      "newPaymentFlow": {
        "name": "newPaymentFlow",
        "description": "Redesign of the payment flow UI",
        "segment": "Perc0",
        "state": "On"
      }
    },
    "optimize": "On",
    "internationalSubscribePages": "On"
  }
}
```

These switches are configured on a per environment basis. The settings for the respective environment are loaded from a file stored in S3. The location of the file is specified in the [PROD](https://github.com/guardian/support-frontend/blob/master/conf/PROD.public.conf), [CODE](https://github.com/guardian/support-frontend/blob/master/conf/CODE.public.conf) and [DEV](https://github.com/guardian/support-frontend/blob/master/conf/DEV.public.conf) configs respectively.

When developing locally, the `settingsSource` can be modified to load settings from a local file instead:

```
settingsSource.local.path = <path/to/local/file>
```

## Settings updates

The application polls the settings file in S3 periodically so that changes in the settings are propagated to the user. So to update the settings, the S3 file needs to be updated. To facilitate this, there are two utility scripts:

- `./scripts/download_settings.sh`: downloads the settings for a given environment.
- `./scripts/upload_settings.sh`: uploads the settings for a given environment.

### Example usage

To change the settings on `PROD`:

```
./scripts/download_settings.sh -s PROD
# make changes to the settings locally
./scripts/upload_settings.sh -s PROD
```

