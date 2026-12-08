# Review motion

- **Scope**: Limit findings to the requested diff, component, or area. Account for existing timing tokens, interaction frequency, and intended behavior; apply [principles](principles.md) and [gestures](gestures.md).
- **Evidence-based findings**: Report issues backed by real harm (delayed feedback, jumping on interruption, broken focus, unnecessary movement, inconsistent spatial behavior, or measured rendering cost), naming the trigger and user-visible impact. Different easing tastes or arbitrary frequency limits are not findings.
- **Ordering and format**: Prioritize functional and accessibility issues, then responsiveness and cohesion. Cite locations and propose the smallest useful fix; a clean review is valid. Format as a table, prose, or diff as clearest, and issue a blocking verdict only when asked.
- **Uncertainty and tradeoffs**: When code alone cannot confirm feel or performance, flag the uncertainty and suggest a focused visual or performance check. Preserve documented tradeoffs unless new evidence invalidates them.
