---
name: video-pipeline
description: >-
  Document-driven end-to-end AI short film production workflow: creates a
  {date}-{theme} project workspace with brief.md, uses Jimeng Canvas CLI
  (dreamina-canvas) for segmented TTS voiceover & instrumental BGM, supports
  both 16:9 horizontal and 9:16 vertical formats, automates theme-matched style
  exploration, scene-driven storyboard & camera-movement scripting (Step 4A
  script approval before Step 4B image generation via Nano Banana 3 / 2.1),
  and Veo 3.1 Lite / Omni 1.2 Flash video generation via gflow-mcp with strict
  credit-safety gates, and assembles 1080p 24fps deliverables (clean master +
  subtitled cut + covers) via local FFmpeg.
  Use when the user wants to produce a cinematic short video, classical poetry
  film (古诗词短片), course intro (公开课片头), or narrative short from a
  script or idea.
---

# Document-Driven Video Pipeline

A 6-step, artifact-backed short film production workflow that keeps every decision persisted in markdown files, automates audio via `dreamina-canvas`, automates image & video generation via **`gflow-mcp`** (Google Flow), enforces a **script-and-camera-move approval gate before image generation**, and handles final 1080p 24fps editing locally via FFmpeg.

For prompt templates, `gflow-mcp` call shapes, headless Flow project initialization, error/spend-safety rules, theme adaptation examples, Google Flow credit tiers, and FFmpeg mixing parameters, read [references/prompts-and-ffmpeg.md](./references/prompts-and-ffmpeg.md).

## Global Interaction & Review Discipline

- **Always show the full table / plan inline in chat** whenever asking the user to approve a brief, visual style, storyboard script, or video credit budget — never hide key details behind a bare multiple-choice prompt.
- **Zero-cost iteration first**: Always lock text/script/camera choreography *before* generating images, and lock all storyboard images + credit budget *before* generating videos.

## Prerequisites Check

Before creating a project, verify local tools and MCP connectivity (on macOS, ensure `PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"` in non-interactive shells):

1. **Google Flow MCP (`gflow-mcp`)**:
   - Always call registered `gflow-mcp` tools directly — **do not** shell out to `gflow ...` CLI commands when an equivalent MCP tool exists.
   - Run `gflow_auth_status` (0 credits) to verify the Flow session is valid. If missing/expired, ask the user to run `gflow auth login --browser chrome` in their terminal (interactive login is CLI-only).
   - Run `gflow_list_models` (0 credits) to confirm active models (`retires_on: null`).
2. **Jimeng Canvas CLI (`dreamina-canvas`)**:
   - Check `command -v dreamina-canvas` and `dreamina-canvas auth status --format json`.
   - If missing, install via `curl -fsSL https://jimeng.jianying.com/canvas-cli/install.sh | bash` and authorize with a normal free Jimeng account (`dreamina-canvas-cli` skill).
3. **FFmpeg & ffprobe**:
   - Check `command -v ffmpeg && command -v ffprobe` (on macOS, install non-interactively via `yes | brew install ffmpeg` if missing).

---

## Step 1: Director's Research, Tone Lock & Project Init -> `brief.md`

Every great short film starts with **understanding the work before touching visuals** — never jump to isolated visual tricks or literal illustration before locking the dramatic tone.

Create a dedicated folder in the workspace:

```text
{YYYYMMDD}-{theme}/
├── brief.md                 # Video theme, audience, Flow project ID, locked style & checklist
├── script-and-audio.md      # Narration script, per-line timestamps, voice/BGM & paths
├── audio/
│   ├── lines/               # Per-sentence/act TTS clips (01.wav, 02.wav, ...)
│   ├── narration_final.wav  # Stitched narration with exact pauses
│   ├── bgm.mp3              # Pure instrumental BGM
│   └── timestamps.json      # Exact sentence/act start-end timestamps (from ffprobe)
├── styles/
│   └── style-comparison.md  # Theme-tailored style options, subject tuning & selection
├── storyboard/
│   └── storyboard.md        # Complete shot + camera-move + transition script & Flow media_ids
├── clips/
│   ├── generation-log.md    # Video generation plan, prompts, credit budget, media_ids & status
│   └── 01.mp4 .. N.mp4      # Generated video clips copied into workspace
└── output/
    ├── subtitles.srt        # Standard timed subtitles for external NLEs
    ├── render.sh            # Reusable FFmpeg render script for fast tweaks
    ├── final_clean.mp4      # 1080p 24fps clean master (1920x1080 or 1080x1920, no burned-in text)
    ├── final.mp4            # 1080p 24fps subtitled deliverable
    └── cover_16x9.png       # Thumbnail/cover (+ cover_3x4.png for 9:16 vertical platforms)
```

