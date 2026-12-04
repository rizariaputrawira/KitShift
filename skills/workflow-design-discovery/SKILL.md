---
name: workflow-design-discovery
description: "[Matt+Superpowers] Use before unresolved creative or behavioral design work, explicit decision stress-tests, or when the user asks to be grilled. Also use to design consequential behavior with a fresh review."
---

# Brainstorming

Turn uncertainty into an evidence-backed design whose scope the user can recognize and approve. An existing approved design is context, not a reason to repeat the interview. Skill text grants no tools, runtime keywords, reasoning mode or permission.

## Establish intent and evidence

1. Select a provisional path: **spike**, **bounded**, or **architectural**. Bounded requires an existing affected flow that can actually be inspected. Choose the least elaborate path sufficient for the evidenced risk and uncertainty; change paths only when inspection reveals a concrete need. Briefly state the selected path and its reason.
2. Read the current request, relevant project guidance and existing requirement/design owners. Trace the affected flow and real callers. Discover repo/tool-provided facts rather than asking the user. Use source navigation and, for an existing UI, available read-only DOM/screenshot evidence when it resolves a real visual choice. Missing material context blocks dependent decisions, not unrelated safe inspection.
3. Write back the intended outcome, audience/use, constraints and observable success in a short note. Distinguish supplied facts from assumptions; invite correction. Ask only for consequential missing intent. Do not re-interview facts the request already supplies.
4. Carry that understanding into every proposed choice. Use the current host question interface for material user decisions. A small batch of related, independent questions is appropriate when each has settled prerequisites; keep dependent questions sequential and omit already settled or discoverable facts. An explicit **stress-test/grill** loads [ready-frontier rounds](references/stress-test.md) for dependency-aware questions. For consequential domain terminology, relationships or durable domain decisions on that branch, consult [docs-domain-modeling](../docs-domain-modeling/SKILL.md) and reuse its canonical records rather than beginning a second interview.

## Design and review

Select this branch for consequential behavioral design when the user leaves the approach open, or explicitly requests design and fresh review. A plain fix or implementation request does not select it.

1. **Explore:** Apply the intent and evidence steps above, inspect relevant callers, retain known decisions and constraints, and settle material trade-offs with the user. Use an existing design when supplied; do not repeat settled discovery. If the user requested only a draft or discussion, stop at that boundary.
2. **Draft once:** Compose one reviewable design covering the problem and outcome, sources and constraints, chosen design and affected contracts, observable acceptance including failure and recovery, proof plan, and open decisions. When enabled, use the passive [proportionate content contract](../workflow-project-planning/references/content-contract.md); this does not invoke its explicit-only drafting workflow. Reuse a supplied canonical design or requirements owner only when writing it is authorized; otherwise prefer a permitted native artifact readable by author and reviewer, or pass the exact bounded inline draft. Do not create a documentation baseline, fixed location or tracker item, or write production source for this branch. If neither route fits the native assignment, report that review cannot be supplied.
3. **Get one fresh review:** When enabled, use [Fresh design review](../docs-design-and-plan-review/SKILL.md#fresh-design-review): one design, one reviewer, no earlier conversation. Fix clear in-scope issues supported by evidence, disposition findings once, and ask the user only for retained material decisions. If the draft changes materially, distinguish feedback on the prior draft from review of the current material; do not run automatic review rounds.
4. **Return a build decision:** Show the draft or locator, concise actionable findings and dispositions (or why fresh review did not run), and open decisions. A design or review request does not authorize implementation. The user decides whether to build through the existing native approval path, not a new stage. If fresh review is unavailable, preserve the useful draft and say it is unreviewed; the human may explicitly proceed without independent review. Never label same-thread review fresh.

## Approval boundary

The user's direct request supplies authority for necessary work and clearly stated outcomes. Do not seek another approval for requested scope or decisions already made, and after host planning-mode approval do not add a second design-approval ritual. If the request leaves a materially consequential creative/behavioral choice unresolved, use this skill to present the choice and wait for the user's decision before dependent work. Until then, continue safe inspection and independent work; do not commit to the unresolved direction. Documentation writes and external side effects are permitted only when requested or otherwise within existing authority. A host read-only planning mode returns proposed content through an allowed channel and never writes checkout files. A skill is not a second approval engine: use the current host proposal/approval mechanism where it owns the decision.

### Spike

Present a feasibility question and a two- or three-sentence safe probe, including permitted effects and evidence. A directly requested, harmless in-scope inspection may proceed without a confirmation step; pause only for an unrequested external side effect or unresolved material decision. Report the result, uncertainty and recommendation; label any disposable artifacts accurately. Exploration does not permit retaining, shipping or expanding work beyond the request.

### Bounded

Trace the existing path and answer discoverable facts first. Present a compact in-chat design when an unresolved material choice needs the user's decision: outcome/non-goals, behavior and affected boundaries, errors/compatibility, and observable verification. Direct user direction that settles the path and scope authorizes implementation; do not stop for a redundant approval. No new spec or plan file is required solely by this classification. After a material choice is resolved, use the host's ordinary development workflow; test-first applies only when requested.

### Architectural

Map load-bearing choices, ownership and prerequisite decisions. Offer two or three genuinely viable approaches with trade-offs and a recommendation. Present reviewable sections covering system boundary, interfaces, data/control flow, errors/security/migration where applicable, and acceptance/evidence. If oversized, agree independently deliverable subprojects without silently discarding requested acceptance.

Reuse the existing canonical spec/requirement/design owner. In an adopted project resolve the information's actual canonical ID and exact path through [docs-engineering locations](../docs-engineering/references/locations.md) and the manifest; do not create an independent dated-spec tree. Before adoption preserve existing locations and use an authorized project convention only when a separate owner is necessary, without implicit setup. A direct request or host planning-mode approval authorizes only its stated path, scope and settled choices, not a materially different direction. Write agreed design content within requested scope without another approval ritual; seek a decision only for unresolved material choices or changed scope/consequences before dependent work. Host planning modes carry proposal stages without duplicate written-document approval.

When the user explicitly selects documentation-first delivery or the project requires it, load enabled, available [workflow-docs-first-delivery](../workflow-docs-first-delivery/SKILL.md) for the authorized transition. Otherwise use proportionate host planning and delivery; substantial scope alone does not impose a documentation baseline. Do not load implementation procedures before their boundary is authorized.

## Finish

Restate the selected scope, acceptance, unresolved assumptions and authorized next stage. Completion is a reported spike result or a reviewable design with the actual approval status—not merely presenting options. Changed material requirements or scope require host reapproval. No automatic commits, mandatory delegation, visual-companion service or keyword-trigger assertions are part of this procedure.
