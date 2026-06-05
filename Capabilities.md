# JobSentinel Current Capabilities

Version: `2.6.4`
Last updated: June 5, 2026
Status: active readiness work, not a final production-ready claim

This page summarizes current user-facing and developer-facing capabilities.
Repository docs remain the source of truth for exact behavior, tests, and
release readiness.

## Product Boundary

JobSentinel is a desktop job-search assistant. It is not a hosted job-search
service, employer-side hiring system, legal adviser, compensation authority, or
application-submission bot.

Rule 0 controls every capability: user privacy and security are
non-negotiable. JobSentinel must preserve local-first storage, credential
safety, source boundaries, explicit user review, and privacy-preserving
defaults.

External AI is optional, disabled by default, preview-gated, and routed through
one privacy-first AI gateway. Core workflows work without external AI.

## At A Glance

| Area | Current capability |
| --- | --- |
| App shell | Desktop app built with React 19, TypeScript, Vite, Tailwind CSS, Tauri 2, Rust, Tokio, SQLite, and SQLx offline mode |
| Local data | Saved searches, saved jobs, notes, resumes, salary floors, applications, source status, problem history, and support reports stay local by default |
| Job sources | 12 scheduled source checks plus source-status helpers and user-opened search links |
| Fit review | Visible local fit estimate using skills/search words, salary, location, company, and freshness |
| Posting risk | Stale, reposted, vague, missing-pay, broad-title, source-trust, and scam-like cues without claiming employer intent |
| Pay protection | Salary floors, listed-pay review, missing-pay guidance, and evidence-bounded negotiation prep |
| Resume support | Local resume parsing, readable-text preview, resume/job fit review, requirement review, resume builder, and exports |
| Application support | Application board, notes, reminders, application profile, screening-answer review, and review-first form help |
| Alerts | Desktop, email, Slack, Discord, Microsoft Teams, and Telegram channels after user setup |
| Support | Safe support reports can be copied or saved locally and reviewed before sharing |
| Backend surface | 201 registered Tauri commands in the current codebase |

## First Run And Saved Searches

First run is designed for job seekers who should not need terminal commands,
GitHub knowledge, or debugging skill.

Users can:

- choose a career path or custom search;
- add job titles and work words;
- add work to avoid;
- choose remote, hybrid, onsite, or mixed location preferences;
- choose alert destinations;
- review the search before JobSentinel checks selected sources;
- use non-technical presets for office/admin, retail/hospitality, trades/field,
  healthcare, education, customer support, sales, finance, operations, creative,
  legal, data, security, and software paths.

Only software, security, and data paths turn on tech-heavy job sources by
default.

## Job Source Monitoring

JobSentinel favors official posting sources, public feeds, company career pages,
and hiring-platform sources.

Scheduled checks currently cover:

- Greenhouse
- Lever
- RemoteOK
- WeWorkRemotely
- BuiltIn
- Startup and tech job posts
- JobsWithGPT
- Dice
- YC Startup Jobs
- USAJobs
- SimplyHired
- Glassdoor

Source-check helpers also cover Indeed, Wellfound, and ZipRecruiter
availability checks.

LinkedIn is a user-opened search-link destination. JobSentinel does not log in
to LinkedIn, collect LinkedIn session credentials, call private LinkedIn
systems, or read LinkedIn pages in the background.

Source checks:

- run only for sources the user turns on;
- wait within source limits;
- cap very large responses;
- remove duplicates;
- save results locally;
- record safe source-status details;
- fail closed when a source cannot be checked within boundaries.

JobsWithGPT is disabled unless the user reviews and approves the exact
job-source feed details. Approved feed requests send only needed search details,
not resumes, salary floors, private notes, application history, screening
answers, or unrelated profile details.

## Fit Review

JobSentinel reviews jobs against saved preferences and shows a local fit
estimate. The estimate is a sorting aid, not a verdict.

Visible fit factors are:

- skills and search words;
- salary;
- location;
- company preferences;
- freshness.

