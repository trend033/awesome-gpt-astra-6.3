# 收录方法 / Methodology

## 范围 / Scope

2026-12-15 检索 X，使用 `"GPT-6.3"`、`"Astra" "6.3" filter:videos`、`"GPT-6.3" (build OR built OR made) filter:videos` 以及游戏、着色器、空间等关键词组合。筛选具体作品，排除广告、纯观点、工具清单和明显重复转载。首版25条来自23个不同账号；本次扩充为38个视频案例；同一作者的不同作品分别收录。

X was searched on 2026-12-15 with the queries above and combinations related to games, shaders, and space. Selection favors concrete projects and excludes advertisements, opinion-only posts, tool lists, and obvious repost duplicates. The first edition contained 25 entries from 23 accounts; this revision expands to 38 video showcases; distinct projects by the same creator are separate entries.

## 核实层级 / Verification level

1. 在已登录 X 的搜索页面读取帖子，记录实际 `/status/` 链接。 / Read posts in X search and record actual status URLs.
2. 通过 `https://api.fxtwitter.com/{handle}/status/{id}` 的公开响应补全全文、发布日期与视频元数据。来源是第三方媒体解析服务，不是 X 官方 API。 / Use public FxTwitter responses to retrieve full text, timestamps, and media metadata. This is a third-party resolver, not the official X API.
3. 逐条核对标题、摘要、技术栈和作者报告的数据，保留不利观察，例如机器人手案例中的绑定质量问题。 / Check summaries against source text, retaining limitations such as the robotic-hand rigging criticism.
4. 每条附 X 原帖、X 视频入口和返回的 MP4 地址。尝试下载25个视频均遇到连接错误，未声称视频已下载或独立播放验证。 / Include source post, X video entry, and returned MP4 URL for every entry. All 25 download attempts encountered connection errors; files were not downloaded or independently playback-verified.

`cases.json` 保留了收集时的原帖全文及媒体元数据，摘要为本仓库中英双语编辑文本。 / `cases.json` preserves source text and media metadata as collected; summaries are bilingual editorial descriptions.

## 限制 / Limitations

- 不把演示视为通用基准；未独立复现，也未验证实际生成时是否有未披露的人工迭代。 / A demonstration is not a general benchmark; undisclosed human iteration has not been ruled out.
- 耗时、Token、成本、一次生成及无外部素材等说法均归因于作者。 / Time, tokens, cost, one-shot, and no-external-assets claims are attributed to creators.
- 模型调用渲染、视频或音效工具的工作流应与模型原生生成能力区分理解。 / Tool-assisted rendering, video, and sound workflows should be understood with their external dependencies.
- 键盘声音与手部识字是特定录制条件下的实验，不代表任意录音或视频均能成功。 / Acoustic and hand-motion reconstruction depend on recording conditions.
- 建筑复原和手部解剖为视觉演示，未做历史或医学准确性认证。 / Architectural reconstructions and anatomy demos have not been certified for historical or medical accuracy.
- X 可能需要登录，帖子和媒体可能删除，MP4 直链可能过期。 / X may require login; posts may be deleted and media URLs may expire.

## 版权 / Attribution

所有视频与原帖文本归各自作者所有。仓库仅作索引与评论，不为原作品授予新许可。 / Original posts and videos belong to their respective creators. This repository indexes and comments on them and does not grant a new license to their work.

## 本次更新 / Revision

新增 `min_faves:2000 filter:videos` 搜索，补充13个案例。按采集时点赞数、转发数排序，README提供总榜和分类榜。以系统已配置代理下载媒体后，使用 FFmpeg 制作约5秒、8fps、400像素宽的无声GIF，保存在 previews/。旧版下载失败说明仅代表首次尝试；本版已成功生成全部38个动态预览。视频理解类预览不含完整推理过程，请查原帖核对。

A minimum-2,000-like video search added 13 entries. Rankings use captured likes, then reposts. Media was retrieved through the configured system proxy, and FFmpeg generated approximately five-second, 8-fps, 400-pixel-wide silent GIF previews. The earlier download failure describes the first attempt only; all 38 previews are now available. Audio/video-understanding excerpts omit the full reasoning workflow; consult source posts.
