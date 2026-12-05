# 360dialog

[360dialog](https://www.360dialog.com/) is a Meta Business Solution Provider: it hosts your WhatsApp Business number on Meta's Cloud API and gives you one API key per number. With it you skip creating a Meta developer app. Then add the channel in [[ app.name ]]: see [WhatsApp → With 360dialog](../setup/channels/whatsapp.md#with-360dialog).

## 1. Connect your number

<div class="steps" markdown>

1. Sign up at [hub.360dialog.com](https://hub.360dialog.com/) and start the onboarding for a new number.
2. Follow the embedded Meta sign-up: log in with Facebook, choose (or create) your Meta Business account and WhatsApp Business account, and verify the phone number with a code.
3. Wait until the number shows as **Running** in the Client Hub under **Channels**.

</div>

A number already on WhatsApp's phone app must be removed from it first; one number can only be on one WhatsApp service at a time.

## 2. Generate the API key

<div class="steps" markdown>

1. In the Client Hub open **Channels**, click your number, and find **API Settings**.
2. Click the three dots → **Generate new API key**, type `GENERATE` and confirm.
3. Copy the key right away — it's shown only once — and paste it into **API Key** in [[ app.name ]].

</div>

!!! warning "One key per number"
    API keys are per phone number, and generating a new key cancels every older key for that number. If you generate one, paste it into the channel in [[ app.name ]] too.

If the Hub says **Managed by partner**, your number was set up by another 360dialog partner, and only they can give you a key.

## 3. Webhook

Nothing to do: when you save the channel, [[ app.name ]] sets the number's webhook in 360dialog for you, with a secret header that proves each message comes from 360dialog. You can see it in the Client Hub under **API Settings** afterwards — don't change it there, or incoming messages stop.

## 4. Message templates

Create templates in [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/) (or the Client Hub's **Templates** page) and wait until they're **Approved**. In [[ app.name ]], enter the template's name and click **Fetch from 360dialog**: see [Message templates](../setup/channels/message-templates.md#whatsapp-templates).

## Costs

360dialog charges a monthly fee per number on top of Meta's per-conversation prices — check [360dialog's pricing](https://www.360dialog.com/pricing).

[Official docs: 360dialog](https://docs.360dialog.com/){ .md-button }
