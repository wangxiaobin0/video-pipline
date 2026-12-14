---
name: video-pipeline
description: >-
  Document-driven end-to-end AI short film production workflow: creates a
  {date}-{theme} project workspace with brief.md, uses Jimeng Canvas CLI
  (dreamina-canvas) for segmented TTS voiceover & instrumental BGM, supports
  both 16:9 horizontal and 9:16 vertical formats, theme-matched visual style
  exploration or locked house style, generates scene-driven multi-shot
  storyboards with continuity audit, outputs a copy-paste Google Flow
  (Veo 3.1 - Lite) guide for user execution, and assembles 1080p 24fps
  deliverables (clean master + subtitled cut + covers) via local FFmpeg.
  Use when the user wants to produce a cinematic short video, classical poetry
  film (古诗词短片), course intro (公开课片头), or narrative short from a
  script or idea.
---

# Document-Driven Video Pipeline

A 6-step, artifact-backed short film production workflow that keeps every decision persisted in markdown files, avoids browser-agent token burn and third-party account risk on Google Flow, and automates audio generation, storyboarding, and final FFmpeg editing.

For prompt templates, theme adaptation examples, Google Flow credit tiers, and FFmpeg mixing parameters, read [references/prompts-and-ffmpeg.md](./references/prompts-and-ffmpeg.md).

## Prerequisites Check

Before creating a project, verify local tools (on macOS, ensure `PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"` in non-interactive shells):

1. **Jimeng Canvas CLI (`dreamina-canvas`)**:
   - Check `command -v dreamina-canvas` and `dreamina-canvas auth status --format json`.
   - If missing, install via `curl -fsSL https://jimeng.jianying.com/canvas-cli/install.sh | bash` and authorize with a normal free Jimeng account (`dreamina-canvas-cli` skill).
2. **FFmpeg & ffprobe**:
   - Check `command -v ffmpeg && command -v ffprobe` (on macOS, install non-interactively via `yes | brew install ffmpeg` if missing).

---

## Step 1: Initialize Project Folder & `brief.md`

Every new video starts by creating a dedicated folder in the workspace:

```text
{YYYYMMDD}-{theme}/
├── brief.md                 # Core project brief, locked style (if any) & checklist
├── script-and-audio.md      # Narration script, per-line timestamps, voice/BGM & paths
├── audio/
│   ├── lines/               # Per-sentence/act TTS clips (01.mp3, 02.mp3, ...)
│   ├── narration_final.wav  # Stitched narration with exact pauses
│   ├── bgm.mp3              # Pure instrumental BGM
│   └── timestamps.json      # Exact sentence/act start-end timestamps (from ffprobe)
├── styles/
│   └── style-comparison.md  # Theme-tailored style options & selection (skip if locked)
├── storyboard/
│   └── storyboard.md        # Shot table, per-shot subtitle placement & continuity rules
├── clips/
│   └── flow-guide.md        # Copy-paste Google Flow instructions & per-shot prompts
└── output/
    ├── subtitles.srt        # Standard timed subtitles for external NLEs
    ├── render.sh            # Reusable FFmpeg render script for fast tweaks
    ├── final_clean.mp4      # 1080p 24fps clean master (1920x1080 or 1080x1920, no burned-in text)
    ├── final.mp4            # 1080p 24fps subtitled deliverable
    └── cover_16x9.png       # Thumbnail/cover (+ cover_3x4.png for 9:16 vertical platforms)
```

1. Name the folder `{YYYYMMDD}-{theme}` using the current local date and a short filesystem-safe theme slug (e.g., `20261214-chunxiao`).
2. Write `brief.md` immediately with:
   - Theme, purpose/audience, **aspect ratio & resolution** (`16:9` -> `1920x1080` or `9:16` -> `1080x1920`), target duration, mood/tone, subtitle preference (burned-in + clean master, or clean master + `.srt` only), locked style reference (if reusing an established style), global continuity constraints, and a 6-step checklist.
   - **Lightweight Director's Notes** (kept inside `brief.md`, no separate doc): 1–2 recurring **visual motifs** (贯穿意象, e.g., lone lantern / bamboo staff / rain-streaked window), **emotional & pacing arc** (where to linger vs. peak), and **color-tone progression** (e.g., warm ochre -> cool slate -> soft dawn).
3. Confirm any missing brief details with the user before proceeding.

---

## Step 2: Lock Script, Segmented TTS & Instrumental BGM -> `script-and-audio.md`

