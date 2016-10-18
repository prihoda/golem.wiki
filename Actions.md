Each state has two actions - **init** and **accept**. 

**Init** is run when you arrive directly from another state. It can be used to send messages to the user without requesting any input.

**Accept** is run when a message from the user is received. It can be used for processing input.

An action can be defined either by a **template** or by a **function**.

### Template actions

Templates are used for common actions like sending text messages or requesting input. 

#### Message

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

#### Input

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

#### Value transition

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

To see all the templates in action check out the *Example chatbot*.

### Custom function actions

