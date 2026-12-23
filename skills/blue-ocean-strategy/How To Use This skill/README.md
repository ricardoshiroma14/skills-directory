# How to use Blue Ocean Strategy

Use **Quick Analysis** for a question, **Managed Project** for work you want to revisit, or **Executive Managed Project** for a managed initiative with formal leadership alignment gates. You can also request step-by-step coaching entirely in chat. Specify the governance mode at START; if you do not, the agent asks which managed mode you prefer.

In ChatGPT, select **Blue Ocean Strategy** with `@`. In Codex, use `$blue-ocean-strategy`. In Cursor, give your agent the skill folder including its guides. The commands below are ordinary prompts. File operations depend on the agent's access.

> @Blue Ocean Strategy How can I use this skill?

## Start a project

Choose one local folder or Google Drive folder for each project. Replace the brackets in these examples. Only assign a folder whose contents belong to the project.

> START a managed Blue Ocean project in [folder path or Drive link]. We want to understand why some cafés still write menus by hand. Use only the notes I provide. Work on Step 1 and wait for my review.

> START an Executive Managed Project in [folder path or Drive link]. We want to assess a new market opportunity. Facilitate each step with me, prepare the five executive gate briefs, and pause for an explicit gate decision before proceeding.

> INGEST [file]. Distinguish what buyers did from what they said. Flag any assumptions this changes, then PAUSE.

> RESUME [folder path or Drive link]. Tell me where we stopped, which evidence changed, and the one question I need to answer next.

If you would like to work without a folder, try “Coach me one step at a time in chat. Ask about one recent buying decision and wait.”

## What happens at each review?

| Step | What you review | What to check |
| --- | --- | --- |
| 1. Strategic scope | A single decision, buyer, task, category and actual alternative | Can you describe the outcome without prescribing a solution? |
| 2. Current Strategy Canvas | Comparable factors and sources for your offer, rivals and the actual workaround | Define units or anchors. Leave unknowns blank. Draw curves only where evidence supports them. |
| 3. Noncustomers | Reluctant, refusing and unexplored groups | Distinguish buyers of a rival from people outside the category. |
| 4. Buyer Utility Map | Where the buyer stopped, the suspected obstacle and a rival explanation | What would distinguish these explanations? |
| 5. Six Paths | Up to two plausible moves compared with staying put | Who might start buying and why? |
| 6. Offer design | Eliminate, Reduce, Raise, Create choices and the proposed canvas | What expense disappears? What new cost and buyer benefit result? |
| 7. Business validation | 7A buyer utility → 7B strategic price → 7C target cost → 7D adoption | Review each separately as supported, blocked or unknown. Stop at the first unresolved test. Keep later calculations conditional. |
| 8. Validation experiment | A real comparison, proposed owner, review date and advance, revise or stop criteria | Separate the test plan from results. Look for switching, payment or repeat use. |

## Executive alignment gates (optional)

Executive Managed Project adds leadership decisions to the same eight analytical steps; it does not replace them. These five gates are a practical governance adaptation, not a prescribed sequence from the book. See the [executive governance guide](../references/executive-governance.md) for briefing contents, approval rules, suggested attendees and handling of incomplete evidence.

| Gate | When to stop | Executive decision |
| --- | --- | --- |
| G1 Strategic mandate | After Step 1 | Approve scope, objectives and constraints. |
| G2 Market opportunity | After Steps 2–4 | Agree on noncustomers and buyer problems worth pursuing. |
| G3 Strategic direction | After Steps 5–6 | Choose a strategic move, proposed value curve and trade-offs, or stay put. |
| G4 Investment approval | After Step 7 review and Step 8 experiment design; before pilot | Approve the bounded test, resources, owner, review date and success criteria. Unresolved commercial conditions stay open. |
| G5 Go / Revise / Stop | After pilot results and refreshed business validation | Scale within an approved evidence-supported scope, revise and retest, or stop. |

Each gate requires an explicit decision: **approved**, **conditionally approved**, **revise and resubmit**, or **stop**. A conditional decision defines exactly what work is permitted and what evidence is required. A normal step approval does not authorize an executive gate. For example: “GATE 2 APPROVED — proceed with the Tier 2 pilot segment; keep the demand estimate provisional.” Record the actual approver and unresolved conditions. Do not infer executive consent.

Gate 4 can approve a narrowly scoped experiment to investigate the first unresolved Step 7 condition without implying the other conditions are passed. Return to that unresolved condition after results; do not skip 7A–7D or claim market validation from a funding decision.

## Commands to use at any time

