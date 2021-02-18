If you want to send notifications to Rocketchat, you have to add an `.env` file with the following content:

```
ROCKET_CHAT_URL=$URL # where url is the incoming webhook as https://example.org/hooks/xyz
```

Without this file, no notification will be send.

While running the playbooks in development, remember to remove the `.env` file otherwise you will spam our notification channel :)
Alternatively you can have a local branch that you use to deploy where you have the `env` file. 

