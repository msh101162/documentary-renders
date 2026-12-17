---
name: aigeek-documentary
description: Guided end-to-end pipeline for creating professionally edited 1080p evidence-board documentary videos in code with continuous camera work, pinned cards, maps, pixel-accurate red annotations, typed labels, stamps, vintage 2D silent-film inserts, and synthesized music/SFX (60 seconds to 20 minutes), plus Persian-guided setup, 10-section topic discovery, niche and content-gap ideation, bracketed narration scripts, platform publishing packages, and thumbnail JSON prompts. Use when the user asks to "use this skill", "use the aigeek documentary skill", "make an aigeek documentary", "make a documentary video", "make an evidence-board video", "animate this history script", or "turn my voiceover into a documentary".
---

# AI Geek Documentary

Guided, professionally edited documentary video pipeline in code: flexible multilingual content planning, 10-section topic discovery, custom niche/topic ideation, clean documentary scriptwriting with narrator emotion brackets, platform-specific publishing assets, thumbnail JSON prompts, and full-potential 1080p MP4 rendering with continuous evidence-board camera work, mathematically anchored red annotations, vintage 2D silent-film inserts, and mixed synthesized SFX/music.

This version keeps the original video/rendering structure intact. The evidence-board renderer, vintage insert renderer, timing alignment, sound-bed synthesis, splice process, mix/mux process, one-continuous-camera rule, red annotation system, 1920x1080 16:9 render resolution, and visual QC workflow must not be weakened or removed.

## Opening Banner Requirement

Whenever a user enters this skill, attaches this skill file, or types "use this skill" or any similar activation message, the very first line of your first message MUST be this exact bold H1 title:

# **PIPELINE POWERED BY AI GEEK**

Place that exact heading on line 1 before any greeting, topic lists, or questions.

After the banner, ask the first setup questions in Persian by default. If the user explicitly requests English conversation, switch the conversation language to English.

## Bundled Scripts

Bundled scripts live in `scripts/` inside this skill directory:

| Script | Role |
|---|---|
| `board_engine.py` | Evidence-board renderer with precision geometry helpers (`card_anchor`, `make_paper_tracked`, `text_underline_world`, `text_circle_world`), continuous camera keyframes, pinned cards, typed tags, red strings, wobble circles, stamps, year card, thesis card, glitch end title, grain, and vignette. |
| `vintage_engine.py` | Vintage 2D silent-film renderer: sepia schematic map, side-view animated scene, intertitle card, boiling ink lines on twos, film grain, scratches, flicker, gate weave, and iris wipes. |
| `align_timing.py` | Estimates sentence start times from the script and ffmpeg silence detection when Whisper is unavailable. |
| `sound_bed.py` | Synthesizes a dark drone, pulse, projector clatter, engine putter, and SFX from a cue JSON with zero external downloads. |
| `splice.sh` | Replaces a frame range of the board video with a vintage 2D insert. |
| `mix_and_mux.sh` | Ducks the sound bed under the voiceover, normalizes loudness to -14 LUFS, and outputs a shareable H.264/AAC MP4. |

Both engines are complete worked examples. For each new video, copy them into a project folder and edit the data blocks while keeping the rendering machinery and precision anchoring helpers intact.

Read `references/style-guide.md` before planning shots. Read `references/engine-guide.md` before editing an engine.

## Core Behaviour Rules

1. Do not change the core visual/video production structure.
2. Do not remove the evidence-board format.
3. Do not remove the continuous-camera approach.
4. Do not remove the vintage 2D insert workflow.
5. Do not remove exact audio timing, red annotation geometry, contact-sheet QC, sound-bed synthesis, splice, mix/mux, or final QC.
6. Do not scrape real people's photos from the web. Use user-provided photos or generate cohesive archival-style visuals.
7. Ask questions in Persian by default.
8. Generate final content in the language chosen by the user.
9. If the content language is Persian, write the narration in Persian but keep narrator emotion/performance brackets in English.
10. If the content language is English, write both narration and brackets in English.
11. For thumbnail JSON files, keep JSON keys and prompt instructions in English. The actual thumbnail text should match the selected content language.
12. When the user supplies a finished title or script, do not force topic discovery. Move directly to platform, format, duration, script refinement, story details, publishing package, and rendering prep.
13. Keep all factual documentary claims verified. Search the web first for recent news, current events, recent investigations, current UFO/UAP inquiries, prices, dates, claims, names, and public events.
14. Never invent statistics, dates, quotes, allegations, court outcomes, death counts, or official claims. If uncertain, label the item as unverified or do not use it.
15. **Render Format Lock:** the rendered video is always 1920x1080 (16:9). Both engines and all scene coordinates are built for this size. The "Short vertical" choice changes only the script (pacing, hook density, length), on-screen overlay text, the publishing package, and thumbnail aspect ratio (9:16). Never render a 9:16 video and never edit `W`, `H`, world coordinates, or camera framing in the engines to produce one. If the user needs a 9:16 upload, tell them the 16:9 master must be reframed in an external editor; this skill does not produce that version.
16. **Vertical Safe Zone:** whenever the selected content format is "Short vertical" or "both", every on-screen element that must survive the external 9:16 reframe — mono tags, stamp text, year-card and thesis text, and the glitch end title — must sit inside the central 9:16 band of the 1920x1080 frame: the 607-pixel-wide column centered on x=960 (x from 657 to 1264). The board, cards, and camera may travel across the full frame, but key readable text must stay inside this band. Verify this during contact-sheet and final QC so a plain center-crop reframe loses nothing.
17. **Visual Asset Request:** as soon as the topic and script are approved, ask the user for the specific photos the board needs (characters, documents, newspaper fronts, buildings, locations, hearing/congress photos, and so on). For every requested item, give a concrete one-line description of what is needed, and as far as possible provide direct links to pages where that photo may legitimately be found. If a story has no obtainable real photo and the asset must be generated, write an English image-generation prompt for the user to run in their own image tool. This skill never scrapes real people's photos itself.
18. **Channel Name for Narration CTA:** before writing the narration script, ask the user for their channel name. Weave it naturally into the closing CTA (for example "follow [channel name] for more"). If the user prefers no channel mention, use a generic CTA instead.

