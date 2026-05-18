# claude-skills

Shared [Claude Code](https://claude.com/claude-code) skills for **Brookfield-West-LTD**.

Install these to `~/.claude/skills/` so they're available as `/cc-*` slash commands in any project.

## Skills

| Skill | Command | Purpose |
|-------|---------|---------|
| [cc-research](skills/cc-research/SKILL.md) | `/cc-research [area]` | Deep codebase exploration. Asks clarifying questions, outputs `exploration-notes.md` |
| [cc-plan](skills/cc-plan/SKILL.md) | `/cc-plan [feature]` | Explicit implementation plan with filenames, snippets, testing steps → `implementation-plan.md` |
| [cc-implement](skills/cc-implement/SKILL.md) | `/cc-implement [step]` | Executes the plan precisely, updating progress tracking |
| [cc-progress](skills/cc-progress/SKILL.md) | `/cc-progress` | Snapshot of current state — approach, completed steps, blockers → `progress.md` |
| [cc-caveman](skills/cc-caveman/SKILL.md) | `/cc-caveman` | ~75% token-reduction mode — terse output, full technical accuracy |

The first four form a sequential dev workflow:

```
/cc-research  →  /cc-plan  →  /cc-implement  →  /cc-progress
```

## Install

### Quick (all skills)

```bash
git clone https://github.com/Brookfield-West-LTD/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/skills/* ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/Brookfield-West-LTD/claude-skills.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force claude-skills\skills\* "$env:USERPROFILE\.claude\skills\"
```

### Single skill

Copy just the folder you want, e.g.:

```bash
cp -r claude-skills/skills/cc-research ~/.claude/skills/
```

## Verify

Restart Claude Code (or run `/doctor`), then type `/` — the `cc-*` commands should appear.

## Updating

Pull the latest and re-copy:

```bash
cd claude-skills && git pull
cp -r skills/* ~/.claude/skills/
```
