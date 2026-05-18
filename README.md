# Knapsack Problem with Genetic Algorithm (Sequential + Parallel Java/Kotlin)

<p>
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.0.20-7F52FF?logo=kotlin&logoColor=white" />
  <img alt="JDK" src="https://img.shields.io/badge/JDK-17-ED8B00?logo=openjdk&logoColor=white" />
  <img alt="Gradle" src="https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?logo=gradle&logoColor=white" />
  <img alt="Benchmark" src="https://img.shields.io/badge/Benchmark-JMH-4B8BBE" />
  <img alt="License" src="https://img.shields.io/badge/License-Not%20specified-lightgrey" />
</p>

This project implements a **Genetic Algorithm (GA)** for the **0/1 Knapsack Problem** and explores multiple **parallelization strategies** to improve performance while preserving correctness.

It was built for an assignment focused on Java/Kotlin threading concepts: thread lifecycle, synchronization primitives, and practical parallel design.

## Project Goals

- Implement a baseline sequential GA.
- Implement multiple parallel alternatives discussed in class.
- Keep one generation-level print per generation in non-silent runs.
- Benchmark performance across different numbers of threads/cores.
- Analyze results statistically and visually.

## Repository Structure

- `code/`: Kotlin source code and Gradle project.
- `code/src/main/kotlin/`: Main implementations.
- `code/src/jmh/kotlin/`: JMH benchmarks.
- `benchmark_result.json`: benchmark output used for analysis.
- `generate_benchmark_graphs.py`: script to generate plots and summary CSV.
- `report.pdf`: final written report.

## Implemented Strategies

All implementations follow the same GA workflow per generation:

1. Fitness evaluation
2. Best individual selection and print
3. Parent selection (tournament) + crossover
4. Mutation

### 1) Sequential
- Class: `KnapsackGASequential`
- Single-threaded baseline.

### 2) Master-Worker
- Class: `KnapsackGAMasterWorker`
- Uses:
  - `LinkedBlockingQueue<Task>` as shared work queue
  - Worker threads consuming tasks
  - `CountDownLatch` for synchronization per phase
  - `AtomicReference` to combine local bests safely

### 3) Scatter-Gather (Thread Pool)
- Class: `KnapsackGAScatterGather`
- Uses:
  - `ExecutorService` fixed thread pool
  - Chunked tasks submitted as `Future`s
  - Gather/synchronization via `Future.get()`
  - `AtomicReference` for concurrent best reduction

### 4) Fork-Join
- Class: `KnapsackGAForkJoin`
- Uses:
  - `ForkJoinPool`
  - Recursive range splitting with configurable `threshold`
  - `RecursiveAction` tasks
  - `AtomicReference` for best reduction

## Requirements

- JDK 17
- Gradle Wrapper (included)
- Python 3 (for plotting script)
- Python libs: `matplotlib`, `seaborn`, `pandas`, `numpy`

## Build and Run

From the repository root:

```bash
cd code
./gradlew run
```

This runs `Main.kt`, which executes all implementations sequentially for comparison.

## Benchmarking with JMH

From `code/`:

```bash
./gradlew jmh
```

Configured benchmark settings (`build.gradle.kts`):

- 3 forks
- 3 warmup iterations (2s)
- 5 measurement iterations (3s)
- Result format: JSON

Output is generated under:

- `code/build/reports/jmh/results.json`

## Benchmark Parameters

Parallel benchmark (`KnapsackBenchmarkParallel`) evaluates:

- Implementations:
  - `forkjoin1k`
  - `forkjoin5k`
  - `forkjoin10k`
  - `scattergather`
  - `masterworker`
- Thread counts:
  - `4`, `8`, `16`

Sequential benchmark (`KnapsackBenchmarkSequential`) provides the baseline.

## Generate Graphs and Summary

From repository root (where `benchmark_result.json` is located):

```bash
python3 generate_benchmark_graphs.py
```

Generated artifacts (in `images/`):

- `performance_comparison.png`
- `speedup_analysis.png`
- `efficiency_analysis.png`
- `benchmark_summary_statistics.csv`

## Report Guidance (Assignment Checklist)

The report should clearly cover:

- Which parallel strategies were implemented and why.
- How synchronization/correctness was ensured.
- Performance gains vs. sequential baseline.
- Experimental setup:
  - machine specs
  - JVM/JDK version
  - number of threads tested
  - number of runs/samples
- Statistical comparison of distributions (not only averages).

Recommended:

- Use at least ~30 runs per configuration when possible.
- Compare distributions (boxplots + statistical test).
- Prefer `System.nanoTime()` for direct timing in custom experiments.

## Notes

- Main GA constants are defined in `KnapsackGA`:
  - `N_GENERATIONS = 500`
  - `POP_SIZE = 100000`
  - `PROB_MUTATION = 0.5`
  - `TOURNAMENT_SIZE = 3`
- A `silent` mode is used in benchmarks to avoid print overhead.
