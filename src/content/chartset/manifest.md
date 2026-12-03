---
title: 2. manifest.json
description: manifest.json 的示例、字段、id 与替换规则和版本规则。
---

UTF-8 编码的 JSON 对象。App 不认识的字段一律忽略。

## 2.1 示例

最小样例（[`minimal-chartset.zip`](/developers/chartset/downloads/minimal-chartset.zip)）的 manifest。`source.producer` 写生产方自己的工具名称和版本：

```json
{
  "format": "dinghai-chartset",
  "formatVersion": "2.0",
  "tileProfile": 1,
  "id": "example.org:minimal-sample",
  "name": "最小样例海图集",
  "source": {
    "type": "external",
    "producer": "generate-chartset-sample.py 2"
  },
  "minimumZoom": 10,
  "maximumZoom": 16,
  "createdAt": "2026-10-01T00:00:00Z",
  "bounds": {
    "west": 14.655297,
    "south": 84.103322,
    "east": 14.970703,
    "north": 84.126678
  }
}
```

## 2.2 字段

除 `overviewZoom`、`converterRevision` 外，表中字段都必需。

| 字段 | 类型 | 规则 |
| --- | --- | --- |
| `format` | 字符串 | 固定为 `dinghai-chartset`。 |
| `formatVersion` | 字符串 | `"<大版本>.<小版本>"`，两段都是整数（[2.4](/developers/chartset/manifest/#2.4)）。 |
| `converterRevision` | 整数，可选 | 若提供必须是整数；写成字符串（例如 `"15"`）会被拒绝。 |
| `tileProfile` | 整数 | 瓦片剖面版本，等于 `chart.pmtiles` metadata 的 `dh_profile`。当前为 `1`。 |
| `id` | 字符串 | 海图集的逻辑身份（[2.3](/developers/chartset/manifest/#2.3)）。非空，不得以 `s57:` 开头。 |
| `name` | 字符串 | 显示名，非空。 |
| `source` | 对象 | `{"type": "external", "producer": "<生产方与工具名称、版本>"}`；`producer` 非空。 |
| `bounds` | 对象 | `west`、`south`、`east`、`north`：数据覆盖范围的外包框，WGS84 经纬度（度）。经度在 −180…180，纬度在 −90…90，`south ≤ north`；导入校验不因 `west > east` 拒绝。 |
| `minimumZoom`、`maximumZoom` | 整数 | `chart.pmtiles` 实际有瓦片的最浅、最深缩放级别，0–24，`minimumZoom ≤ maximumZoom`，与归档头部的 `minZoom`、`maxZoom` 相同。 |
| `overviewZoom` | 整数，可选 | `overview.pmtiles` 唯一的那一级，`0 ≤ overviewZoom < maximumZoom`。写了就必须有 `overview.pmtiles`；不写就没有概览瓦片集（[3.3](/developers/chartset/mbtiles/#3.3)）。 |
| `createdAt` | 字符串 | 生成时间，RFC 3339 形式 `YYYY-MM-DDTHH:MM:SS`，可带小数秒，结尾是 `Z` 或 `±HH:MM`。秒不能省略，日期与时间之间用大写 `T`，不能用空格。推荐 UTC，例如 `2026-09-30T12:00:00Z`；也可写 `2026-09-30T12:00:00.123Z`、`2026-09-30T20:00:00+08:00`。 |

这些字段与地图显示、读数的关系：

- `bounds` 只写数据范围的外包框，不能代替瓦片内容或 `M_COVR` 覆盖声明（[4.5](/developers/chartset/tiles/#4.5)）。
- 浅于 `minimumZoom` 时不显示这份海图集；深于 `maximumZoom` 时放大最深一级显示和点选，不必为放大另写更深的级别。
- 安装时，没写比例尺的 `M_COVR` 按 `maximumZoom` 和 `bounds` 南北中点的纬度回填比例尺（[4.5](/developers/chartset/tiles/#4.5)）。

## 2.3 id 与替换

导入的海图集与已安装的某份海图集 `id` 相同时，整体替换那一份；不与其他海图集拼合。

- 同一产品的新版本沿用同一 `id`；不同产品用不同 `id`。
- 建议用生产方域名加产品名，例如 `example.org:sf-bay`。

不同 `id` 但同名不是同一产品。同名冲突可整体替换、取消安装或保留两份；保留两份时，新名称使用从 ` (2)` 起的第一个可用后缀。

## 2.4 版本规则

- `formatVersion` 的大版本与 `tileProfile` 都是不兼容版本号。App 只读取自己支持的大版本（当前 manifest 大版本 `2`、剖面 `1`），其他版本直接拒绝。大版本一变，按旧版本生产的海图集不能再导入，也不能再打开，要按新版本的手册重新生成。
- 只新增可选字段的改动升小版本。App 读取同一大版本的任何小版本。
- 当前生产方写 `2.0`。旧版 `1.x` 清单不兼容；应重新输出 PMTiles v3 主归档和所需的概览归档，不能只改后缀或版本号。
