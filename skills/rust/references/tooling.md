# Rust tooling

## Establish the build being checked

- **Target and toolchain**: Use repository task entrypoints first; otherwise pass `-p`, target, and supported features explicitly. Check `rust-toolchain.toml`, `rust-version`, workspace settings, and CI; passing on a newer local compiler does not verify MSRV.
- **Feature verification**: Cargo unifies features across dependency edges. Test supported feature sets directly: `--all-features` can mask missing feature gates or mix incompatible backends, and `--no-default-features` applies only where supported. Trace feature activation with `cargo tree -e features -i <dependency>`. See the [Cargo features reference](https://doc.rust-lang.org/cargo/reference/features.html).
- **Additive features and toolchain discipline**: Make optional features additive without disabling existing behavior (another dependent may enable a feature even when one edge disables defaults). Keep platform, runtime, and `no_std` support explicit, and never bump edition, MSRV, or dependencies as a side effect of a code change.
- **Crate layout**: Start with the smallest useful crate structure, use workspace inheritance where members genuinely share policy, and keep resolver and feature behavior explicit. Split crates only for real dependency, compilation, reuse, or ownership boundaries.

## Keep the feedback loop focused

Pick only the checks the change requires, applying repository lockfile and feature policy:

| Question | Useful check |
| --- | --- |
| Does the affected crate typecheck? | `cargo check -p <package>` with relevant targets/features |
| Does formatting and linting pass? | Repo tasks, or `cargo fmt --all -- --check` and scoped `cargo clippy` |
| Does the changed behavior work? | Existing focused test or real executable workflow |
| Do public examples still work? | `cargo test -p <library-package> --doc` with supported features |
| Why did dependency features change? | `cargo tree -e features -i <dependency>` |

- **Clippy and `cargo check`**: Interpret Clippy findings in context, preserve configured lint policy, and fix real design flaws rather than silencing them. Use narrow, explained suppressions when intentional, preferring `#[expect(...)]` where MSRV allows. Remember `cargo check` does not run tests or verify runtime behavior.
- **Test runners and doctests**: Use [nextest](https://nexte.st/docs/running/) when the repo uses it, run doctests explicitly (do not assume the unit runner covers them), and reuse valid results while relevant code and config are unchanged.
- **Assertions and test tools**: Assert observable contracts (multiple assertions can specify one behavior). [Insta](https://insta.rs/) fits structured snapshot diffs (review diffs before accepting), and [cargo-mutants](https://mutants.rs/) probes concrete test gaps; neither is a mandatory dependency or gate.
- **Consumer-perspective API checks**: Library unit tests can hide private visibility or dev-dependency features. For public API changes with real uncertainty around imports, trait bounds, feature gates, or examples, verify via an existing integration test, doctest, or small temporary consumer without adding a permanent harness unnecessarily.
