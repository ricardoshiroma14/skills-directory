# Determine whether value survives rollout

Use chapters 2, 4 and 30–35. Apply these calculation conventions as analytical aids. Define the unit of success before assigning any benefit.

## Reconcile the business case

Identify the baseline, comparison group or counterfactual, time period, eligibility rules, volumes and exclusions. Compare like-for-like cohorts, mix, seasonality, quality and service levels. Show actuals, forecasts, target ranges and unknowns separately. When data are missing, give the break-even condition and the cheapest way to resolve it.

1. Follow the funnel from eligible cases to attempted cases to accepted results, including failed attempts, repeat work and human rescue. Separate first-pass, assisted and eventual success. Count unique cases. If using an observed total, omit any conversion factor already reflected in it.
2. Compute full cost per accepted outcome as all attributable costs for the cohort divided by distinct accepted results at a common quality bar. Include software, idle and active infrastructure, tools, retries, oversight, integration, support, errors and fallback labor within the chosen boundary. Show fixed and variable portions. With zero successes, report cost incurred and an undefined unit cost. Compare a whole operation with a whole operation or a pilot with matched pilot cases.
3. Value incremental sales at contribution margin after displacement. Count avoided losses only against a supported counterfactual. Track net hours freed after review and downstream rework as capacity. Monetize only the portion tied to a specific avoided expense or demonstrable additional output. Keep speculative opportunity value separate. Never claim both labor savings and extra output from the same hours.
4. Calculate period operating benefit from incremental contribution plus verified avoided expense and nonoverlapping risk reduction less incremental recurring cost. Include adoption, monitoring, local support and model maintenance. Avoid subtracting costs already netted in a per-case change. Charge shared investments once in the portfolio and disclose allocations in domain views.
5. Model ramp by cohort. Keep one-time build, migration, training and rollout cash separate from recurring costs. Show period net cash and cumulative cash including initial outlay. Identify the first sustained positive period and cumulative payback separately. State any horizon and denominator for a return. An annual operating gain divided by initial investment is a run-rate multiple. Label any comparison to chapter 2 as a selected group of successful transformations with its own scope and timing.
6. Stress the assumptions that could reverse the choice, typically utilization, adoption, accepted quality, review burden, local setup cost or benefit conversion. For a positive net contribution per success, break-even successes per period = incremental fixed cost / net contribution per success, rounded up. If contribution is zero or negative, added volume cannot cover fixed cost under those assumptions.

### Worked example with invented inputs

A support pilot sees 1,000 eligible requests per month. 600 try the new path, 480 finish correctly there, 120 return to manual handling. The other 400 stay manual. Adoption is 60%, success among attempts is 80%, and the new path resolves 48% of eligible demand.

Assume each of the 480 completions eliminates a verified $6 vendor fee. Each of the 600 attempts costs $1 including review, the other 520 cases retain their $6 fee, and support costs $1,200 per month. Assume all cases ultimately finish correctly, with no additional costs. Baseline cost is $6,000. New cost is $3,120 + $600 + $1,200 = $4,920, or $4.92 per completed request across the operation. Monthly savings are $1,080. An initial $6,480 outlay pays back after six full months at that performance with no ramp.

At 600 attempts the threshold for recurring break-even is 300 avoided fees. If the vendor contract has a fixed minimum that prevents any invoice reduction, recurring cash instead falls by $1,800 per month. Verify the contract before scaling.

## Locate the cause of a stalled pilot

| Observation | Check next | Intervention to test |
|---|---|---|
| Good demo, little routine use | Observe a skipped case, extra logins, trust, incentives and access | Co-design with users in their existing tools, practice exceptions and remove duplicate work |
| High use, little accepted output | Review errors, overrides, missing context, drift and eligibility | Narrow scope, improve inputs or revert a step to a rule or human |
| Local time saved, no business gain | Inspect downstream queues, contracts and capacity disposition | Change staffing or routing, renegotiate a variable fee or test incremental throughput |
| First site wins, next site struggles | Compare process, data rights, local systems, champions and unit costs | Isolate differences and test the riskiest adapter before committing another wave |
| Delivery slows or run costs grow | Check shared queues, divided ownership, scarce specialists, idle compute and model routing | Reassign build and support, fund a reusable service, simplify or retire low-value work |

## Change the work and decide on replication

Use a business KPI, an operational driver and a time-bound team objective. Pair each with baseline, target, owner, reporting frequency, source and a limit that protects customers. Track sustained use and skills alongside financial impact and team health. Use general tool uptake to diagnose habits. Measure domain outcomes for specific workflows.

Make the business owner responsible for adoption. Identify which behavior changes, why the user benefits, what leaders will demonstrate, how people practice, and which incentive or old step must disappear. Include upstream and downstream owners. Budget training, support and site adaptation from discovery. Stress-test a change effort comparable to development where uncertainty is high, then replace that assumption with real estimates.

Define the repeatable unit such as a site, channel, segment or team. Separate the stable core, local configuration, required interfaces, evaluation pack, training, runbook and support model. Sequence dissimilar units individually, use expanding cohorts for similar units with experienced trainers, and synchronize genuinely coupled cutovers only with rehearsed recovery.

At review, **expand** only when real use, net value, control performance and a ready next unit are demonstrated. **Repair or narrow** when a named problem has an affordable, time-bounded test. **Pause** for unsafe operation or unresolved authority. **Stop or redeploy** when the economics fail under plausible improvements. Give the next owner, review date and evidence that would change the decision.
