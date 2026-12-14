# 游戏开发技术雷达 · 2026-12-14（LLM 点评版）

> 采集于 2026-12-14 10:23 (UTC+8)。reddit/Unity 论坛照常 403，已跳过，不影响主榜；今日原始候选 307 条。

**今日看点**

1. **今日双新对口**：jchart（Unity uGUI 高频实时图表库，101★/5天，卡牌/数据 UI 直接可用）与 nb3-pixel-character-craft（NB3 真像素角色 skill，CC0 骨架+8 向模特，单日 241★ 需观察）。
2. **GeoMeshy 200★ 破 200**、GameAssetStudio 389★（更名 Spiffy Asset Studio）、MifBlender 356★、bonedry 107★——资产管线梯队全线爬坡。
3. **Cabbird 862★ 灰色家族还在涨照剔**；r2modman-Enhanced 470★ 四日零增长坐实刷量；opengame 6839★ 日增约 60 持续熄火。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 / 话题 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 4559.28 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 6839★ / 18天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成"AI 游戏工作室"，直发微信/抖音小游戏；十八日 6839★、日增约 60 持续熄火，方向对口但先看代码再下结论。 |
| 602.5 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | github | 241★ / 1天 | Open-source Nano Banana 3 Agent Skill for true-pixel 2D game | Nano Banana 3 真像素角色 skill：12 风格模板 + CC0 双骨 IK 8 向等距/4 向俯视模特 + 无损网格提取与镜像组表；做像素风卡牌/SLG 的强推，单日 241★ 观察持续性。 |
| 166.68 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 389★ / 21天 | Spiffy Asset Studio (formerly Game Asset Studio): free, open | 本地 2D 资产工作室（更名 Spiffy）：精灵、4/8 向 Wan2.2 动画、47-tile 自动铺图、法线光照、音频，附 126 个 MCP 工具；做 2D 的值得拆。 |
| 149.1 | [Garume/MeatMotion](https://github.com/Garume/MeatMotion) | github | 159★ / 8天 | Fast, seekable tweens and sequences for Unity 6.3+, with a L | Unity 6.3+ 高性能可寻址 tween/sequence 库：LitMotion 兼容 API、Burst/Jobs、UPM+MIT；做卡牌 UI 动效/界面过场的直接上手。 |
| 115.17 | [mifsopo1/MifBlender](https://github.com/mifsopo1/MifBlender) | github | 356★ / 34天 | Free Blender MCP server and add-on: 741 typed tools for AI-a | Blender MCP 服务器+插件：741 个强类型工具覆盖建模/雕刻/绑定/动画/渲染；DCC AI 化又一落点，TA 可试。 |
| 114.28 | [LucasLuchetta/GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) | github | 200★ / 7天 | Game-ready 3D models written as code by AI agents. No image  | AI agent 纯代码写 game-ready 3D 模型：无图像/3D 生成器、无 Blender、无 GPU；一周破 200★，"代码即资产"路线新样本。 |
| 110.0 | [PHUMWIWAT/3d-inflate](https://github.com/PHUMWIWAT/3d-inflate) | github | 77★ / 7天 | AI agent skill (SKILL.md) that turns PNG images and procedur | agent skill 把 PNG/程序化模型变成低模 game-ready 资产（Blender+Sollumz 导出、PBR、粒子）；面向 FiveM/GTA mod，平台不对口但"图到资产"的 skill 编排可借鉴。 |
| 83.23 | [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) | github | 107★ / 9天 | Pure-Rust (Native + WASM) headless rigging, kinematics & pro | 纯 Rust 无头骨骼绑定/运动学/程序化动画引擎，Native+WASM 双端、面向 AI agent；TA/程序化动画管线值得翻，Unity 侧需自桥接。 |
| 72.42 | [gameautoresearch/gameautoresearch.github.io](https://github.com/gameautoresearch/gameautoresearch.github.io) | github | 507★ / 21天 | Game Autoresearch Bench measures how well AI agents train ga | 测 AI agent 在算力预算内训练游戏策略的基准；偏研究向，但作为游戏 AI agent 能力标尺值得扫一眼，趋势级。 |
| 66.45 | [francosae/maneki-vfx](https://github.com/francosae/maneki-vfx) | github | 124★ / 14天 | Game VFX for Godot 4, written as JSON that compiles to GLSL. | Godot 4 特效即 JSON、编译出 GLSL；"特效即数据"的 DSL 思路对 Unity 侧特效管线也有启发，趋势级。 |
| 65.31 | [csdjk/LcL-SilkAndShade](https://github.com/csdjk/LcL-SilkAndShade) | github | 28★ / 3天 | 丝与影 · Unity URP 风格化角色渲染与实时织物交互。包含卡通光照、拉伸与撕裂、飘带模拟和独立织物预览工具。 | Unity URP 风格化角色渲染 + 实时织物交互：卡通光照、拉伸撕裂、飘带模拟附独立预览工具；做角色渲染/布料表现的正中 URP 画像。 |
| 63.77 | [op7418/guizang-game-skill](https://github.com/op7418/guizang-game-skill) | github | 583★ / 32天 | 歸藏 Game Skill：让 AI 从零做出能在浏览器里玩的 3D 动作游戏，附可玩演示《雾锁山门》。Agent sk | 歸藏出品的 agent skill：three.js 单 HTML + AI 素材直出可玩 3D 动作游戏；"从零到可玩"的 skill 编排是 AI 工作流最强样板，必拆。 |
| 60.6 | [jhxrzs/jchart](https://github.com/jhxrzs/jchart) | github | 101★ / 5天 | 面向高频实时数据的开源 Unity uGUI 图表库，兼容 Unity 2019.4 及以上版本，提供折线图、柱状图、饼 | Unity uGUI 高频实时数据图表库：折线/柱状/饼图，兼容 2019.4+；做卡牌/养成数据面板、运营活动图表的直接可用，正中 UI 画像。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
