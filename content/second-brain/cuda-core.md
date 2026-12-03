---
title: "CUDA Core"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

CUDA Core 是 NVIDIA [SM]({{< relref "/second-brain/sm.md" >}}) 里的标量算术执行单元，例如用于执行 FP32 算术。一个 [warp]({{< relref "/second-brain/warp.md" >}}) 是一组线程，执行指令时由 SM 将工作发到对应的硬件执行单元。
