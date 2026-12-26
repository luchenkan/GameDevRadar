# 游戏开发技术雷达 · 2026-12-26（LLM 点评版）

> 采集于 2026-12-26 10:23 (UTC+8)。reddit/Unity 论坛/GamesIndustry 照常 403，已跳过，不影响主榜；今日原始候选 280 条。

**今日看点**

1. **TsubuNova 359→431★（+72）连续第二天领涨有效项目**，评分 560.3 已逼近 ply2d；Unity 可导出的离线 VFX 工作流仍是首选试玩项。
2. **opengame +93 到 7745★，nb3 +94 到 1785★，gamedev-craft +43 到 403★**；AI 游戏生成、像素角色与开发规范三条 skill 线继续同步增长。
3. **Top20 无新面孔，但第 21 名出现新工具**：[Rare-Works/game-assets](https://github.com/Rare-Works/game-assets) 以 108 分仅差 2.14 分落榜，MCP 搜 CC0/CC-BY 资产、自动写署名并直放 Unity 场景，值得明日跟踪。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 / 话题 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 3098.04 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 7745★ / 30天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成“AI 游戏工作室”，支持 Unity/UE、微信/抖音小游戏与 playable ads；方向高度对口，但宣传口径很猛，值得花 5 分钟核查代码和实际导出链路。 |
| 630.63 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d) | github | 3153★ / 35天 | ply2d: zero-WebGL 2.5D pixel-art engine (6.9 KiB gzip), mode | 零 WebGL 的 2.5D 像素引擎，6.9 KiB gzip，带模型导入、React 组件、引擎适配器和 coding-agent skill；Unity 开发者可借鉴其轻量渲染与资产管线。 |
| 560.3 | [HarukiExplorer/TsubuNova](https://github.com/HarukiExplorer/TsubuNova) | github | 431★ / 10天 | An open-source 3D VFX editor that runs offline in your brows | 浏览器离线 3D VFX 编辑器，粒子+shader 可导出 Unity/UE/Godot 或 PNG flipbook，支持可选 MCP；连续两日高增，值得优先试导出质量与移动端可用性。 |
| 371.88 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | github | 1785★ / 12天 | Open-source Nano Banana 3 Agent Skill for true-pixel 2D game | Nano Banana 3 真像素角色 skill，含 12 套风格、CC0 双骨 IK 多方向模特、无损网格提取与自动镜像组表；做像素卡牌/SLG 角色可直接试产。 |
| 367.38 | [DeadInternetStudios/unslop-godot](https://github.com/DeadInternetStudios/unslop-godot) | github | 1347★ / 22天 | Find broken GDScript and scene connections in Godot 4. Test  | Godot 4 的 GDScript/场景连接静态检查与 AI 修复沙盒；Unity 日常用不上，但“先复制工程再让 agent 排错”的工作流值得趋势级关注。 |
| 352.66 | [ndragun92/gamedev-craft](https://github.com/ndragun92/gamedev-craft) | github | 403★ / 8天 | Practical game development skills and guidelines for AI codi | 把真实游戏出货经验整理成 Claude Code/Codex 可用的 skills 与规范，覆盖 game feel、playtesting、性能；适合校正 AI 生成游戏代码的默认习惯。 |
| 262.48 | [cayden970207/pixel-barista](https://github.com/cayden970207/pixel-barista) | github | 247★ / 8天 | ☕ Pixel Barista — Curated compilation of independent studio- | nb3 作者的像素资产 skill 精选合集，覆盖角色、等距场景、2.5D 水面与分层；不是引擎工具本体，但作为 AI 像素工作流导航值得收藏。 |
| 153.81 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 564★ / 33天 | Spiffy Asset Studio (formerly Game Asset Studio): free, open | 本地开源 2D 资产工作室（现名 Spiffy），整合精灵、Wan 2.2 动画、自动铺图、法线光照、音频及 127 个 MCP 工具，支持 Unity 导出；值得检查部署成本与资产质量。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
