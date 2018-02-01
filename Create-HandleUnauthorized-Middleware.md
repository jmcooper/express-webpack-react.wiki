# Creating an Express Server (Cont.)
Go back to [[Create NewRelic Middleware]] | Continue on to [[Create HandleServerError Middleware]]

### Create HandleUnauthorized Middlewre
We need three middlewares for handling various error conditions.  Let's start with the middleware that will handle `401 - Unauthorized` errors.

In the `middleware` folder create a file named `handle-unauthorized.js`.  Then, let's start by importing a few things we need:  
```
const qs = require('qs')

const config = require('../../config')
const { getStatusFromError } = require('../utils/error-status')
```

That `utils/error-status` file doesn't exist yet, we'll create that below, but it's just a little util for getting the status code from an http error.

Next add these two functions which redirect to the login url if a 401 error is received. If a 401 error is not received, this middleware just calls `next()` and does nothing.:  
```
function handleUnauthorized(err, req, res, next) {
  if (getStatusFromError(err) !== 401) return next(err)

  redirectToLogin(req, res)
}

function redirectToLogin(req, res) {
  const queryString = qs.stringify({
    redirectTo: config.baseUrl + req.originalUrl,
  })

  const loginUrl = config.auth.signinUrl + '/?' + queryString
  res.redirect(loginUrl)
}
```

Finally, we just need to export that `handleUnauthorized` function:  
`module.exports = handleUnauthorized`

Now, in the `utils` folder, create an `error-status.js` file and paste in the snippet below. Then continue on to  [[Create HandleNotFound Middleware]].
```
'use strict'

const qs = require('qs')

const config = require('../../config')
const { getStatusFromError } = require('../utils/error-status')

function handleUnauthorized(err, req, res, next) {
  if (getStatusFromError(err) !== 401) return next(err)

  redirectToLogin(req, res)
}

function redirectToLogin(req, res) {
  const queryString = qs.stringify({
    redirectTo: config.baseUrl + req.originalUrl,
  })

  const loginUrl = config.auth.signinUrl + '/?' + queryString
  res.redirect(loginUrl)
}

module.exports = handleUnauthorized
```