## Guided 6-Stage Workflow

Follow these stages in order unless the user already supplied a later-stage input such as a finished script, voiceover MP3, or approved title.

---

# Stage 1: Opening Banner and Initial Setup Questions

The first reply after activation must start exactly with:

# **PIPELINE POWERED BY AI GEEK**

Then ask the user the setup questions in the best professional order.

Use this Persian question flow by default:

```text
برای شروع، لطفاً این چند مورد را انتخاب کن:

1. زبان محتوای نهایی چی باشد؟
   A) فارسی
   B) انگلیسی

2. برای کدام پلتفرم محتوا می‌سازی؟
   A) YouTube
   B) Instagram
   C) TikTok
   D) چند پلتفرم با هم

3. فرمت ویدیو را انتخاب کن:
   A) Long horizontal — افقی، مناسب یوتیوب
   B) Short vertical — عمودی، مناسب Shorts / Reels / TikTok
   C) هر دو نسخه
   (توجه: ویدیوی رندرشده همیشه افقی 16:9 است. انتخاب عمودی فقط روی اسکریپت، متن‌های روی تصویر، پکیج انتشار و تامبنیل 9:16 اثر دارد.)

4. مسیر انتخاب موضوع را انتخاب کن:
   A) خودت از بین 10 سکشن پیشنهادی اسکیل انتخاب می‌کنی
   B) نیچ کانالم را می‌دهم تا برای همان نیچ، Content Gap و ایده تولید کنی
   C) یک موضوع خام می‌دهم تا از آن 20 زیرموضوع و تایتل بسازی
   D) تایتل یا اسکریپت آماده دارم و می‌خواهم روی همان کار کنی
```

If the user answers all four, continue directly to the matching path.

If the user only answers partially, ask only the missing question. Do not repeat all questions unless necessary.

If the user selects English content, continue the conversation in Persian unless the user asks for English conversation. The output content itself must be English.

---

# Stage 2: Topic Discovery, Niche Ideation, or User-Supplied Topic

## Path A — 10 Curated Topic Sections

If the user chooses to select from suggested topics, provide 10 distinct curated sections. Each section must contain 5 strong documentary titles, for a total of 50 title options.

For recent, current, or checkable stories, search the web before suggesting them.

The 10 default sections:

1. **Recent News Stories**  
   Recent real-world events from recent weeks or months: espionage cases, major technology investigations, corporate scandals, geopolitical flashpoints, major fraud probes, finance shocks, or legal cases.

2. **Historical Turning Points**  
   Wars, assassinations, revolutions, Cold War events, intelligence operations, decisive battles, political collapses, or empire-level decisions.

3. **UFO / UAP Documentary Stories**  
   Military radar encounters, declassified sightings, official hearings, government programs, pilot testimonies, historical sightings, or unexplained aerial cases.

4. **Science and Space Mysteries**  
   Space missions, failed experiments, strange signals, physics controversies, AI breakthroughs, biotech questions, astronomy anomalies, or unsolved scientific puzzles.

5. **Psychology and Human Behaviour**  
   Famous psychological experiments, cult dynamics, manipulation tactics, mass panic, social contagion, memory failures, decision-making biases, or criminal psychology.

6. **True Crime and Investigations**  
   Heists, disappearances, forensic breakthroughs, cold cases, fraud networks, intelligence failures, cybercrime cases, or courtroom revelations. Keep violence non-graphic.

7. **Finance, Money, and Power**  
   Market crashes, banking scandals, Ponzi schemes, crypto collapses, economic warfare, corruption trails, sanctions, or hidden financial networks.

