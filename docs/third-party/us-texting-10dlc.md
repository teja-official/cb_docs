# US texting registration (A2P 10DLC)

To text leads with US phone numbers, US carriers require you to register who you are and what you send. Twilio, Plivo and Telnyx all block texts from unregistered US numbers, so **register before you go live** in [[ app.name ]]. This applies whether or not your business is in the US. What matters is that the leads have US numbers.

"A2P 10DLC" means *application-to-person* texting from a *10-digit long code*, an ordinary local number like `+1 415 555 0123`. Registration is done in your SMS provider's account, not in [[ app.name ]].

!!! note "Plivo or Telnyx?"
    The steps below use the Twilio console. The registration itself (brand, campaign, sample messages, opt-in wording) is the same with every provider: Plivo and Telnyx each have a **10DLC** section in their console for brands and campaigns (see [Plivo](plivo.md) and [Telnyx](telnyx.md)). Once the campaign is approved, assign your number to it there.

!!! info "Which number type should I use?"
    | Number | Registration | Good for |
    |---|---|---|
    | **Local (10DLC)** | Brand + campaign registration (this page) | Most businesses: familiar local number, good throughput once approved. |
    | **Toll-free** (`+1 8xx`) | **Toll-free verification**, a single form in Twilio | A quicker start, or if you can't register a brand. Unverified toll-free numbers are blocked too. |

    Short codes (5–6 digits) cost far more and take months, so they aren't covered here.

## Before you start

Have these ready. Missing or mismatched details are the most common reason registrations are rejected.

