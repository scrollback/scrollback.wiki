Scrollback is structured as a collection of loosely coupled "apps" that communicate through what we call chained events.

- [[Event Emitter]]
- [[Objects]]
- [[Messages]]
- [[Queries]]
- [[Apps]]

## Event Emitter ##

The 'core' event emitter exposes two functions:

### on(eventType, listener, priority)

`eventType` is a string, `listener` is a callback function and `priority` can be a number or the name of a 'priority bucket'. Listeners are invoked by inceasing priority; priority buckets are strings carrying pre-defined values for each event type.

### emit(eventType, payload, callback) ###

`payload` is an object containing data describing the event and `callback` will be invoked when all the listeners have completed or if one of the listeners cancelled the event. `callback` receives two arguments, `err` and `data`, in the normal Node.js pattern.

### Event types ###

Events can be broadly classified into those that write data, known as Messages, and those that read data, known as Queries. See below for the full list of messages and queries.

### How it works ###

When an event is emitted, the highest priority listener is invoked with two arguments: the `payload` passed to `emit()` and a function `done`. The listener may carry out asynchronous functions and modify the payload object itself before calling `done` to signal completion.

The `done` function can be invoked with zero, one or two arguments:
1. **done()** - continue processing the next listener. If all listeners are completed, return the payload to the `emit` callback.
2. **done(error)** - cancel the event and return the error to the `emit` callback immediately.
3. **done(true, results)** - called by query listeners, this signals that the query results have been retrieved. It cancels downstream listeners and returns the results to the `emit` callback immediately, passing 'null' as the error argument.

## Objects ##

Objects in scrollback can be broadly divided into those that represent persistent, stateful entities such as users and rooms, those that represent state transitions (messages), and those that represent queries for data. Messages and queries are passed as `payload` objects while emitting events.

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

Users and rooms are connected through permanent 'member' and temporary 'occupant' relationships, which can be used to query the database. For example, a query can be used to get a list of occupants of a given room. When querying through relationships, additional properties representing the relationship may become available.

```javascript
  since: timestamp, /* date and time of joining or entry */
  role: string(owners|moderators|followers|follow_requested|follow_invited|none|banned)
```

### Sessions ###

Session objects *belong* to gateway apps, are not sent between apps, and therefore do not have a uniform schema. Nevertheless, they must have an 'id' which will be a string prefixed with the name of the app and ':'. See [[Web session schema]]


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

## Messages ##

All messages represent state transitions; Text messages are also entities that can be queried. All messages have some common fields.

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

### Message Types ###

When messages serve as event payloads, the event type and message type must match; i.e. a 'text' event is emitted with a 'text' message as payload, a 'back' event with a 'back' message etc.

 - **text**: A piece of communication from a user to the room
 - **back**/**away**: The sender changes their own presence status in the room
 - **join**/**part**: The sender changes their own affiliation to the room
 - **kick**: The sender removes another user from the room
 - **admit**/**expel**: The sender changes another user's affiliation to the room
 - **room**/**user**: The sender changes room configurations / users preferences
 - **edit**: The sender modifies an existing text message
 - **init**: The sender initializes a new session or changes an existing one

All messages except `init` and `user` are sent to a room and may be forwarded to all its occupants and followers. Init and user messages are sent to the special endpoint 'me', and represent changes to the current user's session or account.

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

**Kick**
```javascript
  ref:  id /* The user being kicked */
  text: string /* optional */
```

**Admit/Expel**
```javascript
  ref:  id /* The user being admitted or expelled */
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
An init message is generated by interactive 'gateway' apps, to signal the creation or update of a user session. Other apps, such as  storage apps, are responsible for adding the other properties.

## Queries ##

In query objects, all fields are optional (although you have to provide at least one).

### getTexts ###

```javascript
{
  to: id,
  label: string,
  since: timestamp,
  until: timestamp,
}
```
Returns an array of Text Messages, sorted by time. If neither since nor until are provided, the most recent messages are returned.

### getLabels ###

```javascript
{
  room: id,
  since: timestamp,
  until: timestamp
}
```
Returns an array of Labels, sorted by time.

### getRooms/getUsers ###

```javascript
{
  id: string,
  identity: string /* a full identity string or just the 'app' part */
}
```
Returns an array of Rooms or Users.