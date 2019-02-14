JSX is syntactic sugar for making function calls:

```jsx
function Hello(props: { className: string, name: string }) {
  return <p className={props.className}>{props.name}</p>;
}

const GreetBob = <Hello className="hello-bob" name="bob" />;
const GreetJane = Hello({ className: "hello-jane", name: "jane" });
```

The two ways of calling the `Hello` component here should produce the same output (with different names of course). In fact JSX is just syntactic sugar for `React.createElement`, as described in the [React docs](https://reactjs.org/docs/react-api.html#creating-react-elements). Babel transforms JSX into these React API calls as part of the build process.
