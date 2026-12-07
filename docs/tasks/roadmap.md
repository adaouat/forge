# forge — build roadmap

Shared foundation for the `github.com/adaouat/*` CLIs (`bifrost`, `heraut`). The rationale,
extraction bar, and in/out scope live in [ADR-0001](../adr/0001-shared-core-module.md).
This file is the living build plan: each task is `[ ]` until done, then `[x]` with a
one-paragraph note recording actual decisions and deviations.

## Principles (recap)

- **Extraction bar:** identical + stable contract + ≥2 real consumers. Forge holds **zero
  domain logic**. When in doubt, leave it in the app.
- **Migration is incremental:** one package per task, behind a `replace` directive, local
  copy deleted only after the shared one is wired and tests are green in both apps.
- **TDD throughout:** failing test first. Every extracted package ships with the tests that
  already cover it in the source app, ported.

## Open decisions (resolve in M0)

- [x] **Module path** — resolved: `github.com/adaouat/forge`. Chosen over `…/core` and
  `…/adaouat-core`. `adaouat` means "tools" in Arabic, so the org *is* the toolbox and the
  apps (`bifrost`, `heraut`) are finished tools; `forge` names this shared library as *where
  the tools are made*. It's a short, idiomatic leaf with no stutter (`adaouat/forge`, not
  `adaouat/adaouat-core`) and no `core`/stdlib shadowing. Consequence: the GitHub repo must be
  `adaouat/forge` (module path == repo URL for `go get`, barring a vanity import). The
  `adaouat-core` / `Core` name references in CLAUDE.md, ADR-0001, and this file were swept to
  `forge` immediately. Still pending (manual, not yet done): the GitHub repo slug and the local
  dir rename — both land with the M0 `go.mod` init task. The `0001-shared-core-module.md`
  filename is kept as-is (ADR slugs stay stable).
- [x] **Dependency baseline** — resolved: adopt the **newer** pin of each skewed dep, verified
  against both apps' `go.mod`. Chosen matrix: `charm.land/lipgloss/v2` **v2.0.2** (bifrost 2.0.2
  > heraut 2.0.1); `charm.land/bubbles/v2` **v2.1.0** (bifrost 2.1.0 > heraut 2.0.0);
  `github.com/spf13/cobra` **v1.10.2** (heraut 1.10.2 > bifrost 1.9.1). Already aligned:
  `charm.land/huh/v2` v2.0.3, `gopkg.in/yaml.v3` v3.0.1. No changelog flagged a regression.
  The `require` lines land in M1+ as packages import them — at M0 with zero imports `gomod_tidy`
  strips unused pins, so they cannot be pre-pinned. **M3 flag:** heraut depends on
  `github.com/charmbracelet/colorprofile` (not `charm.land`), which `ui` needs — confirm a
  `charm.land` path exists before porting, or document the exception to the registry rule.
- [x] **Package naming** — confirmed as proposed: `exec` / `exec/exectest` / `ui` / `exitcode`
  / `config` / `selfupdate`. No package exists until M1+, so a name stays cheap to change until
  its first import; revisit via ADR if one proves wrong once consumers depend on it.

---

## M0 — Module foundation & scaffold (Tier 2)

- [x] Initialize the Go module (`github.com/adaouat/forge`, `go 1.26.3`), `LICENSE.md`,
      `README.md`. **Done:** `go mod init` pinned the go directive to `1.26.3` (matching heraut
      and the installed toolchain). `LICENSE.md` mirrors the apps' MIT (Brice CHATARD, 2026).
      `README.md` is a short stub (title, one-liner, pointers to ADR-0001 and the roadmap)
      rather than literally empty — an empty file is a worse landing page than three lines.
- [x] Mirror `.config/` tooling from the apps: `mise`, `hk/config.pkl`, `cocogitto`,
      `typos`, `yamlfmt`. Align tool versions (hk 1.46, goreleaser n/a — library). **Done:**
      the tree was copied from heraut, then adapted for a library — dropped the `build`/`run`
      mise tasks (no binary, no `cmd/`), removed `goreleaser` (n/a) and `hadolint` (no
      Dockerfile) from the tool set plus the hadolint linter from `hk/config.pkl`, and
      regenerated `mise.lock` via `mise lock`. Hooks wired via `hk install`.
- [x] Port `.claude/rules/{workflow,testing,coding,claude}.md` as the **canonical** set;
      adapt for a library (no `--output` modes, no deploy specifics). The apps' copies
      become downstream-synced from here. **Done:** merged the union of both apps' rules,
      stripped app-specifics (deploy strategies, containers/`testcontainers`, hexagonal
      layer tables, `--output` modes), and followed heraut's testing model (allows
      `t.TempDir`) over bifrost's container-only one since forge needs FS tests for config.
      Added a forge-specific "extraction bar / what belongs in forge" rule and a "public API
      is a contract" section. Wired into `CLAUDE.md` via `@import`. **Relocated** afterward out
      of `.claude/rules/` to `docs/rules/` (renaming `claude.md` → `agent.md`) so `.claude/`
      holds only Claude settings while the conventions live tool-agnostically under `docs/`;
      `CLAUDE.md` imports them from the new path.
- [x] Create `docs/{specs,adr,tasks}` skeleton; copy ADR-0001 and this roadmap in. **Done:**
      `adr/` and `tasks/` already held ADR-0001 and this roadmap; added `docs/specs/` and an
      index `README.md` in each of `docs/`, `adr/`, `specs/`, `tasks/` (mirroring the apps'
      convention, which forge now canonicalizes). The `adr/` index lists ADR-0001 with its
      current status (Accepted). `docs/plans/` is the canonical plans location
      (`plansDirectory` in `.claude/settings.json`, per `workflow.md`); empty for now, so untracked.
- [x] CI workflow (`.github/workflows/ci.yml`): build + `go test ./...` + golangci-lint on
      PR. No release workflow yet — forge is tagged by hand until v0.1.0. **Done:** three jobs
      (lint = golangci-lint + govulncheck, test = `go test ./...` with the apps' 85% coverage
      gate, build = `go build ./...`), adapted from heraut minus the goreleaser/`cmd` steps.
      Actions pinned to commit SHAs reused from heraut. Triggers on push to `main` and PRs; no
      remote exists yet, so it first runs once one is added (code lands in M1).
- [x] Resolve the **dependency baseline** decision above and pin it in `go.mod`. **Done:**
      decision recorded in Open decisions #2 (adopt the newer pins). No `require` added to
      `go.mod` yet — with zero imports, `gomod_tidy` strips unused pins; the baseline applies as
      each dependency is first imported in M1+.

## M1 — `exec` runner + `exectest` (first extraction, lowest risk)

- [x] `exec.Runner` interface (`Run`, `RunEnv`) + concrete `Runner{DryRun, Verbose, Out}`,
      ported from heraut `internal/adapter/exec`. **Done:** collapsed heraut's `port.Runner`
      interface and `exec.Runner` struct into one package. The interface is `exec.Runner`
      (per `testing.md`'s "`MockRunner` implements `exec.Runner`"); the concrete struct was
      renamed `CmdRunner` (interface and struct can't share the name — user picked `CmdRunner`
      over `OSRunner`/`Cmd`), keeping the `New(dryRun, verbose)`, `Run`, `RunEnv`, `DryRun`,
      `Verbose`, `Out` surface unchanged. All nine of heraut's edge-case rows ported (success,
      dry-run, failure, env propagation, env dry-run, verbose log, verbose output-echo,
      stderr-in-error, no-dangling-colon) plus a `var _ exec.Runner` compliance assertion.
      Tests drive the runner with real `sh -c` commands instead of `exectest.FakeBin` so this
      commit stays green and self-contained — `FakeBin` lands in M1.2 (it can't import this
      package's test the other way around). `testify v1.11.1` pinned (the apps' version) as the
      first real dependency.
- [x] `exec/exectest`: `MockRunner` (FIFO queued responses, recorded `Calls`) + `FakeBin`,
      ported from heraut `internal/testutil`. **Done:** ported `MockRunner`, `Call`,
      `NewMockRunner`, `QueueResponse` and `FakeBin` verbatim (only the doc comment changed:
      "port.Runner" → "exec.Runner"), split across `mockrunner.go` / `fakebin.go` like the
      source, with a `var _ exec.Runner = (*MockRunner)(nil)` assertion. Left behind in
      heraut's `testutil`: `constants.go` (domain binary names like `Cog`/`GitCliff`/
      `Communique`) and the `mock_generator`/`mock_platform` doubles — all domain, none clear
      the extraction bar. The deferred `FakeBin` runner coverage from M1.1 is recovered here:
      `TestFakeBin_installsRunnableScriptOnPath` drives a `CmdRunner` against an installed
      fake binary (exectest's external test imports both `exec` and `exectest`).
- [x] Wire into **heraut** behind a `replace` directive: delete `internal/adapter/exec` and
      the runner half of `internal/testutil`, repoint imports. Full suite green. **Done**
      (heraut commit `493b1d5`): added `replace github.com/adaouat/forge => ../forge` (+ a
      `v0.0.0` require placeholder, dropped at M6 when forge is tagged). Key decision:
      `internal/port.Runner` became a **type alias** `= exec.Runner` rather than being deleted
      — this leaves heraut's ~25 hexagonal `port.Runner` call sites untouched *and* makes
      forge's interface genuinely load-bearing for heraut (what M6's contract ADRs assume),
      vs. mere structural compatibility. The 4 cmd entrypoints just repoint the
      `execadapter` import to `forge/exec` (still call `New`). 22 test files moved off
      `testutil` runner doubles: 18 swapped the import to `exec/exectest`, 4 (pipeline
      reporter/release/changelog tests) kept `testutil` for its domain constants/mocks and
      gained a second import. Deleted `internal/adapter/exec/{runner,runner_test}.go` and
      `internal/testutil/{fakebin,mock_runner}.go`; `constants.go` + `mock_{generator,platform}.go`
      stayed (domain, below the bar). Suite green at 839 tests; `golangci-lint` clean.
- [x] **Extend `exec.Runner` with `RunDir` ([ADR-0002](../adr/0002-exec-runner-working-directory.md)).**
      *(Surfaced mid-M1.4, not in the original plan.)* **Done:** bifrost's hook runner sets
      `cmd.Dir` per hook (tested behaviour), which the M1.1 `Run`/`RunEnv` contract couldn't
      express — so bifrost couldn't consume `exec.Runner` and the package would have fallen
      short of ADR-0001's ≥2-consumers bar. Added `RunDir(dir, env, name, args…)` as the
      general method; `Run`/`RunEnv` now delegate with an empty dir, so heraut is untouched.
      `CmdRunner` sets `cmd.Dir` only when non-empty; `exectest.Call` gained a `Dir` field and
      `MockRunner.RunDir` records it. 5 new tests; suite at 19. ADR-0002 committed first
      (`e9a7fd4`).
- [x] Wire into **bifrost**: replace the `var execCommand = exec.Command` seam in
      `internal/hooks` with the `exec.Runner` interface (the hook runner takes a `Runner`).
      Hook unit tests use `exectest.MockRunner`. Full suite green. **Done** (bifrost commit
      `bd36ca8`): `Run`/`RunInteractive`/`RunWithEvents`/`runOne` now take a `forgeexec.Runner`
      (injected, not a global). The atomic `Deployer` holds one (`forgeexec.New(false,false)`,
      so its constructor signature is unchanged); `activate`/`rollback` build one locally.
      `runOne` calls `RunDir` to preserve per-hook `cmd.Dir`, and recovers the exit code via
      `errors.As(runErr, *exec.ExitError)` since forge wraps with `%w`. The 17 hook tests
      dropped the `os/exec` `TestHelperProcess`/`captureExec` subprocess dance for
      `exectest.MockRunner`; `TestRun_CmdDirOverridesWorkingDir` now asserts `Calls[0].Dir`.
      Behaviour preserved; 153 tests green, `golangci-lint` clean (incl. `-tags integration`).
      forge's error embeds captured stderr (which `runOne` already streams to `out`), so the
      `allow_fail` warning initially echoed stderr twice; fixed in bifrost `29f8dfd` by
      reporting `exit status N` instead, restoring single-stream output and the prior wording.
      **M1 complete:** `exec` + `exec/exectest` now have two real consumers, clearing
      ADR-0001's bar.

## M2 — `exitcode`

