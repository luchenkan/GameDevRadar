# 游戏开发技术雷达 · 2026-12-31（LLM 点评版）

> 采集于 2026-12-31 10:24 (UTC+8)。reddit/Unity 论坛/GamesIndustry 照常 403，已跳过，不影响主榜；今日原始候选 270 条。

**今日看点**

1. **wet-pixels 首日 2164★、评分 20558，空降第 1**：AI 像素资产 skill + Python 工具包主打动态光照与天气；Unity 开发者可重点评估法线图和资产管线能否接入 URP。
2. **LcL-SilkAndShade 升至第 19（270→281★）**：Unity URP 卡通角色渲染叠加拉伸撕裂、飘带与织物预览，是今天最直接对口 URP/性能的一线参考。
3. **3D 资产链集中走强**：game-character-database 136→196★，asia-3d-assets 首次入榜 151★，GeoMeshy 355→365★；角色库、地域素材与代码建模覆盖更多 Unity 原型场景。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 20558.0 | [DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels) | github | 2164★ / 1天 | Pixel art, solved. With dynamic lighting. An AI agent skill  | AI 像素资产 skill 与 Python 工具包，主打动态光照、法线和天气，实时部分目前面向 Godot；Unity 开发者值得评估资产能否接入 URP，不必期待开箱即用。 |
| 2806.68 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 8186★ / 35天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成“AI 游戏工作室”，支持 Unity/UE、微信/抖音小游戏与 playable ads；方向高度对口，但宣传口径很猛，值得花 5 分钟核查代码和实际导出链路。 |
| 579.25 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d) | github | 3310★ / 40天 | ply2d: zero-WebGL 2.5D pixel-art engine (6.9 KiB gzip), mode | 零 WebGL 的 2.5D 像素引擎，6.9 KiB gzip，带模型导入、React 组件、引擎适配器和 coding-agent skill；Unity 开发者可借鉴其轻量渲染与资产管线。 |
| 458.51 | [HarukiExplorer/TsubuNova](https://github.com/HarukiExplorer/TsubuNova) | github | 529★ / 15天 | An open-source 3D VFX editor that runs offline in your brows | 浏览器离线粒子与 shader VFX 编辑器，可导出 Unity/UE/Godot 或 PNG flipbook；值得花 5 分钟验证导出效果和手游性能，而不是只看编辑器演示。 |
| 333.68 | [cayden970207/nb3-pixel-craft](https://github.com/cayden970207/nb3-pixel-craft) | github | 2269★ / 17天 | Make a pixel-art game even if you can't draw: characters, pe | AI 像素资产 skill 已覆盖角色、宠物、场景、道具和服装，附 CC0 多方向模特与精灵表工具；做像素卡牌或 2D 手游可直接小批量试产，但需检查风格一致性。 |
| 301.14 | [DeadInternetStudios/unslop-godot](https://github.com/DeadInternetStudios/unslop-godot) | github | 1355★ / 27天 | Find broken GDScript and scene connections in Godot 4. Test  | Godot 4 的 GDScript/场景连接静态检查与 AI 修复沙盒；Unity 日常用不上，但“先复制工程再让 agent 排错”的工作流值得趋势级关注。 |
| 286.0 | [Serion89/gamedev](https://github.com/Serion89/gamedev) | github | 260★ / 5天 | Claude Code skill that improves how a game looks, moves, sou | 给 Claude Code 的游戏画面、动作、声音与性能 skill，已测 Unity/Godot；规则能否转为可执行检查比涨星更重要，值得和 gamedev-craft 对照取舍。 |
| 253.61 | [ndragun92/gamedev-craft](https://github.com/ndragun92/gamedev-craft) | github | 471★ / 13天 | Practical game development skills and guidelines for AI codi | 把真实游戏出货经验整理成 Claude Code/Codex 可用的 skills 与规范，覆盖 game feel、playtesting、性能；适合校正 AI 生成游戏代码的默认习惯。 |
| 220.5 | [opengamehq/game-character-database](https://github.com/opengamehq/game-character-database) | github | 196★ / 8天 | Free game character database: 2,375 original 3D characters,  | 免费角色数据库提供 GLB/FBX、绑骨动画及 MCP/CLI/API，可接 Unity 做快速原型或 NPC 占位；值得试接一条链路，但商用前必须核查授权、拓扑、骨骼和移动端面数。 |
| 169.32 | [cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista) | github | 259★ / 13天 | ☕ Pixel Barista — Curated compilation of independent studio- | nb3 作者的像素资产 skill 精选合集，不是引擎工具本体；适合快速查漏 AI 像素资产管线，若已关注 nb3 则不必深读。 |
| 151.0 | [PandhuWibowo/asia-3d-assets](https://github.com/PandhuWibowo/asia-3d-assets) | github | 151★ / 5天 | Free 3D assets of everyday Indonesia: ojol riders, motorbike | 印尼日常题材低模 GLB 资产库，覆盖摩托骑手、摊位等并可导入 Unity；做对应题材原型可省美术时间，但需先查授权、材质与 LOD。 |
| 144.99 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 612★ / 38天 | Spiffy Asset Studio (formerly Game Asset Studio): free, open | 本地开源 2D 资产工作室，整合精灵、动画、自动铺图、法线光照、音频及 127 个 MCP 工具并支持 Unity 导出；功能很广，值得先看 demo 与导出结构，再决定是否承担部署成本。 |
| 129.28 | [LucasLuchetta/GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) | github | 365★ / 24天 | Game-ready 3D models written as code by AI agents. No image  | 让 AI agent 用代码生成 game-ready 3D 模型，不依赖 Blender 或 GPU；对 Unity 的价值是可重复、可 diff 的资产生产，值得检查拓扑、材质与导出格式。 |
| 98.35 | [csdjk/LcL-SilkAndShade](https://github.com/csdjk/LcL-SilkAndShade) | github | 281★ / 20天 | 丝与影 · Unity URP 风格化角色渲染与实时织物交互。包含卡通光照、拉伸与撕裂、飘带模拟和独立织物预览工具。 | Unity URP 风格化角色渲染与实时织物交互，含卡通光照、拉伸撕裂、飘带和预览工具；与 URP/性能最对口，值得直接跑示例并检查移动端 GPU/CPU 开销。 |
| 97.69 | [erkamyaman/rea-games](https://github.com/erkamyaman/rea-games) | github | 977★ / 35天 | Reverse-engineer any game, rebuild it in any engine (web, Ru | 把游戏行为整理成开放的 GAME.md，再重建并逐帧验证一致性；可借鉴为自有 Unity 项目的 AI 行为回归工作流，但不应拿它无授权复制商业游戏。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
