---
name: video-pipeline
description: >-
  Document-driven end-to-end AI short film production workflow simulating a real
  film crew: Step 1 Director's Research & Tone Lock (context, creative occasion,
  anti-drift guardrail) in brief.md; Step 2 automated TTS voiceover &
  instrumental BGM via Jimeng Canvas CLI (dreamina-canvas); Step 3 Google Flow
  copy-paste guide for theme-matched visual style exploration & neutral-backdrop
  Character Design Sheet (anti-pose-clone); Step 4A cinematic storyboard &
  camera-movement script approval (anti-literalism, 4-law cross-shot continuity,
  anti-dead-eye acting); Step 4B & Step 5 copy-paste Google Flow guides for
  parallel manual Nano Banana 3 image generation and Veo 3.1 Lite motion-only
  I2V video generation; and Step 6 automated local FFmpeg 1080p 24fps dual-master
  assembly (clean master + dynamic vertical/horizontal subtitles + Pillow cover).
  Use when the user wants to produce a cinematic short video, classical poetry
  film (古诗词短片), course intro (公开课片头), or narrative short from a
  script or idea.
---

# Document-Driven Video Pipeline

A 6-step, artifact-backed short film production workflow simulating a real film production crew. It keeps every decision persisted in markdown files, automates audio (`dreamina-canvas`) and final 1080p 24fps editing (`FFmpeg` + `Pillow`), and outputs **parallel copy-paste Google Flow guides** for the user to run image (`Nano Banana 3`) and video (`Veo 3.1 - Lite`) generation directly in the Flow web UI (much faster than sequential MCP/CLI runs and zero single-profile lock or proxy bottlenecks).

For prompt templates, Google Flow manual card formats, Veo 3.1 I2V 4-part motion-only methodology, theme adaptation examples, Google Flow credit tiers, vintage style presets, and FFmpeg mixing parameters, read [references/prompts-and-ffmpeg.md](./references/prompts-and-ffmpeg.md).

## Global Interaction & Review Discipline

- **Always show the full table / plan inline in chat** whenever asking the user to approve a brief, visual style, storyboard script, or Google Flow guide — never hide key details behind a bare multiple-choice prompt.
- **Zero-cost iteration first**: Always lock Director's Tone -> Script & Audio -> Visual Style & Character Sheet -> Storyboard & Camera-Movement Script *before* generating storyboard images, and audit all storyboard frames *before* generating videos.

## Prerequisites Check

Before creating a project, verify local tools (on macOS, ensure `PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"` in non-interactive shells):

1. **Jimeng Canvas CLI (`dreamina-canvas`)**:
   - Check `command -v dreamina-canvas` and `dreamina-canvas auth status --format json`.
   - If missing, install via `curl -fsSL https://jimeng.jianying.com/canvas-cli/install.sh | bash` and authorize with a normal free Jimeng account (`dreamina-canvas-cli` skill).
2. **FFmpeg & ffprobe**:
   - Check `command -v ffmpeg && command -v ffprobe` (on macOS, install non-interactively via `yes | brew install ffmpeg` if missing).
3. **Google Flow Web Access (User-Executed)**:
   - User runs image (`Nano Banana 3`) and video (`Veo 3.1 - Lite`) generation directly in `https://labs.google/fx/tools/flow` (`flow.google.com`) using the copy-paste guides generated in Steps 3, 4B, and 5 (allowing parallel batch submission in the browser).

---

## Step 1: Director's Research, Tone Lock & Project Init -> `brief.md`

Every great short film starts with **understanding the work before touching visuals** — never jump to isolated visual tricks or literal illustration before locking the dramatic tone.

Create a dedicated folder in the workspace:

