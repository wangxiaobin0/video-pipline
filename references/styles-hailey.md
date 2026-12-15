# Style Library — Hailey's 32 Styles

Style prompts copied verbatim from Hailey (@HaileyAILabs): [Vol. 01, 13 styles](https://x.com/HaileyAILabs/status/2131305004455846239) (2026-12-11) and [Vol. 02, 19 styles](https://x.com/HaileyAILabs/status/2132289200863199469) (2026-12-14). Gallery with sample images: [FRAME ATLAS](https://lhlgithub.github.io/frame-atlas/). The `Best for` and `Motion hint` lines are this skill's additions; the prompts are the author's.

**Using a block in this pipeline** (see `prompts-and-ffmpeg.md` §4.1 and §7.0):
- Paste the block verbatim as the style block of a §4.1 image prompt, written in Chinese, and append the Chinese lettering line: `画面中不出现任何文字：无题字、无书法、无印章、无落款、无水印，纸面与天空留白处保持空白。`
- Run every new style through Step 4 (four criteria + motion test) against the same moment before locking it. None is tested in this pipeline yet.
- **⚠ Film words**: remove the phrases listed under a style's `Strip` line before use (gflow measured `35mm`, film-texture and `cinematic` wording drawing sprocket borders or letterbox bars).
- **⚠ Age words**: many avoid lists contain `幼态`, `儿童`, `婴儿`. gflow measured age words in a prompt with a person causing refusals; if Flow refuses a prompt, delete these words first.
- Each style has a **motion family** (F1–F5, `prompts-and-ffmpeg.md` §4.3a) that sets its motion budget, camera and style-hold sentence for image-to-video. Vol. 01 styles also carry the author's own i2v suggestion; Vol. 02 published none.

## Index

| # | Style | Vol | Family | Best for |
|---|---|---|---|---|
| A01 | 现代艺术水粉插画风 Modern Gouache Art Illustration | 01 | F2 | 现代题材、品牌片、轻松叙事 |
| A02 | 手工织物布偶定格动画风 Felt Puppet Stop-motion | 01 | F4 | 童话、温情故事、寓言 |
| A03 | 手工雕塑黏土定格动画风 Clay Stop-motion | 01 | F4 | 荒诞幽默、寓言、人物喜剧 |
| A04 | 超现实自然主义电影摄影风 Surreal Naturalist Photography | 01 | F5 | 奇观、巨物、自然奇幻 |
| A05 | 有机生物发光奇幻电影风 Organic Bioluminescent Fantasy | 01 | F5 | 自然奇幻、夜景、微观生态 |
| A06 | 先锋图形艺术动画风 Avant-garde Graphic Animation | 01 | F2 | 情绪张力、现代寓言、片头 |
| A07 | 梦幻繁花艺术插画风 Dreamy Floral Illustration | 01 | F1 | 浪漫、春日、花卉主题 |
| A08 | 暗夜荧光森林手绘幻想风 Night-glow Forest Fantasy | 01 | F2 | 夜景奇幻、梦境、神秘氛围 |
| A09 | 复古欧洲雕塑感手绘动画风 Retro European Sculptural Animation | 01 | F2 | 民间故事、肖像式叙事 |
| A10 | 东方清透三维艺术动画风 Eastern Clear 3D Animation | 01 | F4 | 东方群像、仙侠、典籍人物 |
| A11 | 手工剪纸拼贴动画风 Paper-cut Collage Animation | 01 | F2 | 童话、寓言、轻快叙事 |
| A12 | 欧洲民间雕塑绘画风 European Folk Sculptural Painting | 01 | F2 | 民间传说、神秘诗意叙事 |
| A13 | 复古手绘赛璐璐动画风 Retro Hand-drawn Cel Animation | 01 | F3 | 生活喜剧、室内叙事 |
| B01 | 孔版撞色动画 Risograph Color Animation | 02 | F2 | 潮流短片、音乐、片头 |
| B02 | 欧式手绘电影 European Hand-drawn Animation | 02 | F3 | 生活叙事、人物传记 |
| B03 | 东方几何史诗 Oriental Geometric Epic | 02 | F2 | 边塞诗、豪放词、历史大场面 |
| B04 | 都市浪漫 3D Stylized Urban Romance | 02 | F4 | 都市爱情、现代人物 |
| B05 | 哥特瓷偶动画 Gothic Porcelain Animation | 02 | F4 | 哥特童话、忧郁叙事 |
| B06 | 超现实艺术拼贴 Surreal Editorial Collage | 02 | F2 | 艺术片头、观念表达 |
| B07 | 金箔岩彩装饰画 Mineral Pigment & Gold Leaf | 02 | F1 | 咏物花鸟、宫廷、片头片尾 |
| B08 | 情绪潮玩 3D Designer Art Toy Animation | 02 | F4 | 潮流、角色 IP、轻喜剧 |
| B09 | 凯尔特神话动画 Celtic Mythology Animation | 02 | F2 | 西方神话、民间传说 |
| B10 | 复古几何水粉 Retro Geometric Gouache | 02 | F2 | 复古海报感叙事、时装 |
| B11 | 微缩雕塑偶电影 Miniature Puppet Cinema | 02 | F4 | 精致童话、微缩世界 |
| B12 | 东方雅致手绘 Oriental Poetic Illustration | 02 | F2 | 古诗词生活场景、田园、文人雅事 |
| B13 | 波斯细密画动画 Persian Miniature Animation | 02 | F1 | 中东/丝路题材、装饰叙事 |
| B14 | 东方复古赛璐璐 Oriental Cel Animation | 02 | F3 | 传记、民间故事、人物表演 |
| B15 | 东方青蓝工笔幻想 Oriental Blue-toned Fantasy | 02 | F1 | 婉约词、神话仙境、离别相思 |
| B16 | 逆光绘本奇幻 Backlit Fantasy Storybook | 02 | F2 | 自然童话、巨物奇幻 |
| B17 | 高彩植物童话水粉 Botanical Gouache Fantasy | 02 | F2 | 春夏童话、明快叙事 |
| B18 | 欧美复古赛璐璐 Vintage Western Cel Animation | 02 | F3 | 复古时装、怀旧叙事 |
| B19 | 高精材质童话 3D High-detail Stylized Fantasy 3D | 02 | F4 | 高品质童话、角色动画 |

---

## Vol. 01

### A01 现代艺术水粉插画风 Modern Gouache Art Illustration
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 发丝、衣摆、伞面和落叶随风摆动，保持二维手绘质感。
- **Motion hint**: low–moderate; flat colour shapes, slow camera.
```text
现代欧洲独立艺术插画，平面设计感强烈的手绘水粉与彩色铅笔混合媒介，鲜明纯净的色彩，大胆而克制的互补色搭配，大面积几何化色块，不规则的手工绘画边缘，轻微干笔纹理与细密铅笔排线。人物五官夸张但非幼态，纤细四肢与宽松大廓形服装形成比例反差。自然白背景，非对称平衡构图，强调剪影、形状节奏与负空间。弱化立体光影。禁止泛黄滤镜、灰雾色、厚重纸纹、普通儿童绘本、日漫脸、Q版、光滑矢量与塑料3D。
```

### A02 手工织物布偶定格动画风 Felt Puppet Stop-motion
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 轻微定格顿帧，云朵轻颤、女孩侧目，保持纤维稳定。
- **Motion hint**: high (stop-motion); figure motion and slow camera moves hold well.
```text
高品质欧洲独立手工布偶定格动画电影，融合羊毛针毡雕塑、手工缝制布艺、微型服装设计与微缩摄影。角色拥有标志性发型或头饰、立体眼球、雕塑式五官、自然红晕和略微不对称的面部结构。强调蓬松羊毛、柔软毛毡、粗织棉麻、手工缝线与哑光质感的反差。鲜明主色与少量对比色，柔和自然侧光，真实接触阴影，适度浅景深。禁止光滑塑料、商业3D、机械绒毛与泛黄滤镜。
```

### A03 手工雕塑黏土定格动画风 Clay Stop-motion
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 煎蛋跳跑，厨师夸张追赶，保留手工定格节奏。
- **Motion hint**: high (stop-motion); expressive figure motion.
```text
欧洲独立艺术黏土定格动画电影，融合手工黏土雕塑、纸塑、手绘五官与真实微缩布景。夸张但非幼态的头身比，纤细脖颈，不对称圆眼、粗眉、雕塑式鼻子及简洁嘴型。雕刻发束，哑光黏土、轻微手捏痕迹与自然红晕。鲜明纯净色块与冷暖撞色，真实接触阴影，适度浅景深。突出人物表情和动作，荒诞幽默。禁止光滑塑料、商业3D、网红脸和通用萌系。
```

### A04 超现实自然主义电影摄影风 Surreal Naturalist Photography
- **Motion family**: F5 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 狐狸缓慢呼吸，发丝和草叶随风轻动，镜头轻微平移，保持胶片质感与尺度关系。
- **Motion hint**: high (photoreal); natural motion and camera moves.
- **Strip**: `轻微胶片质感，35mm电影镜头，`
```text
超现实自然主义电影摄影，以真实皮肤、动物毛发、织物、环境光和物理空间表现不可能的奇幻事物。利用人与巨型生物的尺度反差创造奇观，不依赖魔法光效。人物自然松弛，明亮户外日光、柔和侧光、轻微胶片质感，35mm电影镜头，平视近景，巨型主体局部出框。禁止商业CG、游戏渲染、塑料皮肤、网红滤镜、过度HDR及机械毛发。
```

### A05 有机生物发光奇幻电影风 Organic Bioluminescent Fantasy
- **Motion family**: F5 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 鹿缓慢低头，叶片状羽毛微微舒展，女孩手指轻动，瀑布与溪水持续流动，保持透明组织的暖金色透光和冷青森林色调。
- **Motion hint**: moderate; glowing particles and slow drift; macro push-in.
- **Strip**: `电影级`, `微距电影摄影` → use `微距摄影`
```text
电影级有机生物幻想美学，融合真实自然生态、幻想生物设计与微距电影摄影。生物拥有可信的有机结构，柔软羽毛、半透明花瓣、植物纤维与细密绒毛；微小生物光自然分布在组织内部，透过材质并照亮附近环境。深青绿色背景、珍珠白与琥珀金主体、局部珊瑚橙，湿润苔藓、水面反射与克制景深。禁止廉价霓虹、机械翅膀、塑料材质、过曝粒子和游戏技能特效。
```

### A06 先锋图形艺术动画风 Avant-garde Graphic Animation
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 鸟翼与眼睛少量动作，旅人衣摆摆动，以分层视差保持剪影。
- **Motion hint**: moderate; graphic shapes, simple moves.
```text
先锋欧美独立二维动画，强调大胆几何剪影、极端身体比例、弧形轮廓和鲜明平面构成。深靛蓝、午夜黑、珊瑚红、橙黄高对比配色，大面积色块结合局部蓝紫渐变，保留局部干笔刷痕和粗细有别的绘画纹理，以形状、疏密、纵横节奏与负空间制造戏剧性。夸张透视、富有情绪的眼睛。禁止写实3D、普通矢量、儿童卡通、复杂毛发和无意义装饰。
```

### A07 梦幻繁花艺术插画风 Dreamy Floral Illustration
- **Motion family**: F1 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 鹿轻轻蹭向脸颊，女性自然眨眼、手指微动，金发与蓝丝带轻摆，花瓣和枝叶轻摇。保持五官、柔润肌肤、服饰纹样及二维笔触，避免变脸和3D化。
- **Motion hint**: low; dense decoration boils, keep to petals and hair drifting.
```text
现代浪漫主义梦幻植物插画，融合装饰性植物艺术、超现实童话与细腻水粉、彩色铅笔般的手绘表现。人物比例优雅修长，清透眼睛、细长脖颈、纤细手指、珊瑚红唇。肌肤柔润如瓷，象牙白与蜜桃粉细腻渐变，脸颊和鼻尖自然红晕，少量雀斑；不呈现摄影式毛孔或塑料高光。波浪头发以流动轮廓与细密方向性笔触表现，服饰具有复古碎花纹样。幻想动物保持自然轮廓，将植物形态融入身体或角冠。巨型花朵、宽叶、纤细枝条与人物动物紧密交叠，形成满版装饰构图；以纯净晴空蓝、翡翠绿、象牙白、蜜桃粉、珊瑚红建立鲜明而柔和的配色。平滑肌肤与细密花瓣、毛发形成材质反差，弱化真实透视和硬阴影。禁止真人摄影、日漫脸、幼态造型、塑料3D、厚重油画颗粒、金色描边、泛黄滤镜及廉价光效。
```

### A08 暗夜荧光森林手绘幻想风 Night-glow Forest Fantasy
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 极光缓慢流动，溪水泛起细小涟漪，植物轻摇，白鹿微微转头；保持二维笔触及冷色夜景。
- **Motion hint**: moderate; aurora bands and light specks drift; slow lateral truck.
- **Strip**: `二维手绘动画电影背景` → `二维手绘动画背景`
```text
暗夜荧光森林幻想艺术，精品独立二维手绘动画电影背景，融合数字水粉、表现性绘画与梦境生态艺术。以深靛蓝、午夜蓝、电光青、冷紫色与孔雀绿为主，保持深色夜间基调。远处森林间出现如极光般流动的青绿色光带，与近处深黑树木剪影形成反差。幻想植物具有大胆的形态设计，修长叶片、不规则卷曲枝条、蓝紫色巨大花朵与半透明蕨类，少量粉紫和冷绿光点点缀。巨大树干与垂落植物建立前景框架，中景设置清晰动物剪影，远景为层层幽蓝森林和梦幻极光。角色比例较小，以环境为视觉主体。细腻手绘纹理、平面化色块、丰富空间纵深，神秘空灵。禁止日间森林、黄色阳光、普通日系治愈动画、人物大特写、写实3D、塑料植被、商业游戏CG与过量粒子。
```

### A09 复古欧洲雕塑感手绘动画风 Retro European Sculptural Animation
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 男子轻微眨眼，雪鸮缓慢呼吸、羽毛微动，浆果枝叶轻摇。固定正面肖像构图，保持人物五官、纹样及哑光绘画笔触。
- **Motion hint**: low; portrait-like frames, subtle motion only.
```text
复古欧洲独立艺术动画，融合民间人物绘画、几何化雕塑造型与细腻蛋彩、水粉般的手绘质感。人物采用艺术化比例、大面积概括性发型、半睁杏仁眼、红润鼻尖与脸颊、细小雀斑及克制疏离神情。面部柔和晕染，弱化真实毛孔；服装采用大胆体块、手绘几何纹样及有方向性的纤维笔触。动物轮廓概括而毛发或羽毛细密。大面积低饱和单色背景，正面半身肖像，人物与动物轮廓紧密交叠，强调平滑面部与细密织物、羽毛的材质反差。橄榄绿、墨黑、象牙白和深朱红构成古典而克制的色彩关系。禁止真人摄影、传统写实油画、甜美日漫、塑料3D、厚重油彩和剪纸。
```

### A10 东方清透三维艺术动画风 Eastern Clear 3D Animation
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 六位角色缓步向前，衣袖与薄纱自然摆动，固定正面平视镜头，保持五官、服饰和人数一致。
- **Motion hint**: high (3D); silk and gauze motion, slow camera moves.
```text
东方清透风格化三维艺术动画，融合中国古典雕塑、东方水墨意境及极简服装设计。修长非写实头身比例、简洁立体五官、哑光肌肤、平视正脸与克制神态。交领、宽袖、长袍、披肩构成明确的几何剪影，利用大面积色块、柔软丝绸、半透明薄纱和自然垂坠区分角色。高明度低饱和的月白、雾蓝、青绿与淡朱砂、灰紫配色。极简浅灰蓝背景，柔和漫射光，轻微地面反射，全身群像正面构图。禁止真人摄影、网游式复杂铠甲、幼态比例、浓妆、塑料皮肤及夸张魔法特效。
```

### A11 手工剪纸拼贴动画风 Paper-cut Collage Animation
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 小鸟以纸偶定格节奏扇动翅膀飞向右上方，女孩伸手，发丝与衣摆轻摆，秋叶飘落。前中远景轻微视差，禁止纸张材质变成3D。
- **Motion hint**: moderate; paper layers slide (parallax); lateral truck works well.
```text
复古欧洲独立手工剪纸动画，融合二维纸偶、彩色纸张拼贴、手工撕纸与微距实物摄影。人物采用几何化发型、纤细四肢、不规则服装轮廓和简洁富有表现力的五官。所有人物、植物、建筑和道具均呈真实彩纸裁切质感，保留天然纸纤维、手工裁切边缘及局部撕纸痕迹。深海蓝、朱红、向日葵黄、墨绿与自然纸白构成鲜明色彩体系。不同厚度纸片叠加形成前中远景与轻微接触阴影，保持二维平面艺术语言。禁止传统红色镂空窗花、普通矢量插画、塑料3D、过度泛黄和装饰边框。
```

### A12 欧洲民间雕塑绘画风 European Folk Sculptural Painting
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 旅人缓慢前行，斗篷轻摆，灯笼微微晃动，水中倒影荡漾；保持几何化体块、织物纹样和手绘质感，不转成纸雕或3D。
- **Motion hint**: low; cloaks and branches, slow push-in.
- **Strip**: `欧洲独立艺术动画电影的` → `欧洲独立艺术动画的`
```text
欧洲民间艺术与当代独立手绘动画美学融合，采用哑光蛋彩、水粉与细腻油彩混合绘画质感，具有雕塑式人物造型与诗意超现实主义艺术气息。人物采用大胆的几何化体块设计，圆弧形身体轮廓、宽大的斗篷、简洁而富有个性的雕塑式五官，细长鼻子、小而传神的眼睛、自然红润的脸颊，神情安静克制，拒绝幼态萌系造型。服装具有大面积完整色块，搭配细密的手绘圆点、菱形格纹、植物纹样与织物笔触。通过不同人物的体型、服装轮廓及纹样变化建立视觉节奏。背景采用概括性的自然地貌、简洁弧形山丘、纤细枝干和富有绘画质感的草木，弱化写实透视，强调平面构成与柔和的空间层次。以深青蓝、墨绿、青黑和灰白构成冷色环境，局部朱红色服饰与暖橙色光源形成鲜明而克制的冷暖对比。保留细腻自然的手工绘画笔触、柔和面部明暗过渡和哑光艺术质感。整体神秘、质朴、诗意，具有欧洲独立艺术动画电影的视觉辨识度。禁止传统镂空剪纸、分层纸雕、装饰花边、儿童绘本式萌系人物、日漫、商业3D卡通、塑料质感、厚重蜡笔颗粒、泛黄滤镜及过度写实渲染。
```

### A13 复古手绘赛璐璐动画风 Retro Hand-drawn Cel Animation
- **Motion family**: F3 (`prompts-and-ffmpeg.md` §4.3a)
- **Author's i2v suggestion (图生视频建议, verbatim)**: 咖啡冒热气，猫伸懒腰后继续趴着，男作家无奈叹气，保持赛璐璐平涂。
- **Motion hint**: moderate–high; cel shading holds figure acting.
- **Strip**: `轻微胶片质感。` 
```text
复古手绘二维赛璐璐动画，传统动画勾线、有限色板、平涂色块、简洁阴影和细腻手绘背景。角色轮廓鲜明，表情生活化而幽默，肢体语言自然。木棕、芥末黄、砖红、橄榄绿与奶油白，轻微胶片质感。生活化室内环境，平视镜头、舞台式叙事构图，突出人物与道具互动。禁止3D、商业日漫大眼睛、厚重颗粒、复杂写实光影与光滑矢量。
```

---

## Vol. 02

### B01 孔版撞色动画 Risograph Color Animation
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate; bold shapes, diagonal moves.
```text
独立二维动画，三色孔版印刷美学，群青、荧光玫粉与橙红限定配色，奶白纸底，半透明油墨叠印，细密印刷颗粒与轻微套印偏差，大胆几何剪影，流畅线条，夸张尺度反差，斜向动态构图，大面积留白。避免写实光影、复杂三维材质与普通矢量插画质感。
```

### B02 欧式手绘电影 European Hand-drawn Animation
- **Motion family**: F3 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate; natural micro-expressions, gentle camera.
- **Strip**: `电影构图` → `叙事构图`
```text
欧洲独立二维动画电影风格，纤细颈部，尖圆脸，灵动的大眼睛，少量雀斑，自然微表情，粗细变化的手绘轮廓线，深色概括性发束，柔和水粉色块，克制干笔肌理，温暖主体与冷色环境对比，富有生活气息的电影构图。避免标准化日漫脸、过度幼态化与光滑塑料质感。
```

### B03 东方几何史诗 Oriental Geometric Epic
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate; banners, clouds, distant figures; slow pull-out or lateral truck.
```text
东方幻想二维动画，几何化人物设计，宽肩窄腿，小头与极简五官，三角形和梯形衣袍剪影，东方古典建筑，纵向山体，深墨青前景、雾蓝中景、淡紫粉色远景，大面积色块，局部干笔纹理，层叠空气透视，辽阔史诗构图。避免写实三维渲染、复杂线稿与过度装饰。
```

### B04 都市浪漫 3D Stylized Urban Romance
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: high (3D); character acting and camera moves.
- **Strip**: `电影氛围` → `氛围`
```text
欧美风格化三维动画电影，成年人物修长比例，棱角分明的瓜子脸，明确颧骨与下颌转折，细长眉眼，蜜桃珊瑚粉半哑光肌肤，雕塑式发束，现代时尚穿搭，自然布料褶皱，高纯度蓝色城市环境与琥珀暖光对比，浪漫电影氛围。禁止幼态圆脸、塑料皮肤与廉价卡通建模。
```

### B05 哥特瓷偶动画 Gothic Porcelain Animation
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: high (3D); slow, restrained acting.
```text
高级欧式哥特童话三维动画，纤细修长人物，略长脖颈，雕塑式窄脸，冷米白哑光肤色，克制的大眼睛，自然淡腮红，冷静忧郁神情，古典羊毛与丝绒服装，做旧皮革，午夜蓝、炭黑、暗红配色，柔和琥珀侧光，手工材质感。避免恐怖血腥、夸张妆容与廉价塑料玩偶质感。
```

### B06 超现实艺术拼贴 Surreal Editorial Collage
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: low–moderate; layered elements slide; parallax truck.
```text
高级艺术编辑拼贴，复古摄影肖像、古典石雕、植物图鉴与建筑影像混合媒介，清晰裁切轮廓，自然撕纸边缘，超现实尺度错位，古金、砖红、暗蓝与奶油白配色，细微纸张纹理，主次分明的装饰性构图，保留不同媒介的独立质感。避免元素无序堆砌、廉价素材拼接和无意义特效。
```

### B07 金箔岩彩装饰画 Mineral Pigment & Gold Leaf
- **Motion family**: F1 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: very low; petals and feathers stir, gold leaf glints; static camera.
```text
东方装饰性花鸟绘画，金箔岩彩视觉语言，群青、石绿、淡青与温润古金配色，细腻矿物颗粒，饱满哑光色层，精细花瓣脉络与羽毛线条，不均匀金箔反射，细微横向画笔纹理，富有疏密节奏的二维平面构成。避免镜面金属、廉价金色渐变、塑料花卉与写实摄影。
```

### B08 情绪潮玩 3D Designer Art Toy Animation
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: high (3D); deadpan acting, simple camera.
```text
独立设计师潮玩三维动画，夸张大头圆脸，宽扁大眼，简化灰色瞳孔，压低眼睑，极小鼻嘴，冷淡厌世神情，蜜桃粉半哑光肤色，局部自然泛红，大块发束，超大廓形街头潮服，真实棉布与绒面质感，纯净天空，柔软体积形态，强烈角色辨识度。避免过度甜美、婴儿式表情与廉价塑料玩具质感。
```

### B09 凯尔特神话动画 Celtic Mythology Animation
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate; waves and plants flow along their curves.
```text
欧洲凯尔特民间神话二维动画，流畅弧形轮廓，螺旋纹与交织结纹，装饰性海浪、岩石和植物，墨青、苔绿、孔雀蓝与古金配色，细腻手绘纹理，二维色块与装饰线条，层叠自然空间，神秘清澈的古老童话氛围。避免现代动漫造型、写实三维材质与无意义的魔法特效。
```

### B10 复古几何水粉 Retro Geometric Gouache
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: low–moderate; graphic poses, slow camera.
```text
先锋欧美复古二维水粉动画，时装插画式几何角色，锐利斜眉、细窄眼睛、尖鼻与明确下颌，不对称发型，宽肩宽领服装，不透明水粉色块，薄层干刷与刮擦边缘，砖红、深青灰、奶油白及炭黑限定配色，大胆建筑透视，复古海报构图。避免圆润儿童卡通、普通扁平矢量插画与写实三维光影。
```

### B11 微缩雕塑偶电影 Miniature Puppet Cinema
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: high (stop-motion); figure motion and slow camera moves.
- **Strip**: `近距离电影摄影` → `近距离微缩摄影`
```text
高级手工偶动画美学，纤细雕塑式人物，哑光树脂般面部，精简五官，细微雀斑与表情，纤维发束，真实毛呢、绒布、刺绣缝线及微型金属扣，实体微缩布景，做旧木材与黄铜，近距离电影摄影，柔和冷暖侧光。保留手工制作的不规则细节，避免光滑塑料、廉价积木与过度卡通化建模。
```

### B12 东方雅致手绘 Oriental Poetic Illustration
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate; sleeves, bamboo, steam; slow push-in.
```text
东方古典生活题材二维手绘动画，修长成人比例，清秀小脸，细长眉眼，克制神情，宽袖衣袍与流畅垂坠曲线，柔和水粉平涂，少量干笔肌理，象牙白、灰绿、赭橘与浅青蓝配色，竹木陶器，朦胧远山，雅致轻盈的生活气息。避免现代网红脸、浓重滤镜、过度华丽装饰与复杂三维光效。
```

### B13 波斯细密画动画 Persian Miniature Animation
- **Motion family**: F1 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: low; dense pattern boils; water and cypress sway only.
```text
波斯古典细密画视觉语言，精细轮廓，平面化叙事空间，宝石色颜料，少量金箔装饰，优雅人物姿态，精密植物纹样衣袍，古典庭院、拱门、釉砖、柏树与水池，深群青、松石绿、朱红、象牙白与金色配色，繁复而有秩序的装饰构图。避免写实透视、现代动漫五官与无规律的花纹堆砌。
```

### B14 东方复古赛璐璐 Oriental Cel Animation
- **Motion family**: F3 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate–high; cel shading survives figure motion better than painterly styles.
```text
传统东方二维手绘动画，复古赛璐璐式上色，细墨轮廓线，修长人物比例，窄鹅蛋脸、尖下巴、细弧眉、上挑凤眼、朱红小唇，暖蜜桃色平涂肌肤，墨黑大块发髻，流畅古典衣袍，少量硬边阴影，杏黄、珊瑚红、暮紫与深木棕配色，柔和手绘背景。避免现代日漫脸、三维渲染与过度磨皮。
```

### B15 东方青蓝工笔幻想 Oriental Blue-toned Fantasy
- **Motion family**: F1 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: low; gauze, water reflections, drifting mist; static camera.
```text
东方古典幻想二维手绘插画，工笔式细线与柔和水粉结合，修长仕女，窄鹅蛋脸、细长杏眼、淡粉肌肤、朱红小唇，墨黑发髻，轻盈垂坠衣袍，半透明薄纱，雾蓝、石青、墨绿与象牙白配色，细腻纸纹，低对比空气透视，克制水面倒影，幽静诗意。避免过度艳丽色彩、网红妆容、写实三维人物与夸张发光特效。
```

### B16 逆光绘本奇幻 Backlit Fantasy Storybook
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate; streams, fur and leaves move in backlight; slow push-in.
- **Strip**: `电影构图` → `绘本构图`
```text
高品质二维手绘奇幻动画插画，有机轮廓与灵动表情，微缩人物与巨型幻想生物形成尺度反差，层叠方向性毛羽笔触，蓝青色森林，苔藓、溪流、野花与高大树木，奶油白与金黄逆光，细腻边缘光，清透空气层次，自然生态，温柔梦幻的电影构图。避免塑料感三维模型、粗糙毛发、恐怖怪兽造型与过度发光。
```

### B17 高彩植物童话水粉 Botanical Gouache Fantasy
- **Motion family**: F2 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate; clouds, grass and flowers sway.
```text
高彩度植物童话二维手绘插画，清晰动漫式人物轮廓，柔软不透明水粉色块，简洁五官与桃粉腮红，流畅曲线发束，轻盈服装，饱和钴蓝、草绿、深林绿与奶油白配色，紫蓝与金黄色野花，不规则植物笔触，清透日光，层叠绿丘与大团白云。避免厚重油画肌理、泛黄滤镜、塑料植物与写实三维渲染。
```

### B18 欧美复古赛璐璐 Vintage Western Cel Animation
- **Motion family**: F3 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: moderate–high; cel shading holds acting.
- **Strip**: `动画电影` → `动画`
```text
经典欧美复古二维动画电影，1950 年代时装插画美学，成年女性窄鹅蛋脸、弧形眉毛、杏形大眼、清晰上睫毛、饱满红唇，复古波浪卷发，暖桃色平涂肌肤，少量明确阴影块面，经典几何图案服装，奶油色、暖金色、蓝灰与黑色配色，细腻手绘背景。避免现代日漫人物、写实皮肤纹理、三维塑料质感与过度复杂的光影。
```

### B19 高精材质童话 3D High-detail Stylized Fantasy 3D
- **Motion family**: F4 (`prompts-and-ffmpeg.md` §4.3a)
- **Motion hint**: high (3D); full acting and camera moves.
- **Strip**: `三维动画电影` → `三维动画`, `电影级空间构图` → `空间构图`
```text
高品质风格化三维动画电影，大而有神的眼睛，明确眼睑，圆润但有结构的脸颊，自然雀斑与鼻颊泛红，柔和皮肤次表面散射，层次丰富的卷曲发丝，精细织物与刺绣纹理，有方向的动物毛发，真实木石、玻璃与陶瓷材质，自然日光，柔和接触阴影，丰富环境层次，电影级空间构图。避免廉价塑料皮肤、僵硬人物、过度磨皮、空洞背景与无意义的粒子特效。
```
