# cloudflare/security-audit-skill

[← back to the registry](README.md) · [← back to the atlas](../README.md)

A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

| | |
|---|---|
| Repo | https://github.com/cloudflare/security-audit-skill |
| Skills published | 2 |
| Installed here | 0 |
| Stars / forks | 87,465 / 6,443 |
| License | MIT |
| Last push | 2026-12-14 |
| Scanned at commit | `101fdc420091` |
| Status | **Not installed** |
| Starred | 2026-12-13 |

> installed 2026-12-13 — multi-agent security audit, manual-only (/security-audit)

**Installing every skill here would add ~232 tokens** to every system prompt, before one of them fires. See [../reports/context-cost.md](../reports/context-cost.md) for what the installed library already costs.

## Skills

✅ installed here · ⚠️ a different skill already holds this name · — not on this disk

### `bench/audit-variants`

| Skill | On disk | Trigger | Size | Desc tokens | Description |
|---|:---:|:---:|---:|---:|---|
| `security-audit` | ⚠️ | auto | 85 KB | 117 | Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for security questions, focused revi… |

### `skills`

| Skill | On disk | Trigger | Size | Desc tokens | Description |
|---|:---:|:---:|---:|---:|---|
| `security-audit` | ⚠️ | auto | 746 KB | 115 | Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for security questions, focused revi… |

2 of these share a name with an unrelated skill already on this disk. Installing one would collide — rename it on the way in.

## Installing one of these

```bash
git clone --depth 1 https://github.com/cloudflare/security-audit-skill.git /tmp/cloudflare-security-audit-skill
cp -r /tmp/cloudflare-security-audit-skill/<path-from-the-table-above> ~/.claude/skills/
```

Copy the whole skill directory, not just `SKILL.md` — the `Size` column counts sibling files, and a skill whose siblings are missing has dangling links. The upstream `npx skills@latest add cloudflare/security-audit-skill` installs the entire repo through a shared store; see [../reports/health.md](../reports/health.md) for why that store is avoided here.
