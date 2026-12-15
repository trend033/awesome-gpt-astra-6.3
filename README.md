# awesome-gpt-astra-6.3

[![Cases](https://img.shields.io/badge/cases-25-blue)](#案例集--case-studies) [![Bilingual](https://img.shields.io/badge/中文-English-green)](#about--关于)

A bilingual collection of **25 GPT-6.3 Astra showcases on X**, with source posts and videos. / 收集 **25 个 X 上的 GPT-6.3 Astra 案例**，中英对照，附原帖与视频。

## About / 关于

整理日期 / Curated on: **2026-12-15**. Repository name follows the requested `awesome-gpt-astra-6.3`; the posts generally call the model **GPT-6.3 Astra**. / 仓库沿用指定名称，案例原帖通常使用 GPT-6.3 Astra。

这些是作者发布的具体演示，已阅读 X 搜索中的帖子，并通过 FxTwitter 的公开返回核对完整文本和视频元数据。**没有独立复现项目、审计代码或核验作者报告的耗时、Token 与成本**。部分案例使用 Blender、Unreal、Kling、Runway、fal 或 ElevenLabs 等工具，已在条目说明。

These are specific demonstrations published by their creators. Posts were read on X and full text/video metadata cross-checked with public FxTwitter responses. **Projects were not independently reproduced, source code was not audited, and reported time, tokens, and costs were not independently verified.** External tools are identified where disclosed.

**视频 / Videos:** All 25 entries include an X video viewing link and a direct MP4 URL returned in the media metadata. Direct media downloads failed from the collection environment, so **video files are linked rather than mirrored**. Links may expire or require X access. Media belongs to its respective creators; this collection grants no reuse license for it.

全部25条均附 X 视频观看入口与媒体元数据中的 MP4 直链。本次环境下载媒体失败，因此**未将视频文件镜像到仓库**；直链可能失效，X 播放可能需要登录。媒体版权归原作者，收录不构成转载授权。

- [案例集 / Case studies](#案例集--case-studies)
- [机器可读数据 / Machine-readable dataset](cases.json) — bilingual summaries, full source text, authors, dates, video URLs, thumbnails and durations.
- [收录方法 / Methodology](METHODOLOGY.md)

## 能做什么 / What the showcases demonstrate

| 方向 / Area | 例子 / Examples |
| --- | --- |
| 游戏 / Games | 开放世界赛车、破坏场景、竞技场、快艇 / open-world racing, destruction, arenas, speedboats |
| 三维与建筑 / 3D & architecture | 太空电梯、圆明园、城市片头、手部解剖 / space elevator, palace reconstruction, city intros, hand anatomy |
| 视频与动效 / Film & motion | 发布片、水墨动画、白鲸短片、漫画转动画 / launch film, ink animation, beluga film, manga-to-anime |
| 交互设计 / Interaction design | 深色模式开关 / animated dark-mode toggle |
| 音视频理解 / Audio-video understanding | 手部运动与笔声、键盘声音 / hand motion and pen sounds, keyboard acoustics |

## 案例集 / Case studies

### 01. 官方发布宣传片 / Official launch film

**分类 / Category:** 视频与动效 / Film & motion · **作者 / Author:** [@OpenAI](https://x.com/OpenAI)

OpenAI 官方展示了由 Astra 参与端到端制作的发布视频；它是制作流程演示，不代表所有画面都来自原生视频生成。

OpenAI presents a launch video made with Astra's end-to-end assistance. This demonstrates a production workflow, rather than establishing that every frame is native video generation.

[X 原帖 / Source](https://x.com/OpenAI/status/2131466959531442389) · [▶ 视频 / Watch video](https://x.com/OpenAI/status/2131466959531442389/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131461993253273600/vid/avc1/1920x1080/1-DO9Bta6hp_8Dem.mp4?tag=29) · 时长 / Duration: 129.429 s

### 02. 纯代码水墨中国龙 / Chinese ink dragon made with code

**分类 / Category:** 视频与动效 / Film & motion · **作者 / Author:** [@j4kcdq](https://x.com/j4kcdq)

作者展示用纯代码制作的水墨中国龙动画。原帖未提供完整代码或生成过程。

The creator showcases an ink-style Chinese dragon animation made with code. The post does not include the full code or generation process.

[X 原帖 / Source](https://x.com/j4kcdq/status/2131519395314925694) · [▶ 视频 / Watch video](https://x.com/j4kcdq/status/2131519395314925694/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131507674412142592/vid/avc1/3840x2160/8rWhIiCa-Aes4IwA.mp4?tag=29) · 时长 / Duration: 20 s

### 03. 开放世界赛车与赛博朋克改造 / Open-world racing and cyberpunk transformation

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@TokenGremlin](https://x.com/TokenGremlin)

作者报告用两次提示、1小时2分钟，把开放世界赛车改造成赛博朋克都市；Three.js/WebGPU 单 HTML 约9.99 MB，使用 Python 和 Blender 制作资产。

The creator reports two prompts and 1h 2m to build an open-world racer and transform it into a cyberpunk city: a roughly 9.99 MB HTML file using Three.js/WebGPU, with Python and Blender asset creation.

[X 原帖 / Source](https://x.com/TokenGremlin/status/2132062028676112460) · [▶ 视频 / Watch video](https://x.com/TokenGremlin/status/2132062028676112460/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132060914308296704/vid/avc1/2560x1440/c-qkoYNE-DKCtyOa.mp4?tag=29) · 时长 / Duration: 47.232 s

### 04. 单文件浏览器三维世界 / Single-file browser 3D world

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@TokenGremlin](https://x.com/TokenGremlin)

作者报告用1小时11分钟构建无外部素材的三维浏览器世界，单 HTML 小于15 MB。它与同一作者的后续赛车作品分别展示。

The creator reports building a browser 3D world in 1h 11m, with no external assets and a single HTML file under 15 MB. This is a separate showcase from their later racing project.

[X 原帖 / Source](https://x.com/TokenGremlin/status/2131553197080576035) · [▶ 视频 / Watch video](https://x.com/TokenGremlin/status/2131553197080576035/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131553070819446785/vid/avc1/2560x1440/j465cB5mexJs7WAC.mp4?tag=29) · 时长 / Duration: 50.903 s

### 05. 《流浪地球2》太空电梯长镜头 / The Wandering Earth 2 space-elevator fly-through

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@Khazix0918](https://x.com/Khazix0918)

作者报告投入24小时、14亿 Token，制作150秒原生4K太空电梯长镜头；Token 数和制作耗时为作者自述。

The creator reports 24 hours and 1.4 billion tokens for a 150-second native-4K space-elevator fly-through. The token count and production time are self-reported.

[X 原帖 / Source](https://x.com/Khazix0918/status/2132261867829821913) · [▶ 视频 / Watch video](https://x.com/Khazix0918/status/2132261867829821913/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132254454170955777/vid/avc1/3840x2160/IviRTvozANyH6uHC.mp4?tag=29) · 时长 / Duration: 150 s

### 06. 根据键盘声音推断输入内容 / Inferring typed text from keyboard sounds

**分类 / Category:** 音视频理解 / Audio-video understanding · **作者 / Author:** [@op7418](https://x.com/op7418)

作者测试根据键盘敲击声推断随意输入的文字。这是单次演示，不能据此推断对任意键盘或录音均有效。

The creator tests inferring arbitrary typed text from keyboard sounds. This is an individual demonstration, with no established accuracy across keyboards or recordings.

[X 原帖 / Source](https://x.com/op7418/status/2132000510773432730) · [▶ 视频 / Watch video](https://x.com/op7418/status/2132000510773432730/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132000435322179584/vid/avc1/1920x1080/OQ3Cnuzr436_lx56.mp4?tag=29) · 时长 / Duration: 19.766 s

### 07. 通过手部运动与笔声推断书写 / Inferring handwriting from hand motion and pen sounds

**分类 / Category:** 音视频理解 / Audio-video understanding · **作者 / Author:** [@saad_im5](https://x.com/saad_im5)

作者隐藏纸面、笔尖和文字，让模型从手部运动与笔划声推断内容，并报告识别了大小写。演示条件会影响结果。

With the paper, pen tip, and letters hidden, the creator reports reconstructing writing, including capitalization, from hand motion and pen sounds. Results depend on the recording conditions.

[X 原帖 / Source](https://x.com/saad_im5/status/2131861614479769869) · [▶ 视频 / Watch video](https://x.com/saad_im5/status/2131861614479769869/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131860984587513856/vid/avc1/896x1120/UDaJFgJ8EM8ZIrVU.mp4?tag=29) · 时长 / Duration: 23.533 s

### 08. 富有动效的深色模式开关 / Animated dark-mode toggle

**分类 / Category:** 交互设计 / Interaction design · **作者 / Author:** [@matteodotsui](https://x.com/matteodotsui)

作者展示具有丰富转场动效的深色模式开关，明确标注模型为 GPT-6.3 Astra。

The creator showcases a dark-mode toggle with elaborate transition effects and explicitly credits GPT-6.3 Astra.

[X 原帖 / Source](https://x.com/matteodotsui/status/2131776178218561556) · [▶ 视频 / Watch video](https://x.com/matteodotsui/status/2131776178218561556/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131776092750913537/vid/avc1/3840x2160/XOw_eTykq6zNxdVH.mp4?tag=29) · 时长 / Duration: 10 s

### 09. 机器人手建模与动画对比 / Robotic-hand modeling and animation comparison

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@AmirMushich](https://x.com/AmirMushich)

同一提示词对比两代模型的机器人手建模与动画，使用 RTX 4070 本地 Blender Cycles 渲染；作者同时指出6.3细节更好、但部分绑定和动作不如6.2。

A same-prompt robotic-hand comparison rendered locally in Blender Cycles on an RTX 4070. The creator finds better detail in 6.3 while noting weaker rigging and some animation than 6.2.

[X 原帖 / Source](https://x.com/AmirMushich/status/2131503993704816766) · [▶ 视频 / Watch video](https://x.com/AmirMushich/status/2131503993704816766/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131501039333330944/vid/avc1/1920x1080/a48o8FIAJQFg_PkX.mp4?tag=29) · 时长 / Duration: 11.98 s

### 10. 白鲸主题三维短片 / Beluga-themed 3D short film

**分类 / Category:** 视频与动效 / Film & motion · **作者 / Author:** [@EnvolDev](https://x.com/EnvolDev)

作者使用相同白鲸提示词比较三种模型，报告 Astra 6.3 花费7.45美元、51分7秒。价格与效果是该次实验结果。

The creator compares three models on the same beluga prompt, reporting $7.45 and 51m 7s for Astra 6.3. Cost and quality observations apply to this run.

[X 原帖 / Source](https://x.com/EnvolDev/status/2131778210991898798) · [▶ 视频 / Watch video](https://x.com/EnvolDev/status/2131778210991898798/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131778126288207872/vid/avc1/1080x1920/ZCVztRQ7zfFSjvug.mp4?tag=29) · 时长 / Duration: 25 s

### 11. 从漫画分镜到动画 / Manga panels to anime

**分类 / Category:** 视频与动效 / Film & motion · **作者 / Author:** [@adilinthewild](https://x.com/adilinthewild)

Astra 负责漫画分镜到动画的工作流，明确使用 Higgsfield Kling 4.5 Preview；作者报告6分钟完成，包含外部视频模型。

A manga-panel-to-anime workflow explicitly uses Higgsfield Kling 4.5 Preview. The creator reports six minutes; this includes an external video model.

[X 原帖 / Source](https://x.com/adilinthewild/status/2132317680632009024) · [▶ 视频 / Watch video](https://x.com/adilinthewild/status/2132317680632009024/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132317187860013057/vid/avc1/1920x2160/DJSKwl_w_QGDFFnD.mp4?tag=29) · 时长 / Duration: 28.833 s

### 12. 多层手部解剖与同步骨骼动画 / Layered hand anatomy with synchronized rigging

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@thegreatest_sv](https://x.com/thegreatest_sv)

根据人手参考视频构建骨骼、肌肉、肌腱和皮肤联动演示，作者列出27块骨骼、9种可视化模式，以及 Three.js、C++、Node Canvas、FFmpeg。

A reference-video-driven hand anatomy visualization links skin, bones, muscles, and tendons. The creator lists 27 bones, nine modes, and Three.js, C++, Node Canvas, and FFmpeg.

[X 原帖 / Source](https://x.com/thegreatest_sv/status/2132093428347404408) · [▶ 视频 / Watch video](https://x.com/thegreatest_sv/status/2132093428347404408/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132067171647819776/vid/avc1/1080x1350/5q5ZBPYk68Od7nfn.mp4?tag=29) · 时长 / Duration: 25.066 s

### 13. 七座城市融合世界与短片 / Seven-city world and short film

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@victornunez](https://x.com/victornunez)

作者让 Codex 中的 Astra 融合七座城市构建世界，并用 Runway 插件制作短片；帖子称互动世界稍后分享。

The creator uses Astra in Codex to combine seven cities into a world and produce a short film with the Runway plugin. The post says the interactive world will be shared later.

[X 原帖 / Source](https://x.com/victornunez/status/2132176760989233366) · [▶ 视频 / Watch video](https://x.com/victornunez/status/2132176760989233366/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132176687928393728/vid/avc1/1920x1080/qBM-5a7Qtx6bTS5c.mp4?tag=29) · 时长 / Duration: 150 s

### 14. 单一数学函数着色器场景 / Shader scene from a single mathematical function

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@gokayfem](https://x.com/gokayfem)

作者展示由单个数学函数描述的着色器场景。原帖的技术说法尚未通过源码独立复现。

The creator showcases a shader scene described as a single mathematical function. The technical claim has not been independently reproduced from source.

[X 原帖 / Source](https://x.com/gokayfem/status/2131692150463271202) · [▶ 视频 / Watch video](https://x.com/gokayfem/status/2131692150463271202/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131691617165725696/vid/avc1/1200x900/VU0_T2FezGOdE0aZ.mp4?tag=29) · 时长 / Duration: 3 s

### 15. 圆明园三维重建短片 / Old Summer Palace reconstruction film

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@lanshu](https://x.com/lanshu)

作者报告约10小时39分钟制作、4.18亿 Token，输出123秒圆明园短片；使用 Blender、Python/bpy、Geometry Nodes 和程序化音效。属于艺术重建，不等于考古复原认证。

The creator reports 10h 39m and 418 million tokens for a 123-second Old Summer Palace film, using Blender, Python/bpy, Geometry Nodes, and procedural audio. This is an artistic reconstruction, not a certified archaeological restoration.

[X 原帖 / Source](https://x.com/lanshu/status/2132464736923222474) · [▶ 视频 / Watch video](https://x.com/lanshu/status/2132464736923222474/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132460161457672192/vid/avc1/1920x880/g0-67wREWp6IvoRy.mp4?tag=29) · 时长 / Duration: 123 s

### 16. Three.js 方程式赛车 / Three.js formula racing game

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@mindblown_ai](https://x.com/mindblown_ai)

Three.js 浏览器方程式赛车演示，原帖附可玩链接 formula.mindblown.ai。一次生成的说法为作者自述。

A Three.js browser formula racer with a playable link at formula.mindblown.ai. The one-shot claim is the creator's report.

[X 原帖 / Source](https://x.com/mindblown_ai/status/2131832153688113499) · [▶ 视频 / Watch video](https://x.com/mindblown_ai/status/2131832153688113499/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131831967486197760/vid/avc1/2560x1440/T2kosC2jvmQIf1Bi.mp4?tag=29) · 时长 / Duration: 66.683 s

### 17. 可交互破坏游戏 / Interactive destruction game

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@mattshumer_](https://x.com/mattshumer_)

作者展示可破坏场景游戏，并附 Aftershock 可玩链接；原帖称一次生成。

The creator showcases a destruction game and links to playable Aftershock, reporting a one-shot result.

[X 原帖 / Source](https://x.com/mattshumer_/status/2131474253505573013) · [▶ 视频 / Watch video](https://x.com/mattshumer_/status/2131474253505573013/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131474037519921152/vid/avc1/3022x1586/ECSwMM4SeIe6iOCj.mp4?tag=29) · 时长 / Duration: 56.706 s

### 18. 海得拉巴《权游》风格城市片头 / Hyderabad in a Game of Thrones-style intro

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@saiyeniganti](https://x.com/saiyeniganti)

作者使用 OpenStreetMap 的727,586栋建筑数据构建5,000多个微缩对象，制作海得拉巴城市片头，报告在 MacBook 上渲染约13小时。

The creator uses 727,586 OpenStreetMap buildings to build 5,000+ miniatures for a Hyderabad city intro, reporting about 13 hours of rendering on a MacBook.

[X 原帖 / Source](https://x.com/saiyeniganti/status/2132312326116385243) · [▶ 视频 / Watch video](https://x.com/saiyeniganti/status/2132312326116385243/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132311512354271232/vid/avc1/1920x1080/7STbH73sX4YKQOei.mp4?tag=29) · 时长 / Duration: 60 s

### 19. 从零构建游戏引擎演示 / Game-engine demo built from scratch

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@CompAcademyVFX](https://x.com/CompAcademyVFX)

VFX 创作者展示数小时探索成果，报告 Astra 同时从零构建游戏引擎；帖子未公开完整实现细节。

A VFX creator showcases several hours of experimentation and reports that Astra also created the game engine from scratch. Full implementation details are not provided in the post.

[X 原帖 / Source](https://x.com/CompAcademyVFX/status/2132295195505168625) · [▶ 视频 / Watch video](https://x.com/CompAcademyVFX/status/2132295195505168625/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132294829497331712/vid/avc1/1920x1080/Sijv4XQx_RRNA_kW.mp4?tag=29) · 时长 / Duration: 41.033 s

### 20. 支持桌面与手机的对战竞技场 / Browser battle arena for desktop and mobile

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@kevin_t_ngo](https://x.com/kevin_t_ngo)

结合 Astra、Three.js 和 fal 制作浏览器对战竞技场，作者称支持桌面与手机。

A browser battle arena built with Astra, Three.js, and fal, reported to support both desktop and mobile.

[X 原帖 / Source](https://x.com/kevin_t_ngo/status/2132577679430037902) · [▶ 视频 / Watch video](https://x.com/kevin_t_ngo/status/2132577679430037902/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132577123160530944/vid/avc1/1920x1080/TnVxdtrNQ-ejSqXz.mp4?tag=29) · 时长 / Duration: 60 s

### 21. Slopwater 浏览器游戏 / Slopwater browser game

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@theo](https://x.com/theo)

作者展示名为 Slopwater 的浏览器游戏，作为 Fishslop 之后的进一步实验。

The creator showcases Slopwater, a browser game developed as a further experiment after Fishslop.

[X 原帖 / Source](https://x.com/theo/status/2131472985521607127) · [▶ 视频 / Watch video](https://x.com/theo/status/2131472985521607127/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131472570616872960/vid/avc1/1920x1080/_X_8zK0qo-8kqpOy.mp4?tag=29) · 时长 / Duration: 30 s

### 22. 垂直水墙快艇游戏 / Speedboat game on a vertical wall of water

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@superalesha](https://x.com/superalesha)

作者报告整个快艇游戏仅为2.83 MB HTML；按住空格沿集装箱船旁的垂直水墙行驶，松开后腾空。

The creator reports an entire speedboat game in a 2.83 MB HTML file: hold Space to ride a vertical wall of water beside a container ship, then release to launch into the air.

[X 原帖 / Source](https://x.com/superalesha/status/2132651330653372839) · [▶ 视频 / Watch video](https://x.com/superalesha/status/2132651330653372839/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/ext_tw_video/2132650624630296576/pu/vid/avc1/1280x720/Ycu4ME-NTi9-bMaj.mp4?tag=12) · 时长 / Duration: 34.683 s

### 23. 按材质生成破坏音效的游戏 / Game with material-specific destruction sounds

**分类 / Category:** 游戏 / Games · **作者 / Author:** [@ElevenCreative](https://x.com/ElevenCreative)

Astra 设计游戏并回看结果，通过 ElevenLabs MCP 为不同材质添加不同的破坏音效。

Astra designs a game, reviews it, and uses the ElevenLabs MCP to add different destruction sounds for different materials.

[X 原帖 / Source](https://x.com/ElevenCreative/status/2132551525067342273) · [▶ 视频 / Watch video](https://x.com/ElevenCreative/status/2132551525067342273/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132551449192349696/vid/avc1/2086x1080/3bxMNCQ0eSk2iLSl.mp4?tag=16) · 时长 / Duration: 21.813 s

### 24. Unreal 与 Blender 电影级技术演示 / Cinematic Unreal and Blender tech demo

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@kevin_t_ngo](https://x.com/kevin_t_ngo)

作者报告一天内结合 Astra、Unreal、Blender 和 fal 制作电影级演示，明确使用真实游戏资产。

The creator reports a one-day cinematic tech demo combining Astra, Unreal, Blender, and fal, explicitly using real game assets.

[X 原帖 / Source](https://x.com/kevin_t_ngo/status/2132349886591013282) · [▶ 视频 / Watch video](https://x.com/kevin_t_ngo/status/2132349886591013282/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2132349402144751616/vid/avc1/1920x1080/pEhrBsZjHYeLeXYz.mp4?tag=29) · 时长 / Duration: 80.316 s

### 25. 无外部素材的空间站穿越 / Space-station fly-through without external assets

**分类 / Category:** 三维与建筑 / 3D & architecture · **作者 / Author:** [@notjazii](https://x.com/notjazii)

作者报告约一小时用 Three.js 制作空间站穿越，无外部素材或图片。

The creator reports a roughly one-hour Three.js space-station fly-through with no external assets or images.

[X 原帖 / Source](https://x.com/notjazii/status/2131508389771460956) · [▶ 视频 / Watch video](https://x.com/notjazii/status/2131508389771460956/video/1) · [MP4 原始媒体 / Direct video](https://video.twimg.com/amplify_video/2131506427000995840/vid/avc1/1920x1080/0Fpd3IE2VMeqprxi.mp4?tag=29) · 时长 / Duration: 90 s
