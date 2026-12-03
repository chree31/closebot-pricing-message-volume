# AI speed to lead with CloseBot: which plan fits your message volume, what per-message pricing adds up to, and when a chat agent is the wrong buy (100 free messages, then $0.08 each)

AI speed to lead means engaging an inbound lead in seconds instead of hours, qualifying them in the same conversation, and getting a booked appointment onto a calendar while intent is still high. Every vendor in the category claims sub-minute engagement: Harmony.ai says its agent dials in under a minute, ServiceTitan documents a personalized SMS within 30 seconds of a lead landing, CapEngage claims a first touch under 30 seconds. Treat all three as self-reported product claims rather than a measured industry baseline.

CloseBot comes at the same problem through messaging. It runs on top of the CRM you already use, most often HighLevel or HubSpot, holds the qualification conversation inside that inbox, and bills per message instead of per seat. Free covers 100 messages a month and charges $0.08 for each one past that. Every paid Business plan includes 500 messages and lets you raise the ceiling. Agency runs at a flat $0.012 per message that you re-bill to clients at whatever markup you set.

Below: what each plan includes, what the per-message layer costs at 1,000 and 10,000 messages a month, and the pricing details that only appear in CloseBot's help documentation.

> **Quick verdict.** Use Free to test the builder, then move to a Business plan once you're consistently past 100 messages a month. Agencies reselling AI agents to clients need Agency, because the white-label client portal, re-billing and unlimited team seats aren't available on Business at any ceiling.
> 👉 [Check what the Business plan costs at your message ceiling](https://closebot.com/plans?fpr=li87)

## The plans, and the message ceiling that decides your bill

CloseBot's Business fee scales with the monthly message ceiling you choose, so there is no single number to quote for it; the plans page shows the current figure for each ceiling you can pick. What's fixed and published is the per-message layer, which is where most of the cost surprise lives.

| Plan | Messages included | Per-message cost | Billing | Best for | Start |
| --- | --- | --- | --- | --- | --- |
| Free | 100/month | $0.08 for each message over 100 | Monthly | Testing the flow builder at low volume | [Start free](https://app.closebot.com/a?fpr=li87) |
| Business | 500/month, ceiling can be raised | Included in the plan price; overage drawn from a prepaid wallet | Monthly | One business handling its own inbound | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| Agency | Higher ceiling, up to 100k AI replies | $0.012 flat, re-billable at your markup | Monthly | Agencies selling AI receptionist services | [Start the 7-day agency trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |
| Growth | Custom | Quoted | Custom | SLAs, compliance, quarterly audits, high volume | [See Growth on the plans page](https://closebot.com/plans?fpr=li87) |

Three things sit outside that table and change the total:

**Your own API keys.** CloseBot V2 requires you to bring Anthropic or OpenAI keys. Token spend goes to your provider account and isn't included in any plan.

**Knowledge library storage.** Uploads are billed on the text content size, not the file size. CloseBot's own comparison: 1 MB of text is roughly 1,000 pages.

**Native integrations.** HubSpot and HighLevel are documented as native. Anything else runs through the API, which means development time you should price in before committing to a plan.

## Where the speed-to-lead numbers come from

The number worth quoting in a meeting is 7×. A 2011 Harvard Business Review study, *The Short Life of Online Sales Leads* (Oldroyd, McElheran and Elkington), found that firms attempting contact within an hour were about 7× more likely to hold a meaningful conversation with a decision-maker than firms that waited an hour longer, and roughly 60× more likely than firms that waited 24 hours or more.

The numbers you'll see on vendor pages are usually something else. Harmony.ai cites lead-response research putting the drop in qualification odds at about 80% when contact doesn't happen in the first five minutes. CapEngage attributes a 21× qualification advantage to HBR for responding in five minutes versus 30. Neither publishes the underlying methodology, and neither matches the original study's framing. Quote the 7× and 60× figures with the citation; describe the rest as vendor claims.

Intercom published a counter-argument worth knowing about: once an agent answers instantly, time-to-first-response stops discriminating between good and bad sales teams, because everyone's number is zero. Intercom's own sales development team used to run a one-hour SLA for best-fit leads and 48 hours for the rest. That argument comes from a company selling an AI agent, so weigh it accordingly, but the logic holds.

## What CloseBot does between a form fill and a booked appointment

A lead arrives, a message goes out, the agent qualifies, the appointment lands on a calendar, and the CRM records what happened. The differences between tools sit in the middle two steps.

**1. Trigger.** CloseBot connects a HighLevel sub-account through OAuth and listens to eligible conversations flowing through supported channels. It responds according to the job flow, persona, tools and filters you configured.

**2. First reply.** CloseBot's documentation describes the agent replying per your flow without publishing a latency figure. ServiceTitan documents a personalized SMS within 30 seconds. Harmony.ai claims under a minute for a dial. If a specific response time is a hard requirement for you, ask each vendor to show it in writing for your channel.

**3. Qualification.** CloseBot's flow builder lets you script questions node by node, which is useful when the qualifying logic is genuinely branchy. The Agent Node replaces that with one AI step that handles the conversation more loosely. An integration guide for the HighLevel setup makes a point worth stealing: don't ask for name, email, phone, address, service needed, budget, timeline and preferred appointment in a single message.

**4. Booking.** CloseBot books onto the calendar connected through your CRM. ServiceTitan goes further in one specific vertical, booking straight to a dispatch board using real-time availability. CapEngage checks Google and Outlook calendars for round-robin slots.

**5. CRM write-back.** CloseBot can add or remove HighLevel tags, and tags can trigger your existing workflows. That's the mechanism that makes the agent useful beyond the conversation itself: the AI's output becomes data your CRM already knows how to act on.

**6. Human handoff.** ServiceTitan requires a "Send Message" permission for anyone taking over from the agent, and a separate "View Customer Chats" permission for monitoring. With CloseBot the thread lives in the CRM you already run, so a person replies in the same inbox your team works in all day.

## What a message actually costs at 1,000 and 10,000 a month

The free plan is the most expensive place to run volume. At 1,000 messages a month you'd pay for 900 of them at $0.08, or $72 a month and $864 a year, before any plan fee. At 2,000 messages the overage alone is $152 a month, $1,824 a year. The same 1,000 messages on the Agency rate of $0.012 cost $12 a month, or $144 a year. At 10,000 messages, Agency is $120 a month.

That gap is the whole argument for moving off Free once you have real traffic. It also explains the Agency economics: at a 2× markup you bill clients $0.024 per message, so 10,000 messages produces $240 in revenue against $120 in cost, with the margin sitting in your Stripe account rather than CloseBot's.

Business plans work differently. Messages are included in the plan price, and going over your ceiling draws from a prepaid wallet. CloseBot's help docs describe that overage as a 2× rate; the plans page describes the wallet mechanism without the multiplier. Budget using the 2× reading and you won't get a surprise.

Two more multipliers to plan for. One message equals one segment, except on the Agent Node when you unlock the unlimited mode (many tools, unlimited instruction size), where you're billed token costs instead and a single message can consume several segments. And every message on V2 also burns tokens on your own Anthropic or OpenAI account, which no plan covers.

## Limits that only show up in the help docs

- **Business can't white-label or re-bill.** The client portal view, re-billing and white-labeling are Agency-only, and the agency trial runs 7 days. If you're planning to resell, starting on Business means rebuilding your billing later.
- **The free plan is a test drive.** A 100-message ceiling covers a demo, not a month of inbound.
- **No keys, no replies.** V2 requires your own AI provider keys. Budget the token spend separately from the subscription.
- **The Agent Node can cost more per message.** Unlimited mode switches billing from segments to tokens, so one message can bill as several.
- **Integrations beyond HubSpot and HighLevel need work.** The API exists and reviewers mention using it for custom backend builds, but it's your developer's time.
- **Growth is quote-only.** SLAs, compliance reviews and quarterly audits sit behind a sales conversation.
- **Setup isn't a switch.** G2 reviewers describe CloseBot as something you configure rather than turn on, and note some features they consider essential are missing, with the API as the workaround. Plan a few days of build time for a first flow.
- **SMS consent rules still apply to you.** CloseBot's public plans page and help docs don't list security certifications; if you handle regulated data, ask for the DPA and security documentation before you pay, and have your counsel confirm what consent and calling-window rules apply in your jurisdiction.

## When CloseBot is the wrong buy

**You're under roughly 100 conversations a month.** Stay on Free. The per-message overage will cost less than any plan fee, and you haven't got the volume to tune a flow properly anyway.

**You need a phone call placed within a minute.** CloseBot's documented workflow is messaging inside the CRM. A voice-first dialer is a different product category with different compliance exposure. Buy the category you actually need.

**You're not on HighLevel or HubSpot and have no developer.** Native support covers those two. Everything else is an API project.

**You need certification paperwork this quarter.** Growth is a quote, which means a sales cycle. If procurement needs a signed DPA next week, start that conversation before you start the trial.

**You'd rather own the stack.** There's an MIT-licensed open-source speed-to-lead agent that runs a LangGraph pipeline with a fine-tuned intent classifier, and its authors put local inference at roughly $0 per thousand leads. The trade is real: you maintain FastAPI, Redis, Postgres, your own keys and your own uptime, and nobody answers a support ticket at 2 a.m.

## What to measure once the first response is instant

Response time stops being a useful scoreboard the moment every lead gets an instant reply. Intercom's three questions are a better dashboard, and they work regardless of which tool you buy:

1. **Is the agent doing the work?** Completion rate, qualification rate, contact capture rate.
2. **Is the work producing pipeline?** Meetings booked and pipeline created from agent-handled conversations.
3. **Are buyers having a good experience?** Conversation-level satisfaction, since the agent is now your first impression.

CloseBot's own plans page surfaces two counters in that spirit: responses today and appointments booked. Track those against your pre-CloseBot baseline for a month before you decide whether the flow needs rebuilding.

## Questions buyers ask before signing up

**Will people know they're talking to a bot?** Assume some will ask. CloseBot's persona configuration controls how the agent presents itself, and the sensible default from practitioners in this space is to answer honestly when asked directly rather than to deny it. A booking that starts with a small honesty cost survives; one that starts with a caught lie doesn't.

**Can a human take over mid-conversation?** Yes, and it's simpler than on standalone platforms because CloseBot works on conversations in your existing CRM. The thread stays in the inbox your team already monitors, so someone can reply directly.

**Does it connect to my CRM?** HubSpot and HighLevel natively. Anything else needs the API.

**What about nights and weekends?** The agent runs continuously, which is the entire point of the category. Reviewers specifically call out 24/7/365 response as the reason they use it.

**Do I need my own OpenAI or Anthropic account?** On V2, yes. That's an extra line in your budget and an extra thing to monitor.

## Which plan to pick, by situation

- **Just want to see if the flow builder fits how you sell:** Free, and count your messages for a month. 👉 [Start on the free plan and watch your message count](https://app.closebot.com/a?fpr=li87)
- **One business, steady inbound, no reselling:** Business at the ceiling closest to your real monthly volume. Raising the ceiling later is cheaper per message than paying overage.
- **Agency selling AI receptionists to clients:** Agency, because white-labeling and re-billing are the product. 👉 [See the Agency plan and its 7-day trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)
- **Enterprise procurement, SLAs or audits:** Growth, and start the conversation early.

Two things to confirm before you enter a card. First, count last month's inbound conversations and multiply by three to estimate messages, since a qualification exchange usually runs several turns and Agent Node messages can bill as multiple segments. Second, confirm whether your CRM is a native connection or an API build, because that decides whether you're live this week or next month.

👉 [Open the CloseBot plans page and pick the ceiling that matches last month's volume](https://closebot.com/plans?fpr=li87)
