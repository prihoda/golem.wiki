# Basic setup

It's easiest to get started by cloning our example project.

First, we will set up endpoints.
Open your urls.py and add:
```python
from django.urls import path, include

urlpatterns = [
    # this is where endpoints for facebook, telegram etc. will be ...
    path('chatbot/', include('golem.urls')),
    # ... show the web gui on index page
    path('', include('webgui.urls')),
]
```

Golem reads all settings from your [django](https://docs.djangoproject.com/en/2.0/topics/settings/) settings.py file.
Inside it, create a dict like this:

```python
GOLEM_CONFIG = {
    # first the boring config stuff ...
    'REDIS': {
        'HOST': localhost,
        'PORT': 6379,
        'PASSWORD': None,
    },
    'WIT_TOKEN': ,     # get it @ wit.ai
    'FB_PAGE_TOKEN': , # get it @ fb
    'WEBHOOK_SECRET_URL': ,   # any string, used to hide url from 3rd parties
    'WEBHOOK_VERIFY_TOKEN': , # any string, used by fb to verify your identity
    # and now the fun part!
    'BOTS': {
        # list of your dialog flows, see next page for details
        'mybot.bots.greeting.flow',
        'mybot.bots.someother.flow',
    }
}
```
Don't forget to include golem and webgui in INSTALLED_APPS.
```python3
INSTALLED_APPS = [
  ...
  golem,
  webgui,
]
```

If you start the bot now, you should see the testing chat interface on [localhost](http://localhost:8000/).

## Facebook configuration
To be discoverable by facebook, you can either host the bot on a public IP or use [ngrok](http://ngrok.io).

You will need a FB page and a FB application.

### Creating the facebook app
Make sure the bot is running, then  create an app @ [https://developers.facebook.com/apps](https://developers.facebook.com/apps).
* Activate _Webhooks_, select _Page_ from the dropdown, click _Edit Subscription_ and add your URL, for example `https://xxx.ngrok.io/chatbot/messenger/VERIFY_TOKEN FROM settings.py/`. The verify token must match the one in your settings.py.
* Activate _Messenger_, generate an access token for your page and paste it to `settings.py`. Then click _Edit events_, check`messages, messaging_postbacks` and subscribe your bot to the page.