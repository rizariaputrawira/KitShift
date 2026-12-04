# Gesture behavior

## 1. Response — kill latency

Responsiveness supports directness; inspect the actual input path rather than assuming a particular latency cause.

- Show immediate press feedback, but commit ordinary button/link actions through successful semantic activation (`click`), preserving keyboard and assistive-technology behavior. `pointerup` alone does not establish an uncancelled activation.
- Inspect unnecessary timers, waits, and debounce behavior only where they affect the task. Tap delay varies by browser/configuration; do not report a historical 300ms delay as an observed problem.
- **Feedback must be continuous *during* the interaction, not just at the end.** For a drag, slider, or drawer, update the UI 1:1 with the pointer the whole way through — never animate only when the gesture completes.

```css
/* Optional press feedback; preserve the component's existing feedback and focus. */
.button:active { background: var(--button-pressed-bg); }
```

## 2. Direct manipulation — 1:1 tracking

Direct manipulation should preserve the relationship between the contact point and the component's current presentation value, rather than snapping its center to the pointer.

Use the existing gesture primitive when it meets the requirements. For a custom Pointer Events integration, implement the full lifecycle:

1. Accept the intended primary pointer/button and keep one active `pointerId`; ignore unrelated pointers. Preserve native control activation and coordinate nested scrolling/recognizers.
2. On a valid start, stop only the component's superseded motion and capture its current presentation position plus the pointer's start position. Apply a task-appropriate intent threshold rather than moving a component on every incidental touch.
3. Capture the active pointer where needed and process only its moves. Track the presentation offset from the grab point and a short recent position/timestamp history using one clock; do not compute flick velocity from the whole gesture.
4. On an uncancelled active `pointerup`, include the release sample, use positive elapsed intervals for velocity, and choose the component's bounded release policy. Clear active state before intentionally releasing capture so the resulting capture-loss event cannot cancel a completed release.
5. On `pointercancel`, unexpected `lostpointercapture`, or disabling/removing the component, clear ownership and transient feedback without committing the action. Stop owned animation/frame callbacks and remove listeners on disposal.
6. Preserve browser scrolling and pinch zoom through the effective `touch-action` of the surface and ancestors. Provide a keyboard/semantic non-drag alternative, such as a close button or increment/decrement control, with appropriate focus behavior.

This CSS is an axis-policy example for a custom vertical drag handle, not a complete gesture controller:

```css
.vertical-drag-handle {
  touch-action: pan-x pinch-zoom; /* browser keeps horizontal pan and pinch zoom */
}
```

## 3. Interruptibility — the single most important principle

Allow redirection where it serves the interaction. A new drag should not jump to a stale logical endpoint or accidentally finish a cancelled close/delete.

- Keep useful controls available during transitions, while preserving deliberate disabled/transaction states.
- Stop/retarget the component's actual animation mechanism from its current presentation value. A DOM transform read, library motion value, CSS transition, or WAAPI animation may have different ownership and interruption APIs.
- CSS transitions/timing animations are not categorically uninterruptible. Direct tracking may need transitions suspended during the drag; settling can use timing or springs according to the required retargeting and velocity behavior.
- Distinguish position continuity from velocity continuity. Verify the installed library/configuration's velocity support and explicit handoff; do not assume every spring carries it.
- Use independent axis state where useful, but do not replace a correct coupled 2D model merely to satisfy a universal rule. Exercise reversal, repeated activation, cancellation, and stale completion callbacks.

## 4. Behavior over animation — use springs

A behavior model can respond to new input instead of playing a fixed sequence. Springs are useful for some direct-manipulation settling; other existing native/CSS/WAAPI/timing mechanisms can also fit. Reuse the smallest compatible implementation.

Apple-style ratio/response concepts and a web library's parameter names are not interchangeable:

- **Damping ratio** — controls overshoot. `1.0` = critically damped, no bounce, smooth settle. `< 1.0` = overshoots and oscillates. Lower = bouncier.
- **Response** describes a platform spring parameter, not automatically a web library's `duration`. Check the API's actual definition and units.

Use restrained/no overshoot when the task benefits; momentum does not mandate bounce. Preserve compatible existing tokens.

**Retained ratio/response illustrations from the adaptation, not verified current Apple product defaults:**

| Interaction illustration | Damping ratio | Response (seconds) |
| --- | --- | --- |
| Move / reposition | `1.0` | `0.4` |
| Rotation | `0.8` | `0.4` |
| Drawer / sheet | `0.8` | `0.3` |

