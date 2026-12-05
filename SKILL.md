---
name: ui-mastery
description: Research-led UI design and build for premium web apps and sites. Sets art direction, tokens, motion and components, then verifies with a quality gate. For new UI, redesigns and reviews.
---

# UI Mastery

**Purpose.** Produce interfaces that look and feel like the best product teams made them, not like a template, and that still work for real users with real data. This skill runs as a loop:

1. **Research.** Study real references for this kind of product.
2. **Direct.** Choose an art direction and the signature moments.
3. **Systematise.** Define tokens for colour, type, space, depth and motion.
4. **Build.** Assemble the UI from proven, accessible patterns, with purposeful motion.
5. **Verify.** Score the result against a strict gate, then fix and score again.

A skill cannot guarantee a result. This one makes excellent output the default and makes weak output visible, because nothing ships until the gate in §11 passes.

---

## 0. How to use this file

| You are… | Read |
|---|---|
| Starting a new screen, page or product | everything, in order |
| Improving an existing UI | §1, §3, §11 first, then the sections the gate flags |
| Building inside a claude.ai artifact | §12.1 before writing any code |
| Building in a real repo (Claude Code, Cursor, etc.) | §12.2 |
| Reviewing someone's UI | §11 and §13 |

**Priority when rules conflict, highest first:**
1. **The product's truth:** its brand colours and fonts, approved layouts, real data, legal and wording decisions. Never override these for style.
2. **Accessibility:** WCAG 2.2 AA (§10).
3. **The mode of the surface:** Showcase, Operate or Read (§1.2).
4. **This skill's craft rules.**
5. **Taste and trends.**

---

## 1. Diagnose first: why UIs end up looking basic

Most "basic" UIs fail for the same seven reasons. Name which ones apply before designing.

| # | Cause | What it looks like | The cure in this skill |
|---|---|---|---|
| 1 | No art direction | Default fonts, default blue, centred everything | §4: commit to one direction |
| 2 | Flat hierarchy | Every element the same weight; the eye has nowhere to land | §6.1: one dominant element per view |
| 3 | No depth | Everything on one plane; cards are just bordered boxes | §5.5: elevation, layering, light |
| 4 | No rhythm | Random gaps; sections that feel the same | §5.3 + §6: spacing scale, section rhythm |
| 5 | Dead motion | Nothing responds, or everything bounces | §7: motion with a job |
| 6 | Fake content | Lorem ipsum, round numbers, equal-length titles | §9: real data, real lengths, real edge cases |
| 7 | No iteration | One pass, no look, no critique | §11: score, fix, re-score |

### 1.1 The ambition dial
Set the dial before you start, and write it in the design brief (§3).
- **1, Functional:** correct and clean. Internal tools under time pressure.
- **2, Polished:** product-quality craft, micro-interactions, a coherent system. **The default for app screens.**
- **3, Premium:** a distinct art direction, 1–3 signature moments, depth and choreographed motion. **The default for public, marketing and showcase pages.**
- **4, Showpiece:** award-level, experimental. Use only when explicitly asked, and never at the cost of usability or accessibility.

### 1.2 The mode of the surface (decides how ambition is spent)
| Mode | Surfaces | Where ambition goes | Where it must not go |
|---|---|---|---|
| **Showcase** | landing, product pages, pricing, launch pages | art direction, hero, signature moments, scroll choreography | hiding information, slow pages |
| **Operate** | dashboards, lists, filters, settings, workspaces | crisp density, hierarchy, instant feedback, state transitions, depth on overlays | decoration that slows scanning, entrance animation on every row |
| **Read** | docs, help, articles | typography, measure, calm rhythm | motion beyond small affordances |

**One product, several modes.** The public landing is Showcase and the signed-in app is Operate. Share tokens across both; vary only the intensity.

---

## 2. The loop (follow every time)

```
0 Brief & environment ─► 1 Research ─► 2 Art direction ─► 3 System ─► 4 Build ─► 5 Look & score ─► 6 Fix ─┐
                                                                                         ▲                    │
                                                                                         └────────────────────┘
                                                                   (repeat until the gate passes, at most 3 cycles,
                                                                    then report what still fails and why)
```

### Step 0: brief and environment (no code yet)
Write the **design brief** (template in §3). Then detect the environment:
- **claude.ai artifact:** a single file with a restricted library set. Read §12.1.
- **Real repo:** a framework, packages you can install, and maybe browser screenshots. Read §12.2.
- **Plain HTML:** read §12.3.

### Step 1: research
Run the protocol in §2.1. If you have no web access, say so in one line and use the built-in catalogue (§4, §8). Never pretend research happened.

### Step 2: art direction
Pick one direction from §4, or blend at most two, and justify it in one sentence tied to the audience. Define the **signature moments** (§4.2).

### Step 3: system
Produce the tokens (§5) as code first: CSS variables, or one constants object for a single-file artifact.

### Step 4: build
Lay out the page architecture (§6) as an ASCII sketch, then build with the recipes (§8) and the motion system (§7). Build every state: default, hover, focus-visible, active, disabled, loading, empty, error, long content.

### Step 5: look and score
- **If you can see the rendered result** (screenshots, a browser tool): check it at 1440, 1024, 768 and 390 px, in light and dark.
- **If you cannot see it:** review the code against §11 line by line, and say that the visual check was not possible.
- **Score:** use §11.

### Step 6: fix
Fix every must-pass failure and every score below 2, then re-score. Stop after 3 cycles and report anything still failing with a reason.

### 2.1 Research protocol (deep UI research)
**Goal:** a reference board of 6–12 references that gives concrete, borrowable *patterns*. A reference board is not a mood board.

**Round A: category peers (3–5).** Search for the best products in the same category, and in an adjacent one.
- **Example queries:** "best <category> dashboard UI", "<category> SaaS landing page", "<competitor> product tour".
- **Read for:** information architecture, the primary action, how dense data is shown, how trust is earned.

**Round B: craft galleries (3–5).** Curated sites showcase high-craft web design, for example godly.website, awwwards.com, land-book.com, lapa.ninja, onepagelove.com, saaslandingpage.com.
- **For app UI:** look for product screenshots and teardowns. Some app-pattern libraries, such as mobbin.com, need a login; use them only if access is available.
- **Read for:** hero composition, section rhythm, typography pairings, motion moments, and the one device each site is remembered for.

**Round C: component and motion sources (2–4).**
- **Sources:** open component libraries and motion collections, for example ui.shadcn.com, magicui.design, ui.aceternity.com, motion-primitives.com, hyperui.dev, uiverse.io, and the Radix and Headless UI docs.
- **Read for:** interaction details such as animated borders, spotlight cards, marquee logos, number tickers, staggered reveals, command menus and slide-down navigation.

**Extract into the board** (one row per reference):

| Ref | URL | Pattern to borrow (not pixels) | Why it fits this brief | Licence / reuse note |
|---|---|---|---|---|

**Rules**
- **Borrow patterns, never identity.** Do not copy logos, brand colours, illustrations, photos or marketing text.
- **Code:** reuse it only when its licence allows (many are MIT; check the current licence on the site). Keep the attribution in a comment. Otherwise re-implement the pattern yourself.
- **Prefer original work:** re-implement the pattern inside the environment's constraints (§12). Usually this beats importing a library.
- **Synthesise:** finish research with a 5-line synthesis. What the best references share, what is overdone in the category, and the one opening this product can own.
- **Time-box:** research should take at most about 20% of the effort. Its output is decisions, not a gallery.

