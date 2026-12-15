# Templates, Prompts & FFmpeg Reference

Reference material for `video-pipeline`.

---

## 1. `brief.md` Template

```markdown
# Video Brief: {Theme Title}

- **Created**: {YYYY-MM-DD}
- **Folder**: `{YYYYMMDD}-{theme}`
- **Purpose / Platform**: {e.g. 公开课片头 | 视频号/抖音竖屏 | 品牌故事}
- **Aspect Ratio & Output**: {16:9, 1920x1080, 24fps | 9:16 竖屏, 1080x1920, 24fps}
- **Target Duration**: {e.g. ~45s + 5s outro}
- **Premise**: {one line copied from `concept.md`}
- **Subtitle Style**: {竖排从右到左 / 底部居中淡入} · 9:16 safe zone per §3.5
- **Locked Visual Style**: {TBD in Step 4} (style block · anchor image path · motion family F1–F5)
- **Flow Project**: {name `{YYYYMMDD}-{theme}` · id from the first gflow call}
- **Video Credit Budget**: {e.g. ≤ 150 Veo credits · spent so far: 0}
- **Global Continuity Rules**:
  - {e.g. 客船只在第 2–5 镜出现，始终停在画面左侧江岸}

## Reference Set (Step 5)
- **Characters**: {NAME} · portrait `refs/{name}_portrait.png` · full body `refs/{name}_body.png` · Flow entity `{entity_id}` (if registered)
- **Props**: {PROP} · `refs/{prop}.png`
- **Location masters**: {place} · `refs/loc_{place}.png` · light from {direction}

## Continuity Tokens (paste verbatim, in the prompt's language, see §3.4)
- `{NAME}` EN: {fixed English phrase, era-specific from the period context in `concept.md`} · ZH: {同一内容的中文短语}
- `{PROP}` EN: {...} · ZH: {...}

## Progress Checklist
- [x] Step 1: Project initialized & `brief.md` saved
- [ ] Step 2: Track, premise, reading / core question & fact table, period context, anchors agreed (`concept.md`, `concept-facts.md`)
- [ ] Step 3: A/V script, voice, narration & BGM locked (`script-and-audio.md`)
- [ ] Step 4: Style picked blind, motion-tested & locked (`styles/style-comparison.md`)
- [ ] Step 5: Look development: characters, props, location masters, tokens (`refs/`)
- [ ] Step 6: Shot cards, frames, contact sheet & animatic approved (`storyboard/`)
- [ ] Step 7: Credit gate approved, clips generated via gflow (`clips/clips.md`, `clips/01.mp4`..)
- [ ] Step 8: FFmpeg 1080p 24fps assembly, cover & verification (`output/final.mp4`, `output/cover_16x9.png`)

## Retrospective / Skill Improvements
- {measured costs by clip duration, browser modes, refusals and fixes, motion-test vs real clips}
```

---

## 2. `clips/clips.md` Template

```markdown
# Clips (gflow · Veo 3.1 Lite i2v)

- **Flow project**: `{project id}`
- **Defaults**: `mode=i2v` · `model=veo-lite` · `aspect={16:9 | 9:16}` · 8s (4/6 s only where the shot card asks) · 720p · `count=1`
- **Budget**: {N} credits · **Balance before**: {X} · **Measured cost / clip**: {8 s: … · 4 s: … · 6 s: …}
- **Trial shot**: {NN — the hardest shot of the dominant motion family, and why}
- **Browser**: {9:16 start-frame-only → headless | 16:9 or end frame → visible browser}

| Shot | Start frame | End frame | Dur | Take | media id | Credits | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| 04 | `storyboard/04_bell_turn.png` | — | 8 | 1 | | | pending | trial clip (figure motion) |

---

### Shot 01 (Act 1 · 00:00–00:03)
- **initial_frame**: `/abs/path/{project}/storyboard/01_dew_petals.png`
- **end_frame**: none *(only for matched-angle transitions like candle burning down / dusk-to-night)*
- **duration**: unset (8 s) *(or 4 / 6 per the shot card)*
- **Output**: `clips/01.mp4`
- **Shot card**: `storyboard/storyboard.md` row 01 (motion, camera, final image, use window)
- **Prompt** (built with §4.3, passed lint §4.5):
  ```text
  {video prompt}
  ```
```

---

## 3. Director & Storyboard Playbook

Most bad clips are decided before any prompt is written: a beat too thin for its clip, a start frame with no room for the camera move, a prop touching the surface it must leave, two shots that do not cut together. Design the shot first; the prompts in §4 are then assembled from the storyboard row and never invent anything.

### 3.1 Director pass (top of `storyboard/storyboard.md`, before any frame)

The five anchors, arc and colour progression come from `concept.md` (`creative-direction.md` §1). Turn them into a per-act table:

| Act | Intent (what the viewer feels) | Dominant scale | Energy | Colour state | Key light | Motif state |
|---|---|---|---|---|---|---|
| 起 | {…} | wide | `still` / `gentle` / `rising` / `release` | {e.g. cold slate blue} | {e.g. low moon from frame right} | {e.g. distant, cold} |

- **Motif placements**: open, turn, close. The motif changes state each time (lantern lit → guttering → cold at dawn); an object that never changes state is decoration.
- **Rhythm follows the narration**: lingering acts get fewer, longer shots (use 5–7 s of an 8 s clip); the peak gets more, shorter cuts (2–3 s each, from 4 s clips or two windows of one 8 s clip). A silence gets one held shot, never several.

### 3.2 Shot card (one storyboard row; an empty field means missing direction)

