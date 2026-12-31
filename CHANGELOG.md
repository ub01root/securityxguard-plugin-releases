# Changelog

All notable changes to Guard SecurityX are documented in this file.

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.4] - 2026-12-31

### Added
- **SQLite whitelist (`whitelist.db`) managed by commands.** Player names and IPv4/IPv6 addresses or CIDR ranges (for example `203.0.113.0/24`) now live in a local SQLite database and are managed with `/securityx whitelist [player|ip] [list|add|remove] [value]`. Works on Spigot/Paper, Velocity and BungeeCord and requires `securityx.admin`.
- **One-time legacy migration.** Existing `whitelistBypass.list` and `whitelistIps` values from `config.yml` are imported automatically on first start, invalid IP entries are logged and skipped, and the import never repeats even after entries are deleted.
- **Informative IP geolocation.** `/securityx lookup <ip>` shows country, region/city, ISP/organization, ASN and whitelist status. Blocked joins also log the geolocation asynchronously. Geolocation is informational only: it never blocks joins and there is no country blocking.
- Cross-platform whitelist and lookup commands on Spigot/Paper, Velocity and BungeeCord, including unit tests for IP/CIDR rules, SQLite CRUD/migration, command output and legacy config parsing.

### Changed
- `config.yml` section 03 no longer contains `whitelistBypass.mode`, `whitelistBypass.list` or `whitelistIps`. Existing `config.yml` files keep their values for migration; new installs start with the SQLite + command workflow.
- `whitelistBypass.enabled` now controls permission and whitelisted-player bypass; SQLite IP/CIDR whitelist entries always bypass.
- Bundled `sqlite-jdbc` 3.36.0.3 in the plugin JARs for Java 8 compatibility; shaded Spigot/Bungee jars now drop dependency signature metadata like Velocity.

## [1.6.3] - 2026-12-31

### Changed
- **Redesigned default `config.yml`.** Keys are grouped into 6 numbered task sections (license, what gets blocked, trusted players, language/messages, outage safety, maintenance) with plain-language comments, defaults and recommendations. Existing keys, defaults and auto-update behaviour are unchanged.
- **Clearer `messages/<lang>.yml` templates.** Exported templates now include a header and per-key comments so server owners can edit kicks and replies without reading source documentation.
- **Documentation reorganized around tasks.** The Guard configuration guide now explains each section in plain language, adds step-by-step recipes (categories, bypass, language, fail-open, updates) and keeps YAML to small optional examples. Outdated “copy the license from the dashboard” wording was replaced with the automatic embedded RSA flow.
- Updated the plugin README and configuration comments to match the dashboard-downloaded JAR licence flow.

## [1.6.2] - 2026-12-28

### Added
- **Automatic embedded RSA license (no license key needed).** Plugin JARs downloaded from the authenticated Guard dashboard now include a per-customer, RSA-signed `GXLIC1...` token at `/license.gxlic`. On startup the plugin reads that artifact, verifies the signature locally with its embedded RSA public key and validates it against Guard on activate/heartbeat. With the default empty `config.yml`, the downloaded JAR activates automatically like the main SecurityX plugin.
- Manual `config.yml` license keys, `GXLIC1...` tokens, environment injection and legacy `GX-XXXX-XXXX-XXXX` keys remain supported as optional overrides/fallbacks for public-mirror JARs, with precedence config > JVM property > env > embedded artifact.
- Tests for embedded-artifact resolution, RSA token verification/tamper/fingerprint checks and dashboard JAR injection.

### Changed
- `config.yml` comments now explain that the dashboard-downloaded JAR already carries the signed RSA license and that `license` can stay empty.
- Missing/invalid license errors now direct users to download a fresh JAR from the authenticated Guard dashboard first, while still documenting the manual/env fallback.

## [1.6.1] - 2026-12-28

### Added
- **Injected license support.** The license token can now be supplied through the `SECURITYX_GUARD_LICENSE` environment variable (or `GUARD_LICENSE` fallback, or JVM property `-Dsecurityx.guard.license=...`). This lets hosting panels, containers and startup scripts inject the signed RSA `GXLIC1...` token while `config.yml` keeps `license: ""`. A real license in `config.yml` still takes precedence; injected tokens are verified locally with RSA and validated against Guard exactly like configured ones.

### Fixed
- The new example `config.yml` no longer ships `GXLIC1.PASTE_YOUR_SIGNED_TOKEN_FROM_DASHBOARD` as a fake license value; it defaults to `license: ""` with instructions for both the dashboard copy flow and environment injection.
- Invalid-license startup errors now explain whether the config is empty, still contains the example placeholder, or has an invalid format, and never print the submitted credential. Error messages also mention the environment-variable injection option.
- Old configs that still contain the placeholder automatically use the injected license when present instead of failing with the placeholder as the key.

## [1.6.0] - 2026-12-25

- **RSA-signed licenses (GXLIC1).** The plugin now accepts RSA-signed license tokens issued by the Guard dashboard (`GXLIC1...`) and verifies them locally (signature/expiry/format) with an embedded public key. Legacy `GX-XXXX-XXXX-XXXX` keys remain accepted for compatibility.
- **Dashboard-only license delivery.** Approval emails no longer include the license secret; after staff approval the customer signs in to the Guard dashboard to copy the signed license token and download the plugin.
- **Clearer activation errors.** Invalid/missing credentials now point to the dashboard signed-token flow (and still mention legacy GX format).

