# NEO TOKYO — Cyborg Jungle design language

The reference for every build of this site. Tokens live in `src/styles/tokens.css`;
this document explains what they are for and the rules for using them.

## Concept

**Neo-Tokyo cyber Bauhaus.** A black ground, cream ink and Bauhaus spot colours used as accents,
with vertical katakana and kanji, as on a wall of retro Japanese type posters.
Analog video shows up as TV-set frames, colour bars and signal glitches: misregistered type,
RGB-split images, slices of picture slipping sideways.

It sits between the site's first version (cyber HUD on black) and its second (Japanese print on
paper): the darkness and glitch of the first, the print graphics and restraint of the second.

**Old film, calm grainy colour** (December 2026, from the artist's references: blurred letterforms on
film, grainy gradient posters). Organic, calm, not slick. The ground is black, like
the dark between frames of an old film: faint grain, a few specks of dust and two hairline scratches
that jitter slowly, all subtle and *behind* the content. Contours are never drawn lines: they are
soft clouds of colour dithered by fine grain, like a grainy gradient print (card edges, the bar beside
a title, the channel rings). One colour per card, its channel colour toned dark, never a rainbow;
each card gathers its glow on a different side (`--spot`), so the wall does not repeat. Rules fade out at
their ends. Text stays as it is: soft magenta and teal fringes on titles, no neon.

| Source | What we take |
|---|---|
| Constructed kanji posters (black, cream, red dots) | Heavy display type, red/cream on black, Japanese set vertically |
| Retro poster grids (coral, teal, yellow, violet on black) | Black poster cards, accent colour by channel |
| Blurred letterforms on film, halftone posters, old paper | Film grain and dust on the black ground, soft single-colour grainy contours, soft colour fringes, dotted rules |
| Soft phosphor green | Mint as the accent: labels, focus, small highlights |
| Vertical poster type | Katakana and Japanese names set vertically (`tategaki`) |
| The artist's own CRT work | Glitches, on images and display type only |

**Rules of restraint:** the only thing laid over the whole page is the light film grain (`html::after`,
asked for by the artist, December 2026); no other filter or overlay. Glitches live on images and
display type. No blue HUD, crosshair, timecode or boot screen.

## Colour

Dark only, by design.

| Token | Hex | Role |
|---|---|---|
| `--void` | `#0b0a09` | Black film ground: page background; ink on filled controls. |
| `--panel` | `#15130f` | Raised dark surfaces, dark poster card (solid: the film texture stays on the ground). |
| `--cream` | `#ebe2cc` | Paper cream: text, TV bezels. |
| `--cream-soft` | `#a69d90` | Secondary text and labels (7:1 on void). |
| `--rule` | cream at 18% | Faint rules; the menu rules fade out at both ends, dotted under section headings. |
| `--red` | `#df7290` | Faded pink: signal dot, Installation channel. |
| `--mint` | `#8fe3c4` | Soft phosphor green: small labels, focus ring, katakana under the logo. |
| `--teal` `--mustard` `--plum` `--lime` | `#62b3aa` `#d6cb6c` `#9184d4` `#c4c766` | Spot colours faded like old print (teal, yellow, violet, olive): channels and cards. |
| `--glitch-a` `--glitch-b` | pink, teal at 50% | The two colour fringes (titles, bezels, screen sides). |
| `--bleed` `--bleed-blur` | 2px, 4px | How far a fringe shifts and how soft it is. |
| `--grain-mask` | noise mask | Laid over a blurred colour, dithers its fade into fine grain (card contours, title bars, channel rings, dots). |

Channel colours: ① Image mustard · ② Video teal · ③ Installation red · ④ About plum.

**Card accents** follow the work's channel, so the colour says what it is: Image `--ch-image` (mustard),
Video `--ch-video` (teal), Installation `--ch-installation` (red). Cards stay black; the accent
appears only on the card's 2px edge, the bar beside the title and the vertical katakana, the same
colour as the katakana on the work's own page.

