---
name: workflow-project-planning
description: "[Matt Pocock] Explicitly request a decision map, a specification from settled context, or end-to-end tickets for approved scope."
disable-model-invocation: true
---

# Project planning

Load only when the user explicitly requests one of these outcomes or names this skill; ordinary planning does not require it. Select by requested artifact, not a required branch argument. If no outcome is identifiable, offer the three outputs and ask which is needed before loading a branch.

- **Decision map:** For mapping or advancing unresolved decisions toward a named destination, read [decision map](references/decision-map.md).
- **Specification:** For synthesizing settled discussion and source evidence, read [specification](references/specification.md).
- **Implementation tickets:** For slicing approved scope into verifiable end-to-end tickets with true blockers, read [implementation tickets](references/implementation-tickets.md).

Load only requested branches. For multiple outputs, follow the user's stated order where prerequisites allow; otherwise order dependent outputs decision map → specification → tickets. Use a supplied artifact when it satisfies a prerequisite. If a material prerequisite is absent, identify it and stop that branch rather than silently starting another or assuming approval; continue independent requested branches. A newly drafted specification is not approved scope for tickets.

Draft without mutation; persist, publish, claim or close only where the branch and explicit authorization permit. Planning does not start implementation. A separately requested and authorized implementation can follow the decision-map handoff. This skill does not replace native plan mode or select documentation-first delivery.

See [sources and adaptations](SOURCES.md) and the [upstream notice](LICENSE.matt).