1. Name the folder `{YYYYMMDD}-{theme}` using the current local date and a short filesystem-safe theme slug (e.g., `20261215-qingpingdiao-1`).
2. Write `brief.md` immediately with:
   - **Director's Research & Tone Lock (导演案头解构 — Master North Star for Steps 2–6)**:
     - **Core Expression (整篇内核)**: What is the poem/story *truly* expressing beneath its surface words?
     - **Historical Context & Creative Occasion (时代背景与创作契机)**: In what real moment/setting was it created (e.g., Li Bai summoned half-drunk to the imperial Chenxiang Pavilion during High Tang spring peony season)?
     - **Unified Emotional & Aesthetic Tone (全片基调)**: The single emotional temperature, primary world/setting, and reality-vs-dream relationship that governs audio, visual style, scenes, shots, and camera moves.
     - **Anti-Drift Guardrail (禁止跑偏红线)**: Explicitly name the *wrong* tonal clichés to avoid (e.g., do NOT turn High Tang court splendor into desolate lonely cultivation-fantasy).
   - **Project Specs**: purpose/audience, **aspect ratio & resolution** (`16:9` -> `1920x1080` or `9:16` -> `1080x1920`), target duration & shot density, subtitle preference (burned-in + clean master, or clean master + `.srt` only), locked style reference (if reusing an established style), **Flow Project** (`project_name` = `{YYYYMMDD}-{theme}`, `project_id`), global continuity constraints, and a 6-step checklist.
   - **Lightweight Director's Notes** (derived strictly from the Tone Lock): 1–2 recurring **visual motifs** (贯穿意象), **narrative & pacing arc** (起/承/转/合), and **color/lighting progression**.
3. Present the **Director's Research & Tone Lock** + project specs inline and confirm with the user before proceeding to Step 2. Everything downstream (voice/BGM, style, scenes, storyboard, camera moves) must trace directly back to this locked tone.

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
     - **FFmpeg PTS safety**: Always place `-ss` **before** `-i` AND put `asetpts=PTS-STARTPTS` **before** `afade` when slicing acts (`10–25ms` micro `afade`, cutting at silence midpoints `(silence_start + silence_end) / 2`), then verify every segment of `narration_final.wav` with `volumedetect` so no act is accidentally muted by stale PTS.
     - **Breathing pauses for multi-shot pacing**: When a poetic line will be split into 2 cinematic shots (e.g. metaphor cutaway + hero shot), give generous inter-line instrumental pauses (`2.5–4.0s`) so the visual montage breathes naturally without rushing.
     - **Act-level split (when exact act padding or per-act retakes are needed)**: Split only by coarse acts (**3–5 calls**, `~6–10 credits` total — never split into 10–20 tiny sentence calls due to the 2-credit per-call floor), measure each with `ffprobe`, and stitch with silent gaps.
     - **Zero-credit fallback**: `edge-tts` provides native `WordBoundary` timestamps if needed.
3. **Instrumental BGM**:
   - Generate a pure instrumental BGM slightly longer than the narration (explicitly **no vocals / no lyrics**) using `dreamina-canvas node create audio --mode music --model seed_music_1.0` (verified free-account accessible, `~6 credits` for 40–70s; confirm live `node quote` first), save to `audio/bgm.mp3`.
4. Present audio timing table and confirm pacing with the user before visual work.

---

## Step 3: Flow Project Init, Visual Style & Subject Lock -> `styles/style-comparison.md`

