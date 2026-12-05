# Channels

A **channel** is a messaging platform leads can reach you on — and the AI uses to reach them. Add at least one and turn it on before launching a nurture campaign.

<span class="tj-path">Setup › **Channels**</span>

## Supported channels

| Channel | Provider | Can message new leads first? | Receives replies |
|---|---|---|---|
| [**WhatsApp**](whatsapp.md) | Meta Cloud API, 360dialog or Twilio ([compare](choosing-a-provider.md)) | Yes, with an approved [message template](message-templates.md) | Yes (webhook connected automatically with Meta and 360dialog; pasted into Twilio) |
| [**Telegram**](telegram.md) | Telegram bot (BotFather) | No — the lead must message your bot first | Yes (webhook, registered automatically) |
| [**Email**](email.md) | Any SMTP / IMAP mailbox | Yes | Yes, if you add IMAP |
| [**SMS**](sms.md) | Twilio, Plivo or Telnyx ([compare](choosing-a-provider.md)) | Yes (optional template with Twilio) | Yes (webhook you paste into the provider) |
| [**Messenger**](messenger.md) | Facebook Page (Continue with Facebook) | No — reply channel, 24-hour window | Yes (connected automatically) |
| [**Instagram**](instagram.md) | Instagram professional account (Continue with Facebook) | No — reply channel, 24-hour window | Yes (connected automatically) |
| [**Viber**](viber.md) | Viber bot | No — reply channel | Yes (webhook, registered automatically) |
| [**LINE**](line.md) | LINE Official Account (Messaging API) | No — reply channel | Yes (webhook set automatically; switch on "Use webhook") |
| [**Slack**](slack.md) | Slack app | No — reply channel | Yes (Request URL you paste into Slack) |

On the Channels page the platforms are grouped the same way: **Can message new leads first** (Email, WhatsApp, SMS) and **Reply channels** (Telegram, Messenger, Instagram, Viber, LINE, Slack). A reply channel answers leads who write to you there; it can't start a conversation.

### Channels by plan

| Channel | Starter | Growth | Business | Scale |
|---|---|---|---|---|
| Email, WhatsApp, SMS, Telegram | ✓ | ✓ | ✓ | ✓ |
| Messenger, Instagram | ✓ | ✓ | ✓ | ✓ |
| Viber, LINE | — | ✓ | ✓ | ✓ |
| Slack | — | — | ✓ | ✓ |

A channel your plan doesn't include shows a :lucide-lock: lock and **Upgrade to add**.

!!! info "Which channel should send the first message?"
    Leads from ad forms haven't talked to you yet. A campaign's **first-message channel** must be one that can message them first: WhatsApp with a saved template, Email with SMTP, or SMS. Messenger, Instagram, Viber, LINE, Slack and Telegram only allow a business to message someone who wrote to it first (Messenger and Instagram only within 24 hours of their last message), so they can't be. See [First message to new leads](../../nurture-campaigns/channels-and-follow-ups.md#first-message-to-new-leads).

## Add a channel

<div class="steps" markdown>

1. Go to **Channels** and click **Add Channel**.
2. Choose a platform. For **Messenger** and **Instagram** you click **Continue with Facebook** and pick your Page instead of typing credentials — see their pages.
3. Enter a **Connection Name** (e.g. *Sales WhatsApp*) and the platform's credentials. Each field has a hint; the :lucide-circle-help: button opens the full setup guide.
4. Leave **Activate channel** on to start using it right away. Your first channel is activated automatically.
5. Click **Add Channel**.
6. For WhatsApp, SMS, Viber, LINE and Slack, the next screen shows the webhook status or the **Webhook URL** to copy. See each channel's page.

</div>

## Channel list

Each saved channel shows:

