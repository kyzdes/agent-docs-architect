# agent-docs-architect

A Claude Code skill that decomposes a large or complex codebase into **layered, agent-readable documentation** — a top-level architecture map, per-domain deep docs, and distributed `CLAUDE.md` files — and sets up a CI gate so the docs don't rot.

Designed for the case where the project is too big for any single agent context, agents waste tokens loading the wrong files, or you've considered RAG/LightRAG but want something simpler that actually works on code.

> This is **not** a replacement for vector RAG, project READMEs, or human-onboarding docs. The target reader is an LLM agent. The output is opinionated, terse, and structurally predictable.

## What it generates

```
your-project/
├── CLAUDE.md                          # patched: navigation stanza + escape hatch
├── agent-docs/
│   ├── MAP.md                         # ~100 lines: domain table + nav rules
│   ├── cross-cutting.md               # auth, deploy, request flow, AI usage
│   ├── domains/
│   │   ├── auth.md                    # 80–200 lines: entry points, files, conventions, gotchas, neighbors
│   │   ├── api-server.md
│   │   └── ... (one per domain)
│   └── _meta/
│       ├── conventions.md             # project-wide rules
│       ├── last-verified.json         # per-domain {date, sha}
│       └── domain-paths.json          # domain → root path mapping
├── backend/<area>/CLAUDE.md           # ~20-line per-folder local rules + pointer
├── scripts/check_agent_docs_freshness.py
└── .github/workflows/agent-docs-gate.yml
```

Each domain doc has a fixed structure: **When to read me**, **Responsibility** (with the boundary stated explicitly), **Entry points** table, **Architecture** bullets, **Files of interest** table, **Conventions**, **Gotchas**, **How to extend**, **Neighbors** (depends on / depended on by), **Tests**, **Notes** (handwritten, preserved across updates).

## The "won't drift" guarantee

Instructions and reminders alone catch ~50–90% of misses. The skill installs three stacked layers — defense in depth — to push that toward ≥99%:

| Layer | Mechanism | Coverage |
|-------|-----------|----------|
| **A: Instructions** | Root + per-folder `CLAUDE.md` rules | ~50–70% |
| **B: Stop-hook reminder** | `PostToolUse` records touched paths → `Stop` hook prints "domains touched, run /update X" | +20% |
| **C: CI/pre-commit gate** | `scripts/check_agent_docs_freshness.py` fails commit/merge if domain code changed without matching doc update | +10–15% |

Policy **C** is the default. Escape hatch for trivial changes: `[skip-agent-docs]` or `[skip-agent-docs: domain1,domain2]` in any commit message in the change set.

## Modes

The skill is invoked via Claude Code's skill system. Supported modes:

- **`init`** (default first run) — full discover → decompose → document → sustain → verify flow.
- **`update <domain>`** — refresh one or more domain docs after code changes. Preserves handwritten `## Notes` and user-added gotchas.
- **`audit`** — staleness report. Compares `_meta/last-verified.json` against `git log` per domain root. No writes.
- **`add-domain <name> <path>`** — register a new major area without re-doing the rest.
- **`sustain-only`** — project already has good docs; just install the maintenance layer (CI gate + reminders).

## Subagent orchestration

Phase 3 (writing the actual docs) is the parallelizable bottleneck. For projects with **≥ 5 domains**, the skill dispatches one writer subagent per domain in a single turn. Each subagent gets a self-contained master prompt (from `references/subagent-orchestration.md`) and writes one doc independently.

After subagents finish, the lead Claude runs `scripts/lint_docs.py` for the deterministic structural checks (required headers, banned marketing phrases, bidirectional `Neighbors`, canonical table columns, `MAP.md` ↔ `domains/` consistency) and resolves any flagged issues before writing `MAP.md`, `cross-cutting.md`, and the `_meta/` files.

Wall-clock for an 18-domain project: ~5–15 minutes instead of ~60–120 minutes serial.

## Install (Claude Code)

