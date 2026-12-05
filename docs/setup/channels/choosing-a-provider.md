# Choosing a provider (SMS & WhatsApp)

SMS and WhatsApp messages travel through a **provider**: a company you have an account with that delivers the messages and passes the replies back. Each SMS or WhatsApp channel has one provider, and you pick it when you add the channel.

<span class="tj-path">Setup › **Channels** › **Add Channel** › **SMS** or **WhatsApp** › **Provider**</span>

Every provider gets the same features in [[ app.name ]]: AI conversations, follow-ups, handoffs, STOP handling and duplicate protection. What differs is pricing, coverage, templates and how the webhook is set up.

## WhatsApp

| | **Meta Cloud API** *(default)* | **360dialog** | **Twilio** |
|---|---|---|---|
| **Who it suits** | Teams happy to set up a Meta developer app | Teams who want the simplest setup | Teams already on Twilio |
| **What you enter** | Access Token, Phone Number ID, App Secret (+ Business Account ID) | API Key | Account SID, Auth Token, WhatsApp number |
| **Webhook** | Connected for you (with the Business Account ID); 2 manual steps in Meta | Connected for you | You paste it into Twilio |
| **How we check incoming messages** | Meta's signature (App Secret) | A secret header we register with 360dialog | Twilio's signature (Auth Token) |
| **Templates** | Template name + language, **Fetch from Meta** | Template name + language, **Fetch from 360dialog** | Content SID (`HX…`), **Fetch from Twilio** |
| **Product menus** | Tappable buttons and lists | Tappable buttons and lists | Numbered text list |
| **"Typing…" indicator** | Yes | Yes | No |
| **Cost** | Meta's prices only | Meta's prices + 360dialog's monthly fee | Meta's prices + Twilio's per-message fee |
| **Setup guide** | [WhatsApp](whatsapp.md) · [Meta app](../../third-party/meta-whatsapp-cloud-api.md) | [WhatsApp → 360dialog](whatsapp.md#with-360dialog) · [360dialog](../../third-party/360dialog.md) | [WhatsApp → Twilio](whatsapp.md#with-twilio) · [Twilio](../../third-party/twilio.md#whatsapp) |

## SMS

| | **Twilio** *(default)* | **Plivo** | **Telnyx** |
|---|---|---|---|
| **Who it suits** | Most teams; widest country coverage | US / Canada texting at lower prices | Teams who want low prices and their own carrier network |
| **What you enter** | Account SID, Auth Token, number | Auth ID, Auth Token, number | API Key, number, Public Key |
| **Webhook** | You paste it into the number's settings | You paste it into a Plivo application | You paste it into a messaging profile |
| **How we check incoming texts** | Twilio's signature (Auth Token) | Plivo's signature (Auth Token) | Telnyx's signature (Public Key) |
| **First message to new leads** | AI-written, or a Content Template | AI-written | AI-written |
| **STOP / START** | Handled | Handled | Handled |
| **Setup guide** | [SMS](sms.md) · [Twilio](../../third-party/twilio.md) | [SMS → Plivo](sms.md#plivo) · [Plivo](../../third-party/plivo.md) | [SMS → Telnyx](sms.md#telnyx) · [Telnyx](../../third-party/telnyx.md) |

A lead who texts **STOP** is never texted again from this workspace until they text **START**, whichever provider you use. The confirmation text ("You have been unsubscribed…") is sent by the provider's own opt-out handling, so make sure it's switched on in your provider account (Twilio: Advanced Opt-Out; Plivo and Telnyx: the opt-out settings of your number or messaging profile).

!!! tip "Need SMS templates?"
    Some countries only deliver business texts that match a registered template (for example DLT in India). Only **Twilio** supports SMS templates in [[ app.name ]] today, so choose Twilio for those countries.

Prices and coverage change often: check each provider's own pricing page for the countries you text.

## Switching a channel to another provider

You can move an existing channel to another provider without losing its conversations, leads or campaign settings.

<div class="steps" markdown>

1. Create an account with the new provider and get its details (see the guides above).
2. In **Channels**, click **Edit** on the channel and choose the new **Provider**.
3. Enter the new provider's details. A note reminds you that they replace the saved ones when you save.
4. Click **Save Changes**. We check the new details with the provider before saving; nothing changes if they're wrong.
5. Set up the webhook in the new provider: copy the channel's **Webhook URL** (it stays the same) and paste it there. With 360dialog this happens for you.
6. Switch the old provider's webhook off, so it stops sending messages to the old setup.

</div>

!!! warning "Templates differ between providers"
    WhatsApp templates are re-checked with the new provider. Meta and 360dialog use the template **name**, Twilio a **Content SID**. When you switch between those, enter the template again. Meta ↔ 360dialog keeps it.

Messages sent before the switch keep their history. Replies to them go out through the new provider.
