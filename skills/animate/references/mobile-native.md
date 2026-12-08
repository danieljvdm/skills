# Mobile web interactions

For mobile websites and PWAs (not Expo apps). Verify on a real phone when possible: desktop emulation misses touch, browser chrome, keyboard, and safe-area behavior. See [principles](principles.md) for timing and reduced motion, and [gestures](gestures.md) for drag continuity.

## Touch feedback

- **Hover gating**: Wrap hover effects in `@media (hover: hover) and (pointer: fine)` so taps never leave hover animations stuck while hybrid touch-and-mouse devices still work.
- **Immediate press states**: Trigger press feedback on finger-down via `:active` (or `pointerdown` for JS-driven feedback), since `click` fires after release. Preserve action and keyboard behavior.
- **Tap responsiveness**: Use `touch-action: manipulation` to remove double-tap delay on tappable controls. When suppressing the browser tap highlight, supply a visible press state instead.
- **Selection**: Disable text selection and long-press callouts on control labels when they interfere with interaction; keep readable content selectable.

## Gestures and moving surfaces

- **Axis locking**: Set `touch-action` to the axis left to the browser (`pan-y` for horizontal carousels, `pan-x` for vertical sheet handles). Use `none` only when the surface owns both axes and users can scroll past it. Prefer native scrolling with CSS scroll snap for simple carousels.
- **Scroll containment**: Contain scroll chaining inside scrollable sheets, avoid global `touchmove` blocking, and preserve page scrolling and pull-to-refresh where expected.
- **Viewport height**: Use `100dvh` for shells or sheets tracking browser chrome changes, and `100svh` for stable first-screen sections. Check bottom-pinned controls with the software keyboard open.
- **Safe areas**: Account for safe-area insets on edge-reaching sheets, toasts, and bottom controls; `env(safe-area-inset-*)` requires `viewport-fit=cover` in the viewport meta tag to return nonzero values.
- **iOS input zoom**: Keep mobile input font sizes at least `16px` instead of disabling user zoom so iOS focus does not zoom the page. Match keyboard type and return key to input purpose.
- **Browser chrome**: Set `theme-color` per supported color scheme to match the top surface when chrome clashes.

## Verify on a phone

Test tap, long press, drag, scroll, interruption, software keyboard, landscape, and installed PWA mode as supported. When hardware is unavailable, report what was checked in code or emulation and what remains unverified on a device.
