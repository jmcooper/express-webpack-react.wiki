# Creating an Express Server (Cont.)
Go back to [[Create Environment Config|Create Environment Config]] | Continue on to [[Create Logger Middleware|Create Logger Middleware]] 

### Create a Logger
When we created our `server/index.js`, it imported a logger that didn't exist so let's create that. 

Why are we creating a logger? This logger can be used for two things: To log web traffic (gets, posts, etc); and to log errors when they occur (and they will occur).

I'm not going to go into much detail on this code (because logging is boring), but basically this logger just formats logs in a consumable format for Bunyan and uses Bunyan to log them to the locations specified earlier in our config.

The code below uses the `bunyan` package, so let's install that first:  
`npm install bunyan --save`

Now, create a `util` folder inside the `serer` folder and then paste the code below into a `logger.js` file inside that folder. Then continue on to [[Create Logger Middleware|Create Logger Middleware]] 

```
"use strict"

const fs = require('fs')
const path = require('path')
const bunyan = require('bunyan')

const config = require('../../config')

try {
  fs.statSync(config.bunyan.logDir)
} catch (e) {
  fs.mkdirSync(config.bunyan.logDir)
}

function serializeRequest(req) {
  if (!req || !req.connection) return req

  return {
    method: req.method,
    url: req.url,
    originalUrl: req.originalUrl,
    headers: req.headers
  }
}

function serializeResponse(res) {
  if (!res || !res.statusCode) return res

  return {
    statusCode: res.statusCode,
    header: res._header,
    nocache: res.nocache
  }
}

function serializeAxiosError(error) {
  if (!error || !error.config)
    return error

  const errorData = {
    config: error.config
  }
  if (error.response)
    errorData.response = {
      headers: error.response.headers,
      data: JSON.stringify(error.response.data, null, 2),
      status: error.response.status,
      statusText: error.response.statusText,
    }

  return errorData
}

const logger = bunyan.createLogger({
  name: config.bunyan.appLogFileName.replace('.log', ''),
  serializers: {
    err: error => Object.assign({}, bunyan.stdSerializers.err(error), serializeAxiosError(error)),
    req: serializeRequest,
    res: serializeResponse
  },
  streams: [
    {
      type: 'rotating-file',
      period: '1w',
      count: 3,
      level: config.bunyan.logLevel,
      path: path.join(config.bunyan.logDir, config.bunyan.appLogFileName)
    },
    {
      level: config.bunyan.logLevel,
      stream: process.stdout
    }
  ]
})

module.exports = logger
```


