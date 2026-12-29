# 游戏开发技术雷达 · 2026-12-29（LLM 点评版）

> 采集于 2026-12-29 10:23 (UTC+8)。reddit/Unity 论坛/GamesIndustry 照常 403，已跳过，不影响主榜；今日原始候选 276 条。

**今日看点**

1. **nb3-pixel-craft 1946→2050★，单日 +104 并突破 2000★**：角色、宠物、地点、道具与服装的一体化像素资产工作流仍在快速获得关注。
2. **TsubuNova 475→497★，Serion89/gamedev 196→225★**：AI 辅助 VFX 制作与游戏开发 agent 规则持续升温，Unity 导出质量和规则可执行性值得对照验证。
3. **今日 Top20 唯一新面孔 `unity-sentis` 是 SEO 克隆，已剔除**：昨日 URP impostor 工具被挤到第 21，今日没有新的有效项目入榜，保留 10 条。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 2897.04 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 7967★ / 33天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成“AI 游戏工作室”，支持 Unity/UE、微信/抖音小游戏与 playable ads；方向高度对口，但宣传口径很猛，值得花 5 分钟核查代码和实际导出链路。 |
| 600.88 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d) | github | 3262★ / 38天 | ply2d: zero-WebGL 2.5D pixel-art engine (6.9 KiB gzip), mode | 零 WebGL 的 2.5D 像素引擎，6.9 KiB gzip，带模型导入、React 组件、引擎适配器和 coding-agent skill；Unity 开发者可借鉴其轻量渲染与资产管线。 |
| 496.99 | [HarukiExplorer/TsubuNova](https://github.com/HarukiExplorer/TsubuNova) | github | 497★ / 13天 | An open-source 3D VFX editor that runs offline in your brows | 浏览器离线粒子与 shader VFX 编辑器，可导出 Unity/UE/Godot 或 PNG flipbook；值得花 5 分钟验证导出效果和手游性能，而不是只看编辑器演示。 |
| 412.5 | [Serion89/gamedev](https://github.com/Serion89/gamedev) | github | 225★ / 3天 | Claude Code skill that improves how a game looks, moves, sou | 给 Claude Code 的游戏画面、动作、声音与性能 skill，已测 Unity/Godot；规则能否转为可执行检查比涨星更重要，值得和 gamedev-craft 对照取舍。 |
| 341.67 | [cayden970207/nb3-pixel-craft](https://github.com/cayden970207/nb3-pixel-craft) | github | 2050★ / 15天 | Make a pixel-art game even if you can't draw: characters, pe | AI 像素资产 skill 已覆盖角色、宠物、场景、道具和服装，附 CC0 多方向模特与精灵表工具；做像素卡牌或 2D 手游可直接小批量试产，但需检查风格一致性。 |
| 324.0 | [DeadInternetStudios/unslop-godot](https://github.com/DeadInternetStudios/unslop-godot) | github | 1350★ / 25天 | Find broken GDScript and scene connections in Godot 4. Test  | Godot 4 的 GDScript/场景连接静态检查与 AI 修复沙盒；Unity 日常用不上，但“先复制工程再让 agent 排错”的工作流值得趋势级关注。 |
| 291.48 | [ndragun92/gamedev-craft](https://github.com/ndragun92/gamedev-craft) | github | 458★ / 11天 | Practical game development skills and guidelines for AI codi | 把真实游戏出货经验整理成 Claude Code/Codex 可用的 skills 与规范，覆盖 game feel、playtesting、性能；适合校正 AI 生成游戏代码的默认习惯。 |
| 197.79 | [cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista) | github | 256★ / 11天 | ☕ Pixel Barista — Curated compilation of independent studio- | nb3 作者的像素资产 skill 精选合集，不是引擎工具本体；适合快速查漏 AI 像素资产管线，若已关注 nb3 则不必深读。 |
| 150.48 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 602★ / 36天 | Spiffy Asset Studio (formerly Game Asset Studio): free, open | 本地开源 2D 资产工作室，整合精灵、动画、自动铺图、法线光照、音频及 127 个 MCP 工具并支持 Unity 导出；功能很广，值得先看 demo 与导出结构，再决定是否承担部署成本。 |
| 130.22 | [LucasLuchetta/GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) | github | 337★ / 22天 | Game-ready 3D models written as code by AI agents. No image  | 让 AI agent 用代码生成 game-ready 3D 模型，不依赖 Blender 或 GPU；对 Unity 的价值是可重复、可 diff 的资产生产，值得检查拓扑、材质与导出格式。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
