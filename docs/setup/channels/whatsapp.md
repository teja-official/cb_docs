# WhatsApp

Connect a WhatsApp Business number through a **provider**: **Meta's WhatsApp Cloud API** (the default, your own Meta app), **360dialog** (a Meta partner: one API key) or **Twilio**. Pick it under **Provider** when you add the channel. Not sure which one? See [Choosing a provider](choosing-a-provider.md).

<span class="tj-path">Setup › **Channels** › **Add Channel** › **WhatsApp**</span>

This page starts with **Meta Cloud API**. Using another provider? Jump to [With 360dialog](#with-360dialog) or [With Twilio](#with-twilio). [Message templates](#message-templates) apply to all three.

## Before you start (Meta Cloud API)

You need a Meta developer app with the WhatsApp product and a permanent access token. If you don't have them yet, follow [Meta app for WhatsApp](../../third-party/meta-whatsapp-cloud-api.md) first — it takes about 15 minutes.

| You'll need | Where to find it in Meta |
|---|---|
| **Phone Number ID** | WhatsApp → API Setup, under **From** |
| **Access Token** | A **System User** token with `whatsapp_business_messaging` and `whatsapp_business_management` |
| **App Secret** | App settings → Basic → **App secret** (click **Show**) |
| **WhatsApp Business Account ID** *(recommended)* | WhatsApp → API Setup, or Business Settings → Accounts → WhatsApp accounts |
| **Display Phone Number** *(optional)* | The number shown next to the Phone Number ID |

!!! warning "Don't use the temporary token"
    The token on Meta's **API Setup** page expires after 24 hours. Use it for testing only — for real use, generate a System User token.

## Add the channel

<div class="steps" markdown>

1. In **Channels**, click **Add Channel** and choose **WhatsApp**.
2. Keep **Provider** on **Meta Cloud API** and enter a **Connection Name**.
3. Paste the **Access Token**, **Phone Number ID** and **App Secret**.
4. Paste the **WhatsApp Business Account ID**. It's optional, but with it we connect the webhook for you and check your message template.
5. Optional: **Display Phone Number** — the number customers see on WhatsApp, used in follow-up messages (e.g. a "Chat on WhatsApp" link).
6. Leave **Verify Token** blank — we create one.
7. *(Recommended)* Add a [greeting template](#message-templates) now, so this channel can message new leads first.
8. Click **Add Channel**.

</div>

!!! info "Why the App Secret?"
    Meta signs every message it forwards to us with your app's App Secret. [[ app.name ]] checks that signature and refuses anything that doesn't match, so nobody can send fake "lead messages" to your webhook URL. The App Secret is also checked when you save: if it belongs to a different app, saving fails and says so.

The next screen shows **Webhook connected in Meta** once we've subscribed your app to the WhatsApp Business Account and pointed this number's webhook at us. If it fails, it says why and has a **Try again** button. If it says *Still connecting*, open the channel again in a minute.

## Finish in Meta (two manual steps)

Meta has no API for these, so you do them once per app:

<div class="steps" markdown>

1. **Subscribe to "messages".** In Meta, open **WhatsApp → Configuration → Webhook fields**, click **Manage**, and subscribe to **messages**.
2. **Switch the app to Live mode** (toggle at the top of the App Dashboard). Meta doesn't send some webhooks while an app is in Development mode.

</div>

Then make sure the channel is **active** in [[ app.name ]] — messages are only accepted while it's on.

## Test it

From your own phone, send a WhatsApp text to the business number. It should appear in **Conversations**, and the AI should reply, within a few seconds. No template is needed for this — you messaged first.

## Without a WhatsApp Business Account ID

If you'd rather set the webhook up by hand:

<div class="steps" markdown>

1. After saving, copy the **Webhook URL** and **Verify Token** from the next screen (later: the :lucide-copy: icon on the channel's row, or **Edit Channel**).
2. In Meta open **WhatsApp → Configuration → Webhook → Edit**. Paste the URL as **Callback URL**, paste the **Verify Token**, and click **Verify and save**.
3. Subscribe your app to the WhatsApp Business Account once:

    ```http
    POST https://graph.facebook.com/v24.0/<WABA_ID>/subscribed_apps
    Authorization: Bearer <ACCESS_TOKEN>
    ```

    Without this, Meta's **Test** button works but real messages don't arrive.

4. Do the two manual steps above: subscribe to **messages** and switch the app to **Live** mode.

</div>

## With 360dialog

[360dialog](../../third-party/360dialog.md) hosts your number on Meta's Cloud API, so leads see exactly the same WhatsApp experience (buttons, "typing…"). You only need its **API Key**; we connect the webhook for you.

<div class="steps" markdown>

1. In the 360dialog Client Hub open **Channels → your number → API Settings → Generate API key**, and copy the key. It's shown only once.
2. In **Channels**, click **Add Channel**, choose **WhatsApp** and set **Provider** to **360dialog**.
3. Enter a **Connection Name** and paste the **API Key**. *(Optional)* **Display Phone Number** — used in "Chat on WhatsApp" links.
4. *(Recommended)* Add a [greeting template](#message-templates).
5. Click **Add Channel**. We check the key with 360dialog, then point the number's webhook at this channel.

</div>

The next screen shows **Webhook connected in 360dialog**. If it fails, it says why and has a **Try again** button. Nothing needs to be pasted into 360dialog by hand.

!!! info "How messages are checked"
    360dialog doesn't sign its webhooks. When we connect the webhook, we give 360dialog a secret that it sends with every message, and [[ app.name ]] refuses any request without it. The secret is created for you and never shown.

!!! warning "New API key?"
    Generating a new key in 360dialog cancels the old one at once. Paste the new key into **Edit Channel** — saving it also reconnects the webhook.

## With Twilio

Use a WhatsApp sender on your [Twilio](../../third-party/twilio.md#whatsapp) account.

<div class="steps" markdown>

1. In Twilio register your number as a WhatsApp sender (**Messaging → Senders → WhatsApp senders**), or use the **Sandbox** number to test.
2. In **Channels**, click **Add Channel**, choose **WhatsApp** and set **Provider** to **Twilio**.
3. Enter a **Connection Name**, the **Account SID** and **Auth Token** (Twilio Console → **Account Info**), and the **WhatsApp Number** in international format, e.g. `+14155550123`.
4. *(Recommended)* Add a [greeting template](#message-templates) — for Twilio it's a **Content SID** (`HX…`).
5. Click **Add Channel** and copy the **Webhook URL** from the next screen.
6. In Twilio open **Messaging → Senders → WhatsApp senders → your number**, paste it as **Webhook URL for incoming messages** (method **POST**) and save. Sandbox: **Messaging → Try it out → WhatsApp sandbox settings → When a message comes in**.

</div>

Good to know with Twilio:

- Twilio has no reply buttons outside templates, so product menus are sent as a **numbered list**; the lead answers with the number.
- There is no "typing…" indicator.
- Incoming messages must carry Twilio's signature, made with the **Auth Token**. After you change the token in Twilio, update it here too.

## Message templates

WhatsApp only lets businesses send free-form messages within **24 hours of the lead's last message**. Outside that window — including the very first message to a lead from an ad — Meta requires an **approved template**.

| Template | When it's used | Required? |
|---|---|---|
| **Greeting template** (WhatsApp Template ID) | First message to new leads (e.g. from Meta or Google Ads) | Yes, to use WhatsApp as a campaign's **first-message channel** |
| **Follow-up template** | Automatic follow-ups to leads who didn't reply to the greeting | Yes, if those follow-ups should go out on WhatsApp — or tick **Reuse this greeting template for follow-ups** |

Full instructions — creating the template in WhatsApp Manager, **Fetch from Meta** / **Fetch from 360dialog**, Twilio Content SIDs, filling variables, languages — are in [Message templates](message-templates.md#whatsapp-templates).

## Troubleshooting

??? question "Not receiving messages? (360dialog or Twilio)"
    - Check the channel is **active**.
    - **360dialog**: open **Edit Channel** and check the webhook status; click **Try again** if it failed. Our server must be reachable over HTTPS on a normal domain (360dialog refuses URLs with a port or an underscore).
    - **Twilio**: check the URL in the sender's settings is exactly the one shown here, with method **POST**, and that the **Auth Token** matches your account's current one (Twilio's **Monitor → Logs → Errors** shows a 403 otherwise).

??? question "Not receiving messages? (Meta Cloud API)"
    - Check the channel is **active** — inactive channels reject Meta's webhooks.
    - Open **Edit Channel** and check the webhook status. If it failed, fix the reason shown and click **Try again**.
    - Check **messages** is subscribed under **WhatsApp → Configuration → Webhook fields**.
    - Switch your Meta app to **Live** mode.
    - Check the **App Secret**. Messages whose signature doesn't match it are refused, so after **Reset** of the App Secret in Meta, paste the new one in **Edit Channel**. It must be the secret of the app the webhook belongs to.
    - Text messages and button taps are answered. Photos, videos, voice messages, documents, stickers, locations and contact cards arrive as a note such as *[Photo]* (with the caption, if any), so you can see something was sent. Reactions are ignored.

??? question "New leads don't get a WhatsApp greeting"
    The channel needs a saved, **Approved** greeting template, and the campaign's first-message channel must be this WhatsApp channel. Check **Lead Sources → (connection) → Message status** for failed messages and the reason.

??? question "Saving says the App Secret doesn't match"
    The App Secret must come from the same Meta app as the access token. Open that app in [Meta for Developers](https://developers.facebook.com/apps/), go to **App settings → Basic**, click **Show** next to **App secret** and copy it again.

??? question "The access token stopped working"
    You probably used the 24-hour token from API Setup. Generate a System User token (see [Meta app for WhatsApp](../../third-party/meta-whatsapp-cloud-api.md#3-create-a-permanent-access-token)) and paste it in **Edit Channel**.

[Official docs: Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api/get-started){ .md-button }
