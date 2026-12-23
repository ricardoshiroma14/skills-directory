# skills-directory

Skills that I created or use recurrently.

## How to use the skills

Choose a guide below for three prompts and a worked example. In ChatGPT, select an installed skill with `@` and ask **“How can I use this skill?”** In Codex, use the name in the last column followed by the same question.

| I want to… | Usage guide | Codex |
| --- | --- | --- |
| Turn commitments into a daily plan and track replies | [EDGE](skills/edge/How%20To%20Use%20This%20skill/README.md) | `$edge` |
| Decide what to tackle first in a new role | [First 90 Days](skills/first-90-days/How%20To%20Use%20This%20skill/README.md) | `$first-90-days` |
| Find out why potential buyers stay away | [Blue Ocean Strategy](skills/blue-ocean-strategy/How%20To%20Use%20This%20skill/README.md) | `$blue-ocean-strategy` |
| Improve a workflow or decide whether to expand an AI pilot | [Rewired](skills/rewired/How%20To%20Use%20This%20skill/README.md) | `$rewired` |
| Pick a chart or check a presentation’s argument | [Visual Thinking](skills/visual-thinking/How%20To%20Use%20This%20skill/README.md) | `$visual-thinking` |
| Challenge a plan one decision at a time | [Grill Me](skills/grill-me/How%20To%20Use%20This%20skill/README.md) | `$grill-me` |

## Skills

### grill-me

`grill-me` is a Codex skill for pressure-testing plans one decision at a time.

Use it when you want Codex to interview you rigorously but collaboratively about a plan, walk the design tree branch by branch, resolve dependencies between decisions, and avoid asking questions that can be answered from project evidence.

The skill tells Codex to:

- inspect available code, docs, configs, tests, planning files, local artifacts, and relevant external sources before asking answerable questions;
- ask exactly one question per turn;
- provide 2-4 numbered options with a recommended answer;
- accept numbered or free-form answers;
- challenge inconsistencies once with evidence and a recommended alternative;
- keep a compact visible decision log;
- create or update a structured Markdown artifact with decisions, rationale, rejected options, assumptions, evidence checked, open branches, deferrals, and final summary.

Example:

```text
$grill-me pressure-test this launch plan: ...
```

Skill files:

- [`skills/grill-me/SKILL.md`](skills/grill-me/SKILL.md)
- [`skills/grill-me/agents/openai.yaml`](skills/grill-me/agents/openai.yaml)

### visual-thinking

Use Look, See, Imagine, Show to develop and review decks, slides, charts and diagrams. Diagnose the decision with the six Ws, choose a visual with the 6×6 Rule and use SQVID to explore alternatives and tailor the result. Check what draws attention first and test whether a different baseline, segment or denominator changes the conclusion.

For example, compare total sales and sales per partner before choosing a region for a pilot. For a formatting request, keep the edit focused on the requested elements.

```text
$visual-thinking review this presentation for an executive audience. Identify unanswered questions and suggest specific visual changes.
```

- [Skill instructions](skills/visual-thinking/SKILL.md)
- [Building and comparing visuals](skills/visual-thinking/references/visuals.md)
- [Decision checks and presentation examples](skills/visual-thinking/references/decisions.md)
- [Interface settings](skills/visual-thinking/agents/openai.yaml)

### first-90-days

Use Michael Watkins’s *The First 90 Days* (2003) to plan a transition, review progress or prepare a conversation with a manager. Diagnose each part of the role, choose an early win and identify what can wait. The skill covers all ten chapters through original guidance and examples.

```text
$first-90-days I’m on day 43. Our partner channel is healthy, but a new integration has one interested customer and a week of engineering time. What should I commit to by day 60, and how should I discuss it with my VP?
```

- [Skill instructions](skills/first-90-days/SKILL.md)
- [Diagnosis and early wins](skills/first-90-days/references/diagnosis.md)
- [Manager conversations and coalitions](skills/first-90-days/references/conversations.md)
- [Team and progress reviews](skills/first-90-days/references/team-and-progress.md)
- [Interface settings](skills/first-90-days/agents/openai.yaml)

### blue-ocean-strategy

Use W. Chan Kim and Renée Mauborgne’s *Blue Ocean Strategy* (2005) to explore new demand or challenge a proposed launch. Compare the offer with what noncustomers do today, draw the value curves and decide which activities to cut or fund. Test buyer utility, price, cost and adoption before committing to a rollout. The skill draws on all nine chapters and includes original worked examples.

```text
$blue-ocean-strategy Small workshops still check their meters by hand. Would a plug-in alert service bring them into the market? Compare it with our installed system, identify what we could remove and propose a test before we fund a launch.
```

- [Skill instructions](skills/blue-ocean-strategy/SKILL.md)
- [Noncustomers and the Six Paths](skills/blue-ocean-strategy/references/discovery.md)
- [Strategy canvas and Four Actions](skills/blue-ocean-strategy/references/canvas.md)
- [Buyer utility, price, cost and adoption](skills/blue-ocean-strategy/references/viability.md)
- [Execution, portfolio choices and renewal](skills/blue-ocean-strategy/references/execution.md)
- [Interface settings](skills/blue-ocean-strategy/agents/openai.yaml)

### rewired

Apply the revised and expanded second edition of *Rewired* (2026) by Eric Lamarre, Kate Smaje and Rob Levin with Alex Singla and Alexander Sukharevsky. Decide where to invest, redesign a workflow, or determine whether an AI pilot merits expansion. The skill draws on all 39 chapters and includes a worked cost example and four case comparisons.

```text
$rewired Our distributors wait six days for a quote, mostly for stock confirmation. Should we automate quoting, improve inventory data, or replace the underlying system? Recommend one quarter of work and tell us how we’ll know it helped.
```

- [Skill instructions](skills/rewired/SKILL.md)
- [Domain selection and investment roadmap](skills/rewired/references/roadmap.md)
- [Workflow redesign and AI decision rights](skills/rewired/references/workflows.md)
- [Talent, operating models and new ventures](skills/rewired/references/people-and-organization.md)
- [Technology and data choices](skills/rewired/references/technology-and-data.md)
- [Pilot economics, adoption and scaling](skills/rewired/references/value-and-scale.md)
- [LATAM, Toyota, Freeport-McMoRan and DBS cases](skills/rewired/references/cases.md)
- [Interface settings](skills/rewired/agents/openai.yaml)

### EDGE

Use the Effective EDGE method to turn scattered messages, meeting notes and ideas into a realistic day or week. Work through Emptying, Deciding, Grouping and Executing with the tools you already use. Keep project outcomes, next actions, delegated work and calendar commitments distinct. The skill works with Microsoft 365, Google Workspace, mixed setups or paper. It requires no particular operating system or app.

```text
$edge Run a 20-minute Weekly Recharge from these notes and my calendar. Identify what I owe, what I’m waiting for and what needs time next week. Flag conflicts and propose a first action. Make no changes.
```

- [Skill instructions](skills/edge/SKILL.md)
- [Setting up EDGE across tools](skills/edge/references/setup.md)
- [Projects, delegation and communication](skills/edge/references/commitments.md)
- [Daily planning and Weekly Recharge](skills/edge/references/reviews.md)
- [Interface settings](skills/edge/agents/openai.yaml)
