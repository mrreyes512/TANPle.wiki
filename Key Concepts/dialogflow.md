# Key Concepts - Dialogflow

What is Dialogflow?
-------------------------------
[Dialogflow](https://dialogflow.com/) allows you to build rich conversational experiences with natural language conversations. It will give users new ways to interact with your application by building engaging voice and text-based conversational interfaces.

##### Natural Language Processing and Machine Learning
With Dialogflow's Natural Language Processing(NLP) and [Machine Learning](https://dialogflow.com/docs/machine-learning), it allows your agent to understand a user's interactions as natural language and convert them into structured data. Your agent uses machine learning algorithms to match user requests to specific intents and uses entities to extract relevant data from them.

##### Training and Analytics
Over time an agent “learns” both from the examples you provide in the Training Phrases and the language models developed by Dialogflow. Based on this data, it builds a model (algorithm) for making decisions on which intent should be triggered by a user input and what data needs to be extracted. This algorithm is unique to your agent.

Dialogflow will show conversations with the agent for review and performance improvements. Each user request is a list item, showing the intent that will be used for processing, as well as the current parameter annotation. You can reassign inputs to correct intents and fix annotations.

##### Integrations
Single button [click integrations](https://dialogflow.com/docs/integrations) allow you to bring your conversational app to any platform your users are on, such as the Google Assistant, Slack, Spark, Alexa and SMS.

[![Dialogflow Integrations](../www/dialogflow_integrations.png)](https://dialogflow.com/docs/integrations)

##### Summary - TL;DR
Dialogflow will process a conversation with users to parse parameters and send them to your application for processing.

**Dialogflow Terminology (Rosetta Stone)**

| Term | Translation |
| --- | --- |
| Agent | Think of it as an application name |
| Intent | Conversational Flow |
| Entities | Parameters to pass to fulfillment |
| Contexts | Conversational mapping for complex flows |
| Fulfillment | How to respond to the users intent (a webhook) |

Agents
-------------------------------
In short: An agent transforms natural user requests into actionable data. Agents can also be designed to manage a conversation flow in a specific way. This can be done with the help of:

* Intents,
* Context mapping,
* And fulfillment via a webhook

[![Dialogflow Agent HLD](../www/dialogflow_agent.png)](https://dialogflow.com/docs/agents)

> Agents are platform agnostic, so you only have to design an agent once. From there, you can integrate it with a variety of platforms using SDKs and Integrations.

Intents
-------------------------------
An intent represents a mapping between what a user says and what action should be taken by your software.

Intent interfaces have the following sections:
Training Phrases, Action, Response, Contexts

[![Dialogflow Intents](../www/dialogflow_intent.png)](https://dialogflow.com/docs/intents)

Entities
-------------------------------


Contexts
-------------------------------


Fulfillment
-------------------------------


More References
-------------------------------
* [Dialogflow - Machine Learning](https://dialogflow.com/docs/machine-learning)
* [Dialogflow - Agents](https://dialogflow.com/docs/agents)
* [Dialogflow - Integrations](https://dialogflow.com/docs/integrations/)
