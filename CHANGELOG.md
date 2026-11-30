# Changelog

Release notes for the **gald3r** binary. Written for people using gald3r, not for people building
it — engineering-level history lives in the development repository and is not mirrored here.

Format follows [Keep a Changelog](https://keepachangelog.com).

## Versioning

The binary shares a version line with the [gald3r framework](https://github.com/Gald3r-Labs/gald3r).
A given major.minor release means the same thing in both places:

| Repository | Ships |
|---|---|
| `Gald3r-Labs/gald3r` | the framework and templates — CRASH components, project scaffolding, platform overlays |
| `Gald3r-Labs/gald3r_core` (this repo) | the compiled `gald3r` binary that runs them |

**gald3r 4.0** is the first release where the framework ships with a compiled binary. Framework
v3.x was template-only and installed per-IDE; 4.0 unifies both halves under one version, so
"gald3r 4.0" names a complete, matched pair.

Prereleases are tagged `vX.Y.Z-beta.N` and marked as prereleases on GitHub; only full releases are
recommended for general use.

---

## [5.1.5] - 2026-11-30

**The update check now tells you when a newer Gald3r is out.** Gald3r 5.1.5 is a patch release for 5.1.4. It fixes `gald3r version-check`, which could report "Up to date" on an old install.

### The update check works without a sign-in

- **It reads the public release list.** `gald3r version-check` asked only the Gald3r server, so it needed a signed-in account, and it accepted whatever version that server returned. On a 5.1.1 install it printed "Up to date" while 5.1.2 to 5.1.4 were public. It now reads the latest release from https://github.com/Gald3r-Labs/gald3r_core/releases, the same place `gald3r install update` installs from, and needs no sign-in.
- **An older answer is never reported as "up to date".** If the only answer available names a version older than the one you are running, the check says the latest version is unknown.
- **"Current" is the program you are running.** It was read from the project's identity file, which can name a different version.
- **Clear messages when the lookup fails.** If GitHub refuses the request, usually the hourly limit for requests without a token, the check says so and tells you that setting `GITHUB_TOKEN` raises the limit. If nothing can be reached it says you are offline.
- **The `/g-update` and `/g-upgrade` command text is corrected.** It named a release address that does not exist.
- **Limits.** Pre-release ordering is not compared: a release candidate and its final release with the same number read as equal. This has been tested on Linux and tried on Windows; it has not been checked on macOS.

**If you are on 5.1.4 or earlier,** do not rely on the old check. Run `gald3r install update`, which was not affected.

**Upgrade note:** use the suite installer to update desktop applications; `gald3r install update` updates Core and its companions. Then run `gald3r upgrade-project` in each project so the updated rules, skills and hooks are installed, and restart existing agent sessions.

## [5.1.4] - 2026-11-30

**Portable installs now keep their data in their own folder, and there is a third workflow mode.** Gald3r 5.1.4 is a patch release for 5.1.3. It completes the portable-install fix that 5.1.3 only started and adds SDLC Full as an opt-in workflow.

### Portable installs: the fix is complete on Windows

- **Nothing is written to your user profile in portable mode.** The 5.1.3 fix was partial: on Windows every command still unpacked about 180 embedded system files into `%LOCALAPPDATA%\gald3r` before portable mode took effect. Now portable mode is active before anything is unpacked, and those files stay in the portable folder.
- **`gald3r doctor` still creates a `child_profile` folder** inside the portable home. It uses it when it probes other Gald3r builds it finds on your PATH, so those probes cannot write to your profile either.
- **Limits.** This has been checked on Windows and Linux. It has not been checked on macOS. Normal installs are unchanged.

### SDLC Full: a workflow you opt into

- **A third workflow mode, next to lite and heavy.** Set `sdlc_mode: full` on a task or bug, in `PROJECT.md`, or in `.identity`. Full asks the coding agent for a written verification plan, scoped and recorded test evidence, and an independent read-only review.
- **New pieces:** the `/g-sdlc-full` command, the SDLC Full skill and a read-only reviewer agent. The `g-go` commands now pick lite, full or heavy for each item.
- **`--sdlc-mode` accepts `lite`, `full` or `heavy`** on `task add` and `bug add`.
- **`full` no longer runs the heavy workflow.** In 5.1.3 it was accepted but fell back to heavy. If you set it then, the item now uses Full.
- **Nothing selects Full for you.** No project type defaults to it.
- **Limits.** In this release Full is a written procedure plus the advisory `gald3r verify` check. It does not enforce file ownership or isolation between agents.

### Smaller fixes

- **The workspace skill's example no longer shows a real host name and address.** It uses `build-box` and `192.0.2.10` instead.

**Upgrade note:** use the suite installer to update desktop applications; `gald3r install update` updates Core and its companions. Then run `gald3r upgrade-project` in each project so the updated rules, skills and hooks are installed, and restart existing agent sessions.

## [5.1.3] - 2026-11-26

**Gald3r stops rewriting your files behind your back, and keeps its scratch work out of your home folder.** Gald3r 5.1.3 is a patch release for 5.1.2. It fixes two background rewrites of project files, finishes a fix from a field report, keeps portable installs self-contained, and moves test and scratch folders next to the repository they belong to.

### Your project files are left alone

- **`HEARTBEAT.md` keeps your comments and formatting.** When the scheduler added its default routines, it rewrote the whole file and dropped every comment and quote. It now writes nothing when the routines are already there, and adds only a missing routine without touching the rest.
- **`INBOX.md` is no longer rewritten just because time passed.** The automatic inbox check rebuilt the index whenever the Age column changed, which left an uncommitted change in the project after almost every session. It now skips the write when nothing else differs. Regenerating the index yourself works as before.

### Fixes from your reports

- **Linked projects can start a review-only run.** The preflight refused the peer snapshot files Gald3r keeps under `.gald3r/linking/_peers/`. They are now accepted. This completes the review-run fix that 5.1.2 began.

- **The honesty gate no longer reads "deploy verified" as a ship claim.** A commit that only moved a task to awaiting-verification could block a review-only run. Real ship claims are still caught.
- **`/g-pt`, `/g-status` and the status skill no longer name things the binary does not have.** They referred to a `project-type` verb, a value chart and two JSON fields that do not exist. The text now describes what the release actually provides.
- **Stopping an autopilot run works on a project that has no `logs` folder yet.** The stop request failed with a missing-file error.
- **Housekeeping no longer blocks a run on Gald3r's own lifecycle-evidence files** in a project whose ignore file is older than those files.

### Clearer task and bug output

- **`task show` and `bug show` show which acceptance criteria are ticked**, as `[x]` or `[ ]`.
- **They also show the workflow mode in effect** and where it came from: the item itself, `PROJECT.md`, the workspace controller, `.identity`, the project type, or the built-in default. `--json` carries the same two values as `sdlc_mode_resolved` and `sdlc_mode_source`. `sdlc_mode: full` is accepted and currently runs the heavy workflow; the full workflow is not in this release.
- **You can set the mode when you create an item:** `task add --sdlc-mode lite` or `--sdlc-mode heavy`, and the same on `bug add`.
- **A task that was handed back no longer looks claimed.** `task show` printed the previous holder on a pending task. A claim on a task in progress or awaiting verification is still shown, and is marked when it has expired.
- **A plain claim no longer prints an autopilot event line** when no autopilot run is active.
- **The "other sessions are writing" warning no longer counts your own commands.** An agent shell that starts a new process for every command was warned about itself after each board write.

### Portable installs stay portable

- **Embedded system data now stays inside the portable folder.** With a `.gald3r_portable` marker next to the executable, `gald3r doctor` and other commands still unpacked about 180 files into the user profile. They now go under the portable folder. Normal installs are unchanged.

### Scratch work lives next to the repository

- **One place for worktrees and scratch folders.** Worktrees already go in a sibling folder named after the repository, `<repository>_worktrees`. Scratch work now goes in `_scratch` inside that same folder: `gald3r selftest` creates its temporary project there, and the shipped agent guidance tells agents to put test folders, throwaway clones and scratch homes there too, never in your home folder or loose in the system temp folder.
- **Leftovers can be cleaned up.** `gald3r worktree janitor` reports stale test folders in `_scratch` and removes them when you pass the apply option. It does not touch anything else in that folder.

### For people who build Gald3r from source

- **Running the tests no longer touches your real Gald3r data.** Test runs wrote fixture data into the per-user store, which could overwrite a machine's identity and billing-trust record. Every test binary now redirects its home, configuration and temp folders to a per-run folder under `_scratch`, and the per-user path lookups refuse a path inside the real home during a test. When the tests run outside a repository the per-run folder falls back to the system temp folder, with a warning.
- **Desktop app builds are reproducible.** The Throne and IDE frontends now build from tracked lockfiles, so a release build no longer changes when a dependency publishes a new version.

**Upgrade note:** use the suite installer to update desktop applications; `gald3r install update` updates Core and its companions. Then run `gald3r upgrade-project` in each project so the updated rules, skills and hooks are installed, and restart existing agent sessions.

## [5.1.2] - 2026-11-25

**Faster replies, one coding agent by default, and a lighter workflow for non-code projects.** Gald3r 5.1.2 is a patch release for 5.1.1. It removes a long pause after every agent reply, makes the autopilot loop run a single coding agent unless you ask for more, adds a lightweight workflow for research and other non-software projects, and fixes seven problems reported from real use.

### No more waiting after each reply

- **Stop hooks no longer hold a reply for minutes.** After every reply, a hook rebuilt the whole notes-vault index. On a large vault that took minutes. The rebuild now runs in the background, at most every 15 minutes, and only rewrites what changed. This applies to Claude Code and Cursor.
- **Your own `index.md` files are left alone.** The vault index hook no longer overwrites a hand-written `index.md`.
- **Every Stop hook now has a time limit**, so one stuck hook cannot hold a reply.

### One coding agent by default

- **The autopilot loop runs one coding agent unless you ask for more.** The default was five in parallel. Use `--lanes N` to opt in to the multi-agent swarm, which is now labelled experimental. If you relied on the old default, pass `--lanes 5`.
- **Worktrees are capped.** A work item can hold at most two live worktrees, and a repository has a total cap (8 by default, raise it with `GALD3R_MAX_WORKTREES`). When a cap is reached nothing is deleted: the loop tells you, and `gald3r worktree cleanup --apply` removes what is safe to remove. If you have leftover worktrees from earlier runs you may see this message on your first run.
- **Long test suites are no longer cut off.** The pre-review check no longer stops `go test` after 10 minutes. It reports progress every minute, and Ctrl+C stops it cleanly.

### A lighter workflow for non-code projects

- **SDLC Lite.** Research, knowledge-store and similar projects now default to a lightweight flow: claim, do the work, an independent review, done. No swarm and no worktrees. Software projects keep the existing managed pipeline.
- **You choose per project or per item.** Set `sdlc_mode: lite` or `sdlc_mode: heavy` in the frontmatter of `.gald3r/PROJECT.md`, or on a single task or bug. The `/g-go` family of commands reports which mode it used and why.
- **Existing research-type projects change behaviour.** Their `/g-go` commands now use the lite flow. To keep the managed pipeline, set `sdlc_mode: heavy` in `.gald3r/PROJECT.md`.

### Fixes from your reports

- `gald3r bug list` failed on a project database created by an older release.
- A review-only run could not start because the preflight refused files Gald3r itself writes.
- A status update printed success on a gated task while nothing had changed.
- An upgrade wrote `.gald3r` as the project name in generated board headings.
- `config agent set` showed "not set" for a value that existed.
- Review tokens could not be passed from Windows PowerShell 5.1. There is now a `--review-expectation-file` option.
- `gald3r doctor` recommended a maintainer-only command.
- Agents were refused when writing a report to `.gald3r/reports/`, the folder Gald3r tells them to use. Reports no longer need an active-agent marker.
- The helper that arms a `.gald3r` write said its marker lasted 300 seconds when it lasts 120, and reported success when it had written nothing. It now says what happened.

### A tighter `.gald3r` write guard

- **Odd spellings of a board path no longer skip the guard.** On Windows, a path written with a trailing dot, a short 8.3 name, a network-share form or different letter case reached board files without the guard checking it. The guard now asks the file system whether a path is inside the board instead of comparing text.

**Upgrade note:** use the suite installer to update desktop applications; `gald3r install update` updates Core and its companions. Then run `gald3r upgrade-project` in each project so the updated hooks and commands are installed, and restart existing agent sessions.

## [5.1.1] - 2026-09-20

**Repairing upgrades and review recovery after 5.1.0.** Gald3r 5.1.1 addresses problems in existing project boards, review-only swarms and provider-account handling. It builds on 5.1.0's delivery workflow with fixes for blocked work and interrupted updates.

### Preserve and recover existing project records

- **Keep task and bug values intact during updates.** Board exports preserve quoted text and field types. Legacy identifiers with leading zeros resolve correctly instead of making completed records appear pending.
- **Finish pending board updates safely.** Normal exports and successful upgrades settle pending regeneration work. Failed or interrupted work remains recorded for recovery; concurrent requests are preserved.
- **Make cleanup problems visible.** A stuck task or bug cleanup no longer changes how unrelated records are read. Incomplete cleanup appears in diagnostics and remains eligible for retry.

### Understand why a review cannot start

- **Get a reason and a next action for each refused item.** Review-only runs stop when every selected item is blocked, instead of replaying the same queue unchanged.
- **Recover reviews against the intended code.** Older items awaiting verification can be admitted with explicit implementation evidence while preserving their history and failure counts. Review guidance checks the complete implementation snapshot and acceptance criteria.
- **Keep review outcomes separate from integration recovery.** An accepted review awaiting integration is reported separately from a failed review. Review-only failures return to the board for a separate implementation run.

### Clearer provider errors and search results

- **See provider-account configuration failures through chat responses.** Structured fallback results are identified, and queued messages are retained without repeatedly retrying an unchanged transport failure.
- **Follow long searches.** Broad text searches stream progress and support an explicit total timeout. Incomplete searches report partial results and a distinct exit status.

**Upgrade note:** use the suite installer to update desktop applications; `gald3r install update` updates Core and its companions. Restart existing agent sessions to load updated binaries. Server-backed features require a compatible World Tree deployment; updating the CLI does not deploy that server.

## [5.1.0] - 2026-09-16

**A rebuilt foundation for autonomous software delivery.** Gald3r 5.1.0 overhauls the workflow behind autopilot and the `g-go-*` commands: selecting work, assigning agents, tracking attempts, reviewing changes, merging results, recovering interruptions, and cleaning up afterward.

If you use agents to do real project work, this is the upgrade to pay attention to. The focus is the expensive part of agentic development: keeping parallel work coordinated, preserving progress when sessions stop, and getting reviewed code into the project without losing track of what actually landed.

### One delivery workflow, from ticket to landed code

- **A shared task and bug lifecycle.** Selection, claims, implementation, independent review, integration and completion use consistent rules across the supported autopilot and swarm routes.
- **Reviewed is different from delivered.** An accepted review remains distinguishable from work that has actually reached its integration target. Status views show the next action instead of collapsing everything into "done."
- **Better dispatch decisions.** Human approvals and environment requirements are checked before work is assigned. Bug dispatch respects severity and declared scope, deferring conflicting work without claiming it first.

### Multiple swarms, one coordinated project

- **Run compatible swarms simultaneously in separate checkouts.** Controllers share the project's authoritative board, negotiate ownership and reserve their work. Integration into a shared target is serialized.
- **Keep expired controllers from writing as if they still own the run.** Controller leases and generation checks reject stale ownership when work resumes or changes hands.
- **Keep board bookkeeping out of worker merges.** Workers return code and evidence; the coordinator owns task and bug updates. Deferred Markdown exports reduce competition over generated indexes and ticket files, with pending exports recorded for recovery.

### Recovery that retains the work you already paid for

- **Resume an accepted result without buying the same review again.** Durable review evidence and integration checkpoints allow an interrupted merge or export to resume without inventing another verdict or increasing the failure count.
- **Handle session stops and context exhaustion explicitly.** Worker progress observation, executor handoff and preserved late reports make interrupted work recoverable through the original attempt.
- **Escalate difficult work deliberately.** Persistent failure history supports a configured higher-level engineer/model and eventual user attention. Infrastructure and unavailable-model retries have their own handling instead of being treated as ordinary implementation failures. Owner-approved retries are scoped and bounded.
- **Retry temporary provider throttling with backoff.** A transient service restriction is distinguished from an account spending or usage limit; a genuine account limit still stops the run.

### Leaner worktrees and accountable cleanup

- **Avoid unnecessary graph work in disposable checkouts.** Automatic Cartograph rebuilds in new worktrees are now opt-in; graph work can still be requested when it is needed.
- **Reclaim only work that is safe to reclaim.** Cleanup checks ownership and active claims, preserves dirty or unmerged work and review evidence, and reports why a checkout remains.
- **Verify that cleanup actually happened.** Both the directory and Git worktree registration are checked. Windows lock retries and retained cleanup records make incomplete removal visible and recoverable.
- **Keep recovery scoped.** Claim release, result reconciliation and cleanup stay tied to the owning run and selected items, protecting neighboring swarms.

### Visibility across the tools you use

CLI, Throne and generated board views share lifecycle details, failure reasons and next actions, including accepted work awaiting integration and outstanding cleanup or export work. SQLite and PostgreSQL-backed World Tree paths gain corresponding lifecycle, retry and integration safeguards.

### Tested as a release, not just as isolated code

The final signed Windows CLI completed dry-run, apply and repeat upgrades across **11 real workspace repositories: 33 successful upgrade commands**. Final CLI/MCP checks passed in all 11, and 31 installed guard checks passed. The release pipeline also passed actual Windows installer install/upgrade acceptance and macOS signing/notarization checks. These checks establish the tested paths; they are not a claim of identical behavior in every IDE or a measured speed/cost improvement.

**Upgrade note:** server-backed features require a compatible World Tree server. Updating the CLI does not deploy that server. Use the suite installer for desktop applications; `gald3r install update` updates Core and its companions. Restart existing agent sessions to load updated binaries.

## [5.0.58] - 2026-09-12

**Safer upgrades, stronger recovery, and better session capture.** Gald3r 5.0.58 strengthens the foundation that existing projects depend on: preserving local behavior during upgrades, recovering older project records, and recording what agents actually did.

### Upgrade your tools without losing your project

- **Preserve local customizations and files with uncertain origins.** Platform upgrades retain content they cannot safely identify as replaceable framework output. Skill-directory files participate in edit protection, backups and provenance tracking.
- **Protect owner configuration.** Repeated upgrades replace only recognized generated annotations, preserving later settings, timestamps and original text formatting.
- **Make incomplete upgrades visible.** Upgrade reports retain an incomplete checkpoint before finalization and report failures to save the final result. A changed version stamp alone is not treated as proof of success.
- **Exercise real existing workspaces.** Release admission requires candidate-specific upgrade evidence across the configured workspace, including backups, repeat upgrades, preservation checks and explicit warning triage.

### Recover project history faithfully

- Legacy decision recovery preserves original ledger backups, Windows line endings and UTF-8 markers.
- Constraint migration accepts supported severity spellings without rewriting their original meaning, while unknown values still require reconciliation.
- Export recovery checks existing provenance permissions before replacing files, and upgrade backups avoid duplicate entries for overlapping report paths.

### Capture real conversations across agent platforms

- Windows Codex hooks use the native PowerShell host correctly and preserve blocking exit codes. Capture distinguishes human messages from injected setup context while retaining repeated turns and assistant replies.
- Native Windows Cursor capture handles its UTF-8 input and preserves Markdown horizontal rules inside answers. Interactive capture was verified; non-interactive Cursor modes that omit prompt/stop events cannot provide the same complete history.
- OpenCode capture can read the selected project's native SQLite session. Session-end ingestion processes chat logs without a global scan or pruning pass.

### More dependable project-to-project coordination

- Valkyrie exposes event-inbox authentication, access, rate-limit and transport failures and backs off instead of presenting an empty poll as success.
- Cross-project event delivery checks the intended destination. Peer asks distinguish unconfirmed delivery from a successful response.
- File-only WPAC delivery reports missing destinations and retains distinct records for repeated sends.

FreeToken connection guidance is also included for local AI through its OpenAI-compatible endpoint. Distribution checks reject missing or mismatched embedded source provenance so a release identifies the code it actually contains.

**Looking ahead:** the broader task lifecycle, simultaneous-swarm coordination and worktree cleanup overhaul ships in **5.1.0**. This entry describes the foundation shipped in 5.0.58, rather than attributing later functionality to an earlier release.

## [5.0.57] - 2026-09-11

This release focuses on reliable autonomous runs and safer project upgrades.

### Autonomous work that keeps moving

- Swarm workers report results to their coordinator. The coordinator owns board
  changes and saves Markdown projections at a safe boundary, preventing status
  updates from blocking the run with their own pending files.
- Completion checks distinguish tasks from bugs with the same number. Ordinary
  words in a ticket title no longer count as evidence that its code already exists.
- Claude workers retain subscription authentication while avoiding unnecessary
  lifecycle hooks. Finished verdicts no longer wait indefinitely for child exit.
- Code and review swarm commands expose value and severity range filters.

### Safer upgrades

- Root instruction refreshes preserve operator text outside managed blocks.
- Legacy cleanup preserves files unless their replacement content is identical.
- Legacy decision ledgers can be imported without restarting their IDs, and
  maintenance tasks are accepted consistently.
- Generated MCP configuration no longer embeds a resident bearer token.
- Windows setup detects older machine-wide desktop installations and explains
  how to remove them before continuing.

### Research and progress

- Vault searches give more weight to matching titles and tags.
- Momentum reports distinguish consolidations from completed work.
- Scheduled playlist ingestion supports pause, resume, immediate triggering and
  watermarks that prevent repeated ingestion of the same item.

## [5.0.56] - 2026-09-10

### Windows installer repair

- Fixed the empty Custom Setup screen that prevented installation. Core, Throne and IDE are selectable again, with destination selection and working Next/Back navigation.
- Added a native installer wizard check to the release acceptance tests.
- The MSI installs the Windows application suite. The standalone ZIP contains Core and its companions.

### Reliable updates and service restart

- Project upgrades now stop identified project services after the required backup and before changing project files. Binary updates verify the download before stopping affected services.
- Successfully updated project residents restart automatically and must pass a health check. Editor-owned MCP connections reconnect through their host; interactive sessions are not replayed automatically.
- Updates stop with an error if affected services remain running. Force termination is available explicitly through `--force-stop-running`.
- Installing identical binaries avoids unnecessary file replacement and backup churn while still checking for surviving sessions.
- Locked files and failed restarts are reported as failures instead of being hidden behind a successful update message.

### Project upgrade repair

- Fixed validation that incorrectly rejected current framework specifications.
- Restored capability inventory backfill and verification for supported project layouts.
- Excluded temporary test directories at the project root from overlay and learned-fact scans while preserving checks of real project content.

## [5.0.54] - 2026-09-09

One release number for Core, its companion programs, Throne, and IDE, with downloads grouped by operating system.

### Installation and version checks

- The Linux suite combines Core, Throne, and IDE in one download, with component and destination choices.
- The native Apple-silicon installer combines Core, its companions, Throne and IDE with component choices and a completion screen.
- Release checks compare each application's reported version against the cut version before packaging.
- Both public gald3r repositories receive identical download files and checksums.

### Reliability

- This cut includes the installer, platform-integration, and CI corrections prepared since the last published release, 5.0.52.
- The unpublished 5.0.53 draft is superseded by this release. Its existing artifacts are not relabelled or mixed into the new cut.

### Upgrade

- CLI: `gald3r install update`.
- Desktop applications: use the download for your operating system above. Review the installation notes and signature limitations before installing.

### Known diagnostic limitations

- Codex diagnostics can incorrectly label a fresh overlay as stale or miss its installed platform specifications. Repeated force-reinstallation does not resolve that diagnostic mismatch.
- The platform verifier currently reports a TOML configuration check as passing without parsing it. The generated Codex configuration was independently parsed for this release.
- Generated Codex hooks passed isolated execution and UTF-8 capture checks. This does not certify that every user's Codex host has enabled and trusted those hooks.

## [5.0.53] - 2026-09-06

_No public release notes were provided for v5.0.53._

## [5.0.52] - 2026-09-06

_No public release notes were provided for v5.0.52._

## [5.0.0-beta.51] - 2026-09-04

_No public release notes were provided for v5.0.0-beta.51._

## [5.0.0-beta.50] - 2026-09-03

Further notes for the next cut go here. Hook first, then topic headings
and bullets. Leave this placeholder until that copy is ready.

## [5.0.0-beta.49] - 2026-09-02

_No public release notes were provided for v5.0.0-beta.49._

## [5.0.0-beta.48] - 2026-09-02

Your project agents can now talk, and you can put all of them in one room.

### Talk to your project agents

- The per-project chat answers through a model when one is available: it reads the project first (search, board, status) and asks a local runtime such as Ollama or LM Studio to answer over that context. Name a provider in the project config to choose one; nothing paid is ever picked for you. With no model reachable you still get the grounded structured answer, clearly marked as such, and every answer shows which model or fallback produced it.
- The Council Room convenes every project agent in the workspace at once: pick who joins, mute or remove anyone, ask one question, confirm how many agents it will reach, and watch the answers land in one transcript attributed to each project. Open it from the Workspace page.

## [5.0.0-beta.47] - 2026-09-02

Throne starts showing you the whole workspace, and the engine stops accepting work nobody can verify.

### Throne: see the workspace, not just the project

- A Workspace graph opens the Workspace page: every project in your workspace as a node with its name and project type, a lit indicator when that project's Valkyrie connector is running, and a badge when its project agent is fitted out. Projects the manifest names but cannot resolve are listed separately instead of silently dropped.
- The Momentum board now lives inside the Project page, so opening a project shows its totals, overview tiles and tasks by status without a detour.
- The coordinators view gains an Organization scope beside the per-project one, and tells you plainly when you do not have access to an organization's presence rather than showing an empty room.
- When world_tree is unreachable, the coordinator graph still shows a Valkyrie connector that is running on this machine.

### Throne: decisions, history and settings

- An Approvals queue on the Mission Control page lists actions agents are waiting on; approve with an optional note or reject with a required reason, backed by a durable ledger.
- Chat history is real: sessions come from a ledger with no cap and page back to the oldest one. Recording sessions from the assistant is the next step.
- The scheduler settings page shows whether the local scheduler is running, its process id and last tick, and lets you change the cadence of the two default inbox jobs.
- The AI Assistant provider picker only offers providers the app can actually chat through, and says so when saved credentials exist but none are usable.
- Every gated page uses the same upgrade affordance: required tier, reason, and a button to billing.

### Engine: acceptance criteria are part of coding now

- Claiming a task without acceptance criteria warns you; finishing it is refused until criteria exist, and one command can add them and complete in the same call.
- A review PASS on a task with no criteria is recorded as a FAIL with the reason "No acceptance criteria to test", so the item goes back to the implementer with the fix spelled out.
- `gald3r task claim` is a verb.
- Two project-agent jobs run every 15 minutes by default: the agent inbox poll and a free, local read of the WPAC file inbox. No host scheduler, no paid calls.

### Fixes

- Human-action requests sent through the ask verb now always reach the sibling project's inbox, even when the server answered.
- The WPAC inbox stops re-listing closed messages whose files were deleted.
- Throne's WebView polls carry the native session token through a host-side request, ending the false "session expired" bounce after login, and the frontend typecheck passes again.

## [5.0.0-beta.46] - 2026-09-01

Your project's agent can now address another project's agent on the event
wire — delivery still waits on a server catalog deploy.

### Ask another project

- Same-machine asks still write the local mailbox, as before.
- `gald3r project-agent ask --to-project <id> …` queues a remote question and
  flushes the outbox immediately.
- The resident Valkyrie inbox loop now drains that same outbox on every tick,
  so answers are not stranded on disk.
- You need a signed-in session. Team coordination (or the Redis coordination
  add-on) is required; solo and harvest keys are refused.
- Production `api.gald3r.ai` does not yet list the new event types in its
  catalog (checked against the live OpenAPI enum). Source has them; the
  running API does not. Until that deploy, a remote publish will be rejected.

### Board collisions, not folder sync

- Incoming field-level collisions are kept as a visible conflict log.
  Nothing last-write-wins. Status reports a pending-conflict count.
- This is not instant sync of `.gald3r/` folders, task files, or the local
  database. Server board writers stay gated.
- Do not treat this cut as a multi-user coordination product. The
  verification ladder is still the wedge.

### Left out on purpose

- No `task claim` alias, Longship chat-join, entitlement-flag seed, or
  error-intake work in this binary.
- No Postgres ingest for mailbox or conflict rows.

## [5.0.0-beta.45] - 2026-08-31

Your repo can answer you now. Talk to it from the terminal or a slash
command — same brain as Throne — instead of opening a second editor
window on the board.

### Talk to the project

- `gald3r project-agent status`, `ask`, and `chat` — or `@g-project-agent`
- Same engine Throne and the resident connector already use
- Set `GALD3R_AGENT_FITOUT` to pick the domain fit-out (terminal and Throne)
- Agents offer Valkyrie when you need a live question to another project,
  not only when you name it

### Worktrees that clean up

- Windows no longer dies on the first Permission denied from Defender,
  Cursor, or the search indexer
- Cleanup retries the lock, names leftovers that still will not delete,
  and reclaims folders git already unregistered

### Autopilot you can actually steer

- `--gauntlet` on every `@g-go*` command (off by default; same knobs as
  the autopilot loop)
- `-1` turns a numeric cutoff off — no more fake `999999999`
- Dispatch briefs can be a file path instead of a 4–5 KB paste
- A graceful stop finishes in-flight work; only `--now` abandons it
- Merged work is verified, not re-implemented from a stale bug text

### Faster lookups, safer vault

- `gald3r search` is about 10× faster on a large tree (seconds, not
  minutes) — agents stop falling back to blind grep
- Vault ingest commits the vault repo after a write, so research is not
  sitting uncommitted on disk

### New commands

- `/g-cm` — CARVER matrix for what to do next
- `/g-gilf` — senior-expert answers, no 101-level padding

## [5.0.0-beta.44] - 2026-08-28

This beta closes a serious board-integrity defect class, removes the biggest
throughput bottleneck in autonomous runs, and cleans internal-only content out
of the installed payload.

**Your completed work stays completed.** A multi-day defect class that could
silently revert already-resolved tasks and bugs during autonomous merges is
closed structurally: agent worktrees no longer see board records at all, commit
safety fails closed whenever a merge or conflicted state is in progress, claim
cleanup can no longer overwrite a resolution that landed in the meantime, and
the verdict-recovery safety nets were rebuilt to survive the new isolation.
Completing a task now also requires its acceptance criteria to be ticked at
write time — the evidence gate fires when the status changes, not hours later.

**Autonomous runs keep moving.** Finish-gate checks across pending branches now
run in parallel instead of one at a time, so a single slow check no longer
stalls everything queued behind it. Each agent lane is watched individually by
silence rather than a shared deadline — one dead lane frees its slot while
healthy siblings keep working, and results are credited the moment each lane
reports instead of waiting for the whole batch. Repeatedly-failing merge
attempts are remembered and skipped instead of retried from scratch every run.

**Discipline your agents inherit.** New shipped protocols raise the floor for
every agent driving the system: a three-verdict verification contract
(VERIFIED / NOT VERIFIED / INCONCLUSIVE) for proving a fix actually works, a
flake-handling protocol with a shared known-flaky-tests index that stops
re-diagnosing the same failure, a standing merge-conflict-resolution brief with
hard guardrails, and a reviewer flow that gathers evidence in parallel before
the judgment pass — measured at a fraction of the previous review cost.

**Cleaner installs.** Maintainer-only content that had leaked into installed
projects — internal release-pipeline references that could misdirect your
agents — is scrubbed from the shipped payload, a release gate now blocks it
from ever shipping again, and upgrading overwrites the affected files in
existing installs. Bug routing is now explicit: defects in your own project go
on your board; suspected defects in gald3r itself go upstream via `gald3r
gfix`. New projects also receive `COMMANDMENTS.md`, an owner-editable home for
the guiding principles above any single rule (shipped intentionally blank).

**Also in this build.** A backlog Momentum Board inside Throne (project page,
landing module, and fleet tiles from live data), an update alert when a newer
release is available, and a code-navigation tool (`gald3r graph
explore|impact|callers` plus an MCP equivalent) that returns a symbol's
declarations, callers, and blast radius in one call — byte-identical to what
your editor reads.

Full technical detail is in CHANGELOG.md.

## [5.0.0-beta.43] - 2026-08-27

This beta makes the autopilot genuinely self-healing and hardens the paths users
actually hit.

**Autopilot that finishes what it starts.** The engine now merges completed work
itself with an automatic conflict-resolution ladder, salvages interrupted work
before anything is lost (dirty worktrees are preserved automatically and stranded
branches are garbage-collected), unblocks dependent items the moment their
blockers complete, and runs an honesty gate at startup that refuses to launch on
unverified board state. Agent lanes now report liveness continuously, and review
verdicts apply end-to-end without manual intervention — including a
severity-based cap that routes high-impact closures through explicit
confirmation.

**Safer economics.** Metered agent spawns are classified before launch and
refused without explicit opt-in; the authenticated account identity is shown
before anything spends. Context-window telemetry for agent lanes now reads the
vendor's own transcript, so burn gates measure instead of guessing.

**Memory that compounds.** Sessions now compile into a searchable project wiki
automatically at session end, and each new session starts with that knowledge
injected — bounded, and only when there is real content.

**Quality of life.** Legacy provider configuration files migrate automatically
with timestamped backups instead of being refused. `gald3r db query` offers
fail-closed, read-only SQL over the project database. Release cuts now stamp
every shipped item with its release and publish backlog momentum stats. The
validator repairs previously hard-erroring status values. Numerous 3D
entertainment-stage improvements landed: large static geometry batching,
per-prop interaction hit-boxes (72% fewer interactive objects), character
pose-rendering hardening, and verified demo + broadcast modes.

Full technical detail is in CHANGELOG.md.

## [5.0.0-beta.28] - 2026-08-16

**The resilience build.** The loop now survives its own worst moments — and
leaves a complete forensic trail when anything goes wrong.

- **One stuck task can never crash a run again.** The crash class where a
  requeued work item could take down the whole loop mid-run is fixed at three
  layers: the root ordering bug, graceful refusal instead of failure, and a
  recovery net around the scheduler itself.
- **Budget exhaustion finishes what it started.** When the work budget runs
  out, in-flight items complete, merge, and get reviewed before the run ends —
  nothing is abandoned half-done, and never-started items report as exactly
  that (one summary line, not a wall of false failures).
- **Blocked work stays blocked.** The work picker now honors every dependency
  mechanism (blocked-by, unmet dependencies, gate markers) through one shared
  rule — a blocked item can no longer burn a full agent turn.
- **Forensic replay.** New: `gald3r autopilot replay RUN_ID` reconstructs any
  past run entirely from its durable records — per-lane timelines, what showed
  life on which channel, and flags for anything the records cannot
  substantiate. Debugging a run is now one command, not archaeology.
- **Large playbooks can't be silently truncated.** Oversized prompt assets are
  delivered as file references (`--out` on `prompt get`, automatic in the MCP
  tool) so an agent always reads the whole document.
- **Issue triage foundation.** A deterministic classifier for inbound GitHub
  issues with injection screening built in: hostile content quarantines,
  feature requests route to a human, issue text is always data — never
  instructions.

To verify a download: each release asset ships with a SHA-256 checksum file;
compare with `certutil -hashfile <asset> SHA256` (Windows) or
`shasum -a 256 <asset>` (macOS/Linux).

## [5.0.0-beta.27] - 2026-08-16

**The supervision build.** This release is about one promise: when the autopilot
loop is running, it is either shipping work or telling you exactly why not — never
silently spinning.

- **Reviews now finish everything.** The review phase can verify bug fixes as well
  as tasks, so a queue of completed-but-unverified bug work drains instead of
  accumulating. A new `gald3r go-bug-review` verb gives any bug a fresh-eyes
  verdict turn on demand.
- **Fresh work wins.** The work picker now remembers, across runs, which items have
  repeatedly produced no real change, and ranks fresh actionable work above them.
  Nothing is ever dropped — repeat offenders just stop crowding out your queue.
- **Safety gates always arm.** When a provider exposes no cost or context
  telemetry, the loop's burn ceiling, context stop, and time gates no longer sit
  inert: they arm on computed proxies (wall-clock, iteration count, output volume)
  and say so plainly in a once-per-run banner. A run that keeps iterating without
  completing anything now trips a no-progress breaker instead of running for hours.
- **Silent workers get reclaimed.** A worker that stops producing output is
  detected, cleanly killed (including its child processes), and its lane is
  immediately refilled with new work — one stalled worker no longer starves the
  rest of the run.
- **Briefs trust your board.** Agent briefs now state explicitly that the task's
  own recorded notes and history outrank any repository document that contradicts
  them — an agent can no longer refuse work because it found a stale page.
- **Consistent health reporting.** `gald3r doctor` and the running loop now agree
  on whether a project participates in workspace coordination, using one shared
  detection rule.

To verify a download: each release asset ships with a SHA-256 checksum file;
compare with `certutil -hashfile <asset> SHA256` (Windows) or
`shasum -a 256 <asset>` (macOS/Linux).

## [5.0.0-beta.26] - 2026-08-15

**The throughput build.** beta.26 makes the loop spend its budget on work an agent can
actually finish — and hand everything else to you, once, instead of retrying it forever.

- **The loop stops re-attempting items a human has to unblock.** A failed review whose
  remaining acceptance criteria are human-gated parks the item in your attention queue
  after one attempt. Any item caps at three implement attempts per run, then parks with a
  named reason. No more burning full model turns writing "no new changes" essays.
- **The picker skips un-implementable work**: items whose remaining criteria are
  human-gated are never offered to an implementer, and an item that merges with no
  changes is not re-offered in the same run.
- **Parallelism holds at your `--lanes` setting** — a worker that dies at spawn frees its
  slot for the next item immediately.
- **Windows reliability**: the worktree marker write now rides through antivirus/indexer
  file locks instead of killing the worker, and projects that keep `.gald3r/` out of git
  no longer see refused staging messages every cycle.
- Per-iteration summaries report real review PASS/FAIL counts.

**Recommended before your first beta.26 run:** `gald3r backlog-curate` (or the
`@g-backlog-curate` command) to sweep stale and human-gated items off the active floor —
then the loop's whole budget goes to real, landable work.

**Verify a download:** check `SHA256SUMS` and run `gald3r --version` — expect
`5.0.0-beta.26`.

## [5.0.0-beta.25] - 2026-08-15

**The stability build.** beta.25 consolidates two weeks of rapid field-driven fixes into
one hardened release: the loop tells the truth about its own state, upgrades are safe, and
budgets finally mean what they say.

- **Budget you can explain in one sentence: it is the number of tasks and bugs the loop
  will attempt to handle.** Reviews never consume budget — they are part of the workflow,
  not new work. A task that implements, fails review, and retries costs two attempts, and
  the end-of-run summary reports exactly that.
- **Completed work gets finalized first.** When items are waiting for review, the loop
  dispatches reviewers before starting anything new — and if the coordinator under-reports
  the review queue, a deterministic fallback spawns the reviewers anyway.
- **The board never lies anymore.** A failed or empty merge rolls the item back and
  requeues it instead of leaving a false "done"; claims release themselves; killed workers
  leave logs, ledger events, and released claims behind; end-of-run summaries report real
  PASS/FAIL counts and a truthful final state.
- **Safe upgrades.** `gald3r install update` detects wrapper scripts and already-damaged
  files on PATH, updates the real install instead of overwriting a shim with binary bytes,
  and warns when your shell would still resolve an old copy. `gald3r doctor` flags stale
  binaries and version mismatches.
- **MCP servers launch reliably.** Generated MCP configs now point at the exact installed
  binary instead of whatever a PATH search happens to find.
- **No more Python-era instructions.** Every guide, skill, and playbook now uses the plain
  `gald3r` command — nothing asks you for a `uv` environment.
- Agent spawns that could hang silently (a known Windows launcher edge) are refused loudly
  before they start, and finished runs kill their entire process tree — no leaked workers
  burning quota overnight.

**Verify a download:** check the published `SHA256SUMS` file against your binary, and run
`gald3r --version` — it should print `5.0.0-beta.25`.

## [5.0.0-beta.24] - 2026-08-15

_(Nothing staged yet. Add short, business-level, user-facing notes here before the next cut.)_

## [5.0.0-beta.23] - 2026-08-14

Autopilot now runs implementers in parallel by default. Use `--no-code-swarm` if you want the old one-at-a-time coding path. Sibling count defaults to 5 (recommended 3–8; higher values are allowed and warn). `--budget` is an attempt cap; `0` means unlimited.

Vault-first research is on: agents search your local knowledgebase before the internet, and memory recall treats ingested research notes as first-class results.

A local scheduler can wake HEARTBEAT rows without keeping Throne open. Doctor `--apply` upgrades a legacy WPAC inbox to the thin index plus per-message files.

## [5.0.0-beta.22] - 2026-08-14

BUGS.md is now a slim table of links, the same shape as TASKS.md. Filing or
rebuilding bugs no longer reprints every bug as a multi-paragraph dump in the
index. Already-corrupted projects: run `gald3r bug regenerate-index --apply`.
The full description still lives in each `bugs/bugNNN_*.md` file.

## [5.0.0-beta.21] - 2026-08-13

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before cutting._

## [5.0.0-beta.20] - 2026-08-13

Autopilot (`gald3r autopilot loop` / `@g-go-go`) now runs multiple implementers at once by
default. Use `--no-code-swarm` when you need one-at-a-time (debugging, or a host that cannot
run several coding agents together). Merge-back stays serialized so parallel worktrees do not
wedge the git lock.

## [5.0.0-beta.19] - 2026-08-13

Field fixes from the beta.17 Windows/Cursor run, for testers who already installed beta.18.

**Conductor vs parallel work.** `@g-go-go` / `autopilot loop` stays sequential (that honesty shipped in beta.18). This cut makes the sequential path survivable: the liveness heartbeat can see bucket output, silent buckets are killed after **30 minutes** by default (was 5), and a still-running bucket writes a live log so a kill is diagnosable.

**go-bug honesty.** If the agent’s last word is `VERDICT: FAIL`, the bug stays open. A docs-only commit no longer marks it Resolved. Empty bug specs are filled from the markdown file (and the database if needed); a Critical bug with only a title is not dispatched. Briefs inside an isolated worktree say so, and tell the agent to commit on that branch.

**One loop per repo.** Starting a second `autopilot loop` while one is still alive is refused. `autopilot stop --now` also tears down leftover loop processes recorded on sibling run markers. On Windows, INFO progress lines no longer show up as `NativeCommandError` crash spam.

**Graceful stop during a sequential bucket.** `autopilot stop` (without `--now`) skips any bucket that has not started yet and gives the one already running three minutes, then kills it. You do not wait out a 25-minute coding turn. `--now` still stops immediately.

**Stranded claims after an upgrade.** Starting a new loop releases leftover `go-bug` in-progress claims from a previous binary (the ones that blocked redispatch after upgrade). Bugs a human marked in-progress are not touched.

**Database MCP in the brief.** If Oracle or another MCP is configured (for example port 6002), the implementer brief says so. Agents should use it instead of claiming they need a DBA.

**Install update vs leftover processes.** If another `gald3r` process still has the old binary open, update still lands via rename-aside, then lists those PIDs and tells you to run `gald3r shutdown --force` so the next `gald3r` is the new build.

**Still not this cut.** GitHub filing polish beyond the beta.18 gfix hollow/`gh` warning (reporter identity ranking). 16A review-phase items (L8–L11, L4, L7) remain unconfirmed until a review phase is actually run.

## [5.0.0-beta.18] - 2026-08-13

Autopilot loop docs now match the binary: `@g-go-go` runs one implementer at a time. Parallel
coding is `@g-go --swarm`, not a hidden loop flag.

Field reports (`gald3r gfix`) warn in the draft itself when GitHub CLI cannot auto-file, fill
watchdog evidence from the last captured kill when you type the class by hand, and refuse to
auto-file an empty watchdog report unless you pass `--force`.

## [5.0.0-beta.17] - 2026-08-13

This build is the field follow-up to 5.0.0-beta.16. Autopilot now treats a finished
no-commit turn as real work instead of an idle failure, so a correct "nothing to
commit" triage no longer trips the capacity breaker and kills a run that still has
queued work. Claims held by buckets that die at run-end are released instead of
occupying implementer slots forever.

On a Cursor host, review without an explicit provider prefers the Cursor agent over
a missing local model. A transport error is a run/provider problem, not a mass
FAIL of every task under review. A complete implementation is not marked failed
because teardown hit a brief unauthorized blip. Review verdicts still count when
the JSON file write is blocked, as long as the reviewer stated a verdict in text.

`constraint add --rule-file` works without a dummy positional argument; update and
delete can repair a bad row. `gfix` warns at draft time if `gh` is missing or not
logged in.

Primary-checkout git applies wait on an index lock and retry instead of deleting
the lockfile.

## [5.0.0-beta.16] - 2026-08-12

**Spawned agents now receive their complete instructions — every time, at any size.**
This release closes the last known gap in the orchestration pipeline: agent briefs are
now delivered whole, never truncated.

- **Complete-brief delivery.** Large agent briefs (coordinator, implementer, and
  reviewer) are written to a file inside the project's own log directory, and the
  spawned agent receives a short pointer to read it — instead of squeezing the brief
  through the operating system's command-line length limits. Briefs of any size now
  arrive intact on every OS, and each delivered brief is kept on disk so you can see
  exactly what an agent was told.
- **Windows launcher-shim hardening.** Some agent CLIs on Windows launch through shell
  wrapper scripts that can mangle multi-line text of any length. gald3r now detects
  those wrappers and automatically switches to file delivery — even for small briefs.
- **Multi-line input everywhere.** Every free-text option across the CLI (task and bug
  descriptions, notes, memory bodies, and more) now accepts `--<flag>-file PATH` and
  `-` for stdin, so multi-line content never has to survive shell quoting on the
  command line.
- **Truthful self-diagnostics.** `gald3r selftest` now checks hook wiring for every
  installed platform overlay (not just Claude), understands the opt-in git-hooks
  setup instead of reporting a false failure, and verifies active project constraints.
  `gald3r doctor` gains a PATH check that flags stale or shadowed `gald3r` binaries —
  including version mismatches between what's installed and what your shell actually
  runs.
- **Local AI: Unsloth Studio documented.** The local-AI guide now covers Unsloth
  Studio setup (keyed endpoint, port 8888) alongside Ollama, LM Studio, vLLM, and
  llama.cpp.

**Verify a download:** check the published `SHA256SUMS` file against your binary, and
run `gald3r --version` — it should print `5.0.0-beta.16`.

## [5.0.0-beta.15] - 2026-08-12

This release delivers the first real autonomous throughput on every supported
configuration — and gives users a one-command way to report anything that still goes
wrong.

- **Worker agents actually work now.** The agent CLI is invoked correctly for
  non-interactive use (the missing print-mode and trust flags explain both the earlier
  silent hangs and the "completed but changed nothing" runs), a turn that produces zero
  output is honestly classified as a failure instead of a completion, and every worker's
  own output is captured into its per-task log.
- **Stale workspaces refresh themselves.** A previously-attempted task's working copy is
  automatically recreated against the current code before dispatch, so finished work can
  always merge; a new `--stale-base-action` flag keeps the choice in your hands.
- **Interrupting a run is clean.** Stopping releases the claims of exactly the workers it
  terminated — no leftover locks, no manual cleanup.
- **NEW: `gald3r gfix` — one-command bug reporting.** When something fails, gald3r can
  draft a complete report from its own logs, automatically scrub personal information
  (usernames, hostnames, paths, secrets — and it shows you what it removed), let you edit
  the draft, and only after your explicit confirmation open a prefilled GitHub issue.
  Duplicate reports are detected and pointed at the existing issue. You control the offer
  level (off / critical-only / all), asked exactly once.

To verify a download: checksums ship alongside every asset on the release page; Windows
binaries are Authenticode-signed, macOS binaries notarized.

## [5.0.0-beta.13] - 2026-08-12

This release restores the autonomous pipeline's full operating knowledge and makes its
safety checks real.

- **The autopilot coordinator got its complete instructions back.** The condensed
  internal briefing that made autonomous coordinators unreliable at delegating work has
  been replaced with the full, field-proven version — restored from the era when
  multi-hour unattended runs worked, carried inside the binary, and adapted to the
  current engine. Coordinators now receive complete work-item detail up front (acceptance
  criteria, descriptions, notes), so they act immediately instead of burning time and
  tokens re-reading the project.
- **Pipeline guidance restored across the board.** The built-in playbooks for the go
  command family were audited line-by-line against their proven predecessors; dozens of
  operating rules that had been lost to over-condensation are back, and every statement
  about what the binary enforces was verified against the actual code — several stale
  claims were corrected to say honestly what is and isn't automated yet.
- **`gald3r go-preflight` now performs the workspace safety checks it describes**:
  cross-project inbox conflict detection, and a clean-status check across workspace
  member repositories, both with clear remediation output when they fire.
- **Verified before shipping**: full test pass across the affected engine, plus a real
  end-to-end autonomous loop run (live coordinator, live worker agents, real tasks
  completed) on this exact build.

To verify a download: checksums ship alongside every asset on the release page; Windows
binaries are Authenticode-signed, macOS binaries notarized.

## [5.0.0-beta.12] - 2026-08-11

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.11] - 2026-08-11

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.10] - 2026-08-11

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.9] - 2026-08-11

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.8] - 2026-08-10

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.7] - 2026-08-10

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.6] - 2026-08-10

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.5] - 2026-08-10

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.4] - 2026-08-09

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.3] - 2026-08-09

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.2] - 2026-08-09

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [5.0.0-beta.1] - 2026-08-09

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [4.0.0-beta.3] - 2026-08-05

