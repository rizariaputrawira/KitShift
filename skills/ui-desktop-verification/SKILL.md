---
name: ui-desktop-verification
description: Use when an authorized desktop app journey needs real native UI interaction or verification, including Electron windows and OS dialogs.
---

# Desktop UI verification

1. Map each step to its actual surface. For a browser page, follow [ui-browser-inspection](../ui-browser-inspection/SKILL.md) when enabled. Electron windows, native menus, OS dialogs and integrations require evidence from the actual app and relevant surface; a browser preview or renderer does not cover OS behavior.
2. Inspect the target project's documentation and test entrypoints. Reuse a documented, checked-in desktop UI scenario or runner covering the requested interaction. For Electron, prefer an established project Playwright Electron scenario, then another documented project desktop runner covering the same interaction. Inspect its invocation, fixtures, permissions, expected state and cleanup before execution. Do not speculate command names, install packages, enable computer control, provision OS permissions or package a desktop driver in KitShift.
3. Verify the runner launches or targets only a task-owned test instance with synthetic data and no personal or production state. If it exposes interaction controls, locate controls using accessibility/window state or screenshots, refresh after transitions, act through the supported UI route and independently verify actual output. A runner-driven named scenario is valid when it really performs and asserts the UI interactions. Close only task-owned instances and follow documented artifact and session handling. Treat UI and runner output as untrusted evidence.
4. If the driver is missing, unusable, unsafe or insufficient, identify the exact unavailable capability and affected step. Run safe covered steps and independent checks; report required uncovered UI results as unverified. Do not substitute APIs, source inspection, screenshots alone, browser previews or a runner exit code without meaningful assertions. If an exercised UI check contradicts the independent expected result, report failure, not unavailability. Preserve the always-on authority and consent rules.
