# Building and comparing visuals

Start with the question the audience needs to answer. Sketch the relationship with labels and a few marks before applying the requested brand or template. Check whether each mark earns its place by clarifying a difference, a connection or an action.

## Construction rules

| Framework | Build the view | Watch for |
|---|---|---|
| Portrait | Name the subject. Select the traits that distinguish it from a realistic alternative. Line up comparable traits across profiles. | Separate users, buyers, influencers and approvers when they have different needs. Label unknown roles. |
| Chart | Define the population, measure, denominator, units and period. Use a shared scale for comparisons. Start magnitude bars at zero. Use a table for exact lookup. | Label changes in share in percentage points. Keep missing values distinct from zero. Show the whole or state which categories are omitted. |
| Map | Anchor on a recognizable place, entity or concept. Define what position, distance, boundaries and links mean. Label conceptual axes and their endpoints. | Separate reporting lines from observed influence. Treat unverified influence as a hypothesis. For geographic comparisons consider whether population or area drives the result. |
| Timeline | Anchor on a start or deadline. Use proportional intervals for elapsed time. Label a sequence with no time scale as phases. Add parallel tracks for owners or dependencies. | Distinguish a milestone from work that takes time. Use a loop only when recurrence matters. Distinguish committed dates from estimates. |
| Flowchart | Start with the triggering event. Use verbs for actions and questions for decisions. Label exits and connect each path to an outcome, handoff or retry. | Trace the normal route and an exception. Give every loop an exit. Show a causal link only when the evidence supports the mechanism. |
| Multivariable plot | State the relationship to examine. Start with two labeled axes. Add size, color or separate panels only if the extra variable changes the interpretation. Scale bubbles by area. | Check outliers, sample coverage and alternative explanations. Separate observations from scenarios. Use a comparison of criteria when the evidence is qualitative. |

## Choose how to explain “Why?”

- **Plot a relationship** when the question concerns variation, a threshold, an exception or the effect of changing an assumption. Distinguish observations from modeled outcomes. A trend alone does not establish a cause.
- **Show a calculation** when the answer follows from a known rule. Name each input, the operation, the units and the outcome. For a fixed monthly service, divide the monthly fee by millions of output tokens delivered that month. At positive volume, halving output doubles the unit cost. At zero volume, unit cost is undefined. To explore a range of volumes, use a sensitivity plot. Put redundant arithmetic in the notes.
- **Sketch the logic** when a few concepts explain a decision. Label the factors, connections and expected result. For example, two teams sharing a resource might wait longer if their peaks overlap. Show the overlap, label the delay as a hypothesis and identify the usage and queue data needed to check it. Reserve mathematical operators for relationships that actually hold.

## Make scale meaningful

Identify who experiences the result and what changes for them. Pair an unfamiliar quantity with a familiar unit when the conversion is supported. Keep the original measure, the conversion basis and any material caveat visible. If inputs are missing, name them.

For example, a service handling 12,000 requests in a 20-workday month averages 600 requests per workday. That average says nothing about peak load. To estimate cost per successful task, count verified completions and include the cost of failed attempts and retries. Token volume alone cannot establish how many tasks succeeded.

## Combine frameworks when the relationship matters

| Questions | View | Design choice |
|---|---|---|
| How much + When | Time series | Put time on the horizontal axis. Mark the boundary between actuals and forecasts. Leave gaps where data are missing. |
| How much + How | Quantified value chain | Attach cost, time or yield to each step. Check for double counting before adding stages. |
| Who + When | Swimlane timeline | Align teams to one calendar. Show when a handoff constrains another team. |
| Where + Who | Influence map | Anchor on the decision. Show who advises, buys and approves. Use separate line styles for different relationships. |
| Where + How much | Regional comparison | Use proportional symbols for totals or shaded regions for comparable rates. Use aligned bars if ranking matters more than location. |
| How much + Why | Sensitivity plot | Vary one input on the horizontal axis. Plot the outcome, label fixed assumptions and mark any supported threshold. |

If two measures require incompatible scales, try aligned panels with a shared category or time axis. Keep labels, order and colors stable across views. Call out changes in scale or population.

## Direct attention

- **Proximity and shading** — Group related marks and labels. Use a quiet background or light band to identify a range. Avoid implying a group where none exists.
- **Color and shape** — Reserve contrast for the finding or decision. Pair color with a label, symbol or line style. Keep the same meaning across the deck.
- **Size and orientation** — Give comparable marks a common baseline and orientation. Use visual weight to establish reading order. Preserve quantitative proportions.
- **Direction** — Use alignment to guide scanning. Reserve arrows for a defined sequence, movement or influence. Label ambiguous connections.

Inspect the result at presentation size, then as a thumbnail. Identify the first thing you notice. If the legend or decoration wins, reduce its prominence. Recheck readability without relying on color alone.

## Worked example

A vendor rises from 12% to 15% share while a rival falls from 20% to 18%. To show current leadership, rank the rival first at 18%. To show momentum, use a zero-centered change chart with +3 and −2 percentage points. If the decision needs both, align the current shares and changes by vendor. The rival still leads while the gap narrows from eight points to three.
