# Animation vocabulary

Match a user's description to the closest term below: lead with the best match and a brief explanation, and offer alternatives when multiple interpretations fit. A naming question needs only an answer.

This is a vocabulary aid, not an exhaustive authority; explain approximations or check library docs when a term is missing. For implementation decisions, see [motion principles](principles.md).

## Entrances and exits

How elements appear and disappear.

- **Fade in / Fade out**: Element appears or disappears by changing opacity.
- **Slide in**: Element enters from off-screen (left, right, top, or bottom).
- **Scale in**: Element grows from smaller to full size as it appears, often paired with a fade.
- **Pop in**: Element appears with a slight overshoot, bouncing into place.
- **Reveal**: Content uncovers gradually, typically by animating a `clip-path` or mask.
- **Enter / Exit**: Animation played when an element mounts or unmounts.

## Sequencing and timing

Coordinating multiple elements or moments.

- **Keyframes**: Defined animation points (`0%`, `50%`, `100%`) whose gaps the browser fills.
- **Interpolation / Tween**: Generating continuous in-between frames from a start value to an end value.
- **Stagger**: Animating items one after another with a small delay between each to form a cascade.
- **Orchestration**: Timing multiple animations so they feel like one coordinated motion.
- **Delay**: Wait time before an animation starts.
- **Duration**: Total time an animation runs.
- **Fill mode**: Whether an element keeps its first or last frame's styles before starting or after ending (for example, `forwards`).
- **Stepped animation**: Animation divided into discrete steps, like a countdown timer.

## Movement and transforms

Changing an element's position, size, or angle.

