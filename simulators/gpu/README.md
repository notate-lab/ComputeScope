# GPU Simulation Lab

GPU Simulation Lab contains four browser-based simulators for exploring GPU execution, LLM inference workloads, and parallel-scaling behavior.

They address related but different questions. The first three form an increasingly detailed execution-analysis path, while **Parallel Scaling** provides a separate, strategy-oriented comparison of TP, PP, and DP.

All four applications run locally in a browser. Their generated timings and resource estimates are simplified simulation outputs, not measurements or performance guarantees for physical GPUs.

## Choose a simulator

| Simulator | Main question | What you configure | What you examine |
|---|---|---|---|
| [GPU Execution Observatory](execution-observatory/gpu_execution_observatory.html) | Where does time go across GPU execution lanes? | TP / PP / DP / Hybrid, GPU count, batch and token lengths, feed interval, communication, imbalance, and pipeline stages | Synchronized GPU timelines; Compute, Communication, explicit waits, Idle, wall time, and GPU time. It can also import profiler traces. |
| [GPU Execution Observatory — Hardware & LLM Profiles](execution-observatory-profiles/gpu_execution_observatory_profiles.html) | How do representative GPU and LLM presets change an execution scenario? | GPU generation and model, bundled LLM workload profile, weight precision, plus editable workload controls | The same execution and trace analysis as the base Observatory, with hardware and workload presets to make scenario setup faster. |
| [GPU Execution Observatory — Independent Model & Workload Profiles](execution-observatory-workload-profiles/gpu_execution_observatory_workload_profiles.html) | How do model architecture, context capacity, and serving traffic independently affect estimated inference work? | GPU, model architecture, context window, serving workload, weight precision, and editable execution controls | Separate Prefill and Decode FLOPs and phase-time estimates, memory estimates, parallel schedules, and GPU execution timelines. |
| [GPU Parallel Scaling](parallel-scaling/gpu_parallel_scaling_simulator.html) | How do TP, PP, and DP compare as GPU count and workload characteristics change? | 2 / 4 / 8 / 16 GPUs, model-shape presets, token-length distribution, VRAM capacity, communication latency, and optimization toggle | Side-by-side strategy timelines, estimated completion time, effective compute efficiency, VRAM per GPU, and modeled room for improvement. |

Profiler-trace import and visualization are supported by **both GPU Execution Observatory and GPU Execution Observatory — Hardware & LLM Profiles**. The latter retains the base Observatory's trace workflow and adds hardware-generation, GPU-model, LLM-workload, and weight-precision presets. The Independent Model & Workload Profiles and GPU Parallel Scaling simulators do not provide this trace-import workflow.

## How the four simulators differ

### 1. GPU Execution Observatory — execution structure and trace inspection

[Open the simulator](execution-observatory/gpu_execution_observatory.html) · [README](execution-observatory/README.md)

This is the general-purpose execution observatory. It creates a simplified schedule for Tensor Parallelism (TP), Pipeline Parallelism (PP), Data Parallelism (DP), or Hybrid TP × DP, then displays activity on synchronized GPU lanes.

Its distinctive capability is the combination of **synthetic scheduling and imported-trace inspection**. A user can explore a modeled workload, or load supported Chrome Trace Event JSON, PyTorch Profiler JSON, JSONL / NDJSON, or CSV data and inspect the event intervals.

Use this version when the main question is about execution structure: which GPU is computing, communicating, waiting for a dependency, or idle, and how those intervals relate across devices. In imported-trace mode, gaps not covered by recognized events are kept distinct from explicitly identified Idle intervals.

### 2. Hardware & LLM Profiles — faster scenario setup with bundled presets

[Open the simulator](execution-observatory-profiles/gpu_execution_observatory_profiles.html) · [README](execution-observatory-profiles/README.md)

This version extends the base Observatory with selectable GPU-generation, GPU-model, LLM-workload, and weight-precision presets. Applying a preset fills in starting assumptions such as VRAM capacity, communication overhead, batch size, token lengths, and other workload controls. The values remain editable.

The key distinction is that **model and serving assumptions are bundled in an LLM workload profile**. This is convenient when starting from a representative scenario, but a preset should not be interpreted as a measured property of a particular model or as a universal workload definition.

Use this version when you want to compare execution patterns while starting from a recognizable hardware and LLM scenario, without entering every initial value manually. It retains the base Observatory's synthetic scheduling and trace-import capabilities.

