The performance tests are splitted into two parts:
1. Component Benchmark
2. Pipeline Test

The tests are now triggered as a Github Action job:
- [pipeline-performance-test.yml](https://github.com/kedro-org/kedro/blob/main/.github/workflows/pipeline-performance-test.yml)
- [benchmark-performance.yml](https://github.com/kedro-org/kedro/blob/main/.github/workflows/benchmark-performance.yml)

# Component Benchmark
We use `asv` for our component benchmark.

## Benchmark result:
The benchmark result is updated when new commit arrives `main`, it triggers the Github Action and the result is tracked in [kedro-benchmark-results](https://github.com/kedro-org/kedro-benchmark-results)

The benchmark can also be run locally using [asv](https://github.com/kedro-org/kedro/blob/main/kedro_benchmarks/README.md), the source code lives with the `kedro` repository

# How to use the Pipeline Test?
[WIP]

# How to run locally?

