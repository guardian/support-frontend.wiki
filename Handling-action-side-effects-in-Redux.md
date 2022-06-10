Often we want to respond to the dispatch of an action in ways beyond simply updating the state which that action relates to- when information is changed in the state we may want to update other, related information, fetch some information from elsewhere, or perform other side effects outside of Redux such as adding information to local storage, or recording analytics data.

There are three main ways to handle action side effects with Redux: using thunks, adding extra reducers to a slice, or using listener middleware.

## When to use a thunk

While thunks can be used to add almost any kind of behaviour to an action, this can quickly become a source of complexity and can make it hard to understand the intent of an action. Thunks are best used when the extra behaviour being added is **entirely in service of the action that will eventually be dispatched**- for example, fetching some data from the back end which will then be put into the state. Let's imagine we have the following slice that handles state relating to a postcode lookup:

```typescript
type AddressOption = {
    lineOne: string;
    lineTwo: string;
    city: string;
};

type PostcodeState = {
    postcode: string;
    lookupPending: boolean;
    addressOptions: AddressOption[];
    errorMessage?: string;
};

const initialState: PostcodeState = {
    postcode: '',
    lookupPending: false,
    addressOptions: [],
};

export const postcodeSlice = createSlice({
    name: 'postcode',
    initialState,
    reducers: {
        setPostcode(state, action: PayloadAction<string>) {
            state.postcode = action.payload;
        },
    },
});
```

We can use a thunk to add async behaviour that will manage the other state properties. With Redux Toolkit's built-in [createAsyncThunk](https://redux-toolkit.js.org/usage/usage-guide#async-requests-with-createasyncthunk) helper, we will automatically receive actions when the thunk has been called but the result is still pending, when it completes successfully, or if the promise rejects:

```typescript
export const lookUpAddresses = createAsyncThunk(
    'postcode/lookUpAddresses',
    async (postcode: string) => {
        const response = await fetch(`/postcodes/${postcode}`);
        if (response.status !== 200) {
            throw new Error('Request failed');
        }
        return (await response.json()) as AddressOption[];
    },
);

export const postcodeSlice = createSlice({
    name: 'postcode',
    initialState,
    reducers: {
        setPostcode(state, action: PayloadAction<string>) {
            state.postcode = action.payload;
        },
    },
    extraReducers: (builder) => {
        builder.addCase(lookUpAddresses.pending, (state) => {
            state.lookupPending = true;
        });

        builder.addCase(lookUpAddresses.fulfilled, (state, action) => {
            state.lookupPending = false;
            state.addressOptions = action.payload;
        });

        builder.addCase(lookUpAddresses.rejected, (state) => {
            state.lookupPending = false;
            state.errorMessage = 'Sorry, something went wrong';
        });
    },
});

// elsewhere

store.dispatch(lookUpAddresses('N1 9GU'));
```

The thunk performs a side effect- making an HTTP request- but is ultimately only concerned with updating the state of the slice it belongs to.

## When to use `extraReducers`

The thunk example above demonstrates usage of the `extraReducers` field passed to `createSlice`, as does [Writing state slices with Redux Toolkit](https://github.com/guardian/support-frontend/wiki/Writing-state-slices-with-Redux-Toolkit). Adding extra reducers enables a slice to listen to and respond to actions besides the ones created from its `reducers` field.

Like other slice reducers, extra reducers can _only_ affect the state controlled by that slice, which limits them by default. They are useful when you need a slice to be able to respond to changes elsewhere in the store and do not need any reference to information outside of the slice's own state and the payload of the action that has been dispatched.