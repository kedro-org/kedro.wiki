The performance tests are split into two parts:
1. Component Benchmark
2. Pipeline Test

The tests are now triggered as a Github Action job:
- [pipeline-performance-test.yml](https://github.com/kedro-org/kedro/blob/main/.github/workflows/pipeline-performance-test.yml)
- [benchmark-performance.yml](https://github.com/kedro-org/kedro/blob/main/.github/workflows/benchmark-performance.yml)

# Component Benchmark
We use `asv` for our component benchmark. Check the [guide](https://github.com/kedro-org/kedro/blob/main/kedro_benchmarks/README.md) for running this locally.

## Benchmark result:
The benchmark result is updated when new commit arrives `main`, it triggers the Github Action and the result is tracked in [kedro-benchmark-results](https://github.com/kedro-org/kedro-benchmark-results)

The benchmark can also be run locally using [asv](https://github.com/kedro-org/kedro/blob/main/kedro_benchmarks/README.md), the source code lives with the `kedro` repository

# How to use the Pipeline Test?
To run a pipeline performance test, open a pull request with the changes done to the Kedro repo and add the `performance` label to this pull request.

![image](https://github.com/user-attachments/assets/26046045-d902-48e5-ba15-a6dad62dc452)

This will trigger a performance test comparing the elapsed time to run a pipeline using your current branch against the latest Kedro release. The results can be seen on the Github Actions details of your pull request.

![image](https://github.com/user-attachments/assets/83e6f149-2b7c-4bce-b757-82e64a56d514)


![image](https://github.com/user-attachments/assets/e4b3937c-1991-4dc3-81f3-85823321987e)



# How to run locally?

