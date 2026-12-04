---
title: "We Automated Code Review. Now Planning Is the Bottleneck."
date: "2026-12-04"
author: "Dave O'Dell"
category: "Engineering Velocity"
excerpt: "Anthropic shipping Claude Ship tells you review was the bottleneck. Dan and I cleared that one months ago, and the problem moved upstream. Here's why the plan now decides whether an agent's PR ships clean, and the number we use to tell."
readTime: "6 min read"
---

Dan built the back half of Shipwright for a selfish reason. I was cranking out pull requests with planning sessions and dev tasks, and he was the one who had to review all of them. So he wrote the review, patch and merge loop to get himself out from under the pile.

That was March. Anthropic has since made Claude Ship public, a loop that takes a PR through review, patch and approval. I wrote about [how the two line up](/blog/claude-ship-shipwright/) when it launched. On this week's episode of The Velocity Lab, Dan said something that matters more than the comparison: he's come full circle. Review is solved for us. The work that decides whether a change ships is now the plan.

## Every bottleneck you clear exposes the next one

Here's the order it happened in for us, and I think it's the order it happens for everybody.

First you get an agent writing code on its own. That feels like the finish line for about a week. Then you have more PRs than two humans can read, and review becomes the wall. That's the wall Anthropic is pointing at with Claude Ship, and it's the one we built the ship loop to knock down: an agent reviews, another patches what the review found, CI gates it, and it merges.

Once that loop runs, the question changes. You stop asking "who's going to review this?" and start asking "why did this PR need three rounds of patches?" Usually the answer is upstream. The task was too big, or too vague, or it quietly depended on something that hadn't shipped yet.

## What Dan means by "the plan decides"

Dan was careful about this on the episode, and I want to be too. He walked back his own first version of the claim. It's not that a good plan means the code comes out perfect.

What he's confident in is narrower and more useful. Every task in one of our plans is something Claude can execute. With the review and patch cycles plus CI behind it, he's confident Claude won't get that task wrong. And because the plan accounts for breaking changes, each task ships on its own without breaking anything else.

That last part is the design choice that makes the rest work. Our plans are 10 to 20 tasks with dependencies between them, not one giant PR that does everything. If there's a gap in the plan, one that Dan missed and the agent missed, it doesn't block the tasks that already shipped. We run another planning session, backfill the gap, and production never broke in the meantime.

## Small tasks are the cheapest quality lever you have

If I had to boil the episode down to one piece of advice, it's this: the smaller the change, the more likely it lands clean the first time.

A massive change gives the agent a hundred ways to be wrong and gives the reviewer a hundred things to check. A small, well-scoped task gives it one job. This is ordinary software engineering. We have been telling humans to ship small PRs for decades. It turns out agents need the same advice for the same reasons.

A couple of other things live upstream of a clean PR:

- **Test readiness.** Our agents can run the full test suite locally. They write the test first, make the change, then run everything before they ever open a PR. That happens while we're asleep.
- **CI on the first try.** After the PR is up, the agent watches CI. If it goes red, it patches. That works, but every extra commit after the PR is pushed is a sign the plan or the local checks missed something.

## The number we watch: ship-it rate

You can't tune what you don't measure, so we track what we call ship-it rate. When an agent picks up a coding task, writes it and opens a PR, does the first review come back with no comments? That's a ship. If the reviewer had to ask for changes, it isn't.

In an ideal world it's 100%. We're not there, and it's something we tune constantly. It's also a velocity metric, which Dan was quick to point out. Speed alone doesn't tell you the review was any good. So the quality side looks at what got missed: how many PRs were reverted, or needed fixing later down the pipeline. A clean first review that gets reverted a week later isn't a win.

The nice thing about ship-it rate is where it points you. When it drops, the fix is rarely in the review step. It's in how the work was cut up before anyone wrote a line.

## Why this matters if you're not running a factory yet

Most of the engineering orgs we walk into haven't adopted any of this. Some of them look at us like we're crazy, and honestly, it was scary for us too at the start. When a company with Anthropic's resources ships the same loop a two-person shop built, that's a proof point. This is where the industry is going.

But don't skip to the end. A two-person team can change how it works in a week. A 100-person engineering team can move one team in about a month, and moving the whole org is a multi-month effort. So start small:

1. Pick one team and get them running a factory loop, whether that's [Shipwright](https://github.com/app-vitals/shipwright), Claude Ship or something you build yourself.
2. Have them break work into small, independently shippable tasks before any agent touches it.
3. Measure first-review pass rate from day one, so you know whether the plans are getting better.
4. Let that team socialize their results. Adoption spreads faster from a peer saying "we're shipping so much faster" than from a mandate.

Review was the first bottleneck everyone noticed because it's the one that hurts the most when agents start producing. Clear it and you'll find what Dan found. The leverage was in the plan all along.

---

*This post is adapted from [The Velocity Lab podcast](https://podcasts.apple.com/podcast/the-velocity-lab/id1888653618), Episode 46: Anthropic Just Shipped Claude Ship. Are We Out of Business?*
