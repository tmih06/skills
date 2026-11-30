# tmih06 Skills

A public collection of installable agent skills for planning, improving, researching, and shipping software. The pack works with the [skills](https://skills.sh) CLI and any agent that reads `SKILL.md` files.

## Install

Install the whole pack:

```bash
npx skills add tmih06/skills
```

Install selected skills:

```bash
npx skills add tmih06/skills --skill optimize --skill simplify
```

List the pack without installing:

```bash
npx skills add tmih06/skills --list
```

Install globally:

```bash
npx skills add tmih06/skills --global
```

Add `--agent <name>` to target a specific agent. Without `--global`, the CLI installs into the current project.

## Skills

Every skill is independently installable: install one skill and it works, with no other skill in this pack required. A skill carries its own reference material in its own directory, so checklists and templates arrive with the skill that uses them.

| Skill | What it does |
| --- | --- |
| `handoff` | Compact a conversation into a handoff document for another agent. |
| `optimize` | Measure first, attribute bottlenecks, and macro-optimize performance and scaling issues before micro-optimizing. |
| `pr` | Author, revise, and babysit a PR until all CI checks pass, with scope checks, summary visuals, evidence, and merge danger. |
| `research` | Research primary sources and capture the findings as a Markdown report. |
| `simplify` | Simplify a completed workpackage without changing its behavior; asks before significant removals. |
| `to-tickets` | Break a spec into tracer-bullet GitHub tickets and dependencies. |
| `writing-for-agents` | Write skills, `AGENTS.md` files, and other agent-consumed documents. |

## Highlights

- **No per-repo setup step.** Skills read `GLOSSARY.md`, `GLOSSARY-MAP.md`, and ADRs when they exist.
- **GitHub-native delivery.** `to-tickets` uses GitHub Issues and the canonical `ready-for-agent` label through the `gh` CLI, and `pr` manages pull requests via `gh`.
- **Research-backed optimization.** `optimize` pairs measurement-first workflow rules with `skills/optimize/SCALING.md`, a cited scaling and bottleneck reference.

## Requirements

- Node.js 22.20 or later for the `skills` CLI.
- An authenticated `gh` CLI for `to-tickets` (GitHub Issues) and `pr` submission.

## Repository layout

```text
skills/<name>/SKILL.md
skills/<name>/<reference>.md      # e.g. optimize/SCALING.md, writing-for-agents/SKILL-MECHANICS.md
skills.sh.json
```

Each skill directory is self-contained: its `SKILL.md` and every reference it points at live inside it, and no skill points into another skill's directory.

## Credits and license

This pack is derived from [Matt Pocock's skills](https://github.com/mattpocock/skills), used under the MIT License. `skills/optimize/SCALING.md` is original research with cited sources. The `pr` skill credits Dex Horthy's `show-me` and adapts Meltiply's `pr` workflow; see `skills/pr/CREDITS.md`.

See [LICENSE](LICENSE).