## Type

| Token | Face | Role |
|---|---|---|
| `--font-logo` | **Aliens Among Us** (Darrell Flood) | The CYBORG JUNGLE logo only. Personal-use licence. |
| `--font-display` | Dela Gothic One | Titles, Japanese display (katakana, channel names), counters. Uppercase Latin. |
| `--font-pixel` | DotGothic16 | Labels and readouts: meta lines, counts, the katakana name. Dot-matrix, Latin + Japanese. |
| `--font-text` | Zen Kaku Gothic New (Latin) | Body text. |

Japanese faces load only the subsets the page uses (unicode-range), so phones fetch a few small files.

## Shapes and marks

- **Logo** — `CYBORG JUNGLE` in Aliens Among Us, plain white (`#fff`) on black, **no effects**.
  The large version sits on two lines at line-height 1.15 (the face's capitals fill 1.03em and
  collide at tighter leading), with `サイボーグ・ジャングル` in mint DotGothic16 under it.
  The app icon, favicon and launch screen use the same white-on-black logo, traced from the font.
- **TV pictogram** (`.tv`) — 5px cream bezel (void on cards), 20px corners. The bezel's colour runs
  slightly, pink left, teal right. *Inside* the screen only: film grain, faint scanlines, a vignette
  and colour fringes creeping in from the sides.
- **Poster card** — a work: a dark panel with feathered edges over a soft cloud of colour (`::before`: the channel colour mixed dark with `--void`, a dim even haze plus a radial glow at a per-work `--spot` chosen from the slug, blurred, dithered by `--grain-mask`), so the contour dissolves into the black; on hover the cloud swells, katakana with a slight glow, title with a fine pink/teal fringe, the title bar fading out at both ends, TV screen, vertical pixel katakana (DotGothic16) in the
  accent down the right edge, compact English title (0.95rem) beside an accent bar, pixel meta line.
- **Tategaki** (`.tategaki`) — vertical Japanese: work titles in katakana, channel names
  (画像 映像 展示 紹介), 紹介 on About.
- **Circled numbers** — ① ② ③ ④ for channels, each in a soft grainy ring of its colour (no drawn circle); the current channel's ring fills into a grainy disc.
- **Channel disc** — big filled circle with the channel number.
- **Dimension line** — `← 4:3 →` under a work's screen.
- **Hero title** — under the home hero screen, off the picture: a pink dot, "Now showing" in mint
  pixel type, the work's title in display type. Never a bar over the picture.
- **Film ground** — `body::after`, fixed *behind* the content (z-index -1): faint grain, a few dust
  specks and two hairline scratches that jitter in steps, with a slight flicker. Subtle; still under
  reduced motion.
- **Film grain** — `html::after`, fixed *over* everything, never takes taps: grey grain
  (`--film-grain`, strength `--film-grain-strength`, 0.11) with light and dark specks, which lifts the
  black slightly so it reads washed out, like a projected print, and makes images and type crunchy.
  Jitters in steps; still under reduced motion.
- **Fading rules** — section, footer and step rules use `border-image: var(--rule-fade) 1`, fading
  out at both ends.
- **Channel disc** — the big number on a channel page sits in a soft grainy glow of its colour.
- **Work titles** — break between words, never inside one: the type shrinks to fit the longest word
  (`--chars`, container units).
- **Current channel** — a soft wash of its colour fading to the tab's edges, number in a filled disc.

## Glitch

| Where | Effect |
|---|---|
| Display type | `.glitch-type`: pink left / teal right text-shadow (`--bleed` offset, `--bleed-blur` blur). |
| Hero image | Every 6 s two slices of the picture slip sideways and split into RGB for ~0.4 s. |
| Slideshow cut | Each new frame lands with a 0.18 s RGB-split jolt. |
| Card hover (desktop) | Card lifts onto an offset block in its accent; the picture RGB-splits and jolts. |

