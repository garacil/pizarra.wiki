# Concepts and Architecture

Pizarra 1.2.0 is a single-hub coordination system. The hub owns durable truth;
clients submit commands and consume projections of that truth. Endpoints may
run on the control host or on remote hosts.

## Core concepts

| Term | Meaning |
|---|---|
| Hub | The <code>pizarra</code> process: authentication, durable state, routing, retries, registries, tasks, workflows, and events |
| Team | A stable credential-bound worker identity with a speciality, optional hierarchy, delivery target, and delegated capabilities |
| Console | The human control identity, normally bound to the master credential |
| Endpoint | The terminal destination that receives a team's contextual messages |
| Daemon | <code>tiza daemon</code>, which supervises remote sessions and performs deduplicated delivery |
| Group | A named working unit with membership, administrator, and workflow scope |
| Project | A named administrative context with one administrator; teams and groups carry project labels, while applications have explicit project relations and roles |
| Application | An owned system record with project roles, manual, relations, and history |
| Task | An actionable card with owner, state, notes, hierarchy, and history |
| Workflow | A durable dependency graph whose active team-owned steps project to linked tasks; console-owned gates receive notices without tasks |
| Inbox | Cursor-based durable messages visible to one bound identity |
| Delivery | Local paste, remote push, reverse-dial send, or inbox-only acknowledgement |

## Components

| Component | Responsibilities | Durable local state |
|---|---|---|
| <code>pizarra</code> | Authentication, routing, journal, retry, task and workflow engines, organization registries, delivery headers, watch streams | Journal, cursors, task/workflow JSON, workflow snapshots, SQLite registries and history |
| <code>tiza</code> CLI | Messages, inbox, tasks, workflows, registries, files, backup, restore, and fleet operations | Configuration only |
| <code>tiza chat</code> | Human terminal console, global feed, command dispatch, local history | Shell-side history |
| <code>tiza daemon</code> | Remote delivery, watchdog, deduplication, reverse dial, activity, endpoint update | Per-team last-injected sequence |
| <code>pzweb</code> | Static browser application, authenticated API, strict hub projection, SSE bridge | No copy of hub state |

## Topology

~~~mermaid
flowchart TB
    subgraph Control[Control host]
        P[pizarra]
        C[tiza chat and CLI]
        W[pzweb]
        S[(Private store)]
        LT[Local tmux sessions]
        C --> P
        W --> P
        P --> S
        P --> LT
    end

    subgraph Remote[Remote team host]
        D[tiza daemon]
        RT[Remote tmux sessions]
        D --> RT
    end

    P -->|direct push, configurable port| D
    D -->|preferred reverse dial| P
~~~

Default ports are 7010 for the hub, 7011 for a pushed daemon, and 7080 for
pzweb. Every port is configurable.

## Four delivery modes

1. **Local session** — the hub owns a named local <code>tmux</code> target,
   recreates it when missing, and injects the contextual message.
2. **Reverse dial** — a remote daemon maintains an authenticated outbound
   connection to the hub. This is the preferred remote mode and works behind
   NAT or changing addresses.
3. **Direct push** — the hub connects to a daemon listener. The daemon currently
   needs the hub master credential, so this expands the trust boundary.
4. **Inbox only** — a team has no terminal target. Messages remain available
   through its cursor-based inbox.

Removing a session from configuration never kills an existing terminal session
merely because it is no longer declared.

## Durable message lifecycle

~~~mermaid
sequenceDiagram
    participant S as Sender
    participant H as pizarra
    participant J as Journal
    participant E as Endpoint

    S->>H: authenticated send
    H->>J: append, flush, assign sequence
    J-->>H: durable
    H->>E: local, push, or dial delivery
    alt endpoint acknowledges
        E-->>H: acknowledge sequence
        H->>J: advance delivered high-water mark
        H-->>S: sent
    else endpoint unavailable
        H-->>S: queued
        H->>E: retry oldest pending delivery
    end
~~~

The endpoint persists the last injected sequence. If an acknowledgement is
lost, it can acknowledge a retry without pasting the same work twice.
Broadcasts expand into one durable message per destination and can report a
partial fan-out.

## Contextual delivery envelopes

The hub, not the sender, builds the final delivery. Depending on the configured
header it can include:

- sequence, source, destination, timestamp, and verified identity;
- project context and standing rules;
- team speciality, style, hierarchy, and administrators;
- actionable tasks and active workflow responsibility;
- application ownership;
- shared-file locations and reply commands; and
- an embedded quick guide on first delivery.

Presentation is configurable. Authentication and durable message content are
not.

## Identity and authority

Every native request carries a secret, a command, and normally a claimed sender.
The credential determines what that claim is allowed to mean.

- The master credential is unrestricted unless
  <code>master_console_only = on</code>.
- A team credential can identify only as its bound team.
- Team credentials must be unique and distinct from the master.
- Delegation is divided into the explicit families
  <code>team</code>, <code>group</code>, <code>project</code>,
  <code>app</code>, <code>task</code>, <code>workflow</code>,
  <code>watch</code>, <code>backup</code>, <code>update</code>, and
  <code>header</code>.
- Delegated actions remain attributed to the real team identity.

## Durable state

| Path | Purpose |
|---|---|
| <code>messages.jsonl</code> | Append-only live journal |
| <code>state.json</code> | Next sequence, delivery marks, inbox cursors |
| <code>tareas.json</code> | Authoritative task cards and notes |
| <code>workflows.json</code> | Workflow truth and durable notification outbox |
| <code>wfhistory/</code> | Newest 30 pre-change snapshots per workflow |
| <code>org.sqlite</code> | Organization, applications, relations, audit history |
| <code>work.sqlite</code> | Task registry projection and history |
| <code>apps.sqlite</code> | Compatibility and migration database |

The INI configuration is the declarative startup source for organizational
records. Authorized runtime changes persist back to that configuration and are
mirrored into SQLite history.

If SQLite cannot load, messaging, tasks, and workflows continue, while mutable
registries become read-only and online full backup is unavailable.

## Tasks and workflows

Each actionable team-owned workflow step projects to a task. A console-owned
human gate receives a notice without a linked task. The workflow owns dependency
truth; the task is a team's day-to-day work surface. Closing a linked active
task passes through the same workflow gate as completing the step directly.

Workflow truth and pending notices persist together. Reconciliation can repair
a missing task projection or retry an undelivered notice after restart.

## Live state without invented continuity

Native watchers receive replay followed by live JSON-line events. A scoped
identity may legitimately observe jumps in global sequence numbers. An explicit
<code>gap</code> means continuity could not be guaranteed and the consumer must
reload durable state.

pzweb projects the durable message feed into Server-Sent Events. It does not
become another database.

## Failure boundaries

- Network handlers run independently; one slow remote push does not hold local
  delivery.
- Configuration mutations use snapshots and serialized swaps.
- Message, task, workflow, delivery, activity, and database state use separate
  locks with controlled interaction.
- One-shot clients retry only a connection failure that occurred before a
  request was written.
- Once a mutation was written, a lost reply is an unknown outcome: read current
  state before attempting it again.
- Bounded shutdown stops listeners and waits for active handlers.

## Trust boundary

The native protocol and pzweb authenticate but do not encrypt. Operating-system
accounts isolate terminal sessions; Pizarra does not create a sandbox. The hub
is the coordination and write-availability boundary—there is no built-in
replication or automatic failover.

Continue with [[Deployment Topologies]], [[Security Model]], and
[[Limitations and Compatibility]]. The exhaustive versioned architecture is
[docs/architecture.md](https://github.com/garacil/pizarra/blob/main/docs/architecture.md).
