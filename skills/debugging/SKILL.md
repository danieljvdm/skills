---
name: debugging
description: Diagnose bugs, regressions, and unexplained behavior, then implement and verify an authorized fix.
---

# Debugging

1. **Pin the failure:** state expected vs observed behavior, environment, and revision/config. Reuse an existing reproduction or trace; build the smallest new reproducer only when unclear.
2. **Bisect to first divergence:** trace the failing path to where behavior first splits. Name the leading hypothesis and the single observation that distinguishes it from the runner-up, then run the cheapest probe. A tool or access error is evidence about that boundary, not proof the app is broken.
3. **Test shared assumptions:** when repeated fixes fail the same way, stop patching, name the assumption they share, and run an observation that can disprove it (or escalate to [first-principles](../first-principles/SKILL.md) if hitting an apparent tool/library limit).
4. **Fix the cause, not the symptom:** apply the smallest authorized fix in scope. Never hide a defect behind broader retries, fallbacks, or swallowed exceptions. If the practical step is a mitigation, state what it relieves and what remains.
5. **Verify at the boundary:** confirm the fix at the affected boundary and run applicable repo checks. Promote recurring custom probes into shared tooling via [feedback-loops](../feedback-loops/SKILL.md). Critical-path changes need [measure-performance](../measure-performance/SKILL.md).

Report cause, evidence, change, and verification result in plain English (keep raw traces in a supporting artifact). When unresolved, state uncertainty and the next discriminating check.
