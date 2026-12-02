# Chief-of-staff MCP gateway

One MCP server that gives any AI client mail, calendar and file access across several Google Workspace, Microsoft 365 and Proton accounts, with the account as a parameter.

> Case study. The code is private; this repo describes the work.

## The problem

I work across several mailboxes: two Google Workspace tenants, one Microsoft 365 tenant, and one Proton mailbox. The built-in connectors in AI apps reach one Google account at a time, do not reach Microsoft and Proton together, and cannot reach Proton at all, because Proton is end-to-end encrypted and has no content API.

The obvious fix, one MCP server per account, is expensive in a way that is easy to miss. Every connected server's tool schemas are injected into every request. A general-purpose Microsoft 365 server alone exposes about 250 tools. Four of those would cost tens of thousands of tokens on every turn before any work happened.

And it is a vault on the internet: credentials for four mailboxes behind one public endpoint, which an AI agent can ask to send mail.

## What I built

- **One gateway, about sixteen narrow tools.** `accounts_list`, `mail_search`, `mail_get`, `mail_draft`, `mail_send`, attachment tools, `files_search/read/write/update`, `cal_agenda`, `cal_conflicts`, and a small shared memory any client can read and write. Every tool takes an `account` argument. The whole schema is a couple of thousand tokens.
- **Provider adapters behind one interface.** Gmail API for the Workspace tenants, Microsoft Graph for the 365 tenant, IMAP for Proton through a self-hosted Proton Mail Bridge. Agents never learn which backend an account uses.
- **Readable content, not raw bytes.** Text is pulled server-side out of PDFs, Word and Excel attachments, so an attachment costs tokens in proportion to its prose, not its file size. Meeting invites in `.ics` attachments come back as a structured `calendar` field with correct time zones.
- **Per-client bearer tokens.** Each AI client (a CLI agent, scripts, other assistants) gets its own token, revocable on its own, and its label is recorded on every audited action.
- **A read-only feed endpoint** for a separate assistant's morning briefing, with its own token and a contract kept byte-compatible across changes.

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    C1[CLI coding agent]
    C2[Other AI assistants]
    C3[Scripts]
    BRIEF[Briefing assistant]
  end

  subgraph Gateway service - public
    AUTH[Per-client bearer auth]
    MCP[MCP server<br/>~16 tools, account param]
    FEED[Read-only mail feed]
    ROUTE[Account router]
    SENDGATE[Send allowlist]
  end

  subgraph Adapters
    GMAIL[Google adapter<br/>mail, drive, calendar]
    GRAPH[Microsoft Graph adapter<br/>mail, OneDrive, calendar]
    IMAP[IMAP adapter]
  end

  DB[(Postgres<br/>encrypted credentials,<br/>audit log, memory)]

  subgraph Private network only
    BRIDGE[Proton Bridge container<br/>login on volume,<br/>cache on ephemeral disk]
  end

  C1 & C2 & C3 --> AUTH --> MCP --> ROUTE
  BRIEF --> FEED --> IMAP
  ROUTE --> GMAIL
  ROUTE --> GRAPH
  ROUTE --> IMAP
  MCP --> SENDGATE
  ROUTE --> DB
  IMAP --> BRIDGE
```

Three services on one hosting project: the gateway (the only public surface), the Proton Bridge container, and Postgres. Postgres and the bridge are reachable only on the private network. Account credentials are stored encrypted with a key that lives in the gateway's environment, never in the database, so a database leak alone yields nothing usable.

The project started as a scheduled briefing system that posted daily digests into a chat tool. Over time the useful part turned out to be the gateway itself, so the briefing runner, relay integration and unused tables were removed and the gateway was kept as a general-purpose connector.

## Engineering decisions worth noting

- **One gateway with the account as a parameter, not one server per account.** Tool schemas are paid for on every request. Measured on the live endpoint, the first version cost about 1,000 tokens for its tool list; the current one costs a couple of thousand. Per-account servers or a full provider MCP would have cost an order of magnitude more, every turn.

- **Two independent switches before any mail leaves.** `mail_draft` is the default write path and writes to the account's Drafts folder; nothing is transmitted. `mail_send` is refused unless that account is on a send allowlist, which starts empty, and the refusal itself tells the agent to save a draft instead. The send capability is also a separate OAuth scope decision: scopes are fixed at consent, while the allowlist is reversible at any time. Every draft, send and refusal goes to an audit log with the calling client's label. The plan is to read a month of drafts before any account goes on the allowlist.

- **Picking the auth path that does not expire.** Google's restricted mail scopes require a security assessment for public apps, and apps left in testing mode lose their refresh tokens every seven days. Workspace-internal OAuth apps are exempt from both, so each Workspace tenant gets its own internal client. Microsoft uses a public client with PKCE and no secret, after tenant admin consent. Proton has no API, so it is IMAP through Bridge.

- **Proton Bridge: persistence is for state, not caches.** Bridge was run headless in a container with its data on a persistent volume. The initial sync filled the 5 GB volume two-thirds of the way through and wedged Bridge into an error state for a week. I first concluded the platform's volume cap blocked it and that a paid plan, another host, or giving up end-to-end encryption was needed. All three were wrong. What must survive a restart is the login, about 100 KB. The 4.5 GB that filled the disk was a cache of message bodies, and the container's own filesystem had over a terabyte free. Moving the cache there with a symlink took the volume from full to 1%, and Bridge recovered on its own. The accepted trade: a redeploy restarts the sync (a few hours), but Bridge serves IMAP while syncing, and since the login persists, a resync is never a re-login.

- **Proton quirks stay opt-in per account.** Bridge issues its own IMAP username, presents a self-signed certificate, and speaks STARTTLS rather than implicit TLS. Each of those is a per-account setting, so relaxed certificate checking applies only to a mailbox reached over the private network, never globally. Bridge's ports are never exposed publicly.

- **HTML-only mail.** Some multipart messages carry only an HTML part plus attachments. The MIME parser returns an empty text body for those with no error, so feeds silently returned blank bodies, and search snippets showed raw HTML or a nested MIME boundary. Body and snippet now go through one function: the text part if present, otherwise a dependency-free HTML-to-text conversion.

- **Meeting invites in the sender's time zone.** Many invites carry the meeting time only in the `.ics` attachment, and Outlook invites use Windows zone names that standard libraries do not resolve. The gateway parses the first event itself and derives offsets from the invite's own time-zone block when the name is not a standard one.

- **Failures say what failed.** An unhandled asynchronous IMAP error once killed a process after its work had succeeded, so the platform reported a failure for a job that had finished. The IMAP client now handles those errors and reconnects, and server rejections carry the server's actual reason (for example "no such user") instead of a generic "command failed". Large Gmail searches are capped at a bounded number of in-flight requests, because fanning out per result hit per-user rate limits.

## Outcome

- Live, serving four mailboxes across three providers through one connector, with drafts as the default and sending off by default.
- Replaced a set of single-account connectors and a planned per-account server layout; one AI subscription now searches all accounts in one place.
- The Proton mailbox, which no AI connector could reach, is available to any client and to a separate assistant's daily briefing.
- A smoke script connects, searches and reads each account directly, outside MCP, for diagnosis.

## Stack

- Node / TypeScript, official MCP SDK over streamable HTTP
- Gmail, Drive and Calendar APIs; Microsoft Graph; IMAP (imapflow, mailparser)
- Proton Mail Bridge in its own container, built from the official package
- Postgres, AES-GCM encryption for stored credentials
- Railway (containers, private networking, managed Postgres)
