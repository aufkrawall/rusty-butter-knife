## 2026-12-15 — Release v2.3.1

Bumped package version to 2.3.1 (`Cargo.toml`, `Cargo.lock`, `src/app.rs`)
and promoted `## Unreleased` to `## v2.3.1 - 2026-12-15` in `CHANGELOG.md`.
Sole content change: the Telemetry component no longer deletes
`_NvMsgBusBroadcast.dll`, the NVIDIA Display Container's local message-bus
plugin rather than a confirmed telemetry module; `_DisplayDriverRAS.dll`,
`_nvtopps.dll` and `_NvGSTPlugin.dll` are still removed.

Release published as tag `v2.3.1` by run 49493680041: gate green on `f8bac7d`,
then the empty `[release]` head `c2310f6` (identical tree) ran the release job
and uploaded the PE-verified x86_64 executable; the downloaded asset reports
"Rusty Butter Knife version 2.3.1" (asset sha256 differs from the local build
only because CI compiles with stable while this host uses nightly). The
generated notes carried just the compare link, so the release body was
replaced with the v2.3.1 `CHANGELOG.md` section plus that link.

## 2026-12-15 — Keep `_NvMsgBusBroadcast.dll`; triage of community logging report

A community comment (aimed at NVCleanstall/RBK) proposed NVIDIA log-level
edits (`.conf`/`.json`/`.nvi`/`arguments.txt` `-l`/INF `LogLevel` → 0),
`DisableLoad` registry values for container plugins, INF edits with
re-signing, removing the NVIDIA App AI/MCP server, and telemetry endpoints.
Triage outcome:

- Acted: `_NvMsgBusBroadcast.dll` was removed from the `Telemetry` globs
  (`components.rs`) and from `module_is_telemetry_or_updater`
  (`matching.rs`). It had been there since the initial commit without
  rationale; it is container message-bus IPC, not confirmed telemetry, so
  fail-closed targeting keeps it. Regression test
  `message_bus_plugins_never_match_any_component` (all components on) fails
  without the change.
- Already covered: `_DisplayDriverRAS`/`_nvtopps`/`_NvGSTPlugin` deletion;
  post-install `.nvi` live in `Installer2` (deleted by `Installer2Cache`).
- Declined: `LogLevel`/`-l 0` is outside NVIDIA's documented 1–6 range
  (undefined semantics) and would rewrite signed DriverStore files;
  `DisableLoad` would introduce the first registry writes for little gain
  over deletion; INF edits/re-signing and installer switches are repackager
  scope; endpoint blocking is firewall scope.
- Open: `_nvtopps.dll` may serve notebook power policy (see `known-debt.md`);
  MCP server paths unverified (no NVIDIA App on the dev box).
- Dev-box note: VS 2026 default MSVC toolset 14.52 lacked `link.exe`; the gate
  ran in a Developer PowerShell pinned with `-vcvars_ver=14.44`.

## 2026-10-22 — Release v2.3.0

Bumped package version to 2.3.0 (`Cargo.toml`, `Cargo.lock`, `src/app.rs`)
and promoted `## Unreleased` to `## v2.3.0 - 2026-10-22` in `CHANGELOG.md`.
Includes best-effort tree deletion (`remove_tree_best_effort`), Restart Manager
lock-holder diagnostics, earlier-run pending-reboot detection, human-friendly
console narrative formatting and stage summaries, and related reporting fixes.

## 2026-10-22 — llm-prompt-templates default integration

Integrated the default bundle of `aufkrawall/llm-prompt-templates` (commit
`338ae94`) per its `INSTALL.md` merge-and-adapt contract:

