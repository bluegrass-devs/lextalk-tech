# LexTalk Tech — Brand Book (LexTalk Commons · Circuit & Sage Editorial)

> **Tagline:** *"Real People. Deep Tech. Zero Ego."*  
> **Venue:** The Cornerstone (UK Federal Credit Union Esports Theater, 401 S Limestone, Lexington, KY) + after-hours social at **Ethereal Brewing & Rolling Oven Pizza**.

---

## 1. Positioning & Hybrid Philosophy

LexTalk Tech is Lexington's quarterly evening tech salon for anyone curious about how technology actually gets built in the Bluegrass. **Option 05: LexTalk Commons (*Circuit & Sage Editorial*)** blends:

- **Warmth, Voice & Ritual (*Kentucky Commons*):** Honest, zero-ego technical storytelling; collectible quarterly **Volume / Issue** numbering (`LexTalk Tech · Vol. 07 · Spring 2026`); hospitality-first evenings; and written **Field Notes** recaps.
- **Visual System & Org Independence (*LexTalk Native 2.0*):** Evolves `lextalk.tech`'s existing Tailwind slate/sage tokens (`#2F3E46`, `#354F52`, `#52796F`, `#84A98C`) with `#1F2B30` depth, `#EEF2EC` headline contrast, and `#6EE7B7` circuit-mint accents—keeping **LexTalk Tech** standalone with **zero org merger** into Bluegrass Developers Guild.

### Three Core Pillars
1. **Warm Dark-Mode Craft:** Approachable, candid human tone delivered inside LexTalk's signature slate, sage, and circuit-mint aesthetic.
2. **Collectible Salon Cadence:** Every quarterly event ships as a numbered Issue (`Vol. 07`, `Vol. 08`, ...) with cohesive posters, stage graphics, and YouTube playlists.
3. **Independent Allies:** LexTalk Tech owns its own identity and stage while cross-promoting cleanly with **Bluegrass Developers Guild** (`bluegrassdevs.org`) and **TAB**.

---

## 2. Brand Architecture & Canonical Naming

### Canonical Naming Standard
Always write **`LexTalk Tech`** (with optional quarterly issue tag **`LexTalk Tech · Vol. XX`**) in prose, event pages, schedules, and video overlays.

- **Use:** `LexTalk Tech` / `LexTalk Tech · Vol. 07` (short UI lockup: `LEXTALK TECH`)
- **Retire:** `Lex Talk Tech`, `LexTalk.Tech`, `LexTalk – Tech` (except when writing the literal URL `https://lextalk.tech`)

### Organization Boundaries (Zero Org Merge)
| Organization | Domain / Channel | Relationship |
| --- | --- | --- |
| **LexTalk Tech** | `lextalk.tech` | Standalone quarterly conference & video archive at The Cornerstone. |
| **TAB (Technology Association of the Bluegrass)** | Partner / Host | Retains existing host/partner credit on `/about` and event materials (`Hosted with TAB`). |
| **Bluegrass Developers Guild** | `bluegrassdevs.org` | 100% independent sibling community org (Slack, Coffee & Code, Bytes & Brews, Book Club, Lexington Tech Field Guide). May share compatible visual tokens without merging ownership. |

**Standard Event & Footer Lockup:**  
`LexTalk Tech · Vol. XX · Hosted with TAB · Community ally: Bluegrass Developers Guild`

---

## 3. Color System & Tailwind Token Map

Follow a **60 / 30 / 10** balance: dark slate canvases, sage structure, Crisp Mist headlines, and `~3%` Circuit Mint reserved strictly for primary CTAs, `VOL. XX` issue stamps, and circuit nodes.

| Token | Hex | Usage Ratio | Role |
| --- | --- | --- | --- |
| `anchor` (Deep Cornerstone) | `#1F2B30` | 40% | Hero canvas, dark cards, YouTube/OBS studio backdrop |
| `background` (LexTalk Slate) | `#2F3E46` | 20% | Page background (existing repo token) |
| `accent` (Pine Accent) | `#354F52` | 15% | Navbar, footer, secondary cards, top video header bar (existing token) |
| `primary` (Heritage Sage) | `#52796F` | 10% | Secondary buttons, dividers, card borders (existing token) |
| `secondary` (Soft Sage) | `#84A98C` | 7% | Subtle borders, icons, OBS cam pane borders (existing token) |
| `text` (Muted Mist) | `#CAD2C5` | — | Secondary body copy & metadata (existing token) |
| `mist` (Crisp Mist) | `#EEF2EC` | 5% | High-contrast H1/H2 headlines, primary slide & thumbnail titles |
| `mint` (Circuit Glow Mint) | `#6EE7B7` | 3% | Primary CTA buttons, `VOL. XX` issue stamps, speaker highlights, circuit traces |

