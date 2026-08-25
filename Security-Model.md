# Security Model

Pizarra coordinates terminal processes that may edit code, execute commands,
and operate durable project state. Its security boundary therefore includes
credentials, networks, service accounts, terminal servers, launch commands,
messages, files, logs, databases, and backups.

> Pizarra 1.2.0 is intended for a trusted private network. It is not an
> Internet-edge service.

## Threats the implementation addresses

- unauthenticated access to hub state;
- a team credential claiming another identity;
- a delegated service calling a command family it was not granted;
- malformed, ambiguous, duplicated, or oversized JSON input;
- browser requests from an unapproved address, Host, or Origin;
- path traversal, symlink following, partial file publication, and overwrite;
- slow peers consuming unbounded HTTP resources;
- lost delivery acknowledgements causing silent loss;
- corrupt or incomplete transfers being published; and
- accidental restore into a live or unintended store.

## Boundaries it does not replace

Pizarra cannot make these safe:

- an attacker holding the hub master credential;
- an attacker controlling the hub account or process;
- mutually untrusted teams sharing one operating-system account;
- hostile content interpreted as instructions by a terminal worker;
- an observer on the cleartext native or HTTP path;
- an unsafe operator-approved launch, update, recursive deletion, or restore;
- a false claim that a test passed; or
- the absence of an external backup and recovery policy.

## Credential binding

The hub has one master credential and one unique credential per team.

- A team secret can identify only as its bound team.
- Delegation adds explicit capabilities without changing attribution.
- Empty, duplicate, and master-equal team credentials prevent startup.
- Enable <code>master_console_only = on</code> after every non-console identity
  has its own credential.

Delegated families are security capabilities:

~~~text
team group project app task workflow watch backup update header
~~~

Examples:

- <code>watch</code> can expose wider traffic;
- <code>backup</code> creates a credential-bearing artifact;
- <code>update</code> can replace and restart endpoint executables;
- <code>header</code> changes context delivered to the fleet; and
- organization/workflow families can redirect authority or work.

Grant the minimum necessary set.

## Direct-push exception

Remote push currently authenticates the daemon delivery request with the hub
master credential. The remote daemon must hold it.

Do not copy the master into a team slot. Prefer reverse dial, which uses the
team-bound credential and avoids distributing the master. Treat every
direct-push host as part of the hub's master-credential trust domain.

## Cleartext transport

Native hub and daemon traffic uses authenticated shared secrets but no
encryption. pzweb uses HTTP Basic authentication over cleartext HTTP and does
not provide TLS.

Required external controls:

- explicit loopback or private-address binding;
- exact firewall peers;
- reverse dial where possible;
- an independent private encrypted network or local tunnel across machines;
- no public Internet exposure; and
- full mutation-flow validation before any unusual HTTP intermediary.

Authentication is not confidentiality.

## Web safeguards

pzweb refuses startup unless:

- its config is regular, non-symlinked, and mode <code>0600</code>;
- its listener is non-wildcard IPv4;
- source allow rules are valid IPv4/CIDR;
- Host and exact <code>http://</code> Origin agree;
- Basic credentials are complete;
- static and optional shared roots contain no symlink component;
- the hub credential is bound and cannot act as console; and
- every required delegated family is present.

All requests require source admission, exact Host, and Basic credentials.
Mutations additionally require exact Origin, JSON media type,
<code>X-Pizarra: 1</code>, no query, a body at most 64 KiB, and an exact
route-specific object shape.

The stored password value is an unsalted SHA-256 digest. Use a long unique
random password and protect the file as the effective credential.

## Terminal execution

Configured <code>launch</code> text is passed to a shell. It is executable code.

- Restrict organization mutation authority.
- Review launch values as carefully as service-unit commands.
- Use a dedicated account per trust domain.
- Give the account only required files, processes, terminals, and sockets.
- Keep session names, work directories, and users fixed and validated.
- Never derive a launch command from untrusted message content.

Bracketed paste preserves one multiline delivery. It does not make the message
safe or separate instructions from data for the receiving program.

Activity sampling and automatic Enter behavior are opt-in. Enable them only for
understood, isolated sessions.

## Files and transfers

The exchange layer restricts names, depth, sizes, offsets, symlinks, overwrite,
and atomic publication. SHA-256 checks integrity.

It does not perform malware scanning, content classification, or independent
signature verification. Do not execute a file merely because its digest
matches.

## Persistence and backup

The following may all contain sensitive information:

- hub and endpoint configuration;
- journal and task text;
- workflow evidence;
- application manuals;
- shared files;
- SQLite history;
- logs;
- receipt state; and
- backups.

Use owner-only permissions and encrypted storage where the host threat model
requires it.

Built-in backups include hub credentials by design. Keep them outside Git,
outside pzweb assets, and outside shared exchange space.

## Update trust

Endpoint updates are size- and SHA-256-verified, installed atomically, tested,
and rolled back after a failed version gate. They are not signed by an
independent release key. Control of the hub and release directory remains part
of the trusted boundary.

## Deployment checklist

- [ ] Every public placeholder was replaced with a unique high-entropy value.
- [ ] Master and team credentials are distinct; all team credentials are
  unique.
- [ ] Direct push is absent, or every master-holding host is an accepted trust
  exception.
- [ ] <code>master_console_only = on</code> is enabled.
- [ ] Config and receipt state are owner-only and outside Git.
- [ ] Hub, daemon, and web listeners use explicit addresses and firewalls.
- [ ] Cross-host traffic has an independent encrypted boundary.
- [ ] pzweb source, Host, Origin, and Basic credentials are exact.
- [ ] Delegated families are minimal.
- [ ] Service accounts and launch commands were reviewed.
- [ ] Activity sampling and auto-enter are deliberate opt-ins.
- [ ] Shared-file permissions cannot escape the intended root.
- [ ] A secret-bearing backup was verified and restored in isolation.
- [ ] Release-directory writes and update authority are controlled.
- [ ] Operators understand unknown outcomes and explicit live-stream gaps.

## Reporting a vulnerability

Do not open a public issue for a suspected vulnerability. Follow the
[security policy](https://github.com/garacil/pizarra/blob/main/SECURITY.md) and
send only synthetic, redacted reproduction material.

Continue with [[Deployment Topologies]], [[Files and Transfers]],
[[Backup Restore and Updates]], and [[Limitations and Compatibility]].