Always lock narration and music before visuals so total runtime and cut points are fixed.

1. Draft or refine the narration script split into logical sentences/acts and save it in `script-and-audio.md`.
   - For **biographies or narrative stories** (古代名人传记/历史故事), first write a 4-line **narrative arc** (entry slice, core tension, 起/承/转/合) at the top of `script-and-audio.md` to avoid encyclopedia-style recaps; skip this for short poetry pieces.
2. **TTS Voiceover (verified free-account pricing & no Whisper)**:
   - `dreamina-canvas` TTS has no native timestamp output.
   - **Verified free-account model**: Use `seedtts3` (~`2 credits` per call, flat floor for both short sentences and ~140-char paragraphs; do **not** default to `minimax_speech_2.8_hd` on free accounts — despite `vipRequired: false` in catalog, server `node quote` rejects it with `code 5006 VIP required`). Always check live `node quote` before spending credits.
   - **Cost-efficient timestamping & watermark trim (no Whisper)**:
     - **Default (cheapest, best prosody)**: Generate the narration in **1 single pass** (`~2 credits`), adjust tempo slightly (~`0.92x`) if rushed, and use FFmpeg `silencedetect` to find `[silence_start, silence_end]` gaps. Use tiered thresholds if reverb/breath floors hide pauses (`n=-35dB:d=0.15` -> `n=-28dB:d=0.08` -> `n=-22dB:d=0.06`).
     - **Trim Jimeng free-account spoken watermark**: Free `seedtts3` appends a ~1.3s spoken `"音频由AI生成"` tag at the very end after a ~0.5–0.7s pause; always inspect the final silence gap and trim at its midpoint with fade-out so the spoken watermark is excluded.
     - **FFmpeg PTS safety**: Always place `-ss` **before** `-i` AND put `asetpts=PTS-STARTPTS` **before** `afade` when slicing acts (`10–20ms` micro `afade`, cutting at silence midpoints `(silence_start + silence_end) / 2`), then verify every 10s window of `narration_final.wav` with `volumedetect` so no act is accidentally muted by stale PTS.
     - **Act-level split (when exact act padding or per-act retakes are needed)**: Split only by coarse acts (**3–5 calls**, `~6–10 credits` total — never split into 10–20 tiny sentence calls due to the 2-credit per-call floor), measure each with `ffprobe`, and stitch with `0.8–1.5s` silent gaps.
     - **Zero-credit fallback**: `edge-tts` provides native `WordBoundary` timestamps if needed.
3. **Instrumental BGM**:
   - Generate a pure instrumental BGM slightly longer than the narration (explicitly **no vocals / no lyrics**) using `dreamina-canvas node create audio --mode music --model seed_music_1.0` (verified free-account accessible, `~6 credits` for 70s; confirm live `node quote` first), save to `audio/bgm.mp3`.
4. Confirm audio pacing and timestamps with the user before visual work.

---

## Step 3: Theme-Tailored Style Selection -> `styles/style-comparison.md` (Skippable Once Style Stabilizes)

- **If `brief.md` already locks an established style reference**: copy/link that reference into `styles/` and skip straight to Step 4.
- **For a new theme or early exploration**:
  1. Recommend **3–6 distinct visual styles tailored to the theme** (more options early on; fewer once preferences narrow).
  2. Pick **one iconic moment** from the script and generate all candidate styles in the brief's target aspect ratio (`16:9` or `9:16`) using Gemini (`Nano Banana 3` / `image-generator`), with clean negative space and **strictly no text or watermarks**. Launch in batches of **2–3** (avoid 5+ simultaneous calls which can trigger transient `503 No capacity`, retrying single failures), and convert `.jpg` outputs from the artifact directory into `styles/` PNGs via `ffmpeg`.
  3. Save to `styles/`, write `styles/style-comparison.md` with a comparison table and prompts, wait for the user's pick, and record the locked style in `brief.md`.

---

## Step 4: Scene-Driven Storyboard & Continuity Audit -> `storyboard/storyboard.md`

