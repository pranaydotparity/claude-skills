# Claude Code Skills

Shared collection of reusable Claude Code skills for the team.

## Available Skills

| Skill | Description |
|---|---|
| [sentry-journeys](skills/sentry-journeys/SKILL.md) | Full Sentry integration + UX journey instrumentation for frontend apps (Next.js, React, Vue) |

## How to Use

### Option A: Copy to your user-level commands (available in all projects)

```bash
cp skills/sentry-journeys/SKILL.md ~/.claude/commands/sentry-journeys.md
```

Then run `/sentry-journeys` in any Claude Code session.

### Option B: Copy to a specific project (available to anyone who clones the repo)

```bash
mkdir -p <your-project>/.claude/commands
cp skills/sentry-journeys/SKILL.md <your-project>/.claude/commands/sentry-journeys.md
```

Then run `/sentry-journeys` in a Claude Code session within that project.

## Adding New Skills

1. Create a directory under `skills/` with the skill name
2. Add a `SKILL.md` file with the skill definition
3. Update this README's table
