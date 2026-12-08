# Rust performance decisions

Identify the limiting resource before changing representations. Compare identical optimized profiles, features, targets, and representative workloads with debug symbols enabled (`cargo bench` uses the bench profile, which may have repo overrides). See [The Rust Performance Book](https://nnethercote.github.io/perf-book/profiling.html) for profiling setup, `samply` on macOS, flamegraphs, and allocation profilers.

## Remove repeated work before changing machinery

Trace ownership and allocations across the hot path for repeated formatting, large buffer clones, temporary collections, repeated hashing, and un-reused state. Measure before calling them bottlenecks; iterator chains and smaller diffs do not prove speedups.

| Observed cost | Candidate change and tradeoff |
| --- | --- |
| Expensive fallback built on the success path | Use the lazy `_else` combinator; keep cheap constants eager. |
| Collection allocated only for single-pass inspection | Consume the iterator directly when ownership and readability stay clean. |
| Fresh output buffer allocated per call | Reuse capacity via `clear` or a caller-supplied buffer; note retained peak capacity. |
| Large enum variant inflates every stored value | Check layout and frequency; boxing the rare payload shrinks inline size at the cost of allocation and indirection. |
| Large generic function monomorphized for many types | Use a thin generic wrapper over a shared concrete or erased core when specialization buys little. |
| Shared lock or counter dominates | Partition ownership or batch work before switching primitives, checking fairness and latency. |

- **Capacity, stack, and hashing**: Reserve capacity from credible bounds or observed workloads, avoiding grow/shrink churn in reused buffers. `Box::new(large_value)` can still build or move a large temporary on the stack; use a heap-first construction path and verify when stack pressure matters. Change hashers only after evaluating attacker-controlled input and collision resistance.
- **Ergonomic APIs first**: Microsoft's [allocation reuse](https://github.com/microsoft/rust-guidelines/blob/9585e288d21d2da994a0550c926a09b62d79f8bd/src/guidelines/performance/M-MEM-REUSE.md) motivates optional caller control, not output parameters or arenas on every API; keep return-value APIs when they meet targets.

## Account for async state and scheduling

- **Future size**: Values live across `.await` grow the future's state, inflating per-task memory and moves. When material, inspect `size_of_val(&future)`, shorten large temporaries, box selectively (trading inline size for allocation/indirection), or move setup before the `async` body while preserving execution timing and cancellation semantics. See [future size](https://github.com/microsoft/rust-guidelines/blob/9585e288d21d2da994a0550c926a09b62d79f8bd/src/guidelines/performance/M-ASYNC-STACK-SIZE.md).
- **Throughput vs. latency**: Track useful completed work per CPU alongside wall time. Batching and partitioning amortize scheduling, locks, and I/O but can increase tail latency; apply only to measured workloads, never to make every API batch-oriented, and avoid spinning or extra tasks solely to flatter microbenchmarks. See [throughput tradeoffs](https://github.com/microsoft/rust-guidelines/blob/9585e288d21d2da994a0550c926a09b62d79f8bd/src/guidelines/performance/M-THROUGHPUT.md).
- **Telemetry**: Measure telemetry as part of the workload. Prefer structured events and aggregation over hot-loop formatting, benchmark both enabled and disabled instrumentation matching production, and preserve signals needed to diagnose failures and latency.
- **Keep only justified changes**: Retain an optimization only when measured gains or an explicit requirement justify its complexity, and report measurement limits.
