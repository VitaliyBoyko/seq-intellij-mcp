<!--
SPDX-FileCopyrightText: Private Entrepreneur Vitalii Boiko
SPDX-License-Identifier: MIT
License: see LICENSE in the repository root.
-->

<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# Seq MCP Changelog

## [2026.1.10] - 2026-11-21

### Changed

- Target IntelliJ IDEA 2026.3.0.1 build `263.7307.353` for compilation, sandbox execution and plugin verification, including JetBrains' Java4Shell (CVE-2026-114938) mitigation.
- Update Gradle to 9.9.2 for daemon-registry, TestKit temporary-directory and dependency-verification security fixes.

## [2026.1.9] - 2026-11-07

### Added

- Inspect and configure Seq connections through MCP with secret-free results and Password Safe credential storage.
- Enable Seq MCP for an open project through a separate `SeqEnableIntegration` tool before configuring the connection.

### Changed

- Use MIT for repository source after removing the bundled Gradle wrapper and replacing remaining template helpers and documents.
- Require an external Gradle 9.9.1 installation; CI installs the pinned version and local commands use `gradle`.

- Split MCP tool registration, domain handlers, project routing and shared protocol helpers into focused files.
- Update Gradle to 9.9.1 to address version-catalog accessor code injection and daemon-registry trust vulnerabilities.
- Target stable IntelliJ IDEA 2026.3 build `263.7307.200` for compilation and plugin compatibility verification.

### Fixed

- Serialize connection updates and IDE settings saves to keep credentials, server URLs and workspace metadata consistent.
- Hide unsafe persisted server URLs in connection tool results.
- Reject multiline workspace credential identifiers before saving.

## [2026.1.8] - 2026-11-01

### Changed

- Dependency maintenance update.
- Separate server-wide event deletion from everyday tool-window actions and identify the target server in its confirmation.
- Add a connection test with explicit results, a Configure Seq action and a finished tool-window title.
- Validate workspace credentials inline and block saving incomplete or duplicate rows.

### Added

- UI regression tests and a disposable authenticated Seq sandbox test covering connection success, invalid credentials and recovery.

## [2026.1.7] - 2026-11-01

### Changed

- Seq requests now honor response deadlines and stop promptly when a tool call is canceled; SQL requests honor the configured query timeout.
- Searches accept at most 1,000 events. Oversized results and incomplete searches now fail explicitly instead of returning partial success.

### Fixed

- Accept HTTP(S) server URLs and API links regardless of scheme letter casing.
- Preserve escaped filters and URL paths when connecting through a reverse proxy.
- Report authentication, TLS, proxy, and WebSocket failures with clearer diagnostics.
- Reject API discovery links outside the configured server origin before forwarding credentials.
- Return correct structured SQL results through MCP.
- Refresh compatibility testing and packaging for IntelliJ IDEA 2026.3 build `263.7307.44`.

## [2026.1.6] - 2026-09-13

### Changed

- Updated compatibility for IntelliJ Platform build `263.3889.65` and removed deprecated and experimental API usages.

## [2026.1.5] - 2026-05-31

### Changed

- Raised the minimum JetBrains IDE compatibility to IntelliJ Platform build `262` and left the upper bound open so future incompatibilities are caught by verification.

## [2026.1.4] - 2026-05-23

### Changed

- Simplified the Seq MCP tool window action layout by removing the `Open Settings` button from the top row, keeping `Clear Log` in the log header, and aligning the remaining actions with more consistent button styling.

## [2026.1.3] - 2026-05-08

### Changed

- Fixed `SeqCreatePermalink` capability detection for anonymous Seq servers so the plugin no longer advertises permalink creation as supported when `/api/users/current` resolves a display identity but `/api/permalinks` still rejects the request with `A valid user id is required.`
- Improved permalink failure diagnostics to explain the anonymous-auth limitation directly and steer users toward an authenticated user-scoped credential or API key when permalink creation is required.

## [2026.1.2] - 2026-04-27

### Changed

- Added optional `projectPath` to every Seq MCP tool input schema and taught runtime project resolution to honor it when provided, so JetBrains MCP clients like PhpStorm can resolve the target project before dispatch instead of failing at schema validation.

## [2026.1.1] - 2026-04-19

### Added

- `SeqWhoAmI` and `SeqCapabilities` MCP tools for inspecting the resolved Seq auth context, current user identity, and permalink/query capability checks.
- `SeqDescribeSqlDialect` MCP tool with working Seq SQL examples and guidance for common query pitfalls.

### Changed

- Improved Seq permalink handling to preflight auth capabilities, normalize missing-user failures, and return structured diagnostics plus fallback event metadata instead of raw backend errors.
- Improved Seq SQL ergonomics with clearer tool descriptions, embedded example queries, and structured parser guidance including Seq `Suggestion` and `Reasons` details when queries fail.
- Made workspace credential selection explicit in MCP tool schemas and diagnostics so it is clear when a workspace override or the default API key is being used.

## [2026.1.0] - 2026-04-19

### Added

- Initial public release of the Seq MCP JetBrains plugin.
- Built-in JetBrains MCP server integration exposing Seq tools for search, live event capture, SQL querying, filter conversion, signals, saved SQL queries, workspaces, dashboards, and event permalinks.
- Seq HTTP and WebSocket backend integration for event search, live streaming, SQL execution, metadata discovery, and permalink generation.
- Project-scoped `Enable for this project` toggle so Seq MCP tools are exposed only for the current IDE project when enabled.
- Seq settings UI with `SEQ_SERVER_URL`, default API key storage, and workspace-specific API key overrides backed by the IDE password store.
- Seq tool window with connection status, supported tool visibility, activity log, settings shortcut, fetch-last-10-events action, and clear-events action.
- Baseline platform test coverage for settings, project status reporting, and MCP tool request validation.

### Changed

- Target the IntelliJ Platform Gradle Plugin 2.x on IntelliJ IDEA Ultimate `2026.1`.
- Document built-in MCP server requirements, AI assistant MCP configuration, and current-project enablement in the README.
