# Expo and React Native motion

Inspect the installed Expo SDK, animation packages, navigation setup, and motion tokens before choosing APIs. Package and gesture APIs vary by version; install compatible packages through Expo's installer in Expo projects. Common tools: `react-native-reanimated`, `react-native-worklets`, `react-native-gesture-handler`, and `expo-haptics`.

## Decide what should move

- Name the transition's purpose: feedback, state indication, spatial continuity, or explanation. Keep frequently repeated actions restrained.
- Prefer native navigation and platform controls where they already express the transition (stack navigation, screen-sized sheets, tabs, pull to refresh). In Expo Router apps, check native stack and sheet options before building a screen transition in JavaScript.
- Build custom gestures only for in-screen interactions or behaviors native controls cannot provide.

## Choose the animation path

- **State vs. continuous motion**: Use supported Reanimated transitions or layout animations for simple state changes. Use shared values, animated styles, and a gesture handler on the UI runtime for continuous drag and scroll.
- **Software keyboard**: Follow actual keyboard frame progress through a supported native controller instead of guessing a timing animation from a JS keyboard event.
- **UI runtime discipline**: Never drive gesture or scroll frames through React state or call the React Native runtime every frame. Cross runtimes only on commit, end, or a meaningful threshold. Read and write shared values in handlers, worklets, or effects, never during render.
- **Cheap properties**: Prefer transforms and opacity. Layout properties trigger sibling work per frame, so measure when layout animation is necessary. Crossfade static blur or shadow layers instead of animating blur or Android elevation. Avoid mount animations on virtualized list rows because recycled rows replay them.
- **Gestures**: Start from the element's current visible position, preserve release velocity in a settling spring, and combine travel with velocity to decide dismiss vs. snap-back. Keep horizontal gestures from stealing vertical list scroll, and handle cancellation and interruption cleanly.
- **Curves and springs**: Reuse working project tokens. Use springs for gesture handoffs and retargeting, and timing for velocity-free state changes. Avoid bounce that obscures a hard boundary.

## Press, haptics, and accessibility

- **Touch response**: Show feedback on press-in and commit on press-out. Expand small touch targets with `hitSlop` and allow slight finger drift with `pressRetentionOffset`.
- **Haptics**: Trigger haptics only on meaningful actions or detents, synchronized with the visual response; never per frame or as the sole feedback.
- **Reduced motion and font scaling**: Honor system reduced-motion by simplifying travel, parallax, and overshoot while keeping state feedback. Account for dynamic font scaling so heights measured at default text sizes do not clip larger text.

## Verify on a device

- Exercise fast and slow gestures, reversals, grabbing mid-settle, repeated presses, reduced motion, and keyboard-following UI against actual keyboard movement.
- Judge feel and frame stability in a release build on a real, preferably slower supported device; note when verification stopped at code, Expo Go, a dev build, or a simulator.
- If a worklet or gesture fails to run, check version-specific worklets configuration and the gesture-handler root.
