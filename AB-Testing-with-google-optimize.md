Support frontend is set up to allow AB testing using [Google Optimize](https://optimize.google.com/optimize/home/#/accounts). The advantages of using Google Optimize are that its [Bayesian analysis model](https://support.google.com/optimize/answer/7405543?hl=en) is very good at finding statistically significant results with low traffic volumes, and also the results dashboard makes it very easy for everyone on the team to see how a test is progressing.

All tests on the site whether they use Optimize or not will also be tracked in the data lake to allow for analysis by the Data and Insight team.

This page describes how to set up an AB test using Google Optimize.

## Setting up a test
1. Sign in to Optimize, if you don't have an account then ask a member of the team.
2. Select the [container](https://support.google.com/optimize/answer/6211938?hl=en) 'support.theguardian.com'.
3. Create an AB test by following the [Optimize docs](https://support.google.com/optimize/answer/6211930?hl=en&ref_topic=6197696) - create the required number of variants but do not make any changes to them with the visual editor. 
  In the 'Analytics' section you should set 'Property' to be 'Membership' and the 'View' to be 'Membership Property: All Data'.  
  For the test objective we normally use a combination of conversions (based on events in GA) and 'Revenue' but there are other possibilities - check with the rest of the team what is most appropriate.
4. Make the code changes you require. There are many ways to do this but one good way is to create a separate component for each variant and then to show the correct one based on the user's variant. The variant can be determined by inspecting the `abParticipations` array in the Redux `CommonState` object.

```Javascript
// get the variant to which the user has been allocated for the digitalPackProductPageTest
const { digitalPackProductPageTest } = state.common.abParticipations;

if(digitalPackProductPageTest === 'newPage')
{
  ... do something with this information
}
```
5. Run the test

## Avoiding problems with the post deploy tests
Support frontend has a suite of post deployment tests which run every time a new build is deployed to master to make sure that crucial functionality has not been broken. It is possible for AB tests to interfere with these causing test failures which then need to be investigated. 

If you think your test is likely to interfere with the post-deployment tests (ask a team member if you are unsure), you should add an additional targeting rule to your test to exclude any user who has a cookie `_post_deploy_user` with a value of `true`.

## Monitoring your test
Once your test is running and receiving data you can check its progress either in the Optimize dashboard or in Google Analytics by creating a custom report which includes the dimensions `Experiment Name` or `Experiment Id` and `Variant`. 

Optimize tests are also sent to the data lake in the `Acquisition.abTests` array where they are in the form `optimize$$[Experiment Id]` where `[Experiment Id]` matches the id shown in the Optimize test details page.

