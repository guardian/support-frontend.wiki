To run client-side tests:

```
yarn test
```

To run server-side unit tests:

```
sbt test
```

To run end-to-end browser-driven tests, launch *identity-frontend* and *support-frontend* locally and then run:

```
sbt selenium:test
```
