# Changelog

This project follows the basic format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). For tagged releases, use the version from the Git tag. The tagged release is maintained by the release owner in this English `CHANGELOG.md`; daily user-perceivable changes are recorded in the Chinese `CHANGELOG-zh.md` in this repository. Both files contain user-perceivable facts only and ship in the npm package.

For new releases, use headings in the format `## [x.y.z] - YYYY-MM-DD`. When an entry can be linked unambiguously to a GitHub issue, append `(#xx)`. Historical entries keep their original heading format.

## [0.7.8] - 2026-12-04

### Changed

- The name quality gate is narrowed from 3–30 characters to 5–15 characters, matching the length the naming prompt asks the model for. Candidates above the limit are still clamped by the existing logic (the clamp limit is narrowed to 15 as well), so 16–30 character AI candidates and local fallback names are no longer kept whole.
- Overlong names are now clamped at a word boundary instead of mid-word (the short limit used to produce fragments such as "fix the databas", which the quality gate then accepted); names ending on a function word such as "the" or "and" are rejected.

## [0.7.7] - 2026-12-04

- The development and verification baseline is aligned to Pi 1.8.0; `peerDependencies` are declared as `"*"` per Pi's official convention, without restricting the host version.

## [0.7.6] - 2026-11-25

- Automatic session naming and `/autoname` support Pi 1.6.0.

## [0.7.5] - 2026-11-14

### Fixed

