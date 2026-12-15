---
name: video-pipeline
description: >-
  Document-driven end-to-end AI short film production workflow: creates a
  {date}-{theme} project workspace, picks a poetry or story track and sets
  a premise, reading or fact-checked core question, and period context
  (concept.md) before writing, writes a two-column A/V script, uses Jimeng
  Canvas CLI (dreamina-canvas) for TTS voiceover & instrumental BGM, supports
  both 16:9 horizontal and 9:16 vertical formats, picks a style with a motion
  test, builds character/location references, storyboards with a contact
  sheet and a free animatic, generates frames with the gflow MCP (Google Flow
  Nano Banana) and clips with the gflow MCP (Veo 3.1 Lite image-to-video)
  after a credit confirmation, and assembles 1080p 24fps deliverables (clean
  master + subtitled cut + covers) via local FFmpeg. Use when the user wants
  to produce a cinematic short video, classical poetry film (古诗词短片),
  course intro (公开课片头), or narrative short from a script or idea.
---

# Document-Driven Video Pipeline

An 8-step, artifact-backed short film workflow that keeps every decision in markdown files. Audio comes from Jimeng (`dreamina-canvas`); **every image and every video clip comes from Google Flow through the gflow MCP tools** (`mcp__plugin_gflow_gflow__*`, shortened to `gflow_*` below); final editing is local FFmpeg.

The film is decided in this order: **track → premise → research → A/V script → style → look → shots → clips → edit.** Every later choice is judged by whether it serves the premise in `concept.md`.

Two tracks differ at the root. **Poetry** (古诗词) has a fixed text: the work is interpretation (诗眼, image system, the turn), with short narration and 意境 pictures. **Story** (人物传记、历史故事) has too much material: the work is choosing one core question and telling only verified facts that answer it, with claim-level fact checking and no invented dialogue or scenes. Brand stories and course openers use the common parts.

References:
- [references/creative-direction.md](./references/creative-direction.md): tracks (poetry vs story), premise, poem reading, core question and fact table, period context, A/V script, voice and music direction, style criteria and motion test, look development, review gates, worked examples for both tracks.
- [references/prompts-and-ffmpeg.md](./references/prompts-and-ffmpeg.md): templates, storyboard playbook, prompt templates and lint, credits, style presets, FFmpeg commands, Jimeng audio mechanics.
- [references/styles-hailey.md](./references/styles-hailey.md): 32 more style blocks.

## Prerequisites Check

Before creating a project, verify (on macOS, ensure `PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"` in non-interactive shells):

1. **gflow MCP** (images & video):
   - The `gflow` Claude Code plugin is installed and its tools are available (`gflow_generate_image`, `gflow_generate_video`, ...). If not: `uv tool install gflow-cli`, `gflow auth login --browser chrome` (interactive, the user runs it), then `/plugin marketplace add ffroliva/gflow-cli` + `/plugin install gflow@gflow-cli`.
   - Call `gflow_auth_status` (free); anything other than `status: authenticated` means the user must re-run `gflow auth login --browser chrome`.
   - Use the MCP tools, never shell `gflow ...` for something an MCP tool covers. When a call fails, read `gflow://docs/<topic>` named in `error.docs` before retrying.
   - **Output location**: gflow writes only inside `GFLOW_CLI_OUTPUT_DIR` (default `~/Downloads/gflow-cli`; check with `gflow config get GFLOW_CLI_OUTPUT_DIR`). Every tool result lists the saved file paths: **copy** each one into the project folder (`cp <returned path> {project}/storyboard/03_xxx.png`) and record both paths. Do not pass an `out_file` outside that directory; it is refused.
2. **Jimeng Canvas CLI (`dreamina-canvas`)** (audio only):
   - Check `command -v dreamina-canvas` and `dreamina-canvas auth status --format json`.
   - If missing, install via `curl -fsSL https://jimeng.jianying.com/canvas-cli/install.sh | bash` and authorize with a normal free Jimeng account (`dreamina-canvas-cli` skill).
3. **FFmpeg & ffprobe**:
   - Check `command -v ffmpeg && command -v ffprobe` (on macOS, install non-interactively via `yes | brew install ffmpeg` if missing).

