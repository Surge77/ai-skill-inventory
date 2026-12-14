# emilkowalski/skills

[← back to the registry](README.md) · [← back to the atlas](../README.md)

Skills for Designers and Engineers.

| | |
|---|---|
| Repo | https://github.com/emilkowalski/skills |
| Skills published | 22 |
| Installed here | 0 |
| Stars / forks | 65,286 / 3,948 |
| License | MIT |
| Last push | 2026-12-13 |
| Scanned at commit | `8660acef2380` |
| Status | **Not installed** |
| Starred | 2026-09-07 |

> installed 2026-09-07 — animation craft

**Installing every skill here would add ~2,432 tokens** to every system prompt, before one of them fires. See [../reports/context-cost.md](../reports/context-cost.md) for what the installed library already costs.

## Skills

✅ installed here · ⚠️ a different skill already holds this name · — not on this disk

| Skill | On disk | Trigger | Size | Desc tokens | Description |
|---|:---:|:---:|---:|---:|---|
| `animate` | ⚠️ | auto | 20 KB | 119 | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, w… |
| `animate-expo` | ⚠️ | auto | 35 KB | 132 | Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which threa… |
| `animation-performance` | — | auto | 14 KB | 136 | Keep web animations inside the frame budget — animate composite-only properties, keep motion off the main thread when the page is busy, and find the… |
| `animation-vocabulary` | ⚠️ | auto | 13 KB | 108 | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover open… |
| `apple-design` | ⚠️ | auto | 23 KB | 107 | Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring ani… |
| `ask-emil` | — | slash-only | 5 KB | 21 | Ask which skill or flow fits your situation. A router over the skills in this repo. |
| `ask-sonner` | ⚠️ | auto | 12 KB | 107 | Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updating, dismis… |
| `break-ui` | — | auto | 23 KB | 131 | Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items,… |
| `choreograph` | — | auto | 26 KB | 185 | Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads… |
| `emil-design-eng` | ⚠️ | auto | 28 KB | 94 | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel… |
| `find-animation-opportunities` | ⚠️ | auto | 10 KB | 90 | Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't. Read-only; it proposes motion with exact valu… |
| `fix-layout-shift` | — | auto | 29 KB | 183 | Find and fix every layout shift in an app — content that jumps when fonts, images, or data arrive, buttons that move right before you click them, tex… |
| `gestures` | — | auto | 9 KB | 167 | Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. Use when building or fixing anything the user drags, swip… |
| `improve-animations` | ⚠️ | auto | 20 KB | 113 | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans fo… |
| `interrupt-ui` | — | auto | 5 KB | 128 | Make every animation interruptible — interrupt each one halfway, find the ones that jump, restart, ignore clicks, or block the page, and fix the caus… |
| `learn-taste` | — | slash-only | 9 KB | 28 | Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check. |
| `mobile-native` | — | auto | 17 KB | 185 | Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed.… |
| `pick-ui-library` | ⚠️ | slash-only | 5 KB | 44 | Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, charts, virtualization, drag and… |
| `prototype` | ⚠️ | slash-only | 16 KB | 44 | Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote… |
| `remove-animations` | — | auto | 12 KB | 149 | Find the animations an interface doesn't need and remove them — motion on keyboard actions, high-frequency surfaces, functional data, and decoration… |
| `review-animations` | ⚠️ | slash-only | 19 KB | 40 | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging; approval… |
| `write-swift` | ⚠️ | auto | 42 KB | 121 | How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default… |

12 of these share a name with an unrelated skill already on this disk. Installing one would collide — rename it on the way in.

## Installing one of these

```bash
git clone --depth 1 https://github.com/emilkowalski/skills.git /tmp/emilkowalski-skills
cp -r /tmp/emilkowalski-skills/<path-from-the-table-above> ~/.claude/skills/
```

Copy the whole skill directory, not just `SKILL.md` — the `Size` column counts sibling files, and a skill whose siblings are missing has dangling links. The upstream `npx skills@latest add emilkowalski/skills` installs the entire repo through a shared store; see [../reports/health.md](../reports/health.md) for why that store is avoided here.
