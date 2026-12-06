<div align="center">

<img src="assets/banner.gif" alt="muadh khan: systems and performance engineering in c++, gpus, cuda, computer science at toronto metropolitan university" width="880">

<br>

[**website**](https://www.muadhkhan.dev/) &nbsp;·&nbsp; [**linkedin**](https://linkedin.com/in/muadhkhan) &nbsp;·&nbsp; [**project documentation**](https://www.muadhkhan.dev/writing/)

</div>

<div align="center">

muadh khan, second year cs student at tmu (grad 2029). i like systems performance in C++, CUDA, concurrency and high performance computing.

## repos

</div>

<p align="center">
  <a href="https://github.com/McBoomer/cuda_h2d_ring"><img src="assets/card-cuda_h2d_ring.gif" alt="cuda_h2d_ring: lock-free cpu to gpu work queue over pcie, in progress" width="49%"></a>
  <a href="https://github.com/McBoomer/spsc_lock_free"><img src="assets/card-spsc.gif" alt="spsc lock-free fifo: wait-free c++20 queue, 3.39b items/s" width="49%"></a>
  <a href="https://github.com/ROCm/rocm-systems/pull/17170"><img src="assets/card-rocm.gif" alt="rocm contribution: rocjitsu runtime log level and group filtering, +508 / -28 lines, merged" width="49%"></a>
  <a href="https://github.com/McBoomer/royal-bank-of-canada-fraud-detection-ats"><img src="assets/card-rbc.gif" alt="rbc fraud investigation trainer: team design for an ai-assisted training simulator" width="49%"></a>
</p>

**[cuda_h2d_ring](https://github.com/McBoomer/cuda_h2d_ring)** *(in progress)*: a lock-free host-to-device work queue in C++20 and CUDA.
The CPU writes batches into a ring in pinned, mapped host memory, and a persistent GPU warp reads them straight over
PCIe, so there's no copy and no kernel launch per batch.

- grew out of the spsc fifo below: same cached cursors and padding, now with a 256-byte control block both sides share
- the shared counters are plain `uint64_t`s, accessed through `std::atomic_ref` on the CPU and system-scope `cuda::atomic_ref` on the GPU
- every counter has exactly one writer, so no atomic read-modify-write ever has to cross the PCIe bus
- the ordering is verified in the generated PTX: `ld.acquire.sys` / `st.release.sys` exactly where the design needs them
- every run is checked end to end with checksums, and a watchdog stops a wrong or stalled transfer instead of hanging
- next: benchmarks and Nsight profiles on an H100 against copy + launch and CUDA Graphs, to find the batch size where each approach wins

**[spsc lock-free fifo](https://github.com/McBoomer/spsc_lock_free)**: a single-producer, single-consumer queue in C++20,
built up from the CppCon 2023 talk and pushed past it.

- **103M items/s** one at a time and **3.39B items/s** in batches of 256, pinned to two cores on a Ryzen 7 4700U
- release/acquire ordering instead of `seq_cst`, cached cursors, and 128-byte `alignas` padding against false sharing
- power-of-two capacity, so a 1-cycle `&` replaces a divide (measured at ~1.9x on its own)
- validated with ThreadSanitizer, AddressSanitizer and UBSan; weakening one `release` to `relaxed` makes TSan flag a race
- found and fixed a Windows benchmarking bug (threads were never pinned) that was hiding a **5x** speed-up

**[ROCm contribution: rocjitsu log filtering](https://github.com/ROCm/rocm-systems/pull/17170)**: merged into AMD's
`ROCm/rocm-systems` in December 2026, fixing [#17034](https://github.com/ROCm/rocm-systems/issues/17034).
rocjitsu, ROCm's GPU emulation project, printed high-frequency trace messages (VM sysfs redirection, command-processor
doorbell polling) to stderr nonstop whenever trace groups were compiled in, which buried everything else.

- added runtime log levels with `RJ_LOG=quiet|error|warn|info|debug`, defaulting to `warn` and keeping the existing
  `RJ_LOG=1` plugin behaviour working
- added runtime group filtering with `RJ_LOG_GROUPS` (`VM`, `CP`, `DBT_HOOKS`, `PLUGINS`, `DRIVER`), always bounded by
  the compile-time mask so nothing compiled out can be switched back on
- made the filter state atomic so it's safe to read from any thread, and added `Logger::error` / `Logger::info`
- wrote a unit test suite run through CTest, including fresh-process tests for the environment variables, and
  updated three documentation pages
- **+508 / −28 lines across 6 files**, revised after maintainer review, then merged

## toolbox

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-0a1f38?style=flat-square&logo=cplusplus&logoColor=7cc8f0" alt="C++">
  <img src="https://img.shields.io/badge/C-0a1f38?style=flat-square&logo=c&logoColor=7cc8f0" alt="C">
  <img src="https://img.shields.io/badge/CUDA-0a1f38?style=flat-square&logo=nvidia&logoColor=7cc8f0" alt="CUDA">
  <img src="https://img.shields.io/badge/Python-0a1f38?style=flat-square&logo=python&logoColor=7cc8f0" alt="Python">
  <img src="https://img.shields.io/badge/Java-0a1f38?style=flat-square&logo=openjdk&logoColor=7cc8f0" alt="Java">
  <img src="https://img.shields.io/badge/Bash-0a1f38?style=flat-square&logo=gnubash&logoColor=7cc8f0" alt="Bash">
  <br>
  <img src="https://img.shields.io/badge/Linux-13304f?style=flat-square&logo=linux&logoColor=a9c9e6" alt="Linux">
  <img src="https://img.shields.io/badge/GCC-13304f?style=flat-square&logo=gnu&logoColor=a9c9e6" alt="GCC">
  <img src="https://img.shields.io/badge/Clang-13304f?style=flat-square&logo=llvm&logoColor=a9c9e6" alt="Clang">
  <img src="https://img.shields.io/badge/CMake-13304f?style=flat-square&logo=cmake&logoColor=a9c9e6" alt="CMake">
  <img src="https://img.shields.io/badge/ROCm-13304f?style=flat-square&logo=amd&logoColor=a9c9e6" alt="ROCm">
  <img src="https://img.shields.io/badge/Nsight-13304f?style=flat-square&logo=nvidia&logoColor=a9c9e6" alt="Nsight">
  <img src="https://img.shields.io/badge/Sanitizers-TSan%20·%20ASan%20·%20UBSan-13304f?style=flat-square&labelColor=0a1f38" alt="Sanitizers: TSan, ASan, UBSan">
  <img src="https://img.shields.io/badge/Git-13304f?style=flat-square&logo=git&logoColor=a9c9e6" alt="Git">
  <img src="https://img.shields.io/badge/TensorFlow-13304f?style=flat-square&logo=tensorflow&logoColor=a9c9e6" alt="TensorFlow">
  <img src="https://img.shields.io/badge/pandas%20·%20matplotlib-13304f?style=flat-square&logo=pandas&logoColor=a9c9e6" alt="pandas and matplotlib">
</p>

**Interested in:** CPU architecture and cache behaviour · memory models and atomics · lock-free data structures ·
GPU programming and CPU–GPU communication · low-latency C++ · benchmarking and profiling · Linux internals · HPC

## right now

- **Building:** cuda_h2d_ring: compiles, ordering checked in the PTX, first H100 run next
- **Reading:** *Operating Systems: Three Easy Pieces* and *C++ Concurrency in Action*
- **Learning:** modern C++ through learncpp, and GPU architecture through *Programming Massively Parallel Processors*
- **Practising:** data structures and algorithms in C++ and Python, daily

<details>
<summary><b>old projects</b></summary>
<br>

- **[TumorVision-AI](https://github.com/McBoomer/TumorVision-AI)**: brain MRI tumour classification with convolutional neural networks in TensorFlow.
- **[SQL Python Expense Tracker](https://github.com/McBoomer/SQL-Python-Expense-Tracker)**: desktop expense tracker built with Python, PyQt6 and SQLite.
- **[Atomic Time Clock](https://github.com/McBoomer/Atomic-Time-Clock)**: a high-precision timekeeping application.

</details>

<br>

<div align="center"><sub>muadh khan · toronto, ontario · yes, this readme is ai generated, not the repos tho</sub></div>