All of it stops under `prefers-reduced-motion` (the hero slices are hidden).

## Motion and slideshows

Works with several frames are slideshows at **1 s per frame** (set per work in Pages CMS), only
while on screen, paused under reduced motion. The home page shows **still** cards and one hero
image; channel pages and work pages play the slideshows. A work page always opens on the series' preview frame (the CMS "Preview frame"), moved to the front; the other frames follow in order.

## Navigation

① Image `/image` · ② Video `/video` · ③ Installation `/installations` · ④ About `/about`, each with
its Japanese name. Phones: a row of four 72px tabs under the logo. Wide screens: pills beside the logo.

## Favicon, contact, Instagram

- Favicon: **CJ** in Aliens Among Us, white on black (`public/favicon.svg`, 32/48px PNG fallbacks).
  The home-screen icon and launch screen keep the full CYBORG JUNGLE logo.
- Contact form on About (`#contact`), styled like the rest: pixel labels, dark fields, 16px text,
  a pill button in the About colour. Delivered by FormSubmit to cyborgjungle@gmail.com.
- Instagram @cyborgjungle in the footer and in the About details (from `about.json` → `instagram`).

## Web app (iPhone)

The site installs to the home screen ("Add to Home Screen" in Safari's share menu) and opens
fullscreen like an app: `public/manifest.webmanifest`, `apple-touch-icon.png`, icons in
`public/icons/` (192, 512, maskable 512) and an iPhone 13 launch screen (1170×2532). The status bar
is black-translucent; the header clears it with `env(safe-area-inset-top)` and a black band
(`body::before`) sits behind it so scrolled content never runs under the clock. Zoom is locked
(viewport `user-scalable=no`, double-tap via `touch-action`, pinch via `gesturestart` in `site.ts`).

## Mobile first

About 95% of visitors are on a phone; everything is designed and tested at 375px first.
- One card per row; two from 640px; three from 1000px.
- Tap targets ≥ 44px; slideshow controls 48px (drawn line icons, never emoji); thumbnails swipe sideways.
- No tags are shown on the site.
- Card titles are compact (0.95rem, one line) so `SUBJECT861649` fits at every width.
- No horizontal scroll at any width.

## Content order and names

- Works sort by their **Order** field (1 first), then by date. Swan Signal (the ballet) is last.
- The home page keeps that order up to the work named in *Home page → Date order after* (now Subject660613); every work after it, images, videos and installations mixed, follows by date, newest first. Channel pages keep the Order.
- *Hide from the site* (`hidden: true`) leaves a work out of every page while it stays in the CMS (Cut_ - Flip the switch).
- Every project is named `Subject` + six digits; its katakana is 被写体 ("photographic subject") + the digits as kanji numerals.

## Where it lives in the code

| Piece | File |
|---|---|
| Tokens | `src/styles/tokens.css` |
| `.tv`, `.tategaki`, `.circled`, `.stamp`, `.label`, `.glitch-type`, logo @font-face | `src/styles/global.css` |
| Logo | `src/components/Wordmark.astro`, `public/fonts/aliens-among-us.woff` |
| Header / channel menu | `src/components/Header.astro` |
| Poster card | `src/components/WorkTile.astro`, palette `POSTERS` in `src/data/works.ts` |
| Slideshow frames / timer / cut jolt | `src/components/Frames.astro`, `src/scripts/site.ts` |
| RGB-split SVG filter, footer | `src/layouts/Base.astro` |
| Hero (picked in Pages CMS) | `src/pages/index.astro`, `src/content/home.json` |
| Channel page, empty state | `src/components/ChannelPage.astro` |
| Channels (labels, numbers, colours, Japanese) | `src/data/channels.ts` |
| Works / About content | `src/content/works/*.md`, `src/content/about.json`, schema `src/content.config.ts` |
| Uploaded images (resized at build) | `src/assets/media/` via `src/lib/media.ts` + `src/components/Img.astro` |
