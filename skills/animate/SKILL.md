---
name: animate
description: Implement, review, or improve UI motion for web and Expo/React Native, and identify animation terminology.
license: MIT
metadata:
  source: "https://github.com/danieljvdm/dev-kit/tree/2bda762e1573fbfdaf5c5aa6c06abe952d812a0b/skills/animate"
  source_commit: "2bda762e1573fbfdaf5c5aa6c06abe952d812a0b"
  source_skill: "animate"
---

# Animate

Match the requested scope: implement requested changes, and keep reviews or opportunity searches read-only unless implementation is also requested. Broader audits and written plans are optional, not prerequisites to fixing one interaction.

## Reference routing

- **Expo or React Native**: Read [animate Expo](references/animate-expo.md) for native motion tools, gestures, accessibility, and device verification.
- **Websites and PWAs** (read only what applies):
  - Naming a described effect: [animation vocabulary](references/glossary.md).
  - Adding or fixing motion: [implementation](references/implementation.md).
  - Reviewing a diff or auditing existing motion: [review](references/review.md).
  - Finding high-value motion opportunities: [opportunities](references/opportunities.md).
  - Easing, timing, rendering cost, or accessibility: [motion principles](references/principles.md).
  - Gesture tracking, velocity, springs, or interruption: [gestures](references/gestures.md).
  - Mobile web or PWA press feedback, sheets, or carousels (not Expo apps): [mobile native](references/mobile-native.md).

## Working rules

- Reuse existing motion tokens and libraries. Judge motion by purpose, response, accessibility, and observed behavior: named curves, durations, and patterns are starting points, never overrides for deliberate product choices or evidence from the running UI.
- Verify changed motion in the running UI when possible, record any visual or device behavior left unchecked, and keep useful review evidence.

Dev Kit combines the upstream motion workflows and vocabulary here. Attribution and fork details are in [NOTICE](NOTICE); terms are in [LICENSE](LICENSE).
