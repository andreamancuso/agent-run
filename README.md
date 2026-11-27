# agent-run

Runs a long command in its own tmux session on this machine, so that a person can watch it live while an agent
(Claude Code, or anything else on ssh) waits for it and reads its log. Local tool, not committed anywhere yet.

## Watching a run

From any machine with ssh access, read-only (a key press cannot interrupt the run):

```sh
ssh -t andrea@legion-ubuntu.netbird.cloud tmux attach -r -t <name>
```

Detach with `Ctrl-b` then `d`; the run carries on. `agent-run status` lists every run and whether it ended.

Or in a browser on any NetBird peer: <http://legion-ubuntu.netbird.cloud:7682/?arg=NAME> for one run, or
<http://legion-ubuntu.netbird.cloud:7682/> for the list of runs, refreshed every five seconds. The page is
read-only and has no password: it listens on the NetBird interface `wt0` alone, so only NetBird peers reach it, and
the tunnel encrypts it. It is served by the user service `agent-run-web.service`
(`~/.config/systemd/user/agent-run-web.service`: ttyd with `-R -i wt0 -p 7682 -a`, running `agent-run watch`), which
starts at boot because lingering is on: `systemctl --user status agent-run-web`.

A run's window is fixed at 220x50, so a viewer never changes how its output wraps; a narrower view shows part of it.

## Commands

```sh
agent-run start <name> <command...>   # run it in tmux session <name>; prints the watch command and the log path
agent-run wait  <name> [minutes]      # wait for it to end (60 minutes by default); exits with its exit code,
                                      # 124 when it is still running at the deadline
agent-run status [<name>]             # running, finished with its exit code, or gone without one
agent-run tail  <name> [lines]        # the end of its log, terminal escapes removed
agent-run stop  <name>                # end it and close its session
agent-run watch [<name>]              # a read-only view of one run, or the list of runs: what the web page runs
```

The command is a shell command line, run by `sh`. For anything longer than a line, write a script and start that.

## What it keeps

In `~/dev/agent-runs` (or `$AGENT_RUN_DIR`), per run name:

- `<name>.sh`: the command, with the time it started;
- `<name>.log`: everything the terminal showed, escapes included (`tail` removes them);
- `<name>.exit`: empty while it runs, then its exit code (`stopped` after `stop`).

The session stays open for a day after the command ends, showing its last screen and an
`== agent-run <name> ended with exit code <n>` line. Starting a finished name again replaces it; starting a running
one is refused. Nothing is ever deleted: old logs stay until removed by hand.

`agent-run` is linked from `~/.local/bin`, which non-interactive ssh does not put on the path: call it as
`~/dev/agent-run/agent-run` from ssh. The watch command names `legion-ubuntu.netbird.cloud`; set `AGENT_RUN_HOST` to
print another.
