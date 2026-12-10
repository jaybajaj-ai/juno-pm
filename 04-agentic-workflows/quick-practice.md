# Quick Practice · Make One Pillar Agentic

_Module 4 in-class exercise, worked for all three of Juno's pillars. This is an extra; the graded file is `agent-control-panel.md`._

| Pillar | Level | Pattern | Failure mode to watch | Lever that stops it |
|---|---|---|---|---|
| Risk flagging | 2 · Semi-autonomous | One ReAct loop | Silent failure | Structured Tool Outputs |
| Insight synthesis | 1 · Function-calling | Planner-Executor | Reasoning drift | North Star |
| Spec drafting | 1 · Function-calling | One ReAct loop | Infinite loop | Stop Conditions |

**Which pillar earns the most autonomy: risk flagging.** It has the narrowest job: one alert to one PM, dismissed in one click. Code can check its output (exact quote, live Jira fields). A missed alert costs a deal, while a wrong one costs a PM a minute. Insight synthesis and spec drafting produce judgment, which only a person or an eval can check, so they stay at Level 1 until Module 5's evals show Juno's calls match a PM's. This is the pillar the control panel specs.

## Risk flagging

**The job:** catch a sales promise the roadmap can't back, like a rep telling Acme Corp that "real-time Slack alerts" already exist, and put it in front of the owning PM within 1 hour.

**Level: 2, Semi-autonomous.**
- Why it's not Level 1: nobody triggers it. It screens every new #deal-* post and CRM note on its own.
- Why it's not Level 3: it stops at checkpoints. The PM presses Confirm before anything is logged, and it can never message the rep, the channel or the customer, because a wrong word mid-deal can't be taken back.

**Pattern: one ReAct loop.** Read the post, find the epic, check Jira and the roadmap, then draft. It's short, sequential and at most 6 steps, so it fits one agent. A Planner-Executor split would only add a handoff that can drop a step.

**Failure mode: silent failure.** The pillar makes lots of outside calls (Slack, CRM, Jira, Notion). If a Jira read fails and Juno treats the empty result as "not on the roadmap", it raises a false alarm and nobody sees an error. A stale "scheduled" is worse, because it hides a real broken promise.

## Insight synthesis

**The job:** the Module 1 skill file. Each week, turn new Slack escalations, Jira tickets, and support and sales notes into one ranked brief that tells the PM what matters most and why.

**Level: 1, Function-calling.**
- It runs when triggered (Monday 9am, or when the PM asks). It uses read-only tools, and the brief goes only to the PM.
- Why it's not Level 2: the ranking is a judgment the PM hasn't checked yet. Posting the brief to a team channel on its own would turn an unchecked ranking into the team's priorities. That has to wait until Module 5's evals show Juno ranks like a PM.

**Pattern: Planner-Executor.**
- RocketShip has "thousands of tickets untouched", far more than one context window holds, and the four sources can be read in parallel.
- The planner gives each source to its own executor. Each executor returns themes with distinct customer counts, a quote and a link. The planner then merges them, counts each customer once (Pearson Co shows up in both a support ticket and the pipeline snapshot) and ranks by P0–P3.
- **The cost:** a source can drop in the handoff. If the CRM executor fails, the Acme SSO deadline vanishes and the brief still looks complete. So the planner must confirm that every executor reported back before it ranks.

**Failure mode: reasoning drift.** Each step looks reasonable, but ten steps in Juno is ranking by noise (how often something comes up, or how senior the sender is) instead of by the P0–P3 framework.
- The loud items rise: Gavin's "Magic Button" email, Sarah's bright nav bar, dark mode.
- The P0s sink: Pearson Co's 403 lockout ($50k renewal in 45 days, threatening to cancel) and the CSV export 500s that Initech's $120k expansion depends on.

## Spec drafting

**The job:** turn a decided problem into a spec engineering can pick up. For example, the PM asks for a spec for Gavin's Q3 "AI story" prototype.

**Level: 1, Function-calling.**
- Why it's not Level 0: a grounded spec needs the source tickets, the roadmap and the engineering capacity note, which means tools.
- Why it's not Level 2: a spec commits pods that have no room. Platform & Infra can't take new load on the reporting database until Q4 sharding, and Security & Compliance can't review new permission models this quarter. What goes in a spec is the PM's call. Juno saves its draft as a Notion page and the PM files it.

**Pattern: one ReAct loop.** One spec, one context. Read the ask, pull the linked signals, check the roadmap and capacity, then fill the template section by section. The steps are sequential, so a split adds nothing.

**Failure mode: infinite loop.**
- The core requirement often isn't in any source. "Make it feel magical" and "make it pop" have no answer in Slack or Notion; only Gavin can say what he means.
- Left alone, Juno keeps searching for a definition that doesn't exist, or keeps revising a draft that can never be "complete".
- The fix is a stop condition with a defined "done": one search per missing requirement. If it isn't found, it goes in Open Questions for the PM. Allow at most 2 revision passes. Done means every section is filled or marked as an open question.
- **Runner-up: reasoning drift as scope creep.** The AI story slides into "summarize the dashboard", which reads the reporting database, the one thing Platform & Infra has blocked until Q4.
