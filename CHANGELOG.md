# Changelog

## [1.5.0] - 2026-12-28
### Added
- Landing page favicon matching the navbar fire flame badge (`docs/favicon.svg`).

### Changed
- Standardized plugin namespace to `gabrandalisse` across Claude Code (`.claude-plugin/marketplace.json`), OpenAI Codex (`.agents/plugins/marketplace.json`, `.codex-plugin/plugin.json`), Gemini CLI / Antigravity (`gemini-extension.json`), and landing page install commands so plugin skills resolve as `gabrandalisse:<skill-name>`.

### Removed
- "Modular Repository" card and "Structure" section (including its navbar link) from the landing page (`docs/index.html`).

## [1.4.0] - 2026-11-25
### Added
- `jira-ticket-creator`: new skill to draft and create structured Jira tickets in Spanish via the Atlassian MCP server with active codebase context discovery, single/multi-repo naming conventions, and AC/DoD separation.

## [1.3.0] - 2026-11-22
### Changed
- Landing page modified

## [1.2.0] - 2026-11-20
### Added
- Landing page

## [1.1.0] - 2026-11-20
### Added
- Codex Marketplace support for all skills

## [1.0.0] - 2026-11-20
### Added
- `to-hexagonal-architecture`: initial version with multi-stack support and strict plan mode.