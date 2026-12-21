# Redesign work and decide how much authority AI should have

Apply chapters 5, 11, 20–22, 28, 30 and 34. Start with one actual job, a normal example, an exception and the standard for a completed result. Keep the user's requested scope. Propose a design only unless execution has been separately authorized.

## Select the simplest effective method

Screen candidates by volume, value of a better or faster decision, unstructured variation, interaction across systems, observability of success, allowable error, cost of recovery and change effort. Examine where work queues form. A high-volume low-risk drafting task and an irreversible commitment need different controls even in one workflow.

| Work left after simplifying | Starting method | Test before increasing complexity |
|---|---|---|
| Fixed eligibility, arithmetic or routing | Rule, lookup or existing automation | Check completeness of rules and exception handling |
| Forecast, ranking or constrained allocation | Predictive model or optimizer | Compare with the current rule on held-out outcomes and real constraints |
| Reading, drafting, extraction or explanation | Retrieval or generation with cited evidence and a reviewer | Measure factual errors, unsupported statements and net review effort |
| Choosing a variable sequence of permitted steps | Constrained agent with explicit tools and limits | Demonstrate a gain over a fixed flow on representative exceptions |
| Unclear authority, unresolved conflicts or severe harm | Named human with decision support | Specify the missing authority or evidence and a safe holding state |

Separate an assistant invoked by a person, a triggered task with a bounded output, a coordinated workflow spanning tasks, and optimization across workflows. Choose the lowest level that changes the target outcome. Reserve orchestration across teams for cases with aligned measures, shared state, a conflict rule and a responsible human. More steps can multiply failures.

## Specify the operating contract

Map the current and proposed paths side by side. Retain a row for deleted work so the source of benefits is visible. For material steps fill the following fields.

| Step and trigger | Inputs and authoritative source | Human, rule, model or agent | Permitted action and limit | Acceptance evidence | Exception owner and fallback |
|---|---|---|---|---|---|
| Example · Request arrives with incomplete terms | Approved request and current price book | Extractor plus rule | Draft missing-field list only | Each claim links to a current field or approved source | Route inconsistent terms to sales operations and leave quote unchanged |

For each agent define task boundary, identity, context, available tools, allowed reads and writes, stopping rule, retry and spend limits, handoff schema and duplicate prevention. Separate proposing, approving and committing changes. Keep approvals enforceable outside generated text. Specify who can override or pause the workflow and who clears the queue if it stops.

Give input owners responsibility for data quality and entitlements, subject experts responsibility for policy and examples, and operators responsibility for verification and recovery. Name one business owner for the final result. Size human review at peak volume, including exceptions and time to recover. Show which work moves to people and how they will learn it.

## Test the complete outcome

- Build a versioned set of representative, rare, uncertain and prohibited cases. Include stale or conflicting sources, inaccessible data, missing fields, duplicate requests and unavailable tools. Specify the correct action or acceptable range and when abstaining is required. Keep a held-out set.
- Compare against the current process and a simpler alternative on the same cases. Run repeated trials for variable outputs. Inspect the sequence and resulting system state as well as the response. Check retrieval, grounding, precision and recall when relevant, calibration, cohort differences, policy violations, escalation quality, completion, rework, tail latency and full cost per accepted result.
- Use deterministic checks for hard constraints, qualified reviewers for judgment and human-calibrated automated grading for scale. Agree thresholds with owners before testing. Treat forbidden actions as release blockers even when averages look strong. A clean small sample leaves residual uncertainty.
- Progress from offline replay to shadow operation without writes to a limited supervised release. Specify monitoring by version, alerts, pause criteria, manual continuity, rollback and retesting after changes. Convert observed failures into regression cases. Retain protected traces only as permitted.
- Prefer retrieval for changing facts. Consider tuning for repeatable behavior after checking source quality, instructions and simpler methods. Avoid adding agents for tasks that can share a deterministic workflow.

## Apply this to software delivery

Compare manual delivery, task assistance, integrated workflow automation and supervised agent work. Supply the relevant interfaces, conventions, allowed files, test fixtures and definition of done. Keep independent code review, automated tests, deployment controls and rollback. Identify where faster implementation creates a review or testing backlog. Measure accepted changes, time to production, failed changes, maintenance and cost per successful release. Direct freed time to a named backlog or service improvement.
