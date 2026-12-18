# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.4] - 2026-12-18

### Changed

- The Claude plugin icon is now at `.claude-plugin/icon.png`, where the Claude plugin directory
  expects it (`ICON_PLACED_ELSEWHERE`). It is a copy of `assets/logo.png`, which Codex and Cursor
  still use.
- The skills no longer describe a local API key or `Authorization` header, which the Claude plugin
  directory read as the plugin taking a credential from the user's machine. `noru-setup` now says the
  plugin signs in with OAuth only and never reads keys, tokens or config files; headless set-up
  stays in the client guides. The reference files say "your Noru sign-in" instead of "credential".

### Fixed

- A comma that should have been a full stop in the Codex `longDescription`.

## [0.2.3] - 2026-12-10

### Changed

- The README, a new `plugins/compliance-assistant/README.md` and every manifest description now say
  in plain words what the bundled `noru` server's tools can do beyond reading: delete, send,
  publish or share, and change access. No tool makes payments. Requested by the Anthropic
  directory review.
- The roadmap workflow points at `setFrameworkPlanTargetDate`, the Codex listing moves to Business &
  Operations, and the skill never calls a write tool in the turn that previews it.

## [0.2.2] - 2026-11-20

### Changed

- New plugin icons: the Noru signum in white with padding on the brand dark `#111B1C`, instead of
  the tightly cropped black-on-white favicon. `logo.png` is 1024 px and `composer-icon.png` is
  256 px. The source is `packaging/brand/signum-dark.svg`, with a size preview in
  `docs/icon-preview.png`.
- `server.json` (MCP Registry) lists the server icon, `https://noru.tech/brand/noru-mcp-icon-512.png`,
  the same one the Noru MCP server now advertises in its `serverInfo`.
- Codex `onboardingSkill` moved from `interface` to `extensions.com.openai`, where the OpenAI plugin
  directory reads it.

### Added

- OpenAI review data in `.codex-plugin/plugin.json` (`extensions.com.openai.review`): 5 positive and
  3 negative test cases, mirroring the eval suite, plus a commerce declaration and release notes.
  The plugin portal imports these from the ZIP.
- `references/tools.md` regenerated from the Noru source: 383 tools in 22 toolsets (was 222). New:
  `tprm` (supplier risk: contracts, services, assessments, verdicts, findings, registers),
  `external-audits`, `access-reviews`, `trust-access` and `tickets`. The scope bundles and README
  table cover the new scopes, and `workflows.md` adds sections for external audits, access reviews,
  supplier risk, trust center access and tickets.
- `scripts/refresh-tools-reference.ts`: regenerates `tools.md` and the toolset table from a Noru
  checkout, using the server's own scope and toolset resolvers.
- `scripts/check_repo.py` checks the onboarding skill's location, that there are exactly 5 positive
  and 3 negative review cases, that every tool a case names is a real Noru tool, and that no
  credentials are in the package.

## [0.2.1] - 2026-11-20

### Fixed

- Anthropic's plugin directory refused 0.2.0 because the plugin shipped an `.svg` file, which it
  accepts only from Verified organizations. The Codex composer icon is now
  `assets/composer-icon.png` (192 px), and `assets/composer-icon.svg` is removed.
- The plugin icon (`assets/logo.png`) is now 512 px square. The directory needs 512 to 2048 px.

### Added

- `scripts/check_repo.py` enforces the directory's file rules for unverified organizations. Only
  Markdown, text, JSON, YAML and PNG/JPEG/GIF/WebP/ICO files are allowed in the plugin, with no `#!`
  lines, NUL bytes or non-UTF-8 text, and the icon must be a square PNG of 512 to 2048 px.

## [0.2.0] - 2026-11-20

### Added

- `noru-setup` skill: checks the Noru connection (`getMcpCapabilities`), gives the sign-in step for
  each client, explains missing scopes and inactive toolsets, and suggests first prompts. It is the
  Codex `onboardingSkill` and `/compliance-assistant:noru-setup` in Claude Code.
- `references/` for the main skill: `tools.md` (every Noru MCP tool and its scope, contract 1.1.0),
  `scopes-and-toolsets.md`, `workflows.md` and `safe-actions.md`.
- Codex skill metadata (`agents/openai.yaml`) for both skills, with the `noru` MCP dependency.
- Plugin icons (`assets/logo.png`, `assets/composer-icon.svg`) and brand color. 0.2.1 replaced
  the SVG with a PNG.
- Listing fields for the Anthropic and OpenAI plugin directories: icon, documentation, support,
  privacy policy and terms URLs; Codex `supportURL`, `onboardingSkill`, `brandColor`, `logo` and
  `composerIcon`; Claude marketplace `displayName` and `tags`.
- Eval suite (`plugins/compliance-assistant/evals/`): 5 positive and 3 negative cases for
  `claude plugin eval`, with offline mocks of the Noru tools for a fictional organization. The same
  cases serve as OpenAI review test cases.
- CI job running `claude plugin validate --strict` on the plugin and the marketplace.
- `docs/submission.md`: directory submission checklist.
- README "Try it in three steps", "Toolsets" and "Troubleshooting" sections.

