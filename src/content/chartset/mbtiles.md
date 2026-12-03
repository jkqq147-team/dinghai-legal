---
title: 3. chart.pmtiles 文件
description: 只读 PMTiles v3 矢量归档的头部、元数据、瓦片寻址与可选概览。
---

`chart.pmtiles` 是一个本地 [PMTiles v3](https://github.com/protomaps/PMTiles/blob/main/spec/v3/spec.md) 归档，不是 SQLite 数据库。导入有 manifest 的海图集时，App 不改动所选的文件；在复制进 App 的副本里，`chart.pmtiles` 和 `overview.pmtiles` 逐张校验、规范化后重新写出（[4.5](/developers/chartset/tiles/#4.5)），`manifest.json` 和附件不变。

## 3.1 头部与元数据

| 位置 | 生产方写什么 |
| --- | --- |
| 127 字节头部 | 前 7 字节为 ASCII `PMTiles`，第 8 字节为版本 `3`。偏移与长度以小端整数记录；`tileType = 1`（MVT）。 |
| 缩放与范围 | 主归档的 `minZoom`、`maxZoom` 与 manifest 的 `minimumZoom`、`maximumZoom` 对齐。西、南、东、北按 WGS84 度数乘以一千万，存为有符号小端整数。 |
| 压缩 | `internalCompression` 用于目录和元数据，`tileCompression` 用于瓦片。读取器支持 `1`（不压缩）和 `2`（gzip）；样例两项均为 `2`。 |
| JSON 元数据 | 顶层 `dh_profile` 写整数 `1`，与 manifest 的 `tileProfile` 相同。`vector_layers` 直接是数组，不是在字符串里嵌套 JSON；每层写 `id` 和描述属性的 `fields`。 |

打开时检查文件头、MVT 类型、区段范围、根目录能否解码，并解读元数据、比对 `dh_profile`。安装时再按头部的 `minZoom`–`maxZoom` 逐级读出全部瓦片并解码（[4.5](/developers/chartset/tiles/#4.5)）：头部 `minZoom` 大于 `maxZoom` 或 `maxZoom` 大于 24 时拒绝；这一范围以外的瓦片不读，也不安装；叶目录、瓦片区段或瓦片压缩读不出时同样不安装。App 不替生产方核对实际缩放与 manifest 是否一致，也不核对几何范围。重新写出的归档里，metadata 照抄，只有 `vector_layers` 按实际图层和字段重写。

## 3.2 用 XYZ 坐标寻址

瓦片网格为 Web Mercator（EPSG:3857），以西北角为原点，`x` 向东、`y` 向南。归档目录不存 TMS 行号或 `z/x/y` 字符串，而存 PMTiles 的 Hilbert 瓦片 ID：先跳过所有更浅层的瓦片，再加本级 Hilbert 曲线上的序号。从 MBTiles 制作归档时，先用 `y = 2^z − 1 − tile_row` 把 TMS 行号翻成 XYZ，再计算 ID。

目录按 ID 排序；`runLength > 0` 的条目引用瓦片数据区，相邻多个 ID 可以共用一份内容。`runLength = 0` 的条目指向叶目录。无数据的位置不必写条目。样例只有根目录，每个条目对应一张 gzip 压缩的 MVT。

## 3.3 overview.pmtiles（可选）

大范围、小比例尺的数据（例如 S-57 用途带 1–3）一级一级写到 `maximumZoom`，会占去海图集的大部分体积。概览瓦片集让这部分数据只写一级：

- 文件结构、metadata、瓦片编码与 `chart.pmtiles` 相同（[3.1](/developers/chartset/mbtiles/#3.1)、[3.2](/developers/chartset/mbtiles/#3.2)、[第 4 节](/developers/chartset/tiles/)）；`dh_profile` 等于 manifest 的 `tileProfile`（导入时检查）；头部的 `minZoom` 和 `maxZoom` 都等于 manifest 的 `overviewZoom`，只有这一级的瓦片。
- 从 `overviewZoom + 1` 起，App 在主归档上叠加放大的概览级；主归档超过 `maximumZoom` 后也使用其最深一级。更浅时只读主归档，不能省掉该级的小比例尺数据。
- 内容：`chart.pmtiles` 在深于 `overviewZoom` 的级别有意不写、但这些级别本该有的物标，按深级别的合成结果裁好。
  - **不重叠、不留缝**：`chart.pmtiles` 深于 `overviewZoom` 的每一级，与放大到该级的 `overview.pmtiles` 合起来，同一处只有一套数据（[4.4](/developers/chartset/tiles/#4.4)）。例如深级别由大比例尺数据覆盖的地方，概览里的小比例尺数据要裁掉；没有大比例尺数据的地方，深级别 `chart.pmtiles` 不写小比例尺数据，由概览补上。
  - 裁切线只能精确到 `overviewZoom` 的网格（`extent` 4096 时，北纬 38° z12 约 1.88 米一格）。生产方应让裁切线按未简化的轮廓吸附到该网格，不要再简化。
- 面状地名按整份海图集确定标注位置：安装时，App 一并处理主归档和概览的命名面，不按归档分别选点（[4.5](/developers/chartset/tiles/#4.5)）。
