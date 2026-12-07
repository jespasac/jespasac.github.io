---
layout: post
title: "Why more code is not more AI ROI"
category: "AI Economics"
date: 2026-12-09
read_time: 5
excerpt: "AI buys capacity, not ROI. Five steps from AI coding spend to value Finance can book."
---

In the early days of AI coding assistants, the primary goal used to be adoption. Get the service contract in place, get engineers using it and watch the activity grow. Most organizations got there kinda fast. My own company is there at the moment and the usage keeps growing every day.

But as adoption matured a new question came up (usually from the Finance Persona): what did we get for it? So, the well-known ROI question.

The quick answer tends to be a chart: more lines of code (LoC), more pull requests (PRs), more merge requests (MRs). The line goes up and up, so it must be value. Right?

## The challenge: output dressed up as value

LoC, PRs and MRs are easy to count. They tell you something moved. They do not tell you whether it was needed, whether it survived or whether it made or saved any money. The [Tokenomics Foundation](https://www.tokeneconomics.com/what-is-ai-tokenomics/), the Linux Foundation project for AI economics, makes the same point: shipped code is an output, not proof of an outcome.

Meanwhile, the cost side is moving even faster. A [longitudinal study](https://arxiv.org/html/2607.01904) followed one AI-forward company that set out to double merged PRs per engineer. Ten months later, PRs per developer had roughly doubled, and Claude Code token spend per developer had risen about twentyfold, from $42 to $856 a month. A seat is a flat fee and tokens are metered. Reverts stayed flat so the code was not obviously worse. But the authors are clear: throughput is "only a proxy for productivity."

It is not one company's problem. In the Foundation's [State of Tokenomics](https://www.tokeneconomics.com/state-of-tokenomics/) survey of 472 large companies, [three in four could not show their CFO the value of their AI spend](https://www.tokeneconomics.com/insights/state-of-ai-tokenomics-top-takeaways/). Proving value was the top challenge for 43%; price, for only 7%. For developer tools most companies rely on budget caps and token limits, which control spend, not value. On the [Foundation's podcast](https://www.tokeneconomics.com/insights/state-of-ai-tokenomics-top-takeaways/), Deutsche Bank's Vanessa Yiu argued that the measure is neither lines of code nor tokens but what teams get into production.

## The hypothesis: AI buys capacity, not ROI

**AI-assisted coding increases merged changes faster than it increases realized business value.**

What AI gives you is capacity. ROI only shows up when two conditions are met: the change survives in production and the freed capacity is redeployed into something Finance can book (or at least, easily identify and understand). The Foundation's [AI value classification](https://www.tokeneconomics.com/ai-value-classification/) is blunt about the second condition: "Freed capacity that was not redeployed nets to zero realized benefit."

This hypothesis could be wrong. If your realized value grows as fast as your merged changes, you have disproved it and you have the business case your CFO is asking for.

## Testing the hypothesis: five steps from spend to value

The Foundation proposes a ladder of metrics: cost per token, cost per task, cost per outcome and value a CFO can defend. Applied to code, it gives five steps:

| Step | What to measure | What it proves |
| --- | --- | --- |
| 1. Total cost | Seats and tokens across all tools, review time, CI | What you really pay |
| 2. Activity | LoC, commits, PRs, MRs | Something moved |
| 3. Task | Cost per merged change, failed attempts included | It passed review and tests |
| 4. Outcome | Cost per change still running cleanly after 14 days | It holds in production |
| 5. Value | Where the freed capacity was booked | There is a return |

**Total cost is bigger than the invoice.** In the Foundation's [Total Cost of AI](https://www.tokeneconomics.com/insights/total-cost-of-ai-tca/), tokens and API calls are typically only 10 to 25 percent of what AI really costs.

**Tasks and outcomes count the failures.** The Foundation's draft [AI Value Data Layer](https://www.tokeneconomics.com/insights/ai-value-data-layer/) uses a coding agent as its example: a merged PR is a task and a release that runs cleanly is an outcome. Cost per qualified outcome divides all the cost, failed attempts included, by the outcomes that passed (the FinOps Foundation's [cost per successful outcome](https://www.finops.org/wg/finops-for-ai-overview/)).

### An illustrative example

These numbers are invented to show the mechanics and they describe no real company. Let's take 100 developers for a month and a cost of $80 per hour.

| Line | Assumption | Result |
| --- | --- | --- |
| Total cost | $400 in seats and tokens, plus 4 extra review hours, per developer | $72,000 |
| Tasks | Merged changes: 1,000 → 1,300 | $240 per extra merged change |
| Outcomes | Clean after 14 days: 92% → 87%, so 920 → 1,131 | $341 per extra outcome |
| Capacity on paper | 12 hours freed per developer | $96,000, or +33% ROI |

Most business cases stop at that last line. Step 5 of the ladder asks where those $96,000 went and how Finance would book each part. Each dollar can be booked only once as per basic accounting rules.

| Destination | Share | Value | Finance books it as |
| --- | --- | --- | --- |
| Roadmap tied to a launch | 30% | $28,800 | New revenue (linked to a launch) |
| Avoided hire or contractor | 20% | $19,200 | Cost avoidance |
| Risk and technical debt reduction | 10% | $9,600 | Reported, not converted |
| Not redeployed: rework, meetings, idle time | 40% | $38,400 | Nothing |

Finance can book two of those: the roadmap work (valued at cost, a common proxy) and the avoided spend. Together they add up to $48,000, an ROI of −33%. Same team, same month: +33% on paper, −33% in the books. To break even, 75% of the freed capacity has to land some place where Finance can book it.

Does the public data prove the hypothesis? Not yet: it rarely measures step 5. That is precisely the gap.

## The learning: feedback loops are still the secret sauce

No single team can answer step 5. Engineering knows what was shipped and what broke. Product knows what it was for. Finance knows whether a hire was avoided or not.

The Foundation [draws the line](https://www.tokeneconomics.com/insights/tokenomics-finops-observations/): FinOps works bottom-up and asks whether AI is used efficiently. AI economics works top-down and asks how AI changes the business. Steps 1 to 4 are FinOps territory, built on data FinOps already runs, such as FOCUS. Step 5 needs an owner. In the survey, organizations with a defined owner of AI economics were 3.7 times more likely to show value. At [LSEG](https://www.tokeneconomics.com/insights/why-execs-get-ai-accountability-wrong/), whoever owns a product's P&L also owns its AI spend.

At my own company, Finance first allocated the bill for our AI coding assistant across teams by headcount. It was a simple starting point but it had little to do with reality, because a business unit of heavy agent users paid the same as a business unit of the same size that barely used the tool. So the FinOps team implemented a chargeback based on actual usage. That alone did not prove any ROI, but every business unit could finally see what it consumed, and the question "what did we get for it?" reached the people who could actually answer it.

Three questions are enough:

1. Before: what will this team do with the capacity?
2. One Sprint later: which changes are still running cleanly?
3. At the quarter close: which destination can Finance book?

## Is more code a good thing?

It depends on where the capacity ends up. More code is also more to review, run, secure and maintain. The Foundation's tagline is "Don't count tokens" and the same goes for PRs and MRs.

So the next time someone shows you a chart of PRs going up, ask the next question: and then what? If the answer is a launch, an avoided cost or a risk removed, you have the start of an ROI. If the answer is silence, you have a very productive way of spending money.
