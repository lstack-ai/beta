# Changelog

## 0.5.0 — 2026-12-29

- Added Codex and OpenCode as worker engines alongside Claude Code.
- Added OpenAI API key support for Codex workers.
- Added ChatGPT plan support for OpenCode workers.
- Added Pause new work to providers.
- Updates no longer delete an app's saved data without your approval.
- Tickets are now Done once merged, without waiting for the live update.
- Added an option to keep a ticket open until its change is live.
- Worker commands now run in a separate container without credentials, where workers can also install system packages.
- Added a project setting for internet access of worker commands. It's off by default on tickets with attached files.
- Worker test runs can no longer reach other projects' apps. In command-line projects, they no longer receive project secrets.
- Git hooks, engine hooks and engine plugins stored in a project no longer run when LStack or a worker works on it.
- Saved credentials are now removed from worker comments, reviews and logs.
- Merge conflicts now go to a worker with both versions of the code, without a fixed attempt limit.
- Reviews now continue until the work passes, unless you set a limit.
- Builders now receive every problem a reviewer found, and you can require a specific check on a ticket.
- Tickets with pictures can now run on Codex and OpenCode workers whose model supports images.
- Vibe It briefs can now be up to 100,000 characters. A longer text is refused with a message instead of being cut off.
- Documents you save in Docs are now committed automatically in projects LStack created, so workers get them. Saving a document doesn't rebuild your app.
- Idle workers now update automatically after an LStack update.
- LStack now stops worker commands before the disk is full.
- LStack installations that share one Docker no longer affect each other's apps or stored data.
- Fixed a rare case where merging a ticket could undo another ticket's finished work.
- Fixed new workers failing to connect or being replaced while still starting.
- Fixed OpenCode sessions that never ended when a command was left running in the background.
- Fixed previews that kept running after their project was removed.

<br>

---

<br>

## 0.4.12 — 2026-12-11

- Redesigned how a new project starts. You can now choose between Vibe It and an empty Board, and a Vibe It draft is kept until you create the kickoff plan.
- Vibe It now accepts reference files with your brief, such as screenshots, design briefs and spreadsheets. Kickoff workers use them when planning.
- Added Ask Agent to Vibe It, so you can get feedback on your brief and attachments and apply suggested edits before kickoff.
- Reviewers can now run the project's tests and start the submitted changes in a separate test environment, without touching your running app or its data.
- Builders and reviewers can now check pages in a real browser, and tickets show how each requirement was verified and which checks did not run.

## 0.4.11 — Unreleased

- Added file attachments to tickets, planning and answers to worker questions. Screenshots, PDFs, spreadsheets and text files are available to planners, builders and reviewers, up to 25 MB per file and 100 MB per ticket.
- Tickets with images now go only to workers whose model supports images. Image support is shown in model setup and on each provider's Overview.
- Each attempt and its review now keep the attachment versions they started with. A file a worker can't open pauses the ticket with the reason instead of failing the work.
- `lstack backup` now includes ticket attachments.
- Model setup now detects the context window of vLLM models, and the context window of self-hosted providers can be entered or corrected in setup and provider Settings. Changing a provider's model or address no longer keeps the old value.
- Planning, builders and reviewers now use context windows above 200,000 tokens on self-hosted models when the server's limit is known.

## 0.4.10 — 2026-12-03

- Updated Claude Code in workers to 2.1.334.
- Updated the Claude model choices to Sonnet 5.5 (default), Opus 5.5, Haiku 5.5 and Fable 5.2. Existing providers keep their saved model.
- Added a Claude Code request format check to model setup for local and other Anthropic-compatible servers. The result is saved with the provider, and unchecked providers adjust automatically on their first run when needed.
- Added the saved request format to the provider's Overview, with an option to clear it. Tickets and planning chats now show when a server rejects the saved format.
- Improved long sessions on local models with smaller context windows. Claude Code now summarizes earlier work as it nears the model's known limit.

## 0.4.9 — 2026-12-01

