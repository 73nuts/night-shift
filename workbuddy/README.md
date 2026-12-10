# Night Shift for WorkBuddy

A port of Night Shift to [WorkBuddy](https://www.workbuddy.cn) (Tencent's AI workbench). WorkBuddy reads the same `SKILL.md` format as Claude Code, so the research method, red lines and report structure carry over unchanged. Only the background runner changes: instead of `launchd` + `claude -p`, the skill schedules a one-off task with WorkBuddy's built-in automations (`automation_update`).

The skill text is in Chinese, since WorkBuddy's users mostly are.

## Install

```bash
cp -r night-shift/workbuddy/night-shift ~/.workbuddy/skills/night-shift
mkdir -p ~/reports/night-shift
```

Restart WorkBuddy, then type `/night-shift` in a task.

## How it runs

1. The skill asks four things: the question, its scope, what you are working on (for the report's relevance section), and when to run (now, or at a set time).
2. It writes a self-contained task file to `~/reports/night-shift/prompts/`, because the scheduled run starts a fresh conversation with none of this one's context.
3. "Now" runs inline. "Scheduled" creates a once-only automation that reads the task file at the set time and writes the report to `~/reports/night-shift/`.

Tested 2026-12-10: an automation scheduled for 17:30 fired on time and wrote a 37 KB report at 17:36; the state file moved from `scheduled` to `done`.

## Know before you use it

Scheduled automations run with nobody there to approve tool calls, and WorkBuddy creates them with full access. The safety comes from the task file: it forbids deleting files and limits writes to `~/reports/night-shift/`. Read the task file before the run if that matters to you.
