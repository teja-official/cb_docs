# Troubleshooting

Start with the section that matches what you see. Most problems come down to something being **inactive**, a **missing template**, or an **expired token or key**.

!!! tip "Turn on error alerts"
    [Account settings → Emails → Error alerts](../account/account-settings.md#emails) emails you when an AI model, channel, lead source or follow-up fails — usually with the reason.

## Messages from leads don't arrive

??? question "WhatsApp"
    - The channel is **active** in **Channels**.
    - **Edit Channel** shows **Webhook connected in Meta** — if it failed, fix the reason and click **Try again**.
    - **messages** is subscribed under **WhatsApp → Configuration → Webhook fields** in Meta.
    - The Meta app is in **Live** mode.
    - Only text messages and button taps are handled; images, voice notes and reactions are ignored.

    [WhatsApp guide](../setup/channels/whatsapp.md#troubleshooting)

??? question "Telegram"
    - The channel is active and not showing **Webhook pending**. If it is, re-register the webhook from the channel's menu.
    - The bot token isn't used by another tool or bot platform at the same time.

    [Telegram guide](../setup/channels/telegram.md)

??? question "SMS"
    - The channel is active.
    - The webhook in your provider is the exact URL from [[ app.name ]], method **POST** (Twilio: the number's **A message comes in**; Plivo: the application's **Message URL**; Telnyx: the messaging profile's **Webhook URL**).
    - The provider's logs show what went wrong (Twilio **Monitor → Logs → Errors**, Plivo **Messaging → Logs**, Telnyx **Message Detail Records**).

    [SMS guide](../setup/channels/sms.md#troubleshooting)

??? question "Messenger or Instagram"
    - The channel is active, and **Edit Channel** shows **Webhook connected in Meta**. If not, click **Try again** or **Reconnect with Facebook**.
    - Instagram: **Allow access to messages** is on in the Instagram app (*Settings › Messages and story replies › Message controls › Connected tools*).
    - Test from an account that isn't an admin of the Page.
    - Replies show *"Meta only allows replies … within 24 hours"*: the lead's last message is older than Meta allows. See [the 24-hour rule](../setup/channels/messenger.md#metas-24-hour-rule).

??? question "Viber, LINE or Slack"
    - The channel is active and **Edit Channel** shows the webhook as connected. Click **Try again** if it failed.
    - LINE: **Use webhook** is switched on in the LINE Developers Console, and auto-response messages are off.
    - Slack: the Request URL shows **Verified** in *Event Subscriptions*, and `message.im` is subscribed. Only direct messages to the app are answered.
    - Got an alert that a lead's message couldn't be handled? Fix the cause it names, then [contact support](../account/support.md) to have that message processed again.

    [Viber](../setup/channels/viber.md) · [LINE](../setup/channels/line.md) · [Slack](../setup/channels/slack.md)

??? question "Email replies"
    The channel needs **Incoming Mail (IMAP)** configured. Without it, email is outbound only.

    [Email guide](../setup/channels/email.md#with-and-without-imap)

## Leads from ads don't come in

??? question "Meta Ads"
    - The connection is **Active** and **Enabled** in **Lead Sources**.
    - The form is connected to a nurture (check the **Lead forms** table). New forms need **Check again**.
    - The Lead Ads Testing Tool shows no **Lead Access Manager** warning — if it does, see [Meta Business Suite lead access](../third-party/meta-lead-access.md).
    - Only Instant Forms send leads; website forms don't.

    [Meta Ads guide](../setup/lead-sources/meta-ads.md#not-receiving-leads)

??? question "Google Ads"
    - The connection is **Enabled**.
    - The URL and Key in the lead form match exactly (re-paste after regenerating the key).
    - **Send test data** turns the setup page green.

    [Google Ads guide](../setup/lead-sources/google-ads.md#not-receiving-leads)

## Leads come in but get no first message

??? question "Check the message status"
    Open the connection in **Lead Sources** and look at **Message status**. **Failed** shows the reason; **Skipped** means there was nothing to send to (no valid email/phone).

??? question "Common causes"
    - The campaign's **first-message channel** is inactive, or was removed.
    - WhatsApp: no approved **greeting template** saved on the channel.
    - The lead has no email/phone for that channel.
    - The AI model has no credit, or no AI model is active.
    - The campaign is paused.

    Fix the cause, then **Resend all failed** — nothing is ever sent twice. [Managing connections](../setup/lead-sources/managing-connections.md#resend-failed-messages)

## The AI doesn't reply, or replies badly

??? question "No reply at all"
    - An **active AI model** exists and its key passes **Test**.
    - The provider account has credit.
    - The campaign is **active** and the channel is enabled on it.
    - Someone hasn't **taken over** the conversation (the AI stops while an agent is in control).
    - The AI model itself failed — for example the provider was overloaded, the key was rejected or the account ran out of credit. The lead **isn't shown any error**; their message waits in **Conversations**. You get an **AI couldn't reply** notification (and the owner an error email). If you have human agents, the conversation is handed to one of them so a person answers. A follow-up the lead asked for is tried again a few times, 15 minutes apart, while the outage lasts.

??? question "Wrong or vague answers"
    - The answer isn't in the knowledge base — add it (a **Q:**/**A:** pair in the **FAQs** block is the most direct fix).
    - Content is vague or marketing-style — rewrite it as specific facts.
    - You changed the knowledge base but didn't **Process KB** again.
    - Test in **Test Chat** until it's right. [Knowledge base](../nurture-campaigns/knowledge-base.md#writing-tips)

??? question "The AI ignores my instructions"
    Instructions in knowledge blocks are ignored by design — put them in the **Instructions** tab. Instructions that clash with the fixed rules (e.g. asking for contact details more than once) are also ignored.

## Follow-ups

??? question "No-reply follow-ups aren't sent"
    - **Follow up automatically when a lead doesn't reply** is on for the campaign.
    - WhatsApp: a **follow-up template** is saved, or **Reuse this greeting template for follow-ups** is ticked.
    - It's not quiet hours in the lead's timezone — the follow-up is moved to the end of the window.
    - The lead hasn't replied anywhere, opened their chat link, or been taken over by an agent (these stop the sequence).

??? question "Messages go out at night"
    Check **Settings → Quiet hours** is on. Greetings to brand-new leads, replies, and call-backs at a time the lead chose are sent at any hour by design.

## Handoffs

??? question "Agents don't get alerts"
    - The agent is **Available for handoffs** and below **Max concurrent chats**.
    - Telegram: the agent tapped **Start** in your workspace's bot, and the Chat ID is the number from @userinfobot (not a @username).
    - SMS on a trial account: the agent's number is verified with your provider (Twilio **Verified Caller IDs**, Plivo **Sandbox Numbers**).
    - Email: check spam, and add your sending address to contacts.
    - The workspace channel used for alerts is active.

??? question "Nothing is ever handed off"
    You need at least one agent, and the plan feature *Human takeover of AI chats*. Raise the campaign's thresholds if you want more handoffs.

## Account and billing

??? question "Everything is locked"
    The workspace has no active plan. Owners: go to **Billing → Subscription**. Members: ask the workspace owner. [Choose a plan](../getting-started/choose-a-plan.md)

??? question "I didn't get the verification or sign-in code"
    Check spam and wait a minute. Codes expire — request a new one. Disposable email addresses can't be used.

??? question "It says 'Too many attempts. Please try again in …'"
    Sign-in, sign-up, code and password-reset requests are rate limited to protect your account. Wait for the time shown, then try again. Use the newest code you already received — requesting more doesn't speed things up.

??? question "Changing my email asks for a code from my old address"
    That's on purpose: a change needs a code from your current email and one from the new email. If you can no longer open the old inbox, [contact support](../account/support.md). [Change your login email](../account/profile.md#change-your-login-email)

??? question "A page I need isn't in my sidebar"
    Your role doesn't include its permission. Ask an admin to update your role in **Team & Workspace**. [Permissions](permissions-reference.md)

??? question "Pop-up blocked when connecting Facebook or Google"
    Allow pop-ups for [[ app.name ]] in your browser's address bar, then try again.

??? question "The app shows old data"
    If the live-status dot in the top bar is grey, the real-time connection dropped. Reload the page.
