---
date: 2026-12-07
title: Pull Requests are for Risk Reduction
slug: prs-are-for-risk-reduction
authors: [kam]
tags: [engineering, ai]
---

I've been programming long enough to remember when code review was a meeting. This was before Pull Requests had been invented. Code Review was looking over a colleague's shoulder or sitting in a meeting while someone walked through an architecture diagram and a few code blocks on a projector. Then everyone went back to their desks and every commit was a YOLO merge and a force push to main.

<!-- truncate -->

In that world most of the "review" happened in our rules of thumb. It was a prediction about how a design might perform. It was a guess about the human effort needed to change code in the future. It was assumptions about what we would remember and if some aspect of the design would lead to future unintended consequences.

Keep modules small. Separate concerns. Hide implementation behind interfaces. Don't share mutable state. Document with comments what is happening and why. Don't replicate code. We called it clean, modular design, but what it really was is risk reduction. When something breaks in a small, well-bounded module, less breaks with it and it's easier for our future selves to find the cause.

GitHub pull requests made review a step in the workflow instead of an event on the calendar. Over time the PR turned into a ritual: a human reads every line and clicks approve. But it didn't change the assumptions about what was good or bad in code. Pull requests didn't change what we believed was easy or hard to change about designs later.

When AI writes all the code the human review of every pull request workflow doesn't scale. The choice isn't a human reviewing every line or a YOLO slopfest. The point of review has always been risk reduction, knowledge transfer, and developing shared patterns. Each of these can be be handled by seperate processes.

The one that should stay in pull requests is the risk review and reduction.

Here is how I think about risk contained in the code change of a pull requests:

## Cost

Every defect has a cost. I think about it as three numbers multiplied together:

**Cost = Frequency × Severity × Duration**

- **Frequency**: how many times the bug is encountered per unit time (rate)
- **Severity**: how bad it is each time it is encountered by the system ($)
- **Duration**: how long it is in production (time)

A bug that hits every user but only misaligns a button is cheap. A bug that corrupts data once a month and goes unnoticed for a year is expensive. Because it's multiplication, shrinking any one term shrinks the whole thing.

## Who handles which term

Automated CI/CD already does a good job on duration. Small changes, deployed often, with a fast rollback and someone watching the dashboards, means a bad change doesn't live in production very long. I've [written before](/blog/deploy-now) about why deploying fast often matters more than what you are deploying.

The PR is where we can manage Frequency and Severity. Before a change merges we want to lower how often it will fail and how bad it will be when it does. That is the job of risk reviewing a change. Not "did a human read every line," but did we reduce the frequency and severity of the defects this change will introduce?

Framed that way, a human reading the diff is one tool among many. And we can build systems that do a lot more of the work.

## Techniques

Here's what I have been using:

**Unit tests.** Still the foundation. Cheap to run on every change, and an AI will happily write them for you. Which leads to the problem: who checks the tests?

**Mutation testing.** If the tests change, they should fail, if they don't then maybe the test isn't any good.

**Coverage.** Not as a number to hit, but as a map. Which paths did nothing exercise? This is where frequency hides.

**Adversarial code review through sub agents.** Spin up a separate agent whose only job is to break the change. Find the edge case, the race condition, the unhandled error. Then have another agent verify each finding so a human isn't drowning in false positives.

**Blind review.** Give the a reviewer sub-agent the diff and the requirements, nothing else. Ask for where the diff strays from the ticket and what lies in the grey area.

**Third-party code review tools.** A different model, built by a different team, with different blind spots. Diversity of reviewers is the point.

## Agentic validation

Ask an agent to look at the diff and craft a test plan.

## Agentic risk rating and mitigation

This is the part I'm most excited about. Not every PR deserves the same scrutiny. A copy change and a database migration shouldn't get the same review.

Have an agent read the change and rate its risk against the three terms:

- **Frequency**: how many users or code paths does this touch?
- **Severity**: what's the blast radius if it's wrong? Cosmetic, data loss, security, money?
- **Duration**: how fast would we notice, and how fast could we roll it back?

Then have it suggest mitigations. Put it behind a feature flag. Ship it to a canary. Add a test for this specific path. Split the migration from the code change. Add an alert.

Low risk changes go through on the automated checks. High risk changes get the scarce resource: a human who knows the system, focused on the parts that matter.

## The question changes

Review used to ask "is this code good?" The better question was always "what happens if this is wrong, and what have we done to make that smaller?" AI didn't change that. It just made it impossible to keep pretending that reading every line was the answer.
