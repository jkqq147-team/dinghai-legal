---
title: 4. 瓦片内容
description: MVT 编码、物标图层、字段、几何与水深覆盖声明。
---

## 4.1 坐标系与编码

- 用 Web Mercator（EPSG:3857）的 XYZ 网格与 [MVT 2.1](https://github.com/mapbox/vector-tile-spec/tree/master/2.1)。瓦片必须可解码，每层 `version` 必须为 `2`；如写 `extent`，必须为正整数。
- 建议直接用 `extent = 4096`，裁切时留 80 个单位的边缘缓冲。
- 要素 `id` 可以省略。要在同一位置读到不同物标，同层不同物标用不同的 `id`，不要在每张瓦片从 1 重新编号；同层同 `id` 的候选只报告一个。尤其是拆开的 `SOUNDG` 水深点，不同点用不同 `id`，或不写 `id`。

## 4.2 图层、几何与属性

图层名必须用 S-57 物标目录里的类缩写（如 `DEPARE`、`LIGHTS`），区分大小写；只可另加 `dh_coverage` 和 `dh_area_symbol`。其他层名即使只出现在空层也会被拒绝。`dh_coverage` 可存覆盖外边界线，不绘制，也不能代替 [`M_COVR`](#4.5)。

点、线、面分别用 MVT 的 Point、LineString、Polygon（线和面可由多部分组成）；物标对应的几何见[数据清单](/developers/chartset/data/#5.1)。

属性名用 S-57 缩写，另可写下表中的定海字段。用下列类型表达已知值；没有值就省略，不用空串或 0 代替未知值。

| S-57 属性类型 | 瓦片值 | 例 |
| --- | --- | --- |
| E、I | 整数 | `CATWRK: 2` |
| F | 浮点 | `VALSOU: 6.5` |
| L | 逗号分隔的字符串，单值也是字符串 | `COLOUR: "3,4,3"` |
| A、S | 字符串 | `OBJNAM: "Sample Wreck"` |

**区域符号。** 主归档和概览都不写 `dh_area_symbol` 时，适用的区域会有默认符号；任一瓦片写了这一层（包括空层）时，地图上只用制作方提供的符号点。要控制位置，把点写在对应的区域面内，使用与该区域相符的 `dh_symbol`（如 `RESTRN: "1"` 的禁锚区用 `noAnchoring`）。这层点不作为独立物标点读；区域读数来自对应的面。

| `dh_symbol` 字符串 | 效果 |
| --- | --- |
| `noEntry`、`noAnchoring`、`noFishing` | 禁止或限制进入、锚泊、捕鱼；可加 `+more` 表示另有事项（如 `noAnchoring+more`）。 |
| `roundabout`、`caution`、`windFarm`、`anchorage`、`cable`、`farm` | 环形分道、注意、风电场、锚地、电缆区、养殖场。 |
| `laneDirectionUndefined`、`trackDirectionUndefined`、`laneTwoWayUpright` | 未给方向的通航分道“?”、推荐航迹“?”、竖直双向标志。 |
| `information` | 不画地图符号。 |
| `trafficLane:<度数>`、`track:<度数>`、`twoWayLane:<度数>` | 通航分道箭头、灰色单向箭头、双向分道箭头；同时写数值 `ORIENT`，0–360 度，自真北顺时针。比如 `trafficLane:45` 和 `ORIENT: 45`。`twoWayTrack:<度数>` 不画箭头。 |

普通区域符号从 12.5 级淡入，遇到文字或其他符号时可能省略；方向箭头从 10 级淡入。要推迟显示，可另写 `dh_minzoom`。

**面状地名。** 在 `SEAARE`、`LNDARE`、`BUAARE`、`LNDRGN` 面上写非空的 `NOBJNM` 或 `OBJNAM`，两者都有时用 `NOBJNM`。不另交标注点。同一片连续的同类同名区域用固定位置标注；只看到该区域的一角时，标注可能不在屏内。

| 字段 | 值与用途 |
| --- | --- |
| `dh_boundary` | 整数 `1`。可见边线另写成同层的线，带物标属性和此字段；普通线不加。图上只画写入的边线，把单元接缝或瓦片裁口写成边线也会画出来。 |
| `dh_drval1` | 可选，浮点、米。给点状 `UWTROC`、`WRECKS`、`OBSTRN` 和面状 `WRECKS`、`OBSTRN`，写同一单元内包含或接触该点（面取轮廓顶点）的 `DEPARE`、`DRGARE` 中最大的 `DRVAL1`；缺下限的水深区按 −1，无相关水深区则省略。它是周围水深，不是危险物的 `VALSOU`。省略时，点状危险物和面状 `WRECKS` 仍可能画作孤立危险物，面状 `OBSTRN` 不会。 |
| `dh_prev_valdco` | 可选，浮点、米。在有 `VALDCO` 的 `DEPCNT` 上写同一单元最接近但较浅的 `VALDCO`；没有或为负时写 `0`。用于选出安全等深线。 |
| `dh_has_body` | 可选，整数 `1`。`LIGHTS` 点与受支持的航标本体点同单元、同坐标时可写；灯能画在显示的本体灯头处，而不是单独的灯位。 |
| `dh_verdat` | 可选，整数。桥、架空电缆或管道的全部净空共用的基准；取值和效果见[数据清单 C 组](/developers/chartset/data/#5.1)。 |
| `dh_sectors`、`dh_light_label`、`dh_light_colour` | 可选，字符串。同一位置多条灯记录要显示为一站时使用，编码见[数据清单 D 组](/developers/chartset/data/#5.1)。 |
| `dh_surface_cell`、`dh_surface_cscl` | 可选，来源单元名、正整数编辑比例尺分母，用于来源读数。可在 `CATCOV = 1` 的 `M_COVR` 面上写 `dh_surface_cscl`，让覆盖使用指定比例尺；省略时使用按清单最深级别和范围纬度估算的比例尺。 |
| `dh_virtual_aid` | 可选，字符串。`NEWOBJ` 点有此字段时按虚拟航标显示。 |
| `dh_symbol` | 区域符号点的字符串，取值见上表。 |
| `dh_minzoom` | 可选，数值。推迟绘制和点读到指定缩放级别；不提前各画法原有的显示级别。 |

## 4.4 缩放级别

在物标出现的每一级都带上该级所需的几何和属性。未写在当前级的物标在那一级不会显示和点读；[最深一级和概览](/developers/chartset/mbtiles/#3.3)还用于放大。生产方可以自行选用各用途带数据，同一级同一处只放一套，概览也算在内。没有覆盖的地方可能透出底图；只补陆地不补水域时，岸线不吻合处可能出现双岸线。

| 画法示例 | 开始显示的缩放级别 |
| --- | --- |
| `SEAARE`、`LNDARE` 面状地名 | 10 |
| `LNDRGN`、`BUAARE` 面状地名和 `SOUNDG` 水深数字 | 11 |
| 航标本体、灯光符号 | 11.5 起淡入 |
| 净空、主档等深线的数值 | 13 |
| 灯质、`M_QUAL` 与 `MAGVAR` 背景读数 | 15 |

物标写入该级不等于一定显示：`dh_minzoom` 可推迟显示，避让时水深数字、文字和符号可能省略；水深数字没画出时也点读不到该水深点。精细等深线只在启用精细显示时绘制，不标数；各档取值见[数据清单 A 组](/developers/chartset/data/#5.1)。

## 4.5 水深与覆盖声明

- `SOUNDG` 必须是每点一个独立 Point，每点带有限的 `DEPTH`。`DEPARE`、`DRGARE` 写成面，可另带 `dh_boundary = 1` 的边线；在这两层写点会被拒绝，不带标记的线不会显示。`DEPARE` 面必须有可读的 `DRVAL1`、`DRVAL2`，`DRGARE` 面必须有可读的 `DRVAL1`；有上下限时下限不能大于上限。边线上的这些必填深度字段可以不写，如提供则用可读数值。
- `DRVAL1`、`DRVAL2`、`VALDCO`、`VALSOU`、`DEPTH` 等深度按米交付，正值向下，负值表示干出高度。`M_UNIT` 可以省略。在含深度的瓦片上，如用 `DUNITS` 声明单位，必须写在面上且值可读；非米制范围不能与深度几何重叠。必填深度不合格、单位声明无效或相关几何无法可靠判定时，这一份被拒绝。
- 带水深区面的海图集必须用 `M_COVR` 面声明实际覆盖范围：`CATCOV = 1` 表示覆盖，`CATCOV = 2` 表示排除。主归档在清单缩放范围内或概览在 `overviewZoom`，至少有一张瓦片扣除同瓦片的排除面后，在瓦片本体内仍有覆盖面积。零面积、只在缓冲区的面、边线、`dh_coverage` 和清单 `bounds` 都不能代替有效覆盖面。只提供航标等物标、没有水深区面的海图集可以不写覆盖声明。
