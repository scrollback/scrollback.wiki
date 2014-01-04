Scrollback is structured as a collection of loosely coupled "apps" that communicate through what we call chained events. Understanding the [[EventEmitter]] would be a good place to start.

## Object Schema ##

Objects in scrollback can be broadly divided into those that represent persistent, stateful entities such as users and rooms, those that represent state transitions (messages), and those that represent queries for data. Objects that represent state transitions are called [[messages]].

### [Users and rooms](Rooms) ###

```javascript
{
  /* Mandatory fields */
  id:      string, /* human readable */
  description:    string,
  type:    string(user|room),
  picture: url:string,

  /* Optional fields */
  identities: [string], /* alternate 'ids' for lookup */
  followers:  [id or User], /* affiliation */
  following:  [id or Room],
  occupants:  [id or User], /* presence */
  occupying:  [id or Room],
  labels:     {id: score},
  messages:   [id or TextMessage],
  owner:      id or User,
  params: {
    app1: { /* app-specific configuration */ },
    app2: { /* app-specific configuration */ }
  }
}
```

### [[Messages]] ###

All messages represent state transitions, but some (currently just 'text') are also entities, that can be queried. All messages have some common fields:

```javascript
{
  id:   string, // guid
  type: string(text|back|away|join|part|nick|room),
  from: id,
  to:   [id],
  time: timestamp 
}
```

**Message Types**
 - **text**: A piece of communication from a user to the room
 - **back**, **away**: The sender changes their own presence status in the room
 - **join**, **part**: The sender changes their own affiliation to the room
 - **kick**: The sender removes another user from the room
 - **admit**, **expel**: The sender changes another user's affiliation to the room
 - **room**, **user**: The sender changes room configurations / users preferences
 - **edit**: The sender modifies an existing text message

The message type formerly known as `nick` is replaced with "user".

Depending on the message type, other fields may be present.

**Text**

```javscript
  text:   string,
  labels: {id: score}
```

**Room/User**
```javascript
  room: Room /* or user: User; optional */
  auth: {
    app: { /* app-specific configuration */ }
  }
```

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
  role: (owners|moderators|followers|follow_invited|none|banned) /* optional */
  text: string /* optional */
```

**Edit**
```javascript
  edits:  message,
  text:   string,
  labels: {id: score}
```

## Labels ##

```javascript
{
  id: string,
  title: string
}
```

## Query objects ##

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