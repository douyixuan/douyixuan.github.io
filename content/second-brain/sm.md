---
title: "SM"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

- Streaming Multiprocessor，NVIDIA [GPU]({{< relref "/second-brain/gpu.md" >}}) 上执行[线程块]({{< relref "/second-brain/thread-block.md" >}})的硬件单元。
- 调度器从就绪的 [Warp]({{< relref "/second-brain/warp.md" >}}) 中选一个发射指令。
- 寄存器和 shared memory 用量会限制同时驻留的块数。
