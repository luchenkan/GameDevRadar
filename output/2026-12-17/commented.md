# 游戏开发技术雷达 · 2026-12-17（LLM 点评版·补录）

> 原始采集于 2026-12-17 14:37 (UTC+8)，点评版次日补录，未生成配图。评分 = 热度增速 × 个人画像相关度，仅供每日速览。

**今日看点**

1. **nb3-pixel-character-craft 980★ 逼近千星**，guizang-game-skill 600★ 破 600——skill 化工作流双里程碑。
2. **新上 DeadInternetStudios/unslop-godot（388★/13天）**：Godot 4 坏 GDScript/场景连接排查测试工具，趋势级。
3. **Cabbird 1000★ 灰色家族破千照剔**；polybrush 冒名 SEO 仓续涨照剔；opengame 7073★ 破 7000 观察不背书。

| 评分 | 项目 / 话题 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 4041.72 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 7073★ / 21天 | The Super Game Agent — ship your first $100K game with AI. U | 把 20+ coding agent 编成"AI 游戏工作室"，直发微信/抖音小游戏；破 7000★，方向对口但投放痕迹未消，先看代码再下结论。 |
| 612.5 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | github | 980★ / 4天 | Open-source Nano Banana 3 Agent Skill for true-pixel 2D game | Nano Banana 3 真像素角色 skill：12 风格模板 + CC0 双骨 IK 8 向等距/4 向俯视模特 + 无损网格提取与镜像组表；逼近千星，做像素风卡牌/SLG 的直接上手。 |
| 179.1 | [DeadInternetStudios/unslop-godot](https://github.com/DeadInternetStudios/unslop-godot) | github | 388★ / 13天 | Find broken GDScript and scene connections in Godot 4. Test  | Godot 4 坏 GDScript/场景连接排查与测试工具；引擎不对口，但"AI 生成代码的自动排错"思路对 Unity 侧同样有启发，趋势级。 |
| 161.28 | [JaySpiffy/GameAssetStudio](https://github.com/JaySpiffy/GameAssetStudio) | github | 430★ / 24天 | Spiffy Asset Studio (formerly Game Asset Studio): free, open | 本地 2D 资产工作室（更名 Spiffy）：精灵、4/8 向 Wan2.2 动画、47-tile 自动铺图、法线光照、音频，附 126 个 MCP 工具；做 2D 的值得拆。 |
| 110.55 | [mifsopo1/MifBlender](https://github.com/mifsopo1/MifBlender) | github | 372★ / 37天 | Free Blender MCP server and add-on: 741 typed tools for AI-a | Blender MCP 服务器+插件：741 个强类型工具覆盖建模/雕刻/绑定/动画/渲染；DCC AI 化又一落点，TA 可试。 |
| 106.35 | [Garume/MeatMotion](https://github.com/Garume/MeatMotion) | github | 156★ / 11天 | Fast, seekable tweens and sequences for Unity 6.3+, with a L | Unity 6.3+ 高性能可寻址 tween/sequence 库：LitMotion 兼容 API、Burst/Jobs、UPM+MIT；做卡牌 UI 动效/界面过场的直接上手。 |
| 93.31 | [wrong-nebula/bonedry](https://github.com/wrong-nebula/bonedry) | github | 160★ / 12天 | Pure-Rust (Native + WASM) headless rigging, kinematics & pro | 纯 Rust 无头骨骼绑定/运动学/程序化动画引擎，Native+WASM 双端、面向 AI agent；TA/程序化动画管线值得翻，Unity 侧需自桥接。 |
| 87.5 | [csdjk/LcL-SilkAndShade](https://github.com/csdjk/LcL-SilkAndShade) | github | 75★ / 6天 | 丝与影 · Unity URP 风格化角色渲染与实时织物交互。包含卡通光照、拉伸与撕裂、飘带模拟和独立织物预览工具。 | Unity URP 风格化角色渲染 + 实时织物交互：卡通光照、拉伸撕裂、飘带模拟附独立预览工具；做角色渲染/布料表现的正中 URP 画像。 |
| 83.2 | [LucasLuchetta/GeoMeshy](https://github.com/LucasLuchetta/GeoMeshy) | github | 208★ / 10天 | Game-ready 3D models written as code by AI agents. No image  | AI agent 纯代码写 game-ready 3D 模型：无图像/3D 生成器、无 Blender、无 GPU；"代码即资产"路线新样本，资产管线 AI 化值得翻。 |
| 81.0 | [PHUMWIWAT/3d-inflate](https://github.com/PHUMWIWAT/3d-inflate) | github | 81★ / 10天 | AI agent skill (SKILL.md) that turns PNG images and procedur | agent skill 把 PNG/程序化模型变成低模 game-ready 资产（Blender+Sollumz 导出、PBR、粒子）；面向 FiveM/GTA mod，平台不对口但"图到资产"的 skill 编排可借鉴。 |
| 61.44 | [gameautoresearch/gameautoresearch.github.io](https://github.com/gameautoresearch/gameautoresearch.github.io) | github | 512★ / 25天 | Game Autoresearch Bench measures how well AI agents train ga | 测 AI agent 在算力预算内训练游戏策略的基准；偏研究向，但作为游戏 AI agent 能力标尺值得扫一眼，趋势级。 |
| 59.99 | [op7418/guizang-game-skill](https://github.com/op7418/guizang-game-skill) | github | 600★ / 35天 | 歸藏 Game Skill：让 AI 从零做出能在浏览器里玩的 3D 动作游戏，附可玩演示《雾锁山门》。Agent sk | 歸藏出品的 agent skill：three.js 单 HTML + AI 素材直出可玩 3D 动作游戏，破 600★；"从零到可玩"的 skill 编排是 AI 工作流最强样板，必拆。 |
| 56.48 | [francosae/maneki-vfx](https://github.com/francosae/maneki-vfx) | github | 128★ / 17天 | Game VFX for Godot 4, written as JSON that compiles to GLSL. | Godot 4 特效即 JSON、编译出 GLSL；"特效即数据"的 DSL 思路对 Unity 侧特效管线也有启发，趋势级。 |

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
