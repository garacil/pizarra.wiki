# Web Console

<code>pzweb</code> is Pizarra's private-network browser control surface. It
serves the bundled application and translates a deliberately narrow HTTP API
into authenticated hub commands. It never edits hub store files directly and
does not keep a competing copy of state.

## Eight focused views

| View | Operational purpose |
|---|---|
| Activity | Live durable messages, direction filters, connection state, session counters, explicit gap warnings |
| History | Paged journal summaries and on-demand complete bodies |
| Inbox | Non-consuming unread view, optional acknowledged history, explicit read acknowledgement |
| Files | One-level shared-directory browser and guarded deletion |
| Transfers | Chunked upload/download progress and whole-file SHA-256 verification |
| Workflows | Search, dependency map, lifecycle, editing, history, recovery |
| Tasks | Filtered board, cards, notes, assignment, state, creation, guarded deletion |
| Structure | Teams, groups, projects, applications, ownership, relations, manuals, history |

## Startup fails closed

Before it binds a socket, pzweb proves:

1. its config is a regular non-symlinked file with mode exactly
   <code>0600</code>;
2. <code>listen</code> is a non-wildcard IPv4 address;
3. every <code>allow_from</code> entry is valid IPv4 or CIDR;
4. configured Host and exact <code>http://</code> Origin agree;
5. Basic username and 64-hex password digest are present;
6. static and optional shared roots exist without symlink components;
7. its hub credential is bound to the configured non-console identity; and
8. that identity holds every required administrative family.

Required families:

~~~text
team group project app task workflow watch backup update header
~~~

This prevents a console that looks healthy but fails only after an operator
chooses a privileged view.

## Safe loopback example

Hub identity:

~~~ini
[team:90]
name = pzweb
speciality = Private operational web console
secret = <unique-web-team-secret>
tmux_session = -
delegate = team, group, project, app, task, workflow, watch, backup, update, header
~~~

Web configuration:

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
static = /usr/local/share/pizarra/web/apps
user = operator
password_sha256 = <64-lowercase-hex-digest>
~~~

~~~sh
chmod 600 /etc/pzweb/pzweb.conf
pzweb --config /etc/pzweb/pzweb.conf
~~~

The browser uses the original password, not its digest.

## Request boundary

Every request, including assets and error paths, requires:

- a source address admitted by <code>allow_from</code>;
- the exact configured Host; and
- valid HTTP Basic credentials.

Every mutation additionally requires:

- POST;
- the exact configured Origin;
- <code>Content-Type: application/json</code>;
- <code>X-Pizarra: 1</code>;
- an object body no larger than 64 KiB;
- no query parameters; and
- no unknown, duplicate, or incorrectly typed fields.

The server grants no CORS access and rejects preflight OPTIONS. It speaks direct
cleartext HTTP and is not proxy-aware. Ordinary TLS reverse-proxy Origin
behavior does not match this contract. Use loopback, an encrypted tunnel, or a
private encrypted overlay.

## Live activity

<code>GET /api/feed</code> bridges the native watch into Server-Sent Events.
It accepts a resume sequence through <code>Last-Event-ID</code>, or through
<code>?since=</code> when that header is absent.

Events include:

- <code>message</code> with sequence, timestamp, source, destination, text, and
  direction;
- <code>gap</code>, which terminates continuity and requires durable reload;
- <code>bye</code> for terminal protocol closure; and
- SSE comments as keepalives.

The Activity tab retains at most 300 messages in one browser tab. History
provides durable pagination. Terminal CSI styling is stripped and message text
is rendered through text nodes, never interpreted as markup.

## Mutation outcomes

The browser distinguishes:

| Outcome | Meaning | Correct response |
|---|---|---|
| Rejected | Hub policy returned <code>ok:false</code> | Correct the request; do not assume a change |
| <code>not_sent</code> | Request could not be written to the hub | Retry is safe |
| <code>unknown</code> | Request was written but acknowledgement was lost or malformed | Reload current state before retrying |
| <code>applied_stale</code> | Mutation succeeded but card refresh failed | Reload; do not repeat the mutation |

This is essential for safe administrative control over an unreliable network.

## Resource controls

- 256 simultaneous HTTP connections globally;
- 64 per source address;
- 16 SSE feeds per source address;
- 64 KiB request bodies;
- 2 MiB per static asset;
- 32 MiB complete preloaded static tree;
- a 12-second total hub-call budget.

Static assets load into memory at startup, so frontend changes require a
pzweb restart. Responses include content-derived ETags, same-origin Content
Security Policy, frame denial, MIME-sniffing denial, and referrer suppression.

## Service account boundary

Run pzweb under a dedicated <code>pzweb</code> account. It needs only:

- read access to its owner-only config and web assets;
- network access to the hub;
- narrowly granted optional shared-file access; and
- no access to the hub master config, store, or hub user's terminal server.

## Screenshots

| Activity | Workflow control |
|---|---|
| [![Activity](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-activity.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-activity.png) | [![Workflows](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-workflows.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-workflows.png) |
| Tasks | Structure |
| [![Tasks](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-tasks.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-tasks.png) | [![Structure](https://raw.githubusercontent.com/garacil/pizarra/main/screenshots/web-structure.png)](https://github.com/garacil/pizarra/blob/main/screenshots/web-structure.png) |

See the complete [[Gallery]], [[Web API]], [[Security Model]], and the canonical
[web-console documentation](https://github.com/garacil/pizarra/blob/main/docs/web-console.md).
