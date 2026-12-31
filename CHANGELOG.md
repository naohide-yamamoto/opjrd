# Changelog

## Unreleased

### Changed

- Replaced the yanked `field-offset` 0.3.6 with 0.3.8 in the Linux desktop
  dependency graph. Platform support is unchanged.

### Security

- Updated `minimatch` to 11.0.31 and `@isaacs/nonrecursive-glob-match` to
  1.1.14 to address security advisories in the development lint tools.

## 0.2.3 - 2026-12-23

### Changed

- Building the desktop app now requires Rust 1.94 or later.

### Fixed

- Desktop sessions now record `tauri` instead of `browser` in the JSON
  `runtime.runtime_environment` field.

### Security

- Updated Vite to 8.4.4 to fix a remote code execution vulnerability in
  network-exposed development servers (CVE-2026-140097).
- Updated the desktop app's `serde_json` dependency to 1.0.157 to address
  three JSON parsing and validation vulnerabilities.
- Updated the development lint tools to use patched versions of `minimatch`
  and `cross-spawn`. The temporary `minimatch` override is no longer needed.
- Updated the desktop dependencies `cookie` and `url` for security fixes and
  replaced the yanked version of `pin-project-lite`.
- Updated Tauri and its file-dialog and filesystem plugins. The desktop
  lockfile now uses a patched version of `glib` on the Linux dependency path.
  The full Rust lockfile is audited without exceptions. Platform support is
  unchanged.

## 0.2.2 - 2026-11-02

### Changed

- Moved the development and CI baseline to Node.js 26.13.0 LTS.
- Updated ESLint, TypeScript lint tooling, and Node.js types, along with the
  Tauri CLI, dialog/filesystem plugins, and Rust base64 dependency.
- Preserved underlying causes in config/file-loading errors without changing
  their user-facing messages, and added a native image-encoding regression test.
- Confirmed JATOS 3.11.3 compatibility in Chrome on macOS for both task modes.
- Validated both task modes in Chrome and Firefox on Ubuntu Linux in an ARM64
  VM, including local metadata forms, JSON/CSV downloads, and post-save navigation.
- Validated MindProbe on JATOS 3.11.3 with the same Ubuntu browsers, including
  metadata, JSON-only and JSON/CSV uploads, and study completion.
- Verified the updated universal macOS app on Apple Silicon for both task
  modes, image stimuli, local saving, and config-editor save/reopen.

### Security

- Updated development-only `minimatch` to 11.0.1 using a temporary pinned
  override to address a denial-of-service advisory in the lint toolchain.
  Runtime dependencies and the security audit policy are unchanged.

## 0.2.1 - 2026-10-26

### Changed

- Hardened CI with commit-pinned GitHub actions, read-only permissions, and
  separate Apple Silicon and Intel Mac build checks.
- Updated dependency and release guidance. Experiment configuration, trial
  timing, scoring, and output schemas are unchanged.

### Security

- Updated Vite, Vitest, and affected npm transitive dependencies to address
  known security advisories.
- Updated Rust dependencies, including `serde_with`, `anyhow`, `tokio`, and
  `quick-xml`, to address known security advisories.
- Added automated npm and macOS-scoped Rust dependency audits. The unresolved
  `glib` advisory remains documented for the unsupported Linux desktop path;
  it does not affect the packaged macOS app or browser/JATOS builds.

## 0.2.0 - 2026-07-07

### Added

- Added the initial JATOS component entry, config-loading path, result-data
  save adapter, result-file upload support, and participant-metadata provider
  behaviour for JATOS validation.
- Added JATOS deployment documentation.
- Documented JATOS pilot-style testing on JATOS 3.10.5 across the validated
  macOS and Windows desktop browser set.

## 0.1.2 - 2026-07-02

### Changed

- Documented macOS Firefox smoke-test results.
- Documented Windows Chrome, Edge, and Firefox browser smoke-test results.
- Documented packaged macOS app smoke-test results on Intel Mac and Apple
  Silicon.
- Streamlined the public platform-support summary.
- Improved the macOS DMG window with a drag-to-Applications background.

### Fixed

- Improved missing-file errors for locations, trials, and stimulus image files.
- Improved config-editor save-dialog compatibility on older macOS versions.
- Improved config-editor field focus for missing local file warnings.

## 0.1.1 - 2026-06-24

### Added

- Initial public release of OPJRD.
- This release includes browser and packaged macOS workflows for object-placement and judgement-of-relative-direction tasks, JSON configuration,
the Tauri GUI settings editor, participant metadata collection, local data
saving, optional CSV export, and documented output/timing/scoring contracts.
