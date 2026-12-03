---
title: "SIMT"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

SIMT（Single Instruction, Multiple Threads）是一种执行模型。在 NVIDIA [GPU]({{< relref "/second-brain/gpu.md" >}}) 上，调度器把同一条指令发给一个 [warp]({{< relref "/second-brain/warp.md" >}}) 中当前参与执行的线程，每个线程用自己的数据。若线程走到不同分支，各条路径执行时只启用走该路径的线程。
