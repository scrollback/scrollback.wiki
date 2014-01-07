Scrollback is structured as a collection of loosely coupled "apps" that communicate through what we call chained events.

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