---

## 3. Design brief template (fill this in before building)

```
PRODUCT / SCREEN:     <what, for whom>
PRIMARY USER & JOB:   <who, what they must get done here>
PRIMARY ACTION:       <the one action this view exists for>
MODE / AMBITION:      <Showcase|Operate|Read> / <1–4>
PRODUCT TRUTH:        <brand colours, fonts, approved layout, real data source, words that must not change>
ART DIRECTION:        <name from §4 (+ optional second)> — because <audience reason>
SIGNATURE MOMENTS:    1) …  2) …  (3) …   (§4.2)
REFERENCES:           <3 strongest from the board + what each contributes>
DATA REALITY:         <real field names, longest/shortest values, empty/missing cases, counts>
STATES:               default · loading · empty · error · partial · no-permission · long text · many items
BREAKPOINTS:          1440 · 1024 · 768 · 390
CONSTRAINTS:          <environment limits from §12, performance, accessibility notes>
```

---

## 4. Art directions (choose one; blend two at most)

Each direction is a complete, coherent visual language. Mixing three or more makes noise.

| Direction | Feels like | Best for | Type | Colour | Depth & surface | Motion personality | Signature devices |
|---|---|---|---|---|---|---|---|
| **Precision Editorial** | a quality newspaper meets a design studio | B2B, government, finance, research, trust-heavy | Serif display (e.g. Fraunces, Newsreader, Instrument Serif) + clean sans body (e.g. Inter Tight, IBM Plex Sans, DM Sans) | Near-white paper, ink text, one deep accent | Thin rules, flat planes, almost no shadow | Slow, confident fades and line draws | Oversized numerals, column grids, hairline dividers, pull-quotes |
| **Midnight Luminous** | a premium AI or dev product at night | AI, data, developer, security | Geometric or grotesk sans (e.g. Sora, Space Grotesk, Manrope) + mono for data | Deep navy or near-black, one luminous accent, soft gradients | Glass panels with blur, inner borders, glow on focus | Aurora drift, spotlight hover, staggered reveals | Gradient mesh hero, glowing borders, grid-pattern backgrounds |
| **Clean Product Pro** | a best-in-class SaaS app | SaaS, internal tools, platforms | One excellent sans across everything (e.g. Inter, Figtree, Onest) | Neutral greys + one brand accent, used for meaning | Crisp 1px borders, layered soft shadows on overlays | Fast and precise (120–240 ms), sliding indicators | Product screenshots in the hero, bento feature grid, command menu |
| **Warm Human** | a friendly, trustworthy service | consumer, health, education, services | Rounded or humanist sans (e.g. Nunito Sans, Plus Jakarta Sans) | Warm neutrals (cream, sand), 1–2 soft accents | Soft large radius, gentle shadows | Gentle ease-out, small spring on success | Photography of people, illustrated empty states, testimonial cards |
| **Bold Kinetic** | a launch campaign | launches, events, creative, consumer brands | Heavy condensed or wide display (e.g. Bricolage Grotesque, Archivo Black) + simple body | Strong colour blocks, high contrast | Flat, graphic, few shadows | Big, energetic: marquees, text reveals, scroll-linked scale | Giant type, scrolling marquee, sticky storytelling |
| **Soft Tactile** | a calm, premium productivity tool | productivity, notes, planning, wellness | Friendly sans (e.g. Outfit, Plus Jakarta Sans) | Light layered greys, pastel accents | Stacked cards, soft multi-layer shadows, subtle gradients | Smooth, cushioned transitions (240–320 ms) | Floating UI fragments in the hero, layered cards, soft toggles |
| **Data Cockpit** | a mission-control dashboard | analytics, monitoring, operations, tenders/listings | Compact sans + tabular mono numbers | Calm neutral base; colour only for status and signals | Panels, strong grid, sticky headers | Minimal: state changes, number transitions, skeletons | Sparkline cells, KPI strip, split views, keyboard hints |
| **Brutal Minimal** | an honest, technical tool | developer tools, indie products | Monospace + grotesk | Black/white + one sharp accent | Hard borders, no shadows, square corners | Instant, snappy, no easing theatre | Visible grid, ASCII details, raw tables |

**If the product already has a brand,** keep its colours and fonts. Take only the *structure, depth, motion and devices* from the direction.

### 4.1 Avoid the "default look"
Things that make a UI read as generated: §13 lists them. Two to prevent upfront:
- **Default font with no reason.** Choose deliberately; Inter is fine only when the direction is Clean Product Pro and the type is set with care.
- **Purple-to-blue gradient on white plus three identical feature cards.** Use the direction's own devices instead.

### 4.2 Signature moments
A signature moment is the one thing a visitor remembers. Showcase pages need 1–3; Operate screens need 0–1, and that one is usually functional (e.g. a beautiful map or a satisfying filter transition). Everything else stays calm so the moments stand out.

| Moment | Good for | Recipe |
|---|---|---|
| Hero reveal: headline words rise in sequence, product visual floats in | Showcase hero | §8.1 + §7.3 stagger |
| Live data in the hero: a real number ticks up, a real list updates | data products | §8.6 count-up + real data |
| Sticky storytelling: visual pinned, steps scroll past and swap it | explaining a workflow | §8.9 |
| Bento grid with micro-demos in each tile | feature overviews | §8.10 |
| Spotlight / glow cards that follow the cursor | dark, techy directions | §8.7 |
| Logo or category marquee | social proof, breadth | §8.8 |
| Slide-down mega menu with rich preview | sites with many products | §8.2 |
| Interactive map or chart as the hero | geographic or analytical products | §8.12 |
| Satisfying state transition (filter → results morph) | Operate screens | §7 + §8.11 |

---

## 5. The design system (tokens before markup)

Write tokens as CSS variables (or one JS object). Never hard-code a value twice.

### 5.1 Colour
**Build a ramp of 11 steps per hue** (50–950) in OKLCH, so the steps look evenly spaced. Keep the hue fixed, set the lightness by the table, and keep chroma highest in the middle steps (roughly 400–700). Lower it toward the ends, or the light and dark tints look muddy.

| Step | Lightness (L) |
|---|---|
| 50 | 97.5% |
| 100 | 95% |
| 200 | 90% |
| 300 | 83% |
| 400 | 74% |
| 500 | 64% |
| 600 | 55% |
| 700 | 47% |
| 800 | 39% |
| 900 | 32% |
| 950 | 24% |

**Roles, not raw colours.** Components use only role variables.

| Role | Light | Dark |
|---|---|---|
| `--bg` page | neutral-50 or white | neutral-950 (or a tinted near-black like deep navy) |
| `--surface` cards | white | neutral-900 |
| `--surface-2` raised / hover | neutral-100 | neutral-800 |
| `--border` | neutral-200 | neutral-800 (or white at 8–10% opacity) |
| `--text` | neutral-900 | neutral-50 |
| `--text-muted` | neutral-600 | neutral-400 |
| `--accent` | accent-600 | accent-400/500 |
| `--accent-soft` (selected, chips) | accent-50/100 | accent-950 or accent at 15% opacity |
| `--success` `--warning` `--danger` `--info` | 600 steps | 400 steps |

