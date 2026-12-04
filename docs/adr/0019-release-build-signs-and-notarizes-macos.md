# ADR-0019 — `release-build` signs and notarizes the macOS binaries

**Status:** Accepted (amends [ADR-0015](0015-shared-release-build-and-publish.md))
**Date:** 2026-12-04

## Context

No tool's macOS binaries are signed. A binary downloaded through a browser, or installed with
the Homebrew cask, carries `com.apple.quarantine`, and Gatekeeper then blocks it or hangs on its
first run. Three workarounds exist because of this:

- heraut's cask carries a post-install hook that strips the quarantine attribute, which bypasses
  a macOS security check. The goreleaser sample offers the same hook, commented out, to every
  other tool.
- The README of each tool warns about Gatekeeper on the "Prebuilt binary" install path.
- Casks cannot use `generate_completions_from_executable`, because running an unsigned binary
  at install time hangs (heraut T321). The static `completions:` and `manpages:` fields are used
  instead.

The owner now has an Apple Developer Program membership, so the binaries can be signed with a
**Developer ID Application** certificate and notarized by Apple.

Facts checked against goreleaser v2.20.3, the version `release-build` pins:

- `notarize.macos` is in OSS goreleaser (`internal/pipe/notary`). It uses quill as a library,
  so it runs on the `ubuntu-latest` release runners and needs no macOS runner, keychain or
  `xcrun`. `notarize.macos_native` is Pro-only and macOS-only.
- It runs in the build stage, after `build` and before `archive`, `sbom` and `checksums`. The
  raw binary, the `homebrew` archive, the SBOMs, `checksums.txt` and therefore the attestation
  and the packslip manifest all cover the **signed** file.
- quill sets the hardened-runtime flag and uses Apple's timestamp server, as notarization
  requires. The signing identifier is the binary's file name (`heraut`); goreleaser cannot set
  another one. A CLI needs no reverse-DNS bundle identifier, so this is accepted.
- `sign` without the three `notarize` values signs and skips notarization **silently** (an
  info log). A rejected or invalid submission fails the build. A submission still pending when
  `timeout` runs out (10 min by default, 20 min at most) only logs, and the release goes on.
- Notarization of a bare Mach-O binary cannot be stapled. Gatekeeper fetches the ticket online
  on the first run of a quarantined copy. A first run offline can still warn.

## Decision

1. **One certificate and one API key for the whole family.** A Developer ID certificate
   identifies the publisher (the Apple team), not a product. Every tool is signed with the same
   certificate and notarized with the same App Store Connect team API key. The five values are
   stored **once**, as `adaouat` organization secrets: `MACOS_SIGN_P12` (base64 of the `.p12`
   that holds the certificate and its private key), `MACOS_SIGN_PASSWORD`,
   `MACOS_NOTARY_ISSUER_ID`, `MACOS_NOTARY_KEY_ID` and `MACOS_NOTARY_KEY` (base64 of the `.p8`).
2. **`release-build` takes the five values as optional inputs** of the same names in kebab-case
   (`macos-sign-p12`, …) and exports them to the goreleaser step under the names above. A
   composite action cannot read secrets itself, so the caller passes them.
3. **Signing is derived from the inputs, not toggled.** As in ADR-0017, there is no
   `sign: true|false` input:
   - All five empty: goreleaser builds unsigned, as today, and the action logs a `::warning::`
     when the build produced darwin binaries.
   - All five set: goreleaser signs and notarizes.
   - Any other combination fails the action **before** the build, so that a missing notary
     secret can never ship a signed but un-notarized binary.
4. **The goreleaser config stays in each app.** OSS goreleaser has no remote include, so each
   app's `.goreleaser.yml` gets a `notarize.macos` block copied from `goreleaser.sample.yml`:
   `enabled` only when `MACOS_SIGN_P12` is non-empty, `ids` set to the app's build id,
   `wait: true` and `timeout: 10m` (goreleaser's default). Without the secrets (a local
   `--snapshot`, the `goreleaser check` job in `go-ci.yml`), the block is disabled and does
   nothing.
5. **A release fails unless every darwin binary is notarized.** goreleaser lets a timed-out
   submission through, and a published release is immutable. `release-build` therefore runs
   goreleaser itself (`goreleaser-action` only installs it), keeps the log, and after the build
   requires a `notarized binary=<path>` line for each darwin `Binary` in `dist/artifacts.json`.
   It fails before attestation, packslip and `heraut release`, so nothing is published. The
   match is positive: if a goreleaser upgrade rewords the line, releases fail until the check
   is updated, rather than ship unchecked binaries.
6. **The workarounds go once a tool's signed release is verified:** the cask's quarantine hook,
   the README caveat and the sample's commented-out hook.

### Rejected

- **One certificate per tool.** Apple caps the number of Developer ID Application certificates
  per team. A certificate identifies the publisher, so per-tool certificates add renewals and
  secrets but no security or identity a user can see.
- **A macOS runner with `codesign` and `notarytool`.** Costs more minutes, needs a temporary
  keychain, and splits the pipeline across runners. `notarize.macos_native` (which would wrap
  them) is Pro-only.
- **A `.pkg` or `.dmg` so the ticket can be stapled.** Every install channel (mise, curl,
  Homebrew) takes the raw binary (heraut ADR-0013). Stapling alone does not justify a second
  artifact format and a Developer ID Installer certificate.
- **Signing in a step after goreleaser.** The SBOMs, checksums, attestation and packslip
  would then describe the unsigned file, or have to be redone. goreleaser's build-stage pipe
  already runs in the right place.
- **`wait: false`.** The release would ship without knowing whether Apple accepted the binary.
- **Detect a timeout by matching goreleaser's `notarize timeout` and `notarize still pending`
  lines.** A reworded line would then let an un-notarized binary through unnoticed. Requiring
  the success line fails closed instead.
- **`timeout: 20m` (goreleaser's cap).** Notarization of a small CLI usually takes minutes. A
  release that needs longer fails and is re-run, which costs less than every slow run waiting
  20 minutes per binary.

## Consequences

- macOS users get binaries that Gatekeeper accepts, through every channel. The quarantine-strip
  hook, a deliberate bypass of a security check, goes away.
- **Secrets.** The `.p12` and the API key can sign and notarize anything as the owner. They live
  only in organization secrets. The certificate expires after five years; renewing it changes
  only the `MACOS_SIGN_*` secrets. Revoking it invalidates every binary signed with it,
  including released ones: rotate it only if the key leaks.
- **Organization secrets and private repositories.** Depending on the GitHub plan, organization
  secrets may not reach private repositories (check before adopting in one). A private tool can
  pass repository secrets instead, under the same names.
- **Release time** grows by the notarization wait, usually a few minutes per darwin binary.
  A submission still pending after 10 minutes fails the release, which is then re-run; no tag
  or release exists yet at that point.
- **Coupling to goreleaser's log.** The check depends on the wording of one info line. A
  goreleaser bump that changes it fails the next release loudly; the fix is the check's pattern.
- **Signing identity for packslip and attestations is unchanged.** They still sign as each
  tool's own `release.yml`; Apple's signature sits inside the Mach-O file and the Sigstore
  signatures cover that file.
- `release-build` is only run by a release, so each tool's first release after adoption is the
  real test: `spctl --assess --type execute -vv` on the downloaded binary must report
  `source=Notarized Developer ID`.
- heraut can revisit `generate_completions_from_executable` (T321) once its signed release is
  verified. That is heraut's decision, not part of this ADR.
