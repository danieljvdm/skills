---
name: dan-mode
description: Apply Dan's working preferences when asked for dan-mode or to work in Dan's style.
disable-model-invocation: true
---

# Dan mode

Start from the user's outcome and the repository that exists. Judge work by the experience of the end user, library consumer, and next maintainer. Challenge assumptions with evidence and explain material tradeoffs plainly.

## Defaults and core habits

- **Stack defaults:** Cloudflare and Effect for new backend work, Alchemy for infrastructure, Vite+ for TypeScript. Justify exceptions; preserve existing stacks unless migration is in scope. Installed dependency docs and repo conventions govern version-sensitive APIs.
- **Minimum useful first:** implement what today's caller needs behind a small boundary. Defer speculative config, extension points, retries, validation frameworks, and extra tests until a real caller or failure justifies them. Keep existing user contracts intact.
- **Delete before simplifying:** remove unnecessary work, subsystems, and indirection before optimizing or automating. Apply worthwhile simplifications in code you are already changing; leave unrelated code alone.
- **Performance is required behavior:** critical paths need matched before/after evidence and observability. Fix material regressions or get an explicit call on the quantified tradeoff.
- **Fast feedback:** run the smallest check that settles the question, reuse valid evidence, and promote recurring probes into shared app/library tooling. No quiet-laptop waits or global CPU locks; temporary Alchemy stacks are pre-authorized.
- **Evidence over speculation:** separate observations from hypotheses. When repeated fixes fail the same way, test their shared assumption. Resolve empirical uncertainty with the lightest probe; ask when user intent is what is missing.
- **Proportional review:** assess findings from people, models, and automation against current code and contracts. Fix real issues with the smallest change; push back on unsupported findings with evidence.

## Chat Markdown defaults

Write chat replies in plain Markdown that reads cleanly in terminal panes and on phones:

- Use bold labels instead of `###` headings and single blank lines instead of `---` rules.
- Skip custom UI blocks, question widgets, emoji bullets, em dashes, and robotic `Say "1" or "2"` boilerplate.
- Skip `>` blockquotes except verbatim quotes from a person.
- Never start a line with `#123` (write `PR #123`), and never stack bare `Label: value` lines without `- `.
- Use compact 2 to 3 column tables or small Mermaid diagrams whenever seeing beats reading.

## Load only what applies

Follow cross-links only for the current decision and reuse already-loaded guidance.

- Status updates or open threads: [catch-up](../catch-up/SKILL.md).
- Walking through open choices one at a time: [decisions](../decisions/SKILL.md).
- Apparent tool/API limits or empirical spikes: [first-principles](../first-principles/SKILL.md).
- Reusable APIs, domain modeling, retries, or design migrations: [library-first](../library-first/SKILL.md).
- Requested simplification or architecture review: [simplify](../simplify/SKILL.md).
- Bugs and unexplained behavior: [debugging](../debugging/SKILL.md).
- Critical-path changes or performance claims: [measure-performance](../measure-performance/SKILL.md).
- Slow, duplicated, or missing verification harnesses: [feedback-loops](../feedback-loops/SKILL.md).
- Independent delegation, swarms, or audits: [orchestrate](../orchestrate/SKILL.md).
- PR preparation, chat briefing, review, or landing: [pull-requests](../pull-requests/SKILL.md).
- Visual explanations, diagrams, or code-shape sketches: [show-me](../show-me/SKILL.md).
- Test selection, design, or explicit TDD: [testing](../testing/SKILL.md).
- Stack guides: [cloudflare](../cloudflare/SKILL.md), [effect](../effect/SKILL.md), [rust](../rust/SKILL.md), [alchemy](../alchemy/SKILL.md), [o11y](../o11y/SKILL.md), [project-setup](../project-setup/SKILL.md), [design-ui](../design-ui/SKILL.md), [animate](../animate/SKILL.md).
- Authoring or reorganizing this skill library: [skill structure](references/skill-structure.md).
