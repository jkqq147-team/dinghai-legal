---
title: 附录 7. 无 manifest 的矢量 PMTiles / MBTiles
description: 附录，不属于海图集格式：没有 manifest 的单份矢量归档怎样被识别、校验和规范化，以及设备日志中的 V1–V3。
---

**本附录不属于海图集格式。** 定海海图集按第 1–6 节打包；本附录只说明 App 还接受的另一种本地输入：文件夹或 ZIP 里只有一份矢量 `.pmtiles` 或 `.mbtiles`、没有 `manifest.json`。App 先校验并规范化成海图集，再安装。有多份矢量库时见 [1.2](/developers/chartset/structure/#1.2)。

## 7.1 识别与数据要求

接收两类输入：没有 manifest 的 `dh_profile=1` 瓦片集，以及用大写 S-57 物标类和属性的公开 MVT 剖面（报告记为 `s57-acronym-mvt-v1`）。识别看实际 MVT 图层和属性，不看品牌、producer、generator 或文件名。任何一个图层（没有要素的也算）不是 S-57 物标类（`dh_coverage`、`dh_area_symbol` 除外）时整包拒绝；OpenMapTiles、Shortbread、Protomaps 等底图不从这个入口安装。

两种容器按不同方式读取，随后检查相同的瓦片内容：

- **PMTiles**：必须是可读的 v3 MVT 归档（[3.1](/developers/chartset/mbtiles/#3.1)），头部 `minZoom ≤ maxZoom ≤ 24`。按头部级别、目录 ID 和压缩标记读取实际瓦片。规范化使用元数据中的 `name`（字符串）与 `dh_profile`；无需在 JSON 中声明 `format`、`scheme` 或 `projection`。
- **MBTiles**：从 `metadata` 表读取 `format`，其值不分大小写，须含 `mvt`、`pbf` 或 `vector`；若写了 `scheme`，须为 `tms`，若写了 `projection`，须为 `EPSG:3857` 或 `3857`（均不分大小写）。`tiles` 中的列、行必须是相应级别（0–24）的有效墨卡托列号和 TMS 行号。
- 两者若声明 `dh_profile`，必须可读为整数 `1`。每层 MVT 版本须为 2，`extent` 须为正整数；规范化后地理物标顶点的经度须在 −180° 至 180° 内、纬度须为有限值。

物标与单位按下列规则处理；[4.5](/developers/chartset/tiles/#4.5) 的拒绝条件，以及网格换算、属性类型固化、多点拆分和 `M_COVR` 比例尺回填同样适用：

| 项目 | 规则 |
| --- | --- |
| 水深区范围 | 每个 `DEPARE` 面都有可读的 `DRVAL1`、`DRVAL2`，每个 `DRGARE` 面都有可读的 `DRVAL1`；空串按缺失处理。`DEPARE`、`DRGARE` 层里不带 `dh_boundary = 1` 的线在规范化时丢弃，不拒绝；层里有点则拒绝。上下限不能颠倒。整包至少有一个可读的水深区（有 manifest 的海图集不要求，[4.5](/developers/chartset/tiles/#4.5)）。 |
| 覆盖声明 | 归档须按 [4.5](/developers/chartset/tiles/#4.5) 声明 `M_COVR` 覆盖（`CATCOV = 1`），至少一张瓦片的本体内须有净覆盖；否则整包拒绝（V1）。 |
| 逐点测深 | 存在的每个 `SOUNDG` 必须是独立点并带可读的 `DEPTH`。 |
| 深度单位 | `dh_profile=1` 声明米制，可不提供 `M_UNIT`；若提供了单位声明，不能与深度几何冲突。公开剖面以 `M_UNIT` 面中 `DUNITS=1` 的范围确认米制，须覆盖相应深度几何；非米制范围与深度几何重叠，或 `M_UNIT` 的单位或范围读不出，都拒绝。 |
| 可见面的边线 | 不校验。公开剖面中，[5.1](/developers/chartset/data/#5.1) 里几何含“边线”的各类（`TUNNEL`、`RECTRC`、`FERYRT`、`SBDARE` 除外），由 App 从面环生成同层 `dh_boundary=1` 的边线，替换输入里的边线；沿瓦片边框的段不生成。`dh_profile=1` 的边线原样保留，下述合并的情形除外。生成前，同一瓦片同一层里属性相同、相接或重叠的几块面先合并成一个面再画边线，所以单元切口不出现边线；`dh_profile=1` 中发生了这种合并的物标，该瓦片里它原有的边线换成合并后生成的边线。这里比较属性只看 S-57 属性目录内的属性，其中不计的几项同 [4.3](/developers/chartset/tiles/#4.3)；目录外的字段不比较。[5.1](/developers/chartset/data/#5.1) E 组写“面”的各类（`TSEZNE`、`FERYRT`、`RECTRC` 除外）另有三点：合并时，相隔不到 1 pt（一张瓦片按 512 pt 计）的缝也连上；发生合并的，合并出的面替换原来的几块，接缝处的小台阶被抹平，瓦片边框上的顶点不动；同层里属性与某个面相同、并且落在该面内的点要素被丢弃。有 manifest 的海图集不做这些处理，只保留写入的边线（[4.5](/developers/chartset/tiles/#4.5)）。 |

缺少物标种类（浮标、陆地、灯标、测深点或限制区）不拒绝。可选信息缺失或读不出（例如 `dh_prev_valdco`、`dh_drval1`、来源单元）不拒绝，读不出的可选值删除；可选增强信息的缺项记录在 `vector-import.json`。

依据：[MBTiles 1.3](https://github.com/mapbox/mbtiles-spec/blob/master/1.3/spec.md)、[MVT 2.1](https://github.com/mapbox/vector-tile-spec/tree/master/2.1)、S-57 3.1 物标／属性目录，以及 [GDAL S-57 driver](https://gdal.org/en/stable/drivers/vector/s57.html) 的类名分层、拆点与 DEPTH、列表表达。

## 7.2 一次单向规范化

原归档只读，不在原文件上补字段。不论输入是哪种容器，规范化成功后输出：

```text
manifest.json       formatVersion "2.0"，tileProfile 1，source.type "external"
chart.pmtiles       PMTiles v3，dh_profile 1，gzip MVT，extent 4096，XYZ → Hilbert ID
vector-import.json  输入剖面、实际图层、扫描瓦片数与可选增强信息的缺项
```

- 含多个点的 Point 要素拆成每点一个要素，各带拆分前的全部属性。公开剖面及 `SOUNDG` 的原 `id` 被清除。其他保留 `id` 的多点要素，拆出的点共用该 `id`（[4.1](/developers/chartset/tiles/#4.1)）。多点 `SOUNDG` 不拆，按 [7.1](#7.1) 的逐点测深要求拒绝。
- 输入里没有 `dh_area_symbol` 层时，App 为它生成区域符号（[4.2](/developers/chartset/tiles/#4.2)），用的是 `RESARE`、`CTNARE`、`ACHARE`、`MIPARE`、`DMPGRD`、`SPLARE`、`MARCUL`、`CBLARE`、`PIPARE`、`PRCARE`、`ISTZNE`、`OSPARE`、`TSSLPT`、`TSSRON`、`TSSCRS`、`DWRTPT`、`TWRTPT`、`RCTLPT`、`FAIRWY`、`RECTRC` 的面。从最深一级起逐级向浅处理，到 10 级为止：
  - 每一级先把这一级的面归入更深各级已建立的区域：面的不可达极点（面内离边界最远处）落在某个区域里，就属于该区域，不另建。按从深到浅的顺序逐级找；每一级先找同类、属性相同的区域（不可达极点不在其中时，面的外接矩形中心落在区域的外接矩形里也算），该级没有这样的区域时，找物标类、符号（`dh_symbol` 的值）以及 `RESTRN` 是否含禁止类的值（1、3、5、7、9、11、13–16、18、20、22–26）都相同的区域。
  - 归不进去的面，在这一级的全部瓦片里同类、属性相同的合并，每个连通的部分算一个新区域；它的锚点和站位按这一级的面和这一级瓦片里的航标本体、灯计算。所以更深的级别没有画、只在较浅级别画出的区域也有符号。
  - 按 4.2 的规则选符号、放点：方向箭头写进 10 级起的瓦片，其余符号写进 12 级起的瓦片，`information` 不写点。点只写进实际画出该区域的瓦片，从某一级起才建立的区域，更深的级别没有它的点。同一区域在各级的点都按建立它的那一级计算，较浅级别的面只决定点写不写，不改变位置。
  - 生成的点携带所属面的非 `dh_` 属性和物标类，并继承其规范化后的要素 id（若有）。
  - 输入任一张瓦片已含 `dh_area_symbol` 图层（没有要素也算）时不生成。有 manifest 的海图集按同样规则生成，见 [4.5](/developers/chartset/tiles/#4.5)。
- **面状地名**：单份 PMTiles 或 MBTiles 同样按 [4.5](/developers/chartset/tiles/#4.5) 处理命名面，把生成的固定标注点写入输出的 `chart.pmtiles`。输入不能自带 `dh_area_name`；是否自带 `dh_area_symbol` 不影响面状地名标注点的生成。
- 输出的缩放与范围来自实际数据；`id` 取输入内容的指纹，同样的内容再导入替换前一次导入（[2.3](/developers/chartset/manifest/#2.3)）；`createdAt` 是本次生成时间，不是测绘日期。按 [4.5](/developers/chartset/tiles/#4.5) 回填 `M_COVR` 比例尺时，`maximumZoom` 和 `bounds` 也取这里生成的值。
- 识别通过不是海图真实、完整、最新或航行安全的认证。

## 7.3 按处理办法分错误码

以下是日志中的代码与对应的中文提示；包结构错误另见 [6.3](/developers/chartset/self-check/#6.3)。

| 代码 | 用户提示 | 制作方排查 |
| --- | --- | --- |
| V1 | 这份海图含有水深区，但制作方未声明覆盖范围，无法导入。 | 按 [4.5](/developers/chartset/tiles/#4.5) 补写有效的 `M_COVR` 覆盖面，属性写 `CATCOV = 1`。 |
| V1 | 无法导入这份海图。请向提供方索取原始电子海图或定海海图集。 | 按日志详情里的原句排查编码、网格、图层名、深度和单位范围（[7.1](#7.1)、[4.5](/developers/chartset/tiles/#4.5)），例如 `瓦片网格范围必须是正整数`、`几何超出标准海图网格可编码的范围`。补写 manifest 不会补齐实际数据。 |
| V2 | 海图文件无法读取，请重新获取文件后再导入。 | 检查 MBTiles 的表与数据类型、MVT 能否解码。识别容器阶段的拒绝另见 [6.3](/developers/chartset/self-check/#6.3)。 |
| V3 | 这里有 2 份海图，无法一起导入。请一次只导入一份。 | 此例有两份矢量归档；提示中的数量是实际份数。分开打包或制作有清单的单一海图集（[1.2](/developers/chartset/structure/#1.2)）。 |

只在没有 manifest 时出现的详情：V1 有 `瓦片行号声明不是 MBTiles 的 TMS 网格`、`瓦片投影不是 MBTiles 的 Web Mercator 网格`、`无法识别这个矢量瓦片编码`、`瓦片地址超出墨卡托网格`、`不支持这个瓦片剖面声明（当前需要 dh_profile=1）`、`跨日期变更线或越界覆盖范围暂不支持`、`没有可读取的水深区数据`，以及公开剖面的 `深度单位未明确（<层> 没有 M_UNIT.DUNITS 米制范围）`、`深度单位未明确（<层> 不完全位于已声明的米制范围）`；V2 有 `SQLite 数据库无法打开`、`SQLite 表或视图无法读取`、`MBTiles 元数据无法读取`、`瓦片地址或数据类型无效`。两种输入共有的原句见 [4.5](/developers/chartset/tiles/#4.5)。
