## Don't panic!

This document is here to help you figure out if the tests have failed because of a *problem with the tests* or a *problem with the website*.

If there's a **problem with the website**, you'll want to **reproduce** the issue and decide if we can **rollback** or if we need to **fix forward**.

If there's a **problem with the tests**, you can take a breath and find out if the issue is **permanent** or **transient**, and if it happened with **the automated run**, the **build** or the **actual tests**.

### 1. Let others know!

You might have gotten a message on your PR or noticed the message on google chat. Reply to the automated message on google chat to let others know you're looking into it!

<img width="519" alt="Test_-_Chat" src="https://user-images.githubusercontent.com/1672034/74966822-bd932080-540f-11ea-9a6d-be06fc7f1547.png">

### 2. Start with the post deploy test run workflow

At the time of writing we have two test workflows running concurrently, the end-of-life Scala Selenium tests and the newer Playwright tests.

Depending on which tests have been migrated over from selenium to Playwright you may find that the tests have failed as part of the Selenium workflow, or the Playwright workflow, or both.

For the Playwright tests we have an npm script `pw-browserstack-test` on every pull_request to main that also has the `Seen-on-prod` label attached to it (from [prout](https://github.com/guardian/prout)). For the Selenium tests `sbt selenium:test` is run on every merge commit to main.

If there's been a failure, the first place to look is as the output of either of these commands.

To see the failing build, [Open the playwright workflow](https://github.com/guardian/support-frontend/actions/workflows/playwright.yaml) or
[Open the selenium workflow](https://github.com/guardian/support-frontend/actions/workflows/support-frontend-post-deploy-tests.yml).

Click into the details and check the build log to see what failed.  You might need to scroll down to the bottom.
You have the option to re-run the failed job.


### 3. Check BrowserStack

For some reason we have **4 test runs** appearing in browserstack for every deployment, and these run on browserstack on Windows 10/Google Chrome.

[Open browser stack](https://automate.browserstack.com/dashboard/v2/builds/31f35a1d9bccc9d45360aa7bfd651fcd9e1499d0).  It's not usually clear which of the runs was the failing one, as from browserstack's point of view it usually did everything successfully.  Sometimes it's a case of looking at which one spent the longest running, or just going through all of them.

The clue if the test has timed out waiting for an element, is to find a really long period of yellow lines 
```
no such element: Unable to locate element: {"method":"css selector","selector":".thank\-you\-stage"}
```
<img width="1062" alt="timeouts in browserstack" src="https://user-images.githubusercontent.com/7304387/148078210-54584a0b-e6ef-4422-8333-0d9cbc254d52.png">

## FAQ

### I've clicked the link but can't see the BrowserStack test results??

The department has multiple BrowserStack accounts, and chances are you've logged in to the wrong one! This account is only used to run these tests. Asks the leads (or anyone in the _Digital/Reader Revenue_ chat room really) in either subscriptions or contributions to send you an invite.