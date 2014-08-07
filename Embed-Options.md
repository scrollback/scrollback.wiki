These options can be specified as properties of the embed config object (the one that is defined as `window.scrollback = { … };` in your embed code. The following properties are available:

### position ###

Can be "top", "bottom", "left", "right", "center", "middle", a combination (like "bottom right"), or "custom". Specifies where on the page the floating scrollback widget should be placed. Default is "bottom right". If "custom", no positioning CSS is added and the website is expected to manage the widget positioning.

Note that if there's an element with the id "scrollback-container" on the page, Scrollback will appear within it and this property will have no effect.

### minimize ###

Boolean. Specifies whether scrollback should start minimized (only has effect if there is no scrollback-container on the page)

### room ###

Specifies a room to display in the embed. If the room does not exist or if it is not permitted to be embedded on this domain, appropriate error messages will be shown.

### thread ###

Specifies a thread to display in the embed. This can be a website-specific identifier, and it will be hashed with the room name as salt to obtain a globally unique thread id. If no such thread exists, one will be created automatically.

### nick and jws ###
See [[Single Sign-On]]

### createRoomLike ###

Create a new room (with id and name from the room property) and copy the description, picture and settings from the room specified here. This only works if this domain has been whitelisted to create rooms by Scrollback, and no room with that id currently exists.