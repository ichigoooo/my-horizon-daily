---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 1 条重要资讯。

---

**技术美术 / 视觉 / 硬件**
1. [用 ZBrush 与 Substance 3D Painter 重制维多利亚蒸汽朋克版蝙蝠侠](#item-ta-visual-hw-1) ⭐️ 8.5/10

---

## 技术美术 / 视觉 / 硬件

<a id="item-ta-visual-hw-1"></a>
### [用 ZBrush 与 Substance 3D Painter 重制维多利亚蒸汽朋克版蝙蝠侠](https://80.lv/articles/reimagining-batman-as-a-victorian-steampunk-hero-in-3d-with-zbrush-substance-3d-painter/) ⭐️ 8.5/10

艺术总监 Mohanad Hossam（MO）重新制作了自己 2016 年的「Batman 1887」维多利亚蒸汽朋克角色，试图让战衣看起来是「为时代刻意设计、略超前于时代」的工程造物，不再带有原始拼凑感。管线全部集中在 ZBrush 建模与 Retopo Brush/ZModeler 拓扑、RizomUV 展开、Substance 3D Painter 贴图（含 3D Path Tool 沿缝线投影缝线/褶皱），最后用 Marmoset Toolbag 光线追踪做实时灯光与渲染迭代。

rss · 80 Level · 12月29日 19:17

**「实践要点」** 最值得借鉴的思路是「微细节留给贴图」：高模只做一二级形体，头部微细节用 3D Scan Store 扫描贴图补足；金属材质以 roughness 图为先，用曲率图驱动边缘磨损提亮。有两个可直接复用的工程约束：一是确实要在拓扑阶段就为材质分区规划面数密度，因为后期用 Polygon Fill 按拓扑选面来分配材质和遮罩；二是在展开 UV 时尽量拉直护手等块面，保证贴图平铺方向一致。例如镜像的护手、护膝和靴子共用同一 UV 组；整套包括护目镜 2K、斗篷 8K 在内共 11 套 4K 贴图，以节省贴图空间。

**标签**: `#3D角色`, `#ZBrush`, `#Substance 3D Painter`, `#Marmoset Toolbag`, `#RizomUV`, `#风格化渲染`, `#技术美术`, `#工作流`

---
{% endraw %}
