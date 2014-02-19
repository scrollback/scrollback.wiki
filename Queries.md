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
Returns an array of Rooms or Users. Example: `core.emit('getRooms', {}, handleResponse);`

### getSessions ###

```javascript```
  id: string
```
Returns an array of session objects.