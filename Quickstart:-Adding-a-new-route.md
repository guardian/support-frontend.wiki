Adding a new route requires you to edit both the Scala app and the React app

🗣 You might find it more straightforward to check out this real-world PR with all the bits and bobs and internationalisation [#1127](https://github.com/guardian/support-frontend/pull/1127/files)

## Scala

Edit the `/routes` file to add your new route and bind it to a function. You can name your function however you want but try to put it in a relevant controller (or create a new one!)

```
GET  /subscribe/guardian-fortnightly    controllers.Subscriptions.forthnightly()
```

Then on your controller handle your route. For `GET` routes you'll want it to return the `main` view with at least a title, a JS entry point, and a CSS entry point. (More on those two on a moment).

Notice the `id` parameter. We will be using that later!

```
  def forthnightly(): Action[AnyContent] = CachedAction() { implicit request =>
    implicit val settings: Settings = settingsProvider.settings()
    val title = "Guardian Forthnightly"
    val id = "forthnightly-landing-page"
    val js = "forthnightlyLandingPage.js"
    val css = "forthnightlyLandingPageStyles.css"
    Ok(views.html.main(title, id, js, css)).withSettingsSurrogateKey
  }
```

## React & CSS
In `assets/pages` create a directory to hold both your CSS entry point and your JS entry point. As a convention, they should be camelcase versions of the directory name

### assets/pages/guardian-forthnightly/guardianForthnightly.jsx
```
// @flow

// ----- Imports ----- //
import React from 'react';

import Page from 'components/page/page';
import SimpleHeader from 'components/headers/simpleHeader/simpleHeader';
import Footer from 'components/footer/footer';

import { statelessInit as pageInit } from 'helpers/page/page';
import { renderPage } from 'helpers/render';


// ----- Page Startup ----- //

pageInit();

// ----- Render ----- //

const content = (
  <Page
    header={<SimpleHeader />}
    footer={<Footer />}
  >
    👍
  </Page>
);

renderPage(content, 'forthnightly-landing-page');
```

The second argument to `renderPage` is the id we set up before in Scala. It needs to match or the page won't render!

### assets/pages/guardian-forthnightly/guardianForthnightly.scss
```
// -----  gu-sass ----- //

@import '~stylesheets/gu-sass/gu-sass';

// ----- Shared Components ----- //
@import '~components/footer/footer';
@import '~components/headers/simpleHeader/simpleHeader';
```
Nothing shocking here, just include more modules as you use them!

## Webpack

Now that we have set up our client-side entry points we need to tell webpack to use them! To do this you have to edit `webpack.common.js`. You should see a quite long list of entry points under `entry`. Just add yours like so:

```
entry: {
    ...
    forthnightlyLandingPage: 'pages/guardian-forthnightly/guardianForthnightly.jsx',
    forthnightlyLandingPageStyles: 'pages/guardian-forthnightly/guardianForthnightly.scss',
    ...
}
```
The identifier on the left-hand side is the final bundle name. It needs to match your Scala controller.

## That's it!

You might need to rerun both `sbt` and `webpack` to see your changes. Try opening your new route in the browser to see it live!