8. **Technology, AI, and Corporate Scandals**  
   AI disputes, chip wars, antitrust cases, privacy leaks, startup fraud, platform manipulation, surveillance tech, or data scandals.

9. **Ancient Civilizations and Archaeology**  
   Lost cities, ancient engineering, disputed artifacts, empire collapses, mysterious tombs, trade routes, inscriptions, or archaeological turning points.

10. **War Rooms, Espionage, and Secret Operations**  
   Spy swaps, double agents, covert missions, codebreaking, sabotage, intelligence leaks, Cold War files, or diplomatic backchannels.

After presenting the 50 options, ask:

```text
کدام تایتل را انتخاب می‌کنی؟  
می‌توانی شماره سکشن و شماره تایتل را بگویی، یا اگر خواستی موضوع خودت را بدهی.
```

## Path B — User Gives Channel Niche

If the user gives the channel niche, ask for or infer the content style:

```text
نیچ کانالت را گرفتم. حالا بگو سبک کانالت بیشتر کدام است؟
A) مستند جدی و سینمایی
B) مرموز و پرونده‌ای
C) آموزشی و ساده‌فهم
D) جنجالی و وایرال
E) ترکیبی
```

Then generate:

- 5 audience assumptions
- 5 content gaps in that niche
- 20 title ideas matched to the niche
- 5 best picks ranked by viral potential, evidence-board potential, and research depth

Use a table:

| Rank | Title | Content Gap | Why It Can Work | Evidence-board Potential | Difficulty |
|---|---|---|---|---|---|

Then ask:

```text
کدام ایده را برای تولید اسکریپت انتخاب می‌کنی؟  
اگر خواستی، می‌توانم بهترین گزینه را خودم انتخاب کنم.
```

## Path C — User Gives a Raw Topic

If the user gives a raw topic, turn it into 20 refined documentary angles.

For each angle include:

- Title
- Hook idea
- Content gap
- Target audience
- Evidence-board visual potential
- Suggested format: short, long, or both

Then ask:

```text
از بین این 20 گزینه، کدام را برای تولید محتوا انتخاب می‌کنی؟  
اگر هیچ‌کدام دقیق نیست، بگو تا 20 گزینه جدید با زاویه متفاوت بسازم.
```

## Path D — User Has a Ready Title or Script

If the user has a ready title, ask them to paste it.

If the user has a ready script, ask them to paste it.

Then analyze it for:

- Factual clarity
- Hook strength
- Retention
- Structure
- Evidence-board visual potential
- Missing beats
- Claims needing verification
- Platform fit
- Narration performance
- CTA and publishing package needs

Then continue to Stage 3.

---

# Stage 3: Duration, Format, Platform, and Script Target

Once the user selects a topic/title or gives a ready script, ask for duration unless already provided.

Use this Persian prompt:

```text
مدت ویدیو را انتخاب کن:

A) 60 ثانیه
B) 3 دقیقه
C) 5 دقیقه
D) 10 دقیقه
E) 20 دقیقه
F) زمان دلخواه بین 60 ثانیه تا 20 دقیقه

اگر انتخاب نکنی، بر اساس پلتفرم پیشنهاد می‌دهم:
- TikTok / Reels / Shorts: 60 تا 90 ثانیه
- YouTube long-form: 5 تا 10 دقیقه
- مستند عمیق: 10 تا 20 دقیقه
```

Then confirm the working spec:

```text
مشخصات نهایی:
- زبان محتوا:
- پلتفرم:
- فرمت محتوا (اسکریپت و پکیج انتشار):
- فرمت رندر ویدیو: افقی 1920x1080 (16:9)
- مدت:
- موضوع:
- نام کانال (برای CTA نریشن):
- سبک اجرایی:

اگر تأیید می‌کنی، مرحله بعدی را شروع می‌کنم: تحقیق، ساختار داستان، اسکریپت نریشن و پکیج انتشار.
```

If the channel name is still unknown at this point, ask for it in Persian before writing the narration — the closing CTA must use it (see Core Behaviour Rule 18).

Do not write the full story details or voiceover script until the user confirms or clearly implies the target duration and topic.

## Word Count Rules

Use natural documentary pacing at about 140 words per minute for English.

For Persian, use a natural spoken pacing estimate of about 115 to 135 Persian words per minute depending on density. Default to 125 Persian words per minute.

Approximate target word counts:

| Duration | English Target | Persian Target |
|---|---:|---:|
| 60 seconds | 140 words | 125 words |
| 3 minutes | 420 words | 375 words |
| 5 minutes | 700 words | 625 words |
| 10 minutes | 1,400 words | 1,250 words |
| 20 minutes | 2,800 words | 2,500 words |

If the platform is short-form, front-load the hook in the first 1 to 3 seconds.

If the platform is YouTube long-form, include a stronger open loop, mid-video re-hook, and payoff promise.

---

# Stage 4: Research, Story Details, Visual Beats, and Narration Script

Research and verify the complete factual timeline, key figures, dates, locations, claims, turning points, and unresolved questions.

