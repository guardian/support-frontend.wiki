Support frontend is set up to allow AB testing using [Google Optimize](https://optimize.google.com/optimize/home/#/accounts).

This page describes how to set up an AB test using the Optmize visual editing tools and also a test which requires changes to code on the site.

## Using Optimize editing tools
For simple copy and CSS tests it is quick and easy to use [Optimize's own visual editing tools](https://support.google.com/optimize/answer/6211957?hl=en), this is great because it requires no code changes at all, but you do need to check that state changes in the app don't cause Optimize's changes to get overridden when React updates the page. 
This is how you would set up a test using them:
1. Sign in to Optimize, if you don't have an account then ask a member of the team.
2. Select the appropriate [container](https://support.google.com/optimize/answer/6211938?hl=en), currently there are two which are set up to work with support frontend 'Simple and Coherent' and 'Contributions'.
3. Create a test by following the [Optimize docs](https://support.google.com/optimize/answer/7012154?hl=en&ref_topic=6197696).  
  In the 'Analytics' section you should set 'Property' to be 'Membership' and the 'View' to be 'Membership Property: All Data'.  
  For the test objective you probably want to use 'Revenue' but there are other possibilities - check with the rest of the team what is most appropriate.
4. Run the test

## Tests with code changes
For more complicated tests it is often easier to make the required changes in code and then have Optimize tell us which variant a user is in so that we can show the appropriate version.
1. Sign in to Optimize, if you don't have an account then ask a member of the team.
2. Select the appropriate [container](https://support.google.com/optimize/answer/6211938?hl=en), currently there are two which are set up to work with support frontend 'Simple and Coherent' and 'Containers'.
3. Create an AB test by following the [Optimize docs](https://support.google.com/optimize/answer/6211930?hl=en&ref_topic=6197696) - create the required number of variants but do not make any changes to them with the visual editor. 
  In the 'Analytics' section you should set 'Property' to be 'Membership' and the 'View' to be 'Membership Property: All Data'.  
  For the test objective you probably want to use 'Revenue' but there are other possibilities - check with the rest of the team what is most appropriate.
4. Make the code changes you require. There are many ways to do this but one good way is to create a separate component for each variant and then use the `OptimizeExperimentWrapper` component to show the correct one based on the user's variant.  
 Here is an example (you need to set `experimentId` to the id of your test): 
```jsx
import OptimizeExperimentWrapper from 'components/optimizeExperimentWrapper/optimizeExperimentWrapper';

...

<OptimizeExperimentWrapper experimentId="81Tbhi0zQtWVzCykCoNTHA">
  {/* Original */}
  <MyOriginalComponent />
  {/* Variant 1 */}
  <MyFirstVariantComponent />
  {/* Variant 2 */}
  <MySecondVariantComponent />
</OptimizeExperimentWrapper>

```  
 If this approach doesn't work for you, you can make use of the `optimizeExperiments` array in the Redux `CommonState` object. 

5. Run the test

## Avoiding problems with the post deploy tests
Support frontend has a suite of post deployment tests which run every time a new build is deployed to master to make sure that crucial functionality has not been broken. It is possible for AB tests to interfere with these causing test failures which then need to be investigated. To prevent this happening you should do the following if you think your test is likely to interfere with the post-deployment tests (ask a team member if you are unsure):
When setting up your Optimize test add an additional targeting rule to exclude any user who has a cookie `_post_deploy_user` with a value of `true`.

## Monitoring your test
Once your test is running and receiving data you can check its progress either in the Optimize dashboard or in Google Analytics by creating a custom report which includes the dimensions `Experiment Name` or `Experiment Id` and `Variant`. 

Optimize tests are also sent to the data lake in the `Acquisition.abTests` array where they are in the form `optimize$$[Experiment Id]` where `[Experiment Id]` matches the id shown in the Optimize test details page.