**Rules**
- **Accent budget:** about 5–10% of the screen. Use it for the primary action, selection and key data, never for decoration everywhere.
- **Neutrals carry a hint of the brand hue** (chroma 0.005–0.02), so they feel designed rather than default grey.
- **Contrast:** text on background ≥ 4.5:1; large text (≥ 24px, or ≥ 18.66px bold) ≥ 3:1; UI boundaries and icons ≥ 3:1. Check every text and background pair.
- **Dark mode is designed, not inverted:**
  - lighter surfaces mean higher elevation;
  - reduce the saturation of large accent areas;
  - borders often replace shadows;
  - avoid pure #000 behind large areas, and avoid pure #fff for long text.
- **Status is never colour alone.** Pair it with a label or icon.

### 5.2 Typography
**Scale.** App screens use a ratio of about 1.125–1.2; Showcase uses about 1.25–1.333 with fluid display sizes.

| Token | App (px) | Showcase (px, fluid) | Line height | Tracking |
|---|---|---|---|---|
| `--fs-xs` | 12 | 12–13 | 1.4 | +0.01em |
| `--fs-sm` | 13–14 | 14 | 1.45 | 0 |
| `--fs-base` | 14–16 | 16–17 | 1.5–1.6 | 0 |
| `--fs-lg` | 18 | 18–20 | 1.45 | -0.005em |
| `--fs-xl` | 20 | 22–24 | 1.3 | -0.01em |
| `--fs-2xl` | 24 | clamp(28px, 3vw, 36px) | 1.2 | -0.015em |
| `--fs-3xl` | 30 | clamp(36px, 4.5vw, 56px) | 1.1 | -0.02em |
| `--fs-display` | — | clamp(44px, 7vw, 96px) | 1.0–1.05 | -0.03em to -0.04em |

**Rules**
- **Weights:** at most two weights per family on one screen, plus one for emphasis. Hierarchy comes from size, weight and colour together, not from size alone.
- **Measure:** body text 60–75 characters per line; data tables can run wider.
- **Numbers:** use `font-variant-numeric: tabular-nums` wherever numbers align (tables, KPIs, prices).
- **Headlines:**
  - use `text-wrap: balance`, and `text-wrap: pretty` for paragraphs;
  - never let a heading end with one orphan word if you can avoid it;
  - avoid all caps for long text. Small caps or uppercase labels are fine at 11–12px with +0.06–0.1em tracking.
- **Font loading:** the preferred font loads first, with a system stack after it:
  ```css
  font-family: "Chosen Font", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  ```
  If the web font fails to load, the layout must still look intentional.

### 5.3 Space and layout grid
- **Scale (4-point base):** 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128, 160.
- **Grouping:** space inside a group must be smaller than space between groups. That single rule fixes most "messy" layouts.
- **Section padding:**
  - Showcase: 96–160px vertical on desktop, 64–96px on mobile.
  - Operate: 16–32px between panels.
- **Containers:** max content width 1200–1280px (marketing) or full-width fluid with 24–32px gutters (apps). Text blocks are capped at about 680px.
- **Grid:** 12 columns on desktop, 8 on tablet, 4 on mobile. Gutters are 24px on desktop and 16px on mobile.
- **Alignment:** one left edge per section, and baselines that line up across cards.

### 5.4 Shape
- **Pick one radius personality:**
  - sharp: 4–6px;
  - soft: 10–14px;
  - round: 18–28px.

  Buttons, inputs and cards follow it, and pills use a full radius.
- **Nested corners:** inner radius = outer radius − padding (minimum 4px), so nested corners look concentric.

### 5.5 Depth (elevation)
Light comes from above. Use layered shadows: one tight and one soft, with low opacity.

```css
--shadow-1: 0 1px 2px rgb(15 23 42 / .06), 0 1px 1px rgb(15 23 42 / .04);              /* resting cards */
--shadow-2: 0 4px 12px -2px rgb(15 23 42 / .08), 0 2px 4px -2px rgb(15 23 42 / .06);    /* hover, raised */
--shadow-3: 0 16px 40px -12px rgb(15 23 42 / .20), 0 4px 12px -4px rgb(15 23 42 / .08); /* menus, popovers */
--shadow-4: 0 32px 80px -20px rgb(15 23 42 / .30), 0 8px 24px -8px rgb(15 23 42 / .12); /* modals, hero visuals */
--ring: 0 0 0 3px color-mix(in oklch, var(--accent) 35%, transparent);                  /* focus */
```

- **Dark mode:**
  - elevation comes from lighter surfaces plus a 1px border, for example `inset 0 1px 0 rgb(255 255 255 / .06)` as a top highlight;
  - shadows become deeper and wider, or disappear.
- **Glass:** use it only on top of rich backgrounds, with `backdrop-filter: blur(12–20px)` plus a semi-opaque surface (60–80%) plus a border. Keep text contrast at least AA even over the busiest part of the background.

### 5.6 Motion tokens

| Token | Value | Use |
|---|---|---|
| `--dur-1` | 120ms | hover, press, small colour changes |
| `--dur-2` | 180ms | dropdowns, tooltips, toggles |
| `--dur-3` | 240ms | panels, tabs, accordions, sheets (small) |
| `--dur-4` | 400ms | modals, large sheets, page-level changes |
| `--dur-5` | 600–800ms | scroll reveals, hero entrances (Showcase only) |
| `--ease-out` | `cubic-bezier(.16, 1, .3, 1)` | things entering, most UI |
| `--ease-in-out` | `cubic-bezier(.65, 0, .35, 1)` | things moving from A to B |
| `--ease-in` | `cubic-bezier(.4, 0, 1, 1)` | things leaving (keep short) |
| `--ease-spring` | `cubic-bezier(.34, 1.56, .64, 1)` | tiny playful confirmations only |

Exits are about 20–30% faster than entrances.

### 5.7 The token block (starting point)

```css
:root {
  /* colour roles: replace the values with the product's brand, or with ramps generated by §5.1 */
  --bg: #f8fafc; --surface: #ffffff; --surface-2: #f1f5f9; --border: #e2e8f0;
  --text: #0f172a; --text-muted: #475569;
  --accent: #2a4eb8; --accent-hover: #20409c; --accent-soft: #e7eaf5; --on-accent: #ffffff;
  --success: #15803d; --warning: #b45309; --danger: #b91c1c; --info: #0369a1;
  /* type */
  --font-display: "Fraunces", Georgia, serif;
  --font-sans: "Inter", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  /* space */
  --s-1: 4px; --s-2: 8px; --s-3: 12px; --s-4: 16px; --s-5: 24px; --s-6: 32px; --s-7: 48px; --s-8: 64px; --s-9: 96px;
  /* shape */
  --r-sm: 8px; --r-md: 12px; --r-lg: 16px; --r-xl: 24px; --r-full: 999px;
  /* depth: §5.5 */
  --shadow-1: 0 1px 2px rgb(15 23 42 / .06), 0 1px 1px rgb(15 23 42 / .04);
  --shadow-2: 0 4px 12px -2px rgb(15 23 42 / .08), 0 2px 4px -2px rgb(15 23 42 / .06);
  --shadow-3: 0 16px 40px -12px rgb(15 23 42 / .20), 0 4px 12px -4px rgb(15 23 42 / .08);
  /* motion: §5.6 */
  --dur-1: 120ms; --dur-2: 180ms; --dur-3: 240ms; --dur-4: 400ms; --dur-5: 700ms;
  --ease-out: cubic-bezier(.16, 1, .3, 1); --ease-in-out: cubic-bezier(.65, 0, .35, 1);
}
[data-theme="dark"] {
  --bg: #070e1d; --surface: #0f1b33; --surface-2: #14213c; --border: #22314f;
  --text: #e8eefc; --text-muted: #8fa1be;
  --accent: #4c87ff; --accent-hover: #6b9cff; --accent-soft: rgb(76 135 255 / .15); --on-accent: #06102a;
  --shadow-1: 0 0 0 1px rgb(255 255 255 / .04);
  --shadow-2: 0 8px 24px -8px rgb(0 0 0 / .5), inset 0 1px 0 rgb(255 255 255 / .05);
  --shadow-3: 0 24px 60px -16px rgb(0 0 0 / .65), inset 0 1px 0 rgb(255 255 255 / .06);
}
@media (prefers-reduced-motion: reduce) {
  :root { --dur-1: 0ms; --dur-2: 0ms; --dur-3: 0ms; --dur-4: 0ms; --dur-5: 0ms; }
}
```

