# TANPle Wiki
**Take A Number Please - Concept**

The concept of TANPle is taking the blind-calls inbound that clog up Customer Support lines and turning it into a bot-facilitated digital ticket experience. By gathering just a little information up front, TANPle will allow support teams to do a little pre-engagement leg-work, and possibly resolve issues prior to customer call-back.

> Please read the **[project README](https://gitlab.one.twcbiz.com/mreyes/TANPle/blob/master/README.md)** for more usage details and instructions.


Project Architecture
-------------------------------
**How is this built?**

On it's surface: TANPle is a [Flask-based](http://flask.pocoo.org/) [Webhook](https://webhooks.pbworks.com/w/page/13385124/FrontPage) running on [Heroku](https://heroku.com) which receives inbound POST requests from [Dialogflow](https://dialogflow.com/).

Backend storage is managed by a [Heroku Postgres](https://www.heroku.com/postgres) database and information is transacted using [SQLAlchemy](https://www.sqlalchemy.org/).

![TANPle Architecture](www/TANPle_architecture.png)

Key Concepts
-------------------------------
How each tool is properly used.

* [Frontend Integrations](https://dialogflow.com/docs/integrations)
* [Dialogflow](Key\ Concepts/dialogflow)
* [Heroku's Request Fulfillment](Key\ Concepts/heroku)

Installation
-------------------------------
Interested in installing this yourself? Lets walk through how to get this launched so you can test things out.

#### 1 - Deploy Your Webhook
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/mrreyes512/TANPle/tree/feature/polish) <- This will fork the TANPle project and deploy on your own instance of Heroku. You will have to come up with a **unique Application name**. Please jot it down, you'll need it below.

* Download the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli), and it will allow you to interact with your app as if it were local to your laptop.

> Make sure and log into Heroku CLI by: `$ heroku login`

#### 2 - Build Your CI/CD Pipeline
Heroku offers a deploy from Git option. This allows remote monitoring from Github, or Bitbucket, but for this walkthrough, we'll use Heroku's own Git infrastructure.

**Clone your deployed webhook locally by**
```bash
$ heroku apps
$ heroku git:clone -a <your app name>
```
**Verify your remote is set up properly**
```bash
$ cd <your app name>
$ git remote -v
heroku  https://git.heroku.com/<your app name>
```

Make a change to the README file as a test, then push back to Heroku to verify your app redeploys automatically.
```bash
$ git add .
$ git commit -am "make it better"
$ git push heroku master
```

**Watch the application logs with:**
```bash
$ heroku logs -t -a <your app name>
```

#### 3 - Deploy Your Database
**Install Free Postgres addon**

Spinning up a [Postgres DB addon on Heroku](https://devcenter.heroku.com/articles/heroku-postgresql#provisioning-heroku-postgres) is as simple as:
```bash
$ heroku addons:create heroku-postgresql:hobby-dev
```

**Stand up the DB Schema**

Once the database is setup we should promote it such that the `DATABASE_URL` environment variable will be set:

```bash
$ heroku pg:promote HEROKU_POSTGRESQL_COLOR
Promoting HEROKU_POSTGRESQL_COLOR_URL to DATABASE_URL... done
```

For the next step, we'll connect to Heroku's running python instance, and create the database manually:
```bash
$ heroku run python -a <your app name>
Running python on ⬢ <your app name>... up, run.5560 (Free)
Python 3.6.4 (default, Jan  8 2018, 15:21:09)

>>> from app import db
>>> db.create_all()
```

> TODO: Make a cool python script to build schema

#### 4 - Stand up Dialogflow

You'll need to create a [Dialogflow account](https://console.dialogflow.com/api-client/authorize_url_google/nopopup)
For this step I'll need to add you to the existing project on Dialogflow. [Send me an email](mailto:mark.reyes@charter.com), and We'll get you added to the project's contributors.

Contributing
-------------------------------
Have an idea and want to contribute?

* Follow the [Installation Walkthrough](https://gitlab.one.twcbiz.com/mreyes/TANPle/wikis/home#installation) above
* Read our [![Contributing Guide](www/button_contributing_guide.png)](https://gitlab.one.twcbiz.com/mreyes/TANPle/wikis/contributing)
* Submit a [![Merge Request](www/button_merge_request.png)](https://gitlab.one.twcbiz.com/mreyes/TANPle/merge_requests)


## Authors

* **Mark Reyes** - *Initial work* - [Send me an email](mailto:mark.reyes@charter.com)


## Acknowledgments

* [Kevin D - Introduction to Dialogflow](https://youtu.be/DkZmVLHoCLo)
* [Naresh Ganatra - building a Chatbot](https://youtu.be/V_oi_tf0AIw)
* [Yuval Adam - PostgreSQOL on Heroku](http://blog.y3xz.com/blog/2012/08/16/flask-and-postgresql-on-heroku)
* [Dialogflow - Building your first agent](https://dialogflow.com/docs/getting-started/building-your-first-agent)
* [Dialogflow's Yahoo Weather Webhook](https://github.com/dialogflow/fulfillment-webhook-weather-python)
* Special Thanks to Graham and Clara for their Python expertise and guidance.