Fit labels include Strong Fit, Good Fit, Possible Fit, Needs Review, and No Fit
Yet. Invalid, missing, or out-of-range scores show unavailable copy instead of
misleading zero-fit results.

Fit details explain what matched, what did not match, which saved setting
affected the result, and what the user can change if the result is not useful.

## Posting Risk And Scam Cues

Posting-risk review helps users avoid spending tailoring time on weak or
unclear opportunities.

JobSentinel can surface:

- stale-posting evidence;
- repost and repeated-sighting evidence;
- vague or thin descriptions;
- missing listed pay;
- broad or unclear titles;
- unclear source routes;
- possible scam signs such as money, checks, fees, sensitive details too early,
  messaging-app interviews, suspicious domains, or unrealistic pay.

Sensitive-detail scam cues include both directions of wording, such as requests
to send details before an interview or wording that starts with "before the
interview" and then asks for sensitive details. Messaging-app interview cues
are kept separate from ordinary team-chat wording.

Ghost-job and stale-posting labels do not claim to know employer intent. They
tell the user when to verify before tailoring.

## Pay Protection

Pay features help users protect compensation goals without treating
JobSentinel as a compensation authority or legal adviser.

Current pay support includes:

- salary floors;
- listed-pay review on job cards and import previews;
- missing-pay guidance when a salary floor exists;
- malformed-pay fallbacks;
- lower-title and lower-pay review cues;
- public benchmark context where available;
- negotiation-note drafts gated on user-entered offer and target range facts.

Missing pay is not treated as proof of a scam or ghost job. It stays visible as
review evidence because hidden pay can waste time and increase underpayment
risk.

## Resume Match And Resume Builder

Resume workflows are local and sensitive by default.

Current resume support includes:

- PDF, DOCX, TXT, and Markdown resume parsing;
- local rejection of resume files over 10 MB before managed local storage;
- readable-text preview without exposing saved local file paths;
- resume library and active-resume selection;
- reviewed-skill sorting after user approval;
- resume/job fit review;
- requirement grouping for required, preferred, and nice-to-have wording;
- hard-constraint review for work authorization, licenses, screening,
  background checks, location, tools, schedule, and years of experience;
- **Check must-haves first** status when hard-requirement review rows need
  truth-first attention, even if no separate hard-risk item is present;
- application-readability checks for missing headings, table-like extracted
  text, hidden instructions, invisible characters, and image-only resume risk;
- truthful resume bullet suggestions that preserve user wording and evidence;
- resume builder drafts, previews, templates, and exports.

Resume Match does not fabricate qualifications, hide keywords, stuff unrelated
terms, prompt-inject resumes, or present local fit as an employer decision.

## Application Tracking And Application Assist

JobSentinel keeps applications under user review.

Current application support includes:

- application board and status tracking;
- notes, reminders, interview details, and follow-up context;
- application profile preview;
- saved screening-answer review;
- hard-question review for legal, screening, credential, physical, age-related,
  education, schedule, location, availability, and notice-period wording;
- review-first application form help for common application platforms;
- unsafe-link rejection and source-boundary checks.

JobSentinel never clicks final Submit for the user. If an application site
requires a resume, the user attaches it through that site's own file picker.

## Notifications

Notifications are optional and user-controlled.

Available channels:

- desktop alerts;
- email;
- Slack;
- Discord;
- Microsoft Teams;
- Telegram.

Desktop alerts use privacy-preserving wording by default. External email and
chat alerts may include job title, company, location, salary, remote status, fit
label, source, and job link because those services deliver the alert outside
the app. Local fit reasons, saved search strategy, salary-floor details, private
notes, and application history stay inside JobSentinel.

## Local Data And Safe Support Reports

JobSentinel treats job-search data as sensitive.

Local-first data includes:

- saved searches and search history;
- saved jobs, hidden jobs, bookmarks, notes, and application records;
- resume versions and parsing results;
- salary floors, salary preferences, offer notes, and negotiation notes;
- notification preferences;
- problem history and safe support reports.

