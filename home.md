# TANPle Wiki
**Take A Number Please - Concept**

The concept of TANPle is taking the blind-calls inbound that clog up Customer Support lines and turning it into a bot-facilitated digital ticket experience. By gathering just a little information up front, TANPle will allow support teams to do a little pre-engagement leg-work, and possibly resolve issues prior to customer call-back.

> Please read the **project README** for more details and instructions for usage.


Project Architecture
-------------------------------
**How is this built?**

On it's surface: TANPle is a [Flask-based](http://flask.pocoo.org/) [Webhook](https://webhooks.pbworks.com/w/page/13385124/FrontPage) running on [Heroku](https://heroku.com) which receives inbound POST requests from [Dialogflow](https://dialogflow.com/).

Backend storage is managed by a [Heroku Postgres](https://www.heroku.com/postgres) database and information is transacted using [SQLAlchemy](https://www.sqlalchemy.org/).

![TANPle Architecture](www/TANPle_architecture.png)

[Key Concepts](key_concepts.md)
-------------------------------
How each tool is properly used

[Contributing](contributing.md)
-------------------------------
Learn how to properly run this project yourself.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/mrreyes512/TANPle/tree/feature/polish)


## Authors

* **Mark Reyes** - *Initial work* - [Send me an email](mailto:mark.reyes@charter.com)


## Acknowledgments

* [Dialogflow's Yahoo Weather Webhook](https://github.com/dialogflow/fulfillment-webhook-weather-python)
* Special Thanks to Graham and Clara for their Python expertise and guidance.
