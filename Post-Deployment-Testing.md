In order to catch bugs quickly, we automatically run tests against the [production site](https://support.theguardian.com/uk) after each deployment.

## Debugging Post Deployment Tests

* Check the Travis logs (a link will have been posted back onto the PR by Prout).
* If it's still unclear why the test has failed, you can watch a screen recording and/or view more detailed logs in [BrowserStack](https://automate.browserstack.com/).

## Post Deployment Test Flow

1. [Prout](https://github.com/guardian/prout) detects that a merged pull request has made it into production.
2. Prout triggers a Travis build, based on the following [configuration](https://github.com/guardian/support-frontend/blob/master/.prout.json#L9-L15).
3. The Travis build starts some [end to end tests](https://github.com/guardian/support-frontend/wiki/Code-Testing-and-Validation#end-to-end-tests), which launch [remote browser](https://github.com/guardian/support-frontend/blob/master/test/selenium/util/DriverConfig.scala#L14-L18) sessions using [BrowserStack](https://www.browserstack.com/automate).
4. The [build status](https://developer.github.com/v3/repos/statuses/) is automatically posted back to GitHub (by Travis).
5. Prout reads the build status, and adds labels and comments to the PR.