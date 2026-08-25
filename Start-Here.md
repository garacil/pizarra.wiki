# Start Here

This guide creates a safe, loopback-only Pizarra 1.2.0 installation with one
managed team, a human terminal console, and an optional browser console. It is
the quickest path from source to a real autonomous workflow.

> Keep every listener on loopback until credentials, service accounts, terminal
> ownership, and the independent encrypted network boundary have been reviewed.

## 1. Install the prerequisites

You need a Unix-like host with:

- Free Pascal and its standard units;
- GNU Make and the platform C linker toolchain;
- <code>tmux</code> for managed terminal sessions; and
- a loadable SQLite 3 library for registry writes, audit history, and online
  backup.

Clone and build:

~~~sh
git clone https://github.com/garacil/pizarra.git
cd pizarra
./configure
make check
make
make test
~~~

The build produces <code>pizarra</code>, <code>tiza</code>, and
<code>pzweb</code> in the repository root. Compiler warnings are fatal.

Use <code>./configure --help</code> to select installation paths. The generated
<code>config.mk</code> contains build paths only and is ignored by Git.

## 2. Create private configuration

Copy the fail-closed examples and restrict their permissions:

~~~sh
install -m 600 conf/pizarra.conf.example conf/pizarra.conf
install -m 600 conf/tiza.conf.example conf/tiza.conf
install -m 600 conf/pzweb.conf.example conf/pzweb.conf
~~~

Generate unique, long random values for:

1. the hub master credential;
2. every team credential;
3. the dedicated pzweb team credential; and
4. the browser login password.

Never reuse the master credential as a team credential. Pizarra rejects empty,
duplicated, or master-equal team credentials at startup.

## 3. Configure a hub and one local team

Replace every placeholder and use absolute private paths:

~~~ini
[server]
listen = 127.0.0.1
port = 7010
secret = <master-secret>
master_console_only = on
header = short

[log]
path = /absolute/private/path/pizarra.log

[store]
dir = /absolute/private/path/store

[prompts]
global = Work through pizarra, report progress, and verify before completion.

[team:1]
name = builder
speciality = Implements and verifies assigned work
prompt = Report evidence and close completed tasks.
secret = <builder-secret>
tmux_session = pizarra-builder
launch = <interactive-terminal-program>
workdir = /absolute/path/to/the/project
~~~

The <code>launch</code> value is executed by a shell and must start an
interactive terminal program that accepts pasted input. Treat it as trusted
code. Omit the optional team <code>user</code> when the hub and session run
under the same operating-system account.

Inside the managed session, select a team-bound Tiza configuration:

~~~ini
[pizarra]
host = 127.0.0.1
port = 7010
secret = <builder-secret>
self = builder
~~~

Point the session at this file with <code>TIZA_CONF</code> or include that
environment assignment in the launch command. Identity comes from
<code>self</code>; an ordinary command-line sender label cannot override it.

## 4. Configure the human console

Use the master credential only for the console identity:

~~~ini
[pizarra]
host = 127.0.0.1
port = 7010
secret = <master-secret>
self = console
~~~

Start the hub and console in separate terminals:

~~~sh
./pizarra --config conf/pizarra.conf
./tiza --config conf/tiza.conf chat
~~~

The watchdog creates the declared <code>pizarra-builder</code> session when it
is absent.

Send useful work from chat:

~~~text
builder: Report your identity and current open tasks.
/task add builder Inspect the project and propose a verified first change
/task list open builder
/teams
/tree
~~~

The equivalent one-shot commands are:

~~~sh
./tiza --config conf/tiza.conf builder "Report your identity and current open tasks."
./tiza --config conf/tiza.conf task add builder "Inspect the project and propose a verified first change"
./tiza --config conf/tiza.conf task list open builder
~~~

## 5. Create a real cooperative workflow

First define an existing group with the intended members, then build a draft:

~~~sh
./tiza --config conf/tiza.conf wf create release-check release
./tiza --config conf/tiza.conf wf step release-check builder "Build candidate" --after 0 --eta 2h
./tiza --config conf/tiza.conf wf step release-check tester "Run system tests" --after 1 --eta 1h
./tiza --config conf/tiza.conf wf step release-check reviewer "Review security boundary" --after 1
./tiza --config conf/tiza.conf wf step release-check console "Approve publication" --after 2,3
./tiza --config conf/tiza.conf wf show release-check
./tiza --config conf/tiza.conf wf start release-check
~~~

Branches 2 and 3 activate together after step 1. Each active team-owned step
receives a linked task and an explicit start notice. The console gate waits for
both branches and receives a human notice without creating a task.

See [[Workflow Engine]] for evidence gates, error recovery, independent
verification, snapshots, undo, and exports.

## 6. Add the browser console

Create a dedicated inbox-only hub team:

~~~ini
[team:90]
name = pzweb
speciality = Private operational web console
secret = <unique-web-team-secret>
tmux_session = -
delegate = team, group, project, app, task, workflow, watch, backup, update, header
~~~

Configure pzweb with the same bound identity:

~~~ini
[pizarra]
host = 127.0.0.1
port = 7010
secret = <unique-web-team-secret>
self = pzweb

[web]
listen = 127.0.0.1
port = 7080
allow_from = 127.0.0.1
host = 127.0.0.1:7080
origin = http://127.0.0.1:7080
static = web/apps
user = operator
password_sha256 = <64-lowercase-hex-sha256-digest>
~~~

The configuration must be a regular, non-symlinked file with mode exactly
<code>0600</code>. Start the console and open its exact configured address:

~~~sh
chmod 600 conf/pzweb.conf
./pzweb --config conf/pzweb.conf
~~~

Read [[Web Console]] before changing the address, source allowlist, Host, or
Origin contract.

## 7. Verify the installation

~~~sh
./pizarra --version
./tiza --version
./pzweb --version
./tiza --config conf/tiza.conf ver
./tiza --config conf/tiza.conf fleet
./tiza --config conf/tiza.conf team list
./tiza --config conf/tiza.conf inbox --keep
~~~

Then test:

- one immediate delivery;
- one queued delivery while an endpoint is unavailable;
- exactly one terminal injection after reconnection;
- one task note and state transition;
- one branching workflow with a join;
- one explicit inbox acknowledgement; and
- browser startup and live activity on loopback.

## Where to go next

- Model the team: [[Organization Model]]
- Learn day-to-day commands: [[Tiza CLI and Console]]
- Understand durable delivery: [[Messaging and Inbox]]
- Deploy remote endpoints: [[Deployment Topologies]]
- Harden the installation: [[Security Model]]
- Operate backups and upgrades: [[Operations Runbook]]

The exhaustive versioned guide is
[docs/quickstart.md](https://github.com/garacil/pizarra/blob/main/docs/quickstart.md).
