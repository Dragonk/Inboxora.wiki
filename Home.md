# Inboxora Wiki

**Inboxora** is a self-hosted unified inbox for email, contacts and calendars, with
IMAP/SMTP, native Google/Microsoft APIs, CalDAV and CardDAV.

Latest release: **[Inboxora 4.3.1](Release-notes-4.3.1)**.
[Downloads](https://github.com/Dragonk/Inboxora/releases/tag/v4.3.1) ·
[Upgrading](Upgrading#upgrading-to-431) · [Archive](Archive)

4.3.1 is a maintenance release for 4.3.0. Expanded mail threads no longer show duplicate rows
for provider/folder copies of the same logical message, and it also includes native-provider push,
CardDAV, message-rendering, font and CI reliability fixes. No new database migration or environment
setting is required.

![Inboxora mail list](https://raw.githubusercontent.com/Dragonk/Inboxora/v4.3.1/media/screenshots/mail-inbox-desktop.png)

## Start here

| Task | Guide |
| --- | --- |
| Install the server, Docker images or native apps | [Installation](Installation) |
| Create an account and learn the workspace | [Getting started](Getting-started) |
| Read, compose, schedule and organize mail | [Email and threading](Email-and-threading) |
| Manage accounts, defaults, appearance and retention | [Configuration](Configuration) |
| Configure Google/Microsoft applications and consent | [Provider setup](Provider-setup) |
| Connect external AI applications with MCP | [External AI applications (MCP)](MCP) |
| Use events, invitations, recurrence and calendars | [Calendar](Calendar) |
| Manage books or connect other DAV clients | [Contacts and DAV](Contacts-and-DAV) |
| Connect CalDAV or ICS subscriptions | [External calendars](External-calendars) |
| Configure Web Push and native notifications | [Notifications](Notifications) |
| Navigate on a phone or tablet | [Mobile navigation](Mobile-navigation) |
| Upgrade while preserving data and credentials | [Upgrading](Upgrading) |
| Move a MailFlow 3.3.0 deployment | [Migrating from MailFlow](Migrating-from-MailFlow) |
| Diagnose an error or inspect maintenance progress | [Troubleshooting](Troubleshooting) |
| Secure or contribute to the application | [Security](Security) / [Development](Development) |

## Release documentation

[Release notes 4.3.1](Release-notes-4.3.1) contains the current maintenance changes,
limitations and migration order. **[Archive](Archive)** contains every older release-note
page, including 4.3.0 and 4.2.0. The Archive sidebar group is collapsed; existing page URLs and release
bookmarks remain valid. [Development changes](Release-notes-Unreleased) is reserved for
work after the latest release.

## Platforms and integrations

Use the web app or install it as a PWA, connect a Windows/Linux desktop app, or use the Android
app. Native apps connect to your existing server. Android notifications while the app is closed
require a UnifiedPush distributor; synchronization and device notifications are separate.

Mail accounts keep their configured IMAP/SMTP or native Gmail/Graph transport. Switching a
mailbox is explicit and in place. Calendar/contact authorization and per-collection write-back
are separate choices. Local metadata and selected caches are stored by Inboxora; cache expiry
never deletes the provider's mail. Read the relevant guide before enabling remote collection
deletion, which is distinct from local disconnection.

## About this Wiki

The reviewed source is in
[`docs/wiki/`](https://github.com/Dragonk/Inboxora/tree/main/docs/wiki) and is published with
`scripts/publish-wiki.sh`. Propose documentation changes in that source so they are reviewed
with the application. Screenshots live in the main repository and are checked by CI.

Inboxora is an independent [MailFlow](https://github.com/maathimself/mailflow) fork by
[Dragonk](https://github.com/Dragonk), with thanks to upstream author
[maathimself](https://github.com/maathimself), under
[AGPL-3.0-only](https://github.com/Dragonk/Inboxora/blob/main/LICENSE).
