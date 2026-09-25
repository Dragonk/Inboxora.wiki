# Inboxora 4.1.0

**Released:** 2026-09-25  ·  **Previous version:** 4.0.4

Inboxora 4.1.0 adds native provider integrations and unified read/write account management.

## Highlights

- **Google accounts:** mail uses the Gmail API; calendars use Google Calendar API; contacts use Google People API.
- **Microsoft accounts:** mail, calendars and contacts use Microsoft Graph. Existing Microsoft accounts can be upgraded in place without creating a second account.
- **Read/write calendars:** calendar data can be viewed and written back for Google Calendar and Microsoft Graph, with account-scoped authorization and safe confirmation for provider collection operations.
- **Read/write contacts:** contact books can be synchronized and updated through Microsoft Graph and Google People API, with explicit account/book ownership.
- **CardDAV and CalDAV:** address books and calendars remain supported with read/write synchronization where the server permits it.
- **Traditional mail remains available:** IMAP/SMTP continues to work, including Google app-password setups.
- **Unified settings:** Calendar and Contacts account/resource views are responsive, grouped by provider account, and keep visibility, sync, diagnostics and permissions distinct.
- **Safer synchronization:** provider cancellation, retries, idempotency, ownership checks and uncertain-operation recovery prevent duplicate or unsafe remote changes.

## Upgrade notes

Apply migrations in order through `0138_calendar_color_overrides.sql`; the migration runner handles the complete chain. Review provider/API enablement and requested OAuth scopes before enabling Calendar or Contacts. No real provider writes were performed during validation.

Validation covered frontend/backend builds and tests, PostgreSQL migration and integration gates, responsive Playwright browser coverage, documentation screenshots, multi-architecture GHCR images, and signed Android/Windows/Linux release artifacts.
