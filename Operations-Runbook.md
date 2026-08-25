# Operations Runbook

Operate the hub configuration, store, logs, and databases as one security and
recovery domain. Endpoint daemons can restart independently; the hub retries
unacknowledged delivery.

## Install layout

Default installed files:

~~~text
/usr/local/bin/pizarra
/usr/local/bin/tiza
/usr/local/bin/pzweb
/usr/local/share/pizarra/web/apps/
~~~

Build and install:

~~~sh
./configure --prefix=/usr/local
make check
make
make test
sudo make install
~~~

Create the hub account and private directories using the tools appropriate for
your operating system:

~~~sh
sudo useradd --system --home-dir /var/lib/pizarra \
  --shell /usr/sbin/nologin pizarra
sudo install -d -m 0700 -o pizarra -g pizarra \
  /etc/pizarra /var/lib/pizarra /var/log/pizarra
sudo install -m 0600 -o pizarra -g pizarra \
  conf/pizarra.conf.example /etc/pizarra/pizarra.conf
~~~

Replace every placeholder before startup.

Use separate <code>tiza</code> and <code>pzweb</code> accounts and config
directories. Never grant them access to the hub master config, store, or hub
terminal server.

## Service supervision

Review every path, user, group, listener, and capability in the example units:

~~~sh
sudo install -m 0644 systemd/pizarra.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now pizarra.service
sudo systemctl status pizarra.service
~~~

The examples use <code>UMask=0077</code> and restart after failure.

Normal start order:

1. hub;
2. remote daemons;
3. pzweb;
4. human consoles.

Normal stop order reverses consumers before the hub when maintenance permits.

## Protocol-aware health

A listening socket alone is not a sufficient health check:

~~~sh
tiza ver
tiza fleet
tiza team list
tiza task list open
tiza wf list
~~~

Check:

- local and hub versions agree;
- reverse-dial endpoints are connected;
- queued delivery drains after reconnection;
- active team-owned workflow steps have linked tasks;
- SQLite registries are writable;
- pzweb passed startup capability validation; and
- no repeated gap, stall, or blocked-activity alarms exist.

## Warning signs

Investigate:

- persistent version mismatch;
- a dial team remaining offline;
- messages that remain queued after the endpoint returns;
- repeated explicit live-stream gaps;
- active team-owned workflow work without its task projection;
- recurring stalled-step reminders;
- SQLite degraded read-only registry mode;
- pzweb refusing startup;
- receipt-state write failure;
- low free space for journal, databases, snapshots, logs, or backups; and
- repeated unknown mutation outcomes.

Read current durable state before retrying a mutation with unknown outcome.

## Store inventory

~~~text
messages.jsonl        append-only live message journal
state.json            delivery and inbox cursors
tareas.json           task store
workflows.json        workflow state and notification outbox
wfhistory/            workflow pre-change snapshots
appdocs/              legacy migration/manual material when present
org.sqlite            organization and application registry
work.sqlite           task projection and audit state
apps.sqlite           compatibility and migration database
backups/              default backup destination
~~~

Never edit live files manually. JSON stores use temporary-write and atomic
rename. The journal is flushed before delivery. Registry changes may rewrite
the hub INI, so configuration and store belong in one backup domain.

Without SQLite, the bus, tasks, and workflows continue, but organization writes
become read-only and online full backup is unavailable.

## Respond to an unknown outcome

1. Do not repeat the command immediately.
2. Identify the affected durable surface.
3. Read it with <code>task show</code>, <code>wf show</code>, inbox/history,
   organization history, or fleet status.
4. Check the relevant hub log and durable history for the command, actor, and
   any sequence.
5. Retry only when state proves the mutation was not applied.
6. Record the incident when the ambiguity affected privileged work.

## Respond to a live-stream gap

1. Treat the stream projection as incomplete.
2. Stop using sequence continuity as evidence.
3. Reload durable history or current task/workflow/registry state.
4. Reconnect from the new confirmed cursor.
5. Investigate slow consumers, replay caps, queue pressure, or unavailable
   journal history.

## Credential rotation

1. Create and verify a backup.
2. Inventory every identity and delivery mode.
3. Rotate one unique team credential in hub and endpoint configuration.
4. Restart or reconnect that endpoint and verify messaging.
5. Repeat per team.
6. Rotate the pzweb team credential and restart pzweb.
7. Rotate the master last.
8. Restart every direct-push daemon that holds the master.
9. Create a new backup and retire old credential-bearing artifacts.

Never temporarily reuse the master as a team credential.

## Release rollout

~~~sh
make test
make publish
tiza fleet
tiza update reviewer
tiza fleet
tiza update all
~~~

Canary one remote endpoint before broad rollout. Hub and pzweb upgrades remain
ordinary operator-controlled installations.

## Daily, weekly, and release checks

**Daily**

- inspect fleet connectivity and queued delivery;
- review halted workflows and stalled active steps;
- check disk space and service status;
- investigate explicit gaps and SQLite degradation.

**Weekly**

- verify new backups;
- review delegated capability families;
- inspect executable launch values and account ownership;
- review completed and aborted workflow retention;
- confirm receipt-state paths remain writable.

**Before a release**

- build from a clean commit;
- run public build gates and the relevant isolated integration matrix;
- review configuration migrations;
- create and verify a backup;
- canary endpoint update;
- compare versions afterward;
- retain rollback and pre-restore material until verification completes.

See [[Backup Restore and Updates]], [[Testing and Release Validation]],
[[Security Model]], and the full
[operations guide](https://github.com/garacil/pizarra/blob/main/docs/operations.md).
