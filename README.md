# skills-directory

Skills that I created or use recurrently.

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
