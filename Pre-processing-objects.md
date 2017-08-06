
## Modifying the stored objects

Sometimes we want to alter the object we're gonna use inside our components.
It's really simple to do it with firebase-sync as we can process each object before they are saved on our state.
You should also notice how we create a component that encapsulates our FirebaseSync object, this enables a lot of composition possibilities and is considered a good practice.

```javascript
// ./containers/FirebaseSyncUser.js

import React from 'react'
import { FirebaseSync } from '../lib/FirebaseSync'

function processUser(user) {
  return {
    ...user,
    displayName: `${user.firstName} ${user.lastName}`
  };
}

const FirebaseSyncUser = ({ userId }) => (
  <FirebaseSync
    path=`users/${userId}`
    onProcessItem={processUser} />
)

export default FirebaseSyncUser
```

```javascript
// ./containers/User.js

import React from 'react';
import FirebaseSyncUser from '../FirebaseSyncUser'

const User = (props) => (
  <div>
  
    <FirebaseSyncUser userId={props.userId} />
    
    {(props.user) && (
      <div>
        <h1>{user.displayName}</h1>
      </div>
    )}
  
  </div>
)

export default connect(
  (state, props) => ({
    user: get(state, ['user', props.userId])
  })
)(User)
```