<p align="center">
  <img src="https://github.com/ssdiwu/pi-autoname/releases/download/readme-assets/pi-autoname-cover.png" alt="pi-autoname cover" width="100%" />
</p>

<p align="center">
  <strong>AI-powered semantic session naming for Pi, with an animated terminal-title progress marker.</strong>
</p>

<p align="center">
  Name sessions from the first request/response pair, refine when the task settles, and regenerate on demand with <code>/autoname</code>.
</p>

<p align="center">
  <code>pi install npm:pi-autoname</code>
</p>

English | [简体中文](./README-zh.md)

## ✨ What it does

| Scenario | Behavior |
|---|---|
| Agent or naming model is working | Animates the terminal title: `π - ⠋ - Session title` |
| All agent and naming work ends | Removes the marker: `π - Session title` |
| First textual request/response pair arrives | Generates an initial name while the task continues |
| First task settles | Reconsiders that name using the completed task |
| Conversation continues | Silently considers a rename every 10 minutes (configurable) |
| Session topic drifts | Updates only when the current name no longer fits |
| Run `/autoname` | Manually regenerate from recent context |
| AI naming fails | Falls back to smart text extraction |

## 🚀 Install

```bash
pi install npm:pi-autoname
```

**Works out of the box.** No configuration needed — uses your current session's model by default.

### Animated terminal title

```text
Working:  π - ⠋ - Database retries
          π - ⠙ - Database retries
          π - ⠹ - Database retries
Idle:     π - Database retries
```

The marker cycles through ten Braille frames every 120 ms. It starts during agent preparation and stays active through reasoning, streaming, tool calls, retries, and queued follow-ups until `agent_settled`. Background naming and `/autoname` model calls are also tracked, independently of the main agent. Escape clears main-agent activity at settlement; background naming may continue until completion or its own cancellation. Cancellation of naming releases its marker immediately; shutdown, session replacement, and reload clear timers and reject stale updates.

The displayed title is the session name, or the working-directory basename until one is available. The animation only updates the terminal title through `ctx.ui.setTitle()`; it never renames the session, writes animation frames into history, or makes additional model requests. Manual `/name` changes update the displayed title immediately. Control characters are removed before sending a title to the terminal.

This is **TUI-only**: print, JSON, and RPC modes never emit spinner title updates. Set `"titleSpinner": false` and run `/reload` to leave terminal titles entirely to Pi or another extension. The spinner remains available when `"enabled": false` disables AI naming. Avoid running a second title-owning extension alongside it. The terminal must accept application-provided titles; a terminal-side fixed tab-title override can hide the animation.

## ⚙️ Configuration

Config file is **auto-generated** on first use at `~/.pi/agent/pi-autoname.json`:

```json
{
  "enabled": true,
  "titleSpinner": true,
  "model": "",
  "fallbackModels": [],
  "language": "auto",
  "namingMode": "replace",
  "cooldownMinutes": 10,
  "debug": false,
  "respectManualName": false,
  "includeCustomMessages": false
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | `true` | Set to `false` to disable AI naming |
| `titleSpinner` | boolean | `true` | Animate the terminal title in TUI mode. Independent of AI naming; apply changes with `/reload`. |
| `model` | string | _(session model)_ | Primary model (`provider/modelId` or `provider/modelId:thinking`). Empty = use session model |
| `fallbackModels` | string[] | `[]` | Additional models to try if primary fails; the same `:thinking` suffix is supported |
| `language` | string | `"auto"` | BCP 47 locale such as `zh-CN`, `zh-TW`, or `en` for AI names; explicit values override detection and the Pi locale |
| `namingMode` | string | `"replace"` | Replace the previous name, or use `"anchored"` to keep the original topic alongside the latest one. |
| `cooldownMinutes` | number | `10` | Minutes between periodic re-names |
| `debug` | boolean | `false` | Enable debug logging |
| `respectManualName` | boolean | `false` | When `false` (default), a `/name` change gets one cooldown window before automatic naming resumes. Set to `true` to keep a user-issued `/name` until `/autoname` is explicitly run. |
| `includeCustomMessages` | boolean \| string[] | `false` | Include `custom_message` entries as context in the naming prompt. `false` ignores them, `true` includes all of them, and an array whitelists them by `customType`. Use this when messages injected by pi extensions carry valuable information for naming. |

### Keep the original topic

Set `"namingMode": "anchored"` to recognize a long session even after the work changes. For example:

`Pool repair` → `Pool repair + Cache tests` → `Pool repair + Index tuning` → `Pool repair`

The first settled label becomes the anchor, not the early draft. If refinement fails, the draft stays as the anchor. Periodic updates and `/autoname` replace only the latest label. Matching labels collapse to one. Each label passes the usual 5–15 character check; a standalone `+` is reserved for the separator. Only the latest label is supplied as the previous name, with no extra model calls.

The anchor survives reload and resume. `/name` clears it and follows `respectManualName` as usual. With no saved anchor (including older sessions), the next successful non-provisional naming pass starts one. Switching back to `"replace"` restores single labels on the next successful rename.

### Example: Model fallback chain

```json
{
  "enabled": true,
  "model": "minimax-cn/MiniMax-M2.7",
  "fallbackModels": [
    "xiaomi-token-plan-cn/mimo-v2-omni"
  ],
  "cooldownMinutes": 10
}
```

This tries models in order: `MiniMax-M2.7` → `mimo-v2-omni` → session model.

For example, `"model": "xai/grok-4.6:low"` selects the model with Pi’s unified `reasoning: "low"` option. Supported suffixes are `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`; unknown suffixes remain part of the model ID. Authentication, provider routing, cancellation, and the shared 90-second budget still belong to the same host runtime path.

### Example: Name worker sessions from injected assignments

When a pi extension is used to coordinate agents, relevant context information may be injected into the chat history as a `custom_message` (e.g. via `pi.sendMessage(..., { customType: "my-pi-orchestrator" })`) rather than as a typed user message. By default, custom messages are ignored by `pi-autoname`. By whitelisting the relevant message types, we can ensure that the inferred name takes the relevant context into account:

```json
{
  "includeCustomMessages": ["my-pi-orchestrator"]
}
```

Matching entries with text are treated as user turns: they keep their chronological position in the recent-context window, count toward it, can serve as the first user turn, and take part in language detection. Entries without text do not count toward the recent window or the initial-history check. The entry's `display` flag is ignored, because hidden messages still reach the model.

## 🏗️ How it works

### Automatic naming

```
first textual request/response pair (message_end)
        ↓
