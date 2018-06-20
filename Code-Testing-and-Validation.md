## Client-side Validation

We run our client-side code through two validation steps: ESLint and Flow. To run both checks together you can use:

```sh
yarn validate
```

Alternatively you can run them individually with the following commands:

```sh
yarn lint
yarn flow
```

## Client-side Unit Tests

We use [Jest](https://facebook.github.io/jest/) to handle our client-side tests. They can be run as follows:

```sh
yarn test
```

## Server-side Unit Tests

To run the server-side tests use:

```sh
sbt test
```

## End-To-End Tests

We use [Selenium](https://www.seleniumhq.org/) to run end-to-end tests in the browser. These tests typically work their way through the various sign-up flows. To run them, launch *identity-frontend* and *support-frontend* locally and then use:

```sh
sbt selenium:test
```
