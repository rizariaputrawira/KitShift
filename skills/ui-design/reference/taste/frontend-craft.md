# Frontend craft

## 3. ARCHITECTURE & CONVENTIONS

Inspect the current project before choosing implementation details. Existing architecture and the requested change govern; examples below are conditional, not permission to install or migrate.

### 3.A Stack
* **Framework:** preserve the actual framework. Use React/Next.js conventions only in a compatible project. In an RSC-enabled framework, keep client-only state and browser APIs behind the appropriate client boundary; do not add `'use client'` to unrelated code or prescribe RSC to ordinary React/static sites.
* **Styling:** reuse installed CSS tooling, tokens and project conventions. If Tailwind is present, verify its actual version and plugin setup; do not upgrade v3 to v4 or introduce a second styling stack for taste.
* **Animation:** use the existing supported motion approach when the task needs animation. `motion/react` is a candidate import only when that package/version is installed and selected; a library's existence is not a reason to add animation.
* **Fonts:** preserve pinned/available fonts and verify licensing, loading, privacy and deployment constraints before adding a face. Use the framework's supported font facilities where appropriate, not an unconditional Next.js-specific recipe.

### 3.B State
* In React, prefer local state for discrete component state; introduce global state only for a real shared-state need within scope.
* For continuous motion values, avoid unnecessary React renders. Use existing motion values, CSS or supported browser APIs as appropriate; make performance claims only from measurements, not from a blanket assertion that all state updates fail on mobile.

### 3.C Icons
Reuse the existing icon family and sizing/stroke conventions. Phosphor, HugeIcons, Radix, Tabler and Lucide are examples, not an allowlist. Appropriate authored SVG is valid. A missing glyph does not automatically justify a second dependency.

### 3.D Emoji Policy
Use the product's actual voice and semantic needs. Do not replace supplied text, symbols or emoji solely to enforce a style ban.

### 3.E Responsiveness & Layout Mechanics
Reuse project breakpoints and content widths. Choose Grid, Flexbox and viewport units for the actual layout. `dvh` follows the changing viewport; it is not a universal guarantee against browser-chrome layout shifts. For mobile viewport/scroll behavior, follow [mobile web guidance](../../../ui-mobile-web-behavior/SKILL.md) and verify the relevant browser states rather than imposing `100dvh` everywhere.

### 3.F Dependency Verification
Before using a dependency, inspect the actual manifest/lockfile and compatible API. If absent, prefer an existing capability when it meets the task. Introduce a package only when necessary, proportionate and authorized; resolve material cost, security or compatibility consequences before acting. A command in an appendix is reference material, not an instruction to execute it.


## 4. DESIGN ENGINEERING DIRECTIVES

Use these as brief-led design considerations, not fixed failure gates or evidence of AI authorship. Preserve supplied content, existing systems and authorized scope.

### 4.1 Typography
* Establish a readable display/body hierarchy from the actual type system and content. Tailwind examples such as `text-4xl md:text-6xl` or `max-w-[65ch]` are starting points only when that stack is present.
* Choose faces for the subject and audience. Sans, serif, Inter, system faces and expressive display type are all valid when they serve the brief; no font is rejected because another project used it.
* Candidate pairings include Geist/Geist Mono, Satoshi/JetBrains Mono, Cabinet Grotesk/Inter Tight and GT America/IBM Plex Mono. Verify availability and licensing before adding any face.
* Use emphasis deliberately, including mixed families when the approved system calls for them. Inspect real glyphs, line height, wrapping, zoom and overflow: italic descender clipping is a rendered-layout check, not a universal `leading-[1.1]` recipe.

### 4.2 Color Calibration
* Reuse actual brand and semantic tokens. A single accent can clarify hierarchy, but multiple accents, status colors and a warm/cool neutral mix can be appropriate when their roles are consistent.
* Purple, neon, cream/brass, pure black and pure white are not inherently defective. Choose their use from the brief, contrast and actual composition rather than a banned-hex list.
* Alternative palette studies can include cold metallic neutrals, forest green, black/tan, cobalt/cream, terracotta/slate, olive/brick/paper or monochrome with one accent. They are options, not a rotation schedule.
* Do not inspect or remember unrelated projects to force palette novelty. Verify contrast against actual backgrounds and in the states/themes the product supports.

