This is a non-exhaustive list; more apps are constantly being added.

## Current apps ##

### anti-flood ###
Guards against denial-of-service attacks
- Listens to: all messages and queries
- Throws: ERR_FLOOD

### validator ###
Ensures that requests are well-formed and guards against code injection attacks.
- Listens to: all messages and queries
- Injects: any missing property
- Throws: ERR_BAD_MESSAGE, ERR_BAD_QUERY

### entity-loader
Loads the user and room entities for messages
- Listens to: all messages
- Emits: users, rooms queries
- Injects: user, room

### authorizer ###
Ensures that the message sender has the appropriate permissions to take the specific action.
- Listens to: all messages, queries
- Throws: ERR_NOT_ALLOWED

### browserid-auth ###
Handles the server side validation for user authentication using Mozilla Persona.
- Listens to: init
- Emits: users queries
- Injects: user
- Throws: ERR_BAD_CREDENTIALS, ERR_NEW_USER

### anti-abuse ###
Uses heuristics to determine if a message might be abusive.
- Listens to: text
- Throws: ERR_ABUSE

### threader ###
Using an external Java process, it detects conversations and labels messages accordingly.
- Listens to: text
- Injects: labels

### http ###
Handles the websockets endpoint and http requests, maintains sessions, sends outgoing messages.
- Listens to: all messages
- Emits: all messages and queries

### irc ###
Handles the websockets endpoint and http requests, maintains sessions, sends outgoing messages.
- Listens to: all messages
- Emits: most messages; rooms query (on init)

### email ###
Sends out daily digests, welcome emails and "you've been mentioned" emails.
- Listens to: text, back, away messages

### twitter ###
Watches topics on twitter and emits messages when an interesting tweet happens.
- Listens to: all messages
- Emits: text messages; rooms query (on init)

### admin-notifier ###
Sends emails to the scrollback team when interesting things happen (e.g. new deployments).
- Listens to: back, room messages

### redis-storage ###
Stores a cache of rooms and users.
- Listens to: all messages and queries

### leveldb-storage ###
Stores messages, maintains rooms and users, handles queries.
- Listens to: all messages and queries
- Throws: ERR_DATABASE (for queries only)

## Deprecated apps ##

- mysql storage apps
- the *ban plugins -> anti-abuse
- the *validation plugins -> validator