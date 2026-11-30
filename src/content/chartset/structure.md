---
title: 1. 目录结构
description: 定海海图集的内容根与包装目录；一个文件夹或 ZIP 里放几份海图集时怎样识别；多份矢量库没有 manifest 时为什么被拒绝、设备日志中的 V3 是什么，怎样重新打包。
---

```
<任意目录名>/
  manifest.json     必需，第 2 节
  chart.mbtiles     必需，第 3、4 节
  overview.mbtiles  manifest 写了 overviewZoom 时必需，3.3
  （其他文件）      附件，原样保存，不读取
```

- 目录名不限；显示名取 manifest 的 `name`。
- App 只读 `manifest.json`、`chart.mbtiles` 和 `overview.mbtiles`。样式、图标、字体由 App 提供，生产方不提供。
- 只用普通文件和目录，不放符号链接。
- `chart.mbtiles` 是**一个**瓦片集，所有比例尺的数据已经合成在一起；`overview.mbtiles` 只补 `chart.mbtiles` 在深缩放级别有意不写的部分（[3.3](/developers/chartset/mbtiles/#3.3)）。两者合起来，同一级别、同一位置只有一套数据（[4.4](/developers/chartset/tiles/#4.4)）。

## 1.1 包装与内容识别

一份海图集有两种布局，文件夹与 ZIP 规则相同：

```
所选文件夹或 ZIP/               所选文件夹或 ZIP/
  manifest.json                  任意包装名/
  chart.mbtiles                    manifest.json
  附件…                            chart.mbtiles
                                   附件…
```

- 有 `manifest.json` 的目录是内容根，整个属于这份海图集：其中别的 `.mbtiles`、`.000`、嵌套 ZIP 等都是附件，原样保存，不读取。
- 包装目录里只放内容根这一个目录。包装目录里多出文件时，隐藏文件（例如 `.DS_Store`）也算，会被拒绝（D6）；ZIP 里的 `__MACOSX`、`._` 条目不算。多出的是目录或 `.zip` 时，按下面的合集处理。
- ZIP 只用普通文件和目录，不加密，不分卷。

一个文件夹或 ZIP 里也可以放几份海图集或几个 `.zip`，分放在各层子目录里也可以（下称合集）：

```
所选文件夹或 ZIP/
  港区/                内容根：一份海图集
    manifest.json
    chart.mbtiles
  外海.zip             一份，打开后同样按本节识别
  近岸/                继续往下找
    东段.zip           一份
    西段/              包装目录
      西段海图集/      内容根：一份海图集
        manifest.json
        chart.mbtiles
```

App 从所选根开始逐层往下找，遇到下面这些就停下，各算一份：

- 内容根，或只装着一个内容根的包装目录：一份海图集。
- `.zip` 文件：打开后按本节规则识别，里面可以是一份，也可以又是合集。
- 下面没有 `manifest.json` 和 `.zip`、直接放着 `.mbtiles` 的目录：一份没有 manifest 的 MBTiles（[1.2](#1.2)、[附录 7](/developers/chartset/vector-mbtiles/)）。S-57 交换集同样算一份。

所选根本身就是上面一种时，只有这一份。往下找时经过的其他目录里只能有子目录和 `.zip`：

- 有其他文件时，隐藏文件也算，拒绝（D6）；ZIP 里的 `__MACOSX`、`._` 条目不算。说明文件等放进内容根，作为附件。
- 某个子目录往下什么都找不到时，拒绝（D2）。
- 所选文件夹或 ZIP 里出现这两种情况时，整次导入被拒绝，一份也不导入；出现在嵌套 ZIP 里时，只有那个 ZIP 不导入。

找到的每一份各自导入，其中一份被拒绝不影响其他份：

- 海图集按各自 manifest 的 `id` 和 `name` 安装，不合并成一个 `chart.mbtiles`；[2.3](/developers/chartset/manifest/#2.3) 的替换与同名询问逐份适用。
- 从合集导入时，内容与已安装的某份相同的包跳过，不重新安装；只改了包本身的名字（ZIP 文件名或目录名）也算相同。合集里删掉的包，App 里已安装的那份不会因此删除。

## 1.2 多份矢量库：一个海图集只有一个 chart.mbtiles

一个定海海图集只有一个 `chart.mbtiles`，由 `manifest.json` 声明；可选的 `overview.mbtiles` 由 manifest 的 `overviewZoom` 声明。不同区域、不同比例尺的数据要先合成到这一个瓦片集里。

**V3 是什么情况**：一份没有 `manifest.json` 的输入（不是海图集，也不是 S-57 交换集）里，App 找到两份或更多矢量 MBTiles。这份输入可以是所选文件夹或 ZIP 本身，也可以是合集里的一份（[1.1](#1.1)）。所选文件夹或 ZIP 里任何一层都没有 `manifest.json`、`.zip` 和 S-57 交换集时，分放在几个子目录里的矢量 MBTiles 也算同一份输入，其中混有栅格 MBTiles 时报 D5。App 不猜它们怎样组合：不按文件名把某一份当作 `chart.mbtiles` 或 `overview.mbtiles`，不拼合，也不只挑一份导入，所以拒绝导入。只有 `chart.mbtiles` 和 `overview.mbtiles` 两个文件、没有 `manifest.json` 时，同样会被拒绝；任务行显示“这里有 2 份海图，无法一起导入。请一次只导入一份。”，不显示 V3 或“格式说明”链接。V3 只记在设备日志里，日志以 `Offline chart job failed [V3]:` 开头；查看方法见 [6.3](/developers/chartset/self-check/#6.3)。

**怎样重新打包**：

- 把数据合成为一个 `chart.mbtiles`，写好 `manifest.json`（第 2 节），按本页的目录结构打包；用概览瓦片集时，在 manifest 写 `overviewZoom` 并放入 `overview.mbtiles`（[3.3](/developers/chartset/mbtiles/#3.3)）。
- 确实是几份独立的海图时，分别打包成几个海图集，各有自己的 `manifest.json` 和 `id`；可以分别导入，也可以放进同一个文件夹或 ZIP 一起导入（[1.1](#1.1)）。
- 只要其中一份时，把它单独放进文件夹或 ZIP 再导入（[附录 7](/developers/chartset/vector-mbtiles/)）。不写 manifest、又要每份各自导入时，每份单独打包成一个 ZIP，再把这些 ZIP 放进同一个文件夹或 ZIP 导入。

有 `manifest.json` 的海图集不会报 V3。没有 manifest 时的其他拒绝代码也在设备日志里，见 [6.3](/developers/chartset/self-check/#6.3)。
