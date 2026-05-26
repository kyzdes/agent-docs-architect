# agent-docs-architect — DEPRECATED

> **This skill has been merged into [`context-map`](https://github.com/kyzdes/context-map-skill) (v0.3).**
> One skill now owns both documentation layers. This repo is archived.

## Use `context-map` instead

```
/plugin marketplace add kyzdes/claude-skills
/plugin install context-map@claude-skills
```

`context-map` produces and maintains:

- **Navigation** (committed) — `agent-docs/`: a `MAP.md` router + per-domain deep
  docs + `_meta/`, kept fresh by a CI gate. This is what `agent-docs-architect`
  used to produce.
- **Memory** (gitignored) — `context-map-<slug>/`: decisions, known issues,
  gotchas, tasks.

## Mode mapping

| Old (`agent-docs-architect`) | New (`context-map`) |
|------------------------------|---------------------|
| `init` | `generate` (or `decompose` then `generate --layer nav`) |
| `update <domain>` | `update <domain>` |
| `audit` | `audit --layer nav` |
| `add-domain` | `add-domain` |
| `sustain-only` | `sustain` |

Projects that already have both `agent-docs/` and `context-map-<slug>/` can be
linked with the new `reconcile` mode.
