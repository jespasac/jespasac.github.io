---
layout: post
title: "Fixed price is not unlimited: what an AI coding seat really buys"
category: "AI Economics"
date: 2026-12-15
read_time: 5
excerpt: "A seat is a commitment whose size no vendor publishes. Five questions to answer before swapping tokens for seats."
---

## The scenario

When most companies started with AI coding assistants, a seat was just a seat. You multiplied a monthly price by the number of developers and voilà, you had a budget. Then the agents arrived, and developers stopped asking the assistants for snippets of code and started handing over whole tasks... and the meter started running.

We all got our surprises (and even traumas) when we saw it on our own bill. Usage-based spend on our coding assistant grew week after week with no sign of slowing down (actually, the other way around!). Capping each developer would protect the budget, but it would also block people in the middle of the month and cripple the adoption we had worked hard to build.

So a proposal landed on the table: move the heaviest users to fixed-price seats, add a second vendor's seat for those who hit the limit and keep everyone else on pay-per-use. Most of the market seems to be moving the other way: from flat seats to metered credits. We were considering going back.

## The hypothesis

**Fixed seats cap the bill and keep developers unblocked.**

It is an attractive idea, especially for Finance. A seat turns a variable, fast-growing line into a predictable one. Developers keep working instead of hitting a spending limit on the 20th of the month. And if someone runs out, the second seat catches them. On paper the savings are large.

But a seat is really a commitment: you pay up front for capacity you expect to use. The [State of FinOps 2026](https://data.finops.org/) puts it well: FinOps is now about shaping technology decisions "before commitments are made." So we asked the questions we would ask of any commitment.

## What the data said

### 1. The problem was real

The first "do nothing" scenario was built as a ceiling: every developer spending up to their limit. A ceiling makes any alternative look cheap, and Finance knows it. So we rebuilt the baseline from the actual weekly trend. The picture held. The case got stronger because now it could survive the first question from a [Finance Persona](https://finopscashflow.com/p/why-missing-the-right-finance-persona-is-reducing-the-finops-value).

### 2. The number nobody publishes

Seats come with usage limits per session and per period (day, week...). The plan only worked if one seat covered enough usage, measured at metered list price, for a heavy user. That number decided everything, and no vendor publishes it.

An invented example shows why. Take 100 developers and a $100 seat, and assume the seat covers $400 of usage a month at list price. The team splits into three bands:

| Band | Developers | Usage at list price, per month | Best option |
| --- | --- | --- | --- |
| Below the seat price (under $100) | 30 | $1,500 | Stay on pay-per-use |
| Between price and coverage ($100–400) | 50 | $11,250 | A seat |
| Above coverage (over $400) | 20 | $18,000 | A seat, plus a plan for the overflow |

On pay-per-use, this team costs $30,750 a month. With seats where they win and the overflow paid at list price, it costs $18,500. Looks great. But if the seat covers $250 instead of $400, the same team doing the same work costs $22,750: 23% more, because of a number you won't find on any pricing page.

<figure>
  <a href="{{ '/assets/images/fixed-price-three-bands.svg' | relative_url }}" target="_blank">
    <img src="{{ '/assets/images/fixed-price-three-bands.svg' | relative_url }}" alt="Bar chart of 100 developers sorted by monthly usage. 30 use under $100 and stay on pay-per-use. 50 use between $100 and $400 and are covered by the seat. 20 use $900 each: the seat covers $400 and the other $500 is overflow paid at list price.">
  </a>
  <figcaption>The same invented example, one bar per developer. Tap or click to enlarge.</figcaption>
</figure>

Seats pay off in the middle band; for the first one, they're money thrown away. The third band is the tricky one, because people don't stop working when they hit the limit. They just carry on somewhere else, and that's where the plan starts to leak.

### 3. Savings that move are not savings

Two things can move the money instead of removing it.

- **Commitments elsewhere.** If your usage counts toward an enterprise commitment negotiated somewhere else in the organization, moving it out lowers your invoice. If that commitment then falls short, someone still pays the difference. Watch out there!
- **Fallback accounts.** Seat holders often keep their pay-per-use access "just in case." In the example, 70 seat holders with a $100 fallback limit each add up to $7,000 a month that the plan doesn't show.

So the question for Finance changes from "what does our invoice say?" to "what does the organization pay in total?" FinOps is always about TCO.

## The answer

The direction was right: for the people who drive most of the spend, a seat is cheaper than the meter. However, an informed decision requires answering at least these five questions before anyone signs:

| Question | How to answer it |
| --- | --- |
| How much usage does one seat really cover? | A short pilot with real seats across usage levels. Compare the tool's own cost estimate with the share of the weekly limit it consumes. |
| Who sits in which band? | Daily usage per person, with rolling seven-day peaks. Limits reset weekly, so monthly averages hide the weeks that hurt. |
| What happens at the limit? | A written overflow rule: finish the task where it started, start new tasks in the other tool, share project instructions across tools, apply the same security rules to both. |
| Where does the saving land? | Total cost for the organization, including commitments and fallback accounts, not just the new invoice. |
| Is adoption holding? | Sessions, pull requests and commits per developer, before and after. A cheaper bill means little if people use AI less. |

All of these questions are already asked before anyone buys reserved capacity in the cloud. The only difference is that here the vendor doesn't tell you the size of what you are buying, so you have to measure it yourself. I really hope AI vendors start publishing that number.

## The learning

My first lesson: numbers need a lot of checking. Not the arithmetic, which was fine, but the assumptions behind it. The one that decided everything was the one nobody could see, and it deserved more checking than all the others together.

My second lesson came from the third band. When a developer hits the seat limit in the middle of a task and moves to another tool, the spreadsheet shows a cheap second seat, but it doesn't show the context they lose, the session they rebuild, or the mental cost of switching tools and habits halfway through a problem. No invoice carries that cost, but the team pays it every week. Once again, TCO is a core principle of FinOps.

In my [last article]({{ '/writing/why-more-code-is-not-more-ai-roi/' | relative_url }}) I argued that more code is not more AI ROI. This is the other side of the same coin: before you judge the value, know what you are paying for.

So, would you rather pay for tokens you can see, or for seats whose size you can't?
