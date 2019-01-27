A quick guide on how to create a new React component from scratch.

```jsx
// @flow

// ----- Imports ----- //

import React from 'react';
import `./component.scss`;


// ----- Types ----- //

type PropTypes = {
  name: string,
};


// ----- Component ----- //

export default function HelloPerson(props: PropTypes) {

  return (
    <div className="component-hello-person">
      <p className="component-hello-person__copy">Hello {props.name}!</p>
    </div>
  );

}
```

1. **Flow declaration** - makes sure flow type-checks this file.
2. **React import** - necessary for any file that contains JSX.
2. **CSS import** - imports the styles this component uses.
3. **PropTypes** - we create a type alias for these, then use this type in the component.
4. **Default export** - by convention, component files have only one export, the component itself.
5. **Function definition** - we use stateless components exclusively, which are simple PropTypes -> Component functions. Naming convention is UpperCamelCase. Alternatively, arrow functions can be used:
```jsx
const HelloWorld = (props: PropTypes) => {}
```
6. **className** - for any shared component, the CSS class is the name of the component converted to dashed-case, with the word "component" prepended. For example, `HelloWorld` becomes `component-hello-world`. The component represents the "block" from BEM.
7. **Nested elements** - any elements within the component have a CSS class comprised of the main component class, a pair of underscores, and then the element class. For example, `component-hello-world__heading`. This corresponds to the "element" from BEM.