| Field | What to write |
|---|---|
| `Shot` · `Act` · `Narration` | ID, act, the line(s) covered with timecodes from `audio/timestamps.json` |
| `Picture anchor` | The narration phrase from which this picture is valid; the picture never shows an event before the voice reaches it |
| `Period` | Era · region · identity · life stage (story track) for what is in frame, from `concept.md` §1.6; flashbacks and comparisons take their own era |
| `Beat` | What changes for the viewer in this shot, in one sentence |
| `Scale & angle` | `macro` / `close-up` / `medium` / `wide` + eye-level / low / high / top-down |
| `Focal point` | The ONE thing the eye lands on in under half a second |
| `Depth layers` | FG (frames or obstructs) · MG (the subject and its act) · BG (context or stake) |
| `Three details` | ① environmental pressure (weather, light source, surface) ② physical micro-action (sleeve lifts, brush pauses, petal tips over) ③ sound anchor or motif |
| `Emotion via object` | The feeling carried by an object's state, not a face (cold teacup, guttered candle, an empty boat seat) |
| `Start-frame staging` | Pose caught mid-gesture, props an arm's length from surfaces they must leave, margin for the camera move |
| `Duration` | Clip length: `8` (default) / `6` / `4` (instant event, or a 2–3 s use window at the peak) |
| `Motion` | One slow continuous process with a start state and an end state filling the duration, plus 1–2 environmental motions |
| `Light & colour` | Key-light direction and the act's colour state from the per-act table |
| `Camera` | Exactly one move: `static` / `slow push-in` / `slow pull-out` / `slow lateral truck` / `slow pan` / `tilt up` / `tilt down` |
| `Final image` | The frame the clip ends on, as a picture |
| `Use window` | The seconds of the clip the edit uses, e.g. `1.0–5.5` |
| `Cut to next` | Match on gaze / motion / shape / sound, or `act break (fade)` |
| `Subtitle placement` | `left-vertical` / `right-vertical` / `bottom-center` / `none` (from the actual composition) |
| `Continuity tokens` | Verbatim wardrobe and prop phrases (see §3.4) |
| `Refs` | Style image, character (saved entity or full body), location master, prop: which ones and their roles (§4.2) |
| `Image` · `media id` | Filled after generation |

### 3.3 Shot design rules

