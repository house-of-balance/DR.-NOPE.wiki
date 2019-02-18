 #### Making a Heroku account
To host the bot on Heroku we need to make an account on Heroku!
You can do this over [here.](dashboard.heroku.com)

#### Get the repo
Assuming you already have a GitHub account, download the master branch (doesn't support heroku yet) or the dev-v2 branch and configure the config.
> configure the config

#### Making the Heroku app
Now we get to some dirty stuff, make an app on [the Heroku dashboard](https://dashboard.heroku.com/new-app) andd name it whatever you wan't.

#### Managing the app
So now you connect the GitHub repo to the app. Manage the app like normal [over here](dashboard.heroku.com) and go to the "Deploy" tab. Then connect your github account to the repo, blah blah blah.

Now go to the "Resources" tab and select the pencil next to 

    worker: node bot.js

and flip the switch.

Boom! Your bot should now be online!