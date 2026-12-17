# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.10.0] - 2026-12-16

### Changed

- Default panel moved to the newest model in five slots on OpenRouter: `openai/gpt-6.2-sol` (was `gpt-6.1-sol`, same price), `google/gemini-4-neon` (was `gemini-4-argon`; $3/$15 vs $4/$20 per Mtok), `minimax/minimax-m4` (was `minimax-m3`; $0.80/$3.10 vs $0.30/$1.20), `z-ai/glm-5.4` (was `glm-5.3`; $1.40/$4.40 vs $0.07/$1.40), `qwen/qwen4-max` (was `qwen3.8-max-0902`; $1.43/$4.28 vs $2/$6). MiniMax and GLM cost more per token; Gemini and Qwen cost less. Kimi, Grok, MiMo and DeepSeek are unchanged. Codex's `gemini` slot runs through `agy` and is unaffected.
- pi 1.5.0's catalog does not list `minimax/minimax-m4` or `z-ai/glm-5.4` yet, so pi warns "Using custom model id" for both and sends its default request limits.
- Existing `~/.claude/consensus.json` and `~/.codex/consensus.json` files keep their current commands until setup is re-run.
- Plugin metadata bumped to v1.10.0.

## [1.9.0] - 2026-11-02

### Fixed

- **pi panelists can no longer hang on stdin.** pi reads stdin whenever it is not a TTY, so a background launch without a redirect could block forever with no CPU and no output, which looked like a healthy run because pi buffers output until exit. Every pi review and convergence launch (Claude commands and the shared Codex reference) and both setup smoke tests now redirect `< /dev/null`.

### Changed