### 3.1 One-Time Headed Flow Project Init -> Headless Execution Thereafter
- **Why**: `flow.google.com` currently lands on the "Quick Flows / 快速流程" tab, so calling `gflow_generate_image` without an existing `project` ID triggers `UiSelectorDriftError` (`exit 23`) looking for the new-project button.
- **Standard pattern (see `references/prompts-and-ffmpeg.md` §2.0)**:
  1. If `brief.md` does not yet have a `project_id`, run the 15-second headed Playwright bootstrap script using `gflow-cli`'s venv Python and `profile_default`: open `https://flow.google.com/` -> click the **`项目` / `Projects`** tab -> click **`新建项目` / `New project`** -> capture the new `/project/<UUID>` ID -> **immediately close the browser** to release the profile lock.
  2. Save that `project_id` into `brief.md`.
  3. Pass `project: "<project_id>"` and `browser_visibility: "headless"` on **every** subsequent `gflow_generate_image` and `gflow_generate_video` call for the entire project (even when macOS system proxy is active, passing an existing `project_id` + `browser_visibility: "headless"` runs completely headlessly!).

### 3.2 Style Exploration & Neutral-Backdrop Character/Scene Sheets
- **If `brief.md` already locks an established style reference**: copy/link that reference into `styles/` and skip straight to Step 4A.
- **For a new theme or early exploration**:
  1. Recommend **3–4 distinct visual styles tailored to the theme** (derived from Step 1 Tone Lock).
  2. Pick **one iconic moment** from the script and generate all candidate styles in the brief's target aspect ratio (`16:9` or `9:16`) sequentially via **`gflow_generate_image`** (`model: "nano3"` or `"nano2"`, `project: "<project_id>"`, `browser_visibility: "headless"`, **0 Veo credits**), with clean negative space and **strictly no text or watermarks**.
     - Note: `gflow_generate_image` writes `.jpg` (per MIME type) under `GFLOW_CLI_OUTPUT_DIR` even if `out_file` ends in `.png`; always convert `result["files"][0]` into workspace `styles/*.png` via `ffmpeg`.
     - Visually inspect every candidate and check returned `warnings` (`aspect_mismatch`, `tiny_file`, `images_missing`).
  3. Write `styles/style-comparison.md`, present a visual preview + summary table inline, and ask the user to **pick the visual style AND specify any subject/character calibration** (e.g., figure build/slenderness, age, costume tone, palette warmth).
  4. **Generate Dedicated Neutral Character Sheet (Anti-Pose-Clone Rule — Distilled from WorkBuddy)**:
     - **Never** use a dramatic scene shot (e.g., leaning on a railing in side profile) as the `reference_images` anchor for downstream character shots — `i2i` models will clone the pose, railing, and camera angle across the entire film!
     - Instead, once style + subject calibration are locked, generate **1 clean Character Design Sheet** (`styles/character_sheet.png`, neutral light-gray studio backdrop, bright even lighting even for dark/nocturnal films, showing front/side/back standing turnaround + close-up face & costume details, no props or scene railing).
     - Keep **Scene Reference Boards** strictly **person-free** so character and environment references stay cleanly decoupled.
  5. Record the locked style, character sheet path, and Flow `media_id`s in `brief.md` and `styles/style-comparison.md` before entering Step 4A.

---

## Step 4: Two-Phase Storyboard (4A Script & Camera-Move Approval -> 4B Image Generation) -> `storyboard/storyboard.md`

Never jump straight into generating storyboard images before the user approves the shot list and camera choreography.

