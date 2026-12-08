# Harness Sketch · Juno

> Module 3 · Lab 1. A rough first pass at the six harness surfaces, before the AI PRD. The full spec is in [`prd.md`](prd.md).

## Step 1 · Juno's role and task

For the PM who owns a roadmap item: when a sales rep promises a customer something the roadmap can't back, Juno DMs that PM the same afternoon.

## Step 2 · What in the RocketShip docs changes what Juno sees or does

- **Strategy pillar:** P0 covers "issues that block enterprise onboarding, renewals". A promise tied to a deal that's signing or renewing goes to the top.
- **Eng constraint:** the Security & Compliance pod can't review new AI access this quarter. So Juno only reads; it gets no Jira write access.
- **Sales blocker:** Acme won't sign without SSO by Oct 1, and SSO is a committed P0 for Oct 1. That promise is backed, so Juno stays quiet.
- **Raw signal:** Jessica told Acme "maybe" on TikTok integration. That isn't a promise, so no alert. A different rep's "yes, that's coming" is one, so Juno flags it.

## Step 3 · What Juno sees, does, and remembers

**01 Context.** New posts in the #deal-* Slack channels and CRM call notes, checked against Jira epics and the Q3/Q4 roadmap. Plus the sales pipeline snapshot, so it knows how soon the account signs or renews. Not DMs, customer email or pricing.

**02 Tools.** It can search Jira and the roadmap, check other deal threads to count which accounts heard the same promise, and draft an alert to the PM. It can't message the rep or the customer, and it can't touch Jira.

**04 Memory.** What the PM decided on each alert (Confirm / Correct / Ignore), so it doesn't flag the same thread twice. It never remembers Jira status; it re-checks every time.

## Step 4 · How many attempts, and what it does without asking

**03 Loop.** One quick check on every sales post: is this a promise? If yes, a few steps to find the matching epic and draft the alert. Rough guess: under 6 steps.

**05 Permissions.** Reading and drafting the alert to the PM happen on their own. Logging the promise needs the PM to press Confirm. Anything to the rep or the customer is the PM's to send, never Juno's.

## Step 5 · The check before it ships

**06 Verification.** Honestly, only the PM right now. The idea: the quote has to match the sales post word for word, and Juno never writes a date or price in its own words.
