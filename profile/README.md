<p align="center">
  <img src="img/logo.png" alt="RustPost" width="320">
</p>

<p align="center">
  <strong>A free, open-source mail suite: mail server, webmail, calendars, contacts and admin console in one Rust binary.</strong><br>
  <a href="https://www.rustpost.org">Website</a> ·
  <a href="https://www.rustpost.org/en/docs/">Documentation</a> ·
  <a href="https://www.rustpost.org/es/">Español</a>
</p>

---

RustPost is a complete mail system for organisations that want to run their own: SMTP and IMAP with modern TLS, an Outlook-style webmail, shared calendars and contacts, server-side filters, end-to-end encryption and a web admin console. It runs on PostgreSQL and is built to grow from one server to several.

**No open core.** Everything is AGPL-3.0-or-later: no paid edition, no licence keys, no user limits.

> RustPost works, but it still needs testing and may have bugs. Keep backups and tell us what you find.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/webmail-inbox-dark-en-720.png">
  <img src="img/webmail-inbox-light-en-720.png" alt="The RustPost webmail: folders, message list and reading pane" width="720">
</picture>

## What it does

- **Mail server**: SMTP with SPF, DKIM, DMARC, DNSBL and antispam scoring; submission on 465/587; IMAP4rev2 and IMAP4rev1 with IDLE, CONDSTORE and QRESYNC; DANE and MTA-STS for outbound mail, with DNSSEC validated in the server.
- **Webmail**: Outlook-style layout, conversations, keyboard shortcuts, light and dark themes, English and Spanish.
- **Calendars**: CalDAV for Apple Calendar, Thunderbird and DAVx5, sharing, free/busy and invitations by email.
- **Contacts**: CardDAV, shared address books, groups, a global address list and recipient suggestions.
- **Filters**: Sieve with ManageSieve, a visual rules editor and out-of-office replies.
- **Encryption**: OpenPGP and S/MIME in the browser, end to end; keys published with WKD.
- **Admin console**: domains, users, a DNS check with DKIM rotation, antispam and blocklists, a tracking center and logs.
- **Certificates**: built-in ACME (Let's Encrypt), renewed without a restart.
- **Setup**: Docker images, Autodiscover and autoconfig for mail clients, one PostgreSQL database.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/webmail-calendar-dark-en-720.png">
  <img src="img/webmail-calendar-light-en-720.png" alt="The calendar's week view" width="720">
</picture>

## Repositories

| Repository | What it is |
|---|---|
| [rustpost-server](https://github.com/Rust-Post/rustpost-server) | The Rust core: SMTP, IMAP, JMAP, CalDAV/CardDAV, ManageSieve, the admin API and the `rustpost` binary |
| [rustpost-web](https://github.com/Rust-Post/rustpost-web) | The webmail and the admin console (React + MUI) |

## Try it

The [installation guide](https://www.rustpost.org/en/docs/installation/) starts a server with Docker Compose and PostgreSQL. Container images are published to `public.ecr.aws/u7v0p2s3/rustpost-server` and `ghcr.io/rust-post/rustpost-server`.

## Contribute

Issues and pull requests are welcome. Contributions are accepted under the [Developer Certificate of Origin](https://developercertificate.org/) (`git commit -s`); see [CONTRIBUTING.md](https://github.com/Rust-Post/rustpost-server/blob/main/CONTRIBUTING.md). We do not use code from other mail servers, so please do not submit any.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/admin-dns-dark-en-720.png">
  <img src="img/admin-dns-light-en-720.png" alt="The admin console's DNS check" width="720">
</picture>
