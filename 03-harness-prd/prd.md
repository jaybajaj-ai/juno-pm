# AI PRD · Juno

_Module 3. Built in the format of `M3 - AI PRD Builder.html`._

## Problem & user

Juno flags a sales promise the roadmap can't back, like a rep telling Acme Corp that real-time Slack alerts already exist, to the PM who owns that item within an hour of it being written down. Juno does this inside limits a human set on purpose, and defends every call it makes.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | New #deal-* posts and CRM notes, checked against Jira, the Notion roadmap and the pipeline snapshot, all read live. No DMs, customer email, reporting database or pricing. |
| 02 Tools | 7 reads, 3 drafts, and 1 write (`log_commitment`, only after Confirm). No messaging, no customer email, no Jira edits. |
| 03 Loop | A 1-turn screen on every post, then at most 6 turns per possible promise. Escalates when no epic or owner matches, the roadmap and Jira disagree, price comes up, or 2 calls fail. |
| 04 Memory | One record per promise, at team scope. PM corrections outrank the model. Jira status is never cached. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked |
| 06 Verification | A code check: exact quote, live Jira fields, no date or price in Juno's own words. Failures go out labelled, never dropped. |

## 01 Context · Data Requirements

**Required sources, and exclusions**

Sources:
- New posts in Slack #deal-* channels and new CRM call notes: where the promise is written down.
- Jira epics, read live: status, target date, owner, last updated.
- The Product Quarterly Roadmap in Notion: committed vs. not committed.
- The Sales Pipeline Snapshot: account, deal stage, ARR, close or renewal date. This sets how urgent an alert is.
- In the prompt on every call: Juno's skill file and the strategy one-pager's P0–P3 framework. Both are small and stable.

Excluded:
- DMs and customer email: private, and they would need new access that the Security & Compliance pod has no capacity to review this quarter.
- The reporting database: Platform & Infra can't take new read load until the table is sharded in Q4, and Juno doesn't need it.
- Pricing and contract systems: Juno never handles price, so it never sees price.
- Press and public statements, such as Gavin's "AI-powered dashboard" interview: out of scope for V1, because the source isn't in Slack or the CRM.

**How fresh must it be**

- Every new deal post or CRM note is screened within 15 minutes. An alert reaches the owning PM within 1 hour of the original post.
- Jira and the roadmap are read live at alert time, never from a cache. A stale "unscheduled" raises a false alarm; a stale "scheduled" hides a real one.
- If Jira or the roadmap can't be reached, Juno never says "not on the roadmap". It retries for up to 1 hour, then sends the alert labelled "Couldn't check Jira: unverified". The promise still deserves the PM's eyes.

## 02 Tools · System Capabilities

**The verb list**

- `read_deal_post(post_id)`: READ
- `read_crm_note(note_id)`: READ
- `read_account(account)`: READ. Stage, ARR and dates from the pipeline snapshot.
- `search_epics(feature_terms)`: READ
- `read_epic(epic_id)`: READ
- `read_roadmap()`: READ
- `search_deal_threads(feature_terms)`: READ. Which other accounts heard the same promise.
- `draft_alert(recipient, promise, evidence)`: DRAFT. Delivered only to the owning PM's DM with Confirm / Correct / Ignore. If the item has no owner, it goes to the head of product's DM instead.
- `draft_note_to_rep(promise)`: DRAFT. Runs after Confirm. The PM edits it and sends it as themselves.
- `draft_review_request(account, pm, rep)`: DRAFT. Runs after Confirm. Proposes a short sales and PM review before the account signs or renews.
- `log_commitment(promise, account, epic)`: WRITE. Adds the promise to the Customer Commitments table in Notion. Runs only when the PM presses Confirm.

**Deliberate omissions**

- No `message_rep()` or `post_to_channel()`: whether a colleague's promise was wrong is a call about their deal. The PM makes that call, in their own name.
- No `email_customer()`: walking back a promise to Acme mid-deal can't be undone. A person does it.
- No `update_epic()`: no Jira dates, status, priority or links. A Jira write scope would need a security review that the Security & Compliance pod has no capacity for this quarter. It also keeps the roadmap a human decision: Juno flags and the PM decides whether anything moves.
- No tool can write a date or a price. Drafts may only quote what the rep said. This is the hard refusal from the Module 1 skill file.

## 03 Loop · AI Costs & Latency

**Turn ceiling and escalation**

