# Creating an Express Server (Cont.)  
Go back to [[Create a Logger|CreateALogger]] | Continue on to [[Create NewRelic Middleware|CreateNewRelicMiddleware]] 

### Create an Express App
The term `app` here might be a little misleading, but that is the commonly used term for what we're going to create here -- it is the heart of our Express web server.  There's a lot here, so we'll take it piece-by-piece.

We'll be using a number of packages so let's start by installing the following:  
`npm install cookie-parser serve-favicon connect-requestid @pluralsight/ps-express-health express-manifest-helpers --save`

Here's a description of what we just installed.
