---
name: ui-gesture-design
description: "[Emil Kowalski] Design or review gesture-driven web UI, spring motion, drag/swipe/sheets, reduced motion, translucent materials, or Apple-style interface foundations; also use for apple-design."
---

Modified adaptation; routing, task boundaries, spring/API distinctions, gesture lifecycle, accessibility, and source attribution updated locally. See [SOURCES.md](SOURCES.md)
and the complete [MIT notice](LICENSE.emil).

# Apple Design

## Start with the task

Identify the requested interaction, product conventions, target inputs/platforms, and whether the user wants review, proposals, or implementation. Reviews/proposals remain read-only. Build a prototype, change dependencies, or implement only within the current authorization; a bare invocation asks what needs attention rather than delivering a canned greeting.

Use this skill as a gesture-interaction and optional Apple-influenced design lens, not a mandatory visual system. When constructing web motion, read [web motion guidance](../ui-web-motion/SKILL.md) for the matching implementation procedure. When the problem concerns mobile browser touch, scrolling, keyboard, or viewport behavior, read [mobile web guidance](../ui-mobile-web-behavior/SKILL.md). Preserve compatible existing components, libraries, tokens, and semantics.

The retained ideas draw on [Designing Fluid Interfaces, WWDC18](https://developer.apple.com/videos/play/wwdc2018/803/) and the other primary references in [SOURCES.md](SOURCES.md). The reference prose is a local web interpretation, not verbatim Apple quotations, current Apple product defaults, or a guarantee that browser APIs reproduce native behavior.

Aim for immediate feedback, current-state interruption, deliberate velocity/snap behavior, and useful accessible alternatives. Springs can help, but only the chosen API's actual configuration and tested behavior establish position/velocity continuity.

## The Core Idea

Local summary: coherent feedback, spatial relationships, and predictable control can make direct manipulation easier to understand. Physical metaphors are tools, not requirements to add motion.

Use safety/predictability, understanding, achievement, and joy as design considerations rather than claiming that every reference rule follows universally from one platform.

## References

- For drag or animation lifecycle, feedback or reduced motion, read [gesture behavior](references/gesture-behavior.md).
- For requested Apple-style materials, typography or foundations, read [Apple-style foundations](references/apple-style.md).

## 17. Process

- In a review/proposal, inspect and report without writing prototypes or changing dependencies. An authorized implementation may use an interactive prototype only when it serves the requested scope.
- Design the interaction and visuals together while preserving the actual component's semantics and product conventions.
- For authorized implementation, exercise the changed browser surface with available Playwright MCP tools: normal/reduced motion, open/closed states, interruption/reversal, keyboard/focus, pointer cancellation, and relevant viewport sizes. Use real devices/user studies only when available and appropriate; report each unverified layer rather than claiming it ran.
- Report the supported finding/proposal or actual changes, observed checks, and remaining limits in the user's requested format. Source inspection and a synthetic fixture are not consuming-agent, production feel, or real-device proof.

