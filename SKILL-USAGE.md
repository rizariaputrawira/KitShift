# KitShift Skill Use Cases

A practical guide to all **54 skills**: when to choose one, what to ask, and what result to expect. This is a full-coverage example, **not a command to run every skill**.

## How to use this guide

- **U — user-invoked only:** explicitly request the skill. Its metadata requests no implicit model invocation; the selected host must support that field to enforce exposure. The explicit-request boundary still applies where it does not.
- **M — model-invokable:** the assistant may select it when relevant and supported by the host; you can also request it explicitly. Its action-specific scope still applies. For example, a model-invokable security audit still needs an explicit, bounded audit request.
- The prompt column gives example arguments for that row's skill. You can also say “Use `<skill-name>` to …” in ordinary language.

For the primary consequential-design loop, see [Design and review](AGENT-WORKFLOW.md#design-and-review); this catalog remains an on-demand reference, not a sequence.

Ordinary-language requests work without a particular slash-command interface:

```text
Use workflow-design-discovery to grill me about the booking cancellation rules.
Implement the approved availability slice; do not commit or publish.
```

Examples describe **intended results, not checks already performed**. A skill does not create missing tools, grant permissions, or guarantee model compliance. Read-only requests remain read-only. Image generation, installation, tracker publication, commits, pushes, and deployment need their own applicable authority.

The diagrams show decision and information flow, not automatic dispatch. Dashed arrows are conditional additions. Each skill appears in one use-case table; its link opens the full procedure. [Sources and license boundaries](README.md#documentation-sources-and-licenses) remain separate from this usage guide.

For who owns execution, delegation, review and acceptance, read [How agents work in KitShift](AGENT-WORKFLOW.md). That guide explains collaboration responsibilities across supported harnesses—Oh My Pi (`omp`) and Antigravity CLI (`agy`); this guide remains the skill-selection catalog.

## Cross-harness helpers

Each entrypoint selects native tools for Oh My Pi (`omp`) or its conditional `references/agy-usage.md` companion for Antigravity CLI (`agy`). The companion resolves bundled executables from the loaded skill directory while preserving the active project's cwd; CLI examples are not native omp tool syntax.

| Skill | Invocation | When to choose it | Example prompt | Intended result |
|---|---|---|---|---|
| [workflow-task-tracking](skills/workflow-task-tracking/SKILL.md) | M | Track an authorized multi-step task | “Track the reservation work and attach verification evidence as tasks complete.” | Task lifecycle state and inspectable evidence, using the host's supported store. |
| [code-search](skills/code-search/SKILL.md) | M | Locate code or files by regex/glob | “Find capacity checks under `src/` and distinguish search failures from no matches.” | Relevant file/line results with surrounding source inspected. |
| [code-python-and-notebooks](skills/code-python-and-notebooks/SKILL.md) | M | Inspect/edit notebook cells or execute authorized Python | “Clear cell 2's source without executing the notebook or changing other cells.” | A bounded notebook edit with unrelated data preserved; execution requires its own authority. |

## Local tabular data

| Skill | Invocation | When to choose it | Example prompt | Intended result |
|---|---|---|---|---|
| [kitshift-data-preparation](skills/kitshift-data-preparation/SKILL.md) | M | Prepare local CSV, XLSX or Parquet for exploration or matching | “Profile and prepare this CSV without replacing the source.” | Traceable derived data, quality issues and reconciliation, subject to authorized writes. |
| [kitshift-data-matching](skills/kitshift-data-matching/SKILL.md) | M | Match records across datasets using identifiers or approximate attributes | “Match these customer files and leave ambiguous pairs for review.” | Correspondence evidence, review populations and an accepted-only join when justified. |

For broader business questions, query-only work or independent review of supplied analysis, use enabled `data-analysis`, `data-sql-analysis` or `data-analysis-review` respectively when actually available. These optional Skillstash capabilities are not installed prerequisites; report an unavailable capability rather than treating preparation or matching as its replacement.

For “Explore these local files” or “Answer this question and save a reusable report,” `kitshift-data-analyst` can execute the enabled analysis owner's procedure using the [local execution/artifact handoff](skills/code-python-and-notebooks/references/local-analysis.md). Request a script or notebook, checked result tables and appropriate charts/report; fresh execution and rendered inspection are separate evidence. This does not add an analysis skill or silently enable an unavailable owner.


## Example: a community-workshop booking product

**Hypothetical scenario—not a KitShift application:** workshop members reserve shared equipment; staff manage availability and returns. The project may have a public marketing website, a staff dashboard, and mobile web. React Native/Expo and Swift are **alternative, optional client projects**, not requirements.

Suppose the work spans discovery, implementation, reviews, a pause, and later maintenance. Different moments justify different skills:

1. [Understand and plan](#1-understand-and-plan) — resolve the right questions and define acceptance.
2. [Design and build](#2-design-and-build) — implement only the authorized scope.
3. [Choose the UI/platform branch](#3-choose-the-uiplatform-branch) — use the actual surface and stack.
4. [Review and prepare delivery](#4-review-and-prepare-delivery) — gather evidence and draft publication material.
5. [Pause, learn, and maintain](#5-pause-learn-and-maintain) — preserve context and improve the next task.

For a small, clear bug, skip the large-project planning and design branches. For backend-only work, skip the UI branch entirely.

## 1. Understand and plan

**Situation:** “Members need reservations, but we disagree about holds, cancellations, and staff overrides.” Choose the branch that resolves the actual uncertainty; setup and documentation adoption are not prerequisites for every task.

Plain queries can also ask “Which available skill fits an uncertain booking policy?” or “Re-explain your previous point about a hold versus a confirmed reservation.” A recommendation does not dispatch work; clarification does not change the task.

Use brainstorming for unresolved intent. Explicitly request project planning's specification branch for settled context, decision map for unresolved decisions obstructing the route, or implementation tickets for approved scope. Setup applies only when needed and requested; none is a universal predecessor.

```mermaid
flowchart TD
    P0["What does the booking work need?"]
    P0 -->|"Unresolved intent or design and review requested"| P1["workflow-design-discovery: explore with context"]
    P1 -->|"Consequential design with approach open, or design and fresh review requested"| PD["Draft one reviewable design or reuse a supplied design"]
    P1 -->|"Discussion only"| PT["Return the requested discussion; stop"]
    P0 -. "Independent review of a supplied design requested" .-> PR["docs-design-and-plan-review: one fresh, read-only reviewer"]
    PD -. "Fresh review applies and is available" .-> PR
    PD -->|"Draft or discussion only"| PS["Return the requested draft or discussion; stop"]
    PD -. "Fresh review unavailable" .-> PU["Report why the draft is unreviewed"]
    PR --> PF["Return findings and dispositions, or report an incomplete review"]
    PF --> PB["User decides whether to build via existing approval path"]
    PU --> PB
    P0 -->|"Settled context; spec requested"| P8["workflow-project-planning: specification"]
    P0 -->|"Large uncertain effort; decision map requested"| P10["workflow-project-planning: decision map"]
    P0 -->|"Approved scope; ticket breakdown requested"| P11["workflow-project-planning: implementation tickets"]
    P0 -. "Ask to learn a concept" .-> P3["workflow-teaching"]
    P0 -. "Terms or relationships conflict" .-> P5["docs-domain-modeling"]
    P0 -. "An external fact is missing" .-> P6["workflow-research"]
    P0 -. "Ask for questions to send to someone else" .-> P7["workflow-questionnaire"]
    P0 -. "Need authoritative documentation context" .-> P9["docs-engineering: read-only"]
    P0 -. "Parallel document authoring requested" .-> P14["docs-engineering author"]
    P0 -. "Convention setup needed and requested" .-> P12["workflow-project-conventions"]
    P0 -. "Consequential multi-slice plan to review" .-> P13["docs-design-and-plan-review"]
```

Fresh review receives the design and scoped sources, not the earlier conversation. Design and review do not authorize implementation; ordinary authorized fixes can proceed directly under [Design and build](#2-design-and-build).

| Skill | Mode | Example prompt | Useful result and boundary |
|---|---|---|---|
| [workflow-teaching](skills/workflow-teaching/SKILL.md) | U | “Teach me transaction isolation using reservation conflicts; keep this lesson in chat.” | A bounded explanation and practice. Persistent learning records require an authorized teaching workspace. |
| [workflow-questionnaire](skills/workflow-questionnaire/SKILL.md) | U | “Draft questions for the workshop manager about cancellation fees; don't send them.” | A recipient-answerable questionnaire; it does not invent the manager's answers or contact them. |
| [workflow-research](skills/workflow-research/SKILL.md) | M | “Research booking-time-zone handling using primary sources; return cited findings here.” | Findings with version applicability and unknowns, not unsupported recommendations or automatic file writes. |
| [workflow-design-discovery](skills/workflow-design-discovery/SKILL.md) | M | “Grill me about simultaneous reservations, cancellations, and staff overrides.” | Decisions and unresolved trade-offs. This is our merged Matt `grill-me`/`grilling` capability; it skips settled questions. |
| [docs-domain-modeling](skills/docs-domain-modeling/SKILL.md) | M | “Resolve the meanings of hold, reservation, loan, and return; propose glossary wording.” | Definitions, relationships, and justified ADR proposals; no unauthorized document or code changes. |
| [workflow-project-conventions](skills/workflow-project-conventions/SKILL.md) | U | “Record our existing tracker, triage labels, and document locations; don't create remote labels.” | A project-specific workflow contract, preserving incumbent owners; not installation or tracker publication. |
| [docs-engineering](skills/docs-engineering/SKILL.md) | M | “Find the authoritative booking requirements and missing documentation; status only.” | Evidence-backed document context and next steps. Status does not adopt or migrate a documentation tree. |
| [workflow-project-planning](skills/workflow-project-planning/SKILL.md) | U | See the three independent requests below. | Decision map, source-grounded specification, or verifiable implementation tickets; drafting does not authorize publication or implementation. |
| [docs-design-and-plan-review](skills/docs-design-and-plan-review/SKILL.md) | M | “Review this design independently” or “Review this multi-slice plan for acceptance coverage, integration seams, and missing prerequisites.” | Read-only design or plan findings and gaps. Review does not implement or approve. |

- “Use workflow-project-planning to synthesize our settled booking discussion into a spec; draft it here without publishing.” → Observable acceptance, errors, exclusions, and evidence needs—not another interview or implementation approval.
- “Use workflow-project-planning to map unresolved decisions for multi-workshop booking; propose the map without tracker writes.” → A destination, sharp questions, unresolved fog, and a decision frontier; not premature implementation tickets.
- “Use workflow-project-planning to split the approved booking spec into complete end-to-end tickets with genuine blockers; draft only.” → An acyclic dependency graph with criterion coverage; no automatic ticket publication.

**Choose the distinction:** an interview resolves intent; research resolves external facts; a questionnaire collects another person's knowledge. Project planning's specification synthesizes settled context, its tickets slice approved executable work, and its decision map charts unresolved decisions; these branches are not sequential prerequisites.

For [parallel authoring](skills/docs-engineering/SKILL.md#author-scope), ask: “Use `docs-engineering author` to draft the applicable booking documents in parallel, reconcile shared decisions, and save the set. I delegate in-scope decisions; ask only for decisions or signoffs I must make. Assess the selected ISO requirements against available evidence.”

## 2. Design and build

**Situation:** the approved slice is “show availability and reject conflicting reservations.” Ordinary implementation stays lightweight. Documentation-first delivery is a separate opt-in or established project requirement, not a reward for having a large spec.

A plain authorized change proceeds directly with native work and observed checks. For an explicitly requested settled spec with dependency-linked work items, see [whole-spec implementation](skills/workflow-docs-first-delivery/references/implementation-brief.md#whole-spec-implementation). Documentation-first delivery applies only when selected or project-required and has its own implementation stage.

```mermaid
flowchart TD
    B0["Authorized booking change"]
    B0 -->|"Documentation-first selected or project-required"| B2["workflow-docs-first-delivery"]
    B2 -->|"Whole-boundary readiness and current authority"| B13["Implement within workflow-docs-first-delivery"]
    B13 --> B14["Observed proof and as-built reconciliation"]
    B0 -->|"Otherwise"| B12["Direct native implementation"]
    B12 -. "Settled spec with dependent work items" .-> B1["Whole-spec implementation"]
    B12 --> B8["Exercise the changed path; report observed evidence and limits"]
    B1 --> B8
    B0 -. "Module or interface design needed" .-> B3["code-architecture"]
    B3 -. "Authorized experiment for a concrete state-model question" .-> B4["code-prototyping"]
    B0 -. "Test-first requested or required" .-> B5["code-test-first-development"]
    B0 -. "Difficult failure needs diagnosis" .-> B6["code-debugging"]
    B0 -. "Unnecessary complexity needs attention" .-> B7["code-simplicity"]
    B0 -. "Wizard requested for a human-only prerequisite" .-> B9["workflow-shell-wizard-authoring"]
    B9 --> B10["Human reviews and performs authorized manual stages"]
```

| Skill | Mode | Example prompt | Useful result and boundary |
|---|---|---|---|
| [code-architecture](skills/code-architecture/SKILL.md) | M | “Compare interfaces for availability checks so booking rules do not leak across callers; propose only.” | A justified module boundary, alternatives, test surface, and migration risks—not speculative abstractions. |
| [code-prototyping](skills/code-prototyping/SKILL.md) | M | “Build a disposable, in-memory model to test whether expiring holds can oversubscribe a tool.” | A hypothesis, runnable experiment, and observed limits. It is not production code or a real database integration. |
| [code-test-first-development](skills/code-test-first-development/SKILL.md) | M | “Use test-first development for simultaneous booking conflicts at the existing service seam.” | A meaningful failing test, minimal correction, and refactor cycle—not tests of incidental internal calls. |
| [code-simplicity](skills/code-simplicity/SKILL.md) | M | “Review this booking diff for unnecessary abstractions; recommendations only.” | Consequence-backed simplifications without dropping acceptance or safety checks. One-shot review does not activate an ongoing mode. |
| [code-debugging](skills/code-debugging/SKILL.md) | M | “The reported conflict bug is established; investigate its cause and fix the authorized path.” | Discriminating evidence, causal correction, and remediation proof—not another run merely to confirm the report. |
| [workflow-docs-first-delivery](skills/workflow-docs-first-delivery/SKILL.md) | M | “Use documentation-first delivery for this approved booking boundary; reuse existing owners and prove each criterion.” | The explicitly selected baseline, reviewed plan, implementation, and reconciled evidence; explicitly selected autonomous delivery continues through readiness without routine stage handoffs. Not a universal requirement for other work. |
| [workflow-shell-wizard-authoring](skills/workflow-shell-wizard-authoring/SKILL.md) | M | “Create a reviewed Bash wizard for the operator's manual provider-dashboard setup; do not run it.” | A task-specific script with consent, interruption, and secret-handling safeguards. Not automatic credential discovery or infrastructure execution. |

For portable [autonomous documentation-first delivery](skills/workflow-docs-first-delivery/references/autonomous-delivery.md), request:

```text
Use workflow-docs-first-delivery for autonomous documentation-first delivery of this booking app. Generate the complete applicable documentation baseline and implementation plan, batch consequential choices with recommendations, and use current native approval where required. Once authorized, continue implementation, testing, in-scope fixes and document reconciliation through actual verified local ready-to-run delivery without stage-advance prompts. Do not commit, deploy or publish.
```

On omp, the [native shortcut](harnesses/omp/MAGIC-KEYWORDS.md#documentation-first-delivery-with-native-orchestration) composes this policy with the host's orchestration; no keyword is required by the portable policy. Existing deployment acceptance is not waived by this local-ready example.

## 3. Choose the UI/platform branch

**Situation:** members need a public site and booking form; staff need a task-focused calendar. Start with the actual product surface. Concept images, Stitch inputs, and UI alternatives are optional aids—not required inputs to normal frontend work.

```mermaid
flowchart TD
    U0["Requested surface or interaction"] --> U1["ui-design"]
    U0 -. "Brand direction requested" .-> U2["ui-brand-concepts"]
    U2 --> U1
    U0 -. "A Stitch input document is requested" .-> U3["ui-stitch-design-input"]
    U3 --> U4["Proposed input; no automatic external generation"]
    U0 -. "Reference image requested and tool permitted" .-> U5["ui-image-generation"]
    U5 -. "Only if implementation is separately requested" .-> U6["ui-image-to-code"]
    U0 -. "Supplied reference plus implementation request" .-> U6
    U6 --> U1
    U1 -. "Divergent alternatives explicitly requested" .-> U7["ui-design-variants"]
    U7 --> U8["Human selects a direction; production scope is separate"]
    U1 -. "Library comparison explicitly requested" .-> U9["ui-library-selection"]
    U9 --> U10["Recommendation; no automatic install"]
    U1 -. "Landing page, portfolio, or marketing redesign" .-> U11["ui-design: marketing reference"]
    U1 --> U12["Web interaction or platform issue"]
    U12 -. "Viewport, keyboard, safe-area or scroll" .-> U13["ui-mobile-web-behavior"]
    U12 -. "Direct manipulation needs design" .-> U14["ui-gesture-design"]
    U14 -. "Web motion implementation requested" .-> U15["ui-web-motion"]
    U12 -. "Existing or requested Sonner usage" .-> U16["ui-sonner-toasts"]
    U1 -. "UI edge-case inspection requested" .-> U17["ui-stress-test"]
    U13 --> U18["ui-browser-inspection"]
    U15 --> U18
    U16 --> U18
    U17 -. "Rendered checks authorized and available" .-> U18
    U0 -. "Optional React Native or Expo client" .-> U19["ui-expo-motion"]
    U0 -. "Native desktop verification" .-> U21["ui-desktop-verification"]
    U0 -. "Optional Swift client" .-> U20["code-swift-development"]
```

The image-to-code edge requires a separate implementation request; producing an image does not authorize building from it. Browser checks need an available permitted browser tool. Desktop resizing is not real-phone or native-device proof.

| Skill | Mode | Example prompt | Useful result and boundary |
|---|---|---|---|
| [ui-brand-concepts](skills/ui-brand-concepts/SKILL.md) | M | “Propose workshop brand-board directions from the supplied identity; no image generation.” | Brief-led visual proposals, not production assets, trademark clearance, or an implied image-tool call. |
| [ui-design](skills/ui-design/SKILL.md) | M | “Review the staff booking calendar for scanability and task completion; do not edit.” Or: “Refine the public landing page into a distinctive workshop marketing experience; preserve factual copy.” | Dashboard findings tied to the actual interface; review is not redesign authorization. For the landing page, selective marketing guidance or authorized changes preserve factual copy; that guidance is not for dashboards, data tables, or native UI. |
| [ui-stitch-design-input](skills/ui-stitch-design-input/SKILL.md) | M | “Draft a proposed Stitch design input from observed tokens; return it here and mark unknowns.” | A proposed, noncanonical design input. Local drafting does not require or invoke the external service. |
| [ui-image-generation](skills/ui-image-generation/SKILL.md) | M | “Generate a reference image for the mobile booking flow using these supplied labels; images only.” | Requested images, if a permitted tool is available; otherwise a precise prerequisite limit. No frontend implementation. |
| [ui-image-to-code](skills/ui-image-to-code/SKILL.md) | M | “Implement this supplied booking screenshot using our existing components and real booking actions.” | An authorized frontend implementation and checks; a screenshot does not establish hidden behavior or backend functionality. |
| [ui-design-variants](skills/ui-design-variants/SKILL.md) | U | “Build three isolated booking-calendar variants with a comparison picker; don't promote any to production.” | Meaningfully different, inspectable alternatives. Selecting and shipping a variant remains a separate scope decision. |
| [ui-library-selection](skills/ui-library-selection/SKILL.md) | U | “Compare our incumbent notifications with Sonner for booking feedback; recommend only.” | Compatibility and trade-off analysis, not installation, integration, or an automatic stack change. |
| [ui-mobile-web-behavior](skills/ui-mobile-web-behavior/SKILL.md) | M | “Diagnose the Reserve button being covered by the phone keyboard; propose a scoped mobile-web fix.” | Platform-specific evidence and a remedy, with untested device behavior disclosed. Not React Native development. |
| [ui-gesture-design](skills/ui-gesture-design/SKILL.md) | M | “Design swipe-to-reveal booking actions with cancellation, reversal, and keyboard alternatives.” | A gesture contract including accessible alternatives; implementation is not implied by a design request. |
| [ui-web-motion](skills/ui-web-motion/SKILL.md) | M | “Implement a restrained, interruptible booking-details transition with reduced-motion support.” | Purposeful motion using the actual web stack. Audit or plan requests remain proposals; Expo is a different branch. |
| [ui-sonner-toasts](skills/ui-sonner-toasts/SKILL.md) | M | “Our existing Sonner success toast appears twice; diagnose it without edits.” | Version- and lifecycle-aware findings, not installation of Sonner or a generic toast wrapper. |
| [ui-stress-test](skills/ui-stress-test/SKILL.md) | M | “Propose booking-list edge cases: long tool names, empty results, missing optional descriptions, and large lists.” | Contract-aware cases with unknown limits named. Inspection-only requests create no fixtures or harnesses. |
| [ui-browser-inspection](skills/ui-browser-inspection/SKILL.md) | M | “Inspect the booking page in an isolated browser at narrow and wide widths; report layout and console evidence.” | Observations from an actual permitted session, or an availability limit—not claims based only on source inspection. |
| [ui-desktop-verification](skills/ui-desktop-verification/SKILL.md) | M | “Verify the native reservation dialog using the project's isolated desktop runner.” | Actual native interaction and asserted output, or a precise missing-driver limit; browser previews do not prove OS behavior. |
| [ui-expo-motion](skills/ui-expo-motion/SKILL.md) | M | “Review drag/dismiss behavior in the optional Expo booking sheet, including interruption and reduced motion.” | React Native/Expo-specific proposals grounded in its actual SDK and dependencies; not web animation. |
| [code-swift-development](skills/code-swift-development/SKILL.md) | M | “Review the optional Swift client's reservation-cache race against its actual concurrency settings.” | Swift/toolchain-specific diagnosis and a safe correction proposal; not a reason to add a native client. |

## 4. Review and prepare delivery

**Situation:** the slice is ready for review, or an artifact/dependency raises a specific question. These are independent review scopes, not mandatory release gates. Intake belongs before the relevant adoption decision, not automatically after coding.

```mermaid
flowchart TD
    R0["What evidence or review is needed?"] --> R1["Supplied external bundle"]
    R1 --> R2["security-adoption-review"]
    R0 --> R3["Actual change boundary"]
    R3 --> R4["code-review"]
    R3 -. "Security-sensitive diff" .-> R5["security-diff-review"]
    R0 -. "Explicit deeper source-audit scope" .-> R6["security-audit"]
    R0 -. "Supplied artifact provenance question" .-> R7["content-provenance-audit"]
    R0 -. "Source or dependency license evidence" .-> R14["content-license-review"]
    R0 -. "Member-facing copy needs editorial review" .-> R8["writing-review-and-edit"]
    R2 --> R9["Evidence, findings and explicit limits"]
    R4 --> R9
    R5 --> R9
    R6 --> R9
    R7 --> R9
    R8 --> R9
    R14 --> R9
    R9 -. "PR material requested" .-> R10["git-prepare-pull-request"]
    R3 -. "Message draft requested" .-> R11["git-commit-message"]
    R0 -. "Publication or release state is unclear" .-> R12["git-change-status"]
    R10 --> R13["Drafts and reports; publishing requires its own authority"]
    R11 --> R13
    R12 --> R13
```

| Skill | Mode | Example prompt | Useful result and boundary |
|---|---|---|---|
| [code-review](skills/code-review/SKILL.md) | M | “Review the booking diff against the approved spec and repository standards; no edits or test execution.” | Separate correctness/standards and spec verdicts, concrete findings, and coverage limits. |
| [security-adoption-review](skills/security-adoption-review/SKILL.md) | M | “Inspect this supplied calendar-plugin source and revision for actual authority; don't fetch, install, or run it.” | A source-backed intake verdict and conditions. It neither certifies safety nor approves adoption. |
| [security-diff-review](skills/security-diff-review/SKILL.md) | M | “Review this base/head diff changing who may cancel reservations; keep the review source-only.” | Findings tied to the changed boundary and surrounding controls, not an unrequested whole-codebase audit. |
| [security-audit](skills/security-audit/SKILL.md) | M | “Perform a bounded source-only audit of staff reservation-change authorization and its entry paths.” | Deeper boundary/coverage analysis with challenged findings and unknowns; not a live penetration test or execution permission. |
| [content-provenance-audit](skills/content-provenance-audit/SKILL.md) | M | “Inspect this supplied booking-policy PDF for observable provenance evidence; preserve it.” | Method-qualified observations and uninspected layers. No AI/human authorship, originality, or legal-clearance verdict. |
| [content-software-licensing](skills/content-software-licensing/SKILL.md) | M | “Compare MIT, Apache-2.0 and GPLv3 for our booking library; after we choose, add the license files for our own code without replacing vendored notices.” | Conditional recommendation, explicit ownership/scope, contributor and license-change considerations; local setup only when authorized. No invented legal text or automatic relicensing. |
| [content-license-review](skills/content-license-review/SKILL.md) | M | “Before shipping the booking app, check copied templates and exact dependency versions for notice, source-delivery and other license obligations; report gaps without editing.” | Source/version/license evidence and activity-specific compliance checklist, including unknown grants and possible violations—not legal clearance or permission to edit. |
| [writing-review-and-edit](skills/writing-review-and-edit/SKILL.md) | M | “Review the return reminder for clarity and workshop voice; suggest targeted edits without rewriting.” | Concrete editorial suggestions preserving meaning and facts—not authorship detection or fabricated personal detail. |
| [git-change-status](skills/git-change-status/SKILL.md) | M | “Report whether these booking changes are local, pushed, merged, or released; don't fetch or mutate.” | Separate evidence-qualified states, including unknown remote/deployment status. A tag alone does not prove deployment. |
| [git-commit-message](skills/git-commit-message/SKILL.md) | M | “Suggest a subject for the staged booking-conflict fix using recent repository style.” | Commit-message text based on the applicable diff. It never stages, commits, or pushes. |
| [git-prepare-pull-request](skills/git-prepare-pull-request/SKILL.md) | M | “Draft the booking PR from the actual change and repository template; include observed checks and merge risk.” | Unpublished PR material with evidence and limits. Branch creation, commits, pushes, and remote PR actions are not implied. |

For **authorized remote GitHub operations**, use the available GitHub MCP capabilities first. Drafting PR text or recommending a label is not publication authorization. Local Git inspection remains a different operation; do not infer fresh remote state from stale local refs.

## 5. Pause, learn, and maintain

**Situation:** the team pauses, a successor reads the handoff, or later evidence suggests a small improvement. Reading context, resuming execution, and changing guidance are distinct requests.

```mermaid
flowchart TD
    M0["Explicit pause or export request"] --> M1["workflow-handoff-export"]
    M1 --> M2["A proposed or safely written snapshot"]
    M2 --> M3["workflow-handoff-read"]
    M3 --> M4["Context only; no automatic continuation"]
    M5["Completed work and actual evidence"] --> M6["workflow-retrospective"]
    M6 --> M7["Improvement recommendation"]
    M7 -. "Guidance change specifically authorized" .-> M8["agent-guidance"]
    M9["A managed upstream may have changed"] --> M10["workflow-upstream-review"]
    M10 --> M11["Comparison and bounded recommendation; no automatic adoption"]
    M12["Issue or PR supplied for evaluation"] --> M13["git-issue-pr-triage"]
    M13 --> M14["Classification and next-action recommendation"]
```

| Skill | Mode | Example prompt | Useful result and boundary |
|---|---|---|---|
| [workflow-handoff-export](skills/workflow-handoff-export/SKILL.md) | M | “Pause and export a portable handoff to the next unused snapshot path; omit credentials.” | A non-overwriting snapshot with actual progress, evidence, remaining work, and authorization limits; a proposal only under read-only permissions. |
| [workflow-handoff-read](skills/workflow-handoff-read/SKILL.md) | M | “Read the selected handoff and summarize it; don't inspect its cited files or continue the tasks.” | Snapshot-attributed context only. It is deliberately not a resume/implementation workflow. |
| [workflow-retrospective](skills/workflow-retrospective/SKILL.md) | M | “Retrospect on the completed booking slice using its real review and check results; recommend only.” | Evidence-backed lessons and small owner-specific improvements. One incident is not a proven recurring pattern. |
| [workflow-upstream-review](skills/workflow-upstream-review/SKILL.md) | M | “Compare relevant upstream changes for this evidenced managed integration with our local baseline; recommendations only.” | A scoped adopt/investigate/no-action/blocked recommendation with provenance limits; no installation or automatic adoption. |
| [agent-guidance](skills/agent-guidance/SKILL.md) | M | “Revise our existing booking-review guidance to clarify the observed permission confusion; preserve its source notices.” | A scoped, native-compatible guidance change with one owner. Source review does not prove future agent behavior. |
| [git-issue-pr-triage](skills/git-issue-pr-triage/SKILL.md) | M | “Triage this supplied double-booking issue; recommend a category and state without posting or labeling.” | Evidence versus claims, missing facts, duplicate candidates, and a next action. Remote mutations require a specific request. |

## Small combinations to start with

Pick the smallest matching path, not every row:

- **“Grill me before I build.”** Start with the interview in section 1; add domain modeling only when terms or relationships need work.
- **“Fix this established booking bug.”** Diagnose the cause, implement the authorized fix, and exercise its changed path; request test-first work only if that is the intended method.
- **“Improve the staff dashboard.”** Use general UI guidance and browser evidence; choose mobile, motion, toast, or stress branches only for the actual issue. Marketing Taste guidance is not the dashboard workflow.
- **“Prepare a release.”** Review the actual change and draft the requested Git material. Commit, push, release, and deployment are separate authorized actions—not skills inferred from a draft.
- **“Pause and transfer.”** Export a snapshot, then read it as context in the next session. Give a separate current instruction if you want execution to resume.

This guide demonstrates a use case for every current skill. It does not report that the hypothetical product exists, that the workflows were executed, or that all integrations are available. For exact scope, invocation metadata, source records, and notices, follow each skill link and the [README](README.md).
