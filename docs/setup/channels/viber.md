# Viber

Let the AI answer messages to your **Viber bot**. The webhook is registered with Viber for you.

<span class="tj-path">Setup › **Channels** › **Viber**</span>

!!! info "A reply channel"
    A Viber bot can only message people who opened it and wrote to it, so Viber can't send the first message to a new lead. Share your bot's link; the lead writes first and the AI answers.

!!! warning "Viber charges for bots"
    Bots created since February 2024 have a monthly fee, paid to Viber. Replies within 24 hours of the lead's last message are free; messages after that are billed by Viber. See [Viber's help](https://help.viber.com/hc/articles/15247629658525).

## Create the bot

1. Sign in at [partners.viber.com](https://partners.viber.com) and create a bot account.
2. Copy its **Authentication Token**.

## Add the channel

<div class="steps" markdown>

1. In **Channels**, click **Viber** (under *Reply channels*). Viber is on the **Growth** plan and above.
2. Enter a **Connection Name**.
3. Paste the token into **Authentication Token**.
4. Enter the **Sender Name** leads see (up to 28 characters).
5. Click **Add Channel**. We check the token with Viber, then register the webhook. The next screen shows whether it worked.

</div>

If the webhook shows **Couldn't connect**, check that the token is right and click **Try again**. Viber needs our server to be reachable over HTTPS.

## Test it

Open your bot in Viber (`viber://pa?chatURI=<your-bot-uri>`) and send a message. It appears in **Conversations** with an AI reply.

## Good to know

- **Greeting emails link here.** The link opens your bot in Viber and matches the lead who taps it ([Links in greeting emails](index.md#links-in-greeting-emails)). It needs the bot's public address, which is read when the webhook connects — if the link is missing, press **Try again** on the webhook status.
- Messages are checked with Viber's signature, so nobody else can post fake messages to your webhook.
- Photos, stickers, files and locations show as *[Photo]*, *[Sticker]*… in the conversation.
- If a lead unsubscribes from the bot, Viber won't deliver to them; you get an alert when a reply fails.

[Official docs: Viber REST Bot API](https://developers.viber.com/docs/api/rest-bot-api/){ .md-button }
