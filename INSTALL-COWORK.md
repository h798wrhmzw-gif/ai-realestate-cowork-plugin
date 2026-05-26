# Installing in Claude Cowork (and Claude Code)

This repo is now packaged as a **plugin marketplace** containing one plugin (`ai-realestate`). Cowork and Claude Code install plugins via marketplaces, not raw folders.

```
ai-realestate-claude/
├── .claude-plugin/
│   ├── marketplace.json    ← catalog (the "store")
│   └── plugin.json         ← plugin manifest
├── skills/                 ← 15 skills
└── agents/                 ← 5 subagents
```

## Path A — From local folder (fastest, no GitHub needed)

### In Claude Code (works right now)

Run these two commands inside Claude Code:

```
/plugin marketplace add "C:\Users\drplu\OneDrive\Documents\reallestate claude\ai-realestate-claude"
/plugin install ai-realestate@ai-realestate-marketplace
```

Then reload:
```
/reload-plugins
```

Verify it loaded:
```
/plugin
```
→ Go to the **Installed** tab. You should see `ai-realestate`.

After install, skills are namespaced — invoke them as `/ai-realestate:realestate-quick <address>` etc., or just trigger them by description.

### In Claude Cowork

Cowork uses the same plugin/marketplace system as Claude Code. Two options:

**Option 1 — `/plugin` command (if exposed in your Cowork build)**
Same commands as above. Open a Cowork task and type `/plugin marketplace add <path>`.

**Option 2 — Customize → Browse plugins UI**
1. Claude desktop → **Cowork** tab → **Customize** (left sidebar) → **Browse plugins**.
2. Look for "Add marketplace" or "Add custom marketplace" — paste the absolute folder path.
3. Once the marketplace appears, install the `ai-realestate` plugin from it.

If Cowork's GUI doesn't accept a local folder, fall through to Path B (GitHub) — that route is universally supported.

## Path B — From GitHub (most reliable, shareable)

1. Push this repo to your own GitHub (it's currently cloned from `zubair-trabzada/ai-realestate-claude` but you've added the marketplace.json on top).

   ```powershell
   cd "C:\Users\drplu\OneDrive\Documents\reallestate claude\ai-realestate-claude"
   git remote rename origin upstream
   gh repo create ai-realestate-claude --public --source=. --remote=origin --push
   ```

   Or if you don't have `gh` installed, create the repo manually on github.com and:
   ```powershell
   git remote rename origin upstream
   git remote add origin https://github.com/<your-username>/ai-realestate-claude.git
   git add .claude-plugin INSTALL-COWORK.md INSTALL-CLAUDE-CHAT.md skills/realestate
   git commit -m "Add Cowork plugin marketplace packaging"
   git push -u origin main
   ```

2. In Claude Code (or Cowork's `/plugin`):
   ```
   /plugin marketplace add <your-github-username>/ai-realestate-claude
   /plugin install ai-realestate@ai-realestate-marketplace
   /reload-plugins
   ```

3. Share with others — they run the same commands with your repo URL.

## Path C — Submit to the community marketplace

If you want everyone to be able to install it without adding a custom marketplace:
- Submit at https://clau.de/plugin-directory-submission
- Once accepted, it lives in `anthropics/claude-plugins-community`
- Anyone can then install it with: `/plugin install ai-realestate@claude-community`

## What works after install

| Command | Works? | Notes |
|---|---|---|
| `/realestate quick` | ✅ | |
| `/realestate analyze` | ✅ | Uses parallel subagents — Cowork supports these |
| `/realestate comps` | ✅ | |
| `/realestate rental` | ✅ | |
| `/realestate listing` | ✅ | |
| `/realestate invest` | ✅ | |
| `/realestate neighborhood` | ✅ | |
| `/realestate flip` | ✅ | |
| `/realestate commercial` | ✅ | |
| `/realestate mortgage` | ✅ | |
| `/realestate market` | ✅ | |
| `/realestate compare` | ✅ | |
| `/realestate screen` | ✅ | |
| `/realestate report-pdf` | ✅ | Requires Python + reportlab installed on the same machine running Cowork. SKILL.md now checks both `$CLAUDE_PLUGIN_ROOT` and `~/.claude/...` paths automatically. |

## Python dependencies (for PDF generation only)

```powershell
python -m pip install reportlab beautifulsoup4 requests
```

## Troubleshooting

- **"Marketplace not found"** → marketplace.json is missing or path is wrong. Verify with `dir .claude-plugin\marketplace.json`.
- **"Plugin not found"** → install command name must match the `name` in marketplace.json's `plugins` array: `ai-realestate@ai-realestate-marketplace`.
- **Skills don't appear** → run `/reload-plugins`. If still missing, clear cache: `rm -rf ~/.claude/plugins/cache` then reinstall.
- **PDF script "file not found"** → install Python and reportlab; the SKILL.md checks both plugin and user-install paths automatically.
