# Golem: Build your own bot

TL;DR: Here's what you'll need to do to build your own bot:

1. Think up a useful bot
2. Figure out what phrases and entities it should understand and teach them to your Wit.ai app
3. Clone and setup our repo
4. Design the flow = states of the conversation
5. Create actions for each state
  - use *templates* for common actions such as text messages or asking for input
  - implement *python functions* for custom actions such as returning items from the database
6. Profit!


# How to use this module

First install the following tools:

**Redis database**: [http://redis.io/download](http://redis.io/download)

**Ngrok** (recommended, public tunnels to localhost): [https://ngrok.com/](https://ngrok.com/)

## Django

The easiest way to use our module is using our [example project](https://github.com/prihoda/golem-example).

Here's how to get started:

```bash

# create our project directory
mkdir mychatbot
cd mychatbot

# clone the example project
git clone https://github.com/prihoda/golem-example .

# update the submodules (golem library)
git submodule update --init --recursive
git submodule foreach "git pull origin master"

# create a virtual environment with python 3 (change to your python3 path!)
virtualenv -p /usr/bin/python3.3 env
source env/bin/activate

# install all dependencies
pip install -r golem/requirements.txt
pip install -r requirements.txt
```

### Wit and Facebook settings

Now you have to specify your settings in the example/settings.py file.

For Facebook Messenger: Follow the steps on [Messenger API Quickstart](https://developers.facebook.com/docs/messenger-platform/quickstart#steps)

For Wit: create an account and and app on [Wit.ai](https://wit.ai).

### Running the server

First run the Redis server (in a separate terminal window):

```bash
# Run Redis database server
./PATH_TO_REDIS/src/redis-server
```

And the ngrok tunnel:

```bash
# Run Ngrok tunnel to localhost
./PATH_TO_NGROK/ngrok http 8000
```

When you're done, you can finally run the chatbot server:

```bash
python manage.py runserver
```

<!-- 
## Other web frameworks

# Wit training
-->

# Context

Context is simply a storage of entity values. 
When entities are parsed from a user's message we push the values to the context. We also keep the previous values.

Each value in the context has an *age* which starts at 0 and is incremented with each user message. 
This means that entities received in the current message have age 0, the ones in the previous one have age 1, etc.

Find out more about the Context in the [Custom function actions](#customfunctionactions) section.

# Flows and states

The dialog is managed by flows. Each flow represents one or more intents and contains several states. 

Your dialog begins in a flow called *default*. Each flow starts in the *root* state. 

Flows are defined in python like so:

```python
{
    'default' : { # name of the flow, automatically accept intent of the same name
        'intent' : '(greeting|help)', # regex of additional intents to accept 
        'states' : { # dictionary of states
            'root' : { # the root state
                'accept' : {
                    'template' : 'message',
                    'params' : {
                        'message' : 'Hi, welcome to IT support! :)',
                        'next' : 'question'
                    }
                }
            },
            'question' : {
                'init' : my_custom_action,
                'accept' : my_input_action
            }
         ...
         
```

## How it works

This is how the whole process works:

1. Wait for new message
2. A new message is received
3. Parse message using Wit
  - If *_state* is received in message, move to *_state* (used in button callbacks)
  - If *intent* is received in message
      - Look at ...
      - Look at ...
3. Run accept action of current state, return tuple (messages, new_state)
4. Send messages returned by action (if any)
5. Check state returned by action
  - If None, stay in current state. Continue from 1.  
  - If it is present, continue from 7.
6. Run init action of new state, return tuple (messages, new_state). Continue from 5.
  
# Actions

Each state has two actions - **init** and **accept**. 

**Init** is run when you arrive directly from another state. It can be used to send messages to the user without requesting any input.

**Accept** is run when a message from the user is received. It can be used for processing input.

An action can be defined either by a **template** or by a **function**.

## Custom function actions

You can also define actions by referencing python functions. 

Consider this function taken from the golem-example project:

```python
def action_recommend(state):
    query = state.dialog.context.get('query', max_age=0) # get entity query (from last message)
    time = state.dialog.context.get('datetime', max_age=0) # get entity datetime (from last message)
    budget = state.dialog.context.get('budget') # get entity budget from any previous message

    result = look_for_something(at=time, query=query, budget=budget)

    response = ['Here\'s what I found:']
    response += result
    return response, 'next_state'
```
The function takes the parameter *state* which is used to access the context and other properties of the dialog.
It returns a tuple

- A response (a String or a Response object) or an array of responses
- Name of the new state (or None to stay in current state)

## Template actions

Templates are used for common actions like sending text messages or requesting input. 

### Message

**Usage:** Send one or more pre-defined messages.
```python
{
    'type' : 'message',
    'params' : {
        'message' : ['Hi :)','How are you?'],
        'next' : 'search.root'
    }
}
```

<table style="font-size: 80%">
  <tr>
    <th>Parameter</th>
    <th>Param type</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>message</td>
    <td><a href="#responsetypes">Response</a>, String or a list of these</td>
    <td><em>required</em></td>
    <td>List of messages to send to the user</td>
  </tr>
  <tr>
    <td>next</td>
    <td>String</td>
    <td>None</td>
    <td>Name of the state to transfer to</td>
  </tr>
</table>

### Input

**Usage:** Request input of a specific entity

```python
{
    'template' : 'input',
    'params' : {
        'entity' : 'yes_no',
        'missing_message' : TextMessage('Choose one :)', quick_replies=[
            {'title':'Yes'},
            {'title':'No'}
        ]),
        'next' : 'search.root'
    }
}
```

<table style="font-size: 80%">
  <tr>
    <th>Parameter</th>
    <th>Param type</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>entity</td>
    <td>String</td>
    <td><em>required</em></td>
    <td>Name of entity to wait for</td>
  </tr>
  <tr>
    <td>text</td>
    <td>Boolean</td>
    <td>False</td>
    <td>If True, accept raw text input and save it into the specified entity (in this case, missing_message is never used)</td>
  </tr>
  <tr>
    <td>missing_message</td>
    <td><a href="#responsetypes">Response</a>, String or a list of these</td>
    <td>None</td>
    <td>Text response to send when the entity is not received in the message</td>
  </tr>
  <tr>
    <td>next</td>
    <td>String</td>
    <td>None</td>
    <td>Name of the state to transfer to after successful input</td>
  </tr>
</table>

### Value transition

**Usage:** Change states based on entity value (e.g. after input). 

Uses max_age=0, which means only values received in the last message are used.

```python
{
    'template' : 'value_transition',
    'params' : {
        'entity' : 'yes_no',
        'transitions' : {
            'yes' : 'show_result',
            'no' : 'say_sorry',
            None : 'some_question_state'
        },
        'next' : 'some_question_state'
    }
}
```

<table style="font-size: 80%">
  <tr>
    <th>Parameter</th>
    <th>Param type</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>entity</td>
    <td>String</td>
    <td><em>required</em></td>
    <td>Name of entity to check</td>
  </tr>
  <tr>
    <td>transitions</td>
    <td>Dictionary of (value: state) pairs</td>
    <td><em>required</em></td>
    <td>Dictionary that maps values to states. Use (None: 'state') for handling missing values.</td>
  </tr>
  <tr>
    <td>next</td>
    <td>String</td>
    <td>None</td>
    <td>State to transfer to if value is not present in transition keys</td>
  </tr>
</table>

To see all the templates in action check out the [Example chatbot](https://github.com/prihoda/golem-example).

# Response types

Docs in progress, check the [interfaces/facebook/responses.py](https://github.com/prihoda/golem/blob/master/interfaces/facebook/responses.py) file. 

# Platforms

Currently only [Facebook Messenger](http://messenger.com) platform is supported.

***

Contact us at david.prihoda at gmail.com, for public questions submit an issue.
