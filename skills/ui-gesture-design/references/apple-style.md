# Apple-style materials, typography and foundations

## 12. Materials & depth — translucency conveys hierarchy

When the brief calls for Apple-influenced materials, a supported `backdrop-filter` treatment is one option. Keep suitable opaque surfaces and existing product tokens; do not automatically redesign navigation, sheets, borders, or depth.

- Choose material weight, opacity, border, shadow, and layering from actual hierarchy and contrast over representative backgrounds. Nested translucency is not categorically forbidden, but needs verification.
- Use scrims and background treatment according to modal versus parallel interaction semantics. Preserve focus, dismissal, and readable background/foreground state.
- Test text/icon contrast, theme changes, zoom, and supported contrast/transparency preferences. Heavier text or letter spacing is not a substitute for sufficient contrast.
- Prefer an appropriate existing divider/edge treatment; blur masks and animated blur are optional effects with rendering and reduced-motion costs, not required improvements.

The token names below represent roles to map to the existing theme, not a new global token system. Use an opaque foreground/background by default; opt into translucent styling only when requested and supported:

```css
.toolbar {
  color: var(--toolbar-fg);
  background: var(--toolbar-bg);
  border-top: 1px solid var(--toolbar-border);
}

@supports (backdrop-filter: blur(1px)) {
  .toolbar[data-translucent] {
    background: var(--toolbar-translucent-bg);
    backdrop-filter: blur(20px) saturate(180%);
  }
}
```

## 15. Typography — optical sizing, tracking, leading

For an explicitly Apple-influenced typography task, [The details of UI typography, WWDC20](https://developer.apple.com/videos/play/wwdc2020/10175/) provides platform context. The web interpretation must still fit the product, font, language/script, and user's settings:

- Reuse appropriate font and type tokens; system fonts are an option, not a compulsory replacement for an existing face.
- Choose tracking and leading from the actual font, size, script, and content. Negative display tracking and tight line height are not universal improvements.
- Build hierarchy from compatible weight, size, and leading while checking wrapping and contrast.
- Support browser zoom/text enlargement and reflow; web relative units do not automatically reproduce native Dynamic Type.

This display treatment is illustrative, not a root font reset or a required type scale:

```css
.display {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.05;        /* tight leading for large text */
  letter-spacing: -0.02em;  /* negative tracking as it grows */
  font-optical-sizing: auto;
}
```

## 16. Design foundations — the eight principles

For an Apple-influenced design brief, these retained summaries correspond to the eight chapters in [Principles of great design, WWDC26](https://developer.apple.com/videos/play/wwdc2026/250/). They are design considerations, not universal web implementation rules or a reason to override the product:

1. **Purpose.** Make with intention; decide what *not* to build. Every feature asks for the user's time, attention, and trust — spend that budget only where it pays off.
2. **Agency.** Keep people in control: offer choices, don't force a single path. Back it with forgiveness — easy undo for slips, a confirmation dialog only for genuinely destructive, irreversible actions (use sparingly; overusing it trains people to click through).
3. **Responsibility.** Act in the user's interest. Privacy: ask at the right moment, only for what's needed, transparently. Safety: anticipate misuse and harm — especially with AI (an allergy-aware recipe app must not suggest a harmful ingredient). Add previews, confirmations, disclaimers; cut a feature whose risk outweighs its value.
4. **Familiarity.** Build on what people already know. Use metaphors that are neither too literal nor too abstract (a trash can means delete), and honor their physics. Be consistent: things that look the same must behave the same and live in the same place (close is always top-left on macOS) so people can predict what happens next. Only break a familiar pattern if you can prove it's better — then test it, don't assume.
5. **Flexibility.** Design for different contexts, devices, and the full range of abilities. Adapt to the platform (iPhone = quick touch; desktop = deep workflows with precise pointer control) and to the situation. Design inclusively (age, language, expertise, accessibility). When no single layout fits everyone, let people personalize — rearrange controls, hide what they don't use.
6. **Simplicity — not minimalism.** Strip the unnecessary so the core purpose shines; burying everything in one place looks minimal but isn't simple. Be concise (plain language, no jargon, fewer steps) and clear (use hierarchy — order, spacing, contrast — so the most important thing is the most obvious). Every element earns its place; sometimes *adding* context simplifies (a video scrubber that shows time remaining). Show the common path first, advanced options one level deeper.
7. **Craft.** Uncompromising attention to detail builds trust. Beautiful typography, colors that adapt to light/dark, clear iconography, and responsive animations that give immediate, natural feedback. Nothing is random — every spacing, timing, and alignment value is a deliberate choice you can defend. Jittery scroll, misaligned icons, and layouts that break on rotation read as carelessness. Craft needs iteration and longevity — keep evolving the design as features and hardware change.
8. **Delight.** The result of getting the other seven right, not confetti tacked on top. Decide the emotion you want people to feel (calm, confident, excited) and reinforce it in every decision.

Conditional tactics that can serve those principles:

- **Feedback:** communicate meaningful status, completion, warning, and errors through accessible state and announcements appropriate to the task.
- **Wayfinding:** make location, available actions, and dismissal understandable; do not trap focus or navigation.
- **Grouping and labels:** keep controls near what they affect, but do not infer that needing an accessible label means the design is weak. Preserve explicit labels.
- **Naming:** choose specific understandable labels for the actual content; established labels such as “Home” are not inherently wrong.

## Quick Reference

| Need | Technique | Concrete value |
| --- | --- | --- |
| Translucent chrome | Optional supported treatment | Theme/contrast-safe opaque fallback |
| Typography | Actual font/script/product tokens | Verify zoom, wrapping, and reflow |