The colour values above are an example (a navy-and-blue system). Always replace them with the product's real brand.

---

## 6. Composition

### 6.1 Hierarchy
- **One dominant element per view:** the headline, the primary KPI, or the main list. Run the squint test: blur your eyes, and the dominant element must still win.
- **Three levels of text emphasis, at most:**
  - primary: `--text`, strong weight;
  - secondary: `--text-muted`;
  - tertiary: smaller and muted.
- **Push secondary things down instead of pushing primary things up.** Lower the contrast of the less important; don't make everything bigger and bolder.
- **One primary button per view.** Others are secondary (outline or soft) or tertiary (text).

### 6.2 Showcase page architecture (pick and adapt)
```
1 NAV           logo · primary links (+ slide-down mega menu §8.2) · secondary CTA · primary CTA
2 HERO          eyebrow-free headline (≤ 10 words) · one sub-line (≤ 25 words) · 2 CTAs max · product visual / live data
3 PROOF         logos marquee §8.8 or 3 hard numbers from real data
4 VALUE         bento grid §8.10 (4–6 tiles, mixed sizes) — each tile one idea + a micro-demo
5 HOW IT WORKS  sticky storytelling §8.9 or 3 numbered steps
6 DEEP FEATURE  one feature shown big (screenshot / interactive component)
7 SOCIAL        testimonials with names, roles, photos (real only)
8 PRICING/CTA   clear plans or one strong closing CTA
9 FOOTER        organised link columns, legal, small brand moment
```

**Rhythm**
- Alternate dense and airy sections.
- Change the visual device between neighbouring sections, e.g. a grid, then a split, then a full-bleed visual.
- Keep **one** consistent container edge throughout.

### 6.3 Operate (app) architecture
```
┌ App bar: product · search (⌘K) · notifications · account ────────────────────────────┐
├ Sidebar nav (collapsible) ┬ Page header: title · one-line purpose · primary action ──┤
│                           ├ Toolbar: filters/chips · sort · view toggle · count ──────┤
│                           │ Content: table / cards / split list-detail               │
│                           │ Pagination or infinite load with "Showing x–y of z"     │
└───────────────────────────┴───────────────────────────────────────────────────────────┘
```

**Rules**
- **URL state:** filters, sort, page and view are kept in the URL.
- **Visible filters:** applied filters show as removable chips, plus "Clear all".
- **Density modes:** comfortable rows are 44–48px, compact rows 32–36px.
- **Sticky headers:** table headers stay in view; the first column is sticky on wide tables.
- **Previous results stay visible while new ones load,** with a subtle progress indicator and no layout jump.
- **Detail patterns:** split view on wide screens, full page on narrow ones.

### 6.4 Responsive behaviour
- **Design widths:** 1440, 1024, 768 and 390 px, and check 320 for breakage.
- **Change the layout at each breakpoint; don't just shrink it:**
  - sidebar → drawer;
  - table → stacked cards;
  - mega menu → full-height sheet;
  - three columns → one.
- **Touch targets:** at least 44 × 44 px on touch screens.

---

## 7. Motion system

### 7.1 Every animation needs a job
| Job | Example | Duration |
|---|---|---|
| **Feedback**: the system heard you | button press, toggle, copy "✓" | 120–180ms |
| **Orientation**: where did that come from or go | menu slides from its trigger, sheet from the edge | 180–240ms |
| **Continuity**: this is the same thing in a new state | tab indicator slides, a card expands into a detail | 240–400ms |
| **Attention**: look here (rarely) | new-alert pulse once, error shake once | ≤ 600ms, once |
| **Delight / story**: Showcase only | hero entrance, scroll reveals, marquee | 600–900ms |

If you can't name the job, remove the animation.

### 7.2 Rules
- **Animate cheap properties.** Use only `transform` and `opacity` (and `filter` sparingly). Never animate `width`, `height`, `top` or `left` in loops; for height, use the grid-rows technique (§8.4).
- **Origin:** menus and popovers scale or slide from their trigger. Set `transform-origin` to the side the trigger is on.
- **Distance:** 8–24px for entrances in UI; up to 40px for Showcase reveals. Big distances feel sluggish.
- **Stagger:** 40–80ms between siblings, with at most 6–8 items staggered; the rest appear together.
- **Never block input.** Animations never delay the user's next action, and nothing animates on every keystroke.
- **Reduced motion:** honour `prefers-reduced-motion: reduce`. Swap movement for an instant change or a short opacity fade, but keep state feedback (focus, selected, progress).
- **No infinite motion near text people read.** Loops longer than 5s (marquees, auras) need a pause control, or must pause on hover/focus, and they stop under reduced motion.
- **Scroll-linked effects stay subtle.** Parallax at most 10–20% offset; never hijack the scroll speed.

### 7.3 Choreography recipes (CSS, works everywhere)
```css
/* entrance */
@keyframes rise { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: none; } }
.rise { animation: rise var(--dur-5) var(--ease-out) both; animation-delay: var(--d, 0ms); }

/* stagger children: set --i on each child (0,1,2…) */
.stagger > * { animation: rise 600ms var(--ease-out) both; animation-delay: calc(var(--i, 0) * 60ms + 80ms); }

/* press feedback */
.pressable { transition: transform var(--dur-1) var(--ease-out), box-shadow var(--dur-2) var(--ease-out); }
.pressable:active { transform: scale(.98); }

/* hover lift for cards (pointer devices only) */
@media (hover: hover) {
  .lift { transition: transform var(--dur-3) var(--ease-out), box-shadow var(--dur-3) var(--ease-out); }
  .lift:hover { transform: translateY(-2px); box-shadow: var(--shadow-2); }
}

/* modern scroll-driven reveal where supported (progressive enhancement) */
@supports (animation-timeline: view()) {
  .scroll-reveal { animation: rise linear both; animation-timeline: view(); animation-range: entry 0% cover 30%; }
}

@media (prefers-reduced-motion: reduce) {
  .rise, .stagger > *, .scroll-reveal { animation: none !important; }
  .pressable:active, .lift:hover { transform: none; }
}
```

---

## 8. Component recipes (React, artifact-safe, no animation library)

