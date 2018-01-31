# Creating an Express Server (Cont.)
Go back to [[Create an Express Server|Create an Express Server]] | Continue on to [[Create Environment Config|Create Environment Config]] 

### Creating Config  
Our server imported `config.js` that doesn't exist yet. Let's create that. It's important that we have a centralized place to easily change our config, especially because some parts of that config will change from environment to environment (dev, stage, prod, etc.).  

To start with, create a `.config.js` file in the root of your project (*not* in the `server` folder).  Then paste the code below into it. Notice that we're importing `dotenv`; this let's us create a `.env` file in the root of our project that will hold environment specific values and can be replaced in each environment. We'll create that next. 

We need to install dotenv, so run this in a terminal from your project dir:

`npm install dotenv --save`

You'll become familiar with each of these config values as we use them later on.

After you paste the code below into `config.js`. Continue on to [[Create Environment Config|Create Environment Config]] 
```
const path = require('path')
const dotenv = require('dotenv')

const appName = 'my-app'
const projectRootDir = __dirname
const e = process.env

// DOTENV_PATH is used by TeamCity
dotenv.load({ path: process.env.DOTENV_PATH || '.env' })
const isDevelopment = e.NODE_ENV === 'development'

function getBool(configValue) {
  return configValue && configValue.toLowerCase() === 'true'
}

module.exports = {
  appName,
  assets: {
    cache: !isDevelopment,
    entryDir: path.join(projectRootDir, 'src'),
    manifestName: 'manifest.json',
    publicPath: e.CDN_ROOT,
    publicDir: path.join(projectRootDir, 'dist'),
  },
  baseUrl: e.BASE_URL,
  bunyan: {
    appLogFileName: `${appName}-app.log`,
    logDir: e.LOG_DIR,
    logLevel: e.LOG_LEVEL,
    webLogFileName: `${appName}-web.log`,
  },
  externalContexts: {
    auth: {
      signinUrl: e.AUTH_SIGNIN_URL,
      signoutUrl: e.AUTH_SIGNOUT_URL,
    },
    adobe: {
      dtmUrl: e.DTM_URL,
    },
  },
  newRelic: {
    appName: appName,
    enabled: getBool(e.NEW_RELIC_IS_ENABLED),
    license: e.NEW_RELIC_LICENSE_KEY,
    logging: {
      level: 'info',
    },
  },
  prism: {
    version: require('./package.json').devDependencies['@pluralsight/prism'],
  },
  segment: {
    writeKey: e.SEGMENT_WRITE_KEY,
  },
  server: {
    host: e.HOST,
    port: parseInt(e.PORT),
    shutdownTimeout: +e.SHUTDOWN_TIMEOUT,
    urlMountPoint: e.URL_MOUNT_POINT,
    viewsDirectory: path.join(projectRootDir, 'server', 'views'),
  },
}
```
