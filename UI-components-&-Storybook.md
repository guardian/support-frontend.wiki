We use [Storybook](https://storybook.js.org) as a UI library and UI dev environment. You can refer to Storybook to find UI components that are already in use in the project and you can potentially use yourself, rather than building them again. If you are building a new UI component, Storybook is a great way to build it in isolation and later on display it for the next person to find. Think of it like test-driven development but for UI!

<img width="1268" alt="screenshot 2019-02-14 at 6 27 27 pm" src="https://user-images.githubusercontent.com/11539094/52808604-32f24580-3086-11e9-83f4-ed1a47e41a98.png">

## Browsing components

We publish our storybooks using Chromatic: replacing “branch” in the following link with a branchname will give a link to the storybook for that branch:

```
https://<branch>--62e115310aef0868687b2322.chromatic.com
```

(For clickability, here’s a link for [the storybook for the main branch](https://main--62e115310aef0868687b2322.chromatic.com).)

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

## Tips 'n' tricks

### Center alignment
You can use the `withCenterAlignment` decorator to make a component float in the middle of the story rather than to the top left

### Knobs
You can use [knobs](https://www.npmjs.com/package/@storybook/addon-knobs) to allow your component's props to be tweaked in storybook itself. It makes for amazing party demos.

### Using state
Some components need some external mutable state to work, like controlled inputs or dialogs. In the actual site we'd use a redux store for this, but in storybook there's a `WithState` component that you can use to turn state into props just like this:

```jsx
<WithState
  initialState={{
    value: 'lemon'
  }}
>
  {(state, setState) => (
    <InputWithLabel 
      label='What is your favourite fruit'
      value={state.value} 
      onChange={ev => setState({value: ev.target.value})}
    />
  )}
</WithState>
```

### Using refs
Should you need refs, you can also use `WithState` for that

```jsx
<WithState
  initialState={{
    value: 'lemon'
  }}
  refs={[null]}
>
  {(state, setState, refs) => (
    <InputWithLabel 
      label='What is your favourite fruit'
      value={state.value} 
      onChange={ev => setState({value: ev.target.value})}
      getRef={(r) => { refs[0] = r; }}
      onBlur={() => { refs[0].current.submit() }}
    />
  )}
</WithState>
```