| Command | What the agent does |
| --- | --- |
| START | Check the assigned folder, initialize the project once or recover existing work. |
| RESUME | Read the saved state and report the current question, changes and next action. |
| STATUS | Show progress, open issues and links (including mode, gates and conditions where applicable) without editing anything. |
| INGEST | Read the requested sources, register evidence once and flag affected conclusions. |
| AUDIT | Trace claims to sources, check scope and flag unsupported conclusions. |
| CHALLENGE | Find the strongest contrary evidence and an alternative explanation. |
| TEST | Design a Step 8 experiment for the current gap. Keep your place. |
| REVISE | Apply a correction to the specified step and flag downstream effects. |
| NEXT | Accept the result just reviewed and move one step or substep. If evidence is missing, decide whether to investigate or proceed provisionally. |
| GATE [1–5] [APPROVED / CONDITIONALLY APPROVED / REVISE AND RESUBMIT / STOP] | Record the explicit gate decision, decision-maker, rationale and conditions or return for revision. NEXT is not gate approval. |
| PAUSE | Save even unfinished work and record exactly where to pick up. |
| SUMMARIZE | Refresh the executive summary from reviewed work. Keep unresolved claims visible. |
| PUBLISH | Prepare the requested document or deck in Deliverables. External sharing requires a separate instruction. |

## Where to find everything

Keep one current copy of each file. Create a folder or document when it has content. Use descriptive names, with step numbers for analysis. Prefer Markdown and Excel locally, Google Docs and Sheets in Drive. Keep original formats for sources. Use relative links locally and stable Drive links in Drive.

**At the root**

- **00 - Start Here** is the first file to open. Record the project question, last update, current step or substep, status of all eight steps, key links, open evidence gaps, the exact pending question and the next action. Record governance mode. In executive mode, distinguish working-step and gate statuses, current/pending gate, conditions, links to gate briefs, and the last explicit gate decision. Mark unreviewed work as draft. When resuming, preserve the difference between paused and approved.
- **01 - Strategy Summary** gives the executive view of new demand, buyer value, cost, risks and next decision. Keep future sections pending.
- **02 - Decision Log** records each decision, date, who decided, rationale, evidence IDs and status. For gate decisions, also record gate ID, actual approver, outcome, conditions, permitted scope, accountable owner, review date and links to the brief. Append a revision referencing the old entry when a decision changes.

**Project folders**

| Folder | Contents |
| --- | --- |
| 01 - Research and Evidence | Evidence Register and original material organized as needed into Market Research, Customer Interviews, Competitive Intelligence and Industry Reports. Link external originals in place unless copying is requested. |
| 02 - Current Market | Steps 1–4, including the current canvas and buyer utility map. |
| 03 - Opportunity Design | Steps 5–6, including alternatives, the four actions and the proposed curve. |
| 04 - Business Validation | Steps 7–8, including separate judgments, models, tests and results. |
| 05 - Deliverables | Requested presentations and strategy documents; in executive mode, gate review briefs and approved decision summaries. Label provisional exports as drafts. |
| 99 - Archive | Superseded project versions worth retaining. Preserve original sources and active files. |

## How the evidence register works

Record one claim per row. Include a stable ID, claim, type, source link and precise location, date and scope, support or contradiction, status, affected steps and next check. Use **Observed** for documented actions, **Reported** for attributed statements, **Hypothesis** for an explanation to test and **Unknown** for a gap. Link calculations to inputs and label assumptions. Never treat repeated summaries of one source as independent evidence.

**Fictional handoff after Step 4**

> E001 records a café using a handwritten menu. H001 proposes that frequent price changes drove the choice. The reason remains unknown. The project is paused at Step 4, awaiting evidence. Ask the café owner what happened the last time the menu changed.

A new agent should resume with that question. An approved scope or a new conversation cannot turn H001 into a finding.

## Quick Analysis examples

Start with the offer, who skips it and what they do instead. Even a single observation can start the discussion. Bring buyer comments, prices and costs if you have them. Flag anything you’re guessing.

**Find new buyers**

> Our print shop sells custom menus, but many cafés still write theirs by hand. What would make them pay for printing for the first time? Compare two ideas and propose a small test.

**Redesign the offer**

> Build a strategy canvas comparing handwritten menus, custom printing and a weekly menu pack. Show what to eliminate, reduce, raise and create. Mark assumptions about buyers.

**Check the economics**

> Suppose a weekly pack sells for $30 and we want a 40% gross margin. What can it cost us? What would we need to learn before offering it to every café?

### What you’ll get

For this fictional print shop, one hypothesis is that frequent price changes make custom menus impractical. Test a reusable template with same-day proofs. Cutting custom design time could pay for faster updates.

At $30 per pack, the cost ceiling is **$18** to earn a 40% gross margin. The calculation says nothing about willingness to pay. Offer the pack to five cafés that currently write menus by hand and check who pays and reorders after a price change.