## [1.5.1-HOTFIX] - 2026-12-13

### Fixed
- Startup crash on modern Paper/Purpur: removed `YamlConfiguration.loadConfiguration(InputStream)` usage in the Spigot config auto-update; defaults now come from `getConfig().getDefaults()`, available from 1.8.x to latest.
- Config auto-update still adds missing keys only, preserves existing values, lists and custom keys, and creates a numbered backup before saving.

## [1.5.0] - 2026-12-12

### Added
- Professional colored console startup banner shared by Spigot/Paper, Velocity and BungeeCord/Waterfall.
- Banner design with `GENERAL`, `SECURITY ENGINE`, `SYSTEM CONFIGURATION` and `INTEGRATION` sections.
- Legacy `§x` color codes translated to ANSI for console logs.
- `startup.banner`, `startup.colors` and `startup.verbose` config options.
- Sanitized startup diagnostics: version, platform, Java, license state, fail-open mode, checks, cache, bypass, whitelist counts, storage, language, kick lines, update status and docs URL.
- `StartupBannerTest` covering exact design, color conversion, warnings, compact mode and config flags.

### Changed
- Command replies no longer include a hardcoded `[SecurityX]` prefix on Spigot, BungeeCord or Velocity.
- `messages.prefix` is preserved for compatibility but is not injected into kick screens or command replies.
- Spigot startup reports platform as `Paper` while keeping full server version in the banner.

### Fixed
- Startup output never prints license keys, API keys, tokens, database credentials, hosts or IP addresses.

## [1.4.0] - 2026-12-12

### Added
- New kick screen with a shared SecurityX Guard layout.
- Same kick design available in all bundled languages: `en`, `es`, `fr`, `jp`, `zh`, `pt`, `de`, `ro`.
- Safe migration for previously generated, uncustomized bundled kick templates.
- `auto-update-config` to add newly introduced config keys without overwriting existing values.
- Numbered `config.yml.backup` files before any automatic config rewrite.
- Tests for kick layout, blank lines, custom overrides, legacy kick formats, config merge and opt-out behavior.

### Changed
- `kick-lines` remain the preferred format; one in-game line per YAML list item.
- Existing custom `kick-lines`, `kick`, `messages.kick`, `messages.kick-lines` and `messages.prefix` values are preserved.
- `messages.prefix` is not added to kick screens.
- Config auto-update uses recursive missing-only merge on Spigot, BungeeCord and Velocity.

### Fixed
- Config updates no longer discard existing server customizations.
- Previously generated old kick templates upgrade only when content matches the old bundled default exactly.

## [1.3.0] - 2026-12-09

### Added
- Public releases-only mirror support for update checks and downloads.
- Private source repo remains private; public mirror contains tags, JARs, notes and documentation only.
- Release workflow publishes private release and mirrors assets to `securityxguard-plugin-releases`.
- Same-version releases replace assets instead of failing on duplicates.
- Anonymous version checking against the public mirror; no token required on customer servers.
- Optional token-based override for private-repo forks.

### Changed
- `GuardManager.UPDATE_REPO` and `VersionChecker.DEFAULT_REPO` point to the public releases-only mirror.
- Checker uses `releases/latest`, `tag_name`, `html_url`, `browser_download_url`, `body`, version comparison and GitHub API headers.
- Guard web `/v1/download` uses the public mirror and version-agnostic platform asset matching.
- No `GUARD_VERSION_TOKEN`, `GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_GUARD_TOKEN` or `MIRROR_GITHUB_TOKEN` is embedded in source, config or JARs.

## [1.2.0] - 2026-12-09

### Added
- Preferred `kick-lines` list format for easy per-line editing.
- Blank lines in kick screens preserved with `- ""` list items.
- Multi-language custom files supported through `messages/<code>.yml`.
- English fallback for missing keys in custom language files.

### Changed
- Kick messages emitted as YAML lists instead of a single long scalar.
- Legacy kick formats remain supported: `kick`, scalar `\n`, quoted scalars, lists, `kick: |`, `kick: |-`, `kick: >`, `kick: >-`.

## [1.1.0] - 2026-12-09

### Added
- Multi-language message files for bundled languages.
- Language aliases including `ja`, `pt-br`, `br`, `pt-pt`, `zh-cn`, `en-us`, `es-es`, `fr-fr`, `de-de` and `ro-ro`.
- Built-in automatic version detection with update URL logging and status output.
- `messages/` templates exported on startup if missing and never overwritten.

### Changed
- Player-facing messages localized through `GuardMessages`.
- Command and startup messages fall back to English, then to the key name.

## [1.0.0] - 2026-12-06

### Added
- Initial Guard SecurityX plugin.
- License-key-only activation and heartbeat.
- Join-time IP checks for VPN, proxy, Tor and abuse categories.
- Community blocklist opt-in.
- Exact IP whitelist and username bypass (`whitelistBypass`).
- Permission bypass (`securityx.bypass`).
- Minimal admin commands: `/securityx status` and `/securityx reload`.
- Spigot/Paper, Velocity and BungeeCord modules.
- `failOpen` behavior for Guard API outages.
- Legacy `&`-color Minecraft messages.
