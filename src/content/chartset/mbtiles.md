---
title: 3. chart.pmtiles 文件
description: 主归档的格式、瓦片地址和可选概览的分工。
---

## 3.1 主归档

主归档须是可读的 [PMTiles v3](https://github.com/protomaps/PMTiles/blob/main/spec/v3/spec.md) 矢量归档，瓦片类型为 MVT，头部满足 `0 ≤ minZoom ≤ maxZoom ≤ 24`。目录、元数据和瓦片使用不压缩或 gzip。JSON 元数据顶层必须有可读为整数 `1` 的 `dh_profile`，生成时写 `"dh_profile": 1`，与清单的 `tileProfile` 一致。归档不可读或剖面不符时，这一份不安装。

用 [4.1](/developers/chartset/tiles/#4.1) 的 XYZ 地址生成 PMTiles 瓦片 ID；从 MBTiles 转出时，先把 TMS 行号换成 XYZ。主归档和[概览](#3.3)都须至少含一张瓦片；同一归档内每个瓦片地址只写一份数据，不同地址可以共用同一份数据。

## 3.3 overview.pmtiles（可选）

概览使用与主归档相同的格式和剖面，只写清单中 `overviewZoom` 那一级；归档头的 `minZoom` 和 `maxZoom` 都写这个级别。从 `overviewZoom + 1` 级起，同时显示和点读主归档与放大的概览；此前只用主归档。

- 主归档在 `overviewZoom` 及更浅的级别照常提供数据。更深的级别，把概览已经覆盖的部分从主归档省去。
- 深于 `overviewZoom` 时，两者在同一级、同一位置合起来只放一套数据。例如深级由大比例尺数据覆盖的地方，从概览裁去对应的小比例尺数据；其余地方用概览补足，避免重复绘制和接缝空洞。