1. Lock the chosen style image as the visual anchor.
2. Break the script into shots **driven by scenes, narrative beats, and audio durations** (do not force a fixed shot count; keep Veo's 8s clip length in mind — if a closing sentence + 5s outro exceeds 8s, split into two shots such as `12a` + `12b` rather than forcing heavy slow-mo).
3. Write `storyboard/storyboard.md` as a structured table:
   `Shot ID | Act | Timecode | Narration / Subtitle | Subtitle Placement | Shot Scale | Visual Description | Continuity Rules | Image Path`
   - **Per-shot subtitle placement**: specify where text belongs for *each* shot individually (e.g., `left-vertical`, `right-vertical`, `bottom-center`, `none`) based on that frame's actual composition — never hardcode one global position across all videos.
4. **Prompting & poetic mood rules** (also consult `nano-banana-3-best-practices` when generating images):
   - Use one consistent assembly order for every shot: `[Locked Style Block] + [Shot Scale & Camera Angle] + [Subject & Fixed Appearance/Costume] + [Poetic Setting, Weather & Light] + [Composition & Subtitle Negative Space] + [Continuity Exclusions] + [Negative]`.
   - **Character/prop anchor & `i2i` framing control**: for biographies or recurring figures, lock a hero reference image first and pass it alongside fixed appearance descriptors across subsequent shots. When using `i2i` with a hero anchor for wide closing/transition shots, explicitly instruct changing camera angle/scale and omitting anchor foreground props (e.g., stone railings) so the finale does not clone an earlier shot.
   - **Quota fallback (`429 RESOURCE_EXHAUSTED` on Nano Banana 3)**: if `image-generator` hits quota exhaustion during multi-shot generation, seamlessly continue via `dreamina-canvas node create image --mode i2i --model seedream_5.0_lite --ratio <16:9|9:16> --resolution 2K --ref res:<uploaded_anchor_id>` (~3 credits/image). Free Jimeng accounts stamp small corner marks (`AI生成` / `即梦AI`): apply a centered ~6% FFmpeg crop (e.g. `1440x2560` -> `crop=1260:2240:90:160,scale=1080:1920`) to remove them cleanly; when re-rolling, download to a temp file first since `resource download` does not overwrite existing paths.
   - **Translate emotion into concrete imagery (古诗词/传记意境)**: never write vague words like "sad" or "poetic"; express mood via weather, light, props, scale contrast, and restrained human posture (back view, side profile, lowered gaze, paused brush — avoid direct-to-camera smiling/staring).
   - **Shot-scale variety & visual transitions**: Mix `微距 (Macro)`, `特写 (Close-up)`, `中景 (Medium)`, and `远景/全景 (Wide)` naturally per scene, and link adjacent shots by gaze, motion, or cause-and-effect (e.g., figure looking down at a letter -> macro of ink and flickering candle) rather than disconnected slides.
5. **Continuity & strict no-text audit**:
   - Explicitly list fixed and forbidden props per act.
   - **Never** generate text, subtitles, or watermarks inside storyboard images or Google Flow videos (`no text, no watermark`).
   - Generate each frame into `storyboard/` (`01_...png`, `02_...png`, ...), inspect every frame, and re-roll any shot with continuity breaks, AI plastic gloss, or stray text.
6. Confirm approved frames with the user.

---

## Step 5: Generate Google Flow Guide & User Handoff -> `clips/flow-guide.md`

Generate a copy-paste-ready operation guide in `clips/flow-guide.md` and hand off to the user:

1. **Global Flow setup** at the top of `clips/flow-guide.md`:
   - URL: `https://labs.google/fx/tools/flow` (redirects to `flow.google.com`)
   - Recommended settings: `视频` -> `Veo 3.1 - Lite` -> `<16:9 or 9:16 per brief.md>` -> `720p` -> `8 秒` -> `x1`
   - **Download rule**: Download the default **`720p`** clips directly — **do not** spend extra credits/time upscaling/re-rendering in Flow (Step 6 handles crisp 1080p Lanczos scaling + vector/Pillow overlays locally without smearing hand-painted/gongbi linework).
   - Drag all `storyboard/` PNGs into left-side `「上传的内容」`.
   - Default to **single start-frame (`「开始」` filled, `「结束」` blank)**; only mark start+end for locked-camera push-in or focus pull.
2. **Per-shot copy-paste cards** (`01`..`N`):
   - Start frame filename, end frame (`留空` by default; only use Veo's 2-keyframe start+end interpolation for matched-angle time lapses or gentle state transitions like candle burning down or dusk-to-lantern, explicitly describing the intermediate transition in the prompt).
   - **Veo 3.1 motion prompt rules**:
     - Limit each 8s clip to **1 slow primary motion + 1 subtle environmental motion + 1 explicit camera move** (favor stillness in figures while nature moves — drifting mist, flickering candlelight, swaying sleeve/willow, falling rain).
     - **Audio lock**: always include `no dialogue, no speech, no background music` plus only the specific ambient sound wanted (prevents Veo gibberish speech or unwanted music).
     - **Style lock for hand-painted / vintage paper styles**: explicitly append `preserve hand-painted brushwork and vintage paper grain, subtle gentle motion only, do not shift into photorealistic 3D` to reduce boiling/style drift.
   - Suggested filename in `clips/` (`01.mp4`..`N.mp4`, or keep default Flow names for auto-matching in Step 6).
3. Summarize the guide and **stop to wait** until the user finishes downloading clips into `clips/` and notifies you.

---

## Step 6: FFmpeg 1080p 24fps Assembly & Dual-Master Delivery -> `output/`

Once the user confirms clips are in `clips/`:

1. **Clip inventory & auto-matching**:
   - Inspect every clip in `clips/` with `ffprobe`. If filenames don't match `01.mp4`..`N.mp4`, extract first frames, match them against `storyboard/`, and confirm any ambiguity with the user.
2. **Font discovery**:
   - Scan local system fonts (`fc-list` if installed, or `find /System/Library/Fonts /Library/Fonts ~/Library/Fonts` on macOS, e.g. `/System/Library/Fonts/Supplemental/Songti.ttc`) and choose an appropriate font for the theme.
3. **Build reusable `output/render.sh`**:
   - Video: `1920x1080` (`16:9`) or `1080x1920` (`9:16`), `24fps`, `yuv420p`, H.264. Never use `zoompan`; use `scale={W}:{H}:flags=lanczos`.
   - Transitions: hard cuts within acts; `0.7s` fade-to-black between acts; `0.6–1.4s` cross-dissolve where emotionally continuous; `5s` outro hold + fade-out.
   - Audio mix: narration `1.18`, BGM `0.31` with `sidechaincompress` (`threshold=0.03:ratio=3.0:attack=80:release=500`), Veo native ambient `0.30`, master `alimiter=limit=0.95`.
   - **Always output a clean master first (`output/final_clean.mp4`)** plus `output/subtitles.srt` so the user can adjust text in any NLE without re-editing.
   - **Dynamic per-shot subtitles -> `output/final.mp4`** (when burned-in subtitles are wanted):
     - Read each shot's placement from `storyboard/storyboard.md` and timing from `audio/timestamps.json`.
     - For **vertical Chinese text**: render crisp transparent PNG overlays via `uv run --with pillow` (avoids system Python dependency issues and `libass` vertical-CJK bugs) and composite with FFmpeg fade-in/out at each shot's designated coordinates.
     - For **horizontal subtitles**: generate `.ass` with per-line positioning (`\pos`) and burn via FFmpeg `ass=`.
4. **Generate Cover / Thumbnail -> `output/cover_16x9.png` / `output/cover_3x4.png`**:
   - Select the strongest hero frame from `storyboard/` or generate one dedicated **no-text** hero cover artwork in the locked visual style with clear subject focus and uncluttered title space. Always compute Pillow crop/resize bounds dynamically from `hero.size` (never hardcode `1080x1920`, as `image-generator` outputs vary e.g. `896x1600`).
   - Composite the prominent main title (poem title or historical figure name), optional short 1-line subtitle, and optional restrained vermilion seal stamp via `uv run --with pillow` using local Songti/calligraphy fonts (avoids AI-garbled Chinese strokes and stays readable at small mobile thumbnail sizes).
   - Output `output/cover_16x9.png` (`1920x1080`) for `16:9` projects and `output/cover_3x4.png` (`1242x1660`, plus optional `cover_16x9.png`) for `9:16` vertical platforms.
5. **Render & verify**:
   - Run `output/render.sh`, check `output/final_clean.mp4` and `output/final.mp4` with `ffprobe`, extract 3–5 preview frames plus inspect `output/cover_16x9.png` visually for readability and alignment, update `brief.md` checklist, and deliver clickable links.

---

## Continuous Skill Self-Audit

During execution, actively watch for workflow friction, inaccurate assumptions, tool/API surprises, or prompt weaknesses:
- Be direct and candid — do **not** flatter or gloss over issues; call out flaws in either the Skill or the user's request as soon as they appear.
- Log concrete friction points or better patterns in `brief.md` under `## Retrospective / Skill Improvements` as you go.
- At natural checkpoints or at the end of Step 6, propose specific, actionable edits to `SKILL.md` / `references/prompts-and-ffmpeg.md` and apply them once the user approves.
