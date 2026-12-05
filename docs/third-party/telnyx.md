# Telnyx

An SMS channel can run on your own **Telnyx** account instead of Twilio. Then add the channel in [[ app.name ]]: see [SMS → Telnyx](../setup/channels/sms.md#telnyx).

## 1. Create an API key

<div class="steps" markdown>

1. Sign up or sign in at [portal.telnyx.com](https://portal.telnyx.com/) (Mission Control).
2. Go to **API Keys** (under your account menu) and click **Create API Key**.
3. Copy it into **API Key** in [[ app.name ]]. It's shown only once.

</div>

## 2. Copy the public key

Go to **Keys & Credentials → Public Key** and copy the key into **Public Key** in [[ app.name ]]. Telnyx signs every webhook with its private key, and we check the signature with this public key — so nobody else can post fake messages to your webhook URL.

## 3. Set up a messaging profile and number

<div class="steps" markdown>

1. Go to **Messaging → Messaging Profiles** and click **Add new profile**. Give it a name.
2. Under **Inbound**, you'll paste the webhook URL in step 4. Leave it for now, or come back after adding the channel.
3. Buy a number with SMS (**Numbers → Search & Buy Numbers**) and assign it to the profile (**Numbers → My Numbers → Messaging Profile**).
4. Enter the number in [[ app.name ]] in international format, e.g. `+14155550123`.

</div>

## 4. Point incoming texts at [[ app.name ]]

After adding the channel in [[ app.name ]], copy its **Webhook URL**. In the messaging profile, under **Inbound**, paste it as **Webhook URL**, choose **API v2**, and save.

!!! info "Webhooks must be fresh"
    We refuse a Telnyx webhook that is more than 5 minutes old (that stops replayed requests). This only matters if your server's clock is wrong.

## Compliance and limits

- **United States**: texting US numbers needs **10DLC** registration or a verified toll-free number. See [US texting registration (10DLC)](us-texting-10dlc.md).
- STOP / START: Telnyx recognises the keywords itself, and tells us, so a lead who texts STOP isn't texted again from the workspace. Telnyx sends the confirmation text from the messaging profile's opt-out settings.
- Telnyx bills every message, including [agent alerts](../setup/human-agents.md#sms).

## Debugging

**Messaging → Message Detail Records** shows every message; the messaging profile shows failed webhook deliveries.

[Official docs: Telnyx messaging](https://developers.telnyx.com/docs/messaging){ .md-button }