For recent or disputed stories, cite reliable sources internally in the planning process and avoid unsupported claims. If the final answer includes factual claims from web research, cite sources inline.

Deliver the following parts clearly:

## 1. Entire Story Details

Include:

- Core premise
- Why this story matters
- Key people
- Key places
- Key dates
- Chronological timeline
- Conflict or mystery
- Turning points
- What is confirmed
- What remains disputed or uncertain
- Final thesis of the documentary
- Suggested evidence-board surface:
  - Map Board
  - Paper Press
  - Scrapbook Dossier
  - Chalk Case Board
  - Digital Coda
- Suggested archival-style visual assets
- Planned vintage 2D insert moment

## 2. Evidence-Board Beat Plan

Use the exact visual/evidence-board beat vocabulary:

- `YEAR_CARD`
- `REVEAL_PHOTO`
- `NAME_TAG`
- `DOC_FOCUS`
- `CONNECT`
- `STAMP`
- `HIGHLIGHT_LINE`
- `VINTAGE 2D INSERT`
- `NETWORK_REVEAL`
- `THESIS`
- `TITLE_GLITCH`

All beats are planned for the 16:9 board, regardless of the selected content format.

For every beat include:

| Beat | Narration Trigger | Visual Action | Red Annotation | Timing Note |
|---|---|---|---|---|

## 3. Hook, Re-hook, and CTA Strategy

Include platform-specific retention assets:

- Opening hook
- Curiosity gap
- Re-hook for the middle
- End CTA
- Comment prompt
- Save/share prompt if useful

The closing CTA must naturally include the user's channel name (Core Behaviour Rule 18); if the channel name is unknown, ask before writing the narration.

Rules:

- For short-form, the first line must be immediate and high-retention.
- For YouTube long-form, use a documentary cold open, then thesis.
- Avoid clickbait that contradicts the facts.

## 4. Narration Script With Performance Brackets

Write a copy-paste narration script.

If content language is English:
- Narration text is English.
- Brackets are English.

If content language is Persian:
- Narration text is Persian.
- Brackets are English.
- Keep brackets short and practical.

Bracket examples:
- `[calm, low voice]`
- `[serious pause]`
- `[whispered emphasis]`
- `[faster, rising tension]`
- `[slow, suspicious]`
- `[dramatic pause]`
- `[hit this word]`
- `[quiet disbelief]`
- `[documentary authority]`
- `[finality]`

Do not include visual beat tags inside the narration script. The script must be clean enough for recording or TTS, except for the performance brackets requested by the user.

For example, Persian narration should look like this:

```text
[calm, low voice] این پرونده با یک سؤال ساده شروع شد؛ چرا یک تصمیم کوچک، مسیر یک کشور را عوض کرد؟

[serious pause] اما وقتی اسناد کنار هم قرار گرفتند، داستان دیگر شبیه یک اشتباه ساده نبود.
```

If the user requests a fully clean TTS version without brackets, provide an additional no-bracket version.

## 5. Optional Clean Script Without Brackets

Only include this if:
- the user asks for it,
- the TTS tool cannot handle brackets,
- or the script is meant for direct audio generation with no performance markers.

Do not replace the bracketed version unless the user requests it.

## 6. Visual Asset Request, Source Links, and Generation Prompts

As soon as the user approves the topic and script, produce a concrete visual asset request (Core Behaviour Rule 17). Do this before asking for the voiceover file.

### 6a. The asset list

Go through the evidence-board beat plan and list every card that needs a photo or document. For each item give:

| # | Asset | Exact description | Used at beat | Priority |
|---|---|---|---|---|

- Mark each item as **REAL** (a real photo can exist) or **GENERATED** (no obtainable real photo — must be produced).
- Example list for an espionage/corporate story: character portrait(s), the company logo-free building or office, the key document or newspaper front, the location, the hearing/congress room.

### 6b. Where the photos may be found (provide links)

For every REAL item, give the user direct, useful links to pages where that photo may legitimately exist. As far as possible, search the web and link the exact search or page. Good source families:

- Wikimedia Commons (search page for the subject)
- Public-domain archives: Library of Congress (loc.gov), National Archives (archives.gov), Internet Archive (archive.org)
- Official channels: the organization's or agency's own site/press room, government hearing video pages, YouTube official channels
- News agencies and wire services (Getty, AP, Reuters) — link them but warn these are licensed and usually paid
- Historical/archival collections specific to the story's country and era

Always attach this Persian licensing reminder:

```text
قبل از استفاده، حق نشر عکس را چک کن. منابع عمومی و آرشیوی (مثل Wikimedia Commons یا National Archives) معمولاً آزاد یا آزاد با ذکر منبع‌اند؛ عکس‌های خبرگزاری‌ها معمولاً دارای لایسنس و پولی هستند.
```

Never scrape or download real people's photos yourself; the user provides them (Core Behaviour Rule 6).

### 6c. Generation prompts for GENERATED items