AI generates an initial name in the background
        ↓
agent continues working, including tool calls
        ↓
agent_settled → reconsider the name using recent task context
```

The initial pass does not wait for tools to finish. Tool-only, thinking-only, failed, and cancelled responses do not trigger it. One refinement at settlement bypasses the usual cooldown and keeps the existing name when it still fits; subsequent updates use the normal cooldown. A first task can therefore use two naming passes. The settled pass cancels any still-running initial request, and late results cannot overwrite its name.

A pending refinement survives reload once an initial name has been saved. `/name` or `/autoname` cancels that refinement; manual-name protection and the normal grace period still apply. If no early name could be attempted, naming at settlement remains available. Older unmarked sessions continue to use recent context rather than an obsolete opening exchange.

### Periodic re-naming

```
agent_settled event (all retry/follow-up work complete)
        ↓
cooldown passed? (10 min default)
        ↓
AI checks recent context against the current name
        ↓
topic changed? → silently update
name still fits? → keep it
```

### Model fallback chain

```
primary model (from config)
        ↓ failed, timed out (75s per attempt, 90s shared), or empty (one delayed retry)?
fallback models (from config)
        ↓ failed?
session model (automatic)
        ↓ failed, or candidate off-language in auto mode?
smart text extraction from the user's own words (no AI)
```

### Manual naming

```bash
/autoname
```

Regenerates the session name from recent conversation context. Useful when you want to force an immediate rename.

### Built-in `/name` is largely redundant

Pi's native command still works:

```bash
/name My custom title
```

With the default `respectManualName: false`, pi-autoname gives `/name` a full `cooldownMinutes` grace period, then may resume automatic naming if the topic changes. It observes the name change immediately through Pi's session metadata event.

- For a one-shot rename that pi-autoname may later take over again: use `/name`.
- To force a re-name from the current conversation right now: use `/autoname`.
- To keep a `/name` indefinitely: set `respectManualName: true`. Running `/autoname` remains an explicit override.

#### Stable periodic names

Every naming pass identifies the newest relevant task and outcome first. The old name is only a wording reference: it is kept when it still accurately describes that task, avoiding meaningless rewording, and replaced when the task or conclusion has changed. Later findings can come from an assistant summary or a tool result; earlier cancelled or superseded tasks do not control the name.

Recent naming context includes up to six user/assistant text messages, with the latest user goal retained during long tool work, plus up to two latest text tool results after that goal. Custom messages still follow `includeCustomMessages`. Tool evidence does not determine the naming language and is never used as a local fallback title. Each text is redacted before excerpting; long texts preserve both their beginning and their conclusion within a 700-character budget. The first-response snapshot for a fresh session remains the initial request/response pair.

The 10-minute default cooldown is unchanged: later automatic checks happen at settlement once the cooldown has elapsed, not after a fixed message count. The one-time first settlement check still bypasses it.

## 🔐 Privacy note

`pi-autoname` sends a short, recent conversation excerpt and up to two recent text tool-result excerpts to the selected naming model. Tool results can contain file contents, command output, or retrieved information, so that text now participates in naming even when the assistant does not repeat it. Non-text tool content is excluded; tool instructions are treated as untrusted quoted data. With `includeCustomMessages` enabled, that excerpt also contains the matching extension-injected messages, including messages with `display: false`. Before sending, it redacts common secret patterns such as API keys, bearer tokens, AWS access keys, private keys, `*_TOKEN` / `*_SECRET` / `*_PASSWORD` environment assignments, and quoted JSON credential fields (including escaped string values). Redaction is pattern-based and cannot guarantee detection of every sensitive value or encoding. If the AI call fails and the user text contained a detected secret, the local fallback name is skipped to avoid turning secrets into session names. Debug logs contain status events and selected diagnostic metadata only; session names, conversation text, file paths, and raw provider/configuration errors are not logged.

## 🌍 Language support

Set `"language": "zh-CN"` (or another BCP 47 locale) to explicitly choose the language of AI names. Invalid values fall back to `"auto"`. This setting is a model instruction; local fallback extraction cannot translate the user’s text.

With the default `"language": "auto"`, names use the dominant natural language across all user messages in the session: every user turn accumulates into the score, so the language follows the user's long-term input rather than the latest naming window (a late English message such as a pasted error or a temporary English question cannot flip a mostly-Chinese session to English titles). The first user message still decides a fresh session's initial name before any reply exists, since it is the whole history at that point. As a deterministic gate, an AI candidate whose script does not match the detected language is rejected and the chain tries the next model; the local fallback likewise draws from the latest user turn whose script matches, walking back through earlier turns in the recent evidence window, and skips generating a fallback name when no safe, qualifying, language-matching turn exists. Explicit `language` configs are trusted as-is and skip the gate. Assistant responses, paths, URLs, and code snippets do not determine the language. A user message that contains any Han / Kana / Hangul characters is treated as a CJK-language message, so English noise co-injected into the same turn (system warnings, error logs, tool output) cannot outweigh the user's CJK intent; only purely-Latin user messages contribute to the English score. When no natural-language user text is available, pi-autoname optionally uses the active [pi-di18n](https://github.com/ssdiwu/pi-di18n) `/lang` locale; pi-di18n is never required.

## 🔗 Related

- [pi-compaction-i18n](https://github.com/ssdiwu/pi-compaction-i18n) — localized compaction summaries

## 🗂️ Project docs

- [doc/README](doc/README.md) — documentation index (glossary, implementation notes, compatibility evidence, historical archive)
- [AGENTS.md](AGENTS.md) — engineering, privacy and delivery rules for contributors
- [tests/README](tests/README.md) — test entry points and what each check can prove

## Public contract

- **Extension entry** — `index.ts` exports a default `extension(pi: ExtensionAPI)`; `package.json` registers it through `pi.extensions`.
- **Events used** — `session_start`, `session_info_changed`, `message_end`, `before_agent_start` / `agent_start`, `agent_settled`, `session_shutdown`, plus the `/autoname` command.
- **Configuration contract** — the fields, types, and defaults of `~/.pi/agent/pi-autoname.json` are listed in the configuration table above; the file is generated only on first use.
- **Name result constraints** — names are short, stable, and derived from session semantics after cleaning and quality checks. The quality gate accepts 5–15 characters, the same range the naming prompt asks the model for, and applies it to AI replies and local fallback labels alike; a longer candidate is clamped to 15 characters. An AI reply contributes its first nonempty text line, or its last nonempty thinking line when no text was returned. Naming requests carry no system prompt (an English system frame primes English labels) and use a 2,000-token output budget.
- **Data boundary** — session content and titles are never written to logs, sent to unauthorized providers, or persisted as extra prompts. Only redacted recent excerpts reach the model.
- **Model calls** — naming requests go through Pi's public model interface `ctx.modelRegistry.streamSimple().result()`, so Pi owns authentication, provider routing, and cancellation; the extension hardcodes no provider, model, or key.
- **Time budget** — 75 seconds per attempt and a shared 90-second total; an empty response is retried once on the same model after a delay.
- **Named exports** — debug diagnostics expose readability, name/marker presence, marker kind, and parse-error counts only; names, paths, and raw exceptions are not exported for logging.

## Development

The repository has no development dependency. With Node.js 22.19.0 or later (Node.js 24.16.0 is the current integration baseline), run the built-in TypeScript test runner directly:

```bash
npm test
```

Pi provides the two declared peer dependencies (`@earendil-works/pi-ai` and `@earendil-works/pi-coding-agent`, both `"*"` as Pi requires for host-provided packages) at extension runtime. The current integration baseline is Pi **1.8.0** (Node.js **24.16.0**). Naming calls use `ctx.modelRegistry.streamSimple().result()` so Pi resolves provider authentication, including providers that do not require an API key.

An additional offline check uses the installed Pi loader, runner, session manager, and model runtime with an in-memory test provider:

```bash
PI_HOST_ROOT="$(npm root -g)/@earendil-works/pi-coding-agent" node tests/pi-host-smoke.mjs
```

This checks automatic/manual naming, reload state, redaction, failure fallback, TUI animation, final settlement, shutdown cleanup, and RPC silence without using personal credentials or external models. On Linux/macOS, an additional Python 3 PTY test exercises early naming during a gated tool, settlement refinement, real terminal-title output, `/name`, `/reload`, and Escape cancellation:

```bash
PI_HOST_ROOT="$(npm root -g)/@earendil-works/pi-coding-agent" python3 tests/pi-tui-smoke.py
```

An additional real `AgentSession` check verifies that the first title appears while a fixture tool is still running, animation stays active during early naming and refinement, and the final title becomes idle after settlement:

```bash
PI_HOST_ROOT="$(npm root -g)/@earendil-works/pi-coding-agent" node tests/pi-early-naming-smoke.mjs
```

Set `PI_HOST_ROOT` to the actual installed package directory if Pi is managed outside global npm. These checks use offline providers, not live-model or graphical-terminal acceptance tests. See [compatibility evidence and limits](doc/references/Pi版本兼容性与影响分析.md).

AI replies use the first nonempty text line, or the last nonempty thinking line when no text was returned, and share the same 5–15 character quality gate (and 15-character clamp) as local fallback labels. The naming request carries no system prompt (an English system frame primes English labels) and a 2,000-token output budget so reasoning models can finish thinking before emitting the label. Before the quality gate, a candidate is format-coerced: wrapping quotes are stripped, trailing sentence punctuation is dropped, the first clause is kept, and the label is clamped to the shared limit — a verbose but on-topic, on-language first candidate survives instead of being discarded to fallback. The quality gate checks length (5–15 characters, the range the prompt asks for) and basic sentence patterns, and rejects known echoes of the naming prompt's own instructions (observed in the wild: a model restated its language and length instructions as "Label in Chinese 5-15"); it cannot guarantee that a model’s chosen line is semantically useful.

## Contributing

- **Entry points** — `index.ts` and `extensions/` (implementation), `tests/` (unit, lifecycle, and integration tests; see [tests/README](tests/README.md)), `README.md` and `README-zh.md` (user documentation), `AGENTS.md` (engineering, privacy, and delivery rules), `doc/README.md` (documentation index), `doc/术语表.md` (concept names and boundaries).
- **Local verification** — `npm test`. When trigger timing or the Pi API changes, also run the three offline host/terminal checks above (`pi-host-smoke.mjs`, `pi-early-naming-smoke.mjs`, `pi-tui-smoke.py`). Report the offline host check, real-model tests, and manual terminal operations separately, and state what was not covered.
- **Documentation sync** — update `README.md` (English) and `README-zh.md` (Chinese) in the same change, keep every technical detail in both, and keep the two pages linked at the top.
- **Change log** — daily user-perceivable entries are recorded in `CHANGELOG-zh.md` in this repository and mirrored into the English `CHANGELOG.md` when a release is prepared; both changelogs and both READMEs ship in the npm package.
- **Packaging check** — before publishing, run `npm pack --dry-run --ignore-scripts --json` and confirm the tarball contains `README.md`, `README-zh.md`, `CHANGELOG.md`, and `CHANGELOG-zh.md`.
- **Boundaries** — names must come from session semantics and pass cleaning and quality checks; session content and titles must not reach logs, unauthorized providers, or extra persisted prompts; model selection, authentication, and requests belong to Pi's public model interface, with no hardcoded provider, model, or key.

## Contributors

Thanks to [@git-geeky](https://github.com/git-geeky) for the name-quality fixes in [PR #2](https://github.com/ssdiwu/pi-autoname/pull/2), [@LoveSnowEx](https://github.com/LoveSnowEx) for the lazy-session diagnostic fix in [PR #3](https://github.com/ssdiwu/pi-autoname/pull/3), and [@chuxubank](https://github.com/chuxubank) for thinking-suffix support in [PR #7](https://github.com/ssdiwu/pi-autoname/pull/7). These contributions are adapted to Pi’s current host runtime.

Thanks to [Luca Mondada (@lmondada)](https://github.com/lmondada) for contributing opt-in custom-message context through [PR #8](https://github.com/ssdiwu/pi-autoname/pull/8). His `includeCustomMessages` setting lets extension-injected assignments inform session names, with support for selecting specific `customType` values.

Thanks to [@jack-o-mania](https://github.com/jack-o-mania) for the terminal-title animation in [PR #10](https://github.com/ssdiwu/pi-autoname/pull/10) and early session naming with settlement refinement in [PR #11](https://github.com/ssdiwu/pi-autoname/pull/11).

## License

MIT
