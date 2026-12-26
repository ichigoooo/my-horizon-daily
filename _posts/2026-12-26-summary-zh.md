---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 154 条内容中筛选出 4 条重要资讯。

---

**AI 与 Agent 工程**
1. [MCP Servers v2.10.0 发布：mcp-server-git 修复凭据泄漏，Python 需 3.11+](#item-ai-agent-eng-1) ⭐️ 7.5/10
2. [团队开源 Rust 游戏引擎 OP Nova · 星启，主打 AI Native 工作流](#item-ai-agent-eng-2) ⭐️ 7.5/10

**技术美术 / 视觉 / 硬件**
1. [用同一套水体着色器滑块做出 9 种风格化水面（附 three.js 源码）](#item-ta-visual-hw-1) ⭐️ 8.6/10
2. [Blender 气态模拟转像素火焰 VFX：用于 Godot 2D 格斗游戏的管线](#item-ta-visual-hw-2) ⭐️ 8.5/10

---

## AI 与 Agent 工程

<a id="item-ai-agent-eng-1"></a>
### [MCP Servers v2.10.0 发布：mcp-server-git 修复凭据泄漏，Python 需 3.11+](https://github.com/modelcontextprotocol/servers/releases/tag/v2.10.0) ⭐️ 7.5/10

官方 MCP servers 仓库发布 v2.10.0，\`@modelcontextprotocol/server-everything\` 2.5.1、\`server-filesystem\` 2.6.0 以及 \`mcp-server-fetch\`、\`mcp-server-git\`、\`mcp-server-time\` 的 2026.12.25 版本均已发布。核心是一处安全修复：\`mcp-server-git\` 通过其他工具或 prompt 透传 Git 原始错误信息时，会把远程 URL（username/query/fragment 中的 token）一并回给模型，现已对所有错误信息统一脱敏（GHSA-wmqp-mjqx-wrvr）。代价是 URL 带 query 或 fragment 时，其后的报错内容也会被一并屏蔽，部分错误丢失原因。

github · cliffhall · 12月25日 23:44

**「可操作建议」** 若使用 \`mcp-server-git\`，请升级到 2026.12.25（受影响至 2026.12.18）；注意该版本及 \`mcp-server-time\` 要求 Python ≥3.11，Python 3.10 上 pip 会继续安装旧版（即仍带漏洞），需升级 Python 或改用 \`uvx\` 让其自行拉取合适解释器。filesystem 2.6.0 值得同步升级：整文件文本读取上限 4 MiB、\`move\_file\` 拒绝源为 symlink、\`edit\_file\` 空 oldText 报错、以及修复混用 tab/空格时的缩进倍增问题。

**「其他改动」** 另有 \`server-everything\` 将 2025 版 HTTP 会话绑定到初始化的 principal，git 工具修了 \`git\_checkout\` 把名字当路径、\`git\_reset\` 结束进行中的 merge/cherry-pick/revert、\`git\_create\_branch\` 校验分支名等行为问题；依赖侧将 MCP TypeScript SDK 升至 2.6.0、TypeScript 升至 7、MCP Python SDK 升至 2.4.1，并覆盖 hono 至 ^4.13.26（GHSA-fchq-xxfc-3c5m）。

**标签**: `#MCP`, `#安全修复`, `#开源发布`, `#MCP Servers`, `#Python`, `#Node.js`, `#Git 工具`

---

<a id="item-ai-agent-eng-2"></a>
### [团队开源 Rust 游戏引擎 OP Nova · 星启，主打 AI Native 工作流](https://twitter.com/FiniYang/status/tweet-2136751049180598738) ⭐️ 7.5/10

团队开源了 Rust 编写的 AI Native 游戏引擎 OP Nova · 星启，与 OP Studio 共用自研 Jian UI 框架，基于 MIT 许可。团队自测在同一 M2 Pro、1080p、Metal 环境中运行三轮，仅测 3D 绘制与读回：Nova 平均 180.6 FPS、CPU 占用 26.3%，Godot 4.7.2 平均 136 FPS、CPU 占用 39.3%，帧率高 32.8%。支持 2D/3D 单人回合制，并演示用一份回合制工程在一台 Mac 上导出 Windows、macOS、Linux、Android、iOS、Web 和微信小程序 7 个平台。

twitter · Fini.Yang · 12月26日 09:08

**「实用建议」** 值得关注的是编辑器与 AI 共用同一工程的工作流设计：人用 OP Studio 编辑，Codex 通过 CLI 和 MCP 操作同一份工程并调用引擎跑测试，作者举例 Codex 将大招伤害从 48 逐档试到 0 并给出 18 回合通关打法，可用于借鉴「让 Agent 自跑验证而非人肉当测试员」的工程组织方式。性能数据是团队单场景自测、缺乏第三方复现，若将其纳入选型需先自行验证。

**标签**: `#开源`, `#游戏引擎`, `#Rust`, `#MCP`, `#AI Agent 工作流`, `#性能基准`, `#MIT 许可`, `#Codex`

---

## 技术美术 / 视觉 / 硬件

<a id="item-ta-visual-hw-1"></a>
### [用同一套水体着色器滑块做出 9 种风格化水面（附 three.js 源码）](https://twitter.com/wobsobby/status/tweet-2136602682790215971) ⭐️ 8.6/10

作者 demo 全部风格化水面都来自同一套 three.js 水面着色器，只是滑块参数不同。他延续第一期对写实水面的讲解，逐一说明每个参数控制什么、往哪调以增强或减弱效果，然后把“写实向”参数调低、再调高新参数（比如 surface caustics、contour lines、emission、pixel size）来塑造风格，并给出卡通、浮世绘、像素、生物荧光、合成波、熔岩、冰、沼泽等配方式参数组合。

twitter · david · 12月25日 23:19

**「工程实践价值」** 这套“效果到参数名”的映射表可以直接用来向 AI 编程助手描述需求，比如让它降低 reflection/surface normals 并提高 surface caustics 来做卡通水面；demo 还提供更多可拖动的参数，并且源码与演示都可运行，便于复现和改动。作者提醒：如果水面效果不对，先调低某个参数，不要急着新增效果。

**标签**: `#shader`, `#water shader`, `#stylized rendering`, `#three.js`, `#gamedev`, `#tutorial`, `#real-time rendering`

---

<a id="item-ta-visual-hw-2"></a>
### [Blender 气态模拟转像素火焰 VFX：用于 Godot 2D 格斗游戏的管线](https://twitter.com/EntAbstract/status/tweet-2136683470520770666) ⭐️ 8.5/10

独立开发者分享了为 2D 格斗游戏角色 Neireo 制作火焰特效的完整流程：在 Blender 中用 7 个球体排成环并驱动气体模拟，用两组湍流场塑造火焰并撕裂焰尖，烘焙后去掉起始段并混合成 24 帧无缝循环，再缩小到像素分辨率并只保留热度通道。最后用 10 色色板和抖动将其输出为像素风火焰，并让 EX 角色的蓝色火焰直接复用同一套帧序列；在 Godot 中把火焰绑定到拳脚上，覆盖全部 435 张精灵，同时让火光投射到地面、墙面和对手身上。

twitter · AbstractEnt · 12月26日 04:40

**「复用要点」** 值得借鉴的思路是：先用真实流体模拟生成动态效果，再降采样并只保留热度通道，然后配合固定色板和抖动做风格化。这样一套循环帧即可换色，生成多个变体（例如从普通火到蓝火），不必重跑模拟。代价在于，需要手动裁切并混合首尾切片，以保证 24 帧循环无缝衔接；同时要逐帧挂载到 435 张精灵上，并处理动画攻击判定与多光源叠加，使逐帧对齐和光照一致性成为主要工作量。

**标签**: `#VFX`, `#Blender`, `#Godot`, `#像素艺术`, `#游戏开发日志`, `#风格化渲染`, `#粒子/流体模拟`, `#2D格斗游戏`

---
{% endraw %}