_No public release notes have been written yet for the next tag. Replace this line with
business-level notes before running `gald3r release stage --apply`._

## [Unreleased] — v4.0.0

Targeting all three platforms — Windows, macOS, and Linux — in one release.

### Added
- **Signed binaries on every platform.** Windows builds are Authenticode-signed as *Gald3r Labs
  LLC* with a timestamp countersignature; macOS builds are signed with an Apple Developer ID and
  notarized. Every artifact ships with a SHA-256 sidecar so a download can be verified before it is
  run.
- **Windows installer.** An MSI alongside the standalone binary, for people who would rather not
  manage a PATH entry by hand.
- **winget support.** `winget install gald3r`, with upgrades handled the normal way.

### Changed
- **Faster startup.** Cold start dropped from roughly four seconds to about one, so single commands
  feel immediate rather than sluggish.

Full notes will be finalized when 4.0.0 ships.

---

## [4.0.0-beta.1] — 2026-08-01

First public build: a signed, self-contained Windows binary — no installer, no runtime, no Python
required.

### What gald3r is
A single-binary coding-agent platform with three parts that work together:
- **A project brain.** `gald3r setup` creates a `.gald3r/` store — tasks, bugs, plans, constraints,
  decisions — that every AI tool on your machine reads and writes. Cursor, Claude Code, Copilot and
  30+ others coordinate through the same state instead of each keeping private notes.
- **An agent runtime.** `gald3r chat` and `gald3r run` drive local models (Ollama, LM Studio, vLLM)
  or cloud providers, with a default-deny network gate around sandboxed runs.
- **CRASH components.** Commands, Rules, Agents, Skills, and Hooks that turn agent guidance into
  behavior the tooling actually enforces — not documentation an assistant may or may not follow.

### Added
- Authenticode-signed Windows binary with SHA-256 sidecar and timestamp countersignature.
- Autopilot (`gald3r autopilot loop`): rolling implement-then-review cycles in which reviewer
  agents are always independent and never verify their own work.
- Project state in SQLite with human-readable Markdown alongside it, so the data stays portable and
  reviewable in version control.

### Known limitations
- **Windows only in this build.** macOS and Linux binaries build in CI and ship together at 4.0.0.
- **Prerelease.** Some commands are thin, and a few depend on optional network services. Expect
  rapid iteration between now and 4.0.0.
- The bundled documentation's install section still leads with a from-source setup; prefer the
  binary install in the README.

### Verify your download
```powershell
(Get-AuthenticodeSignature .\gald3r.exe).Status          # -> Valid
(Get-FileHash .\gald3r.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\gald3r.exe.sha256                          # -> must match
```
