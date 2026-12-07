---
title: 定海海图集接入手册 v2
description: 定海海图集的文件、瓦片数据和本地导入规范。
---

## 0. 速览

一份定海海图集由 `manifest.json` 和 `chart.pmtiles` 组成，可以另带 `overview.pmtiles`。按清单 `2.0`、瓦片剖面 `1` 制作，交付文件夹或 ZIP。

1. [目录结构](/developers/chartset/structure/)：海图集和无清单瓦片归档怎样分装
2. [manifest.json](/developers/chartset/manifest/)：字段、版本与同一产品的更新
3. [PMTiles 归档](/developers/chartset/mbtiles/)：容器、网格与可选概览
4. [瓦片内容](/developers/chartset/tiles/)：MVT、深度、覆盖、扫海、图层和属性
5. [数据清单](/developers/chartset/data/)：哪些物标和属性用于绘制、点读
6. [自检](/developers/chartset/self-check/)：最小样例、导入失败诊断

[下载最小样例 ZIP](/developers/chartset/downloads/minimal-chartset.zip) · [下载参考生成脚本](/developers/chartset/downloads/generate-chartset-sample.py)