```text
{YYYYMMDD}-{theme}/
├── brief.md                   # Director's Research, Tone Lock, specs & checklist
├── script-and-audio.md        # Narration script, per-line timestamps, voice/BGM & paths
├── audio/
│   ├── lines/                 # Per-sentence/act TTS clips (01.wav, 02.wav, ...)
│   ├── narration_final.wav    # Stitched narration with exact pauses
│   ├── bgm.mp3                # Pure instrumental BGM
│   └── timestamps.json        # Exact sentence/act start-end timestamps (from ffprobe)
├── styles/
│   ├── style-comparison.md    # Style options, Flow prompts, subject calibration & pick
│   └── character_sheet.png    # Neutral light-gray studio Character Design Sheet
├── storyboard/
│   ├── storyboard.md          # Complete shot + camera-move + continuity script (Step 4A)
│   ├── flow-image-guide.md    # Copy-paste Google Flow image prompts & reference mapping (Step 4B)
│   └── to_upload/             # Cleanly named PNGs for 1-drag upload into Google Flow
├── clips/
│   ├── flow-video-guide.md    # Copy-paste Google Flow Veo 3.1 I2V motion prompts (Step 5)
│   └── *.mp4                  # User-downloaded 720p clips (auto-matched by first frame)
└── output/
    ├── subtitles.srt          # Standard timed subtitles for external NLEs
    ├── render.sh              # Reusable FFmpeg render script for fast tweaks
    ├── final_clean.mp4        # 1080p 24fps clean master (no burned-in text)
    ├── final.mp4              # 1080p 24fps subtitled deliverable
    └── cover_16x9.png         # Thumbnail/cover (+ cover_3x4.png for 9:16 vertical platforms)
```

1. Name the folder `{YYYYMMDD}-{theme}` using the current local date and a short filesystem-safe theme slug (e.g., `20261215-qingpingdiao-1`).
2. Write `brief.md` immediately with:
   - **Director's Research & Tone Lock (导演案头解构 — Master North Star for Steps 2–6)**:
     - **Core Expression (整篇内核)**: What is the poem/story *truly* expressing beneath its surface words?
     - **Historical Context & Creative Occasion (时代背景与创作契机)**: In what real moment/setting was it created (e.g., Li Bai summoned half-drunk to the imperial Chenxiang Pavilion during High Tang spring peony season)?
     - **Unified Emotional & Aesthetic Tone (全片基调)**: The single emotional temperature, primary world/setting, and reality-vs-dream relationship that governs audio, visual style, scenes, shots, and camera moves.
     - **Anti-Drift Guardrail (禁止跑偏红线)**: Explicitly name the *wrong* tonal clichés to avoid (e.g., do NOT turn High Tang court splendor into desolate lonely cultivation-fantasy or plain Hanfu park photography).
   - **Project Specs**: purpose/audience, **aspect ratio & resolution** (`16:9` -> `1920x1080` or `9:16` -> `1080x1920`), target duration & shot density, subtitle preference (burned-in + clean master, or clean master + `.srt` only), locked style reference (if reusing an established style), global continuity constraints, and a 6-step checklist.
   - **Lightweight Director's Notes** (derived strictly from the Tone Lock): 1–2 recurring **visual motifs** (贯穿意象), **narrative & pacing arc** (起/承/转/合), and **color/lighting progression**.
3. Present the **Director's Research & Tone Lock** + project specs inline and confirm with the user before proceeding to Step 2.

---

## Step 2: Lock Script, Segmented TTS & Instrumental BGM -> `script-and-audio.md`

Always lock narration and music before visuals so total runtime and cut points are fixed.

1. Draft or refine the narration script split into logical sentences/acts and save it in `script-and-audio.md`.
   - For **biographies or narrative stories** (古代名人传记/历史故事), first write a 4-line **narrative arc** (entry slice, core tension, 起/承/转/合) at the top of `script-and-audio.md` to avoid encyclopedia-style recaps; skip this for short poetry pieces.