### Step 4A: Cinematic Storyboard & Camera-Movement Script (Zero-Cost Gate)
1. **Director's Imagination & Anti-Literalism Rules (导演意象思维)**:
   - **Never translate text literally like an illustrated dictionary**: when a line says "Yellow River rushing from heaven" (君不见黄河之水天上来), showing an empty river is merely correct — framing **a lone, small poet's silhouette standing on the cliff edge facing the roaring torrents** creates awe, scale contrast, and emotional perspective.
   - **Anchor scale, perspective, and subtext**: ask "whose eyes are we seeing through?", "what human trace (back-view silhouette, grazing hand, trailing silk across a rail) turns scenery into cinema?", and "what lies *beyond* the literal words?".
   - **Never** default to a flat "1 poem line = 1 static shot" slideshow unless the user explicitly asks for a minimal budget cut.
   - Break each line or narrative beat into **cinematic shot pairs/sequences** using:
     - **Metaphor / synesthesia montage (通感蒙太奇)** (e.g., billowing silk sleeves <-> drifting clouds; dewy blossom <-> restrained human profile),
     - **Shot-scale contrast**: mix `大远景/远景 (Wide)`, `中景 (Medium)`, `近景 (Close-up)`, and `微距 (Macro)`,
     - **Gaze, motion, or cause-and-effect bridges** between adjacent shots.
   - **Four Laws of Cross-Shot Continuity (跨镜衔接四法则 — Distilled from WorkBuddy)**:
     - Because each AI video clip is generated independently, seamless cutting comes from deliberate shot grammar:
     - **Law 1 (`ending_frame_desc` drives next shot)**: Record each shot's ending state (subject screen position, facing/gaze direction, posture, camera angle) and design the next shot's opening angle/scale directly against it.
     - **Law 2 (Mandatory shot-scale jump `≥ 1` tier)**: Never cut `Medium -> Medium` or `Close-up -> Close-up` (`Wide -> Full -> Medium -> Close-up -> Macro`); jump at least 1 scale tier across every cut.
     - **Law 3 (180-degree axis lock — 不越轴)**: Within the same scene, keep the subject's screen side and gaze/facing direction consistent across cuts so the subject never flips left-to-right unexpectedly.
     - **Law 4 (`> 30°` camera angle change)**: When cutting between two shots of the same subject, shift the camera horizontally by `> 30°` (without crossing the axis) so it reads as an intentional cut rather than a jump-cut stutter.
   - **Acting & Anti-"Dead-Fish-Eye" Rules (表演与眼神生命)**:
     - **Closer scale = smaller motion**: In close-ups, keep only subtle eye-line life and one inner thought — never exaggerate facial acting.
     - **Eye life (治死鱼眼)**: Give every character shot one concrete gaze behavior (eye leads the head, subtle blink cadence, shifting focus to a real target — never frozen staring).
     - **State over 3-step chains**: Describe an active *state* ("already mid-turn", "gently lowering her hand") rather than a 3-step sequential action chain ("walks over, picks up, then turns around").
   - Keep video clip lengths in mind (`veo_lite`: `4/6/8s`; `omni_1_2_flash`: `3–15s`, max `10s` with `end_frame`).
2. Write the complete **Storyboard & Camera-Movement Script** into `storyboard/storyboard.md` with **all** of these columns:
   `Shot ID | Act & Timecode | On-Screen Verse | Subtitle Placement | Shot Scale | Visual Composition & Subject Action | Camera Movement & Environmental Motion | Ending Frame State (Screen Pos / Gaze / Angle) | Transition to Next Shot | Continuity Rules | Image Path | Flow Media ID`
   - **Per-shot subtitle placement**: specify individually per shot (`top-left-vertical`, `top-right-vertical`, `bottom-center`, `none`) based on that frame's actual negative space.
   - **Camera Movement & Motion**: define **1 slow primary motion + 1 subtle environmental motion + 1 explicit camera move** (push-in / pull-back / slow lateral dolly / locked tripod macro) right here in Step 4A so the user approves *both* framing and motion together!
   - **Audio-visual alignment**: if adding extra montage shots requires slightly wider inter-line pauses in `audio/narration_final.wav`, note the updated timestamps clearly.
3. **Present the full script table inline in chat** and **wait for the user's approval** (revise shots, camera moves, or pacing at zero cost until approved).

### Step 4B: Storyboard Image Generation & Continuity Audit (`gflow_generate_image`)
Once Step 4A is approved:
1. **Prompting & Reference Control** (also consult `nano-banana-3-best-practices`):
   - Assemble every prompt consistently: `[Locked Style Block] + [Shot Scale & Camera Angle] + [Subject & Calibrated Appearance/Costume] + [Poetic Setting, Weather & Light] + [Composition & Subtitle Negative Space] + [Continuity Exclusions] + [Negative]`.
   - **Character Sheet Anchor (Anti-Pose-Clone)**: Pass the neutral-backdrop `styles/character_sheet.png` (NOT a dramatic scene shot with railings/poses!) via `reference_images: ["<abs_path_to_character_sheet>"]` to all character shots (`project: "<project_id>"`, `browser_visibility: "headless"`). This locks face, slender build, hairstyle, and costume while leaving the model 100% free to render completely fresh poses, camera angles (`> 30°` shifts), and framing per shot!
   - **Translate emotion into concrete imagery**: never write vague words like "sad" or "poetic"; use weather, light, props, scale contrast, and restrained human posture (back view, side profile, lowered gaze — avoid direct-to-camera staring).
   - **Quota fallback (`ModelQuotaReachedError` / exit 47)**: switch between `nano3` and `nano2` first (separate Flow daily pools); only fall back to `dreamina-canvas` (`seedream_5.0_lite` + 6% FFmpeg watermark crop) if both Flow pools are exhausted.
