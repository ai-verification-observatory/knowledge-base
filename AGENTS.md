# AGENTS.md

Rules for coding agents and humans who read or write this knowledge base. `CLAUDE.md` imports this file.

## Reading

1. Read [`index.md`](index.md) first. It maps tracks by area, high-priority problems, claims and recent findings.
2. Before you start work on a track, read its file in `tracks/`, and every problem and finding that names it: `grep -l "^track: <slug>" problems/*.md findings/*.md`.
3. Treat a finding's `status` as its weight. `reported` means one team saw it once. `reproduced` means someone else got the same result. `retracted` means do not build on it.

## Writing

1. **Copy a template** from `templates/`. Keep its frontmatter keys and section headings.
2. **One fact per file.** Two results are two findings, even from the same run.
3. **File names are IDs.** Lowercase, hyphens, no spaces. Findings are named `YYYY-MM-DD-<slug>.md`. Never rename a file once merged: other notes and repositories link to it.
4. **Link with relative Markdown links**, such as `[memory exhaustion](../tracks/memory-exhaustion.md)`. They render on GitHub and resolve for agents. No wiki links.
5. **Frontmatter values are plain.** One `key: value` per line. Lists are `[a, b]`. No nesting, no multi-line values. `scripts/check.py` parses nothing else.
6. **Update [`index.md`](index.md)** in the same pull request when you add a track, project, finding or high-priority problem. Link a new problem from its track's Open questions section.
7. **Close the loop.** A finding that answers part of a problem names it in `problems:`; the same pull request sets the problem's `status` to `partial` or `solved` and links the finding.
8. **Retract, do not delete.** A finding that turns out wrong gets `status: retracted` and a line saying why. The record of the mistake is useful.
9. **Run `python3 scripts/check.py`** before you push. CI runs the same check.

## Note types

A note's type is its folder. Required frontmatter keys below; `scripts/check.py` enforces them.

| Type | Keys | Allowed values |
|---|---|---|
| `track` | `title`, `question`, `status`, `area`, `maturity`; optional `related`, `tags` | status: `open`, `paused`, `closed`; area: `quantify`, `collect`, `analyse`, `defend`, `protocols`, `strategy`, `methods`; maturity: `deployable`, `engineering`, `research`, `speculative` |
| `project` | `title`, `track`, `repo`, `maintainers`, `status`, `started` | status: `scaffold`, `active`, `paused`, `done`, `archived` |
| `finding` | `title`, `track`, `project`, `result`, `strength`, `status`, `evidence`, `date`, `authors` | result: `positive`, `negative`, `inconclusive`; strength: `cryptographic`, `hardware-attested`, `sampled`, `timed`, `measured`, `argued`; status: `reported`, `reproduced`, `retracted` |
| `problem` | `title`, `question`, `track`, `kind`, `status`, `priority`; optional `sources` | kind: `math`, `hardware-model`, `hardware`, `engineering`, `empirical`, `policy`; status: `open`, `partial`, `solved`; priority: `high`, `medium`, `low` |
| `claim` | `title`, `category`, `polarity`, `tracks` | category: `compute`, `training`, `evaluation`, `inference`, `control`, `governance`; polarity: `positive`, `negative` |
| `source` | `title`, `url`, `kind`, `tracks` | kind: `paper`, `post`, `code`, `talk`, `dataset` |

`track` and `project` values name a file in `tracks/` or `projects/`, without `.md`. Every item in `tracks`, `related`, `sources` and `problems` lists names a file in that folder. A finding may add `problems: [...]`. `url: unpublished` marks a source with no public link.

What the values mean:

- **area** follows the agenda: `quantify` how much compute exists, `collect` evidence of its use, `analyse` that evidence confidentially, `defend` against physical circumvention, combine them into `protocols`, `strategy` beyond technical R&D, and `methods` for how we do the research.
- **maturity** is the readiness of the best known approach in the high-stakes setting: `deployable` within months, `engineering` known how to build, `research` open questions remain, `speculative` no demonstrated route.
- **kind** says what would solve a problem: `math` needs no hardware assumption, `hardware-model` is mathematical once a hardware cost model is fixed, `hardware` needs hardware work or measurement, `engineering` needs building, `empirical` needs experiments, `policy` needs institutional work.
- **priority** is how directly the problem blocks a protocol the sources rank highly. Argue it in the problem's Why it matters section.
- **polarity**: positive claims show compute did a declared thing; negative claims show it did not do something, which needs all compute accounted for.
- **tags** are topic slugs used in community discussion channels, so a track can be found from them.

## Language

The same rules as the rest of the organisation.

- A finding states what was shown, under which assumption, and what a dishonest party can still do. Say bound, attested, sampled or timed. Never "secure" or "proves" without saying what and under which assumption.
- Numbers carry units, conditions and spread: hardware, versions, sample size. No single best run.
- Simulated or emulated results say so in the title.
- No secrets, hostnames, IP addresses, usernames or serial numbers. No personal data beyond GitHub handles.
- Plain, dense, active voice, short sentences.

## Layout

| Path | What |
|---|---|
| `index.md` | entry point: tracks by area, high-priority problems, claims, recent findings |
| `tracks/` | research questions |
| `problems/` | open problems, one per file, each under one track |
| `claims/` | claims an agreement might ask to verify, linked to the tracks that give evidence |
| `projects/` | repositories and experiments |
| `findings/` | results, one per file |
| `sources/` | external references |
| `workflows/` | how the organisation works |
| `templates/` | one per note type |
| `scripts/check.py` | frontmatter and link check, standard library only |
