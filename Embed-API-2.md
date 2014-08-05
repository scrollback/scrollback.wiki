## Goals ##
* Support single-page apps which need to reinitialize Scrollback without reloading the page
* Provide APIs to interact with the Scrollback using parent page JS

## Embed ##
```html
<script>document.write('<script src="http'+(location.protocol=='https:'?'s':'')+'://scrollback.io/sb.js"><\/script>');</script><script>
	scrollback.init({
		form: "toast",
		display: {
			minimize: true,
			rooms: false,
			threads: false
		},

		room: "hasgeek",
		thread: "jsfoo-express-jade-nodejs-workshop",
		time: 1402877428,

		nick: "jace",
		jws: "eyJ…CJ9.eyJ…Mn0.vuq…jR0"
	});
});
</script>
```