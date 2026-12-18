# Case study: proving what AI agents are worth, to a CEO

> How I built an executive dashboard that answers "are our AI agents worth it?" with numbers that survive hard questions.
> Employer, brands, people, vendors and exact money figures are left out on purpose. Percentages and ratios are real and rounded.

## TL;DR

- **Situation:** three customer-facing AI agents had been live on WhatsApp for weeks. Management kept asking the same question, and nobody in the company could answer it with a number: *what do they actually give us?*
- **What I built:** a CEO dashboard that refreshes itself every morning from the messaging platform, the CRM and the booking system. It shows how much work the agents do, what they cost and which deals pass through them.
- **What it shows (last 30 days at the time of writing):**
  - **Labor:** the agents do the work of **about 3.4 full-time reps**. The best-measured agent alone accounts for 2.2, with a plausible range of 1.1 to 3.3.
  - **Cost:** the value of that work is about **10 times** the agents' model bill.
  - **Deals:** about **45% of all deals** came from leads that an agent screened and handed to a sales manager.
  - **Speed:** a lead reaches a sales manager in **about 12 minutes instead of about 11 hours**.
  - **After hours:** **91%** of after-hours conversations get an answer. When the agent was switched off, about 1 in 5 got none, and the rest waited about 13 hours.
- **What made it work:** I did not build better charts. Before anything reached the CEO, I defined each metric precisely and caught my own measurement mistakes, as well as the AI's. Most of this write-up is about those mistakes.

## My role

I own the agents and the automation stack, and I own every metric definition and every decision in this dashboard. I built it with an AI coding assistant. The code, queries and pipeline were written with it. The judgement calls in the "Mistakes caught" section are mine, and so is deciding what is allowed to be called a fact.

## The question behind the question

"Are the agents worth it?" is really four questions. Each one needs a different kind of evidence.

| Question | Evidence type | How strong |
|---|---|---|
| How much work do they do? | Natural experiment (agent off vs on) | Estimate, stated as a range |
| What do they cost? | Measured token usage at list price | Measured |
| What passes through them? | CRM status history + booking system | Fact |
| Do they *cause* more sales? | Would need a controlled holdout | **Not shown. And the dashboard says so** |

## Architecture

```
Messaging platform (3 accounts) ─┐
CRM (leads, status history,      ├──► daily collector (n8n) ──► Postgres ──► React dashboard
     opportunities)              │     · conversation splitting          · range & agent filters
Booking system (amounts)         │     · who handled each conversation   · compare periods
LLM usage (24h token sample)    ─┘     · handoff detection + checks      · "how we calculated" section
```

- **Refresh:** once a day for the numbers. The agents' live status refreshes every 15 minutes.
- **Content:** the dashboard shows numbers only, never conversation text. Message text is read only inside the pipeline, to set flags such as "the customer asked if this is a bot".

## Defining the metrics (the real work)

- **Conversation:** a customer message after 6 or more hours of silence. Business replies within 48 hours belong to the same conversation.
- **Handled by the agent alone:** the agent replied and no rep wrote, or a rep only sent a greeting the customer did not need. A classifier separates those greetings from real interventions. It does not affect the savings figure.
- **Full screening:** the lead reached the "handed to sales manager" status **because of the agent**. This is checked against the status history, and only counts if the agent actually talked to the customer that week. "The agent answered" is never called "closed".
- **Deal through an agent:** a paid opportunity whose lead was screened by an agent before the deal.
- **Rep-day:** a rep wrote at least 15 messages that day.

## Measuring labor replaced

**Attempt 1, wrong: count the agent's actions times the seconds a rep would need for each.**
The result was about 1.8 FTE. It looked rigorous, but it only counted typing time. A rep is paid for the whole day: waiting for customers, switching between chats, updating the CRM. The method that sounded precise gave too small a number.

**Attempt 2, used: a natural experiment.**
One agent was switched off for 12 days. I compared rep workload per 100 conversations:

| | Rep-days per 100 conversations |
|---|---|
| Agent off (12 days) | 2.7 |
| Agent on (30 days) | 1.1 |

