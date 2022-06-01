A slice is a section of Redux state pertaining to a particular concern- for example personal details, or product selection. A slice has its own reducers and action creators, and its actions are scoped to the slice.

Redux Toolkit makes it extremely easy to define and scope a state slice, using the `createSlice` utility.

```
const slice = createSlice({
  name: 'count',
  initialState: {
      count: 0
  },
  reducers: {
    increment(state, action: PayloadAction<number>) {
      state.count += action.payload
    },
  },
})

// now available:
slice.reducer // reducer to use in store creation
slice.actions.increment(2) // action creator
```

The `slice.actions.increment` action creator creates an action with the following shape:

```
{
  type: 'count/increment',
  payload: 2
}
```

Redux Toolkit uses [Immer](https://github.com/immerjs/immer) internally, which removes the burden of managing state immutability ourselves. The state parameter passed to each reducer function is actually a 'writable draft' copy of the state, allowing us to make mutative changes to it which are then added to the next iteration of the real, immutable state. The state type is inferred from the type of the initial state.

Actions created by slice action creators are always of the `PayloadAction` type, meaning that any information carried with the action (such as the amount to increment by, or the new value of a form field) is under the `payload` key on the object. This both simplifies the code and removes the need to define our own action types. The `type` of the action will be automatically scoped to the name of the slice, meaning that we can have, for example, a `setEmail` action for payee details and a `setEmail` action for giftee details that will never conflict.

You should very rarely, if ever, be writing Redux code outside of a slice; however if necessary Toolkit also provides a [createReducer](https://redux-toolkit.js.org/usage/usage-with-typescript#createreducer) helper as well as [a mechanism for defining custom async thunks](https://redux-toolkit.js.org/usage/usage-with-typescript#createasyncthunk).
