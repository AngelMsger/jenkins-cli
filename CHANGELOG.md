# Changelog

All notable changes to `jenkins-cli` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.15.3] - 2026-12-21

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.1`. A headless session sharing a config
  directory now reports incomplete replacement or logout for credentials
  recorded in an unavailable keychain. Fresh headless accounts still use
  the file fallback without launching D-Bus. Unix file replacement restores
  mode `0600`. Secret Service providers can expose `login` without `ReadAlias`,
  and malformed collection lists cause a storage error.

## [0.15.2] - 2026-12-20

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.0` so Linux and Unix sessions without a Freedesktop Secret Service or initialized `login`/`default` collection (such as WSL, containers, CI runners, and headless servers) automatically fall back to the `0600` credentials file on `auth login`, `auth status`, `doctor`, and `auth logout` instead of failing with `CREDENTIAL_SAVE_FAILED` / `CREDENTIAL_STORE_INACCESSIBLE`. Locked existing keychains and sandbox-blocked session buses continue to fail closed.

## [0.15.1] - 2026-11-29

- Pin agent-cli-kit v0.9.1. A standalone checkout can locate the shared CLI contract in the pinned module and the workspace rules in a sibling hub.

## [0.15.0] - 2026-11-23

- Add `auth login --browser` for new SSO users and migration from stored
  passwords to verified personal Jenkins API tokens. The terminal accepts an
  updated Jenkins user ID and can migrate aliases of the old identity together
  with confirmation. Login and the setup wizard check retained contexts before
  updating a shared credential. A configuration change during sign-in is
  reported, including whether the credential has already been stored.
- Detect Jenkins login challenges, keep authenticated API requests on the
  Jenkins origin, and include recovery in `auth status` and `doctor`.
  An anonymous or missing user ID now fails both identity checks.
- Treat a sign-in page returned with HTTP 200 after a build or queue write as
  an unknown outcome. Recovery checks the exact write target before any retry.
- Update the companion Skill to `0.2.10` with the browser sign-in workflow.

## [0.14.0] - 2026-11-10

### Added

- `pkg/apiclient` exports `Reader` and `Writer`; `Client` is now their union,
  with the same method set and signatures as before. A compile-time test pins
  both method sets, so a change that would break library callers or
  implementations fails the build.
- `apiclient.StopBuildNumber(ctx, client, path, ref)` stops a build like
  `Client.StopBuild` and also returns the number it stopped, resolving a
  permalink such as `last` once, before the stop. `Client.StopBuild` keeps its
  signature. With a `Client` this package did not build, it reads the build
  with `GetBuild`, stops it by number, and reports a failed stop by the write
  rule like the package's own clients.

### Changed

- A redirect the client does not follow is reported with agent-cli-kit
  v0.9.0's family redirect rule (`CLIError.WithRedirect`): its own code
  (`HTTP_<STATUS>`, server, exit 9), not retryable (the same request is
  redirected again), a hint naming where it points (the scheme and host only)
  and what a redirect usually means (a login page, a single sign-on proxy, or
  a `--base-url` that should use https), and `doctor` as the next step; a 3xx
  without a `Location` (a 300 or 304) gets a hint that the same request gets
  the same answer. A write's redirect keeps the write rule's hint and read
  steps. **Released output that changes for a read:** 0.13.0 reported a 300 or
  304 as retryable with "Retry later", and a read that loops through 10
  redirects as `NETWORK` (exit 8, retryable, a DNS/TLS/timeout hint), although
  nothing retried it; the loop now reports its tenth redirect the same way.
- A JSON or console read that gets a 3xx back is reported as that redirect.
  0.13.0 took any status below 400 as the answer: a JSON read failed to
  decode the empty or HTML body (`DECODE`, parse, exit 10), and a console
  read returned it as the log.