- **Your legal business name and tax ID** (US: EIN) exactly as the IRS has them. Without an EIN, register as a **Sole Proprietor** (lower sending limits).
- **A public website** that shows your business name and what you sell.
- **A privacy policy** on that website that says mobile numbers and texting consent are **not shared with third parties or affiliates for marketing**.
- **Proof that leads agreed to texts**: the wording on your lead form (see [Collect consent on your lead forms](#collect-consent-on-your-lead-forms)).
- A **paid (upgraded) Twilio account**, since trial accounts can't register.

## 1. Register your brand

<div class="steps" markdown>

1. In the [Twilio Console](https://console.twilio.com/), open **Messaging → Regulatory compliance → Onboarding** (A2P 10DLC).
2. Create your **Customer Profile** with your business details and an authorized contact.
3. Choose the brand type:
    - **Sole Proprietor**: no EIN. One campaign and one number, low daily volume.
    - **Low-volume standard**: has an EIN and sends only a few thousand texts a day. Cheaper, no extra vetting.
    - **Standard**: has an EIN and sends higher volumes.
4. Submit. Brand checks usually finish within minutes to a few days.

</div>

## 2. Register your campaign

The campaign describes the texts [[ app.name ]] sends for you. Write it about **your** business and **your** leads.

<div class="steps" markdown>

1. Create a **Messaging Service** when asked, or pick an existing one, and start a new **campaign** for your brand.
2. **Use case**: choose **Mixed** if you answer questions *and* follow up on offers, or **Marketing** if the texts are mainly promotional.
3. Fill in the description, sample messages and opt-in details using the examples below.
4. Submit. Carrier review usually takes a few days to a few weeks. Twilio emails you the result.

</div>

**Campaign description** (example, edit for your business):

> Acme Solar texts people who requested a solar quote through our Facebook and Google lead forms or our website. We answer their questions about pricing and installation, follow up on their request, and offer to book a consultation. Recipients can reply STOP at any time to opt out.

**Sample messages**: include your business name, and "Reply STOP to opt out" in the first one.

> Hi Jordan, this is Acme Solar. Thanks for requesting a solar quote! Want me to send pricing for your area? Reply STOP to opt out.

> Hi Jordan, following up on your solar quote request with Acme Solar. Any questions I can answer? You can also chat here: https://app.example.com/c/AbC123

**How do end users consent?** (example):

> Users enter their phone number in our Facebook / Instagram lead form or our Google Ads lead form and tick a checkbox agreeing to: "By submitting, you agree to receive text messages from Acme Solar about your request at the number provided. Msg & data rates may apply. Msg frequency varies. Reply STOP to opt out, HELP for help." Consent is not a condition of purchase.

**Opt-out, opt-in and help keywords**: keep the provider's defaults (**STOP**, **START**, **HELP**). [[ app.name ]] handles them for you (see [What [[ app.name ]] does for you](#what-the-app-does)).

**Message content**: tick **Embedded links**, because texts from [[ app.name ]] can include the lead's [web chat link](../engage/web-chat.md).

## 3. Connect the number

<div class="steps" markdown>

1. Once the campaign is approved, open its **Messaging Service → Sender Pool** and **add your phone number**.
2. In the Messaging Service's **Integration** settings, under **Incoming messages**, choose **Defer to sender's webhook**. That keeps your number's own webhook, the URL you pasted from [[ app.name ]], in charge of incoming texts.
3. Nothing changes in [[ app.name ]]. Keep the same number in the [SMS channel](../setup/channels/sms.md).

</div>

!!! warning "If incoming texts stop arriving after this step"
    The Messaging Service is probably handling them itself. Set **Incoming messages** to **Defer to sender's webhook**, or choose **Send a webhook** and paste the channel's **Webhook URL** exactly as copied from [[ app.name ]].

## Collect consent on your lead forms

US rules (TCPA) need the lead's agreement before you send marketing texts, and carriers check it. Add consent wording where leads enter their phone number:

- **Meta lead ads**: in the instant form, add a **custom disclaimer** with a checkbox containing the consent sentence above.
- **Google Ads lead forms** and your website: show the same sentence next to the phone field.

Keep the wording identical to what you wrote in the campaign's consent description.

## What [[ app.name ]] does for you { #what-the-app-does }

- **STOP**: a lead who replies STOP (or UNSUBSCRIBE, CANCEL, END, QUIT, STOPALL, REVOKE, OPT OUT) is never texted again from your workspace. Their automatic follow-ups by text stop and the text conversation closes. Your provider sends the confirmation reply (keep its opt-out handling switched on). The lead keeps their status, so you can still find them and follow up by email. See [Leads → Opt-outs](../engage/leads.md#opt-outs).
- **Stop, in their own words**: *"please stop texting me"* counts as an opt-out too. The AI sends one short goodbye, then the number is blocked the same way.
- **START**: a lead who opted out can reply START to receive texts again.
- **HELP**: answered by your provider's default help reply.
- **Earlier opt-outs**: if Twilio or Telnyx refuses a number because it opted out before, [[ app.name ]] records it and stops trying.
- **Quiet hours**: automatic follow-ups wait until morning in the lead's own timezone ([Workspace settings](../workspace/workspace-settings.md#quiet-hours)).

!!! tip "Put STOP wording in your first message"
    Carriers expect the first text to name your business and say how to opt out. [[ app.name ]] doesn't add this on its own. Use an [SMS template](../setup/channels/message-templates.md#sms-templates) for the first message that includes "Reply STOP to opt out", or add to the campaign's [AI instructions](../nurture-campaigns/knowledge-base.md#ai-instructions): *"In the first text, say we're Acme Solar and end with: Reply STOP to opt out."*

## Troubleshooting

??? question "Texts fail with error 30034"
    The number isn't registered to an approved campaign yet. Check the campaign status under **Onboarding**, and that the number is in the campaign's Messaging Service **Sender Pool**.

??? question "Texts fail with error 30032"
    You're sending from a toll-free number that isn't verified. Submit **toll-free verification** in Twilio, or switch to a registered local number.

??? question "My campaign was rejected"
    Twilio's email gives the reason. The usual fixes: the business name and EIN must match IRS records exactly, the website must be live and show the business, the privacy policy must say texting data isn't shared for marketing, and the sample messages must name the business and include opt-out wording.

[Official docs: Twilio A2P 10DLC](https://www.twilio.com/docs/messaging/compliance/a2p-10dlc){ .md-button }
[Toll-free verification](https://www.twilio.com/docs/messaging/compliance/toll-free/console-onboarding){ .md-button }
