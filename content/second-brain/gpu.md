---
title: "GPU"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
aliases:
  - /second-brain/gpu-occupancy/
---

- 面向大规模并行计算的处理器。
- 在 NVIDIA GPU 上，CUDA kernel 的[线程块]({{< relref "/second-brain/thread-block.md" >}})分配到 [SM]({{< relref "/second-brain/sm.md" >}})，再以 [Warp]({{< relref "/second-brain/warp.md" >}}) 为单位执行 [SIMT]({{< relref "/second-brain/simt.md" >}}) 指令。
- 延伸阅读：[GPU SIMT 架构]({{< relref "/posts/compiler/gpu-simt-arch.md" >}})。
