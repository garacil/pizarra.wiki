# Limitations and Compatibility

These are implementation boundaries in Pizarra 1.2.0. Some are deliberate
scope choices; others may evolve. A reliable deployment plans around them
instead of assuming an unimplemented property.

## Availability and scale

- **Single hub.** No built-in leader election, replication, automatic failover,
  or multi-hub federation.
- **Operator-managed recovery.** Backup, supervision, capacity, disaster
  recovery, and rollout remain operator responsibilities.
- **Bounded watch streams.** A slow consumer may receive an explicit gap and
  must reload durable state.
- **Journal compaction.** Startup protects pending and unconsumed messages and
  keeps a recent window of 5,000 consumed messages. It is not a permanent
  archive of every acknowledged message.
- **One dial channel per team.** A second active reverse connection is refused.
- **No published scale target.** Input and connection limits exist, but there
  is no benchmark-backed fleet, task, workflow, or throughput claim.

## Network and authentication

- **No built-in transport encryption.** Native bus, daemon push, and web HTTP
  are cleartext.
- **Symmetric credentials.** No certificate identity, public-key request
  signatures, hardware identity, or automatic rotation.
- **Direct-push trust expansion.** A pushed daemon currently holds the master
  credential; reverse dial is preferred.
- **One browser identity.** pzweb has one configured Basic-auth user, not
  multiple browser users or external identity federation.
- **Password digest.** The web digest is unsalted SHA-256, not a
  password-hardening function.
- **IPv4 web admission.** Current listener and source allow rules are IPv4.
- **Direct HTTP model.** pzweb is not first-class proxy-aware and validates an
  exact direct <code>http://</code> Origin.
- **Private-network posture.** The suite is not an Internet-edge service.

## Execution isolation

- **tmux is required.** Other multiplexers and native process runners are not
  implemented.
- **OS accounts are the isolation boundary.** Teams sharing one account may
  reach each other's files, processes, and terminal server.
- **Launch is trusted shell code.** Registry validation cannot make an unsafe
  command safe.
- **Worker behavior is outside the guarantee.** The hub cannot prove that a
  receiver followed an instruction or that submitted evidence is true.
- **No content trust classifier.** Authenticated messages and files can still
  contain unsafe or misleading instructions.

## Workflow semantics

- **Draft-only structural editing.** A running graph is changed through its
  lifecycle, cloned, or aborted and recreated.
- **Topological phase barrier.** A next-level step waits for all lower-level
  siblings, favoring comprehensible phases over maximum possible concurrency.
- **Human truth remains human.** Strict mode requires evidence text but does
  not execute the claimed test.
- **One recovery gate at a time.** Additional reports are logged while the
  current error is resolved.
- **Newest 30 snapshots.** Older workflow undo points are discarded.
- **Stable IDs and no rename.** Cross-plan durable references depend on names
  and stable step IDs.
- **Eventually reconciled projections.** Workflow truth may temporarily be
  newer than a linked task or notice after partial storage failure.

## Files and storage

- **10 MiB transfer cap.** The exchange is for coordination artifacts, not
  large data.
- **Flat public namespace.** Root plus one team level only.
- **Integrity, not provenance.** SHA-256 does not sign or classify content.
- **SQLite is operationally important.** Without it, messaging/tasks/workflows
  continue, but registries are read-only and online full backup is unavailable.
- **Backups contain secrets.** Confidentiality depends on external controls.
- **Auxiliary history is excluded.** Built-in backup omits
  <code>wfhistory/</code> and legacy <code>appdocs/</code>.
- **Strongest assumptions are GNU/Linux.** Secure browser file operations rely
  on Linux descriptor facilities.

## Web console

- Static assets preload at startup; frontend changes require restart.
- Activity retains at most 300 messages in one tab.
- The SSE feed projects durable messages, not every native system/task event.
- No offline browser replica exists.
- The API exposes validated routes, not arbitrary native command pass-through.
- A different scheme or authority breaks mutations until the exact Host/Origin
  contract matches.

## Builds and updates

- Source builds require Free Pascal and the expected platform C toolchain.
- Fully static linking is not supported.
- Release naming explicitly supports x86_64, aarch64, and the i386 family;
  unsupported architectures fail until mapped and validated.
- Fleet update replaces Tiza endpoint daemons only.
- Update artifacts are hash-verified but not independently signed.
- A source fallback needs a compiler on the endpoint.

## Testing and compatibility

- Public <code>make test</code> is a build and version smoke gate, not the full
  documented integration matrix.
- There is no wire-spec version independent of the suite release.
- Clients should use version/capability queries, tolerate additive fields, and
  fail closed on unknown required behavior.
- Durability depends on the hub host filesystem and correct backup operation.

## Mitigation map

| Boundary | Operational response |
|---|---|
| Single hub | Strong supervision, verified backups, isolated restore drills |
| Cleartext network | Loopback or private encrypted overlay, exact firewalls |
| Symmetric credentials | Unique values, least delegation, planned rotation |
| Direct push master | Prefer reverse dial |
| Shared OS account | Separate accounts and terminal servers by trust domain |
| Human evidence | Independent review and console approval gates |
| Bounded streams | Reload durable state after explicit gap |
| Snapshot retention | Export or back up required history separately |
| Small file channel | Use external artifact storage for large data |
| Minimal automated public test | Run isolated integration matrix before release |

These limits are not hidden defects in the documentation; they are the design
surface an operator must accept or mitigate. Read [[Security Model]],
[[Operations Runbook]], and the canonical
[limitations page](https://github.com/garacil/pizarra/blob/main/docs/limitations.md).
