[README.md](https://github.com/user-attachments/files/35853549/README.md)
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="muadh khan: systems and performance engineering in c++ and cuda, computer science at toronto metropolitan university" width="880">
</picture>

<br>

[**website**](https://www.muadhkhan.dev/) &nbsp;·&nbsp; [**linkedin**](https://linkedin.com/in/muadhkhan) &nbsp;·&nbsp; [**project documentation**](https://www.muadhkhan.dev/writing/)

</div>

<br>

I'm Muadh, a second-year computer science student at Toronto Metropolitan University (graduating 2029). I work on
**systems and performance**: C++ and CUDA, concurrency, memory models, and the question of why the same code runs
fast on one machine and slow on another.

Most of my projects start with a number I don't believe yet, like how many items two cores can actually pass between
them, and end once I can prove it. So everything below comes with benchmarks, sanitizer runs or a merged code review,
not just source.

## featured work

<p>
  <a href="https://github.com/McBoomer/cuda_h2d_ring"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-h2d-dark.svg">
    <img src="assets/card-h2d-light.svg" alt="h2d: lock-free cpu to gpu work queue over pcie, in progress" width="49%">
  </picture></a>
  <a href="https://github.com/McBoomer/spsc_lock_free"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-spsc-dark.svg">
    <img src="assets/card-spsc-light.svg" alt="spsc lock-free fifo: wait-free c++20 queue, 3.39b items/s" width="49%">
  </picture></a>
  <a href="https://github.com/ROCm/rocm-systems/pull/17170"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-rocm-dark.svg">
    <img src="assets/card-rocm-light.svg" alt="rocm contribution: rocjitsu runtime log level and group filtering, +508 / -28 lines, merged" width="49%">
  </picture></a>
  <a href="https://github.com/McBoomer/royal-bank-of-canada-fraud-detection-ats"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-rbc-dark.svg">
    <img src="assets/card-rbc-light.svg" alt="rbc fraud investigation trainer: team design for an ai-assisted training simulator" width="49%">
  </picture></a>
</p>

**[h2d](https://github.com/McBoomer/h2d)** *(in progress)*: a lock-free host-to-device work queue in C++20 and CUDA.
The CPU writes batches into a ring in pinned, mapped host memory, and a persistent GPU warp reads them straight over
PCIe, so there's no copy and no kernel launch per batch.

- grew out of the spsc fifo below: same cached cursors and padding, now with a 256-byte control block both sides share
- every counter has exactly one writer, so no atomic read-modify-write ever has to cross the PCIe bus
- system-scope acquire/release on the GPU side (`cuda::atomic_ref`), to be confirmed in the generated PTX before any GPU time
- the GPU's consumer loop runs on the CPU under ThreadSanitizer first, where planted ordering bugs get caught
- next: benchmarks on an H100 against copy + launch and CUDA Graphs, to find the batch size where each approach wins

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
  <img src="https://img.shields.io/badge/C%2B%2B-1b2a8a?style=flat-square&logo=cplusplus&logoColor=8fe3f5" alt="C++">
  <img src="https://img.shields.io/badge/C-1b2a8a?style=flat-square&logo=c&logoColor=8fe3f5" alt="C">
  <img src="https://img.shields.io/badge/CUDA-1b2a8a?style=flat-square&logo=nvidia&logoColor=8fe3f5" alt="CUDA">
  <img src="https://img.shields.io/badge/Python-1b2a8a?style=flat-square&logo=python&logoColor=8fe3f5" alt="Python">
  <img src="https://img.shields.io/badge/Java-1b2a8a?style=flat-square&logo=openjdk&logoColor=8fe3f5" alt="Java">
  <img src="https://img.shields.io/badge/Bash-1b2a8a?style=flat-square&logo=gnubash&logoColor=8fe3f5" alt="Bash">
  <br>
  <img src="https://img.shields.io/badge/Linux-dbe9ff?style=flat-square&logo=linux&logoColor=2230b0" alt="Linux">
  <img src="https://img.shields.io/badge/GCC-dbe9ff?style=flat-square&logo=gnu&logoColor=2230b0" alt="GCC">
  <img src="https://img.shields.io/badge/Clang-dbe9ff?style=flat-square&logo=llvm&logoColor=2230b0" alt="Clang">
  <img src="https://img.shields.io/badge/CMake-dbe9ff?style=flat-square&logo=cmake&logoColor=2230b0" alt="CMake">
  <img src="https://img.shields.io/badge/ROCm-dbe9ff?style=flat-square&logo=amd&logoColor=2230b0" alt="ROCm">
  <img src="https://img.shields.io/badge/Sanitizers-TSan%20·%20ASan%20·%20UBSan-dbe9ff?style=flat-square&labelColor=dbe9ff" alt="Sanitizers: TSan, ASan, UBSan">
  <img src="https://img.shields.io/badge/Git-dbe9ff?style=flat-square&logo=git&logoColor=2230b0" alt="Git">
  <img src="https://img.shields.io/badge/Node.js-dbe9ff?style=flat-square&logo=nodedotjs&logoColor=2230b0" alt="Node.js">
  <img src="https://img.shields.io/badge/TensorFlow-dbe9ff?style=flat-square&logo=tensorflow&logoColor=2230b0" alt="TensorFlow">
  <img src="https://img.shields.io/badge/pandas%20·%20matplotlib-dbe9ff?style=flat-square&logo=pandas&logoColor=2230b0" alt="pandas and matplotlib">
</p>

**Interested in:** CPU architecture and cache behaviour · memory models and atomics · lock-free data structures ·
GPU programming and CPU–GPU communication · low-latency C++ · benchmarking and profiling · Linux internals · HPC

## right now

- **Building:** h2d, getting it ready for its first run on an H100
- **Reading:** *Operating Systems: Three Easy Pieces* and *C++ Concurrency in Action*
- **Working:** resume parsing for job matching at HiTech Clouds
- **Practising:** data structures and algorithms in C++ and Python, daily

<details>
<summary><b>old projects</b></summary>
<br>

- **[TumorVision-AI](https://github.com/McBoomer/TumorVision-AI)**: brain MRI tumour classification with convolutional neural networks in TensorFlow.
- **[SQL Python Expense Tracker](https://github.com/McBoomer/SQL-Python-Expense-Tracker)**: desktop expense tracker built with Python, PyQt6 and SQLite.
- **[Atomic Time Clock](https://github.com/McBoomer/Atomic-Time-Clock)**: a high-precision timekeeping application.

</details>

<br>

<div align="center"><sub>muadh khan · markham, ontario · usually somewhere between the cpu and the gpu</sub></div>
