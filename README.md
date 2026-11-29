<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="muadh khan: computer science at toronto metropolitan university, systems and performance engineering in c++" width="880">
</picture>

<br>

[**website**](https://www.muadhkhan.dev/) &nbsp;·&nbsp; [**linkedin**](https://linkedin.com/in/muadhkhan) &nbsp;·&nbsp; [**spsc write-up**](https://github.com/McBoomer/spsc_lock_free#readme)

</div>

<br>

Second-year computer science student at Toronto Metropolitan University (graduating 2029), focused on **systems and
performance engineering**: modern C++, concurrency, memory models and making code fast on real hardware. I like
measuring things: every project below comes with benchmarks, sanitizer runs or a design review, not just code.

## featured work

<p>
  <a href="https://github.com/McBoomer/spsc_lock_free"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-spsc-dark.svg">
    <img src="assets/card-spsc-light.svg" alt="spsc lock-free fifo: lock-free, wait-free c++20 queue, 3.39b items/s" width="49%">
  </picture></a>
  <a href="https://github.com/McBoomer/mcp-behavioural-diff"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-mcp-dark.svg">
    <img src="assets/card-mcp-light.svg" alt="mcp behavioural diff: differential runtime analysis for mcp servers" width="49%">
  </picture></a>
  <a href="https://github.com/McBoomer/modelshift_26"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-modelshift-dark.svg">
    <img src="assets/card-modelshift-light.svg" alt="modelshift: captures llm traces, replays them on new models and repairs prompts" width="49%">
  </picture></a>
  <a href="https://github.com/McBoomer/royal-bank-of-canada-fraud-detection-ats"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/card-rbc-dark.svg">
    <img src="assets/card-rbc-light.svg" alt="rbc fraud investigation trainer: team design for an ai-assisted training simulator" width="49%">
  </picture></a>
</p>

> **cleaner documentation and raw notes:** [muadhkhan.dev/writing/spsc-fifo](https://www.muadhkhan.dev/writing/spsc-fifo/)

**[spsc lock-free fifo](https://github.com/McBoomer/spsc_lock_free)**: a single-producer, single-consumer queue in C++20
built up from the CppCon 2023 talk and pushed past it.

- **103M items/s** one at a time and **3.39B items/s** in batches of 256, pinned to two cores on a Ryzen 7 4700U
- release/acquire ordering instead of `seq_cst`, cached cursors, and 128-byte `alignas` padding against false sharing
- power-of-two capacity, so a 1-cycle `&` replaces a divide (measured at ~1.9x on its own)
- validated with ThreadSanitizer, AddressSanitizer and UBSan; weakening one `release` to `relaxed` makes TSan flag a race
- found and fixed a Windows benchmarking bug (threads were never pinned) that was hiding a **5x** speed-up

**[mcp behavioural diff](https://github.com/McBoomer/mcp-behavioural-diff)**: runs two versions of a Model Context
Protocol server under identical tool calls, captures outbound HTTP, filesystem and process activity, learns which fields
are nondeterministic, and traces each outbound value to its source. On a 1,539-line rewrite of a real server it raised
exactly one alert, a genuine behaviour change.

## toolbox

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-2a241e?style=flat-square&logo=cplusplus&logoColor=e3895e" alt="C++">
  <img src="https://img.shields.io/badge/C-2a241e?style=flat-square&logo=c&logoColor=e3895e" alt="C">
  <img src="https://img.shields.io/badge/Python-2a241e?style=flat-square&logo=python&logoColor=e3895e" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript-2a241e?style=flat-square&logo=javascript&logoColor=e3895e" alt="JavaScript">
  <img src="https://img.shields.io/badge/TypeScript-2a241e?style=flat-square&logo=typescript&logoColor=e3895e" alt="TypeScript">
  <img src="https://img.shields.io/badge/Java-2a241e?style=flat-square&logo=openjdk&logoColor=e3895e" alt="Java">
  <img src="https://img.shields.io/badge/SQL-2a241e?style=flat-square&logo=sqlite&logoColor=e3895e" alt="SQL">
  <img src="https://img.shields.io/badge/Bash-2a241e?style=flat-square&logo=gnubash&logoColor=e3895e" alt="Bash">
  <br>
  <img src="https://img.shields.io/badge/Linux-efe6d9?style=flat-square&logo=linux&logoColor=b95d36" alt="Linux">
  <img src="https://img.shields.io/badge/GCC-efe6d9?style=flat-square&logo=gnu&logoColor=b95d36" alt="GCC">
  <img src="https://img.shields.io/badge/Sanitizers-TSan%20·%20ASan%20·%20UBSan-efe6d9?style=flat-square&labelColor=efe6d9" alt="Sanitizers: TSan, ASan, UBSan">
  <img src="https://img.shields.io/badge/Git-efe6d9?style=flat-square&logo=git&logoColor=b95d36" alt="Git">
  <img src="https://img.shields.io/badge/Node.js-efe6d9?style=flat-square&logo=nodedotjs&logoColor=b95d36" alt="Node.js">
  <img src="https://img.shields.io/badge/TensorFlow-efe6d9?style=flat-square&logo=tensorflow&logoColor=b95d36" alt="TensorFlow">
  <img src="https://img.shields.io/badge/pandas%20·%20matplotlib-efe6d9?style=flat-square&logo=pandas&logoColor=b95d36" alt="pandas and matplotlib">
</p>

**Interested in:** CPU architecture and cache behaviour · memory models and atomics · lock-free data structures ·
low-latency C++ · benchmarking and profiling · operating systems and Linux internals · HPC

## right now

- **Next:** a lock-free market-data pipeline in C++, racing a mutex/condition-variable baseline against an SPSC ring with p50/p99 latency
- **Reading:** *A Tour of C++* (3rd ed.) and *The Art of Writing Efficient Programs*
- **Studying:** CPS393 Unix, C & C++ · done: CPS305 Data Structures & Algorithms, MTH108 Linear Algebra (4.0/4.33)
- **Working:** integrating agentic AI into résumé field parsing for job matching at HiTech Clouds
- **Practising:** data structures and algorithms in C++ and Python, daily

<details>
<summary><b>more projects</b></summary>
<br>

- **[TumorVision-AI](https://github.com/McBoomer/TumorVision-AI)**: brain MRI tumour classification with convolutional neural networks in TensorFlow.
- **[SQL Python Expense Tracker](https://github.com/McBoomer/SQL-Python-Expense-Tracker)**: desktop expense tracker built with Python, PyQt6 and SQLite.
- **[Atomic Time Clock](https://github.com/McBoomer/Atomic-Time-Clock)**: a high-precision timekeeping application.

</details>

<br>

<div align="center"><sub>muadh khan · markham, ontario · built around curiosity for how software works with hardware under the hood</sub></div>
