---
title: "Thread Block（CTA）"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
---

- CUDA kernel 中一组可协作的线程。
- 块内线程用 shared memory 交换数据，用 `__syncthreads()` 同步。
- 整个块分配给同一个 [SM]({{< relref "/second-brain/sm.md" >}})，块内线程分成多个 [Warp]({{< relref "/second-brain/warp.md" >}})。
