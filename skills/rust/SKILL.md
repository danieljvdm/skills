---
name: rust
description: Write, review, or refactor Rust code, including ownership, public APIs, errors, async lifecycles, unsafe boundaries, Cargo checks, and performance.
license: MIT
metadata:
  source: "https://github.com/apollographql/skills/tree/9dda1397730370aeb8df4ff8f2015c34c86b5003/skills/rust-best-practices"
  source_commit: "9dda1397730370aeb8df4ff8f2015c34c86b5003"
  source_skill: "rust-best-practices"
---

# Rust

## Starting rules

- **Inspect the crate first**: Check manifests, toolchain, features, nearby code, and repository commands. Preserve MSRV, runtime, public contracts, and dependency policy. Verify version-sensitive APIs against locked crate source or versioned docs (compiler suggestions and latest docs can exceed the supported toolchain).
- **Name boundaries before changing types**: Borrow when the caller retains ownership; take ownership when the callee stores, consumes, or transfers the value. A clone can be the right contract, but diagnose lifetime and sharing requirements before adding clones, refcounting, locks, or broader lifetime bounds just to appease the compiler.

## Reference routing

Read only the reference needed for the decision:

- Ownership, domain types, dispatch, or public API compatibility: [API and ownership](references/api-and-ownership.md).
- Error contracts, panics, unsafe abstractions, or FFI: [errors and safety](references/errors-and-safety.md).
- Async tasks, shared state, cancellation, or shutdown: [async and resources](references/async-and-resources.md).
- Cargo features, diagnostics, test selection, or crate configuration: [tooling](references/tooling.md).
- Allocation, CPU, contention, future size, or optimization claims: [performance](references/performance.md).

## Scope and sources

- Repository policy and active testing, debugging, and performance workflows govern those activities; ordinary edits do not require new tests, benchmarks, dependencies, or project layout changes.
- Run required repository checks plus focused checks for changed behavior, and state which feature and target configuration was verified when that limits the result.
- References distill Apollo's Rust practices, [Microsoft's Pragmatic Rust Guidelines](https://microsoft.github.io/rust-guidelines/), and the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/). Consult linked chapters for deeper questions and installed crate docs for version-sensitive details; upstream preferences on panic recovery, error shape, runtimes, allocators, or layout are not blanket project requirements.