- **Translate**: Move an element along the X or Y axis.
- **Scale**: Resize an element larger or smaller.
- **Rotate**: Spin an element around a point.
- **Skew**: Slant an element along the X or Y axis, shearing its rectangular shape.
- **3D tilt / Flip**: Rotate in 3D space (`rotateX` / `rotateY`) to add depth.
- **Perspective**: Strength of the 3D effect; lower values exaggerate depth, as if the viewer is closer.
- **Transform origin**: Anchor point a scale or rotation grows or spins from.
- **Origin-aware animation**: Element animates out of its trigger (such as a popover growing from its button instead of CSS's default center).

## Transitions between states

Connecting one state, view, or element to another.

- **Crossfade**: One element fades out as another fades in at the same spot.
- **Continuity transition**: Change that keeps users oriented by visually connecting before and after (for example, resizing the same rectangle).
- **Morph**: One shape smoothly transforms into another (for example, Dynamic Island).
- **Shared element transition**: Element travels and transforms from one position into another (such as a thumbnail expanding into a card).
- **Layout animation**: Element animates smoothly to its new size or position instead of snapping.
- **Accordion / Collapse**: Section smoothly expands or collapses its height to show or hide content.
- **Direction-aware transition**: Content slides one way going forward and the opposite way going back to convey navigation direction.

## Scroll

Motion tied to scrolling or navigating between views.

- **Scroll reveal**: Elements fade or slide into place upon entering the viewport.
- **Scroll-driven animation**: Animation whose progress maps directly to scroll position.
- **Parallax**: Background and foreground move at different speeds while scrolling to create depth.
- **Page transition**: Animation played when navigating between pages or routes.
- **View transition**: Browser morphs between two states or pages while connecting shared elements.

## Feedback and interaction

Responding to user actions.

- **Hover effect**: Visual change when the cursor moves over an element.
- **Press / Tap feedback**: Subtle scale-down on press so a control feels physical.
- **Hold to confirm**: Progress effect that fills while the user holds a button.
- **Drag**: Moving an element by grabbing it, often with release momentum.
- **Drag to reorder**: Dragging list items to rearrange them while siblings shift to make room.
- **Swipe to dismiss**: Dragging an element (such as a drawer or toast) off-screen to close it.
- **Rubber-banding**: Resistance and snap-back when dragging past a boundary (the iOS overscroll feel).
- **Shake / Wiggle**: Quick side-to-side jitter signaling an error or rejected input.
- **Ripple**: Circle expanding from the tap point to confirm a press.

## Easing

How speed changes across an animation.

- **Easing**: Rate at which an animation accelerates or decelerates.
- **Ease-out**: Starts fast, ends slow; default for most UI and user-triggered motion.
- **Ease-in**: Starts slow, ends fast; usually avoided because it feels sluggish.
- **Ease-in-out**: Slow, fast, slow; fits elements already on screen moving from A to B.
- **Linear**: Constant speed; avoid for UI transitions, reserve for spinners or marquees.
- **Cubic-bezier**: Custom easing curve defined for precise timing control.
- **Asymmetric easing**: Curve that accelerates and decelerates at different rates, feeling livelier than symmetric curves.

## Spring animations

Physics-based motion as an alternative to fixed-duration easing.

- **Spring**: Motion driven by physics (tension, mass, damping) rather than a fixed duration.
- **Stiffness / Tension**: Pull strength toward the target; higher feels snappier.
- **Damping**: How quickly a spring settles; lower damping increases bounce and oscillation.
- **Mass**: Perceived weight of the element; higher mass feels slower and heavier.
- **Bounce**: Spring overshoot and settle that adds playfulness.
- **Perceptual duration**: How long a spring feels finished despite ongoing micro-settling.
- **Momentum**: Motion carrying velocity, especially after a drag or interruption.
- **Velocity**: Speed and direction of motion; carried into the next spring on interruption so flicked elements keep their speed.
- **Interruptible animation**: Animation that redirects smoothly mid-flight instead of finishing first.

## Looping and ambient motion

Animations that run continuously on their own.

- **Marquee**: Text or content scrolling continuously in a loop.
- **Loop**: Animation repeating a fixed number of times or infinitely.
- **Alternate (yoyo)**: Loop playing forward then backward each iteration instead of jumping to the start.
- **Orbit**: Element circling another along a continuous path.
- **Pulse**: Gentle repeating scale or opacity change to draw attention.
- **Float**: Gentle, continuous up-and-down drift making a static element feel weightless.
- **Idle animation**: Subtle motion running while an element waits for interaction.

## Polish and effects

Small visual touches that elevate motion.

- **Blur**: Blur filter used to soften an element or hide minor imperfections.
- **Clip-path**: Clipping an element to a shape for reveals, masks, and before/after sliders.
- **Mask**: Hiding or revealing parts of an element with a shape or gradient (like `clip-path`, but with soft, fadeable edges).
- **Before / after slider**: Draggable divider wiping between two overlaid images to compare them.
- **Line drawing**: SVG path drawing itself in like an invisible pen tracing it.
- **Text morph**: Text animating character by character on change to highlight the new value.
- **Skeleton / Shimmer**: Placeholder with a moving sheen shown while content loads.
- **Number ticker**: Digits rolling or counting up to a value.
- **Tabular numbers**: Fixed-width digits preventing layout jitter in tickers, timers, and counters.
- **Typewriter**: Text appearing one character at a time as if being typed.

## Performance

What keeps motion smooth instead of stuttering.

- **Frame rate (FPS)**: Frames drawn per second (60fps baseline; 120fps on newer displays).
- **Jank**: Visible stutter when dropped frames prevent smooth playback.
- **Dropped frame**: Frame that missed its draw deadline, causing a visible hitch.
- **Compositing**: Moving or fading an element on its own GPU layer without redoing layout or paint.
- **will-change**: CSS hint letting the browser promote an animating element to its own layer ahead of time.
- **Layout thrashing**: Animating layout properties (`width`, `height`, `top`, `left`) that force layout recalculation every frame, causing jank.

## Principles to know

Core concepts guiding when and how to animate.

- **Purposeful animation**: Motion serves a function (orient, give feedback, show relationships) rather than purely decorating.
- **Anticipation**: Small wind-up in the opposite direction before a move to telegraph what comes next.
- **Follow-through**: Secondary parts keep moving and settle slightly after the main motion stops, adding weight.
- **Squash & stretch**: Deforming a moving element to convey weight, speed, and flexibility.
- **Perceived performance**: Well-timed motion makes an interface feel faster even when actual latency is unchanged.
- **Frequency of use**: The more often users trigger an animation, the shorter and subtler it should be.
- **Spatial consistency**: Preserving an element's identity and position across states so users never lose track of where things went.
- **Hardware acceleration**: Animating `transform` and `opacity` so the GPU keeps motion smooth.
- **Reduced motion**: Respecting `prefers-reduced-motion` by toning down or removing motion.