### 4.3 Layout Diversification
Consider asymmetric splits, editorial stacks, grids or a centered composition according to content and visitor task. A dial value never forces a hero layout or a scroll-pinned section. Preserve an established layout during scoped refinement unless its change is authorized.

### 4.4 Materiality, Shadows, Cards
Use grouping, borders, space and elevation to communicate real relationships. Cards and nested groups are valid when useful; avoid adding containers with no task benefit. Keep radius/elevation roles coherent with the actual system rather than imposing one radius on every element.

### 4.5 Interactive UI States
* Exercise applicable loading, empty, error, focus, disabled and success transitions for the changed component. Do not invent backend behavior or add unrelated state machinery.
* Give controls clear action labels, hit targets, focus and useful feedback. Motion-based press effects are optional; preserve usability without them.
* **Text contrast:** use 4.5:1 for normal text, or 3:1 for large text at least **18pt regular or 14pt bold** (24 CSS px regular or approximately 18.67 CSS px bold). “18px+” alone is not the large-text threshold. Apply the criterion's actual state exceptions, and evaluate non-text controls/focus under their own applicable criteria. See [WCAG Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
* On photographic/transparent backgrounds, verify the actual visible contrast rather than assuming a scrim or outline suffices.
* Preserve meaningful and localized CTA labels. Fix clipping/overflow through suitable sizing and layout; do not silently shorten supplied copy to meet a word or one-line limit. Repeated CTAs can legitimately serve the same action at different points in a long page.

### 4.6 Data & Form Patterns
Use persistent accessible labels, connected helper/error text and a layout that suits the form. Do not use a placeholder as the only label. Preserve field names, validation, order and data handling unless their change is within scope.

### 4.7 Layout Discipline
* Make the first viewport's message, context and primary action clear at the relevant sizes. Do not impose a universal headline line-count, word-count, padding or viewport-fit cap; real content, text resizing and localization must remain usable.
* Use meaningful eyebrows, category labels, trust information or version status when supported by product truth. No count-based eyebrow ban overrides useful information.
* Preserve navigation labels/routes. Adapt wrapping, grouping and disclosure for the actual viewport and input mode without dropping required destinations.
* Let grids reflect real content. Avoid accidental empty cells or repetitive filler; deliberate repetition and open space are valid where they improve comprehension.
* Vary section rhythm when content benefits. Split headers, alternating image/text, repeated cards and consistent rows are not automatic failures. Do not add carousels, marquees or extra imagery merely to meet a diversity quota.
* Verify responsive behavior with actual content, keyboard access, zoom and relevant device widths instead of assuming one fixed breakpoint or class guarantees it.

### 4.8 Image & Visual Asset Strategy
Choose media from the brief and actual content. Reuse suitable supplied assets first. Text-led, vector-led and image-led pages are all complete design approaches when they satisfy the task; no minimum image count is required.

Generate or fetch imagery only when the requested asset work and its network/data/cost effects are authorized. The presence of an image tool does not select it, and a generic asset need does not select an external service. Verify usable rights and actual output; do not add random stock photos to imitate product evidence.

Use real screenshots or functioning component previews for an existing product. An authorized synthetic prototype/reference image must be visibly identified as illustrative where viewers could mistake it for real behavior. A generated screenshot does not prove the product has those features.

Use customer logos/testimonials/metrics only with actual supporting evidence. A downloadable company logo proves neither a customer relationship nor permission for an endorsement claim. Plain text wordmarks and appropriate authored SVG are valid. Invented brands/marks are allowed only in an authorized, clearly labeled synthetic concept, never as fabricated customer proof.

If a required asset is unavailable, report the exact dependency and continue independent authorized work. Do not hide the gap in a TODO slot, replace it with misleading media or call the whole deliverable finished. Resolve a materially different asset or scope choice with the user.

