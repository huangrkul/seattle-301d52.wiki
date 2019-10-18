# Heroku Deployment
- Deploying app to Heroku will create a git remote (called heroku) that is associated with your local git repository.
- Heroku generates a random name (in this case sharp-rain-871) for your app, or you can pass a parameter to specify your own app name.
- Heroku treats logs as streams of time-ordered events aggregated from the output streams of all your app and Heroku components, providing a single channel for all of the events.
- Procfile is a text file in the root directory of your application.  It explicitly declares what command should be executed to start your app. (ex. web: node index.js)
- By default, your app is deployed on a free dyno. Free dynos will sleep after a half hour of inactivity (unless you upgrade to premium of course)
- Since Heroku is node based, it will recognize an app as Node.js by the existence of a package.json file in the root directory. 
- You may use 'heroku local web' to run it in local environment.
- Heroku lets you externalise configuration - storing data such as encryption keys or external resource addresses in config vars.
- The add-on marketplace has a large number of data stores, from Redis and MongoDB providers, to Postgres and MySQL.
