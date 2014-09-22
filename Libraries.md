##Libs##
libs are small pieces of code those are used by multiple modules.
###email.js###
Send email from any module.
```javascript
var email = (new require('../lib/email.js')(email.auth/*email auth*/)); 
```
####functions
  - email.send(from, to, subject, html, callback)

###logger.js###
It provide a single logger for whole application.
It usage ```process.node.env``` variable. ```process.node.env``` should be ```production``` for production and ```dev``` for development. 
```javascript
var log = require('../lib/logger.js');
```
Every log information will be shown in development env.
####functions
  - **log.i(s)** - Info log. Color: ```green```
  - **log(s)** - same as log.i(s).
  - **log.w(w)** - Warn message. Color ```yellow```
  - **log.setEmailConfig(config)** - Sets email configuration to send emails on error. 
     
     ```javascript
        {
            to: "email@example.com",
            from: "example@example.com",
            auth: {
               user: "...",
               pass: "...."
            }
        }
      ```
  - **log.d(d)** - debug message. It can be used to print big JSON objects and will not be logged in production. Color: ```blue```
  - **log.e(e)** - Error message. Email will be sent to ```config.to``` only if it is production. Color: ```red```

Use log.e(e) for critical errors. Example: database errors, validation errors etc.
  
   

