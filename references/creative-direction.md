# Creative Direction Reference

The thinking that happens before any prompt: what the piece says, how it says it, and in what form. Steps 2–6 of `SKILL.md` point here. Prompt templates and FFmpeg commands live in [prompts-and-ffmpeg.md](./prompts-and-ffmpeg.md). The story track's methods (core question and payoff, structures, hook mechanisms, claim-level fact table, per-shot period context) are adapted from the `story-studio` skill's history and biography modules.

The order matters: **track → premise → research → anchors → A/V script → style → look → shots.** Every later choice (a line of narration, a style, a shot) is judged by whether it serves the premise. When two options are both fine, pick the one closer to the premise.

---

## 1. `concept.md` (Step 2)

### 1.1 Choose the track first

Poetry and biography/history films start from different raw material and fail in different ways. Pick the track before anything else; record it as `track` in `concept.md`.

| | **Poetry track** (`poetry`: 古诗词、词、散文名篇) | **Story track** (`story`: 人物传记、历史故事、真实事件) |
|---|---|---|
| Raw material | A fixed text. Nothing to select; everything to interpret | A life or an event. Almost everything must be left out |
| The work | **Interpretation**: what the poem feels like, where it turns, what its images carry | **Selection and truth**: one question worth asking, the facts that answer it |
| Premise is | A reading of the mood or the turn | A core question the film raises and answers (promise → payoff) |
| Main research risk | Wrong text variant, misattribution, over-certain backstory ("写于某年某夜") | Invented dialogue, inner thoughts, numbers and scenes; timeline and identity errors |
| Narration | Short; mostly the poem itself; pictures carry the interpretation | Denser; narration carries facts and causality; pictures illustrate and must not run ahead |
| Structure | The poem's own 起承转合; the turn is the break | A story structure (T1–T6, §1.5) chosen to answer the question |
| Hook | An image and sound, often the poem's first line | A concrete piece of information that opens the question (K1–K7, §1.5) |
| Pictures | 意境: weather, light, objects, small distant figures; emotion via objects | Verified actions, places and objects in the right era and life stage; faces and acting |
| Typical style family | F1–F2 (ink, gouache, layered painting) | F2–F4 (narrative painting, cel, 3D) when figures act |

**Other films** (brand stories, course openers, topic explainers): use the common parts (premise, anchors, platform). If the film makes factual claims, keep the story track's fact table (§1.5.4).

### 1.2 Template

```markdown
# Concept: {Theme Title}

- **Track**: {poetry | story | other}

## Premise (立意)
- **One sentence**: {poetry: the reading of the mood/turn · story: the core question and the answer it pays off}
- **Angle / structure**: {poetry: angle from §1.4.4 · story: T1–T6 from §1.5.2} — why
- **Form**: {poetry: 原诗吟诵 + 白话解读 | 只吟诵 | 第一人称演绎 · story: 旁白叙事 | 第一人称（标明演绎）}
- **Not this film**: {1–2 tempting directions deliberately left out}

## Poetry track only
- **Verified text**: {text, edition/variant noted}
- **Author · circumstance**: {...} ({verified | 说法不一})
- **诗眼 & image system**: {the key word(s); each 意象 → what it carries; how they relate}
- **The turn (转)**: {which line, what changes: sight → sound, outside → inside, scene → self}
- **Disputed readings**: {A vs B → the reading this film commits to, and why}

## Story track only
- **Core question**: {one sentence; its premise checked as a claim}
- **Payoff**: {how the ending answers it, with which verified facts}
- **Hook mechanism**: {K1–K7} — {the opening line(s)}
- **Fact table**: `concept-facts.md` (§1.5.4) · **Timeline**: {in the same file}
- **Life stages on screen**: {person · stage · which shots}

## Period & visual context (§1.6)
- **Era · region · identities**: {...}
- **Visible features**: dress & headwear · hair · architecture · writing & money · transport & arms · lighting & crafts
- **Anachronisms to avoid**: {...}
- **Uncertain**: {kept at low detail}

## Five anchors
- **Emotion**: {the feeling the viewer leaves with}
- **Motif**: {one recurring image and its states: lit → guttering → cold}
- **Object**: {one object whose state carries feeling}
- **Break**: {the single turn where rhythm, sound or palette changes; which line}
- **Final image**: {the last frame, as a concrete picture}

## Arc
- **Emotional & pacing arc**: {起 … → 承 … → 转 … → 合 …}
- **Colour progression**: {e.g. cold slate blue → one warm amber accent grows → pale dawn}
- **Music curve**: {quiet → swell at the break → resolve}

## Platform
- **Purpose / platform**: {short-video feed | course opener | ...}
- **Hook (first 2 s)**: {the image and sound that open the film}
- **Ending**: {final image hold · title end card · course title reveal}
```

