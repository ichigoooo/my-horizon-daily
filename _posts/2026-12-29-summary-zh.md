---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 61 条内容中筛选出 2 条重要资讯。

---

**技术美术 / 视觉 / 硬件**
1. [国家电网的 VR 安全培训：Big Dream Lab 为 KEGOC 打造的 Quest 3 案例](#item-ta-visual-hw-1) ⭐️ 8.6/10
2. [粉丝项目《最终幻想 6 HD-2D》：原版 SNES 画面实时重建为 HD-2D 场景](#item-ta-visual-hw-2) ⭐️ 7.5/10

---

## 技术美术 / 视觉 / 硬件

<a id="item-ta-visual-hw-1"></a>
### [国家电网的 VR 安全培训：Big Dream Lab 为 KEGOC 打造的 Quest 3 案例](https://80.lv/articles/how-to-gamify-occupational-safety-training-a-vr-case-study-from-a-national-power-grid/) ⭐️ 8.6/10

Big Dream Lab 为哈萨克斯坦国家电网运营商 KEGOC 开发了十套 VR/PC 安全培训模拟器；这些模拟器把书面安全规程逐条拆解为任务、前置条件、错误类型与后果四个要素，再转成可重复练习的关卡和考试，涵盖电击救援、高处作业、消防、起吊、开挖、倒闸操作等场景。技术实现上，团队把资产在 Substance Painter 中拆成小型纹理集（base color + 混合 AO + OpenGL 法线），用 URP Lit 金属流程以及 AutodeskInteractive Shader Graph 承接 Maya 资产；在 Quest 3 上，他们以约 150–200 万多边形、约 1000 draw call 为预算，通过光照烘焙 + Light Probes、遮挡剔除（Occlusion Culling）、静态与动态合批、纹理图集控制渲染开销，并改用传送式移动、分步高亮降低新手不适。

rss · 80 Level · 12月28日 18:00

**「可复用要点与潜在问题」** 建这类场景时，有两个可直接借鉴的工程经验：在头显里按真实观看距离评估画面密度，而不在编辑器里评估；细长绝缘子、桁架、栏杆等硬边缘几何在远处会让画面出现“闪/抖”，把外形改得略圆润，通常比继续堆细节更有效。架构上，他们踩过的坑是试图用一个抽象层同时覆盖 PC 和 VR 输入，结果导致进度停滞，因此建议先具体做 2–3 个场景再抽取公共部分；LLM 只回答开放性问题，步骤级提示保持规则驱动，并且整个系统本地部署在客户的 GPU 服务器上，通过 VPN 和封闭网络访问。

**标签**: `#VR 培训`, `#Unity URP`, `#Meta Quest 3`, `#性能优化`, `#美术管线`, `#纹理集`, `#交互设计`, `#案例研究`

---

<a id="item-ta-visual-hw-2"></a>
### [粉丝项目《最终幻想 6 HD-2D》：原版 SNES 画面实时重建为 HD-2D 场景](https://80.lv/articles/this-fan-project-finally-lets-you-play-the-original-final-fantasy-vi-in-hd-2d/) ⭐️ 7.5/10

开发者 Saieno 发布免费同人项目 Final Fantasy VI HD-2D：游戏本体仍由 LakeSnes 模拟器运行，负责处理移动、对话和战斗；自行开发的渲染器读取实时场景，并依据原始像素美术重建为 HD-2D 风格 3D 场景。按 F1 即可在不中断游戏的情况下切换原版画面与新渲染。支持 Windows 和 Linux，需要 OpenGL 4.5，且不包含游戏本体。

rss · 80 Level · 12月28日 19:43

**「工程借鉴」** 角色保留像素精灵，但场景可加入动态灯光、水面反射等效果（如魔导装甲头灯照亮飘雪）；黑杰克号、猎鹰号等需按原精灵轮廓与配色重新制作 3D 模型。宽屏适配存在明显问题：幻影列车车顶与车身原本重复间隔不同，若按相同长度延伸会出现接缝，需分别延展。此前的 FF Resonance 访谈提到通过调整光照、景深和泛光，让像素角色融入 3D 环境。需要注意的限制是：项目仅发布构建与开发日志，未公开渲染器源码，且其他版本 ROM 可能因无法识别场景而退回原画面。

**标签**: `#HD-2D`, `#pixel art`, `#stylized rendering`, `#3D renderer`, `#fan project`, `#technical art`, `#game modding`

---
{% endraw %}
