# Creating an Express Server
Go back to [Getting Started](https://github.com/jmcooper/express-webpack-react/wiki) | Continue to [[Create Configuration|Create Config]]

_We want to create an express server that will serve our the react app and static resources. This isn't an express app for hosting the API our react app will use, this is to actually host and serve up our react SPA._

_Note:_ You might wonder why we wouldn't just use create-react-app or why we're including an express server instead of just hosting our react app on an existing webserver.  The reason: Serving your app from your own express app gives you lots of flexibility to do a lot of server-side work such as server-side authentication, pre-loading data to be served with your SPA, etc.

### Create the starting point for the server
In your application root directory, create a `server` directory.

Now create an index.js file and paste into it the content at the bottom of this page.

The important part of the code below is this:
```
const server = app.listen(config.server.port, config.server.host, function() {
  logger.info(`Listening at http://${config.server.host}:${config.server.port}`)
})
```
The `app` is the express app that is setup in app.js which we'll create next. The rest of the code below is just for graceful handling of server shutdowns and ahndling uncaught exceptions and promise rejections.

You'll also notice some imports here that don't exist yet.  We'll create them next. 

Go ahead and paste this code into `server/index.js` and then continue on to [[Create Configuration|Create Config]]:
```
'use strict'

import config from '../config'
import logger from './util/logger'
import app from './app'

const SHUTDOWN_DELAY_WHILE_LOG_WRITES_FINISH = 15

killProcessOn('uncaughtException')
killProcessOn('unhandledRejection')

process.on('SIGINT', gracefulShutdown)
process.on('SIGTERM', gracefulShutdown)

const server = app.listen(config.server.port, config.server.host, function() {
  logger.info(`Listening at http://${config.server.host}:${config.server.port}`)
})

function gracefulShutdown() {
  logger.info('attempting graceful shutdown...')
  return shutdownServer().then(() =>
    setTimeout(() => process.exit(0), SHUTDOWN_DELAY_WHILE_LOG_WRITES_FINISH)
  )
}

function killProcessOn(eventName) {
  process.on(eventName, function(err) {
    logger.fatal(err, eventName)

    if (config.newRelic.enabled) alertNewRelicOfCrash(err, crash)
    else crash()
  })
}

function alertNewRelicOfCrash(err, done) {
  var newRelic = require('newrelic')

  newRelic.noticeError(err, { crash: true })

  logger.info('Sending Errors to New Relic')
  newRelic.agent.harvest(function() {
    logger.info('New Relic Send Complete, Crashing Process')
    done()
  })
}

function crash() {
  setTimeout(() => process.exit(1), SHUTDOWN_DELAY_WHILE_LOG_WRITES_FINISH)
}

function shutdownServer() {
  logger.info('attempting to close the http server...')
  return new Promise((resolve, reject) => {
    let timeout = setTimeout(() => {
      logger.info(
        `The http server still has not closed after ${
          config.server.shutdownTimeout
        } milliseconds. This is likely because of sockets still being open. Proceeding with a forced shutdown.`
      )
      resolve()
    }, config.server.shutdownTimeout)

    server.close(function() {
      clearTimeout(timeout)
      logger.info('http server closed gracefully')
      resolve()
    })
  })
}

module.exports = server
```

Go back to [Getting Started](https://github.com/jmcooper/express-webpack-react/wiki) | Continue to [[Create Configuration|CreateConfig]]
