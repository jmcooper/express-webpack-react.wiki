# Creating an Express Server (Cont.)
Go back to [[Create NewRelic Middleware|Create Logger Middleware]] | Continue on to [[Create HandleUnauthorized Middleware]]

### Create NewRelic Middleware
Since we're in the middleware folder, let's create a few more middlewares we'll need. We'll start with the NewRelic middleware. NewRelic is a service that let's view, measure, and alert on the health of your system. It is a paid product so you'll need a license key to use it, if you don't want to uses NewRelic you can skip this step. To use it, we're going to create another middleware like we did with our logger.

This logger middleware was a little obscured to to the `express-bunyan-logger` package that we used. The middleware below looks much more like a traditional middleware. Notice that the functions exported have three parameters: `req`, `res`, and `next` -- that's request, response, and next. `req` is the incoming web request, `res` is the outgoing response that will be sent when this request finishes, and `next` is a function you can call in order to tell Express that everything went as expected in this middleware and Express and it can continue as normal. If you don't call this function, it's kind of like throwing an exception and aborting the rest of the normal flow for this request.

You'll notice we're exporting two functions `injectRequestId()` and `injectControllerName()`. `injectRequestId()` allows us to give NewRelic an Id that identifies this request so that all the logs for this request can be correlated together. `injectControllerName()` allows us to tell NewRelic the entry point for this request so we can have names that make sense to us that represent each of our entry points when we look at the logs.

There are other things we'll use NewRelic for that this middleware doesn't do -- in fact, you may have missed it, but we already used newrelic in the `server/index.js` file we created earlier.  But, we didn't install the newrelic package then, so let's do it now:  
`npm install newrelic --save`

Now go ahead and create a `newrelic.js` file inside the `middleware` folder and paste the code below.  After pasting in this code, continue on to [[Create HandleUnauthorized Middleware]]
```
const config = require('../../config')
const newrelic = config.newRelic.enabled ? require('newrelic') : undefined

function newRelicIsAvailable(res) {
  return !!newrelic
}

function getRequestIdFromResponse(res) {
  return res._headers['x-request-id']
}

module.exports = {
  injectRequestId: function() {
    return function(req, res, next) {
      if (newRelicIsAvailable())
        newrelic.addCustomParameter(
          'x-request-id',
          getRequestIdFromResponse(res)
        )

      next()
    }
  },

  injectControllerName: function(name) {
    return function(req, res, next) {
      if (newRelicIsAvailable()) newrelic.setControllerName(name)
      next()
    }
  },
}
```