Safe support reports can be copied or saved from Settings, App Problem History,
crash recovery, or page error recovery. Reports are sanitized by default and
should avoid full notes, resumes, full search text, salary floors, secrets,
private paths, cookies, connection links, tokens, raw field names, or full
application history.

## Privacy, Security, And Responsible AI

Current safeguards include:

- no telemetry requirement;
- local SQLite storage by default;
- OS keyring storage for credentials where needed;
- no full database uploads;
- no automatic saved-resume uploads;
- no external AI by default;
- external AI minimization, preview, redaction, cancellation, approval, and
  local request logging;
- direct-provider calls blocked outside the AI gateway;
- safe URL and source-boundary checks;
- scraper rate-limit and response-size boundaries;
- no restricted-site automation, CAPTCHA bypass, platform-control evasion, or
  hidden session collection.

External AI can be used only as an assistive layer after opt-in. It must not
submit applications, fabricate qualifications, hide keywords, add prompt
injection, manipulate employer screening systems, infer protected traits, solve
CAPTCHAs, or send full local database dumps.

## Developer And Harness Capabilities

The repository uses a maintained harness for agent-assisted work:

- short `AGENTS.md` entrypoint;
- docs and plans as source of truth;
- active status and current-work plan;
- change contracts for non-trivial work;
- verification matrix by change type;
- public wiki inventory in the harness manifest;
- local path leak checks;
- maintainable file-size checks;
- frontend architecture checks;
- Tauri invoke registration checks;
- external AI gateway checks;
- security sensor checks;
- test-quality checks;
- repo bloat checks;
- harness scoring and session snapshots.

Common verification commands include:

```bash
npm run harness:check
npm run harness:score
npm run lint
npm run test:run
npm run build
cd src-tauri && cargo fmt --all -- --check
cd src-tauri && cargo clippy -- -D warnings
cd src-tauri && cargo test --lib
```

The smallest relevant check should run first; broader checks are used when risk
or shared behavior increases.

## Platform And Release Posture

Primary targets are Windows 11+, macOS, and Linux.

The current release line includes Windows and Linux installers plus a verified
no-account universal macOS package. Until Developer ID signing and notarization
are available, macOS users may need to approve first open through Privacy &
Security. A public Mac package should have a matching `.sha256` checksum and
pass the public macOS verifier.

Current macOS full-public readiness is 94%; no-account path completion is 100%.
The remaining full-public gap requires Apple Developer Program materials for
Developer ID signing, notarization, stapling, Gatekeeper acceptance, and signed
public-artifact verification.

## Current Limitations

- The project is still in active readiness work and should not claim final
  production readiness.
- Resume assistance, ghost and stale-posting protection, pay-risk protection,
  guided intake, and broad verification remain active priorities.
- JobSentinel does not guarantee that a posting is real, fair, still open, or
  likely to produce a response.
- JobSentinel does not replace legal, career, financial, or compensation advice.
- Some job sources may degrade or block automated checks; user-opened search
  links remain the correct path for sources that should not be checked in the
  background.

## Source Docs

- [README](https://github.com/cboyd0319/JobSentinel#readme)
- [Quick Start](https://github.com/cboyd0319/JobSentinel/blob/main/docs/user/QUICK_START.md)
- [Privacy](https://github.com/cboyd0319/JobSentinel/blob/main/PRIVACY.md)
- [Responsible AI](https://github.com/cboyd0319/JobSentinel/blob/main/RESPONSIBLE_AI.md)
- [Job Sources](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/scrapers.md)
- [Fit Review](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/smart-scoring.md)
- [Ghost Detection](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/ghost-detection.md)
- [Pay Protection](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/salary-ai.md)
- [Resume Match](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/resume-matcher.md)
- [Application Assist](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/one-click-apply.md)
- [Notifications](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/notifications.md)
- [Local Job-Search Data](https://github.com/cboyd0319/JobSentinel/blob/main/docs/features/user-data-management.md)
- [Architecture](https://github.com/cboyd0319/JobSentinel/blob/main/docs/developer/ARCHITECTURE.md)
- [Active Plan Status](https://github.com/cboyd0319/JobSentinel/blob/main/docs/plans/active/status.md)
