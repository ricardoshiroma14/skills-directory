# Work backward from a blocked business decision

Apply chapters 17–29 and 34. Anchor each investment to a user, a release, a service constraint and a measurable change. Return only the layers that affect the decision.

## Scope the technical work

Trace one request through the user surface, workflow, model or rules, data, interfaces, systems of record and infrastructure. At each boundary ask what must cross, how fresh it must be, who has authority, who operates it, what can fail and what delay costs. Highlight the most consequential constraint first.

| Choice | What to establish | Evidence of progress |
|---|---|---|
| Reusable platform | Named internal or external consumers, repeated need, service owner, roadmap, funding, support promise and unit price | Active second consumer, shorter onboarding and less duplicate effort |
| API and tool access | Stable contract, documented semantics, authentication, authorized actions, versioning, tests, monitoring and retirement path | Actual reuse, change isolation, fewer brittle dependencies |
| Engineering environment | Source control, automated builds and checks, infrastructure definitions, observability, controlled releases and recovery | Lead time, deployment frequency, change failure rate and recovery time |
| AI delivery environment | Model access, approved data, reusable components, evaluation sets, workflow state, policy checks, traceability and cost attribution | Elapsed time from idea to safe use, quality, interventions, successful outcomes and spend |
| Legacy modernization | Specific barrier to timeliness, safe change, interoperability or availability | Restored service, reduction in lost work or unblocked releases |

Compare an existing application feature, a purchased platform, and a composed stack on time to value, proprietary control, customization, data terms, integration, run cost and switching. Test the smallest shared capability with two or three real workloads before generalizing. Keep identity, authorization, logging and evaluation consistent across model providers. Expose only approved operations via APIs or tool protocols. Distinguish enterprise standards from the solution architect's end-to-end design duties.

For a core constraint compare leaving it alone, wrapping an interface, extracting a capability and migrating a slice. Link the change to customer impact and the cost of delay or outage. Specify reconciliation, parallel operation, rollback, dependency recovery and decommissioning. Attribute idle capacity and cloud or inference consumption to workloads. Avoid promising savings until old costs can actually end.

## Build a data plan around decisions

For each proposed solution fill one line per essential input.

| Decision and consequence of error | Field or document and business meaning | Authoritative producer | Permitted purpose and consumer | Quality and freshness test | Gap, owner, due release and cost |
|---|---|---|---|---|---|

Follow each critical input from collection through processing, shared definitions and delivery to its consumer. Check accuracy, completeness, uniqueness, consistency across systems, continuity over time, availability, timeliness, interpretability and access controls. Test at the moment of use. A fresh warehouse feeding a stale application still fails.

For documents, verify authority, effective date, conflicting versions, permissions and retrieval success on real questions. Preserve source references. Introduce a vocabulary for shared concepts, an explicit graph for necessary relationships, or semantic search for retrieval when the problem warrants it. Keep lineage and change history. Review automated cleaning against original samples and make corrections reversible.

### Decide if a data product is justified

Group overlapping demand across the next 12–24 months. Compare independent pipelines with building and operating one reusable product plus local connections. Include upkeep, quality incidents, permission changes, onboarding and likely reuse. Keep single-use work local when reuse has weak evidence.

Write a product contract with consumers, owner, sources, transformations, identifiers, semantics, interface, freshness, quality, access, monitoring, support, feedback, version and retirement terms. Central teams define interoperable standards and shared infrastructure. The source business owns meaning and quality, a steward handles defects, the product owner prioritizes use and value, and engineers operate pipelines. Price the business effect of errors to prioritize fixes.

### Decide if new proprietary signals merit investment

Identify a costly uncertain decision and a signal only the organization can reliably collect. On a permitted sample compare decisions with and without that signal. Check incremental lift after capture, verification, maintenance and privacy costs. If justified, capture outcomes and corrections in the workflow with source, timestamp, consent or other authority and permitted reuse. Monitor who and what is missing from feedback.

## Establish rights before use

Map permission separately for access, transformation, inference, output, sharing, retention and training. Give each agent a distinct identity with minimum access. Examine whether allowed inputs can produce restricted inferences or bleed across customers. Include providers and partners. Where rights are unclear, isolate the dependency and use authorized alternatives for exploratory work.

Keep a use-case register. For serious failure modes name exposure, prevention, detection, incident owner, fallback and recovery test. Embed repeatable checks early and involve independent specialists for material risks. Require evidence of reliability, policy fit, understandable behavior and customer benefit. Verify current external obligations with authoritative sources before giving compliance advice.
