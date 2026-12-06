# Billing & plans

Billing pages are open to every member, but always show **your own** workspace's billing. Only the workspace owner pays for a workspace.

<span class="tj-path">Account › Billing</span>

## Subscription

<span class="tj-path">Billing › **Subscription**</span>

Shows your current plan, **Start Date**, **Billing Cycle**, **Auto-Renew** status and when it renews or ends.

| Notice | Meaning |
|---|---|
| *Your plan renews automatically in N days* | Auto-renew is on; you'll be charged on the date shown. |
| *Your plan ends in N days* | Auto-renew is off. Renew now, or turn on auto-renew. |
| *Renew by … to keep your workspace running* | The plan ended; you're in the grace period. |
| *We're retrying your automatic renewal* | A renewal charge failed; access continues until the date shown. |
| **Access paused** | No active plan — the app is locked until you renew. |

### Change plan

- **Upgrade any time** — the unused part of your current plan is credited toward the new one. If the credit covers the whole price, the change is applied without payment.
- **Downgrade** — switch to a smaller plan from the same page.
- **Renew** — extends your plan from its current end date.

### Auto-renew

Auto-renew is **off until you turn it on** — no surprise charges. Turning it on saves your card with **Stripe** (US dollars — you're sent to Stripe's page to add it, then back to Billing) or sets up a **Razorpay** mandate such as UPI AutoPay (rupees). Renewals use the provider and currency of your last payment. Turning it off cancels the saved card or mandate and stops future charges. Automatic renewals never use coupons.

### Cancel

Click **Cancel Subscription**. *Your plan stays active until the end date and won't renew after that — automatic charges stop right away. You'll lose access to the app when it ends.* Your account, setup and billing records are kept; your lead data is deleted 90 days later — see [What happens to your data](#what-happens-to-your-data-after-your-plan-ends).

### Grace period

If a plan ends without renewal, access continues for **2 days** (**Grace Period**, **Days Remaining**). After that the app locks — Team & Workspace, Account and Billing stay open so you can renew.

### What happens to your data after your plan ends

Once your access ends (2 days after an unpaid plan's end date, or when a cancellation takes effect), your lead data is kept for **90 days**, then permanently deleted.

| | |
|---|---|
| **Deleted after 90 days** | All leads and their contact details, form answers, conversations and messages, scheduled and sent follow-ups, product enquiries, lead status history, handoffs and web chat links |
| **Always kept** | Your account, workspace, team members and roles; your setup (campaigns, products, channels, AI models, connections, knowledge); your plan, orders, payments and invoices |

- The workspace owner gets an email **30 days, 7 days and 1 day** before the deletion date. Each one lists what will be deleted and what is kept.
- While the workspace is locked, your AI agents don't answer leads, messages leads send in that time aren't kept, follow-ups stop (they don't start again when you renew) and new leads from your lead sources aren't added.
- **Renew before the deletion date and nothing is deleted** — your leads and conversations stay exactly as they are.
- Renewing after the deletion date gives you your workspace and setup back, but it starts with no leads. Deleted data can't be recovered.

!!! warning
    If you want to keep a copy of your leads, export them from **Leads** → **Export** (if your plan includes data export) before your plan ends. Once the app is locked you can't export them.

## Checkout

<div class="steps" markdown>

1. Choose a plan and billing cycle.
2. Check **Customer Information** (name, email, phone, billing address, country).
3. Apply a **coupon** if you have one. The welcome offer is pre-applied for eligible new customers — remove it to use a different code. **One coupon per order.**
4. Review the total. Lines can include upgrade credit, coupon, **Referral discount (first purchase)**, referral credit and *Small balance waived*.
5. Pay securely — with **Stripe** for US dollars (you return to the app afterwards) or **Razorpay** for Indian rupees. The currency starts from your location and billing **Country**; change it in the **Billing Cycle** card. The line under it shows which provider charges you.

</div>

The price shown at checkout is exactly what you're charged.

!!! info "Discount limits"
    A single coupon can take at most 50% off. Referral benefits (referral discount and referral credit) take at most **30%** off a payment, and all discounts together at most **50%**. If they add up to more, referral credit is reduced first (the rest stays available for next time). Referrals between team members give no discount — see [Referrals](referrals.md#referrals-dont-apply-between-team-members).

## Plan Usage

<span class="tj-path">Billing › **Plan Usage**</span>

How much of each plan limit you're using, with **Near Limit** and **Limit Reached** badges:

- **Products (nurtures)**, **Team seats**, **AI model connections**, **Channel connections**, **Handoff agents**, **Custom roles**
- **Meta lead forms**, **Google Ads lead forms**
- **New leads per month** — resets monthly on the day your subscription started (also on yearly plans).

Limits on records (campaigns, channels…) don't reset on renewal. Channel connections count every saved channel, active or not.

## Payment History

<span class="tj-path">Billing › **Payment History**</span>

Every order with its number, date, amount and status. Click an order to see its details and pricing breakdown. Invoices are also emailed to the reporting email.

## Referrals

See [Referrals](referrals.md).
