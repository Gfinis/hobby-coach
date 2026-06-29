# hobby-coach

A Claude [Agent Skill](https://agentskills.io) for hobby gear advice and hobby discovery that actually reasons instead of regurgitating reviews.

**What it does:**
- **Gear advice** — when someone's learning a hobby and asks what to buy, it checks what they already own and their skill level before recommending anything, reasons from how the equipment actually works (not star ratings), gives real current prices and specific places to buy/avoid, and gives an equally detailed, sequenced plan for how to actually get good — with real linked videos/guides, not just search terms.
- **Hobby discovery** — when someone wants a new hobby, it leads with genuinely niche options (not painting/photography/3D-printing) weighted by their actual budget and location, with a real first step for each.

See [`hobby-coach/SKILL.md`](./hobby-coach/SKILL.md) for the full instructions.

## Installing this skill

### Claude.ai
1. Download `hobby-coach/SKILL.md` from this repo (or clone the repo) and zip up the `hobby-coach` folder so the ZIP contains the folder with `SKILL.md` inside it.
2. In Claude.ai, go to **Settings → Capabilities/Features → Skills**.
3. Click **"+"** → **"Create skill"** and upload the ZIP.
4. Toggle it on. Note: on Claude.ai, custom skills are per-account — each person who wants it has to upload it themselves; there's no org-wide auto-install outside of Team/Enterprise admin provisioning.

### Claude Code
Pick whichever is easiest for the people you're sharing with:
- **Quick copy:** `git clone` this repo, then copy the folder into `~/.claude/skills/hobby-coach/` (personal, all projects) or `<project>/.claude/skills/hobby-coach/` (just one project).
- **One-line install (if they have GitHub CLI ≥ v2.90):** `gh skill install <your-username>/hobby-coach hobby-coach`
- **Plugin marketplace (nicest experience, more setup):** add a `.claude-plugin/plugin.json` to this repo so others can run `/plugin marketplace add <your-username>/hobby-coach` then `/plugin install hobby-coach@hobby-coach`. Not set up yet in this repo — see Claude Code's plugin docs if you want this.

### Cowork
Same skill folder/ZIP works — see Cowork's Customize → Skills directory for uploading.

## License

MIT — see [LICENSE](./LICENSE).