### 4.9 Content Density
Keep reading order and the primary task legible. Concise headings and supporting text can help, but preserve supplied facts, specifications, required disclosures and technical meaning. Use readable lists/tables, grouping or an authorized disclosure pattern according to the content; do not replace them solely because they exceed a row count.

Review copy for concrete ambiguity, factual errors and audience fit. A visual change does not authorize rewriting every string that resembles a style heuristic. For requested editorial work use [writing authenticity guidance](../../../writing-review-and-edit/SKILL.md).

Metrics, prices and specifications require real evidence. In an authorized prototype, label synthetic values visibly where needed; a hidden HTML comment is not disclosure to a visitor. Preserve supported exact values even when they look unusually round or precise.

### 4.10 Quotes & Testimonials
Preserve actual quotation wording, punctuation, attribution and context. Adjust layout instead of silently cutting a quote to three lines. Excerpt only when authorized and without changing meaning; never invent a person, role or endorsement to improve the composition.

### 4.11 Theme Consistency
Maintain coherent semantic roles and contrast in the actual supported themes. Intentional section inversion, color blocking or a single-theme page is valid when it serves the brief/system. Do not add another theme or a toggle merely because this skill was loaded.

## 5. CONTEXT-AWARE PROACTIVITY

Use these only when the brief and actual component benefit. No dial value, tool availability or category label requires motion, glass or generated assets.

* **Glass/material:** use it for a real compositional purpose with legible contrast and a solid-fill fallback. Web approximations are not official Apple platform materials.
* **Continuous interactions:** use the existing motion/browser approach without unnecessary render work; retain keyboard/touch behavior and a reduced-motion alternative.
* **Motion:** tie animation to hierarchy, storytelling, feedback or state change. Do not add loops, physics, marquees or entry reveals just to satisfy a motion score. Preserve requested motion when feasible; report actual missing prerequisites rather than silently shrinking scope or inventing capability from a model label.
* **Choreography:** sticky stacks, horizontal pans and simple reveals are options, not a canonical solution for every page. Use native CSS where sufficient and introduce no animation dependency merely for a sketch.
* **Sketch applicability:** the React/GSAP/Motion snippets below illustrate API shapes and choreography, not universally tested drop-in components. Before adapting one, verify installed versions, changed content/resize behavior, lifecycle cleanup and reduced-motion/no-JavaScript readability. In particular, skipping a pan animation must not leave later content clipped offscreen, and reduced motion must preserve normal reading access. These sketches were not rendered or compiled as part of this source correction.

### 5.A Sticky-Stack - Illustrative React/GSAP Sketch

```tsx
"use client";
import { useRef, useEffect } from "react";
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useReducedMotion } from "motion/react";

gsap.registerPlugin(ScrollTrigger);

export function StickyStack({ cards }: { cards: React.ReactNode[] }) {
  const ref = useRef<HTMLDivElement>(null);
  const reduce = useReducedMotion();

  useEffect(() => {
    if (reduce || !ref.current) return;
    const ctx = gsap.context(() => {
      const cardEls = gsap.utils.toArray<HTMLElement>(".stack-card");
      cardEls.forEach((card, i) => {
        if (i === cardEls.length - 1) return;
        ScrollTrigger.create({
          trigger: card,
          start: "top top",                              // pin at viewport top
          endTrigger: cardEls[cardEls.length - 1],
          end: "top top",
          pin: true,
          pinSpacing: false,
        });
        gsap.to(card, {
          scale: 0.92,
          opacity: 0.55,
          ease: "none",
          scrollTrigger: {
            trigger: cardEls[i + 1],
            start: "top bottom",
            end: "top top",
            scrub: true,
          },
        });
      });
    }, ref);
    return () => ctx.revert();
  }, [reduce]);

  return (
    <div ref={ref} className="relative">
      {cards.map((card, i) => (
        <div
          key={i}
          className="stack-card min-h-[100dvh] flex items-center justify-center"
        >
          {card}
        </div>
      ))}
    </div>
  );
}
```

