# Essential Kit Skills

A public collection of installable agent skills for planning, implementing, reviewing, and maintaining software. The pack works with the [skills](https://skills.sh) CLI and any agent that reads `SKILL.md` files.

## Install

Install the whole pack:

```bash
npx skills add Essential-kit/skills
```

Install selected skills:

```bash
npx skills add Essential-kit/skills --skill code-improve --skill tdd
```

List the pack without installing:

```bash
npx skills add Essential-kit/skills --list
```

Install globally:

```bash
npx skills add Essential-kit/skills --global
```

Add `--agent <name>` to target a specific agent. Without `--global`, the CLI installs into the current project.

## Skills

Every skill is independently installable: install one skill and it works, with no other skill in this pack required unless the skill is one of the **chain skills** below, whose whole job is to sequence others. A skill carries its own reference material in its own directory, so vocabulary, checklists, and templates arrive with the skill that uses them.

| Skill | What it does |
| --- | --- |
| `code-improve` | Four-axis review and improvement (standards, spec, simplification, optimization), invoking `simplify` and `optimize`. |
| `codebase-design` | Deep-module design vocabulary and interface improvement. |
| `diagnosing-bugs` | Diagnosis loop for hard bugs and performance regressions. |
| `domain-modeling` | Build glossaries and ADRs; sharpen the project's domain language. |
| `grill-with-docs` | Stress-test a plan while producing ADRs and glossary entries. |
| `grilling` | Relentless interview to sharpen a plan, decision, or idea. |
| `handoff` | Compact a conversation into a handoff document for another agent. |
| `implement` | Implement a piece of work from a spec or ticket set. |
| `implement-spec` | Implement a spec and tickets, and close the corresponding GitHub issues. |
| `improve-codebase-architecture` | Scan for deepening opportunities and present them as an HTML report. |
| `optimize` | Measure first, attribute bottlenecks, and macro-optimize performance and scaling issues before micro-optimizing. |
| `pr` | Author or revise a PR with scope checks, a summary, added/removed diff, evidence, and merge danger. |
| `research` | Research primary sources and capture the findings as a Markdown report. |
| `simplify` | Simplify a completed workpackage without changing its behavior; asks before significant removals. |
| `tdd` | Test-driven development with behavior-focused tests. |
| `to-spec` | Turn the current conversation into a spec published to GitHub Issues. |
| `to-tickets` | Break a spec into tracer-bullet GitHub tickets and dependencies. |
| `writing-for-agents` | Write skills, `AGENTS.md` files, and other agent-consumed documents. |

### Chain skills

Chain skills exist to sequence other skills rather than to do all the work themselves. They are still independent installs, but they need their partners present; each one names what it requires in a `## Requires` section and stops, naming the missing skill, rather than improvising a substitute.

| Chain skill | Requires | Install together |
| --- | --- | --- |
| `code-improve` | `simplify`, `optimize` | `npx skills add Essential-kit/skills --skill code-improve --skill simplify --skill optimize` |
| `grill-with-docs` | `grilling`, `domain-modeling` | `npx skills add Essential-kit/skills --skill grill-with-docs --skill grilling --skill domain-modeling` |
| `implement` | `tdd`, `code-improve` | `npx skills add Essential-kit/skills --skill implement --skill tdd --skill code-improve` |
| `implement-spec` | `tdd`, `code-improve` | `npx skills add Essential-kit/skills --skill implement-spec --skill tdd --skill code-improve` |
| `improve-codebase-architecture` | `grilling`, `domain-modeling` | `npx skills add Essential-kit/skills --skill improve-codebase-architecture --skill grilling --skill domain-modeling` |

## Highlights

- **No per-repo setup step.** Skills read `GLOSSARY.md`, `GLOSSARY-MAP.md`, and ADRs when they exist.
- **GitHub-native delivery.** `to-spec`, `to-tickets`, `implement`, and `implement-spec` use GitHub Issues and the canonical `ready-for-agent` label through the `gh` CLI.
- **Research-backed review & improvement.** `code-improve` runs Standards, Spec, Simplification, and Optimization reviewers in parallel, fixes Standards/Spec issues directly, and invokes `simplify` and `optimize`; `skills/code-improve/SCALING.md` is its scaling reference.

## Requirements

- Node.js 22.20 or later for the `skills` CLI.
- An authenticated `gh` CLI for the GitHub Issues workflows (`to-spec`, `to-tickets`, `implement`, `implement-spec`, and `code-improve` when it fetches an issue) and for `pr` submission.

## Repository layout

```text
skills/<name>/SKILL.md
skills/<name>/<reference>.md      # e.g. code-improve/SCALING.md, tdd/tests.md
skills.sh.json
```

Each skill directory is self-contained: its `SKILL.md` and every reference it points at live inside it, and no skill points into another skill's directory.

## Credits and license

This pack is derived from [Matt Pocock's skills](https://github.com/mattpocock/skills), used under the MIT License. The `code-improve` Simplification axis was inspired by [Meltiply's code-review skill](https://github.com/MeltiplyOrg/meltiply/blob/master/.agents/skills/code-review/SKILL.md), with original wording. Its Optimization axis and `SCALING.md` are original research with cited sources. The `pr` skill credits Dex Horthy's `show-me` and adapts Meltiply's `pr` workflow; see `skills/pr/CREDITS.md`.

See [LICENSE](LICENSE).
