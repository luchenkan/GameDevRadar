# 游戏开发技术雷达 · 2026-12-28（LLM 点评版）

> 采集于 2026-12-28 10:24 (UTC+8)。reddit/Unity 论坛/GamesIndustry 照常 403，已跳过，不影响主榜；今日原始候选 273 条。

**今日看点**

1. **GeoMeshy 312→327★，首次进入 Top20（第 19）**：agent 直接用代码写 game-ready 3D 模型，无需 Blender/GPU；对 Unity 的价值是可审查、可 diff 的资产生产链。
2. **nb3 更名 `nb3-pixel-craft`，1862→1946★**；范围从角色扩到宠物、地点、道具和服装，2000★ 在即。
3. **Serion89/gamedev 147→196★，TsubuNova 461→475★**；Rare-Works 67→71★ 但降至第 23，有效上榜 11 条。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 / 话题 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 2950.56 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 7868★ / 32天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成“AI 游戏工作室”，支持 Unity/UE、微信/抖音小游戏与 playable ads；方向高度对口，但宣传口径很猛，值得花 5 分钟核查代码和实际导出链路。 |
| 609.77 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d) | github | 3223★ / 37天 | ply2d: zero-WebGL 2.5D pixel-art engine (6.9 KiB gzip), mode | 零 WebGL 的 2.5D 像素引擎，6.9 KiB gzip，带模型导入、React 组件、引擎适配器和 coding-agent skill；Unity 开发者可借鉴其轻量渲染与资产管线。 |
| 539.0 | [Serion89/gamedev](https://github.com/Serion89/gamedev) | github | 196★ / 2天 | Claude Code skill that improves how a game looks, moves, sou | Claude Code 通用游戏表现 skill，覆盖画面、动作、声音与运行性能，已在 Unity/Godot 测试；次日仍快速涨星，值得和 gamedev-craft 对照规则，筛选能落到商业手游的部分。 |
| 514.54 | [HarukiExplorer/TsubuNova](https://github.com/HarukiExplorer/TsubuNova) | github | 475★ / 12天 | An open-source 3D VFX editor that runs offline in your brows | 浏览器离线 3D VFX 编辑器，粒子+shader 可导出 Unity/UE/Godot 或 PNG flipbook，支持可选 MCP；持续高增，值得优先试导出质量与移动端可用性。 |
| 347.5 | [cayden970207/nb3-pixel-craft](https://github.com/cayden970207/nb3-pixel-craft) | github | 1946★ / 14天 | Make a pixel-art game even if you can't draw: characters, pe | 原 nb3-pixel-character-craft 更名并扩到角色、宠物、地点、道具和服装，仍含 12 套风格与 CC0 多方向模特；做像素卡牌/SLG 的可直接试产。 |
| 337.02 | [DeadInternetStudios/unslop-godot](https://github.com/DeadInternetStudios/unslop-godot) | github | 1348★ / 24天 | Find broken GDScript and scene connections in Godot 4. Test  | Godot 4 的 GDScript/场景连接静态检查与 AI 修复沙盒；Unity 日常用不上，但“先复制工程再让 agent 排错”的工作流值得趋势级关注。 |
| 315.0 | [ndragun92/gamedev-craft](https://github.com/ndragun92/gamedev-craft) | github | 450★ / 10天 | Practical game development skills and guidelines for AI codi | 把真实游戏出货经验整理成 Claude Code/Codex 可用的 skills 与规范，覆盖 game feel、playtesting、性能；适合校正 AI 生成游戏代码的默认习惯。 |
| 259.0 | [EduardMalkhasyan/Directional-Impostor-Unity](https://github.com/EduardMalkhasyan/Directional-Impostor-Unity) | github | 37★ / 1天 | Unity 6 URP impostor baker. Keep existing LODs, cross-fade t | Unity 6 URP impostor 烘焙器，可保留原 LOD，交叉淡化到方向卡片或 10 三角建筑并统计省面；做大规模远景性能优化的一线开发者值得马上跑三个示例。 |
| 215.9 | [cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista) | github | 254★ / 10天 | ☕ Pixel Barista — Curated compilation of independent studio- | nb3 作者的像素资产 skill 精选合集，覆盖角色、等距场景、2.5D 水面与分层；不是引擎工具本体，但作为 AI 像素工作流导航值得收藏。 |
| 153.99 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 599★ / 35天 | Spiffy Asset Studio (formerly Game Asset Studio): free, open | 本地开源 2D 资产工作室（现名 Spiffy），整合精灵、Wan 2.2 动画、自动铺图、法线光照、音频及 127 个 MCP 工具，支持 Unity 导出；值得检查部署成本与资产质量。 |
| 132.34 | [LucasLuchetta/GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) | github | 327★ / 21天 | Game-ready 3D models written as code by AI agents. No image  | 让 AI agent 用代码生成 game-ready 3D 模型，不依赖图像/3D 生成器、Blender 或 GPU；对 Unity 的价值是可重复、可 diff 的资产生产，值得检查导出格式和拓扑质量。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
