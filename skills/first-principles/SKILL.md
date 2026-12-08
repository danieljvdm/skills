---
name: first-principles
description: Break through an apparent tool, API, or library limit from first principles, or run a cheap empirical spike to settle a design decision instead of guessing or settling for a workaround.
---

# First principles

A "can't" is a hypothesis, not a fact. Before accepting an apparent limitation or guessing on an empirical decision, find the layer where the constraint actually lives, test it with the lightest probe that settles the question, and decide from evidence whether to work within it, go under it, or rebuild that layer.

Reference case (Hex, Oct 2026): "Parakeet has no custom vocabulary" looked final. Reading NVIDIA's phrase-boosting paper and `transcribe.cpp`'s decoder showed greedy decode ends in a plain argmax on the host, so a gated logit boost for user terms took a few hundred lines with no retraining.

## 1. State the claim or decision

Write one line: what we want, what blocks it (or which decision is unresolved), and who claimed the limit (docs, an error, folklore, or an assumption). Read existing evidence first; if it settles the question, stop and proceed.

**Done when** the blocker or question is a concrete claim someone can check.

## 2. Inspect primary sources and the mechanism

Investigate in parallel where helpful (see [orchestrate](../orchestrate/SKILL.md) for independent research workers):

- **Primary sources:** actual source code, papers (recent and old), specs, and release notes.
- **Prior art:** how other projects solved it and what users ask for in issues.
- **The mechanism:** trace the data path to the exact line where the limit is enforced.

**Done when** you can point to the `file:line`, paper section, or spec clause where the limit lives, or show it does not exist.

## 3. Find the seam

Ask in order:

1. Is the limit real, or only in the wrapper or API surface we use?
2. Is there a lower layer we control (decoder loop, raw buffers, protocol, build step) where the goal becomes easy?
3. Would a small purpose-built implementation beat the general one? Name what ours does differently and the size of a first version.

**Done when** you have 2 to 3 candidate approaches, including at least one that goes under or replaces the blocking layer.

## 4. Spike with a measurable gate

Start with the smallest spike or experiment that proves or kills the riskiest assumption. Prefer the repository's existing app, test, or benchmark harness; a small scratch script is fine when no path exists. Keep scratch work out of shipped code, and do not build config, abstractions, or a framework for the experiment itself.

Name the **measurable gate** (test, eval, or benchmark) that decides go/no-go. Stop as soon as the observation settles the decision. For performance acceptance, follow [measure-performance](../measure-performance/SKILL.md). When the same probe recurs, promote it into shared tooling via [feedback-loops](../feedback-loops/SKILL.md).

**Done when** the gate, spike, and evidence behind the recommendation are explicit.

## 5. Recommend or execute

State the limitation, where it actually lives, the recommended approach with its supporting evidence, and the gate. Build the spike when the change is in your lane; bring outward, irreversible, or costly calls to the user first (one decision at a time via [decisions](../decisions/SKILL.md)).

Attribution is in [NOTICE](NOTICE).
