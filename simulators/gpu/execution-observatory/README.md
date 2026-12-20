# GPU Execution Observatory

A browser-local simulator and trace viewer for examining GPU execution structure, communication overhead, synchronization waits, and time spent without ready work.

This page is designed to answer a practical question: **where does the elapsed execution time go across the GPU lanes, and which parts of that time are observed, modeled, or still unknown?**

## Open the application

Open [gpu_execution_observatory.html](gpu_execution_observatory.html) in a modern browser. The page is self-contained and does not require a backend service.

## What it analyzes

The observatory combines two operating modes.

### 1. Synthetic execution simulation

The workload controls let you construct a simplified inference-style workload and generate an execution schedule.

| Control | Meaning |
|---|---|
| Parallelism strategy | Select Tensor Parallelism (TP), Pipeline Parallelism (PP), Data Parallelism (DP), or Hybrid (TP × DP). |
| GPU count | Number of GPU lanes represented in the schedule (2–16, in steps of two). |
| Iterations / microbatches | Number of microbatches scheduled in the run. |
| Batch size | Number of requests represented in each microbatch. |
| Mean input length | Mean input-token length used to construct request-length samples. |
| Input length variability (CV) | Controls the spread of request lengths around the mean. |
| Output length | Output-token assumption used by the workload model. |
| Input length distribution | Choose a uniform spread or a long-tail distribution. |
| Batching policy | Pad to the longest sequence, or use length-aware grouping. |
| VRAM capacity per GPU | Per-GPU memory capacity used for the allocation feasibility estimate. |
| Compute per stage | Base compute-time assumption before workload and GPU scaling factors. |
| Host batch supply interval | Interval at which new microbatches become available; a larger interval can expose modeled queue starvation. |
| Communication overhead | Simplified communication-time assumption for collectives and synchronization. |
| Workload imbalance | Adds variation between GPU lanes to represent uneven work. |
| Pipeline stages | Number of pipeline stages used by PP, subject to the GPU count. |

Press **Run simulation** to build and play the selected schedule. Press **Compare all strategies** to evaluate TP, PP, DP, and Hybrid under the same generated request-length samples and common workload settings. The comparison includes wall time, summed Idle GPU-ms, Idle share, maximum per-GPU Idle time, and Compute share. A strategy can also be opened from the comparison table.

### 2. Imported trace inspection

The trace importer accepts:

- Chrome Trace Event JSON.
- PyTorch Profiler trace JSON.
- Generic JSON containing an event array.
- JSON Lines / NDJSON.
- CSV with a header row.

For Nsight Systems, export the `.nsys-rep` capture to SQLite, CSV, or JSON first; the native binary report is not parsed directly by this page.

The parser looks for common event-name, start-time, duration/end-time, and GPU/device fields. It recognizes event arrays under common container keys such as `traceEvents`, `events`, `activities`, and `records`. It normalizes timestamps to milliseconds and shifts the earliest recognized event to time zero. If a category is absent, the event name is used to infer a likely category.

The built-in sample trace can be loaded to inspect the timeline without preparing an external file. **Return to synthetic** switches back to the modeled workload.

## Reading the execution summary

The summary separates the following categories:

| Category | Interpretation |
|---|---|
| Compute | Duration assigned to GPU kernel execution. |
| Communication | Data movement or collective communication, such as AllReduce / NCCL. |
| Explicit wait | A recognized dependency or synchronization wait. |
| Idle | In synthetic mode, an explicit modeled interval in which a GPU lane has no ready work. |
| Unobserved gap | In imported-trace mode, a time interval not covered by recognized events on that lane. |

Important metric distinctions:

- **Wall time** is the end-to-end span of the schedule or imported event set.
- **GPU time** is the sum of event durations across GPU lanes; it is not the same as wall time.
- **GPU time loss** in the synthetic model groups communication, explicit waits, and modeled Idle intervals.
- **Idle GPU-ms** is summed across GPU lanes. It can exceed wall time because several GPUs can be idle at the same time.
- **Unobserved gaps** are shown separately for imported traces. They are not silently converted into measured Idle or proven stalls.

The timeline is synchronized across GPU lanes. Select an event to inspect its interval, and use Play, Step, the scrubber, or playback speed to follow the schedule.

## Understanding TP, PP, DP, and Hybrid

- **TP — Tensor Parallelism:** GPUs work on shards of the same microbatch. The model includes a synchronization barrier; faster ranks can wait for the slowest rank, and communication overhead is represented explicitly.
- **PP — Pipeline Parallelism:** model stages are arranged in sequence. A microbatch must pass through preceding stages, so pipeline fill/drain and stage availability can create bubbles.
- **DP — Data Parallelism:** replicas process separate portions of the batch. Differences in local work can cause replicas to wait for slower partitions before synchronization.
- **Hybrid:** the GPU pool is divided into TP groups, with separate DP groups processing independent batch partitions before cross-replica synchronization.

These are simplified scheduling representations. They are not full implementations of distributed inference or training runtimes.

## Trace export

Use **Export current events (JSON)** to download the currently displayed event list. The exported event structure uses millisecond timestamps and includes GPU lane, start, end, category, and event name fields.

## Interpretation and limitations

1. Synthetic durations are illustrative model outputs, not hardware benchmarks or predictions calibrated to a specific GPU.
2. GPU model, clock, power, thermal state, PCIe/NVLink topology, driver, CUDA/runtime version, framework, kernel selection, and communication implementation can materially change real results.
3. The memory calculation is an approximate feasibility model. It is not a complete accounting of weights, optimizer state, KV cache layout, allocator fragmentation, graph pools, activations, workspaces, or runtime reservations.
4. The trace importer is a lightweight event parser. It does not replace Nsight Systems, Nsight Compute, PyTorch Profiler, or a vendor profiler, and it does not validate every producer-specific trace schema.
5. Category inference from event names is heuristic. Inspect the source trace when classification matters.
6. A gap in an imported trace may reflect missing instrumentation, filtering, timestamp alignment, or an event type not recognized by the parser. Do not interpret it automatically as GPU Idle.
7. The simulator does not execute a model, launch GPU kernels, measure a physical device, or collect profiler traces from the host.

Use this page to explore hypotheses and inspect supplied event data. Validate performance conclusions with repeatable measurements on the target hardware and software stack.
