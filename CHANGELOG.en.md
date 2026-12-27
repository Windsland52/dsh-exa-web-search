# Changelog

[中文](CHANGELOG.md)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-27

### Added

- **dsh 0.4.x support.** `engines.dsh` and the `dsh-launch-environment` / `dsh-web` peer ranges
  now also cover `>=0.4.0-rc.1 <0.5.0-0`; 0.2.x and 0.3.x remain supported. Development
  dependencies align with `0.4.0-rc.1`, and `@deepseek-ai/schemastery` aligns with `~3.21.0`.
  0.4.0-rc.1 still exports the provider, environment, and settings-page APIs used here, so no
  runtime code changes are required.

## [0.2.1] - 2026-12-22

### Fixed

- Match anonymous JSON-RPC responses by request ID so SSE notifications and unrelated responses do not hide search results.
- Cancel queued searches immediately and remove their queue entries and abort listeners.
- Preserve HTTP status codes on the keyed channel and classify only HTTP 401 as invalid credentials instead of guessing from error messages.
- Release unsuccessful anonymous response bodies before retrying, falling back, or reporting errors.
- Remove the `knownBug` test exemption so every test failure blocks CI and publishing; add seven regression tests.

## [0.2.0] - 2026-12-13

### Added

- **dsh 0.3.x support.** `engines.dsh` and the peer ranges now also cover
  `>=0.3.0-rc.1 <0.4.0-0`; 0.2.x remains supported, so one build runs on both the 0.2 and 0.3
  lines.
- **A bundled keyed Exa REST provider.** The package no longer depends on
  `@deepseek-ai/dsh-web-search-exa` (which pins its `dsh-web` / `dsh-launch-environment` peers to
  exact releases, blocking any newer dsh line until upstream republishes). Its `ExaSearchProvider`
  (MIT) is vendored into `lib/exa-keyed.js` with byte-for-byte identical behavior.

### Changed

- No behavior change: the anonymous and keyed channels keep the same mapping rules and error codes.

## [0.1.0] - 2026-11-13

First release.

### Added

- **A dual-channel Exa provider behind the `exa` id.** With a key it delegates to the official
  `@deepseek-ai/dsh-web-search-exa` REST provider; without one it uses Exa's hosted MCP endpoint,
  which needs no credentials. `mode` forces either channel.
- **Installs as the default search source and leaves nothing behind.** The bundle patch selects
  `exa` for the `web` row, so no settings edit is needed; uninstalling removes the patch with it.
  The user's own configuration still wins.
- **All seven Exa search types**, including the latency presets: `auto`, `keyword`, `neural`,
  `lite`, `deep-lite`, `deep`, and `deep-reasoning`.
- **A two-tier settings page.** The plugin's bundle page carries only the API key; the row page
  carries the full field set — mode, endpoint addresses, and search type — with a per-value
  explanation and a link to the Exa documentation.
- **English and Chinese documentation**, selected by the Host's display language, plus card
  dictionaries in eight languages.
- **A provider display name and picker description** for Hosts that support them (`dsh-web`
  0.2.2-rc.3 and later); earlier releases ignore both fields.

### Notes

- The keyed channel reports `INVALID_CREDENTIAL` on a rejected key instead of falling back to the
  keyless channel, so a broken key is visible rather than silently masked.
- The keyless channel is a shared public endpoint: at most two searches run at once, the rest queue
  and retry once, and heavy use is rate-limited.
