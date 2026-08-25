# Configuration Reference

Pizarra 1.2.0 uses INI files for the hub, Tiza clients and endpoint daemons,
and pzweb. Public examples live under
[`conf/`](https://github.com/garacil/pizarra/tree/main/conf); real files contain
credentials and operational paths and must remain outside version control.

> This page is an operator-oriented map. The
> [versioned configuration document](https://github.com/garacil/pizarra/blob/main/docs/configuration.md)
> and the 1.2.0 source are authoritative for parsing and validation.

## Safe configuration rules

1. Use an explicit absolute `--config` path in services and automation.
2. Give every identity a different, long random credential.
3. Never reuse the master credential as a team credential.
4. Keep real configuration owner-readable only and outside the source tree.
5. Use explicit loopback or private listener addresses, not wildcard defaults.
6. Treat every `launch` value as executable shell code.
7. Back up the hub INI and complete store as one recovery domain.
8. Read [[Security Model]] before allowing any non-loopback connection.

The examples below use placeholders and synthetic paths. They are not ready to
run until every placeholder has been replaced.

## File selection and identity

Use explicit paths:

~~~sh
pizarra --config /etc/pizarra/pizarra.conf
tiza --config /etc/tiza/tiza.conf <command>
tiza daemon --config /etc/tiza/tiza.conf
pzweb --config /etc/pzweb/pzweb.conf
~~~

Without an explicit path, `pizarra` and `tiza` check their respective
`PIZARRA_CONF` or `TIZA_CONF` variable, then the user configuration directory,
`/etc/pizarra`, `./conf`, and the current directory. An explicitly requested
path—or an explicitly selected environment path—that is missing fails closed;
the program does not fall back to another identity.

pzweb defaults to `conf/pzweb.conf` when no `--config` argument is supplied.
Use an explicit path in every deployed service.

For Tiza, `[pizarra] self` is the network identity. A normal `--from` argument
does not override it. Use a separate file for every identity on a multi-team
host.

## Hub configuration: `pizarra.conf`

### `[server]`

| Key | Default | Meaning |
|---|---:|---|
| `listen` | `127.0.0.1` | Exact hub listener address |
| `port` | `7010` | Native bus TCP port |
| `secret` | empty | Required master credential |
| `master_console_only` | `off` | Restrict the master credential to `console` |
| `header` | `short` | Delivery envelope mode: `short` or `full` |
| `releases` | empty | Directory of published endpoint-update artifacts |
| `alarm_max` | `3` | Block alarms per episode, clamped to 1–5 |
| `alarm_every` | `180` | Seconds between alarms, minimum 15 |
| `group_idle_dwell` | `120` | Seconds before a group idle action, minimum 15 |

Enable `master_console_only` only after every normal team and daemon uses an
appropriate bound credential. Enabling it during a migration can reject traffic
that still relies on the master credential.

Minimal loopback foundation:

~~~ini
[server]
listen = 127.0.0.1
port = 7010
secret = <unique-master-secret>
master_console_only = on
header = short

[log]
path = /var/log/pizarra/pizarra.log

[store]
dir = /var/lib/pizarra
~~~

Create those private directories with the ownership and permissions of the
dedicated hub account before starting the service.

### `[header]`

These keys control the contextual envelope constructed by the hub:

| Key | Default | Meaning or values |
|---|---:|---|
| `style` | `on` | Include the receiving team's style instruction |
| `orders` | `on` | Include the wait-for-orders rule where applicable |
| `tasks` | `on` | Include an actionable-task pointer and count |
| `teams` | `on` | Include the team-directory command pointer |
| `group` | `own` | `own` or `off` |
| `project` | `off` | Include global project prompt and context |
| `subs` | `off` | Include subordinate and delegation details |
| `shared` | `on` | Include shared-file paths and instructions |
| `workflow` | `on` | Include active workflow responsibilities |
| `manual` | `first` | `first`, `always`, or `off` |
| `note` | empty | Standing instruction delivered to every team |

Boolean values accept `on/off`, `1/0`, `true/false`, and `yes/no`.
Header settings affect presentation and context; they do not alter message
authorization or durable content.

### `[log]`, `[store]`, `[shared]`, and `[prompts]`

~~~ini
[log]
path = /var/log/pizarra/pizarra.log

[store]
dir = /var/lib/pizarra

[shared]
dir = /srv/pizarra/shared

[prompts]
global = Verify work before reporting completion.
# global_file = prompts/project.txt
~~~

- `store.dir` defaults beside the hub configuration and must be writable.
- `shared.dir` is optional. The hub creates a flat directory for every team and
  `console`, plus a startup guide in the exchange root.
- A relative `global_file` is resolved from the configuration directory.
- `global_file` takes precedence over inline `global`.
- Logs, prompts, messages, tasks, workflow evidence, and shared files may all
  contain sensitive text.

### `[team:N]`

`N` is the stable numeric team ID.

| Key | Meaning |
|---|---|
| `name` | Required addressable name |
| `speciality` | Short routing description |
| `prompt` / `prompt_file` | Per-team instruction; file form wins |
| `parent` | Parent in the validated hierarchy |
| `project` | Direct project label |
| `secret` | Unique credential bound to this team |
| `delegate` | Comma-separated administrative families |
| `host` | Remote push address, optionally with a port |
| `dial` | Enable reverse-dial delivery |
| `tmux_session` | Local terminal name; `-` means inbox-only |
| `launch` | Trusted command used to create a missing local session |
| `workdir` | Session working directory |
| `user` | Operating-system account for the local session |
| `slave` | Read-only subordinate restricted to its parent |
| `hold_when_blocked` | Hold delivery after a reliable blocked report |

Names begin with an alphanumeric character and otherwise use letters, digits,
dot, underscore, or hyphen. Parent links are checked for missing records and
cycles.

Delivery precedence is exact:

1. `dial = on` selects reverse dial;
2. otherwise a non-empty `host` selects remote push;
3. otherwise a configured `tmux_session` selects local delivery;
4. otherwise delivery is inbox-only.

Local and inbox-only examples:

~~~ini
[team:1]
name = builder
speciality = Builds and verifies assigned changes
secret = <unique-builder-secret>
parent = planner
tmux_session = pizarra-builder
launch = <trusted-interactive-command>
workdir = /srv/atlas/gateway

[team:90]
name = pzweb
speciality = Private operational web console
secret = <unique-web-secret>
tmux_session = -
delegate = team, group, project, app, task, workflow, watch, backup, update, header
~~~

The available delegation families are:

~~~text
team group project app task workflow watch backup update header
~~~

`watch`, `backup`, `update`, and `header` have especially broad visibility or
side effects. Delegate them deliberately. See [[Organization Model]].

### `[group:NAME]`

| Key | Meaning |
|---|---|
| `members` | Comma- or space-separated team names |
| `excluded` | Members skipped only by `@group` fan-out |
| `boss` | Group administrator and escalation target |
| `project` | Project label inherited by members and workflows |
| `header` | Standing group instruction |
| `on_idle` | `off`, `boss`, `all`, or explicit recipients |
| `on_idle_msg` | Message sent after the whole group remains idle |
| `on_idle_from` | Identity used to send that message |
| `on_idle_reply` | Reply identity advertised to recipients |
| `on_block` | `alarm` or `log` handling for detected blocks |

~~~ini
[group:release]
members = planner, builder, tester, reviewer
boss = planner
project = atlas
excluded =
on_idle = boss
on_idle_msg = Review the release queue and assign the next verified action.
on_block = alarm
~~~

Excluded teams remain members for organization, authority, project, and
workflow purposes. Only the group broadcast omits them.

### `[project:NAME]`

~~~ini
[project:atlas]
boss = planner
~~~

A project currently records its name and administrator. Teams and groups may
carry project labels; applications use explicit many-to-many project relations
with a role per relation.

### `[app:NAME]`

| Key | Meaning |
|---|---|
| `team` | One responsible team, or `-` |
| `repo` | Repository URL or path |
| `path` | Runtime or source location |
| `purpose` | One-line purpose |
| `detail` | Longer description |
| `projects` | Relation list maintained by runtime operations |

Application manuals, relation roles, and history live in hub state rather than
inline in the INI.

## Endpoint configuration: `tiza.conf`

### `[pizarra]`

| Key | Default | Meaning |
|---|---:|---|
| `host` | `127.0.0.1` | Hub address |
| `port` | `7010` | Hub port |
| `secret` | empty | Credential presented to the hub |
| `self` | empty | Required network identity |

~~~ini
[pizarra]
host = 127.0.0.1
port = 7010
secret = <unique-builder-secret>
self = builder
~~~

Use the bound team's credential, not the master credential, for a normal
endpoint.

### `[daemon]`

| Key | Default | Meaning |
|---|---:|---|
| `listen` | `0.0.0.0` | Push listener; override with an explicit private address |
| `port` | `7011` | Push-delivery port |
| `secret` | `[pizarra] secret` | Credential accepted from the hub in push mode |
| `dial` | `off` | Maintain an outbound reverse channel |
| `keepalive` | `60` | Reverse-channel keepalive seconds; minimum 5 |
| `state` | `<config>.state` | Durable per-team delivery receipt path |
| `autoupdate` | `off` | Install a newer published endpoint automatically |
| `update_path` | `/usr/local/bin/tiza` | Installed endpoint binary |
| `update_sudo` | `off` | Use privilege elevation for installation |
| `update_fpc` | `fpc` | Compiler for source-fallback updates |

The receipt-state directory must be writable and durable. Without that state, a
daemon restart can cause a previously injected delivery to be injected again.

Direct push currently requires the daemon's secret to match the hub master
credential. Reverse dial uses the bound team credential and is the preferred
remote mode when the master must remain on the control host.

~~~ini
[pizarra]
host = 10.20.0.10
port = 7010
secret = <unique-reviewer-secret>
self = reviewer

[daemon]
dial = on
keepalive = 60
state = /var/lib/tiza/reviewer-receipts.state
autoupdate = off
~~~

The address above is synthetic. Protect any cross-host path with an independent
encrypted network boundary.

### `[session:TEAM]`

| Key | Meaning |
|---|---|
| `tmux_session` | Delivery target; defaults to `team-TEAM` |
| `launch` | Trusted command used to create a missing session |
| `workdir` | Session working directory |
| `user` | Operating-system account for the session |
| `activity` | Enable terminal-pane activity sampling |
| `idle_match` | Additional `|`-separated idle markers |
| `block_match` | Additional `|`-separated blocked markers |
| `hint` | Optional explicit activity-state file |
| `auto_enter` | Accept a detected prompt's highlighted default; off by default |

~~~ini
[session:reviewer]
tmux_session = pizarra-reviewer
launch = <trusted-interactive-command>
workdir = /srv/atlas/review
activity = off
auto_enter = off
~~~

Activity classification is observational and may be heuristic. `auto_enter`
changes the terminal by pressing Enter; enable it only for a fully understood,
isolated session.

## Web configuration: `pzweb.conf`

pzweb refuses to bind its HTTP socket until its complete startup contract has
passed. The configuration must be a regular file, have no symlink in its path,
and have permissions exactly `0600`.

### `[pizarra]`

The keys `host`, `port`, `secret`, and `self` select a team-bound hub identity.
Startup proves that the credential:

- is bound to the configured `self`;
- cannot impersonate `console`; and
- has all ten administrative families required by the web console.

### `[web]`

| Key | Default | Meaning |
|---|---:|---|
| `listen` | `127.0.0.1` | Exact, non-wildcard IPv4 listener |
| `port` | `7080` | HTTP port |
| `allow_from` | none | Required IPv4/CIDR admission list |
| `host` | none | Required exact HTTP `Host` authority |
| `origin` | none | Required mutation origin: `http://` plus `host` |
| `static` | `web/apps` | Bundled frontend directory |
| `shared` | empty | Optional shared-file root |
| `user` | none | Required Basic-authentication username; no colon |
| `password_sha256` | none | Required lowercase 64-hex SHA-256 digest |

~~~ini
[pizarra]
host = 127.0.0.1
port = 7010
secret = <unique-web-secret>
self = pzweb

[web]
listen = 127.0.0.1
port = 7080
allow_from = 127.0.0.1
host = 127.0.0.1:7080
origin = http://127.0.0.1:7080
static = /usr/local/share/pizarra/web/apps
user = operator
password_sha256 = <64-lowercase-hex-digest>
~~~

Generate the digest without echoing the password or placing it in shell
history:

~~~bash
read -r -s -p 'Password: ' PZWEB_PASSWORD
printf '\n'
printf '%s' "$PZWEB_PASSWORD" | sha256sum | cut -d' ' -f1
unset PZWEB_PASSWORD
~~~

`origin` must exactly describe the cleartext authority in `host`. The listener
and admission model are IPv4-only, and the server is not proxy-aware. Static
and optional shared paths must already exist and have no symlink component.
Read [[Web Console]] and [[Web API]] before changing this perimeter.

## Runtime edits and persistence

Authorized commands can modify teams, groups, projects, applications, header
settings, tasks, and workflows. Organization changes persist back to the hub
INI and are mirrored into SQLite history. The first runtime organization write
saves the original file because a machine-written replacement does not preserve
comments.

Do not edit live JSON or SQLite store files. Keep the declarative INI and whole
store under the same backup policy. The built-in backup contains credentials;
see [[Backup Restore and Updates]] for its exact coverage and exclusions.

## Validation checklist

- [ ] Every placeholder was replaced with a unique, high-entropy value.
- [ ] The master and every team credential are different.
- [ ] Each Tiza file has the intended `self` identity.
- [ ] Each team resolves to exactly one delivery mode.
- [ ] Parent links and group members name existing teams.
- [ ] Every `launch`, `workdir`, and operating-system account was reviewed.
- [ ] Daemon receipt state is private, writable, and durable.
- [ ] Non-loopback listeners are explicit and firewalled.
- [ ] pzweb has mode `0600`, exact `allow_from`, `host`, and `origin`, and a
  dedicated fully delegated team credential.
- [ ] The hub configuration and complete store are backed up together.

## Canonical references

- [Configuration](https://github.com/garacil/pizarra/blob/main/docs/configuration.md)
- [Quick start](https://github.com/garacil/pizarra/blob/main/docs/quickstart.md)
- [Security model](https://github.com/garacil/pizarra/blob/main/docs/security.md)
- [Public examples](https://github.com/garacil/pizarra/tree/main/conf)
- [[Organization Model]]
- [[Deployment Topologies]]
- [[Security Model]]