Every recipe uses only React plus CSS. Paste the shared CSS (§8.0) once, and adapt the colours to the tokens.

### 8.0 Shared CSS
```css
@keyframes rise { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: none; } }
.reveal { opacity: 0; transform: translateY(18px); transition: opacity 700ms var(--ease-out) var(--d, 0ms), transform 700ms var(--ease-out) var(--d, 0ms); }
.reveal.is-in { opacity: 1; transform: none; }
.focus-ring:focus-visible { outline: none; box-shadow: var(--ring, 0 0 0 3px rgb(42 78 184 / .35)); }
.skeleton { background: linear-gradient(90deg, var(--surface-2) 25%, var(--surface) 37%, var(--surface-2) 63%); background-size: 400% 100%; animation: shimmer 1.4s ease infinite; border-radius: var(--r-sm); }
@keyframes shimmer { 0% { background-position: 100% 50%; } 100% { background-position: 0 50%; } }
@media (prefers-reduced-motion: reduce) { .reveal { opacity: 1; transform: none; transition: none; } .skeleton, .mm-item { animation: none; } }
```

### 8.1 Reveal on scroll
```jsx
import { useEffect, useRef, useState } from "react";

function Reveal({ children, delay = 0, as: Tag = "div", className = "" }) {
  const ref = useRef(null);
  const [inView, setInView] = useState(false);
  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) { setInView(true); return; }
    const io = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) { setInView(true); io.disconnect(); }
    }, { threshold: 0.15, rootMargin: "0px 0px -8% 0px" });
    io.observe(el);
    return () => io.disconnect();
  }, []);
  return (
    <Tag ref={ref} className={`reveal ${inView ? "is-in" : ""} ${className}`} style={{ "--d": `${delay}ms` }}>
      {children}
    </Tag>
  );
}
```
**Use** on section headings and cards, staggering with `delay={i * 60}`. **Don't** use it on table rows, form fields or anything the user needs instantly.

### 8.2 Slide-down mega menu (accessible)
```jsx
function MegaMenu({ label, products }) {
  const [open, setOpen] = useState(false);
  const [active, setActive] = useState(0);
  const wrapRef = useRef(null);
  useEffect(() => {
    if (!open) return;
    const onKey = (e) => { if (e.key === "Escape") setOpen(false); };
    const onDown = (e) => { if (wrapRef.current && !wrapRef.current.contains(e.target)) setOpen(false); };
    document.addEventListener("keydown", onKey);
    document.addEventListener("pointerdown", onDown);
    return () => { document.removeEventListener("keydown", onKey); document.removeEventListener("pointerdown", onDown); };
  }, [open]);
  const p = products[active];
  return (
    <div ref={wrapRef} className="mm">
      <button className="mm-trigger focus-ring" aria-expanded={open} aria-controls="mm-panel" onClick={() => setOpen((o) => !o)}>
        {label} <span className={`mm-chev ${open ? "up" : ""}`} aria-hidden="true">▾</span>
      </button>
      <div id="mm-panel" className={`mm-panel ${open ? "open" : ""}`} role="region" aria-label={label}>
        <div className="mm-inner">
          <ul className="mm-products" role="tablist" aria-orientation="vertical">
            {products.map((x, i) => (
              <li key={x.name}>
                <button role="tab" aria-selected={i === active} className={`mm-product focus-ring ${i === active ? "on" : ""}`}
                  onMouseEnter={() => setActive(i)} onFocus={() => setActive(i)} onClick={() => setActive(i)}>
                  <strong>{x.name}</strong><span>{x.tagline}</span>
                </button>
              </li>
            ))}
          </ul>
          <div className="mm-items" role="tabpanel" key={p.name}>
            {p.items.map((it, i) => it.href
              ? <a key={it.name} href={it.href} className="mm-item focus-ring" style={{ "--i": i }}><strong>{it.name}</strong><span>{it.desc}</span></a>
              : <div key={it.name} className="mm-item locked" aria-disabled="true" style={{ "--i": i }}><strong>{it.name}</strong><span>{it.desc}</span><em>Coming soon</em></div>
            )}
            {p.cta && <a href={p.cta.href} className="mm-cta focus-ring">{p.cta.label} →</a>}
          </div>
        </div>
      </div>
    </div>
  );
}
```
```css
.mm-panel { position: fixed; left: 0; right: 0; top: var(--nav-h, 64px); z-index: 50;
  visibility: hidden; opacity: 0; transform: translateY(-8px);
  transition: opacity var(--dur-2) var(--ease-out), transform var(--dur-2) var(--ease-out), visibility 0s linear var(--dur-2); }
.mm-panel.open { visibility: visible; opacity: 1; transform: none; transition: opacity var(--dur-3) var(--ease-out), transform var(--dur-3) var(--ease-out), visibility 0s; }
.mm-inner { max-width: 1120px; margin: 8px auto 0; display: grid; grid-template-columns: 260px 1fr; gap: 24px; padding: 20px;
  background: var(--surface); border: 1px solid var(--border); border-radius: var(--r-lg); box-shadow: var(--shadow-3); }
.mm-items { display: grid; grid-template-columns: repeat(2, 1fr); gap: 4px; align-content: start; }
.mm-item { padding: 12px; border-radius: var(--r-md); display: grid; gap: 2px; animation: rise 320ms var(--ease-out) both; animation-delay: calc(var(--i) * 30ms); }
.mm-item:hover { background: var(--surface-2); }
.mm-item span { color: var(--text-muted); font-size: 13px; }
.mm-item.locked { opacity: .6; }
.mm-chev { display: inline-block; transition: transform var(--dur-2) var(--ease-out); }
.mm-chev.up { transform: rotate(180deg); }
@media (max-width: 1023px) { .mm-panel { top: 0; bottom: 0; overflow-y: auto; } .mm-inner { grid-template-columns: 1fr; margin: 0; border-radius: 0; min-height: 100%; } .mm-items { grid-template-columns: 1fr; } }
```
**Behaviour checklist**
- Opens on click.
- Closes on Esc, outside click and route change.
- Hidden items are out of the tab order (`visibility: hidden`).
- Fixed positioning, so no parent `overflow` clips it.
- Becomes a full-height sheet on mobile.

### 8.3 Tabs with a sliding indicator
```jsx
function Tabs({ tabs, value, onChange }) {
  const refs = useRef([]);
  const [bar, setBar] = useState({ x: 0, w: 0 });
  useEffect(() => {
    const el = refs.current[tabs.findIndex((t) => t.id === value)];
    if (el) setBar({ x: el.offsetLeft, w: el.offsetWidth });
  }, [value, tabs]);
  return (
    <div className="tabs" role="tablist">
      {tabs.map((t, i) => (
        <button key={t.id} ref={(el) => (refs.current[i] = el)} role="tab" aria-selected={t.id === value}
          className={`tab focus-ring ${t.id === value ? "on" : ""}`} onClick={() => onChange(t.id)}>{t.label}</button>
      ))}
      <span className="tab-bar" style={{ transform: `translateX(${bar.x}px)`, width: bar.w }} aria-hidden="true" />
    </div>
  );
}
```
```css
.tabs { position: relative; display: flex; gap: 4px; border-bottom: 1px solid var(--border); }
.tab { padding: 10px 14px; color: var(--text-muted); font-weight: 500; }
.tab.on { color: var(--text); }
.tab-bar { position: absolute; left: 0; bottom: -1px; height: 2px; background: var(--accent); border-radius: 2px;
  transition: transform var(--dur-3) var(--ease-out), width var(--dur-3) var(--ease-out); }
```