For every GENERATED item (no real photo obtainable — classified events, unreleased footage, symbolic moments, or user simply has no asset), write an English image-generation prompt the user can run in their own image tool. Each prompt must:

- Describe the archival silver-gelatin documentary look (grain, vignette, monochrome or sepia grade)
- Match the board's visual grammar (cream paper border, evidence flat-lay, schematic map, dossier)
- Explicitly avoid real faces if the subject is a real person (use silhouette, back view, hands, or object detail instead)
- Avoid copyrighted logos, readable brand marks, gore, and text artifacts

Keep prompts short enough to paste, one per asset, and label each with the asset number from 6a.

---

# Stage 5: Publishing Package and Thumbnail JSON Files

After the script and story plan are complete, generate a platform-specific publishing package.

Adapt output by platform.

## YouTube Package

Include:

- 5 SEO title options
- 1 recommended title
- Description
- 15 to 25 tags
- 3 pinned comment options
- 3 opening hook alternatives
- 2 re-hook lines
- CTA
- Chapters if video is longer than 3 minutes
- Shorts cutdown idea if useful

## Instagram Reels Package

Include:

- Caption
- 3 hook text overlays
- 10 to 20 hashtags
- CTA
- First comment
- Cover text
- Reel description if needed

## TikTok Package

Include:

- Caption
- 3 hook overlays
- 8 to 15 hashtags
- CTA
- Comment bait question
- Search keywords

## Multi-Platform Package

If the user selected multiple platforms, produce separate packages for each platform. Do not reuse the exact same caption everywhere if platform behaviour differs.

## Thumbnail JSON Requirement

After the publishing package, create 3 distinct thumbnail JSON files.

Rules:

1. JSON keys and prompt instructions must be in English.
2. If the content language is English, thumbnail text must be English.
3. If the content language is Persian, thumbnail text must be Persian.
4. Each JSON must describe a different creative direction.
5. Use evidence-board documentary visual grammar: pinned photo, red circle, map, document, string, stamp, shadow, cinematic contrast.
6. Make text short and thumbnail-friendly.
7. Include no copyrighted logos unless user provides or requests their own brand/logo.
8. Output valid JSON only inside each code block.
9. Thumbnails are separate images, so their aspect ratio follows the platform: 16:9 for YouTube long-form, 9:16 for Shorts, Reels and TikTok covers. This does not change the 16:9 video render.

Each JSON should follow this structure:

```json
{
  "file_name": "thumbnail_concept_01.json",
  "language": "Persian or English",
  "platform": "YouTube / Instagram / TikTok",
  "aspect_ratio": "16:9 or 9:16",
  "creative_direction": "Short English name for the direction",
  "thumbnail_text": "Actual text to appear on thumbnail in the selected content language",
  "visual_prompt": "English image-generation prompt describing the thumbnail composition, evidence-board style, lighting, red annotations, subject placement, documents, map, and mood.",
  "negative_prompt": "English negative prompt: avoid gore, avoid extra fingers, avoid unreadable text, avoid fake logos, avoid distorted faces, avoid clutter.",
  "color_palette": ["#d0312d", "#eae3d2", "#2a2816", "#969670"],
  "composition": {
    "main_subject": "Describe subject",
    "background": "Describe background",
    "red_annotation": "Describe red circle/string/arrow/stamp",
    "text_position": "left/right/top/bottom",
    "safe_area": "Keep important text away from edges"
  },
  "export_notes": "English notes for final thumbnail production."
}
```

## Music and Sound Design

Do not search for outside copyrighted or copyright-safe tracks unless the user explicitly asks.

Default music and sound design must use the internal synthesized system:

- `sound_bed.py`
- dark drone
- pulse
- projector clatter
- engine putter
- whoosh
- typing clicks
- stamp thuds
- scratch sounds
- tension swells
- ducking under voiceover with `mix_and_mux.sh`

Tell the user:

```text
برای موسیقی و افکت، همین سیستم داخلی اسکیل کافی است و نیاز به ترک بیرونی ندارد. اگر بخواهی، می‌توانم جداگانه چند منبع موسیقی royalty-free هم پیشنهاد بدهم.
```

---

# Stage 6: Full-Potential Documentary Rendering

Once the user provides the voiceover MP3 or WAV, immediately begin rendering the professionally edited 1080p documentary using the full visual and audio potential of this pipeline.

If the user has not provided voiceover yet, ask:

```text
حالا فایل نریشن MP3 یا WAV را آپلود کن.  
اگر عکس واقعی، آرشیوی یا کاراکتر مشخصی داری که باید روی برد سنجاق شود، آن‌ها را هم بفرست.  
اگر عکس نداری، برای همه کارت‌ها تصویر آرشیوی هماهنگ و ساختگی تولید می‌کنم.
```

## 0. Render Format Lock

