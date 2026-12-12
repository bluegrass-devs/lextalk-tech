# LexTalk Tech — Video Production & YouTube Guide (LexTalk Commons)

**Goal:** Preserve your strongest technical asset—crisp direct 16:9 HDMI slide capture plus dual Cornerstone cameras—while retiring the legacy purple/magenta triangle intro, fixing 27 identical thumbnails, and moving metadata into a clean **top editorial header bar** so YouTube's bottom 20% stays 100% clear.

---

## 1. Before vs. After (`Xic0Kwwu-bE` Audit Baseline)

| Element | Legacy Recording Baseline | Option 05 (*LexTalk Commons*) Standard |
| --- | --- | --- |
| **Intro Bumper** | 2010s purple/magenta triangles + `<BDG>` binary horse shield | **3.0s Deep Cornerstone Slate (`#1F2B30`)** bumper with `#52796F`/`#6EE7B7` circuit traces revealing `lextalk-logo-horizontal.svg`, `VOL. XX`, and *"Real People. Deep Tech. Zero Ego."* |
| **Channel Thumbnails** | All 27 videos reuse the exact same purple intro frame (`~5–47` views) | **1280×720 high-CTR Issue covers**: `#1F2B30` canvas, `12px` `#6EE7B7` left accent bar, `VOL. XX` topic pill, `2–4` word `#EEF2EC` hook, and speaker name |
| **Talk Frame Canvas** | 4th unrelated dark-navy / bright-cyan palette | **LexTalk Native slate**: `#1F2B30` canvas, `#354F52` cam frames, `#84A98C` `2px` borders |
| **Metadata Safe Zone** | Low-contrast dark-teal speaker name in bottom-left collided with YouTube scrub bar & closed captions | **Top Editorial Header Bar (`38px`)** spanning the top edge (`LEXTALK TECH · VOL. XX \| Talk Title — Speaker \| Date · lextalk.tech`), leaving the entire bottom 20% clear |
| **Publishing SLA** | Up to 13-month lag (`Nov 2025` talk uploaded `Dec 2026`) | **72-hour post-event pipeline** using a saved `1920×1080` OBS scene |

---

## 2. `1920×1080` OBS 3-Pane Talk Frame (Top Editorial Header Bar)

```text
+-------------------------------------------------------------------+
| LEXTALK TECH · VOL. 07 | Talk Title — Speaker    Date · lextalk.tech|
| +---------------------------------------+ +---------------------+ |
| |                                       | |  Speaker Cam        | |
| |   Direct 16:9 HDMI Slide Capture      | |  (Closer Lectern    | |
| |   (1220 × 686 px, crisp & readable)   | |   Crop, 580 × 326)  | |
| |                                       | +---------------------+ |
| |                                       | |  Audience Wide Cam  | |
| |   [Entire bottom 20% stays 100% clear | |  (Cornerstone Room  | |
| |    for YouTube scrub bar & captions]  | |   & Q&A, 580 × 326) | |
| +---------------------------------------+ +---------------------+ |
+-------------------------------------------------------------------+
```

### Exact OBS Layer & Color Specs
- **Canvas (`1920×1080`):** Solid `#1F2B30` (Deep Cornerstone Slate)
- **Top Editorial Header Bar (`1860×40px`, `#354F52` fill, `1px solid #52796F`, `8px` radius):**
  - Left text (`JetBrains Mono` Bold `16px`): `LEXTALK TECH · VOL. 07` (`#6EE7B7`) + ` | Talk Title — ` (`#CAD2C5`) + `Speaker Name` (`#EEF2EC`)
  - Right text (`JetBrains Mono` Medium `15px`): `Apr 1, 2026 · lextalk.tech` (`#CAD2C5`)
- **Slide & Camera Borders:** `2px solid #84A98C`
- **Speaker Cam Framing:** Crop closer on the lectern than the legacy wide room angle so the speaker's face and gestures remain clear on mobile playback.

---

## 3. High-CTR YouTube Thumbnail Template (`1280×720`)

Every published talk gets its own readable thumbnail:

1. **Background & Bar:** `#1F2B30` fill with a `12px` solid `#6EE7B7` (Circuit Mint) left accent bar.
2. **Top Row:** Issue + Topic badge (`#354F52` fill, `#6EE7B7` `JetBrains Mono` `20px` Bold, e.g., `VOL. 07 · LINUX` or `VOL. 06 · LARAVEL`).
3. **Center Hook (`2–4` words max):** `Montserrat` ExtraBold `84px` in `#EEF2EC` (e.g., `PROSE AS CODE`, `LINUX ON TOUGHBOOKS`, `EQUINE TELEMETRY`), with the full talk title (`Cabin` `28px`, `#CAD2C5`) underneath.
4. **Bottom Strip (`2px solid #52796F` top rule):** Speaker name on left (`#EEF2EC`, `26px` Bold) and `LEXTALK TECH` on right (`#6EE7B7`, `JetBrains Mono` `22px` Bold).
5. **Bottom-Right Safe Area:** Keep `150×64px` clear for YouTube's timestamp badge (`19:05`).

---

## 4. 72-Hour Publishing & Description SOP

1. **Event Night:** Record straight into the `1920×1080` OBS top-bar scene (and capture isolated HDMI/cam tracks if storage permits).
2. **Within 48 Hours:** Trim start/end dead air, prepend the 3.0s `Vol. XX` circuit intro bumper, normalize audio (`-14 LUFS`), and batch-export MP4s (`H.264`, `1080p`).
3. **Within 72 Hours:** Upload to YouTube (either a dedicated `@LexTalkTech` channel or dedicated `LexTalk Tech · Vol. XX` playlists), attach custom `1280×720` thumbnails, add chapter timestamps, and schedule 1 release per week.

### Copy-Paste YouTube Description Template
```text
LexTalk Tech · Vol. 06 (Nov 6, 2025)
"<Talk Title>" — <Speaker Name>

Recorded live at The Cornerstone Esports Theater in Lexington, KY.
Real People. Deep Tech. Zero Ego.

00:00 Title & Issue Stamp
01:10 Speaker Intro
03:50 Main Talk & Demo
16:10 Audience Q&A

→ Next LexTalk Tech tickets & talk archive: https://lextalk.tech
→ Host / Civic Partner: Technology Association of the Bluegrass (TAB)
→ Independent Community Ally (Bluegrass Developers Guild): https://www.bluegrassdevs.org
```
