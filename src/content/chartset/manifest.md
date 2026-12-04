---
title: 2. manifest.json
description: manifest.json 的示例、字段、id 与替换规则和版本规则。
---

把清单写成 UTF-8 编码的 JSON 对象。

## 2.1 示例

以下是[最小样例](/developers/chartset/self-check/#6.1)的清单。制作自己的海图时，使用自己的 `id`、`name`、`source.producer` 和数据范围：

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

表中字段都必须提供，只有 `overviewZoom` 可省略。字段缺失、类型或取值不符合表中限制时，海图集会被拒绝。

| 字段 | 类型 | 规则 |
| --- | --- | --- |
| `format` | 字符串 | 固定为 `dinghai-chartset`。 |
| `formatVersion` | 字符串 | 两段整数，以点分隔；接受大版本为 `2` 的各小版本，新包写 `"2.0"`。旧版 `1.x` 须重新生成，不只改版本号或文件后缀。 |
| `tileProfile` | 整数 | 固定为 `1`，与主归档和可选概览的 `dh_profile` 相同。 |
| `id` | 字符串 | 产品标识（[2.3](#2.3)），非空，不得以 `s57:` 开头。 |
| `name` | 字符串 | 显示名，非空。 |
| `source` | 对象 | `{"type": "external", "producer": "<生产方与工具名称、版本>"}`；`producer` 非空。 |
| `bounds` | 对象 | `west`、`south`、`east`、`north`：数据范围外包框，WGS84 度数。经度 −180…180、纬度 −90…90，`south ≤ north`。它不能代替 [`M_COVR`](/developers/chartset/tiles/#4.5)。 |
| `minimumZoom`、`maximumZoom` | 整数 | 主归档的最浅、最深缩放级别；均为 0–24，`minimumZoom ≤ maximumZoom`。 |
| `overviewZoom` | 整数，可选 | `0 ≤ overviewZoom < maximumZoom`。提供时必须附上 `overview.pmtiles`；省略时不显示概览（[3.3](/developers/chartset/mbtiles/#3.3)）。 |
| `createdAt` | 字符串 | 生成时间：`YYYY-MM-DDTHH:MM:SS` 后接 `Z` 或 `±HH:MM`，可带小数秒；例如 `2026-10-01T00:00:00Z`。 |

缩放级别与归档头和实际瓦片对齐；浅于 `minimumZoom` 不显示主归档，深于 `maximumZoom` 使用最深一级，不用为放大另写瓦片。

## 2.3 id 与替换

同一产品更新时沿用 `id`，导入会整份替换，不拼合瓦片。独立产品用不同 `id`；建议写成域名加产品名，例如 `example.org:sf-bay`。不同 `id` 也应取不同名称：同名时不会自动替换，若保留两份，新名称会带数字后缀。
