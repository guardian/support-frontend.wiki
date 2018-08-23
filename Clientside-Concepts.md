## Contents

- [A Simple Way To Think About JSX Syntax](#a-simple-way-to-think-about-jsx-syntax)
- [Presentational and Container Components](#presentational-and-container-components)

## A Simple Way To Think About JSX Syntax

JSX is syntactic sugar for making function calls:

```jsx
function Hello(props: { className: string, name: string }) {
  return <p className={props.className}>{props.name}</p>;
}

const GreetBob = <Hello className="hello-bob" name="bob" />;
const GreetJane = Hello({ className: "hello-jane", name: "jane" });
```

The two ways of calling the `Hello` component here should produce the same output (with different names of course). In fact JSX is just syntactic sugar for `React.createElement`, as described in the [React docs](https://reactjs.org/docs/react-api.html#creating-react-elements). Babel transforms JSX into these React API calls as part of the build process.

## Presentational and Container Components

A common pattern in both the vanilla React and the Redux communities is to divide your code into Presentational and Container components. There are good descriptions of how this works in the [Redux docs](https://redux.js.org/basics/usage-with-react#presentational-and-container-components) (the table at the top gives a helpful breakdown), and in [this article](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0) by Dan Abramov.

An example of this can be seen with the shared `ContributionSelection` presentational component, which is wrapped at the page level in `ContributionSelectionContainer` to pass through the Redux state. This way the presentational component can be used anywhere on the site without specific knowledge of a page's state. It can also be used multiple times on the same page when used with scoped actions and reducers, as described below.

In some situations it's necessary to have a container component sit inside a presentational component, as in this case where `ContributionSelectionContainer` needs to exist inside the purely presentational `Contribute` component. To achieve this we've used a technique that @RichieAHB outlines [here](https://github.com/reactjs/redux/issues/419#issuecomment-291467393), where you simply pass down the container as a defined prop or as part of the presentational component's children. The React-Redux [Provider](https://github.com/reactjs/react-redux/blob/master/docs/api.md#provider-store) takes care of getting the store to the nested container component, and the enclosing presentational component can remain oblivious.

There should also be a performance benefit to breaking up the components in this way, as state only gets passed to components that need it. This reduces the need to pass long lists of props down through multiple layers of components, resulting in less needless computation when these props change. It should also mean that each component is better encapsulated, caring only about the data that it needs.