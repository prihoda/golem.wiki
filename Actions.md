You already know how to send simple messages. Most of the time, however, you will want to process input from the users and generate a dynamic response. This is where action functions come in.

## Coding action functions
The function has to take exactly one parameter - *dialog*, instance of DialogManager. This object keeps track of the conversation and you can call it to request details about the user or context or to send messages.

## Using action functions
You can specify the function to be executed directly in the flow definition. You can use absolute or relative imports (relative to YAML file path). See [Conversations in YAML](https://github.com/prihoda/golem/wiki/Conversations-in-YAML) for more information.