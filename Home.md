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
| Project readiness | About 78% complete against the active readiness goal |
| App model | Desktop app built with React 19, TypeScript, Tauri 2, Rust, and SQLite |
| Data model | Local-first by default, with no hosted account or telemetry requirement |
| External AI | Optional, disabled by default, preview-gated, and routed through one privacy-first AI gateway |
| Release path | Windows and Linux installers plus a verified no-account universal macOS package in the current release line |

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

## Getting Help

- Start with the [Quick Start](https://github.com/cboyd0319/JobSentinel/blob/main/docs/user/QUICK_START.md).
- Search [existing issues](https://github.com/cboyd0319/JobSentinel/issues).
- Open a [new issue](https://github.com/cboyd0319/JobSentinel/issues/new).
- Use the in-app safe support report before sharing problem details.

Last updated: June 4, 2026.
