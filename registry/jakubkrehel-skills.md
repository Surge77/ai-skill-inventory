# jakubkrehel/skills

[← back to the registry](README.md) · [← back to the atlas](../README.md)

A collection of agent skills that help you build great interfaces.

| | |
|---|---|
| Repo | https://github.com/jakubkrehel/skills |
| Skills published | 17 |
| Installed here | 0 |
| Stars / forks | 14,117 / 570 |
| License | MIT |
| Last push | 2026-12-12 |
| Scanned at commit | `f8457b0f6c78` |
| Status | **Not installed** |
| Starred | 2026-09-07 |

> installed 2026-09-07 — interface review

**Installing every skill here would add ~596 tokens** to every system prompt, before one of them fires. See [../reports/context-cost.md](../reports/context-cost.md) for what the installed library already costs.

## Skills

✅ installed here · ⚠️ a different skill already holds this name · — not on this disk

| Skill | On disk | Trigger | Size | Desc tokens | Description |
|---|:---:|:---:|---:|---:|---|
| `afk` | — | slash-only | 11 KB | 42 | Works through a project while you're away, finding improvements and new ideas, building the best of them on a local branch and leaving a report for w… |
| `better-accessibility` | ⚠️ | auto | 35 KB | 35 | Reviews and fixes keyboard and focus behavior, ARIA, accessible names, forms, screen-reader announcements, motion and zoom against WCAG 2.2. |
| `better-colors` | ⚠️ | auto | 37 KB | 33 | Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. |
| `better-interface` | ⚠️ | auto | 10 KB | 38 | Reviews a screen, flow or whole interface across accessibility, layout, writing, typography, color, UI polish and motion, and returns one ranked repo… |
| `better-layout` | ⚠️ | auto | 20 KB | 39 | Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds up when it is resized, translated or mi… |
| `better-motion` | — | auto | 43 KB | 45 | Decides what should animate and builds it, with exact values for duration, easing, scale and distance and recipes for enters, exits, icon swaps, shar… |
| `better-typography` | ⚠️ | auto | 24 KB | 31 | Sets and reviews how text renders, from the type scale and spacing to font features, wrapping, truncation and punctuation. |
| `better-ui` | ⚠️ | auto | 13 KB | 27 | Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. |
| `better-writing` | ⚠️ | auto | 12 KB | 40 | Writes and reviews interface copy, from labels and errors to empty states and confirmations, so it matches the product's voice and tells people what… |
| `break` | ⚠️ | slash-only | 9 KB | 28 | Renders a component you choose under every scenario that can reach it on a temporary page and stress tests it. |
| `build-design` | — | auto | 8 KB | 31 | Builds UI from a Figma file or a design image so it matches the design, using the project's existing tokens and components. |
| `explain-interface` | ⚠️ | slash-only | 31 KB | 25 | Explains how a website, a visual effect or an animation was built, from a live URL or a screenshot. |
| `interface-review` | ⚠️ | slash-only | 21 KB | 45 | Reviews a branch, pull request or uncommitted change for the interface problems it introduced or regressed, across accessibility, layout, writing, ty… |
| `state-machine` | — | slash-only | 12 KB | 32 | Renders every state of a component you choose on a throwaway page, with mock data and a switcher, so you can work on each state. |
| `upskill` | — | slash-only | 15 KB | 42 | Studies a project and your past agent sessions on it, proposes the skills, hooks and automations that would have saved you the most time, then builds… |
| `variant` | ⚠️ | slash-only | 12 KB | 24 | Builds multiple variants of a component you're working on and helps you iterate and pick one. |
| `viewport-audit` | — | slash-only | 40 KB | 39 | Audits your app at every width from phone to desktop, fixes what breaks or looks awkward and saves annotated before and after screenshots to your des… |

11 of these share a name with an unrelated skill already on this disk. Installing one would collide — rename it on the way in.

## Installing one of these

```bash
git clone --depth 1 https://github.com/jakubkrehel/skills.git /tmp/jakubkrehel-skills
cp -r /tmp/jakubkrehel-skills/<path-from-the-table-above> ~/.claude/skills/
```

Copy the whole skill directory, not just `SKILL.md` — the `Size` column counts sibling files, and a skill whose siblings are missing has dangling links. The upstream `npx skills@latest add jakubkrehel/skills` installs the entire repo through a shared store; see [../reports/health.md](../reports/health.md) for why that store is avoided here.
