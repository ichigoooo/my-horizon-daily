---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

{% raw %}
> 从 195 条内容中筛选出 3 条重要资讯。

---

**AI 与 Agent 工程**
1. [MCP servers v2.11.0 发布](#item-ai-agent-eng-1) ⭐️ 8.0/10

**技术美术 / 视觉 / 硬件**
1. [用 Houdini 与 Blender 制作程序化森林生物](#item-ta-visual-hw-1) ⭐️ 9.0/10
2. [MatDuet：从照片或提示词生成可编辑的 Blender 程序化材质节点](#item-ta-visual-hw-2) ⭐️ 8.0/10

---

## AI 与 Agent 工程

<a id="item-ai-agent-eng-1"></a>
### [MCP servers v2.11.0 发布](https://github.com/modelcontextprotocol/servers/releases/tag/v2.11.0) ⭐️ 8.0/10

MCP servers v2.11.0 发布，修复 mcp-server-git 错误信息可能暴露远程地址凭证的问题，以及 mcp-server-fetch 可被 Windows 路径拼写绕过 robots.txt 的问题；两者受影响版本至 2026.12.25，修复版为 2027.1.1。同时发布 server-filesystem 3.0.0：现在会拒绝工具未声明的参数和未知启动选项，避免 dry\_run 拼写错误实际写文件、--readonly 拼错后仍以可写模式启动。

github · cliffhall · 1月1日 21:21

**「可操作建议」** 若使用 MCP 官方 servers，优先把 mcp-server-git 和 mcp-server-fetch 升级到 2027.1.1；升级 server-filesystem 到 3.0.0 前先清理客户端额外参数并检查启动命令拼写，因为未知参数/选项会直接报错，而不再被忽略。发布说明：https://github.com/modelcontextprotocol/servers/releases/tag/v2.11.0

**标签**: `#MCP`, `#安全漏洞修复`, `#开源发布`, `#破坏性变更`, `#AI Agent 工具链`, `#GitHub`

---

## 技术美术 / 视觉 / 硬件

<a id="item-ta-visual-hw-1"></a>
### [用 Houdini 与 Blender 制作程序化森林生物](https://80.lv/articles/creating-a-procedural-forest-creature-in-houdini-blender/) ⭐️ 9.0/10

这是技术美术 Oleg Mendelson 的一条完整角色制作流程拆解：他完全不雕刻，而是把自制骨架摆成蜘蛛状姿态，转成 VDB、扩庞并 remesh 出连续壳体，再在壳体上用 Find Shortest Path 沿表面生成曲线，经 blur 和 resample 让曲线贴合解剖结构，用 Sweep 生成逐渐变细的管体，借助 flow noise 的 Attribute VOP 让表面沿法线位移，产生环纹和凸起，最后转成 VDB 并侵蚀，得到水密网格；分层做三次，每一层搭建在上一层之上，完成后再细化、平滑、合并。“Veins”工具按骨架和参数重建，单次完整重建约 46 秒，输出约 150 万面的网格，绳索和泥土在 Houdini 中用 Vellum 模拟（绳索分两遍：先下落定型、再跟随动画），绑定和手 key 动画在 Blender 中完成（每条肢体有独立 IK，并加上噪声摆动来增强生物感）。

rss · 80 Level · 1月1日 19:17

**「复用价值与取舍」** 工程上最值得借鉴的是“用骨架推导形体”的思路：形态保存在骨架和起点、终点参数上，改姿态或起点、终点就能自动重建整只生物，适合不擅长雕刻的开发者以程序化方式制作有机体；另外两个取舍也很实用：该镜头全程偏暗，所以跳过 retopology 和 UV 展开、改用程序化纹理和自动坐标，水坑用 Perlin 噪声做了些位移，而不使用流体模拟，前景草只用简单的 Geometry Nodes 风场。需要注意的坑是：工具专为该生物定制、没有开源，其他有机形态需改造成才能用；泥土用噪声 mask 手工驱动，只能控制脱落量，不能精确定位落点；作者为省时间没有优化时，也没有对比各参数的效果，因此可复现性有限；此外他尝试的 Vellum drool 在暗画面里几乎没有存在感，最终被删掉了。

**标签**: `#Houdini`, `#Blender`, `#程序化建模`, `#Vellum`, `#角色绑定`, `#技术美术`, `#VFX`, `#灯光渲染`, `#工作流拆解`

---

<a id="item-ta-visual-hw-2"></a>
### [MatDuet：从照片或提示词生成可编辑的 Blender 程序化材质节点](https://twitter.com/Stefan_3D_AI/status/tweet-2138983012218130829) ⭐️ 8.0/10

MatDuet 是斯坦福、UC San Diego 与 NVIDIA 研究者开源的 Blender 程序化材质生成工具，可将照片或文本提示转为可编辑的 Python 着色器脚本与节点图，而不是固定分辨率贴图。其流程是让视频模型先观察材质在不同光照和角度下的表现，编码代理编写节点，可微渲染器调参，再由评审代理打分反馈并迭代修正，推文声称其优于四种先前方法。

twitter · Stefan 3D AI · 1月1日 12:57

**「实践要点」** 对技术美术最值得借鉴的是输出可控、可继续编辑的程序化材质（如调整织纹尺度、皮革颜色、锈蚀覆盖率），并支持接入 Claude Code 或 Codex，适合需要反复改参数的材质管线。注意目前仅有项目方宣传，"优于四种方法"的对比细节、生成耗时与 Blender 版本兼容性仍需结合论文和代码验证。

**标签**: `#blender`, `#procedural materials`, `#shader generation`, `#open source`, `#AI agent`, `#node graph`, `#tooling`

---
{% endraw %}