2. Run `gflow_generate_image` **sequentially** (1 call at a time per profile), convert each `.jpg` output from `GFLOW_CLI_OUTPUT_DIR` into workspace `storyboard/01_...png`, record its `Flow Media ID` in `storyboard/storyboard.md`, and visually inspect every frame for continuity breaks, `echoed_reference`, AI plastic gloss, or stray text/watermarks.
3. Present all generated storyboard frames inline/in a preview artifact and confirm with the user before Step 5.

---

## Step 5: Automated Video Generation via `gflow-mcp` -> `clips/generation-log.md` & `clips/*.mp4`

Video generation spends Veo credits — **always confirm budget before submitting**.

1. **Pre-flight & Spend Confirmation (Mandatory)**:
   - Call `gflow_get_credits` (0 credits) to check the account's current Flow credit balance.
   - Populate `clips/generation-log.md` directly from the approved Step 4A camera-movement & motion script (Shot ID, Start Frame, End Frame, Model, Aspect, Duration, Resolution `720p`, English Motion Prompt with audio lock, and estimated credit cost: `veo_lite` ≈ `10 credits/clip` or `5` on Ultra).
   - **Present the full shot-by-shot plan, total estimated credit cost, and per-clip budget inline in chat and wait for explicit user confirmation** before calling `gflow_generate_video`.
2. **Veo 3.1 / Omni Motion Prompt Rules**:
   - **Audio lock**: always include `no dialogue, no speech, no background music` plus only the specific ambient sound wanted.
   - **Style lock for hand-painted / vintage paper styles**: explicitly append `preserve hand-painted brushwork and vintage paper grain, subtle gentle motion only, do not shift into photorealistic 3D`.
   - **Start/End frame rule**: default to single start-frame (`mode: "i2v"`, `initial_frame: "<storyboard_png>"`, `end_frame: null`). Only fill `end_frame` for matched-angle state transitions. Never combine `initial_frame`/`end_frame` with `reference_images`/`reference_entities`.
   - **Resolution rule**: generate at **`720p`** — **do not** spend extra credits upscaling in Flow (Step 6 handles crisp 1080p Lanczos scaling + vector/Pillow overlays locally).
3. **Execute `gflow_generate_video` Sequentially & Headlessly with Spend Safety**:
   - Call `gflow_generate_video` **one shot at a time** with `mode: "i2v"`, `model: "veo_lite"` (or `"omni_1_2_flash"`), `aspect: "<16:9|9:16>"`, `project: "<project_id>"`, `initial_frame: "<abs_workspace_png_path>"`, `browser_visibility: "headless"`, `out_file: "{YYYYMMDD}-{theme}/clips/01.mp4"`.
   - Note on `max_credits`: passing `max_credits` on `i2v` forces UI quote reading (headed unless `browser_visibility: "headless"` is accepted); if running headless without `max_credits`, rely on the user-approved credit budget + post-clip `gflow_get_credits` check if needed.
   - If long video calls risk MCP tool timeout, pass `wait: false` and poll task status until completed.
   - **Golden Failure Rule (NEVER auto-resend ambiguous writes)**:
     - Always inspect `isError`, `error.charged` (`no` | `maybe` | `yes`), and `error.next_action`.
     - Only retry automatically when `charged == "no"` AND `next_action` is `retry` or `retry_after` (waiting `retry_after` seconds first).
     - If `charged` is `maybe` or `yes` (`next_action == "reconcile"`), **do NOT regenerate** — recover already-billed clips via `gflow_download_media(media_id=...)` (0 credits) or inspect the Flow project first.
     - On `CreditCapExceededError` (45), `InsufficientCreditsError` (37), `WafRejectionError` (10), `AuthExpiredError` (3/8), or `UploadConsentRequiredError` (46): **stop immediately** and report to the user.
