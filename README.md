# claude-code-notify-marker

> Marker file plugin for Claude Code - create files when events occur.

A plugin for [Claude Code](https://code.claude.com) that creates marker files when specific events occur. Useful for external monitoring scripts to detect when the AI needs attention (e.g. when running Claude Code in a container where native OS notifications cannot be triggered).

This project is the Claude Code sibling of [pi-notify-marker](https://github.com/arcanemachine/pi-notify-marker) (for the Pi coding agent) and [opencode-notify-marker](https://github.com/arcanemachine/opencode-notify-marker) (for OpenCode).

## Why This Exists

So that you can run Claude Code in a container, and still have a means of getting OS notifications on the host.

## How It Works

Claude Code [hooks](https://code.claude.com/docs/en/hooks) run a small bundled script (`bin/create-marker.sh`) when certain events occur. The script writes a marker file into a configurable directory.

The included script `./watch-and-notify.sh` watches the marker directory and sends Linux OS notifications (via `notify-send`) when files are created. It automatically deletes the marker file after showing the notification.

Each marker file's first line is the originating session's label — its Claude Code session name, or its session id if unnamed — which the watcher shows in the notification (`Session: ...`) so you can tell which session fired. `NOTIFICATION` and ping (`PING*`) markers may add a message as a second line, shown as `Message: ...`.

### Supported Events

| Event          | Hook           | Marker File    | Description                          |
| -------------- | -------------- | -------------- | ------------------------------------ |
| Agent done     | `Stop`         | `AGENT_DONE`   | Claude finished responding           |
| Needs input    | `Notification` | `NOTIFICATION` | Claude needs you: a permission prompt or a question (not the idle reminder after a stop) |

## Installation

### From GitHub (Recommended)

In Claude Code, install the plugin from this repo:

```
/plugin install https://github.com/arcanemachine/claude-code-notify-marker.git
```

### From Local Clone (development)

```bash
git clone https://github.com/arcanemachine/claude-code-notify-marker.git
claude --plugin-dir /path/to/claude-code-notify-marker
```

Use the `/hooks` command inside Claude Code to confirm the hooks registered.

## Usage

If you want desktop notifications when the agent finishes or needs attention:

1. Start Claude Code in the container (with the plugin installed), enabling it
   for the session — see [Enabling](#enabling-opt-in).

2. Run `watch-and-notify.sh` from the host.

## Enabling (opt-in)

The plugin is **opt-in**: even when installed, it writes nothing unless
`CC_NOTIFY_MARKER_DIR` is set to a marker directory. This lets you keep it
installed everywhere but only emit markers in the sessions you choose.

```bash
# Enable for a session by pointing it at a marker directory
CC_NOTIFY_MARKER_DIR="/path/to/some/dir" claude

# Run the watcher on the host, pointing at the same directory (e.g. a volume mount)
CC_NOTIFY_MARKER_WATCH_DIR="/path/to/some/dir" ./watch-and-notify.sh
```

If `CC_NOTIFY_MARKER_DIR` is unset/empty or set to a falsey value (`0`, `false`,
`off`, `no`), the plugin stays inert for that session. There is no built-in
default on the plugin side — enabling is always explicit. Prefer absolute paths,
and make sure Claude Code and the watcher resolve to the same directory.

(The watcher's `CC_NOTIFY_MARKER_WATCH_DIR` still defaults to
`/tmp/cc-notify-marker-files` if you don't set it.)

### Persisting the config

Typing the env var on every launch is tedious. To enable the plugin for **every
session in a project**, put it in that project's `.claude/settings.json`
(or `.claude/settings.local.json` to keep it out of git; or `~/.claude/settings.json`
for all projects):

```json
{
  "env": {
    "CC_NOTIFY_MARKER_DIR": "/path/to/some/dir"
  }
}
```

This is the **default-active** workflow: every session emits, and you mute the
ones you don't want with `/notify-marker:pause`.

Settings `env` is read at **launch**, so after editing it you must **restart**
Claude Code — `/reload-plugins` does not re-read env.

## Pausing a single session

To mute markers for the **current** session only, without affecting other
sessions and without restarting, use the bundled slash commands:

| Command                  | Effect                                                    |
| ------------------------ | --------------------------------------------------------- |
| `/notify-marker:pause`   | Stop emitting markers for this session                    |
| `/notify-marker:unpause` | Resume emitting markers for this session                  |
| `/notify-marker:status`  | Report this session's state (`active`/`paused`/`disabled`) |

These record the session's id (`CLAUDE_CODE_SESSION_ID`) in `.paused-sessions` /
`.active-sessions` files inside the marker directory; `create-marker.sh` honors
them. The watcher ignores dotfiles, so this state is never treated as an event.
A `SessionEnd` hook drops the session's entries on exit, so these files don't
accumulate stale ids.

Marker files are named `<EVENT>.<unique-suffix>` so simultaneous events from
different sessions never clobber each other; the watcher shows just `<EVENT>`.

### Paused by default (opt-in per session)

By default a session emits unless explicitly paused. To flip it — keep the
plugin enabled everywhere but have sessions stay silent until you opt them in —
set `CC_NOTIFY_MARKER_PAUSED_BY_DEFAULT` to a truthy value (`1`/`true`/`yes`/`on`):

```bash
CC_NOTIFY_MARKER_DIR="/path/to/some/dir" \
  CC_NOTIFY_MARKER_PAUSED_BY_DEFAULT=1 claude
```

Or persist the **default-paused** workflow in settings (alongside the marker
dir — both are needed, since the dir is what enables the plugin at all):

```json
{
  "env": {
    "CC_NOTIFY_MARKER_DIR": "/path/to/some/dir",
    "CC_NOTIFY_MARKER_PAUSED_BY_DEFAULT": "1"
  }
}
```

Now every session is silent until you run `/notify-marker:unpause`, and
`/notify-marker:pause` returns it to silent. (An explicit pause/unpause always
overrides the default.) As with any `env` change, restart Claude Code to apply.

## Ping (ignores pause)

Pausing silences routine `AGENT_DONE`/`NOTIFICATION` markers, but you can still
ask the agent for a ping. Run `/notify-marker:ping`, optionally with
instructions for when and what:

```
/notify-marker:ping
/notify-marker:ping in 10 seconds with the message "build finished"
```

With no arguments the agent pings right away with the message `ping`. An agent may
call the skill itself, but its description tells it to ping only when the user
asks, never on its own.

The skill runs `bin/notify-marker-ping`, which writes a `PING` marker
**regardless of pause state** (it still requires `CC_NOTIFY_MARKER_DIR`):

```bash
notify-marker-ping "build finished"
```

The marker's first line is the session label and the optional second line is
the message; the watcher shows it as `Message:` in the notification.
A message longer than `CC_NOTIFY_MARKER_PING_MAX` characters (default `255`) is
rejected: nothing is sent, and the script exits 2 with an error naming the limit,
so the agent can shorten the message and try again. `notify-marker-ping --max` prints the
limit; the skill reads it as it loads, so the agent knows it before writing.

To also hear pings, start the watcher with `CC_NOTIFY_MARKER_SPEAK_PING=1`. It
says "ping from <session> with message <message>" with `spd-say`, or `espeak-ng` if
`spd-say` is missing. If neither is installed, the watcher says so at startup
(in its output and as a notification) and shows pings without speech. Other
events are never spoken.

```bash
CC_NOTIFY_MARKER_SPEAK_PING=1 ./watch-and-notify.sh
```

For a quiet ping (shown, never spoken), start the ping's instructions with
`quiet`, `-q` or `--quiet`, e.g. `/notify-marker:ping quiet build done`. The
script's `-q`/`--quiet` flag writes a `PING_QUIET` marker instead of `PING`.

A ping from the skill is permanent by default: the notification stays until you
dismiss it. For a brief ping, which goes away on its own, start the instructions
with `brief`, `-b` or `--brief`, e.g. `/notify-marker:ping brief deploy done`.
The skill passes the script's `-p`/`--permanent` flag unless the ping is brief.
The flag adds `_PERMANENT` to the event (`PING_PERMANENT`, or
`PING_QUIET_PERMANENT` with `--quiet`). The watcher sends it with no timeout
(`-t 0`) and critical urgency, because some notification servers (GNOME's)
ignore the timeout and keep only critical notifications on screen. The script
alone is brief unless it gets the flag.

The script then waits up to `CC_NOTIFY_MARKER_PING_WAIT` seconds (default `2`)
for the watcher to consume the marker. It prints `ping delivered` (exit 0), or
`ping NOT picked up` (exit 3, marker removed) when no watcher is running, so the
agent can tell you the ping did not arrive.