- **Status** — active or inactive. Only **active** channels send and receive messages; inactive channels reject incoming webhooks.
- <span class="tj-badge tj-badge--warning">Incomplete</span> — required details are missing. For Telegram it says <span class="tj-badge tj-badge--warning">Webhook pending</span> until the bot's webhook is registered.
- :lucide-copy: **Webhook URL** (WhatsApp, SMS, Viber, LINE, Slack) — copy it to paste into the provider's console.
- **IMAP indicator** (Email) — whether lead replies are received automatically or the channel is outbound only.

Use the search box to find a channel by name or type.

## Activate, deactivate, edit, delete

- **Activate / Deactivate** — turning a channel off stops it sending and receiving. Campaigns using it can't reach leads on it.
- **Edit Channel** — change credentials or templates. Leave secret fields blank to keep the saved value.
- **Delete** — removes the channel and its credentials.

!!! warning "Plan limits"
    Your plan sets how many channels you can save (active or not) and which channel types are included. If your plan allows **one active channel**, turning another on asks you to confirm **Switch to this channel**. If a type isn't on your plan, you'll see *"Channels aren't available on your plan. Upgrade to activate one."*

## Set up a channel

<div class="grid cards" markdown>

-   :lucide-message-circle:{ .lg } **[WhatsApp](whatsapp.md)**

    Meta app, Phone Number ID, access token, webhook and templates.

-   :lucide-send:{ .lg } **[Telegram](telegram.md)**

    Create a bot with @BotFather and paste its token.

-   :lucide-mail:{ .lg } **[Email](email.md)**

    SMTP for sending, IMAP for automatic replies.

-   :lucide-phone:{ .lg } **[SMS](sms.md)**

    Twilio, Plivo or Telnyx: your account details, a number and the webhook.

-   :lucide-message-circle:{ .lg } **[Messenger](messenger.md)**

    Continue with Facebook and choose your Page.

-   :lucide-instagram:{ .lg } **[Instagram](instagram.md)**

    Professional account linked to a Page, then Continue with Facebook.

-   :lucide-phone:{ .lg } **[Viber](viber.md)**

    Bot authentication token; webhook registered for you.

-   :lucide-message-square:{ .lg } **[LINE](line.md)**

    Channel secret and access token; switch on "Use webhook".

-   :lucide-slack:{ .lg } **[Slack](slack.md)**

    Bot token, signing secret and the Request URL.

</div>

## No message is lost

For Messenger, Instagram, Viber, LINE and Slack, every incoming message is checked against the platform's signature and **stored before it is answered**. If answering fails — the AI provider is down, a database hiccup — it is retried automatically (after 30 seconds, 2, 10 and 30 minutes, then 2 hours). If it still fails, the workspace owner gets an alert and the message is kept so support can process it again. A platform re-sending the same message never produces a second reply.

Replies that fail to send are retried when the failure is temporary (network, rate limit, platform outage). The retry happens in the background — after 30 seconds, 2 and 10 minutes — so a reply waiting to be retried never holds up the lead's next message or anyone else's. Meanwhile the message shows as *pending* in the conversation. If the last try fails, it turns *failed* and the owner gets an alert.

## Links in greeting emails

When a campaign's first message goes out by **email**, it includes one-tap links to the chat apps that campaign uses, next to the lead's [web chat link](../../engage/web-chat.md). Each link carries a short code for that lead, so when they tap it and write, the chat is added to **their** lead and conversation — not a new, unknown contact.

| Channel | Link | Shown when |
|---|---|---|
| WhatsApp | `wa.me/<number>` with a pre-filled message | the number is set on the channel |
| Telegram | `t.me/<bot>?start=…` | the bot username is set |
| Messenger | `m.me/<page>?ref=…` | always (from the connected Page) |
| Instagram | `ig.me/m/<username>?ref=…` | always (from the connected account) |
| Viber | a link that opens your bot in Viber | the webhook was connected at least once |
| LINE | `line.me/R/oaMessage/<basic ID>` with a pre-filled message | the webhook was connected at least once |

SMS greetings carry only the web chat link (texts stay short), and WhatsApp greetings carry none. **Slack** never gets a link: a lead can't message a bot that lives in your company's Slack workspace.
