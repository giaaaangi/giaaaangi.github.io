# Portfolio Mockup — Shared Content Spec

Source of truth for ALL mockup variants. Every mockup is a **single standalone HTML file** in `mockup/` and must use the exact content skeleton below (verbatim copy unless a variant brief says otherwise), styled per its own variant.

---

## 1. Identity

- **Name:** Gianluigi
- **Role line:** Fullstack Developer · Game Programmer · Technical Artist
- **Tagline:** "I ship web apps and games. Sometimes both at once."
- **Language:** English
- **Site:** personal portfolio, single scrolling page with anchor nav.

## 2. Design tokens (shared)

```css
--bg:          #0a0a0f;   /* page background, near-black */
--bg-2:        #12121a;   /* alternating section background */
--surface:     #1a1a26;   /* cards / panels */
--violet:      #8b5cf6;   /* primary accent */
--violet-light:#a78bfa;   /* hover / highlights */
--violet-deep: #7c3aed;   /* depth / shadows */
--text:        #e6e6f0;
--muted:       #9494ad;
--gold:        #fbbf24;   /* OPTIONAL sparse accent (coins, stars, highlights) */
--green:       #4ade80;   /* OPTIONAL sparse CRT-phosphor accent (terminal prompts) */
```

- **Font:** VT323 (Google Fonts) everywhere. `font-family: 'VT323', monospace`.
  - VT323 renders small: body text ≥ 18–20px, hero heading 64–120px (clamp).
  - Liberty variants MAY add at most ONE complementary display font if the concept demands it.
- **Vibe:** modern, dark, retro (CRT + pixel), personality-first. Electric violet on near-black.

## 3. Content skeleton (use verbatim)

### Nav
Logo: `G.` (or `GL`) + items: `ABOUT · TIMELINE · PROJECTS · GAMES · CONTACT`
Nav treatment is per-variant (sticky top bar or variant-specific).

