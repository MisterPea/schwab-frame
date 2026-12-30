# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [0.0.8] - Unreleased

### Security
- Resolved 3 vulnerabilities (1 moderate, 2 high) via `npm audit fix`, lockfile only:
  - `axios` 1.20.0 → 1.23.0 (high — GHSA-6746-99mh-37fc, GHSA-26pv-57r2-4g6r), via `wait-on`; drops `proxy-from-env`
  - `parse5` 8.0.1 → 8.1.1 (high — GHSA-wp8c-jm64-5g84), via `jsdom`; pulls in `entities` 8.0.0 → 9.0.0
  - `semver` 6.3.1 → 6.3.2, 7.7.4 → 7.8.6 and 7.8.5 → 7.8.6 (moderate — GHSA-rfgr-cjwv-66j6), via `@vitejs/plugin-react`, `keytar` and `electron`
- No runtime code affected: `axios` and `parse5` are dev-only; `semver` is used only at build/install time.

---

## [0.0.7] - 2026-12-07

### Security
- Resolved 12 vulnerabilities (3 moderate, 8 high, 1 critical). All upgrades stay within current major versions.
- Direct dependencies:
  - `electron` `^44.4.5` → `^44.12.1` (high — GHSA-x562-297c-g43g, GHSA-jr5w-w6x2-84p9)
  - `vite` `^7.3.0` → `^7.3.8` (high — cross-origin script execution, `server.fs.allow` bypass, `launch-editor` command injection)
  - `vitest` `^4.1.5` → `^4.1.12` (moderate — `@vitest/mocker` 4.1.11 → 4.1.12, GHSA-qxg6-89mg-rqv8, GHSA-xp26-3454-mjgp)
- Transitive dependencies (lockfile only):
  - `cross-spawn` 7.0.6 → 7.1.2 (critical — Windows command/argument injection), via `cross-env`
  - `undici` 7.30.0 → 7.30.5 (high — 8 advisories incl. TLS validation bypass, cache poisoning, DoS), via `electron`, `jsdom`
  - `follow-redirects` 1.16.0 → 1.16.3 (high — credential header leakage on redirect), via `wait-on` → `axios`
  - `joi` 18.2.9 → 18.3.2 (high — GHSA-4528-x5fx-h6hg), via `wait-on`
  - `body-parser` 2.3.0 → 2.4.0 (high — GHSA-27r3-jxmh-p828), via `@misterpea/schwab-node` → `express`
  - `ws` 8.21.0 → 8.23.1 (high — GHSA-37g9-w4hg-h9qr), via `@misterpea/schwab-node`
  - `zod` 4.3.6 → 4.6.7 (high — GHSA-mrhx-c7xc-m3w5), via `@misterpea/schwab-node`
  - `qs` 6.16.0 → 6.17.1 (moderate — GHSA-6pq8-jhm2-2vcw), via `@misterpea/schwab-node` → `express`

---

## [0.0.6] - 2026-10-16

### Security
- Resolved 5 vulnerabilities (2 high, 3 critical) via `npm audit fix`, lockfile only:
  - `axios` 1.18.1 → 1.20.0 (high — 12 advisories incl. prototype pollution, ReDoS, SSRF, header injection)
  - `proxy-addr` 2.0.7 → 2.0.8 (critical — GHSA-jqcg-44mw-7w3h)
  - `shell-quote` 1.9.0 → 1.12.0 (critical — GHSA-pqg4-j6r4-53mv), pulled in by `concurrently` 9.2.4 → 9.2.5
  - `source-map-js` 1.2.1 → 1.2.2 (high — GHSA-68fv-2mgg-jv7q)

---

## [0.0.5] - 2026-09-28

### Security
- Upgraded `electron` from `^39.2.7` to `^44.4.5` — resolves 2 high-severity advisories in `extract-zip` (GHSA-jmr9-qjv8-65gv, GHSA-7pqw-9j4j-h8q3), which has no patched release. Electron >=40.10.3 replaces it with `@electron-internal/extract-zip`; the 39.x line is out of support.

