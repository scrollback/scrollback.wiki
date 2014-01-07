A list of apps and the events they listen to.

### validator ###
Ensures that messages are well-formed and guards against code injection attacks.
Listens to: all messages

### entity-loader
Loads the user and room entities 

### authorizer ###
Ensures that the message sender has the appropriate permissions to take the specific action.
Listens to: all messages

### browserid-auth ###
Handles the server side validation for user authentication using Mozilla Persona.
Listens to: Init

### threader ###
Using an external Java process, it detects conversations and labels messages accordingly.