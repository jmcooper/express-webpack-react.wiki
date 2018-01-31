# Creating an Express Server (Cont.)
Go back to [[Create an Express App|Create an Express App]] | Continue on to [[Create an Index View]]

### Create a Router
In the last step we created an express app that imported a router we hadn't yet created, so let's create that now. The router will define all endpoints for our server. Since this is a server for a single-page app, there's really just one key route -- the one that serves our index file.  We'll create that plus a couple others we'll use.

First we need to import a few things:  
```
import express from 'express'
import path from 'path'

import config from '../config'
import newRelicMiddleware from './middleware/newrelic'
```

Then, if New Relic is enabled we need to get an instance of `newrelict` to pass to our view later on:  
`const newRelic = config.newRelic.enabled ? require('newrelic') : undefined` 

Now we just need to create an express router:  
`const router = express.Router()`

Next we just need to tell our router to serve the static files (js, css, images) that will be created by our webpack build process. When we setup webpack, it will publish the files to the directory we configured at `config.assets.publicDir`.  This is really just for when we run the server in development mode since we'll get the assets from a CDN in production.  Anyhow, go ahead and add this line to allow our server to serve our local assets:  
`router.use('/assets', express.static(config.assets.publicDir))`

Now we'll configure a route for when our user logs out. This will actually be a redirect because we're going to let a different system handle authorization for us. Notice that we're also injecting our New Relic middleware so that, in New Relic, we can see the traffic that hits this endpoint.  
```
router.get(
  '/signout',
  newRelicMiddleware.injectControllerName('Signout'),
  function(req, res) {
    res.redirect(config.auth.signoutUrl)
  }
)
``` 

It's handy to have a URL that you can hit in order to test your error handling and logging. So we'll create an endpoint that just throws an error so we can test that:  
```
router.get('/test500', (req, res, next) => {
  next(new Error('This is a fake error for testing the 500 error page.'))
})
``` 

Ok, now for the real meat of our router. This next endpoint will handle all other requests, and regardless of what the URL is at this point (notice it is using `*` for the url), it will return the main `index.html` file that contains our react SPA. You'll notice that it is calling `res.render`, this is how we tell Express to render a view using the view engine we already configured (`pug').  Notice that the render function takes two parameters: The first is the name of of the view and the second is an object that contains data that can be rendered in the view by the view template. We're passing in three items for use with analytics tracking: an Adobe DTM url, newrelic, and segment configuration. We're also passing on config for prism which is the UI wrapper that we use at Pluralsight; for your own site you won't need this.  Notice that empty initialState object? That's a place where we could insert some data that we want to be pulled in to our initial redux state. In our view we'll create a global JavaScript variable that we can pull into our redux store when we create it client-side.

```
router.get('*',
  newRelicMiddleware.injectControllerName(`${config.appName}-UI`),
  function(req, res) {
    res.render('index', {
      dtmUrl: config.externalContexts.adobe.dtmUrl,
      newrelic,
      segment: config.segment,
      initialState: {
        //This initialState object can be used to populate Redux state with initial values on app load
      },
      prism: config.prism,
    })
  }
)
```
Ok, our router is all configured, now we just need to export it:  
`module.exports = router`

That's it for configuring our router. Continue on to [[Create an index.html pug template|Create a Pug Template]]
