## Contents

- [Introduction](#introduction)
- [File Structure](#file-structure)
  + [Pages](#pages)
  + [Components](#components)
  + [Stylesheets](#stylesheets)

## Introduction

Each page of the support site is a self-contained redux/react application. We use redux to handle the internal state of the page and we use react as the presentation layer.

Every redux application has the following components:
* [**actions**](https://redux.js.org/basics/actions) are payloads of information that send data from your application to your store.
* [**reducers**](https://redux.js.org/basics/reducers) specify how the application's state changes in response of an action.
* [**store**](https://redux.js.org/basics/store) holds the application state.

Additionally, since React allows us to describe the UI as a function of the state of the application, we use it as the presentation layer. More information about React/Redux [here](https://redux.js.org/basics/usage-with-react).

## File Structure

Our client-side code sits in `assets` folder and is organised in the following way:

- **components** - shared React components.
- **helpers** - shared helper modules.
- **images** - images, which doesn't contain very much because we typically load our images in from the Grid.
- **pages** - the pages.
- **stylesheets** - shared stylesheets.

### Pages

Each page is a folder inside the `pages/` directory. These folders are typically structured as seen in the following example for regular contributions:

```
components/                             👈 react components specific to this page
helpers/                                👈 helper modules specific to this page
regularContributions.jsx                👈 the entry point for the page
regularContributions.scss               👈 styles specific to the page
regularContributionsActions.js          👈 Redux actions
regularContributionsReducers.js         👈 Redux reducer
```

The `.jsx` file is the entry point for the page's JavaScript. The `.scss` file is the entry point for applying page-specific styles. For more information see [CSS](https://github.com/guardian/support-frontend/wiki/CSS).

### Components

These contain both the JavaScript (`.jsx`) and the SASS (`.scss`) code for the component. For example, for the `Text` component:

```
text/
    text.jsx
    text.scss
```

Some components may be composed of a set of children that for layout reasons makes more sense to export as children than to define through props, when that is the case (like with `Text`) you can use named exports from the same component.

Some components come with actions and reducers, that can optionally be used to manage their state. For more information see [scoped actions and reducers](https://github.com/guardian/support-frontend/wiki/Clientside-Architecture#scoped-actions-and-reducers). An example of this can be seen for `ContributionSelection`:

```
contributionSelection/
    contributionSelection.jsx
    contributionSelection.scss
    contributionSelectionActions.js
    contributionSelectionReducer.js
```

### Stylesheets

SASS functions and mixins for features like fonts, colours and breakpoints live inside `gu-sass`. You will normally import `gu-sass.scss` from all your components to access these. Nothing inside this path should generate any css by itself as it'll get added once per component in development.

```
gu-sass/
    gu-sass.scss                      👈 import this!
    breakpoints.scss                  👈 defines breakpoints and sets up sass-mq
    colours.json                      👈 exposes the colour palette interoperably
    colours.scss                      👈 export gu-colour() to wrap colours.json
    helpers.scss                      👈 general-purpose helper functions
    layout.scss                       👈 margins, spacing, etc.
    typography.scss                   👈 font mixins and definitions
```

Each entry point should import `skeleton` once, which contains the foundational CSS rules for things like a11y and resets.

```
skeleton/
    skeleton.scss                     👈 import this once!
    html.scss                         👈 basic body, link, a11y classes
    reset-src.scss                    👈 resets browser stylesheets
    webfonts.scss                     👈 lightly tweaked guss-webfonts
```