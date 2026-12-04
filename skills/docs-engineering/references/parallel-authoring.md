# Parallel SDLC document authoring

Use the expressly selected `author [scope]` action to prepare the applicable information set, not a catalog dump. This is ordinary-language guidance, not a CLI, setup, delivery baseline or permission to override the host. Authoring does not authorize application code, setup or deployment; [workflow delivery](../../workflow-docs-first-delivery/references/documentation-baseline.md#before-code-readiness) owns its independent, opt-in pre-code readiness gate.

## Select the applicable set

Inspect the authorized product/release boundary, implementation and available evidence, existing owners, indexes and manifest, types/platforms, risk, lifecycle stage and actual obligations. Apply [selection order](profiles.md#selection-order), [dependency rules](sequence.md#dependency-rules), and relevant catalog entries and their section checklists. Consider product purpose/scope, requirements/acceptance/quality, architecture/design/native interfaces, security/privacy, verification/trace, release/deployment, operations/recovery and user/support information as applicable. Select necessary information, not every catalog entry.

Keep a review-only list: `Information | Owner path/anchor | Create/extend/reuse | Due now/later/not applicable | Prerequisites/gap and reason`. Distinguish absent-but-needed information from coverage already present, including a README section. Use `create` and [one-path resolver](locations.md#one-path-resolver) for canonical owners. Before adoption preserve incumbents and use documented project locations or propose exact catalog defaults for owner agreement; an express delegation of these choices permits an evidence-backed choice. Do not implicitly set up a manifest or alternate tree. After adoption use the existing manifest/resolver and reconcile affected navigator and trace. Do not replace conflicting, unreadable or out-of-authority sources; report the item and blocker and continue independent work. If the set is empty, report sufficient coverage or exact blockers without generating files.

## Decide and draft together

Draft all ready substantive sections across the set concurrently from shared facts; do not wait for a brief or other file to be written or accepted when consumers have sufficient information. Use native parallel execution only when available and useful, with disjoint drafts and one integration owner for shared decisions, owners and indexes; otherwise draft together directly. The information list is neither a dispatcher nor a persisted queue.

For unresolved consequential choices use the enabled [workflow brainstorming](../../workflow-design-discovery/SKILL.md) and its [ready-frontier interview](../../workflow-design-discovery/references/stress-test.md#build-the-decision-tree). State fixed scope and constraints and ask each shared decision once per ready frontier, naming affected documents. If that owner is disabled or inaccessible, report the limit, draft grounded independent content and hold commitments requiring the unavailable interview; never load a disabled reference. Missing material facts hold only dependent sections: name the input and affected consumers in the proposal. Never create empty canonical shells or invent architecture, implementation, test results, approvals, releases, incidents or operational evidence. Plans can precede observation; as-built claims and results cannot.

An express delegation of decisions and saving supports a full autonomous run through the same `author [scope]` action: make evidence-backed choices within delegated scope, record the basis, and proceed through selection, drafting, reconciliation, assessment, review, authorized save and verification without stage-advance prompts. Ask only for retained/material decisions outside delegation, required signoffs, unresolvable conflicts or material authority gaps; batch ready questions, continue independent work and resume without another stage prompt. An unknown fact is not a delegated decision. If writes are unauthorized or review before save is requested, use the review-only boundary below.

Assess selected ISO obligations using the existing [standards mapping record](standards.md#standards-mapping-record), preserving its access and evidence limits. A complete set or approved document is not implementation conformance or certification.

## Reconcile each shared change

Direct the change to its canonical owner and durable ID/anchor. Keep one normative statement, while updating necessary role-specific wording, examples, acceptance thresholds, interface projections, design allocations, tests, runbooks, help and mappings. Link instead of repeating when no audience-specific content is needed.

Inspect forward and reverse links under [coverage and evidence decisions](traceability.md#coverage-and-evidence-decisions), manifest `depends-on`/`related` where present, and linked owners. Search scoped documentation, contracts and tests for the stable ID, anchor, terms and old values to find unlinked consumers. Follow transitive impact to closure: for every candidate show its exact update proposal, unchanged disposition with reason, or blocked path and prerequisite. Preserve unaffected files and historical evidence; reassess current evidence and ISO mappings whose basis changed without rewriting old results or modifying runnable tests or application code under authoring authority. Repeat this impact review for later revisions. A conflicting accessible owner or inaccessible required consumer blocks release of the affected shared change, not independent drafting.


## Version accepted commitments

A document's public contract is its accepted commitments that readers or downstream documents may rely on, such as scope, requirements, interfaces, obligations or normative instructions. Use the project's established semantic document revision location if present. Otherwise put one visible `Version: vMAJOR.MINOR.PATCH` line below the Markdown owner's title; for a section owner put it below that section heading and scope it to that section.

Preserve native or externally owned formats: use a project-designated artifact revision field or existing owner/revision record. In an adopted project with neither, record the document version beside its path in the existing `docs/README.md` navigator entry, not the machine manifest. Never change a manifest schema version or a native format/protocol version to record a document revision. If no permitted location exists, or the existing version is conflicting, invalid or non-SemVer, ask the owner to resolve the location or baseline before release. Do not invent history, silently convert a version or create a competing version index.

Show the proposed version and reason with the wording being accepted. The first accepted managed edition without a stable revision baseline is `v1.0.0`; this does not imply no prior text existed. Draft iterations are unversioned; no-ops do not bump the accepted version. For a later accepted diff apply its highest impact:

- `PATCH`: backward-compatible fixes, such as a typo, broken link or correction preserving the accepted contract.
- `MINOR`: backward-compatible additions or deprecation; reset patch to zero.
- `MAJOR`: incompatible change or removal; reset minor and patch to zero. Report the reason and affected consumers and reassess dependent documents rather than assuming they remain current.

Keep one stable path; never manufacture older copies or claim nonexistent Git history.

## Review and save the reconciled set

Review exact drafts/diffs, affected paths/anchors, proposed versions and reasons, corroborating links, later/omitted/blocked work and ISO dispositions together. An expressly delegated unattended save permits documented delegation and matching self-review for in-scope decisions and saving; do not demand per-document or final approval unless a project/host rule requires it. Do not fabricate an owner signature, runtime proof or conformance. For owner review show the same set, iterate on feedback and save only current accepted wording; keep unaccepted text in conversation or native proposal space. Plan Mode/read-only always returns proposals without canonical writes.

Before the first write, preflight owner contents, revision baselines, affecting prerequisites, paths and write rights for the whole affected set. On drift rebase and repeat review; seek acceptance of material differences unless already delegated. If blocked, do not partially release the affected set; independent authorized changes may finish if they neither consume nor contradict it. If saving or reconciliation fails after writing starts, stop that set and report exactly what changed and what remains; resume from inspected state without implying transactional rollback or completeness.

Verify saved owner content and markers and affected links, navigator/index, trace and standards mapping. Report saved paths/versions, assumptions, omissions, blocked or pending evidence and scoped conformance limits. Acceptance does not authorize implementation, installation, commits, tags, pushes or publication.
