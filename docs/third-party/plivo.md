# Plivo

An SMS channel can run on your own **Plivo** account instead of Twilio. Then add the channel in [[ app.name ]]: see [SMS → Plivo](../setup/channels/sms.md#plivo).

## 1. Get your credentials

<div class="steps" markdown>

1. Sign up or sign in at [console.plivo.com](https://console.plivo.com/).
2. On the **Overview** page, copy the **Auth ID** and **Auth Token**.

</div>

## 2. Get a phone number

<div class="steps" markdown>

1. Go to **Phone Numbers → Buy Numbers**.
2. Choose the country and tick **SMS**.
3. Buy the number and enter it in [[ app.name ]] in international format, e.g. `+14155550123`.

</div>

## 3. Point incoming texts at [[ app.name ]]

Plivo sends incoming texts to the **Message URL** of an *application* that your number uses. After adding the channel in [[ app.name ]], copy its **Webhook URL**, then:

<div class="steps" markdown>

1. Go to **Messaging → Applications → XML** and click **Add New Application**.
2. Enter a name, paste the URL as **Message URL** and set the method to **POST**. Leave the other URLs empty.
3. Click **Create Application**.
4. Go to **Phone Numbers → Your Numbers**, click your number, choose the new application under **Application Type → XML Application**, and click **Update**.

</div>

!!! warning "Changed your Auth Token?"
    Plivo signs every incoming text with your **Auth Token**, and [[ app.name ]] refuses texts whose signature doesn't match. After you rotate the token in Plivo, paste the new one into the channel in [[ app.name ]].

## Compliance and limits

- **Trial accounts** can only text numbers added under **Phone Numbers → Sandbox Numbers**.
- **United States**: texting US numbers needs **10DLC** registration or a verified toll-free number. See [US texting registration (10DLC)](us-texting-10dlc.md) — Plivo's console has its own **10DLC** page for it.
- **India**: Plivo no longer carries domestic SMS within India. Use Twilio for Indian numbers.
- STOP / START: a lead who texts STOP isn't texted again from the workspace. Check Plivo's opt-out settings so the lead also gets the confirmation text.
- Plivo bills every message, including [agent alerts](../setup/human-agents.md#sms).

## Debugging

**Messaging → Logs** shows every message, and the response our webhook returned.

[Official docs: Plivo messaging](https://www.plivo.com/docs/messaging/){ .md-button }
