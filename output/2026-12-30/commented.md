# 游戏开发技术雷达 · 2026-12-30（LLM 点评版）

> 采集于 2026-12-30 10:24 (UTC+8)。reddit/Unity 论坛/GamesIndustry 照常 403，已跳过，不影响主榜；今日原始候选 275 条。

**今日看点**

1. **`opengamehq/game-character-database` 首次进入 Top20（第 17）**：提供 2,375 个绑骨带动画的 3D 角色、GLB/FBX 与 MCP/CLI/API，Unity 原型可直接试接，但授权和资产质量需先抽查。
2. **nb3-pixel-craft 2050→2185★，单日 +135**：仍是今日有效项目中涨星最快者，像素角色到场景道具的一体化 AI 资产工作流持续升温。
3. **opengame 7967→8056★，突破 8000★**：Unity/小游戏/playable ads 的 agent 工作流继续霸榜，但商业落地前仍应核查真实导出链路，而非只看宣传。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 2843.28 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 8056★ / 34天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成“AI 游戏工作室”，支持 Unity/UE、微信/抖音小游戏与 playable ads；方向高度对口，但宣传口径很猛，值得花 5 分钟核查代码和实际导出链路。 |
| 590.17 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d) | github | 3288★ / 39天 | ply2d: zero-WebGL 2.5D pixel-art engine (6.9 KiB gzip), mode | 零 WebGL 的 2.5D 像素引擎，6.9 KiB gzip，带模型导入、React 组件、引擎适配器和 coding-agent skill；Unity 开发者可借鉴其轻量渲染与资产管线。 |
| 479.18 | [HarukiExplorer/TsubuNova](https://github.com/HarukiExplorer/TsubuNova) | github | 516★ / 14天 | An open-source 3D VFX editor that runs offline in your brows | 浏览器离线粒子与 shader VFX 编辑器，可导出 Unity/UE/Godot 或 PNG flipbook；值得花 5 分钟验证导出效果和手游性能，而不是只看编辑器演示。 |
| 341.4 | [cayden970207/nb3-pixel-craft](https://github.com/cayden970207/nb3-pixel-craft) | github | 2185★ / 16天 | Make a pixel-art game even if you can't draw: characters, pe | AI 像素资产 skill 已覆盖角色、宠物、场景、道具和服装，附 CC0 多方向模特与精灵表工具；做像素卡牌或 2D 手游可直接小批量试产，但需检查风格一致性。 |
| 336.88 | [Serion89/gamedev](https://github.com/Serion89/gamedev) | github | 245★ / 4天 | Claude Code skill that improves how a game looks, moves, sou | 给 Claude Code 的游戏画面、动作、声音与性能 skill，已测 Unity/Godot；规则能否转为可执行检查比涨星更重要，值得和 gamedev-craft 对照取舍。 |
| 311.76 | [DeadInternetStudios/unslop-godot](https://github.com/DeadInternetStudios/unslop-godot) | github | 1351★ / 26天 | Find broken GDScript and scene connections in Godot 4. Test  | Godot 4 的 GDScript/场景连接静态检查与 AI 修复沙盒；Unity 日常用不上，但“先复制工程再让 agent 排错”的工作流值得趋势级关注。 |
| 270.69 | [ndragun92/gamedev-craft](https://github.com/ndragun92/gamedev-craft) | github | 464★ / 12天 | Practical game development skills and guidelines for AI codi | 把真实游戏出货经验整理成 Claude Code/Codex 可用的 skills 与规范，覆盖 game feel、playtesting、性能；适合校正 AI 生成游戏代码的默认习惯。 |
| 182.75 | [cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista) | github | 258★ / 12天 | ☕ Pixel Barista — Curated compilation of independent studio- | nb3 作者的像素资产 skill 精选合集，不是引擎工具本体；适合快速查漏 AI 像素资产管线，若已关注 nb3 则不必深读。 |
| 174.87 | [opengamehq/game-character-database](https://github.com/opengamehq/game-character-database) | github | 136★ / 7天 | Free game character database: 2,375 original 3D characters,  | 免费角色数据库提供 GLB/FBX、绑骨动画及 MCP/CLI/API，可接 Unity 做快速原型或 NPC 占位；值得试接一条链路，但商用前必须核查授权、拓扑、骨骼和移动端面数。 |
| 148.14 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 609★ / 37天 | Spiffy Asset Studio (formerly Game Asset Studio): free, open | 本地开源 2D 资产工作室，整合精灵、动画、自动铺图、法线光照、音频及 127 个 MCP 工具并支持 Unity 导出；功能很广，值得先看 demo 与导出结构，再决定是否承担部署成本。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
