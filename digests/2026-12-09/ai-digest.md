# 📡 AI Ecosystem Digest — 2026-12-09

> Generated 2026-12-09 07:30 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,578 | 23 | 5 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,710 | 16 | 3 | 50 | 9 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,805 | 0 | 0 | 0 | 3 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,536 | 10 | 9 | 0 | 5 |
| [OpenCode](https://github.com/anomalyco/opencode) | 231,917 | 18 | 5 | 9 | 4 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,231 | 18 | 6 | 6 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,889 | 385 | 167 | 197 | 3 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 269,448 | 20 | 2 | 0 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,539 | 47 | 45 | 13 | 1 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,605 | 36 | 29 | 28 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 138,376 | 24 | 25 | 38 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 189,677 | 9 | 4 | 6 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,790 | 24 | 17 | 86 | 2 |
| [Unsloth](https://github.com/unslothai/unsloth) | 82,625 | 27 | 15 | 136 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,238 | 6 | 4 | 3 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,667 | 6 | 21 | 9 | 0 |

---

## ✨ Highlights

- **Claude Code** released [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340), addressing various bugs and improving functionality.
- **OpenAI Codex** had multiple releases including [rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0) and [rust-v0.177.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.1), showcasing ongoing updates to its capabilities.
- **GitHub Copilot CLI** saw a series of releases up to [v1.0.124-3](https://github.com/github/copilot-cli/releases/tag/v1.0.124-3) as it continues to enhance its functionalities.
- In **vLLM**, the issue [#72719](https://github.com/vllm-project/vllm/issues/72719) regarding NaN logits during structured-output requests received significant attention with 16 comments, highlighting a critical bug affecting users.
- **OpenClaw** reported the issue [#216203](https://github.com/openclaw/openclaw/issues/216203), where the CLI ignores certain configurations, triggering 6 comments from the community.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,578 · **Open issues:** 14,249 · **Last push:** 4h ago

On December 9, 2026, Claude Code released version 2.1.340, introducing several key updates: admins can now lock the effort level for their organizations through the new `lockedEffortLevel` setting, and Google sign-in has been added for organizations using Vertex AI managed within the Anthropic Enterprise Admin Console. Additionally, users will receive warnings if a plugin cannot be installed. No pull requests were merged during this period, but several significant issues were raised, including a bug (#115676) where the Claude Desktop app misrepresents a 5-hour usage limit as a monthly limit, and a request for enhanced browser access to an editor and GUI desktop inside cloud or sandboxed sessions (#115230). Overall, the day showcased meaningful enhancements while also highlighting areas needing attention from the development team.

#### 🚀 New Releases
- [v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) v2.1.340

#### 🐛 New Issues
- [#115676](https://github.com/anthropics/claude-code/issues/115676) [BUG] Claude Desktop: 5-hour usage limit incorrectly displayed as monthly limit `bug` `platform:macos` `area:desktop` 💬3
- [#115625](https://github.com/anthropics/claude-code/issues/115625) Cloud stop check tells agents to commit as Claude when the repo signs with the user's own key `bug` `area:claude-code-web` `platform:web` `git` 💬3
- [#115622](https://github.com/anthropics/claude-code/issues/115622) Browser action rules bar test payments on a Shopify development store's hosted checkout, even with owner permission `enhancement` `platform:windows` `area:chrome` 💬3
- [#115231](https://github.com/anthropics/claude-code/issues/115231) [FEATURE] Re-inject a guardrail file into context on every model turn `enhancement` `platform:windows` `area:core` 💬1
- [#115230](https://github.com/anthropics/claude-code/issues/115230) [FEATURE] Browser access to an editor and GUI desktop inside cloud or sandboxed sessions `enhancement` `area:claude-code-web` 💬1
- [#115699](https://github.com/anthropics/claude-code/issues/115699) Claude can read Apple Health only from the iPhone app. Projects, desktop, and C… `enhancement` `platform:macos`
- [#115698](https://github.com/anthropics/claude-code/issues/115698) [Bug] Opus response quality appears degraded over the past week `bug` `platform:macos` `area:model` `needs-info`
- [#115697](https://github.com/anthropics/claude-code/issues/115697) merge (or split!) projects once created? `enhancement`
- [#115696](https://github.com/anthropics/claude-code/issues/115696) [FEATURE] Claude Code Projects (beta): shared repo-level context across multiple Projects on the same repo `enhancement`
- [#115695](https://github.com/anthropics/claude-code/issues/115695) i cant create an organization wide project] `bug` `needs-info`
- [#115694](https://github.com/anthropics/claude-code/issues/115694) [FEATURE] Plugin API: PromptOrigin should tell the desktop app's own messages from a person's prompt `enhancement` `platform:macos` `area:plugins` `area:desktop`
- [#115693](https://github.com/anthropics/claude-code/issues/115693) Hi, I’m running Claude Code locally on Windows to read and edit files in a loca… `bug` `platform:windows` `needs-info`
- [#115692](https://github.com/anthropics/claude-code/issues/115692) Cloud sessions can't notify or message the local session that started them `enhancement` `area:claude-code-web` `area:desktop`
- [#115691](https://github.com/anthropics/claude-code/issues/115691) [Bug] Cyber safeguards false-positive on defensive hardening work, blocking benign messages session-wide `bug` `platform:macos` `area:model` `area:security`
- [#115689](https://github.com/anthropics/claude-code/issues/115689) Feedback from using "projects" feature `enhancement`
- [#115690](https://github.com/anthropics/claude-code/issues/115690) why usage plan non active ? `question` `area:auth`
- [#115688](https://github.com/anthropics/claude-code/issues/115688) keeps logging out of vine
- [#115687](https://github.com/anthropics/claude-code/issues/115687) [Bug] Simple "hi" message incorrectly flagged `bug` `platform:macos` `area:model`
- [#115686](https://github.com/anthropics/claude-code/issues/115686) [BUG] Windows desktop app: main process dies repeatedly with 0xC0000374 (heap corruption), on 18.35363.2 and 18.57950.1 `bug`
- [#115685](https://github.com/anthropics/claude-code/issues/115685) Assistant omitted key exhibits from a court filing that it had just used in a parallel case `bug` `area:model`
- [#115684](https://github.com/anthropics/claude-code/issues/115684) [FEATURE] VSCode extension: compaction must not erase bookmarked messages `enhancement` `platform:vscode` `area:vscode`
- [#115683](https://github.com/anthropics/claude-code/issues/115683) Option to disable mouse click selection in AskUserQuestion / select menus only `enhancement` `platform:macos` `area:tui`
- [#115682](https://github.com/anthropics/claude-code/issues/115682) Bug Report: Opus 5.5 Reported Broken, No Details Provided `bug` `platform:windows` `needs-info`

#### 🔒 Closed Issues
- [#113964](https://github.com/anthropics/claude-code/issues/113964) [BUG] VS Code extension /mcp dialog fails with `error: unknown option '--scope'` when adding server on Windows
- [#102566](https://github.com/anthropics/claude-code/issues/102566) [FEATURE] Detect diverging threads and offer to fork them into seeded conversations
- [#104247](https://github.com/anthropics/claude-code/issues/104247) /permissions dialog lists every permission rule twice (and logs each deletion twice)
- [#111704](https://github.com/anthropics/claude-code/issues/111704) [BUG] Desktop (macOS): closing the last tab in the right pane leaves the pane open instead of showing the activity panel
- [#115687](https://github.com/anthropics/claude-code/issues/115687) [Bug] Simple "hi" message incorrectly flagged

### OpenAI Codex (`openai/codex`)

**Stars:** 137,710 · **Open issues:** 29,920 · **Last push:** <1h ago

Today marked the release of several new versions of the Rust Codex, including rust-v0.175.0, which introduced the ability to run Cloud tasks from scripts using `codex exec --cloud`, resume existing Cloud threads, and stream results as JSON. Additionally, version 0.177.0-alpha.1 was made available. Significant merged pull requests included enhancements for preserving sandbox metadata while resuming workers and enabling mentions for installed plugins in Codex Cloud. A notable new issue reported is a regression in version 0.175.0 related to path handling with dots in quoted paths, which has drawn attention in the community.

#### 🚀 New Releases
- [rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0) 0.175.0
- [rust-v0.177.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.1) 0.177.0-alpha.1
- [rust-v0.176.0-alpha.45](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.45) 0.176.0-alpha.45
- [rust-v0.176.0-alpha.44](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.44) 0.176.0-alpha.44
- [rust-v0.176.0-alpha.43](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.43) 0.176.0-alpha.43
- [rust-v0.176.0-alpha.42](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.42) 0.176.0-alpha.42
- [rust-v0.176.0-alpha.41](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.41) 0.176.0-alpha.41
- [rust-v0.176.0-alpha.40](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.40) 0.176.0-alpha.40
- [rust-v0.175.0-alpha.28.1](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.28.1) 0.175.0-alpha.28.1

#### ✅ Merged PRs
- [#66580](https://github.com/openai/codex/pull/66580) Defer current-time tool discovery in Code Mode
- [#66576](https://github.com/openai/codex/pull/66576) Preserve sandbox metadata protections when resuming workers
- [#66567](https://github.com/openai/codex/pull/66567) Enable mentions for installed plugins in Codex Cloud
- [#66565](https://github.com/openai/codex/pull/66565) Keep live TUI thread views for side chats
- [#66562](https://github.com/openai/codex/pull/66562) Support numeric counts in TUI Vim mode
- [#66559](https://github.com/openai/codex/pull/66559) Preserve plugin mentions across Codex TUI submission and recall
- [#66558](https://github.com/openai/codex/pull/66558) Add an account plugin catalog for the Cloud picker
- [#66555](https://github.com/openai/codex/pull/66555) Keep live TUI thread views when switching conversations
- [#66553](https://github.com/openai/codex/pull/66553) Stabilize CLI and TUI startup tests
- [#66550](https://github.com/openai/codex/pull/66550) Skip MCP server lookup for skills without MCP dependencies
- [#66548](https://github.com/openai/codex/pull/66548) Set the MCP server working directory in tool scenario tests
- [#66547](https://github.com/openai/codex/pull/66547) Include a local environment in MCP interaction tests
- [#66545](https://github.com/openai/codex/pull/66545) Keep native clipboard contents available on OpenBSD
- [#66542](https://github.com/openai/codex/pull/66542) Disable system proxy fallback in TUI analytics tests
- [#66541](https://github.com/openai/codex/pull/66541) Wait for model startup in TUI session and steer tests
- [#66540](https://github.com/openai/codex/pull/66540) Verify the file path in the Kitty pet rendering test
- [#66536](https://github.com/openai/codex/pull/66536) Show automation review cards in Dot conversations
- [#66532](https://github.com/openai/codex/pull/66532) Carry the source turn's cyber access program into composer predictions
- [#66531](https://github.com/openai/codex/pull/66531) Send queued steers in the first request after auto-compaction
- [#66529](https://github.com/openai/codex/pull/66529) Check UI Tree fixtures against pinned React layouts
- [#66530](https://github.com/openai/codex/pull/66530) Allow hosts to restrict tools per model step
- [#66528](https://github.com/openai/codex/pull/66528) Expand UI Tree visual regression coverage
- [#66527](https://github.com/openai/codex/pull/66527) Expand UI tree renderer test coverage
- [#66523](https://github.com/openai/codex/pull/66523) Add visual reviews and regeneration for UI Tree fixtures
- [#66524](https://github.com/openai/codex/pull/66524) Compare UI Tree fixture captures against verified baselines
- [#66522](https://github.com/openai/codex/pull/66522) Add visual fixtures for the TUI's UI Tree renderer
- [#66521](https://github.com/openai/codex/pull/66521) Test TUI status line reflow and rendering across resizes
- [#66519](https://github.com/openai/codex/pull/66519) Bound MCP tool call arguments and errors in paginated history
- [#66517](https://github.com/openai/codex/pull/66517) Omit hook-controlled shell and patch arguments from model metadata
- [#66514](https://github.com/openai/codex/pull/66514) Keep the `never` approval warning when network access is restricted
- [#66513](https://github.com/openai/codex/pull/66513) Export OpenTelemetry signals through the managed gateway
- [#66512](https://github.com/openai/codex/pull/66512) Capture inline audio transcripts for Guardian approvals
- [#66510](https://github.com/openai/codex/pull/66510) Keep parked TUI thread views up to date
- [#66505](https://github.com/openai/codex/pull/66505) Capture turn critical-path timing for Code Mode
- [#66499](https://github.com/openai/codex/pull/66499) Retry transient Apple notarization reads
- [#66498](https://github.com/openai/codex/pull/66498) Preserve native web search when Search MCP cannot take over
- [#66497](https://github.com/openai/codex/pull/66497) Harden CI downloads and streamline exec-server release lookups
- [#66496](https://github.com/openai/codex/pull/66496) Let direct Noise clients resume still-attached exec-server sessions
- [#66492](https://github.com/openai/codex/pull/66492) Batch Windows read-deny glob matching
- [#66491](https://github.com/openai/codex/pull/66491) Honor `CODEX_POWERSHELL_PATH` when selecting the Windows shell
- [#66488](https://github.com/openai/codex/pull/66488) Support pinning the inner Linux sandbox helper by file descriptor
- [#66489](https://github.com/openai/codex/pull/66489) Refactor TUI thread switching and fix streamed plan consolidation
- [#66487](https://github.com/openai/codex/pull/66487) Index lookups during rollout trace replay
- [#66486](https://github.com/openai/codex/pull/66486) Log executable deny-prefix matches for Windows sandbox launches
- [#66485](https://github.com/openai/codex/pull/66485) Honor disabled app defaults for apps configured only by plugins
- [#66483](https://github.com/openai/codex/pull/66483) Remove the concurrency cap on plugin loading
- [#66482](https://github.com/openai/codex/pull/66482) Tag plugin archive verification telemetry with catalog scope
- [#66481](https://github.com/openai/codex/pull/66481) Move turn metadata extraction into the app-server protocol crate
- [#66480](https://github.com/openai/codex/pull/66480) Default to manual approval review
- [#66479](https://github.com/openai/codex/pull/66479) Make custom statusline row spacing consistent

#### 🐛 New Issues
- [#66554](https://github.com/openai/codex/issues/66554) 0.175.0 regression: `-c projects."<path>".…` rejected when the quoted path contains a dot `bug` `CLI` `config` 💬3
- [#66570](https://github.com/openai/codex/issues/66570) Feature request: Allow Remote Control hosts to opt into ExternalSandbox for new and resumed threads `enhancement` `sandbox` `CLI` `app-server` 💬2
- [#66572](https://github.com/openai/codex/issues/66572) Codex is extremely slow to respond after submitting a request, but only on this account `bug` `app` `performance` 💬2
- [#66582](https://github.com/openai/codex/issues/66582) Codex VS Code Extension – Unable to Read Local Project Files `bug` `windows-os` `extension` `tool-calls` 💬1
- [#66579](https://github.com/openai/codex/issues/66579) Persistent server_overloaded errors since October — Codex Desktop and ChatGPT Work unusable despite available Plus limits `bug` `app` `connectivity` 💬1
- [#66577](https://github.com/openai/codex/issues/66577) Codex makes false claims about test coverage despite explicit evidence-first instructions `bug` `model-behavior` `app` 💬1
- [#66575](https://github.com/openai/codex/issues/66575) Arabic RTL rendering is incorrect in Codex CLI input, responses, and tables `bug` `TUI` `CLI` 💬1
- [#66537](https://github.com/openai/codex/issues/66537) Starting then stopping dictation loses focus in chat message field `bug` `app` 💬1
- [#66574](https://github.com/openai/codex/issues/66574) [Feature Request] macOS – Live elapsed task timer in the prompt composer `enhancement` `app` 💬1
- [#66573](https://github.com/openai/codex/issues/66573) Desktop App: right-click a task → "Rename from chat" to retitle a thread from its conversation `enhancement` `app` `session` 💬1
- [#66571](https://github.com/openai/codex/issues/66571) Blocked from using ChatGPT `bug` `app` 💬1
- [#66568](https://github.com/openai/codex/issues/66568) [Windows] Completed in-chat scheduled replies appear only after Ctrl+F search `bug` `windows-os` `app` `session` 💬1
- [#66581](https://github.com/openai/codex/issues/66581) [Feature request] Browse all plugins from a developer by tapping their name `enhancement` `iOS` `skills`
- [#66578](https://github.com/openai/codex/issues/66578) Windows elevated sandbox does not honor writable_roots for external AppData directory `bug` `windows-os` `extension` `sandbox`
- [#66569](https://github.com/openai/codex/issues/66569) [Windows] Codex Desktop cannot resume a chat after it was opened in VS Code Agent Host `bug` `windows-os` `app` `session`
- [#66566](https://github.com/openai/codex/issues/66566) Codex Cloud regression: read-only output directory breaks native file previews in 100% of tested new projectless tasks `bug` `codex-web` `sandbox`

#### 🔒 Closed Issues
- [#66573](https://github.com/openai/codex/issues/66573) Desktop App: right-click a task → "Rename from chat" to retitle a thread from its conversation
- [#55506](https://github.com/openai/codex/issues/55506) [Cursor][Windows] Codex 26.721.30844 crashes in multi-root workspaces: process is not defined
- [#66568](https://github.com/openai/codex/issues/66568) [Windows] Completed in-chat scheduled replies appear only after Ctrl+F search

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,805 · **Open issues:** 817 · **Last push:** 6h ago

On December 9, 2026, Gemini CLI released three versions: v0.73.0-nightly.20261209.g47337ee16, v0.74.0-preview.0, and v0.73.0. The nightly release introduced a change to omit global npm/npx from the default sandbox image, while the v0.74.0-preview.0 version added a time limit to web search functionality and refactored the Docker setup to use a clean multi-stage Node 22 runtime. Additionally, v0.73.0 included enhancements such as quoting the IDE CLI command path on Windows. There were no merged pull requests or new issues reported today, indicating a routine day for the project.

#### 🚀 New Releases
- [v0.73.0-nightly.20261209.g47337ee16](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261209.g47337ee16) Release v0.73.0-nightly.20261209.g47337ee16
- [v0.74.0-preview.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.0-preview.0) Release v0.74.0-preview.0
- [v0.73.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0) Release v0.73.0

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,536 · **Open issues:** 2,207 · **Last push:** 2h ago

On December 9, 2026, GitHub Copilot CLI released updates v1.0.124-3, v1.0.124-2, and v1.0.124-1, introducing several enhancements including the ability to view and edit filesystem rules for all operating systems without affecting others, and implementing voice dictation for free-text prompts. The updates also improved usability by keeping chat input visible during project extension recovery and providing warnings when the selected model does not support certain reasoning settings. Notably, a new issue was reported regarding the Trusted VS Code workspace skipping the folder trust prompt, which prevents MCP servers from loading, indicating potential workflow disruptions for users. Other issues raised include exit codes related to `--sandbox` on Windows and Ctrl+V not functioning in free-text responses.

#### 🚀 New Releases
- [v1.0.124-3](https://github.com/github/copilot-cli/releases/tag/v1.0.124-3) 1.0.124-3
- [v1.0.124-2](https://github.com/github/copilot-cli/releases/tag/v1.0.124-2) 1.0.124-2
- [v1.0.124-1](https://github.com/github/copilot-cli/releases/tag/v1.0.124-1) 1.0.124-1
- [v1.0.124-0](https://github.com/github/copilot-cli/releases/tag/v1.0.124-0) 1.0.124-0
- [v1.0.123](https://github.com/github/copilot-cli/releases/tag/v1.0.123) 1.0.123

#### 🐛 New Issues
- [#5712](https://github.com/github/copilot-cli/issues/5712) Trusted VS Code workspace skips the folder trust prompt, so workspace MCP servers (.mcp.json) never load `area:permissions` `area:mcp` 💬1
- [#5707](https://github.com/github/copilot-cli/issues/5707) `--sandbox` on Windows: every shell command exits 0xC0000142 when the CLI runs in a scheduled task without a logged-on user `area:permissions` `area:non-interactive` `area:platform-windows` 💬1
- [#5715](https://github.com/github/copilot-cli/issues/5715) Feature request: allow agents to send custom notifications via the desktop app `triage`
- [#5714](https://github.com/github/copilot-cli/issues/5714) Interactive mode: Claude Opus 5.5 thinking blocks come back empty (signature only), so no reasoning is shown; `-p` still gets thinking text `triage`
- [#5713](https://github.com/github/copilot-cli/issues/5713) Enter is ignored on a permission prompt taller than the terminal `area:permissions` `area:terminal-rendering`
- [#5711](https://github.com/github/copilot-cli/issues/5711) Ctrl+V does not paste text into ask_user free-text answers `area:input-keyboard`
- [#5709](https://github.com/github/copilot-cli/issues/5709) Allow agents to add a participant to an existing built-in calendar event
- [#5708](https://github.com/github/copilot-cli/issues/5708) Expose built-in calendar event descriptions and meeting links to agents
- [#5706](https://github.com/github/copilot-cli/issues/5706) Let the agent see queued messages (read-only) before it finishes a task `area:context-memory`
- [#5705](https://github.com/github/copilot-cli/issues/5705) Ask again before running repository hooks or MCP servers that changed after the folder was trusted `area:permissions` `area:plugins` `area:mcp`

#### 🔒 Closed Issues
- [#2959](https://github.com/github/copilot-cli/issues/2959) Feature request: expand timeline by default (shell command output)
- [#4961](https://github.com/github/copilot-cli/issues/4961) Theme follows OS apps theme instead of terminal background on Windows, leaving text unreadable after a mid-session switch (still present in 1.0.89-1)
- [#5619](https://github.com/github/copilot-cli/issues/5619) Sandbox credential proxy leaf certificates lack Authority Key Identifier, rejected by Python 3.13+ (`VERIFY_X509_STRICT`)
- [#5521](https://github.com/github/copilot-cli/issues/5521) Linux: Perforce depot wildcards are misclassified as UNC paths and blocked by content exclusion
- [#2623](https://github.com/github/copilot-cli/issues/2623) Condensed timeline display option for autopilot mode
- [#4818](https://github.com/github/copilot-cli/issues/4818) Remote/HTTP MCP servers (e.g. atlassian) are stranded 'failed' after every /clear or session relaunch
- [#5325](https://github.com/github/copilot-cli/issues/5325) session.metadata.getContextAttribution / getContextHeaviestMessages fail with "unknown variant memory" when memories are loaded
- [#5573](https://github.com/github/copilot-cli/issues/5573) Support hold-Space and Ctrl+Space voice dictation in clarification-dialog "Other" and free-text answers
- [#5572](https://github.com/github/copilot-cli/issues/5572) Voice dictation sometimes transcribes accented English into another language

### OpenCode (`anomalyco/opencode`)

**Stars:** 231,917 · **Open issues:** 4,279 · **Last push:** 1h ago

On December 9, 2026, OpenCode released version 2.5.0, introducing significant updates like a single connection per remote MCP server, reducing the connection load across multiple open directories. Additionally, the new terminal client `opencode-native` achieved a preview stage with version 0.1.0-preview.3, designed for Linux x64 with cross-platform support forthcoming. Notable merged features included a fix for the header-less 'Npm.add Git install timeout' and adding new functionalities to manage Google AI video status readings. Among the new issues, a critical bug was reported regarding the `--remote` command pairing, which fails due to an "OpenTunnel storage unavailable" error.

#### 🚀 New Releases
- [v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0) v2.5.0
- [cli-rs-v0.1.0-preview.3](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.3) opencode-native 0.1.0-preview.3
- [cli-rs-v0.1.0-preview.2](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.2) opencode-native 0.1.0-preview.2
- [cli-rs-v0.1.0-preview.1](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1) opencode-native 0.1.0-preview.1

#### ✅ Merged PRs
- [#69333](https://github.com/anomalyco/opencode/pull/69333) data: treat crux-alpha as a stealth model
- [#69313](https://github.com/anomalyco/opencode/pull/69313) docs(go): add Muse Ember 1.1 Free
- [#69312](https://github.com/anomalyco/opencode/pull/69312) test(gui-plugins): fix electron-open navigation deadline flake
- [#69310](https://github.com/anomalyco/opencode/pull/69310) test(core): fix Npm.add Git install timeout flake
- [#69304](https://github.com/anomalyco/opencode/pull/69304) feat(core): put the Google AI Ultra plan sign-in back behind its flag
- [#69300](https://github.com/anomalyco/opencode/pull/69300) feat(ai): read queued, idle and budget_exceeded Google video statuses
- [#69298](https://github.com/anomalyco/opencode/pull/69298) fix(core): keep transcription models in the catalog
- [#69297](https://github.com/anomalyco/opencode/pull/69297) test(tui): fix free limit modal draft leak flake
- [#69292](https://github.com/anomalyco/opencode/pull/69292) feat(core): drop the Antigravity link from the Google AI Ultra allowance message

#### 🐛 New Issues
- [#69315](https://github.com/anomalyco/opencode/issues/69315) cli: pair --remote fails with OpenTunnel "storage unavailable" (2026-12-09, Europe) `type/bug` `area/service` `version/v2` `platform/windows` 💬4
- [#69057](https://github.com/anomalyco/opencode/issues/69057) desktop: integrated terminal input is invisible in light theme on Windows `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#69323](https://github.com/anomalyco/opencode/issues/69323) tui (native): closing the active tab and relaunching with -c recreates the closed tab `type/bug` `area/tui` `version/v2` `platform/windows` 💬3
- [#69311](https://github.com/anomalyco/opencode/issues/69311) server: GET /api/session serves stale time.idle (diverges from message stream) — long-lived serve process keeps a frozen read snapshot until it releases `type/bug` `area/sessions-storage` `version/v2` `platform/windows` 💬3
- [#69257](https://github.com/anomalyco/opencode/issues/69257) Error message from Claude `triaging` `type/bug` `area/providers` 💬2
- [#69345](https://github.com/anomalyco/opencode/issues/69345) desktop: session scroll lag on long conversations (no virtual scrolling) `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#69343](https://github.com/anomalyco/opencode/issues/69343) [FEATURE]: Store billed token counts alongside context-sized tokens `type/feature` `area/sessions-storage` `version/v2` 💬1
- [#69339](https://github.com/anomalyco/opencode/issues/69339) core: subagent session stuck in suspended state; interrupt does not clear idle/outcome `type/bug` `area/core` `inference/go` `version/v2` 💬1
- [#69338](https://github.com/anomalyco/opencode/issues/69338) desktop: Add SSH server fails with generic error on Windows although ssh works from terminal `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#69337](https://github.com/anomalyco/opencode/issues/69337) docs: fix broken relative links in services, http-recorder and figma skill docs `type/bug` `status/repro-plausible` `area/plugins` `version/v2` 💬1
- [#69336](https://github.com/anomalyco/opencode/issues/69336) desktop: a child session opened as a tab loses its parent and sits at the top level of the sidebar `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#69332](https://github.com/anomalyco/opencode/issues/69332) Unable to open the right side bar on the desktop app `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#69325](https://github.com/anomalyco/opencode/issues/69325) bedrock: shared service ignores AWS_BEARER_TOKEN_BEDROCK from the launching shell; --standalone works `type/bug` `area/service` `version/v2` `platform/macos` 💬1
- [#69324](https://github.com/anomalyco/opencode/issues/69324) [FEATURE]: automation: record each execution as a run instead of last* fields on the automation `type/feature` `area/core` `version/v2` 💬1
- [#69322](https://github.com/anomalyco/opencode/issues/69322) [FEATURE]: Please improve the project icons and overall visual design of OpenCode Desktop `type/feature` `area/desktop` 💬1
- [#69317](https://github.com/anomalyco/opencode/issues/69317) tui: full-screen TUI draws nothing on Windows 10 1809 (conhost and ConPTY); --help and mini render `type/bug` `area/tui` `version/v2` `platform/windows` 💬1
- [#69314](https://github.com/anomalyco/opencode/issues/69314) tui: append attachment file name to image/PDF prompt tokens (setting) `type/feature` `area/tui` `version/v2` `platform/windows` 💬1
- [#69260](https://github.com/anomalyco/opencode/issues/69260) Code Mode REPL: a failed restore deletes the saved state `status/repro-plausible` 💬1

#### 🔒 Closed Issues
- [#69257](https://github.com/anomalyco/opencode/issues/69257) Error message from Claude
- [#69332](https://github.com/anomalyco/opencode/issues/69332) Unable to open the right side bar on the desktop app
- [#69325](https://github.com/anomalyco/opencode/issues/69325) bedrock: shared service ignores AWS_BEARER_TOKEN_BEDROCK from the launching shell; --standalone works
- [#69322](https://github.com/anomalyco/opencode/issues/69322) [FEATURE]: Please improve the project icons and overall visual design of OpenCode Desktop
- [#69260](https://github.com/anomalyco/opencode/issues/69260) Code Mode REPL: a failed restore deletes the saved state

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,231 · **Open issues:** 2,657 · **Last push:** <1h ago

On December 9, 2026, Qwen Code released version 0.29.7, which introduced chunking for Hosted Hook inputs exceeding 60 KiB while maintaining a cap of 8 MiB for combined input and message snapshots, and enabled control of a remote Docker daemon over SSH in its ephemeral runner manager, enhancing security. Additionally, the preview release 0.29.7-preview.0 incorporated fixes for similar input handling and CI features. Noteworthy merged PRs included enhancements for caching high-frequency polling endpoints (#19609) and optimizations for project hash directory management (#19614). Among new issues, the failure of idle-suspended Hosted Sessions to reopen when many requests occur simultaneously (#19580) is attracting attention. Overall, it was a day marked by significant updates and improvements across the platform.

#### 🚀 New Releases
- [v0.29.7](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7) Release v0.29.7
- [v0.29.7-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7-preview.0) Release v0.29.7-preview.0
- [v0.29.6-nightly.20261208.833e2a4b](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6-nightly.20261208.833e2a4b) Release v0.29.6-nightly.20261208.833e2a4b
- [sdk-typescript-v0.1.48](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.48) SDK TypeScript Release v0.1.48

#### ✅ Merged PRs
- [#18526](https://github.com/QwenLM/qwen-code/pull/18526) feat(extensions): support single-store multi-version workspace extensions
- [#19646](https://github.com/QwenLM/qwen-code/pull/19646) refactor(core): share the job-ID-then-index tie-break across rollup selection paths
- [#19609](https://github.com/QwenLM/qwen-code/pull/19609) perf(serve): add caching and async reads for high-frequency polling endpoints
- [#19614](https://github.com/QwenLM/qwen-code/pull/19614) perf(core): reclaim empty project and temp hash directories
- [#19545](https://github.com/QwenLM/qwen-code/pull/19545) fix(core): make per-check PR rollup reduction order-independent and reconcile design docs
- [#19648](https://github.com/QwenLM/qwen-code/pull/19648) fix(serve): preserve comment freshness timestamp when reviewThreads is omitted

#### 🐛 New Issues
- [#19532](https://github.com/QwenLM/qwen-code/issues/19532) Main CI failed: Qwen Code CI — src/ui/components/messages/AskUserQuestionDialog.test.tsx > … > renders comma-bearing options with badge and … `status/needs-triage` `type/bug` 💬8
- [#19580](https://github.com/QwenLM/qwen-code/issues/19580) bug(managed-agent): Turns on idle-suspended Hosted Sessions fail when many reopen at once `priority/P2` `type/bug` `category/performance` `scope/latency` 💬4
- [#19636](https://github.com/QwenLM/qwen-code/issues/19636) test(serve): no fixture drives the MCP/fork call sites that reach loadFreshSettingsForWorkspace's foreign branch `priority/P2` `type/bug` `scope/mcp` `scope/settings` 💬4
- [#19594](https://github.com/QwenLM/qwen-code/issues/19594) perf(serve): keep active workspace session lists cached and avoid full-dir snapshot scans `priority/P2` `type/feature-request` `category/performance` `scope/caching` 💬3
- [#19603](https://github.com/QwenLM/qwen-code/issues/19603) perf(serve): avoid mirroring steady-state polling access logs to stderr when rotating file log is active `priority/P2` `type/feature-request` `category/performance` `scope/logging` 💬3
- [#19637](https://github.com/QwenLM/qwen-code/issues/19637) test(serve): the Windows other-drive clause of the workspace containment guard is unexercised `priority/P3` `status/needs-triage` `type/bug` `scope/windows` 💬3
- [#19588](https://github.com/QwenLM/qwen-code/issues/19588) session/cd containment rejects legitimate child directories whose name starts with `..` `priority/P3` `type/bug` `category/cli` `scope/session-management` 💬3
- [#19658](https://github.com/QwenLM/qwen-code/issues/19658) qwen serve: Persist creation source for workspace sub-sessions `priority/P2` `type/feature-request` `category/core` `scope/session-management` 💬2
- [#19654](https://github.com/QwenLM/qwen-code/issues/19654) deflake: packages/web-shell/client/e2e/web-shell.session-list.mobile.spec.ts › Recent touch rows keep actions reachable and preserve pointer focus @smoke `status/ready-for-agent` `autofix/approved` 💬2
- [#19652](https://github.com/QwenLM/qwen-code/issues/19652) perf(serve): aggregate steady-state 304 polling access records into a periodic summary `type/feature-request` `category/performance` `scope/logging` `daemon` 💬2
- [#19641](https://github.com/QwenLM/qwen-code/issues/19641) Bash permission rules with several wildcards take polynomial time on long commands `priority/P2` `type/bug` `category/core` `category/performance` 💬2
- [#19604](https://github.com/QwenLM/qwen-code/issues/19604) perf(core): move usage discovery and incremental skip into the native scanner and trim execution-ID payload bloat `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬2
- [#19638](https://github.com/QwenLM/qwen-code/issues/19638) bug(serve): shutdown fires an extra SessionEnd hook for the daemon bootstrap Config `priority/P2` `type/bug` `category/core` `scope/session-management` 💬2
- [#19569](https://github.com/QwenLM/qwen-code/issues/19569) follow-up: ask_user_question recommended badge — Harness ReviewView + P1/P2 i18n deferred items `priority/P2` `category/cli` `category/tools` `type/enhancement` 💬2
- [#19632](https://github.com/QwenLM/qwen-code/issues/19632) Omni media tools save a cut-off answer as a complete OCR, caption or transcript `priority/P2` `type/bug` `category/core` `scope/core` 💬2
- [#19601](https://github.com/QwenLM/qwen-code/issues/19601) bug(core,serve): qwen-session-scan killed by SIGKILL on macOS retries every 60s, stalling session listing for 10–13s `priority/P1` `type/bug` `category/core` `category/performance` 💬2
- [#19660](https://github.com/QwenLM/qwen-code/issues/19660) Model may keep treating image_gen as unavailable after configuring an image model mid-session
- [#19662](https://github.com/QwenLM/qwen-code/issues/19662) Main CI failed: E2E Tests — cli/qwen-serve-session-scheduled-tasks.test.ts > … > does not let the cron task cancel route cancel a durable… `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#19594](https://github.com/QwenLM/qwen-code/issues/19594) perf(serve): keep active workspace session lists cached and avoid full-dir snapshot scans
- [#19603](https://github.com/QwenLM/qwen-code/issues/19603) perf(serve): avoid mirroring steady-state polling access logs to stderr when rotating file log is active
- [#19637](https://github.com/QwenLM/qwen-code/issues/19637) test(serve): the Windows other-drive clause of the workspace containment guard is unexercised
- [#19654](https://github.com/QwenLM/qwen-code/issues/19654) deflake: packages/web-shell/client/e2e/web-shell.session-list.mobile.spec.ts › Recent touch rows keep actions reachable and preserve pointer focus @smoke
- [#19641](https://github.com/QwenLM/qwen-code/issues/19641) Bash permission rules with several wildcards take polynomial time on long commands
- [#19604](https://github.com/QwenLM/qwen-code/issues/19604) perf(core): move usage discovery and incremental skip into the native scanner and trim execution-ID payload bloat

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py
- [#1792](https://github.com/anthropics/skills/pull/1792) fix(docx): report LibreOffice timeout as an error and verify the output

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 395,889 · **Open issues:** 10,142 · **Last push:** <1h ago

On December 9, 2026, OpenClaw released version 2026.12.6, which included enhancements from 5,134 commits and addressed multiple stability and performance issues, notably improving session reliability and installation processes in the recent 2026.12.6-beta.3. Key merged pull requests focused on improvements for iOS, such as avoiding duplicate work in Dashboard device settings and limiting cached images across chats. Additionally, several critical issues were reported, including a bug related to the CLI ignoring configuration files which prevents proper session management. Other bugs identified involved issues in the iOS composer reopening the keyboard unexpectedly and chat continuity in native ACP after rewinds.

#### 🚀 New Releases
- [v2026.12.6](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6) openclaw 2026.12.6
- [v2026.12.6-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.3) openclaw 2026.12.6-beta.3
- [v2026.12.5](https://github.com/openclaw/openclaw/releases/tag/v2026.12.5) openclaw 2026.12.5

#### ✅ Merged PRs
- [#216660](https://github.com/openclaw/openclaw/pull/216660) fix(test): use the candidate registry for the Docker QR smoke
- [#215824](https://github.com/openclaw/openclaw/pull/215824) improve(ios): avoid repeated work when ordering session families
- [#216675](https://github.com/openclaw/openclaw/pull/216675) test(cron): prove reminder reply commits before delivery settles
- [#215857](https://github.com/openclaw/openclaw/pull/215857) improve(ios): stop idle pairing polling during setup
- [#216672](https://github.com/openclaw/openclaw/pull/216672) test(update): pin stable installed versions in update fixtures
- [#215884](https://github.com/openclaw/openclaw/pull/215884) improve(ios): avoid duplicate work in Dashboard device settings
- [#215867](https://github.com/openclaw/openclaw/pull/215867) improve(ios): skip hidden voice meter updates during busy turns
- [#215875](https://github.com/openclaw/openclaw/pull/215875) fix(ios): limit cached mention images across chats
- [#215928](https://github.com/openclaw/openclaw/pull/215928) fix(ios): avoid source-preview updates for replies without cards
- [#216277](https://github.com/openclaw/openclaw/pull/216277) UI: clearer model controls and Browser notices
- [#216650](https://github.com/openclaw/openclaw/pull/216650) fix: release finished parent sessions while subagents are still running
- [#216661](https://github.com/openclaw/openclaw/pull/216661) test(gateway): allow cold model dispatch to settle
- [#216658](https://github.com/openclaw/openclaw/pull/216658) fix(qa): avoid fixture-only Matrix E2EE Gateway restarts
- [#216638](https://github.com/openclaw/openclaw/pull/216638) test(logging): isolate futex sampling from stack interrupts
- [#216649](https://github.com/openclaw/openclaw/pull/216649) test: use the test deadline for cold CLI MCP discovery
- [#216653](https://github.com/openclaw/openclaw/pull/216653) test(gateway): check mention replay across a session rename
- [#213814](https://github.com/openclaw/openclaw/pull/213814) fix(searxng): honor search signal and timeout during preflight DNS
- [#215708](https://github.com/openclaw/openclaw/pull/215708) improve(ios): avoid preparing discarded session cache updates
- [#215892](https://github.com/openclaw/openclaw/pull/215892) fix(ios): initialize Listen audio only when needed
- [#216642](https://github.com/openclaw/openclaw/pull/216642) test(code-mode): fence GC checks on the memory flush reply
- [#216637](https://github.com/openclaw/openclaw/pull/216637) test(slack): annotate the isolated sent-thread cache mock
- [#216635](https://github.com/openclaw/openclaw/pull/216635) test(gateway): isolate chat history delta database state
- [#216634](https://github.com/openclaw/openclaw/pull/216634) test(update): assert the app-seeded release check deadline
- [#216640](https://github.com/openclaw/openclaw/pull/216640) test(update): verify resident legacy delivery without a shim witness
- [#215883](https://github.com/openclaw/openclaw/pull/215883) improve(ios): avoid repeated delivery journal reads on reconnect
- [#216643](https://github.com/openclaw/openclaw/pull/216643) test(gateway): gate worker shutdown fixtures on bootstrap
- [#216641](https://github.com/openclaw/openclaw/pull/216641) test(copilot): isolate Fusion tier checks from plugin discovery
- [#216645](https://github.com/openclaw/openclaw/pull/216645) test(gateway): use the test lifetime for MCP automation checks
- [#215927](https://github.com/openclaw/openclaw/pull/215927) fix(ios): prepare chat exports without blocking the interface
- [#216636](https://github.com/openclaw/openclaw/pull/216636) test(update): verify the exact resident build in installer smoke
- [#216293](https://github.com/openclaw/openclaw/pull/216293) fix(ui): distinguish pending updates from failed updates
- [#216631](https://github.com/openclaw/openclaw/pull/216631) test(channels): pin the stable channel install fallback fixture
- [#213011](https://github.com/openclaw/openclaw/pull/213011) fix: keep large sessions_history results inline in Claude CLI
- [#215731](https://github.com/openclaw/openclaw/pull/215731) improve(ios): avoid repeating local work in Search
- [#215588](https://github.com/openclaw/openclaw/pull/215588) fix(worktrees): scope lifecycle read guards to the target worktree
- [#216622](https://github.com/openclaw/openclaw/pull/216622) fix: restore anchor preparation checks for minified workers
- [#216623](https://github.com/openclaw/openclaw/pull/216623) fix: restore the cron snapshot copy-failure regression check
- [#216276](https://github.com/openclaw/openclaw/pull/216276) UI: clearer OpenClaw ID and access notices
- [#216601](https://github.com/openclaw/openclaw/pull/216601) fix: let github_publish open PRs from checkouts with local push settings
- [#215925](https://github.com/openclaw/openclaw/pull/215925) improve(ios): avoid duplicate certificate reads when connecting manually
- [#215934](https://github.com/openclaw/openclaw/pull/215934) improve(ios): avoid extra work when anchoring session lists
- [#216599](https://github.com/openclaw/openclaw/pull/216599) fix: let a long paste replace the selected chat draft
- [#215870](https://github.com/openclaw/openclaw/pull/215870) improve(ios): skip unused links when grouping sidebar sessions
- [#215845](https://github.com/openclaw/openclaw/pull/215845) fix(ios): skip unused Voice Wake audio setup at launch
- [#215829](https://github.com/openclaw/openclaw/pull/215829) fix(ios): refresh reactions only on the changed message
- [#216630](https://github.com/openclaw/openclaw/pull/216630) fix(test): join Gateway settle-turnover teardown after timeout
- [#216611](https://github.com/openclaw/openclaw/pull/216611) test(update): verify the app publish CLI keeps candidate checks and runtime options
- [#216629](https://github.com/openclaw/openclaw/pull/216629) test(agents): initialize shared Skill fixture before concurrent reads
- [#215998](https://github.com/openclaw/openclaw/pull/215998) fix(ios): retain revisited Markdown during long chat scans
- [#216610](https://github.com/openclaw/openclaw/pull/216610) test(usage): prove partial reports without a refresh polling deadline
- [#216028](https://github.com/openclaw/openclaw/pull/216028) fix(ios): send approval cleanup after unconfirmed push delivery
- [#215873](https://github.com/openclaw/openclaw/pull/215873) improve(ios): keep parent rows stable during hidden child activity
- [#216609](https://github.com/openclaw/openclaw/pull/216609) test(ui): wait for model account recovery controls
- [#215854](https://github.com/openclaw/openclaw/pull/215854) fix(ios): skip unchanged approval notification registrations
- [#215960](https://github.com/openclaw/openclaw/pull/215960) fix(ios): reuse completed photos when returning in the gallery
- [#215972](https://github.com/openclaw/openclaw/pull/215972) fix(ios): avoid scanning discarded reply preview tails
- [#216613](https://github.com/openclaw/openclaw/pull/216613) test(update): prove forced installer refresh after startup maintenance
- [#216084](https://github.com/openclaw/openclaw/pull/216084) fix: keep long automation names readable beside Run now
- [#216612](https://github.com/openclaw/openclaw/pull/216612) test(update): retain native restart rejection after startup maintenance
- [#216292](https://github.com/openclaw/openclaw/pull/216292) fix(ui): clarify desktop viewer recovery messages
- [#216605](https://github.com/openclaw/openclaw/pull/216605) fix(state): detach queued model publication from temporary SQLite readers
- [#216614](https://github.com/openclaw/openclaw/pull/216614) fix(agents): return an exited background command's result from sessions_yield
- [#216608](https://github.com/openclaw/openclaw/pull/216608) fix(matrix): skip crypto preparation for HTTP-only account actions
- [#215656](https://github.com/openclaw/openclaw/pull/215656) fix(agents): do not implicitly allow apply_patch via a denied write entry
- [#215666](https://github.com/openclaw/openclaw/pull/215666) fix(exec-approvals): enforce migrated legacy default agent policy fields
- [#215992](https://github.com/openclaw/openclaw/pull/215992) improve(ios): skip unused Share enrollment transport setup
- [#216001](https://github.com/openclaw/openclaw/pull/216001) improve(ios): avoid temporary collections in session progress updates
- [#216321](https://github.com/openclaw/openclaw/pull/216321) UI: clearer knowledge and memory status
- [#216607](https://github.com/openclaw/openclaw/pull/216607) fix(ci): honor explicit Agents API and Comfy live opt-ins
- [#216594](https://github.com/openclaw/openclaw/pull/216594) fix(test): keep title requests out of plugin reload scenarios
- [#216275](https://github.com/openclaw/openclaw/pull/216275) UI: clearer Settings and model account notices
- [#216600](https://github.com/openclaw/openclaw/pull/216600) fix(test): detect DOM resource leaks in isolated Control UI tests
- [#216291](https://github.com/openclaw/openclaw/pull/216291) fix(ui): remove details controls from toasts
- [#216603](https://github.com/openclaw/openclaw/pull/216603) chore(ui): refresh control ui locales
- [#216044](https://github.com/openclaw/openclaw/pull/216044) fix(ios): stop animating empty chat status text
- [#216209](https://github.com/openclaw/openclaw/pull/216209) fix(ios): avoid discovery stalls when opening chat
- [#216582](https://github.com/openclaw/openclaw/pull/216582) fix(agents): stop abort reasons pinning finished runs
- [#216596](https://github.com/openclaw/openclaw/pull/216596) fix(macos): isolate browser profile tests from live TLS pins
- [#216211](https://github.com/openclaw/openclaw/pull/216211) fix(ios): avoid extra keyboard work when sending a message
- [#216012](https://github.com/openclaw/openclaw/pull/216012) improve(ios): avoid duplicate font work in connection details
- [#215985](https://github.com/openclaw/openclaw/pull/215985) fix: keep Windows backups working while Codex is busy
- [#214746](https://github.com/openclaw/openclaw/pull/214746) fix: use the selected profile for exec approval checks and sockets
- [#214826](https://github.com/openclaw/openclaw/pull/214826) fix: explain secret provider failures when reading Gateway credentials
- [#216357](https://github.com/openclaw/openclaw/pull/216357) improve(ios): avoid repeated work during session search
- [#216555](https://github.com/openclaw/openclaw/pull/216555) fix: finish remote Chrome screenshots within the deadline
- [#216570](https://github.com/openclaw/openclaw/pull/216570) fix(codex): update bundled app-server to 0.175.0
- [#216574](https://github.com/openclaw/openclaw/pull/216574) fix: preserve unpushed commits during Git reinstall
- [#216571](https://github.com/openclaw/openclaw/pull/216571) improve: show Sign in on installed plugins until their account is connected
- [#216581](https://github.com/openclaw/openclaw/pull/216581) fix(crabbox): require Crabbox 0.85.0 and remove legacy workarounds
- [#216345](https://github.com/openclaw/openclaw/pull/216345) fix: let forked Codex subagents see images from the parent chat
- [#216320](https://github.com/openclaw/openclaw/pull/216320) UI: clearer chat history and draft notices
- [#216585](https://github.com/openclaw/openclaw/pull/216585) chore(ui): refresh control ui locales
- [#216328](https://github.com/openclaw/openclaw/pull/216328) fix(acp): show completed Claude answers after reconnecting
- [#216576](https://github.com/openclaw/openclaw/pull/216576) fix: let legacy automations accept delivery repairs
- [#216573](https://github.com/openclaw/openclaw/pull/216573) docs: add full release notes for v2026.12.6
- [#216561](https://github.com/openclaw/openclaw/pull/216561) fix(ui): show one no-access state instead of polling refused reads
- [#216541](https://github.com/openclaw/openclaw/pull/216541) fix: settle restart resume refusals once
- [#216504](https://github.com/openclaw/openclaw/pull/216504) fix(update): wait for the service's startup migration before recording update progress
- [#216274](https://github.com/openclaw/openclaw/pull/216274) UI: clearer Composer and Gateway notices
- [#216286](https://github.com/openclaw/openclaw/pull/216286) UI: clearer chat composer error messages
- [#216258](https://github.com/openclaw/openclaw/pull/216258) fix(ui): clarify GitHub and MCP connection outcomes
- [#216560](https://github.com/openclaw/openclaw/pull/216560) fix: return Slack final answers to the channel after acknowledgements
- [#216565](https://github.com/openclaw/openclaw/pull/216565) fix(ui): restore the Skills Settings request budget
- [#216533](https://github.com/openclaw/openclaw/pull/216533) fix(wear): open reply notifications after switching phone agents
- [#216319](https://github.com/openclaw/openclaw/pull/216319) UI: clearer run inspector and change feedback
- [#216563](https://github.com/openclaw/openclaw/pull/216563) test: match Doctor's transcript conflict warning
- [#216544](https://github.com/openclaw/openclaw/pull/216544) fix(acp): show completed Code Mode tools after reconnecting
- [#216526](https://github.com/openclaw/openclaw/pull/216526) fix: release old session-sharing policies for connected viewers
- [#216501](https://github.com/openclaw/openclaw/pull/216501) fix: allow Git reinstall after linked-worktree updates
- [#216552](https://github.com/openclaw/openclaw/pull/216552) fix: recall older prompts while disconnected
- [#216257](https://github.com/openclaw/openclaw/pull/216257) fix(ui): clarify Skill Workshop failures and recovery
- [#216556](https://github.com/openclaw/openclaw/pull/216556) fix: send model headers when generating OpenAI images
- [#216442](https://github.com/openclaw/openclaw/pull/216442) fix: check Ollama setup models on their configured server
- [#216273](https://github.com/openclaw/openclaw/pull/216273) UI: clearer widget and session control errors
- [#215032](https://github.com/openclaw/openclaw/pull/215032) fix: show requested commands before approving nodes
- [#216318](https://github.com/openclaw/openclaw/pull/216318) UI: clearer shared action notifications
- [#215062](https://github.com/openclaw/openclaw/pull/215062) fix: recover the dashboard without printing shared credentials
- [#216051](https://github.com/openclaw/openclaw/pull/216051) fix: reject reference images before starting HeyGen videos
- [#216550](https://github.com/openclaw/openclaw/pull/216550) chore(ui): refresh control ui locales
- [#216285](https://github.com/openclaw/openclaw/pull/216285) UI: clearer session navigation error messages
- [#216528](https://github.com/openclaw/openclaw/pull/216528) fix(ios): keep replies linked when returning to a chat draft
- [#216510](https://github.com/openclaw/openclaw/pull/216510) fix(ci): wait for Gateway readiness before every first-hop update
- [#216509](https://github.com/openclaw/openclaw/pull/216509) test(cron): control the memory-pressure verdict in the maintenance retention test
- [#216284](https://github.com/openclaw/openclaw/pull/216284) UI: clearer sidebar attention error messages
- [#216523](https://github.com/openclaw/openclaw/pull/216523) fix: refresh OpenClaw ID native transport
- [#216515](https://github.com/openclaw/openclaw/pull/216515) fix: keep OpenAI transcription working with auto language
- [#216317](https://github.com/openclaw/openclaw/pull/216317) UI: clearer settings save and update outcomes
- [#216256](https://github.com/openclaw/openclaw/pull/216256) fix(ui): clarify plugin install and removal notices
- [#216439](https://github.com/openclaw/openclaw/pull/216439) fix: show Gateway chat notices as System rows without raw provider errors
- [#216521](https://github.com/openclaw/openclaw/pull/216521) chore(ui): refresh control ui locales
- [#216283](https://github.com/openclaw/openclaw/pull/216283) UI: clearer session organization error messages
- [#216272](https://github.com/openclaw/openclaw/pull/216272) UI: clearer Settings save and recovery feedback
- [#216514](https://github.com/openclaw/openclaw/pull/216514) fix(release): deepen the release tail for the final notes check
- [#216496](https://github.com/openclaw/openclaw/pull/216496) fix: make newly installed uv skill tools available immediately
- [#216255](https://github.com/openclaw/openclaw/pull/216255) fix(ui): clarify Template catalog setup errors
- [#216508](https://github.com/openclaw/openclaw/pull/216508) fix(ci): let upgrade lanes restore bundles from the candidate artifact
- [#215341](https://github.com/openclaw/openclaw/pull/215341) improve: let Advisor review active runs without another tool event
- [#216494](https://github.com/openclaw/openclaw/pull/216494) fix: keep alternate failure alerts working after channel changes
- [#216483](https://github.com/openclaw/openclaw/pull/216483) fix(line): keep local image previews within the size limit
- [#215562](https://github.com/openclaw/openclaw/pull/215562) fix: keep PostgreSQL recovery checks within their startup budget
- [#216461](https://github.com/openclaw/openclaw/pull/216461) fix: open plugin MCP server details in a dialog instead of expanding the list
- [#216282](https://github.com/openclaw/openclaw/pull/216282) UI: clearer Projects error messages
- [#216446](https://github.com/openclaw/openclaw/pull/216446) fix: describe images without credentials for an unused vision server
- [#216498](https://github.com/openclaw/openclaw/pull/216498) fix(acp): finish parallel Claude reads after reconnect
- [#216500](https://github.com/openclaw/openclaw/pull/216500) improve: reduce Gateway memory churn when publishing session events
- [#216254](https://github.com/openclaw/openclaw/pull/216254) fix(ui): distinguish unconfirmed plugin credential saves
- [#216281](https://github.com/openclaw/openclaw/pull/216281) UI: clearer session progress error messages
- [#216495](https://github.com/openclaw/openclaw/pull/216495) fix(ci): let cross-OS packaged upgrades restore bundles from the candidate tarball
- [#216419](https://github.com/openclaw/openclaw/pull/216419) fix: preserve compaction summaries when new messages arrive
- [#216316](https://github.com/openclaw/openclaw/pull/216316) UI: clearer memory and settings recovery
- [#216499](https://github.com/openclaw/openclaw/pull/216499) chore(ui): refresh control ui locales
- [#216477](https://github.com/openclaw/openclaw/pull/216477) fix(ui): stop the catalog resize browser test from flaking
- [#216466](https://github.com/openclaw/openclaw/pull/216466) improve: reduce SQLite worker admission allocation
- [#216458](https://github.com/openclaw/openclaw/pull/216458) fix: keep a Gateway disabled during a macOS Bun install
- [#216315](https://github.com/openclaw/openclaw/pull/216315) UI: clearer Workboard notifications
- [#216430](https://github.com/openclaw/openclaw/pull/216430) fix: show OpenClaw's logo and homepage on MCP sign-in consent screens
- [#216467](https://github.com/openclaw/openclaw/pull/216467) fix(gateway): reduce work while long chat replies stream
- [#215339](https://github.com/openclaw/openclaw/pull/215339) fix: guide models to call selector-excluded tools directly from tool search controls
- [#216245](https://github.com/openclaw/openclaw/pull/216245) UI: clearer session management errors
- [#216454](https://github.com/openclaw/openclaw/pull/216454) fix(ios): keep pinned chats visible when switching agents offline
- [#216296](https://github.com/openclaw/openclaw/pull/216296) fix(gateway): serve a missing Control UI chunk from the other trial release
- [#216358](https://github.com/openclaw/openclaw/pull/216358) fix(sqlite): ignore hidden virtual-table column types in schema drift
- [#216451](https://github.com/openclaw/openclaw/pull/216451) fix: keep Quick Chat stop retries from interrupting newer replies
- [#216070](https://github.com/openclaw/openclaw/pull/216070) fix: recall complete long prompts after reloading chat
- [#216267](https://github.com/openclaw/openclaw/pull/216267) fix(ui): clarify chat and model access feedback
- [#216449](https://github.com/openclaw/openclaw/pull/216449) chore(ui): refresh control ui locales
- [#216069](https://github.com/openclaw/openclaw/pull/216069) fix: separate past session imports from update warnings
- [#216457](https://github.com/openclaw/openclaw/pull/216457) fix(ci): let install smoke candidates restore bundles from the served tarball
- [#216280](https://github.com/openclaw/openclaw/pull/216280) UI: clearer meeting transcript error messages
- [#216438](https://github.com/openclaw/openclaw/pull/216438) fix: keep chat responsive after reload and session recovery
- [#216448](https://github.com/openclaw/openclaw/pull/216448) fix: recover from a dropped reply on OpenRouter Claude models with thinking off
- [#216436](https://github.com/openclaw/openclaw/pull/216436) fix(worktrees): resume Git pack maintenance after resource failures
- [#216422](https://github.com/openclaw/openclaw/pull/216422) fix: keep automation reports working when switching channels
- [#216313](https://github.com/openclaw/openclaw/pull/216313) test(release): prepare Feishu baselines without a patch allowlist
- [#216434](https://github.com/openclaw/openclaw/pull/216434) fix: keep screenshots when Claude CLI plugin forks start fresh
- [#216403](https://github.com/openclaw/openclaw/pull/216403) improve: offer only plugins named for the app when you ask to set one up
- [#216377](https://github.com/openclaw/openclaw/pull/216377) fix: deliver waiting reminders after changing the user timezone
- [#215709](https://github.com/openclaw/openclaw/pull/215709) fix: let local models answer fresh dashboard messages
- [#216414](https://github.com/openclaw/openclaw/pull/216414) fix: show full plugin names on recommendation cards in chat
- [#216290](https://github.com/openclaw/openclaw/pull/216290) fix(ui): clarify Usage export failures
- [#216065](https://github.com/openclaw/openclaw/pull/216065) fix(memory): rebuild vectors after a local GGUF refill
- [#216172](https://github.com/openclaw/openclaw/pull/216172) fix: run the requested checkout after a Git reinstall
- [#216253](https://github.com/openclaw/openclaw/pull/216253) fix(ui): clarify Template creator recovery messages
- [#216411](https://github.com/openclaw/openclaw/pull/216411) fix(worktrees): reuse templates after Git remote edits
- [#216310](https://github.com/openclaw/openclaw/pull/216310) fix: require real tool discovery in session-status QA
- [#216219](https://github.com/openclaw/openclaw/pull/216219) fix: name iPhone chats after the first message
- [#216410](https://github.com/openclaw/openclaw/pull/216410) fix: release MCP child processes when chat is stopped
- [#216271](https://github.com/openclaw/openclaw/pull/216271) UI: clearer core error messages
- [#216022](https://github.com/openclaw/openclaw/pull/216022) fix: show each tool call once in the live chat when a session runs on a worker
- [#216314](https://github.com/openclaw/openclaw/pull/216314) UI: clearer file preview errors
- [#216375](https://github.com/openclaw/openclaw/pull/216375) fix: keep usage refreshes within the worker heap budget
- [#216278](https://github.com/openclaw/openclaw/pull/216278) UI: clearer command palette error messages
- [#216402](https://github.com/openclaw/openclaw/pull/216402) chore(ui): refresh control ui locales
- [#216264](https://github.com/openclaw/openclaw/pull/216264) fix(ui): toast OpenClaw ID action failures
- [#216326](https://github.com/openclaw/openclaw/pull/216326) improve: use less idle Gateway memory when Ollama, ClawRouter and reranking are not set up
- [#216334](https://github.com/openclaw/openclaw/pull/216334) fix: stop a delayed TUI launch message from landing in Home after its chat is deleted
- [#216361](https://github.com/openclaw/openclaw/pull/216361) fix: keep saved channel jobs with their owner

#### 🐛 New Issues
- [#216203](https://github.com/openclaw/openclaw/issues/216203) CLI ignores ~/.config/openclaw/gateway.env unless ~/.openclaw/.env exists `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬6
- [#216472](https://github.com/openclaw/openclaw/issues/216472) Doctor refuses FTS tables with SqliteSchemaMismatchError — PRAGMA table_xinfo hidden FTS5 columns treated as extra columns `clawsweeper:needs-info` `impact:crash-loop` `P0` `issue-rating: 🦐 gold shrimp` 💬4
- [#216151](https://github.com/openclaw/openclaw/issues/216151) Let an owner-approved task check browser status on its own follow-up without granting the whole session access `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬4
- [#216517](https://github.com/openclaw/openclaw/issues/216517) [Agents not Turn-based anymore!] Owner-delegated authority is lost on an agent's own follow-up turns, so delegated work stalls (incl. browser by domain) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬3
- [#216520](https://github.com/openclaw/openclaw/issues/216520) [Bug]: iOS composer re-opens the keyboard by itself after a third-party keyboard is collapsed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#216366](https://github.com/openclaw/openclaw/issues/216366) [Bug] Native ACP chat cannot continue after rewind, even without a fork `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#216072](https://github.com/openclaw/openclaw/issues/216072) [Bug]: Mistral never sends reasoning_effort for catalog models outside the bundled manifest, even when config sets a thinkingLevelMap `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬3
- [#216019](https://github.com/openclaw/openclaw/issues/216019) [Bug] User message aborts a running heartbeat turn (system-event wakes, reminders) on claude-cli: tool calls killed, retry arrives empty (2026.11.3) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬3
- [#215606](https://github.com/openclaw/openclaw/issues/215606) [Bug]: Control UI shows "No result available" for finished Codex Code Mode scripts while the run is active `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#215791](https://github.com/openclaw/openclaw/issues/215791) [Bug]: Windows post-update plugin activation failure ("replacement not applied") is not reported by update status, gateway drift or plugins dry run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#216572](https://github.com/openclaw/openclaw/issues/216572) Windows: Codex backup checkpoint test cannot open a restored SQLite file on a long path `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#216656](https://github.com/openclaw/openclaw/issues/216656) [Bug]: iOS chat sometimes shows Mermaid source instead of a diagram `P2` `issue-rating: 🦪 silver shellfish` `maturity:stable` `impact:ux-friction` 💬2
- [#216558](https://github.com/openclaw/openclaw/issues/216558) [Bug]: Recurring automation permanently auto-disabled on retired binding after quota failure, with failure notification not requested `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#215950](https://github.com/openclaw/openclaw/issues/215950) Provider usage: allow disabling the usage card for a specific provider `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#215994](https://github.com/openclaw/openclaw/issues/215994) [Bug]: Linux .deb: Gateway keeps the old runtime after an app update; "Use bundled runtime…" unreachable on GNOME without a tray `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `P0` 💬2
- [#216462](https://github.com/openclaw/openclaw/issues/216462) Session database workers are recycled during normal pauses between messages (burst-slot and lane retention) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬2
- [#216441](https://github.com/openclaw/openclaw/issues/216441) [Bug]: Codex full-history follow-ups lose 128-256 cached tokens on main `bug` `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#216519](https://github.com/openclaw/openclaw/issues/216519) Long Scribe runs can show “Couldn’t check what was saved” after successful completion `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#216040](https://github.com/openclaw/openclaw/issues/216040) bundle-mcp: Ahrefs remote MCP tools/call always fails with MCP_SDK_RESULT_UNREPRESENTABLE (2026.11.12) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#216407](https://github.com/openclaw/openclaw/issues/216407) [Bug]: voice-call per-phone session archived by pruneAfter makes every later inbound call fail ("is archived. Restore it before starting new work") `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#216463](https://github.com/openclaw/openclaw/issues/216463) `gateway.resources.profile: auto` selects lean on standard 8 GiB VMs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#216412](https://github.com/openclaw/openclaw/issues/216412) [Bug]: Threshold compaction at the request boundary skips the pre-compaction memory flush `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#216418](https://github.com/openclaw/openclaw/issues/216418) Memory import stops instead of correcting a rejected excerpt or hash `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#216426](https://github.com/openclaw/openclaw/issues/216426) docs(wacli skill): default store dir is ~/.local/state/wacli on Linux, not ~/.wacli `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#216202](https://github.com/openclaw/openclaw/issues/216202) SQLite 3.55.0 reports FTS5 hidden table column as BLOB; schema check refuses every agent DB (session_transcript_fts, standing_intents_fts) `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:crash-loop` 💬2
- [#215790](https://github.com/openclaw/openclaw/issues/215790) [Bug]: Update status presents completed session-migration notices as current warnings `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#216348](https://github.com/openclaw/openclaw/issues/216348) Memory watcher crash-recovery integration test fails before the worker outage `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#216232](https://github.com/openclaw/openclaw/issues/216232) [Bug]: Cron loses a completed run when state database ownership cannot be verified `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#216420](https://github.com/openclaw/openclaw/issues/216420) iOS: sending a message unnecessarily reevaluates the chat container `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#216238](https://github.com/openclaw/openclaw/issues/216238) iOS opens a toast window before there is a notification to show `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#216325](https://github.com/openclaw/openclaw/issues/216325) Fresh dashboard first reply is suppressed when Qwen returns NO_REPLY on main `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#216372](https://github.com/openclaw/openclaw/issues/216372) iOS pauses when switching between long chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬2
- [#216287](https://github.com/openclaw/openclaw/issues/216287) Plugin packaging drops transitive deps (onnxruntime-common missing) — local embeddings broken `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#216105](https://github.com/openclaw/openclaw/issues/216105) [Bug]: `openclaw update --dry-run` sends plugins.reload to a serving Gateway (2026.12.2); the failed reload left Slack dead `P1` `clawsweeper:needs-info` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬2
- [#216370](https://github.com/openclaw/openclaw/issues/216370) Sent message stays in the Control UI chat composer while waiting for a reply `P2` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#216331](https://github.com/openclaw/openclaw/issues/216331) [Bug]: sessions.compact fails on claude-cli sessions since 2026.12.2 — Requested agent harness "claude-cli" is not registered `bug` `regression` `P2` `impact:session-state` 💬2
- [#215957](https://github.com/openclaw/openclaw/issues/215957) First-hop update CI cannot restore the synthetic candidate package `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#216109](https://github.com/openclaw/openclaw/issues/216109) `system.info` hides disk paths from read-only clients, but `tts.status`, `logs.tail` and `config.get` return state-dir paths to the same clients `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#216677](https://github.com/openclaw/openclaw/issues/216677) Add to Home agent does not stage a selection comment in the Home composer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#216681](https://github.com/openclaw/openclaw/issues/216681) Sessions page emphasizes the agent instead of the person who created the session `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#216678](https://github.com/openclaw/openclaw/issues/216678) Home sidebar can reopen below the page or take up most of its width `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#216676](https://github.com/openclaw/openclaw/issues/216676) [Feature]: Give messages more room in the Home sidebar `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#216679](https://github.com/openclaw/openclaw/issues/216679) Home agent sidebar shows a persistent work-context row above the conversation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#216680](https://github.com/openclaw/openclaw/issues/216680) Allow collapsing Pinned on the Sessions page `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216682](https://github.com/openclaw/openclaw/issues/216682) Sessions: reaching the end of the list requires another click `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#215823](https://github.com/openclaw/openclaw/issues/215823) iOS Sessions repeats family activity work during ordering `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216683](https://github.com/openclaw/openclaw/issues/216683) Control UI: Sessions list shows only avatar placeholders while loading `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#216685](https://github.com/openclaw/openclaw/issues/216685) Sessions shows unread activity for unrelated conversations `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#215855](https://github.com/openclaw/openclaw/issues/215855) iOS onboarding runs pairing checks outside the pairing step `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215877](https://github.com/openclaw/openclaw/issues/215877) iOS device-settings publications repeat snapshot preparation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216580](https://github.com/openclaw/openclaw/issues/216580) WhatsApp queued replies use outdated group messages after an edit `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#215866](https://github.com/openclaw/openclaw/issues/215866) iOS processes hidden Live Activity voice samples during busy turns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215874](https://github.com/openclaw/openclaw/issues/215874) iOS retains inline initials images across distinct mentions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216615](https://github.com/openclaw/openclaw/issues/216615) [Bug]: Failure alerts stay suppressed after an undelivered alert destination recovers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215926](https://github.com/openclaw/openclaw/issues/215926) iOS source previews notify readers for replies without cards `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216056](https://github.com/openclaw/openclaw/issues/216056) Android rewrites unchanged cached chat messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216114](https://github.com/openclaw/openclaw/issues/216114) Silent child follow-ups show a delivery failure in the parent chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216662](https://github.com/openclaw/openclaw/issues/216662) Codex harness: an AGENTS.md-only edit doesn't reach a loaded native thread; SOUL.md edits do `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#216376](https://github.com/openclaw/openclaw/issues/216376) [Bug]: Chat Find misses phrases crossing displayed session-link titles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#216564](https://github.com/openclaw/openclaw/issues/216564) [Bug]: Windows npm-to-Git installation strands a disabled Gateway task on the removed npm package `P2` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#216657](https://github.com/openclaw/openclaw/issues/216657) [Feature]: SecretRef provider integration for Gimble (gimble://) `P3` `impact:security` 💬1
- [#216112](https://github.com/openclaw/openclaw/issues/216112) Workspace refusals do not explain how to keep an existing automation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216089](https://github.com/openclaw/openclaw/issues/216089) Terminal upload progress repeatedly recalculates layout between files `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216139](https://github.com/openclaw/openclaw/issues/216139) Panel dividers repeatedly recalculate layout on hover and keyboard focus `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216432](https://github.com/openclaw/openclaw/issues/216432) Search settings typing can stall in the Control UI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#216035](https://github.com/openclaw/openclaw/issues/216035) Android can retain a silent Gateway socket after a network change `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216127](https://github.com/openclaw/openclaw/issues/216127) agents_wait returns truncated previews for large completed batches `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216130](https://github.com/openclaw/openclaw/issues/216130) Control UI: composer visitors trigger layout on every crossing frame `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215691](https://github.com/openclaw/openclaw/issues/215691) [Bug]: iOS prepares session cache updates that are discarded `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215890](https://github.com/openclaw/openclaw/issues/215890) [Bug]: iOS creates Listen audio backends before playback is requested `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#215879](https://github.com/openclaw/openclaw/issues/215879) iOS delivery recovery reads the same journal twice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215921](https://github.com/openclaw/openclaw/issues/215921) [Bug]: iOS chat export prepares files on the UI thread `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215730](https://github.com/openclaw/openclaw/issues/215730) iOS Search repeats local work when message results change `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215687](https://github.com/openclaw/openclaw/issues/215687) iOS active chat metadata invalidates on unrelated session updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215648](https://github.com/openclaw/openclaw/issues/215648) iOS examines older messages unnecessarily when saving chat history `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215713](https://github.com/openclaw/openclaw/issues/215713) iOS prepares unrelated cached portraits when reading an agent name `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215647](https://github.com/openclaw/openclaw/issues/215647) iOS Talk processes full chat events from unrelated runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215698](https://github.com/openclaw/openclaw/issues/215698) [Bug]: iOS repeatedly prepares settled Markdown text while replies stream `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215676](https://github.com/openclaw/openclaw/issues/215676) [Bug]: iOS chat status observers update when only the event sequence changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215693](https://github.com/openclaw/openclaw/issues/215693) iOS keeps rescheduling background refresh after an explicit disconnect `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216060](https://github.com/openclaw/openclaw/issues/216060) Android reads oversized documents before rejecting them `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215924](https://github.com/openclaw/openclaw/issues/215924) iOS manual connections read the saved TLS pin twice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215916](https://github.com/openclaw/openclaw/issues/215916) Saved TLS pin reads repeat legacy Keychain deletions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#215942](https://github.com/openclaw/openclaw/issues/215942) [Bug]: Literal Markdown image examples trigger unused source-map work in Apple chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215978](https://github.com/openclaw/openclaw/issues/215978) [Bug]: Native Swarm progress prepares dots that are never displayed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215930](https://github.com/openclaw/openclaw/issues/215930) iOS scroll anchoring builds an unnecessary intermediate row dictionary `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216595](https://github.com/openclaw/openclaw/issues/216595) [Bug]: Long paste over a selected chat draft keeps the old draft and sends both `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#216146](https://github.com/openclaw/openclaw/issues/216146) Dragging the System busyness panel repeatedly lays it out `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216200](https://github.com/openclaw/openclaw/issues/216200) Chat split preview recalculates layout between equal-sized drop targets `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215720](https://github.com/openclaw/openclaw/issues/215720) [Bug]: iOS Sessions lays out offscreen rows in large lists `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216010](https://github.com/openclaw/openclaw/issues/216010) iOS accessibility composer measures a discarded controls width `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216484](https://github.com/openclaw/openclaw/issues/216484) [Bug]: Windows Startup-folder Gateway update requires a missing Scheduled Task definition `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#215869](https://github.com/openclaw/openclaw/issues/215869) iOS sidebar builds unused child fallback entries `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215844](https://github.com/openclaw/openclaw/issues/215844) [Bug]: iOS allocates Voice Wake audio while listening is inactive `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215828](https://github.com/openclaw/openclaw/issues/215828) iOS reaction updates invalidate unrelated messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216604](https://github.com/openclaw/openclaw/issues/216604) iOS chat rebuilds unchanged historical replies when a tool updates `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215990](https://github.com/openclaw/openclaw/issues/215990) [Bug]: iOS reparses recently revisited Markdown after long chat scans `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216632](https://github.com/openclaw/openclaw/issues/216632) [Bug]: Automation live delivery status stays failed after queued announce recovery succeeds `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216026](https://github.com/openclaw/openclaw/issues/216026) iOS approval cleanup is skipped after unconfirmed push delivery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215872](https://github.com/openclaw/openclaw/issues/215872) [Bug]: Hidden child activity invalidates unchanged iOS sidebar parent rows `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216628](https://github.com/openclaw/openclaw/issues/216628) [Feature]: A2A outbound message tool returns only a task id; peer's reply never reaches the sender session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#215847](https://github.com/openclaw/openclaw/issues/215847) iOS rewrites unchanged approval notification categories on launch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215954](https://github.com/openclaw/openclaw/issues/215954) iOS image viewer reloads a completed photo after paging away `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216626](https://github.com/openclaw/openclaw/issues/216626) [Bug]: Mobile WebChat copies only the initially selected character after the selection is expanded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216579](https://github.com/openclaw/openclaw/issues/216579) Android: Stop leaves a queued Swarm worker eligible to run `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215966](https://github.com/openclaw/openclaw/issues/215966) [Bug]: iOS reply previews process text beyond the displayed excerpt `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215898](https://github.com/openclaw/openclaw/issues/215898) iOS polls while a location permission request is inactive `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215848](https://github.com/openclaw/openclaw/issues/215848) [Bug]: iOS repeats a notification permission lookup during activation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216625](https://github.com/openclaw/openclaw/issues/216625) [Bug]: Automation command processes survive a killed Gateway after their runs are marked interrupted `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216624](https://github.com/openclaw/openclaw/issues/216624) [Bug]: Exec approval in a Discord voice channel fails at once, and the allowed command's result is lost ("unknown channel: discord-voice") `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215988](https://github.com/openclaw/openclaw/issues/215988) iOS Share preparation creates a transport for skipped enrollment `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215718](https://github.com/openclaw/openclaw/issues/215718) [Bug]: iOS solo chats classify text for reply lines they cannot show `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215715](https://github.com/openclaw/openclaw/issues/215715) iOS startup rereads the canonical gateway registry `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215729](https://github.com/openclaw/openclaw/issues/215729) iOS refreshes chat and Usage catalogs after log-level-only changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216205](https://github.com/openclaw/openclaw/issues/216205) Control UI Settings lose their scroll position on browser Back and Forward `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216000](https://github.com/openclaw/openclaw/issues/216000) Apple session observer updates do unnecessary run-ID membership work `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216618](https://github.com/openclaw/openclaw/issues/216618) Sandbox prune retries docker registry entries forever when Docker is absent and sandboxing is off `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬1
- [#216590](https://github.com/openclaw/openclaw/issues/216590) Audio-only MP4 files are skipped before CLI transcription reaches the provider `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215961](https://github.com/openclaw/openclaw/issues/215961) iOS decodes chat history session metadata twice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215860](https://github.com/openclaw/openclaw/issues/215860) [Bug]: iOS rebuilds unchanged cached chat rows after history confirmation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215635](https://github.com/openclaw/openclaw/issues/215635) [Bug]: Tool diff counts rebuild reply attribution in shared iOS chats `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#216606](https://github.com/openclaw/openclaw/issues/216606) Wear OS switches away from an open notification chat after a brief Gateway outage `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215711](https://github.com/openclaw/openclaw/issues/215711) iOS initializes HealthKit while Apple Health summaries are disabled `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216043](https://github.com/openclaw/openclaw/issues/216043) [Bug]: iOS chat keeps animating an empty working label `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216208](https://github.com/openclaw/openclaw/issues/216208) iOS chat opening can stall during local Gateway discovery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#216210](https://github.com/openclaw/openclaw/issues/216210) iOS composer queues work when keyboard interaction is unchanged `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216009](https://github.com/openclaw/openclaw/issues/216009) iOS connection-problem sheet constructs the same monospace font twice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215833](https://github.com/openclaw/openclaw/issues/215833) [Bug]: Windows: backup create fails on the Codex harness's own codex-home/.sqlite-maintenance.lock (EBUSY) while the harness is warm `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216354](https://github.com/openclaw/openclaw/issues/216354) iOS search repeats primary session key classification work `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216575](https://github.com/openclaw/openclaw/issues/216575) [Bug]: Chat error notices fail to load while the Gateway is offline `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216480](https://github.com/openclaw/openclaw/issues/216480) [Bug]: Labeled screenshots of remote existing-session Chrome time out before capture starts `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#215878](https://github.com/openclaw/openclaw/issues/215878) iOS Chat Info thumbnails defer decoding until display `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216559](https://github.com/openclaw/openclaw/issues/216559) [Bug]: Git reinstall discards unpushed commits on the selected branch `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#215734](https://github.com/openclaw/openclaw/issues/215734) [Bug]: iOS primary authentication depends on Share extension cleanup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215757](https://github.com/openclaw/openclaw/issues/215757) [Bug]: iOS startup repeats bundled-font availability checks `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#215762](https://github.com/openclaw/openclaw/issues/215762) iOS downloads a chat video again when its preview is already available `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215764](https://github.com/openclaw/openclaw/issues/215764) iOS: retrying message search waits before sending a new request `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215805](https://github.com/openclaw/openclaw/issues/215805) [Bug]: iOS scans whole Markdown blocks for reading-position keys `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216259](https://github.com/openclaw/openclaw/issues/216259) Forked Codex subagent cannot see an image the parent attached in WebChat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215835](https://github.com/openclaw/openclaw/issues/215835) [Bug]: iOS keeps image sizing records for the entire app session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216588](https://github.com/openclaw/openclaw/issues/216588) [Bug]: Safari chat jumps 465 px when a delayed diagram appears above the text being read `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#216097](https://github.com/openclaw/openclaw/issues/216097) ACP reconnect can hide a completed Claude answer when the first tool runs offline `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#216546](https://github.com/openclaw/openclaw/issues/216546) [Bug]: Explicit delivery repair fails for retained legacy automations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215887](https://github.com/openclaw/openclaw/issues/215887) iOS chat reaction pills repeat a transcript lookup `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215896](https://github.com/openclaw/openclaw/issues/215896) iOS Markdown tables construct each cell’s base font twice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215894](https://github.com/openclaw/openclaw/issues/215894) iOS Subagents rows refresh even when no time can be displayed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215915](https://github.com/openclaw/openclaw/issues/215915) [Bug]: iOS repeats a health check immediately after a healthy resume `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215922](https://github.com/openclaw/openclaw/issues/215922) iOS keeps reading cached chats after switching away `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215935](https://github.com/openclaw/openclaw/issues/215935) Native chat recompresses local video previews unnecessarily `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216547](https://github.com/openclaw/openclaw/issues/216547) Control UI: failed first child lookup leaves a pinned chat without Retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216478](https://github.com/openclaw/openclaw/issues/216478) [Bug]: MCP prompt forms fail before users can answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215932](https://github.com/openclaw/openclaw/issues/215932) [Bug]: iOS Dashboard rereads notification permission before returning settings `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215941](https://github.com/openclaw/openclaw/issues/215941) iOS repeats Live Activity avatar cleanup on unchanged files `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216584](https://github.com/openclaw/openclaw/issues/216584) [Bug]: Scroll to latest is undone when pending reply history arrives `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#215963](https://github.com/openclaw/openclaw/issues/215963) iOS sidebar selection performs an unused Gateway registry read `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215969](https://github.com/openclaw/openclaw/issues/215969) iOS Sessions repeats approval matching for its header `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215982](https://github.com/openclaw/openclaw/issues/215982) iOS reconnect repeats Add capability requests `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215995](https://github.com/openclaw/openclaw/issues/215995) iOS repeats legacy cleanup when publishing Share destinations `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215987](https://github.com/openclaw/openclaw/issues/215987) iOS share sheet loads the recipient portrait twice `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216013](https://github.com/openclaw/openclaw/issues/216013) iOS stops loading earlier messages after a history window reset `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215603](https://github.com/openclaw/openclaw/issues/215603) [Bug]: Finding a local closed-world MCP tool with tool_search or tool_describe quarantines MEMORY.md, though calling it does not `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#216111](https://github.com/openclaw/openclaw/issues/216111) Automation failure alerts do not fall back to the owning conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216032](https://github.com/openclaw/openclaw/issues/216032) Update failure: requested (2026.12.1) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#216557](https://github.com/openclaw/openclaw/issues/216557) [Bug]: Slack first-reply mode keeps the final answer threaded after a tool acknowledgement `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216129](https://github.com/openclaw/openclaw/issues/216129) Automation triggers fail with a stale plugin-runtime error after the initiating turn ends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216108](https://github.com/openclaw/openclaw/issues/216108) Managed worktree removal can break an active chat turn `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216532](https://github.com/openclaw/openclaw/issues/216532) [Bug]: Wear reply notifications cannot open after switching phone agents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216527](https://github.com/openclaw/openclaw/issues/216527) ACP reconnect leaves completed Code Mode tools running without their output `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216524](https://github.com/openclaw/openclaw/issues/216524) Gateway retains old session-sharing policies while a viewer stays connected `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216512](https://github.com/openclaw/openclaw/issues/216512) Git reinstall from a linked worktree fails with “local changes” after an update `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#216548](https://github.com/openclaw/openclaw/issues/216548) [Bug]: Offline ArrowUp recall gets stuck at a long prompt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216553](https://github.com/openclaw/openclaw/issues/216553) [Bug]: OpenAI image generation drops model-specific headers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216440](https://github.com/openclaw/openclaw/issues/216440) [Bug]: Configure wizard pulls an Ollama model from the provider server instead of its model URL `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216551](https://github.com/openclaw/openclaw/issues/216551) Pre-armed confirmations in existing Chrome sessions miss same-origin iframes `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216391](https://github.com/openclaw/openclaw/issues/216391) Slack DM edits do not update a message waiting in the follow-up queue `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215989](https://github.com/openclaw/openclaw/issues/215989) HeyGen video requests send reference images outside the published input contract `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216516](https://github.com/openclaw/openclaw/issues/216516) iOS loses the reply target of an unsent draft after switching chats `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216530](https://github.com/openclaw/openclaw/issues/216530) [Feature] Control UI: unambiguous delivery state for follow-up messages sent mid-turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬1
- [#216513](https://github.com/openclaw/openclaw/issues/216513) OpenAI transcription fails when the shared audio language is auto `clawsweeper:intake:bug` 💬1
- [#216529](https://github.com/openclaw/openclaw/issues/216529) [Bug]: Queued follow-ups in the Control UI lack the documented "Queued behind the current turn" caption and Steer/Send now action `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215944](https://github.com/openclaw/openclaw/issues/215944) [Bug]: Sandbox browser noVNC observer URL is minted on every sandboxed turn but no surface ever emits it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215746](https://github.com/openclaw/openclaw/issues/215746) [Bug]: Doctor installation-root refresh leaves the Windows Gateway task disabled and offline `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216522](https://github.com/openclaw/openclaw/issues/216522) Investigate sustained Gateway heap growth and compiled-code growth during mixed turns `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#216077](https://github.com/openclaw/openclaw/issues/216077) Any HTTP path containing `/j/` (or ending in `/j`) is answered by the device-join route before hooks and plugin routes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216046](https://github.com/openclaw/openclaw/issues/216046) [Bug]: Telegram shows tool and task names when progress tool rows are explicitly disabled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216445](https://github.com/openclaw/openclaw/issues/216445) uv-installed skill tools remain unavailable after the first user-local installation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216482](https://github.com/openclaw/openclaw/issues/216482) `approvals allowlist add` accepts a pattern with arguments that can never match, and marks new entries "used just now" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216389](https://github.com/openclaw/openclaw/issues/216389) "blocked by sandbox tool policy" suggests `agents.defaults.sandbox.mode=off` even when the sandbox comes from the agent's own setting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216469](https://github.com/openclaw/openclaw/issues/216469) [Bug]: LINE sends images over 1 MB as their own preview `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#216409](https://github.com/openclaw/openclaw/issues/216409) An unused image-default header blocks descriptions from an explicitly selected Ollama model `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216464](https://github.com/openclaw/openclaw/issues/216464) ACP leaves completed parallel Claude Code file reads running after reconnect `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#216497](https://github.com/openclaw/openclaw/issues/216497) [Bug]: Native iOS/iPadOS effort popup hides Speed while Safari Control UI shows Fast for the same session `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216505](https://github.com/openclaw/openclaw/issues/216505) First chat turn after a gateway restart takes 4 to 7 s: the Git content worker and reply modules start lazily inside the turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#216473](https://github.com/openclaw/openclaw/issues/216473) Per-turn workspace filesystem and prompt preparation worker pools retire their only worker after 30 to 60 s idle, so the next turn restarts workers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#216447](https://github.com/openclaw/openclaw/issues/216447) Deferred webhook notice waits behind a quiet condition watcher while later reminders run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216390](https://github.com/openclaw/openclaw/issues/216390) Published updater package exceeds the installed-entry budget after release closeouts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬1
- [#216424](https://github.com/openclaw/openclaw/issues/216424) macOS Bun installer re-enables a Gateway disabled during package download `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216479](https://github.com/openclaw/openclaw/issues/216479) `approvals allowlist`: help says the default example targets the main agent but it writes to `"*"`, and `remove` says "Pattern not found." for entries under another agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216468](https://github.com/openclaw/openclaw/issues/216468) [Bug]: Codex tries another provider after rejecting over-budget saved history `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216416](https://github.com/openclaw/openclaw/issues/216416) iOS hides cached pinned chats when switching agents offline `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216471](https://github.com/openclaw/openclaw/issues/216471) `security audit` tells users to set `plugins.allow` to the plugin ids they trust, which on a fresh install silently disables every bundled plugin not listed `security` `P2` `clawsweeper:source-repro` `impact:security` 💬1
- [#216476](https://github.com/openclaw/openclaw/issues/216476) [Bug]: Control UI Context panel never shows reports for claude-cli sessions (report provider "claude-cli" vs session modelProvider "anthropic") `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216417](https://github.com/openclaw/openclaw/issues/216417) [Bug]: Retrying /stop from fresh Linux Quick Chat cancels a newer dashboard reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215974](https://github.com/openclaw/openclaw/issues/215974) [Bug]: ArrowUp recalls only the long-prompt preview after reloading web chat `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216460](https://github.com/openclaw/openclaw/issues/216460) [Bug]: Two pin systems — agent-set pins hidden in web sidebar, archived pins still shown, Android and web disagree `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#216465](https://github.com/openclaw/openclaw/issues/216465) [Feature]: Android sidebar — custom groups hard to see (headers below the fold, rows show no group, low density on foldables) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#216455](https://github.com/openclaw/openclaw/issues/216455) [Bug]: diagnostics-otel stop exceeds the 5 s plugin service stop budget when the OTLP collector is unreachable, so plugin reloads fail in drain `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216384](https://github.com/openclaw/openclaw/issues/216384) Changing an automation’s announcement channel keeps the previous channel’s account `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216431](https://github.com/openclaw/openclaw/issues/216431) `security audit`: `open_groups_with_elevated` is critical for the default config, where no sender can reach elevated tools `security` `P2` `clawsweeper:source-repro` `impact:security` 💬1
- [#216444](https://github.com/openclaw/openclaw/issues/216444) [Bug]: An unused Discord PluralKit target can reject the entire secrets.resolve request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#216428](https://github.com/openclaw/openclaw/issues/216428) `security audit --fix` reports findings from the config as it was before the fix, so fixed issues still show as critical `security` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#216373](https://github.com/openclaw/openclaw/issues/216373) Claude CLI plugin fork loses earlier screenshots when the native session file is already gone `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216443](https://github.com/openclaw/openclaw/issues/216443) [Bug]: Discord plugin reload can leave a SecretRef-backed account stopped until secrets.reload `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#216429](https://github.com/openclaw/openclaw/issues/216429) Exec auto-reviewer stays rate limited (429, ~2h Retry-After) after the subscription window recovers; only a Gateway restart clears it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#216355](https://github.com/openclaw/openclaw/issues/216355) Changing the user timezone can discard a waiting reminder's required notification `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215568](https://github.com/openclaw/openclaw/issues/215568) [Bug]: Fresh dashboard chats echo inbound metadata with a small local Qwen model `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#216435](https://github.com/openclaw/openclaw/issues/216435) [Bug]: claude-cli exec-completion turns drop group:* entries of a before_prompt_build toolsAllow when a native tool is allowed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216421](https://github.com/openclaw/openclaw/issues/216421) `security audit` reports `gateway.auth.mode="none"` and unauthenticated access when no token is saved, though the Gateway enforces a generated runtime token `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#216104](https://github.com/openclaw/openclaw/issues/216104) [Bug]: Git installer reinstall reports success but still runs the previous release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216371](https://github.com/openclaw/openclaw/issues/216371) Gateway won't start when gateway.auth.token is an env SecretRef whose variable is missing, and the "Retry: openclaw secrets reload" hint can't work `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216415](https://github.com/openclaw/openclaw/issues/216415) Supported owner approval before the first native Codex turn from Control UI? `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:security` 💬1
- [#215766](https://github.com/openclaw/openclaw/issues/215766) Chat Find hides visible phrases that cross equation markup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216218](https://github.com/openclaw/openclaw/issues/216218) github_publish gives a Gateway schema error when assigning an issue `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215663](https://github.com/openclaw/openclaw/issues/215663) Live session-status QA can call sessions_spawn and time out without testing session_status `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#216401](https://github.com/openclaw/openclaw/issues/216401) [Bug]: macOS app shows false client-credential recovery notice at every login when the Gateway runs as a LaunchAgent service `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#216385](https://github.com/openclaw/openclaw/issues/216385) [Bug]: Active chat Stop leaves MCP child processes and anchors running `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215819](https://github.com/openclaw/openclaw/issues/215819) iOS chats created by their first `chat.send` never get an automatic title (sidebar shows `ios-…xxxx`) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216413](https://github.com/openclaw/openclaw/issues/216413) [Bug]: Bundled MCP temp config is reclaimed while its CLI run is still alive, silently removing all openclaw tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#216397](https://github.com/openclaw/openclaw/issues/216397) claude-cli turns rejected with 'Terminal accounting session changed': CLI path never reports the session writer it claimed `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216405](https://github.com/openclaw/openclaw/issues/216405) iOS repeatedly reads unchanged gateway settings while opening a chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216396](https://github.com/openclaw/openclaw/issues/216396) Portals inventory jumps to the top after Back or Forward on narrow screens `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216374](https://github.com/openclaw/openclaw/issues/216374) `secrets audit` prints the start of the secret when a file SecretRef provider has an unquoted value `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216388](https://github.com/openclaw/openclaw/issues/216388) macOS Talk orb ignores clicks and drags, so Talk can't be paused `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#216386](https://github.com/openclaw/openclaw/issues/216386) Debug loses its scroll position on browser Back and Forward `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216381](https://github.com/openclaw/openclaw/issues/216381) [Bug]: 2026.12.5 logs a main-thread stall every ~31.6 s that no measurement confirms (~2,900 WARN/day) `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#216382](https://github.com/openclaw/openclaw/issues/216382) iOS chat switching eagerly evaluates offscreen message rows `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#216379](https://github.com/openclaw/openclaw/issues/216379) Claude CLI auth shows 'missing' in status despite working correctly `P2` `impact:auth-provider` `impact:ux-friction` 💬1
- [#216329](https://github.com/openclaw/openclaw/issues/216329) Deferred system event waits for a quiet interval while an earlier one-shot runs without it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216367](https://github.com/openclaw/openclaw/issues/216367) Systems Device details loses its scroll position on browser Back and Forward `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216304](https://github.com/openclaw/openclaw/issues/216304) Agent Plugins MCP tools fail when relative arguments use a custom working directory `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216369](https://github.com/openclaw/openclaw/issues/216369) [Feature]: Add an explicit Doctor-free update option `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#216359](https://github.com/openclaw/openclaw/issues/216359) TUI sends a deferred launch message to Home after its remembered chat is deleted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216234](https://github.com/openclaw/openclaw/issues/216234) Changing an automation’s failure-alert channel keeps the previous channel’s account `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216364](https://github.com/openclaw/openclaw/issues/216364) Update failure: staging (2026.12.2) `P0` `impact:ux-release-blocker` 💬1
- [#216161](https://github.com/openclaw/openclaw/issues/216161) Chat exec approval prompts: "Allow Always" does not say it covers one exact command, and gives no reason when unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216195](https://github.com/openclaw/openclaw/issues/216195) Linux Quick Chat cannot recover side answers after losing a send acknowledgment `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216349](https://github.com/openclaw/openclaw/issues/216349) Systemd release checks reject candidates that already bundle AI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216312](https://github.com/openclaw/openclaw/issues/216312) [Bug]: WhatsApp group history keeps old text after edits from the linked number `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#216350](https://github.com/openclaw/openclaw/issues/216350) iOS chat switching repeats work for unchanged sidebar sections `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216347](https://github.com/openclaw/openclaw/issues/216347) Windows cron receipt test stops at cron.add before checking process ownership `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216306](https://github.com/openclaw/openclaw/issues/216306) [Bug]: Persona model pin prevents OpenAI speech fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216344](https://github.com/openclaw/openclaw/issues/216344) Projects inventory loses its scroll position on browser Back and Forward `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216162](https://github.com/openclaw/openclaw/issues/216162) Claude CLI plugin fork loses the screenshot when its checkpoint is rejected `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216343](https://github.com/openclaw/openclaw/issues/216343) Memory search: make the recency-decay half-life configurable, and decay on something other than the filename `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#216074](https://github.com/openclaw/openclaw/issues/216074) QA model-switch check rejects accurate mission paraphrases `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216340](https://github.com/openclaw/openclaw/issues/216340) Branch summaries follow tool-output language, and reasoning models hit the 2048-token branch-summary limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#216335](https://github.com/openclaw/openclaw/issues/216335) Meetings jumps to the top when using browser Back or Forward between result pages `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216332](https://github.com/openclaw/openclaw/issues/216332) [Bug]: openclaw message --help lists every channel's actions without saying which channel supports which, so agents run WhatsApp read/member info `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216064](https://github.com/openclaw/openclaw/issues/216064) After rotating the Gateway token, paired browsers are told to "rotate/reissue device token" and their reconnects lock the IP out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216311](https://github.com/openclaw/openclaw/issues/216311) New conversations start up to 2 s slower after a minute without one: the skills discovery worker retires when idle `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#216297](https://github.com/openclaw/openclaw/issues/216297) [Feature]: voice-call: let the agent hang up a classic conversation call after its farewell `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#216299](https://github.com/openclaw/openclaw/issues/216299) [Bug]: iOS app is slow to open sessions with large transcripts — first chat.history page is uncapped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216308](https://github.com/openclaw/openclaw/issues/216308) [Bug]: Cron model preflight skips jobs for plugin-transport providers with a loopback placeholder baseUrl (same row as bundled apple-fm) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216305](https://github.com/openclaw/openclaw/issues/216305) Memory Import closes the file list and loses your place on browser Back or Forward `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216260](https://github.com/openclaw/openclaw/issues/216260) [Feature]: Let an authenticated owner/admin turn create an automation owned by the agent's main session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215956](https://github.com/openclaw/openclaw/issues/215956) CI: speech capability registration fails on a missing provider-env-vars.js import `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216268](https://github.com/openclaw/openclaw/issues/216268) Control UI Logs jumps to the live tail on browser Back or Forward `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#216261](https://github.com/openclaw/openclaw/issues/216261) [Bug]: ACPX plugin-tools MCP bridge lists Knowledge read tools but calls fail without session authority `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216266](https://github.com/openclaw/openclaw/issues/216266) [Feature]: assertDeliveryCurrent callback for plugin session events `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#216265](https://github.com/openclaw/openclaw/issues/216265) [Feature]: Expose a session event's occurrence id to the producing plugin's tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#216227](https://github.com/openclaw/openclaw/issues/216227) OpenAI image generation returns 404 when baseUrl is https://api.openai.com `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216021](https://github.com/openclaw/openclaw/issues/216021) [Bug]: macOS Bun reinstall keeps a missing SQLite library and leaves the Gateway unable to start `P1` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#216173](https://github.com/openclaw/openclaw/issues/216173) [Bug]: Verified backups can lose committed Codex data during SQLite checkpoints `clawsweeper:source-repro` `impact:data-loss` `P0` `issue-rating: 🦞 diamond lobster` 💬1
- [#216251](https://github.com/openclaw/openclaw/issues/216251) claude-cli runtime: plugin tool factories missing nativeChannelId and turn-bound delivery capability (Slack DMs) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216228](https://github.com/openclaw/openclaw/issues/216228) plugins update leaves a restored pinned ClawHub plugin without its npm dependencies `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216235](https://github.com/openclaw/openclaw/issues/216235) Desktop Activity loses its scroll position on browser Back and Forward `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215590](https://github.com/openclaw/openclaw/issues/215590) [Bug]: MCP App in a chat conversation goes blank after its transcript row is moved (frame reloads in place; the view answers sandbox-proxy-ready only once) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216066](https://github.com/openclaw/openclaw/issues/216066) [Bug]: Show earlier closes an activity log that was manually expanded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216229](https://github.com/openclaw/openclaw/issues/216229) [Bug]: Inbox shows "Claude – Account needs attention" while the claude-cli runtime works `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#215797](https://github.com/openclaw/openclaw/issues/215797) [Bug]: Existing-session uploads to remote Chrome report success without transferring file contents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216212](https://github.com/openclaw/openclaw/issues/216212) Bug: ElevenLabs speech fallback retries the pinned unavailable model `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#216096](https://github.com/openclaw/openclaw/issues/216096) Linux Quick Chat stays Interrupted after an offline /stop with no reply text `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216155](https://github.com/openclaw/openclaw/issues/216155) [Bug]: Provider-failure reload E2E can inspect the previous turn's error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#215629](https://github.com/openclaw/openclaw/issues/215629) Chat Find hides messages that match only a displayed session-link title `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216153](https://github.com/openclaw/openclaw/issues/216153) Subagents header E2E times out waiting for the yielded status on main `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215644](https://github.com/openclaw/openclaw/issues/215644) [Bug]: Telegram recovery ambiguity regression fails main CI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216079](https://github.com/openclaw/openclaw/issues/216079) WhatsApp replies to the old text when a buffered group message is edited `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216191](https://github.com/openclaw/openclaw/issues/216191) fix(cron): preserve the occurrence receipt when a scheduled job announces into its conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216142](https://github.com/openclaw/openclaw/issues/216142) macOS npm reinstall re-enables a Gateway disabled during package staging `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#216157](https://github.com/openclaw/openclaw/issues/216157) [Bug]: completed-goal replacement E2E waits for submission without confirming `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215692](https://github.com/openclaw/openclaw/issues/215692) First deferred system event fails before the main conversation exists `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216158](https://github.com/openclaw/openclaw/issues/216158) Frozen CI planner checks fail because the sparse harness omits a Node version dependency `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216156](https://github.com/openclaw/openclaw/issues/216156) Header browser tests still expect the pre-redesign Sessions layout `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216094](https://github.com/openclaw/openclaw/issues/216094) Trusted-proxy `allowUsers` matches email identities case-sensitively `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#216196](https://github.com/openclaw/openclaw/issues/216196) Wiki pages with underlined level-one headings are displayed by filename `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216198](https://github.com/openclaw/openclaw/issues/216198) [Feature]: Choose when idle local models unload, with a time for plugged in and one for on battery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#216152](https://github.com/openclaw/openclaw/issues/216152) [Bug]: exec refuses provider tool-call IDs longer than 1,024 characters `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216194](https://github.com/openclaw/openclaw/issues/216194) [Docs Bug]: MCP registry docs omit several mcp add and mcp configure options `bug` `docs` `no-stale` `P3` 💬1
- [#216103](https://github.com/openclaw/openclaw/issues/216103) [Bug]: Pinning an image model drops the configured description prompt `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216034](https://github.com/openclaw/openclaw/issues/216034) Exec approval tests fail when the runner inherits shell startup variables `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216175](https://github.com/openclaw/openclaw/issues/216175) [Feature]: Support non-GitHub forges (self-hosted Forgejo/Gitea) for project sessions, including private repositories and device placement `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#216177](https://github.com/openclaw/openclaw/issues/216177) iOS shows a reconnect notice during brief foreground reconnects `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216181](https://github.com/openclaw/openclaw/issues/216181) Frozen launcher IPC test spends its deadline compiling a fresh TypeScript child `P3` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#216176](https://github.com/openclaw/openclaw/issues/216176) Control UI: older session disappears after switching chats in a fully loaded sidebar `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#216075](https://github.com/openclaw/openclaw/issues/216075) ACP exec approval prompt says "Command approval requested" without the command it would run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216136](https://github.com/openclaw/openclaw/issues/216136) Strict browser SSRF mode: an exact `allowedHostnames` entry skips the private-IP check that default mode applies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#216163](https://github.com/openclaw/openclaw/issues/216163) macOS: SSH-connected dashboard opens unreachable Tailscale Serve sign-in URL on a different tailnet `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216134](https://github.com/openclaw/openclaw/issues/216134) `strictInlineEval` and the security audit miss `git` as an inline-code carrier (`-c alias.x=!cmd`, `core.pager`, `--upload-pack`) `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#216144](https://github.com/openclaw/openclaw/issues/216144) Support export keeps skill and sandbox env values named `*_PASS` (e.g. `IMGFLIP_PASS`) in `config/sanitized.json` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#216145](https://github.com/openclaw/openclaw/issues/216145) Reef guard rejects every current OpenAI and Anthropic model (allow-list stops at gpt-6.1-sol) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#216154](https://github.com/openclaw/openclaw/issues/216154) Model sign-in E2E intermittently misses the native-permission step `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#215880](https://github.com/openclaw/openclaw/issues/215880) [Bug]: macOS Gateway stays on Node after switching to Bun following a package update `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#216133](https://github.com/openclaw/openclaw/issues/216133) [Bug]: Telegram show_widget refused with INPUT_MEDIA_WIDGET_NOT_ALLOWED in a plain private chat on production `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#216120](https://github.com/openclaw/openclaw/issues/216120) [Feature]: memory-core admission policy: exclude sessions by agent (memoryPolicy.excludeSessions.agentIds) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#216098](https://github.com/openclaw/openclaw/issues/216098) [Bug]: `openclaw --version` crashes with a raw SyntaxError on Node 14 instead of showing upgrade guidance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216118](https://github.com/openclaw/openclaw/issues/216118) A stopped chat turn can keep its session busy and delay queued input `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#216116](https://github.com/openclaw/openclaw/issues/216116) Steering rejection does not identify the tool policy comparison that failed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216123](https://github.com/openclaw/openclaw/issues/216123) [Bug]: A queued follow-up's progress-card handoff (adoptProgressDraft) is never offered to the channel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216115](https://github.com/openclaw/openclaw/issues/216115) [Bug]: sessions_spawn from a repository session hosted on a paired node always fails: child dispatch drops the device ("Repository cloud sessions require a managed-node cloud provider or paired node") `P2` `impact:other` 💬1
- [#216110](https://github.com/openclaw/openclaw/issues/216110) [Bug]: Responses rejects a completed message when the terminal snapshot prepends reasoning `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215965](https://github.com/openclaw/openclaw/issues/215965) QA: isolated Telegram candidate fails before the canary when reading private update state `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215897](https://github.com/openclaw/openclaw/issues/215897) Wear OS opens the wrong chat after a notification is tapped while the phone is unreachable `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216091](https://github.com/openclaw/openclaw/issues/216091) Android prepares discarded messages when saving long chats offline `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216102](https://github.com/openclaw/openclaw/issues/216102) [Bug]: Control UI: 💬1
- [#215951](https://github.com/openclaw/openclaw/issues/215951) [Bug]: Tool-loop context-engine assembly runs outside the prepared memory section; memory-rendering engines fail with AgentSelectionRequiredError on multi-agent Gateways (2026.12.5) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215758](https://github.com/openclaw/openclaw/issues/215758) [Bug]: Reading a local closed-world MCP tool’s declaration in Code Mode quarantines MEMORY.md, though calling it does not `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215788](https://github.com/openclaw/openclaw/issues/215788) Claude CLI plugin forks lose the screenshot attached to the selected user message `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#216082](https://github.com/openclaw/openclaw/issues/216082) Update failure: restarting (2026.12.5) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#216078](https://github.com/openclaw/openclaw/issues/216078) Gmail ingest stores damaged messageText instead of the readable HTML body, and the row hash freezes it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215955](https://github.com/openclaw/openclaw/issues/215955) [Bug]: Cold CLI MCP tool construction times out in automation management `P2` `issue-rating: 🦪 silver shellfish` 💬1
- [#215993](https://github.com/openclaw/openclaw/issues/215993) [Bug]: video compression browser test can miss a rendered notice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216059](https://github.com/openclaw/openclaw/issues/216059) [Bug]: iOS loses reading position when returning to Chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216053](https://github.com/openclaw/openclaw/issues/216053) Ship prebuilt OpenClaw ID Iroh bindings for beta and stable Gateway updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#216033](https://github.com/openclaw/openclaw/issues/216033) DM pairing: once 3 requests are pending, a new sender gets no code or reply and the owner is not told `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215910](https://github.com/openclaw/openclaw/issues/215910) [Bug]: Control UI keeps older history held after touch ends on a virtualized-away message `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215986](https://github.com/openclaw/openclaw/issues/215986) [Docs Bug]: strict anchor audit finds duplicate targets and broken section links `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#215931](https://github.com/openclaw/openclaw/issues/215931) [Bug]: Sidebar archive exit browser test can miss the native animation `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#216016](https://github.com/openclaw/openclaw/issues/216016) Crabbox staging recovery refuses partial-clone source witnesses `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#216037](https://github.com/openclaw/openclaw/issues/216037) Local Control UI asks to re-approve a paired browser after a platform change, but a new browser key on the same host pairs without asking `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#216031](https://github.com/openclaw/openclaw/issues/216031) [Bug]: Android OpenClaw Node floods IMPORTANCE_HIGH Chat notifications for every background CLI and multi-agent session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#215964](https://github.com/openclaw/openclaw/issues/215964) WhatsApp ad referral disappears when a follow-up text is batched `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#215620](https://github.com/openclaw/openclaw/issues/215620) Git 9.37 updates reach the new runtime but Doctor cannot obtain exclusive SQLite access `P2` `issue-rating: 🦪 silver shellfish` `maturity:stable` `impact:ux-friction` 💬1
- [#216020](https://github.com/openclaw/openclaw/issues/216020) [Bug]: Native chat source cards repeatedly decode the same favicon `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216002](https://github.com/openclaw/openclaw/issues/216002) [Bug]: Native chat loses submitted text after rejection while typing the next draft `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215671](https://github.com/openclaw/openclaw/issues/215671) [Bug]: A2A task completes empty when the agent yields to a sub-agent, and the resumed answer never reaches an inbound-only peer `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#216003](https://github.com/openclaw/openclaw/issues/216003) [Bug]: iOS reloads photo album previews when a send is confirmed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215723](https://github.com/openclaw/openclaw/issues/215723) [Bug]: openclaw status degradation rows render Gateway control characters without sanitization `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215741](https://github.com/openclaw/openclaw/issues/215741) [Bug]: shapeTargetError returns plain Error so attach remedies degrade to generic CLI failure `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215716](https://github.com/openclaw/openclaw/issues/215716) [Bug]: Removing a paired device leaves its bootstrap bearer live — revoke path missing from removePairedDeviceInWorker `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#215733](https://github.com/openclaw/openclaw/issues/215733) [Bug]: Google Interactions provider reads upstream error body with unbounded response.text() `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#215977](https://github.com/openclaw/openclaw/issues/215977) [Bug]: update repair refuses forever after macOS st_dev change: plugin cohort config restore remaps only the filesystem-root device (included config target changed since last load) `bug` `no-stale` `bug:behavior` `clawsweeper:fix-shape-clear` 💬1
- [#215668](https://github.com/openclaw/openclaw/issues/215668) Bug: update crashes on admitted Node 22 with DisposableStack is not defined `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215667](https://github.com/openclaw/openclaw/issues/215667) Bug: --update is rejected at startup on unsupported Node while update reaches the CLI `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215846](https://github.com/openclaw/openclaw/issues/215846) [Bug]: cron.run-finalization fails once on SQLite lock contention and leaves runningAtMs set; job stays "running" until gateway restart (2026.11.6, still in 2026.12.5) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215968](https://github.com/openclaw/openclaw/issues/215968) iOS repeats session metadata when loading large session lists `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215837](https://github.com/openclaw/openclaw/issues/215837) WhatsApp passes the original group message to the assistant after an untagged edit `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#215575](https://github.com/openclaw/openclaw/issues/215575) Expanded cross-session messages show a divider that is not in the original `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215601](https://github.com/openclaw/openclaw/issues/215601) [Bug]: iOS rewrites unchanged chat sidebar sessions in its local cache `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#215946](https://github.com/openclaw/openclaw/issues/215946) iOS re-encodes session list and chat history responses `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215645](https://github.com/openclaw/openclaw/issues/215645) CI: requester-finish message-wait product test times out after terminal settlement `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#215911](https://github.com/openclaw/openclaw/issues/215911) iOS settings reads system permission status on the UI thread `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215905](https://github.com/openclaw/openclaw/issues/215905) [Bug]: iOS history replay signals a transcript update for discarded commentary `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215895](https://github.com/openclaw/openclaw/issues/215895) iOS keeps preparing Live Activities after they are turned off `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215863](https://github.com/openclaw/openclaw/issues/215863) iOS chat observes bubble width without a reaction pill `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215862](https://github.com/openclaw/openclaw/issues/215862) [Bug]: Slack drops unmentioned corrections beneath a top-level request when reply threading is off `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215850](https://github.com/openclaw/openclaw/issues/215850) iOS Share destinations wait for local cache access on the UI thread `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215612](https://github.com/openclaw/openclaw/issues/215612) [Bug]: iOS checks notification settings on ineligible APNs registration retries `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#215959](https://github.com/openclaw/openclaw/issues/215959) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#215838](https://github.com/openclaw/openclaw/issues/215838) [Bug]: iOS local notification commands query authorization after app opt-out `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215743](https://github.com/openclaw/openclaw/issues/215743) [Feature]: Start live Talk directly from New Session in the Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215821](https://github.com/openclaw/openclaw/issues/215821) iOS requests the model catalog twice when the picker opens during chat loading `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215807](https://github.com/openclaw/openclaw/issues/215807) [Bug]: iOS launch blocks the UI while preparing local chat storage `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#215809](https://github.com/openclaw/openclaw/issues/215809) [Bug]: iOS repeats live reply visibility work during streaming `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215646](https://github.com/openclaw/openclaw/issues/215646) QA handoff cancels a running parent before it can correct spawn arguments `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215808](https://github.com/openclaw/openclaw/issues/215808) iOS streaming reveal repeatedly scans the same growing prose `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215801](https://github.com/openclaw/openclaw/issues/215801) iOS Markdown constructs code fonts for plain text `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215799](https://github.com/openclaw/openclaw/issues/215799) iOS Swarm checks request unused model catalogs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215798](https://github.com/openclaw/openclaw/issues/215798) iOS composer keeps oversized photo previews in drafts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215571](https://github.com/openclaw/openclaw/issues/215571) [Bug]: iOS checks device permissions for secondary Gateway connections `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215779](https://github.com/openclaw/openclaw/issues/215779) iOS camera attachments perform two JPEG encodes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215749](https://github.com/openclaw/openclaw/issues/215749) [Bug]: iOS repeats saved chat routing reads during overlapping restoration `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215958](https://github.com/openclaw/openclaw/issues/215958) CI: official Discord CLI grant read times out on main `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#215726](https://github.com/openclaw/openclaw/issues/215726) iOS chat opening performs a separate history read after subscribing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#216689](https://github.com/openclaw/openclaw/issues/216689) Control UI can show a stale subagent wait after a later run completes
- [#215817](https://github.com/openclaw/openclaw/issues/215817) Deepgram Flux ignores per-file --language when language_hint is configured `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment`

#### 🔒 Closed Issues
- [#215021](https://github.com/openclaw/openclaw/issues/215021) [Bug]: First turn after fresh-state Gateway startup rejects supported `--thinking low` or omits request fields seen after catalog publication
- [#215546](https://github.com/openclaw/openclaw/issues/215546) [Bug]: State database stays locked on Android (Termux, native and proot), blocking channels add
- [#211992](https://github.com/openclaw/openclaw/issues/211992) Mattermost: button clicks are dispatched with CommandAuthorized: false, so an authorized owner's click runs with reduced authority
- [#198386](https://github.com/openclaw/openclaw/issues/198386) [Bug]: Regression in 2026.11.3 — completion replies reject media again
- [#215606](https://github.com/openclaw/openclaw/issues/215606) [Bug]: Control UI shows "No result available" for finished Codex Code Mode scripts while the run is active
- [#199063](https://github.com/openclaw/openclaw/issues/199063) [Bug]: SearXNG preflight DNS ignores search cancellation and timeout
- [#198061](https://github.com/openclaw/openclaw/issues/198061) Session diff fails with "Worktree owner or binding changed" when another worktree is created or removed
- [#216441](https://github.com/openclaw/openclaw/issues/216441) [Bug]: Codex full-history follow-ups lose 128-256 cached tokens on main
- [#211796](https://github.com/openclaw/openclaw/issues/211796) [Bug]: Workboard board automation link cannot be removed, and its session-end nudge runs the job without its condition
- [#215249](https://github.com/openclaw/openclaw/issues/215249) [Bug]: Tool Search answers "Unknown tool id" for a tool kept out by tools.toolSearch.exclude (direct-tool guidance from #161055 misses it)
- [#216202](https://github.com/openclaw/openclaw/issues/216202) SQLite 3.55.0 reports FTS5 hidden table column as BLOB; schema check refuses every agent DB (session_transcript_fts, standing_intents_fts)
- [#215790](https://github.com/openclaw/openclaw/issues/215790) [Bug]: Update status presents completed session-migration notices as current warnings
- [#216348](https://github.com/openclaw/openclaw/issues/216348) Memory watcher crash-recovery integration test fails before the worker outage
- [#216420](https://github.com/openclaw/openclaw/issues/216420) iOS: sending a message unnecessarily reevaluates the chat container
- [#216370](https://github.com/openclaw/openclaw/issues/216370) Sent message stays in the Control UI chat composer while waiting for a reply
- [#210888](https://github.com/openclaw/openclaw/issues/210888) [Bug]: oMLX prefill memory errors are not recognized as recoverable context pressure
- [#216331](https://github.com/openclaw/openclaw/issues/216331) [Bug]: sessions.compact fails on claude-cli sessions since 2026.12.2 — Requested agent harness "claude-cli" is not registered
- [#215957](https://github.com/openclaw/openclaw/issues/215957) First-hop update CI cannot restore the synthetic candidate package
- [#205074](https://github.com/openclaw/openclaw/issues/205074) pre-bootstrap process tests fail on macOS: spoofed Linux platform reads the real /proc/self/mountinfo
- [#215005](https://github.com/openclaw/openclaw/issues/215005) [Bug]: Two Gateway tests expect the old media context for text-only image uploads
- [#214847](https://github.com/openclaw/openclaw/issues/214847) Context-engine compaction retry loses the active task and completed tool result
- [#215823](https://github.com/openclaw/openclaw/issues/215823) iOS Sessions repeats family activity work during ordering
- [#215855](https://github.com/openclaw/openclaw/issues/215855) iOS onboarding runs pairing checks outside the pairing step
- [#215877](https://github.com/openclaw/openclaw/issues/215877) iOS device-settings publications repeat snapshot preparation
- [#215866](https://github.com/openclaw/openclaw/issues/215866) iOS processes hidden Live Activity voice samples during busy turns
- [#215874](https://github.com/openclaw/openclaw/issues/215874) iOS retains inline initials images across distinct mentions
- [#215926](https://github.com/openclaw/openclaw/issues/215926) iOS source previews notify readers for replies without cards
- [#215691](https://github.com/openclaw/openclaw/issues/215691) [Bug]: iOS prepares session cache updates that are discarded
- [#215890](https://github.com/openclaw/openclaw/issues/215890) [Bug]: iOS creates Listen audio backends before playback is requested
- [#215879](https://github.com/openclaw/openclaw/issues/215879) iOS delivery recovery reads the same journal twice
- [#215921](https://github.com/openclaw/openclaw/issues/215921) [Bug]: iOS chat export prepares files on the UI thread
- [#215730](https://github.com/openclaw/openclaw/issues/215730) iOS Search repeats local work when message results change
- [#199714](https://github.com/openclaw/openclaw/issues/199714) [Bug]: Claude CLI agents get large sessions_history results as a file, not inline
- [#215924](https://github.com/openclaw/openclaw/issues/215924) iOS manual connections read the saved TLS pin twice
- [#215930](https://github.com/openclaw/openclaw/issues/215930) iOS scroll anchoring builds an unnecessary intermediate row dictionary
- [#216595](https://github.com/openclaw/openclaw/issues/216595) [Bug]: Long paste over a selected chat draft keeps the old draft and sends both
- [#215869](https://github.com/openclaw/openclaw/issues/215869) iOS sidebar builds unused child fallback entries
- [#215844](https://github.com/openclaw/openclaw/issues/215844) [Bug]: iOS allocates Voice Wake audio while listening is inactive
- [#215828](https://github.com/openclaw/openclaw/issues/215828) iOS reaction updates invalidate unrelated messages
- [#215990](https://github.com/openclaw/openclaw/issues/215990) [Bug]: iOS reparses recently revisited Markdown after long chat scans
- [#216026](https://github.com/openclaw/openclaw/issues/216026) iOS approval cleanup is skipped after unconfirmed push delivery
- [#215872](https://github.com/openclaw/openclaw/issues/215872) [Bug]: Hidden child activity invalidates unchanged iOS sidebar parent rows
- [#215847](https://github.com/openclaw/openclaw/issues/215847) iOS rewrites unchanged approval notification categories on launch
- [#215954](https://github.com/openclaw/openclaw/issues/215954) iOS image viewer reloads a completed photo after paging away
- [#215966](https://github.com/openclaw/openclaw/issues/215966) [Bug]: iOS reply previews process text beyond the displayed excerpt
- [#215988](https://github.com/openclaw/openclaw/issues/215988) iOS Share preparation creates a transport for skipped enrollment
- [#216000](https://github.com/openclaw/openclaw/issues/216000) Apple session observer updates do unnecessary run-ID membership work
- [#216043](https://github.com/openclaw/openclaw/issues/216043) [Bug]: iOS chat keeps animating an empty working label
- [#216208](https://github.com/openclaw/openclaw/issues/216208) iOS chat opening can stall during local Gateway discovery
- [#216210](https://github.com/openclaw/openclaw/issues/216210) iOS composer queues work when keyboard interaction is unchanged
- [#216009](https://github.com/openclaw/openclaw/issues/216009) iOS connection-problem sheet constructs the same monospace font twice
- [#215833](https://github.com/openclaw/openclaw/issues/215833) [Bug]: Windows: backup create fails on the Codex harness's own codex-home/.sqlite-maintenance.lock (EBUSY) while the harness is warm
- [#204082](https://github.com/openclaw/openclaw/issues/204082) Exec approvals ignore OPENCLAW_PROFILE: env-only profiles use the default ~/.openclaw exec-approvals file and socket
- [#216354](https://github.com/openclaw/openclaw/issues/216354) iOS search repeats primary session key classification work
- [#216480](https://github.com/openclaw/openclaw/issues/216480) [Bug]: Labeled screenshots of remote existing-session Chrome time out before capture starts
- [#216559](https://github.com/openclaw/openclaw/issues/216559) [Bug]: Git reinstall discards unpushed commits on the selected branch
- [#216259](https://github.com/openclaw/openclaw/issues/216259) Forked Codex subagent cannot see an image the parent attached in WebChat
- [#216097](https://github.com/openclaw/openclaw/issues/216097) ACP reconnect can hide a completed Claude answer when the first tool runs offline
- [#216546](https://github.com/openclaw/openclaw/issues/216546) [Bug]: Explicit delivery repair fails for retained legacy automations
- [#216557](https://github.com/openclaw/openclaw/issues/216557) [Bug]: Slack first-reply mode keeps the final answer threaded after a tool acknowledgement
- [#216532](https://github.com/openclaw/openclaw/issues/216532) [Bug]: Wear reply notifications cannot open after switching phone agents
- [#216527](https://github.com/openclaw/openclaw/issues/216527) ACP reconnect leaves completed Code Mode tools running without their output
- [#216524](https://github.com/openclaw/openclaw/issues/216524) Gateway retains old session-sharing policies while a viewer stays connected
- [#216512](https://github.com/openclaw/openclaw/issues/216512) Git reinstall from a linked worktree fails with “local changes” after an update
- [#216548](https://github.com/openclaw/openclaw/issues/216548) [Bug]: Offline ArrowUp recall gets stuck at a long prompt
- [#216553](https://github.com/openclaw/openclaw/issues/216553) [Bug]: OpenAI image generation drops model-specific headers
- [#216440](https://github.com/openclaw/openclaw/issues/216440) [Bug]: Configure wizard pulls an Ollama model from the provider server instead of its model URL
- [#215009](https://github.com/openclaw/openclaw/issues/215009) [Bug]: `openclaw nodes pending` doesn't show which commands a node is asking for
- [#215012](https://github.com/openclaw/openclaw/issues/215012) [Bug]: `openclaw dashboard --json` prints the shared Gateway token and plaintext password
- [#215989](https://github.com/openclaw/openclaw/issues/215989) HeyGen video requests send reference images outside the published input contract
- [#216516](https://github.com/openclaw/openclaw/issues/216516) iOS loses the reply target of an unsent draft after switching chats
- [#216513](https://github.com/openclaw/openclaw/issues/216513) OpenAI transcription fails when the shared audio language is auto
- [#216445](https://github.com/openclaw/openclaw/issues/216445) uv-installed skill tools remain unavailable after the first user-local installation
- [#216469](https://github.com/openclaw/openclaw/issues/216469) [Bug]: LINE sends images over 1 MB as their own preview
- [#215468](https://github.com/openclaw/openclaw/issues/215468) [Bug]: PostgreSQL queued-final recovery tests exhaust the 90s budget under contention
- [#216409](https://github.com/openclaw/openclaw/issues/216409) An unused image-default header blocks descriptions from an explicitly selected Ollama model
- [#216464](https://github.com/openclaw/openclaw/issues/216464) ACP leaves completed parallel Claude Code file reads running after reconnect
- [#216424](https://github.com/openclaw/openclaw/issues/216424) macOS Bun installer re-enables a Gateway disabled during package download
- [#216416](https://github.com/openclaw/openclaw/issues/216416) iOS hides cached pinned chats when switching agents offline
- [#216417](https://github.com/openclaw/openclaw/issues/216417) [Bug]: Retrying /stop from fresh Linux Quick Chat cancels a newer dashboard reply
- [#215974](https://github.com/openclaw/openclaw/issues/215974) [Bug]: ArrowUp recalls only the long-prompt preview after reloading web chat
- [#216384](https://github.com/openclaw/openclaw/issues/216384) Changing an automation’s announcement channel keeps the previous channel’s account
- [#216373](https://github.com/openclaw/openclaw/issues/216373) Claude CLI plugin fork loses earlier screenshots when the native session file is already gone
- [#216355](https://github.com/openclaw/openclaw/issues/216355) Changing the user timezone can discard a waiting reminder's required notification
- [#215568](https://github.com/openclaw/openclaw/issues/215568) [Bug]: Fresh dashboard chats echo inbound metadata with a small local Qwen model
- [#215445](https://github.com/openclaw/openclaw/issues/215445) llama.cpp cache refill can query an existing memory index with replacement GGUF weights
- [#216104](https://github.com/openclaw/openclaw/issues/216104) [Bug]: Git installer reinstall reports success but still runs the previous release
- [#215663](https://github.com/openclaw/openclaw/issues/215663) Live session-status QA can call sessions_spawn and time out without testing session_status
- [#216385](https://github.com/openclaw/openclaw/issues/216385) [Bug]: Active chat Stop leaves MCP child processes and anchors running
- [#216379](https://github.com/openclaw/openclaw/issues/216379) Claude CLI auth shows 'missing' in status despite working correctly
- [#216329](https://github.com/openclaw/openclaw/issues/216329) Deferred system event waits for a quiet interval while an earlier one-shot runs without it
- [#216304](https://github.com/openclaw/openclaw/issues/216304) Agent Plugins MCP tools fail when relative arguments use a custom working directory
- [#216359](https://github.com/openclaw/openclaw/issues/216359) TUI sends a deferred launch message to Home after its remembered chat is deleted
- [#216234](https://github.com/openclaw/openclaw/issues/216234) Changing an automation’s failure-alert channel keeps the previous channel’s account
- [#216364](https://github.com/openclaw/openclaw/issues/216364) Update failure: staging (2026.12.2)
- [#216195](https://github.com/openclaw/openclaw/issues/216195) Linux Quick Chat cannot recover side answers after losing a send acknowledgment
- [#216349](https://github.com/openclaw/openclaw/issues/216349) Systemd release checks reject candidates that already bundle AI
- [#216312](https://github.com/openclaw/openclaw/issues/216312) [Bug]: WhatsApp group history keeps old text after edits from the linked number
- [#204235](https://github.com/openclaw/openclaw/issues/204235) Cross-OS release checks save about 12 npm cache entries of 500 MB per release run
- [#216306](https://github.com/openclaw/openclaw/issues/216306) [Bug]: Persona model pin prevents OpenAI speech fallback
- [#216162](https://github.com/openclaw/openclaw/issues/216162) Claude CLI plugin fork loses the screenshot when its checkpoint is rejected
- [#216074](https://github.com/openclaw/openclaw/issues/216074) QA model-switch check rejects accurate mission paraphrases
- [#215956](https://github.com/openclaw/openclaw/issues/215956) CI: speech capability registration fails on a missing provider-env-vars.js import
- [#216227](https://github.com/openclaw/openclaw/issues/216227) OpenAI image generation returns 404 when baseUrl is https://api.openai.com
- [#216021](https://github.com/openclaw/openclaw/issues/216021) [Bug]: macOS Bun reinstall keeps a missing SQLite library and leaves the Gateway unable to start
- [#216173](https://github.com/openclaw/openclaw/issues/216173) [Bug]: Verified backups can lose committed Codex data during SQLite checkpoints
- [#216228](https://github.com/openclaw/openclaw/issues/216228) plugins update leaves a restored pinned ClawHub plugin without its npm dependencies
- [#215590](https://github.com/openclaw/openclaw/issues/215590) [Bug]: MCP App in a chat conversation goes blank after its transcript row is moved (frame reloads in place; the view answers sandbox-proxy-ready only once)
- [#215318](https://github.com/openclaw/openclaw/issues/215318) [Bug]: Windows installer activates a deliberately disabled Gateway task
- [#216066](https://github.com/openclaw/openclaw/issues/216066) [Bug]: Show earlier closes an activity log that was manually expanded
- [#216212](https://github.com/openclaw/openclaw/issues/216212) Bug: ElevenLabs speech fallback retries the pinned unavailable model
- [#216096](https://github.com/openclaw/openclaw/issues/216096) Linux Quick Chat stays Interrupted after an offline /stop with no reply text
- [#216155](https://github.com/openclaw/openclaw/issues/216155) [Bug]: Provider-failure reload E2E can inspect the previous turn's error
- [#215629](https://github.com/openclaw/openclaw/issues/215629) Chat Find hides messages that match only a displayed session-link title
- [#216153](https://github.com/openclaw/openclaw/issues/216153) Subagents header E2E times out waiting for the yielded status on main
- [#215644](https://github.com/openclaw/openclaw/issues/215644) [Bug]: Telegram recovery ambiguity regression fails main CI
- [#216079](https://github.com/openclaw/openclaw/issues/216079) WhatsApp replies to the old text when a buffered group message is edited
- [#216142](https://github.com/openclaw/openclaw/issues/216142) macOS npm reinstall re-enables a Gateway disabled during package staging
- [#216157](https://github.com/openclaw/openclaw/issues/216157) [Bug]: completed-goal replacement E2E waits for submission without confirming
- [#215692](https://github.com/openclaw/openclaw/issues/215692) First deferred system event fails before the main conversation exists
- [#216158](https://github.com/openclaw/openclaw/issues/216158) Frozen CI planner checks fail because the sparse harness omits a Node version dependency
- [#216156](https://github.com/openclaw/openclaw/issues/216156) Header browser tests still expect the pre-redesign Sessions layout
- [#216152](https://github.com/openclaw/openclaw/issues/216152) [Bug]: exec refuses provider tool-call IDs longer than 1,024 characters
- [#216103](https://github.com/openclaw/openclaw/issues/216103) [Bug]: Pinning an image model drops the configured description prompt
- [#216034](https://github.com/openclaw/openclaw/issues/216034) Exec approval tests fail when the runner inherits shell startup variables
- [#215880](https://github.com/openclaw/openclaw/issues/215880) [Bug]: macOS Gateway stays on Node after switching to Bun following a package update
- [#216115](https://github.com/openclaw/openclaw/issues/216115) [Bug]: sessions_spawn from a repository session hosted on a paired node always fails: child dispatch drops the device ("Repository cloud sessions require a managed-node cloud provider or paired node")
- [#215965](https://github.com/openclaw/openclaw/issues/215965) QA: isolated Telegram candidate fails before the canary when reading private update state
- [#215897](https://github.com/openclaw/openclaw/issues/215897) Wear OS opens the wrong chat after a notification is tapped while the phone is unreachable
- [#216102](https://github.com/openclaw/openclaw/issues/216102) [Bug]: Control UI:
- [#215951](https://github.com/openclaw/openclaw/issues/215951) [Bug]: Tool-loop context-engine assembly runs outside the prepared memory section; memory-rendering engines fail with AgentSelectionRequiredError on multi-agent Gateways (2026.12.5)
- [#215758](https://github.com/openclaw/openclaw/issues/215758) [Bug]: Reading a local closed-world MCP tool’s declaration in Code Mode quarantines MEMORY.md, though calling it does not
- [#214266](https://github.com/openclaw/openclaw/issues/214266) Make other agents discoverable from the New Session avatar
- [#215788](https://github.com/openclaw/openclaw/issues/215788) Claude CLI plugin forks lose the screenshot attached to the selected user message
- [#215955](https://github.com/openclaw/openclaw/issues/215955) [Bug]: Cold CLI MCP tool construction times out in automation management
- [#215993](https://github.com/openclaw/openclaw/issues/215993) [Bug]: video compression browser test can miss a rendered notice
- [#215910](https://github.com/openclaw/openclaw/issues/215910) [Bug]: Control UI keeps older history held after touch ends on a virtualized-away message
- [#215986](https://github.com/openclaw/openclaw/issues/215986) [Docs Bug]: strict anchor audit finds duplicate targets and broken section links
- [#215931](https://github.com/openclaw/openclaw/issues/215931) [Bug]: Sidebar archive exit browser test can miss the native animation
- [#216016](https://github.com/openclaw/openclaw/issues/216016) Crabbox staging recovery refuses partial-clone source witnesses
- [#214431](https://github.com/openclaw/openclaw/issues/214431) [Feature]: Make the Sessions page a scannable list with bulk archive and group/person filters
- [#215964](https://github.com/openclaw/openclaw/issues/215964) WhatsApp ad referral disappears when a follow-up text is batched
- [#215293](https://github.com/openclaw/openclaw/issues/215293) Deepgram proxy transcription requires an unrelated API key even with a working bearer
- [#215620](https://github.com/openclaw/openclaw/issues/215620) Git 9.37 updates reach the new runtime but Doctor cannot obtain exclusive SQLite access
- [#215272](https://github.com/openclaw/openclaw/issues/215272) Landlock-confined node workers fail on RHEL-family runtimes: OpenSSL cannot read /etc/pki/tls/openssl.cnf
- [#209122](https://github.com/openclaw/openclaw/issues/209122) [Feature]: Name the exec call in the 'finalization after process failure' warning
- [#215439](https://github.com/openclaw/openclaw/issues/215439) [Bug]: Fork from here drops PDF attachments from the restored composer
- [#202024](https://github.com/openclaw/openclaw/issues/202024) [Bug]: Linux embedded dashboard cannot request microphone permission
- [#214322](https://github.com/openclaw/openclaw/issues/214322) [Bug]: Published-driver update cell in legacy SQLite mode fails before the update on released drivers
- [#215668](https://github.com/openclaw/openclaw/issues/215668) Bug: update crashes on admitted Node 22 with DisposableStack is not defined
- [#215667](https://github.com/openclaw/openclaw/issues/215667) Bug: --update is rejected at startup on unsupported Node while update reaches the CLI
- [#215846](https://github.com/openclaw/openclaw/issues/215846) [Bug]: cron.run-finalization fails once on SQLite lock contention and leaves runningAtMs set; job stays "running" until gateway restart (2026.11.6, still in 2026.12.5)
- [#214782](https://github.com/openclaw/openclaw/issues/214782) iOS: typing resumes late after closing the Add menu
- [#214474](https://github.com/openclaw/openclaw/issues/214474) [Bug]: MCP App card opened through Tool Search (tool_call) cannot be restored from the transcript after a Gateway restart ("view expired")
- [#215837](https://github.com/openclaw/openclaw/issues/215837) WhatsApp passes the original group message to the assistant after an untagged edit
- [#214800](https://github.com/openclaw/openclaw/issues/214800) [Bug]: iOS Talk can lose a reply that finishes before acknowledgment
- [#215575](https://github.com/openclaw/openclaw/issues/215575) Expanded cross-session messages show a divider that is not in the original
- [#215601](https://github.com/openclaw/openclaw/issues/215601) [Bug]: iOS rewrites unchanged chat sidebar sessions in its local cache
- [#215645](https://github.com/openclaw/openclaw/issues/215645) CI: requester-finish message-wait product test times out after terminal settlement
- [#215862](https://github.com/openclaw/openclaw/issues/215862) [Bug]: Slack drops unmentioned corrections beneath a top-level request when reply threading is off
- [#215612](https://github.com/openclaw/openclaw/issues/215612) [Bug]: iOS checks notification settings on ineligible APNs registration retries
- [#215743](https://github.com/openclaw/openclaw/issues/215743) [Feature]: Start live Talk directly from New Session in the Control UI
- [#214931](https://github.com/openclaw/openclaw/issues/214931) iOS Files uses unnecessary CPU when previewing and sharing workspace images
- [#215646](https://github.com/openclaw/openclaw/issues/215646) QA handoff cancels a running parent before it can correct spawn arguments
- [#215571](https://github.com/openclaw/openclaw/issues/215571) [Bug]: iOS checks device permissions for secondary Gateway connections
- [#213870](https://github.com/openclaw/openclaw/issues/213870) macOS shell installer rerun starts a stopped Gateway
- [#215817](https://github.com/openclaw/openclaw/issues/215817) Deepgram Flux ignores per-file --language when language_hint is configured

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 269,448 · **Open issues:** 54,776 · **Last push:** <1h ago

On December 9, 2026, Hermes Agent released version 1.0.0, dubbed "The Olympus Release," which was published with a waived test, acknowledging several known issues from its ongoing pipeline; notably, there were concerns regarding a provider transition to a Google plugin and some egress flaky tests. No pull requests were merged in the last 24 hours, but multiple new issues emerged, including a significant bug (#166580) where the Editor MCP handshake encounters a hardcoded 5-second budget, leading to connection failures during cold starts. Other notable issues include a local provider fallback problem (#166661) and a bug affecting the desktop model picker that causes 404 errors (#166619) when the system attempts to switch to a rejected model ID. These issues could affect usability and stability as users adapt to the changes in the latest release.

#### 🚀 New Releases
- [v1.0.0](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.0) Hermes Agent v1.0.0 — The Olympus Release

#### 🐛 New Issues
- [#166580](https://github.com/NousResearch/hermes-agent/issues/166580) Editor MCP handshake gets a hardcoded 5s budget: every turn dies with acp_mcp_discovery_failed when `npx <server>` cold-starts slower `type/bug` `comp/gateway` `P2` 💬2
- [#166661](https://github.com/NousResearch/hermes-agent/issues/166661) Auxiliary tasks with provider: local silently fall back to main model instead of named custom provider `type/bug` `comp/agent` `tool/file` `area/config` 💬1
- [#166309](https://github.com/NousResearch/hermes-agent/issues/166309) Desktop: group chat autocomplete keeps old @handles after bots are renamed `type/bug` `tool/file` `P2` `comp/desktop` 💬1
- [#166619](https://github.com/NousResearch/hermes-agent/issues/166619) [Bug]: Desktop model picker sends an Anthropic-native model id to Nous Portal; the rejected switch is still used and the next turn 404s `type/bug` `provider/nous` `P2` `comp/desktop` 💬1
- [#166672](https://github.com/NousResearch/hermes-agent/issues/166672) [Feature]: Option to simplify the sidebar for a single agent `type/feature` `P3` `comp/desktop` `desktop/settings`
- [#166670](https://github.com/NousResearch/hermes-agent/issues/166670) feat: per-session scheduled message send (delayed /queue and proactive quota-reset resume) `type/feature` `comp/gateway` `P3` `area/sessions`
- [#166666](https://github.com/NousResearch/hermes-agent/issues/166666) plugin-catalog: epistemic-harness pin is incompatible with Hermes v1.0.0 itself `type/bug` `comp/plugins` `P2` `area/install-update`
- [#166665](https://github.com/NousResearch/hermes-agent/issues/166665) [Bug][Desktop] Remote multi-profile gateway: active-profile.json causes 45s silence check to query default profile and stamp false "Hermes ended this turn without a reply." `type/bug` `P3` `comp/desktop` `area/sessions`
- [#166664](https://github.com/NousResearch/hermes-agent/issues/166664) kanban notifier: local-platform wakes marked delivered (last_ping_event_id advances) but never surface in desktop chat; fenced gateway epochs spammed 402k notify failures `type/bug` `comp/gateway` `tool/delegate` `P2`
- [#166662](https://github.com/NousResearch/hermes-agent/issues/166662) Desktop (Windows): SSH connection opens a new SSH login per request since v1.0.0 and overloads the remote host `type/perf` `backend/ssh` `P2` `comp/desktop`
- [#166659](https://github.com/NousResearch/hermes-agent/issues/166659) Kanban: worker-only turn cap (kanban.worker_max_turns / per-task max_turns), ending as a block, not a crash `type/feature` `comp/gateway` `area/config` `P3`
- [#166653](https://github.com/NousResearch/hermes-agent/issues/166653) [Bug]: Windows `cua-driver update --apply` installs a second copy Hermes ignores, edits user PATH and registers autostart — while the pin stays 0.52.0 `type/bug` `comp/tools` `P2` `area/install-update`
- [#166647](https://github.com/NousResearch/hermes-agent/issues/166647) [Feature]: Desktop (redesign) — left hover-reveal strip sits inside the chat frame instead of the Chats rail button, with no hover delay `type/bug` `P3` `comp/desktop` `area/webapp`
- [#166644](https://github.com/NousResearch/hermes-agent/issues/166644) [Bug]: Entitlement-shaped 403 never rotates the credential pool: a lapsed-plan row fails every turn while a healthy row waits `type/bug` `comp/agent` `provider/anthropic` `area/auth`
- [#166643](https://github.com/NousResearch/hermes-agent/issues/166643) [Bug]: Desktop redesign: oversized left sidebar and UI scale setting has no visible effect `type/bug` `P3` `comp/desktop` `desktop/settings`
- [#166641](https://github.com/NousResearch/hermes-agent/issues/166641) [Feature]: Desktop redesigned sidebar: unified cross-gateway chat list sorted by last update `type/feature` `P3` `comp/desktop` `area/sessions`
- [#166640](https://github.com/NousResearch/hermes-agent/issues/166640) v1.0.0: /api/webapp/socket-ticket now 400s on a JSON body it used to ignore (breaks released third-party clients) `type/bug` `comp/gateway` `P2` `area/webapp`
- [#166639](https://github.com/NousResearch/hermes-agent/issues/166639) slack: empty TimeoutError text from chat.postMessage defeats the double-send guard — delivered reply is re-sent as plain text `type/bug` `comp/plugins` `platform/slack` `P2`
- [#166635](https://github.com/NousResearch/hermes-agent/issues/166635) [Bug]: Desktop 1.0 first launch fails on restricted networks — default-plugin git clone times out (elapsed_ms=120011) and blows the backend-connect deadline `type/bug` `P2` `comp/desktop` `area/profiles`
- [#166638](https://github.com/NousResearch/hermes-agent/issues/166638) [Feature]: Plugin hook with provider-reported context usage and effective compression threshold after each turn `type/feature` `comp/agent` `P3` `area/sessions`

#### 🔒 Closed Issues
- [#142889](https://github.com/NousResearch/hermes-agent/issues/142889) [Bug]: Shared webhook adapter drops profile-bound (--route-profile) deliveries at durable admission (route_digest not_found)
- [#105048](https://github.com/NousResearch/hermes-agent/issues/105048) [Feature]: opt-in human observer for Bot Chat

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,539 · **Open issues:** 12,128 · **Last push:** <1h ago

The vLLM project released version 0.35.0, incorporating 1709 commits from 571 contributors, including the introduction of new models such as Kimi K3.1 Pro and Tencent HY4 with key features like multimodal support and upgraded decoding capabilities. Among the significant merged pull requests, enhancements included bug fixes for filesystem entries and unscheduled plan pin releases, as well as performance improvements for specific models like Qwen3-30B-A3B. Additionally, a notable issue was raised regarding Qwen3.6-35B-A3B, where a decoding context parallel setup resulted in NaN logits and structured-output request failures. Overall, the day showcased substantial advancements and the discovery of critical bugs that need addressing.

#### 🚀 New Releases
- [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) v0.35.0

#### ✅ Merged PRs
- [#72741](https://github.com/vllm-project/vllm/pull/72741) [Bugfix][EC] Recompute filesystem entries exceeding CPU tier capacity
- [#72908](https://github.com/vllm-project/vllm/pull/72908) [Bugfix][KV Offload] Release an unscheduled plan's pins when nothing is in flight
- [#72822](https://github.com/vllm-project/vllm/pull/72822) [Perf][Qwen4Exp] Enable fused hc_up_gate_mix_small_m on SM80
- [#73003](https://github.com/vllm-project/vllm/pull/73003) [Kernel][MoE] Add RTX 4090 FP8 fused MoE configs for Qwen3-30B-A3B (TP1/TP2)
- [#69949](https://github.com/vllm-project/vllm/pull/69949) [Perf] Run small-M block-FP8 GEMMs on FlashInfer's TRT-LLM kernel on SM100 and SM103
- [#72846](https://github.com/vllm-project/vllm/pull/72846) [Bugfix][Spec Decode][Qwen4Exp] Avoid temporary MTP vocab allocations
- [#64735](https://github.com/vllm-project/vllm/pull/64735) [Refactor] Simplify GLM sparse indexer decode grouping with gather
- [#72956](https://github.com/vllm-project/vllm/pull/72956) [CI/Build] Lock cuda-bindings and cuda-python to the CUDA 13 image's versions
- [#69353](https://github.com/vllm-project/vllm/pull/69353) [Bugfix][Multimodal] Accept NumPy and tensor images in the remaining vLLM-owned processors
- [#71616](https://github.com/vllm-project/vllm/pull/71616) [Model] Add OmniEVIE-4B support
- [#72712](https://github.com/vllm-project/vllm/pull/72712) [Bugfix][LoRA] Accept classification adapters with an unused pre_classifier entry
- [#69723](https://github.com/vllm-project/vllm/pull/69723) [Model] Add NemotronForDecision: bidirectional decision reads, one per question or packed
- [#69950](https://github.com/vllm-project/vllm/pull/69950) [ROCm][Kernel] Migrate quick reduce to libtorch stable

#### 🐛 New Issues
- [#72719](https://github.com/vllm-project/vllm/issues/72719) [Bug]: Qwen3.6-35B-A3B with decode context parallel (DCP=2) + MTP speculative decoding: NaN logits, structured-output requests fail with "grammar rejected tokens [0]" (HTTP 500) `structured-output` `speculative-decoding` `qwen` 💬16
- [#72871](https://github.com/vllm-project/vllm/issues/72871) [RFC]: Tracker for mm_device_do_normalize model support 💬10
- [#72983](https://github.com/vllm-project/vllm/issues/72983) [Bug]: `BaseLinearLayerWithLoRA._apply_async_impl` allocates `(S, output_size)` instead of `(B * S, output_size)` for 3D inputs, causing out-of-bounds GPU writes in `_lora_expand_kernel` `bug` 💬5
- [#72770](https://github.com/vllm-project/vllm/issues/72770) [RFC]: Transformers backend: sparse and compressed attention models (ERNIE 5.5, DeepSeek-V4 family) `RFC` `deepseek` `quantization` 💬4
- [#72875](https://github.com/vllm-project/vllm/issues/72875) [RFC]: Replace the Python KV Cache Manager with Rust `RFC` `rust` `kv-cache-manager` 💬1
- [#72805](https://github.com/vllm-project/vllm/issues/72805) [Bug]: [Qwen4] Day-0 image: continue_final_message unsupported; Rust frontend ignores --enable-auto-tool-choice and fails to start with --chat-template `bug` `tool-calling` `qwen` `rust` 💬4
- [#72851](https://github.com/vllm-project/vllm/issues/72851) [Feature]: Native Qwen4 tokenizer `feature request` `qwen` 💬3
- [#72907](https://github.com/vllm-project/vllm/issues/72907) [Bug][KV Offload]: Unscheduled plan keeps a re-landed key pinned when nothing is in flight 💬3
- [#72984](https://github.com/vllm-project/vllm/issues/72984) [Bug]: `_get_lora_b_ptr` omits `offset_start` from `_LORA_B_PTR_DICT` cache key, and `_lora_expand_fp8` hardcodes `CAST_TYPE = False` on FP32 shrink inputs `bug` 💬3
- [#72892](https://github.com/vllm-project/vllm/issues/72892) [Feature]: Support EKA-1 (EkaV1ForCausalLM)
- [#72840](https://github.com/vllm-project/vllm/issues/72840) [Bug]: [ROCm][RDNA4] Cold long-context prefill is ~18x slower than warm (prefix-cached) prefill on Qwen3.8-27B (GDN) — gfx1201, ~400 tok/s effective `bug` `rocm` `qwen` `quantization` 💬3
- [#72947](https://github.com/vllm-project/vllm/issues/72947) [Bug]: NIXL push mode requests with parallel sampling (n > 1) time out `kv-connector` 💬2
- [#72906](https://github.com/vllm-project/vllm/issues/72906) [RFC]: Support Arbitrary Rank Scale-down in Elastic EP 💬1
- [#72876](https://github.com/vllm-project/vllm/issues/72876) [Bug]: API server stalls for tens of seconds when FastIncrementalDetokenizer decodes the whole prompt again for each output token that produces no text `bug` 💬2
- [#72991](https://github.com/vllm-project/vllm/issues/72991) [Bug]: `enable_adaptive_verification` corrupts output tokens (duplicated/dropped/stray tokens) with MTP and DFlash on v0.34.0; ~2 pt accuracy loss on GLM-5.3 `quantization` `glm` 💬1
- [#72945](https://github.com/vllm-project/vllm/issues/72945) [Bug]: XPress fused_add_argmax_to_blk / fused_topc_argmax_to_blk read 8 bytes OOB (cross-request token leak) when logits contain NaN 💬1
- [#72946](https://github.com/vllm-project/vllm/issues/72946) [Bug]: Inkling2 Triton ops put num_tokens on CUDA grid axis Y, crashing with invalid argument at >= 65536 tokens `inkling` 💬1
- [#72940](https://github.com/vllm-project/vllm/issues/72940) [Bug]: v0.35.0 GLM-5.3-Flash NVFP4 (RedHatAI) fails with "different quantization schemes" for in_proj_qkvbfg_a; ~33% lower 5-way throughput after workaround (GB300, TP=1) `bug` `quantization` `glm` 💬1
- [#72927](https://github.com/vllm-project/vllm/issues/72927) [Bug]: Extensible KV cache sizing misses MLA's context partials (init_mla_context_partial); OOM at runtime when the measured transient is small `bug` 💬1
- [#72909](https://github.com/vllm-project/vllm/issues/72909) [RFC] Asymmetric Hot-BF16 / Cold-INT2 UVA Offloading inside FULL CUDA Graph for Sparse MoE `quantization` 💬1
- [#72921](https://github.com/vllm-project/vllm/issues/72921) [Bug]: instanttensor_weights_iterator holds process-lifetime world_group.device_group NCCL buffers 💬1
- [#72894](https://github.com/vllm-project/vllm/issues/72894) [Bug]: `--pipeline-parallel-size 4` with `--no-async-scheduling` returns garbled greedy completions under concurrent load (no speculative decoding) `speculative-decoding` 💬1
- [#72891](https://github.com/vllm-project/vllm/issues/72891) [Bug] awq_triton kernels ignore input strides/contiguity and broadcast a single quantization group per tile when block_size > group_size `quantization` 💬1
- [#72890](https://github.com/vllm-project/vllm/issues/72890) [Bug] lightning_attention passes un-sliced kv_history across chunks for d > 128, misindexing _fwd_kv_reduce and crashing on torch.cat 💬1
- [#72828](https://github.com/vllm-project/vllm/issues/72828) [Bug][HiSparse] Hybrid models (GLM-5.3-Flash) lose prefix-cache hits: with HiSparse, OffloadingConnector offloads only the indexer group, KDA/mamba state stays GPU-only `glm` 💬1
- [#72735](https://github.com/vllm-project/vllm/issues/72735) [Bug]: Cohere `/v2/embed` misclassifies text tokens in a mixed image batch `bug` `cohere` 💬1
- [#72714](https://github.com/vllm-project/vllm/issues/72714) [Bug]: NCCL error: unhandled cuda error when serving Qwen4-35B-A3B-FP8 with TP=4 on A100 (vllm/vllm-openai:qwen4) `qwen` 💬1
- [#72748](https://github.com/vllm-project/vllm/issues/72748) [Bug]: `IndexError` in sliding-window / Mamba `find_longest_cache_hit` when block hashes use 2+ lookahead tokens (multi-module MTP) `bug` 💬1
- [#73007](https://github.com/vllm-project/vllm/issues/73007) [Bug]: DeepSeek-V4 P/D: decoder re-pulls the full prompt KV over NIXL on every turn `deepseek` `kv-connector` `kv-cache-manager`
- [#73020](https://github.com/vllm-project/vllm/issues/73020) [Performance]: Asymmetric FP8 MoE block-scale refinement ([w13_block_n, 128] / [128, w2_block_k]) for non-128-aligned TP shards `performance` `quantization`
- [#73014](https://github.com/vllm-project/vllm/issues/73014) [Bug][KV Offload][P2P] Reused primary-tier chunks are credited as loaded from a peer's self-reported success, without being scrubbed
- [#72721](https://github.com/vllm-project/vllm/issues/72721) [Bug]: `/generative_scoring` silently discards scored items at the context boundary `bug`
- [#72985](https://github.com/vllm-project/vllm/issues/72985) [Bug]: `linear_decode_forward_triton` leaves `PAD_SLOT_ID` rows uninitialized in V1 uniform-batch CUDAGraphs, drops `D % 32` tail features via `D // BLOCK_SIZE`, and fails on non-power-of-2 `head_dim` `bug` `quantization`
- [#72975](https://github.com/vllm-project/vllm/issues/72975) [Performance]: SM12x block-FP8 DeepGEMM MoE quantizes padding rows
- [#72961](https://github.com/vllm-project/vllm/issues/72961) [Feature]: Hybrid attention + GDN/Mamba models: a follow-up request cannot reuse the state of the previous request's generated tokens
- [#72917](https://github.com/vllm-project/vllm/issues/72917) [CI infra] Raise the CPU agents' root disk to gp3 1000 MB/s (image pulls are disk-bound)
- [#72878](https://github.com/vllm-project/vllm/issues/72878) [Feature]: Sleep mode with MooncakeStoreConnector over TCP
- [#72829](https://github.com/vllm-project/vllm/issues/72829) [RFC]: Deduplicate update-compatible CUDA graph executables
- [#72865](https://github.com/vllm-project/vllm/issues/72865) [Bug]: NIXL pull producer reaps send leases before polling queued heartbeats since #69701 `kv-connector`
- [#72810](https://github.com/vllm-project/vllm/issues/72810) [RFC]: Start the KV transfer when the hint arrives, not when the request does `kv-connector`
- [#72842](https://github.com/vllm-project/vllm/issues/72842) [Bug]: Detached prefill checkpoints leave stale ReplaySSM trackers on recycled Mamba2 and GDN pages
- [#72830](https://github.com/vllm-project/vllm/issues/72830) [RFC]: 4-bit Paged KV-cache (K4V4) + sink-aware block-sparse decode backend for vLLM V1 `feature request` `quantization`
- [#72737](https://github.com/vllm-project/vllm/issues/72737) [Bug]: Nonstreaming derender drops actual MoE `routed_experts` `bug`
- [#72776](https://github.com/vllm-project/vllm/issues/72776) RFC / Community Plugin] 4-bit Paged KV-Cache + Dynamic Block-Sparse GQA Backend for vLLM V1 (Triton) `feature request` `quantization`
- [#72739](https://github.com/vllm-project/vllm/issues/72739) [RFC]: Report the selected kernel, skipped candidates and active fusions per layer `quantization`
- [#72711](https://github.com/vllm-project/vllm/issues/72711) NCCL error: unhandled cuda error when serving Qwen4-35B-A3B-FP8 with TP=4 on A100 (vllm/vllm-openai:qwen4) `qwen`
- [#72713](https://github.com/vllm-project/vllm/issues/72713) [Bug]: NixlConnector: early heartbeats during _reqs_to_process break lease-mirror soundness and pending handshakes drop initial heartbeats

#### 🔒 Closed Issues
- [#38171](https://github.com/vllm-project/vllm/issues/38171) [Feature]: Add TurboQuant Support for KV Cache Quantization
- [#38887](https://github.com/vllm-project/vllm/issues/38887) [Bug]: Gemma 4 E4B extremely slow on v0.19.0 forced TRITON_ATTN fallback yields ~9 tok/s on RTX 4090 (vs ~100+ tok/s for comparable Llama 3B)
- [#41838](https://github.com/vllm-project/vllm/issues/41838) [Bug]: Eagle 2/3 acceptance length regression over time
- [#66699](https://github.com/vllm-project/vllm/issues/66699) [ROCm Product Quality Control]: Weekly Kimi Vendor Verifier (KVV) accuracy regression testing CI on AMD
- [#30167](https://github.com/vllm-project/vllm/issues/30167) [Bug][ROCm]: `vision_embeddings` in transformers inaccurate without math SDP
- [#39694](https://github.com/vllm-project/vllm/issues/39694) [RFC]: PR de-dup/Similarity-Check CI workflow ?
- [#40244](https://github.com/vllm-project/vllm/issues/40244) [RFC]: Add API to restore free_block_queue allocation order for long-running RLHF / rollout sessions
- [#38967](https://github.com/vllm-project/vllm/issues/38967) [Bug] vLLM >= 0.18.0 NCCL segfault (cuMemCreate) with TP>1 on RTX 4090 (SM 89)
- [#38643](https://github.com/vllm-project/vllm/issues/38643) [Bug]: Qwen3.5 (Qwen3_5ForConditionalGeneration) FLA linear attention tensor format mismatch causes gibberish output
- [#40420](https://github.com/vllm-project/vllm/issues/40420) [Bug]: TurboQuant `_continuation_prefill` OOMs and kills engine at long-context prefill (~185K actual tokens)
- [#40094](https://github.com/vllm-project/vllm/issues/40094) [Bug]: Turbo Quant keep failing TRITON_ATTN 'kv_cache_dtype not supported'
- [#53887](https://github.com/vllm-project/vllm/issues/53887) [Bug]: MTP draft allocates a second full vocab embedding, OOMing a 27B INT4 target that the baseline fits
- [#72069](https://github.com/vllm-project/vllm/issues/72069) [RFC]: Reuse vision encoder outputs across language-only LoRA adapters
- [#54595](https://github.com/vllm-project/vllm/issues/54595) [Bug]: Qwen4Exp is gated off on XPU, but most of what the gate hides is not XPU-specific
- [#40604](https://github.com/vllm-project/vllm/issues/40604) [Bug]: DeepSeek-R1 hang on 8xB200 after NCCL Initialization
- [#39680](https://github.com/vllm-project/vllm/issues/39680) [Performance]: Qwen3.5 with mtp is slower than without
- [#39735](https://github.com/vllm-project/vllm/issues/39735) [Feature]: Expose Word-Level Timestamps in `/v1/realtime` API for Voxtral Realtime
- [#37308](https://github.com/vllm-project/vllm/issues/37308) [Bug]: Severe Head-of-Line Blocking (147x TTFT) under Prefix Caching with Asymmetric Batches
- [#40725](https://github.com/vllm-project/vllm/issues/40725) [Bug]: vLLM TP=4 corrupts non-English output on PCIe consumer GPUs
- [#40536](https://github.com/vllm-project/vllm/issues/40536) [Feature]: Support iterative in-place weight editing on TP workers (online RLHF / steering / abliteration)
- [#39066](https://github.com/vllm-project/vllm/issues/39066) [Bug]: Gemma 4 MoE (26B-A4B-it) crashes at startup — AssertionError: top_k is None in MoEMixin.recursive_replace
- [#38930](https://github.com/vllm-project/vllm/issues/38930) Entropy-adaptive per-head KV cache quantization: +8% quality over uniform at same compression
- [#38606](https://github.com/vllm-project/vllm/issues/38606) [Bug]: KV block corruption under rapid LoRA adapter alternation
- [#37159](https://github.com/vllm-project/vllm/issues/37159) [Bug]: vLLM crashed with V100 by running zai-org/GLM-OCR
- [#41437](https://github.com/vllm-project/vllm/issues/41437) [Bug]: macOS arm64 build broken — `cpu_attn_vec.hpp` calls `FP32Vec16(const BF16Vec32&, int)` constructor that doesn't exist on ARM (regression from #39445)
- [#38999](https://github.com/vllm-project/vllm/issues/38999) [Bug]: Gemma 4 MoE (26B-A4B) crashes with `--data-parallel-size > 1` — AssertionError in cuda_communicator all_gather
- [#54425](https://github.com/vllm-project/vllm/issues/54425) [Bug]: V2 sampler warmup misses explicit-seed native path when FlashInfer is enabled
- [#40290](https://github.com/vllm-project/vllm/issues/40290) [Bug]: Gemma 4 (31B/26B-A4B) vision outputs only <pad> under fp16 — vision_tower standardize overflows
- [#39595](https://github.com/vllm-project/vllm/issues/39595) [Bug]: Gemma 4 26B MoE NVFP4 fails under tensor-parallel-size 2 across all available MoE backends
- [#39000](https://github.com/vllm-project/vllm/issues/39000) [Bug]: Gemma 4 MoE (26B-A4B) — runtime MXFP4 quantization crashes during weight loading in fused MoE layer
- [#38923](https://github.com/vllm-project/vllm/issues/38923) [Feature]: Built-in request multiplexer to let `vllm serve` use all available GPUs without external proxies
- [#54740](https://github.com/vllm-project/vllm/issues/54740) [Bug]: [XPU] gdn_attention asserts on ragged ngram draft lengths (single stream, survives #53077)
- [#72907](https://github.com/vllm-project/vllm/issues/72907) [Bug][KV Offload]: Unscheduled plan keeps a re-landed key pinned when nothing is in flight
- [#71297](https://github.com/vllm-project/vllm/issues/71297) [Feature]: serve a LoRA adapter under several names, like the base model
- [#39981](https://github.com/vllm-project/vllm/issues/39981) [Bug]: Mismatch between batch queue size and max-num-seqs
- [#37982](https://github.com/vllm-project/vllm/issues/37982) [Bug]: chart-helm does not support configuring shared memory (`/dev/shm`)
- [#54122](https://github.com/vllm-project/vllm/issues/54122) [Bug]: Cold AOT compilation is charged as peak activation memory, shrinking KV cache until restart
- [#65456](https://github.com/vllm-project/vllm/issues/65456) [CI Failure][ROCm]: MI355 spec decode tests OOM with the extensible KV cache
- [#71080](https://github.com/vllm-project/vllm/issues/71080) [Feature]: 27 tests under tests/models/multimodal/ run in no CI job, and the tethering check cannot see it
- [#64249](https://github.com/vllm-project/vllm/issues/64249) [Feature]: Proactive pause/prepare path for FT recovery of externally-diagnosed rank failures
- [#72258](https://github.com/vllm-project/vllm/issues/72258) [Bug][KV Offload]: Direct FS offload (FSOffloadingSpec) keeps serving a missing file as a hit: failed loads are ignored and TP>=2 checks only the rank-0 file
- [#66255](https://github.com/vllm-project/vllm/issues/66255) [Bug]: MoE oracle picks LoRA-aware experts from the global lora_config, ignoring the per-layer target_modules filter
- [#61049](https://github.com/vllm-project/vllm/issues/61049) Stateless DP group formation (port-pool path): leader silently rebinds the pooled rendezvous port after EADDRINUSE while members retry the stale port for the full timeout
- [#69269](https://github.com/vllm-project/vllm/issues/69269) [Bug]: HF3FS connector can store another request's KV under a preempted request's block hashes
- [#72711](https://github.com/vllm-project/vllm/issues/72711) NCCL error: unhandled cuda error when serving Qwen4-35B-A3B-FP8 with TP=4 on A100 (vllm/vllm-openai:qwen4)

### SGLang (`sgl-project/sglang`)

**Stars:** 39,605 · **Open issues:** 8,209 · **Last push:** <1h ago

On December 9, 2026, there were no new releases for SGLang, but several significant pull requests were merged, including a major enhancement in #55134 that allows a streaming session to share its history on every turn. Performance improvements were made with #48893, which fuses prefix K and FP8 MLA prefill attention using ASM FMHA on gfx1250, and #55249, which overlaps attention-TP shared-expert collectives. Notable fixes include #56344, which derives per-token modalities from item offsets, and #54327, which prevents CUDA coredumps on non-CUDA platforms. Additionally, multiple new issues were reported, with #56527 highlighting a bug in unified-memory PD that falsely reports success when failing to write KV.

#### ✅ Merged PRs
- [#55134](https://github.com/sgl-project/sglang/pull/55134) [Feat] session: A streaming session can share its history on every turn
- [#48893](https://github.com/sgl-project/sglang/pull/48893) [Perf] [AMD] attention: fused prefix K and FP8 MLA prefill attention via ASM FMHA on gfx1250
- [#56344](https://github.com/sgl-project/sglang/pull/56344) [Fix] multimodal: Derive per-token modalities from item offsets instead of storing them
- [#56487](https://github.com/sgl-project/sglang/pull/56487) [Test] [Ascend] unit/npu: Add Ascend NPU unit tests
- [#55957](https://github.com/sgl-project/sglang/pull/55957) [Doc] [Intel] Cookbook: add BMG deployment recipes for diffusion models
- [#51952](https://github.com/sgl-project/sglang/pull/51952) [Perf] scheduler: Send a finished request's final output before its KV release
- [#54980](https://github.com/sgl-project/sglang/pull/54980) [Doc] [Intel] cookbook: add validated Xeon recipes for 10 autoregressive and VLA models
- [#52660](https://github.com/sgl-project/sglang/pull/52660) [Fix] hicache: Extend a refused Mamba host load-back from the device anchor's state, not a cleared slot
- [#55249](https://github.com/sgl-project/sglang/pull/55249) [Perf] kimi_k3: Overlap attention-TP shared-expert collectives on a side stream
- [#53084](https://github.com/sgl-project/sglang/pull/53084) [Fix] [Ascend] hicache: Prewarm DeepSeek-V4 AiCPU kernels before Mooncake L3 setup
- [#54327](https://github.com/sgl-project/sglang/pull/54327) [Fix] tokenizer_manager: Skip CUDA coredumps on non-CUDA platforms
- [#55095](https://github.com/sgl-project/sglang/pull/55095) [Fix] [NVIDIA] minimax_m3: Run MSA-v1 NVFP4 decode on SM107 (Rubin)
- [#56047](https://github.com/sgl-project/sglang/pull/56047) [Fix] moe: Drop the unreachable BF16-routing SiTU branch from the SM100 MXFP4 runner
- [#44563](https://github.com/sgl-project/sglang/pull/44563) [Feat] modelopt: Support packed GGML mixed-precision weights
- [#50758](https://github.com/sgl-project/sglang/pull/50758) [Fix] rust-server: Port #44047's bounds on n, output limits, logit_bias and top_logprobs
- [#54948](https://github.com/sgl-project/sglang/pull/54948) [Fix] qwen4_exp: Drop pending PLE prefetches when a forward aborts
- [#51313](https://github.com/sgl-project/sglang/pull/51313) [Fix] dsa: Read paged MQA logits schedule after griddepcontrol_wait
- [#56364](https://github.com/sgl-project/sglang/pull/56364) [Doc] cookbook: Restore the Qwen3.8-Flash-Next Mintlify preview
- [#56240](https://github.com/sgl-project/sglang/pull/56240) [Doc] cookbook: Use 32 resident experts and the decode CUDA graph in the Qwen4-35B-A3B 16 GB recipe
- [#56523](https://github.com/sgl-project/sglang/pull/56523) [CI] [NPU] test: Include the partition id in single-node test job names
- [#56491](https://github.com/sgl-project/sglang/pull/56491) [Perf] qsa: Use in-place paged sparse prefill for cached-prefix extend
- [#53170](https://github.com/sgl-project/sglang/pull/53170) [Refactor] clean up hooks
- [#56514](https://github.com/sgl-project/sglang/pull/56514) [Test] [NPU] deepseek_v4: temporarily disable prefill graph in A3 16P accuracy case
- [#56450](https://github.com/sgl-project/sglang/pull/56450) [Perf] dsa: Score the prefill lite top-k on this rank's ShardQ rows only
- [#56497](https://github.com/sgl-project/sglang/pull/56497) [Doc] [NPU] cookbook: add qwen4 cookbook for npu
- [#56350](https://github.com/sgl-project/sglang/pull/56350) [Doc] [NPU] Cookbook: Add Ascend recipes for Hy3 Preview and Qwen3 BF16
- [#56002](https://github.com/sgl-project/sglang/pull/56002) [Fix] simulator: Align KV cache layout and forward timing with native serving
- [#55525](https://github.com/sgl-project/sglang/pull/55525) [Fix] multimodal: Keep saved session media intact across appends and branches

#### 🐛 New Issues
- [#56527](https://github.com/sgl-project/sglang/issues/56527) [Bug] Unified-memory PD with a different decode attention TP reports success without writing KV 💬3
- [#56486](https://github.com/sgl-project/sglang/issues/56486) [Bug] Qwen4 greedy outputs diverge across identical sequential requests on H200 with fused hc_mix 💬2
- [#56358](https://github.com/sgl-project/sglang/issues/56358) [Bug] docs: Qwen3.8-Flash-Next cookbook page does not render under mint dev (ReferenceError: checkpoint is not defined) 💬2
- [#56409](https://github.com/sgl-project/sglang/issues/56409) [Perf] GLM-5.3-Flash: mhc_pre compiles during serving under prefill CP or PP (~15 s freezes on a fresh cache); GLM has no load-time mHC prewarm 💬2
- [#56396](https://github.com/sgl-project/sglang/issues/56396) [Bug] linker: prefetch mode evicts read-back KV before its request is scheduled 💬2
- [#56522](https://github.com/sgl-project/sglang/issues/56522) [Bug] Online `--quantization mxfp8` weight hot-reload fails with `Unsupported dtype torch.float8_e4m3fn` and rebinds `.data` pointers across updates 💬1
- [#56580](https://github.com/sgl-project/sglang/issues/56580) [Bug] Cross-session visual embedding corruption from premature EPD EmbeddingPool slot reuse under concurrent requests 💬1
- [#56528](https://github.com/sgl-project/sglang/issues/56528) [Bug] PD accepts a decode with a different --mamba-ssm-dtype of the same width 💬1
- [#56481](https://github.com/sgl-project/sglang/issues/56481) [Bug] NIXL EP low-latency on SM100: FlashInfer autotune's warmup decode batch exceeds num_max_dispatch_tokens_per_rank and crashes startup 💬1
- [#56470](https://github.com/sgl-project/sglang/issues/56470) [Bug] softcap.py: grid puts num_tokens on CUDA grid axis Y, crashing with CUDA invalid argument at >= 65536 tokens 💬1
- [#56468](https://github.com/sgl-project/sglang/issues/56468) [Bug] attn_residual.py: _score_kernel writes out of bounds past scores[T, 16] when nvb >= 16 💬1
- [#56403](https://github.com/sgl-project/sglang/issues/56403) [Bug] fused_rmsnorm, fused_dual_residual_rmsnorm, and gelu_and_mul_triton ignore input strides/contiguity (wrong results on strided/transposed views, OOB reads on expanded views) 💬1
- [#56363](https://github.com/sgl-project/sglang/issues/56363) [Bug] _fix_v5_tokenizer_components overwrites explicit normalizer kwargs (e.g. do_lower_case=True) 💬1
- [#56291](https://github.com/sgl-project/sglang/issues/56291) [Feature] Add opt-in online FP8 for selected BF16 projections in AutoRound GPTQ checkpoints 💬1
- [#56330](https://github.com/sgl-project/sglang/issues/56330) [Bug] qwen4: Qwen4ReasoningDetector ends reasoning at a spelled </think>; Qwen4 spells it with ordinary tokens, so token-id matching fixes it 💬1
- [#56596](https://github.com/sgl-project/sglang/issues/56596) [Feature] Support 128-tile intermediate padding for GPTQ / AutoRound Marlin MoE
- [#56595](https://github.com/sgl-project/sglang/issues/56595) [Bug] QwenSparseAttnBackend fails on pre-Hopper CUDA without flash_attn / ignores --attention-backend triton, and QSA prefill divides by zero on empty rows
- [#56586](https://github.com/sgl-project/sglang/issues/56586) [Bug] Mixtral: MixtralAttention ignores config.head_dim
- [#56582](https://github.com/sgl-project/sglang/issues/56582) [Bug] [NPU] Unquantized MoE: FRACTAL_NZ format corruption on in-place weight reload (RL weight updates)
- [#56579](https://github.com/sgl-project/sglang/issues/56579) [Bug] JSON-constrained output stops mid-string on <|im_end|> with finish_reason "stop" (Qwen3.5-4B, xgrammar): invalid JSON returned as complete
- [#56575](https://github.com/sgl-project/sglang/issues/56575) [Bug] HiCache storage keys omit the model revision, so a server loads KV pages computed by a different checkpoint of the same model
- [#56568](https://github.com/sgl-project/sglang/issues/56568) [Bug] [sgl_kernel] topk_sigmoid, moe_sum, sgl_per_token_quant_fp8, group-quant v1, *_and_mul: empty batch leaves a sticky launch error, and offset views fault later
- [#56394](https://github.com/sgl-project/sglang/issues/56394) [Bug] zero_experts_compute_triton / compute_identity_kernel silently drops tail columns when hidden_dim % 256 != 0
- [#56521](https://github.com/sgl-project/sglang/issues/56521) [Bug] `begin_weight_update` and `end_weight_update` omit the `--weight-cache-mode` guard, mutating shared CUDA IPC master weights in place
- [#56520](https://github.com/sgl-project/sglang/issues/56520) [Bug] `TorchNativeLoRABackend` + `LoRAMemoryPool` misalign QKV/GateUp slices in decode CUDA graphs when `r < max_lora_rank` and leak evicted adapter rank tails
- [#56505](https://github.com/sgl-project/sglang/issues/56505) [Bug] Deterministic inference: propagate batch-invariant tuning to Humming indexed MoE
- [#56488](https://github.com/sgl-project/sglang/issues/56488) [Bug] Elastic EP scale-up on SM100: the joiner's FlashInfer autotune warmup forward dispatches through NIXL before the cohort is wired and deadlocks
- [#56482](https://github.com/sgl-project/sglang/issues/56482) [Bug] Per-tensor FP8 MoE with NIXL low-latency EP on SM100: DeepGEMM masked grouped GEMM fails with CUDA error 719
- [#56469](https://github.com/sgl-project/sglang/issues/56469) [Bug] mxfp8_swizzled_triton.py: _mx_e8m0_from_amax clamps E8M0 exponent 255 to 247, turning +inf/NaN into finite values
- [#56421](https://github.com/sgl-project/sglang/issues/56421) [Bug] DeepseekVL2MlpProjector raises AttributeError when projector_type="identity"
- [#56406](https://github.com/sgl-project/sglang/issues/56406) [Bug] KDA prefill: the first eager extend with no checkpoint row compiles FlashInfer's CuTe-DSL kernel in-process, stalling every rank ~5.5 s on each new server
- [#56336](https://github.com/sgl-project/sglang/issues/56336) [Bug] Bounded LPM scans the entire waiting queue to collect at most 64 fallback requests
- [#56335](https://github.com/sgl-project/sglang/issues/56335) [Bug] Offline Engine streaming helpers remove valid repeated text from incremental output
- [#56323](https://github.com/sgl-project/sglang/issues/56323) [Bug] GLM tool parsers (glm/glm45/glm47/flint/ling3) stream calls to undefined tools that non-streaming drops
- [#56267](https://github.com/sgl-project/sglang/issues/56267) [RFC] [Ascend] Establish SGLang NPU development skills
- [#56266](https://github.com/sgl-project/sglang/issues/56266) [Bug] `--enable-deterministic-inference` with fa3: on sliding-window layers a request's result changes when another request of the prefill batch is longer than the window

#### 🔒 Closed Issues
- [#43061](https://github.com/sgl-project/sglang/issues/43061) [Bug] `--enable-deterministic-inference` + one request with `repetition_penalty` kills the scheduler on granite-4.0-h (torch.compile `InternalTorchDynamoError` in `apply_scaling_penalties`)
- [#43055](https://github.com/sgl-project/sglang/issues/43055) [Bug] `--enable-deterministic-inference` does not make gpt-oss-20b deterministic: `test_deterministic --test-mode prefix` returns several outputs for one prompt
- [#36796](https://github.com/sgl-project/sglang/issues/36796) [Performance] Qwen4Exp decode on DGX Spark (SM121): QSA/PLE/GDN kernel time dominates; requests for SM121 tuning (QSA gather, GDN KDA backends, torch.compile+CUDA graph)
- [#43162](https://github.com/sgl-project/sglang/issues/43162) [Bug] sglang.Engine crashes with `KeyError: torch.float32` when the documented `dtype="float32"` is used
- [#43146](https://github.com/sgl-project/sglang/issues/43146) [Bug] OpenAIServingChat.apply_reasoning_enabled Does Not Mirror the minimax-m3 Read-Side Rule
- [#43157](https://github.com/sgl-project/sglang/issues/43157) [Bug] get_hf_text_config` erases the text sub-config's `dtype` on the `thinker_config` path
- [#43145](https://github.com/sgl-project/sglang/issues/43145) [Bug] OpenAIServingChat._get_reasoning_from_request Ignores the Inkling "reasoning off" Signal
- [#43160](https://github.com/sgl-project/sglang/issues/43160) [Bug] sglang.Engine `chunked_prefill_size=-1` derives a negative `mem_fraction_static` and the engine fails to start
- [#56358](https://github.com/sgl-project/sglang/issues/56358) [Bug] docs: Qwen3.8-Flash-Next cookbook page does not render under mint dev (ReferenceError: checkpoint is not defined)
- [#42528](https://github.com/sgl-project/sglang/issues/42528) [Bug] `tree_speculative_sampling_target_only` rejects the only token with target mass when the coin equals the largest float32 below 1 and emits token id `vocab_size - 1`
- [#43294](https://github.com/sgl-project/sglang/issues/43294) [MegaMoE] W4A4 (mxf4xmxf4) target path for Kimi-K3: feature-completion patches + bs=1 perf/numerics findings
- [#36346](https://github.com/sgl-project/sglang/issues/36346) `--api-key`: allow reading the value from an environment variable (avoid exposing it in the process command line)
- [#43205](https://github.com/sgl-project/sglang/issues/43205) [Bug] Hard watchdog can hang in diagnostics before logging or sending SIGQUIT
- [#43158](https://github.com/sgl-project/sglang/issues/43158) [Bug] `get_rope_config` fabricates `rope_theta=10000` for transformers-v5 per-layer-type rope configs
- [#43155](https://github.com/sgl-project/sglang/issues/43155) [Bug] sglang.srt.parser.conversation LLAMA2 style derives role tags from message index parity instead of the message's own role
- [#43273](https://github.com/sgl-project/sglang/issues/43273) [Bug] Glm47MoeDetector streaming emits invalid JSON for array/object/boolean values that aren't strict JSON ("1, 2", "True", empty)
- [#43149](https://github.com/sgl-project/sglang/issues/43149) [Bug] PoolsideV1Detector silently retypes nullable/union string arguments
- [#43147](https://github.com/sgl-project/sglang/issues/43147) [Bug] parse_arguments turns comma-containing values into Python tuples
- [#43151](https://github.com/sgl-project/sglang/issues/43151) [Bug] Qwen3CoderDetector streaming parser fabricates tool calls from plain text, emitting `tool_index=-1
- [#43017](https://github.com/sgl-project/sglang/issues/43017) [Bug] dots and Muse Glimmer detectors rewrite string-typed argument values (null becomes None, JSON-looking strings coerced)
- [#43161](https://github.com/sgl-project/sglang/issues/43161) [Bug] sglang.Engine `schedule_policy="priority"` is an advertised choice that always kills the scheduler
- [#43142](https://github.com/sgl-project/sglang/issues/43142) [Bug] CUDA graphs stay enabled for `torch_native` attention when the platform fallback selects it
- [#55148](https://github.com/sgl-project/sglang/issues/55148) [Bug] mamba state cache: extra_buffer_lazy caps by 4 slots/request while admission spends 5, so requests queue with no warning
- [#43434](https://github.com/sgl-project/sglang/issues/43434) [Bug] Gemma4ForCausalLM loader ignores global_head_dim for full-attention layers — text-only Gemma‑4 A4B checkpoints fail to load (same weights load fine as Gemma4ForConditionalGeneration)
- [#43351](https://github.com/sgl-project/sglang/issues/43351) [Feature] Support quality choices for Ascend NPU Diffusion
- [#43258](https://github.com/sgl-project/sglang/issues/43258) [Performance] Cake NVFP4 warp-decode regresses TPOT on Qwen3-30B-A3B (GB200 TP1)
- [#43256](https://github.com/sgl-project/sglang/issues/43256) [Feature] Support Aleph-Alpha/Kolibri-1
- [#42272](https://github.com/sgl-project/sglang/issues/42272) [Bug] Anthropic /v1/messages: inline system messages are still merged into the top system block on system-first templates (Qwen), so the prefix cache misses every turn
- [#50646](https://github.com/sgl-project/sglang/issues/50646) [Bug] `--tokenizer-backend fastokens`: long chat prompts return HTTP 500 from parallel prompt encode

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 138,376 · **Open issues:** 2,959 · **Last push:** <1h ago

On December 9, 2026, llama.cpp saw the release of version b13097, which introduces experimental Vulkan backend support for PowerVR GPUs and various optimizations related to this architecture, such as forcing specific buffer sizes and skipping unimplemented operations. Additionally, version b13095 addressed a critical issue with the client-side cache of graph UIDs leading to errors during buffer operations. Among the notable merged features, the integration of Hugging Face sharing by default in every build stands out, alongside significant CUDA optimizations for hyper-connection fusions and the handling of the GDN convolution state. However, a significant issue arose with #34131, reporting that the Vulkan output on the RX 9070 XT GPU produced garbage output, although a workaround was noted.

#### 🚀 New Releases
- [b13097](https://github.com/ggml-org/llama.cpp/releases/tag/b13097) b13097
- [b13095](https://github.com/ggml-org/llama.cpp/releases/tag/b13095) b13095
- [b13093](https://github.com/ggml-org/llama.cpp/releases/tag/b13093) b13093
- [b13091](https://github.com/ggml-org/llama.cpp/releases/tag/b13091) b13091
- [b13090](https://github.com/ggml-org/llama.cpp/releases/tag/b13090) b13090
- [b13089](https://github.com/ggml-org/llama.cpp/releases/tag/b13089) b13089
- [b13088](https://github.com/ggml-org/llama.cpp/releases/tag/b13088) b13088
- [b13086](https://github.com/ggml-org/llama.cpp/releases/tag/b13086) b13086
- [b13085](https://github.com/ggml-org/llama.cpp/releases/tag/b13085) b13085
- [b13084](https://github.com/ggml-org/llama.cpp/releases/tag/b13084) b13084

#### ✅ Merged PRs
- [#34178](https://github.com/ggml-org/llama.cpp/pull/34178) ui: include Hugging Face sharing in every build by default
- [#34052](https://github.com/ggml-org/llama.cpp/pull/34052) cuda : fuse the hyper-connection pre/post weights
- [#33146](https://github.com/ggml-org/llama.cpp/pull/33146) ui: attach the images, audio, videos and PDFs picked with @ mentions
- [#33710](https://github.com/ggml-org/llama.cpp/pull/33710) vulkan : fuse qwen4exp's SIGMOID -> SCALE -> hc_post chain again
- [#33784](https://github.com/ggml-org/llama.cpp/pull/33784) vulkan: use the large tile for the i-quant and K-quant matmul on GCN
- [#33170](https://github.com/ggml-org/llama.cpp/pull/33170) vulkan: optimize expert selection in topk_moe
- [#34158](https://github.com/ggml-org/llama.cpp/pull/34158) openvino: CI fixes, NPU embeddings, GPU GDN and gemma-3 fixes
- [#34144](https://github.com/ggml-org/llama.cpp/pull/34144) hexagon: collection of updates and optimizations for Inkling 2 Mini
- [#32981](https://github.com/ggml-org/llama.cpp/pull/32981) sycl: optimize NVFP4 decode-only by decoding UE4M3 scale from its bits and vec_dot optimisation
- [#34120](https://github.com/ggml-org/llama.cpp/pull/34120) github: add hrx backend label
- [#34143](https://github.com/ggml-org/llama.cpp/pull/34143) docker: stage Llama MCP's sources for the UI build
- [#34076](https://github.com/ggml-org/llama.cpp/pull/34076) CUDA/HIP: support gdn prolog fusion on non-warp32 machines
- [#34008](https://github.com/ggml-org/llama.cpp/pull/34008) qwen2vl : load the RMS norm epsilon
- [#34091](https://github.com/ggml-org/llama.cpp/pull/34091) ui: make MCP a built-in extension, with its client in @ggml-org/llama-mcp
- [#34107](https://github.com/ggml-org/llama.cpp/pull/34107) ui: MCP and the browser's tools on any llama-server, --agent for its own tools
- [#34112](https://github.com/ggml-org/llama.cpp/pull/34112) ui: Llama Chat's own tools through the tools extension point
- [#33948](https://github.com/ggml-org/llama.cpp/pull/33948) server : normalize single Anthropic text blocks for prompt caching
- [#33853](https://github.com/ggml-org/llama.cpp/pull/33853) model : fix fused QKV support in qwen4exp
- [#34038](https://github.com/ggml-org/llama.cpp/pull/34038) llama: (iOS) allow using moe cache with direct io
- [#34095](https://github.com/ggml-org/llama.cpp/pull/34095) gguf-py : allow copying empty arrays
- [#32400](https://github.com/ggml-org/llama.cpp/pull/32400) vulkan: add initial support for PowerVR GPUs
- [#33704](https://github.com/ggml-org/llama.cpp/pull/33704) vulkan: dequantize once per row in mul_mat_vec; prefer dequant path over MMVQ on Mali
- [#34108](https://github.com/ggml-org/llama.cpp/pull/34108) metal : reject NORM fusion when an intermediate is reused
- [#34106](https://github.com/ggml-org/llama.cpp/pull/34106) common: return freed state blobs to the system on Apple platforms
- [#33234](https://github.com/ggml-org/llama.cpp/pull/33234) vulkan: handle misaligned tensors in rope and rope fusion
- [#32921](https://github.com/ggml-org/llama.cpp/pull/32921) CUDA: walk MMQ stream-k column tiles outermost
- [#34101](https://github.com/ggml-org/llama.cpp/pull/34101) server: thin out old context checkpoints by the min-step spacing
- [#33974](https://github.com/ggml-org/llama.cpp/pull/33974) argmax : fix returning -1 on all-neg-inf rows (metal, cuda, webgpu)
- [#34089](https://github.com/ggml-org/llama.cpp/pull/34089) CUDA: accept fully read sources in fusion overlap checks
- [#34077](https://github.com/ggml-org/llama.cpp/pull/34077) convert: add Mage-VL base model support
- [#34054](https://github.com/ggml-org/llama.cpp/pull/34054) rpc : forget cached graph uids on the client when a buffer is freed
- [#33750](https://github.com/ggml-org/llama.cpp/pull/33750) ui: ensure tool call results aren't lost when serializing conversation
- [#32730](https://github.com/ggml-org/llama.cpp/pull/32730) [sycl] XMX enablement 2/4 - Complete type support
- [#34021](https://github.com/ggml-org/llama.cpp/pull/34021) doc: add anujj to contributor list
- [#33901](https://github.com/ggml-org/llama.cpp/pull/33901) server : keep a stop request made while the model loads
- [#33541](https://github.com/ggml-org/llama.cpp/pull/33541) [Arm CPU] ggml-cpu : Round the chunk size up to an even number when MUL_MAT nrc=2
- [#33925](https://github.com/ggml-org/llama.cpp/pull/33925) CUDA: read the Inkling 2 loop-controller inputs in place
- [#33868](https://github.com/ggml-org/llama.cpp/pull/33868) CUDA: fuse the GDN conv state and prologue chains

#### 🐛 New Issues
- [#34131](https://github.com/ggml-org/llama.cpp/issues/34131) Eval bug: Vulkan on RX 9070 XT (gfx1201) outputs garbage with coopmat on AMD driver 32.0.32029.2010 (Adrenalin 26.11.2); GGML_VK_DISABLE_COOPMAT=1 fixes it 💬4
- [#34093](https://github.com/ggml-org/llama.cpp/issues/34093) Eval bug: unable to allocate ROCm0 buffer when trying to load Qwen4 35B A3B `bug-unconfirmed` 💬3
- [#34079](https://github.com/ggml-org/llama.cpp/issues/34079) Misc. bug: ggml-alloc: #34030 disables CUDA rms_norm_mul_rope and mmvq + GLU fusions `bug-unconfirmed` 💬2
- [#34132](https://github.com/ggml-org/llama.cpp/issues/34132) chat: autoparser grammar ignores parallel_tool_calls=false and lets text precede a required tool call 💬1
- [#34081](https://github.com/ggml-org/llama.cpp/issues/34081) Feature Request: one architecture-neutral loop mechanism for looped (recurrent-depth) models 💬1
- [#34078](https://github.com/ggml-org/llama.cpp/issues/34078) Misc. bug: Vulkan: batches of 9-20 rows are slower than a batch of 8 on RX 7900 XTX `bug-unconfirmed` 💬1
- [#34130](https://github.com/ggml-org/llama.cpp/issues/34130) Nemotron-3.5-Lightning-30B-A3B: output collapses to the same label on structured pairwise prompts at temp 0 💬1
- [#34083](https://github.com/ggml-org/llama.cpp/issues/34083) Misc. bug: json-schema-to-grammar: a `pattern` quantifier after a non-ASCII or escaped character applies to the wrong span 💬1
- [#34085](https://github.com/ggml-org/llama.cpp/issues/34085) Misc. bug: json-schema-to-grammar: integer `minimum` without `maximum` gives a wrong grammar for bounds like 100, 115 or 1010 💬1
- [#34117](https://github.com/ggml-org/llama.cpp/issues/34117) Qwen4's embedded MTP drafter is silently discarded on builds before b13077 — no indication a ~56% decode gain is in the file 💬1
- [#34109](https://github.com/ggml-org/llama.cpp/issues/34109) Feature Request: adaptive draft length for DFlash-family speculative decoding 💬1
- [#34086](https://github.com/ggml-org/llama.cpp/issues/34086) Eval bug: llama-server crashes, trying to load Qwen4 with vulkan `bug-unconfirmed` 💬1
- [#34179](https://github.com/ggml-org/llama.cpp/issues/34179) Verify the GGUF used by each named embedding worker in llama-server
- [#34172](https://github.com/ggml-org/llama.cpp/issues/34172) server : release and restore the MoE expert cache at runtime
- [#34167](https://github.com/ggml-org/llama.cpp/issues/34167) Compile bug: HIP gfx1100 fails on fattn-mma-f16 ncols2_1 instances since #32930 (ROCm 7.2)
- [#34157](https://github.com/ggml-org/llama.cpp/issues/34157) Eval bug: CUDA illegal memory access with -fa on across models on Windows (Gemma 4, Qwen3.5/Qwen3-VL, mmproj)
- [#34161](https://github.com/ggml-org/llama.cpp/issues/34161) Misc. bug: [SYCL] test-backend-ops aborts on ADD with src0=f16, src1=f32, dst=f32 (binbcast.cpp: unsupported types) `bug-unconfirmed`
- [#34160](https://github.com/ggml-org/llama.cpp/issues/34160) Misc. bug: router make_room can unload a model that was just loaded for a waiting request
- [#34152](https://github.com/ggml-org/llama.cpp/issues/34152) Vulkan: faster flash attention prefill on Intel Xe-LPG iGPUs without coopmat (2.6x), and barriers dominate decode
- [#34142](https://github.com/ggml-org/llama.cpp/issues/34142) Eval bug: Vulkan integer dot product halves IQ4_XS MUL_MAT_ID output on gfx906 (Vega 20) — silent, Q5_K unaffected
- [#34126](https://github.com/ggml-org/llama.cpp/issues/34126) Feature Request: upstream a 2.4-3.3x faster Qwen4-35B-A3B + dflash2 decode on an RTX 5090
- [#34071](https://github.com/ggml-org/llama.cpp/issues/34071) Misc. bug: gguf-new-metadata fails with "Empty array" on files saved by llama_model_save_to_file (llama-finetune)
- [#34099](https://github.com/ggml-org/llama.cpp/issues/34099) Misc. bug: Can't type normally after selecting tools `bug-unconfirmed`
- [#34073](https://github.com/ggml-org/llama.cpp/issues/34073) Misc. bug: prebuilt Linux CUDA archives need glibc 2.38, and the release notes do not say so

#### 🔒 Closed Issues
- [#33970](https://github.com/ggml-org/llama.cpp/issues/33970) Misc. bug: default --cache-ram evicts mmap'd --n-cpu-moe experts on RAM-tight machines, requests slow from seconds to minutes
- [#30892](https://github.com/ggml-org/llama.cpp/issues/30892) Eval bug: SYCL F16: NaN output on dense Qwen3.8-27B Q4_K_M since #29107 (IQ3 code reorder); fused GEMM off fixes it (Arc Pro B70)
- [#30073](https://github.com/ggml-org/llama.cpp/issues/30073) Eval bug: decision models fail on large input size
- [#30436](https://github.com/ggml-org/llama.cpp/issues/30436) CUDA illegal memory access with flash attention on Windows releases (Gemma 4 12B QAT Q4_0 + mmproj, RTX 4080 Super), -fa off works
- [#34131](https://github.com/ggml-org/llama.cpp/issues/34131) Eval bug: Vulkan on RX 9070 XT (gfx1201) outputs garbage with coopmat on AMD driver 32.0.32029.2010 (Adrenalin 26.11.2); GGML_VK_DISABLE_COOPMAT=1 fixes it
- [#30950](https://github.com/ggml-org/llama.cpp/issues/30950) Eval bug: CUDA Q4_1/Q5_1 mat-vec kernels overflow fp16 when multiplying the block offset by the Q8_1 block sum (gpt-oss emits "G", NaN logits)
- [#33792](https://github.com/ggml-org/llama.cpp/issues/33792) Eval bug: Gemma-4-26B-A4B SYCL backend low TPS
- [#29216](https://github.com/ggml-org/llama.cpp/issues/29216) Qwen3-Embedding-8B-Q8_0 on Metal returns all-null embeddings for any `import { X } from "` input and poisons the slot afterwards
- [#30692](https://github.com/ggml-org/llama.cpp/issues/30692) Eval bug: vulkan int dot bug
- [#31000](https://github.com/ggml-org/llama.cpp/issues/31000) Eval bug: Flint NVFP4: tool-call XML remains in reasoning, turn ends with stop (llama.cpp b11823 / OpenCode 2.1.2)
- [#31091](https://github.com/ggml-org/llama.cpp/issues/31091) Metal: bf16 MUL_MAT returns wrong results on pre-M5 integrated GPUs (Intel Iris, Common3 family) even with -ngl 0
- [#34079](https://github.com/ggml-org/llama.cpp/issues/34079) Misc. bug: ggml-alloc: #34030 disables CUDA rms_norm_mul_rope and mmvq + GLU fusions
- [#32637](https://github.com/ggml-org/llama.cpp/issues/32637) Eval bug: Metal backend sampling returns token ID −1 for a 512-token vocabulary
- [#33969](https://github.com/ggml-org/llama.cpp/issues/33969) Eval bug: Qwen4-35B-A3B image reading regressed after 8f50b1db9 (dense table OCR 53–56/60 → 12–28/60, invented cells), still present in b13043
- [#33711](https://github.com/ggml-org/llama.cpp/issues/33711) Eval bug: Vulkan HC_POST_GATE fusion no longer applies to qwen4exp since #31028
- [#31127](https://github.com/ggml-org/llama.cpp/issues/31127) [OOM] llama-server (2xV100 tensor-parallel, GGML_CUDA_NCCL) accumulates ~93GB shmem-rss; kernel OOM-kill under numactl membind
- [#31158](https://github.com/ggml-org/llama.cpp/issues/31158) Misc. bug: llama_get_logits_ith() reorders outputs in place, so concurrent reads race (recurrent/hybrid models)
- [#32139](https://github.com/ggml-org/llama.cpp/issues/32139) Eval bug: CUDA MoE MUL_MAT_ID crash on large ubatch
- [#33934](https://github.com/ggml-org/llama.cpp/issues/33934) server: /v1/messages renders a lone text block differently from the same text as a string, so the prompt cache misses
- [#33397](https://github.com/ggml-org/llama.cpp/issues/33397) Misc. bug: failed prompt-cache allocation drops the cached prefix, evicts most of the cache and disables it until restart
- [#34067](https://github.com/ggml-org/llama.cpp/issues/34067) [SYCL] Qwen4-35B-A3B (qwen4exp MoE) hangs in ggml_sycl_mul_mat on MoE router logits — ngl=2 works, ngl>=3 hangs (Arc Pro B70)
- [#33947](https://github.com/ggml-org/llama.cpp/issues/33947) Eval bug: Qwen2-VL / Qwen2.5-VL: RMS norm epsilon never loaded (eps = 0) → NaN / garbage on untrained tokens (e.g. U+037E)
- [#34048](https://github.com/ggml-org/llama.cpp/issues/34048) Misc. bug: Intel ARC Remaining in high power state from lingering processes after model unload.
- [#34071](https://github.com/ggml-org/llama.cpp/issues/34071) Misc. bug: gguf-new-metadata fails with "Empty array" on files saved by llama_model_save_to_file (llama-finetune)
- [#33442](https://github.com/ggml-org/llama.cpp/issues/33442) Misc. bug: llama-server can deadlock in its SIGTERM/SIGINT handler while a request is being processed

### Ollama (`ollama/ollama`)

**Stars:** 189,677 · **Open issues:** 5,036 · **Last push:** <1h ago

On December 9, 2026, there were no new releases for Ollama, but several important updates were merged, including version bumps for MLX and llama.cpp, specifically to version b13085. Significant enhancements included improvements in the mlxrunner to honor stop sequences and a critical fix in the server's panic recovery mechanism for goroutines during pull and push handlers. Notably, the new issue #20266 emerged, highlighting a bug with the ministral-3:3b tool parser that returns an HTTP 500 error due to invalid characters in tab-indented code, underscoring ongoing challenges with code parsing in the ecosystem.

#### ✅ Merged PRs
- [#20051](https://github.com/ollama/ollama/pull/20051) mlxrunner: honor stop sequences
- [#19667](https://github.com/ollama/ollama/pull/19667) mlx: add DeepSeek V4.1 Flash and host-backed table lifecycle
- [#20285](https://github.com/ollama/ollama/pull/20285) server: recover panics in pull and push handler goroutines
- [#20283](https://github.com/ollama/ollama/pull/20283) MLX, MLX-C: version bump
- [#20284](https://github.com/ollama/ollama/pull/20284) llama.cpp: version bump b13085
- [#19849](https://github.com/ollama/ollama/pull/19849) server: guard bounds in registry challenge getValue

#### 🐛 New Issues
- [#20266](https://github.com/ollama/ollama/issues/20266) ministral-3:3b tool parser returns HTTP 500 ("invalid character '\t' in string literal") on tab-indented code edits 💬2
- [#20292](https://github.com/ollama/ollama/issues/20292) Windows + ROCm (gfx1151): GPU hang / TDR and BSOD with speculative decoding (draft/MTP) and num_ctx >= 128k; runner dies with 0xc0000409 💬1
- [#20272](https://github.com/ollama/ollama/issues/20272) Ollama.com Models page - Newest/Popular/etc filtering mismatch(es)? `bug` 💬1
- [#20299](https://github.com/ollama/ollama/issues/20299) Chat history truncation renders and tokenizes the whole prompt once per dropped message (1-4 s per turn on long chats)
- [#20300](https://github.com/ollama/ollama/issues/20300) /api/tags re-reads and re-parses every model from disk on every call
- [#20298](https://github.com/ollama/ollama/issues/20298) /api/generate re-tokenizes prompt + full response on every request to fill the deprecated context field
- [#20295](https://github.com/ollama/ollama/issues/20295) Qwen 4 : 512.0 MiB overhead on 36 gb Mac `feature request`
- [#20288](https://github.com/ollama/ollama/issues/20288) Successive Ollama Launch Hermes runs hang trying to restart gateway which stays in foreground `bug`
- [#20267](https://github.com/ollama/ollama/issues/20267) gpt-oss fails to load since 0.40.19: unknown model architecture: 'gptoss' (handle_gptoss shim missing)

#### 🔒 Closed Issues
- [#20272](https://github.com/ollama/ollama/issues/20272) Ollama.com Models page - Newest/Popular/etc filtering mismatch(es)?
- [#20299](https://github.com/ollama/ollama/issues/20299) Chat history truncation renders and tokenizes the whole prompt once per dropped message (1-4 s per turn on long chats)
- [#17034](https://github.com/ollama/ollama/issues/17034) server: malformed registry WWW-Authenticate header panics getValue (slice OOB / DoS)
- [#20267](https://github.com/ollama/ollama/issues/20267) gpt-oss fails to load since 0.40.19: unknown model architecture: 'gptoss' (handle_gptoss shim missing)

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,790 · **Open issues:** 6,194 · **Last push:** <1h ago

Today, LiteLLM released version 1.113.0, addressing a substantial 682 pull requests with 78 additions, 230 fixes, and notable improvements across the board, including updates to billing for token-priced rerank calls and enhancements to the UI to prevent overlapping version badges. The LTS version 1.108.28 was also updated, ensuring it remains in line with the latest long-term support policies. Among the most significant merged features were enhancements to the management of Lens collections and REST routes tied to the caller's auth profile. However, a notable newly emerged issue was reported about Docker image builds, which are currently compiling OpenSSL 3.5.9 instead of the recently released 3.5.10 security patch.

#### 🚀 New Releases
- [v1.113.0](https://github.com/BerriAI/litellm/releases/tag/v1.113.0) v1.113.0
- [v1.108.28](https://github.com/BerriAI/litellm/releases/tag/v1.108.28) 1.108.28 (LTS)

#### ✅ Merged PRs
- [#55568](https://github.com/BerriAI/litellm/pull/55568) feat(mcp): check forwarded caller tokens against per-server audiences and scopes
- [#57095](https://github.com/BerriAI/litellm/pull/57095) refactor(db-resolve): replace the Params struct with a Query of pairs and a Key enum
- [#57409](https://github.com/BerriAI/litellm/pull/57409) refactor(db): rename litellm_db::Endpoint to ConnectOptions
- [#57400](https://github.com/BerriAI/litellm/pull/57400) test(auth): initialize the SMTP mock before budget alerts run
- [#57404](https://github.com/BerriAI/litellm/pull/57404) test(spend): use date pagination in customer spend checks
- [#56992](https://github.com/BerriAI/litellm/pull/56992) fix(fireworks_ai): bill token-priced rerank calls for the tokens Fireworks reports
- [#57388](https://github.com/BerriAI/litellm/pull/57388) fix(proxy): load DB guardrails and policies when store_model_in_db is off
- [#57098](https://github.com/BerriAI/litellm/pull/57098) fix(fips): compute prompt cache alert fingerprints with HMAC-SHA256 in fips_mode
- [#57239](https://github.com/BerriAI/litellm/pull/57239) fix(anthropic): bill advisor iterations at the advisor model's rates
- [#56472](https://github.com/BerriAI/litellm/pull/56472) fix(proxy): reject an over-encoded path before the Azure batch input file ownership check
- [#57384](https://github.com/BerriAI/litellm/pull/57384) test(perf): raise the idle worker RSS budget for two new Prisma models
- [#57344](https://github.com/BerriAI/litellm/pull/57344) fix(ui): keep long sidebar version badges from overlapping the logo
- [#57393](https://github.com/BerriAI/litellm/pull/57393) fix(lens): honor capture off and collection rules on failure spans and moderation calls
- [#57382](https://github.com/BerriAI/litellm/pull/57382) fix(proxy): preserve HTTP status for ordered failover errors
- [#57099](https://github.com/BerriAI/litellm/pull/57099) fix(fips): mark the Kubernetes session affinity hash as not used for security
- [#57385](https://github.com/BerriAI/litellm/pull/57385) feat(lens): open Lens from the sidebar and move its settings under Settings
- [#56836](https://github.com/BerriAI/litellm/pull/56836) fix(cost-map): update Bedrock, Fal, Friendli, DeepSeek, and Perplexity rows
- [#56923](https://github.com/BerriAI/litellm/pull/56923) fix(vertex_ai): record cost on retrieve of a raw Vertex batch id
- [#57380](https://github.com/BerriAI/litellm/pull/57380) docs(prs): explain Bugbot Low Risk Stampbot approval
- [#56950](https://github.com/BerriAI/litellm/pull/56950) feat(cost-map): add Runway HappyWan and HappyWan Prime video rows
- [#57339](https://github.com/BerriAI/litellm/pull/57339) feat(lens): manage Lens collection from one gateway setting
- [#54836](https://github.com/BerriAI/litellm/pull/54836) feat(mcp): serve REST routes and the connect challenge with the caller's granted auth profile
- [#54835](https://github.com/BerriAI/litellm/pull/54835) feat(mcp): list and read catalogs with the credential of the caller's granted auth profile
- [#57224](https://github.com/BerriAI/litellm/pull/57224) fix(runwayml): poll text-to-speech tasks on the configured api_base
- [#56894](https://github.com/BerriAI/litellm/pull/56894) fix(hyperbolic): default to the live inference host instead of the decommissioned one
- [#57351](https://github.com/BerriAI/litellm/pull/57351) test(integration): wait for every worker to write a pin before the post-outage burst in the pin chaos test
- [#57251](https://github.com/BerriAI/litellm/pull/57251) feat(volcengine): add Hitem3D 2.0 to the 3D generations API
- [#57249](https://github.com/BerriAI/litellm/pull/57249) feat(3d): add Hyper3D Gen2 on volcengine and byteplus to the 3D generations API
- [#57246](https://github.com/BerriAI/litellm/pull/57246) fix(3d): refuse unpriced jobs, count deployment RPM, encrypt job IDs, and cap downloads
- [#56495](https://github.com/BerriAI/litellm/pull/56495) fix(videos): bill a retry or fallback at the serving deployment's price after a custom-priced deployment fails
- [#57277](https://github.com/BerriAI/litellm/pull/57277) fix(router): keep the first order level's error when ordered failover is exhausted
- [#57308](https://github.com/BerriAI/litellm/pull/57308) feat(router): add tpm_counts_cached_tokens to leave cache reads out of a deployment's TPM
- [#54834](https://github.com/BerriAI/litellm/pull/54834) feat(mcp): call tools with the credential of the caller's granted auth profile
- [#56246](https://github.com/BerriAI/litellm/pull/56246) feat(gateway): serve /v1/messages deployments that name a base_model
- [#56887](https://github.com/BerriAI/litellm/pull/56887) fix(caching): include image settings in cache keys and logged model parameters
- [#57357](https://github.com/BerriAI/litellm/pull/57357) fix(router): mirror silent_model traffic on the generic call path (Responses API, Anthropic Messages)
- [#57227](https://github.com/BerriAI/litellm/pull/57227) fix(logging): drop logprobs from the logged response when message logging is off
- [#57312](https://github.com/BerriAI/litellm/pull/57312) fix(proxy): count tool definitions in the failure spend estimate
- [#57148](https://github.com/BerriAI/litellm/pull/57148) feat(mcp): plumb opt-in team header on passthrough servers
- [#57212](https://github.com/BerriAI/litellm/pull/57212) fix(a2a): mark streamed agent calls as streaming and send traceparent to the agent
- [#57352](https://github.com/BerriAI/litellm/pull/57352) chore(prs): move Validation Suite approvals to Stampbot
- [#56957](https://github.com/BerriAI/litellm/pull/56957) fix(proxy): write a spend row when the client leaves before the first stream chunk
- [#56880](https://github.com/BerriAI/litellm/pull/56880) perf(mcp): cut tools/list overhead from guardrail scan, per-server permission reads, per-tool prefix maps, and awaited spend logging
- [#57295](https://github.com/BerriAI/litellm/pull/57295) fix(proxy): keep batch bodies redacted when a team ID is reused
- [#57333](https://github.com/BerriAI/litellm/pull/57333) feat(ui): embedded Lens follows the view's docs link and keeps view and prompt state in the URL
- [#57336](https://github.com/BerriAI/litellm/pull/57336) docs(cost): add a README and AGENTS.md to the cost folder
- [#57331](https://github.com/BerriAI/litellm/pull/57331) test(integration): stop expecting langfuse.trace.tags on the langfuse_otel B3 span
- [#57228](https://github.com/BerriAI/litellm/pull/57228) fix(runwayml): poll image tasks on the configured api_base
- [#57280](https://github.com/BerriAI/litellm/pull/57280) fix(mcp): treat 403 invalid_grant refresh rejection as dead grant
- [#57248](https://github.com/BerriAI/litellm/pull/57248) fix(cost-map): refresh Model Studio and TokenHub prices, add Beijing and Guangzhou rows
- [#57315](https://github.com/BerriAI/litellm/pull/57315) fix(auth): allow custom scopes alongside route scopes in ID-JAG assertions (backport #57292 to rc/1.114.0)
- [#57316](https://github.com/BerriAI/litellm/pull/57316) fix(auth): enforce human RBAC role for delegated managed agents (backport #57293 to stable/1.113.x)
- [#57314](https://github.com/BerriAI/litellm/pull/57314) fix(auth): enforce human RBAC role for delegated managed agents (backport #57293 to rc/1.114.0)
- [#52982](https://github.com/BerriAI/litellm/pull/52982) fix(logging): honor key-level litellm_disabled_callbacks again
- [#55879](https://github.com/BerriAI/litellm/pull/55879) fix(proxy): paginate aggregated daily activity by date
- [#57015](https://github.com/BerriAI/litellm/pull/57015) refactor(cost): price token calls through a token route and leave completion_cost as the dispatcher
- [#57326](https://github.com/BerriAI/litellm/pull/57326) feat(cookbook): sales/CS chat example on AI SDK useChat and litellm.chat FastAPI router
- [#57317](https://github.com/BerriAI/litellm/pull/57317) ci: require a code owner review for schema and migration changes
- [#56960](https://github.com/BerriAI/litellm/pull/56960) refactor(cost): price realtime calls through a realtime cost route
- [#57237](https://github.com/BerriAI/litellm/pull/57237) feat(cost-map): add meta/muse-ember-1.1
- [#48631](https://github.com/BerriAI/litellm/pull/48631) fix(ui): use LITELLM_UI_API_DOC_BASE_URL for MCP Connect tab snippets
- [#56952](https://github.com/BerriAI/litellm/pull/56952) refactor(cost): price video calls through a video cost route
- [#56997](https://github.com/BerriAI/litellm/pull/56997) feat(helm): add map-form extraEnvMap and keep proxy_config floats typed
- [#57006](https://github.com/BerriAI/litellm/pull/57006) perf(docker): set runtime file ownership with COPY --chown
- [#56947](https://github.com/BerriAI/litellm/pull/56947) refactor(cost): price image responses through an image cost route
- [#57293](https://github.com/BerriAI/litellm/pull/57293) fix(auth): enforce human RBAC role for delegated managed agents
- [#57292](https://github.com/BerriAI/litellm/pull/57292) fix(auth): allow custom scopes alongside route scopes in ID-JAG assertions
- [#57273](https://github.com/BerriAI/litellm/pull/57273) fix(proxy): list a team's own models in the Auto Router tier dropdown
- [#56938](https://github.com/BerriAI/litellm/pull/56938) refactor(cost): read the transcription duration through a transcription cost route
- [#57260](https://github.com/BerriAI/litellm/pull/57260) fix(harness): stop OpenCode replacing every image with an error note
- [#57278](https://github.com/BerriAI/litellm/pull/57278) fix(proxy): restore team logging for OAuth2 batch line items
- [#57189](https://github.com/BerriAI/litellm/pull/57189) feat(cost-map): add Vertex Gemini Nano Banana 3 and Robotics ER 2 Streaming preview
- [#56926](https://github.com/BerriAI/litellm/pull/56926) refactor(cost): count speech characters through a speech cost route
- [#57253](https://github.com/BerriAI/litellm/pull/57253) fix(proxy): clarify blocked URL allowlist guidance
- [#56917](https://github.com/BerriAI/litellm/pull/56917) refactor(cost): read rerank billed units through a rerank cost route
- [#57105](https://github.com/BerriAI/litellm/pull/57105) test(router): audit #56183
- [#57103](https://github.com/BerriAI/litellm/pull/57103) test(httpx): audit #56173
- [#57088](https://github.com/BerriAI/litellm/pull/57088) fix(proxy): lock customer hierarchy before apps in spend accounting to stop delete deadlocks
- [#57258](https://github.com/BerriAI/litellm/pull/57258) test(vertex-ai): hold the cache leader until the waiter resolves
- [#57257](https://github.com/BerriAI/litellm/pull/57257) test(s3): check deferred upload retries without timing the flush
- [#56819](https://github.com/BerriAI/litellm/pull/56819) fix(anthropic): return readable Responses reasoning as a thinking block on /v1/messages
- [#56405](https://github.com/BerriAI/litellm/pull/56405) refactor(cost): price search calls through their own cost route
- [#56447](https://github.com/BerriAI/litellm/pull/56447) fix(proxy): list only shared teams when a team admin looks up a user
- [#56445](https://github.com/BerriAI/litellm/pull/56445) fix(proxy): compare invitation expiry by timestamp
- [#57259](https://github.com/BerriAI/litellm/pull/57259) fix(proxy): stop adding the litellm:ai-tool tag to request tags (backport #56929 to rc/1.114.0)
- [#57195](https://github.com/BerriAI/litellm/pull/57195) fix(router): stop retry policies from re-sending Gemini image answers without an image

#### 🐛 New Issues
- [#57133](https://github.com/BerriAI/litellm/issues/57133) [Bug]: Streamed error bodies reach exception mapping as bytes, so a Gemini 503 wrapping a 429 is reported as 503 `llm translation` 💬2
- [#57184](https://github.com/BerriAI/litellm/issues/57184) [Bug]: Claude Code auto mode on github_copilot/ Claude models: proxy forwards safeguards, Copilot rejects it `bug` `llm translation` `claude code` 💬2
- [#57415](https://github.com/BerriAI/litellm/issues/57415) [Bug]: Docker image builds OpenSSL 3.5.9 from source; 3.5.10, a security patch release, is out 💬1
- [#57390](https://github.com/BerriAI/litellm/issues/57390) [Bug]: watsonx chat rejects the documented max_completion_tokens and logit_bias `llm translation` 💬1
- [#57386](https://github.com/BerriAI/litellm/issues/57386) [Bug]: AI21 chat rejects the documented top_p parameter `llm translation` 💬1
- [#57192](https://github.com/BerriAI/litellm/issues/57192) [Bug]: os.environ/ references in a database agent's api_key and static_headers reach the agent unresolved 💬1
- [#57193](https://github.com/BerriAI/litellm/issues/57193) [Bug]: a2a/<agent> chat completion streams time out at 600 s instead of DEFAULT_A2A_AGENT_TIMEOUT 💬1
- [#57162](https://github.com/BerriAI/litellm/issues/57162) [Bug]: Black Forest Labs image generation drops the documented image_prompt field 💬1
- [#57166](https://github.com/BerriAI/litellm/issues/57166) [Bug]: AWS Polly speech returns Ogg Vorbis for response_format opus `llm translation` 💬1
- [#57433](https://github.com/BerriAI/litellm/issues/57433) [Bug]: `model_group` is empty (`""`) in failure logs on `ProxyRateLimitError` for multi-deployment models `llm translation`
- [#57426](https://github.com/BerriAI/litellm/issues/57426) [Bug]: Internal retrieve round in streamed /v1/messages merges two responses' thinking into one message; next turn returns 400 `llm translation` `claude code`
- [#57289](https://github.com/BerriAI/litellm/issues/57289) [Bug]: sync Router.completion ignores total_timeout and keeps retrying after it passes `llm translation`
- [#57377](https://github.com/BerriAI/litellm/issues/57377) [Bug]: Health check on a Runway video model runs a billed generation ($1.40 for happywan_prime) `bug`
- [#57363](https://github.com/BerriAI/litellm/issues/57363) [Bug]: Reloading the model cost map repeatedly rebuilds the name index and blocks the event loop `llm translation`
- [#57343](https://github.com/BerriAI/litellm/issues/57343) [Bug]: litellm_overhead_latency_metric should exclude the guardrails `bug` `llm translation`
- [#57309](https://github.com/BerriAI/litellm/issues/57309) [Bug]: close() on a sync Router stream that was never read leaves the provider connection open `llm translation`
- [#57288](https://github.com/BerriAI/litellm/issues/57288) [Bug]: Router core (1.110+): a custom routing strategy no longer receives `_retry_skipped_deployment_ids`, so a retry goes back to the deployment that refused `llm translation`
- [#57282](https://github.com/BerriAI/litellm/issues/57282) [Bug]: Chat to Responses bridge sends an unsigned thinking part in assistant content as stringified output_text `llm translation`
- [#57268](https://github.com/BerriAI/litellm/issues/57268) [Feature]: PostHogLogger — skip unauthenticated 401 failures, emit $ai_cost_passthrough for zero-cost self-hosted models, and expose model_group / key alias
- [#57230](https://github.com/BerriAI/litellm/issues/57230) [Bug]: `PgBouncerProcess._restart_after_delay()` and `start()` leak the spawned pgbouncer child and kill supervision when `_wait_ready()` raises `bug`
- [#57194](https://github.com/BerriAI/litellm/issues/57194) [Bug]: A2A OTel spans mark a failed task OK, log message/stream as not streaming, and send no traceparent to the agent
- [#57186](https://github.com/BerriAI/litellm/issues/57186) [Feature]: Use GitHub Copilot's own web search for clients' built-in search tools `enhancement` `llm translation` `claude code`
- [#57129](https://github.com/BerriAI/litellm/issues/57129) [Bug]: POST /v1/batches returns 404 "File not found" for a just-uploaded managed file when read-replica routing is enabled `llm translation`
- [#57123](https://github.com/BerriAI/litellm/issues/57123) [Feature]: Add AWS SES as a native email provider for invites and alerts `enhancement` `llm translation`

#### 🔒 Closed Issues
- [#31888](https://github.com/BerriAI/litellm/issues/31888) [Bug]: Proxy A/B Testing - Traffic Mirroring Not Working
- [#39180](https://github.com/BerriAI/litellm/issues/39180) [Bug]: ValkeySemanticCache crashes at import with redis-py >= 5 — stale camelCase import of redis.commands.search.indexDefinition
- [#55486](https://github.com/BerriAI/litellm/issues/55486) [Bug]: DB guardrails silently inactive after proxy restart when store_model_in_db is not set
- [#57059](https://github.com/BerriAI/litellm/issues/57059) [Bug]: Anthropic advisor_message iterations are counted as executor tokens and priced at the executor's rates
- [#56698](https://github.com/BerriAI/litellm/issues/56698) [Bug]: Hyperbolic calls fail with 404 "endpoint has been decommissioned" because the default api_base is api.hyperbolic.xyz
- [#56856](https://github.com/BerriAI/litellm/issues/56856) [Bug]: Image settings (quality, size, Gemini imageConfig) are dropped from model_parameters and ignored by the response cache key
- [#34890](https://github.com/BerriAI/litellm/issues/34890) [Bug]: silent_model causes primary requests to fail on Responses and Messages APIs
- [#56728](https://github.com/BerriAI/litellm/issues/56728) [Bug]: RunwayML image generation polls tasks on api.dev.runwayml.com even when api_base is set
- [#56731](https://github.com/BerriAI/litellm/issues/56731) [Bug]: RunwayML text-to-speech polls tasks on api.dev.runwayml.com even when api_base is set
- [#56851](https://github.com/BerriAI/litellm/issues/56851) [Bug]: client disconnect before the first streamed chunk writes no spend log
- [#39258](https://github.com/BerriAI/litellm/issues/39258) Error during LLM inference
- [#39269](https://github.com/BerriAI/litellm/issues/39269) [Bug]: Bedrock Anthropic streaming fails in Claude Code with incomplete stream or internalServerException
- [#39283](https://github.com/BerriAI/litellm/issues/39283) IMP: Security Vulnerability submitted but no response
- [#39312](https://github.com/BerriAI/litellm/issues/39312) [Feature]: Hello, may I ask if it is possible to add a context processing mechanism?
- [#39315](https://github.com/BerriAI/litellm/issues/39315) Email on key creation shows hashed token_id instead of plaintext key
- [#56711](https://github.com/BerriAI/litellm/issues/56711) [Bug]: Infinity embeddings ignore dimensions because LiteLLM sends it as output_dimension
- [#56707](https://github.com/BerriAI/litellm/issues/56707) [Bug]: Voyage embeddings fail with 400 when encoding_format is "float"

### Unsloth (`unslothai/unsloth`)

**Stars:** 82,625 · **Open issues:** 774 · **Last push:** <1h ago

On December 9, 2026, Unsloth released v0.1.931-beta, featuring a significant Qwen4 MTP Update that enhances drafting efficiency by allowing the system to draft three tokens simultaneously on both NVIDIA and AMD GPUs, alongside improved stability and memory management. Key merged features include the integration of two default serving slots for MoE's weights spilling into host RAM (#22344) and various LoRA enhancements aimed at optimizing performance and storage capabilities. Additionally, several bugs were documented, notably issue #22180, which reports a mid-generation crash in Studio due to a parameter injection error, indicating ongoing challenges with stability in the latest version.

#### 🚀 New Releases
- [v0.1.931-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) Qwen4 MTP Update

#### ✅ Merged PRs
- [#22344](https://github.com/unslothai/unsloth/pull/22344) Studio: two default serving slots when a MoE's weights spill to host RAM
- [#22295](https://github.com/unslothai/unsloth/pull/22295) Studio: export a GGUF LoRA after the Hugging Face cache moved
- [#22083](https://github.com/unslothai/unsloth/pull/22083) Write an Ollama Modelfile for Qwen3.5, Qwen3.6 and Qwen4 GGUF exports
- [#22112](https://github.com/unslothai/unsloth/pull/22112) Use Qwen4’s chat defaults and correct its memory estimates and token preview
- [#22348](https://github.com/unslothai/unsloth/pull/22348) Studio: MiniMax-H3-Image Auto takes int8 W8A8 on gfx1151 (1.20x Linux, 1.27x Windows)
- [#22337](https://github.com/unslothai/unsloth/pull/22337) Tests: DeepSeek-V4.1 packing device tests gate on a real CUDA device
- [#22347](https://github.com/unslothai/unsloth/pull/22347) Studio tests: follow the compare composer after per-pane thinking (#22318)
- [#22346](https://github.com/unslothai/unsloth/pull/22346) Tests: GRPO packing varlen stub covers set_relayout_min_rows and every packing import
- [#22345](https://github.com/unslothai/unsloth/pull/22345) Tests: int8 auto MoE explicit-request stub takes current_gpu_class's device argument
- [#22267](https://github.com/unslothai/unsloth/pull/22267) GGUF int8 LoRA base: opt-in int8 for LoRA bases outside the fused kernels, Auto on sm_75
- [#22225](https://github.com/unslothai/unsloth/pull/22225) adamw_4bit_unsloth: 8-bit embedding / lm_head state closes the 4-bit accuracy gap
- [#22316](https://github.com/unslothai/unsloth/pull/22316) Studio backend CI: run the unsloth_zoo dependent tests after unsloth_zoo is installed
- [#21320](https://github.com/unslothai/unsloth/pull/21320) Studio: remember collapsed sidebar sections and project folders
- [#20496](https://github.com/unslothai/unsloth/pull/20496) Studio: fix duplicate password reveal icons on Windows
- [#22259](https://github.com/unslothai/unsloth/pull/22259) Muon: opt-in Gram-space Newton-Schulz on CUDA for wide stacks (UNSLOTH_MUON_GRAM_NS=1)
- [#22302](https://github.com/unslothai/unsloth/pull/22302) Studio: turn markers inside message text no longer split completion masking
- [#22255](https://github.com/unslothai/unsloth/pull/22255) Opt-in NF4 storage for frozen untied token embeddings under 4-bit LoRA
- [#20661](https://github.com/unslothai/unsloth/pull/20661) adjust the more menu to no longer flyout
- [#22017](https://github.com/unslothai/unsloth/pull/22017) Keep Studio's Windows Strata settings and profiles out of standalone Strata's
- [#22339](https://github.com/unslothai/unsloth/pull/22339) ROCm gfx12: pad the K tail of LoRA weight-gradient GEMMs (garbage grads, memory access faults)
- [#22336](https://github.com/unslothai/unsloth/pull/22336) offload_layers auto: say when expert-stack LoRA fits no layer count, and name it when get_peft_model runs out of memory
- [#22292](https://github.com/unslothai/unsloth/pull/22292) Vocab-parallel DPO scoring for TRL 0.29+ under tensor parallel
- [#22334](https://github.com/unslothai/unsloth/pull/22334) Distributed CPU CI: merge the 2 to 5 minute shards (36 jobs to 27)
- [#22284](https://github.com/unslothai/unsloth/pull/22284) NVFP4 QAT: cache the weight amax between optimizer steps
- [#22266](https://github.com/unslothai/unsloth/pull/22266) Tensor parallel: score RL log-probs and entropy on each rank's vocab slice
- [#22237](https://github.com/unslothai/unsloth/pull/22237) Exclude a packed row's pad_to_multiple_of tail from the MoE load-balancing loss
- [#22269](https://github.com/unslothai/unsloth/pull/22269) Tensor parallel adapter gathers: one coalesced all_gather instead of one per tensor
- [#22330](https://github.com/unslothai/unsloth/pull/22330) GGUF: packed loads that do not fit the card default to offload_layers = "auto"
- [#22331](https://github.com/unslothai/unsloth/pull/22331) Tests: fix two GPU-host tests broken by the ROCm gfx12 int8 LoRA change
- [#22329](https://github.com/unslothai/unsloth/pull/22329) Studio: ROCm cards no longer pass the Blackwell MXFP8 / NVFP4 capability checks
- [#22327](https://github.com/unslothai/unsloth/pull/22327) int8 LoRA base: automatic int8 stays on bf16 when a micro-batch has too few tokens to pay for it
- [#22224](https://github.com/unslothai/unsloth/pull/22224) DeepSeek-V4.1: train packed (SFT padding-free / packing, GRPO packed forwards)
- [#22324](https://github.com/unslothai/unsloth/pull/22324) Studio: sd.cpp CPU threads use one per core above 4 physical cores
- [#22326](https://github.com/unslothai/unsloth/pull/22326) Studio: place FLUX.3 Klein and Qwen-Image-2.1 on 16 GB discrete RDNA cards from measured peaks
- [#22325](https://github.com/unslothai/unsloth/pull/22325) Studio: rebase compile-cache autotune paths when a bundle loads from a moved cache dir
- [#22253](https://github.com/unslothai/unsloth/pull/22253) int8 LoRA base: turn on automatically on A100 and L4 for dense models
- [#22318](https://github.com/unslothai/unsloth/pull/22318) Studio: compare chat sets thinking per pane instead of in the composer
- [#22313](https://github.com/unslothai/unsloth/pull/22313) Studio: Auto turns MTP off for spilled MoE models when llama.cpp gets fewer than 3 decode threads
- [#22323](https://github.com/unslothai/unsloth/pull/22323) Studio: keep FLUX.2 klein FP8 timestep conditioning and text projection in bf16
- [#22312](https://github.com/unslothai/unsloth/pull/22312) Studio: ModelScope's Recommended list matches Hugging Face's
- [#22311](https://github.com/unslothai/unsloth/pull/22311) Studio: Enhance prompt in the Chat menu, a disabled-state hint and a Shorten option
- [#22322](https://github.com/unslothai/unsloth/pull/22322) Studio: sidebar tooltips for Images, Video, Audio and Export
- [#22317](https://github.com/unslothai/unsloth/pull/22317) Studio: keep the Z-Image text encoder resident on 24 GB cards
- [#22272](https://github.com/unslothai/unsloth/pull/22272) ROCm gfx12: int8 LoRA base on explicit request, measured FP8 refusal
- [#22315](https://github.com/unslothai/unsloth/pull/22315) Studio: gfx1201 (R9700) int8 GEMM tiles and INT8 attention for Qwen-Image-2.1
- [#22305](https://github.com/unslothai/unsloth/pull/22305) Studio: reclaim batched CUDA graphs before failing a single-user OOM
- [#22310](https://github.com/unslothai/unsloth/pull/22310) Studio: ModelScope gets the same Model Hub filters as Hugging Face
- [#22307](https://github.com/unslothai/unsloth/pull/22307) Studio: persist the ROCm compile, SDPA and RDNA W8A8 load probes and cap the compile probe's pool on small hosts
- [#22304](https://github.com/unslothai/unsloth/pull/22304) Loader: keep training when a train/eval mode switch cannot resolve a Hub kernel
- [#22189](https://github.com/unslothai/unsloth/pull/22189) Studio: treat null sampling fields as omitted on /v1/chat/completions
- [#22065](https://github.com/unslothai/unsloth/pull/22065) Studio: fix VibeVoice resident VRAM estimate for placement
- [#22291](https://github.com/unslothai/unsloth/pull/22291) Tests: kernels-compat check runs without an inherited USE_HUB_KERNELS=NO
- [#22183](https://github.com/unslothai/unsloth/pull/22183) Studio: a finished unload no longer cancels the next Engram load
- [#22303](https://github.com/unslothai/unsloth/pull/22303) Studio image batching: followers re-coalesce when the leader leaves before the call; drop members stopped just before dispatch
- [#22280](https://github.com/unslothai/unsloth/pull/22280) Studio diffusion: a graphs-on load that stays streamed places from the graph-free learned peak
- [#22286](https://github.com/unslothai/unsloth/pull/22286) Tests: CPU quota pool check holds on few-core runners
- [#22293](https://github.com/unslothai/unsloth/pull/22293) Record the Inkling 2 GGUF sidecar architectures in the Studio model-switch baseline
- [#22287](https://github.com/unslothai/unsloth/pull/22287) Studio: AMD APUs default DFlash2 to 3 draft tokens, RTX Spark keeps 5
- [#22290](https://github.com/unslothai/unsloth/pull/22290) DeepSeek-V4.1 indexer: equal scores pick the lowest key index, so selection does not depend on padded width
- [#22283](https://github.com/unslothai/unsloth/pull/22283) Studio: train the reply header a chat template leaves to the model
- [#22236](https://github.com/unslothai/unsloth/pull/22236) Qwen3.5: honor an explicit flex_attention request; keep block CUDA graphs off for 8-bit layers
- [#22231](https://github.com/unslothai/unsloth/pull/22231) Studio: size LoRA on fp8 / ModelOpt checkpoints from their stored weights
- [#22250](https://github.com/unslothai/unsloth/pull/22250) Loader: retry without Hub kernels when a load cannot resolve one
- [#22273](https://github.com/unslothai/unsloth/pull/22273) Studio: train Inkling 2 GGUFs in a transformers 5.24 GGUF sidecar
- [#22279](https://github.com/unslothai/unsloth/pull/22279) Studio INT8: compile the GEMM probe kernels from the start of the load, and the unlisted-card ones too
- [#22274](https://github.com/unslothai/unsloth/pull/22274) Tests: FP8 LoRA stats skip correctly without unsloth_zoo; MoE dW bounds test reads UTF-8
- [#17779](https://github.com/unslothai/unsloth/pull/17779) Studio: nested folders in projects (#17431)
- [#22261](https://github.com/unslothai/unsloth/pull/22261) Studio: let Automatic TP-2 shard a small-host memory-mapped denoiser
- [#22262](https://github.com/unslothai/unsloth/pull/22262) Studio: size OpenMP and MKL pools to a container's CPU quota
- [#20449](https://github.com/unslothai/unsloth/pull/20449) Studio: filter Library to unfiled items
- [#22235](https://github.com/unslothai/unsloth/pull/22235) Studio: DFlash sidecars draft their own default depth instead of the MTP rule
- [#22256](https://github.com/unslothai/unsloth/pull/22256) Studio INT8: start a fresh card from pre-raced CUTLASS verdicts shipped per card model and build
- [#22238](https://github.com/unslothai/unsloth/pull/22238) Studio: cached media loads survive a Hub 429, and log lines survive a cp1252 console
- [#22254](https://github.com/unslothai/unsloth/pull/22254) Studio diffusion training: Fast-LoRA path over frozen W8A8 int8 / fp8 bases
- [#22249](https://github.com/unslothai/unsloth/pull/22249) Tests: TE preload ignore-list check holds under transformers 5.x
- [#22229](https://github.com/unslothai/unsloth/pull/22229) Load ModelOpt MIXED_PRECISION NVFP4 checkpoints (Qwen4-35B-A3B-NVFP4)
- [#22232](https://github.com/unslothai/unsloth/pull/22232) GGUF tokenizer: retry in the packed config scope when transformers' reader builds a refused config
- [#22234](https://github.com/unslothai/unsloth/pull/22234) MoE legacy dW kernel: keep TMA loads inside each expert and zero fill masked loads
- [#22222](https://github.com/unslothai/unsloth/pull/22222) Studio: log FP8 LoRA fp8 vs 16-bit GEMM counts at the end of training
- [#22247](https://github.com/unslothai/unsloth/pull/22247) Studio INT8: layer-split loads are their own render-veto placement; a cancelled load forgets its noted placement
- [#22239](https://github.com/unslothai/unsloth/pull/22239) Token budget: ignore padding position zeros, defer in-budget cut points, run unit tests off Linux
- [#22226](https://github.com/unslothai/unsloth/pull/22226) Studio: Auto drops Flash-Next's MTP drafter when its experts spill
- [#22214](https://github.com/unslothai/unsloth/pull/22214) Studio INT8: a render check's veto holds only for the placement it ran under
- [#22219](https://github.com/unslothai/unsloth/pull/22219) Studio: postpone annotations in training_defaults for the Python 3.9 union ratchet
- [#22227](https://github.com/unslothai/unsloth/pull/22227) Pad-row zeroing: do not decode a GGUF packed lm_head to compare storage
- [#22210](https://github.com/unslothai/unsloth/pull/22210) Studio: Qwen4's new MTP head drafts 2 tokens, 3 only for short contexts
- [#22218](https://github.com/unslothai/unsloth/pull/22218) Studio: build image text encoders without their unread decoder tail and lm_head
- [#16505](https://github.com/unslothai/unsloth/pull/16505) Studio: real token usage and context window for custom connections
- [#16506](https://github.com/unslothai/unsloth/pull/16506) Studio: tok/s under replies from API providers
- [#21527](https://github.com/unslothai/unsloth/pull/21527) Studio: mid-loop tool argument compaction keeps the cached prompt prefix
- [#22217](https://github.com/unslothai/unsloth/pull/22217) Studio diffusion: a cancelled load releases its transformer again
- [#21392](https://github.com/unslothai/unsloth/pull/21392) Studio: organize chat files by prompt and preview images
- [#22206](https://github.com/unslothai/unsloth/pull/22206) Studio desktop: give a model load the busy watchdog budget, even before a probe answers
- [#22209](https://github.com/unslothai/unsloth/pull/22209) Comment the constexpr parameters of the fused NVFP4 fake-quant kernel
- [#22208](https://github.com/unslothai/unsloth/pull/22208) Studio: run the Qwen-Image-2.1 eager fused step on every eager load
- [#22215](https://github.com/unslothai/unsloth/pull/22215) FP8 LoRA: count the fused kernels' 16-bit fallbacks in FP8_LORA_STATS
- [#22212](https://github.com/unslothai/unsloth/pull/22212) Token budget: cut lighter DDP ranks to the heaviest rank's chunk count
- [#22123](https://github.com/unslothai/unsloth/pull/22123) Studio: raise adapter recipe learning rates 5x; Muon trains at AdamW rates
- [#22205](https://github.com/unslothai/unsloth/pull/22205) Studio: persist the H3 and FLUX.3 Triton race verdicts per card
- [#22195](https://github.com/unslothai/unsloth/pull/22195) MLX inference stub: answer the int8, sparse-head and tree-verify helpers zoo now imports
- [#22202](https://github.com/unslothai/unsloth/pull/22202) FP8: dequant + 16-bit GEMM on ROCm GPUs without fp8 matrix cores
- [#22207](https://github.com/unslothai/unsloth/pull/22207) Bump installer pins to unsloth 2026.12.5 and unsloth-zoo 2026.12.4
- [#22203](https://github.com/unslothai/unsloth/pull/22203) FSDP2: clip CPU-offloaded gradients without a CPU collective under a NCCL-only group
- [#22161](https://github.com/unslothai/unsloth/pull/22161) Studio: Automatic picks two-card tensor parallel for streamed Qwen-Image-2.1
- [#22148](https://github.com/unslothai/unsloth/pull/22148) Studio: don't rewrite the selection for copies the fast path already refuses
- [#22164](https://github.com/unslothai/unsloth/pull/22164) Studio: memory panel says it will auto resize to fit on a nearly empty GPU; rename to Max Memory Usage
- [#22176](https://github.com/unslothai/unsloth/pull/22176) QAT: fused one-pass NVFP4 fake quantization for MoE expert stacks
- [#22175](https://github.com/unslothai/unsloth/pull/22175) Tests: restore sys.path after a test leaves studio/backend first, instead of failing it
- [#22171](https://github.com/unslothai/unsloth/pull/22171) Muon: keep float32 momentum default for sharded weights and fix 8-bit default pricing
- [#22191](https://github.com/unslothai/unsloth/pull/22191) Studio: Enhance prompt in the composer + menu
- [#22157](https://github.com/unslothai/unsloth/pull/22157) Studio: model picker keeps the Update tag and scans for updates in the background
- [#22154](https://github.com/unslothai/unsloth/pull/22154) Studio: deleting unsloth/flux-3-image-klein-FP8 is no longer blocked by the retired full copy
- [#22133](https://github.com/unslothai/unsloth/pull/22133) Studio: detect updated GGUF quants against Hugging Face hashes under the ModelScope source
- [#22117](https://github.com/unslothai/unsloth/pull/22117) Studio: fix Cloudflare HTTPS "didn't respond" when the health reply is large
- [#22146](https://github.com/unslothai/unsloth/pull/22146) Studio: clearer offloaded layers diagram
- [#22109](https://github.com/unslothai/unsloth/pull/22109) LoRA adapter row: path input moves into the dropdown
- [#22108](https://github.com/unslothai/unsloth/pull/22108) API screens: Multiple models toggle, switching options and a Cloudflare HTTPS section
- [#22107](https://github.com/unslothai/unsloth/pull/22107) Desktop update screen: say Unsloth and backend when an engine update is already installing
- [#22194](https://github.com/unslothai/unsloth/pull/22194) Studio: the LoRA precision probe child writes UTF-8, as its reader decodes
- [#22197](https://github.com/unslothai/unsloth/pull/22197) Studio MPS: Metal glue kernels for eager FLUX.3 Klein (AdaLN modulate, q/k RMSNorm + RoPE)
- [#22196](https://github.com/unslothai/unsloth/pull/22196) Studio: Metal VAE direct conv default for FLUX.3 Klein and Klein Base
- [#22094](https://github.com/unslothai/unsloth/pull/22094) Studio: keep parallel tool results matched to their calls
- [#22167](https://github.com/unslothai/unsloth/pull/22167) Studio video: batch LTX-2.5 first-frame image-to-video clips across requests
- [#21518](https://github.com/unslothai/unsloth/pull/21518) Installer: don't mistake another program named uv for astral's (#21474)
- [#22158](https://github.com/unslothai/unsloth/pull/22158) Studio: context ring hover and click show the same panel
- [#22190](https://github.com/unslothai/unsloth/pull/22190) Studio: tidy Settings > General into fewer, clearer sections
- [#22155](https://github.com/unslothai/unsloth/pull/22155) Studio: clearer MiniMax H3 mode dialog
- [#22151](https://github.com/unslothai/unsloth/pull/22151) Studio: always show the Training example on Settings > API; rename the tab API & Serve
- [#22152](https://github.com/unslothai/unsloth/pull/22152) Studio: show the Images label on the Video page header
- [#22153](https://github.com/unslothai/unsloth/pull/22153) Studio: shorter Create images and Create videos subtitles
- [#22082](https://github.com/unslothai/unsloth/pull/22082) Studio: keep the rest of a reply after an unclosed <
- [#22142](https://github.com/unslothai/unsloth/pull/22142) Studio: draft 3 MTP tokens with the updated Qwen4 MTP head on discrete CUDA and ROCm
- [#22079](https://github.com/unslothai/unsloth/pull/22079) Studio: keep Compare chats and chat settings on Unsloth import
- [#22080](https://github.com/unslothai/unsloth/pull/22080) Studio: stop reporting a memory as forgotten when nothing matched
- [#22081](https://github.com/unslothai/unsloth/pull/22081) Show placeholder and bracket text in unsloth chat replies as written
- [#22098](https://github.com/unslothai/unsloth/pull/22098) Studio: keep the rest of a Deep Research report after a Sources section

#### 🐛 New Issues
- [#22180](https://github.com/unslothai/unsloth/issues/22180) [Bug] Studio 2026.12.4 injects --spec-draft-type-k q8_0, causing mid-generation 0xC0000005 crash on Strix Halo (gfx1151) Vulkan `feature request` `bug` 💬6
- [#22198](https://github.com/unslothai/unsloth/issues/22198) [Bug] v0.1.930-beta: Qwen3-235B-A22B (UD-Q4_K_XL, 262K ctx) fails to load — backend killed as "unresponsive" during load; worked on the previous version `feature request` `bug` 💬3
- [#22230](https://github.com/unslothai/unsloth/issues/22230) [Bug] Intel Mac Version Aren't Working `feature request` `bug` 💬1
- [#22233](https://github.com/unslothai/unsloth/issues/22233) [Feature] Image Metadata `feature request`
- [#22192](https://github.com/unslothai/unsloth/issues/22192) [Feature] Unsloth Studio: PolyStrata-style hybrid MoE acceleration + Qwen 4 xhigh & compaction fixes `feature request` 💬2
- [#22228](https://github.com/unslothai/unsloth/issues/22228) [Studio] Stale self._cancel_event after unload causes next Engram load to fail with 409 "Model load cancelled" (llama_cpp.py:29207) `feature request` `bug` 💬1
- [#22248](https://github.com/unslothai/unsloth/issues/22248) [Bug] Inkling 2 Mini: message-residual checkpoint is skipped when FlexAttention is on `feature request` `bug` 💬1
- [#22264](https://github.com/unslothai/unsloth/issues/22264) Transformers 5.18 can't be installed with unsloth, even though pyproject.toml has upper bound <=5.18.0 on `main` `feature request` `bug` 💬1
- [#22200](https://github.com/unslothai/unsloth/issues/22200) 今天新下载的unsloth/Qwen4-35B-A3B-GGUF，unsloth加载时，老报错，log如下 `feature request` `bug` 💬1
- [#22281](https://github.com/unslothai/unsloth/issues/22281) [Bug] Multi-GPU GGUF decode ~12x slower on Windows: GPUs stay in P8 (210 MHz core / 405 MHz memory) during generation `feature request` `bug` 💬1
- [#22251](https://github.com/unslothai/unsloth/issues/22251) [Bug] Does not list on device models already downloaded `feature request` `bug` 💬1
- [#22265](https://github.com/unslothai/unsloth/issues/22265) [Bug] Strata failing to load the new Qwen4-35B-A3B-GGUF:UD-Q4_K_XL GGUF `feature request` `bug` 💬1
- [#22257](https://github.com/unslothai/unsloth/issues/22257) [Feature] Native Generative UI (GenUI) Support for Unsloth `feature request`
- [#22186](https://github.com/unslothai/unsloth/issues/22186) [Bug] Strata engine over completions api `feature request` `bug` 💬1
- [#22328](https://github.com/unslothai/unsloth/issues/22328) Add OMP (oh-my-pi) as a supported agent in 'unsloth start'
- [#22308](https://github.com/unslothai/unsloth/issues/22308) [Bug] Studio on Apple Silicon: training run folders leave out the project name (and the fine-tuning `suffix`)
- [#22188](https://github.com/unslothai/unsloth/issues/22188) [Bug] Studio: /v1/chat/completions returns 422 when temperature, top_p, presence_penalty, frequency_penalty or stream is null
- [#22306](https://github.com/unslothai/unsloth/issues/22306) [Bug] Web search not working in Unsloth Desktop despite enabled tools - CLI workaround works `feature request` `bug`
- [#22301](https://github.com/unslothai/unsloth/issues/22301) [Bug] int4_packed.py: signed int32 offset overflow in _dequant_kernel and _dequant_repacked_kernel causes OOB write / silent corruption
- [#22221](https://github.com/unslothai/unsloth/issues/22221) Model called `more` command with 2 files, did not interact, causing a timeout `feature request` `bug`
- [#22285](https://github.com/unslothai/unsloth/issues/22285) Use BF16 as the default embeddinggemma-2-GGUF
- [#22216](https://github.com/unslothai/unsloth/issues/22216) [Feature] Please add ability to do omni setting like in Lemonade, where you can combine LLM as brain and the Image, sound or video model as an integrated system `feature request`
- [#22213](https://github.com/unslothai/unsloth/issues/22213) [Feature] Remember folder expand/collapse state in Unsloth Studio
- [#22179](https://github.com/unslothai/unsloth/issues/22179) [Bug] `_grouped_gemm_dW_kernel` TMA `dY_desc` reads across expert boundaries (`NaN` contamination) and non-TMA loads omit `other=0.0`
- [#22204](https://github.com/unslothai/unsloth/issues/22204) Bug related to loading Qwen3.5 4B using attention backend flex attention `feature request` `bug`
- [#22184](https://github.com/unslothai/unsloth/issues/22184) [Bug] Studio: XML <function=...> tool calls truncate or split arguments when parameter values contain literal </tool_call> or <parameter=...>
- [#22181](https://github.com/unslothai/unsloth/issues/22181) [Bug] Studio: /v1/messages sends an empty stop sequence to llama-server, which ends the reply with no text on older builds

#### 🔒 Closed Issues
- [#21790](https://github.com/unslothai/unsloth/issues/21790) Urgent bug following a llama.cpp update
- [#22178](https://github.com/unslothai/unsloth/issues/22178) [Bug] Studio: After unload, load fails with 409 Conflict until app restart
- [#21375](https://github.com/unslothai/unsloth/issues/21375) Studio (macOS): Kokoro 82M from `audio-cpp/audio.cpp-gguf` disappears after download — `resolve()` returns None for umbrella model id
- [#19522](https://github.com/unslothai/unsloth/issues/19522) [Feature] Add "update" option to chat's model picker
- [#19567](https://github.com/unslothai/unsloth/issues/19567) [Bug] `SFTConfig.pad_to_multiple_of` is silently dropped with padded batches (unsloth-zoo 2026.11.12 and main)
- [#22049](https://github.com/unslothai/unsloth/issues/22049) [Bug] Wrong VRAM estimation with VibeVoice
- [#21764](https://github.com/unslothai/unsloth/issues/21764) [Bug / Feature] Unsloth not Accessing Traditional Lightweight TTS Engine
- [#20495](https://github.com/unslothai/unsloth/issues/20495) [Bug] Unsloth keeps killing itself
- [#21475](https://github.com/unslothai/unsloth/issues/21475) [Bug] Qwen4 MLX native Python renderer hides reasoning controls in Studio
- [#20559](https://github.com/unslothai/unsloth/issues/20559) [Bug] Studio leaves reasoning text and </think> delimiters in content for a multi-block reasoning GGUF, which makes Deep Research planning fail
- [#19376](https://github.com/unslothai/unsloth/issues/19376) [Bug] Inkling-2-Mini: "Failed to process regex" (std::regex error_stack)
- [#21474](https://github.com/unslothai/unsloth/issues/21474) Linux installer fails at "create venv" when a different `uv` binary is on PATH (e.g. cargo-installed) — installer should use a bundled/pinned uv
- [#21255](https://github.com/unslothai/unsloth/issues/21255) [Feature] Persist collapsed/uncollapsed state of sidebar sections like Projects and Recent chats
- [#22188](https://github.com/unslothai/unsloth/issues/22188) [Bug] Studio: /v1/chat/completions returns 422 when temperature, top_p, presence_penalty, frequency_penalty or stream is null
- [#17431](https://github.com/unslothai/unsloth/issues/17431) [Feature] Nested folders in projects

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,238 · **Open issues:** 433 · **Last push:** 2h ago

On December 9, 2026, there were no new releases for AIBrix. However, several significant merged pull requests included enhancements to the RoutingContext with fixes for routing delays and telemetry fields (PR #3791), the introduction of 1-minute engine metrics alongside improvements to the prefix-cache hit ratio and ITL alias deduplication (PR #3790), and a bug fix that ensures a RayClusterFleet's revision annotation is saved correctly with a merge patch (PR #3767). Noteworthy new issues raised include a bug report (issue #3795) regarding a failing encoder pod that continues to receive media items and a question (issue #3792) about the performance implications of a recent eviction strategy with a prefix-cache indexer at 10 million blocks. The day was primarily routine, but the ongoing discussions around routing optimizations and failure handling in the system are particularly noteworthy.

#### ✅ Merged PRs
- [#3791](https://github.com/vllm-project/aibrix/pull/3791) [Feat] Fix RoutingContext routing-delay/tracker races and add telemetry prep fields
- [#3790](https://github.com/vllm-project/aibrix/pull/3790) [Feat] Track 1m engine metrics, paired prefix-cache hit ratio, and ITL alias dedup
- [#3767](https://github.com/vllm-project/aibrix/pull/3767) [Bug] Save a RayClusterFleet's revision annotation with a merge patch

#### 🐛 New Issues
- [#3795](https://github.com/vllm-project/aibrix/issues/3795) [Bug] Encode stage keeps sending media items to a failing encoder pod `kind/bug` `area/gateway` 💬3
- [#3792](https://github.com/vllm-project/aibrix/issues/3792) [Question] Prefix-cache indexer at 10M blocks: does #3654's O(expired) eviction remove the 1 s routing stall, and is 10M inside the supported envelope? `area/gateway` `priority/critical-urgent` `triage/accepted` 💬3
- [#3797](https://github.com/vllm-project/aibrix/issues/3797) [RFC]: Reduce load imbalance for heterogeneous asynchronous video generation `area/gateway` `triage/needs-information` `kind/feature` `area/batch` 💬2
- [#3794](https://github.com/vllm-project/aibrix/issues/3794) [Bug] HPA example uses 50 for a KV cache metric reported as a fraction `kind/bug` `area/orchestration` `bug` `triage` 💬2
- [#3793](https://github.com/vllm-project/aibrix/issues/3793) [Bug] HPA example uses 50 for a KV cache metric reported as a fraction `kind/bug` `area/orchestration` 💬1
- [#3789](https://github.com/vllm-project/aibrix/issues/3789) [Docs] Add an AIBrix deployment and prefix-cache routing example for Hygon HCU with HAMi `kind/bug` `area/gateway` `area/testing` `area/website`

#### 🔒 Closed Issues
- [#3222](https://github.com/vllm-project/aibrix/issues/3222) [Bug] PD router keeps sending requests to a prefill pod that fails every prefill
- [#3795](https://github.com/vllm-project/aibrix/issues/3795) [Bug] Encode stage keeps sending media items to a failing encoder pod
- [#3785](https://github.com/vllm-project/aibrix/issues/3785) flaky test: PodAutoscaler "HPA Strategy - Create PA → HPA Created" times out right after the SGLang-Omni APA spec
- [#3793](https://github.com/vllm-project/aibrix/issues/3793) [Bug] HPA example uses 50 for a KV cache metric reported as a fraction

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,667 · **Open issues:** 706 · **Last push:** <1h ago

On December 9, 2026, Semantic Router did not release any new versions. However, several important enhancements and bug fixes were merged, including the resolution of a model runtime bug related to NPU kernel gates keyed on the CANN soc_version (PR #8349) and a fix to stop forward jobs that passed deadlines or from clients that left (PR #8321). Documentation improvements were also made, such as detailing System Two's per-request image limit (PR #8299) and a new blog post about System Duo's work on video-to-simulation robotics tasks (PR #8224). Among the newly reported issues, one notable concern is the in-memory exact response cache that fails to free expired entries while mistakenly evicting live answers (issue #8317).

#### ✅ Merged PRs
- [#8349](https://github.com/vllm-project/semantic-router/pull/8349) [Bug] Model runtime: key the NPU kernel gates on the CANN soc_version
- [#8321](https://github.com/vllm-project/semantic-router/pull/8321) [Bug] Model runtime: stop a forward whose jobs passed their deadline or whose client left
- [#8299](https://github.com/vllm-project/semantic-router/pull/8299) [Docs] Document System Two's per-request image limit
- [#8224](https://github.com/vllm-project/semantic-router/pull/8224) [Docs] Add a blog post on System Duo with video-to-simulation robotics tasks
- [#8300](https://github.com/vllm-project/semantic-router/pull/8300) [Bug] Retry Milvus memory searches when only unrelated records are visible
- [#7994](https://github.com/vllm-project/semantic-router/pull/7994) [Feature] Filter model discovery by entrypoint client keys
- [#7544](https://github.com/vllm-project/semantic-router/pull/7544) [Research] Qualify a Vela3 Fast FactCheck adapter
- [#8188](https://github.com/vllm-project/semantic-router/pull/8188) [CI/Build] Reuse the causal-conv1d wheel in Main ROCm builds
- [#7867](https://github.com/vllm-project/semantic-router/pull/7867) [Bug] Average streamed token logprobs in request-graph LogprobAtLeast

#### 🐛 New Issues
- [#8330](https://github.com/vllm-project/semantic-router/issues/8330) [Bug] Remote embeddings can inherit another deployment's request policy `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8317](https://github.com/vllm-project/semantic-router/issues/8317) [Bug] In-memory exact response cache never frees expired entries and evicts live answers at random `accepted` `wg/agentic-context` 💬3
- [#8316](https://github.com/vllm-project/semantic-router/issues/8316) [Bug] Qdrant response cache keys entries by the client's x-request-id, so one request erases another tenant's cached answer `accepted` `wg/agentic-context` 💬3
- [#8346](https://github.com/vllm-project/semantic-router/issues/8346) [Bug] NPU: Ascend910_9362 resolves to Ascend910, collapsing distinct SoCs `bug` `accepted` `wg/router-models-inference-runtime` 💬2
- [#8352](https://github.com/vllm-project/semantic-router/issues/8352) [Bug] A filtered tools policy that removes every tool leaves tool calls in the request `bug` `accepted` `wg/agentic-context` 💬1
- [#8350](https://github.com/vllm-project/semantic-router/issues/8350) [Bug] Expired-row cache sweeper can start another pass after cancellation `needs-acceptance` `wg/agentic-context`

#### 🔒 Closed Issues
- [#5602](https://github.com/vllm-project/semantic-router/issues/5602) [Bug] Model Runtime Malformed Hub manifest JSON triggers unnecessary load retries
- [#7852](https://github.com/vllm-project/semantic-router/issues/7852) [Bug] Request graph LogprobAtLeast returns false for streamed chat completions with token logprobs
- [#6748](https://github.com/vllm-project/semantic-router/issues/6748) [Refactor] Decide whether to retire h2c Upgrade support
- [#7531](https://github.com/vllm-project/semantic-router/issues/7531) [Feature] Verify LM Studio as a backend and raise its catalog conformance
- [#5252](https://github.com/vllm-project/semantic-router/issues/5252) [Bug] Chat and Responses requests with LiteLLM-style list metadata fail strict decoding
- [#5002](https://github.com/vllm-project/semantic-router/issues/5002) [Docs] Clarify session-aware routing migration in v0.4
- [#5871](https://github.com/vllm-project/semantic-router/issues/5871) [Feature] Serve vela3-fast-vision Choice and Noul decisions in the model runtime
- [#8228](https://github.com/vllm-project/semantic-router/issues/8228) [Bug] Config reload-on-start test fails on macOS
- [#8219](https://github.com/vllm-project/semantic-router/issues/8219) [Bug] Model runtime: a forward runs to the end after its deadline_ms passes or its client leaves
- [#8123](https://github.com/vllm-project/semantic-router/issues/8123) [Docs] Blog: Embodied agentic benchmarks on open models with Real2SimLab and System Duo
- [#8293](https://github.com/vllm-project/semantic-router/issues/8293) [Bug] Memory E2E stops retrying when Milvus returns unrelated records
- [#6539](https://github.com/vllm-project/semantic-router/issues/6539) [Bug] A configuration with no servable model loads and fails on every matched request
- [#8218](https://github.com/vllm-project/semantic-router/issues/8218) [Bug] System One fallbacks: every attempt on a local model_runtime worker ends after 1 s, whatever the rule's timeout_ms
- [#8292](https://github.com/vllm-project/semantic-router/issues/8292) [Bug] Memory E2E counts echoed questions as successful retrievals
- [#8287](https://github.com/vllm-project/semantic-router/issues/8287) [Bug] Remote embedding deployments apply max_retries twice
- [#8205](https://github.com/vllm-project/semantic-router/issues/8205) [Bug] Re-encoding a buffered Chat reply replaces each alternative's finish_reason with choice 0's
- [#7573](https://github.com/vllm-project/semantic-router/issues/7573) [Bug] Provider reliability accepts negative or zero base_ejection_time and health-check durations
- [#8346](https://github.com/vllm-project/semantic-router/issues/8346) [Bug] NPU: Ascend910_9362 resolves to Ascend910, collapsing distinct SoCs
- [#8225](https://github.com/vllm-project/semantic-router/issues/8225) [Docs] Document System Two's per-request image limit
- [#8248](https://github.com/vllm-project/semantic-router/issues/8248) [Bug] vllm-sr serve gives no guidance on observability port bind failures
- [#8252](https://github.com/vllm-project/semantic-router/issues/8252) [Bug] Grounded-fusion comparator returns KEEP_GROUNDING without the judge-solo baseline

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*