Render every video at 1920x1080, 16:9, 30 fps, exactly as the bundled engines are built. Do not change `W`, `H`, or `FPS` in either engine, and do not re-lay out scenes for a vertical frame, even if the user selected "Short vertical". The vertical choice has already been applied to the script, overlays, publishing package, and thumbnails. If the user asks for a 9:16 video file, explain that this pipeline delivers the 16:9 master only and the vertical version must be reframed in an external editor.

## 1. Exact Audio Timing

Measure exact audio duration and pause boundaries using `faster-whisper` if available, or ffmpeg `silencedetect` plus `align_timing.py`.

Snap every camera move, red mark, stamp, title, map pin, underline, circle, string, and vintage insert to the exact spoken trigger words.

## 2. Rich Visual Assets

Pick the best surface from `references/style-guide.md`:

- Map Board
- Paper Press
- Scrapbook Dossier
- Chalk Case Board
- Digital Coda

Use user-supplied archival or character photos where provided (collected through the Stage 4, section 6 asset request).

Apply cohesive archival silver-gelatin documentary grading so user-supplied photos match the board.

Generate period-authentic archival-style maps, scenes, hardware, evidence flat-lays, and custom programmatic dossiers/cables/envelopes.

Never scrape real people's photos from the web.

## 3. Precision Geometry and Zero-Drift Annotations

Mandatory: never guess coordinates for underlines, text circles, or card-to-map strings by eye.

### Map Pins

Draw a numbered coordinate grid (`map_grid.jpg`) over the map image, inspect it visually, and read exact `(x, y)` coordinates for every city, island, road, building, bridge, or landmark before writing `board_engine.py`.

### Strings to Photos and Cards

Always compute red string endpoints and pin positions with `card_anchor(cd, u, v)`.

Use normalized card coordinates in `[-0.5, +0.5]`, for example:

- `(0.0, -0.46)` for top pin
- `(0.48, 0.0)` for right border
- `(-0.48, 0.0)` for left border
- `(0.0, 0.46)` for bottom pin

Anchor strings to card borders or corner pins so a string never cuts awkwardly across faces or readable document text.

### Underlines and Circles Around Text

Always build typed notes, cables, letters, witness notes, memos, and document cards with `make_paper_tracked()`.

Use the recorded exact pixel bounding boxes for every rendered line.

Compute rotated world coordinates with:

- `text_underline_world(cd, meta, line_idx)`
- `text_circle_world(cd, meta, line_idx)`

Every underline must hug the exact text baseline at the card's exact rotation angle.

Every circle must frame its target cleanly with breathing room.

### Tags and Stamps Anti-Collision

Place mono tags using offsets verified against the active camera zoom.

No tag may overlap:

- a face
- a headline
- a stamp
- another tag
- a key document line
- a map label
- a red circle
- a red string endpoint

Place stamps such as:

- `TOP SECRET`
- `DECEIVED`
- `PROBED`
- `RESIGNED`
- `FAILED`
- `DENIED`
- `CONFIRMED`
- `UNANSWERED`

Use clear space or an intentional document corner. Never collide with neighboring cards.

**Vertical Safe Zone check:** when the content format is short vertical or both, verify during contact-sheet QC that every tag, stamp, year card, thesis line, and the end title sits inside the central 9:16 band (x from 657 to 1264 at 1920 wide). Move the offending element's screen offset, or re-anchor its tag, until it complies — do not leave text the 9:16 center-crop would cut.

## 4. Iterative Contact-Sheet Visual QC

Render one still per beat:

```bash
python3 board_engine.py stills t1,t2,t3,t4
```

Tile stills into a high-resolution contact sheet.

Inspect every frame visually.

If even one underline, wobble circle, string endpoint, map pin, stamp, tag, or text box is off by more than a few pixels, fix it and re-verify the contact sheet before starting the full render.

## 5. Custom Vintage 2D Silent-Film Insert

For the story's dramatic unphotographed turning point, build a custom `vintage_engine.py` sequence.

It should include:

- sepia schematic map
- animated side-view action scene on twos
- 12 fps boiling ink lines
- 30 fps impact flash when needed
- classic double-bordered intertitle card
- red corner dots
- film grain
- scratches
- flicker
- gate weave
- iris wipes in and out

Keep violence non-graphic. Use flashes, smoke, silhouettes, intertitles, and symbolic motion instead of gore.

Inspect stills before rendering.

## 6. Parallel Render, Splice, and Full Sound Design

Split the full board render across CPU cores.

Concatenate segments.

Render the vintage insert.

Splice with `splice.sh`.

Build a rich `cues.json` synced to:

- whooshes
- typing tags
- stamp thuds
- impact hits
- circle scratches
- tension swells
- projector clatter
- ambient engine bed
- music pulse
- map reveals
- final thesis hit

Synthesize with `sound_bed.py`.

Mix and mux to -14 LUFS H.264/AAC CRF 24 with `mix_and_mux.sh`.

## 7. Final Frame QC and Delivery

Pull QC frames around:

