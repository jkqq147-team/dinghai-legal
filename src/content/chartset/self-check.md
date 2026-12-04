---
title: 6. 自检
description: 最小样例与导入失败诊断。
---

## 6.1 最小样例

[`minimal-chartset.zip`](/developers/chartset/downloads/minimal-chartset.zip) 只有 `minimal-chartset/manifest.json` 和 `minimal-chartset/chart.pmtiles`。样例在 84.115°N、14.813°E 附近，主归档为 z10–z16，带 `CATCOV = 1` 的覆盖面。内容是虚构数据，只供核对绘制和点读，不用于航行。

下载[参考生成脚本](/developers/chartset/downloads/generate-chartset-sample.py)，用 Python 3 即可重建，无需安装依赖：

```bash
python3 generate-chartset-sample.py --output minimal-chartset
```

重建后，`manifest.json` 应逐字节相同；按相同的 `z/x/y` 解开 gzip，每张 MVT 瓦片的字节也应相同。

## 6.3 导入被拒绝时

到导入设备的系统日志中查找定海的海图导入记录；用其中的诊断回查失败的那份资料。
