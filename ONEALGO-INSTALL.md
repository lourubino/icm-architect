# Install on a OneAlgorithm or client computer

This is Jake Van Clief's icm-architect skill (MIT, upstream github.com/RinDig/icm-architect), version 8bc2f56. That is still his newest release (checked 11 December 2026). It is the copy Louis runs on OA-MAIN since 4 December 2026.

Claude Code runs these steps. On Windows use Git Bash. On a Mac use Terminal. Where a step says `python`, use `py` on Windows if `python` is not found.

## Install

1. Put a copy on your own GitHub (clients such as Phantom Arcades): `gh repo fork lourubino/icm-architect --clone=false`. Skip this if you are on the OneAlgorithm team.
2. Move the old copy out of the way, if there is one:
   `mkdir -p ~/.claude/skills-archive && mv ~/.claude/skills/icm-architect ~/.claude/skills-archive/icm-architect-old-$(date +%F)`
3. Get this version. With a fork from step 1: `git clone https://github.com/<your GitHub name>/icm-architect ~/.claude/skills/icm-architect`, then `cd ~/.claude/skills/icm-architect && git remote add upstream https://github.com/lourubino/icm-architect`. Without a fork: `git clone https://github.com/lourubino/icm-architect ~/.claude/skills/icm-architect`.
4. Check it: `cd ~/.claude/skills/icm-architect && git log --oneline -1` shows 8bc2f56 or newer, and `ls scripts` shows index.py, links.py, quotes.py, viz.py.
5. Start a new Claude Code session so the skill loads.

To update later: `git pull` (team) or `git pull upstream main && git push` (fork).

## Full computer audit (run after the install, fix every FAIL)

Check each line, fix what fails, then check it again. A line counts as PASS only with the command output that proves it.

1. **Tools.** `git --version`, `gh --version`, `gh auth status` (signed in to the right GitHub account), `python --version` (3.10 or newer), `node --version`, `claude --version`. Install or update anything missing or out of date.
2. **Skill files.** `~/.claude/skills/icm-architect/SKILL.md` exists, `git log --oneline -1` shows 8bc2f56 or newer, the scripts folder has all four scripts.
3. **Fork (clients only).** `gh repo view <your GitHub name>/icm-architect` works and `git remote -v` in the skill folder shows origin = your fork and upstream = lourubino.
4. **Claude Code sees the skill.** In a new session, ask "which skills do you have?" and icm-architect is listed.
5. **Scripts run.** `python ~/.claude/skills/icm-architect/scripts/links.py ~/.claude/skills/icm-architect` finishes and prints a line ending in "broken". One broken link, in assets/templates/entry.md, is expected: it is a template that points at a file a real workspace creates. Leave it.
6. **End to end test.** Make an empty test folder, ask Claude "make this an ICM workspace for tracking customer enquiries", then run links.py on that folder. PASS when the workspace has its AGENTS.md (or CLAUDE.md) and links.py reports 0 broken. Delete the test folder after.
7. **Existing workspaces and repos.** Find every project folder that has an AGENTS.md or CLAUDE.md (for Phantom Arcades this includes the phantom-order-manager clone). Run links.py on each and fix every broken link it lists.
8. **Claude Code health.** Run `claude doctor` and fix what it reports. Check that `~/.claude/settings.json` parses as JSON.
9. **Disk and updates.** At least 10 GB free on the main drive, and no pending operating system update waiting on a restart.

Write the results to `~/icm-audit-<date>.md`: each line with PASS or FAIL and the output that proves it. Send the last lines of that file to Louis.

## What changed from the old version (e16cafe, August 2026)

Three primitives, every step ends at a check, and a scripts folder. links.py finds broken links between notes in a workspace: `python ~/.claude/skills/icm-architect/scripts/links.py <workspace folder>`.
