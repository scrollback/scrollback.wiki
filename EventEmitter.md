Like regular event emitters, there is a constructor and two functions: `on` and `emit`.

## on(event: string, priority:string, listener: function) ##

This works just like regular event emitters, except 'priority' which is a string that is used to determine the order in which listeners are invoked. The priority classes for each event type are supplied in the constructor.

### listener: function(request: object, proceed: function)

The listeners get an request object, and a proceed function to call when it's done. It can modify the request object (add/remove properties) before calling proceed, in which case its changes will be seen by subsequent listeners.

**proceed: function(err: any, response: any)**

Err can be:
 1. any falsy value: Passes execution to the next handler(s). Response is ignored.
 2. boolean true: This listener has successfully fulfilled a request, further handlers are not executed.
 3. any other value: An error condition occurred, Response is ignored, further handlers are not executed.

## emit(event: string, request: object, callback: function) ##

### callback(err: any, data: function) ###

err is null if the event was handled correctly. Depending on how the listeners proceeded, data might be the modified request object (case 1 and 3 above) or the response object (case 2 above).

