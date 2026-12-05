# Step 3: Channels & follow-ups

Choose where the AI talks to leads, which channel greets new leads, and how it follows up when they go quiet.

## Channels

The **Where the AI talks to leads** card. Pick every connected channel leads may message you on — the AI answers on all of them. Select at least one. Each channel shows its type and **Ready**, or **Setup incomplete** if something is missing on the [Channels](../setup/channels/index.md) page.

Your choices are listed next to **Selected:** at the top of the card — click **×** on one to remove it. Search by name or type; the list shows 20 at a time — click **Load more** for the rest. Need another channel? **Add channel** opens the Channels page in a new tab.

## First message to new leads

New leads from ads and lead forms haven't written to you yet. This is the channel the AI uses to **greet them first**. Only channels that can message someone first are listed:

| Channel | Requirement |
|---|---|
| **WhatsApp** | A saved, approved [greeting template](../setup/channels/message-templates.md#whatsapp-templates) |
| **Email** | Mail server (SMTP) details |
| **SMS** | Valid details for its provider (Twilio, Plivo or Telnyx) |

If none of your selected channels qualifies, the card says so. Leads who message you first are still answered.

Telegram, Messenger, Instagram, Viber, LINE and Slack are never listed here: those platforms only let a business message someone who wrote to it first, and we don't know a new lead's account on them until they do. Add them to the campaign so the AI answers leads who message you there.

!!! note "Messenger and Instagram: the 24-hour window"
    Meta allows messages only within 24 hours of the lead's last message (7 days for a team member's reply, or for leads from Click-to-Messenger / Instagram Direct ads). A follow-up due after that is sent by Email, SMS or WhatsApp instead when the lead gave those details; otherwise the owner gets an alert. See [Messenger](../setup/channels/messenger.md#metas-24-hour-rule).

## When leads go quiet

### Follow up when a lead doesn't reply to the greeting

Leave this on and leads who don't reply to the greeting get a few short follow-ups on the same channel; then the conversation closes as **No response**. Any reply, on any channel, stops them.

You can set the schedule: each **Follow-up 1, 2, 3…** in hours after the greeting (default **24, 48 and 72 hours**, up to 5 follow-ups, each later than the last, at most 720 hours; your plan sets how many you can use — 2 on Starter — and new campaigns start with that many), and **Close as "No response" after the last one** (default **48 hours**). Quiet hours from [Workspace settings](../workspace/workspace-settings.md#quiet-hours) always apply.

On WhatsApp the follow-ups use the channel's [follow-up template](../setup/channels/message-templates.md#follow-up-template) (or reuse the greeting template). Details in [Follow-ups](follow-ups.md#no-reply-follow-ups).

### Last message before marking a lead Lost

**Hours of silence** before a lead who replied, then went quiet, gets one last message (default **48**, 0 turns it off). No reply to it marks the lead **Lost**. See [Lead statuses](../engage/lead-statuses.md#before-a-lead-is-marked-lost).

## When a lead says no

**Stop when the lead says they're not interested**, on by default:

- **On**: the AI says a polite goodbye, every pending follow-up is cancelled and the conversation closes. The lead is marked **Not interested**.
- **Off**: the lead is still marked Not interested, but the AI makes one gentle attempt to address their reason, and follow-ups already scheduled still go out.

A lead who asks to stop receiving messages (*"stop"*, *"unsubscribe"*) is always stopped. See [Lead statuses](../engage/lead-statuses.md#when-the-ai-decides).

[Next: Knowledge](knowledge-base.md){ .md-button .md-button--primary }