- Workers no longer run commands inside your running app or change its live data while testing a ticket. Multi-service apps now get a separate temporary test environment for each attempt, which is removed afterwards.
- Workers on code tickets can no longer start, stop, restart or rebuild your running app. Your Runtime controls and runtime setup and repair work are unchanged.
- Tickets now show whether the builder's tests ran in a test environment and whether they match the submitted changes.

## 0.4.8 — 2026-11-20

- Ticket changes are now built and health-checked before merge, and a ticket is only Done once its changes are running. Failures go back to the builder with evidence on the ticket.
- Removed storage warnings from the Board. Storage details are now in Runtime → Settings → Stored data.
- Fixed multi-service apps staying offline after a fix merged, and apps being marked failed while slow services were still starting.

## 0.4.7 — 2026-11-16

- Updating an app no longer erases data it saved. Runtime → Settings → Stored data shows what is kept and lets you download a copy or start fresh.
- A failed update or rebuild now keeps the previous working version running, and LStack no longer redeploys the same failed version.
- Workers now ask you when a ticket is contradictory or impossible instead of guessing, and Start new attempt reliably starts a fresh build and review.
- Runtime setup checks that a template fits your project before applying it. Static Site now publishes all root pages and assets; reset and reapply it to update an existing site.
- Fixed `--version` after a command running that command, and several issues that could stop an app, block Update app or show the wrong runtime or Results status.

## 0.4.6 — 2026-11-11

- Redesigned the Queue with Overview, Roadmap, project lane and list views, filters, a Needs you section and an explanation of how the queue works, with layouts for smaller screens.
- Redesigned the project Git page to show where LStack works, what is in progress, what merged and what needs attention. You can now pick an existing local branch or create a new one for LStack's work, and your running app only moves to the new changes when you choose Update app.
- Redesigned the project Runtime page with Overview, Activity and Settings tabs and a page for each service. Services in a multi-service app can now be started, restarted and given their own local ports, variables and secrets.
- Improved runtime reliability: one-time tasks no longer rerun on restart and their output is kept, crashing services stop restarting after repeated crashes, and an unreadable secrets key can be restored or replaced from the page. Previews can be started from a ticket, a merged ticket or a date, and unpinned previews are removed after 24 hours.
- Stop now ends the current attempt and returns the ticket to Backlog, keeping its files, attempts and history. Hold still pauses work at its current stage until released.
- Fixed approved merges delayed by a temporary Git error not being retried, Git commands you run yourself in a project being refused, and Reset leaving containers or images behind. Workers can also no longer get around the protection on branches they don't own.

## 0.4.5 — 2026-11-04

- Redesigned the main navigation with resizable, collapsible sidebars, pinned projects and project search.
- Redesigned project creation as two steps, with zero, one or several existing workers selectable during creation.
- Refreshed the Overview page to use the full window width, and moved platform health details there.
- Redesigned the ticket view with Overview, Activity and Results sections, a persistent comments panel, formatted descriptions, free-text effort estimates and a warning before unsaved edits are discarded.
- Fixed ticket saves appearing to succeed when rejected or overwriting newer changes, and a case where a Git-isolated ticket could be marked Done although its change was never merged.

## 0.4.4 — 2026-10-30

- Added a Usage page to each project showing execution time, worker time and reported tokens by worker and model, including attempts that are still running or did not report usage.
- Redesigned the project Execution page with a lineup of builders and reviewers, clearer worker cards and status, and a layout that uses the full window width.
- Simplified Settings into fewer pages: Health now brings together app, data, secrets key and worker checks, with technical details available when needed.
- Runtime templates now appear in Settings → Runtime, and Workspace is now called Project locations.
- Removed the long tools list from the MCP settings page.
- Holding a running ticket now stops its current work, and the ticket stays parked until you release the hold.
- Releasing a hold continues the ticket from its current build or review stage. It prefers the same worker and its saved session, and moves to another eligible worker if that worker was removed or stopped responding.
- Fixed a case where a ticket could be started twice at the same time, replacing the attempt already in progress.

## 0.4.3 — 2026-10-23

