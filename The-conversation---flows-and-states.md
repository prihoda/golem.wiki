In most chatbots, you can think of the conversation as a set of states. Each state represents a specific point in conversation, e.g. you might have states for greeting, telling a joke, recommending restaurants and so on.
Take a look at this picture: (TODO picture)

Golem provides a **dialog manager** that makes it easy to define and move between these states. We further group states by the conversation topic into so-called **flows**, which you can use to split your bot into smaller independent packages.

Flows and states 