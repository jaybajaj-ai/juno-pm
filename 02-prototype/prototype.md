# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**https://wan-cultured-octagon.replit.app**

Built with Replit Agent from the build prompt below. For comparison, the same prompt built in Claude Code: https://claude.ai/artifact/KWNLCWCr6kDWJyof9zptW9

## What it demonstrates

One flow: Juno spots a sales promise the roadmap can't back, and alerts the PM who owns that item the same afternoon.

- **User:** Leo, the PM who owns SSO at RocketShip.
- **Screen:** one direct message from Juno. It shows what the account executive told Acme ("SSO by March", quoted with its source), what Jira says (the SSO epic is unscheduled, with no target date), how many accounts heard the promise, and why Juno flagged it. Leo can **Confirm** (Juno drafts a note to the account executive for Leo to edit and send), **Correct** (tell Juno why it isn't a conflict) or **Ignore**.
- **Testable assumption:** the PM learns about a conflicting promise within a day of it being made, not at renewal, and can judge it from the alert alone in under 30 seconds.
- **Guardrails:** Juno never messages the account executive or the customer, never changes Jira, and never proposes or confirms a date. That last one is the hard refusal from the Module 1 skill file.

## Debrief

- **What worked:** my partner saw the value for the PM right away. It closes the gap between Sales trying to keep a client and Product's roadmap, and it catches promises the customer remembers but no platform tracks.
- **What broke / felt like a toy:** it isn't clear what happens after Confirm. The flow ends with a note to the sales rep. It doesn't show whether the promise gets tracked, a review gets scheduled, or the roadmap and backlog get recalibrated.
- **What I'd change next pass:** make Confirm lead to a tracked next step that the PM still approves: link the promise to the Jira epic as a customer commitment, and offer a short sales and PM review before the renewal date. Juno proposes; the PM decides whether the roadmap moves. I'd also add this alert to the skill file as a second task, since today it only covers the weekly brief.

## Build prompt

The prompt sent to Replit Agent:

```
ROLE
You are a product designer building a low-fidelity prototype of Juno, an AI Associate PM that works inside RocketShip's team chat. RocketShip is a B2B SaaS platform for enterprise data teams. This is a quick test of one idea, not a finished product.

TASK
Build one screen: a direct message Juno sends to Leo, the PM who owns RocketShip's identity and access area, including SSO. On Tuesday at 14:10, Dana Ruiz, an account executive, posted a call summary in the #deal-acme channel: "Told Acme's CIO we'd have SSO by March, that should unblock the renewal." In Jira, the SSO epic has no target date. At 15:02, Juno alerts Leo to the mismatch. From the message alone, in under 30 seconds and without opening the deal thread or Jira, Leo must be able to tell whether this is a real conflict and what to do next.

CONSTRAINTS
- One screen only: a generic chat-app layout in grayscale, with a sidebar of channels and DMs and Juno's DM open. No real logos or brand styling.
- Use this data. Account: Acme Corp, enterprise, renews 30 April. Jira epic ROC-412 "SAML SSO for enterprise workspaces": status Unscheduled, no target date, last updated 6 weeks ago.
- Every claim has a source link. Clicking a link opens a small popover with the quoted message or the Jira fields. Nothing navigates away.
- Juno never acts on its own. It doesn't message Dana or the customer, and it doesn't change Jira. The only buttons are Confirm, Correct and Ignore:
  - Confirm expands a short draft note from Leo to Dana inside the message. The note says SSO has no date yet and asks her to hold off on confirming one with Acme until they talk. Leo can edit it, and a "Send as Leo" button replaces the draft with "Sent to Dana".
  - Correct shows three inline choices: "It's already scheduled", "The customer asked, we didn't promise" and "Other" (with a text box). Picking one shows "Got it. I won't flag this thread again."
  - Ignore collapses the alert to one grey line: "Dismissed".
- Juno never proposes or confirms a date, timeline or price, in the alert or in the draft. It may only quote what Dana said.
- 120 words max for the alert, not counting the draft.
- Show both timestamps (Dana at 14:10, Juno at 15:02) so it's clear Juno caught it the same afternoon.

FORMAT
The alert, top to bottom:
1. Title: "Possible promise not on the roadmap", with a tag: Acme Corp · Enterprise · renews 30 Apr.
2. What was said: Dana's quote, her name and role, the channel, the time and a source link.
3. What Jira says: the epic name, its status, its target date (none) and a source link.
4. Reach: "Accounts told: 1 (Acme). No other deal threads mention an SSO date."
5. Why I flagged this: one line.
6. Buttons: Confirm · Correct · Ignore.
```

<details>
<summary>Design pass (a second prompt that changes look and motion only)</summary>

Written from two design skills, Apple-style interface and motion principles and Emil Kowalski's UI polish rules, then sent to Replit Agent as an update.

```
This is a visual and motion pass only. Change CSS, styling and animation. Do not change any text, data, buttons, flows or the number of screens. Do not add features, pages, buttons, toggles or content. No real logos or brand styling; aim for the feel of Apple software, not its look.

Type: font-family -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif. No font downloads. Body 14px/1.5, weight 400, letter-spacing 0.005em. Alert title 17px/1.25, weight 600, letter-spacing -0.01em. Small meta text 12px, weight 500, letter-spacing 0.01em. Hierarchy comes from size, weight and leading together.

Colour: neutral grays only, plus one accent, system blue #0A84FF, used for the Confirm button and links. Use 4px-multiple spacing. Radii: alert card 14px, buttons 8px, popovers 12px. Layout dimensions stay as they are.

Depth: the sidebar is translucent, rgba(246,246,248,0.72) with backdrop-filter blur(20px) saturate(180%), plus a 1px hairline edge instead of a heavy border. Popovers use the same material with a stronger shadow (0 8px 30px rgba(0,0,0,0.12)). The alert card gets a soft shadow (0 1px 3px rgba(0,0,0,0.08)). Never stack one translucent surface on another.

Buttons: on :active, scale(0.97) with transition transform 120ms ease-out. Hover effects only inside @media (hover:hover) and (pointer:fine). Never use transition: all.

Easing: enter uses cubic-bezier(0.23,1,0.32,1). Exit is faster than enter.

Popovers: enter 160ms, from opacity 0 and scale(0.95) to full. Exit 120ms. transform-origin is the clicked link. Never animate from scale(0).

Confirm draft: expands over 260ms with cubic-bezier(0.32,0.72,0,1), height and opacity together. The "Sent to Dana" swap is a 200ms cross-fade with blur(2px).

Correct: the three choices fade in with a 40ms stagger, 200ms each.

Ignore: collapses over 220ms, opacity and height together, ending as the grey "Dismissed" line.

All transitions stay interruptible. Use CSS transitions, not keyframes. Animate only transform and opacity, except height on collapses.

prefers-reduced-motion: reduce: remove all scale and slide movement and use 150ms opacity cross-fades only. prefers-reduced-transparency: reduce: make the sidebar and popovers solid and drop the blur.
```

</details>
