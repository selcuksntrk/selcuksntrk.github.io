---
layout: page
title: Roofline Analyst
description: CPU roofline profiling for PyTorch modules, combining a C++20 hardware benchmark with Python layer analysis and an interactive chart.
img:
importance: 2
category: AI/ML
github: https://github.com/selcuksntrk/roofline-analyst
github_stars: selcuksntrk/roofline-analyst
---

The roofline model answers a practical inference question: is this layer limited by memory bandwidth or by compute? Roofline Analyst measures the CPU's limits in C++20, profiles PyTorch modules in Python, and plots each layer against those limits.

Every point on the chart states what was measured, what was estimated, and which hardware scope it applies to.

## How it works

- **C++20 / ARM NEON benchmark** measures single-threaded copy bandwidth and NEON FP32 fused multiply-add throughput, then writes one JSON object to stdout.
- **Python package** runs the benchmark as a subprocess, validates its JSON contract, profiles PyTorch operators, captures leaf-module shapes and timings with forward hooks, estimates bytes moved, and writes an interactive Plotly chart.

```text
arithmetic intensity = FLOPs / estimated bytes moved
achieved GFLOPS      = FLOPs / elapsed time
ridge point          = peak GFLOPS / bandwidth
```

Points left of the ridge are memory-bound under this model; points to the right are compute-bound.

## Design decisions

- **Subprocess instead of native bindings:** the benchmark runs once and returns two numbers, so bindings would add ABI and build complexity without a benefit.
- **Benchmark hygiene:** large pre-touched buffers avoid cache-resident measurements, and eight independent accumulators hide FMA latency so the benchmark measures throughput.
- **No false zeros:** layers without a supported FLOP formula (such as GELU) are left off the chart instead of being plotted as zero.

## Limitations

Bytes moved are logical estimates, not DRAM hardware counters. The scope is a single CPU core: the project makes no claims about the GPU, AMX, or the Neural Engine.

**Stack:** C++20, ARM NEON, Python 3.13, PyTorch, Plotly, CMake, uv.

[GitHub repository](https://github.com/selcuksntrk/roofline-analyst)
