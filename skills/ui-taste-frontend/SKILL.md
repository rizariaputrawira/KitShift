---
name: ui-taste-frontend
description: "[Taste Skill] Use selectively for landing pages, portfolios, and marketing redesigns needing distinctive, brief-led frontend design; not dashboards or native app UI."
---

# tasteskill: Anti-Slop Frontend Skill

> Landing pages, portfolios, and redesigns. Not dashboards, not data tables, not multi-step product UI.
> Every rule below is **contextual**. None of it fires automatically. First read the brief, then pull only what fits.

Modified adaptation of the expanded Taste Skill; exact baseline comparison, local changes, and remaining provenance limits are recorded in [SOURCES.md](SOURCES.md). Full MIT notices for the [expanded source](LICENSE.leonxlnx) and the [retained shorter-source comparison](LICENSE.taste) accompany this third-party guidance; it is not upstream policy.

## Scope and authority

Use this as a selective design reference within the current request. For general UI workflow and authority, follow [UI design guidance](../ui-design/SKILL.md); for relevant motion details use [web motion guidance](../ui-web-motion/SKILL.md), and mobile viewport/browser behavior uses [mobile web guidance](../ui-mobile-web/SKILL.md). A source review of this skill does not execute those workflows.

Preserve the actual framework, design system, dependencies, supplied content and working behavior. The brief, accessibility, project constraints and authorized scope outrank every aesthetic heuristic below. Read-only reviews remain read-only. Loading this skill does not authorize installing packages, initializing a project, generating images, contacting external services, persisting design records or changing native runtime/model/approval settings.

Use the available host interfaces. Ask only for materially unresolved choices, batch independent questions and honor the requested output format. No task needs a ceremonial design declaration, numeric dial report or style checklist to proceed.

---

## 0. BRIEF INFERENCE (Read the Room Before Anything Else)

Before touching code or choosing design heuristics, establish what the user wants from the actual brief, existing interface and supplied evidence. Do not infer permission for a redesign or content rewrite from an aesthetic description alone.

### 0.A Read these signals first
1. **Page kind** - landing (SaaS / consumer / agency / event), portfolio (dev / designer / creative studio), redesign (preserve vs overhaul), editorial / blog.
2. **Vibe words** the user used - "minimalist", "calm", "Linear-style", "Awwwards", "brutalist", "premium consumer", "Apple-y", "playful", "serious B2B", "editorial", "agency-y", "glassy", "dark tech".
3. **Reference signals** - URLs they linked, screenshots they pasted, products they named, brands they're competing with.
4. **Audience** - B2B procurement panel vs. design-conscious consumer vs. recruiter scanning a portfolio. The audience picks the aesthetic, not your taste.
5. **Brand assets that already exist** - logo, color, type, photography. For redesigns, these are starting material, not optional input (see [redesign](references/redesign.md)).
6. **Quiet constraints** - accessibility-first audiences, public-sector, regulated industries, trust-first commerce, kids' products. These constraints OVERRIDE aesthetic preference.

### 0.B State the design interpretation when useful
If direction needs explanation, briefly state the page kind, audience, visual language and existing foundation. Follow the user's requested format; this is not a required prefix, extra approval round or reason to delay an otherwise clear task.

Example reads:
- *"Reading this as: B2B SaaS landing for technical buyers, with a Linear-style minimalist language, leaning toward Tailwind utilities + Geist + restrained motion."*
- *"Reading this as: solo designer portfolio for hiring managers, with an editorial / kinetic-type language, leaning toward native CSS + scroll-driven animation + custom typography."*
- *"Reading this as: redesign of a public-sector service site, with a trust-first language, leaning toward GOV.UK Frontend or USWDS."*

### 0.C Resolve material ambiguity
Use the native question interface only when competing interpretations materially affect the result, scope or consequences. Batch independent choices; sequence dependent ones. Reuse settled answers and choose routine details from the brief rather than forcing an arbitrary single-question limit.

If context supports a clear interpretation, proceed within authority without a redundant question.

### 0.D Anti-Default Discipline
Question unchosen category defaults such as repeated equal feature cards, unmotivated glow/glass effects or interchangeable hero templates. These are design heuristics, not authorship indicators or reasons to override a pinned brand, palette, composition or existing system.

---

## 12. AVAILABLE REFERENCE MATERIAL

- For visual direction, design systems or dial vocabulary, read [design direction](references/design-direction.md).
- For implementation, themes or in-depth critique, read [frontend craft](references/frontend-craft.md).
- For a pattern lookup, read [pattern vocabulary](references/pattern-vocabulary.md).
- For refinement or an authorized overhaul, read [redesign](references/redesign.md).
- For package or documentation lookup, read [design system lookup](references/design-system-lookup.md).
- For requested web glass, read [web material approximation](references/web-material-approximation.md); it is not official Apple CSS.

This package does not bundle a block/component library. Do not claim unavailable components exist, create a catalog to fill that gap, or promise future implementations as part of the current deliverable.

## 13. OUT OF SCOPE

This skill is not the workflow owner for dashboards/dense product UI, data tables, multi-step forms, code editors, native mobile or realtime collaboration.

Use the actual applicable UI/platform owner and incumbent stack for those tasks. Mention the mismatch only when useful; do not prescribe a new table/editor/component dependency merely to route the request. Apply this skill's selective guidance only to relevant marketing/portfolio surfaces.

## 14. FINAL VERIFICATION

Check what the requested change actually needs. Read-only critique returns findings and limits; an implementation request also requires proportionate functional and rendered evidence.

- **Authority and preservation:** the real stack, design system, supplied content, identifiers and out-of-scope behavior are preserved; any new dependency, asset generation or service use was within authority.
- **Product truth:** quotations, claims, logos, customer relationships and metrics have actual evidence; authorized synthetic material is visibly distinguished where necessary.
- **Rendered layout:** inspect actual content, wrapping/clipping, navigation, responsive behavior and applicable themes at relevant viewports.
- **Interaction/accessibility:** exercise changed controls and applicable loading/error/empty/focus states, keyboard/input paths, contrast and reduced-motion behavior.
- **Technical behavior:** verify relevant APIs, lifecycle cleanup and performance in the actual stack; treat example sketches as references, not proof.
- **Evidence:** distinguish measured results, stated targets, unrun checks, missing assets and unavailable methods. A plausible Core Web Vitals value or a ticked style quota is not observed verification.

Correct material failures within scope and verify the changed path. If a prerequisite prevents completion, state the exact remaining requirement and what evidence is missing; finish independent authorized work without hiding gaps or claiming the entire deliverable done. Do not add a fixed style/dial report when the user requested another format.