### Reference `tailwind.config.js` Palette (For Future Site Updates)
```js
colors: {
  text: '#CAD2C5',
  mist: '#EEF2EC',
  background: '#2F3E46',
  anchor: '#1F2B30',
  primary: '#52796F',
  secondary: '#84A98C',
  accent: '#354F52',
  mint: '#6EE7B7',
}
```

### Contrast Rules
- Never place `#52796F` or `#84A98C` small body copy directly on `#2F3E46` or `#354F52`—use `#EEF2EC` for headlines/lead copy and `#CAD2C5` for secondary text.
- On `#6EE7B7` (Circuit Mint) buttons or `VOL. XX` pills, always use `#1F2B30` (Deep Cornerstone) bold text (`>= 9:1` contrast).

---

## 4. Typography System

Preserves the existing `Montserrat` + `Cabin` pairing from `app/layout.tsx`, expanding `Montserrat` weights for strong editorial hierarchy and adding `JetBrains Mono` for `VOL. XX` issue stamps, schedules, and video timestamps.

| Role | Font Family | Weights | Usage |
| --- | --- | --- | --- |
| **Display / Headings** | `Montserrat` | `600, 700, 800` (plus `400`) | Hero titles, section headings, `2–4` word YouTube thumbnail hooks |
| **Body / Editorial Copy** | `Cabin` | `400, 500, 600, 700` | Talk descriptions, Field Notes, Eventbrite blurbs, navigation |
| **Issue Stamps & Metadata** | `JetBrains Mono` | `500, 700` | `VOL. 07 · SPRING 2026`, talk times (`6:30 PM`), tags, OBS header bar, YT chapters |

### Reference `next/font/google` Setup (`app/layout.tsx`)
```ts
import { Montserrat, Cabin, JetBrains_Mono } from "next/font/google";

const montserrat = Montserrat({
  subsets: ["latin"],
  weight: ["400", "600", "700", "800"],
  variable: "--font-montserrat",
});

const cabin = Cabin({
  subsets: ["latin"],
  weight: ["400", "500", "600", "700"],
  variable: "--font-cabin",
});

const jetbrainsMono = JetBrains_Mono({
  subsets: ["latin"],
  weight: ["500", "700"],
  variable: "--font-mono",
});
```

---

## 5. Voice & Tone

**Voice:** Candid, warm, practitioner-to-practitioner, zero-ego.  
We write like an engineer sharing a genuinely cool discovery over a pint—never like a corporate press release or sales pitch.

- **Do:** *"Four local builders sharing what they genuinely built, broke, and learned—zero ego, and pizza afterward at Ethereal."*
- **Don't:** *"Synergistic thought-leadership summit leveraging bleeding-edge paradigms."*

---

## 6. Logo & Visual Assets

- **Primary Horizontal Lockup:** [`brand/assets/lextalk-logo-horizontal.svg`](./brand/assets/lextalk-logo-horizontal.svg) — refined vector circuit-monitor + bold `LEXTALK` + `TECH` pill + `LEXINGTON, KY` (retiring the dated diagonal orbital swoosh on `logo.png`).
- **Square Social / Avatar Mark:** [`brand/assets/lextalk-mark-square.svg`](./brand/assets/lextalk-mark-square.svg) — `512×512` `#1F2B30` icon for YouTube, GitHub, Eventbrite, and social profiles (eliminates stark white-circle borders on dark mode).
- **Independent Sibling Mark (BDG):** [`brand/assets/bdg-sibling-mark.svg`](./brand/assets/bdg-sibling-mark.svg) — optional harmonized `<BDG>` crest for independent sibling cross-promotion.
- **Visual Overview Deck:** [`brand/LexTalk-Commons-Brand-Overview.pdf`](./brand/LexTalk-Commons-Brand-Overview.pdf).

### Usage Rules
- Keep clear space around the horizontal lockup equal to at least the height of the `TECH` pill (`~20px` at standard scale).
- Never stretch, skew, add drop shadows behind the wordmark, or reintroduce the orbital swoosh.
- Below `140px` width, switch from the horizontal lockup to the square circuit-monitor mark.

---

## 7. Venue & Photography Direction

- **Cornerstone Stage Shots:** Favor wide action shots of presenters engaging with slides and crowd silhouettes (`conferenceTalk.jpg`, `joeTalk.jpg`, `typewriter.jpg`). Apply a `#1F2B30` (`70%–80%` opacity) scrim behind hero overlays so `#EEF2EC` text stays crisp.
- **Speaker Framing:** Close-crop lectern or Q&A moments; avoid distant crops where speakers disappear.
- **After-Hours Hospitality:** Feature candid networking photos from **Ethereal Brewing** and **Rolling Oven Pizza** (`8:00–10:00 PM`) to reinforce the welcoming, zero-ego vibe.
