# Architecture Decision Records

ADRs document significant architectural choices: what was decided, why, and what trade-offs were accepted.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-shared-core-module.md) | Extract the shared `forge` module | Accepted |
| [0002](0002-exec-runner-working-directory.md) | `exec.Runner` gains a working-directory method | Accepted |
| [0003](0003-shared-exit-code-vocabulary.md) | Shared exit-code vocabulary | Accepted |
| [0004](0004-ui-spinner-task-runner.md) | `ui.Spinner` task runner | Accepted |
| [0005](0005-updates-via-package-managers.md) | Updates via package managers, not binary self-replacement | Accepted |
| [0006](0006-shared-ci-reusable-workflow.md) | Shared lint/test CI via a reusable workflow in forge | Accepted |
| [0007](0007-public-api-surface-and-stability.md) | Public API surface and stability contract | Accepted |
| [0008](0008-ui-theme-palette.md) | Family UI theme: shared palette, per-tool accent | Accepted |
| [0009](0009-release-setup-composite-action.md) | Shared release setup via a composite action | Accepted |
| [0010](0010-cli-framework-foundation.md) | forge is the CLI framework foundation | Accepted |
| [0011](0011-logging-foundation.md) | Logging foundation: `slog` API, `charmbracelet/log` handler | Accepted |
| [0012](0012-whatsnew-changelog.md) | `whatsnew`: in-terminal changelog after the update check | Accepted |
| [0013](0013-exitcode-summary-and-full-error.md) | `exitcode.ExitError` summary/full-error split | Accepted |
| [0014](0014-heraut-replaces-cocogitto-and-git-cliff.md) | `heraut` replaces `cocogitto`/`git-cliff` in the canonical tool stack | Accepted |
| [0015](0015-shared-release-build-and-publish.md) | Shared release build and publish via composite actions | Accepted (amended by 0017, 0019) |
| [0016](0016-config-resolver-expands-home.md) | `config.Resolver` expands a leading `~` | Accepted |
| [0017](0017-release-build-private-repositories.md) | `release-build` skips provenance in private repositories | Accepted |
| [0018](0018-release-build-owns-the-sboms.md) | `release-build` generates CycloneDX SBOMs to BSI TR-03183-2 | Proposed |
| [0019](0019-release-build-signs-and-notarizes-macos.md) | `release-build` signs and notarizes the macOS binaries | Accepted |
