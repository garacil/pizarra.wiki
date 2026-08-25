# Native Wire Protocol

Pizarra 1.2.0 uses a compact authenticated request/response protocol over TCP.
Tiza, pzweb's server-side adapter, endpoint daemons, and the hub share this
contract. One UTF-8 JSON object occupies one line.

> Prefer [[Tiza CLI and Console]] or [[Web API]] unless you are implementing a
> client library. The
> [versioned wire document](https://github.com/garacil/pizarra/blob/main/docs/wire-protocol.md),
> [`pzproto`](https://github.com/garacil/pizarra/blob/main/src/pzproto.pas), and
> command handlers in the 1.2.0 source are authoritative for exact validation
> and error text.

## Framing

- Each request or response is one JSON object followed by line feed (`LF`).
- Carriage returns are ignored, so `CRLF` senders are accepted.
- One line may not exceed 1 MiB (`1,048,576` bytes).
- An ordinary connection carries one request and one response.
- `watch` and `dial` upgrade the connection to a stream.
- Text is represented by JSON strings; raw line breaks must be JSON-escaped.
- Binary chunks are base64 strings.
- The transport is cleartext TCP. Authentication does not encrypt it.

The default one-shot client I/O deadline is 10 seconds. A timeout after the
request may have been written creates an unknown outcome; it does not prove
that the hub rejected or failed to apply the command.

~~~mermaid
sequenceDiagram
    participant C as Client
    participant H as pizarra
    C->>H: one JSON object + LF
    H-->>C: one JSON object + LF
    Note over C,H: close, except for watch or dial streams
~~~

## Authentication and identity

An ordinary request includes `cmd`, `secret`, and normally `from`:

~~~json
{"cmd":"send","secret":"<identity-secret>","from":"builder","to":"reviewer","text":"Ready for review."}
~~~

| Credential class | Identity | Authority |
|---|---|---|
| Master credential | Normally `console` when `master_console_only = on` | Full messaging and administrative authority |
| Team credential | Exactly one configured team | Normal team operations plus explicitly delegated families |

When `from` is absent, the hub can fill in the identity bound to a team
credential. A team credential cannot claim another team or `console`.
Delegation expands command families but does not turn a team credential into the
master credential, and history continues to identify the real actor.

The hub refuses an empty master credential, a missing team credential, duplicate
team credentials, or a team credential equal to the master credential. Keep
credentials out of command lines, logs, URLs, browser bodies, examples, and
source control. The shipped clients read them from private configuration files.

See [[Organization Model]] and [[Security Model]] for the complete authority
boundary.

## Common responses and retry decisions

Success:

~~~json
{"ok":true}
~~~

Policy or validation rejection:

~~~json
{"ok":false,"error":"description"}
~~~

Command-specific fields accompany successful responses. A mutating client must
track whether the request was written:

| Condition | Meaning | Action |
|---|---|---|
| Connection failed before write | No mutation reached the hub | Retry may be safe |
| Hub returned `ok:false` | Definite rejection | Correct the request or state |
| Request was written and reply arrived | Use the returned command result | Do not infer extra guarantees |
| Request was written and reply was lost or malformed | Unknown outcome | Read durable state before retrying |

Fan-out operations can report partial success. Inspect counts rather than
treating a broadcast as an all-or-nothing transaction.

## Durable messaging

Send one message:

~~~json
{"cmd":"send","secret":"<identity-secret>","from":"builder","to":"reviewer","text":"Please inspect task 12."}
~~~

Direct success reports the hub-assigned sequence and delivery state:

~~~json
{"ok":true,"seq":42,"queued":false}
~~~

The destination may be a team, a supported group expression, or `console` where
authority permits it. Broadcasts expand into one durable journal record per
destination and return broadcast and queue counts.

The hub assigns each monotonic sequence and timestamp, appends and flushes the
record, then attempts terminal or daemon delivery. An unavailable endpoint
produces a queued result; the watchdog retries pending entries oldest first.

This is durable at-least-once transport with deduplicated terminal injection.
It is not a blanket exactly-once guarantee for arbitrary work performed after a
message is delivered.

## Inbox, acknowledgement, and history

Read without consuming:

~~~json
{"cmd":"inbox","secret":"<identity-secret>","from":"reviewer","peek":true,"limit":50}
~~~

Inbox controls:

| Field | Meaning |
|---|---|
| `peek` | Return unread entries without advancing the cursor |
| `all` | Include acknowledged history without advancing the cursor |
| `after` | Page strictly after one sequence; its presence always makes the read non-consuming, including zero |
| `limit` | Page size; default 50, maximum 200 |

A page may include `more`. Acknowledge only a sequence the identity is entitled
to consume:

~~~json
{"cmd":"ack","secret":"<identity-secret>","from":"reviewer","upto":42}
~~~

The hub refuses acknowledgement beyond the last eligible message. This stops a
high-water mark from skipping unseen work.

Recent visible history uses `cmd:"recent"` with `since` and `max`. Results are
filtered to the credential's visible traffic before the result cap is applied,
unless that identity has delegated `watch` authority.

## Administrative command families

These families use the same authenticated JSON-line envelope. The public Tiza
builders are the preferred way to create their exact request shapes.

| `cmd` | Purpose | Representative operation selectors |
|---|---|---|
| `task` | Durable task tree and notes | `add`, `state`, `assign`, `note`, `list`, `show`, `delete` |
| `workflow` | Dependency plans and recovery | `create`, `step`, `start`, `done`, `error`, `fixed`, `verify`, `abort`, `list`, `show`, `clone`, `insert`, `remove`, `set`, `history`, `undo`, `restore`, `delete` |
| `team` | Team registry | `add`, `set`, `show`, `remove`, `list` |
| `group` | Membership and policy | `add`, `remove`, `show`, `list`, `boss`, `project`, `exclude`, idle policy, header policy |
| `project` | Project registry | `boss`, `show`, `list`, `remove` |
| `app` | Ownership, manuals, relations, history | `add`, `set`, `show`, `list`, `doc`, `history`, `undo`, `project`, `unproject`, `remove` |
| `header` | Delivery-envelope policy | `list`, `set`, `note` |
| `fleet` | Host and version inventory | Command-specific fields |
| `backup` | Consistent core-state backup | Destination and force fields |
| `update` | Endpoint fleet update | Team and force fields |
| `ver` | Hub protocol and release version | None |

The 1.2.0 protocol also exposes capability discovery so a service can verify
its credential ceiling before opening its own interface. Unknown fields,
invalid types, invalid transitions, and insufficient authority are rejected
rather than ignored.

For exact end-user syntax, use [[Reference Map]] and the
[versioned CLI reference](https://github.com/garacil/pizarra/blob/main/docs/cli.md).

## Watch stream

`watch` changes a connection from one-shot request/response into replay followed
by live events:

~~~json
{"cmd":"watch","secret":"<identity-secret>","from":"observer","since":41}
~~~

The hub first returns `{"ok":true}`, then emits one JSON event per line.

| `ev` | Meaning | Important fields |
|---|---|---|
| `msg` | Durable message | `seq`, `ts`, `from`, `to`, `text`, `via`, optional `ident` |
| `sys` | System notice | `text` |
| `task` | Task or workflow notice | `text` |
| `alarm` | Activity or group-policy alarm | `team`, `text` |
| `ping` | Keepalive | Implementation metadata may be present |
| `gap` | Continuity can no longer be certified | `after`, `reason`, `reload:true` |

A normal team sees only its own visible traffic. Delegated `watch` authority can
expose the wider operational stream.

Structural gap reasons:

| Reason | Condition |
|---|---|
| `queue_overflow` | The live consumer fell behind its bounded queue |
| `replay_overflow` | Replay could not fit into the bounded staging queue |
| `history_unavailable` | The requested cursor predates available journal history |
| `cursor_ahead` | The requested cursor is beyond the hub's current sequence |

After `gap`, discard assumptions of continuity and rebuild from a durable read.
Sequence jumps without `gap` are valid because scoped traffic is filtered.

The web console bridges the durable message projection of this stream to SSE;
see [[Web API]].

## Direct-push delivery

In direct-push mode, the hub connects to a Tiza daemon and sends a delivery
object:

~~~json
{"cmd":"deliver","secret":"<daemon-secret>","seq":42,"from":"builder","team":"reviewer","text":"<wrapped-message>"}
~~~

The daemon accepts the documented delivery, health, version, and update
operations. It validates its daemon credential, injects the complete wrapped
message into the named terminal session, persists the last injected sequence
for that team, and acknowledges that exact sequence. A persisted repeated
sequence is acknowledged without a second paste.

Direct push currently presents the hub master credential to the remote daemon.
That expands the result of a remote-host compromise. Prefer reverse dial unless
the deployment explicitly accepts this trust relationship.

## Reverse dial

With `dial = on`, the daemon initiates and holds an outbound connection using a
team-bound credential:

~~~json
{"cmd":"dial","secret":"<team-secret>","from":"reviewer","teams":"reviewer","keepalive":60,"since":41,"ver":"1.2.0"}
~~~

The hub derives the allowed service scope from the credential rather than
trusting the claimed team list. The handshake reports accepted teams and may
report refused names:

~~~json
{"ok":true,"teams":"reviewer"}
~~~

The hub then sends `ping` and `deliver` objects over the long-lived channel.
Every delivery acknowledgement must match both team and sequence. Pending
messages replay after reconnection. Only one active dial channel may serve a
team at one time.

## Chunked file transfer

Native `put` and `get` move files when no shared filesystem is mounted.
Uploads carry:

- a transfer ID and destination;
- base64 data;
- an exact offset; and
- on the last chunk, `last:true` and the complete-file SHA-256 digest.

Publication occurs only after offset and digest verification. A native chunk is
at most 512 KiB and a complete transferred file is at most 10 MiB. The returned
shared path is data, not a shell command. The digest establishes byte integrity,
not sender trust, a software signature, or content safety. See
[[Files and Transfers]].

## Version and compatibility rules

- `ver` reports suite version; capability discovery reports supported behavior.
- Clients should ignore additive response fields they do not need.
- Unknown commands, operations, or required values must fail closed.
- A closed socket is not evidence that a mutation failed.
- Do not retry a non-idempotent mutation after an unknown outcome until its
  durable state has been inspected.
- Never infer stream completeness from adjacent sequence numbers; honor
  explicit `gap` events.
- `milestone` is the canonical English field at browser-facing boundaries;
  established legacy field names remain part of compatible hub storage and
  native responses in 1.2.0.

There is no separately versioned formal wire specification independent of the
suite. Integrations should compare versions and capabilities and be reviewed
whenever the deployed suite changes.

## Implementation checklist

- Bound every credential to its intended identity and minimal capabilities.
- Enforce the 1 MiB line limit before buffering unbounded input.
- Serialize exactly one JSON object per line.
- Preserve UTF-8 and use base64 only for binary chunks.
- Track whether a request was written so retry advice is truthful.
- Inspect fan-out counts and unknown mutation outcomes.
- Persist delivery receipts before acknowledging terminal injection.
- Resume watches from the last processed sequence and rebuild after `gap`.
- Keep native traffic inside an independent encrypted, private network
  boundary.
- Validate against the 1.2.0 source rather than guessing undocumented fields.

## Continue reading

- [[Messaging and Inbox]] — operator-facing delivery behavior
- [[Web API]] — the browser-safe projection
- [[Deployment Topologies]] — local, push, dial, and inbox-only modes
- [[Security Model]] — transport and credential consequences
- [Versioned native protocol](https://github.com/garacil/pizarra/blob/main/docs/wire-protocol.md)
- [Protocol unit](https://github.com/garacil/pizarra/blob/main/src/pzproto.pas)
