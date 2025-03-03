# CI

## Smoke tests

Smoke tests run via a GitHub action. The action triggers on `pull_request` with the additional condition of the label `Seen-on-prod` being present (this label is added by prout once a deploy has finished and the changes have been confirmed in production).

You can view the action [here](../blob/main/.github/workflows/playwright-smoke.yml).

## Cron tests

Cron tests also run via a GitHub action. These run on a schedule (hourly Monday - Friday 9am - 5pm). We test PayPal checkout flows in the cron tests as we don't want to run any more frequently as we risk being rate limited by PayPal.

You can view the action [here](../blob/main/.github/workflows/playwright-cron.yml).

# Running locally

Scripts to run the tests are present in the [../blob/main/package.json](package.json) file. Allowing you to also run the tests locally. Three ways of running the tests have been setup:

- `test-browserstack` Runs the tests via BrowserStack Automate against the production site (https://support.theguardian.com/).
- `test-local` Runs the tests via the Playwright ui against a local running version of the site (https://support.thegulocal.com/).
- `test-prod` Runs the tests via the Playwright ui against the production site (https://support.theguardian.com/).

It should also be possible to run the tests via BrowserStack Automate against a local running version of the site if you have local testing setup in your BrowserStack account and amend/create a new test configuration file.

# Type checking the tests

```
$ yarn tsc
```

# Possible future work

It would be nice to use Playwright for integration tests as well as E2E tests. Possibly we could split out the `test` directory into `e2e` and `integration` directories and modify the `testDir` config property in the Playwright config files to reflect whether you are running E2E or integration tests.

# Rationale

Playwright tests written in Typescript have replaced the old Scala Selenium tests. The rational for this decision was primarily to allow us to write tests in the same language that the site is written in.
