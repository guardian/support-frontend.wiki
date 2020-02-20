## Don't panic!

This document is here to help you figure out if the tests have failed because of a *problem with the tests* or a *problem with the website*.

If there's a **problem with the website**, you'll want to **reproduce** the issue and decide if we can **rollback** or if we need to **fix forward**.

If there's a **problem with the tests**, you can take a breath and find out if the issue is **permanent** or **transient**, and if it happened with **travis**, the **build** or the **actual tests**.

### 1. Let others know!

You might have gotten a message on your PR or noticed the message on google chat. Reply to the automated message on google chat to let others know you're looking into it!

<img width="519" alt="Test_-_Chat" src="https://user-images.githubusercontent.com/1672034/74966822-bd932080-540f-11ea-9a6d-be06fc7f1547.png">

### 2. Start with Travis

We have Travis CI running `sbt selenium:test` on every merge commit to master. If there's been a failure, the first place to look is as the output of this command.

[Open the project](https://travis-ci.org/guardian/support-frontend/) and you should see a failing build, like so

<img width="1042" alt="Build__1980_-_guardian_support-frontend_-_Travis_CI" src="https://user-images.githubusercontent.com/1672034/74968931-9a6a7000-5413-11ea-95f2-8648a2c968a4.png">

You can then scroll down to see the the very bottom of the page, and see what the result of the tests. In the example below there's been 12 failures. That's what I call an outage!

<img width="1041" alt="Build__1980_-_guardian_support-frontend_-_Travis_CI" src="https://user-images.githubusercontent.com/1672034/74969015-c4bc2d80-5413-11ea-8402-74076317bff9.png">



### 3. Checkk BrowserStack

We have **4 tests** for every deployment, and these run on browserstack on Windows 10/Google Chrome.

[Open browser stack](https://automate.browserstack.com/dashboard/v2/builds/31f35a1d9bccc9d45360aa7bfd651fcd9e1499d0) and look for the test run that's **not** marked with a green ticket, like in this example, where one of the tests timed out

<img width="746" alt="Sessions_Overview_-_BrowserStack_Automate" src="https://user-images.githubusercontent.com/1672034/74967093-3eeab300-5410-11ea-9702-3efa0e88b6d0.png">

Click through and play the video to see what went wrong!

<img width="616" alt="Screenshot_20_02_2020__18_53" src="https://user-images.githubusercontent.com/1672034/74968200-562aa000-5412-11ea-93d8-d4639577c834.png">

## FAQ

### I've clicked the link but can't see the BrowserStack test results??

The department has multiple BrowserStack accounts, and chances are you've logged in to the wrong one! This account is only used to run these tests. Asks the leads (or anyone in the _Digital/Reader Revenue_ chat room really) in either subscriptions or contributions to send you an invite.