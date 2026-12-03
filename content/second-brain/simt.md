---
title: "SIMT"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

- Single Instruction, Multiple Threads。
- 在 NVIDIA [GPU]({{< relref "/second-brain/gpu.md" >}}) 上，同一条指令发给 [Warp]({{< relref "/second-brain/warp.md" >}}) 中当前参与执行的线程，各线程用自己的数据。
- 遇到分支发散时，每次只启用走当前路径的线程。