### Changed
- Electron 44 downloads its binary lazily on first `electron .` run rather than at install.

---

## [0.0.4] - 2026-07-08

### Security
- Ran `npm audit fix` — resolved all 11 reported vulnerabilities (2 low, 2 moderate, 5 high, 2 critical) in transitive dependencies (`axios`, `undici`, `vite`, `ws`, `esbuild`, `form-data`, `joi`, `qs`, `shell-quote` via `concurrently`, `@babel/core`). No direct dependency version changes required.

---

## [0.0.3] - 2026-04-25

### Added
- Delegated auth mode — lets an external daemon (`schwab-auth-daemon`) own the OAuth session while this app reads tokens directly from the system keychain. Avoids Schwab's single-active-session constraint when multiple apps share one account.
- `KeychainTokenStore` — reads, writes, and clears token JSON via `keytar` using a configurable keychain service name (default: `"schwab-node"`).
- `AuthModeStore` — persists auth mode selection to `schwab-auth-mode.json` in Electron `userData`.
- `AuthModeConfig` type (`mode: "managed" | "delegated"`, `keychainService: string`) exported from preload.
- `saveAuthMode` IPC handler + `window.schwabFrame.saveAuthMode()` renderer API.
- `authMode` and `keychainService` fields on `PublicCredentialStatus`.
- Delegated-auth toggle and keychain service name input in `CredentialSettings`, with an expandable info panel linking to `schwab-node-persistent-auth` setup docs.
- `keytar` runtime dependency.

### Changed
- `SafeStorageCredentialStore.status()` renamed to `credentialStatus()`; return type narrowed to `Omit<PublicCredentialStatus, "authMode" | "keychainService">`. Composed into `getCredentialStatus()` in `schwabService` alongside auth mode.
- `buildAuth()` renamed to `buildManagedAuth()` to distinguish from delegated path.
- `login()`, `clearSession()`, and `clearCredentials()` skip OAuth steps when mode is `"delegated"`.
- Clear credentials button in settings enabled when delegated mode is active (no stored credentials required).

---

## [0.0.2] - 2026-04-21

### Added
- Dark and light mode theme toggle with OS preference detection and `localStorage` persistence.
- `ThemeToggle` button component (Moon/Sun icons). Placed in two locations — the topbar and the settings modal header — so developers can keep or remove either independently.
- `useTheme` hook that sets `data-theme` on `<html>` before first render to prevent flash.
- Atkinson Hyperlegible Next font via `@fontsource/atkinson-hyperlegible-next` (latin subset, 400 and 700 weights), bundled locally to satisfy the app's `default-src 'self'` CSP.

### Changed
- Converted `styles.css` to `styles.scss`. Palette values live in SCSS maps (`$light` / `$dark`) emitted as CSS custom properties via a `@include palette()` mixin.
- Warmed both color schemes: light mode shifts from blue-gray to cream tones; dark mode shifts from cool navy to charcoal-brown.
- Removed all `box-shadow` declarations.
- Unified border-radius to `4px` across all elements.
- Added `sass` as a dev dependency.

---

## [0.0.1] - 2026-04-21

### Added
- Electron main/renderer/preload architecture with `contextIsolation` enabled and `nodeIntegration` disabled.
- Schwab OAuth flow via `@misterpea/schwab-node` with in-app credential entry (no `.env` file).
- Encrypted credential storage using Electron `safeStorage`.
- Encrypted OAuth token storage via `EncryptedFileTokenStore`.
- Local HTTPS callback certificate setup via `schwab-node-certs`.
- Settings modal for entering, replacing, or clearing credentials.
- Default hello-world module displaying `getUserPreference()` data.
- React 19 renderer built with Vite, TypeScript throughout.
- Vitest + Testing Library test suite covering IPC, auth flow, and the React shell.
