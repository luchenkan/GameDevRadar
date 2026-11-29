# 游戏开发技术雷达 · 2026-11-29（LLM 点评版）

> 采集于 2026-11-29 10:23 (UTC+8)。reddit/Unity 论坛照常 403，已跳过，不影响主榜；今日原始候选 310 条。

**今日看点**

1. **opengame 三日破 3000★**，投放节奏未减，仍列观察不背书；同赛道新上 sfx-skill（56★/6天）——游戏音效环节也开始 agent skill 化。
2. **CyberAgent《Unity Performance Tuning Tips 2026》回榜**（58★/24天）——一线手游厂商性能实战、含简中，正中画像，没看过的今天补上。
3. **灰色/刷量仓持续在榜**：rea-games、GFLFC 解密、cat 家族、BioSignal-RL、nier 移植、TotK 重编译，继续全剔。

![候选评分 Top10](chart-score.png)

| 评分 | 项目 / 话题 | 来源 | 信号 | 简介 | 点评 |
|---|---|---|---|---|---|
| 14004.62 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | github | 3001★ / 3天 | The Super Game Agent — the Unity & Unreal for AI agents, wit | 把 20+ coding agent 编成"AI 游戏工作室"，three.js 出 3D/小游戏直发微信/抖音/Telegram；三日 3000★ 投放痕迹重，方向对口但先看代码再下结论。 |
| 258.7 | [cranebeaker/coop-anything](https://github.com/cranebeaker/coop-anything) | github | 2225★ / 43天 | Co-op Anything: point your AI agent at any single-player gam | AI 逆向单机游戏加联机的 MCP，横盘第十三日仍微涨；存量玩法改造思路启发极大，商用注意版权边界。 |
| 108.92 | [op7418/guizang-game-skill](https://github.com/op7418/guizang-game-skill) | github | 529★ / 17天 | 歸藏 Game Skill：让 AI 从零做出能在浏览器里玩的 3D 动作游戏，附可玩演示《雾锁山门》。Agent sk | 歸藏出品的 agent skill：three.js 单 HTML + AI 素材直出可玩 3D 动作游戏；"从零到可玩"的 skill 编排是 AI 工作流最强样板，必拆。 |
| 86.8 | [brenpoly/CardboardXR](https://github.com/brenpoly/CardboardXR) | github | 372★ / 30天 | Mobile VR with 6DoF head tracking, passthrough and hand trac | 用 ARCore/ARKit 给手机 VR 补 6DoF/透视/手势的 Unity 插件；做 XR 玩法验证不用再等 Quest，移动端原型利器。 |
| 64.62 | [rtmandreyev/construct](https://github.com/rtmandreyev/construct) | github | 181★ / 35天 | Persistent, editable objects for AI agents: researched part  | 给 AI agent 的持久可编辑对象系统：逐部件研究、来源溯源，可带入游戏/影视/CAD；agent 基础设施新思路，TA/程序化管线值得看。 |
| 53.24 | [LucasJRamos/spritekiln](https://github.com/LucasJRamos/spritekiln) | github | 184★ / 38天 | Animated pixel-art sprites (8-direction top-down or side vie | YAML 写程序化 3D 模型、烘出 8 方向像素精灵动画，专为 coding AI 设计且原生导出 Unity；做像素风卡牌/SLG 的强推。 |
| 51.31 | [owoevan-dev/sfx-skill](https://github.com/owoevan-dev/sfx-skill) | github | 56★ / 6天 | An Agent Skill that designs original sound effects for games | 游戏原创音效设计的 agent skill，补齐"skill 化"工作流的音频环节；商业项目音效仍走专业管线，原型/独立游戏快速出声值得试。 |
| 41.69 | [Zengkailin/parametric-topdown-pixel-architecture](https://github.com/Zengkailin/parametric-topdown-pixel-architecture) | github | 250★ / 33天 | 参数化2D topdown像素建筑 - 把参数化 3D 建筑渲染成 2D 俯视像素图的本地网页工具（Godot hd2d | 参数化 3D 建筑一键烘成 2D 俯视像素素材的网页工具；引擎无关、本地即用，做 topdown 场景的 5 分钟稳赚。 |
| 38.55 | [Wendystar0628/AI-All-Round-Bench](https://github.com/Wendystar0628/AI-All-Round-Bench) | github | 180★ / 35天 | AI全能测评 \| AI All-Round Bench: timed challenge benchmarks for | AI coding agent 限时挑战基准（含游戏 AI、3D/web 应用等 10 类任务）；非游戏工具，但评估手头 agent 实战能力时值得对照，趋势级。 |
| 37.08 | [LumioGames/LGUI](https://github.com/LumioGames/LGUI) | github | 177★ / 43天 | Game UI framework for AI agents, made by LumioGames. Build s | 给 AI agent 用的游戏 UI 框架：浏览器搭界面/逻辑/测试再导出 Unity，FairyGUI/Puerts 技术栈；做 UI 自动化的抓紧试玩。 |
| 33.5 | [tigin-backwards/oni-moono](https://github.com/tigin-backwards/oni-moono) | github | 295★ / 44天 | Oxygen Not Included's Unity layer on the BRUTAL framework, . | ONI 的 Unity 层迁到 BRUTAL + CoreCLR，后期殖民地约 8× 帧率；做性能优化/CoreCLR 迁移的活教材，强推一读。 |
| 33.0 | [EL4CTEO/godot-skills](https://github.com/EL4CTEO/godot-skills) | github | 54★ / 9天 | Godot 4.7 Agent Skills for AI coding agents, based on Godot  | blender-skills 作者的 Godot 版：精确 API 查询 + 安全场景编辑 + 编译检查；引擎不对口但作者实力已验证，趋势级关注其 skill 工程方法。 |
| 27.9 | [Cynthia-wlan9509/offline-game-revival](https://github.com/Cynthia-wlan9509/offline-game-revival) | github | 127★ / 41天 | 🎮 AI agent skill that revives shut-down mobile games as full | 停服手游离线化 skill + 录屏抽帧 OCR 抢救数据的零 token 管线；对自家产品停服资产处理有参考，注意版权边界。 |
| 26.62 | [CyberAgentGameEntertainment/UnityPerformanceTuningTips2026](https://github.com/CyberAgentGameEntertainment/UnityPerformanceTuningTips2026) | github | 58★ / 24天 | Unity Performance Tuning Tips 2026 — practical techniques fr | CyberAgent 一线工程师的 Unity 性能调优实战集：图形/脚本/动画/资源构建/性能分析全覆盖，日英韩简繁中五语；做手游性能的直接收藏。 |

![候选来源构成](chart-sources.png)

---
*由 GameDevRadar 生成 · 画像配置见 profile.json · 觉得哪类多了/少了就改画像, 别忍着*
