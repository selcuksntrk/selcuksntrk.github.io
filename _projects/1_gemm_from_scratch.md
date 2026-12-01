---
layout: page
title: GEMM from Scratch
description: Matrix multiplication in C++20, optimized stage by stage from a naive triple loop to cache tiling, ARM NEON SIMD, and OpenMP, with Python bindings.
img:
importance: 1
category: AI/ML
github: https://github.com/selcuksntrk/gemm-from-scratch
github_stars: selcuksntrk/gemm-from-scratch
---

General matrix multiplication (GEMM) is the operation underneath most neural network layers. This project implements it from scratch in C++20 and explains every optimization from hardware first principles. The goal is not to beat BLAS; it is to understand why each step helps, or does not.

## Optimization stages

1. **Naive triple loop:** the correct but memory-inefficient baseline.
2. **Cache tiling and loop order:** reuse data before it is evicted, and walk row-major memory contiguously.
3. **ARM NEON SIMD:** a hand-written vector kernel.
4. **OpenMP:** thread-level parallelism across independent output tiles.
5. **pybind11 bindings:** the same kernels called from Python.

A single `gemm_core` library owns the kernels; the executable, the Google Benchmark suite, and the Python module all link against it.

## Results

Measured on an Apple M5 Pro (ARM64) with 512×512 float32 matrices:

| Kernel | Best configuration   | GFLOPS |
| ------ | -------------------- | -----: |
| Naive  | –                    |   ~3.1 |
| Tiled  | BLOCK=512            |  ~37.4 |
| NEON   | BLOCK=256            |  ~17.6 |
| OpenMP | BLOCK=64, 10 threads | ~203.3 |

OpenMP scaled to 8.26× on 10 threads (82.6% efficiency). For reference, NumPy's optimized `matmul` reached about 1,607 GFLOPS on the same size.

## Lessons

- Hand-written SIMD is not automatically faster than compiler auto-vectorized scalar code: here the NEON kernel was slower than the tiled one.
- OpenMP scales only when there are enough independent output-tile tasks.
- Python bindings pay off only when the heavy loop runs in compiled code.

**Stack:** C++20, ARM NEON, OpenMP, CMake, Ninja, Google Benchmark, pybind11, Python 3.13.

[GitHub repository](https://github.com/selcuksntrk/gemm-from-scratch)
