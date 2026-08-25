# Testing and Release Validation

This page applies to Pizarra 1.2.0. The public tree provides strict compiler
gates and binary version smoke tests. It does **not** currently ship a complete
automated end-to-end harness. Release confidence therefore combines
<code>make test</code> with isolated integration tests for the changed
features.

## Build gates

~~~sh
./configure
make check
make test
~~~

<code>make test</code>:

- builds <code>pizarra</code>, <code>tiza</code>, and <code>pzweb</code>;
- treats compiler warnings as errors;
- links against the expected platform toolchain; and
- executes each binary's version entry point.

Check the result:

~~~sh
./pizarra --version
./tiza --version
./pzweb --version
~~~

Use runtime checks and debug information for deeper diagnosis:

~~~sh
make debug
./pizarra-debug --version
./tiza-debug --version
./pzweb-debug --version
~~~

Compiled units live in separate release, debug, and tiny build directories, so
one target cannot silently reuse units built with another flag set.

<code>make static</code> intentionally fails: threaded binaries use the system
C runtime and SQLite is loaded dynamically.

## What CI proves

The repository CI runs the public build gates from a clean checkout. A green
badge proves that the source configured, compiled, linked, and passed the
version smoke paths in that job.

It does not by itself prove:

- network authentication behavior;
- offline retry and daemon deduplication;
- workflow recovery semantics;
- browser security headers and Origin checks;
- backup/restore behavior;
- concurrency safety under injected failure; or
- production compatibility with an untested topology.

[View CI](https://github.com/garacil/pizarra/actions/workflows/ci.yml)

## Isolated integration environment

Never point tests at a production config, listener, terminal server, or store.

Create:

- a new temporary directory;
- loopback-only ports that do not overlap live services;
- disposable unique secrets;
- one hub;
- one console identity;
- at least two inbox-only teams;
- one dedicated pzweb identity;
- the bundled web assets; and
- a temporary shared root when testing transfers.

Use exact <code>0600</code> mode for pzweb configuration. Stop only the known
test processes and remove only the exact temporary directory afterward.

## Authentication matrix

Verify:

- empty, wrong, and unknown credentials fail;
- a team cannot claim another identity;
- an undelegated family fails;
- one delegated family does not grant another;
- every team credential is unique and master-distinct; and
- <code>master_console_only</code> prevents master use as a team.

Example negative test design:

~~~text
identity file: self=builder, secret=<builder-secret>
claimed sender: reviewer
expected: request rejected before mutation
postcondition: journal/task/workflow state unchanged
~~~

## Durable messaging matrix

- Direct sends receive monotonic sequences.
- Offline destinations report queued and receive work later.
- Inbox peek does not advance the cursor.
- Normal inbox read advances only through returned eligible messages.
- History paging does not consume.
- Group fan-out creates one durable entry per destination.
- Restart preserves order and cursor state.

Inject a lost endpoint acknowledgement and verify that the persisted receipt
suppresses a second terminal paste.

## Terminal and remote delivery

- Multiline text arrives as one bracketed paste and one Enter.
- A missing declared session is recreated.
- Removing a declaration does not kill an existing session.
- An unwritable receipt-state path is visible.
- Direct push and reverse dial are tested separately.
- A reverse-dial identity cannot serve a different team.
- A second channel for the same dial team is refused.

## Watch streams

- Replay begins strictly after the requested cursor.
- A normal team sees only permitted traffic.
- Delegated watch sees its intended wider scope.
- Keepalives do not mutate durable state.
- Replay/queue overflow or impossible cursors produce explicit
  <code>gap</code>.
- Consumers reload durable state after a gap.

## Tasks and workflows

- Parent and subtask integrity is enforced.
- Workflow cycles and missing dependencies are rejected.
- Parallel siblings activate together.
- The next level waits for every lower-level sibling.
- Activation of a team-owned step creates one linked task; a console-owned gate
  creates only its human notice.
- Reconciliation repairs a missing projection without duplication.
- Strict mode rejects empty evidence.
- Only console closes a console-owned gate.
- An error halts every branch and preserves the prior active set.
- The fixer cannot verify its own repair.
- Failed verification stays halted.
- Successful verification resumes the correct state.
- Cross-workflow completion activates eligible dependants.
- Snapshot, undo, clone, save/restore, and exports preserve valid stable IDs.
- Abort cancels open linked tasks without erasing task history.

## Organization and SQLite degradation

- Missing references and hierarchy cycles fail.
- Group and project administrators have only documented authority.
- Referenced objects with open work cannot be removed.
- Application ownership, roles, manual history, and undo survive restart.
- With SQLite unavailable, registry writes fail visibly while messaging, tasks,
  and workflows continue.

## Files and browser

Test files:

- traversal and encoded separators;
- dot segments and NUL;
- symlinks;
- name collisions;
- wrong offsets;
- malformed base64;
- excess size;
- bad final digest;
- exact round-trip bytes; and
- explicit recursive deletion with concurrent change.

Test pzweb startup rejection for:

- permissive or symlinked config;
- wildcard listener;
- invalid source allowlist;
- incoherent Host/Origin;
- missing assets;
- unbound identity;
- console impersonation; and
- any missing delegated family.

Test requests for Basic auth, exact Host, exact Origin, JSON type,
<code>X-Pizarra</code>, unknown/duplicate keys, query rejection, size caps,
security headers, SSE resume, gap behavior, and mutation outcome semantics.

## Backup, restore, and update

- Backup publishes only after every piece and manifest are complete.
- Verification detects changed or missing pieces and invalid SQLite headers.
- Dry-run changes nothing and names the exact target.
- Restore refuses a live hub and unconfirmed execution.
- Credential mismatch requires separate acceptance.
- Old state and SQLite sidecars move into the safety directory.
- Restored registries, tasks, workflows, cursors, and messages are inspected.
- A release is not advertised before complete publication and matching
  <code>VERSION</code>.
- Endpoint install rejects wrong digest, version, size, and incomplete data.
- Failed post-install check restores the old binary.

## Failure injection

High-value interruption points:

- after journal append, before delivery acknowledgement;
- after workflow commit, before linked-task projection;
- while replay and live watchers overlap;
- during simultaneous inbox page and acknowledgement;
- during parallel uploads;
- after update staging, before atomic replacement;
- after moving live files aside, before restore completion.

Restart the affected process. The system must either reconcile to a valid state
or report a precise degraded/unknown outcome. Never infer rollback solely from
a lost network response.

## Public release checklist

1. Run <code>make test</code> from a clean checkout.
2. Exercise the changed integration surface on isolated state.
3. Confirm every example secret and address is synthetic.
4. Scan tracked files for credentials, private paths, stores, logs, binaries,
   caches, and development-tool artifacts.
5. Verify Markdown links and screenshots.
6. Compare CLI help, config examples, API routes, and protocol docs with source.
7. Inspect the exact staged file list and diff.
8. Confirm sole requested authorship and commit metadata.
9. Create artifacts only from the committed tree.
10. Clone the public remote and repeat the build and scans.

The full matrix is
[docs/testing.md](https://github.com/garacil/pizarra/blob/main/docs/testing.md).
