# Registry — published upstream, not necessarily here

[← back to the atlas](../README.md)

The atlas scans this machine, so a skill that was looked at and passed over leaves no row
anywhere. This is that shelf: **548 skills across 11 tracked repos**,
**547 of them not on this disk**. Nothing here is loaded or loadable until it
is copied in.

Generated **2026-12-14** from a shallow clone of each repo at the commit recorded on its page.

| Repo | Skills | Installed | Stars | License | Last push | Note |
|---|---:|---:|---:|---|---|---|
| [MengTo/Skills](mengto-skills.md) | 301 | 1 | 10,434 | MIT | 2026-12-13 | evaluated, not installed — mostly game dev and video, out of scope |
| [Owl-Listener/designer-skills](owl-listener-designer-skills.md) | 111 | 0 | 3,699 | MIT | 2026-11-30 | evaluated, not installed — encyclopedic, restates known theory |
| [duncan-buildroom/freeskills](duncan-buildroom-freeskills.md) | 55 | 0 | 110 | — | 2026-10-14 | tracked for fable-goal, not installed — goal-prompt writer, overlaps prompt-optimizer |
| [addyosmani/agent-skills](addyosmani-agent-skills.md) | 26 | 0 | 124,690 | MIT | 2026-12-03 | installed 2026-09-19 — full-SDLC pack, 25 skills, all auto-invocable |
| [emilkowalski/skills](emilkowalski-skills.md) | 22 | 0 | 65,286 | MIT | 2026-12-13 | installed 2026-09-07 — animation craft |
| [jakubkrehel/skills](jakubkrehel-skills.md) | 17 | 0 | 14,117 | MIT | 2026-12-12 | installed 2026-09-07 — interface review |
| [ConardLi/garden-skills](conardli-garden-skills.md) | 8 | 0 | 16,725 | MIT | 2026-12-13 | evaluated, not installed — overlaps the existing design pile |
| [codeswithroh/tastemaker](codeswithroh-tastemaker.md) | 2 | 0 | 656 | MIT | 2026-12-07 | evaluated, not installed — duplicates design-dna |
| [elayadesign/ai-design-skills](elayadesign-ai-design-skills.md) | 2 | 0 | 17,629 | MIT | 2026-11-01 | evaluated, not installed — overlaps landing-page-copywriter |
| [ayghri/i-have-adhd](ayghri-i-have-adhd.md) | 2 | 0 | 66,429 | MIT | 2026-12-10 | installed 2026-09-19 — ADHD output shaping, opt-in only |
| [cloudflare/security-audit-skill](cloudflare-security-audit-skill.md) | 2 | 0 | 87,465 | MIT | 2026-12-14 | installed 2026-12-13 — multi-agent security audit, manual-only (/security-audit) |

## How a row is matched to this disk

By SKILL.md content hash, the same digest the filesystem scan uses — never by name alone.
53 upstream skills carry a name that something unrelated already occupies here;
they show as ⚠️ rather than as installed, because a name match is not the same skill.

## Why the rest are not installed

The decision, with the evidence behind each grade, is in [../SOURCES.md](../SOURCES.md).
The short version: a skill earns a slot by encoding a decision the model would not reach on
its own. Installing all 547 would add roughly **51,723 tokens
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