2. **TTS Voiceover (verified free-account pricing & no Whisper)**:
   - `dreamina-canvas` TTS has no native timestamp output.
   - **Verified free-account model**: Use `seedtts3` (~`2 credits` per call, flat floor for both short sentences and ~140-char paragraphs; do **not** default to `minimax_speech_2.8_hd` on free accounts — server `node quote` rejects it with `code 5006 VIP required`). Always check live `node quote` before spending credits.
   - **Cost-efficient timestamping & watermark trim (no Whisper)**:
     - **Default (cheapest, best prosody)**: Generate the narration in **1 single pass** (`~2 credits`), adjust tempo slightly (~`0.92x`) if rushed, and use FFmpeg `silencedetect` to find `[silence_start, silence_end]` gaps. Use tiered thresholds if reverb/breath floors hide pauses (`n=-35dB:d=0.15` -> `n=-28dB:d=0.08` -> `n=-22dB:d=0.06`).
     - **Trim Jimeng free-account spoken watermark**: Free `seedtts3` appends a ~1.3s spoken `"音频由AI生成"` tag at the very end after a ~0.5–0.7s pause; always inspect the final silence gap and trim at its midpoint with fade-out so the spoken watermark is excluded.
     - **FFmpeg PTS safety**: Always place `-ss` **before** `-i` AND put `asetpts=PTS-STARTPTS` **before** `afade` when slicing acts (`10–25ms` micro `afade`, cutting at silence midpoints `(silence_start + silence_end) / 2`), then verify every segment of `narration_final.wav` with `volumedetect` so no act is accidentally muted by stale PTS.
     - **Breathing pauses & re-timing safety**: Always preserve the watermark-free per-sentence/act slices in `audio/lines/*.wav` so if Step 4A expands shot count, you can re-stitch wider inter-line instrumental pauses (`2.5–5.5s`) at **0 extra credits** without re-generating TTS.
     - **Act-level split (when exact act padding or per-act retakes are needed)**: Split only by coarse acts (**3–5 calls**, `~6–10 credits` total — never split into 10–20 tiny sentence calls due to the 2-credit per-call floor), measure each with `ffprobe`, and stitch with silent gaps.
     - **Zero-credit fallback**: `edge-tts` provides native `WordBoundary` timestamps if needed.
3. **Instrumental BGM**:
   - Generate a pure instrumental BGM with **15–20s extra headroom** beyond initial narration length (e.g., 45–50s for a ~30s poem, so Step 4A shot expansion never outgrows the music; explicitly **no vocals / no lyrics**) using `dreamina-canvas node create audio --mode music --model seed_music_1.0` (verified free-account accessible, `~6 credits`; confirm live `node quote` first), save to `audio/bgm.mp3`.
4. Present the audio timing table inline and confirm pacing with the user before visual work.

---

## Step 3: Visual Style Exploration & Neutral Character Sheet (Google Flow Manual Guide) -> `styles/style-comparison.md`

- **If `brief.md` already locks an established style & character sheet**: copy/link them into `styles/` and skip straight to Step 4A.
- **For a new theme or character**:
  1. Recommend **3–4 distinct visual styles tailored to the Step 1 Tone Lock** and write copy-paste **Nano Banana 3** prompts (same iconic anchor moment, target aspect `16:9` or `9:16`, clean negative space, strictly `no text, no watermark`) into `styles/style-comparison.md`.
  2. **Hand off to user**: User opens Google Flow (`https://labs.google/fx/tools/flow`), creates 1 project for this film, submits the 3–4 style prompts **in parallel** (`图片` -> `Nano Banana 3` -> `<16:9|9:16>`), picks their favorite style, saves it to `styles/`, and shares any **subject/character calibration** (e.g., slenderness, costume opulence, age, makeup, royal headdress).
  3. **Neutral-Backdrop Character Design Sheet (Anti-Pose-Clone & Status Fidelity Rule)**:
     - **Costume & Status Fidelity Check (身份与服化道历史校核)**: Before drafting the Character Sheet prompt, explicitly verify that costume fabric, colors, headdress, and makeup match the character's historical era and social status (e.g., High Tang Imperial Consort = gold-and-kingfisher peony crown, floral *huadian*, crimson-gold brocade wide-sleeved robe — never plain pale maid attire; exiled scholar = coarse hemp robe and bamboo staff).
     - **Never** use a dramatic scene shot (e.g., leaning on a railing in side profile) as the reference image for downstream character shots — image models will clone the pose, railing, and camera angle across the entire film!
     - Write a copy-paste prompt for **1 clean Character Design Sheet** (`styles/character_sheet.png`, `16:9`, **neutral light-gray studio backdrop + bright even studio lighting**, front / side / back full-body turnaround + facial/costume detail close-up, strictly no railings or scene props). Keep Scene Boards strictly **person-free**.
     - User generates it in Flow, saves it to `styles/character_sheet.png` (and keeps it in the Flow project library as the sole character reference), and confirms visually before Step 4A.

