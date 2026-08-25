# Organization Model

Pizarra 1.2.0 gives cooperation a durable, addressable structure. Teams are
identities, groups define working units, projects provide administrative
context, and applications record responsibility for concrete systems. These
records feed authorization, message routing, delivery envelopes, task views,
workflow membership, and audit history.

> This page applies to Pizarra 1.2.0. The
> [versioned configuration reference](https://github.com/garacil/pizarra/blob/main/docs/configuration.md)
> and [CLI reference](https://github.com/garacil/pizarra/blob/main/docs/cli.md)
> remain authoritative for exact fields and command syntax.

## The model at a glance

~~~mermaid
flowchart LR
    P[Project] -->|administrator| T1[Team]
    P -->|labels| G[Group]
    G -->|contains| T2[Teams]
    T2 -->|parent relation| T2
    T2 -->|responsible for| A[Application]
    A -->|role in| P
    G -->|membership snapshot| W[Workflow]
    W -->|active team step| K[Linked task]
    W -->|console gate| H[Human notice]
    K -->|assigned to| T2
~~~

The relationships deliberately separate several concerns:

- a **team** answers the question “who receives and owns work?”;
- a **group** answers “who participates in this coordinated objective?”;
- a **project** answers “which administrative context does this work belong
  to?”;
- an **application** answers “which team is responsible for this concrete
  component, and what role does it play in each project?”; and
- tasks and workflows turn that structure into durable action.

See [[Concepts and Architecture]] for the complete component and state model.

## Teams: identity, role, and delivery

Every team has a stable numeric ID in the hub configuration and a required,
addressable name. The name is used in messages, tasks, workflow ownership,
group membership, project administration, and application responsibility.

Object names begin with an alphanumeric character and otherwise use only
letters, digits, dot, underscore, or hyphen. Parent references must identify an
existing team and may not create a cycle.

Important team properties include:

| Property | Operational meaning |
|---|---|
| `speciality` | Short routing description shown to operators and peers |
| `prompt` or `prompt_file` | Team-specific instruction included in its delivery context; the file form wins |
| `parent` | Hierarchical parent; empty means a root team |
| `project` | Direct project label |
| `secret` | Unique credential bound to this identity |
| `delegate` | Explicit administrative command families granted to the team |
| `host`, `dial`, `tmux_session` | Select remote push, reverse dial, local terminal, or inbox-only delivery |
| `launch`, `workdir`, `user` | Trusted local-session execution settings |
| `slave` | Read-only subordinate restricted to its parent |
| `hold_when_blocked` | Opt-in delivery hold after a reliable blocked-state report |

A team resolves to one delivery mode:

1. `dial = on` selects reverse dial;
2. otherwise, a configured `host` selects remote push;
3. otherwise, a configured `tmux_session` selects local terminal delivery;
4. otherwise, the team is inbox-only.

The value `tmux_session = -` is the explicit inbox-only form used by service
identities such as pzweb. Delivery topology is explained in
[[Deployment Topologies]].

### Identity is not presentation

A team credential is cryptographically bound only in the symmetric-credential
sense: it authenticates as exactly one configured team and cannot claim another
team or `console`. Changing a display prompt, speciality, parent, or project
does not change that binding.

The master credential is a separate trust class. After every normal identity
has its own credential, set `master_console_only = on` so it may identify only
as `console`. Every team credential must be non-empty, unique, and different
from the master credential.

### Delegated authority

Administrative authority is divided into ten families:

~~~text
team group project app task workflow watch backup update header
~~~

Delegation grants only the named families and preserves the real actor in
history. It does not turn a team into the console. Treat every family as a
capability:

- `watch` can expose wider bus traffic;
- `backup` can create a backup containing credentials;
- `update` can replace and restart endpoint executables;
- `header` changes standing context delivered across the fleet; and
- registry and workflow families can redirect authority or work.

Review the consequences in [[Security Model]] before delegating them.

### Hierarchy and removal

The parent relation creates a tree or forest for routing and presentation.
Ordinary child teams remain capable workers; being a child does not by itself
make a team read-only. The separate `slave` property creates that restriction.

Removing a team may be refused when referential-integrity or open-work rules
would be violated. Successful removal does not kill an existing terminal
session and does not erase task history. A host address is selected at creation
or declarative configuration time and is not exposed through `team set`.

## Groups: durable working units

A group is a named collection of teams with optional policy:

| Field | Meaning |
|---|---|
| `members` | Teams belonging to the group |
| `excluded` | Members muted only from `@group` message fan-out |
| `boss` | Group administrator and escalation target |
| `project` | Project label inherited by members and workflows |
| `header` | Standing instruction included for members |
| `on_idle` | `off`, `boss`, `all`, or an explicit recipient list |
| `on_idle_msg` | Message emitted after the group remains idle |
| `on_idle_from` / `on_idle_reply` | Sender and advertised reply identities for the idle action |
| `on_block` | `alarm` or `log` handling for detected permission blocks |

Exclusion is intentionally narrow. An excluded team remains a real member for
organization, authority, project inheritance, and workflow participation; it
is skipped only by `@group` broadcasts. The `all` broadcast is not a group
broadcast and does not use that exclusion list.

When a workflow starts, it snapshots the group's current membership. Later
group edits do not silently rewrite the membership of a running plan. Read
[[Workflow Engine]] before changing a group used by active work.

The CLI distinguishes two removal forms:

~~~sh
tiza group remove release reviewer
tiza group remove release
~~~

The first removes a member. The second deletes the group. Similarly,
`group exclude` replaces the complete muted set; invoking it with no members
clears that set.

## Projects: administrative context

A project currently stores a name and one administrator. Teams and groups may
carry a project label. Applications may participate in several projects through
explicit relations, with a distinct role for each relation.

Assigning a boss to a new name creates the project:

~~~sh
tiza project boss atlas planner
tiza group project release atlas
~~~

Project removal is refused while teams or groups still refer to it. The project
record is an organizational label and authority anchor; do not describe it as a
separate message store or workflow engine.

## Applications: ownership, relations, and manuals

An application record has exactly one responsible team, or `-` when it is
unassigned. It may also carry a repository location, runtime or source path,
one-line purpose, and longer detail.

Applications can participate in many projects, and each application/project
relation may have its own role. Manuals and changes are historized, and an
authorized operator can inspect history or restore an earlier application
snapshot.

~~~sh
tiza app add gateway --team builder \
  --repo https://example.invalid/atlas/gateway \
  --path /srv/atlas/gateway \
  --purpose "Builds the public service boundary"
tiza app project gateway atlas --role "Release candidate"
tiza app doc gateway --file gateway-operations.md
tiza app history gateway
~~~

The repository and path fields are registry data. Recording them does not clone
a repository, validate its contents, or make the path safe to execute.

## A practical synthetic organization

The following structure supports one planner, two parallel implementers, and an
independent reviewer:

~~~sh
tiza team add planner "Coordinates release work" --session pizarra-planner
tiza team add builder "Builds release artifacts" --parent planner --session pizarra-builder
tiza team add tester "Runs independent system checks" --parent planner --session pizarra-tester
tiza team add reviewer "Reviews evidence and boundaries" --parent planner --session pizarra-reviewer

tiza group add release planner builder tester reviewer
tiza group boss release planner
tiza project boss atlas planner
tiza group project release atlas

tiza app add gateway --team builder \
  --repo https://example.invalid/atlas/gateway \
  --purpose "Public request boundary"
tiza app project gateway atlas --role "Primary service"
~~~

Inspect the result rather than assuming every mutation succeeded:

~~~sh
tiza tree
tiza group show release
tiza project show atlas
tiza app show gateway
~~~

If a mutation was written but its reply was lost, its outcome is unknown. Read
the relevant card before retrying; otherwise a non-idempotent creation could be
duplicated. See [[Messaging and Inbox]] for the general failure rule.

## Declarative startup and runtime history

The INI file is the declarative startup source for teams, groups, projects, and
applications. Authorized runtime registry mutations persist back to that file
and are mirrored into SQLite with history. The first runtime organization write
preserves a backup of the original INI because machine rewriting does not retain
comments.

At startup, declarative records are imported or updated. Removing an INI
section is not a supported shortcut for deleting its database record; use the
validated runtime operation when removal is intended.

If the SQLite library cannot be loaded, messaging, tasks, and workflows remain
available, but organization registries become read-only and the built-in online
backup is unavailable. Keep the configuration and complete store under one
backup policy. See [[Backup Restore and Updates]].

## Design checklist

- Give each team one clear speciality and one unique credential.
- Keep hierarchy, restricted-subordinate status, and delegated authority as
  separate decisions.
- Choose exactly one delivery mode per team.
- Use a group for the membership and policy boundary of each workflow.
- Assign a group boss before relying on escalation or independent verification.
- Use project labels for administration and application relations, not as a
  substitute for groups or tasks.
- Record application ownership and project roles without treating metadata as
  verified code or a safe executable path.
- Inspect dependencies and open work before removing any record.
- Back up the INI and store together after runtime registry changes.

## Continue reading

- [[Configuration Reference]] — every organization and identity field
- [[Tiza CLI and Console]] — exact day-to-day commands
- [[Tasks]] — durable ownership and delegation of work
- [[Workflow Engine]] — group snapshots, gates, and recovery
- [[Security Model]] — credential and capability boundaries
- [Versioned architecture](https://github.com/garacil/pizarra/blob/main/docs/architecture.md)
- [Versioned CLI reference](https://github.com/garacil/pizarra/blob/main/docs/cli.md)