### 3. Independent Model & Workload Profiles — inference-work estimation

[Open the simulator](execution-observatory-workload-profiles/gpu_execution_observatory_workload_profiles.html) · [README](execution-observatory-workload-profiles/README.md)

This version separates dimensions that should not be conflated:

- **GPU hardware:** representative GPU generation and model.
- **Model architecture:** Dense or MoE parameter configuration.
- **Context window:** configured context capacity, checked separately from actual request length.
- **Serving workload:** chat, RAG, code generation, long-document summarization, high-throughput, or low-latency traffic assumptions.
- **Weight precision:** BF16 / FP16, FP8, or INT4 sizing and throughput assumptions.

It also replaces the earlier model-specific compute factor with a simplified inference-work estimate. Prefill and Decode are estimated separately using parameter-related and attention-related FLOPs. A roofline-style approximation then uses assumed effective compute throughput and memory bandwidth to estimate phase duration before the selected parallel strategy is applied.

Use this version when the question is not only how a schedule is arranged, but **how model shape and request characteristics contribute to the amount of inference work**. It is the most detailed of the three Observatory variants in terms of workload and inference modeling.

The estimates remain simplified. They do not reproduce every model architecture, optimized attention kernel, runtime behavior, communication topology, or measured GPU performance. See the version's README for the equations and limitations.

### 4. GPU Parallel Scaling — strategy-oriented comparison

[Open the simulator](parallel-scaling/gpu_parallel_scaling_simulator.html)

This simulator takes a different approach. It constructs side-by-side comparisons of **Tensor Parallelism (TP), Pipeline Parallelism (PP), and Data Parallelism (DP)** for the selected GPU count and workload assumptions. It includes model-shape presets, request-length distributions, a per-GPU VRAM limit, communication-latency assumptions, and an optimization on/off comparison.

Its main outputs are per-strategy execution timelines, estimated completion time, effective compute efficiency, VRAM per GPU, and a modeled improvement gap relative to an idealized baseline. The timelines make differences such as TP communication waits, PP pipeline bubbles, and DP load imbalance easier to compare visually.

Unlike the Observatory family, this page does not provide the same imported-profiler-trace workflow or the four-strategy synchronized event-inspection interface. Its comparison is based on its own simplified scheduling assumptions and should be interpreted independently of the Observatory results.

Use it when you want a quick visual comparison of how the three parallelization strategies respond to GPU count, model shape, token-length variation, and communication assumptions.

## Relationship and recommended workflow

The applications are complementary; they are not four interchangeable implementations of one benchmark.

1. **Start with GPU Execution Observatory** to understand the basic execution timeline and the meaning of Compute, Communication, Wait, and Idle.
2. **Use Hardware & LLM Profiles** when you want to initialize that analysis from representative GPU and LLM presets.
3. **Move to Independent Model & Workload Profiles** when you need to vary model architecture, context capacity, and serving traffic independently, and inspect estimated Prefill / Decode work.
4. **Use GPU Parallel Scaling** for a separate, focused visual comparison of TP, PP, and DP under changing GPU-count and workload assumptions.

If you have a profiler trace from an actual run, use either **GPU Execution Observatory** or **GPU Execution Observatory — Hardware & LLM Profiles** to import and inspect the supplied events. Both support this workflow; the Profiles version adds presets without removing the base trace functionality. The Independent Model & Workload Profiles and GPU Parallel Scaling versions do not import profiler traces. The synthetic schedule in any of these tools is not a substitute for an actual trace.

## Important interpretation notes

- **A simulation result is not a hardware benchmark.** Durations, efficiencies, memory requirements, and improvement gaps are outputs of simplified models and assumptions.
- **Preset values are starting assumptions.** They are not automatically detected hardware specifications, measured traffic distributions, or guaranteed runtime behavior.
- **Results from different simulators are not directly interchangeable.** Their scheduling logic, inputs, metrics, and levels of modeling detail differ. Compare strategies within the same simulator and under the same settings.
- **An idealized baseline is not a promise of achievable performance.** Real execution is affected by kernels, runtime scheduling, memory allocation, interconnect topology, synchronization, contention, and other factors that are not fully represented.
- **Imported trace data and synthetic events are different kinds of evidence.** A modeled Idle interval is not the same as an uncovered gap in an imported trace.

These tools are intended for interactive exploration, hypothesis formation, and understanding execution trade-offs. Validate performance conclusions with measurements on the target model, runtime, and GPU system.