**Motion mapping:** Motion's `damping` is a coefficient, not Apple's damping ratio. Its documented duration/bounce springs do not incorporate gesture velocity; physics-based stiffness/damping/mass springs do. See [Motion transitions](https://motion.dev/docs/react-transitions) and verify the installed version. These fragments assume an existing compatible Motion dependency; their values are illustrative, not an Apple conversion or house-style mandate.

```js
import { animate } from 'motion';

// Time-oriented spring shape: do not promise gesture-velocity inheritance.
animate(el, { y: 0 }, { type: 'spring', bounce: 0, duration: 0.4 });

// Physics-based settling when the actual interaction requires velocity handoff.
animate(el, { y: target }, {
  type: 'spring', stiffness: 300, damping: 30, mass: 1, velocity: releaseVelocity,
});
```

## 5. Velocity handoff — the seam between drag and animation

When velocity continuity serves the gesture, hand off the signed recent release velocity in the units required by the actual spring API. Reduced motion, hard boundaries, and state changes may intentionally require another settling policy.

Some APIs use relative velocity; Motion's physics-based option uses absolute units for the animated value (CSS pixels/second for a pixel translation). Do not pass a normalized value into an absolute-velocity API. For an API that explicitly requires normalization, this helper chooses no relative handoff when the target is effectively the current position:

```js
function relativeVelocity(gestureVelocity, currentValue, targetValue, epsilon = 0.001) {
  const remaining = targetValue - currentValue;
  return Math.abs(remaining) <= epsilon ? 0 : gestureVelocity / remaining;
}
```

Inputs use consistent finite units and a nonnegative distance tolerance. The tolerance above is an illustrative numerical policy, not a dismissal threshold. If momentum should select a different target, choose that valid snap point instead of dividing by zero or manufacturing an infinite velocity. For example, `50px/s / (150px - 50px) = 0.5/s`; negative remaining distance changes the sign.

## 6. Momentum projection — animate to where the gesture is *going*

Projection can express intent from a short flick. It is one release policy, not a requirement to ignore position, bounds, accessibility actions, or cancellation.

The retained exponential-decay model below is an illustrative adaptation associated with the historical fluid-interface material. It is not proof that every current Apple surface, Vaul version, or carousel uses this exact model. Use the component's inspected finite snap points and documented units:

```js
// Illustrative coefficient per millisecond; require 0 < decelerationRate < 1.
function project(initialVelocity /* px/s */, decelerationRate = 0.998) {
  return (initialVelocity / 1000) * decelerationRate / (1 - decelerationRate);
}

const projectedEndpoint = currentPosition + project(releaseVelocity);
// The real component chooses a valid bounded snap target from this endpoint
// and settles through its installed animation API, with explicit velocity units.
```

Choose distance/velocity/projection rules for the actual component, including reversal and boundary cases. A velocity sign alone is not a universal commit decision. Label estimates and tuning parameters; do not present the model as measured native parity.

## 7. Spatial consistency — symmetric paths, anchored origins

Keep entry/exit relationships understandable rather than imposing one physical path on every component.

- Reuse coherent existing entry/exit paths, with justified exceptions for the actual task.
- Anchor source-connected popovers where useful; centered modals and screen-attached sheets can have different legitimate origins.
- Reverse/retarget according to the installed mechanism; do not force inverse easing curves where a compatible existing transition or velocity-aware spring already supplies the intended behavior.

## 8. Hint in the direction of the gesture

Humans predict a final state from a trajectory. Intermediate motion should telegraph where things are going — Control Center modules "grow up and out toward your finger." Make the in-between frames point at the outcome, not just interpolate blindly to it.

## 9. Rubber-banding — soft boundaries

At an edge, resist progressively instead of stopping hard. A hard stop reads as "frozen"; continuous resistance reads as "responsive, but there's nothing more here." Apply damping that increases the further past the boundary the user drags.

```js
// The further past the bound, the less the element follows — real things slow before they stop
function rubberband(overshoot, dimension, constant = 0.55) {
  return (overshoot * dimension * constant) / (dimension + constant * Math.abs(overshoot));
}
```

## 10. Gesture design details (the "feel" checklist)

- **Tap:** immediate feedback, successful semantic activation, and intentional cancellation. Choose hit regions from the component/platform requirements rather than a universal 10px allowance.
- **Drag/swipe:** choose an intent threshold and axis policy that preserve the surrounding scroll and accessibility behavior; then track the intended presentation value.
- **Recognizer composition:** coordinate the actual plausible gestures, pointer ownership, cancellation, and browser defaults instead of installing every recognizer or assuming final-state events can supply continuous tracking.
- **Disambiguation:** pay any double-tap or long-press delay only where that interaction is genuinely supported, while preserving ordinary activation.

## 11. Frame-level smoothness

Smoothness is about *what's in the frames*, not just the frame rate.

- Inspect actual playback and recordings for strobing or abrupt coordination; do not claim an unspecified perception threshold.
- Blur/stretch is optional rendering work, not a fix for an unresolved state/transition defect.
- Prefer suitable transform/opacity paths, but they do not guarantee compositor-only or off-thread execution. `requestAnimationFrame` is a scheduling mechanism, not performance proof.
- Add `will-change` only for an evidenced problem where measurement supports it, scope it narrowly, and remove it when no longer useful. It can increase memory/rendering cost or alter stacking; see [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/will-change).

## 13. Multimodal feedback — motion + sound + haptics

Local web interpretation of the ideas in [Designing Audio-Haptic Experiences, WWDC19](https://developer.apple.com/videos/play/wwdc2019/810/):

1. **Causality** — it must be obvious what caused the feedback. Trigger it on the actual causal event (the toggle flipping, the item snapping home), and match its character to the action's physicality.
2. **Coordination** — request feedback at the intended causal event, but do not promise same-frame audio, animation, and vibration delivery. Browser support, user activation, permissions/settings, scheduling, and hardware vary. Capability-check optional audio/vibration, honor preferences, and preserve independent visual/semantic feedback; see the [Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API).
3. **Utility** — add feedback only where it earns its place. Reserve haptics/sound for meaningful moments (success, error, commit, snap). Over-feedback trains users to ignore all of it.

## 14. Reduced motion & accessibility

Reduced motion may mean gentle motion or none. Keep feedback, state, controls, and focus useful without forcing fades. Respond to the independent supported signals:

- **`prefers-reduced-motion: reduce`** — remove unnecessary movement and preserve the actual open/closed, selected, and dismissed state. Cancel/settle owned JS/library motion through its actual API; a CSS rule alone does not stop every animation mechanism.
- **`prefers-reduced-transparency: reduce`** — use theme-appropriate opaque foreground/background tokens and drop the blur. Treat support as an enhancement, not the only way to achieve legibility.
- **`prefers-contrast: more`** — use verified foreground/background contrast and a discernible boundary; preserve suitable forced-colors behavior.

Avoid distracting large/looping motion where it conflicts with the task or preferences. Do not automatically fade or make content translucent during repositioning, and do not prescribe a universal oscillation threshold. Test preference changes during an interaction, not only startup.

```css
@media (prefers-reduced-motion: reduce) {
  .sheet { transition: none; animation: none; }
}
@media (prefers-reduced-transparency: reduce) {
  .toolbar,
  .toolbar[data-translucent] {
    color: var(--toolbar-fg);
    background: var(--toolbar-bg);
    backdrop-filter: none;
  }
}
@media (prefers-contrast: more) {
  .toolbar,
  .toolbar[data-translucent] {
    color: var(--toolbar-fg);
    background: var(--toolbar-bg);
    backdrop-filter: none;
    border-color: currentColor;
  }
}
```

The `.sheet` rule deliberately does not reset `transform`, visibility, inertness, or semantic state. If those properties represent a closed panel, changing them can reveal or reactivate it. The real component remains responsible for state, focus, keyboard dismissal, and non-drag alternatives.

## Quick Reference

| Need | Technique | Concrete value |
| --- | --- | --- |
| Default spring | Reuse compatible project parameters | Do not confuse a damping ratio with Motion's coefficient |
| Velocity-aware settle | Supported physics-based spring | Signed release velocity in documented units |
| Relative velocity API | Normalize only when required | Handle zero/near-zero remaining distance explicitly |
| Flick target | Component-specific distance/velocity/projection policy | Finite valid snap targets and actual bounds |
| Interrupt cleanly | Stop/retarget current presentation state | Preserve useful position and, when required, velocity continuity |
| Reverse vs. commit | Deliberate component policy | Not velocity sign alone |
| Drag tracking | Active pointer, capture, recent samples | Cancellation/lost-capture/disposal cleanup and accessible alternatives |
| Press feedback | Immediate state feedback | Successful semantic activation, not raw release alone |
| Boundary | Suitable resistance or constraint | Match actual scrolling and component behavior |
| Reduced motion | Useful gentle or zero-motion behavior | Preserve logical/semantic state; settle each animation mechanism |