- Naming language is now determined from all user messages in the cumulative session rather than only the recent window for the current naming pass: late English messages in a Chinese conversation (pasted errors, an occasional English question) no longer flip the title to English; for a new session the first message is still the entire history available for initial naming, so behavior is unchanged.
- The quality gate rejects prompt-instruction echo: fixed the naming model restating language and length instructions as the title (real bad example: `"Label in Chinese 5-15"`); when detected, that AI candidate is discarded and the existing fallback chain applies (next model or local fallback).
- Added a title-language gate: in `auto` mode both AI candidates and local fallback names must use the writing system determined from the user's history (real bad example: a Chinese session named `"The task investigating/confirm"` by group/flash); a mismatch discards the candidate and tries the next model; fallback names look further back within the recent evidence window for a matching turn, and no fallback name is generated when no safe, qualifying match is found.
- Refactored naming requests in the Codex (`openai/codex`) style: instructions reduced from ten to three (about 60 words), added a `Do not answer the request` clause, the request body now quotes the evidence itself, and language is achieved by mirroring the user's input rather than a long wall of English instructions; candidates first undergo format normalization (strip quotes, trim trailing punctuation including the ASCII period, take the first clause, enforce length limits) before the quality and language gates, and the extraction function no longer embeds quality checks.
- Fixed two request parameters that caused systematic failures: removed the English system-prompt frame (it consistently produced English titles through the same proxy, confirmed by comparing a bare `curl` request); raised the output budget from 64 to 2000 tokens (a reasoning model's thinking was cut off by the 64-token budget, leaving an empty body — previously seen as an empty candidate, not a timeout). After the fix, the first AI candidate through a slow proxy lands directly as a Chinese title.
- Empty responses are retried once with a delay on the same model (the wait can be cancelled), and per-attempt and total budgets were relaxed (75s/90s), so the first candidate from a slow session model is no longer abandoned early; local fallback likewise selects source turns by the detected language.

## [0.7.4] - 2026-11-14

### Changed

- Added `doc/GLOSSARY.md` to standardize the names and boundaries of concepts such as initial naming, settlement refinement, periodic renaming, markers, and prompt-line format; `doc/README.md` became a numbered, signpost-style documentation entry point.
- Added a `Project docs` section to the README, pointing to the documentation index, Agent guidelines, and test entry points.

## [0.7.3] - 2026-11-14

### Changed

- Unified code naming style: `buildLanguageInstruction`, `MAX_NAME_TOKEN_BUDGET`, enum value `"toolResult"`; the prompt-line format `<tool-result>` is unchanged and has no effect on model behavior.
- Rewrote `AGENTS.md` (adding naming conventions and the zero-configuration boundary), turned `doc/README.md` into a documentation navigation index, and synced export names in `extensions/README.md`.

### Removed

- Removed obsolete legacy `.doc/` material (its content has been superseded by `doc/`, `AGENTS.md`, and the current source); history remains available in Git.

## [0.7.2] - 2026-11-02

### Changed

- Name each pass from the newest relevant task and outcome, using the previous name only to avoid meaningless rewording. Keep the existing ten-minute periodic cooldown and first-settlement check.
- Include up to two recent text tool outcomes alongside six dialogue texts, retaining the latest user goal. Redact before bounded head/tail excerpts; tool text never determines language or local fallback labels.

### Fixed

- Allow settlement naming to follow a changed outcome found only in tool results, without requiring a new user message or an assistant repetition. Quote context delimiters so embedded tool markup cannot impersonate another prompt section.

## [0.7.1] - 2026-11-02

### Changed

- Require Pi / pi-ai `^1.4.0` and Node.js `>=22.19.0`; refresh the dependency lockfile for the verified host baseline.
- Generate an initial session name in the background from the first textual request/response pair, before long-running tools finish. Refine it once using completed-task context at settlement, then retain the normal rename cooldown. Pending refinement survives reload; manual renames cancel background naming and reject stale results.

### Added

- Default-on `titleSpinner` setting. TUI titles animate as `π - ⠋ - title` during agent work and naming inference, and return to `π - title` when idle. Animation does not change saved session names or make additional model calls.
- Independent tracking of agent and naming work, immediate manual-name refresh, working-directory fallback, control-character sanitization, and timer/abort-listener cleanup on cancellation and session shutdown/reload.
- Unit and extension-integration coverage for title animation, plus offline Pi runtime and terminal checks. The runtime check also supports hoisted host dependencies.
- Explicit `language` locale for AI names, with `auto` as the default and invalid locales safely returning to automatic detection. Addresses #4.
- Optional `:minimal` / `:low` / `:medium` / `:high` / `:xhigh` / `:max` naming-model suffixes, adapted from @chuxubank’s PR #7 to the current host `streamSimple` API.

### Fixed

- Integrate terminal-title tracking with the first-response dialogue snapshot; add combined lifecycle and real TUI checks for early naming, refinement, manual replacement, late results and reload.
- Apply the normal cooldown after a completed fallback naming pass, including after reload, rather than retrying the entire model chain after every turn.
- Honor `/name` even when it repeats the generated title; only the extension's own name-change echo is ignored, including when event delivery is delayed.
- Treat not-yet-created session files as normal, while retaining safe diagnostics for other IO errors. Adapted from @LoveSnowEx’s PR #3.
- Extract a concise line from multiline model replies and keep AI/local fallback names within the same quality limit. Adapted from @git-geeky’s PR #2.

## [0.7.0] - 2026-10-19

### Added

- New opt-in `includeCustomMessages` setting (`false` by default) to include `custom_message` entries as context in the naming prompt. Set it to `true` to include all of them, or to an array of `customType` values to whitelist specific ones. Thanks to [@lmondada](https://github.com/lmondada) for [PR #8](https://github.com/ssdiwu/pi-autoname/pull/8).

### Fixed

- Ignore textless custom messages when deciding whether an initial dialogue already has a history, so image-only or empty injected messages cannot trigger naming from an assistant-only excerpt.

- Keep debug diagnostics without logging session names, conversation text, session file paths, or raw exception messages.

- Redact quoted JSON credential fields, including escaped string values, before naming requests and prevent detected credentials from becoming local fallback titles.
- Allow naming with keyless providers by calling Pi's configured model runtime through `ctx.modelRegistry.streamSimple().result()` instead of requiring an API key and using the global compat API. Verified offline against Pi 1.3.0.

- Language detection no longer lets English co-injected into a CJK user message (e.g. system warnings, error logs, or tool output that Pi places inside a user turn) outweigh the user's actual CJK intent. A user message containing any Han/Kana/Hangul is now treated as a CJK-language message; only purely-Latin user messages contribute to the English score. Fixes periodic/`/autoname` titles flipping to English when a recent user turn carried a long English warning (e.g. a `pi-di18n` compaction notice).

## [0.6.8] - 2026-07-22

### Fixed

- Detect the dominant language from user-authored natural-language messages before naming; use pi-di18n's active `/lang` locale only as an optional fallback when the user text is code-only or unavailable.

## [0.6.7] - 2026-07-22

### Fixed

- Auto-generated names now follow the language predominantly used in user messages instead of being forced by the host system locale.

## [0.6.6] - 2026-07-18

### Changed

- Auto-naming now runs after Pi's fully settled lifecycle event, cancels stale requests on session changes, and bounds the complete model fallback chain to a shared 30-second budget.
- Periodic naming compares the current title with recent context so unchanged topics keep their existing title; older unmarked sessions use recent context rather than an obsolete first exchange.
- `/name` changes are observed immediately. `respectManualName: true` now keeps a manual title until `/autoname` is explicitly invoked.
- Development tests now use Node.js built-in `node:test` directly on TypeScript. Vitest and all project development dependencies were removed.

## [0.6.5] - 2026-06-18

### Added

- Extension lifecycle tests for `session_start`, `agent_end`, cooldown gating, out-of-band `/name` detection, and current-session JSONL diagnostics.
- `readSessionFileDiagnostics()` helper to inspect the active session file's latest `session_info` and `pi-autoname-state` entries during debug runs.

### Changed

- Test scripts now use Vitest's `threads` pool so `npm test` works reliably in environments where forked workers fail to boot.

## [0.6.2] - 2026-06-08

### Fixed

- Normalize `package.json` repository metadata to the standard Git URL format expected by npm.

## [0.6.1] - 2026-06-08

### Changed

- Refresh README hero section with a cover image, tighter value proposition, and a centered install command for GitHub/npm presentation.

## [0.6.0] - 2026-06-07

### Changed (breaking)

- **Naming state machine rewritten.** The previous `false | "ai" | "fallback" | "manual"`
  union is replaced with a clean three-state model:
  `"unnamed" | "named" | "fallback"`. The `"manual"` state is gone — once
  pi-autoname is installed, automatic naming owns the session title. See
  the *Migrating from 0.5.x* note below.
- **`respectManualName` now defaults to `false`** (was `true`). After install,
  `/name` and the session-selector rename UI are still functional, but the
  next periodic rename is allowed to overwrite them. Set
  `respectManualName: true` in the config to restore the legacy sticky-rename
  behavior.
- **`debug` is now the single debug switch.** The `PI_AUTONAME_DEBUG`
  environment variable has been removed; flip `debug: true` in
  `~/.pi/agent/pi-autoname.json` to see all diagnostic output, `false` to
  silence everything.

### Added

- **`/name` grace period.** When a session is renamed out-of-band (e.g. via
  `/name`), the next `agent_end` detects the change, records a
  `user_rename` marker in the session's `pi-autoname-state` entries, and
  resets the rename cooldown. The user's choice is then preserved for a
  full `cooldownMinutes` window before the next periodic rename can
  consider overwriting it.
- **Fresh-session detection.** `session_start` now treats a session as
  fresh (`unnamed`) whenever there is no matching `pi-autoname-state`
  entry — even if the session already has a high-quality-looking name
  (e.g. a system-default derived from the cwd basename). This guarantees
  first-dialogue naming runs on every previously-unnamed session,
  including ones created before pi-autoname was installed.
- **`parseRenameMarker(data)`** extracted to `extensions/lib.ts` and
  exported. Pure function, 7 new unit tests covering all three marker
  flavors, malformed data, and missing-timestamp fallbacks.

### Tests

- 52 passing (up from 43). Added 7 `parseRenameMarker` cases + 2
  `respectManualName` / `DEFAULT_CONFIG` regression cases.

### Migration from 0.5.x

If you were relying on `respectManualName: true` (the previous default),
explicitly set it in your config:

```json
{
  "respectManualName": true
}
```

If you used `PI_AUTONAME_DEBUG=1` to enable verbose logging, set
`debug: true` in the config instead.

## [0.5.13] - 2026-06-01

### Fixed

- Audit findings and code-quality pass.
