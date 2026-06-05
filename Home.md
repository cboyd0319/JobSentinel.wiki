# JobSentinel Wiki

JobSentinel is an open-source, local-first desktop job-search assistant for
finding real, relevant, fairly compensated work while keeping sensitive
job-search data under user control.

This wiki is public product documentation. The repository docs remain the
source of truth for implementation detail, verification, and release work.

## Current Status

| Topic | Current state |
| --- | --- |
| Package metadata version | `2.6.4` |
| macOS readiness | Full-public readiness is 94%; no-account path completion is 100% |
| Current active plan | Compact active-plan checklist is complete; ongoing work continues in small verified slices |
| App model | Desktop app built with React 19, TypeScript, Tauri 2, Rust, and SQLite |
| Data model | Local-first by default, with no hosted account or telemetry requirement |
| External AI | Optional, disabled by default, preview-gated, and routed through one privacy-first AI gateway |
| Release path | Windows and Linux installers plus a verified no-account universal macOS package with matching `.sha256` checksum in the current release line |

## Wiki Pages

- [Current Capabilities](Capabilities.md) - maintained summary of active
  product capabilities, boundaries, and release posture.

## Main Repository Docs

- [README](https://github.com/cboyd0319/JobSentinel#readme) - public project
  front door.
- [Quick Start](https://github.com/cboyd0319/JobSentinel/blob/main/docs/user/QUICK_START.md) - install and first-run guide.
- [Privacy](https://github.com/cboyd0319/JobSentinel/blob/main/PRIVACY.md) - local-first data boundaries.
- [Responsible AI](https://github.com/cboyd0319/JobSentinel/blob/main/RESPONSIBLE_AI.md) - AI use and misuse boundaries.
- [Architecture](https://github.com/cboyd0319/JobSentinel/blob/main/docs/developer/ARCHITECTURE.md) - technical system map.
- [Roadmap](https://github.com/cboyd0319/JobSentinel/blob/main/ROADMAP.md) - current priorities and limits.
- [Active Plan Status](https://github.com/cboyd0319/JobSentinel/blob/main/docs/plans/active/status.md) - current restart surface for active work.

## Rule 0

User privacy and security are non-negotiable. JobSentinel must preserve
local-first storage, credential safety, source boundaries, explicit user review,
and privacy-preserving defaults.

Core workflows work locally. Job tracking, saved searches, application notes,
salary floors, resume records, source status, and safe support reports work
without a hosted account, telemetry, cloud sync, or external AI provider.

## macOS Install Note

The current Mac package is a no-account universal DMG. It should include
`_no-account_` in the filename and have a matching `.dmg.sha256` checksum asset
on the release. Because the project does not have an Apple Developer Account
yet, first open may require approval in macOS Privacy & Security. Zero-friction
Gatekeeper distribution still needs Developer ID signing, notarization,
stapling, and signed public-artifact verification.

## Getting Help

- Start with the [Quick Start](https://github.com/cboyd0319/JobSentinel/blob/main/docs/user/QUICK_START.md).
- Search [existing issues](https://github.com/cboyd0319/JobSentinel/issues).
- Open a [new issue](https://github.com/cboyd0319/JobSentinel/issues/new).
- Use the in-app safe support report before sharing problem details.

Last updated: June 5, 2026.
