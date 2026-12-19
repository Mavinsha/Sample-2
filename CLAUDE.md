# K7 CyberSecurity — homepage design samples

Each sample is a homepage design concept for K7 Seventh Sense, built as a single
self-contained HTML file so the team can open it and compare.

## Content sources
- Homepage copy: "Enterprise Website Content – V23.0 – Home Page – 20.11.2026" (docx).
- Navigation: "Navigation menu v22.5" (docx). Platform, Solutions and Services are
  mega-menus; Partners, Resources, Why K7 and About Us are dropdowns; Support is a link.
- Use the copy exactly as written (fix obvious typos only). Testimonials, the AMTSO
  award image and the report image are placeholders until real assets arrive.

## Rules for every sample
- **Pass `_shared/QUALITY-CHECKLIST.md`** (AI tells, typography, buttons/nav,
  behaviour, content, performance/accessibility) before delivering any section.
- **Motion:** apply `_shared/MOTION-PRINCIPLES.md` when building or revising any UI
  interaction or animation (UI motion under 300ms, frequent actions ~150ms or none,
  interruptible, reduced-motion fallback).
- **No arrows on buttons** — text-only buttons, including carousel controls
  ("Previous" / "Next") and "Learn More" links.
- **Fully responsive, no empty side space on wide screens.** Content runs edge to edge
  with a fluid gutter (`--gut: clamp(16px, 4.4vw, 112px)`), never a fixed max-width
  container. Above 1760px the page scales up with `html { zoom }` steps (`--z` holds
  the factor; divide any `vh`-based heights by it). Check 390px, 1440px and 2560px, plus short laptop screens (1366x657, 1280x600) where pinned
  panels must fit their content,
  with no horizontal scroll at any width.
- **Interactive.** Every sample includes the shared layer in `_shared/`
  (scroll reveals, reading-progress bar, magnetic buttons, count-up stats, swipeable
  autoplay carousel) plus interactions specific to its own concept.
  Respect `prefers-reduced-motion`.
- Each sample gets a unique concept name and must not look like a generic template.
- A reference image from the user sets the **theme only** (palette, materials, mood).
  Hero visuals and imagery must express K7's own content (Seventh Sense, endpoint to
  SOC, the infrastructure it protects), not the reference's subject matter.
- Hero: H1 is "K7 Seventh Sense"; "Unified Endpoint-To-SOC Security Platform" sits
  beneath it. Keep section headings (e.g. "Beyond The Obvious") in their sections.
  Exception: Sample 03 (Ownerboard) leads with the accountability line "One
  Accountable Partner. Endpoint To SOC." at the user's request.
- Keep glow restrained: no heavy bloom, halos or neon on everything.
- Logo: use the official files in `_shared/brand/` (`k7-logo-white.svg` on dark
  backgrounds, `k7-logo.svg` on light). The footer shows the logo with the line
  "Security That Answers To You" beneath it.
- Navigation: Platform, Solutions and Services are full-width mega-menus; Partners,
  Resources, Why K7 and About Us open as full-width horizontal panels (items laid out
  side by side), not narrow vertical lists.
- Autoplay and other scripted actions must not fire synthetic clicks that close menus.
- Every design is standalone, including versions such as "V2": its own folder,
  source and build (e.g. `sample-03-ownerboard-v2/`). Never derive one sample from
  another at build time; copy and then edit.
- File naming: `sample-NN-<name>/Sample NN · <Name> - Index.html`.
- Treat every page as final copy: no "placeholder", "illustrative" or "image to be
  supplied" labels, and no sample name or tag anywhere in the page (Sample 03 onward;
  the folder and file name identify the sample).
- Do not publish these pages as claude.ai artifacts (they carry K7 branding);
  deliver the HTML file.

## Per-sample notes
- Sample 06: typography comes from `sample-06/_src/typography.css` (Archivo; H1 wide
  112%, weight 800, tight; H2/H3/H4 normal width, weight 600; body 17px / 1.6;
  eyebrow 13px uppercase +0.12em). Built one section at a time: add or change only
  the section under review.
  Dark theme; accent is the K7 logo orange #EC6A23, used solid only (no translucent
  orange washes or glows over the dark background, which read as brown). Sharp edges
  everywhere (no rounded corners).
- Sample 07: same as Sample 06 but rounded corners are allowed. Navigation is a
  layered push-down drawer at the user's request (exception to the mega-menu rule):
  colour layers drop in, the page pushes down to reveal the links (pane per top-level
  item on desktop, accordion on mobile). No Menu button on desktop (header items open
  the drawer; mobile keeps an icon trigger). The drawer's own bar repeats the header
  layout (logo, tabs, Support icon, Request Trial, X) so items stay in place; the pushed
  header hides its contents. Support is a headset icon next to Request Trial, not a text
  item. Primary buttons are plain orange pills (no arrow, no pop-out) on every screen.
  Outline buttons fill orange on hover/press. Footer tagline spans the logo's width.
  Keep motion quick and low friction: no effect may delay a click or navigation. Pinned sections
  stay short (total hold about 4.5 screens) so touch, keyboard and scrollbar users are not slowed;
  section content starts as its panel arrives, so any stop shows content, not just a heading.
  Mobile/tablet (<1024px): the hero laptop is a
  faded backdrop at 20% opacity behind the copy; capabilities, buck vendors and research stats are
  swipe rows; modules use Core/Add-ons tabs with a pinned trial bar; operations shows four items
  plus "Show all"; footer columns fold into an accordion on phones.

## Build notes
- The environment's network blocks cdn.jsdelivr.net and unpkg.com but allows npm.
  Bundle libraries into the file instead of linking a CDN
  (see `sample-02-emberglass/_src/build.mjs`, which inlines three.js and Lucide icons).
- SEO: copy must be in the delivered HTML, not only generated by JavaScript. Sample 07 builds
  content blocks with `fill()` and its `build.mjs` prerenders them into the file with Playwright;
  check with JavaScript disabled that all copy and links are present.
