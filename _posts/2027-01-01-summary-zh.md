---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 197 条内容中筛选出 4 条重要资讯。

---

**AI 与 Agent 工程**
1. [Grok 5 与 River-1-Base：两份罕见的训练算力账本](#item-ai-agent-eng-1) ⭐️ 8.0/10

**自媒体选题素材**
1. [用 Grok 5 做卡牌构筑游戏 Ultora：30+ agent 并行分工、约 90 条消息手动调优，作者直言「没有魔法提示词」](#item-creator-angles-1) ⭐️ 8.2/10

**技术美术 / 视觉 / 硬件**
1. [从概念插画到漫画感 3D 半身像：手绘贴图与可变粗细描边管线](#item-ta-visual-hw-1) ⭐️ 9.0/10
2. [Wet Pixels：用 /pixel 一行命令为像素画叠加实时 3D 光照与风雨](#item-ta-visual-hw-2) ⭐️ 8.5/10

---

## AI 与 Agent 工程

<a id="item-ai-agent-eng-1"></a>
### [Grok 5 与 River-1-Base：两份罕见的训练算力账本](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

2026 年最后一天，SpaceX Super Intelligence 发布闭源 Grok 5：1.8T 参数 looped transformer，100T tokens，在 220,000 块 NVIDIA GPU 上训练 11 天，机架中位功耗达额定 136kW 的 86%，下一代已达 91%。Artificial Analysis 给 60 分，与 Gemini 4 Neon 持平、落后 OpenAI 和 Anthropic 最强模型，但比 Grok 4.7 高 25 分。同日，前 xAI 联创 Igor Babuschkin 的 River 发布开放权重 River-1-Base：2.66T 总参数、52.8B 活跃、1M 上下文，4 人约 60 天在 GB300 上完成，耗 1.38M GB300 GPU 小时，按 $5.45/小时约 $7.5M（稳态速度约 $6M），Hugging Face 权重 5.32TB，许可要求下游模型名称带“River”。

rss · Simon Willison's Weblog · 12月31日 23:33

**「可复用点」** 这些数字可直接当作训练成本与功耗利用率的参照：GB300 机架 86% 额定功耗、大模型训练按 GPU 小时折算成本。River-1-Base 的“名称必须含 River”许可对产品命名有实际约束；目前只有基座权重，Simon 也在等 OpenRouter 上的 instruct 版本。Grok 5 仅经一次 SVG 生成实测，River-1 尚未试用，选型前仍需等独立评测和可复现结果。

**标签**: `#llm-release`, `#open-weights`, `#training-compute`, `#grok`, `#benchmark`, `#cost-analysis`

---

## 自媒体选题素材

<a id="item-creator-angles-1"></a>
### [用 Grok 5 做卡牌构筑游戏 Ultora：30+ agent 并行分工、约 90 条消息手动调优，作者直言「没有魔法提示词」](https://twitter.com/fatih/status/tweet-2138746436816666768) ⭐️ 8.2/10

独立开发者 Fatih Arslan 公开复盘用 Grok 5 在 Godot 中制作卡牌构筑游戏 Ultora：Grok 设计了几乎全部内容（含配乐、美术甚至预告片），30 多个 agent 并行负责战斗、光照、卡牌、平衡、音乐等模块，但作者强调这不是一次性出成品——他靠大约 90 条消息持续纠偏，至今仍未完工。设计上融合 Diablo 2 与 Slay the Spire 的卡牌战斗，并借 Le Guin《地海》的「万物有价」与「知晓历史即拥有力量」设定——读古老石碑解锁新卡；目前只开发第一幕，作者表示即便最终不成可玩作品，也打算把提示词等过程资料全部公开。

twitter · Fatih Arslan · 12月31日 21:17

**「栏目切入」** 【一人造物日志】这条最值得讲的反常识点是：很多人以为「一个 prompt 出游戏」，但当事人自己给出的数字是——30 多个 agent 并行开工，外加约 90 条消息的人工纠偏，还明确写了「no magic prompt」，甚至自造字体至今未完成；另外「全程没有 AI 生图，美术全靠 Blender 或代码生成」也打破了 AI 做游戏等于批量画图的想象。开场可以先用一句「这不是一句话生成的游戏」立住祛魅基调，再拆 30+ agent 的分工图和 90 条消息的迭代曲线，配合「地海式读碑解锁卡牌」的机制图解。备选标题：我用 30 个 AI agent 做了个卡牌游戏，结果还是没做完。

**标签**: `#独立游戏开发`, `#AI辅助开发`, `#Godot`, `#卡牌构筑`, `#多智能体`, `#游戏设计复盘`

---

## 技术美术 / 视觉 / 硬件

<a id="item-ta-visual-hw-1"></a>
### [从概念插画到漫画感 3D 半身像：手绘贴图与可变粗细描边管线](https://80.lv/articles/creating-tribal-inspired-female-warrior-character-portrait-in-3d/) ⭐️ 9.0/10

3D 艺术家 Quentin Pinaud 分享了项目《PRIMAL》的流程：把 Tooth Wu 的 2D 概念插画转成 3D 女性战士半身像，同时保留漫画式手绘质感。核心做法是拆解整个概念并逐项查找参考，先在 ZBrush 中做对称 Blockout、逐步细化形态，再用 ZRemesher 生成轻量网格后摆姿势；在 Blender 中按 UDIM 划分为 6 张 4K 贴图，其中脸和身体各占一张；在 Substance 3D Painter 中先用 AO、明暗和色调搭建灰阶体块，再用 Gradient 层上色，转到 3D Coat 后以纯手绘方式完成贴图并绘制内部线条；外轮廓由 Blender Geometry Nodes 生成的、带可变粗细的反向壳额外绘制，最终在 Marmoset Toolbag 中渲染。

rss · 80 Level · 12月31日 19:24

**「可复用要点」** 值得借鉴的是：手绘贴图渲染时，把漫反射保持为 Lambertian，同时将 Base Color 复制到 Emissive 插槽并把强度设为 1，这样既接近 Unlit 固定的配色效果，又能让模型重新对灯光作出反应；可变粗细描边则是在反向壳基础上用 Geometry Nodes 做出粗细变化，避免轮廓看起来像均匀描边。需要注意，该项目的 ZRemesher 网格只求干净、便于变形，并非游戏级拓扑；文中也用 ChatGPT 辅助编写了 Blender 的几何节点（用于骨链散布和描边），你可以直接用 AI 补齐这类技术环节。

**标签**: `#3D角色`, `#手绘贴图`, `#Blender Geometry Nodes`, `#描边渲染`, `#Marmoset Toolbag`, `#ZBrush`, `#风格化美术`

---

<a id="item-ta-visual-hw-2"></a>
### [Wet Pixels：用 /pixel 一行命令为像素画叠加实时 3D 光照与风雨](https://twitter.com/s21walker/status/tweet-2138805733072490704) ⭐️ 8.5/10

Wet Pixels 把像素画与光照解耦：只要在一张 JSON 中写明各像素的颜色对应金属还是布料、地面与墙体位置以及灯源位置，引擎就能在原分辨率下实时计算光照和天气；此前只能把光照预先画进图里，并为昼夜各备一张。它既是 AI 代理技能（在 Claude Code 输入 \`/pixel\`，在 Codex 输入 \`$pixel\`），也是 Python 工具包：无需 Godot 也能从精灵图导入、出图并导出精灵表和 actor.json；实时光照与雨雪则依赖 Godot 4.8 附加组件。项目采用 MIT 许可，只要求 Python 3.10+ 和 Pillow 10+。

twitter · AI Days · 1月1日 01:13

**「实践提示」** 工程上可借鉴的是它的减量思路和分层结构：示例把 84 张 84×64 的原始像素格折叠成 5 层绘制层，再把地图的 451,584 texel 压缩到 7,575 texel。按外部博客实测，夜景光照会把原本 32 色的像素画扩展到约 1,627 色；如果画风严格要求限定色数，就需要手动收紧灯光颜色列表。另外要注意，当前版本仍是 0.2.0 alpha，固定俯视角下最多 8 盏灯，而且在地图边缘之外的其他网格无法接收光照；当水面和雪同时运动时，21,760 个底格每步约耗时 14ms，因此建议只覆盖角色可行走区域，不要铺满整张地图。

**标签**: `#pixel-art`, `#Godot`, `#real-time-lighting`, `#technical-art`, `#open-source`, `#toolkit`, `#Python`, `#agent-skill`, `#stylized-rendering`

---
{% endraw %}
