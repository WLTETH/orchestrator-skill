# Orchestrator skill

## What it is

A Claude Code skill. You type `/orchestrator <goal>`. It plans the work and sends each task to a subagent. Each task goes to the cheapest model that can do it well.

## How it works

1. Refine. The orchestrator refines the goal only when it is vague or broad. A clear, small goal gets a short brief written by the orchestrator.
2. Plan. Small work gets a short plan. Large or unclear work goes to the `planner` agent.
3. Route. Each task goes to an agent by tier (see the table below).
4. Check. The orchestrator checks each report with `git diff --stat` and the task's "done when" check. A reviewer reads the full diff.
5. Report. The orchestrator gives you a short summary.

Run files go in `.claude/runs/<YYYYMMDD-HHMM>-<slug>/` in your project (`brief.md`, `plan.md`). The folder is kept out of git through `.git/info/exclude`.

## Agents and tiers

| Agent | Model (effort) | Role |
|---|---|---|
| prompt-refiner | sonnet (medium) | Vague or broad goals only. Writes brief.md |
| planner | opus (high) | Large or unclear work. Writes plan.md |
| worker-fast | haiku (low) | Searches, lookups, test and lint runs |
| worker | sonnet (medium) | Read-only analysis |
| implementer | sonnet (medium) | Routine code changes (default) |
| implementer-deep | opus (medium) | Failed at build, security-sensitive, or shared logic |
| designer-light | sonnet 5.5 (medium) | Routine UI work that follows an existing design |
| designer | opus (medium) | New visual direction, large redesigns, hard UI work |
| reviewer | sonnet (medium) | Review of routine diffs |
| reviewer-deep | opus (medium) | Review of risky or large diffs, security audits |

The orchestrator itself runs on Opus (medium effort).

Escalation rules:

- fast to analyse: if `worker-fast` cannot answer, the task goes to `worker`.
- build to build-deep: if `implementer` fails, the task goes to `implementer-deep`.
- light to deep design: `designer-light` hands over to `designer` when the task needs a new visual direction or it is unsure.
- light to deep review: `reviewer` hands over to `reviewer-deep` only when it is unsure or when it sees security-sensitive code or shared logic. The orchestrator picks `reviewer-deep` directly when a risk rule is met.

## How it saves tokens

1. Agents write their own files (brief, plan). The orchestrator does not re-type them.
2. Agent reports have a length limit. Agents do not paste diffs or file contents.
3. The refiner runs only for vague or broad goals.
4. Routine diffs go to `reviewer` (Sonnet). The Opus `reviewer-deep` is used only when a risk rule is met.
5. Long test and lint runs go to `worker-fast`. It returns pass or fail and the failing lines only.
6. The orchestrator runs at medium effort. The planner and the reviewer do the hard thinking.
7. Small tasks on the same files go into one brief, so files are read once.

## Requirements

- Claude Code with subagent support.
- Access to the Opus, Sonnet and Haiku models.

## Install

Clone the repo first:

```sh
git clone <repo-url>
cd orchestrator-skill
```

Warning: `cp` overwrites agents with the same names (`implementer`, `reviewer`, `worker`, and others). Back up your existing files first.

### (a) User-level (all projects)

```sh
mkdir -p ~/.claude/agents ~/.claude/skills
cp agents/*.md ~/.claude/agents/
cp -R skills/orchestrator ~/.claude/skills/
```

### (b) User-level with symlinks (easy updates)

With symlinks, `git pull` in the repo updates the installed files.

If you installed with (a) before, run `rm -r ~/.claude/skills/orchestrator` first.

```sh
mkdir -p ~/.claude/agents ~/.claude/skills
for f in "$PWD"/agents/*.md; do ln -sf "$f" ~/.claude/agents/; done
ln -sfn "$PWD/skills/orchestrator" ~/.claude/skills/orchestrator
```

### (c) Project-level (one project only)

Run this from the repo folder. Replace `<project>` with the path of your project.

```sh
mkdir -p <project>/.claude/agents <project>/.claude/skills
cp agents/*.md <project>/.claude/agents/
cp -R skills/orchestrator <project>/.claude/skills/
```

Then restart Claude Code, or start a new session.

## Usage

```
/orchestrator add a dark mode toggle to the settings page
```

The skill starts only when you type it. It has `disable-model-invocation` set, so Claude does not start it by itself.

The orchestrator does not commit, push or merge unless you ask it to.

## Optional: ui-smells design guide

The `designer` and `designer-light` agents use the `ui-smells` skill if it is installed. It works without it. The guide is not part of this repo. Source: https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb

## Change models

Edit `model:` and `effort:` in the frontmatter of the agent or skill file. Use the aliases `opus`, `sonnet` or `haiku`.

## Uninstall

User-level:

```bash
rm ~/.claude/agents/{prompt-refiner,planner,worker-fast,worker,implementer,implementer-deep,designer-light,designer,reviewer,reviewer-deep}.md
rm -r ~/.claude/skills/orchestrator
```

Project-level: run the same commands with `<project>/.claude/` in place of `~/.claude/`.

If you used symlinks, run `rm ~/.claude/skills/orchestrator` (no `-r`, no trailing slash). `rm -r` with a trailing slash deletes the skill folder in the repo.

## License

MIT. See `LICENSE`.
