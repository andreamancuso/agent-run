# agent-run

Runs a long command in its own tmux session, so a person can watch it live and read-only while an agent waits for it
and reads its log. It's built for Claude Code but works with any agent that has a shell, or by hand. It's one POSIX
`sh` script, and its only dependency is tmux.

It solves several problems at once:

- the run survives the agent's tool timeout and the agent's own session;
- you can follow it live from another terminal or machine, and a key press can't interrupt it;
- the agent waits for it without polling, then reads a clean log and the real exit code.

## Install

### As a Claude Code plugin

```
/plugin marketplace add andreamancuso/agent-run
/plugin install agent-run@agent-run
```

This adds the `agent-run` skill. Claude reaches for it on its own when a command is long (builds, test suites,
training, deploys) or when you ask to watch a run, and calls the script bundled with the plugin.

### On its own

```sh
git clone https://github.com/andreamancuso/agent-run.git
ln -s "$PWD/agent-run/agent-run" ~/.local/bin/agent-run
```

Either way, it needs `tmux`. `agent-run watch` with no name also needs `watch` (procps).

## Commands

```sh
agent-run start <name> <command...>   # run it in tmux session <name>; prints the watch command and the log path
agent-run wait  <name> [minutes]      # wait for it to end (60 minutes by default); exits with its exit code,
                                      # 124 when it is still running at the deadline, 3 when its session vanished
agent-run status [<name>]             # running, finished with its exit code, or gone without one
agent-run tail  <name> [lines]        # the end of its log, terminal escapes removed
agent-run stop  <name>                # end it and close its session
agent-run watch [<name>]              # a read-only view of one run, or the list of runs (what a web view runs)
```

The command is a shell command line, run by `sh`. For anything longer than a line, write a script and start that.

## Watching a run

From a terminal on the machine, or from any machine with ssh access, read-only:

```sh
ssh -t you@host tmux attach -r -t <name>
```

`start` prints this command with the right host. Detach with `Ctrl-b` then `d`, and the run carries on.

A run's window is fixed at 220x50, so a viewer never changes how its output wraps. A narrower view shows part of it.

## What it keeps

In `~/.local/state/agent-run` (or `$XDG_STATE_HOME/agent-run`, or `$AGENT_RUN_DIR`), per run name:

- `<name>.sh`: the command, with the time it started;
- `<name>.log`: everything the terminal showed, escapes included (`tail` removes them);
- `<name>.exit`: empty while it runs, then its exit code (`stopped` after `stop`).

The session stays open for a day after the command ends, showing its last screen and an
`== agent-run <name> ended with exit code <n>` line. Starting a finished name again replaces it. Starting a running
one is refused. Nothing is ever deleted: old logs stay until you remove them.

## Configuration

| Variable            | Default                                 | What it sets                                          |
| ------------------- | --------------------------------------- | ----------------------------------------------------- |
| `AGENT_RUN_DIR`     | `${XDG_STATE_HOME:-~/.local/state}/agent-run` | where runs are kept                             |
| `AGENT_RUN_HOST`    | `$(whoami)@$(hostname -f)`              | the `user@host` in the printed ssh watch command      |
| `AGENT_RUN_WEB_URL` | unset                                   | base URL of a web view; when set, links to it are printed |
| `AGENT_RUN_CONFIG`  | `${XDG_CONFIG_HOME:-~/.config}/agent-run/config` | the config file                              |

Set these in the environment, or as `VAR=value` lines in the config file, which is plain `sh`. A config file also
reaches non-interactive ssh, systemd units and agents' shells, which may not read your shell profile. Exported
variables take precedence over the file. For example:

```sh
# ~/.config/agent-run/config
AGENT_RUN_DIR=$HOME/runs
AGENT_RUN_HOST=me@workstation.tailnet.ts.net
AGENT_RUN_WEB_URL=http://workstation.tailnet.ts.net:7682
```

Non-interactive ssh often doesn't put `~/.local/bin` on the path, so call the script by its full path from there.

## Optional: a read-only browser view

[ttyd](https://github.com/tsl0922/ttyd) can serve `agent-run watch` as a web page.
`http://host:7682/?arg=<name>` then shows one run, and `http://host:7682/` shows the list of runs, refreshed every
five seconds:

```sh
ttyd -R -i tailscale0 -p 7682 -a -t titleFixed=agent-run /path/to/agent-run watch
```

- `-R` makes the page read-only.
- `-a` lets `?arg=` pick the run.
- `-i` binds it to one interface.

The page has **no password**. Bind it to a private network interface, such as Tailscale, NetBird, WireGuard, or `lo`
behind an ssh tunnel, never to a public one.
[`plugins/agent-run/examples/agent-run-web.service`](plugins/agent-run/examples/agent-run-web.service) is a systemd
user unit for it. With `loginctl enable-linger` it starts at boot. Set `AGENT_RUN_WEB_URL` so `start` prints the page's
link.

## Layout

The script lives at `plugins/agent-run/skills/agent-run/agent-run`, beside the skill that uses it, because a plugin
install copies only the plugin's directory. `./agent-run` at the top of the repository is a symlink to it.

## License

MIT, see [LICENSE](LICENSE).