### 8.4 Accordion with smooth height (no measuring)
```css
.acc-body { display: grid; grid-template-rows: 0fr; transition: grid-template-rows var(--dur-3) var(--ease-out); }
.acc-body.open { grid-template-rows: 1fr; }
.acc-body > div { overflow: hidden; }
```
```jsx
<button aria-expanded={open} aria-controls="faq-1" onClick={() => setOpen(!open)}>Question</button>
<div id="faq-1" className={`acc-body ${open ? "open" : ""}`}><div><p>Answer…</p></div></div>
```

### 8.5 Header that condenses on scroll, plus a progress bar
```jsx
function useScrolled(threshold = 8) {
  const [s, setS] = useState(false);
  useEffect(() => {
    const on = () => setS(window.scrollY > threshold);
    on(); window.addEventListener("scroll", on, { passive: true });
    return () => window.removeEventListener("scroll", on);
  }, [threshold]);
  return s;
}
// <header className={`nav ${scrolled ? "nav--scrolled" : ""}`}>…</header>
```
```css
.nav { position: sticky; top: 0; z-index: 40; padding: 18px 24px; transition: padding var(--dur-3) var(--ease-out), background var(--dur-3), box-shadow var(--dur-3); }
.nav--scrolled { padding: 10px 24px; background: color-mix(in oklch, var(--surface) 78%, transparent);
  backdrop-filter: saturate(1.4) blur(14px); box-shadow: 0 1px 0 var(--border); }
```

### 8.6 Count-up number (real values only)
```jsx
function CountUp({ value, duration = 1200, format = (n) => Math.round(n).toLocaleString("en-IN") }) {
  const ref = useRef(null);
  const [shown, setShown] = useState(0);
  useEffect(() => {
    if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) { setShown(value); return; }
    let raf, start;
    const io = new IntersectionObserver(([e]) => {
      if (!e.isIntersecting) return;
      io.disconnect();
      const tick = (t) => {
        if (start === undefined) start = t;
        const p = Math.min(1, (t - start) / duration);
        setShown(value * (1 - Math.pow(1 - p, 3)));   // ease-out cubic
        if (p < 1) raf = requestAnimationFrame(tick);
      };
      raf = requestAnimationFrame(tick);
    }, { threshold: 0.4 });
    if (ref.current) io.observe(ref.current);
    return () => { io.disconnect(); cancelAnimationFrame(raf); };
  }, [value, duration]);
  return <span ref={ref} style={{ fontVariantNumeric: "tabular-nums" }} aria-label={format(value)}>{format(shown)}</span>;
}
```
**Use** at most once or twice per page, in Showcase sections. Never animate years, prices in a table, or numbers inside an app's working views.

### 8.7 Spotlight card (cursor glow)
```jsx
function Spotlight({ children, className = "" }) {
  const onMove = (e) => {
    const r = e.currentTarget.getBoundingClientRect();
    e.currentTarget.style.setProperty("--x", `${e.clientX - r.left}px`);
    e.currentTarget.style.setProperty("--y", `${e.clientY - r.top}px`);
  };
  return <div className={`spot ${className}`} onPointerMove={onMove}>{children}</div>;
}
```
```css
.spot { position: relative; border: 1px solid var(--border); border-radius: var(--r-lg); background: var(--surface); overflow: hidden; }
.spot::before { content: ""; position: absolute; inset: 0; pointer-events: none; opacity: 0; transition: opacity var(--dur-3);
  background: radial-gradient(420px circle at var(--x, 50%) var(--y, 50%), color-mix(in oklch, var(--accent) 16%, transparent), transparent 45%); }
@media (hover: hover) { .spot:hover::before { opacity: 1; } }
```

### 8.8 Marquee (logos, categories)
```jsx
function Marquee({ items, speed = 40 }) {
  const row = [...items, ...items];
  return (
    <div className="marquee" style={{ "--speed": `${speed}s` }}>
      <div className="marquee-track">{row.map((x, i) => <span key={i} className="marquee-item" aria-hidden={i >= items.length}>{x}</span>)}</div>
    </div>
  );
}
```
```css
.marquee { overflow: hidden; mask-image: linear-gradient(90deg, transparent, #000 10%, #000 90%, transparent); }
.marquee-track { display: flex; gap: 48px; width: max-content; animation: marquee var(--speed) linear infinite; }
.marquee:hover .marquee-track, .marquee:focus-within .marquee-track { animation-play-state: paused; }
@keyframes marquee { to { transform: translateX(-50%); } }
@media (prefers-reduced-motion: reduce) { .marquee-track { animation: none; flex-wrap: wrap; width: auto; } }
```

### 8.9 Sticky storytelling
```jsx
function StickyStory({ steps }) {          // steps: [{ title, body, visual }]
  const [active, setActive] = useState(0);
  const refs = useRef([]);
  useEffect(() => {
    const io = new IntersectionObserver((entries) => {
      entries.forEach((e) => { if (e.isIntersecting) setActive(Number(e.target.dataset.i)); });
    }, { rootMargin: "-45% 0px -45% 0px" });
    refs.current.forEach((el) => el && io.observe(el));
    return () => io.disconnect();
  }, []);
  return (
    <section className="story">
      <div className="story-visual">
        {steps.map((s, i) => <div key={i} className={`story-frame ${i === active ? "on" : ""}`} aria-hidden={i !== active}>{s.visual}</div>)}
      </div>
      <ol className="story-steps">
        {steps.map((s, i) => (
          <li key={i} data-i={i} ref={(el) => (refs.current[i] = el)} className={i === active ? "on" : ""}>
            <h3>{s.title}</h3><p>{s.body}</p>
          </li>
        ))}
      </ol>
    </section>
  );
}
```
```css
.story { display: grid; grid-template-columns: 1.1fr 1fr; gap: 64px; }
.story-visual { position: sticky; top: 15vh; height: 70vh; }
.story-frame { position: absolute; inset: 0; opacity: 0; transform: scale(.98); transition: opacity 500ms var(--ease-out), transform 500ms var(--ease-out); }
.story-frame.on { opacity: 1; transform: none; }
.story-steps li { min-height: 60vh; display: flex; flex-direction: column; justify-content: center; opacity: .35; transition: opacity var(--dur-4); }
.story-steps li.on { opacity: 1; }
@media (max-width: 900px) { .story { grid-template-columns: 1fr; } .story-visual { position: relative; top: 0; height: 280px; } .story-steps li { min-height: auto; padding: 24px 0; opacity: 1; } }
```

### 8.10 Bento grid
```css
.bento { display: grid; grid-template-columns: repeat(6, 1fr); grid-auto-rows: 180px; gap: 16px; }
.bento > .tile { grid-column: span 2; border-radius: var(--r-xl); background: var(--surface); border: 1px solid var(--border); padding: 24px; overflow: hidden; position: relative; }
.bento > .tile.wide { grid-column: span 4; }
.bento > .tile.tall { grid-row: span 2; }
@media (max-width: 900px) { .bento { grid-template-columns: repeat(2, 1fr); } .bento > .tile, .bento > .tile.wide { grid-column: span 2; } }
```
**Rules**
- 4–6 tiles in mixed sizes; exactly one large hero tile.
- Each tile holds one idea: a heading (≤ 5 words), one line, and a visual or micro-demo, never a paragraph.
- Visuals bleed to the tile edge for depth.

