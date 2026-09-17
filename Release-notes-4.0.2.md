# Release notes 4.0.2

**Status:** released 2026-09-17 · **Previous version:** 4.0.1 · **Type:** patch

## What this release fixes

4.0.2 is a reliability and data-isolation patch. It fixes confirmed failure paths in sending, session changes, IMAP, calendar processing, AI streaming and Microsoft integration configuration. It adds no user-facing feature. Apply the included calendar-invitation outbox migration before deploying workers; no configuration change is required.

## Public feed availability

- Anonymous calendar-feed requests now consume their public request budget before a database lookup. Requests over the budget receive the existing non-enumerating `404 Not found` response with `Retry-After`, without querying PostgreSQL.

## Mail delivery and sessions

- Partial SMTP acceptance and partial-recipient retries preserve the original To, CC and BCC roles without unsafe duplicate delivery.
- Durable idempotency protects uncertain SMTP outcomes; a changed request cannot reuse a completed key.
- Delayed compose and API-auth callbacks are tied to their originating session, preventing an earlier session from altering a new editor.
- Reopened drafts retain BCC, selected alias, reply headers, editable format, signatures and historical UIDVALIDITY identity. Plaintext signatures survive save/reopen/send without losing literal text or line boundaries.
- Deploy migrations `0085_calendar_invitation_outbox_claim.sql` through `0093_draft_composition_metadata.sql` in order before running updated workers or the mail-send route. Do not bulk-reset existing `uncertain` delivery rows.

## Calendar and AI reliability

- Calendar invitation and cancellation outbox rows use durable claims, checkpoints and explicit uncertain states, preventing unsafe automatic redelivery.
- Calendar workers retire before queue drain after errors or timeouts, allowing healthy replacements to process queued work.
- Chat-completions SSE treats an upstream EOF without a documented terminal event as incomplete rather than successful.

## Integration configuration

- Microsoft integration settings apply as an exact saved configuration at runtime; removed fields are cleared immediately.

## Verification

The release commit passed full backend and frontend CI: exact-SHA verification, typecheck, build, lint, tests and dependency audit.

See the [Changelog](https://github.com/Dragonk/Inboxora/blob/main/docs/CHANGELOG.md) for the concise release record.
