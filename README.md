# ComputeScope

**Interactive Simulation & Execution Analysis**

ComputeScope is a collection of browser-based simulators for examining how compute, parallel execution, communication, memory capacity, CPU scheduling, storage I/O, and kernel behavior shape system performance.

The project emphasizes execution structure rather than headline throughput alone. Its simulators expose timelines, waiting periods, idle intervals, resource constraints, and the effects of changing workload or infrastructure assumptions. They are intended for architectural exploration, comparative analysis, and trace inspection.

## Simulators

### GPU execution analysis

| Simulator | Purpose |
|---|---|
| [GPU Execution Observatory](simulators/gpu/execution-observatory/README.md) | Inspect GPU execution timelines, compute, communication, explicit waits, idle periods, memory estimates, and imported profiler traces. |
| [GPU Execution Observatory — Hardware & LLM Profiles](simulators/gpu/execution-observatory-profiles/README.md) | The same observatory with selectable GPU-generation/model, LLM workload, and precision presets that populate editable starting values. |
| [GPU Parallel Scaling Simulator](simulators/gpu/parallel-scaling/gpu_parallel_scaling_simulator.html) | Compare TP, PP, and DP scheduling patterns, pipeline bubbles, communication, request-length variation, and modeled optimization effects. |
| [GPU Glossary](reference/gpu/gpu_glossary.html) | Searchable bilingual reference for GPU parallelism and related concepts. |

### CPU, I/O, and kernel analysis

| Simulator / tool | Purpose |
|---|---|
| [CPU & I/O Observability](simulators/cpu/observability/cpu_io_observability-v2.html) | Explore CPU scheduling and I/O behavior, or visualize externally collected eBPF data. |
| [Linux Kernel Next-Generation Impact](simulators/kernel/nextgen-impact/notate_lab_nextgen_impact.html) | Explore modeled I/O, Zero-Copy, scheduling, NUMA, and kernel optimization scenarios. |
| [Trace-to-JSON Converter](tools/trace/trace_to_json_converter.html) | Convert bpftrace-style output or CSV measurements into the JSON structure used by the CPU & I/O observability page. |
| [I/O Glossary](reference/io/io_glossary.html) | Searchable bilingual reference for I/O and CPU observability concepts. |

## How to use

The HTML applications are designed to run locally in a modern browser.

1. Clone or download this repository.
2. Open the relevant HTML file in a current version of Chrome, Edge, Firefox, or Safari.
3. Adjust the controls and run the simulation, or import a supported trace where available.
4. Compare timelines and metrics while changing one or more assumptions.

The applications are standalone browser pages. They do not require a project-specific backend service. Imported files are processed in the browser by the relevant page.

## Understanding the results

ComputeScope deliberately distinguishes three kinds of information:

- **Modeled / synthetic execution:** timelines generated from the simulator's internal scheduling and workload model. These are useful for controlled comparisons, but are not measurements of a physical GPU or server.
- **Imported trace events:** event intervals read from a profiler or user-provided file. These represent the contents of the supplied trace, subject to the parser's supported formats and category inference.
- **Reference presets:** nominal hardware and workload assumptions used to initialize controls. They are convenient starting points, not guaranteed device measurements or benchmark calibration.

A numerical result should therefore be interpreted in the context of its source. A modeled Idle interval is a consequence of the simulator's assumptions; an unclassified gap in an imported trace is not proof that a GPU was idle or stalled. Likewise, estimated memory use is not a substitute for checking the actual runtime's allocation behavior.

## Repository layout

```text
ComputeScope/
├── README.md
├── assets/
│   └── tensortiger.jpg
├── simulators/
│   ├── gpu/
│   │   ├── execution-observatory/
│   │   │   ├── gpu_execution_observatory.html
│   │   │   └── README.md
│   │   ├── execution-observatory-profiles/
│   │   │   ├── gpu_execution_observatory_profiles.html
│   │   │   └── README.md
│   │   └── parallel-scaling/
│   │       └── gpu_parallel_scaling_simulator.html
│   ├── cpu/
│   │   └── observability/
│   │       └── cpu_io_observability-v2.html
│   └── kernel/
│       └── nextgen-impact/
│           └── notate_lab_nextgen_impact.html
├── tools/
│   └── trace/
│       └── trace_to_json_converter.html
├── reference/
│   ├── gpu/
│   │   ├── gpu_glossary.html
│   │   └── gpu_parallel_scaling_simulator.md
│   └── io/
│       └── io_glossary.html
```

## Design principles

- **Execution timelines:** show where time is spent across compute, communication, synchronization, waiting, and idle intervals.
- **Comparable conditions:** where strategy comparison is provided, keep workload inputs and infrastructure assumptions aligned across the compared schedules.
- **Inspectable assumptions:** expose key workload and hardware parameters rather than hiding them behind a single performance score.
- **Trace-aware interpretation:** preserve the distinction between supplied observations, inferred event categories, and simulator-generated intervals.
- **Browser-first operation:** keep the interactive analysis accessible without requiring a dedicated server.

## Scope and limitations

ComputeScope is an experimental analysis and simulation project, not a production inference engine, profiler, hardware qualification suite, or performance guarantee. Synthetic timings and What-If results depend on the implemented model. Real-world behavior also depends on GPU SKU and configuration, clocks, power limits, memory pressure, topology, drivers, runtime, framework, kernels, communication libraries, batching policy, and the actual request distribution.

Use controlled benchmarks and traces collected from the target environment before making deployment or capacity-planning decisions.

## License

See the license information distributed with the relevant project files. If no license file is present, do not assume that the repository contents are licensed for unrestricted reuse.
