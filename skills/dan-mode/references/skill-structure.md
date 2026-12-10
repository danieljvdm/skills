# Writing this stack

An instruction earns its place by changing a decision or preventing a recurring mistake. State what to do directly; keep a negative rule only when agents actually keep hitting that trap.

## Structure and disclosure

- **Single owner per rule:** give each shared topic one home and link to it instead of restating it across sibling skills.
- **Short workflows stay in one file:** split out a reference only when it is substantial and conditional. Avoid 8-line forwarding files or mandatory reference trees.
- **Keep gates visible in the entrypoint:** authorization boundaries, stopping conditions, and invocation policy belong in `SKILL.md`, never hidden behind a link.
- **Encode mechanical rules in tooling:** prefer a type, schema, lint rule, or shared check over repeated prose warnings. Keep skills for judgment automation cannot express.

## Expressive style

- **Show, do not hedge:** prefer a 1-line falsifiable test, a `Done when` gate, or a short Before/After contrast over a 100-word paragraph of caveats.
- **Clean Markdown:** write normal paragraphs without manual line wrapping. Use `#` / `##` headings and bold lead-ins instead of `###` sprawl. Avoid `---` horizontal rules in bodies, `>` blockquotes, emoji bullets, and em dashes.
- **Separate provenance from runtime instructions:** record upstream adaptations in `NOTICE` and `docs/principles.md`, not as defensive disclaimers inside `SKILL.md`.
- **No ceremony:** never require agents to recite principle names, write process memos for small tasks, or invent tooling on demand.