- Redesigned the Overview page to show what needs your attention, what is running or waiting for review, and recent results across your projects, with links to where you can act.
- Improved status wording and mobile layout on the Overview page. Disabled workers are no longer counted as needing attention.
- Update workers now builds the updated worker image and updates idle workers in one step. Busy workers are not interrupted.
- Fixed a case where merging a reviewed ticket could undo changes from another ticket that had already been completed.
- Code changes that edit a project's runtime configuration are now validated during review, and the runtime is updated after they merge.
- Corrected runtime build-and-validate ticket descriptions that described the project as ready before its setup was complete.
- Fixed runtime template help tickets being rejected repeatedly on Git-isolated projects.
- The runtime is now configured automatically when a runtime template help ticket merges.
- Recovery messages now name the limit that was actually reached.
- Fixed tickets completed by a recovery ticket staying active. Their work is now archived, and the Git panel shows what was saved.
- Start new attempt is no longer offered on Done tickets.
- Fixed new attempts failing with a generic error when all previous attempts had finished.

## 0.4.1 — 2026-10-18

- Added guided setup for model providers and workers.
- Added connection, capability and Claude subscription checks during setup.
- Improved connection errors and worker startup status messages.
- Reduced false stops during slow model responses, retries and ongoing work.
- Removed default time limits for new workers while preserving saved limits.
- Improved loop detection and cancellation recovery.
- Fixed repeated rebuilds and false health failures for slow-starting project apps.
- Fixed outdated health status being reused after app restarts.

## 0.4.0 — 2026-10-14

- Added conversational ticket planning with read-only project access.
- Added support for planning with workers not assigned to the project.
- Added editable ticket drafts, default draft selection, and individual or bulk creation in Backlog.
- Enlarged the Create Ticket window and improved text-field sizing, navigation, parent-ticket selection and worker selection.
- Increased the planning reply timeout to 30 minutes and improved progress feedback.
- Improved recovery from interrupted planning sessions and restarts.
- Disabled unnecessary Anthropic background requests by default when using other model providers.
- Fixed Claude worker startup failures affecting planning, execution and readiness checks, and corrected misleading credential error messages.

<br>

---

<br>

## 0.3.1 — 2026-10-04

- Added Continue without an account during initial setup for local use. The choice is remembered across browsers and restarts on the same computer.
- Added a Sign In action in the sidebar when using LStack without an account, so you can sign in or create an account later.
- Once you confirm an account as the installation's owner, sign-in is required and the option to continue without an account is no longer available. Existing account-protected installations keep their current sign-in behavior.
- Improved the account setup flow from network settings: you return there after confirming ownership, with network access still off until you enable it. Local network (LAN) access continues to require the owner's account.

## 0.3.0 — 2026-10-03

- Added account creation with email verification and a guided path to setting up your installation.
- Improved password handling on sign-in and sign-up forms.
- Improved compatibility between workers and local model servers such as vLLM, while preserving explicitly configured reasoning preferences.
- Improved text, vision and tool capability checks for reasoning models, with clearer results when a check cannot determine support.
- Applying detected capabilities now preserves existing settings when a check is inconclusive, fails or was not run.

<br>

---

<br>

## 0.2.6 — 2026-09-29

- Added Test model connection on a worker's Overview to check connectivity for supported providers without creating a project or starting an AI agent session.
- Improved handling of localhost addresses for Docker workers, with clearer guidance when a local model server cannot be reached.
- Updated reviewer guidance to use checks available to each project, including Docker Compose apps, while keeping acceptance decisions with the reviewer.
- Fixed review sessions continuing after a decision, so workers can move on to the next ticket once the session has stopped.

## 0.2.5 — 2026-09-25

- Added a dashboard notice when workers need updating, with a link to the existing update controls.
- Kept service logs available after failed startup and improved troubleshooting details for multi-service apps.
- Added command-result capture for Docker Compose projects.
- Improved review messages, recovery summaries, and next-step guidance.
- Improved automated reviews with reviewer-led decisions and complete acceptance-criteria assessments.
- Added automatic follow-up when a review ends without a complete decision, with improved recovery from interrupted sessions.
- Before upgrading, let current work finish. After upgrading, build the updated worker image and recreate idle workers in Settings → Workers before starting new work.

