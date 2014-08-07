## Goals ##
* Support single-page apps which need to reinitialize Scrollback without reloading the page
* Provide APIs to interact with the Scrollback widget using parent page JS

## Embed the Scrollback API##
```html
<script>document.write('<script src="http'+
(location.protocol=='https:'?'s':'')+
'://scrollback.io/sb.js"><\/script>');</script>
```
The embed script above loads the Scrollback API onto the page and creates a global function, scrollback. Call this to initialize the widget.

## Creating a widget ##
This shows all the options, even inconsistent ones.
```html
<script>
	var widget = scrollback ({
		/** iframe positioning **/
		form: "toast",
		minimize: true,
		container: 'scrollback-container', // for form=canvas
		showrooms: false,
		showthreads: false,

		room: "hasgeek", // see identifier normalization
		thread: "jsfoo-express-jade-nodejs-workshop", // see identifier normalization
		time: 1402877428,

		nick: "jace",
		jws: "eyJ…CJ9.eyJ…Mn0.vuq…jR0" // For single sign-on, see below.
	});
</script>
```
All the properties of the settings object are optional. The returned widget can be used to make other API calls.

## Identifier normalization ##

## Widget API ##
**TODO: security review**

The Widget API provides fine grained control but should be unnecessary for most use cases.

### widget#getState(callback) ###
Retrieves the current room, thread, timestamp, dialog, tab or view. The callback receives one parameter, the navigation state.
Security: Room

### widget#setState(navigationState) ###
Moves to the specified room, thread, timestamp, dialog, tab or view.
Security: None

### widget#onNavigate(callback) ###

### widget#join(callback) and widget#part(callback) ###
Makes the current user a follower of the current room or has them leave it.


## Security Model ##
- The domain of the is verified using challenge-respose via origin-restricted inter-iframe messaging, i.e. the domain can be spoofed only on browsers under the control of an attacker.
- Rooms can specify a whitelist of domains. Only API calls from whitelisted domains are allowed to perform sensitive actions affecting these rooms.
- Users can whitelist or blacklist domains to "sign in" for them. Only non-blacklisted domains can perform SSO as the user, and sign-in from non-whitelisted domains will cause a notice to be sent to the user. Sensitive actions affecting a user is only allowed from a domain if it signed them in.