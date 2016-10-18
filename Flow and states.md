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

## Moving between states

This is how the next state is determined:

1. A new message is received
2. If *_state* is present (used in button callbacks)
  - Move to *_state*
3. Else if *intent* is present
  - Look at ...
  - Look at ...
4. Else if no intent is present or no state found for intent
  - Look at ...
  - Look at ...
5. Else stay in current state
  
