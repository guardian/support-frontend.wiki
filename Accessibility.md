Ensuring that the support site is as accessible as possible to as many users as possible is a critically important part of client-side work. Not only is it a core part of our principles as an organisation to make sure our products are accessible to all, an inaccessible checkout causes the Guardian to lose money- the spending power of disabled people in the UK alone is [estimated in the billions](https://wearepurple.org.uk/the-purple-pound-infographic/).

All UI changes should be subject to both automated and manual accessibility testing. 

## Automated testing

We use the [React-axe](https://github.com/dequelabs/react-axe) tool to automate accessibility checking on our pages. It tests pages running in dev with the axe-core accessibility testing library and shows results in the Chrome DevTools console.

**React-axe output for the Digital Pack product page**
<img width="946" alt="Screenshot 2019-09-11 at 17 11 11" src="https://user-images.githubusercontent.com/181371/64714824-354f3d80-d4b7-11e9-94ee-75f5a4df454f.png">

Each item identified has a link to a page with an in-depth description of the problem and remediation suggestion. A full list of the accessibility rules checked is [here](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md)

Axe is also incorporated into the accessibility add-on in Storybook, which runs the same checks against individual components. For a more detailed way to explore issues flagged by Axe, the [Axe Devtools extension](https://www.deque.com/axe/devtools/) enables you to step through issues on a page.

## Manual testing

In addition to automated testing we also need to make sure any non-trivial UI changes are tested manually, using keyboard navigation and a screen reader- many things that won't be picked up by automated tools will be surfaced by manual testing, such as a more confusing user experience with a screen reader.

The Guardian's [accessibility repo](https://github.com/guardian/accessibility/) has specific resources and recommendations for how to test using these tools.