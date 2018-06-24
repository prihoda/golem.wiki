Golem is a python framework for creating stateful chatbots. 

Its main advantages are that it defines a concrete structure of the conversation and keeps track of the conversation history.

Warning: The documentation is for the Golem version 2, which is currently not on the master branch. You can find the old docs [here](https://github.com/prihoda/golem/wiki/Wiki-old). 

# Installation
First, install Golem from PyPI. Then, you can use the Golm init script to generate a skeleton chatbot and start it.
```bash
pip3 install django-golem        # installs Golem framework
golm init my_bot                 # creates a project in my_bot/
cd my_bot && golm start my_bot   # starts the bot
```
The web chat app should now be running at [localhost](http://localhost:8000).

You can also check out our [example project](https://github.com/mzilinec/golem-example-chatbot/).