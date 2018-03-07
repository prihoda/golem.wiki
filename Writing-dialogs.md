## Making sense of received messages
We need to understand what the user wants, or in other words, what is their **intent**. 
We also need to extract **entities** like names, dates and places.

To do this, we will use [Wit.ai](http://wit.ai).
Create a project there and copy your token to `GOLEM_CONFIG`.

You can train Wit.ai on examples - type a sentence like `Hello world` and set its `intent` to `greeting`. Now if someone types a similar sentence, Wit.ai should classify it as `greeting`. See Wit docs for details.

## Creating dialog flows
TODO