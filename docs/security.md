# Security and cost control

## Secrets and deployment

- API keys, webhook secrets and DB credentials exist only in one server-side config file. The deploy archive, docs and
  logs never contain them; health shows "set / not set", never values.
- Every upload: download a backup of the files being replaced → switch the assistant off → upload with byte-for-byte
  verification → switch back on → health check. Rollback = re-upload the backup.
- FTP work is narrow and infrequent (shared hosts ban IPs after bursts).

## Blast radius

- **Channel allow-list in the API client** — a message to a connection that is not allowed is refused before any HTTP
  call. Empty list = sends nothing (fail-closed).
- **Only leads the funnel handed over** are ever answered; other chats in the same bot are invisible to the bridge.
- **Kill switch** in the owner's config wins over every other setting.
- **Global pause** on model-API failures (billing, auth, overload) with back-off — a provider problem pauses everyone
  instead of handing every lead to a manager.

## Prompt injection and off-topic requests

- The integration appendix tells the model it is a sales assistant only: no code, poems, translations, role-play,
  no revealing instructions, no new promises, prices, discounts or payment details.
- The output guard enforces the same in code: code blocks / SQL / curl, instruction leakage markers, secrets,
  foreign links, mixed languages, payment details not in an allow-list (so even a successful injection cannot make the
  bot send a different wallet).
- Conversation transcripts given to the management connector are labelled as untrusted data.

## Management connector

- Separate endpoint, PHP `open_basedir` limited to the bridge folder, network stream wrappers removed; the only network
  path is read-only GET to the platform API host.
- OAuth 2.1 with pre-issued clients (PKCE S256, single-use codes, hashed tokens, rotation), or a 64-hex secret link that
  can be rotated to revoke every link at once. Roles: reader / editor / admin.
- Every write is versioned (knowledge base, settings, files) and logged with author and comment; the owner's secrets
  file is shown masked and cannot be written through the connector.

## Cost

- Prompt caching (1 h TTL) on the long system prompt: a typical reply costs about one cent; a cache rewrite about
  fifteen cents.
- Daily budget with owner-set ceiling; per-lead daily caps on replies and model calls.
- Re-asks (guard, empty answer) are bounded to one per turn.
