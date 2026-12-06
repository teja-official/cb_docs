# Leads

Every prospect — captured from a lead source or from an inbound message — is listed here with their profile, channel history and status.

<span class="tj-path">Engage › **Leads**</span>

## The leads table

| Column | Meaning |
|---|---|
| **Nurture** | The product the lead is on now (the one they enquired about most recently). |
| **Email** / **Phone** | Contact details. |
| **Source** | Where they came from: an ad platform, or the channel they first messaged on. |
| **Captured** | When the lead was created. |
| **Engaged** | When they first engaged in a conversation. |
| **Next follow-up** | The next scheduled automatic message, if any. |
| **Status** | Where they are in the funnel (below). |

Filter by **Status** (tabs), **Source**, **Temperature** (on plans with lead scoring), **Follow-up**, **Opt-out** and **Captured** date. Search by name, email or phone, and sort by newest, oldest or name.

Click a lead to open its details — name, contact details, the status on their current product, **Products** (below), status history, current product (or *Unassigned*) and **Assigned by** (how it got there: *Lead form*, *Deep link*, *AI identification*, *Menu selection* — picked from the product menu, or the product's exact name typed in a message — or *Manual*), source, **Times engaged**, **Last engaged** — and all its **conversations** (nurture, channel, engage time and next follow-up for each).

## Opt-outs

US rules require that a lead who asks to stop isn't messaged again on that channel. A lead is opted out when they:

- reply to a text with only **STOP** (or UNSUBSCRIBE, CANCEL, END, QUIT, STOPALL, REVOKE, OPT OUT),
- click **Unsubscribe** at the bottom of an email,
- ask to stop in their own words (*"please stop texting me"*), or
- were already blocked by the carrier after an earlier STOP.

What happens:

- Nothing more is sent to that phone number by text, or to that email address, from your workspace. This also applies to other lead records with the same number or address, and to future form submissions.
- Automatic follow-ups on that channel stop, and its open conversation closes as *Lead opted out*. Other channels keep working.
- The lead **keeps their status**. A STOP or unsubscribe isn't a "no" to your product, so the lead stays in your funnel.
- A badge (**No texts (STOP)** or **Unsubscribed**) shows on the lead in the table and in the lead panel, with how and when it happened. Use the **Opt-out** filter to list them. The CSV export has a column for each channel.
- A lead who replies **START** gets texts again.

For texting US numbers, also see [US texting registration (10DLC)](../third-party/us-texting-10dlc.md).

## One person, several products

Each person is one lead in your workspace, however many forms they submit and from whichever lead source. Their **Products** section lists every product they enquired about, current one first:

- the **status on that product** (change it with the badge), so a customer of one product can be a new lead for another
- when they first enquired, and how many forms they submitted for it, from which sources

A repeat form for the same product doesn't send a second greeting while a conversation is open or within 24 hours of the last one. A form for another product moves the lead to it, unless a team member is talking to them. Full rules: [When a lead submits another form](lead-statuses.md#when-a-lead-submits-another-form).

The same person in another workspace is a separate lead there. Workspaces never share leads.

## Lead statuses

| Status | Meaning |
|---|---|
| **New** | Just captured. Nothing has been sent yet. |
| **Contacted** | The greeting was delivered; no reply yet. |
| **Engaged** | The lead replied at least once. |
| **Qualified** | The lead clearly wants to buy, book or pay (set by the AI). |
| **Converted** | Became a customer of that product (set by an agent or admin). |
| **Not interested** | The lead clearly declined (set by the AI). |
| **Lost** | Went silent, even after a final message. |

Statuses are kept per product and change on their own as the AI and the follow-ups work, and you can change one by clicking the badge in the lead's details. Every change is kept in the lead's **Status history**. When a lead becomes **Not interested**, **Converted** or **Lost**, pending no-reply follow-ups stop. Exactly when each status is set, and how Qualified leads get followed through: [Lead statuses](lead-statuses.md).

## Deleting leads

With the **Manage leads** permission you can select one or more leads and delete them. **Their conversations are deleted too**, and this can't be undone.

## Returning leads

If a lead who talked to you before comes back, the AI can pick up with context from their previous conversation (plan feature *AI remembers returning leads*). A lead who messages again after a conversation closed starts a fresh conversation, with the previous summary carried over.

## Where a lead's timezone comes from

Follow-ups and quiet hours use each lead's local time. It's taken from the strongest source available: the browser on [web chat](web-chat.md), the phone number's country, the date header of their email reply, the campaign's timezone, and finally a system default.
