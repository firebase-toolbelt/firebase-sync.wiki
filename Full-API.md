# The setup modules

```
import {
  getFirebaseSyncReducer,
  getFirebaseSync,
  getFirebaseSyncSelector,
  getFirebaseSyncMapState,
  firebaseSyncActions
} from 'firebase-sync';
```

**getFirebaseSyncReducer( initialState = {} )**

Creates the reducer and accepts the reducer initial state as argument.
If you are working with Immutable.js you should pass in a `Map()` as initial state.

**getFirebaseSync( firebase, store )( defaultProps = {} )**

Creates the `FirebaseSync` component. You must pass in a **previously configured firebase app** as well as your **redux store object**. By using your store directly we don't care if you use redux-thunk, redux-saga or anything else as your async actions wrapper.

Finally we accept an optional `defaultProps` arg. If you are working with Immutable.js you should use this to pass `fromJS` to the `onPostProcessItem` function to turn every fetched item into an immutable object before saving then on the redux store.

e.g. `getFirebaseSync(firebase, store)({ onPostProcessItem: fromJS })`

**getFirebaseSyncSelector( firebaseSyncReducerName )**

Creates the `firebaseSyncSelector` utility.

**getFirebaseSyncMapState( firebaseSyncReducerName )**

Creates the `firebaseSyncMapState` utility.

**firebaseSyncActions**

This holds the redux actions used internally for updating your redux state.
You may use this as you see fit.
