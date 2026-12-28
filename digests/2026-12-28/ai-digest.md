# 📡 AI Ecosystem Digest — 2026-12-28

> Generated 2026-12-28 02:41 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,710 | 19 | 1 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 140,309 | 18 | 0 | 50 | 8 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,320 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,615 | 2 | 0 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 236,947 | 18 | 11 | 3 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,620 | 21 | 25 | 7 | 1 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,939 | 143 | 168 | 132 | 0 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 276,719 | 17 | 21 | 18 | 2 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,723 | 29 | 4 | 13 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,251 | 27 | 13 | 23 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,993 | 17 | 18 | 15 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 191,644 | 6 | 2 | 7 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,253 | 7 | 9 | 64 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 85,477 | 19 | 20 | 330 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,277 | 10 | 3 | 3 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,971 | 23 | 22 | 3 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple driver updates with versions from **rust-v0.181.0-alpha.25** to **rust-v0.181.0-alpha.32**.
- **Qwen Code** introduced a nightly release with version **v0.32.0-nightly.20261227.86ebe1c4**.
- **Hermes Agent** released version **v1.1.2**, alongside a canary version **canary.20261227T064431Z-v1.1.1**.
- **Claude Code** addressed a critical bug with the new issue [#120824](https://github.com/anthropics/claude-code/issues/120824) about mandatory skills not loading before actions.
- **Qwen Code** faced significant CI failure issues, highlighted by the new issue [#22686](https://github.com/QwenLM/qwen-code/issues/22686) with **34 comments**.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,710 · **Open issues:** 12,680 · **Last push:** 1h ago

On December 28, 2026, there were no new releases or merged pull requests for Claude Code, indicating a routine maintenance day. However, several new issues were submitted, with #120824 highlighting a bug where mandatory skills are not properly loaded before actions, despite project rules requiring them. Notably, #120802 reports that the model Opus 5.6 is generating destructive or broken shell commands during lengthy Linux tasks, raising concerns about reliability. Other significant issues include #120985 regarding trimmed session titles in the VSCode extension and #120980 about an unwanted feedback prompt that appears repeatedly.

#### 🐛 New Issues
- [#120824](https://github.com/anthropics/claude-code/issues/120824) [Bug] Mandatory skills not loaded before actions, even when required by project rules `bug` `platform:macos` `area:model` `area:skills` 💬2
- [#120985](https://github.com/anthropics/claude-code/issues/120985) [BUG] VSCode extension: Go to file… command ("workbench.action.quickOpen") shows trimmed Claude’s sessions titles `bug` `platform:macos` `platform:vscode` `area:vscode` 💬2
- [#120802](https://github.com/anthropics/claude-code/issues/120802) [MODEL] Opus 5.6 repeatedly generates destructive or broken shell commands during long-running Linux tasks `bug` `platform:linux` `area:model` `area:bash` 💬2
- [#120943](https://github.com/anthropics/claude-code/issues/120943) [BUG] claude --bg --resume starts a copy when a session file is left over from before a WSL restart `bug` `has repro` `platform:linux` `platform:wsl` 💬1
- [#120986](https://github.com/anthropics/claude-code/issues/120986) Voice mode as mission control: one call to run every session and agent `enhancement` `area:agents`
- [#120885](https://github.com/anthropics/claude-code/issues/120885) [Bug] MCP elicitation dialog truncates message with no way to expand or scroll `bug` `platform:macos` `area:tui` `area:mcp` 💬1
- [#120980](https://github.com/anthropics/claude-code/issues/120980) [Bug] Unwanted "How is Claude doing?" feedback prompt appears repeatedly `bug` `platform:macos` `area:tui` 💬1
- [#120816](https://github.com/anthropics/claude-code/issues/120816) [BUG] Desktop (Windows): archived Remote Control session reappears under the local folder group and has to be archived again `bug` `has repro` `platform:windows` `area:desktop` 💬1
- [#120992](https://github.com/anthropics/claude-code/issues/120992) [BUG] Desktop voice mode keeps saying none of the started sessions is running, unasked and wrong `bug` `platform:macos` `area:desktop`
- [#120991](https://github.com/anthropics/claude-code/issues/120991) The web analysis, web page reviews, and corrections work great! `question`
- [#120990](https://github.com/anthropics/claude-code/issues/120990) [Desktop] Let a saved environment be the default for new sessions (WSL) `enhancement` `platform:windows` `platform:wsl` `area:desktop`
- [#120989](https://github.com/anthropics/claude-code/issues/120989) Sandbox teardown unlinks the live /tmp/.X11-unix/X0 socket; every new X11 client fails system-wide (Hyprland/Wayland) `bug` `platform:linux` `area:sandbox`
- [#120988](https://github.com/anthropics/claude-code/issues/120988) [Bug] Safety classifier blocks legitimate smart contract security audit work `bug` `platform:windows` `area:permissions`
- [#120987](https://github.com/anthropics/claude-code/issues/120987) [GitHub integration] project channel (Projects) session gets HTTP 403 from the GitHub AP `bug` `area:auth` `area:claude-code-web` `github-integration`
- [#120984](https://github.com/anthropics/claude-code/issues/120984) [BUG] Extremelly slow upload speeds `bug` `area:networking` `performance`
- [#120983](https://github.com/anthropics/claude-code/issues/120983) [FEATURE] Feature request: sub-threads inside project threads `enhancement`
- [#120982](https://github.com/anthropics/claude-code/issues/120982) [BUG] Session freezes permanently on Linux: main thread stuck in futex wait at 0% CPU, children not reaped, SIGTERM ignored (2.1.358) `bug` `platform:linux` `area:core` `perf:reliability`
- [#120981](https://github.com/anthropics/claude-code/issues/120981) [FEATURE] Time limit for permission grants, including cloud environment network access `enhancement` `area:claude-code-web` `area:networking` `area:permissions`
- [#120979](https://github.com/anthropics/claude-code/issues/120979) [GitHub integration] `bug` `platform:web` `area:integrations` `github-integration`

#### 🔒 Closed Issues
- [#120979](https://github.com/anthropics/claude-code/issues/120979) [GitHub integration]

### OpenAI Codex (`openai/codex`)

**Stars:** 140,309 · **Open issues:** 31,323 · **Last push:** 6h ago

In the last 24 hours, several new versions of Rust have been released, including v0.181.0-alpha.32, along with previous versions down to v0.181.0-alpha.25. Key updates include enhancements to the TypeScript SDK, such as support for per-thread instructions, local thread tags, and improved error handling by raising `TurnFailedError` in the Python SDK’s `stream_text()`. Additionally, merged pull requests focused on streamlining thread management and allowing callers to add context without starting a turn in the Python SDK. Notably, a hot issue was raised regarding GPT-6.3 Astra being chosen in Codex while responses appear to come from the older GPT-5.6 Luna, which has drawn attention and concern among users.

#### 🚀 New Releases
- [rust-v0.181.0-alpha.32](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32) 0.181.0-alpha.32
- [rust-v0.181.0-alpha.31](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.31) 0.181.0-alpha.31
- [rust-v0.181.0-alpha.30](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.30) 0.181.0-alpha.30
- [rust-v0.181.0-alpha.29](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.29) 0.181.0-alpha.29
- [rust-v0.181.0-alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.28) 0.181.0-alpha.28
- [rust-v0.181.0-alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.27) 0.181.0-alpha.27
- [rust-v0.181.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.26) 0.181.0-alpha.26
- [rust-v0.181.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.25) 0.181.0-alpha.25

#### ✅ Merged PRs
- [#71239](https://github.com/openai/codex/pull/71239) Support checked binary file downloads over exec-server Noise connections
- [#71230](https://github.com/openai/codex/pull/71230) Let TypeScript SDK callers steer a running turn
- [#71229](https://github.com/openai/codex/pull/71229) Support per-thread instructions in the TypeScript SDK
- [#71227](https://github.com/openai/codex/pull/71227) Add local thread tags and confirmed thread deletion to the TypeScript SDK
- [#71222](https://github.com/openai/codex/pull/71222) Raise `TurnFailedError` for failed turns in the Python SDK's `stream_text()`
- [#71221](https://github.com/openai/codex/pull/71221) Add a shared reader-writer lock for Python SDK tools
- [#71220](https://github.com/openai/codex/pull/71220) Add isolated tool jobs to the Python SDK
- [#71218](https://github.com/openai/codex/pull/71218) Support switching models during a turn in the Python SDK
- [#71217](https://github.com/openai/codex/pull/71217) Fix final response selection after retries in the TypeScript SDK
- [#71215](https://github.com/openai/codex/pull/71215) Resume unloaded threads on the first turn after unarchive in Python
- [#71212](https://github.com/openai/codex/pull/71212) Wait for local shutdown before restarting `AsyncCodex`
- [#71211](https://github.com/openai/codex/pull/71211) Stop buffering global notifications in high-level Python SDK clients
- [#71210](https://github.com/openai/codex/pull/71210) Reuse the TypeScript SDK writer on retries from failed turn callbacks
- [#71208](https://github.com/openai/codex/pull/71208) Fix plugin MCP launch directories for symlinked TypeScript SDK projects
- [#71205](https://github.com/openai/codex/pull/71205) Send stdin EOF before waiting for Python SDK launchers to exit
- [#71157](https://github.com/openai/codex/pull/71157) Avoid reporting unconfirmed usage resets as failures in the TUI
- [#71143](https://github.com/openai/codex/pull/71143) Let TypeScript SDK clients browse and rename saved threads
- [#71139](https://github.com/openai/codex/pull/71139) Let Codex call Python functions as thread-scoped tools in the SDK
- [#71141](https://github.com/openai/codex/pull/71141) Organize the Python SDK docs around common tasks
- [#71140](https://github.com/openai/codex/pull/71140) Expose MCP server status in the Python SDK
- [#71138](https://github.com/openai/codex/pull/71138) Reset the Python SDK's async client thread pools after fork
- [#71133](https://github.com/openai/codex/pull/71133) Let TypeScript SDK callers answer MCP elicitation requests
- [#71134](https://github.com/openai/codex/pull/71134) Add bounded local file reads to the TypeScript SDK
- [#71131](https://github.com/openai/codex/pull/71131) Add typed structured output and optional repair to TypeScript SDK runs
- [#71130](https://github.com/openai/codex/pull/71130) Let Python SDK callers add context without starting a turn
- [#71125](https://github.com/openai/codex/pull/71125) Support legacy MCP servers over SSE in the TypeScript SDK
- [#71124](https://github.com/openai/codex/pull/71124) Align TypeScript SDK API key handling with Agent Plugins and Bedrock
- [#71123](https://github.com/openai/codex/pull/71123) Add thread archiving and restoration to the TypeScript SDK
- [#71122](https://github.com/openai/codex/pull/71122) Add a per-turn option to preserve input order in the TypeScript SDK
- [#71117](https://github.com/openai/codex/pull/71117) Allow one local repair of structured output in the Python SDK
- [#71116](https://github.com/openai/codex/pull/71116) Estimate per-turn token costs by model in the Python SDK
- [#71115](https://github.com/openai/codex/pull/71115) Add per-connection MCP controls to the TypeScript SDK
- [#71114](https://github.com/openai/codex/pull/71114) Add file checkpoints to the TypeScript SDK
- [#71112](https://github.com/openai/codex/pull/71112) Add `subagent_events()` to Python SDK turn handles
- [#71113](https://github.com/openai/codex/pull/71113) Add local thread tags and permanent thread deletion to the Python SDK
- [#71111](https://github.com/openai/codex/pull/71111) Add named subagent roles to the Python SDK
- [#71110](https://github.com/openai/codex/pull/71110) Support namespaced and deferred function tools in the TypeScript SDK
- [#71107](https://github.com/openai/codex/pull/71107) Add in-process MCP server hosting to the Python SDK
- [#71106](https://github.com/openai/codex/pull/71106) Preserve global notifications when Python SDK async reads are cancelled
- [#71105](https://github.com/openai/codex/pull/71105) Support custom App Server transports in the Python SDK
- [#71104](https://github.com/openai/codex/pull/71104) Support `PreToolUse` hooks in the TypeScript SDK
- [#71103](https://github.com/openai/codex/pull/71103) Support custom CLI launchers in the TypeScript SDK
- [#71099](https://github.com/openai/codex/pull/71099) Add token cost estimates to the TypeScript SDK
- [#71095](https://github.com/openai/codex/pull/71095) Let TypeScript SDK callers answer agent questions during a turn
- [#71094](https://github.com/openai/codex/pull/71094) Add display text and local file watching helpers to the TypeScript SDK
- [#71093](https://github.com/openai/codex/pull/71093) Fix unpickling of JSON-RPC errors in the Python SDK
- [#71090](https://github.com/openai/codex/pull/71090) Check the saved provider’s login when resuming TypeScript SDK threads
- [#71089](https://github.com/openai/codex/pull/71089) Add a subagent activity tracker to the TypeScript SDK
- [#71088](https://github.com/openai/codex/pull/71088) Type web search actions and results in the TypeScript SDK
- [#71087](https://github.com/openai/codex/pull/71087) Share async login results across Python SDK waiters

#### 🐛 New Issues
- [#71233](https://github.com/openai/codex/issues/71233) GPT-6.3 Astra selected in Codex but responses appear to be served by GPT-5.6 Luna `bug` `model-behavior` `app` 💬7
- [#71282](https://github.com/openai/codex/issues/71282) [Windows] GPT-6.3 Astra in Codex appears to be served by GPT-5.6 Luna (Dubias + ModelTrace) `bug` `model-behavior` `windows-os` `app` 💬2
- [#71156](https://github.com/openai/codex/issues/71156) Preserve verification results across turns and flag when the worktree or build inputs have changed `enhancement` `windows-os` `app` `session` 💬2
- [#71286](https://github.com/openai/codex/issues/71286) Title: Codex Cloud workspace offline – Original environment recovery required `bug` `codex-web` `app` `connectivity` 💬2
- [#71245](https://github.com/openai/codex/issues/71245) Codex Cloud: active workspace loses exec-server access with HTTP 502 and has no offline export for uncommitted files `bug` `codex-web` `connectivity` 💬2
- [#71300](https://github.com/openai/codex/issues/71300) macOS 27.3.1: Computer Use stuck in permission setup loop (“Computer Use permissions are not granted”) even with Any App On `bug` `app` `computer-use` 💬1
- [#71299](https://github.com/openai/codex/issues/71299) Repeated cybersecurity false positives block legitimate open-source ML development and subsequent follow-up messages `bug` `app` `safety-check` 💬1
- [#71290](https://github.com/openai/codex/issues/71290) [Codex Cloud] Personal Pro account gets HTTP 403 for default and custom environments; separate unexpected model-routing change `bug` `codex-web` `auth` 💬1
- [#71288](https://github.com/openai/codex/issues/71288) False-positive cybersecurity safeguard (Daybreak) interrupts routine LLVM 23 AArch64 compiler debugging `bug` `CLI` `safety-check` 💬1
- [#71301](https://github.com/openai/codex/issues/71301) [Windows] A crash during dictation leaves music ducked, and dictation after relaunch lowers it again `bug` `windows-os` `app`
- [#71296](https://github.com/openai/codex/issues/71296) Windows: remote plugin install aborts with “failed to set mtime” on the first file of a zero-dated bundle `bug` `windows-os` `app` `skills`
- [#71298](https://github.com/openai/codex/issues/71298) Linux sandbox denies shutdown(SHUT_WR) on AF_UNIX socketpair with EPERM, breaking synchronous stdin EOF `bug` `sandbox` `CLI`
- [#71297](https://github.com/openai/codex/issues/71297) Windows sandbox command environment injects GIT_CONFIG_* safe.directory entries and GIT_PAGER — supported way to avoid inherited GIT_* variables? `bug` `windows-os` `sandbox` `CLI`
- [#71295](https://github.com/openai/codex/issues/71295) GPT-6.3 Astra reported a hardcoded zero for human decisions and omitted limitations of a simulated engineering comparison `bug` `model-behavior` `rate-limits`
- [#71294](https://github.com/openai/codex/issues/71294) Completion Bonus: A Smart Usage Limit Extension to Improve Customer Retention and Satisfaction `enhancement` `rate-limits` `app`
- [#71293](https://github.com/openai/codex/issues/71293) [macOS] Open the native @ file picker in the current project directory by default `enhancement` `app`
- [#71292](https://github.com/openai/codex/issues/71292) Codex Desktop: let each window show only one project’s chats in the sidebar `enhancement` `app` `session`
- [#71291](https://github.com/openai/codex/issues/71291) [Windows][ChatGPT] Repeated “Error in message stream” interrupts partially generated responses, even after opening a new window `bug` `windows-os` `connectivity`

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,615 · **Open issues:** 2,269 · **Last push:** 2d ago

On December 28, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI, marking a routine day for the project. However, two new issues were reported: issue #5865 highlights a problem where the remote (AHP) turn never completes when a steering message is pending at the end of an autopilot turn, indicating potential challenges with task synchronization. Additionally, issue #5863 details a bug in the Copilot app where the plugin's stdio MCP server fails to start during idle-unloaded chat resumes, which could affect user experience. These emerging issues underscore ongoing stability and performance challenges for the Copilot CLI.

#### 🐛 New Issues
- [#5865](https://github.com/github/copilot-cli/issues/5865) Remote (AHP) turn never finishes when a steering message is pending as an autopilot turn ends with task_complete `triage`
- [#5863](https://github.com/github/copilot-cli/issues/5863) Copilot app: plugin's stdio MCP server is sometimes not started when an idle-unloaded chat resumes (hooks run, tool list empty) `triage`

### OpenCode (`anomalyco/opencode`)

**Stars:** 236,947 · **Open issues:** 3,911 · **Last push:** 2h ago

On December 28, 2026, OpenCode had a relatively routine maintenance day with no new releases. Among the merged pull requests, notable fixes included #76744, which aligns TypeScript and Rust stream event order, and #76736, ensuring the compact session header fits correctly during plugin slot updates. Additionally, #76729 allows local file previews when the HOME directory is under /usr, addressing a critical desktop functionality issue. Noteworthy new issues include #76753, which reports an ECONNRESET error on send with OpenChamber 2.12.1, as well as #76652, highlighting acp-proxy failures that persist even after retries. This mixture of enhancements and bug reports reflects ongoing attention to both stability and user experience within the ecosystem.

#### ✅ Merged PRs
- [#76744](https://github.com/anomalyco/opencode/pull/76744) fix(ai): align TS and Rust stream event order, raw usage, and error route
- [#76736](https://github.com/anomalyco/opencode/pull/76736) fix(desktop): keep compact session header fit across plugin slot updates
- [#76729](https://github.com/anomalyco/opencode/pull/76729) fix(desktop): allow local file previews when HOME is under /usr

#### 🐛 New Issues
- [#76753](https://github.com/anomalyco/opencode/issues/76753) read ECONNRESET on send, also without third-party plugin (OpenChamber 2.12.1 / bundled OpenCode) `pending close` `triaging` `type/bug` `area/network` 💬7
- [#76652](https://github.com/anomalyco/opencode/issues/76652) [Bug] acp-proxy failure upstream-reset UND_ERR_SOCKET after idle via OpenChamber 2.12.1, retry also fails `pending close` `triaging` `type/bug` `area/ide-acp` 💬7
- [#76649](https://github.com/anomalyco/opencode/issues/76649) desktop: Korean text in prompt input renders with uneven spacing `type/bug` `area/desktop` `version/v2` `platform/windows` 💬5
- [#76749](https://github.com/anomalyco/opencode/issues/76749) [FEATURE]: Per-session Code Mode tool catalog filtering, restricted tools binding, and permission enforcement `type/feature` `area/plugins` `version/v2` `platform/linux` 💬4
- [#76735](https://github.com/anomalyco/opencode/issues/76735) UND_ERR_SOCKET after idle since OpenChamber 2.12.1 update, retry fails, other clients fine `pending close` `triaging` `type/bug` `area/network` 💬3
- [#76750](https://github.com/anomalyco/opencode/issues/76750) [FEATURE]: Document and stabilize execute.before/execute.after hook payloads and effective tool-catalog introspection `type/feature` `area/plugins` `version/v2` `platform/linux` 💬2
- [#76738](https://github.com/anomalyco/opencode/issues/76738) read: empty WAV accepted before OpenAI audio_too_short failure `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#76722](https://github.com/anomalyco/opencode/issues/76722) desktop: “Install Hex” prompt appears when Hex Blood is already installed on macOS `type/bug` `area/desktop` `version/v2` `platform/macos` 💬2
- [#76745](https://github.com/anomalyco/opencode/issues/76745) desktop: extension popup windows open as tabs and can't be closed, which breaks Bitwarden passkey save `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬1
- [#76743](https://github.com/anomalyco/opencode/issues/76743) fix(ai): align TS and Rust stream event order, raw usage, and error route `status/repro-simulated` 💬1
- [#76741](https://github.com/anomalyco/opencode/issues/76741) New version change broke billion-context plugin: upstream-reset UND_ERR_SOCKET after idle `type/bug` `area/plugins` `version/v2` `platform/windows` 💬1
- [#76739](https://github.com/anomalyco/opencode/issues/76739) Desktop refuses remote/SSH file previews when the remote host's $HOME is under /usr/ `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬1
- [#76734](https://github.com/anomalyco/opencode/issues/76734) desktop: compact session header flashes to full width whenever a session.header plugin slot updates `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#76737](https://github.com/anomalyco/opencode/issues/76737) Go: decision and embedding models count 6x list price toward the allowance (docs say list price) `area/service` `inference/go` 💬1
- [#76732](https://github.com/anomalyco/opencode/issues/76732) core: file-access skips external_directory check when cwd is a filesystem root `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#76733](https://github.com/anomalyco/opencode/issues/76733) util: cross-spawn-spawner applies MSVCRT quote escaping to cmd.exe /c commands `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#76725](https://github.com/anomalyco/opencode/issues/76725) Desktop refuses local file previews when $HOME is under /usr/ `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#76754](https://github.com/anomalyco/opencode/issues/76754) Desktop: plugin sidebar sections move when you switch between Manual and Recent `type/bug` `area/desktop` `version/v2` `platform/macos`

#### 🔒 Closed Issues
- [#76753](https://github.com/anomalyco/opencode/issues/76753) read ECONNRESET on send, also without third-party plugin (OpenChamber 2.12.1 / bundled OpenCode)
- [#76652](https://github.com/anomalyco/opencode/issues/76652) [Bug] acp-proxy failure upstream-reset UND_ERR_SOCKET after idle via OpenChamber 2.12.1, retry also fails
- [#76649](https://github.com/anomalyco/opencode/issues/76649) desktop: Korean text in prompt input renders with uneven spacing
- [#76722](https://github.com/anomalyco/opencode/issues/76722) desktop: “Install Hex” prompt appears when Hex Blood is already installed on macOS
- [#76743](https://github.com/anomalyco/opencode/issues/76743) fix(ai): align TS and Rust stream event order, raw usage, and error route
- [#76741](https://github.com/anomalyco/opencode/issues/76741) New version change broke billion-context plugin: upstream-reset UND_ERR_SOCKET after idle
- [#76734](https://github.com/anomalyco/opencode/issues/76734) desktop: compact session header flashes to full width whenever a session.header plugin slot updates
- [#76737](https://github.com/anomalyco/opencode/issues/76737) Go: decision and embedding models count 6x list price toward the allowance (docs say list price)
- [#76732](https://github.com/anomalyco/opencode/issues/76732) core: file-access skips external_directory check when cwd is a filesystem root
- [#76733](https://github.com/anomalyco/opencode/issues/76733) util: cross-spawn-spawner applies MSVCRT quote escaping to cmd.exe /c commands
- [#76725](https://github.com/anomalyco/opencode/issues/76725) Desktop refuses local file previews when $HOME is under /usr/

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,620 · **Open issues:** 2,593 · **Last push:** <1h ago

On December 28, 2026, Qwen Code released version v0.32.0-nightly.20261227.86ebe1c4, which included updates for conflict recovery classification and timeout management in the managed-agent test components. Key merged features included enabling the disabling of ask_user_question per session and improvements to how plans run in fresh sub-sessions. Additionally, a fix was made to the web-shell to prevent the leakage of core type imports into emitted declarations. Among the new issues, a notable concern was raised regarding failures in the main CI related to the handling of process-scoped environment expressions and memory management, highlighting potential challenges in maintaining code stability.

#### 🚀 New Releases
- [v0.32.0-nightly.20261227.86ebe1c4](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0-nightly.20261227.86ebe1c4) Release v0.32.0-nightly.20261227.86ebe1c4

#### ✅ Merged PRs
- [#22819](https://github.com/QwenLM/qwen-code/pull/22819) chore(codeowners): Add protocol maintainers to the new child's conformance adapter
- [#22794](https://github.com/QwenLM/qwen-code/pull/22794) feat(managed-agent): allow disabling ask_user_question per session
- [#22386](https://github.com/QwenLM/qwen-code/pull/22386) feat(web-shell): Run approved plans in a fresh sub-session
- [#22717](https://github.com/QwenLM/qwen-code/pull/22717) feat(managed): Cache verified workspace pull request lists and revalidate stale results
- [#22558](https://github.com/QwenLM/qwen-code/pull/22558) feat(serve): let create_sub_session specify reasoning effort
- [#22801](https://github.com/QwenLM/qwen-code/pull/22801) test(managed-agent): gate FG8c held-Runtime backfill across Broker restart
- [#22808](https://github.com/QwenLM/qwen-code/pull/22808) fix(web-shell): avoid leaking core type import into emitted declarations

#### 🐛 New Issues
- [#22686](https://github.com/QwenLM/qwen-code/issues/22686) Main CI failed: Qwen Code CI — src/process-env-guard.test.ts > … > allows only documented process-scoped process.env expressions `status/needs-triage` `type/bug` 💬34
- [#22745](https://github.com/QwenLM/qwen-code/issues/22745) Main CI failed: Qwen Code CI — build-artifact.test.ts > … > keeps Usage & Time copy and lookups in the interactive entry only `status/needs-triage` `type/bug` 💬12
- [#22689](https://github.com/QwenLM/qwen-code/issues/22689) Main CI failed: Managed Agent gate — HostedWorkspaceToolTurnIT.operatorRecoveryReleasesOnlyTheOriginalQuiescentShellOnMySql `status/needs-triage` `type/bug` 💬7
- [#22785](https://github.com/QwenLM/qwen-code/issues/22785) Web Shell: wire "Ask for details" (onAskDetails) into async question cards (ask_user_question_async) `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬3
- [#22798](https://github.com/QwenLM/qwen-code/issues/22798) Auto Mode: Intermittent Stage 1 classifier failures with local OpenAI-compatible models — tested JSON schema compatibility fix `priority/P2` `status/needs-triage` `type/bug` `category/core` 💬3
- [#22718](https://github.com/QwenLM/qwen-code/issues/22718) bug(memory): buildLegacyRelevantAutoMemoryPrompt injects doc.description without length cap, causing 50k–100k+ token prompt bloat `priority/P2` `type/bug` `category/core` `scope/memory` 💬3
- [#22703](https://github.com/QwenLM/qwen-code/issues/22703) Status line command: include the current reasoning effort in the stdin JSON `priority/P3` `type/feature-request` `category/cli` `scope/interactive` 💬3
- [#22754](https://github.com/QwenLM/qwen-code/issues/22754) fix(mcp): Recover lost HTTP sessions when the SDK reports 404 in status `priority/P3` `type/bug` `category/tools` `scope/mcp` 💬3
- [#22747](https://github.com/QwenLM/qwen-code/issues/22747) deflake: packages/core/src/managed-runtime/local-shell-result-capture.test.ts › foreground Shell local result capture > stops a leftover child that ignores SIGTERM and completes the capture `priority/P2` `type/bug` `scope/testing` `status/ready-for-agent` 💬3
- [#22807](https://github.com/QwenLM/qwen-code/issues/22807) Release Failed for v0.33.0 on 2026-12-28 `type/bug` `status/ready-for-agent` `autofix/skip` `autofix/in-progress` 💬2
- [#22722](https://github.com/QwenLM/qwen-code/issues/22722) Managed Agent: Support dynamic Session and Turn environment variables for Shell tools `priority/P1` `type/feature-request` `scope/shell` `need-discussion` 💬2
- [#22784](https://github.com/QwenLM/qwen-code/issues/22784) Managed Agent: Allow disabling ask_user_question per Session `priority/P1` `type/feature-request` `scope/session-management` `area: managed` 💬2
- [#22788](https://github.com/QwenLM/qwen-code/issues/22788) Managed Agent: live and replayed Session events do not tell clients when a Turn is blocked on recovery `priority/P2` `type/bug` `managed-agent-server` 💬2
- [#22774](https://github.com/QwenLM/qwen-code/issues/22774) Managed Agent: Batch tool call detail queries by item ID during Session replay `priority/P1` `type/feature-request` `category/performance` `need-discussion` 💬2
- [#22761](https://github.com/QwenLM/qwen-code/issues/22761) Managed Agent: Support a dynamic model catalog and keep Session context in sync on model switches `priority/P1` `type/feature-request` `scope/model-switching` `area: managed` 💬2
- [#22767](https://github.com/QwenLM/qwen-code/issues/22767) docs(mcp): add Looptake to the hosted provider examples `priority/P3` `type/documentation` `scope/mcp` `need-discussion` 💬2
- [#22812](https://github.com/QwenLM/qwen-code/issues/22812) Main CI failed: Managed Agent gate — QwenHostedHarnessConnectorTest.automationOperationsRecheckWorkspaceAuthorityOnCachedAttachment (+7 more) `status/needs-triage` `type/bug` 💬1
- [#22765](https://github.com/QwenLM/qwen-code/issues/22765) Main CI failed: Managed Agent gate — HostedSideQueryProcessIT.javaSdkRunsAndCancelsInstanceQueriesWithoutAttachingSessions `status/needs-triage` `type/bug` 💬1
- [#22776](https://github.com/QwenLM/qwen-code/issues/22776) Main CI failed: Managed Agent gate — HostedWorkspaceToolTurnIT.cancellationRequiresPhysicalSettlementOnMySql `status/needs-triage` `type/bug` 💬1
- [#22779](https://github.com/QwenLM/qwen-code/issues/22779) Main CI failed: Managed Agent gate — InternalServerPemTlsTest.servesInternalSurfaceOverServerAuthPemTlsWithPkcs1RsaKey `status/needs-triage` `type/bug` 💬1
- [#22800](https://github.com/QwenLM/qwen-code/issues/22800) Main CI failed: Managed Agent gate — EventTransportMultiNodeGate.aLongBrokerOutageStartsDegradedAndReconnectsWithoutRestart `status/needs-triage` `type/bug` 💬1

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-27)
- [#21246](https://github.com/QwenLM/qwen-code/issues/21246) Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch (+1 more)
- [#21381](https://github.com/QwenLM/qwen-code/issues/21381) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-27)
- [#22686](https://github.com/QwenLM/qwen-code/issues/22686) Main CI failed: Qwen Code CI — src/process-env-guard.test.ts > … > allows only documented process-scoped process.env expressions
- [#22745](https://github.com/QwenLM/qwen-code/issues/22745) Main CI failed: Qwen Code CI — build-artifact.test.ts > … > keeps Usage & Time copy and lookups in the interactive entry only
- [#12185](https://github.com/QwenLM/qwen-code/issues/12185) web-shell: published package ships unresolvable `@/` type imports and inlines six declared runtime deps
- [#22689](https://github.com/QwenLM/qwen-code/issues/22689) Main CI failed: Managed Agent gate — HostedWorkspaceToolTurnIT.operatorRecoveryReleasesOnlyTheOriginalQuiescentShellOnMySql
- [#14240](https://github.com/QwenLM/qwen-code/issues/14240) ci(sdk-java): a migration in the retired db/migration directory passes both Flyway checks but is never applied
- [#14399](https://github.com/QwenLM/qwen-code/issues/14399) [#14334 follow-up] FG8d cancel-status-unavailable: fault the Broker→Worker status link, not only Harness→Broker
- [#22785](https://github.com/QwenLM/qwen-code/issues/22785) Web Shell: wire "Ask for details" (onAskDetails) into async question cards (ask_user_question_async)
- [#10839](https://github.com/QwenLM/qwen-code/issues/10839) Deferred review findings from PR #10758
- [#22718](https://github.com/QwenLM/qwen-code/issues/22718) bug(memory): buildLegacyRelevantAutoMemoryPrompt injects doc.description without length cap, causing 50k–100k+ token prompt bloat
- [#22703](https://github.com/QwenLM/qwen-code/issues/22703) Status line command: include the current reasoning effort in the stdin JSON
- [#22754](https://github.com/QwenLM/qwen-code/issues/22754) fix(mcp): Recover lost HTTP sessions when the SDK reports 404 in status
- [#22747](https://github.com/QwenLM/qwen-code/issues/22747) deflake: packages/core/src/managed-runtime/local-shell-result-capture.test.ts › foreground Shell local result capture > stops a leftover child that ignores SIGTERM and completes the capture
- [#22807](https://github.com/QwenLM/qwen-code/issues/22807) Release Failed for v0.33.0 on 2026-12-28
- [#22784](https://github.com/QwenLM/qwen-code/issues/22784) Managed Agent: Allow disabling ask_user_question per Session
- [#17315](https://github.com/QwenLM/qwen-code/issues/17315) feat(core): derive image token estimates from resolution instead of the flat constant
- [#22653](https://github.com/QwenLM/qwen-code/issues/22653) Managed Agent: Support Plan mode in Hosted Sessions with Hooks or MCP
- [#22652](https://github.com/QwenLM/qwen-code/issues/22652) Managed Agent: Allow manual context compression after idle suspension
- [#22647](https://github.com/QwenLM/qwen-code/issues/22647) Managed Agent: Hosted read_file rejects the path advertised for a truncated tool result
- [#22765](https://github.com/QwenLM/qwen-code/issues/22765) Main CI failed: Managed Agent gate — HostedSideQueryProcessIT.javaSdkRunsAndCancelsInstanceQueriesWithoutAttachingSessions
- [#22776](https://github.com/QwenLM/qwen-code/issues/22776) Main CI failed: Managed Agent gate — HostedWorkspaceToolTurnIT.cancellationRequiresPhysicalSettlementOnMySql
- [#22779](https://github.com/QwenLM/qwen-code/issues/22779) Main CI failed: Managed Agent gate — InternalServerPemTlsTest.servesInternalSurfaceOverServerAuthPemTlsWithPkcs1RsaKey
- [#22800](https://github.com/QwenLM/qwen-code/issues/22800) Main CI failed: Managed Agent gate — EventTransportMultiNodeGate.aLongBrokerOutageStartsDegradedAndReconnectsWithoutRestart

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#2045](https://github.com/anthropics/skills/pull/2045) webapp-testing: stop orphaning dev servers (kill the process group)

_Quiet today: Gemini CLI_

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 396,939 · **Open issues:** 10,327 · **Last push:** <1h ago

There were no new releases for OpenClaw in the past 24 hours. Significant progress was made with the merging of various pull requests, including a refactor to share native route setup in runtime choice tests and fixes that addressed issues such as stopping condition-based reports from repeating and ensuring account numbers from retries matched the saved list. The update also improved handling for messages in Slack, maintained chat functionality during history refreshes, and streamlined session setup checks in Response tests. Notably, a new issue was raised regarding the disappearance of the "Sign out of OpenClaw ID" option from the menu during UI reconnections, highlighting a user interface concern that may need urgent attention.

#### ✅ Merged PRs
- [#234313](https://github.com/openclaw/openclaw/pull/234313) refactor: share native route setup in runtime choice tests
- [#234096](https://github.com/openclaw/openclaw/pull/234096) fix: stop condition-based reports repeating after Run Now
- [#234152](https://github.com/openclaw/openclaw/pull/234152) fix: match retry account numbers to the saved account list
- [#234366](https://github.com/openclaw/openclaw/pull/234366) fix(plugins): release source captures after the last caller finishes
- [#234299](https://github.com/openclaw/openclaw/pull/234299) refactor: reuse Git setup in template prewarm tests
- [#234367](https://github.com/openclaw/openclaw/pull/234367) test(ios): expect the Max effort label
- [#234321](https://github.com/openclaw/openclaw/pull/234321) fix: tell agents when a PixVerse template ignores the audio setting
- [#234352](https://github.com/openclaw/openclaw/pull/234352) fix: keep the person you mentioned when you undo in a queued message
- [#234297](https://github.com/openclaw/openclaw/pull/234297) fix(update): let --dry-run preview a prepared release while the Gateway runs
- [#234332](https://github.com/openclaw/openclaw/pull/234332) fix: stop re-sending answered Slack DM requests that had a link preview
- [#233922](https://github.com/openclaw/openclaw/pull/233922) fix: keep chats and automations running after tool history is compacted
- [#234308](https://github.com/openclaw/openclaw/pull/234308) fix(ui): open a new chat with /new during history refresh
- [#234320](https://github.com/openclaw/openclaw/pull/234320) fix: keep stopped messages cancelled after a database worker exits
- [#234261](https://github.com/openclaw/openclaw/pull/234261) refactor(agents): share session setup and wire checks in cold Responses tests
- [#231959](https://github.com/openclaw/openclaw/pull/231959) fix(ui): pause Usage query suggestions after a completed term
- [#234335](https://github.com/openclaw/openclaw/pull/234335) improve: prepare long replies faster when paragraphs end in spaces
- [#234339](https://github.com/openclaw/openclaw/pull/234339) fix(tui): quit right away when the connection for the fd download stalls
- [#234333](https://github.com/openclaw/openclaw/pull/234333) perf(ios): stop the health request every 15 seconds
- [#231627](https://github.com/openclaw/openclaw/pull/231627) fix(secrets): make a non-interactive configure failure name a runnable path
- [#234336](https://github.com/openclaw/openclaw/pull/234336) fix(doctor): verify included config bytes during automatic repairs
- [#234280](https://github.com/openclaw/openclaw/pull/234280) refactor(gateway): simplify Talk catalog tests without sharing readiness state
- [#230964](https://github.com/openclaw/openclaw/pull/230964) fix: recover Feishu replies and streaming cards after an early token rejection
- [#234284](https://github.com/openclaw/openclaw/pull/234284) fix: keep chat search working when other chats open or are archived
- [#232984](https://github.com/openclaw/openclaw/pull/232984) fix(backup): reject empty scratch paths before SQLite verification
- [#234276](https://github.com/openclaw/openclaw/pull/234276) fix: avoid repeated database writes when paired devices reconnect
- [#234328](https://github.com/openclaw/openclaw/pull/234328) docs: say that Stop during a restart access wait keeps queued messages
- [#234302](https://github.com/openclaw/openclaw/pull/234302) perf(ios): stop reloading the chat list for outdated events
- [#232676](https://github.com/openclaw/openclaw/pull/232676) fix(cli): reject blank active keys before session cleanup
- [#233969](https://github.com/openclaw/openclaw/pull/233969) feat: open plugin panels and answer in chat from the iPhone Dashboard
- [#234319](https://github.com/openclaw/openclaw/pull/234319) test: make the unit-fast routing checks pass on main again
- [#234243](https://github.com/openclaw/openclaw/pull/234243) refactor: simplify Gateway setup for CLI usage tests
- [#234311](https://github.com/openclaw/openclaw/pull/234311) chore(gateway): wait for the invited guest’s child session update in the TLS test
- [#233931](https://github.com/openclaw/openclaw/pull/233931) perf(agents): write the chat summary in the background before the limit
- [#234091](https://github.com/openclaw/openclaw/pull/234091) fix(memory): index old and new chats when chat memory is turned on
- [#234116](https://github.com/openclaw/openclaw/pull/234116) fix: resume an active goal after the last queued message is removed
- [#234212](https://github.com/openclaw/openclaw/pull/234212) refactor(discord): simplify paging and Recents setup in model picker tests
- [#233126](https://github.com/openclaw/openclaw/pull/233126) fix(channels): link the recovery steps when a channel is not running
- [#234290](https://github.com/openclaw/openclaw/pull/234290) perf(ios): stop refetching chat metadata after every reply
- [#234163](https://github.com/openclaw/openclaw/pull/234163) fix(channels): reject blank --channel in channels logs before filtering
- [#234183](https://github.com/openclaw/openclaw/pull/234183) fix: keep usage reports working when a transcript lost its cold archive
- [#234296](https://github.com/openclaw/openclaw/pull/234296) improve: speed up splitting Discord replies that contain inline code
- [#234277](https://github.com/openclaw/openclaw/pull/234277) fix(workboard): avoid loading unrelated history when linking and dispatching cards
- [#234241](https://github.com/openclaw/openclaw/pull/234241) fix(diagnostics): keep chat names out of config errors in exports
- [#232060](https://github.com/openclaw/openclaw/pull/232060) fix(cli): keep config repair hints on the selected profile or container
- [#234190](https://github.com/openclaw/openclaw/pull/234190) refactor(agents): share the setup for compaction replay tests
- [#223564](https://github.com/openclaw/openclaw/pull/223564) fix(ui): keep loading earlier messages during a continuous upward scroll
- [#234278](https://github.com/openclaw/openclaw/pull/234278) improve: spend less CPU splitting multiline replies in the plugin SDK
- [#231572](https://github.com/openclaw/openclaw/pull/231572) improve: make the PR template optional and remove the description check
- [#229847](https://github.com/openclaw/openclaw/pull/229847) fix: stop Control UI blank flash when switching chats
- [#234259](https://github.com/openclaw/openclaw/pull/234259) fix(tui): quit right away while the fd search tool is still downloading
- [#234268](https://github.com/openclaw/openclaw/pull/234268) fix(ci): restore the Gateway force-kill dependency check
- [#234260](https://github.com/openclaw/openclaw/pull/234260) perf(markdown): skip whitespace searches after a usable newline
- [#234165](https://github.com/openclaw/openclaw/pull/234165) refactor(agents): make completion retry tests clearer about when writes stop
- [#234236](https://github.com/openclaw/openclaw/pull/234236) fix: stop the watch re-sending every 10 s to a phone that never answers
- [#234239](https://github.com/openclaw/openclaw/pull/234239) fix: keep node session hosting enabled when reinstalling with a relative config path
- [#231516](https://github.com/openclaw/openclaw/pull/231516) feat: let a trusted agent message chats the owner can write to
- [#234218](https://github.com/openclaw/openclaw/pull/234218) feat(ios): start a new chat without a connection
- [#234247](https://github.com/openclaw/openclaw/pull/234247) perf(markdown): start paragraph searches at the first newline
- [#234248](https://github.com/openclaw/openclaw/pull/234248) fix: keep a Wear OS notification reply when the phone is out of reach
- [#234149](https://github.com/openclaw/openclaw/pull/234149) refactor: cut unnecessary file writes in plugin reload tests
- [#234145](https://github.com/openclaw/openclaw/pull/234145) fix(agents): keep MCP tool names when a tool returns or a similar one was refused
- [#233962](https://github.com/openclaw/openclaw/pull/233962) fix: keep Windows line endings when editing agent files
- [#234228](https://github.com/openclaw/openclaw/pull/234228) fix: bring chat back within seconds after a silent drop
- [#234162](https://github.com/openclaw/openclaw/pull/234162) fix: let a working embedding-only provider pass the Models access check
- [#234081](https://github.com/openclaw/openclaw/pull/234081) feat: show devices waiting for approval on Remote access
- [#234188](https://github.com/openclaw/openclaw/pull/234188) perf(ios): stop refetching the progress card during a run
- [#233588](https://github.com/openclaw/openclaw/pull/233588) feat: trace individual MCP requests under agent tool calls
- [#234191](https://github.com/openclaw/openclaw/pull/234191) fix: keep people connected when someone’s remote access changes
- [#234210](https://github.com/openclaw/openclaw/pull/234210) fix: avoid loading every board when creating or deleting a Workboard card
- [#233623](https://github.com/openclaw/openclaw/pull/233623) fix: start new sessions while another Git process holds the repository config lock
- [#234167](https://github.com/openclaw/openclaw/pull/234167) fix(ui): restore smooth working indicators in the focused window
- [#233845](https://github.com/openclaw/openclaw/pull/233845) fix: let agents send .diff and .patch files from their workspace
- [#234230](https://github.com/openclaw/openclaw/pull/234230) perf(auto-reply): skip span checks outside the current Markdown chunk
- [#234205](https://github.com/openclaw/openclaw/pull/234205) fix(tui): open the default chat when the last-chat entry is damaged, and hold back the start message
- [#233578](https://github.com/openclaw/openclaw/pull/233578) feat: let an operator force-kill a stuck session
- [#234114](https://github.com/openclaw/openclaw/pull/234114) fix: keep npx node updates from restarting the Gateway
- [#232271](https://github.com/openclaw/openclaw/pull/232271) fix(codex): stop failing a turn whose final reply was sent from a script
- [#234237](https://github.com/openclaw/openclaw/pull/234237) perf(markdown): skip link parsing for plain checklists
- [#234124](https://github.com/openclaw/openclaw/pull/234124) refactor(logging): simplify stuck session warning tests
- [#234225](https://github.com/openclaw/openclaw/pull/234225) improve: prepare short replies faster when splitting by paragraph
- [#234181](https://github.com/openclaw/openclaw/pull/234181) fix: avoid reloading plugins for hidden chat drafts on reconnect
- [#234177](https://github.com/openclaw/openclaw/pull/234177) fix(talk): keep the last working ElevenLabs model when a switch is rejected on iPhone or Mac
- [#234221](https://github.com/openclaw/openclaw/pull/234221) improve: reduce CPU when splitting replies with home folder paths
- [#234141](https://github.com/openclaw/openclaw/pull/234141) fix(ios): group tool calls when a turn ends without a reply
- [#234214](https://github.com/openclaw/openclaw/pull/234214) improve: process replies with home folder paths and strikethrough faster
- [#234193](https://github.com/openclaw/openclaw/pull/234193) fix: keep the progress card live while a background command runs
- [#234200](https://github.com/openclaw/openclaw/pull/234200) fix(update): keep the requested channel when retrying a blocked update
- [#234204](https://github.com/openclaw/openclaw/pull/234204) improve: reduce CPU when loading Slack chat history with code examples
- [#234080](https://github.com/openclaw/openclaw/pull/234080) docs: say where alerts about the owner's recovery kit appear
- [#233495](https://github.com/openclaw/openclaw/pull/233495) fix(ios): read and write saved chats while the Gateway is unreachable
- [#234203](https://github.com/openclaw/openclaw/pull/234203) test(acpx): load the harness before the first timed test
- [#234195](https://github.com/openclaw/openclaw/pull/234195) fix: find older unspaced CJK messages whatever the word order
- [#234199](https://github.com/openclaw/openclaw/pull/234199) fix(doctor): warn about restricted QQBot groups for plugins 2.0.1 to 2.0.5 and QQBOT_APP_ID
- [#234110](https://github.com/openclaw/openclaw/pull/234110) refactor(gateway): share read tracking in compact session list tests
- [#234148](https://github.com/openclaw/openclaw/pull/234148) fix(ios): keep Files, Skills and Plugins loaded when going back
- [#234192](https://github.com/openclaw/openclaw/pull/234192) improve: split Markdown replies faster when they contain no links
- [#234180](https://github.com/openclaw/openclaw/pull/234180) improve: split long plain text replies faster
- [#232819](https://github.com/openclaw/openclaw/pull/232819) fix(backup): reject blank Git refs before restore or verification
- [#234072](https://github.com/openclaw/openclaw/pull/234072) fix(doctor): warn that QQBot toolPolicy restricted blocks no tools
- [#234121](https://github.com/openclaw/openclaw/pull/234121) perf(ios): stop refetching everything after Control Center
- [#234184](https://github.com/openclaw/openclaw/pull/234184) improve: find breaks faster when splitting long replies
- [#234179](https://github.com/openclaw/openclaw/pull/234179) chore: keep local model credential checks from missing health requests on Bun
- [#233866](https://github.com/openclaw/openclaw/pull/233866) fix: connect an installed node to a TLS Gateway when no TLS flag is given
- [#193985](https://github.com/openclaw/openclaw/pull/193985) fix(macos): Open 1Password on the approval card does nothing in the app
- [#234112](https://github.com/openclaw/openclaw/pull/234112) fix: keep completed tool results when a Claude CLI fork starts fresh
- [#233602](https://github.com/openclaw/openclaw/pull/233602) fix(exec): verify raw shell separators before authorization
- [#234175](https://github.com/openclaw/openclaw/pull/234175) fix: keep Windows updates going when the new version's folder is briefly locked
- [#232032](https://github.com/openclaw/openclaw/pull/232032) fix(doctor): say how to recover from a damaged Gateway service database
- [#234134](https://github.com/openclaw/openclaw/pull/234134) fix(diagnostics): hide chat and person names in exported channel settings
- [#233654](https://github.com/openclaw/openclaw/pull/233654) fix: pause stale warnings and closure while issues and PRs wait for maintainers
- [#233972](https://github.com/openclaw/openclaw/pull/233972) refactor: avoid redundant plugin setup in speech resource tests
- [#234176](https://github.com/openclaw/openclaw/pull/234176) chore(ui): stop the /new browser test timing out after a successful send
- [#234170](https://github.com/openclaw/openclaw/pull/234170) improve: reduce CPU when the Gateway checks session updates
- [#234113](https://github.com/openclaw/openclaw/pull/234113) fix(wear): keep offline replies as drafts when you open the chat from a notification
- [#234171](https://github.com/openclaw/openclaw/pull/234171) fix(ios): keep TestFlight on track while an App Store release closes a version
- [#234133](https://github.com/openclaw/openclaw/pull/234133) feat(ios): let people drag screenshots into the chat message box
- [#234123](https://github.com/openclaw/openclaw/pull/234123) docs(qqbot): recommend setting appId in the config
- [#232816](https://github.com/openclaw/openclaw/pull/232816) fix(acpx): keep scheduled jobs quiet when an ACP agent ends with NO_REPLY
- [#234132](https://github.com/openclaw/openclaw/pull/234132) perf(ios): stop checking health while the chat is connected
- [#234154](https://github.com/openclaw/openclaw/pull/234154) fix(ios): read TestFlight review states one version at a time
- [#234082](https://github.com/openclaw/openclaw/pull/234082) fix: keep Skill Workshop scripts executable after Undo
- [#234088](https://github.com/openclaw/openclaw/pull/234088) fix: find older chat messages when refining a CJK search
- [#234156](https://github.com/openclaw/openclaw/pull/234156) improve: allocate less memory when publishing session updates
- [#234062](https://github.com/openclaw/openclaw/pull/234062) fix: show saved chat messages while Details loads
- [#234040](https://github.com/openclaw/openclaw/pull/234040) fix: keep replies going when an account runs out of quota
- [#234087](https://github.com/openclaw/openclaw/pull/234087) refactor: share SQLite reader warmup across retirement tests
- [#217527](https://github.com/openclaw/openclaw/pull/217527) fix(doctor): keep repairing sessions when a saved chat reference is damaged
- [#233916](https://github.com/openclaw/openclaw/pull/233916) fix(gateway): stop repeating replayed chat in embedded Chat Completions follow-ups
- [#233583](https://github.com/openclaw/openclaw/pull/233583) fix: keep Codex chats' prompt cache when a helper returns its result
- [#224374](https://github.com/openclaw/openclaw/pull/224374) feat: show unread sessions on the macOS Dock icon
- [#234146](https://github.com/openclaw/openclaw/pull/234146) improve: spend less CPU notifying listeners about session updates
- [#234111](https://github.com/openclaw/openclaw/pull/234111) fix(sessions): use the same room settings for follow-up turns

#### 🐛 New Issues
- [#234375](https://github.com/openclaw/openclaw/issues/234375) [Bug]: Sign out of OpenClaw ID disappears from the menu while the Control UI is reconnecting `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#234270](https://github.com/openclaw/openclaw/issues/234270) [Bug]: 2026.12.21 retires nightly short-term promotion with no replacement — and the recommended successor has no embeddings `P2` `impact:session-state` 💬4
- [#233990](https://github.com/openclaw/openclaw/issues/233990) [Feature]: Deduplicate MCP server instructions within each tool_search response `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬3
- [#234034](https://github.com/openclaw/openclaw/issues/234034) [Bug]: Claude CLI aborts the turn when one multi-image view_image result exceeds the JSONL line limit `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#234052](https://github.com/openclaw/openclaw/issues/234052) [Bug]: Discord DM replies are also saved in a second session, as if the DM were a server channel `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#233995](https://github.com/openclaw/openclaw/issues/233995) [Bug]: Search hides matching chats when one thread has many hits `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#234365](https://github.com/openclaw/openclaw/issues/234365) [Bug]: A killed backup leaves a temporary folder that Doctor and later backups refuse to remove `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#234330](https://github.com/openclaw/openclaw/issues/234330) Cron job-name resolvers throw permanently after invalidation or for job ids created after preparation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#234030](https://github.com/openclaw/openclaw/issues/234030) [Bug]: Provider availability check (models.probe) always sends a chat completion, so embedding-only providers can never pass `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#234207](https://github.com/openclaw/openclaw/issues/234207) [Feature]: Make Knowledge page connections work in Obsidian's graph view `P3` 💬2
- [#234150](https://github.com/openclaw/openclaw/issues/234150) [Bug]: 2026.12.21 update repair / doctor hangs in config flow when disabled plugins have pending install records `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#234108](https://github.com/openclaw/openclaw/issues/234108) Automations ignore the account chosen in their model when the session has another account selected `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#234048](https://github.com/openclaw/openclaw/issues/234048) [Android] No signed standalone APK since v2026.8.2 — request a current Android-only APK release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#234016](https://github.com/openclaw/openclaw/issues/234016) [Bug]: Google Chat: threaded replies bypass durable final delivery (adapter does not declare replyTo capability) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233827](https://github.com/openclaw/openclaw/issues/233827) Startup hides an invalid plugin setting behind a repairable agent-ownership error `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233907](https://github.com/openclaw/openclaw/issues/233907) iOS can interpret cached chat history differently after reopening `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#234401](https://github.com/openclaw/openclaw/issues/234401) CLI: sessions import accepts invalid destination --agent IDs on dry-run and before dispatch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234404](https://github.com/openclaw/openclaw/issues/234404) [Bug]: Android model picker eagerly indexes the full model catalog on the main thread before opening `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234398](https://github.com/openclaw/openclaw/issues/234398) sessions.usage.refresh rereads idle SQLite transcripts on a timer after write-through updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234397](https://github.com/openclaw/openclaw/issues/234397) [Bug]: Claude CLI fork loses a stopped turn's screenshot after a scheduled script notice `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#234389](https://github.com/openclaw/openclaw/issues/234389) [Bug]: Linked-plugin incomplete-install hint omits the active --profile / --container (copied doctor --fix repairs another context) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234392](https://github.com/openclaw/openclaw/issues/234392) [Bug]: Android chat jitters scrolled-up text 19-29 px on every streaming chunk before snapping back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#234314](https://github.com/openclaw/openclaw/issues/234314) Control UI: long chats pause while loading older messages and lag while the agent is working `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#234388](https://github.com/openclaw/openclaw/issues/234388) Failed Run now on a future one-shot reminder uses up its scheduled retries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234390](https://github.com/openclaw/openclaw/issues/234390) [Bug]: Doctor backup scratch repair hint omits the active --profile / --container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234386](https://github.com/openclaw/openclaw/issues/234386) [Bug]: Control UI Devices page repeats 5 requests on revisit when no nodes are paired `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234379](https://github.com/openclaw/openclaw/issues/234379) [Bug]: OTel labels Chat Completions model calls text_completion and Vertex calls chat `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#234381](https://github.com/openclaw/openclaw/issues/234381) fix(pr): handle a stale canonical bootstrap inventory `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#234128](https://github.com/openclaw/openclaw/issues/234128) [Bug]: voice-call: any partial transcript cuts off or silently drops the reply (Twilio streaming + ElevenLabs STT) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234351](https://github.com/openclaw/openclaw/issues/234351) Undo in a queued message's edit field drops the person you mentioned `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234376](https://github.com/openclaw/openclaw/issues/234376) [Bug]: `openclaw infer image describe` and `model run --local` fail in agent exec when the secret egress proxy is on `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234372](https://github.com/openclaw/openclaw/issues/234372) Linux Quick Chat sends a draft to the same agent on a new Primary Gateway without asking `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#234189](https://github.com/openclaw/openclaw/issues/234189) [Bug]: On Linux without systemd, `openclaw update --dry-run` fails while a foreground Gateway is running, although the real update succeeds `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234368](https://github.com/openclaw/openclaw/issues/234368) CLI: blank --agent in openclaw tools usage commands silently targets main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233819](https://github.com/openclaw/openclaw/issues/233819) [Bug]: Overflow-recovery retry reuses pre-compaction history for non-replay-safe attempts; successful compaction is followed by terminal "Auto-compaction failed" (2026.12.21) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#234307](https://github.com/openclaw/openclaw/issues/234307) [Bug]: Control UI can drop /new with text while chat history refreshes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234265](https://github.com/openclaw/openclaw/issues/234265) [Bug]: Saving an edited queued message does nothing when the connection drops during history loading `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#234364](https://github.com/openclaw/openclaw/issues/234364) [Feature]: Keep one personal profile across devices and sign-ins on the same Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234358](https://github.com/openclaw/openclaw/issues/234358) Shared WebChat quotes the last speaker on unrelated background updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234355](https://github.com/openclaw/openclaw/issues/234355) Channel messages waiting behind a busy turn can disappear from pending inputs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234348](https://github.com/openclaw/openclaw/issues/234348) ACP disconnects can end a turn before an eligible backup is tried `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#234346](https://github.com/openclaw/openclaw/issues/234346) [Bug]: Remove the hard-coded 16,000-token ceiling on the compaction summary reply: it counts reasoning tokens and cuts checkpoints on thinking models (2026.12.21) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#234344](https://github.com/openclaw/openclaw/issues/234344) [Bug]: Opening a tab from the agent switches away from your active Chromium tab `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234347](https://github.com/openclaw/openclaw/issues/234347) [Bug]: Context after compaction is below `keepRecentTokens`: the cut is measured on stored messages, the result on the pruned view `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234185](https://github.com/openclaw/openclaw/issues/234185) [Bug]: `openclaw update` recommends `sudo openclaw update` for a root-owned npm install, which exits 0 but leaves the user on the old version `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234271](https://github.com/openclaw/openclaw/issues/234271) [Bug]: Reconnecting a paired device repeatedly writes its token history and the shared pairing revision `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234337](https://github.com/openclaw/openclaw/issues/234337) Allow non-legacy context engines to persist compaction boundaries via withCompactionPersistenceAsync `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234338](https://github.com/openclaw/openclaw/issues/234338) Update failure: outcome (2026.12.10) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#234318](https://github.com/openclaw/openclaw/issues/234318) Unit-fast routing checks fail on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234317](https://github.com/openclaw/openclaw/issues/234317) [Feature]: Switch saved accounts in chat and see the selected account’s quota `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#234322](https://github.com/openclaw/openclaw/issues/234322) Opening a saved chat waits for the Gateway before showing it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234066](https://github.com/openclaw/openclaw/issues/234066) Memory: Turning on chat memory with an existing notes index leaves old and new chats unindexed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#234309](https://github.com/openclaw/openclaw/issues/234309) [Bug]: Setup prints "replied" for native harness verification (Muse/Meta) that only checks the model catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234255](https://github.com/openclaw/openclaw/issues/234255) Update failure: gateway-recovery-verification (2026.10.10) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#234294](https://github.com/openclaw/openclaw/issues/234294) Control UI release build exceeds the fixed CSS gzip budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬1
- [#234286](https://github.com/openclaw/openclaw/issues/234286) Stop can leave a chat blocked by manual compaction `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234288](https://github.com/openclaw/openclaw/issues/234288) [Bug]: Mac app shares an exact location although Precise location is off `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#234274](https://github.com/openclaw/openclaw/issues/234274) Silent turns can leave model fallback dividers or clear recovery too early `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234267](https://github.com/openclaw/openclaw/issues/234267) [Bug]: Knip fails on Gateway session force-kill exports `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#234262](https://github.com/openclaw/openclaw/issues/234262) [Bug]: A subagent waiting on a background command with sessions_yield is marked failed when it used a media-returning tool earlier in its run `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234266](https://github.com/openclaw/openclaw/issues/234266) [Bug]: Requested WebChat progress cannot be sent as a real message with the coding profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234242](https://github.com/openclaw/openclaw/issues/234242) [Bug]: Overlapping agent turns can leave a plugin update pending after the original work finishes `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#234257](https://github.com/openclaw/openclaw/issues/234257) QA Lab core runtime-pair suite runs out of memory before reporting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234216](https://github.com/openclaw/openclaw/issues/234216) [Feature]: Start a new chat in the iOS app without a Gateway connection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234252](https://github.com/openclaw/openclaw/issues/234252) [Bug]: New session welcome name and avatar misaligned on mobile when agent has a description `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234249](https://github.com/openclaw/openclaw/issues/234249) [Feature]: Add a Vercel Container Runtime deployment template `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#234231](https://github.com/openclaw/openclaw/issues/234231) iOS: chat behavior checks time out after the reply finishes `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#234206](https://github.com/openclaw/openclaw/issues/234206) [Bug]: Creating or deleting one Workboard card loads every board’s card history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234244](https://github.com/openclaw/openclaw/issues/234244) [Feature]: Say in sessions.processes.list whether a process's exit wakes the session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234130](https://github.com/openclaw/openclaw/issues/234130) Working indicators lose their motion in the focused Control UI and macOS Dashboard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234232](https://github.com/openclaw/openclaw/issues/234232) Cannot remove a managed worktree after its source repository is deleted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234224](https://github.com/openclaw/openclaw/issues/234224) [Bug]: prepared-generation-lease refs retained after cron runs complete, so plugin reload drain never settles and persisted config stays unapplied (2026.12.21) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#234219](https://github.com/openclaw/openclaw/issues/234219) CLI: explicit --json ignored when option values look like flags `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234151](https://github.com/openclaw/openclaw/issues/234151) [Bug]: 2026.12.21 usage-cost-cache refresh fails with SessionTranscriptColdError for legacy stripped transcript events `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234157](https://github.com/openclaw/openclaw/issues/234157) [Bug]: Refused `openclaw update --channel stable` on extended-stable says to rerun `openclaw update` without the channel, which then reports `already-current` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234208](https://github.com/openclaw/openclaw/issues/234208) [Bug]: `/update` in chat installs an older release without confirmation when the npm registry offers one, while `openclaw update` refuses `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234201](https://github.com/openclaw/openclaw/issues/234201) Expose the compaction trigger ratio (currently hardcoded to 85% of the context window) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234197](https://github.com/openclaw/openclaw/issues/234197) [Bug]: path find --json drops the error code when a recursive search exceeds the depth limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234186](https://github.com/openclaw/openclaw/issues/234186) [Bug]: media generation, TTS, and video omit configured models.providers.<id>.headers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#234182](https://github.com/openclaw/openclaw/issues/234182) [Bug]: With feature statistics on, the Gateway reports 16 enabled plugins while `openclaw telemetry show` and `openclaw plugins list` report 51, and the telemetry page on main dropped the note that the preview can differ `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234178](https://github.com/openclaw/openclaw/issues/234178) [Docs Bug]: The telemetry page says `update.checkOnStart: false` stops "everything the Gateway sends" and the FAQ lists what OpenClaw sends, but neither mentions the hosted model catalog download, which that setting does not stop `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234135](https://github.com/openclaw/openclaw/issues/234135) [Bug]: Windows update fails after candidate checks with EPERM renaming the whole staged release in publishStaging `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234169](https://github.com/openclaw/openclaw/issues/234169) [Bug]: Telegram DM provenance is recorded in the transcript but not passed to the run (inputProvenance absent in before_prompt_build and tool context on the embedded runtime) `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#234155](https://github.com/openclaw/openclaw/issues/234155) [Docs Bug]: The memory FAQ's two commands stop a new user: `openclaw memory status --deep` is refused while the Gateway runs, and `memory.search.provider: "local"` alone leaves search keyword-only `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234160](https://github.com/openclaw/openclaw/issues/234160) [Bug]: On macOS, a `.DS_Store` file appearing in the new version during `openclaw update` from extended-stable fails the update with `unexpected-error` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234057](https://github.com/openclaw/openclaw/issues/234057) Update failure: requested (2026.11.6) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#234104](https://github.com/openclaw/openclaw/issues/234104) Update failure: gateway-recovery-verification (2026.12.11) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#234143](https://github.com/openclaw/openclaw/issues/234143) [Bug]: openclaw update --json wizard exits without JSON output when stdin is not a TTY `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234158](https://github.com/openclaw/openclaw/issues/234158) [Bug]: Claude CLI fallbacks with a named account retry the account that just hit its limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#234129](https://github.com/openclaw/openclaw/issues/234129) Chat: use the sidebar icon for Panels in every layout `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234126](https://github.com/openclaw/openclaw/issues/234126) [Bug]: Usage chart uses the full range's message count for a selected day's Avg tokens / msg `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234125](https://github.com/openclaw/openclaw/issues/234125) [Bug]: OTel failed tool spans are missing the standard error.type attribute `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#234120](https://github.com/openclaw/openclaw/issues/234120) [fw10] With gpt-6-astra, the first chat asks for a name instead of showing the welcome from #222679 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234118](https://github.com/openclaw/openclaw/issues/234118) [Bug]: claude-cli: stopping a turn right after a session reset (`prompt-tools`) discards the new native session, next turn starts over `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233921](https://github.com/openclaw/openclaw/issues/233921) [Bug]: Apple Watch Talk to Claw is rejected while the iPhone is locked (isProtectedDataAvailable guard blocks background reconnect) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#234098](https://github.com/openclaw/openclaw/issues/234098) Telegram: let delegated senders revoke inline command buttons on their own messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#234018](https://github.com/openclaw/openclaw/issues/234018) [Bug]: install.sh dead-loops first-time installers with leftover nvm traces: prints nvm install/use commands that cannot run `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `P0` 💬1
- [#234068](https://github.com/openclaw/openclaw/issues/234068) [Bug]: usage.cost cancels its own cache refresh when it replies, so one-shot clients can stay on "refreshing" with short totals `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#234060](https://github.com/openclaw/openclaw/issues/234060) [Bug]: models set remedy hints omit the active --profile, so following them edits the default profile's config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234059](https://github.com/openclaw/openclaw/issues/234059) deep_research (portable): transient search failures end retrieval before a retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#234054](https://github.com/openclaw/openclaw/issues/234054) [Bug]: Context overflow errors in the wording of LiteLLM and Tencent TokenHub fail the turn instead of compacting `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#234051](https://github.com/openclaw/openclaw/issues/234051) [Bug]: New Session forgets the remembered model while the model list is incomplete `P2` `clawsweeper:source-repro` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#234044](https://github.com/openclaw/openclaw/issues/234044) agents: compaction failover drops CheckpointSummaryError provider failures `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234036](https://github.com/openclaw/openclaw/issues/234036) [Feature]: GreenPT provider setup with explicit EU and US routing `P3` `impact:ux-friction` 💬1
- [#234002](https://github.com/openclaw/openclaw/issues/234002) [Bug]: models list with a blank --agent silently lists the default agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234024](https://github.com/openclaw/openclaw/issues/234024) [Bug]: sessions.list rewrites an unknown agent id to another configured agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234021](https://github.com/openclaw/openclaw/issues/234021) [Bug]: gateway usage-cost with a blank --agent silently reports the default agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234015](https://github.com/openclaw/openclaw/issues/234015) [Feature]: Let operators set a hard maximum for MCP OAuth scopes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#234013](https://github.com/openclaw/openclaw/issues/234013) Gateway session-event publish repeatedly walks inactive subagent trees `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234017](https://github.com/openclaw/openclaw/issues/234017) [Bug]: Google Chat: textChunkLimit is applied in bytes, so non-ASCII chunks are split twice `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233804](https://github.com/openclaw/openclaw/issues/233804) [Bug]: iPhone chat can show Stop instead of Send while typing a follow-up `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#234006](https://github.com/openclaw/openclaw/issues/234006) [Feature]: Run one automation once and deliver to explicit recipient rows with per-target results `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233980](https://github.com/openclaw/openclaw/issues/233980) Personal MCP tools can become unavailable for the second person in a shared chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#234003](https://github.com/openclaw/openclaw/issues/234003) [Bug]: Codex harness: every subagent requester-settle run cold-starts a fresh native thread with the full parent history (no prompt cache) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233960](https://github.com/openclaw/openclaw/issues/233960) [Bug]: models auth list with a blank --provider silently lists every provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233992](https://github.com/openclaw/openclaw/issues/233992) Native live Decision check fails on registered red PNG Boolean predicate `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#233923](https://github.com/openclaw/openclaw/issues/233923) [Bug]: models list with a blank --provider silently lists every provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233899](https://github.com/openclaw/openclaw/issues/233899) [Bug]: channels capabilities with a blank --channel silently reports every channel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233973](https://github.com/openclaw/openclaw/issues/233973) [Bug]: ACP harness splits streamed NO_REPLY into visible text across usage_update or thought events `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233903](https://github.com/openclaw/openclaw/issues/233903) [Bug]: Pasting a copied invited @mention drops the invitation level from the original chip `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#233955](https://github.com/openclaw/openclaw/issues/233955) [Bug]: Android app removes a finished reply and shows it again only after chat.history loads `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233953](https://github.com/openclaw/openclaw/issues/233953) [Feature]: macOS Talk: read live captions with the speaker muted `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233951](https://github.com/openclaw/openclaw/issues/233951) [Bug]: Chat search returns hidden assistant messages that fail to open `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233854](https://github.com/openclaw/openclaw/issues/233854) [Bug]: Stop on iPhone also cancels messages waiting behind the reply `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233934](https://github.com/openclaw/openclaw/issues/233934) [Bug]: Workboard agent scope picker, filter menu, and chip show identical labels for same-name agents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233864](https://github.com/openclaw/openclaw/issues/233864) [Bug]: backup verify/restore silently ignore blank --namespace and restore proceeds `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233871](https://github.com/openclaw/openclaw/issues/233871) [Bug]: install-cli.sh exits on an unreadable npm version with only the support link and never prints why it failed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233858](https://github.com/openclaw/openclaw/issues/233858) Typing in chat lags while a long reply is streaming `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233891](https://github.com/openclaw/openclaw/issues/233891) Control UI Memory page search fails with native memory provider (memory-lancedb): retry memory.search with version: 2 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233888](https://github.com/openclaw/openclaw/issues/233888) [Feature]: Reuse plugin discovery when comparing tool catalogs across agents `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233870](https://github.com/openclaw/openclaw/issues/233870) Control UI test for earlier messages fails intermittently in CI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233883](https://github.com/openclaw/openclaw/issues/233883) [Bug]: browser doctor fails a healthy existing-session Chrome, and --deep skips the live check `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233875](https://github.com/openclaw/openclaw/issues/233875) [Bug]: TUI routes punctuation and markdown-image bangs to the local shell prompt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233824](https://github.com/openclaw/openclaw/issues/233824) Control UI: "Steering…" label sits higher than the rest of the message footer `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#233861](https://github.com/openclaw/openclaw/issues/233861) [Bug]: models auth paste-token/paste-api-key silently ignore blank --profile-id `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233848](https://github.com/openclaw/openclaw/issues/233848) [Feature]: Align the mobile app context meter with the web last-run prompt budget (or annotate reserve/budget) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233849](https://github.com/openclaw/openclaw/issues/233849) [Bug]: Stop misses active subagent settle-wake batch when a different task reuses a child session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233822](https://github.com/openclaw/openclaw/issues/233822) iPhone chat fills up with "Task update saved." lines `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233813](https://github.com/openclaw/openclaw/issues/233813) Notifications: the dot for new items sits away from its icon `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233810](https://github.com/openclaw/openclaw/issues/233810) [Bug]: Chat reopens at the top after visiting another page in the Mac app `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233820](https://github.com/openclaw/openclaw/issues/233820) [Bug]: database migration-capture restore deletes pre-existing staging dir and hides root error on cleanup failure `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233809](https://github.com/openclaw/openclaw/issues/233809) [Feature]: Mark expected refusals in Gateway error responses so failure logs can use the right level `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#234301](https://github.com/openclaw/openclaw/issues/234301) [Feature]: Preserve worker-only MCP access when a sandboxed coordinator delegates locally

#### 🔒 Closed Issues
- [#196505](https://github.com/openclaw/openclaw/issues/196505) memory index aborts with "worker task capacity reached" instead of retrying: a ~864 MiB corpus never completes, while the same build indexes ~205 MiB in 1.6 min
- [#198388](https://github.com/openclaw/openclaw/issues/198388) [Bug]: WebChat progress message.send inherits composite Telegram DM-topic threadId and fails
- [#195256](https://github.com/openclaw/openclaw/issues/195256) [Bug]: Usage footer sent as a standalone message when the final reply is deduped against a message-tool send
- [#200095](https://github.com/openclaw/openclaw/issues/200095) [Bug]: Android New chat / sidebar + records a parent link, so the Control UI nests ordinary chats and rejects pinning
- [#198826](https://github.com/openclaw/openclaw/issues/198826) automations tool: every action rejected by its own outputSchema (list and add)
- [#200060](https://github.com/openclaw/openclaw/issues/200060) [Bug]: An enabled stream automation counts as a permanently active cron run and blocks cooperative gateway suspend (2026.11.3)
- [#199613](https://github.com/openclaw/openclaw/issues/199613) [Bug]: Child cleanup reports EINVAL after shell execution on Linux 4.4 (waitid __WALL unsupported)
- [#199537](https://github.com/openclaw/openclaw/issues/199537) [Bug]: Malformed tool call is not continued when the previous tool ran and returned an error (executionStarted: true)
- [#213148](https://github.com/openclaw/openclaw/issues/213148) [Bug]: Tool surface pin refuses tools after a stale/partial checkpoint — "X is not available in this turn"
- [#195898](https://github.com/openclaw/openclaw/issues/195898) [Bug]: Cron previous-run lookup throws for leap-day schedules (e.g. `0 0 29 2 *`), breaking catch-up and missed-run detection
- [#200072](https://github.com/openclaw/openclaw/issues/200072) sessions_send followup reports initial policy denial as revoked and discards endpoint/reason
- [#197963](https://github.com/openclaw/openclaw/issues/197963) [Bug]: Claude/Codex paired-Mac catalogs intermittently disappear with NODE_INVOKE_FAILED (2026.11.3)
- [#197418](https://github.com/openclaw/openclaw/issues/197418) Feature: Agent ability to reveal/open files in macOS Finder from background service
- [#196884](https://github.com/openclaw/openclaw/issues/196884) [Feature]: Workboard Sessions board: show only pinned (or explicitly listed) sessions
- [#196105](https://github.com/openclaw/openclaw/issues/196105) [Bug]: Post-turn memory maintenance inherits the completed foreground work scope
- [#194649](https://github.com/openclaw/openclaw/issues/194649) [Bug] Control UI: session Details rail re-opens on every page load and window refocus (2026.11.1)
- [#205213](https://github.com/openclaw/openclaw/issues/205213) [Bug]: Barnacle keeps `triage: blank-template` on a PR after its body is filled in
- [#198515](https://github.com/openclaw/openclaw/issues/198515) [Bug]: Control UI Last updated sort leaves agent-main/Home-style sidebar roster in fixed order
- [#198425](https://github.com/openclaw/openclaw/issues/198425) [Feature]: Give task-scoped recurring automations an explicit lifecycle and prevent silent repurposing
- [#197211](https://github.com/openclaw/openclaw/issues/197211) Feature: skill lifecycle — semantic discovery, dedup-on-create, usage ratings, scheduled curation audit
- [#197089](https://github.com/openclaw/openclaw/issues/197089) [Feature]: Wake policy for subagent batches (quorum, settle window, deadline) instead of per-completion or all-settled
- [#197079](https://github.com/openclaw/openclaw/issues/197079) [Feature]: Configure the SQLite header-probe deadline for managed updates
- [#196649](https://github.com/openclaw/openclaw/issues/196649) [Bug]: Adding the same ClawHub Template again fails on Windows
- [#196202](https://github.com/openclaw/openclaw/issues/196202) [Bug]: iOS calendar reads intermittently fail after silent-push wake with lifecycle rejection or disconnect
- [#196174](https://github.com/openclaw/openclaw/issues/196174) [Bug]: CLI config writes on PostgreSQL state fail the first hot reload with "PostgreSQL connections must run in a worker"; the watcher re-run then applies the same write
- [#195553](https://github.com/openclaw/openclaw/issues/195553) Signal: support sending native polls
- [#195436](https://github.com/openclaw/openclaw/issues/195436) [Bug]: Native completion retirement emits 11 undelivered notices after successful parent final (2026.11.1)
- [#218480](https://github.com/openclaw/openclaw/issues/218480) [Bug]: Linux process census throws 'OpenClaw process census is incomplete' when zombie/defunct processes exist
- [#140582](https://github.com/openclaw/openclaw/issues/140582) [Bug]: Telegram reply to a General-topic inbound lands in the session's previous topic (resolveSessionDeliveryTarget inherits out-of-band threadId)
- [#97287](https://github.com/openclaw/openclaw/issues/97287) [Bug]: Feishu plugin: token invalid error (99991663) does not trigger automatic retry — requires manual gateway restart
- [#234270](https://github.com/openclaw/openclaw/issues/234270) [Bug]: 2026.12.21 retires nightly short-term promotion with no replacement — and the recommended successor has no embeddings
- [#200149](https://github.com/openclaw/openclaw/issues/200149) [Feature]: Gate background exec completion wakes — escalate failures to the originating session, skip silent successes
- [#200023](https://github.com/openclaw/openclaw/issues/200023) [Feature]: macOS: managed service pins TMPDIR to <stateDir>/tmp; exec children inherit it and nothing ages there
- [#200001](https://github.com/openclaw/openclaw/issues/200001) [Bug]: doctor --lint forces retirement of runtime-inactive memory-lancedb after 5000 ms (2026.11.2)
- [#199885](https://github.com/openclaw/openclaw/issues/199885) Docs: make inbound Twilio setup explicit in Voice Call quick start
- [#199876](https://github.com/openclaw/openclaw/issues/199876) [Bug]: MS Teams and Zalo (zalouser) still split fenced code blocks mid-fence — fix prepared, needs tenant-backed delivery proof
- [#232789](https://github.com/openclaw/openclaw/issues/232789) [Bug]: ACP cron runs announce progress narration when the agent ends with NO_REPLY
- [#230044](https://github.com/openclaw/openclaw/issues/230044) [2026.12.12] openai-completions: null-content error placeholder in history causes permanent 400 loop (DeepSeek via Bailian Token Plan)
- [#227389](https://github.com/openclaw/openclaw/issues/227389) [Bug]: Worker rejects more than 256 tools before Tool Search compacts the model surface
- [#226863](https://github.com/openclaw/openclaw/issues/226863) [Bug]: sessions_send(mode="steer") falls back to queued for a running Crabbox worker-turn session
- [#200131](https://github.com/openclaw/openclaw/issues/200131) [Bug]: Geolocation cache expiry is postponed when reopening a cached database
- [#200130](https://github.com/openclaw/openclaw/issues/200130) compaction: size trigger budget to the smallest model window and fall back to a larger summarizer instead of hard-trimming
- [#200121](https://github.com/openclaw/openclaw/issues/200121) Update failure: package-update (2026.11.1)
- [#200047](https://github.com/openclaw/openclaw/issues/200047) [Feature]: bound cron run history by bytes and store each run's summary once
- [#199996](https://github.com/openclaw/openclaw/issues/199996) [Feature]: Workboard: list layout and toolbar filters for Sessions boards, matching cards boards
- [#199989](https://github.com/openclaw/openclaw/issues/199989) Update failure: reconcile:abandoned (2026.10.8)
- [#199983](https://github.com/openclaw/openclaw/issues/199983) [Bug]: configure accepts impossible workspace paths and fails after leaving the prompt
- [#199980](https://github.com/openclaw/openclaw/issues/199980) [Bug]: Doctor node recovery commands omit the diagnosed profile
- [#199975](https://github.com/openclaw/openclaw/issues/199975) [Bug]: Podman setup ignores --help and mistyped options before provisioning
- [#199972](https://github.com/openclaw/openclaw/issues/199972) [Bug]: custom-bind recovery hint drops the option needed to prompt for an address
- [#199967](https://github.com/openclaw/openclaw/issues/199967) [Bug]: install-cli continues provisioning after unsupported platform detection fails
- [#199965](https://github.com/openclaw/openclaw/issues/199965) [Bug]: install-cli accepts Node release labels that produce invalid download URLs
- [#199952](https://github.com/openclaw/openclaw/issues/199952) [Bug]: install-cli accepts an empty --prefix and attempts to write under /tools
- [#199933](https://github.com/openclaw/openclaw/issues/199933) Update failure: gateway-recovery-verification (2026.11.2)
- [#199905](https://github.com/openclaw/openclaw/issues/199905) Terminal composer: Chinese IME punctuation is not echoed in the TUI input box
- [#199904](https://github.com/openclaw/openclaw/issues/199904) [Bug]: chat.send attachments reject data URLs with media type parameters (e.g. ;charset=utf-8)
- [#199870](https://github.com/openclaw/openclaw/issues/199870) [Bug]: 2026.10.3 candidate snapshot queue failure blocks upgrade with large histories
- [#199791](https://github.com/openclaw/openclaw/issues/199791) [Feature]: Define a supported lifecycle contract for accepted work spanning root Agent runs
- [#199782](https://github.com/openclaw/openclaw/issues/199782) skills_read cuts the middle out of a large skill companion file, with no way to read the rest
- [#199772](https://github.com/openclaw/openclaw/issues/199772) kimi-coding: K3.1 Pro rows on main are missing from the 2026.11.x releases
- [#197406](https://github.com/openclaw/openclaw/issues/197406) [Bug]: iOS Talk: changing talk.realtime.mode to realtime mid-session leaves the native silence monitor running — realtime utterances are also sent as chat turns (two voices)
- [#196350](https://github.com/openclaw/openclaw/issues/196350) [Bug]: openclaw doctor early-returns with "controlled by another owner" on installationDrift when a systemd ExecStart drop-in is present, masking the drop-in diagnostic
- [#234034](https://github.com/openclaw/openclaw/issues/234034) [Bug]: Claude CLI aborts the turn when one multi-image view_image result exceeds the JSONL line limit
- [#233995](https://github.com/openclaw/openclaw/issues/233995) [Bug]: Search hides matching chats when one thread has many hits
- [#233509](https://github.com/openclaw/openclaw/issues/233509) Mattermost inbound stuck forever: "Parent fork target already contains another transcript" blocks the agent's channel lane
- [#228459](https://github.com/openclaw/openclaw/issues/228459) [Bug]: A daemon started from an ordinary exec inherits the secret egress proxy settings and silently loses network access when the launching command exits
- [#223032](https://github.com/openclaw/openclaw/issues/223032) [Bug]: Queued owner messages get a misleading tool policy error when running an automation
- [#231949](https://github.com/openclaw/openclaw/issues/231949) [Bug]: Usage on phones drops the previous search term when selecting a suggestion after a space
- [#228081](https://github.com/openclaw/openclaw/issues/228081) [Bug]: Control UI flashes blank, jumps scroll, and repeats RPCs when switching or reloading chats
- [#234030](https://github.com/openclaw/openclaw/issues/234030) [Bug]: Provider availability check (models.probe) always sends a chat completion, so embedding-only providers can never pass
- [#232808](https://github.com/openclaw/openclaw/issues/232808) backup git restore/verify silently fall back to HEAD when --ref is blank
- [#222515](https://github.com/openclaw/openclaw/issues/222515) [Bug]: macOS Gateway update Retry fails with a stale resume command after the release slot moves
- [#231973](https://github.com/openclaw/openclaw/issues/231973) [Bug]: A corrupt `control/services.sqlite` dead-ends `doctor --fix` at `config-machine-state` (blocks all later steps); the hint says rerun, `--session-sqlite recover` finds no target, only manual rm recovers
- [#215849](https://github.com/openclaw/openclaw/issues/215849) [Bug]: Codex native compaction drops per-turn source-delivery guidance, causing mid-turn steered status replies to end the active turn
- [#234108](https://github.com/openclaw/openclaw/issues/234108) Automations ignore the account chosen in their model when the session has another account selected
- [#233803](https://github.com/openclaw/openclaw/issues/233803) [Bug]: Plugin commands miss scheduled continuations when the tool list is cached before admission
- [#233789](https://github.com/openclaw/openclaw/issues/233789) [Bug]: A picture sent through /v1/chat/completions shows the question twice in the chat
- [#219105](https://github.com/openclaw/openclaw/issues/219105) [Bug]: Command palette briefly shows no results before an archived chat appears
- [#233245](https://github.com/openclaw/openclaw/issues/233245) [Bug]: Forwarded phone notification does not tell the agent when it was posted, so an hours-old alert reads as new
- [#233760](https://github.com/openclaw/openclaw/issues/233760) [Bug]: claude-cli subagent completions skip the session's stored tool allowlist and reset it every time (prompt-tools)
- [#229845](https://github.com/openclaw/openclaw/issues/229845) [Bug]: Control UI inline favicons, sidebar hovercards, and image sends cause layout shifts and flicker
- [#233827](https://github.com/openclaw/openclaw/issues/233827) Startup hides an invalid plugin setting behind a repairable agent-ownership error
- [#233907](https://github.com/openclaw/openclaw/issues/233907) iOS can interpret cached chat history differently after reopening
- [#231226](https://github.com/openclaw/openclaw/issues/231226) [Bug]: Database port recommends rebuilding memory for a nonexistent agent after a directory change
- [#233260](https://github.com/openclaw/openclaw/issues/233260) [Bug]: Windows: gateway start/restart opens a blank console window because the release launcher forks without windowsHide
- [#222628](https://github.com/openclaw/openclaw/issues/222628) Control UI should prepare the first older page as soon as the reader scrolls up
- [#222667](https://github.com/openclaw/openclaw/issues/222667) [Bug]: Codex chats can request priority when Fast is disabled
- [#222626](https://github.com/openclaw/openclaw/issues/222626) Control UI should load the selected chat before waiting for a sidebar activity update
- [#234351](https://github.com/openclaw/openclaw/issues/234351) Undo in a queued message's edit field drops the person you mentioned
- [#234189](https://github.com/openclaw/openclaw/issues/234189) [Bug]: On Linux without systemd, `openclaw update --dry-run` fails while a foreground Gateway is running, although the real update succeeds
- [#233819](https://github.com/openclaw/openclaw/issues/233819) [Bug]: Overflow-recovery retry reuses pre-compaction history for non-replay-safe attempts; successful compaction is followed by terminal "Auto-compaction failed" (2026.12.21)
- [#234307](https://github.com/openclaw/openclaw/issues/234307) [Bug]: Control UI can drop /new with text while chat history refreshes
- [#231626](https://github.com/openclaw/openclaw/issues/231626) secrets configure in a non-interactive shell prints a doubled period and points at a read-only remedy
- [#232983](https://github.com/openclaw/openclaw/issues/232983) [Bug]: openclaw backup sqlite verify --scratch "" ignores --scratch and stages temporary copies beside the backup repository
- [#234271](https://github.com/openclaw/openclaw/issues/234271) [Bug]: Reconnecting a paired device repeatedly writes its token history and the shared pairing revision
- [#232675](https://github.com/openclaw/openclaw/issues/232675) fix(cli): blank --active-key in openclaw sessions cleanup silently evicts sessions and deletes transcripts
- [#234318](https://github.com/openclaw/openclaw/issues/234318) Unit-fast routing checks fail on main
- [#234066](https://github.com/openclaw/openclaw/issues/234066) Memory: Turning on chat memory with an existing notes index leaves old and new chats unindexed
- [#232059](https://github.com/openclaw/openclaw/issues/232059) [Bug]: invalid-config repair hints omit the active --profile (copied openclaw doctor --fix rewrites the exported profile)
- [#223004](https://github.com/openclaw/openclaw/issues/223004) Keep reading earlier messages without pausing between history pages
- [#234267](https://github.com/openclaw/openclaw/issues/234267) [Bug]: Knip fails on Gateway session force-kill exports
- [#234216](https://github.com/openclaw/openclaw/issues/234216) [Feature]: Start a new chat in the iOS app without a Gateway connection
- [#234206](https://github.com/openclaw/openclaw/issues/234206) [Bug]: Creating or deleting one Workboard card loads every board’s card history
- [#234130](https://github.com/openclaw/openclaw/issues/234130) Working indicators lose their motion in the focused Control UI and macOS Dashboard
- [#234157](https://github.com/openclaw/openclaw/issues/234157) [Bug]: Refused `openclaw update --channel stable` on extended-stable says to rerun `openclaw update` without the channel, which then reports `already-current`
- [#233494](https://github.com/openclaw/openclaw/issues/233494) [Bug]: iOS saved chats are empty and locked while the Gateway is unreachable
- [#226059](https://github.com/openclaw/openclaw/issues/226059) Bun CI: intermittent empty local service probe observations in provider-local-service.auth.test.ts
- [#215036](https://github.com/openclaw/openclaw/issues/215036) [Bug]: doctor --fix stops the reserved incognito key repair on one malformed tui.lastSession row and skips every later session repair
- [#234129](https://github.com/openclaw/openclaw/issues/234129) Chat: use the sidebar icon for Panels in every layout
- [#233016](https://github.com/openclaw/openclaw/issues/233016) [Bug]: Parent CLI commands using applyParentDefaultHelpAction ignore --json and exit 0 with plain-text help
- [#233559](https://github.com/openclaw/openclaw/issues/233559) [Bug]: iOS chat is slow to catch up when you return to the app
- [#231419](https://github.com/openclaw/openclaw/issues/231419) [Bug]: Background command results are lost when all Claude CLI sessions are busy
- [#233331](https://github.com/openclaw/openclaw/issues/233331) [Docs Bug]: onboarding says automatic setup tries at most four detected connections, but runtime caps at three
- [#232151](https://github.com/openclaw/openclaw/issues/232151) [Bug]: Android app takes 30 seconds or more to show new messages after reopening
- [#233596](https://github.com/openclaw/openclaw/issues/233596) [Bug]: A provider base URL without /v1 ends in "Check your connection" after more than a minute of retries
- [#232182](https://github.com/openclaw/openclaw/issues/232182) [Bug]: Android app does not show that an answer was stopped
- [#229368](https://github.com/openclaw/openclaw/issues/229368) [Bug]: Android chat requires tapping "Load older messages" instead of loading on upward scroll
- [#234018](https://github.com/openclaw/openclaw/issues/234018) [Bug]: install.sh dead-loops first-time installers with leftover nvm traces: prints nvm install/use commands that cannot run
- [#218921](https://github.com/openclaw/openclaw/issues/218921) Keep long pull request lists compact in session Details
- [#228329](https://github.com/openclaw/openclaw/issues/228329) [Bug]: Restart-resume notice is always recorded as a failed delivery (retention prefix doesn't match its id)
- [#234002](https://github.com/openclaw/openclaw/issues/234002) [Bug]: models list with a blank --agent silently lists the default agent
- [#233804](https://github.com/openclaw/openclaw/issues/233804) [Bug]: iPhone chat can show Stop instead of Send while typing a follow-up
- [#233980](https://github.com/openclaw/openclaw/issues/233980) Personal MCP tools can become unavailable for the second person in a shared chat
- [#233750](https://github.com/openclaw/openclaw/issues/233750) Control UI session deletion test can time out before sending the request
- [#233440](https://github.com/openclaw/openclaw/issues/233440) Dashboard auto-title holds titlePending across retryAfter and hides first-message fallback titles behind a blank skeleton
- [#231064](https://github.com/openclaw/openclaw/issues/231064) [Bug]: New Session asks users to reconnect after they have already reconnected
- [#233923](https://github.com/openclaw/openclaw/issues/233923) [Bug]: models list with a blank --provider silently lists every provider
- [#233899](https://github.com/openclaw/openclaw/issues/233899) [Bug]: channels capabilities with a blank --channel silently reports every channel
- [#220096](https://github.com/openclaw/openclaw/issues/220096) iPhone chat shows progress card updates as transcript tool rows
- [#233749](https://github.com/openclaw/openclaw/issues/233749) [Bug]: iPhone shows the model late when reopening a saved chat
- [#231557](https://github.com/openclaw/openclaw/issues/231557) [Bug]: Chat goes blank while scrolling a long conversation
- [#233903](https://github.com/openclaw/openclaw/issues/233903) [Bug]: Pasting a copied invited @mention drops the invitation level from the original chip
- [#233854](https://github.com/openclaw/openclaw/issues/233854) [Bug]: Stop on iPhone also cancels messages waiting behind the reply
- [#233645](https://github.com/openclaw/openclaw/issues/233645) [Bug]: backup restore writes a client credential receipt the Gateway rejects ("invalid relative source identity"), causing a crash loop doctor cannot repair
- [#233714](https://github.com/openclaw/openclaw/issues/233714) [Bug]: Recent sessions on New Session lists other people’s chats
- [#233036](https://github.com/openclaw/openclaw/issues/233036) [Bug]: Saving a new subagent result still scans every custom message while holding the shared writer
- [#233864](https://github.com/openclaw/openclaw/issues/233864) [Bug]: backup verify/restore silently ignore blank --namespace and restore proceeds
- [#233337](https://github.com/openclaw/openclaw/issues/233337) Discord /fork refuses linked operators with "Your role on this Gateway does not include this agent" (sender profile not resolved)
- [#233871](https://github.com/openclaw/openclaw/issues/233871) [Bug]: install-cli.sh exits on an unreadable npm version with only the support link and never prints why it failed
- [#233858](https://github.com/openclaw/openclaw/issues/233858) Typing in chat lags while a long reply is streaming
- [#231719](https://github.com/openclaw/openclaw/issues/231719) [Feature]: Let long background commands survive a Gateway restart when the secret proxy is on
- [#233766](https://github.com/openclaw/openclaw/issues/233766) [Bug]: PostgreSQL sessions of a Gateway that lost its network stay idle in transaction for about 2 hours
- [#233870](https://github.com/openclaw/openclaw/issues/233870) Control UI test for earlier messages fails intermittently in CI
- [#233686](https://github.com/openclaw/openclaw/issues/233686) [Bug]: Gateway HTTP and CLI requests lose the caller’s trace, and unresolved parents look like roots
- [#231260](https://github.com/openclaw/openclaw/issues/231260) Signal group announces always end deliveryStatus unknown: the send reports a bare group id, the target is group:<id>
- [#230758](https://github.com/openclaw/openclaw/issues/230758) [Bug]: Talk never speaks the agent's answer when you talk while it is still working
- [#233824](https://github.com/openclaw/openclaw/issues/233824) Control UI: "Steering…" label sits higher than the rest of the message footer
- [#233822](https://github.com/openclaw/openclaw/issues/233822) iPhone chat fills up with "Task update saved." lines
- [#227624](https://github.com/openclaw/openclaw/issues/227624) [Bug]: Queued WhatsApp media is dropped for good when an upload outage lasts longer than about 10 minutes
- [#233697](https://github.com/openclaw/openclaw/issues/233697) [Bug]: Permission statuses break across several lines beside a wide sidebar
- [#233397](https://github.com/openclaw/openclaw/issues/233397) [Bug]: Google streaming emits text after Agent.abort() and modifies the aborted assistant message
- [#233691](https://github.com/openclaw/openclaw/issues/233691) [Bug]: Shared project names disappear on phones
- [#233692](https://github.com/openclaw/openclaw/issues/233692) [Bug]: Pull request links are cut off in Activity on phones
- [#233704](https://github.com/openclaw/openclaw/issues/233704) [Bug]: DM access request filter shows identical choices for accounts with the same name
- [#223015](https://github.com/openclaw/openclaw/issues/223015) Keep queue-only refreshes from downloading the conversation again
- [#233490](https://github.com/openclaw/openclaw/issues/233490) iOS: pull request sheet shows only a spinner until every detail arrives
- [#225186](https://github.com/openclaw/openclaw/issues/225186) [Bug]: A concurrent session update looks like an unexpected failure in sessions.patch
- [#219840](https://github.com/openclaw/openclaw/issues/219840) Session model changes return a generic retry message for provider refusals
- [#223010](https://github.com/openclaw/openclaw/issues/223010) Keep incoming tool results from forcing an early save of the chat draft
- [#233702](https://github.com/openclaw/openclaw/issues/233702) [Bug]: Review requests in Channels leaves keyboard focus outside the request list
- [#233701](https://github.com/openclaw/openclaw/issues/233701) [Bug]: Cancelling provider sign-in loses keyboard focus
- [#233700](https://github.com/openclaw/openclaw/issues/233700) [Bug]: Cancelling a suggested plugin prompt loses keyboard focus
- [#223114](https://github.com/openclaw/openclaw/issues/223114) GitHub publication readiness suggests a checkout retry that isolated automations cannot run
- [#233699](https://github.com/openclaw/openclaw/issues/233699) [Bug]: Returning from an installed plugin's details loses your place in the list
- [#233713](https://github.com/openclaw/openclaw/issues/233713) [Bug]: Stop does nothing while a chat message still says “Sending…”
- [#233703](https://github.com/openclaw/openclaw/issues/233703) [Bug]: Workboard shows identical choices for agents with the same name
- [#233113](https://github.com/openclaw/openclaw/issues/233113) [Bug]: Knowledge history can take ten seconds to report an empty Git checkpoint queue
- [#234301](https://github.com/openclaw/openclaw/issues/234301) [Feature]: Preserve worker-only MCP access when a sandboxed coordinator delegates locally

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 276,719 · **Open issues:** 59,282 · **Last push:** <1h ago

On December 27, 2026, Hermes Agent released version 1.1.2, consolidating 343 merged pull requests since the previous release, providing updates across all supported platforms including desktop apps and Docker. Notable enhancements in this patch include updates to the plugin-catalog with hermes-vcc-engine and hermes-axiom-agent now at versions 0.6.2 and 0.2.0 respectively, alongside improvements to the BlueBubbles feature to ensure iMessages do not persist after a server restart. A few new features were also added, such as the addition of Hyperliquid traders and OnScreenAnswers interview practice. However, various new issues emerged, particularly regarding kanban worker functionalities, with notable bugs related to crash loops and task management tasks capturing attention.

#### 🚀 New Releases
- [v1.1.2](https://github.com/nousresearch/hermes-agent/releases/tag/v1.1.2) Hermes Agent v1.1.2
- [canary.20261227T064431Z-v1.1.1](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1) Hermes Agent canary canary.20261227T064431Z-v1.1.1

#### ✅ Merged PRs
- [#175556](https://github.com/NousResearch/hermes-agent/pull/175556) chore(catalog): update Cron Control to v0.9.2
- [#174982](https://github.com/NousResearch/hermes-agent/pull/174982) plugin-catalog: bump hermes-vcc-engine to 0.6.2
- [#175234](https://github.com/NousResearch/hermes-agent/pull/175234) plugin-catalog: bump hermes-axiom-agent to 0.2.0
- [#175854](https://github.com/NousResearch/hermes-agent/pull/175854) fix(catalog): update hermes-tailscale to 0.0.12
- [#175853](https://github.com/NousResearch/hermes-agent/pull/175853) fix(plugin-catalog): update hermes-resetwatch to 0.2.33
- [#177677](https://github.com/NousResearch/hermes-agent/pull/177677) chore(plugin-catalog): Feishu 2.1.4, QQ 2.0.3 and WeChat 2.0.4
- [#175272](https://github.com/NousResearch/hermes-agent/pull/175272) feat(plugin-catalog): add pnl-hyperliquid (named Hyperliquid traders, read only)
- [#175360](https://github.com/NousResearch/hermes-agent/pull/175360) fix(bluebubbles): iMessages keep arriving after a restart on BlueBubbles Server 1.9.10+
- [#174922](https://github.com/NousResearch/hermes-agent/pull/174922) chore(catalog): update Advanced GitHub to 0.3.5
- [#175355](https://github.com/NousResearch/hermes-agent/pull/175355) fix(teams): approval cards and images reach the chat again
- [#175021](https://github.com/NousResearch/hermes-agent/pull/175021) Turning on the Codex runtime keeps your sandbox choice and your own MCP servers (salvage #119941)
- [#175030](https://github.com/NousResearch/hermes-agent/pull/175030) feat(plugin-catalog): list OnScreenAnswers interview practice
- [#175019](https://github.com/NousResearch/hermes-agent/pull/175019) plugin-catalog: update Hermes Evolution to 1.2.0 for opt-in live acceptance
- [#173483](https://github.com/NousResearch/hermes-agent/pull/173483) fix(patch): missing numeric rows no longer overwrite similar records
- [#173286](https://github.com/NousResearch/hermes-agent/pull/173286) fix(docker): keep dependency refresh working after an image upgrade (salvage #172800)
- [#177254](https://github.com/NousResearch/hermes-agent/pull/177254) feat(plugin-catalog): add cyberstory-ai
- [#171352](https://github.com/NousResearch/hermes-agent/pull/171352) fix(desktop): review pane stages and discards only the file you clicked
- [#177251](https://github.com/NousResearch/hermes-agent/pull/177251) feat(plugin-catalog): add ion7

#### 🐛 New Issues
- [#177154](https://github.com/NousResearch/hermes-agent/issues/177154) [Bug]: Desktop silently dismisses “Always allow” when approval.respond returns already_resolved `type/security` `tool/file` `P3` `comp/desktop` 💬3
- [#177528](https://github.com/NousResearch/hermes-agent/issues/177528) [Bug]: Webapp: opening an HTML file from the Overview items list loads forever `type/bug` `P2` `comp/desktop` `area/webapp` 💬3
- [#177670](https://github.com/NousResearch/hermes-agent/issues/177670) Dispatcher re-queues and re-claims a crashed kanban card in the same tick - a slow endpoint turns into a slot-burning crash loop `type/bug` `comp/cron` `area/config` `P2` 💬1
- [#177669](https://github.com/NousResearch/hermes-agent/issues/177669) Kanban worker that finished its task but never terminates loops for hours; dispatcher watchdogs key on heartbeat liveness `type/bug` `comp/cron` `P2` 💬1
- [#177667](https://github.com/NousResearch/hermes-agent/issues/177667) Managed kanban worker exits before its first turn when MCP discovery times out (120 s hard budget, no retry, booked as task crash) `type/perf` `comp/gateway` `tool/mcp` `P2` 💬1
- [#177666](https://github.com/NousResearch/hermes-agent/issues/177666) Dispatcher re-queues and re-claims a crashed kanban card in the same tick - a slow endpoint turns into a slot-burning crash loop `type/bug` `comp/cron` `area/config` `P2` 💬1
- [#177665](https://github.com/NousResearch/hermes-agent/issues/177665) Kanban worker that finished its task but never terminates loops for hours; dispatcher watchdogs key on heartbeat liveness `type/bug` `comp/cron` `P2` 💬1
- [#177673](https://github.com/NousResearch/hermes-agent/issues/177673) [Bug]: doctor reports "No API key found" for model.provider: moa although the key is set `type/bug` `comp/cli` `area/auth` `area/config` 💬1
- [#177636](https://github.com/NousResearch/hermes-agent/issues/177636) [Bug]: Telegram: second of two quick messages stays queued while the first turn blocks on clarify, so the agent asks for what the user already sent `type/bug` `comp/gateway` `platform/telegram` `P2` 💬1
- [#177663](https://github.com/NousResearch/hermes-agent/issues/177663) Managed kanban worker exits before its first turn when MCP discovery times out (120 s hard budget, no retry, booked as task crash) `type/bug` `type/perf` `comp/gateway` `tool/mcp`
- [#177662](https://github.com/NousResearch/hermes-agent/issues/177662) Dispatcher re-queues and re-claims a crashed kanban card in the same tick - a slow endpoint turns into a slot-burning crash loop `type/bug` `comp/cron` `area/config` `P2`
- [#177671](https://github.com/NousResearch/hermes-agent/issues/177671) Managed kanban worker exits before its first turn when MCP discovery times out (120 s hard budget, no retry, booked as task crash) `type/perf` `comp/gateway` `tool/mcp` `P2`
- [#177668](https://github.com/NousResearch/hermes-agent/issues/177668) [Bug]: Gateway resends the start of a streamed reply when the second part is rate-limited `type/bug` `comp/gateway` `P2` `area/streaming`
- [#177661](https://github.com/NousResearch/hermes-agent/issues/177661) Kanban worker that finished its task but never terminates loops for hours; dispatcher watchdogs key on heartbeat liveness `type/bug` `comp/cron` `P2`
- [#177656](https://github.com/NousResearch/hermes-agent/issues/177656) [Feature]: clean process listing for the hermes processes `type/feature` `comp/cli` `backend/local` `P3`
- [#177650](https://github.com/NousResearch/hermes-agent/issues/177650) Bot Chat delivery: session_bot._deliver re-reads every settled receipt in runtime/bot_live_delivery/ on each delivery `type/perf` `comp/gateway` `P2`
- [#177638](https://github.com/NousResearch/hermes-agent/issues/177638) [Bug][Mobile iOS]: File path in inline code is missing from agent reply; Webapp shows it `type/bug` `P3`

#### 🔒 Closed Issues
- [#170860](https://github.com/NousResearch/hermes-agent/issues/170860) [Bug]: Rendered chat messages silently vanish mid-session after a background-review interrupt or WS reconnect — only an app restart brings them back
- [#150851](https://github.com/NousResearch/hermes-agent/issues/150851) Teams: proactive cards and media attachments fail on v0.23.0 — adapter calls `App.activity_sender`, removed in microsoft-teams-apps 2.1.1
- [#172750](https://github.com/NousResearch/hermes-agent/issues/172750) [Bug]: v1.0.7 Docker image records the py<3.14-gated neutts extra, so stage2's dependency refresh fails and plugin deps (honcho-ai) vanish
- [#169095](https://github.com/NousResearch/hermes-agent/issues/169095) [Bug][Desktop]: clicking "Confirm and Continue" on a clarify card can silently drop the answer — card shows submitted state while the lock request is never sent, turn later reports timed_out/unanswered
- [#152260](https://github.com/NousResearch/hermes-agent/issues/152260) fix(desktop): remote gateway with session-token provider is misclassified as OAuth
- [#168199](https://github.com/NousResearch/hermes-agent/issues/168199) [Bug]: Desktop drops an assistant message's rendered text when its clarify request times out (content still in state.db)
- [#175412](https://github.com/NousResearch/hermes-agent/issues/175412) [Bug]: Desktop Connectors: removing one MCP server from stale state can erase unrelated server definitions
- [#177154](https://github.com/NousResearch/hermes-agent/issues/177154) [Bug]: Desktop silently dismisses “Always allow” when approval.respond returns already_resolved
- [#168519](https://github.com/NousResearch/hermes-agent/issues/168519) [Bug]: Desktop drops a settled reply at turn completion when a mid-turn compaction renumbered its row (guard checks only rowId <= page max)
- [#108278](https://github.com/NousResearch/hermes-agent/issues/108278) Codex runtime migration can emit duplicate root default_permissions
- [#177670](https://github.com/NousResearch/hermes-agent/issues/177670) Dispatcher re-queues and re-claims a crashed kanban card in the same tick - a slow endpoint turns into a slot-burning crash loop
- [#177669](https://github.com/NousResearch/hermes-agent/issues/177669) Kanban worker that finished its task but never terminates loops for hours; dispatcher watchdogs key on heartbeat liveness
- [#177667](https://github.com/NousResearch/hermes-agent/issues/177667) Managed kanban worker exits before its first turn when MCP discovery times out (120 s hard budget, no retry, booked as task crash)
- [#177666](https://github.com/NousResearch/hermes-agent/issues/177666) Dispatcher re-queues and re-claims a crashed kanban card in the same tick - a slow endpoint turns into a slot-burning crash loop
- [#177665](https://github.com/NousResearch/hermes-agent/issues/177665) Kanban worker that finished its task but never terminates loops for hours; dispatcher watchdogs key on heartbeat liveness
- [#81161](https://github.com/NousResearch/hermes-agent/issues/81161) Bug: Review pane git ops treat filenames as pathspec globs — stage/unstage/revert act on the wrong files (data loss)
- [#167625](https://github.com/NousResearch/hermes-agent/issues/167625) [Bug]: buildRemoteConnection calls resolveRemoteOauthTicket when authMode: "token" is set
- [#169255](https://github.com/NousResearch/hermes-agent/issues/169255) [Bug]: Desktop Connections: enabling one connector shows another app's error and never enables
- [#120623](https://github.com/NousResearch/hermes-agent/issues/120623) [Bug]: worktree prune deletes untracked files with spaces or non-ASCII names while reporting them archived
- [#172423](https://github.com/NousResearch/hermes-agent/issues/172423) [Bug]: Desktop Connections: an MCP server switch flipped while the config is loading is silently dropped
- [#170041](https://github.com/NousResearch/hermes-agent/issues/170041) Desktop Connections page shows "Error: The server refused the connection" for MCP servers that are working

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,723 · **Open issues:** 14,555 · **Last push:** <1h ago

On December 28, 2026, there were no new releases for vLLM. Significant advancements were made with several merged pull requests, including the addition of encoder CUDA graph support for Molmo2 (#72510), the introduction of per-layer parallelism groups (#71466), and important bug fixes aimed at stabilizing functionality such as the Dots3 NOTE crash (#78311) and alignment of resumed streaming prompts with the scheduler (#76094). Notably, the recent issues spotlight some critical bugs, particularly regarding a late lookup answer in the KV Offload system (#78218) and scheduling problems following a failed async KV load (#78323), which could impact performance if not addressed.

#### ✅ Merged PRs
- [#72510](https://github.com/vllm-project/vllm/pull/72510) [MM] Add encoder CUDA graph support for Molmo2
- [#77648](https://github.com/vllm-project/vllm/pull/77648) [Build] Bump humming-kernels to 0.1.22
- [#71466](https://github.com/vllm-project/vllm/pull/71466) [Core] Add parallelism groups for per-layer TP, PCP and DCP sizes
- [#78311](https://github.com/vllm-project/vllm/pull/78311) [Bugfix][Model] Fix Dots3 NOTE crash on every forward pass
- [#76094](https://github.com/vllm-project/vllm/pull/76094) [Bugfix][Frontend] Keep resumed streaming prompts aligned with the scheduler
- [#71013](https://github.com/vllm-project/vllm/pull/71013) [Bugfix][Attention] Fall back to native FlashInfer decode for an fp8_e5m2 KV cache
- [#78176](https://github.com/vllm-project/vllm/pull/78176) [Perf][AuxOutput] Parallelize large write serialization and fix MR slot ownership
- [#72091](https://github.com/vllm-project/vllm/pull/72091) [Bugfix][Pooling] Make embedding normalization batch invariant under VLLM_BATCH_INVARIANT
- [#74808](https://github.com/vllm-project/vllm/pull/74808) [Bugfix][Multimodal] Stop disabling process-global mkldnn in resample_audio_torchaudio
- [#57736](https://github.com/vllm-project/vllm/pull/57736) [Feature] Add per-request auxiliary output collection windows
- [#65880](https://github.com/vllm-project/vllm/pull/65880) [Perf][Model Runner V2] Skip no-op staged-write flush of BlockTables.num_blocks
- [#78146](https://github.com/vllm-project/vllm/pull/78146) [Bugfix][Test] Isolate batch-invariant aux hidden export test
- [#78175](https://github.com/vllm-project/vllm/pull/78175) [Perf][AuxOutput] Pack Read MR by exact replica sizes

#### 🐛 New Issues
- [#78218](https://github.com/vllm-project/vllm/issues/78218) [Bug][KV Offload][P2P] A late lookup answer is applied to the next round, and that round's fetch is never served 💬5
- [#78323](https://github.com/vllm-project/vllm/issues/78323) [Bug]: Scheduler stops scheduling forever after a failed async KV load (recompute) when an async load is queued ahead of it `scheduler` 💬3
- [#78335](https://github.com/vllm-project/vllm/issues/78335) [Bug][KV Offload] Idle filesystem workers keep completed transfer jobs alive 💬2
- [#78325](https://github.com/vllm-project/vllm/issues/78325) [Bug]: AutoRound block_name_to_quantize selects layers 10 through 19 for model.layers.1 `quantization` 💬2
- [#78322](https://github.com/vllm-project/vllm/issues/78322) [Bug]: OpenCV VideoBackend drops a frame when explicitly sampling at the source fps 💬2
- [#78235](https://github.com/vllm-project/vllm/issues/78235) [Bugfix][KV Cache][Prefix Caching] Unify prefix-cache non-reusable state boundary across KV load / reset / transfer paths `kv-cache-manager` 💬2
- [#78239](https://github.com/vllm-project/vllm/issues/78239) [Bug]: NixlBaseConnectorWorker.unregister_kv_caches() does not drain in-flight handshakes or active transfers 💬2
- [#78316](https://github.com/vllm-project/vllm/issues/78316) [Bug]: `/pause?mode=wait` ends a running transcription (streamed long audio, temperature fallback, language detection) `bug` 💬1
- [#78291](https://github.com/vllm-project/vllm/issues/78291) [Bug]: Ray placement groups ignore VLLM_RAY_PER_WORKER_GPUS when reserving GPU resources `bug` `ray` 💬1
- [#78261](https://github.com/vllm-project/vllm/issues/78261) [RFC]: [KV Offload] Run the native OffloadingManager outside EngineCore `RFC` 💬1
- [#78264](https://github.com/vllm-project/vllm/issues/78264) [Bug]: MooncakeStore connector accepts short reads from file-backed (DISK) replicas 💬1
- [#78285](https://github.com/vllm-project/vllm/issues/78285) [Feature]: Native support for Jais-ASR (IFM/Jais-ASR) `feature request` 💬1
- [#78266](https://github.com/vllm-project/vllm/issues/78266) [Bug]: GLM-5.3-Flash on gfx942: the KDA prefill output depends on a Triton autotune pick (num_warps 8 vs 1/2/4), so two engines of one process are not always bit-identical in vLLM's own layers `rocm` `glm` 💬1
- [#78212](https://github.com/vllm-project/vllm/issues/78212) [Bug]: `model_impl="transformers"` MoE backend hardcodes `activation="silu"`, silently ignoring `gelu_pytorch_tanh` on `google/gemma-4-26B-A4B-it` 💬1
- [#78236](https://github.com/vllm-project/vllm/issues/78236) [Bugfix][KV Events] Unify event consumer boundary: gap handling, failure isolation, idempotent consumption 💬1
- [#78229](https://github.com/vllm-project/vllm/issues/78229) [Bug]: Sliding-window request that prefix-hits a block computed over a failed KV load keeps running (invalid_block_ids path) 💬1
- [#78237](https://github.com/vllm-project/vllm/issues/78237) [Benchmark][KV Events] Add benchmark for KV cache events runtime overhead 💬1
- [#78177](https://github.com/vllm-project/vllm/issues/78177) [Bug]: `vllm bench forward --routing balanced` can leave EP ranks with no active assignments `bug` 💬1
- [#78184](https://github.com/vllm-project/vllm/issues/78184) [Performance]: EPLB lpt_2d on PD decode instances: live re-placement unbalances per-rank hit experts (+12 % MoE time at low batch) `rocm` 💬1
- [#78350](https://github.com/vllm-project/vllm/issues/78350) [Feature]: Add native Hugging Face format support for Mistral Small 4 (Mistral4ForCausalLM)
- [#78338](https://github.com/vllm-project/vllm/issues/78338) perf(cpu-block-table): add opt-in SHA-256-verified Nytro sliding-window mask kernel
- [#78320](https://github.com/vllm-project/vllm/issues/78320) [RFC] GIL-releasing NO_TORCH C++ EPLB planner (eplb_C) and future FTLC CPU compilation path
- [#78312](https://github.com/vllm-project/vllm/issues/78312) [Bug]: gen_ai.response.model missing from llm_request spans since V0 engine removal `bug`
- [#78292](https://github.com/vllm-project/vllm/issues/78292) [Bug]: HiSparse skips the main KV tail restore on same-step indexer loads
- [#78269](https://github.com/vllm-project/vllm/issues/78269) [Bug]: OffloadingConnector misses the next turn when decode crosses the first sliding-window checkpoint
- [#78254](https://github.com/vllm-project/vllm/issues/78254) [Bug]: Hybrid (Mamba/GDN) streaming-input session resumes from the wrong recurrent state after a turn stops on a spec-decode verify step
- [#78253](https://github.com/vllm-project/vllm/issues/78253) [RFC]: Per-request TTFT and TPOT hints for bounded admission in V1 `RFC`
- [#78221](https://github.com/vllm-project/vllm/issues/78221) [Doc]: Watermarking: say that enforce does not cover text joined from short requests
- [#78186](https://github.com/vllm-project/vllm/issues/78186) [Feature]: Per-Request Checkpoint, Restore, and Live Migration Support for vLLM `feature request`

#### 🔒 Closed Issues
- [#61291](https://github.com/vllm-project/vllm/issues/61291) [RFC]: use extensible token-aligned data format for aux output mooncake data
- [#78114](https://github.com/vllm-project/vllm/issues/78114) [Perf][CUDA Graph] Make piecewise CUDA graph padding and replay-window boundaries consistent
- [#57499](https://github.com/vllm-project/vllm/issues/57499) [RFC]: Stateless Responses API in the Rust frontend
- [#62144](https://github.com/vllm-project/vllm/issues/62144) [Bug]: NixlConnector P/D: pulls and deferred notifications against TTL-evicted remote agents block 60s per call in libfabric connect(), starving DP engines to death

### SGLang (`sgl-project/sglang`)

**Stars:** 40,251 · **Open issues:** 9,587 · **Last push:** <1h ago

Today saw no new releases for SGLang, but a series of important pull requests were merged, including #61387 and #61384, which added GLM-5.4 cookbook recipes and a deployment tutorial for Ascend 950PR and 950DT. Significant features and fixes included a default setting for XPU MHA attention to intel_xpu from #53283 and performance enhancements like the simplification of MiniMax sparse prefill in #60468. Additionally, #62188 emerged as a particularly concerning new issue, reporting that the server exits with a "Triton Error [CUDA]: out of memory" when processing 11 simultaneous decode requests, highlighting potential stability challenges. Overall, the day was focused on documentation improvements and addressing compatibility issues across various hardware configurations.

#### ✅ Merged PRs
- [#61387](https://github.com/sgl-project/sglang/pull/61387) [Doc] [NPU] GLM: Add GLM-5.4 cookbook recipes for Ascend 950PR and 950DT
- [#61384](https://github.com/sgl-project/sglang/pull/61384) [Doc] [NPU] GLM: Add GLM-5.4 deployment tutorial for Ascend 950PR and 950DT
- [#53283](https://github.com/sgl-project/sglang/pull/53283) [Feat] [Intel] attention: Default XPU MHA attention to intel_xpu
- [#60468](https://github.com/sgl-project/sglang/pull/60468) [Perf] [NPU] attention: Simplify MiniMax sparse prefill and fuse draft KV prefix writes
- [#58018](https://github.com/sgl-project/sglang/pull/58018) [Feat] distributed: Allow platforms to opt into decode context parallelism
- [#62147](https://github.com/sgl-project/sglang/pull/62147) [Refactor] mem_cache: Unify `kv_cache_configurator` and `pool_configurator` package
- [#62118](https://github.com/sgl-project/sglang/pull/62118) [Test] [AMD] allreduce: Probe expandable segments once before starting ranks
- [#62116](https://github.com/sgl-project/sglang/pull/62116) [Test] [AMD] fixtures: Keep ROCm 7.2 test setup compatible with Python 3.10
- [#62119](https://github.com/sgl-project/sglang/pull/62119) [Test] [AMD] dspark: Set the HIP fixture context length
- [#62120](https://github.com/sgl-project/sglang/pull/62120) [Fix] [AMD] Gluon: Pass the gfx950 scheduling hint only when Triton supports it
- [#62122](https://github.com/sgl-project/sglang/pull/62122) [CI] [AMD] router: Rebuild the PD router inside ROCm containers with older glibc
- [#62088](https://github.com/sgl-project/sglang/pull/62088) [Fix] [AMD] inkling2: Use num_layer_steps in the ROCm expert-order test
- [#62214](https://github.com/sgl-project/sglang/pull/62214) [CI] vlm: List test_qwen3_vl_large_image.py in main_package of _pr-test-detect-changes.yml
- [#62117](https://github.com/sgl-project/sglang/pull/62117) [Test] [AMD] quark: Match the gfx942 tile test to the W4A16 dispatch signature
- [#62115](https://github.com/sgl-project/sglang/pull/62115) [Fix] [AMD] quick-reduce: Check peer layouts before exporting HIP handles
- [#62114](https://github.com/sgl-project/sglang/pull/62114) [Fix] diffusion: Apply the stage graph timeout on Python 3.10
- [#62112](https://github.com/sgl-project/sglang/pull/62112) [Test] [AMD] diffusion: Limit ERNIE graph tests to NVIDIA Hopper
- [#62145](https://github.com/sgl-project/sglang/pull/62145) [Refactor] scheduler: Flatten KV startup stages and rename `tree_cache_builder`
- [#62144](https://github.com/sgl-project/sglang/pull/62144) [Refactor] mem_cache: Split post-capture KV resize out of `kv_pool_setup`
- [#56649](https://github.com/sgl-project/sglang/pull/56649) [Perf] pp: Send PP tensor messages over copy engines instead of NCCL
- [#53086](https://github.com/sgl-project/sglang/pull/53086) [Fix] glm5_next: fix compressed-tensors ignore mapping and shared-experts fusion gate
- [#54309](https://github.com/sgl-project/sglang/pull/54309) [Fix] moe: Apply routed_scaling_factor once under KT and on NVFP4/MXFP4 paths that skipped it
- [#55703](https://github.com/sgl-project/sglang/pull/55703) [Fix] [NVIDIA] quant: Use FlashInfer CUTLASS for Blackwell block-FP8 GEMMs where TRT-LLM fails or is slow

#### 🐛 New Issues
- [#62188](https://github.com/sgl-project/sglang/issues/62188) [Bug] NGRAM: server exits with "Triton Error [CUDA]: out of memory" the first time 11 requests decode together 💬5
- [#62087](https://github.com/sgl-project/sglang/issues/62087) [Feature] scheduler: Avoid quadratic work in prefill admission for ignore_eos requests 💬4
- [#62086](https://github.com/sgl-project/sglang/issues/62086) [Bug] sgl-router counts a text batch as one sequence on /v1/completions passthrough 💬3
- [#62047](https://github.com/sgl-project/sglang/issues/62047) [Bug] DP attention hangs on a prompt just under --cuda-graph-max-seq-len-prefill: one rank replays the prefill graph, the other runs eagerly 💬3
- [#62105](https://github.com/sgl-project/sglang/issues/62105) [Bug] Streamed /v1/completions can pair one prompt's ID with another prompt's routed experts 💬2
- [#62209](https://github.com/sgl-project/sglang/issues/62209) [Bug] SGLANG_RADIX_FORCE_MISS on hybrid (Mamba/GDN) models: a forced miss still copies the matched prefix's recurrent state 💬1
- [#62282](https://github.com/sgl-project/sglang/issues/62282) [Feature] scheduler: Reduce Python work at the Rust TreeCore and server boundaries
- [#62256](https://github.com/sgl-project/sglang/issues/62256) [Bug] pythonic: a tool call with a line break or an unescaped quote in a string is dropped and the reply is empty
- [#62244](https://github.com/sgl-project/sglang/issues/62244) [Bug] [CPU] Arm64 image crashes with SIGILL on CPUs without SVE (Apple Silicon)
- [#62240](https://github.com/sgl-project/sglang/issues/62240) [Bug] PD decode: a prompt near the KV pool size is never admitted and blocks every request behind it for 5 minutes
- [#62238](https://github.com/sgl-project/sglang/issues/62238) Ling image: launch_server --help crashes in argparse help formatting
- [#62220](https://github.com/sgl-project/sglang/issues/62220) [Bug] `--dcp-size 2` with the Triton attention backend and speculative decoding crashes while capturing CUDA graphs; the combination is not rejected
- [#62208](https://github.com/sgl-project/sglang/issues/62208) [Bug] Streaming session + SGLANG_RADIX_FORCE_MISS: each continued turn leaks the KV slots of the session's row
- [#62197](https://github.com/sgl-project/sglang/issues/62197) [Bug] `--triton-attention-num-kv-splits 0` passes validation and causes `0/0` NaN decode outputs or CUDA `device-side assert`
- [#62193](https://github.com/sgl-project/sglang/issues/62193) [Bug] [Config] --mem-fraction-static accepts values > 1.0, computing negative slack and inflating the KV cache budget past free GPU memory
- [#62171](https://github.com/sgl-project/sglang/issues/62171) [Bug] HiCache SiMM and NPU memcache L3: keys omit the model name and the TP width, so servers sharing one store load each other's pages
- [#62169](https://github.com/sgl-project/sglang/issues/62169) [Bug] deepseek_ocr._REL_POS_CACHE keyed by raw data_ptr() returns stale relative-position tables after tensor reuse or in-place weight updates
- [#62168](https://github.com/sgl-project/sglang/issues/62168) [Bug] Mixed chunked prefill counts decode rows as uncached prefill tokens
- [#62167](https://github.com/sgl-project/sglang/issues/62167) [Bug] Missing record_stream() for query_jit / query_torch in test_pos_enc.py causes stream-ordered use-after-free
- [#62166](https://github.com/sgl-project/sglang/issues/62166) [Bug] Parallel sampling runs a redundant prefill when radix caching is disabled
- [#62157](https://github.com/sgl-project/sglang/issues/62157) [Bug] HiCache Mooncake L3: rank-suffix MHA keys omit the TP width, so servers with different TP sizes load each other's KV heads
- [#62153](https://github.com/sgl-project/sglang/issues/62153) [Feature] Support independent first-token and streaming latency hints in the SGLang waiting queue
- [#62106](https://github.com/sgl-project/sglang/issues/62106) [Bug] Non-causal sliding-window attention is ignored in TorchNativeAttnBackend
- [#62107](https://github.com/sgl-project/sglang/issues/62107) [Bug] DeepSeek-V4.1 image grids are ignored when enforcing ViT patch budgets
- [#62062](https://github.com/sgl-project/sglang/issues/62062) [Bug] `model_impl="transformers"` scales MoE `shared_expert` output by `tp_size` under `tp_size >= 2` (double all-reduce in `MoEMixin.recursive_replace`)
- [#62044](https://github.com/sgl-project/sglang/issues/62044) [Bug] Ling-3.3-flash cannot load with --pp-size > 1: Incomplete Ling MLA projections (bailing_moe_v3 load_weights)
- [#62029](https://github.com/sgl-project/sglang/issues/62029) [Bug] HiCache backup indexes layer zero on a pipeline stage with no Mamba layers

#### 🔒 Closed Issues
- [#45128](https://github.com/sgl-project/sglang/issues/45128) [RFC] linker: Prefetch SSD-resident KV while the request is queued
- [#46952](https://github.com/sgl-project/sglang/issues/46952) [HiCache] write_back eviction blocks the scheduler for hundreds of ms per call under steady load, lowering the prefix-cache hit rate compared with write_through
- [#46446](https://github.com/sgl-project/sglang/issues/46446) [Bug] Qwen3.5-9B deterministic greedy output differs with mixed-chunk scheduling
- [#56394](https://github.com/sgl-project/sglang/issues/56394) [Bug] zero_experts_compute_triton / compute_identity_kernel silently drops tail columns when hidden_dim % 256 != 0
- [#46742](https://github.com/sgl-project/sglang/issues/46742) [Bug] qwen3.8-27b says "let me look at the file" but emits no tool call, then concludes without evidence (thinking-only / tool-call dropped)
- [#47153](https://github.com/sgl-project/sglang/issues/47153) [MiniMax-M3] GB300 cookbook recipe leaves ~11-15% median interactivity on the table: dev image predates in-tree trtllm_mha page-128 support, and the recipe never engages the faster decode backend
- [#47076](https://github.com/sgl-project/sglang/issues/47076) [Bug] [InferHunt] OpenAI validation errors expose server source paths and endpoint locations
- [#47067](https://github.com/sgl-project/sglang/issues/47067) [Feature] diffusion: Add HTTP API key authentication aligned with SRT
- [#47039](https://github.com/sgl-project/sglang/issues/47039) [Bug] deepseekv4.1-flash-1017: The receiving length for data has decreased.
- [#46550](https://github.com/sgl-project/sglang/issues/46550) [MUSA][help] models support matrix on the MUSA platform
- [#46959](https://github.com/sgl-project/sglang/issues/46959) [Bug] bench_serving "Accept length" is the server's lifetime average, not this run's
- [#53085](https://github.com/sgl-project/sglang/issues/53085) [Bug] Glm5Next compressed-tensors NVFP4 (RedHatAI/GLM-5.3-Flash-NVFP4): f_a_proj startup ValueError and silent output corruption from shared experts fusion
- [#55090](https://github.com/sgl-project/sglang/issues/55090) [Bug] Llama 3.2 tool-call parser drops the first character of trailing text

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,993 · **Open issues:** 3,529 · **Last push:** <1h ago

On December 28, 2026, llama.cpp released several updates, specifically versions b13738 to b13728, with notable improvements including SYCL support for zero tensors without computation flags in b13738 and enhancements in ARGMAX and CROSS_ENTROPY_LOSS for non-contiguous inputs in b13736. Additionally, b13734 addressed a bug in CUDA related to loop unrolling, and b13733 introduced opt-in BF16 activations. Merged PRs included optimizations for matmul performance and other enhancements in the SYCL and CUDA backends. Among the newly reported issues, a significant concern is an illegal memory access error (Xid 13) during evaluation with CUDA, highlighting potential stability problems with complex configurations.

#### 🚀 New Releases
- [b13738](https://github.com/ggml-org/llama.cpp/releases/tag/b13738) b13738
- [b13737](https://github.com/ggml-org/llama.cpp/releases/tag/b13737) b13737
- [b13736](https://github.com/ggml-org/llama.cpp/releases/tag/b13736) b13736
- [b13735](https://github.com/ggml-org/llama.cpp/releases/tag/b13735) b13735
- [b13734](https://github.com/ggml-org/llama.cpp/releases/tag/b13734) b13734
- [b13733](https://github.com/ggml-org/llama.cpp/releases/tag/b13733) b13733
- [b13732](https://github.com/ggml-org/llama.cpp/releases/tag/b13732) b13732
- [b13731](https://github.com/ggml-org/llama.cpp/releases/tag/b13731) b13731
- [b13729](https://github.com/ggml-org/llama.cpp/releases/tag/b13729) b13729
- [b13728](https://github.com/ggml-org/llama.cpp/releases/tag/b13728) b13728

#### ✅ Merged PRs
- [#36000](https://github.com/ggml-org/llama.cpp/pull/36000) opencl : fix build with GGML_OPENCL_USE_ADRENO_KERNELS=OFF
- [#35259](https://github.com/ggml-org/llama.cpp/pull/35259) sycl: add GGML_SYCL_DNN_DETERMINISTIC to request oneDNN deterministic matmul
- [#35005](https://github.com/ggml-org/llama.cpp/pull/35005) sycl: gdn fused prefill optimization
- [#35716](https://github.com/ggml-org/llama.cpp/pull/35716) sycl: zero tensors without GGML_TENSOR_FLAG_COMPUTE in comm_allreduce_tensor
- [#35866](https://github.com/ggml-org/llama.cpp/pull/35866) SYCL: fuse the conv window when the state is read from the cache
- [#35770](https://github.com/ggml-org/llama.cpp/pull/35770) sycl: support non-contiguous inputs in ARGMAX, CROSS_ENTROPY_LOSS and unary ops
- [#33975](https://github.com/ggml-org/llama.cpp/pull/33975) llama : opt-in BF16 activations (`--act-type bf16`)
- [#32458](https://github.com/ggml-org/llama.cpp/pull/32458) sampling: take top-k candidates straight from the logits when possible
- [#36042](https://github.com/ggml-org/llama.cpp/pull/36042) CUDA: workaround for unroll bug in nvcc <= 12.6
- [#36014](https://github.com/ggml-org/llama.cpp/pull/36014) CUDA: add mul_mat kernels for skinny matrices at few columns
- [#35989](https://github.com/ggml-org/llama.cpp/pull/35989) CUDA: use strided batched GEMM for MUL_MAT broadcast across dim 3
- [#34832](https://github.com/ggml-org/llama.cpp/pull/34832) sycl: overlap K/V staging with compute in the DPAS decode FA kernel
- [#34121](https://github.com/ggml-org/llama.cpp/pull/34121) vulkan: implement mmvq for iq2_xxs, iq2_xs, iq2_s, iq3_xxs, iq3_s and iq4_nl
- [#35865](https://github.com/ggml-org/llama.cpp/pull/35865) SYCL: copy same-device tensors with a plain memcpy
- [#35201](https://github.com/ggml-org/llama.cpp/pull/35201) sycl: decode IQ4_NL/IQ4_XS codes with bit logic instead of a table

#### 🐛 New Issues
- [#36037](https://github.com/ggml-org/llama.cpp/issues/36037) Eval bug: CUDA: Xid 13 / illegal memory access in launch_fattn<128, 1, 8, __half2, __half2> (f16/f16 KV) on sm_89 with nemotron_h_moe `bug-unconfirmed` 💬3
- [#36078](https://github.com/ggml-org/llama.cpp/issues/36078) Misc. bug: llama-server streaming tool-call diff throws HTTP 500 "Invalid diff: now finding less tool calls!" (Previous 1 -> Current 0) 💬1
- [#36057](https://github.com/ggml-org/llama.cpp/issues/36057) Misc. bug: server: response_format null bypasses the default --json-schema 💬1
- [#36033](https://github.com/ggml-org/llama.cpp/issues/36033) Misc. bug: llama-server is not looking for stop strings whenever the generated text ends in half a character 💬1
- [#36092](https://github.com/ggml-org/llama.cpp/issues/36092) Eval bug: SYCL graph recording aborts in FLASH_ATTN_EXT with oneMKL on Arc 140T `bug-unconfirmed`
- [#36091](https://github.com/ggml-org/llama.cpp/issues/36091) Feature Request: enable CI for the HGGC backend `enhancement`
- [#36082](https://github.com/ggml-org/llama.cpp/issues/36082) Misc. bug: llama-server aborts when loading an mmproj that doesn't fit in VRAM. `bug-unconfirmed`
- [#36077](https://github.com/ggml-org/llama.cpp/issues/36077) Vulkan backend: device lost wedges the server permanently — /health stays 200, every completion returns 500; needs graceful invalidation or backend re-init `bug-unconfirmed`
- [#36076](https://github.com/ggml-org/llama.cpp/issues/36076) Eval bug: --swa-full with RAM prompt cache silently changes output `bug-unconfirmed`
- [#36020](https://github.com/ggml-org/llama.cpp/issues/36020) Feature: expand scalar M-RoPE text positions for embedding rows too
- [#36065](https://github.com/ggml-org/llama.cpp/issues/36065) jinja : capitalize and title filters reset state at string part boundaries
- [#36063](https://github.com/ggml-org/llama.cpp/issues/36063) imatrix: cannot collect stats for Muse-Glimmer gated-attention tensors (attn_gate) - no i-quant possible for this arch
- [#36051](https://github.com/ggml-org/llama.cpp/issues/36051) Eval bug: Muse Glimmer 1.5 30B + DFlash-2 drafter kills the server with CUDA illegal memory access on large prompts (74K–190K tokens) — mid-prefill on official Windows builds b13714/b13723 and on local Linux builds, 0/40 faults with the drafter off
- [#36045](https://github.com/ggml-org/llama.cpp/issues/36045) Improvement: Reduce grammar reliance for tool calling and simplify JSON schema support
- [#36029](https://github.com/ggml-org/llama.cpp/issues/36029) Feature Request: Support for neuphonic/neutts-mini-1 `enhancement`
- [#36027](https://github.com/ggml-org/llama.cpp/issues/36027) Misc. bug: JSON schema count keywords overflow on narrowing and accept contradictory ranges
- [#36019](https://github.com/ggml-org/llama.cpp/issues/36019) Misc. bug: llama-finetune crashes on CPU with OpenELM `bug-unconfirmed`

#### 🔒 Closed Issues
- [#29418](https://github.com/ggml-org/llama.cpp/issues/29418) [Vulkan] GGML_ASSERT(neq0 == HSK) failed in ggml-vulkan.cpp during speculative draft decoding (MTP) with tensor split
- [#28867](https://github.com/ggml-org/llama.cpp/issues/28867) Eval bug: gfx1201 head-size-256 WMMA FA dispatch threshold too low — ~20% speculative-decoding regression since #28102
- [#30250](https://github.com/ggml-org/llama.cpp/issues/30250) Misc. bug: Incorrect free VRAM causes spill into shared memory on AMD GPU on Windows
- [#29727](https://github.com/ggml-org/llama.cpp/issues/29727) Misc. bug: Receives tool list, but says zero tools
- [#31780](https://github.com/ggml-org/llama.cpp/issues/31780) Eval bug: Nemotron Labs Dory model not supported with llama.cpp
- [#35537](https://github.com/ggml-org/llama.cpp/issues/35537) Misc. bug: [SYCL] several ops abort or return wrong values on non-contiguous inputs
- [#31879](https://github.com/ggml-org/llama.cpp/issues/31879) Misc. bug: convert_lora_to_gguf.py ignores use_rslora, so rsLoRA adapters run sqrt(r) times too weak
- [#35969](https://github.com/ggml-org/llama.cpp/issues/35969) json-schema-to-grammar: `STRING_FORMAT_RULES["date"]` accepts impossible calendar dates (`"2025-02-30"`, `"2025-02-31"`, `"2025-04-31"`)
- [#35944](https://github.com/ggml-org/llama.cpp/issues/35944) json-schema: $ref returns immediately and silently drops Draft 2019-09/2020-12 sibling keywords
- [#31999](https://github.com/ggml-org/llama.cpp/issues/31999) Eval bug: [server/agent-ui] Reasoning/content split flips mid-stream when thinking contains literal think tokens
- [#32141](https://github.com/ggml-org/llama.cpp/issues/32141) Misc. bug: backend sampling ignores min_keep and drops all tokens with min_p = 1
- [#32198](https://github.com/ggml-org/llama.cpp/issues/32198) Eval bug: Hexagon MUL_MAT_ID returns inf or wrong values when activations or results exceed the fp16 range
- [#35968](https://github.com/ggml-org/llama.cpp/issues/35968) json-schema: `type: "number"` silently ignores `minimum`, `maximum`, `exclusiveMinimum`, and `exclusiveMaximum`
- [#32869](https://github.com/ggml-org/llama.cpp/issues/32869) Misc. bug: json-schema-to-grammar does not escape property names in character classes when additionalProperties is set
- [#35942](https://github.com/ggml-org/llama.cpp/issues/35942) json-schema-to-grammar: _not_strings() allows unescaped control characters and invalid escapes in additionalProperties keys (invalid JSON)
- [#35988](https://github.com/ggml-org/llama.cpp/issues/35988) Misc. bug: JSON schema grammar refuses a key when it is in the beginning of a listed key
- [#35879](https://github.com/ggml-org/llama.cpp/issues/35879) server : get_reuse rejects the live state for SWA prompts shorter than n_swa
- [#35999](https://github.com/ggml-org/llama.cpp/issues/35999) Compile bug: OpenCL does not build with GGML_OPENCL_USE_ADRENO_KERNELS=OFF

### Ollama (`ollama/ollama`)

**Stars:** 191,644 · **Open issues:** 5,400 · **Last push:** <1h ago

On December 28, 2026, there were no new releases for Ollama, but several key improvements were merged. Notably, pull requests #20985 and #20958 enhance user experience by ensuring UTF-8 characters are preserved in live shell outputs and by detailing every action taken during the `ollama run -x` command respectively. Additionally, #20949 introduces a new `/metrics` endpoint to the server, which will aid in monitoring performance. Among the newly reported issues, #20983 highlights a problem with the Go SDK where a value passed by reference is improperly encoded, leading to rejection by ChatRequest. Overall, the day appeared to focus on iterative enhancements and the resolution of existing functionality rather than major overhauls.

#### ✅ Merged PRs
- [#20985](https://github.com/ollama/ollama/pull/20985) agent/tools: keep UTF-8 characters intact in live shell output
- [#20959](https://github.com/ollama/ollama/pull/20959) cmd: show context use and make answers less crowded in ollama run -x
- [#20949](https://github.com/ollama/ollama/pull/20949) server: add /metrics
- [#20958](https://github.com/ollama/ollama/pull/20958) cmd: list every step in ollama run -x
- [#20919](https://github.com/ollama/ollama/pull/20919) cmd: design updates for the ollama run -x terminal
- [#20913](https://github.com/ollama/ollama/pull/20913) agent: allow ordinary edits in Ask and prompt before loading project skills
- [#19910](https://github.com/ollama/ollama/pull/19910) mlxrunner/tokenizer: apply Prepend normalizers, including inside a Sequence

#### 🐛 New Issues
- [#20983](https://github.com/ollama/ollama/issues/20983) Go SDK: ThinkValue passed by value encodes as an object that ChatRequest rejects `bug` 💬1
- [#20982](https://github.com/ollama/ollama/issues/20982) muse-glimmer: current date at the top of the prompt invalidates the prompt cache at midnight 💬1
- [#20961](https://github.com/ollama/ollama/issues/20961) Freed VRAM isn't seen while another model is loaded, so a model that fits evicts a keep_alive -1 model 💬1
- [#20965](https://github.com/ollama/ollama/issues/20965) [InferHunt] Glimmer drops namespaced tool calls at implicit assistant message boundaries under concurrent use `bug`
- [#20962](https://github.com/ollama/ollama/issues/20962) LFM2 parser: escape sequences in quoted tool-call arguments are not decoded (\n arrives as backslash + n)
- [#20957](https://github.com/ollama/ollama/issues/20957) DeepSeek V4.1 parser repeatedly copies and rescans streamed tool calls

#### 🔒 Closed Issues
- [#3144](https://github.com/ollama/ollama/issues/3144) add /metrics endpoint
- [#20769](https://github.com/ollama/ollama/issues/20769) mlxrunner/tokenizer: BPE encode spends most of its time hashing strings

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,253 · **Open issues:** 6,554 · **Last push:** <1h ago

On December 28, 2026, there were no new releases for LiteLLM, but significant merged pull requests included the simplification of the roles API (PR #60076) and enhancements to the middle component protocol with user permissions (PR #61296). Fixes also focused on improving various functionalities, such as ensuring the compact history carries assistant content parts correctly (PR #62004) and addressing issues with UTF-8 configuration on Windows (PR #61997). A noteworthy new issue was reported regarding prompt compression misinterpreting tool results, leading to incorrect context retention (Issue #61880). Overall, the day involved routine updates with continued emphasis on bug fixes and feature enhancements.

#### ✅ Merged PRs
- [#60076](https://github.com/BerriAI/litellm/pull/60076) refactor(roles): simplify the roles API before it opens up
- [#61947](https://github.com/BerriAI/litellm/pull/61947) test(gateway): isolate the Messages outage test from worker settings
- [#61296](https://github.com/BerriAI/litellm/pull/61296) feat(mcp): let a user's MCP servers add to their team's with mcp_user_permissions_mode
- [#62010](https://github.com/BerriAI/litellm/pull/62010) feat(model-catalog): read the bedrock_supports_converse_tool_max_items_above_10000 cost map field
- [#62004](https://github.com/BerriAI/litellm/pull/62004) fix(router): compact history that carries assistant content parts
- [#61997](https://github.com/BerriAI/litellm/pull/61997) fix(proxy): load a UTF-8 config.yaml that starts with a byte order mark on Windows
- [#62006](https://github.com/BerriAI/litellm/pull/62006) fix(oidc): start a new Google metadata fetch when the last one already finished
- [#60093](https://github.com/BerriAI/litellm/pull/60093) feat(roles): make the built-in roles templates
- [#61686](https://github.com/BerriAI/litellm/pull/61686) fix(discovery): match cloud agents that are set up only as models
- [#61999](https://github.com/BerriAI/litellm/pull/61999) fix(router): answer auto-router requests when a wildcard deployment serves an unmapped model
- [#60707](https://github.com/BerriAI/litellm/pull/60707) fix(streaming): keep provider fields on the final usage chunk
- [#62000](https://github.com/BerriAI/litellm/pull/62000) fix(router): match per-request provider-prefixed fallback keys to bare model groups
- [#61502](https://github.com/BerriAI/litellm/pull/61502) fix(router): keep response-cache hits out of latency-based routing's latency and usage
- [#60696](https://github.com/BerriAI/litellm/pull/60696) fix(proxy): open spend log details for request IDs that contain slashes
- [#61714](https://github.com/BerriAI/litellm/pull/61714) fix(websearch_interception): answer a Bedrock web search turn that reaches max_agentic_loops
- [#61914](https://github.com/BerriAI/litellm/pull/61914) fix(spend): keep one team member spend counter across a rolling upgrade when the team id has a colon
- [#61912](https://github.com/BerriAI/litellm/pull/61912) fix(otel): keep the caller's Langfuse tags when litellm makes an extra model call
- [#61910](https://github.com/BerriAI/litellm/pull/61910) fix(mcp): keep the session when one tool refuses a token the upstream still accepts
- [#61884](https://github.com/BerriAI/litellm/pull/61884) fix(otel): keep token percentiles from the token histogram within 2x of the real value
- [#61919](https://github.com/BerriAI/litellm/pull/61919) fix(vertex_ai): transcribe recordings over 30 minutes in full when keywords are set
- [#61887](https://github.com/BerriAI/litellm/pull/61887) fix(langsmith): send traces logged during an upload right after it instead of on the next timer
- [#61928](https://github.com/BerriAI/litellm/pull/61928) fix(proxy): save role changes for accounts a custom SSO handler mapped
- [#61885](https://github.com/BerriAI/litellm/pull/61885) fix(datadog): stop losing LLM Observability records when an app logs from several event loops
- [#61916](https://github.com/BerriAI/litellm/pull/61916) fix(proxy): keep repeated unfiltered spend reports fast
- [#61915](https://github.com/BerriAI/litellm/pull/61915) fix(proxy): show and copy a model's own key instead of its saved credential's reference
- [#61907](https://github.com/BerriAI/litellm/pull/61907) fix(proxy): list users with only custom tags in the per-user user agent table
- [#61906](https://github.com/BerriAI/litellm/pull/61906) fix(auth): let a proxy admin back in when their JWT claims a team that can't be created
- [#61904](https://github.com/BerriAI/litellm/pull/61904) fix(streaming): log time to first token at the first stream of a request, not at a later tool round or fallback continuation
- [#61902](https://github.com/BerriAI/litellm/pull/61902) fix(mcp): keep the GitHub client and sign-in when a catalog server moves
- [#61900](https://github.com/BerriAI/litellm/pull/61900) fix(router): try an OCR fallback listed by deployment ID when a chat catch-all exists
- [#61898](https://github.com/BerriAI/litellm/pull/61898) fix(anthropic): answer /v1/messages again when a deployment saves a chat-format named tool choice
- [#61896](https://github.com/BerriAI/litellm/pull/61896) fix(mcp): let a Zoom client ID saved without a secret sign in again
- [#61894](https://github.com/BerriAI/litellm/pull/61894) fix(openrouter): answer thinking=false again on deployments that set their own reasoning effort
- [#61893](https://github.com/BerriAI/litellm/pull/61893) fix(caching): serve a cached reply over 1 MB from Redis for as long as memory used to
- [#61892](https://github.com/BerriAI/litellm/pull/61892) fix(bedrock): keep count_tokens from freezing the worker while it fetches beta settings
- [#61889](https://github.com/BerriAI/litellm/pull/61889) fix(caching): bring repeated large embedding batches back to their old speed on sync cache hits
- [#61883](https://github.com/BerriAI/litellm/pull/61883) fix(logging): log SDK requests that carry an OTEL parent span to Helicone and PromptLayer again
- [#61881](https://github.com/BerriAI/litellm/pull/61881) fix(terraform): stop rewriting every budgeted member on the first apply after a provider upgrade
- [#60753](https://github.com/BerriAI/litellm/pull/60753) fix(azure): honor max_retries for text to speech
- [#61992](https://github.com/BerriAI/litellm/pull/61992) docs(readme): use the new LiteLLM logo in the hero image
- [#61981](https://github.com/BerriAI/litellm/pull/61981) fix(responses): send an uploaded audio reference in a tool output to the model on the chat completions bridge
- [#61987](https://github.com/BerriAI/litellm/pull/61987) test(router_rust): stop three sync first output deadline tests failing when a CI worker stalls
- [#61983](https://github.com/BerriAI/litellm/pull/61983) fix(router): bill every retry of a failed streamed /v1/messages context window fallback
- [#61963](https://github.com/BerriAI/litellm/pull/61963) fix(otel): stop set_attributes failing on non-message input entries
- [#61979](https://github.com/BerriAI/litellm/pull/61979) fix(datadog): stop sync streaming from freezing and paused event loops from losing LLM Observability records
- [#61978](https://github.com/BerriAI/litellm/pull/61978) fix(gemini): keep each search citation on its own sentence when a reply has several cited parts
- [#61971](https://github.com/BerriAI/litellm/pull/61971) fix(responses): answer a follow-up to a cached silent_model answer instead of a 400
- [#61972](https://github.com/BerriAI/litellm/pull/61972) fix(responses): a chat moved from Opus 4.6 to Claude 5.6 returns 200 after a hosted MCP tool is dropped then listed again
- [#61973](https://github.com/BerriAI/litellm/pull/61973) fix(proxy): save the provider's role change for a custom SSO handler account matched by email
- [#61529](https://github.com/BerriAI/litellm/pull/61529) feat(opencode): add the OpenCode Console provider and forward the caller's session
- [#61969](https://github.com/BerriAI/litellm/pull/61969) fix(guardrails): scan category keywords once and keep escaped line breaks around masked values
- [#61974](https://github.com/BerriAI/litellm/pull/61974) fix(cli): keep lite copilot answering when a model's output cap is as large as its context window
- [#61968](https://github.com/BerriAI/litellm/pull/61968) fix(langsmith): upload the trace that completes a batch when a follow-up upload sent part of it early
- [#61965](https://github.com/BerriAI/litellm/pull/61965) fix(helm): show port-forward commands only for enabled components
- [#61967](https://github.com/BerriAI/litellm/pull/61967) fix(compression): keep search result source links and later user notes
- [#61841](https://github.com/BerriAI/litellm/pull/61841) fix(cost-map): add missing Perplexity models, correct a Cohere embedding price, and mark Bedrock image and video input
- [#61909](https://github.com/BerriAI/litellm/pull/61909) fix(token_counter): stop counting replayed reasoning items the provider never receives
- [#61925](https://github.com/BerriAI/litellm/pull/61925) fix(mcp): return an older client's first tool list in 60 s again when one server hangs
- [#61908](https://github.com/BerriAI/litellm/pull/61908) fix(harness): have OpenCode 2 agents ask in their reply instead of guessing
- [#61895](https://github.com/BerriAI/litellm/pull/61895) fix(otel): show real token counts for image edits and streamed image generation
- [#61903](https://github.com/BerriAI/litellm/pull/61903) fix(spend-logs): log and charge pass-through requests whose metadata has a non-object error_information
- [#61888](https://github.com/BerriAI/litellm/pull/61888) fix(proxy): list an openai/* wildcard's models when its provider field is blank
- [#61886](https://github.com/BerriAI/litellm/pull/61886) fix(guardrails): save a content filter redaction tag made of asterisks
- [#61890](https://github.com/BerriAI/litellm/pull/61890) fix(ui): show a failed MCP tool call's stored reply in the Logs JSON view

#### 🐛 New Issues
- [#61880](https://github.com/BerriAI/litellm/issues/61880) [Bug]: prompt compression treats a tool_result as the user's request on /v1/messages, so it keeps the wrong context and can cut the real request `llm translation` `domain:llm-translation` `priority:p2` `lift:small` 💬4
- [#61949](https://github.com/BerriAI/litellm/issues/61949) [Bug]: Sync @timeout leaks loop thread on exception and diverges from async per-call timeout handling `domain:sdk` `priority:p2` `lift:small` 💬2
- [#61985](https://github.com/BerriAI/litellm/issues/61985) [Bug]: Zero per-key model_rpm_limit / model_tpm_limit is treated as unlimited in parallel_request_limiter `priority:p2` `lift:small` `domain:spend-budgets` 💬1
- [#61932](https://github.com/BerriAI/litellm/issues/61932) [Bug]: Helm suggests port-forward commands for disabled components `priority:p2` `lift:small` `domain:platform` 💬1
- [#62012](https://github.com/BerriAI/litellm/issues/62012) [Bug]: azure/ Grok cost bills reasoning tokens in place of completion tokens `llm translation`
- [#61958](https://github.com/BerriAI/litellm/issues/61958) [Feature]: Add RunAIAPI provider pricing from public /pricing.json feed `llm translation` `claude code` `priority:p3` `lift:small`
- [#61905](https://github.com/BerriAI/litellm/issues/61905) Add MartLLM provider pricing from public /v1/models feed `llm translation` `priority:p3` `domain:spend-budgets`

#### 🔒 Closed Issues
- [#51933](https://github.com/BerriAI/litellm/issues/51933) [Bug]:
- [#53944](https://github.com/BerriAI/litellm/issues/53944) [Bug]: async oidc/google api_key retried right after a metadata failure reuses the failed fetch
- [#59701](https://github.com/BerriAI/litellm/issues/59701) [Bug]: ModelNotMappedError in litellm/utils.py
- [#53493](https://github.com/BerriAI/litellm/issues/53493) [Bug]: Spend log details return 404 for request IDs containing slashes, even when URL-encoded
- [#60103](https://github.com/BerriAI/litellm/issues/60103) fix(router): per-request provider-prefixed fallback keys never match bare model groups
- [#61584](https://github.com/BerriAI/litellm/issues/61584) [Bug]: websearch_interception on Bedrock returns an empty answer when a turn reaches max_agentic_loops
- [#60100](https://github.com/BerriAI/litellm/issues/60100) fix(router): Anthropic stream ignores context_window_fallback when num_retries=0
- [#61224](https://github.com/BerriAI/litellm/issues/61224) [Bug]: latency-based-routing records response-cache hits as near-zero latency samples
- [#61932](https://github.com/BerriAI/litellm/issues/61932) [Bug]: Helm suggests port-forward commands for disabled components

### Unsloth (`unslothai/unsloth`)

**Stars:** 85,477 · **Open issues:** 1,114 · **Last push:** <1h ago

On December 28, 2026, Unsloth did not see any new releases; however, several noteworthy pull requests were merged, enhancing the Studio and addressing various bugs. Key updates include the ability to edit any opened picture in place, improvements to the MiniMax-M3 tool calls, and implementation of an optional daily, weekly, or monthly token limit. Significant bug fixes involved stopping out-of-memory issues during QLoRA training on NVIDIA and enhancing video model API requests to prevent internal errors. Among new issues, a notable concern has been raised regarding the "Disk" card showing incorrect disk space on the Bazzite Linux system, which may require prompt attention.

#### ✅ Merged PRs
- [#26402](https://github.com/unslothai/unsloth/pull/26402) Studio images: edit any opened picture in place
- [#18505](https://github.com/unslothai/unsloth/pull/18505) Studio: heal MiniMax-M3 tool calls that llama-server's parser misses
- [#23039](https://github.com/unslothai/unsloth/pull/23039) Keep Dia and T5 model padding during RL rollouts
- [#21386](https://github.com/unslothai/unsloth/pull/21386) Studio: retry a Vulkan warmup crash at half the context Studio picked
- [#27396](https://github.com/unslothai/unsloth/pull/27396) Studio: optional daily, weekly or monthly token limit
- [#27607](https://github.com/unslothai/unsloth/pull/27607) Studio tests: the test of Studio's own hints runs on Windows after other tests too
- [#27605](https://github.com/unslothai/unsloth/pull/27605) Tests: the core tests that abort or are red on main pass again
- [#27572](https://github.com/unslothai/unsloth/pull/27572) Studio: a LoRA that one picture request brings no longer becomes the default for everybody else
- [#27602](https://github.com/unslothai/unsloth/pull/27602) Studio API: asking for a video model by its maker's name no longer ends in an internal error
- [#27580](https://github.com/unslothai/unsloth/pull/27580) Studio: a Qwen-Image-Edit below 1024 px keeps the photo in place
- [#25905](https://github.com/unslothai/unsloth/pull/25905) Studio video: make video on a Chat only install, cloud video, a queue, and settings saved in clips
- [#27599](https://github.com/unslothai/unsloth/pull/27599) Studio UI test: a sign-out redirect no longer fails the multi-account check
- [#27603](https://github.com/unslothai/unsloth/pull/27603) Studio tests: three checks that fail by chance or on wording, and a more even split of the backend jobs
- [#18548](https://github.com/unslothai/unsloth/pull/18548) Studio: network firewall for web tools, Python and Terminal
- [#23427](https://github.com/unslothai/unsloth/pull/23427) [Bug] Gemma-2: stop QLoRA training running out of memory around step 500 on NVIDIA
- [#27591](https://github.com/unslothai/unsloth/pull/27591) Studio: move the sd.cpp pin to the December 27 build (no more white Z-Image pictures, sharper photo edits)
- [#23863](https://github.com/unslothai/unsloth/pull/23863) [Bug] Unsloth Studio: hide "Continue with custom code" for models it can't load, instead of offering a button that always fails
- [#23075](https://github.com/unslothai/unsloth/pull/23075) [Bug] Unsloth Studio (Windows): an AMD-only host with an old nvidia-smi.exe runs it on every GPU inventory poll
- [#27592](https://github.com/unslothai/unsloth/pull/27592) Studio: without PyTorch, Upscale with FLUX.3 klein keeps the picture
- [#27562](https://github.com/unslothai/unsloth/pull/27562) Studio: XLabs and Kontext LoRAs for FLUX.1 work on the native engine, and one it cannot use is refused
- [#25888](https://github.com/unslothai/unsloth/pull/25888) Studio: remember Always allow for built-in tools after a restart
- [#23073](https://github.com/unslothai/unsloth/pull/23073) [Bug] AMD: pick the cross-entropy block size per GPU, so hosts mixing RDNA and CDNA/GCN cards don't launch an invalid kernel
- [#23483](https://github.com/unslothai/unsloth/pull/23483) [Bug] AMD: Unsloth Studio / Desktop offers Strata on AMD GPUs it has no build for (gfx90c APU), then can't assign a GPU
- [#25418](https://github.com/unslothai/unsloth/pull/25418) Studio: fetch the PWA manifest with credentials behind an auth proxy
- [#20225](https://github.com/unslothai/unsloth/pull/20225) Studio accounts: owner-set per-account permissions for MCP, training and export
- [#27077](https://github.com/unslothai/unsloth/pull/27077) Tests: the 8-bit AdamW resume test expects the second moment floor
- [#23048](https://github.com/unslothai/unsloth/pull/23048) [Bug] Unsloth Studio: make Data Recipes image rows wait for the render queue, so they stop timing out (3 of 4 lost in a test)
- [#25243](https://github.com/unslothai/unsloth/pull/25243) [Bug] Unsloth Studio: a vision GGUF that keeps its mmproj in a sibling vendor folder refuses images after a reload (invalid_value)
- [#20464](https://github.com/unslothai/unsloth/pull/20464) [Bug] Installer: keep working CUDA torch when UNSLOTH_FORCE_ROCM_TORCH=1 and the only AMD part is an integrated GPU
- [#24462](https://github.com/unslothai/unsloth/pull/24462) Studio: let the Working... glint settle after one sweep
- [#22356](https://github.com/unslothai/unsloth/pull/22356) [Bug] Unsloth Studio video: show Restyle as unavailable when its engine is CPU-only or won't start, instead of "ready" then failing
- [#19134](https://github.com/unslothai/unsloth/pull/19134) unsloth eval: --compare-base scores a LoRA adapter against its base model
- [#20035](https://github.com/unslothai/unsloth/pull/20035) Studio: sign in from a trusted forward-auth proxy header (Remote-User)
- [#18023](https://github.com/unslothai/unsloth/pull/18023) [Bug] Unsloth Studio / Desktop: add Delete for exported single-quant GGUFs in the model picker, so they don't sit on disk forever
- [#27186](https://github.com/unslothai/unsloth/pull/27186) Studio on Windows: images and videos no longer crash on a PC with two different AMD cards
- [#27528](https://github.com/unslothai/unsloth/pull/27528) Studio: MiniMax-H3 GGUF video on Ryzen AI Max PCs with 24 to 48 GB of RAM
- [#25244](https://github.com/unslothai/unsloth/pull/25244) Unsloth Studio: read a long chat's history once when it opens, not twice
- [#23721](https://github.com/unslothai/unsloth/pull/23721) [Bug] AMD NPU: show NPU load right after a Windows boot, instead of a blank monitor for the first minute
- [#23862](https://github.com/unslothai/unsloth/pull/23862) [Bug] Unsloth Studio: let the OpenAI-compatible API and chat's image/video tools switch to a downloaded FLUX.2-klein, Z-Image or Wan model, instead of refusing it as not downloaded
- [#18102](https://github.com/unslothai/unsloth/pull/18102) Studio: clearer Cancel and Hide controls on the model load toast
- [#27584](https://github.com/unslothai/unsloth/pull/27584) Studio: long tables in a chat no longer freeze the page, and replies take less work to draw
- [#18176](https://github.com/unslothai/unsloth/pull/18176) Studio: keep the registered OAuth client when an MCP server asks to sign in again
- [#25397](https://github.com/unslothai/unsloth/pull/25397) [Bug] AMD: Unsloth Studio still hands Strata the integrated GPU on Windows when one discrete card is visible
- [#21914](https://github.com/unslothai/unsloth/pull/21914) Studio: project instructions from a file, with project variables
- [#27573](https://github.com/unslothai/unsloth/pull/27573) GRPO on several GPUs with FSDP2 works when you train new tokens
- [#27571](https://github.com/unslothai/unsloth/pull/27571) Several GPUs: calling evaluate() before train() no longer gives every GPU different weights
- [#27577](https://github.com/unslothai/unsloth/pull/27577) Studio: a shorter Qwen4 context set by hand reads prompts 1.3x faster on 12 GB NVIDIA cards
- [#27582](https://github.com/unslothai/unsloth/pull/27582) Studio: a saved API key stays with its server when you change the address of a connection
- [#27576](https://github.com/unslothai/unsloth/pull/27576) Studio: without PyTorch, Transform, Inpaint and Upscale run the right number of steps, and the photo counts again
- [#27534](https://github.com/unslothai/unsloth/pull/27534) Studio: after a model switch the first Z-Image picture comes 1.8 s sooner, and a seed keeps giving the same picture
- [#27586](https://github.com/unslothai/unsloth/pull/27586) Studio: Qwen4 UD-IQ3_XXS with a shorter context set by hand reads prompts 1.05 to 1.14x faster on 16 GB RTX 40 cards
- [#27581](https://github.com/unslothai/unsloth/pull/27581) Studio: Qwen4 UD-IQ3_XXS reads prompts 4 to 7% faster on 12 GB RTX 40 cards
- [#27569](https://github.com/unslothai/unsloth/pull/27569) Studio: LoRA jobs that train together no longer lose small updates to rounding
- [#27575](https://github.com/unslothai/unsloth/pull/27575) load_in_fp8: training a second time in the same session no longer stops with "Couldn't swap Linear.weight"
- [#27574](https://github.com/unslothai/unsloth/pull/27574) DPO and KTO with layers on disk start with less RAM: the reference key reads one layer at a time
- [#27554](https://github.com/unslothai/unsloth/pull/27554) Studio: another LoRA on a loaded MiniMax-H3 video model without loading it again
- [#27579](https://github.com/unslothai/unsloth/pull/27579) Studio: a Tesla T4 keeps more memory free while Qwen4 reads long prompts
- [#27563](https://github.com/unslothai/unsloth/pull/27563) GGUF training with offloaded layers: up to 8% shorter steps, each layer is unpacked once per pass
- [#27472](https://github.com/unslothai/unsloth/pull/27472) Studio: Qwen4 UD-Q4_K_XL reads prompts up to 1.3x faster on 12 GB NVIDIA cards with 11.0 to 11.4 GB free
- [#27560](https://github.com/unslothai/unsloth/pull/27560) KTO trains a model that Unsloth did not load when gradient checkpointing is off
- [#27568](https://github.com/unslothai/unsloth/pull/27568) Studio: ask the model sooner after a message is sent
- [#27536](https://github.com/unslothai/unsloth/pull/27536) QAT with LoRA trains with the output head that is saved, and steps are 26% faster
- [#27570](https://github.com/unslothai/unsloth/pull/27570) Studio: with 8-bit K/V on an RTX 4090 Qwen4 reads prompts 1.2x faster and leaves more video memory free
- [#27564](https://github.com/unslothai/unsloth/pull/27564) DPO and KTO: precomputed reference scores also work on several GPUs with a dataset in memory
- [#27453](https://github.com/unslothai/unsloth/pull/27453) Studio: Llama 3.1, 3.2 and 3.3 can use Python and the terminal with transformers and MLX, as they already do as GGUF
- [#27449](https://github.com/unslothai/unsloth/pull/27449) Studio: Qwen4 UD-Q4_K_XL on a 12 GB RTX 50 card is up to 1.37x faster again after a chat that filled its context
- [#27545](https://github.com/unslothai/unsloth/pull/27545) Radeon: short training rows ask the card they are on, not card 0
- [#27558](https://github.com/unslothai/unsloth/pull/27558) Studio: Qwen4 edits and copies text about 1.35x faster on RTX 30 and RTX 40 cards with 24 GB
- [#27567](https://github.com/unslothai/unsloth/pull/27567) Studio: LoRA jobs that train together no longer stop at the start on GeForce cards
- [#27522](https://github.com/unslothai/unsloth/pull/27522) Studio: a request to load a picture model is answered about 3 s sooner
- [#27552](https://github.com/unslothai/unsloth/pull/27552) merge_and_unload keeps a small LoRA on GGUF models
- [#27531](https://github.com/unslothai/unsloth/pull/27531) Studio: typing a value that applies anyway keeps Auto's launch (threads, load mode, drafter options)
- [#27549](https://github.com/unslothai/unsloth/pull/27549) CI: the installer tests no longer fail on the new GOLD test
- [#27497](https://github.com/unslothai/unsloth/pull/27497) Studio: taking a LoRA out no longer leaves a second copy of the image model in RAM
- [#27561](https://github.com/unslothai/unsloth/pull/27561) Windows: a PyTorch that Smart App Control refuses is reported after one round of tries, not after 5 minutes
- [#27551](https://github.com/unslothai/unsloth/pull/27551) FSDP2: GRPO with a KL term trains all LoRA layers again
- [#27557](https://github.com/unslothai/unsloth/pull/27557) Studio on Strix Halo: Inkling 2 plans 35 GiB less work memory at its full context
- [#27556](https://github.com/unslothai/unsloth/pull/27556) GRPO on several GPUs no longer keeps a second set of LoRA gradient buffers
- [#27461](https://github.com/unslothai/unsloth/pull/27461) Studio: a FLUX.3 edit above and below 1024 px keeps the untouched part of the photo in place
- [#27553](https://github.com/unslothai/unsloth/pull/27553) merge_and_unload on MXFP4 models: a second LoRA no longer brings the first weights back
- [#27512](https://github.com/unslothai/unsloth/pull/27512) Studio: FLUX.2 and FLUX.3 pictures no longer depend on how full an RTX 30 card is at the end of a render
- [#27532](https://github.com/unslothai/unsloth/pull/27532) Studio chat: a picture is shown when it is drawn, not after the chat model is loaded again
- [#27547](https://github.com/unslothai/unsloth/pull/27547) Studio: picking 8-bit K/V no longer costs Qwen4 its default launch on a 16 GB RTX 50, nor context on many other cards
- [#27548](https://github.com/unslothai/unsloth/pull/27548) Windows: a PyTorch 2.15+ that Smart App Control refuses is tried again, and the error names the file
- [#27496](https://github.com/unslothai/unsloth/pull/27496) Studio: Wan 2.2 14B GGUF videos render in about a quarter less time on Ryzen AI Max
- [#27530](https://github.com/unslothai/unsloth/pull/27530) DPO and KTO with stored reference scores need several GB less RAM to start
- [#27538](https://github.com/unslothai/unsloth/pull/27538) GRPO: UNSLOTH_GRPO_ZERO_VARIANCE_EXCLUDE also leaves out groups with fewer than two scored answers
- [#27544](https://github.com/unslothai/unsloth/pull/27544) Radeon R9700 and RX 9070: 4-bit training keeps small LoRA updates also beside a Ryzen processor's own graphics
- [#27526](https://github.com/unslothai/unsloth/pull/27526) Tensor parallel: DFT, QAT distillation, GKD and GOLD losses have the right size with every Transformers and accelerate
- [#27542](https://github.com/unslothai/unsloth/pull/27542) Studio on DGX Spark: with little free RAM Gemma-4 writes 2.6 to 11 times as fast, because its chat memory grows with the chat
- [#27546](https://github.com/unslothai/unsloth/pull/27546) Studio: Qwen4 UD-Q4_K_XL writes another 1.07x faster on 12 GB RTX 30 cards behind PCIe 3.0 x16
- [#27480](https://github.com/unslothai/unsloth/pull/27480) Backend CI: spread the test files evenly over the six jobs
- [#27540](https://github.com/unslothai/unsloth/pull/27540) Tests: the CPU rest job no longer runs out of memory halfway
- [#27539](https://github.com/unslothai/unsloth/pull/27539) Studio on DGX Spark: Qwen4 reads long prompts 7% faster, with a micro-batch of 4,096
- [#27520](https://github.com/unslothai/unsloth/pull/27520) Studio: Qwen4 UD-Q4_K_XL reads prompts up to 1.4x faster (PCIe 3.0) and writes 1.03 to 1.12x faster on 12 GB RTX 30 cards
- [#27529](https://github.com/unslothai/unsloth/pull/27529) Radeon: GGUF models read prompts up to 7 times faster, and a small LoRA counts there too
- [#27504](https://github.com/unslothai/unsloth/pull/27504) Studio: without PyTorch, a picture model that fits a Vulkan card stays there between pictures
- [#27537](https://github.com/unslothai/unsloth/pull/27537) FP8 and FP4 uploads and Studio exports need much less free disk
- [#27533](https://github.com/unslothai/unsloth/pull/27533) Studio tests: rounding noise no longer fails the tiny video decoder checks
- [#27516](https://github.com/unslothai/unsloth/pull/27516) RLOO and GRPO after DPO or KTO in one session: the KL penalty uses the base model again
- [#27535](https://github.com/unslothai/unsloth/pull/27535) 4-bit models train up to 19% faster on the Radeon R9700, and small LoRA updates are no longer rounded away
- [#27524](https://github.com/unslothai/unsloth/pull/27524) Exports after a generate with offload_layers read whole layers
- [#27506](https://github.com/unslothai/unsloth/pull/27506) Studio: Skip or a queued message no longer makes the model read the whole chat again
- [#27477](https://github.com/unslothai/unsloth/pull/27477) Studio: apply every layer of a LoRA on the native engine for FLUX.2, Z-Image and Qwen-Image-2.1
- [#27481](https://github.com/unslothai/unsloth/pull/27481) Studio: a FLUX.1 Kontext edit keeps the photo in place, and you can choose the size
- [#27482](https://github.com/unslothai/unsloth/pull/27482) Studio API: find LTX-2.3 and LTX-2.5 videos by their makers' names, and read the size of a replaced GGUF again
- [#27527](https://github.com/unslothai/unsloth/pull/27527) Studio on Windows: Qwen4 UD-IQ3_XXS reads prompts 1.5x and writes 1.2x faster on a 12 GB RTX 50 card with 32 GB of RAM
- [#27523](https://github.com/unslothai/unsloth/pull/27523) Studio tests: a paused CI machine no longer fails the login and descriptor checks
- [#27515](https://github.com/unslothai/unsloth/pull/27515) DPO and KTO train new tokens again when only their rows are trained and the model has its own output head
- [#27501](https://github.com/unslothai/unsloth/pull/27501) Studio: Qwen4 keeps room for long prompts on Radeon cards with 8 to 12 GB (ROCm, Linux) and drafts there
- [#27458](https://github.com/unslothai/unsloth/pull/27458) Studio chat: several pictures in one reply load the image model once, not once per picture
- [#27514](https://github.com/unslothai/unsloth/pull/27514) Studio: a smaller micro-batch set by hand no longer costs context
- [#27499](https://github.com/unslothai/unsloth/pull/27499) Studio on Linux: Qwen4 loses less writing speed when another program takes graphics memory after the load
- [#27517](https://github.com/unslothai/unsloth/pull/27517) Saving a packed GGUF model in 16 bits needs up to 0.5 GB less GPU memory
- [#27513](https://github.com/unslothai/unsloth/pull/27513) load_in_fp8 works with DeepSeek-V4, Falcon and Llama 4
- [#27460](https://github.com/unslothai/unsloth/pull/27460) Studio: the second NVIDIA card keeps rendering pictures after you change the LoRA
- [#27505](https://github.com/unslothai/unsloth/pull/27505) Qwen3 distillation on several GPUs: loss and gradients are no longer divided by the number of GPUs
- [#27508](https://github.com/unslothai/unsloth/pull/27508) GOLD distillation: loss and gradients no longer depend on the number of gradient accumulation steps
- [#27454](https://github.com/unslothai/unsloth/pull/27454) Studio: the same seed gives the same picture again after a LoRA was used and taken out
- [#27518](https://github.com/unslothai/unsloth/pull/27518) Studio tests: Auto's own batch typed by hand gets the longer Qwen4 context too
- [#27509](https://github.com/unslothai/unsloth/pull/27509) Studio on RTX Spark: Qwen3.6 reads long prompts 24 to 25% faster, with a micro-batch of 4,096
- [#27498](https://github.com/unslothai/unsloth/pull/27498) Studio: Muse Glimmer 1.5 30B writes about 1.4 times as fast on an RTX 3090 with pictures, or with one or two parallel chats
- [#27459](https://github.com/unslothai/unsloth/pull/27459) DGX Spark: files in the page cache no longer push a model off the GPU or stop its load
- [#27507](https://github.com/unslothai/unsloth/pull/27507) Studio: a load with --cache-ram auto no longer stops with an error
- [#27493](https://github.com/unslothai/unsloth/pull/27493) Tests: the DPO picture test no longer needs another test to run first
- [#27500](https://github.com/unslothai/unsloth/pull/27500) Studio: Qwen4 UD-Q4_K_XL reads prompts about 1.2x faster on an RTX 4090 that also drives a desktop
- [#27488](https://github.com/unslothai/unsloth/pull/27488) Studio: tuning the drafter by hand no longer costs Auto's context or the drafter
- [#27486](https://github.com/unslothai/unsloth/pull/27486) Studio on RTX Spark: Qwen4 reads long prompts 16 to 17% faster, with a micro-batch of 4,096
- [#27487](https://github.com/unslothai/unsloth/pull/27487) Mac: read the bf16 answer and the memory size from the GPU, also when MLX defaults to the CPU
- [#27437](https://github.com/unslothai/unsloth/pull/27437) Studio: Wan 2.2 GGUF videos render faster on Ryzen AI Max, with INT8 multiplies
- [#27490](https://github.com/unslothai/unsloth/pull/27490) 4-bit weights stored as bf16 (FSDP2): a small LoRA is no longer rounded away
- [#27489](https://github.com/unslothai/unsloth/pull/27489) Studio: Qwen3.5 chats park in RAM on NVIDIA under Linux instead of being read again
- [#27466](https://github.com/unslothai/unsloth/pull/27466) Studio: a long chat just over 75% of the window is not read again from its start
- [#27451](https://github.com/unslothai/unsloth/pull/27451) Studio on Windows: Qwen4 gets four times the context and faster prompts on 12 GB RTX 50 cards, and 1.15x faster prompts on 16 GB cards with a desktop
- [#27425](https://github.com/unslothai/unsloth/pull/27425) Studio chat: say that a picture could not be made instead of asking for it again and again
- [#27470](https://github.com/unslothai/unsloth/pull/27470) Studio: the browser agent can take screenshots while the Windows app is minimised or in the tray
- [#27422](https://github.com/unslothai/unsloth/pull/27422) Studio: a new Qwen4 chat no longer waits for the last one to be saved (24 GB NVIDIA, Linux)
- [#27483](https://github.com/unslothai/unsloth/pull/27483) Studio tests: accept the new WSL memory check and image files requested in any order
- [#27429](https://github.com/unslothai/unsloth/pull/27429) Studio: another LoRA on an INT8 image model no longer loads the model again when it fits
- [#27476](https://github.com/unslothai/unsloth/pull/27476) Studio: typing Auto's own batch or micro-batch no longer costs prompt speed, the drafter or context
- [#27432](https://github.com/unslothai/unsloth/pull/27432) Studio on Windows with an RTX 50 card: a LoRA that changes more layers no longer loads an FP8 model again
- [#27419](https://github.com/unslothai/unsloth/pull/27419) NemoChonk with a LoRA on its experts writes faster: only the experts in use are read
- [#27479](https://github.com/unslothai/unsloth/pull/27479) Studio tests: follow the extra plans of Auto's own launch, and count only this thread's collections
- [#27485](https://github.com/unslothai/unsloth/pull/27485) Studio tests: the graphics card settle test collects the same names in every worker
- [#27446](https://github.com/unslothai/unsloth/pull/27446) Studio: cancelling the export of a GGUF LoRA frees the disk again (one 16-bit model)
- [#27478](https://github.com/unslothai/unsloth/pull/27478) offload_layers: generate is fast again after a batch of prompts
- [#27475](https://github.com/unslothai/unsloth/pull/27475) Studio: typing --spec-draft-ngl auto no longer turns off the faster DFlash launch of Muse Glimmer (RTX 3090)
- [#27406](https://github.com/unslothai/unsloth/pull/27406) Studio: Qwen-Image-Edit makes a phone photo at the model's own size, and you can choose the size
- [#27456](https://github.com/unslothai/unsloth/pull/27456) Studio: with Vulkan on a GPU that shares the PC's memory, a model takes no more than RAM and Windows can give
- [#27462](https://github.com/unslothai/unsloth/pull/27462) Studio tests: follow kept pictures, the preview upload helper and parked Qwen4 chats
- [#27474](https://github.com/unslothai/unsloth/pull/27474) Tests: the decode read test always uses the same random model
- [#27469](https://github.com/unslothai/unsloth/pull/27469) Studio: Qwen4 UD-Q4_K_XL writes 12% faster on a 16 GB RTX 50 behind PCIe 4 x8
- [#27471](https://github.com/unslothai/unsloth/pull/27471) Studio: Qwen4-35B-A3B IQ3 writes faster on PCs with a 16 GB NVIDIA card and little RAM
- [#27423](https://github.com/unslothai/unsloth/pull/27423) Studio on Linux: a picture model loads about 1.7 s sooner while another program uses the graphics card
- [#27464](https://github.com/unslothai/unsloth/pull/27464) Studio: Qwen4 drafts on 8 and 10 GB Radeon cards with Vulkan and keeps room for a full context
- [#27463](https://github.com/unslothai/unsloth/pull/27463) Gemma 4 E4B DPO on a free T4 is 7 to 15% faster
- [#27385](https://github.com/unslothai/unsloth/pull/27385) Studio: big image and video models load and close faster on Linux with an NVIDIA card (faster locked RAM)
- [#27457](https://github.com/unslothai/unsloth/pull/27457) Studio: restart llama-server without recorded CUDA graphs after the GPU stopped answering
- [#27441](https://github.com/unslothai/unsloth/pull/27441) Qwen3 distillation: gradient accumulation counts every answer token once
- [#27443](https://github.com/unslothai/unsloth/pull/27443) The first 16-bit export of gpt-oss no longer runs out of disk because of a copy for later exports
- [#27438](https://github.com/unslothai/unsloth/pull/27438) Studio: settings equal to Auto's keep its launch with --offline, two slots, DFlash and on the CPU
- [#27444](https://github.com/unslothai/unsloth/pull/27444) Studio: a typed prompt cache size no longer turns chat parking off
- [#27445](https://github.com/unslothai/unsloth/pull/27445) Studio tests: the media tools test accepts the picture editing tool
- [#27428](https://github.com/unslothai/unsloth/pull/27428) GGUF models with a LoRA use the whole LoRA in evaluation and when they write answers, also early in training
- [#27393](https://github.com/unslothai/unsloth/pull/27393) Studio: on Ryzen AI Max with ROCm, Wan videos decode in half the time and LTX videos in two thirds
- [#27433](https://github.com/unslothai/unsloth/pull/27433) Studio: a recovered reply shows its time without opening the chat again
- [#27431](https://github.com/unslothai/unsloth/pull/27431) offload_layers = "auto" moves as many layers as system RAM holds instead of none
- [#27440](https://github.com/unslothai/unsloth/pull/27440) Studio tests: the speed limit test times the download, not the start of the worker
- [#26921](https://github.com/unslothai/unsloth/pull/26921) Studio: correct the Windows multi-GPU P8 warning, offer the llama.cpp wait-fill keep-alive when present
- [#27390](https://github.com/unslothai/unsloth/pull/27390) Studio: Qwen4 reads long prompts 12 to 38% faster on RTX 50 cards with 12 or 16 GB
- [#27420](https://github.com/unslothai/unsloth/pull/27420) Studio: Qwen4 chats park in RAM on NVIDIA under Linux instead of being read again
- [#27398](https://github.com/unslothai/unsloth/pull/27398) A second model in the same session no longer inherits the settings of the first
- [#27430](https://github.com/unslothai/unsloth/pull/27430) Tests: fix the 21 red tests on main and four fragile files
- [#27405](https://github.com/unslothai/unsloth/pull/27405) Saving a GGUF LoRA to 16 bits in Studio needs disk space for one model, not two
- [#25904](https://github.com/unslothai/unsloth/pull/25904) Studio images: run on another computer, a model list that updates itself, and starter cards
- [#27397](https://github.com/unslothai/unsloth/pull/27397) Studio: a FLUX.3 edit keeps the untouched part of a 4:3 photo in place
- [#27436](https://github.com/unslothai/unsloth/pull/27436) Studio tests: the auto-load tests know the reasoning effort functions
- [#27421](https://github.com/unslothai/unsloth/pull/27421) Studio: Muse Glimmer writes faster with DFlash and leaves more video memory free (RTX 3090, Linux)
- [#25903](https://github.com/unslothai/unsloth/pull/25903) Studio images: cloud image models, native editing with live preview, a large painter and edit history
- [#27416](https://github.com/unslothai/unsloth/pull/27416) Studio: training turns phone photos upright, as inference does
- [#17732](https://github.com/unslothai/unsloth/pull/17732) Desktop: take the CPU rendering path under Auto on Intel xe-only Linux hosts (#17722)
- [#27410](https://github.com/unslothai/unsloth/pull/27410) Studio chat: Gemma and gpt-oss no longer read the whole chat again after a picture
- [#27371](https://github.com/unslothai/unsloth/pull/27371) Studio: the Video page refuses a LoRA it cannot use before it downloads the model
- [#27424](https://github.com/unslothai/unsloth/pull/27424) Studio: off-screen code blocks keep the right height after Word wrap or code font size changes (Linux app)
- [#27181](https://github.com/unslothai/unsloth/pull/27181) Studio: saving a memory no longer makes other chats re-read their whole prompt
- [#26893](https://github.com/unslothai/unsloth/pull/26893) Studio on Windows: large MoE models leave room for other programs on a Radeon card
- [#27417](https://github.com/unslothai/unsloth/pull/27417) Saving a GGUF LoRA to 16 bits needs up to 3 GB less RAM when little RAM is free
- [#27413](https://github.com/unslothai/unsloth/pull/27413) Merging a LoRA straight into a GGUF checks the free disk space first
- [#27414](https://github.com/unslothai/unsloth/pull/27414) DPO on text with Qwen3-VL, Ministral 3 and Qwen3.5 is 1.4 to 1.7x faster: a shared prompt is read once
- [#27418](https://github.com/unslothai/unsloth/pull/27418) Studio: let Claude and OpenAI compact their own chats, off by default
- [#27404](https://github.com/unslothai/unsloth/pull/27404) RX 9060 XT: GGUF models with their own output head train faster, the head is unpacked with the kernel
- [#27366](https://github.com/unslothai/unsloth/pull/27366) Studio chat: find FLUX.3 Image Klein and other models that download from an Unsloth repo
- [#27412](https://github.com/unslothai/unsloth/pull/27412) Radeon: packed rows of Transformers' attention train with Unsloth's kernels, up to 10 times faster
- [#27407](https://github.com/unslothai/unsloth/pull/27407) Studio: a paused chat says that it waits for memory
- [#27352](https://github.com/unslothai/unsloth/pull/27352) Studio: the FLUX NVFP4 files from Black Forest Labs load instead of being refused
- [#27380](https://github.com/unslothai/unsloth/pull/27380) Studio: tell the browser agent when Google Search shows only a fallback page
- [#27326](https://github.com/unslothai/unsloth/pull/27326) Studio: a LoRA no longer pushes an image model off the graphics card on 8 to 16 GB cards
- [#27408](https://github.com/unslothai/unsloth/pull/27408) Studio CI: the upload tests get uvicorn, and the FLUX.3 status test no longer depends on test order
- [#27402](https://github.com/unslothai/unsloth/pull/27402) offload_layers = "auto" leaves enough room for training packed GGUFs, and more on Windows
- [#27388](https://github.com/unslothai/unsloth/pull/27388) Studio: a reasoning effort you picked stays when a model is loaded
- [#27401](https://github.com/unslothai/unsloth/pull/27401) Studio: on an RTX Spark under Windows, Auto leaves more memory free for the server itself
- [#27085](https://github.com/unslothai/unsloth/pull/27085) fast_qk_norm_rope: keep large finite rows instead of returning zeros
- [#27415](https://github.com/unslothai/unsloth/pull/27415) Studio tests: two launch tests know the switch for pictures from RAM
- [#27095](https://github.com/unslothai/unsloth/pull/27095) fused_add_rms_layernorm: keep large finite rows instead of returning zeros
- [#27078](https://github.com/unslothai/unsloth/pull/27078) fast_layernorm: keep large finite rows instead of returning zeros
- [#27210](https://github.com/unslothai/unsloth/pull/27210) Studio: let a stopped GGUF training run resume
- [#27411](https://github.com/unslothai/unsloth/pull/27411) Radeon R9700 and RX 9070: NemoChonk trains 10 to 28% faster with the fused steps of NVIDIA cards
- [#27235](https://github.com/unslothai/unsloth/pull/27235) Studio: another LoRA on a loaded single-file FP8 or INT8 image model no longer loads the model again
- [#27389](https://github.com/unslothai/unsloth/pull/27389) Studio: chats with a custom server survive a dropped connection, broken text and unanswered tool calls
- [#27392](https://github.com/unslothai/unsloth/pull/27392) Studio: Qwen4 UD-Q4_K_XL reads prompts 7 to 16% faster on a 16 GB Radeon RX 9070 or RX 9070 XT
- [#27045](https://github.com/unslothai/unsloth/pull/27045) Studio: keep unsent files when New chat is opened again
- [#27395](https://github.com/unslothai/unsloth/pull/27395) Studio: the next message goes on from a long run with every reasoning effort
- [#27309](https://github.com/unslothai/unsloth/pull/27309) Studio: Balanced memory mode renders video clips that its text encoder kept off the card (Wan2.2 5B on 12 GB)
- [#27383](https://github.com/unslothai/unsloth/pull/27383) Studio: ControlNet, LoRA files and Music 3 load fast on a DGX Spark
- [#27319](https://github.com/unslothai/unsloth/pull/27319) Studio: fall back to writable home/var mount for Disk card on read-only Linux root
- [#27368](https://github.com/unslothai/unsloth/pull/27368) Studio: a deleted or ended temporary chat leaves nothing of its prompts in memory
- [#27177](https://github.com/unslothai/unsloth/pull/27177) Studio desktop: fix browser tabs failing with "a webview with label ... already exists"
- [#27350](https://github.com/unslothai/unsloth/pull/27350) Studio: closing an image or video model runs one garbage collection instead of up to three
- [#27349](https://github.com/unslothai/unsloth/pull/27349) Studio: loading a model in a container is no longer refused for memory that is still free
- [#27355](https://github.com/unslothai/unsloth/pull/27355) Studio: pictures on 8 to 16 GB cards are answered in seconds, not after half a minute
- [#26334](https://github.com/unslothai/unsloth/pull/26334) Studio: test Side chat model picker refresh on open
- [#27391](https://github.com/unslothai/unsloth/pull/27391) Studio tests: image download checks follow files that download together
- [#27369](https://github.com/unslothai/unsloth/pull/27369) Keep the copy of the worker rule for datasets in step with unsloth_zoo
- [#27083](https://github.com/unslothai/unsloth/pull/27083) Studio: load Qwen4 on Strata when an API request switches models
- [#27386](https://github.com/unslothai/unsloth/pull/27386) Studio: tidy the auto-compact slider and Compact button
- [#27387](https://github.com/unslothai/unsloth/pull/27387) Studio chat: closing the window no longer leaves a reply waiting for permission
- [#27384](https://github.com/unslothai/unsloth/pull/27384) Studio CI: LoRA tests accept the new inference mode call, and the pinned chat check installs uvicorn
- [#27346](https://github.com/unslothai/unsloth/pull/27346) Studio: the message after a long tool run goes on where the run stopped
- [#27046](https://github.com/unslothai/unsloth/pull/27046) Studio: keep what was typed into a page from chat
- [#26011](https://github.com/unslothai/unsloth/pull/26011) Studio: keep the Side Chat model picker independent
- [#27203](https://github.com/unslothai/unsloth/pull/27203) Studio: keep relative links working on vue-router sites in the browser panel
- [#27331](https://github.com/unslothai/unsloth/pull/27331) Studio: use the second NVIDIA card for INT8 image models that need a copy there
- [#27374](https://github.com/unslothai/unsloth/pull/27374) Studio tests: the keyboard test of the approval card matches the card again
- [#27382](https://github.com/unslothai/unsloth/pull/27382) Studio: a 12 GB card with nothing else on it keeps the 65,536 tokens of Qwen4
- [#27341](https://github.com/unslothai/unsloth/pull/27341) Studio: the first text picture after an edit no longer waits for a recompile
- [#27358](https://github.com/unslothai/unsloth/pull/27358) Studio: Qwen4 UD-Q4_K_XL reads long prompts another 13 to 21% faster on 16 GB RTX 40 cards
- [#27364](https://github.com/unslothai/unsloth/pull/27364) Studio: install the audio runtime when Windows briefly refuses the new files
- [#27372](https://github.com/unslothai/unsloth/pull/27372) Radeon: GGUF models with their own output head train faster, the head is unpacked with the kernel
- [#27370](https://github.com/unslothai/unsloth/pull/27370) Saving Qwen4 GGUF models to 16 bits needs half the free disk space
- [#27379](https://github.com/unslothai/unsloth/pull/27379) Shorter comments in new Studio backend files
- [#27378](https://github.com/unslothai/unsloth/pull/27378) Shorter comments in new frontend files
- [#27377](https://github.com/unslothai/unsloth/pull/27377) Shorter comments in four new test files
- [#27367](https://github.com/unslothai/unsloth/pull/27367) Studio tests: follow the Delete menu, the project folder and the downloads that run together
- [#27335](https://github.com/unslothai/unsloth/pull/27335) Studio: with a LoRA, FLUX.1 INT8 draws faster on cards that cannot hold the whole model
- [#27359](https://github.com/unslothai/unsloth/pull/27359) CI: warn when a change puts a file over the comment limit
- [#27353](https://github.com/unslothai/unsloth/pull/27353) Studio: Qwen4 on 12 and 16 GB Radeon cards keeps room for long prompts
- [#27329](https://github.com/unslothai/unsloth/pull/27329) Studio: image LoRA training starts in 27 s instead of 1 to 2 minutes on a DGX Spark
- [#27333](https://github.com/unslothai/unsloth/pull/27333) Studio: after Stop, an edit gives its memory back and the whole image model returns to the graphics card
- [#27360](https://github.com/unslothai/unsloth/pull/27360) Studio: the files of an image, video or audio model download together
- [#27035](https://github.com/unslothai/unsloth/pull/27035) Studio: an hf download folder no longer hides a model's other sizes
- [#27361](https://github.com/unslothai/unsloth/pull/27361) Tests: sign-out runs off the event loop, and a pin may sit on a minimum version
- [#27362](https://github.com/unslothai/unsloth/pull/27362) Studio: an extra argument that repeats Auto's own value keeps Auto's launch
- [#27302](https://github.com/unslothai/unsloth/pull/27302) Studio on Windows: pictures no longer slow down when a chat model answers on the same NVIDIA card
- [#26580](https://github.com/unslothai/unsloth/pull/26580) Compressed exports keep vision and audio towers in 16 bits
- [#27303](https://github.com/unslothai/unsloth/pull/27303) Studio: speed LoRAs for Qwen-Image-2.1, Krea-2 and FLUX.2 that also change norms or biases load
- [#27356](https://github.com/unslothai/unsloth/pull/27356) Studio: an example of a tool call in a provider's reply is not run
- [#26115](https://github.com/unslothai/unsloth/pull/26115) Studio: let agents use connected apps
- [#27343](https://github.com/unslothai/unsloth/pull/27343) Studio: a code call that only repeats one written in a page, a file or a message needs your yes
- [#27052](https://github.com/unslothai/unsloth/pull/27052) Studio: Request edits beside a chat changes the marked file
- [#25501](https://github.com/unslothai/unsloth/pull/25501) Studio: show sent messages formatted when the formatted preview is on
- [#27325](https://github.com/unslothai/unsloth/pull/27325) Studio on Linux: Ryzen AI PCs hear that a GGUF picture model does not fit before its download, not after
- [#27354](https://github.com/unslothai/unsloth/pull/27354) Studio tests: keep the swap row out of the Live monitor geometry check
- [#25513](https://github.com/unslothai/unsloth/pull/25513) Studio: Model hub menus say why a quant cannot be deleted instead of hiding Delete
- [#25947](https://github.com/unslothai/unsloth/pull/25947) Studio: NPU downloads show in the downloads panel and can be cancelled there
- [#27334](https://github.com/unslothai/unsloth/pull/27334) Studio: check audio file URLs as Windows opens them
- [#27322](https://github.com/unslothai/unsloth/pull/27322) Studio: the first edit after loading a model no longer waits while the model is copied to RAM
- [#27314](https://github.com/unslothai/unsloth/pull/27314) Studio: Load again reads a text encoder file that was replaced on disk
- [#26664](https://github.com/unslothai/unsloth/pull/26664) Studio: reloading or ejecting a model frees the slot of a stuck chat
- [#27332](https://github.com/unslothai/unsloth/pull/27332) Studio: image models stay in a Radeon chip's own memory, so Windows and Linux keep more RAM free
- [#27342](https://github.com/unslothai/unsloth/pull/27342) Studio: slim the document search and citation code from #25774
- [#27336](https://github.com/unslothai/unsloth/pull/27336) Studio: the checks before a terminal command let an ordinary loop run and stay quick on long words
- [#27345](https://github.com/unslothai/unsloth/pull/27345) import unsloth no longer stops when a recent vLLM is installed next to Transformers 4.57
- [#27328](https://github.com/unslothai/unsloth/pull/27328) Studio: FP8 LoRA training on a DGX Spark no longer learns from wrong numbers
- [#27330](https://github.com/unslothai/unsloth/pull/27330) Studio: a text encoder that comes back for each prompt loads fast on a DGX Spark
- [#27347](https://github.com/unslothai/unsloth/pull/27347) Comments in three test files fit the per-file limit
- [#27348](https://github.com/unslothai/unsloth/pull/27348) Shorter comments in two Studio files
- [#27306](https://github.com/unslothai/unsloth/pull/27306) Studio: our FLUX.3 klein INT8 and FP8 files load from a folder under any file name
- [#27340](https://github.com/unslothai/unsloth/pull/27340) Shorter tool descriptions for the Unsloth Studio MCP server and Unreal, and fewer comments
- [#27304](https://github.com/unslothai/unsloth/pull/27304) Studio: INT8 image and video models use the stored kernel choices again instead of timing the kernels once more
- [#26895](https://github.com/unslothai/unsloth/pull/26895) Studio chat: offer image LoRAs again when Create image swaps the model in or uses MCP
- [#27301](https://github.com/unslothai/unsloth/pull/27301) Studio: applying a LoRA in a container with little memory no longer ends the server
- [#27337](https://github.com/unslothai/unsloth/pull/27337) Comments in six more test files fit the per-file limit
- [#27338](https://github.com/unslothai/unsloth/pull/27338) Shorter comments in two new frontend files
- [#22127](https://github.com/unslothai/unsloth/pull/22127) Attention: run head dims xformers cannot take (not a multiple of 8) on SDPA
- [#27305](https://github.com/unslothai/unsloth/pull/27305) Studio: the checks before a terminal command judge what bash runs
- [#27297](https://github.com/unslothai/unsloth/pull/27297) Studio: a LoRA on FLUX.1 uses the hosted INT8 file instead of downloading the full 23.8 GB model
- [#27311](https://github.com/unslothai/unsloth/pull/27311) Studio: its own reminders are not kept as the user's words after a compaction
- [#27323](https://github.com/unslothai/unsloth/pull/27323) Studio: audio runtime installer messages arrive as UTF-8, and two backend tests no longer depend on timing
- [#27327](https://github.com/unslothai/unsloth/pull/27327) Studio: the drafter set by hand to Auto's own choice gives Auto's launch
- [#27312](https://github.com/unslothai/unsloth/pull/27312) Studio: after a compaction, later questions in Chinese and Japanese find what was said before
- [#27310](https://github.com/unslothai/unsloth/pull/27310) Studio: a list of tool calls written as plain text becomes one card
- [#25794](https://github.com/unslothai/unsloth/pull/25794) Studio: back up and restore chats, files and settings
- [#27298](https://github.com/unslothai/unsloth/pull/27298) NemoChonk: a small LoRA on the experts is no longer rounded away
- [#26049](https://github.com/unslothai/unsloth/pull/26049) Installers: Repair can upgrade PyTorch again when the installer picked a PyPI mirror
- [#27324](https://github.com/unslothai/unsloth/pull/27324) Windows: Smart App Control no longer stops Data Recipes, and speech no longer fails when PyAV is refused
- [#27321](https://github.com/unslothai/unsloth/pull/27321) RTX Spark: the first switch from a chat model to a voice model no longer fails
- [#27320](https://github.com/unslothai/unsloth/pull/27320) Mixture-of-experts models write several answers at once faster: each routed expert is read once
- [#27296](https://github.com/unslothai/unsloth/pull/27296) OLMo 3 needs 12 to 52% less time per training step: fast sliding window attention in compiled layers
- [#27293](https://github.com/unslothai/unsloth/pull/27293) Studio: Gemma-4-12B gets 10 to 15% more context on 12 GB cards
- [#27318](https://github.com/unslothai/unsloth/pull/27318) Comments in seven test files fit the per-file limit
- [#26677](https://github.com/unslothai/unsloth/pull/26677) DoRA on GPT-2: gradient checkpointing no longer stops with a CheckpointError
- [#25407](https://github.com/unslothai/unsloth/pull/25407) Unsloth: Sign in to GitHub from the Git panel
- [#27315](https://github.com/unslothai/unsloth/pull/27315) Studio: simplify chat draft storage and share composer test setup
- [#27282](https://github.com/unslothai/unsloth/pull/27282) Studio: Pika H3 Flex runs its makers' six steps, and a LoRA repo gives the file that fits the loaded model
- [#25793](https://github.com/unslothai/unsloth/pull/25793) Studio: add web search and proxy settings, signed-in devices, and a message delete confirmation
- [#27313](https://github.com/unslothai/unsloth/pull/27313) Studio: Gemma-4-26B with one long chat on a 24 GB Vulkan card keeps more memory free
- [#22211](https://github.com/unslothai/unsloth/pull/22211) get_peft_model: mirror PEFT 0.22's pre_classifier in the repeat-call check (sequence classification)
- [#27008](https://github.com/unslothai/unsloth/pull/27008) Studio: a search model that hangs no longer stops the chat for good
- [#25882](https://github.com/unslothai/unsloth/pull/25882) Tests: a Mac without bitsandbytes or triton no longer fails tests on unsloth_zoo's stand-ins
- [#27274](https://github.com/unslothai/unsloth/pull/27274) Studio: Load again leaves a slower fallback of the image or video model
- [#27308](https://github.com/unslothai/unsloth/pull/27308) Studio on the RTX Spark: Inkling 2 no longer writes slower while another long chat is open
- [#27307](https://github.com/unslothai/unsloth/pull/27307) Qwen4 loads up to 21 seconds faster: its tokenizer is converted once instead of twice per load
- [#27044](https://github.com/unslothai/unsloth/pull/27044) Studio: smaller audio downloads on NVIDIA and AMD cards, and ROCm for AMD Linux without Vulkan
- [#27273](https://github.com/unslothai/unsloth/pull/27273) Studio tests: streamed test models have a weight outside their blocks
- [#27267](https://github.com/unslothai/unsloth/pull/27267) Studio: several pictures in one request are drawn one after another on a Mac (FLUX.2 klein, Qwen-Image-2.1-Turbo)
- [#27292](https://github.com/unslothai/unsloth/pull/27292) Chat smoke check: the answers no longer depend on today's date
- [#27268](https://github.com/unslothai/unsloth/pull/27268) Parallel training: average the replicas' gradients once per optimizer step
- [#27291](https://github.com/unslothai/unsloth/pull/27291) NemoChonk: generate runs the fused steps of training, 6% less time per token
- [#27300](https://github.com/unslothai/unsloth/pull/27300) Studio: parallel slots set by hand are kept
- [#23615](https://github.com/unslothai/unsloth/pull/23615) Studio: the names of attached files and the rules of a very long message stay after a compaction
- [#27299](https://github.com/unslothai/unsloth/pull/27299) Comments in four new test files fit the per-file limit
- [#27247](https://github.com/unslothai/unsloth/pull/27247) Studio: a refused picture or video request suggests only what then works, and Stop leaves no tracebacks in the log
- [#27278](https://github.com/unslothai/unsloth/pull/27278) Studio: a DGX Spark shows its first MiniMax-H3-Image picture in 22 to 43 s instead of over 5 minutes
- [#27275](https://github.com/unslothai/unsloth/pull/27275) Installer tests CI: list three files that the Studio path helpers import
- [#27290](https://github.com/unslothai/unsloth/pull/27290) Studio: Max Tokens at "Max" keeps a transformers reply inside the context window
- [#26063](https://github.com/unslothai/unsloth/pull/26063) Studio refactor: prepare audio training data in one loop
- [#27259](https://github.com/unslothai/unsloth/pull/27259) Context parallel on Qwen3.8-Flash: name the Transformers version it needs
- [#27240](https://github.com/unslothai/unsloth/pull/27240) Studio on Linux: Ryzen AI PCs hear that a video model does not fit before its download, not after
- [#27284](https://github.com/unslothai/unsloth/pull/27284) Studio tests: three backend tests that fail without a fault of the pull request
- [#27172](https://github.com/unslothai/unsloth/pull/27172) Studio: speed LoRAs for Wan videos load (Wan 2.2 5B Turbo, FastWan, CausVid, AccVid, lightx2v)

#### 🐛 New Issues
- [#27316](https://github.com/unslothai/unsloth/issues/27316) [Bug] [Studio Bug] System "Disk" card shows 0.04 GB / 100% full on immutable Linux (Bazzite) `feature request` `bug` 💬3
- [#27295](https://github.com/unslothai/unsloth/issues/27295) 增加参数 【--moe-cache-fit 】，模型运算会暴增 `feature request` 💬2
- [#27373](https://github.com/unslothai/unsloth/issues/27373) [Feature] NemoChonk-Flash-422B-A24B-Preview: Unsloth UD Dynamic GGUFs and native ternary (T3_2 / U9_2 / U27_1) support in Studio `feature request` 💬1
- [#27585](https://github.com/unslothai/unsloth/issues/27585) [Feature] Batch Update Models `feature request`
- [#27399](https://github.com/unslothai/unsloth/issues/27399) [Feature] Studio: Add native NanoGPT provider connection with per-model reasoning support `feature request` 💬1
- [#27448](https://github.com/unslothai/unsloth/issues/27448) [Small change] Dictation: Add Czech to Dictation language dropdown & support local STT model paths `feature request` `bug` 💬1
- [#27594](https://github.com/unslothai/unsloth/issues/27594) Tests: test_every_whole_model_export_is_guarded fails on main since #26994
- [#27550](https://github.com/unslothai/unsloth/issues/27550) [Bug] SGlang version locked `feature request` `bug`
- [#27559](https://github.com/unslothai/unsloth/issues/27559) [Feature]Windows ARM64 binery `feature request`
- [#27484](https://github.com/unslothai/unsloth/issues/27484) [Bug] Core and Studio declare Apache-2.0 in generated Hub model cards without a publisher choice
- [#27519](https://github.com/unslothai/unsloth/issues/27519) [Bug] offload_layers disk tier fails on NemoChonk (MXFP4 experts): "found a layer only partly spilled to disk"
- [#27510](https://github.com/unslothai/unsloth/issues/27510) [Feature] Stop MCP tool search from suggesting unrelated tools; return an honest no-match
- [#27502](https://github.com/unslothai/unsloth/issues/27502) [Feature] Tell the model which MCP servers are usable in this chat and why another one is absent
- [#27494](https://github.com/unslothai/unsloth/issues/27494) [Feature] Give the model authoritative project metadata: registered name, managed storage, working directory and checkpoint
- [#27491](https://github.com/unslothai/unsloth/issues/27491) [Feature] Skill catalog: rank skill descriptions by relevance to the message, and let read_skill list enabled skills
- [#27442](https://github.com/unslothai/unsloth/issues/27442) [Bug] "Use as persona" creates duplicate persona entries and fails to update default persona `feature request` `bug`
- [#27409](https://github.com/unslothai/unsloth/issues/27409) [Feature] Studio: pass through llama.cpp prompt_progress JSON chunks on /v1/chat/completions when client sends return_progress: true
- [#27403](https://github.com/unslothai/unsloth/issues/27403) Unsloth Studio is on FlatPark (re #4380) — are you OK with it?
- [#27381](https://github.com/unslothai/unsloth/issues/27381) [Feature] Agent-Venus-35BA3B (Qwen4-35B-A3B finetune) `feature request`

#### 🔒 Closed Issues
- [#24761](https://github.com/unslothai/unsloth/issues/24761) [Bug] Unsloth Studio startup throws a warning about not having `mslk`
- [#27194](https://github.com/unslothai/unsloth/issues/27194) [Bug] Tool calling incorrectly selects JSON Schema branch with nested anyOf and additionalProperties
- [#24957](https://github.com/unslothai/unsloth/issues/24957) [Bug] Nvidia Nemotron Transcribe on API: prompt and diarization options are omitted
- [#21263](https://github.com/unslothai/unsloth/issues/21263) Studio vLLM and SGLang engines accept an EXL3 checkpoint, then fail after unloading the current model
- [#21262](https://github.com/unslothai/unsloth/issues/21262) Studio ExLlamaV3 engine accepts bitsandbytes, FP8 and compressed-tensors checkpoints, then fails after unloading the current model
- [#24575](https://github.com/unslothai/unsloth/issues/24575) [Feature] Studio: show a logo for models from custom OpenAI-compatible providers
- [#18209](https://github.com/unslothai/unsloth/issues/18209) [Feature] Loading skills from project directory
- [#19834](https://github.com/unslothai/unsloth/issues/19834) [Bug] Merging adapters led to worse performance than inference with adapters on the fly
- [#25040](https://github.com/unslothai/unsloth/issues/25040) [Feature] Expose model capabilities and reasoning levels in API
- [#23945](https://github.com/unslothai/unsloth/issues/23945) [Bug] Studio on Windows: shared GPU memory grows and repeated SDXL renders slow down on a 4 GB RTX 3050
- [#26964](https://github.com/unslothai/unsloth/issues/26964) [Bug] Fused residual RMSNorm returns all zeros for large finite BF16 and FP32 inputs
- [#27066](https://github.com/unslothai/unsloth/issues/27066) [Bug] fast_layernorm returns all zeros for large finite FP32 rows
- [#27067](https://github.com/unslothai/unsloth/issues/27067) [Bug] fast_qk_norm_rope returns an all-zero BF16 query with identity rotation
- [#24395](https://github.com/unslothai/unsloth/issues/24395) [Bug] unsloth-cli.py fails with "No module named 'triton'" before loading a model on CPU
- [#26683](https://github.com/unslothai/unsloth/issues/26683) With v0.1.942-beta I can't use large folder or with forbidden files - please add option or remove restriction
- [#25881](https://github.com/unslothai/unsloth/issues/25881) Tests error at setup on Apple Silicon: conftest's bitsandbytes reset calls the stub
- [#25401](https://github.com/unslothai/unsloth/issues/25401) Studio: PWA manifest needs credentialed fetch behind an authenticated reverse proxy
- [#24115](https://github.com/unslothai/unsloth/issues/24115) [Bug] Studio: computer use permanently fails with portal AccessDenied "Unable to open /proc/<pid>/root" after the first python/terminal tool call (PR_SET_DUMPABLE=0 hardening)
- [#25469](https://github.com/unslothai/unsloth/issues/25469) [Bug] Studio: one missing first image fails the whole vision dataset
- [#21260](https://github.com/unslothai/unsloth/issues/21260) save_pretrained raises TypeError when unsloth_zoo's bitsandbytes stub is installed

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,277 · **Open issues:** 469 · **Last push:** <1h ago

On December 28, 2026, there were no new releases for AIBrix; however, several important pull requests were merged. Notably, PR #4049 addressed a bug by adding the missing vmodelwarmup.kb.io ValidatingWebhook, while PR #3997 fixed an issue allowing KPA and APA to read Pod resource metrics. Additionally, PR #4032 introduced a feature that routes Gateway traffic to selected StormService role Services in the ModelRouter. Among the new issues reported, #4042 stands out, highlighting a bug where the Helm chart omits the vmodelwarmup.kb.io ValidatingWebhookConfiguration entry, indicating ongoing challenges with Helm configurations.

#### ✅ Merged PRs
- [#4049](https://github.com/vllm-project/aibrix/pull/4049) [Bug][Helm] Add missing vmodelwarmup.kb.io ValidatingWebhook
- [#3997](https://github.com/vllm-project/aibrix/pull/3997) [Bug] Allow KPA and APA to read Pod resource metrics
- [#4032](https://github.com/vllm-project/aibrix/pull/4032) [Feat] Route Gateway traffic to selected StormService role Services in ModelRouter

#### 🐛 New Issues
- [#4042](https://github.com/vllm-project/aibrix/issues/4042) [Bug] Helm chart omits vmodelwarmup.kb.io ValidatingWebhookConfiguration entry `kind/bug` `triage/accepted` `area/installation` 💬2
- [#4052](https://github.com/vllm-project/aibrix/issues/4052) [Bug] Runtime sidecar downloads a LoRA adapter twice when the controller retries a slow load `kind/bug` `area/runtime` 💬2
- [#4046](https://github.com/vllm-project/aibrix/issues/4046) [Feature]: Compare the prefix match the gateway expects with the tokens the engine reused `area/gateway` `kind/feature` 💬2
- [#4055](https://github.com/vllm-project/aibrix/issues/4055) [Bug][Gateway] SLO routing sends a queued request to a pod that is not Ready, and the request fails with 503 `kind/bug` `area/gateway` `area/testing` `area/website` 💬1
- [#4053](https://github.com/vllm-project/aibrix/issues/4053) [Bug] Gateway JSON error responses have an empty or text/plain Content-Type `kind/bug` `area/gateway` `triage/accepted` `bug` 💬1
- [#4051](https://github.com/vllm-project/aibrix/issues/4051) [Bug] Per-model HTTPRoutes are not covered by the gateway ext_proc policy `kind/bug` `area/gateway` 💬1
- [#4050](https://github.com/vllm-project/aibrix/issues/4050) [Bug] KV cache L2: with more TP ranks than KV heads, a rank's head ids name another head, so engines with different TP sizes load each other's KV `kind/bug` `area/kv-cache` 💬1
- [#4043](https://github.com/vllm-project/aibrix/issues/4043) [Bug] Helm chart omits /v1/videos* HTTPRoutes, ext_proc EnvoyExtensionPolicies, and EnvoyPatchPolicy pinning routes `kind/bug` `triage/accepted` `area/installation` 💬1
- [#4048](https://github.com/vllm-project/aibrix/issues/4048) [Perf] Measure Preble syncPodSet allocations when pod membership is unchanged `area/gateway` `kind/feature` 💬1
- [#4040](https://github.com/vllm-project/aibrix/issues/4040) [Bug] KV cache offloading connector: LoRA, multimodal and cache_salt requests share cache keys built from token ids alone; prompt-embeds requests raise TypeError `kind/bug` `area/kv-cache`

#### 🔒 Closed Issues
- [#4016](https://github.com/vllm-project/aibrix/issues/4016) [Bug] Concurrent requests all pass a user's TPM limit: tokens are charged only when each response completes
- [#3992](https://github.com/vllm-project/aibrix/issues/3992) [Bug] Controller RBAC does not grant metrics.k8s.io, so KPA/APA resource metrics are forbidden
- [#4042](https://github.com/vllm-project/aibrix/issues/4042) [Bug] Helm chart omits vmodelwarmup.kb.io ValidatingWebhookConfiguration entry

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,971 · **Open issues:** 946 · **Last push:** <1h ago

On December 28, 2026, there were no new releases for Semantic Router, but several important pull requests were merged, including documentation for the launch of MOBIUS-1 Flash and key bug fixes such as returning an empty array for empty vector store list pages, and addressing model pricing issues related to multi-factor cost ceilings. Among new issues, the bug regarding routing recipes escalating after a complaint (#10276) gained attention, as did the feature request to add tensor parallel inference to the model runtime (#10281). Other notable issues include a malfunction with the model runtime's device reporting and various bugs affecting the logging and status command functionality, which suggest ongoing challenges in stability and performance in the project. Overall, while it was primarily a routine maintenance day, the focus on improving routing behavior and performance capabilities highlighted important areas for further development.

#### ✅ Merged PRs
- [#10329](https://github.com/vllm-project/semantic-router/pull/10329) [Docs] Add the launch post of MOBIUS-1 Flash, the Loop Transformer that decides
- [#10044](https://github.com/vllm-project/semantic-router/pull/10044) [Bug] Return an empty array for empty vector store list pages
- [#10207](https://github.com/vllm-project/semantic-router/pull/10207) [Bug] Keep models priced at the multi_factor cost ceiling

#### 🐛 New Issues
- [#10276](https://github.com/vllm-project/semantic-router/issues/10276) [Bug] Routing recipes escalate again on the turn after a complaint `bug` `accepted` `in-progress` `wg/mom-routing` 💬5
- [#10281](https://github.com/vllm-project/semantic-router/issues/10281) [Feature] Add tensor parallel inference to the Semantic Router model runtime `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬4
- [#10235](https://github.com/vllm-project/semantic-router/issues/10235) [Bug] The Router drops the phase of assistant messages and refuses it in history `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#10326](https://github.com/vllm-project/semantic-router/issues/10326) [Bug] Model runtime: an unusable --device is retried for 75 s before the model reports failed `needs-acceptance` `wg/router-models-inference-runtime` 💬2
- [#10298](https://github.com/vllm-project/semantic-router/issues/10298) [Refactor] Share Fusion quorum failure decisions across buffered and streaming execution `enhancement` `accepted` `wg/mom-routing` 💬2
- [#10256](https://github.com/vllm-project/semantic-router/issues/10256) [Bug] The access log records 103 Early Hints as the response status `bug` `accepted` `wg/data-plane-networking` 💬2
- [#10258](https://github.com/vllm-project/semantic-router/issues/10258) [Bug] vllm-sr status --target kubernetes fails on Helm 4 `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#10266](https://github.com/vllm-project/semantic-router/issues/10266) [Bug] vllm-sr status, stop and serve hang forever when the container runtime stops answering `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬1
- [#10241](https://github.com/vllm-project/semantic-router/issues/10241) [Bug] Cached Qwen3.5 FP32 text rotary tables differ from the direct path on ARM64 at length 339 `bug` `accepted` `wg/router-models-inference-runtime` 💬1
- [#10267](https://github.com/vllm-project/semantic-router/issues/10267) [Bug] A classifier answer with no PII or jailbreak verdict is reported as a clean scan `bug` `accepted` `wg/router-models-inference-runtime` 💬1
- [#10268](https://github.com/vllm-project/semantic-router/issues/10268) [Bug] multi_factor accepts non-finite or negative SLO ceilings and silently disables them `bug` `accepted` `wg/mom-routing` 💬1
- [#10323](https://github.com/vllm-project/semantic-router/issues/10323) [Bug] A Gemini 3 chat stops after a text answer because the Router refuses extra_content on the message `needs-acceptance` `wg/data-plane-networking` 💬1
- [#10297](https://github.com/vllm-project/semantic-router/issues/10297) [Refactor] Share latest-request handling between the Dashboard user list and audit log `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem` 💬1
- [#10296](https://github.com/vllm-project/semantic-router/issues/10296) [Refactor] Share request checks across Recipe activation, deactivation and preview handlers `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem` 💬1
- [#10295](https://github.com/vllm-project/semantic-router/issues/10295) [Refactor] Share runtime config sync script generation and output parsing between Dashboard and Router `enhancement` `needs-acceptance` `wg/enterprise-environment` 💬1
- [#10310](https://github.com/vllm-project/semantic-router/issues/10310) [CI/Build] Reuse eligible Dashboard test evidence across authorized PR reruns `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#10309](https://github.com/vllm-project/semantic-router/issues/10309) [CI/Build] Preserve validated component test receipts across authorized PR reruns `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#10311](https://github.com/vllm-project/semantic-router/issues/10311) [CI/Build] Measure affected Recipe Preview shards before narrowing live CPU qualification `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#10308](https://github.com/vllm-project/semantic-router/issues/10308) [CI/Build] Avoid repeated model catalog loading and validation in compiler tests `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#10353](https://github.com/vllm-project/semantic-router/issues/10353) [Feature] Configure model backends dynamically through Kubernetes resources `needs-acceptance` `wg/enterprise-environment`
- [#10328](https://github.com/vllm-project/semantic-router/issues/10328) [Blog] MOBIUS-1 Flash: the Loop Transformer that decides `accepted` `wg/router-models-inference-runtime` `documentation`
- [#10350](https://github.com/vllm-project/semantic-router/issues/10350) [Bug] Image edits silently lose the mask when routed to /v1/images/edits `needs-acceptance` `wg/data-plane-networking`
- [#10314](https://github.com/vllm-project/semantic-router/issues/10314) [Bug] Requests with the default values background false or top_logprobs 0 are refused `needs-acceptance` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#9167](https://github.com/vllm-project/semantic-router/issues/9167) [Bug] Postgres Router Replay writes JSON null for unset fields and drops run/guard fields in lean scans
- [#5418](https://github.com/vllm-project/semantic-router/issues/5418) [Bug] Qdrant RAG can pair documents with the wrong scores
- [#9909](https://github.com/vllm-project/semantic-router/issues/9909) [Bug] The Router config loader turns plain keywords such as y and n into "true" and "false"
- [#10102](https://github.com/vllm-project/semantic-router/issues/10102) [Bug] Dashboard Builder DSL preview diverges from saved modelRef attributes
- [#9994](https://github.com/vllm-project/semantic-router/issues/9994) [Bug] Vector store list endpoints return "data": null for an empty page
- [#9072](https://github.com/vllm-project/semantic-router/issues/9072) [Bug] Disabling a dashboard user leaves their sessions valid after re-enable
- [#9655](https://github.com/vllm-project/semantic-router/issues/9655) [Bug] A Responses request with metadata can't reach an Anthropic Messages backend
- [#9652](https://github.com/vllm-project/semantic-router/issues/9652) [Bug] A labelled or mixed-case domain condition loses the matched domain's `model_scores`
- [#10180](https://github.com/vllm-project/semantic-router/issues/10180) [Bug] Topology recipe switch briefly bounces back to previous `?scope=` recipe during Router transition
- [#10197](https://github.com/vllm-project/semantic-router/issues/10197) [Bug] multi_factor rejects a model priced exactly at a decimal cost ceiling
- [#10256](https://github.com/vllm-project/semantic-router/issues/10256) [Bug] The access log records 103 Early Hints as the response status
- [#10258](https://github.com/vllm-project/semantic-router/issues/10258) [Bug] vllm-sr status --target kubernetes fails on Helm 4
- [#9850](https://github.com/vllm-project/semantic-router/issues/9850) [Feature] Run pinned OpenAI clients against the Ollama and OpenRouter fixtures
- [#10198](https://github.com/vllm-project/semantic-router/issues/10198) [Bug] A truncated 503 counts twice toward standalone upstream ejection
- [#9955](https://github.com/vllm-project/semantic-router/issues/9955) [CI/Build] Avoid repeatedly uploading large model caches in Nightly Qualification
- [#9844](https://github.com/vllm-project/semantic-router/issues/9844) [Bug] Rollback accepts a version that walks out of the backup directory
- [#10029](https://github.com/vllm-project/semantic-router/issues/10029) [Bug] Empty claim token bypasses ownership check in workflow state Replace, Renew, and Release
- [#10241](https://github.com/vllm-project/semantic-router/issues/10241) [Bug] Cached Qwen3.5 FP32 text rotary tables differ from the direct path on ARM64 at length 339
- [#10267](https://github.com/vllm-project/semantic-router/issues/10267) [Bug] A classifier answer with no PII or jailbreak verdict is reported as a clean scan
- [#10268](https://github.com/vllm-project/semantic-router/issues/10268) [Bug] multi_factor accepts non-finite or negative SLO ceilings and silently disables them
- [#9862](https://github.com/vllm-project/semantic-router/issues/9862) [Bug] The Playground audit entry names the rewritten path, not the one requested
- [#10328](https://github.com/vllm-project/semantic-router/issues/10328) [Blog] MOBIUS-1 Flash: the Loop Transformer that decides

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*