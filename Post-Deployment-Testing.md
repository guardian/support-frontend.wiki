In order to catch bugs quickly, we automatically run tests against the [production site](https://support.theguardian.com/uk) every day.

If the tests fail, the runner will post a message on SR Dev channel with links to the github workflow runs.

## Responding to post deployment test failures

* Reply to the chat message, so that everyone knows that we've spotted the failure, and ask for someone to pair on it.
* Check PRs merged recently to support-frontend and link them on chat if you are not sure if it might be related.
* Check the Github workflow run logs for any obvious errors (a link is available in the chat message).
* To debug more subtle problems, watch the screen recording and/or view more detailed logs in [BrowserStack](https://automate.browserstack.com/). Typical failures are caused by repeated retries to find or interact with a particular element, so looking for repetition of the same command in the logs is a good place to start.
* If the failure is caused by the recently merged PR, revert it or fix forwards.
* If the failure is unrelated to the recently merged PR (either due to a problem with the tests, or a genuine problem with the site), comment on the PR and raise a card so that we can improve stability.

## Post deployment test flow

1. [Prout](https://github.com/guardian/prout) detects that a merged pull request has made it into production.
2. On merge the Github action triggers the workflow for post deployment tests, running the following [script](https://github.com/guardian/support-frontend/blob/main/build-postDeployTests.sh).
3. The build starts some [end to end tests](https://github.com/guardian/support-frontend/wiki/Code-Testing-and-Validation#end-to-end-tests), which launch [remote browser](https://github.com/guardian/support-frontend/blob/master/support-frontend/test/selenium/util/DriverConfig.scala#L14-L32) sessions using [BrowserStack](https://www.browserstack.com/automate).
4. The build failure if any is automatically posted to chat (by the script).

## Running tests locally
You can run the Selenium tests on your local machine to check that your changes haven't broken anything
* get Janus credentials if necessary
* Ensure you have the latest config downloaded from S3.  Re run [fetch-config.sh](https://github.com/guardian/support-frontend/blob/main/support-frontend/fetch-config.sh) if necessary.
* Run support-frontend locally. (The tests can use CODE identity where necessary)
* Run SBT and use the command `selenium:test` or to run a single test suite use `testOnly` eg. `selenium:testOnly *CheckoutsSpec`. This may fail with the following error: 

```
javax.net.ssl.SSLHandshakeException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

This means you need to configure java to trust the certificate used to serve support frontend locally over https. Provided you're able to run support frontend locally over https (i.e on https://support.thegulocal.com), run:

```
keytool \
  -import \
  -noprompt \
  -trustcacerts \
  -alias support-frontend \
  -file $HOME/.gu/mkcert/support.thegulocal.com.crt \
  -keystore $JAVA_HOME/lib/security/cacerts \
  -storepass changeit
```
* old (Previously in order to run tests, you needed to run identity frontend locally or configure `DEV.public.conf` so `identity.webapp.url` points to `"https://profile.theguardian.com"` or `"https://profile.code.dev-theguardian.com"` (go to the url you have chosen and make sure you are actually logged in).)

## Requesting access to BrowserStack

Although we use a machine user (Guardian CI) to actually run the tests, you can request basic access which allows you to watch screen recordings (useful for debugging). 

Note that we use a separate BrowserStack account for automated testing (i.e. unfortunately you will need a different login for this account even if you already use BrowserStack for manual cross browser testing). Ask someone in _Digital/Supporter Revenue_ to grant you access.