### 8.11 Data table (Operate)
```jsx
function DataTable({ columns, rows, sort, onSort }) {
  return (
    <div className="table-wrap" role="region" aria-label="Results" tabIndex={0}>
      <table className="table">
        <thead><tr>{columns.map((c) => (
          <th key={c.key} scope="col" aria-sort={sort?.key === c.key ? (sort.dir === "asc" ? "ascending" : "descending") : "none"}
              className={c.numeric ? "num" : ""}>
            {c.sortable ? <button className="th-sort focus-ring" onClick={() => onSort(c.key)}>{c.label}<span aria-hidden="true">{sort?.key === c.key ? (sort.dir === "asc" ? " ↑" : " ↓") : " ↕"}</span></button> : c.label}
          </th>))}</tr></thead>
        <tbody>{rows.map((r) => (
          <tr key={r.id}>{columns.map((c) => <td key={c.key} className={c.numeric ? "num" : ""}>{c.render ? c.render(r) : r[c.key] ?? <span className="missing">Not published</span>}</td>)}</tr>
        ))}</tbody>
      </table>
    </div>
  );
}
```
```css
.table-wrap { overflow: auto; border: 1px solid var(--border); border-radius: var(--r-lg); background: var(--surface); }
.table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 14px; }
.table thead th { position: sticky; top: 0; background: var(--surface-2); text-align: left; font-weight: 600; font-size: 12px; letter-spacing: .04em; text-transform: uppercase; color: var(--text-muted); padding: 10px 14px; border-bottom: 1px solid var(--border); }
.table td { padding: 12px 14px; border-bottom: 1px solid var(--border); }
.table tbody tr { transition: background var(--dur-1); }
.table tbody tr:hover { background: var(--surface-2); }
.num { text-align: right; font-variant-numeric: tabular-nums; }
.missing { color: var(--text-muted); font-style: italic; }
```

### 8.12 Hero backgrounds (choose one)
```css
/* aurora: soft moving light, dark directions */
.aurora { position: absolute; inset: -20%; filter: blur(60px); opacity: .55; pointer-events: none;
  background: radial-gradient(40% 50% at 20% 30%, color-mix(in oklch, var(--accent) 60%, transparent), transparent 70%),
              radial-gradient(35% 45% at 80% 20%, rgb(56 189 248 / .45), transparent 70%),
              radial-gradient(45% 50% at 60% 80%, rgb(129 140 248 / .35), transparent 70%);
  animation: drift 18s var(--ease-in-out) infinite alternate; }
@keyframes drift { to { transform: translate3d(4%, -3%, 0) rotate(6deg) scale(1.05); } }
/* fine grid: technical, precise */
.grid-bg { position: absolute; inset: 0; pointer-events: none;
  background-image: linear-gradient(var(--border) 1px, transparent 1px), linear-gradient(90deg, var(--border) 1px, transparent 1px);
  background-size: 48px 48px; mask-image: radial-gradient(ellipse at 50% 30%, #000 30%, transparent 75%); }
/* noise grain for depth (inline SVG) */
.grain::after { content: ""; position: absolute; inset: 0; pointer-events: none; opacity: .06; mix-blend-mode: overlay;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>"); }
@media (prefers-reduced-motion: reduce) { .aurora { animation: none; } }
```

### 8.13 Feedback components
- **Toast:**
  - slides in from the corner nearest the action (`translateY(8px)` → 0, 240ms);
  - auto-dismisses after 4–6 s, but **not** for errors;
  - has a close button;
  - uses `role="status"`, or `role="alert"` for errors.
- **Skeletons:** match the final layout's shapes (title bar, 2 text lines, meta row). Show them after 150–300 ms to avoid a flash on fast loads.
- **Empty state:**
  - a short headline saying what is empty;
  - one line on why;
  - one action that fixes it;
  - an optional small illustration or icon in the direction's style.
- **Error state:**
  - what happened, in plain words;
  - whether the user's input is safe;
  - a "Try again" button;
  - never a raw code alone.
- **Modal / sheet:**
  - focus moves in on open, Esc closes, focus returns to the trigger on close;
  - the backdrop fades;
  - the panel rises 16px (modal) or slides from the edge (sheet).

---

## 9. Content is design

- **Real data first.** Use the product's real fields, real lengths and real edge cases: the longest title, a missing value, zero results, 10,000 results. Label any sample data as sample.
- **Missing values get words** ("Not published", "Not available"), never a lone dash, blank or 0.
- **Headlines:** concrete outcomes, not slogans. "Find tenders that match your business in seconds" beats "Unlock the future of procurement".
- **Buttons are verbs that say what happens:** "Save search", "Import tender", "Start free trial". Avoid "Submit" and "Click here".
- **One idea per section;** cut every sentence that repeats the heading. Showcase copy is typically 30–50% shorter after an edit pass.
- **Numbers on screen must be true and sourced.** No invented statistics, testimonials, logos or ratings.
- **Banned filler phrases:**
  - "unlock the power of", "seamless", "cutting-edge", "next-generation";
  - "revolutionise", "supercharge", "elevate your", "in today's fast-paced world";
  - "game-changer", "best-in-class" (unless proven), "leverage" as a verb;
  - "robust solution", "empower" as a sentence opener.
- **Placeholder names to avoid:** generic invented companies and people ("Acme", "John Doe") in shipped screens. Use realistic, domain-appropriate samples, labelled as samples.

---

## 10. Accessibility and performance (non-negotiable)

**Accessibility (WCAG 2.2 AA)**
- **Contrast:** text 4.5:1, large text 3:1, UI components and focus indicators 3:1.
- **Keyboard:** everything works with the keyboard. Visible `:focus-visible` rings, logical tab order, no traps, skip link on long pages.
- **Semantics:**
  - native elements first (`button`, `a`, `input`, `select`, `dialog`);
  - ARIA only to fill gaps;
  - menus have `aria-expanded`, tabs have `role="tab"`/`aria-selected`, sortable headers have `aria-sort`.
- **Targets:** at least 24 × 24 px with spacing (WCAG 2.5.8), and 44 × 44 px on touch-first layouts.
- **Content:** images have `alt`, or `alt=""` if decorative. Icons-only buttons have an `aria-label`. Form fields have visible labels; placeholders are not labels.
- **Motion:** respect `prefers-reduced-motion` (§7.2), and nothing flashes more than 3 times per second.
- **Language:** set the `lang` attribute; dates and numbers use the user's locale (e.g. `en-IN` grouping for Indian users).

**Performance**
- **Images:** give them width and height (no layout shift), lazy-load below the fold, use modern formats.
- **Animation:** use only `transform`/`opacity`; set `will-change` only during an animation, never globally.
- **Long lists:** paginate or virtualise beyond about 200 rows. Debounce search input by about 300 ms.
- **Fonts:** at most 2 families and 4 files. Use `font-display: swap` with a matched fallback.
- **Interaction speed:** the page stays usable at every moment; nothing waits on a decorative animation.

---

## 11. The quality gate (score honestly, then fix)

