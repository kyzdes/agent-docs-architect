# Template: root `CLAUDE.md` stanza

Append (don't replace) this stanza to the project's root `CLAUDE.md`. If no `CLAUDE.md` exists, create one with this as the body.

Always show the diff before writing. The user may have a custom layout — adapt placement but preserve content.

## Stanza

```markdown
## Agent navigation (agent-docs/)

This project has layered docs in `agent-docs/`, designed to be read by AI agents (not humans).

**Read this BEFORE editing**:
1. Open `agent-docs/MAP.md` first — it tells you which domain owns what.
2. Open the relevant `agent-docs/domains/<name>.md` for the area you're touching.
3. If the task spans domains, also read `agent-docs/cross-cutting.md`.
4. Only then open the code.

**After editing**:
- If you changed entry points, public API, architecture, or domain boundaries — update the affected `agent-docs/domains/<name>.md` in the same PR.
- To regenerate a doc: invoke the `agent-docs-architect` skill with `update <name>`.
- To check staleness: invoke `agent-docs-architect` with `audit`.

The `agent-docs/` folder is project memory for navigation. If it conflicts with the actual code, the **code wins** — fix the doc, don't break the code.
```

## Placement guidance

- If root `CLAUDE.md` already has a "Project rules" / "Workflow" section, place this stanza **before** them. Agents read top-down; navigation rules should come first.
- If root `CLAUDE.md` already has a "Project Context Map" stanza (from the `context-map` skill), place this stanza right after it — they're complementary.
- If root `CLAUDE.md` is empty or doesn't exist, this stanza is the whole file's first content.

## What not to include

- Don't duplicate domain-specific content here. The whole point of the layered design is that domain docs hold their own content.
- Don't list domains here. The MAP.md is the source of truth for the domain list; mirroring it in CLAUDE.md guarantees drift.
- Don't include conventions here. Those live in `agent-docs/_meta/conventions.md` and the distributed `CLAUDE.md` files (if enabled).
