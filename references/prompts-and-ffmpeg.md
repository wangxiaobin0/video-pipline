# Templates, Prompts & FFmpeg Reference

Reference material for `video-pipeline`.

---

## 1. `brief.md` Template

```markdown
# Video Brief: {Theme Title}

- **Created**: {YYYY-MM-DD}
- **Folder**: `{YYYYMMDD}-{theme}`
- **Purpose / Audience**: {e.g. 公开课片头 / 短视频号 / 品牌故事}
- **Aspect Ratio & Output**: {16:9, 1920x1080, 24fps | 9:16 竖屏, 1080x1920, 24fps}
- **Target Duration**: {e.g. ~65s + 5s outro}
- **Mood / Tone**: {e.g. 诗意克制、自然写实、温暖治愈}
- **Subtitle Style**: {竖排从右到左 / 底部居中淡入}
- **Locked Visual Style**: {TBD in Step 3}
- **Flow Project**: `{YYYYMMDD}-{theme}` (`project_id`: {populated on first gflow-mcp call})
- **Global Continuity Rules**:
  - {e.g. 仅第 4 幕左岸出现同一艘旧木小舟，其余幕禁止出现船}

## Director's Research & Tone Lock (案头解构 — 全片总纲)
- **Core Expression (核心表达)**: {这首诗/故事最深层的情感与意涵}
- **Context & Creative Occasion (背景与创作契机)**: {创作时的历史场景、人物境遇与契机}
- **Unified Tone (全片基调)**: {情绪温度、主空间、虚实关系 — 统领配乐、美术、场景、分镜与运镜}
- **Anti-Drift Guardrail (防跑偏红线)**: {明确禁止落入的错误基调或套路}

## Director's Notes (Derived from Tone Lock)
- **Visual Motif (贯穿意象)**: {e.g. 一盏孤灯 / 雨打窗棂 / 竹杖芒鞋}
- **Emotional & Pacing Arc**: {e.g. 舒缓起势 → 中段压抑转折 → 尾声释然留白}
- **Color Progression**: {e.g. 暖赭石 → 冷灰蓝 → 微明晨光}

## Progress Checklist
- [x] Step 1: Project initialized & `brief.md` saved
- [ ] Step 2: Script, voiceover & BGM locked (`script-and-audio.md`)
- [ ] Step 3: Flow project created, visual style & subject calibration locked (`styles/style-comparison.md`)
- [ ] Step 4A: Cinematic storyboard & camera-movement script approved (`storyboard/storyboard.md`)
- [ ] Step 4B: Storyboard frames generated & continuity-audited via `gflow-mcp` (`storyboard/*.png`)
- [ ] Step 5: Budget confirmed & video clips generated headlessly via `gflow-mcp` (`clips/generation-log.md`, `clips/*.mp4`)
- [ ] Step 6: FFmpeg 1080p 24fps assembly, cover generation & verification (`output/final.mp4`, `output/cover_16x9.png`)
```

---

## 2. `gflow-mcp` Call Patterns & `clips/generation-log.md` Template

### 2.0 One-Time Headed Flow Project Bootstrap (Before Headless Generation)

Because `https://flow.google.com/` lands on the "Quick Flows / 快速流程" tab, calling `gflow_generate_image` without an existing `project` ID hits `UiSelectorDriftError` (`exit 23`). Run this one-time bootstrap using `gflow-cli`'s own Playwright Python to create a fresh project, capture its UUID, and immediately close Chrome to release the profile lock:

```python
# Run via: /Users/wang/.local/share/uv/tools/gflow-cli/bin/python - <<'PY'
from playwright.sync_api import sync_playwright
import re, time

profile_dir = "/Users/wang/Library/Application Support/gflow-cli/profile_default"
with sync_playwright() as p:
    ctx = p.chromium.launch_persistent_context(
        user_data_dir=profile_dir, headless=False, channel="chrome"
    )
    page = ctx.pages[0] if ctx.pages else ctx.new_page()
    page.goto("https://flow.google.com/", wait_until="domcontentloaded", timeout=30000)
    time.sleep(5)
    page.locator("button:has-text('项目'), button:has-text('Projects')").first.click()
    time.sleep(3)
    page.locator("button:has-text('新建项目'), button:has-text('New project')").first.click()
    time.sleep(5)
    hrefs = page.eval_on_selector_all("a[href]", "els => els.map(e => e.href)")
    for h in hrefs:
        m = re.search(r"/project/([0-9a-fA-F-]{36})$", h)
        if m:
            print("PROJECT_ID:", m.group(1))
            break
    ctx.close()
PY
```

Save the printed `PROJECT_ID` into `brief.md` and pass `project: "<PROJECT_ID>"` + `browser_visibility: "headless"` on all subsequent `gflow_generate_image` and `gflow_generate_video` calls.

### 2.1 `gflow_generate_image` (Steps 3, 4B & Cover — 0 Veo Credits)

```json
{
  "prompt": "<assembled prompt, strictly no text, no watermark>",
  "model": "nano3",
  "aspect": "9:16",
  "count": 1,
  "project": "<project_id from brief.md>",
  "browser_visibility": "headless",
  "reference_images": ["/abs/path/to/storyboard/02_hero_anchor.png"],
  "out_file": "{YYYYMMDD}-{theme}/storyboard/04_shot.png",
  "wait": true
}
```

- **Path safety & format**: `out_file` must be relative to `GFLOW_CLI_OUTPUT_DIR` (default `~/Downloads/gflow-cli`); passing an absolute path outside it fails with `SecurityError` (exit 13). Flow saves `.jpg` per MIME type even when `out_file` ends in `.png`; convert `result["files"][0]` into workspace `styles/*.png` or `storyboard/*.png` via `ffmpeg`.
- **Model selection**: `nano3` (Nano Banana 3, `ref_cap: 14`, separate 1K/2K quota pool) or `nano2` (Nano Banana 2.1, fast). Always check `gflow_list_models` for `retires_on: null`.
- **Neutral Character Sheet Prompt Pattern (Step 3.2 — Anti-Pose-Clone)**:
  - Generate `styles/character_sheet.png` on a **neutral light-gray studio backdrop with bright, even lighting** (never dark/nocturnal lighting, even for night films) showing front / side / back full-body turnaround + face/hairpin/costume detail close-ups, strictly no props or railings. Passing this sheet as `reference_images` locks identity without cloning poses across shots.
- **Sequential execution**: Run 1 call at a time per profile to avoid `ProfileLockedError`.

### 2.2 `gflow_generate_video` (Step 5 — Spends Veo Credits, Confirm First)

```json
{
  "mode": "i2v",
  "model": "veo_lite",
  "aspect": "16:9",
  "duration": 8,
  "resolution": "720p",
  "count": 1,
  "project": "<project_id from brief.md>",
  "initial_frame": "/abs/path/to/{YYYYMMDD}-{theme}/storyboard/01_dew_petals.png",
  "end_frame": null,
  "max_credits": 10,
  "out_file": "{YYYYMMDD}-{theme}/clips/01.mp4",
  "prompt": "Static locked tripod 35mm film shot, subtle morning breeze gently swaying dew-covered pink blossom petals, a single raindrop slowly sliding down a leaf tip, soft golden dawn light shifting gently. Quiet post-rain morning wind ambience only, no dialogue, no speech, no background music, no extra birds, no sudden camera movement.",
  "wait": true
}
```

- **Veo 3.1 I2V Golden Rule — Prompt for Motion Only**:
  - Do **NOT** re-describe the subject's face, costume, lighting, or background already locked in `initial_frame` (causes token competition and face/style drift).
  - Use the front-loaded 4-part formula (earlier tokens carry higher weight):
    `[1. Single-axis Camera Move & Speed] + [2. One Restrained Subject Micro-Action] + [3. Concrete Environmental Physics] + [4. Explicit Audio Lock]`
  - **Camera vocabulary** (never stack multi-axis moves): `Slow cinematic push-in`, `Slow gentle pull-back`, `Slow lateral tracking shot`, `Slow tilt up/down`, `Static locked-off tripod shot, zero camera movement`.
  - **Audio lock** (dedicated final sentence): `Audio: <specific natural ambience only>. No dialogue, no speech, no background music.`
- **Mutually exclusive inputs**: Never pass `reference_images` / `reference_entities` together with `initial_frame` / `end_frame`.
- **Model choices (`retires_on: null`)**:
  - `veo_lite` (`veo_3_1_lite`): durations `4 / 6 / 8s`, default workhorse (`10 credits/clip`, `5` on Ultra), direct HTTP with headless reCAPTCHA minting for start-frame `i2v`.
  - `omni_1_2_flash`: durations `3–15s` (max `10s` with `end_frame`), useful for long continuous beats >8s.
- **Error & Spend-Safety Matrix**:
  - `charged == "no"` + `next_action == "retry" | "retry_after"` -> safe to retry (after waiting `retry_after` seconds).
  - `charged == "maybe" | "yes"` (`next_action == "reconcile"`) -> **NEVER resend**. Recover billed clip via `gflow_download_media(media_id=...)` (0 credits) or check Flow project.
  - `next_action == "reauth"` -> ask user to run `gflow auth login --browser chrome`.
  - `next_action == "consent"` -> ask account owner to accept Flow upload terms (`gflow auth accept-upload-terms`).
  - `CreditCapExceededError` (45) / `InsufficientCreditsError` (37) / `WafRejectionError` (10) -> stop and ask user.

### 2.3 `clips/generation-log.md` Template

```markdown
# Video Generation Log (`gflow-mcp`)

- **Flow Project**: `{YYYYMMDD}-{theme}` (`project_id`: `<uuid>`)
- **Credits Before Run**: `{N}` (via `gflow_get_credits`)
- **Default Settings**: `mode: i2v` · `model: veo_lite` · `{16:9 | 9:16}` · `720p` · `8s` · `max_credits: 10`
- **Budget Approved**: `[ ] Waiting user confirmation` / `[x] Approved ({total} credits est.)`

| Shot | Act | Start Frame | End Frame | Model | Dur | Status | Media ID | Workspace Clip |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | Act 1 | `storyboard/01_dew_petals.png` | — | `veo_lite` | 8s | pending | — | `clips/01.mp4` |

---

### Shot 01 (Act 1 · 00:00–00:03)
- **Motion Prompt — Natural Cinema**:
  ```text
  Static locked tripod 35mm film shot, subtle morning breeze gently swaying dew-covered pink blossom petals, a single raindrop slowly sliding down a leaf tip, soft golden dawn light shifting gently. Quiet post-rain morning wind ambience only, no dialogue, no speech, no background music, no extra birds, no sudden camera movement.
  ```
- **Motion Prompt — Vintage Hand-Painted / Paper Style**:
  ```text
  Very slow subtle push-in, lone scholar in dark robe standing still in side profile as mist drifts softly across the distant river and his sleeve sways gently in the wind. Preserve hand-painted gouache brushwork and vintage paper grain, subtle gentle motion only, do not shift into photorealistic 3D. Quiet distant river and wind ambience only, no dialogue, no speech, no background music, no text.
  ```
```

---

## 3. Master "Natural Cinema" Image Prompt Template

Swap the middle subject/setting while preserving lens, lighting, negative-space, and realism constraints.

### Chinese Version
```text
写实自然电影感摄影，16:9 横屏，35mm 电影镜头近景微距实拍。
《春晓》雨后初晴的江南清晨，一根挂满晶莹水珠的湿润粉白海棠花枝
从画面右侧斜伸而出，两只黄绿色白眼圈绣眼鸟停在湿润枝头，
右边一只仰头微张鸟喙清脆鸣叫，左边一只毛茸茸地侧头安静倾听。
温暖柔和的金色晨光从左上方穿透带露嫩叶，
照亮小鸟细腻绒羽边缘和水珠高光，背景是柔和的自然深绿虚化光斑。
画面左侧预留大片干净的虚化留白，方便后期放竖排诗句。
自然纪录片级实拍质感，细腻自然光影与轻微胶片颗粒，
无塑料感，无文字，无水印。
```

### English Version (More consistent optical lighting)
```text
Photorealistic natural cinema still, 16:9 widescreen,
shot on 35mm cinema macro lens with shallow depth
of field. Early spring morning in Jiangnan right
after rain stops. A dew-drenched pale pink
crabapple blossom branch with wet green leaves and
glistening raindrops extends diagonally from the
right side of the frame. Two fluffy olive-green
Japanese white-eye songbirds perch closely on the
wet branch: the bird on the right lifts its head
with beak open mid-chirp, while the bird on the
left tilts its head gently listening. Soft warm
golden morning sunlight filters from the upper left
through wet foliage, rim-lighting the birds'
delicate feathers and water droplets against a
creamy deep-green natural bokeh background.
Generous clean soft-focus negative space on the
left side for vertical poetry text.
Nature documentary realism, authentic optical bokeh,
subtle film grain, no AI plastic gloss,
no text, no watermark.
```

---

## 4. Theme Adaptation Examples

- **《枫桥夜泊》（婉约秋夜风）**: 岸边霜叶微距 → 乌篷船头渔火特写 → 寒山古寺与石桥中景 → 秋夜姑苏江面大远景；保留原生江水声与隐约钟声，配低沉古琴/箫纯音乐。
- **《山居秋暝》（清幽山水风）**: 雨后青松水珠微距 → 清泉漫过溪石特写 → 月光穿过松林中景 → 暮色竹林山居远景；保留原生溪水声和松风声，配清亮古筝+竹笛纯音乐。
- **《望庐山瀑布》/《将进酒》（大气磅礴风）**: 峭壁水雾微距 → 奔流瀑布特写 → 云雾群山中景 → 高空俯拍千里山河大远景；突出澎湃水声和山风，配带鼓点的国风纯器乐。

---

## 5. Google Flow Credit Tiers (`Veo 3.1 - Lite`, 16:9 / 9:16, 720p, 8s)

> Images (`nano3`, `nano2`, `nano2-lite`) spend **0 Veo credits** (daily per-model image quota). `gflow_auth_status`, `gflow_get_credits`, `gflow_list_models`, and `gflow_download_media` also spend **0 credits**.

| Plan | Price | Video Credits | Cost / Clip | Est. Extra Output |
| :--- | :--- | :--- | :--- | :--- |
| Free | \$0 | 50 / day (resets daily) | 10 / clip | ~5 clips / day |
| Google AI Plus | \$4.99 / mo | 50 / day + 200 / mo | 10 / clip | ~20 extra / mo |
| Google AI Pro | \$19.99 / mo | 50 / day + 1,000 / mo | 10 / clip | ~100 extra / mo |
| Google AI Ultra (Base) | \$99.99 / mo | 50 / day + 10,000 / mo | 5 / clip (50% off) | ~2,000 extra / mo |
| Google AI Ultra (High) | \$199.99 / mo | 50 / day + 25,000 / mo | 5 / clip (50% off) | ~5,000 extra / mo |

---

## 6. Vintage & Analog Illustration Style Presets (Optional Library)

Optional style blocks (remove `modern clothing, modern objects, phones, cars` from `negative` if used for modern stories).

### 6.1 Traditional Gouache Narrative Illustration（复古厚涂水粉叙事风）
- **Best for**: 近代史、人物传记、现实主义小说、强戏剧冲突
```text
Traditional gouache narrative illustration on textured watercolor paper,
opaque paint with visible brush strokes and buildup, hand-drawn slightly
irregular edges. Realistic rendering, accurate anatomy, powerful gesture.
Muted low-to-medium saturation, warm earthy palette (ochre, umber, olive
green, dusty blue) unifying the whole image. Single directional light
source, strong chiaroscuro, heavy shadows modeling the figures. Clear
focal subject with simplified large flat background masses, shallow depth,
clean negative space reserved for framing. Yellowed paper base, fine
halftone print grain, faded pigments, faint water stains near edges.

negative:
flat vector, 3d render, anime, digital smooth gradients, neon
high-saturation colors, modern clothing, modern objects, phones, cars,
clean white background, photorealistic, crisp noiseless, deformed hands,
text watermark
```

### 6.2 Pen and Wash Illustration（钢笔淡彩插画风）
- **Best for**: 散文随笔、生活史、人物日常、温和冷静的观察者视角
```text
Pen and wash illustration (ink line drawing with transparent watercolor
glazes) on lightly textured paper. Line-dominant rendering: loose but
structurally accurate pen lines, hatching density instead of shadows,
hand-drawn slightly trembling edges. Transparent watercolor washes,
large areas of bare paper white, only one vermilion red accent in the
whole image (e.g. a red scarf, curtain or lantern). Eye-level observer
perspective, relaxed composition, rich but orderly scene details,
quiet warm mood. Aged yellowed paper, subtle halftone print grain,
faint ink-bleed water stains, vintage print quality.

negative:
heavy oil-paint impasto, thick opaque shadows, flat vector, 3d render,
anime, digital smooth gradients, saturated colors, fully painted
background without white space, modern objects, photorealistic, crisp
sharp digital look, text watermark
```

### 6.3 Traditional Chinese Gongbi（传统工笔重彩连环画风）
- **Best for**: 宫廷/民俗典故、志怪传说、盛唐/宋明风物、精致叙事
```text
Traditional Chinese gongbi painting style illustration on xuan rice
paper, fine ink outline first then layered color fills: even flowing
outlines of uniform thickness, rounded full decorative forms, stylized
but not cartoonish. Flat color areas combined with graded shading
(fenran), vivid traditional pigments (vermilion, malachite green,
gamboge, indigo), bright strong but harmonious color contrasts.
Orderly classical composition with generous negative space, prominent
subject, restrained minimalist background motifs matching the scene.
Xuan paper fiber texture, slightly faded pigments, fine halftone
print grain, vintage lianhuanhua picture-book page quality.

negative:
realistic sketchy shading, strong perspective depth, 3d render,
photorealistic, anime big-eye style, flat vector geometric look,
digital smooth gradients, modern objects, crisp noiseless, cluttered
background, text watermark
```

### 6.4 Vintage Woodblock / Linocut Print（复古套色木刻版画风）
- **Best for**: 批判文学、民间寓言、历史转折点、哲学/悬疑高张力叙事
```text
Vintage hand-carved woodblock print illustration on coarse fibrous warm
cream paper, bold chiselled gouge marks, strong black ink silhouettes
and expressive woodcut hatching. Strictly limited 2-to-3 color relief
print palette (lampblack ink, aged parchment paper, and a single muted
vermilion or Prussian blue accent). Dramatic high-contrast lighting,
graphic monumental composition with clean negative space, slight
hand-pressed ink unevenness and subtle registration offset, authentic
mid-century woodcut bookplate texture.

negative:
smooth airbrush, soft watercolor wash, 3d render, photorealistic,
anime, glossy digital painting, rainbow gradients, cluttered fine noise,
modern objects, clean sterile white background, text watermark
```

### 6.5 Vintage Pastel & Charcoal（复古色粉炭笔电影感插画）
- **Best for**: 怀旧回忆录、书评精读、秋冬意境、温柔忧郁的人物内心戏
```text
Vintage dry pastel and soft charcoal narrative illustration on toothy
warm-toned paper, visible chalky grain and smudged atmospheric edges.
Expressive poetic realism with soft sculptural lighting, luminous warm
rim light cutting through misty dusty shadows. Nostalgic muted palette
of warm sepia, burnt sienna, slate blue, and faded cream. Cinematic
composition with atmospheric depth and generous quiet negative space,
subtle paper tooth showing through strokes, vintage literary magazine
illustration feel.

negative:
sharp crisp ink outlines, flat vector, 3d render, photorealistic,
anime, glossy plastic sheen, neon saturated colors, harsh digital
sharpening, modern objects, text watermark
```

### 6.6 Classical Xieyi Ink & Light Ochre（传统浅绛写意水墨风）
- **Best for**: 山水田园诗、道家/禅意哲学、苍茫远景与情绪留白
```text
Traditional Chinese xieyi ink-wash painting with light mineral glazes
(qianjiang shanshui style) on aged raw xuan rice paper. Expressive
wet-on-wet ink washes, visible dry-brush strokes (feibai), soft ink
diffusion and spontaneous brushwork. Restrained palette of graduated
sumi ink blacks, warm light ochre, and faint mineral indigo, vast
breathing negative space leaving over half the paper open. Poetic
contemplative atmosphere, aged yellowed xuan paper fibers, subtle
faded pigment patina, authentic vintage painting scroll feel.

negative:
tight uniform outlines, heavy opaque gouache, thick oil paint, bright
saturated colors, 3d render, photorealistic, anime, digital smooth
gradients, cluttered busy background, modern objects, text watermark
```

---

## 7. FFmpeg Audio Mix & Video Filter Cheatsheet

- **Anti-jitter scaling (no `zoompan`)**:
  ```text
  # 16:9 horizontal
  scale=1920:1080:flags=lanczos,fps=24,format=yuv420p
  # 9:16 vertical
  scale=1080:1920:flags=lanczos,fps=24,format=yuv420p
  ```
- **PTS-safe audio slicing (before `afade`)**:
  ```text
  ffmpeg -y -ss <start> -to <end> -i <input.wav> -af "asetpts=PTS-STARTPTS,afade=t=in:st=0:d=0.015,afade=t=out:st=<dur-0.015>:d=0.015" ...
  ```
- **Transitions**:
  - Within act: hard cut
  - Between acts: `0.7s` fade to black
  - Continuous mood transition: `0.6–1.4s` `xfade=transition=fade`
  - Outro tail: `5s` wide shot + pure BGM fading out to black
- **Audio mix graph**:
  - Narration: `volume=1.18` (split into main mix + sidechain trigger)
  - BGM: `volume=0.31`, ducked via `sidechaincompress=threshold=0.03:ratio=3.0:attack=80:release=500`
  - Veo ambient: `volume=0.30`
  - Optional Act 1 birdsong boost: `highpass=f=1200,equalizer=f=3800:width_type=q:width=1.5:g=3` (fade out before Act 2)
  - Master bus: `alimiter=limit=0.95`
