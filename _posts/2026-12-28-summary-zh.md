---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 47 条内容中筛选出 1 条重要资讯。

---

**AI 与 Agent 工程**
1. [M4 Max 运行 Linux：续航最高 2.8 倍](#item-ai-agent-eng-1) ⭐️ 7.5/10

---

## AI 与 Agent 工程

<a id="item-ai-agent-eng-1"></a>
### [M4 Max 运行 Linux：续航最高 2.8 倍](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.5/10

作者在 M4 Max 上实测 Linux 与 macOS 的功耗：Linux 空闲功耗 2.56W，macOS 为 4.78W（低约 46%），对应空闲续航约 39 小时对 21 小时；静态桌面下 GPU 唤醒为零，后台任务被限定在能效核上执行。作者自行标注了局限：屏幕亮度偏低、每次采样仅 12 秒，且标题中的“最高 2.8 倍”缺乏完整复现材料（文中未附代码或测量脚本）。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「要点」** 如果你考虑把 Linux 装在工作用的 MacBook 上，这组数据可作为功耗方向的参考，但不要直接引用 2.8 倍这个数字；实际收益高度依赖亮度设定。建议自己用类似方式复测：在固定亮度下对比空闲功耗与视频播放功耗，并确认是否有能效核调度和 GPU 唤醒抑制（这两项是本例功耗下降的主因）。

**「讨论」** 评论区的主要质疑是屏幕亮度：有读者指出 2.8 倍是在很暗屏幕下得到的，窗口视频功耗从 8.83W 降到 3.16W（省 5.67W）；若按相同比例叠加背光功耗，差距会缩小。另一条思路涉及 TSO：有人提到 Apple 把硬件 TSO 限制给 Rosetta，而在裸机 Linux 上或可绕过；Apple 官方文档确实提供了为带 Rosetta 的 Linux 虚拟机内核启用 TSO 内存模型的说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.apple.com/documentation/virtualization/accelerating-the-performance-of-rosetta">Accelerating the performance of Rosetta - Apple Developer</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#m4-max`, `#battery-life`, `#power-management`, `#benchmarking`, `#developer-laptop`, `#hackernews`

---
{% endraw %}