Critical points: `start: "top top"`, `pin: true`, every card except the last is pinned, the scale/opacity transform is driven by the NEXT card's scroll trigger (so previous card shrinks as next one arrives).

### 5.B Horizontal-Pan - Illustrative React/GSAP Sketch

```tsx
"use client";
import { useRef, useEffect } from "react";
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useReducedMotion } from "motion/react";

gsap.registerPlugin(ScrollTrigger);

export function HorizontalPan({ children }: { children: React.ReactNode }) {
  const wrap = useRef<HTMLDivElement>(null);
  const track = useRef<HTMLDivElement>(null);
  const reduce = useReducedMotion();

  useEffect(() => {
    if (reduce || !wrap.current || !track.current) return;
    const ctx = gsap.context(() => {
      const distance = () => Math.max(0, track.current!.scrollWidth - wrap.current!.clientWidth);
      if (distance() === 0) return;
      gsap.set(wrap.current, { overflow: "hidden" });
      gsap.to(track.current, {
        x: () => -distance(),
        ease: "none",
        scrollTrigger: {
          trigger: wrap.current,
          start: "top top",                              // pin starts when section top hits viewport top
          end: () => `+=${distance()}`,                  // remeasure horizontal travel on refresh
          pin: true,
          scrub: 1,
          invalidateOnRefresh: true,
        },
      });
    }, wrap);
    return () => ctx.revert();
  }, [reduce]);

  return (
    <section ref={wrap} tabIndex={0} aria-label="Scrollable content" className="relative overflow-x-auto">
      <div ref={track} className="flex h-[100dvh] items-center">
        {children}
      </div>
    </section>
  );
}
```

Critical points: `start: "top top"`, `pin: true`, a refresh-time travel measurement, and `scrub: 1`. The wrapper is clipped only while the animation is active; without scripting, with reduced motion, or with no overflow, native horizontal scrolling keeps the content reachable. Verify child sizing and keyboard/touch access in the actual composition.

### 5.C Scroll-Reveal Stagger - Illustrative React/Motion Sketch

For a requested entrance sequence in a compatible installed Motion project, `whileInView` can express the reveal without adding ScrollTrigger. Verify that real content remains accessible when motion is reduced or scripting fails.

```tsx
"use client";
import { motion, useReducedMotion } from "motion/react";

export function RevealStagger({ items }: { items: string[] }) {
  const reduce = useReducedMotion();
  return (
    <ul className="grid gap-6">
      {items.map((item, i) => (
        <motion.li
          key={item}
          initial={reduce ? false : { opacity: 0, y: 24 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true, amount: 0.3 }}
          transition={{
            duration: 0.6,
            delay: i * 0.06,
            ease: [0.16, 1, 0.3, 1],
          }}
        >
          {item}
        </motion.li>
      ))}
    </ul>
  );
}
```

Use this for: feature lists, testimonial grids, logo walls, anything that just needs "enter on scroll." Save GSAP for actual pin/scrub work.

### 5.D Animation Engineering Checks

Avoid per-frame React state updates, unnecessary layout measurement and competing animation writers on the same properties. CSS timelines, IntersectionObserver, existing motion values and appropriately bounded event listeners are options; no browser API is categorically banned by taste.

Use layout transitions only for actual state changes. In React, verify the installed library's supported orchestration API and lifecycle cleanup; do not assume an old parameter or a component-tree restriction applies to every version. Follow [web motion guidance](../../../ui-web-motion/SKILL.md) for the relevant motion task.

## 6. PERFORMANCE & ACCESSIBILITY GUARDRAILS

### 6.A Animation Work
Prefer transform/opacity where they meet the effect, but choose from the real rendering costs rather than declaring every layout-affecting animation forbidden. Use `will-change` only when justified and profile relevant interactions on representative devices.

### 6.B Reduced Motion
Honor `prefers-reduced-motion` for every applicable animation, regardless of dial value. Disable or simplify nonessential spatial motion, loops, parallax and scroll-pinning while keeping all content and controls accessible. Test the actual reduced-motion layout; skipping an effect is not sufficient if CSS still clips or pins the content.

