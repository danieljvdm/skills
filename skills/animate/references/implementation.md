# Implement motion

1. Identify the state transition, trigger, and purpose, then inspect existing component motion and tokens. Reuse the installed library; simple hovers, presses, and fades usually need only CSS transitions.
2. Consult [principles](principles.md) for timing, properties, and reduced motion, and [gestures](gestures.md) for direct manipulation.
3. Keep controls usable throughout transitions, with accurate focus and pointer behavior on entering and exiting content. Rapid toggles and repeated notifications must continue from their current visible state instead of jumping to a stale endpoint.
4. Verify at normal speed, under repeated or interrupted input, and with reduced motion; use slow playback to inspect suspected jumps, and test gestures on the target input device when available. Run required repository checks and follow its testing policy.

## When a plan is requested

Provide affected files, intended behavior, constraints, and verification steps. Include settled exact values or the open decisions the implementer must resolve, adapting detail to the task and storing plans where repository policy permits.
