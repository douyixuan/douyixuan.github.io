---
title: "SM"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

SM（Streaming Multiprocessor）是 NVIDIA [GPU]({{< relref "/second-brain/gpu.md" >}}) 上执行[线程块（Thread Block）]({{< relref "/second-brain/thread-block.md" >}})的硬件单元。一个 SM 可以同时驻留多个线程块，调度器从就绪的 [warp]({{< relref "/second-brain/warp.md" >}}) 中选一个发射指令。寄存器和 shared memory 用量会限制能同时驻留多少个块。
