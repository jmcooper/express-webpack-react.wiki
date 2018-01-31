# Creating an Express Server (Cont.)
Go back to [[Create Configuration|Create Config]] | Continue on to [[Create a Logger|Create a Logger]] 

### Create Environment Config
Create a `.env` file in the root of your project dir (not in the `server` dir) and paste in the values at the bottom of this page. This will hold environment variables that we can replace in each environment (dev, stage, prod, etc.).

Let's take some time to review each of these environment variables.

**AUTH_COOKIES**  
Change this to the name of the cookie you'll use to store your authorization cookie (probably a JWT).

**AUTH_SIGNIN_URL** and **AUTH_SIGNOUT_URL**  
Set these to the urls that will sign-in and sign-out a user. Basically these urls will need to authenticate the user and then create and remove your auth cookie.

**BASE_URL**  
This is used in various places in our app to identify the base url of our site (for example in order to find the relative url to redirect to after signing in).

**CDN_ROOT**  
This is the root url of your CDN. In dev, this is just a relative url. In other environments it will be the full url (protocol included) to the location of your assets (.js, .css, and images) on your CDN.

**DTM_URL**  
If you're using Adobe Analytics you can enter the DTM url here.

**HOST**  
This is the host where the server will be started up (i.e. localhost in dev).

**LOG_LEVEL** and **LOG_DIR**  
The logging level and logging directory for server/error logs.

**NEW_RELIC_IS_ENABLED**  
Set this to true to enable New Relic integration.

**NEW_RELIC_LICENSE_KEY**  
This is your license key from New Relic.  If not using New Relic, leave it blank.

**NODE_ENV**  
A string representing the environment. Some decisions will be made based on whether or not this is set to 'development'.

**PORT**  
The port number to run the server on.

**SEGMENT_WRITE_KEY**  
If you are using segment for posting your analytics calls, enter the segment write key here.

**SHUTDOWN_TIMEOUT**  
This timeout is used to allow for graceful shutdown of your server. In dev you want this to be 0, in other environents, you may want to set it higher to allow for a more graceful shutdown.

**URL_MOUNT_POINT**
The relative url where your app will run. For example, not all apps run at the root (i.e. `http://foo.my-domain.com`) some may run at a mount point like `http://foo.my-domain.com/my-app`).

After you paste the code below into `.env`, Continue on to [[Create a Logger|Create a Logger]]
```
AUTH_COOKIES=PsJwt-local
AUTH_SIGNIN_URL=https://app-dev.pluralsight.com/id
AUTH_SIGNOUT_URL=https://app-dev.pluralsight.com/id/signout
BASE_URL=https://app-dev.pluralsight.com
CDN_ROOT=/my-context/assets/
DTM_URL=https://assets.adobedtm.com/[get-from-adobe].js
HOST=localhost
LOG_LEVEL=info
LOG_DIR=./logs
NEW_RELIC_IS_ENABLED=true
NEW_RELIC_LICENSE_KEY=[Get From New Relic]
NODE_ENV=development
PORT=8880
SEGMENT_WRITE_KEY=GetFromLastPass
SHUTDOWN_TIMEOUT=0 
URL_MOUNT_POINT=/my-context
```

Continue on to [[Create a Logger|CreateALogger]]