### 1.3 Premise (both tracks)

A theme is a topic; a premise is what the film says about it.

| Track | Theme (not enough) | Premise (usable) |
|---|---|---|
| poetry | 介绍《枫桥夜泊》 | 一个睡不着的异乡人，被半夜的一声钟找到了。 |
| poetry | 春天的古诗 | 春天是被听见的，不是被看见的。 |
| story | 苏轼生平 | 每到一个贬所，他先做的是什么？（答案由已核的诗文与记载兑现） |
| story | 张骞出使西域 | 被扣十年、手里还剩什么，让他还能继续往西走？ |

- One sentence a friend could repeat. If it needs "and", pick one half.
- The premise decides what to cut: a fact or an image that does not serve it stays out, even when true and beautiful.
- Show the premise, angle/structure and form to the user before writing the script. This is the cheapest point to change direction.

### 1.4 Poetry track: reading the poem

The text is fixed, so the creative work is the reading. A poetry film that illustrates each line literally (看图说话) has no premise.

1. **Verify the text.** Check variant characters and the accepted edition; never put an unverified line on screen or in the voice. Check the attribution: some famous lines are misattributed.
2. **Find the 诗眼 and the image system.** Which word carries the poem (a verb, a sound, a colour)? List the 意象 and what each carries in the tradition (月 → distance/homesickness, 钟声 → time, the sacred, waking). The image system, not the line order, gives the film its motifs.
3. **Find the turn.** Most short poems turn once: sight → sound, outside → inside, scene → self, now → memory. That turn is the film's break (music swell, palette change, the one camera move or the one figure motion).
4. **Pick the angle and form.**

   | Angle | Suits | Risk |
   |---|---|---|
   | Literal walk-through (one shot per line) | 4-line poems, teaching openers | Reads as illustration; needs a strong break |
   | One image carries all (a single motif changes state) | Short lyric poems, mood pieces | Needs a motif with real states |
   | The poet's point of view | Narrative and travel poems | A figure on screen: consistency cost |
   | Then and now (same place, two eras) | Place poems | Doubles the look development |
   | Image montage, no narration | Music-led pieces, openers ≤ 30 s | The premise must read without words |

   Forms (the scripts differ completely):
   - **原诗吟诵 + 白话解读**: the poem, then the reading. The reading adds what the images cannot show (context, the turn), never a word-by-word translation.
   - **只吟诵**: the poem alone, title and author on screen. Images carry all interpretation.
   - **第一人称演绎**: the poet's voice in modern speech with the original lines woven in. Label it as interpretation; it must not invent biography.
