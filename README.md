# Gary Tao

I study computer science and applied mathematics at UCLA. I work on applied AI, model inference, and systems performance.

## Selected work

- **[vLLM Prefill Scheduling Benchmark](https://github.com/GawyWOOOHOOO/vllm-scheduler-bench)** evaluates a scheduler patch against tuned stock over 9,984 request executions. The [load sweep](https://github.com/GawyWOOOHOOO/vllm-scheduler-bench/blob/main/docs/load-sweep-v2/findings.md) shows where smoother streaming increased time to first token and reduced goodput.
- **[Fault-Tolerant LLM Rollout Pipeline](https://github.com/GawyWOOOHOOO/barrier-rollout-plane)** overlaps GPU sampling and LoRA training. It delivered 19.9% more accepted tokens per training second across three matched seeds with identical final weights and recovered from an actual worker crash. [Measured results](https://github.com/GawyWOOOHOOO/barrier-rollout-plane/blob/main/docs/findings.md)
- **[ITCH Replay](https://github.com/GawyWOOOHOOO/itch-replay)** is a C++20 market-data replay engine with reference checks and snapshot recovery. Packing price-level keys raised median throughput from 10.88M to 13.43M events/sec on a [synthetic in-memory replay](https://github.com/GawyWOOOHOOO/itch-replay/blob/main/results/refinement/README.md).
