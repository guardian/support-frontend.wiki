We use the [React-axe](https://github.com/dequelabs/react-axe) tool to automate accessibility checking on our pages. It tests pages running in dev with the axe-core accessibility testing library and shows results in the Chrome DevTools console.

**React-axe output for the Digital Pack product page**
<img width="946" alt="Screenshot 2019-09-11 at 17 11 11" src="https://user-images.githubusercontent.com/181371/64714824-354f3d80-d4b7-11e9-94ee-75f5a4df454f.png">

Each item identified has a link to a page with an in-depth description of the problem and remediation suggestion. A full list of the accessibility rules checked is [here](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md)

React-axe is initialised in `render.js` [here](https://github.com/guardian/support-frontend/blob/master/support-frontend/assets/helpers/render.js#L56)