5. **Backstory with restraint, sized to the form.** With 只吟诵, only the text and attribution must be verified (they go on screen and in the voice); circumstances inform the reading but stay off screen. With a reading or 第一人称演绎, every circumstance that is spoken needs a source. Circumstances of composition are often disputed. State only what sources support; use 相传/一说 for traditions; leave a year or a night out rather than invent one. Where readings conflict (e.g. a word read as a place name), choose one and stay consistent.
6. **Pictures follow 意境, not plot.** Weather, light, objects and small or distant figures; emotion via an object's state. A person large in frame with a named emotion works against most poems.
7. **Named historical figures** (e.g. 秦皇汉武): show each through a relic, place or object with a verified link to that person (a tomb's stone carvings, an excavated object), not an invented portrait. Faces of real rulers invite both inaccuracy and refusals, and a relic in the poem's landscape carries the reading better. The author of a modern poem is likewise not depicted unless the user asks.

### 1.5 Story track: question, structure, truth

A life has too much material. The work is choosing one question worth asking, then telling only the verified facts that answer it.

#### 1.5.1 Core question and payoff

- The film opens a specific question and its ending answers it (promise → payoff). A topic ("苏轼的一生") is not a question.
- A usable question: can be said in one sentence; is carried by concrete events; can be answered at this length; is not a repeat of a recent film.
- **The question's premise is itself a claim.** "谁用竹竿杀了韩信" presupposes the bamboo pole. Check the premise in the fact table; if it fails, change the question.

#### 1.5.2 Structure (pick one that answers the question)

| Structure | Shape | Boundary |
|---|---|---|
| T1 Fate traced back | Unusual ending or situation → back to the relevant start → 2–3 key choices → back to the opening | Not the whole life; no invented deathbed lines |
| T2 Dilemma unpacked | A conflict → each side's position, resources, options → one decision changes things → consequences | No murder theories or mind-reading as the answer |
| T3 Comparison | A stated standard → each case's own fact and consequence → the comparison | A ranking is opinion; few people in a short film |
| T4 Contribution reassessed | Familiar label → how the contribution worked → who paid the cost → a bounded judgement | Later benefits do not cancel the cost at the time |
| T5 Object or mechanism | An everyday question → constraints → the solution → visible legacy | One system per short film |
| T6 Folk tale | A prop or custom poses a problem → tries → blocked → changes method → payoff | State the version and region first; do not splice versions |

#### 1.5.3 Hook mechanisms

The first line gives concrete information (who or what changed in an unusual way), then deepens the same question, then enters the path to the answer. "你知道吗" with no information is not a hook.

| Hook | Mechanism | Boundary |
|---|---|---|
| K1 Fate reversal | Put one person's before and after side by side | The ending does not prove an early intention |
| K2 Action or line on the spot | Open on a concrete act or a consequential sentence | Acts and quotes need sources; without a recorded line, use the act |
| K3 Familiar verdict revised | Call up the common view, then a different observation | The revision needs evidence |
| K4 Condition vs behaviour | Status or ability clashes with an odd choice | Folk material labelled as such |
| K5 List and reveal | A stated standard, familiar answers excluded | The standard is stated as opinion |
| K6 Present-day link | From the viewer's world to the historical question | No invented personal experience; no certain causal claims |
| K7 Knowledge gap | A familiar object hides an unexplained mechanism | Check the premise first |

On video, a hook is a line **and** a picture: the first frame shows the concrete thing the first line names. When the user asks for options, write 3 hooks from the same fact pool that change the entry, not the wording; wait for the pick before writing the full script.

#### 1.5.4 Fact table → `concept-facts.md`

Build it before writing; check the final script against it.

```markdown
| ID | Claim as used | Source & locator | Excerpt or faithful summary | Source tier | Status | Scope & doubts | Wording in the script |
|---|---|---|---|---|---|---|---|
| F01 | {…} | {book, chapter, edition / URL + access date} | {quote or "summary:"} | {primary record / commentary variant / novel / folklore / modern research / author's reading} | {已核对出处 / 存在分歧 / 未核实 / 与证据不符} | {what it does and does not support} | {exact phrasing} |
```

- Start with the 3–8 claims that decide the hook, the turns and the conclusion; add more as needed. Add a timeline (time · the person's identity at that time · event · source).
- Read the passage itself, not a search snippet or a book title. Many web pages repeating one story are one source.
- **Never invent**: direct quotes, private conversations, deathbed words, inner thoughts, tears and expressions, precise numbers, dates or ages beyond what the source supports. "Maybe" does not license an unrecorded scene.
- **Source tiers set the wording**: a primary record → narrate it ("《史记》记载…" where disputed); a commentary variant → say whose; a novel → "小说里"; folklore → name the version; the film's own reading → "从这些行动看".
- **Reenactment pictures are not facts.** A frame may stage a recorded event; it must not add a new event, object or gesture that the narration then treats as true. Staged scenes of unrecorded moments stay generic (a figure at a desk at night), never specific claims (a letter with readable words).
- **Real people with photographs** (modern figures): match each shot's life stage to dated photographs for face, hair and dress; a dated photo of stage costume or formal wear does not set everyday clothing.
- **Delivery check**: re-read the final script, title, hook and cover text against the table. An unsupported key claim is rewritten or cut before Step 3 locks the audio.

#### 1.5.5 Life stages

The same person at 25 and at 60 is two looks. List life stages per shot (from the timeline); Step 5 makes one reference per stage. Prompts carry the stage through visible traits (hair colour and density, beard, posture, clothing), never age words (gflow ground rules).

### 1.6 Period and visual context (both tracks)

Image models default to a generic "ancient China" that mixes dynasties, and to Japanese looks for many East Asian prompts. The style controls how a picture is painted; the era, region, identity and occasion control what is in it.

- **Decide per shot, not per film.** A flashback, a quoted earlier poet or a comparison has its own era. A Ming official quoting Tang Taizong is still in a Ming room.
- **Write visible features**, only for what is in frame:

  | Dimension | Write down |
  |---|---|
  | Identity | Social role, official/civilian/military, ethnicity and local custom |
  | Dress & headwear | Collar, sleeves, length, layers, belt, headwear; court vs everyday vs armour |
  | Hair & beard | The group's practice at the time (no Qing queue outside the Qing) |
  | Architecture & interiors | Roofs, windows, seating height, furnishings (no late-imperial carved windows and tall chairs everywhere) |
  | Writing & money | Bamboo slips, silk, paper scrolls or stitched books; brush, coins, silver |
  | Transport & arms | Boats, carts, saddles, armour and weapons of that period and region |
  | Lighting & crafts | Oil lamps vs candles vs lanterns, ceramics, textiles, motifs |

- Write each as an English phrase ready to become a continuity token (§4.3): e.g. Tang official `round-collared robe (yuanlingpao) with a futou black gauze headwrap`; Song scholar `cross-collared beizi jacket over a long robe, a soft scholar's cap`.
- A famous building's present-day look is often a later rebuild; keep it as a roofline or out of frame.
- Uncertain? Reduce detail rather than invent it, and list it as uncertain. Search the web for facts Claude is not sure of (museum collections, archaeology, specialist research).
- Check twice: the prompt before generation, and the actual image after (Step 6 audit).

### 1.7 Platform: hook and ending

- **Short-video feeds (9:16)**: the first 2 s decide retention. Open on the strongest image with sound already present, never on black, a logo or a slow establishing wide. The first line or a single striking sound starts within ~1 s. The break lands before the midpoint of a ≤ 60 s piece. Poetry: the hook is often the first line over its strongest image. Story: the hook line names something concrete that the first frame shows.
- **Course or programme openers**: the ending is a title reveal; plan the final image with empty space for the title (Step 8 cover and end card).
- **Long-form (16:9, > 90 s)**: an establishing wide is fine as an opening; the hook can be a question in the first line.

---

## 2. A/V script (Step 3) → `script-and-audio.md`

### 2.1 Two-column script (both tracks)

Write narration and picture side by side, one row per line or beat. The picture column is rough (one phrase); Step 6 turns it into shot cards.

```markdown
| # | Act | Narration (exact text) | Chars | Picture (rough) | Picture anchor | Sound |
|---|---|---|---|---|---|---|
| 01 | 起 | 月落乌啼霜满天。 | 7 | moon sinking behind bare branches, a crow lifts off | 月落乌啼 | one crow call, cold wind |
| 02 | 起 | （停 1.5 s） | — | frost forming on a boat's bamboo canopy, macro | — | silence, faint water |
```

- **Shootability check**: every row needs a concrete picture. A line with no picture ("他的一生充满了矛盾") is rewritten into something showable or moves to a row whose picture already carries it.
- **Division of labour**: the picture shows *what*; the narration says *why* or *what it means*. Never narrate what the frame already shows.
- **Picture anchor**: the phrase of narration from which the picture is valid. A picture never shows an event before the narration reaches it (story track especially: no death, verdict or reveal on screen while the voice is still on the setup).
- **Breathing rows**: give each act at least one picture-only beat of 1–2 s. The break usually gets a longer silence.

### 2.2 Poetry script

- The poem's lines are fixed rows. With 原诗吟诵 + 白话解读, the reading is 1–3 short rows after the poem (or after the turn), and adds context or the turn, never a translation.
- Each line usually gets one or two shots; the turn line gets the longest hold. Leave silence after the last line before any reading.
- On-screen text: title and author only (Step 8); the poem itself as subtitles.

### 2.3 Story script

- Build from the fact table: hook (§1.5.3) → the structure's steps (§1.5.2) → payoff that answers the opening question. Each step is a concrete act with its condition and consequence; make abstractions concrete ("权力转移" → who could appoint, command, decide).
- Information load by length (Chinese narration at ~4 characters per second):

  | Narration | Fits |
  |---|---|
  | ≤ 30 s (~120 chars) | One question, one act and its consequence |
  | 30–60 s (~120–240 chars) | One event, two steps of cause and effect |
  | 60–150 s (~240–600 chars) | One question, 2–3 pieces of evidence, one disputed point at most |
  | 150–300 s | 3–4 turning points, or a comparison of 2–3 people |

- Short rhetorical questions only where they open a real gap; never several unanswered in a row. No 催赞, no "下期见" unless the user wants them.
- Before locking: re-check every factual sentence, the title and the hook against `concept-facts.md` (§1.5.4).

### 2.4 Length budget (both tracks)

- Chinese TTS reads about **4–5 characters per second** at a calm narrating pace. **Recitation of classical verse is slower: ~2.5–3.5 characters per second**, plus a 0.5–1 s pause per line and 1.5–3 s at the stanza break (上下阕). Measure the real rate after the first TTS pass and correct.
- Character budget ≈ (target duration − outro − total pauses) × 4. A 60 s piece with a 5 s outro and ~8 s of pauses holds about 190 characters.
- Over budget: cut material that does not serve the premise, not the pauses. Under budget (story track): add verified information or shorten the target; never pad with invented scenes.

### 2.5 Voice casting

- Pick 2–3 candidate voices whose timbre fits the premise (poetry: calm, low, unhurried recitation; story: clear and conversational, warmer for personal stories).
- Generate the same representative line with each (~2 credits each; mechanics in `prompts-and-ffmpeg.md` §9) and let the user choose by ear. Claude cannot hear audio; describe the candidates by their settings only.
- Record the chosen voice and its parameters in `script-and-audio.md`, then generate the full narration.

### 2.6 Music direction

Derive the BGM prompt from the concept's arc and music curve, not from the theme name alone:

```text
Pure instrumental, no vocals, no lyrics. {Instrumentation: 2–3 instruments, e.g. solo guqin with a low xiao and sparse frame-drum}. {Tempo: e.g. slow, around 60 BPM, free rhythm}. {Mood: e.g. cold and restrained}. Structure over {N} seconds: {quiet opening} → {builds gently} → {swells around {t} s} → {resolves softly and fades}.
```

- Poetry: sparse, one lead instrument, the swell at the turn. Story: a steadier pulse under dense narration, ducked hard (Step 8); the swell at the payoff.
- After generation, measure the loudness curve (`prompts-and-ffmpeg.md` §8, "BGM loudness curve") and note where the music swells.
- Align the swell with the break: trim the BGM start or delay it so the swell lands on the break's timestamp. Record the offset in `script-and-audio.md`; Step 8 applies it.
- If no offset fits (the swell is too early or missing), regenerate once with a more explicit structure line.
- Music models follow a timed structure only loosely (a rise to a peak, yes; a requested stop or drop, often not). Make stops, dips and silences with volume automation in Step 8 (e.g. duck the BGM under 俱往矣, bring it back for the last line).

---

## 3. Style selection (Step 4)

### 3.1 Judge candidates on four criteria, not on beauty alone

| Criterion | Question |
|---|---|
| **Premise fit** | What property of this medium serves the premise? (xieyi's open paper ↔ emptiness; woodblock's hard black ↔ conflict; pastel's soft edges ↔ memory) |
| **Motion need vs budget** | How much must the film move (walking, gestures, faces)? Does the style's motion family (`prompts-and-ffmpeg.md` §4.3a) allow it? Poetry usually fits F1–F2; a story with acting figures in an F1 style will boil or freeze. |
| **Consistency risk** | How many recurring figures and life stages, how large in frame? Detailed faces in flat styles drift more. |
| **Platform readability** | Does it read at phone size? Fine linework and low contrast get lost in a 9:16 feed. |

Story track: the style decides how pictures look, not the era; a stylised look still needs period-correct dress and objects (§1.6). Write one line per criterion for every candidate in `styles/style-comparison.md`. Recommend one, with the reason.

### 3.2 Motion test (before locking)

A still that looks right can boil, melt or turn photographic once it moves. Before locking, animate the top 1–2 candidates:

- Use each finalist's candidate image (the same iconic moment) as an i2v start frame, with the `prompts-and-ffmpeg.md` §4.3 template and that style's motion family. Give it the hardest motion the film needs (poetry: water, mist, a sleeve; story: a gesture, a turn of the head, a few steps).
- It spends video credits: show the user the cost (1–2 clips) and get approval through the Step 7 credit gate rules.
- Check each test clip with the Step 7 clip check (one-frame-per-second strip). Record per style: what held, what boiled, at what second.
- Skip the motion test when the style is already locked from an earlier video, or when both finalists are F4/F5 and the user declines.

---

## 4. Look development (Step 5) → `refs/`

Text alone does not keep a person, a boat or a riverbank the same across 10–15 shots. Before the storyboard, make one reference image for each recurring element, in the locked style.

### 4.1 Characters

1. **Portrait**: head and shoulders, three-quarter view, neutral expression, plain unmarked background, even light. **Full body**: standing, front view, arms relaxed, the whole costume visible, same background.
2. Prompt (`prompts-and-ffmpeg.md` §4.1 structure): `Character reference of {TOKEN}: {portrait | full body} …, on plain unmarked paper, even soft light.` + style block + lettering line. Aspect: `3:4` or the project aspect; `count: 3`, pick the one that matches the period context best.
3. **Life stages** (story track): one portrait + full body per stage that appears on screen, sharing face traits and changing hair, beard, posture and dress as the timeline says. Name them `{NAME}_S1`, `{NAME}_S2`. Modern figures: check each stage against dated photographs.
4. **Register it as a Flow character** (optional, recommended for a figure in 4+ shots): `gflow_character_create(project, name, image=<abs portrait path>, body_image=<abs full-body path>)`, one character per life stage. From local images it spends no credits and no image quota; it drives Flow's character editor in a browser, so tell the user. Record the returned `entity_id` and name in `brief.md`.
5. Later frames pass the character as `reference_entities=[id]` + `reference_entity_names=[name]` (or `@Name` in the prompt). One saved character alone is a measured direct shape; character plus style image is unmeasured here — record which browser it opened. Character references in video need `mode: "r2v"`; ordinary i2v takes the start frame only.

Without registration, pass the full-body image via `reference_images` with the §4.2 role line. Poetry films with only small or distant figures usually skip registration.

### 4.2 Props and locations

- **Key prop** (the anchor object, a boat, a lantern): one clean reference on a plain background.
- **Location master**: for each location with 2+ shots, one establishing wide that fixes the geography (where the river runs, which side the bridge is on, where the light comes from). Later shots in that place pass it as a reference with the role "same place and light direction; new camera angle and scale".

### 4.3 Continuity tokens (bilingual)

Write each token once in `brief.md`, in **both** languages, from the period context (§1.6). Paste the version that matches the prompt's language (Chinese style blocks → Chinese prompt; video prompts always English).

```text
TRAVELLER
  EN: a lean traveller with a futou black gauze headwrap, wearing a faded indigo round-collared robe (yuanlingpao) with a plain leather belt
  ZH: 身形清瘦的旅人，头戴黑色纱质幞头，身穿褪色靛蓝圆领袍，系素色革带
```

Keep the role noun, not an age word (gflow ground rules). Life stages get their own tokens (`SU_S1`, `SU_S2`).

---

## 5. Review gates (Step 6)

Three looks at the film before any video credit is spent:

1. **Shot list review** (table only, before frames): does every row serve the premise? Is the hook in the first row? Does the break land where the concept says? Does the motif appear at open, turn and close? Story track: does the ending pay off the opening question; does any picture run ahead of its narration anchor; does any picture stage something the fact table does not support?
2. **Contact sheet** (all approved frames in order, one image, `prompts-and-ffmpeg.md` §8): scale ladder within scenes, colour progression across acts, screen direction and eyelines across cuts, the motif's changing states, two identical shots back to back, period consistency (dress, hair, buildings) and life stages in the right shots.
3. **Animatic** (approved stills on the narration and BGM timeline, each held for its on-screen time; §8): pacing, whether pauses breathe, whether the break and the music swell coincide, whether the ending holds long enough. It costs nothing; show it to the user and fix pacing here, not after the clips.

---

## 6. Worked examples

### 6.1 Poetry: 《枫桥夜泊》, 9:16, ~45 s

**Premise**: 一个睡不着的异乡人，被半夜的一声钟找到了。
**Angle**: one image carries all — the fishing light (渔火) changes state; the bell is the break.
**Form**: 原诗吟诵 + 一句白话收束.
**Not this film**: a tour of Hanshan Temple; a biography of Zhang Ji.

**Reading**
- Text: 月落乌啼霜满天，江枫渔火对愁眠。姑苏城外寒山寺，夜半钟声到客船。 — 张继，唐.
- 诗眼 & images: 愁眠 (sleeplessness) is the state; 月落、乌啼、霜 build cold and dark by sight and sound; 渔火 is the only warmth; 钟声 arrives from outside.
- The turn: lines 1–2 are what the traveller sees and feels; lines 3–4 bring a sound from far away → the break is sound, not sight.
- Circumstance: traditionally linked to travel in the south after the An Lushan rebellion; dates disputed → narration does not state a year.
- Disputed readings: 江枫 as "river maples" vs two bridges (江村桥、枫桥); 愁眠 / 乌啼 read by some as place names → the film follows the common reading.

**Period context**: Tang traveller in a round-collared robe and futou headwrap; a small passenger boat with a curved bamboo-mat canopy (**not** the black-canopied Shaoxing wupeng boat); oil lamp or a fisherman's fire basket; the temple only as a dark roofline and a bell sound (its present buildings are much later rebuilds).

**Anchors**: emotion: loneliness that is answered · motif: 渔火 (far and cold → flickering beside the boat → steady after the bell) · object: the traveller's unopened bedroll · break: the bell (first warm sound; palette warms) · final image: wide river at night, the boat small, one steady light, the bell's echo fading.

**A/V script (excerpt)**

| # | Act | Narration | Picture | Anchor | Sound |
|---|---|---|---|---|---|
| 01 | 起 | 月落乌啼霜满天。 | moon sinks behind bare maple branches, a crow lifts off | 月落 | one crow call, cold wind |
| 02 | 承 | 江枫渔火对愁眠。 | across dark water, distant fishing lights; in the boat the traveller lies awake, back to camera | 渔火 | water lapping |
| 03 | 承 | （停 1.5 s） | macro: frost on the bamboo canopy | — | silence |
| 04 | 转 | 姑苏城外寒山寺，夜半钟声到客船。 | far roofline in mist → the bell reaches the boat; he turns his head toward it | 钟声 | one deep bell, long decay |
| 05 | 合 | 原来最远的那声钟，是为醒着的人敲的。 | wide: the boat small on the river, one steady light | — | bell decay, BGM resolves |

**Style choice**: xieyi ink (F1) fits the emptiness but cannot carry the head turn in row 04; Oriental poetic illustration (B12, F2) holds one slow figure motion → recommend B12, motion-test row 04.

### 6.2 Story: 苏轼与贬所的饭桌, 9:16, ~60 s (method skeleton)

This shows the method, not verified content: every claim below starts as `未核实` and must be read in its source before the script is written.

**Core question**: 每到一个贬所，他先做的是什么？ **Payoff**: three places, three foods, each tied to a text he wrote there; the answer is what the film says about how he lived, phrased as the film's reading.
**Structure**: T3 Comparison (one standard: what he wrote about food in each place). **Hook**: K4 condition vs behaviour — a demoted official writing a recipe.
**Question premise to check**: how many demotions and which places count (Huangzhou, Huizhou, Danzhou is the common list); the film says "三个贬所" only if the table supports it.

**Fact table (excerpt, before checking)**

| ID | Claim as used | Source to read | Tier | Status |
|---|---|---|---|---|
| F01 | 在黄州写下关于煮猪肉的文字 | 《猪肉颂》, in a collected-works edition | primary (author's own text) | 未核实 |
| F02 | 在惠州写下“日啖荔枝三百颗” | 《惠州一绝》 / 《食荔枝》 text and title variant | primary | 未核实 |
| F03 | 在儋州与生蚝有关的记述 | locate the actual text before use | primary? | 未核实 — cut if not found |
| F04 | Dates of each relocation | a chronology (年谱) from specialist research | modern research | 未核实 |

**Life stages**: SU_S1 (Huangzhou), SU_S2 (Huizhou/Danzhou), described by hair, beard and posture, no age words. **Period context**: Northern Song scholar-official in exile: plain cross-collared robe, soft cap, simple kitchens; no Ming-Qing interiors.
**Pictures**: hands cooking, the food, a page of writing seen from the side with no readable text (text-carrying objects invent text); his face only in the shots that need it.