### 11.1 Must-pass (any failure = not done)
- [ ] Product truth respected: brand tokens, fonts, approved wording and real data unchanged.
- [ ] No text and background pair below its contrast minimum, in light **and** dark.
- [ ] Every interactive element has hover, focus-visible, active and disabled states.
- [ ] Loading, empty, error and long-content states are designed.
- [ ] Works at 1440, 1024, 768 and 390 px, with no horizontal scroll and no overlap.
- [ ] Keyboard path works end to end; Esc closes overlays; focus is visible.
- [ ] `prefers-reduced-motion` honoured.
- [ ] No invented numbers, testimonials, logos or claims.
- [ ] No item from the anti-pattern list (§13).

### 11.2 Score (0 = poor, 1 = basic, 2 = good, 3 = excellent)

| Dimension | What 3 looks like |
|---|---|
| Hierarchy | One clear dominant element per view; the squint test passes |
| Typography | Deliberate pairing, a real scale, tight display tracking, comfortable measure |
| Colour | Role-based, restrained accent, polished dark mode, accessible |
| Spacing & rhythm | Consistent scale, clear grouping, alternating section rhythm |
| Depth | Elevation tells the story (resting, raised, overlay); light is consistent |
| Motion | Every animation has a job; timing tokens used; choreography feels authored |
| Content realism | Real data, real lengths, edge cases handled, concise copy |
| Responsiveness | Each breakpoint is re-composed, not just shrunk |
| Accessibility | Beyond the must-pass: semantic, labelled, comfortable targets |
| Signature | At least one memorable, on-brief moment (Showcase); a satisfying core interaction (Operate) |

**Targets:**
- **Ambition 2:** at least 22/30, nothing below 2 in Hierarchy, Content or Accessibility.
- **Ambition 3–4:** at least 25/30, no dimension below 2.

### 11.3 Three quick tests
1. **Squint test:** blur your eyes. Is the most important thing the most visible?
2. **5-second test:** after 5 seconds, can a newcomer say what this is and what to do next?
3. **Swap test:** if you swapped the logo for a competitor's, would anything still feel unique? If not, strengthen the signature moment.

### 11.4 Review output format
For each finding: `ID · severity (P0 blocker / P1 major / P2 minor / P3 polish) · where · problem · rule § · fix`. Order them most severe first, and end with the score table and the must-pass result.

---

## 12. Environment playbooks

### 12.1 claude.ai artifacts (single file, sandboxed)
**Work within these limits** (observed behaviour; confirm at the start if unsure, and design so the page still works if a capability is missing):
- **Format:** one React component (default export) or one HTML file.
- **Libraries:** import only what the artifact runtime provides, typically `react`, `lucide-react` (icons), `recharts`, `d3`, `three`, `lodash` and shadcn/ui components. **Do not assume an animation library is available;** all motion in this skill is plain CSS and browser APIs, so nothing is lost.
- **Tailwind:** usually only its standard utility classes are available, so arbitrary values (e.g. `h-[612px]`) may not work. **Put custom values in a `<style>` block** inside the component and use semantic class names; that also keeps the tokens in one place.
- **Storage:** browser storage (`localStorage`, `sessionStorage`) is not available. Keep state in React.
- **External resources** (web fonts, images) may be blocked. Always give a strong system-font fallback, and draw visuals with CSS, SVG or inline data so the page looks complete without them.
- **Visual check:** you usually cannot see the render. Run the gate in §11 against the code, say so, and ask the user to paste a screenshot for the next cycle.

**Artifact skeleton**
```jsx
import { useEffect, useRef, useState } from "react";
import { Search, ChevronDown } from "lucide-react";

const CSS = `
  /* 1. tokens (§5.7)   2. shared CSS (§8.0)   3. component CSS (§8.x)   4. responsive + reduced motion */
`;

export default function App() {
  const [theme, setTheme] = useState("light");
  return (
    <div data-theme={theme} style={{ background: "var(--bg)", color: "var(--text)", fontFamily: "var(--font-sans)", minHeight: "100vh" }}>
      <style>{CSS}</style>
      {/* NAV (§8.2/§8.5) → HERO (§6.2) → sections … */}
    </div>
  );
}
```

### 12.2 Real repositories (Claude Code, Cursor, IDE agents)
- **Read before writing:**
  - the stack: framework, styling system, component library, existing tokens;
  - **extend the existing design system;** never add a parallel one.
- **Motion libraries:** you may install a motion library (e.g. Motion / Framer Motion, or GSAP for complex timelines) if the project allows dependencies. Keep the CSS recipes as the default for simple cases.
- **Verify visually** when you can: run the app, take screenshots with a browser tool or Playwright at the four widths in light and dark, compare against the brief, then fix.
- **Run checks:** lint, type checks and accessibility checks (e.g. axe) where available. Never claim a check ran if it didn't.

### 12.3 Plain HTML / CSS / JS
- **Structure:** the same tokens and recipes. Convert the JSX recipes to small vanilla JS functions; IntersectionObserver and event listeners work the same way.
- **Delivery:** one HTML file with `<style>` and `<script defer>` is fine for prototypes.

---

## 13. Anti-patterns (nothing on screen may match)

**Visual**
- Purple/blue gradient on white plus three identical icon cards, the "template look".
- Everything centred; every section the same height and layout.
- Grey text on grey background; light grey placeholder used as the only label.
- Random radius values; shadows on everything; heavy borders and shadows together.
- More than one accent colour competing; neon on neon.
- Emoji used as icons in a professional product.
- Stock-photo people with laptops; fake dashboards with meaningless charts.

**Motion**
- Everything fades up on scroll, including tables and form fields.
- Bouncy springs on serious, data-heavy UI.
- Long entrances (> 1 s) that delay content.
- Animating layout properties (width, height, top).
- Infinite animations near reading text with no pause.
- Ignoring reduced motion.

**Content**
- Invented metrics ("10x faster", "99% accuracy") without a source.
- Lorem ipsum, "John Doe", round fake numbers.
- Headlines that are slogans; paragraphs that repeat the heading.
- "Coming soon" items that look clickable.

**Interaction**
- Menus clipped by `overflow: hidden` parents.
- Hover-only actions with no keyboard or touch equivalent.
- Modals that trap focus forever or lose it on close.
- Filters, sort or tabs not reflected in the URL (apps).
- Detail data fetched or opened automatically when the product meters or charges for it.

---

## 14. Prompt starters (for the person using this skill)

- **Redesign:** "Use the ui-mastery skill. Ambition 3. Redesign <screen> for <audience>. Product truth: <brand, fonts, data, words that must not change>. Research first, show me the brief and art direction, then build."
- **App screen:** "Use ui-mastery in Operate mode, ambition 2. Build <list/detail/dashboard> with real sample data shaped like <fields>. All states, URL state, keyboard support."
- **Review:** "Use ui-mastery to review this UI. Run the quality gate, list findings in the review format, then fix P0–P1."
- **Next cycle:** "Here is a screenshot of the current render. Run §11 again and fix what fails."

---

## 15. Final hand-off (always end with this)

1. **Design brief** (§3), filled in.
2. **Reference board,** 6–12 rows, or a note that no web access was available.
3. **Tokens** block.
4. **The build:** code, or the artifact.
5. **Gate result:**
   - the must-pass checklist, all ticked or explained;
   - the score table with the total;
   - which checks were seen visually and which were reviewed from code only.
6. **Next improvements:** the 3 highest-impact changes for the next cycle.
