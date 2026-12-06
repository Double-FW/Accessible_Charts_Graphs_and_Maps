# Designing agentic experiences for accessible charts, maps and complex graphics

**Double FW Ltd · 6 December 2026 · Version 0.1 · Discussion draft**

A useful graphic lets people follow their own questions. They can skim, compare, notice an exception, return to a detail or ask what changes under a different assumption. An agent could make some of those moves easier across visual, structured, spoken and tactile presentations. It could also silently change the scope, promote one interpretation or turn independent investigation into a series of requests for permission to see the data.

Start with what the person wants to understand, investigate, decide or do. The [primary design guide](Inclusive_Design_Charts_Maps_and_Complex_Graphics.md) establishes task-led design, comparable presentations and a shared data and state model. This draft applies those ideas when an agent can interpret a question, suggest a view, adapt a presentation or take an action. The examples are fictional and the approaches are research proposals.

## 1. Apply LGIR+S to the act of exploring

| Principle | What the person should be able to do | Design implication |
| --- | --- | --- |
| Legible | Know what they are exploring, what changed and what the agent used. | Keep the dataset, units, geography, period, active filters, selection, freshness and source visible or discoverable through the chosen presentation. Identify agent suggestions and distinguish them from applied changes. |
| Governable | Decide how to explore, what the agent may change, and when to stop or take over. | Separate answering a question from changing the view, saving a preference, sharing a result or starting an action. Offer preview, stop, undo where feasible, direct controls and an accessible route without the agent. |
| Interpretable | Trace an answer back to evidence, see its limits and correct the framing. | Link claims to rows, marks, map features or graph edges. Explain aggregation, boundary, denominator and uncertainty where they matter. Let people change an assumption and see how it affects the result. |
| Robust | Continue when data refreshes, a modality fails or an answer cannot be verified. | Bind queries to a known data version and state. Reject stale writes, reconcile interrupted operations and keep structured exploration available when the agent or graphic fails. |
| Satisfactory | Reach and verify a useful result at a manageable cost in effort, time and privacy. | Compare independent exploration, discovery and recovery across routes. Include people who cannot use the default view, who need combinations of modalities, and who choose to explore without an agent. |