---

## Step 4: Two-Phase Storyboard (4A Script & Camera-Move Approval -> 4B Google Flow Image Guide) -> `storyboard/`

Never generate storyboard images before the user approves the shot list and camera choreography.

### Step 4A: Cinematic Storyboard & Camera-Movement Script (Zero-Cost Gate)
1. **Director's Imagination & Anti-Literalism Rules (导演意象思维)**:
   - **Never translate text literally like an illustrated dictionary**: when a line says "Yellow River rushing from heaven" (君不见黄河之水天上来), showing an empty river is merely correct — framing **a lone, small poet's silhouette standing on the cliff edge facing the roaring torrents** creates awe, scale contrast, and emotional perspective.
   - **Anchor scale, perspective, and subtext**: ask "whose eyes are we seeing through?", "what human trace (back-view silhouette, grazing hand, trailing silk across a rail) turns scenery into cinema?", and "what lies *beyond* the literal words?".
   - **Never** default to a flat "1 poem line = 1 static shot" slideshow unless the user explicitly asks for a minimal budget cut. Split beats into **metaphor/synesthesia montage** and varied shot scales (`大远景 / 远景 / 全景 / 中景 / 近景 / 特写 / 微距`).
2. **Four Laws of Cross-Shot Continuity (跨镜衔接四法则)**:
   - **Law 1 (`ending_frame_desc` drives next shot)**: Record each shot's ending state (subject screen position, facing/gaze direction, posture, camera angle) and design the next shot's opening angle/scale directly against it.
   - **Law 2 (Mandatory shot-scale jump `≥ 1` tier)**: Never cut `Medium -> Medium` or `Close-up -> Close-up` (`Wide -> Full -> Medium -> Close-up -> Macro`).
   - **Law 3 (180-degree axis lock — 不越轴)**: Within the same scene, keep the subject's screen side and gaze/facing direction consistent across cuts.
   - **Law 4 (`> 30°` camera angle change)**: When cutting between two shots of the same subject, shift the camera horizontally by `> 30°` (without crossing the axis).
