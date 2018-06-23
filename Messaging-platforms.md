Golem provides integrations for the most widely used chat platforms. Additionally, it is extensible and you can provide your own endpoint if needed. (Contributions are welcome!)

## Facebook Messenger

Facebook sends an HTTP request each time there is a new message. For this to work, you need a public IP address. If you don't have one, we recommend using [ngrok](http://ngrok.io). You can start it like this:
```bash
ngrok http 8000  # will forward port 8000 to a subdomain of ngrok.io
```

**You will need**:
- **a Facebook page** - your users will message it and the chatbot will reply
- **a Facebook application** - responsible for connecting Messenger to your chatbot

### Creating the facebook app

1. Create an app @ [https://developers.facebook.com/apps](https://developers.facebook.com/apps).
2. Under Products, activate _Messenger_, generate an access token for your page and add it to `settings.py`. Then click _Edit events_, check `messages` and `messaging_postbacks` and subscribe your bot to the page.
3. Open `golem_settings.py` and add the following to `GOLEM_CONFIG`:
  - FB_PAGE_TOKEN: the access token from step 1
  - WEBHOOK_VERIFY_TOKEN: (any) password used by Facebook to verify it's your bot
  - WEBHOOK_SECRET_URL: (any) secret URL used to hide the endpoint
4. Start the chatbot.
5. In FB's console, under Products, activate _Webhooks_, select your _Page_ from the dropdown, click _Edit Subscription_ and set your endpoint URL in format `https://xxx.ngrok.io/chatbot/messenger/SECRET_URL/`. The verify token must match the one in your settings.
6. Try sending a message to your page. It should now get through to your bot. 

## Telegram
TODO

## Actions on Google
TODO
