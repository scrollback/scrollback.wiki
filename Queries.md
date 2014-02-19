All fields are optional in query objects (although you have to provide at least one).

### getTexts ###

```javascript
{
  to: id,
  label: string,
  time: timestamp,
  before: integer,
  after: integer,
}
```
Returns an array of Text Messages, sorted by time. If neither since nor until are provided, the most recent messages are returned.

### getLabels ###

```javascript
{
  room: id,
  time: timestamp,
  before: integer,
  after: integer,
  q: string /* a search string */
}
```
Returns an array of Labels, sorted by time.

### getRooms/getUsers ###

```javascript
{
  id: string,
  identity: string, /* a full identity string or just the 'app' part */

  memberOf: string, /* users only */
  occupantOf: string, /* users only */
  hasMember: string, /* rooms only */
  hasOccupant: string, /* rooms only */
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
  id: string
}
```
Returns an array of session objects.