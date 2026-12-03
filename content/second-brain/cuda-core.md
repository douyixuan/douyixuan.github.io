---
title: "CUDA Core"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

- NVIDIA [SM]({{< relref "/second-brain/sm.md" >}}) 里的标量算术执行单元，例如用于 FP32 算术。
- [Warp]({{< relref "/second-brain/warp.md" >}}) 中参与执行的线程，其算术运算由 SM 分派到相应的执行单元。
