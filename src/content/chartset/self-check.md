---
title: 6. 自检
description: 用最小样例核对打包方式、PMTiles v3 归档与 MVT 数据；按诊断定位导入失败的原因。
---

## 6.1 最小样例

[`minimal-chartset.zip`](/developers/chartset/downloads/minimal-chartset.zip) 里只有 `minimal-chartset/manifest.json` 和 `minimal-chartset/chart.pmtiles`。样例位于北冰洋 84.115000°N、14.813000°E 附近的开阔深水海域，带有 `CATCOV = 1` 的 `M_COVR` 覆盖声明。样例中的水深、等深线和岛屿均为虚构，只供核对绘制与点读，不得用于航行。

下载[参考生成脚本](/developers/chartset/downloads/generate-chartset-sample.py)，在空目录用 Python 3 标准库即可重建：

```bash
python3 generate-chartset-sample.py --output minimal-chartset
```

比较两份样例时，`manifest.json` 应逐字节相同。在相同的 `z/x/y` 下解压每张瓦片，MVT 字节也应相同；不用比较 ZIP 时间戳或压缩器的输出字节。

## 6.2 核对接收规则

1. 按[第 1 节](/developers/chartset/structure/)检查内容根。以样例为例，解包后在 `minimal-chartset/` 找到 `manifest.json`，就按有清单的海图集处理。清单无效不会退回到独立矢量归档的识别流程。
2. 外部包写 `source.type = "external"`。核对清单、主归档，以及声明了 `overviewZoom` 时的概览归档；每份归档都必须能读出与 `tileProfile` 一致的 `dh_profile`。安装时 App 再逐张解码这些归档的瓦片，按 [4.5](/developers/chartset/tiles/#4.5) 校验和规范化；没有清单的输入按[附录 7](/developers/chartset/vector-mbtiles/)检查。
3. 安装更新时以清单 `id` 识别同一产品。例如改了样例瓦片却仍用 `example.org:minimal-sample`，新海图集替换旧的整份，不把两套瓦片拼在一起。发布自己的产品请换用自己的 `id`（[2.3](/developers/chartset/manifest/#2.3)）。

## 6.3 导入被拒绝时

错误信息说明如何处理，日志记录具体检查。例如外部海图集校验失败的中文提示是“这份定海海图集无法使用，请向提供方获取新文件。”；缺少主归档时，对应日志前缀为 `Offline chart job failed [chart.pmtiles missing]:`。下表中的占位符代表实际文件名、字段路径或值；多个错误不保证报告次序。

| 代码 | 原因 | 怎么改 |
| --- | --- | --- |
| `manifest.json unreadable: …` | 不是合法 JSON，或顶层不是对象，或 `format`、`formatVersion` 不是字符串。 | 写成 JSON 对象，这两个字段写字符串（[2.2](/developers/chartset/manifest/#2.2)）。 |
| `manifest.json missing` | 打开海图集时没有清单。无清单输入的识别见[附录 7](/developers/chartset/vector-mbtiles/)。 | 核对内容根。 |
| `missing field format` | 没有 `format`。 | 写 `"format": "dinghai-chartset"`。 |
| `format is <值>, not dinghai-chartset` | `format` 写错。 | 同上。 |
| `missing field formatVersion` | 没有 `formatVersion`。 | 写 `"<大版本>.<小版本>"`，例如 `"2.0"`。 |
| `invalid field formatVersion: expected <major>.<minor>, found <值>` | `formatVersion` 不是两段整数。 | 同上。 |
| `formatVersion <值> unsupported, this App reads 2.x` | 大版本不是本 App 支持的版本。 | 按本 App 对应的手册重新生成（[2.4](/developers/chartset/manifest/#2.4)）。 |
| `tileProfile <值> unsupported, this App reads 1` | 剖面版本不受支持。 | 同上。 |
| `missing field <路径>` | 缺必需字段，路径如 `source.producer`、`bounds.west`。 | 补上该字段（[2.2](/developers/chartset/manifest/#2.2)）。 |
| `invalid field <路径>: …` | 字段类型或取值不对，例如 `tileProfile` 写成字符串 `"1"`、`converterRevision` 写成字符串。 | 按 [2.2](/developers/chartset/manifest/#2.2) 的类型改正；`source.type` 写 `external`。 |
| `invalid field : Expected date string to be ISO8601-formatted.` | `createdAt` 不符合 [2.2](/developers/chartset/manifest/#2.2) 的写法，例如只写了日期、省略了秒（`2026-09-30T12:00Z`）、日期与时间之间用空格，或没有时区（此项不带字段路径）。 | 写成 `2026-09-30T12:00:00Z` 的形式。 |
| `invalid field name: empty` | `name` 是空串。 | 写显示名。 |
| `invalid field minimumZoom: zoom range …` | 缩放不在 0–24，或 `minimumZoom > maximumZoom`。 | 按实际瓦片级别改正。 |
| `invalid field overviewZoom: <值> not below maximumZoom <值>` | `overviewZoom` 不小于 `maximumZoom`，或是负数。 | 改成 `0 ≤ overviewZoom < maximumZoom`（[3.3](/developers/chartset/mbtiles/#3.3)）。 |
| `invalid field bounds: not a longitude/latitude box` | 经纬度越界、不是有限数，或 `south > north`。 | 按 [2.2](/developers/chartset/manifest/#2.2) 改正。 |
| `invalid field source.producer: empty` | `producer` 是空串。 | 写生产方与工具名称、版本。 |
| `invalid field id: empty or reserved s57: prefix` | `id` 为空，或以 `s57:` 开头。 | 换一个 `id`（[2.3](/developers/chartset/manifest/#2.3)）。 |
| `invalid field source.cells: no included cell`、`invalid field id: S-57 chart set id must be …` | `source.type` 是 `s57`，且 manifest 没通过 `s57` 的校验。 | `source.type` 写 `external`。 |
| `chart.pmtiles missing` | 内容根里没有 `chart.pmtiles`。 | 放入 `chart.pmtiles`（[第 1 节](/developers/chartset/structure/)）。 |
| `overview.pmtiles missing (manifest has overviewZoom)` | manifest 写了 `overviewZoom`，却没有 `overview.pmtiles`。 | 放入 `overview.pmtiles`，或删掉 `overviewZoom`。 |
| `<文件> is not a readable PMTiles v3 file` | `chart.pmtiles` 或 `overview.pmtiles` 头部、根目录、区段范围或 JSON 元数据不可读，或头部瓦片类型不是 MVT。 | 重新生成该文件（[第 3 节](/developers/chartset/mbtiles/)）。 |
| `<文件> metadata has no integer dh_profile` | metadata 没有 `dh_profile`，或它的值不是整数。 | 写 `dh_profile = 1`（[3.1](/developers/chartset/mbtiles/#3.1)）。 |
| `<文件> dh_profile <a> differs from manifest tileProfile <b>` | 两处版本不一致。 | 改成相同的值。 |

**其他代码**：查看日志方括号里的代码，例如 `Offline chart job failed [V3]:`；冒号后是错误详情。

| 代码 | 原因 | 怎么改 |
| --- | --- | --- |
| D1 | 所选或解压后的内容根不是文件夹。 | 选择文件夹或 ZIP。 |
| D2 | 文件夹或 ZIP 里任何一层都找不到 `manifest.json`、`.zip`、S-57 交换集、`.pmtiles` 或 `.mbtiles`，空 ZIP 也是这样；或者逐层往下找时，某个子目录往下什么都找不到（[1.1](/developers/chartset/structure/#1.1)）。 | 按[第 1 节](/developers/chartset/structure/)放 `manifest.json`；不放没有海图的子目录。 |
| D3 | 没有 manifest 时找到的瓦片文件无法识别为可读归档，例如 `.pmtiles` 的 MVT 归档头或根目录不可读，或 `.mbtiles` 的 `metadata`、`tiles` 不可读。 | 检查文件是否完整，重新导出受支持的矢量归档。 |
| D4 | 没有 manifest 时找到的某个 `.mbtiles` 既不是栅格也不是矢量瓦片。 | 同上。 |
| D5 | 没有 manifest，且同时有栅格 MBTiles 和矢量归档。 | 分别导入。 |
| D6 | 逐层往下找时经过的目录里有 `.zip` 以外的文件（隐藏文件也算；ZIP 里的 `__MACOSX`、`._` 条目不算），例如包装目录里除了内容根还有文件（[1.1](/developers/chartset/structure/#1.1)）。下载的内容不按合集识别：根下有几个内容根，或一个内容根旁边还有其他项目时，也报 D6。 | 这些目录里只放子目录和 `.zip`，说明文件等放进内容根作为附件（[1.1](/developers/chartset/structure/#1.1)）；下载的内容改法同 D7。 |
| D7 | 下载内容不是 S-57 交换集。 | 定海海图集按本地文件夹或 ZIP 打包。 |
| V1、V2 | 安装时瓦片内容未通过校验：有 manifest 的海图集见 [4.5](/developers/chartset/tiles/#4.5)，没有 manifest 的矢量归档另见[附录 7](/developers/chartset/vector-mbtiles/)。 | 按冒号后详情里的原句排查（[4.5](/developers/chartset/tiles/#4.5)、[7.3](/developers/chartset/vector-mbtiles/#7.3)）。 |
| V3 | 没有 manifest，却有两份或更多矢量归档。 | 见 [1.2](/developers/chartset/structure/#1.2)。 |
| Z1 | 文件里找不到 ZIP 的目录记录：不是 ZIP，或没有下载完整。 | 重新取得完整的文件。 |
| Z2 | ZIP 自身的记录互相矛盾或提前结束。 | 同上。 |
| Z3 | 某个文件的 CRC-32 不符。 | 同上。 |
| Z4 | 路径不安全或有歧义：绝对路径、`..`、重复路径、只差大小写或 Unicode 规范化的路径、同名文件与目录，或非普通文件条目。 | 只用普通文件和目录重新打包。 |
| Z5 | ZIP 加密，包括 AES。 | 不加密重新打包。 |
| Z6 | 分卷压缩的一部分。 | 打包成单个 ZIP。 |
| M&lt;n&gt; | 压缩方式 n 既不是 stored 也不是 DEFLATE。 | 用 stored 或 DEFLATE 重新打包。 |
| F1 | ZIP 文件本身打不开或读不出。 | 确认文件已完整下载到本机。 |
| F2 | 解压出的文件写不进设备。 | 确认存储空间充足。 |

**不带代码的常见拒绝**：

| 情况 | 怎么改 |
| --- | --- |
| manifest 的 `source.type` 是 `s57`，且通过了 `s57` 的校验。 | 写 `"type": "external"`（[2.2](/developers/chartset/manifest/#2.2)）。 |
| 可用空间不足以复制海图集。 | 腾出空间再导入。 |
| 复制失败，例如目录里有读不到的文件、符号链接或其他非普通文件。 | 只用普通文件和目录（[第 1 节](/developers/chartset/structure/)）。 |

## 6.4 核对样例瓦片与常见缺项

样例没有概览归档。主归档覆盖 z10–z16；例如解码瓦片后，按图层和属性而非屏幕颜色核对这些物标（同一物标可出现在不同级别或相邻瓦片）：

| 图层 | 样例中的数据 |
| --- | --- |
| `DEPARE`、`DEPCNT` | 水深区的上下限分别为 0–5、5–10、10–20 米；两条等深线的 `VALDCO` 为 5、10。 |
| `SOUNDG`、`WRECKS` | 四个测深点的 `DEPTH` 为 3.4、7.2、14.8、18.5；沉船 `OBJNAM` 为 `Sample Wreck`，`VALSOU` 为 6.5。 |
| `LNDARE`、`COALNE`、`BOYLAT`、`LIGHTS` | 小岛是陆地面，岸线是线；浮标与灯是不同层中位置相同的两个点。 |
| `ACHARE`、`RESARE`、`dh_area_symbol` | 锚地和禁锚区各有面和带 `dh_boundary = 1` 的边线。禁锚区有 `RESTRN: "1"`；两个符号点分别写 `anchorage`、`noAnchoring`。 |

| 发现的问题 | 制作方可以离线检查什么 |
| --- | --- |
| 声明有数据的位置没有瓦片 | 用 XYZ 行号计算 Hilbert ID，不要直接用 TMS 行号；检查目录项的 ID、偏移、长度和压缩标记（[3.2](/developers/chartset/mbtiles/#3.2)）。 |
| 某一级缺数据、两套数据重叠或接缝有空洞 | 比对清单和头部的缩放范围，检查该级几何；深于 `overviewZoom` 时还要叠加该位置的概览数据检查（[3.3](/developers/chartset/mbtiles/#3.3)）。 |
| 含水深区，因缺少覆盖声明而被拒绝（V1） | 解码实际瓦片，检查主归档和概览合计是否有一块有效的 `M_COVR` 面（`CATCOV = 1`）；退化成零面积的不算（[4.5](/developers/chartset/tiles/#4.5)）。 |
| 区域符号与预期不同 | 检查两份归档里有没有 `dh_area_symbol` 图层：任一处有（没有要素也算），App 不生成；两处都没有，App 安装时生成（[4.5](/developers/chartset/tiles/#4.5)）。 |
| 面状地名没有标注 | 解码实际瓦片，核对 `SEAARE`、`LNDARE`、`BUAARE`、`LNDRGN` 的面要素是否带非空的 `NOBJNM` 或 `OBJNAM`，不要只把名称写在点或边线上。原包不应有 `dh_area_name`；起显级别见 [4.4](/developers/chartset/tiles/#4.4)，标注位置和旧安装的重导规则见 [4.5](/developers/chartset/tiles/#4.5)。 |
| 能打开归档，但水深、边线或符号不完整 | 解码实际 MVT，不只看 `vector_layers`。核对大写层名、几何类型、米制数值、`dh_boundary` 和 `dh_symbol`；逐级比对属性（[第 4 节](/developers/chartset/tiles/)、[第 5 节](/developers/chartset/data/)）。 |
| 净空物标没有判为“可过” | 核对每个带净空属性的 `BRIDGE`、`CBLOHD`、`PIPOHD` 是否按推导规则写了 `dh_verdat`，以及它与保留的 `VERDAT` 是否相同。省略不导致拒绝，但结果始终是“未核实”；不是高潮类基准，或不满足其他净空条件时也不会判为“可过”（[5.1](/developers/chartset/data/#5.1) C 组）。 |

## 6.5 离线查看归档头与元数据

在生成目录的上一级运行下面的命令。它只读头部和元数据，不扫描目录或认证瓦片内容：

```bash
python3 - <<'PYTHON'
import gzip, json, struct
from pathlib import Path

root = Path("minimal-chartset")
manifest = json.loads((root / "manifest.json").read_bytes())
with (root / "chart.pmtiles").open("rb") as f:
    h = f.read(127)
    assert len(h) == 127 and h[:8] == b"PMTiles\x03" and h[99] == 1
    offset, length = struct.unpack_from("<QQ", h, 24)
    f.seek(offset)
    raw = f.read(length)
    assert h[97] in (1, 2)
    meta = json.loads(gzip.decompress(raw) if h[97] == 2 else raw)
print(manifest["formatVersion"], meta["dh_profile"], h[100], h[101])
PYTHON
```

最小样例输出 `2.0 1 10 16`，依次是清单版本、归档剖面、最浅和最深级别。
