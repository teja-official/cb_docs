# Facebook Messenger

Let the AI answer people who message your **Facebook Page**. You connect by signing in with Facebook — there are no tokens to copy and no webhook to paste.

<span class="tj-path">Setup › **Channels** › **Messenger**</span>

!!! info "A reply channel"
    Messenger can't send the first message to a new lead from a form or an ad — Meta only lets a business message people who wrote to its Page. The lead messages you first; the AI answers. Use Email, WhatsApp or SMS as the campaign's [first-message channel](../../nurture-campaigns/channels-and-follow-ups.md#first-message-to-new-leads).

## Before you start

- You need to be an **admin of the Facebook Page** (Page settings › Page access).
- Your plan must include Messenger (all plans do).

## Connect the Page

<div class="steps" markdown>

1. In **Channels**, click **Messenger** (under *Reply channels*), or **Add Channel** › **Messenger**.
2. Click **Continue with Facebook**. A Facebook window opens.
3. Sign in, **keep your Page selected** and allow every permission asked. If you untick the Page, it won't be listed afterwards.
4. Back in [[ app.name ]], choose the Page and optionally give the connection a name.
5. Click **Connect**. We subscribe the Page to new messages automatically.
6. Turn the channel on and add it to your campaign on the [Channels step](../../nurture-campaigns/channels-and-follow-ups.md).

</div>

The same Page can also be connected for [Meta Ads](../lead-sources/meta-ads.md) lead forms — both work side by side.

## Test it

From a personal Facebook account that is **not** an admin of the Page, open your Page and click **Message**. Send a message: it appears in **Conversations** with an AI reply within seconds.

## Meta's 24-hour rule

Meta limits when a business may message someone on Messenger:

| Who sends | Allowed until |
|---|---|
| The AI | 24 hours after the lead's **last** message |
| A team member who [took over](../../engage/conversations.md) | 7 days after the lead's last message (Meta's *Human Agent* tag) |
| Anyone, when the lead came from a **Click-to-Messenger ad** | 7 days after the conversation started |

Every new message from the lead opens the window again. When it has closed:

- [[ app.name ]] doesn't send the message — Meta would refuse it. The message is shown as failed with the reason.
- A scheduled [follow-up](../../nurture-campaigns/follow-ups.md) is sent by **Email, SMS or WhatsApp** instead, if the lead gave those details and the channel is set up. Otherwise you get an alert.

## Reconnect

Facebook connections stop working when the person who connected changes their password, loses admin access to the Page, or removes the app in Facebook settings. You'll get an alert when replies fail. Open the channel and click **Reconnect with Facebook**, then choose the same Page — the channel, its conversations and campaigns stay as they are.

## Good to know

- **Nothing is lost.** Every message Meta delivers is stored before it is answered. If answering fails (for example the AI provider is down), it is retried for about 3 hours and then you get an alert. A reply Meta couldn't take is re-sent in the background, without holding up other messages.
- Photos, videos, voice notes and stickers show in the conversation as *[Photo]*, *[Voice message]* and so on, so you know the lead sent something.
- **Greeting emails link here.** Campaigns that use this channel add an `m.me` link to their first email; a lead who taps it is matched to their lead record. See [Links in greeting emails](index.md#links-in-greeting-emails).
- Turn off other auto-replies for this Page (Meta Business Suite › Inbox › Automations) so leads don't get two answers.

[Official docs: Messenger Platform policy](https://developers.facebook.com/docs/messenger-platform/policy/policy-overview){ .md-button }
