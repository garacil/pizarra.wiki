# Backup, Restore, and Updates

Pizarra treats backup, restore, and endpoint rollout as guarded operational
workflows. They reduce avoidable partial failure; they do not replace encrypted
storage, service supervision, or operator review.

## Create a hot backup

~~~sh
tiza backup /srv/secure-backups/pizarra
tiza backup verify /srv/secure-backups/pizarra/pizarra-<timestamp>
~~~

With no destination, the hub writes below <code>&lt;store&gt;/backups</code>.
A selected destination inside a Git worktree is rejected unless
<code>--force</code> is used. Do not make force routine policy.

The hub:

- uses the SQLite online-backup API for all three databases;
- copies journal, cursors, tasks, workflows, configuration, and retained
  top-level JSON state;
- records sizes and SHA-256 values in <code>MANIFEST</code>;
- assembles in a temporary directory;
- publishes only by final rename; and
- applies owner-only permissions.

## A backup is a credential bundle

Hub configuration and live credentials are included by design.

- encrypt backup storage;
- limit access to recovery operators;
- keep it outside the repository;
- keep it outside pzweb static assets;
- keep it outside shared exchange directories;
- verify after creation; and
- rehearse restore on an isolated host.

Verification checks manifest hashes, the presence of a readable master
credential, and SQLite file headers. It is not a complete SQLite integrity
check; isolated restore is stronger.

## Important exclusions

Built-in backup and restore do **not** include:

- <code>wfhistory/</code> workflow undo snapshots; or
- legacy <code>appdocs/</code> migration files.

Current application manuals are stored in the SQLite registry after migration,
but old migration inputs may still matter. If those directories are required,
copy them separately while the hub is stopped or through a consistent
filesystem snapshot. Protect and verify them under the same security policy.

## Dry-run restore

Restore is a local operation on the hub host. Stop the exact hub first:

~~~sh
sudo systemctl stop pizarra.service
PIZARRA_CONF=/etc/pizarra/pizarra.conf \
  tiza restore /srv/secure-backups/pizarra/pizarra-<timestamp> --dry-run
~~~

Review the displayed:

- active configuration path;
- target store path;
- selected backup;
- service reachability result; and
- credential comparison warning.

## Confirm restore

~~~sh
PIZARRA_CONF=/etc/pizarra/pizarra.conf \
  tiza restore /srv/secure-backups/pizarra/pizarra-<timestamp> --confirm
~~~

The command:

- refuses while the target hub answers;
- verifies the backup before mutation;
- requires explicit confirmation;
- moves current state into a timestamped
  <code>.pre-restore-*</code> safety directory;
- moves SQLite sidecars with old state; and
- stops before replacement when saved and current credentials differ or cannot
  be compared.

<code>--force</code> is separate acceptance of a fleet-wide credential
rollback consequence, not a generic convenience switch.

After restore:

~~~sh
sudo systemctl start pizarra.service
tiza team list
tiza task list all
tiza wf list
tiza inbox --all
tiza fleet
~~~

Also verify application registries, remote delivery, pzweb startup, and recent
messages. Retain the pre-restore directory until validation finishes.

## Prepare endpoint releases

Build from a clean committed tree:

~~~sh
./configure
make test
make publish
~~~

<code>make publish</code> stages artifacts before moving them into the release
directory and writes <code>VERSION</code> last. The hub offers an update only
when the published version exactly matches its running version.

Configure the hub's release root, inspect the fleet, and roll out one host:

~~~sh
tiza fleet
tiza update reviewer
tiza fleet
~~~

Then expand deliberately:

~~~sh
tiza update all
~~~

The caller selects a team or all; it cannot supply an arbitrary download URL.

## Endpoint installation safety

The endpoint:

1. downloads the advertised size and SHA-256 in chunks;
2. rejects excess size, incomplete data, or a wrong digest;
3. stages the candidate;
4. checks its reported version;
5. creates a rollback copy;
6. replaces atomically;
7. checks the installed binary; and
8. restores the copy if the final check fails.

A verified success removes rollback copies.

## Update boundary

- The built-in channel updates <code>tiza</code> endpoint daemons only.
- Hub, pzweb, assets, configuration, and service units use normal
  operator-controlled installation.
- Local teams use the control host's installed binary.
- Hash verification is integrity protection, not independent release signing.
- Source fallback requires a compiler on the endpoint.
- <code>autoupdate = on</code> is an explicit change-control decision.

Keep automatic update off when independent release approval is required.

## Recommended recovery drill

1. Create and verify a fresh backup.
2. Copy it through the protected backup channel.
3. Restore into a disposable host and store.
4. Start the isolated hub on non-production loopback ports.
5. Verify registries, journal, inbox cursors, tasks, and workflows.
6. Test one endpoint delivery with disposable credentials.
7. Record exclusions and independently restored auxiliary history.
8. Destroy only the exact disposable environment.

See [[Operations Runbook]], [[Security Model]], and the canonical
[operations documentation](https://github.com/garacil/pizarra/blob/main/docs/operations.md).
