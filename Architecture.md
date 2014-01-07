Scrollback is structured as a collection of loosely coupled "apps" that communicate through what we call chained events. Understanding the [[EventEmitter]] would be a good place to start.

## Object Schema ##

Objects in scrollback can be broadly divided into those that represent persistent, stateful entities such as users and rooms, those that represent state transitions (messages), and those that represent queries for data. Objects that represent state transitions are called [[messages]].

### Users and rooms ###

```javascript
{
  id:      string, /* human readable */
  description:    string,
  type:    string(user|room),
  picture: url:string,
  identities: [string], /* alternate 'ids' for lookup */
  sessions: [string],   /* active session ids */
  params: {
    app1: { /* app-specific configuration */ },
    app2: { /* app-specific configuration */ }
  }
}
```

When querying rooms or users through 'member' or 'occupy' relationships, additional properties may become available.

```javascript
  since: timestamp,
  role: string(owners|moderators|followers|follow_requested|follow_invited|none|banned) /* member */
```

### Sessions ###

Session objects *belong* to gateway apps, are not sent between apps, and therefore do not have a uniform schema. Nevertheless, they must have an 'id' which will be a string prefixed with the name of the app and ':'. See [[Web session schema]]

### Messages ###

All messages represent state transitions, but some (currently just 'text') are also entities, that can be queried. All messages have some common fields:

```javascript
{
  id:   string, // guid
  type: string(text|back|away|join|part|kick|admit|expel|room|user|edit|init),
  from: id,
  to:   id,
  time: timestamp,
  session: string /* the session id */
}
```

**Message Types**

 - **text**: A piece of communication from a user to the room
 - **back**/**away**: The sender changes their own presence status in the room
 - **join**/**part**: The sender changes their own affiliation to the room
 - **kick**: The sender removes another user from the room
 - **admit**/**expel**: The sender changes another user's affiliation to the room
 - **room**/**user**: The sender changes room configurations / users preferences
 - **edit**: The sender modifies an existing text message
 - **init**: The sender initializes a new session or changes an existing one

Depending on the message type, other fields may be present.

**Text**
```javscript
  text:   string,
  labels: {id_title: score}
```
Labels are specified using the string 'labelid:title-with-hyphens'. Label scores are numbers.

**Back/Away**
```javascript
  text: string /* optional */
```

**Join/Part**
```javascript
  role: (owners|moderators|followers|follow_requested|none) /* optional */
  text: string /* optional */
```

**Admit/Expel**
```javascript
  ref:  id
  role: (owners|moderators|followers|follow_invited|none|banned) /* optional */
  text: string /* optional */
```

**Room/User**
```javascript
  room: Room /* or user: User; optional */
  old: Room/User /* may be null */
```

**Edit**
```javascript
  ref:    id,
  text:   string,
  labels: {labelId: score}
```

**Init**

```javascript
  nick: string,
  user: User,
  occupantof: [Room],
  memberof: [Room],
  auth: { app: { /* app-specific identity information */ } }
```

### Labels ###

The title will be part of URLs and will be transformed into headings, etc.

```javascript
{
  id: string,
  room: string,
  title: string,
  startTime: timestamp,
  endTime: timestamp
}
```

### Query objects ###

In query objects, all fields are optional (although you have to provide at least one).


**Messages query**

```javascript
{
  from: id,
  to: id,
  time: timestamp,
  before: integer,
  after:  integer
}
```

**Labels query**

**Rooms/users query**

```javascript
{
  id: string
}
```