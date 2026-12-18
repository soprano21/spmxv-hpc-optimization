# Sparse Matrix-Vector Multiplication (SpMXV) Optimization

## 🚀 Overview
This project is a high-performance implementation of **Sparse Matrix-Vector multiplication (SpMXV)**, designed to benchmark and optimize memory access patterns on multi-core CPU architectures. The goal is to study the impact of sparse matrix storage formats on performance, specifically comparing the standard **CSR (Compressed Sparse Row)** format against the **ELLPACK** format.

## 🛠️ Technical Highlights
- **HPC Focus:** Optimized for memory-bound kernels where cache efficiency and memory bandwidth are the primary bottlenecks.
- **Parallelization:** Implemented using **OpenMP** for multi-threaded execution.
- **Hardware Profiling:** Integrated with **LIKWID** and **MAQAO** for low-level hardware counter analysis (L1/L2/L3 cache misses, instruction throughput).
- **Architectural Study:** Comparison between **CSR** (flexible) and **ELLPACK** (regular memory access, better for SIMD).

## 💻 Technologies Used
- **Language:** C++
- **Parallelization:** OpenMP
- **Compilers:** Intel C++ Compiler (`icpx`), GCC
- **Profiling Tools:** LIKWID, MAQAO, One-View
- **OS:** Linux

## 📊 Performance Analysis
The project allows for deep profiling of the computation kernel. Key areas of study include:
- **Memory Access Patterns:** Analyzing how the ELLPACK format improves data locality compared to CSR.
- **Compiler Optimization:** Comparing `-O3` and `-march=native` flags across different compilers.
- **Scaling:** Measuring the speedup as the number of threads increases.

## 🛠️ How to Build and Run

### Prerequisites
- A C++ compiler (Intel `icpx` recommended or `g++`)
- OpenMP library
- (Optional) LIKWID for hardware profiling

### Compilation
```bash
# Release build (optimized)
make release

# Debug build
make debug

# Build with LIKWID support
make likwid
```

### Running the Benchmarks
```bash
# Run with a small matrix
make run-small

# Run with a large matrix
make run-large
```
