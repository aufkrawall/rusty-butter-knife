# Known and Accepted Debt

Last verified: 2026-12-15

Primary sources:
- `AGENTS.md`
- `.github/workflows/windows-ci-release.yml`
- `build.py`
- current Rust source under `src/`

## Purpose

Debt that has been deliberately accepted, with the reasoning, so later
audits do not re-derive it and later agents do not "fix" it without weighing
the same trade-off. Items here are *recorded*, not endorsed. Anything that
becomes cheap or safe to fix should be fixed and removed from this page.

## No sanitizers/fuzzing; partial destructive-path coverage

As of 2026-12-15 the Rust crate has 89 tests (`cargo test --all-targets`) and a
Windows GitHub Actions gate that runs build, clippy `-D warnings`, all tests and
safe CLI smokes on pushes/pull requests. Existing source is not guaranteed
whole-tree rustfmt-clean; the project intentionally avoids unrelated formatter
churn. Tests include real Windows integration coverage for bounded subprocess
capture, junction no-follow behavior and named abort-event signaling plus
pure-decision cores for service masks, TI wait state, CLI parsing, reporting
and mutation-target safety.

Still missing: sanitizers/fuzzing and execute-mode regression on real
destructive targets. By policy, execute-mode regression must run only on a
sacrificial VM. Matching/report logic is well covered, but truly destructive
Win32 call sites are still exercised only indirectly or via dry-run. A future
improvement would be a disposable VM harness with synthetic NVIDIA-like
fixtures and snapshot rollback.

## `_nvtopps.dll` classified as Telemetry without notebook evidence

`_nvtopps.dll` is in the default-on `Telemetry` component. Its registry key
`NVDisplay.ContainerLocalSystem\Parameters\LocalSystem\NvTopps` carries
values such as `WM2_VERSION`, `BB2_VERSION`, `MAX_PPW_VERSION` and
`TURBO_MODE_VERSION` (observed on a desktop, 2026-12-15), which *suggests*
notebook power-policy duties (WhisperMode / BatteryBoost / Max-Q) next to
the diagnostics database (`nvtopps.db3`). Unverified inference from names
only. Before changing defaults, confirm on a notebook whether removing it
degrades those features; if so, move it out of `Telemetry` (e.g. into an
opt-in component). Context: a 2026-12 community report also listed it as
telemetry; that report's `_NvMsgBusBroadcast.dll` note led to keeping that
plugin (see `log/recent.md`).

## Scheduled-task CSV fallback heuristic