- Default panel moved to the newest model in each family on OpenRouter: `openai/gpt-6.1-sol`, `google/gemini-4-argon`, `moonshotai/kimi-k3.1-pro`, `x-ai/grok-4.7`, `minimax/minimax-m3`, `z-ai/glm-5.3`, `qwen/qwen3.8-max-0902`, `xiaomi/mimo-v2.6-pro`, `deepseek/deepseek-v4-pro-0813`. Several are priced higher than the models they replace (Kimi K3.1 Pro $2/$10, Qwen 3.8 Max $2/$6 per Mtok).
- Setup refreshes pi's model catalog (`pi update --models`) before smoke tests and reports pi's "Using custom model id" warning. Unknown ids get pi's default request limits, which some providers reject (MiMo V2.6 Pro: HTTP 400, `max_tokens` above its 131,072 cap).
- Setup can replace a slot with a newer OpenRouter model or add extra panelists with their own ids, keeps such entries on Reconfigure, and splits the model question into groups of at most 4 options (the question tool's limit).
- Plugin metadata bumped to v1.9.0.

## [1.8.0] - 2026-07-21

### Changed

- **External model harness switched from Kilo to the [pi coding agent](https://pi.dev).** All OpenRouter-hosted model entries now run `pi --provider openrouter --model <id> -p` instead of `kilo run -m openrouter/<id> --auto`. Resume/convergence keeps `resume_flag: "-c"` (pi's `--continue`). Native `codex`/`agy`/`qwen` entries are unchanged.
- Setup CLI-detection, provider prompts, harness tables, and preflight checks now reference `pi` (`command -v pi`) instead of `kilo`.
- Fixed stale/invalid model ids that no longer resolve on OpenRouter: `openai/gpt-5.4-codex` → `openai/gpt-5.3-codex`, `x-ai/grok-4.20-beta` → `x-ai/grok-4.3`, `xiaomi/mimo-v2-pro` → `xiaomi/mimo-v2.5-pro` (display names aligned). Verified every default model id against pi's live OpenRouter catalog.
- **GLM now routes through OpenRouter** (`z-ai/glm-5.2`) instead of the Z.ai coding-plan direct provider (`zai-coding-plan/glm-5.2`) — pi has no Z.ai-direct provider. This changes GLM billing from a Z.ai coding-plan subscription to OpenRouter usage; Z.ai coding-plan users who want the direct route should register a pi custom provider (see below).
- Convergence isolates each panelist's pi session with `--session-dir "$SESSION_DIR/pi-<model_id>"` so the `-c`/`--continue` resume can't cross-wire parallel panelists (pi resumes the most-recent session *per working directory*).
- Plugin metadata bumped to v1.8.0.

### Note

- Private/self-hosted endpoints (e.g. Azure OpenAI) are supported by registering a pi custom provider via an extension in `~/.pi/agent/extensions/` — see the pi custom-provider docs.

## [1.7.0] - 2026-05-20

### Changed

- Native Google/Gemini execution now uses Antigravity CLI (`agy`) instead of the retiring Gemini CLI.
- Claude command templates and Codex skill references route `gemini` model entries through `agy --sandbox -p`; convergence uses a fresh Antigravity prompt because `agy --continue -p` can include prior output before the new answer.
- Codex default config now keeps the stable `gemini` model id but uses `command: "agy"` and the display name `Gemini via Antigravity`.
- Setup docs now detect `agy` and treat bare `gemini` command values as legacy configs to migrate.
- Plugin metadata bumped to v1.7.0.

## [1.6.0] - 2026-05-20

### Added

- Codex plugin support via `plugins/consensus/.codex-plugin/plugin.json`.
- Repo-local Codex marketplace entry at `.agents/plugins/marketplace.json`.
- Codex skills for setup, code review, plan review, general review, and compatibility aliases.
- Codex-specific default config at `plugins/consensus/consensus.codex.config.json`, with Codex as lead, Codex/GPT excluded from the external panel, and defaults aligned with the existing `~/.codex/consensus.json` setup.

### Changed

- README and plugin docs now cover both Claude Code and Codex installation, configuration, and runtime behavior.
- Plugin metadata bumped to v1.6.0.

## [1.5.1] - 2026-05-05

### Added

- Plan review now includes the same **unintended consequences** check that was added to code review in v1.5.0. Plan-review prompt requires each reviewer to trace ripple effects of executing the plan as written (callers, contracts, schemas, in-flight work, performance, security, operational concerns). Reviewers must explicitly state "None found — searched callers, tests, downstream consumers, and adjacent work." when nothing surfaces.
- Synthesized plan output now contains a top-level `### Unintended Consequences` section. When the panel collectively reported nothing, it renders `> **None found.** All N reviewers searched callers, tests, downstream consumers, and adjacent work and reported no ripple effects.` — explicit confirmation rather than an omitted heading.

## [1.5.0] - 2026-05-04

### Added

- Code review prompt now requires reviewers to trace **unintended consequences** of the change (callers, downstream consumers, tests locking obsolete behavior, contract changes, performance, security boundaries, public APIs/CLIs/configs). Reviewers must explicitly state "None found — searched callers, tests, and downstream consumers." when nothing surfaces — silence is not an acceptable answer.
- New **Unintended Consequences** section in the synthesized review output. If the panel collectively reported nothing, the section reads `> **None found.**` rather than being omitted, so the reader knows the check was actually performed.

## [1.4.0] - 2026-04-24

### Added

- **DeepSeek V4 Pro** as 9th model (`openrouter/deepseek/deepseek-v4-pro`)

### Changed

- Upgrade to latest model versions across the panel:
  - Kimi K2.5 -> K2.6 (`openrouter/moonshotai/kimi-k2.6`)
  - Grok 4 -> Grok 4.20 (`openrouter/x-ai/grok-4.20-beta` — Kilo maps OpenRouter's `x-ai/grok-4.20` under the `-beta` suffix in its model registry)
  - Qwen 3.5 Plus -> Qwen 3.6 Plus (`openrouter/qwen/qwen3.6-plus`)
  - GLM-5 -> GLM-5.1 (`zai-coding-plan/glm-5.1`)
- Default minimum quorum raised to 10 (100% — all 9 models + Claude must respond)

### Removed

- Nemotron 120B model — low contribution on unique findings, dropped from default panel

### Migration

Users with existing `~/.claude/consensus.json` should re-run `/consensus-setup` or manually remove
the `nemotron` entry. Qwen users on the broken `qwen3.6:free` path should update to
`openrouter/qwen/qwen3.6-plus` (paid tier; no free `qwen3.6` variant is available).

## [1.2.0] - 2026-03-30

### Added

- Generic `/consensus:review` command for document and general topic reviews
- Multi-directory support (`--dirs`) for cross-repo reviews and plans across all three commands
- CodeRabbit static analysis as supplementary reviewer in code-review (runs `coderabbit review --plain`)
- Per-CLI directory flags: `--add-dir` for Codex, `--include-directories` for Gemini/Qwen

### Changed

- Plugin description updated to reflect three review commands

## [1.1.0] - 2026-03-24

### Added

- Nemotron 120B and MiMo V2 Pro models (9 external models total)
- Compaction resilience for code-review and plan-review commands
- Qwen native CLI detection in setup wizard
- Unique progress files per session (no collisions on back-to-back runs)
- Status-aware resume (only resumes IN_PROGRESS, ignores COMPLETED/FAILED)

### Changed

- MiniMax bumped from M2.5 to M2.7
- Qwen now has both OpenRouter and native CLI paths (was native-only)
- Setup wizard updated to 9 models with qwen CLI detection
- `stat -f%z` replaced with cross-platform `wc -c` for Linux compatibility
- Default quorum raised from 5 to 6
- Removed token budget constraints from compaction resilience

### Fixed

- Setup wizard rule 3 now correctly lists codex, gemini, and qwen for native CLI support

## [1.0.0] - 2026-03-05

### Added

- Multi-model consensus code review via `/code-review`
- Multi-model consensus plan review via `/plan-review`
- Interactive setup wizard via `/consensus-setup`
- Support for 7 external models (GPT 5.4 Codex, Gemini 3.1 Pro, Kimi K2.5, Grok 4, MiniMax M2.5, GLM-5, Qwen 3.5 Plus)
- OpenRouter integration via Kilo CLI for single-key access to all models
- Configurable quorum with graceful degradation
- Independent review phases with no cross-contamination
- Structured synthesis and convergence rounds
- Session artifacts saved to `/tmp/` for debugging