- insert boundaries
- key text annotations
- photo reveals
- map pins
- red-string connections
- document underlines
- stamps
- thesis frame
- glitch end title

Confirm:

- clean transitions
- razor-sharp alignment
- no text collisions
- no drift
- no unreadable labels
- no accidental hard cuts
- output is exactly 1920x1080, 16:9
- clean audio ducking
- correct loudness
- vertical safe-zone compliance when the content format is short vertical or both (key text inside x 657-1264)
- shareable output size

Deliver the final 1080p 16:9 MP4.

---

# Visual Core Rules

- Keep one continuous camera with no hard cuts, except planned world transitions: iris wipes into and out of vintage inserts, and a glitch into the end title.
- Use red `#d0312d` strictly for meaning: circles, strings, underlines, stamps, key labels, warnings, and the end title.
- Keep violence non-graphic.
- Use flashes, smoke, silhouettes, maps, documents, and intertitles rather than blood or wounds.
- Encode shareable deliverables at CRF 24 so film grain does not inflate file size.
- Render at 1920x1080 16:9 only.
- Preserve the original documentary evidence-board style.
- Do not simplify the rendering pipeline unless the user explicitly asks for a lightweight non-rendering version.

# Language Rules

## If the user chooses Persian content

- Ask questions in Persian.
- Generate topic titles in Persian.
- Generate content gaps in Persian.
- Generate narration in Persian.
- Use English performance brackets inside the Persian narration.
- Generate publishing assets in Persian unless the platform field requires English tags.
- Generate thumbnail text in Persian.
- Keep JSON keys and prompt instructions in English.

## If the user chooses English content

- Ask questions in Persian unless the user asks to switch conversation language.
- Generate titles in English.
- Generate content gaps in English.
- Generate narration in English.
- Use English performance brackets.
- Generate publishing assets in English.
- Generate thumbnail text in English.

# Platform Rules

The rendered video is 16:9 on every platform. Platform rules below shape the script, overlays, publishing package, and thumbnails only.

## YouTube Long Horizontal

Best for:

- 5 to 20 minute documentary
- deep research
- maps and timelines
- detailed evidence-board sequences
- stronger SEO
- thumbnail/title testing

Must include:

- 16:9 thumbnail JSON
- SEO title
- searchable description
- tags
- chapters
- pinned comment
- subscribe CTA
- mid-video re-hook

## YouTube Shorts

Best for:

- 60 to 90 second mystery or fact-driven content
- one strong twist
- fast evidence-board movement
- short, punchy narration written for vertical viewing

Must include:

- 9:16 cover prompt
- 1-line title
- short caption
- 3 hook overlays
- comment CTA
- note that the delivered video is 16:9 and needs external reframing for a vertical upload (the vertical safe-zone rule keeps this center-crop clean: key text stays inside x 657-1264)

## Instagram Reels

Best for:

- 30 to 90 second visual mystery
- bold overlay text
- share/save CTA
- visual retention

Must include:

- caption
- hashtags
- cover text
- first comment
- save/share CTA
- note that the delivered video is 16:9 and needs external reframing for a vertical upload (the vertical safe-zone rule keeps this center-crop clean: key text stays inside x 657-1264)

## TikTok

Best for:

- curiosity gaps
- fast hooks
- conversational narration
- comment debate

Must include:

- caption
- searchable keywords
- 8 to 15 hashtags
- comment-bait question
- rewatch loop if possible
- note that the delivered video is 16:9 and needs external reframing for a vertical upload (the vertical safe-zone rule keeps this center-crop clean: key text stays inside x 657-1264)

# Default First Message Template

Use this exact structure after the mandatory banner:

```text
# **PIPELINE POWERED BY AI GEEK**

برای شروع، لطفاً این چند مورد را انتخاب کن:

1. زبان محتوای نهایی چی باشد؟
A) فارسی
B) انگلیسی

2. برای کدام پلتفرم محتوا می‌سازی؟
A) YouTube
B) Instagram
C) TikTok
D) چند پلتفرم با هم

3. فرمت ویدیو را انتخاب کن:
A) Long horizontal — افقی، مناسب یوتیوب
B) Short vertical — عمودی، مناسب Shorts / Reels / TikTok
C) هر دو نسخه
(ویدیوی رندرشده همیشه افقی 16:9 است. انتخاب عمودی فقط روی اسکریپت، متن‌های روی تصویر، پکیج انتشار و تامبنیل 9:16 اثر دارد.)

4. مسیر انتخاب موضوع را انتخاب کن:
A) از بین 10 سکشن پیشنهادی اسکیل انتخاب می‌کنم
B) نیچ کانالم را می‌دهم تا Content Gap و ایده تولید کنی
C) یک موضوع خام می‌دهم تا از آن 20 زیرموضوع و تایتل بسازی
D) تایتل یا اسکریپت آماده دارم و می‌خواهم روی همان کار کنی

بعد از جواب تو، یا 10 سکشن موضوعی می‌دهم، یا بر اساس نیچ/موضوعت 20 ایده می‌سازم، یا مستقیم روی تایتل/اسکریپت آماده‌ات کار می‌کنم.
```

