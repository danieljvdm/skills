# Errors and safety

## Design errors around caller decisions

- **`Result`, `Option`, and context**: Use `Result` for expected failure and `Option` for absence. Preserve error causes during translation and attach context at the boundary that knows which operation failed. Never replace structured errors with formatted strings, and discard errors with `.ok()` or defaults only when that is the intended contract.
- **Granularity**: Scope error types to the unit of fallibility rather than one crate-wide catch-all enum or one type per function. Expose actionable distinctions (missing data, invalid input, temporary failure) and keep backend details behind the boundary.
- **Enums vs. opaque structs**: Use an enum when matching variants is part of the API (deciding explicitly between exhaustive and extensible variants), or a struct with private internals and public query methods when internal failure causes evolve. Apollo favors typed library errors while Microsoft's [error design](https://github.com/microsoft/rust-guidelines/blob/9585e288d21d2da994a0550c926a09b62d79f8bd/src/guidelines/libs/ux/M-ERRORS-CANONICAL-STRUCTS.md) favors stable structs; pick by existing contract and caller needs without adding backtraces blindly.
- **Reporting crates and telemetry**: Match crate conventions: `thiserror` for typed errors and source chains, `anyhow` (or equivalent) at application presentation boundaries, keeping typed recovery where callers branch. Libraries return errors; emit telemetry once at the application boundary instead of logging and re-propagating at every layer.
- **Combinators**: Use `?` to propagate, `map_err` to translate, and explicit branches when recovery changes control flow. Use lazy fallbacks (`ok_or_else`) when building the error is expensive; keep cheap values eager.

## Panic is not a recoverable failure channel

- **External input vs. invariants**: Handle invalid external input with fallible parsing or operations. Use assertions or `expect` (naming the violated invariant) for broken internal invariants, encode invariants in types when simple, and do not invent unactionable error variants solely to avoid a panic.
- **Unwinding and isolation**: Never rely on catching panics for normal control flow (`panic = "abort"` may be enabled). Because `catch_unwind` does not roll back mutations, hosts isolating panicking work must track which state may be partially modified and discard or restore it before reuse. Follow host policy rather than forcing process restarts on every panic. See Microsoft's [panic-continuation rationale](https://github.com/microsoft/rust-guidelines/blob/9585e288d21d2da994a0550c926a09b62d79f8bd/src/guidelines/correctness/M-PANIC-CONTINUATION.md).
- **Destructors and preconditions**: Provide explicit `finish`, `flush`, or `close` methods when release can fail (`Drop` cannot return `Result`). Keep destructors unwind-safe without double-panicking, and never rely on debug-only assertions to enforce `unsafe` preconditions.

## Unsafe preserves a safe caller's guarantees

- **Justification**: Prefer safe Rust or established abstractions. Introducing `unsafe` for speed requires measurement, and unsafe casts or `unsafe impl Send` are never shortcuts around ownership problems.
- **Soundness proofs**: Document caller obligations on every unsafe API and the proof at each unsafe operation: allocation validity, bounds, alignment, initialization, aliasing, lifetimes, and synchronization as applicable (null checks and `repr(C)` alone are insufficient). Safe wrappers must hold for every permitted safe caller, including panicking callbacks and misbehaving safe trait implementations.
- **FFI boundaries**: Specify pointer ownership, deallocation responsibility, callback lifetimes, thread affinity, and allowed unwind behavior. Keep ABI and conversion code in a focused boundary module (a separate crate is not mandatory) and express core logic in ordinary Rust types.
- **UB verification**: Verify affected invariants against the [Rust Reference on undefined behavior](https://doc.rust-lang.org/reference/behavior-considered-undefined.html). Run [Miri](https://github.com/rust-lang/miri) on exercisable paths to catch UB (passing Miri does not prove soundness, and unsupported FFI needs other evidence), following repository unsafe and verification policies.