- At about 3,070 conversations a month, that is about 82 rep-days without the agent and about 35 with it.
- The difference, about 47 days, divided by about 21 working days a month, is **about 2.2 FTE**.
- A bootstrap gives a 95% range of 1.1 to 3.3. A second method, based on how many conversations a rep can handle on a busy day, gave a similar result.
- The dashboard shows the range, not only the point estimate.

**The other two agents:**
- **Second-language agent:** compared the same way, on a smaller sample. The dashboard uses the lower of the two methods.
- **Third agent:** it was never switched off, so it is a modelled estimate, labelled as the weakest number on the page.

**Converting hours to money:** hours are multiplied by the loaded cost of a rep. The dashboard says in plain words that this is *work done instead of reps*, not salary saved.

## Mistakes caught before the CEO saw them

This is the part I am proudest of. Every item below would have been a credibility hit in the meeting.

1. **"Closed" vs "answered".** An early summary said an agent had "closed" about 2,100 conversations. It had *answered* them alone. In this business, a closed conversation means a full screening handed to a sales manager. Changing that one word changed what the CEO would believe.
2. **A stale extract.** "About 900 conversations never reached a sales manager" came from a local data file that was weeks old. Re-checked against the live CRM, the real figure was about 385.
3. **The same metric over two different denominators.** "Handled alone" was 54% for one agent because the 30-day window included two weeks before it launched. Measured only on the days it ran, the figure is 89%. Fix: every share is now computed over the agent's live days only.
4. **A mislabelled funnel.** The funnel started with "conversations with the agents" and included about 600 conversations that no agent touched. The label and the number now match.
5. **Two headline numbers for one thing.** The top of the page showed a full-month projection, and the tiles below showed what actually happened. Someone would have asked which one is true. Now there is one number everywhere.
6. **Young leads drag the conversion rate down.** "990 screenings and 120 deals" reads as 12%, while the conversion section says about 15%. Both are correct. The 15% only counts leads that have had 30 days to close. That rule is now written next to the number.
7. **Correlation dressed as causation.** Agent-screened leads closed faster: 6 days against 10. The fact checked out on a verified sample. But across *all* leads, company-wide time to close did not improve after launch, and the agent mostly receives the more cooperative leads. So the dashboard says "passed through the agent", never "because of the agent".
8. **A cost figure calibrated against the wrong invoice.** I had scaled the agents' measured model cost down by 20% to match the provider invoice. But that invoice included other systems, and it lagged behind. The dashboard now shows only the agents' own usage at full list price: a higher, honest number. The true cost lies somewhere between the two.

The pattern behind most of these: **one number defined two ways in two places**. The fix is boring, and it is the job: one definition, written on the page, used everywhere.

## The audit before the meeting

Before the presentation I checked the whole dashboard against itself and against the database:

- **Coverage:** 4 agent filters × 5 date ranges.
- **Checks:** for each of the 20 combinations, conversations, hours, money and FTE had to agree between the headline tiles, the per-agent cards and the "how we calculated" table.
- **Result:** every per-agent class added up to its total exactly (difference 0), and no NaN or empty states appeared.

I also prepared answers for the ten questions management was most likely to ask. Each answer has a "what not to say" line.

## What I would do differently

- **Plan a holdout from day one.** A small random share of customers kept away from the agent for a few weeks would have answered the causation question that this dashboard has to leave open.
- **Give each agent its own API key.** Then the provider invoice itself splits cost per agent, and no estimate is needed.
- **Choose the headline number early and change it once.** The FTE figure moved from 1.8 to 3.7 to 3.4 within days. Every change was justified, but management only remembers the first number it saw.
- **Show less at the top.** An executive reads the first screen. Everything below it is there to answer the follow-up question.

## Takeaways

- The hardest part of measuring AI agents is not the pipeline. It is deciding **what counts**, and writing that definition where the reader can see it.
- **Facts, estimates and unproven claims belong in different places**, and the page should say which is which before anyone asks.
- An honest number that is lower survives a skeptical CFO. A higher number that falls apart under one question costs you every other number on the page.
