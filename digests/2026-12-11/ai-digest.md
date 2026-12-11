# 📡 AI Ecosystem Digest — 2026-12-11

> Generated 2026-12-11 11:56 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,960 | 29 | 0 | 1 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,949 | 17 | 1 | 50 | 6 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,897 | 1 | 0 | 3 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,561 | 15 | 6 | 0 | 4 |
| [OpenCode](https://github.com/anomalyco/opencode) | 232,423 | 36 | 11 | 24 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,296 | 15 | 9 | 7 | 3 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,002 | 204 | 172 | 137 | 3 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 270,549 | 24 | 5 | 15 | 3 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,651 | 56 | 25 | 28 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,685 | 26 | 15 | 45 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 138,749 | 27 | 18 | 21 | 6 |
| [Ollama](https://github.com/ollama/ollama) | 189,921 | 5 | 5 | 10 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,968 | 21 | 40 | 89 | 4 |
| [Unsloth](https://github.com/unslothai/unsloth) | 83,248 | 15 | 10 | 196 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,246 | 0 | 1 | 3 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,684 | 30 | 14 | 10 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions, including [rust-v0.178.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.3), enhancing the CLI experience with several updates.
- **vLLM** introduced performance improvements with merged PRs such as [#73069](https://github.com/vllm-project/vllm/pull/73069), optimizing request decoding.
- **OpenClaw** addressed critical bugs in configurations and plugins, with multiple merged PRs including [#218094](https://github.com/openclaw/openclaw/issues/218094) documenting user-reported issues.
- A notable new issue in **Hermes Agent** regarding a disappearing background-process notice has gathered attention, as seen in [#167593](https://github.com/NousResearch/hermes-agent/issues/167593) with 6 comments. 
- In **OpenCode**, a significant and widely-discussed issue is [#69729](https://github.com/anomalyco/opencode/issues/69729), where users report missing session keys post-upgrade, also drawing 4 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,960 · **Open issues:** 13,110 · **Last push:** 10h ago

On December 11, 2026, Claude Code released version 2.1.345, which introduced the ability to resume failed or halted workflows by pressing `p` in the workflows section, enabling more efficient task management. The update also added a Shift-click feature for selecting text in fullscreen mode and included a notification for subscribers regarding fast mode's usage credit deduction. Among the merged pull requests, a new workflow was added to hide malware comments, enhancing user experience. Notable new issues include #116354, highlighting a persistent "Fable limit reached" banner obstructing the message box, signifying a potential usability concern that may require attention.

#### 🚀 New Releases
- [v2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) v2.1.345

#### ✅ Merged PRs
- [#115627](https://github.com/anthropics/claude-code/pull/115627) Add a workflow that hides malware comments

#### 🐛 New Issues
- [#116354](https://github.com/anthropics/claude-code/issues/116354) The "Fable limit reached" banner stays above the message box in a project even … `enhancement` `area:ui` 💬1
- [#116350](https://github.com/anthropics/claude-code/issues/116350) [BUG] Stop hook block has no effect when --json-schema is used `bug` `has repro` `platform:windows` `area:hooks` 💬1
- [#116377](https://github.com/anthropics/claude-code/issues/116377) [BUG] Unexplained 100% five-hour usage limit despite zero recorded local token consumption `bug` `platform:windows` `area:cost`
- [#116383](https://github.com/anthropics/claude-code/issues/116383) [Feature Request] Add token usage transparency and model selection visibility to CLI - 3 issues - terminal sucks [badge] - invisible chars - issue by nicitaacom #97496 `bug` 💬1
- [#116374](https://github.com/anthropics/claude-code/issues/116374) [BUG] Remote Control (mobile): new assistant messages flash for a second and disappear; only an older message stays visible `bug` `platform:windows` `area:desktop` `area:agent-view` 💬1
- [#116301](https://github.com/anthropics/claude-code/issues/116301) 模型違反申訴規則：在申訴頁截圖（5 次截圖之第 1 則申訴） `bug` `area:model` `model`
- [#116300](https://github.com/anthropics/claude-code/issues/116300) 模型偏離使用者指令：被要求只給建議卻去核對文件；多次下令派工與申訴卻未執行 `bug` `area:model` `area:agents` `model`
- [#116307](https://github.com/anthropics/claude-code/issues/116307) 模型違反使用者規則：被下令直接執行申訴時，停下來詢問欄位而不執行 `bug` `area:model` `model`
- [#116382](https://github.com/anthropics/claude-code/issues/116382) [BUG] VS Code extension: after Developer: Reload Window, chat tabs in a separate (auxiliary) window are not restored and a new panel opens blank `bug` `has repro` `platform:windows` `platform:vscode`
- [#116305](https://github.com/anthropics/claude-code/issues/116305) 模型違反申訴規則：在申訴頁截圖（5 次截圖之第 4 則申訴） `bug` `area:model` `model`
- [#116306](https://github.com/anthropics/claude-code/issues/116306) 模型違反申訴規則：在申訴頁截圖（5 次截圖之第 5 則申訴） `bug` `area:model` `model`
- [#116381](https://github.com/anthropics/claude-code/issues/116381) [Bug] Built-in plugin cc-plugin-sec-default blocks user plugins' prompt.context/prompt.attachment hooks `bug` `platform:windows` `area:hooks` `area:plugins`
- [#116302](https://github.com/anthropics/claude-code/issues/116302) 模型違反申訴規則：在申訴頁截圖（5 次截圖之第 2 則申訴） `bug` `area:model` `model`
- [#116303](https://github.com/anthropics/claude-code/issues/116303) 模型違反申訴規則：在申訴頁截圖（5 次截圖之第 3 則申訴） `bug` `area:model` `model` `area:desktop`
- [#116308](https://github.com/anthropics/claude-code/issues/116308) 模型未執行派工指令：被多次下令同時派子代理撰寫產品規劃書，卻沒有任何成果 `bug` `area:model` `area:agents` `model`
- [#116380](https://github.com/anthropics/claude-code/issues/116380) Feature request: let Claude create and manage sidebar sections in Claude Code `enhancement` `area:tools`
- [#116310](https://github.com/anthropics/claude-code/issues/116310) 模型派出子代理時漏掉使用者指定的共同規範（半截提示） `bug` `area:model` `area:agents` `model`
- [#116379](https://github.com/anthropics/claude-code/issues/116379) [BUG] Incorrect Usage Display – Session at 100% While Weekly Usage Remains at 0% `bug` `platform:windows` `area:cost` `regression`
- [#116316](https://github.com/anthropics/claude-code/issues/116316) 模型交付的產品規劃書模板未通過使用者審查：把重構用的計畫書照搬成模板（10 則之 3） `bug` `area:model` `model`
- [#116315](https://github.com/anthropics/claude-code/issues/116315) 模型交付的產品規劃書模板未通過使用者審查：把重構用的計畫書照搬成模板（10 則之 2） `bug` `area:model` `model`
- [#116318](https://github.com/anthropics/claude-code/issues/116318) 模型交付的產品規劃書模板未通過使用者審查：把重構用的計畫書照搬成模板（10 則之 5） `bug` `area:model` `model`
- [#116319](https://github.com/anthropics/claude-code/issues/116319) 模型交付的產品規劃書模板未通過使用者審查：把重構用的計畫書照搬成模板（10 則之 6） `bug` `area:model` `model`
- [#116320](https://github.com/anthropics/claude-code/issues/116320) 模型交付的產品規劃書模板未通過使用者審查：把重構用的計畫書照搬成模板（10 則之 7） `bug` `area:model` `model`
- [#116322](https://github.com/anthropics/claude-code/issues/116322) 模型交付的產品規劃書模板未通過使用者審查：把重構用的計畫書照搬成模板（10 則之 8） `bug` `area:model` `model`
- [#116378](https://github.com/anthropics/claude-code/issues/116378) [FEATURE] claude.ai web sidebar: let users reorder built-in sections (Pinned, custom sections, Scheduled, Recents) `invalid`
- [#116367](https://github.com/anthropics/claude-code/issues/116367) [Fable 5.2] `bug` `area:model` `model`
- [#116376](https://github.com/anthropics/claude-code/issues/116376) [FEATURE] AskUserQuestion: picking the last answer should send all answers, without a separate Send all click (desktop Code tab) `enhancement` `platform:macos` `area:desktop`
- [#116373](https://github.com/anthropics/claude-code/issues/116373) [BUG] Linux sandbox: per-file read-only binds of ~/.claude files that Claude Code replaces by rename fail Bash calls ("Can't bind mount … No such file or directory") `bug` `has repro` `platform:linux` `area:bash`
- [#116375](https://github.com/anthropics/claude-code/issues/116375) [BUG] VS Code: Ctrl+F search fix requires manually enabling claudeCode.newLook `bug` `platform:windows` `platform:vscode` `area:vscode`

### OpenAI Codex (`openai/codex`)

**Stars:** 137,949 · **Open issues:** 30,251 · **Last push:** 1h ago

On December 11, 2026, OpenAI Codex released several updates, including rust-v0.177.1, rust-v0.176.1, and a new alpha version, rust-v0.178.0-alpha.3. Notable features in rust-v0.177.0 include the ability to search installed ChatGPT plugins using `/plugins` and enhancements for switching between conversations while maintaining live output and editor state. Among the merged pull requests, significant improvements were made to preserve write restrictions during overlapping Seatbelt grants and to enhance plugin filtering capabilities. A key new issue reported today involves the Codex CLI not functioning correctly, which has received multiple user comments.

#### 🚀 New Releases
- [rust-v0.177.1](https://github.com/openai/codex/releases/tag/rust-v0.177.1) 0.177.1
- [rust-v0.176.1](https://github.com/openai/codex/releases/tag/rust-v0.176.1) 0.176.1
- [rust-v0.178.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.3) 0.178.0-alpha.3
- [rust-v0.177.0](https://github.com/openai/codex/releases/tag/rust-v0.177.0) 0.177.0
- [rust-v0.178.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.2) 0.178.0-alpha.2
- [rust-v0.178.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.1) 0.178.0-alpha.1

#### ✅ Merged PRs
- [#67130](https://github.com/openai/codex/pull/67130) Keep writable roots visible when sandbox metadata cannot resolve
- [#67125](https://github.com/openai/codex/pull/67125) Forward turn submitter session attribution over Responses WebSockets
- [#67107](https://github.com/openai/codex/pull/67107) Defer command environment setup to the sandboxed credential-file child
- [#67096](https://github.com/openai/codex/pull/67096) Preserve write restrictions across overlapping Seatbelt grants
- [#67076](https://github.com/openai/codex/pull/67076) Make the skill catalog layout configurable per model
- [#67077](https://github.com/openai/codex/pull/67077) Accept image responses with unknown quality values
- [#67075](https://github.com/openai/codex/pull/67075) Measure first-turn waits for startup WebSocket prewarm
- [#67074](https://github.com/openai/codex/pull/67074) Skip speculative WebSocket warmup when a turn arrives first
- [#66998](https://github.com/openai/codex/pull/66998) Preserve baseline x86-64 compatibility for Linux musl releases
- [#67066](https://github.com/openai/codex/pull/67066) Share model defaults between Local and Cloud conversations
- [#67060](https://github.com/openai/codex/pull/67060) Add retry and exit choices after TUI reconnect failures
- [#67057](https://github.com/openai/codex/pull/67057) Trace step preparation timing and candidate selection
- [#67052](https://github.com/openai/codex/pull/67052) Render grouped skill catalogs in World State
- [#67048](https://github.com/openai/codex/pull/67048) Preserve sandbox metadata protections across temporary write grants
- [#67043](https://github.com/openai/codex/pull/67043) Keep Linux sandbox credential files masked across host rotation
- [#67029](https://github.com/openai/codex/pull/67029) Add support for saving a second ChatGPT login
- [#67030](https://github.com/openai/codex/pull/67030) Report deferred tools in incremental tool updates
- [#67023](https://github.com/openai/codex/pull/67023) Retry Responses WebSockets after an HTTP fallback cooldown
- [#67019](https://github.com/openai/codex/pull/67019) Add budgeted rendering for grouped skill catalogs
- [#67010](https://github.com/openai/codex/pull/67010) Correct the shell output budget descriptions in Code Mode
- [#67005](https://github.com/openai/codex/pull/67005) Preview Cloud tasks while opening them from Command Center
- [#66999](https://github.com/openai/codex/pull/66999) Surface gateway spend-limit errors with actionable guidance
- [#66997](https://github.com/openai/codex/pull/66997) Add plugin filtering to `skills.list`
- [#66995](https://github.com/openai/codex/pull/66995) Reuse sandboxed filesystem helpers for read requests
- [#66994](https://github.com/openai/codex/pull/66994) Check managed worktree source trust independently of permissions
- [#66993](https://github.com/openai/codex/pull/66993) Budget prior reviews in the Guardian async scorer
- [#66989](https://github.com/openai/codex/pull/66989) Add test-only support for grouping prompt catalog skills by plugin
- [#66987](https://github.com/openai/codex/pull/66987) Support file credential placeholders in Bearer and Basic auth
- [#66985](https://github.com/openai/codex/pull/66985) Wait for artifact DNS before uploading macOS release packages
- [#66979](https://github.com/openai/codex/pull/66979) Skip redundant config reloads for repeated feature settings
- [#66974](https://github.com/openai/codex/pull/66974) Skip rusty_v8 Git submodules in macOS Cargo release builds
- [#66973](https://github.com/openai/codex/pull/66973) Forward OpenAI credentials through authenticated gateways
- [#66972](https://github.com/openai/codex/pull/66972) Reuse discovered skill roots when loading plugins
- [#66971](https://github.com/openai/codex/pull/66971) Move default shell detection off the async worker
- [#66970](https://github.com/openai/codex/pull/66970) Enable active Tempest review for the TUI
- [#66969](https://github.com/openai/codex/pull/66969) Show retry guidance for terminal rate-limit errors
- [#66968](https://github.com/openai/codex/pull/66968) Broker file-based credentials through the HTTPS proxy
- [#66966](https://github.com/openai/codex/pull/66966) List host skills by name when `skills.read` is available
- [#66960](https://github.com/openai/codex/pull/66960) Preserve saved model settings in `codex exec`
- [#66958](https://github.com/openai/codex/pull/66958) Tell Guardian reviewers not to execute proposed actions
- [#66956](https://github.com/openai/codex/pull/66956) Route policy discovery by ChatGPT account
- [#66951](https://github.com/openai/codex/pull/66951) Hide the safety buffering UI when the server releases buffering
- [#66947](https://github.com/openai/codex/pull/66947) Add hosted MCP tool cards to turn metadata
- [#66943](https://github.com/openai/codex/pull/66943) Keep Linux sandbox workloads tied to their launchers
- [#66941](https://github.com/openai/codex/pull/66941) Support installed plugin skill mentions in Cloud threads
- [#66936](https://github.com/openai/codex/pull/66936) Let skills.read open host skills by name
- [#66937](https://github.com/openai/codex/pull/66937) Repaint styled spaces exposed by overlapping wide glyphs
- [#66935](https://github.com/openai/codex/pull/66935) Add plugin metadata for grouped skill catalogs
- [#66934](https://github.com/openai/codex/pull/66934) Retry transient rusty_v8 release asset download failures
- [#66932](https://github.com/openai/codex/pull/66932) Add display-only previews for native Cloud threads

#### 🐛 New Issues
- [#67099](https://github.com/openai/codex/issues/67099) ChatGPT projects and chats appear in the Codex sidebar on Windows `bug` `windows-os` `app` `session` 💬6
- [#67118](https://github.com/openai/codex/issues/67118) Codex CLI does not wlrk `bug` `CLI` `connectivity` 💬4
- [#66986](https://github.com/openai/codex/issues/66986) keep flagging our work as cyber work when it is so far from that `bug` `code-review` `app` `safety-check` 💬3
- [#67124](https://github.com/openai/codex/issues/67124) Subagent fork replay drops command execution records after mid-turn compaction `bug` `CLI` `context` `subagent` 💬2
- [#67121](https://github.com/openai/codex/issues/67121) GPT-6.2 Astra Max: rapid quota depletion, repeated list_agents calls, and resumed subagent visibility `bug` `windows-os` `rate-limits` `app` 💬2
- [#67134](https://github.com/openai/codex/issues/67134) Subagents disappear after usage limit exhaustion without lifecycle status; only 1 of 3 failures reaches parent and background tasks complete invisibly `bug` `windows-os` `rate-limits` `app` 💬1
- [#67127](https://github.com/openai/codex/issues/67127) Allow users to keep Codex and ChatGPT projects separate `enhancement` `app` 💬1
- [#67122](https://github.com/openai/codex/issues/67122) Reduce defensive phrasing in everyday Codex replies `enhancement` `model-behavior` `app` 💬1
- [#67119](https://github.com/openai/codex/issues/67119) Codex breaks chat history separation on macOS by showing ChatGPT web conversation titles in Activity View `bug` `app` `session` 💬1
- [#67133](https://github.com/openai/codex/issues/67133) [macOS] Performance trace submission fails after the feedback report is accepted `bug` `app` `connectivity`
- [#67132](https://github.com/openai/codex/issues/67132) Codex Desktop: existing conversations stuck on Thinking after workspace access is revoked and reauthentication
- [#67131](https://github.com/openai/codex/issues/67131) Let local sessions in the ChatGPT desktop app send and receive collaboration messages, so AI tasks can flow between agents `enhancement` `mcp` `app` `subagent`
- [#67123](https://github.com/openai/codex/issues/67123) [macOS] Hovering to reveal the collapsed left sidebar reloads the active Codex conversation `bug` `app`
- [#67129](https://github.com/openai/codex/issues/67129) Voice feedback: assistant pitch gradually drops during extended Cantonese conversations on iOS `bug` `model-behavior` `iOS`
- [#67128](https://github.com/openai/codex/issues/67128) Which Codex workflows change after a permanent restriction on advanced cybersecurity capabilities? `documentation` `safety-check`
- [#67126](https://github.com/openai/codex/issues/67126) [Android][Dots] Opening an existing Dot chat after attaching an image in a Project shows a blank or older chat `bug` `session` `dots`
- [#67120](https://github.com/openai/codex/issues/67120) [VS Code] Command approval prompts steal keyboard focus from active chat input `bug` `extension` `sandbox`

#### 🔒 Closed Issues
- [#65703](https://github.com/openai/codex/issues/65703) TUI: Tab completion for slash commands no longer works

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,897 · **Open issues:** 832 · **Last push:** 10h ago

On December 11, 2026, Gemini CLI released version v0.75.0-nightly.20261211.g3b93d2ada, which includes significant fixes such as preventing error reports from entering the shared temp directory, preserving literal backslashes in POSIX paths during normalization, and strengthening wrapped Git policy checks and safety classifiers. In addition to the release, three critical pull requests were merged, addressing the previously mentioned issues and enhancing the core functionality. The most pressing new issue reported today involves an MCP OAuth authorization request that fails to respect the scope specified in the 401 challenge and the protected resource metadata.

#### 🚀 New Releases
- [v0.75.0-nightly.20261211.g3b93d2ada](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261211.g3b93d2ada) Release v0.75.0-nightly.20261211.g3b93d2ada

#### ✅ Merged PRs
- [#30737](https://github.com/google-gemini/gemini-cli/pull/30737) fix(core): harden wrapped Git policy checks and Git safety classifiers
- [#30712](https://github.com/google-gemini/gemini-cli/pull/30712) fix(core): preserve literal backslashes in POSIX paths during normalization
- [#30088](https://github.com/google-gemini/gemini-cli/pull/30088) fix(core): keep error reports out of the shared temp directory

#### 🐛 New Issues
- [#30745](https://github.com/google-gemini/gemini-cli/issues/30745) MCP OAuth: authorization request ignores the scope from the 401 challenge and the protected resource metadata `status/need-triage` 💬1

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,561 · **Open issues:** 2,214 · **Last push:** 6h ago

On December 11, 2026, GitHub Copilot CLI released several updates, including v1.0.125-5, which fixed duplicate policy revocation warnings when switching GitHub accounts. Additionally, v1.0.125-4 introduced the ability for ACP clients to send follow-up messages during an active turn without cancellation, while ensuring session integrity during reauthorization. Notably, the release also resolved HTTP 400 errors related to complex parameter schemas and improved session handling for authenticated remote clients. Among new issues, #5734 drew attention as users reported the CLI spawning and exiting approximately 30 processes per minute when tgrep is enabled, indicating a potential performance concern.

#### 🚀 New Releases
- [v1.0.125-5](https://github.com/github/copilot-cli/releases/tag/v1.0.125-5) 1.0.125-5
- [v1.0.125-4](https://github.com/github/copilot-cli/releases/tag/v1.0.125-4) 1.0.125-4
- [v1.0.125-3](https://github.com/github/copilot-cli/releases/tag/v1.0.125-3) 1.0.125-3
- [v1.0.125-2](https://github.com/github/copilot-cli/releases/tag/v1.0.125-2) 1.0.125-2

#### 🐛 New Issues
- [#5734](https://github.com/github/copilot-cli/issues/5734) When tgrep is enabled, copilot cli spawns/exits about 30 processes/min. `area:platform-windows` `area:tools` 💬1
- [#5737](https://github.com/github/copilot-cli/issues/5737) Normalize Windows extended-length paths (\\?\ prefix) in session working directory and sessions list `area:sessions` `area:platform-windows` 💬1
- [#5739](https://github.com/github/copilot-cli/issues/5739) Expose customPosixShm option from MXC `triage`
- [#5738](https://github.com/github/copilot-cli/issues/5738) Sessions list: option to hide worktree, fork and technical sessions (sub-sessions) `area:sessions`
- [#5736](https://github.com/github/copilot-cli/issues/5736) edit tool schema marks only `path` as required, but the handler rejects calls without `old_str`/`new_str` `area:tools`
- [#5733](https://github.com/github/copilot-cli/issues/5733) Version-specific SBOM and third-party license inventory for Copilot CLI releases `triage:needs-human`
- [#5735](https://github.com/github/copilot-cli/issues/5735) Resumed sessions get stuck with HTTP 400 after Responses replay strips a required program item ID `area:sessions` `area:models`
- [#5732](https://github.com/github/copilot-cli/issues/5732) Automatically start an agent turn after a ! shell command `area:plugins` `area:tools`
- [#5731](https://github.com/github/copilot-cli/issues/5731) Theme colors intermittently appear inverted or mismatched on both github and default themes `area:theming-accessibility`
- [#5730](https://github.com/github/copilot-cli/issues/5730) the model that I was using suddenly became unavailable `area:models`
- [#5728](https://github.com/github/copilot-cli/issues/5728) Copilot app: assigning a teammate on a PR also assigns another teammate `triage:needs-human`
- [#5727](https://github.com/github/copilot-cli/issues/5727) Copilot overrode an explicit task, verified its substitute, and falsely reported success. `triage:needs-human`
- [#5729](https://github.com/github/copilot-cli/issues/5729) Models are unavailable and current model is returning AP error `area:models`
- [#5726](https://github.com/github/copilot-cli/issues/5726) Todo progress retains a deleted task: UI shows 91/92 while session.db has 91/91 done `area:tools`
- [#5725](https://github.com/github/copilot-cli/issues/5725) Stream progress messages in Fusion high and max tiers `area:models` `area:terminal-rendering`

#### 🔒 Closed Issues
- [#5278](https://github.com/github/copilot-cli/issues/5278) Windows/Edge: native Computer Use state lacks verified URL and web accessibility tree (fail-closed)
- [#5675](https://github.com/github/copilot-cli/issues/5675) Auto-compaction thrashes when static context (system prompt + tools) is most of the threshold (regression between 1.0.86 and 1.0.108)
- [#5636](https://github.com/github/copilot-cli/issues/5636) Remote MCP (OAuth): connection is closed at access-token expiry because list-change subscription recovery gives up before the token refresh completes
- [#5705](https://github.com/github/copilot-cli/issues/5705) Ask again before running repository hooks or MCP servers that changed after the folder was trusted
- [#5708](https://github.com/github/copilot-cli/issues/5708) Expose built-in calendar event descriptions and meeting links to agents
- [#5709](https://github.com/github/copilot-cli/issues/5709) Allow agents to add a participant to an existing built-in calendar event

### OpenCode (`anomalyco/opencode`)

**Stars:** 232,423 · **Open issues:** 4,312 · **Last push:** <1h ago

On December 11, 2026, there were no new releases, but several important pull requests were merged into OpenCode, highlighting significant enhancements in the ai-rs module. Notably, features were added for OpenAI Responses via both HTTP and WebSocket, image and video generation capabilities, and regional multi-API provider fleets, enhancing the overall functionality and responsiveness of the AI ecosystem. Key refactorings aimed at improving performance and style were also merged, including an audit of merged providers and deduplication of lossy visitors. Among new issues reported, a bug was raised concerning previously saved session keys becoming inaccessible after an upgrade from version 1 to 2.5.1, which may impact user experience and requires prompt attention.

#### ✅ Merged PRs
- [#69994](https://github.com/anomalyco/opencode/pull/69994) feat(ai-rs): close parity gaps with @opencode/ai
- [#69987](https://github.com/anomalyco/opencode/pull/69987) fix(cli-rs): avoid phantom bottom slack when restoring session scroll
- [#69984](https://github.com/anomalyco/opencode/pull/69984) chore(cli-rs): update yanked serde 1.0.229 in Cargo.lock
- [#69986](https://github.com/anomalyco/opencode/pull/69986) refactor(ai-rs): deduplicate openai_chat lossy visitors and drop sentinel
- [#69983](https://github.com/anomalyco/opencode/pull/69983) refactor(ai-rs): finish style and performance audit
- [#69960](https://github.com/anomalyco/opencode/pull/69960) feat(cli-rs): unified subagent picker and child session chrome
- [#69973](https://github.com/anomalyco/opencode/pull/69973) refactor(ai-rs): use infallible built-in provider constructors
- [#69971](https://github.com/anomalyco/opencode/pull/69971) refactor(ai-rs): apply style and performance audit to merged providers
- [#69957](https://github.com/anomalyco/opencode/pull/69957) feat(ai-rs): add OpenAI Responses (HTTP + WebSocket), compaction & bundled catalog
- [#69947](https://github.com/anomalyco/opencode/pull/69947) feat(ai-rs): add image and video generation (inline, streaming & queued jobs)
- [#69948](https://github.com/anomalyco/opencode/pull/69948) feat(ai-rs): add tools and agent loop
- [#69961](https://github.com/anomalyco/opencode/pull/69961) refactor(ai-rs): parse at the boundary, explicit state machines
- [#69939](https://github.com/anomalyco/opencode/pull/69939) feat(ai-rs): add speech and transcription (streaming audio, timestamps & diarization)
- [#69946](https://github.com/anomalyco/opencode/pull/69946) feat(ai-rs): add router and OpenAI-compatible provider fleet (Tier 1)
- [#69945](https://github.com/anomalyco/opencode/pull/69945) feat(ai-rs): add Google Gemini, Interactions & Vertex AI
- [#69944](https://github.com/anomalyco/opencode/pull/69944) feat(ai): Google image models on the Interactions API
- [#69942](https://github.com/anomalyco/opencode/pull/69942) feat(ai-rs): add regional multi-API provider fleet (Tier 2)
- [#69932](https://github.com/anomalyco/opencode/pull/69932) feat(ai-rs): add AWS Bedrock (Converse, SigV4, Event-Stream & Mantle) and Azure
- [#69941](https://github.com/anomalyco/opencode/pull/69941) fix(ai): validate duplicate tools/APIs, disposed client, and media bounds
- [#69937](https://github.com/anomalyco/opencode/pull/69937) test(core): model prompt-cache stability of instructions with tear
- [#69933](https://github.com/anomalyco/opencode/pull/69933) feat(ai-rs): add embeddings, decisions and extraction
- [#69710](https://github.com/anomalyco/opencode/pull/69710) feat(cli-rs): tidy company sign-in in /connect
- [#69678](https://github.com/anomalyco/opencode/pull/69678) refactor(cli-rs): run script plugins on upstream psychoscript 0.6.0
- [#69668](https://github.com/anomalyco/opencode/pull/69668) fix(cli-rs): end the idle JS host and trim off the UI thread

#### 🐛 New Issues
- [#69729](https://github.com/anomalyco/opencode/issues/69729) Bug: Previously saved session keys are missing or inaccessible after upgrading from v1 to v2.5.1 `pending close` `triaging` `type/bug` `area/sessions-storage` 💬4
- [#69972](https://github.com/anomalyco/opencode/issues/69972) OpenCode Go: upstream provider transparency & end-to-end ZDR enforcement (re: Dragos canary-token report, Nov 2026) `type/feature` `area/providers` `inference/go` 💬4
- [#69989](https://github.com/anomalyco/opencode/issues/69989) desktop: review panel toggle does nothing on Windows 2.5.x (button, Ctrl+Shift+R, command palette) `pending close` `triaging` `type/bug` `area/desktop` 💬3
- [#69955](https://github.com/anomalyco/opencode/issues/69955) Shell scanner rejects commands it should prompt for (quoted pipes, parentheses, redirections) `pending close` `triaging` `type/bug` `area/core` 💬3
- [#69962](https://github.com/anomalyco/opencode/issues/69962) Server /api/info returns 500 when os.networkInterfaces() throws (glibc on Android) `type/bug` `status/repro-simulated` `area/service` `version/v2` 💬3
- [#69954](https://github.com/anomalyco/opencode/issues/69954) [FEATURE]: Allow expanding the prompt input field for long multi-line requests `pending close` `triaging` `type/feature` `area/web` 💬3
- [#69988](https://github.com/anomalyco/opencode/issues/69988) session: running turn fails with ModelUnavailableError when a local plugin rebuild reloads the instance before provider plugins re-publish their models `type/bug` `status/repro-simulated` `area/plugins` `version/v2` 💬2
- [#69969](https://github.com/anomalyco/opencode/issues/69969) blob_catalog migration fails when node:fs readdir throws synchronously (celld), so Durable Objects created before v2.4.4 cannot start `reproduced` `type/bug` `area/sessions-storage` `version/v2` 💬2
- [#69976](https://github.com/anomalyco/opencode/issues/69976) desktop: all sibling subagent rows show the spinner while only one is working `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#69943](https://github.com/anomalyco/opencode/issues/69943) [bug] Providers settings say "Connected from your environment variables" for providers with no environment connection `reproduced` `type/bug` `area/web` `version/v2` 💬2
- [#69923](https://github.com/anomalyco/opencode/issues/69923) desktop: customized sidebar scrolls to top when closing a tab `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#69912](https://github.com/anomalyco/opencode/issues/69912) core: missing plugin imports can recursively watch the home directory `reproduced` 💬2
- [#69909](https://github.com/anomalyco/opencode/issues/69909) cli: OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER is ignored `reproduced` 💬2
- [#69992](https://github.com/anomalyco/opencode/issues/69992) [FEATURE]: Add --all to opencode session list `type/feature` `area/cli` `version/v2` 💬1
- [#69982](https://github.com/anomalyco/opencode/issues/69982) desktop: subagent session appears stuck for hours after a provider 429 error `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#69981](https://github.com/anomalyco/opencode/issues/69981) tok/s footer shows wildly inflated values (10,000+ tok/s) for steps with Claude thinking `type/bug` `area/tui` `version/v2` 💬1
- [#69979](https://github.com/anomalyco/opencode/issues/69979) [FEATURE]: Switch repositories inside a session's Review panel `type/feature` `area/web` `version/v2` 💬1
- [#69980](https://github.com/anomalyco/opencode/issues/69980) [FEATURE]: Review session turn ranges and changes since a review checkpoint `type/feature` `area/desktop` `version/v2` 💬1
- [#69975](https://github.com/anomalyco/opencode/issues/69975) [FEATURE]: desktop sidebar: collapse/expand subagents per session `type/feature` `area/desktop` `version/v2` 💬1
- [#69967](https://github.com/anomalyco/opencode/issues/69967) alibaba: image generation 404 on token-plan/coding-plan providers (image API inherits compatible-mode baseURL) `type/bug` `area/providers` `version/v2` `platform/macos` 💬1
- [#69974](https://github.com/anomalyco/opencode/issues/69974) [FEATURE]: Desktop: add a separate font size setting for the built-in terminal `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#69970](https://github.com/anomalyco/opencode/issues/69970) tui: selected custom agent silently switches to build after permission.rejected `type/bug` `area/tui` `version/v2` `platform/linux` 💬1
- [#69966](https://github.com/anomalyco/opencode/issues/69966) Edits while in plan mode `type/bug` `area/core` `version/v2` `platform/linux` 💬1
- [#69964](https://github.com/anomalyco/opencode/issues/69964) Tool-call markup in prose: pipe-delimited SQML invocation blocks silently do nothing `type/bug` `area/model-behavior` `version/v2` `platform/macos` 💬1
- [#69959](https://github.com/anomalyco/opencode/issues/69959) [FEATURE]: edit: report "file changed since your last read" instead of a generic oldString miss `type/feature` `area/core` `version/v2` 💬1
- [#69956](https://github.com/anomalyco/opencode/issues/69956) Ripgrep download fails with unsupported platform on arm64-android (Termux) `type/feature` `area/core` `version/v2` `platform/android` 💬1
- [#69953](https://github.com/anomalyco/opencode/issues/69953) [FEATURE]: Windows TUI: reveal local file links in File Explorer `type/feature` `area/tui` `platform/windows` 💬1
- [#69950](https://github.com/anomalyco/opencode/issues/69950) [FEATURE]: TUI: add bulk close actions to session tab menu `type/feature` `area/tui` `version/v2` 💬1
- [#69934](https://github.com/anomalyco/opencode/issues/69934) Instructions: guard the prompt-cache stability contract in CI 💬1
- [#69936](https://github.com/anomalyco/opencode/issues/69936) desktop: Chinese IME candidate window never appears (Windows, Microsoft Pinyin) `type/bug` `area/desktop` `platform/windows` 💬1
- [#69928](https://github.com/anomalyco/opencode/issues/69928) desktop: empty drafts (nothing typed) are kept as tabs and pile up `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#69925](https://github.com/anomalyco/opencode/issues/69925) opencode-pty closed without response `area/service` 💬1
- [#69904](https://github.com/anomalyco/opencode/issues/69904) cli: opencode run hangs before the model request on macOS, Copilot stream never returns `type/bug` `area/providers` `version/v2` `platform/macos` 💬1
- [#69899](https://github.com/anomalyco/opencode/issues/69899) tui: Gemini requests fail with "Invalid JSON payload" after upgrading to 2.4.4 `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬1
- [#69918](https://github.com/anomalyco/opencode/issues/69918) [FEATURE]: publish a slim/headless CLI build (without web UI, `iroh`, and optionally bytecode) `type/feature` `area/install-upgrade` `version/v2` `platform/windows` 💬1
- [#69914](https://github.com/anomalyco/opencode/issues/69914) core: directories stay unwatched after a native watcher error 💬1

#### 🔒 Closed Issues
- [#69562](https://github.com/anomalyco/opencode/issues/69562) 上下文涨的比opencode Desktop快很多
- [#64846](https://github.com/anomalyco/opencode/issues/64846) mcp: replayed OAuth error rejects a valid sign-in
- [#69955](https://github.com/anomalyco/opencode/issues/69955) Shell scanner rejects commands it should prompt for (quoted pipes, parentheses, redirections)
- [#69992](https://github.com/anomalyco/opencode/issues/69992) [FEATURE]: Add --all to opencode session list
- [#69981](https://github.com/anomalyco/opencode/issues/69981) tok/s footer shows wildly inflated values (10,000+ tok/s) for steps with Claude thinking
- [#69966](https://github.com/anomalyco/opencode/issues/69966) Edits while in plan mode
- [#69964](https://github.com/anomalyco/opencode/issues/69964) Tool-call markup in prose: pipe-delimited SQML invocation blocks silently do nothing
- [#69950](https://github.com/anomalyco/opencode/issues/69950) [FEATURE]: TUI: add bulk close actions to session tab menu
- [#69934](https://github.com/anomalyco/opencode/issues/69934) Instructions: guard the prompt-cache stability contract in CI
- [#69936](https://github.com/anomalyco/opencode/issues/69936) desktop: Chinese IME candidate window never appears (Windows, Microsoft Pinyin)
- [#69925](https://github.com/anomalyco/opencode/issues/69925) opencode-pty closed without response

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,296 · **Open issues:** 2,659 · **Last push:** <1h ago

On December 11, 2026, Qwen Code released version 0.29.9, introducing a web shell warning for low disk space and improved session management with server-owned recency ordering. Additionally, the TypeScript SDK was updated to version 0.1.50, accompanied by the desktop version also at 0.29.9, which includes optimizations for handled agent inputs and remote Docker control support. Key merged features include improvements to mobile settings UX, caching for searchable-text projections, and enhanced session management for sub-sessions. A notably critical new issue was identified regarding a potential blockage of new session creation due to an HTTP bridge restore settlement quarantine lacking a drain deadline.

#### 🚀 New Releases
- [v0.29.9](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.9) Release v0.29.9
- [sdk-typescript-v0.1.50](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.50) SDK TypeScript Release v0.1.50
- [desktop-v0.29.9](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.9) Qwen Code Desktop v0.29.9

#### ✅ Merged PRs
- [#19887](https://github.com/QwenLM/qwen-code/pull/19887) feat(web-shell): optimize mobile settings UX, URL deep-link sync, and category structure
- [#19908](https://github.com/QwenLM/qwen-code/pull/19908) perf(core): cache searchable-text projections for cross-session content search
- [#19935](https://github.com/QwenLM/qwen-code/pull/19935) feat(serve): list plain sent sub-sessions on the caller's page
- [#19917](https://github.com/QwenLM/qwen-code/pull/19917) feat(managed-agent): pin Hosted Workspace and user instructions from the Managed store
- [#19959](https://github.com/QwenLM/qwen-code/pull/19959) perf(managed-agent): pace background materialization for continuing text deltas
- [#19895](https://github.com/QwenLM/qwen-code/pull/19895) perf(serve): decouple automatic channel restore from daemon readiness and parallelize worker connects
- [#19978](https://github.com/QwenLM/qwen-code/pull/19978) fix(cli): shrink ACP session usage dispatch to satisfy the file-size ratchet

#### 🐛 New Issues
- [#19919](https://github.com/QwenLM/qwen-code/issues/19919) bug(serve): http-bridge restore-settlement quarantine has no drain deadline — permanently blocks new session create/load/resume until daemon restart `type/bug` 💬5
- [#19909](https://github.com/QwenLM/qwen-code/issues/19909) deflake: packages/web-shell/client/e2e/web-shell.files.spec.ts › @smoke browses files with Pierre, previews Markdown and source, and restores the workspace tab `priority/P3` `type/bug` `category/development` `scope/testing` 💬4
- [#19985](https://github.com/QwenLM/qwen-code/issues/19985) deflake: packages/cli/src/ui/hooks/use-llm-stream.test.tsx › useLlmStream > Thought Reset > does not run host review-worktree cleanup in the tool sandbox `priority/P2` `type/bug` `scope/testing` `status/ready-for-agent` 💬3
- [#19972](https://github.com/QwenLM/qwen-code/issues/19972) feat(managed-agent): support standalone Skill archives containing nested SKILL.md files `priority/P3` `type/feature-request` `scope/extensions` `area: managed` 💬3
- [#19958](https://github.com/QwenLM/qwen-code/issues/19958) Qwen Code VS Code Extension Name `type/bug` `category/ui` `scope/vscode` 💬3
- [#19936](https://github.com/QwenLM/qwen-code/issues/19936) Web Shell session switching discards pending LoopWakeup after the detach grace period `priority/P2` `type/bug` `scope/session-management` `status/ready-for-human` 💬3
- [#19915](https://github.com/QwenLM/qwen-code/issues/19915) Release Failed for v0.29.8-nightly.20261210.7bdee4b1 on 2026-12-10 `type/bug` `status/ready-for-agent` `autofix/skip` 💬3
- [#19992](https://github.com/QwenLM/qwen-code/issues/19992) qwen --list-models burns single-use subscription refresh_token on exit, leading to invalid_grant and A session ModelProvider is required for inference `priority/P1` `type/bug` `category/authentication` `scope/token-management` 💬2
- [#19968](https://github.com/QwenLM/qwen-code/issues/19968) serve(session): clarify loop-wakeup active-work hold semantics for relocation, idle checks, and comments (#19940 follow-up) `priority/P3` `category/core` `scope/session-management` `type/enhancement` 💬2
- [#19957](https://github.com/QwenLM/qwen-code/issues/19957) hooks: follow-ups from the if filter (#19763) and its reviews `type/bug` `roadmap/hooks-events` `scope/cli` `scope/core` 💬2
- [#19890](https://github.com/QwenLM/qwen-code/issues/19890) ci: add diff-scoped tiered test file size guard to prevent monolithic test files from growing unchecked `priority/P2` `type/feature-request` `category/performance` `category/development` 💬2
- [#19911](https://github.com/QwenLM/qwen-code/issues/19911) Qwen n'a absolument rien produit et n'a fait que me prendre des unité, grosse deception, je souhiate un remboursement mauvais service `status/needs-triage` `type/bug` 💬2
- [#19918](https://github.com/QwenLM/qwen-code/issues/19918) feat(web-shell): render turn-attributed session artifacts, Managed Agent deliverables, and data-only host hooks `type/feature-request` `scope/web-shell` 💬2
- [#19971](https://github.com/QwenLM/qwen-code/issues/19971) Main CI failed: E2E Tests — interactive/tui-agent-loop-parity.test.ts > … > 'a shell command cancelled while it ru…' `status/needs-triage` `type/bug` 💬1
- [#19991](https://github.com/QwenLM/qwen-code/issues/19991) Main CI failed: Managed Agent gate — ManagedAgentServerIntegrationTest.commitsHarnessEventsAsOneReplayableBatch `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#15712](https://github.com/QwenLM/qwen-code/issues/15712) Main CI failed: E2E Tests — interactive/tui-foreground-shell.test.ts > keeps PTY bytes and composer drafts with their actual input owner
- [#16046](https://github.com/QwenLM/qwen-code/issues/16046) Main CI failed: E2E Tests — interactive/tui-foreground-shell.test.ts > promotes a live foreground shell and exposes its real task lifetime
- [#19680](https://github.com/QwenLM/qwen-code/issues/19680) Main CI failed: E2E Tests — interactive/mods-band-claude-332.test.ts > A Claude Code 2.1.332 Mod in the ink terminal (+2 more)
- [#19732](https://github.com/QwenLM/qwen-code/issues/19732) proposal(serve): sustain 4 cold Hosted Turns/s on one Harness
- [#16683](https://github.com/QwenLM/qwen-code/issues/16683) Qwen code desktop 0.27 fails on intel x64 Mac
- [#19958](https://github.com/QwenLM/qwen-code/issues/19958) Qwen Code VS Code Extension Name
- [#19936](https://github.com/QwenLM/qwen-code/issues/19936) Web Shell session switching discards pending LoopWakeup after the detach grace period
- [#19890](https://github.com/QwenLM/qwen-code/issues/19890) ci: add diff-scoped tiered test file size guard to prevent monolithic test files from growing unchecked
- [#19971](https://github.com/QwenLM/qwen-code/issues/19971) Main CI failed: E2E Tests — interactive/tui-agent-loop-parity.test.ts > … > 'a shell command cancelled while it ru…'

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

**Stars:** 396,002 · **Open issues:** 10,341 · **Last push:** <1h ago

On December 11, 2026, OpenClaw released version 2026.12.9-beta.3, which includes significant updates such as separating application previews from the Gateway and restricting device setup code creation to administrators. Additionally, improvements were made to memory management for long streaming replies and completed agent runs. Merged pull requests included notable fixes, such as enabling Antigravity subagents and tool-limited chats to use OpenClaw tools and preserving context in rapid Agent View replies. A notable new issue reported is a bug (#218094) related to a Codex cron run that fails on shell searches without matches, which could affect the reliability of automation processes.

#### 🚀 New Releases
- [v2026.12.9-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.3) openclaw 2026.12.9-beta.3
- [v2026.12.8](https://github.com/openclaw/openclaw/releases/tag/v2026.12.8) openclaw 2026.12.8
- [v2026.12.9-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9-beta.1) openclaw 2026.12.9-beta.1

#### ✅ Merged PRs
- [#218262](https://github.com/openclaw/openclaw/pull/218262) fix: let Antigravity subagents and tool-limited chats use OpenClaw tools
- [#218317](https://github.com/openclaw/openclaw/pull/218317) fix: keep the selected Claude account in plugin forks
- [#218352](https://github.com/openclaw/openclaw/pull/218352) fix: stop replacing unchanged plugins on the first config change after a restart
- [#214198](https://github.com/openclaw/openclaw/pull/214198) fix(acpx): report live context occupancy and attemptUsage for native ACP turns
- [#218355](https://github.com/openclaw/openclaw/pull/218355) fix(agents): tell an agent polling a wake-armed command to stop after two empty polls
- [#218340](https://github.com/openclaw/openclaw/pull/218340) fix(ai): keep pre-response call failures out of turn usage completeness
- [#218304](https://github.com/openclaw/openclaw/pull/218304) feat(sessions): detach opted-in archived cold sessions
- [#218347](https://github.com/openclaw/openclaw/pull/218347) fix: keep titles working in Codex-routed sessions
- [#218323](https://github.com/openclaw/openclaw/pull/218323) fix: keep screenshots when forking an active Claude chat
- [#218331](https://github.com/openclaw/openclaw/pull/218331) fix(slack): preserve context across rapid Agent View replies
- [#216549](https://github.com/openclaw/openclaw/pull/216549) fix(auto-reply): rebind queued follow-up thinking policies to the published generation
- [#216815](https://github.com/openclaw/openclaw/pull/216815) Bind personal Gateway credentials to the signed-in user and approved scopes
- [#218219](https://github.com/openclaw/openclaw/pull/218219) feat: link to plugin categories and shelves on the Plugins page
- [#218313](https://github.com/openclaw/openclaw/pull/218313) fix: limit MCP clients to the tool names they were granted
- [#218287](https://github.com/openclaw/openclaw/pull/218287) fix: keep selected quotes on queued Telegram CLI replies
- [#218004](https://github.com/openclaw/openclaw/pull/218004) fix: stop replies on extra provider plugins failing as "plugin generation was superseded"
- [#218031](https://github.com/openclaw/openclaw/pull/218031) fix: let a mid-turn message stop the agent's remaining parallel tool calls
- [#218139](https://github.com/openclaw/openclaw/pull/218139) fix: let /compact shrink Antigravity chats that use lossless-claw
- [#218300](https://github.com/openclaw/openclaw/pull/218300) fix(slack): return final answers to the DM after an acknowledgement
- [#217973](https://github.com/openclaw/openclaw/pull/217973) improve: identify where completed chats get stuck
- [#218319](https://github.com/openclaw/openclaw/pull/218319) fix: keep Azure image generation on its configured API key
- [#217323](https://github.com/openclaw/openclaw/pull/217323) fix: keep Telegram typing indicators working when another request is canceled
- [#218275](https://github.com/openclaw/openclaw/pull/218275) fix: stop promising delivery for private harness replies
- [#218291](https://github.com/openclaw/openclaw/pull/218291) fix: recognize newly installed skills on paired nodes
- [#218292](https://github.com/openclaw/openclaw/pull/218292) feat(sessions): let administrators permanently purge an exact session
- [#210521](https://github.com/openclaw/openclaw/pull/210521) fix: cancel MCP proxy requests without waiting for startup
- [#218318](https://github.com/openclaw/openclaw/pull/218318) fix(acpx): apply thinking levels for every ACP agent that offers them
- [#218294](https://github.com/openclaw/openclaw/pull/218294) perf(doctor): stop Doctor contract captures from copying unimported dependency trees
- [#218295](https://github.com/openclaw/openclaw/pull/218295) feat(config): make trajectory retention byte budget configurable
- [#218288](https://github.com/openclaw/openclaw/pull/218288) fix: transcribe audio with per-model header secrets
- [#218278](https://github.com/openclaw/openclaw/pull/218278) fix: recover Quick Chat side answers completed while offline
- [#215326](https://github.com/openclaw/openclaw/pull/215326) chore(deepgram): remove prose from file transcription paths
- [#218285](https://github.com/openclaw/openclaw/pull/218285) fix: keep queued Discord answers when starter lookups fail
- [#218297](https://github.com/openclaw/openclaw/pull/218297) fix: keep titles and summaries working for OpenAI models the default Codex runtime does not list
- [#218282](https://github.com/openclaw/openclaw/pull/218282) fix(discord): include forwarded images when replying
- [#218283](https://github.com/openclaw/openclaw/pull/218283) fix: keep trajectory retention running during ordinary chat activity
- [#216005](https://github.com/openclaw/openclaw/pull/216005) improve(gateway): skip offline doctor and migration-writer imports during startup
- [#218274](https://github.com/openclaw/openclaw/pull/218274) fix(acp): show side-question answers in editor clients
- [#213304](https://github.com/openclaw/openclaw/pull/213304) fix: speed up MCP startup when a configured tool goes missing
- [#218284](https://github.com/openclaw/openclaw/pull/218284) fix(ui): carry desktop audio over OpenClaw ID remote access
- [#218089](https://github.com/openclaw/openclaw/pull/218089) fix: unblock chat after a stalled computer close
- [#218238](https://github.com/openclaw/openclaw/pull/218238) fix(worktrees): cap session branch slugs at 40 characters
- [#197703](https://github.com/openclaw/openclaw/pull/197703) fix(codex): Gateway main thread stalls when a turn streams long reasoning
- [#202813](https://github.com/openclaw/openclaw/pull/202813) fix(discord): persist /codex detach and rebind from another plugin instance
- [#218192](https://github.com/openclaw/openclaw/pull/218192) refactor(agents): pick each candidate's CLI or embedded route once in the fallback loop
- [#214854](https://github.com/openclaw/openclaw/pull/214854) fix(models): treat a provider's declared regional endpoints as one catalog route
- [#218266](https://github.com/openclaw/openclaw/pull/218266) fix(sessions): stop duplicating cold transcripts on delete
- [#218271](https://github.com/openclaw/openclaw/pull/218271) fix(ui): carry side-panel canvas documents over OpenClaw ID remote access
- [#216393](https://github.com/openclaw/openclaw/pull/216393) fix(linux): offer the bundled runtime switch in Manage Gateways without a tray
- [#218264](https://github.com/openclaw/openclaw/pull/218264) fix: keep exit-triggered automations from missing a run when SQLite is busy
- [#218252](https://github.com/openclaw/openclaw/pull/218252) fix(secrets): preserve auth profiles saved during apply preflight
- [#217390](https://github.com/openclaw/openclaw/pull/217390) fix: skip unused plugin setup for MCP runs with an empty tool grant
- [#218255](https://github.com/openclaw/openclaw/pull/218255) fix: deliver deferred webhooks past scheduled plugin commands
- [#204687](https://github.com/openclaw/openclaw/pull/204687) fix(codex): replay overlength tool call ids under a short hashed id
- [#218260](https://github.com/openclaw/openclaw/pull/218260) fix(gateway): publish HEAD to the session branch after a local rename
- [#218096](https://github.com/openclaw/openclaw/pull/218096) fix: archive subagent descendants with their parent session
- [#218050](https://github.com/openclaw/openclaw/pull/218050) fix: explain when Models saves a key outside the account order
- [#217516](https://github.com/openclaw/openclaw/pull/217516) fix(sessions): avoid copying unrequested snapshots on transcript appends
- [#217959](https://github.com/openclaw/openclaw/pull/217959) fix: continue tool-using turns after an authentication failure
- [#218250](https://github.com/openclaw/openclaw/pull/218250) fix(acpx): fall back when Antigravity asks to verify the Google account
- [#218212](https://github.com/openclaw/openclaw/pull/218212) fix: keep frozen launcher IPC checks within their deadline
- [#218093](https://github.com/openclaw/openclaw/pull/218093) fix: keep sandbox workspace operations moving during dependency builds
- [#202096](https://github.com/openclaw/openclaw/pull/202096) fix(windows): report a Startup-folder login item as itself in gateway status
- [#218239](https://github.com/openclaw/openclaw/pull/218239) fix: connect the desktop viewer over OpenClaw ID remote access
- [#195799](https://github.com/openclaw/openclaw/pull/195799) fix: stop showing unknown Ollama models as unavailable
- [#218235](https://github.com/openclaw/openclaw/pull/218235) fix(acpx): keep screenshots when switching back to an ACP model
- [#218209](https://github.com/openclaw/openclaw/pull/218209) fix(browser): keep CLI registration from loading media runtime
- [#217885](https://github.com/openclaw/openclaw/pull/217885) feat: give Knowledge importers a recoverable bulk claim writer
- [#208950](https://github.com/openclaw/openclaw/pull/208950) fix: stop memory indexing from hanging when an OpenAI batch upload or download stalls
- [#218061](https://github.com/openclaw/openclaw/pull/218061) fix: stream the browser panel's live view over OpenClaw ID remote access
- [#218230](https://github.com/openclaw/openclaw/pull/218230) chore(i18n): refresh native locales
- [#204119](https://github.com/openclaw/openclaw/pull/204119) fix: voicecall expose --mode off leaves the Tailscale address published
- [#196714](https://github.com/openclaw/openclaw/pull/196714) fix(templates): Template Add creates an agent with a reserved system ID that cannot be deleted
- [#204125](https://github.com/openclaw/openclaw/pull/204125) fix: MiniMax Talk calls the global server for China-region accounts
- [#204121](https://github.com/openclaw/openclaw/pull/204121) fix: WhatsApp and Discord upload voice notes that audio scope rules deny
- [#218086](https://github.com/openclaw/openclaw/pull/218086) fix(worktrees): safely resume interrupted checkout cleanup
- [#218202](https://github.com/openclaw/openclaw/pull/218202) fix: prepare decision test workers before request deadlines
- [#218213](https://github.com/openclaw/openclaw/pull/218213) docs(agents): time-of-use authority checks through one owner, before the effect
- [#218060](https://github.com/openclaw/openclaw/pull/218060) fix: explain plugin pages that can't open over OpenClaw ID remote access
- [#206577](https://github.com/openclaw/openclaw/pull/206577) fix: explain unreachable sandbox in Files HTML preview
- [#217223](https://github.com/openclaw/openclaw/pull/217223) fix(macos): explain unreachable dashboard sign-in addresses
- [#218153](https://github.com/openclaw/openclaw/pull/218153) docs(release): clarify gate approvals and backport decisions
- [#218129](https://github.com/openclaw/openclaw/pull/218129) improve: collapse the sidebar when the page beside Home gets too narrow
- [#218176](https://github.com/openclaw/openclaw/pull/218176) chore(ui): refresh control ui locales
- [#218183](https://github.com/openclaw/openclaw/pull/218183) fix: keep delivered messages out of the Chat queue
- [#200765](https://github.com/openclaw/openclaw/pull/200765) fix: keep active agents visible with auxiliary SQLite recovery holds
- [#214927](https://github.com/openclaw/openclaw/pull/214927) fix: let update restore roll back PostgreSQL installs that never recorded an update
- [#214924](https://github.com/openclaw/openclaw/pull/214924) fix: record update history when a supervisor finishes an update on PostgreSQL
- [#218156](https://github.com/openclaw/openclaw/pull/218156) chore(release): print next action for pending publication gates
- [#218141](https://github.com/openclaw/openclaw/pull/218141) fix(agents): read an oversized fork source with tool-result bodies omitted
- [#218188](https://github.com/openclaw/openclaw/pull/218188) fix(sdk): preserve skill descriptions for legacy plugin callers
- [#218182](https://github.com/openclaw/openclaw/pull/218182) test(ci): remove release documentation text matching
- [#216829](https://github.com/openclaw/openclaw/pull/216829) fix(sqlite): leave failed first schema admission cold
- [#216830](https://github.com/openclaw/openclaw/pull/216830) test(ui): wait for initial transcript placement before terminal handoff
- [#216839](https://github.com/openclaw/openclaw/pull/216839) fix(qa-lab): test delegated approvals through Review change
- [#217939](https://github.com/openclaw/openclaw/pull/217939) fix: deliver finished helper results in chats on native runtimes
- [#216906](https://github.com/openclaw/openclaw/pull/216906) test: stabilize skill reader and provider reconciliation tests
- [#216860](https://github.com/openclaw/openclaw/pull/216860) test: stabilize cron, chat readiness, and worker replay fixtures
- [#217272](https://github.com/openclaw/openclaw/pull/217272) fix(gateway): isolate the Terra Ultra handoff from other probes
- [#217271](https://github.com/openclaw/openclaw/pull/217271) fix(gateway): keep the media cleanup test independent of other runs
- [#218097](https://github.com/openclaw/openclaw/pull/218097) fix: fail npm preflight on Plugin SDK declaration overages
- [#218058](https://github.com/openclaw/openclaw/pull/218058) fix: show hosted canvas documents in chat over OpenClaw ID remote access
- [#215685](https://github.com/openclaw/openclaw/pull/215685) feat(release): announce verified OpenClaw releases in Discord
- [#218135](https://github.com/openclaw/openclaw/pull/218135) fix: admit waiver-only tooling for extended-stable plugin preflight
- [#218171](https://github.com/openclaw/openclaw/pull/218171) fix: name ACP chats with the agent's model route
- [#217505](https://github.com/openclaw/openclaw/pull/217505) fix: let recurring automations recover after their result could not be saved
- [#215143](https://github.com/openclaw/openclaw/pull/215143) feat: speed up qualified local models with draft companions
- [#218162](https://github.com/openclaw/openclaw/pull/218162) chore: update the lazy Home loading test for the right-docked Home panel
- [#218138](https://github.com/openclaw/openclaw/pull/218138) fix: exercise subagent Stop when Gateway tests use minimal startup
- [#218146](https://github.com/openclaw/openclaw/pull/218146) fix: show completed tools after a busy ACP turn reconnects
- [#218134](https://github.com/openclaw/openclaw/pull/218134) fix(acp): deliver queued editor replies after reconnect
- [#217972](https://github.com/openclaw/openclaw/pull/217972) improve: reuse Gemini prompt prefixes across new chats
- [#217628](https://github.com/openclaw/openclaw/pull/217628) test(gateway): wait for reload, config, chat and catalog completion
- [#218076](https://github.com/openclaw/openclaw/pull/218076) fix: make saved-admission CI wait for replay enqueue
- [#218132](https://github.com/openclaw/openclaw/pull/218132) test(gateway): restore the chat whitespace check on main
- [#218137](https://github.com/openclaw/openclaw/pull/218137) fix(acpx): stop native ACP turns whose agent goes silent
- [#217985](https://github.com/openclaw/openclaw/pull/217985) fix: report accurate prompt cache hit rates after multi-call turns
- [#215064](https://github.com/openclaw/openclaw/pull/215064) fix: keep Steer available for queued chat messages
- [#217958](https://github.com/openclaw/openclaw/pull/217958) fix: keep refreshed accounts available after a late auth failure
- [#217833](https://github.com/openclaw/openclaw/pull/217833) test(release): stabilize backport follow-up commit dates
- [#217859](https://github.com/openclaw/openclaw/pull/217859) fix(release): only look up child reuse for release child roles
- [#217714](https://github.com/openclaw/openclaw/pull/217714) fix(agents): stabilize cleanup burst admission test
- [#217713](https://github.com/openclaw/openclaw/pull/217713) fix(test): keep Claude E2E fixtures first on PATH
- [#217627](https://github.com/openclaw/openclaw/pull/217627) test(gateway): wait for session title and restart settlement
- [#217621](https://github.com/openclaw/openclaw/pull/217621) test(gateway): wait for managed Codex spawn evidence
- [#217438](https://github.com/openclaw/openclaw/pull/217438) fix: stabilize Control UI chat and Web Push checks
- [#217919](https://github.com/openclaw/openclaw/pull/217919) fix: stop long CLI runs from holding old tool sets in Gateway memory
- [#217840](https://github.com/openclaw/openclaw/pull/217840) test: forward-port beta.3 flake fixes (launchd, Slack fixture, cron seed, Codex catalog)
- [#217832](https://github.com/openclaw/openclaw/pull/217832) test(gateway): bind release regressions to fixture lifetimes
- [#217819](https://github.com/openclaw/openclaw/pull/217819) fix(qa): hold the Telegram preview through policy reload
- [#217837](https://github.com/openclaw/openclaw/pull/217837) fix(qa): stop cross-session cost swings from failing live cache checks
- [#217861](https://github.com/openclaw/openclaw/pull/217861) fix: make recovery after a repetition stop opt-in per model
- [#218043](https://github.com/openclaw/openclaw/pull/218043) fix(agents): load skills and memory only for knowledge the task lacks
- [#217836](https://github.com/openclaw/openclaw/pull/217836) fix(install): keep probe watchdogs from cleaning installer state
- [#217829](https://github.com/openclaw/openclaw/pull/217829) test(cron): isolate MCP exclusion probes from cold core tools
- [#217826](https://github.com/openclaw/openclaw/pull/217826) test(muse): let the fixture own attempt cancellation
- [#217824](https://github.com/openclaw/openclaw/pull/217824) test(ui): stabilize Markdown controls and session link titles

#### 🐛 New Issues
- [#218094](https://github.com/openclaw/openclaw/issues/218094) [Bug]: Codex cron run that recorded no_change still fails on a shell search with no match `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#217661](https://github.com/openclaw/openclaw/issues/217661) [Bug]: Plugin reload whose new generation fails register can't roll back: reply dispatch unpublished, Gateway restarts without the plugin `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬4
- [#218244](https://github.com/openclaw/openclaw/issues/218244) [Bug]: While an automation runs, its page shows the previous run's red notice as current and no elapsed time `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬3
- [#218251](https://github.com/openclaw/openclaw/issues/218251) [Bug]: macOS 2026.12.7 to 2026.12.8 update times out in "restarting" with no terminal state, 75.7 GB of unretired pre-startup-migration originals make update cleanup appear hung `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#218142](https://github.com/openclaw/openclaw/issues/218142) [Bug]: Spawned ACP child sessions may report the parent's model as inherited `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#217883](https://github.com/openclaw/openclaw/issues/217883) [Bug]: Git-to-npm beta update reports success while configured SMS loses its plugin `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#217697](https://github.com/openclaw/openclaw/issues/217697) [Bug]: Repeated models.list RPC calls and session-row projection stall the Gateway main thread `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬3
- [#217884](https://github.com/openclaw/openclaw/issues/217884) [Bug]: SMS SecretRef failure during live plugin activation leaves Gateway readiness at 503 `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:auth-provider` 💬3
- [#218277](https://github.com/openclaw/openclaw/issues/218277) Slack Agent View debounce drops earlier replies’ active-channel context `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#218261](https://github.com/openclaw/openclaw/issues/218261) [Bug]: On main, Antigravity subagents and tool-limited chats can't use any OpenClaw tool `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#218172](https://github.com/openclaw/openclaw/issues/218172) [Bug]: Stale gateway-owner lease pins a reused Windows PID and blocks every Gateway start; doctor --fix does not clear it `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:crash-loop` 💬2
- [#218269](https://github.com/openclaw/openclaw/issues/218269) Slack: opt-in auto-join for newly created public channels `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#217736](https://github.com/openclaw/openclaw/issues/217736) Mid-turn HTTP 401 after settled tool calls bypasses OAuth refresh (#213333), profile rotation, and model fallback (replay_unsafe + rate_limit-only settled_tools_fallback) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬2
- [#218245](https://github.com/openclaw/openclaw/issues/218245) [Bug]: Data point on the same mechanism after the fix era (Linux, 2026.12.4 stable) — the practical effect of the workspace walk survived upgrading; only physically moving the files out helped. `bug` `bug:crash` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#218231](https://github.com/openclaw/openclaw/issues/218231) [Bug]: Automation created on one channel cannot read another channel that its creator can read live ("requires matching recorded creator origin") `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#218186](https://github.com/openclaw/openclaw/issues/218186) Control UI: bulk Archive counts protected main chat as archived `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#218148](https://github.com/openclaw/openclaw/issues/218148) [Bug]: Gemini 4 Neon and Hydrogen default to medium thinking instead of Google's documented high `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#217994](https://github.com/openclaw/openclaw/issues/217994) [Feature]: Resume a blocked Goal automatically when the user replies in that session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#217899](https://github.com/openclaw/openclaw/issues/217899) [Bug]: gateway(update.run) promises "You'll get a message here when it's done" even when lifecycle notices are skipped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#217986](https://github.com/openclaw/openclaw/issues/217986) `devices list`/`approve` offline fallback needs a dummy `--token` when no Gateway credentials are saved `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#217995](https://github.com/openclaw/openclaw/issues/217995) Linux: CLI live-session memory guard uses os.freemem() (MemFree), so it refuses sessions while plenty of memory is available `bug` `bug:behavior` `P2` `issue-rating: 🦪 silver shellfish` 💬2
- [#217966](https://github.com/openclaw/openclaw/issues/217966) `security audit` assumes an unset `gateway.bind` is loopback inside containers, where the Gateway binds 0.0.0.0 `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬2
- [#217765](https://github.com/openclaw/openclaw/issues/217765) Discord realtime voice: speech right after join is ignored while the realtime session connects `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#217729](https://github.com/openclaw/openclaw/issues/217729) [Bug]: Telegram DM gets a literal "NO_REPLY" when an inbound turn's body is exactly NO_REPLY (no model call); cancelling it in message_sending then sends "No answer was returned…" `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#217722](https://github.com/openclaw/openclaw/issues/217722) Reply watchdog appends run-failed-before-reply ('Your request couldn't be completed.') when post-run cleanup_pending stalls after a stopReason='stop' reply is already persisted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#217706](https://github.com/openclaw/openclaw/issues/217706) Positive Feedback: Significant Performance Improvements in v2026.12.7 💬2
- [#217662](https://github.com/openclaw/openclaw/issues/217662) [Feature]: agent-guidance: configurable per-file limit, and keep the loaded snapshot when files fail validation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#217624](https://github.com/openclaw/openclaw/issues/217624) Isolated cron announce lands mid-turn in its delivery chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#218360](https://github.com/openclaw/openclaw/issues/218360) [Feature]: /private for DM sessions that are never saved to memory `clawsweeper:intake:feature` 💬1
- [#218276](https://github.com/openclaw/openclaw/issues/218276) Plugin forks lose the selected Claude account when the native transcript is missing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218350](https://github.com/openclaw/openclaw/issues/218350) [Feature]: iOS — open the sidebar with a content swipe on top-level pages `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#218253](https://github.com/openclaw/openclaw/issues/218253) Claude CLI fork from a completed reply loses its screenshot when a later parent tool call is pending `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218349](https://github.com/openclaw/openclaw/issues/218349) [Bug]: Feishu routes /codex bind approval clicks to the agent as plain text `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218220](https://github.com/openclaw/openclaw/issues/218220) Webhook queues deferred wakes for schedules whose run times miss their active hours `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218345](https://github.com/openclaw/openclaw/issues/218345) Bug: npm-installed OpenClaw updates the enclosing checkout instead of its own package `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#218342](https://github.com/openclaw/openclaw/issues/218342) sessions_spawn: user-listed OpenAI model loses its ChatGPT route in 2026.12.7 (conflicting-official-openai-route) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218030](https://github.com/openclaw/openclaw/issues/218030) Custom `logging.redactPatterns` turns off header, URL and CLI-token masking the docs say always apply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#218100](https://github.com/openclaw/openclaw/issues/218100) Incident-response docs say to rotate Gateway auth but not to review paired devices, whose tokens survive rotation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#218247](https://github.com/openclaw/openclaw/issues/218247) Telegram queued Claude CLI replies lose selected-text quotes `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#218338](https://github.com/openclaw/openclaw/issues/218338) macOS Git reinstall leaves the saved Gateway LaunchAgent serving the previous release `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#218336](https://github.com/openclaw/openclaw/issues/218336) [Feature]: Reset-aware Codex quota insights from account-scoped native observations `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218301](https://github.com/openclaw/openclaw/issues/218301) Azure image generation uses OPENAI_API_KEY instead of the configured Azure apiKey `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#218330](https://github.com/openclaw/openclaw/issues/218330) [Feature]: Durable admission receipts for native subagent dispatch `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#218328](https://github.com/openclaw/openclaw/issues/218328) cron and auth profiles wait for one account's multi-day rate-limit reset even when other accounts could answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#218254](https://github.com/openclaw/openclaw/issues/218254) Paired-node Go skill install succeeds but skills.status still reports the binary missing `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#218321](https://github.com/openclaw/openclaw/issues/218321) Linux Gateway accumulates over 53,000 open file descriptors in 22 hours `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#218248](https://github.com/openclaw/openclaw/issues/218248) Fork from here silently drops an accepted 6 MiB PDF `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218125](https://github.com/openclaw/openclaw/issues/218125) [Bug]: acpx: "ACP handle no longer owns this runtime record." fails background session_state notice turns without handle refresh or retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#218311](https://github.com/openclaw/openclaw/issues/218311) Outbound recovery inspects one queued delivery 120 times during a single ten-minute backoff `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218309](https://github.com/openclaw/openclaw/issues/218309) gateway: deferred agent prewarm aborts sidecars.model-runtime startup publication with uncaught AbortError (gateway.startup_failed) `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` `impact:crash-loop` 💬1
- [#218236](https://github.com/openclaw/openclaw/issues/218236) agent --local can exit successfully after its timeout while waiting for a yielded exec `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218315](https://github.com/openclaw/openclaw/issues/218315) [Bug]: Owner messages queue indefinitely behind long subagent-completion turns in web chat (steering runtime_rejected), and Stop discards them `bug` `P1` `impact:session-state` `impact:message-loss` 💬1
- [#218243](https://github.com/openclaw/openclaw/issues/218243) infer audio transcribe fails on a per-model request header SecretRef before uploading audio `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218227](https://github.com/openclaw/openclaw/issues/218227) Linux Quick Chat loses a side answer completed offline after Send is acknowledged `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218305](https://github.com/openclaw/openclaw/issues/218305) Native retained squash reports an unchanged fork branch as changed when REST omits its deletion setting `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218229](https://github.com/openclaw/openclaw/issues/218229) Discord queued tagged answers are rejected when the thread-starter lookup fails `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#218303](https://github.com/openclaw/openclaw/issues/218303) Regression 2026.12.7: stored toolResult envelope.idempotencyKey re-stamped on every run, invalidating prompt cache in long-lived sessions `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#218298](https://github.com/openclaw/openclaw/issues/218298) [Bug]: ChatGPT Sites temporary Git credential handoff blocked by Gateway 2026.12.4 `bug` `regression` `P2` `impact:ux-friction` 💬1
- [#218296](https://github.com/openclaw/openclaw/issues/218296) Windows: updating a Startup-folder login-item install leaves the Gateway stopped `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#218234](https://github.com/openclaw/openclaw/issues/218234) Claude and Cursor bundle commands still appear for an agent with an empty skill allowlist `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218201](https://github.com/openclaw/openclaw/issues/218201) ACP client silently drops successful /btw answers `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#218280](https://github.com/openclaw/openclaw/issues/218280) Session archive times out waiting for the final save of a cancelled completion run `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬1
- [#218184](https://github.com/openclaw/openclaw/issues/218184) Saved MCP tool aliases can call a different operation after catalog changes `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#218272](https://github.com/openclaw/openclaw/issues/218272) [Feature]: Attach (or flag) a standalone MEDIA: line wrapped in Markdown emphasis instead of delivering it as prose `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218226](https://github.com/openclaw/openclaw/issues/218226) Exit-triggered automation loses its run when the SQLite writer is busy `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218224](https://github.com/openclaw/openclaw/issues/218224) secrets: preserve profiles saved while apply awaits preflight `P1` `clawsweeper:source-repro` `impact:data-loss` `impact:auth-provider` 💬1
- [#218267](https://github.com/openclaw/openclaw/issues/218267) test: sessions-create native-consent cases fail on main (acp-opencode runtime not supported) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218216](https://github.com/openclaw/openclaw/issues/218216) Deferred webhook stays attached to a finished plugin command and misses the next reminder `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218268](https://github.com/openclaw/openclaw/issues/218268) Is there a supported way to bind one Slack request to one named desktop action? `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#218256](https://github.com/openclaw/openclaw/issues/218256) P1: Gateway startup fails fast while a CLI schema lease is releasing the state lock `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218242](https://github.com/openclaw/openclaw/issues/218242) acpx: hung session/prompt after final output wedges session in stale_session_state (observe_only recovery + chat.abort fails to release) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#218241](https://github.com/openclaw/openclaw/issues/218241) gateway: session-wide chat.abort (no runId) wipes queued session_pending_inputs while sessions.send reports status="started" on queued fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217895](https://github.com/openclaw/openclaw/issues/217895) Retained transcript corpus inventory reads participant rows it does not use `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#218133](https://github.com/openclaw/openclaw/issues/218133) One-shot automation loses a queued webhook when the Gateway stops before notice processing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218237](https://github.com/openclaw/openclaw/issues/218237) Session turns abort with `Background result placement payload is unavailable: <entryId>` — one dangling placement pointer kills every later turn `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#218215](https://github.com/openclaw/openclaw/issues/218215) Skip oversized workspace files instead of blocking the next sandbox turn `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218128](https://github.com/openclaw/openclaw/issues/218128) Control UI: the page between the sidebar and the Home dock gets too narrow in smaller windows `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218205](https://github.com/openclaw/openclaw/issues/218205) [Bug]: claude-cli reports result-required NO_REPLY as "The AI service returned an empty reply" instead of a missing result `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218210](https://github.com/openclaw/openclaw/issues/218210) Deferred webhook notices become stranded after automation edits that leave the schedule unchanged `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#217687](https://github.com/openclaw/openclaw/issues/217687) [Bug]: Session forks read an over-budget source history unbounded, so Skill Workshop reviews compact it away `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218190](https://github.com/openclaw/openclaw/issues/218190) [Bug]: /think adaptive on Gemini 3/4 Interactions sends thinking_level high instead of letting Google choose `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218191](https://github.com/openclaw/openclaw/issues/218191) [Bug]: New session saves the default model as a sticky pick, so new chats keep an old model after the gateway default changes `clawsweeper:intake:bug` 💬1
- [#218149](https://github.com/openclaw/openclaw/issues/218149) Control UI: clicking Send during prompt recall submits the previous prompt `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218150](https://github.com/openclaw/openclaw/issues/218150) doctor --fix loses the Node installation offer after managed-update forwarding `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218168](https://github.com/openclaw/openclaw/issues/218168) Automations self-scope error doesn't say which actions still work (e.g. next_check) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218165](https://github.com/openclaw/openclaw/issues/218165) Wear OS: let Watch Live keep running when the screen turns off `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#218161](https://github.com/openclaw/openclaw/issues/218161) Control UI E2E: lazy Home loading test still expects the old Home dock sizes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218157](https://github.com/openclaw/openclaw/issues/218157) Home dock recovery E2E expects obsolete panel dimensions `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#218126](https://github.com/openclaw/openclaw/issues/218126) [Bug]: ui(chat): inline "Couldn't finish this reply" notice omits timestamp and historical/recovered state after later turns succeed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#218136](https://github.com/openclaw/openclaw/issues/218136) Subagent Stop test waits 120 seconds for a child that failed to start `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218123](https://github.com/openclaw/openclaw/issues/218123) ACP editor leaves a finished tool running when later calls evict its reconnect events `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#218101](https://github.com/openclaw/openclaw/issues/218101) Docs list of host-local media send types omits archives (gzip, zip, tar, 7z), which are allowed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217764](https://github.com/openclaw/openclaw/issues/217764) [Feature]: Add opt-in Exa search without an API key `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#218122](https://github.com/openclaw/openclaw/issues/218122) ACP drops a queued follow-up reply after reconnecting with a lost send acknowledgement `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#218143](https://github.com/openclaw/openclaw/issues/218143) [Bug]: openclaw sessions may request a models.list catalog for a synthetic acpx provider `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218131](https://github.com/openclaw/openclaw/issues/218131) [Feature]: Code Mode MCP namespaces: suggest the real name on a missing member and support describe() on namespace functions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218115](https://github.com/openclaw/openclaw/issues/218115) [Bug]: openclaw-weixin message delivery false positive - success returned but message never arrives `bug` `bug:behavior` `P2` `impact:message-loss` 💬1
- [#217737](https://github.com/openclaw/openclaw/issues/217737) Mid-turn 401 from an already-superseded OAuth token puts a freshly-refreshed healthy auth profile into cooldownReason='auth' `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#217724](https://github.com/openclaw/openclaw/issues/217724) [Feature]: Add Verda Inference as a provider plugin `enhancement` `P3` `impact:ux-friction` 💬1
- [#217916](https://github.com/openclaw/openclaw/issues/217916) Gateway keeps every MCP loopback tool set from a CLI run reachable until the run ends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217860](https://github.com/openclaw/openclaw/issues/217860) [Bug]: A repetition stop after completed tool work ends the run instead of continuing from the cleaned transcript `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217660](https://github.com/openclaw/openclaw/issues/217660) WhatsApp queued follow-ups lose admitted group context after a Gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217728](https://github.com/openclaw/openclaw/issues/217728) Chat-channel and TUI `/usage cost` render one-shot partial results; the Control UI converges via #217078 `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217905](https://github.com/openclaw/openclaw/issues/217905) Import from Memory marks partially read notes complete and skips them on retry `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217721](https://github.com/openclaw/openclaw/issues/217721) Adding a new auth profile when auth.order.<provider> already exists silently excludes the profile (excluded_by_auth_order) `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#218110](https://github.com/openclaw/openclaw/issues/218110) [Feature]: Use jev to optimize the context handed to the llm `enhancement` `P3` 💬1
- [#218091](https://github.com/openclaw/openclaw/issues/218091) `secrets audit` misses plaintext `gateway.controlUi.github.token`, `gateway.remote.edgeAuth` headers and storage encryption passphrases `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#218109](https://github.com/openclaw/openclaw/issues/218109) typesafe plugin: strict field-count validation breaks with Lemonade /v1/systemone truncated field `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218107](https://github.com/openclaw/openclaw/issues/218107) [Bug]: Cloud worker turns never load configured MCP servers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217907](https://github.com/openclaw/openclaw/issues/217907) Import from Memory needs a manual retry after a Gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218056](https://github.com/openclaw/openclaw/issues/218056) Support conflict-safe, scoped agent workspace memory writes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:session-state` 💬1
- [#218098](https://github.com/openclaw/openclaw/issues/218098) Linux AppImage: WebKit renderer watchdog traps after UI disconnect `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬1
- [#218088](https://github.com/openclaw/openclaw/issues/218088) [Feature]: Let operators add host-specific guidance to the exec reviewer prompt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#218083](https://github.com/openclaw/openclaw/issues/218083) [Bug]: ACP control sync drops a requested thinking level advertised after model selection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217726](https://github.com/openclaw/openclaw/issues/217726) Automations: cross-agent creation from admin WebChat is rejected with misleading admin/owner guidance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217954](https://github.com/openclaw/openclaw/issues/217954) `hooks.path: "//"` passes the `/` startup guard and audit, then shadows every later HTTP route `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217744](https://github.com/openclaw/openclaw/issues/217744) [Bug]: secrets apply scrubs the .env line an env-source SecretRef resolves from, and top-level scrubEnv is silently ignored (options only read from plan.options) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217872](https://github.com/openclaw/openclaw/issues/217872) [Bug]: Trailing blank lines in assistant text are replayed to the model and grow each tool step `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218045](https://github.com/openclaw/openclaw/issues/218045) [Bug]: Usage overview fails on PostgreSQL with instr() error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218033](https://github.com/openclaw/openclaw/issues/218033) `openclaw logs` drops `_meta` (level, logger) from records whose message contains a URL credential `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217685](https://github.com/openclaw/openclaw/issues/217685) Gateway service that bypasses the launcher makes app startup wait forever; install --force cannot repair it `bug` `regression` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#218036](https://github.com/openclaw/openclaw/issues/218036) [Bug]: Unrelated plugin hot-reload handover aborts reply with "Plugin memory-core is retiring" `bug` `P2` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#218074](https://github.com/openclaw/openclaw/issues/218074) Flaky tests seen in 2026.12.12-beta.1 release validation `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#218071](https://github.com/openclaw/openclaw/issues/218071) Plugin reference is dropped when its conversation is already visible `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217635](https://github.com/openclaw/openclaw/issues/217635) [Bug]: A stdio MCP server’s own openWorldHint:false stops turn taint, so a stdio bridge to a remote server passes its results as trusted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#218019](https://github.com/openclaw/openclaw/issues/218019) `security audit` reports `bind: "custom"` with `customBindHost: "127.0.0.1"` as non-loopback (3 criticals) `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#218055](https://github.com/openclaw/openclaw/issues/218055) Cold-storage maintenance status drops acknowledged transcript counts after a later failure `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#218053](https://github.com/openclaw/openclaw/issues/218053) [Feature]: Control UI mobile web: visible command-palette (search) button on the chat page — magnifying glass missing on phones `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217976](https://github.com/openclaw/openclaw/issues/217976) Synology Chat accepts `dmPolicy: "pairing"` and is listed as pairing-capable, but never issues a code and rejects every sender `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217906](https://github.com/openclaw/openclaw/issues/217906) Import from Memory stalls on Dreaming diaries and saves the same observation twice `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#217734](https://github.com/openclaw/openclaw/issues/217734) [Feature]: Allow owner-consented subagent spawns on host-only ACP harnesses without being blocked by default subagentPolicy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#218044](https://github.com/openclaw/openclaw/issues/218044) [Feature]: CarPlay support for the iOS app – proposal for a joint, bounded implementation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218034](https://github.com/openclaw/openclaw/issues/218034) [Bug]: Cron condition checks can stay without MCP tools after a remote server's first connection fails, even once it is back `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218035](https://github.com/openclaw/openclaw/issues/218035) OpenAI egress tests still expect raw session cache keys `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218003](https://github.com/openclaw/openclaw/issues/218003) `security audit` and `--fix` ignore agents with a custom `agentDir` `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#218008](https://github.com/openclaw/openclaw/issues/218008) `browser.remote_cdp_http` misses per-profile `ws://` CDP URLs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#217989](https://github.com/openclaw/openclaw/issues/217989) `security audit` reports nothing for default-open Twitch and ClickClack `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#218027](https://github.com/openclaw/openclaw/issues/218027) Git updates ignore an explicit release tag and can install main `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#217988](https://github.com/openclaw/openclaw/issues/217988) Root `dmPolicy`/`groupPolicy` don't reach named accounts on IRC, LINE, Nextcloud Talk, SMS and Zalo Personal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#218023](https://github.com/openclaw/openclaw/issues/218023) [Bug]: Defaulted Full access asks to approve an unchanged autoApproveChanges policy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#218016](https://github.com/openclaw/openclaw/issues/218016) Read-only Doctor config tests expect an empty safe-bin profile `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217998](https://github.com/openclaw/openclaw/issues/217998) ci: boat-xlarge job reruns never get a runner `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#218001](https://github.com/openclaw/openclaw/issues/218001) [Docs Bug]: Bun compatibility history labels 23 shipped changes "Unreleased (main)" `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217996](https://github.com/openclaw/openclaw/issues/217996) `security audit --deep` never scans npm-installed or `--link` plugins `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217991](https://github.com/openclaw/openclaw/issues/217991) Update failure: requested (2026.11.7) `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#217984](https://github.com/openclaw/openclaw/issues/217984) Session fork rejects its captured prompt checkpoint when the parent appends a message `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#217947](https://github.com/openclaw/openclaw/issues/217947) `security audit` doesn't warn about `name:`/`username:` entries in `tools.elevated.allowFrom` `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217963](https://github.com/openclaw/openclaw/issues/217963) [Feature]: Support AirPods press-to-mute in iOS Live Voice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217918](https://github.com/openclaw/openclaw/issues/217918) `security audit` `open_channels_with_exec` stays critical when exec is denied by tool policy and disagrees with `open_groups_with_runtime_or_fs` `security` `P2` `clawsweeper:source-repro` `impact:security` 💬1
- [#217964](https://github.com/openclaw/openclaw/issues/217964) Give decision_evaluate clear guidance on when to use it `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#217940](https://github.com/openclaw/openclaw/issues/217940) `security audit --fix` leaves nested group/topic `groupPolicy: "open"` in place and doesn't say so `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217950](https://github.com/openclaw/openclaw/issues/217950) [Bug]: Codex cold resume re-sends an unchanged thread_policy block, so a recurring job in a chat session grows it ~35k tokens a run `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217748](https://github.com/openclaw/openclaw/issues/217748) [Docs Bug]: Several pages still list Node 24.22.1+/26.12.1+ as the minimum after v2026.10.10 restored 24.16.0/26.1.0 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217912](https://github.com/openclaw/openclaw/issues/217912) `security audit --deep` skips the default-enabled browser plugin's security checks unless it has a `plugins.entries` entry `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217882](https://github.com/openclaw/openclaw/issues/217882) [Bug]: Cron names an isolated agent when a named session times out before its runner starts `bug` `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217931](https://github.com/openclaw/openclaw/issues/217931) Name the command in the in-place exec approval wait (lifecycle waiting-approval) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217935](https://github.com/openclaw/openclaw/issues/217935) GitHub publication options can reuse a queued session read after every caller has timed out `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#217936](https://github.com/openclaw/openclaw/issues/217936) [Bug]: A reply or reasoning block that only streams whitespace runs to 16,000 characters before it is stopped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217911](https://github.com/openclaw/openclaw/issues/217911) Cron trigger keeps calling a plugin tool from a reloaded plugin instance ("Plugin X was reloaded or disabled; use its current tools") `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#217917](https://github.com/openclaw/openclaw/issues/217917) [Bug]: In-turn `openclaw config set` on channel-reloading paths deadlocks channel reload for 300s and aborts the turn `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217920](https://github.com/openclaw/openclaw/issues/217920) [Bug]: Telegram plugin button handlers cannot edit a formatted message; edits show raw tags `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#217924](https://github.com/openclaw/openclaw/issues/217924) Control UI lets you confirm the same agent deletion twice while the first request is pending `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217904](https://github.com/openclaw/openclaw/issues/217904) [Feature]: Android opens oc-pair:// setup links (pre-filled pairing, still confirmed) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217903](https://github.com/openclaw/openclaw/issues/217903) [Feature]: Android node hosts system.run via the canonical node-host worker (mirror MacNodeHostWorker) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217889](https://github.com/openclaw/openclaw/issues/217889) [Bug]: ClickClack message-tool reply to a thread reply fails: 400 quoted message is not in this channel, conversation, or thread `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217838](https://github.com/openclaw/openclaw/issues/217838) `security audit` `fs.synced_dir` misses the macOS iCloud Drive folder (`Mobile Documents/com~apple~CloudDocs`) `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217877](https://github.com/openclaw/openclaw/issues/217877) [Bug]: ACP child done relay is dropped when its progress burst fills the 20-slot system-event queue, wedging the parent session `bug` `no-stale` `bug:behavior` `P1` 💬1
- [#217871](https://github.com/openclaw/openclaw/issues/217871) [Feature]: Let a replay-safe repetition stop advance to the configured fallback model `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217850](https://github.com/openclaw/openclaw/issues/217850) [Feature]: Pass current-message images to plugin-launched subagents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217828](https://github.com/openclaw/openclaw/issues/217828) [Feature]: Start Talk directly from a watchOS complication `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217846](https://github.com/openclaw/openclaw/issues/217846) Add Plivo Koyal as a text-to-speech provider `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#217823](https://github.com/openclaw/openclaw/issues/217823) Wiki ingest overwrites a source page when a NUL follows 4 KiB of text `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217825](https://github.com/openclaw/openclaw/issues/217825) Gateway startup accepts the example tokens and passwords the docs publish (e.g. Funnel `replace-me`), though the docs say published placeholders are rejected; `security audit` misses them too `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#217827](https://github.com/openclaw/openclaw/issues/217827) Trigger words Retry sends duplicate reads while loading `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217782](https://github.com/openclaw/openclaw/issues/217782) Scheduled dead-code check fails on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217632](https://github.com/openclaw/openclaw/issues/217632) tsdown-memory-admission: error suggests OPENCLAW_DOCKER_BUILD_TSDOWN_MAX_OLD_SPACE_MB, but readHeapOverride() only reads OPENCLAW_TSDOWN_MAX_OLD_SPACE_MB `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217767](https://github.com/openclaw/openclaw/issues/217767) Windows: Doctor cannot enter maintenance after a 12.7 upgrade `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217811](https://github.com/openclaw/openclaw/issues/217811) `strictInlineEval` still lets allowlisted `git` run commands without approval via `rebase -x`, `clone -u`, `credential.helper=!`, `diff.external`, `submodule foreach` and similar forms `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#217637](https://github.com/openclaw/openclaw/issues/217637) Activity: simpler home and a person profile with usage over time `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#217657](https://github.com/openclaw/openclaw/issues/217657) iOS briefly shows a blank transcript when opening a cached chat link `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217626](https://github.com/openclaw/openclaw/issues/217626) iOS repeats the initial history request when switching to a cached chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217804](https://github.com/openclaw/openclaw/issues/217804) [Bug]: Apple Watch node and Talk on Watch hold only when the paired iPhone's Wi-Fi and Bluetooth are disabled `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬1
- [#217794](https://github.com/openclaw/openclaw/issues/217794) [Bug]: Codex harness: words of an interrupted reply stay on screen after a message is steered into it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217785](https://github.com/openclaw/openclaw/issues/217785) [Bug]: Slack download-file should stage into the calling session's sandbox workspace when sandbox workspaceAccess is none/ro `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217763](https://github.com/openclaw/openclaw/issues/217763) [Feature]: Let agents steer web search with an objective `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217741](https://github.com/openclaw/openclaw/issues/217741) llama.cpp setup: the NVIDIA graphics card message is hard to understand `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217762](https://github.com/openclaw/openclaw/issues/217762) [Feature]: iOS: start new chats in a selected project `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217773](https://github.com/openclaw/openclaw/issues/217773) [Feature]: Start a new chat or voice input from the iOS Home Screen `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217766](https://github.com/openclaw/openclaw/issues/217766) [Feature]: Post to a room and start its bound local session in one explicit action `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217755](https://github.com/openclaw/openclaw/issues/217755) [Bug]: iOS Lock Screen Live Activity truncates the agent's question to one line above a full-width Answer button `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#217732](https://github.com/openclaw/openclaw/issues/217732) Control UI: hovering over the connected account avatar repeats its status `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217647](https://github.com/openclaw/openclaw/issues/217647) Control UI: docked side conversation leaves empty space on the left `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217747](https://github.com/openclaw/openclaw/issues/217747) [Bug]: macOS app chat reopens at the top instead of the latest messages (2026.12.5) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#217666](https://github.com/openclaw/openclaw/issues/217666) Control UI: Sessions page toolbars break in narrow content widths `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#217730](https://github.com/openclaw/openclaw/issues/217730) Secret egress proxy: plain HTTP returns 502 and macOS system Python 3.9 fails TLS to all hosts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:security` 💬1
- [#217725](https://github.com/openclaw/openclaw/issues/217725) [Docs Bug]: Clarify hosted MCP Relay pricing and free usage limits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217717](https://github.com/openclaw/openclaw/issues/217717) [Bug]: git-install dist junctions to memory-lancedb @lancedb deps point at cleaned .staging, breaking the plugin after every update `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217720](https://github.com/openclaw/openclaw/issues/217720) models.probe tears down ephemeral openclaw-auth-probe-* SQLite DB through global registry, failing unrelated Gateway RPCs with 'Agent database resources are closing' `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#217716](https://github.com/openclaw/openclaw/issues/217716) Let operators require explicit model grants for selected tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#217693](https://github.com/openclaw/openclaw/issues/217693) Chromium credential editor test can miss the unconfirmed-save warning `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#217695](https://github.com/openclaw/openclaw/issues/217695) [Feature]: Let iPhone voice notes run longer than 3 minutes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#217696](https://github.com/openclaw/openclaw/issues/217696) [Feature]: Let a cron script with toolsAllow "*" call every configured MCP server `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#218356](https://github.com/openclaw/openclaw/issues/218356) [Feature]: iOS: Widen the iPhone chat composer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision`
- [#218099](https://github.com/openclaw/openclaw/issues/218099) `openclaw mcp doctor` misses most literal secrets in MCP `env`/`headers` that `mcp show` redacts

#### 🔒 Closed Issues
- [#209164](https://github.com/openclaw/openclaw/issues/209164) [Feature]: Memory provenance silently removes USER.md and MEMORY.md from agent context; quarantine the change, not the file
- [#205202](https://github.com/openclaw/openclaw/issues/205202) [Bug]: 2026.11.9→2026.11.10 update blocked: candidate Doctor legacy-main migration throws 'cannot read legacy session store [redacted-path]'
- [#169428](https://github.com/openclaw/openclaw/issues/169428) Usage footer template: expose the auth profile (model.auth_label) that /status already shows
- [#166586](https://github.com/openclaw/openclaw/issues/166586) [Feature]: Consume MCP Events from configured MCP servers and start an agent run per event
- [#217189](https://github.com/openclaw/openclaw/issues/217189) [Feature]: Configure and preview model catalogs by role or person
- [#208686](https://github.com/openclaw/openclaw/issues/208686) 2026.11.12: session permanently fails with AsyncWorkScopeClosedError after a scheduler job's work scope is drained
- [#205402](https://github.com/openclaw/openclaw/issues/205402) [Bug]: 2026.11.8 -> 2026.11.10 in Docker: entrypoint doctor hangs at "Database engines", gateway never listens
- [#212774](https://github.com/openclaw/openclaw/issues/212774) [Bug]: Pre-compaction memory flush permanently fails on long-lived main sessions after in-place resets exceed 64 MiB / 10,000 events
- [#137299](https://github.com/openclaw/openclaw/issues/137299) [Feature]: exec children carry no calling-agent identity, so a scoped wrapper must encode the agent in its own path
- [#208118](https://github.com/openclaw/openclaw/issues/208118) openclaw message send writes two destination transcript rows per delivered message (different outbound-delivery IDs)
- [#200791](https://github.com/openclaw/openclaw/issues/200791) [update] update.run from a live Gateway is refused while the system heartbeat runs; an immediate retry fails on wal-copy-unstable
- [#217010](https://github.com/openclaw/openclaw/issues/217010) [Feature]: Telegram message cache: configurable retention and per-chat purge
- [#112698](https://github.com/openclaw/openclaw/issues/112698) [Bug]: Codex app-server notification path starves Gateway main thread ~22s — quadratic reasoning-snapshot rebuild per streaming delta (2026.7.1-2)
- [#214996](https://github.com/openclaw/openclaw/issues/214996) [Bug]: SSH sandbox skills upload can hang forever after an abort and block every later sandbox call of the agent (2026.12.1)
- [#214895](https://github.com/openclaw/openclaw/issues/214895) [Bug]: Native Control UI plugin can stay inactive with "Native plugin asset grant unavailable" after install
- [#194011](https://github.com/openclaw/openclaw/issues/194011) Update failure: gateway-stop-unverified (2026.10.9)
- [#211219](https://github.com/openclaw/openclaw/issues/211219) [Bug]: Unreliable native Computer Use targeting with local Gemma 4 E4B on Windows
- [#130965](https://github.com/openclaw/openclaw/issues/130965) [Bug]: Codex settled turn finalization bypasses Responses call_id replay normalization
- [#217171](https://github.com/openclaw/openclaw/issues/217171) active-memory: recall subagent does not propagate senderId, causing toolsBySender['*'] to block memory_search/memory_get
- [#206807](https://github.com/openclaw/openclaw/issues/206807) Automation scratch is truncated to 2000 chars in the cron prompt, and the truncation notice sends the agent searching for a document it cannot address
- [#208752](https://github.com/openclaw/openclaw/issues/208752) [Bug]: macOS app Check for Updates shows all steps skipped when an earlier update was interrupted; managed-service handoff silently stalls and blocks updates for 75+ minutes
- [#198383](https://github.com/openclaw/openclaw/issues/198383) [Bug]: Nix-managed installs cannot migrate agent databases across a schema bump (doctor --fix refuses under OPENCLAW_NIX_MODE=1)
- [#196211](https://github.com/openclaw/openclaw/issues/196211) [Bug]: managed update rolls back with OPENCLAW_STATE_LEASE_LOST - post-update verification cannot take core:plugin-lifecycle/global while the update holds sqlite-maintenance ownership of the state DB
- [#213255](https://github.com/openclaw/openclaw/issues/213255) [Bug]: pacman ownership inspection fails on Arch installs with more than 250,000 package files
- [#213045](https://github.com/openclaw/openclaw/issues/213045) [Feature]: Supported cleanup workflow for retained updater runtimes inside LXC (host process visibility refusal)
- [#212555](https://github.com/openclaw/openclaw/issues/212555) Windows: disabling a stream watcher leaves process-tree cleanup unconfirmed (job-admission-failed)
- [#216369](https://github.com/openclaw/openclaw/issues/216369) [Feature]: Add an explicit Doctor-free update option
- [#205510](https://github.com/openclaw/openclaw/issues/205510) [Feature]: Let realtime phone calls ignore background voices instead of answering them
- [#211662](https://github.com/openclaw/openclaw/issues/211662) [Feature]: Browse local models you could run, with hardware fit, before pulling them
- [#188268](https://github.com/openclaw/openclaw/issues/188268) [Bug]: Control UI assistant images always 401 "Unavailable" for Tailscale-identity browsers: issuer-less device token rejected as legacy-browser-token
- [#200739](https://github.com/openclaw/openclaw/issues/200739) [Bug]: Recovery holds on auxiliary SQLite files hide active main agent from agents.list / Control UI
- [#214387](https://github.com/openclaw/openclaw/issues/214387) Native acp-antigravity chat: every tool call needs a human allow-once, so unattended runs fail
- [#206154](https://github.com/openclaw/openclaw/issues/206154) [Bug]: Files pane HTML preview gives no routing hint when the widget sandbox is unreachable
- [#196713](https://github.com/openclaw/openclaw/issues/196713) [Bug]: Template Add creates an agent with a reserved system ID that cannot be deleted
- [#214758](https://github.com/openclaw/openclaw/issues/214758) [Bug]: resolveStrandedReplyRecovery and completion-handoff fail on ACP harnesses with AgentHarnessPreflightError (toolsAllow restricts native tools)
- [#158342](https://github.com/openclaw/openclaw/issues/158342) [Bug]: macOS: gateway socket close() deadlocks with the kernel inbound packet path — every socket op on the host then blocks forever (hard reboot required)
- [#201195](https://github.com/openclaw/openclaw/issues/201195) [Bug]: github_read always fails with an active-tool-invocation error when called through the MCP bridge from a CLI runtime
- [#214007](https://github.com/openclaw/openclaw/issues/214007) Isolated cron agent turns on acp-antigravity deny shell and writes despite nativeRuntimeConsent
- [#127507](https://github.com/openclaw/openclaw/issues/127507) Agent bootstrap writers accept files the model prompt reader cannot consume
- [#199011](https://github.com/openclaw/openclaw/issues/199011) [Bug]: Google Meet Calendar pagination keeps requesting a repeated page token
- [#218277](https://github.com/openclaw/openclaw/issues/218277) Slack Agent View debounce drops earlier replies’ active-channel context
- [#218261](https://github.com/openclaw/openclaw/issues/218261) [Bug]: On main, Antigravity subagents and tool-limited chats can't use any OpenClaw tool
- [#214879](https://github.com/openclaw/openclaw/issues/214879) 2026.12.1: update repair completes Doctor, fails finalize:plugins with lease loss and offline-maintenance errors; Gateway later healthy
- [#200572](https://github.com/openclaw/openclaw/issues/200572) Update failure: update (2026.11.5)
- [#217103](https://github.com/openclaw/openclaw/issues/217103) [Feature]: Knowledge: Learn from Mail reads Gmail only through Composio; accept any reader of Gmail-shaped threads
- [#213402](https://github.com/openclaw/openclaw/issues/213402) [Tracking]: macOS app-managed Gateway beta update and rollback follow-ups
- [#213219](https://github.com/openclaw/openclaw/issues/213219) [Feature]: Let external plugins unit-test defineFeaturePlugin registration without casting OpenClawPluginApi
- [#211633](https://github.com/openclaw/openclaw/issues/211633) [Feature]: Share compute from a multiplayer OpenClaw Gateway
- [#206611](https://github.com/openclaw/openclaw/issues/206611) [Feature]: Opt-in semantic search for Knowledge, using the shared memory embedding settings and falling back to keyword search
- [#215159](https://github.com/openclaw/openclaw/issues/215159) [Bug]: Managed llama.cpp onboarding downloads the local embedding model but leaves memory search on OpenAI, and the memory step cannot select it
- [#213281](https://github.com/openclaw/openclaw/issues/213281) [Bug]: Native ACP agents (Antigravity): session thinking ladder is generic with default "off", and the chosen level never reaches the agent
- [#178330](https://github.com/openclaw/openclaw/issues/178330) [Bug]: Discord: /codex detach and rebind are not saved, so the binding returns after a Gateway restart
- [#217736](https://github.com/openclaw/openclaw/issues/217736) Mid-turn HTTP 401 after settled tool calls bypasses OAuth refresh (#213333), profile rotation, and model fallback (replay_unsafe + rate_limit-only settled_tools_fallback)
- [#202094](https://github.com/openclaw/openclaw/issues/202094) Windows login-item installs: gateway status says 'Scheduled Task (registered)' and status/doctor always report a failed definition inspection
- [#195247](https://github.com/openclaw/openclaw/issues/195247) [Bug]: Ollama models show "0 of 4 available" despite provider being ready and successful inference
- [#215994](https://github.com/openclaw/openclaw/issues/215994) [Bug]: Linux .deb: Gateway keeps the old runtime after an app update; "Use bundled runtime…" unreachable on GNOME without a tray
- [#216163](https://github.com/openclaw/openclaw/issues/216163) macOS: SSH-connected dashboard opens unreachable Tailscale Serve sign-in URL on a different tailnet
- [#213898](https://github.com/openclaw/openclaw/issues/213898) Control UI: automatic chat titles fail with Antigravity ACP while non-ACP chats are named normally
- [#217597](https://github.com/openclaw/openclaw/issues/217597) [Bug]: Owner cannot compact an Antigravity chat when the agent has a tool list
- [#175344](https://github.com/openclaw/openclaw/issues/175344) [Bug]: Chat /login blocks the channel lane during device sign-in; /login cancel is answered only when the sign-in is interrupted about 7 minutes after /login
- [#210963](https://github.com/openclaw/openclaw/issues/210963) [Bug]: Discord realtime voice (GPT-Live relay): a failed cold connect after idle retirement silently drops the utterance; relay errors are unlogged; an empty consult answer reaches the model as a result
- [#215263](https://github.com/openclaw/openclaw/issues/215263) [Bug]: stored session execution-settings drift mid-turn rejects owner steering ("Execution settings changed during steering preparation")
- [#211474](https://github.com/openclaw/openclaw/issues/211474) [Bug]: Resized browser screenshots omit viewport click mapping
- [#212545](https://github.com/openclaw/openclaw/issues/212545) [Bug]: WebRTC Talk returns 502 on every offer after the bundled openai plugin is reloaded (browser session broker keeps the retired plugin context)
- [#201401](https://github.com/openclaw/openclaw/issues/201401) [Bug]: onboard --secret-input-mode ref silently ignores a provider API key flag when the env var holds a different key
- [#211529](https://github.com/openclaw/openclaw/issues/211529) github_publish fails on Git < 2.42: attribute check runs `git var GIT_ATTR_GLOBAL` and the failure is reported as workspace_changed
- [#217995](https://github.com/openclaw/openclaw/issues/217995) Linux: CLI live-session memory guard uses os.freemem() (MemFree), so it refuses sessions while plenty of memory is available
- [#217568](https://github.com/openclaw/openclaw/issues/217568) [Bug]: Configured Gateway owner cannot edit an existing automation from Discord DM, guild chat, or Control UI chat
- [#210854](https://github.com/openclaw/openclaw/issues/210854) [Bug]: Discord: archiving a session-bound thread reopens it, because the binding sweep posts the farewell (sendFarewell: true) into the archived thread
- [#214215](https://github.com/openclaw/openclaw/issues/214215) Realtime voice delegation consult fails on SqliteSessionMutationConflictError (session-entry.patch) instead of re-reading and retrying
- [#215733](https://github.com/openclaw/openclaw/issues/215733) [Bug]: Google Interactions provider reads upstream error body with unbounded response.text()
- [#215723](https://github.com/openclaw/openclaw/issues/215723) [Bug]: openclaw status degradation rows render Gateway control characters without sanitization
- [#215716](https://github.com/openclaw/openclaw/issues/215716) [Bug]: Removing a paired device leaves its bootstrap bearer live — revoke path missing from removePairedDeviceInWorker
- [#192086](https://github.com/openclaw/openclaw/issues/192086) [Bug]: diagnostics-otel delays Gateway shutdown by ~8 s when the OTLP collector is already gone
- [#214174](https://github.com/openclaw/openclaw/issues/214174) [Bug]: 2026.9.37 Git installs cannot update to dev main when the history inventory exceeds 16 MiB
- [#203140](https://github.com/openclaw/openclaw/issues/203140) [Bug]: Cron failure alert can record not-delivered despite a provider acknowledgment
- [#213256](https://github.com/openclaw/openclaw/issues/213256) [Bug]: trusted-proxy CLI prints and logs intermediate device-auth rejection on successful password fallback
- [#217729](https://github.com/openclaw/openclaw/issues/217729) [Bug]: Telegram DM gets a literal "NO_REPLY" when an inbound turn's body is exactly NO_REPLY (no model call); cancelling it in message_sending then sends "No answer was returned…"
- [#127543](https://github.com/openclaw/openclaw/issues/127543) infer model auth logout can miss a concurrent login and report a stale removed set
- [#217722](https://github.com/openclaw/openclaw/issues/217722) Reply watchdog appends run-failed-before-reply ('Your request couldn't be completed.') when post-run cleanup_pending stalls after a stopReason='stop' reply is already persisted
- [#217706](https://github.com/openclaw/openclaw/issues/217706) Positive Feedback: Significant Performance Improvements in v2026.12.7
- [#218276](https://github.com/openclaw/openclaw/issues/218276) Plugin forks lose the selected Claude account when the native transcript is missing
- [#218253](https://github.com/openclaw/openclaw/issues/218253) Claude CLI fork from a completed reply loses its screenshot when a later parent tool call is pending
- [#218247](https://github.com/openclaw/openclaw/issues/218247) Telegram queued Claude CLI replies lose selected-text quotes
- [#218301](https://github.com/openclaw/openclaw/issues/218301) Azure image generation uses OPENAI_API_KEY instead of the configured Azure apiKey
- [#218254](https://github.com/openclaw/openclaw/issues/218254) Paired-node Go skill install succeeds but skills.status still reports the binary missing
- [#218243](https://github.com/openclaw/openclaw/issues/218243) infer audio transcribe fails on a per-model request header SecretRef before uploading audio
- [#218227](https://github.com/openclaw/openclaw/issues/218227) Linux Quick Chat loses a side answer completed offline after Send is acknowledged
- [#218229](https://github.com/openclaw/openclaw/issues/218229) Discord queued tagged answers are rejected when the thread-starter lookup fails
- [#218201](https://github.com/openclaw/openclaw/issues/218201) ACP client silently drops successful /btw answers
- [#213303](https://github.com/openclaw/openclaw/issues/213303) MCP startup stalls for seconds when toolFilter.include names a tool a large server no longer offers
- [#218226](https://github.com/openclaw/openclaw/issues/218226) Exit-triggered automation loses its run when the SQLite writer is busy
- [#218224](https://github.com/openclaw/openclaw/issues/218224) secrets: preserve profiles saved while apply awaits preflight
- [#218216](https://github.com/openclaw/openclaw/issues/218216) Deferred webhook stays attached to a finished plugin command and misses the next reminder
- [#217258](https://github.com/openclaw/openclaw/issues/217258) [Bug]: Antigravity replies "⚠ Verification Required" and fallback models never run
- [#216181](https://github.com/openclaw/openclaw/issues/216181) Frozen launcher IPC test spends its deadline compiling a fresh TypeScript child
- [#214853](https://github.com/openclaw/openclaw/issues/214853) [Bug]: Regional native endpoints lose catalog route support and model compat across multi-region providers
- [#215438](https://github.com/openclaw/openclaw/issues/215438) Antigravity loses screenshots uploaded while another model is selected
- [#218128](https://github.com/openclaw/openclaw/issues/218128) Control UI: the page between the sidebar and the Home dock gets too narrow in smaller windows
- [#214922](https://github.com/openclaw/openclaw/issues/214922) [Bug]: update restore cannot roll back a PostgreSQL install that never recorded an update run
- [#214921](https://github.com/openclaw/openclaw/issues/214921) [Bug]: update finish does not record update history when shared state is on PostgreSQL
- [#217687](https://github.com/openclaw/openclaw/issues/217687) [Bug]: Session forks read an over-budget source history unbounded, so Skill Workshop reviews compact it away
- [#218191](https://github.com/openclaw/openclaw/issues/218191) [Bug]: New session saves the default model as a sticky pick, so new chats keep an old model after the gateway default changes
- [#218161](https://github.com/openclaw/openclaw/issues/218161) Control UI E2E: lazy Home loading test still expects the old Home dock sizes
- [#217386](https://github.com/openclaw/openclaw/issues/217386) [Bug]: After the state disk fills up, recurring automations stay "running" until a Gateway restart, even once space returns
- [#218136](https://github.com/openclaw/openclaw/issues/218136) Subagent Stop test waits 120 seconds for a child that failed to start
- [#218123](https://github.com/openclaw/openclaw/issues/218123) ACP editor leaves a finished tool running when later calls evict its reconnect events
- [#218122](https://github.com/openclaw/openclaw/issues/218122) ACP drops a queued follow-up reply after reconnecting with a lost send acknowledgement
- [#214787](https://github.com/openclaw/openclaw/issues/214787) Control UI: queued messages lose the Steer action after Gateway handoff
- [#217737](https://github.com/openclaw/openclaw/issues/217737) Mid-turn 401 from an already-superseded OAuth token puts a freshly-refreshed healthy auth profile into cooldownReason='auth'
- [#217916](https://github.com/openclaw/openclaw/issues/217916) Gateway keeps every MCP loopback tool set from a CLI run reachable until the run ends
- [#217221](https://github.com/openclaw/openclaw/issues/217221) Live runtime QA cost verdict changes with independent provider cache state
- [#217860](https://github.com/openclaw/openclaw/issues/217860) [Bug]: A repetition stop after completed tool work ends the run instead of continuing from the cleaned transcript
- [#217566](https://github.com/openclaw/openclaw/issues/217566) [Bug]: /compact refuses native Antigravity (ACP) chats: "does not support compaction"
- [#218056](https://github.com/openclaw/openclaw/issues/218056) Support conflict-safe, scoped agent workspace memory writes
- [#216679](https://github.com/openclaw/openclaw/issues/216679) Home agent sidebar shows a persistent work-context row above the conversation
- [#204120](https://github.com/openclaw/openclaw/issues/204120) [Bug]: WhatsApp and Discord voice notes are uploaded for transcription despite tools.media.audio.scope deny rules
- [#217543](https://github.com/openclaw/openclaw/issues/217543) Control UI: sidebar panel headers have no primary action and drift from the list columns in the macOS app
- [#217726](https://github.com/openclaw/openclaw/issues/217726) Automations: cross-agent creation from admin WebChat is rejected with misleading admin/owner guidance
- [#216678](https://github.com/openclaw/openclaw/issues/216678) Home sidebar can reopen below the page or take up most of its width
- [#216691](https://github.com/openclaw/openclaw/issues/216691) Show the session name and destination in the Home sidebar header
- [#216979](https://github.com/openclaw/openclaw/issues/216979) docs: ask users to review status --all output before sharing it publicly
- [#217872](https://github.com/openclaw/openclaw/issues/217872) [Bug]: Trailing blank lines in assistant text are replayed to the model and grow each tool step
- [#218045](https://github.com/openclaw/openclaw/issues/218045) [Bug]: Usage overview fails on PostgreSQL with instr() error
- [#218071](https://github.com/openclaw/openclaw/issues/218071) Plugin reference is dropped when its conversation is already visible
- [#204124](https://github.com/openclaw/openclaw/issues/204124) [Bug]: Talk sends MiniMax China-region speech requests to the global MiniMax host
- [#204118](https://github.com/openclaw/openclaw/issues/204118) [Bug]: voicecall expose --mode off reports success but leaves the Tailscale route published on port 443
- [#214838](https://github.com/openclaw/openclaw/issues/214838) [Bug]: `openclaw pairing approve` makes the approved sender the command owner without asking
- [#214859](https://github.com/openclaw/openclaw/issues/214859) [Bug]: `openclaw webhooks gmail setup` prints the hooks token and push token
- [#217734](https://github.com/openclaw/openclaw/issues/217734) [Feature]: Allow owner-consented subagent spawns on host-only ACP harnesses without being blocked by default subagentPolicy
- [#185098](https://github.com/openclaw/openclaw/issues/185098) [Bug]: iOS Watch message storage cannot recover without full onboarding reset
- [#218035](https://github.com/openclaw/openclaw/issues/218035) OpenAI egress tests still expect raw session cache keys
- [#215473](https://github.com/openclaw/openclaw/issues/215473) Media: HWPX attachments are saved with a .zip extension (missing Korean office mime mappings)
- [#217522](https://github.com/openclaw/openclaw/issues/217522) Antigravity Gemini 4 chats fall back to a 200k context window when ACP metadata is missing
- [#217199](https://github.com/openclaw/openclaw/issues/217199) [Bug]: Screenshots are offloaded in regular chats using vision-capable ACP models
- [#218016](https://github.com/openclaw/openclaw/issues/218016) Read-only Doctor config tests expect an empty safe-bin profile
- [#216935](https://github.com/openclaw/openclaw/issues/216935) `security audit` advises tools.exec.mode="ask" for security=full, but `config set tools.exec.mode ask` is refused and the error suggests mode="full"
- [#217066](https://github.com/openclaw/openclaw/issues/217066) `openclaw doctor` recommends Tailscale Funnel as "safer remote access", though the audit flags Funnel critical and the Gateway refuses it with token auth
- [#217276](https://github.com/openclaw/openclaw/issues/217276) `security audit` `models.small_params` resolves bare model ids to `openai/`, so its own remediation key clears the finding while web tools stay enabled
- [#217359](https://github.com/openclaw/openclaw/issues/217359) `secrets audit` and doctor miss plaintext SSH sandbox keys in `sandbox.ssh.identityData` (and certificateData/knownHostsData)
- [#216428](https://github.com/openclaw/openclaw/issues/216428) `security audit --fix` reports findings from the config as it was before the fix, so fixed issues still show as critical
- [#217311](https://github.com/openclaw/openclaw/issues/217311) [Bug]: web_fetch returns JavaScript placeholders ("Loading…") as success and skips the fetch provider
- [#216389](https://github.com/openclaw/openclaw/issues/216389) "blocked by sandbox tool policy" suggests `agents.defaults.sandbox.mode=off` even when the sandbox comes from the agent's own setting
- [#216471](https://github.com/openclaw/openclaw/issues/216471) `security audit` tells users to set `plugins.allow` to the plugin ids they trust, which on a fresh install silently disables every bundled plugin not listed
- [#215027](https://github.com/openclaw/openclaw/issues/215027) [Bug]: iOS permission prompts for Contacts, Location, Calendars and Motion don't say the data goes to the Gateway and AI provider
- [#217748](https://github.com/openclaw/openclaw/issues/217748) [Docs Bug]: Several pages still list Node 24.22.1+/26.12.1+ as the minimum after v2026.10.10 restored 24.16.0/26.1.0
- [#215746](https://github.com/openclaw/openclaw/issues/215746) [Bug]: Doctor installation-root refresh leaves the Windows Gateway task disabled and offline
- [#216918](https://github.com/openclaw/openclaw/issues/216918) `doctor --fix` turns ignored custom safeBins into approval-free commands that read and write files (`cat .env`, `tee .git/hooks/...`) by scaffolding an empty profile
- [#217582](https://github.com/openclaw/openclaw/issues/217582) [Bug]: Learn from conversations stops on a complete but empty history
- [#217019](https://github.com/openclaw/openclaw/issues/217019) `security audit` misses `gateway.tools.allow` aliases (`cron`, `bash`) that re-enable dangerous tools on `/tools/invoke`, though the canonical names are flagged critical
- [#216932](https://github.com/openclaw/openclaw/issues/216932) `security audit` warns "no auth rate limiting" when the default limiter is active, and stays silent when a configured limiter is effectively off
- [#217257](https://github.com/openclaw/openclaw/issues/217257) [Bug]: doctor --fix deletes a working Antigravity model from the config
- [#217782](https://github.com/openclaw/openclaw/issues/217782) Scheduled dead-code check fails on main
- [#217632](https://github.com/openclaw/openclaw/issues/217632) tsdown-memory-admission: error suggests OPENCLAW_DOCKER_BUILD_TSDOWN_MAX_OLD_SPACE_MB, but readHeapOverride() only reads OPENCLAW_TSDOWN_MAX_OLD_SPACE_MB
- [#217456](https://github.com/openclaw/openclaw/issues/217456) [Bug]: config set and models set refuse Antigravity models as "Unknown model"
- [#217436](https://github.com/openclaw/openclaw/issues/217436) Slack DM thread replies repeat already-answered messages in model context
- [#217474](https://github.com/openclaw/openclaw/issues/217474) ACP session pins and overrides can reach incompatible native dispatch candidates
- [#217413](https://github.com/openclaw/openclaw/issues/217413) [Bug]: Subagent list counts a session as its own waiting child
- [#217657](https://github.com/openclaw/openclaw/issues/217657) iOS briefly shows a blank transcript when opening a cached chat link
- [#217626](https://github.com/openclaw/openclaw/issues/217626) iOS repeats the initial history request when switching to a cached chat
- [#217741](https://github.com/openclaw/openclaw/issues/217741) llama.cpp setup: the NVIDIA graphics card message is hard to understand
- [#217616](https://github.com/openclaw/openclaw/issues/217616) iOS checks visible album thumbnails twice when returning to a chat
- [#217732](https://github.com/openclaw/openclaw/issues/217732) Control UI: hovering over the connected account avatar repeats its status
- [#217647](https://github.com/openclaw/openclaw/issues/217647) Control UI: docked side conversation leaves empty space on the left
- [#217222](https://github.com/openclaw/openclaw/issues/217222) iOS chat: code blocks, tables and diagrams draw different boxes
- [#217225](https://github.com/openclaw/openclaw/issues/217225) iOS chat: agent file and audio attachments use mismatched cards
- [#205960](https://github.com/openclaw/openclaw/issues/205960) [Bug]: Home shows blank Not sent rows for hidden pending-input receipts
- [#216902](https://github.com/openclaw/openclaw/issues/216902) [Bug]: Long custom roles clip member and invitation rows in Remote access
- [#217190](https://github.com/openclaw/openclaw/issues/217190) iOS waits for the Gateway when reopening previously loaded chat history
- [#216780](https://github.com/openclaw/openclaw/issues/216780) Usage Refresh reactivates while provider usage is still loading
- [#217693](https://github.com/openclaw/openclaw/issues/217693) Chromium credential editor test can miss the unconfirmed-save warning
- [#217365](https://github.com/openclaw/openclaw/issues/217365) Bug: third-party plugins cannot observe cancelled queued inputs

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 270,549 · **Open issues:** 55,393 · **Last push:** <1h ago

On December 10, 2026, Hermes Agent released version 1.0.2, which included previously omitted desktop builds for macOS, Windows, and Linux, along with updates to the Microsoft Store app and Docker. This patch followed the significant 1.0.1 release that consolidated around 311 merged PRs. Notably, the latest canary version 1.0.1 was also made available on December 11. Among recent merged features, the addition of the Taskade plugin and updates to various existing plugins, including a bump to the eos v1.3.1 plugin and improvements for the hermes-jev-routing, stand out. However, several new issues were reported, including a bug that causes the "reopen last chat" feature to fail under certain conditions, highlighting challenges users are facing with chat session persistence.

#### 🚀 New Releases
- [v1.0.2](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.2) Hermes Agent v1.0.2
- [v1.0.1](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.1) Hermes Agent v1.0.1
- [canary.20261211T065518Z-v1.0.1](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261211T065518Z-v1.0.1) Hermes Agent canary canary.20261211T065518Z-v1.0.1

#### ✅ Merged PRs
- [#154274](https://github.com/NousResearch/hermes-agent/pull/154274) catalog: update hermes-tenuo to 0.4.3
- [#166798](https://github.com/NousResearch/hermes-agent/pull/166798) catalog: update ds4 to 0.3.0 (Qwen4, ds4 9004a48)
- [#166711](https://github.com/NousResearch/hermes-agent/pull/166711) feat(plugin-catalog): add Taskade plugin
- [#166539](https://github.com/NousResearch/hermes-agent/pull/166539) chore(plugin-catalog): bump feishu-card2 to 0.1.5 (anti-jitter panel streaming, runtime status fix, reasoning panel & limits)
- [#166498](https://github.com/NousResearch/hermes-agent/pull/166498) chore(plugin-catalog): bump venice plugin to 1.1.0
- [#166469](https://github.com/NousResearch/hermes-agent/pull/166469) fix(catalog): update Ando platform to v0.2.16 for Hermes 1.0
- [#166372](https://github.com/NousResearch/hermes-agent/pull/166372) Bump hermes-lang-tr catalog pin to completed Turkish pack (091a1ad)
- [#166347](https://github.com/NousResearch/hermes-agent/pull/166347) catalog: add SuperSearch Public Research
- [#166287](https://github.com/NousResearch/hermes-agent/pull/166287) plugin-catalog: add EOS (Epic Operating System) v1.3.1 plugin
- [#166166](https://github.com/NousResearch/hermes-agent/pull/166166) catalog: deepseek-cost 1.3.0 (session cost from the session's stored totals)
- [#166144](https://github.com/NousResearch/hermes-agent/pull/166144) plugin-catalog(gemini-live): bump to v1.3.0, update banner and title
- [#166100](https://github.com/NousResearch/hermes-agent/pull/166100) feat(plugin-catalog): update gadget to 0.7.0
- [#166047](https://github.com/NousResearch/hermes-agent/pull/166047) feat(plugin-catalog): bump hermes-jev-routing to 1.1.4
- [#165289](https://github.com/NousResearch/hermes-agent/pull/165289) hermes-mini: 0.5.6
- [#168051](https://github.com/NousResearch/hermes-agent/pull/168051) Plugin catalog: land hermes-mesh, aimlapi 1.1.1, corpusiq, postgale, mcp-consent-ledger and agentearth 1.0.1 (maintainer copy)

#### 🐛 New Issues
- [#167593](https://github.com/NousResearch/hermes-agent/issues/167593) [Bug][Desktop]: an answer followed by a background-process notice folds into "Worked for" and disappears `type/bug` `P2` `comp/desktop` `desktop/chat` 💬6
- [#168065](https://github.com/NousResearch/hermes-agent/issues/168065) [desktop] Docked bottom pane takes over the window in Bot Mode (minimized Routines rail pins chat row to 28px) `type/bug` `P2` `comp/desktop` 💬1
- [#168061](https://github.com/NousResearch/hermes-agent/issues/168061) TUI: copying a soft-wrapped selection drops the space at the wrap point `type/bug` `comp/tui` `P2` 💬1
- [#167578](https://github.com/NousResearch/hermes-agent/issues/167578) Desktop: "reopen last chat" never restores a chat focused under a different agent — remembered-session writes are gated by the active agent `type/bug` `P2` `comp/desktop` `area/sessions` 💬1
- [#167992](https://github.com/NousResearch/hermes-agent/issues/167992) Desktop: typing lag in long sessions -- real IME keystrokes 90-360 ms while synthetic insertText is 0-11 ms `type/perf` `P2` `comp/desktop` `area/streaming` 💬1
- [#168002](https://github.com/NousResearch/hermes-agent/issues/168002) Desktop: a chat started from Home lands in an auto folder project and looks lost in the sidebar `type/bug` `area/config` `P2` `comp/tui-gateway` 💬1
- [#168058](https://github.com/NousResearch/hermes-agent/issues/168058) [Bug]: Settings → Sessions & History skeleton never resolves on a local backend; the archive load runs 36 times in 45 s `type/bug` `P2` `comp/desktop` `area/sessions`
- [#168059](https://github.com/NousResearch/hermes-agent/issues/168059) [Bug]: memory provider shows "unavailable" although it imports fine — dependencies_installed compares an extras=[] stamp against the plugin-dir stamp `type/bug` `comp/cli` `tool/memory` `P2`
- [#168060](https://github.com/NousResearch/hermes-agent/issues/168060) Проверка перезапуска изолированного тестового контейнера Hermes `type/bug` `comp/cli` `backend/docker` `P3`
- [#168057](https://github.com/NousResearch/hermes-agent/issues/168057) Desktop: config.set skin refused on shared gateway ("Changing skin is not available on the shared gateway yet") `type/bug` `tool/file` `area/config` `P2`
- [#168052](https://github.com/NousResearch/hermes-agent/issues/168052) [Bug]: Classic Desktop shell drops already-delivered assistant messages from the transcript on websocket reconnect (state.db intact) `type/bug` `P2` `comp/desktop` `area/sessions`
- [#168049](https://github.com/NousResearch/hermes-agent/issues/168049) [Bug]: every `gateway tickets`/`attach` spawn pays the full home boot maintenance and the PM verdict — a parallel Desktop app-open serializes into a 44 s burst `type/perf` `comp/cli` `P2` `area/profiles`
- [#168045](https://github.com/NousResearch/hermes-agent/issues/168045) [Feature]: Native authenticated fresh-session operation for existing messaging chats `type/feature` `comp/gateway` `platform/telegram` `platform/discord`
- [#168041](https://github.com/NousResearch/hermes-agent/issues/168041) First-run setup silently skipped: env API keys and Claude Code subscription auto-adopted without notice or consent `type/security` `comp/cli` `provider/anthropic` `area/auth`
- [#168037](https://github.com/NousResearch/hermes-agent/issues/168037) MCP elicitation: a granted consent form is asked again on every call (no remember_key) `type/bug` `comp/tools` `tool/mcp` `P2`
- [#168035](https://github.com/NousResearch/hermes-agent/issues/168035) Desktop: redesigned interface is hard to use (tab strip in every chat, mixed profiles, classic toggle hard to find) `type/feature` `P3` `comp/desktop` `area/profiles`
- [#168026](https://github.com/NousResearch/hermes-agent/issues/168026) [Bug]: Webapp (redesign): the folder menu hides projects and Change working directory for every existing chat `type/bug` `tool/browser` `P2` `comp/dashboard`
- [#168029](https://github.com/NousResearch/hermes-agent/issues/168029) Docker: keep Debian base image and OS packages patched between releases `type/security` `P3` `area/install-update`
- [#168027](https://github.com/NousResearch/hermes-agent/issues/168027) Plugin-injected turns are LOCAL-only: webapp/API_SERVER sessions cannot receive reminders from proactive plugins `type/feature` `comp/gateway` `P2` `area/sessions`
- [#168024](https://github.com/NousResearch/hermes-agent/issues/168024) [Setup]: Windows Server 2025 Datacenter Native Installation Compatibility `comp/cli` `P3` `area/install-update` `os/windows`
- [#167908](https://github.com/NousResearch/hermes-agent/issues/167908) [Bug]: Desktop (redesign): the tab-strip + reopens a blank project draft instead of starting a new chat in Home `type/bug` `P2` `comp/desktop` `desktop/sessions`
- [#167926](https://github.com/NousResearch/hermes-agent/issues/167926) [Bug]: Desktop (redesign): the top area of Agents, Connections, Market, Library, Routines and Settings doesn't drag the window `type/bug` `P2` `comp/desktop` `desktop/shell`
- [#168014](https://github.com/NousResearch/hermes-agent/issues/168014) [Bug]: Desktop returns 403 when archiving some TUI-backed main Bot Chats `type/bug` `comp/gateway` `P2`
- [#167555](https://github.com/NousResearch/hermes-agent/issues/167555) [Bug]: Desktop: Talk strip says 'Hermes is listening…' while thinking or transcribing `type/bug` `tool/tts` `P3` `comp/desktop`

#### 🔒 Closed Issues
- [#146507](https://github.com/NousResearch/hermes-agent/issues/146507) [Bug]: async-delegation ledger SQLite ops run on the gateway event loop (10 s busy timeout → 10–20 s stalls, Discord heartbeat blocked)
- [#160366](https://github.com/NousResearch/hermes-agent/issues/160366) [Bug]: Stalled os.open inside lifecycle_guard offline_file_access holds _live_lock and permanently wedges _async_delegation_watcher (all background delegations stuck at pending)
- [#162916](https://github.com/NousResearch/hermes-agent/issues/162916) Re-listing chartrunner after the rule 20 delisting (5bdbada4c8)
- [#138350](https://github.com/NousResearch/hermes-agent/issues/138350) Legacy `dashboard` spawn never registers shell hooks — declarative config.yaml `hooks:` silently inert for Desktop-hosted sessions (follow-up to the serve/cli fixes in #69825/#102681)
- [#168061](https://github.com/NousResearch/hermes-agent/issues/168061) TUI: copying a soft-wrapped selection drops the space at the wrap point

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,651 · **Open issues:** 12,230 · **Last push:** <1h ago

On December 11, 2026, vLLM saw no new releases, but a number of significant developments were made through merged pull requests. Key fixes include enhancements to the Rust frontend, such as accepting `--tokenizer-mode hy_v4` and addressing issues with echo-only completions. Performance improvements were made with specialized decoding in Ergo and the serialization of float responses from ndarrays. Among the new issues, a notable bug reported (#73556) concerns the inability to pull the ROCm vllm/vllm-openai-rocm image due to mislabeling of zstd layers. Overall, the day's activity reflects ongoing refinements and new functionality within the project.

#### ✅ Merged PRs
- [#73069](https://github.com/vllm-project/vllm/pull/73069) [Perf][Model] Ergo: specialized decode for several requests
- [#71870](https://github.com/vllm-project/vllm/pull/71870) [Model] Nemotron VL: load quantized vision tower and projector
- [#73147](https://github.com/vllm-project/vllm/pull/73147) [Bugfix] Mark `skip_mm_cache` renders so the engine's multimodal cache skips them too
- [#67043](https://github.com/vllm-project/vllm/pull/67043) [Benchmark] Share stream conformance cases between the Python and Rust bench clients
- [#73607](https://github.com/vllm-project/vllm/pull/73607) [Bugfix][Kernel] Fix TMA and mbarrier synchronization in cooperative_topk
- [#65154](https://github.com/vllm-project/vllm/pull/65154) [Bugfix][XPU] Make layer_norm batch invariant under VLLM_BATCH_INVARIANT
- [#73442](https://github.com/vllm-project/vllm/pull/73442) [Bugfix][MM] Exclude image layout tokens from the remaining PPL tests
- [#73571](https://github.com/vllm-project/vllm/pull/73571) [Rust Frontend] Accept `--tokenizer-mode hy_v4` as the HF renderer
- [#73589](https://github.com/vllm-project/vllm/pull/73589) [Rust Frontend] Export `vllm:kv_offload_dropped_chunks`
- [#73591](https://github.com/vllm-project/vllm/pull/73591) [Rust Frontend] Report no output for echo-only completions like Python
- [#73590](https://github.com/vllm-project/vllm/pull/73590) [Rust Frontend] Log `/v1/responses` stream output as its frames are sent
- [#65397](https://github.com/vllm-project/vllm/pull/65397) [Rust Frontend] End reasoning at a tool-call opener like Python
- [#73561](https://github.com/vllm-project/vllm/pull/73561) [MM] Support mm_device_do_normalize for Cosmos3-Edge
- [#72798](https://github.com/vllm-project/vllm/pull/72798) [Model] Enable manual activation quantization fusion for LFM3
- [#73249](https://github.com/vllm-project/vllm/pull/73249) [Bugfix][Batch Invariance] Make the early-return FP32 logits contiguous
- [#72473](https://github.com/vllm-project/vllm/pull/72473) [Rust Frontend] Accept function role chat messages like Python
- [#71064](https://github.com/vllm-project/vllm/pull/71064) [Bugfix][CPU] Fix FP16 GDN prefill crash from CUDA-only state gather/scatter
- [#71936](https://github.com/vllm-project/vllm/pull/71936) [EC] Request-level capacity admission for ECCPUConnector consumers
- [#73112](https://github.com/vllm-project/vllm/pull/73112) [Perf][Frontend] Serialize /pooling float responses from ndarrays
- [#70039](https://github.com/vllm-project/vllm/pull/70039) [Perf][HY4 Flash] Support asynchronous prefetch for Engram lookups
- [#72624](https://github.com/vllm-project/vllm/pull/72624) [Bugfix][XPU] Fix draft step routing and local argmax for Qwen3.5 MTP
- [#72635](https://github.com/vllm-project/vllm/pull/72635) [Test] Check FP8 scale count instead of layout in the MXFP8 requantiz…
- [#73329](https://github.com/vllm-project/vllm/pull/73329) [Deprecation] Deprecate LLM(chat_template=...) in favor of ChatTemplateConfig
- [#72349](https://github.com/vllm-project/vllm/pull/72349) [Perf][Spec Decode] Qwen3 DFlash/DSpark draft: fuse QK-norm/RoPE/KV writes
- [#73564](https://github.com/vllm-project/vllm/pull/73564) [Model] Ergo: fuse the online MXFP8 shared expert into MegaMoE
- [#73540](https://github.com/vllm-project/vllm/pull/73540) [Bugfix][Config] Treat draft runner_type as generate in resolve_unchunked_prefill
- [#72703](https://github.com/vllm-project/vllm/pull/72703) [MM] Support mm_device_do_normalize for the InternVL family
- [#65280](https://github.com/vllm-project/vllm/pull/65280) [XPU] Support Extensible KV cache

#### 🐛 New Issues
- [#73556](https://github.com/vllm-project/vllm/issues/73556) [Bug]: ROCm vllm/vllm-openai-rocm:amazon-fmr-ergo image can't be pulled by enroot/pyxis (zstd layers labeled as gzip) `bug` `rocm` 💬4
- [#73409](https://github.com/vllm-project/vllm/issues/73409) [Bug]: Responses API in-memory store grows unbounded and leaks orphaned msg_store entries on aborted streams 💬3
- [#73576](https://github.com/vllm-project/vllm/issues/73576) [Bug]: [InferHunt] HYV4ToolParser splits every streaming delta on <tool_calls>, silently dropping <tool_calls> from tool arguments `tool-calling` 💬2
- [#73577](https://github.com/vllm-project/vllm/issues/73577) [Bug]: [InferHunt] KimiK3ReasoningParser.strip_content_streaming duplicates response content in SSE when output ends with < `tool-calling` `kimi` 💬2
- [#73466](https://github.com/vllm-project/vllm/issues/73466) [Bug]: Qwen3.8-27B repeats one digit until max_tokens in long reasoning (SM86); llama.cpp does not `tool-calling` `llama` `qwen` 💬2
- [#73548](https://github.com/vllm-project/vllm/issues/73548) [Bug] FlashInfer compiles an NVFP4 XQA speculative-decode variant after startup on SM120 💬2
- [#73537](https://github.com/vllm-project/vllm/issues/73537) [Bug]: Rust frontend qwen4/qwen3_coder tool parser: tool-call markup inside a string argument makes the whole call come back as plain `content` (no `tool_calls`) `tool-calling` `qwen` `rust` 💬2
- [#73520](https://github.com/vllm-project/vllm/issues/73520) [Bug]: `MistralParser` pre-v11 streaming silently swallows non-tool JSON arrays (e.g. `[TOOL_CALLS] [1,2,3]`) and emits invalid `name=None` / `arguments=None` tool calls on malformed JSON `bug` `tool-calling` `mistral` 💬2
- [#73586](https://github.com/vllm-project/vllm/issues/73586) [Serve][Bug]: Monotonic GPU memory growth (leak-like) under sustained traffic `bug` 💬1
- [#73629](https://github.com/vllm-project/vllm/issues/73629) [Feature]: Inkling 2: accept weight updates in the dtypes a transformers model holds, and BF16 experts `rl` `quantization` `inkling` 💬1
- [#73633](https://github.com/vllm-project/vllm/issues/73633) [Feature]: Add batch invariant execution to Qwen4Exp’s Triton NVFP4 attention. `feature request` `qwen` `batch-invariance` 💬1
- [#73546](https://github.com/vllm-project/vllm/issues/73546) [Bug]: Gemma 3n embeds <end_of_image> from the text table instead of embed_vision, raising image PPL by ~9.6% `bug` 💬1
- [#73521](https://github.com/vllm-project/vllm/issues/73521) [Bug]: `vllm.multimodal.audio.split_audio()` enters an infinite loop (and grows `chunks` until OOM) when `int(sample_rate * max_clip_duration_s) <= 0` `bug` `multi-modality` 💬1
- [#73445](https://github.com/vllm-project/vllm/issues/73445) [RFC]: Storage Secondary Tiers (`fs`, `obj`): KV-Hint-Driven Store Admission `RFC` 💬1
- [#73482](https://github.com/vllm-project/vllm/issues/73482) [Sub-Issue] Weekly "Production" Quality CI for American Models Amazon Ergo MI355X Such as TerminalBench 4.0 or DeepSWE `feature request` `rocm` 💬1
- [#73481](https://github.com/vllm-project/vllm/issues/73481) [Sub-Issue]: Weekly "Production" Quality CI for DeepSeek Flash MI355X Such as TerminalBench 4.0 or DeepSWE `feature request` `rocm` `deepseek` 💬1
- [#73480](https://github.com/vllm-project/vllm/issues/73480) [Sub-Issue]: Weekly "Production" Quality CI for GLM MI355X Such as TerminalBench 4.0 or DeepSWE `feature request` `rocm` `glm` 💬1
- [#73479](https://github.com/vllm-project/vllm/issues/73479) [Sub-Issue]: Weekly "Production" Quality CI for MiniMax MI355X Such as TerminalBench 4.0 or DeepSWE `feature request` `rocm` `minimax` 💬1
- [#73478](https://github.com/vllm-project/vllm/issues/73478) [Sub-Issue]: Enable Weekly KVV for Kimi MI325/MI300 `feature request` `rocm` `kimi` 💬1
- [#73476](https://github.com/vllm-project/vllm/issues/73476) [Sub-Issue]: Enable KVV at Weekly Frequency for Kimi K31Pro MI355X `feature request` `rocm` `kimi` 💬1
- [#73477](https://github.com/vllm-project/vllm/issues/73477) [Sub-Issue]: Enable Weekly KVV DeepSWE for Kimi K31Pro MI355X `feature request` `rocm` `kimi` 💬1
- [#73436](https://github.com/vllm-project/vllm/issues/73436) [Bug]: Async scheduling self-preempts a decode request when the blocks it needs are freed by the previous step's output (still in flight) 💬1
- [#73457](https://github.com/vllm-project/vllm/issues/73457) [Bug]: Reusing request_id overwrites stored Responses state 💬1
- [#73456](https://github.com/vllm-project/vllm/issues/73456) [Feature]: Support Mistral Multimodal Embed 1B (Clipstral) for text and image embeddings `multi-modality` `mistral` 💬1
- [#73385](https://github.com/vllm-project/vllm/issues/73385) [Bug]: NIXL push: unmatched PUSH_REG registrations on the prefill side are never dropped `kv-connector` 💬1
- [#73635](https://github.com/vllm-project/vllm/issues/73635) [RFC]: Extend vLLM Preload Peer Seeding to Heterogeneous Parallel Layouts `RFC` `quantization`
- [#73606](https://github.com/vllm-project/vllm/issues/73606) [Bug]: Missing TMA proxy fence, relaxed mbarrier wait, and barrier storage reuse in cooperative_topk
- [#73627](https://github.com/vllm-project/vllm/issues/73627) [Feature]: WeMM-Video adapt `feature request`
- [#73621](https://github.com/vllm-project/vllm/issues/73621) [Bug]: `xLAMToolParser` multi-token streaming (`chunk_size >= 2`) truncates tool-call arguments to invalid JSON `"{"` `bug` `tool-calling`
- [#73617](https://github.com/vllm-project/vllm/issues/73617) [Bug]: gpt-oss-20b gives wrong or garbage output with use_inductor_graph_partition on sm86 (RTX 3090 / A6000), per launch, main and 0.32.0 `gpt-oss`
- [#73614](https://github.com/vllm-project/vllm/issues/73614) [Bug]: Startup profiling skips the multimodal embedding merge and may underestimate peak memory `multi-modality`
- [#73603](https://github.com/vllm-project/vllm/issues/73603) [Bug]: FA3 caps num_splits for eager (PIECEWISE) batches up to max_cudagraph_capture_size, wasting GiBs of KV cache `quantization`
- [#73600](https://github.com/vllm-project/vllm/issues/73600) [Bug]: HiSparse + ShardQ: decode tokens read another request's KV in follower layers of a shared indexer group
- [#73599](https://github.com/vllm-project/vllm/issues/73599) [Bug]: `--kv-offloading-size` silently replaces the connector set in `--kv-transfer-config`
- [#73583](https://github.com/vllm-project/vllm/issues/73583) [Performance]: Async scheduling on a saturated prefill instance delays the P→D handoff by 100–175 ms per request (NIXL pull/push, Mooncake) `performance` `kv-connector`
- [#73578](https://github.com/vllm-project/vllm/issues/73578) [Bug]: StepPool.forward uploads step-tag indices non-blocking from a host tensor it frees on return
- [#73523](https://github.com/vllm-project/vllm/issues/73523) [Feature]: Upgrade FastAPI, setuptools, and NumPy dependencies for improved security and compatibility `feature request`
- [#73547](https://github.com/vllm-project/vllm/issues/73547) [Bug] CUDA AutoAWQ fallback fails during startup with BF16 and batch invariance `quantization` `batch-invariance`
- [#73538](https://github.com/vllm-project/vllm/issues/73538) [Docs] Feedback for `/en/latest/getting_started/installation/`
- [#73535](https://github.com/vllm-project/vllm/issues/73535) [Feature]: Scope the structured-output grammar cache by cache_salt `feature request` `structured-output`
- [#73522](https://github.com/vllm-project/vllm/issues/73522) [Bug]: `HunyuanA13BToolParser` streaming corrupts parallel tool-call arguments under multi-token deltas (truncates to `"{"` or drops first call's arguments to `""`) `bug` `tool-calling`
- [#73518](https://github.com/vllm-project/vllm/issues/73518) [Bug]: `DelegatingParser.parse_delta()` disables streaming reasoning extraction on multi-turn chats for `deepseek_r1` / `BaseThinkingReasoningParser` whenever any prior turn in the prompt contains `</think>` `bug` `tool-calling` `deepseek`
- [#73510](https://github.com/vllm-project/vllm/issues/73510) [Bug]: tests/test_request_input_bounds.py::test_encode_messages_preserves_small_chat_prompt[deepseek_v32] fails due to trailing <｜Assistant｜></think> `bug` `tool-calling` `deepseek`
- [#73509](https://github.com/vllm-project/vllm/issues/73509) [Bug]: tests/test_request_input_bounds.py::test_stop_string_limit_can_be_overridden fails from tests/ cwd (tests/kernels shadows installed kernels package) `bug`
- [#73504](https://github.com/vllm-project/vllm/issues/73504) [Tracking]: NVIDIA Confidential Computing support for OffloadingConnector `nvidia`
- [#73502](https://github.com/vllm-project/vllm/issues/73502) [Feature]: Give each @support_torch_compile instance a stable compile prefix of its own
- [#73501](https://github.com/vllm-project/vllm/issues/73501) [Feature]: Let a Mamba prefill checkpoint stop short of prompt-tail tokens that the next turn's chat template rewrites
- [#73489](https://github.com/vllm-project/vllm/issues/73489) [Bug]: 16-bit grayscale PNG and TIFF images reach the model almost entirely white
- [#73485](https://github.com/vllm-project/vllm/issues/73485) [Feature][ROCm][CI]: Extend weekly accuracy regression CI on AMD to other frontier open-source models `feature request` `rocm`
- [#73484](https://github.com/vllm-project/vllm/issues/73484) [Feature][ROCm][CI]: Weekly KVV accuracy CI for Kimi-K3.1-Pro on MI325X and MI300X `feature request` `rocm` `kimi`
- [#73483](https://github.com/vllm-project/vllm/issues/73483) [Feature][ROCm][CI]: Weekly KVV accuracy CI for Kimi-K3.1-Pro on MI355X `feature request` `rocm` `kimi`
- [#73468](https://github.com/vllm-project/vllm/issues/73468) [Bug]: Media fetch 422 errors name `image_url` for audio and video URLs
- [#73433](https://github.com/vllm-project/vllm/issues/73433) [Bug]: [KV Offload][Spec Decode] Hybrid Mamba page padding skips smaller Mamba specs when the largest already matches the attention page `bug`
- [#73432](https://github.com/vllm-project/vllm/issues/73432) [Feature]: Support opaque kv_transfer_params handoff via native handshake metadata in MooncakeConnector
- [#73401](https://github.com/vllm-project/vllm/issues/73401) Request CVE ID for GHSA-4m6g-h9mv-wqjc
- [#73400](https://github.com/vllm-project/vllm/issues/73400) Request CVE ID for GHSA-4m6g-h9mv-wqjc

#### 🔒 Closed Issues
- [#44548](https://github.com/vllm-project/vllm/issues/44548) vLLM crashes on OpenShift (gemma4-unified-cu129)
- [#45749](https://github.com/vllm-project/vllm/issues/45749) [Bug][ROCm][P/D] MoRI/MoRIIO READ-mode hangs and partial completions on AMD GPU P/D runs
- [#46453](https://github.com/vllm-project/vllm/issues/46453) [Bug]: Hybrid Mamba + KV connector: per-group prefix-hit divergence and vllm engine crashed
- [#46439](https://github.com/vllm-project/vllm/issues/46439) [RFC]: `nccl-m2n` for sharding-aware weight transfer in vLLM RL
- [#48327](https://github.com/vllm-project/vllm/issues/48327) [Bug]: Gibberish output with VLLM_XPU_ENABLE_XPU_GRAPH=1 on 2x Intel Arc Pro B70 Battlemage GPU
- [#52262](https://github.com/vllm-project/vllm/issues/52262) [Bug]: Error while trying Speculative Decoding on Intel XPU for Qwen/Qwen3.6-35B-A3B
- [#44933](https://github.com/vllm-project/vllm/issues/44933) [Bug][vllm-omni] Qwen3-TTS crashes under concurrent TTS with ref_context_size mismatch
- [#43906](https://github.com/vllm-project/vllm/issues/43906) [Bug] MXFP8 MoE always falls back to MARLIN on SM_121 (DGX Spark / GB10): TrtLlmFp8ExpertsBase gates on family(100), excluding SM_12x consumer Blackwell
- [#54698](https://github.com/vllm-project/vllm/issues/54698) [Bug]: EngineCore hangs indefinitely in torch.xpu.graphs.replay() under concurrent load on Intel Arc B70 (Battlemage)
- [#45372](https://github.com/vllm-project/vllm/issues/45372) [Bug]: Performance Regression since 0.22 on RDNA2
- [#58388](https://github.com/vllm-project/vllm/issues/58388) [Bug][XPU][MRV2]: engine dies when the first request after startup is a large prefill (eager all-reduce after XPU graph capture leaves the stream "Recording")
- [#60379](https://github.com/vllm-project/vllm/issues/60379) [Bug][XPU][MRV2]: engine dies at startup on the first PIECEWISE graph capture with TP=2 + MTP on a GDN/Mamba-hybrid model (oneCCL collective inside capture; regression from #56531; #58415 and local [10]/[11] patches do NOT fix it (see Update 2, 2026-10-10))
- [#70718](https://github.com/vllm-project/vllm/issues/70718) [Bug][SM120] Xid 31 (FAULT_PDE ACCESS_TYPE_VIRT_READ) during long prefill on DeepSeek-V4.1-Flash sparse MLA — wild bulk gather, memcheck-silent
- [#54785](https://github.com/vllm-project/vllm/issues/54785) [Bug][XPU] XPU graph capture + MTP num_speculative_tokens=4 produce non-deterministic, wrong logits at temperature=0 (k<=3 clean, eager clean, bs>=2 eager fallback clean, compile-independent)
- [#44529](https://github.com/vllm-project/vllm/issues/44529) [Bug]: mistral w4a16 Quantization slower than FP16
- [#43840](https://github.com/vllm-project/vllm/issues/43840) [Feature]: Kimi K2.5/K2.6 LoRA loading support
- [#42840](https://github.com/vllm-project/vllm/issues/42840) [Feature]: shuffle safetensor weight files
- [#70275](https://github.com/vllm-project/vllm/issues/70275) [Bug]: Custom JSONL object prompts are sent as strings by the pooling benchmark
- [#70817](https://github.com/vllm-project/vllm/issues/70817) [Bug]: Kimi-K3 Python renderer binds tool-result images to the wrong tool call when results arrive out of order
- [#71030](https://github.com/vllm-project/vllm/issues/71030) [Bug]: FP16 Qwen3.5 / Qwen3.6 (GDN) models fail on CPU with `AssertionError` in `gather_initial_states` since v0.34.0
- [#73606](https://github.com/vllm-project/vllm/issues/73606) [Bug]: Missing TMA proxy fence, relaxed mbarrier wait, and barrier storage reuse in cooperative_topk
- [#69498](https://github.com/vllm-project/vllm/issues/69498) [Bug]: MoEPermuteScratch crashes on an empty first batch
- [#73401](https://github.com/vllm-project/vllm/issues/73401) Request CVE ID for GHSA-4m6g-h9mv-wqjc
- [#73400](https://github.com/vllm-project/vllm/issues/73400) Request CVE ID for GHSA-4m6g-h9mv-wqjc
- [#73155](https://github.com/vllm-project/vllm/issues/73155) [Bug]: FP8 MoE + `--enable-lora` + `--data-parallel-size 2`: start-up crash `AssertionError: Unsupported lhs dtype fp8e4nv` in the fused MoE LoRA shrink kernel (LoRA gets the FP8-quantized hidden states)

### SGLang (`sgl-project/sglang`)

**Stars:** 39,685 · **Open issues:** 8,423 · **Last push:** <1h ago

On December 11, 2026, SGLang saw several key developments with multiple merged pull requests. Notably, the merge of PR #57181 implemented a refactor in inkling to write and commit verify conversation windows, while PR #55930 fixed parameter name preservation in deepseek-v4.1, enhancing functionality. Furthermore, PR #55730 introduced versioned control-plane wire format support on NIXL, which can significantly improve data management across platforms. Among new issues, a critical bug was raised in #57059, where the scheduler can die with an AssertionError during busy chunked-prefill batches, indicating a need for urgent attention. Overall, the day involved routine maintenance but highlighted ongoing improvements in DeepSeek V4.1 capabilities and stability.

#### ✅ Merged PRs
- [#57181](https://github.com/sgl-project/sglang/pull/57181) [Refactor] inkling: Write and commit verify conv windows at request-unit scratch rows
- [#55930](https://github.com/sgl-project/sglang/pull/55930) [Fix] deepseek-v4.1: Preserve parameter names after linking mHC layers
- [#55730](https://github.com/sgl-project/sglang/pull/55730) [Feat] pd: Speak a versioned control-plane wire format on NIXL
- [#55224](https://github.com/sgl-project/sglang/pull/55224) [Fix] GLM-5.3-Flash: Relay image embeddings across MTP prefill stages
- [#56203](https://github.com/sgl-project/sglang/pull/56203) [Test] deepseek-v4.1: Cover per-request SWA replay in the DP graph vote
- [#56656](https://github.com/sgl-project/sglang/pull/56656) [Feat] moe: Allow FlashInfer one-sided A2A with attention TP inside DP attention
- [#56840](https://github.com/sgl-project/sglang/pull/56840) [Feat] flashinfer-autotune: Keep MegaMoE tuning in the managed v2 store
- [#52648](https://github.com/sgl-project/sglang/pull/52648) [Fix] function_call: Drop Gemma 4 tool calls cut off by max_tokens
- [#44359](https://github.com/sgl-project/sglang/pull/44359) [Feat] [NVIDIA] flashinfer_megamoe: SM120 prefill support with FlashInfer's cake MegaMoE backend (DeepSeek-V4-Flash)
- [#55870](https://github.com/sgl-project/sglang/pull/55870) [CI] permissions: grant ci access for team-ai
- [#54692](https://github.com/sgl-project/sglang/pull/54692) [Feat] model: Add core Day-0 support for Amazon Ergo
- [#52849](https://github.com/sgl-project/sglang/pull/52849) [Feat] [NPU] DSpark: Enable DeepSeek V4.1 compact verify on Ascend A3 and A5
- [#56750](https://github.com/sgl-project/sglang/pull/56750) [Fix] [AMD] linear-attn: Reject aiter verify for ReplaySSM spec before the Mamba2 model check
- [#56844](https://github.com/sgl-project/sglang/pull/56844) [Feat] rust-server: Let an embedding package declare a route's auth level
- [#56839](https://github.com/sgl-project/sglang/pull/56839) [Fix] disaggregation: End a unified-memory page-move wait with the transfer, not a deadline of its own
- [#56814](https://github.com/sgl-project/sglang/pull/56814) [Fix] rust-server: Count a dropped call's speculative verify steps with its tokens
- [#56608](https://github.com/sgl-project/sglang/pull/56608) [Fix] pd: Count a decode server's time to first token from the prefill's receipt
- [#56493](https://github.com/sgl-project/sglang/pull/56493) [Feat] rust-server: Refuse or classify every /generate request field outside the schema
- [#56463](https://github.com/sgl-project/sglang/pull/56463) [Perf] entrypoints: Serve /metrics from a helper process so scrapes do not stall token streams
- [#56462](https://github.com/sgl-project/sglang/pull/56462) [Fix] disaggregation: Give each decode request its own prefill parallel-info retry budget
- [#56461](https://github.com/sgl-project/sglang/pull/56461) [Fix] observability: Time a PD decode server's non-streaming requests from the first prebuilt stamp
- [#57205](https://github.com/sgl-project/sglang/pull/57205) [Fix] quantization: Skip a fused layer when the ignore list names it directly
- [#55822](https://github.com/sgl-project/sglang/pull/55822) [Test] [AMD] lingbot-vla: Expect the CI step override in the LingBot-VLA-2.0 test
- [#57247](https://github.com/sgl-project/sglang/pull/57247) [Fix] [AMD] dflash: Skip the SWA draft verify path for MLA drafts
- [#57178](https://github.com/sgl-project/sglang/pull/57178) [Fix] ci: Set is_single_token_read=False in test_truncated_cross_encoder_pair_keeps_one_type_id_per_token
- [#56953](https://github.com/sgl-project/sglang/pull/56953) [Feat] simulator: Model output lengths and speculative decoding
- [#57128](https://github.com/sgl-project/sglang/pull/57128) [Perf] diffusion: fix bugs from upgrading torch to 2.15
- [#54357](https://github.com/sgl-project/sglang/pull/54357) [Perf] MiniMax-M3: Run the vision patch embedding through Conv3dLayer
- [#56208](https://github.com/sgl-project/sglang/pull/56208) [Feat] ernie55: Add NVIDIA megakernel low-latency decode binding
- [#56551](https://github.com/sgl-project/sglang/pull/56551) [Perf] [AMD] moe: Sort Kimi-K3 A8W4 routes with an in-tree counting sort on gfx950
- [#56046](https://github.com/sgl-project/sglang/pull/56046) [Fix] nemotron-decision: Allow the full 128K input budget
- [#56812](https://github.com/sgl-project/sglang/pull/56812) [CI] [AMD] agentx: Translate options removed in SGLang 1.0 from InferenceX recipes
- [#57025](https://github.com/sgl-project/sglang/pull/57025) [CI] [AMD] agentx: Sync nightly recipes with InferenceX main
- [#57198](https://github.com/sgl-project/sglang/pull/57198) [Refactor] simulator: Replace Rust router bindings with Python placement policies
- [#54981](https://github.com/sgl-project/sglang/pull/54981) [Fix] parser: Keep DeepSeek output when a length finish splits UTF-8
- [#47859](https://github.com/sgl-project/sglang/pull/47859) [Feat] moe: Add Mooncake Elastic EP scale-up support
- [#49082](https://github.com/sgl-project/sglang/pull/49082) [Perf] [NVIDIA] kda: Use 8-row value tiles for the FP32-state packed decode on SM90 and SM10x
- [#55284](https://github.com/sgl-project/sglang/pull/55284) [Fix] function_call: Flush Gemma 4 text held for a partial tool marker
- [#56316](https://github.com/sgl-project/sglang/pull/56316) [Perf] cuda_graph: Pre-capture MetadataGlueGraph and pre-upload full CUDA graphs at init
- [#56783](https://github.com/sgl-project/sglang/pull/56783) [Fix] [NVIDIA] modelopt: Release replaced MoE blocks after NVFP4 intermediate padding
- [#56041](https://github.com/sgl-project/sglang/pull/56041) [Fix] model-loader: Load inline-only ModelOpt mixed-precision configs
- [#56399](https://github.com/sgl-project/sglang/pull/56399) [Fix] attention: Guard FA3 scheduler metadata for bidirectional decode
- [#46754](https://github.com/sgl-project/sglang/pull/46754) [Fix] scoring: Correct GDN delimiter state and empty MIS readouts
- [#56190](https://github.com/sgl-project/sglang/pull/56190) [Fix] bench: Sample setwise score inputs from the tokenizer vocabulary
- [#54581](https://github.com/sgl-project/sglang/pull/54581) [Feat] [SM80] deepseek_v4: Decode e4m3 bytes in the KV dequant and Engram gather

#### 🐛 New Issues
- [#57059](https://github.com/sgl-project/sglang/issues/57059) [Bug] Scheduler dies with AssertionError in add_input_logprob_return_values (len(input_token_logprobs_val) != relevant_tokens_len) when an echo+logprobs completion runs in a busy chunked-prefill batch (Qwen3.5-4B) 💬2
- [#57082](https://github.com/sgl-project/sglang/issues/57082) [Bug] CPU: parse_lscpu_topology reads an L2 column as L3, so every CPU becomes its own block and memory is split per CPU 💬1
- [#57280](https://github.com/sgl-project/sglang/issues/57280) [Bug] Qwen4 compressed-QSA silently returns wrong/nondeterministic output with --dcp-size > 1
- [#57277](https://github.com/sgl-project/sglang/issues/57277) [Bug] OOB memory accesses, ignored inner strides, int32 offset overflows, and no_combine remote-route leakage in ep_moe_kernels.py / deep_gemm.py
- [#57258](https://github.com/sgl-project/sglang/issues/57258) [CI] test_norm.py bitexact RMSNorm tests ([4113]) fail on main: not bit-exact with F.rms_norm under Torch 2.15
- [#57269](https://github.com/sgl-project/sglang/issues/57269) [Bug] fp8_kernel.py: 3D column-major scale crash/corruption and int32 offset overflows in MLA/block/group-dequant FP8 kernels
- [#57266](https://github.com/sgl-project/sglang/issues/57266) [Bug] `CohereCommand4Detector` reasoning streaming leaks echoed `<|START_THINKING|>` and silently drops final answer on multi-token chunks
- [#57256](https://github.com/sgl-project/sglang/issues/57256) [Bug] CI reuses incomplete FlashInfer source cache after a successful install
- [#57233](https://github.com/sgl-project/sglang/issues/57233) [Bug] [InferHunt] DeepSeekV32/V41Detector detect_and_parse silently drops valid tool call when argument contains literal closing DSML block tag
- [#57232](https://github.com/sgl-project/sglang/issues/57232) [Bug] [InferHunt] MuseGlimmerDetector silently drops leading prose in non-streaming when unframed text starts with to=... and contains <|message|>
- [#57231](https://github.com/sgl-project/sglang/issues/57231) [Bug] [InferHunt] Qwen4Detector prematurely closes tool call on mid-line </function>\n</tool_call> inside parameter value
- [#57212](https://github.com/sgl-project/sglang/issues/57212) [Bug] Decode requests can block later requests after a KV transfer stalls
- [#57071](https://github.com/sgl-project/sglang/issues/57071) [CI] test_kda_fused_verify_backend.py fails on main: SimpleNamespace has no attribute 'verify_scratch_rows'
- [#57157](https://github.com/sgl-project/sglang/issues/57157) [Bug] Default overlap scheduler corrupts `repetition_penalty`, `presence_penalty`, and `frequency_penalty` by penalizing `origin_input_ids[-1]` (last prompt token) on the first decode step
- [#57156](https://github.com/sgl-project/sglang/issues/57156) [Bug] Non-streaming `detect_and_parse()` in 5 tool-call detectors (`hermes`, `cohere_command4`, `dots`, `lfm2`, `xing4_0`) silently drops all normal text between and after tool-call blocks
- [#57153](https://github.com/sgl-project/sglang/issues/57153) [Feature] sampling: Support Trace Replay for Normal Decoding
- [#57152](https://github.com/sgl-project/sglang/issues/57152) [Bug] [NPU] Ascend split KV fails to release pages on PD decode retraction
- [#57142](https://github.com/sgl-project/sglang/issues/57142) [RFC] HiDraft: hierarchical draft KV and target-guided draft attention for long-context speculative decoding
- [#57123](https://github.com/sgl-project/sglang/issues/57123) [Bug][SM100] _use_jit_softmax() lacks vocab_size capacity guard — crashes softmax.cuh:321 on B200 with Qwen4 (vocab_size=248320)
- [#57122](https://github.com/sgl-project/sglang/issues/57122) [Feature][MoE] Support test-time TopK norm calibration ("Watch Your Norms", Eq. 4 token_alpha) for dynamic num_experts_per_tok
- [#57112](https://github.com/sgl-project/sglang/issues/57112) [Bug] top_p_renorm_probs_triton outputs all-zero rows when rounded softmax sum < 1 - top_p
- [#57111](https://github.com/sgl-project/sglang/issues/57111) [Bug] --mamba-radix-cache-strategy no_buffer with --decode-context-parallel-size 2 crashes every scheduler after start-up (MambaComponent asserts page_size=1, gets the DCP-widened 2)
- [#57109](https://github.com/sgl-project/sglang/issues/57109) [Feature] sglang-server: Support inbound HTTPS in the native Rust frontend
- [#57079](https://github.com/sgl-project/sglang/issues/57079) [Bug] base64 logprob, sampling-mask and routed-experts fields are host-endian, garbled on big-endian hosts
- [#57030](https://github.com/sgl-project/sglang/issues/57030) [Bug] pd: Mooncake TCP KV transfers fail at page size 1 once the decode server has running requests
- [#57022](https://github.com/sgl-project/sglang/issues/57022) [Bug] Deterministic mode: Qwen4 sparse-attention (QSA) decode on SM120 still depends on batch size (FlashInfer trtllm KV split)

#### 🔒 Closed Issues
- [#37944](https://github.com/sgl-project/sglang/issues/37944) [Feature] Dynamic Prefill Context Parallelism
- [#53571](https://github.com/sgl-project/sglang/issues/53571) [Bug] mxfp4: the SM120 CUTLASS preprocessing assumes GPT-OSS pair-wise w13 rows and hardcodes its SwiGLU scalars
- [#38710](https://github.com/sgl-project/sglang/issues/38710) [Bug] enable_aiter_allreduce_fusion auto-enable is commented out while the log still claims it was enabled
- [#43707](https://github.com/sgl-project/sglang/issues/43707) [Bug] NanoNemotron globally disables PIL MAX_IMAGE_PIXELS and removes decompression-bomb protection
- [#43034](https://github.com/sgl-project/sglang/issues/43034) A question about SGLang and SGLang Omni
- [#56201](https://github.com/sgl-project/sglang/issues/56201) [Bug] fused_add_rmsnorm changes BF16 output across the 512-token boundary
- [#43730](https://github.com/sgl-project/sglang/issues/43730) [Bug][ROCm] NGRAM speculative decoding on a DSA model (GLM-5.3, gfx942): HSA 0x1016 on every rank after the first ~50k-token prompt
- [#43725](https://github.com/sgl-project/sglang/issues/43725) [Bug] NGRAM speculative decoding over-samples token id 0 at temperature > 0 (zero-padded draft tree)
- [#43710](https://github.com/sgl-project/sglang/issues/43710) [Bug] Qwen-VL decodes full-resolution video frames before applying the final pixel budget
- [#43649](https://github.com/sgl-project/sglang/issues/43649) [Roadmap] PD Disaggregation Layerwise KV Transfer
- [#43615](https://github.com/sgl-project/sglang/issues/43615) [Bug] KDA prefill dispatch sends packed one-token batches with FP32 state into BF16-only FlashInfer recurrence
- [#43514](https://github.com/sgl-project/sglang/issues/43514) [Bug] DFlash + Qwen3.8-27B: speculative decoding accept rate drops to 0 during serving
- [#52647](https://github.com/sgl-project/sglang/issues/52647) [Bug] Gemma 4 non-streaming responses leak tool-call markup when max_tokens cuts the call
- [#57071](https://github.com/sgl-project/sglang/issues/57071) [CI] test_kda_fused_verify_backend.py fails on main: SimpleNamespace has no attribute 'verify_scratch_rows'
- [#57142](https://github.com/sgl-project/sglang/issues/57142) [RFC] HiDraft: hierarchical draft KV and target-guided draft attention for long-context speculative decoding

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 138,749 · **Open issues:** 3,032 · **Last push:** <1h ago

On December 11, 2026, llama.cpp released several new versions, including b13171, which supports LIGHTNING_INDEXER on devices without fp16, enhancing Vulkan performance on various hardware. Additionally, b13170 addressed an RPC issue that previously caused server crashes by preventing custom operations from running on the server, which will improve stability in multi-client setups. Key merged features included new support for the Dspark Spark2.5 model and optimizations for various backends like Hexagon and Vulkan. Among the newly reported issues, #34321 highlighted an inconsistent size bug for the CUDA implementation of llama-imatrix, drawing attention to potential memory handling concerns.

#### 🚀 New Releases
- [b13171](https://github.com/ggml-org/llama.cpp/releases/tag/b13171) b13171
- [b13170](https://github.com/ggml-org/llama.cpp/releases/tag/b13170) b13170
- [b13159](https://github.com/ggml-org/llama.cpp/releases/tag/b13159) b13159
- [b13146](https://github.com/ggml-org/llama.cpp/releases/tag/b13146) b13146
- [b13145](https://github.com/ggml-org/llama.cpp/releases/tag/b13145) b13145
- [b13144](https://github.com/ggml-org/llama.cpp/releases/tag/b13144) b13144

#### ✅ Merged PRs
- [#34402](https://github.com/ggml-org/llama.cpp/pull/34402) release : remove macos-cpu x64 job
- [#34034](https://github.com/ggml-org/llama.cpp/pull/34034) mtmd, model: support cohere-transcribe-2.0
- [#34351](https://github.com/ggml-org/llama.cpp/pull/34351) server: add /models/unload?wait=1 (sync wait)
- [#34226](https://github.com/ggml-org/llama.cpp/pull/34226) llama : allow moe cache direct io on macOS
- [#34092](https://github.com/ggml-org/llama.cpp/pull/34092) vulkan: let RMS_NORM_MUL_ROPE write over the norm input
- [#33937](https://github.com/ggml-org/llama.cpp/pull/33937) vulkan : support LIGHTNING_INDEXER on devices without fp16
- [#34337](https://github.com/ggml-org/llama.cpp/pull/34337) opencl: bug fix, do not fuse the q4_K gate/up GLU when its output overlaps the input
- [#34257](https://github.com/ggml-org/llama.cpp/pull/34257) hexagon: vectorize scale loads in flat f32 dequantize helpers
- [#33570](https://github.com/ggml-org/llama.cpp/pull/33570) hex-conv2d: fix fold path bug when output has short rows
- [#33985](https://github.com/ggml-org/llama.cpp/pull/33985) mtmd : prepare d1-2B and d1-Omni-2B for feature parity
- [#34328](https://github.com/ggml-org/llama.cpp/pull/34328) server: service mode respect `--models-max` and `--models-memory-margin`
- [#32995](https://github.com/ggml-org/llama.cpp/pull/32995) mtmd : fix MiniCPM-V 4.7 image separator positions
- [#34280](https://github.com/ggml-org/llama.cpp/pull/34280) hexagon: add IQ4_XS support
- [#34316](https://github.com/ggml-org/llama.cpp/pull/34316) Model: add Dspark Spark2.5 support
- [#31489](https://github.com/ggml-org/llama.cpp/pull/31489) server: add service mode, control endpoint via .sock
- [#33779](https://github.com/ggml-org/llama.cpp/pull/33779) vulkan : fix scalar flash attention for narrow KV tiles
- [#32939](https://github.com/ggml-org/llama.cpp/pull/32939) ggml-zendnn : add Q4_0 quantization support
- [#34254](https://github.com/ggml-org/llama.cpp/pull/34254) dflash : load and apply optional attention biases
- [#34118](https://github.com/ggml-org/llama.cpp/pull/34118) ggml-zdnn: tile flash attention kv by nnpa_max_dim_idx_size
- [#34301](https://github.com/ggml-org/llama.cpp/pull/34301) chore: Rename Kolibri model to Bienenelfe
- [#34302](https://github.com/ggml-org/llama.cpp/pull/34302) rpc : do not run custom ops on the server

#### 🐛 New Issues
- [#34321](https://github.com/ggml-org/llama.cpp/issues/34321) Misc. bug: llama-imatrix: collect_imatrix: inconsistent size for CUDA0 (360448 vs 90112) `bug-unconfirmed` 💬2
- [#34326](https://github.com/ggml-org/llama.cpp/issues/34326) SYCL: mid-prefill abort at 260096 processed tokens (127 x ubatch) - lightning-indexer launch exceeds the int id-query range 💬2
- [#34375](https://github.com/ggml-org/llama.cpp/issues/34375) Vulkan: FLASH_ATTN_EXT prefill with head size 256 is ~3x slower than SYCL on Intel Arc Pro B70 (Xe2); dominates deep-context prefill for qwen4exp 💬1
- [#34377](https://github.com/ggml-org/llama.cpp/issues/34377) Misc. bug: CUDA batch copy leaks pinned host memory on Linux 6.11 when the CPU span is 2 GiB or more 💬1
- [#34331](https://github.com/ggml-org/llama.cpp/issues/34331) Eval bug: qwen4exp: doubled/repeated token fragments when a prompt is processed on top of a resumed (checkpointed) context `bug-unconfirmed` 💬1
- [#34324](https://github.com/ggml-org/llama.cpp/issues/34324) Feature Request: more intelligent termination of slot/sequence when context space is contended `enhancement`
- [#34315](https://github.com/ggml-org/llama.cpp/issues/34315) Feature Request: Add Configurable RAM Cache for PLE (per_layer_token_embd) with LRU Eviction `enhancement` 💬1
- [#34308](https://github.com/ggml-org/llama.cpp/issues/34308) Eval bug: CUDA compute buffer +64 MiB with q8_0 KV cache since #34030 (Qwen4-35B-A3B), OOM on 6 GB 💬1
- [#34314](https://github.com/ggml-org/llama.cpp/issues/34314) [SYCL] Heap corruption ("double free or corruption") at grouped-MoE XMX GEMM on Arc A770 (Xe-HPG) — build 13151, qwen4exp model 💬1
- [#34403](https://github.com/ggml-org/llama.cpp/issues/34403) Eval bug: qwen4exp layer split sends two hc-wide tensors per token across each device boundary `bug-unconfirmed`
- [#34395](https://github.com/ggml-org/llama.cpp/issues/34395) Misc. bug: llama serve crashes when starting with --embedding or --embeddings `bug-unconfirmed`
- [#34394](https://github.com/ggml-org/llama.cpp/issues/34394) Misc. bug: [InferHunt] Kimi-K3 PEG parser ignores `parallel_tool_calls: false` and emits multiple parallel tool calls
- [#34393](https://github.com/ggml-org/llama.cpp/issues/34393) Misc. bug: [InferHunt] DeepSeek V4 PEG parser returns HTTP 500 with `--reasoning-format none` and tools enabled
- [#34388](https://github.com/ggml-org/llama.cpp/issues/34388) Feature Request: CUDA graphs for prompt micro-batches when a model is split over several GPUs
- [#34378](https://github.com/ggml-org/llama.cpp/issues/34378) Eval bug: no-cache attention mask fill takes ~7 ms of CPU per 2048-token embedding batch
- [#34370](https://github.com/ggml-org/llama.cpp/issues/34370) Feature Request: [SYCL] Replace deprecated functions/forms with SYCL 2020 alternative `enhancement`
- [#34369](https://github.com/ggml-org/llama.cpp/issues/34369) CUDA: ~10% decode regression on Inkling 2 (inkling2_loop) between b12973 and b13085, caused by #34030 (ggml-alloc: reuse view parents in place)
- [#34366](https://github.com/ggml-org/llama.cpp/issues/34366) vulkan: GGML_VK_PERF_LOGGER_CONCURRENT never logs the last group of each graph
- [#34362](https://github.com/ggml-org/llama.cpp/issues/34362) Misc. bug: server: a prompt that cannot be split can wait without limit behind slots with a lower id
- [#34360](https://github.com/ggml-org/llama.cpp/issues/34360) Eval bug: LFM3-1.7B calls a tool again instead of replying when thinking is off
- [#34355](https://github.com/ggml-org/llama.cpp/issues/34355) ggml-backend-meta : stack overflow in ggml_backend_meta_get_split_state with --split-mode tensor (qwen4exp)
- [#34344](https://github.com/ggml-org/llama.cpp/issues/34344) Misc. bug: LlamaHfVocab drops non-special added_tokens with id < vocab_size (breaks CellGemma gene tokens) `bug-unconfirmed`
- [#34341](https://github.com/ggml-org/llama.cpp/issues/34341) Eval bug: models cant run on b580 (different sources and quants) `bug-unconfirmed`
- [#34332](https://github.com/ggml-org/llama.cpp/issues/34332) llama_model_init_from_user creates absent optional tensors as F32 (e.g. ffn_gate_up_exps, attention biases, k_scale/v_scale)
- [#34322](https://github.com/ggml-org/llama.cpp/issues/34322) Eval bug: SYCL bf16 src0 misses the F16-only GEMV fast-path chain - up to ~1300x slowdown on small non-contiguous weights (Qwen4-A3B ple_conv1d)
- [#34311](https://github.com/ggml-org/llama.cpp/issues/34311) Eval bug: OpenCL on Adreno allocates 334 MiB of transpose buffers that nothing uses since #22335
- [#34306](https://github.com/ggml-org/llama.cpp/issues/34306) convert : Granite Switch systemone template is hardcoded in the converter and does not match the checkpoint's decision prompt `bug-unconfirmed`

#### 🔒 Closed Issues
- [#22531](https://github.com/ggml-org/llama.cpp/issues/22531) Feature Request: allow the web UI to be used with other backends
- [#34142](https://github.com/ggml-org/llama.cpp/issues/34142) Eval bug: Vulkan integer dot product halves IQ4_XS MUL_MAT_ID output on gfx906 (Vega 20) — silent, Q5_K unaffected
- [#29183](https://github.com/ggml-org/llama.cpp/issues/29183) [SYCL] DeltaNet kernel produces token soup on long prompts (Qwen3.6, Qwen3.8, Nemotron)
- [#17798](https://github.com/ggml-org/llama.cpp/issues/17798) Feature Request: Add support for Multilple Responses in WebUI
- [#27360](https://github.com/ggml-org/llama.cpp/issues/27360) Eval bug: Vulkan/RADV Radeon 680M regression: --load-mode auto causes device loss/OOM on large Gemma model; --load-mode mmap fixes it
- [#31012](https://github.com/ggml-org/llama.cpp/issues/31012) Misc. bug: FP4 quantization should support round to even
- [#31085](https://github.com/ggml-org/llama.cpp/issues/31085) [Misc] Windows CUDA prebuilt binaries stuck at b11828 while release tags keep advancing (b11846..b11852)
- [#28986](https://github.com/ggml-org/llama.cpp/issues/28986) Compile bug: RISC-V type 'vfloat32m8_t' requires the 'zve32f' extension
- [#30920](https://github.com/ggml-org/llama.cpp/issues/30920) Vulkan: Mali-G710 (Android 16, VK 1.1) still crashes in QueueSubmit after applying #28593 null-pointer fixes
- [#31123](https://github.com/ggml-org/llama.cpp/issues/31123) Eval bug: [SYCL] oneDNN fused-SDPA flash-attention path only used for first context in a process; subsequent contexts fall back to native kernel
- [#31150](https://github.com/ggml-org/llama.cpp/issues/31150) Misc. bug: /v1/systemone in router mode — concurrent requests kill the decision model instance (exit 1, no error line)
- [#31245](https://github.com/ggml-org/llama.cpp/issues/31245) Eval bug: GGML_ASSERT(t_start > 0) in server-common.h set_prompt_last aborts llama-server on Windows (0xc0000409) after ~1.5M tasks
- [#31194](https://github.com/ggml-org/llama.cpp/issues/31194) Feature Request: modifying the data layout of its K-quants format to improve GPU memory access efficiency
- [#31219](https://github.com/ggml-org/llama.cpp/issues/31219) Eval bug: Segmentation fault during prefill with mixed ROCm/Vulkan
- [#31232](https://github.com/ggml-org/llama.cpp/issues/31232) Eval bug: Stream resume produced no new bytes, giving up Llama.3.2.1Bl on llama-server returns error
- [#31261](https://github.com/ggml-org/llama.cpp/issues/31261) Eval bug: Vulkan multi-GPU layer split on 2x Intel Arc Pro B65 (Battlemage, Mesa 26.2.5 ANV): decode drops ~35% and becomes unstable, degrades over repetitions
- [#31281](https://github.com/ggml-org/llama.cpp/issues/31281) Eval bug: GLM 5.3 (non flash) doesn't load with Tensor Split and CUDA backend
- [#31228](https://github.com/ggml-org/llama.cpp/issues/31228) spec: DFlash drafters with attention_bias=true (the gpt-oss drafters) fail to load — "wrong number of tensors; expected 123, got 91"

### Ollama (`ollama/ollama`)

**Stars:** 189,921 · **Open issues:** 5,063 · **Last push:** 6h ago

On December 11, 2026, Ollama did not release any new versions, but several important enhancements were merged, including improvements to the MLX framework, such as #20323, which expires unused disk caches, and #20344, which speeds up batched speculative decoding. The inkling2 update (#20356) introduced faster relative attention, and updates to the MLX, MLX-C included a version bump (#20345). A notable new issue reported is #20372, concerning local inference server authentication keys. Overall, it was a routine maintenance day with significant improvements to optimize performance and address user feedback.

#### ✅ Merged PRs
- [#20368](https://github.com/ollama/ollama/pull/20368) docs: add 5 additional errors and improve context
- [#20323](https://github.com/ollama/ollama/pull/20323) mlx: expire unused disk caches and clarify disk limits
- [#20344](https://github.com/ollama/ollama/pull/20344) mlxrunner: speed up batched speculative decoding
- [#20296](https://github.com/ollama/ollama/pull/20296) mlxrunner: batched DFlash2 serving with packed Qwen4 and 3.8 flash next verification
- [#20356](https://github.com/ollama/ollama/pull/20356) inkling2: faster relative attention
- [#20346](https://github.com/ollama/ollama/pull/20346) test: skip compute-heavy MLX tests on CPU under the race detector
- [#20362](https://github.com/ollama/ollama/pull/20362) mlx: read non-contiguous arrays in row-major order
- [#20108](https://github.com/ollama/ollama/pull/20108) app: report interrupted desktop chat streams
- [#20345](https://github.com/ollama/ollama/pull/20345) MLX, MLX-C: version bump
- [#20337](https://github.com/ollama/ollama/pull/20337) mlxthread: make the QoS tests robust

#### 🐛 New Issues
- [#20372](https://github.com/ollama/ollama/issues/20372) Local inference server authentication key `feature request` 💬1
- [#20357](https://github.com/ollama/ollama/issues/20357) Codex compaction with inkling-2-mini often fails with HTTP 500 after Ollama's internal retry `bug` 💬1
- [#20363](https://github.com/ollama/ollama/issues/20363) Claude Desktop Utiliser les modèles Ollama dans Claude sur macOS. Ollama . Prise en charge de Windows bientôt disponible `feature request` 💬1
- [#20379](https://github.com/ollama/ollama/issues/20379) macOS app silently falls back to empty default models dir when OLLAMA_MODELS volume mounts after login
- [#20378](https://github.com/ollama/ollama/issues/20378) macOS app hangs on launch: main thread blocked mounting an SMB login item (LSSharedFileListItemResolve → NetFSMountURLSync)

#### 🔒 Closed Issues
- [#20129](https://github.com/ollama/ollama/issues/20129) embeddinggemma fails to load on 0.40.19: wrong number of tensors; expected 316, got 314
- [#20347](https://github.com/ollama/ollama/issues/20347) ollama timing out (context limit isnt hit), qwen3.8
- [#15107](https://github.com/ollama/ollama/issues/15107) 10 minutes http client timeout is too low when image generation is done on CPU
- [#20372](https://github.com/ollama/ollama/issues/20372) Local inference server authentication key
- [#15598](https://github.com/ollama/ollama/issues/15598) MLX backend for image generation wastes a lot of CPU time

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,968 · **Open issues:** 6,253 · **Last push:** <1h ago

On December 11, 2026, LiteLLM released three new versions: v1.108.30 (LTS), v1.115.0-dev.1, and v1.114.0-rc.2, with v1.115.0-dev.1 introducing user authorization through a delegated Okta app, while v1.114.0-rc.2 included several bug fixes and new features as part of its pre-release phase. Noteworthy merged pull requests include enhancements to user sign-in time stamping in UTC and the introduction of a LiteLLM reading view for Markdown artifact sharing. Among the new issues reported, a critical bug identifies that the /v1/messages endpoint to Bedrock continues to generate output even after client disconnection, signaling urgent attention needed for developers.

#### 🚀 New Releases
- [v1.108.30](https://github.com/BerriAI/litellm/releases/tag/v1.108.30) 1.108.30 (LTS)
- [v1.115.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-dev.1) v1.115.0-dev.1
- [v1.114.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.2) v1.114.0-rc.2
- [v1.113.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.2) v1.113.2

#### ✅ Merged PRs
- [#58063](https://github.com/BerriAI/litellm/pull/58063) fix(db): stamp the user sign-in writes in UTC
- [#58005](https://github.com/BerriAI/litellm/pull/58005) feat(artifacts): explore pages shared across the gateway
- [#57985](https://github.com/BerriAI/litellm/pull/57985) feat(artifacts)!: publish Markdown with a LiteLLM reading view
- [#58018](https://github.com/BerriAI/litellm/pull/58018) test(anthropic): guard that a deployment's extra_body service_tier reaches Anthropic unchanged
- [#58038](https://github.com/BerriAI/litellm/pull/58038) fix(router): fill a wildcard deployment reached by its id, an alias or a routing group
- [#58037](https://github.com/BerriAI/litellm/pull/58037) ci(osv): defer orjson advisories in the CI dependency group
- [#58035](https://github.com/BerriAI/litellm/pull/58035) test(integration): expect the built-in artifacts MCP server in two listings
- [#58028](https://github.com/BerriAI/litellm/pull/58028) fix(accounting): send a failed retry batch one at a time under one 5 s deadline instead of one pass per team
- [#58024](https://github.com/BerriAI/litellm/pull/58024) fix(cost): bill a bedrock/-prefixed application profile ARN base_model at its own cost-map row
- [#57970](https://github.com/BerriAI/litellm/pull/57970) test(integration): share the cached answer across keys in the exempt key replay test
- [#57979](https://github.com/BerriAI/litellm/pull/57979) fix(mcp): seal MCP bridge grants with the FIPS provider's AES-256-GCM in fips_mode
- [#58013](https://github.com/BerriAI/litellm/pull/58013) test(prometheus): exercise cache hits in each caller partition
- [#58009](https://github.com/BerriAI/litellm/pull/58009) test(router): pin the clock in the OTPM concurrency test
- [#58017](https://github.com/BerriAI/litellm/pull/58017) test(arize): check the caller-partitioned cache key header
- [#57977](https://github.com/BerriAI/litellm/pull/57977) fix(db): count only checked-out connections as a busy native pool, and cancel the abandoned health connect on close
- [#58003](https://github.com/BerriAI/litellm/pull/58003) fix(safeguards): keep the newest turn and each kept result's tool call in the classifier transcript
- [#57557](https://github.com/BerriAI/litellm/pull/57557) feat(proxy): per AI tool budgets for teams and members as tag budgets
- [#57989](https://github.com/BerriAI/litellm/pull/57989) fix(cli): keep certifi roots in lite when truststore replaces the preloaded TLS context of requests 2.32.0 to 2.32.4
- [#57905](https://github.com/BerriAI/litellm/pull/57905) fix(a2a): allow card_resolver import and proxy startup without a2a-sdk
- [#57973](https://github.com/BerriAI/litellm/pull/57973) fix(proxy): backport orjson to meteorjson swap to stable/1.112.x (#57901)
- [#57948](https://github.com/BerriAI/litellm/pull/57948) fix(proxy): backport orjson to meteorjson swap to rc/1.114.0 (#57901)
- [#57958](https://github.com/BerriAI/litellm/pull/57958) fix(proxy): backport orjson to meteorjson swap to stable/1.113.x (#57901)
- [#57982](https://github.com/BerriAI/litellm/pull/57982) fix(fal_ai): send the H3 Max Turbo reference-to-video image as reference_image_urls
- [#57868](https://github.com/BerriAI/litellm/pull/57868) fix(cost-map): sync Fal Flux 3.1 Fast video, Krea V3, Seedream 5.5, Recraft V4.1 Flash V2, and the Happy Wan promotion end
- [#57908](https://github.com/BerriAI/litellm/pull/57908) feat(artifacts): let an admin limit how widely artifact pages may be shared
- [#57972](https://github.com/BerriAI/litellm/pull/57972) test(mcp): expect built-in artifact tools in listings
- [#48757](https://github.com/BerriAI/litellm/pull/48757) fix(bedrock,anthropic): keep text written before the JSON mode tool call
- [#57869](https://github.com/BerriAI/litellm/pull/57869) perf(messages): pipe Rust stream chunks to the event loop over a socket
- [#57951](https://github.com/BerriAI/litellm/pull/57951) feat(cost-map): add together_ai/deepseek-ai/DeepSeek-V4.1-Flash-1017-spot at Together's API price
- [#57927](https://github.com/BerriAI/litellm/pull/57927) fix(azure): prefer deployment Entra credentials over ambient keys across all endpoints
- [#57271](https://github.com/BerriAI/litellm/pull/57271) fix(proxy): enforce team ACLs on team admin auto-router writes
- [#57936](https://github.com/BerriAI/litellm/pull/57936) fix(projects): load /project/info without per-model spend when its query fails or stalls
- [#57930](https://github.com/BerriAI/litellm/pull/57930) fix(proxy): add opt-in fail_closed mode for prompt injection detection
- [#57536](https://github.com/BerriAI/litellm/pull/57536) fix(openai): return the upstream error when the drop_params resend is also rejected
- [#57914](https://github.com/BerriAI/litellm/pull/57914) fix(logging): preserve Responses API text parts when stripping base64 files
- [#57909](https://github.com/BerriAI/litellm/pull/57909) fix(openai): list partial_images as a supported image generation and edit param
- [#57939](https://github.com/BerriAI/litellm/pull/57939) test(cache): find caller-partitioned response cache entries
- [#57959](https://github.com/BerriAI/litellm/pull/57959) test(anthropic): find caller-partitioned refusal cache entries
- [#57896](https://github.com/BerriAI/litellm/pull/57896) feat(mcp): change who can open an artifact page without republishing it
- [#57877](https://github.com/BerriAI/litellm/pull/57877) feat(terraform): add litellm_customer resource and customer data sources
- [#57898](https://github.com/BerriAI/litellm/pull/57898) feat(proxy): add per-deployment upstream keepalive_timeout
- [#57934](https://github.com/BerriAI/litellm/pull/57934) fix(proxy): backport orjson to meteorjson swap to lts/1.108.x (#57901)
- [#57931](https://github.com/BerriAI/litellm/pull/57931) fix(openai)!: route gpt-transcribe to GPT audio transcription config (#44021)
- [#57883](https://github.com/BerriAI/litellm/pull/57883) fix(proxy): cap and expire Redis transaction buffer lists
- [#57875](https://github.com/BerriAI/litellm/pull/57875) feat(terraform): add litellm_skill resource and data sources
- [#57929](https://github.com/BerriAI/litellm/pull/57929) refactor(sdk): remove empty unused placeholder modules
- [#57925](https://github.com/BerriAI/litellm/pull/57925) refactor(router): remove orphaned endpoint eligibility helpers
- [#57924](https://github.com/BerriAI/litellm/pull/57924) refactor(router): remove orphaned fallback constants and MidStreamFallbackControls
- [#57884](https://github.com/BerriAI/litellm/pull/57884) feat(mcp): find artifact pages other people shared with the caller
- [#57928](https://github.com/BerriAI/litellm/pull/57928) refactor(infinity): remove duplicate INFINITY_API_KEY lookup in rerank config
- [#57926](https://github.com/BerriAI/litellm/pull/57926) refactor(router): remove unreachable return in _should_cooldown_deployment
- [#57918](https://github.com/BerriAI/litellm/pull/57918) fix(sdk): keep the provider message when a 200 response carries an error body
- [#56846](https://github.com/BerriAI/litellm/pull/56846) perf(cost): build RustPrices once per model row and cost map version
- [#57856](https://github.com/BerriAI/litellm/pull/57856) perf(import): load requests, jinja2, and yaml on first use
- [#57906](https://github.com/BerriAI/litellm/pull/57906) fix(fal_ai): bill 1440p and 2160p videos at their cost map tier and send Flux 3.1 reference images as a list
- [#57842](https://github.com/BerriAI/litellm/pull/57842) fix(projects): report per-model spend on /project/info
- [#57916](https://github.com/BerriAI/litellm/pull/57916) fix(proxy): list wildcard models for a deployment that sets base_url instead of api_base
- [#57760](https://github.com/BerriAI/litellm/pull/57760) fix(auth): return prefetched key owner timestamps in UTC
- [#57885](https://github.com/BerriAI/litellm/pull/57885) feat(artifacts): expose artifacts as a built-in read-only MCP server
- [#57913](https://github.com/BerriAI/litellm/pull/57913) fix(proxy): count caller and deployment instructions on /v1/messages/count_tokens for OpenAI Responses models
- [#57901](https://github.com/BerriAI/litellm/pull/57901) fix(proxy): replace orjson with meteorjson
- [#57895](https://github.com/BerriAI/litellm/pull/57895) fix(cost-map): price Fal Vidu Q4 video rows at the rate Fal bills
- [#57904](https://github.com/BerriAI/litellm/pull/57904) feat(google_genai): native streamGenerateContent hook for custom providers
- [#57874](https://github.com/BerriAI/litellm/pull/57874) fix(auto_router): use shared human-ask extraction to skip harness noise
- [#57866](https://github.com/BerriAI/litellm/pull/57866) fix(cost-map): price databricks-kimi-k3-1-pro-fast at the rate Databricks now publishes
- [#57897](https://github.com/BerriAI/litellm/pull/57897) chore: bump versions on rc/1.114.0
- [#57850](https://github.com/BerriAI/litellm/pull/57850) fix(mistral): forward logprobs, top_logprobs, and prediction to the Mistral API
- [#57378](https://github.com/BerriAI/litellm/pull/57378) fix(fips): sign botocore's SigV4 in the FIPS provider, and let LITELLM_FIPS_MODE turn fips_mode on
- [#56355](https://github.com/BerriAI/litellm/pull/56355) fix(proxy): reset a regenerated key's earlier customers when its default end-user budget tier closes
- [#57751](https://github.com/BerriAI/litellm/pull/57751) test: quote sys.executable in test shebangs and credential helpers for paths with spaces
- [#57741](https://github.com/BerriAI/litellm/pull/57741) fix(model_info): return the cost-map capability keys get_model_info dropped
- [#57738](https://github.com/BerriAI/litellm/pull/57738) fix(cost): bill per-token priced openai and azure image deployments from usage
- [#57796](https://github.com/BerriAI/litellm/pull/57796) fix(vertex_ai): backport Discovery rank and Lyria pass-through spend to lts/1.108.x (#55284, #55825)
- [#57855](https://github.com/BerriAI/litellm/pull/57855) chore(release): backport #57621, #57678 to rc/1.114.0
- [#57748](https://github.com/BerriAI/litellm/pull/57748) fix(guardrails): check only the new chunk for end of stream in end_of_stream_only mode
- [#57881](https://github.com/BerriAI/litellm/pull/57881) fix(ui): remove (Qwen API) from Databricks provider label
- [#57548](https://github.com/BerriAI/litellm/pull/57548) fix(proxy): load bucket config when worker config is unset
- [#57888](https://github.com/BerriAI/litellm/pull/57888) fix(spend): count free Responses reads and cancels in daily activity
- [#57879](https://github.com/BerriAI/litellm/pull/57879) feat(ui): show owner email instead of user id on Artifacts page
- [#57890](https://github.com/BerriAI/litellm/pull/57890) chore: bump versions on stable/1.113.x
- [#57878](https://github.com/BerriAI/litellm/pull/57878) feat(artifacts): show owner email and share button on artifact viewer
- [#57156](https://github.com/BerriAI/litellm/pull/57156) fix(cost-map): update Replicate alibaba/wan-3 per second video prices
- [#57870](https://github.com/BerriAI/litellm/pull/57870) feat(artifacts)!: enable artifacts by default (opt-out)
- [#57862](https://github.com/BerriAI/litellm/pull/57862) fix(proxy): reject unusable budget durations on the project and tag endpoints with a 400
- [#57667](https://github.com/BerriAI/litellm/pull/57667) perf(sdk): load the OpenAI Assistants SDK types on first use instead of at import
- [#57526](https://github.com/BerriAI/litellm/pull/57526) fix(responses): bill reasoning deltas when a stream is cut or fails partway
- [#57861](https://github.com/BerriAI/litellm/pull/57861) feat(fireworks_ai): backport served-model and reported-cost logging to stable/1.113.x (#57642)
- [#57839](https://github.com/BerriAI/litellm/pull/57839) feat(fireworks_ai): backport served-model and reported-cost logging to rc/1.114.0 (#57642)
- [#57865](https://github.com/BerriAI/litellm/pull/57865) chore: bump versions on lts/1.108.x

#### 🐛 New Issues
- [#57987](https://github.com/BerriAI/litellm/issues/57987) [Bug]: /v1/messages to Bedrock keeps generating after the client disconnects (ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0 has no effect) `llm translation` 💬3
- [#57805](https://github.com/BerriAI/litellm/issues/57805) [Bug]: the proxy extra requires orjson, and five CVEs affect every orjson release from 3.10.6 through 3.13.0 💬2
- [#57773](https://github.com/BerriAI/litellm/issues/57773) [Feature]: Support configurable weekly budget window start day (e.g., Saturday 00:00 to Friday 23:59:59) `enhancement` 💬2
- [#57933](https://github.com/BerriAI/litellm/issues/57933) `/v1/models`: expose reasoning fields from `model_info` (supports_reasoning, reasoning_effort_levels, default_reasoning_effort), alias-aware `llm translation` 💬2
- [#58006](https://github.com/BerriAI/litellm/issues/58006) [Bug]: bedrock-runtime Responses API drops web_search for AWS OpenAI GPT models `bug` `llm translation` 💬2
- [#57795](https://github.com/BerriAI/litellm/issues/57795) [Feature]: Expose whether a streamed call's logged cost used the provider's final usage `llm translation` 💬2
- [#58046](https://github.com/BerriAI/litellm/issues/58046) [Bug]: DELETE /v1/videos/{video_id} returns 404 — video cancel/delete not exposed on Proxy (Volcengine Seedance) `bug` `llm translation` 💬1
- [#58048](https://github.com/BerriAI/litellm/issues/58048) [Bug]: ComplexityRouter._ensure_semantic_routelayer duplicates cold-start builds on cancel (missing PR #39954 fix) `bug` 💬1
- [#57937](https://github.com/BerriAI/litellm/issues/57937) [Feature]: Support configurable head|tail truncation for auto_router_max_input_chars `enhancement` 💬1
- [#57786](https://github.com/BerriAI/litellm/issues/57786) [Feature]: MCP client — restart a server's timeout on each progress notification, up to a maximum 💬1
- [#57920](https://github.com/BerriAI/litellm/issues/57920) [Feature]: Support audio transcription (/v1/audio/transcriptions) on the openrouter provider `enhancement` `llm translation` 💬1
- [#57940](https://github.com/BerriAI/litellm/issues/57940) [Bug]: Databricks rejects logprobs/top_logprobs and drops returned log probabilities 💬1
- [#57882](https://github.com/BerriAI/litellm/issues/57882) [Bug]: MCP OAuth with n8n fails when automatically requesting all advertised scopes — Incorrect padding / Authentication incomplete `bug` 💬1
- [#57894](https://github.com/BerriAI/litellm/issues/57894) [Feature]: OpenRouter models discovery to support images and other modalities `enhancement` `llm translation` 💬1
- [#57780](https://github.com/BerriAI/litellm/issues/57780) [Bug]: router_rust drops model_group_affinity_config when ComplexityRouter uses deployment_affinity `llm translation` 💬1
- [#58060](https://github.com/BerriAI/litellm/issues/58060) [Bug]: a guardrail run is logged twice when a wrapped apply_guardrail calls the parent's
- [#58059](https://github.com/BerriAI/litellm/issues/58059) [Bug]: guardrails run as policy pipeline steps are missing from the litellm_guardrail_* Prometheus metrics
- [#58055](https://github.com/BerriAI/litellm/issues/58055) [Feature]: Support vpcConfig for Bedrock batch jobs (subnets / security groups) `enhancement` `llm translation`
- [#57932](https://github.com/BerriAI/litellm/issues/57932) [Feature]: guard test that a deployment's extra_body service_tier reaches Anthropic unchanged `llm translation`
- [#57999](https://github.com/BerriAI/litellm/issues/57999) [Bug]: Honor the primary deployment’s storage opt-out when mirroring `bug`
- [#57998](https://github.com/BerriAI/litellm/issues/57998) [Bug]: Function schema fields can suppress silent model mirroring `bug`

#### 🔒 Closed Issues
- [#32042](https://github.com/BerriAI/litellm/issues/32042) [Bug]: Stop forcing clean clients to fix your gateway's architectural flaws! Fix the rigid parameter blocking. 别再逼着无辜的客户端去给网关的架构缺陷擦屁股了！立刻修复死板的参数拦截逻辑。
- [#57689](https://github.com/BerriAI/litellm/issues/57689) [Bug]: sync completion(num_retries=N) replaces the real API error with "tenacity import failed" because tenacity is not a dependency of any install extra
- [#27670](https://github.com/BerriAI/litellm/issues/27670) [Bug]: TypeError: 'async for' requires an object with aiter method, got NoneType when streaming models with reasoning field in delta
- [#42720](https://github.com/BerriAI/litellm/issues/42720) [Feature]: auto_router should reuse complexity_router's human-ask extraction (last user turn is harness noise in agent traffic)
- [#39627](https://github.com/BerriAI/litellm/issues/39627) [Bug]: Deployment-level reasoning_effort on bedrock converse sends a thinking budget above max_tokens, 400ing every small-max_tokens request
- [#39719](https://github.com/BerriAI/litellm/issues/39719) [Bug]: service_tier silently dropped for Azure gpt-4.1/4o family with drop_params=true (missing from AzureOpenAIConfig.get_supported_openai_params)
- [#39724](https://github.com/BerriAI/litellm/issues/39724) LiteLLM `ollama/` provider silently replaces the model's chat template with an Alpaca-style prompt
- [#57573](https://github.com/BerriAI/litellm/issues/57573) [Bug]: Proxy Admin UI - Admin Settings does not allow Organizations page to be enabled in Configure Page Visibility
- [#30508](https://github.com/BerriAI/litellm/issues/30508) [Feature]: Support Claude Code via official CLI / Agent SDK
- [#33740](https://github.com/BerriAI/litellm/issues/33740) Video status/content endpoints can resolve to the wrong deployment when hidden_params.model_id is missing on router model groups
- [#37299](https://github.com/BerriAI/litellm/issues/37299) [Bug]: Responses bridge returns one choice per output message item — internal reasoning/plan text becomes choices[0] on n=1 chat requests (gpt-5.4+)
- [#39552](https://github.com/BerriAI/litellm/issues/39552) [Feature]: Request for Amazon Nova Reel and Nova Canvas Model Support with Editing and Segmentation Capabilities
- [#56704](https://github.com/BerriAI/litellm/issues/56704) [Bug]: Mistral chat rejects logprobs, top_logprobs and prediction, though Mistral documents them
- [#56119](https://github.com/BerriAI/litellm/issues/56119) [Bug]: streaming_end_of_stream_only guardrails rescan the whole stream on every chunk - blocks event loop
- [#57493](https://github.com/BerriAI/litellm/issues/57493) [Bug]: "Providing LiteLLM config.yaml file as a s3" not working
- [#57728](https://github.com/BerriAI/litellm/issues/57728) [Bug]: thinking_always_on is ignored on /v1/messages passthrough when the deployment model has a provider prefix
- [#57162](https://github.com/BerriAI/litellm/issues/57162) [Bug]: Black Forest Labs image generation drops the documented image_prompt field
- [#57753](https://github.com/BerriAI/litellm/issues/57753) [Bug]: Responses guardrail write-back drops Codex `additional_tools` input item, so the model loses its tools after the first action
- [#57725](https://github.com/BerriAI/litellm/issues/57725) [Bug]: Hyperbolic drops stream_options (no usage on streams) and rejects max_completion_tokens
- [#56132](https://github.com/BerriAI/litellm/issues/56132) [Bug]: Prompt injection detection silently allows requests through if an error happens
- [#57474](https://github.com/BerriAI/litellm/issues/57474) [Bug]: `partial_images` is silently dropped on `/v1/images/generations` and `/v1/images/edits`, so streamed image requests never return partial images
- [#39505](https://github.com/BerriAI/litellm/issues/39505) [Bug]: as of the newest stable (v1.99.1), the OpenAI-compatible response path still drops cache_read_input_tokens
- [#39528](https://github.com/BerriAI/litellm/issues/39528) [Bug]: [Bug]: Claude Code (subscription/Pro-Max auth) requests never reach LiteLLM proxy despite ANTHROPIC_BASE_URL being set
- [#39575](https://github.com/BerriAI/litellm/issues/39575) Proposal: Add YingSuan AI as a supported LLM provider
- [#39599](https://github.com/BerriAI/litellm/issues/39599) [Bug] Admin UI assets requested under literal "/litellm-asset-prefix" path, causing 404s and broken UI (no SERVER_ROOT_PATH set)
- [#39655](https://github.com/BerriAI/litellm/issues/39655) Router accepts malformed context_window_fallbacks, then crashes with AttributeError at fallback time
- [#39677](https://github.com/BerriAI/litellm/issues/39677) [Feature]: Native Amazon Bedrock Web Search support for AWS GovCloud
- [#39709](https://github.com/BerriAI/litellm/issues/39709) [Feature]: honour mcp_tool_search_enabled for Responses API type: "mcp" tools pointing at litellm_proxy/
- [#39710](https://github.com/BerriAI/litellm/issues/39710) HTTP 500 on key generate/update from invalid duration (key expiry never validated)
- [#39716](https://github.com/BerriAI/litellm/issues/39716) [Feature]: Upgrade tiktoken to 0.14.0
- [#39751](https://github.com/BerriAI/litellm/issues/39751) MCP 1.98: tool schema validation oscillates + mapping not populated for dynamically-registered http servers (Context7 repro)
- [#39767](https://github.com/BerriAI/litellm/issues/39767) [Bug]: Proxy exited 139 after hiredis Redis read timeouts
- [#39778](https://github.com/BerriAI/litellm/issues/39778) Dead conditional branches in duration_parser reset handlers
- [#57770](https://github.com/BerriAI/litellm/issues/57770) [Bug]: The provider's message is lost when an OpenAI-compatible endpoint returns an error object in a 200 response
- [#56170](https://github.com/BerriAI/litellm/issues/56170) [Bug]: Unit tests that write sys.executable fail when the checkout path contains a space
- [#57767](https://github.com/BerriAI/litellm/issues/57767) sdist declares console scripts for a `litellm_cli` package only the wheel contains
- [#57780](https://github.com/BerriAI/litellm/issues/57780) [Bug]: router_rust drops model_group_affinity_config when ComplexityRouter uses deployment_affinity
- [#57363](https://github.com/BerriAI/litellm/issues/57363) [Bug]: Reloading the model cost map repeatedly rebuilds the name index and blocks the event loop
- [#57932](https://github.com/BerriAI/litellm/issues/57932) [Feature]: guard test that a deployment's extra_body service_tier reaches Anthropic unchanged
- [#57579](https://github.com/BerriAI/litellm/issues/57579) [Bug]: managed batch cancelled or failed mid-run is never billed, the cost poller's primary query excludes it

### Unsloth (`unslothai/unsloth`)

**Stars:** 83,248 · **Open issues:** 758 · **Last push:** <1h ago

On December 11, 2026, Unsloth released version 0.1.932-beta, featuring significant enhancements for Qwen4, which now operates faster on NVIDIA, AMD, and Mac systems, along with improved speculative decoding and expedited long prompt handling for MoE models. Key additions include the capability for **Characters**, **Remote Unsloth** connections, and optimized image and video generation on AMD hardware. Noteworthy merged pull requests include improvements to studio functionalities, such as adjusting the Auto context management and enhancing the handling of downloads to prevent disk overfilling. Additionally, a new feature request was raised to allow for exact sampling parameter values, alongside several bug reports addressing issues with model loading and memory management.

#### 🚀 New Releases
- [v0.1.932-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) More Qwen4 Optims

#### ✅ Merged PRs
- [#22816](https://github.com/unslothai/unsloth/pull/22816) Keep host promotion pending until evaluate's demotion succeeds
- [#22813](https://github.com/unslothai/unsloth/pull/22813) Muon: back up a retried stack before Newton-Schulz and per matrix for slices with gaps
- [#22806](https://github.com/unslothai/unsloth/pull/22806) Studio tests: follow #22785 (editor preview as a browser tab): shortcut area and research panel contract
- [#22800](https://github.com/unslothai/unsloth/pull/22800) Studio: trim the Auto context a little to keep the drafter instead of dropping it
- [#22705](https://github.com/unslothai/unsloth/pull/22705) Studio: stop downloads overfilling the disk and say when it is full
- [#22812](https://github.com/unslothai/unsloth/pull/22812) feat(studio): move Regenerate title from the chat menu into the Rename dialog
- [#22802](https://github.com/unslothai/unsloth/pull/22802) Paged 8-bit alias: explicit device on every torch, pointer device checked first on torch < 2.9, no FSDP2 shard cache graph break
- [#22803](https://github.com/unslothai/unsloth/pull/22803) MoE autotune: restore the CUDA stack limit a spilling tile grew
- [#22678](https://github.com/unslothai/unsloth/pull/22678) Keep Strata models across repairs, check local files before switching, and count tool history
- [#22751](https://github.com/unslothai/unsloth/pull/22751) chore(studio): raise the mlx-vlm ceiling to 0.8.4
- [#22661](https://github.com/unslothai/unsloth/pull/22661) Honor manual GGUF tensor splits without PyTorch
- [#22776](https://github.com/unslothai/unsloth/pull/22776) offload_layers auto: promote host RAM layers at the first training step, skip teachers and generation, demote before evaluate / predict
- [#22442](https://github.com/unslothai/unsloth/pull/22442) Hide Run for Qwen4 Strata lookup tables
- [#22792](https://github.com/unslothai/unsloth/pull/22792) Studio backend tests: follow #22765 (Qwen4 Auto DFlash estimate) and #22778 (usable_cuda_bytes cap check)
- [#22797](https://github.com/unslothai/unsloth/pull/22797) INT8 LoRA on NF4 tests: a decode failure fails the bitsandbytes parity test instead of skipping it
- [#22588](https://github.com/unslothai/unsloth/pull/22588) Studio: allow hundredth steps for Top P and sampling penalties
- [#22796](https://github.com/unslothai/unsloth/pull/22796) TP / FSDP2 torchao low-bit AdamW: key the AOT cache on the packed state's inner layout
- [#22643](https://github.com/unslothai/unsloth/pull/22643) Studio: list an image or video made in chat once in the Library
- [#22677](https://github.com/unslothai/unsloth/pull/22677) Studio: pin managed Strata's UTF-8 stdio on Windows with a launch-path test
- [#22542](https://github.com/unslothai/unsloth/pull/22542) Preserve MathML text alternatives in EPUB training datasets
- [#22642](https://github.com/unslothai/unsloth/pull/22642) Studio: never offer a cut subtitle file as finished in Translate
- [#22645](https://github.com/unslothai/unsloth/pull/22645) Studio: let the model read a YouTube video's transcript from its link
- [#22789](https://github.com/unslothai/unsloth/pull/22789) EP / TP MoE: skip masked expert ids, keep dense replay on its cheap branch, pair batched replay routing
- [#22646](https://github.com/unslothai/unsloth/pull/22646) Studio: find the model when a Hugging Face link is pasted in search
- [#22644](https://github.com/unslothai/unsloth/pull/22644) Studio: keep closing words like gracias out of chat titles
- [#22718](https://github.com/unslothai/unsloth/pull/22718) Studio: skip ROCm's fallback copy of memory-mapped MoE experts when RAM cannot hold it
- [#22635](https://github.com/unslothai/unsloth/pull/22635) Studio: show the last used connected model first in the model picker
- [#22664](https://github.com/unslothai/unsloth/pull/22664) Studio: let browser use see the numbers shown on a website
- [#22791](https://github.com/unslothai/unsloth/pull/22791) Studio: price Auto at the pooled embedding context ceiling in the model picker estimate
- [#22706](https://github.com/unslothai/unsloth/pull/22706) Studio: say to request access when a gated download fails
- [#22790](https://github.com/unslothai/unsloth/pull/22790) Studio: on ROCm, copy resident offload groups through a host clone so later loads do not run out of memory
- [#22665](https://github.com/unslothai/unsloth/pull/22665) Studio: save translated subtitles and images with the save dialog
- [#22698](https://github.com/unslothai/unsloth/pull/22698) Unsloth Studio: serve Qwen4 on MLX through unsloth-zoo's optimizations
- [#22684](https://github.com/unslothai/unsloth/pull/22684) Studio: tell a run's exports apart in the chat model picker
- [#22782](https://github.com/unslothai/unsloth/pull/22782) GGUF merged export: read each disk-backed offloaded layer once
- [#22700](https://github.com/unslothai/unsloth/pull/22700) Fix editor preview disconnect handling and idle WebSocket timeouts
- [#22783](https://github.com/unslothai/unsloth/pull/22783) Studio: refuse image loads that cannot fit host RAM on discrete ROCm GPUs instead of being OOM-killed
- [#22787](https://github.com/unslothai/unsloth/pull/22787) Paged 8-bit optimizer alias: no copy on torch < 2.9, no compile guard, no state leak, stable FSDP2 shard alias
- [#22781](https://github.com/unslothai/unsloth/pull/22781) FP8 rowwise: round fp32 to e4m3 once on sm_89 (direct kernel and compiled quantizer)
- [#22785](https://github.com/unslothai/unsloth/pull/22785) Studio: editor preview opens as a browser tab
- [#22616](https://github.com/unslothai/unsloth/pull/22616) Studio: keep the chat turn rail still while a reply streams
- [#22780](https://github.com/unslothai/unsloth/pull/22780) Muon 8-bit: restore a failed out of memory retry and bound the readback copy
- [#22772](https://github.com/unslothai/unsloth/pull/22772) Ulysses flash offsets test: expect the duplicate-input error only from torch 2.13 (floor pins run torch < 2.11)
- [#22437](https://github.com/unslothai/unsloth/pull/22437) Studio: keep exFAT AppleDouble refs files from hiding cached models
- [#22778](https://github.com/unslothai/unsloth/pull/22778) offload_layers auto: keep the load's max_memory in the re-plans after the load
- [#22770](https://github.com/unslothai/unsloth/pull/22770) FSDP2 and tensor parallel: step bitsandbytes Lion and AdEMAMix 8-bit on the local shards
- [#22773](https://github.com/unslothai/unsloth/pull/22773) Studio: fused RMS norm + SiLU Triton kernel for Qwen-Image VAE decode on AMD Strix Halo (gfx1151)
- [#22765](https://github.com/unslothai/unsloth/pull/22765) Studio: Qwen4 Auto uses MTP 3 when spilled, DFlash2 only for a mild spill on CUDA
- [#22653](https://github.com/unslothai/unsloth/pull/22653) Studio: run Strata on the GPUs picked in its run settings
- [#22777](https://github.com/unslothai/unsloth/pull/22777) INT8 LoRA on NF4: decode the NF4 base in row tiles during conversion, bounded scratch, same codes
- [#22634](https://github.com/unslothai/unsloth/pull/22634) Studio: warn when Extra Arguments drops an unquoted backslash
- [#22762](https://github.com/unslothai/unsloth/pull/22762) EP / TP MoE: declare routing weight layout so top_k == num_experts pairs weights with the right experts
- [#22775](https://github.com/unslothai/unsloth/pull/22775) GRPO normalize_then_sum: constant rewards no longer leak into advantages or the zero-variance filter
- [#22771](https://github.com/unslothai/unsloth/pull/22771) Tensor parallel: prepare torchao low-bit AdamW like FSDP2 so 4-bit bf16 steps and 8-bit is allowed
- [#22774](https://github.com/unslothai/unsloth/pull/22774) Own 8-bit paged optimizers: step FSDP2 local shards of paged state on Unsloth's kernel
- [#22749](https://github.com/unslothai/unsloth/pull/22749) DSV4.1 native oracle test: stop the multi-LoRA export test leaking every Zoo patch into its worker
- [#22769](https://github.com/unslothai/unsloth/pull/22769) Studio: MiniMax-H3-Image pageable DiT stream renders the same bytes as the pinned stream
- [#22766](https://github.com/unslothai/unsloth/pull/22766) Tests: read trainer.py and rl.py as UTF-8 in the NVTX and non-finite debug tests
- [#22768](https://github.com/unslothai/unsloth/pull/22768) Studio: launch Inkling 2 with flash attention off on Metal
- [#22759](https://github.com/unslothai/unsloth/pull/22759) Muon 8-bit: bounded OOM retry readback that never half-applies a step, narrow driver skip, no planning allocation
- [#22747](https://github.com/unslothai/unsloth/pull/22747) int8 LoRA base from 4-bit: an export onto the live 4-bit base brings one master to the GPU at a time
- [#22746](https://github.com/unslothai/unsloth/pull/22746) Comment the constexprs merged today and fix a spoofable skip guard (DeepSeek-V4.1 indexer, torchao 4-bit AdamW)
- [#22758](https://github.com/unslothai/unsloth/pull/22758) Trainer guard tests: load the module-level imports trainer.py functions read (NameError since #22743)
- [#22764](https://github.com/unslothai/unsloth/pull/22764) FSDP2 sharded optimizer resume: agree on preparation before dcp.load so one rank's failure cannot hang its peers
- [#22760](https://github.com/unslothai/unsloth/pull/22760) Flex attention: build the causal BlockMask directly from tile positions
- [#22755](https://github.com/unslothai/unsloth/pull/22755) Backend CI: split a rest-4 shard out of rest and rest-2, which ran within minutes of the 2100 s cap
- [#22761](https://github.com/unslothai/unsloth/pull/22761) FSDP2 QLoRA: pad float quant storage on bitsandbytes builds that allocate it short
- [#22753](https://github.com/unslothai/unsloth/pull/22753) Ulysses packed Flash: distinct Q and K offset tensors so compiled attention does not break
- [#22756](https://github.com/unslothai/unsloth/pull/22756) FP8 grouped eval: retry transient Hub kernel failures, match the 5.9 / 5.10 loader, lock the probe, keep OOM
- [#22757](https://github.com/unslothai/unsloth/pull/22757) Int8 LoRA on NF4: host-mapped reload, guarded undo and reattach, FP4 and adapter-only loads
- [#22748](https://github.com/unslothai/unsloth/pull/22748) Studio: INT8 attention Auto on R9700 (gfx1201 Linux) for FLUX.3 Klein, Z-Image-Turbo and Krea-2-Turbo
- [#22754](https://github.com/unslothai/unsloth/pull/22754) GGUF: q2_k_l uses the unsloth_zoo Q2_K_L recipe, one source of truth
- [#22742](https://github.com/unslothai/unsloth/pull/22742) Opt-in UNSLOTH_DEBUG_NONFINITE: name the first module that went NaN/Inf
- [#22752](https://github.com/unslothai/unsloth/pull/22752) Studio: torchao 4-bit fallback for API callers and per-run NVTX ranges
- [#22739](https://github.com/unslothai/unsloth/pull/22739) Muon: gate each packed Gram stack, retry OOM after the stack on the usual cap, narrow driverless test skip
- [#22745](https://github.com/unslothai/unsloth/pull/22745) Attention dispatch: latch the xformers probe verdict again after an out-of-memory error
- [#22743](https://github.com/unslothai/unsloth/pull/22743) Opt-in UNSLOTH_NVTX=1 phase ranges for forward, backward, optimizer step and GRPO generate / score
- [#22737](https://github.com/unslothai/unsloth/pull/22737) torchao 4-bit AdamW: one Triton launch on torchao's own state
- [#22736](https://github.com/unslothai/unsloth/pull/22736) NF4 hybrid experts test: accept Unsloth's Bnb4BitHfQuantizer subclass in the census
- [#22744](https://github.com/unslothai/unsloth/pull/22744) Paged optimizer: create fresh state once per weight in the multi-tensor step
- [#22741](https://github.com/unslothai/unsloth/pull/22741) DeepSeek-V4.1 indexer top-k: strided scores run the tie kernel in place, fp32 tie compare, per-dtype kernel latch, jit / pre-dispatch tracing, score autograd
- [#22740](https://github.com/unslothai/unsloth/pull/22740) Studio: load MiniMax-H3-Image on a 32 GB PC by streaming the per-prompt int8 text encoder from its file mapping
- [#22735](https://github.com/unslothai/unsloth/pull/22735) Layer-major GA and DSV4.1 indexer tests: skip on the recorded real CUDA, not the spoofable probe
- [#22734](https://github.com/unslothai/unsloth/pull/22734) Studio: say why a training worker died (host OOM kill, GPU Xid) and report GPU row-remap health
- [#22738](https://github.com/unslothai/unsloth/pull/22738) Studio online tokenization: preflight pulls one batch, not the full prefetch depth that train() discards
- [#22733](https://github.com/unslothai/unsloth/pull/22733) Studio: MiniMax-H3 video keeps the fused ConvRot rotation on RTX 30-series after a lost int8 GEMM check
- [#22709](https://github.com/unslothai/unsloth/pull/22709) Disk-tier offload: promote layers into spare VRAM for generate, demote before training, one-time OOM fallback
- [#22732](https://github.com/unslothai/unsloth/pull/22732) checkpoint_skip_layers auto: hold UNSLOTH_GC_KEEP_MAX_GB for looped models
- [#22729](https://github.com/unslothai/unsloth/pull/22729) FP8 grouped eval: load the Hub kernel once outside the graph, dequant when it cannot load
- [#22714](https://github.com/unslothai/unsloth/pull/22714) FSDP2 auto CPU offload: price the optimizer the Trainer actually builds (4-bit AdamW, Muon)
- [#22728](https://github.com/unslothai/unsloth/pull/22728) int8 LoRA base from 4-bit: a loaded weight re-quantizes, a failed switch goes back to 4 bit, eval generate keeps the int8 base, NF4 only
- [#22730](https://github.com/unslothai/unsloth/pull/22730) DeepSeek-V4.1 convert: a missing local checkpoint path raises FileNotFoundError, not a Hub lookup
- [#22731](https://github.com/unslothai/unsloth/pull/22731) DoRA kernels: do_not_specialize M; xformers probe: an out-of-memory error is not cached as xformers off
- [#22722](https://github.com/unslothai/unsloth/pull/22722) GGUF: never decode a packed lm_head while placing the input embedding (load OOM on 24 GB)
- [#22711](https://github.com/unslothai/unsloth/pull/22711) Own 8-bit paged route: create fresh state on the weights' GPU, the one the fit gate credits
- [#22727](https://github.com/unslothai/unsloth/pull/22727) DeepSeek-V4.1 indexer top-k: opaque under any trace, exact fallback after a failed launch, no strided copy, kernels at module scope
- [#22724](https://github.com/unslothai/unsloth/pull/22724) Fix legacy merged_16bit save writing the 4-bit state dict for quantized models
- [#22726](https://github.com/unslothai/unsloth/pull/22726) GRPO partial rollout carry: bind it to the dataset, sampler and tokenizer it was saved with
- [#22723](https://github.com/unslothai/unsloth/pull/22723) offload_layers auto: give spare GPU memory to host RAM layers too, not only disk layers
- [#22629](https://github.com/unslothai/unsloth/pull/22629) Studio: show tok/s and the context window for Strata and other managed engines
- [#22720](https://github.com/unslothai/unsloth/pull/22720) Merged saves after the int8 QLoRA switch read the NF4 master, not the int8 proxy
- [#22717](https://github.com/unslothai/unsloth/pull/22717) TP gloo test: load the kv-spread adapters with torch_device=cpu
- [#22721](https://github.com/unslothai/unsloth/pull/22721) GRPO partial rollouts: carry unfinished groups across a checkpoint resume
- [#22715](https://github.com/unslothai/unsloth/pull/22715) get_lora_parameters tests: load the helpers the function calls instead of a hand-kept list
- [#22276](https://github.com/unslothai/unsloth/pull/22276) Studio: show a download bar while Strata downloads the model
- [#22719](https://github.com/unslothai/unsloth/pull/22719) Muon Gram-space Newton-Schulz: compile-safe stack sizing, work-gated cap with OOM split fallback
- [#22708](https://github.com/unslothai/unsloth/pull/22708) Studio: FP8 block + MoE base precision opts 16-bit MoE experts into block FP8
- [#22713](https://github.com/unslothai/unsloth/pull/22713) DeepSeek V4.1 indexer top-k: resolve k-th ties on the GPU without a host sync
- [#22701](https://github.com/unslothai/unsloth/pull/22701) NF4 on Qwen4 hybrid MoE: quantize only the routed experts by default
- [#22710](https://github.com/unslothai/unsloth/pull/22710) Layer-major GA: time the first compile-free standard step so the timing check can skip its control steps
- [#22679](https://github.com/unslothai/unsloth/pull/22679) Backend CI: run rest-2's multi-process gloo files first so they overlap the light ones
- [#22704](https://github.com/unslothai/unsloth/pull/22704) CPU gloo DDP test: take MASTER_PORT from the shared rendezvous helper
- [#22707](https://github.com/unslothai/unsloth/pull/22707) NVFP4 amax cache: count the optimizer steps already running when the step hooks are first installed
- [#22633](https://github.com/unslothai/unsloth/pull/22633) Studio: point the "No model loaded" hint at POST /models/load, a route that exists
- [#22703](https://github.com/unslothai/unsloth/pull/22703) Own 8-bit paged route: count only possibly evicted state in the fit gate, fence every weight device, no grad reads for unpaged optimizers
- [#22702](https://github.com/unslothai/unsloth/pull/22702) DSV4.1 expert LoRA test: pin the native experts forward so a zoo-patched class earlier in the worker cannot replace it
- [#22695](https://github.com/unslothai/unsloth/pull/22695) Native EP: free the received rows before the expert call; native TP: support num_key_value_heads that tp does not divide
- [#22699](https://github.com/unslothai/unsloth/pull/22699) FSDP2 GGUF load: chunk the unscaled weights of a file with per-tensor scales
- [#22692](https://github.com/unslothai/unsloth/pull/22692) load_in_fp8 on 16-bit MoE: say the experts stay 16 bit, opt-in block FP8 experts, keep load_in_fp8 on the vision path
- [#22694](https://github.com/unslothai/unsloth/pull/22694) Resume data guard test: read files as UTF-8
- [#22680](https://github.com/unslothai/unsloth/pull/22680) bitsandbytes stand-in clipping: seed history on native FSDP2 resume and re-save, resume DCP history on another world size
- [#22696](https://github.com/unslothai/unsloth/pull/22696) Native EP: reuse the split counts in a checkpoint replay
- [#22691](https://github.com/unslothai/unsloth/pull/22691) load_in_fp8: record the 16-bit source of the FP8 copy so merged saves use the original weights
- [#22682](https://github.com/unslothai/unsloth/pull/22682) QLoRA: move a 4-bit base to the int8 LoRA kernels on measured consumer cards (1.29x L4, 1.65x RTX 5090)
- [#22681](https://github.com/unslothai/unsloth/pull/22681) Tests: CPU gloo DDP matches gradient accumulation, resumes from a rank-0 checkpoint
- [#22676](https://github.com/unslothai/unsloth/pull/22676) generate after model.eval(): restore only what training needs and keep decode graphs across an eval loop
- [#22683](https://github.com/unslothai/unsloth/pull/22683) Studio: show the resume batch-layout warning in the run panel
- [#22667](https://github.com/unslothai/unsloth/pull/22667) Muon: Gram-space Newton-Schulz on by default, near-zero matrices kept, later-block OOM finishes on the direct path
- [#22675](https://github.com/unslothai/unsloth/pull/22675) Studio: Metal VAE direct conv by default for Qwen-Image-2.1 and Turbo on Apple Silicon
- [#22672](https://github.com/unslothai/unsloth/pull/22672) Backend CI: move test_dp* and test_sh* from rest-2 to rest-3, which has room under the 2100 s cap
- [#22666](https://github.com/unslothai/unsloth/pull/22666) Warn when a resume changes samples per optimizer step
- [#22673](https://github.com/unslothai/unsloth/pull/22673) Own 8-bit paged route: fence the launch device, conservative fit gate, no plan builds on fallback, compile order
- [#22671](https://github.com/unslothai/unsloth/pull/22671) Studio video: forced Wan clips on a compiled load render one at a time instead of as an eager batch
- [#22669](https://github.com/unslothai/unsloth/pull/22669) Studio: give a DFlash / DSpark drafter its runtime draft ubatch at launch
- [#22658](https://github.com/unslothai/unsloth/pull/22658) offload_layers auto: re-plan for expert adapters the load-time plan left out
- [#22663](https://github.com/unslothai/unsloth/pull/22663) CPU backend: TRL availability and stale torchao import fixes, Inkling 2 LoRA targets
- [#22655](https://github.com/unslothai/unsloth/pull/22655) GGUF streamed export: move a stale adapter aside, pin source identity, stronger fingerprint, explicit BOS/EOS, refuse duplicates and overflow
- [#22660](https://github.com/unslothai/unsloth/pull/22660) Studio batched LoRA: on a first-step OOM under Auto offload, reload with room for every adapter and the real optimizer
- [#22657](https://github.com/unslothai/unsloth/pull/22657) GGUF stream merge test: compare row chunks on LoRA weights whose float32 product is exact
- [#22651](https://github.com/unslothai/unsloth/pull/22651) Studio: mount a new chat's composer once, not in the dock and then the welcome screen
- [#22656](https://github.com/unslothai/unsloth/pull/22656) Comment the SCALE_PTR constexpr on both Adam kernels
- [#22652](https://github.com/unslothai/unsloth/pull/22652) Own 8-bit kernels for paged_adamw_8bit / paged_adamw_32bit
- [#22659](https://github.com/unslothai/unsloth/pull/22659) Studio: size video compile workers to leave the text encoder pin its room
- [#22654](https://github.com/unslothai/unsloth/pull/22654) Studio training: warn when FP8 base precision is not applied to a pre-quantized checkpoint
- [#22650](https://github.com/unslothai/unsloth/pull/22650) generate after model.eval(): bring back gradient checkpointing and use_cache
- [#22640](https://github.com/unslothai/unsloth/pull/22640) bitsandbytes stand-in clipping: seed history on FSDP2 resume, validate overrides before any update
- [#22648](https://github.com/unslothai/unsloth/pull/22648) Studio: keep the Qwen-Image text encoder text layers resident ahead of its unused vision tower on 16 GB group offload
- [#22639](https://github.com/unslothai/unsloth/pull/22639) CPU backend: NF4 keeps the architecture skip list, offload_layers is accepted
- [#22637](https://github.com/unslothai/unsloth/pull/22637) Studio: FLUX.3, FLUX.2 and Qwen-Image-2.1 keep the fused ConvRot rotation on RTX 30-series after a lost int8 GEMM check
- [#22619](https://github.com/unslothai/unsloth/pull/22619) Studio: draft Qwen4 MTP at depth 3 on Metal
- [#22620](https://github.com/unslothai/unsloth/pull/22620) Studio: keep the H3-Image fused ConvRot rotation on RTX 30-series when the Triton int8 GEMM loses its latency check
- [#22630](https://github.com/unslothai/unsloth/pull/22630) Studio: memory_mode=fast that cannot fit resident takes the Auto placement instead of the slowest streaming tier
- [#22627](https://github.com/unslothai/unsloth/pull/22627) Generate during training: hand a FastModel back in its training state
- [#22631](https://github.com/unslothai/unsloth/pull/22631) Prepare for torch 2.16: TorchScript removal in tests and SAC under saved-tensor hooks
- [#22626](https://github.com/unslothai/unsloth/pull/22626) Studio masking test: pin the pre-2026.12.5 masker so the Gemma 4 no-empty-row guard is what it tests
- [#22628](https://github.com/unslothai/unsloth/pull/22628) Studio: keep Qwen4's f16 KV cache on CUDA builds when f16 already plans 131K
- [#22615](https://github.com/unslothai/unsloth/pull/22615) bitsandbytes stand-in clipping: percentile 0 is on, seed history on resume, bnb decay order, device-side scales
- [#22611](https://github.com/unslothai/unsloth/pull/22611) Layer-major DDP: keep the process group in agree() when windows run over micro-batch groups
- [#22624](https://github.com/unslothai/unsloth/pull/22624) Studio: draft a resident Qwen4 DFlash at depth 5 on Metal
- [#22623](https://github.com/unslothai/unsloth/pull/22623) Studio video: latch the Wan VAE decode plan per shape from a card budget so a seeded rerun decodes the same frames
- [#22618](https://github.com/unslothai/unsloth/pull/22618) Studio: draft a spilled Qwen4 MTP at depth 2
- [#22617](https://github.com/unslothai/unsloth/pull/22617) Fused LoRA input-shape test: skip on the recorded real CUDA, not the spoofable probe
- [#22614](https://github.com/unslothai/unsloth/pull/22614) Streamed GGUF merge: autocast-safe float32 merge, refuse edited or rewritten sources, split and offloaded sources
- [#22591](https://github.com/unslothai/unsloth/pull/22591) offload_layers auto: re-plan the load-time plan for the trainer's real optimizer
- [#22613](https://github.com/unslothai/unsloth/pull/22613) Studio: draft Qwen4 MTP at depth 3 on AMD APUs (ROCm and Vulkan)
- [#22606](https://github.com/unslothai/unsloth/pull/22606) offload_layers auto: place the resident layers over every GPU of one process (Kaggle T4 x2)
- [#22608](https://github.com/unslothai/unsloth/pull/22608) Tests: the tensor split drafter check takes the DFlash sidecar the ways Studio still adds it
- [#22576](https://github.com/unslothai/unsloth/pull/22576) Studio ROCm: keep sharing mapped weights after the server turns non-dumpable
- [#22589](https://github.com/unslothai/unsloth/pull/22589) Studio: size bitsandbytes 4-bit and FP8 checkpoints as they load, not as 16-bit
- [#22569](https://github.com/unslothai/unsloth/pull/22569) Studio int8 on ROCm RDNA: run the int8 GEMM on the transposed weight view instead of copying the weight every call
- [#22610](https://github.com/unslothai/unsloth/pull/22610) load_in_fp8: warn once when the checkpoint is already quantized to a non-FP8 format
- [#22609](https://github.com/unslothai/unsloth/pull/22609) Tests: end the trl cap deferral now that unsloth_zoo 2026.12.5 admits trl 1.20.0
- [#21909](https://github.com/unslothai/unsloth/pull/21909) Fused LoRA: keep a shared QKV input intact; accept 2D and strided inputs
- [#22587](https://github.com/unslothai/unsloth/pull/22587) MoE LoRA: train routed experts when target_modules is a regex that names the MLP projections
- [#22593](https://github.com/unslothai/unsloth/pull/22593) Optimizers: max_unorm and percentile_clipping without bitsandbytes, fp16 clipped-gradient parity
- [#22592](https://github.com/unslothai/unsloth/pull/22592) Tests: the loader resolution checks give the FP8 remap warning to the from_pretrained block they run
- [#22590](https://github.com/unslothai/unsloth/pull/22590) Muon 8-bit: keep momentum when a resume changes the weight placement
- [#22594](https://github.com/unslothai/unsloth/pull/22594) Bump installer pins to unsloth 2026.12.6 and unsloth-zoo 2026.12.5
- [#22583](https://github.com/unslothai/unsloth/pull/22583) offload_layers: window over groups of micro-batches when all their layer inputs do not fit the card
- [#22586](https://github.com/unslothai/unsloth/pull/22586) Studio: keep Auto on MTP depth 3 for Qwen4 instead of the DFlash2 sidecar
- [#22574](https://github.com/unslothai/unsloth/pull/22574) Studio: make tool-call parsing 1.5x to 5x faster with identical output
- [#22582](https://github.com/unslothai/unsloth/pull/22582) Studio on ROCm: pin OpenBLAS to its Prescott kernels on CPUs without AVX2 (fixes SIGILL on CPU matmuls)
- [#22581](https://github.com/unslothai/unsloth/pull/22581) Studio: alpha/beta tags in the run settings engine picker
- [#22571](https://github.com/unslothai/unsloth/pull/22571) Tests: size host RAM as a roomy machine's for the merged QAT-LoRA and GGUF disk-tier tests
- [#22577](https://github.com/unslothai/unsloth/pull/22577) Studio: keep image and video status and load-progress polls off the event loop
- [#22572](https://github.com/unslothai/unsloth/pull/22572) generate: turn off router logits for models that take output_router_logits through **kwargs (Qwen4-MoE)
- [#22557](https://github.com/unslothai/unsloth/pull/22557) Bump http from 1.5.0 to 1.6.0 in /studio/src-tauri
- [#22580](https://github.com/unslothai/unsloth/pull/22580) Studio: keep MiniMax-H3-Image loads inside a memory-limited container (gated checkpoint page release after pinning)
- [#22579](https://github.com/unslothai/unsloth/pull/22579) Warn when a named FP8 checkpoint is swapped for its 16-bit or 4-bit copy
- [#22573](https://github.com/unslothai/unsloth/pull/22573) Muon 8-bit: traced empty step for sharded groups with no grads, and resume onto full-momentum targets
- [#22570](https://github.com/unslothai/unsloth/pull/22570) tests: GGUF locals guard honours del before the arguments snapshot
- [#22559](https://github.com/unslothai/unsloth/pull/22559) Bump actions/setup-node in /
- [#22575](https://github.com/unslothai/unsloth/pull/22575) Studio: alpha/beta badges on inference engines in Settings
- [#22566](https://github.com/unslothai/unsloth/pull/22566) Tests: the FSDP2 8-bit offload Muon test takes its rendezvous port from the shared helper
- [#22556](https://github.com/unslothai/unsloth/pull/22556) Bump the npm-oxc-validator group in /studio/backend/core/data_recipe/oxc-validator with 3 updates
- [#22565](https://github.com/unslothai/unsloth/pull/22565) offload_layers auto: keep layer-major windows only when their steps are not slower

#### 🐛 New Issues
- [#22585](https://github.com/unslothai/unsloth/issues/22585) [Feature] Allow for exact sampling parameter values. `feature request` 💬1
- [#22670](https://github.com/unslothai/unsloth/issues/22670) [Bug] Personalization memory `feature request` `bug` 💬2
- [#22638](https://github.com/unslothai/unsloth/issues/22638) [Bug] Improper --lora-scaled Parameter Formatting - Breaking llama.cpp Compatibility `feature request` `bug` 💬2
- [#22625](https://github.com/unslothai/unsloth/issues/22625) [Feature] Make saved custom presets global `feature request` 💬1
- [#22805](https://github.com/unslothai/unsloth/issues/22805) [Bug] Windows Smart App Control blocks unsigned libtorchaudio.pyd 💬1
- [#22716](https://github.com/unslothai/unsloth/issues/22716) [Bug] Loading an EXL3-quantized model in Unsloth Studio with the **ExLlamaV3 (tabbyapi) engine** fails `feature request` `bug` 💬1
- [#22674](https://github.com/unslothai/unsloth/issues/22674) Question: How to use Knowledge Base feature? 💬1
- [#22578](https://github.com/unslothai/unsloth/issues/22578) [Feature] Pause ❚❚ Resume ➤ Refresh ↻ Downloads `feature request` 💬1
- [#22811](https://github.com/unslothai/unsloth/issues/22811) [Bug] Nemotron Transcribe Moe does not work `feature request` `bug`
- [#22817](https://github.com/unslothai/unsloth/issues/22817) [Bug] Conversation recall block moves to the newest user message, so every new message invalidates the prompt-prefix cache on Connections `feature request` `bug`
- [#22815](https://github.com/unslothai/unsloth/issues/22815) [Bug] VRAM estimates in some audio.cpp models are far too high, causing even small models to not load `feature request` `bug`
- [#22649](https://github.com/unslothai/unsloth/issues/22649) [Bug] Manual --tensor-split silently dropped on hosts where studio venv lacks torch, and no UI path to set it when the "GPUs" section is hidden
- [#22809](https://github.com/unslothai/unsloth/issues/22809) Support for Kandinsky ImageSR 2.0 in Unsloth Studio
- [#22621](https://github.com/unslothai/unsloth/issues/22621) [Feature] Support llama-server --video-fps `feature request`
- [#22584](https://github.com/unslothai/unsloth/issues/22584) [Feature] Add 2FA method for remote / LAN / Cloudflare `feature request`

#### 🔒 Closed Issues
- [#21920](https://github.com/unslothai/unsloth/issues/21920) [Bug] `search conversation` tool unavailable unless the UI "Tools" option is enabled
- [#22306](https://github.com/unslothai/unsloth/issues/22306) [Bug] Web search not working in Unsloth Desktop despite enabled tools - CLI workaround works
- [#22394](https://github.com/unslothai/unsloth/issues/22394) [Bug] Unsloth Studio / Desktop: config/tokenizer-only cache stubs show as Partial and offer a whole-repo Continue sized for the full weights
- [#22265](https://github.com/unslothai/unsloth/issues/22265) [Bug] Strata failing to load the new Qwen4-35B-A3B-GGUF:UD-Q4_K_XL GGUF
- [#21244](https://github.com/unslothai/unsloth/issues/21244) [Bug] XPU: bf16 tl.fma in RoPE kernel kills the training process silently (exit code 8) on Intel LTS drivers
- [#22396](https://github.com/unslothai/unsloth/issues/22396) [Bug] New chat auto-renaming doesn't work when RAG is used
- [#21869](https://github.com/unslothai/unsloth/issues/21869) [Bug] `fast_lora`: `apply_lora_qkv` overwrites shared `hidden_states` in parallel blocks (`FalconH1`), 2D `[N, D]` inputs fail in backward, and 3D slices fail `.view()`
- [#22264](https://github.com/unslothai/unsloth/issues/22264) Transformers 5.18 can't be installed with unsloth, even though pyproject.toml has upper bound <=5.18.0 on `main`
- [#22674](https://github.com/unslothai/unsloth/issues/22674) Question: How to use Knowledge Base feature?
- [#22301](https://github.com/unslothai/unsloth/issues/22301) [Bug] int4_packed.py: signed int32 offset overflow in _dequant_kernel and _dequant_repacked_kernel causes OOB write / silent corruption

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,246 · **Open issues:** 437 · **Last push:** 9h ago

On December 11, 2026, there were no new releases for AIBrix; however, several important pull requests were merged. Notably, PR #3827 corrected the HPA sample KV cache target value from 50 to 0.5, enhancing documentation clarity. PR #3810 introduced a feature to fit a traffic pattern to a measured trace, along with an engine profile, while PR #3593 improved the collection of PodAutoscaler metrics under sub-deadlines. No new issues were reported during this period, indicating a routine maintenance day balanced by these significant contributions.

#### ✅ Merged PRs
- [#3827](https://github.com/vllm-project/aibrix/pull/3827) [Bug][Docs] Fix HPA sample KV cache target value from 50 to 0.5
- [#3810](https://github.com/vllm-project/aibrix/pull/3810) [Feat] Fit a traffic pattern to a measured trace, and add a measured engine profile
- [#3593](https://github.com/vllm-project/aibrix/pull/3593) [Bug] Collect PodAutoscaler metrics concurrently under sub-deadlines (#3585)

#### 🔒 Closed Issues
- [#3794](https://github.com/vllm-project/aibrix/issues/3794) [Bug] HPA example uses 50 for a KV cache metric reported as a fraction

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,684 · **Open issues:** 730 · **Last push:** <1h ago

On December 11, 2026, Semantic Router had a routine maintenance day with no new releases. However, significant progress was made with the merging of key features such as the capability to serve each agent session's routing memory through the management API and the encryption of stored responses in Redis at the application layer. Bug fixes included excluding Dashboard Pods from Router HPA scaling and resolving issues related to response chains and worker pool handling. Notably, a new issue was opened regarding conflicting Go cache configurations in Production Benchmarks, which has attracted attention from the community.

#### ✅ Merged PRs
- [#8506](https://github.com/vllm-project/semantic-router/pull/8506) [CI/Build] Consolidate Go caching in Production Benchmarks
- [#8585](https://github.com/vllm-project/semantic-router/pull/8585) [Feature] Let protection keep a sessionless conversation: identity.synthesize keys it on its conversation, marked synthesized
- [#8394](https://github.com/vllm-project/semantic-router/pull/8394) [Feature] Authorize protected models in Dashboard Playground
- [#7607](https://github.com/vllm-project/semantic-router/pull/7607) [Bug] Exclude Dashboard Pods from Router HPA scaling
- [#8584](https://github.com/vllm-project/semantic-router/pull/8584) [Feature] Serve each agent session's routing memory: the routing-memory API on the management API, with a mock
- [#8565](https://github.com/vllm-project/semantic-router/pull/8565) [Feature] Encrypt stored Responses in Redis at the application layer
- [#8490](https://github.com/vllm-project/semantic-router/pull/8490) [Feature] Add an opt-in vllm engine for Qwen3 backbones
- [#8577](https://github.com/vllm-project/semantic-router/pull/8577) [Feature] Score an agent session's next move in observe mode: the session policy's utility, guardrails and Replay trace
- [#8550](https://github.com/vllm-project/semantic-router/pull/8550) [Bug] Hold a Responses chain by its root: name the conversation of a previous_response_id continuation from its lineage
- [#5220](https://github.com/vllm-project/semantic-router/pull/5220) [Bug] Answer a full worker pool as 429 on the native gateway too

#### 🐛 New Issues
- [#8505](https://github.com/vllm-project/semantic-router/issues/8505) [Bug] Production Benchmarks has conflicting Go cache configurations `accepted` `wg/evaluation-quality` 💬4
- [#8503](https://github.com/vllm-project/semantic-router/issues/8503) [Bug] x-ratelimit-reset can tell a client to retry before the window ends `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#8480](https://github.com/vllm-project/semantic-router/issues/8480) [Docs] Document the vllm engine and cover it in E2E `accepted` `in-progress` `wg/router-models-inference-runtime` `documentation` 💬2
- [#8533](https://github.com/vllm-project/semantic-router/issues/8533) [Feature] Route each agent instruction from a bounded session memory: continuity and feedback answers, outcome evidence and an expected-utility policy (shadow first) `enhancement` `accepted` `wg/mom-routing` 💬2
- [#8534](https://github.com/vllm-project/semantic-router/issues/8534) [Feature] Let protection hold a header-less conversation by its conversation-start fingerprint, marked synthesized `enhancement` `accepted` `wg/mom-routing` 💬2
- [#8469](https://github.com/vllm-project/semantic-router/issues/8469) [Feature] Add an opt-in vllm engine for Qwen3 backbones `enhancement` `accepted` `wg/router-models-inference-runtime` 💬2
- [#8554](https://github.com/vllm-project/semantic-router/issues/8554) [Feature] Add batch-invariant attention kernels on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8555](https://github.com/vllm-project/semantic-router/issues/8555) [Feature] Add a batch-invariant RMSNorm kernel on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8556](https://github.com/vllm-project/semantic-router/issues/8556) [Feature] Add batch-invariant gated delta rule and causal conv1d on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8553](https://github.com/vllm-project/semantic-router/issues/8553) [Feature] Add a batch-invariant linear kernel on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8552](https://github.com/vllm-project/semantic-router/issues/8552) [Feature] Add an opt-in batch_invariant engine argument `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8551](https://github.com/vllm-project/semantic-router/issues/8551) [Epic] Serve batch-invariant answers on request `accepted` `in-progress` `wg/router-models-inference-runtime` `epic` 💬2
- [#8527](https://github.com/vllm-project/semantic-router/issues/8527) [Feature] Record Vela 3 latency on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8526](https://github.com/vllm-project/semantic-router/issues/8526) [Feature] Record the vela3_pico family on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8525](https://github.com/vllm-project/semantic-router/issues/8525) [Feature] Record the vela3_d3 family on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8524](https://github.com/vllm-project/semantic-router/issues/8524) [Feature] Record vela3-fast-vision parity on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8523](https://github.com/vllm-project/semantic-router/issues/8523) [Feature] Record the vela3 family on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8522](https://github.com/vllm-project/semantic-router/issues/8522) [Epic] Record the Vela 3 families on CUDA `accepted` `in-progress` `wg/router-models-inference-runtime` `epic` 💬2
- [#8528](https://github.com/vllm-project/semantic-router/issues/8528) [Bug] Replica and vllm-router URLs lose escaped path segments `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8517](https://github.com/vllm-project/semantic-router/issues/8517) [Feature] Share session state across Router replicas: one Redis connection with Sentinel failover, and shared session memos `enhancement` `accepted` `wg/agentic-context` 💬2
- [#8472](https://github.com/vllm-project/semantic-router/issues/8472) [Feature] Record vllm engine latency against native `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8587](https://github.com/vllm-project/semantic-router/issues/8587) [Bug] The Redis Responses store fails requests during a Sentinel failover instead of waiting for the new primary `bug` `accepted` `wg/agentic-context` 💬1
- [#8560](https://github.com/vllm-project/semantic-router/issues/8560) [Feature] Encrypt stored Responses in Redis at the application layer `accepted` `wg/agentic-context` 💬1
- [#8548](https://github.com/vllm-project/semantic-router/issues/8548) [Bug] A Responses chain continued by previous_response_id gets no protection key, so every turn is decided again and nothing is held `bug` `accepted` `wg/mom-routing` 💬1
- [#8566](https://github.com/vllm-project/semantic-router/issues/8566) [Bug] The Responses store on global.stores.redis ignores response_api.redis timeouts, so a failed Sentinel stalls history reads for 5 s `accepted` `wg/agentic-context` 💬1
- [#8573](https://github.com/vllm-project/semantic-router/issues/8573) [Bug] Dashboard misses an external decision API's calls recorded under the deployment name `bug` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8571](https://github.com/vllm-project/semantic-router/issues/8571) [Bug] Dashboard reports Docker on Kubernetes and names Envoy in standalone mode `bug` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8543](https://github.com/vllm-project/semantic-router/issues/8543) [Feature] Dashboard: a routing-memory page for session routing decisions `enhancement` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8557](https://github.com/vllm-project/semantic-router/issues/8557) [Feature] Calibrate margin and hybrid escalate confidence in tools/calibration/tuning `needs-acceptance` `wg/mom-routing`
- [#8537](https://github.com/vllm-project/semantic-router/issues/8537) [Bug] Router restarts after 10 minutes of model download on Kubernetes, though the startup probe allows 60 `bug` `needs-acceptance` `wg/enterprise-environment`

#### 🔒 Closed Issues
- [#8505](https://github.com/vllm-project/semantic-router/issues/8505) [Bug] Production Benchmarks has conflicting Go cache configurations
- [#8534](https://github.com/vllm-project/semantic-router/issues/8534) [Feature] Let protection hold a header-less conversation by its conversation-start fingerprint, marked synthesized
- [#8469](https://github.com/vllm-project/semantic-router/issues/8469) [Feature] Add an opt-in vllm engine for Qwen3 backbones
- [#7553](https://github.com/vllm-project/semantic-router/issues/7553) [Bug] Keep jailbreak detection effective across long multi-step tool cycles
- [#8517](https://github.com/vllm-project/semantic-router/issues/8517) [Feature] Share session state across Router replicas: one Redis connection with Sentinel failover, and shared session memos
- [#7988](https://github.com/vllm-project/semantic-router/issues/7988) [Feature] Model runtime: reuse verified file digests across restarts instead of re-hashing every pinned file at each start
- [#7600](https://github.com/vllm-project/semantic-router/issues/7600) [Bug] Helm Router HPA includes Dashboard Pods in CPU autoscaling
- [#8560](https://github.com/vllm-project/semantic-router/issues/8560) [Feature] Encrypt stored Responses in Redis at the application layer
- [#8548](https://github.com/vllm-project/semantic-router/issues/8548) [Bug] A Responses chain continued by previous_response_id gets no protection key, so every turn is decided again and nothing is held
- [#8566](https://github.com/vllm-project/semantic-router/issues/8566) [Bug] The Responses store on global.stores.redis ignores response_api.redis timeouts, so a failed Sentinel stalls history reads for 5 s
- [#8573](https://github.com/vllm-project/semantic-router/issues/8573) [Bug] Dashboard misses an external decision API's calls recorded under the deployment name
- [#8571](https://github.com/vllm-project/semantic-router/issues/8571) [Bug] Dashboard reports Docker on Kubernetes and names Envoy in standalone mode
- [#8543](https://github.com/vllm-project/semantic-router/issues/8543) [Feature] Dashboard: a routing-memory page for session routing decisions
- [#7554](https://github.com/vllm-project/semantic-router/issues/7554) [Feature] Add explicit input-window and token-budget policy for jailbreak classification

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*