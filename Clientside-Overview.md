## Contents

- [Introduction](#introduction)
- [Data Flow](#data-flow)

## Introduction

Each page of the support site is a self-contained redux/react application. We use redux to handle the internal state of the page and we use react as the presentation layer.

Every redux application has the following components:
* [**actions**](https://redux.js.org/basics/actions) are payloads of information that send data from your application to your store.
* [**reducers**](https://redux.js.org/basics/reducers) specify how the application's state changes in response of an action.
* [**store**](https://redux.js.org/basics/store) holds the application state.

Additionally, since React allows us to describe the UI as a function of the state of the application, we use it as the presentation layer. More information about React/Redux [here](https://redux.js.org/basics/usage-with-react).

## Data flow

The data flows in the following way:

1. The user interact with the UI and he or she generates an action. The action is dispatched to the store via  `store.dispatch(action)`.
2. The store handles the action using the reducer function we defined.
3. The store saves the new state defined by the reducer in the previous step.
4. The UI is updated to reflect the last version of the state.

You can find more information about the data flow [here](https://redux.js.org/basics/data-flow).