# Web API

pzweb 1.2.0 exposes an authenticated same-origin JSON API under `/api/` and a
Server-Sent Events stream. It is a strict adapter over the native Pizarra bus:
the server supplies its team-bound credential, actor identity, and native
command. Browser request bodies may not contain `secret`, `from`, or `cmd`.

> The API is designed for the bundled private-network console. It is not a
> public Internet API. The
> [versioned API document](https://github.com/garacil/pizarra/blob/main/docs/web-api.md)
> and [`src/pzweb.pas`](https://github.com/garacil/pizarra/blob/main/src/pzweb.pas)
> are authoritative for exact validation and error text.

## Security and request contract

Every API route, static asset, and error path requires all three perimeter
checks:

1. the peer IPv4 address is admitted by `allow_from`;
2. the request carries the exact configured `Host`; and
3. HTTP Basic credentials are valid.

Read routes use `GET`. Every mutation uses `POST` and additionally requires:

~~~http
Origin: http://configured-authority
Content-Type: application/json
X-Pizarra: 1
~~~

Mutation bodies must be JSON objects no larger than 64 KiB. The server rejects:

- duplicate or unknown keys;
- keys with the wrong JSON type;
- query parameters on write routes;
- repeated or unlisted query parameters on read routes;
- encoded path separators, backslashes, NUL bytes, and dot segments;
- unsupported methods or media types; and
- cross-origin preflight requests.

pzweb emits no CORS permission and rejects `OPTIONS`. It serves cleartext HTTP,
uses an exact origin model, and is not proxy-aware. Read [[Security Model]] and
[[Configuration Reference]] before exposing a listener beyond loopback.

## Response envelope

Normal success wraps route data:

~~~json
{"ok":true,"data":{}}
~~~

Normal rejection includes an explanation and may include a corrective action:

~~~json
{"ok":false,"error":"description","fix":"actionable correction"}
~~~

Transport and projection failures distinguish four operational outcomes:

| `outcome` | Meaning | Required client action |
|---|---|---|
| `not_sent` | The request was not written to the hub | Retry is safe |
| `unknown` | The request was written, but its result cannot be established | Re-read durable state before considering a retry |
| `upstream_malformed` | A read response could not be projected safely | Report protocol drift; the read caused no mutation |
| `applied_stale` | The mutation succeeded, but refreshed data is unavailable | Reload; do not repeat the mutation |

This distinction matters for every non-idempotent operation. A lost reply is not
proof of failure.

### HTTP status map

| Status | Use |
|---:|---|
| `400` | Shape, field, query, or other validation failure |
| `401` | Missing or invalid Basic credentials |
| `403` | Source, host/origin, or authorization failure |
| `405` | Wrong method; response includes `Allow` |
| `409` | State or integrity conflict |
| `413` | Body or feature size limit exceeded |
| `415` | Unsupported media type |
| `429` | Connection or feed rate limit |
| `501` | Optional feature unavailable |
| `502` | Hub connection or protocol failure |
| `504` | Hub deadline; response includes `Retry-After: 5` |

## Read routes

All unlisted or repeated query parameters are rejected.

| Route | Accepted query | Returned data |
|---|---|---|
| `GET /api/help` | none | Runtime route help used by the browser |
| `GET /api/feed` | optional `since`; `Last-Event-ID` takes precedence | SSE stream |
| `GET /api/teams` | none | Teams with open-task and activity facts |
| `GET /api/team/<name>` | none | One team card |
| `GET /api/groups` | none | Group list |
| `GET /api/projects` | none | Project list |
| `GET /api/project/<name>` | none | Project, assignments, and application roles |
| `GET /api/apps` | none | Application list |
| `GET /api/app/<name>` | none | One application card |
| `GET /api/app/<name>/doc` | optional `at=<history-id>` | Current or historical plain-text manual |
| `GET /api/app/<name>/history` | none | Application history text |
| `GET /api/tasks` | optional `filter`, `team` | Task list; default filter is open |
| `GET /api/task/<id>` | none | Task card and direct subtask IDs |
| `GET /api/workflows` | none | Workflow list |
| `GET /api/workflow/<name>` | none | Workflow card and rendered tree |
| `GET /api/workflow/<name>/history` | none | Snapshot history |
| `GET /api/messages` | optional `since`, `limit=1..200` | Durable message page; newest page without `since` |
| `GET /api/message/<seq>` | none | Zero-or-one full-message array |
| `GET /api/inbox` | optional `all`, `after`, `limit=1..200` | Non-consuming inbox page and optional `more` count |
| `GET /api/files` | none | Shared exchange root |
| `GET /api/files/<team>` | none | One exact directory level |
| `GET /api/download` | required `path`; optional `offset`, `max` | Verified download chunk fields |
| `GET /api/fleet` | none | Host kind, address, state, version, and teams |
| `GET /api/version` | none | Hub version |
| `GET /api/header` | none | Current delivery-header configuration |

Task `filter` accepts `open`, `done`, `all`, `superseded`, `cancelled`,
`waiting`, or `error`. `team` accepts one team name, not a group expression.

Inbox reads always peek. `after` is the last sequence already held by the
client. Pages start with the oldest unread entries and may include `more` when
the page does not reach the current end. Reading is separate from
acknowledgement by design.

## Live feed

`GET /api/feed` starts with `retry: 5000`. The resume cursor comes from
`Last-Event-ID`, or from `?since=<seq>` only when that header is absent.

Durable message event:

~~~text
id: 42
event: message
data: {"ev":"msg","seq":42,"ts":"2026-01-01T12:00:00","from":"builder","to":"pzweb","text":"Ready for review.","dir":"in"}
~~~

`dir` is:

- `out` when the web identity sent the message;
- `in` when the web identity received it; and
- `other` for visible traffic between third parties.

An explicit structural gap terminates the stream:

~~~text
event: gap
data: {"ev":"gap","after":41,"reason":"replay_overflow"}
~~~

Gap reasons are `queue_overflow`, `replay_overflow`, `history_unavailable`, and
`cursor_ahead`. A client must rebuild from a durable read. A jump in global
sequence numbers without `gap` is normal for a scoped identity, because hidden
traffic still consumes global sequence numbers.

The stream may also emit a terminal `bye` event and SSE comments as keepalives.
The web Activity view projects durable message events, not every native system
or task event, and retains at most 300 messages in one browser tab. Use History
for pagination.

## Messaging, tasks, inbox, and headers

| Route | JSON body | Result |
|---|---|---|
| `POST /api/message` | `to`, `text` | Direct `{seq,queued}` or broadcast counts |
| `POST /api/task` | `team`, `title`, optional `milestone`, `parent` | Created task card |
| `POST /api/task/<id>/state` | `state` | Updated task card |
| `POST /api/task/<id>/note` | `text` | Updated task card with note |
| `POST /api/task/<id>/assign` | `team` | Updated card; empty string unassigns |
| `POST /api/task/<id>/delete` | empty object | `{removed:<id>}` |
| `POST /api/inbox/ack` | `upto` | `{acked:<seq>}` |
| `POST /api/header` | `key`, `value` | Current header configuration |

Example task creation, with authentication material intentionally omitted:

~~~http
POST /api/task HTTP/1.1
Host: 127.0.0.1:7080
Origin: http://127.0.0.1:7080
Content-Type: application/json
X-Pizarra: 1

{"team":"reviewer","title":"Review the release boundary","milestone":"atlas-release"}
~~~

The inbox acknowledgement endpoint refuses a cursor above the oldest unread
window shown by the hub. An acknowledgement advances a high-water mark for
everything below it, so the server does not permit it to skip unseen work.

## Workflow mutations

| Route | JSON body | Effect |
|---|---|---|
| `POST /api/workflow` | `name`, `group` | Create an empty draft |
| `POST /api/workflow/<name>/step` | `team`, `milestone`, optional `after`, `eta` | Append a draft step |
| `POST /api/workflow/<name>/insert` | `team`, `milestone`, `after`, optional `eta` | Insert after one step |
| `POST /api/workflow/<name>/start` | empty object | Start ready roots |
| `POST /api/workflow/<name>/done` | optional `step`, `proof` | Complete an active step |
| `POST /api/workflow/<name>/error` | `why`, optional `step` | Halt the workflow |
| `POST /api/workflow/<name>/fixed` | `text` | Record repair and testing |
| `POST /api/workflow/<name>/verify` | `result`, optional `note` | Verify with `ok` or `fail` |
| `POST /api/workflow/<name>/abort` | `why` | Abort a running or halted workflow |
| `POST /api/workflow/<name>/delete` | empty object | Delete an eligible workflow |
| `POST /api/workflow/<name>/set` | `field`, `value` | Set plan `strict` or `eta` |
| `POST /api/workflow/<name>/step/<n>/set` | `field`, `value` | Set `team`, `milestone`, `after`, or `eta` |
| `POST /api/workflow/<name>/step/<n>/remove` | empty object | Splice out a draft step |
| `POST /api/workflow/<name>/undo` | optional `snapshot` | Undo once or restore a named snapshot |
| `POST /api/workflow/<name>/restore` | `data` | Restore a complete saved card |
| `POST /api/workflow/<name>/clone` | `to`, optional `group` | Clone into a new draft |

In completion and error bodies, `step` is a positive JSON integer or `"-"` for
the actor's single active step. On append, `after` is a dependency expression;
on insert, it is one JSON step number. Milestone titles are limited to 120
characters. Completion evidence and error/fix text are limited to 4096
characters.

`milestone` is the canonical English request field. For compatibility with
pre-1.2 clients, task and workflow routes also accept the established legacy
field `hito`, but never both names in one object. Hub responses and durable
records retain that established wire/storage field; pzweb projects the read
model documented here.

See [[Workflow Engine]] for lifecycle and authority rules.

## Teams, groups, projects, and applications

| Route | JSON body | Effect |
|---|---|---|
| `POST /api/team` | `name`; optional `speciality`, `parent`, `host`, `session`, `launch`, `prompt` | Create team |
| `POST /api/team/<name>/set` | `field`, `value` | Update one exposed field |
| `POST /api/team/<name>/remove` | empty object | Remove when integrity rules allow |
| `POST /api/group` | `name`, `members` array | Create group |
| `POST /api/group/<name>/remove` | optional `members` array | Remove members, or delete group when omitted |
| `POST /api/group/<name>/boss` | optional `boss` | Replace or clear administrator |
| `POST /api/group/<name>/project` | optional `project` | Replace or clear project label |
| `POST /api/group/<name>/exclude` | optional `excluded` string | Replace complete muted set |
| `POST /api/project/<name>/boss` | `boss` | Create or update project |
| `POST /api/project/<name>/remove` | empty object | Remove an unused project |
| `POST /api/app` | `name`, `team`; optional `repo`, `path`, `purpose`, `detail` | Create application |
| `POST /api/app/<name>/set` | `field`, `value` | Update one application field |
| `POST /api/app/<name>/doc` | `text` | Replace plain-text manual |
| `POST /api/app/<name>/undo` | `snapshot` | Restore a history point |
| `POST /api/app/<name>/project` | `project`, optional `role` | Set project relation |
| `POST /api/app/<name>/unproject` | `project` | Remove one relation |
| `POST /api/app/<name>/remove` | empty object | Remove application |

Exposed team fields are `prompt`, `speciality`, `parent`, `project`, `slave`,
`workdir`, `launch`, `session`, and `user`. A `launch` value is executed by the
hub when it creates the managed session; passing through this API does not make
the command safe.

`members` is always a JSON array. For group removal, omitting `members` deletes
the group, while an empty array is rejected rather than interpreted as
deletion. See [[Organization Model]].

## Files, backup, and fleet updates

| Route | JSON body | Effect |
|---|---|---|
| `POST /api/upload` | `to`, `name`, `id`, `offset`; optional `data`, `last`, `sha256` | Append a verified upload chunk |
| `POST /api/shared/delete` | `dir`, `name`; optional `recursive` | Delete one anchored entry |
| `POST /api/backup` | `dir`; optional `force` | Create a credential-bearing backup set |
| `POST /api/fleet/update` | optional `team`, `force` | Update one endpoint host or the fleet |

Upload offsets start at zero, data is base64, and the final chunk sets
`last:true` with the SHA-256 digest of the complete file. Publication occurs
only after offset and digest verification.

For deletion, `dir` is one team directory or `.` for the exchange root; `name`
is one entry, never a path. Recursive deletion must be explicit and is
destructive. See [[Files and Transfers]].

The built-in backup contains credentials and omits workflow undo snapshots and
legacy manual files. Fleet update replaces endpoint daemons, not the hub,
pzweb, frontend assets, configuration, or service units. Read
[[Backup Restore and Updates]] before either mutation.

## Runtime help and compatibility

`GET /api/help` is generated beside the route implementation and used by the
browser for contextual help. The public document defines the supported
contract; callers should still fail closed on an unknown required value or
outcome.

The help response preserves five established compatibility keys:
`ayuda`, `ruta`, `que`, `pasa`, and `ojo`. Their values and every browser label
are English. Treat these names as fixed wire keys, not localized prose.

## Resource limits

| Resource | Limit |
|---|---:|
| Simultaneous HTTP connections | 256 globally |
| Connections from one source address | 64 |
| Live SSE feeds from one source address | 16 |
| Mutation body | 64 KiB |
| One static asset | 2 MiB |
| Complete static tree | 32 MiB |
| Complete hub exchange budget | 12 seconds |

Hub deadline failures return `504` with `Retry-After: 5`. Limits are safety
boundaries, not published throughput targets.

## Client implementation checklist

- Authenticate every resource and use only the exact configured authority.
- Send mutations only with the required origin, media type, and `X-Pizarra`
  header.
- Generate exact route-specific objects; do not send unknown convenience keys.
- Treat `unknown` as “inspect first,” never “retry now.”
- Treat `applied_stale` as applied.
- Resume SSE with the last processed sequence, and reload after explicit
  `gap`.
- Do not infer loss from sequence jumps visible to a scoped identity.
- Keep browser bodies free of native credentials and actor fields.
- Respect the 1–200 pagination bounds and feature-specific limits.
- Re-read the source contract when upgrading beyond 1.2.0.

## Continue reading

- [[Web Console]] — the eight operational views using this API
- [[Native Wire Protocol]] — the authenticated upstream protocol
- [[Security Model]] — trust and transport boundaries
- [[Limitations and Compatibility]] — current scope
- [Versioned Web API](https://github.com/garacil/pizarra/blob/main/docs/web-api.md)
- [pzweb source](https://github.com/garacil/pizarra/blob/main/src/pzweb.pas)
