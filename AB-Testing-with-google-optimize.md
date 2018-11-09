Support frontend is set up to allow AB testing using [Google Optimize (GO)](https://optimize.google.com/optimize/home/#/accounts).

This page describes how to set up an AB test using the standard GO editing tools and also a test which requires changes to React components.

## Using Optimize editing tools
1. Sign in to Optimize, if you don't have an account then ask a member of the team.
2. Select the appropriate [container](https://support.google.com/optimize/answer/6211938?hl=en) currently there are two which are set up to work with support fronted 'Simple and Coherent' and 'Containers'.
3. Create a test by following the [Optimize docs](https://support.google.com/optimize/answer/7012154?hl=en&ref_topic=6197696).  
  In the 'Analytics' section you should set 'Property' to be 'Membership' and the 'View' to be 'Membership Property: All Data'.  
  For the test objective you probably want to use 'Revenue' but there are other possibilities - check with the rest of the team what is most appropriate.
4. Run the test

Once your test is running and receiving you can check its progress either in the Optimize dashboard or in Google Analytics by creating a custom report which includes the dimensions `Experiment Name` or `Experiment Id` and `Variant`. 

Optimize tests are also sent to the data lake in the `Acquisition.abTests` array where they are in the form `optimize$$[Experiment Id]` where `[Experiment Id]` matches the id shown in the Optimize test details page.

