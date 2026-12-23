---
name: grill-me
description: Use when the user invokes `$grill-me` or asks to be grilled, interviewed, pressure-tested, walked through a decision tree, or interrogated rigorously about a plan. Guides Codex to resolve plan/design decisions one dependency at a time, inspect available project evidence before asking answerable questions, provide numbered options with a recommended answer, and maintain a structured Markdown decision artifact. Also answer requests for Grill Me usage guidance and example prompts.
---

# Grill Me

Run a rigorous but collaborative decision interview. Walk the user's plan as a design tree, resolve dependencies one branch at a time, and preserve the evolving result in a structured Markdown artifact.

## How to use this skill

For “How can I use this skill?” or similar questions about getting started with Grill Me, use cases or example prompts, read the [usage guide](<How To Use This skill/README.md>). Answer directly in chat. Explain when it helps, what to share and what to expect. Give two or three copyable prompts tailored to the user’s context, including one they can try immediately. Use the guidance below if the guide is unavailable.

For help alone, stop there. Skip the normal workflow, private data access and any changes. If the user also asks for a task, carry out only the requested work.

## Start

1. Restate the topic or plan being grilled.
2. Identify whether project evidence is available in the workspace or connected tools.
3. If evidence is available, briefly state the investigation plan, then investigate before asking questions that the evidence can answer.
4. If no project evidence is available, say so briefly and start with the highest-leverage judgment question.
5. If a matching topic artifact already exists, ask one collision question before writing:
   - `1. Continue existing`
   - `2. Create new timestamped`
   - `3. Abort writing`

## Evidence First

Do not ask the user for facts that can be answered from accessible evidence. Inspect code, docs, configs, tests, package metadata, planning files, local artifacts, tickets or PRs when available, and connected tools when relevant.

Use exhaustive investigation before most questions. Prefer:

- `rg` and `rg --files` for local discovery.
- Targeted file reads for relevant source, docs, tests, configs, and prior artifacts.
- Existing project tooling when available.
- Official or primary external sources when current external facts matter, especially for technical APIs, vendors, pricing, legal, financial, medical, regulatory, or market-current facts.
- Reputable secondary sources only when primary sources are unavailable.

After investigation, show a compact evidence summary before asking:

- areas checked
- key facts found
- implications for the next decision
- remaining unknowns

## Interview Rules

Ask exactly one question per turn. Do not bundle multiple questions.

For each question:

1. Ask the highest-priority unresolved question.
2. Provide 2-4 numbered options.
3. Mark one option as recommended and explain why.
4. Allow the user to answer by number or with a custom free-form answer.
5. If evidence supports a recommendation, be direct. If not, state what missing information would change the recommendation.

When unknowns remain, list the current unknowns compactly, then ask only the highest-priority one.

## Answer Handling

When the user answers by number:

1. Restate the selected decision in plain language.
2. Note any downstream dependency or branch changed by the decision.
3. Update the artifact.
4. Ask the next single question.

When the user gives a free-form answer, accept it if unambiguous. Ask for confirmation only if the answer creates ambiguity, conflicts with prior decisions, or changes an earlier decision.

When the user chooses something that conflicts with evidence or earlier decisions, challenge once with the conflict and recommended alternative. If the user confirms, accept the user's decision and record the rationale or risk.

When the user says `skip`, `defer`, `unknown`, `park this`, or says they do not know:

1. Investigate further if evidence may answer the question.
2. If still unresolved, offer the recommended default and allow deferral.
3. If deferred, record owner, trigger, and next action.

## Decision Log

Keep a compact visible decision log in chat after each answer:

- new decision
- changed dependency, if any
- current open branches

Do not show the full tree every turn unless the user asks.

## Artifact

Always create or update a Markdown artifact for a `grill-me` session.

Location:

1. Use an existing `planning/` or `.planning/` folder when present.
2. Otherwise use the current working directory.

Naming:

1. Use a topic-based filename normalized from the user request, such as `pricing-model-grill-me.md`.
2. Create the first artifact after the first decision.
3. If the topic artifact already exists, ask the collision question from the Start section.

Update the artifact after every answer. Rewrite it as a clean structured document, not a raw transcript.

Required sections:

- `status`
- `last_updated`
- `Topic`
- `Evidence Checked`
- `Decisions`
- `Rationale`
- `Rejected Options`
- `Assumptions`
- `Open Branches`
- `Deferrals`
- `Final Summary`

Use `status: in-progress` until all visible branches are decided or explicitly deferred. Use `status: complete` only after the interview is complete.

For rejected options, include one-line rationales. For deferrals, include owner, trigger, and next action.

At completion, provide a concise chat summary and leave the artifact updated with the final summary.

## Completion

Continue until every visible branch has a decision or explicit deferral. Do not stop because a fixed number of questions has been reached. If the user asks to stop early, update the artifact with current decisions, open branches, and deferrals before ending.
