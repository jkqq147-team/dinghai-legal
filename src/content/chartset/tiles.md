---
title: 4. chart.pmtiles：瓦片内容
description: 瓦片的坐标系与编码、图层与属性、几何、缩放级别与用途带，以及安装时的校验与规范化。
---

## 4.1 坐标系与编码

- 瓦片网格：Web Mercator（EPSG:3857）的标准 `z/x/y` 四叉树。坐标由 WGS84 经纬度投影而来。
- 编码：Mapbox Vector Tile 2.1（protobuf），按归档头部的 `tileCompression` 写入瓦片数据区（样例为 gzip，[3.1](/developers/chartset/mbtiles/#3.1)）。
- `extent` 写正整数，建议直接用 `4096`；安装时 App 把每层换算到 `4096`（[4.5](/developers/chartset/tiles/#4.5)）。四周缓冲建议 `80` 个单位（按 4096 计），几何裁到瓦片加缓冲范围。
- 面：外环在瓦片坐标（y 向下）中面积为正（顺时针），内环（洞）为负，遵循 MVT 2.1。
- 要素 id（MVT feature id）可选。写了的话，**同一 source-layer 里不同物标的 id 应当在整个海图集内唯一，至少在相邻瓦片与 overview 之间唯一**，不要逐瓦片从 1 重新编号：同一 source-layer 里 id 相同的要素，一次点选只报告一个。
  - 面和由它派生的边线（`dh_boundary = 1`，[4.3](/developers/chartset/tiles/#4.3)）可以共用一个 id。
  - 拆开的水深点（`SOUNDG`）不得共用 id：各用不同的 id，或都不写 feature id。

## 4.2 图层与属性

- **source-layer 名必须是大写的 S-57 物标类缩写**，与 IHO S-57 物标目录完全一致（例如 `DEPARE`、`LIGHTS`）；例外只有可选的 `dh_coverage` 和 `dh_area_symbol`（下两条）。有别的层名（包括大小写不符、没有要素的层）时整包被拒绝（[4.5](/developers/chartset/tiles/#4.5)）。
- **覆盖边界线 `dh_coverage`**（可选）：整个海图集数据覆盖范围的外边界，闭合的 LineString/MultiLineString，不带属性；内部各来源之间的接缝不写。地图不画这一层，也不报告。
- **区域符号 `dh_area_symbol`**（可选）：Point 要素，带字符串字段 `dh_symbol`，可带数值字段 `dh_minzoom`（见下表）和 `ORIENT`。带 `ORIENT` 的点画成方向箭头（见下文）；其余每个点，地图画一个 `dh_symbol` 指定的区域符号：12.5 级起淡入，13 级起完全显示；写了 `dh_minzoom` 的点，浅于该级不画，`dh_minzoom` 浅于 12.5 的点也从 12.5 级起才淡入。符号画在点上；若该位置已被先放下的文字（水深数字、名称等）或另一个区域符号占住，这一级直接省略，不再移位。判断是否占住时，区域符号四周另留避让边距：刚出现时宽（最多 24 pt），越放大越窄，15 级起为 4 pt。所以生产方不必让点避开水深数字和名称，物标密集处画出的符号会比写入的点少。准星不把这些点作为独立物标报告，但在命中已画出的符号或方向箭头时，会在该点位置按 `dh_symbol` 关联并锁定包含它的可见列表面（[5.1](/developers/chartset/data/#5.1) E 组）。`chart.pmtiles`、`overview.pmtiles` 中任一张瓦片带 `dh_area_symbol` 图层（没有要素也算）时，App 两处都照用生产方的这一层，不生成；两处都没有时，App 安装时为它们生成（[4.5](/developers/chartset/tiles/#4.5)）。

  `dh_symbol` 取下列 13 个值之一，或在其后加 `+more`（符号旁多一个小“!”，表示 `RESTRN` 还有该符号没有表示的限制，例如 `noAnchoring+more`）；缺 `dh_symbol` 或取其他值的点不画（下文带 `ORIENT` 的方向箭头除外）。13 个值按相碰时先放的顺序是：`noEntry`（禁止或限制进入、避航区）、`noAnchoring`（禁止或限制锚泊）、`noFishing`（禁止或限制捕鱼、拖网）、`roundabout`（环形分道）、`caution`（注意）、`windFarm`（风电场）、`anchorage`（锚地）、`cable`（电缆区）、`farm`（养殖场）、`information`（信息）、`laneDirectionUndefined`（没有给出通航方向的航路，与通航分道箭头同色的“?”）、`trackDirectionUndefined`（没有给出通航方向的推荐航迹，灰色的“?”）、`laneTwoWayUpright`（屏幕上竖直的双向箭头，用于没有给出方向的深水航路段）。其中 `information`（含 `information+more`）的点地图不画，App 生成这一层时也不写这种点；这个区域在准星“此处还有”里那一行仍用信息图标（[5.1](/developers/chartset/data/#5.1) E 组）。区域符号大小是点状符号的 0.85 倍。

  带 `ORIENT` 的点画成方向箭头，样式由 `dh_symbol` 的前缀决定：`trafficLane:` 是通航分道的单向箭头；`track:` 是推荐航迹、航道用的灰色单向箭头；`twoWayLane:` 是与通航分道箭头同色、两端各有一个箭头的双向箭头；`twoWayTrack:` 不画（双向的推荐航迹、航道不画箭头）。`ORIENT` 写 0–360 的数值，是箭头所指的方向（自真北顺时针的度数；双向箭头指向这个方向和它的反方向），箭头方向固定在地图上。箭头 10 级起淡入，10.5 级起完全显示；写了 `dh_minzoom` 的点，浅于该级不画。箭头不参与上述避让，写一个点就在该点画一个。箭头大小按缩放级别线性插值：10 级为 8 pt，12 级为 18 pt，14 级为 24 pt，15 级及更深为 30 pt；12 级起大于普通点状符号，以突出航道流向。App 写这种点时，`dh_symbol` 是上述前缀之一后接同一度数（整数度不带小数，例如 `trafficLane:45`、`track:270`），`ORIENT` 是这个度数的数值；生产方请两项一起写。

  App 从 S-57 生成海图、或在安装导入的海图集和矢量归档时生成这一层（[4.5](/developers/chartset/tiles/#4.5)、[7.2](/developers/chartset/vector-mbtiles/#7.2)），对 `RESARE`、`CTNARE`、`ACHARE`、`MIPARE`、`DMPGRD`、`SPLARE`、`MARCUL`、`CBLARE`、`PIPARE`、`PRCARE`、`ISTZNE`、`OSPARE`、`TSSLPT`、`TSSRON`、`TSSCRS`、`DWRTPT`、`TWRTPT`、`RCTLPT`、`FAIRWY`、`RECTRC` 的面这样选符号：

  - `TSSLPT`：`ORIENT` 是 0–360 的数值时，写 `dh_symbol = "trafficLane:<ORIENT>"` 和数值字段 `ORIENT`，画成方向箭头；没有 `ORIENT` 或读不出时写 `caution`。
  - `TSSRON` → `roundabout`；`TSSCRS` → `caution`。
  - `RCTLPT`：`ORIENT` 是 0–360 的数值时，写 `dh_symbol = "trafficLane:<ORIENT>"` 和数值字段 `ORIENT`；否则写 `laneDirectionUndefined`。
  - `DWRTPT`、`TWRTPT`、`FAIRWY`、`RECTRC`：`ORIENT` 是 0–360 的数值、并且 `TRAFIC` 为 1–4 时，写方向箭头和数值字段 `ORIENT`。`TRAFIC` 为 1、2、3（单向）时，`DWRTPT`、`TWRTPT` 写 `trafficLane:<ORIENT>`，`FAIRWY`、`RECTRC` 写 `track:<ORIENT>`；`TRAFIC` 为 4（双向）时，`DWRTPT`、`TWRTPT` 写 `twoWayLane:<ORIENT>`，`FAIRWY`、`RECTRC` 写 `twoWayTrack:<ORIENT>`。缺 `ORIENT` 或 `TRAFIC`、或读不出时，`DWRTPT` 写 `laneTwoWayUpright`，`TWRTPT` 写 `laneDirectionUndefined`，`RECTRC` 写 `trackDirectionUndefined`，`FAIRWY` 不写点。
  - 其余各类按下列顺序取第一个成立的：
    1. `RESTRN` 含 7、8、14 → `noEntry`；否则含 1、2 → `noAnchoring`；否则含 3、4、5、6 → `noFishing`。`RESTRN` 还有这一组以外的值时加 `+more`。
    2. `OSPARE` 的 `CATPRA` 只含 9（风电场）→ `windFarm`；`RESTRN` 有任何值时加 `+more`。
    3. `RESTRN` 含 1–14 以外的值，或物标类是 `CTNARE`、`MIPARE`、`SPLARE`、`PRCARE`、`ISTZNE`、`OSPARE`，或 `RESARE` 的 `CATREA` 含 1、8、9、12、14、19、25 → `caution`。
    4. `ACHARE` → `anchorage`；`CBLARE` → `cable`；`MARCUL` → `farm`。
    5. 其余（`RESARE`、`DMPGRD`、`PIPARE`）：`RESTRN` 含 9–13，或物标类是 `DMPGRD`、`PIPARE`，或 `CATREA` 含 4、5、6、7、10、18、20、22、23、24、27、28 → `information`；否则 `caution`。

  生产方自带的区域符号点应与所在区域对应：准星命中该符号或箭头时，会在点的位置按 `dh_symbol` 关联并锁定包含它的可见列表面，所以点应放在对应区域面内，且 `dh_symbol` 与该面按上文规则得出的值一致。App 自己生成这一层时这样放，生产方可照此放置：

  - 同一物标类、属性相同（比较方式见 [4.3](/developers/chartset/tiles/#4.3)）且相接或重叠的面合成一个区域。
  - 每个区域有一个锚点：区域最大一块的不可达极点（区域内离边界最远处），能做到时离航标本体和灯至少 60 米。
  - 每个区域写一个符号点：不细长的区域写在锚点，细长的区域写在下面的主轴中部站位，无法生成中部站位时用锚点。方向箭头从 10 级起的瓦片写入，其余符号只写进 12 级及更深的瓦片。`windFarm`、`anchorage`、`cable`、`farm`（含 `+more`）要等到点周围 45 pt 内（按该级换算，一张瓦片按 512 pt 计）没有这个区域自己的边界的那一级才写入，至 18 级仍不满足就不写；其余符号不等。不细长的区域只有这一个点。
  - 细长的区域（最大一环的最小外接矩形，可旋转，长边至少是短边的 2 倍）沿主轴设固定站位：中部站位就是上一条的符号点，不受下面的 12 pt 门槛限制。方向箭头和 `noEntry`、`noAnchoring`（含 `+more`）的细长区域另沿主轴设其他站位，其余符号的细长区域只有中部站位一个点。其他站位 11 级起，从主轴中点向两侧按该级 115 pt 的间距设候选站位（一张瓦片按 512 pt 计），候选位置离主轴端部至少留该间距的四分之一；每深一级增加候选位置，原有候选位置不动，至 18 级为止，不再按当前级别把整条主轴等分。
  - 每个站位的点只按整个区域计算，不随瓦片或当前缩放重新选。中部站位取以主轴中点为中心的条带；条带宽度取首次能在两侧容纳候选站位那一级的 115 pt（至 18 级仍容纳不了则用 18 级），且不超过主轴长度的一半。其他站位的条带，以候选位置为中心，宽度为该候选位置首次纳入那一级的 115 pt。在条带与区域相交后最大的一块里选点，让它尽量远离区域边界和条带边缘；其他站位还避开相邻的、较浅级别纳入的候选站位，以到这些点的距离减去条带宽度四分之一，与到区域边界、条带边缘的距离一起取最小值，再找这个最小值最大的点。站位不按锚点的 60 米规则避让航标本体和灯。
  - 除中部站位外，上述最小距离按显示级别换算后至少为 12 pt（方向箭头为 4 pt）才写入；某一级不够宽的站位，等到更深一级满足门槛时在同一位置加入，至 18 级仍不满足就不写。放大只增加站位，已生成的站位不换位置；实际画出的符号仍按上文避让文字和其他区域符号。
  - 最深一级的瓦片同时带更深各级（至 18 级）才写入的点，各带 `dh_minzoom`。
  - 符号是 `caution` 的 `CTNARE`，在符号是 `noEntry`、`noAnchoring`、`noFishing`（含 `+more`）的 `RESARE` 以及 `ACHARE`、`CBLARE`、`MARCUL` 的范围内不放点。
  - 点只写在该级瓦片画出这个区域的地方；细长区域的站位若因轮廓简化略落在面外，距该瓦片所画区域的边界不超过 16 级网格的 24 个单位（该网格一张瓦片为 4096 个单位，换算到瓦片所在级别至少取 1 个单位）时也写入。同一张瓦片里相距不到 8 pt 的相同符号只写一个。
- **面状地名**：要标注 `SEAARE`、`LNDARE`、`BUAARE`、`LNDRGN` 的面，在面要素上写非空的 `NOBJNM` 或 `OBJNAM`；App 优先取 `NOBJNM`，没有可用的 `NOBJNM` 才取 `OBJNAM`。生产方不提供地名标注点。`dh_area_name` 是 App 的安装产物（[4.5](/developers/chartset/tiles/#4.5)），不在输入图层白名单内，输入带这一层（即使是空层）会被拒绝。
- **区域边线**：只画带 `dh_boundary = 1` 的可见边线（[4.3](/developers/chartset/tiles/#4.3)），不沿面补画轮廓。单元接缝、瓦片切边、被更详细单元覆盖处等裁切口没有边线，保持开口。
- **属性名 = S-57 属性缩写**，大写；定海派生字段除外（见下文）。属性值按 S-57 属性类型编码：

  | S-57 类型 | 瓦片中的值 | 例 |
  | --- | --- | --- |
  | E（枚举）、I（整数） | 整数 | `CATWRK: 2`、`WATLEV: 3` |
  | F（浮点） | 浮点 | `DRVAL1: 5.0`、`VALSOU: 6.5` |
  | L（列表） | 逗号分隔的字符串 | `COLOUR: "3,4,3"`；单值也写成字符串 `"4"` |
  | A、S（文本） | 字符串 | `OBJNAM: "Sample 1"`、`SIGGRP: "(1)"` |

  “值未知”的属性不要写（不要写空串或 0）。

  安装时 App 按上表固化 S-57 属性的类型（[4.5](/developers/chartset/tiles/#4.5)）：E、I 取整数，或数值等于整数的浮点、字符串（`3.0`、`"3"` 都存为 `3`）；F 取数值或数字字符串，存为浮点；L 取逗号分隔的整数，也接受单个整数和 `(个数:值,值)` 写法（如 `(2:3,4)`），存为不带空格的逗号分隔字符串（`"3,4"`）；A、S 只取字符串。读不出的值（包括空串）从要素上删除，不拒绝；`SOUNDG.DEPTH`、`DEPARE.DRVAL1`、`DEPARE.DRVAL2`、`DRGARE.DRVAL1` 例外，见 4.5。
- **深度一律米**：`DRVAL1`、`DRVAL2`、`VALDCO`、`VALSOU`、`DEPTH` 都是米制，正值向下，负值是干出高度。
- **等深线分级**：主档等深线包括 `VALDCO` 为 0、2、5、10、15、20、30、50、100、200、500、1000、2000、3000、4000、5000 米的线、没有 `VALDCO` 的线，以及数值等于用户当前所选安全水深或深水等深线的线；主档默认显示。其余精细加密等深线只在启用精细等深线时显示（默认关闭），且永不标数。安全等深线和 `VALDCO` 为 0 的干出线另按各自画法显示；其他主档等深线 6.5 级起淡入、7 级起完全显示，其中 `VALDCO` 大于 10 米且大于安全水深两倍的，12.5 级起才淡入、13 级起完全显示。13 级起仅对有 `VALDCO` 的主档等深线标数（[4.4](/developers/chartset/tiles/#4.4)）。
- **定海派生字段**用 `dh_` 前缀；例外是 `SOUNDG` 的 `DEPTH`（[5.1](/developers/chartset/data/#5.1) A 组）。

  | 字段 | 值 | 含义 |
  | --- | --- | --- |
  | `dh_boundary` | 整数 `1` | 这条线是同层面状物标的可见边线（[4.3](/developers/chartset/tiles/#4.3)）。 |
  | `dh_drval1` | 浮点，米，可选 | 在点状 `UWTROC`、`WRECKS`、`OBSTRN` 和面状 `WRECKS`、`OBSTRN` 上：同一单元里包含或接触该点（面：轮廓上任一顶点）的 `DEPARE`、`DRGARE` 中最大的 `DRVAL1`，没有 `DRVAL1` 的水深区按 −1 计；没有这样的水深区就不写。地图用它判断危险物是否在安全水域里：不写时，点状危险物和面状 `WRECKS` 按在安全水域里处理；面状 `OBSTRN` 必须显式提供且不浅于安全水深才视为在安全水域内，不写时不会提升为孤立危险物（[4.4](/developers/chartset/tiles/#4.4) 表下）。 |
  | `dh_prev_valdco` | 浮点，米，可选 | 只在带 `VALDCO` 的 `DEPCNT` 上：同一单元里比它浅的 `DEPCNT` 中最大的 `VALDCO`，写 `max(更浅值, 0)`；没有更浅的写 `0`。 |
  | `dh_has_body` | 整数 `1`，可选 | 只在 `LIGHTS` 点上：同一单元里有与灯坐标完全相同的 `BOYSPP`、`BCNSPP`、`BOYSAW`、`BCNSAW`、`LITFLT`、`LITVES`、`BOYLAT`、`BCNLAT`、`BOYCAR`、`BCNCAR`、`BOYISD`、`BCNISD` 点时写 `1`；否则不写，不能仅凭附近有本体或 `FFPT` 关系写入。 |
  | `dh_verdat` | 整数，可选 | 只在带 `VERCSA`、`VERCLR`、`VERCCL`、`VERCOP` 任一的 `BRIDGE`、`CBLOHD`、`PIPOHD` 上：该物标全部净空所依据的 S-57 `VERDAT` 基准代码，对整个物标成立；其他物标上的该字段忽略。推导、必须省略的情形与判定规则见 [5.1](/developers/chartset/data/#5.1) C 组。省略永远允许，但 App 不会把该物标判为“可过”。 |
  | `dh_sectors` | 字符串，可选 | 只在 `LIGHTS` 点上：同一位置的扇区灯和定向灯合成一站时，全站的扇区和方向。App 转换 S-57 时，同一单元里坐标完全相同的扇区灯和定向灯记录（[5.1](/developers/chartset/data/#5.1) D 组）合成一站，全向灯不参与；按瓦片合站，只合并这张瓦片写入、`dh_minzoom` 相同（都不写也算相同）的记录，至少两条才成站；单独一条不写这些字段。站里第一条能写出灯质的记录（都写不出时取第一条）是主记录，写全站的编码；其余记录写 `hub`，地图上不画它们的扇区、圆点和灯质，准星仍读得到。编码每个扇区或方向一段，段间用 `;` 分隔：扇区 `s:<SECTR1>,<SECTR2>,<可见度>,<颜色>`，定向灯 `d:<ORIENT>,<可见度>,<颜色>`。度数为 0–360，照写 S-57 原值；可见度 `l` 正常，`f` 微弱（`LITVIS` 含 3 或 8），`o` 遮蔽（`LITVIS` 含 7，留空不画）；颜色 `3` 红、`4` 绿、`6` 黄（`COLOUR` 为 1、6、9、11 的都写 `6`），交替的两种颜色用 `+` 连接，留空画品红。例：`s:0,120,l,3;s:120,240,l,4;s:240,0,l,6`。整个值无法解析时，这盏灯不画扇区，画成以自身位置为中心的灯色圆点。 |
  | `dh_light_label` | 字符串，可选 | 只在写了 `dh_sectors` 编码的主记录上：全站合并后的灯质，后接灯高和射程，例如白、红、绿三个 `Fl 4s` 扇区、灯高都是 21 米、射程 15、11、11 海里，合成 `Fl.WRG.4s 21m 15-11M`。灯高（`HEIGHT`）和射程（`VALNMR`）四舍五入到整米、整海里，只取能写出灯质的记录，不大于 0 的不算；这些记录的灯高只有一种时才写灯高；射程写最大和最小值，两者相同时只写一个（如 `8M`）。与主记录自己的标注（[5.1](/developers/chartset/data/#5.1) D 组）相同时不写。地图在灯旁显示它，代替主记录自己的标注。 |
  | `dh_light_colour` | 字符串，可选 | 只在写了 `dh_sectors` 编码的主记录上：概览圆点的颜色，按 `COLOUR` 代码写。全站未遮蔽的扇区只有一种颜色时写 `3`、`4` 或 `6`，否则写 `multi`；与主记录自己 `COLOUR` 得出的圆点颜色相同时不写。地图用它代替 `COLOUR` 给圆点上色，`1`、`3`、`4`、`6` 以外的值画品红。 |
  | `dh_surface_cell` | 字符串，可选 | 数据的来源单元名。 |
  | `dh_surface_cscl` | 整数，可选 | 来源单元的编辑比例尺分母；与非空的 `dh_surface_cell` 一起提供时使用。在 `CATCOV` 为 1 的 `M_COVR` 上是这块覆盖范围的比例尺分母，没写时安装时回填（[4.5](/developers/chartset/tiles/#4.5)）。 |
  | `dh_virtual_aid` | 字符串，可选 | 只在 `NEWOBJ` 点上：有该字段就采用虚拟航标的显示级别（[4.4](/developers/chartset/tiles/#4.4)）。 |
  | `dh_symbol` | 字符串 | 只在 `dh_area_symbol` 点上：画哪个区域符号或方向箭头（见上文）。 |
  | `dh_minzoom` | 数值，可选 | 任何图层的要素都可以写：地图从这一级起才画这个要素，浅于该级准星也读不到它；不写则不限。与 [4.4](/developers/chartset/tiles/#4.4) 的起画级别同时生效，两者都满足才画。`dh_area_symbol` 点的用法见上文。 |

  安装时，`dh_boundary`、`dh_has_body` 按整数，`dh_minzoom`、`dh_prev_valdco`、`dh_drval1` 按数值固化，`dh_surface_cscl` 只保留正整数，读不出的删除；表中其余字段原样保留。

## 4.3 几何

| 几何 | MVT 类型 | 用于 |
| --- | --- | --- |
| 点 | Point | 点物标、水深点。航标类规范要求单点 Point（[5.1](/developers/chartset/data/#5.1) D 组）。 |
| 线 | LineString / MultiLineString，**不带** `dh_boundary` | 线物标：等深线、岸线、电缆、航线等。 |
| 面 | Polygon / MultiPolygon | 面物标。面本身没有可见边线。 |
| 边线 | LineString，带 `dh_boundary = 1` 和该物标的全部属性，放在**同一个** source-layer | 面状物标的可见边线。 |

边线单独写，是为了让单元接缝、被遮罩的边、只沿数据界限的边都不出现：生产方只写真正应该看见的那几段。不写边线，那个面就没有可见边界。

**被单元切开的面先合并，再生成边线。** 从多个单元（`dh_surface_cell`）切出面时，同一物标类里属性相同、并且相接或重叠的几块是同一个面：先把它们合并，再从合并后的面生成 `dh_boundary = 1` 的线，单元切口（无论在瓦片内部还是沿瓦片边框）都不写成边线。比较属性时不计 `dh_` 开头的字段和 `SCAMIN`、`SCAMAX`、`TXTDSC`、`NTXTDS`、`PICREP`、`RECDAT`、`RECIND`、`SORDAT`、`SORIND`，其余属性全部相同才算同一个面。按 manifest 导入的海图集，App 安装时保留写入的边线，不重算、不替你合并，照写入的画；切口写成了边线，地图上就有这条线。

## 4.4 缩放级别与用途带

- 每一级显示和点选读的都是这一级（深于 `maximumZoom` 时是最深一级）的瓦片，有概览瓦片集时另加 [3.3](/developers/chartset/mbtiles/#3.3) 的概览。所以**一个物标在它出现的每个缩放级别都要带齐[第 5 节](/developers/chartset/data/)要求的属性**，只放在最深一级不够。建议在 `minimumZoom`–`maximumZoom` 之间凡有数据处都写（可以省掉的浅级别见下文）；某一级不写某个物标，在那一级就点选不到它。
- **写进某一级，不等于在那一级就画出来、能点选。** 导入的海图集（包括按[附录 7](/developers/chartset/vector-mbtiles/)导入的独立矢量归档）中，标有淡入的画法从「淡入」所列级别起由透明渐变，到「显示级别」达到正常不透明度；没有淡入的，从「显示级别」起直接显示。浅于起画级别时不画，准星也不会经由这一画法读到该物标；要素写了 `dh_minzoom`（[4.2](/developers/chartset/tiles/#4.2)）时，浅于该级同样不画、读不到。这些级别是定海自己选定的，S-52 没有规定地图缩放级别。

  | 显示级别 | 淡入 | 物标类 | 画法 |
  | --- | --- | --- | --- |
  | 7 | 6.5 起 | `DEPCNT` | 线，安全等深线、干出线（`VALDCO` 为 0）和下文 13 级一行的主档等深线除外 |
  | 8 | 7.5 起 | `RESARE`（`RESTRN` 含 7、8、14，或 `CATREA` 含 1、9、14） `MIPARE` `MARCUL` `CBLARE` `PIPARE` `PILBOP` `OSPARE` `SNDWAV` `WEDKLP` | 边线 |
  | 8 | 7.5 起 | `FAIRWY` `PRCARE` `DWRTPT` `ISTZNE` `TSSRON` `TSSCRS` `TWRTPT` `RCTLPT` `RECTRC` `FERYRT` | 边线 |
  | 8 | 7.5 起 | `TSEZNE` | 面 |
  | 8 | 7.5 起 | `TSELNE` `TSSBND` `DWRTCL` `RECTRC` `RCRTCL` `NAVLNE` `FERYRT` `MARCUL` `RDOCAL` | 线 |
  | 8 | 7.5 起 | `CBLSUB` | `CATCBL` 为 6 的线 |
  | 8 | 7.5 起 | `OBSTRN` `WRECKS` `UWTROC` | 画成孤立危险物的点；`OBSTRN`、`WRECKS` 的面也是，符号画在面的中央（例外见表下） |
  | 8 | — | `LIGHTS` | 点，画成灯色圆点（`dh_sectors` 为 `hub` 的不画）；11.5–12 淡出，由灯光符号接替。次要灯的圆点参与文字和符号的避让（四周留 6 pt 边距，射程大的先放），放不下的这一级不画；次要灯指没有 `dh_has_body`、`dh_sectors`，没有同时写 `SECTR1` 和 `SECTR2`，不是 `CATLIT` 含 1 或 16 并带 `ORIENT`，且 `VALNMR` 小于 5 或不写的灯。其余灯的圆点都画 |
  | 9 | — | `SLCONS` `BRIDGE` `CAUSWY` `DAMCON` `DYKCON` `PONTON` `FLODOC` `HULKES` `DRYDOC` `PYLONS` `GATCON` | 面和边线 |
  | 9 | — | `SLCONS` `BRIDGE` `CAUSWY` `DAMCON` `DYKCON` `PONTON` `FLODOC` `GATCON` `CONVYR` `OILBAR` `CANALS` `RIVERS` `CBLOHD` `PIPOHD` | 线 |
  | 9 | — | `BUISGL` `RUNWAY` `SILTNK` `LNDMRK` `PRDARE` `AIRARE` | 面和边线 |
  | 9 | — | `TUNNEL` | 边线；面（透明查询面，不绘填色，供准星读取） |
  | 10 | — | `SEAARE` `LNDARE` | 面状地名（[4.5](/developers/chartset/tiles/#4.5)）；`SEAARE` 的点、线名称也从这一级起 |
  | 10.5 | 10 起 | `dh_area_symbol` | 带 `ORIENT` 的点，画成方向箭头（[4.2](/developers/chartset/tiles/#4.2)） |
  | 10.5 | 10 起 | `RECTRC` `DWRTCL` `RCRTCL` | 线上重复的方向箭头或“?”（[5.1](/developers/chartset/data/#5.1) E 组） |
  | 11 | — | `SOUNDG` | 点，画成水深数字 |
  | 11 | — | `LNDRGN` `BUAARE` | 名称（面的名称按 [4.5](/developers/chartset/tiles/#4.5) 生成标注点） |
  | 12 | 11.5 起 | `CTNARE` `ACHARE` `DMPGRD` `SPLARE` `FSHFAC` `HRBARE` `SUBTLN` `FSHGRD` `CTSARE` `ICNARE`，以及 `RESTRN` 不含 7、8、14 且 `CATREA` 不含 1、9、14 的 `RESARE` | 边线，画成品红细虚线（行政界线），此后逐渐加深、加粗，至 14.5 级 |
  | 12 | 11.5 起 | `BOYLAT` `BCNLAT` `BOYCAR` `BCNCAR` `BOYISD` `BCNISD` `BOYSAW` `BCNSAW` `BOYSPP` `BCNSPP` `LITFLT` `LITVES` `TOPMAR` `DAYMAR` `LIGHTS` | 点：航标本体、顶标（`DAYMAR` 画成顶标样式的日标牌）和灯光符号 |
  | 12 | 11.5 起 | `LIGHTS` | 扇区灯和定向灯（[5.1](/developers/chartset/data/#5.1) D 组）画成扇区和方向线，代替灯光符号 |
  | 12 | 11.5 起 | `RTPBCN` `RADRFL` `FOGSIG` `RADSTA` `RDOSTA` | 点 |
  | 12 | 11.5 起 | `NEWOBJ` | 带 `dh_virtual_aid` 的点（虚拟航标） |
  | 12 | 11.5 起 | `OBSTRN` `WRECKS` `UWTROC` | 其余的点 |
  | 12 | 11.5 起 | `OBSTRN` | `CATOBS` 为 7、8、10 或 `WATLEV` 为 7 的面：面中央的符号 |
  | 12 | 11.5 起 | `LNDMRK` `SILTNK` `OFSPLF` | 点 |
  | 12 | 11.5 起 | `TS_FEB` `CURENT` | 点，画成流向箭头（[5.1](/developers/chartset/data/#5.1) A 组） |
  | 12 | — | `OBSTRN` `WRECKS` `UWTROC` | 非孤立危险物点的水深（`VALSOU`），固定画在危险圈正中且不参与避让；孤立危险物点、`WATLEV` 为 1、2 的 `OBSTRN` 点和 `WATLEV` 为 4、5 的 `UWTROC` 点不画 |
  | 12 | — | `OBSTRN` `WRECKS` | 非孤立危险物面的水深（`VALSOU`），写在面的中央并参与文字避让；孤立危险物面不写，非孤立的 `WRECKS` 面只写 20 米及更浅的，`CATOBS` 为 7、8、10 或 `WATLEV` 为 7 的 `OBSTRN` 面不写 |
  | 12 | — | `RECTRC` `DWRTCL` `RCRTCL` `NAVLNE` | 沿线写的方位（`ORIENT`；`NAVLNE` 只写 `CATNAV` 为 1、2 的） |
  | 12 | — | `ROADWY` `RAILWY` `LNDELV` `FNCLNE` `SLOTOP` `VEGATN` `TUNNEL` | 线 |
  | 13 | 12.5 起 | `DEPCNT` | 主档等深线中 `VALDCO` 大于 10 米且大于安全水深两倍的线（安全等深线除外） |
  | 13 | 12.5 起 | `dh_area_symbol` | 不带 `ORIENT` 的点，画成区域符号（`dh_symbol` 为 `information` 的不画，[4.2](/developers/chartset/tiles/#4.2)） |
  | 13 | 12.5 起 | `MORFAC` `PYLONS` `WATTUR` `HRBFAC` `SMCFAC` `ACHARE` `ACHBRT` `PRDARE` `SNDWAV` `MARCUL` `PILBOP` `DMPGRD` `SISTAW` `SISTAT` | 点 |
  | 13 | 12.5 起 | `RDOCAL` `CTNARE` `SLCONS` `FORSTC` | 点 |
  | 13 | 12.5 起 | `NEWOBJ` | 不带 `dh_virtual_aid` 的点 |
  | 13 | 12.5 起 | `ACHBRT` `PILBOP` | 面中央的符号 |
  | 13 | — | `RDOCAL` | 点旁的频道（`COMCHA`，写成 `Ch 12` 的形式） |
  | 13 | — | `DEPCNT` | 有 `VALDCO` 的主档等深线数值；精细等深线不标数 |
  | 13 | — | `BRIDGE` `CBLOHD` `PIPOHD` | 净空（[5.1](/developers/chartset/data/#5.1) C 组）：线在中点旁沿线写一行，`BRIDGE` 的面在面内分行写 |
  | 14 | 13.5 起 | `ACHBRT` | 边线，画成品红细虚线（行政界线），此后逐渐加深、加粗，至 14.5 级 |
  | 14 | 13.5 起 | `BUISGL` `PILPNT` `WEDKLP` `CGUSTA` `CRANES` `AIRARE` `CTRPNT` `LNDELV` `SLOGRD` | 点 |
  | 14 | — | `ACHARE` | 名称 |
  | 14.5 | 13.5 起 | `CBLSUB` `PIPSOL` | 线（`CBLSUB` 中 `CATCBL` 为 6 的除外） |
  | 15 | 14.5 起 | `SBDARE` | 点（底质）；`WATLEV` 为 3、4 的面，在面的中央写底质，画礁石图案的面除外（[5.1](/developers/chartset/data/#5.1) F 组） |
  | 15 | — | `ACHBRT` | 符号旁的 `OBJNAM`（锚位编号），点和面都写 |
  | 15 | — | `HRBFAC` `SMCFAC` `BERTHS`，航标本体（`BOYLAT` … `LITVES` 共 12 类） | 名称 |
  | 15 | — | `TS_FEB` `CURENT` | 流速（`CURVEL`）或说明（`INFORM`） |
  | 15 | — | `LIGHTS` | 灯质，后接灯高和射程，例如 `Fl.4s 12m 8M`（主记录写了 `dh_light_label` 时显示它；`dh_sectors` 为 `hub` 的不画） |
  | 15 | — | `M_QUAL` | 面：透明查询层，不绘海图笔墨，仅供准星附带读取数据质量（[5.2](/developers/chartset/data/#5.2)） |
  | 15 | — | `MAGVAR` | 面、点、线：透明查询层，不绘海图笔墨，仅供准星附带读取磁差（[5.2](/developers/chartset/data/#5.2)） |

  孤立危险物由 App 按用户设置的安全水深判定（S-52 的孤立危险物规则），与 `VALSOU`、`WATLEV`、`CATWRK`、`CATOBS` 和 `dh_drval1`（[4.2](/developers/chartset/tiles/#4.2)）有关；`CATOBS` 为 7、8、10 或 `WATLEV` 为 7 的 `OBSTRN`（点和面都适用）不画成孤立危险物。点状 `UWTROC`、`WRECKS`、`OBSTRN` 和面状 `WRECKS` 缺少 `dh_drval1` 时按在安全水域里处理：按 `VALSOU`（没有时按 `WATLEV`、`CATWRK`、`CATOBS` 的缺省值）算是危险物、`WATLEV` 又不是 1、2 的，就画成孤立危险物；其中没有 `VALSOU`、没有 `dh_drval1`、`WATLEV` 未写或为 3 的，除 `CATWRK` 为 1、2、4、5 的 `WRECKS` 和 `CATOBS` 为 6 的 `OBSTRN` 外，到 12 级才完全显示（11.5 起淡入）。面状 `OBSTRN` 必须显式提供 `dh_drval1` 且不浅于安全水深才视为在安全水域内；缺 `dh_drval1` 时不会提升为孤立危险物，保留普通障碍物面样式。所以面状 `WRECKS` 不写 `dh_drval1` 时，即使整个面落在浅于安全水深的水深区里，也可能在面的中央画出孤立危险物符号；面状 `OBSTRN` 不写 `dh_drval1` 时，即使落在安全水域里，也不会画成孤立危险物。
- 表里没有的物标类和画法没有显示级别的限制，例如水深区 `DEPARE`、`DRGARE`（包括浅水图案），`LNDARE` 的面、线和点（小岛），岸线 `COALNE`，直线基线 `STSLNE`，安全等深线和干出线，`CANALS`、`DOCARE`、`LOKBSN`、`LAKARE`、`RIVERS` 的面，`OBSTRN`、`WRECKS` 的面、边线和线（包括 `OBSTRN` 面上的碍航图案），`SBDARE` 的边线、线和礁石图案，`SNDWAV` 的沙波图案和线，`BUAARE`、`OFSPLF` 的面和边线。
- 文字（水深数字、名称、灯质、非孤立危险物面的水深、等深线数值、潮流和海流的流速或说明、航线方位、锚位编号、无线电报告点频道、净空）和 `SBDARE` 底质会互相避让，放不下的不画；非孤立点状危险物的水深（`VALSOU`）固定画在危险圈正中，不参与避让。水深点只画成数字，数字被让掉时，那个水深点在这一级也点选不到。
- 一类物标的每种画法都在表中时，`chart.pmtiles` 里比其中最早开始画出（有淡入的按开始淡入算）的缩放所在那一级更浅的级别，写进这类物标也不会画出、点选不到，可以不写。例如 `FOGSIG` 从 11.5 级起淡入，要从淡入阶段就显示，须写入第 11 级瓦片；第 10 级及更浅的瓦片可以不写。两处例外照常写：最深一级（`maximumZoom`）在更深的缩放放大使用，`overview.pmtiles` 在深于 `overviewZoom` 的各级放大使用（[3.3](/developers/chartset/mbtiles/#3.3)）。`DEPCNT` 和 `OBSTRN`、`WRECKS` 还有不在表中的画法（安全等深线和干出线；面、边线和线），哪条是安全等深线、哪个点是孤立危险物又随用户设置的安全水深而变，所以浅级别也照常写。写进去的级别，仍按第一条带齐属性。
- 用途带（S-57 INTU，1 概览 … 6 靠泊）不是瓦片字段。生产方自行决定每个缩放级别用哪个比例尺的数据，原则是**同一级别、同一位置只放一套数据**：两套重叠时两套都会显示，点选也可能报告两套。有概览瓦片集时，`chart.pmtiles` 与放大后的 `overview.pmtiles` 合起来算（[3.3](/developers/chartset/mbtiles/#3.3)）。
- 某一级、某处既没有水深区面（`DEPARE`、`DRGARE` 的面）也没有陆地面时，下方的定海底图（海面、陆地与岸线）会透出；不要在这一级单独写陆地面（如 GSHHG 概览陆地），以免岸线不重合时出现两层岸线和夹在中间的杂色条。应在这一级写入真实的水深区面，或不写陆地面，整级交给定海底图。

## 4.5 安装时的校验与规范化

导入有 manifest 的海图集时，App 把它复制进自己的存储，在副本里按头部的 `minZoom`–`maxZoom` 逐张读出 `chart.pmtiles` 和 `overview.pmtiles` 的瓦片，校验、规范化后重新写出这两个文件。所选的原文件不改动，`manifest.json` 和附件照原样保存。

**拒绝**：有一项不通过，整个海图集不安装。日志方括号里的代码是 V1 或 V2，冒号后的详情带下表的原句（`<层>`、`<字段>` 换成实际名称），见 [6.3](/developers/chartset/self-check/#6.3)；给航海者的提示见 [7.3](/developers/chartset/vector-mbtiles/#7.3)。

| 情况 | 代码 | 详情中的原句 |
| --- | --- | --- |
| 头部 `minZoom` 大于 `maxZoom`，或 `maxZoom` 大于 24 | V1 | `瓦片缩放范围无效` |
| MVT 读不出，例如图层名为空、属性的键或值索引越界 | V2 | `MVT 瓦片内容无法读取` |
| 某层 MVT 版本不是 2（没写也算） | V1 | `无法识别这个 MVT 版本（当前支持版本 2）` |
| 某层 `extent` 是 0，或超出 32 位无符号整数 | V1 | `瓦片网格范围必须是正整数` |
| 坐标超出 32 位有符号整数；`extent` 不是 4096 时，按换算到 4096 后的坐标和相邻两点之差算 | V1 | `几何超出标准海图网格可编码的范围` |
| 图层名不是 S-57 物标目录里的类缩写（区分大小写），也不是 `dh_coverage`、`dh_area_symbol`；没有要素的图层也算 | V1 | `无法识别图层 <层>，不能确认整包都是受支持的海图格式` |
| `SOUNDG` 的 `DEPTH`、`DEPARE` 的 `DRVAL1` 或 `DRVAL2`、`DRGARE` 的 `DRVAL1` 写了值，却读不成有限的数（数字字符串能读；空串按没写处理） | V1 | `<层>.<字段> 不是可读取的深度数值` |
| `SOUNDG` 要素不是只含一个点的 Point，或没有可读的 `DEPTH` | V1 | `测深点缺少可读取的逐点深度（SOUNDG.DEPTH，每个点须独立保存）` |
| `DEPARE`、`DRGARE` 层里除了面和带 `dh_boundary = 1` 的线还有别的要素，例如点（不带 `dh_boundary = 1` 的线先被丢弃，不算） | V1 | `<层> 不是可读取的水深区面` |
| `DEPARE` 面缺 `DRVAL1` 或 `DRVAL2`；`DRGARE` 面缺 `DRVAL1` | V1 | `<层>.<字段> 缺少可读取的水深数值` |
| 水深区面的 `DRVAL1` 大于 `DRVAL2` | V1 | `<层> 的水深区上下限相互矛盾` |
| 包含水深区面（`DEPARE` 或 `DRGARE`），但主归档和概览归档合计没有一块有效的 `M_COVR` 覆盖面（`CATCOV = 1`） | V1 | `missingCoverageDeclaration` |
| 瓦片里有带可读深度（`DRVAL1`、`DRVAL2`、`VALDCO`、`VALSOU`、`DEPTH`、`dh_prev_valdco`、`dh_drval1`）的要素，同一瓦片的 `M_UNIT` 中却有带 `DUNITS` 的要素不是面，或 `DUNITS` 读不成数 | V1 | `M_UNIT 的深度单位或范围无法解释` |
| 带可读深度的要素与同一瓦片里 `DUNITS` 不是 1 的 `M_UNIT` 面重叠 | V1 | `<层> 的深度范围含非米制或相互冲突的单位` |
| 比对单位范围或换算网格时，几何运算无法可靠完成 | V1 | `单位范围或几何超出可可靠验证的范围` |

**覆盖声明**：有水深区面时，制作方须用 `CATCOV = 1` 的 `M_COVR` 面声明实际覆盖范围。把覆盖面写在 `chart.pmtiles` 的 `minimumZoom`–`maximumZoom` 范围内，或可选的 `overview.pmtiles` 的 `overviewZoom` 级。主归档或概览中，至少有一张瓦片的本体内有净覆盖：`CATCOV = 1` 的覆盖扣除同一瓦片中 `CATCOV = 2` 的排除面后仍有面积。只落在瓦片接缝缓冲区的覆盖面或退化成零面积的覆盖面均不算声明。点、边线或仅供显示的要素不算，`dh_coverage` 和 manifest 的 `bounds` 也不能代替覆盖面。App 不替制作方推导覆盖范围，也不逐面检查水深区是否落在声明范围内。

有 manifest 的海图集不要求有水深区：只有航标、危险物等的叠加图集也能安装，没有水深区面就不要求覆盖声明。已有的水深区面和测深点仍须满足上表的必填深度要求。

**规范化**：通过校验后，副本里的瓦片这样改写：

- **网格**：每层换算到 `extent = 4096`，坐标按比例取最近的整数；`extent` 已是 4096 的层几何不变。上表的深度单位比对在换算前用原坐标进行。换算后面积不再为正的面（例如窄于一格的面）改成沿外环、1 格宽的轮廓面，内环不保留；缩成一点的线改成 1 格长的横线。轮廓向右、向下加宽，线向右延长；原本有一部分在瓦片内、换算后落在右边界（x = 4096）或下边界（y = 4096）上的，轮廓改为向左或向上加宽，线改为向左延长，仍留在瓦片内。例如原 `extent` 为 65536、x 为 65534–65535 的窄面，换算后两边都落在 x = 4096 上，改成 x 为 4095–4096 的轮廓。
- **属性**：按 [4.2](/developers/chartset/tiles/#4.2) 的类型固化，上表的必填深度存为浮点。可选值读不出时从该要素删除，不拒绝，记入 App 的导入报告（`missingEnhancements` 中的 `optionalAttributes`）；等深线没有深度、缺 `dh_prev_valdco`、点状危险物缺 `dh_drval1`、缺来源单元或比例尺，也只记入报告。物标的 `VERDAT` 存在但为空或不可读时，`dh_verdat` 一并删除；`dh_verdat` 本身原样保留，导入不对它另做检查，也不报告。
- **多点**：含多个点的 Point 要素拆成每点一个要素，属性和要素 id 照抄；同一 source-layer 里 id 相同的要素，一次点选只报告一个（[4.1](/developers/chartset/tiles/#4.1)）。要素 id 都保留，包括 `SOUNDG` 的。
- **水深区层**：`DEPARE`、`DRGARE` 层里不带 `dh_boundary = 1` 的线丢弃。
- **边线**：写入的 `dh_boundary = 1` 边线原样保留，App 不重算、不合并（[4.3](/developers/chartset/tiles/#4.3)）。
- **`M_COVR` 比例尺**：`CATCOV` 为 1 的 `M_COVR` 要素，`dh_surface_cscl` 是正整数时保留；没写或读不出（已按上条删除）时，写入整数比例尺分母 2π × 6378137 × cos φ ÷ (512 × 2^z) ÷ 0.00028，四舍五入，至少为 1。z 是 manifest 的 `maximumZoom`，φ 是 `bounds` 中 `south` 与 `north` 的平均值；`overview.pmtiles` 也用这个值。例如最小样例的 `maximumZoom` 为 16、φ 为 84.115°，回填 `437`。
- **区域符号**：`chart.pmtiles`、`overview.pmtiles` 中任一张瓦片带 `dh_area_symbol` 图层（没有要素也算）时，两个文件都保留生产方的这一层，App 不生成。两处都没有时，App 为两个文件分别生成，各用该文件自己的瓦片，生成规则同 [7.2](/developers/chartset/vector-mbtiles/#7.2)。
- **面状地名**：App 在同一地理网格上，按物标类和选用的名称合并主归档与概览的命名面，名称比较不区分大小写。同类同名的面，每个连通部分有一个固定的地理标注点；不连通的部分各有自己的点。只有标注点落在瓦片内、且该瓦片在点的位置有对应的同类同名面时，才将点写入 `dh_area_name` 图层。点带名称及用于标注避让排序的 `dh_name_area`；起显级别取 [4.4](/developers/chartset/tiles/#4.4) 所列级别和供名面的 `dh_minzoom` 中较深的一级，面没写 `dh_minzoom` 时按表中级别。

  跨多张瓦片的一个海湾只在固定点的位置标名。标注点不在屏内时，即使仍能看到海湾的一部分，也不会在这一部分补写湾名。
- **归档**：重新写成 gzip 压缩的 MVT；metadata 照抄，只有 `vector_layers` 按实际图层和字段重写。

**升级后重导**：App 不迁移按旧规则安装的第三方海图集，也不再直接在这些面上写名。升级后须重新导入才会恢复面状地名；单独重导原包或重导原合集均可（[1.1](/developers/chartset/structure/#1.1)）。重导仍须通过上表校验；旧包有水深区却缺少覆盖声明时，须由制作方补齐。

除上表外，App 安装时不检查本手册的其他要求，安装成功不等于全部瓦片都能正确显示和点选。无 manifest 的矢量归档同样适用上表的拒绝条件和网格、属性、多点、`M_COVR` 的规范化，其余不同之处见[附录 7](/developers/chartset/vector-mbtiles/)。