Via the [kyzdes/claude-skills](https://github.com/kyzdes/claude-skills) marketplace:

```
/plugin marketplace add kyzdes/claude-skills
/plugin install agent-docs-architect@claude-skills
```

Or, if you don't want the rest of the marketplace, add this single plugin directly:

```
/plugin marketplace add kyzdes/agent-docs-architect
/plugin install agent-docs-architect
```

Claude Code reloads skills on next session start. Invoke with `/agent-docs-architect` or by asking Claude to decompose your project.

## Use

Open Claude Code in your project root, then:

```
/agent-docs-architect
```

Or describe the problem in plain language — the skill triggers on phrases like:

- "this project is too big for the agent's context"
- "agents waste tokens loading the wrong files"
- "decompose this project for AI"
- "разложить проект для агентов" / "агенты теряются в коде"
- considering RAG / LightRAG for source-code documentation

The skill walks five phases: **Discover** (survey the repo), **Decompose** (propose domain list, you confirm), **Document** (generate docs, parallel subagents for ≥5 domains), **Sustain** (install CI gate + instructions), **Verify** (trace two real questions through the docs).

## How it differs from `context-map`

[`context-map`](https://github.com/anthropics/skills) is project **memory** — decisions, known issues, gotchas-as-history. `agent-docs-architect` is architectural **navigation** — domain decomposition, entry points, file maps.

Both are complementary. The skill detects an existing `context-map-*/` folder and cross-references it from `MAP.md`; it does not overwrite anything.

| Agent question | Goes to |
|---|---|
| "Where do I add a new API route?" | `agent-docs/MAP.md` → `domains/api.md` |
| "Why is this implemented this way?" | `context-map-*/decisions.md` |
| "How does auth work end-to-end?" | `agent-docs/cross-cutting.md` |
| "Is this bug known?" | `context-map-*/known-issues.md` |

## Layout

```
agent-docs-architect/
├── .claude-plugin/plugin.json
├── README.md
├── LICENSE
└── skills/
    └── agent-docs-architect/
        ├── SKILL.md                              # entry point (328 lines)
        ├── references/
        │   ├── map-template.md
        │   ├── domain-doc-template.md
        │   ├── cross-cutting-template.md
        │   ├── distributed-claude-md-template.md
        │   ├── root-claude-md-stanza.md
        │   ├── maintenance-rules.md              # update / audit / add-domain mechanics
        │   ├── hooks-setup.md                    # Policy B (Stop-hook reminder)
        │   ├── ci-gate-setup.md                  # Policy C (CI + pre-commit, default)
        │   └── subagent-orchestration.md         # master prompts + tech-lead checklist
        └── scripts/
            ├── check_agent_docs_freshness.py     # CI/pre-commit gate (zero deps)
            └── lint_docs.py                      # tech-lead linter (zero deps)
```

## Failure modes the skill explicitly avoids

- **Over-decomposition**: 40 domains for a 10k-line project. Docs <30 lines get merged.
- **Under-decomposition**: 2 domains for a 200k-line monorepo. Docs >200 lines get split.
- **Marketing language**: "robust", "elegant", "seamlessly", "production-grade" — the linter flags these.
- **Silent edits to `CLAUDE.md` / `settings.json` / `.gitignore`**: every write goes through a visible diff and explicit user approval.
- **Replacing `context-map`**: detected automatically; the skill builds alongside, not on top of.
- **Pretending to do RAG**: if the user asks for vector retrieval and layered docs genuinely don't fit, the skill says so instead of faking it.

## Contributing

Bugs, edge cases, and template improvements welcome. The skill is opinionated by design — proposals for *less* structure are easier than proposals for *more*.

The skill is internally evaluated via `evals/evals.json` (3 test cases: init on a complex project, full init on a small project, audit of a stale project). Run with the `skill-creator` skill's eval pipeline if you want to compare a change against the baseline.

## License

MIT. See [LICENSE](LICENSE).

## Acknowledgements

Inspired by the layered-docs pattern from the [`context-map`](https://github.com/anthropics/skills) skill and the parallel-subagent dispatch pattern from the [`superpowers`](https://github.com/anthropics/skills) skills. Built and tested against a multi-tenant browser OS codebase (ManAurum) where 18 domains × ~80 services × 84 routes × 36 frontend apps don't fit in any single agent context.