Use the [LGIR+S draft specification](https://github.com/Double-FW/LGIR-S-Agentic-Experience-Principles/blob/main/SPECIFICATION.md) for details on scope and memory (1.7), state and evidence (1.8–1.9), bounded authority and alternatives (2.6–2.9), uncertainty and remedy (3.7–3.9), data integrity and recovery (4.6, 4.8–4.9), and quality, effort and dignity (5.6–5.9). Treat the proposed outcomes as hypotheses to evaluate on the actual product and data.

## 2. What guidance and research suggest

| Source | Implication for design |
| --- | --- |
| [W3C WAI guidance on complex images](https://www.w3.org/WAI/tutorials/images/complex/) and [UK Government Analysis Function accessible chart guidance](https://analysisfunction.civilservice.gov.uk/policy-store/charts-a-checklist/) | Begin with clear authored graphics, meaningful text equivalents and usable supporting detail. These give people durable access and a reliable basis for any agent explanation. Interactive exploration needs its own task and state design. |
| [Rich Screen Reader Experiences for Accessible Data Visualization](https://vis.csail.mit.edu/pubs/rich-screen-reader-vis-experiences/) and [Data Navigator](https://doi.org/10.1109/TVCG.2023.3327393) | Structure, navigation and description are distinct design decisions. A navigable model can offer direct jumps, overviews and relationships across different controls. Give users these capabilities directly and let the agent operate within the same model. |
| [Improving Low-Vision Chart Accessibility via On-Cursor Visual Context (CHI 2026)](https://visual-context.github.io/) | In the 22-person evaluation, bringing visual context closer to the point of attention improved access and reduced effort for some tasks while increasing visual load. Test optional context aids around a selected item, including with magnification and keyboard navigation. |
| [GraphWhisper (CHI 2026 extended abstract)](https://doi.org/10.1145/3772363.3799030) | A study with 15 blind and low-vision participants explored conversational questions about chart images. Difficulties with compressed images and complex encodings make image-only interpretation a candidate for bounded assistance. Prefer authoritative data for exact values and say when a result is an estimate from the image. |
| [GeoVisA11y (CHI 2026)](https://doi.org/10.1145/3772318.3790334) | With six screen-reader users and six sighted participants, the prototype study identified differences in how participants asked questions and navigated maps. Prototype explicit orientation and scope, and verify that people can understand and undo a suggested change in geographic level. |
| [Conversational Tactile Data Interfaces (IEEE VIS, November 2026)](https://vispubdata.ieeevis.org/year/2026/program/content/4c7e7219-cd6f-497a-96a3-436beecb4de2/) | In a small co-design study with three blind or low-vision co-designers, touch supported spatial sensemaking and helped people check agent responses. The design suggests a sequence worth testing: select, confirm, ask and verify. |
| [Accessible Fine-Grained Data Representation via Spatial Audio (2026)](https://doi.org/10.1109/MCG.2026.3690590) and [Augmented Tactile Maps from Floor Plans (2026)](https://pubmed.ncbi.nlm.nih.gov/42583171/) | A spatial audio study found different trade-offs for individual values and comparisons. A small indoor-map study explored tactile geometry with spoken labels. Select a modality for the task and context, then verify its usefulness alongside exact data and non-audio options. |

This is a selected review through 6 December 2026. The studies cover specific prototypes, participants, data and tasks. Most of the accessibility studies here focus on blind and low-vision participants. Investigate separately how features work for Deaf and deafblind people, people with motor, speech or cognitive access needs, and people with overlapping needs or different levels of familiarity with the domain.

## 3. Put agents and direct controls on the same information model

Design a shared, inspectable representation of entities and relationships before designing the agent. A chart might expose series, values and uncertainties. A map might expose locations, routes, floors, geometry and access attributes. A diagram might expose nodes, labelled edges, directions, conditions and versions. Give each item a stable identity that can be referenced from the visual mark, table, tactile selection, structured navigator or conversation. Where the formats serve different tasks, preserve the relevant meaning and actions rather than trying to render every element identically.

Track the data snapshot, definitions, permissions, filters, selection and what each presentation can currently answer. Consider explicit distinctions between zero, missing, unavailable, suppressed and not applicable. Use authorised data queries and reproducible calculations for numerical or spatial claims. Ground generated explanations in their results. When only an image is available, identify what could be read, what had to be estimated and what cannot be recovered. Provide the underlying source where available and permitted.

Prototype a question like “What changed here?” after someone selects a region with a keyboard, touches a point or pauses a trend. Confirm the referent if it is ambiguous. Return a concise finding and a way to inspect the detail. Preserve the reading or touch position unless the person chooses to move. If the question implies new filters, preview those changes or report explicitly that an answer used a separate temporary comparison. Make it possible to return to the original view.

### Give each modality a purpose

| Presentation or interaction | Where it may help | What to design and test |
| --- | --- | --- |
| Visual views and magnification | Detect patterns, compare shapes, track a selection at high zoom. | Keep labels, units, legends and selected states usable. Keep page magnification distinct from data zoom. Let users choose how much contextual detail follows focus. |
| Structured text, tables and braille | Find exact values, browse hierarchies, compare items and review evidence privately. | Provide meaningful navigation, search and comparison. Carry units, filters, caveats and missing values into tables and exports. Test braille and text without audio. |
| Spoken description and sonification | Hear a summary, scan a trend or check a point while using another output. | Explain the mapping from data to sound. Provide repeat, pause, speed and volume controls. Avoid competing with screen-reader speech and provide persistent equivalents for essential signals. |
| Tactile graphics and haptics | Build a spatial overview, trace connections or locate a selected feature. | Offer a legend and orientation. Distinguish user selection from an agent suggestion. Keep a physical reference stable or announce a change before refresh. Provide structured routes for the essential tasks when hardware is unavailable. |
| Keyboard, touch, switch, text or speech input | Navigate, ask a question, select or change a view under different access conditions. | Support direct input and non-gesture alternatives. Make controls discoverable without expecting people to know how to prompt. Test switching input or output mid-task with context preserved. |

Let people select modalities and levels of detail per task. Support useful combinations such as a magnified chart with screen-reader values, or a tactile display with typed questions and braille answers. Retain a preference only within the scope the person chooses. Take account of fatigue, shared spaces and situations where sound or precise input is impractical.

### Give the agent bounded roles

Start with a read-only role that can locate, describe or compute from the active state. An optional next step is to suggest a filter, comparison, new view or annotation for the person to apply. Bounded view changes may be useful after explicit delegation. Editing shared data, publishing, sending a location or creating an alert requires separate authority, a clear account of consequences and appropriate confirmation. Enforce scope and permissions in the service. A fluent answer or request does not establish authority.

Offer suggestions as optional invitations to explore. A suggestion such as “Would you like to compare the full period?” can make a caveat actionable. An unsolicited conclusion, automatic zoom or repeated spoken interruption can make it harder to explore independently. Test cases where the right agent behaviour is to wait, ask one clarifying question, explain a limitation or step aside.

## 4. Worked examples

### A chart someone wants to interrogate

A person explores a fictional dashboard of service wait times. They select one month using the keyboard and ask “Which area changed most?” The agent identifies the active metric and clarifies whether change means percentage points or relative percentage where both are plausible. A query returns the comparison from a known baseline. The person can inspect the underlying counts and compare the same selection in a table, a visual view or an optional audio scan. A small denominator and suppressed value remain apparent in every route. A claim about causes would require evidence beyond the chart.

Test whether the person can spot an exception the agent did not suggest, reproduce the comparison and identify when the ranking changes under another definition. Introduce an outdated answer after a filter change and check that it cannot masquerade as a current result.

### A map that supports route choice and orientation

A visitor to a fictional public venue wants to understand the layout and compare entrances and routes. They manually enter an origin or choose whether to share location. The map, list and structured spatial view distinguish place names, floors, distance, direction and route attributes. The agent can explain why a candidate matches stated access preferences, using documented edges and their freshness. Where lift status or step information is unavailable, show the gap and offer a way to confirm through the venue. A geographic summary or map label cannot establish that an individual route is safe or suitable.

Compare route search, step-by-step directions and free spatial exploration. Check whether someone can identify an alternative and explain where it diverges. Test location denial, a closure after the view was loaded and loss of the map renderer. Evaluate planning separately from live navigation and involve responsible service staff when real-world consequences are material.

### A live diagram someone needs to reason about and edit

A team member wants to trace a dependency through a process diagram. They navigate named nodes and ask which tasks are reachable if a particular condition holds. A graph query returns the path with relationship labels, direction and conditions. The person opens the relevant branch or pins a version for review. The agent proposes a change to a shared annotation as a draft with a before-and-after view. If a collaborator edits the same link, the service explains the conflict and offers a new review before applying a revised change.

Test tracing through cycles and conditional branches, returning to the overview, understanding pending rather than confirmed changes, and recovering from a concurrent edit. Verify that a structured export preserves the selection, relevant relationships and version used to make the decision.

## 5. Ethics and evaluation belong in the design

Collect a chosen presentation or route preference without classifying people by disability. Map access, processing, transmission, retention and sharing for images, queries, selections, exports and location. Precise location, saved routes, shared maps and filtered cohort data can be sensitive even when individual records are absent. Keep permissions and suppression consistent across tables, agent answers, drill-down and exports, including combinations of queries that could reveal protected values. Offer alternatives when optional processing or location sharing is declined. See [Data Ethics and Disability](https://github.com/Double-FW/Data_Ethics_and_Disability).

Compare a strong authored route, an agent-assisted route and a hybrid under equivalent tasks. Co-design with disabled people, including people previously excluded from the graphic. Make research participation accessible and give participants influence over which questions and tasks count. Keep research data separate from service analytics and ask about functional needs without requiring diagnosis. See [Nothing About Us Without Us](https://github.com/Double-FW/Data_Ethics_and_Disability/blob/main/Nothing_About_Us_Without_Us.md).

| Stage | What to do | Evidence to capture |
| --- | --- | --- |
| Define the task and stakes | Write an outcome brief and build on the primary guide's parity matrix. Include unprompted exploration and consequential decisions. | Essential facts, choices, relevant modalities, what people want to verify and the consequences of a wrong answer. |
| Prototype the alternatives | Pair direct controls with an optional agent. Compare whole tasks and introduce switches between modalities mid-task. | Correctness, effort, time, interruptions, privacy, sense of orientation, ability to follow a new question and ability to proceed independently. |
| Exercise failure and authority | Use test data with sparse counts, suppressed values, unclear referents, stale selections, unknown route attributes and conflicting edits. Remove the model or one output channel. | Which states and permissions were enforced, whether fallback actually worked and whether people could tell what had happened. |
| Decide and revisit | Set minimum outcomes for each essential task and relevant access route before testing. Review material model, data, renderer, modality or policy changes. | Results by tested task and route, disagreements, serious barriers, unknowns and named human decisions. |

Reuse the [primary guide's test catalogue](Inclusive_Design_Charts_Maps_and_Complex_Graphics.md#113-recommended-test-catalogue). T02–T04 cover parity, independent exploration and data integrity. T21–T24 cover updates, announcements, sound independence and combined access needs. T25–T31 cover geographic and diagram outcomes, collaboration, failure, exports, privacy and recovery. Add agent-specific probes for a changed referent, a claim with no evidence, a request outside authority and a stale result. Combine deterministic checks, manual and assistive-technology testing, and task research. Report the limits of each. A fast answer or a favourable average can hide exclusion or misleading information on a particular route.

## Questions for future design

- When does an agent help someone notice an unexpected pattern, and when does its framing make other interpretations harder to discover?
- What is the smallest amount of context that has to travel with a selection so people retain their place across modalities?
- Can a tactile or spatial presentation let someone check a model's interpretation for themselves, including when they disagree with it?
- Which map tasks need translation between presentations, and which need a recognisably spatial experience to preserve orientation?
- How should a system describe evidence and uncertainty without repeatedly interrupting exploration?
- How do agent shortcuts affect who can participate in shared analysis and who gets credit for an interpretation?
- When is the most valuable agent capability to suggest a view, and when is a better direct control the more durable design?

**Repository basis:** [Accessible Charts, Graphs and Maps at 16f4d7c](https://github.com/Double-FW/Accessible_Charts_Graphs_and_Maps/commit/16f4d7c77200c129fe0ed81c1f815e283d6ebb1d), especially steps 1–3 and 8–12 of the primary guide.
