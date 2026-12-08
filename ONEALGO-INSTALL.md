# Install on a OneAlgorithm laptop

This is Jake Van Clief's icm-architect skill (MIT, upstream github.com/RinDig/icm-architect), version 8bc2f56. It is the copy Louis runs on OA-MAIN since 4 December 2026.

Steps for Claude Code on the laptop (Windows, Git Bash):

1. Move the old copy out of the way, if there is one:
   `mkdir -p ~/.claude/skills-archive && mv ~/.claude/skills/icm-architect ~/.claude/skills-archive/icm-architect-old-$(date +%F)`
2. Get this version:
   `git clone https://github.com/lourubino/icm-architect ~/.claude/skills/icm-architect`
3. Check it: `cd ~/.claude/skills/icm-architect && git log --oneline -1` shows 8bc2f56 or newer, and `ls scripts` shows index.py, links.py, quotes.py, viz.py.
4. Start a new Claude Code session so the skill reloads.

To update later: `cd ~/.claude/skills/icm-architect && git pull`.

What changed from the old version (e16cafe, August 2026): three primitives, every step ends at a check, and a scripts folder. links.py finds broken links between notes in a workspace. Run it on your ICM workspaces: `python ~/.claude/skills/icm-architect/scripts/links.py <workspace folder>`.
