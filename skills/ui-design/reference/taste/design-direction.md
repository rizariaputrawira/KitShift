# Design direction

## 1. THE THREE DIALS (Core Configuration)

The three dials are optional descriptive vocabulary for the current surface, not measured quality scores or mandatory configuration. Use them only when they clarify an actual layout, motion or density tradeoff.

* **`DESIGN_VARIANCE: 8`** - 1 = Perfect Symmetry, 10 = Artsy Chaos
* **`MOTION_INTENSITY: 6`** - 1 = Static, 10 = Cinematic / Physics
* **`VISUAL_DENSITY: 4`** - 1 = Art Gallery / Airy, 10 = Cockpit / Packed Data

**Illustrative baseline:** `8 / 6 / 4`, not an obligation. The brief and incumbent interface decide. Do not persist these values, create cross-project history or add motion merely to satisfy a number.

### 1.A Dial Inference (design read → dial values)
| Signal | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| "minimalist / clean / calm / editorial / Linear-style" | 5-6 | 3-4 | 2-3 |
| "premium consumer / Apple-y / luxury / brand" | 7-8 | 5-7 | 3-4 |
| "playful / wild / Dribbble / Awwwards / experimental / agency" | 9-10 | 8-10 | 3-4 |
| "landing page / portfolio / marketing site (default)" | 7-9 | 6-8 | 3-5 |
| "trust-first / public-sector / regulated / accessibility-critical" | 3-4 | 2-3 | 4-5 |
| "redesign - preserve" | match existing | match existing | match existing |
| "redesign - overhaul" | chosen direction | task-appropriate | task-appropriate |

### 1.B Use-Case Presets
| Use case | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| Landing (SaaS, mainstream) | 7 | 6 | 4 |
| Landing (Agency / creative) | 9 | 8 | 3 |
| Landing (Premium consumer) | 7 | 6 | 3 |
| Portfolio (Designer / studio) | 8 | 7 | 3 |
| Portfolio (Developer) | 6 | 5 | 4 |
| Editorial / Blog | 6 | 4 | 3 |
| Public-sector service | 3 | 2 | 5 |
| Redesign - preserve | match | match | match |
| Redesign - overhaul | chosen direction | task-appropriate | task-appropriate |

### 1.C How the Dials Drive Output
When used, `DESIGN_VARIANCE`, `MOTION_INTENSITY` and `VISUAL_DENSITY` describe this task only. They do not override preservation, accessibility or verification requirements, select dependencies, or imply global runtime state.


## 2. BRIEF → DESIGN SYSTEM MAP

Start with the project's actual foundation. The map below supplies candidate systems when a foundation must be chosen within scope; it is not installation, migration or regulatory authority. Verify current package/API support against the actual framework and platform. Distinguish an official system from an aesthetic inspired by it.

### 2.A Candidate design systems
| Brief reads as… | Reach for | Why |
|---|---|---|
| Microsoft / enterprise SaaS / dashboards | `@fluentui/react-components` or `@fluentui/web-components` | Official Fluent components; verify accessibility in the composed interface |
| Google-ish UI, Material-flavored product | `@material/web` + Material 3 tokens | Official, theme-able via Material Theming |
| IBM-style B2B / enterprise analytics | `@carbon/react` + `@carbon/styles` | Official Carbon, mature data-density patterns |
| Shopify app surfaces | `polaris.js` web components / Polaris React | Check current Shopify surface and version requirements |
| Atlassian / Jira-style product | `@atlaskit/*` + `@atlaskit/tokens` | Official Atlassian DS |
| GitHub-style devtool / community page | `@primer/css` or `@primer/react-brand` | Official Primer; Brand variant for marketing |
| Public-sector UK service | `govuk-frontend` | Applicable service requirements determine adoption |
| US public-sector / trust-first | `uswds` | Applicable project requirements determine adoption |
| Fast local-business / agency MVP | Bootstrap 5.3 | Boring, fast, works |
| Modern accessible React foundation | `@radix-ui/themes` | Primitives + polished theme |
| Modern SaaS where you own the components | shadcn/ui | Consider when compatible with the actual stack and ownership needs |
| Tailwind-based modern SaaS / marketing | Installed Tailwind version and existing tokens | Reuse rather than silently upgrade or migrate |

**Honesty rule:** call a package official only when its source supports that identity. If an official implementation is actually required, verify its compatibility and current authority before introducing it. Do not replace the incumbent system or add packages merely because the visual brief resembles another product.

**System consistency:** reuse the incumbent component/token language. Resolve a genuinely necessary cross-system integration explicitly rather than mixing unrelated libraries by default.

### 2.B When the brief is an aesthetic, not a system
These aesthetics have no single official package. Implement them using the actual stack and available capabilities; do not add Tailwind or a component library merely to match the table. Label an approximation honestly when that distinction matters to the deliverable.

| Aesthetic | Honest implementation |
|---|---|
| Glassmorphism / "frosted glass" | `backdrop-filter`, layered borders, highlight overlays. Provide solid-fill fallback for `prefers-reduced-transparency`. |
| Bento (Apple-style tile grids) | CSS Grid with mixed cell sizes. No single library owns this. |
| Brutalism | Native CSS, monospace, raw borders. No library. |
| Editorial / magazine | Serif type, asymmetric grid, generous whitespace. No library. |
| Dark tech / hacker | Mono + accent neon, terminal motifs. No library. |
| Aurora / mesh gradients | SVG or layered radial gradients. No library. |
| Kinetic typography | Native CSS animations, scroll-driven animations, GSAP for hijacks. No library. |
| **Apple Liquid Glass** | Apple documents this for Apple platforms only. **There is no official `liquid-glass.css`.** Web implementations are approximations using `backdrop-filter` + layered borders + highlights. Label clearly as approximation. |


## 7. DIAL DEFINITIONS

These are qualitative vocabulary, not engineering measurements or automatic feature requirements.

### DESIGN_VARIANCE (Level 1-10)
Lower values describe more regular alignment; middle values describe deliberate offsets and varied proportions; higher values describe stronger asymmetry. The actual content and reading order must still work on the relevant viewports. No number requires a masonry layout, large whitespace or a fixed mobile breakpoint.

### MOTION_INTENSITY (Level 1-10)
Lower values describe mostly static interaction; middle values describe restrained transitions; higher values describe more prominent choreography. All applicable motion honors user preferences and task scope. A number never forces a library, scroll hijack or background animation.

### VISUAL_DENSITY (Level 1-10)
Lower values describe more open grouping; middle values more information per region; higher values tighter grouping. Readability and the actual task decide. Monospace numbers, cards and dividers are choices, not mandatory consequences.
