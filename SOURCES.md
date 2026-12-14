# Sources

Where the skills in this atlas came from, and what was rejected on the way in.

The scan reads the disk. The disk does not record where a skill was published, who
maintains it, or whether it was worth installing. This file does. It is hand-maintained
and survives `npm run refresh`.

For the skills themselves — every one published in these repos, installed or not, with
descriptions, sizes and paths — see [`registry/`](registry/README.md). This file holds the
judgment; the registry holds the shelf.

---

## 2026-12-13 — `security-audit` from cloudflare/security-audit-skill, installed

[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — MIT,
86k stars, last push 2026-12-09, scanned at `b76cf16`. **Installed globally** at
`~/.claude/skills/security-audit`, copied (not linked) from that commit.

A multi-agent audit: one read-only reviewer per unit of about 12 files, an independent
second check of every finding, then cross-unit, dependency (OSV), lifecycle, entry-point,
history, variant and chain passes. There is also a one-agent diff review for a branch or PR.
Its `AI-AND-LLM.md` class file covers prompt injection through retrieved content, tool and
MCP trust, excessive agency, and unsafe rendering of model output, which fits the AI projects.

Reviewed before install (every script in `skills/security-audit/`):

- **Network** only in `deps/scan-deps.cjs`: OSV and public registries, refused without
  `--yes`, and private packages are filtered out.
- **Spawned `claude -p` reviewers** are locked down: Read/Grep/Glob only,
  `--permission-mode dontAsk`, Bash, web and Task denied, no MCP.
- **Caveat:** inside a Claude Code session it starts reviewers as `general-purpose`
  subagents, which have Bash and Write. Read-only is then an instruction, not a limit, so
  use it on our own repos, not untrusted code.
- **Windows:** upstream CI skips the unit-review, diff-review, dependency and delegation
  tests on Windows. Locally, `advise.cjs` ran clean and the six top-level test files passed
  (138 tests, 0 failed).
- No hooks, no settings changes, no telemetry.

Local change: `disable-model-invocation: true` added to its `SKILL.md`, so it runs only as
`/security-audit`. Its description fires on any security question and would load ~9k tokens
and compete with the `security-reviewer` agent. **Re-add the line after every update.**

Cost on our repos, from its own planner (`advise.cjs`): firstApply ~36 agents,
ai-pr-review-bot ~32, multi-agent-doc-ppt-chatbot ~40, collaborative-whiteboard-ai ~54 for
a full audit. Use the one-agent diff review for routine checks.

Why the registry shows ⚠️ rather than ✅:

- The disk scan (`data/scan-raw.json`) dates from 2026-09-07. It predates this install and
  holds Ruflo's unrelated `security-audit` skill from its marketplace clone.
- The local frontmatter edit changes the content hash anyway.

The second row, `bench/audit-variants/lean`, is an upstream benchmark variant, not an
installable skill.

---

## 2026-11-25 — `fable-goal` from duncan-buildroom/freeskills, tracked

[duncan-buildroom/freeskills](https://github.com/duncan-buildroom/freeskills) — 55 skills,
92 stars, no license file, last push 2026-10-14. Evaluated for one skill only:
`fable-goal` (11 KB, ~136 description tokens). **Tracked, not installed.**

`fable-goal` turns a rambling request into one copy-paste prompt for a long autonomous run:
outcome, quantity, quality bar, named tools, explicit creative freedom, three self-check
passes, and a list of the assumptions it filled. It is pure markdown — no scripts or hooks.

Not installed because:

- **Overlap.** `prompt-optimizer` (ECC) already turns a raw ask into a ready-to-paste prompt;
  `writing-plans` and `ralph-loop` cover the autonomous-run side.
- **Rule conflict.** Its prompts tell the session never to stop and ask. The global
  CLAUDE.md requires a confirmation before irreversible actions (push, deploy, delete).
- **Creator-oriented.** Its optional `/personalize` brand profile (niche, offer, audience)
  does not fit engineering work.

If installed later: copy only `fable-goal/`, not the repo, and add a "stop before push,
deploy or delete" line. No license file — personal use only, do not redistribute.

---

## 2026-09-07 — seven starred design/skill repos, evaluated

Seven repositories starred on GitHub in one sitting, all "skills for designers and
engineers" collections. **274 skills across the seven. Two repos installed (23 skills),
five rejected.** None of the 274 were present on this machine before this pass.

### The survey

| Repo | Skills | Stars | Forks | Last push | Median SKILL.md | Grade | Verdict |
|---|---:|---:|---:|---|---:|:---:|---|
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 12 | 35,959 | 2,025 | 2026-08-21 | 11.6 KB | **A** | **Installed** |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 11 | 5,938 | 203 | 2026-08-29 | 7.6 KB | **A−** | **Installed** |
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 5 | 12,227 | 1,479 | 2026-07-12 | 26.6 KB | B+ | Rejected — overlap |
| [codeswithroh/tastemaker](https://github.com/codeswithroh/tastemaker) | 2 | 334 | 20 | 2026-09-01 | 54.8 KB | B+ | Rejected — duplicate |
| [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) | 1 | 1,982 | 133 | 2026-07-29 | 16.5 KB | B | Rejected — overlap |
| [MengTo/Skills](https://github.com/MengTo/Skills) | 132 | 5,845 | 696 | 2026-08-28 | 4.4 KB | B / C fit | Rejected — scope |
| [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | 111 | 2,557 | 362 | 2026-09-05 | 2.1 KB | C+ | Rejected — encyclopedic |

### The rule applied

A skill earns a slot by encoding a **decision the model would not reach on its own** —
a gate, an exact value, a named anti-pattern. A skill that restates knowledge the model
already has is a context tax with no behaviour change, however well written it is.

That single test separated the two installs from the five rejections.

### Installed

**`emilkowalski/skills` — 12 skills, 174 KB.** Author of Sonner and Vaul; ex-Vercel,
ex-Linear. `animate` opens on a frequency table whose top row returns *no animation, ever*
for keyboard-initiated actions — an answer no general model volunteers. It then names
exact curves (`cubic-bezier(0.23, 1, 0.32, 1)`), duration bands per component class, a
transform/opacity-only property rule, and closes on a "Never Ship" table of thirteen
automatic blocks. Sibling skills are routed to, not duplicated: `review-animations`
critiques a diff, `improve-animations` audits a codebase, `find-animation-opportunities`
hunts for gaps, `animate-expo` covers React Native.

```
animate               animation-vocabulary   emil-design-eng                pick-ui-library
animate-expo          apple-design           find-animation-opportunities   prototype
ask-sonner            improve-animations     review-animations              write-swift
```

**`jakubkrehel/skills` — 11 skills, 86 KB.** `better-interface` orchestrates the six
`better-*` domain skills and owns nothing but consolidation. It carries a shared severity
scale, thirteen escalation triggers that are `HIGH` on sight and may never be averaged
down, an evidence rule (cite `path:line` and show the implementation, or it is not a
finding), a finding cap that may shorten a report but may never be why a blocker went
unreported, and a "prefer the cheaper fix" ladder where *delete* outranks *use the
platform* outranks *reuse a token* outranks *add*. A fix written at the last rung when the
first was available is itself a finding.

```
better-accessibility   better-interface   better-typography   better-writing      interface-review
better-colors          better-layout      better-ui           break               variant
                                                              explain-interface
```

### Rejected, and why

**`Owl-Listener/designer-skills` (111).** Accurate and clearly written, but encyclopedic.
`fitts-law` is a textbook entry: the formula, the 44×44pt and 48×48dp minimums, screen
edges as infinite targets. All correct, all already known to the model. 111 files at a
2.1 KB median restating Fitts's Law, Hick's Law, Miller's Law, the peak-end rule and the
serial position effect is the lowest value per context token of the seven.

**`MengTo/Skills` (132).** The writing is sharp — `no-ai-design-slop` defines slop as
"a choice made by reflex rather than for the product" and refuses to guess whether AI made
the artifact. But the surface is enormous and mostly foreign to this machine's work:
20 game-development skills, Three.js pipelines, browser video recording, "write like Meng
on X". Cherry-pick later if a specific one is ever needed.

**`ConardLi/garden-skills` (5).** Well scoped, deep files, explicit non-applicability
fences. `web-design-engineer` is genuinely good and collides head-on with the design pile
already installed here.

**`codeswithroh/tastemaker` (2).** Good mechanism — ground in real reference pixels rather
than a catalogue of canned styles. It is also, functionally, `design-dna` (zanwei), which
is already installed and does reference-UI to quantified token JSON. Two arbiters of the
same judgment is worse than one.

**`elayadesign/ai-design-skills` (1).** One opinionated landing-page system, 16.5 KB.
Overlaps `landing-page-copywriter` plus the existing visual-design skills.

### The cost that drove the rejections

Every installed skill's name and description is injected into the system prompt on every
request. These descriptions run long — tastemaker's is roughly 160 words. Installing all
274 would have cost an estimated **10–13 K tokens on every turn, permanently**, on a
machine already carrying four figures of skills.

The five rejected repos would also have stacked six competing arbiters of one judgment —
`tastemaker`, `no-ai-design-slop`, `landing-page-design`, `web-design-engineer`,
`better-ui` and `emil-design-eng` all rule on "does this UI look generically AI-made".
The model resolves that by whichever description matches the phrasing. That produces
inconsistent taste, not better taste.

### How they were installed

Cloned, then whole skill directories copied into `~/.claude/skills/`:

```bash
git clone --depth 1 https://github.com/emilkowalski/skills.git
git clone --depth 1 https://github.com/jakubkrehel/skills.git
cp -r skills/*/ ~/.claude/skills/
```

Both authors document `npx skills@latest add <owner>/<repo>`. Not used here, deliberately:
that installer writes into a shared store and links tools into it, and this machine already
carries 119 hollow `~/.claude/skills/` directories from exactly that pattern — see
[reports/health.md](reports/health.md). A plain copy is inert, verifiable and loads.

Whole directories, not just `SKILL.md`. Both packs depend on sibling files —
`animate/RECIPES.md`, `improve-animations/AUDIT.md`, `review-animations/STANDARDS.md`,
`better-interface/review-format.md`, and per-domain reference files under each `better-*`.
Copying only the entry file would leave every one of those links dangling.

No name collided with an existing skill. The `agents/openai.yaml` inside each `better-*`
skill is Codex-side metadata, inert under Claude Code, and was kept for fidelity with
upstream.

---

## Already installed before this pass

Two repos starred in the same session were already present and needed no action:
[zanwei/design-dna](https://github.com/zanwei/design-dna) (`design-dna`) and
[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)
(`nateherk-design:scroll-craft`, via plugin).

---

## 2026-09-19 — two plugin installs, and the first measured drift

Both installed as Claude Code plugins rather than copied in, so they update with
`claude plugin update` instead of a re-copy.

| Repo | Skills | Stars | Last push | Install | Verdict |
|---|---:|---:|---|---|---|
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | 2 | 48,388 | 2026-09-16 | plugin, user scope | **Installed** — opt-in only |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 25 | 96,637 | 2026-09-18 | plugin, user scope | **Installed** — against advice, see below |

### `i-have-adhd` — cheap by construction

One skill, `disable-model-invocation: true`. It never auto-fires; `/i-have-adhd` turns it on
and it persists until "stop adhd mode". Standing cost is one index line, which is the whole
reason it was an easy yes. Roughly 60% of its ten rules already exist in
`~/.claude/CLAUDE.md` under Output discipline. The three that do not: restate progress each
turn, give concrete time estimates, cap visible lists at five.

Known conflict, unresolved: the `caveman` `UserPromptSubmit` hook re-injects on every prompt
and lands after the skill body, so it wins. Run `stop caveman` before `/i-have-adhd`.
Rule 7 ("make completed work visible") also contradicts the CLAUDE.md line "no trailing
summaries after completing work"; CLAUDE.md outranks it.

### `agent-skills` — installed knowing the cost

The rule from 2026-09-07 — a skill earns its slot by encoding a decision the model would not
reach on its own — grades this pack well on craft and badly on fit. The skills are strong
(evals with fixtures, real thresholds). The problem is redundancy against what this machine
already carries:

| Upstream skill | Already here |
|---|---|
| `test-driven-development` | `superpowers:test-driven-development`, `tdd`, `tdd-guide` |
| `debugging-and-error-recovery` | `superpowers:systematic-debugging`, `diagnose`, `debugger` |
| `code-review-and-quality` | `code-review`, `python-reviewer`, `pr-review-toolkit` |
| `performance-optimization` | `web-perf`, `performance`, `performance-auditor` |
| `security-and-hardening` | `security-reviewer`, `security-scan` |
| `source-driven-development` | `source-code-context` + the `~/.opensrc/` cache |
| `context-engineering` | `context-budget`, `compress`, `token-optimizer` |

**21 of 25 duplicate something already installed. Two are genuinely new:**
`constraint-driven-development` (writes `CONSTRAINTS.md`, then watches diffs for a quietly
lowered bar) and `deprecation-and-migration`.

The cost is not the disk, it is the index. **0 of 25 set `disable-model-invocation`**, so all
25 descriptions load every turn — ~2,400 tokens standing, and 25 fresh bids against existing
routing. The descriptions are written to win: TDD's claims "any logic, any bug, any behavior."
The pack also ships 4 agents (`code-reviewer`, `security-auditor`, `test-engineer`,
`web-performance-auditor`) into a machine whose `firstApply/CLAUDE.md` exists specifically to
disambiguate 98 colliding agent names, and which routes to `python-reviewer` by name.

Installed anyway, as an explicit call. If it needs trimming later, the move is deleting the
21 redundant skill directories from the plugin cache rather than uninstalling the pack.

### The drift this pass caught

`emilkowalski/skills` reads **13 published, 0 installed** — it was 12 and 12 on 2026-09-07.
Upstream pushed 2026-09-15 and rewrote every one; matching is by SKILL.md content hash, so all
12 local copies now show ⚠️ rather than ✅. They were copied in with `cp -r`, which does not
update. **The 12 skills on this disk are a stale September 7 snapshot**, and `prototype` /
`pick-ui-library` upstream are absent entirely.

That is the failure mode of `cp -r` installs, and the reason both repos in this pass went in as
plugins instead. Re-copying emilkowalski is open work, not done here.

### Standing cost, before and after

| | 2026-09-07 | 2026-09-19 |
|---|---:|---:|
| Skills reachable from Claude Code | 419 | 631 |
| Descriptions, summed | ~29,613 tokens | **~45,946 tokens** |

+212 reachable skills and +16,333 standing tokens across twelve days. The addy pack is ~2,400
of that; the rest arrived through plugin updates (artifact templates, Cloudflare, Vercel
sandbox) without a decision being made about any of them. That number is the thing to watch.
