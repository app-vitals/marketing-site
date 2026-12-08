---
title: "Is Your Repo Ready for a Software Factory? How We Score Agent Readiness"
date: "2026-12-08"
author: "Dave O'Dell"
category: "Engineering Velocity"
excerpt: "Coding agents made writing code 10X faster, but delivery barely moved. The fix isn't a better model. It's getting the repository ready for agents to work on it without you. Here's the five-level agent readiness score we now run on every repo, and why none of ours pass level three yet."
readTime: "6 min read"
---

Here's the headline I keep repeating to every engineering leader we work with: code is getting generated 10X faster, but delivery is only speeding up by about 10%.

The coding part is solved. Claude Code and Codex write the code. Then the pull request sits there. The build goes red because a flaky end-to-end test failed. Someone has to rebase, fix the test on main, review it, merge it, and ship it. Every one of those steps still runs at human speed.

Dan and I each ship somewhere between 20 and 50 PRs a day. Getting there took more than a model. It took getting our repositories ready for agents to work on them without us in the loop. We call that **agent readiness**, and this week we started scoring it.

## You don't just turn on a software factory

We built our own software factory, [Shipwright](https://github.com/app-vitals/shipwright), and the first thing we tell anyone adopting one is: don't just turn it on.

When we started working autonomously with agents, we'd open a PR where the code was right and the build still went red. The agents had been writing the tests and we hadn't guided them much. So humans kept stepping in to fix tests, fix main, and rebase. Each of those interruptions is a place where autonomous delivery stops being autonomous.

The problem was never the code in the PR. It was the repository around it. We'd been relying on tests without ever saying what good tests looked like. Agent readiness is the practice of saying it out loud, for the whole repo, every day.

## Start with docs, then tests

**Docs come first** because they're the easiest win. Every repo has a `CLAUDE.md` at the root that the agent reads on startup. Ours stay short and point to deeper docs (architecture, testing, patterns), and those point into the code. Each doc file stays under 200 lines. One rule we hold to: if you can find it in the code, don't write it in the docs. The docs tell the agent *where* to look, not what it would find there anyway.

**Test readiness comes next, and it's where the real work is.** We [wrote before about why testing is phase zero](/blog/testing-is-phase-zero/). Here's how our test readiness process actually runs:

1. **Research.** Learn the codebase without looking at the existing tests.
2. **Greenfield design.** Ask what the ideal test setup would be for this codebase if it had no tests at all: the tools, and the mix of unit, integration, end-to-end and smoke tests.
3. **Reconcile.** Only now compare against what exists, and decide what to keep, what to drop and what to add.

The greenfield step matters most. If your current tests are slow and flaky, an agent that studies them will treat them as the pattern and copy them. We don't want to take a bad pattern and replicate it.

The first run on a well-established repo produces a big plan. Moving from Maven to Gradle might show up in it, and that's a much bigger call than testing. Plan on a few hours of human review and iteration the first time. After that, test readiness runs every night, creates a few tasks, hands them to a coding agent, and you wake up to PRs.

We also added **preview environments**. A dev environment gets stomped on by everyone, so we want every branch previewable before it merges. Our rule is that anything on main can be deployed to production. Verifying work becomes the main thing the human does, and a preview environment is where that verification happens.

## Crons that look at the whole repo

Here's something that wasn't possible a year and a half ago. A developer working with an agent is focused on one change. Nobody, human or agent, used to step back and look at the entire repository every day. Now we can.

We run seven daily crons, each focused on one job:

- **Docs**: are they still in sync with the code?
- **Test readiness**: are we still at the bar, and what's missing?
- **Entropy patrol**: what can we clean up after today's agent changes, like exports nothing uses?
- **Security**: CVEs, leaked secrets, the usual suspects.
- **Environments**: can we build, run and preview this repo the way we expect?
- **Error patrol**: what is production telling us?
- **Duplication**: where are we writing the same thing twice?

The crons don't change any code. They only create tasks, and the coding agent picks those up and runs them through the same autonomous pipeline as everything else. They're split up on purpose, so each agent focuses on one problem, the way you'd put an expert security engineer on a security question.

What we didn't have was one answer to the question *how ready is this repo for autonomous agents?* That's what agent readiness adds.

## The five levels

Agent readiness doesn't fix anything. It checks the current state across all of those areas and gives each repo a score from one to five:

1. **Finds its way.** Docs good enough that the agent can work out where things are and what to do.
2. **Builds and tests.** The agent can run the full test suite and lint checks locally before it opens a PR.
3. **The floor.** This is the line where we think an agent can work on its own. It tests locally, opens the PR, watches CI, and fixes what breaks. Coverage and CVE checks are in place.
4. **Fast and enforced.** The daily crons keep the repo above the floor. A PR under 90% coverage, or with a critical CVE, doesn't get merged.
5. **Self-healing.** With observability the agent is allowed to see, it starts fixing things on its own. A Sentry error usually comes with the browser, inputs, stack trace and exact location, which is enough to reproduce it, write a test against it and fix it with no human involved. When it doesn't know what to do, it opens a task and a human teaches it what to do next time.

The loop is simple. Scan the repo, create tasks, the tasks become PRs, the PRs merge, and the repo gets rescored the next day. The codebase is the source of truth.

## None of our repos are at level three yet

When we turned agent readiness on this week, none of our repos scored level three, including the ones we use it on every day.

That's partly because we added checks while designing the score. Mostly, though, it's the point. We finally have a bar written down: these are all the things we want in every repo. Once a repo moves up a level, the daily crons make it very hard to slip back. Reach level three and you'll get to level four, and from there the human job shrinks to reviewing PRs and verifying changes in the preview environment.

Dan put it even more bluntly: "I don't review actually. I verify." He doesn't read the code anymore. He checks that nothing is exposed, that everything works, and that it behaves right in the preview environment.

That's how you close the 10X/10% gap. A [faster model won't do it](/blog/the-model-doesnt-matter-anymore/). A repository that's ready for agents will.

We're publishing our scores on our open source repos, so you can watch them go up. Everything we talked about is in the [Shipwright repo](https://github.com/app-vitals/shipwright) and the rest of [App Vitals on GitHub](https://github.com/app-vitals).

*Want help getting your repos agent-ready? [Book a discovery call](https://cal.com/app-vitals/discovery).*

---

*This post is adapted from [The Velocity Lab podcast](https://podcasts.apple.com/podcast/the-velocity-lab/id1888653618), Episode 47: Is Your Repo Ready for a Software Factory? Agent Readiness Explained.*
