LibSb is a chaining Event Emitter with some additional methods to trigger internal events that are handled by built-in client-side apps.

## Apps ##

### cache ###
Stores information about the current user, their memberships and presence, and the rooms, texts and labels they have seen. Acts as the "storage" app on the client side. Uses LocalStorage.

### socket ###
Establishes and maintains socket connections with the server, takes care of transparently routing actions to the server and triggering callbacks with returned data. Uses sockjs.

### config-manager ###
Server-side apps may inject configuration UI to be displayed in the /room/edit page; This app encapsulates and serves these.

### script-manager ###
Server-side apps may also inject scripts to be executed on the client side. This app manages them.

### interface ###
Provides the public JavaScript interface into libsb. It provides methods that clients can call (in preference to calling `.on()` and `.emit()`.

## Methods ##

### libsb.connect(host) ###
Establishes a socket connection. Host defaults to https://scrollback.io.

### libsb.disconnect() ###
Disconnects.

### libsb.isConnected() ###
Returns immediately with true or false.

### libsb.getTexts(query, cb) ###
Encapsulates a getTexts query. May be served by the cache. Query specifies a time and the number of messages before and after; this may be converted into two queries with 'since' and 'until' when transmitting to the server.

### libsb.watch(query, cb) ###
The query is identical to getTexts


## Events