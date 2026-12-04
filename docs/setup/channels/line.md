# LINE

Let the AI answer messages to your **LINE Official Account** through the Messaging API. We set the webhook URL in LINE for you.

<span class="tj-path">Setup › **Channels** › **LINE**</span>

!!! info "A reply channel"
    LINE only lets an account message people who added it as a friend, so LINE can't send the first message to a new lead. The lead adds your account and writes first; the AI answers.

## Get the credentials

<div class="steps" markdown>

1. Create a [LINE Official Account](https://www.linebiz.com/), then in the **LINE Official Account Manager** go to *Settings › Messaging API* and enable it. This creates a channel in the LINE Developers Console.
2. Open [developers.line.biz](https://developers.line.biz/console/) › your provider › the channel.
3. **Basic settings** tab: copy the **Channel secret**.
4. **Messaging API** tab: issue a **Channel access token (long-lived)** and copy it.

</div>

## Add the channel

<div class="steps" markdown>

1. In **Channels**, click **LINE** (under *Reply channels*). LINE is on the **Growth** plan and above.
2. Enter a **Connection Name**, then paste the **Channel Secret** and **Channel Access Token**.
3. Click **Add Channel**. We check the token, set the webhook URL in LINE and run LINE's test call.
4. In the LINE Developers Console › **Messaging API** tab, switch on **Use webhook** (LINE has no API for this switch).
5. In the LINE Official Account Manager › *Response settings*, turn off **Auto-response messages** and **Greeting message**, so only the AI answers.

</div>

## Test it

Add your account as a friend (QR code in the Messaging API tab) and send a message.

## Message quota

- The AI's first answer to each message uses LINE's free **reply**.
- Later messages — follow-ups, or a team member answering after a minute — are **push messages**. They count towards your LINE plan's monthly message quota.
- When the quota runs out, LINE refuses messages until next month and you get an alert. Upgrade your LINE plan to send more.

## Good to know

- **Greeting emails link here** with a link that opens a chat with your account and a pre-filled message ([Links in greeting emails](index.md#links-in-greeting-emails)). The account's basic ID is read when the webhook connects; press **Try again** on the webhook status if the link is missing.
- Messages are checked with LINE's signature (your channel secret).
- Buttons the AI offers show as quick-reply chips in LINE.
- Stickers, photos and locations show as *[Sticker]*, *[Photo]*… in the conversation.

[Official docs: LINE Messaging API](https://developers.line.biz/en/docs/messaging-api/){ .md-button }
