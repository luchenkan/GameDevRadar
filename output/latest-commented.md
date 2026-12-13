# 游戏开发技术雷达 · 2026-12-13（LLM 点评版）

> 采集于 2026-12-13 10:23 (UTC+8)。reddit/Unity 论坛照常 403，已跳过，不影响主榜；今日原始候选 307 条。

**今日看点**

1. **bonedry 102★ 破百**——无头程序化动画引擎一周破百；GameAssetStudio 375★、MifBlender 340★、GeoMeshy 182★ 管线梯队续涨。
2. **今日无新货上榜**，老面孔稳步爬坡；Cabbird 799★ 灰色家族逼近 800 仍在涨，全剔；r2modman-Enhanced 470★ 三日零增长坐实刷量。
3. **opengame 6777★ 日增仅 60**，投放基本熄火；MeatMotion 159★ 横盘微跌，Unity tween 库进入平淡期。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 / 话题 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 4783.8 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 6777★ / 17天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成"AI 游戏工作室"，直发微信/抖音小游戏；十七日 6777★、日增仅 60，投放基本熄火，方向对口但先看代码再下结论。 |
| 170.33 | [Garume/MeatMotion](https://github.com/Garume/MeatMotion) | github | 159★ / 7天 | Fast, seekable tweens and sequences for Unity 6.3+, with a L | Unity 6.3+ 高性能可寻址 tween/sequence 库：LitMotion 兼容 API、Burst/Jobs、UPM+MIT；做卡牌 UI 动效/界面过场的直接上手。 |
| 131.25 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 375★ / 20天 | Open-source local 2D game asset studio — sprites, 4/8-dir Wa | 本地 2D 资产工作室：精灵、4/8 向 Wan2.2 动画、47-tile 自动铺图、法线光照、音频，附 126 个 MCP 工具；AI 资产管线全家桶，做 2D 的值得拆。 |
| 128.3 | [PHUMWIWAT/3d-inflate](https://github.com/PHUMWIWAT/3d-inflate) | github | 77★ / 6天 | AI agent skill (SKILL.md) that turns PNG images and procedur | agent skill 把 PNG/程序化模型变成低模 game-ready 资产（Blender+Sollumz 导出、PBR、粒子）；面向 FiveM/GTA mod，平台不对口但"图到资产"的 skill 编排可借鉴。 |
| 121.32 | [LucasLuchetta/GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) | github | 182★ / 6天 | Game-ready 3D models written as code by AI agents. No image  | AI agent 纯代码写 game-ready 3D 模型：无图像/3D 生成器、无 Blender、无 GPU；"代码即资产"路线新样本，资产管线 AI 化值得翻。 |
| 113.3 | [mifsopo1/MifBlender](https://github.com/mifsopo1/MifBlender) | github | 340★ / 33天 | Free Blender MCP server and add-on: 741 typed tools for AI-a | Blender MCP 服务器+插件：741 个强类型工具覆盖建模/雕刻/绑定/动画/渲染；DCC AI 化又一落点，TA 可试。 |
| 91.0 | [csdjk/LcL-SilkAndShade](https://github.com/csdjk/LcL-SilkAndShade) | github | 26★ / 2天 | 丝与影 · Unity URP 风格化角色渲染与实时织物交互。包含卡通光照、拉伸与撕裂、飘带模拟和独立织物预览工具。 | Unity URP 风格化角色渲染 + 实时织物交互：卡通光照、拉伸撕裂、飘带模拟附独立预览工具；做角色渲染/布料表现的正中 URP 画像。 |
| 89.25 | [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) | github | 102★ / 8天 | Pure-Rust (Native + WASM) headless rigging, kinematics & pro | 纯 Rust 无头骨骼绑定/运动学/程序化动画引擎，Native+WASM 双端、面向 AI agent；一周破百，TA/程序化动画管线值得翻，Unity 侧需自桥接。 |
| 75.6 | [gameautoresearch/gameautoresearch.github.io](https://github.com/gameautoresearch/gameautoresearch.github.io) | github | 504★ / 20天 | Game Autoresearch Bench measures how well AI agents train ga | 测 AI agent 在算力预算内训练游戏策略的基准；偏研究向，但作为游戏 AI agent 能力标尺值得扫一眼，趋势级。 |
| 71.55 | [francosae/maneki-vfx](https://github.com/francosae/maneki-vfx) | github | 124★ / 13天 | Game VFX for Godot 4, written as JSON that compiles to GLSL. | Godot 4 特效即 JSON、编译出 GLSL；"特效即数据"的 DSL 思路对 Unity 侧特效管线也有启发，趋势级。 |
| 65.83 | [op7418/guizang-game-skill](https://github.com/op7418/guizang-game-skill) | github | 583★ / 31天 | 歸藏 Game Skill：让 AI 从零做出能在浏览器里玩的 3D 动作游戏，附可玩演示《雾锁山门》。Agent sk | 歸藏出品的 agent skill：three.js 单 HTML + AI 素材直出可玩 3D 动作游戏；"从零到可玩"的 skill 编排是 AI 工作流最强样板，必拆。 |
| 41.65 | [Yothuba3/unity-led-gi](https://github.com/Yothuba3/unity-led-gi) | github | 50★ / 6天 | Lightweight GI from LED video panels for Unity URP: tile ave | URP 下 LED 视频面板轻量 GI：tile 均值×烘焙权重→L1 SH volume，含 per-panel 阴影与屏幕空间 shadow mask/雾；虚拟制片/LED 场景打光正中 URP 画像。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
