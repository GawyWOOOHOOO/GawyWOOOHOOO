# Sibo Tao

I study computer science and applied mathematics at UCLA and research how language models reason through math problems. Previously, I worked on regulatory recommendations at midlyrAI and data pipelines at Tencent. I’m joining Stripe as a software engineering intern in winter 2027.

## Selected work

- **LLM rollout infrastructure.** On GSM8K prompts, CUDA Graph replay for Qwen3-0.6B delivered **3.98× median steady throughput** versus eager execution with the same static cache on RTX A6000. Across three paired seeds, all 72 training trajectories and nine adapter and optimizer checkpoints matched. [Benchmark and reproduction](https://github.com/GawyWOOOHOOO/barrier-rollout-plane/tree/main/docs/gsm8k-rollout/active-graph)
- **Evaluating a second judge.** When should a reward model defer to another model? On 343 held-out math and instruction-following examples, the critic took 68 decisions, correcting 19 errors and introducing 22. Matching the number of answers changed explained the difference from a confidence-only baseline. [Experiment and matched control](https://github.com/GawyWOOOHOOO/critic-review-routing/tree/main/studies/change-matched)
- **vLLM serving performance.** Across 9,984 request executions, I studied how limiting prefill affects streaming. At 64 offered requests/s on a prefill-heavy workload, the cap shortened gaps between streamed events but added 313 ms to p95 time to first token versus tuned stock. [Load sweep](https://github.com/GawyWOOOHOOO/vllm-scheduler-bench/blob/main/docs/load-sweep-v2/findings.md)
- **C++ market-data replay.** Profiling a Nasdaq ITCH order book identified price-level lookup as a bottleneck. Packing the lookup keys increased median throughput from 10.88M to 13.43M events/s on a synthetic in-memory replay. [Profile and paired benchmarks](https://github.com/GawyWOOOHOOO/itch-replay/blob/main/results/refinement/README.md)
- **Fraud detection under a review budget.** On a chronological holdout of 205,011 synthetic applications, gradient boosting surfaced 386 fraud cases versus 354 for logistic regression at the same 2,051 reviews. [Replay and evaluation protocol](https://github.com/GawyWOOOHOOO/risk-model-replay)
