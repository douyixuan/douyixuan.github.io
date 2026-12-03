---
title: "GPU Occupancy 衡量什么？"
date: 2026-12-03
lastmod: 2026-12-03
author: Cedric
draft: false
summary: "Occupancy 衡量 SM 上的活跃 warp 比例。调优时要和寄存器溢出、warp 就绪情况及 kernel 耗时一起看。"
tags: ["GPU", "CUDA", "Triton"]
---

Occupancy 是 SM 上活跃 warp 数与硬件允许的最大活跃 warp 数之比。一个 warp 在等待数据时仍然可以处于活跃状态，调度器只能从已就绪的 warp 中发射指令。

## 要点

- 理论 occupancy 由 launch 配置和资源用量决定。寄存器或共享内存用量跨过分配门槛时，每个 SM 能同时驻留的 CTA 数可能阶梯式下降。
- 更多驻留 warp 有助于隐藏延迟。为了增加驻留 warp 而压低寄存器用量时，如果引入了 spill，额外的 local memory 访存可能让 kernel 更慢。
- 比较 Triton kernel 的不同配置时，固定 GPU、输入形状和数据类型，以 kernel 耗时判断收益，再结合 Nsight Compute 的 Occupancy、Eligible Warps per Scheduler 和 spill 访存解释差异。

## 来源

- [NVIDIA CUDA C++ Best Practices Guide · Occupancy](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#occupancy)

## 关联

- [GPU SIMT 架构]({{< relref "/posts/compiler/gpu-simt-arch.md" >}})
