# GPU Execution Observatory — Hardware & LLM Profiles

This version of the GPU Execution Observatory adds selectable hardware and workload presets to the base execution simulator. It is intended to make scenario setup faster and more consistent while keeping every underlying workload control editable.

## Open the application

Open [gpu_execution_observatory_profiles.html](gpu_execution_observatory_profiles.html) in a modern browser. The page runs locally and does not require a backend service.

## How the profile panel works

At the top of the page, the **Hardware & LLM presets** panel provides four selectors:

1. **GPU generation** filters the available GPU models by architecture generation.
2. **GPU model** selects a representative board profile.
3. **LLM workload type** selects a model / serving workload profile.
4. **Weight precision** selects BF16/FP16, FP8, or INT4 weight-size assumptions.

Press **Apply hardware + workload defaults** to populate the existing workload controls. The application then runs the simulator using those values. The preset panel does not lock the controls: GPU count, batch size, token lengths, compute, communication, VRAM, and other parameters can all be changed manually afterwards.

**Reset profile defaults** restores the page's profile defaults. The regular **Reset defaults** control in the workload panel resets the simulation controls to the base page defaults; it is separate from the profile selector panel.

## GPU reference profiles

The current selector includes these representative devices:

| Architecture generation | GPU profile | Nominal VRAM | Reference memory bandwidth | Interconnect label |
|---|---|---:|---:|---|
| Ampere | A100 80GB SXM | 80 GB | 2,039 GB/s | NVLink 3 |
| Ada Lovelace | L40S 48GB PCIe | 48 GB | 864 GB/s | PCIe 4.0 |
| Ada Lovelace | RTX 4090 24GB | 24 GB | 1,008 GB/s | PCIe 4.0 |
| Hopper | H100 80GB SXM | 80 GB | 3,350 GB/s | NVLink 4 |
| Hopper | H200 141GB SXM | 141 GB | 4,800 GB/s | NVLink 4 |
| Blackwell | B200 180GB SXM | 180 GB | 8,000 GB/s | 5th-generation NVLink |
| Blackwell | GB200 192GB | 192 GB | 8,000 GB/s | NVLink-C2C / NVLink |

These values are representative nominal reference values encoded in the page. They are not runtime discovery results. Board variants, SXM/PCIe form factors, power limits, clocks, memory configuration, platform topology, and vendor specification revisions can differ. In particular, the interconnect label is descriptive; it does not model the full topology or guarantee a particular effective bandwidth.

The preset also supplies starting values for the simulator's VRAM capacity, compute-time assumption, communication overhead, host batch supply interval, and workload imbalance. These are model inputs, not benchmark measurements.

## LLM workload profiles

| Profile | Model / workload assumption | Batch | Mean input | Output | Microbatches | Token variability | Pipeline stages |
|---|---|---:|---:|---:|---:|---:|---:|
| Dense 7B–8B | 8B parameters, 8K context | 16 | 2,048 | 512 | 8 | 35% | 2 |
| Dense 13B–34B | 34B parameters, 8K context | 16 | 4,096 | 512 | 8 | 45% | 4 |
| Dense 70B | 70B parameters, 8K context | 16 | 2,048 | 512 | 8 | 60% | 4 |
| Dense 100B–120B | 120B parameters, 8K context | 8 | 2,048 | 512 | 8 | 60% | 4 |
| MoE 8×7B class | 47B total / 13B active parameter assumption, 8K context | 16 | 2,048 | 512 | 8 | 55% | 4 |
| Long context 128K | 70B parameters, 128K context | 2 | 32,768 | 2,048 | 4 | 25% | 4 |
| High throughput serving | 70B parameters, larger batch | 64 | 2,048 | 512 | 8 | 50% | 4 |
| Low latency serving | 70B parameters, small batch and shorter context | 1 | 1,024 | 256 | 4 | 20% | 2 |

Token counts in this table are the preset's initial values, not fixed context limits or guarantees about a model's actual tokenizer. The selected workload profile also supplies an internal compute scaling factor used by the simplified scheduler.


### What token variability (CV) means

The presets assume different degrees of variation in input request length, depending on the model profile or serving scenario.

Token variability (CV) is the **coefficient of variation** in statistics:

