# GPU Execution Observatory — Independent Model & Workload Profiles

This variant separates three inputs that were previously bundled together: **model architecture**, **model context window**, and **serving workload**. The purpose is to avoid treating input-token variability as an intrinsic property of a model size or architecture.

## Open the application

Open [gpu_execution_observatory_workload_profiles.html](gpu_execution_observatory_workload_profiles.html) in a modern browser. It runs locally and requires no backend service.

## What changed

The original profile selector combined model size, context length, and serving behavior in a single LLM preset. That made the token-variability (CV) value appear to belong to the model profile. This version keeps the dimensions independent:

| Selector | What it represents | What it controls |
|---|---|---|
| GPU generation / GPU model | Representative hardware | VRAM, compute-time starting point, communication and feed assumptions |
| Model architecture | Dense or MoE parameter class | Parameter count and simplified compute scaling factor |
| Model context window | Configured context capacity | Context-limit check against the workload's mean input length |
| Serving workload | Chat, RAG, code, long-document, throughput, or latency scenario | Batch size, mean input/output lengths, microbatch count, input-length CV, and distribution |
| Weight precision | BF16/FP16, FP8, or INT4 | Weight-footprint estimate |

The **Apply hardware + model + workload defaults** button transfers the selected assumptions into the simulator controls. Those controls remain editable. The reset button restores the default H100 / Dense 70B / 8K / Interactive chat / BF16 configuration.

## Why CV is assigned to the workload

Token variability is the coefficient of variation of request input length:

$$
CV=\frac{\sigma}{\mu}
$$

- $\mu$: mean input length in tokens
- $\sigma$: standard deviation of input length in tokens

CV describes the spread of request lengths in a workload. It is not determined by parameter count, Dense/MoE architecture, or the model's context-window capacity. The same model can receive very different input-length distributions in chat, RAG, code generation, and long-document summarization. Different model sizes processing the same request set will have essentially the same input-length distribution, assuming the same tokenizer and preprocessing.

The workload presets therefore supply the initial CV values:

| Serving workload | Batch | Mean input | Output | Microbatches | CV | Distribution |
|---|---:|---:|---:|---:|---:|---|
| Interactive chat | 8 | 1,024 | 512 | 4 | 35% | Long-tail |
| RAG | 16 | 3,072 | 768 | 8 | 50% | Long-tail |
| Code generation | 8 | 4,096 | 1,024 | 8 | 45% | Long-tail |
| Long-document summarization | 2 | 32,768 | 2,048 | 4 | 55% | Long-tail |
| High throughput | 64 | 2,048 | 512 | 8 | 50% | Long-tail |
| Low latency | 1 | 1,024 | 256 | 4 | 20% | Uniform |

These are **illustrative workload assumptions**, not measured industry-wide distributions or benchmark-derived values. They are starting points for exploring how different request mixes affect scheduling. Users should replace them with statistics from representative traffic when available.

## Context-window handling

The context-window selector is independent of the workload selector. The available starting choices are 8K, 32K, and 128K. When the workload's mean input length exceeds the selected context window, the profile panel displays a warning. The context window is a capacity limit, not a target input length and not a statement that every request uses the full window.

The check is based on the configured **mean input length**. It does not prove that every generated request fits: a variable-length distribution can contain requests longer than its mean. For a production-oriented analysis, validate the upper tail and the actual tokenizer/context accounting as well.

## FLOPs-based inference model

The former per-model `computeFactor` values have been removed. The simulator now estimates inference work from the selected model profile and request lengths, then estimates phase duration using an assumed effective compute rate and memory bandwidth.

For a profile with input sequence lengths $S_i$, output length $O$, active parameter count $P_{\mathrm{active}}$, layer count $L$, and hidden width $D$, the current approximation is:

- **Prefill parameter work:** $2P_{\mathrm{active}}\sum_i S_i$
- **Prefill attention work:** $4LD\sum_i S_i^2$
- **Decode parameter work:** $2P_{\mathrm{active}}BO$
- **Decode attention work:** $4LD\sum_i\left(S_iO+\frac{O(O-1)}{2}\right)$

Here, \(B\) is the request count in the microbatch. The attention terms are simplified Transformer attention estimates; they do not describe every architecture or optimized attention kernel. Under padding, the simulator uses the microbatch maximum sequence length for all requests. Under length-aware grouping, it uses the individual sequence lengths.

The model profiles provide approximate parameter count, layer count, hidden width, and a KV-head ratio. Dense profiles use all parameters as active parameters. The MoE profile uses 13B active parameters for the 47B total-parameter class. This is a simplified active-parameter approximation: expert routing, shared experts, expert imbalance, and architecture-specific sparse execution are not modeled in detail.

The phase-time estimate is a roofline-style approximation: the larger of estimated compute time (FLOPs divided by assumed sustained TFLOPS) and estimated memory time (bytes divided by assumed bandwidth). Prefill and Decode are modeled separately. The selected GPU profile supplies assumed effective compute throughput and memory bandwidth; precision supplies a rough throughput multiplier and bytes per weight. TP, PP, DP, and Hybrid then apply simplified parallel-efficiency, sharding, and communication assumptions to those phase estimates.

**Important limitations:** the effective TFLOPS values and precision multipliers are simulator assumptions, not guaranteed application throughput or a claim about peak hardware specifications. The current model does not fully model kernel fusion, FlashAttention variants, GQA/MQA details beyond a rough KV ratio, quantization overhead, MoE expert placement, cache reuse, continuous batching, speculative decoding, PCIe/NVLink topology contention, or measured collective latency. The model profiles are representative shapes, not exact specifications for named vendor models. Treat the output as a comparative analytical estimate, not a benchmark or production capacity guarantee. Validate against profiler traces and the exact model/runtime/GPU configuration before making deployment decisions.

## Simulation behavior and limitations

The simulator continues to compare TP, PP, DP, and Hybrid scheduling under a shared set of workload controls. The selected model architecture influences the simplified compute scaling and weight estimate; the selected GPU influences hardware-related starting assumptions; the serving workload supplies request-mix assumptions. Context capacity is shown as a separate configuration check.

This remains a browser-based explanatory model, not a GPU performance predictor or validated benchmark. Its synthetic execution times, memory estimates, and scheduling outcomes are illustrative. Actual behavior depends on the model implementation, attention and KV-cache layout, tokenizer, runtime, batching policy, GPU topology, software stack, and measured request traces.

For the original bundled preset version, see [GPU Execution Observatory Profiles](../execution-observatory-profiles/README.md).

---

[日本語版 README](README.ja.md) · [Original bundled-profile README](../execution-observatory-profiles/README.md)
