# Async and resources

Use the repository's runtime; examples below name Tokio where runtime-specific. Verify version-sensitive contracts against the locked runtime's docs.

## Choose the execution and ownership boundary

- **Blocking and CPU work**: Async I/O avoids occupying worker threads while waiting, but never makes sync I/O or heavy CPU work nonblocking. Use async runtime APIs or a matching executor: Tokio's `spawn_blocking` fits bounded blocking work (its large default pool is not a CPU concurrency budget), bounded pools fit sustained CPU parallelism, and dedicated threads fit persistent blocking loops. See [spawn_blocking](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html).
- **Cooperative scheduling**: Loops containing `.await` still starve peers if every awaited op resolves immediately. For demonstrated fairness issues, chunk work, use runtime cooperative scheduling, or offload CPU work; tune chunk size to latency and throughput rather than a fixed yield interval. See [Tokio cooperative scheduling](https://docs.rs/tokio/latest/tokio/task/coop/index.html).
- **Async signatures and `Send`**: Prefer `async fn` for ordinary APIs; return an explicit future when callers need expressible bounds, eager setup, or measured capture control. Preserve promised `Send` bounds across `.await`. For `tokio::spawn`, `Send + 'static` means the task can move across threads and borrows no short-lived external data (not that it lives forever); local runtimes can validly run non-`Send` tasks.

## Shared state has a synchronization contract

- **Lock choice**: Use `std::sync::Mutex` for short synchronous critical sections that drop the guard before `.await` (make the boundary explicit via a lexical scope or non-async helper) when contention is acceptable. Use an async mutex only when a lock must span `.await`, or use an owner task with message passing for I/O resources. Choose by access pattern, not because the enclosing function is `async`. See [Tokio shared state](https://tokio.rs/tokio/tutorial/shared-state).
- **Atomicity across `.await`**: Releasing a lock before awaiting removes blocking but breaks atomicity: a read, remote `.await`, and later write can race with other writers. Recheck versions, use an atomic transition, or assign a single owner when atomicity is required.
- **Backpressure**: Account for both queued items and tasks in flight whenever producers can outpace consumers. Bounded channels fail if bypassed by unbounded queues or spawn loops. Decide explicitly whether overload waits, rejects, or drops work.

## Cancellation can interrupt a protocol

- **Audit every `.await`**: Check what already happened, what state survives, and whether retries duplicate side effects. Dropping a future runs destructors for owned state but neither undoes I/O nor finishes remote protocols; a waiter timeout never proves a remote operation failed.
- **`select!` and partial progress**: Tokio `select!` drops losing branch futures: `read` and `recv` can be cancellation-safe while `read_exact` and `write_all` lose partial progress on restart. Keep progress outside recreated futures or drive operations to an explicit completion/abort boundary. Cancellation-safe primitives do not make multi-step sequences transactional. See [Tokio's cancellation-safety reference](https://docs.rs/tokio/latest/tokio/macro.select.html#cancellation-safety).
- **Task ownership**: Every spawned task needs an owner that observes completion and failure. Dropping a Tokio `JoinHandle` detaches rather than cancels; separate `JoinError` from the task's `Result`. Aborting a `spawn_blocking` handle cannot stop already-started work, so cancellation requires cooperative checks. See [JoinHandle](https://docs.rs/tokio/latest/tokio/task/struct.JoinHandle.html).
- **Graceful shutdown**: Stop accepting new work, signal owned tasks, and wait for the chosen drain or stop policy using existing task tracking and cancellation primitives. Put async cleanup on an explicit shutdown path rather than relying on `Drop`. See [Tokio's shutdown guide](https://tokio.rs/tokio/topics/shutdown).
