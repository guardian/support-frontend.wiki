## Contents

- [Client-side Structure](#client-side-structure)
  + [Pages](#pages)
  + [Components](#components)
  + [Stylesheets](#stylesheets)

## Client-side Structure

Our client-side code sits in `assets` folder and is organised in the following way:

- **components** - shared React components.
- **helpers** - shared helper modules.
- **images** - images, which doesn't contain very much because we typically load our images in from the Grid.
- **pages** - the pages.
- **stylesheets** - shared stylesheets.

### Pages

Each page is a folder inside the `pages/` directory. These folders are typically structured as seen in the following example for regular contributions:

```
components/                                 <- React components specific to this page
helpers/                                    <- helper modules specific to this page
regularContributions.jsx                    <- the entry point for the page
regularContributions.scss                   <- styles specific to the page
regularContributionsActions.js              <- Redux actions
regularContributionsReducers.js             <- Redux reducer
```

The `.jsx` file is the entry point for the page's JavaScript. The `.scss` file is the entry point for the page's styles, importing component stylesheets and overriding where necessary, and applying page-specific styles. For more information see [CSS](https://github.com/guardian/support-frontend/wiki/CSS).

### Components

These contain both the JavaScript (`.jsx`) and the SASS (`.scss`) code for the component. For example, for the `CtaLink` component:

```
ctaLink/
    ctaLink.jsx
    ctaLink.scss
```

Some components come with actions and reducers, that can optionally be used to manage their state. For more information see [scoped actions and reducers](https://github.com/guardian/support-frontend/wiki/Clientside-Architecture#scoped-actions-and-reducers). An example of this can be seen for `ContributionSelection`:

```
contributionSelection/
    contributionSelection.jsx
    contributionSelection.scss
    contributionSelectionActions.js
    contributionSelectionReducer.js
```

### Stylesheets

Any shared stylesheets live in the `gu-sass` folder. These are mostly SASS functions and mixins for features like fonts, colours and breakpoints, with a few CSS rules for things like a11y and resets.

```
gu-sass/
    accessibility.scss                <- accessibility helpers
    breakpoints.scss                  <- defines breakpoints and sets up sass-mq
    colours.scss                      <- defines the colour palette
    helpers.scss                      <- general-purpose helper functions
    layout.scss                       <- margins, spacing, etc.
    reset-src.scss                    <- resets browser stylesheets
    typography.scss                   <- font mixins and definitions
    webfonts.scss                     <- lightly tweaked guss webfonts
```
