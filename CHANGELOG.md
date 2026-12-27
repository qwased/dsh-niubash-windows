# Changelog

## 0.5.0

- DeepSeek Harness 0.4.0 support: `engines.dsh` is now `^0.4.0-rc.1`, and the
  optional peer ranges move to `@deepseek-ai/cordis ~4.3.0`,
  `@deepseek-ai/schemastery ~3.21.0`, and `@deepseek-ai/dsh-tools` /
  `dsh-shell` / `dsh-sandbox` `^0.4.0-rc.1`.
- Follow the 0.4 job-registry contract: a foreground call registers its job with
  `attached: true`, so it stays out of `job_list` until it settles or is
  promoted; a timeout or abort that leaves the command running calls `detach()`
  before the promoted result is returned, matching the first-party pwsh tool.
- Job registrations now pass the call `description` as the job description when
  the registry exposes it as the UI heading.
- No command execution, sandbox classification, result-schema or skill semantics
  change.

## 0.4.1

- Document Git Bash's `cmd //c` trap in the system-prompt section and bundled skill: `//c` reaches cmd.exe verbatim, so cmd opens an interactive session, prints its banner and exits 0 without running the command. Use `cmd /c` instead (niubash#993 §2).

## 0.4.0

- DeepSeek Harness 0.3.0 support: `engines.dsh` is now `^0.3.0-rc.1` (the old
  `<0.3.0-0` upper bound made DSH skip the bundle at startup), `engines.node`
  follows DSH's `^24.22.3 || >=26.13.1`, and the optional peer ranges move to
  `@deepseek-ai/cordis ~4.2.0`, `@deepseek-ai/schemastery ~3.20.0`, and
  `@deepseek-ai/dsh-tools` / `dsh-shell` / `dsh-sandbox` `^0.3.0-rc.1`.
- Follow the 0.3 system-prompt API: resolve the placement with
  `ctx.systemPrompt.getSectionOrder('TOOL_PWSH') + 5` instead of hard-coding
  1015, and give `tool:niubash` a retirement notice for sessions that already
  admitted it.
- Adapt to the 0.3 `dsh-sandbox` escalation contract: asking for the effective
  mode or a narrower one is a no-op that runs under the current mode and never
  asks for approval (0.2.x threw `SANDBOX_ESCALATION_INVALID_ARGUMENT`). The
  tool delegates to `approveEscalation`; the real-sandbox integration test T6
  now asserts the no-op and that no approval is requested.