- `doctor` reports a check that got a redirect with status `redirected`
  instead of `unreachable`, and its `detail` adds the redirect hint (where it
  points, and to check `--base-url`); 0.13.0 showed only "Jenkins returned
  HTTP 302". The status and detail rules come from agent-cli-kit's `doctor`
  package, shared by the family.
- `pkg/errors` re-exports agent-cli-kit's `RedirectGuide`, which names the
  setting and next steps a redirect's error gives.
- Update the companion Skill to `0.2.9`: a redirect is not retryable, and
  `doctor`'s `redirected` status.
- The read-only wrapper keeps the inner client only as a `Reader` and blocks
  each `Writer` method itself, so a write added without a blocking override
  fails to compile instead of reaching Jenkins in a read-only session. No CLI
  behavior, output or error changes.
- A write that fails after it may have reached Jenkins (timeout, network
  error, 429, 5xx, redirect) now reports "Write outcome is unknown for …",
  `retryable: false`, and the reads that show the result as `next_steps`
  (`queue list` and `build list` after `job build`, `build get` after
  `build stop`, `queue get` after `queue cancel`), instead of a retryable error
  that invited a second build. Definite refusals such as 403 and 404 are
  unchanged. This is agent-cli-kit v0.6.0's shared write rule.
- `READONLY_BLOCKED` uses agent-cli-kit's shared wording: the message reads
  `operation "trigger a build" blocked: read-only mode is enabled`, the hint
  says read-only mode is the user's setting, and the next steps are
  `--dry-run` and, only for a write the user authorized, `--allow-writes`.
- Prompts (`auth login`, `config init`) use agent-cli-kit's
  `terminal.Prompter`; their wording is unchanged.

### Fixed

