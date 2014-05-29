Common fields in all queries include:

```javascript
{
  id: string, /* a unique query ID */
  type: (getTexts|getThreads|getSessions|getRooms|getUsers),
  session: string, /* the session ID */
  resource: string, /* the resource (gateway specific identifier) */
  user: User /* loaded by the entity loader; if room is also loaded, should have role properties. */
  room: Room /* optional; loaded if a to property exists */
}
```

Other than that, specific query may have one of these properties:

### getTexts ###

```javascript
{
  to: id,
  label: string,
  time: timestamp,
  before: integer,
  after: integer,
  q: string
}
```
Returns an array of Text Messages, sorted by time. If neither since nor until are provided, the most recent messages are returned.

### getThreads ###

```javascript
{
  to: id,
  time: timestamp,
  before: integer,
  after: integer,
  q: string /* a search string */
}
```
Returns an array of Threads, sorted by time.

### getRooms/getUsers ###

```javascript
{
  ref: string,
  identity: string, /* a full identity string or just the 'app' part */

  memberOf: string, /* users only */
  occupantOf: string, /* users only */
  hasMember: string, /* rooms only */
  hasOccupant: string, /* rooms only */
  timezone: {gte: number, lte: number}, /*users only*/
  role: string     /* only for memberOf/hasMember queries; default: all except 'banned' */
  time: timestamp, /* for memberOf, occupantOf, hasMember, hasOccupant only */

  created: timestamp,
  before: integer, /* only queries with time or created */
  after: integer,
  q: /* a search string */
}
```
Returns an array of Rooms or Users. Example: `core.emit('getRooms', {}, handleResponse);`

### getSessions ###

```javascript```
{
  ref: string
}
```
Returns an array of session objects.