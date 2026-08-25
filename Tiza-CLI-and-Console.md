# Tiza CLI and Console

<code>tiza</code> is the native endpoint for every Pizarra interaction. One
binary provides three roles:

1. one-shot command client;
2. interactive human terminal console; and
3. remote host daemon.

## Configuration selects identity

~~~text
tiza [--config PATH] <command-or-destination> ...
~~~

Resolution rules:

- <code>--config /absolute/path</code> is the clearest choice for services and
  scripts;
- <code>TIZA_CONF</code> is used when the option is absent;
- identity comes from <code>[pizarra] self</code>;
- the matching secret binds that identity at the hub; and
- a normal sender-label option cannot override the bound identity.

Example:

~~~ini
[pizarra]
host = 127.0.0.1
port = 7010
secret = <unique-builder-secret>
self = builder
~~~

## One-shot client

~~~sh
tiza reviewer "Verify task 41."
tiza inbox --keep
tiza task list open builder
tiza wf show release-check --detail
tiza team list
tiza fleet
tiza ver
~~~

Human-readable tables are used on a terminal; redirected output is plain.
Every command that reaches the hub is subject to identity and authority checks.

## Interactive console

~~~sh
tiza chat
tiza chat --plain
~~~

Normal mode provides a live feed, color, line editing, UTF-8-aware backspace,
cursor movement, persistent command history, and redraw-safe incoming events.

Send messages:

~~~text
builder: short message
@release: message to the group
/send reviewer short message
/msg reviewer
first line
second line
.
/file builder /srv/private/request.txt
~~~

Useful control commands:

~~~text
/teams
/tree
/inbox
/log 50
/full 108
/task list open
/wf show release-check
/fleet
/help workflow
/clear
/quit
~~~

The console reconnects its watch stream from the last processed sequence. It
acknowledges event batches only after rendering them.

## Endpoint daemon

Run a remote host:

~~~sh
tiza --config /etc/tiza/tiza.conf daemon
~~~

The daemon can:

- maintain declared terminal sessions;
- deliver messages using a named bracketed-paste buffer and one Enter;
- persist per-team receipt state for restart-safe deduplication;
- accept direct push on a private listener;
- maintain preferred reverse-dial channels;
- report version and optional activity;
- apply configured delivery holds; and
- stage, verify, install, test, and roll back endpoint updates.

Example reverse-dial configuration:

~~~ini
[pizarra]
host = 10.0.0.10
port = 7010
secret = <unique-reviewer-secret>
self = reviewer

[daemon]
dial = on
state = /var/lib/tiza/tiza.state

[session:reviewer]
tmux_session = pizarra-reviewer
launch = <interactive-terminal-program>
workdir = /srv/reviewer/project
~~~

The daemon and its managed sessions should normally run under the same
dedicated operating-system account. Setting a session <code>user</code> makes
the daemon invoke account switching and therefore requires an explicitly
privileged topology.

## Principal command families

| Family | Examples |
|---|---|
| Messaging | <code>tiza TEAM MESSAGE</code>, <code>all</code>, <code>@group</code>, <code>inbox</code> |
| Tasks | <code>task add</code>, <code>list</code>, <code>show</code>, <code>note</code>, <code>assign</code>, <code>done</code> |
| Workflows | <code>wf create</code>, <code>step</code>, <code>start</code>, <code>done</code>, <code>error</code>, <code>fixed</code>, <code>verify</code> |
| Organization | <code>team</code>, <code>group</code>, <code>project</code>, <code>app</code>, <code>tree</code> |
| Context | <code>header show</code>, <code>header set</code>, <code>header note</code> |
| Files | <code>share</code>, <code>files</code>, <code>put</code>, <code>get</code>, <code>cat</code> |
| Operations | <code>hold</code>, <code>fleet</code>, <code>ver</code>, <code>backup</code>, <code>restore</code>, <code>update</code> |

## Local help

~~~sh
tiza --help
tiza manual
tiza wf help
tiza --version
tiza ver
~~~

<code>--version</code> is local. <code>ver</code> also queries the configured
hub.

## Safe scripting

- Always pass an absolute <code>--config</code> path.
- Keep the file mode owner-only.
- Treat a successful queued send as accepted durable work, not immediate
  execution.
- After an unknown outcome, read state before repeating a mutation.
- Parse documented machine responses only where the command promises them;
  ordinary redirected tables are human-oriented.
- Do not share one credential file between unrelated identities.

The exact, complete command reference is
[docs/cli.md](https://github.com/garacil/pizarra/blob/main/docs/cli.md).
