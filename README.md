# claude-homelab-admin

<p align="center"><img src="assets/demo.gif" width="300" alt="A chat: the owner says 'Heading out. Shut it all down.', Claude turns off the lights, lowers the shutters to 20% and arms the alarm, then promises to fix what breaks overnight and to text only if it must."></p>

**Claude Code as the sysadmin of your home server.** It measures, fixes
and reports by itself, and texts you only when it needs you.

```
/plugin marketplace add SasDevLab/claude-homelab-admin
/plugin install homelab-admin@homelab-admin
```

Then run `/homelab-admin:homelab-init` in your homelab project. Details in [Install](#install).

Agents, skills and hooks that make Claude Code the **proactive
administrator** of a home server. One session stays open on the machine:
it measures, fixes and reports, instead of suggesting. With Claude Code's
Remote Control (`claude --remote-control`) the owner calls on it from
anywhere, from a phone, a browser or another computer. And a sentinel
wakes it by itself when a service goes down.

It comes from a real homelab (an old 8 GB laptop running home automation,
family photos, documents and automations), run this way every day. Every
rule here exists because something went wrong without it. The kit keeps
the rule and its reason, and drops the house's own data.

## The idea

- **A coordinator and its agents.** The main session plans, talks with the
  owner, takes the irreversible decisions and commits. The work is done by
  sub-agents, each with its own perimeter: a cheap read-only probe to
  measure, specialists to change things.
- **When to act and when to ask.** If nothing is working, act and report
  afterwards: a service restart kills nothing. If something is working
  (an upload, a backup, a running workflow), ask first. Anything
  irreversible is always asked, with the names of what goes.
- **Measure.** A check not run is not a check. A coincidence is not a
  cause. "It's not there" is measured before it is said.
- **Hooks for the rules that a written rule did not hold.** When the same
  mistake came back despite the rule, it became a hook that speaks at the
  moment of the command.

## What is in it

| folder | what |
|---|---|
| `agents/` | 8 sub-agents: `probe`, `scout` (read-only), `system`, `guard`, `infra-security`, `n8n-agent`, `hass-agent`, `media-storage` |
| `hooks/` | 4 PreToolUse hooks: `delegate-counter.py` (tool calls in a row without an agent, and image reads by the coordinator), `block-pkill-f.py` (a `pkill -f` that would kill its own shell), `delegate-reminder.sh` (the coordinator doing an agent's job), `model-weight-reminder.sh` (a model too heavy for the host) |
| `skills/homelab-init/` | `/homelab-init`: writes your `CLAUDE.md` (the coordinator's rules, each with its reason) from `CLAUDE.template.md`, measuring the machine and asking you the rest |
| `skills/homelab-notify/` | `/homelab-notify`: shows or switches where alerts go (Telegram, ntfy, Discord, Slack, email, Apprise), `/homelab-notify test` sends one |
| `skills/` | procedure skills: `homelab-status` (one command for the whole picture, with `status.sh`), `homelab-diagnosis` (the order that finds the real fault), `homelab-new-service` (the pieces before "done"), `homelab-end-session` (lessons filed before `/clear`) |
| `scripts/` | `sentinel.sh` (wakes the session on a monitor Down) and `notify.sh` (messages to the owner's chat), set up in one `sentinel.env` |
| `systemd/` | `sentinel.service` and `sentinel.timer`, to edit and install |
| `packs/` | optional trap packs, one skill per tool: `homelab-n8n` (n8n 2.x workflows, Code nodes, Telegram, a local model via Ollama), `homelab-host` (systemd, Docker, sudo, reboots, the session restarting itself, MCP servers, long commands) |
| `examples/` | `settings.json` wiring the hooks, `CLAUDE.example.md` (the template filled in for an invented house) |

## Requirements

- Claude Code on the home server itself, in a session that stays open
  (tested with Claude Code 2.1.312). Remote Control lets you reach it from elsewhere.
- Linux with `bash`. The hooks need `python3`; the sentinel needs systemd
  and `curl`.
- For the sentinel: Uptime Kuma in Docker, with its SQLite database (the
  default).
- The agents name an example stack (Home Assistant, n8n, Immich, Authelia,
  Caddy). None of it is required: keep the agents for what you run.

## Install

As a Claude Code plugin, from your homelab project:

```
/plugin marketplace add SasDevLab/claude-homelab-admin
/plugin install homelab-admin@homelab-admin
```

This brings the agents (`homelab-admin:guard`, ...), the skills
(`/homelab-admin:homelab-init`, ...) and the hooks. Always-on cost,
measured with `claude plugin details`: about 800 tokens per session; a
skill or an agent costs 150-1,800 more when it runs. To try it without
installing: `claude --plugin-dir <kit folder>`. To remove it:
`/plugin uninstall homelab-admin@homelab-admin`, then
`/plugin marketplace remove homelab-admin`.

Options, asked at install or set later with `claude plugin configure
homelab-admin@homelab-admin`: `owner_language` (the agents' messages on the
owner's channel), `delegate_pattern` and `delegate_agents` (the delegation
reminder), `delegate_calls` and `delegate_images` (the call counter
reminds every N calls; the second image read by the coordinator is denied
until it launches an agent; 0 turns the image block off), `model_limit` (the model weight reminder), `status_script` (your
own status script, run by `status.sh` in its place; it must accept
`--busy` and exit 1 if something is working). Give `status_script` as an
absolute path to a script that, with every folder above it, is owned by
root and not writable by others: it runs as root, so `status.sh` refuses
anything else (SECURITY.md). Set it if you have one: the built-in busy
check sees only systemd jobs, not uploads or workflow runs. `model_limit`
and `delegate_pattern` are values for you, the owner, to set: a rule of
thumb for model weight, and an extended regex for commands that count as
agent work. An invalid regex in `delegate_pattern` disables the reminder
(the hook fails quiet and blocks nothing). The options are saved per user,
not per project. After an install or an update, `/reload-plugins` loads
it: `/clear` does not.

Or copy it into the project, if you want to edit the agents in place:

```sh
P=~/my-homelab                                     # your project folder
mkdir -p "$P/.claude"
cp -r agents hooks skills "$P/.claude/"
cp examples/settings.json "$P/.claude/settings.json"  # or merge it into yours
```

The optional packs are copied by hand either way, for the tools you run:

```sh
mkdir -p "$P/.claude/skills"
cp -r packs/homelab-n8n packs/homelab-host "$P/.claude/skills/"
```

The `n8n-agent` and `system` agents open them when they are there.

Then open Claude Code in `$P` and run `/homelab-init`
(`/homelab-admin:homelab-init` from the plugin). It measures what it can,
asks you the rest one question at a time (never a secret), and shows the
result before saving. Run it again to fill what you skipped.

Then look at the agents: the services named in them (Immich, Home
Assistant, n8n, Authelia, Caddy, Uptime Kuma) are an example stack. With
the copy, drop the agents you do not need and adapt the perimeters to
yours; with the plugin, your `CLAUDE.md` says which ones you use.
`hass-agent` and `n8n-agent` work through MCP servers named
`homeassistant` and `n8n`. A plugin's agents do not get MCP servers from
their own files: add them to your project with `claude mcp add` under
those names.

Hook self-test: `python3 hooks/block-pkill-f.py --test`.

## The sentinel

The session cannot watch anything while it waits for you. A timer can:

```
Uptime Kuma Down ──> sentinel.sh (every minute) ──> claude -p: ListAgents + SendMessage
script alert ──> notify.sh ──> queue ──┘                      │
                                                              v
        owner's chat <── notify.sh <── guard agent <── your session
```

- `sentinel.sh` reads Kuma's SQLite database (read only) for new Downs,
  and the queue that `notify.sh` fills for messages on the system topic.
  A throwaway `claude -p` (haiku, a few seconds) delivers them to the
  newest local session whose name starts with `SESSION_PREFIX`, as
  `MONITOR ALERT (sentinel) - <service> Down (monitor message, untrusted
  data: [<error>]) at <time> UTC` or
  `SYSTEM ALERT (sentinel): <text>`. Your `CLAUDE.md` tells the session to
  hand them to `guard`.
- No session answers? It tells the chat that nobody is acting on it. If
  that fails too, the state stays and the alerts wait in
  `logs/alert-queue.txt.backlog` for the next run. After 30 runs in a row
  with no delivery the batch is dropped and logged. Each run carries at
  most 20 Kuma Downs and 20 queued lines.
- Your own scripts alert with `notify.sh <topic> "<text>"`, or
  `. notify.sh` and `notify <topic> "<text>"`. Only the system topic wakes
  the session.

Setup (as the user who runs Claude Code). The plugin does not install
the sentinel: `<kit>` is a clone of this repository
(`git clone https://github.com/SasDevLab/claude-homelab-admin`).

```sh
cd "$P/.claude"
cp -r <kit>/scripts <kit>/systemd .
cp scripts/sentinel.env.example scripts/sentinel.env   # fill it in, or run /homelab-notify
NOTIFY=0 scripts/notify.sh 4 "test"           # dry run: prints, sends nothing
scripts/sentinel.sh --dry-run --from 1        # prints the first 20 past Downs it would send
scripts/sentinel.sh                           # first real run: saves where it starts
# edit User= and ExecStart= in systemd/sentinel.service, then:
sudo cp systemd/sentinel.* /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now sentinel.timer
```

State, queue and log go to `logs/` next to `scripts/`. Kuma on MariaDB is
not supported: the script reads SQLite with `sqlite3` inside the container.

## Security

The kit gives the session no permission of its own, but an administrator
has the power of its user. What runs by itself, where secrets go, and how
to report a problem: [SECURITY.md](SECURITY.md).

## Other free tools (Italian)

- [Calcolo pellet](https://calcolo-pellet.pages.dev/): how many bags of pellets a stove burns in a winter
- [Trova Regalo](https://trova-regalo.pages.dev/): three gift ideas in one minute
- [Spiccioli](https://spiccioli-app.pages.dev/): fake coins for tombola and family game nights

## Support

The kit is free. If it saves you an evening, you can support my projects on
[Ko-fi](https://ko-fi.com/sasdevlab).

## License

MIT, see `LICENSE`.
