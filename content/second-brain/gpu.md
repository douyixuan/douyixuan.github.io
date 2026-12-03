---
title: "GPU"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
aliases:
  - /second-brain/gpu-occupancy/
---

GPU 是为大量并行计算设计的处理器。以 NVIDIA 为例，一个 CUDA kernel 的线程块会分配给多个 SM，SM 再以 warp 为单位调度线程。这个过程见 [GPU SIMT 架构]({{< relref "/posts/compiler/gpu-simt-arch.md" >}})。
