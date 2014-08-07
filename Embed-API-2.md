**This specification is a work in progress. None of it has been implemented yet and features may be changed or removed completely without warning.**

## Goals ##
* Support single-page apps which need to reinitialize Scrollback without reloading the page
* Provide APIs for the parent page to interact with the Scrollback widget

## Embed the Scrollback API##
```html
<script>document.write('<script src="http'+
(location.protocol=='https:'?'s':'')+
'://scrollback.io/sb.js"><\/script>');</script>
```
The embed script above loads the Scrollback API onto the page and creates a global function `scrollback`. Call this with some options to create a widget.

## Creating a widget ##
This shows all the options, even inconsistent ones.
```html
<script>
	var widget = scrollback ({
		/** widget position **/
		form: "toast",
		minimize: true,
		container: 'scrollback-container', // for form=canvas

		/** widget options **/
		showrooms: false,   // can also be true or an array of rooms
		showthreads: false, // or true
		showinfo: false,    // or true
		showpeople: false,  // or true
		showsearch: false,  // or true
		alertSound: false,  // or true
		alertTitle: false,  // or true

		/** initial navigation state (see page) **/
		room: "hasgeek",    // see identifier normalization
		thread: "jsfoo-express-jade-nodejs-workshop",
		time: 1402877428,

		/** single sign-on **/
		nick: "jace",
		jws: "eyJ…CJ9.eyJ…Mn0.vuq…jR0" // See single sign-on
	});
</script>
```
All the properties of the settings object are optional. The returned `widget` object can be used to make other API calls.

Some of the options above are explained in more detail in [[Navigation State]], [[Identifier Normalization]], [[Single Sign-On]]

## Widget API ##
**TODO: security review**

The Widget API provides fine grained control but should be unnecessary for most use cases. It provides four primary groups of functionality: navigation, single sign on, following rooms and widget control.

This API is not yet designed to provide access to the content of rooms.

### widget#navigation([navState: object]) ###
Gets and sets the navigation state object containing the current room, thread, timestamp, dialog, tab or view.
Security: Room for get, None for set.

### widget#following([room: string,][value: boolean]) ###
Gets and sets whether the current user is following the current or specified room.
Security: Room and User for both get and set.

### widget#signin(authTokens: object or false) ###
Perform signin. To sign out, call with false.
Security: User

### widget#options([options: object]) ###
Gets and changes widget settings, like showing and hiding components or changing notification settings.
Security: None

## Security Model ##
- The origin of the calling code is verified using origin-restricted inter-iframe messaging, i.e. the domain can be spoofed only on browsers under the control of an attacker.
- **Room**: Rooms can specify a whitelist of domains. Only API calls from whitelisted domains are allowed to perform sensitive actions affecting these rooms.
- **User**: Users can whitelist or blacklist domains to "sign in" for them. Only non-blacklisted domains can perform single sign-in as the user, and sign-in from non-whitelisted domains will cause a notice to be sent to the user. Sensitive actions affecting a user is only allowed from a domain if it signed them in.