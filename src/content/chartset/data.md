---
title: 5. 数据清单
description: 各类物标用于绘制和点读的几何及属性。
---

## 5.1 物标类与属性

名称用 `NOBJNM` 或 `OBJNAM`。边线指带 `dh_boundary = 1` 的线，普通线不带它（[4.2](/developers/chartset/tiles/#4.2)）。表内属性可以按物标实际情况提供；水深的必填项另见 [4.5](/developers/chartset/tiles/#4.5)。

**A. 水深与水域**

| 物标类 | 几何 | 属性与用途 |
| --- | --- | --- |
| `DEPARE` | 面 | `DRVAL1`、`DRVAL2`（水深上下限） |
| `DRGARE` | 面、边线 | `DRVAL1`、`DRVAL2`（水深上下限，后者可省） |
| `DEPCNT` | 线 | `VALDCO`（等深值）；`dh_prev_valdco`（安全等深线） |
| `SOUNDG` | 单点 | `DEPTH`（该点的水深）；`EXPSOU`、`QUASOU`（水深详情） |
| `CANALS` `RIVERS` | 面、线 | — |
| `DOCARE` `LOKBSN` `LAKARE` | 面 | — |
| `TS_FEB` `CURENT` | 点 | `ORIENT`（流去的真方位，度）；`CAT_TS`（潮流类别）；`CURVEL`（节），没有流速时使用 `INFORM` |
| `M_QUAL` | 面 | `CATZOC`（数据质量） |
| `MAGVAR` | 面、线、点 | `VALMAG`、`RYRMGV`、`VALACM`（磁差） |

`DEPCNT` 的主档为 0、2、5、10、15、20、30、50、100、200、500、1000、2000、3000、4000、5000 米，以及等于安全水深或深水等深值的线；不带 `VALDCO` 的线也按主档显示，但不标数。其余为精细等深线。

扫海区 `SWPARE`、深度基准 `M_SDAT` 和水深区上的 `VERDAT` 的写法见 [4.6](/developers/chartset/tiles/#4.6)。

**B. 陆地与岸线**

| 物标类 | 几何 | 属性与用途 |
| --- | --- | --- |
| `LNDARE` | 面、线、点 | 名称（读数；面可标注） |
| `COALNE` `STSLNE` | 线 | — |
| `BUAARE` `RUNWAY` | 面、边线 | `CONVIS`（醒目）；`BUAARE` 面的名称（标注） |
| `PRDARE` `AIRARE` `BUISGL` | 面、边线、点 | `CONVIS`（醒目） |
| `ROADWY` `RAILWY` `FNCLNE` `SLOTOP` `VEGATN` | 线 | `CONVIS`（醒目） |
| `LNDELV` | 线、点 | `CONVIS`（线醒目） |
| `TUNNEL` | 面、边线、线 | `CONVIS`（线醒目）；面供点读，不填色 |
| `LNDRGN` | 点、线、面 | 名称（没有名称不显示） |

**C. 港口与建筑**

| 物标类 | 几何 | 属性与用途 |
| --- | --- | --- |
| `HULKES` `DRYDOC` | 面、边线 | — |
| `PONTON` `FLODOC` `DAMCON` `DYKCON` `CAUSWY` `GATCON` | 面、边线、线 | — |
| `BRIDGE` | 面、边线、线 | `CATBRG`（桥的类别）；净空字段见下 |
| `SLCONS` | 面、边线、线、点 | `CONDTN`、`CATSLC`、`WATLEV`（状态、边线和填色、点读的风险） |
| `CONVYR` `OILBAR` | 线 | — |
| `HRBFAC` `SMCFAC` `BERTHS` | 点、线、面 | 名称（标注）；`HRBFAC` 用 `CATHAF` 选符号 |
| `MORFAC` | 点 | `CATMOR`（符号）；`COLOUR`、`COLPAT`（颜色） |
| `PYLONS` | 面、边线、点 | `CATPYL`（点的符号） |
| `OFSPLF` | 面、边线、点 | — |
| `LNDMRK` `SILTNK` | 面、边线、点 | `CATLMK` 或 `CATSIL`（点的符号）；`CONVIS`（醒目） |
| `PILPNT` `WATTUR` `FOGSIG` `CGUSTA` `SISTAW` `SISTAT` `CRANES` `FORSTC` `CTRPNT` `SLOGRD` | 点 | — |
| `NEWOBJ` | 点 | `dh_virtual_aid`（虚拟航标） |

**净空。** `BRIDGE`、`CBLOHD`、`PIPOHD` 上的 `VERCSA`、`VERCLR`、`VERCCL`、`VERCOP` 写米制浮点，分别表示安全、垂直、关闭和开启净空。负值或读不出的值不用于绘图和读数。保留说明属性，不要为了得到净空足够的判定去掉限制说明。

- 全部净空确实共用一个基准时，可以写整数 `dh_verdat`，取 S-57 `VERDAT` 代码 `3`、`16`、`17`、`18`、`19`、`20`、`21`、`24`、`25`、`26`、`28`、`29`、`30` 中的一个。优先用物标自有基准；未声明时用完整包含物标的 `M_VDAT` 面，没有这样的范围时用数据集 `VDAT`。基准未知、有重叠、边界切过或触及物标或落在面状物标内，或不能确定净空以米为单位时，省略 `dh_verdat`。
- 省略 `dh_verdat`、与一同写入的 `VERDAT` 不同，或不是高潮类基准（`16`、`17`、`18`、`20`、`21`、`28`、`29`、`30`）时，不会得到净空足够的判定。即使基准正确，也需要适用的净空数值：固定桥用 `VERCLR`，有开启类别的桥用 `VERCCL`，电力线或类别不明的架空电缆用 `VERCSA`，管道和明确不是电力线的电缆可用 `VERCSA` 或 `VERCLR`。其他图载净空不足、数值冲突或另有说明时，不能仅凭这项数值判为足够。

**D. 航标**

| 物标类 | 几何 | 属性与用途 |
| --- | --- | --- |
| `BOYLAT` `BCNLAT` `BOYCAR` `BCNCAR` `BOYISD` `BCNISD` `BOYSAW` `BCNSAW` `BOYSPP` `BCNSPP` `LITFLT` `LITVES` | 单点 | `BOYSHP`、`BCNSHP`（形状）；`CATLAM`、`CATCAM`（类别）；`COLOUR`、`COLPAT`（颜色）；`MARSYS`（浮标制度）；名称 |
| `TOPMAR` `DAYMAR` | 单点 | `TOPSHP`（形状）；`COLOUR`（颜色） |
| `LIGHTS` | 单点 | `COLOUR`（灯色）；`LITCHR`、`SIGGRP`、`SIGPER`（灯质）；`HEIGHT`（米）、`VALNMR`（海里）；扇区与方向见下 |
| `RTPBCN` `RADRFL` `RDOSTA` `RADSTA` | 单点 | — |

- 灯、顶标和本体分别放在各自图层；同一座航标的各部分写相同坐标。`LIGHTS` 上可用 [`dh_has_body`](/developers/chartset/tiles/#4.2) 声明本体。小灯的概览圆点可能因避让而不画。
- 写 `SECTR1`、`SECTR2` 表示扇区；定向灯写 `CATLIT` 含 1 或 16，并写 `ORIENT`。角度用 S-57 真方位原值，0–360 度。`LITVIS` 含 7 的遮蔽部分不画，含 3 或 8 的画虚线；`COLOUR` 红绿用本色，白、黄、橙、琥珀画黄，缺少可用颜色时画品红。
- 要把同一位置、同一显示级别的多条扇区或方向合显示为一站，可在一条 `LIGHTS` 主记录写 `dh_sectors`，其他记录写 `dh_sectors: "hub"`。这些其他记录不重复绘制扇区和灯质，但仍供点读。不提供这些字段时，各灯按各自的数据绘制。
- `dh_sectors` 每段写 `s:<起>,<止>,<可见度>,<颜色>`（扇区）或 `d:<方位>,<可见度>,<颜色>`（定向），段间用 `;`。可见度用 `l`（常规）、`f`（微弱）、`o`（遮蔽）；颜色用 `3`（红）、`4`（绿）、`6`（黄），双色用 `+` 连接。例如 `s:0,120,l,3;s:120,240,l,4;s:240,0,l,6`。主记录还可用 `dh_light_label` 指定整站灯质标注，用 `dh_light_colour` 指定概览圆点颜色（`3`、`4`、`6` 或 `multi`，后者显示为品红）。

**E. 航路、限制区、管线**

| 物标类 | 几何 | 属性与用途 |
| --- | --- | --- |
| `FAIRWY` `DWRTPT` `TWRTPT` `RCTLPT` | 面、边线 | `ORIENT`、`TRAFIC`（方向及通行方式） |
| `TSSLPT` | 面 | `ORIENT`、`TRAFIC`（方向及通行方式） |
| `PRCARE` `ISTZNE` `TSSRON` `TSSCRS` | 面、边线 | 类别和限制见表下 |
| `TSEZNE` | 面 | — |
| `TSELNE` `TSSBND` | 线 | — |
| `DWRTCL` `RCRTCL` `RECTRC` | 线（`RECTRC` 也可用面、边线） | `CATTRK`（实线或虚线）；`TRAFIC`、`ORIENT`（通行方向） |
| `NAVLNE` | 线 | `ORIENT`（方位）；`CATNAV` 为 1、2 时沿线标方位 |
| `FERYRT` | 线、面、边线 | — |
| `RESARE` `MIPARE` `SPLARE` `CBLARE` `PIPARE` `FSHFAC` `HRBARE` `SUBTLN` `FSHGRD` `CTSARE` `ICNARE` | 面、边线 | 类别和限制见表下 |
| `OSPARE` | 面、边线 | `CATPRA`（9 表示风电场）；类别和限制见表下 |
| `MARCUL` `SNDWAV` | 面、边线、线、点 | `MARCUL` 点用 `WATLEV` 表示水位及风险 |
| `CTNARE` `DMPGRD` `WEDKLP` `PILBOP` | 面、边线、点 | 类别和限制见表下 |
| `ACHBRT` `ACHARE` | 面、边线、点 | `ACHBRT` 的 `OBJNAM`（锚位编号）；`ACHARE` 的名称 |
| `RDOCAL` | 线、点 | `ORIENT`、`TRAFIC`（点的方向）；`COMCHA`（频道） |
| `CBLSUB` `PIPSOL` | 线 | `CBLSUB` 的 `CATCBL = 6` 较早显示 |
| `CBLOHD` `PIPOHD` | 线 | 净空属性（C 组） |

- 要让限制区能点读，保留面，不能只交边线。写 `RESTRN`、`CATREA` 以表达限制和类别；保留 `ACHARE.CATACH`、`MARCUL.CATMFA`、`FSHFAC.CATFIF`、`MIPARE.CATMPA` 以供类别读数。自带符号时点放在相应面内（[4.2](/developers/chartset/tiles/#4.2)）。
- `DWRTCL`、`RCRTCL`、`RECTRC` 的线中，`CATTRK = 1` 画实线，否则画虚线。`TRAFIC` 为 1、2、3 时，箭头从线的首点指向末点；按实际通航方向排顶点。为 4 时 `DWRTCL`、`RCRTCL` 画双向箭头，`RECTRC` 不画；未写可用的 `TRAFIC` 时画“?”。

**F. 危险物与底质**

| 物标类 | 几何 | 属性与用途 |
| --- | --- | --- |
| `WRECKS` `OBSTRN` | 面、边线、线、点 | `WATLEV`（水位）；`CATWRK` 或 `CATOBS`（类别、画法）；`VALSOU`（该物标深度）；`dh_drval1`（周围水深） |
| `UWTROC` | 点 | `WATLEV`、`VALSOU`、`dh_drval1` |
| `SBDARE` | 面、边线、线、点 | `NATSUR`（底质）；`WATLEV`（面画法） |

`VALSOU` 和 `dh_drval1` 含义不同，不要用前者代替后者。孤立危险物的显示与用户选择的安全水深有关；`dh_drval1` 的取值和省略的影响见 [4.2](/developers/chartset/tiles/#4.2)。

点状 `WRECKS`、`OBSTRN`、`UWTROC` 的 `VALSOU` 不大于 10 米、又小于 `dh_drval1`，且 `dh_drval1` 不小于用户选择的安全水深时，按从深水中突起的浅险处理，从 10 级起显示；`WATLEV` 为 1、2，或缺 `VALSOU`、`dh_drval1` 之一时不提前。

位置或水深存疑的危险物，按 S-57 原值写 `QUAPOS`、`POSACC`（米）、`QUASOU`、`EXPSOU`；没有依据时不写，不要用默认值填充。点状危险物旁按下表加注，位置和水深都存疑时只注位置。这些属性也用于航线检查的提示。

| 属性值 | 图上标注 |
| --- | --- |
| `QUAPOS = 5` | PD（位置存疑） |
| `QUAPOS = 4` | PA（位置概略） |
| `QUASOU` 含 8 或 9 | Rep（据报，未经测量或证实） |
| `QUASOU` 含 3 或 4 | SD（水深存疑） |

**G. 水域名称**

`SEAARE` 可写点、线、面，带名称和 `CATSEA`（类别）。名称可用于标注；只有面能表达完整的命名区域。

## 5.2 点读与地表读数

- 交付用于点读的实际几何和属性，而不是只交标注或边线。地理物标通常只在画出来时可点读；限制区等区域和隧道的面可不填色而仍供点读。`M_QUAL` 和 `MAGVAR` 到 15 级才随当前位置报告背景，不作为单独的点读目标。
- 同位置且已显示的航标本体、灯、顶标、日标牌和雷达或无线电标可作为一座航标点读。要在详情提供说明或出处，可以保留 `INFORM`、`NINFOM`、`TXTDSC`、`SORDAT`、`SORIND` 等 S-57 属性；水深点的深度用 `DEPTH`。
- `DEPARE`、`DRGARE`、`FLODOC`、`HULKES`、`LNDARE`、`PONTON`、`UNSARE` 只有面作为脚下地表读取，同类的点、线不作地表。
