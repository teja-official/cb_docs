# Slack

Let the AI answer **direct messages to your Slack app** — handy for partners and leads you talk to through Slack Connect.

<span class="tj-path">Setup › **Channels** › **Slack**</span>

!!! info "A reply channel"
    The person messages your app first; the AI answers. Slack can't reach new leads from forms or ads. Only direct messages are answered — messages in public or private channels are ignored.

## Create the Slack app

<div class="steps" markdown>

1. Go to [api.slack.com/apps](https://api.slack.com/apps) › **Create New App** › **From scratch**, and choose your Slack workspace.
2. **OAuth & Permissions** › *Bot Token Scopes*: add `chat:write`, `im:history`, `im:read` and `users:read`. Click **Install to Workspace**.
3. Copy the **Bot User OAuth Token** (starts with `xoxb-`).
4. **Basic Information** › *App Credentials*: copy the **Signing Secret**.
5. **App Home** › *Show Tabs*: turn on the **Messages tab** and tick *Allow users to send Slash commands and messages from the messages tab*.

</div>

## Add the channel

<div class="steps" markdown>

1. In **Channels**, click **Slack** (under *Reply channels*). Slack is on the **Business** plan and above.
2. Enter a **Connection Name**, the **Bot User OAuth Token** and the **Signing Secret**.
3. Click **Add Channel**. We check the token with Slack. The next screen shows the **Request URL**.
4. In your Slack app › **Event Subscriptions**: turn it on and paste the Request URL. Slack shows **Verified**.
5. Under *Subscribe to bot events*, add `message.im`. Click **Save Changes** and reinstall the app if Slack asks.

</div>

## Test it

In Slack, open your app (under *Apps*) and send it a message.

## Good to know

- **No link in greeting emails.** Only people in your Slack workspace can message your bot, so greeting emails never link to Slack.
- Every request is checked with your Signing Secret, and old requests are refused, so nobody can replay or fake messages.
- Slack re-sends an event if it doesn't get an answer in 3 seconds. We store each event first and answer at once, and a re-sent event is recognised, so the lead never gets two replies.

[Official docs: Slack Events API](https://api.slack.com/apis/events-api){ .md-button }
