In most chatbots, you can think of the conversation as a set of states. Each state represents a specific point in conversation, e.g. you might have states for greeting, telling a joke, recommending restaurants and so on.
Take a look at this picture: (TODO picture)

Golem provides a **dialog manager** that makes it easy to define and move between these states. We further group states by the conversation topic into so-called **flows**, which you can use to split your bot into smaller independent packages.

Each state consists of:
- a unique *name*, in format "flow.state"
- an *action* that will be run when the state is activated
- (optional) *requirements* of the action

The action can either be a python function with custom logic or a hardcoded message sent to the user.

You can **move between states** either manually with your logic, or automatically when a message is received.

Flows and states can either be defined directly in Python, or using the YAML (/JSON) markup language.

