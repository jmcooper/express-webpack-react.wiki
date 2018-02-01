# Creating an Express Server (Cont.)
Go back to [[Create an Index View]] | Continue on to [[Create the Webpack Config]]

### Create Partial Views
Our `index.pug` file referenced two partial views for top-loading and bottom-loading analytics scripts. Let's create those now.

First, create a `partials` folder inside the `views` folder. Now create a `analytics-load-top.pug` file and paste in the following:  
```
if dtmUrl
  script(type="text/javascript", src="#{dtmUrl}")

if segment.writeKey
  script.
    !function(){var analytics=window.analytics=window.analytics||[];if(!analytics.initialize)if(analytics.invoked)window.console&&console.error&&console.error("Segment snippet included twice.");else{analytics.invoked=!0;analytics.methods=["trackSubmit","trackClick","trackLink","trackForm","pageview","identify","group","track","ready","alias","page","once","off","on"];analytics.factory=function(t){return function(){var e=Array.prototype.slice.call(arguments);e.unshift(t);analytics.push(e);return analytics}};for(var t=0;t<analytics.methods.length;t++){var e=analytics.methods[t];analytics[e]=analytics.factory(e)}analytics.load=function(t){var e=document.createElement("script");e.type="text/javascript";e.async=!0;e.src=("https:"===document.location.protocol?"https://":"http://")+"cdn.segment.com/analytics.js/v1/"+t+"/analytics.min.js";var n=document.getElementsByTagName("script")[0];n.parentNode.insertBefore(e,n)};analytics.SNIPPET_VERSION="3.0.1";
      analytics.load("#{segment.writeKey}");
    }}();
```

That ugly script above is a script that segment gave us to install in our site. There is one thing to notice here, it's that second-to-last line `analytics.load("#{segment.writeKey}");`. That `segment.writeKey` is coming from our `config.js`; we passed `segment` into the `render` function in our router.

Next is the bottom load script. Create an `analytics-load-bottom.pug` file and paste in the code below. Then continue on to [[Create the Webpack Config]]. 
```
div(id='_webengage_script_tag')

if dtmUrl
  script(type='text/javascript').
    _satellite.pageBottom();
```