The fast path enumerates Task Scheduler through COM. If COM enumeration fails,
the `schtasks /Query /FO CSV` fallback picks the first CSV field starting with
`\` because column order varies between Windows versions. A UNC-style hostname
in an unexpected field could theoretically confuse that fallback. Not observed
on tested systems, and the COM path normally avoids it entirely.

## `--list-components` shows defaults before component overrides

`--list-components` exits before `--component=` arguments are applied. This is
kept as documented historical behavior. Changing it would be straightforward
but would alter an existing CLI contract for little practical benefit.

## DriverStore package-interior payload deletion

Opt-in components (NGX/HDAudio/CaptureSDK/NvWMI/AnselCamera) intentionally match
payload files inside DriverStore packages. Deleting those files corrupts the
package copy while leaving active installed copies untouched. README discloses
this. Whole package roots remain protected and recursive DriverStore deletion is
allow-listed.

AnselCamera was default-on until it was shown to break the display driver, and is
now opt-in behind `--include-ansel`. Measured on r616_69 / 616.92: `nvldumdx.dll`
reads the DRS settings `0x1035DB89` ("Freestyle Filters Allow", global) and
`0x1085DA8A` ("Freestyle Filters App Allow", per application) straight out of
`nvdrsdb.bin`. When both are set it loads
`<driverstore package>\NvCamera\NvCamera64.dll`; if that load fails it returns
`E_FAIL`, and the adapter is then limited to D3D feature level 10_1 for that
process. `D3D11CreateDevice` with `D3D_FEATURE_LEVEL_11_0` (and any D3D12 device)
returns `DXGI_ERROR_UNSUPPORTED` as a result. Roughly 35 shipped game profiles
carry `0x1085DA8A = 1` (The Witcher 3, Conan Exiles, Mass Effect Andromeda,
Mirror's Edge Catalyst, Watch Dogs 2, Hellblade, The Witness, ...), so deleting
the component silently breaks those titles. Note that the NVIDIA profile flag
stays set even after the payload is gone, so the breakage survives driver
reinstalls until the payload is restored.

## External ownership utilities

`takeown.exe`/`icacls.exe` are still used for ownership changes. The locale
Yes-letter winner is memoized process-wide, but native security APIs would
remove the external-process timeout surface entirely. Deferred because adding
AdjustTokenPrivileges/SeTakeOwnership code expands the unsafe boundary for
marginal benefit under the normal SYSTEM/TI execution context.

## Worker task still requests the TrustedInstaller principal

`ffi_tasksched.rs` registers the worker task for `NT SERVICE\TrustedInstaller`
(S4U); Task Scheduler does not grant that and runs it as SYSTEM, which every
observed run log confirms and which suffices. Requesting SYSTEM explicitly
(S-1-5-18, service-account logon) would replace reliance on that fallback with
documented behavior, but it changes the privileged launch path and can only be
verified in execute mode, i.e. on a sacrificial VM. Deferred until then; the
log wording was made honest instead (SYSTEM = INFO, other identity = WARN).

## No `rebootRequired` field in the status file

The run report JSON already carries `candidatePathsPendingRebootDelete`. The
`--status-file` JSON is written by the parent, which only sees the worker's
exit code, so a reboot flag there would need a new child→parent channel or an
exit-code contract change. Not worth it for now.

## Resolved findings — do not re-raise without new evidence

- 2026-10-22: a single locked entry no longer aborts a directory delete (the
  Installer2 case queued 165 entries for reboot); deletion is best-effort per
  entry and only leftovers are queued.
- 2026-10-22: the closing reboot warning fires only when this run queued
  reboot deletions; loaded modules of deselected components are no longer
  announced as pending reboot deletions.

- v2.0.1: process termination no longer trusts generic basename substring
  matches. Only explicit known process names reach the mutation path, and the
  live full image is verified through the same handle used for termination.
- v2.0.1: service/task mutation requires a strong NVIDIA anchor in addition to
  semantic matching, blocking arbitrary `Nv...` + generic `update/share/...`
  combinations.
- v2.0.1: the unelevated launcher no longer abandons its wait and returns exit
  3 while the elevated destructive child continues. Ctrl+C is relayed through
  a named manual-reset Windows event and the launcher remains attached until
  child exit; the relay does not write privileged filesystem paths.
- v2.0.1: `--ti-wait-seconds` uses full-string integer parsing; values such as
  `abc1` or `600junk` are rejected instead of prefix-parsed.
- v2.0.1: `--status-file` is preserved through UAC/TI success paths.
- v2.0.1: `build.py` always passes the explicit requested Rust target, so an
  x86_64 build on an ARM64 Windows host actually cross-compiles rather than
  relying on PE verification to reject a wrong-host artifact.
- `is_trusted_installer()` exactly matches `NT SERVICE\TrustedInstaller` or its
  well-known service SID; substring identity matching is gone.
- Service handles use least-privilege operation-specific access masks with
  exact-mask tests.
- COM VARIANT BSTR ownership is RAII-managed by `VariantGuard` +
  `VariantClear`.
- Console output normalizes bare LF to CRLF without doubling existing CRLF.
- Subprocess capture is bounded and does not block on descendant-inherited
  stdout handles.
- Recursive filesystem operations do not traverse reparse points, including a
  reparse point used as the traversal root.
- Execute mode rejects malformed/unknown CLI arguments before any mutation.
- Build artifacts are PE-machine verified and compiler paths are remapped.
