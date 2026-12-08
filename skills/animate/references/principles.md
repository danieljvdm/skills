# Motion principles

## Purpose and timing

- **Purpose**: Use the smallest motion that acknowledges input, explains a state change, or preserves identity across states. Keep repeated actions fast and avoid movement that distracts from reading or acting.
- **Duration**: Reuse existing timing tokens. Starting points: roughly 100-250ms for small presses or popovers, longer for larger sheets communicating travel, and bespoke pacing for long explanatory sequences. Judge perceived response and interruption rather than enforcing a universal 300ms cutoff.
- **Easing and springs**: Use ease-out for responsive input-triggered motion, ease-in-out for movement between visible positions, and springs when retargeting and velocity matter. Keep deliberate existing curves that already work.

## Spatial continuity

- Anchor popover scaling to its trigger; use a centered origin for centered dialogs.
- Use modest scale offsets so text never shrinks into illegibility; prefer a pure fade when spatial movement adds no meaning.
- Align entry and exit paths with the user's spatial expectation.

## Rendering cost

- Prefer `transform` and `opacity` when they express the effect cheaply. When expanding content requires layout changes (such as height), contain and measure the work instead of banning it or distorting content with scale.
- Scope transitions strictly to the intended properties.
- Acceleration depends on property, browser, and engine: inspect the installed library and a performance trace before claiming dropped frames or rewriting. See [Motion's performance guide](https://motion.dev/docs/performance). Avoid permanent layer promotion or `will-change` without measured proof.

## Accessibility and interaction

- Honor `prefers-reduced-motion` by removing or simplifying discomfort-inducing movement while keeping state feedback (an instant change or gentle fade; never require a fade when no motion is needed).
- Keep focus, keyboard operation, and accessible state in sync, and never let decorative transitions delay control availability.
- Gate hover-only effects behind hover capability queries and provide equivalent touch and keyboard interactions.
