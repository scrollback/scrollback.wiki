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
  timezone: integer,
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