- Created `CHANGELOG.md` (Unreleased entries for the post-v2.2.0 work),
  `llm-wiki/changelog-guidelines.md` (+ project section: `[release]` flow uses
  `--generate-notes`, no changelog extraction in CI),
  `llm-wiki/secret-leak-prevention.md` (+ gitleaks/trufflehog commands and the
  project's sensitive artifacts), tracked `llm-wiki/debug-tools-security-audit.md`
  (+ RBK privileged-boundary anchors), `tools/discover-debug-tools.ps1`
  (verbatim, parse-checked, not run) and `tool-paths.example.env`.
- Merged baseline rules into `AGENTS.md` (secret-leak gate, changelog, commit
  discipline, verify-the-change, diagnostics economy, test-app lifecycle,
  debug-tool discovery precedence) without dropping project rules; the
  project rule "always commit" wins over the template's "commit only when
  required".
- The previous untracked machine dump (absolute tool paths plus another
  project's anchors) was kept locally as gitignored
  `llm-wiki/debug-tools-security-audit.local.md`; `.gitignore` now covers
  `*.local.md`, `tool-paths.env` and discovery output.
- Not installed (opt-in only): general audit template, security-audit
  bundle/installers; no CI changes.

## 2026-10-22 — Human-friendly console and log reporting

After a clean test run (0 WARN lines), the remaining feedback was about
readability. The console is now a short narrative: `== heading ==` sections
(header, services/processes/tasks, search, removal, Result), `HH:MM:SS`
prefixes, `WARNING:`/`ERROR:` markers and sentence-style action lines
(`Deleted [Telemetry]: path`, `Would delete ...`, `In use - will be deleted at
the next restart ...`). A closing Result section states what happened and
whether a restart is needed. New file-only `DETAIL` level keeps the run
header, search roots, PIDs, full module paths and per-entry reboot queueing
in the log without cluttering the console; the TI parent streams worker lines
through the same renderer and skips untimestamped blocks. Messages are forced
single-line. The `Log file:` line prints once per run (children log it as
DETAIL); post-delete container re-inspection runs only after attempted
deletions. The services summary now names the preserved container.
Contract kept: `run header ====` and `Candidate count: N` markers, JSON
report/status fields, exit codes. Verified with 88 tests and a non-admin
dry run; execute mode not exercised (VM-only).

## 2026-10-22 — Agent tasks end with a fresh dist binary

User request: after an agent finishes, `dist/` must always hold a new binary.
`AGENTS.md` now makes `python build.py --arch x86_64` the last step of every
task (after gate + commit), so `dist/x86_64/RustyButterKnife.exe` matches
`HEAD`; a failed build must be reported, not hidden.

## 2026-10-22 — Log-driven fixes: best-effort deletion, lock diagnostics, honest reporting

Reviewed four real v2.2.0 execute-run logs (2026-09-23 … 2026-10-22, drivers
`da865…` → `feedb…` → `20f49…`). No unsafe behavior; reboot-queued deletions
did complete (the post-reboot run found 0 candidates). Fixed what the logs
showed:

- `remove_tree_counted` aborted on the first error, so one in-use file in
  `Installer2` (2026-10-06, right after a driver install) kept every sibling
  and queued 165 entries for reboot. Now `remove_tree_best_effort` continues
  per entry; only leftovers are queued. Covered by a held-handle test and a
  junction no-follow test.
- Leftovers are explained via Restart Manager (new `ffi_filelocks.rs`,
  read-only, budgeted) and container-loaded modules (`lockinfo.rs`). Expected
  container locks (loaded `_nvtopps.dll` etc., newer drivers also load
  `NvTelemetry64.dll`; `GameSessionTelemetry\telemetryPlugin.log`) are INFO;
  anything else stays WARN with holder names.
- Closing "Some locked-file deletions may require reboot" fired
  unconditionally (also on a 0-candidate run); replaced by a `Reboot required`
  notice only when MoveFileExW queued something.
- Post-run `Summary:` lacked its newline (next log line was glued on).
- Loaded modules of deselected components (`nvprofileupdaterplugin.dll` with
  UpdateAndProfileUpdater off) were announced as reboot deletions; module
  messages now follow the component selection and actual scheduling.
- Every run logged a WARN that the worker was SYSTEM, not TrustedInstaller.
  That is the designed outcome: now INFO when the token is LocalSystem
  (SID-checked), WARN otherwise. Requesting SYSTEM explicitly is deferred
  (known-debt) because it needs execute-mode VM verification.
- Added per-stage summary lines (services/tasks/locker processes) and a
  read-only `PendingFileRenameOperations(2)` check.

Not changed on purpose: no retries/sleeps on sharing violations, no killing
of NVIDIA containers, no rename of loaded DLLs, no exit-code/status-file
contract change. Verified: build, clippy `-D warnings`, 80 tests, `--version`,
`--help`, non-admin `--dry-run`. Execute mode not exercised (VM-only policy).

## 2026-09-11 — v2.2.0: AnselCamera made opt-in (driver-breaking deletion)

Root-caused a display-driver failure produced by this tool and turned the
responsible component off by default.

Symptom on the affected machine: an identical D3D11 test binary failed with
`DXGI_ERROR_UNSUPPORTED` (0x887A0004) when named `witcher3.exe` and succeeded
under any other name. The real symptom is not "the app cannot start" but a
per-application feature-level cap: the NVIDIA adapter reported a maximum of
D3D feature level 10_1 for that process, so every `D3D11CreateDevice` asking
for FL >= 11_0 (and every D3D12 device) failed, while a call passing
`pFeatureLevels = NULL` silently got a 10_1 device.

Mechanism (measured on driver r616_69 / 616.92):

- `nvldumdx.dll` (the NVIDIA user-mode D3D loader) references exactly 11 DRS
  setting IDs; two of them gate this path: `0x1035DB89` ("Freestyle Filters
  Allow", global) and `0x1085DA8A` ("Freestyle Filters App Allow", per
  application). It parses `nvdrsdb.bin` itself, so NVAPI/Profile-Inspector
  changes to the *application* profile do not affect the decision; only the
  global flag or the base database does.
- When both are set, two callers of that decision function load
  `<driverstore package>\NvCamera\NvCamera64.dll` (built from
  `GetModuleFileNameW(nvldumdx)` + subdir + filename) and return `E_FAIL`
  (0x80004005) if the load fails. `nvwgf2umx.dll` is then never loaded and
  the adapter stays at FL 10_1.
- Proof: flipping the single value byte of `0x1085DA8A` for the `The Witcher 3`
  profile in `nvdrsdb.bin` (offset 0x13A078 on that driver) from 1 to 0 lifted
  the cap to FL 12_1 with no restart; restoring the byte reinstated it.
- Scope: ~35 shipped NVIDIA game profiles carry `0x1085DA8A = 1`. 31 of 55
  probed profile executable names were affected (The Witcher 3, Conan Exiles,
  Mass Effect Andromeda, Mirror's Edge Catalyst, Watch Dogs 2, Hellblade,
  The Witness, Bulletstorm, Dark and Light, ...).

The tool's `AnselCamera` component (default-on until now) deletes exactly that
payload: run logs show `DeletePath [AnselCamera] ...\NvCamera :: Removed
entries=30` about 80 s after each driver install. The NVIDIA profile flag stays
set after the payload is gone, so the breakage survives driver reinstalls and
looks like a driver bug.

Change: `AnselCamera` is now `default_enabled = false, optional = true` and is
enabled with the new `--include-ansel` flag, wired exactly like
`--include-capture-sdk` (parse, defaults, component selection, elevated-child
argument forwarding). README flag table and `known-debt.md` updated; the
DriverStore payload-deletion debt note now records the measured dependency
instead of calling it a latent risk.

Gate before the bump: `cargo build`, `cargo clippy --all-targets -D warnings`
(clean), `cargo test --all-targets` (64 passed), smokes `--list-components`
(`[ ] AnselCamera (optional)`), `--include-ansel --list-components` (`[x]`),
`--help`.

Not verified here: that restoring `NvCamera64.dll` alone lifts the cap. Only
the negative direction is measured (flag set + payload absent -> E_FAIL ->
FL 10_1). The payload has never been present on the test machine long enough
to check the positive direction.
