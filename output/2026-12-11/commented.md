# 游戏开发技术雷达 · 2026-12-11（LLM 点评版）

> 采集于 2026-12-11 10:23 (UTC+8)。reddit/Unity 论坛照常 403，已跳过，不影响主榜；今日原始候选 316 条。

**今日看点**

1. **今日最佳 csdjk/LcL-SilkAndShade**：Unity URP 风格化角色渲染 + 实时织物交互（卡通光照/拉伸撕裂/飘带模拟/独立预览工具），9★ 新仓正中 URP 画像。
2. **MifBlender 320★、GameAssetStudio 308★ 双双破 300**，GeoMeshy 155★ 持续翻倍节奏——MCP/代码即资产管线热度不减。
3. **r2modman-Enhanced 新号单日 470★ 疑似刷量**，上榜即剔；Cabbird 651★ 灰色家族继续涨；opengame 6616★ 日增收窄至约 130。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 / 话题 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 5292.84 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 6616★ / 15天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成"AI 游戏工作室"，直发微信/抖音小游戏；十五日 6616★、日增收窄，方向对口但投放痕迹未消，先看代码再下结论。 |
| 241.5 | [Garume/MeatMotion](https://github.com/Garume/MeatMotion) | github | 161★ / 5天 | Fast, seekable tweens and sequences for Unity 6.3+, with a L | Unity 6.3+ 高性能可寻址 tween/sequence 库：LitMotion 兼容 API、Burst/Jobs、UPM+MIT；做卡牌 UI 动效/界面过场的直接上手。 |
| 155.0 | [LucasLuchetta/GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) | github | 155★ / 4天 | Game-ready 3D models written as code by AI agents. No image  | AI agent 纯代码写 game-ready 3D 模型：无图像/3D 生成器、无 Blender、无 GPU；四日 155★，"代码即资产"路线新样本。 |
| 119.77 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 308★ / 18天 | Open-source local 2D game asset studio — sprites, 4/8-dir Wa | 本地 2D 资产工作室：精灵、4/8 向 Wan2.2 动画、47-tile 自动铺图、法线光照、音频，附 126 个 MCP 工具；破 300★，做 2D 的值得拆。 |
| 113.52 | [mifsopo1/MifBlender](https://github.com/mifsopo1/MifBlender) | github | 320★ / 31天 | Free Blender MCP server and add-on: 741 typed tools for AI-a | Blender MCP 服务器+插件：741 个强类型工具覆盖建模/雕刻/绑定/动画/渲染，破 300★；DCC AI 化又一落点，TA 可试。 |
| 109.69 | [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) | github | 94★ / 6天 | Pure-Rust (Native + WASM) headless rigging, kinematics & pro | 纯 Rust 无头骨骼绑定/运动学/程序化动画引擎，Native+WASM 双端、面向 AI agent；TA/程序化动画管线值得翻，Unity 侧需自桥接。 |
| 83.82 | [gameautoresearch/gameautoresearch.github.io](https://github.com/gameautoresearch/gameautoresearch.github.io) | github | 503★ / 18天 | Game Autoresearch Bench measures how well AI agents train ga | 测 AI agent 在算力预算内训练游戏策略的基准；偏研究向，但作为游戏 AI agent 能力标尺值得扫一眼，趋势级。 |
| 81.15 | [francosae/maneki-vfx](https://github.com/francosae/maneki-vfx) | github | 119★ / 11天 | Game VFX for Godot 4, written as JSON that compiles to GLSL. | Godot 4 特效即 JSON、编译出 GLSL；"特效即数据"的 DSL 思路对 Unity 侧特效管线也有启发，趋势级。 |
| 69.75 | [op7418/guizang-game-skill](https://github.com/op7418/guizang-game-skill) | github | 578★ / 29天 | 歸藏 Game Skill：让 AI 从零做出能在浏览器里玩的 3D 动作游戏，附可玩演示《雾锁山门》。Agent sk | 歸藏出品的 agent skill：three.js 单 HTML + AI 素材直出可玩 3D 动作游戏；"从零到可玩"的 skill 编排是 AI 工作流最强样板，必拆。 |
| 65.52 | [brenpoly/CardboardXR](https://github.com/brenpoly/CardboardXR) | github | 393★ / 42天 | Mobile VR with 6DoF head tracking, passthrough and hand trac | 用 ARCore/ARKit 给手机 VR 补 6DoF/透视/手势的 Unity 插件；做 XR 玩法验证不用再等 Quest，移动端原型利器。 |
| 63.0 | [csdjk/LcL-SilkAndShade](https://github.com/csdjk/LcL-SilkAndShade) | github | 9★ / 1天 | 丝与影 · Unity URP 风格化角色渲染与实时织物交互。包含卡通光照、拉伸与撕裂、飘带模拟和独立织物预览工具。 | Unity URP 风格化角色渲染 + 实时织物交互：卡通光照、拉伸撕裂、飘带模拟附独立预览工具；做角色渲染/布料表现的正中 URP 画像，今日最佳。 |
| 60.0 | [Yothuba3/unity-led-gi](https://github.com/Yothuba3/unity-led-gi) | github | 48★ / 4天 | Lightweight GI from LED video panels for Unity URP: tile ave | URP 下 LED 视频面板轻量 GI：tile 均值×烘焙权重→L1 SH volume，含 per-panel 阴影与屏幕空间 shadow mask/雾；虚拟制片/LED 场景打光正中 URP 画像。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
