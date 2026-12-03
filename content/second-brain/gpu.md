---
title: "GPU"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
aliases:
  - /second-brain/gpu-occupancy/
---

GPU 是为大量并行计算设计的处理器。以 NVIDIA 为例，一个 CUDA kernel 的各个[线程块（Thread Block）]({{< relref "/second-brain/thread-block.md" >}})会分配到可用的 [SM]({{< relref "/second-brain/sm.md" >}})，SM 按 [SIMT]({{< relref "/second-brain/simt.md" >}}) 模型调度块内的 [warp]({{< relref "/second-brain/warp.md" >}})。详细结构见 [GPU SIMT 架构]({{< relref "/posts/compiler/gpu-simt-arch.md" >}})。
