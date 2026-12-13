# Registry — published upstream, not necessarily here

[← back to the atlas](../README.md)

The atlas scans this machine, so a skill that was looked at and passed over leaves no row
anywhere. This is that shelf: **331 skills across 9 tracked repos**,
**308 of them not on this disk**. Nothing here is loaded or loadable until it
is copied in.

Generated **2026-09-07** from a shallow clone of each repo at the commit recorded on its page.

| Repo | Skills | Installed | Stars | License | Last push | Note |
|---|---:|---:|---:|---|---|---|
| [MengTo/Skills](mengto-skills.md) | 132 | 0 | 5,846 | MIT | 2026-08-28 | evaluated, not installed — mostly game dev and video, out of scope |
| [Owl-Listener/designer-skills](owl-listener-designer-skills.md) | 111 | 0 | 2,557 | MIT | 2026-09-05 | evaluated, not installed — encyclopedic, restates known theory |
| [duncan-buildroom/freeskills](duncan-buildroom-freeskills.md) | 55 | 0 | 92 | — | 2026-10-14 | tracked for fable-goal, not installed — goal-prompt writer, overlaps prompt-optimizer |
| [emilkowalski/skills](emilkowalski-skills.md) | 12 | 12 | 35,960 | MIT | 2026-08-21 | installed 2026-09-07 — animation craft |
| [jakubkrehel/skills](jakubkrehel-skills.md) | 11 | 11 | 5,938 | MIT | 2026-08-29 | installed 2026-09-07 — interface review |
| [ConardLi/garden-skills](conardli-garden-skills.md) | 5 | 0 | 12,227 | MIT | 2026-07-12 | evaluated, not installed — overlaps the existing design pile |
| [codeswithroh/tastemaker](codeswithroh-tastemaker.md) | 2 | 0 | 334 | MIT | 2026-09-01 | evaluated, not installed — duplicates design-dna |
| [cloudflare/security-audit-skill](cloudflare-security-audit-skill.md) | 2 | 0 | 86,417 | MIT | 2026-12-09 | installed 2026-12-13 — multi-agent security audit, manual-only (/security-audit) |
| [elayadesign/ai-design-skills](elayadesign-ai-design-skills.md) | 1 | 0 | 1,985 | MIT | 2026-07-29 | evaluated, not installed — overlaps landing-page-copywriter |

## How a row is matched to this disk

By SKILL.md content hash, the same digest the filesystem scan uses — never by name alone.
4 upstream skills carry a name that something unrelated already occupies here;
they show as ⚠️ rather than as installed, because a name match is not the same skill.

## Why the rest are not installed

The decision, with the evidence behind each grade, is in [../SOURCES.md](../SOURCES.md).
The short version: a skill earns a slot by encoding a decision the model would not reach on
its own. Installing all 308 would add roughly **25,526 tokens
to every request**, permanently, before one of them fired.

## Searching the shelf

```bash
grep -i "<what you need>" data/remote-skills.csv
```

Columns: repo, skill, group, path, status, trigger, bytes, description tokens, description.

## Regenerating

```bash
npm run refresh:remote
```

Repos are listed in [`tools/sources.json`](../tools/sources.json). Add one there and re-run;
each is shallow-cloned to a temp directory, read, and deleted.
