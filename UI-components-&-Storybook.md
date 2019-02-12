We use [Storybook](https://storybook.js.org) as a UI library and UI dev environment. You can refer to Storybook to find UI components that are already in use in the project and you can potentially use yourself, rather than building them again. If you are building a new UI component, Storybook is a great way to build it in isolation and later on display it for the next developer to find. Think of it like test-driven development but for UI!

## Browsing components
The library is automatically deployed from the `master` branch at [https://support-ui.gutools.co.uk](https://support-ui.gutools.co.uk). 

## Creating components
While running `./devrun.sh`, browse to `https://support-ui.thegulocal.com`.

There's not a lot that's storybook-specific about components, you will be working with the same standard React components that you would use in the page. In fact, you can add components you've already built to it! To display a component in Storybook, first create the stories for it, create as many as the cases you want to test:

```jsx
📄 /stories/tabs.jsx

import React from 'react';
import { storiesOf } from '@storybook/react';

import TabBar, {Tab} from 'components/tabs/tabs';

const stories = storiesOf('Header', module);
stories.add('With 2 tabs', () => (
  <TabBar>
    <Tab>One-off</Tab>
    <Tab>Recurring</Tab>
  </TabBar>
));
stories.add('With an inline link', () => (
  <TabBar>
    <Tab>Paper</Tab>
    <Tab>Voucher</Tab>
    <a>What is this?</a>
  </TabBar>
));
```

There's no hard rule about what goes in a story. You might want to see all you states at once or you might want to isolate them. Both are valid uses and it is encouraged that you do what you feel works best for showcasing a particular component.

As a final step, add your stories to `/stories/_index.js`

```es6
/* eslint-disable global-require */

module.exports = () => {
  require('stylesheets/skeleton/skeleton.scss');
  require('./button.jsx');
  require('./dialog.jsx');
  require('./form.jsx');
  require('./header.jsx');
  require('./list.jsx');
  require('./hero.jsx');
  require('./tabs.jsx');  /*place it whenever you want it to show on the menu*/
};
```

And that's it! Reload `https://support-ui.thegulocal.com` and you should see them appear.

Once you have written your stories you can continue to build your component inline in the page it'll be displayed or you can develop it in the Storybook UI itself. It has hot module reload and is blazing fast as it's not bringing along any code it doesn't need.