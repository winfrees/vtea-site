---
title: Moving from 1.x to 2.0
nav_order: 5
permalink: /moving-to-2/
---

# Moving from 1.x to 2.0

VTEA 2.0 is not released yet, so there is nothing you need to do now. This page will grow into a full guide.

| From VTEA 1.x | In VTEA 2.0 |
|:--|:--|
| Images (TIFF) | Open directly |
| Object files (`.obx`) | Not opened directly. [vtea-obx](https://github.com/winfrees/vtea-obx) converts them to CSV or Parquet tables, without Java. |
| Saved workflows | Not imported. Set the steps up again. |
| Fiji and its plugins | Not needed. VTEA 2.0 runs in Python, in napari. |

## Will the results be the same?

Do not assume so. VTEA 2.0 has not yet been compared with VTEA 1.x on the same images. If a study is under way in 1.x, finish it in 1.x.
