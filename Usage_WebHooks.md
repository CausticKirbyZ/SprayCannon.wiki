# WebHooks

SprayCannon supports webhooks to notify you when a spray has found a valid set of credentials. By using the domain in the webhook url, SprayCannon will send a formated string to the webhook url to trigger the webhook. The type of webhook is auto detected based on the url host depending on what platform you are sending a webhook to. 

#### Supported webhook platforms are: 
- Teams 
- Discord
- Google Chat
- Slack

#### Example:
`spraycannon -s o365 -u myuser@outlook.com -p password1 --webhook https://your.webhook.office.com/webho...`