$$
CV=\frac{\sigma}{\mu}
$$

- $\mu$: mean input length in tokens
- $\sigma$: standard deviation of input length in tokens

For example, if the mean input length is 2,048 tokens:

| CV | Standard deviation | Assumed spread of input lengths |
|---:|---:|---|
| 20% | Approx. 410 | Small |
| 35% | Approx. 717 | Somewhat small |
| 50% | Approx. 1,024 | Large |
| 60% | Approx. 1,229 | Very large |

The current presets use values such as 35% for Dense 7B–8B (relatively homogeneous inputs), 60% for Dense 70B (a mixture of requests with different lengths), 55% for MoE (mixed input lengths), 25% for Long Context 128K (predominantly long inputs with relatively consistent lengths), and 20% for Low Latency (primarily short inputs in a latency-sensitive serving scenario).

**These values are not measured characteristics of the respective models, nor are they general statistical properties associated with particular model sizes or architectures.** They are assumptions introduced to create different workload conditions in the simulation.

In practice, input-length distributions can differ substantially for the same 70B model depending on whether it is used for chat, RAG, code generation, or long-document summarization. Conversely, if 7B and 70B models process the same input data, their input-token-length distributions will fundamentally be the same. The CV should therefore be understood as a workload assumption, not an intrinsic model property.

## Precision assumptions

| Selection | Bytes per parameter used for weight sizing |
|---|---:|
| BF16 / FP16 | 2.0 |
| FP8 | 1.0 |
| INT4 | 0.5 |

The profile panel reports a rough total weight footprint before runtime overhead. The simulation's internal model-memory estimate applies an additional factor and includes simplified activation, KV, and workspace terms. Quantization metadata, scale tensors, packing, mixed-precision layers, allocator behavior, and runtime-specific reservations are not fully represented.

## What the simulator compares

After applying a preset, the underlying observatory provides the same controls and analysis modes as the base version:

- TP, PP, DP, and Hybrid scheduling.
- GPU count, microbatch count, batch size, input/output token lengths, and token-length variability.
- Uniform or long-tail input distributions and padding / length-aware grouping.
- VRAM feasibility estimation.
- Compute, communication, explicit dependency wait, and modeled Idle intervals.
- Synchronized GPU timeline playback.
- Same-workload comparison across all four scheduling strategies.
- Import of Chrome Trace Event JSON, PyTorch Profiler JSON, generic JSON / JSONL, and CSV.
- Export of the currently displayed event set as JSON.

For detailed metric definitions, trace-format notes, and interpretation guidance, see the [base GPU Execution Observatory README](../execution-observatory/README.md).

## Recommended workflow

1. Choose a GPU generation and a representative GPU model.
2. Choose the LLM workload type and weight precision.
3. Apply the preset to initialize the controls.
4. Set the GPU count and any scenario-specific values.
5. Run the selected strategy, then compare all strategies using the same workload.
6. Change one assumption at a time to understand which parameter drives the result.
7. If available, import a trace collected from the target environment and compare the observed timeline with the modeled scenario.

Do not compare runs as if they were hardware benchmarks simply because the preset names match the hardware used in a real system.

## Important limitations

- Presets are starting assumptions, not validated benchmark profiles or a complete hardware simulator.
- The encoded compute and communication indices are relative scaling factors in this page's model. They are not directly comparable to vendor peak FLOPS, measured all-reduce bandwidth, or end-to-end tokens per second.
- The simulator does not automatically detect the installed GPU, driver, CUDA version, framework, or interconnect.
- A selected GPU profile does not reproduce all differences between PCIe, SXM, NVLink, NVSwitch, Grace-Blackwell, or multi-node topologies.
- LLM profiles abstract model architecture and serving conditions. Real memory and compute behavior depends on layer dimensions, attention implementation, KV-cache dtype and layout, context length, batching, speculative decoding, MoE routing, and runtime scheduling.
- The trace importer is a lightweight parser and heuristic classifier, not a replacement for vendor profiling tools.
- Synthetic execution times and memory estimates are illustrative outputs of the implemented model. They must not be presented as measured performance or as a guarantee of production behavior.

Use the profiles to establish reproducible starting scenarios, then validate any capacity, performance, or architecture decision with representative measurements on the actual system.
