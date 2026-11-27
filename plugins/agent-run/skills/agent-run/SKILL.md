---
name: agent-run
description: Run a long command in its own tmux session, so it survives, a person can watch it live and read-only, and Claude waits for it in the background and reads its log. Use when a command may take more than a few minutes or could outlast the Bash tool's timeout (full builds, whole test suites, migrations, data jobs, model training, benchmarks, deploys), when the user wants to watch or follow a run, or when they ask to run something "in tmux", "in the background where I can see it", or with agent-run.
---

# agent-run

`agent-run` runs a shell command in a detached tmux session with a fixed 220x50 window. Everything it prints goes to a log, and its exit code is written when it ends. The user can attach read-only, so a key press can't interrupt the run, while you wait for it and read the log.

The script is at `${CLAUDE_SKILL_DIR}/agent-run`. Below it's written as `agent-run`; always call it by that full path.

## Before the first run
Check that tmux is installed with `command -v tmux`. If it's missing, tell the user and stop. Don't install it without asking.

## Run something
1. **Start it**: `agent-run start <name> <command...>`
   - The name is short, descriptive and unique: letters, digits, `.`, `_` and `-` (e.g. `build-release`, `tests-api-2`).
   - The command is one shell line, run by `sh` from the current directory. For anything longer, write a script, then start that (`agent-run start <name> ./script.sh` or `sh /abs/path.sh`). Use absolute paths when the working directory might matter.
   - Starting a name that is still running is refused. Pick another name rather than stopping someone else's run. Starting a finished name replaces it.
   - Tell the user the `watch:` line it prints, and the `web:` line when there is one, so they can follow the run.
2. **Wait for it in the background**: run `agent-run wait <name> <minutes>` with the Bash tool's `run_in_background: true`, so you're notified when it ends instead of polling. Choose minutes comfortably above the expected duration (default 60). Its exit status:
   - the command's own exit code (`0` = success);
   - `124`: still running at the deadline. Check progress with `tail`, then wait again or ask the user;
   - `3`: the session vanished without an exit code (killed from outside, or the machine rebooted);
   - `1`: it was stopped with `agent-run stop`.
3. **Read the output**: `agent-run tail <name> [lines]` prints the end of the log with terminal escapes removed (40 lines by default). Use it to check progress while it runs and to find the error when it fails. The full raw log is at the path `start` printed. Search it with grep rather than reading it whole.

## Other commands
- `agent-run status [<name>]`: every run (or one), as running, finished with its exit code, or gone.
- `agent-run stop <name>`: ends a run and closes its session. Only stop a run you started in this task, or one the user asks you to stop.

## Notes
- The session stays open for a day after the command ends, showing its last screen. Logs, scripts and exit codes are never deleted.
- The user configures where runs are kept and what host and URL are printed (`AGENT_RUN_DIR`, `AGENT_RUN_HOST`, `AGENT_RUN_WEB_URL`, or `~/.config/agent-run/config`). Don't change those settings unless asked. `agent-run help` shows the current values.
- For a quick command that finishes well within the Bash timeout and that nobody needs to watch, just run it directly.