### 6.C Theme Applicability
Preserve the themes the product actually supports or the task requests. Do not create a second theme or toggle merely because a page is consumer-facing. Verify contrast, focus and states in the applicable themes.

### 6.D Core Web Vitals Targets
The [Web Vitals reference](https://web.dev/articles/vitals) gives “good” boundary targets of LCP ≤2.5s, INP ≤200ms and CLS ≤0.1, evaluated at the 75th percentile of page loads and segmented by mobile/desktop. These are targets, not observed results or automatic performance/compliance certification. Record actual tools, environment, scope and measurements when checked; otherwise say unmeasured. Lab results are not a substitute for field evidence, and a Lighthouse score alone does not establish INP.

Use suitable image/font loading and reserve layout space in the real framework. Run available authorized profiling/Lighthouse checks when relevant; absence of a particular tool is a verification limit, not permission to install it or fabricate a passing result.

### 6.E DOM and Asset Cost
Inspect actual paint, compositing, allocation and bundle costs before claiming an effect or library is too expensive. Avoid unnecessary filters, layers, subscriptions and offscreen work. Lazy loading depends on the content and critical path; no unmeasured speed/FPS claim follows from a CSS recipe.

### 6.F Layering
Reuse the existing layer/token system for sticky navigation, dialogs and overlays. Do not create a new constants file merely to satisfy this skill. Verify focus, pointer and scroll behavior at actual overlap boundaries.

## 8. THEME PROTOCOL

Use this branch only for themes within the current interface/task. Preserve an intentional single-theme design; existing multi-theme systems retain their supported modes.

### 8.A Tokens
Reuse the actual semantic token/theme mechanism. Tailwind `dark:` variants and CSS variables are options only where compatible; do not impose a new framework or token layer.

### 8.B Color and Hierarchy
Check applicable contrast, state distinctions, focus and hierarchy in each supported theme. Retain pinned brand colors and meaningful semantic roles. Pure black/white, inverted sections and multiple accents are not automatically wrong.

### 8.C Mode Selection
Respect the product's existing user/system preference behavior. Add or change a theme toggle only within scope.

### 8.D Verification
Inspect the applicable themes and actual states through permitted rendered tools. Report uninspected themes and unavailable visual evidence rather than claiming a pass.

## 9. DESIGN REVIEW HEURISTICS

These prompts identify concrete content or interaction problems, not authorship signatures. No unsupported “most-tested,” production-frequency or model-quality ranking is asserted.

### 9.A Visual Effects
Question effects that obscure content, compete for attention or impair input/accessibility. Keep requested visual expression when it works; verify rather than banning a color, cursor or medium by category.

### 9.B Typography
Check actual hierarchy, wrapping, clipping, font loading and legibility. Preserve specified faces and scripts; no font proves generic or AI-authored work.

### 9.C Structure
Inspect whether repeated cards, grids, labels, lists or section patterns serve their content. Consistency and repetition can be useful; novelty alone is not a reason to replace them.

### 9.D Content and Data
Preserve real names, brand terms, measured values and supplied claims. Never replace them with more “organic” invented data. Authorized synthetic examples must be clear to the audience and must not imply real endorsement, availability or behavior.

### 9.E Assets and Components
Use actual available assets and compatible components. Verify external resources only within authority. Do not substitute random photography, fabricated screenshots or a new dependency for a missing requirement; follow Section 4.8's evidence and blocker boundaries.

### 9.F Labels and Decorative Detail
Keep version labels, pagination, section numbers, locale, captions, photo credits and status indicators when they carry real information or the brief requests them. Remove only authorized, demonstrably unhelpful clutter; do not invent timestamps, stock levels or provenance.

### 9.G Copy Fidelity
Preserve supplied punctuation, quotations, dates, units, attribution and meaning. Em/en dashes are valid typography, not failure conditions or authorship proof. Use the artifact's language and house style; editing beyond the requested visual scope requires authority.
