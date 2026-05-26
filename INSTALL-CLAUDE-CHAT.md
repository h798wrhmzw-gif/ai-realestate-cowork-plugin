# Installing in Claude Chat (claude.ai web)

Claude Chat uses Anthropic's **Skills** feature — uploaded one SKILL.md at a time. This is the same `SKILL.md` format as Claude Code, but with **no subagent support and no local script execution**.

## Pre-flight

- A paid Claude plan (Pro, Max, Team, or Enterprise) — Skills require a paid tier.
- Modern browser; sign in to <https://claude.ai>.

## Upload steps

1. Open <https://claude.ai>.
2. Click your **profile** (bottom-left) → **Settings** → **Capabilities** → **Skills**.
3. For each skill below, click **+ Add Skill** → **Upload SKILL.md** → select the file from this repo.

## Skills that work in Claude Chat (standalone)

These 11 skills work as-is because they do all their research and output in a single context:

| Skill | File | What it does |
|---|---|---|
| `realestate-quick` | `skills/realestate-quick/SKILL.md` | 60-second property snapshot |
| `realestate-comps` | `skills/realestate-comps/SKILL.md` | Comparable sales analysis |
| `realestate-rental` | `skills/realestate-rental/SKILL.md` | Rental income & cash flow |
| `realestate-listing` | `skills/realestate-listing/SKILL.md` | MLS-ready listing |
| `realestate-invest` | `skills/realestate-invest/SKILL.md` | Buy-hold / BRRRR / flip |
| `realestate-neighborhood` | `skills/realestate-neighborhood/SKILL.md` | Schools, crime, walkability |
| `realestate-flip` | `skills/realestate-flip/SKILL.md` | Fix-and-flip analysis |
| `realestate-commercial` | `skills/realestate-commercial/SKILL.md` | NOI, cap rate |
| `realestate-mortgage` | `skills/realestate-mortgage/SKILL.md` | Payment + affordability |
| `realestate-market` | `skills/realestate-market/SKILL.md` | Local market trends |
| `realestate-compare` | `skills/realestate-compare/SKILL.md` | Side-by-side comparison |

## Skills that need rework first

| Skill | Why blocked | Workaround |
|---|---|---|
| `realestate` (main orchestrator) | References `/realestate <subcommand>` slash commands and parallel agent launches | Upload separately; useful as a "system prompt" but not as a slash command. Most users won't need this — the sub-skills are invoked directly. |
| `realestate-analyze` | Launches 5 parallel subagents via `Task()` — Claude Chat has no Task tool | Rewrite to run 5 analyses sequentially in one context. OR run the 5 sub-skills manually one at a time and synthesize. |
| `realestate-screen` | Requires multiple property lookups + filtering | Mostly works; may need to do criteria filtering by hand. |
| `realestate-report-pdf` | Executes local Python | Not portable to Chat. Run in Claude Code or Cowork instead, OR ask Claude Chat to generate a styled HTML you print to PDF. |

## What Claude Chat needs to make this fully portable

If you want feature parity in Chat, the missing piece is **multi-agent orchestration** — Anthropic has not yet exposed a Task-equivalent in claude.ai web Skills. Watch for updates; for now, run `analyze` in Claude Code or Cowork.

## Tip — sharing with clients

Skills are private to your account. If you want a client or teammate to use them, share this repo and have them follow the same upload steps. They cannot use your uploaded skills directly.
