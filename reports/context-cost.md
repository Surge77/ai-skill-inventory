# Context cost

[← back](../README.md)

A skill's **description** is loaded into every session so the model can decide whether to open it. The body is only read on demand. So the standing cost of a skill library is the sum of its descriptions, and the on-demand cost is the body.

## Standing cost

| | |
|---|---:|
| Skills reachable from Claude Code | 634 |
| Their descriptions, summed | **~47,966 tokens** |
| Average description | ~76 tokens |

That is what the library costs before a single question is asked.

## The 25 longest descriptions

Trimming these is the cheapest context win available.

| Skill | Description tokens | Pack |
|---|---:|---|
| `scroll-craft` | 294 | nateherk-design |
| `docs` | 253 | standalone |
| `learn` | 246 | standalone |
| `pptx` | 241 | standalone |
| `google-workspace` | 240 | standalone |
| `xlsx` | 239 | standalone |
| `context-mode` | 237 | context-mode |
| `computer-use` | 234 | standalone |
| `computer-use` | 234 | standalone |
| `computer-use` | 234 | standalone |
| `docx` | 234 | standalone |
| `agent-browser` | 232 | agent-pack |
| `impeccable` | 224 | agents-std-store |
| `constraint-driven-development` | 222 | agent-skills |
| `long-horizon-prompting` | 213 | agents-std-store |
| `design-dna` | 211 | standalone |
| `supabase-postgres-best-practices` | 209 | agents-std-store |
| `built-in-browser` | 205 | standalone |
| `built-in-browser` | 205 | standalone |
| `customer-research` | 204 | marketing-skills |
| `directory-submissions` | 204 | marketing-skills |
| `token-budget-advisor` | 204 | ecc |
| `ab-testing` | 197 | marketing-skills |
| `vercel-flags` | 196 | vercel |
| `vercel-flags` | 196 | vercel |

## The 25 heaviest bodies

Cost paid only when the skill is actually invoked.

| Skill | SKILL.md tokens | Lines |
|---|---:|---:|
| `claude-api` | 28,905 | 641 |
| `design-taste-frontend` | 22,115 | 1,207 |
| `siege` | 18,879 | 733 |
| `excel-live-control` | 18,235 | 519 |
| `huashu-design` | 16,461 | 583 |
| `vercel-functions` | 13,495 | 1,004 |
| `graphify-windows` | 12,865 | 1,247 |
| `workflow` | 12,556 | 1,258 |
| `vercel-sandbox` | 12,372 | 1,501 |
| `sandbox` | 11,329 | 1,395 |
| `write-swift` | 10,644 | 389 |
| `gepeto` | 10,561 | 566 |
| `imagegen-frontend-mobile` | 10,448 | 1,466 |
| `Presentations` | 10,215 | 266 |
| `Spreadsheets` | 10,039 | 322 |
| `skill-creator` | 9,614 | 518 |
| `imagegen-frontend-web` | 9,461 | 988 |
| `image-to-code` | 9,418 | 1,229 |
| `workflow` | 9,324 | 853 |
| `security-audit` | 9,317 | 280 |
| `agency-healthcare-marketing-compliance` | 8,914 | 399 |
| `modern-ui-designer` | 8,493 | 1,342 |
| `skill-creator` | 8,414 | 486 |
| `agency-supply-chain-strategist` | 8,327 | 586 |
| `Hooks Automation` | 8,137 | 1,202 |

## The 25 largest on disk

Bundled scripts, references and assets. Disk, not context.

| Skill | Size | Files |
|---|---:|---:|
| `huashu-design` | 31.7 MB | 191 |
| `context-engineering-collection` | 11.2 MB | 506 |
| `canvas-design` | 5.3 MB | 83 |
| `token-optimizer` | 5.1 MB | 67 |
| `visualize` | 3.8 MB | 44 |
| `visualize` | 3.8 MB | 44 |
| `ui-ux-pro-max` | 3.5 MB | 73 |
| `claude-api` | 2.6 MB | 117 |
| `impeccable` | 2.1 MB | 57 |
| `security-audit` | 1.6 MB | 75 |
| `pptx` | 1.2 MB | 58 |
| `pptx` | 1.2 MB | 59 |
| `docx` | 1.1 MB | 61 |
| `xlsx` | 1.1 MB | 53 |
| `xlsx` | 1.1 MB | 55 |
| `docx` | 1.1 MB | 62 |
| `cloudflare` | 938 KB | 289 |
| `book-sft-pipeline` | 668 KB | 13 |
| `Presentations` | 627 KB | 40 |
| `reasoning-trace-optimizer` | 596 KB | 63 |
| `collabboard-design` | 514 KB | 16 |
| `react-best-practices` | 464 KB | 152 |
| `documents` | 433 KB | 84 |
| `scroll-craft` | 359 KB | 22 |
| `Spreadsheets` | 269 KB | 25 |
