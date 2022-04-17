# WebHooks

SprayCannon supports webhooks to notify you when a spray has found a valid set of credentials. By using the domain in the webhook url, SprayCannon will send a formated string to the webhook url to trigger the webhook. 

supported webhook platforms are: 
- Teams 
- Discord
- Google Chat
- Slack

example: 
`spraycannon -s o365 -u myuser@outlook.com -p password1 --webhook https://your.webhook.office.com/webho...`

If the credentials are valid you will get a webhook notifying you of successful credentials.