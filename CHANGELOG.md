# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2] - 2026-12-29

### Fixed
- Aggregate all `/app/settings/edit/<slug>/<id>` links inside `readConnectedApps()` without hiding collapsed accordion items or dropping app names containing parentheses/slashes (e.g. `ChatGPT (OpenAI)`, `OpenRouter`, `Stripe`, `Twilio`, `HTTP Request/Outgoing webhook`). Previously returned only 11/35 app groups during security audits.
- Added `aggregateConnectedAppLinks()` pure helper with default label redaction and expanded the fallback regex to preserve parentheses/slashes when no edit links exist.

## [1.1.1] - 2026-12-24

### Fixed
- Detect unauthenticated blank Albato SPA shells in `gotoAlbato()` via same-origin `/app/api/user/profile` HTTP status check (`401`/`403`) and login route detection (`isAlbatoAuthFailure()`), preventing `history`/`diagnose` from silently returning `[]` when signed out.
- Updated `scripts/install-adapters.sh` from deprecated `opencli validate albato` to `opencli adapter check albato` for OpenCLI 2.x compatibility.

## [2026-12-04] - 2026-12-04

### Maintenance
- Auto-sanitize privacy files and local paths (`0dbed3f`)

## [1.1.0] - 2026-09-16

### Added
- Multi-page pagination traversal across all pages for `opencli albato automations`.
- Added `--all-pages` flag to list automations across all pagination screens.
- Increased maximum `--limit` from 100 to 500.
- Fixed `alreadyOnRoute` URL comparison to check query strings (`search`) to prevent skipped reloads on query-based navigation.
- Added live DOM page-flip synchronization ensuring all cards are loaded before collection.

## [1.0.0] - 2026-09-15

### Added
- Initial release of `opencli-plugin-albato`.
- 8 standard commands covering the complete Albato automation lifecycle:
  - `opencli albato automations`: list automation cards with usage metrics and state.
  - `opencli albato bundle`: deep builder inspection, step pipeline parsing, and running protection banner.
  - `opencli albato pause`: pause running automation with two-sided live DOM readback verification.
  - `opencli albato start`: start stopped automation with two-sided live DOM readback verification.
  - `opencli albato history`: inspect execution history with service logo mapping.
  - `opencli albato diagnose`: cluster repeating failure classes with actionable repair hints.
  - `opencli albato retry`: precision retry of single execution by history ID.
  - `opencli albato connections`: list connected applications and account quantities with privacy redaction.
- Strict single-ID scoping on all mutation actions.
- Privacy redaction pipeline for visible personal emails, tokens, and webhook URLs.
- Automated test suite with 13/13 unit and contract tests passing.
