To run client-side tests:

```
yarn run test
```

To run server-side unit tests:

```
sbt test
```

To run end-to-end browser-driven tests:

```
sbt selenium:test
```

**Note** that you need to run *identity-frontend*, *contributions-frontend* and *support-frontend* locally before running the end-to-end tests.