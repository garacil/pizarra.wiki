# Workflow Engine

Workflows are the flagship coordination engine in Pizarra. A workflow turns a
group objective into a durable dependency graph with stable step IDs, explicit
owners, linked tasks, evidence, recovery, history, and human control.

The engine coordinates execution. It does not claim that an owner's evidence
is technically true; the completion and verification protocol makes that
responsibility visible.

## Lifecycle

~~~mermaid
stateDiagram-v2
    [*] --> draft: create
    draft --> running: start
    running --> done: every step complete
    running --> halted: error
    halted --> running: fix and verify OK
    halted --> halted: verify FAIL
    running --> aborted: abort
    halted --> aborted: abort
~~~

Workflow states are <code>draft</code>, <code>running</code>,
<code>halted</code>, <code>done</code>, and <code>aborted</code>. Step states
are <code>pending</code>, <code>active</code>, <code>done</code>,
<code>error</code>, and <code>fixed</code>.

Structural edits are draft-only. Running work changes through completion,
error/fix/verify, or abort.

## Build a branching plan

The group must already exist:

~~~sh
tiza wf create release-check release
tiza wf step release-check builder "Build candidate" --after 0 --eta 2h
tiza wf step release-check tester "Run system tests" --after 1 --eta 1h
tiza wf step release-check reviewer "Review security boundary" --after 1
tiza wf step release-check console "Approve publication" --after 2,3
tiza wf set release-check strict on
tiza wf show release-check --detail
~~~

~~~mermaid
flowchart LR
    B[1 Build candidate] --> T[2 System tests]
    B --> R[3 Security review]
    T --> A[4 Human approval]
    R --> A
~~~

<code>--after 0</code> declares a root. A comma-separated dependency is a join.
Several steps depending on one predecessor form parallel branches.

The complete graph is validated after every structural edit. Missing
dependencies, invalid owners, malformed step IDs, and cycles are rejected.

## Stable IDs and draft editing

Step IDs do not silently change when another step is inserted or removed:

~~~sh
tiza wf insert release-check builder "Generate manifest" --after 1 --eta 30m
tiza wf set release-check 2 milestone "Run release system tests"
tiza wf set release-check 2 after "1,5"
tiza wf set release-check 2 team tester
tiza wf set release-check 2 eta 90m
tiza wf remove release-check 5
~~~

Removing a draft step splices its predecessors into dependants and then
revalidates the complete graph.

Clone an executed plan into a clean draft:

~~~sh
tiza wf clone release-check release-check-next release
~~~

The clone retains structure and options but resets execution state, tasks,
timestamps, error data, notices, and logs.

## Levels and activation

Start the plan:

~~~sh
tiza wf start release-check
tiza wf show release-check
tiza wf tasks release-check
~~~

At start, the engine snapshots current group membership. Later group edits do
not silently change the running plan.

A pending step activates only when:

1. all direct dependencies are done;
2. all cross-workflow dependencies are done; and
3. every step in every lower topological level is done.

The third rule is a deliberate phase barrier. It prevents a fast branch from
advancing into the next phase while a sibling in the current phase remains
open. All ready steps in one level activate together.

Activation creates a durable linked task for a team-owned step and sends the
owner a start notice. A <code>console</code>-owned human gate receives its
notice without creating a linked task. Other members can see the plan but must
wait until their own step becomes active.

## Complete with evidence

An owner with one active step can omit its ID:

~~~sh
tiza wf done release-check "Built from a clean tree; release and debug builds pass."
~~~

Name the stable ID when necessary:

~~~sh
tiza wf done release-check 2 "System matrix passed on the supported targets."
~~~

Only the step owner, group administrator, or console may close a normal active
step. Only the console may close a console-owned human gate.

Strict mode rejects empty completion evidence:

~~~sh
tiza wf set release-check strict on
~~~

The hub records the evidence; it does not execute the claimed test.

## Error, repair, and independent verification

Any current workflow member can report a problem on an active step. A completed
step may also be flagged when later work exposes a defect:

~~~sh
tiza wf error release-check "Candidate checksum does not match." --step 1
~~~

The hub:

- snapshots the pre-error state and active set;
- changes the plan to <code>halted</code>;
- marks the affected step <code>error</code>;
- stops advancement on every branch;
- updates the linked task when that step has one; and
- notifies affected and active owners.

The owner records the repair and test:

~~~sh
tiza wf fixed release-check "Rebuilt from a clean tree; checksum now matches."
~~~

The plan remains halted. Verification must come from another party: normally
the reporter, otherwise the group administrator, otherwise the console. The
fixer cannot approve its own repair, even when it also administers the group.
A console override is explicit and logged.

~~~sh
tiza wf verify release-check ok "Reproduced the clean build and checksum."
~~~

Successful verification restores the affected step to its pre-error state and
resumes the frozen work. For a defect in a previously completed step, the
engine also identifies downstream active or completed work that depended on it.

Failed verification keeps the plan halted:

~~~sh
tiza wf verify release-check fail "Mismatch remains on a second host."
~~~

The owner must fix and test again. There is no silent retry or automatic
resumption.

## Cross-workflow dependencies

Reference a stable step in another plan:

~~~sh
tiza wf step deployment deployer "Deploy approved release" \
  --after release-check#4
~~~

Cross-workflow references participate in global cycle validation. Completing
the source step reevaluates dependent running plans. Workflow rename is
intentionally absent because it would invalidate durable references.

## Stalled work

ETA resolution is:

1. explicit step ETA;
2. workflow default ETA;
3. factory default of 24 hours.

~~~sh
tiza wf set release-check eta 4h
tiza wf set release-check 2 eta 45m
tiza wf set release-check 3 eta off
~~~

The watchdog measures silence since activation, the newest linked-task note, or
the previous reminder. It notifies the owner and, when different, the group
administrator. Halted workflows are never nudged.

## Snapshots, undo, restore, and export

The engine snapshots workflow state before each successful mutation and keeps
the newest 30 snapshots per workflow:

~~~sh
tiza wf history release-check
tiza wf undo release-check
tiza wf undo release-check <snapshot-id>
~~~

Undo is itself snapshotted, so the replaced state can be revisited later.

Save a restorable plan or export it:

~~~sh
tiza wf save release-check release-check.wf.json
tiza wf restore release-check release-check.wf.json
tiza wf export release-check release-check.sqlite
tiza wf export release-check release-check.sql
tiza wf export release-check release-check.mmd
tiza wf export release-check release-check.dot
~~~

JSON is the restorable form. SQLite and SQL are structured exports. Mermaid and
DOT are visualization exports. Restore validates the whole graph before
replacing state.

## Abort and retention

~~~sh
tiza wf abort release-check "The release was withdrawn."
tiza wf delete release-check "Retention policy approved deletion."
~~~

Abort cancels open linked tasks. Deletion does not erase task history. Completed
and aborted plans are valuable operational records; retain them unless policy
requires removal.

## Operating rules

- Wait for <code>active</code>; a future step in the plan is not permission to
  start.
- Record meaningful completion and test evidence.
- Report a defect even when its original step is already done.
- Never bypass a halt through manual linked-task changes.
- After an unknown network outcome, run <code>wf show</code> before retrying.
- Use task notes for progress and stall visibility.
- Protect <code>wfhistory/</code> separately: built-in backup does not include
  it.

[![Workflow browser view](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-workflows.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-workflows.png)

The exhaustive versioned reference is
[docs/workflows.md](https://github.com/garacil/pizarra/blob/main/docs/workflows.md).
