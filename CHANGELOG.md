# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- CLAUDE.md now imports AGENTS.md, so Claude Code loads the repository rules.

## [0.2.2] - 2026-12-22

### Added

- Add Context7 and DeepWiki documentation badges to the README.

### Changed

- Pin the Codex CLI used in compatibility checks so the tests do not pick up a partially published version.

## [0.2.1]

### Changed

- Development and tests use bb 0.52.0 and its plugin SDK 0.6.255, with the same behavior for users. The proxy test's HTTP stub implements the `experimental_caller` member that SDK 0.6.255 requires, so the daily bb compatibility check passes again.
- The marketplace listing guide now describes self-publishing from releases; the registry pull request and range-bump steps were removed.
- The README now installs from GitHub with a version range so `bb plugin update` takes new releases and keeps settings; an exact tag is pinned.

## [0.2.0]

### Added

- Choose Subscription or a key from the composer pill before the first message of a new thread; the first turn already uses it.

### Fixed

- The composer pill no longer shows a doubled border after it is clicked.

## [0.1.0]

### Added

- Named Anthropic API keys for Claude Code, from a command that runs on the BB server or pasted once and stored write-only.
- Per-thread, per-project, and global choice between Subscription and a named key.
- A local proxy that adds the real key, so threads only receive a proxy URL and token.
- A settings page for keys and defaults, with a warning when `apiKeyHelper` is set.
- A composer pill that shows and sets the thread's choice.
- `bb claude-auth-mode status` and `bb claude-auth-mode use` commands.
