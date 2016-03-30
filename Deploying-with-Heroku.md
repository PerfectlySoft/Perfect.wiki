You might wish to deploy (and scale!) your back-end application via Heroku.  This article offers some steps to accomplish that goal.

1. Register an account with Heroku:  
https://id.heroku.com/signup/login
1. Log into Heroku
1. Create a new app with the "Create New App" button:  
![](http://perfect.org/_buildpack/heroku_new_app.jpg)
1. Give your app a world-unique name, or let Heroku choose one for you
1. Click the "Create App" button
1. Click the "Settings" tab
1. Scroll down to the "Buildpacks" section
1. Click the "Add buildpack" button
1. Add the PerfectlySoft Inc. Heroku Buildpack:  
https://github.com/PerfectlySoft/Perfect-Heroku-Buildpack
1. Click the "Save changes" button:  
![](http://perfect.org/_buildpack/heroku_add_buildpack.jpg)
1. Click the "Deploy" tab
1. Follow Heroku's instructions to tie this new Heroku app to your application and to deploy it!