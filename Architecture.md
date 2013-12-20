Scrollback is structured as a collection of loosely coupled "apps" that communicate through what we call chained events. Understanding the [[EventEmitter]] would be a good place to start.

## Object Schema ##

Objects in scrollback can be broadly divided into those that represent persistent, stateful entities such as users and rooms, those that represent state transitions (messages), and those that represent queries for data. Objects that represent state transitions are called [[messages]].

### [Users and rooms](Rooms) ###

```javascript
{
  /* Mandatory fields */
  id:      string, /* human readable */
  name:    string,
  type:    string(user|room),
  picture: url:string,

  /* Optional fields */
  identities: [string], /* alternate 'ids' for lookup */
  followers:  [id or User], /* affiliation */
  following:  [id or Room],
  occupants:  [id or User], /* presence */
  occupying:  [id or Room],
  labels:     [id or Label],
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
  from: id or User,
  to:   [id or Room],
  time: timestamp 
}
```

Depending on the message type, other fields may be present.

**Text**

```javscript
  edits:  id or TextMessage
  text:   string,
  labels: [id or Label]
```

**Nick**

**Room**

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