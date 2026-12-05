# SMS

Text leads through your own account with an SMS **provider**: **Twilio** (the default), **Plivo** or **Telnyx**. The provider delivers your texts and forwards replies to a webhook URL that we generate — you paste it into the provider once. Not sure which one to use? See [Choosing a provider](choosing-a-provider.md).

<span class="tj-path">Setup › **Channels** › **Add Channel** › **SMS**</span>

## Add the channel

<div class="steps" markdown>

1. In **Channels**, click **Add Channel** and choose **SMS**.
2. Under **Provider**, choose **Twilio**, **Plivo** or **Telnyx**.
3. Enter a **Connection Name**.
4. Fill in the provider's details (see your provider below) and the **Phone Number** in international format, e.g. `+14155550123`.
5. Click **Add Channel** and make sure **Activate channel** is on. Incoming texts are only accepted while the channel is active.
6. Copy the **Webhook URL** from the next screen and paste it into your provider (see below). You can copy it again later with the :lucide-copy: icon on the channel's row or in **Edit Channel**.

</div>

We check the details with the provider when you save (no text is sent). If they're wrong, saving fails and says which field to fix.

## Twilio

| You'll need | Where to find it |
|---|---|
| **Account SID**, **Auth Token** | Twilio Console home → **Account Info** |
| **Phone Number** | An SMS-capable Twilio number — see [Twilio](../../third-party/twilio.md) |

**Connect the webhook in Twilio:**

<div class="steps" markdown>

1. In Twilio go to **Phone Numbers → Manage → Active numbers** and click your number.
2. In the **Messaging configuration** section, next to **A message comes in**, choose **Webhook**, paste the URL, set the method to **HTTP POST**, and click **Save**.

</div>

Leave Twilio's **Status callback URL** empty — only the "A message comes in" webhook is needed.

*(Optional)* Add an [SMS template](#sms-template-optional-twilio) for the first message to new leads.

## Plivo

| You'll need | Where to find it |
|---|---|
| **Auth ID**, **Auth Token** | Plivo console → **Overview** |
| **Phone Number** | An SMS-capable Plivo number — see [Plivo](../../third-party/plivo.md) |

**Connect the webhook in Plivo:**

<div class="steps" markdown>

1. In Plivo go to **Messaging → Applications → XML → Add New Application**.
2. Give it a name, paste the URL as **Message URL**, set the method to **POST**, and click **Create Application**.
3. Open **Phone Numbers → Your Numbers**, click your number, choose that application, and save.

</div>

## Telnyx

| You'll need | Where to find it |
|---|---|
| **API Key** | Mission Control → **API Keys** |
| **Phone Number** | A Telnyx number assigned to a messaging profile — see [Telnyx](../../third-party/telnyx.md) |
| **Public Key** | Mission Control → **Keys & Credentials → Public Key** |

**Connect the webhook in Telnyx:**

<div class="steps" markdown>

1. In Telnyx go to **Messaging → Messaging Profiles** and open the profile your number uses.
2. Under **Inbound**, paste the URL as **Webhook URL** (API version 2) and save.

</div>

!!! info "Why the Public Key?"
    Telnyx signs every text it forwards with its private key. [[ app.name ]] checks the signature with your account's **Public Key** and refuses anything that doesn't match — or that is more than 5 minutes old — so nobody can send fake "lead messages" to your webhook URL.

## Test it

Send a text to your number from your own phone. It should appear in **Conversations** within a few seconds.

## SMS template (optional, Twilio)

Some countries and carriers only deliver business texts that match a registered template (for example **DLT** in India). Without a template, the first SMS to each new lead is written by the AI.

With **Twilio** you can use a Content Template for the first message: see [Message templates → SMS templates](message-templates.md#sms-templates). Replies to leads who text back stay AI-written. Plivo and Telnyx channels always send AI-written texts; leave the template empty.

## Good to know

- **Trial accounts** can only text numbers you've verified with the provider first (Twilio: **Verified Caller IDs**; Plivo: **Sandbox Numbers**).
- **Registration rules**: some countries require registration before texts are delivered. For US numbers, see [US texting registration (10DLC)](../../third-party/us-texting-10dlc.md). India needs DLT. Check your provider's regulatory guidance for other countries.
- **STOP replies**: a lead who replies STOP is never texted again until they reply START. Their text follow-ups stop, and their status is kept. STOP is recorded even while the channel is off. See [Leads → Opt-outs](../../engage/leads.md#opt-outs).
- **Picture messages** (MMS) without text arrive as a note such as *[Photo]*.
- **No double replies**: if the provider sends the same text twice (they retry when our answer is slow), the lead gets one reply.
- **Signed requests only**: every incoming text must carry the provider's signature (Twilio and Plivo: made with the **Auth Token**; Telnyx: checked with the **Public Key**). If you change the token or key at the provider, update it here too.
- **Switching provider** keeps the channel's conversations: see [Choosing a provider → Switching](choosing-a-provider.md#switching-a-channel-to-another-provider).
- Every message (including agent alerts) is billed by your provider.
- SMS to leads include their personal [web chat link](../../engage/web-chat.md).

## Troubleshooting

??? question "Texts never show up in Conversations"
    Check that the channel is **active**, the URL was pasted exactly as copied, and the method is **POST**. A **403** in the provider's logs means the signature check failed:

    - **Twilio / Plivo**: the **Auth Token** saved in the channel doesn't match your account's current one, or the URL in the provider differs from the one shown here.
    - **Telnyx**: the **Public Key** is from another account, or your server's clock is more than 5 minutes off.

    Logs: Twilio **Monitor → Logs → Errors**; Plivo **Messaging → Logs**; Telnyx **Messaging → Message Detail Records** and the messaging profile's webhook log.

??? question "Outbound texts fail"
    On a trial account, verify the recipient number first. Otherwise check the number's SMS capability for that country, and any registration requirement ([10DLC](../../third-party/us-texting-10dlc.md), DLT). A message marked *opted out* went to a lead who replied STOP. With Telnyx, the number must be assigned to a messaging profile.

??? question "Saving says a field is wrong"
    We check the details with the provider before saving. Copy them again from the provider's console: Twilio **Account Info**, Plivo **Overview**, Telnyx **API Keys** and **Public Key**. The phone number must be in international format with `+`.