Run all checks at the start, in one go. A gap that only blocks a later step (e.g. Jimeng logged out blocks Step 3) does not block Steps 1–2: tell the user at once what to run, and continue.

### gflow ground rules (apply to Steps 4–8)

- **One Flow project per video**: the first generation passes `project_name: "{YYYYMMDD}-{theme}"`; record the returned project id in `brief.md` and pass it as `project` on every later call, so references and frames stay in one project.
  - **Project creation fails** (`ui-selector-drift` on the new-project button: Flow changed its page): nothing was generated. Do not retry. Either update gflow (`uv tool upgrade gflow-cli`, then reconnect the MCP server with `/mcp`) and try once more, or have the user create an empty project named `{YYYYMMDD}-{theme}` in Flow's web UI and pass the id from its URL (`.../project/<id>`) as `project`. Passing `project` creates no project and skips the failing step.
- **Run gflow calls sequentially**, never in parallel: calls share one browser profile lease, and a concurrent call fails on it.
- **Aspect**: pass the brief's `16:9` or `9:16` explicitly on every call (the image default is `1:1`, the video default is `9:16`).
- **Images spend no Veo credits** but count against Flow's daily image quota (`gflow_image_usage` shows local usage). **Videos spend credits**: always confirm with the user before any video generation (Step 4 motion test, Step 7).
- **Never auto-retry a refusal.** Read the error, fix the cause (prompt, parameters, auth), and say what changed before trying again.
- **No film-format words in any prompt** (`35mm`, `film`, `IMAX`, `film grain`, `cinematic`): Flow answers them with sprocket borders or letterbox bars, and a barred frame carries the bars into the clip made from it. Say instead: `full-frame {16:9|9:16} image filling the entire frame edge to edge, no bars, no border`.
- **No age words next to a person** (use role or relationship nouns: scholar, traveller, fisherman's son); no minors.
- **Measure and log new shapes**: a call shape this skill marks as unmeasured (a 4 s or 6 s clip, a saved character plus a style image, `gflow_extend_video`) gets its credit cost and browser mode recorded in `brief.md` → Retrospective after the first use.

---

## Step 1: Initialize Project Folder & `brief.md`

```text
{YYYYMMDD}-{theme}/
├── brief.md                 # Project facts, locked style, Flow ids, continuity tokens, checklist
├── concept.md               # Track, premise, reading or core question, period context, anchors, hook & ending
├── concept-facts.md         # Story track: claim-level fact table + timeline
├── script-and-audio.md      # A/V script, voice, BGM direction & offset, timestamps, paths
├── audio/
│   ├── lines/               # Per-act TTS clips and voice-casting samples
│   ├── narration_final.wav  # Stitched narration with exact pauses
│   ├── bgm.mp3              # Pure instrumental BGM
│   └── timestamps.json      # Exact line/act start-end timestamps (from ffprobe)
├── styles/
│   ├── style-comparison.md  # Candidates judged on four criteria & the pick (skip if locked)
│   └── motion-test/         # 1–2 test clips of the finalists
├── refs/                    # Character portrait/full body, key props, location masters
├── storyboard/
│   ├── storyboard.md        # Per-act table, shot cards, subtitle placement, continuity
│   ├── contact_sheet.png    # All approved frames in order
│   └── animatic.mp4         # Stills on the audio timeline (free pacing check)
├── clips/
│   └── clips.md             # Per-shot video prompts, gflow parameters, media ids, credits & status
└── output/
    ├── subtitles.srt        # Standard timed subtitles for external NLEs
    ├── render.sh            # Reusable FFmpeg render script for fast tweaks
    ├── final_clean.mp4      # 1080p 24fps clean master (1920x1080 or 1080x1920, no burned-in text)
    ├── final.mp4            # 1080p 24fps subtitled deliverable
    └── cover_16x9.png       # Thumbnail/cover (+ cover_3x4.png for 9:16 vertical platforms)
```

1. Name the folder `{YYYYMMDD}-{theme}` using the current local date and a short filesystem-safe theme slug (e.g., `20261214-fengqiao`). Create it in the user's working folder, **never inside the skill's own directory or repo**; if the session runs in the skill repo, use `~/Documents/video-projects/`.
2. Write `brief.md` (template: references §1): theme, purpose and **platform**, **aspect ratio & resolution** (`16:9` → `1920x1080`, `9:16` → `1080x1920`), target duration, subtitle preference (burned-in + clean master, or clean master + `.srt` only), locked style reference (if reusing one), **video credit budget**, and the 8-step checklist.
3. Ask the missing brief details in **one** question round (aspect & platform, form & duration, video credit budget, subtitle delivery), each with a recommended default, then proceed.

---

## Step 2: Concept & Research → `concept.md`

Decide what the film says before writing a word of narration. Follow [creative-direction §1](./references/creative-direction.md#1-conceptmd-step-2).

1. **Track** (§1.1): `poetry`, `story` or `other`. It changes the research, the script and the pictures.
2. **Premise (立意)**, angle or structure, form, and 1–2 directions deliberately left out (§1.3).
3. **Track work**:
   - **Poetry** (§1.4): verify the text and attribution; find the 诗眼, the image system and the turn (the turn becomes the break); choose angle and form (原诗吟诵 + 白话解读 / 只吟诵 / 第一人称演绎); keep backstory to what sources support (相传/一说 for traditions, no invented year or night).
   - **Story** (§1.5): one core question whose ending pays it off, its premise checked as a claim; a structure (T1–T6) and a hook mechanism (K1–K7); `concept-facts.md` with each key claim's source, tier and status, plus a timeline; life stages on screen. Never invent quotes, private talk, inner thoughts, numbers or scenes.
4. **Period & visual context** (§1.6), per shot rather than per film: era, region, identities and visible features (dress, headwear, hair, buildings, writing, transport, lighting), anachronisms to avoid, what stays uncertain. Search the web for facts Claude is not sure of.
5. **Five anchors** (emotion · motif with its states · object · break · final image), **arc** (pacing, colour progression, music curve), **platform** hook and ending (§1.7).
6. Show the track, premise, the reading or the core question, and the anchors to the user and get agreement. This is the cheapest point to change direction.

---

## Step 3: A/V Script, Voice & Music → `script-and-audio.md`

Lock narration and music before visuals so runtime and cut points are fixed. Follow [creative-direction §2](./references/creative-direction.md#2-av-script-step-3--script-and-audiomd); TTS and FFmpeg mechanics are in [references §9](./references/prompts-and-ffmpeg.md#9-jimeng-audio-mechanics-dreamina-canvas).

1. **Two-column A/V script** (§2.1): one row per line or beat with exact narration, character count, a rough picture, its **picture anchor** (the narration phrase from which it is valid) and the sound. Every row has a concrete picture; the narration says what the picture cannot, never what it already shows; no picture runs ahead of its narration; each act has a picture-only breathing beat.
   - **Poetry** (§2.2): the poem's lines are fixed rows; a reading adds context or the turn, never a translation; the turn line gets the longest hold.
   - **Story** (§2.3): hook → structure steps → payoff, each step a concrete act with condition and consequence; information load matched to length; then re-check every factual sentence, the title and the hook against `concept-facts.md` before recording.
   - Stay within the **length budget** (§2.4: ~4–5 Chinese characters per second). Over budget: cut what does not serve the premise, not the pauses; never pad with invented scenes.
2. **Voice casting**: the same representative line in 2–3 voices that suit the premise (~2 credits each, `seedtts3`); the user picks by ear.
3. **Narration**: Jimeng `seedtts3` (one pass, cut points from `silencedetect`, spoken watermark trimmed; references §9) or Colab Qwen3-TTS (one segment per line, timing from `segment_seconds`, all candidate voices in one session; references §9.1). Check misreads with Coli ASR and ask the user to listen at flagged seconds. Write `audio/timestamps.json` and the measured characters-per-second rate.
4. **BGM**: prompt built from the concept's arc and music curve (instrumentation, tempo, structure with a swell at the break, no vocals). Measure its loudness curve (references §8) and record the offset that puts the swell on the break.
5. Confirm pacing, voice and music with the user before visual work.

---

## Step 4: Style Selection & Motion Test → `styles/` (Skip When Style Is Locked)

- **If `brief.md` already locks a style**: copy/link that reference into `styles/` and go to Step 5.
- **Otherwise**:
  1. Recommend **3–6 styles** from the presets (references §7) and `styles-hailey.md`, each with one line per criterion ([creative-direction §3.1](./references/creative-direction.md#31-judge-candidates-on-four-criteria-not-on-beauty-alone)): premise fit (which property of the medium serves the premise), motion need vs the style's motion family (references §4.3a), consistency risk, readability at the platform's size.
  2. Pick the film's **signature image** (the moment that carries the premise, e.g. 红装素裹 for 《沁园春·雪》) and generate one candidate per style with `gflow_generate_image`. The motion test (5) uses a different shot: the hardest-motion shot.
     - `prompt`: the §4.1 template, with the same moment, scale and composition in every candidate and only the style block swapped.
     - `aspect`: the brief's ratio; `model`: `nano2` (default; text-to-image at `16:9`/`9:16` runs over direct HTTP with a headless browser). `nano3` goes direct only at `9:16`, count 1; at `16:9` it drives Flow's UI in a visible browser.
     - `count: 2` per style when unsure about a style (still free), otherwise `1`. `project_name` on the first call, then `project`.
  3. Copy the returned files into `styles/` as `{nn}_{style-slug}.png` (convert `.jpg` with `ffmpeg -i in.jpg out.png` if needed) and record each `media_id`.
  4. Write `styles/style-comparison.md` (table, criteria lines, exact prompts) with a recommendation. Show the candidates **without** the recommendation first: one side-by-side sheet labelled A, B, C… with no style names (`hstack` of the candidates, references §8.2 labelling), and let the user pick; then show the criteria.
  5. **Motion test** ([creative-direction §3.2](./references/creative-direction.md#32-motion-test-before-locking)): generate the **hardest-motion shot of the real storyboard** (water, wind-driven snow, a figure's gesture) in the top 1–2 styles and animate it, so the winner's test clip can be kept as that shot, after showing the cost and getting approval (Step 7 credit-gate rules). Run the Step 7 clip check on each and record what held and what boiled. Skip only when both finalists are F4/F5 and the user declines.
  6. Lock the style: style block, anchor image path and motion family in `brief.md`.

---

## Step 5: Look Development → `refs/` + continuity tokens

Make one reference image for each recurring element before the storyboard. Follow [creative-direction §4](./references/creative-direction.md#4-look-development-step-5--refs).

1. **Characters**: portrait (head and shoulders, three-quarter view) and full body (front, whole costume) on plain unmarked background, in the locked style, wardrobe from the period context. `count: 3`, pick the closest to it. Story track: one set per life stage on screen, carried by hair, beard, posture and dress (no age words); modern figures checked against dated photographs. For a figure in 4+ shots, register it with `gflow_character_create(project, name, image=<portrait>, body_image=<full body>)` (no credits, no quota; opens Flow's character editor in a browser) and record `entity_id` + name.
2. **Key props** on a plain background; a **location master** (establishing wide fixing geography and light direction) for every location with 2+ shots.
3. **Continuity tokens** in `brief.md`, written once in English **and** Chinese, era-specific from the period context, one per life stage. Paste the version matching the prompt's language.
4. Inspect every reference (Read the PNG) for anachronisms against the period context, stray text and bars; show the set to the user.

Skip what does not apply. A reference only pays off for an element in **2+ shots**; one-shot elements get a continuity token instead. When the recurring location is what the style anchor already shows (e.g. the Great Wall in 《沁园春·雪》), the anchor doubles as its location master, and Step 5 shrinks to writing tokens.

---

## Step 6: Storyboard, Frames & Review Gates → `storyboard/`

Shot design decides clip quality more than wording does. Follow [references §3](./references/prompts-and-ffmpeg.md#3-director--storyboard-playbook) for the design and [§4](./references/prompts-and-ffmpeg.md#4-prompt-playbook-nano-banana-via-gflow_generate_image-veo-31-lite-via-gflow_generate_video) for prompts.

1. **Per-act table** at the top of `storyboard/storyboard.md` (§3.1): intent, dominant scale, energy, colour state, key-light direction, motif placement, taken from `concept.md`.
2. **Shot cards**: one row per shot from the A/V script and `audio/timestamps.json`, every field of §3.2 filled, including **clip duration** (`8` default; `4`/`6` for an instant event or a 2–3 s use window at the peak, unmeasured here: see ground rules) and **light & colour** for the act. An empty field is missing direction.
   - Row 01 is the hook from `concept.md`.
   - **Per-shot subtitle placement** comes from that frame's composition and, for `9:16`, stays inside the platform safe zone (§3.5).
   - Each row carries its picture anchor and period context (§3.2); a story shot names the life stage it shows.
   - Check the design rules (§3.3).
3. **Review gate 1: shot list** (table only, before any frame): premise served, hook first, break where the concept puts it, motif at open/turn/close. Story track: the ending pays off the question, no picture runs ahead of its anchor, no staged detail beyond `concept-facts.md`. Adjust with the user.
4. **Prompts**: build each image prompt from its row with the §4.1 template and §4.2 reference roles (style image as Image 1 without its palette; character via saved entity or full-body reference; location master for that place), then run the §4.5 lint. Emotion is shown through weather, light, objects and restrained posture, never named.
5. **Generate frames** sequentially with `gflow_generate_image`, scene by scene with the location's widest shot first. Free images: `count: 3–4` for the hook, the break and the final image, `2` for hard shots, else `1`. Pick by the beat (which frame best serves this shot) and by room for the camera move, not only by absence of defects. **Each frame needs its own graphic shape in words.** A style reference also pulls in its composition: similar subjects described loosely ("ridges winding like serpents") come back as near-twins of a neighbouring shot (measured, 《沁园春·雪》 S02/S05). Name the shape that differs: one knife-edge ridge snaking in S-curves seen along its length vs rows of ridges to the horizon; and compare each new frame with the frames before it, not only alone. Subjects far from the anchor's subject (statues, an empty sky) drift from the medium toward lighter pen illustration; repeat the medium's weight words (`strong heavy black ink masses`) and put `fine pen engraving` in Avoid. Copy the chosen file to `storyboard/{NN}_{slug}.png` (alternates to `storyboard/takes/`), fill `Image` + `media id`.
   - **Quota exhausted / refused for quota**: switch model (`nano2` → `nano3` or `nano2-lite`; both stay headless only at `9:16`, count 1, and open a visible browser otherwise) and keep the style block identical; if all are exhausted, tell the user and pause until the daily window resets. Do not move images to another provider.
6. **Per-frame audit**: Read every PNG against its shot card and the period context (dress, hair, buildings, objects, life stage); re-roll (§4.6: one change per re-roll, max two, then restage) any continuity break, anachronism, AI plastic gloss, stray text, or **dark bars / borders** (`ffmpeg -i f.png -vf cropdetect -f null -` and by eye). Result `warnings` `aspect_mismatch`, `echoed_reference`, `tiny_file` mean re-roll. Never text, subtitles or watermarks in frames.
7. **Review gate 2: contact sheet** (references §8) → `storyboard/contact_sheet.png`: scale ladder, colour progression across acts, screen direction across cuts, the motif's states, no two identical shots back to back, period and life stages consistent.
8. **Review gate 3: animatic** (references §8) → `storyboard/animatic.mp4`: each still held for its use window on the narration + BGM timeline. Check pacing, breathing pauses, break vs music swell, ending hold. Show it to the user; fix pacing here, where it is free.
9. Confirm approved frames and the animatic with the user.

---

## Step 7: Generate Clips with gflow → `clips/` + `clips/clips.md`

Clips are generated through `gflow_generate_video` (image-to-video from each approved frame). Video spends the user's Flow credits, so this step is gated.

1. **Write `clips/clips.md` first** (template: references §2): per shot, start frame path, optional end frame, duration, the motion prompt, parameters, and an empty `media id / credits / status / take` log.
   - **Video prompts**: from the shot card's motion, camera, final image and sound fields with the §4.3 template: maintain line, one camera move, motion with a start and end state filling the clip, stability line, style hold for the motion family, `Audio:` / `SFX:` lines. Never re-describe the start frame. Run the §4.5 lint; under ~1,200 characters.
   - **End frame**: default none. Only for matched-angle state changes (candle burning down, dusk-to-lantern): make it by a keep-clause edit of the start frame (§4.4). An end frame forces Flow's UI in a visible browser.
   - **Match cuts on motion**: when a shot must continue the previous one's movement, make its start frame by a keep-clause edit of the previous accepted clip's last frame (`ffmpeg -sseof -0.1 -i clips/NN.mp4 -frames:v 1 last.png`).
2. **Credit gate (mandatory)**:
   - `gflow_get_credits` for the current balance.
   - Estimate: clips × cost per clip (Veo 3.1 Lite 8 s 720p: ~10 credits on non-Ultra plans; 4 s / 6 s cost unmeasured; the motion test's measured cost wins).
   - Show the user: shot count, estimated total, balance, the budget in `brief.md`, and which shots need a visible browser. **Wait for explicit approval.** Never raise a budget without asking.
3. **Parameters** for each `gflow_generate_video` call:
   - `mode: "i2v"`, `initial_frame: "<absolute path to storyboard PNG>"`, `prompt`, `aspect: <brief>`, `model: "veo-lite"` (check `gflow_list_models` that it has no `retires_on`), `project: <Flow project id>`, `count: 1`.
   - Leave `duration` and `resolution` unset for 8 s 720p: at `9:16` with a local start frame this is the measured direct shape (headless). Set `duration: 4` or `6` only where the shot card asks, and log its cost and browser mode. `16:9` i2v drives Flow's UI in a visible browser — tell the user beforehand.
   - Do **not** upscale in Flow: download 720p and let Step 8 scale to 1080p with Lanczos locally.
4. **Trial the hardest shot first, then continue one by one**:
   - Trial the most demanding shot of the dominant motion family (figure motion, water, a camera move), not the easiest establishing shot. Copy it to `clips/{NN}.mp4`, run the clip check, re-read the balance for the real per-clip cost, and fix the prompt template before continuing.
   - **Clip check (every clip)**: `mkdir -p clips/qa && ffmpeg -y -i clips/NN.mp4 -vf "fps=1,scale=480:-1,tile=8x1" clips/qa/NN_strip.png`, Read it **in order**, and cite any defect by second: ① object grows/shrinks with the camera still ② something appears or dissolves mid-shot ③ face becomes another person ④ costume or prop changes ⑤ background rearranges ⑥ number of figures or limbs changes ⑦ subject jumps to the wrong side ⑧ lines or textures boil ⑨ the medium changes (painting turns photo/3D) ⑩ bars or borders. Claude cannot hear the audio: ask the user to listen to the trial clip, and on later clips flag any whose `volumedetect` mean volume differs sharply from the trial's. Diagnose with §4.6.
   - Then generate the remaining shots **sequentially** (`wait: true`), copying each to `clips/{NN}.mp4` and logging `media_id`, credits and status in `clips/clips.md` right after each call.
   - A re-take costs credits again: list the shots to re-take with reasons and get the user's OK first.
5. **Failure handling**:
   - Billed but download failed: `gflow_download_media(media_id)` — free. Wait between attempts; never loop.
   - Refusal (policy / unusual activity / reCAPTCHA): read `error.docs`, adjust the prompt or settings, and tell the user what changed.
   - Auth errors: ask the user to run `gflow auth login --browser chrome`.
   - Running total would exceed the budget: stop and ask.

---

## Step 8: FFmpeg 1080p 24fps Assembly & Dual-Master Delivery → `output/`

Once every shot in `clips/clips.md` has an accepted take:

1. **Clip inventory**:
   - Inspect every clip with `ffprobe` (duration, resolution, audio stream) and cross-check against the storyboard.
   - **Fix in the edit before paying for a re-take**:
     - Trim each clip to its shot card's `Use window`.
     - A painterly (F1/F2) clip that boils or feels rushed, or a use window shorter than the narration line: slow it to 0.8× with `setpts=1.25*PTS` (then `fps=24`).
     - A clip with speech or music: drop its audio and lay an ambient bed under that shot.
2. **Font discovery**: scan local fonts (`fc-list`, or `find /System/Library/Fonts /Library/Fonts ~/Library/Fonts` on macOS, e.g. `/System/Library/Fonts/Supplemental/Songti.ttc`) and choose one that suits the theme.
3. **Build reusable `output/render.sh`** (references §8):
   - Video: `1920x1080` (`16:9`) or `1080x1920` (`9:16`), `24fps`, `yuv420p`, H.264. Never `zoompan`; use `scale={W}:{H}:flags=lanczos`.
   - Transitions: hard cuts within acts; `0.7s` fade-to-black between acts; `0.6–1.4s` cross-dissolve where emotionally continuous; `5s` outro hold + fade-out.
   - **Sound across cuts**: build the Veo ambient as its own track with J/L cuts (the next shot's sound leads its picture by 0.3–0.5 s, crossfaded), or one ambient bed per act, so room tone never jumps at a hard cut. Shots whose `Cut to next` is `sound` must bridge.
   - Audio mix: narration `1.18`, BGM `0.31` with the Step 3 offset and `sidechaincompress` (`threshold=0.03:ratio=3.0:attack=80:release=500`), ambient `0.30`, master `alimiter=limit=0.95`.
   - **Clean master first (`output/final_clean.mp4`)** plus `output/subtitles.srt`.
   - **Dynamic per-shot subtitles → `output/final.mp4`** (when burned-in subtitles are wanted): placement from `storyboard/storyboard.md` (inside the §3.5 safe zone for `9:16`), timing from `audio/timestamps.json`.
     - **Vertical Chinese text**: transparent PNG overlays via `uv run --with pillow` (avoids system Python issues and `libass` vertical-CJK bugs), composited with FFmpeg fades at each shot's coordinates. Ink-coloured text with a solid paper-coloured halo (alpha `MaxFilter(15)` + light blur, full opacity) reads on both dark and light grounds with one style; a soft translucent glow turns muddy grey on dark skies (measured).
     - **Horizontal subtitles**: `.ass` with per-line `\pos`, burned via FFmpeg `ass=`.
4. **Cover / thumbnail → `output/cover_16x9.png` / `output/cover_3x4.png`**:
   - The strongest hero frame (often the hook or the final image), or one dedicated **no-text** cover from `gflow_generate_image` in the locked style with clear subject and title space. For a sharper base, `gflow_upscale_image(media_id, scale="2k")` (free). Compute Pillow crop/resize bounds from `hero.size` (never hardcode; Flow sizes vary).
   - Composite the title (poem title or figure name), an optional one-line subtitle and an optional restrained vermilion seal via `uv run --with pillow` with local Songti/calligraphy fonts.
   - `output/cover_16x9.png` (`1920x1080`) for `16:9`; `output/cover_3x4.png` (`1242x1660`, plus optional `cover_16x9.png`) for `9:16`.
5. **Render & verify** (read the Flow balance after **every** clip, not only at the end: in 《沁园春·雪》 the balance fell 40 credits more than clips × 10, and per-clip readings would have located it): run `output/render.sh`, check both masters with `ffprobe`, extract 3–5 preview frames (including the first frame: is the hook there?) and inspect the cover for readability, update the `brief.md` checklist (including total Veo credits spent), and deliver clickable links.

---

## Continuous Skill Self-Audit

During execution, watch for workflow friction, wrong assumptions, tool/API surprises and prompt weaknesses:
- Be direct and candid — do **not** flatter or gloss over issues; call out flaws in either the Skill or the user's request as soon as they appear.
- Log concrete friction points or better patterns in `brief.md` under `## Retrospective / Skill Improvements` as you go (especially measured gflow facts: real per-clip cost by duration, which shapes opened a visible browser, refusals and their fixes, whether the motion test predicted the clips).
- At natural checkpoints or at the end of Step 8, propose specific edits to `SKILL.md` and the references and apply them once the user approves.
