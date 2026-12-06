# Conversations

Every AI-led conversation, on every channel, appears here in real time. Read threads, take over from the AI, hand back, close, or reassign to another agent.

<span class="tj-path">Engage › **Conversations**</span>

## The inbox

The page has three panels: the **conversation list**, the **message thread**, and **lead details** (toggle it from the thread header). On phones they open one at a time.

### Filters

| Filter | Shows |
|---|---|
| **All** | Every conversation. |
| **Active** | Ongoing conversations. |
| **Awaiting** | Greeting sent, waiting for the lead's first reply. Automatic follow-ups are scheduled. |
| **Closed** | Finished conversations. |

Use **Search leads…** to find a lead. Admins can also filter by agent (**All conversations** or a specific agent).

Each conversation shows its channel icon, the latest message, and a 🔥 marker for **high purchase intent**.

## Reading a thread

- Messages are labelled by sender: the **lead**, the **AI**, or a **human agent**.
- The top of the thread shows where the lead came from, e.g. *New lead · Meta Lead Ads*, with the capture time.
- A progress tracker shows **Captured → Lead replied → Handed off / With agent → Closed**.
- The badge at the top says who's answering: **AI**, **Agent**, or **Waiting** — handed to the team and nobody has taken it yet (see [Handoffs waiting for an agent](#handoffs-waiting-for-an-agent)).
- Scheduled follow-ups appear inline (*Follow-up scheduled · Tue, Mar 3 · 9:00 AM*); hover to see what the lead asked for.
- Closed conversations say why: *Closed: no reply to the greeting or follow-ups*, *Closed: the lead enquired about another product*, *Closed: the lead opted out (STOP / unsubscribe)*, *Closed by an agent*, *Closed automatically after inactivity*, or *Conversation closed*.

## Take over from the AI

While the AI is handling a lead you'll see *AI is replying to this lead. Take over to answer yourself.*

<div class="steps" markdown>

1. Click **Take over**.
2. Confirm: *The AI will stop responding and every message from here on will be sent by you, as this agent, until you release it back.*
3. Type in the message box and send. Your reply goes out on the conversation's channel.

</div>

!!! note "Permissions"
    Taking over, replying, releasing and reassigning each need a permission (`conversations.takeover`, `.send_message`, `.release`, `.reassign`); closing uses the release permission. The built-in **Agent** role has all but reassign. Without permission the box says *You don't have permission to reply in this conversation*.

## Handoffs waiting for an agent

When a campaign hands off by **Broadcast**, every available agent is alerted and sees the conversation in their queue marked **Waiting**. The AI is paused. The first agent to click **Take over** has it, and it leaves the other agents' queues. An agent who clicks a moment too late is told *Another agent took this conversation first.*

## Replying on WhatsApp after 24 hours

WhatsApp delivers your messages only within 24 hours of the lead's last WhatsApp message; the thread shows *WhatsApp replies until …*. After that — or if the lead hasn't written on WhatsApp yet — WhatsApp only delivers an approved template: the message box locks and the thread says *WhatsApp only delivers a template now*.

Click **Send follow-up template** and confirm to send your WhatsApp channel's [follow-up template](../setup/channels/message-templates.md#follow-up-template). Once the lead replies, you can write freely again. If the channel has no follow-up template, add one, or reach the lead by email or SMS.

## Release back to the AI

Click **Release** and confirm. *The AI will resume responding to this lead automatically.* Make sure nothing is left needing a human reply first.

You stay the lead's agent: [conversion reminders](lead-statuses.md#did-a-qualified-lead-buy) still come to you. A form the lead sends for another product now moves them to it, as for any lead the AI is handling ([When a lead submits another form](lead-statuses.md#when-a-lead-submits-another-form)).

## Close a conversation

When you're done with a lead, click **Close** and confirm. The conversation ends, keeps its summary, and shows *Closed by an agent*. If the lead writes again, the AI answers them in a new conversation and can pick up from that summary. Follow-ups the lead asked for still go out.

The agent holding the conversation, or an admin, can close it.

## Reassign to another agent

Click :lucide-users: **Reassign to another agent**, search for an agent and select them. Agents who are unavailable or at capacity can't be selected. The dialog shows who it's **Currently assigned** to.

## Lead details panel

| Section | What you see |
|---|---|
| **Contact** | Email, phone, username, location, language, timezone, website and any extra fields from the lead source. |
| **Channel** | The current channel — and where the conversation switched channels (e.g. web chat → WhatsApp). |
| **Engagement** | **Times engaged**, past conversations (handled by the AI or an agent), and the **Next follow-up**. |
| **Tags** | Tags on the lead. |
| **Nurture campaign** | Which campaign the lead belongs to. |
| **AI Signals** | **Sentiment** (Positive / Neutral / Negative), **AI Confidence** (High / Medium / Low) and **Detected Intent**. |
| **Summary** | An AI summary of the conversation. |
| **Timeline** | Lead captured, conversation started, first response, last message, conversation ended. |

## When conversations close

- **An agent closed it** — the agent was done with the lead ([Close](#close-a-conversation)).
- **Inactivity** — conversations close on their own after a while without messages (default 2 hours, set in [Workspace settings](../workspace/workspace-settings.md#conversations)), including ones a human agent took over: the agent is told. A new message from the lead starts a fresh conversation, with the previous summary carried over.
- **No response** — the lead never replied to the greeting and follow-ups.
- **The lead finished** — the AI ends the conversation politely once the lead is done.
- **The lead started over** — a lead who sends a bare greeting (*hi*, `/start`, *menu*) mid-conversation starts a new one.
- **Lead moved to another product** — the lead submitted a form for a different product. Their open AI conversations close (summary kept) and the new product's greeting starts a fresh one, so two products never share a thread. See [When a lead submits another form](lead-statuses.md#when-a-lead-submits-another-form).
- **The lead opted out** — they replied STOP to a text or used the unsubscribe link in an email. See [Opt-outs](leads.md#opt-outs).

A form for another product never moves a conversation a human agent took over: it stays open on its product, and the agent is told instead.

Except after *No response*, a lead who writes within 5 minutes of a close only gets the reply *Conversation is closed. Start a new conversation after some time.* A later message starts a new conversation, which carries the previous summary when it's about the same thing.