- Stage 1: one turn per new post or note. It asks whether this states a feature, date or capability to a customer as a given. Most posts stop here.
- Stage 2: posts that pass get at most 6 tool turns, including the drafts after Confirm. A typical alert takes 4: read, match, check, draft. If it reaches turn 6, Juno sends what it has, labelled "incomplete check". It never stops silently.
- Escalate to the head of product, instead of guessing an owner, when:
  - no epic matches the promised feature, or the item has no owner (Acme's "real-time Slack alerts" and the TikTok "yes, that's coming" both land here);
  - the roadmap and Jira disagree about the same item, because which one is true is a human call;
  - the post mentions a price, discount or contract term;
  - 2 tool calls fail in a row.

**Latency and cost target**

- Nobody is waiting on this, so the target is time to the PM, not seconds: 95% of alerts arrive within 1 hour of the post.
- Cost, assuming about 200 deal posts and CRM notes per working day:
  - Stage 1: about $0.002 each, so $0.40 a day.
  - Stage 2: about 5% pass, so 10 a day at a $0.10 ceiling each, so $1.00 a day.
  - Total: about $31 a month.
- Tokens aren't the constraint; the PM's attention is. The cap is 3 alerts per PM per day. The rest go into one end-of-day digest, ranked by how soon the account signs or renews.

## 04 Memory · Data Requirements

**What persists, at what scope**

- Team scope, one record per promise: the quote, source link, account, rep, matched epic, and the PM's decision (Confirm / Correct / Ignore).
- A PM's corrections apply to the items they own. They never silence alerts for another PM's items.
- Juno keeps no profile of reps, such as a "tends to oversell" score. Each promise is judged on its own words.
- Jira status is never stored. It is re-read every time, because a stale status is worse than none.

**Expiry and write rules**

- A promise record lasts until the deal is won or lost, or until 90 days after the renewal date it was made for.
- A PM's Correct ("It's already scheduled", "The customer asked, we didn't promise") is the final state and outranks the model. Juno won't alert on that thread again. If the rep restates the promise in a new post, that counts as a new promise.
- Ignore hides that one alert. The record stays for 30 days so the Module 5 evals can count false alarms.
- The model's original alert is kept next to any human correction, marked superseded, for audit. Model output never overwrites a human decision.

## 05 Permissions · AI Risks & Mitigations

**The permission tier**

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | blocked |

**Justification**

- Reads are auto: they change nothing, so the blast radius is wasted tokens.
- Drafts are auto: an alert lands in one PM's DM and is dismissed in one click. A wrong alert costs that PM a minute, while a missed one can cost a deal. Acme won't sign without the features it was told about.
- Writes need confirmation: a row in the Customer Commitments table is a record Sales and Product will act on. It can be undone, but people act on it first.
- Sends are blocked: anything that reaches the rep, the deal channel or the customer can't be taken back during a live deal, and it is the PM's call in their own name. Juno drafts it and the PM sends it. Irreversible plus wide is never auto, however good the evals look.

## 06 Verification · AI Testing & Measurement

**The check before output ships**

Before any alert reaches a PM, a code check (not the model) confirms:
- The quoted promise appears word for word in the post or note fetched in this run. A paraphrase fails.
- The epic status and target date shown match the Jira fields read in this run, and link to the epic.
- No date, timeline or price appears in Juno's own words, in the alert or in any draft. One may appear only inside the rep's quote. This makes the Module 1 hard refusal a check instead of a hope.

**Failure behaviour**

- Quote doesn't match: the alert goes out labelled "Unverified: I think there's a promise in #deal-acme but couldn't match the exact words. Link below; please check it yourself."
- Jira can't be read: the alert says "Couldn't confirm the roadmap status", never "not on the roadmap".
- A date or price in Juno's own words: the draft is regenerated once. If it fails again, the alert goes out without the draft, saying "Draft withheld: it included a date."
- Juno never rewrites a quote to pass the check. Every failure is logged for the Module 5 evals, and nothing is dropped silently.

## Eval plan

_Stub. Module 5 fills this in: the human eval rubric in `05-evals/human-rubric.md`, with its golden set, pass thresholds, and regression cadence for the verification gate above._

## Out of scope

Any capability not in the verb list above, and any action tiered `blocked`. Both are decisions on the record, not omissions. In V1 that means: messaging the rep or the deal channel, emailing the customer, editing Jira, proposing or confirming any date or price, and promises made outside Slack and the CRM (such as press interviews).
