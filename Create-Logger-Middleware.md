# Creating an Express Server (Cont.)  
Go back to [[Create a Logger|Create a Logger]] | Continue on to [[Create NewRelic Middleware|Create New Relic Middleware]] 

### Create Logger Middleware  
What's middleware? Basically middleware is a bit of code that can be easily inserted into the execution flow of an Express webserver request. In other words, if I have a GET endpoint that returns data, I could inject a logger middleware into the middle of that request so that it does the logging and then continues on with it's normal business.  You'll see how to do this in soon when we setup our express app.

The code below uses the `express-bunyan-logger` package, so let's install that:  
`npm install express-bunyan-logger --save`

This code also isn't very interesting, so I'm not going to describe it. Feel free to dig into it if you'd like, just know that we'll use this middleware later to handle all our logging needs.

Create a `middleware` folder inside the `server` folder and then paste the code below into a new `logger.js` file inside that folder.  Once you've pasted in the code below, continue on to [[Create NewRelic Middleware|Create New Relic Middleware]].
```
'use strict'

const path = require('path')
const fs = require('fs')
const expressBunyan = require('express-bunyan-logger')
const bunyan = require('bunyan')

function serializeRequest(req) {
  if (!req || !req.connection) return req

  req.headers['x-forwarded-for'] =
    req.headers['x-forwarded-for'] || req.connection.remoteAddress

  return {
    method: req.method,
    url: req.url,
    headers: req.headers,
    remoteAddress: req.connection.remoteAddress,
    remotePort: req.connection.remotePort,
  }
}

module.exports = function(config) {
  try {
    fs.statSync(config.logDir)
  } catch (e) {
    fs.mkdirSync(config.logDir)
  }

  return expressBunyan({
    name: config.webLogFileName.replace('.log', ''),
    streams: [
      {
        type: 'rotating-file',
        period: '1w',
        count: 3,
        level: config.logLevel,
        path: path.join(config.logDir, config.webLogFileName),
      },
      {
        level: config.logLevel,
        stream: process.stdout,
      },
    ],
    serializers: {
      err: error => Object.assign({}, error, bunyan.stdSerializers.err(error)),
      req: serializeRequest,
      res: bunyan.stdSerializers.res,
    },
  })
}
```