4. **Sync to Workspace & Verify**:
   - Copy each generated clip from `GFLOW_CLI_OUTPUT_DIR` into workspace `clips/01.mp4`..`clips/N.mp4`, log `media_id`, `route`, `visibility`, and status in `clips/generation-log.md`.
   - Verify every clip with `ffprobe` (duration, resolution, audio stream) and inspect key frames visually. Confirm clips with the user before Step 6.

---

## Step 6: FFmpeg 1080p 24fps Assembly & Dual-Master Delivery -> `output/`

Once all clips are verified in `clips/`:

1. **Clip inventory & fallback matching**:
   - Verify `clips/01.mp4`..`clips/N.mp4` with `ffprobe`. (If the user manually placed raw Flow downloads with non-standard filenames, extract first frames, match them against `storyboard/`, and confirm any ambiguity.)
2. **Font discovery**:
   - Scan local system fonts (`fc-list` if installed, or `find /System/Library/Fonts /Library/Fonts ~/Library/Fonts` on macOS, e.g. `/System/Library/Fonts/Supplemental/Songti.ttc`) and choose an appropriate font for the theme.
3. **Build reusable `output/render.sh`**:
   - Video: `1920x1080` (`16:9`) or `1080x1920` (`9:16`), `24fps`, `yuv420p`, H.264. Never use `zoompan`; use `scale={W}:{H}:flags=lanczos`.
   - Transitions: follow the transitions locked in Step 4A `storyboard.md` (hard cuts within acts; `0.7s` fade-to-black between acts; `0.6–1.4s` cross-dissolve where emotionally continuous; `4.5–5.5s` outro hold + fade-out).
   - Audio mix: narration `1.18`, BGM `0.31` with `sidechaincompress` (`threshold=0.03:ratio=3.0:attack=80:release=500`), Veo native ambient `0.30`, master `alimiter=limit=0.95`.
   - **Always output a clean master first (`output/final_clean.mp4`)** plus `output/subtitles.srt` so the user can adjust text in any NLE without re-editing.
   - **Dynamic per-shot subtitles -> `output/final.mp4`** (when burned-in subtitles are wanted):
     - Read each shot's placement from `storyboard/storyboard.md` and timing from `audio/timestamps.json`.
     - For **vertical Chinese text**: render crisp transparent PNG overlays via `uv run --with pillow` (avoids system Python dependency issues and `libass` vertical-CJK bugs) and composite with FFmpeg fade-in/out at each shot's designated coordinates.
     - For **horizontal subtitles**: generate `.ass` with per-line positioning (`\pos`) and burn via FFmpeg `ass=`.
4. **Generate Cover / Thumbnail -> `output/cover_16x9.png` / `output/cover_3x4.png`**:
   - Select the strongest hero frame from `storyboard/` or generate one dedicated **no-text** hero cover artwork via **`gflow_generate_image`** (`nano3` / `nano2`, `project: "<project_id>"`, `browser_visibility: "headless"`, 0 Veo credits) with clear subject focus and uncluttered title space. Always compute Pillow crop/resize bounds dynamically from `hero.size` (never hardcode dimensions).
   - Composite the prominent main title (poem title or historical figure name), optional short 1-line subtitle, and optional restrained vermilion seal stamp via `uv run --with pillow` using local Songti/calligraphy fonts (avoids AI-garbled Chinese strokes and stays readable at small mobile thumbnail sizes).
   - Output `output/cover_16x9.png` (`1920x1080`) for `16:9` projects and `output/cover_3x4.png` (`1242x1660`, plus optional `cover_16x9.png`) for `9:16` vertical platforms.
5. **Render & verify**:
   - Run `output/render.sh`, check `output/final_clean.mp4` and `output/final.mp4` with `ffprobe`, extract 3–5 preview frames plus inspect the cover visually for readability and alignment, update `brief.md` checklist, and deliver clickable links.

---

## Continuous Skill Self-Audit

During execution, actively watch for workflow friction, inaccurate assumptions, tool/API surprises, or prompt weaknesses:
- Be direct and candid — do **not** flatter or gloss over issues; call out flaws in either the Skill or the user's request as soon as they appear.
- Log concrete friction points or better patterns in `brief.md` under `## Retrospective / Skill Improvements` as you go.
- At natural checkpoints or at the end of Step 6, propose specific, actionable edits to `SKILL.md` / `references/prompts-and-ffmpeg.md` and apply them once the user approves.
