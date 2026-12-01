---
title: 定海海图集接入手册 v2
description: 定海海图集的数据契约：文件结构、字段含义、App 拒绝导入的条件。
---

本文对应 manifest 格式 `2.x`（当前 `2.0`）和瓦片剖面 `1`。大版本一变，App 拒绝旧版本的海图集，按新版本重新生成（[2.4](/developers/chartset/manifest/#2.4)）。

有清单的海图集被拒绝的条件和代码见 [6.3](/developers/chartset/self-check/#6.3)：目录与 ZIP 的结构、manifest（含 `id` 非空、不以 `s57:` 开头）、文件是否齐全、PMTiles v3 归档与 metadata 的 `dh_profile`，以及安装时逐张解码瓦片查出的编码、网格、图层名、必填深度和深度单位问题（[4.5](/developers/chartset/tiles/#4.5)）。除此之外，App 不检查本手册的其他要求（`bounds` 是否包住数据、同一产品沿用同一 `id`、属性是否齐全等），导入成功不等于全部瓦片都能正确显示和点选。

## 0. 速览

- 海图集是一个文件夹：`manifest.json` + `chart.pmtiles`，可选再加只有一级的概览瓦片集 `overview.pmtiles`。可导入文件夹，也可导入相同内容的 ZIP（[第 1 节](/developers/chartset/structure/)）。
- `chart.pmtiles` 是只读 PMTiles v3 矢量归档：按 Web Mercator 的 XYZ 坐标生成 Hilbert 瓦片 ID，样例使用 gzip 压缩的 MVT，metadata 写 `dh_profile = 1`（[第 3 节](/developers/chartset/mbtiles/)）。
- 每个 source-layer 是一个大写 S-57 物标类缩写（可选的 `dh_coverage`、`dh_area_symbol` 除外），有别的层名时整包被拒绝；属性用 S-57 属性缩写，值按 S-57 属性类型编码，深度用米（[第 4 节](/developers/chartset/tiles/)）。
- 面状物标要有可见边线时，另写一条带 `dh_boundary = 1` 的线，放在同一 source-layer；被单元切开的同一个面先合并再生成边线，切口不写边线（[4.3](/developers/chartset/tiles/#4.3)）。
- 限制区等区域只画边线和区域符号，面本身不画。区域符号由 `dh_area_symbol` 点给出：`chart.pmtiles`、`overview.pmtiles` 任一处带这一层时，App 照用生产方的点；两处都没有时，App 安装时生成（[4.2](/developers/chartset/tiles/#4.2)、[4.5](/developers/chartset/tiles/#4.5)）。
- 安装时 App 在自己的副本里逐张校验并规范化瓦片：`extent` 统一为 4096，属性按类型固化，多点拆成单点，`M_COVR` 回填比例尺；有一项校验不通过，整包不安装。所选的原文件不改动（[4.5](/developers/chartset/tiles/#4.5)）。
- 最小样例与参考生成脚本见下表；自检方法见[第 6 节](/developers/chartset/self-check/)。

## 下载

| 文件 | 内容 |
| --- | --- |
| [`minimal-chartset.zip`](/developers/chartset/downloads/minimal-chartset.zip) | 最小样例海图集（[6.1](/developers/chartset/self-check/#6.1)）。 |
| [`generate-chartset-sample.py`](/developers/chartset/downloads/generate-chartset-sample.py) | 生成上述样例的参考脚本，只用 Python 标准库（[6.1](/developers/chartset/self-check/#6.1)）。 |

## 章节

1. [目录结构](/developers/chartset/structure/)：内容根、包装、合集、多份矢量库
2. [manifest.json](/developers/chartset/manifest/)：示例、字段、id 与替换、版本规则
3. [chart.pmtiles：文件](/developers/chartset/mbtiles/)：头部与元数据、瓦片寻址、可选概览
4. [chart.pmtiles：瓦片内容](/developers/chartset/tiles/)：坐标系与编码、图层与属性、几何、缩放级别、安装时的校验与规范化
5. [数据清单](/developers/chartset/data/)：各物标类的几何与属性、点选报告的物标、地表类
6. [自检](/developers/chartset/self-check/)：最小样例、导入、拒绝代码、样例数据排查

附录（不属于海图集格式）：

- [附录 7. 无 manifest 的矢量 PMTiles / MBTiles](/developers/chartset/vector-mbtiles/)