- **The motion must fill the clip.** Veo invents action in the back half when given one second of action in eight. Prefer slow continuous processes (mist creeping across the far bank, a candle's wax bead running down, a sleeve lifting and settling twice in the wind, petals drifting down one by one). An instant event (a bird takes off) needs a 4 s clip or a short `Use window` around it, or a different beat.
- **Camera follows the beat.** `static` for contemplation and for any shot with a figure's face or hands; `slow push-in` for rising focus; `slow pull-out` for reveal, loneliness, endings; `lateral truck` or `pan` to follow a gaze or a journey; `tilt` to reveal height. Never the same move more than twice in a row; act breaks usually sit on static shots.
- **Design the start frame for its move.** A push-in needs the subject well clear of the frame edges and subtitle space that survives the tighter crop; a pull-out starts tight on the focal point; every element that must move (mist, water, sleeves, flame, leaves) is already visible in the frame.
- **Light is a state, not a journey.** "Warm low sun from frame left" holds; "a sunbeam travels across the scroll" makes objects grow or loom.
- **Story track: stage only what the fact table supports.** A staged scene may show a recorded event; an unrecorded moment stays generic (a figure at a desk at night) and never adds an object, gesture or written words the narration would then seem to confirm.
- **Stage away from generation risk.** Figures as back view, side profile or small in a wide (faces drift less); hands only in close-ups that need them; no crowds, no two faces in one shot; no readable signs, books or scrolls (anything that carries text invents text); no splashes or fast motion in close-up.
- **Screen direction and eyelines.** A figure keeps facing or walking the same way within an act unless turning is the beat; a look off-frame left is answered by the next shot's subject on the right; key-light direction stays fixed within an act.
- **Cut links.** Every row names how it joins the next: gaze (he looks down → macro of the letter), motion (falling petal → ripple in the pond), shape (round moon → round lantern), sound (temple bell bridges the cut), or act break. Two static wides of the same scale back to back is a dead cut.
- **Scale ladder.** Within a scene move progressively (wide → medium → close-up → macro) or jump on purpose at a beat; do not scatter.

### 3.4 Continuity tokens

Write each recurring element once in `brief.md`, era-specific from the period context (`creative-direction.md` §1.6), in **English and Chinese**, and paste the version matching the prompt's language **verbatim** into every image and video prompt that shows it (video prompts are always English). Faces hold better than clothes, so wardrobe is the token that matters most.

```text
TRAVELLER
  EN: a lean traveller with a futou black gauze headwrap, wearing a faded indigo round-collared robe (yuanlingpao) with a plain leather belt
  ZH: 身形清瘦的旅人，头戴黑色纱质幞头，身穿褪色靛蓝圆领袍，系素色革带
BOAT
  EN: a small wooden passenger boat with a curved woven bamboo-mat canopy, unpainted
  ZH: 一艘未上漆的小木客船，船上覆弧形竹编篷
LANTERN
  EN: a round white paper lantern on a short bamboo pole, glowing warm amber
  ZH: 短竹竿挑着的一盏圆形白纸灯笼，透出温暖琥珀色光
```

### 3.5 Safe zones for 9:16 platforms

Feed apps draw their own UI over vertical video. Keep subtitles, the focal point and the hook's key element out of these areas (approximate; check the target app):

| Zone | Covered by | Keep clear |
|---|---|---|
| Bottom ~25% | caption, account name, music bar | subtitles and the focal point |
| Right ~15% (middle and lower half) | like / comment / share column | `right-vertical` subtitles: move them up or use `left-vertical` |
| Top ~8% | status bar, search, tabs | titles |

For `9:16`, the composition line in §4.1 names the subtitle space inside the safe area (e.g. `the upper-left area is open mist kept empty for vertical subtitles`).

---

## 4. Prompt Playbook (Nano Banana via `gflow_generate_image`, Veo 3.1 Lite via `gflow_generate_video`)

Sources: Google's Nano Banana and Veo 3.1 prompting guides, gflow's measured failure notes, and patterns from `smixs/visual-skills`. Write video prompts in **English**. Image prompts follow the language of the style block (§7.0): English by default, Chinese when a Chinese preset is used; one language per prompt, so paste the continuity token and the reference-role lines in that language too (§3.4, §4.2). In English prompts, Chinese garments and objects keep their name plus a short description (`hanfu robe`, `wupeng boat with a black canopy`).

### 4.1 Text-to-image (style candidates, the hero anchor, the first establishing frame)

A narrative paragraph, most important content first. No keyword lists, no `negative:` block.

```text
{Scale & angle}, {focal point}: {subject + continuity token} {caught mid-gesture} {in setting}. {Depth: foreground ... ; background ...}. {Weather, time of day, light state with direction}. {Colour state of this act: e.g. cold slate-blue night palette with one warm amber accent}. {Composition: subject in the {right third}; the {left third / upper half} is open {mist / sky / plain paper} kept empty for subtitles}. Full-frame {16:9|9:16} image filling the entire frame edge to edge.
{Style block from §7, verbatim}.
The picture carries no lettering of any kind: no inscription, no calligraphy, no seal stamp, no signature, no watermark; paper, sky and wall areas stay blank.
Avoid: {3–6 artefacts only, e.g. 3d render, glossy plastic sheen, extra fingers, oversaturated colour}.
```

- Describe absences positively in the scene ("an empty riverbank", "a bare stone table") rather than "no people"; keep `no ...` for the lettering line and the `Avoid:` artefacts.
- Optics: on `nano2` / `nano2-lite` numeric lens specs are largely ignored; describe the effect (`wide-angle view`, `telephoto compression`, `macro close-up`, `shallow depth of field`). Never name film formats (gflow ground rules).
- Painterly styles: `nano2` (Nano Banana 2.1) is the stronger stylizer; keep `nano3` for photoreal at `9:16`.
- Chinese-painting styles invite red seal stamps and calligraphy in empty areas: the lettering line above is mandatory for them, and the empty area is described as `plain unmarked paper wash` / `blank misty sky`.
- Length: one or two paragraphs, roughly 80–180 words plus the style block.

**Worked example (photoreal, 16:9)**

```text
Macro close-up, low angle, of a dew-drenched pale pink crabapple blossom branch reaching diagonally in from the right edge. Two olive-green Japanese white-eye songbirds perch on the wet branch: the right bird lifts its head with its beak open mid-chirp, the left bird tilts its head toward it, listening. Foreground: a soft out-of-focus leaf edge at the bottom right; background: creamy deep-green bokeh of a rain-washed garden. Early spring morning just after rain, warm low golden sunlight from the upper left rim-lights the feathers and every water droplet. The birds sit in the right third; the left third is open soft-focus green kept empty for vertical subtitles. Full-frame 16:9 image filling the entire frame edge to edge.
Photorealistic nature-documentary photograph, authentic optical bokeh, fine natural texture in feathers and petals.
The picture carries no lettering of any kind: no inscription, no seal stamp, no signature, no watermark.
Avoid: 3d render, glossy plastic sheen, oversaturated colour, extra legs or beaks.
```

### 4.2 Reference images (every shot after the style is locked)

Text alone does not hold a style, a face or a place across 10–15 shots. Pass the references from Step 5 and give every image an explicit role, including what NOT to copy.

```text
Image 1 is the style reference: match its medium, brushwork, line weight and paper texture exactly; take the colours from the description below, not from this image; do not copy its composition, subject or layout.
Image 2 is the location reference: the same riverbank, the same position of the bridge and the same light direction; show it from the new camera angle and scale described below.
{4.1 paragraph for this shot, continuity tokens verbatim}
```

Chinese prompt version of the role lines:

```text
图1是风格参考：严格沿用它的媒介、笔触、线条粗细和纸张肌理；色彩按下文描述，不照搬图1的配色；不要复制它的构图、主体和布局。
图2是场景参考：同一段河岸、桥的位置和光源方向不变；按下文描述的新机位和景别呈现。
```

- **Palette**: the style image must not dictate colour, or every act collapses into its palette and the colour progression is lost. When an act's colour state matches the style image, the role line may say "match its palette".
- **Characters**: a registered character goes in `reference_entities=[id]` + `reference_entity_names=[name]` (or `@Name` in the prompt), not as an image; its role is implied. Unregistered: pass the full-body image with `Image N is the character reference: the same TRAVELLER, same face and the same robe; give him the new pose and camera angle described below.`
- Images are numbered in the order of `reference_images`. Check on the first referenced shot that the roles were followed.
- **Browser and caps**: one local reference in an existing project, or one saved character alone, runs headless with `nano2`; more references, or a character plus images, may open a visible browser (unmeasured here: log it). `nano2` takes up to 10 references. If a shot can take only one, take the character when the figure is large in frame, the location master for wides, otherwise the style image.
- **Fixing one frame**: pass the frame itself as the only reference and edit it: `{change} {target} {details}. Keep the exact camera angle, composition, lighting, style and everything else identical; change nothing else.` Branch at most 1–2 edits from an approved frame; detail softens over long edit chains.
- **End frames** for start+end clips are made this way from the start frame (§4.4); so are start frames that continue the previous clip's last frame (match cuts on motion).

### 4.3 Image-to-video (Veo 3.1 Lite, start frame)

The start frame already fixes appearance, setting, light and style. **Describe only motion, camera, stability and sound.** Re-describing the image confuses the model. Refer to subjects generically (`the scholar`, `he`, `the branch`).

```text
Maintain the subject, composition and style of the first frame. {Camera: one move, its speed, and where it ends}.
{Subject motion: one slow continuous action with start → end state, spread across the whole {eight | six | four} seconds}. {Environmental motion: 1–2 natural movements}.
{Stability: The {key object} keeps its size and position throughout; the light stays {state}. {If figures: their faces, costumes and the number of figures stay the same throughout.}}
{Style hold: the family sentence from §4.3a, then: The medium never changes: it does not turn {3D / photographic / paper-sculpted}.}
Ends on {final image from the shot card}.
Audio: {ambient bed}. SFX: {1–2 specific sounds, optionally timed}. No dialogue, no voices, no music.
```

- **Pick the motion family first** (§4.3a): it caps how much may move and which camera moves the style survives.
- **Name every moving element with its own small verb** (hair stirs, hem swings, lantern sways, reflection ripples) instead of one general "gentle motion".
- **One camera move**, stated first. For a static shot: `The camera is locked off and does not move.`
- Speed words: `slowly`, `gently`, `barely`, `over the full eight seconds` (match the clip's duration). Avoid `suddenly`, `quickly`, `bursts`.
- Light as a state ("candlelight flickers steadily"), never travelling across an object. Objects that must not appear late: "already fully visible from the first frame".
- No emotion words: the body or the object shows it ("his hand stops above the paper, then lowers the brush").
- Length 60–130 words. Over ~1,200 characters risks a 400 from Flow.
- **Metaphors belong to the frame, not to the motion line.** A poem's figure of speech (群山如蛇舞, 高原如象驰) is drawn into the start frame's shapes. Written as a motion verb (`the herd of white hills surging and racing`), Veo animates the solid subject itself: the hills morphed and multiplied, the camera move was ignored, and the woodcut turned to grey wash after 4 s (measured, 《沁园春·雪》 S06). Motion lines move only the loose element (snow, mist, water, a bird) and the camera.
- **SFX are pictured.** Veo draws the source of every sound it is asked for. Request only sounds whose source is already visible in the start frame and keeps its state (water rumbling, wind, a bell already in frame). A timed event sound (`a sharp crack of ice at 5 seconds`) made Veo grow a huge cracking ice slab mid-river from 2.75 s (measured, 《沁园春·雪》 S04). Event sounds go into the Step 8 sound mix instead.
- Audio: Veo needs the `Audio:` label to plan sound; the final short negation for speech and music is kept (measured clean ambient on Flow by other pipelines). If a clip still has speech or music, mute that clip's audio in Step 8 and lay an ambient bed instead of paying for a re-take.
- **Omni 1.2 Flash (optional, per shot)**: `mode: "r2v"`, `model: "omni-1.2-flash"`, `reference_images` = [storyboard frame, character image], `duration` 3–15 s. Use it when (a) a figure's face must stay identical across many shots, or (b) the narration line needs a clip length other than 8 s (set `duration` to the line plus ~1 s). Another pipeline measured near 1:1 composition and character consistency with frame + character image on Flow. It costs more, opens a visible browser, and is unmeasured here: trial one shot and record the credit cost before using it widely.

**Worked example (photoreal macro, family F5, static)**

```text
Maintain the subject, composition and style of the first frame. The camera is locked off and does not move.
Over the full eight seconds the right bird keeps chirping in short bursts of beak movement while the left bird slowly turns its head toward it and fluffs its chest feathers once. A gentle breeze sways the blossom branch a few millimetres; one water droplet swells at a leaf tip and falls near the end.
The branch keeps its size and position; the warm morning light stays steady.
Ends on both birds still on the branch, the left one facing the right.
Audio: quiet post-rain garden ambience, soft breeze in leaves. SFX: two bright white-eye chirps, a faint drip at about 6 seconds. No dialogue, no voices, no music.
```

**Worked example (hand-painted gouache, family F2, 9:16, push-in)**

```text
Maintain the subject, composition and style of the first frame. Very slow push-in toward the scholar, ending at a medium shot with his shoulders in the lower third.
The scholar stands still in side profile; over the eight seconds his wide sleeve lifts in the wind and settles twice, and he slowly lowers his gaze to the river. Mist drifts from right to left across the far bank, thinning around the distant bridge.
The bridge and the far mountains keep their size and position; the dusk light stays soft and even.
Foreground, middle ground and background move as separate flat painted layers with gentle parallax, like a multiplane animation camera; brushwork and paper grain stay unchanged. The medium never changes: it does not turn photographic or 3D.
Ends on his lowered gaze toward the water.
Audio: wide quiet river ambience, steady evening wind. SFX: one distant temple bell near the end. No dialogue, no voices, no music.
```

### 4.3a Motion families (pick by style, then fill the §4.3 template)

How much a style survives Veo's motion depends on how it is made. Flat, line-based paintings "boil" (lines and textures crawl) as soon as much moves; 3D and stop-motion looks hold full acting. Every style in §7 and in `styles-hailey.md` belongs to one family; its row sets the motion budget, the camera, and the style-hold sentence for §4.3.

| Family | Styles | Motion budget (per 8 s clip; halve for 4 s) | Camera | Style-hold sentence | Avoid in the prompt |
|---|---|---|---|---|---|
| **F1 Ink & line painting** | 7.3 gongbi, 7.6 xieyi, B07, B13, B15, A07 | 1 environmental motion (mist, water, petals, gauze) + at most one small fabric or hair motion; figures hold their pose | locked off, or a barely perceptible push-in | `Only the mist, water and fabric move; every outline, brushstroke and the paper texture stay fixed, like a gently animated ink painting.` | walking, head turns, hands, fast water, light changes |
| **F2 Layered painting & print** | 7.1 gouache, 7.2 pen & wash, 7.4 woodblock, 7.5 pastel, B12, B03, B06, B10, B01, A01, A06, A08, A09, A11, A12, B09, B16, B17 | 1 slow figure motion + 1–2 environmental motions | slow lateral truck or slow push-in, with parallax between layers | `Foreground, middle ground and background move as separate flat painted layers with gentle parallax, like a multiplane animation camera; brushwork and paper grain stay unchanged.` | fast moves, rotating camera, light sweeping across surfaces |
| **F3 Cel animation** | B14, B18, B02, A13 | one clear gesture or short acting beat + environment | static, slow pan or slow push-in | `Animated like traditional hand-drawn cel animation: clean ink outlines, flat colour and hard-edged shadows stay crisp, with smooth steady motion.` | photographic lighting, 3D turns of the head or body |
| **F4 3D & stop-motion** | A02, A03, A10, B04, B05, B08, B11, B19 | full acting: a gesture, a turn, a walk of a few steps | any one move, including arcs and tracking | 3D: `Stylized 3D animation with the same materials, proportions and soft lighting throughout.` Stop-motion: `Handmade stop-motion movement at a slightly stepped pace; the felt, clay and stitched textures never change.` | photoreal skin, smooth plastic surfaces |
| **F5 Photoreal** | §4.1 photoreal shots, A04, A05 | natural physics: describe the consequence of each action (the branch dips and springs back, ripples spread) | any one move | `Natural real-world motion and physics; the light and colour of the first frame stay consistent.` | stylization words, impossible speeds |

Notes:
- **Figures in F1–F2**: keep them small, in profile or from behind, and give them one slow action that starts and ends in the clip (lowers the brush, lifts the cup and holds it). Walking and talking belong to F3–F4.
- **Parallax is the painterly camera.** A slow lateral truck across a frame with a clear foreground, middle ground and background reads as depth without forcing the painting to redraw itself. Stage F2 start frames with three distinct depth layers (§3.2).
- If a style is not in the table, place it by how it is made: line work and flat wash → F1; opaque paint, print or paper layers → F2; hard-edged cel shading → F3; modelled 3D or physical puppets → F4.

### 4.4 Start + end frame (only for matched-angle state changes)

1. Make the end frame from the start frame with a §4.2 keep-clause edit: `Change only: the candle has burned down by half, wax pooled at its base, the window light has turned deep blue dusk. Keep the exact camera angle, composition, objects and style identical; change nothing else.`
2. Video prompt describes the transition: `The camera is locked off. Over eight seconds the candle burns slowly down as daylight in the window fades evenly into deep blue dusk; the flame keeps flickering steadily. Audio: ...`
3. Pass `end_frame`. This shape drives Flow's UI in a visible browser.

### 4.5 Prompt lint (check every prompt before the call)

**Image**: narrative sentences, not tags · scale, angle and focal point in the first sentence · continuity tokens pasted verbatim, in the prompt's language · reference roles stated, style image not dictating palette · colour state of the act · subtitle space named with a position (inside the §3.5 safe zone for 9:16) · full-frame edge-to-edge line · lettering line · `Avoid:` holds artefacts only · no film-format words (`35mm`, `film`, `cinematic`, `IMAX`, `film grain`) · no filler (`masterpiece`, `stunning`, `beautiful lighting`, `epic`, `high quality`) · no age words near a person · no emotion named without a body or object.

**Video**: motion family chosen and its budget respected · starts with the maintain line and one camera move · each moving element has its own verb · figure/count lock line when figures are present · does not re-describe appearance · motion has a start and an end state and fills the clip duration · light described as a state · stability line names the key object · final image named · `Audio:` line present · every SFX has a visible source already in the frame, no timed event sounds · no `suddenly`/`quickly` · no text-carrying objects introduced · 60–130 words.

### 4.6 Re-roll diagnosis

Change one thing per re-roll, at most two re-rolls per shot; after that, restage the shot in the storyboard. When a defect appears in several shots, compare what those shots were given (references, tokens) before touching wording.

| Symptom | Likely cause | Fix |
|---|---|---|
| Style differs shot to shot | Style carried by text only | Pass the locked style image as Image 1 (§4.2) |
| Robe, cap or prop changes | Token paraphrased | Paste the continuity token verbatim; add the character reference |
| Red seal stamp, calligraphy, fake signature | Painting vocabulary invites inscriptions | Lettering line + describe empty areas as blank wash; re-roll |
| Dark bars, sprocket border | Film-format words or `cinematic` | Remove them; keep the full-frame line |
| Flat, dead frame | No three details, no focal point | Fill the shot card's `Three details` and `Focal point` |
| Clip invents action in the second half | Motion too thin for the clip | Longer continuous process, or shorten `Use window` |
| Object grows, looms or assembles | Travelling light/gaze, or camera move plus object action | Light as a state; lock the camera; "already fully visible from the first frame" |
| Painterly clip turns photographic, boils | Too much motion for the style | Static or slower camera, fewer motions, style-hold line |
| Face changes mid-shot | Face large and frontal | Restage as profile, back view, or smaller in frame |
| Lines crawl, textures boil | Motion budget above the style's family | Drop to the family budget; static camera; slow the clip in Step 8 |
| Medium changes (paper turns 3D, painting turns photo) | No medium lock | Add the family style-hold sentence plus "the medium never changes" |
| Speech or music in the clip | Veo audio default | Mute the clip in Step 8 and use an ambient bed; re-take only if picture is also wrong |
| Every act has the same colours | Style image dictating palette | Role line "take the colours from the description" + the act's colour state in the prompt (§4.2) |
| Same place looks different shot to shot | No location master | Pass the location master with its role (§4.2) |
| Wrong-era costume or building | Generic token, no research | Era-specific token from the period context; describe the period item by name and shape |
| Something appears in an empty area (a ghost ridge in blank sky) in a locked-off clip | Veo fills blank paper/sky with invented content | Free fix: paste the first frame's clean region over the whole clip (`-loop 1 -i sky.png` + `overlay=0:0:shortest=1`), keeping the edge in blank paper clear of real objects (measured, S13) |
| Solid landforms morph, multiply or crawl; camera move ignored | A metaphor written as motion (`hills surging`, `mountains dancing`) | Move only snow / mist / water / birds and the camera; keep the metaphor in the frame |
| A large object appears or an event happens mid-clip that no one asked to see | A timed `SFX:` event (crack, splash, thud) whose source was not in the frame | Drop the event sound; keep only ambient sounds of visible sources; add the sound in Step 8 |
| Prop sticks to a surface or duplicates | It touches that surface in the start frame | Restage it an arm's length away in the frame |

---

## 5. Theme Adaptation Examples

A theme adapts through its premise, not through a fixed scale ladder. See `creative-direction.md` §6 for worked examples of both tracks (poetry: 《枫桥夜泊》 reading → anchors → A/V script → style; story: core question → fact table → structure → life stages). Sound and music pairings that have suited past themes:

- **婉约秋夜** (《枫桥夜泊》): river water, one bell with long decay; low guqin and xiao.
- **清幽山水** (《山居秋暝》): stream and pine wind after rain; clear guzheng and bamboo flute.
- **大气磅礴** (《望庐山瀑布》/《将进酒》): roaring water and mountain wind; guofeng instrumental with drums.

---

## 6. Google Flow Credits (`Veo 3.1 Lite`, 720p)

Always read the live balance with `gflow_get_credits` before the credit gate and after the trial clip; the per-clip cost measured there wins over this table. Images (Nano Banana) spend no Veo credits; they use Flow's daily image quota.

`veo-lite` accepts 4, 6 and 8 s (`gflow_list_models`). The table is for 8 s; 4 s and 6 s costs, and whether they keep the headless direct shape, are unmeasured here: measure on first use. `veo-lite-lp` (lower priority) is also listed; its cost and queue time are unmeasured.

| Plan | Price | Video Credits | Cost / Clip | Est. Extra Output |
| :--- | :--- | :--- | :--- | :--- |
| Free | \$0 | 50 / day (resets daily) | 10 / clip | ~5 clips / day |
| Google AI Plus | \$4.99 / mo | 50 / day + 200 / mo | 10 / clip | ~20 extra / mo |
| Google AI Pro | \$19.99 / mo | 50 / day + 1,000 / mo | 10 / clip | ~100 extra / mo |
| Google AI Ultra (Base) | \$99.99 / mo | 50 / day + 10,000 / mo | 5 / clip (50% off) | ~2,000 extra / mo |
| Google AI Ultra (High) | \$199.99 / mo | 50 / day + 25,000 / mo | 5 / clip (50% off) | ~5,000 extra / mo |

### gflow call cheatsheet

| Purpose | Tool | Key arguments | Browser |
|---|---|---|---|
| Session check | `gflow_auth_status` | — | none / short headless |
| Balance | `gflow_get_credits` | — | browser read on macOS |
| Style / storyboard frame | `gflow_generate_image` | `prompt`, `aspect`, `model="nano2"`, `count` 1–4, `project` | headless (direct), also with a style reference (one local file, existing project). Under a system proxy it runs headed via the UI, ~2 min per image (measured; see the proxy note below) |
| Frame with hero anchor | `gflow_generate_image` | + `reference_images=["/abs/hero.png"]` | headless with 1 local ref in an existing project |
| Clip from frame | `gflow_generate_video` | `mode="i2v"`, `initial_frame`, `model="veo-lite"`, `aspect`, `project` | headless at 9:16; visible at 16:9 or with `end_frame`. Cost 10 credits for 8 s 720p (measured). If a measured shape reports `route: ui`, `visibility: headed`, the cause is the environment, not the project: any proxy gflow can see (macOS System Proxy, `HTTPS_PROXY`, `GFLOW_CLI_BROWSER_PROXY`) or `labs.google` forces the UI path. Check `scutil --proxy`; with Clash/v2ray, switch System Proxy off and TUN mode on |
| Frame with a saved character | `gflow_generate_image` | + `reference_entities=[id]`, `reference_entity_names=[name]` | headless with one saved character; more refs unmeasured |
| Register a character | `gflow_character_create` | `project`, `name`, `image` (portrait), `body_image` | browser (character editor); no credits, no quota from local images |
| Continue a clip | `gflow_extend_video` | `source`, `prompt`, `duration` 3–10, `max_credits` | headless UI; spends credits, unmeasured here |
| Recover a paid clip | `gflow_download_media` | `media_id` | short |
| Sharper cover base | `gflow_upscale_image` | `media_id`, `scale="2k"` (free) | headless |

---

## 7. Style Preset Library

### 7.0 How a style block is written

Every preset follows one field order (structure adapted from Hailey's style collections, @HaileyAILabs, Vol. 01–02). The block is pasted verbatim into §4.1 prompts; the figure-design field decides how faces and bodies are drawn, while §3.4 continuity tokens decide who the character is and what they wear.

| Field | What it fixes | Example |
|---|---|---|
| ① Medium & technique | What the image is made of | `opaque gouache with dry-brush texture on textured paper` |
| ② Figure design | Proportions, face shape, eyes, expression | `slender adult proportions, narrow oval face, long narrow eyes, restrained expression` |
| ③ Materials & texture | Surfaces and their contrast | `matte paper grain, fine halftone print grain, soft silk drape` |
| ④ Palette | 3–5 named colours (+ one accent) | `ivory, grey-green, ochre-orange, pale blue-cyan` |
| ⑤ Light | Source, direction, contrast | `single soft side light, low contrast atmospheric perspective` |
| ⑥ Composition | Space and layout habits | `generous negative space, layered distant mountains` |
| ⑦ Avoid | The failure modes typical of THIS style | `avoid modern influencer faces, heavy filters, 3D lighting` |

Plus two lines kept next to the block (not pasted into the prompt):
- **Best for**: themes it suits.
- **Motion hint (i2v)**: how much and what kind of motion the style survives in Veo; feeds the §4.3 style-hold line.

**Deriving a block from a reference image the user likes**: Read the image and fill ① – ⑦ from what is visible (name the medium, describe how faces are drawn, name the palette colours), then test it in Step 4 against the same moment as the other candidates. Never name a living artist; describe the visual traits instead.

**Language**: a block may be English or Chinese (both render well on Nano Banana); keep the whole image prompt in the block's language. Video prompts stay English. Strip film-format words (`35mm`, `胶片质感`, `电影镜头`, `cinematic`) from any borrowed block before use.

---

### 7.1 Traditional Gouache Narrative Illustration（复古厚涂水粉叙事风）
- **Best for**: 近代史、人物传记、现实主义小说、强戏剧冲突
- **Motion family**: F2 (§4.3a)
- **Motion hint**: moderate; figures hold still, cloth and smoke move; slow push-in at most.
```text
Traditional gouache narrative illustration on textured watercolour paper: opaque paint with visible brush strokes and build-up, hand-drawn slightly irregular edges. Figures with realistic adult proportions, accurate anatomy and powerful gesture, faces simplified into a few confident planes. Matte pigment over a yellowed paper base with fine halftone print grain, faded colour and faint water stains near the edges. A muted, warm earthy palette of ochre, umber, olive green and dusty blue unifies the whole image. One directional light source with strong chiaroscuro and heavy modelling shadows. A clear focal subject against large simplified flat background masses, shallow depth, clean negative space. Avoid flat vector, 3d render, anime faces, smooth digital gradients, neon saturation and photographic realism.
```

### 7.2 Pen and Wash Illustration（钢笔淡彩插画风）
- **Best for**: 散文随笔、生活史、人物日常、温和冷静的观察者视角
- **Motion family**: F2 (§4.3a)
- **Motion hint**: low; linework boils under motion, so prefer static camera and small environmental motion.
```text
Pen and wash illustration: loose but structurally accurate ink pen lines with hatching for shadow, slightly trembling hand-drawn edges, transparent watercolour glazes. Figures drawn small to medium in frame, simple faces with a few lines, natural relaxed postures. Large areas of bare paper white on aged, lightly textured paper with faint ink-bleed water stains and subtle print grain. Soft transparent washes in muted tones with exactly one vermilion accent in the whole image (a scarf, a curtain or a lantern). Even, gentle daylight with no heavy cast shadows. Eye-level observer perspective, relaxed composition, rich but orderly scene detail and a quiet warm mood. Avoid heavy oil impasto, thick opaque shadows, fully painted backgrounds without white paper, saturated colour, 3d render and crisp digital sharpness.
```

### 7.3 Traditional Chinese Gongbi（传统工笔重彩连环画风）
- **Best for**: 宫廷/民俗典故、志怪传说、盛唐/宋明风物、精致叙事
- **Motion family**: F1 (§4.3a)
- **Motion hint**: low; flat colour areas tolerate slow drifting elements (petals, ribbons, water) better than figure motion.
```text
Traditional Chinese gongbi painting on xuan rice paper: fine even ink outlines of uniform thickness drawn first, then layered colour fills with graded fenran shading. Figures with elegant elongated adult proportions, oval faces, long narrow eyes, small vermilion lips and calm composed expressions, stylized but never cartoonish. Xuan paper fibre texture, slightly faded mineral pigments, fine print grain like a vintage lianhuanhua picture-book page. Vivid traditional pigments: vermilion, malachite green, gamboge, indigo, in bright but harmonious contrast. Flat even light with no cast shadows. Orderly classical composition with generous blank paper, a prominent subject and restrained background motifs. The empty paper stays unmarked: no inscription, no seal. Avoid sketchy realistic shading, strong perspective depth, anime big eyes, flat vector geometry, smooth digital gradients and cluttered backgrounds.
```

### 7.4 Vintage Woodblock / Linocut Print（复古套色木刻版画风）
- **Best for**: 批判文学、民间寓言、历史转折点、哲学/悬疑高张力叙事
- **Motion family**: F2 (§4.3a)
- **Motion hint**: very low; a print boils fast. Static camera, one slow environmental motion (smoke, mist, water). Measured (《沁园春·雪》 S04, static camera, drifting ice + blowing snow): gouge marks, hatching and paper grain held for 8 s with no boiling and no colour drift; the medium survives environmental motion well. Camera moves on woodcut (measured, same film): a slow lateral truck held for ~4 s (S05); a tilt-up was ignored and the landforms morphed (S06); a pull-out turned into a sliding, smearing warp with the sun striped by mist (S08, re-taken locked off and clean). Keep woodcut shots locked off; if a move is needed, use a short lateral truck and only its first 3–4 s.
```text
Vintage hand-carved woodblock print on coarse fibrous warm-cream paper: bold chiselled gouge marks, strong black ink silhouettes and expressive woodcut hatching. Figures as monumental simplified masses with angular carved faces and heavy hands. Slight hand-pressed ink unevenness and subtle colour registration offset, mid-century bookplate texture. A strict two-to-three colour relief palette: lampblack ink, aged parchment, and a single muted vermilion or Prussian blue accent. Dramatic high-contrast light carved into black and paper white. Graphic monumental composition with clean negative space. Avoid smooth airbrush, soft watercolour wash, glossy digital painting, rainbow gradients, 3d render and photographic realism.
```

### 7.5 Vintage Pastel & Charcoal（复古色粉炭笔插画风）
- **Best for**: 怀旧回忆录、书评精读、秋冬意境、温柔忧郁的人物内心戏
- **Motion family**: F2 (§4.3a)
- **Motion hint**: moderate; soft edges hide drift. Slow push-in, drifting dust or snow.
```text
Vintage dry pastel and soft charcoal narrative illustration on toothy warm-toned paper, visible chalky grain and smudged atmospheric edges. Figures in expressive poetic realism, faces softly modelled with lost edges and a quiet inward expression. Paper tooth shows through every stroke. A nostalgic muted palette of warm sepia, burnt sienna, slate blue and faded cream. Soft sculptural light with a luminous warm rim cutting through misty, dusty shadow. Full-frame composition edge to edge with atmospheric depth and generous quiet negative space, like a vintage literary-magazine illustration. Avoid sharp crisp ink outlines, flat vector, glossy plastic sheen, neon colour, harsh digital sharpening and 3d render.
```

### 7.6 Classical Xieyi Ink & Light Ochre（传统浅绛写意水墨风）
- **Best for**: 山水田园诗、道家/禅意哲学、苍茫远景与情绪留白
- **Motion family**: F1 (§4.3a)
- **Motion hint**: very low; mist, water and a single figure's sleeve only. Static or barely perceptible push-in.
```text
Traditional Chinese xieyi ink-wash painting with light mineral glazes in the qianjiang shanshui manner, on aged raw xuan rice paper: expressive wet-on-wet ink washes, dry-brush feibai strokes, soft ink diffusion and spontaneous brushwork. Figures tiny in the landscape, a few brush strokes each, seen from behind or in profile. Aged yellowed xuan fibres and faded pigment patina like an old painting scroll. A restrained palette of graduated sumi blacks, warm light ochre and faint mineral indigo. Diffuse, sourceless light carried by ink density. Vast breathing negative space leaving over half the paper open; the open paper stays blank, with no inscription and no seal. Avoid tight uniform outlines, heavy opaque gouache, bright saturated colour, cluttered backgrounds, 3d render and photographic realism.
```

### 7.7 Hailey's 32 styles → [styles-hailey.md](./styles-hailey.md)

All 32 style prompts from Hailey's two collections (Chinese, verbatim, with per-style motion hints and the words to strip before use). Closest fits for this pipeline's themes:

| ID | Style | Best for |
|---|---|---|
| B12 | 东方雅致手绘 | 古诗词生活场景、田园、文人雅事 |
| B15 | 东方青蓝工笔幻想 | 婉约词、神话仙境、离别相思 |
| B03 | 东方几何史诗 | 边塞诗、豪放词、历史大场面 |
| B07 | 金箔岩彩装饰画 | 咏物花鸟、宫廷、片头片尾 |
| B14 | 东方复古赛璐璐 | 传记、民间故事、人物表演 |
| A10 | 东方清透三维艺术动画风 | 东方群像、仙侠、典籍人物 |
| B16 | 逆光绘本奇幻 | 自然童话、巨物奇幻 |

---

## 8. FFmpeg Audio Mix & Video Filter Cheatsheet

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
- **BGM offset** (from Step 3): trim the start with `atrim=start={s},asetpts=PTS-STARTPTS`, or delay it with `adelay={ms}:all=1`, before `volume` and the sidechain.

### 8.1 BGM loudness curve (Step 3)

Short-term loudness (3 s window) per second; the swell is where `S` rises 6 dB or more. The window lags the music by ~1.5 s, so place the swell ~1.5 s before the first high reading.

```bash
ffmpeg -hide_banner -nostats -i audio/bgm.mp3 -af ebur128 -f null - 2>&1 \
  | awk '/t: /{for(i=1;i<=NF;i++){if($i=="t:")t=$(i+1); if($i=="S:")s=$(i+1)} sec=int(t); if(sec!=last){printf "%ds S=%s\n",sec,s; last=sec}}'
```

### 8.2 Contact sheet (Step 6 review gate 2)

All approved frames in shot order, numbered. Alternates live in `storyboard/takes/` and are not matched. Tile `384:216` for `16:9`, `216:384` for `9:16`; set `tile=COLSxROWS` to fit the shot count.

```bash
ffmpeg -y -pattern_type glob -i 'storyboard/[0-9][0-9]*.png' \
  -vf "scale=384:216:flags=lanczos,drawtext=fontfile=/System/Library/Fonts/Supplemental/Arial.ttf:text='%{eif\:n+1\:d\:2}':x=8:y=8:fontsize=28:fontcolor=white:box=1:boxcolor=black@0.5,tile=6x3:padding=6:color=white" \
  -frames:v 1 storyboard/contact_sheet.png
```

The label is the position in the sequence; when shots are split (`12a`, `12b`), read it against the file order. When a shot reuses another shot's clip (no frame of its own), build the sheet from a scratch folder of symlinks named `01.png…NN.png` with the reused frame linked twice, so numbers match shot numbers; use the same file twice in the animatic list.

### 8.3 Animatic (Step 6 review gate 3)

Each approved still held for its on-screen time (from its cut to the next cut on the narration timeline), with narration and BGM (offset applied). The concat list repeats the last file once, as the concat demuxer requires.

```text
# storyboard/animatic.txt
file '/abs/{project}/storyboard/01_moon.png'
duration 3.2
file '/abs/{project}/storyboard/02_lights.png'
duration 5.6
...
file '/abs/{project}/storyboard/12_wide.png'
duration 9.0
file '/abs/{project}/storyboard/12_wide.png'
```

```bash
ffmpeg -y -f concat -safe 0 -i storyboard/animatic.txt -i audio/narration_final.wav -i audio/bgm.mp3 \
  -filter_complex "[0:v]scale={W}:{H}:flags=lanczos,fps=24,format=yuv420p[v];[2:a]atrim=start={bgm_trim},asetpts=PTS-STARTPTS,volume=0.31[b];[1:a][b]amix=inputs=2:duration=longest:normalize=0[a]" \
  -map "[v]" -map "[a]" -t {total} -c:v libx264 -preset veryfast -crf 28 -c:a aac storyboard/animatic.mp4
```

### 8.4 Ambient track with J/L cuts (Step 8)

Build the Veo ambient as its own track so room tone never jumps at a hard cut. For each shot with cut time `T` on the timeline and use window `[u0, u1]`, take its audio from `u0 − L` (lead `L` = 0.3–0.5 s, clamped at 0) to `u1 + 0.3`, fade in over `L`, fade out over the last 0.3 s, and place it at `T − L`. The picture still cuts hard at `T`.

```text
[1:a]atrim=start={u0-L}:end={u1+0.3},asetpts=PTS-STARTPTS,afade=t=in:d={L},afade=t=out:st={dur-0.3}:d=0.3,adelay={(T-L)*1000}:all=1,volume=0.30[a1];
[2:a]...[a2];
[a1][a2]...amix=inputs={N}:duration=longest:normalize=0[amb]
```

`dur` is `(u1 + 0.3) − (u0 − L)`. A shot whose clip audio was dropped (speech or music) gets an ambient bed file in its place. For one bed per act instead, loop a single bed under the act and crossfade beds at act breaks.

---

## 9. Jimeng Audio Mechanics (`dreamina-canvas`)

Used by Step 3. Always check live `node quote` before spending credits.

- **TTS model**: `seedtts3` (~`2 credits` per call, a flat floor for both a short sentence and a ~140-character paragraph). Do **not** default to `minimax_speech_2.8_hd` on free accounts: despite `vipRequired: false` in the catalog, server `node quote` rejects it with `code 5006 VIP required`.
- **No native timestamps.** Timing comes from FFmpeg, not Whisper.
- **Default (cheapest, best prosody)**: generate the narration in **one pass** (~2 credits), slow it slightly (~`0.92x`) if rushed, and find pauses with `silencedetect`. Use tiered thresholds when reverb or breath floors hide pauses: `n=-35dB:d=0.15` → `n=-28dB:d=0.08` → `n=-22dB:d=0.06`. Cut at silence midpoints `(silence_start + silence_end) / 2`.
- **Free-account spoken watermark**: free `seedtts3` appends a ~1.3 s spoken `"音频由AI生成"` after a ~0.5–0.7 s pause. Inspect the final silence gap and trim at its midpoint with a fade-out.
- **PTS safety when slicing**: `-ss` **before** `-i`, and `asetpts=PTS-STARTPTS` **before** `afade` (10–20 ms micro-fades; §8 "PTS-safe audio slicing"). Then check every 10 s window of `narration_final.wav` with `volumedetect` so no act is muted by stale PTS.
- **Act-level split** (exact act padding or per-act retakes): split only by coarse acts (**3–5 calls**, ~6–10 credits) — never 10–20 sentence calls, because of the 2-credit floor. Measure each with `ffprobe` and stitch with 0.8–1.5 s silent gaps.
- **Voice casting samples**: one representative line per candidate voice, saved to `audio/lines/voice_{name}.mp3`.
- **Zero-credit fallback**: `edge-tts`, which also gives native `WordBoundary` timestamps.
- **Canvas first**: every node needs a selected canvas. Create one per video: `dreamina-canvas canvas create "<片名>" --use` (the name is positional; `--project-id` alone is rejected). `canvas current` shows the selection.
- **BGM**: `dreamina-canvas node create audio --mode music --model seed_music_1.0 --duration <s> --title "<…>" --prompt "<…>" --run --credit-ceiling 10 --wait --format json` (measured: 66 s = 6 credits). A little longer than the narration, explicitly no vocals or lyrics, prompt from `creative-direction.md` §2.6.
- **Download**: run `dreamina-canvas resource download <resourceId>` **inside the target folder** (the id is positional; it writes `dreamina-<id>.mp3` to the current directory), then rename to `audio/bgm.mp3`. The resource id is in `data.submission.resources[0].resourceId` of the run result.
- **How well seed_music follows a timed structure** (measured, 《沁园春·雪》): the overall rise to a peak at the requested time was followed; a requested near-silence and the drop were not (5 dB total dynamic range). Plan dips and stops as volume automation in Step 8, not in the music prompt.

### 9.1 Colab Qwen3-TTS (alternative narration, no Jimeng)

Uses story-studio's `scripts/colab_tts.py` (Python from `~/.local/share/story-studio/runtime.json`; `colab` CLI authorised by the user once with `! colab sessions`). Compute units are billed while the runtime is up, so: dry-run first, T4, one session, the script always stops it.

- **Poetry**: one sentence per line in the input file → one segment per line; `--paragraph-pause` sets the pause after each line. Stanza breaks and longer pauses are inserted locally afterwards.
- **Voice casting in one session**: `--audition Uncle_Fu,Dylan --audition-segments <all>` renders the whole text in every candidate voice at once; the pick needs no second session. Measured: 2 voices × 114-char poem = 0.04 compute units, ~6 min.
- **Timing without silencedetect**: the run log and `.voice.json` give `segment_seconds`; segment starts = lead-in + Σ previous segments + Σ pauses. No spoken watermark to trim.
- Recitation pace measured with `--instruct "用浑厚、开阔、从容的朗诵语气，气息沉稳，节奏舒展…"`: Uncle_Fu ~2.5 chars/s, Dylan ~2.9 chars/s.
- **Misread check** (Claude cannot hear): transcribe with Coli (`coli asr <file>`, story-studio runtime) and flag only differences in sound (a changed tone, a dropped character); homophones are recognition noise. Ask the user to listen at the flagged seconds.
