# 📡 AI Ecosystem Digest — 2026-12-05

> Generated 2026-12-05 04:07 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,145 | 19 | 5 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,348 | 15 | 2 | 49 | 9 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,612 | 0 | 0 | 2 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,509 | 11 | 6 | 1 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 231,084 | 17 | 15 | 13 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,119 | 11 | 33 | 8 | 1 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,659 | 270 | 238 | 224 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 268,396 | 24 | 16 | 12 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,228 | 23 | 25 | 15 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,418 | 27 | 6 | 40 | 1 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 137,322 | 36 | 14 | 30 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 189,146 | 12 | 2 | 4 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,513 | 29 | 29 | 110 | 3 |
| [Unsloth](https://github.com/unslothai/unsloth) | 80,904 | 24 | 11 | 139 | 2 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,228 | 5 | 0 | 1 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,631 | 18 | 13 | 8 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions, culminating in [rust-v0.176.0-alpha.15](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.15).  
- **Gemini CLI** released [v0.73.0-nightly.20261205.g8ba1fdb29](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261205.g8ba1fdb29).  
- **OpenClaw** pushed out releases of [v2026.12.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3) and [v2026.12.6-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1).  
- **OpenCode** encountered a hot issue with [#68312](https://github.com/anomalyco/opencode/issues/68312), related to clipboard content being pasted unexpectedly, gathering 6 comments.  
- **vLLM**’s new issue [#71938](https://github.com/vllm-project/vllm/issues/71938) indicates critical performance stalls due to tensor copying, which has already sparked 6 discussions.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,145 · **Open issues:** 15,873 · **Last push:** <1h ago

On December 5, 2026, Claude Code released version v2.1.337, which introduced several notable features including `overflowY="scroll"` for mod panes, unbound chords in `ui.key`, a new spinner for running `Progress`, and clickable file paths in mod Markdown, along with a terminal command for installing plugins via Git addresses. No pull requests were merged in the last 24 hours, but several new issues emerged, including #114135, where a legitimate request was flagged as cybersecurity misuse, and #114127, which reports a regression in Chrome preventing access to Claude's settings. Other notable issues include problems with session management and unexpected behavior in the voice mode feature. Overall, the day highlighted significant updates along with critical bugs that will need addressing in upcoming releases.

#### 🚀 New Releases
- [v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) v2.1.337

#### 🐛 New Issues
- [#114135](https://github.com/anthropics/claude-code/issues/114135) [Bug] Legitimate request incorrectly flagged as cybersecurity misuse `bug` `platform:linux` `area:model` `needs-info` 💬1
- [#113989](https://github.com/anthropics/claude-code/issues/113989) [BUG] Desktop (Code tab, macOS): Background tasks panel shows a task another session started, and the session that started it does not show it `bug` `platform:macos` `area:agents` `area:desktop` 💬1
- [#114125](https://github.com/anthropics/claude-code/issues/114125) Resuming/backgrounding a session creates a full copy with a new session ID (implicit fork) `bug` `area:core` `platform:wsl` 💬1
- [#114138](https://github.com/anthropics/claude-code/issues/114138) [Bug] Incorrect interchange code used on unchecked amount scale, submitted to production `bug` `platform:macos` `needs-info`
- [#114137](https://github.com/anthropics/claude-code/issues/114137) [FEATURE] Code Mode: shorter fixed wrapper text in REPL and Poll results (nonce line, event header, entity escaping) `enhancement` `platform:windows` `area:cost` `area:tools`
- [#114136](https://github.com/anthropics/claude-code/issues/114136) [Bug] Real-time cyber safeguard false positive on authorized BAC/IDOR testing between owned test accounts `bug` `platform:macos` `area:model` `platform:vscode`
- [#114134](https://github.com/anthropics/claude-code/issues/114134) Projects (beta) feedback: let the coordinator and its threads run locally, with my MCP servers and hooks `enhancement` `platform:windows` `area:mcp` `area:hooks`
- [#114133](https://github.com/anthropics/claude-code/issues/114133) I have to press allow tooooo many times!!! `enhancement` `area:permissions`
- [#114132](https://github.com/anthropics/claude-code/issues/114132) [MODEL] Opus 5.5 writes finite example lists instead of general principles when drafting rules — even an explicit "e.g." rule doesn't stop it `bug` `platform:windows` `area:model`
- [#114131](https://github.com/anthropics/claude-code/issues/114131) [GitHub integration] `bug` `area:claude-code-web` `github-integration`
- [#114130](https://github.com/anthropics/claude-code/issues/114130) /goal stop hook carries into /btw side chats and blocks every reply there `bug` `has repro` `platform:macos` `area:hooks`
- [#114129](https://github.com/anthropics/claude-code/issues/114129) [BUG] Desktop app Terminal panel: /login URL over SSH can't be copied or opened (wrapped, 'c to copy' does nothing) `bug` `has repro` `platform:macos` `area:tui`
- [#114128](https://github.com/anthropics/claude-code/issues/114128) [FEATURE] Switch back to previous mode after auto plan execution `enhancement` `area:tui` `area:permissions`
- [#114127](https://github.com/anthropics/claude-code/issues/114127) [BUG] Claude in Chrome refuses claude.ai Settings "under any permission setting" (regression since ~Nov 27), while editing other sites' settings works `bug` `has repro` `platform:windows` `regression`
- [#114126](https://github.com/anthropics/claude-code/issues/114126) The voice mode can not be used in project. This is bad. `bug` `needs-info`
- [#114124](https://github.com/anthropics/claude-code/issues/114124) [BUG] Fullscreen TUI: "Jump to bottom" pill swallows mouse clicks across the whole bottom row of the transcript `bug` `has repro` `platform:macos` `area:tui`
- [#114123](https://github.com/anthropics/claude-code/issues/114123) [MODEL] Opus 5.5 drafts rules around user examples instead of general principles, even with a standing instruction forbidding it `bug` `platform:windows` `area:model`
- [#114122](https://github.com/anthropics/claude-code/issues/114122) [BUG] Desktop (Code tab): extension missing from a resumed session after reboot until the app is restarted `bug` `platform:macos` `area:mcp` `area:desktop`
- [#114121](https://github.com/anthropics/claude-code/issues/114121) Bug Report: Insufficient Details Provided to Determine Issue `bug` `platform:macos` `needs-info` `needs-repro`

#### 🔒 Closed Issues
- [#20536](https://github.com/anthropics/claude-code/issues/20536) bypassPermissions mode not working in VS Code extension
- [#62804](https://github.com/anthropics/claude-code/issues/62804) [BUG] Code Block Snippet displaying as Inline Code in chat
- [#79655](https://github.com/anthropics/claude-code/issues/79655) [FEATURE] Support Claude in Chrome on WSL (native Linux Chrome via WSLg works today)
- [#93967](https://github.com/anthropics/claude-code/issues/93967) claude auth login` / `claude setup-token` fail with OAuth 403 "missing user:profile scope" on Windows, while Claude Desktop login works fine
- [#113257](https://github.com/anthropics/claude-code/issues/113257) Read-aloud and voice mode are missing in the new Projects (beta), and this is a…

### OpenAI Codex (`openai/codex`)

**Stars:** 137,348 · **Open issues:** 29,549 · **Last push:** <1h ago

On December 5, 2026, OpenAI Codex released several new alpha versions of Rust, including rust-v0.176.0-alpha.15 through rust-v0.176.0-alpha.3, showcasing ongoing enhancements to the system. Significant merged pull requests included the addition of a managed allowlist for inference providers (#65776) and improvements to the TUI, such as grouping selected thread presentation states (#65785) and preserving client turn IDs in history (#65807). A noteworthy issue arose with GPT-6 Luna MAX, which unexpectedly spawned three subagents, leading to rapid exhaustion of the usage allowance (#65766). Overall, the day saw key updates alongside a couple of critical concerns needing prompt attention.

#### 🚀 New Releases
- [rust-v0.176.0-alpha.15](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.15) 0.176.0-alpha.15
- [rust-v0.176.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.14) 0.176.0-alpha.14
- [rust-v0.176.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.9) 0.176.0-alpha.9
- [rust-v0.176.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.8) 0.176.0-alpha.8
- [rust-v0.176.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.7) 0.176.0-alpha.7
- [rust-v0.176.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.6) 0.176.0-alpha.6
- [rust-v0.176.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.5) 0.176.0-alpha.5
- [rust-v0.176.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.4) 0.176.0-alpha.4
- [rust-v0.176.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.3) 0.176.0-alpha.3

#### ✅ Merged PRs
- [#65817](https://github.com/openai/codex/pull/65817) Include file-backed tool audio transcripts in Guardian context
- [#65816](https://github.com/openai/codex/pull/65816) Show staged Cloud model selections in the TUI status line
- [#65815](https://github.com/openai/codex/pull/65815) Let app-server clients choose a web search backend per thread
- [#65814](https://github.com/openai/codex/pull/65814) Report messages from `UserPromptSubmit` hooks that allow prompts
- [#65812](https://github.com/openai/codex/pull/65812) Omit skill descriptions from model-facing catalogs by default
- [#65811](https://github.com/openai/codex/pull/65811) Default to compact standalone web search instructions
- [#65810](https://github.com/openai/codex/pull/65810) Allow approved inference providers with managed gateway enrollment
- [#65808](https://github.com/openai/codex/pull/65808) Move TUI transcript history edits into `ThreadView`
- [#65807](https://github.com/openai/codex/pull/65807) Preserve client turn IDs in lifecycle events and history
- [#65803](https://github.com/openai/codex/pull/65803) Bump `zstd-sys` to `2.2.0+zstd.1.6.0` in Cargo and Bazel lockfiles
- [#65798](https://github.com/openai/codex/pull/65798) Support host-provided persistence for Apps MCP catalogs
- [#65797](https://github.com/openai/codex/pull/65797) Attach the live Guardian message board to user reports
- [#65792](https://github.com/openai/codex/pull/65792) Add full-content export for local message boards
- [#65791](https://github.com/openai/codex/pull/65791) Compress reconstructible host skill paths in prompts
- [#65788](https://github.com/openai/codex/pull/65788) Show readable hosted plugin skill names in model prompts
- [#65786](https://github.com/openai/codex/pull/65786) Support long Git paths in Windows plugin checkouts
- [#65785](https://github.com/openai/codex/pull/65785) Group selected thread presentation state in the TUI
- [#65782](https://github.com/openai/codex/pull/65782) Allow colons in metric tag values
- [#65778](https://github.com/openai/codex/pull/65778) Mock model discovery in plugin archive verification tests
- [#65777](https://github.com/openai/codex/pull/65777) Keep Guardian housekeeper routing after unusable model replies
- [#65776](https://github.com/openai/codex/pull/65776) Add a managed allowlist for inference providers
- [#65775](https://github.com/openai/codex/pull/65775) Honor explicit enablement overrides for plugin MCP servers
- [#65774](https://github.com/openai/codex/pull/65774) Add configurable row scrolling shortcuts to fullscreen chat
- [#65770](https://github.com/openai/codex/pull/65770) Skip stored title lookups when starting ephemeral threads
- [#65767](https://github.com/openai/codex/pull/65767) Skip thread store reads for loaded ephemeral threads
- [#65760](https://github.com/openai/codex/pull/65760) Add HTTP status to Statsig update failure metrics
- [#65759](https://github.com/openai/codex/pull/65759) Remove redundant Guardian shadow intake tracking
- [#65757](https://github.com/openai/codex/pull/65757) Load goal tools on demand by default
- [#65755](https://github.com/openai/codex/pull/65755) Fix MCP discovery fallback and HTTP startup diagnostics
- [#65754](https://github.com/openai/codex/pull/65754) Handle legacy HTTP rejections during MCP discovery
- [#65753](https://github.com/openai/codex/pull/65753) Fix legacy fallback after MCP HTTP discovery errors
- [#65751](https://github.com/openai/codex/pull/65751) Reuse the exec declaration when enabling incremental tool updates
- [#65750](https://github.com/openai/codex/pull/65750) Remove the exec server's unsandboxed filesystem wrapper
- [#65748](https://github.com/openai/codex/pull/65748) Include full HTTP endpoints in MCP server status
- [#65746](https://github.com/openai/codex/pull/65746) Make command session world-state updates configurable
- [#65745](https://github.com/openai/codex/pull/65745) Unify app-server outbound recipient selection
- [#65742](https://github.com/openai/codex/pull/65742) Honor the effective `pets` feature setting in the TUI
- [#65740](https://github.com/openai/codex/pull/65740) Allow config writes alongside stale managed feature values
- [#65739](https://github.com/openai/codex/pull/65739) Include uploaded audio transcripts in Guardian review
- [#65738](https://github.com/openai/codex/pull/65738) Share the app-server connection delivery policy
- [#65735](https://github.com/openai/codex/pull/65735) Enforce managed permission allowlists on legacy sandbox overrides
- [#65734](https://github.com/openai/codex/pull/65734) Fall back to legacy MCP initialization on stdio discovery errors
- [#65730](https://github.com/openai/codex/pull/65730) Honor app-server notification filters during initialization
- [#65729](https://github.com/openai/codex/pull/65729) Make live palette timeout tests quit reliably
- [#65728](https://github.com/openai/codex/pull/65728) Simplify thread history and rollout reconstruction tests
- [#65727](https://github.com/openai/codex/pull/65727) Measure generated Guardian v3 channel description sizes
- [#65725](https://github.com/openai/codex/pull/65725) Give Guardian v3 more room for channel names and summaries
- [#65722](https://github.com/openai/codex/pull/65722) Bound Guardian v3 retry keys for long channel names
- [#65721](https://github.com/openai/codex/pull/65721) Raise agent message board channel and response limits

#### 🐛 New Issues
- [#65766](https://github.com/openai/codex/issues/65766) GPT-6 Luna MAX unexpectedly spawns three GPT-6.2 Astra HIGH subagents, exhausting 5-hour allowance in 4 minutes `bug` `rate-limits` `CLI` `subagent` 💬2
- [#65809](https://github.com/openai/codex/issues/65809) OpenAI Is Destroying Its Own Competitive Advantage — Reverse the Shared Usage Limits and Preserve Separate Chat and Work Modes `enhancement` `rate-limits` 💬1
- [#65819](https://github.com/openai/codex/issues/65819) Windows: trusted UserPromptSubmit hook does not reach command wrapper in Codex Desktop `bug` `windows-os` `app` `hooks` 💬1
- [#65818](https://github.com/openai/codex/issues/65818) Feature request: expose viewer rendering capabilities for Codex widgets and fallbacks `enhancement` `mcp` `app` 💬1
- [#65813](https://github.com/openai/codex/issues/65813) macOS Work mode cannot confirm delivery of messages to a remote Codex thread after MCP -32000 `bug` `mcp` `app` `remote` 💬1
- [#65805](https://github.com/openai/codex/issues/65805) GPT-6.2 in Codex: recurring overengineering, functional regressions, insufficient validation, and increased developer workload `bug` `model-behavior` `app` 💬1
- [#65804](https://github.com/openai/codex/issues/65804) Feature request: reliable, user-approved Docker access and trusted development environments `enhancement` `sandbox` 💬1
- [#65802](https://github.com/openai/codex/issues/65802) [macOS/iOS] Restore local Codex in Work without splitting chat history `enhancement` `app` `session` 💬1
- [#65801](https://github.com/openai/codex/issues/65801) Windows: ChatGPT Sites publishing fails with “Could not resolve host: git.chatgpt-team.site” `bug` `windows-os` `app` `connectivity` 💬1
- [#65799](https://github.com/openai/codex/issues/65799) Feature request: Predictable, transparent and reproducible project environments in ChatGPT Work `enhancement` `windows-os` `sandbox` `app` 💬1
- [#65794](https://github.com/openai/codex/issues/65794) Account-specific persistent "Selected model is at capacity" (300-360s retry loop) across all models/tiers despite 99% remaining Plus quota `bug` `rate-limits` `app` `connectivity` 💬1
- [#65806](https://github.com/openai/codex/issues/65806) Feedback ID: 99ffd1ad-3cf2-4ffd-b155-e602a78984d9 `bug` `app`
- [#65800](https://github.com/openai/codex/issues/65800) [Windows][ChatGPT Work] Automatic Library save fails at hosted tools/list while manual upload works `bug` `windows-os` `tool-calls` `app`
- [#65796](https://github.com/openai/codex/issues/65796) Let Remote SSH chats use the SSH host's connected browser `enhancement` `app` `browser` `remote`
- [#65795](https://github.com/openai/codex/issues/65795) Codex Remote on iOS repeatedly switches online/offline despite confirmed macOS sleep prevention `bug` `iOS` `connectivity` `remote`

#### 🔒 Closed Issues
- [#32963](https://github.com/openai/codex/issues/32963) [App] Allow agent thread search to include archived tasks
- [#65809](https://github.com/openai/codex/issues/65809) OpenAI Is Destroying Its Own Competitive Advantage — Reverse the Shared Usage Limits and Preserve Separate Chat and Work Modes

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,612 · **Open issues:** 795 · **Last push:** 2h ago

On December 5, 2026, Gemini CLI released version v0.73.0-nightly.20261205.g8ba1fdb29, which includes a significant refactor of the Docker setup to ship a bundled CLI on a clean multi-stage Node 22 runtime, along with updates to workspace dependencies and sandbox runtime pins. The two key merged pull requests during this period were #30601, focusing on the Docker refactor, and #30594, which updates the necessary dependencies. There were no new issues reported in the last 24 hours, indicating a smooth developmental process.

#### 🚀 New Releases
- [v0.73.0-nightly.20261205.g8ba1fdb29](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261205.g8ba1fdb29) Release v0.73.0-nightly.20261205.g8ba1fdb29

#### ✅ Merged PRs
- [#30594](https://github.com/google-gemini/gemini-cli/pull/30594) chore(deps): update workspace dependencies and sandbox runtime pins
- [#30601](https://github.com/google-gemini/gemini-cli/pull/30601) refactor(docker): ship bundled CLI on clean multi-stage Node 22 runtime

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,509 · **Open issues:** 2,199 · **Last push:** 5h ago

On December 5, 2026, GitHub Copilot CLI released two new versions: v1.0.122-1 introduced mandatory sandbox enforcement for allow-all mode and improved browser handling, while v1.0.122-0 enhanced workspace speed with the `workspaceIndependent` setting and introduced a size-based rollover for OpenTelemetry exports. A significant merged PR updated the Debian base in the container. Among new issues, #5675 reported a regression that causes auto-compaction thrashing when the static context is close to the threshold, indicating a potential concern for users upgrading from earlier versions. Overall, the updates emphasize improved functionality and address key user concerns in the latest iteration of the CLI.

#### 🚀 New Releases
- [v1.0.122-1](https://github.com/github/copilot-cli/releases/tag/v1.0.122-1) 1.0.122-1
- [v1.0.122-0](https://github.com/github/copilot-cli/releases/tag/v1.0.122-0) 1.0.122-0
- [v1.0.121](https://github.com/github/copilot-cli/releases/tag/v1.0.121) 1.0.121

#### ✅ Merged PRs
- [#5680](https://github.com/github/copilot-cli/pull/5680) build(deps): bump debian from `a72b443` to `8aa5a7b` in /container

#### 🐛 New Issues
- [#5675](https://github.com/github/copilot-cli/issues/5675) Auto-compaction thrashes when static context (system prompt + tools) is most of the threshold (regression between 1.0.86 and 1.0.108) `triage` 💬1
- [#5674](https://github.com/github/copilot-cli/issues/5674) MCP OAuth discovery ignores the server's configured headers (fails behind an API gateway that requires a key header) `triage`
- [#5673](https://github.com/github/copilot-cli/issues/5673) Session wedged after model retirement: model_switch compaction runs on the retired model and fails with 400 model_not_supported 💬1
- [#5683](https://github.com/github/copilot-cli/issues/5683) Sessions sidebar should restore and show sessions from the repo's git worktrees, not just the launch directory `triage`
- [#5682](https://github.com/github/copilot-cli/issues/5682) GPT and Opus have no knowledge on basic programming topics `triage`
- [#5681](https://github.com/github/copilot-cli/issues/5681) bug report `triage`
- [#5679](https://github.com/github/copilot-cli/issues/5679) [Windows] PowerShell ConstrainedLanguage mode (WDAC/AppLocker): wrapper forces exitCode=1 on every succeeding command ($host.SetShouldExit) and aborts before execution when initScripts are present ($Error.RemoveAt) `triage`
- [#5678](https://github.com/github/copilot-cli/issues/5678) `--add-dir` is ignored for path permissions under `--acp` `triage`
- [#5677](https://github.com/github/copilot-cli/issues/5677) Azure BYOK: Chat Completions sends unsupported max_tokens for GPT-5.1, Sol 6.1; Responses works (1.0.105, 1.0.120) `triage`
- [#5676](https://github.com/github/copilot-cli/issues/5676) Allow a custom redirect path for MCP OAuth with dynamic client registration `triage`
- [#5672](https://github.com/github/copilot-cli/issues/5672) Still reproduces in 1.0.120: memory spike / `auth_change` telemetry-consent loop when opening an AHP-hosted session (follow-up to #5577) `triage`

#### 🔒 Closed Issues
- [#4907](https://github.com/github/copilot-cli/issues/4907) Periodic MCP reconnect notifications flood conversation history, even while the session is idle
- [#5034](https://github.com/github/copilot-cli/issues/5034) Add setting to hide verbose MCP status notifications
- [#2129](https://github.com/github/copilot-cli/issues/2129) Loop / Scheduled commands to allow long-running tasks
- [#5673](https://github.com/github/copilot-cli/issues/5673) Session wedged after model retirement: model_switch compaction runs on the retired model and fails with 400 model_not_supported
- [#4324](https://github.com/github/copilot-cli/issues/4324) Copilot CLI loses todos and edits the wrong plan after forked
- [#5087](https://github.com/github/copilot-cli/issues/5087) The ask_user single-select field looks nearly identical to the multi-select field

### OpenCode (`anomalyco/opencode`)

**Stars:** 231,084 · **Open issues:** 4,129 · **Last push:** <1h ago

On December 5, 2026, OpenCode released version 2.4.5, which introduces significant enhancements including the ability for MCP servers to maintain tool availability during dropped connections and a new question user interface for the desktop application. Key merged updates include a refactor of the CodeModeTool to streamline resume and discard processes, while several critical fixes address issues like rejected handoffs and improvements in polling responsiveness. Notably, a new bug was reported concerning the web UI, where pressing Ctrl with Caps Lock active triggers unintended shortcut behaviors.

#### 🚀 New Releases
- [v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5) v2.4.5

#### ✅ Merged PRs
- [#68402](https://github.com/anomalyco/opencode/pull/68402) refactor(core): encapsulate CodeModeTool resume/discard and break handoff cycle
- [#68401](https://github.com/anomalyco/opencode/pull/68401) fix(core): replace agent script polling, tighten fetch response tracking, and stop waking dead workers
- [#68400](https://github.com/anomalyco/opencode/pull/68400) fix(core): fix handoff rejection, failed-handoff settlement, and cancelled job cleanup
- [#68396](https://github.com/anomalyco/opencode/pull/68396) chore(release): v2.4.5
- [#68395](https://github.com/anomalyco/opencode/pull/68395) feat(tui): add setting to hide prompt shortcut hints
- [#68394](https://github.com/anomalyco/opencode/pull/68394) fix(cli): report goal changes to ACP clients
- [#68399](https://github.com/anomalyco/opencode/pull/68399) fix(core): keep Bun.gc out of the workerd bundle
- [#67274](https://github.com/anomalyco/opencode/pull/67274) fix(app): correct Korean mistranslations and unify terms
- [#68386](https://github.com/anomalyco/opencode/pull/68386) fix(core): refuse to suspend a Code Mode script holding an unconsumed fetch response
- [#68382](https://github.com/anomalyco/opencode/pull/68382) fix(core): wake idle sessions when a backgrounded Code Mode script fails to resume
- [#68385](https://github.com/anomalyco/opencode/pull/68385) fix(core): wait for a resumed agent() child's background jobs before closing it
- [#68390](https://github.com/anomalyco/opencode/pull/68390) fix(core): classify stored media by its bare MIME type
- [#68387](https://github.com/anomalyco/opencode/pull/68387) fix(core): prevent deadlock when stopping a Code Mode job inside a child agent

#### 🐛 New Issues
- [#68312](https://github.com/anomalyco/opencode/issues/68312) Bug: Reverting a prompt automatically pastes clipboard contents (sometimes multiple times) `type/feature` `area/tui` `version/v2` `platform/windows` 💬6
- [#68237](https://github.com/anomalyco/opencode/issues/68237) [Bug]: Web UI: Pressing Ctrl+<key> with Caps Lock active triggers Ctrl+Shift+<key> shortcuts `type/bug` `area/web` `version/v2` `platform/windows` 💬5
- [#68376](https://github.com/anomalyco/opencode/issues/68376) provider: subq requests fail with 400 validation_error input/N/output after tool results `triaging` `type/bug` `area/providers` `inference/free-tier` 💬4
- [#68419](https://github.com/anomalyco/opencode/issues/68419) desktop: benign ResizeObserver warning is logged as an error in production builds `type/bug` `area/desktop` `version/v2` `platform/windows` 💬3
- [#68417](https://github.com/anomalyco/opencode/issues/68417) desktop: request queue stall logs print [object Object] instead of the snapshot `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#68403](https://github.com/anomalyco/opencode/issues/68403) tui: queued theme saves replay superseded previews after the final pick `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#68346](https://github.com/anomalyco/opencode/issues/68346) [Bug] Session becomes permanently stuck when an image in history fails against a non-vision model `triaging` `type/bug` `area/providers` `version/v2` 💬2
- [#68349](https://github.com/anomalyco/opencode/issues/68349) Text-only models receive MCP tool images with an uppercase MIME type `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#68359](https://github.com/anomalyco/opencode/issues/68359) MCP PDF tool results fail when the MIME type has a parameter `type/bug` `status/repro-simulated` `area/mcp` `version/v2` 💬2
- [#68364](https://github.com/anomalyco/opencode/issues/68364) cli: opencode models <provider> filter from v1 is rejected in v2 ("Unexpected positional argument") `type/feature` `area/cli` `version/v2` `platform/macos` 💬2
- [#68418](https://github.com/anomalyco/opencode/issues/68418) core: glob and find report access denied errors for protected paths on Windows `triaging` `type/bug` `area/core` `version/v2` 💬1
- [#68404](https://github.com/anomalyco/opencode/issues/68404) 希望增加快速定位提示词列表功能 `type/feature` 💬1
- [#68372](https://github.com/anomalyco/opencode/issues/68372) ACP clients never learn about goal state changes (activated/paused/cleared) `type/feature` `area/ide-acp` `version/v2` `platform/macos` 💬1
- [#68398](https://github.com/anomalyco/opencode/issues/68398) workerd SDK bundle references Bun.gc, failing check-test `reproduced` 💬1
- [#68366](https://github.com/anomalyco/opencode/issues/68366) Filed in wrong repository `area/sessions-storage` 💬1
- [#68365](https://github.com/anomalyco/opencode/issues/68365) [FEATURE]: Host-owned private operations on a captured managed MCP connection `type/feature` `area/plugins` `version/v2` 💬1
- [#68424](https://github.com/anomalyco/opencode/issues/68424) desktop: dragging a folder into composer fails with "Request failed" `type/bug` `area/desktop` `version/v2` `platform/macos`

#### 🔒 Closed Issues
- [#54037](https://github.com/anomalyco/opencode/issues/54037) Markdown strikethrough (~~text~~) not rendered despite terminal support (Konsole)
- [#68376](https://github.com/anomalyco/opencode/issues/68376) provider: subq requests fail with 400 validation_error input/N/output after tool results
- [#68419](https://github.com/anomalyco/opencode/issues/68419) desktop: benign ResizeObserver warning is logged as an error in production builds
- [#54565](https://github.com/anomalyco/opencode/issues/54565) tui: unreadable rendering over SSH (macOS → Linux) on 2.0.26
- [#54295](https://github.com/anomalyco/opencode/issues/54295) app: every server event walks the whole directory store, so parallel sessions multiply main-thread work
- [#53609](https://github.com/anomalyco/opencode/issues/53609) [FEATURE]: Setting to hide the tab agents / ctrl+p commands hints under the prompt
- [#68346](https://github.com/anomalyco/opencode/issues/68346) [Bug] Session becomes permanently stuck when an image in history fails against a non-vision model
- [#68349](https://github.com/anomalyco/opencode/issues/68349) Text-only models receive MCP tool images with an uppercase MIME type
- [#68023](https://github.com/anomalyco/opencode/issues/68023) client: unrelated events can overflow an RPC event subscription
- [#68359](https://github.com/anomalyco/opencode/issues/68359) MCP PDF tool results fail when the MIME type has a parameter
- [#54540](https://github.com/anomalyco/opencode/issues/54540) Desktop: clicking a conversation file link outside the workspace always fails to load
- [#68404](https://github.com/anomalyco/opencode/issues/68404) 希望增加快速定位提示词列表功能
- [#68372](https://github.com/anomalyco/opencode/issues/68372) ACP clients never learn about goal state changes (activated/paused/cleared)
- [#68398](https://github.com/anomalyco/opencode/issues/68398) workerd SDK bundle references Bun.gc, failing check-test
- [#68366](https://github.com/anomalyco/opencode/issues/68366) Filed in wrong repository

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,119 · **Open issues:** 2,610 · **Last push:** <1h ago

On December 4, 2026, Qwen Code released version v0.29.4-nightly.20261204.dc0f3308, which marked the implementation of the Rust session scanner design and addressed a managed-agent issue related to activation lease renewal. Significant merged features included support for approvalMode in extension subagents (#19176), enhancements to Managed Agent's work poll (#19194), and performance improvements for the web shell and agent server. Notably, the newly reported issue #19159 focuses on performance follow-ups related to CI linting and static analysis, suggesting ongoing enhancements in code quality processes.

#### 🚀 New Releases
- [v0.29.4-nightly.20261204.dc0f3308](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4-nightly.20261204.dc0f3308) Release v0.29.4-nightly.20261204.dc0f3308

#### ✅ Merged PRs
- [#19176](https://github.com/QwenLM/qwen-code/pull/19176) feat(managed-agent): support approvalMode for extension subagents
- [#19189](https://github.com/QwenLM/qwen-code/pull/19189) docs(e2e): move hosted shell guide out of root
- [#19204](https://github.com/QwenLM/qwen-code/pull/19204) fix(managed-agent-server): register HarnessRules in verification test contexts
- [#19206](https://github.com/QwenLM/qwen-code/pull/19206) fix(build): keep Rust helper sources out of the published package
- [#19155](https://github.com/QwenLM/qwen-code/pull/19155) perf(serve,web-shell): batch autofix-pr watch polling and deduplicate shared clones
- [#19194](https://github.com/QwenLM/qwen-code/pull/19194) perf(managed-agent): keep the Harness work poll open over claims already loading
- [#19173](https://github.com/QwenLM/qwen-code/pull/19173) feat(managed-agent): support policy-gated MCP trust in extension packages
- [#19196](https://github.com/QwenLM/qwen-code/pull/19196) feat(kubernetes): expose the Harness resident Session limit in the chart

#### 🐛 New Issues
- [#19159](https://github.com/QwenLM/qwen-code/issues/19159) perf(ci): Lint & Static follow-ups from #18991 (helper tests, Prettier/oxfmt, shellcheck, incremental test) `type/feature-request` `category/performance` `scope/ci-cd` `type/enhancement` 💬4
- [#19175](https://github.com/QwenLM/qwen-code/issues/19175) Managed external Workspace Skill missing endpoint configuration; verify host settings handoff `priority/P2` `type/bug` `category/platform` `scope/extensions` 💬4
- [#19211](https://github.com/QwenLM/qwen-code/issues/19211) Follow-up: overload copy guard expansion deferred from #19134 (round-4 convergence) `priority/P3` `category/development` `scope/testing` 💬3
- [#19192](https://github.com/QwenLM/qwen-code/issues/19192) WebShell marks a shell tool as failed when approval resolves before the tool result `priority/P1` `type/bug` `category/ui` `scope/components` 💬3
- [#19208](https://github.com/QwenLM/qwen-code/issues/19208) Release Failed for v0.29.4-nightly.20261204.cd7089c4 on 2026-12-04 `type/bug` `status/ready-for-agent` `autofix/approved` 💬2
- [#19165](https://github.com/QwenLM/qwen-code/issues/19165) Support approvalMode for Managed Agent extension subagents `type/feature-request` `category/core` `scope/extensions` `managed-agent-server` 💬2
- [#19200](https://github.com/QwenLM/qwen-code/issues/19200) chore(core): follow-ups from PR #19167 (unexport internal session-search helpers and deduplicate scanner resolution) `priority/P3` `category/core` `type/enhancement` `status/ready-for-agent` 💬2
- [#19157](https://github.com/QwenLM/qwen-code/issues/19157) Support Skill allowedTools in Managed Agent `priority/P2` `type/feature-request` `category/integration` `scope/extensions` 💬2
- [#19188](https://github.com/QwenLM/qwen-code/issues/19188) perf(managed-agent): Hosted Harness work-pull concurrency and latency fixes `priority/P2` `category/performance` `scope/latency` `type/enhancement` 💬2
- [#19151](https://github.com/QwenLM/qwen-code/issues/19151) ECS runner fleet is stale: the qwen update failed `type/bug` `scope/ci-cd` 💬2
- [#19205](https://github.com/QwenLM/qwen-code/issues/19205) Main CI failed: tui-parity — installed/npm-opentui.test.ts [ installed/npm-opentui.test.ts ] `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#14724](https://github.com/QwenLM/qwen-code/issues/14724) Main CI failed: Managed Agent gate — no test identified (latest: 2026-11-21)
- [#18342](https://github.com/QwenLM/qwen-code/issues/18342) Main CI failed: E2E Tests — no test identified (latest: 2026-12-05)
- [#18264](https://github.com/QwenLM/qwen-code/issues/18264) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-04)
- [#16672](https://github.com/QwenLM/qwen-code/issues/16672) Main CI failed: Managed Agent gate — HostedExtensionsIT.publishedExtensionsSurviveHarnessReplacementCancellationAndCloseOnMySql (+11 more)
- [#18269](https://github.com/QwenLM/qwen-code/issues/18269) Main CI failed: Managed Agent gate — HostedHookCancelFaultGatesIT.fg13dDeleteDrainsHeldAsyncHookThenRunsSessionEndAndSessionDeleteOnceOnMySql (+35 more)
- [#14104](https://github.com/QwenLM/qwen-code/issues/14104) Main CI failed: SDK Java — HostedShellLifecycleRecoveryIT.publicDeletionRecoversOriginalResources(String)[1] (+3 more)
- [#18781](https://github.com/QwenLM/qwen-code/issues/18781) Main CI failed: Managed Agent gate — SessionRecoveryInitialStateTest.withdrawingAnAttemptAndCancellingCannotHideALostBoundJournal(boolean)[1] (+46 more)
- [#16091](https://github.com/QwenLM/qwen-code/issues/16091) Main CI failed: Qwen Code CI — src/utils/bun-pty.node-bun.test.ts > … > 'node': 300 no-gap toggles during a 5000-line flood stay byte-exact (+1 more)
- [#18352](https://github.com/QwenLM/qwen-code/issues/18352) Main CI failed: Managed Agent gate — JdbcRuntimeBrokerMySqlIT.repositoriesPreserveTheirContractsOnMySql (+58 more)
- [#18350](https://github.com/QwenLM/qwen-code/issues/18350) Main CI failed: Managed Agent gate — HostedWorkflowFaultGatesIT.fg10aDigestIntegrityHoldsAcrossTamperAndFractionalArgsOnMySql (+158 more)
- [#19040](https://github.com/QwenLM/qwen-code/issues/19040) Main CI failed: Managed Agent gate — EventTransportMultiNodeGate.theFleetRollsTheFlagBackAndForth (+157 more)
- [#16191](https://github.com/QwenLM/qwen-code/issues/16191) Main CI failed: Qwen Code CI — daemon/session/DaemonSessionProvider.test.tsx > … > does NOT stop reconnect on session_closed with reason "la… (+93 more)
- [#13471](https://github.com/QwenLM/qwen-code/issues/13471) Main CI failed: SDK Java — no test identified (latest: 2026-11-20)
- [#18913](https://github.com/QwenLM/qwen-code/issues/18913) Web Shell: live sessions with transcript >256 MiB stuck at 'Preview unavailable · Retry preview' forever — paged transcript read 413s (transcript_too_large)
- [#19131](https://github.com/QwenLM/qwen-code/issues/19131) ci: every pull_request_target workflow fails at startup repo-wide, blocking all automated review and approval
- [#13953](https://github.com/QwenLM/qwen-code/issues/13953) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.test.ts > … > reports an aborted live turn as cancelled after a Java-style c… (+1 more)
- [#16521](https://github.com/QwenLM/qwen-code/issues/16521) Main CI failed: SDK Java — HostedWorkspaceToolTurnIT.recordsLatencyWithDelayedRuntimeProvisioning (+2 more)
- [#18027](https://github.com/QwenLM/qwen-code/issues/18027) deflake: integration-tests/interactive/tui-agent-loop-parity.test.ts › Ink TUI agent loop parity (experimental.unifiedAgentLoop) > a teammate report that starts a teammate turn
- [#18464](https://github.com/QwenLM/qwen-code/issues/18464) Main CI failed: Desktop Checks — Desktop Checks > … > Initialize containers
- [#14753](https://github.com/QwenLM/qwen-code/issues/14753) Main CI failed: SDK Java — EventTransportBrokerGate.thePostCommitPathDoesNotRegress (Mockito WrongTypeOfReturnValue)
- [#19165](https://github.com/QwenLM/qwen-code/issues/19165) Support approvalMode for Managed Agent extension subagents
- [#19157](https://github.com/QwenLM/qwen-code/issues/19157) Support Skill allowedTools in Managed Agent
- [#19151](https://github.com/QwenLM/qwen-code/issues/19151) ECS runner fleet is stale: the qwen update failed
- [#15722](https://github.com/QwenLM/qwen-code/issues/15722) Main CI failed: Managed Agent gate — HostedHarnessPoolClientTest.explicitTlsContextAuthenticatesPeerAndKeepsHostnameVerification(Path)
- [#18396](https://github.com/QwenLM/qwen-code/issues/18396) Main CI failed: SDK Java — JdbcRuntimeBrokerMySqlIT.repositoriesPreserveTheirContractsOnMySql (+20 more)
- [#16671](https://github.com/QwenLM/qwen-code/issues/16671) Main CI failed: Managed Agent gate — LocalProcessExecutorTest.readerRejectionSpawnsNothingAndCapacityRecovers
- [#16552](https://github.com/QwenLM/qwen-code/issues/16552) Main CI failed: Qwen Code CI — src/serve/hosted-user-question.test.ts > handles the original question ('yolo', 'hosted-workspace-shell/1', r…
- [#16678](https://github.com/QwenLM/qwen-code/issues/16678) Main CI failed: SDK Java — SurfaceAdmissionAcceptanceTest.belowReadAndBelowFamilyProbesFollowTheRuleClass(SurfaceRegistry)[2] (+13 more)
- [#17755](https://github.com/QwenLM/qwen-code/issues/17755) Main CI failed: Qwen Code CI — src/serve/server.test.ts > … > clamps the pairing listener independently of the primary listener
- [#16709](https://github.com/QwenLM/qwen-code/issues/16709) Main CI failed: Qwen Code CI — src/serve/managed-runtime-tool-v3-routes.test.ts > … > keeps sealed bytes without admitting an unreceipted re…
- [#18387](https://github.com/QwenLM/qwen-code/issues/18387) Main CI failed: SDK Java — HostedWorkflowFaultGatesIT.fg10aDigestIntegrityHoldsAcrossTamperAndFractionalArgsOnMySql (+158 more)
- [#19087](https://github.com/QwenLM/qwen-code/issues/19087) Main CI failed: Managed Agent gate — HostedMcpStreamGapIT.configurationReplacementDuringTheHeldCallKeepsTheStreamOnMySql (+158 more)
- [#19132](https://github.com/QwenLM/qwen-code/issues/19132) Main CI failed: SDK Java — EventTransportMultiNodeGate.theFleetRollsTheFlagBackAndForth (+4 more)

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

**Stars:** 395,659 · **Open issues:** 9,739 · **Last push:** <1h ago

OpenClaw has released version 2026.12.3, introducing enhanced plugin install safety, ensuring that plugins interrupted during installation cannot load until approved, alongside improved messaging access rules for WhatsApp and Matrix. In addition, the beta version 2026.12.6-beta.1 debuted, featuring a new capability to share sessions without compromising access to all content and a redesigned chat interface for iPhone users. Significant fixes were also merged, including resolving issues with the failure-route notices, chat command visibility, and ensuring uninterrupted Gateway connections after certificate rollbacks. Notably, a critical bug regarding the update failure with package-doctor (issue #212040) has emerged, affecting several users.

#### 🚀 New Releases
- [v2026.12.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3) openclaw 2026.12.3
- [v2026.12.6-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1) openclaw 2026.12.6-beta.1

#### ✅ Merged PRs
- [#212807](https://github.com/openclaw/openclaw/pull/212807) fix(x): keep failure-route notices text only
- [#212841](https://github.com/openclaw/openclaw/pull/212841) fix: show Cursor bundle commands in chat
- [#212853](https://github.com/openclaw/openclaw/pull/212853) fix(usage): sum only report rows of the current rollup version
- [#212787](https://github.com/openclaw/openclaw/pull/212787) fix: use refreshed ClawRouter offers on the next turn
- [#212796](https://github.com/openclaw/openclaw/pull/212796) fix(sandbox): keep the run session's sandbox grant in queued delivery and reply tool authority
- [#212838](https://github.com/openclaw/openclaw/pull/212838) fix: show unpriced usage instead of a zero cost per minute
- [#212785](https://github.com/openclaw/openclaw/pull/212785) fix: let updates from 2026.9.9 finish while the updater has the state database open
- [#212855](https://github.com/openclaw/openclaw/pull/212855) refactor: share reply-accounting test database setup
- [#212843](https://github.com/openclaw/openclaw/pull/212843) fix: let a Claude child see a screenshot sent while its parent is working
- [#212803](https://github.com/openclaw/openclaw/pull/212803) fix(browser): keep node pins on the selected computer
- [#211851](https://github.com/openclaw/openclaw/pull/211851) fix(qwen): preserve low reasoning across wire aliases
- [#212766](https://github.com/openclaw/openclaw/pull/212766) fix: detect dependency growth in Control UI size checks
- [#209923](https://github.com/openclaw/openclaw/pull/209923) fix(deps): update cross-spawn to 7.1.2 for Windows batch files
- [#212837](https://github.com/openclaw/openclaw/pull/212837) fix: keep Gateway connections working after an expired certificate rollback
- [#212822](https://github.com/openclaw/openclaw/pull/212822) fix: let users search one chat as soon as startup reads open
- [#212773](https://github.com/openclaw/openclaw/pull/212773) fix: show chat Find matches deep inside a long message
- [#212847](https://github.com/openclaw/openclaw/pull/212847) chore(ui): refresh control ui locales
- [#212824](https://github.com/openclaw/openclaw/pull/212824) improve: cut transcript copying before model requests
- [#212825](https://github.com/openclaw/openclaw/pull/212825) fix: keep my background command result when the Gateway restarts
- [#210399](https://github.com/openclaw/openclaw/pull/210399) fix(ci): give live runtime QA time for restart checks and reporting
- [#212699](https://github.com/openclaw/openclaw/pull/212699) fix: load fewer repeated tool labels when opening chat
- [#212816](https://github.com/openclaw/openclaw/pull/212816) fix(voice-call): keep the placing caller's required sandbox on a call's turns
- [#212756](https://github.com/openclaw/openclaw/pull/212756) fix: open the full message when chat search selects a clipped preview
- [#212741](https://github.com/openclaw/openclaw/pull/212741) fix: show the matching chat line after a long token in PostgreSQL search
- [#212382](https://github.com/openclaw/openclaw/pull/212382) fix: keep collector follow-up errors actionable
- [#212789](https://github.com/openclaw/openclaw/pull/212789) fix: unblock Windows repairs after an older Gateway exits
- [#212829](https://github.com/openclaw/openclaw/pull/212829) improve(gateway): reduce CPU and allocation during outgoing-media cleanup
- [#212755](https://github.com/openclaw/openclaw/pull/212755) refactor: reuse Git setup in managed worktree tests
- [#212783](https://github.com/openclaw/openclaw/pull/212783) fix: keep WhatsApp group history when a mention cannot be queued
- [#212809](https://github.com/openclaw/openclaw/pull/212809) fix: check the installed Gateway port after restart
- [#212775](https://github.com/openclaw/openclaw/pull/212775) fix(agents): derive Codex and Copilot affordances from callable tools
- [#212677](https://github.com/openclaw/openclaw/pull/212677) chore(i18n): refresh native locales
- [#212746](https://github.com/openclaw/openclaw/pull/212746) fix: keep older chat search results openable after a daily reset
- [#212656](https://github.com/openclaw/openclaw/pull/212656) fix: name waiting work and keep old failures off the progress card
- [#212760](https://github.com/openclaw/openclaw/pull/212760) fix: compare tarball extraction paths correctly on Windows
- [#212806](https://github.com/openclaw/openclaw/pull/212806) fix: paste multiline input unchanged into SSH sandboxes
- [#212770](https://github.com/openclaw/openclaw/pull/212770) chore(ui): refresh control ui locales
- [#212769](https://github.com/openclaw/openclaw/pull/212769) fix: show paused stream watchers as stopped after retries run out
- [#212782](https://github.com/openclaw/openclaw/pull/212782) fix(ui): keep the plugin consent button still while the dialog opens
- [#212729](https://github.com/openclaw/openclaw/pull/212729) fix: show which model described an image
- [#212767](https://github.com/openclaw/openclaw/pull/212767) fix: keep stopped one-shot automations from becoming overdue
- [#212442](https://github.com/openclaw/openclaw/pull/212442) fix: let nodes pair with direct LAN gateways on ports 443 and 80
- [#212788](https://github.com/openclaw/openclaw/pull/212788) improve: speed up transcript recall in large session rosters
- [#212781](https://github.com/openclaw/openclaw/pull/212781) fix(update): regenerate the launcher config asset after the dashboard help change
- [#212780](https://github.com/openclaw/openclaw/pull/212780) fix: check both New Session discovery reads after client replacement
- [#212759](https://github.com/openclaw/openclaw/pull/212759) fix: await the Talk page in read-only settings tests
- [#212786](https://github.com/openclaw/openclaw/pull/212786) fix(voice-call): take a tool-created call's session from the invoking session, not tool arguments
- [#209905](https://github.com/openclaw/openclaw/pull/209905) feat(ios): pull past the end of a chat to open Sessions
- [#212706](https://github.com/openclaw/openclaw/pull/212706) fix: count the tools Code Mode runs in Usage, not just exec
- [#212602](https://github.com/openclaw/openclaw/pull/212602) fix: show the plugin’s rewritten failure message in web chat
- [#212317](https://github.com/openclaw/openclaw/pull/212317) fix(macos): keep Browser Control off when a reload overlaps the save
- [#212664](https://github.com/openclaw/openclaw/pull/212664) fix: show the latest reasoning after tool rows in Discord progress drafts
- [#212728](https://github.com/openclaw/openclaw/pull/212728) fix(tui): keep unsent drafts in their original chat
- [#212593](https://github.com/openclaw/openclaw/pull/212593) fix(ios): keep newly pinned chats visible after a partial refresh
- [#212675](https://github.com/openclaw/openclaw/pull/212675) fix: let accepted system events send after the CLI exits
- [#212648](https://github.com/openclaw/openclaw/pull/212648) fix: offer recovery after a failed interactive release update
- [#211634](https://github.com/openclaw/openclaw/pull/211634) fix: tell agents that an empty chat search can miss deleted conversations
- [#212771](https://github.com/openclaw/openclaw/pull/212771) perf(usage): keep session selections on the summed overview
- [#211652](https://github.com/openclaw/openclaw/pull/211652) improve: avoid grouping chat models twice in the picker
- [#212691](https://github.com/openclaw/openclaw/pull/212691) fix: explain missing npm before a Gateway update starts
- [#212757](https://github.com/openclaw/openclaw/pull/212757) fix: transcribe M4A recordings with a trailing index in Deepgram Flux
- [#212589](https://github.com/openclaw/openclaw/pull/212589) fix: stop saving WhatsApp media from groups outside the groups allowlist
- [#212590](https://github.com/openclaw/openclaw/pull/212590) fix: show log text in openclaw logs without letting it control your terminal
- [#211305](https://github.com/openclaw/openclaw/pull/211305) perf(ios): skip appearance reads for log level changes
- [#211295](https://github.com/openclaw/openclaw/pull/211295) improve(ios): refresh Files once when returning to the app
- [#212726](https://github.com/openclaw/openclaw/pull/212726) refactor(auto-reply): fix the runtime policy key once per reply turn
- [#211173](https://github.com/openclaw/openclaw/pull/211173) fix(macos): keep videos playable in browser tabs
- [#212597](https://github.com/openclaw/openclaw/pull/212597) fix: apply tool result middleware to MCP and client results called from scripts
- [#212737](https://github.com/openclaw/openclaw/pull/212737) fix(acp): finish replies after reconnecting during a tool call
- [#212731](https://github.com/openclaw/openclaw/pull/212731) fix(gateway): keep sessions that require a sandbox off paired devices
- [#212683](https://github.com/openclaw/openclaw/pull/212683) fix: keep the Gateway responsive while sandbox commands stage their environment
- [#211287](https://github.com/openclaw/openclaw/pull/211287) fix: match Talk text and number fields to other settings
- [#211412](https://github.com/openclaw/openclaw/pull/211412) fix: highlight undelivered automation results in run history
- [#209989](https://github.com/openclaw/openclaw/pull/209989) fix(cli): show valid indices for out-of-range config reads
- [#209978](https://github.com/openclaw/openclaw/pull/209978) fix: make dashboard help describe what opens
- [#209933](https://github.com/openclaw/openclaw/pull/209933) fix(browser): explain why a managed browser cannot start
- [#209904](https://github.com/openclaw/openclaw/pull/209904) fix: print the config schema when configuration is malformed
- [#208802](https://github.com/openclaw/openclaw/pull/208802) fix: show a working recovery path for malformed config files
- [#211409](https://github.com/openclaw/openclaw/pull/211409) fix(templates): name the conflicting MCP server during import
- [#212705](https://github.com/openclaw/openclaw/pull/212705) fix: keep the Gateway responsive during bundled plugin activation
- [#211421](https://github.com/openclaw/openclaw/pull/211421) fix: show which card Workboard is waiting for
- [#211415](https://github.com/openclaw/openclaw/pull/211415) fix: label plugins that need setup in search results
- [#212434](https://github.com/openclaw/openclaw/pull/212434) fix: continue the original task after a chat moves into a project
- [#211685](https://github.com/openclaw/openclaw/pull/211685) fix: stop retrying models that run out of memory
- [#212322](https://github.com/openclaw/openclaw/pull/212322) fix: edit your automations from any chat
- [#212749](https://github.com/openclaw/openclaw/pull/212749) perf(usage): sort the summed overview table in SQL
- [#212743](https://github.com/openclaw/openclaw/pull/212743) fix: target the wizard confirmation in the Control UI E2E
- [#212333](https://github.com/openclaw/openclaw/pull/212333) docs: clarify which onboarding choices accept custom provider flags
- [#212441](https://github.com/openclaw/openclaw/pull/212441) docs(llama-cpp): name the flag to check for missing tools
- [#212704](https://github.com/openclaw/openclaw/pull/212704) fix: keep durable command logs while a child is still writing
- [#212623](https://github.com/openclaw/openclaw/pull/212623) fix(ui): recover tool cards and pages after proxy sign-in expires
- [#212742](https://github.com/openclaw/openclaw/pull/212742) refactor: share SQLite reader test data setup
- [#212740](https://github.com/openclaw/openclaw/pull/212740) fix: report when Active Memory trigger lookup times out
- [#212454](https://github.com/openclaw/openclaw/pull/212454) docs: clarify minimum context limits for local models
- [#212390](https://github.com/openclaw/openclaw/pull/212390) fix: keep doctor from flagging intentional small-context output caps
- [#212733](https://github.com/openclaw/openclaw/pull/212733) fix: keep Gateway connections working until a renewed TLS certificate becomes valid
- [#212727](https://github.com/openclaw/openclaw/pull/212727) fix(auto-reply): carry an automation owner's required sandbox into existing target sessions
- [#212393](https://github.com/openclaw/openclaw/pull/212393) fix: let Side chat use the primary model on local-only setups
- [#212339](https://github.com/openclaw/openclaw/pull/212339) fix: show explicit no-auth providers correctly in model status
- [#212735](https://github.com/openclaw/openclaw/pull/212735) fix: test Code Mode recovery after QuickJS runs out of memory
- [#212417](https://github.com/openclaw/openclaw/pull/212417) fix(memory): warn when LM Studio ignores requested embedding dimensions
- [#212732](https://github.com/openclaw/openclaw/pull/212732) fix: keep slow first deliveries from flaking the streamed media recovery test
- [#212395](https://github.com/openclaw/openclaw/pull/212395) docs: load an LM Studio model before setup
- [#212440](https://github.com/openclaw/openclaw/pull/212440) fix: preserve tool history for strict message-key models
- [#212730](https://github.com/openclaw/openclaw/pull/212730) fix: make Home and End move the cursor in Bash prompts
- [#212388](https://github.com/openclaw/openclaw/pull/212388) fix: discover vLLM and SGLang models with configured headers
- [#212423](https://github.com/openclaw/openclaw/pull/212423) fix: stop blaming missing auth for unknown vLLM models
- [#212420](https://github.com/openclaw/openclaw/pull/212420) fix: preserve reasoning support when setting up vLLM and SGLang
- [#212724](https://github.com/openclaw/openclaw/pull/212724) fix(gateway): admit a sessions.create initial turn in an existing session like chat.send
- [#212710](https://github.com/openclaw/openclaw/pull/212710) fix: isolate backup discovery tests from concurrent cleanup
- [#212709](https://github.com/openclaw/openclaw/pull/212709) fix: isolate cached archives in the plugin npm release test
- [#212231](https://github.com/openclaw/openclaw/pull/212231) fix(tools): report refused tool calls as refused across MCP, Codex and tool rewraps
- [#212426](https://github.com/openclaw/openclaw/pull/212426) fix(memory): use the agent's embedding provider defaults
- [#212692](https://github.com/openclaw/openclaw/pull/212692) fix: report systemd exits for externally supervised gateways
- [#201941](https://github.com/openclaw/openclaw/pull/201941) feat: add llmman to the Models account picker
- [#212558](https://github.com/openclaw/openclaw/pull/212558) fix(update): serialize app release publication
- [#212689](https://github.com/openclaw/openclaw/pull/212689) fix: clear the unused invite placeholder export from dependency checks
- [#212534](https://github.com/openclaw/openclaw/pull/212534) fix: let sessions open while their shared database is first created
- [#212394](https://github.com/openclaw/openclaw/pull/212394) docs: explain when model text runs tools
- [#212666](https://github.com/openclaw/openclaw/pull/212666) perf(usage): sum the unfiltered overview in SQL
- [#212701](https://github.com/openclaw/openclaw/pull/212701) fix: keep the Gateway responsive during workspace writes
- [#212700](https://github.com/openclaw/openclaw/pull/212700) fix: restore environment listing in the Gateway artifact test
- [#212702](https://github.com/openclaw/openclaw/pull/212702) fix(tlon): keep empty incoming code blocks empty
- [#211795](https://github.com/openclaw/openclaw/pull/211795) fix: report memory indexing failures instead of success
- [#212580](https://github.com/openclaw/openclaw/pull/212580) fix: let ready devices start while cloud discovery loads
- [#212715](https://github.com/openclaw/openclaw/pull/212715) chore(ui): refresh control ui locales
- [#212676](https://github.com/openclaw/openclaw/pull/212676) fix: rerun failed one-shot automations when re-enabled
- [#212651](https://github.com/openclaw/openclaw/pull/212651) fix: show which account answered a gateway model check
- [#212696](https://github.com/openclaw/openclaw/pull/212696) fix: keep sandbox directory checks from blocking the Gateway
- [#212662](https://github.com/openclaw/openclaw/pull/212662) fix: explain when a Gateway service drop-in cannot enable agent command isolation
- [#212650](https://github.com/openclaw/openclaw/pull/212650) fix(cli): let top-level agent scripts start sessions and hand off work again
- [#212618](https://github.com/openclaw/openclaw/pull/212618) fix: reject missing cloud runtime targets before allocation
- [#211804](https://github.com/openclaw/openclaw/pull/211804) fix: count visible child execution in sidebar owner totals
- [#212357](https://github.com/openclaw/openclaw/pull/212357) fix(qa): exclude incomplete turns from token comparisons
- [#212669](https://github.com/openclaw/openclaw/pull/212669) fix(update): redact before cutting, plugin advice, live rollback version, restart phase
- [#212634](https://github.com/openclaw/openclaw/pull/212634) fix: keep Quick Chat drafts from going to a new default agent after a restart
- [#212686](https://github.com/openclaw/openclaw/pull/212686) refactor: share setup across process diagnostics tests
- [#212672](https://github.com/openclaw/openclaw/pull/212672) fix(google): keep Code Mode stable from the first turn
- [#212598](https://github.com/openclaw/openclaw/pull/212598) fix: settle reclaim after confirmed cloud device destruction
- [#212521](https://github.com/openclaw/openclaw/pull/212521) fix(discord): identify rejected message fields
- [#212641](https://github.com/openclaw/openclaw/pull/212641) fix(agents): decide the sandbox execution grant from the run session
- [#212642](https://github.com/openclaw/openclaw/pull/212642) fix: explain why a chat run stopped after six minutes without progress
- [#212678](https://github.com/openclaw/openclaw/pull/212678) fix(release): honor frozen cancelled-step waivers
- [#212573](https://github.com/openclaw/openclaw/pull/212573) fix: make remote QR codes redeemable on the target Gateway
- [#211860](https://github.com/openclaw/openclaw/pull/211860) fix: unblock the dependency check after tool warnings changed
- [#212674](https://github.com/openclaw/openclaw/pull/212674) fix: keep global-session turns from blocking the Gateway on directory lookups
- [#212525](https://github.com/openclaw/openclaw/pull/212525) fix: keep unrelated approvals from blocking paired-node commands
- [#212605](https://github.com/openclaw/openclaw/pull/212605) fix: skip unsupported service refreshes when reinstalling a stopped Gateway
- [#212653](https://github.com/openclaw/openclaw/pull/212653) fix: stop running work when first ID membership reduces access
- [#212670](https://github.com/openclaw/openclaw/pull/212670) fix: honor the language chosen for a single Deepgram transcription
- [#210133](https://github.com/openclaw/openclaw/pull/210133) fix(exec): keep env dash/dashdash assignments visible to env guards
- [#212625](https://github.com/openclaw/openclaw/pull/212625) fix: keep browser snapshots from returning frames the SSRF policy blocks
- [#212671](https://github.com/openclaw/openclaw/pull/212671) fix: restore the Docker plugin build consistency test
- [#212517](https://github.com/openclaw/openclaw/pull/212517) fix: let populated PostgreSQL agent stores upgrade without a manual stop
- [#212644](https://github.com/openclaw/openclaw/pull/212644) test(gateway): repair red main (dispatch denial text, stale protocol validators)
- [#208554](https://github.com/openclaw/openclaw/pull/208554) fix: read comparison operators correctly in the Mac local voice
- [#212680](https://github.com/openclaw/openclaw/pull/212680) chore(ui): refresh control ui locales
- [#212663](https://github.com/openclaw/openclaw/pull/212663) fix(slack): keep replies under progress cards with the running task
- [#212665](https://github.com/openclaw/openclaw/pull/212665) refactor: share SQLite setup in update status tests
- [#210082](https://github.com/openclaw/openclaw/pull/210082) fix: keep per-sender tool limits in IRC channels that also set tools
- [#212657](https://github.com/openclaw/openclaw/pull/212657) fix(openshell): recover sandbox files that cannot replace a host folder
- [#211765](https://github.com/openclaw/openclaw/pull/211765) fix: explain when local models return only reasoning
- [#212649](https://github.com/openclaw/openclaw/pull/212649) fix: keep plugin writes out of the catalog cold-import check
- [#211705](https://github.com/openclaw/openclaw/pull/211705) fix: reclaim interrupted llama.cpp downloads before setup
- [#212067](https://github.com/openclaw/openclaw/pull/212067) fix: continue Chat Completions turns after unavailable tool errors
- [#212654](https://github.com/openclaw/openclaw/pull/212654) fix: show the invite option when you type a full email after @
- [#212624](https://github.com/openclaw/openclaw/pull/212624) fix: stop bold or italic code showing asterisks inside the code on WhatsApp, Slack and Google Chat
- [#212652](https://github.com/openclaw/openclaw/pull/212652) fix: ask people invited from a mention what to call them
- [#211166](https://github.com/openclaw/openclaw/pull/211166) fix: keep npm installs under the updater’s package-entry budget
- [#212613](https://github.com/openclaw/openclaw/pull/212613) fix: explain missing shell tools in hosted sessions
- [#212630](https://github.com/openclaw/openclaw/pull/212630) fix(agents): keep workspace file preflight off the Gateway thread
- [#212303](https://github.com/openclaw/openclaw/pull/212303) fix: let Run Now retry a local model after its server starts
- [#211800](https://github.com/openclaw/openclaw/pull/211800) fix: migrate to tar 8.0.5 for the December 2026 security advisory batch
- [#212596](https://github.com/openclaw/openclaw/pull/212596) fix(ci): keep npm available in native upgrade tests
- [#212591](https://github.com/openclaw/openclaw/pull/212591) fix: warn when status reaches another setup’s Gateway
- [#212299](https://github.com/openclaw/openclaw/pull/212299) fix(codex): refuse unavailable execution connections before upgrade
- [#212646](https://github.com/openclaw/openclaw/pull/212646) fix(worker): ship the fs-safe copy worker in worker bundles
- [#212658](https://github.com/openclaw/openclaw/pull/212658) chore(ui): refresh control ui locales
- [#212472](https://github.com/openclaw/openclaw/pull/212472) feat(ui): show update history, timing breakdown and a debug report
- [#210122](https://github.com/openclaw/openclaw/pull/210122) fix: keep read-only conversations read-only for the automations they schedule
- [#210098](https://github.com/openclaw/openclaw/pull/210098) fix: stop phone notifications from running with the owner's tool authority
- [#212629](https://github.com/openclaw/openclaw/pull/212629) fix: keep the first screenshot when a Claude agent delegates again
- [#210079](https://github.com/openclaw/openclaw/pull/210079) fix(infra): treat uniq --group as an optional-value flag in the safe-bin validator
- [#212639](https://github.com/openclaw/openclaw/pull/212639) fix: reuse MCP declarations across Code Mode execs
- [#212632](https://github.com/openclaw/openclaw/pull/212632) fix: keep Claude and Codex ACP sessions working after plugin cleanup
- [#200913](https://github.com/openclaw/openclaw/pull/200913) fix(macOS): stop the Dashboard and docked Web Inspector from flickering
- [#212331](https://github.com/openclaw/openclaw/pull/212331) fix(ios): send a queued reply as a link instead of pasting the whole message
- [#212635](https://github.com/openclaw/openclaw/pull/212635) refactor: share setup across direct compaction tests
- [#206075](https://github.com/openclaw/openclaw/pull/206075) fix: let an agent on a dedicated worker spawn the same reviewers on every run
- [#212621](https://github.com/openclaw/openclaw/pull/212621) fix: open plugin sign-in in the browser without a jumping dialog
- [#212608](https://github.com/openclaw/openclaw/pull/212608) fix: stop telling users to rerun commands they already removed
- [#212606](https://github.com/openclaw/openclaw/pull/212606) fix: show failed queued Slack replies as failed
- [#212552](https://github.com/openclaw/openclaw/pull/212552) fix: keep fixture cleanup from breaking compiled test workers
- [#211511](https://github.com/openclaw/openclaw/pull/211511) fix: keep the Gateway responsive under concurrent requests on the lean profile
- [#212540](https://github.com/openclaw/openclaw/pull/212540) fix: verify the API key just saved in Settings
- [#212565](https://github.com/openclaw/openclaw/pull/212565) fix: let queued Cloud Worker turns continue after an interrupted file check
- [#212304](https://github.com/openclaw/openclaw/pull/212304) feat(google): carry runtime rules as Gemini system instructions
- [#211674](https://github.com/openclaw/openclaw/pull/211674) feat: invite someone new from the @ mention picker
- [#212611](https://github.com/openclaw/openclaw/pull/212611) fix: keep the Ollama error-copy test from hanging later /stop checks
- [#212582](https://github.com/openclaw/openclaw/pull/212582) fix: show chat Find matches inside closed Markdown sections
- [#211625](https://github.com/openclaw/openclaw/pull/211625) fix(memory): report Ollama outages instead of changed index settings
- [#212607](https://github.com/openclaw/openclaw/pull/212607) fix: drop the old topic when moving automation failure alerts to another chat
- [#201052](https://github.com/openclaw/openclaw/pull/201052) fix(cli): clamp logs options to Gateway limits
- [#212560](https://github.com/openclaw/openclaw/pull/212560) fix: stop managed Chrome after a Gateway crash
- [#212588](https://github.com/openclaw/openclaw/pull/212588) fix: keep worker environments visible when saved rows are corrupt
- [#212614](https://github.com/openclaw/openclaw/pull/212614) fix: keep the Gateway responsive while exec prepares directories
- [#212578](https://github.com/openclaw/openclaw/pull/212578) fix: preserve large cloud replies and provider tool-call IDs
- [#212576](https://github.com/openclaw/openclaw/pull/212576) fix: keep a stopped Gateway offline during headless reinstall
- [#212592](https://github.com/openclaw/openclaw/pull/212592) fix: make disconnected session moves actionable
- [#212603](https://github.com/openclaw/openclaw/pull/212603) fix: let cloud sessions execute tools with QuickJS
- [#212612](https://github.com/openclaw/openclaw/pull/212612) fix: let CLI callers request admin scope for cloud dispatch
- [#212559](https://github.com/openclaw/openclaw/pull/212559) fix: point local agent failures to their own log
- [#212615](https://github.com/openclaw/openclaw/pull/212615) fix: keep cloud setup working with large Crabbox fleets
- [#212562](https://github.com/openclaw/openclaw/pull/212562) fix: keep compatible agent databases after a failed update with a session reminder
- [#212547](https://github.com/openclaw/openclaw/pull/212547) fix: test Gateway crash recovery with and without a saved requester
- [#212569](https://github.com/openclaw/openclaw/pull/212569) docs: install the bundled X plugin by ID from a checkout
- [#210077](https://github.com/openclaw/openclaw/pull/210077) fix(llama-cpp): offer thinking levels for enable_thinking templates
- [#212549](https://github.com/openclaw/openclaw/pull/212549) perf(usage): check overview validity and freshness in SQL
- [#212609](https://github.com/openclaw/openclaw/pull/212609) chore(ui): refresh control ui locales
- [#211880](https://github.com/openclaw/openclaw/pull/211880) chore: refresh dependencies through the November 27 cutoff
- [#212568](https://github.com/openclaw/openclaw/pull/212568) improve: explain what to do when plugin settings are missing or won’t save
- [#212570](https://github.com/openclaw/openclaw/pull/212570) fix: test the remote provider timeout in model setup CI
- [#212556](https://github.com/openclaw/openclaw/pull/212556) fix(update): record Gateway downtime for release updates
- [#212587](https://github.com/openclaw/openclaw/pull/212587) fix: retain ready cloud workers during demand validation outages

#### 🐛 New Issues
- [#212040](https://github.com/openclaw/openclaw/issues/212040) Update failure: package-doctor (2026.11.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬6
- [#212169](https://github.com/openclaw/openclaw/issues/212169) [Bug]: OpenClaw upgrade issue. `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬4
- [#211982](https://github.com/openclaw/openclaw/issues/211982) [Bug]: Android notification title and text reach the agent without the external-content boundary `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬4
- [#212774](https://github.com/openclaw/openclaw/issues/212774) [Bug]: Pre-compaction memory flush permanently fails on long-lived main sessions after in-place resets exceed 64 MiB / 10,000 events `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#212297](https://github.com/openclaw/openclaw/issues/212297) [Feature]: Doctor results in the Control UI: per-check records, last-checked time and recheck for one item `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#212057](https://github.com/openclaw/openclaw/issues/212057) [Bug]: Chat Completions tool error replay ends on assistant prefill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#212026](https://github.com/openclaw/openclaw/issues/212026) Supported first update for a macOS LaunchAgent with active work preserved? `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#212259](https://github.com/openclaw/openclaw/issues/212259) [Bug]: Activity-recap run-lifecycle handler throws AgentSelectionRequiredError (~60–400×/day) in multi-agent agents.ownership: "explicit" fleets when run context is missing `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬3
- [#212186](https://github.com/openclaw/openclaw/issues/212186) Update failure: staging (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬3
- [#212159](https://github.com/openclaw/openclaw/issues/212159) [Bug]: database-migration-owner-live refusal fires only after ~8 minutes of update preparation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬3
- [#212101](https://github.com/openclaw/openclaw/issues/212101) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬3
- [#212210](https://github.com/openclaw/openclaw/issues/212210) Slow links are treated as dead by the Gateway heartbeat, the Control UI and the iOS app: costly reconnect loops on high-latency networks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬3
- [#211992](https://github.com/openclaw/openclaw/issues/211992) Mattermost: button clicks are dispatched with CommandAuthorized: false, so an authorized owner's click runs with reduced authority `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#212013](https://github.com/openclaw/openclaw/issues/212013) [Feature]: Gateway setting for the agent or session that forwarded phone notifications go to `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#212721](https://github.com/openclaw/openclaw/issues/212721) [Bug]: ClawRouter catalog refresh updates the picker but leaves chat turns using stale model availability `bug` `no-stale` `P1` `clawsweeper:fix-shape-clear` 💬2
- [#212758](https://github.com/openclaw/openclaw/issues/212758) WhatsApp: a mention rejected by a full queue makes the next turn forget earlier group messages `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212545](https://github.com/openclaw/openclaw/issues/212545) [Bug]: WebRTC Talk returns 502 on every offer after the bundled openai plugin is reloaded (browser session broker keeps the retired plugin context) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212531](https://github.com/openclaw/openclaw/issues/212531) infer model run --gateway: @profile pin silently rotates to another profile; receipt has no profile and empty attempts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#212115](https://github.com/openclaw/openclaw/issues/212115) Local channel plugins never get a verified sender, so their DM senders cannot manage their own jobs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#212627](https://github.com/openclaw/openclaw/issues/212627) Update failure: package-doctor (2026.11.8) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#212555](https://github.com/openclaw/openclaw/issues/212555) Windows: disabling a stream watcher leaves process-tree cleanup unconfirmed (job-admission-failed) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#212237](https://github.com/openclaw/openclaw/issues/212237) [Bug]: macOS Talk aborts (SIGABRT) when the input is a Bluetooth headset (AirPods) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬2
- [#212479](https://github.com/openclaw/openclaw/issues/212479) [Bug]: Android realtime Talk (GPT-Live over gateway-relay) takes at least 3 s to start speaking, and logs cannot show where the time goes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#212487](https://github.com/openclaw/openclaw/issues/212487) web_fetch keeps returning a truncated page after its download limit is raised `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212450](https://github.com/openclaw/openclaw/issues/212450) [Bug]: 2026.11.13 — Telegram inbound messages no longer logged with sender, only "[diag] isolated polling batch spooled updateId=…" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#212498](https://github.com/openclaw/openclaw/issues/212498) [Bug]: Plugin-side sendDurableMessageBatch keeps resolving a hot-replaced channel plugin ("Plugin whatsapp was reloaded or disabled") until restart (2026.12.2) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#212542](https://github.com/openclaw/openclaw/issues/212542) OpenRouter openai/* (Chat Completions): runtime-context carrier relocates every tool step, breaking GPT-5.6 prompt-cache lineage (#123652 fix covers Responses only) `P2` `impact:other` 💬2
- [#212236](https://github.com/openclaw/openclaw/issues/212236) [Feature]: Memory search embeddings through Vertex AI (service account / ADC): plugin or core? `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#212267](https://github.com/openclaw/openclaw/issues/212267) [Bug]: llama.cpp setup tells unsupported hosts to set `localService.command`, but that key alone fails config validation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212257](https://github.com/openclaw/openclaw/issues/212257) Release launcher: OPENCLAW_RELEASE_LAUNCHER_FORWARDED leaks into Gateway child processes, so cron scripts run the stale pre-conversion package `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212428](https://github.com/openclaw/openclaw/issues/212428) [Bug]: Active Memory never runs for Telegram DMs under the default session.dmScope "main" (not-private-destination) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#212411](https://github.com/openclaw/openclaw/issues/212411) Update failure: requested (2026.12.2) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#212330](https://github.com/openclaw/openclaw/issues/212330) [Bug]: Retry after a mid-run provider error resends the pre-attempt context, so completed tool work is redone (and the retry budget resets on each success) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#212285](https://github.com/openclaw/openclaw/issues/212285) Update failure: requested (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#212248](https://github.com/openclaw/openclaw/issues/212248) [Bug]: Deferred heartbeats keep a Slack ingress claim alive forever; one event blocked a channel lane for 10 days (2026.11.5, unchanged in 2026.12.2) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#212214](https://github.com/openclaw/openclaw/issues/212214) [Bug]: After a guard-plugin hot replacement, before_tool_call silently stops dispatching (fail-open, zero logs) until a full gateway restart (2026.12.1) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:security` 💬2
- [#212292](https://github.com/openclaw/openclaw/issues/212292) [Bug]: CLI backends pass runtime context to agent_end as the user's message text `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212189](https://github.com/openclaw/openclaw/issues/212189) [Bug]: Control UI / WebChat turns without a `message` tool are instructed to reply via `message(action=send)` on peer `sessions_send` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212175](https://github.com/openclaw/openclaw/issues/212175) [Feature]: Let plugins record spans through the Gateway's diagnostics-otel pipeline `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#212156](https://github.com/openclaw/openclaw/issues/212156) [Bug]: macOS app dashboard window freezes, WebContent spins in rAF microtask loop and grows to 19 GB; app never recovers (2026.12.1) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#212142](https://github.com/openclaw/openclaw/issues/212142) [Bug]: sessions_spawn always fails from browser Talk delegated turns ("Operator subagent spawn requires its current Gateway binding") while the Gateway socket is live `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#212020](https://github.com/openclaw/openclaw/issues/212020) Update failure: outcome (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#212052](https://github.com/openclaw/openclaw/issues/212052) Update failure: requested (2026.11.10) `clawsweeper:needs-info` `P0` `issue-rating: 🦐 gold shrimp` `impact:ux-release-blocker` 💬2
- [#212075](https://github.com/openclaw/openclaw/issues/212075) [Regression 2026.12.1] Control UI: only first image attachment per chat session sends; subsequent image sends fail with 'Browser attachment storage is unavailable' `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#212045](https://github.com/openclaw/openclaw/issues/212045) Durable background commands say earlier output is unrecoverable even when the log still has it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212017](https://github.com/openclaw/openclaw/issues/212017) [Bug]: mid-turn precheck route=compact_only fails the run with 0 compactions at 120 tokens over budget (tool loop); next turn compacts fine `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬2
- [#211995](https://github.com/openclaw/openclaw/issues/211995) openclaw update --tag rejects composed archives that npm install -g accepts (ERESOLVE, baileys audio-decode peer) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#212778](https://github.com/openclaw/openclaw/issues/212778) [Bug]: Browser Back silently discards unsaved role edits `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212872](https://github.com/openclaw/openclaw/issues/212872) web_fetch text mode breaks Python indentation when a string contains three backticks `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212874](https://github.com/openclaw/openclaw/issues/212874) [Bug]: Windows npm update exits 0 for 2026.12.6-beta.1 but the CLI stays on 2026.12.1-beta.4 `clawsweeper:intake:bug` 💬1
- [#212856](https://github.com/openclaw/openclaw/issues/212856) Ollama image description returns 401 when a separate vision server uses request.headers `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212849](https://github.com/openclaw/openclaw/issues/212849) Opening an off-page pinned Dashboard changes the address but leaves the new-session screen visible `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#212861](https://github.com/openclaw/openclaw/issues/212861) [Bug]: Replying under compact progress in a Slack group DM starts another session and loses the thread parent `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#212827](https://github.com/openclaw/openclaw/issues/212827) Enabled Cursor bundle commands are missing from the chat slash menu `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212867](https://github.com/openclaw/openclaw/issues/212867) Plugin dock context should attach to the next message, not stay on every message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#212821](https://github.com/openclaw/openclaw/issues/212821) [Bug]: llama.cpp existing-server setup: the served model is missing from `models list` and the model picker, though chat uses it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212852](https://github.com/openclaw/openclaw/issues/212852) Paired Linux nodes disconnect after 30 seconds even with a 60-second Gateway handshake timeout `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212826](https://github.com/openclaw/openclaw/issues/212826) Usage shows $0.00/min for a model with no known price `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212753](https://github.com/openclaw/openclaw/issues/212753) Gateway: /tools/invoke executes tools before plugins register, bypassing before_tool_call for ~2 s after startup `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#212720](https://github.com/openclaw/openclaw/issues/212720) Upgrading from 2026.9.9 fails when Doctor cannot get exclusive access to the state database `P1` `issue-rating: 🦪 silver shellfish` `maturity:stable` `impact:ux-friction` 💬1
- [#212831](https://github.com/openclaw/openclaw/issues/212831) Offline memory indexing misses the OpenAI account saved by fresh onboarding `P2` `clawsweeper:source-repro` `impact:session-state` `impact:auth-provider` 💬1
- [#212846](https://github.com/openclaw/openclaw/issues/212846) Image attachment QA passes when the top and bottom colors are reversed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212851](https://github.com/openclaw/openclaw/issues/212851) [Feature]: Enforceable max timeout ceiling, idle no-output timeout, and optional CPU/resource limits for host exec `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212832](https://github.com/openclaw/openclaw/issues/212832) Fresh Claude CLI child receives the steering message but not its screenshot `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212815](https://github.com/openclaw/openclaw/issues/212815) Deleting the last agent that selects Codex can leave its sessions unpurged `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212828](https://github.com/openclaw/openclaw/issues/212828) Gateway reports successful TLS renewal after loading an expired certificate and breaks new connections `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212817](https://github.com/openclaw/openclaw/issues/212817) [Bug]: Searching one chat is refused during startup after the picker can already find its messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212685](https://github.com/openclaw/openclaw/issues/212685) Control UI: chat Find opens a Markdown section but leaves its only matching line off-screen `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#212844](https://github.com/openclaw/openclaw/issues/212844) Connect an app through a connector plugin without leaving the chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬1
- [#212761](https://github.com/openclaw/openclaw/issues/212761) [Bug]: backup restore leaves configured workspace/agentDir absolute paths dangling after relocation; doctor does not warn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212745](https://github.com/openclaw/openclaw/issues/212745) Search chats finds a word at the end of a long message but opens only the shortened text `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212718](https://github.com/openclaw/openclaw/issues/212718) [Bug]: PostgreSQL chat search finds a message but hides the matching line after a long token `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212636](https://github.com/openclaw/openclaw/issues/212636) Windows: 2026.9.8 legacy Gateway-owner lease blocks 2026.12.2 maintenance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212802](https://github.com/openclaw/openclaw/issues/212802) macOS: gateway restart reports still-starting for a healthy LaunchAgent on its installed port `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#212734](https://github.com/openclaw/openclaw/issues/212734) Earlier chat search results stop opening after an automatic daily reset `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212536](https://github.com/openclaw/openclaw/issues/212536) [Bug]: Control UI progress card shows days-old child failures as a live red error, and "waiting" does not name the descendant (2026.12.1) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212791](https://github.com/openclaw/openclaw/issues/212791) Pasting multiline JSON into an SSH sandbox adds terminal escape bytes to stdin `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212820](https://github.com/openclaw/openclaw/issues/212820) [Bug]: With a local model server stopped, `models list --refresh` says to run `models list --refresh` and never names the server URL `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212819](https://github.com/openclaw/openclaw/issues/212819) Home and End do not navigate less in a screen-256color PTY `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212707](https://github.com/openclaw/openclaw/issues/212707) Pausing a stream watcher after its retries run out still shows its last failure as current `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212752](https://github.com/openclaw/openclaw/issues/212752) Re-enabling a one-shot stopped during execution leaves it overdue `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212430](https://github.com/openclaw/openclaw/issues/212430) Node setup codes are rejected for direct LAN gateways on ports 443 and 80 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212812](https://github.com/openclaw/openclaw/issues/212812) Sessions: let users choose session details as table columns `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#212811](https://github.com/openclaw/openclaw/issues/212811) Sessions: pinned rows make the Updated sort look out of order `P3` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#212813](https://github.com/openclaw/openclaw/issues/212813) Sessions: make expanded session details easier to scan `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#212793](https://github.com/openclaw/openclaw/issues/212793) [Docs Bug]: models.md promises a chat model picker Refresh action and leaves out that unlikely-chat models are hidden `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212795](https://github.com/openclaw/openclaw/issues/212795) [Bug]: Apple FM ignores `timeoutSeconds`: the helper is always killed at 120 seconds `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212794](https://github.com/openclaw/openclaw/issues/212794) [Bug]: Custom provider setup duplicates a previously configured path on the same host `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212673](https://github.com/openclaw/openclaw/issues/212673) [Bug]: agents.defaults.imageModel accepts an unresolvable primary and silently serves reads from the fallback `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212687](https://github.com/openclaw/openclaw/issues/212687) [Bug]: Usage counts Code Mode work as exec and leaves out the tools it ran `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#212501](https://github.com/openclaw/openclaw/issues/212501) [Bug]: Control UI shows a failed run's original error text after a reply_payload_sending hook rewrote the failure reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212312](https://github.com/openclaw/openclaw/issues/212312) [Bug]: Reloading Browser Control on macOS can undo turning it off `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212543](https://github.com/openclaw/openclaw/issues/212543) [Bug][Codex Runtime]: Discord progress draft repeats the turn's first reasoning summary on every new reasoning line `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212708](https://github.com/openclaw/openclaw/issues/212708) [Bug]: Switching TUI sessions with Ctrl+P lets Enter send the previous session’s draft to the new chat `P1` `clawsweeper:source-repro` `impact:session-state` `impact:message-loss` 💬1
- [#212583](https://github.com/openclaw/openclaw/issues/212583) [Bug]: iOS hides a newly pinned chat when a later sessions page fails `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212628](https://github.com/openclaw/openclaw/issues/212628) Interactive tagged update exits without recovery options after a recorded schema refusal `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212776](https://github.com/openclaw/openclaw/issues/212776) [Bug]: Roles doesn’t explain why the last role can’t be deleted `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212631](https://github.com/openclaw/openclaw/issues/212631) Updater fails on Linux when the Gateway uses system Node and npm is installed only under nvm `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#212751](https://github.com/openclaw/openclaw/issues/212751) Deepgram Flux cannot transcribe M4A recordings with the index at the end `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212690](https://github.com/openclaw/openclaw/issues/212690) Disabling a skill for one chat still offers and expands it in that chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212719](https://github.com/openclaw/openclaw/issues/212719) [Bug]: ACP marks a partial Claude reply complete after reconnecting during a tool call `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212750](https://github.com/openclaw/openclaw/issues/212750) web_fetch saves only the beginning of a PDF when Firecrawl extracts it `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212748](https://github.com/openclaw/openclaw/issues/212748) Update failure: staging (2026.12.1) `P2` `impact:ux-friction` 💬1
- [#212279](https://github.com/openclaw/openclaw/issues/212279) [Docs Bug]: local-models.md says `--custom-*` flags only work with `custom-api-key`; Ollama and LM Studio setup read them too `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212435](https://github.com/openclaw/openclaw/issues/212435) [Docs Bug]: llama-cpp.md says to check "both tool capability flags" in `/props`; only `supports_tool_calls` is read `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212681](https://github.com/openclaw/openclaw/issues/212681) Clearing a finished durable command unlinks a log its child is still writing `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212445](https://github.com/openclaw/openclaw/issues/212445) [Docs Bug]: local-models.md says the context guard warns below 20% and blocks below 10%; only the 8k and 4k floors apply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212714](https://github.com/openclaw/openclaw/issues/212714) [Bug]: Gateway TLS reload serves a renewed certificate before its notBefore time, breaking new connections `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212383](https://github.com/openclaw/openclaw/issues/212383) [Bug]: Doctor calls the `maxTokens: 4096` that llama.cpp media setup writes a "former onboarding default" and suggests removing it `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212379](https://github.com/openclaw/openclaw/issues/212379) [Bug]: Side chat fails with "No utility model is configured for this session" on a local-only setup, though docs say it uses the primary model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212290](https://github.com/openclaw/openclaw/issues/212290) [Bug]: `/model status` shows `auth: missing` for a working local provider with `auth: "none"` `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212400](https://github.com/openclaw/openclaw/issues/212400) [Bug]: LM Studio memory embeddings silently ignore `memory.search.outputDimensionality` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212389](https://github.com/openclaw/openclaw/issues/212389) [Docs Bug]: LM Studio quick start never says to load a model, but setup stops with "No loaded LM Studio LLM models were found" `clawsweeper:intake:docs` 💬1
- [#212422](https://github.com/openclaw/openclaw/issues/212422) [Bug]: `compat.strictMessageKeys: true` strips `tool_calls` and `tool_call_id` from history while tools are still sent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212716](https://github.com/openclaw/openclaw/issues/212716) Home and End sent to a Bash prompt do not move to the ends of the line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212378](https://github.com/openclaw/openclaw/issues/212378) [Bug]: vLLM `"vllm/*"` model discovery ignores the provider's configured `headers`, so a server that needs one is never listed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212402](https://github.com/openclaw/openclaw/issues/212402) [Bug]: "Unknown model: vllm/…" says vLLM requires authentication and to set `VLLM_API_KEY` when the key is already set `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212407](https://github.com/openclaw/openclaw/issues/212407) [Bug]: vLLM setup saves `reasoning: false` for a model ID that discovery marks as a reasoning model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212409](https://github.com/openclaw/openclaw/issues/212409) [Bug]: Per-agent `memory.search.provider` override keeps the global model, so Ollama is asked for `text-embedding-3-small` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212684](https://github.com/openclaw/openclaw/issues/212684) [Bug]: Gateway crash report loses the systemd invocation ID in external supervisor mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212510](https://github.com/openclaw/openclaw/issues/212510) A shared-state read can reject a SQLite database being created for the first time `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212387](https://github.com/openclaw/openclaw/issues/212387) [Docs Bug]: local-models.md says XML-style tool text stays as text; `<function=bash>` text runs the `exec` tool `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212697](https://github.com/openclaw/openclaw/issues/212697) [Bug]: Session writes reserve the SQLite writer before the gateway grants initial write authorization `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212474](https://github.com/openclaw/openclaw/issues/212474) bug(doctor): WSL2 cannot enable agent exec cgroup isolation (io controller not delegated); fixHint suggests a service drop-in that cannot help `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212617](https://github.com/openclaw/openclaw/issues/212617) [Bug]: Chat shows “agent run failed” when the reply watchdog knows why it stopped a turn `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212553](https://github.com/openclaw/openclaw/issues/212553) Remote QR pairing prints a code the target Gateway rejects `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#212508](https://github.com/openclaw/openclaw/issues/212508) An unrelated approval write can block an approved dispatch to a paired node `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212599](https://github.com/openclaw/openclaw/issues/212599) Headless reinstall warns about a failed Gateway refresh with the published CLI `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212682](https://github.com/openclaw/openclaw/issues/212682) [Bug]: Codex thread is replaced whenever a session alternates channel turns and Gateway agent turns (sender tool policy changes the fingerprint) `P2` `impact:session-state` 💬1
- [#212459](https://github.com/openclaw/openclaw/issues/212459) Populated 2026.12.2 installs with a PostgreSQL agent store roll back when upgrading to main `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212622](https://github.com/openclaw/openclaw/issues/212622) OpenShell mirror silently loses a sandbox file that replaces a folder containing a host symlink `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212619](https://github.com/openclaw/openclaw/issues/212619) [Bug]: Bold or italic inline code shows its asterisks inside the code on WhatsApp, Slack and Google Chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212241](https://github.com/openclaw/openclaw/issues/212241) [Bug]: The installed npm package on main exceeds the published-updater entry budget again `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#212249](https://github.com/openclaw/openclaw/issues/212249) [Bug]: Run Now after starting a local model server is skipped again with the old ECONNREFUSED for up to 5 minutes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212471](https://github.com/openclaw/openclaw/issues/212471) [Bug]: openclaw status reports the global gateway from an isolated state dir while the session's model endpoint is down `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#212660](https://github.com/openclaw/openclaw/issues/212660) [Bug]: Commands fail before they start on portable cloud workers `P2` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#212661](https://github.com/openclaw/openclaw/issues/212661) [Bug]: Memory backfill misses older SQLite chat messages after Dreaming first scans a session `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212546](https://github.com/openclaw/openclaw/issues/212546) [Bug]: Meeting realtime voice stops at exactly 30:00 and is never renewed (GPT-Live session TTL closes the bridge; meeting engine treats the close as terminal) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212601](https://github.com/openclaw/openclaw/issues/212601) [Bug]: A nested Claude CLI agent loses the screenshot from the first chat message `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212153](https://github.com/openclaw/openclaw/issues/212153) [Bug]: Reply is lost when a background command started by another agent's message finishes `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212468](https://github.com/openclaw/openclaw/issues/212468) [Bug]: acpx adapter wrappers hard-code installedBinPath into ephemeral plugin-captures build dir; Claude/Codex ACP launches fall back to npm exec and fail after prune `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212643](https://github.com/openclaw/openclaw/issues/212643) [Bug]: active-memory lane-1 trigger recall silently aborts at 1500ms preflight cap with Knowledge, and allowedChatIds cannot match WebChat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212638](https://github.com/openclaw/openclaw/issues/212638) [Feature]: Let plugins keep their most-used tools loaded when Tool Search defers the rest `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#212637](https://github.com/openclaw/openclaw/issues/212637) [Feature]: Let plugins manage their own sessions and automations with capability consent `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#212585](https://github.com/openclaw/openclaw/issues/212585) Removed background commands get a false shutdown notice after a Gateway restart `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212600](https://github.com/openclaw/openclaw/issues/212600) Slack shows “Completed” on a queued follow-up that failed `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#212427](https://github.com/openclaw/openclaw/issues/212427) [Bug]: access-only OAuth model@profile binding regressed on 2026.10.33 `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212537](https://github.com/openclaw/openclaw/issues/212537) Settings reports a rejected Anthropic key as verified when the environment key works `clawsweeper:intake:bug` 💬1
- [#212620](https://github.com/openclaw/openclaw/issues/212620) Linux Quick Chat sends an unsent draft to the new default agent after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212579](https://github.com/openclaw/openclaw/issues/212579) Web chat Find keeps the matching reply but leaves its Markdown section closed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212584](https://github.com/openclaw/openclaw/issues/212584) [Bug]: Changing the Telegram chat for an automation failure alert keeps the previous chat’s topic `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#212507](https://github.com/openclaw/openclaw/issues/212507) [Bug]: Managed Chrome is orphaned after a hard Gateway crash+restart — browser stop returns success but never kills it, and its CDP port stays open `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` 💬1
- [#212626](https://github.com/openclaw/openclaw/issues/212626) [Feature]: Read-only live view of agent browser and computer in iOS app `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#212563](https://github.com/openclaw/openclaw/issues/212563) Headless shell reinstall starts a deliberately stopped Linux Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212522](https://github.com/openclaw/openclaw/issues/212522) A session-following reminder makes a failed update rewind compatible agent databases `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212511](https://github.com/openclaw/openclaw/issues/212511) Gateway hard-kill restart test times out before the second checkpoint `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212470](https://github.com/openclaw/openclaw/issues/212470) [Bug]: openclaw logs --follow cannot work in agent --local mode: demands gateway credentials, tails the global gateway, and exits 0 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212358](https://github.com/openclaw/openclaw/issues/212358) Switching an npm install to dev reports failure after the new Gateway migrates its data `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212604](https://github.com/openclaw/openclaw/issues/212604) Delegated message read is unreachable from gateway agent (inter-session) turns: no authorization class admits them for installed channel plugins `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#212485](https://github.com/openclaw/openclaw/issues/212485) Windows: forced Gateway reinstall onto an occupied port takes the working Gateway offline `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212530](https://github.com/openclaw/openclaw/issues/212530) Chat asks me to retry an automation I just deleted `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212456](https://github.com/openclaw/openclaw/issues/212456) Cloud worker: after sessions.abort, queued follow-up waits forever on turn claim when recovery fails with 'already applied and awaits fence acceptance' `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#212514](https://github.com/openclaw/openclaw/issues/212514) Gateway reports TLS renewal success with the wrong intermediate and breaks fresh connections `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212572](https://github.com/openclaw/openclaw/issues/212572) Git installer reports success for the wrong commit when the checkout has local changes `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#212544](https://github.com/openclaw/openclaw/issues/212544) [Feature]: Option to keep the Discord progress draft after the final reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#212342](https://github.com/openclaw/openclaw/issues/212342) Memory backfill rereads the entire transcript for every batch when the Gateway is running `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212016](https://github.com/openclaw/openclaw/issues/212016) Finished automation results are hard to find in the Control UI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212198](https://github.com/openclaw/openclaw/issues/212198) [Bug]: Replying under Slack compact progress starts a second session and leaves a deleted thread parent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212524](https://github.com/openclaw/openclaw/issues/212524) Automations: offer to run a recurring agent job as a script when a script would make the same choices `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#212341](https://github.com/openclaw/openclaw/issues/212341) [Bug]: A paired node forgets its certificate pin when reconnecting with --host ::1 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#212437](https://github.com/openclaw/openclaw/issues/212437) [Bug]: Chat history loses the reason a turn failed when auto-compaction is rejected `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212446](https://github.com/openclaw/openclaw/issues/212446) Installing a Git plugin from ./ or ../ tries GitHub instead of the local repository `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212225](https://github.com/openclaw/openclaw/issues/212225) A hidden Claude CLI fork starts without the screenshot pasted in the first parent turn `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212385](https://github.com/openclaw/openclaw/issues/212385) Pinning an Ollama image model uses the chat credential instead of its configured vision profile `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#212375](https://github.com/openclaw/openclaw/issues/212375) macOS native chat conversation sends replies with no link and no quote `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212265](https://github.com/openclaw/openclaw/issues/212265) Chat search finds the end of a long message, but Review cuts it off after /clear `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212274](https://github.com/openclaw/openclaw/issues/212274) [Bug]: SQLite maintenance ownership verification fails on Android PRoot `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#212211](https://github.com/openclaw/openclaw/issues/212211) Clearing a chat breaks search results from its earlier transcripts `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212368](https://github.com/openclaw/openclaw/issues/212368) A canceled Slack thread lookup can keep another thread waiting after retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212082](https://github.com/openclaw/openclaw/issues/212082) Opening a pinned Dashboard in a new tab can open Chat instead `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212353](https://github.com/openclaw/openclaw/issues/212353) [Bug]: Web chat Find leaves matching lines hidden in collapsed code blocks `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#212143](https://github.com/openclaw/openclaw/issues/212143) Linux Quick Chat keeps showing Interrupted when a reply finishes while disconnected `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212220](https://github.com/openclaw/openclaw/issues/212220) TUI: changing Show thinking in Settings erases the visible /btw answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212227](https://github.com/openclaw/openclaw/issues/212227) Control UI: Default disappears from the chat model picker after switching to Codex `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212419](https://github.com/openclaw/openclaw/issues/212419) Searching two chats for 東京 hides the sentence that matches when searched alone `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#212497](https://github.com/openclaw/openclaw/issues/212497) secrets: plugin-managed exec providers can't take operator-supplied args (e.g. --config path) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212504](https://github.com/openclaw/openclaw/issues/212504) [Bug]: Still on 2026.12.1 — `openclaw system event` turns in channel-bound sessions lose send authority (Codex runtime too); refused sends can still be delivered (duplicates) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬1
- [#212405](https://github.com/openclaw/openclaw/issues/212405) Removed durable background commands reappear in the process list after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212404](https://github.com/openclaw/openclaw/issues/212404) Editing a running hourly reminder into a one-shot loses a queued notice `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212262](https://github.com/openclaw/openclaw/issues/212262) [Bug]: `infer model run --local --thinking <level>` sends no `think` to native Ollama for any level except `off` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212475](https://github.com/openclaw/openclaw/issues/212475) Let maintainers run PR checks on a rebuilt merge commit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#212462](https://github.com/openclaw/openclaw/issues/212462) Managed macOS npm updates need a stop-time idle check for LaunchAgent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬1
- [#212469](https://github.com/openclaw/openclaw/issues/212469) [Feature]: Warn or cap when a local model's num_thread exceeds the container CPU quota — decode collapses ~50x with no signal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212449](https://github.com/openclaw/openclaw/issues/212449) [Bug]: Telegram group photo/media attachments dropped when unmentionedInbound="room_event" (text works, media does not) `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#212452](https://github.com/openclaw/openclaw/issues/212452) [Bug]: Oversized saved tool arguments block every reply in an existing chat `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212306](https://github.com/openclaw/openclaw/issues/212306) web_fetch refuses CSV downloads served with Excel’s content type `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212263](https://github.com/openclaw/openclaw/issues/212263) [Bug]: Custom provider on a bare hostname with `apiKey: "ollama-local"` fails with "No API key found", though docs say it is accepted `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212436](https://github.com/openclaw/openclaw/issues/212436) [Feature]: Knowledge: more than one scribe of a kind per agent (one per account) `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#212432](https://github.com/openclaw/openclaw/issues/212432) Doctor should identify legacy automation findings and separate disabled jobs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212415](https://github.com/openclaw/openclaw/issues/212415) [Bug]: `models auth login --provider apple-fm` does not save `utilityModel` and suggests making Apple FM the default model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212406](https://github.com/openclaw/openclaw/issues/212406) [Bug]: Managed update leaves installed plugins inactive after a reload drain timeout `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#212223](https://github.com/openclaw/openclaw/issues/212223) [Bug]: PostgreSQL transcript search misses Cyrillic case variants under LC_CTYPE=C `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212264](https://github.com/openclaw/openclaw/issues/212264) [Bug]: Release launcher exits 1 when its child is signalled during a systemd stop, so the unit ends failed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212295](https://github.com/openclaw/openclaw/issues/212295) A daily reminder outside its active hours can take a notice away from the next session turn `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#212286](https://github.com/openclaw/openclaw/issues/212286) Linux node with computer control enabled cannot reconnect to a protocol-v3 Gateway `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212386](https://github.com/openclaw/openclaw/issues/212386) [Feature]: Support managed llama.cpp CUDA on Linux ARM64 (DGX Spark) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212148](https://github.com/openclaw/openclaw/issues/212148) PostgreSQL chat search returns a digest-only preview instead of the matching line `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212355](https://github.com/openclaw/openclaw/issues/212355) [Bug]: Wear OS keeps retrying a stopped message after reconnecting `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212363](https://github.com/openclaw/openclaw/issues/212363) [Feature]: Let agents create a session nested under a parent (sessions_spawn / sessions tool), like 'New secondary session' `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212362](https://github.com/openclaw/openclaw/issues/212362) [Feature]: Recover a lost answer as the original verified sender, without writing the recovery prompt into the person's chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#212269](https://github.com/openclaw/openclaw/issues/212269) [Bug]: iOS chat leaves an undismissable quoted-message block `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#212360](https://github.com/openclaw/openclaw/issues/212360) [Feature]: Record the auth profile (id and type) that served each model call `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212298](https://github.com/openclaw/openclaw/issues/212298) A teammate mention sent while the agent starts can be rewound out of chat history `P1` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212352](https://github.com/openclaw/openclaw/issues/212352) Update failure: staging (2026.12.1) `P2` `impact:ux-friction` 💬1
- [#212280](https://github.com/openclaw/openclaw/issues/212280) [Bug]: oMLX models listed with `model_type: "vlm"` are saved as text-only `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#212272](https://github.com/openclaw/openclaw/issues/212272) Discord: clicking a single-use button in a bound thread can disable it without sending the callback `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#212334](https://github.com/openclaw/openclaw/issues/212334) docs(agents): say where learned lessons go, so they stay out of AGENTS.md `P3` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` 💬1
- [#212332](https://github.com/openclaw/openclaw/issues/212332) Cron agent-turn jobs fail with opaque "Session event execution failed" after auth-profile migration until a per-job inference account is recorded `P2` `impact:auth-provider` 💬1
- [#212282](https://github.com/openclaw/openclaw/issues/212282) Durable command exit notification says saved output was discarded `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#212307](https://github.com/openclaw/openclaw/issues/212307) [Feature]: Mention gate for Slack group DMs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212313](https://github.com/openclaw/openclaw/issues/212313) Gemini: cleanSchemaForGemini strips additionalProperties, so dispatch_action args (every deferred tool) is uncallable on native Gemini `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212275](https://github.com/openclaw/openclaw/issues/212275) [Docs Bug]: Cron docs say the local-provider preflight checks `/api/tags` or `/models`; it only opens a TCP connection `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212268](https://github.com/openclaw/openclaw/issues/212268) macOS: health and gateway restart time out when the Gateway listener is a grandchild of the launchd job (release launcher under a wrapper) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212215](https://github.com/openclaw/openclaw/issues/212215) [Feature]: Omit theme and terminal agent tools when their respective features are disabled `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212208](https://github.com/openclaw/openclaw/issues/212208) [Bug]: A refused pinned update switches the saved release channel `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212261](https://github.com/openclaw/openclaw/issues/212261) [Bug]: MCP OAuth: a 500 on token refresh blocks the server with "refresh outcome is uncertain" until the user signs in again `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#212266](https://github.com/openclaw/openclaw/issues/212266) Control UI: render LaTeX/KaTeX in chat messages (katex option exists but is disabled) `P3` `impact:ux-friction` 💬1
- [#212253](https://github.com/openclaw/openclaw/issues/212253) Link Weeny.Cloud one-click setup from the VPS guide `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#212251](https://github.com/openclaw/openclaw/issues/212251) [Bug]: Codex Computer Use preflight looks for computer-use server when unified-computer-use is installed `P1` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#212232](https://github.com/openclaw/openclaw/issues/212232) [Bug]: Gateway package update ignores npm on PATH and fails with ENOENT on NixOS `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212217](https://github.com/openclaw/openclaw/issues/212217) [Feature]: Let operators turn off agent presence queries without disabling Gateway connection tracking `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:security` 💬1
- [#212216](https://github.com/openclaw/openclaw/issues/212216) [Feature]: Add a Gateway-wide opt-out for app preview portals `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212203](https://github.com/openclaw/openclaw/issues/212203) [Feature]: Let operators disable the Gateway node subsystem and omit node-only agent tools `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#212209](https://github.com/openclaw/openclaw/issues/212209) [Feature]: Let operators turn off agent desktop control without disabling vision or other tools `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#212207](https://github.com/openclaw/openclaw/issues/212207) [Bug]: /readyz stays ready while Gateway maintenance timers have stopped firing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212006](https://github.com/openclaw/openclaw/issues/212006) Update rolled back because another Gateway on the same release launcher restarted `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212201](https://github.com/openclaw/openclaw/issues/212201) [Feature]: Let operators turn off the Gateway GitHub integration without a tool deny policy `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212149](https://github.com/openclaw/openclaw/issues/212149) Workspace-only read cannot open the full log of its own durable command `P2` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#212178](https://github.com/openclaw/openclaw/issues/212178) [Bug]: openai provider models with ids starting with "openai/" fail with "Unable to materialize ... for its prepared api-key route" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212098](https://github.com/openclaw/openclaw/issues/212098) WhatsApp: using /help makes the next mention forget earlier group messages `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212049](https://github.com/openclaw/openclaw/issues/212049) session_status reports the session's stored thinking level during a run that has a per-run override `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212173](https://github.com/openclaw/openclaw/issues/212173) [Bug]: Quoted message-tool reply to a steered message is missing from chat history `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212023](https://github.com/openclaw/openclaw/issues/212023) Rerunning install.sh moves a Gateway installed with --port back to 18789 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212158](https://github.com/openclaw/openclaw/issues/212158) [Bug]: Update falsely refused on multi-install host: state-dir ownership derived from an unrelated default-profile systemd unit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212078](https://github.com/openclaw/openclaw/issues/212078) Setup pins the provider API on other saved models when one model is changed to text-only `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#212117](https://github.com/openclaw/openclaw/issues/212117) Custom model setup asks whether InternVL3 can accept images `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212136](https://github.com/openclaw/openclaw/issues/212136) [Feature]: Privacy-preserving targeted context diagnostics `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#212044](https://github.com/openclaw/openclaw/issues/212044) [Bug]: A hidden Claude CLI fork gets the spawning message’s text but not its pasted screenshot `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#212088](https://github.com/openclaw/openclaw/issues/212088) Ollama: view_image sends the PNG to the chat server instead of the configured vision server `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#212102](https://github.com/openclaw/openclaw/issues/212102) Changing an hourly reminder to a one-shot drops its queued notice `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#211985](https://github.com/openclaw/openclaw/issues/211985) [Bug]: Reply-stall watchdog (~360 s) silently aborts healthy CLI-backend turns — native agy/Claude-CLI tool activity produces no semantic progress; auto-continuation replay livelocks `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#212126](https://github.com/openclaw/openclaw/issues/212126) [Feature]: Add WorldRouter as a bundled model provider `P3` 💬1
- [#212103](https://github.com/openclaw/openclaw/issues/212103) Process paste adds escape bytes to a plain answer after a terminal reset `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212048](https://github.com/openclaw/openclaw/issues/212048) Google Interactions: a tool result with empty text makes every Gemini turn fail with HTTP 400 `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212077](https://github.com/openclaw/openclaw/issues/212077) Classic setup saves changes before reporting a required database migration after a manual upgrade `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212021](https://github.com/openclaw/openclaw/issues/212021) Chat history search can return an excerpt without the matching word `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212025](https://github.com/openclaw/openclaw/issues/212025) Rerunning the regular Linux installer starts a Gateway I explicitly stopped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212091](https://github.com/openclaw/openclaw/issues/212091) Classic ACP child permission requests do not reach the approval broker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#212084](https://github.com/openclaw/openclaw/issues/212084) test: Codex run-attempt filtered-catalog test fails on main after the fixed tool listing `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212070](https://github.com/openclaw/openclaw/issues/212070) [Feature]: Cloud placement for the claude-cli runtime, so Claude Code agent turns can run off the Gateway host `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#212043](https://github.com/openclaw/openclaw/issues/212043) [Bug]: setup.sh hangs forever at "Waiting for gateway health" on Ubuntu 25.10+ (uutils coreutils `timeout`) `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#212035](https://github.com/openclaw/openclaw/issues/212035) Wear OS blocks the next message after retrying a stopped reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211996](https://github.com/openclaw/openclaw/issues/211996) [Bug]: Gateway accepts an incomplete CA bundle during renewal and new clients cannot connect `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#212036](https://github.com/openclaw/openclaw/issues/212036) Ollama context configuration: configured num_ctx differs from standalone CLI runtime context `bug` `regression` 💬1
- [#211984](https://github.com/openclaw/openclaw/issues/211984) Ollama image descriptions go to the chat server instead of the configured vision server `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#211989](https://github.com/openclaw/openclaw/issues/211989) Updates from 2026.11.x run a second Doctor while the Gateway is down when any plugin is installed from a path or archive `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#211994](https://github.com/openclaw/openclaw/issues/211994) Shortening a reminder’s interval leaves its queued notice waiting for the old time `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#212024](https://github.com/openclaw/openclaw/issues/212024) Update failure: updater-runtime-retention (2026.10.2) `P2` `impact:ux-friction` 💬1
- [#212019](https://github.com/openclaw/openclaw/issues/212019) [Feature]: Native app sign-in for non-Cloudflare identity-aware proxies (oauth2-proxy / OIDC) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#211988](https://github.com/openclaw/openclaw/issues/211988) [Feature]: LiteLLM plugin: transcribe inbound audio through the LiteLLM provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1

#### 🔒 Closed Issues
- [#204816](https://github.com/openclaw/openclaw/issues/204816) [Bug]: 2026.11.4 → 2026.11.8 stable rolls back with doctor-failed / Invalid config after successful candidate validation
- [#146311](https://github.com/openclaw/openclaw/issues/146311) [Bug]: transcript echo fires per bot account in shared multi-agent group chats (N identical echoes per voice note)
- [#192442](https://github.com/openclaw/openclaw/issues/192442) [Bug]: 2026.10.10 cloud worker turns fail: "Runtime config is not prepared. Await captureRuntimeConfigAsyncReader()() first"
- [#155588](https://github.com/openclaw/openclaw/issues/155588) [Bug]: Completed automation runs leave broken chat links in run history and web push notifications
- [#208464](https://github.com/openclaw/openclaw/issues/208464) [Bug]: Groq immediately fails
- [#105729](https://github.com/openclaw/openclaw/issues/105729) [Bug]: OpenAI-compatible proxy transport clamps max_completion_tokens to 1 after context precheck
- [#211929](https://github.com/openclaw/openclaw/issues/211929) [Bug]: Android: Notification forwarding has no Route Session Key field, so forwarded notifications can only go to the system agent
- [#212169](https://github.com/openclaw/openclaw/issues/212169) [Bug]: OpenClaw upgrade issue.
- [#211954](https://github.com/openclaw/openclaw/issues/211954) [Docs Bug]: Android notification forwarding docs omit the default target session and any warning that forwarded text is third-party content
- [#176925](https://github.com/openclaw/openclaw/issues/176925) Scheduled live runtime QA hits the 45-minute limit before restart checks and report generation
- [#157938](https://github.com/openclaw/openclaw/issues/157938) Deleted-session transcripts are retained in session_transcript_archives but unreachable by any read path — sessions_search returns empty and the agent asserts the conversation never happened
- [#212057](https://github.com/openclaw/openclaw/issues/212057) [Bug]: Chat Completions tool error replay ends on assistant prefill
- [#200142](https://github.com/openclaw/openclaw/issues/200142) [Bug]: --json/generic failure hides already-composed remedies outside runCommandWithRuntime (models auth login --device-code, attach resolveSessionTarget)
- [#205006](https://github.com/openclaw/openclaw/issues/205006) [Bug]: Sessions end silently when the model emits OpenClaw-style tool-call text without structured tool_calls (regression in 2026.11.7)
- [#212186](https://github.com/openclaw/openclaw/issues/212186) Update failure: staging (2026.12.1)
- [#212159](https://github.com/openclaw/openclaw/issues/212159) [Bug]: database-migration-owner-live refusal fires only after ~8 minutes of update preparation
- [#212101](https://github.com/openclaw/openclaw/issues/212101) Update failure: requested (2026.12.1)
- [#211777](https://github.com/openclaw/openclaw/issues/211777) [Bug]: 2026.12.2 managed-release Gateway retains shared-state worker policy refusals after clean restart
- [#191716](https://github.com/openclaw/openclaw/issues/191716) [Bug]: iOS app cannot load full conversation history while desktop shows older messages
- [#212721](https://github.com/openclaw/openclaw/issues/212721) [Bug]: ClawRouter catalog refresh updates the picker but leaves chat turns using stale model availability
- [#212758](https://github.com/openclaw/openclaw/issues/212758) WhatsApp: a mention rejected by a full queue makes the next turn forget earlier group messages
- [#210001](https://github.com/openclaw/openclaw/issues/210001) Update failure: package-update (2026.10.10-beta.5)
- [#212531](https://github.com/openclaw/openclaw/issues/212531) infer model run --gateway: @profile pin silently rotates to another profile; receipt has no profile and empty attempts
- [#183389](https://github.com/openclaw/openclaw/issues/183389) [Bug]: Promoted conversation leaves its former parent showing a 21h 57m working indicator
- [#180197](https://github.com/openclaw/openclaw/issues/180197) [Bug]: Worker environment rows accept null or empty profile snapshots and one bad JSON fails the whole list
- [#203099](https://github.com/openclaw/openclaw/issues/203099) [Bug]: Worker protocol validators reject tool-call IDs longer than 256 characters
- [#205716](https://github.com/openclaw/openclaw/issues/205716) [Bug]: 2026.11.10 cloud worker exec fails: Code Mode executor "quickjs" is unavailable or disabled on the worker
- [#212487](https://github.com/openclaw/openclaw/issues/212487) web_fetch keeps returning a truncated page after its download limit is raised
- [#212542](https://github.com/openclaw/openclaw/issues/212542) OpenRouter openai/* (Chat Completions): runtime-context carrier relocates every tool step, breaking GPT-5.6 prompt-cache lineage (#123652 fix covers Responses only)
- [#212267](https://github.com/openclaw/openclaw/issues/212267) [Bug]: llama.cpp setup tells unsupported hosts to set `localService.command`, but that key alone fails config validation
- [#208289](https://github.com/openclaw/openclaw/issues/208289) [Docs Bug]: v2026.11.12 contribution record lists #205165 while tagged startup still uses copy-and-swap
- [#211738](https://github.com/openclaw/openclaw/issues/211738) [Bug]: LM Studio setup says "could not be reached… Start LM Studio" when the server answered 200 with a different model list
- [#212257](https://github.com/openclaw/openclaw/issues/212257) Release launcher: OPENCLAW_RELEASE_LAUNCHER_FORWARDED leaks into Gateway child processes, so cron scripts run the stale pre-conversion package
- [#199118](https://github.com/openclaw/openclaw/issues/199118) [Bug]: LanceDB recall starts search after its deadline and reuses time spent preparing the table
- [#212189](https://github.com/openclaw/openclaw/issues/212189) [Bug]: Control UI / WebChat turns without a `message` tool are instructed to reply via `message(action=send)` on peer `sessions_send`
- [#212075](https://github.com/openclaw/openclaw/issues/212075) [Regression 2026.12.1] Control UI: only first image attachment per chat session sends; subsequent image sends fail with 'Browser attachment storage is unavailable'
- [#212045](https://github.com/openclaw/openclaw/issues/212045) Durable background commands say earlier output is unrecoverable even when the log still has it
- [#211995](https://github.com/openclaw/openclaw/issues/211995) openclaw update --tag rejects composed archives that npm install -g accepts (ERESOLVE, baileys audio-decode peer)
- [#194226](https://github.com/openclaw/openclaw/issues/194226) [Docs]: Ollama compatible-mode guide overstates num_ctx enforcement
- [#211874](https://github.com/openclaw/openclaw/issues/211874) sessions_spawn with placement + projectGitUrl always fails with `sessions.create projectGitUrl requires an initial turn`
- [#194759](https://github.com/openclaw/openclaw/issues/194759) [Bug]: classifyCompactionReason labels a provider 429 on the summarizer as guard_blocked (the safeguard prefix contains "guard"), so compaction-diag and lifecycle events blame the quality guard
- [#212827](https://github.com/openclaw/openclaw/issues/212827) Enabled Cursor bundle commands are missing from the chat slash menu
- [#212826](https://github.com/openclaw/openclaw/issues/212826) Usage shows $0.00/min for a model with no known price
- [#212720](https://github.com/openclaw/openclaw/issues/212720) Upgrading from 2026.9.9 fails when Doctor cannot get exclusive access to the state database
- [#212832](https://github.com/openclaw/openclaw/issues/212832) Fresh Claude CLI child receives the steering message but not its screenshot
- [#209883](https://github.com/openclaw/openclaw/issues/209883) Bump cross-spawn to 7.1.x for GHSA-ghv9-86vm-4v8m (critical)
- [#212828](https://github.com/openclaw/openclaw/issues/212828) Gateway reports successful TLS renewal after loading an expired certificate and breaks new connections
- [#212817](https://github.com/openclaw/openclaw/issues/212817) [Bug]: Searching one chat is refused during startup after the picker can already find its messages
- [#212685](https://github.com/openclaw/openclaw/issues/212685) Control UI: chat Find opens a Markdown section but leaves its only matching line off-screen
- [#212745](https://github.com/openclaw/openclaw/issues/212745) Search chats finds a word at the end of a long message but opens only the shortened text
- [#212718](https://github.com/openclaw/openclaw/issues/212718) [Bug]: PostgreSQL chat search finds a message but hides the matching line after a long token
- [#212636](https://github.com/openclaw/openclaw/issues/212636) Windows: 2026.9.8 legacy Gateway-owner lease blocks 2026.12.2 maintenance
- [#212802](https://github.com/openclaw/openclaw/issues/212802) macOS: gateway restart reports still-starting for a healthy LaunchAgent on its installed port
- [#212734](https://github.com/openclaw/openclaw/issues/212734) Earlier chat search results stop opening after an automatic daily reset
- [#212536](https://github.com/openclaw/openclaw/issues/212536) [Bug]: Control UI progress card shows days-old child failures as a live red error, and "waiting" does not name the descendant (2026.12.1)
- [#212791](https://github.com/openclaw/openclaw/issues/212791) Pasting multiline JSON into an SSH sandbox adds terminal escape bytes to stdin
- [#212707](https://github.com/openclaw/openclaw/issues/212707) Pausing a stream watcher after its retries run out still shows its last failure as current
- [#212752](https://github.com/openclaw/openclaw/issues/212752) Re-enabling a one-shot stopped during execution leaves it overdue
- [#212430](https://github.com/openclaw/openclaw/issues/212430) Node setup codes are rejected for direct LAN gateways on ports 443 and 80
- [#212687](https://github.com/openclaw/openclaw/issues/212687) [Bug]: Usage counts Code Mode work as exec and leaves out the tools it ran
- [#212501](https://github.com/openclaw/openclaw/issues/212501) [Bug]: Control UI shows a failed run's original error text after a reply_payload_sending hook rewrote the failure reply
- [#212312](https://github.com/openclaw/openclaw/issues/212312) [Bug]: Reloading Browser Control on macOS can undo turning it off
- [#212543](https://github.com/openclaw/openclaw/issues/212543) [Bug][Codex Runtime]: Discord progress draft repeats the turn's first reasoning summary on every new reasoning line
- [#212708](https://github.com/openclaw/openclaw/issues/212708) [Bug]: Switching TUI sessions with Ctrl+P lets Enter send the previous session’s draft to the new chat
- [#212583](https://github.com/openclaw/openclaw/issues/212583) [Bug]: iOS hides a newly pinned chat when a later sessions page fails
- [#212628](https://github.com/openclaw/openclaw/issues/212628) Interactive tagged update exits without recovery options after a recorded schema refusal
- [#212631](https://github.com/openclaw/openclaw/issues/212631) Updater fails on Linux when the Gateway uses system Node and npm is installed only under nvm
- [#212751](https://github.com/openclaw/openclaw/issues/212751) Deepgram Flux cannot transcribe M4A recordings with the index at the end
- [#212719](https://github.com/openclaw/openclaw/issues/212719) [Bug]: ACP marks a partial Claude reply complete after reconnecting during a tool call
- [#211670](https://github.com/openclaw/openclaw/issues/211670) [Bug]: Local server out-of-memory HTTP 500 is retried for about a minute, then reported as "The AI service is having trouble. Please try again in a moment."
- [#212279](https://github.com/openclaw/openclaw/issues/212279) [Docs Bug]: local-models.md says `--custom-*` flags only work with `custom-api-key`; Ollama and LM Studio setup read them too
- [#212435](https://github.com/openclaw/openclaw/issues/212435) [Docs Bug]: llama-cpp.md says to check "both tool capability flags" in `/props`; only `supports_tool_calls` is read
- [#212681](https://github.com/openclaw/openclaw/issues/212681) Clearing a finished durable command unlinks a log its child is still writing
- [#212445](https://github.com/openclaw/openclaw/issues/212445) [Docs Bug]: local-models.md says the context guard warns below 20% and blocks below 10%; only the 8k and 4k floors apply
- [#212714](https://github.com/openclaw/openclaw/issues/212714) [Bug]: Gateway TLS reload serves a renewed certificate before its notBefore time, breaking new connections
- [#212383](https://github.com/openclaw/openclaw/issues/212383) [Bug]: Doctor calls the `maxTokens: 4096` that llama.cpp media setup writes a "former onboarding default" and suggests removing it
- [#212379](https://github.com/openclaw/openclaw/issues/212379) [Bug]: Side chat fails with "No utility model is configured for this session" on a local-only setup, though docs say it uses the primary model
- [#212290](https://github.com/openclaw/openclaw/issues/212290) [Bug]: `/model status` shows `auth: missing` for a working local provider with `auth: "none"`
- [#212400](https://github.com/openclaw/openclaw/issues/212400) [Bug]: LM Studio memory embeddings silently ignore `memory.search.outputDimensionality`
- [#212389](https://github.com/openclaw/openclaw/issues/212389) [Docs Bug]: LM Studio quick start never says to load a model, but setup stops with "No loaded LM Studio LLM models were found"
- [#212422](https://github.com/openclaw/openclaw/issues/212422) [Bug]: `compat.strictMessageKeys: true` strips `tool_calls` and `tool_call_id` from history while tools are still sent
- [#212716](https://github.com/openclaw/openclaw/issues/212716) Home and End sent to a Bash prompt do not move to the ends of the line
- [#212378](https://github.com/openclaw/openclaw/issues/212378) [Bug]: vLLM `"vllm/*"` model discovery ignores the provider's configured `headers`, so a server that needs one is never listed
- [#212402](https://github.com/openclaw/openclaw/issues/212402) [Bug]: "Unknown model: vllm/…" says vLLM requires authentication and to set `VLLM_API_KEY` when the key is already set
- [#212407](https://github.com/openclaw/openclaw/issues/212407) [Bug]: vLLM setup saves `reasoning: false` for a model ID that discovery marks as a reasoning model
- [#212409](https://github.com/openclaw/openclaw/issues/212409) [Bug]: Per-agent `memory.search.provider` override keeps the global model, so Ollama is asked for `text-embedding-3-small`
- [#212684](https://github.com/openclaw/openclaw/issues/212684) [Bug]: Gateway crash report loses the systemd invocation ID in external supervisor mode
- [#212510](https://github.com/openclaw/openclaw/issues/212510) A shared-state read can reject a SQLite database being created for the first time
- [#212387](https://github.com/openclaw/openclaw/issues/212387) [Docs Bug]: local-models.md says XML-style tool text stays as text; `<function=bash>` text runs the `exec` tool
- [#211782](https://github.com/openclaw/openclaw/issues/211782) [Bug]: `openclaw memory index` reports "Memory index updated… 0 files indexed" and exits 0 when managed local embeddings fail
- [#148701](https://github.com/openclaw/openclaw/issues/148701) [Bug]: cloud discovery blocks ready nodes in New Session
- [#212474](https://github.com/openclaw/openclaw/issues/212474) bug(doctor): WSL2 cannot enable agent exec cgroup isolation (io controller not delegated); fixHint suggests a service drop-in that cannot help
- [#212617](https://github.com/openclaw/openclaw/issues/212617) [Bug]: Chat shows “agent run failed” when the reply watchdog knows why it stopped a turn
- [#212553](https://github.com/openclaw/openclaw/issues/212553) Remote QR pairing prints a code the target Gateway rejects
- [#212508](https://github.com/openclaw/openclaw/issues/212508) An unrelated approval write can block an approved dispatch to a paired node
- [#212599](https://github.com/openclaw/openclaw/issues/212599) Headless reinstall warns about a failed Gateway refresh with the published CLI
- [#212682](https://github.com/openclaw/openclaw/issues/212682) [Bug]: Codex thread is replaced whenever a session alternates channel turns and Gateway agent turns (sender tool policy changes the fingerprint)
- [#212459](https://github.com/openclaw/openclaw/issues/212459) Populated 2026.12.2 installs with a PostgreSQL agent store roll back when upgrading to main
- [#212622](https://github.com/openclaw/openclaw/issues/212622) OpenShell mirror silently loses a sandbox file that replaces a folder containing a host symlink
- [#211741](https://github.com/openclaw/openclaw/issues/211741) [Bug]: A local model reply that is only reasoning ends as "No answer was returned" with no cause
- [#211692](https://github.com/openclaw/openclaw/issues/211692) [Bug]: Interrupted managed llama.cpp download leaves a .partial file that is never cleaned up or resumed
- [#212619](https://github.com/openclaw/openclaw/issues/212619) [Bug]: Bold or italic inline code shows its asterisks inside the code on WhatsApp, Slack and Google Chat
- [#212241](https://github.com/openclaw/openclaw/issues/212241) [Bug]: The installed npm package on main exceeds the published-updater entry budget again
- [#195536](https://github.com/openclaw/openclaw/issues/195536) Workers: sessions hosted on a node silently lose exec when the exec host is node
- [#212249](https://github.com/openclaw/openclaw/issues/212249) [Bug]: Run Now after starting a local model server is skipped again with the old ECONNREFUSED for up to 5 minutes
- [#212471](https://github.com/openclaw/openclaw/issues/212471) [Bug]: openclaw status reports the global gateway from an isolated state dir while the session's model endpoint is down
- [#212601](https://github.com/openclaw/openclaw/issues/212601) [Bug]: A nested Claude CLI agent loses the screenshot from the first chat message
- [#212468](https://github.com/openclaw/openclaw/issues/212468) [Bug]: acpx adapter wrappers hard-code installedBinPath into ephemeral plugin-captures build dir; Claude/Codex ACP launches fall back to npm exec and fail after prune
- [#200614](https://github.com/openclaw/openclaw/issues/200614) [Bug]: Docked Web Inspector flickers in the macOS Dashboard
- [#212585](https://github.com/openclaw/openclaw/issues/212585) Removed background commands get a false shutdown notice after a Gateway restart
- [#212600](https://github.com/openclaw/openclaw/issues/212600) Slack shows “Completed” on a queued follow-up that failed
- [#211504](https://github.com/openclaw/openclaw/issues/211504) [Bug]: Concurrent requests on lean-profile Gateways repeatedly rotate and respawn session-store workers
- [#212537](https://github.com/openclaw/openclaw/issues/212537) Settings reports a rejected Anthropic key as verified when the environment key works
- [#212579](https://github.com/openclaw/openclaw/issues/212579) Web chat Find keeps the matching reply but leaves its Markdown section closed
- [#211584](https://github.com/openclaw/openclaw/issues/211584) [Bug]: Memory search blames a settings change and returns nothing when Ollama's /api/tags fails
- [#212584](https://github.com/openclaw/openclaw/issues/212584) [Bug]: Changing the Telegram chat for an automation failure alert keeps the previous chat’s topic
- [#201036](https://github.com/openclaw/openclaw/issues/201036) openclaw logs --limit/--max-bytes behaves differently per delivery path and the help documents no cap
- [#212507](https://github.com/openclaw/openclaw/issues/212507) [Bug]: Managed Chrome is orphaned after a hard Gateway crash+restart — browser stop returns success but never kills it, and its CDP port stays open
- [#203157](https://github.com/openclaw/openclaw/issues/203157) [Bug]: Worker sessions discard the whole model response when a single assistant message exceeds the 64KB transcript frame cap ("Worker inference result exceeds the transcript message limit.")
- [#212563](https://github.com/openclaw/openclaw/issues/212563) Headless shell reinstall starts a deliberately stopped Linux Gateway
- [#212522](https://github.com/openclaw/openclaw/issues/212522) A session-following reminder makes a failed update rewind compatible agent databases
- [#212511](https://github.com/openclaw/openclaw/issues/212511) Gateway hard-kill restart test times out before the second checkpoint
- [#212470](https://github.com/openclaw/openclaw/issues/212470) [Bug]: openclaw logs --follow cannot work in agent --local mode: demands gateway credentials, tails the global gateway, and exits 0
- [#204616](https://github.com/openclaw/openclaw/issues/204616) [Bug]: Prepared image reserves are destroyed when standing demand validation is temporarily unavailable
- [#212485](https://github.com/openclaw/openclaw/issues/212485) Windows: forced Gateway reinstall onto an occupied port takes the working Gateway offline
- [#132473](https://github.com/openclaw/openclaw/issues/132473) Cloud provisioning Retry retains the failed attempt elapsed timer
- [#212530](https://github.com/openclaw/openclaw/issues/212530) Chat asks me to retry an automation I just deleted
- [#212456](https://github.com/openclaw/openclaw/issues/212456) Cloud worker: after sessions.abort, queued follow-up waits forever on turn claim when recovery fails with 'already applied and awaits fence acceptance'
- [#200021](https://github.com/openclaw/openclaw/issues/200021) Linux cloud worker resume crashes with raw errno (kill EPERM, procfs ENOENT) when the saved node.pid is stale
- [#212514](https://github.com/openclaw/openclaw/issues/212514) Gateway reports TLS renewal success with the wrong intermediate and breaks fresh connections
- [#198461](https://github.com/openclaw/openclaw/issues/198461) [Bug]: Managed GitHub worker identity overrides credential helpers for non-GitHub remotes
- [#211135](https://github.com/openclaw/openclaw/issues/211135) [Bug]: Session-row preview shows literal tool-call markup from an unsuccessful text-only finalizer
- [#212342](https://github.com/openclaw/openclaw/issues/212342) Memory backfill rereads the entire transcript for every batch when the Gateway is running
- [#212016](https://github.com/openclaw/openclaw/issues/212016) Finished automation results are hard to find in the Control UI
- [#212198](https://github.com/openclaw/openclaw/issues/212198) [Bug]: Replying under Slack compact progress starts a second session and leaves a deleted thread parent
- [#212341](https://github.com/openclaw/openclaw/issues/212341) [Bug]: A paired node forgets its certificate pin when reconnecting with --host ::1
- [#212437](https://github.com/openclaw/openclaw/issues/212437) [Bug]: Chat history loses the reason a turn failed when auto-compaction is rejected
- [#212446](https://github.com/openclaw/openclaw/issues/212446) Installing a Git plugin from ./ or ../ tries GitHub instead of the local repository
- [#212225](https://github.com/openclaw/openclaw/issues/212225) A hidden Claude CLI fork starts without the screenshot pasted in the first parent turn
- [#212385](https://github.com/openclaw/openclaw/issues/212385) Pinning an Ollama image model uses the chat credential instead of its configured vision profile
- [#212375](https://github.com/openclaw/openclaw/issues/212375) macOS native chat conversation sends replies with no link and no quote
- [#212265](https://github.com/openclaw/openclaw/issues/212265) Chat search finds the end of a long message, but Review cuts it off after /clear
- [#212274](https://github.com/openclaw/openclaw/issues/212274) [Bug]: SQLite maintenance ownership verification fails on Android PRoot
- [#212211](https://github.com/openclaw/openclaw/issues/212211) Clearing a chat breaks search results from its earlier transcripts
- [#212368](https://github.com/openclaw/openclaw/issues/212368) A canceled Slack thread lookup can keep another thread waiting after retry
- [#212082](https://github.com/openclaw/openclaw/issues/212082) Opening a pinned Dashboard in a new tab can open Chat instead
- [#212353](https://github.com/openclaw/openclaw/issues/212353) [Bug]: Web chat Find leaves matching lines hidden in collapsed code blocks
- [#212143](https://github.com/openclaw/openclaw/issues/212143) Linux Quick Chat keeps showing Interrupted when a reply finishes while disconnected
- [#212220](https://github.com/openclaw/openclaw/issues/212220) TUI: changing Show thinking in Settings erases the visible /btw answer
- [#212227](https://github.com/openclaw/openclaw/issues/212227) Control UI: Default disappears from the chat model picker after switching to Codex
- [#212405](https://github.com/openclaw/openclaw/issues/212405) Removed durable background commands reappear in the process list after a Gateway restart
- [#212404](https://github.com/openclaw/openclaw/issues/212404) Editing a running hourly reminder into a one-shot loses a queued notice
- [#211425](https://github.com/openclaw/openclaw/issues/211425) [Bug]: Ollama setup offers a 9.6 GB model download when it cannot list installed models
- [#211910](https://github.com/openclaw/openclaw/issues/211910) [Bug]: Ollama model listed in config as the docs show (`params.keep_alive` only) is sent without `num_ctx`
- [#204148](https://github.com/openclaw/openclaw/issues/204148) [Bug]: message tool send batched with other tool calls ends the turn and drops the sibling results
- [#212262](https://github.com/openclaw/openclaw/issues/212262) [Bug]: `infer model run --local --thinking <level>` sends no `think` to native Ollama for any level except `off`
- [#211485](https://github.com/openclaw/openclaw/issues/211485) [Bug]: Unattended Ollama setup requests a model download when it cannot list installed models
- [#211790](https://github.com/openclaw/openclaw/issues/211790) [Bug]: Custom-provider setup re-run with a trailing slash in the base URL creates a duplicate `-2` provider
- [#211533](https://github.com/openclaw/openclaw/issues/211533) [Bug]: Custom OpenAI-compatible server on localhost gets the 30 s remote setup check, not the 90 s local one
- [#211648](https://github.com/openclaw/openclaw/issues/211648) [Bug]: Local server with a smaller real context than the saved 128,000 dead-ends in "Context overflow… Try /reset"; auto-compaction finds nothing to compact
- [#212306](https://github.com/openclaw/openclaw/issues/212306) web_fetch refuses CSV downloads served with Excel’s content type
- [#211668](https://github.com/openclaw/openclaw/issues/211668) [Bug]: Ollama chat with a model that is not pulled says "Choose another model" instead of suggesting ollama pull
- [#211656](https://github.com/openclaw/openclaw/issues/211656) [Bug]: Any HTTP 400 mentioning "role" from a local server is shown as "Message ordering conflict… use /new"
- [#211917](https://github.com/openclaw/openclaw/issues/211917) [Bug]: Node < 20 crashes at startup inside the Node-runtime recovery path — toSorted is not a function
- [#212263](https://github.com/openclaw/openclaw/issues/212263) [Bug]: Custom provider on a bare hostname with `apiKey: "ollama-local"` fails with "No API key found", though docs say it is accepted
- [#211680](https://github.com/openclaw/openclaw/issues/211680) [Bug]: Managed llama.cpp chat model with a missing file fails with "OpenClaw couldn't finish this reply" and no recovery step
- [#211523](https://github.com/openclaw/openclaw/issues/211523) [Bug]: Ollama setup says the server could not be reached when the base URL is typed without http://
- [#211540](https://github.com/openclaw/openclaw/issues/211540) [Docs Bug]: "Cold local model times out" advice sets timeoutSeconds to the value loopback models already get
- [#212264](https://github.com/openclaw/openclaw/issues/212264) [Bug]: Release launcher exits 1 when its child is signalled during a systemd stop, so the unit ends failed
- [#205486](https://github.com/openclaw/openclaw/issues/205486) [Bug]: /reasoning on or stream queues "Reasoning ON - include <think>." into the next turn, and Anthropic refuses it as reasoning_extraction for the rest of the session
- [#212295](https://github.com/openclaw/openclaw/issues/212295) A daily reminder outside its active hours can take a notice away from the next session turn
- [#212286](https://github.com/openclaw/openclaw/issues/212286) Linux node with computer control enabled cannot reconnect to a protocol-v3 Gateway
- [#211722](https://github.com/openclaw/openclaw/issues/211722) [Bug]: `openclaw models set <bare-id>` saves `openai/<id>` when a configured local provider is the only one that lists the model
- [#211490](https://github.com/openclaw/openclaw/issues/211490) [Bug]: Managed llama.cpp model download is cut off after 30 minutes and restarts from zero
- [#212148](https://github.com/openclaw/openclaw/issues/212148) PostgreSQL chat search returns a digest-only preview instead of the matching line
- [#211785](https://github.com/openclaw/openclaw/issues/211785) [Bug]: The documented `extra_body.tool_choice: "required"` override is sent on requests that have no tools
- [#211488](https://github.com/openclaw/openclaw/issues/211488) [Bug]: Scheduled jobs on an on-demand local model server are skipped as "provider down" instead of starting the server
- [#211695](https://github.com/openclaw/openclaw/issues/211695) [Bug]: Tool call with arguments sent as a JSON object fails the turn with a TypeError and a generic reply
- [#212355](https://github.com/openclaw/openclaw/issues/212355) [Bug]: Wear OS keeps retrying a stopped message after reconnecting
- [#211512](https://github.com/openclaw/openclaw/issues/211512) [Bug]: A second request can stop a local model server that is still answering the first one
- [#212298](https://github.com/openclaw/openclaw/issues/212298) A teammate mention sent while the agent starts can be rewound out of chat history
- [#212352](https://github.com/openclaw/openclaw/issues/212352) Update failure: staging (2026.12.1)
- [#212272](https://github.com/openclaw/openclaw/issues/212272) Discord: clicking a single-use button in a bound thread can disable it without sending the callback
- [#211603](https://github.com/openclaw/openclaw/issues/211603) [Docs Bug]: Ollama page says baseURL is accepted, but config validation rejects it
- [#212332](https://github.com/openclaw/openclaw/issues/212332) Cron agent-turn jobs fail with opaque "Session event execution failed" after auth-profile migration until a per-job inference account is recorded
- [#212282](https://github.com/openclaw/openclaw/issues/212282) Durable command exit notification says saved output was discarded
- [#212215](https://github.com/openclaw/openclaw/issues/212215) [Feature]: Omit theme and terminal agent tools when their respective features are disabled
- [#212208](https://github.com/openclaw/openclaw/issues/212208) [Bug]: A refused pinned update switches the saved release channel
- [#212266](https://github.com/openclaw/openclaw/issues/212266) Control UI: render LaTeX/KaTeX in chat messages (katex option exists but is disabled)
- [#211831](https://github.com/openclaw/openclaw/issues/211831) [Bug]: subagent registry sweep retries forever when the child's agent was removed from config (sessions.delete: Unknown agent id)
- [#212006](https://github.com/openclaw/openclaw/issues/212006) Update rolled back because another Gateway on the same release launcher restarted
- [#212149](https://github.com/openclaw/openclaw/issues/212149) Workspace-only read cannot open the full log of its own durable command
- [#212178](https://github.com/openclaw/openclaw/issues/212178) [Bug]: openai provider models with ids starting with "openai/" fail with "Unable to materialize ... for its prepared api-key route"
- [#211337](https://github.com/openclaw/openclaw/issues/211337) A graceful restart can lose an acknowledged follow-up before its reply starts
- [#211925](https://github.com/openclaw/openclaw/issues/211925) [Bug]: fal lists unsupported video settings for MiniMax Live and HeyGen
- [#212098](https://github.com/openclaw/openclaw/issues/212098) WhatsApp: using /help makes the next mention forget earlier group messages
- [#212049](https://github.com/openclaw/openclaw/issues/212049) session_status reports the session's stored thinking level during a run that has a per-run override
- [#212023](https://github.com/openclaw/openclaw/issues/212023) Rerunning install.sh moves a Gateway installed with --port back to 18789
- [#212078](https://github.com/openclaw/openclaw/issues/212078) Setup pins the provider API on other saved models when one model is changed to text-only
- [#212117](https://github.com/openclaw/openclaw/issues/212117) Custom model setup asks whether InternVL3 can accept images
- [#209620](https://github.com/openclaw/openclaw/issues/209620) [Release]: Bind gbrain npm trusted publishing and investigate ENEEDAUTH deferral
- [#212044](https://github.com/openclaw/openclaw/issues/212044) [Bug]: A hidden Claude CLI fork gets the spawning message’s text but not its pasted screenshot
- [#212088](https://github.com/openclaw/openclaw/issues/212088) Ollama: view_image sends the PNG to the chat server instead of the configured vision server
- [#212102](https://github.com/openclaw/openclaw/issues/212102) Changing an hourly reminder to a one-shot drops its queued notice
- [#211985](https://github.com/openclaw/openclaw/issues/211985) [Bug]: Reply-stall watchdog (~360 s) silently aborts healthy CLI-backend turns — native agy/Claude-CLI tool activity produces no semantic progress; auto-continuation replay livelocks
- [#212103](https://github.com/openclaw/openclaw/issues/212103) Process paste adds escape bytes to a plain answer after a terminal reset
- [#212048](https://github.com/openclaw/openclaw/issues/212048) Google Interactions: a tool result with empty text makes every Gemini turn fail with HTTP 400
- [#212077](https://github.com/openclaw/openclaw/issues/212077) Classic setup saves changes before reporting a required database migration after a manual upgrade
- [#211885](https://github.com/openclaw/openclaw/issues/211885) [Bug]: Custom-provider setup saves Mistral Small 3.x, Llama 4 and Phi-4-multimodal as known text-only models, so setup never asks about image input
- [#212021](https://github.com/openclaw/openclaw/issues/212021) Chat history search can return an excerpt without the matching word
- [#212025](https://github.com/openclaw/openclaw/issues/212025) Rerunning the regular Linux installer starts a Gateway I explicitly stopped
- [#211980](https://github.com/openclaw/openclaw/issues/211980) Old worker runtimes can leave too little room to unpack the next runtime
- [#211952](https://github.com/openclaw/openclaw/issues/211952) Generated session names retain “Título” when the provider uses a fullwidth colon
- [#211927](https://github.com/openclaw/openclaw/issues/211927) [Bug]: Update staging toast overlays a stale task-progress card
- [#211977](https://github.com/openclaw/openclaw/issues/211977) Send now is missing while chat waits on a background command
- [#211639](https://github.com/openclaw/openclaw/issues/211639) [Docs Bug]: Session JSON example uses model values that do not match the CLI
- [#211963](https://github.com/openclaw/openclaw/issues/211963) Managed proxy injects bracketed IPv6 `[::1]` into `no_proxy`, breaking Python httpx child processes
- [#211947](https://github.com/openclaw/openclaw/issues/211947) [Bug]: Managed draft publication adds a commit without DCO sign-off
- [#193126](https://github.com/openclaw/openclaw/issues/193126) IMAP sender gate rejects valid comments around a trusted authserv-id
- [#211873](https://github.com/openclaw/openclaw/issues/211873) Worker processes ignore OPENCLAW_PROXY_URL: sessions on proxy-only nodes fail with `worker could not reach gateway … ENOTFOUND`
- [#212035](https://github.com/openclaw/openclaw/issues/212035) Wear OS blocks the next message after retrying a stopped reply
- [#211497](https://github.com/openclaw/openclaw/issues/211497) [Bug]: Ollama reply text is dropped from the assistant message when the stream fails or is stopped mid-answer
- [#211996](https://github.com/openclaw/openclaw/issues/211996) [Bug]: Gateway accepts an incomplete CA bundle during renewal and new clients cannot connect
- [#211984](https://github.com/openclaw/openclaw/issues/211984) Ollama image descriptions go to the chat server instead of the configured vision server
- [#211658](https://github.com/openclaw/openclaw/issues/211658) Install the npm update tarball into an empty staging prefix instead of reinstalling inside it
- [#211994](https://github.com/openclaw/openclaw/issues/211994) Shortening a reminder’s interval leaves its queued notice waiting for the old time
- [#200642](https://github.com/openclaw/openclaw/issues/200642) web_fetch returns a PDF as raw bytes instead of its text
- [#212024](https://github.com/openclaw/openclaw/issues/212024) Update failure: updater-runtime-retention (2026.10.2)
- [#211970](https://github.com/openclaw/openclaw/issues/211970) Chat search finds an earlier message after an idle reset but cannot open it
- [#211891](https://github.com/openclaw/openclaw/issues/211891) [Bug]: `openclaw infer embedding create` uses OpenAI when `memory.search.provider` is a local provider
- [#211919](https://github.com/openclaw/openclaw/issues/211919) [Bug]: Gateway does not handle SIGHUP — terminates immediately with no graceful drain, leaves -wal/-shm
- [#211902](https://github.com/openclaw/openclaw/issues/211902) [Bug]: LM Studio: `infer model run --local` skips the model preload that agent turns do, so it fails when the model is not loaded
- [#211812](https://github.com/openclaw/openclaw/issues/211812) [Docs Bug]: Models FAQ says context-overflow errors never reach model fallback, but they do once recovery is exhausted
- [#211942](https://github.com/openclaw/openclaw/issues/211942) [Bug]: Periphery can reject completed iOS and macOS reports before comparing them
- [#211959](https://github.com/openclaw/openclaw/issues/211959) Wear OS skips a repeated message after the phone reconnects
- [#211904](https://github.com/openclaw/openclaw/issues/211904) [Bug]: ACP session/prompt on claude-cli runtime returns end_turn at the first text delta after a tool call; rest of the reply is never streamed
- [#211960](https://github.com/openclaw/openclaw/issues/211960) CI: Responses teardown test exits before its first request
- [#211845](https://github.com/openclaw/openclaw/issues/211845) Windows: health and channel probes time out when the Gateway listener is the release launcher's child

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 268,396 · **Open issues:** 54,550 · **Last push:** <1h ago

On December 4, 2026, Hermes Agent released version canary.20261204T064749Z-v0.23.6, which includes updates for macOS on Apple Silicon. Notably, merged pull requests introduced several enhancements, including performance improvements for desktop tool outputs and a new interactive MCP picker that unifies plugin server enable/disable functionality. Additionally, type checks were integrated for Python and TypeScript edits, bolstering code quality and consistency. Among the newly reported issues, a bug was identified concerning the Matrix adapter's handling of NO_PROXY settings, which could affect connectivity to homeservers.

#### 🚀 New Releases
- [canary.20261204T064749Z-v0.23.6](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261204T064749Z-v0.23.6) Hermes Agent canary canary.20261204T064749Z-v0.23.6

#### ✅ Merged PRs
- [#164354](https://github.com/NousResearch/hermes-agent/pull/164354) perf(sessions,desktop): send tool output previews on initial page with on-demand expand (HADESK-352)
- [#164395](https://github.com/NousResearch/hermes-agent/pull/164395) Catalog: hermes-tag loads again on Hermes releases where Feishu/DingTalk are plugins (re-pin to v0.5.1)
- [#162852](https://github.com/NousResearch/hermes-agent/pull/162852) feat(lsp): Python and TypeScript edits checked by ty and tsrs, with fallback to pyright/tsserver
- [#164080](https://github.com/NousResearch/hermes-agent/pull/164080) ci(lint): block pull requests on new production ty errors
- [#164081](https://github.com/NousResearch/hermes-agent/pull/164081) fix(ts): typecheck ui-tui tests and wire website typecheck into CI
- [#164086](https://github.com/NousResearch/hermes-agent/pull/164086) perf(dev): run changed-files pre-push checks in under 3 seconds
- [#164096](https://github.com/NousResearch/hermes-agent/pull/164096) ci(timings): add standalone per-lane execution budget ratchet
- [#164155](https://github.com/NousResearch/hermes-agent/pull/164155) fix(typing): eliminate invalid-explicit-return and invalid-assignment in hermes_cli/
- [#164115](https://github.com/NousResearch/hermes-agent/pull/164115) perf(desktop): default pure .test.ts suites to ui-node with header discovery
- [#164358](https://github.com/NousResearch/hermes-agent/pull/164358) fix(desktop,web): Webapp MCP OAuth uses gateway public callback (salvage #157470)
- [#164385](https://github.com/NousResearch/hermes-agent/pull/164385) plugin-catalog: Laso Finance listed as community, with its identity sharing disclosed
- [#163891](https://github.com/NousResearch/hermes-agent/pull/163891) feat(mcp): add interactive /mcp picker and unified plugin MCP server enable/disable

#### 🐛 New Issues
- [#164320](https://github.com/NousResearch/hermes-agent/issues/164320) [Bug]: Matrix adapter ignores NO_PROXY for the homeserver (resolve_proxy_url called without target_hosts) `type/bug` `comp/plugins` `tool/file` `platform/matrix` 💬2
- [#164224](https://github.com/NousResearch/hermes-agent/issues/164224) [UX]: Desktop redesign — "Release to collapse" hint is pinned to the window corner, not near the drag `type/feature` `P4` `comp/desktop` `desktop/shell` 💬1
- [#164206](https://github.com/NousResearch/hermes-agent/issues/164206) [Bug]: Desktop redesign right-panel toggle sits far inboard when the panel is closed on Windows `type/bug` `P3` `comp/desktop` `desktop/files` 💬1
- [#164219](https://github.com/NousResearch/hermes-agent/issues/164219) [Bug]: Desktop redesign — the "Advanced" crumb in Settings looks clickable but does nothing `type/bug` `tool/file` `P3` `comp/desktop` 💬1
- [#164218](https://github.com/NousResearch/hermes-agent/issues/164218) [Bug]: Desktop redesign — agent artwork buttons wrap onto a second, misaligned row `type/bug` `tool/file` `P3` `comp/desktop` 💬1
- [#164223](https://github.com/NousResearch/hermes-agent/issues/164223) [UX]: Desktop redesign — page titles sit at different positions on different pages `type/feature` `P3` `comp/desktop` `area/webapp` 💬1
- [#164259](https://github.com/NousResearch/hermes-agent/issues/164259) Desktop redesign: the embedded browser pane has no tab or close control, so it can't be closed once opened `type/bug` `P2` `comp/desktop` `desktop/shell` 💬1
- [#164405](https://github.com/NousResearch/hermes-agent/issues/164405) Gateway restart mid-turn pauses conversations indefinitely on messaging platforms — the unknown_execution fence costs more than it protects `type/bug` `comp/gateway` `platform/discord` `P2`
- [#164402](https://github.com/NousResearch/hermes-agent/issues/164402) [Feature]: Desktop (redesign) — split panes render a 28px tab strip while the un-split chat bar is 48px; consider one consistent density `type/bug` `P3` `comp/desktop` `desktop/shell`
- [#164399](https://github.com/NousResearch/hermes-agent/issues/164399) [Bug]: Desktop redesigned composer paints its placeholder over live IME preedit text `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#164393](https://github.com/NousResearch/hermes-agent/issues/164393) [Feature]: Let one profile list, pause and resume another profile's scheduled jobs, with permission `type/feature` `comp/cron` `P3` `area/profiles`
- [#164392](https://github.com/NousResearch/hermes-agent/issues/164392) [Feature]: Track when a session has read outside content, keep it through compression, and expose it to plugins and memory `type/feature` `comp/agent` `tool/web` `tool/delegate`
- [#164394](https://github.com/NousResearch/hermes-agent/issues/164394) [Feature]: Native Windows support for the bundled xurl (X) skill `type/feature` `comp/tools` `tool/skills` `P3`
- [#164391](https://github.com/NousResearch/hermes-agent/issues/164391) [Feature]: When a skill write is refused, stage it as a proposal for approval instead of dropping the lesson `type/feature` `comp/tools` `tool/skills` `P3`
- [#164383](https://github.com/NousResearch/hermes-agent/issues/164383) feat(hooks): carry subagent identity (subagent_id / parent_session_id) in tool & api hook payloads `type/feature` `comp/cli` `tool/delegate` `P3`
- [#164381](https://github.com/NousResearch/hermes-agent/issues/164381) HERMES_HOME overlay launch rebinds the shared checkout launcher to the overlay's ephemeral store Python `type/bug` `comp/cli` `P2` `area/install-update`
- [#164377](https://github.com/NousResearch/hermes-agent/issues/164377) Desktop redesign: the back arrow on Account & Plan → Plans always goes to Overview `type/bug` `P2` `comp/desktop` `desktop/settings`
- [#164376](https://github.com/NousResearch/hermes-agent/issues/164376) Desktop redesign: only half of the left nav resize handle can be grabbed while Settings or another overlay page is open `type/bug` `P2` `comp/desktop` `comp/dashboard`
- [#164375](https://github.com/NousResearch/hermes-agent/issues/164375) Desktop redesign: Library All tab draws the "Files" section header over the bottom of the image cards `type/bug` `P3` `comp/dashboard` `area/webapp`
- [#164374](https://github.com/NousResearch/hermes-agent/issues/164374) [Bug]: Bedrock context table has no amazon.ergo-1.0 entry — 1M window silently capped to 128K, compaction 8x early `type/bug` `comp/agent` `tool/file` `provider/bedrock`
- [#164214](https://github.com/NousResearch/hermes-agent/issues/164214) [Bug]: Desktop Library fills up with the agent's working files and logs, repeated per chat `type/bug` `P2` `comp/desktop` `desktop/files`
- [#164369](https://github.com/NousResearch/hermes-agent/issues/164369) skill_linter: advisory dated-narration rule (Part of #75909) `type/feature` `comp/tools` `tool/file` `tool/skills`
- [#164254](https://github.com/NousResearch/hermes-agent/issues/164254) [Feature]: Desktop Agents page: show each agent's model on its card and change it from there `type/feature` `area/config` `P3` `comp/desktop`
- [#164367](https://github.com/NousResearch/hermes-agent/issues/164367) Model selector exposes no generative models - all selectable models are text-output only (image/video/audio-output models hidden behind manual Add Custom Model) `type/feature` `tool/vision` `provider/openrouter` `P2`

#### 🔒 Closed Issues
- [#64131](https://github.com/NousResearch/hermes-agent/issues/64131) Background curator skill_manage loop reports repeated guard/schema failures
- [#71636](https://github.com/NousResearch/hermes-agent/issues/71636) [Bug]: Signal adapter's SSE endpoint (/v1/events) doesn't exist in signal-cli-rest-api 0.100 (native or json-rpc mode) — incoming messages never delivered
- [#72408](https://github.com/NousResearch/hermes-agent/issues/72408) vars(response) crashes with TypeError when response is a plain dict, masking the real "malformed provider response" error
- [#60997](https://github.com/NousResearch/hermes-agent/issues/60997) fix: HERMES_CRON_SESSION env var leaks into global process context, blocking execute_code in user sessions
- [#61981](https://github.com/NousResearch/hermes-agent/issues/61981) Gateway status reports "stopped" for systemd-managed profile gateways
- [#97597](https://github.com/NousResearch/hermes-agent/issues/97597) [Bug] Feishu adapter passes extra_ua_tags unconditionally — hard crash (TypeError) when lark-oapi < 1.6.8; feishu extra is not enforced or checked
- [#81543](https://github.com/NousResearch/hermes-agent/issues/81543) fix(skills): SKILL.md size ratchet red — research/research-paper-writing/SKILL.md exceeds 100,000 char limit
- [#48404](https://github.com/NousResearch/hermes-agent/issues/48404) [Feature]: In-Session Raw/Compressed View Toggle (Desktop + TUI)
- [#164224](https://github.com/NousResearch/hermes-agent/issues/164224) [UX]: Desktop redesign — "Release to collapse" hint is pinned to the window corner, not near the drag
- [#164206](https://github.com/NousResearch/hermes-agent/issues/164206) [Bug]: Desktop redesign right-panel toggle sits far inboard when the panel is closed on Windows
- [#164219](https://github.com/NousResearch/hermes-agent/issues/164219) [Bug]: Desktop redesign — the "Advanced" crumb in Settings looks clickable but does nothing
- [#164218](https://github.com/NousResearch/hermes-agent/issues/164218) [Bug]: Desktop redesign — agent artwork buttons wrap onto a second, misaligned row
- [#164223](https://github.com/NousResearch/hermes-agent/issues/164223) [UX]: Desktop redesign — page titles sit at different positions on different pages
- [#164259](https://github.com/NousResearch/hermes-agent/issues/164259) Desktop redesign: the embedded browser pane has no tab or close control, so it can't be closed once opened
- [#121689](https://github.com/NousResearch/hermes-agent/issues/121689) False positive: role_pretend threat pattern blocks legitimate SOUL.md persona files on negated statements
- [#164214](https://github.com/NousResearch/hermes-agent/issues/164214) [Bug]: Desktop Library fills up with the agent's working files and logs, repeated per chat

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,228 · **Open issues:** 11,844 · **Last push:** <1h ago

On December 5, 2026, there were no new releases for vLLM; however, several important merged pull requests enhanced its functionality. Notably, PR #54347 introduced support for sequence parallelism combined with pipeline parallelism, which could improve performance for complex models. Additionally, PR #71783 implemented optimizations for the small-M HC up/gate/mix kernel on SM120, while PR #69442 updated the ROCm integration to bump AITER to version v0.1.30.post2. Among new issues, #71938 raised concerns about `ShmTensorArena.write_tensor`, indicating that it copies large tensors on the engine step critical path, potentially stalling running requests, marking it as a significant area for improvement.

#### ✅ Merged PRs
- [#59909](https://github.com/vllm-project/vllm/pull/59909) [Core] Release the CUDA graph pool on sleep instead of backing it up
- [#54347](https://github.com/vllm-project/vllm/pull/54347) [Kimi K3] Support sequence parallelism with pipeline parallelism
- [#66927](https://github.com/vllm-project/vllm/pull/66927) [Core][DP] Add a cost-based cross-DP prefill hold
- [#71999](https://github.com/vllm-project/vllm/pull/71999) [Bugfix][Qwen4Exp] Pass quant_config to the MTP lm_head
- [#71287](https://github.com/vllm-project/vllm/pull/71287) [Spec Decode] Enable adaptive verification for HY4 Flash DFly
- [#71431](https://github.com/vllm-project/vllm/pull/71431) [Refactor][MoE] Use FlashInfer's public expert-weight accessor
- [#71974](https://github.com/vllm-project/vllm/pull/71974) [Perf][Qwen4Exp] Add SM121 TP=1 and TP=2 skinny GEMM plans for Qwen4-35B-A3B
- [#67139](https://github.com/vllm-project/vllm/pull/67139) [Bugfix][Frontend] Refuse new /v1/realtime sessions during shutdown.
- [#71890](https://github.com/vllm-project/vllm/pull/71890) [CI] Spawn LoRA test processes to avoid inherited CUDA caches
- [#71783](https://github.com/vllm-project/vllm/pull/71783) [Perf][Qwen4Exp] Use the small-M HC up/gate/mix kernel on SM120
- [#69442](https://github.com/vllm-project/vllm/pull/69442) [ROCm] Bump AITER to v0.1.30.post2
- [#65169](https://github.com/vllm-project/vllm/pull/65169) [Bugfix][Reasoning] kimi_k3: return the reply as content when the think channel is skipped
- [#69927](https://github.com/vllm-project/vllm/pull/69927) [Bugfix] Measure a step of many short prompts when sizing the extensible KV cache
- [#69734](https://github.com/vllm-project/vllm/pull/69734) [ROCm][Perf][MiniMax-M3.1] Mono decode over the NVFP4 K/V and index caches
- [#71689](https://github.com/vllm-project/vllm/pull/71689) [ROCm][CI] Add GPQA eval entries for gfx1151 (Strix Halo) and gfx1201 (R9700/Navi48)

#### 🐛 New Issues
- [#71938](https://github.com/vllm-project/vllm/issues/71938) [Performance]: `ShmTensorArena.write_tensor` copies large tensors on the engine step critical path stalling every running request `performance` 💬6
- [#71763](https://github.com/vllm-project/vllm/issues/71763) [Bug]: scheduler_reserve_full_isl admits long prompts past the KV cache and preempts them, with chunked prefill 💬4
- [#71937](https://github.com/vllm-project/vllm/issues/71937) [Bug]: Startup OOM in profile_adaptive_verification after the extensible KV cache is extended `bug` `rocm` 💬2
- [#71872](https://github.com/vllm-project/vllm/issues/71872) Forced VLLM_FLASHINFER_ALLREDUCE_BACKEND=trtllm on multi-node: FlashInfer-AR stays enabled and errors late (first all_reduce / compile) instead of failing at init or falling back 💬2
- [#71905](https://github.com/vllm-project/vllm/issues/71905) vLLM ROCm wheel path has no gfx1151: repo.amd.com 403, nightly no rocm flavor `rocm` 💬1
- [#71952](https://github.com/vllm-project/vllm/issues/71952) [Bug]: Qwen4-35B-A3B-NVFP4 on Ampere sm_86 (2x RTX 3090 TP=2): Triton fp8e4nv crash on indexer_kv_dtype=fp8 & deterministic math regression with mamba shared prefix checkpoint / compile mode 3 `qwen` 💬1
- [#71954](https://github.com/vllm-project/vllm/issues/71954) [Bug]: MRV2 MTP/EAGLE drafter embeds placeholder token ids at `prompt_embeds` positions affecting draft acceptance rates `bug` `speculative-decoding` 💬1
- [#72000](https://github.com/vllm-project/vllm/issues/72000) [Bug]: dict logging_config escapes API type validation and raises an internal logger AttributeError `bug` 💬1
- [#71995](https://github.com/vllm-project/vllm/issues/71995) [Bug]: Rust render server ignores truncate_prompt_tokens=-1 when --max-model-len is not set `rust` 💬1
- [#71975](https://github.com/vllm-project/vllm/issues/71975) [Bug]: Periodic stats log drops to DEBUG while requests are running or waiting if no tokens are produced for two intervals `bug` 💬1
- [#71964](https://github.com/vllm-project/vllm/issues/71964) [Bug]: `mnnvl_lamport_all_gather` (custom all-gather) returns stale words on GB200 under CUDA-graph replays 💬1
- [#71863](https://github.com/vllm-project/vllm/issues/71863) [Bug]: DP+EP decode instance hangs while every DP rank runs dummy batches (ROCm, MI355X, P/D disaggregation) `rocm` `kv-connector` 💬1
- [#71781](https://github.com/vllm-project/vllm/issues/71781) [Bug]: TRITON_ATTN with per-token-head KV quant and a sliding window multiplies the null block's V scale into the output `quantization` 💬1
- [#71782](https://github.com/vllm-project/vllm/issues/71782) [Bug]: FLEX_ATTENTION multiplies the unwritten tail of each request's last KV block by 0, so NaN there reaches the output 💬1
- [#71790](https://github.com/vllm-project/vllm/issues/71790) [Bug]: NaN logits make structured-output requests fail as "grammar rejected tokens [0]" (HTTP 500), hiding the NaN `structured-output` 💬1
- [#71976](https://github.com/vllm-project/vllm/issues/71976) [RFC]: Adaptive BatchPOD dispatch for mixed prefill/decode workloads on Hopper `RFC`
- [#71926](https://github.com/vllm-project/vllm/issues/71926) [Bug]: /v1/systemone returns 400 "Multi-modal processor cache miss" after a request is rejected for max_model_len `bug` `multi-modality`
- [#71929](https://github.com/vllm-project/vllm/issues/71929) [Bug]: Rust frontend refuses to start with --allowed-media-domains / --media-io-kwargs / --mm-processor-cache-gb — blocks egress-hardened multimodal deployments `multi-modality` `rust`
- [#71922](https://github.com/vllm-project/vllm/issues/71922) [Bug][KV Offload]: Aborted promotion of a leased key leaves it retained after its chunk is freed; get_stats() can fail assert retained <= resident
- [#71849](https://github.com/vllm-project/vllm/issues/71849) [Bug]: Hopper FA4 compiles head-dim 512 FP8 KV kernels on the first cached-prefix continuation `quantization`
- [#71829](https://github.com/vllm-project/vllm/issues/71829) [RFC]: Miss-only KV refill and two-layer prefetch for dense decode
- [#71806](https://github.com/vllm-project/vllm/issues/71806) [Bug]: Weight checker can miss an omitted all-zero parameter after reset `bug`
- [#71767](https://github.com/vllm-project/vllm/issues/71767) [Performance]: EPLB profile reservation reserves a full MoE layer that the real P2P transfer path never allocates `performance`

#### 🔒 Closed Issues
- [#65503](https://github.com/vllm-project/vllm/issues/65503) [Feature]: vllm.Render for completions, Anthropic Messages, and Responses, with raw-JSON input and lowered generation parameters
- [#49902](https://github.com/vllm-project/vllm/issues/49902) [Bug]: Tiered KV offload promotes every waiting request (which fills primary DRAM pool)
- [#67652](https://github.com/vllm-project/vllm/issues/67652) [Feature]: vllm.Render: Derender for Completions and Responses, with client JSON and SSE envelopes
- [#50391](https://github.com/vllm-project/vllm/issues/50391) [RFC]: Support Speculative Decoding with Decode Context Parallelism
- [#51409](https://github.com/vllm-project/vllm/issues/51409) [Bug]: LoRA set_lora on merged QKV/gate_up raises IndexError when lora_a is a single tensor
- [#49662](https://github.com/vllm-project/vllm/issues/49662) [Docs]: MkDocs TOC slugify differs from markdownlint MD051 anchor validation
- [#49683](https://github.com/vllm-project/vllm/issues/49683) [Installation]: no cu129 nightly wheels for x86_64 platform
- [#50398](https://github.com/vllm-project/vllm/issues/50398) [Bug]: Blocking issue of `MessageQueue.dequeue` in multi-threaded environments
- [#51056](https://github.com/vllm-project/vllm/issues/51056) [Feature] Follow Up from inital ROCm DI CI enablement PR to break it up into smaller chunks - Nightly ROCm WideEP (EP>=16) DI CI
- [#57117](https://github.com/vllm-project/vllm/issues/57117) [Doc]: security.md miscategorizes dev-only endpoints as production and omits /fault_tolerance/*, /metrics
- [#49649](https://github.com/vllm-project/vllm/issues/49649) [ROCm] Sparse-MLA persistent-kernel gate is unsafe for gqa_ratio=64 fp8 (no non-persistent kernel)
- [#49905](https://github.com/vllm-project/vllm/issues/49905) [Feature]: DeepGEMM kernels are never warmed — only 2 of 24 entry points, so fp8_einsum JIT-loads during serving
- [#50356](https://github.com/vllm-project/vllm/issues/50356) [Feature]: Support verbose_json for MOSS-Transcribe-Diarize
- [#71216](https://github.com/vllm-project/vllm/issues/71216) [Bug]: Anthropic /v1/messages/count_tokens uses the generation cache for images
- [#58246](https://github.com/vllm-project/vllm/issues/58246) [Bug]: An Anthropic messages test is not compatible with Anthropic SDK 1.x
- [#49638](https://github.com/vllm-project/vllm/issues/49638) NVFP4 fused-expert scales dropped in Qwen3_5_VL_MoE weight_loader (qwen3_5_vl_moe)
- [#49918](https://github.com/vllm-project/vllm/issues/49918) [Bug]: Prefill with prompt length == 1 + num_speculative_tokens misclassified as uniform decode → FULL spec-verify cudagraph skips GDN/hybrid recurrent-state write → deterministic garbage (any spec method incl. ngram; v0.25.1 & v0.26.0)
- [#49949](https://github.com/vllm-project/vllm/issues/49949) [Bug]: Nemotron 3 Nano NVFP4 plain TP8 fails on Hopper/Marlin because TP shards split 16-value quantization groups
- [#50730](https://github.com/vllm-project/vllm/issues/50730) [Feature]: Emit BlockInactive KV events when GPU block ref_cnt drops to zero
- [#50731](https://github.com/vllm-project/vllm/issues/50731) [Bug]: Shared prompt_token_ids causes stale M-RoPE positions
- [#50739](https://github.com/vllm-project/vllm/issues/50739) [Bug]: runai_streamer multi-node: a separate object-storage tokenizer URI is never pulled on peer nodes
- [#51066](https://github.com/vllm-project/vllm/issues/51066) [Bug]: nvidia/Kimi-K2.6-NVFP4 TP=4 segfaults during cuDNN vision profiling on GB200 ARM64 unless --language-model-only is set
- [#58841](https://github.com/vllm-project/vllm/issues/58841) [Tracking] Gemma4 AITER QK-norm+RoPE+KVCache fusion + RoPE IR-op migration (ROCm)
- [#71658](https://github.com/vllm-project/vllm/issues/71658) [Feature]: Support language-backbone LoRA for LFM3-VL
- [#70425](https://github.com/vllm-project/vllm/issues/70425) [Bug]: Mamba prefill checkpoint is exported into a relocated speculative block at prefix_cache_retention_interval=0

### SGLang (`sgl-project/sglang`)

**Stars:** 39,418 · **Open issues:** 7,928 · **Last push:** <1h ago

SGLang has released version 1.0.0, which builds upon the 0.5 series by introducing stricter compatibility rules and rejecting unsupported settings that were previously adjusted with warnings. Noteworthy merged pull requests include a fix for loading multimodal features and enhancements for the DeepSeek V4.1 post kernel optimization. Additionally, multiple bugs were addressed, such as the silent skip of fused-expert checkpoints in the Qwen3-MoE loader and issues with the Anthropic Messages streaming. Among the newly reported issues, the scaling of the Qwen4 model's support and optimization for the Ascend 950 architecture has generated significant discussion.

#### 🚀 New Releases
- [v1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) v1.0.0

#### ✅ Merged PRs
- [#55431](https://github.com/sgl-project/sglang/pull/55431) [Fix] test: Stub the ShardQ bounds helper in the DSA eager metadata test
- [#55427](https://github.com/sgl-project/sglang/pull/55427) [Fix] test: Update three unit-test fakes to what main now reads
- [#53505](https://github.com/sgl-project/sglang/pull/53505) [Refactor] hisparse: Share the allocator extend, last-loc and free paths in the base class
- [#52991](https://github.com/sgl-project/sglang/pull/52991) [Fix] [NPU] kvcache: Match DeepSeek V4 pool budget to physical allocations
- [#55393](https://github.com/sgl-project/sglang/pull/55393) [Feat] [NPU] mHC: Use the fused mHC post kernel for DeepSeek V4.1 on Ascend A2
- [#52739](https://github.com/sgl-project/sglang/pull/52739) [Perf] moe: Add H200 block-FP8 MoE configs for GLM-5.3-Flash TP8
- [#52310](https://github.com/sgl-project/sglang/pull/52310) [Perf] diffusion: Accelerate Wan2.2 and Cosmos3 VAE decoding with Winograd Conv3D
- [#54953](https://github.com/sgl-project/sglang/pull/54953) [Refactor] [AMD] kda: Use the native SGLang JIT loader on gfx950
- [#52595](https://github.com/sgl-project/sglang/pull/52595) [Perf] diffusion/ltx: Bit-exact LTX video VAE decode fast paths
- [#55230](https://github.com/sgl-project/sglang/pull/55230) [Fix] mimo-v2: [sglang-miles] Keep attention_value_scale out of o_proj when LoRA is enabled
- [#55466](https://github.com/sgl-project/sglang/pull/55466) [Fix] mimo-v2: [sglang-miles] Fold attention_value_scale only into the o_proj weights each load_weights call loads
- [#55474](https://github.com/sgl-project/sglang/pull/55474) [Fix] engine: Default TORCH_DIST_USE_NCCL2=0 instead of setting it in CI workflows
- [#51606](https://github.com/sgl-project/sglang/pull/51606) [Perf] minimax-m3: Leave SMs for the shared experts forked beside MegaMoE
- [#55453](https://github.com/sgl-project/sglang/pull/55453) [Feat] rust-server: Catch runtime thread panics: 503 health on a thread death, teardown on a singleton stage, 500 on a caught request panic
- [#55448](https://github.com/sgl-project/sglang/pull/55448) [Fix] rust-server: Lay out unpublished multimodal features as the worker would
- [#54580](https://github.com/sgl-project/sglang/pull/54580) [Feat] rust-server: Make the per-request media byte budget configurable
- [#55208](https://github.com/sgl-project/sglang/pull/55208) [Feat] diffusion: Load ComfyUI fp8_scaled and fp8_e4m3fn transformer files
- [#42249](https://github.com/sgl-project/sglang/pull/42249) [Fix] diffusion: Load only the requested quantization backend
- [#55209](https://github.com/sgl-project/sglang/pull/55209) [Fix] multimodal: Restore image prefix cache reuse on the 1.0 release branch
- [#52944](https://github.com/sgl-project/sglang/pull/52944) [Fix] diffusion/pi05: Validate and use bundled checkpoint tokenizers
- [#52630](https://github.com/sgl-project/sglang/pull/52630) [Perf] kernels: add device::math::rcp_nr_ftz and use in inkling2 routed_quant
- [#51350](https://github.com/sgl-project/sglang/pull/51350) [Perf] gc: Run full collections together across attention-DP ranks
- [#55063](https://github.com/sgl-project/sglang/pull/55063) [Feat] router: Add strict local OpenAI lowering for gateway deployments
- [#54644](https://github.com/sgl-project/sglang/pull/54644) [Feat] mem_cache: Tell the KV pool which requests a retraction backup is about to copy
- [#55438](https://github.com/sgl-project/sglang/pull/55438) [Chore] [AMD] monokernels: Pin sgl-amd-mono at f7dbb64e
- [#55151](https://github.com/sgl-project/sglang/pull/55151) [Refactor] layer-boundary: Carry CP transport policy in edge contracts
- [#55123](https://github.com/sgl-project/sglang/pull/55123) [Refactor] deepseek-v4: Resolve MoE reduction policy per model
- [#55122](https://github.com/sgl-project/sglang/pull/55122) [Fix] layer-boundary: Reject sliced residuals at attention-ended stack exits
- [#55121](https://github.com/sgl-project/sglang/pull/55121) [Refactor] layer-boundary: Resolve prepared branch connections before binding
- [#55120](https://github.com/sgl-project/sglang/pull/55120) [Refactor] layer-boundary: Resolve linear stack connections before binding
- [#55430](https://github.com/sgl-project/sglang/pull/55430) [Fix] muse-spark: Set use_fused_w4a16 in the Marlin inactive-routes test
- [#54951](https://github.com/sgl-project/sglang/pull/54951) [Perf] [NVIDIA] deepseek_v4: Add mHC/RMSNorm PDL triggers and skip redundant MegaMoE fork
- [#54952](https://github.com/sgl-project/sglang/pull/54952) [Perf] dspark: Remove dead draft_cache_loc strided copy
- [#54565](https://github.com/sgl-project/sglang/pull/54565) [CI] [AMD] nightly-benchmark: Add fixed-length serving benchmarks for MiniMax-M3 on MI35x
- [#54566](https://github.com/sgl-project/sglang/pull/54566) [CI] [AMD] nightly-benchmark: Add fixed-length serving benchmarks for DeepSeek-V4-Pro on MI35x
- [#55022](https://github.com/sgl-project/sglang/pull/55022) [Fix] engram: Mark the DP exchange lookup in prefill graphs so a sparse-DP step falls back to eager
- [#48820](https://github.com/sgl-project/sglang/pull/48820) [Feat] linker: Support async lookup in prefetch mode
- [#47500](https://github.com/sgl-project/sglang/pull/47500) [Feat] nemotron_parse: Support Nemotron 3.5 Parse
- [#52015](https://github.com/sgl-project/sglang/pull/52015) [Fix] sgl-router: Honor remembered image placement in reorg cache routing
- [#46129](https://github.com/sgl-project/sglang/pull/46129) [Fix] diffusion: LoRA rank-0 download hang, QKV LoRA slicing, IPC sync state

#### 🐛 New Issues
- [#55298](https://github.com/sgl-project/sglang/issues/55298) [NPU] [Roadmap] Qwen4-35B-A3B Day-0 Support & Optimization on Ascend 950 (arch35) 💬6
- [#55490](https://github.com/sgl-project/sglang/issues/55490) [Bug] Qwen4: every image-bearing request logs the decode+retokenize fallback — Qwen4VLProcessor has no _get_num_multimodal_tokens 💬2
- [#55479](https://github.com/sgl-project/sglang/issues/55479) [Bug] Qwen3-MoE loader silently skips fused-expert checkpoints (transformers 5 layout) and runs with uninitialised experts 💬2
- [#55360](https://github.com/sgl-project/sglang/issues/55360) [Bug] quantization/gguf: missing weight-type and byte-length validation in GGUFLinearMethod, GGUFMoEMethod, and dequantize_gguf_weight 💬2
- [#55478](https://github.com/sgl-project/sglang/issues/55478) [Bug] EAGLE/NEXTN without `--speculative-num-draft-tokens` crashes in `compute_num_reserved_tokens`: `max()` compares `None` with `int` 💬1
- [#55240](https://github.com/sgl-project/sglang/issues/55240) AMD Qwen4 Day-0 💬1
- [#55291](https://github.com/sgl-project/sglang/issues/55291) [Bug] Anthropic Messages streaming omits `delta.stop_sequence` when generation reaches `max_tokens` 💬1
- [#55351](https://github.com/sgl-project/sglang/issues/55351) [CI] base-a-test-cpu test_deepep_fabric.py fails on main: '_PlainBuffer' has no attribute 'num_sms'
- [#55394](https://github.com/sgl-project/sglang/issues/55394) sglang: no pip path for RDNA iGPU (gfx1151) — torch pin gap + CDNA-only srt_hip extras
- [#55502](https://github.com/sgl-project/sglang/issues/55502) `tuning_fused_moe_triton.py`: L2 cache flush runs once before the loop, so tuning measures L2-hot weights
- [#55495](https://github.com/sgl-project/sglang/issues/55495) [Feature] [RFC] ZenMargin attention backend: two-limb NVFP4 attention and KV cache on SM120 (prefill + decode)
- [#55493](https://github.com/sgl-project/sglang/issues/55493) [Bug] Qwen3 parses literal thinking tags when thinking is explicitly disabled
- [#55492](https://github.com/sgl-project/sglang/issues/55492) [Feature] diffusion: 4-bit (NVFP4) attention computed directly on the causal K/V cache (ZenAttention)
- [#55477](https://github.com/sgl-project/sglang/issues/55477) [Bug] fp4_mx_block16 KV cache decodes about 200x slower than BF16 because each read dequantizes the whole pool
- [#55434](https://github.com/sgl-project/sglang/issues/55434) [Feature] qwen4 tool-call parser: stream tool-call arguments incrementally
- [#55419](https://github.com/sgl-project/sglang/issues/55419) [Tracking] Qwen3.8-Flash-Next (qwen4_exp) performance optimization on Hopper (SM90)
- [#55413](https://github.com/sgl-project/sglang/issues/55413) [Bug] Leaving RadixCache and chunked prefill enabled by default causes severe distortion on bidirectional encoder and CLIP models
- [#55395](https://github.com/sgl-project/sglang/issues/55395) [Bug] ModelOpt MIXED_PRECISION configs without NVFP4 layers are routed to w4afp8 instead of modelopt_mixed
- [#55390](https://github.com/sgl-project/sglang/issues/55390) [Perf] hicache: Parallelize uncached FastFile prefix probes
- [#55387](https://github.com/sgl-project/sglang/issues/55387) [Bug] [NPU] QSA compressed-key RoPE overwrites main-attention position state
- [#55340](https://github.com/sgl-project/sglang/issues/55340) [Roadmap] Simulation-Accelerated Framework for Closed-Loop Auto-Optimization of LLM Inference
- [#55367](https://github.com/sgl-project/sglang/issues/55367) [Bug] hicache: FastFile clear can drop pending write accounting or remove its temporary file
- [#55337](https://github.com/sgl-project/sglang/issues/55337) [Roadmap] Live code update: swap edits into a running engine
- [#55312](https://github.com/sgl-project/sglang/issues/55312) [Roadmap] HiCache: Mooncake placement affinity keeps L3 prefixes readable after losing a segment `roadmap`
- [#55267](https://github.com/sgl-project/sglang/issues/55267) [Bug] Multimodal preprocessing blocks TokenizerManager event loop when mm_processor_worker_num=1
- [#55262](https://github.com/sgl-project/sglang/issues/55262) [Bug] metrics: token_usage on hybrid SSM models tracks the Mamba pool, but its description does not say so
- [#55253](https://github.com/sgl-project/sglang/issues/55253) [Feature] Add native MLX support for /update_weights_from_disk

#### 🔒 Closed Issues
- [#35884](https://github.com/sgl-project/sglang/issues/35884) [Bug] /health handler's timeout path doesn't cancel the scheduler-side request, causing orphaned health-check requests to pile up and crash paged-prefill batching
- [#53341](https://github.com/sgl-project/sglang/issues/53341) [CI] Nightly Docker images not published since 2026-11-22: build runners moirai-a10-runner-0 and labubu stopped picking up jobs
- [#45006](https://github.com/sgl-project/sglang/issues/45006) [Bug] Data-plane API key accepted on mesh HA management routes in sgl-model-gateway (control-plane authorization bypass)
- [#42652](https://github.com/sgl-project/sglang/issues/42652) [Bug] `--enable-unified-memory` ignores `--max-total-tokens` on hybrid-Mamba models
- [#42601](https://github.com/sgl-project/sglang/issues/42601) [Bug] DSpark SPS profiler mis-reads the attention-DP rank count from /server_info
- [#46293](https://github.com/sgl-project/sglang/issues/46293) [Bug] minimax-m2 streaming: next invoke's parameters overwrite the current call's arguments when one delta spans </invoke>

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 137,322 · **Open issues:** 2,819 · **Last push:** <1h ago

On December 5, 2026, llama.cpp released version v1.1.1, introducing support for Qwen4-35B-A3B, Amazon-FMR/Ergo with 1.1T MoE, and clef-omni, along with enhancements to the decision-model batch API and background tasks in `llama-server`. Significant merged features include optimizations for FlashAttention on Hexagon and Vulkan platforms, and the implementation of new media marking features in chat applications. However, the day also saw the emergence of several critical issues, particularly a CUDA illegal memory access error with the Qwen4-35B-A3B model when MTP depth is set to 2, raising concerns about stability in upcoming tasks. The ongoing improvements and fixes, alongside these challenges, highlight a dynamic period for the llama.cpp project.

#### 🚀 New Releases
- [v1.1.1](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) v1.1.1
- [b13002](https://github.com/ggml-org/llama.cpp/releases/tag/b13002) b13002
- [b13001](https://github.com/ggml-org/llama.cpp/releases/tag/b13001) b13001
- [b13000](https://github.com/ggml-org/llama.cpp/releases/tag/b13000) b13000
- [b12999](https://github.com/ggml-org/llama.cpp/releases/tag/b12999) b12999
- [b12997](https://github.com/ggml-org/llama.cpp/releases/tag/b12997) b12997
- [b12995](https://github.com/ggml-org/llama.cpp/releases/tag/b12995) b12995
- [b12994](https://github.com/ggml-org/llama.cpp/releases/tag/b12994) b12994
- [b12992](https://github.com/ggml-org/llama.cpp/releases/tag/b12992) b12992
- [b12991](https://github.com/ggml-org/llama.cpp/releases/tag/b12991) b12991

#### ✅ Merged PRs
- [#33702](https://github.com/ggml-org/llama.cpp/pull/33702) qwen4exp : MTP eh_proj as one matmul over all streams and tokens
- [#33678](https://github.com/ggml-org/llama.cpp/pull/33678) opencl: add f16 fill
- [#33565](https://github.com/ggml-org/llama.cpp/pull/33565) hexagon: add support for DSV4_HC_COMB
- [#33741](https://github.com/ggml-org/llama.cpp/pull/33741) hexagon: FlashAttention optimizations and a quick MatMul quant-scales follow-up
- [#33555](https://github.com/ggml-org/llama.cpp/pull/33555) server, chat: mark media using jinja bitmask
- [#33701](https://github.com/ggml-org/llama.cpp/pull/33701) chat : apply named tool_choice in the qwen3-coder parser
- [#32929](https://github.com/ggml-org/llama.cpp/pull/32929) ui: open settings on the essentials, with the rest under Advanced
- [#33581](https://github.com/ggml-org/llama.cpp/pull/33581) hexagon: optimize fused GLU and rescale W8A8 matmul
- [#33719](https://github.com/ggml-org/llama.cpp/pull/33719) tests : add missing include clocale for std::setlocale
- [#33721](https://github.com/ggml-org/llama.cpp/pull/33721) models : avoid using explicit inplace ops
- [#33683](https://github.com/ggml-org/llama.cpp/pull/33683) vulkan: tune Flash Attention flip shader for RDNA4 large ubatch
- [#33569](https://github.com/ggml-org/llama.cpp/pull/33569) docs : add kernel routing guidance to the Loom kernel style guide
- [#33652](https://github.com/ggml-org/llama.cpp/pull/33652) openvino: CI fixes, new models, improve NPU, Q2_0 support
- [#33691](https://github.com/ggml-org/llama.cpp/pull/33691) opencl : fix build
- [#33676](https://github.com/ggml-org/llama.cpp/pull/33676) server: remove legacy mmproj_model loading event
- [#33693](https://github.com/ggml-org/llama.cpp/pull/33693) models : workaround for misplaced layernorm_rms_eps metadata
- [#33677](https://github.com/ggml-org/llama.cpp/pull/33677) convert: fix GPT-2 and StableLM conversion after generator migration
- [#33260](https://github.com/ggml-org/llama.cpp/pull/33260) ggml-cpu,llamafile(s390x): use optimized kernels
- [#33686](https://github.com/ggml-org/llama.cpp/pull/33686) common : recognize Q4_K in the -hf default quant preference
- [#33328](https://github.com/ggml-org/llama.cpp/pull/33328) ui: file a conversation away with Archive, from its menus and in bulk
- [#33478](https://github.com/ggml-org/llama.cpp/pull/33478) ggml-et : fix global barrier shire fan-out and pin counter to .data
- [#33644](https://github.com/ggml-org/llama.cpp/pull/33644) model : apply control vectors in hy_v4 and hy_v4_flash
- [#30523](https://github.com/ggml-org/llama.cpp/pull/30523) llama : return an error instead of aborting when a batch exceeds n_batch or n_ubatch
- [#33481](https://github.com/ggml-org/llama.cpp/pull/33481) server: making signal handler async-signal-safe
- [#29354](https://github.com/ggml-org/llama.cpp/pull/29354) opencl: split ggml-opencl.cpp
- [#33608](https://github.com/ggml-org/llama.cpp/pull/33608) metal : support bf16 K/V and fix the FA kv_rows partial chunks
- [#33463](https://github.com/ggml-org/llama.cpp/pull/33463) cuda : batch contiguous concat slices in one launch
- [#33672](https://github.com/ggml-org/llama.cpp/pull/33672) llama.cpp : bump version to 1.1.1
- [#33670](https://github.com/ggml-org/llama.cpp/pull/33670) sync : ggml
- [#32989](https://github.com/ggml-org/llama.cpp/pull/32989) hexagon: CONV_2D/3D Cin chunking and cost-based tile solver

#### 🐛 New Issues
- [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) Misc. bug: CUDA illegal memory access with draft-mtp depth >= 2 on Qwen4-35B-A3B (qwen4exp), MTP replay path 💬6
- [#33667](https://github.com/ggml-org/llama.cpp/issues/33667) Eval bug: Inkling 2 Mini ignores tool_choice "required" (loops until max_tokens) and returns empty content with tool_choice "none" `bug-unconfirmed` 💬1
- [#33728](https://github.com/ggml-org/llama.cpp/issues/33728) Misc. bug: DFlash draft conversion fails for Qwen4 targets (TypeError in set_vocab) 💬1
- [#33743](https://github.com/ggml-org/llama.cpp/issues/33743) Eval bug: Qwen4 template cannot disable thinking — server always injects enable_thinking=true, so reasoning_effort="off" returns HTTP 500 💬1
- [#33746](https://github.com/ggml-org/llama.cpp/issues/33746) Eval bug: llama-b12992 Input Query Output list_commands: unknown argument `conversation_id`; its arguments are: query `bug-unconfirmed` 💬1
- [#33736](https://github.com/ggml-org/llama.cpp/issues/33736) Misc. bug: Documentation (README.md) says "cmake --build build...", no such "build" directory in REPO `bug-unconfirmed` 💬1
- [#33711](https://github.com/ggml-org/llama.cpp/issues/33711) Eval bug: Vulkan HC_POST_GATE fusion no longer applies to qwen4exp since #31028 💬1
- [#33690](https://github.com/ggml-org/llama.cpp/issues/33690) Misc. bug: DeepSeek V4.1 handler rewrites reasoning_effort even when the template supports the level (xhigh -> 100 with the official template, medium -> 75 with unsloth's) 💬1
- [#33662](https://github.com/ggml-org/llama.cpp/issues/33662) Eval bug: fit-params does not accommodate lazy-mode off for UMA devices `bug-unconfirmed` 💬1
- [#33752](https://github.com/ggml-org/llama.cpp/issues/33752) Eval bug: Qwen4 tool-call parser swallows the next parameter when a parameter value is empty with a single newline `bug-unconfirmed`
- [#33764](https://github.com/ggml-org/llama.cpp/issues/33764) convert : Intel AutoRound Qwen4 checkpoint (compressed-tensors mixed-precision, MXFP8 n-gram table + MXFP4 experts) fails with a misleading 'source weight scale is missing'
- [#33765](https://github.com/ggml-org/llama.cpp/issues/33765) Misc. bug: test-backend-ops aborts in Vulkan backend with Mesa 26.0.3 `bug-unconfirmed`
- [#33763](https://github.com/ggml-org/llama.cpp/issues/33763) Eval bug: Qwen4-35B-A3B on Vulkan (Intel UHD iGPU, Raptor Lake): empty output after a ~23k-token prompt, then every later request returns empty or "( ( ( (" until restart Eval bug: `bug-unconfirmed`
- [#33762](https://github.com/ggml-org/llama.cpp/issues/33762) ROCm/gfx906: pageable H2D copy burst in set_tensor_n aborts with hipErrorIllegalAddress on state restore
- [#33761](https://github.com/ggml-org/llama.cpp/issues/33761) Research: HIP: MMA_F16 flash attention requires gqa_ratio >= 2 on AMD, so MHA models never reach the matrix cores `research 🔬`
- [#33759](https://github.com/ggml-org/llama.cpp/issues/33759) Feature Request: Vulkan flip flash attention for head sizes not divisible by 16 and unaligned KV (vision encoders run 2.5x slower)
- [#33757](https://github.com/ggml-org/llama.cpp/issues/33757) Eval bug: Vulkan pinned host buffer always belongs to device 0, so a discrete GPU behind an unused iGPU gets no pinned uploads
- [#33756](https://github.com/ggml-org/llama.cpp/issues/33756) Misc. bug: llama-server adds the mmproj fit margin to the wrong device when an iGPU is skipped
- [#33751](https://github.com/ggml-org/llama.cpp/issues/33751) Misc. bug: Qwen4-35B-A3B: /v1/chat/completions output differs from /completion for the identical rendered prompt (default chat parsing); identical with --skip-chat-parsing
- [#33744](https://github.com/ggml-org/llama.cpp/issues/33744) Misc. bug: llama-server stops inside an open JSON string at 27 tokens with response_format json_object (gemma-4 26B A4B, b12973)
- [#33731](https://github.com/ggml-org/llama.cpp/issues/33731) Feature Request: Migrate libmtmd from stb to Wuffs `enhancement` `security`
- [#33727](https://github.com/ggml-org/llama.cpp/issues/33727) Eval bug: llama-server aborts with pos_min == -1, but n_past > 0 on the request after a failed compute-buffer allocation
- [#33723](https://github.com/ggml-org/llama.cpp/issues/33723) Eval bug: qwen4exp MTP hnorm uses per-stream grouped RMSNorm instead of global hc*n_embd RMSNorm
- [#33720](https://github.com/ggml-org/llama.cpp/issues/33720) Eval bug: SYCL convert_unary_nc range overflow with ubatch >= 1024 when GGML_SYCL_DNN=OFF
- [#33713](https://github.com/ggml-org/llama.cpp/issues/33713) llama.cpp: -ngl>0 with no usable GPU silently runs on CPU (containers)
- [#33712](https://github.com/ggml-org/llama.cpp/issues/33712) llama.cpp #33276 Vulkan flash-attn f16 overflow (GGML_PREC_F32) — independent repro on gfx1151
- [#33708](https://github.com/ggml-org/llama.cpp/issues/33708) convert : LLM-jp-4.1 conversion fails (Unigram tokenizer only in tokenizer.json)
- [#33700](https://github.com/ggml-org/llama.cpp/issues/33700) Misc. bug: latest llama.cpp crashes on my system without: prop.allocFlags.gpuDirectRDMACapable = 1; `bug-unconfirmed`
- [#33675](https://github.com/ggml-org/llama.cpp/issues/33675) Misc. bug: load_model pushing an event with legacy progress payload when mmproj_model file starts loading `bug-unconfirmed`
- [#33661](https://github.com/ggml-org/llama.cpp/issues/33661) Misc. bug: convert_hf_to_gguf.py: EXAONE 3.x GGUF fails to load (missing attention.layer_norm_rms_epsilon) `bug-unconfirmed`
- [#33687](https://github.com/ggml-org/llama.cpp/issues/33687) Eval bug: CUDA 13.1 build of b12974: "invalid argument" in ggml_cuda_mul_mat_q (mmq.cu:344) on sm_86/sm_89, b12919 works
- [#33663](https://github.com/ggml-org/llama.cpp/issues/33663) Misc. bug: convert_hf_to_gguf.py: EXAONE 3.x GGUF fails to load (missing attention.layer_norm_rms_epsilon) `bug-unconfirmed`
- [#33680](https://github.com/ggml-org/llama.cpp/issues/33680) Eval bug: CUDA: VMM pool aborts on transient CUDA_ERROR_NOT_READY from cuMemSetAccess `bug-unconfirmed`
- [#33681](https://github.com/ggml-org/llama.cpp/issues/33681) Eval bug: CUDA: VMM pool aborts on transient CUDA_ERROR_NOT_READY from cuMemSetAccess `bug-unconfirmed`
- [#33666](https://github.com/ggml-org/llama.cpp/issues/33666) Feature Request: llama-batched-bench: mixed step test (decode tokens + prompt chunk in same batch) `enhancement`
- [#33660](https://github.com/ggml-org/llama.cpp/issues/33660) Feature Request: load only a range of layers of a model

#### 🔒 Closed Issues
- [#30794](https://github.com/ggml-org/llama.cpp/issues/30794) RPC: DeepSeek V4 output degenerates to a repeated token with two RPC workers after a long prompt, and the slot stays corrupted
- [#33399](https://github.com/ggml-org/llama.cpp/issues/33399) Eval bug: Metal prompt processing ~3% slower with --spec-type draft-dflash2 since #30139 (unchanged without draft)
- [#33134](https://github.com/ggml-org/llama.cpp/issues/33134) Eval bug: named tool_choice is not enforced for peg-native chat format (Qwen3.5 / 3.6 XML tool calls)
- [#30521](https://github.com/ggml-org/llama.cpp/issues/30521) Misc. bug: the assert aborting the app when a batch exceeds n_batch
- [#29581](https://github.com/ggml-org/llama.cpp/issues/29581) Misc. bug: llama-server second SIGTERM during shutdown calls exit() from the signal handler and can deadlock in glibc free()
- [#33445](https://github.com/ggml-org/llama.cpp/issues/33445) Misc. bug: How to compile llam.cpp on offline machines
- [#33736](https://github.com/ggml-org/llama.cpp/issues/33736) Misc. bug: Documentation (README.md) says "cmake --build build...", no such "build" directory in REPO
- [#33744](https://github.com/ggml-org/llama.cpp/issues/33744) Misc. bug: llama-server stops inside an open JSON string at 27 tokens with response_format json_object (gemma-4 26B A4B, b12973)
- [#33675](https://github.com/ggml-org/llama.cpp/issues/33675) Misc. bug: load_model pushing an event with legacy progress payload when mmproj_model file starts loading
- [#33661](https://github.com/ggml-org/llama.cpp/issues/33661) Misc. bug: convert_hf_to_gguf.py: EXAONE 3.x GGUF fails to load (missing attention.layer_norm_rms_epsilon)
- [#33648](https://github.com/ggml-org/llama.cpp/issues/33648) Eval bug: convert_hf_to_gguf.py fails on openai-community/gpt2 and on StableLM with qk_layernorm (both since #18866)
- [#33643](https://github.com/ggml-org/llama.cpp/issues/33643) Misc. bug: control vectors are silently ignored on hy_v4 and hy_v4_flash
- [#33663](https://github.com/ggml-org/llama.cpp/issues/33663) Misc. bug: convert_hf_to_gguf.py: EXAONE 3.x GGUF fails to load (missing attention.layer_norm_rms_epsilon)
- [#33680](https://github.com/ggml-org/llama.cpp/issues/33680) Eval bug: CUDA: VMM pool aborts on transient CUDA_ERROR_NOT_READY from cuMemSetAccess

### Ollama (`ollama/ollama`)

**Stars:** 189,146 · **Open issues:** 4,957 · **Last push:** 1h ago

On December 5, 2026, Ollama's development activity remained steady with several notable merged pull requests enhancing its functionality. Key updates include improvements to EmbeddingGemma’s reference budget support, increased efficiency for the Inkling 2 Mini on Metal, and adjustments in mlxrunner that enhance cache persistence for inactive conversations. A new issue has emerged regarding intermittent prompt cache drops in Ollama Cloud, which could affect users with concurrent sessions. While no new releases were announced today, the ongoing refinement of features such as load check counts and error handling for qwen4 on different hardware configurations indicates a focus on stability and performance.

#### ✅ Merged PRs
- [#20157](https://github.com/ollama/ollama/pull/20157) llm: give EmbeddingGemma 2 images the reference 280-token budget
- [#19745](https://github.com/ollama/ollama/pull/19745) mlxrunner: persist inactive conversation caches
- [#20127](https://github.com/ollama/ollama/pull/20127) inkling2: speed up Inkling 2 Mini on Metal
- [#20178](https://github.com/ollama/ollama/pull/20178) renderers: advertise only Qwen4's reasoning effort levels

#### 🐛 New Issues
- [#20161](https://github.com/ollama/ollama/issues/20161) Ollama Cloud: intermittent prompt cache drops with concurrent sessions `bug` 💬2
- [#20169](https://github.com/ollama/ollama/issues/20169) Qwen 3.5 parser emits an extra tool call when thinking text spans chunks `bug` 💬1
- [#20187](https://github.com/ollama/ollama/issues/20187) qwen4:35b-a3b on a 16 GB CUDA card with experts spilled to RAM: `draft_num_predict 2` decodes 27% (code) / 13% (chat) faster than MTP off; the packaged 4 ties off on code, is 17% slower on chat and up to 32% slower on first-seen prompts
- [#20181](https://github.com/ollama/ollama/issues/20181) openai: /v1/responses drops assistant text when the turn has tool calls
- [#20180](https://github.com/ollama/ollama/issues/20180) Test every OpenAI- and Anthropic-compatible endpoint with the same model outputs
- [#20177](https://github.com/ollama/ollama/issues/20177) mlxrunner: load check counts host-backed Qwen 4 PLE tables, so qwen4:35b-a3b-nvfp4 is refused on 32 GB Macs
- [#20175](https://github.com/ollama/ollama/issues/20175) MLX runner: intermittent panic in qwen4_exp PLE lookup — "Qwen PLE row ID -1081590231 outside [0,160003584)"
- [#20173](https://github.com/ollama/ollama/issues/20173) MLX runner: qwen4 crashes on M2 (macOS 26.1) once context passes indexer_budget; Metal compiler aborts on indexed_block_attention_mma
- [#20170](https://github.com/ollama/ollama/issues/20170) Unable to pull MLX models from huggingface `bug`
- [#20168](https://github.com/ollama/ollama/issues/20168) Request for Ollama LTR versions `feature request`
- [#20166](https://github.com/ollama/ollama/issues/20166) inkling-2-mini fails to load on 16 GB GPU: memory fitting ignores DFlash draft model and vision projector (cudaMalloc OOM)
- [#20164](https://github.com/ollama/ollama/issues/20164) Add OMega (omega-harness) to `ollama launch` `feature request`

#### 🔒 Closed Issues
- [#20134](https://github.com/ollama/ollama/issues/20134) Make YaRN optional on qwen3.5 / Download older model revisions
- [#20154](https://github.com/ollama/ollama/issues/20154) ollama ps under-reports CPU memory when llama-server logs several CPU_Mapped buffers

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,513 · **Open issues:** 5,856 · **Last push:** <1h ago

On December 5, 2026, LiteLLM released version v1.113.0-rc.2, which saw one pull request merged and ongoing development efforts identified for further action. The previous version, v1.112.2, introduced five new pull requests, with two fixes implemented. Significant merged features included the addition of the Lyceum as an OpenAI-compatible provider and the implementation of privacy controls for user collections within the Lens interface. A noteworthy new bug report was logged regarding performance metrics being dropped in streaming chat completions, highlighting a potential challenge for users relying on this functionality.

#### 🚀 New Releases
- [v1.113.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.2) v1.113.0-rc.2
- [v1.112.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.2) v1.112.2
- [v1.108.25](https://github.com/BerriAI/litellm/releases/tag/v1.108.25) 1.108.25 (LTS)

#### ✅ Merged PRs
- [#56160](https://github.com/BerriAI/litellm/pull/56160) fix(cost-map): schedule Databricks Grok regular rates, date Mistral, ai&, and Azure DALL-E 2 retirements, flag OpenRouter reasoning families, and update Groq GPT-OSS 20B prices
- [#56178](https://github.com/BerriAI/litellm/pull/56178) fix(token_counter): stop counting Gemini thought signatures in tool_call_id
- [#56183](https://github.com/BerriAI/litellm/pull/56183) fix(router): count embedding pre-call tokens without chat framing
- [#56239](https://github.com/BerriAI/litellm/pull/56239) fix(otel): drop post-response service roots when background service spans are off
- [#51132](https://github.com/BerriAI/litellm/pull/51132) test(integration): wait for Redis data-plane recovery, not pub/sub, before measured requests
- [#55796](https://github.com/BerriAI/litellm/pull/55796) feat(providers): add Lyceum as an OpenAI-compatible provider
- [#56356](https://github.com/BerriAI/litellm/pull/56356) fix(ui): link flagged Claude models to the prompt caching toggle and cut false flags
- [#56164](https://github.com/BerriAI/litellm/pull/56164) fix(vertex_ai): stream Gemini function call arguments as OpenAI argument fragments
- [#56396](https://github.com/BerriAI/litellm/pull/56396) feat(model-catalog): read bedrock_converse_reasoning_signer so the Bedrock signer rows pass the cost map guard
- [#55886](https://github.com/BerriAI/litellm/pull/55886) fix(vertex_ai): stream Gemini function call arguments as OpenAI argument fragments
- [#56224](https://github.com/BerriAI/litellm/pull/56224) fix(streaming): skip partial usage rebuild when token counting is disabled (internal copy of #54820)
- [#53488](https://github.com/BerriAI/litellm/pull/53488) fix(bedrock): name base_model in the thinking.type.enabled 400 for an unresolved application inference profile ARN on lts/1.108.x
- [#55304](https://github.com/BerriAI/litellm/pull/55304) fix(websearch_interception): bill every round of web_search_options searches on Responses-served chat
- [#56238](https://github.com/BerriAI/litellm/pull/56238) fix(proxy): let master-key invitations work before any Admin UI login
- [#56379](https://github.com/BerriAI/litellm/pull/56379) fix(cost): fold response_cost_calculator into completion_cost
- [#56084](https://github.com/BerriAI/litellm/pull/56084) feat(ui): add Lens privacy controls to the dashboard
- [#56062](https://github.com/BerriAI/litellm/pull/56062) feat(lens): add user collection privacy controls
- [#53608](https://github.com/BerriAI/litellm/pull/53608) feat(auth): resolve Okta client credentials to an autonomous agent
- [#56243](https://github.com/BerriAI/litellm/pull/56243) feat(model-catalog): accept the 3d_generation mode in the Rust cost map catalog
- [#56096](https://github.com/BerriAI/litellm/pull/56096) fix(responses): resend once without encrypted reasoning the backend cannot decrypt
- [#56368](https://github.com/BerriAI/litellm/pull/56368) fix(proxy): backport bearer auth casing to lts/1.108.x (#53259)
- [#55555](https://github.com/BerriAI/litellm/pull/55555) feat(agents): save Okta bindings for opted-in issuers
- [#56100](https://github.com/BerriAI/litellm/pull/56100) feat(mcp): register Lens as a built-in MCP server
- [#56054](https://github.com/BerriAI/litellm/pull/56054) fix(lens): honor key and team opt-outs for native OTLP
- [#56367](https://github.com/BerriAI/litellm/pull/56367) feat(proxy): add --reset_pipelined_requests to reset a connection when a request arrives before the previous response finished
- [#55554](https://github.com/BerriAI/litellm/pull/55554) feat(agents): list opted-in Okta issuers for administrators
- [#56352](https://github.com/BerriAI/litellm/pull/56352) feat(ui): move LiteLLM Wrapped to Home with more insights and LinkedIn and X sharing
- [#53450](https://github.com/BerriAI/litellm/pull/53450) feat(spend): propagate delegated agent_actor_chain to spend logs
- [#56374](https://github.com/BerriAI/litellm/pull/56374) fix(bedrock): add the flex and priority prices AWS publishes that the cost map was missing
- [#56386](https://github.com/BerriAI/litellm/pull/56386) fix(model-catalog): make the shared context window test compile against the current ModelEntry
- [#50875](https://github.com/BerriAI/litellm/pull/50875) fix(proxy)!: compute every HS256/384/512 JWT with the FIPS provider's HMAC service in fips_mode
- [#56378](https://github.com/BerriAI/litellm/pull/56378) fix(proxy): accept a key-bound credential's proof behind a load balancer that ends TLS
- [#56364](https://github.com/BerriAI/litellm/pull/56364) test(integration): expect 400 for a non-list messages or input in the Azure Content Safety tests
- [#56370](https://github.com/BerriAI/litellm/pull/56370) test(integration): expect 400 for api_base in a Gemini agents litellm_params_template
- [#56339](https://github.com/BerriAI/litellm/pull/56339) fix(ui): describe budgets as reusable templates in the Budgets page subheading
- [#53487](https://github.com/BerriAI/litellm/pull/53487) fix(bedrock): name base_model in the thinking.type.enabled 400 for an unresolved application inference profile ARN
- [#51850](https://github.com/BerriAI/litellm/pull/51850) feat(model-catalog): read max_context_tokens
- [#56375](https://github.com/BerriAI/litellm/pull/56375) fix(cost-map): add deprecation date to together_ai/reflection/Beam-1.0-501B-A23B
- [#55799](https://github.com/BerriAI/litellm/pull/55799) feat(mcp): re-rank mcp_tool_search results with a rerank model
- [#55869](https://github.com/BerriAI/litellm/pull/55869) feat(gemini): send realtime reasoning effort as the Gemini Live thinking level
- [#55639](https://github.com/BerriAI/litellm/pull/55639) fix(batches): leave unmanaged batch billing to a cost poller that bills it (lts/1.108.x)
- [#56094](https://github.com/BerriAI/litellm/pull/56094) fix(proxy): mint a fresh DB token when a respawned worker connects
- [#56373](https://github.com/BerriAI/litellm/pull/56373) test(vertex_ai): trace 4 frames in the aligned json schema memory test so it finishes inside the timeout
- [#55741](https://github.com/BerriAI/litellm/pull/55741) feat(mcp): opt-in forward_client_meta for upstream MCP servers
- [#56338](https://github.com/BerriAI/litellm/pull/56338) fix(github_copilot): run the shared login's Copilot endpoint lookup off the event loop
- [#56145](https://github.com/BerriAI/litellm/pull/56145) feat(cloudflare): support Workers AI image generation on /v1/images/generations
- [#55296](https://github.com/BerriAI/litellm/pull/55296) fix(vertex_ai): stop Gemini batch rows failing on json_schema anyOf branches with different keys (lts/1.108.x)
- [#56329](https://github.com/BerriAI/litellm/pull/56329) feat(model-catalog): read token_count_tool_template so cost map rows that set it pass the guard
- [#56131](https://github.com/BerriAI/litellm/pull/56131) refactor(cost): consolidate pricing modules
- [#55998](https://github.com/BerriAI/litellm/pull/55998) fix(mistral): map model_length finish reason to length
- [#54832](https://github.com/BerriAI/litellm/pull/54832) feat(mcp): select the granted auth profile for a server
- [#56335](https://github.com/BerriAI/litellm/pull/56335) fix(moonshot): send Kimi K3 a tool_choice it accepts
- [#55722](https://github.com/BerriAI/litellm/pull/55722) fix(a2a): run guardrails on streamed A2A replies and A2A 1.0 parts
- [#56150](https://github.com/BerriAI/litellm/pull/56150) fix(bedrock): dispatch stored Responses get, cancel, and delete to Bedrock Runtime and Mantle
- [#56328](https://github.com/BerriAI/litellm/pull/56328) fix(proxy): reset only a key's own customers when its default end-user budget tier closes
- [#56347](https://github.com/BerriAI/litellm/pull/56347) feat(proxy): state the user's role in the gateway sign-in token response
- [#56050](https://github.com/BerriAI/litellm/pull/56050) fix(auth)!: require allowed_passthrough_routes for the /fal_ai pass-through
- [#56307](https://github.com/BerriAI/litellm/pull/56307) fix(db): keep the libpq verify-ca marker when a token refresh rebuilds the database url
- [#56340](https://github.com/BerriAI/litellm/pull/56340) chore(ui): regenerate the dashboard API types for the optional file upload purpose
- [#55553](https://github.com/BerriAI/litellm/pull/55553) feat(agents): describe Okta app bindings in the agent API
- [#55805](https://github.com/BerriAI/litellm/pull/55805) fix(cost): bill a deployment's custom prices when another provider's API serves the call
- [#55294](https://github.com/BerriAI/litellm/pull/55294) fix(vertex_ai): stop Gemini batch rows failing on json_schema anyOf branches with different keys
- [#55908](https://github.com/BerriAI/litellm/pull/55908) fix(azure): use config Entra ID credentials on file and fine-tuning calls
- [#53605](https://github.com/BerriAI/litellm/pull/53605) feat(auth): configure Okta issuers for managed agents
- [#55632](https://github.com/BerriAI/litellm/pull/55632) fix(batches): leave unmanaged batch billing to a cost poller that bills it
- [#56330](https://github.com/BerriAI/litellm/pull/56330) fix(vertex_ai): bill text input tokens on gemini-3.5-transcribe
- [#56133](https://github.com/BerriAI/litellm/pull/56133) fix(guardrails): keep the upstream Anthropic stream fields when tool_permission denies a call
- [#56315](https://github.com/BerriAI/litellm/pull/56315) fix(proxy): price native Vertex Live transcription from forwarded audio
- [#55931](https://github.com/BerriAI/litellm/pull/55931) chore(release): backport #55719 to stable/1.112.x
- [#56305](https://github.com/BerriAI/litellm/pull/56305) fix(db): backport #56231 startup parameter fix to stable/1.112.x
- [#55641](https://github.com/BerriAI/litellm/pull/55641) fix(alerts): isolate budget delivery by destination
- [#56332](https://github.com/BerriAI/litellm/pull/56332) chore: bump versions on stable/1.112.x
- [#56314](https://github.com/BerriAI/litellm/pull/56314) fix(proxy): reserve the end user's max budget on master key requests
- [#56147](https://github.com/BerriAI/litellm/pull/56147) feat(vertex_ai): word timestamps, speakers, and duration for gemini-3.5-transcribe
- [#56313](https://github.com/BerriAI/litellm/pull/56313) feat(cost): add price_subscriptions_at_api_rates to price subscription traffic at API rates
- [#56316](https://github.com/BerriAI/litellm/pull/56316) fix(projects): /project/update no longer 500s on a shared budget with list budget_limits
- [#55286](https://github.com/BerriAI/litellm/pull/55286) feat(search): let litellm.search() call a search tool on a LiteLLM proxy
- [#56325](https://github.com/BerriAI/litellm/pull/56325) docs(agents): put the details tag in backticks so GitHub stops collapsing the rest of AGENTS.md
- [#56311](https://github.com/BerriAI/litellm/pull/56311) security(gemini)!: apply request body param rules to managed agents litellm_params_template
- [#54943](https://github.com/BerriAI/litellm/pull/54943) fix(ui): confirm before removing an organization member
- [#49904](https://github.com/BerriAI/litellm/pull/49904) fix(proxy)!: drop a user from the organization's teams when they are removed from the organization
- [#56322](https://github.com/BerriAI/litellm/pull/56322) fix(gemini)!: backport #56311 to lts/1.108.x
- [#56319](https://github.com/BerriAI/litellm/pull/56319) fix(gemini)!: backport #56311 to rc/1.113.0
- [#56318](https://github.com/BerriAI/litellm/pull/56318) fix(gemini)!: backport #56311 to stable/1.112.x
- [#56310](https://github.com/BerriAI/litellm/pull/56310) fix(proxy): keep historical spend attributed to the recorded user
- [#56176](https://github.com/BerriAI/litellm/pull/56176) test(e2e): run the prompt cache growth tests over one written-out list of deployments
- [#56304](https://github.com/BerriAI/litellm/pull/56304) fix(proxy): refuse throttle_on_budget_exceeded inside key metadata for non-admins
- [#56321](https://github.com/BerriAI/litellm/pull/56321) fix(cost): refuse a scheduled price whose effective_at is a date with no time
- [#56149](https://github.com/BerriAI/litellm/pull/56149) fix(bedrock): decode the AWS event stream on bedrock/openai streaming
- [#48860](https://github.com/BerriAI/litellm/pull/48860) fix(bedrock): drop or refuse service_tier values a model does not sell, honoring drop_params
- [#56258](https://github.com/BerriAI/litellm/pull/56258) feat(proxy): sign Moyai users in through the existing gateway login, with a short-lived DPoP-bound credential
- [#56180](https://github.com/BerriAI/litellm/pull/56180) fix(proxy): return 400 naming the field for a non-list messages or input
- [#56148](https://github.com/BerriAI/litellm/pull/56148) fix(azure_ai): stop sending n on MAI image edits
- [#56231](https://github.com/BerriAI/litellm/pull/56231) fix(db): stop sending startup parameters a stock PgBouncer rejects
- [#56194](https://github.com/BerriAI/litellm/pull/56194) test(integration): expect the reported cost on a completed interaction read
- [#56190](https://github.com/BerriAI/litellm/pull/56190) test(integration): reject the first S3 batch PUT by count in the retry test
- [#56188](https://github.com/BerriAI/litellm/pull/56188) fix(router): keep the least-busy strategy from importing the proxy when the router is imported
- [#56166](https://github.com/BerriAI/litellm/pull/56166) fix(proxy): accept anthropic file uploads that send no purpose
- [#56162](https://github.com/BerriAI/litellm/pull/56162) fix(auth): add OIDC UserInfo claims to a verified JWT when oidc_userinfo_enabled is set
- [#56285](https://github.com/BerriAI/litellm/pull/56285) fix(proxy): keep the caller's trace id in failure callbacks for keys rate limited before the body is read
- [#56296](https://github.com/BerriAI/litellm/pull/56296) fix(proxy): check batch input file ownership on Azure model group pass-through routes
- [#56179](https://github.com/BerriAI/litellm/pull/56179) fix(cost-map): price gemini-omni-1.1-flash video output at Omni 1.2 rates
- [#55305](https://github.com/BerriAI/litellm/pull/55305) fix(spend): correct the unpriced cache warning and remove unreachable autorouter cache pricing
- [#56069](https://github.com/BerriAI/litellm/pull/56069) fix(proxy): enforce model_max_budget set on organizations, tags, and projects
- [#56309](https://github.com/BerriAI/litellm/pull/56309) chore: bump versions on lts/1.108.x
- [#51757](https://github.com/BerriAI/litellm/pull/51757) feat(cli): backport Copilot per-user connect command to lts/1.108.x (#50863)
- [#56154](https://github.com/BerriAI/litellm/pull/56154) fix(proxy): stop reporting callback failures for success events without a logging payload
- [#56153](https://github.com/BerriAI/litellm/pull/56153) fix(proxy): restamp the requested model on frozen decisions responses
- [#56152](https://github.com/BerriAI/litellm/pull/56152) fix(logging): keep decisions and extraction response types when redacting messages
- [#56286](https://github.com/BerriAI/litellm/pull/56286) feat(cost-map): add the 4K rate to runwayml/kling_4

#### 🐛 New Issues
- [#56372](https://github.com/BerriAI/litellm/issues/56372) [Bug]: vLLM per-request performance metrics are dropped in streaming Chat Completions `bug` `llm translation` 💬3
- [#56331](https://github.com/BerriAI/litellm/issues/56331) [Bug]: Exported utilization sheet has faulty filter when searching for utilization of a particular group `bug` `llm translation` 💬2
- [#56342](https://github.com/BerriAI/litellm/issues/56342) [Bug]: Mistral pass-through endpoint prevents Vibe allowance after Mistral A 2026-12-01 changes `bug` `llm translation` 💬2
- [#56268](https://github.com/BerriAI/litellm/issues/56268) [Bug]: Prompt cache reads on Vertex AI (`vertex_ai/` Claude models) not working as expected via LiteLLM proxy `bug` `llm translation` `claude code` 💬2
- [#56276](https://github.com/BerriAI/litellm/issues/56276) [Bug]: MCP token proxy returns 502 server_error for an expired refresh token (upstream unauthorized_client), so clients retry instead of re-authorizing `claude code` 💬1
- [#56213](https://github.com/BerriAI/litellm/issues/56213) [Bug]: base_model from another provider's catalog gives a custom-priced deployment no cache rates `llm translation` 💬1
- [#56327](https://github.com/BerriAI/litellm/issues/56327) [Bug]: Gemini pass-through cachedContents.create logs 0 tokens / $0 — explicit cache creation and storage never reach spend `bug` `llm translation` 💬1
- [#56260](https://github.com/BerriAI/litellm/issues/56260) [Bug]: Native SQLx pool sends an empty `options` startup parameter, and the Supabase pooler (Supavisor) refuses the connection 💬1
- [#56212](https://github.com/BerriAI/litellm/issues/56212) [Bug]: Health check history `response_time_ms` is not the probe latency; no `model_id` filter `llm translation` 💬1
- [#56241](https://github.com/BerriAI/litellm/issues/56241) [Bug]: POST /assemblyai/v2/upload with binary body returns 500 (UnicodeDecodeError in assemblyai_proxy_route) `llm translation` 💬1
- [#56215](https://github.com/BerriAI/litellm/issues/56215) [Bug]: /reload/model_cost_map says success while LITELLM_LOCAL_MODEL_COST_MAP=True makes it a no-op 💬1
- [#56208](https://github.com/BerriAI/litellm/issues/56208) [Bug]: `responses` health check probe drops the bounded `max_tokens`, sends no `max_output_tokens` `llm translation`
- [#56326](https://github.com/BerriAI/litellm/issues/56326) [Bug]: Per User Usage on User Agent Activity counts every request once per tag `bug` `llm translation`
- [#56320](https://github.com/BerriAI/litellm/issues/56320) [Bug]: OTel v2 + langfuse_otel preset prints every span — including full prompts and responses — to proxy stdout (OTEL_EXPORTER defaults to console)
- [#56298](https://github.com/BerriAI/litellm/issues/56298) [Feature]: GitHub App (installation token) auth for MCP servers `enhancement`
- [#56261](https://github.com/BerriAI/litellm/issues/56261) [Bug]: Concurrent first JWT requests for a new team fail with 401 under `team_id_upsert` `llm translation`
- [#56251](https://github.com/BerriAI/litellm/issues/56251) [Bug]: /v1/videos cost is $0 for a custom OpenAI-compatible video model despite output_cost_per_second set on the deployment `llm translation`
- [#56252](https://github.com/BerriAI/litellm/issues/56252) [Bug]: image generation/edit fail when a deployment's timeout is a string ("300" or ""), as saved by the UI `llm translation`
- [#56237](https://github.com/BerriAI/litellm/issues/56237) [Bug]: Nova Sonic realtime returns 403 because LiteLLM drops the Origin header `llm translation`
- [#56219](https://github.com/BerriAI/litellm/issues/56219) [Feature]: Pi harness option to pass Pi's native --no-context-files
- [#56217](https://github.com/BerriAI/litellm/issues/56217) [Feature]: PATCH /model/{id}/update: a way to remove model_info keys (model_info_to_remove) `llm translation`
- [#56216](https://github.com/BerriAI/litellm/issues/56216) [Bug]: CostBreakdown.input_cost is documented as non-cached only but includes cache read/write cost `llm translation`
- [#56214](https://github.com/BerriAI/litellm/issues/56214) [Bug]: off_peak_pricing hours_utc "16:30-24:00" is accepted but silently never applies `llm translation`
- [#56211](https://github.com/BerriAI/litellm/issues/56211) [Feature]: Give the "Model is blocked" refusal a stable error code, distinct from an upstream 403 `llm translation`
- [#56210](https://github.com/BerriAI/litellm/issues/56210) [Bug]: /model/info ignores litellm_params.custom_llm_provider when enriching a row from the cost map `llm translation`
- [#56209](https://github.com/BerriAI/litellm/issues/56209) [Bug]: No way to turn off the DB response cache; Caching page save drops `mode`
- [#56207](https://github.com/BerriAI/litellm/issues/56207) [Bug]: tool_choice rejected for gpt-5/gpt-6 names missing from the cost map, model_info ignored `llm translation`
- [#56206](https://github.com/BerriAI/litellm/issues/56206) [Bug]: Bedrock Converse Claude: foreign thinking signature 400s, no strip-and-retry like invoke `llm translation`
- [#56205](https://github.com/BerriAI/litellm/issues/56205) [Bug]: Response cache key ignores call type: /v1/messages cache hit returns a chat.completion body `llm translation`

#### 🔒 Closed Issues
- [#51171](https://github.com/BerriAI/litellm/issues/51171) [Feature]: Add an option to forward request params._meta from client to upstream MCP servers on tools/call
- [#55758](https://github.com/BerriAI/litellm/issues/55758) [Bug]: Mistral finish_reason "model_length" is reported as "stop", so truncated answers look complete
- [#55987](https://github.com/BerriAI/litellm/issues/55987) [Bug]: Message redaction replaces DecisionsResponse with a dict in callback
- [#36548](https://github.com/BerriAI/litellm/issues/36548) [Bug]: LoggingWorker strands its worker task and drops its queue when the event loop changes
- [#55522](https://github.com/BerriAI/litellm/issues/55522) token_counter counts Gemini thought signatures in tool_call_id, so enable_pre_call_checks rejects valid requests
- [#41176](https://github.com/BerriAI/litellm/issues/41176) [Bug]: /invitation/new 400s with misleading "User id does not exist" error on a fresh API-only deployment
- [#38718](https://github.com/BerriAI/litellm/issues/38718) cache_control_injection_points on /v1/messages lands as a stray top-level field instead of on a message, for long multi-turn tool-calling conversations (regression/gap in #31778)
- [#38799](https://github.com/BerriAI/litellm/issues/38799) [Bug]: Bedrock Converse rejects tool `custom` field ("tools.0.custom.strict: Extra inputs are not permitted") for cross-region inference profile Claude models
- [#55828](https://github.com/BerriAI/litellm/issues/55828) [Feature]: Cloudflare Workers AI image generation (Flux, Leonardo) through /v1/images/generations
- [#55897](https://github.com/BerriAI/litellm/issues/55897) [Bug]: Bedrock Runtime Responses cannot retrieve, cancel, or delete a stored response
- [#56051](https://github.com/BerriAI/litellm/issues/56051) [Feature]: Option to keep API-equivalent cost for Claude subscription OAuth requests (opt out of $0 allowance pricing from #52901)
- [#55572](https://github.com/BerriAI/litellm/issues/55572) [Bug]: Embedding pre-call check overcounts long text inputs and rejects ones within max_input_tokens
- [#54819](https://github.com/BerriAI/litellm/issues/54819) [Bug]: Disabling local token counting still runs synchronous stream chunk assembly on mid-stream disconnects and can trigger Pod NotReady
- [#56213](https://github.com/BerriAI/litellm/issues/56213) [Bug]: base_model from another provider's catalog gives a custom-priced deployment no cache rates
- [#38760](https://github.com/BerriAI/litellm/issues/38760) [Feature]: Add merge-safe authority for user metadata with hidden SCIM roots
- [#38781](https://github.com/BerriAI/litellm/issues/38781) [Bug]: proxy `--debug` is click-bound to the generic `DEBUG` env var — any unrelated shell `DEBUG=...` silently enables debug logging
- [#55761](https://github.com/BerriAI/litellm/issues/55761) ### Title
- [#55898](https://github.com/BerriAI/litellm/issues/55898) [Bug]: Native Vertex Live transcription loses duration-based cost without usageMetadata
- [#55835](https://github.com/BerriAI/litellm/issues/55835) [Feature]: word timestamps and speaker diarization for vertex_ai/gemini-3.5-transcribe
- [#55753](https://github.com/BerriAI/litellm/issues/55753) [Bug]: bedrock/openai/ route returns an empty stream (stream=True yields no content)
- [#55896](https://github.com/BerriAI/litellm/issues/55896) [Bug]: Azure MAI image edits return HTTP 400 when the client sends n=1
- [#56260](https://github.com/BerriAI/litellm/issues/56260) [Bug]: Native SQLx pool sends an empty `options` startup parameter, and the Supabase pooler (Supavisor) refuses the connection
- [#38815](https://github.com/BerriAI/litellm/issues/38815) [Bug]: Explicit free cache reads are charged at the full input rate
- [#56052](https://github.com/BerriAI/litellm/issues/56052) [Bug]: litellm-non_root image not published for any release after v1.110.4 (v1.111.x / v1.112.x missing)
- [#55915](https://github.com/BerriAI/litellm/issues/55915) [Bug]: Interaction polls and deletes log callback errors although nothing failed
- [#55964](https://github.com/BerriAI/litellm/issues/55964) [Bug]: Proxy keeps the backend model name in DecisionsResponse instead of the requested model
- [#49963](https://github.com/BerriAI/litellm/issues/49963) [Bug]: Respawned worker reuses the CLI-minted DB token with NUM_WORKERS > 1 (AZURE_POSTGRESQL_AUTH / IAM_TOKEN_DB_AUTH) → P1010 after expiry
- [#55939](https://github.com/BerriAI/litellm/issues/55939) [Bug]: User Usage export relabels historical spend after a virtual key changes owner
- [#56251](https://github.com/BerriAI/litellm/issues/56251) [Bug]: /v1/videos cost is $0 for a custom OpenAI-compatible video model despite output_cost_per_second set on the deployment

### Unsloth (`unslothai/unsloth`)

**Stars:** 80,904 · **Open issues:** 757 · **Last push:** <1h ago

On December 5, 2026, Unsloth released version v0.1.929-beta, introducing the Qwen4 35B-A3B model, a 35 billion parameter mixture of experts model with vision capabilities and a 1 million token context, which can be run locally using Dynamic GGUFs. Significant merged pull requests include enhancements for studio performance, such as the ability to preload a streamed module list and re-landings for Qwen-Image-2.1 with updated text encoder residency. Among the notable new issues, users reported that the Qwen4-35B-A3B model hangs on the Radeon AI PRO R9700, highlighting compatibility concerns. Additionally, the Linux installer encountered problems when creating virtual environments due to conflicting binaries on the PATH.

#### 🚀 New Releases
- [v0.1.929-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) Qwen4 is here!
- [v0.1.928-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.928-beta) Qwen4

#### ✅ Merged PRs
- [#21515](https://github.com/unslothai/unsloth/pull/21515) Studio: re-land Qwen-Image-2.1 16 GB text encoder residency, with idle-only 16384-row CUTLASS races
- [#21516](https://github.com/unslothai/unsloth/pull/21516) Studio video: map a bf16 text encoder on small hosts so Wan 2.2 5B loads on a 12.9 GB T4
- [#20410](https://github.com/unslothai/unsloth/pull/20410) Studio: Keep the previous reply when chat compacts
- [#21517](https://github.com/unslothai/unsloth/pull/21517) Studio: remember a verified dense twin's sha256 across restarts
- [#21513](https://github.com/unslothai/unsloth/pull/21513) Keep one GGUF integer format table in gguf_metadata.py
- [#20461](https://github.com/unslothai/unsloth/pull/20461) Installer: remember UNSLOTH_FORCE_ROCM_TORCH=1 across update, Repair and re-install
- [#21511](https://github.com/unslothai/unsloth/pull/21511) Record the DeepSeek-V4.1 GGUF table slicing in the Studio model-switch baseline
- [#21512](https://github.com/unslothai/unsloth/pull/21512) Studio: prefetch a streamed module list from its first forward
- [#21491](https://github.com/unslothai/unsloth/pull/21491) Studio H3 video GGUF on two cards: the text encoder runs on the second card
- [#21507](https://github.com/unslothai/unsloth/pull/21507) Studio video: three waiting LTX-2.5 clips run as a pair plus a solo instead of three solos
- [#21505](https://github.com/unslothai/unsloth/pull/21505) Run the per-GPU memory clock test on CPU-only torch builds
- [#21506](https://github.com/unslothai/unsloth/pull/21506) Studio FLUX.3: a multi-image request renders one image per call when request batching is serial
- [#21462](https://github.com/unslothai/unsloth/pull/21462) Revert "Studio: Qwen-Image-2.1 on 16 GB keeps part of the text encoder resident between text-to-image requests" (#21422)
- [#21504](https://github.com/unslothai/unsloth/pull/21504) Studio FLUX.3 FP8 on sm89: quantize a block's shared input once for its Q, K, V and MLP GEMMs
- [#21482](https://github.com/unslothai/unsloth/pull/21482) Record the 8-bit stochastic-rounding standalone loader in the risky-loader baseline
- [#21478](https://github.com/unslothai/unsloth/pull/21478) Studio tests: resolve the Muon TrainingArguments import when unsloth_zoo is not installed
- [#21453](https://github.com/unslothai/unsloth/pull/21453) Tensor parallel: compare the first batch over the tp group; CP digest covers packed_seq_lengths
- [#21489](https://github.com/unslothai/unsloth/pull/21489) Studio multi-GPU plan: frozen GGUF tables off the GPU, custom ep checked against the GPU count
- [#21479](https://github.com/unslothai/unsloth/pull/21479) Muon bf16 rounding kernel: comment its BLOCK constexpr
- [#21485](https://github.com/unslothai/unsloth/pull/21485) CPU backend: trl.SFTConfig(optim="adamw_4bit_unsloth") builds the 4-bit AdamW
- [#21486](https://github.com/unslothai/unsloth/pull/21486) auto_fit: step torchao 8-bit / 4-bit AdamW and Unsloth AdamW4bit inside backward
- [#21472](https://github.com/unslothai/unsloth/pull/21472) Muon: hand the Newton-Schulz stack over and use small stacks on GPUs under 80 SMs
- [#21484](https://github.com/unslothai/unsloth/pull/21484) List the Auto streamed eager INT8 capability table with its L4 measurement
- [#21471](https://github.com/unslothai/unsloth/pull/21471) EP: keep the padding drop under plain reentrant checkpoint recompute
- [#21483](https://github.com/unslothai/unsloth/pull/21483) Sharded loading: keep hub kernels off for the meta skeleton
- [#21481](https://github.com/unslothai/unsloth/pull/21481) Studio: name the GGUF base and quant on the Train and Export pages
- [#21469](https://github.com/unslothai/unsloth/pull/21469) Studio diffusion: a dense twin imports only transformers or diffusers, not a module named by model_index.json
- [#21473](https://github.com/unslothai/unsloth/pull/21473) 4-bit AdamW (adamw_4bit_unsloth) under native FSDP2 and tensor parallel: step each rank's local shard
- [#21463](https://github.com/unslothai/unsloth/pull/21463) Studio T4 INT8: race native W8A8 tiles at idle, not in the first denoise step
- [#21476](https://github.com/unslothai/unsloth/pull/21476) 4-bit decode bitsandbytes gate: per-GPU bandwidth read, forward AD and fake tensors stay off the fused path
- [#21467](https://github.com/unslothai/unsloth/pull/21467) Studio multi-GPU: placement status reports tensor parallel when TP-2 is placed
- [#21464](https://github.com/unslothai/unsloth/pull/21464) Studio: an eager compile verdict applies to every call of that shape, and a tie keeps compiled
- [#21452](https://github.com/unslothai/unsloth/pull/21452) Native FSDP2: opt-in row-sharded trainable input embedding
- [#21460](https://github.com/unslothai/unsloth/pull/21460) Lint: drop the duplicate _chain_restores and record the state_size loaders
- [#21429](https://github.com/unslothai/unsloth/pull/21429) Muon: split Newton-Schulz across DDP ranks
- [#21447](https://github.com/unslothai/unsloth/pull/21447) 8-bit / 32-bit Adam and AdEMAMix: decay the weight before the step, as torch AdamW and bitsandbytes #2040
- [#21455](https://github.com/unslothai/unsloth/pull/21455) Studio: Auto picks native INT8 for streamed, uncompiled FLUX.3 klein and Qwen-Image-2.1 loads on sm89
- [#21442](https://github.com/unslothai/unsloth/pull/21442) AsyncGRPO: let TRL tree-pack Qwen4-Exp, Qwen4-MoE and Inkling 2
- [#21457](https://github.com/unslothai/unsloth/pull/21457) Studio diffusion: key resident-release bookkeeping by module id, not the module
- [#21461](https://github.com/unslothai/unsloth/pull/21461) Tests: int8 split-placement fixtures no longer allocate on CUDA (CPU shards)
- [#21465](https://github.com/unslothai/unsloth/pull/21465) 4-bit decode: bitsandbytes fused GEMM for 2 to 64 rows on low-bandwidth sm89 (L4)
- [#21444](https://github.com/unslothai/unsloth/pull/21444) bitsandbytes stand-in: refuse per-parameter skip_zeros / max_unorm overrides before any weight steps
- [#21450](https://github.com/unslothai/unsloth/pull/21450) Studio VRAM estimate and parallel_auto: frozen n-gram / engram tables are not GPU weights
- [#21431](https://github.com/unslothai/unsloth/pull/21431) Muon: bf16 stochastic rounding, CPU SFTConfig(optim="muon"), native checkpoint resume and routing fixes
- [#21434](https://github.com/unslothai/unsloth/pull/21434) Studio: Qwen-Image-2.1 and Turbo share one cached dense text encoder, and a full disk is named
- [#21454](https://github.com/unslothai/unsloth/pull/21454) Parallel registry: expert parallel x Ulysses cp cells for OLMoE and gpt-oss
- [#21446](https://github.com/unslothai/unsloth/pull/21446) Optimizer kernels: bump the autograd version of weights written through raw pointers
- [#21449](https://github.com/unslothai/unsloth/pull/21449) Layer-major GA fit check and PP stage width: count Qwen4's hyper-connection streams
- [#21451](https://github.com/unslothai/unsloth/pull/21451) AsyncGRPO: refit transformers 5 renamed models under their checkpoint names
- [#21428](https://github.com/unslothai/unsloth/pull/21428) Price Muon, 4-bit AdamW and torchao low-bit AdamW state by layout; load AdamW4bit state through the state policy
- [#21448](https://github.com/unslothai/unsloth/pull/21448) GGUF export: name the file after the repo when the model came from an HF cache snapshot
- [#21445](https://github.com/unslothai/unsloth/pull/21445) CPU backend: build the 4-bit AdamW for optim=adamw_4bit_unsloth
- [#21443](https://github.com/unslothai/unsloth/pull/21443) bitsandbytes stand-in: rebuild the multi-tensor plan when optimizer state storage moves
- [#21416](https://github.com/unslothai/unsloth/pull/21416) CI: hold the in-process Studio API at Studio's fastapi pin (opentelemetry-api 1.46 breaks fastapi 0.165.1)
- [#21422](https://github.com/unslothai/unsloth/pull/21422) Studio: Qwen-Image-2.1 on 16 GB keeps part of the text encoder resident between text-to-image requests
- [#21435](https://github.com/unslothai/unsloth/pull/21435) Automatic int8 LoRA base: gate on the process's host RAM and the conversion's VRAM, see the model's GPU and every parameter
- [#21433](https://github.com/unslothai/unsloth/pull/21433) Tests: stub the FSDP2 DTensor save helper in the save-routing harness
- [#21437](https://github.com/unslothai/unsloth/pull/21437) Block compile: the Qwen4 MoE skip message gives the CheckpointError reason, not the override
- [#21438](https://github.com/unslothai/unsloth/pull/21438) Tests: a broken transformers model import fails instead of skipping; installed bitsandbytes on ROCm expects its own step
- [#21409](https://github.com/unslothai/unsloth/pull/21409) Studio ROCm: read a shipped TunableOp GEMM table only on the OS that measured it
- [#21432](https://github.com/unslothai/unsloth/pull/21432) Token balancing: estimate row lengths for vision datasets the collator tokenizes per batch
- [#21426](https://github.com/unslothai/unsloth/pull/21426) Studio: uncompiled native INT8 W8A8 Linears run the fused rotation + quant and fused-dequant GEMM kernels
- [#21423](https://github.com/unslothai/unsloth/pull/21423) Studio H3-Image stream tier: keep streamed DiT blocks through a denoise, price spread copies
- [#21427](https://github.com/unslothai/unsloth/pull/21427) Studio Train picker: read a split GGUF kept in a quant subfolder
- [#21418](https://github.com/unslothai/unsloth/pull/21418) RLOO: keep the sequence importance ratio finite past float32 exp overflow
- [#21047](https://github.com/unslothai/unsloth/pull/21047) Studio: the deferred int8 CUTLASS race never runs inside a back-to-back request
- [#21420](https://github.com/unslothai/unsloth/pull/21420) Studio: size GGUF runs from the GGUF header in the multi-GPU planner
- [#21417](https://github.com/unslothai/unsloth/pull/21417) DeepSeek-V4.1: fp32_linear stops saving fp32 copies of the router input and weight
- [#21419](https://github.com/unslothai/unsloth/pull/21419) LoRA GGUF export of an FSDP2-sharded model: save the adapter outside inference mode
- [#21415](https://github.com/unslothai/unsloth/pull/21415) CI: run the Multi-LoRA backward Dynamo test on the torch 2.6 floor lane
- [#21407](https://github.com/unslothai/unsloth/pull/21407) Studio cast cache: never sync the device inside another thread's CUDA graph capture
- [#21411](https://github.com/unslothai/unsloth/pull/21411) Studio: offer Lion 8-bit, AdEMAMix 8-bit and torchao AdamW 8-bit optimizers, relabel adamw_bnb_8bit
- [#21410](https://github.com/unslothai/unsloth/pull/21410) Trainer resume: load the tensors transformers 5 saved in the release layout
- [#21414](https://github.com/unslothai/unsloth/pull/21414) Expert parallel: drop trailing padding rows for 4-bit gpt-oss per-expert lists too
- [#21413](https://github.com/unslothai/unsloth/pull/21413) FP8 dequantize: cast unscaled fused expert stacks to the requested dtype
- [#21412](https://github.com/unslothai/unsloth/pull/21412) Studio: read a cached GGUF repo's training settings on the Train page
- [#21404](https://github.com/unslothai/unsloth/pull/21404) Studio sm75 INT8: size the CUTLASS row split by the codes it holds, not an int32 accumulator
- [#21406](https://github.com/unslothai/unsloth/pull/21406) Multi-LoRA: let torch 2.6 Dynamo trace MultiLoRA_W backward without a graph break
- [#21399](https://github.com/unslothai/unsloth/pull/21399) Qwen4 4-bit: keep the hyper-connection Linears in 16-bit (PPL 2.55 -> 1.99 on Qwen4-35B-A3B)
- [#21405](https://github.com/unslothai/unsloth/pull/21405) Studio ROCm: MiniMax-H3-Image sets MIOpen immediate mode on its own load
- [#21402](https://github.com/unslothai/unsloth/pull/21402) Studio: warn when a digest-gated diffusers fast path drifts, fail CI on it, accept diffusers 0.43.0
- [#21395](https://github.com/unslothai/unsloth/pull/21395) LoRA GGUF from Hugging Face Qwen3.5 weights: also write a fused-name LoRA for fused base GGUFs
- [#21396](https://github.com/unslothai/unsloth/pull/21396) Block compile keep-base budget: size hyper-connection layers by their experts, not the stream width
- [#21394](https://github.com/unslothai/unsloth/pull/21394) MultiLoRA grouped gate test: orient the oracle's LoRA delta for PEFT 0.18
- [#21381](https://github.com/unslothai/unsloth/pull/21381) test_token_balance_partition: spawn the gloo DDP ranks instead of forking a torch-warmed worker
- [#21389](https://github.com/unslothai/unsloth/pull/21389) LoRA GGUF from Hugging Face Qwen4 MoE weights: target the base GGUF's fused tensors
- [#21382](https://github.com/unslothai/unsloth/pull/21382) vLLM weight sync: send checkpoint names for transformers 5 renamed models (Mixtral)
- [#21376](https://github.com/unslothai/unsloth/pull/21376) MultiLoRA MoE: run the experts' own gate epilogue (clamps) in grouped mode
- [#21377](https://github.com/unslothai/unsloth/pull/21377) RL scorers: score real logits for a head padded past unpadded_vocab_size (Inkling)
- [#21378](https://github.com/unslothai/unsloth/pull/21378) DPO discopop: keep the modulated exp term finite past exp overflow
- [#21374](https://github.com/unslothai/unsloth/pull/21374) Security audit: re-pin reviewed unsloth-zoo 2026.12.2 sites and baseline the transformers 5.26.0 serve loop
- [#21239](https://github.com/unslothai/unsloth/pull/21239) Studio: expose pre-load Context Length in Run settings and OOM toast after failed model loads
- [#21365](https://github.com/unslothai/unsloth/pull/21365) Studio ROCm: widen weight-only int8 in one pass on Windows without Triton
- [#21330](https://github.com/unslothai/unsloth/pull/21330) Qwen4-35B-A3B: VLM processor and chat template without remote code, qwen4_moe packing and LoRA GGUF names
- [#21340](https://github.com/unslothai/unsloth/pull/21340) Qwen4-35B-A3B from its Hub id: load the tokenizer-compat tokenizer when the root one cannot be built
- [#21369](https://github.com/unslothai/unsloth/pull/21369) Keep Qwen4 MoE decoder layers out of block compile until checkpoint recompute matches
- [#21368](https://github.com/unslothai/unsloth/pull/21368) NVFP4 decode GEMV: cap the default rows at 4 on Triton < 3.3 (T4 torch 2.6 was 0.83x at 5-8 rows)
- [#21367](https://github.com/unslothai/unsloth/pull/21367) test_image_batch_any_card: wait for both verdict lookups instead of a fixed 0.3 s sleep
- [#21357](https://github.com/unslothai/unsloth/pull/21357) SR GPU tests: follow the multi-tensor route that #21228 added
- [#21370](https://github.com/unslothai/unsloth/pull/21370) Studio: make the llama.cpp engine settings findable in Settings search
- [#20939](https://github.com/unslothai/unsloth/pull/20939) Fix OpenAI text-to-speech in Studio
- [#21364](https://github.com/unslothai/unsloth/pull/21364) test_gguf_split_hub_shards: start each test from fresh hub options so an earlier local_files_only load cannot leak in
- [#20942](https://github.com/unslothai/unsloth/pull/20942) Studio: stop CPT runs that train turned-off projections
- [#21360](https://github.com/unslothai/unsloth/pull/21360) CI apt helper: test the mirror list with here-strings so pipefail cannot turn a match into a miss
- [#21356](https://github.com/unslothai/unsloth/pull/21356) Fix two tests red on main: tokenizer-compat revision check and an unencoded read_text
- [#20932](https://github.com/unslothai/unsloth/pull/20932) Studio: wait for the selected knowledge base to finish indexing
- [#21363](https://github.com/unslothai/unsloth/pull/21363) Studio: do not warn when the vision projector runs on the CPU
- [#21358](https://github.com/unslothai/unsloth/pull/21358) Fix test_optimized_precision_conflicts after #21326: carry stdlib-built globals into the extracted check
- [#21352](https://github.com/unslothai/unsloth/pull/21352) Tokenizer load tests: follow the tokenizer-compat fallback from #21340
- [#21359](https://github.com/unslothai/unsloth/pull/21359) README: refresh the Unsloth Desktop hero image
- [#21327](https://github.com/unslothai/unsloth/pull/21327) Studio video: load a bare GGUF repo's default denoiser; name a read-only or full disk when the LTX-2.5 sidecar cannot be built
- [#21333](https://github.com/unslothai/unsloth/pull/21333) Studio FP8: launch the fused Triton GEMM through an opaque op in compiled graphs
- [#21351](https://github.com/unslothai/unsloth/pull/21351) Library route tests: keep the real system-folder check on every OS
- [#21355](https://github.com/unslothai/unsloth/pull/21355) README: new Unsloth Desktop hero image with Qwen4
- [#21349](https://github.com/unslothai/unsloth/pull/21349) Bump installer pins to unsloth 2026.12.3 and unsloth-zoo 2026.12.2
- [#21344](https://github.com/unslothai/unsloth/pull/21344) Studio: size Windows discrete GPU loads to the free system commit
- [#21346](https://github.com/unslothai/unsloth/pull/21346) Studio: keep tool caches and compaction transcripts out of the Library
- [#21342](https://github.com/unslothai/unsloth/pull/21342) Studio: flat composer + button until hover, and drop the permission pill's extra padding
- [#21345](https://github.com/unslothai/unsloth/pull/21345) Studio: hide the transcript behind the composer's corners while a tool status shows
- [#21347](https://github.com/unslothai/unsloth/pull/21347) Studio: trim the Recent sort comments that missed #21334
- [#21343](https://github.com/unslothai/unsloth/pull/21343) Drop the duplicate _COMPUTE_BUFFER_ALLOC_FAILED_RE left by two merges
- [#21206](https://github.com/unslothai/unsloth/pull/21206) Native FSDP2: resume torchao 8-bit / 4-bit Adam state from its own optimizer.pt
- [#21339](https://github.com/unslothai/unsloth/pull/21339) Loader: name transformers 5.26.0 as the minimum for Qwen4 MoE (Qwen4-35B-A3B)
- [#21338](https://github.com/unslothai/unsloth/pull/21338) Count the partial expert-spill raise in the micro-batch re-derivation tripwire
- [#21329](https://github.com/unslothai/unsloth/pull/21329) Studio on Windows: warn before launch when GPU commit would exhaust the commit limit
- [#21335](https://github.com/unslothai/unsloth/pull/21335) fix(studio): convert mlx-lm Qwen4-MoE MLX checkpoints on mlx-vlm with native qwen4_moe
- [#21336](https://github.com/unslothai/unsloth/pull/21336) Studio: add a little left padding to the composer permission pill
- [#21337](https://github.com/unslothai/unsloth/pull/21337) Studio: keep the thread scrollbar's end visible below the composer
- [#21334](https://github.com/unslothai/unsloth/pull/21334) Studio: sort Recent models by the newer of last download and last load
- [#21331](https://github.com/unslothai/unsloth/pull/21331) Studio: an out-of-memory startup abort is not a flash-attention crash
- [#21332](https://github.com/unslothai/unsloth/pull/21332) Studio: keep vision tower keys out of the mlx-lm Qwen4 layout conversion
- [#21324](https://github.com/unslothai/unsloth/pull/21324) LoRA GGUF export: target the base GGUF's fused tensors (attn_qkv_gate, ssm_beta_alpha)
- [#21311](https://github.com/unslothai/unsloth/pull/21311) Studio: keep the spilled Auto context and the ubatch 2048 raise together
- [#21325](https://github.com/unslothai/unsloth/pull/21325) GGUF tokenizer: split qwen4 / qwen35 GGUFs like Qwen3.5's tokenizer.json
- [#21326](https://github.com/unslothai/unsloth/pull/21326) Split GGUF by repo id: fetch the other shards into the same Hub snapshot
- [#21322](https://github.com/unslothai/unsloth/pull/21322) Composer dock: find the tool status row by walking the form children
- [#21328](https://github.com/unslothai/unsloth/pull/21328) Studio: loop guard sampling for Qwen4 1-bit and IQ2_XXS quants
- [#21319](https://github.com/unslothai/unsloth/pull/21319) Studio: start Qwen4 at high reasoning effort with preserve thinking on
- [#21318](https://github.com/unslothai/unsloth/pull/21318) Keep live tool status above queued chat messages

#### 🐛 New Issues
- [#21397](https://github.com/unslothai/unsloth/issues/21397) [Bug] qwen 4 not launching `feature request` `bug` 💬3
- [#21372](https://github.com/unslothai/unsloth/issues/21372) [Bug] Some Gemini 3 models: Penalty is not enabled for this model (INVALID_ARGUMENT) `feature request` `bug` 💬2
- [#21522](https://github.com/unslothai/unsloth/issues/21522) [Bug] Tool-result compaction and context rebuilds change earlier history, forcing 40K-100K token re-processing 💬1
- [#21524](https://github.com/unslothai/unsloth/issues/21524) [Bug] Reproducible 400 "Cannot have 2 or more assistant messages at the end" (stale assistant placeholder suspected); edit/resend regenerations create no chat_generation_runs rows 💬1
- [#21523](https://github.com/unslothai/unsloth/issues/21523) [Bug] Mid-generation context rebuild is not persisted to the message chain -> next user message re-evals full prefix; LCP one token below first checkpoint forces re-process from 0 💬1
- [#21520](https://github.com/unslothai/unsloth/issues/21520) Qwen4-35B-A3B GGUF hangs Radeon AI PRO R9700 (gfx1201); works on Strix Halo (gfx1151) `feature request` `bug` 💬1
- [#21474](https://github.com/unslothai/unsloth/issues/21474) Linux installer fails at "create venv" when a different `uv` binary is on PATH (e.g. cargo-installed) — installer should use a bundled/pinned uv `feature request` `bug` 💬1
- [#21488](https://github.com/unslothai/unsloth/issues/21488) [Feature] NPU acceleration for Qualcomm HTP backend `feature request` 💬1
- [#21421](https://github.com/unslothai/unsloth/issues/21421) [Feature] Context Awareness & Audit APIs for Self-Managing LLM Sessions `feature request` 💬1
- [#21401](https://github.com/unslothai/unsloth/issues/21401) [Bug] `unsloth start pi`: user extensions are linked into the ephemeral agent dir, but its models.json/auth.json exclude every other provider — extension-provided models silently fail 💬1
- [#21391](https://github.com/unslothai/unsloth/issues/21391) [Bug] Download doesn't resume `feature request` `bug` 💬1
- [#21387](https://github.com/unslothai/unsloth/issues/21387) [Bug] Project loses its linked folder on disk `feature request` `bug` 💬1
- [#21375](https://github.com/unslothai/unsloth/issues/21375) Studio (macOS): Kokoro 82M from `audio-cpp/audio.cpp-gguf` disappears after download — `resolve()` returns None for umbrella model id 💬1
- [#21380](https://github.com/unslothai/unsloth/issues/21380) [Bug] llama.cpp b12966-mix Vulkan build crashes (0xC0000005) at warmup loading qwen4exp GGUF on Strix Halo (gfx1151) `feature request` `bug` 💬1
- [#21528](https://github.com/unslothai/unsloth/issues/21528) [Feature] Add support for oMLX and Splash inference engines on macOS
- [#21521](https://github.com/unslothai/unsloth/issues/21521) [Bug] `{{$time}}` in the system prompt forces a full prompt re-process on every message
- [#21519](https://github.com/unslothai/unsloth/issues/21519) [Feature] Studio: download one large Hub file over several HTTP Range connections
- [#21510](https://github.com/unslothai/unsloth/issues/21510) [Feature] Studio: let a Custom connection read each model's reasoning effort levels from /models
- [#21475](https://github.com/unslothai/unsloth/issues/21475) [Bug] Qwen4 MLX native Python renderer hides reasoning controls in Studio
- [#21430](https://github.com/unslothai/unsloth/issues/21430) [Feature] Differentiate MTP vs. standard GGUF variants in Unsloth Desktop Model Hub and default to smaller non-MTP builds `feature request`
- [#21398](https://github.com/unslothai/unsloth/issues/21398) [Bug] Windows chat-only install fails creating C:\tc when Long Paths are disabled `feature request` `bug`
- [#21388](https://github.com/unslothai/unsloth/issues/21388) Studio: managed Strata engine on Windows x64 (AMD ROCm)
- [#21384](https://github.com/unslothai/unsloth/issues/21384) [Feature Request] Add granite_docling architecture support (Granite Docling V2, 500M / 2B)
- [#21383](https://github.com/unslothai/unsloth/issues/21383) [Studio] [Feature Request] Let users manually choose which GPU to use (AMD iGPU is being ignored in favor of a weak NVIDIA dGPU)

#### 🔒 Closed Issues
- [#17552](https://github.com/unslothai/unsloth/issues/17552) [Feature] kromoss support in studio
- [#20478](https://github.com/unslothai/unsloth/issues/20478) [Feature] Image and Video RAG input for Embeddingemma 2 on Unsloth Desktop
- [#19579](https://github.com/unslothai/unsloth/issues/19579) [Bug] BF16 stochastic rounding changes the next AdamW update after resume when a weight was inactive
- [#20490](https://github.com/unslothai/unsloth/issues/20490) [Bug] Connection error of MCP server when an argument has a Leading space
- [#21524](https://github.com/unslothai/unsloth/issues/21524) [Bug] Reproducible 400 "Cannot have 2 or more assistant messages at the end" (stale assistant placeholder suspected); edit/resend regenerations create no chat_generation_runs rows
- [#21523](https://github.com/unslothai/unsloth/issues/21523) [Bug] Mid-generation context rebuild is not persisted to the message chain -> next user message re-evals full prefix; LCP one token below first checkpoint forces re-process from 0
- [#19930](https://github.com/unslothai/unsloth/issues/19930) [Bug / Feature] Keep Original Name Spelling in Parentheses in Unsloth Translate
- [#20106](https://github.com/unslothai/unsloth/issues/20106) [Bug] InBackwardOptimizer.step() / _step_params() leaves _done populated on exception, bricking subsequent backward passes with spurious RuntimeError
- [#19581](https://github.com/unslothai/unsloth/issues/19581) [Bug] Masked diffusion drops an output-head hook installed after the first training batch
- [#20879](https://github.com/unslothai/unsloth/issues/20879) [Bug] `gpt-4o-mini-tts`, `tts-1` and `tts-1-hd` stop working on January 6, 2027
- [#21171](https://github.com/unslothai/unsloth/issues/21171) [Bug] Context length hidden before model load, blocking OOM recovery (plus auto-clamp fallback)

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,228 · **Open issues:** 453 · **Last push:** 5h ago

On December 5, 2026, there were no new releases for AIBrix, but several significant developments emerged from merged pull requests and newly reported issues. Notably, PR #3734 introduced a feature for gateway canary routing via the x-aibrix-canary mechanism, enhancing the deployment capabilities of the platform. Among the bug reports, issue #3742 highlighted a problem with the KV-sync prefix index incorrectly treating blocks for different images or cache_salts as identical prefixes, which could impact retrieval accuracy. Additionally, issues #3745 and #3746 pointed out critical misconfigurations in the InfiniStore KVCache backend and the ModelAdapter controller, respectively. These emerging challenges indicate areas needing prompt attention to enhance system reliability and functionality.

#### ✅ Merged PRs
- [#3734](https://github.com/vllm-project/aibrix/pull/3734) [Feat] Gateway canary routing via x-aibrix-canary

#### 🐛 New Issues
- [#3742](https://github.com/vllm-project/aibrix/issues/3742) [Bug] KV-sync prefix index ignores vLLM extra_keys: blocks for different images or cache_salts score as the same prefix `kind/bug` `area/gateway` `area/kv-cache` 💬4
- [#3740](https://github.com/vllm-project/aibrix/issues/3740) [RFC]: Eliminate redundant ext_proc BodyMutation echoes and per-chunk SSE streaming allocations `area/gateway` `triage/accepted` `kind/feature` 💬3
- [#3745](https://github.com/vllm-project/aibrix/issues/3745) [Bug] InfiniStore KVCache backend ignores spec.cache.env `kind/bug` `triage/accepted` `area/kv-cache` `bug` 💬2
- [#3746](https://github.com/vllm-project/aibrix/issues/3746) [Bug] ModelAdapter controller ignores model.aibrix.ai/port and always dials the engine on 8000 `kind/bug` `triage/accepted` `area/orchestration` 💬1
- [#3744](https://github.com/vllm-project/aibrix/issues/3744) Support SGLang-Omni serving and autoscaling with single- and dual-GPU examples `area/autoscaling` `area/gateway` `triage/accepted` `kind/feature`

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,631 · **Open issues:** 712 · **Last push:** 6h ago

On December 5, 2026, there were no new releases for Semantic Router, but several significant updates were merged. Notably, PR #5248 introduced response-cache inspection and lifecycle management through a new CLI, enhancing the system's caching capabilities. Additionally, various bug fixes addressed issues such as invalid answer handling in Recipe Lab (#7882), which improves the reliability of the recipe mechanisms, and enhancements to Helm rollouts for ReadWriteOncePod model claims (#7816). Among new issues reported today, #8051 raised concerns about local rate-limit rules being silently enforced per minute with an unknown `unit`, highlighting a potential area for prompt attention.

#### ✅ Merged PRs
- [#7983](https://github.com/vllm-project/semantic-router/pull/7983) [Docs] Use the dev CLI channel and a workable token budget in the AMD ROCm guide
- [#7995](https://github.com/vllm-project/semantic-router/pull/7995) [Bug] Helm: omit Dashboard HTTPRoute hostnames when the hostname is empty
- [#7980](https://github.com/vllm-project/semantic-router/pull/7980) [Docs] Use criteria in the System One get-started examples
- [#7882](https://github.com/vllm-project/semantic-router/pull/7882) [Bug] Reject invalid answer_ok values in Recipe Lab answer banks
- [#7816](https://github.com/vllm-project/semantic-router/pull/7816) [Bug] Fix Helm rollouts for ReadWriteOncePod model claims
- [#7802](https://github.com/vllm-project/semantic-router/pull/7802) [Bug] Preserve externally managed Ingresses when ingress is disabled
- [#5248](https://github.com/vllm-project/semantic-router/pull/5248) [Feature] Add response-cache inspection and lifecycle management CLI
- [#7981](https://github.com/vllm-project/semantic-router/pull/7981) [CI/Build] Batch compatible Go unit tests in Router Contracts

#### 🐛 New Issues
- [#8051](https://github.com/vllm-project/semantic-router/issues/8051) [Bug] A local rate-limit rule with an unknown `unit` is silently enforced per minute `bug` `accepted` `wg/data-plane-networking` 💬3
- [#8036](https://github.com/vllm-project/semantic-router/issues/8036) [Bug] Recipe learning changes the default recipe for replay evidence from another recipe `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#8037](https://github.com/vllm-project/semantic-router/issues/8037) [Bug] benchmark run rejects large dataset-backed plans exported by benchmark plan `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8077](https://github.com/vllm-project/semantic-router/issues/8077) [Feature] Per-recipe router configuration: incremental activation, isolated validation and per-recipe versions `enhancement` `needs-acceptance` 💬2
- [#8050](https://github.com/vllm-project/semantic-router/issues/8050) [Bug] Windows CLI returns exit 1 for valid configs when stdout uses GBK `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#8052](https://github.com/vllm-project/semantic-router/issues/8052) [Bug] Prompt compression returns empty text when every sentence is larger than max_tokens `bug` `accepted` `wg/agentic-context` 💬2
- [#8055](https://github.com/vllm-project/semantic-router/issues/8055) [Bug] Standalone fallback never calls a healthy backup when the primary 503 body stalls `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#8043](https://github.com/vllm-project/semantic-router/issues/8043) [Bug] Operator drops the Deployment progress deadline when no Router replica is ready `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬2
- [#8044](https://github.com/vllm-project/semantic-router/issues/8044) [Bug] Responses API stays unavailable after Redis comes up `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#8049](https://github.com/vllm-project/semantic-router/issues/8049) [Bug] File-backed Router Replay deletes records using the old TTL after hot reload `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬2
- [#8042](https://github.com/vllm-project/semantic-router/issues/8042) [Bug] vllm-srun silently ignores device, engine and family flags with --models `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8041](https://github.com/vllm-project/semantic-router/issues/8041) [Bug] Local config apply --mode merge cannot stage restart-required changes `bug` `accepted` `ready-for-dev` `wg/developer-experience-ecosystem` 💬1
- [#8033](https://github.com/vllm-project/semantic-router/issues/8033) [Bug] Dashboard Re-run drops saved session context and sampling seed from dry runs `bug` `accepted` `ready-for-dev` `wg/evaluation-quality` 💬1
- [#8079](https://github.com/vllm-project/semantic-router/issues/8079) [Bug] DSL formatter drops required quotes from names that start with a digit, hyphen, dot or slash `needs-acceptance` `wg/mom-routing`
- [#8078](https://github.com/vllm-project/semantic-router/issues/8078) [Bug] Operator changes the gRPC Service target port without updating the Router listener `needs-acceptance` `wg/enterprise-environment`
- [#8062](https://github.com/vllm-project/semantic-router/issues/8062) [Research] Verify preprocessing and tokenizer parity for the jailbreak classifier `needs-acceptance` `wg/router-models-inference-runtime`
- [#8063](https://github.com/vllm-project/semantic-router/issues/8063) [Research] Measure jailbreak classifier decision stability across input transformations `needs-acceptance` `wg/router-models-inference-runtime`
- [#8061](https://github.com/vllm-project/semantic-router/issues/8061) [Research] Benchmark jailbreak classifier latency and throughput under concurrent guard traffic `needs-acceptance` `wg/router-models-inference-runtime`

#### 🔒 Closed Issues
- [#7912](https://github.com/vllm-project/semantic-router/issues/7912) [Bug] System One get-started pages use question fields that vllm-sr/5.0 refuses
- [#5247](https://github.com/vllm-project/semantic-router/issues/5247) [Feature] Expose response cache inspection and lifecycle commands via vllm-sr CLI
- [#7830](https://github.com/vllm-project/semantic-router/issues/7830) [Bug] Recipe Lab reads string "false" as a correct answer
- [#7571](https://github.com/vllm-project/semantic-router/issues/7571) [Bug] DSL decompiler writes small floats as 1e-05, which the DSL parser rejects
- [#7915](https://github.com/vllm-project/semantic-router/issues/7915) [Bug] AMD ROCm guide installs the stable CLI before validating a main-branch recipe
- [#7741](https://github.com/vllm-project/semantic-router/issues/7741) [Bug] Model runtime: a deeply nested JSON body answers 500 text/plain and is counted as 200 in vllm_srun_requests_total
- [#7805](https://github.com/vllm-project/semantic-router/issues/7805) [Bug] Helm Router rollouts stall with a single replica on a ReadWriteOncePod model claim
- [#7800](https://github.com/vllm-project/semantic-router/issues/7800) [Bug] Operator deletes an independently managed Ingress when Router ingress is disabled
- [#7777](https://github.com/vllm-project/semantic-router/issues/7777) [Feature] Let operators name and version a routing config
- [#7703](https://github.com/vllm-project/semantic-router/issues/7703) [Bug] Helm installs fail when a generated Service name exceeds 63 characters
- [#7841](https://github.com/vllm-project/semantic-router/issues/7841) [Bug] Valkey GLIDE archive blocks ExtProc tests on macOS
- [#7965](https://github.com/vllm-project/semantic-router/issues/7965) [Bug] Model runtime: vllm-srun cannot start on Windows because cli.py imports pwd
- [#7972](https://github.com/vllm-project/semantic-router/issues/7972) [Bug] Helm renders an invalid Dashboard HTTPRoute for an empty hostname

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*