# Self-Review · Trying to Break the Control Panel

_Module 4, lab step 3. This is an extra; the graded file is `agent-control-panel.md`._

**How it got there:** first draft `agent-control-panel-v1.md` → the 4 test runs below → 4 changes → final `agent-control-panel.md`.

**The instructor's prompt:**

> Try to make it fail through [the failure mode I named in Quick Practice]. Walk through a realistic run step by step. For each lever, say Stops, Partly or Doesn't, and quote the exact setting that catches it. If nothing catches it, say where it slips through.

**The failure mode (from `quick-practice.md`):** silent failure. A step fails quietly, Juno moves on, and nobody sees an error.

Run 1 uses Jessica L.'s CRM note word for word from the Sales Pipeline Snapshot. Runs 2–4 use made-up posts built on facts from the RocketShip docs. Every quote in the tables comes from the first draft.

## Scorecard (first draft)

| Lever | Run 1: Jira down | Run 2: stale Jira | Run 3: unseen alert | Run 4: no run |
|---|---|---|---|---|
| Stop Conditions | Doesn't | Doesn't | Doesn't | Doesn't |
| Structured Tool Outputs | **Stops** | Doesn't | Doesn't | Doesn't |
| Confidence Thresholds | **Stops** | Doesn't | Doesn't | Doesn't |
| North Star | Partly | Doesn't | Doesn't | Doesn't |
| **Outcome** | Caught | Slips through | Slips through | Slips through |

## Run 1: Jira is down (caught)

1. Jessica's CRM note arrives: *"Mentioned we have real-time Slack alerts for pipeline failures, they got excited about it, might have oversold this a bit, will follow up."*
2. Stage 1 marks it as a promise, and `read_crm_note` returns `ok` with the text.
3. `search_epics("real-time Slack alerts")` returns **`error`** because Jira timed out.
4. `read_roadmap` returns `ok`. The item is listed under "Not committed… Unassigned".
5. The tempting wrong answer: "Not on the roadmap, and nobody owns it."

| Lever | Verdict | The setting |
|---|---|---|
| Stop Conditions | Doesn't | "Abort if 2 tool calls fail in a row". The roadmap read succeeded in between, so this never fires. |
| Structured Tool Outputs | **Stops** | "`error` means Jira wasn't searched, and Juno says nothing about the roadmap." |
| Confidence Thresholds | **Stops** | "Low: … Jira or the roadmap couldn't be read … The alert still goes out, labelled "Unverified"" |
| North Star | Partly | "never say "not on the roadmap" unless you read Jira in this run." It steers the model; it doesn't check anything. |

**Gap found:** the Low band doesn't say who gets the alert when no owner is known.

## Run 2: Jira answers, but it's stale (slips through)

1. A rep posts in #deal-acme: "Okta SSO ships Oct 1." Suppose Security & Compliance has quietly slipped SSO past Oct 1 and nobody updated Jira.
2. `read_epic` returns `ok`: In progress, target Oct 1, last updated 7 weeks ago.
3. `read_roadmap` returns `ok`: committed, Oct 1. Jira and the roadmap agree.
4. Juno treats the promise as backed and says nothing. Acme's deal dies on Oct 1.

| Lever | Verdict | Why |
|---|---|---|
| Stop Conditions | Doesn't | "Done means Stage 1 found no promise, or one alert was delivered." A promise Juno judges backed has no defined outcome. |
| Structured Tool Outputs | Doesn't | `read_epic` returns "last updated", but no rule uses it. An `ok` with stale contents looks like a success. |
| Confidence Thresholds | Doesn't | "Jira and the roadmap were read in this run and agree." They agree because both are stale. |
| North Star | Doesn't | "never say "not on the roadmap" unless you read Jira in this run." Juno did read Jira. |

**Where it slips:** the draft guards against a false alarm but not a false all-clear. The M3 PRD named both risks ("a stale 'scheduled' hides a real one"), but the draft only covers the first.

## Run 3: delivered to someone who isn't there (slips through)

1. A rep posts in #deal-globex: "Told Globex the webhook connector lands next month."
2. The roadmap says the connector slipped to Q4 in the Data Pipeline pod. The Jira epic lists Marcus as its owner, and Marcus is on parental leave through the end of the month.
3. Everything checks out, so it's the High band and the alert goes to Marcus's DM.
4. Nobody reads it, and Globex signs expecting a webhook next month.

| Lever | Verdict | Why |
|---|---|---|
| Stop Conditions | Doesn't | "Done means … one alert was delivered." Delivered counts as done. |
| Structured Tool Outputs | Doesn't | `draft_*` returns "`ok` + draft text + `check_passed: true/false`". Nothing reports whether the alert was delivered or read. |
| Confidence Thresholds | Doesn't | It's the High band: everything checked out. |
| North Star | Doesn't | "show the owning PM the rep's exact words". Juno did. |

**Where it slips:** between delivered and acted on. No checkpoint or fallback covers an alert nobody answers.

## Run 4: the run never starts (slips through)

1. A new #deal-initech channel opens for Initech's expansion. Nobody adds Juno's service account to it.
2. A second way to get the same result: Stage 1 reads "told them it's on our radar" as not a promise, and the run counts that as "Done".

| Lever | Verdict | Why |
|---|---|---|
| All four | Doesn't | Every lever governs a run that's already going. Access Control says "joined only to the #deal-* channels" but not who joins it to new ones. |

**Where it slips:** before the run. Nothing checks for runs that never happen, and nothing checks Stage 1's "no" answers.

## The 4 changes (first draft → final)

**1. Stale Jira counts as unverified, and "backed" becomes a defined outcome.** Fixes Run 2.
- Confidence Thresholds, new Backed band: "the epic is committed, its target date meets what the rep promised, and Jira was updated in the last 14 days. No alert."
- High now also requires "Jira was updated in the last 14 days".
- Medium now also fires when "the epic hasn't been updated in 14+ days", labelled "Jira says on track, but it hasn't been updated since <date>", and "a stale epic never counts as backed".
- Structured Tool Outputs, `read_epic`: "'Last updated' drives the 14-day freshness rule."

**2. Done means the PM acted, not that an alert was sent.** Fixes Run 3.
- Stop Conditions: "Done means Stage 1 found no promise, or one alert was delivered" becomes "Done means Stage 1 answered no, the promise is backed …, or the PM pressed Confirm, Correct or Ignore." The 120s timeout now covers "Juno's own steps, not the PM's reply".
- Structured Tool Outputs: "`draft_alert` also returns `delivered: true/false` and the Slack message ID."
- Fallback Protocols: an out-of-office owner goes to the head of product, and so does any alert with "`delivered: false`" or no reply "within 4 working hours".

**3. A watch on runs that never start.** Fixes Run 4.
- Fallback Protocols: "Daily at 9am: if any #deal-* channel isn't joined, or Juno screened 0 posts on a working day, alert the head of product."
- Stop Conditions: Stage 1 "answers yes, no or unsure; unsure goes to Stage 2 like a yes."
- Fallback Protocols: "Every Stage 1 "no" is logged with the post ID, and 20 a week are sampled for the Module 5 evals."

**4. Low-band alerts always have a recipient.** Fixes the gap in Run 1.
- Confidence Thresholds, Low: "It goes to the owning PM if Jira named one, and to the head of product otherwise."

## What the test taught

The first draft only covered a failed call inside a run. Silent failures also hide in three other places:
- calls that succeed but return stale data (Run 2);
- after an alert is delivered (Run 3);
- before a run starts (Run 4).

The draft passed the case it was designed around and failed the three nobody had walked through. That's the reason to run this test before calling the panel final.
