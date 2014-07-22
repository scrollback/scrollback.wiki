These options can be specified as properties of the embed config object (the one that is defined as `window.scrollback = { … };` in your embed code. The following properties are available:

### container ###

The id of a DOM element to put the scrollback widget into. Any existing content within it will be removed. If 'container' is not specified, scrollback will appear as a floating widget that can be minimized.

### position ###

Can be "top", "bottom", "left", "right", "center", "middle", a combination (like "bottom right"), or "custom". Specifies where on the page the floating scrollback widget should be placed. Default is "bottom right". If "custom", no positioning CSS is added and the website is expected to manage the widget positioning.

### minimize ###

Boolean. If floating, specifies whether scrollback should start minimized.

### room ###

Specifies a room to display in the embed. If the room does not exist or if it is not permitted to be embedded on this domain, appropriate error messages will be shown.

### thread ###

Specifies a thread to display in the embed. This can be a website-specific identifier, and it will be hashed with the room name as salt to obtain a globally unique thread id. If no such thread exists, one will be created automatically.

### nick ###

Pseudo Single Sign On: Suggests a nickname for the current user, which will be assigned if they would otherwise have an auto-generated nickname. This option will have no effect if the user is signed into Scrollback, has manually chosen a nickname (even on another website) or was assigned a nickname due to another website’s suggestion.

In the latter two cases only occur if the user loads your site while another tab with scrollback (on another website) is also open.

### jws ###

Single Sign On: Provides an *assertion* containing the email address of the current user in the form of a JSON Web Signature (JWS), which must be generated and cryptographically signed on the server-side. This will sign the user into Scrollback using that email address. If no account with that email address exists, one will be created automatically. If the user is already signed in using some other account, they will be prompted to pick an account to continue with.

This option is only enabled for whitelisted domains, and additionally has the following restrictions:

1. A user who has signed in using jws can only talk in rooms embedded on the website. If they navigate to any other room or to other parts of the scrollback such as the user preferences screen, they will be prompted to sign in using facebook or persona.

2. Users may whitelist or blacklist websites that may sign them in. If the website is neither whitelisted nor blacklisted by the user, sign in will succeed but the user will receive an email informing them that their account was signed into from this website. The email will contain links to help the user add this site to the whitelist or blacklist.

3. If a new user account is created due to this feature, the website will be automatically added to the whitelist for that user, and the user will receive an email welcoming them to scrollback and informing them about all the sign-in options.

Implementing SSO using JWS. Email us at integrate@scrollback.io to obtain a shared HMAC_SHA256 key. Keep it secure: do not check it into version control or put it in a public folder. Use it to generate a JWS token on the server with a JWT library for your language. The header should be `{ "alg": "HS256", "typ": "JWS" }` and the payload should be:

```json
{ "iss": "<issuing website's domain>",
  "sub": "<email address of user>",
  "aud": "scrollback.io",
  "iat": "<time of issue; unix timestamp>"
  "exp": "<time of expiry; unix timestamp>" }
```
Note that an aud containing scrollback.io and a reasonable iat OR exp are mandatory. After running it through your JWS generation library (along with the shared key), you might get a string like `eyJ…CJ9.eyJ…Mn0.vuq…jR0` (ellipses show omitted characters). This can be used as the value of the jws option.

### createRoomLike ###

Create a new room (with id and name from the room property) and copy the description, picture and settings from the room specified here. This only works if this domain has been whitelisted to create rooms by Scrollback, and no room with that id currently exists.