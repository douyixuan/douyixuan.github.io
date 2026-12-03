---
title: "Warp"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

- NVIDIA [GPU]({{< relref "/second-brain/gpu.md" >}}) 把同一[线程块]({{< relref "/second-brain/thread-block.md" >}})的线程按线性编号每 32 个分成一组。
  - 例如，100 个线程分成 4 个 Warp，最后一组有 4 个有效线程。
- [SM]({{< relref "/second-brain/sm.md" >}}) 以 Warp 为单位发射 [SIMT]({{< relref "/second-brain/simt.md" >}}) 指令。