## 0.2.4

- Improved reliability when tickets retry or resume work.
- Reduced premature automatic stops during ticket work.
- Added Resume automatic recovery under Runs → Recovery actions, so paused recovery can continue without discarding existing work.
- Made ticket views clearer about whether work is running, blocked, paused, or not queued, and when attention is needed.
- Corrected run history to distinguish automatic stops from user-requested stops.
- Before upgrading, let current work finish. After upgrading, build the updated worker image and recreate idle workers in Settings → Workers before starting new work.

## 0.2.3

- Reduced delays when starting tickets after assigning workers to projects.
- Simplified worker settings and improved status updates.
- Fixed Hold and Stop confirmations, with clearer feedback and more reliable ticket updates.
- Fixed View board leaving the investigation dialog open.
- Updated website guidance for sign-in, public downloads, and LAN access.

## 0.2.2

- Fixed workers losing access to LStack tools between tickets, which could prevent builders from submitting work and reviewers from recording decisions.
- Stopped runs from continuing when required LStack tools fail to initialize, with clearer failure and recovery messages.
- Enabled Reset ticket attempt for exhausted recovery pauses while preserving protections for unsaved work.
- Existing workers require the updated worker image before accepting new assignments; build the image and recreate workers from the dashboard after upgrading.
- Simplified comments in the public installer without changing installation behavior.

## 0.2.1

- Removed GitHub CLI and GitHub sign-in requirements from installation and updates, and simplified installation guidance.
- Fixed LAN port changes leaving the browser on a forbidden error instead of returning to sign-in.
- Made project lists, counts, and board project filters refresh automatically across open windows and devices.
- Added provider readiness checks that verify real worker execution separately from connectivity, with cleanup and recovery for successful and failed checks.
- Protected uncommitted ticket work when Git capture fails, with clear pause reasons and a Retry capture action.
- Improved failed-run diagnostics with the engine's error details and the affected execution context.
- Fixed dispatch of tickets explicitly assigned to an allowed worker.

## 0.2.0

- Expanded LAN access to the full signed-in dashboard, while keeping initial setup and owner recovery local to the host.
- Fixed LAN address and port changes rolling back, and improved confirmation that LAN access is disabled.
- Improved worker recreation to prevent container conflicts, protect unrelated containers, and report failures more clearly.
- Prevented concurrent worker-image build requests from starting duplicate builds, while honoring explicit rebuild requests.
- Fixed runtime service Open links when using LStack over LAN, with warnings for runtimes bound to localhost.

<br>

---

<br>

## 0.1.4

- Added an option to create a default worker when adding a provider.
- Added a way to review and apply proposed corrections to verification checks.
- Fixed conflicting worker assignments and improved resume, restart, and stop handling.
- Strengthened security for project document reading and search, with clearer messages for blocked documents.

## 0.1.3

- Fixed release downloads for both `lstack update` and version-specific updates.
- Fixed rejected tickets being merged or marked complete by an earlier approval.
- Fixed verification checks being lost when workers create or update verification tickets.
- Added safe worker and unused worker-image cleanup during uninstall, while keeping project runtimes running.

## 0.1.2

- Added password reset directly from the sign-in page.
- Improved Linux onboarding with clearer worker-confinement guidance and readiness checks.
- Added persistent PATH setup instructions after installation.
- Improved installer errors when stable release information cannot be read.
- Cleaned up readiness messaging during initial setup.

## 0.1.1

- Improved Docker detection and worker setup across supported platforms.
- Added the ability to build the worker image during initial setup, before signing in.
- Updated installation and CLI updates to use the repository's `stable.json` release selection.
- Fixed session restart and resume failures caused by invalid session identifiers.

## 0.1.0

Initial LStack private beta release.

- Added support for Apple Silicon macOS, Linux x86-64, and Linux ARM64.
- Added authenticated installation through the private beta repository.
- Added SHA-256 verification for all release artifacts.
- Added the stable release channel for managed installation and updates.