3. **Acting & Anti-"Dead-Fish-Eye" Rules (表演与眼神生命)**:
   - **Closer scale = smaller motion**: In close-ups, keep only subtle eye-line life and one inner thought.
   - **Eye life (治死鱼眼)**: Give every character shot one concrete gaze behavior (eye leads the head, subtle blink cadence, shifting focus — never frozen staring).
   - **State over 3-step chains**: Describe an active *state* rather than a 3-step sequential action chain.
   - **Veo Portrait Safety Tip**: For photorealistic human close-ups, prefer graceful **three-quarter or over-the-shoulder side profiles** over tight front-facing celebrity-like portraits (prevents Veo 3.1's `prominent person` false-positive filter in Step 5).
4. Write the complete **Storyboard & Camera-Movement Script** into `storyboard/storyboard.md` with all columns:
   `Shot ID | Act & Timecode | On-Screen Verse | Subtitle Placement | Shot Scale | Visual Composition & Subject Action | Camera Movement & Environmental Motion | Ending Frame State (Screen Pos / Gaze / Angle) | Transition to Next Shot | Continuity Rules | Image Path`
5. **Present the full script table inline in chat** and **wait for the user's approval** before Step 4B.

### Step 4B: Copy-Paste Google Flow Image Guide & Continuity Audit -> `storyboard/flow-image-guide.md`
Once Step 4A is approved:
1. Write `storyboard/flow-image-guide.md` with copy-paste **Nano Banana 3** prompts for every shot (`16:9` or `9:16`, strictly `no text, no watermark`), clearly specifying for each shot:
   - Whether to attach **`styles/character_sheet.png`** (for character shots) or **no character ref** (for pure scenery/macro/prop shots).
   - Consistent prompt order: `[Locked Style Block] + [Shot Scale & Camera Angle] + [Subject & Calibrated Appearance/Costume] + [Poetic Setting, Weather & Light] + [Composition & Subtitle Negative Space] + [Continuity Exclusions] + [Negative]`.
   - Suggested local filename in `storyboard/` (e.g., `01_...png` .. `N_...png`).
2. Present the copy-paste cards inline and **wait** for the user to batch-generate them in Google Flow and save them into `storyboard/`.
3. **Continuity, No-Text Audit & Version Archiving**: Visually inspect every frame in `storyboard/` via `read_file` for character/costume consistency, pose variety (no cloned poses), clean subtitle negative space, and zero stray text/watermarks. Whenever re-rolling or upgrading a shot/character version, move superseded files into `storyboard/archive/` (and `clips/archive/` in Step 5) so active directories contain **only** the current final set.

---

## Step 5: Copy-Paste Google Flow Video Guide & User Handoff -> `clips/flow-video-guide.md`

1. **Zero-Friction Upload Staging (Local Finder + Clear Naming)**:
   - Copy the approved storyboard frames into `storyboard/to_upload/` with clear numbered Chinese/slug names (e.g., `01_醉笔轩窗.png`, `02a_绯金云袖.png`, ...), run `open <project>/storyboard/to_upload/` on macOS so Finder pops up immediately, and explicitly state at the top of the reply: *"Drag the files from the opened local Finder folder into Flow's left upload panel, then paste each pure-text prompt block below in parallel."* (Never let the user think those local filenames exist inside Flow's remote gallery.)
2. **Generate `clips/flow-video-guide.md`** with:
   - **Global Flow setup**:
     - URL: `https://labs.google/fx/tools/flow` (`flow.google.com`)
     - Recommended settings: `视频` -> `Veo 3.1 - Lite` -> `<16:9 or 9:16 per brief.md>` -> `720p` -> `8 秒` -> `x1`
     - **Download rule**: Download the default **`720p`** clips directly into `clips/` — **do not** spend extra credits/time upscaling in Flow (Step 6 handles crisp 1080p Lanczos scaling + vector/Pillow overlays locally).
     - Default to **single start-frame (`「开始」` filled, `「结束」` blank)**; only mark start+end for matched-angle time lapses or state transitions.
   - **Per-shot copy-paste cards** using the **Veo 3.1 I2V Motion-Only 4-Part Formula** (see `references/prompts-and-ffmpeg.md` §2.2):
     - **Golden I2V Rule — Prompt for Motion Only**: Do **NOT** re-describe the character's face, costume, lighting, or background already locked in the start frame (avoids token competition and face/style drift).
     - `[1. Single-axis Camera Move & Speed] + [2. One Restrained Subject Micro-Action + Eye Life] + [3. Concrete Environmental Physics] + [4. Explicit Audio Lock]`.
     - **Audio lock** (dedicated final sentence): `Audio: <specific natural ambience only>. No dialogue, no speech, no background music.`
     - **Hand-painted / vintage paper style lock**: append `Preserve hand-painted brushwork and vintage paper grain, subtle gentle motion only, do not shift into photorealistic 3D.` when applicable.
     - **Safety wording**: Avoid celebrity-like titles in tight portraits; if Veo triggers `prominent person` block, immediately provide a safer side-profile / medium-close-up start frame prompt.
3. Present all copy-paste cards inline and **stop to wait** until the user downloads the clips into `clips/` (original Flow filenames are fine — Step 6 auto-matches them!).

---

## Step 6: FFmpeg 1080p 24fps Assembly & Dual-Master Delivery -> `output/`

Once the user confirms clips are in `clips/`:

1. **Clip inventory & auto-matching**:
   - Inspect every clip in `clips/` with `ffprobe`. If filenames are default Flow names, extract first frames into `output/match_frames/`, match them cleanly against `storyboard/`, and confirm any ambiguity with the user.
2. **Font discovery**:
   - Scan local system fonts (`fc-list` if installed, or `find /System/Library/Fonts /Library/Fonts ~/Library/Fonts` on macOS, e.g. `/System/Library/Fonts/Supplemental/Songti.ttc`) and choose an appropriate font for the theme.
3. **Build reusable `output/render.sh`**:
   - Video: `1920x1080` (`16:9`) or `1080x1920` (`9:16`), `24fps`, `yuv420p`, H.264. Never use `zoompan`; use `scale={W}:{H}:flags=lanczos`.
   - Transitions: follow the transitions locked in Step 4A `storyboard.md` (hard cuts / `0.04s` micro-fades within acts; `0.7–1.0s` cross-dissolve or fade-to-black between acts; `4.5–5.5s` outro hold + fade-out).
   - Audio mix: narration `1.18`, BGM `0.31` with `sidechaincompress` (`threshold=0.03:ratio=3.0:attack=80:release=500`), Veo native ambient `0.30`, master `alimiter=limit=0.95`.
   - **Always output a clean master first (`output/final_clean.mp4`)** plus `output/subtitles.srt` so the user can adjust text in any NLE without re-editing.
   - **Dynamic per-shot subtitles -> `output/final.mp4`** (when burned-in subtitles are wanted):
     - Read each shot's placement from `storyboard/storyboard.md` and timing from `audio/timestamps.json`.
     - For **vertical Chinese text**: render crisp transparent PNG overlays via `uv run --with pillow` (avoids system Python dependency issues and `libass` vertical-CJK bugs) and composite with FFmpeg fade-in/out at each shot's designated coordinates. **Background-luminance adaptive ink**: measure average brightness `L` in each shot's subtitle bounding box — on very bright skies/clouds/xuan paper (`L > 185`), switch automatically to deep ink-charcoal text with a subtle warm halo; on dark/mid tones, use warm ivory text with soft dark drop shadow.
     - For **horizontal subtitles**: generate `.ass` with per-line positioning (`\pos`) and burn via FFmpeg `ass=`.
4. **Generate Cover / Thumbnail -> `output/cover_16x9.png` / `output/cover_3x4.png`**:
   - Select the strongest hero frame from `storyboard/` (always computing Pillow crop/resize bounds dynamically from `hero.size`, never hardcoding dimensions).
   - Composite the prominent main title (poem title or historical figure name), optional short 1-line subtitle, and optional restrained vermilion seal stamp via `uv run --with pillow` using local Songti/calligraphy fonts (avoids AI-garbled Chinese strokes and stays readable at small mobile thumbnail sizes).
   - Output `output/cover_16x9.png` (`1920x1080`) for `16:9` projects and `output/cover_3x4.png` (`1242x1660`, plus optional `cover_16x9.png`) for `9:16` vertical platforms.
5. **Render & verify**:
   - Run `output/render.sh`, check `output/final_clean.mp4` and `output/final.mp4` with `ffprobe`, extract 4–5 QA preview frames plus inspect the cover visually for readability and alignment, update `brief.md` checklist, and deliver clickable links.

---

## Continuous Skill Self-Audit

During execution, actively watch for workflow friction, inaccurate assumptions, tool/API surprises, or prompt weaknesses:
- Be direct and candid — do **not** flatter or gloss over issues; call out flaws in either the Skill or the user's request as soon as they appear.
- Log concrete friction points or better patterns in `brief.md` under `## Retrospective / Skill Improvements` as you go.
- At natural checkpoints or at the end of Step 6, propose specific, actionable edits to `SKILL.md` / `references/prompts-and-ffmpeg.md` and apply them once the user approves.
