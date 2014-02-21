Actions represent state transitions; The text action is also an entity that can be modified and queried. All actions have some common fields.

```javascript
{
  id:   string, // guid
  type: string(text|back|away|join|part|admit|expel|room|user|edit|init),
  from: id,
  to:   id, /* always "me" for user and init actions */
  user: User,
  room: Room, /* not defined for user and init actions */
  time: timestamp,
  session: string /* the session id */
}
```

### Action types ###

Actions serve as event payloads, i.e. a 'text' event is emitted with a 'text' action as payload, a 'back' event with a 'back' event etc. On the client, the 'text' event can be the payload for both the 'text-up' and 'text-down' events, 'back' for 'back-up' and 'back-down' events, etc.

 - **text**: A piece of communication from a user to the room, both action and object
 - **back**/**away**: The sender changes their own presence status in the room
 - **join**/**part**: The sender changes their own affiliation to the room
 - **admit**/**expel**: The sender changes another user's affiliation to the room
 - **room**/**user**: The sender creates or modifies a room/user account
 - **edit**: The sender modifies an existing text object
 - **init**: The sender initializes a new session or changes an existing one

All actions except `init` and `user` are sent to a room and may be forwarded to all its occupants and followers. Init and user actions are sent to the special endpoint 'me', and represent changes to the current user's session or account.

Depending on the action type, other fields may be present.

### Text
```javscript
  text:   string,
  mentions: [string],
  labels: {"id:title": score},
  editInverse: [ {text: string, labels: {"id:title": score or null} }, ... ]
```
Labels are specified using the string 'labelid:title-with-hyphens'. Label scores are numbers.

Edit inverse is an array of "undo" operations that reverses the edits that have been made on this text. Undo objects may have "text" and/or "label" properties. Text is the content it had before the corresponding edit was performed; Labels is a hash of labels that were changed in the edit, and contain the scores corresponding to each label before the edit. If the label was added by the edit, i.e. it did not exist previously, its value in the undo object will be null.

### Back/Away
```javascript
  text: string /* optional */
```

### Join/Part
```javascript
  role: (owners|moderators|followers|follow_requested|none) /* optional */
  text: string /* optional */
```

### Admit/Expel
```javascript
  ref:  id /* The user being admitted or expelled */
  role: (owners|moderators|followers|follow_invited|none|banned) /* optional */
  text: string /* optional */
  expires: timestamp /* optional; reverse this admit/expel after this timestamp */
```

### Room/User
```javascript
  old: Room/User /* the old room or user, loaded by entity-loader; The 'room' or 'user' property will contain new data. */
```

### Edit
```javascript
  ref:    id,
  text:   string,
  labels: {labelId: score}
```

### Init

```javascript
  suggestedNick: string, /* a suggested nickname for this user */
  old: User, /* the guest user; 'user' will be populated with the logged in user's info */
  occupantof: [Room],
  memberof: [Room],
  auth: { app: { /* app-specific identity information */ } },
  origin: { /* session origin object; see Session object for schema */ }
```
An init action is emitted by interactive 'gateway' apps, to signal the creation or update of a user [session](Objects#sessions). Other apps, such as  storage apps, are responsible for adding the other properties.
