# The Harness You Already Use · Claude Code

> Module 3 · in-class exercise. Pick an AI tool I actually use, name its six harness surfaces, and find the weakest one.

## The six surfaces

| Surface | Claude Code |
|---|---|
| **01 Context**: what it sees | My instruction files (CLAUDE.md) go into the prompt at the start of every session. Repo files, docs and the web it fetches on demand with search and read tools. Nothing is pre-indexed. |
| **02 Tools**: what it can do | It reads and edits files, runs shell commands, searches the web, starts sub-agents, and uses connected apps such as GitHub, Linear and Slack. The tools I left out are as much a decision as the ones I gave it. |
| **03 Loop**: how long it runs | It chains tool calls until it decides the task is done or it needs me. There is no fixed turn limit. The real limits are the context window, which gets compacted when it fills up, and me pressing Escape. |
| **04 Memory**: what survives | Instruction files plus a small memory folder of facts it writes itself. The conversation is gone after `/clear`, so I have it write a handoff file before clearing. |
| **05 Permissions**: what it asks first | Mostly confirm by default: I approve tool calls unless they're on an allow-list. Hooks block some actions mechanically, such as printing secrets. Commit, push and anything that touches production need me to say so. |
| **06 Verification**: how I find out it's wrong | For code: tests, CI, and a second AI that reviews every pull request. For everything else (writing, research, plans): nothing but me reading it. |

## Weakest surface: Verification, outside of code

Code has tests and a second-model review. A PRD, a research summary or a plan has no check except me, and it sounds just as confident when it's wrong. Memory comes second: a remembered fact can go stale without warning, which is worse than no memory at all.

## Post for #cohort-channel

> Claude Code. Weakest surface: verification. For code it's strong (tests + a second AI reviews every PR), but for docs and research nothing checks the output except me. Biggest lesson: the model underneath is the same one anyone can rent; what makes it mine is the harness: instruction files, hooks, memory and permission rules.
