---
title: "Warp"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

在 NVIDIA [GPU]({{< relref "/second-brain/gpu.md" >}}) 上，[线程块（Thread Block）]({{< relref "/second-brain/thread-block.md" >}})按线性线程编号每 32 个线程分成一个 warp。[SM]({{< relref "/second-brain/sm.md" >}}) 以 warp 为单位发射 [SIMT]({{< relref "/second-brain/simt.md" >}}) 指令。比如一个 100 线程的块会分成 4 个 warp，最后一个只有 4 个有效线程。
