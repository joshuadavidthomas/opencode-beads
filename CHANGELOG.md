# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project attempts to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
## [${version}]
### Added - for new features
### Changed - for changes in existing functionality
### Deprecated - for soon-to-be removed features
### Removed - for now removed features
### Fixed - for any bug fixes
### Security - in case of vulnerabilities
[${version}]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v${version}
-->

## [Unreleased]

### Changed
- Synced vendored beads files to v1.5.1

- Synced vendored beads files to v1.4.0-rc.2

## [0.9.0]

### Changed

- **Breaking:** Ported to the OpenCode v2 plugin API. Requires OpenCode v2.1.2 or later; use v0.8.0 with OpenCode v1. Configure the plugin under `plugins` instead of `plugin`.
- Beads context is now added to the system prompt instead of being sent as a chat message. `bd prime` runs once per session; the context survives compaction, so it is no longer re-injected afterwards.
- Command arguments are expanded the same way OpenCode expands its own commands: `$1`, `$2`, ... take positional arguments, and arguments are appended to templates without placeholders.
- The package now ships compiled JavaScript from `dist`.
- Synced vendored beads files to v1.3.0-rc.1

### Fixed

- Vendor commands without frontmatter (`/beads:prime`, `/beads:template`) are now registered.

### Removed

- Dependencies on `@opencode-ai/plugin`, `@opencode-ai/sdk`, and `zod`.

## [0.8.0]

### Changed

- Synced vendored beads files to v1.2.2-rc.1

## [0.7.0]

### Changed

- Updated injected CLI guidance to show default `bd` output, using `--json` when structured output makes a task easier or more reliable.
- Synced vendored beads files to v1.0.3

## [0.6.0]

### Changed

- Synced vendored beads files to v0.60.0

### Changed

- Skip beads context injection for subagents (`explore`, `general`, etc.)

## [0.5.5]

### Changed

- Synced vendored beads files to v0.57.0

## [0.5.4]

### Changed

- Synced vendored beads files to v0.56.1

## [0.5.3]

### Changed

- Synced vendored beads files to v0.55.4

## [0.5.2]

### Removed

- Removed obsolete `bd sync` reference from CLI usage guidance injected into agent context

## [0.5.1]

### Changed

- Synced vendored beads files to v0.54.0

## [0.5.0]

### Added

- New `/beads:decision` command for recording, listing, and managing project decisions with structured rationale tracking

### Changed

- Synced vendored beads files to v0.50.3

## [0.4.0]

### Breaking

- Renamed command prefix from `bd-` to `beads:`, tracking upstream Claude Code plugin

### Changed

- Synced vendored beads files to v0.48.0
- Clarified `bash` tool usage for `bd` CLI commands
- Synced vendored beads files

### Fixed

- Fixed `sync-beads.sh` script to handle new upstream directory structure
- Fixed SIGPIPE exit code 141 issues in `sync-beads.sh` script

## [0.3.2]

### Changed

- Synced vendored beads files to v0.39.1

## [0.3.1]

### Changed

- Synced vendored beads files to v0.38.0

## [0.3.0]

### Added

- `/bd-audit` command synced from upstream beads project

### Changed

- Bumped beads version to 0.33.3

## [0.2.2]

### Changed

- Bumped beads version to 0.30.3

## [0.2.1]

### Changed

- Strengthened agent delegation guidance to default to using `beads-task-agent` for any multi-command or context-gathering work
- Added explicit guidance for status overview queries ("what's next", "what's blocked") to use the agent instead of running multiple `bd` commands
- Split guidance into session-specific (when to delegate) and subagent-specific (how to behave) contexts
- Added subagent awareness instructions explaining that final message is returned to calling agent
- Added output format guidance for subagent to return concise summaries instead of raw JSON dumps

## [0.2.0]

### Changed

- Enhanced beads guidance with agent delegation section to help models automatically use `beads-task-agent` for multi-step work
- Improved CLI command reference with inline descriptions

## [0.1.2]

### Fixed

- Fixed context injection being skipped when other plugins inject messages first by checking for actual `<beads-context>` tag instead of just message count

## [0.1.1]

### Fixed

- Fixed duplicate context injection caused by plugin being loaded twice due to having both named and default exports

## [0.1.0]

### Added

- Initial release of beads issue tracker integration for OpenCode
- Automatic context injection via `bd prime` on session start and after compaction
- CLI guidance for mapping beads MCP tools to `bd` CLI commands
- Dynamic command loading from vendor directory (available as `/bd-*` commands)
- `beads-task-agent` subagent for autonomous issue completion

### New Contributors

- Josh Thomas <josh@joshthomas.dev> (maintainer)

[unreleased]: https://github.com/joshuadavidthomas/opencode-beads/compare/v0.9.0...HEAD
[0.1.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.1.0
[0.1.1]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.1.1
[0.1.2]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.1.2
[0.2.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.2.0
[0.2.1]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.2.1
[0.2.2]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.2.2
[0.3.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.3.0
[0.3.1]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.3.1
[0.3.2]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.3.2
[0.4.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.4.0
[0.5.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.5.0
[0.5.1]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.5.1
[0.5.2]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.5.2
[0.5.3]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.5.3
[0.5.4]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.5.4
[0.5.5]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.5.5
[0.6.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.6.0
[0.7.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.7.0
[0.8.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.8.0
[0.9.0]: https://github.com/joshuadavidthomas/opencode-beads/releases/tag/v0.9.0
