# Access Scheduler

**Remote support access that only exists because someone said yes — and can prove it afterwards.**

![Java 21](https://img.shields.io/badge/Java-21-informational)
![Spring Boot 3](https://img.shields.io/badge/Spring%20Boot-3-6DB33F)
![Website](https://img.shields.io/badge/website-access--scheduler.de-1f6feb)
![On-premises](https://img.shields.io/badge/deployment-on--premises-blue)
![Targets](https://img.shields.io/badge/targets-Windows%20Server%20%7C%20Linux-0078D4)
![UI](https://img.shields.io/badge/UI-DE%20%2F%20EN-lightgrey)
![Version](https://img.shields.io/badge/version-0.3-success)

🌐 **Product page: [access-scheduler.de](https://access-scheduler.de/)** — datasheets, the BSI
OPS.1.2.5 mapping and a sample works agreement, all public (German).

**[→ Try it · request a trial](https://access-scheduler.de/testversion.html)**

---

## The problem

A vendor has to touch a server that runs at the customer's site. So the engineer calls the
customer's IT contact, who reads out a TeamViewer or AnyDesk code. If that person is in a meeting,
on holiday or sick, the ticket waits. Meanwhile the connection password has been valid for years —
also at night, also at weekends — and nobody can say afterwards who was on which machine, when, and
why.

In German public bodies this collides with written rules: works agreements (*Dienstvereinbarungen*)
and BSI IT-Grundschutz **OPS.1.2.5 (Fernwartung)** require remote access to be approved, time-limited
and traceable. Spreadsheets and phone calls do not satisfy that.

Access Scheduler turns the call into an approval:

- the engineer **requests** a window, with a reason and a ticket number,
- someone from the customer's house **approves** — asynchronously, or via a substitute while away,
- the connection **only works inside that window**, and the password is rotated when it ends,
- every step lands in a **hash-chained audit log** that works councils and data protection officers
  can read themselves.

> **Commercial product, source available on request.**
> This repository is a showcase: screenshots, architecture notes and links to the public documents.
> The code lives in a private repository — happy to walk through it live.

![Request → approve → connect → watch → audit](screenshots/flow.gif)

---

## How it works

Five steps, none of which needs training.

| 1. Request | 2. Approve |
|---|---|
| ![New access request](screenshots/1-request.png) | ![Approver decision](screenshots/2-approve.png) |
| The engineer picks the target machine, states reason and ticket, and asks for "now" or a scheduled window. Approvers are notified by e-mail immediately. | An approver from the customer's house approves, denies with a reason, or proposes another window. Absence → substitute → escalation team, configured per team. Nobody can approve their own request. |

| 3. Connect | 4. Watch live |
|---|---|
| ![Session with one-time credentials](screenshots/3-connect.png) | ![Read-only live view](screenshots/4-watch-live.png) |
| Inside the approved window the server sets a **one-time AnyDesk password** and hands it over. Optionally it signs the engineer into a dedicated Windows account, so they never see the password. At window end: password rotated, session cut, account logged off and disabled. | For selected machines, approvers can watch the running session read-only. The engineer is told beforehand, every opening is audited, and **no screen content is stored**. |

| 5. Audit |
|---|
| ![Hash-chained audit log](screenshots/5-audit-log.png) |
| Append-only, encrypted, hash-chained: any edited, removed or inserted entry breaks the chain at that point — and the integrity check points at the broken entry. On SQL Server the log is additionally a **ledger table**. Filter, export to CSV/JSON. Works council and data protection officer get their own **read-only account**. |

*(UI ships in German and English; screenshots are from the German pilot setup on a real Windows
Server 2025 test VM. Credentials are blurred.)*

## What makes it different

- **Brokered, not just logged.** Credentials exist only inside the approved window. Out-of-window
  access is blocked, not merely recorded — and revoking an approval terminates a running session.
- **Two-clock timing model.** Approval SLA and the access window are tracked separately, so waiting
  for approval doesn't eat the maintenance slot. Quick requests start counting from approval or
  first login.
- **Approvals that don't stall.** Full and window-scoped substitution (chainable), plus team-based
  approval with threshold fallback. Delegations are flagged in the audit trail.
- **Runs inside the fence.** On your own Windows Server. No connection to the vendor, no automatic
  update lookup, no third-party content in the UI — no CDN fonts, no analytics, nothing that phones
  home.
- **Nothing sensitive passes through it.** Server and agent broker access and store metadata only;
  the screen stream stays between AnyDesk on the target and the engineer.

## Under the hood

| Area | Implementation |
|---|---|
| Backend | Java 21, Spring Boot 3, Spring Security, JPA / Hibernate |
| Frontend | Server-rendered Thymeleaf, no JS framework, no CDN dependencies, dark mode, i18n (DE/EN) |
| Database | Embedded database, no separate administration — or Microsoft SQL Server with ledger table for the audit log |
| Target machines | Windows Server or Linux, each with a small agent. The agent dials out to the server, so **no inbound port** needs opening on the target. |
| Agent | Go, single dependency-free binary: native Windows service and systemd unit. Long-polling, mTLS with a machine certificate, signed self-update distributed from the console |
| Windows sign-in | Credential Provider DLL in C, named-pipe IPC with a SYSTEM-only ACL (Windows targets only) |
| Remote-access tooling | AnyDesk (bring your own licence) via local CLI, TeamViewer on request — both behind a common `RemoteAccessProvider` interface |
| Auth | Seven roles (requester, approver, substitute, team lead, secretariat, auditor, admin), per-role mandatory 2FA, Argon2id, forced first-login password change, lockout after failed attempts |
| Transport & crypto | TLS for the web UI, mutual TLS for agents, encrypted audit data at rest, HMAC hash chain |
| Notifications | E-mail through your own mail server, with iMIP calendar invites (`.ics`, `METHOD:REQUEST`) that update when a window changes |
| Install | Guided browser setup; per-machine agent packages generated by the server; updates by re-running the installer — data and settings survive |

## Built for an audit, not for a demo

The parts that decide whether a project actually goes live are written, not promised:

- **Mapping of BSI OPS.1.2.5**, requirement by requirement, showing what the product covers and what
  stays with the operator.
- **Data-protection information sheet**: what is stored, for how long, who can read it — and what is
  never stored.
- **Sample works agreement** (*Muster-Dienstvereinbarung Fernwartung*), modelled on published
  agreements and matched to the product.
- **Security/CRA**: coordinated disclosure with fixed response times, five years of security updates
  per release, CycloneDX SBOM shipped with every installation.

All of it is public at [access-scheduler.de](https://access-scheduler.de/#unterlagen) — no login, so
you can forward it to a works council before anyone has to talk to me.

## Testing

Beyond unit and integration tests, every release goes through an end-to-end pass on real virtual
machines — Windows Server 2025 and Debian, each with a real AnyDesk install: request, approval, live
session, the connection cut at window end, and the agent's self-update.

## Status

**Pilot-ready (v0.3).** Looking for first pilot customers among software vendors with
customer-hosted installations, and among public bodies that have to make remote support defensible.

- 60 days free, on your own server, with your real service provider
- Licence per installation and year, tiered by number of target machines, XRechnung on request
- For public bodies the amount typically stays below the direct-award thresholds

**Interested in a demo?** [kontakt@access-scheduler.de](mailto:kontakt@access-scheduler.de) or via my
GitHub profile. Everything else — trial download, datasheets, pricing on request — is on
**[access-scheduler.de](https://access-scheduler.de/)**.

## Security

Please report vulnerabilities to **security@access-scheduler.de**, not through public issues.
Acknowledgement within 2 working days, first assessment within 5, critical fixes targeted at 14 days,
disclosure coordinated with you. Full process: [Security / CRA](https://access-scheduler.de/dokumente/sicherheit.html).

---

© 2026 Jannis Tjark Folger — all rights reserved. The screenshots and this description may be shared;
the software itself is proprietary.
