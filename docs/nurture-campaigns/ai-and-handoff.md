# Step 2: AI & handoff

Pick the AI model, how it sounds, when it brings in your team, and how the handoff picks an agent.

## AI model

Select which [AI model](../setup/ai-models.md) this campaign uses. Only **active** models are listed, and the first one is picked for you. The model in use is always shown next to **Using:** at the top of the card. Search by name, model or provider; the list shows 20 at a time — click **Load more** for the rest. If you see *"No AI models yet"*, click **Add an AI model** — your progress in the wizard is saved.

## Tone of voice

How the AI writes. A sample reply appears under the cards when you pick one.

| Tone | Sounds like |
|---|---|
| 💼 **Professional** | "We understand your needs and are here to provide the best solution for your situation." |
| 👋 **Friendly** | "Hey! Great to hear from you — let me help you find what you're looking for!" |
| 🚀 **Salesy** | "This is the opportunity you've been waiting for — let's get you set up right now!" |
| 😊 **Casual** | "Sure thing! Here's what you need to know about this..." |

For finer control (language, style, what to focus on), use the **AI instructions** tab in the [Knowledge step](knowledge-base.md#ai-instructions).

## Handoff thresholds

The **When to bring in your team** card. The AI scores every reply for how sure it is of its answer and how the lead sounds. When a score drops **below** a slider's level, the conversation is [handed off](../engage/handoffs.md) to a person. *Only used when you have agents.*

| Slider | Scale the AI uses | Recommended | At the recommended level it hands off when… |
|---|---|---|---|
| **AI confidence** | 0% no answer · 30% very low · 50% moderate · 80% confident · 100% very confident | **40%** | its answer is weak or missing |
| **Lead mood** | 0% angry · 30% skeptical · 50% neutral · 70% positive · 100% excited | **30%** | the lead sounds upset or angry |

Under each slider a line tells you, in words, when it will hand off. If you've moved a slider, **Use 40%** / **Use 30%** puts it back.

- **Higher** levels hand off sooner and more often — good when every lead is valuable and your team has time.
- **Lower** levels let the AI handle more on its own. 0% switches that check off.
- Above about 70% the AI would hand off almost every conversation.

Handoffs also happen when a lead asks for a person or shows buying intent, whatever the sliders say. Admins also get an in-app notification when a reply falls below either level.

## Agent assignment strategy

The **Who gets the handoff** card: when a conversation is handed off, how should the agent be picked?

| Strategy | Description |
|---|---|
| **Round Robin** | Leads are distributed to agents in a fixed rotation. Every agent gets an equal share regardless of current workload. Best for teams with similar capacity. |
| **Least Busy** | The agent with the fewest active conversations is always picked first. Balances workload dynamically. **Recommended default for most teams.** |
| **Priority Based** | Agents are ranked by the priority set on their profile. The highest-priority available agent always receives the next lead. Use it to route leads to senior agents or specialists first. |
| **Broadcast** | All available agents are notified at once. The first to take it over in the app has it. Fastest response, but can cause notification fatigue for large teams. |

[Next: Channels & follow-ups](channels-and-follow-ups.md){ .md-button .md-button--primary }
