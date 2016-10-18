Context is simply a storage of entity values. 
When entities are parsed from a user's message we push the values to the context. We also keep the previous values.

Each value in the context has an *age* which starts at 0 and is incremented with each user message. 
This means that entities received in the current message have age 0, the ones in the previous one have age 1, etc.

Find out more about the Context in the [Custom function actions](#customfunctionactions) section.