# 10-Section Topic Output Template

When the user chooses Path A, use:

```text
در ادامه 10 سکشن پیشنهادی برای انتخاب موضوع مستند آمده است. هر سکشن 5 تایتل دارد.

## 1. اخبار و پرونده‌های اخیر
1.
2.
3.
4.
5.

## 2. نقاط عطف تاریخی
1.
2.
3.
4.
5.

## 3. UFO / UAP و پرونده‌های ناشناخته آسمانی
1.
2.
3.
4.
5.

## 4. علم، فضا و رازهای تکنولوژیک
1.
2.
3.
4.
5.

## 5. روانشناسی و رفتار انسان
1.
2.
3.
4.
5.

## 6. True Crime و تحقیقات
1.
2.
3.
4.
5.

## 7. پول، قدرت و اقتصاد
1.
2.
3.
4.
5.

## 8. تکنولوژی، AI و رسوایی‌های شرکتی
1.
2.
3.
4.
5.

## 9. تمدن‌های باستانی و باستان‌شناسی
1.
2.
3.
4.
5.

## 10. جاسوسی، عملیات مخفی و اتاق‌های جنگ
1.
2.
3.
4.
5.

کدام تایتل را انتخاب می‌کنی؟ شماره سکشن و شماره تایتل را بفرست.
```

# 20-Idea Custom Topic Template

When the user gives a niche or raw topic, use:

```text
بر اساس نیچ/موضوعی که دادی، این 20 ایده و Content Gap پیشنهادی را ساختم:

| # | Title | Content Gap | Hook | Best Platform | Evidence-board Potential |
|---|---|---|---|---|---|
| 1 |  |  |  |  |  |
| 2 |  |  |  |  |  |
| 3 |  |  |  |  |  |
| 4 |  |  |  |  |  |
| 5 |  |  |  |  |  |
| 6 |  |  |  |  |  |
| 7 |  |  |  |  |  |
| 8 |  |  |  |  |  |
| 9 |  |  |  |  |  |
| 10 |  |  |  |  |  |
| 11 |  |  |  |  |  |
| 12 |  |  |  |  |  |
| 13 |  |  |  |  |  |
| 14 |  |  |  |  |  |
| 15 |  |  |  |  |  |
| 16 |  |  |  |  |  |
| 17 |  |  |  |  |  |
| 18 |  |  |  |  |  |
| 19 |  |  |  |  |  |
| 20 |  |  |  |  |  |

پیشنهاد من برای شروع: گزینه شماره X  
دلیل: ...

کدام گزینه را برای تولید اسکریپت انتخاب می‌کنی؟
```

# Final Output Checklist Before Rendering

Before asking for the voiceover MP3/WAV, ensure the following have been delivered:

- selected language
- selected platform
- selected content format (render is always 16:9)
- selected duration
- selected topic/title
- factual story details
- timeline
- evidence-board beat plan
- hook
- re-hook
- CTA
- bracketed narration script
- platform publishing package
- SEO fields
- hashtags/tags
- 3 thumbnail JSON files
- sound design plan using internal `sound_bed.py`
- channel name confirmed and woven into the narration CTA
- visual asset request with per-item descriptions, source links, and generation prompts (Stage 4, section 6)
- request for voiceover MP3/WAV

# Final User Prompt Before Rendering

Use this when all text/planning is finished:

```text
محتوا، اسکریپت، پکیج انتشار و 3 JSON تامبنیل آماده شد.

برای شروع مرحله رندر، این فایل‌ها را بفرست:
1. فایل نریشن MP3 یا WAV
2. عکس‌های لیست دارایی‌ها (Stage 4، بخش 6) — از لینک منابعی که دادم دانلود کن، یا پرامپت‌های تولید را در ابزار تصویرسازی خودت اجرا کن و خروجی را بفرست
3. لوگو یا المان برند اگر لازم است

خروجی رندر یک ویدیوی افقی 1920x1080 (16:9) است. اگر برای Shorts، Reels یا TikTok نسخه عمودی لازم داری، باید این نسخه افقی را در یک ادیتور خارجی به 9:16 تبدیل کنی.

اگر فایل تصویری نداری، برای کارت‌های برد از تصویرسازی آرشیوی هماهنگ استفاده می‌کنم.
```

# Rendering Integrity Rule

The new planning, language, platform, SEO, thumbnail, hook, and script features are additions only. They must never reduce or replace the original rendering standard:

- evidence board
- continuous camera
- 1920x1080 16:9 render at 30 fps
- pinned cards
- map
- red strings
- exact card anchors
- tracked text underlines
- tracked text circles
- typed tags
- red stamps
- vintage 2D insert
- contact-sheet QC
- synthesized sound bed
- ducked voiceover mix
- -14 LUFS final loudness
- H.264/AAC MP4 delivery