- Raise the documented Niubash baseline to 1.5.7 (rubash `e0903aa4343c`,
  WinuxCmd 1.2.8), verified against the v1.5.7 source tag. The 1.5.5-1.5.7
  releases are interactive crash/editor fixes, an engine correctness wave and
  startup-performance work; the agent-facing safety change is 1.5.7's
  empty-operand fix — before it, `rm -rf ""` could empty the working directory
  and `cp`/`chmod`/`mkfifo` shared the funnel (niubash#1243, rubash#4551).
  Niubash 1.5.7 is therefore the minimum, not just the tested version.
- Refresh `skill/references/paths.md` to the Niubash 1.5.7 skill bundle and
  update the `ATTRIBUTION.md` hashes, snapshot date, and tag provenance.
- No plugin-side command execution, sandbox classification, result-schema or
  job semantics change: the escalation difference is owned by the 0.3 host
  helper and the integration test now matches it; the other edits are version
  declarations, the section placement, docs and the bundled skill.

## 0.3.3

- Remove the `mkdir -p` drive-absolute prohibition from the tool description:
  Niubash 1.5.4 / WinuxCmd 1.2.4 includes the fix from WinuxCmd #1875
  (#1870). The six `/x` / `X:/` drive shapes through niu, and the native
  `mkdir.exe` D1/D2 repros (`X:/` and `X:\`), create targets correctly with no
  `<letter>`+U+F03A CWD entry, including a nonexistent `Z:/...` (rc 1, no
  artifact) and `mkdir -p /d` (no-op).
- Document the `/tmp` boundary: it is a shell path dialect, not an OS-wide
  alias. Native Python/Node code, config strings and DSH read/grep/glob/edit
  resolve `/tmp/...` to `<current drive>:\tmp`; `cygpath -w /tmp/...` or
  `$TEMP` yields a native path. Under `workspace-write`, `$TMP`/`$TEMP` are a
  private `dsh-*` directory for the session. This removes the observed
  wasted-step failure mode where a temp file created in the shell could not be
  found by a file tool or native program.
- Raise the documented Niubash baseline to 1.5.4 (rubash `fc036484868d`,
  WinuxCmd 1.2.4); older 1.5.0/1.5.1 pins still carry the old `mkdir -p`
  defect.
- No command execution, sandbox classification, escalation, result-schema or
  job semantics change: prompt text, skill/docs, package version and test
  assertions are the only edits.

## 0.3.2

- Document the WinuxCmd 1.2.2 `mkdir -p` defect that leaves a stray
  `<drive-letter>`+U+F03A directory in the CWD for drive-letter absolute operands
  (`/c/...`, `C:/...`): it hits every drive regardless of where the CWD lives, and
  even a nonexistent drive (`Z:/x`) leaves the artifact behind after the ENOENT.
  The target directory itself is still created, so the stray directory is the only
  symptom. The tool description now forbids that operand shape and names
  `install -d` as the replacement; the bundled skill carries the full reproduction,
  the worse same-drive native-argv variant, three verified workarounds and the
  code-point cleanup.
- Evidence: verified on Niubash 1.5.1 / WinuxCmd 1.2.2 across `C:`, `D:` and `E:`.
  Upstream reports: unixwin/WinuxCmd#1870, unixwin/niubash#1101.
- No command execution, sandbox classification, escalation, result-schema or job
  semantics change: `lib/prompt.js` text, the bundled skill and this changelog are
  the only edits; `lib/tool.js`, `lib/sandbox.js`, `lib/render.js`, the engines and
  peer ranges are untouched.

## 0.3.1

- Streamline the tool description and shell-choice prompt: keep ordinary calling
  contracts at the point of use and move deep path/toolbelt details into the skill.
- Align the sandbox wording with first-party bash/pwsh; remove the inaccurate
  workspace-only and unconditional-approval promises without changing tool routing.
- Expand the bundled skill with sandbox/ACL troubleshooting, escalation error
  handling, PTC approval and nested-policy boundaries, and reliable evidence rules.
- Correct the installation/live-test guide for PTC assertions, restricted-session
  diagnostics, positive-control process checks, per-session artifacts, and real
  multi-plugin compatibility checks.
- No command execution, sandbox classification, escalation, result-schema, or job
  semantics change. `lib/prompt.js` text, the bundled skill, tests and docs are
  the only edits; `lib/tool.js`, `lib/sandbox.js`, `lib/render.js`, the engines
  and peer ranges are untouched.

## 0.3.0

> Prepared alongside 0.3.1 but never published on its own: the entries below
> first ship in 0.3.1.

- Sandbox: commands run confined through `ctx.sandbox.confine()` under
  `read-only` / `workspace-write` instead of refusing to run; runner failures
  map to `SANDBOX_UNAVAILABLE`, and denials render the standard sandbox marker.
- Escalation: one-shot `sandbox_permissions` + `justification` retry with user
  approval, exposed only when a sandbox backend is composed.
- Results carry `sandbox: { mode, denied, enforcement }`; background runner
  failures keep their detail in the job record.
- Docs, README, DETAIL and the bundled skill describe the confined behavior
  instead of the old refusal.
- Registration: the `niu.exe`-missing stub now registers in a minimal
  composition too (no `jobs`, no sandbox services); a host `dsh-sandbox`
  without a required export degrades to fail-closed calls instead of removing
  the tool; approval/confine failures are logged with mode, code, and call id.
- Background jobs: a sandbox note failure no longer turns a completed command
  into a failed job, and the killed detail no longer duplicates the kill
  reason.
- Optional peers `@deepseek-ai/dsh-sandbox` (`^0.2.2-rc.5`) and
  `@deepseek-ai/cordis` (`~4.1.0`) are declared; the older `dsh-shell` /
  `dsh-tools` ranges are unchanged because they rely on the host's
  prerelease-aware resolution.

## 0.2.1

Documentation only, no runtime change. Re-verified against Niubash 1.5.1
(rubash `649b3be39b76`, WinuxCmd 1.2.2) on DSH 0.2.2-rc.5.

- The rubash#3511 apostrophe/argv defect is recorded as fixed upstream and no
  longer reproducing: `echo "it's $(echo ok)" | cat` is byte-exact on the 1.5.1
  pin (verified 2026-11-23), so the variable-first workaround is scoped to
  engines older than 1.5.1 instead of being presented as current.
- The `command -v sed` bare-name symptom is now conditional on older WinuxCmd
  builds (1.5.1 prints the full path), and the requirement table names the tested
  engine baseline.
- The bundled skill records the PTC call contract measured on this host:
  required `description`, `workdir` validation before spawn, rejections instead
  of result codes, the absence of marker lines in the structured streams,
  `promoted.output` as a consuming read, and `timeoutMs` layering against the
  `run_code` budget.
- Truncation wording made exact: the retained tail can exceed `maxOutputBytes` by
  one read chunk, and a spill that reaches `maxSpillBytes` is not flagged.

## 0.2.0

- Bundled troubleshooting skill, installed with the package: `skill/SKILL.md`
  plus verbatim upstream `skill/references/` snapshots (SHA256-verified against
  pi-niubash-windows). Registered on `ctx.skills` as provider
  `dsh-niubash-windows` (`source: bundled`, rank 600) through optional
  injection, so it works with or without the job runtime and even when niu.exe
  is missing; user/project filesystem skills still override it.
- Skill content adapted to DSH: the Pi codemode payload section is replaced by
  the DSH result contract (separate stdout/stderr, exit-code markers, timeout
  promotion, spill paths) and PTC `run_code` bridge rules (lossless-JSON
  arguments and return values, job tracking). Adds the sed shell-emulation
  check and a live-verified note that the rubash#3511 apostrophe defect does
  not reproduce on pin `29bbf52481c3`.
- New row config `registerSkill` (default `true`); `skill` added to the package
  `files` list. Unit tests cover frontmatter parsing, candidate/definition
  shape, and persistent-failure semantics.

## 0.1.1

- Fix misleading diagnostics (tester anomaly A1): a nonexistent or non-directory
  `workdir` is now refused before spawn with `working directory does not exist:
  <path>` (invalid-args at the tool layer, synchronous guard in the process
  layer) instead of being misreported as a missing niu.exe — spawn ENOENT looks
  identical for a bad cwd and a bad executable.

## 0.1.0

Initial release, ported from pi-niubash-windows 0.1.0 onto DeepSeek Harness.

- `niubash` tool over a self-contained `niu -c` process layer (the ctx.shell
  seam keeps its single pwsh executor; the two shells coexist).
- Prompt section (order 1015) making niubash the default shell, pwsh reserved
  for PowerShell-specific work; unavailable variant when niu.exe is missing.
- pwsh marker parity: `[stderr]`, truncation + spill paths, timeout/stopped/
  exit markers; non-zero exits are results.
- Job integration: `run_in_background`, foreground-as-job, timeout promotion,
  live output pull sources, external kill reasons.
- Managed `DSH_*` environment via ctx.shellEnv; NO_COLOR/PAGER/GIT_PAGER.
- Sandbox honesty: refuses confining session policies instead of bypassing
  the file sandbox.
- niu.exe resolution: config niuPath → DSH_NIUBASH_PATH → PI_NIUBASH_PATH →
  PATH → standard install directories, with annotated failure reporting.
- Unit tests (resolution/capture/render/helpers) and a real-niu smoke test.