### Hero (`#home`)
- H1: `GIANLUIGI`
- Role line: `FULLSTACK DEVELOPER · GAME PROGRAMMER · TECHNICAL ARTIST`
- Tagline: `I ship web apps and games. Sometimes both at once.`
- CTAs: `VIEW PROJECTS` (→ #projects) and `GET IN TOUCH` (→ #contact)
- Optional per-variant eyebrow/boot text above H1 (e.g. `> BOOTING PORTFOLIO...`).

### About (`#about`)
Heading: `ABOUT` (variant may flavor it, e.g. `> cat about.txt`)
Body (3 short paragraphs):

> Ciao! I'm Gianluigi — an Italian developer with a split heart: the web and games.
>
> By day I build fullstack apps with TypeScript and Node. By night I'm in Unity or Godot, making pixels move and shaders misbehave.
>
> I believe good software should feel like a game worth playing — so I build both.

### Timeline (`#timeline`)
Heading: `TIMELINE` (variant may flavor it, e.g. `QUEST LOG`)
4 entries (year range · title · org · one-line description):

| Years | Title | Org | Description |
|---|---|---|---|
| 2024 — NOW | Senior Fullstack Developer | Studio Nucleo | SaaS platforms in TypeScript, Node & Postgres. Weekends still belong to game jams. |
| 2022 — 2024 | Game Programmer & Technical Artist | PixelFoundry | Gameplay systems, shaders and tooling in Unity. Shipped two titles, prototyped a dozen more. |
| 2020 — 2022 | Fullstack Developer | WebCraft Agency | Client web apps and APIs — plus the internal game prototype that refused to die. |
| 2016 — 2020 | Indie Beginnings | — | First GameMaker project, first jam, first all-nighter debugging a flickering sprite. |

### Projects (`#projects`) — web/fullstack
Heading: `PROJECTS`
3 cards, each: title, one-line description, stack tags, links (GitHub / Live demo as noted):

1. **Nimbus Dashboard** — Realtime analytics SaaS with live charts and alerting.
   Stack: `TypeScript` `Node.js` `React` `PostgreSQL` — Links: GitHub, Live demo
2. **ForgeAPI** — Developer-first API toolkit: CLI, interactive docs, instant playground.
   Stack: `Go` `Redis` `Docker` — Links: GitHub
3. **Trackr** — Offline-first collaborative habit tracker with CRDT sync.
   Stack: `Vue` `IndexedDB` `CRDTs` — Links: GitHub, Live demo

### Games (`#games`) — itch.io showcase (THE differentiator section)
Heading: `GAMES` (variant may flavor it, e.g. `CARTRIDGE SHELF` / `GAME JAM ARCADE`)
4 cards. Each card MUST have:
- a **pixel-art thumbnail placeholder** (CSS box-shadow pixel art or small inline SVG scene — NO external images, NO emoji)
- title, one-line description, engine + role line, status tag
- links: `itch.io` and `Trailer` (and `Devlog` where noted)

1. **Void Lander** — Co-op space-salvage roguelike. Loot, upgrade, don't die together.
   `Unity · C# · Game programmer & TA` — Status: `JAM RELEASE` — note: Ludum Dare 2025, 3rd place
2. **Pixel Knights** — Local co-op action platformer with shared-screen chaos.
   `Godot · GDScript · Solo dev (code, art, audio)` — Status: `IN DEVELOPMENT`
3. **Neon Drift** — Synthwave racing prototype chasing the perfect drift feel.
   `Unreal · C++ / Blueprints · Gameplay + shader VFX` — Status: `PROTOTYPE`
4. **Spellforge TD** — Tower defense where you craft spells from node-based combos.
   `Unity · C# · Technical artist` — Status: `WIP JAM PROTOTYPE` — Links also: Devlog

### Contact (`#contact`)
Heading: `LET'S BUILD SOMETHING`
Sub: `Got a project, a jam team, or just want to argue about pixel art? My inbox is open.`
Non-functional form: `NAME`, `EMAIL`, `MESSAGE` fields + submit button (label may be flavored per variant, e.g. `INSERT COIN → SEND`).
Form must have visible labels, focus states. No backend.

### Footer
`© 2026 Gianluigi — built with pixels & coffee`
Plus hidden interactions (see §5). Keep footer minimal.

## 4. Required sections & structure

All variants include, in this order: **Hero → About → Timeline → Projects → Games → Contact → Footer**, with working anchor navigation. Single scrolling page.

## 5. Easter eggs (REQUIRED in every mockup, flavor adapted per variant)

1. **Konami code** (`↑↑↓↓←→←→BA`) → full-screen secret overlay with variant-flavored payoff (e.g. `TRUE ENDING UNLOCKED`, fake stats, ASCII art, boot screen). Closable via ESC / click / button.
2. **Logo/name hover glitch** — hovering the logo or H1 triggers a short glitch effect.
3. **Hidden pixel cat** — a tiny clickable pixel cat somewhere (e.g. footer) that reacts on click (speech bubble / counter / sound-less meow text).
4. **One more hidden clickable** — e.g. a tiny pixel heart in the hero that shows a `HP +1` toast when clicked. Discoverable but not obvious.

## 6. Motion & sound rules

- CSS animations + light vanilla JS allowed and encouraged: typewriter effect, hover glitches, scroll-reveal (IntersectionObserver), subtle parallax.
- **No audio at all** (no autoplay, no SFX).
- Respect `prefers-reduced-motion: reduce` — disable heavy animations/parallax/scanline motion.

## 7. Technical constraints (ALL variants)

- **One standalone `.html` file.** Inline `<style>` and `<script>`. Only external dependency: Google Fonts `<link>` for VT323 ( liberty variants: + max 1 font).
- No frameworks, no build step, no external images/audio/CDN scripts. All visuals via CSS / inline SVG / canvas.
- Desktop-first (design at ~1440px), **basic mobile sanity**: everything stacks cleanly below 768px, no horizontal scroll, tap targets OK.
- Accessibility: semantic landmarks (`nav`, `main`, `section`, `footer`), visible focus styles, form labels, `aria-hidden="true"` on decorative art.
- Wrap every placeholder content block in an HTML comment marker: `<!-- SWAP: ... -->` so content can be replaced later.
- Smooth-scroll anchor navigation.

## 8. Anti-slop hard rules

- ❌ No gradient-mesh / aurora hero backgrounds. ❌ No floating 3D blobs. ❌ No emoji as icons or decoration. ❌ No lorem ipsum. ❌ No generic "AI portfolio" layout clichés.
- ✅ Personality comes from: hand-crafted pixel details (CSS box-shadow pixel art icons/decor), deliberate retro mechanics (terminals, cartridges, HUDs, dialogs), playful micro-copy, hidden interactions, imperfect hand-placed details.
- Icons: tiny hand-made pixel art (CSS/SVG) only.

## 9. Quality bar

- Complete, polished, "shippable-looking" — every section fully built, nothing stubbed or half-done.
- No broken layout at 1440px wide or 390px wide.
- The file must work by simply opening it in a browser (double-click), online or offline (fonts degrade to monospace gracefully offline).