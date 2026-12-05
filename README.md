# Gary Tao

I study computer science and applied mathematics at UCLA. I work on applied AI, model inference, and systems performance.

## Selected work

- **[vLLM Scheduler Benchmark](https://github.com/GawyWOOOHOOO/vllm-scheduler-bench)** experiments with prefill admission on one NVIDIA GPU. On the held-out Qwen workloads, the tuned cap raised the share meeting both latency targets from 53.6% to 84.9%. The [second-model study](https://github.com/GawyWOOOHOOO/vllm-scheduler-bench/blob/main/docs/validation-v1/validation-report.md) shows how that cap trades time to first token for smoother streaming under bursts.
- **[ITCH Replay](https://github.com/GawyWOOOHOOO/itch-replay)** is a C++20 market-data replay engine with reference checks and snapshot recovery. Packing price-level keys raised median throughput from 10.88M to 13.43M events/sec on a [synthetic in-memory replay](https://github.com/GawyWOOOHOOO/itch-replay/blob/main/results/refinement/README.md).
