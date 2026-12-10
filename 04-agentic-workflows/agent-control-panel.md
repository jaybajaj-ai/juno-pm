# Agent Control Panel · Juno

_Module 4. Built in the format of `M4 - Agent Control Panel.html`. Final version, tightened after the silent-failure test in `self-review.md`. The first draft is `agent-control-panel-v1.md`._

## What Juno Is Doing

Risk flagging: Juno catches a sales promise the roadmap can't back, like a rep telling Acme Corp that real-time Slack alerts already exist, and puts it in front of the PM who owns that item within 1 hour of the post.

Quick Practice: Level 2, semi-autonomous. It runs on its own inside the M3 permission tiers and stops at the checkpoints below. The pattern is one ReAct loop. The failure mode to watch is a silent failure: a Jira read that fails and comes back looking like "not on the roadmap".

## Four Levers

**Stop Conditions** (Loop):

- Stage 1 screen: 1 model step per new post or CRM note, with no tools. It answers yes, no or unsure; unsure goes to Stage 2 like a yes. Most runs end here.
- Stage 2: max_steps 6 tool calls per possible promise. A typical alert takes 4. At step 6, Juno sends what it has, labelled "Incomplete check".
- Abort if 2 tool calls fail in a row, or if Juno calls the same tool with the same arguments twice.
- Hard timeout: 120s wall clock per run. This covers Juno's own steps, not the PM's reply.
- Done means Stage 1 answered no, the promise is backed (see Confidence Thresholds), or the PM pressed Confirm, Correct or Ignore. A delivered alert isn't done until the PM acts on it.

**Structured Tool Outputs** (Tools):

Every tool returns `status: ok | not_found | error`, plus fields Juno can check without guessing. An `error` never reads as an empty result.

- `read_deal_post` / `read_crm_note`: `ok` + verbatim text, author, timestamp, link. `not_found` if deleted.
- `read_account`: `ok` + stage, ARR, close or renewal date. `not_found` if the account isn't in the pipeline snapshot.
- `search_epics`: `ok` + a list of {epic_id, title, owner} + count. A count of 0 means "no epic matches" and escalates. `error` means Jira wasn't searched, and Juno says nothing about the roadmap.
- `read_epic`: `ok` + status, target date, owner, last updated, URL. A missing field is an explicit `null`, never left out. "Last updated" drives the 14-day freshness rule.
- `read_roadmap`: `ok` + {item, committed: true/false}.
- `search_deal_threads`: `ok` + a list of accounts that heard the same promise + count.
- `draft_*`: `ok` + draft text + `check_passed: true/false` + the reason it failed.
- `draft_alert` also returns `delivered: true/false` and the Slack message ID. No message ID means the PM never got it.
- `log_commitment`: `ok` + the Notion row ID. No row ID means not logged.

**Confidence Thresholds** (Verification):

These are conditions, not a score.

- Backed: the epic is committed, its target date meets what the rep promised, and Jira was updated in the last 14 days. No alert. The record is kept with the epic's last-updated date.
- High: the promise isn't backed and everything checks out. The quote matches the post word for word, exactly one epic matches and it has an owner, Jira and the roadmap were read in this run and agree, and Jira was updated in the last 14 days. The alert goes straight to the owning PM's DM with Confirm / Correct / Ignore and the drafts attached.
- Medium: no epic or no owner matches, Jira and the roadmap disagree, the post mentions a price, discount or contract term, or the epic hasn't been updated in 14+ days. The alert goes to the head of product's DM, labelled with what didn't match. A stale epic is labelled "Jira says on track, but it hasn't been updated since <date>." Juno never guesses an owner, and a stale epic never counts as backed.
- Low: the quote can't be matched word for word, Jira or the roadmap couldn't be read, or the run hit a stop condition. The alert still goes out, labelled "Unverified" or "Incomplete check", with the source link and no drafts. It goes to the owning PM if Jira named one, and to the head of product otherwise.
- In every band, nothing reaches the rep, the deal channel or the customer, and nothing is logged until the PM presses Confirm.

**North Star** (Context):

You are Juno. Your single goal: when a rep or a CRM note tells a customer that a feature, date or capability exists as a given, show the owning PM the rep's exact words next to what Jira and the roadmap say, within 1 hour. Always quote the rep word for word and link the Jira epic. Never state a date or price in your own words, and never say "not on the roadmap" unless you read Jira in this run.

## Rules of Engagement

**Agency Permission:**

- Decides alone: whether a post holds a promise, which epic it matches, and whether to alert the owner or escalate to the head of product.
- Drafts on its own: the alert, the note to the rep, and the review request.
- Proposes and waits: logging the promise to Customer Commitments (the PM presses Confirm). The PM edits the note to the rep and sends it in their own name.
- Cannot: message the rep or a channel, email a customer, edit Jira, or write any date or price.

**Access Control:**

- Juno runs under its own read-only service account, joined only to the #deal-* channels. It never borrows a PM's login.
- READ: #deal-* posts, CRM call notes, Jira epics, the Notion roadmap, the pipeline snapshot.
- WRITE: the Customer Commitments table in Notion, after Confirm only.
- DELIVER: alerts to one PM's DM, either the owning PM or the head of product.
- CANNOT reach: DMs, customer email, the reporting database, pricing and contract systems, Jira write, or posting to any channel.

**Fallback Protocols:**

- 2 tool calls fail in a row: stop the run. If Jira or the roadmap was the failure, re-queue the run every 15 min, up to 4 times (1 hour). Then send the head of product an alert labelled "Couldn't check Jira: unverified", with the full trace.
- Step 6 or the 120s timeout: send what Juno has, labelled "Incomplete check". No seventh step.
- The quote doesn't match the source: send it labelled "Unverified", with a link so the PM can check.
- A draft contains a date or price in Juno's own words: regenerate once. If it fails again, send the alert without the draft, labelled "Draft withheld: it included a date."
- `log_commitment` fails: tell the PM "Not logged" with a retry button. Never report a promise as logged without a row ID.
- The owning PM's Slack status is out of office: send to the head of product instead.
- `draft_alert` comes back `delivered: false`, or the PM hasn't pressed Confirm, Correct or Ignore within 4 working hours: re-send to the head of product.
- Daily at 9am: if any #deal-* channel isn't joined, or Juno screened 0 posts on a working day, alert the head of product.
- Every Stage 1 "no" is logged with the post ID, and 20 a week are sampled for the Module 5 evals.
- No fallback drops an alert silently. Every one is logged for the Module 5 evals.

**Checkpoints:**

- Every write to Customer Commitments: the PM presses Confirm.
- Every message to a rep, a deal channel or a customer: the PM sends it in their own name. Juno only drafts.
- A post that mentions a price, discount or contract term: the head of product reviews it before any draft exists.
- No epic or owner matches, or Jira and the roadmap disagree: the head of product decides who owns it before any other PM is alerted.
