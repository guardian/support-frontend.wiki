In order to catch bugs quickly, we automatically run tests against the [production site](https://support.theguardian.com/uk) after each deployment. 

## Responding to post deployment test failures

* Comment on the relevant PR (and/or post in Chat), so that everyone knows that we've spotted the failure.
* Check the Travis logs for any obvious errors (a link will have been posted back onto the PR by Prout).
* To debug more subtle problems, watch the screen recording and/or view more detailed logs in [BrowserStack](https://automate.browserstack.com/). Typical failures are caused by repeated retries to find or interact with a particular element, so looking for repetition of the same command in the logs is a good place to start.
* If the failure is caused by the recently merged PR, revert it or fix forwards.
* If the failure is unrelated to the recently merged PR (either due to a problem with the tests, or a genuine problem with the site), comment on the PR and raise a card so that we can improve stability.

## Post deployment test flow

1. [Prout](https://github.com/guardian/prout) detects that a merged pull request has made it into production.
2. Prout triggers a Travis build, based on the following [configuration](https://github.com/guardian/support-frontend/blob/master/.prout.json#L9-L15).
3. The Travis build starts some [end to end tests](https://github.com/guardian/support-frontend/wiki/Code-Testing-and-Validation#end-to-end-tests), which launch [remote browser](https://github.com/guardian/support-frontend/blob/master/support-frontend/test/selenium/util/DriverConfig.scala#L14-L32) sessions using [BrowserStack](https://www.browserstack.com/automate).
4. The [build status](https://developer.github.com/v3/repos/statuses/) is automatically posted back to GitHub (by Travis).
5. Prout reads the build status, and adds labels and comments to the PR.

## Running tests locally
You can run the Selenium tests on your local machine to check that your changes haven't broken anything
* Ensure that you have support-frontend and identity-frontend running locally with fresh Janus credentials
* Run SBT and use the command `selenium:test` or to run a single test suite use `testOnly` eg. `selenium:testOnly *CheckoutsSpec`
* In order to run tests, you need to run identity frontend locally or configure `DEV.public.conf` so `identity.webapp.url` points to `"https://profile.theguardian.com"` or `"https://profile.code.dev-theguardian.com"` (go to the url you have chosen and make sure you are actually logged in).

## Requesting access to BrowserStack

Although we use a machine user (Guardian CI) to actually run the tests, you can request basic access which allows you to watch screen recordings (useful for debugging). 

Note that we use a separate BrowserStack account for automated testing (i.e. unfortunately you will need a different login for this account even if you already use BrowserStack for manual cross browser testing). Ask someone in _Digital/Reader Revenue_ to grant you access.