- `pkg/transport`, for a library caller that passes its own HTTP client
  (`Options.Doer`): a read with a body (a `RetryMethods` verb, or a request
  marked with agent-cli-kit's `transport.AsRead`) that the client turned into
  a GET on a 301, 302 or 303 is answered by that redirect, not by the GET's
  page, and a transient failure of that page no longer retries the read. This
  is agent-cli-kit v0.8.1. The CLI's own client never follows such a redirect,
  so the CLI's behavior is unchanged.
- `job build` no longer reports success with an empty `queue` when Jenkins
  answers without a queue item `Location`. The build was queued, so it fails
  with `WRITE_SUCCEEDED_RESPONSE_INVALID` and names `queue list` to find it.
  Only a URL whose path ends in `/queue/item/<n>/` counts as a queue item; a
  build or job page that merely ends in a number used to be read as one.
- A write answered with a redirect (a login page or single sign-on proxy, or
  `http` to `https`) is an unknown outcome with the redirect's status and a
  hint on what a redirect usually means. agent-cli-kit v0.7.0's transport
  returns the redirect instead of following it. Before, a `job build`
  redirect was followed with a GET and its landing page read as "Write
  succeeded … but no queue item"; a `build stop` or `queue cancel` redirected
  to a login page read as done; and a 307 or 308 sent the write again to the
  new location. A stop or cancel is still a success when Jenkins answers it
  with its own redirect to the build or queue page on the same host, with no
  query or fragment; the same path on another host (a single sign-on proxy)
  or with a fragment (a fragment-routed login page) is an unknown outcome.
- A library caller that passes its own HTTP client in `Config.Transport` (one
  that follows redirects by Go's policy, or builds responses without the
  request) gets the same answer for a redirected write as the CLI: an unknown
  outcome with the redirect's status, never a login page read as a queued
  build, and the stop and cancel acknowledgment check no longer panics on a
  response without its request. This is agent-cli-kit v0.8.0, which answers a
  write with its first response whatever client sends it.
- `build stop <path> last` (or another permalink) resolves the permalink to
  its build number first and stops that build. It used to post to the
  permalink and, after an uncertain stop, name `build get <path> last`, which
  could by then show a newer build. The output's `build` is now the number.
- Mask passwords embedded in the server URL in `--verbose` request logs, with
  agent-cli-kit v0.6.0's transport.

- `--verbose` now logs each request to the server (method, URL and status) on
  stderr for every command, `doctor` and the login check. It used to log a bare
  `> METHOD URL` line only for the connectivity probes, so most commands logged
  nothing although the error guidance points at the flag. It uses
  agent-cli-kit's transport log, which never writes headers or bodies, so the
  parse-error guidance no longer says `--verbose` shows the raw response; it
  says what `--verbose` shows: each request's URL and status. The release check,
  which asks for a newer version, is not logged.

## [0.13.0] - 2026-10-27

### Changed

- `auth reuse` looks beyond the context's own scheme. A context without a
  username (under either scheme it then has no login of its own) still
  considers contexts under its own scheme first, then an API token or password
  for the same Jenkins under the other scheme: another context's, or one stored
  for this Jenkins that no context points at any more, paired with the usernames
  its contexts record (only when every context on that credential key is this
  same Jenkins URL). A context that records a username is never changed. Checks
  the command did not make before run within ten seconds (or `--timeout`), adopt
  only on reliable evidence that the context has no working login (it records
  no username, or the keychain itself answered during this run), and otherwise
  leave the earlier answer. A scheme supplied by flag, environment, `.env` or a
  credential variable keeps reuse within it. A context without a username is no
  longer looked up as a source, and a source whose secret is reliably absent no
  longer fails the command. The decision now comes from agent-cli-kit's shared
  `reuse` package.
- The `auth reuse` result adds `scheme`, `username`, `account` (the Jenkins user
  `id` the login authenticated as), `account_name` and `next_steps`. An API token
  and a password of one account are one login instead of a choice;
  `AUTH_REUSE_AMBIGUOUS` adds `details.candidates`.
- `config set-context`, `auth guide`, missing-credential errors, `doctor` and HTTP
  401 errors list `auth reuse` before any sign-in step when the configuration
  file shows that a stored login could apply.
- A context may now change scheme through `auth reuse`. A setup tool that passes
  the old `--auth-scheme` to every command reports a context conflict for it
  until it stops pinning the scheme.
- Update the companion Skill to `0.2.8` for `auth reuse`.

### Added

- `auth reuse --from-scheme <scheme>` selects the credential stored for this
  Jenkins under that scheme, paired with the usernames recorded for it; with
  `--from-context`, paired with that context's username.

## [0.12.1] - 2026-10-19

### Changed

- The `skill` commands, the Skill notice and `doctor` read the Skill version,
  load state, installed copies and agent directories through agent-cli-kit's
  `skill` package instead of a private copy. Output is unchanged.

### Fixed

- Preserve partial credential-save outcomes and return host credential-store recovery for failed login persistence or logout.

## [0.12.0] - 2026-10-13

### Added

- `build get` reports the Git commit the job built as `revision` (`sha`,
  `branch` as Jenkins names it, `remote`), from the Git plugin's build data.
  When a build checked out several repositories, such as a Pipeline shared
  library, the job's own Git remote picks one; only freestyle and multibranch
  jobs declare it, so for other jobs `revision` is left out rather than
  guessed. It is also absent when the build has no Git data.
- Update the companion Skill to `0.2.7` for `revision`.

## [0.11.0] - 2026-10-12

### Added

- `config delete-context <name>` removes a context. Its stored secret is removed
  too, after the config file is written, unless another context on the same
  server and authentication scheme still uses it. Deleting the current context
  makes the first remaining one current; the only context cannot be deleted
  (`LAST_CONTEXT`).

### Changed

- `config get-contexts` lists contexts, matching the rest of the family; its
  output is unchanged. `config contexts` keeps working as a hidden command.
  Hints and next steps (`UNKNOWN_CONTEXT`, `auth reuse`) and the
  `--from-context` help now name `config get-contexts`.
- A new context name from `config init --context` or the wizard's "add" prompt
  is saved trimmed and in lower case (`--context Prod` writes `prod`), as
  `config set-context` already did. A blank `--context` fails with
  `CTX_NAME_EMPTY`. Existing names keep their spelling and still match in any
  case.
- Update the companion Skill to `0.2.6` for the context commands.
- Layered configuration, context selection, the config file write and
  `config set-context` planning now come from agent-cli-kit's `config`
  package. Commands, output, error codes, hints and the `config.yaml` format
  are unchanged.
- Credential validation, header encoding, keychain lookup and the credential
  recovery errors now come from agent-cli-kit's `auth` package. Messages, error
  codes and stored credentials are unchanged.
- Output rendering, argv correction, the release check, the credential store,
  and the code behind `pkg/errors` and `pkg/transport` now come from the shared
  [agent-cli-kit](https://github.com/AngelMsger/agent-cli-kit) module. Commands,
  output, exit codes, hints and stored credentials are unchanged, and
  `pkg/errors` and `pkg/transport` keep their exported names.

### Fixed

- Never raise the macOS "Reset To Defaults" keychain dialog. When the user's
  HOME had no default keychain (common in agent sandboxes), saving a credential
  made macOS offer to reset the default keychain, then failed with `exit status
  154`. The credential store now checks for a default keychain first, once per
  store, and uses its protected file fallback when none exists. Ported from
  `openobserve-cli`.

## [0.10.1] - 2026-10-06

### Fixed

- Align the shared NDJSON renderer with the family pagination contract: emit
  continuation metadata on stderr after successful rows, preserve projections
  and empty filtered pages, and support command-specific continuation flags.
  Current Jenkins lists remain unpaginated and emit no continuation notice.
- Update the companion Skill to `0.2.5` and clarify the unpaginated output
  contract in help and documentation.
- Name all thirteen coding agents `skill install` detects on the landing page,
  which listed two, and link all seven family CLIs from the README and the
  landing page.

## [0.10.0] - 2026-09-24
### Added

- Add `auth reuse` to verify and associate an existing matching login with a team
  context without another login or copying secrets; include dry-run and explicit
  source selection for ambiguous identities.


## [0.9.0] - 2026-09-17

### Added

- Add offline `config set-context` with target-specific presets, explicit conflict
  handling, activation, and dry-run; add `--auth-scheme`, `--credential-url`, and
  matching environment variables.
- Add `auth guide` with display-only credential pages, navigation fallbacks, and
  product-aware guidance shared by login, setup wizards, and missing credentials.

### Fixed

- Persist the personal username and authentication scheme after login; verify
  authentication and reject a mismatched service before storing credentials.
- Preserve credential-page metadata and replace configuration files atomically.

## [0.8.2] - 2026-09-16

### Fixed

- Inject a fixed release version into the update-notice end-to-end test so
  shallow CI checkouts do not depend on tag discovery.

## [0.8.1] - 2026-09-16

### Fixed

- Make the companion-Skill doctor test use both Unix `HOME` and Windows
  `USERPROFILE`, so native Windows CI validates version alignment against the
  isolated test home instead of the runner account.

## [0.8.0] - 2026-09-16

### Added

- Close the CLI/Skill upgrade loop: update notices provide ordered CLI upgrade,
  Skill refresh and agent-reload steps; versioned handshakes detect stale or
  legacy loaded Skills; `skill status` compares loaded, installed and embedded
  versions; and `doctor` reports companion-Skill state without changing its
  connectivity verdict. npm setup text now treats Skill refresh as an explicit
  post-install/post-upgrade step. Skill bumped to `0.2.1`.

## [0.7.1] - 2026-09-16

### Fixed

- The executable Skill example test normalizes checkout line endings before
  Bash fence extraction and execution, fixing Windows CI with CRLF files. It is
  now exercised with both LF and CRLF inputs; Skill 0.2.0 is unchanged.

## [0.7.0] - 2026-09-16

### Added

- Queue items expose `cancelled` and optional `executable.number` / `url`, so a
  triggered request can be followed to its assigned build without guessing the
  latest run. The queue item's existing `url` remains the job URL.

### Fixed

- Missing stage/test endpoints no longer claim that the job is freestyle or
  tests did not run; recovery guidance preserves the requested job and build.
- The Skill's shell recovery example preserves the command's exit code and is
  exercised against success and failure cases.

### Changed

- Skill 0.2.0 pins build numbers throughout diagnosis and queue handoff, defaults
  to log snapshots, bounds agent monitoring, and explains evidence, redaction
  and reuse of the user's existing write authorization.
- CLI help, README and site examples now use exact runs and explain per-request
  log timeouts. Contributor guidance removes obsolete OpenObserve write rules.

## [0.6.2] - 2026-08-12

### Added

- **Broader skill install agent matrix.** `skill install` now treats Cursor,
  the shared Agents tree, Gemini CLI, GitHub Copilot, OpenCode, Continue,
  Windsurf, Kilo Code, and Roo Code as first-class targets alongside Claude
  Code, Codex, Grok Build, and Pi (13 agents total). Auto-detection probes
  each product's home and project markers; `--agent` accepts the full id
  list. Installation guides, generated CLI docs, and help text stay in sync.

## [0.6.1] - 2026-08-11

### Added

- **Pi skill install target.** `skill install` now deploys the companion Skill
  for Pi (`--agent pi`) to `~/.pi/agent/skills/<name>` globally and
  `./.pi/skills/<name>` with `--project`. Auto-detection probes `~/.pi` /
  `./.pi` alongside Claude Code, Codex, and Grok Build. Installation guides,
  generated CLI docs, and agent help text list the new target.

## [0.6.0] - 2026-08-11

### Added

- **Grok Build skill install target.** `skill install` now deploys the companion
  Skill for Grok Build (`--agent grok`) to `~/.grok/skills/<name>` globally and
  `./.grok/skills/<name>` with `--project`. Auto-detection probes `~/.grok` /
  `./.grok` alongside Claude Code and Codex. Installation guides, generated CLI
  docs, and agent help text list the new target.

## [0.5.0] - 2026-07-16

### Added

- Windows is now exercised on a native CI runner, including the Go test suite,
  PowerShell completion generation, npm platform mapping and the npm launcher.
- Windows credential-file fallback is encrypted with per-user DPAPI. Existing
  plaintext fallback files remain readable and migrate on the next write.

### Changed

- Installation documentation now includes native PowerShell setup, checksum,
  `PATH`, environment-variable and persistent completion examples.
- README and the docs-site footer now list all five sibling CLIs, including
  the new [jira-cli](https://github.com/AngelMsger/jira-cli).
- The npm package README follows the family-canonical rich form: quick-start
  commands, checksum and companion-Skill notes, and an installation-guide link.

### Fixed

- The npm installation banner now suggests Jenkins `job` and `build` commands
  instead of copied OpenObserve `stream` and `search` commands.

## [0.4.0] - 2026-07-14

### Added

- Credential-resolution failures now include an optional machine-readable
  `recovery` action for Agent hosts. When the user's home or OS keychain is not
  visible, the CLI requests one retry in host scope; `doctor` also reports a
  per-check `status` and `recovery_scope`.

### Fixed

- Keychain access failures are no longer collapsed into `AUTH_NO_TOKEN` and no
  longer steer sandboxed agents toward re-running `config init`. Default
  permission/not-found guidance now points to Jenkins jobs, builds and queue
  commands instead of copied OpenObserve organization/stream commands.
- Local cross-build artifacts under `dist/` are now ignored and removed by
  `make clean`, keeping release preparation from dirtying the worktree.

## [0.3.0] - 2026-06-29

### Added

- **The CLI now flags which context your commands will hit when several are
  configured.** A config can hold multiple named contexts, but an agent shelling
  out usually has no idea more than one exists — when none is selected
  explicitly it silently uses the saved `current_context` and can inspect the
  wrong Jenkins instance. Now, gated on `>1` context (single-context setups see
  nothing): `--help` ends with the active context, the full list, and how it was
  selected; and a real command run emits a structured `_notice` on stderr when
  the active context was chosen implicitly, so the ambiguity is visible before
  results are trusted. The notice self-silences once a context is selected
  explicitly (`--use-context` or `JENKINS_CONTEXT`); opt out entirely with
  `JENKINS_CLI_NO_CONTEXT_HINT=1`.

## [0.2.1] - 2026-06-28

### Fixed

- **An unknown subcommand of a command group no longer looks like success.** A
  typo such as `config use-contexts` (for `config use-context`) printed the group
  help to stdout and exited `0`, so an agent or script read it as a successful
  no-op. Cobra flags unknown commands only at the root; a nested non-runnable
  group instead falls through to help-and-exit-0. Every command group (`config`,
  `auth`, `job`, `build`, `queue`, `skill`) now returns a structured
  `UNKNOWN_COMMAND` usage error on stderr with exit code 2 and a "Did you mean"
  suggestion; a bare group invocation still prints help.

## [0.2.0] - 2026-06-25

### Added

- **The API client is now an importable Go library.** The HTTP client that
  powers the CLI moved out of `internal/` into `pkg/` (`pkg/apiclient`, `pkg/transport`, `pkg/errors` and `pkg/timeutil`), so external
  Go projects — e.g. a GUI — can import and reuse it: the `Client` interface, the
  `Build` factory, the normalized models and the structured `*errors.CLIError`
  values. See the "Use as a Go library" section in the README. No CLI behavior
  change — a package-path move plus documentation.

## [0.1.4] - 2026-06-25

### Fixed

- **The companion Skill drifted out of sync with the CLI.** The agent-facing
  Skill (`skills/jenkins/`) — read by coding agents instead of `--help` — did not
  document the `{"_notice":{"update":{…}}}` stderr notice (only the `skill` one),
  and its `## Commands` cheat-sheet omitted `queue get` / `queue cancel`,
  `build log --start`, `config contexts` / `use-context`, and the `skill` command
  group. All are now documented, and an AGENTS.md rule requires the Skill to be
  updated in lockstep with the CLI. (Skill content only — no behavior change.)

## [0.1.3] - 2026-06-24

### Fixed

- **The "update available" notice was suppressed on failed commands.** It was
  emitted from a `PersistentPostRunE`, which cobra runs only after a command
  succeeds — so a command that errored never surfaced the notice, even when a
  newer release existed. It now fires from `Execute` after the command runs, on
  success and failure alike. The stderr-only delivery, the skip list, and the
  `JENKINS_CLI_NO_UPDATE_NOTIFIER` opt-out are unchanged.

## [0.1.2] - 2026-06-24

### Added

- **Companion-Skill discovery for agents.** Agents sometimes shell out to this
  CLI without loading the `jenkins` Skill, bypassing the usage recipes and
  safety guidance it maintains. The root `--help` now carries an `AGENT NOTE`
  pointing at the Skill; `jenkins-cli skill status` reports whether the Skill is
  loaded (via the `JENKINS_CLI_SKILL` handshake) and installed; and any real
  command run non-interactively without that handshake prints a one-line
  `{"_notice":{"skill":…}}` hint to **stderr** (stdout stays clean). The hint is
  silent for humans (TTY), self-silences once the Skill sets `JENKINS_CLI_SKILL=1`,
  and can be turned off with `JENKINS_CLI_NO_SKILL_HINT=1`.

## [0.1.1] - 2026-06-17

### Fixed

- **npm package was uninstallable.** The launcher shim `build/npm/bin/jenkins-cli.js`
  — which `package.json`'s `bin` points at and which execs the downloaded
  platform binary — was missing from the package, so `npm i -g
  @angelmsger/jenkins-cli` produced a dead command (e.g. a failing Volta shim).
  The launcher is now included.

## [0.1.0] - 2026-06-17

Initial release — an agent-facing CLI for a developer's Jenkins debugging
workflow.

### Added

- **Job discovery.** `job list` (the high-signal map, `?tree=`-shaped) lists
  jobs, folders and multibranch projects with their type and normalized status;
  `--folder` lists inside a container and `--depth` recurses. `job get` returns
  one job's parameters, health, last-build pointers, and branch / PR child jobs.
- **Build inspection.** `build list` (history), `build get` (result, timing,
  node, trigger cause, parameters), `build log` (raw console text; `--follow`
  streams a running build via the progressive log until it finishes), `build
  stages` (Pipeline per-stage status — which stage failed), `build tests`
  (`--failed-only` for the failing cases), `build changes` (SCM commits) and
  `build artifacts`. A build reference is a number or a permalink keyword
  (`last`, `lastSuccessful`, `lastFailed`, `lastCompleted`, `lastStable`).
- **Builds: trigger & stop (writes).** `job build` triggers a build (with
  `--param KEY=VALUE`), `build stop` aborts a running one, and `queue cancel`
  drops a queued one. Each supports `--dry-run` (a credentials-free request
  preview), routes through the read-only wrapper (`READONLY_BLOCKED` unless
  `--allow-writes`), and attaches a CSRF crumb automatically.
- **Queue.** `queue list` and `queue get` show builds waiting to run and why.
- **The CLI owns Jenkins' footguns.** Human job paths (`folder/job/PR-12`) map to
  Jenkins' `/job/.../job/...` URLs; the `color` field becomes a stable `status`;
  epoch-millisecond timestamps return as both an ISO instant and a relative
  phrase; freestyle vs Pipeline changeset shapes are handled transparently.
- **Auth.** Jenkins username + API token (recommended) or password, encoded as
  HTTP Basic, stored in the OS keychain with a `0600` file fallback, plus
  `JENKINS_*` environment passthrough for headless / agent use. `auth status`
  reports the authenticated user via Jenkins `/me`.
- **Setup & diagnostics.** `config init` (interactive TUI with `--pretty`, plain
  pipe-friendly wizard otherwise), `config show` / `contexts` / `use-context`,
  multiple kubectl-style named contexts, `auth login` / `status` / `logout`, and
  `doctor`.
- **Agent-friendly output.** JSON by default, a `{items, has_more}` list
  envelope, `--format json|table|ndjson`, `--fields` projection, and structured
  errors (`category` / `code` / `hint` / `next_steps`) mapped to stable exit
  codes (0–11). Common LLM argv slips (`--jobName`, `--limit100`) are corrected
  before parsing and echoed as a `_notice` on stderr.
- **Companion Skill.** A `jenkins` Skill embedded in the binary and deployed with
  `skill install`, with `references/` covering getting-started, diagnosing a
  failed build, pipelines & tests, and errors / exit codes.
- **Distribution.** npm (`@angelmsger/jenkins-cli`), `go install`, prebuilt
  release binaries and `make install`. A generated CLI reference (`docs/cli/`)
  and a GitHub Pages landing page.

[Unreleased]: https://github.com/AngelMsger/jenkins-cli/compare/v0.15.3...HEAD
[0.15.3]: https://github.com/AngelMsger/jenkins-cli/compare/v0.15.2...v0.15.3
[0.15.2]: https://github.com/AngelMsger/jenkins-cli/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/AngelMsger/jenkins-cli/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/AngelMsger/jenkins-cli/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/AngelMsger/jenkins-cli/compare/v0.1.4...v0.2.0
[0.1.4]: https://github.com/AngelMsger/jenkins-cli/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/AngelMsger/jenkins-cli/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/AngelMsger/jenkins-cli/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/AngelMsger/jenkins-cli/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/AngelMsger/jenkins-cli/releases/tag/v0.1.0
