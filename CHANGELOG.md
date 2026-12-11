# Changelog

<!-- heraut-release: v0.20.5 -->
## [0.20.5](https://github.com/adaouat/forge/compare/v0.20.4..v0.20.5) - 2026-12-11

### 📚 Documentation

- *(distribution)* Add macOS certificate setup gotchas - ([04641f3](https://github.com/adaouat/forge/commit/04641f36223959a8f9eee42b59b3074b10063bd9)) by @bchatard

- *(roadmap)* Limit M26 adoption to the public tools - ([e6576e1](https://github.com/adaouat/forge/commit/e6576e144fd228c5df1586d97e7d93b957be8b19)) by @bchatard

- Drop a private tool's name from the roadmap and ADR-0006 - ([448b067](https://github.com/adaouat/forge/commit/448b067a17a7bf8f89c3a7e5b738a8d17e54cf4a)) by @bchatard


### 💼 Other

- *(deps)* Bump Go to 1.27.5 and golang.org/x/net to v0.64.0 - ([d41b0a6](https://github.com/adaouat/forge/commit/d41b0a6911703ada29f8dd2bee954685e0b6506e)) by @bchatard

<!-- heraut-release: v0.20.4 -->
## [0.20.4](https://github.com/adaouat/forge/compare/v0.20.3..v0.20.4) - 2026-12-04

### 📚 Documentation

- *(adr)* Add 0019 release-build signs and notarizes macOS, plan M26 - ([f55e866](https://github.com/adaouat/forge/commit/f55e866d8aa1da91d1590556e34b3a98b5d98859)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(release-build)* Sign and notarize macOS binaries - ([a1fa39c](https://github.com/adaouat/forge/commit/a1fa39c0f1f0e880012071b942f37b5aa57ed2da)) by @bchatard

<!-- heraut-release: v0.20.3 -->
## [0.20.3](https://github.com/adaouat/forge/compare/v0.20.2..v0.20.3) - 2026-12-02

### ⚙️ Miscellaneous Tasks

- Bump actions and goreleaser - ([949244d](https://github.com/adaouat/forge/commit/949244dce892924d2e9a23d73fe2836c05315507)) by @bchatard


### 💼 Other

- *(deps)* Bump Go modules - ([ae44019](https://github.com/adaouat/forge/commit/ae44019703839ad1db43ed271c2d5e497cc32cc3)) by @bchatard

<!-- heraut-release: v0.20.2 -->
## [0.20.2](https://github.com/adaouat/forge/compare/v0.20.1..v0.20.2) - 2026-12-02

### 📚 Documentation

- *(rules)* Allow latest for jactionlint, shellcheck and govulncheck - ([cec0941](https://github.com/adaouat/forge/commit/cec09415fe017ef5cb3c12e202dac413716d05b8)) by @bchatard


### ⚙️ Miscellaneous Tasks

- Satisfy jactionlint across workflows and release-setup - ([343528e](https://github.com/adaouat/forge/commit/343528ec7e842d744145f4e89d8a0bbb8b377ce2)) by @bchatard

<!-- heraut-release: v0.20.1 -->
## [0.20.1](https://github.com/adaouat/forge/compare/v0.20.0..v0.20.1) - 2026-11-13

### 🐛 Bug Fixes

- *(actions)* Strip commits.rules and tickets for the bootstrap heraut - ([004e3a1](https://github.com/adaouat/forge/commit/004e3a1c33a8389180cdf542e1ccaef957cfdd9a)) by @bchatard


### 💼 Other

- *(deps)* Bump Go to 1.27.4 - ([fdf594f](https://github.com/adaouat/forge/commit/fdf594f439b35ec0e4e31b0f8eca752bd8726864)) by @bchatard

- *(deps)* Bump golang.org/x/net to v0.62.0 - ([f4084f7](https://github.com/adaouat/forge/commit/f4084f7dfc77532843b0be8f51c6791e534e833f)) by @bchatard

<!-- heraut-release: v0.20.0 -->
## [0.20.0](https://github.com/adaouat/forge/compare/v0.19.7..v0.20.0) - 2026-11-06

### 🚀 Features

- *(ui)* Add Result.Warnings for spinner warning sub-lines - ([4eb2087](https://github.com/adaouat/forge/commit/4eb20873aee07baaa2fd02cb7fdc69a2b3dff5df)) by @bchatard


### 🐛 Bug Fixes

- *(cli)* Drop the doubled period after punctuated error text - ([71e18c6](https://github.com/adaouat/forge/commit/71e18c602db7cbfba6c5e410467ab53e3eed047e)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0018 release-build SBOMs to BSI TR-03183-2, plan M23 - ([b31a8de](https://github.com/adaouat/forge/commit/b31a8de1431f06dc1165c4de3ba7c9a74f44a2be)) by @bchatard

- *(roadmap)* Mark M22 apps-adopt done - ([97df4a7](https://github.com/adaouat/forge/commit/97df4a7d4cd39c03e6830af2973a7f1db5a34ac7)) by @bchatard

- *(roadmap)* Defer M23 SBOM work, keep ADR-0018 proposed - ([21786ef](https://github.com/adaouat/forge/commit/21786ef5f99cbe2d9da154cfbd52d51978bf53c2)) by @bchatard

- *(roadmap)* Add M24, two UI fixes requested by heraut - ([d115370](https://github.com/adaouat/forge/commit/d115370946f884c9dc8ab05d9f33e64de1f8f75c)) by @bchatard

<!-- heraut-release: v0.19.7 -->
## [0.19.7](https://github.com/adaouat/forge/compare/v0.19.6..v0.19.7) - 2026-10-24

### 📚 Documentation

- *(roadmap)* Add M22 goreleaser check in shared CI - ([1670461](https://github.com/adaouat/forge/commit/167046161d6b7091e37e2e476128a903796036c0)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(go-ci)* Add goreleaser check job to the shared workflow - ([ba27df8](https://github.com/adaouat/forge/commit/ba27df8cf58c009025c55205ce2aec0bc7a5042e)) by @bchatard

- *(heraut)* Bump heraut to v0.80.0 - ([bb3dd9c](https://github.com/adaouat/forge/commit/bb3dd9cecc560c1fc608b22a8f38c170479919ec)) by @bchatard

<!-- heraut-release: v0.19.6 -->
## [0.19.6](https://github.com/adaouat/forge/compare/v0.19.5..v0.19.6) - 2026-10-23

### ⚙️ Miscellaneous Tasks

- *(release-build)* Bump goreleaser to 2.19.0 - ([46c88d8](https://github.com/adaouat/forge/commit/46c88d844caca7f2de159143e1249cc3eccc02fd)) by @bchatard


### 💼 Other

- *(deps)* Bump Go to 1.27.3 - ([e731787](https://github.com/adaouat/forge/commit/e731787170e600befde1cc42cf8bd0ea3cd01f34)) by @bchatard

<!-- heraut-release: v0.19.5 -->
## [0.19.5](https://github.com/adaouat/forge/compare/v0.19.4..v0.19.5) - 2026-10-11

### ⚙️ Miscellaneous Tasks

- *(heraut)* Add commit rules and bump schema to v0.75.0 - ([1053402](https://github.com/adaouat/forge/commit/1053402e5071dce2d9bb0dc353bf4da5208f085f)) by @bchatard


### 💼 Other

- *(deps)* Bump Go to 1.27.2 and x/net to v0.60.0 - ([dd535cb](https://github.com/adaouat/forge/commit/dd535cb3a101cf11508e9a34b8d94c9ba2549570)) by @bchatard

<!-- heraut-release: v0.19.4 -->
## [0.19.4](https://github.com/adaouat/forge/compare/v0.19.3..v0.19.4) - 2026-10-07

### 🐛 Bug Fixes

- *(cli)* Stop title-casing the first word of error text - ([17a67c7](https://github.com/adaouat/forge/commit/17a67c7d6bcf8b32b018809635ffe8ef8ae91337)) by @bchatard

<!-- heraut-release: v0.19.3 -->
## [0.19.3](https://github.com/adaouat/forge/compare/v0.19.2..v0.19.3) - 2026-10-05

### 🐛 Bug Fixes

- *(config)* Expand a leading ~ in resolved paths - ([683bd77](https://github.com/adaouat/forge/commit/683bd77b064dfc62527a3c9706103a6049691dfb)) by @bchatard

- *(hk)* Pass yamlfmt config to the check command too - ([23d5259](https://github.com/adaouat/forge/commit/23d525955b63768ce583f3d36c009335691d2cb1)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0016 config resolver expands a leading ~ - ([1e7d23c](https://github.com/adaouat/forge/commit/1e7d23c3dbdedd5a88d7777164fa159b9a4472d2)) by @bchatard

- *(adr)* Add 0017 release-build skips provenance on private repos - ([c54bc3f](https://github.com/adaouat/forge/commit/c54bc3f48b1f690a9a0a68f85d1a75f74d93d50f)) by @bchatard

- *(guides)* Document private repositories - ([cf88be0](https://github.com/adaouat/forge/commit/cf88be0e70107069475d10401a35215ba60f67a4)) by @bchatard

- *(rules)* Drop stray closing tag from rule files - ([126268e](https://github.com/adaouat/forge/commit/126268eb8606597a4fa732d9ece41c01851a7d57)) by @bchatard

- *(skills)* Fix the heraut.yml step in new-tool - ([620e8c8](https://github.com/adaouat/forge/commit/620e8c8215a1e106a988bf2b37095c825104ba79)) by @bchatard

- Fix CHECK_UPDATE var in release sample, close M18 adoption - ([6b9e06a](https://github.com/adaouat/forge/commit/6b9e06a233f33600f3fac3eb971b3967cf62aa6d)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(release)* Skip attestation and packslip on private repos - ([79fc2c9](https://github.com/adaouat/forge/commit/79fc2c967ec6fe435b866bcdbc919fc41dfd623d)) by @bchatard

<!-- heraut-release: v0.19.2 -->
## [0.19.2](https://github.com/adaouat/forge/compare/v0.19.1..v0.19.2) - 2026-10-04

### 📚 Documentation

- *(adr)* Propose 0015 shared release build and publish actions - ([9a08946](https://github.com/adaouat/forge/commit/9a0894684a94ecd23e4be741c77c1c1e9106cbe3)) by @bchatard

- *(adr)* Accept 0015, plan the release actions on the roadmap - ([59d466a](https://github.com/adaouat/forge/commit/59d466a72dd10bf4a7e3d5ea1014fedd02786828)) by @bchatard

- *(guides)* Make goreleaser sample build-only with SBOMs and cask extras - ([59d5d17](https://github.com/adaouat/forge/commit/59d5d17cc30ccc5db99674ef2f2a0beb1c5f478b)) by @bchatard

- *(guides)* Document the build-only release workflow and packslip - ([13365c0](https://github.com/adaouat/forge/commit/13365c047defc813502e4047ec6d11cee0afd43d)) by @bchatard

- *(guides)* Describe the release as the three shared actions - ([77f7332](https://github.com/adaouat/forge/commit/77f7332226f91d213795c13b6bdf6069ebde223f)) by @bchatard

- *(roadmap)* Complete M18 app adoption, add release-setup re-pin task - ([5ebd688](https://github.com/adaouat/forge/commit/5ebd688fe60a40b4bc8ae4ae5027fea8b796e1d8)) by @bchatard

- *(skills)* Align new-tool release section with the hardened template - ([89b5717](https://github.com/adaouat/forge/commit/89b57172bab2e448b3c28809f181055e6d596bd0)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(release)* Use heraut release --set-version - ([66852a2](https://github.com/adaouat/forge/commit/66852a2568463b8008d5f1b8c1b49a12cded2e74)) by @bchatard

- *(release-build)* Add shared release build composite action - ([2f0cb5b](https://github.com/adaouat/forge/commit/2f0cb5b91aa67a563d833cc5b8d0ae2d2694affa)) by @bchatard

- *(release-publish)* Add shared release publish composite action - ([d971304](https://github.com/adaouat/forge/commit/d971304d0bd6f5c7ae4c75f3c242937c310f1134)) by @bchatard

- *(release-setup)* Normalize the manual version override - ([95af0f3](https://github.com/adaouat/forge/commit/95af0f31e5c310fd6782ca4e7447c390ad6f98fc)) by @bchatard

- Upgrade tool stack to hk 2 and packslip backend - ([fe2b3f7](https://github.com/adaouat/forge/commit/fe2b3f76c534efb4083b6919bb7ab6e923497256)) by @bchatard

- Bump actions/checkout to v7 and mise-action to v5 - ([385a0ba](https://github.com/adaouat/forge/commit/385a0ba3bd5eaf4cadf531b85f8d56cb98a3585c)) by @bchatard


### 💼 Other

- *(deps)* Bump go dependencies - ([452d61c](https://github.com/adaouat/forge/commit/452d61c241c1c8489cfca82b20112ea576a4afdb)) by @bchatard

<!-- heraut-release: v0.19.1 -->
## [0.19.1](https://github.com/adaouat/forge/compare/v0.19.0..v0.19.1) - 2026-09-25

### 🐛 Bug Fixes

- *(cli)* Strip ANSI from man page generation - ([64f990f](https://github.com/adaouat/forge/commit/64f990f1ecb19830630a739ff0113378444d0fbd)) by @bchatard

<!-- heraut-release: v0.19.0 -->
## [0.19.0](https://github.com/adaouat/forge/compare/v0.18.0..v0.19.0) - 2026-09-09

### 🚀 Features

- *(exec)* Add CmdRunner.Interactive stream passthrough - ([8210788](https://github.com/adaouat/forge/commit/8210788305a60aeac5db02e03d0af828c85c6e42)) by @bchatard


### 📚 Documentation

- *(adr)* Add ADR-0014, drop stale cocogitto mentions - ([6779c1f](https://github.com/adaouat/forge/commit/6779c1fad2f7e5dd43158e9e6c6182e300ffa7f0)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(config)* Replace cocogitto/git-cliff with heraut - ([9d78566](https://github.com/adaouat/forge/commit/9d78566050bbe8174d27688d18787846b5c8c1d5)) by @bchatard

<!-- heraut-release: v0.18.0 -->
## [0.18.0](https://github.com/adaouat/forge/compare/v0.17.4..v0.18.0) - 2026-08-28

### 🚀 Features

- *(exitcode)* Add WrapSummary, flip Error() to prefer Message - ([a5cdc1f](https://github.com/adaouat/forge/commit/a5cdc1fcac5109ed4ca500ade15869d8ab848b32)) by @bchatard


### 📚 Documentation

- *(adr)* Add ADR-0013 exitcode summary/full-error split - ([d7ab84a](https://github.com/adaouat/forge/commit/d7ab84accbf4719764a8194b461d7678268803ed)) by @bchatard

<!-- heraut-release: v0.17.4 -->
## [0.17.4](https://github.com/adaouat/forge/compare/v0.17.3..v0.17.4) - 2026-08-28

### 🐛 Bug Fixes

- *(heraut)* Correct forge -> forges typo, wire regenerate_changelog - ([6a52fd6](https://github.com/adaouat/forge/commit/6a52fd67980e7dd082f815f44662cd6486a25ef1)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(heraut)* Bump config to v0.58.0 schema - ([9e14381](https://github.com/adaouat/forge/commit/9e14381ca614d0bbd02b4378f6d7ce4c7c6aed25)) by @bchatard

- *(mise)* Bump golangci-lint to 2.13 for go1.27 support - ([144e7fb](https://github.com/adaouat/forge/commit/144e7fbfb075fe24193c4e11edcd0ef714338a28)) by @bchatard


### 💼 Other

- *(deps)* Bump go toolchain to 1.27 - ([1bec41c](https://github.com/adaouat/forge/commit/1bec41c46583cd7de721fef6e17005adc5dfcc59)) by @bchatard

- *(deps)* Refresh dependency tree to latest - ([6b9902b](https://github.com/adaouat/forge/commit/6b9902b9d4d8ce57d48a1fb0453d7f8305f15f63)) by @bchatard

<!-- heraut-release: v0.17.3 -->
## [0.17.3](https://github.com/adaouat/forge/compare/v0.17.2..v0.17.3) - 2026-08-22

### ⚙️ Miscellaneous Tasks

- *(mise)* Bump latest-pinned dev tools - ([4da0e7b](https://github.com/adaouat/forge/commit/4da0e7ba13b46143a38e6c1a404ddb25dad8199f)) by @bchatard


### 💼 Other

- *(deps)* Full dependency refresh + go toolchain bump flagged by govulncheck - ([06157d0](https://github.com/adaouat/forge/commit/06157d0034f64e9270c60b91f639234c402ae360)) by @bchatard

<!-- heraut-release: v0.17.2 -->
## [0.17.2](https://github.com/adaouat/forge/compare/v0.17.1..v0.17.2) - 2026-07-24

### 📚 Documentation

- *(plans)* Add whatsnew rendering refinements implementation plan - ([8ee60e4](https://github.com/adaouat/forge/commit/8ee60e45fc480d52fc3b1a9ad709ddae3418f7ee)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(bump-forge)* Register hermes as a forge consumer - ([4b0c6a6](https://github.com/adaouat/forge/commit/4b0c6a6acfb9490067d35ad262706ffc6f4b0680)) by @bchatard


### 💼 Other

- *(deps)* Bump vulnerable dependencies + go toolchain flagged by govulncheck - ([6eea188](https://github.com/adaouat/forge/commit/6eea188182b8544131379250b60765879e6c600b)) by @bchatard

<!-- heraut-release: v0.17.1 -->
## [0.17.1](https://github.com/adaouat/forge/compare/v0.17.0..v0.17.1) - 2026-06-17

### 🐛 Bug Fixes

- *(updatecheck)* Expand hint to multi-line and fix double newline - ([df9dcb5](https://github.com/adaouat/forge/commit/df9dcb5a3735002d512a806948a91a5e062b5f0d)) by @bchatard

<!-- heraut-release: v0.17.0 -->
## [0.17.0](https://github.com/adaouat/forge/compare/v0.16.0..v0.17.0) - 2026-06-14

### 🚀 Features

- *(cli)* Cancel cmd.Context() on SIGINT/SIGTERM - ([79610c5](https://github.com/adaouat/forge/commit/79610c5f56ed10d856e2e46fcf87fc5180f28e00)) by @bchatard

- *(exitcode)* Add Interrupted exit code for context.Canceled - ([0d2cda0](https://github.com/adaouat/forge/commit/0d2cda0e94a4d66e4b043b5a0c69eae61a87e64f)) by @bchatard


### 🐛 Bug Fixes

- *(heraut)* Update config to add new required field - ([5b97e72](https://github.com/adaouat/forge/commit/5b97e728c743e19203f06077218a903abc5e4aa0)) by @bchatard

<!-- heraut-release: v0.16.0 -->
## [0.16.0](https://github.com/adaouat/forge/compare/v0.15.0..v0.16.0) - 2026-06-11

### 🚀 Features

- *(updatecheck)* Drop glamour auto-style for whatsnew - ([f38f19c](https://github.com/adaouat/forge/commit/f38f19cf89042608848e5a9a403bf5c817edbcf2)) by @bchatard

- *(updatecheck)* Page whatsnew output via $PAGER - ([fa40c88](https://github.com/adaouat/forge/commit/fa40c88d68a60b35af0fd767bfb9a76bfd1a6b74)) by @bchatard


### 🐛 Bug Fixes

- *(updatecheck)* Don't double-print whatsnew output on pager exit - ([a870870](https://github.com/adaouat/forge/commit/a8708705f891ff6858fa01e02520da9209e12ed3)) by @bchatard


### 📚 Documentation

- *(roadmap)* Add M12 whatsnew rendering refinements - ([c5235a2](https://github.com/adaouat/forge/commit/c5235a2cc8af4444befbfe42f9b2ecdc69119e66)) by @bchatard

- *(specs)* Add whatsnew rendering refinements design - ([47aa772](https://github.com/adaouat/forge/commit/47aa772361fb76bc651234e19bbad8638d68cdfb)) by @bchatard

- *(tasks)* Mark M10 apps-supply-embedded-changelog done - ([d65f508](https://github.com/adaouat/forge/commit/d65f5085dd42f5b8aff30544ef6dfb4f1377134a)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(typos)* Ignore backtick-quoted git SHAs - ([8cac60f](https://github.com/adaouat/forge/commit/8cac60f3963697a9cfe52c60bb4f5ce560daf17e)) by @bchatard

<!-- heraut-release: v0.15.0 -->
## [0.15.0](https://github.com/adaouat/forge/compare/v0.14.0..v0.15.0) - 2026-06-10

### 🚀 Features

- *(updatecheck)* Add embedded-changelog offline fallback to whatsnew - ([8ece275](https://github.com/adaouat/forge/commit/8ece275f25618467433b12901238532f7dd2bba1)) by @bchatard


### 📚 Documentation

- *(tasks)* Mark M10 apps-register-whatsnew done (+ M11 adoption) - ([32a7617](https://github.com/adaouat/forge/commit/32a761715ae795bdecc85d8d12c5cf25f88c53c2)) by @bchatard

<!-- heraut-release: v0.14.0 -->
## [0.14.0](https://github.com/adaouat/forge/compare/v0.13.0..v0.14.0) - 2026-06-10

### 🚀 Features

- *(updatecheck)* Share update-hint wiring via CacheFile + PostRun - ([03b85c1](https://github.com/adaouat/forge/commit/03b85c1166ffa2b25b8b4e5236a0617720b5eebe)) by @bchatard

<!-- heraut-release: v0.13.0 -->
## [0.13.0](https://github.com/adaouat/forge/compare/v0.12.0..v0.13.0) - 2026-06-10

### 🚀 Features

- *(updatecheck)* Fetch release list and cache the latest body - ([c5fb64b](https://github.com/adaouat/forge/commit/c5fb64b658b992f57e893cf4064d4637cb6b006c)) by @bchatard

- *(updatecheck)* Add changelog assemble/render seam - ([7430d49](https://github.com/adaouat/forge/commit/7430d49002ddb64c8ae944c716a1fe4c7b2704fe)) by @bchatard

- *(updatecheck)* Add whatsnew command - ([ddeec05](https://github.com/adaouat/forge/commit/ddeec0541874343007795654a36980c08c62975b)) by @bchatard


### 📚 Documentation

- *(adr)* Reconcile 0012 to a live-first whatsnew source - ([f00188c](https://github.com/adaouat/forge/commit/f00188c6f52adb83757436949162688bff878b40)) by @bchatard

<!-- heraut-release: v0.12.0 -->
## [0.12.0](https://github.com/adaouat/forge/compare/v0.11.1..v0.12.0) - 2026-06-10

### 🚀 Features

- *(updatecheck)* Add what's-new pointer to the upgrade hint - ([120ff8f](https://github.com/adaouat/forge/commit/120ff8f1549ec887870055f61f01b4af6c568ce0)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0012 whatsnew changelog + M10 roadmap - ([52f9ef6](https://github.com/adaouat/forge/commit/52f9ef6d3008cda3821ab76ebfac0eebfaa992cc)) by @bchatard

- *(tasks)* Track app wiring for M10 whatsnew - ([c37e95f](https://github.com/adaouat/forge/commit/c37e95fcf9ad27cfb43f7ba42135d11d5dbc8ea4)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(release)* Expose GITHUB_TOKEN for git-cliff API calls - ([c0007be](https://github.com/adaouat/forge/commit/c0007be86fa12e7e8fcec0be01447711516a83bb)) by @bchatard

<!-- heraut-release: v0.11.1 -->
## [0.11.1](https://github.com/adaouat/forge/compare/v0.11.0..v0.11.1) - 2026-06-09

### 🐛 Bug Fixes

- *(deps)* Bump golang.org/x/sys to v0.45.0 (CVE-2026-39824) - ([2ec545e](https://github.com/adaouat/forge/commit/2ec545e3abfbb53157c00513964d538c4fee178b)) by @bchatard


### 📚 Documentation

- *(tasks)* Mark M9.3 heraut wiring done (release-path diagnostics) - ([82b3c3b](https://github.com/adaouat/forge/commit/82b3c3b7e08adab92a261541e3028acdea52b07d)) by @bchatard

- *(tasks)* Record bifrost forge/log adoption (deploy-path diagnostics) - ([9b991ff](https://github.com/adaouat/forge/commit/9b991ff4b4fa9071f9df12633cd6b5920e018932)) by @bchatard

<!-- heraut-release: v0.11.0 -->
## [0.11.0](https://github.com/adaouat/forge/compare/v0.10.0..v0.11.0) - 2026-06-08

### 🚀 Features

- *(log)* Add LevelFor — the family --verbose to level mapping - ([4671893](https://github.com/adaouat/forge/commit/4671893c190469061b10268066ad4a9d0948aefe)) by @bchatard

<!-- heraut-release: v0.10.0 -->
## [0.10.0](https://github.com/adaouat/forge/compare/v0.9.0..v0.10.0) - 2026-06-08

### 🚀 Features

- *(log)* Add the logging foundation package (M9.2) - ([ebbdff6](https://github.com/adaouat/forge/commit/ebbdff6c5bafebb4487878bb3794dda86cb267a9)) by @bchatard


### 📚 Documentation

- *(adr)* Add ADR-0011 proposing a logging foundation (slog + charmbracelet/log) - ([4d6dc60](https://github.com/adaouat/forge/commit/4d6dc60b918c8329b4aedfecada2612bc7391661)) by @bchatard

- *(tasks)* Record bifrost M9.3 deferral and its rationale - ([ca5cadf](https://github.com/adaouat/forge/commit/ca5cadf43ca5a427f1c22e343e906f977008a2eb)) by @bchatard

- Confirm charm.land/log/v2 as the M9 logging backend import (M9.1) - ([dc48963](https://github.com/adaouat/forge/commit/dc4896320300255a66fac62cd25781b9e9c5b90d)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(claude)* Add /bump-forge command + skill - ([1273321](https://github.com/adaouat/forge/commit/1273321320c7688a5a6c177bd8490c0010690349)) by @bchatard

- *(claude)* Drop command files shadowed by same-named skills - ([d7e30c3](https://github.com/adaouat/forge/commit/d7e30c348e080da65e3a1c52badab73f48cf08e1)) by @bchatard

<!-- heraut-release: v0.9.0 -->
## [0.9.0](https://github.com/adaouat/forge/compare/v0.8.0..v0.9.0) - 2026-06-07

### 🚀 Features

- *(config)* Classify empty config with ErrEmptyConfig sentinel - ([cff8a44](https://github.com/adaouat/forge/commit/cff8a444dc21332438dee7b00b33bc6bd630ec44)) by @bchatard

- *(updatecheck)* Cap GitHub response body with io.LimitReader - ([a99a85f](https://github.com/adaouat/forge/commit/a99a85f9568e058dda47357b90dac67da7ed01dd)) by @bchatard


### 🐛 Bug Fixes

- *(ui)* Give the fang usage codeblock a readable background - ([e2ce295](https://github.com/adaouat/forge/commit/e2ce2953483bf1c42e50d47d46676526c291f1f5)) by @bchatard


### 🚜 Refactor

- *(ui)* Single-source color literals in palette.go - ([b3e9f00](https://github.com/adaouat/forge/commit/b3e9f006bd71175a7ef0821df046d8240c4698cc)) by @bchatard


### 📚 Documentation

- *(adr)* Bring 0007 surface table up to date with cli + theme - ([de732dc](https://github.com/adaouat/forge/commit/de732dc68dc34e69af676e0787a8c18ec6fa31fb)) by @bchatard

- *(guides)* Add new-tool guide; complete M8 - ([5358a2c](https://github.com/adaouat/forge/commit/5358a2c69e2cf37617be5dc051b4a672de3dbab9)) by @bchatard

- *(guides)* Split goreleaser ldflags, fix comment placement - ([ae336f8](https://github.com/adaouat/forge/commit/ae336f81290582c0a9168fa8e24f90891b53bfbe)) by @bchatard

- *(roadmap)* Mark apps-adopt done (M8) - ([6b48d53](https://github.com/adaouat/forge/commit/6b48d53e17da13f33e3e58491b8c61ebedcc9960)) by @bchatard

- *(roadmap)* Track config/updatecheck refinements from the review - ([c627d40](https://github.com/adaouat/forge/commit/c627d4045a3bc6a0ec840b489d8b50083ed0b85d)) by @bchatard

- *(ui)* Attach Spinner.Run doc comment to Run - ([08ee4f5](https://github.com/adaouat/forge/commit/08ee4f5eae2846167e4b9e8c115c1916feef9a1a)) by @bchatard


### 🎨 Styling

- *(ui)* Align Info color to the palette muted neutral - ([b003b7b](https://github.com/adaouat/forge/commit/b003b7b7b7433d755f36f8bfe628e6239b41a627)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(claude)* Add /new-tool command + skill - ([ceae4c4](https://github.com/adaouat/forge/commit/ceae4c4cdd6fc963c1a016493a61b98a117b74b3)) by @bchatard

- *(claude)* Harden new-tool skill from a dry run - ([2732160](https://github.com/adaouat/forge/commit/2732160ba225f10e69c31113d1fc2afdc55e8e28)) by @bchatard

- *(claude)* Make first commit part of new-tool bootstrap - ([a5ee328](https://github.com/adaouat/forge/commit/a5ee3285792db49867e496a28fb76afbeb40035b)) by @bchatard

- *(claude)* Apply review feedback to new-tool skill - ([453852a](https://github.com/adaouat/forge/commit/453852a99cdb71eb3b1c306ab8f8612d5d0bc419)) by @bchatard

<!-- heraut-release: v0.8.0 -->
## [0.8.0](https://github.com/adaouat/forge/compare/v0.7.2..v0.8.0) - 2026-06-05

### 🚀 Features

- *(cli)* Add cli.Run + ui.ColorScheme (forge owns fang + theme) - ([a3740ff](https://github.com/adaouat/forge/commit/a3740ffa486921efe7856388e751c2202702a176)) by @bchatard

- *(ui)* Add Ember default accent - ([825245d](https://github.com/adaouat/forge/commit/825245d22eb718e3ced4ae6cc7e952027c4e7d0e)) by @bchatard

- *(ui)* Add HuhTheme for branded interactive forms - ([7038295](https://github.com/adaouat/forge/commit/70382958cc13540d43a621412483ca53d5ffbd5b)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0010 forge as CLI framework foundation - ([88a137e](https://github.com/adaouat/forge/commit/88a137e37bd681156d0842cf18b61b8a63adaa67)) by @bchatard

- *(roadmap)* Mark release-setup composite action done - ([d0c8027](https://github.com/adaouat/forge/commit/d0c8027074043728c20dc97eae86f8e13cdb6ab9)) by @bchatard

- *(roadmap)* Mark cobra alignment done (M8) - ([4dbad5c](https://github.com/adaouat/forge/commit/4dbad5c57ec904d1ebc66e73285b59ac0a0fd899)) by @bchatard

- *(roadmap)* Mark cli.Run + theme builder done (M8) - ([85b313a](https://github.com/adaouat/forge/commit/85b313a9cd0b0b56d7526d7755f043d85c8ee0a5)) by @bchatard

- *(roadmap)* Record Ember as forge's default accent - ([759c487](https://github.com/adaouat/forge/commit/759c4872a0830da42d7d40271ff9f09a374b982c)) by @bchatard

- *(roadmap)* Mark forge huh theme done (M8) - ([01e1059](https://github.com/adaouat/forge/commit/01e1059f0bcc5d44c8a5080ad0fcbd2d1f6c6200)) by @bchatard

<!-- heraut-release: v0.7.2 -->
## [0.7.2](https://github.com/adaouat/forge/compare/v0.7.1..v0.7.2) - 2026-06-05

### 📚 Documentation

- *(adr)* Add 0009 release-setup composite action - ([2a189cc](https://github.com/adaouat/forge/commit/2a189cc6791f45434854009cd5a235bac7629f9f)) by @bchatard


### ⚙️ Miscellaneous Tasks

- Extract release-setup composite action; forge uses it - ([c60467d](https://github.com/adaouat/forge/commit/c60467d2881bad22e7c80c623d7e540350231776)) by @bchatard

<!-- heraut-release: v0.7.1 -->
## [0.7.1](https://github.com/adaouat/forge/compare/v0.7.0..v0.7.1) - 2026-06-05

### 📚 Documentation

- *(roadmap)* Mark M7 theme palette + app wiring done - ([789a3d7](https://github.com/adaouat/forge/commit/789a3d73639c6e024cd5044f6a1bd906c9835c1e)) by @bchatard


### ⚙️ Miscellaneous Tasks

- Add release workflow (heraut-driven) - ([27fef85](https://github.com/adaouat/forge/commit/27fef851feeea9b71d4b64167c5ee37f7b0628c6)) by @bchatard

<!-- heraut-release: v0.7.0 -->
## [0.7.0](https://github.com/adaouat/forge/compare/v0.6.2..v0.7.0) - 2026-06-04

### 🚀 Features

- *(ui)* Add Palette for the shared family theme - ([4b19ee8](https://github.com/adaouat/forge/commit/4b19ee889014aa0f81690a356135b88ba468970e)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0007 public API surface and stability contract - ([edaa2f2](https://github.com/adaouat/forge/commit/edaa2f2da825c4bf0239a656e8c99a350dbeb449)) by @bchatard

- *(adr)* Add 0008 family UI theme palette - ([271e450](https://github.com/adaouat/forge/commit/271e4505b497b7acbd9e7111e8662dd2b0649985)) by @bchatard

- *(guides)* Add Tier-2 sync guide and complete the M0-M6 roadmap - ([8af0d8f](https://github.com/adaouat/forge/commit/8af0d8fcb7f4f339d4e910e598f11745d33978ca)) by @bchatard

- *(roadmap)* Mark apps-depend-on-published-forge done - ([6981a90](https://github.com/adaouat/forge/commit/6981a902c72889aa2e6e4f6cee64b4ce19302143)) by @bchatard

- Update status from pre-implementation to shipped - ([93cc898](https://github.com/adaouat/forge/commit/93cc898609594daa361319be498900964fb8763e)) by @bchatard

<!-- heraut-release: v0.6.2 -->
## [0.6.2](https://github.com/adaouat/forge/compare/v0.6.1..v0.6.2) - 2026-06-04

### 📚 Documentation

- *(guides)* Update distribution guide for Homebrew casks - ([7bc8d2b](https://github.com/adaouat/forge/commit/7bc8d2b0cd73f2452e68eed842f7b591d64cd87e)) by @bchatard

- *(roadmap)* Mark Homebrew tap + casks done - ([9ac0ad5](https://github.com/adaouat/forge/commit/9ac0ad5d401e79adb369f30f0ffaa3006bc180df)) by @bchatard

<!-- heraut-release: v0.6.1 -->
## [0.6.1](https://github.com/adaouat/forge/compare/v0.6.0..v0.6.1) - 2026-06-04

### 📚 Documentation

- *(roadmap)* Mark shared lint/CI workflow done - ([539959e](https://github.com/adaouat/forge/commit/539959e20dc393b02192069959b809b8e93a9405)) by @bchatard


### ⚙️ Miscellaneous Tasks

- Make go-ci coverage-threshold a required input - ([1bde7d9](https://github.com/adaouat/forge/commit/1bde7d93158afe08bf587118220c5912d9e69d87)) by @bchatard


### 💼 Other

- Bump Go to 1.26.4 for stdlib security fixes - ([6230dc8](https://github.com/adaouat/forge/commit/6230dc820cc6acd0cb74b03cdb31a333d85f9bb3)) by @bchatard

<!-- heraut-release: v0.6.0 -->
## [0.6.0](https://github.com/adaouat/forge/compare/v0.5.0..v0.6.0) - 2026-06-04

### 🚀 Features

- *(updatecheck)* Add update check, install detection, and hint - ([da5cc1e](https://github.com/adaouat/forge/commit/da5cc1e8e68a5a3826475722d800b8298756d8cb)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0005 updates via package managers - ([534d525](https://github.com/adaouat/forge/commit/534d525d353ac5a6dff19f75ffc6addfa5b47fbf)) by @bchatard

- *(adr)* Add 0006 shared CI reusable workflow - ([040cac3](https://github.com/adaouat/forge/commit/040cac34d5070c29d8224c6db79b5c0ce04e0292)) by @bchatard

- *(guides)* Add distribution guide and goreleaser sample - ([ca55570](https://github.com/adaouat/forge/commit/ca55570a1822a8de021c100117d43aa0771dd849)) by @bchatard

- *(roadmap)* Mark M5 heraut migration done - ([ce52ee6](https://github.com/adaouat/forge/commit/ce52ee6df398ff296a25f54a0080f869fa4a0f4d)) by @bchatard

- *(roadmap)* Mark M5.3 bifrost updatecheck wiring done - ([fd53477](https://github.com/adaouat/forge/commit/fd534778185ee7db3dc299554884009538c5623b)) by @bchatard

- *(roadmap)* Record forge as host for the shared lint/CI workflow - ([c891c05](https://github.com/adaouat/forge/commit/c891c05c34197fa2cdce0f6d0dd95335a324dd44)) by @bchatard

- *(roadmap)* Mark bifrost goreleaser convergence done - ([ecfa62f](https://github.com/adaouat/forge/commit/ecfa62fe8357342695a0a3f10524ff08972bfcfa)) by @bchatard

- *(roadmap)* Correct goreleaser name_template finding - ([352624d](https://github.com/adaouat/forge/commit/352624d993aaf255b94e11863747ef825b35d0cb)) by @bchatard


### ⚙️ Miscellaneous Tasks

- Add reusable lint/test workflow for the CLI family - ([759f467](https://github.com/adaouat/forge/commit/759f467c1e3ba7cae33a1646b84558907d498088)) by @bchatard

<!-- heraut-release: v0.5.0 -->
## [0.5.0](https://github.com/adaouat/forge/compare/v0.4.0..v0.5.0) - 2026-06-04

### 🚀 Features

- *(config)* Add strict YAML loader - ([72d3aa3](https://github.com/adaouat/forge/commit/72d3aa3161892e47bf2790325a5b69e1341af4db)) by @bchatard

- *(config)* Add app-parameterized path resolver - ([efed909](https://github.com/adaouat/forge/commit/efed9099daa051a904b6e49b4cba3c10fc9d56c7)) by @bchatard

- *(config)* Add ValidationError and ValidationErrors - ([12c7fd8](https://github.com/adaouat/forge/commit/12c7fd81dcfbf9c15dc59d9ea07cd36c2f8947c5)) by @bchatard


### 🚜 Refactor

- *(config)* Own the loader error wording - ([a029ca2](https://github.com/adaouat/forge/commit/a029ca2f8ef3bb8771101349d25cbb495a3c04ed)) by @bchatard


### 📚 Documentation

- *(roadmap)* Mark M4 config migrations done, close M4 - ([07749ca](https://github.com/adaouat/forge/commit/07749cac4f6bec085be927937f28f795612e2ca8)) by @bchatard

<!-- heraut-release: v0.4.0 -->
## [0.4.0](https://github.com/adaouat/forge/compare/v0.3.0..v0.4.0) - 2026-06-03

### 🚀 Features

- *(ui)* Add color/TTY detection and status helpers - ([339fad6](https://github.com/adaouat/forge/commit/339fad61a14409d178f0abd25fd17adef7c4feca)) by @bchatard

- *(ui)* Add output Mode value type - ([7523fbc](https://github.com/adaouat/forge/commit/7523fbcb403038d2ac361a844459d7ca06bfc78d)) by @bchatard

- *(ui)* Add header renderers - ([fe1c919](https://github.com/adaouat/forge/commit/fe1c9195b372e035331f85db435a331c3588e914)) by @bchatard

- *(ui)* Add Spinner task runner - ([faa497a](https://github.com/adaouat/forge/commit/faa497a937accecb5c7175f6cbc2b1539d0d5ad6)) by @bchatard

- *(ui)* Add Spinner.Step for completed numbered steps - ([18152ef](https://github.com/adaouat/forge/commit/18152efd5665e448d261349e240a16443a03cd72)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0004 ui spinner task runner - ([d5493c2](https://github.com/adaouat/forge/commit/d5493c2c19ec48720e49ba1bfcaec4bbff3818b0)) by @bchatard

- *(roadmap)* Mark heraut/bifrost ui migration done, close M3 - ([3cf25e2](https://github.com/adaouat/forge/commit/3cf25e2ca47c2c964a982f14079f94f46e549923)) by @bchatard

- *(roadmap)* Mark M3.6 spinner migration done - ([36b965e](https://github.com/adaouat/forge/commit/36b965e3a4300200118c174994ee57f3bee42f06)) by @bchatard

- *(roadmap)* Mark bifrost numbered deploy steps done - ([8372162](https://github.com/adaouat/forge/commit/8372162186be92ae525b6fa492537f00c87489c9)) by @bchatard

<!-- heraut-release: v0.3.0 -->
## [0.3.0](https://github.com/adaouat/forge/compare/v0.2.0..v0.3.0) - 2026-06-03

### 🚀 Features

- *(exitcode)* Add ExitError, Wrap, and Resolve - ([f6e4316](https://github.com/adaouat/forge/commit/f6e43166754b41b88a2f00b12768502d9e800fc1)) by @bchatard

- *(exitcode)* Add shared exit-code constants - ([88cb144](https://github.com/adaouat/forge/commit/88cb1448f660878665e308a088b2ad5a4ac4fa63)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0003 shared exit-code vocabulary - ([ffc3704](https://github.com/adaouat/forge/commit/ffc370435dbb55b26a6e1473e336dd766b154d8c)) by @bchatard

- *(roadmap)* Mark M2 heraut migration done - ([a90ace0](https://github.com/adaouat/forge/commit/a90ace076d4bd10b808d083fe3b95b1d285f86b7)) by @bchatard

- *(roadmap)* Mark M2 bifrost migration done, close M2 - ([60dfe21](https://github.com/adaouat/forge/commit/60dfe21155ba8fb6383443a1fbcac673bb7b9e23)) by @bchatard

- *(roadmap)* Mark heraut/bifrost exit-code adoption done - ([526e6a2](https://github.com/adaouat/forge/commit/526e6a2f6216604c164bada6f115da0fad2983a2)) by @bchatard

<!-- heraut-release: v0.2.0 -->
## [0.2.0](https://github.com/adaouat/forge/compare/v0.1.0..v0.2.0) - 2026-06-02

### 🚀 Features

- *(exec)* Add Runner interface and CmdRunner - ([37e02a0](https://github.com/adaouat/forge/commit/37e02a0e593e860485b4bed1ef06d674bea0df4c)) by @bchatard

- *(exec)* Add exectest MockRunner and FakeBin - ([2c724e7](https://github.com/adaouat/forge/commit/2c724e726eb0034fb5066d151b6bcef5c84d7b50)) by @bchatard

- *(exec)* Add RunDir for per-command working directory - ([f27dc81](https://github.com/adaouat/forge/commit/f27dc81b46097eeb21299c32326883c0ce81d549)) by @bchatard


### 📚 Documentation

- *(adr)* Add 0002 exec runner working directory - ([e9a7fd4](https://github.com/adaouat/forge/commit/e9a7fd4bab1e77d6b077e0b9b09e59b3af8c4bcf)) by @bchatard

- *(roadmap)* Mark M1 heraut wiring done - ([7dddb78](https://github.com/adaouat/forge/commit/7dddb78060158e2548fb611e9b110f9ca507a438)) by @bchatard

- *(roadmap)* Mark M1 bifrost wiring done, close M1 - ([146f8e8](https://github.com/adaouat/forge/commit/146f8e8751724bcc88f3b83d0ffadc3904bde4b8)) by @bchatard

- *(roadmap)* Note allow_fail stderr fix in M1.4 - ([7a3e910](https://github.com/adaouat/forge/commit/7a3e910469d4e1b8deed42d9ec4c1cda0f6a0cc4)) by @bchatard

<!-- heraut-release: v0.1.0 -->
## [0.1.0] - 2026-06-02

### 📚 Documentation

- *(adr)* Mark ADR-0001 as accepted - ([cb29d5d](https://github.com/adaouat/forge/commit/cb29d5d36ad2a5d92d97b6de201e4ec331e7abb1)) by @bchatard

- *(roadmap)* Resolve dependency baseline and package naming, close M0 - ([64741bc](https://github.com/adaouat/forge/commit/64741bc0438c965dfb3bc17d7d570d833f0eead0)) by @bchatard

- Add shared-core extraction plan (ADR-0001 + roadmap) - ([0672cb0](https://github.com/adaouat/forge/commit/0672cb071806696dd3c62ad812744e977f26087e)) by @bchatard

- Port canonical .claude/rules adapted for a library - ([401dd93](https://github.com/adaouat/forge/commit/401dd93aded5791df9f4b21fbddb8297f0f44088)) by @bchatard

- Name the shared library forge, resolving module path decision - ([e719ad7](https://github.com/adaouat/forge/commit/e719ad7be949a7193c4e8f18520b15b63316ce4c)) by @bchatard

- Add docs/ index READMEs and specs skeleton - ([85ff5f8](https://github.com/adaouat/forge/commit/85ff5f87ce4285cbf6938a433a0f5b48212101e0)) by @bchatard

- Relocate conventions from .claude/rules to docs/rules - ([0c837d0](https://github.com/adaouat/forge/commit/0c837d016e2faf717d0dfe1f11c3a14d0dd88311)) by @bchatard


### ⚙️ Miscellaneous Tasks

- *(config)* Adapt mise/hk tooling for a library - ([2a27f14](https://github.com/adaouat/forge/commit/2a27f14f44c298025b47a2846aa21d76ef9a429c)) by @bchatard

- Init Adaouat Core - ([83de74c](https://github.com/adaouat/forge/commit/83de74c917f951990ece969ec8e93f706a119d44)) by @bchatard

- Add lint/test/build workflow - ([3911d4e](https://github.com/adaouat/forge/commit/3911d4ec1992c299c293deb7720b4e239ba7e9cc)) by @bchatard


### 💼 Other

- Initialize the go module github.com/adaouat/forge - ([a2829bd](https://github.com/adaouat/forge/commit/a2829bd081d279e23b89593bb1d8837f2c741b39)) by @bchatard
<!-- heraut-footer -->

---
_Generated by [heraut](https://github.com/adaouat/heraut) v1.1.0 at 11:45 on 2026-12-11._