- [x] `exitcode.ExitError{Code, Message}` + `Resolve(err) int` + `Wrap(code, err)` +
      a `main.go` glue helper, reconciling bifrost `cmderr` and heraut `internal/exitcode`.
      **Done:** `ExitError` is `{Code, Message, Err}` (user-chosen over `{Code, Err}`+`New`) —
      `Error()` prefers `Err` then `Message`, `Unwrap()` returns `Err`. This serves bifrost's
      `{Code, Message}` struct literals *and* heraut's wrapped-error chains from one type.
      `Wrap` (nil→nil, first-code-wins via `errors.As`) and `Resolve` (nil→0, coded→code,
      else→1) ported from heraut. **No value constants** in forge *(superseded by M2.4 /
      ADR-0003 — the generic core `OK/Usage/Config/Runtime/Internal` was later shared; only
      heraut's `Promotion` stays domain)*. The "main.go glue helper" is `Resolve` itself: both mains collapse to
      `os.Exit(exitcode.Resolve(err))` (forge must never call `os.Exit`, so it returns the code
      only). 8 tests ported + bifrost-shape coverage; suite at 27.
- [x] Migrate heraut `cmd/heraut/main.go` + `internal/exitcode` + `internal/cmd/exit.go`.
      **Done** (heraut commit `cfb2dfe`): `internal/exitcode` is now a thin facade — keeps the
      Spec 01 code values (`Config`/`Runtime`/`Promotion` are domain) and delegates `Wrap`/
      `Resolve` to forge; the local `Error` type was dropped (nothing referenced it directly).
      `main.go` and `internal/cmd/exit.go` were left unchanged: they keep calling
      `exitcode.Resolve`/`Wrap` through the facade, so the ~100 `exitcode.*` call sites and
      `exitcode_test.go` are untouched. No `go.mod` change (forge already wired in M1.3). 839
      tests green.
- [x] Migrate bifrost `cmd/bifrost/main.go` + `internal/cmderr`. **Done** (bifrost commit
      `6a8e2d5`): `internal/cmderr.ExitError` is now a type alias for forge's
      `exitcode.ExitError`, so the ~16 `&cmderr.ExitError{Code, Message}` construction sites,
      the `internal/cmd/errors.go` back-compat alias, and the `*cmderr.ExitError` test
      references all keep working with no edits. `main.go` dropped its hand-rolled
      `errors.As`/`os.Exit(1)` fallback for `os.Exit(exitcode.Resolve(err))`. No `go.mod`
      change (forge wired in M1.4). 153 tests green incl. `-tags integration`. **M2 complete:**
      `exitcode` has two real consumers; both apps' mains share one `Resolve`.
- [x] **Shared exit-code vocabulary ([ADR-0003](../adr/0003-shared-exit-code-vocabulary.md)).**
      *(Added after M2 close; supersedes the "no value constants" decision in M2.1.)* **Done:**
      `0/1/2/3` were already used identically across both apps (bifrost just hadn't named them),
      and a third family CLI is imminent — so forge `exitcode` now defines the generic vocabulary
      `OK/Usage/Config/Runtime/Internal`, and `Resolve` returns `OK`/`Usage` by name. Domain codes
      stay in the apps (heraut's `Promotion=4`); forge owns `0–3` + `70`, apps extend in `4–69`.
      2 tests added (suite at 29). ADR-0003 committed first (`ffc3704`).
- [x] Adopt in **heraut**: `internal/exitcode` re-exports forge's generic codes, keeps
      `Promotion=4` as its domain code. Suite green. **Done** (heraut commit `d70b4b3`): the
      const block now reads `OK = forgeexit.OK` … `Internal = forgeexit.Internal`, with
      `Promotion = 4` kept as heraut's domain code; call sites and `exitcode_test.go`
      (incl. `TestCodes_MatchSpec`, which now also guards that forge's values match Spec 01)
      unchanged. 839 tests green.
- [x] Adopt in **bifrost**: `internal/cmderr` re-exports forge's generic codes; replace the
      raw `1/2/3` literals at the construction sites with named constants. Suite green.
      **Done** (bifrost commit `b04ab9c`): `cmderr` re-exports `Usage/Config/Runtime` from forge
      (and `cmd/errors.go` re-exports them again for package-`cmd`-local use by `deploy.go`,
      which uses the bare `ExitError` alias). All ~16 construction sites now use named codes.
      153 tests green incl. `-tags integration`. **Shared exit-code vocabulary complete:**
      three real consumers of the generic set once tool-3 lands; two today.

## M3 — `ui`

**Scope (revised after exploration — user picked "detection + header + status + mode").** The
truly-identical shared surface is narrower than first planned, so two adjustments: **the
progress bar is dropped** (heraut has none; bifrost's byte bar is a determinate, single-consumer
primitive — revisit when a second consumer appears). The **spinner was initially dropped too**,
but on review all spinner uses share one shape (run a named task → `✓`/`✗`/`!`) and were
extracted as `ui.Spinner` — see **M3.6** / [ADR-0004](../adr/0004-ui-spinner-task-runner.md).
**Output mode** is bifrost-only today but is extracted
as a de-globalized value type (canonical for the family + the incoming tool-3); **status
helpers** are heraut-led, bifrost adopts them only where its deploy formats fit. **Dependency
note:** `colorprofile`/`x/term` have *no* usable `charm.land` module path (their `go.mod`
declares `github.com/charmbracelet/*`; the vanity path resolves a version but can't be
`require`d), so forge imports the `github.com` paths — a documented exception to the registry
rule (`docs/rules/coding.md`). `lipgloss/v2` uses `charm.land` as normal.

- [x] Color/TTY detection (`HasColor`, `IsTTY`) + status helpers (`Success`/`Warn`/`Err`/
      `Info`/`Header`), ported from heraut `internal/ui/status.go`. **Done:** ported the five
      status helpers verbatim (`hasColor` → exported `HasColor`); `IsTTY` generalizes heraut's
      `isTerminal` (the `*os.File` check from `step.go`) to any `io.Writer`. Deps pinned:
      `charm.land/lipgloss/v2` v2.0.2 (baseline), `github.com/charmbracelet/colorprofile` v0.4.2
      + `github.com/charmbracelet/x/term` v0.2.2 (the registry exception). 16 tests (heraut's
      status rows + `HasColor`/`IsTTY` coverage); forge suite at 45.
- [x] Output mode (human/plain/json) as an injectable `Mode` value type (de-globalize bifrost's
      `tui/mode.go` package-global — no shared mutable global in a library). **Done:** `Mode int`
      with `Human`/`Plain`/`JSON` (zero value `Human`, matching bifrost's default), `ParseMode`
      (unknown → `Human`), `IsHuman`, and `String` (round-trips `ParseMode`). A plain value, so
      bifrost holds/injects one instead of the `atomic.Int32` package-global. 10 tests; ui at 26.
- [x] Version banner / header renderers (`HelpLong(art, phrase)`, `VersionTemplate(art,
      phrase)`) — app-specific ASCII art + catch-phrase passed in as data. *(Spinner +
      progress-bar wrappers dropped — see scope note.)* **Done:** both apps' `header.go` had
      byte-identical `HelpLong`/`VersionTemplate` differing only in the `asciiArt`/`CatchPhrase`
      constants, so the renderers move to forge parameterized over those two strings; apps keep
      the constants and pass them. 2 tests (incl. rendering `{{.Name}} {{.Version}}`); ui at 28.
- [x] Migrate heraut `internal/ui`: route status/header/detection through forge; keep the
      step-runner, progress, and `asciiArt`/`CatchPhrase` data in heraut. **Done** (heraut
      `20db1c2`): `status.go` is thin wrappers over forge; `header.go` keeps the art/phrase and
      calls forge's renderers; `step.go` drops its local `isTerminal` for `forge.IsTTY`. The
      ~20 external `ui.*` call sites in `cmd` are untouched. 839 tests green.
- [x] Migrate bifrost `internal/tui`: route header + detection + de-globalized `Mode` through
      forge; keep spinner, progress bar, deploy UI, and styles in bifrost. **Done** (bifrost
      `961035e`): the `atomic.Int32` output-mode global is gone — the deploy/progress renderers
      take a `forgeui.Mode`, the `Deployer` holds one (replacing `jsonMode`, now a method),
      and `cmd` builds it via `forgeui.ParseMode(--output)` so `root` sets no global. `header.go`
      wraps forge; `IsTTY` delegates to forge. Spinner/progress/styles/JSON-emitter stay. 152
      tests green incl. `-tags integration`. **M3 complete:** `ui` has two real consumers;
      detection + header are genuinely shared, status/mode are canonical for tool-3.

### M3.6 — `ui.Spinner` (spinner extraction, [ADR-0004](../adr/0004-ui-spinner-task-runner.md))

*(Re-opens the spinner the scope note initially dropped. On review all spinner uses are one
shape — run a named task, animate, resolve to `✓`/`✗`/`!` — so it's extracted, enhanced, and
shared across both apps + tool-3.)*

- [x] forge `ui.Spinner`: action-based `Run(name, fn) (✓/✗/!)`, `Result{Detail,Subs}`, `Skip`
      sentinel, opt-in `Total(n)` `[N/M]` counter; inline `bubbles`-frames animator gated on
      `Mode.IsHuman() && IsTTY(out)`, status lines via the existing helpers. ADR-0004 first.
      **Done:** the animator (ticker goroutine + mutex/`\r`-clear) is lifted from heraut's
      `step.go` and written once; `render` reproduces heraut's exact status lines (`✓ name`,
      `✓ name — detail`, multi-line `✗`, `!`, indented subs, `[N/M]`). Tests use a buffer
      (non-TTY → no animation, deterministic). `charm.land/bubbles/v2` v2.1.0 pinned (baseline).
      9 tests; forge suite at 66. ADR-0004 committed first (`d5493c2`).
- [x] Migrate heraut: delete the hand-rolled animator + `Step`/`Progress`; reshape `check.go`
      (×2) and the pipeline reporter onto `Spinner.Run`. **Done** (heraut `d46b7fd`): `step.go`
      + its tests deleted; `check.go`'s start/stop sites became `Spinner.Run` closures
      (`Result`/`err`/`Skip`); `app.spinnerReporter` adapts `ui.StepFn` (kept) to `Spinner` with
      a `Total` counter. Correction to the plan: `Mode.Plain` for dry-run was **not** needed —
      `StartPlainStep` was dead code, so heraut always spun-on-TTY; preserved by passing
      `Mode.Human`. The unreachable nil-fn guard was dropped (pipeline always passes a real fn).
      822 tests green.
- [x] Migrate bifrost: `purge` → `Spinner.Run`; unify deploy step lines (`✔` → `✓`). The
      byte progress bar stays in bifrost (single-consumer, determinate — out of scope).
      **Done** (bifrost `4a3b68f`): `purge` spins + resolves via `Spinner.Run` in the non-JSON
      branch (JSON still emits events); `tui.RunWithSpinner` removed; `PrintStep` renders via
      forge's `Success` (`✔`→`✓`, flush-left), dropping its `Mode` param. `DeployHeader`/
      `PrintSummary`/`PrintDetail`/progress bar stay. 152 tests green incl. `-tags integration`.
      **M3.6 complete:** one spinner vocabulary across both apps + tool-3; `Mode` gained a
      second consumer (heraut passes `Human`).

### M3.7 — numbered deploy steps (bifrost adopts the `[N/total]` stepper)

*(The `[N/total]` step-runner already shipped as `Spinner.Total` in M3.6; this wires bifrost's
deploy onto it. Adding `Spinner.Step` because bifrost's steps are already-completed work, not
fn-to-run.)*

- [x] forge `Spinner.Step(name, detail)`: render-only numbered `✓ [N/M] name — detail` for a
      completed step, sharing `Run`'s counter via a `nextLabel` helper. **Done:** success-only
      (failures surface before the line); 4 tests, ui at 41. ADR-0004 amended with the
      Run-vs-Step distinction.
- [x] bifrost: pre-compute the deploy step total (7 base + non-empty hook groups), thread one
      `Spinner.Total` through `Deploy`, render each step via `Step` (purge still via `Run` on the
      same spinner). Remove the now-unused `tui.PrintStep`. **Done** (bifrost `3d12e7b`):
      `deployStepTotal` counts the always-present 7 + configured hook groups; human-mode lines
      now read `✓ [N/M] …`, JSON mode untouched. `tui.PrintStep` + its tests removed; 150 tests
      green incl. `-tags integration`. **M3.7 complete:** both apps now share the `[N/total]`
      stepper (`Spinner.Total` + `Run`/`Step`).

## M4 — `config` primitives

**Scope (revised after exploration — user picked "loader + path + ValidationError").** The
loader and path resolver are genuinely shared (both apps, identical patterns). `ValidationError`
is heraut-led but extracted as canonical structured errors (bifrost adopts it over its
`[]string`). **Merge helpers (`firstNonEmpty`/`firstNonZeroInt`/`concat`/`mergeMaps`) are
dropped** — they're bifrost-only; heraut's merge is domain (`MergeContentDriver`) and its
`mergeMaps` is a different deep-merge, so extracting them would be a 1-consumer abstraction.
They stay in bifrost. Schemas, defaults/normalize, and merge trees stay in the apps (Tier 3).

- [x] Strict YAML loader (`KnownFields(true)`, typed-error formatting) parameterized over a
      target struct. **Done:** `Decode(r, target any)` (strict decode; `yaml.TypeError`
      flattened to a joined message) + `Load(path, target any)` (open + Decode).
      Idiomatic non-generic form (`target any`) — apps keep their `*Config` wrappers + defaults.
      forge owns the error wording so both apps emit identical text: `Decode` prefixes `config:`,
      `Load` prefixes `open config %q:`. 7 tests; `yaml.v3` v3.0.1 pinned direct.
- [x] **Path resolution** parameterized over app name: `--config` flag → `<APP>_FILE` env →
      `.config/<app>.yml` → `.<app>.yml`, with a `Source` enum, `Label`, and `InitDest`.
      `Resolver{App}`; heraut has the reference impl, bifrost already matches it. **Done:**
      `Resolver{App}.Resolve(explicit) (path, Source)` with `FromFlag/FromEnv/FromXDG/FromDefault`;
      `Label(src)` rebuilds heraut's "(from HERAUT_FILE)" display; `InitDest()` is the
      `.config/`-check. No global `statFile` seam (bifrost had one) — tests use
      `t.Chdir(t.TempDir())` + `t.Setenv`. 9 tests; config at 15.
- [x] `ValidationError{Path, Message, Hint}` + `ValidationErrors` aggregate (ported from
      heraut; bifrost adopts over `[]string`). **Done:** ported verbatim from heraut's
      `error.go` (`Path: Message` + optional `\n  hint:`; aggregate joins with `\n`). 4 tests;
      config at 19.
- [x] Migrate heraut `internal/config` loader/path/error to forge facades; keep schema,
      validator, normalize, `MergeContentDriver`. **Done** (heraut `c4dfca5`): `LoadFromReader`
      uses `forge.Decode` (heraut keeps its `config:` prefix + `normalize`); `ResolvePath*`/
      `InitDest` wrap `Resolver{App:"heraut"}` — `PathSource` + constants stay (values match
      forge's `Label`, so `check.go`/`path_test` untouched); `ValidationError`/`ValidationErrors`
      become type aliases. 822 tests green.
- [x] Migrate bifrost `internal/config` loader + `cmdutil` path resolution to forge; adopt
      `ValidationError`. Keep schema, 3-level merge, defaults, merge helpers. **Done** (bifrost
      `38feebb` + `58bc083`): `Parse` uses `forge.Decode`; `ValidateServerRefs`/`Validate` return
      `forge.ValidationErrors` (7 call sites build the message via `errs.Error()`); `cmdutil`
      path resolution delegates to `Resolver{App:"bifrost"}` (the `StatFile` seam stays for
      config-init's existence check; path tests moved to `t.Chdir`). 146 tests green incl.
      `-tags integration`. **M4 complete:** loader + resolver + `ValidationError` shared; both
      apps' schemas/merge/defaults stay domain.

## M5 — `updatecheck` (package-manager-delegated upgrades, [ADR-0005](../adr/0005-updates-via-package-managers.md))

**Scope (revised after exploration — user picked the package-manager route).** No binary
self-replacement: heraut's hand-rolled updater (GitHub fetch + SHA-256 + atomic `os.Rename`)
is bug-prone and the Go self-update lib landscape is thin (creativeprojects/go-selfupdate = 51
modules incl. go-github + GitLab + Gitea SDKs; minio/selfupdate carries maintainer-trust risk;
inconshreveable/go-update is zero-dep but 2016-frozen). The project already standardises on
**mise** + **goreleaser**, which install/upgrade GitHub-release binaries with no custom code.
So forge owns only the safe half (check + install-detection + hint); the upgrade itself is
delegated to the package manager. Renamed `selfupdate` → `updatecheck` (it performs no update).

- [x] forge `updatecheck`: GitHub `releases/latest` check + install-method detection + 24h hint.
      **Done:** `Checker{Repo,BaseURL,Client}.CheckNewer(ctx, current)` (GET releases/latest,
      httptest-tested, never real GitHub); `isNewer`/`compareVersions` ported from heraut
      (component-wise numeric — SemVer *and* CalVer, the `v1.10.0 > v1.9.0` edge case);
      `DetectInstall` + `InstallMethod.UpgradeCommand(bin, module)` (Homebrew `/Cellar/`, mise
      `/mise/installs/`, Scoop `\scoop\`, go-install `$GOBIN`/`$GOPATH/bin`; `""` → caller's
      generic fallback), with a path-only `detect(path, goBin)` core that's fully testable;
      `Hinter.Print` (24h cache + `Now func()` clock seam, all errors swallowed). **Stdlib-only**
      (`net/http`+`encoding/json`+`os`/`filepath`) — no new dependency. 29 tests; forge at 118.
- [x] Migrate heraut: delete `internal/selfupdate` (the binary replacer); the daily hint comes
      from forge's `updatecheck`; the `self-update` command is **dropped** (user's call — the
      check is enough). **Done** (heraut `b92ff7a`): removed the whole `internal/selfupdate`
      package + the `self-update` command (net −1050 lines); `PersistentPostRunE` now runs
      `updatecheck.Hinter{Repo,Bin,Module,Current,CacheFile}` (cached 24h under `UserCacheDir`,
      500ms timeout, errors swallowed), still gated on dev builds / `HERAUT_CHECK_UPDATE=false`.
      `NewRootCmd` lost its `selfupdate.Option` param. 785 tests green. *(`--version` can't carry
      the check — fang/cobra short-circuit the flag before any hook, and heraut overloads
      `--version` on subcommands; the cached daily hint on normal commands is the mechanism.)*
- [x] Wire bifrost: gains the update-check hint + install-method-aware upgrade message for free.
      **Done** (bifrost `refactor(cmd): wire forge updatecheck hint and version injection`):
      bifrost had **no version injection** at all (`fang.Execute` was called without a version,
      and `.goreleaser.yml` ldflags lacked `-X main.Version`), so this added `var Version = "dev"`
      in `cmd/bifrost/main.go`, threaded it through `cmd.NewRootCmd(version)` + `fang.WithVersion`,
      and runs `updatecheck.Hinter{Repo:"adaouat/bifrost", Bin:"bifrost", Module, Current, CacheFile}`
      in a new `PersistentPostRunE`. Gated on `version=="dev" || output != "human" ||
      BIFROST_CHECK_UPDATE=="false"` (the extra `output` gate is bifrost-specific — heraut has no
      output modes), 500ms timeout, cache under `UserCacheDir/bifrost/update-check.json`, errors
      swallowed. ~25 `NewRootCmd()` test callers updated to `NewRootCmd("dev")`. 146 tests green
      incl. `-tags integration`. **Open (app-side, flagged for user):** released binaries stay
      silent until `.goreleaser.yml` ldflags gain `-X main.Version={{.Tag}}` (a CI/CD touch) — see
      the M5.4 distribution task.
**Distribution** *(split after exploration — see the decisions below)*. The two apps'
goreleaser configs had diverged (bifrost: archives + goreleaser-owned release; heraut: raw
versioned binaries + `release: disable`, heraut owns the release per its ADR-0013/0018). The
user's call: **heraut is the family's release tool** (it will release bifrost and future
tools), so **heraut's raw-binary model is canonical** and bifrost converges to it. OSS
GoReleaser has no remote-include (`includes:` is Pro-only), so the shared config is a
**copy-and-adapt template documented in forge**, not a live dependency. Release *workflows*
stay per-app (heraut = self-release + Docker/GHCR, bifrost = self-release only — too divergent
to unify now). The Homebrew tap goes in a **dedicated `adaouat/homebrew-tap` repo** (details
deferred — user's call). **Raw binaries are retained:** ADR-0013's original driver (avoiding
tar/zip extraction + zip-slip in the self-updater) is now historical (self-updater removed in
M5.2/ADR-0005), but raw binaries keep the curl install a one-liner and are consumed directly
by both mise (`github` backend) and Homebrew (goreleaser generates a per-platform raw-binary
formula) — no archive needed.

- [x] **Goreleaser convention (forge docs).** A `docs/guides/` distribution guide + an
      annotated sample `.goreleaser.yml` pinning the canonical raw-binary model (version
      ldflags, `formats: [binary]`, checksums, mise/curl/Homebrew channels, release-ownership
      options). forge stays a pure library — this is a template apps copy, not code. **Done:**
      `docs/guides/distribution.md` (model, why-raw-binaries with the now-historical ADR-0013
      self-update rationale, release ownership, mise/curl/Homebrew channels, what-isn't-shared)
      + `docs/guides/goreleaser.sample.yml` (annotated `<app>` template, validates clean via
      `goreleaser check`). The Homebrew `brews:` skeleton lives in the guide as a fenced block
      (yamlfmt re-indents trailing comments in the `.yml`, which misattached them under
      `checksum:`); the sample shows `release: disable: false` (self-release) as the active
      choice with the heraut-owned variant in a leading comment. Created `docs/guides/` + its
      index, registered in `docs/README.md`.
- [x] **Converge bifrost's `.goreleaser.yml`** to the canonical model (versioned binary name,
      `formats: [binary]` dropping tar/zip). Keep `release` enabled for now — `release: disable`
      waits until heraut-driven release of bifrost is wired. Add bifrost install docs (mise + curl).
      **Done** (bifrost `ci(release): converge to raw-binary asset model` + `docs(readme): add
      install instructions`): dropped the tar.gz/zip archives for `formats: [binary]` + versioned
      `builds.binary`; release stays goreleaser-owned. Created bifrost's README (was empty) with
      go install / mise / curl sections mirroring heraut. Verified via `goreleaser release
      --snapshot`. **Finding — explicit `name_template` required:** `format: binary`'s default
      name_template keys off `.Binary`, so a versioned `builds.binary` doubles the
      version/os/arch (`bifrost_<v>_<os>_<arch>_<v>_<os>_<arch>`) on goreleaser **< 2.16**. The
      fix is an explicit `name_template` using `.ProjectName` — which both the forge sample **and
      heraut** already carry (a first pass mistakenly dropped it for bifrost; the snapshot caught
      the doubling and it was restored). bifrost now matches heraut + the sample. **Follow-ups
      (all fixed this session):** (a) goreleaser pin skew — bifrost bumped `2.15`→`2.16` to match
      heraut (`build(mise)`); both CIs float `~> v2`, so released assets were never affected;
      (b) bifrost now gitignores `dist/` (`chore`); (c) heraut README cleared of the five stale
      `self-update` references left by M5.2 (`docs`). *(An earlier note here claimed heraut's
      goreleaser was fragile — incorrect; heraut already had the explicit name_template.)*
- [x] **Homebrew tap + cask blocks.** **Done:** a shared `adaouat/homebrew-tap` repo (README +
      MIT license + `Casks/`); both apps wired with `homebrew_casks` (not the deprecated `brews` —
      Homebrew prefers casks for pre-built binaries) and `builds.binary` made plain `<app>` so the
      cask installs under that name (asset name kept versioned via `name_template`). bifrost is the
      clean case (goreleaser-owned release → default URL, goreleaser pushes the cask); **heraut**
      (build-only, `release: disable`) needed an explicit `url.template` + a post-release push step
      (skips gracefully without the token) + an `artifacts.json`-based collect rewrite (since plain
      `builds.binary` leaves build outputs unversioned on disk). All snapshot-validated; forge's
      distribution guide + sample updated to the cask recipe. **Pending (user, GitHub-side):**
      create the tap repo on GitHub (public) + push, the fine-grained `HOMEBREW_TAP_TOKEN` PAT/org
      secret, then the first release publishes each cask. ⚠️ bifrost's release *fails* without the
      token (goreleaser-owned push); heraut's skips gracefully.
- [x] **Shared lint/CI reusable workflow** *(separate track, not release-related — surfaced
      during M5.4)*. A `workflow_call` workflow **hosted in forge** ([ADR-0006](../adr/0006-shared-ci-reusable-workflow.md)),
      called by bifrost + heraut **and forge itself** (3 consumers). Scope: **lint + test only**
      (golangci-lint, govulncheck, `go test`, coverage gate) — *not* build/release/Docker, which
      stay per-app. **Done:** ADR-0006 + `forge/.github/workflows/go-ci.yml` (reusable lint +
      test, single **required** `coverage-threshold` input — no default, so forge never silently
      governs a caller's gate; per-project policy, bifrost 20 / heraut & forge 85); forge's own `ci.yml` dogfoods
      it via `uses: ./.github/workflows/go-ci.yml`, and bifrost + heraut now call
      `adaouat/forge/.github/workflows/go-ci.yml@79edf69` (**v0.6.0**, SHA-pinned per the rule) —
      bifrost passes `coverage-threshold: 20`, heraut uses the default 85; both keep their build
      jobs inline. Scope narrowed in implementation: the **only** cross-repo difference is the
      coverage threshold — CI runs no integration-tagged tests anywhere (they sit behind a build
      tag, excluded by plain `go test ./...`), so no `integration` input was needed. The three
      caller workflows pass `actionlint`. *(Note: forge is already public **and released at
      v0.6.0** via cocogitto — overtaking the M6 "untagged until v0.1.0" assumption; M6 below
      needs reconciling.)*

## M6 — Finalize (depend on the published forge)

*Reconciled: forge is already public and released via cocogitto (now **v0.6.2**), overtaking the
original "cut v0.1.0" plan — "tag forge" is done. The remaining finalize work:*

- [x] **Depend on the published forge.** Drop the apps' `replace github.com/adaouat/forge =>
      ../forge`, set the `github.com/adaouat/forge` require to the published tag (**v0.6.2**),
      `go mod tidy` both, and verify build + tests stay green. (forge itself has no replace.)
      **Done:** both apps now require `forge v0.6.2` with no replace. Note: `go get @v0.6.2` failed
      because dropping the replace left an unresolvable `v0.0.0` in the graph, so used
      `go mod edit -dropreplace` + `-require=…@v0.6.2` + `go mod tidy` instead. bifrost build
      (incl. `-tags integration`) + heraut build + both full test suites green; `go mod tidy -diff`
      clean. The `replace`-directive era (since M1.3) is over — forge is a normally-versioned dep.
- [x] Per-package contract ADRs in `docs/adr/` (one per Tier-1 package whose interface is
      now load-bearing across two repos). **Done as a consolidated ADR** —
      [ADR-0007](../adr/0007-public-api-surface-and-stability.md) enumerates every Tier-1
      package's load-bearing exported surface + its governing ADR (0002 exec, 0003 exitcode,
      0004 ui, 0005 updatecheck; `config`'s contract fixed in 0007 itself) + the stability
      commitment (breaking change → new ADR + coordinated bump). Chose one ADR + references over
      six near-duplicates of 0002–0005, per forge's YAGNI ethos.
- [x] Document the Tier-2 sync workflow (how an app refreshes its `.claude/rules` /
      `.config` from forge's canonical `docs/rules` / `.config`) in `docs/guides/`. **Done:**
      `docs/guides/tier2-sync.md` — what forge canonicalizes (rules + `.config` baseline) vs
      app-owned, the deliberate diff-and-apply process (sibling `diff -u`, minding the
      `agent.md`↔`claude.md` rename), and the direction (forge upstream; promote-then-sync) plus
      cadence. Registered in the guides index.

**M6 complete — and with it the M0–M6 roadmap.** forge is a published library (`v0.6.2`)
consumed by bifrost + heraut off the tag (no `replace`); its public contract is pinned
(ADR-0007) and the Tier-2 sync is documented.

## M7 — Family UI theme *(post-roadmap)*

*Surfaced after M6: a cohesive `fang` theme for the family (in the spirit of glab's), shared via
forge `ui`. Accents chosen: bifrost **Aurora** (teal/violet), heraut **Heraldic** (gold/azure).*

- [x] forge **`ui.Palette`** — the shared structural colors (text, muted, dim, argument,
      success/warn/error), light/dark adaptive, semantic colors matching the existing status
      helpers. forge stays **framework-agnostic** (no `fang`/`cobra` dep): apps assemble their
      `fang.ColorScheme` from the palette + a per-tool accent. [ADR-0008](../adr/0008-ui-theme-palette.md).
      **Done** (forge `feat(ui): add Palette …`, released **v0.7.0**): `ui.Palette` +
      `NewPalette(lipgloss.LightDarkFunc)`, TDD (light/dark table), lint clean.
- [x] Wire **bifrost** (Aurora: teal accent / violet secondary) + **heraut** (Heraldic: gold /
      azure): a `fang.WithColorSchemeFunc` built from `ui.Palette` + the app's accent. **Done:**
      both apps bumped to forge v0.7.0; each has a `cmd/<app>/theme.go` `colorScheme(c)` mapping
      `ui.NewPalette(c)` + accent → `fang.ColorScheme`, wired via `fang.WithColorSchemeFunc` in
      `main`. Snapshot-verified: themed `--help` (teal titles for bifrost, gold for heraut);
      builds + suites + lint green.
- [x] *(refinement)* align `ui` status/spinner colors to the palette so status output matches the
      theme end-to-end. *(Most status colors matched the palette's semantic values, but `Info` used
      `#6B7280` and the spinner used ANSI `"214"`; route them through one source.)* **Done:** all color
      literals now live once in `palette.go`; the three semantic colors (`colorSuccess`/`colorWarn`/
      `colorError`) back both `Palette.Success/Warn/Error` and the status helpers, so they can't drift.
      `Info` now references the palette's muted neutral (the light/darker variant — legible on both
      backgrounds) instead of an orphan `#6B7280`, and the spinner glyph is hex (`214` → `#FFAF00`).
      The helpers stay fixed-color: their `io.Writer` signature (ADR-0007) carries no light/dark
      context, so *adaptive* routing (Info tracking the background-resolved muted) would need a
      breaking signature change — out of scope. The apps' ASCII-art banner (renders in `Base`) is an
      app-side render change, still deferred. Behaviour-preserving except Info's gray nudges
      `#6B7280` → `#6E7781` (imperceptible); `ui` suite (48 tests, semantic hexes pinned) + lint green.
- [x] *(fix)* fang `--help` USAGE block rendered `[command] [--flags]` invisibly (gray-on-gray). fang
      uses the `Codeblock` slot as the usage block's *background* (`Background(cs.Codeblock)`) and draws
      the placeholders with `DimmedArgument`; forge mapped `Codeblock: p.Muted` — a mid-gray *foreground*
      color — so `p.Dim` text sat on a `p.Muted` background (~1.45:1). **Done:** added `Palette.Surface`
      (a subtle elevated background, `#EAEEF2` light / `#22272E` dark) and remapped `Codeblock: p.Surface`
      in `ui.ColorScheme`, so placeholders read on the block while the program name stays accent-colored.
      Additive (new palette field, no API break); bifrost + heraut get the fix on their next forge bump.
      TDD (palette `Surface` + ColorScheme `Codeblock`); `ui` suite + lint green.
- [x] *(refinement)* `config.Load` on an empty file returns the raw `config: EOF` (`config/loader.go`
      — yaml's `io.EOF` wrapped verbatim). Map `io.EOF` to a clearer "empty config" message, or treat
      an empty file as a zero-value config. Low priority; the `config` contract is fixed in
      [ADR-0007](../adr/0007-public-api-surface-and-stability.md). **Done:** added the sentinel
      `ErrEmptyConfig` (errors.Is-classifiable, not a string-matched "EOF"), returned when Decode hits
      `io.EOF`; recorded in the ADR-0007 surface table. TDD (empty reader + empty file). Lint + suite green.
- [x] *(refinement)* cap the GitHub response body with an `io.LimitReader` before decoding
      (`updatecheck/check.go`). The API is trusted and bounded, so risk is negligible — but a
      defensive cap is cheap insurance for a library. **Done:** `maxResponseBytes = 1<<20` cap via
      `io.LimitReader` in `Checker.latest`; TDD (an over-cap body now fails to decode rather than
      being read unbounded). Lint + suite green.

- [x] **Shared release setup** — composite action ([ADR-0009](../adr/0009-release-setup-composite-action.md)).
      The three release.yml share an identical prelude (mise → install heraut → GPG → identity →
      resolve version); extract it as `forge/.github/actions/release-setup` (a **composite action**,
      not a `workflow_call` workflow — the setup is a step-prefix the apps' build/release continue in
      the *same* job, which a separate-job reusable workflow can't do). build/cask/Docker stay
      per-app. **Partial (forge-side done):** ADR-0009 + `release-setup/action.yml` (inputs:
      gpg-private-key/github-token/version; outputs version/tag; also sets `$VERSION` in env) landed,
      and forge's own `release.yml` uses it via `./.github/actions/release-setup` (actionlint-clean).
      **Done:** released in forge **v0.7.2**; bifrost + heraut rewired to
      `adaouat/forge/.github/actions/release-setup@66461c2` (# v0.7.2) — each dropped its five
      setup steps for the one action step (checkout stays). All three actionlint-clean. heraut's
      bootstrap-vs-`$FRESH_BIN` distinction is preserved (the action resolves the version with the
      bootstrap heraut; heraut's own preflight/release still use the freshly built binary).

## M8 — forge as the CLI framework foundation *([ADR-0010](../adr/0010-cli-framework-foundation.md))*

*Reframe forge from framework-agnostic utilities to **the foundation every tool imports** — it
owns the CLI framework layer (fang, huh, theme), cutting version drift (cobra is already split
1.9.1/1.10.2) and the per-app theme duplication. Zero-domain-logic still holds. Supersedes ADR-0008.*

- [x] **ADR-0010** — record the identity shift (forge owns fang/huh/theme; cobra aligned not
      wrapped; viper dropped; zero domain logic unchanged).
- [x] **Align cobra** — bump bifrost `1.9.1` → `1.10.2` (heraut's pin); document the family pin in
      the Tier-2 baseline. *(Independent of the rest — fixes the live drift now.)* **Done:** bifrost
      `build(deps): align cobra to 1.10.2` (+ pflag 1.0.9), build + suite green. Both apps now on
      cobra 1.10.2; the Tier-2-baseline note rides along when forge gains the dep via fang.
- [x] **forge `cli.Run`** — wrap `fang.Execute` (version + theme); forge gains fang. Apps drop their
      direct fang import. TDD. **Done (with the theme, below — they're coupled):**
      `cli.Run(ctx, cmd, version, accent)` wraps `fang.Execute`; forge now requires fang 2.0.1 +
      cobra 1.10.2. Apps will drop fang when they adopt it (after the M8 release). Smoke-tested.
- [x] **forge theme** — `ui.ColorScheme` (default accent + per-tool override); the fang mapping
      moves into forge. **Done:** `ui.Accent` + `ui.ColorScheme(ld, accent)` — the slot mapping
      (palette → fang.ColorScheme) lives once in forge, TDD'd. **Default accent: Ember** — forge's
      brand (orange `#EA580C`/`#FB923C` over coal-red `#BE123C`/`#FB7185`), the forge fire;
      `ui.DefaultAccent()` exposes it and a zero `Accent` falls back to it, so a new tool gets a
      theme without picking one.
- [x] **forge owns huh** — move the huh dep + any shared huh helpers/theme; apps drop direct huh import.
      **Done (refined):** forge gained huh 2.0.3 + `ui.HuhTheme(accent)` — a `huh.ThemeFunc` (from
      `ThemeBase`) branding the focused state with the accent + errors from the palette, TDD'd.
      Correction to the original framing: the apps **keep** their direct huh import (they build
      their own forms — huh is aligned-by-convention like cobra, not dropped); they wire
      `form.WithTheme(ui.HuhTheme(accent))` when they adopt.
- [x] **Apps adopt** — bifrost + heraut use `cli.Run` + `ui.ColorScheme`; delete `cmd/<app>/theme.go`;
      re-pin to the M8 forge release. **Done (forge v0.8.0):** both apps call
      `cli.Run(ctx, cmd, version, ui.Accent())` (accent in each app's `tui`/`ui` package — bifrost
      Aurora, heraut Heraldic), deleted their `cmd/<app>/theme.go`, and **fang is now `// indirect`**
      (via forge). huh prompts are branded too via `ui.HuhTheme()` — bifrost's 4 standalone fields
      inline, heraut's 8 wizard forms through a `themedForm` helper. Themed `--help` verified (teal /
      gold); suites + lint green.
- [x] **`docs/guides/new-tool.md`** — "start a tool on forge" (the batteries-included path).
      **Done:** the guide walks a new CLI from `go mod init` → `cli.Run` + an accent → Tier-2
      scaffolding → the shared `go-ci.yml` → heraut-driven release via `release-setup` → the
      update hint, linking distribution.md / tier2-sync.md and ADRs 0006/0007/0009/0010 rather
      than duplicating them. Registered in the guides index.

**M8 complete.** forge is now the CLI framework foundation: it owns fang + cobra + huh + the
theme; `cli.Run` + `ui.ColorScheme`/`ui.HuhTheme` drive both apps (fang dropped to indirect); the
Ember default + per-tool accents are in place; cobra drift fixed; and a new tool starts from one
guide.

---

## M9 — Logging foundation *([ADR-0011](../adr/0011-logging-foundation.md))*

*Same shape as M8: a mechanical CLI-runtime concern (verbosity → level mapping, output
handler, TTY-aware rendering) that's identical across the family and otherwise drifts per
app, the way fang/huh/the theme did before ADR-0010. Logging *content* (what gets logged,
structured error context, routing to external sinks) stays out — domain logic, per ADR-0001.*

- [x] **Confirm the `charmbracelet/log` import path** — verify a `charm.land` vanity path
      resolves (mirrors the M3 `colorprofile` flag); if not, document the
      `github.com/charmbracelet/log` exception in `docs/rules/coding.md` alongside
      `colorprofile`/`x/term`. **Done:** the unversioned `charm.land/log` *looks* like it
      resolves in the proxy listing but fails on `go get` ("module declares its path as
      `github.com/charmbracelet/log`") — a v1/v0 artifact. Per the project's own
      [UPGRADE_GUIDE_V2](https://github.com/charmbracelet/log/blob/main/UPGRADE_GUIDE_V2.md),
      the v2 line is properly republished: `charm.land/log/v2` resolves and `go get`s cleanly
      (verified — added as a real `require`, no error). **No exception needed**; the M9
      logging-setup package imports `charm.land/log/v2`, matching the `huh`/`bubbles`
      `/v2` convention already in use.
- [x] **forge logging setup** — a thin package wrapping `log/slog` (the API) with
      `charm.land/log/v2` as the rendering `slog.Handler` (the backend), in the same
      interface/implementation relationship as `cli.Run`/fang. Wires `--verbose`/`--quiet`
      to levels, routes to stderr, and respects `ui.IsTTY`/`ui.HasColor` for plain-vs-colored
      output. Exposes a constructor returning a `*slog.Logger` — exact name/signature TBD at
      implementation time (TDD: failing test first, per `docs/rules/testing.md`). **Done:**
      `log.New(w io.Writer, level slog.Level) *slog.Logger` (`log/log.go`) — genuinely thin:
      `slog.New(charmlog.NewWithOptions(w, charmlog.Options{Level: charmlog.Level(level)}))`.
      **Correction to the framing:** no separate `ui.IsTTY`/`ui.HasColor` wiring needed —
      `charm.land/log/v2` already runs `colorprofile.Detect(w, os.Environ())` internally (the
      same mechanism `ui.HasColor` wraps), so duplicating it would be redundant. `slog.Level`
      and `charmlog.Level` share identical numeric values for Debug/Info/Warn/Error
      (-4/0/4/8), so the conversion is a direct `charmlog.Level(level)` — no lookup table.
      Verbosity-flag → level mapping and stderr routing are the **app's** call at the
      `cli.Run`/command-construction site (forge hands back a configurable `*slog.Logger`,
      it doesn't own the flags). TDD: table-driven `TestNew` (level filtering: info logger
      reports info+ filters debug; warn logger reports warn+ filters info) +
      `TestNew_writesToProvidedWriter`, both via a `bytes.Buffer`. `go mod tidy` promoted
      `charm.land/log/v2` to a direct `require`. Lint + suite green (133 tests, 8 packages).
- [ ] **Apps adopt** — bifrost + heraut migrate any ad hoc logging (`fmt.Println`/`log.Printf`)
      to the shared `*slog.Logger`; re-pin to the M9 forge release.
  - **bifrost — initially deferred, then done.** Investigated first: bifrost had **no ad hoc
    logging to migrate**. Its only logging-related code was one line —
    `clog.SetLevel(clog.DebugLevel)` in the `--verbose` path (`internal/cmd/root.go`), toggling
    `charm.land/log/v2`'s *global* logger. Zero `clog.Info/Debug/Error` call sites, no logger
    construction. So like heraut, this was never a *migration* — and the deferral reasoning ("no
    instance to wire it into") dissolved once heraut proved the real shape is a **new
    operator-debugging feature**. **Reconsidered and done (bifrost `feat(deploy)` @ d3d4c52, on
    forge v0.11.0):** same pattern as heraut, applied to the atomic deploy path — `WithLogger` on
    `atomic.Deployer`, the deploy command builds `log.New(cmd.ErrOrStderr(), log.LevelFor(verbose))`,
    Debug call sites at the `runStep` boundaries (each step's `extras` map flattened into
    attributes) plus release-dir-created and artifact-extracted. **Bonus cleanup heraut didn't
    have:** dropped the dead global `clog.SetLevel` and the direct `charm.land/log/v2` import,
    which falls to indirect (via forge) — diagnostics are stderr-only and independent of bifrost's
    `--output json/plain/human` (the JSON event stream stays on stdout). TDD: real local deploy
    over temp dirs, Debug-surfaces / Warn-silent. build + 173 tests + lint green. **This makes
    forge/log a genuine ≥2-consumer package** (heraut + bifrost), clearing the extraction-bar
    concern flagged when `LevelFor` had only one consumer.
  - **heraut — reframed as a new feature (in progress).** Investigated: heraut has no ad hoc
    logging either (no `fmt.Print*`, no `slog`, no `charm.land/log`; `--verbose` drives
    `forge/exec` command-echoing; output goes through `ui`/stdout). So this is **not a
    migration** — it's a deliberate new capability: **operator-debugging diagnostics**, leveled
    on stderr, gated by `--verbose`. Designed via the brainstorming flow (purpose = operator
    debugging; `--verbose` raises the level rather than adding a second knob; logger reaches
    domain code by **constructor injection**, matching how `forge/exec`'s runner is already
    wired). Decisions recorded in [ADR-0011](../adr/0011-logging-foundation.md).
- [x] **forge `log.LevelFor`** — the family `--verbose`→level mapping as a shared helper
      (off→Warn, on→Debug), so every tool's `--verbose` behaves identically and apps don't each
      re-derive it. **Done:** `log.LevelFor(verbose bool) slog.Level` (`log/log.go`); TDD
      (table: off→`slog.LevelWarn`, on→`slog.LevelDebug`). Recorded in the ADR-0007 surface
      table (which also backfills `log.New`, shipped in v0.10.0 without a table entry) and in
      ADR-0011's consequences. Chosen over an inline per-app 2-liner deliberately: the mapping
      is a family-wide UX contract (ADR-0011 framing), not coincidental duplication — even
      though heraut is its only consumer today. Lint + suite green (136 tests). Ships in the
      next forge release; heraut wiring follows once it's tagged.
- [x] **heraut wiring** — once the `LevelFor` release is tagged: bump heraut, build a logger per
      command (`log.New(os.Stderr, log.LevelFor(verbose))`), inject it into the pipeline +
      versioning resolver (struct field), and add a focused starter set of Debug call sites at
      the high-value operator-debug points (version resolution, pipeline step boundaries, config
      path resolution). Design sections to be finalized with the user before implementation.
      **Done (heraut `feat(release)` @ 9332bc6, on forge v0.11.0):** scope = the **release**
      path. `Pipeline` gained a `WithLogger` builder mirroring `WithReporter`, fed via a new
      `PipelineOpts.Logger`; the release command builds `log.New(cmd.ErrOrStderr(),
      log.LevelFor(verbose))` and passes it through. Debug call sites: `runStep` boundaries
      (step started/completed — one choke point covers every step), the resolved version (tag /
      version / current_tag), and the resolved config path. **Refinement from the Section-2
      design (flagged to the user, accepted):** the versioning `Resolver` is an interface with
      4 implementations, so rather than a `WithLogger` on all of them, the resolved-version log
      lives at the **pipeline call site** where `Resolve()` runs — same operator-debug value on
      the release path, far less churn. Trade-off: the `version` command (resolves outside the
      pipeline) doesn't get that log yet; it adopts the same pattern when `version`/`check`/
      `changelog` are wired later. TDD: table test proving diagnostics surface at Debug and stay
      silent at Warn. heraut: build + 788 tests + lint green. bifrost still deferred.

## M10 — What's-new changelog *([ADR-0012](../adr/0012-whatsnew-changelog.md))*

*Completes the update lifecycle ADR-0005 started: the hint says a newer version exists and how
to get it, `whatsnew` says what changed. Mechanical fetch/filter/render/cache + command wiring
clears the bar; changelog content and the release process that writes it (cocogitto) stay
app-side. Final target is the hybrid Tier D; shipped A→C→D so the cheap 80/20 lands first and the
heavier machinery is gated on appetite (a low-audience "nerd" feature).*

- [x] **A — changelog pointer in the update hint** — augment `Hinter.Print` to *always* append
      `· what's new: <releases URL>`, regardless of which upgrade-command branch fires (today the
      URL only appears in the no-package-manager fallback). No new command, no dependency. TDD:
      extend the `Hinter` table to assert the pointer is present in both the detected-command and
      fallback branches. **Done:** the one-line message moved into a pure unexported
      `upgradeLine(bin, latest, cmd, releases)` (same seam idea planned for C), so both branches are
      tested deterministically without depending on which install method the test binary resolves
      to — `DetectInstall()` always resolves the test binary to `Unknown`, so the existing httptest
      tests only ever hit the no-command branch. Behaviour: the `what's new: …/releases/latest`
      pointer is now always present; the `— run: <cmd>` clause appears only when an install method
      is detected. **One deliberate output change:** in the `Unknown` branch the old
      `run: see <url>` fallback is replaced by the what's-new pointer (the releases page doubles as
      both download and changelog), so `TestHinter_NewerAvailable`'s `run:` assertion became the
      what's-new assertion. No exported-surface change (`Print`'s signature is untouched), no new
      dep — ADR-0007 needs no update. New `TestUpgradeLine` table (cmd set vs empty). Suite green
      (139 tests, 8 packages).
- [x] **C — `updatecheck.WhatsNewCommand` (live API span, glamour-rendered)** — a forge-owned
      `*cobra.Command` constructor (on-precedent: ADR-0010 already exposes `cobra`/`fang` via
      `cli.Run`); per-app input is config (repo, bin, cache path), mirroring `Hinter`. Source = a live
      `GET …/releases` list filtered `> current` (the full span of releases newer than the running
      version). Extend the 24h cache entry with the latest release `body` (+ `html_url`) as an
      **offline fallback** — when the live fetch fails, render the cached latest notes instead of
      nothing; backward-compatible (old entries with no body just leave the fallback empty). Render
      through an `assemble`/`render` seam: `assemble` builds the markdown from the release list (tested
      deterministically), `render` runs it through glamour with raw-markdown fallback on error.
      Onboards glamour — verify `charm.land/glamour/v2` `go get`s cleanly (proxy lists `v2.0.0`, same
      `/v2` shape as `log/v2`; the listing isn't proof — the ADR-0011 check); if it fails, document
      the `github.com/charmbracelet/glamour` exception in `docs/rules/coding.md` alongside
      `colorprofile`/`x/term`. Update the ADR-0007 surface table when it lands. Apps register the
      command. TDD via `httptest` + deterministic `assemble` assertions (treat glamour as a thin
      trusted boundary: no error, non-empty). See ADR-0012's *Refinement* note for the live-first
      decision. **Done (three commits):** `c5fb64b` (fetch + cache the body), `7430d49` (assemble/
      render seam), and the command itself. **glamour onboarded cleanly** — `charm.land/glamour/v2
      v2.0.0` `go get`s and declares its own path, so **no `charmbracelet` exception** was needed
      (exactly like `log/v2`; the unversioned `charm.land/glamour` is the v0/v1 trap). Behaviour:
      `whatsnew` fetches the live `/releases` span filtered `> current`, glamour-rendered with a
      raw-markdown fallback; offline → the cached latest body (when fresh + newer); offline **and** no
      usable cache → returns the fetch error (it never *falsely* claims "you're on the latest"); fully
      up-to-date → `You're on the latest release (vX)`. Internals: `latest()` became
      `latestRelease()` returning `{Tag,Body,URL}`, `listReleases` + a shared `fetchJSON` were added,
      `cacheEntry` gained `body`/`url` (omitempty, backward-compatible), and `readCache`/`writeCache`
      were refactored from `Hinter` methods to free functions shared with `WhatsNewConfig`. Surface:
      `WhatsNewCommand(WhatsNewConfig)` exported (ADR-0007 table updated). TDD: httptest for span /
      up-to-date / offline-fallback / offline-no-cache-errors, deterministic `assemble`, glamour as a
      trusted boundary. Suite green (150 tests, 8 packages). **Deferred:** pager, persisted last-seen.
- [x] **D — embedded-changelog offline fallback** — add the app's `go:embed`-ed `CHANGELOG.md` as
      the last source, completing the primacy order (live → cached → embedded); rendering is already
      glamour from C, so this adds only the third source. *Deferred unless wanted:* a pager, and a
      persisted "last seen" filter (D uses newer-than-current). **Done (forge side):**
      `WhatsNewConfig` gained a `Changelog string` field (a `go:embed` markdown blob, simpler than an
      `fs.FS` — forge needs only the one doc), and `run`'s offline branch falls back to it *after* the
      cache: primacy `live → cached → embedded`, else the fetch error. The embed is rendered as-is
      through the glamour seam (already markdown), **not** filtered to `> current` — it answers
      "what's baked into this build" (parsing the cocogitto `CHANGELOG.md` to filter by version would
      be fragile; ADR-0012 *As built*). TDD: offline-falls-back-to-embedded + cache-beats-embedded
      (precedence); offline-with-no-cache-and-no-changelog still errors. ADR-0007 surface + ADR-0012
      tier D updated. Suite green (54 updatecheck). Ships next forge release; the app-supply task
      below follows the tag.
- [x] **Apps register `whatsnew` (bifrost + heraut)** — register the command in their tree
      (`root.AddCommand(updatecheck.WhatsNewCommand(...))`) with their repo / current / cache-path
      config. This is the ≥2-consumer proof for the new command surface (ADR-0001 bar). **Done off
      forge v0.14.0** (which folded in M11, so the apps adopted the shared hint wiring in the *same*
      pass): **heraut** bump `b36f93a` + wire `9457530`, **bifrost** bump `8e10aa1` + wire `3ddd3bf`.
      Each registers `whatsnew` via `CacheFile(<app>)` and collapses its update-hint `PostRunE` to a
      single `updatecheck.Hinter{…}.PostRun()` — deleting the hand-rolled timeout/cache-path block.
      Only bifrost's `output != "human"` gate stays app-side, via `Skip` (a run-time closure, since
      `output` isn't known when the tree is built). Tier A's hint pointer rode along on the bump (no
      code). TDD: a registration smoke test per app (`TestNewRootCmd_RegistersWhatsNew` /
      `TestRootRegistersWhatsNew`) — the app level asserts the subcommand exists; forge already owns
      the end-to-end `whatsnew` behaviour (the app wiring doesn't expose `BaseURL` to inject an
      `httptest` endpoint, so that stays a forge-level test). Both apps: build + full suite + lint
      green. **M11's app adoption is folded here** — no separate task.
- [x] **Apps supply the embedded changelog (bifrost + heraut)** — each app adds its `go:embed`-ed
      `CHANGELOG.md` to the `WhatsNewCommand` config and re-pins to the D forge release, enabling the
      offline fallback (live → cached → **embedded**). **Done off forge v0.15.0:** **heraut** bump
      `93cee93` + wire `09fe57c`, **bifrost** bump `8eeded6` + wire `8893019`. **Embed-path
      constraint:** `//go:embed` cannot reference a parent dir, but `CHANGELOG.md` is at the repo root
      while the wiring is in `internal/cmd` — so each app got a tiny **root package** (`changelog.go`,
      `package <app>`) embedding the file into a `string`, which `internal/cmd/root.go` imports and
      passes as `WhatsNewConfig.Changelog`. Chosen over threading a new `NewRootCmd` parameter
      (`NewRootCmd("dev")` has 30+ test call sites — the root-package import avoids all that churn; no
      signature change, no import cycle since the root package imports only `embed`). Both apps: build
      + full suite + lint green. Completes M10 (tier D end-to-end).

## M11 — Update-hint wiring extraction *([ADR-0005](../adr/0005-updates-via-package-managers.md))*

*The update-hint `PersistentPostRunE` block and the `<cacheDir>/<app>/update-check.json` path are
copied verbatim into every tool (bifrost, heraut, + the third). Identical mechanics + ≥2 consumers
+ stable contract → forge owns the wiring; the apps keep only their config and any app-specific gate
(bifrost suppresses the hint in non-human output). Surfaced mid-M10-wiring; app adoption rides along
with M10's "Apps register whatsnew" pass, off the same forge release.*

- [x] **forge: `CacheFile(app)` + `Hinter.PostRun()`** — `updatecheck.CacheFile(app string) string`
      derives the conventional cache path (`<userCacheDir>/<app>/update-check.json`, "" on error);
      `Hinter` gains an `OptOutEnv` field, an optional `Skip func() bool` app-gate (evaluated at run
      time, e.g. bifrost's non-human output), and a `PostRun()` method returning a cobra
      `PersistentPostRunE` that skips dev builds (`Current == "dev"`), the `OptOutEnv == "false"`
      opt-out, and when `Skip()` is true; bounds the check to 500ms and swallows errors. Keeps both
      apps' wiring an identical single `Hinter{…}.PostRun()` assignment. `WhatsNewCommand` configs
      reuse `CacheFile(app)`. ADR-0007 surface row + an ADR-0005 consequences note. TDD. **Done:**
      all in `hint.go` (`hintTimeout = 500ms`). **`Skip` added at the user's prompt** so bifrost's
      `output != "human"` gate keeps both apps' wiring identical — it *must* be a run-time closure,
      not a build-time `if`, because `output` still holds its flag default when `NewRootCmd` builds
      the tree (the user's `--output json` is parsed later). TDD: `TestCacheFile` (per-app suffix),
      `TestHinter_PostRun` (prints-when-newer / dev-skip / env-opt-out / `Skip`-gate, each skip path
      pointed at a must-not-fetch server proving no request fires). ADR-0007 surface + ADR-0005
      consequences updated. Suite green (52 updatecheck, full suite green). Ships next forge release
      (v0.14.0); the app pass (M10 "Apps register whatsnew" + the slimmed hint) follows the tag.

## M12 — `whatsnew` rendering refinements *([ADR-0012](../adr/0012-whatsnew-changelog.md) refinement)*

*`whatsnew`'s `render()` used glamour's `"auto"` style, which queries the terminal for its
background color via OSC11 and silently falls back to raw, unstyled markdown when the
terminal doesn't answer — observed in real use (heraut `whatsnew` under a pty showed 4
unanswered OSC11 queries then raw markdown). ADR-0012 also deferred a pager. Both are
revisited here; see the ADR's 2026-06-11 refinement note.*

- [x] **Style selection via `ui.HasColor`, drop `"auto"`** — `render()` picks glamour style
      `"dark"` when `ui.HasColor(w)`, else `"notty"`, with no terminal query. TDD:
      `TestGlamourStyle` (buffer with no color → `"notty"`; `CLICOLOR_FORCE=1` + `TERM` set →
      `"dark"`). Existing `TestRender` stays green (non-TTY buffer → `"notty"`, same
      observable output as before).

      **Done:** `glamourStyle(w io.Writer) string` added to `updatecheck/whatsnew.go`,
      returning `"dark"`/`"notty"` based on `ui.HasColor(w)`; `render` now calls
      `glamour.Render(md, glamourStyle(w))`. No terminal queries. `TestGlamourStyle` covers
      both branches; existing `TestRender` (non-TTY buffer) unchanged in behavior.
- [x] **Pager via `$PAGER`/`$NO_PAGER`** — when `ui.IsTTY(w)`, pipe rendered output through
      `$PAGER` (default `less`, `LESS=FRX` if `$LESS` unset, git's convention: `-F` exit if
      content fits one screen, `-R` show ANSI colors, `-X` don't clear screen on exit);
      skipped via `$NO_PAGER` or when no pager binary is found, falling back to writing
      directly to `w` on any resolution/spawn failure. New `updatecheck/pager.go`
      (`resolvePager`, `pagedOutput`), TDD via `TestResolvePager` (table-driven, fake `$PATH`
      stubs) and `TestPagedOutput_NonTTY`. No new exported surface (ADR-0007 unaffected).

      **Done:** `updatecheck/pager.go` adds `resolvePager` (env/`$PATH` resolution,
      `LESS=FRX` default) and `pagedOutput` (TTY check + spawn, passthrough
      stdout/stderr, content via stdin); `render` tries `pagedOutput` before writing
      directly. `TestResolvePager` (table-driven, fake `$PATH` stubs) and
      `TestPagedOutput_NonTTY`. Real interactive pager spawn is not unit-tested
      (consistent with `exectest.FakeBin` being a "sparingly" tool); covered by manual
      verification in Task 4.

## M13 — Signal cancellation for `cli.Run` *(ADR-0010 amendment)*

*`cli.Run` wraps `fang.Execute` but never passes `fang.WithNotifySignal`, so fang's
`signal.NotifyContext` wiring (fang v2.0.1, `fang.go` ~167) is never enabled — every family
tool's `cmd.Context()` is just `context.Background()` and never cancels on Ctrl-C/SIGTERM.
Surfaced by bifrost wanting `bifrost deploy` to abort a long artifact extraction on Ctrl-C via
`cmd.Context()`.*

- [x] **`cli.Run` cancels on SIGINT/SIGTERM** — pass `fang.WithNotifySignal(os.Interrupt,
      syscall.SIGTERM)` to `fang.Execute` (not `os.Kill`/`SIGKILL` — uncatchable, a no-op).
      `cmd.Context()` is cancelled family-wide on Ctrl-C/SIGTERM. ADR-0010 gets a short note
      (widens its scope from "wires version + theme" to "+ signal cancellation"). TDD.

      **Done:** `cli/run.go` adds `fang.WithNotifySignal(os.Interrupt, syscall.SIGTERM)`.
      `TestRun_cancelsContextOnSIGTERM` sends real `SIGTERM` to the test process (via
      `syscall.Kill(os.Getpid(), ...)`) from a goroutine and asserts `cmd.Context()` is
      canceled inside `RunE` and `Run` returns `context.Canceled` — practically testable
      since `signal.NotifyContext` intercepts the signal rather than terminating the
      process. ADR-0010 amended with a dated note (2026-06-14); signature unchanged.
- [x] **`exitcode.Interrupted = 130`** — `exitcode.Resolve` maps `errors.Is(err,
      context.Canceled)` to `130` (the `128+SIGINT` convention), so a Ctrl-C'd `RunE` that
      surfaces `context.Canceled` exits `130` without each app special-casing it. ADR-0007
      surface row updated. TDD.

      **Done:** `exitcode.go` adds `Interrupted = 130` and an `errors.Is(err,
      context.Canceled)` branch in `Resolve`, checked *after* `*ExitError` so a command
      that already classified its own cancellation keeps that code (an `ExitError` wrapping
      `context.Canceled` still resolves to its own code, not 130). ADR-0007's `exitcode`
      row updated to list `Interrupted` and cross-reference ADR-0010.

## M14 — `exitcode` summary/full-error split *([ADR-0013](../adr/0013-exitcode-summary-and-full-error.md))*

*Surfaced by heraut (built on `cli`+`ui`+`exitcode`): a `ui.Spinner`-reported step failure
printed twice — once inline by the spinner's own render, once again verbatim in fang's boxed
ERROR panel — because `ExitError.Error()` always preferred `Err` over `Message`, so there was
no way to show a short summary at the top level while keeping the full error inspectable via
`Unwrap` downstream. Generic to any tool combining `ui.Spinner` with `cli.Run`, not heraut-
specific.*

- [x] **`Error()` precedence flip + `WrapSummary(code, err, summary)`.** Verified first (grep
      across heraut + bifrost) that no existing call site sets both `Message` and `Err` on one
      `ExitError`, so the flip is behavior-preserving for every real caller today. **Done:**
      `Error()` now prefers `Message` when non-empty, else `Err.Error()`, else `""`.
      `WrapSummary` mirrors `Wrap`'s "first/innermost classification wins" rule — if `err`
      already carries a code, that code is preserved and the summary still attaches on top.
      `TestExitError_ErrTakesPrecedenceOverMessage` renamed + inverted to
      `TestExitError_MessageTakesPrecedenceOverErr` (ADR-0013 is the deliberate-change
      exception `docs/rules/testing.md` requires); a new `TestExitError_FallsBackToErrWhenMessageEmpty`
      locks the other branch. 6 new `WrapSummary` tests (nil, summary-display,
      Unwrap-reaches-base, `errors.Is` sees through a sentinel, `Resolve` uses the given code,
      already-classified preserves the inner code). All prior `Wrap`-based tests pass unchanged.
      `Wrap`/`Resolve` themselves untouched. ADR-0007's `exitcode` row updated (`WrapSummary` +
      ADR-0013). Lint + suite green. **Not in scope:** heraut wiring this into its `RunE`
      boundaries — a separate, later change on heraut's side.

## M15 — Canonical tool stack drops `cocogitto`/`git-cliff` for `heraut` *([ADR-0014](../adr/0014-heraut-replaces-cocogitto-and-git-cliff.md))*

*heraut absorbed commit-message linting (`heraut commit verify`) and changelog generation
(`internal/generators/native`) natively, dropping its own dependency on the external
`cocogitto`/`git-cliff` binaries in the process. forge's canonical `.config` had not caught up.*

- [x] **Drop `cocogitto`/`git-cliff` from forge's Tier-2 scaffolding; adopt `heraut` as a mise
      tool.** `mise/config.toml`: remove the `cocogitto`/`git-cliff` pins and the dead `cog`
      shell alias; add `"github:adaouat/heraut" = "0"`. `hk/config.pkl`: `commit-msg`'s
      `cocogitto` step becomes `heraut:commit:verify` (`heraut commit verify --file {{
      commit_msg_file }}`); new `heraut:check:config` step validates `.config/heraut.yml` via
      `heraut check config`. Delete `.config/cocogitto/config.toml`. Also bumped the
      `heraut.yml` schema pointer to v0.62.0 as part of the same pass.

      **Done:** implemented by the user directly (not TDD — pure tooling config, no Go code);
      reviewed and two bugs fixed: the new `heraut:check:config` step's glob carried a stray
      `./` prefix (`"./.config/heraut.yml"`) that never matched, corrected to
      `".config/heraut.yml"`; and `mise/config.toml` still had a `[shell_alias] cog = …`
      pointing at the deleted cocogitto config. ADR-0014 written to record the decision (was
      undocumented — `CLAUDE.md`, ADR-0001's Tier-2 list, `docs/guides/new-tool.md`,
      `docs/guides/tier2-sync.md`, and `.claude/skills/new-tool/SKILL.md` all still named
      `cocogitto` and are updated alongside it). **Deferred:** bifrost has not been migrated —
      it still runs `cocogitto`/`cog` as of this writing; that sync is a separate, later task
      per [tier2-sync.md](../guides/tier2-sync.md), not bundled here. **Not bumped:** the
      change originally also bumped `hk` 1.46→1.58, but 1.58.1 runs step commands from the
      config file's own directory instead of the repo root, breaking every step with a
      hardcoded relative path (`typos`, `yamlfmt`) whenever `.config/hk/config.pkl` itself is
      part of the diff — confirmed by bisecting the same staged diff against both hk binaries.
      `hk` stays pinned at 1.46 until that regression is understood/fixed upstream.

## M16 — `exec.CmdRunner` interactive mode

*Surfaced by a heraut bug report: `RunDir` never sets `cmd.Stdin`, so every subprocess
`CmdRunner` spawns reads from `/dev/null` unconditionally. Concretely, `git commit` with
`commit.gpgsign = true` and an unprimed `gpg-agent` invokes `pinentry-curses`, which detects
the controlling terminal but never receives the passphrase, and the commit times out
(`gpg: signing failed: Timeout`). Generalized per the report's own follow-on point: stdout/
stderr are captured into buffers rather than streamed, so a prompt written to stdout (not just
a tty-drawing tool like pinentry) would be invisible even with stdin fixed — user's call was to
close the whole class in one opt-in flag rather than stdin alone.*

- [x] **`CmdRunner.Interactive bool`** — when true, `RunDir` connects the child directly to the
      current process's stdin/stdout/stderr (`cmd.Stdin/Stdout/Stderr = os.Stdin/Stdout/Stderr`)
      instead of capturing into buffers; `Run`/`RunEnv`/`RunDir`'s returned stdout/stderr strings
      are empty in this mode. Opt-in, zero-value-`false` default — existing batch/CI callers are
      unaffected. TDD via temporary `os.Stdin`/`os.Stdout`/`os.Stderr` package-var swaps (pipes)
      around a real `sh -c` subprocess, matching the pattern already used for real-signal tests
      (`cli.TestRun_cancelsContextOnSIGTERM`). Additive field — no ADR required per ADR-0007's
      own policy (breaking changes need one; additive fields don't); update ADR-0007's `exec` row
      to name the field for completeness.

      **Done:** implemented as designed — `Interactive` short-circuits the `bytes.Buffer`
      capture path in `RunDir` for all three streams together (chosen over stdin-only, the
      report's minimal suggestion, per the user's explicit scope call: a tool that prompts via
      stdout rather than a tty, unlike pinentry, would still be invisible with stdin-only fixed).
      One new test, `TestCmdRunner_Run_interactive_streamsAllThreeDirectly`: swaps the package
      `os.Stdin`/`os.Stdout`/`os.Stderr` vars to pipes for the duration of the test, feeds the
      child's stdin, and asserts both that the returned stdout/stderr strings are empty *and*
      that the child's output reached the swapped pipes directly. `exectest.MockRunner` is
      untouched — it never spawns a real process, so the field has nothing to simulate there.
      No consumer wiring in this pass (heraut/bifrost adopt `Interactive` on their own gpgsign/
      editor call sites separately, once this ships in a tagged forge release). `go build ./...`,
      full suite, and `hk check` (golangci-lint/typos/gofmt) all green.

## M17 — ANSI-safe `man` page generation *(cli)*

*Surfaced by a heraut bug report: `heraut man`'s `.SH DESCRIPTION` contained raw ANSI escape
codes verbatim — heraut's `internal/ui/header.go` pre-renders its gold-accented ASCII-art
banner (lipgloss `.Render()`) into `cobra.Command.Long` at construction time. fang's `--help`
path launders this safely (`colorprofile.Writer` downgrades/strips ANSI based on the actual
destination), but fang's `man` RunE (`fang.go:150-159`) feeds `cmd.Root()` straight into
`mango.NewManPage` and writes to stdout with no color-profile handling at all — so whatever's
baked into `Long`/`Short`/`Example` leaks verbatim into the roff document. Generic to any tool
combining a styled banner with `cli.Run`, not heraut-specific: `cli.Run` now has three real
consumers (bifrost, heraut, hermes) and none has a settled correct pattern for a colored
banner (heraut's is the one that's broken; bifrost's is unstyled; hermes has none yet) — a
clean ADR-0001 case (identical need + stable contract + ≥2, here 3, consumers) for forge to
own the fix once rather than each app working around it.*

- [x] **`cli` disables fang's built-in `man`, registers an ANSI-safe replacement.** `Run` adds
      `fang.WithoutManpage()` and its own hidden `man` subcommand whose `RunE` temporarily
      strips ANSI from every command's `Short`/`Long`/`Example` across the whole tree (via
      `github.com/charmbracelet/x/ansi.Strip`, already an indirect dep through `colorprofile`),
      builds the man page through the same `mango.NewManPage`/`roff.NewDocument` fang used, and
      restores the original (styled) fields afterward — so `--help` is unaffected, only the man
      snapshot is guaranteed plain. Scope: `Short`/`Long`/`Example` only, matching the actual
      reproduction surface (no consumer styles flag usage text today). `mango-cobra`/`roff`
      (already indirect via fang) and `x/ansi` (already indirect via `colorprofile`) promoted to
      direct requires — no new dependency footprint. TDD: a fake cobra tree with ANSI embedded
      at root and a subcommand, asserting the generated roff carries no ESC bytes and every
      field is restored after. No `cli.Run` signature change — additive/bug-fix, no ADR needed
      per ADR-0007's own policy (mirrors M16 and M13's additive-field precedent).

      **Done:** `cli/man.go` — `manCommand()` (mirrors fang's hidden `man` command exactly,
      `Use`/`Short`/`SilenceUsage`/`DisableFlagsInUseLine`/`Hidden`/`Args` unchanged) writes via
      `cmd.OutOrStdout()` rather than fang's hardcoded `os.Stdout` (more testable, respects
      `cmd.SetOut`, no behavior change for real runs). `stripANSI(root) func()` walks the tree
      once, mutates in place, returns a restore closure run via `defer`. `run.go`'s `Run` now
      calls `cmd.AddCommand(manCommand())` before `fang.Execute`, with `fang.WithoutManpage()`
      added to the options. 2 new tests (`TestStripANSI_stripsAndRestoresWholeTree`,
      `TestManCommand_RunE_emitsANSIFreeManPage`); `go.mod` diff is exactly the three deps moving
      from `// indirect` to direct (no version changes). Verified beyond the unit tests with a
      throwaway module (`replace` to local forge) driving the real `cli.Run` end-to-end against a
      lipgloss-styled `Long` + a real subcommand + fang's own auto-added `completion`/`help`
      commands — output confirmed ANSI-free with the banner text and subcommand list intact, then
      discarded (scratch-only, never committed). Full suite (8 packages) + `hk check`
      (`go_fmt`/`typos`/`gomod_tidy`/`golangci_lint`) green. **Not in scope:** flag-usage-string
      stripping (no current consumer styles flags) and heraut/bifrost/hermes re-pinning to the
      release that carries this fix — app-side follow-ups once tagged.

## M18 — Release pipeline catch-up from heraut

*Surfaced by a 2026-10-03 review of heraut's release pipeline (goreleaser build-only + packslip)
against forge's canonical release templates. heraut's pipeline gained several hardening steps
that bifrost and hermes (whose `release.yml` files are identical but for the tool name) never
received, and one heraut breaking change silently broke every other family release workflow.*

- [x] **`heraut release --version` → `--set-version`.** heraut v0.64.0 (`bad4968`) renamed the
      override flag; `release-setup` always downloads the latest heraut, which now rejects
      `--version` ("Unknown flag: --version"). The next release of forge, bifrost and hermes fails
      at the `Release` step. Fix forge's own `release.yml`, the `goreleaser.sample.yml`/
      `distribution.md` mentions, and the same line in bifrost's and hermes's `release.yml` and
      `.goreleaser.yml` comments.

      **Done:** pure rename, one line per file: forge's `release.yml`, `goreleaser.sample.yml`
      and `distribution.md`; bifrost's and hermes's `release.yml` + `.goreleaser.yml` comment
      (committed in each app's own repo). Verified against heraut v0.72.0: `--version` errors
      with "Unknown flag", `--set-version` and `--regenerate-changelog` are both accepted;
      `actionlint` green in all three repos. No release was run to prove it end-to-end — the
      next release of each repo is the real check. `release-setup` needed no change (it only
      calls `heraut version next`). Other release-pipeline drift is deliberately left to the
      next M18 task.
- [x] **Port heraut's release hardening into the canonical template.** Update
      `goreleaser.sample.yml`, `distribution.md` and the `new-tool` skill's release section with:
      packslip signing (`jdx/packslip`, `upload: false`, run *before* `heraut release` because the
      release is immutable) and the `packslip:adaouat/<tool>` mise install channel; per-binary
      SBOMs (with the mise-trust env passthrough syft needs); the `homebrew` tar.gz archive carrying
      static completions/man pages into the cask (plus the matching `release.assets` globs); the
      cask's Gatekeeper quarantine-strip hook (a judgment call — it bypasses a macOS check); and
      `GITHUB_TOKEN` on the `Preflight check`/`Release` steps (heraut's PR attribution reads it,
      not `GH_TOKEN`). Move heraut's manual-version normalization (`heraut version next
      --set-version`) into `release-setup` itself. Fix `distribution.md`'s stale status (bifrost
      is build-only/heraut-owned, not self-release) and the apps' "forge ADR-0018" comments
      (that ADR is heraut's). App adoption (bifrost, hermes) follows as their own changes.

      **Done:** four forge commits. `release-setup` now runs a manual override through `heraut
      version next --set-version` (checked against heraut v0.72.0: `0.20.0`/`v0.20.0` →
      `v0.20.0`; it only fixes the prefix — v0.72.0 still accepts non-SemVer input such as
      `garbage`, so it is not a validator). `goreleaser.sample.yml` is now the build-only form
      (`release.disable`, cask `url.template` + `ids: [homebrew]`, SBOMs, completions/man-page
      archive, Gatekeeper hook *commented out* as a per-tool opt-in rather than a default);
      validated with a goreleaser 2.18.2 `--snapshot` run against hermes, which also surfaced
      that the archive's `LICENSE.md` must exist (hermes has none) — documented in the sample
      and the skill. `distribution.md` rewritten: ownership status corrected, a new ordered
      "release workflow" section (packslip snippet pinned to v1.4.0 for the musl fix, the
      goreleaser ≥ 2.18.2 floor, `GITHUB_TOKEN`), the full `release.assets` list, and the
      `packslip:` mise channel. The `new-tool` skill's release section follows, and its
      `.gitignore` gains `/completions` + `/manpages`. The "forge ADR-0018" comments were fixed
      in bifrost and hermes. **Deviation:** no release `.yml` template was added — the skill
      still points at heraut's workflow minus its heraut-only steps, pending the decision below.
- [x] **bifrost + hermes adopt the release hardening.** In each app: packslip step, SBOMs (+
      pinned `syft`), the `homebrew` archive/cask completions + man page, `GITHUB_TOKEN` on
      preflight/release, the expanded `release.assets`, `release-setup` re-pinned to the forge
      tag that carries the normalization, and the Gatekeeper hook decision. hermes needs a
      `LICENSE.md` first. heraut separately: drop its own `Normalize version override` step,
      bump packslip to v1.4.0 and goreleaser to 2.18.2.

      **Done:** bifrost `25f80c6`; hermes `b6ac56e` (MIT `LICENSE.md`, copied from heraut) +
      `bff74a5`; heraut `5a04898` (goreleaser 2.18.2, packslip v1.4.0). Each app's
      `.goreleaser.yml` is now the forge sample filled in, with `syft = "1.54"` pinned + locked.
      Gatekeeper hook: **enabled in both** (user decision — family-consistent with heraut).
      hermes stays macOS-only, so its builds, packslip `artifacts` and `release.assets` cover
      only the two darwin targets. Validated per app with a goreleaser 2.18.2 `--snapshot` run
      (SBOMs via syft, tar.gz archives with LICENSE/completions/man page, cask with completions,
      man page and the hook; man page ANSI-free) and `actionlint`; no real release was run.
      **Deferred:** the `release-setup` re-pin (and, with it, dropping heraut's own normalize
      step) needs a published forge tag — tracked below.
- [x] **Re-pin `release-setup` once forge is tagged.** After the forge release that carries
      `95af0f3` (override normalization) is tagged and pushed: bump the `release-setup` SHA in
      bifrost, hermes and heraut (all on `66461c2` / v0.7.2), then drop heraut's own `Normalize
      version override` step. Bump their `actions/checkout` to v7 at the same time.

      **Done:** folded into the apps-adopt task below — all three apps now pin forge v0.19.2
      (`c9e88f2`), heraut's normalize step is gone, checkout is v7 everywhere.
- [x] **Decide: share the build-only release workflow.** bifrost's and hermes's `release.yml` are
      identical modulo the tool name; only heraut adds Docker and Pkl packaging. Evaluate a
      reusable workflow (as ADR-0006 did for `go-ci.yml`) or a canonical template file, which
      revisits ADR-0009's prelude-only scope — needs a new ADR before any code.

      **Done:** [ADR-0015](../adr/0015-shared-release-build-and-publish.md), accepted 2026-10-04 —
      two more composite actions, `release-build` and `release-publish`, after `release-setup`.
      The reusable-workflow option was ruled out on evidence, not preference: packslip run in a
      reusable workflow hosted in another repo signs as that repo's workflow, fails its own
      verification and is refused by consumers (packslip *Publishing* docs, spec "Reusable
      workflows"); composite actions keep the app's `release.yml` as the signer. A template file
      was rejected as the same drift M18 had just paid for. Implementation is tracked below.
- [x] **`release-build` composite action** ([ADR-0015](../adr/0015-shared-release-build-and-publish.md)).
      goreleaser build (exact version owned here) → collect → attest → packslip, input `app`;
      packslip artifacts derived from `dist/artifacts.json` `Binary` entries. Validate the
      artifacts.json derivation against real snapshot output for a multi-OS (bifrost) and a
      macOS-only (hermes) tool before wiring any app.

      **Done:** `.github/actions/release-build/action.yml`. Inputs `app` + `github-token`;
      output `artifacts` (the collected dist/ paths). Pins: goreleaser-action v7.2.3 running
      goreleaser 2.18.2, actions/attest v4.2.2 (both exact tags, newer than the apps' `# v7` /
      `# v4` pins), packslip v1.4.0. The collect step selects `Binary` entries named `<app>_*`
      and feeds the same list to packslip, so no per-app artifact list remains; it fails with
      an explicit error when none match (a wrong `app`). Validated by running the step's exact
      script against the bifrost (5 binaries) and hermes (2, darwin-only) snapshot outputs and a
      wrong-name case, then `packslip create` v1.4.0 (throwaway local key, unlogged) over both
      lists: all accepted, Linux builds recorded with no libc (the musl fix). **Not
      validated:** the action has not run in GitHub Actions — forge's own release builds no
      binaries, so the first app release on it is the end-to-end test (apps-adopt task).
      Docs (`distribution.md`, `new-tool`) are updated with `release-publish`, so they describe
      the finished pair once.
- [x] **`release-publish` composite action** (ADR-0015). Preflight → `heraut release
      --set-version` (`GH_TOKEN` + `GITHUB_TOKEN`) → cask push; inputs `app`, `github-token`,
      `homebrew-tap-token` (optional), `regenerate-changelog`, `heraut-bin` (default `heraut`).
      Update `distribution.md` and the `new-tool` skill to "call the three actions".

      **Done:** `.github/actions/release-publish/action.yml`, inputs as planned. The cask push
      fails loudly when a token is given but `dist/homebrew/Casks/<app>.rb` is missing, and
      clones into `$RUNNER_TEMP` instead of `/tmp`; `install -D` (GNU-only) became `mkdir -p` +
      `cp`. Validated by running the steps' scripts locally under `bash -eo pipefail` (GitHub's
      `shell: bash`): a fake heraut binary for the release args with and without
      `--regenerate-changelog`, and a local bare repo standing in for the tap for no-token skip,
      missing cask, first push, unchanged and changed cask. **Deviation:** forge's own
      `release.yml` now calls `release-publish` (`app: forge`, no tap token), so preflight and
      `heraut release` go through the shared action on every forge release — ADR-0015's
      consequences said forge would use neither action and were amended. Dropped the explicit
      `GITHUB_REPOSITORY` env (GitHub sets it by default). `distribution.md` now documents the
      three actions with a sample job instead of the inline steps, and the `new-tool` skill
      points at it.
- [x] **Apps adopt the release actions.** Once forge is tagged with both actions: bifrost and
      hermes replace their inline build/publish steps; heraut keeps Pkl packaging + the version
      sanity check between the two and passes `heraut-bin`. Folds in the pending `release-setup`
      re-pin above. Each app's next release is the end-to-end check.

      **Done:** bifrost `b7032a8`, hermes `7a28792`, heraut `0cbd8ce` — all three actions pinned
      to forge v0.19.2 (`c9e88f2`), checkout v7. bifrost/hermes jobs are now checkout + the three
      actions (−73/+15 lines each). heraut keeps its Pkl packaging and version sanity check
      between `release-build` and `release-publish`, sets `FRESH_BIN` in a one-line step (the old
      collect step did it) and passes it as `heraut-bin`; its job output `tag` is now
      release-setup's (already normalized), and its Docker jobs only got the checkout bump.
      **Found on the way:** hermes set `HERMES_CHECK_UPDATE`, which never silenced the update
      check of the binary the job actually runs (heraut) — fixed to `HERAUT_CHECK_UPDATE`; forge's
      `distribution.md` sample and the `new-tool` skill had the same `<APP>_CHECK_UPDATE` mistake
      and were corrected. forge v0.19.2's own release already ran `release-publish` green;
      `release-build` and the manual-override path are proven only by each app's next release.

## M19 — `config` expands a leading `~` *([ADR-0016](../adr/0016-config-resolver-expands-home.md))*

*Surfaced by a consumer CLI: `<APP>_FILE = "~/.config/<app>.yml"` set as a quoted value (a mise
`[env]` entry; a `.env` file or a launchd plist behave the same) reaches the process with a
literal `~`, because only a shell expands it, and only when unquoted. `Resolver.Resolve`
returned the value untouched, so the tool opened the relative path `~/...` and failed with
`no such file or directory`. Every consumer of `Resolver` (heraut's `HERAUT_FILE`, bifrost's
`BIFROST_FILE`) has the same defect.*

- [x] **`ExpandHome` + `Resolve` expands both inputs.** New exported `config.ExpandHome(path
      string) string`: `~` and `~/...` → the user's home directory; anything else (`~user/x`,
      `~name.yml`, a `~` mid-path, absolute, relative, empty) returned as is; no determinable home
      → unchanged. `Resolve` expands `explicit` and the path it returns (covering `<APP>_FILE`);
      `Source` unchanged. `Label`/`InitDest`/`Load`/`Decode` untouched.

      **Done:** `Resolve` is now a thin wrapper, `ExpandHome` around the unchanged precedence logic
      (moved to an unexported `resolve`). Tests first: a 9-row `TestExpandHome` table, plus the
      no-home case (`HOME=""`), and `TestResolve_ExpandsHome` (flag → `FromFlag`, env →
      `FromEnv`, env with surrounding whitespace, which proves trimming happens before expansion)
      plus `TestResolve_NoHomeLeavesTildeUnchanged`. A no-op stub showed exactly the six
      expansion rows failing before the real implementation. Every existing test row unchanged;
      `config` is at 100 % statement coverage. Classified per ADR-0007 as additive (`ExpandHome`)
      plus a documented-behaviour change (`Resolve`), so recorded in
      [ADR-0016](../adr/0016-config-resolver-expands-home.md), and ADR-0007's `config` row
      updated. Consumers need no code change, only the forge bump. **Found on the way, not in
      scope:** bifrost's `ResolveInitDest` reads `BIFROST_FILE` directly (no expansion for
      `bifrost init`), and bifrost's own SSH `expandHome` could later reuse `ExpandHome`. Both
      are bifrost-side follow-ups.

## M20 — `release-build` on private repositories *([ADR-0017](../adr/0017-release-build-private-repositories.md), amends ADR-0015)*

*A private tool on the free plan cannot release through `release-build`: artifact attestations in
private repositories need GitHub Enterprise Cloud, so `actions/attest` and packslip's own attest
sub-step fail and block the release. packslip's manifest signing would itself succeed, but it
always uses the public Sigstore instance, so it would publish the private repository's workflow
identity to the public Rekor log.*

- [x] **Skip attestation and packslip unless the caller is public.** Both steps gated on
      `github.event.repository.visibility == 'public'` (the rule `actions/attest` uses), a
      `::notice::` step when skipped; build, collect (`artifacts` output), checksums and SBOMs
      unchanged. Public callers unchanged. `distribution.md` gains a *Private repositories*
      section.

      **Done:** the facts were confirmed before any design, from the pinned sources: the attest
      README (Enterprise Cloud required), `actions/attest`'s `src/main.ts` (visibility rule,
      fail-safe to private), packslip's `action.yml` (its own `attest: true` default runs
      `attest-build-provenance`) and `src/sigstore.rs` (always public Fulcio/Rekor, hence the
      disclosure risk). The presence of `repository.visibility` under `workflow_dispatch` was
      proven by heraut's 2026-10-04 release log ("Public Good Sigstore instance").
      **Deviation from the brief:** no `attest` input. A forced `true` fails without Enterprise
      Cloud and leaks through packslip even with it, and a forced `false` has no use, so the
      skip is derived (ADR-0017 records why this keeps ADR-0015's no-toggles rule). Validated
      offline only: `hk check`, and actionlint over a scratch workflow calling the action locally
      (plus a negative check that it reads the action's inputs); `act` is not installed. The
      first real run is a private tool's release. `release-setup`/`release-publish` need no
      change. The guide documents `pull-requests: read` for heraut's PR attribution, the lenient
      asset glob, the `github:` install and the silent update hint; the `new-tool` skill points at
      it. **Not changed:** the duplicate attestation on public releases (over `checksums.txt` and
      per binary by packslip).

## M21 — `cli.Run` renders error text verbatim *(cli)*

*Surfaced by heraut's end-to-end suite (heraut T357): fang's default `ErrorText` style runs the
first whitespace-delimited word of every error through `cases.Title`, so a message that starts with
a flag or a tag is rewritten (`--pre-release …` → `--Pre-Release …`, `v1.4.0-beta.1 …` →
`V1.4.0-Beta.1 …`). Every tool built on `cli.Run` has the defect.*

- [x] **Capitalise only a plain leading word.** `cli.Run` passes `fang.WithErrorHandler`: it
      replaces the error text's transform so the first word is capitalised only when it consists of
      letters alone (`unknown flag:` → `Unknown flag:`); a first word containing a digit, `-`, `.`,
      `_`, `/` or `+` is left untouched. The rest of the message and the usage-error hint are
      fang's own.

      **Done:** `cli/errors.go` (`errorHandler` + `capitalizeLeadingWord`) wired in `run.go`. The
      test drives `Run` end to end with a buffer as stderr, which takes fang's styled branch, and
      strips ANSI before comparing; written first, it failed on exactly the four identifier rows
      (leading flag, tag, hyphenated word, config key) while the plain-word rows already passed.
      A first word ending in `:`/`,`/`;`/`.` still counts as plain (`error:` → `Error:`). Recorded
      as an [ADR-0010](../adr/0010-cli-framework-foundation.md) amendment; no signature change, so
      consumers only need the forge bump. Not released or tagged here.

## M22 — `goreleaser check` in the shared CI *([ADR-0006](../adr/0006-shared-ci-reusable-workflow.md) amendment)*

*Surfaced while rolling goreleaser 2.19.0 (cask `install_steps`) across the family, 2026-10-24.
Only heraut and bifrost validate `.goreleaser.yml` in CI, through a per-app `goreleaser check` step
that gets its binary from a `goreleaser` entry in the app's mise config. hermes and skedda have
neither, so a broken config there only surfaces at release time. The version also lives in two
places (the app's mise pin and `release-build`'s action pin) and can drift apart.*

- [x] **Add a `goreleaser check` job to `go-ci.yml`.** A job in the reusable workflow, skipped when
      the caller has no `.goreleaser.yml`, running the goreleaser version `release-build` pins (one
      source of truth). `go-ci.yml`'s `mise-action` installs the *caller's* tools, so the job must
      install goreleaser itself (e.g. `goreleaser-action` with `args: check`) rather than rely on
      the apps' mise entry. Decide whether the version is hardcoded in both files or shared, and
      record it as an ADR-0006 amendment before any code (it changes what `go-ci.yml` runs for
      every caller). Tests: `actionlint` and a scratch caller workflow, with and without a
      `.goreleaser.yml`.

      **Done:** a `goreleaser` job in `go-ci.yml` (checkout, detect `.goreleaser.yml`/`.yaml`, then
      `goreleaser-action` v7.2.3 `args: check` on 2.19.0), recorded as an ADR-0006 amendment. The
      version is hardcoded in both `go-ci.yml` and `release-build` with a "keep in step" comment
      in each — one repo, adjacent files, so no shared mechanism (YAGNI). No new input: presence
      of the file decides. `goreleaser check` passes on depth-1 clones of heraut, bifrost, hermes
      and skedda, so no `fetch-depth: 0`. Validated offline only: `actionlint` and the detect
      script against forge (skips) and heraut/hermes (found); the job has not run in GitHub
      Actions — the apps-adopt task is the first real run. `docs/guides/new-tool.md` updated.
- [x] **Apps adopt.** After the forge tag: bump the `go-ci.yml` SHA in bifrost, heraut, hermes and
      skedda; remove the `goreleaser` entry from heraut's and bifrost's mise config and lock, and
      their own `Check GoReleaser config` CI step; confirm the check runs green in all four. hermes
      and skedda gain the check for free. Mind that heraut's and bifrost's local `goreleaser
      check` / `--snapshot` workflow then needs the tool installed another way (docs note, or keep
      the mise entry for local use only); decide that with the user.

      **Done:** all four apps pin forge v0.19.7 (`5faab04`) in `ci.yml` and `release.yml`;
      heraut's and bifrost's `Check GoReleaser config` steps are gone, and the `goreleaser` entry
      is dropped from their mise config and lock (user decision: forge's pin is the only one, no
      local copy to drift). Local use is `mise x goreleaser@2.19.0 -- goreleaser check`, noted in
      heraut's `CLAUDE.md`. Validated with `actionlint` only; the shared job's first real run is
      each app's next push, including forge's own skip path (no `.goreleaser.yml`).

## M23 — SBOMs to BSI TR-03183-2 in `release-build` *([ADR-0018](../adr/0018-release-build-owns-the-sboms.md), amends ADR-0015)*

*Surfaced by scoring heraut v0.82.1's SBOM with sbomqs (demo.interlynk.io), 2026-11-02: 3.3/10
against BSI TR-03183-2 v2.1, the usual EU CRA yardstick. Each app's goreleaser runs syft at its
default SPDX 2.3, which BSI v2.1 does not accept. The SBOM names no supplier, its top-level
component is the binary file versioned by its sha256, and the main module carries a Go
pseudo-version, because the build precedes the tag. A jq prototype over syft's CycloneDX 1.6
output scored 9.4/10. The prototype and its input are in [`docs/plans/m23-sbom/`](../plans/m23-sbom/):
`enrich.jq` (invocation in its header) and `syft-cyclonedx.json` (syft 1.52.0, CycloneDX 1.6, a local
darwin/arm64 build of heraut, so its main module carries a pseudo-version). Start from them; the
fixture becomes the filter's test input.*

**Deferred (2026-11-06).** The design is not settled, so neither task is started and ADR-0018 stays
Proposed. Open points from the review of the prototype: the derived supplier and `vcs` URLs for
vanity module paths are unchecked approximations; `concluded` licences are syft's scan relabelled;
generators that read `go.mod` (e.g. cyclonedx-gomod) were not evaluated; the prototype hardcodes
heraut's name, owner and licence and mishandles `stdlib`; and releases are immutable, so the step
needs a CI dry run before it can be trusted. Revisit when a better approach is found; the task is
also too large for one pass and would need splitting first.

- [ ] **`release-build` generates, enriches and checksums the SBOMs.** One step after *Collect
      release binaries* and before *Attest build provenance*. It installs a pinned syft and writes
      `dist/<asset>.sbom.json` as CycloneDX 1.6 for each collected binary, with module-cache
      licence search on. It then applies a jq filter shipped with the action, as ADR-0018 lays
      out:
      - the owner as author and supplier;
      - `<app>@$VERSION` as the primary component, with the licence, the release download URL
        and SHA-512, and the BSI properties;
      - for each Go module: supplier, `vcs` and proxy `distribution` URLs, the module zip's
        SHA-512 from the cache, licences marked declared and concluded, and the BSI properties.

      Last, it replaces or appends each SBOM's line in `dist/checksums.txt`. No new input.
      Tests first:
      - a fixture test of the filter over a recorded syft SBOM, checking the exact output;
      - a missing module zip gets no hash and a notice;
      - the checksum line is replaced when goreleaser wrote one and appended otherwise;
      - `sbomqs score --profile bsi-v2.1` on the fixture output is at least 9.0.

      Mutation-check the filter. Validate the step with `actionlint` and a scratch caller. Update
      `distribution.md` and `goreleaser.sample.yml` (no `sboms:` block, no syft pin) and the
      `new-tool` skill. Flip ADR-0018 to Accepted and add its pointer to ADR-0015's status line.
- [ ] **Apps adopt.** After the forge tag: bump the `release-build` SHA in bifrost, heraut, hermes
      and skedda. Drop their `sboms:` block (and its mise-shim `env:`) and their syft entry in the
      mise config and lock. Confirm that `release.assets` still matches `dist/*.sbom.json`; the
      Windows SBOM is now named `<asset>.sbom.json`. heraut's roadmap T322 note gets a pointer
      here. The first release of each app is the real run: score one of its SBOMs with sbomqs
      and record the result.

## M24 — Two UI fixes requested by heraut *(cli, ui)*

*Requested by heraut's roadmap, Phase 92 (T488, T489). Both are small and additive for consumers.*

- [x] **`cli.Run` error panels no longer end with a double period** (heraut T488). fang's
      `DefaultErrorHandler` renders `err.Error()+"."` unconditionally, so a message that already
      ends with a period reads `…(there is no version to promote)..`. The period is added only
      when the message does not already end with `.`, `!`, `?` or `…`; the leading-word
      capitalisation stays. On a multi-line message the period goes after the last line. A message
      ending in a command (`… --force`) still gets a period: forge does not detect commands.
      Tests first: messages ending in `.`, `)`, `!`, plain text, and a multi-line message.

      **Done:** `dropRedundantPeriod` in `cli/errors.go`, chained after `capitalizeLeadingWord` in the
      handler's transform. fang appends the period before the style's transform runs, and lipgloss
      hands the transform the whole string, so the period it sees last is the appended one even on a
      multi-line message; no replacement of fang's layout was needed. The nine-row end-to-end test
      (plain, `)`, `.`, `!`, `?`, `…`, trailing `--force`, multi-line, multi-line ending in `.`)
      failed on exactly the four terminator rows and the multi-line one before the change. Recorded
      as an [ADR-0010](../adr/0010-cli-framework-foundation.md) amendment; no signature change, so
      consumers only need the forge bump. Not released or tagged here.
- [x] **`ui.Result.Warnings` renders spinner sub-lines as warnings** (heraut T489). `Result.Subs`
      lines always render with `Success` (`✓`), so a warning such as "remote enrichment
      unavailable" reads as a success. Add `Result.Warnings []string`, printed after `Subs` with
      `ui.Warn` (`!`) at the same indentation, in human and plain modes. `Subs` is unchanged.
      Tests first: `Subs` only, `Warnings` only, both, with and without colour.

      **Done:** `Result.Warnings` in `ui/spinner.go`, rendered by `Spinner.Run` after `Subs` with
      `Warn` and the same five-space indent; `Subs` and every existing caller are unchanged. Plain
      and human modes share the render path (the spinner only animates on a TTY), so one table
      covers `Subs` only, `Warnings` only, both in order, and plain mode; a second test forces
      colour with `CLICOLOR_FORCE` and compares each line to `ui.Success`/`ui.Warn` output. It was
      red as a compile error (no such field) before the change. A failed task still prints no
      sub-lines, so `Warnings` only appear on success, as `Subs` do. Additive, so no ADR; consumers
      only need the forge bump. Not released or tagged here.

## M25 — `release-setup` strips commit rules for the bootstrap heraut *(actions)*

*heraut's Release run failed on main, 2026-11-13: `Config: line 20: unknown key "is_breaking" in
commits.rules[2]; line 21: unknown key "refuse" in commits.rules[2].` `release-setup` resolves the
version with the latest released heraut (v1.0.1), which parses its config strictly and predates the
`commits.rules` keys `is_breaking`, `refuse`, `except_types`, `except_scopes`, `tickets` and the
`commits.tickets[].name` key. Only `release` was stripped; `--set-version` does not help, since the
config is loaded either way.*

- [x] **Strip `commits.rules` and `commits.tickets` before `heraut version next`.** The yq expression
      becomes `del(.release) | del(.commits.rules) | del(.commits.tickets)`; the rest of `commits`
      (e.g. `types`) is kept. The comment says why each block goes. Nothing else in the action
      changes.

      **Done:** verified offline with yq 4.47.2 and the released heraut v1.0.1 (darwin/arm64) in a
      temp repo with one commit after a `v1.0.0` tag, on three synthetic configs: a `commits` block
      with rules (using every newer key) and tickets, one with only `types`, and none at all. The
      expression removes exactly those two keys and is a no-op on the other two. With the old
      strip, the first fixture and heraut's own config exit 2 with the CI error; with the new one,
      all resolve (`v1.1.0`, and `v2.0.0` with `--set-version`). `actionlint` and `hk check` pass.
      The real run is heraut's next release after the forge tag and its `release-setup` SHA bump.
      Not released or tagged here.

## M26 — `release-build` signs and notarizes macOS binaries *([ADR-0019](../adr/0019-release-build-signs-and-notarizes-macos.md), amends ADR-0015)*

*The owner joined the Apple Developer Program, 2026-12-04. No tool's darwin binaries are signed, so
Gatekeeper blocks or hangs a quarantined copy. heraut's cask strips `com.apple.quarantine` to work
around it, each README carries a Gatekeeper caveat, and casks cannot run the binary at install time
(heraut T321). One Developer ID Application certificate and one App Store Connect team API key
serve the whole family, through goreleaser's OSS `notarize.macos` (quill, runs on Linux).*

**Prerequisite (the owner, outside the repos):** create the Developer ID Application certificate
and export it with its key as a `.p12`; create a team API key in App Store Connect (Users and
Access → Integrations); store `MACOS_SIGN_P12` (base64), `MACOS_SIGN_PASSWORD`,
`MACOS_NOTARY_ISSUER_ID`, `MACOS_NOTARY_KEY_ID` and `MACOS_NOTARY_KEY` (base64 of the `.p8`) as
`adaouat` organization secrets.

- [x] **`release-build` passes the signing secrets to goreleaser.** Five optional inputs
      (`macos-sign-p12`, `macos-sign-password`, `macos-notary-issuer-id`, `macos-notary-key-id`,
      `macos-notary-key`) exported to the goreleaser step as `MACOS_SIGN_P12` etc. A step before the
      build fails unless the five are all set or all empty. goreleaser is installed by
      `goreleaser-action` (`install-only`) and run with its log kept; when signing, the release
      fails unless every darwin binary in `dist/artifacts.json` logged `notarized` (a timeout
      only logs in goreleaser). When unsigned, a `::warning::` if there are darwin binaries.
      `goreleaser.sample.yml` gains the `notarize.macos` block (enabled only when
      `MACOS_SIGN_P12` is non-empty, `wait: true`, `timeout: 10m`) and drops the commented-out
      quarantine hook. `distribution.md` (job example,
      Gatekeeper note) and the `new-tool` skill updated. Tests: the all-or-none guard over its
      cases; the notarization check over fixture logs (all notarized, with ANSI colour, a timeout,
      still pending, a path prefix, no darwin binary, a reworded line) and over a real unsigned
      log; a snapshot build of a scratch Go module with the sample's block, showing it skipped
      with no `MACOS_SIGN_P12` and attempted with one; `actionlint` with a scratch caller;
      `goreleaser check` on the sample. Flip ADR-0019 to Accepted and add its pointer to
      ADR-0015's status line.

      **Done:** facts checked in goreleaser v2.20.3's source before any design: `notarize.macos`
      is OSS and runs in the build stage, before archives, SBOMs and checksums; quill sets the
      hardened runtime and Apple's timestamp server; the signing identifier is the binary's file
      name and cannot be set, so the `dev.adaouat.<tool>` idea was dropped. **Added mid-task, at
      the user's request:** a release fails unless every darwin binary is confirmed notarized,
      because goreleaser only logs a timeout. That needed goreleaser run in a plain step
      (`goreleaser-action` now only installs it) so its log can be read; the check requires the
      success line per path, so a reworded line fails closed. The timeout stays at goreleaser's
      10m default. Both step scripts were tested by extracting them from `action.yml` with yq:
      the guard over 6 input combinations and the check over 7 fixture logs, each red before
      the step existed, plus a mutation that let partial sets or missing lines through (4
      failures each). The check also fails, as it should, over a real unsigned goreleaser log.
      The sample's block was tested by snapshot builds of a scratch module: skipped with the
      variables unset or empty, attempted (and failing on a fake `.p12`) when set. Validated
      offline only (`actionlint`, `goreleaser check`, `hk check`); no real `notarized` line has
      been seen yet, so the first signed release is the real run.
- [ ] **Apps adopt.** After the forge tag, in bifrost, heraut and hermes: bump the
      `release-build` SHA and pass the five secrets (organization secrets, which private
      repositories on this plan do not get: a private tool stays unsigned, by choice); add the `notarize.macos` block to
      `.goreleaser.yml` with the app's build id. heraut drops its cask quarantine hook. Each README
      drops its Gatekeeper caveat. The first release of each is the real run:
      `spctl --assess --type execute -vv` on a browser-downloaded darwin binary must report
      `source=Notarized Developer ID`, and a cask install must run with no prompt. heraut's
      roadmap gets a pointer here for revisiting T321.

## Explicitly NOT on this roadmap

Per ADR-0001 Tier 3: config **schemas** and **merge semantics**, bifrost's hook runner and
atomic strategy, heraut's pipeline / generators / platforms / versioning. If a future need
makes one of these genuinely shared, it earns its own ADR first — it does not get bolted on
here.