- `.github/workflows/check.yml` runs `scripts/check_repo.py` on every pull request and on `main`,
  and CONTRIBUTING states the test policy: new manifests or checkable behaviour come with a check.
- `llms.txt` at the repository root, following the llmstxt.org format: the canonical description,
  who it is for, install commands for every supported client, the MCP endpoint and links to the
  client guides, `docs/mcp-registry.md`, `SECURITY.md` and the README's "What it is not".
- `docs/openssf-best-practices.md`: prepared answers for the OpenSSF Best Practices "passing" criteria,
  each Met, Unmet or N/A with evidence. One MUST (`test_policy`) is still Unmet.
- `server.json`: official MCP Registry entry for Noru's remote MCP server (`tech.noru/mcp`,
  streamable HTTP at `https://api.noru.tech/v1/mcp`, optional API-key bearer header for clients
  without OAuth). It is published by a manual-only `publish-mcp-registry` workflow that uses DNS
  authentication for `noru.tech` and a pinned, checksum-verified `mcp-publisher`. One-time setup is
  in `docs/mcp-registry.md`.
- Gemini CLI extension manifest (`gemini-extension.json`). It registers the Noru MCP server and
  loads the skill guidance as context. Guide: `clients/gemini.md`.
- Cursor plugin metadata (`.cursor-plugin/marketplace.json`,
  `plugins/compliance-assistant/.cursor-plugin/plugin.json` and `plugins/compliance-assistant/mcp.json`)
  following Cursor's published plugin schemas.
- GitHub Copilot CLI install instructions (`clients/copilot.md`). Copilot CLI reads the existing
  `.claude-plugin/marketplace.json`.
- `scripts/check_repo.py` checks the new manifests and fails if any manifest's version differs from
  the plugin version.

- CodeQL static analysis of the Python and workflow code on every pull request, on main and weekly.
- OpenSSF Scorecard workflow with SARIF upload and pinned action SHAs.
- Dependabot configuration for GitHub Actions.
- Issue forms (bug report, feature request), pull request template and CODEOWNERS.

### Changed

- The main skill was rewritten against the live Noru MCP server. It grounds with
  `getMcpCapabilities` and `getComplianceOverview`, uses the guidance tools
  (`checkGuidanceRequirements`, `readGuidanceContent`, `reviewGuidanceAdvice`) for sufficiency and
  obligation questions, reads framework plans, and calls `previewChangeImpact` before writes. It no
  longer references `getControlDetails` (not a Noru tool) or the `assessFrameworkGaps` prompt.
- Skill frontmatter follows the Agent Skills spec: `version` moved to `metadata.version`, and
  `license` was added.
- Codex `defaultPrompt` is now a list of three starter prompts, and `shortDescription` fits the
  30-character limit.
- Scope tables cover every current scope, including internal audits, workflows, webhooks, signals and
  AI inventory.
- The Claude and Codex guides lead with signing in to the bundled server (`/mcp`,
  `codex mcp login noru`) instead of adding a server by hand.
- `scripts/check_repo.py` checks skill frontmatter against the spec, skill names, description length,
  links, `noru:` tool names, Codex listing limits, icons and URLs, and version agreement.

- README: several headings are now the questions people ask ("Which AI clients does it work with?",
  "How do I connect my AI assistant to Noru?", "What does it do?", "How does it decide what to do
  next?", "Does it collect data or run code?"), each answered in its first sentence. Content and order
  are unchanged.
- README: the version badge reads the plugin's own version from `plugin.json`; the repository
  publishes tags but no GitHub Releases, so the release badge showed "no releases".
- README now opens with the canonical description, a badge row, a "Who it is for" line, install
  commands near the top, and "What it is not" and "Trust" sections.
- Plugin and marketplace manifest descriptions use the canonical description.
- SECURITY.md links GitHub Private Vulnerability Reporting for this repository.

### Removed

- The non-standard `note` key in `.mcp.json`. Auth guidance lives in the client guides.

## [0.1.1] - 2026-08-28

### Changed

- Clarified that Noru MCP authentication is managed by each MCP host or client.
- Documented OAuth as the preferred option where supported, with API keys for manual/headless setup.
- Linked to noru-grc-engineering and documented the production MCP endpoint.

## [0.1.0] - 2026-06-10

### Added

- Initial public plugin scaffold for `compliance-assistant`.
- Codex marketplace metadata under `.agents/plugins/marketplace.json`.
- Installable plugin payload under `plugins/compliance-assistant/`.
- Claude Code plugin and marketplace metadata.
- Shared `compliance-assistant` skill for guided Noru compliance workflows.
- Client setup docs for Codex, Claude, Cursor, and generic MCP clients.
- Public repo hygiene files and placeholder-only environment example.
- `scripts/check_repo.py` for stdlib-only repository, marketplace, plugin, and secret-hygiene checks.

[Unreleased]: https://github.com/noru-tech/compliance-assistant/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/noru-tech/compliance-assistant/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/noru-tech/compliance-assistant/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/noru-tech/compliance-assistant/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/noru-tech/compliance-assistant/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/noru-tech/compliance-assistant/releases/tag/v0.1.0
