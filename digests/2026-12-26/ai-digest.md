# 📡 AI Ecosystem Digest — 2026-12-26

> Generated 2026-12-26 02:47 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,469 | 24 | 20 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 140,065 | 20 | 1 | 0 | 1 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,271 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,614 | 5 | 1 | 0 | 2 |
| [OpenCode](https://github.com/anomalyco/opencode) | 236,369 | 33 | 11 | 5 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,587 | 18 | 17 | 10 | 1 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,811 | 218 | 92 | 117 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 276,258 | 13 | 12 | 1 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,604 | 50 | 19 | 18 | 1 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,213 | 34 | 21 | 22 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,713 | 15 | 19 | 11 | 8 |
| [Ollama](https://github.com/ollama/ollama) | 191,415 | 8 | 4 | 7 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 66,074 | 11 | 8 | 65 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 85,235 | 22 | 5 | 366 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,274 | 7 | 12 | 6 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,932 | 27 | 21 | 4 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released version [rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22).
- **GitHub Copilot CLI** announced releases [v1.0.130-12](https://github.com/github/copilot-cli/releases/tag/v1.0.130-12) and [v1.0.130-11](https://github.com/github/copilot-cli/releases/tag/v1.0.130-11).
- **Qwen Code** introduced the new release [bun-aot-preview-v0.31.1](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.31.1).
- **OpenCode** merged PR [#76261](https://github.com/anomalyco/opencode/pull/76261) fixing WebSocket pool hangs, which addresses critical stability issues.
- **OpenClaw** saw significant user attention with the new issue [#232621](https://github.com/openclaw/openclaw/issues/232621) regarding A2A task failures receiving 15 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,469 · **Open issues:** 12,612 · **Last push:** 3h ago

On December 26, 2026, there were no new releases or merged pull requests for Claude Code. However, several new issues were reported, with the most significant being #120525, which highlights a bug in auto mode that prevents routine start_session calls when category names change. Additionally, issue #120590 proposes a feature that would allow the Agent tool to narrow a subagent's permissions at the time of spawning. Other noteworthy bugs include #120597, where workflow agents cannot be opened from the Background tasks pane, and #120591, which details a content filter issue that disrupts transcription. Overall, the day reflected routine maintenance with a focus on identifying and addressing these new challenges.

#### 🐛 New Issues
- [#120525](https://github.com/anthropics/claude-code/issues/120525) [BUG] Auto mode refuses routine start_session calls under changing category names, so the reason can't be acted on `bug` `platform:windows` `area:permissions` `area:desktop` 💬2
- [#120590](https://github.com/anthropics/claude-code/issues/120590) [FEATURE] Let the Agent tool narrow a subagent's permissions at spawn `enhancement` `area:agents` `area:permissions` 💬1
- [#120494](https://github.com/anthropics/claude-code/issues/120494) rud1 is coming `question` 💬1
- [#120597](https://github.com/anthropics/claude-code/issues/120597) [BUG] Desktop: workflow agents can't be opened from the Background tasks pane `bug` `has repro` `platform:windows` `area:desktop`
- [#120596](https://github.com/anthropics/claude-code/issues/120596) [MODEL] Claude admits it skipped two quality checks because my weekly usage read 94%, against a written rule forbidding exactly that `bug` `platform:windows` `area:model` `area:desktop`
- [#120595](https://github.com/anthropics/claude-code/issues/120595) Claude repeatedly violates instructions it has already read in the same session, then blames the instructions `bug` `platform:macos` `area:model`
- [#120594](https://github.com/anthropics/claude-code/issues/120594) [FEATURE] A documented way to write the skill shell-injection syntax literally (examples in code spans and fenced blocks are treated as commands) `enhancement` `platform:windows` `area:security` `area:skills`
- [#120593](https://github.com/anthropics/claude-code/issues/120593) [BUG] Computer use (macOS): full-screen tools fail with "CU display unavailable" for the rest of the session after a monitor is added `bug` `platform:macos` `area:tools`
- [#120592](https://github.com/anthropics/claude-code/issues/120592) [BUG] Built-in browser pane: preview_start with a url loads into the 'seed' tab instead of a new one, and tabs_create is refused while the pane is closed `bug` `platform:windows` `area:tools` `area:desktop`
- [#120591](https://github.com/anthropics/claude-code/issues/120591) [BUG] Content filter cuts Claude off mid-transcription, and the app tells the user to rephrase a message they never wrote `bug` `platform:windows` `area:model`
- [#120589](https://github.com/anthropics/claude-code/issues/120589) "Move to Claude Code" session stays locked when the user answers via Remote Control or with a paste-only message `bug` `platform:macos` `area:permissions` `area:desktop`
- [#120413](https://github.com/anthropics/claude-code/issues/120413) ĐỊT MẸ LŨ CHÓ MÁ KHỐN NẠN ANTHROPIC. GIÁNG SINH NÀY CHO CHÚNG MÀY MỖI THẰNG CỤC… `invalid`
- [#120450](https://github.com/anthropics/claude-code/issues/120450) [GitHub integration] `bug` `platform:web` `needs-info` `github-integration`
- [#120458](https://github.com/anthropics/claude-code/issues/120458) Problem report `bug` `needs-info`
- [#120504](https://github.com/anthropics/claude-code/issues/120504) [FEATURE] Idea for Anthropic: a small, focused model that notices when someone at home needs help `invalid`
- [#120519](https://github.com/anthropics/claude-code/issues/120519) elfogyott az időkorlát de nem látom sehol hogy a reset meglenne kaptunk allitol… `bug` `area:cost`
- [#120546](https://github.com/anthropics/claude-code/issues/120546) [GitHub integration] `bug` `needs-info` `github-integration`
- [#120545](https://github.com/anthropics/claude-code/issues/120545) [GitHub integration] `bug` `needs-info` `github-integration`
- [#120515](https://github.com/anthropics/claude-code/issues/120515) [GitHub integration] `bug` `platform:web` `needs-info` `github-integration`
- [#120514](https://github.com/anthropics/claude-code/issues/120514) [GitHub integration] when I'm not the owner `bug` `needs-info` `github-integration`
- [#120529](https://github.com/anthropics/claude-code/issues/120529) I fixed the body myself, and when I asked you to put the clothes on, you destro… `bug` `area:model`
- [#120548](https://github.com/anthropics/claude-code/issues/120548) Password `invalid` `github-integration`
- [#120585](https://github.com/anthropics/claude-code/issues/120585) [GitHub integration] `bug` `needs-info` `github-integration`
- [#120587](https://github.com/anthropics/claude-code/issues/120587) [GitHub integration] `bug` `needs-info` `github-integration`

#### 🔒 Closed Issues
- [#114275](https://github.com/anthropics/claude-code/issues/114275) [Bug] macOS asks for Screen Recording again after every Claude Code update: approval is keyed by the helper's versioned path
- [#120301](https://github.com/anthropics/claude-code/issues/120301) [GitHub integration]
- [#120494](https://github.com/anthropics/claude-code/issues/120494) rud1 is coming
- [#119460](https://github.com/anthropics/claude-code/issues/119460) [GitHub integration]
- [#119427](https://github.com/anthropics/claude-code/issues/119427) [GitHub integration]
- [#120359](https://github.com/anthropics/claude-code/issues/120359) [GitHub integration]
- [#120378](https://github.com/anthropics/claude-code/issues/120378) [GitHub integration]
- [#120413](https://github.com/anthropics/claude-code/issues/120413) ĐỊT MẸ LŨ CHÓ MÁ KHỐN NẠN ANTHROPIC. GIÁNG SINH NÀY CHO CHÚNG MÀY MỖI THẰNG CỤC…
- [#120450](https://github.com/anthropics/claude-code/issues/120450) [GitHub integration]
- [#120458](https://github.com/anthropics/claude-code/issues/120458) Problem report
- [#120504](https://github.com/anthropics/claude-code/issues/120504) [FEATURE] Idea for Anthropic: a small, focused model that notices when someone at home needs help
- [#120519](https://github.com/anthropics/claude-code/issues/120519) elfogyott az időkorlát de nem látom sehol hogy a reset meglenne kaptunk allitol…
- [#120546](https://github.com/anthropics/claude-code/issues/120546) [GitHub integration]
- [#120545](https://github.com/anthropics/claude-code/issues/120545) [GitHub integration]
- [#120515](https://github.com/anthropics/claude-code/issues/120515) [GitHub integration]
- [#120514](https://github.com/anthropics/claude-code/issues/120514) [GitHub integration] when I'm not the owner
- [#120529](https://github.com/anthropics/claude-code/issues/120529) I fixed the body myself, and when I asked you to put the clothes on, you destro…
- [#120548](https://github.com/anthropics/claude-code/issues/120548) Password
- [#120585](https://github.com/anthropics/claude-code/issues/120585) [GitHub integration]
- [#120587](https://github.com/anthropics/claude-code/issues/120587) [GitHub integration]

### OpenAI Codex (`openai/codex`)

**Stars:** 140,065 · **Open issues:** 30,994 · **Last push:** 22h ago

On December 26, 2026, OpenAI Codex released version 0.181.0-alpha.22, although no merged pull requests were reported during this period. The day saw the emergence of several new issues, with notable concerns including #70775, where users reported that GPT-6.2 and 6.3 Astra were responding to earlier tasks rather than the latest prompts, and #70790, highlighting a severe auto-compaction thrashing loop causing significant performance issues. Other issues of interest included #70784, which raised concerns about basic chatbot functionality, and #70785, where users experienced authorization errors on personal Plus accounts. Overall, the day was marked by routine maintenance alongside these emerging challenges.

#### 🚀 New Releases
- [rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22) 0.181.0-alpha.22

#### 🐛 New Issues
- [#70667](https://github.com/openai/codex/issues/70667) Usage Resets Are Not Gifts `enhancement` `rate-limits` 💬2
- [#70783](https://github.com/openai/codex/issues/70783) Random weekly resets `bug` `rate-limits` `CLI` 💬2
- [#70791](https://github.com/openai/codex/issues/70791) [Windows] Chrome Beta Browser Use target is not exposed to Codex sessions `bug` `windows-os` `app` `browser` 💬1
- [#70790](https://github.com/openai/codex/issues/70790) Auto-compaction thrashing loop: replacement_history retains 265 messages & 79 images (30.5 MB), causing 0 net token reduction and infinite ~65s compaction cycles `bug` `extension` `context` `performance` 💬1
- [#70787](https://github.com/openai/codex/issues/70787) False positive security restriction during authorized backend maintenance `bug` `model-behavior` `CLI` `safety-check` 💬1
- [#70784](https://github.com/openai/codex/issues/70784) Sol 6.2mis a basic chatbot - no tool calls or actions `bug` `model-behavior` `CLI` 💬1
- [#70785](https://github.com/openai/codex/issues/70785) Codex Cloud authorization error on personal Plus account `bug` `codex-web` `auth` 💬1
- [#70780](https://github.com/openai/codex/issues/70780) Astra 6.3 vs day one, up to 90.6% less reasoning and 67.1% less output per request on $200 Pro. 93% of my $500 week in 46h 44m `bug` `model-behavior` `rate-limits` `app` 💬1
- [#70779](https://github.com/openai/codex/issues/70779) [Dots] Sound app is unavailable to native Dot subagents even when explicitly selected in the parent conversation `bug` `subagent` `dots` 💬1
- [#70776](https://github.com/openai/codex/issues/70776) [Windows/macOS] Same-name project opened the wrong folder on Windows. After cloud cleanup, 121 local chats lost their projects on Mac `bug` `windows-os` `app` `session` 💬1
- [#70775](https://github.com/openai/codex/issues/70775) GPT-6.2 and 6.3 Astra answer an earlier task instead of the latest prompt: matched 175,414-token repro `bug` `model-behavior` `context` 💬1
- [#70774](https://github.com/openai/codex/issues/70774) [Windows] Saved local project and active agent missing from sidebar when repository is nested under default projectless workspace `bug` `windows-os` `app` `session` 💬1
- [#70792](https://github.com/openai/codex/issues/70792) [Desktop] Make the Images tab available in Codex as well as ChatGPT `enhancement` `app` `imagen`
- [#70788](https://github.com/openai/codex/issues/70788) Severe Windows Kernel Non-Paged Pool memory leak (`Efsm` tag, ~100 MB/min) caused by `ChatGPT.exe` high I/O loop (~83k ops/sec) in OpenAI.Codex MSIX app `bug` `windows-os` `app` `performance`
- [#70786](https://github.com/openai/codex/issues/70786) codex limits `bug` `rate-limits` `CLI`
- [#70782](https://github.com/openai/codex/issues/70782) [Windows][Dots] Chat UI visibly refreshes when a PDF attachment card loads `bug` `windows-os` `app` `dots`
- [#70781](https://github.com/openai/codex/issues/70781) Unable to use SkyDive `bug` `windows-os` `app` `computer-use`
- [#70778](https://github.com/openai/codex/issues/70778) Sandbox denial action card does not expose decision reason `enhancement` `sandbox` `app`
- [#70777](https://github.com/openai/codex/issues/70777) Allow runtime adjustment of agent concurrency and execution speed in long-running Codex sessions `enhancement` `app` `subagent` `session`
- [#70772](https://github.com/openai/codex/issues/70772) Config.toml setting breaks Codex ability to delete chats `bug` `app` `session` `config`

#### 🔒 Closed Issues
- [#70786](https://github.com/openai/codex/issues/70786) codex limits

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,614 · **Open issues:** 2,267 · **Last push:** 1h ago

On December 26, 2026, GitHub Copilot CLI released two new versions, v1.0.130-12 and v1.0.130-11, with the latter notably improving startup response times and session resume speeds on Windows, while also fixing an issue where the `/restart` command incorrectly attempted to start the replacement CLI during a runtime shutdown. No pull requests were merged in the last 24 hours, but several new issues were reported, including #5856 regarding startup hangs due to unreachable paths in trustedFolders on Windows, and #5853, which highlights the non-resumability of AHP sessions after encountering a tool output persistence failure.

#### 🚀 New Releases
- [v1.0.130-12](https://github.com/github/copilot-cli/releases/tag/v1.0.130-12) 1.0.130-12
- [v1.0.130-11](https://github.com/github/copilot-cli/releases/tag/v1.0.130-11) 1.0.130-11

#### 🐛 New Issues
- [#5856](https://github.com/github/copilot-cli/issues/5856) Startup hangs when trustedFolders contains an unreachable path (Windows) `triage` 💬2
- [#5858](https://github.com/github/copilot-cli/issues/5858) Échec du démarrage des serveurs MCP avec Shared writer storage I/O failed `triage`
- [#5855](https://github.com/github/copilot-cli/issues/5855) Allow disabling or remapping the Ctrl+L (clear screen) shortcut `triage`
- [#5854](https://github.com/github/copilot-cli/issues/5854) Copilot app: session on WSL remote host stays on "Thinking" and "Background" after the turn ends `triage`
- [#5853](https://github.com/github/copilot-cli/issues/5853) AHP session becomes non-resumable after copilot.toolOutputPersistenceFailed (os error 5) `triage`

#### 🔒 Closed Issues
- [#5230](https://github.com/github/copilot-cli/issues/5230) web_fetch fails DNS validation in proxy-only environments despite working native HTTP transport (1.0.102)

### OpenCode (`anomalyco/opencode`)

**Stars:** 236,369 · **Open issues:** 4,021 · **Last push:** 1h ago

On December 26, 2026, OpenCode did not release any new versions but made several important updates through merged pull requests. Key fixes included adjustments to the WebSocket pool in #76261, improvements to Gemini continuation in #76258, and enhancements in the handling of tool calls in #76256. Notably, the merged PR #72689 introduced a fix to prevent displaying an empty MCP App view for servers lacking available resources. Additionally, the day saw several new issues reported, with a particularly significant bug (#76221) related to session failures due to invalid JSON responses during model requests, highlighting ongoing challenges in ensuring API reliability.

#### ✅ Merged PRs
- [#72689](https://github.com/anomalyco/opencode/pull/72689) fix(core): show no MCP App view for a server that offers no resources
- [#69238](https://github.com/anomalyco/opencode/pull/69238) chore(core): drop the Trinity system prompt override
- [#76261](https://github.com/anomalyco/opencode/pull/76261) fix(ai-rs): fix WebSocket pool hangs, idle timeout, and fallback races
- [#76258](https://github.com/anomalyco/opencode/pull/76258) fix(ai): guard Gemini continuation against repeated tokens
- [#76256](https://github.com/anomalyco/opencode/pull/76256) fix(ai-rs): preserve split chat tool-call IDs and fix freeform Lark escaping

#### 🐛 New Issues
- [#76221](https://github.com/anomalyco/opencode/issues/76221) [Bug] Session fails with "Upstream response was not valid JSON" during a model request `type/bug` `area/providers` `version/v2` `platform/windows` 💬9
- [#76259](https://github.com/anomalyco/opencode/issues/76259) Title: OpenCode Go blocks free models after daily quota reset while weekly quota remains exhausted `pending close` `triaging` `type/bug` `area/desktop` 💬5
- [#76242](https://github.com/anomalyco/opencode/issues/76242) desktop: collapsing a file in ui.diffView, then scrolling to the end, crashes the app `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬5
- [#76224](https://github.com/anomalyco/opencode/issues/76224) tui log previews split full output before collapsing `type/bug` `area/tui` `version/v2` 💬4
- [#76223](https://github.com/anomalyco/opencode/issues/76223) 아니 무료 모델은 오늘기준으로 쓰지도 않았는데 되지도 않죠? `pending close` `triaging` `type/bug` `area/desktop` 💬4
- [#76198](https://github.com/anomalyco/opencode/issues/76198) desktop: app crashes (0xc0000409) when restoring window from system tray on Windows `type/bug` `area/desktop` `version/v2` `platform/windows` 💬3
- [#76280](https://github.com/anomalyco/opencode/issues/76280) core: toLLMMessages emits orphaned tool-call without tool-result when finish='tool-calls' has a pending/running tool `pending close` `triaging` `type/bug` `area/sessions-storage` 💬3
- [#76268](https://github.com/anomalyco/opencode/issues/76268) [FEATURE]:MCPB Support like Claude Desktop `type/feature` `area/mcp` 💬3
- [#76245](https://github.com/anomalyco/opencode/issues/76245) Feature: Revert conversation without reverting file changes `type/feature` `area/tui` `version/v2` 💬3
- [#76263](https://github.com/anomalyco/opencode/issues/76263) [FEATURE]: Publish an appimage.json manifest for verified CLI AppImage installs and updates on Linux `pending close` `triaging` `type/feature` `area/install-upgrade` 💬3
- [#76250](https://github.com/anomalyco/opencode/issues/76250) Credit limit `pending close` `triaging` `type/bug` `area/service` 💬3
- [#76181](https://github.com/anomalyco/opencode/issues/76181) core: resolveGitExecutable falls back to /usr/bin/git on macOS without Command Line Tools, triggering Apple's CLT install dialog `type/bug` `area/core` `version/v2` `platform/macos` 💬2
- [#76266](https://github.com/anomalyco/opencode/issues/76266) desktop: session API still reports the previous model after switching during a running turn `type/feature` `area/desktop` `version/v2` `platform/windows` 💬2
- [#76270](https://github.com/anomalyco/opencode/issues/76270) [FEATURE]: Log in to a well-known address from the desktop app `type/feature` `area/desktop` `version/v2` 💬2
- [#76267](https://github.com/anomalyco/opencode/issues/76267) claude-agent: a folder that ran a turn stays in memory after it unloads `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#76257](https://github.com/anomalyco/opencode/issues/76257) Gemini streaming continuation loops forever on empty or repeated tokens `status/repro-simulated` 💬2
- [#76229](https://github.com/anomalyco/opencode/issues/76229) provider: OpenAI Responses response.failed with error: null is retried 10x as UnknownProvider, triggering account suspension `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#76249](https://github.com/anomalyco/opencode/issues/76249) core: module-level goal lock stalls every run when Durable Objects share an isolate `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬2
- [#76278](https://github.com/anomalyco/opencode/issues/76278) [FEATURE]: Support narrow-screen views for the remaining built-in panels in the web app `type/feature` `area/web` `version/v2` 💬1
- [#76276](https://github.com/anomalyco/opencode/issues/76276) [FEATURE]: stream text every 33 ms instead of 100 `type/feature` `area/core` `version/v2` 💬1
- [#76273](https://github.com/anomalyco/opencode/issues/76273) ai: every step opens a new connection to the provider `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬1
- [#76269](https://github.com/anomalyco/opencode/issues/76269) [FEATURE]: Let opencode serve publish its providers and models to clients `type/feature` `area/service` `version/v2` 💬1
- [#76265](https://github.com/anomalyco/opencode/issues/76265) [FEATURE]: after consuming all my my 5-hours limit, I resure a session and with one prompt "complete" i confumse my limit again???? how????? `triaging` `type/bug` `inference/go` 💬1
- [#76260](https://github.com/anomalyco/opencode/issues/76260) ai-rs: WebSocket pool hangs, missing direct idle timeout, and fallback races `status/repro-simulated` 💬1
- [#76262](https://github.com/anomalyco/opencode/issues/76262) Phone notification flashes and disappears on every shell command (OpenCode 2.6.7, Windows + paired Android) `type/feature` `area/core` `version/v2` `platform/windows` 💬1
- [#76255](https://github.com/anomalyco/opencode/issues/76255) ai-rs Rust OpenAI Chat split tool-call IDs and freeform Lark escaping bugs `status/repro-simulated` 💬1
- [#76254](https://github.com/anomalyco/opencode/issues/76254) Free usage exceeded, subscribe to Go `type/bug` `area/auth` `inference/go` `inference/free-tier` 💬1
- [#76253](https://github.com/anomalyco/opencode/issues/76253) [FEATURE]: Psychoscript I18n.Date: accept an explicit time zone `type/feature` `area/plugins` `version/v2` 💬1
- [#76247](https://github.com/anomalyco/opencode/issues/76247) [FEATURE]: add a window.left edge slot to the GUI plugin contract `type/feature` `area/desktop` `version/v2` 💬1
- [#76241](https://github.com/anomalyco/opencode/issues/76241) website/web ui remote connection `type/bug` `area/web` `version/v2` `platform/linux` 💬1
- [#76239](https://github.com/anomalyco/opencode/issues/76239) api: three descriptions in openapi.json say something other than the server does `reproduced` `type/bug` `area/sdk-api` `version/v2` 💬1
- [#76244](https://github.com/anomalyco/opencode/issues/76244) ADEM
- [#76243](https://github.com/anomalyco/opencode/issues/76243) XX

#### 🔒 Closed Issues
- [#76224](https://github.com/anomalyco/opencode/issues/76224) tui log previews split full output before collapsing
- [#76223](https://github.com/anomalyco/opencode/issues/76223) 아니 무료 모델은 오늘기준으로 쓰지도 않았는데 되지도 않죠?
- [#76280](https://github.com/anomalyco/opencode/issues/76280) core: toLLMMessages emits orphaned tool-call without tool-result when finish='tool-calls' has a pending/running tool
- [#76257](https://github.com/anomalyco/opencode/issues/76257) Gemini streaming continuation loops forever on empty or repeated tokens
- [#76276](https://github.com/anomalyco/opencode/issues/76276) [FEATURE]: stream text every 33 ms instead of 100
- [#76260](https://github.com/anomalyco/opencode/issues/76260) ai-rs: WebSocket pool hangs, missing direct idle timeout, and fallback races
- [#76255](https://github.com/anomalyco/opencode/issues/76255) ai-rs Rust OpenAI Chat split tool-call IDs and freeform Lark escaping bugs
- [#76254](https://github.com/anomalyco/opencode/issues/76254) Free usage exceeded, subscribe to Go
- [#76241](https://github.com/anomalyco/opencode/issues/76241) website/web ui remote connection
- [#76244](https://github.com/anomalyco/opencode/issues/76244) ADEM
- [#76243](https://github.com/anomalyco/opencode/issues/76243) XX

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,587 · **Open issues:** 2,578 · **Last push:** <1h ago

On December 26, 2026, Qwen Code released the Bun AOT Preview version 0.31.1, which includes opt-in archives for Linux x64, Linux arm64, and macOS arm64, built from the latest updates and isolated under a prerelease tag. Significant merged features for the day included the unification of managed-local per-request telemetry via OpenTelemetry, support for Personal Worker mode in the local Managed Agent, and improvements to the handling of Swarm snapshots and updates through the ACP and SDK. Additionally, a notable fix addressed the background closure of the MCP pool in session tests. Among new issues, a critical CI failure related to the Managed Agent was reported, highlighting a specific crashing scenario during tests, indicating a pressing need for resolution.

#### 🚀 New Releases
- [bun-aot-preview-v0.31.1](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.31.1) Qwen Code Bun AOT Preview bun-aot-preview-v0.31.1

#### ✅ Merged PRs
- [#22532](https://github.com/QwenLM/qwen-code/pull/22532) revert(core): revert "feat(core): add Swarm runtime and experimental setting" (#22469)
- [#21874](https://github.com/QwenLM/qwen-code/pull/21874) feat(managed-telemetry): unify managed-local per-request telemetry via OpenTelemetry
- [#22468](https://github.com/QwenLM/qwen-code/pull/22468) feat(serve): Support Personal Worker mode in local Managed Agent
- [#22471](https://github.com/QwenLM/qwen-code/pull/22471) feat(serve): expose Swarm snapshots and updates through ACP and the SDK
- [#22505](https://github.com/QwenLM/qwen-code/pull/22505) test(managed-runtime): pin activation renewal resumption after in-flight settlement
- [#22506](https://github.com/QwenLM/qwen-code/pull/22506) fix: Wait for the MCP pool's background close in MCP session tests
- [#22517](https://github.com/QwenLM/qwen-code/pull/22517) fix(web-shell): Restore focus to the session menu after closing Bind PR
- [#22424](https://github.com/QwenLM/qwen-code/pull/22424) perf(serve): add opt-in built-core Vitest alias fast path and split slowest test suites
- [#22489](https://github.com/QwenLM/qwen-code/pull/22489) test(managed-agent): gate FG12f offline replay and uncommitted catalog withholding
- [#22510](https://github.com/QwenLM/qwen-code/pull/22510) fix(release): raise npm package unpacked-size budget to 168 MiB

#### 🐛 New Issues
- [#22449](https://github.com/QwenLM/qwen-code/issues/22449) Main CI failed: Managed Agent gate — HostedAutomationSpringCrashIT.fg11f2PublisherDeathBeforeWriteRefusesOnMySql `status/needs-triage` `type/bug` 💬19
- [#22476](https://github.com/QwenLM/qwen-code/issues/22476) docs(mcp): add Kling AI official Streamable HTTP Remote MCP example (Global & China) `priority/P3` `type/documentation` `scope/mcp` `need-discussion` 💬5
- [#22518](https://github.com/QwenLM/qwen-code/issues/22518) Count the first output when setting gen_ai.response.time_to_first_chunk `priority/P3` `type/bug` `category/telemetry` 💬3
- [#22504](https://github.com/QwenLM/qwen-code/issues/22504) Main CI failed: Qwen Code CI — src/tools/mcp-pool-session-orders.test.ts > … > leaves nothing open when a server is restarted while it conne… `status/needs-triage` `type/bug` 💬3
- [#22511](https://github.com/QwenLM/qwen-code/issues/22511) tool_search finds almost nothing for Chinese queries, because it splits at spaces only `priority/P2` `category/tools` `type/enhancement` 💬3
- [#22500](https://github.com/QwenLM/qwen-code/issues/22500) deflake: packages/core/src/tools/mcp-pool-session-orders.random.test.ts › any order of requests > leaves every session with what it last asked for `priority/P2` `type/bug` `scope/mcp` `status/ready-for-agent` 💬3
- [#22477](https://github.com/QwenLM/qwen-code/issues/22477) Hosted Hook cancellation can enter recovery_blocked seconds after the Worker acknowledges it `priority/P2` `type/bug` `area: managed` 💬3
- [#22399](https://github.com/QwenLM/qwen-code/issues/22399) Custom provider models show 128K context and hide Vision in /model picker `priority/P2` `type/bug` `category/ui` `scope/model-switching` 💬3
- [#22439](https://github.com/QwenLM/qwen-code/issues/22439) GPT-6 models get the legacy GPT fallback limits: 128K input and 16K output `priority/P2` `type/bug` `category/core` `scope/token-management` 💬3
- [#22430](https://github.com/QwenLM/qwen-code/issues/22430) Managed Agent: earlier replies of a Turn disappear after a Harness crash during a later reply `priority/P2` `type/bug` `managed-agent-server` 💬2
- [#22491](https://github.com/QwenLM/qwen-code/issues/22491) perf(serve,core): sub-second cold-start TTFT via standby ACP binding, L1 compiled extension index, fast session creation, and single-hop bootstrap-and-prompt `type/feature-request` `category/performance` `scope/latency` `need-discussion` 💬2
- [#22490](https://github.com/QwenLM/qwen-code/issues/22490) extensions install: GitHub folder URL (/tree/<ref>/<path>) fails with "repository not found" `priority/P3` `type/bug` `category/cli` `scope/extensions` 💬2
- [#22483](https://github.com/QwenLM/qwen-code/issues/22483) bug(core): Keep short tool outputs when the placeholder would save no space `priority/P3` `type/bug` `category/core` `scope/token-management` 💬2
- [#22413](https://github.com/QwenLM/qwen-code/issues/22413) review(sandbox): withStrippedManifestScripts misses peerDependencies file: packages under /node_modules/ `priority/P2` `type/bug` `category/security` `scope/sandbox` 💬2
- [#22508](https://github.com/QwenLM/qwen-code/issues/22508) Release Failed for v0.31.1-nightly.20261225.e514f8ac on 2026-12-25 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#22455](https://github.com/QwenLM/qwen-code/issues/22455) Main CI failed: Managed Agent gate — RuntimeHarnessDrainTest.localCapacityRefusalPreservesTheOriginalBindingForRetry(boolean, boolean, String, Pat… `status/needs-triage` `type/bug` 💬1
- [#22496](https://github.com/QwenLM/qwen-code/issues/22496) Main CI failed: Qwen Code CI — src/tools/mcp-client-manager.bundled-generated-ui.test.ts > … > executes a real bundled integrations/generate… `status/needs-triage` `type/bug` 💬1
- [#22509](https://github.com/QwenLM/qwen-code/issues/22509) Main CI failed: Qwen Code CI — src/inbox/readonly-diagnosis.execution.test.ts > … > completes full read-only diagnosis loop, records sanitiz… (+3 more) `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-25)
- [#22363](https://github.com/QwenLM/qwen-code/issues/22363) Main CI failed: Qwen Code CI — src/managed-runtime/jsonl-import/managed-session-jsonl-import.tool-limits.test.ts > … > reads single oversize…
- [#21257](https://github.com/QwenLM/qwen-code/issues/21257) Main CI failed: Qwen Code CI — scripts/tests/bench-transcript-index-bloom-limit.test.js > … > accepts a 180,000-UUID session whose sidecar o…
- [#22449](https://github.com/QwenLM/qwen-code/issues/22449) Main CI failed: Managed Agent gate — HostedAutomationSpringCrashIT.fg11f2PublisherDeathBeforeWriteRefusesOnMySql
- [#21902](https://github.com/QwenLM/qwen-code/issues/21902) Bun AOT Preview Stage 2: updater integration, CI guardrails, archive size, and multi-platform expansion
- [#15328](https://github.com/QwenLM/qwen-code/issues/15328) Headless run exits 0 with no output when the turn is truncated by the output limit
- [#15271](https://github.com/QwenLM/qwen-code/issues/15271) test(feishu): consolidate inbound-file coverage and pin scoped dedup rollback
- [#15707](https://github.com/QwenLM/qwen-code/issues/15707) Deferred review Suggestions from PR #15625 (/verify-pr PR binding)
- [#17332](https://github.com/QwenLM/qwen-code/issues/17332) Auto mode: subagent batch with multiple approval requests renders only one dialog — the rest orphan and freeze the batch
- [#22504](https://github.com/QwenLM/qwen-code/issues/22504) Main CI failed: Qwen Code CI — src/tools/mcp-pool-session-orders.test.ts > … > leaves nothing open when a server is restarted while it conne…
- [#22477](https://github.com/QwenLM/qwen-code/issues/22477) Hosted Hook cancellation can enter recovery_blocked seconds after the Worker acknowledges it
- [#22439](https://github.com/QwenLM/qwen-code/issues/22439) GPT-6 models get the legacy GPT fallback limits: 128K input and 16K output
- [#22430](https://github.com/QwenLM/qwen-code/issues/22430) Managed Agent: earlier replies of a Turn disappear after a Harness crash during a later reply
- [#22413](https://github.com/QwenLM/qwen-code/issues/22413) review(sandbox): withStrippedManifestScripts misses peerDependencies file: packages under /node_modules/
- [#22508](https://github.com/QwenLM/qwen-code/issues/22508) Release Failed for v0.31.1-nightly.20261225.e514f8ac on 2026-12-25
- [#22455](https://github.com/QwenLM/qwen-code/issues/22455) Main CI failed: Managed Agent gate — RuntimeHarnessDrainTest.localCapacityRefusalPreservesTheOriginalBindingForRetry(boolean, boolean, String, Pat…
- [#22496](https://github.com/QwenLM/qwen-code/issues/22496) Main CI failed: Qwen Code CI — src/tools/mcp-client-manager.bundled-generated-ui.test.ts > … > executes a real bundled integrations/generate…

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py

_Quiet today: Gemini CLI_

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 396,811 · **Open issues:** 10,236 · **Last push:** <1h ago

On December 26, 2026, OpenClaw released v2026.12.24-beta.1, which introduced critical enhancements such as preserving chats during failed upgrades and improving chat delivery by ensuring complete answers are sent, even after partial responses. Among notable merged pull requests, fixes included preventing plugin reloads from freezing the Gateway and optimizing memory search responses, while additional fixes addressed issues hindering profile selections and long chat responsiveness. A particularly significant new issue reported involves A2A tasks losing final answers when waiting for background commands, signaling a potential impact on user experience. Overall, the day was marked by substantial updates aimed at improving stability and performance.

#### 🚀 New Releases
- [v2026.12.24-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.24-beta.1) openclaw 2026.12.24-beta.1
- [v2026.12.21](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21) openclaw 2026.12.21

#### ✅ Merged PRs
- [#233158](https://github.com/openclaw/openclaw/pull/233158) fix(test): load the roster store before sidebar roster tests start waiting
- [#233132](https://github.com/openclaw/openclaw/pull/233132) fix: stop plugin reloads from freezing the Gateway twice
- [#233161](https://github.com/openclaw/openclaw/pull/233161) fix(ci): await sidebar roster initialization
- [#232846](https://github.com/openclaw/openclaw/pull/232846) fix(daemon): keep the selected profile in systemd foreground hints
- [#232928](https://github.com/openclaw/openclaw/pull/232928) fix(cli): reject blank skills library source paths before bundling cwd
- [#232923](https://github.com/openclaw/openclaw/pull/232923) fix(plugins): reject blank build root and entry options
- [#232847](https://github.com/openclaw/openclaw/pull/232847) fix(models): honor --json for model alias writes
- [#232403](https://github.com/openclaw/openclaw/pull/232403) fix(cli): honor --json for mcp unset
- [#232618](https://github.com/openclaw/openclaw/pull/232618) fix(doctor): keep the selected profile in web fetch proxy hints
- [#233120](https://github.com/openclaw/openclaw/pull/233120) fix: keep long chats responsive after Code Mode saves large values
- [#233137](https://github.com/openclaw/openclaw/pull/233137) fix: open the Android app faster when no browser sign-in is saved
- [#230217](https://github.com/openclaw/openclaw/pull/230217) fix: say when an npx copy is missing its platform helper instead of failing setup
- [#233143](https://github.com/openclaw/openclaw/pull/233143) test(gateway): wait for the held turn before reading its chat history
- [#233138](https://github.com/openclaw/openclaw/pull/233138) perf(sessions): use identity index in readVisibleTranscriptStats
- [#233129](https://github.com/openclaw/openclaw/pull/233129) fix: keep the --as name when you reinstall a skill whose SKILL.md name changed
- [#233084](https://github.com/openclaw/openclaw/pull/233084) fix(android): open one menu when you hold a word in a code block
- [#233121](https://github.com/openclaw/openclaw/pull/233121) fix: let backups restored through /var/tmp on macOS start again
- [#233104](https://github.com/openclaw/openclaw/pull/233104) fix: avoid recounting long chats after a prompt edit and a new reply
- [#232781](https://github.com/openclaw/openclaw/pull/232781) fix: keep other chats responding while a very long chat is deleted
- [#233110](https://github.com/openclaw/openclaw/pull/233110) fix: save Knowledge activity once per search instead of once per result
- [#233074](https://github.com/openclaw/openclaw/pull/233074) fix(backup): keep backups from failing when cleanup runs at the same time
- [#233087](https://github.com/openclaw/openclaw/pull/233087) fix: open the Android message menu where you hold a long answer
- [#233105](https://github.com/openclaw/openclaw/pull/233105) fix: keep waiting background results when a reset fails, and say when access was lost
- [#233112](https://github.com/openclaw/openclaw/pull/233112) fix(ci): distinguish sidebar capture from handoff
- [#233033](https://github.com/openclaw/openclaw/pull/233033) fix: keep memory search answering while an added folder is indexed
- [#233102](https://github.com/openclaw/openclaw/pull/233102) fix: stop the Gateway from keeping closed SQLite file descriptors
- [#233094](https://github.com/openclaw/openclaw/pull/233094) fix: show agents together with their chats when the sidebar opens
- [#233097](https://github.com/openclaw/openclaw/pull/233097) fix(test): stop chat history tests from failing later sidebar tests
- [#211967](https://github.com/openclaw/openclaw/pull/211967) fix: keep automations started during a chat turn from failing on their first MCP call
- [#231624](https://github.com/openclaw/openclaw/pull/231624) fix: stop reporting a scheduled run as stuck while its sub-agent works
- [#233083](https://github.com/openclaw/openclaw/pull/233083) fix(backup): retry scratch reclaimed before admission
- [#233086](https://github.com/openclaw/openclaw/pull/233086) fix: keep the scheduled dependency check green for the Codex audio store type
- [#233053](https://github.com/openclaw/openclaw/pull/233053) fix: keep a private CA when a node or Gateway service is reinstalled
- [#233082](https://github.com/openclaw/openclaw/pull/233082) fix: measure Codex recovery settlement after the provider receives the request
- [#232936](https://github.com/openclaw/openclaw/pull/232936) fix: keep Gateway owner tests reliable on a cold wizard load
- [#232935](https://github.com/openclaw/openclaw/pull/232935) fix: avoid unrelated database locks in catalog reader tests
- [#233079](https://github.com/openclaw/openclaw/pull/233079) fix(test): stop the new session drawer test from failing intermittently
- [#232934](https://github.com/openclaw/openclaw/pull/232934) fix: keep the Goal mode test reliable when the composer loads slowly
- [#232933](https://github.com/openclaw/openclaw/pull/232933) fix: keep installed skill navigation tests reliable on a cold load
- [#232970](https://github.com/openclaw/openclaw/pull/232970) fix: stop summarizing a long chat again after every message
- [#232932](https://github.com/openclaw/openclaw/pull/232932) fix: keep queued exec results visible in Bun recovery tests
- [#233071](https://github.com/openclaw/openclaw/pull/233071) perf(artifacts): seek hinted messageSeq before scanning on download
- [#232937](https://github.com/openclaw/openclaw/pull/232937) fix: keep cold module loading out of Codex recovery timings
- [#167431](https://github.com/openclaw/openclaw/pull/167431) fix(gateway): deleting an account stalls and reconnects siblings
- [#232903](https://github.com/openclaw/openclaw/pull/232903) fix: speed up repeat sandboxed chats in large workspaces
- [#142902](https://github.com/openclaw/openclaw/pull/142902) fix(line): send a card, caption and image in one billable push
- [#233067](https://github.com/openclaw/openclaw/pull/233067) fix(test): stop the mobile update tooltip check from missing its tap
- [#233045](https://github.com/openclaw/openclaw/pull/233045) fix: load skills and tools in a chat that has never been used
- [#233064](https://github.com/openclaw/openclaw/pull/233064) fix: keep old background results out of a new conversation
- [#231923](https://github.com/openclaw/openclaw/pull/231923) fix: keep the shared API key when you save one for a single agent
- [#230585](https://github.com/openclaw/openclaw/pull/230585) feat: let agents listen to local WAV and MP3 files with read
- [#232929](https://github.com/openclaw/openclaw/pull/232929) Exec: preserve literal backslashes in POSIX approval paths
- [#215476](https://github.com/openclaw/openclaw/pull/215476) fix: keep the Control UI building when two versions of a package are installed
- [#233062](https://github.com/openclaw/openclaw/pull/233062) fix(slack): pass a command-line agent's thread answer to the next agent in the group
- [#233027](https://github.com/openclaw/openclaw/pull/233027) fix(deps): update Apple client GRDB and SwiftMath
- [#226242](https://github.com/openclaw/openclaw/pull/226242) fix: stop voice calls from dialing when the tool action is missing or misspelled
- [#233049](https://github.com/openclaw/openclaw/pull/233049) fix: identify target TLS timeouts in APNs proxy errors
- [#233029](https://github.com/openclaw/openclaw/pull/233029) fix: keep skills you switch off in a chat off when helpers report back
- [#232981](https://github.com/openclaw/openclaw/pull/232981) perf(sessions): skip non-file-tool rows in touched-files visible delta
- [#233039](https://github.com/openclaw/openclaw/pull/233039) fix(deps): keep MLX speech helper resolution reproducible
- [#233031](https://github.com/openclaw/openclaw/pull/233031) fix(test): wait for the report to paint before clicking in it
- [#232939](https://github.com/openclaw/openclaw/pull/232939) fix(codex): keep chats working when Codex no longer has their thread
- [#233028](https://github.com/openclaw/openclaw/pull/233028) fix: stop repeating a history summary that already failed
- [#197440](https://github.com/openclaw/openclaw/pull/197440) fix(codex): trajectories keep native command output past the 10,000-char preview
- [#232791](https://github.com/openclaw/openclaw/pull/232791) fix(release): allow bundled Playwright component templates in npm release check
- [#233030](https://github.com/openclaw/openclaw/pull/233030) fix: say why a background command result was held back
- [#232986](https://github.com/openclaw/openclaw/pull/232986) fix: mask secret arguments in port diagnostics
- [#233000](https://github.com/openclaw/openclaw/pull/233000) fix(ios): show the chosen agent's learned skills in Skill Workshop
- [#232956](https://github.com/openclaw/openclaw/pull/232956) fix(codex): keep other chats working when Codex refuses one
- [#233003](https://github.com/openclaw/openclaw/pull/233003) chore(i18n): refresh native locales
- [#232924](https://github.com/openclaw/openclaw/pull/232924) fix(test): keep passing Linux shards from failing when a worker exits
- [#232987](https://github.com/openclaw/openclaw/pull/232987) fix(voice-call): wait as long as the number's speech timeout allows
- [#232859](https://github.com/openclaw/openclaw/pull/232859) fix: keep long chats going after a summary fails
- [#232967](https://github.com/openclaw/openclaw/pull/232967) fix(skills): reject blank versions before installing a skill
- [#232998](https://github.com/openclaw/openclaw/pull/232998) fix: stop voice calls from starting extra lookups that end in provider errors
- [#232996](https://github.com/openclaw/openclaw/pull/232996) fix(plugin-sdk): let released 2026.12.20 Codex and ACPX plugins load on newer hosts
- [#230878](https://github.com/openclaw/openclaw/pull/230878) docs: add OpenClaw 2026.12.21 full release notes
- [#232982](https://github.com/openclaw/openclaw/pull/232982) docs(commands): explain provider-specific command sender lists
- [#232994](https://github.com/openclaw/openclaw/pull/232994) fix: deliver a finished command's result before a waiting restart begins
- [#232954](https://github.com/openclaw/openclaw/pull/232954) fix: let Windows users set up again after a full reset
- [#232989](https://github.com/openclaw/openclaw/pull/232989) fix: let agents open a screenshot in the same step that takes it
- [#232979](https://github.com/openclaw/openclaw/pull/232979) fix(device-pair): name the sign-in method the Gateway really uses
- [#232905](https://github.com/openclaw/openclaw/pull/232905) fix(ios): show learned skills as always on in the chat Skills page
- [#232990](https://github.com/openclaw/openclaw/pull/232990) fix(slack): recognize an answer posted after a progress note as the reply
- [#232094](https://github.com/openclaw/openclaw/pull/232094) fix: keep chat from showing Retry over a completed reply
- [#232955](https://github.com/openclaw/openclaw/pull/232955) fix: show PostgreSQL session writes under the right database in traces
- [#232972](https://github.com/openclaw/openclaw/pull/232972) fix(gateway): share the web search timeout bound in provider tests
- [#232681](https://github.com/openclaw/openclaw/pull/232681) fix(cli): reject blank migration sources before importing from the default path
- [#232960](https://github.com/openclaw/openclaw/pull/232960) fix: show the video job ID when generation times out
- [#232647](https://github.com/openclaw/openclaw/pull/232647) fix: open side chats in very long conversations
- [#232085](https://github.com/openclaw/openclaw/pull/232085) fix(channels): prevent capability reports from crashing on inactive accounts
- [#232631](https://github.com/openclaw/openclaw/pull/232631) fix: copy the command for the other version of a file from the conflict card
- [#232973](https://github.com/openclaw/openclaw/pull/232973) fix: keep the first thread reply when a message goes to another chat
- [#232823](https://github.com/openclaw/openclaw/pull/232823) fix: stop chats falling behind when many helper results arrive at once
- [#232577](https://github.com/openclaw/openclaw/pull/232577) fix: keep the device's version of a conflicting file after the next message
- [#232913](https://github.com/openclaw/openclaw/pull/232913) fix: keep session saves moving during scheduled database checkpoints
- [#232803](https://github.com/openclaw/openclaw/pull/232803) fix: wake a chat once for background command results that waited through a restart
- [#160332](https://github.com/openclaw/openclaw/pull/160332) fix(feishu): keep agent-initiated sends inside their topic
- [#232938](https://github.com/openclaw/openclaw/pull/232938) fix: make the printed node update command work from any shell when OPENCLAW_HOME is set
- [#231621](https://github.com/openclaw/openclaw/pull/231621) fix: report cancellation once when you stop a queued reply in progress
- [#232902](https://github.com/openclaw/openclaw/pull/232902) fix: keep queued chat searches from failing when another chat opens
- [#232867](https://github.com/openclaw/openclaw/pull/232867) fix(macos): remember setup when the Gateway Dashboard covers Finish
- [#232940](https://github.com/openclaw/openclaw/pull/232940) fix(deps): align Stylelint 18 and repair impossible selectors
- [#232872](https://github.com/openclaw/openclaw/pull/232872) fix(cli): reject an empty plugins init directory before overwriting the current project
- [#232951](https://github.com/openclaw/openclaw/pull/232951) fix: say what deleting an agent removes before you confirm
- [#232837](https://github.com/openclaw/openclaw/pull/232837) fix: keep a chat's first message when its history is summarized
- [#232807](https://github.com/openclaw/openclaw/pull/232807) fix(macos): keep setup open when Gateway sign-in fails
- [#231596](https://github.com/openclaw/openclaw/pull/231596) fix: keep workspace settings from changing Python library paths
- [#232892](https://github.com/openclaw/openclaw/pull/232892) fix: stop printing "Terminal default unchanged" after an ordinary install
- [#232912](https://github.com/openclaw/openclaw/pull/232912) fix(test): await fast-check 5 property assertions
- [#232860](https://github.com/openclaw/openclaw/pull/232860) fix: keep the whole conversation when you fork a chat whose history was rewritten
- [#232862](https://github.com/openclaw/openclaw/pull/232862) fix: keep long-chat summaries on your chosen model when old reasoning makes them too long
- [#232915](https://github.com/openclaw/openclaw/pull/232915) chore(i18n): refresh native locales
- [#232864](https://github.com/openclaw/openclaw/pull/232864) fix: let commands find a Gateway installed on a port you chose
- [#232910](https://github.com/openclaw/openclaw/pull/232910) feat(telegram): add a Stop button while the agent works
- [#232907](https://github.com/openclaw/openclaw/pull/232907) fix: avoid reading every saved chat when deleting one
- [#232911](https://github.com/openclaw/openclaw/pull/232911) fix: shorten archive waits for chats with several helpers

#### 🐛 New Issues
- [#232621](https://github.com/openclaw/openclaw/issues/232621) [Bug]: A2A task loses the final answer when the agent waits for a background command with sessions_yield `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬15
- [#232579](https://github.com/openclaw/openclaw/issues/232579) [Bug]: A2A keeps routing with old bindings after a config hot reload until a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬6
- [#232527](https://github.com/openclaw/openclaw/issues/232527) [Bug]: Progress bars lose their label, so you see a line without a meaning `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#232789](https://github.com/openclaw/openclaw/issues/232789) [Bug]: ACP cron runs announce progress narration when the agent ends with NO_REPLY `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#232646](https://github.com/openclaw/openclaw/issues/232646) [Bug]: Older Linux Gateway installs miss the memory setting new installs get, and doctor doesn't say so `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#233131](https://github.com/openclaw/openclaw/issues/233131) [Bug]: Memory search ranking regressed for natural-language queries after 2026.9.9 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬3
- [#232865](https://github.com/openclaw/openclaw/issues/232865) iOS app closes unexpectedly in voice mode until iPhone is restarted `P1` `clawsweeper:needs-info` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` 💬3
- [#232470](https://github.com/openclaw/openclaw/issues/232470) [Bug]: Android app crashes when you come back to a chat after Android closed it in the background `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#232461](https://github.com/openclaw/openclaw/issues/232461) [Bug]: `<<` or `< <` in a streamed reply freezes the Gateway (58 s at 32 KB) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#232720](https://github.com/openclaw/openclaw/issues/232720) Memory flush gets the full history while the chat runs on a shortened one, and fails with "prompt is too long" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#232689](https://github.com/openclaw/openclaw/issues/232689) [Bug]: extended-stable 2026.11.34 still drops the state DB lock at startup (#208920 not backported) → WAL unlinked, state DB corrupted `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` `impact:data-loss` 💬3
- [#232594](https://github.com/openclaw/openclaw/issues/232594) [Bug]: Active Memory misses a matching memory rule on the first message after a pause: the search worker starts inside the lookup deadline `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬3
- [#233159](https://github.com/openclaw/openclaw/issues/233159) [Feature]: Community plugin to let websites reach an OpenClaw agent, with the owner's approval `enhancement` 💬2
- [#233133](https://github.com/openclaw/openclaw/issues/233133) [Feature]: Opt-in caller-bound authorization for sensitive node commands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#233147](https://github.com/openclaw/openclaw/issues/233147) Bare `<|DSML|invoke>` blocks and orphan DSML tags still reach delivered replies on 2026.12.21 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#232486](https://github.com/openclaw/openclaw/issues/232486) [Feature]: Long jobs bury the messages meant for you; fold the older working notes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#232949](https://github.com/openclaw/openclaw/issues/232949) [Bug]: splitMediaFromOutput runs two full Markdown AST parses on the Gateway main thread for every reply containing inline file:// code citations `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233065](https://github.com/openclaw/openclaw/issues/233065) [Bug]: The 32,000 output-token clamp still applies to non-Claude anthropic-messages providers — a model row maxTokens above 32,768 never reaches the request `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233098](https://github.com/openclaw/openclaw/issues/233098) Gateway exec: OpenClaw zsh completion can silently suppress shell snapshots `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232980](https://github.com/openclaw/openclaw/issues/232980) [Bug]: OpenClaw v2026.12.20 – Invalid macOS code signature on ARM64 and Universal builds `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#233076](https://github.com/openclaw/openclaw/issues/233076) [Bug]: /status in isolated automation sessions shows the agent default model without identifying the automation run model `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#233051](https://github.com/openclaw/openclaw/issues/233051) Security: stable and beta installs retain 25 npm audit findings including runtime parser paths `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬2
- [#232947](https://github.com/openclaw/openclaw/issues/232947) [Bug]: models.list resolves default-row thinkingLevels from the logical catalog entry instead of the selected runtime route variant `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233010](https://github.com/openclaw/openclaw/issues/233010) [Bug]: Managed worktree scratch cleanup double-wraps worker error messages ("Error: Error: ...") `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#233009](https://github.com/openclaw/openclaw/issues/233009) [Bug]: publishStaging blocks the Gateway main thread (>2s stall) with visitDirectoryTreeStrictSync during update.run `P2` `impact:other` `maturity:stable` 💬2
- [#232582](https://github.com/openclaw/openclaw/issues/232582) [Bug]: Advisor reviews and side chat fail when the chat gets a new message while they are being prepared `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#232863](https://github.com/openclaw/openclaw/issues/232863) [Bug]: After my laptop wakes from sleep, web chat stays frozen for about 15 seconds before it reconnects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#232545](https://github.com/openclaw/openclaw/issues/232545) [Feature]: Scope check for dismissing Web Push alerts only when a final reply ID already exists `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#232886](https://github.com/openclaw/openclaw/issues/232886) Memory index stop test fails on busy runners and takes four more tests with it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬2
- [#232491](https://github.com/openclaw/openclaw/issues/232491) [Bug]: Android: a file you send says “File unavailable”, then disappears from the chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232459](https://github.com/openclaw/openclaw/issues/232459) [Bug]: Android: open a chat from the menu's search, and what you type next goes into the hidden search field `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232808](https://github.com/openclaw/openclaw/issues/232808) backup git restore/verify silently fall back to HEAD when --ref is blank `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232730](https://github.com/openclaw/openclaw/issues/232730) [Bug]: The sign-in card is gone after you reload the chat or open it in another window `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232752](https://github.com/openclaw/openclaw/issues/232752) [Bug]: Android chat mishandles Hebrew RTL wrapping and mixed Hebrew/English text `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232447](https://github.com/openclaw/openclaw/issues/232447) [Bug]: After ~30 min idle, idle agent-DB close leaves shared-state SQLite broken (disk I/O error -> worker lost its retained native database) until gateway restart `bug` `bug:crash` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#232685](https://github.com/openclaw/openclaw/issues/232685) [Bug]: Mac app changes what you type: two hyphens become one long dash, and quotes turn curly `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232498](https://github.com/openclaw/openclaw/issues/232498) [Bug]: Search opens the right answer, but not the place: the word is out of view and not marked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232683](https://github.com/openclaw/openclaw/issues/232683) [Bug]: Opening a chat flashes a blank page or older messages before it settles on the newest ones `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232509](https://github.com/openclaw/openclaw/issues/232509) [Bug]: Claude Code runtime: Claude answers you while it works, but the answer stays hidden as “thinking” `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232664](https://github.com/openclaw/openclaw/issues/232664) [Bug]: Long first messages keep asking the model for the same chat name while you type `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#232593](https://github.com/openclaw/openclaw/issues/232593) [Bug]: Android chat shows your answer but not the question you were asked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232615](https://github.com/openclaw/openclaw/issues/232615) [Bug]: Doctor web fetch proxy recovery hints drop the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#232592](https://github.com/openclaw/openclaw/issues/232592) [Bug]: Chat says "The request took too long" when the AI service had an error `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232494](https://github.com/openclaw/openclaw/issues/232494) [Bug]: You answer the agent's question by typing, and its next text appears above your answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232523](https://github.com/openclaw/openclaw/issues/232523) [Bug]: Progress card says “No task running” while a background command still runs `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232524](https://github.com/openclaw/openclaw/issues/232524) [Bug]: Progress card keeps saying “Working” after the connection is lost `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#232591](https://github.com/openclaw/openclaw/issues/232591) [Bug]: Chat titles in the sidebar show raw Markdown from the first message `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#233096](https://github.com/openclaw/openclaw/issues/233096) [Bug]: Sidebar snapshot handoff test fails intermittently in checks-ui `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232995](https://github.com/openclaw/openclaw/issues/232995) [Bug]: Android app opens slower for everyone since browser sign-in was added `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233145](https://github.com/openclaw/openclaw/issues/233145) [Feature]: Let plugin tools match an attachment to the message that started a turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233144](https://github.com/openclaw/openclaw/issues/233144) [Feature]: Let plugins match an automation result to the agent run `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233156](https://github.com/openclaw/openclaw/issues/233156) [Feature]: One Activity page for what the agent is doing, watching and has done `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233089](https://github.com/openclaw/openclaw/issues/233089) [Bug]: channels resolve with a blank --channel silently falls back to automatic channel selection `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233151](https://github.com/openclaw/openclaw/issues/233151) fix(cli): reject blank --version/--tag before verifying a skill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233139](https://github.com/openclaw/openclaw/issues/233139) Gateway access-loss test fails when it reads history while a turn is finishing `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233036](https://github.com/openclaw/openclaw/issues/233036) [Bug]: Saving a new subagent result still scans every custom message while holding the shared writer `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#232997](https://github.com/openclaw/openclaw/issues/232997) [Bug]: Android: hold a word in a code box, and two menus open on top of each other `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233100](https://github.com/openclaw/openclaw/issues/233100) Opening a long chat can block other sends while the session writer counts transcript bytes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233128](https://github.com/openclaw/openclaw/issues/233128) memory-wiki: wiki_search finds nothing for natural CJK sentences (query tokenizer keeps a whole CJK run as one token) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#233011](https://github.com/openclaw/openclaw/issues/233011) [Bug]: plugins lint and pack treat blank --root as omitted and inspect or pack the current directory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233108](https://github.com/openclaw/openclaw/issues/233108) [Bug]: Knowledge searches wait for a separate activity save for every result `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233117](https://github.com/openclaw/openclaw/issues/233117) [Feature]: Worker-local allocation profiling for Gateway worker threads `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#232931](https://github.com/openclaw/openclaw/issues/232931) [Bug]: A2A peer loses the final answer when the agent ends its turn to wait for a command, as the exec result tells it to `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#233073](https://github.com/openclaw/openclaw/issues/233073) [Bug]: backup create can fail while another backup or Doctor cleans up temporary folders `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233013](https://github.com/openclaw/openclaw/issues/233013) [Bug]: Android: hold a sentence in a long answer, and the menu opens in the far corner instead of at your finger `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233101](https://github.com/openclaw/openclaw/issues/233101) [Bug]: Gateway keeps a closed SQLite file descriptor when a database is released during preparation `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233113](https://github.com/openclaw/openclaw/issues/233113) [Bug]: Knowledge history can take ten seconds to report an empty Git checkpoint queue `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#233077](https://github.com/openclaw/openclaw/issues/233077) [Bug]: Mac app: animated menu bar icon causes about 90% of the app's idle CPU use `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233111](https://github.com/openclaw/openclaw/issues/233111) [Bug]: SMS channel refuses every WAV voice note or file (audio/wav is not matched to Twilio's audio/vnd.wave) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233093](https://github.com/openclaw/openclaw/issues/233093) [Bug]: A working agent first appears without its chats in the sidebar, then its row is rebuilt `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#233088](https://github.com/openclaw/openclaw/issues/233088) [Bug]: Split Talk says "OpenClaw finished with no text" when a voice question joins a running task `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#233099](https://github.com/openclaw/openclaw/issues/233099) Code Mode: should the repeat guard count reads inside one interactive exec cell? `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233095](https://github.com/openclaw/openclaw/issues/233095) [Bug]: Android app looks like it is thinking while the AI service is down, the browser says that it is retrying `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233090](https://github.com/openclaw/openclaw/issues/233090) [Bug]: skills library import accepts blank --version, bypassing --version requires --clawhub and silently importing latest `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233085](https://github.com/openclaw/openclaw/issues/233085) Scheduled dependency check fails on main: ReadAudioStore reported as an unused export `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233078](https://github.com/openclaw/openclaw/issues/233078) [Bug]: New session drawer end-to-end test fails intermittently after pressing Escape `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#232901](https://github.com/openclaw/openclaw/issues/232901) [Bug]: Reusing a large sandbox rebuilds the same file index before each chat turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233016](https://github.com/openclaw/openclaw/issues/233016) [Bug]: Parent CLI commands using applyParentDefaultHelpAction ignore --json and exit 0 with plain-text help `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233066](https://github.com/openclaw/openclaw/issues/233066) [Bug]: Mobile update tooltip end-to-end test fails intermittently on slow runners `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233060](https://github.com/openclaw/openclaw/issues/233060) [Bug]: Checking two unchanged copies of a large sandbox still takes over 1.5 seconds on a warm worker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#233046](https://github.com/openclaw/openclaw/issues/233046) [bug] context-overflow-recovery: single lossless-claw refusal → "unrecoverable provider overflow", turn killed mid-answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233041](https://github.com/openclaw/openclaw/issues/233041) [Bug]: PostgreSQL counts successful read-only snapshots as rollbacks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233047](https://github.com/openclaw/openclaw/issues/233047) [Bug]: openclaw webhooks gmail run accepts blank --account and starts watching the saved mailbox `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#233040](https://github.com/openclaw/openclaw/issues/233040) [Bug]: Long Claude Code chats take seconds to open again after every new message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233026](https://github.com/openclaw/openclaw/issues/233026) Team Reports return-context browser test fails intermittently on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬1
- [#233023](https://github.com/openclaw/openclaw/issues/233023) [Bug]: Worktree GC scans default state directory even when worktreeRoot is set `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#233037](https://github.com/openclaw/openclaw/issues/233037) [Bug]: Session search misses words saved in audio-only message captions `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#233001](https://github.com/openclaw/openclaw/issues/233001) [Bug]: OTel gen_ai.output.messages reports tool-call turns with finish_reason "toolUse" instead of "tool_call" `bug` `bug:behavior` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#233025](https://github.com/openclaw/openclaw/issues/233025) [Feature]: Declarative verifyCommand/maxAttempts for collector spawns and opt-in crash resume `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#233004](https://github.com/openclaw/openclaw/issues/233004) [Feature]: Control UI: show the running step in laptop-sized windows too, as on phones `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233024](https://github.com/openclaw/openclaw/issues/233024) [Feature]: Warn when enabling Workboard leaves 36 optional agent tools hidden `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233022](https://github.com/openclaw/openclaw/issues/233022) [Bug]: plugins.reload stalls the Gateway main thread (~600ms x2 per reload) via synchronous manifest/cache I/O `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#233020](https://github.com/openclaw/openclaw/issues/233020) [Bug]: Doctor memory search recovery hints omit the selected --profile / --container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232999](https://github.com/openclaw/openclaw/issues/232999) [Bug]: Skill Workshop in the iPhone app keeps listing the main agent's skills after you choose another agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#233007](https://github.com/openclaw/openclaw/issues/233007) [Feature]: Android: select a sentence right in the answer, instead of finding it again in a raw copy `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#233006](https://github.com/openclaw/openclaw/issues/233006) [Feature]: Expose native acceptance observer in authenticated Gateway method SDK `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232917](https://github.com/openclaw/openclaw/issues/232917) Linux test shards fail after passing because the worker is killed on exit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232964](https://github.com/openclaw/openclaw/issues/232964) [Bug]: openclaw skills install accepts blank --version and silently overwrites existing skills with --force `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232918](https://github.com/openclaw/openclaw/issues/232918) [Bug]: 2026.12.21 core drops an SDK export still imported by 12.20 Codex during plugin replacement `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232921](https://github.com/openclaw/openclaw/issues/232921) [Bug]: plugins build treats blank --root or --entry as omitted and overwrites the wrong project files `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232782](https://github.com/openclaw/openclaw/issues/232782) [Bug]: Slack: a question that waits for your answer doesn't alert you `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232993](https://github.com/openclaw/openclaw/issues/232993) Gateway reports no active work between a finished background command and its chat turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `impact:session-state` 💬1
- [#232992](https://github.com/openclaw/openclaw/issues/232992) [Bug]: Pressing Escape to close Details stops your running job `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232684](https://github.com/openclaw/openclaw/issues/232684) [Bug]: Control UI tab with stored shared token force-disconnects all other tabs (4001 device credential changed) under Tailscale Serve `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232983](https://github.com/openclaw/openclaw/issues/232983) [Bug]: openclaw backup sqlite verify --scratch "" ignores --scratch and stages temporary copies beside the backup repository `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232680](https://github.com/openclaw/openclaw/issues/232680) fix(cli): blank --from path in openclaw migrate silently imports from the default provider directory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232977](https://github.com/openclaw/openclaw/issues/232977) [Bug]: backup create treats a blank --output as omitted and writes into the current directory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232976](https://github.com/openclaw/openclaw/issues/232976) WhatsApp messages received around a gateway restart are lost without a trace (2026.12.x) `P2` `clawsweeper:needs-info` `impact:message-loss` `issue-rating: 🦐 gold shrimp` 💬1
- [#232576](https://github.com/openclaw/openclaw/issues/232576) [Bug]: The other version of a conflicting file is deleted by the next message `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#232927](https://github.com/openclaw/openclaw/issues/232927) [Bug]: skills library create with an empty path silently bundles and uploads the current directory (including dotfiles) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232966](https://github.com/openclaw/openclaw/issues/232966) [Bug]: 2026.12.6: forced mid-turn summary disconnect exhausts recovery; HTTP 504 continues with omitted history. Both attempts persist as `timeout/cancelled` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232968](https://github.com/openclaw/openclaw/issues/232968) [Bug]: local wiki search hides matches late in a long paragraph `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232969](https://github.com/openclaw/openclaw/issues/232969) [Bug]: No way in the Control UI to set a session back to opening in Chat once Dashboard is its default view `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232963](https://github.com/openclaw/openclaw/issues/232963) [Bug]: path find skips the next large JSONL ID in a range query `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232961](https://github.com/openclaw/openclaw/issues/232961) [Bug]: Doctor command-owner hints and chat owner hint drop an explicit --profile default `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232868](https://github.com/openclaw/openclaw/issues/232868) plugins init: explicit empty --directory overwrites the current project `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232958](https://github.com/openclaw/openclaw/issues/232958) ACP: one AskUserQuestion choice shows no buttons in Discord because the separate "Other" field counts as a second question `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#232952](https://github.com/openclaw/openclaw/issues/232952) [Bug]: Auto response workflow fails with "Barnacle target changed during response admission" before any step runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232950](https://github.com/openclaw/openclaw/issues/232950) [Bug]: Loopback /mcp disables per-grant scoped-tool caching on vision models and uncontained harness turns, rebuilding all tools on every MCP RPC `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232945](https://github.com/openclaw/openclaw/issues/232945) [Bug]: resolveContextEngineCompletionRuntimeContext drops configured/model contextWindow provenance on plugin-harness turns (200k fallback on 1M models) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232942](https://github.com/openclaw/openclaw/issues/232942) [Bug]: Cron command runner merges stderr into delivered output on exit 0, breaking silent empty-stdout checks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232948](https://github.com/openclaw/openclaw/issues/232948) [Bug]: Gateway startup retryAfterMs: 0 causes a 0 ms client retry spin loop (0 * 2 = 0) in GatewayPendingRequests `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232941](https://github.com/openclaw/openclaw/issues/232941) [Bug]: AcpxRuntime.getStatus() latches nativeTools=false on cold generations ("ACP session tool ownership changed") and triggers cross-provider model fallback `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232946](https://github.com/openclaw/openclaw/issues/232946) [Bug]: OpenClaw plugin-only tools.deny entries falsely mark native ACP harnesses as toolPolicyRestricted and force contained mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232943](https://github.com/openclaw/openclaw/issues/232943) [Bug]: Control UI renders >40k-char assistant replies as plain text live, then switches recovered messages to document mode with remoteImages enabled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232944](https://github.com/openclaw/openclaw/issues/232944) [Bug]: Routine OAuth access-token refreshes trigger full prepared-model-runtime catalog rebuilds and evict harness-owned native models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232925](https://github.com/openclaw/openclaw/issues/232925) [Bug]: Talk says nothing when you ask by voice while a typed task is running ("OpenClaw finished with no text") `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232926](https://github.com/openclaw/openclaw/issues/232926) [Bug]: openclaw telemetry on/off do not honor --json `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#232639](https://github.com/openclaw/openclaw/issues/232639) [Bug]: Mac app says “You're all set!” although it never reached the Gateway, then leaves you without a window `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232919](https://github.com/openclaw/openclaw/issues/232919) A2A: outbound SendMessage aborts after a hardcoded 30 s; slow peers end as delivery status "unknown" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232920](https://github.com/openclaw/openclaw/issues/232920) [Bug]: mcp tools with a blank --include/--exclude silently deletes toolFilter and exposes all tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232899](https://github.com/openclaw/openclaw/issues/232899) [Bug]: Deleting one chat repeatedly reads the entire SQLite session inventory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232900](https://github.com/openclaw/openclaw/issues/232900) [Bug]: Archiving a chat waits for a separate writer turn for every helper `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232444](https://github.com/openclaw/openclaw/issues/232444) [Bug]: Code Mode tool failure logs do not say which tool failed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232895](https://github.com/openclaw/openclaw/issues/232895) [Bug]: Loading saved Code Mode values rereads a long chat after selecting a side message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232908](https://github.com/openclaw/openclaw/issues/232908) [Bug]: proxy purge rejects --json even though it only outputs JSON (unlike sibling proxy coverage) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#232845](https://github.com/openclaw/openclaw/issues/232845) [Bug]: models aliases add/remove do not support --json and models --json aliases remove exits 0 with empty stdout `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232844](https://github.com/openclaw/openclaw/issues/232844) [Bug]: systemd foreground gateway hint drops explicit --profile default under a non-default OPENCLAW_PROFILE `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232888](https://github.com/openclaw/openclaw/issues/232888) [Bug]: Close can miss a click or tap while a Control UI dialog opens `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#232876](https://github.com/openclaw/openclaw/issues/232876) [Bug]: Queued `openclaw agent` messages are dropped when the Gateway restarts `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232869](https://github.com/openclaw/openclaw/issues/232869) fix(cli): blank --channel in pairing approve silently approves the positional or default channel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232858](https://github.com/openclaw/openclaw/issues/232858) Update failure: package-update (2026.11.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#232686](https://github.com/openclaw/openclaw/issues/232686) [Bug]: Quick Chat on the Mac opens at your oldest messages, so you don't see the new answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232852](https://github.com/openclaw/openclaw/issues/232852) Mobile chat can fetch another preview after the full image has downloaded `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232783](https://github.com/openclaw/openclaw/issues/232783) Dependabot npm runs fail on patched packages and drop the playwright-core patch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232784](https://github.com/openclaw/openclaw/issues/232784) worktrees remove/restore silently fall back to ordinary mutation when exact-state filename is empty `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232841](https://github.com/openclaw/openclaw/issues/232841) [Bug]: openclaw status continues reporting worker memory floors exceed budget after memory recovery `bug` `no-stale` `bug:behavior` `P3` 💬1
- [#232835](https://github.com/openclaw/openclaw/issues/232835) Cron trigger evaluation ignores `agents.defaults.systemAgent.agentId`: agent-less trigger jobs fail with AGENT_SELECTION_REQUIRED `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232566](https://github.com/openclaw/openclaw/issues/232566) [Bug]: `models list --refresh` prints an empty list when a provider is slow to answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232830](https://github.com/openclaw/openclaw/issues/232830) [Bug]: Slack: write while a job runs, or let it run 8 minutes, and its open steps are marked as failed `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232793](https://github.com/openclaw/openclaw/issues/232793) [Bug]: Scheduled job reports ok after a denied command if a model request is retried in the same run `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232828](https://github.com/openclaw/openclaw/issues/232828) [Bug]: Chats that never used the browser still check for a browser sign-in `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#232824](https://github.com/openclaw/openclaw/issues/232824) [Bug]: Chat does not show people for an @ typed while reconnecting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#232820](https://github.com/openclaw/openclaw/issues/232820) [Feature]: Let a plugin that replaces the system prompt also leave out the Turn Environment fragment `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232813](https://github.com/openclaw/openclaw/issues/232813) [Bug]: Memory search returns nothing while the index is rebuilt after adding a folder `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#232811](https://github.com/openclaw/openclaw/issues/232811) Release receipt recovery rejects valid performance runs from the 2026.11 extended-stable line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232800](https://github.com/openclaw/openclaw/issues/232800) [Bug]: Slack: from your second message on, every thread with the agent has the same internal name `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232796](https://github.com/openclaw/openclaw/issues/232796) [Bug]: Control UI chat bootstrap E2E can miss Close when reopening Available models `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232448](https://github.com/openclaw/openclaw/issues/232448) [Bug]: Gateway stop or restart hangs until SIGKILL while a memory search waits for an index build `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232804](https://github.com/openclaw/openclaw/issues/232804) [Bug]: Offline node shows stale version and false "version drift" - node surface version is only written on approval `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232795](https://github.com/openclaw/openclaw/issues/232795) [Bug]: Chat message queued behind a running turn is lost when the agent DB read validation is revoked while it waits (row stays "queued") `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232721](https://github.com/openclaw/openclaw/issues/232721) [Bug]: Info card of a Telegram, Discord or Slack chat shows an ID, not the sender's name, and counts them twice `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#232794](https://github.com/openclaw/openclaw/issues/232794) [Feature]: One name for your chat list in every app, instead of Other, Recent and Sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232739](https://github.com/openclaw/openclaw/issues/232739) [Bug]: Slack: someone writes in the channel, and your running job alerts you with just “Working” `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232702](https://github.com/openclaw/openclaw/issues/232702) secrets store CLI silently targets team entries when --scope is empty `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232704](https://github.com/openclaw/openclaw/issues/232704) [Bug]: macOS fseventsd grows to 20 GB (21 GB swap) on a host with a long-running Gateway and one-minute command automations `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#232746](https://github.com/openclaw/openclaw/issues/232746) [Feature]: Find in the web chat should step through the hits in the conversation, not only list them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232744](https://github.com/openclaw/openclaw/issues/232744) [Bug]: sessions_history cannot open the run key that automations runs returns, and neither tool says which key works `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232747](https://github.com/openclaw/openclaw/issues/232747) [Feature]: Search in the Android app should also find words inside your chats, not only chat names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232742](https://github.com/openclaw/openclaw/issues/232742) [Bug]: Browser Talk requires another button press after a temporary network interruption `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232738](https://github.com/openclaw/openclaw/issues/232738) [Bug]: The only user of a Gateway gets an owner filter that does nothing or hides their Telegram, Discord and Slack chats `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232740](https://github.com/openclaw/openclaw/issues/232740) [Bug]: Windows Companion node sandbox: shared-profile .ssh unreadable; DACL edits in AC\Temp not persisted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#232584](https://github.com/openclaw/openclaw/issues/232584) [Bug]: iPhone shows a raw ID for a swarm the agent did not name `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232672](https://github.com/openclaw/openclaw/issues/232672) [Bug]: slow Linux test shards are killed after a fixture removes an open database `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232732](https://github.com/openclaw/openclaw/issues/232732) [Bug]: docs — every OpenAI transcription id in the `openai-whisper-api` skill and the `infer audio` examples shuts down on 26 February 2027 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232635](https://github.com/openclaw/openclaw/issues/232635) [Bug]: Mac app greets you with “Welcome to OpenClaw” at every start, although it's set up `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232731](https://github.com/openclaw/openclaw/issues/232731) [Feature]: memory-core dreaming reasoning effort is neither configurable nor forwarded to the provider (continuation of #111943) `P3` 💬1
- [#232728](https://github.com/openclaw/openclaw/issues/232728) [Bug]: Session cleanup can delete a cron parent still needed by an open session on another agent `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#232727](https://github.com/openclaw/openclaw/issues/232727) [Bug]: Cron session expiry removes the parent of an open session after 24 hours `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#232725](https://github.com/openclaw/openclaw/issues/232725) MEMORY.md / USER.md can become permanently untrusted with no supported way to re-attest after owner review `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232513](https://github.com/openclaw/openclaw/issues/232513) [Bug]: One task, three “Agent finished” notifications, two of them before the answer is there `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232653](https://github.com/openclaw/openclaw/issues/232653) [Bug]: Web chat drops the instructions you add to /compact `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#232660](https://github.com/openclaw/openclaw/issues/232660) fix(cli): blank --node target in openclaw approvals silently routes to local or Gateway store `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232499](https://github.com/openclaw/openclaw/issues/232499) [Bug]: Pasting formatted text drops the link addresses without a word `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232709](https://github.com/openclaw/openclaw/issues/232709) [Bug]: models auth paste-token / paste-api-key hints drop the --agent scope you just passed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232712](https://github.com/openclaw/openclaw/issues/232712) [Docs Bug]: Non-interactive onboarding page never says which flags to drop when retrying a failed health check `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232512](https://github.com/openclaw/openclaw/issues/232512) [Bug]: No notification when an answer fails, so you wait for something that never comes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232514](https://github.com/openclaw/openclaw/issues/232514) [Bug]: Quiet hours use UTC, so in the US they swallow notifications in the afternoon `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232493](https://github.com/openclaw/openclaw/issues/232493) [Bug]: Discord alerts you twice for one answer: first for the working status, then for the answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232522](https://github.com/openclaw/openclaw/issues/232522) [Bug]: A chat that waits for your answer looks busy in Activity and Sessions `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232492](https://github.com/openclaw/openclaw/issues/232492) [Bug]: The agent asks you something and you get no notification, although “Agent question” is on `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232706](https://github.com/openclaw/openclaw/issues/232706) [Bug]: Right-click Copy loses links, bold text and tables that Ctrl+C keeps `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#232711](https://github.com/openclaw/openclaw/issues/232711) [Docs Bug]: Non-interactive onboarding page never says which flags to drop when retrying a failed health check 💬1
- [#232697](https://github.com/openclaw/openclaw/issues/232697) Gateway sessions_send test fails when the first turn takes longer than 30 seconds `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232687](https://github.com/openclaw/openclaw/issues/232687) PR landing tests fail on busy CI runners after the simulated merge completes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232677](https://github.com/openclaw/openclaw/issues/232677) [Bug]: New Session Details end-to-end test fails intermittently on slow runners `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232700](https://github.com/openclaw/openclaw/issues/232700) [Feature]: Mac app: notify me when the agent asks me something or is done `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232586](https://github.com/openclaw/openclaw/issues/232586) [Bug]: Cannot paste plain text into Terminal with the iPhone onscreen keyboard `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬1
- [#232485](https://github.com/openclaw/openclaw/issues/232485) [Bug]: Usage page doubles tokens and cost after OpenClaw moves to another folder `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#232637](https://github.com/openclaw/openclaw/issues/232637) fix(cli): blank migration selectors (--item/--skill/--plugin) silently import and overwrite every item `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232675](https://github.com/openclaw/openclaw/issues/232675) fix(cli): blank --active-key in openclaw sessions cleanup silently evicts sessions and deletes transcripts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232670](https://github.com/openclaw/openclaw/issues/232670) [Bug]: Talk can speak the same answer twice, right away and again in the closing message `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#232668](https://github.com/openclaw/openclaw/issues/232668) Feature: Gateway-owned incremental memory reindex without stopping the service (continuation of #192040) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232642](https://github.com/openclaw/openclaw/issues/232642) [Bug]: Control UI chat startup download is over its size limit again `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#232657](https://github.com/openclaw/openclaw/issues/232657) Codex asks again before sending a session message after explicit Full access `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#232655](https://github.com/openclaw/openclaw/issues/232655) [Bug]: Memory search update of a long chat fails when a message arrives while the chat is being read `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232609](https://github.com/openclaw/openclaw/issues/232609) bug(cli): config set/unset/patch --dry-run --json exits without JSON stdout on invalid existing config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232648](https://github.com/openclaw/openclaw/issues/232648) Plugin imports with a URL fragment fail when the Gateway runs on Bun `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232480](https://github.com/openclaw/openclaw/issues/232480) [Bug]: usage refresh rereads the whole chat after every new message `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#232623](https://github.com/openclaw/openclaw/issues/232623) [Bug]: ComfyUI refuses to animate a picture labelled first_frame and the job goes to the fallback `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232644](https://github.com/openclaw/openclaw/issues/232644) Update failure: update-executor-settlement (2026.9.9) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#232557](https://github.com/openclaw/openclaw/issues/232557) [Bug]: Error card stays in the chat after a Gateway restart, although the reply finishes `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232468](https://github.com/openclaw/openclaw/issues/232468) models aliases remove rejects configured aliases outside the CLI add whitelist `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232629](https://github.com/openclaw/openclaw/issues/232629) [Bug]: plugin completion test is killed on Linux when it runs past ten seconds `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#232552](https://github.com/openclaw/openclaw/issues/232552) bug(cli): piped doctor --lint option conflicts exit without JSON stdout `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232625](https://github.com/openclaw/openclaw/issues/232625) QA performance diagnostics intermittently crash the profiled CLI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#232476](https://github.com/openclaw/openclaw/issues/232476) [Bug]: Activity recap model timeout is fixed at 20 s, so local utility models abort under load and burn the model-call SLO `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#232601](https://github.com/openclaw/openclaw/issues/232601) [Bug]: tests that remove open databases still break Linux CI shards `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1

#### 🔒 Closed Issues
- [#207162](https://github.com/openclaw/openclaw/issues/207162) [Bug]: state/openclaw.sqlite WAL sidecar inode replaced under live Gateway on 2026.11.10 (Linux ext4) → B-tree corruption and SIGKILL
- [#192040](https://github.com/openclaw/openclaw/issues/192040) Feature: Gateway-owned incremental memory reindex without stopping the service
- [#192990](https://github.com/openclaw/openclaw/issues/192990) Codex harness exposes only computer V1 actions; paired Windows node V2 actions (list_windows, bring_to_front, set_value) never reach the model
- [#206954](https://github.com/openclaw/openclaw/issues/206954) acpx: form elicitation (Claude AskUserQuestion) in a chat-bound ACP thread deadlocks the turn: the reply queues behind the run awaiting it until the watchdog aborts
- [#211962](https://github.com/openclaw/openclaw/issues/211962) Cron: a job removed from an agent turn hands that turn's request scope to the next queued job
- [#231713](https://github.com/openclaw/openclaw/issues/231713) Group messages lose who they are addressed to when the agent reads the room
- [#156264](https://github.com/openclaw/openclaw/issues/156264) [Bug]: Onboarding "Import from Hermes" on Windows aborts with EBUSY unlinking the staged openclaw-agent.sqlite and never commits config
- [#233159](https://github.com/openclaw/openclaw/issues/233159) [Feature]: Community plugin to let websites reach an OpenClaw agent, with the owner's approval
- [#222463](https://github.com/openclaw/openclaw/issues/222463) [Bug]: Isolated cron times out with unsettled descendants after Claude CLI parent returns NO_REPLY
- [#230915](https://github.com/openclaw/openclaw/issues/230915) [Bug]: `openclaw models auth paste-api-key --agent <new agent>` replaces the shared API key every agent uses, with no notice, while `models auth login --agent` saves a separate one; the docs say to "sign in from that agent"
- [#233009](https://github.com/openclaw/openclaw/issues/233009) [Bug]: publishStaging blocks the Gateway main thread (>2s stall) with visitDirectoryTreeStrictSync during update.run
- [#232886](https://github.com/openclaw/openclaw/issues/232886) Memory index stop test fails on busy runners and takes four more tests with it
- [#232730](https://github.com/openclaw/openclaw/issues/232730) [Bug]: The sign-in card is gone after you reload the chat or open it in another window
- [#205714](https://github.com/openclaw/openclaw/issues/205714) [Bug]: Reloading a before_tool_call plugin blocks all tools mid-turn
- [#232615](https://github.com/openclaw/openclaw/issues/232615) [Bug]: Doctor web fetch proxy recovery hints drop the selected profile or container
- [#233096](https://github.com/openclaw/openclaw/issues/233096) [Bug]: Sidebar snapshot handoff test fails intermittently in checks-ui
- [#232995](https://github.com/openclaw/openclaw/issues/232995) [Bug]: Android app opens slower for everyone since browser sign-in was added
- [#230186](https://github.com/openclaw/openclaw/issues/230186) [Bug]: After `npx openclaw@latest` is run once on Node 20, it keeps failing on a supported Node ("private Darwin creation requires native descriptor ACL inspection") because the npx cache from the first run is reused
- [#233139](https://github.com/openclaw/openclaw/issues/233139) Gateway access-loss test fails when it reads history while a turn is finishing
- [#232997](https://github.com/openclaw/openclaw/issues/232997) [Bug]: Android: hold a word in a code box, and two menus open on top of each other
- [#233108](https://github.com/openclaw/openclaw/issues/233108) [Bug]: Knowledge searches wait for a separate activity save for every result
- [#233073](https://github.com/openclaw/openclaw/issues/233073) [Bug]: backup create can fail while another backup or Doctor cleans up temporary folders
- [#233013](https://github.com/openclaw/openclaw/issues/233013) [Bug]: Android: hold a sentence in a long answer, and the menu opens in the far corner instead of at your finger
- [#233101](https://github.com/openclaw/openclaw/issues/233101) [Bug]: Gateway keeps a closed SQLite file descriptor when a database is released during preparation
- [#233093](https://github.com/openclaw/openclaw/issues/233093) [Bug]: A working agent first appears without its chats in the sidebar, then its row is rebuilt
- [#233085](https://github.com/openclaw/openclaw/issues/233085) Scheduled dependency check fails on main: ReadAudioStore reported as an unused export
- [#233078](https://github.com/openclaw/openclaw/issues/233078) [Bug]: New session drawer end-to-end test fails intermittently after pressing Escape
- [#232901](https://github.com/openclaw/openclaw/issues/232901) [Bug]: Reusing a large sandbox rebuilds the same file index before each chat turn
- [#233066](https://github.com/openclaw/openclaw/issues/233066) [Bug]: Mobile update tooltip end-to-end test fails intermittently on slow runners
- [#215373](https://github.com/openclaw/openclaw/issues/215373) [Bug]: parse5 8.1.1 update fails the Control UI build on duplicate dependency identities
- [#226217](https://github.com/openclaw/openclaw/issues/226217) [Bug]: voice_call places an outbound call when action is missing or unrecognized
- [#233026](https://github.com/openclaw/openclaw/issues/233026) Team Reports return-context browser test fails intermittently on main
- [#232999](https://github.com/openclaw/openclaw/issues/232999) [Bug]: Skill Workshop in the iPhone app keeps listing the main agent's skills after you choose another agent
- [#232917](https://github.com/openclaw/openclaw/issues/232917) Linux test shards fail after passing because the worker is killed on exit
- [#232964](https://github.com/openclaw/openclaw/issues/232964) [Bug]: openclaw skills install accepts blank --version and silently overwrites existing skills with --force
- [#232918](https://github.com/openclaw/openclaw/issues/232918) [Bug]: 2026.12.21 core drops an SDK export still imported by 12.20 Codex during plugin replacement
- [#232921](https://github.com/openclaw/openclaw/issues/232921) [Bug]: plugins build treats blank --root or --entry as omitted and overwrites the wrong project files
- [#232993](https://github.com/openclaw/openclaw/issues/232993) Gateway reports no active work between a finished background command and its chat turn
- [#232680](https://github.com/openclaw/openclaw/issues/232680) fix(cli): blank --from path in openclaw migrate silently imports from the default provider directory
- [#232084](https://github.com/openclaw/openclaw/issues/232084) channels capabilities crashes when a channel formats a skipped account probe
- [#232576](https://github.com/openclaw/openclaw/issues/232576) [Bug]: The other version of a conflicting file is deleted by the next message
- [#232927](https://github.com/openclaw/openclaw/issues/232927) [Bug]: skills library create with an empty path silently bundles and uploads the current directory (including dotfiles)
- [#160330](https://github.com/openclaw/openclaw/issues/160330) Feishu topic chats: one topic splits into two sessions and proactive replies start a new topic
- [#232868](https://github.com/openclaw/openclaw/issues/232868) plugins init: explicit empty --directory overwrites the current project
- [#232639](https://github.com/openclaw/openclaw/issues/232639) [Bug]: Mac app says “You're all set!” although it never reached the Gateway, then leaves you without a window
- [#232899](https://github.com/openclaw/openclaw/issues/232899) [Bug]: Deleting one chat repeatedly reads the entire SQLite session inventory
- [#232900](https://github.com/openclaw/openclaw/issues/232900) [Bug]: Archiving a chat waits for a separate writer turn for every helper
- [#232444](https://github.com/openclaw/openclaw/issues/232444) [Bug]: Code Mode tool failure logs do not say which tool failed
- [#232895](https://github.com/openclaw/openclaw/issues/232895) [Bug]: Loading saved Code Mode values rereads a long chat after selecting a side message
- [#232845](https://github.com/openclaw/openclaw/issues/232845) [Bug]: models aliases add/remove do not support --json and models --json aliases remove exits 0 with empty stdout
- [#232844](https://github.com/openclaw/openclaw/issues/232844) [Bug]: systemd foreground gateway hint drops explicit --profile default under a non-default OPENCLAW_PROFILE
- [#232144](https://github.com/openclaw/openclaw/issues/232144) [Bug]: Node service goes offline after install when OPENCLAW_HOME is set
- [#232686](https://github.com/openclaw/openclaw/issues/232686) [Bug]: Quick Chat on the Mac opens at your oldest messages, so you don't see the new answer
- [#232783](https://github.com/openclaw/openclaw/issues/232783) Dependabot npm runs fail on patched packages and drop the playwright-core patch
- [#232784](https://github.com/openclaw/openclaw/issues/232784) worktrees remove/restore silently fall back to ordinary mutation when exact-state filename is empty
- [#232566](https://github.com/openclaw/openclaw/issues/232566) [Bug]: `models list --refresh` prints an empty list when a provider is slow to answer
- [#232828](https://github.com/openclaw/openclaw/issues/232828) [Bug]: Chats that never used the browser still check for a browser sign-in
- [#166700](https://github.com/openclaw/openclaw/issues/166700) [Bug]: CLI MCP message sends to a named channel lose automatic thread/topic inheritance
- [#232811](https://github.com/openclaw/openclaw/issues/232811) Release receipt recovery rejects valid performance runs from the 2026.11 extended-stable line
- [#232448](https://github.com/openclaw/openclaw/issues/232448) [Bug]: Gateway stop or restart hangs until SIGKILL while a memory search waits for an index build
- [#232721](https://github.com/openclaw/openclaw/issues/232721) [Bug]: Info card of a Telegram, Discord or Slack chat shows an ID, not the sender's name, and counts them twice
- [#232702](https://github.com/openclaw/openclaw/issues/232702) secrets store CLI silently targets team entries when --scope is empty
- [#231898](https://github.com/openclaw/openclaw/issues/231898) [Bug]: Dependabot npm updates always fail before checking any package
- [#232584](https://github.com/openclaw/openclaw/issues/232584) [Bug]: iPhone shows a raw ID for a swarm the agent did not name
- [#232672](https://github.com/openclaw/openclaw/issues/232672) [Bug]: slow Linux test shards are killed after a fixture removes an open database
- [#232731](https://github.com/openclaw/openclaw/issues/232731) [Feature]: memory-core dreaming reasoning effort is neither configurable nor forwarded to the provider (continuation of #111943)
- [#232653](https://github.com/openclaw/openclaw/issues/232653) [Bug]: Web chat drops the instructions you add to /compact
- [#232660](https://github.com/openclaw/openclaw/issues/232660) fix(cli): blank --node target in openclaw approvals silently routes to local or Gateway store
- [#232711](https://github.com/openclaw/openclaw/issues/232711) [Docs Bug]: Non-interactive onboarding page never says which flags to drop when retrying a failed health check
- [#232697](https://github.com/openclaw/openclaw/issues/232697) Gateway sessions_send test fails when the first turn takes longer than 30 seconds
- [#232687](https://github.com/openclaw/openclaw/issues/232687) PR landing tests fail on busy CI runners after the simulated merge completes
- [#232677](https://github.com/openclaw/openclaw/issues/232677) [Bug]: New Session Details end-to-end test fails intermittently on slow runners
- [#232485](https://github.com/openclaw/openclaw/issues/232485) [Bug]: Usage page doubles tokens and cost after OpenClaw moves to another folder
- [#225327](https://github.com/openclaw/openclaw/issues/225327) /reset in a long-lived session can freeze the whole Gateway for tens of seconds
- [#232637](https://github.com/openclaw/openclaw/issues/232637) fix(cli): blank migration selectors (--item/--skill/--plugin) silently import and overwrite every item
- [#196161](https://github.com/openclaw/openclaw/issues/196161) Cron: a one-shot "at" reminder created by the agent tool or cron.add ignores tz and fires at the UTC time
- [#232670](https://github.com/openclaw/openclaw/issues/232670) [Bug]: Talk can speak the same answer twice, right away and again in the closing message
- [#232642](https://github.com/openclaw/openclaw/issues/232642) [Bug]: Control UI chat startup download is over its size limit again
- [#232609](https://github.com/openclaw/openclaw/issues/232609) bug(cli): config set/unset/patch --dry-run --json exits without JSON stdout on invalid existing config
- [#232648](https://github.com/openclaw/openclaw/issues/232648) Plugin imports with a URL fragment fail when the Gateway runs on Bun
- [#232480](https://github.com/openclaw/openclaw/issues/232480) [Bug]: usage refresh rereads the whole chat after every new message
- [#232623](https://github.com/openclaw/openclaw/issues/232623) [Bug]: ComfyUI refuses to animate a picture labelled first_frame and the job goes to the fallback
- [#212173](https://github.com/openclaw/openclaw/issues/212173) [Bug]: Quoted message-tool reply to a steered message is missing from chat history
- [#232557](https://github.com/openclaw/openclaw/issues/232557) [Bug]: Error card stays in the chat after a Gateway restart, although the reply finishes
- [#232468](https://github.com/openclaw/openclaw/issues/232468) models aliases remove rejects configured aliases outside the CLI add whitelist
- [#232629](https://github.com/openclaw/openclaw/issues/232629) [Bug]: plugin completion test is killed on Linux when it runs past ten seconds
- [#232552](https://github.com/openclaw/openclaw/issues/232552) bug(cli): piped doctor --lint option conflicts exit without JSON stdout
- [#232625](https://github.com/openclaw/openclaw/issues/232625) QA performance diagnostics intermittently crash the profiled CLI
- [#232476](https://github.com/openclaw/openclaw/issues/232476) [Bug]: Activity recap model timeout is fixed at 20 s, so local utility models abort under load and burn the model-call SLO
- [#232424](https://github.com/openclaw/openclaw/issues/232424) [Bug]: Browser tool types into the wrong field when an old ref is reused
- [#219890](https://github.com/openclaw/openclaw/issues/219890) iOS: The notice above a restored draft repeats where the text went and gets cut off
- [#232601](https://github.com/openclaw/openclaw/issues/232601) [Bug]: tests that remove open databases still break Linux CI shards

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 276,258 · **Open issues:** 59,045 · **Last push:** <1h ago

On December 25, 2026, Hermes Agent released version canary.20261225T064627Z-v1.1.1, addressing various improvements and stability updates. Among the notable changes, a merged pull request (#176616) fixed an issue where image sends would fail with invalid parameters, streamlining the user experience. However, the day also saw the emergence of significant bugs, with issue #176318 highlighting a critical problem where auto-title fails completely on NVIDIA integrate API with misleading error responses, raising concerns over content safety screening. Other important new issues included reports of desktop prompts overflowing the chat pane (#176477) and an unclean quit message following routine Linux shutdowns (#176444).

#### 🚀 New Releases
- [canary.20261225T064627Z-v1.1.1](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1) Hermes Agent canary canary.20261225T064627Z-v1.1.1

#### ✅ Merged PRs
- [#176616](https://github.com/NousResearch/hermes-agent/pull/176616) fix(desktop): image sends no longer fail with Invalid params (11+ images, BMP)

#### 🐛 New Issues
- [#176318](https://github.com/NousResearch/hermes-agent/issues/176318) [Bug] Auto-title fails 100% on NVIDIA integrate API — reasoning-off param rejected as 422 "content safety screening" (misleading) or 400 unsupported; no retry without reasoning `type/bug` `comp/agent` `P3` `area/sessions` 💬6
- [#176477](https://github.com/NousResearch/hermes-agent/issues/176477) [Bug]: Desktop failed prompts overflow chat pane and hide dismiss controls `type/bug` `P2` `comp/desktop` `desktop/chat` 💬4
- [#176444](https://github.com/NousResearch/hermes-agent/issues/176444) [Bug]: Desktop reports an unclean quit after every normal Linux shutdown/restart or logout `type/bug` `P3` `comp/desktop` `desktop/shell` 💬2
- [#176216](https://github.com/NousResearch/hermes-agent/issues/176216) [Bug]: Desktop: host.composer.submit ignores busy_input_mode and takes the interrupt route while the agent is working `type/bug` `tool/file` `P2` `comp/desktop` 💬2
- [#176582](https://github.com/NousResearch/hermes-agent/issues/176582) [Bug]: Store update stays on Downloading after the package is staged `type/bug` `comp/cli` `P2` `comp/desktop` 💬2
- [#176618](https://github.com/NousResearch/hermes-agent/issues/176618) `/undo` can show a local file path in the chat `type/security` `comp/gateway` `tool/tts` `P3` 💬1
- [#176602](https://github.com/NousResearch/hermes-agent/issues/176602) [Bug]: disk-cleanup's empty-dir sweep removes Hermes runtime dirs (worker-outboxes, pairing, hooks, pending_messages, …) `type/bug` `comp/plugins` `P3` 💬1
- [#176597](https://github.com/NousResearch/hermes-agent/issues/176597) [Bug]: prepare_ahead — a background_review fork's compression can't see the main agent's completed prepared summary (state is per-agent; the session-row save fires on release, an hour late here), so the summary is generated twice `type/perf` `comp/agent` `P2` `area/compression` 💬1
- [#176614](https://github.com/NousResearch/hermes-agent/issues/176614) [Bug]: a prompt.cancel that lands during the drain's FIFO read leaves the rows behind the held head queued until a restart `type/bug` `comp/gateway` `P2` `area/sessions`
- [#176613](https://github.com/NousResearch/hermes-agent/issues/176613) Is a deliver_only webhook route the supported way to receive an inbound "something is waiting" notice? `comp/gateway` `platform/webhook` `P3`
- [#176611](https://github.com/NousResearch/hermes-agent/issues/176611) doctor: no check for wedged sessions - a chat can refuse every new turn forever `type/bug` `comp/gateway` `P2` `area/sessions`
- [#176608](https://github.com/NousResearch/hermes-agent/issues/176608) Web UI: no visibility of queued messages or stuck turns, no way to clear a wedged session `type/bug` `P2` `comp/dashboard` `area/sessions`
- [#176592](https://github.com/NousResearch/hermes-agent/issues/176592) [Feature]: Cron: a positive "dispatch happened" counter that no skip path can write `type/feature` `comp/cron` `P3`

#### 🔒 Closed Issues
- [#161387](https://github.com/NousResearch/hermes-agent/issues/161387) The Webapp accepts more than 10 images and rejects the message on send
- [#140835](https://github.com/NousResearch/hermes-agent/issues/140835) Prepared-image recovery card offers "Restore image draft" but no way to dismiss it
- [#176477](https://github.com/NousResearch/hermes-agent/issues/176477) [Bug]: Desktop failed prompts overflow chat pane and hide dismiss controls
- [#174389](https://github.com/NousResearch/hermes-agent/issues/174389) Desktop: every turn starts on a 429-ing fallback model instead of the session's selected model (fallback notice repeats)
- [#174736](https://github.com/NousResearch/hermes-agent/issues/174736) [Bug]: Desktop file preview destroys non-UTF-8 text on save
- [#175033](https://github.com/NousResearch/hermes-agent/issues/175033) Desktop: reopening a long compacted chat silently drops its oldest messages
- [#175944](https://github.com/NousResearch/hermes-agent/issues/175944) [Bug]: Saving in the built-in file editor changes all Windows line endings (CRLF) to LF
- [#176216](https://github.com/NousResearch/hermes-agent/issues/176216) [Bug]: Desktop: host.composer.submit ignores busy_input_mode and takes the interrupt route while the agent is working
- [#175890](https://github.com/NousResearch/hermes-agent/issues/175890) [Bug]: Desktop: second Enter interrupts the running turn again instead of steering the queued message
- [#175888](https://github.com/NousResearch/hermes-agent/issues/175888) [Bug]: Desktop: after a click on a file chip in the message box, everything you type is lost
- [#175938](https://github.com/NousResearch/hermes-agent/issues/175938) [Bug]: Agents: Instructions can show an old SOUL.md, and Save then overwrites the newer text
- [#174242](https://github.com/NousResearch/hermes-agent/issues/174242) [Bug]: Prompt failed(invalid_params) trying to put a bmp image in the prompt

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,604 · **Open issues:** 14,283 · **Last push:** 8h ago

The vLLM project released version v0.36.0, which includes 1,055 commits from 427 contributors and introduces new models with multimodal support such as Qwen4 MoE and Amazon-FMR Ergo, alongside enhanced efficiency features like fused QK-norm and specialized decoding on various hardware platforms. Significant merged pull requests include a bug fix for KV Offload allowing on_preemption triggers and enhancements to the multimodal processing capabilities for Qwen3-VL. Notably, a concerning new issue has emerged regarding Qwen4-35B-A3B BF16, which reportedly produces incorrect visual understanding, highlighting potential challenges with model performance.

#### 🚀 New Releases
- [v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) v0.36.0

#### ✅ Merged PRs
- [#77839](https://github.com/vllm-project/vllm/pull/77839) [CI][ROCm] Run the ShardQ builder route test on ROCM_AITER_MLA_SPARSE and mirror ShardQ Metadata
- [#76801](https://github.com/vllm-project/vllm/pull/76801) [HYV4][Cleanup] Remove unreachable HPC iHC ops
- [#77820](https://github.com/vllm-project/vllm/pull/77820) [Bugfix][KV Offload] Drain remaining FS completions on failed wait and shutdown
- [#77597](https://github.com/vllm-project/vllm/pull/77597) [KV Offload] Support store_trigger="on_preemption" in TieringOffloadingSpec
- [#77094](https://github.com/vllm-project/vllm/pull/77094) [Bugfix][Kernel] Pass input device index to get_device_attribute in NVFP4 quant kernels
- [#77850](https://github.com/vllm-project/vllm/pull/77850) [Recipe] Add Ling-3.3-flash
- [#76093](https://github.com/vllm-project/vllm/pull/76093) [Feat][Frontend] Refactor watchdog for fault tolerance
- [#75854](https://github.com/vllm-project/vllm/pull/75854) [Bugfix][Multimodal] Preserve Qwen3-VL M-RoPE positions across pruned video chunks
- [#74370](https://github.com/vllm-project/vllm/pull/74370) [KV Offload] Batch manager lookups over ordered key slices
- [#76117](https://github.com/vllm-project/vllm/pull/76117) [Bugfix][ROCm][GLM-5.3-Flash] Keep the FNUZ NaN byte out of the indexer query on gfx942
- [#77379](https://github.com/vllm-project/vllm/pull/77379) [Model] Add Ling 3.3 Flash CSA and MLA DSpark support
- [#77739](https://github.com/vllm-project/vllm/pull/77739) [Metrics][EC] Honor collect_stats across ECCPU and ECTiering scheduler and worker
- [#77611](https://github.com/vllm-project/vllm/pull/77611) [Bugfix][EC Connector] Skip items that bypass the encoder on the producer
- [#74543](https://github.com/vllm-project/vllm/pull/74543) [MM][CG] Support ViT encoder CUDA Graph for LLaVA-NeXT
- [#77809](https://github.com/vllm-project/vllm/pull/77809) [CI][ROCm] Clean up once per file in the Basic Models (Other) unit tests and run them in one command
- [#77815](https://github.com/vllm-project/vllm/pull/77815) [CI/Build] Remove PyPI upload step from release pipeline
- [#77720](https://github.com/vllm-project/vllm/pull/77720) [Perf][KVConnector] Enable forward-anchored sends for hybrid Mamba models
- [#77520](https://github.com/vllm-project/vllm/pull/77520) [Refactor][EC] Move each EC connector into its own subpackage

#### 🐛 New Issues
- [#77892](https://github.com/vllm-project/vllm/issues/77892) [Bug]: deepseek_v4 loses a tool call written as a self-closing `<｜DSML｜invoke name="submit"/>` `tool-calling` `deepseek` 💬5
- [#77749](https://github.com/vllm-project/vllm/issues/77749) [Bug] Qwen4-35B-A3B BF16 produces incorrect visual understanding even on solid-color images, while Transformers works correctly `bug` `qwen` `quantization` 💬4
- [#77796](https://github.com/vllm-project/vllm/issues/77796) [Bug]: [Multimodal] EmbeddingGemma2MultiModalProcessor does not reject num_frames nested inside videos_kwargs `bug` `multi-modality` 💬2
- [#77706](https://github.com/vllm-project/vllm/issues/77706) [Bug]: A potential scheduling risk point `bug` 💬2
- [#77954](https://github.com/vllm-project/vllm/issues/77954) [Bug]: lfm2 tool parser streams the model's repeated tool call as content `tool-calling` 💬1
- [#77878](https://github.com/vllm-project/vllm/issues/77878) [Bug]: `num_speculative_tokens_per_batch_size` with Mamba or short convolution layers does not start (AssertionError in CUDA graph capture) `bug` 💬1
- [#77920](https://github.com/vllm-project/vllm/issues/77920) [Bug]: Rust frontend hy_v3 parser loses the whole tool call when an argument contains `</tool_call:opensource>` `tool-calling` `rust` 💬1
- [#77918](https://github.com/vllm-project/vllm/issues/77918) [Bug]: lfm2 tool parser loses the tool call when an argument contains `<|tool_call_end|>` `tool-calling` 💬1
- [#77916](https://github.com/vllm-project/vllm/issues/77916) [Bug]: Aborting a request that shares a failed synchronous KV load leaves blocks computed from the bad KV in the prefix cache `kv-cache-manager` 💬1
- [#77867](https://github.com/vllm-project/vllm/issues/77867) [Bug]: Speculative decoding with Mamba-2 or short convolution layers: wrong tokens when a prompt of `1 + num_speculative_tokens` tokens runs in the same step `bug` `speculative-decoding` 💬1
- [#77862](https://github.com/vllm-project/vllm/issues/77862) [Bug]: `store_trigger: on_preemption` + `/sleep?mode=keep&reset_connector=false`: KV blocks are offloaded after their GPU memory is released (wrong answers, or a segfault) `bug` 💬1
- [#77880](https://github.com/vllm-project/vllm/issues/77880) [Bug]: CPU weight offloading with Mamba-2 layers (Granite 4, Falcon-H1, Nemotron-H): wrong answers, the layer never gets its convolution weights `bug` 💬1
- [#77819](https://github.com/vllm-project/vllm/issues/77819) [Bug]: ERNIE 4.5 streaming tool parser drops all tool calls when an argument contains </tool_call> `tool-calling` 💬1
- [#77728](https://github.com/vllm-project/vllm/issues/77728) [Bug]: supports_multimodal_inputs flips mid-init, crashing CUDA graph capture with AttributeError 💬1
- [#77733](https://github.com/vllm-project/vllm/issues/77733) [RFC]: Prefix-depth-aware KV cache eviction for UMBP connector `RFC` 💬1
- [#77799](https://github.com/vllm-project/vllm/issues/77799) [Bug]: BitsAndBytes in-flight loader shards k_proj/v_proj by TP when KV heads are replicated (tp_size > num_kv_heads), crashing model load `quantization` 💬1
- [#77767](https://github.com/vllm-project/vllm/issues/77767) [Bug] [Multimodal] moss_transcribe_diarize._get_required_token_id silently resolves missing special tokens to unk_token_id `bug` `multi-modality` 💬1
- [#77740](https://github.com/vllm-project/vllm/issues/77740) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬1
- [#77713](https://github.com/vllm-project/vllm/issues/77713) [Bug]: NemotronParseForConditionalGeneration cannot load with tensor_parallel_size > 1 `bug` `quantization` 💬1
- [#77960](https://github.com/vllm-project/vllm/issues/77960) [Bug]: layerwise reload_weights silently corrupts a fused weight when the checkpoint is missing one component tensor
- [#77957](https://github.com/vllm-project/vllm/issues/77957) [Bug]: Releasing an auxiliary result during a subsequent multi-stream call can corrupt CUDA computations
- [#77947](https://github.com/vllm-project/vllm/issues/77947) [Bug]: k2_horizon tool parser loses every `xml_typed` tool call and many `json` ones `tool-calling`
- [#77946](https://github.com/vllm-project/vllm/issues/77946) [Bug]: Blank answers once an NVFP4 KV cache passes 32 GiB on DGX Spark (XQA decode)
- [#77943](https://github.com/vllm-project/vllm/issues/77943) [Bug]: DSparkSpeculatorConfig ignores sample_from_anchor in dflash_config and skips the conflict check
- [#77942](https://github.com/vllm-project/vllm/issues/77942) [Bug]: 0.36.0 release cannot load official Muse Glimmer 1.5 NVFP4 checkpoint (embed 6656 vs 3328); muse-glimmer-15 image (0.36.0rc1.dev494) can `quantization`
- [#77933](https://github.com/vllm-project/vllm/issues/77933) [Bug][DSv4.1]: LamportMHC all-reduce reads mHC mixes before griddepcontrol.wait (stale read under CUDA graph PDL) `deepseek`
- [#77929](https://github.com/vllm-project/vllm/issues/77929) [Doc]: The reasoning page says DeepSeek R1 has no tool calling, the tool calling page says it has `tool-calling` `deepseek`
- [#77931](https://github.com/vllm-project/vllm/issues/77931) [Bug]: hy_v4 tool parser cuts the argument or loses the call when a string argument contains one of its own markers `tool-calling`
- [#77924](https://github.com/vllm-project/vllm/issues/77924) [Bug]: step3 tool parser drops an argument or the whole call when a string argument contains one of its own markers `tool-calling`
- [#77877](https://github.com/vllm-project/vllm/issues/77877) [Bug]: Pydantic `Path`, `SecretStr` and `bytes` fields get "Unknown format" 400 in structured outputs and forced tool calls `structured-output` `tool-calling`
- [#77876](https://github.com/vllm-project/vllm/issues/77876) [Bug]: `--offload-group-size` with a draft model does not start: "wrap_modules should only be called once" `bug` `speculative-decoding`
- [#77875](https://github.com/vllm-project/vllm/issues/77875) [Bug]: `/abort_requests` on a pooling server: aborted `/score` requests return HTTP 200 with a score of 0.0, and with a multi-vector model the engine dies `bug` `pooling`
- [#77873](https://github.com/vllm-project/vllm/issues/77873) [Bug]: `/score` on a multi-vector model: `/pause`, `/sleep` or `/reset_encoder_cache` during the request kills the engine (late-interaction query cache miss) `bug` `pooling`
- [#77872](https://github.com/vllm-project/vllm/issues/77872) [Bug]: `/v1/load_lora_adapter` while the engine sleeps: the load fails and the engine can never be woken up again `bug`
- [#77869](https://github.com/vllm-project/vllm/issues/77869) [Bug]: KV cache sizing skips mixed prefill/decode warmup, causing OOM with prompt_logprobs
- [#77865](https://github.com/vllm-project/vllm/issues/77865) [Bug]: `--offload-group-size`: reloaded or transferred weights never reach the offloaded layers (wrong answers, no error) `bug`
- [#77864](https://github.com/vllm-project/vllm/issues/77864) [Bug]: One chat request with float32 `image_embeds` stops a server that uses the CPU encoder cache connector (`ECCPUConnector`, `ec_both`) `bug`
- [#77852](https://github.com/vllm-project/vllm/issues/77852) [Bug]: DeepSeek-V4.1 Engram CPU offload stalls during TP=4 startup `deepseek`
- [#77836](https://github.com/vllm-project/vllm/issues/77836) [Bug]: MediaConnector can evict a freshly replaced cache entry using stale metadata
- [#77840](https://github.com/vllm-project/vllm/issues/77840) [Feature]: Move weights to CPU only under GPU memory pressure and restore them when demand falls `feature request`
- [#77752](https://github.com/vllm-project/vllm/issues/77752) [RFC]: Build the draft model's config in one place `RFC` `speculative-decoding` `quantization`
- [#77770](https://github.com/vllm-project/vllm/issues/77770) [Bug]: `--middleware` and CORS lists in a `vllm serve --config` YAML file fail to parse
- [#77786](https://github.com/vllm-project/vllm/issues/77786) [Bug]: Echo-only completions (`max_tokens=0`) report the finish_reason and stop_reason of a token they never return
- [#77779](https://github.com/vllm-project/vllm/issues/77779) [RFC] Target-Aware Draft Attention for Speculative Decoding `RFC` `speculative-decoding` `quantization`
- [#77765](https://github.com/vllm-project/vllm/issues/77765) [Feature]: Support MoE draft models during Elastic EP scaling `speculative-decoding`
- [#77761](https://github.com/vllm-project/vllm/issues/77761) [Bug]: Non-streaming Responses API returns reasoning items with status null, even when max_output_tokens cut them `tool-calling`
- [#77748](https://github.com/vllm-project/vllm/issues/77748) [Bug]: Rust frontend drops the `name` of chat messages, so FunctionGemma rejects every tool result `tool-calling` `rust`
- [#77737](https://github.com/vllm-project/vllm/issues/77737) [Bug]: /classify returns 400 for every request when the checkpoint's id2label values are not strings `bug`
- [#77729](https://github.com/vllm-project/vllm/issues/77729) [Bug]: EngineArgs raises AttributeError with reasoning_parser and a dict reasoning_config `tool-calling`
- [#77722](https://github.com/vllm-project/vllm/issues/77722) [RFC]: Add native 3FS USRBIO ModelLoader (`--load-format 3fs`) for high-bandwidth safetensors loading `quantization`

#### 🔒 Closed Issues
- [#70701](https://github.com/vllm-project/vllm/issues/70701) [Bug]: [Kernel] ExllamaLinearKernel / gptq_gemm: uninitialized shared memory and OOB access on in_features % 32 != 0
- [#71119](https://github.com/vllm-project/vllm/issues/71119) [Bug]: Startup hangs with --enable-eplb + MTP speculative decoding + pipeline parallelism (Qwen3-Next-80B-A3B-Instruct-FP8, no error, ends in 600 s engine-ready timeout)
- [#71521](https://github.com/vllm-project/vllm/issues/71521) [Bug]: `get_device_attribute` in `csrc/cuda_utils_kernels.cu` caches only the first call in a single `static int`, returning stale values for all subsequent `(attribute, device)` queries
- [#70380](https://github.com/vllm-project/vllm/issues/70380) [Bug]: [vllm._custom_ops] shuffle_rows: ignores row stride on non-contiguous input and reads out-of-slice memory
- [#69130](https://github.com/vllm-project/vllm/issues/69130) [Bug]: merge_attn_states reads the wrong token from a head-sliced suffix in Triton and native CUDA
- [#62969](https://github.com/vllm-project/vllm/issues/62969) [Bug]: Video pruning (EVS / VidCom2): M-RoPE positions are wrong for chunks that start inside a Qwen3-VL video placeholder
- [#70904](https://github.com/vllm-project/vllm/issues/70904) [Bug]: [Kernel] fused_qk_norm_rope: sticky cudaErrorInvalidValue on empty batch and misaligned address on offset view
- [#70381](https://github.com/vllm-project/vllm/issues/70381) [Bug]: [vllm._custom_ops] awq_dequantize: ignores row stride on non-contiguous qweight tensor
- [#70379](https://github.com/vllm-project/vllm/issues/70379) [Bug]: [vllm._custom_ops] grouped_topk: silently returns wrong routing weights on non-contiguous scores tensor
- [#70378](https://github.com/vllm-project/vllm/issues/70378) [Bug]: [vllm._custom_ops] rms_norm: cudaErrorMisalignedAddress on non-16B-aligned strided FP16/BF16 input
- [#70376](https://github.com/vllm-project/vllm/issues/70376) [Bug]: [vllm._custom_ops] topk_softmax / topk_sigmoid: overwrites out-of-slice memory and fails on empty batch
- [#70375](https://github.com/vllm-project/vllm/issues/70375) [Bug]: [vllm._custom_ops] reshape_and_cache(_flash): ignores head stride on strided K/V and corrupts KV cache
- [#76115](https://github.com/vllm-project/vllm/issues/76115) [Bug]: GLM-5.3-Flash on gfx942 (MI300X): an indexer query component that rounds to -0 silently drops its head from the pool scores
- [#70903](https://github.com/vllm-project/vllm/issues/70903) [Bug]: [Kernel] reshape_and_cache / reshape_and_cache_flash: leaves sticky cudaErrorInvalidValue on empty slot_mapping
- [#70527](https://github.com/vllm-project/vllm/issues/70527) [Bug]: [Kernel] silu_and_mul / activation kernels: out-of-slice read/write on strided views and SIGFPE on size(-1)==0
- [#70383](https://github.com/vllm-project/vllm/issues/70383) [Bug]: [vllm._custom_ops] hadacore_transform: overwrites out-of-slice memory and fails on empty batch
- [#70382](https://github.com/vllm-project/vllm/issues/70382) [Bug]: [vllm._custom_ops] convert_fp8: overwrites memory outside strided output slice and returns wrong values
- [#70377](https://github.com/vllm-project/vllm/issues/70377) [Bug]: [vllm._custom_ops] top_k_per_row_prefill: overwrites out-of-slice memory and returns wrong indices
- [#76925](https://github.com/vllm-project/vllm/issues/76925) [Bug][Rust Frontend]: `"schema": true` in `response_format` shuts down the whole server

### SGLang (`sgl-project/sglang`)

**Stars:** 40,213 · **Open issues:** 9,504 · **Last push:** <1h ago

On December 26, 2026, there were no new releases for SGLang; however, several significant improvements were made through merged pull requests. Key updates include the addition of int8 key-value cache support for attention mechanisms (#60550) and the optimization of Triton kernels by skipping unused gated-norm statistics (#60278). Notably, fixes were implemented to enhance performance and compatibility, such as using 32-row KV tiles for BF16 sparse attention on NVIDIA hardware (#59477) and ensuring correct grammar queue polling in constrained systems (#61508). Among the new issues, a critical bug was reported regarding tool parser malfunctions when tool names contain a dot (#61614), which may affect broader functionality in tool calls.

#### ✅ Merged PRs
- [#60550](https://github.com/sgl-project/sglang/pull/60550) [Feat] [MLU] attention: Add int8 kv cache support
- [#60278](https://github.com/sgl-project/sglang/pull/60278) [Perf] fla: Skip unused gated-norm statistics in the Triton kernel
- [#60028](https://github.com/sgl-project/sglang/pull/60028) [Perf] [NVIDIA] moe: Add H100 Triton MoE config for DeepSeek-V2-Lite (E=64, N=1408)
- [#59477](https://github.com/sgl-project/sglang/pull/59477) [Fix] [NVIDIA] dsa: Use 32-row KV tiles for BF16 TileLang sparse attention on SM10x above 32 heads
- [#59676](https://github.com/sgl-project/sglang/pull/59676) [Fix] dsa: Avoid tl.constexpr for dynamic runtime strides and token counts in Triton kernels
- [#60182](https://github.com/sgl-project/sglang/pull/60182) [Perf] [NPU] attention: Keep DeepSeek V4.1 replay sequence lengths on device
- [#53405](https://github.com/sgl-project/sglang/pull/53405) [Feat] sampling: Support bounded top-p-only masks and align prefill rows
- [#61699](https://github.com/sgl-project/sglang/pull/61699) [Doc] skills: Tighten rerun-test, write-sglang-test, and unit-test-admission rules
- [#58013](https://github.com/sgl-project/sglang/pull/58013) [Perf] beam_search: Pack device-history beam output as flat bytes over IPC
- [#61508](https://github.com/sgl-project/sglang/pull/61508) [Fix] constrained: Always poll grammar queue at least once per tick
- [#59360](https://github.com/sgl-project/sglang/pull/59360) [Fix] [NPU] tests: Derive the test server port without assuming numeric device IDs
- [#53224](https://github.com/sgl-project/sglang/pull/53224) [Fix] [Ascend] dspark: dspark accept folded into graph on npu
- [#61175](https://github.com/sgl-project/sglang/pull/61175) [Test] [NPU] sparse-kv: Add device-level tests for fused sparse KV offload
- [#61562](https://github.com/sgl-project/sglang/pull/61562) [Fix] spec: Register CLOVER on CudaSRTPlatform and patch test_clover
- [#59786](https://github.com/sgl-project/sglang/pull/59786) [Perf] [AMD] quantization/fp8: Fuse the fp8 quant into the block-scale GEMM for GLM-5.3 and MiniMax-M3.1-Flash decode on gfx942
- [#61591](https://github.com/sgl-project/sglang/pull/61591) [Perf] [SM90] diffusion/vae: Enable Hopper SM90 KL-VAE vectorized conv-bias and wide-head attention fast paths
- [#57437](https://github.com/sgl-project/sglang/pull/57437) [Fix] mem_cache: Reclaim duplicate Mamba host slots after load-back
- [#46823](https://github.com/sgl-project/sglang/pull/46823) [Fix] rust_extensions: Skip the toolchain lock when installed and bound extension loads
- [#61380](https://github.com/sgl-project/sglang/pull/61380) [Fix] dflash: Stop reading the grouped conv flag #60271 removed
- [#58844](https://github.com/sgl-project/sglang/pull/58844) [Refactor] multimodal: Share vision and weight loading across DeepSeek-OCR and Unlimited-OCR
- [#61027](https://github.com/sgl-project/sglang/pull/61027) [Refactor] diffusion: Isolate media upload input, geometry, and Hunyuan3D preprocessing
- [#60502](https://github.com/sgl-project/sglang/pull/60502) [Perf] mistral_large_5: Enable text prefill BCG and Sparse MQA draft-extend CUDA graphs

#### 🐛 New Issues
- [#61614](https://github.com/sgl-project/sglang/issues/61614) [Bug] gpt-oss tool parser calls the wrong tool, or none, when a tool name has a dot 💬4
- [#61689](https://github.com/sgl-project/sglang/issues/61689) [Bug] k2_horizon: tool calls are often lost with `tool_call_format: "json"` 💬2
- [#61703](https://github.com/sgl-project/sglang/issues/61703) [Bug] Releasing an auxiliary result during a subsequent maybe_execute_in_parallel call can corrupt CUDA computations 💬1
- [#61680](https://github.com/sgl-project/sglang/issues/61680) [Bug] k2_horizon reasoning parser: `content` is empty at low and medium reasoning effort 💬1
- [#61629](https://github.com/sgl-project/sglang/issues/61629) [Bug] lfm2: the tool call is lost when a string argument contains `<|tool_call_end|>` 💬1
- [#61394](https://github.com/sgl-project/sglang/issues/61394) [RFC] PP prefill for looped transformers: unroll the loop and split by the work of each layer 💬1
- [#61427](https://github.com/sgl-project/sglang/issues/61427) [Feature] [NPU] Use paged FIA for Whisper self- and cross-attention during eager decode on Ascend 💬1
- [#61707](https://github.com/sgl-project/sglang/issues/61707) [Bug] Split prefill trtllm_mla/flashmla bypasses MLA validation and page-size snap
- [#61705](https://github.com/sgl-project/sglang/issues/61705) [Bug] minimax-m3: tool-call tags inside a string argument cut or drop the call without streaming, streaming is correct
- [#61676](https://github.com/sgl-project/sglang/issues/61676) [Bug] NGRAM with `--speculative-use-rejection-sampling` passes startup, then the first request with temperature > 0 kills the server
- [#61668](https://github.com/sgl-project/sglang/issues/61668) [Bug] zyphra_xml: the tool call is lost when a string argument contains `</function>` or `</zyphra_tool_call>`
- [#61667](https://github.com/sgl-project/sglang/issues/61667) [Bug] Transformers EmbeddingMixin silently collapses pooling_type="MEAN" to PoolingType.LAST
- [#61666](https://github.com/sgl-project/sglang/issues/61666) [Bug] Granite 3.1 ignores config.logits_scaling under model_impl="transformers", inflating next-token log-probability gaps ~8x
- [#61665](https://github.com/sgl-project/sglang/issues/61665) [Bug] Qwen2-Audio omits attention_mask on audio_tower, corrupting embeddings and predictions for clips under 30 s
- [#61657](https://github.com/sgl-project/sglang/issues/61657) [Bug] k2_horizon: the tool call is lost when an argument contains `</ifm|tool_call>`
- [#61649](https://github.com/sgl-project/sglang/issues/61649) [Bug] mimo: `</function>` inside a string argument silently drops the argument, and `</tool_call>` loses the whole call
- [#61643](https://github.com/sgl-project/sglang/issues/61643) [Bug] minimax-m2: `</invoke>` or `</minimax:tool_call>` inside a string argument silently cuts or drops the argument
- [#61623](https://github.com/sgl-project/sglang/issues/61623) [Bug] glm (GLM-4.5/4.6): `</tool_call>` inside a string argument silently drops the argument, and streaming returns invalid JSON
- [#61585](https://github.com/sgl-project/sglang/issues/61585) [Bug] Zero-token prompts can reach scheduler or raise IndexError instead of a 400
- [#61582](https://github.com/sgl-project/sglang/issues/61582) [RFC] Per-Forward Dynamic Expert Migration for SM90 MegaMoE (DeepGEMM + SGLang)
- [#61567](https://github.com/sgl-project/sglang/issues/61567) [Bug] poolside_v1: literal </arg_value> or </tool_call> in a string truncates the value
- [#61486](https://github.com/sgl-project/sglang/issues/61486) [Bug] bot-bump-sglang-version.yml runs scripts/release/bump_sglang_version.py deleted in #21231
- [#61474](https://github.com/sgl-project/sglang/issues/61474) [Bug] n > 1 reports a cold prompt as fully cached in cached_tokens
- [#61471](https://github.com/sgl-project/sglang/issues/61471) [Feature] Avoid eager-decode cliff from default cuda_graph_max_bs_decode=8 on <20 GB GPUs
- [#61462](https://github.com/sgl-project/sglang/issues/61462) [Bug] Streamed chat and completions with n > 1 switch the response id between chunks
- [#61453](https://github.com/sgl-project/sglang/issues/61453) [Bug] NPU diffusion CI loads zero performance baselines: BASELINE_REL_PATH misses the ascend/ directory
- [#61448](https://github.com/sgl-project/sglang/issues/61448) [Bug] [Distributed] WeightUpdater.init_weights_update_group silently overwrites an existing process group handle on duplicate group_name
- [#61445](https://github.com/sgl-project/sglang/issues/61445) [Feature] Warm up sampled EAGLE verification on each worker before serving
- [#61424](https://github.com/sgl-project/sglang/issues/61424) [Feature] Generate a reference table for all Prometheus metrics (184 of 201 are not on the metrics page)
- [#61421](https://github.com/sgl-project/sglang/issues/61421) [Bug] FlexKV layerwise load can evict the cached prefix it extends
- [#61403](https://github.com/sgl-project/sglang/issues/61403) [Bug] Multi-node launcher can omit a pipeline stage or assign ranks beyond the world size
- [#61399](https://github.com/sgl-project/sglang/issues/61399) [Bug] return_hidden_states=True puts a matrix in the per-token list after a request is retracted
- [#61389](https://github.com/sgl-project/sglang/issues/61389) [Bug] sgl-router records prefill load when decode admission rejects the pair
- [#61372](https://github.com/sgl-project/sglang/issues/61372) [Perf] [NPU] dflash: Enable supported Triton helper paths on Ascend NPU

#### 🔒 Closed Issues
- [#19137](https://github.com/sgl-project/sglang/issues/19137) [Roadmap] Apple Device Support (2026 Q2)
- [#51901](https://github.com/sgl-project/sglang/issues/51901) [Bug] Hybrid models at --hybrid-cache-checkpoints-level 2: an identical repeat restores 0 tokens when the previous request's decode crossed a Mamba tracking boundary
- [#37813](https://github.com/sgl-project/sglang/issues/37813) [Tracking] GLM-5.3-Flash on SM120: required fixes, carry status and release qualification
- [#37606](https://github.com/sgl-project/sglang/issues/37606) [Bug] Prefill breakable CUDA graph reuses weak-ref'd break inputs across buckets → wrong greedy output / IMA; e2e validation of #37448
- [#46566](https://github.com/sgl-project/sglang/issues/46566) [Bug] MiMoDetector: string "null" becomes None, invalid booleans become false, and text around tool calls is dropped
- [#52720](https://github.com/sgl-project/sglang/issues/52720) [Bug] Hybrid cache: the second turn of a chat prefills the whole prompt again on Qwen3.5 / Qwen3.8
- [#42935](https://github.com/sgl-project/sglang/issues/42935) MLU CI Reliability Tracking
- [#53584](https://github.com/sgl-project/sglang/issues/53584) [Bug] [sgl_kernel] shuffle_rows / apply_shuffle_mul_sum: ignores stride and overwrites out-of-slice memory
- [#53582](https://github.com/sgl-project/sglang/issues/53582) [Bug] [sgl_kernel] ggml_mul_mat_a8 / ggml_mul_mat_vec_a8: wrong values on non-contiguous activation input
- [#46628](https://github.com/sgl-project/sglang/issues/46628) [Bug] [AMD] Mixtral-8x7B FP8 static-scale checkpoint loses ~10 pt GSM8K on MI300X; crashes with SGLANG_USE_AITER=0
- [#46598](https://github.com/sgl-project/sglang/issues/46598) [Feature] Support reasoning and content continuation through model renderers/encoders
- [#46581](https://github.com/sgl-project/sglang/issues/46581) [Bug] [NPU] PP + NEXTN produces garbled output with NPU Graph enabled on GLM-5.2
- [#46495](https://github.com/sgl-project/sglang/issues/46495) [Bug] KV-full retraction can drop `new_token_ratio` below its floor and loosen admission
- [#54246](https://github.com/sgl-project/sglang/issues/54246) [Bug] [sgl_kernel] fused_add_rmsnorm / rmsnorm: fails on empty batch and misaligned address on offset view
- [#54245](https://github.com/sgl-project/sglang/issues/54245) [Bug] [sgl_kernel] fused_qk_norm_rope: sticky launch error on empty batch and misaligned address on offset view
- [#53583](https://github.com/sgl-project/sglang/issues/53583) [Bug] [sgl_kernel] moe_sum: overwrites memory outside strided output slice and returns wrong values
- [#53579](https://github.com/sgl-project/sglang/issues/53579) [Bug] [sgl_kernel] sgl_per_token_quant_fp8: triggers cudaErrorMisalignedAddress on non-16B-aligned offset view
- [#53578](https://github.com/sgl-project/sglang/issues/53578) [Bug] [sgl_kernel] rotary_embedding: SIGFPE divide-by-zero on empty batch (num_tokens=0)
- [#53577](https://github.com/sgl-project/sglang/issues/53577) [Bug] [sgl_kernel] apply_token_bitmask_inplace_cuda: SIGFPE divide-by-zero when batch or indices is empty
- [#61427](https://github.com/sgl-project/sglang/issues/61427) [Feature] [NPU] Use paged FIA for Whisper self- and cross-attention during eager decode on Ascend
- [#50037](https://github.com/sgl-project/sglang/issues/50037) [Bug] Qwen3.5 long-context prefill can produce NaNs in the CuTe DSL GDN inverse kernel

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,713 · **Open issues:** 3,439 · **Last push:** <1h ago

On December 26, 2026, llama.cpp released versions b13718, b13717, and b13716, with key enhancements including support for kv_rows in GGML_OP_FLASH_ATTN_EXT on SYCL, and dense enablement for online dequantization, which optimizes performance on various architectures. Significant merged pull requests featured optimization for Adreno GPUs in Qwen4 prefill, and the addition of F32 POOL_1D support in OpenCL. Notable new issues reported included potential false sharing in the CPU threadpool affecting the split-KV flash-attention decode path, highlighting areas for performance improvements. Overall, the day reflected a focus on continued enhancements to performance and compatibility across different platforms.

#### 🚀 New Releases
- [b13718](https://github.com/ggml-org/llama.cpp/releases/tag/b13718) b13718
- [b13717](https://github.com/ggml-org/llama.cpp/releases/tag/b13717) b13717
- [b13716](https://github.com/ggml-org/llama.cpp/releases/tag/b13716) b13716
- [b13714](https://github.com/ggml-org/llama.cpp/releases/tag/b13714) b13714
- [b13713](https://github.com/ggml-org/llama.cpp/releases/tag/b13713) b13713
- [b13712](https://github.com/ggml-org/llama.cpp/releases/tag/b13712) b13712
- [b13710](https://github.com/ggml-org/llama.cpp/releases/tag/b13710) b13710
- [b13709](https://github.com/ggml-org/llama.cpp/releases/tag/b13709) b13709

#### ✅ Merged PRs
- [#35355](https://github.com/ggml-org/llama.cpp/pull/35355) sycl: wrap the sequence index in the FA mask scan for shared masks
- [#33487](https://github.com/ggml-org/llama.cpp/pull/33487) sycl: Add kv_rows support for GGML_OP_FLASH_ATTN_EXT on SYCL
- [#32750](https://github.com/ggml-org/llama.cpp/pull/32750) sycl: XMX enablement 4/4 - Dense enablement for on-line dequant
- [#35253](https://github.com/ggml-org/llama.cpp/pull/35253) sycl: pack short rows into one work-group for contiguous CONCAT along dimension 0
- [#35878](https://github.com/ggml-org/llama.cpp/pull/35878) opencl : add F32 POOL_1D support
- [#35464](https://github.com/ggml-org/llama.cpp/pull/35464) opencl: optimization of Qwen4 prefill and narrow-batch matmuls on Adreno GPUs
- [#35710](https://github.com/ggml-org/llama.cpp/pull/35710) vulkan: cast bfloat16_t to float in flash_attn_cm1.comp
- [#35794](https://github.com/ggml-org/llama.cpp/pull/35794) opencl : use subgroups for 128-wide max pooling
- [#31793](https://github.com/ggml-org/llama.cpp/pull/31793) gemma4: keep per-layer input embeddings contiguous
- [#32269](https://github.com/ggml-org/llama.cpp/pull/32269) opencl : add CONV_3D GMEM bin kernel
- [#35708](https://github.com/ggml-org/llama.cpp/pull/35708) sycl : fix local memory size in SOFT_MAX

#### 🐛 New Issues
- [#35870](https://github.com/ggml-org/llama.cpp/issues/35870) Potential false sharing in the CPU threadpool and in the split-KV flash-attention decode path (6 locations, proposed cache-line padding fixes) `enhancement` 💬6
- [#35906](https://github.com/ggml-org/llama.cpp/issues/35906) Feature Request: TQ1_G ternary type and rotated Muse Glimmer projections (Loyal Puli 1.5)
- [#35888](https://github.com/ggml-org/llama.cpp/issues/35888) Eval bug: gguf_init_from_reader: tensor 'blk.0.attn_k_norm.weight' has offset 203154464, expected 203277344 `bug-unconfirmed` 💬1
- [#35886](https://github.com/ggml-org/llama.cpp/issues/35886) Misc. bug: json-schema-to-grammar: a `pattern` with `.`, `[^...]` or a range that contains `"` lets the string run past its closing quote 💬1
- [#35874](https://github.com/ggml-org/llama.cpp/issues/35874) Misc. bug: JSON schema type array causes exponential work in llama-server grammar conversion `bug-unconfirmed` 💬1
- [#35911](https://github.com/ggml-org/llama.cpp/issues/35911) Eval bug: Voxtral Realtime conversion and mistral3 runtime silently drop text_config.sliding_window (8192)
- [#35909](https://github.com/ggml-org/llama.cpp/issues/35909) Misc. bug: /v1/messages stream uses the same content block index twice, clients lose text `bug-unconfirmed`
- [#35891](https://github.com/ggml-org/llama.cpp/issues/35891) Misc. bug: llama-server generates one token when n_predict is 0
- [#35892](https://github.com/ggml-org/llama.cpp/issues/35892) Misc. bug: llama-server generates one token when n_predict is 0
- [#35879](https://github.com/ggml-org/llama.cpp/issues/35879) server : get_reuse rejects the live state for SWA prompts shorter than n_swa
- [#35880](https://github.com/ggml-org/llama.cpp/issues/35880) [Metal] Intel Gen12 (UHD 770 / Tiger Lake+) SIMD16 Q4_K/RMS_NORM output corruption & 12 GB IGC compile stall on macOS
- [#35876](https://github.com/ggml-org/llama.cpp/issues/35876) Eval bug: lfm3 arch hard compute failure (ret = -3) when prefill crosses ~21-22K tokens - backend-independent (CPU and Vulkan), deterministic, threshold moves with batch size
- [#35860](https://github.com/ggml-org/llama.cpp/issues/35860) Misc. bug: Vulkan SILU_BACK and RMS_NORM_BACK give wrong gradients when x is not contiguous `bug-unconfirmed`
- [#35857](https://github.com/ggml-org/llama.cpp/issues/35857) Misc. bug: timing side channel between slots of llama-server with mixture-of-experts models `bug-unconfirmed`
- [#35848](https://github.com/ggml-org/llama.cpp/issues/35848) Vulkan: flash attention device-lost on Intel Gen9.5 (Iris Plus 650) at KV >= ~6k with -ub 512; smaller micro-batches and --flash-attn off are stable `bug-unconfirmed`

#### 🔒 Closed Issues
- [#27922](https://github.com/ggml-org/llama.cpp/issues/27922) Feature Request: Support GLM5.3 (flash)
- [#31510](https://github.com/ggml-org/llama.cpp/issues/31510) SYCL dual Arc Pro B60: --cpu-moe -sm layer stalls with 40,000 MiB MoE cache; 15,000 MiB completes
- [#31678](https://github.com/ggml-org/llama.cpp/issues/31678) Feature Request: SYCL FP16 build for Windows
- [#25833](https://github.com/ggml-org/llama.cpp/issues/25833) Eval bug: b10063cannot run model https://huggingface.co/prism-ml/Ternary-Bonsai-27B-gguf
- [#30649](https://github.com/ggml-org/llama.cpp/issues/30649) vulkan full offload of a 27B TQ1_0 model crashes the Adreno 840 driver inside vkGetDeviceFaultInfoEXT
- [#31033](https://github.com/ggml-org/llama.cpp/issues/31033) Compile bug: SYCL AOT build for mtl-m (Xe-LPG) fails: `dpas.nosrc0` intrinsic not supported, introduced by d81d0d8fb
- [#31129](https://github.com/ggml-org/llama.cpp/issues/31129) Eval bug: OpenVINO backend (GPU, Windows): process memory grows ~35 MB per request and never levels off. Reproduces on b11869
- [#31985](https://github.com/ggml-org/llama.cpp/issues/31985) Eval bug: Dspark not working with spark x2.6 architecture
- [#29874](https://github.com/ggml-org/llama.cpp/issues/29874) Feature Request: gracefully ignore missing/invalid arguments instead of failing the model loading in serve mode
- [#32002](https://github.com/ggml-org/llama.cpp/issues/32002) Misc. bug: Jinja rendering overhead with long tool-call histories and early-exit loops
- [#32037](https://github.com/ggml-org/llama.cpp/issues/32037) build-sanitize.yml: ctest is non-blocking for all three sanitizers (job-level continue-on-error)
- [#32050](https://github.com/ggml-org/llama.cpp/issues/32050) Eval bug: Qwen3-TTS repeated requests produce different audio with Vulkan cooperative matrices on Radeon 8060S
- [#27180](https://github.com/ggml-org/llama.cpp/issues/27180) ggml-openvino: frontend compiled-model cache import loads but cannot compute — exported port names embed pointer-derived hash suffix (map::at on first inference)
- [#27206](https://github.com/ggml-org/llama.cpp/issues/27206) ggml-openvino: hybrid-attention MoE models (qwen35moe, e.g. Ornith 1.0 35B) fail to compute — three defects in split-boundary tensor handling (reshape view-src extra sharing, boundary view/reshape outputs never emitted, shape-blind compiled-model cache)
- [#27205](https://github.com/ggml-org/llama.cpp/issues/27205) ggml-openvino: RESHAPE result that crosses a graph-split boundary is bound with the source tensor's shape → GPU plugin rejects input ("tensor size is not equal to model") on hybrid MoE models (qwen35moe 35B)
- [#35541](https://github.com/ggml-org/llama.cpp/issues/35541) Misc. bug: [SYCL] SOFT_MAX returns wrong values for some row widths, for example 496 and 1000
- [#33765](https://github.com/ggml-org/llama.cpp/issues/33765) Misc. bug: test-backend-ops aborts in Vulkan backend with Mesa 26.0.3
- [#35680](https://github.com/ggml-org/llama.cpp/issues/35680) Compile bug: vulkan-shaders/flash_attn_cm1.comp fails to build
- [#35891](https://github.com/ggml-org/llama.cpp/issues/35891) Misc. bug: llama-server generates one token when n_predict is 0

### Ollama (`ollama/ollama`)

**Stars:** 191,415 · **Open issues:** 5,363 · **Last push:** <1h ago

On December 26, 2026, there were no new releases for Ollama, but several significant updates were merged. Notably, PR #20917 introduced streaming updates to download directly to disk, optimizing user experience. Additionally, PR #20886 addressed memory undercounting in the Ollama process, while PR #20918 accounted for GPU renumbering in llama-server, improving performance. A critical new issue emerged, #20914, highlighting concerns over excessive data consumption by Ollama, which may require attention from the development team. Overall, it was a day focused on enhancements and fixes within the existing framework.

#### ✅ Merged PRs
- [#20886](https://github.com/ollama/ollama/pull/20886) llm: fix memory undercounting in ollama ps
- [#20730](https://github.com/ollama/ollama/pull/20730) test: speed up Go tests in CI
- [#20742](https://github.com/ollama/ollama/pull/20742) server, mlxrunner, cmd: remove unused code and obsolete build steps
- [#20917](https://github.com/ollama/ollama/pull/20917) app/updater: stream the update download to disk
- [#20918](https://github.com/ollama/ollama/pull/20918) llm: account for GPU renumbering in llama-server
- [#20909](https://github.com/ollama/ollama/pull/20909) parsers: handle standalone JSON tool calls from LFM2.5
- [#20897](https://github.com/ollama/ollama/pull/20897) server: split long recordings at extended pauses

#### 🐛 New Issues
- [#20914](https://github.com/ollama/ollama/issues/20914) Ollama Eat So Much Data `bug` 💬3
- [#20912](https://github.com/ollama/ollama/issues/20912) `hf.co` model pulls fail with `http: no Location header in response` after the main blob finishes downloading (repos that include mmproj) 💬2
- [#20905](https://github.com/ollama/ollama/issues/20905) Model download fails with 401 on Windows 10 `bug` 💬1
- [#20898](https://github.com/ollama/ollama/issues/20898) gemma4: a call without braces (`call:python3 script.py args`) fails the request, and clients can't get its text to repair it 💬1
- [#20916](https://github.com/ollama/ollama/issues/20916) Windows tray app buffers entire update installer in RAM (4.5 GB peak) `bug`
- [#20910](https://github.com/ollama/ollama/issues/20910) Feature request: Q4XS (~26 GB) GGUF build of Qwen4
- [#20911](https://github.com/ollama/ollama/issues/20911) Feature request: Q4 GGUF build of DeepSeek v4.1 Flash
- [#20908](https://github.com/ollama/ollama/issues/20908) hf.co/unsloth/Inkling-2-Mini-GGUF pulls return empty 1-token responses due to opening turn tokens in stop list

#### 🔒 Closed Issues
- [#17251](https://github.com/ollama/ollama/issues/17251) Incorrect VRAM usage shown by ollama ps command
- [#19996](https://github.com/ollama/ollama/issues/19996) `ollama ps` / `/api/ps` under-reports model SIZE and shows "100% GPU" for a model that doesn't fit in VRAM (Windows, RTX 5070 Ti)
- [#19204](https://github.com/ollama/ollama/issues/19204) size_vram under-reported when a llama-server buffer size line is split between pipe reads
- [#20916](https://github.com/ollama/ollama/issues/20916) Windows tray app buffers entire update installer in RAM (4.5 GB peak)

### LiteLLM (`BerriAI/litellm`)

**Stars:** 66,074 · **Open issues:** 6,483 · **Last push:** <1h ago

On December 26, 2026, there were no new releases for LiteLLM. The day saw significant activity with several merged pull requests, notably including fixes for caching issues, such as #61731, which ensures that cache headers and logging are preserved during streamed text completions, and #61715, which resolves errors with Claude tool follow-ups returning incorrect status codes. Additionally, the introduction of feature #61732 adds support for a Fireworks HY4.1 Flash serverless row, enhancing the cost map functionalities. Among the new issues, bug #61693 stands out, highlighting a problem with the Admin UI where editing a member's virtual key fails to store settings correctly, despite showing a success message.

#### ✅ Merged PRs
- [#61742](https://github.com/BerriAI/litellm/pull/61742) test(management): match upstream requests to the peer probes admitted before a user's model update reaches it
- [#61733](https://github.com/BerriAI/litellm/pull/61733) fix(gemini): count grounding citation offsets in characters, not UTF-8 bytes
- [#61741](https://github.com/BerriAI/litellm/pull/61741) test(router_rust): build the stream models before a sync chat stream's first output deadline starts
- [#61740](https://github.com/BerriAI/litellm/pull/61740) test(realtime): wait for the sideband's rejoin tasks to finish instead of one second
- [#61738](https://github.com/BerriAI/litellm/pull/61738) fix(proxy): bill what a Responses stream sent before a guardrail refused it
- [#61737](https://github.com/BerriAI/litellm/pull/61737) test(mcp): count only server list reads as catalog reloads
- [#61439](https://github.com/BerriAI/litellm/pull/61439) fix(compression): keep the tool calls compression leaves out, with results the model can read back
- [#61736](https://github.com/BerriAI/litellm/pull/61736) test(guardrails): expect Lakera's 401 to keep its status
- [#61735](https://github.com/BerriAI/litellm/pull/61735) test(mcp): read the integration salt with the rig default in stored account tests
- [#61732](https://github.com/BerriAI/litellm/pull/61732) feat(cost-map): add Fireworks HY4.1 Flash serverless row
- [#61731](https://github.com/BerriAI/litellm/pull/61731) fix(caching): keep cache headers and dropped-stream logging on a cached streamed text completion
- [#61570](https://github.com/BerriAI/litellm/pull/61570) fix(responses): keep LiteLLM-run MCP tools on Claude 4.x from returning 400 when Claude writes text between thinking blocks
- [#61717](https://github.com/BerriAI/litellm/pull/61717) fix(router): keep response-cache hits out of usage-based-routing-v2's tpm
- [#61726](https://github.com/BerriAI/litellm/pull/61726) fix(caching): replay a cached async text completion stream as text completion chunks
- [#61716](https://github.com/BerriAI/litellm/pull/61716) fix(router): stop counting cache hits toward tpm and rpm in usage-based and cost-based routing
- [#61711](https://github.com/BerriAI/litellm/pull/61711) fix(guardrails): fail a timestamped transcription instead of returning an empty transcript when its guardrail scan breaks
- [#61715](https://github.com/BerriAI/litellm/pull/61715) fix(responses): saved Claude tool follow-ups with text between thinking blocks return 200 again on older Claude models
- [#61718](https://github.com/BerriAI/litellm/pull/61718) fix(bedrock): send deployments carrying a copied cost map row to native structured output again
- [#61704](https://github.com/BerriAI/litellm/pull/61704) fix(types): keep supplied choices in streaming TextCompletionResponse
- [#61703](https://github.com/BerriAI/litellm/pull/61703) fix(guardrails): return allowed text unchanged from block_code_execution
- [#61710](https://github.com/BerriAI/litellm/pull/61710) fix(proxy): report only the keys /key/delete actually deleted
- [#61708](https://github.com/BerriAI/litellm/pull/61708) fix(guardrails): scan streamed /v1/responses output in the content filter
- [#61713](https://github.com/BerriAI/litellm/pull/61713) fix(proxy): keep the Agent builder create-key button enabled for SSO admins behind a lagging read replica or experimental UI login
- [#57254](https://github.com/BerriAI/litellm/pull/57254) fix(proxy): count the DeepSeek V4.1 hidden prompt only while the host thinks
- [#61648](https://github.com/BerriAI/litellm/pull/61648) fix(cost-map): rolling model metadata audit (2026-12-25)
- [#61627](https://github.com/BerriAI/litellm/pull/61627) test(azure_ai): cover the deployment base model in Foundry /v1/responses effort checks
- [#61685](https://github.com/BerriAI/litellm/pull/61685) fix(model-info): keep context limits and fast exit when a model server never answers
- [#61687](https://github.com/BerriAI/litellm/pull/61687) fix(proxy): keep audit entries and trace steps when the database fails or changes arrive together
- [#59992](https://github.com/BerriAI/litellm/pull/59992) fix(guardrails): document the usable_only filter on the guardrail list
- [#61621](https://github.com/BerriAI/litellm/pull/61621) fix(spend-logs): keep a continued stream's combined tokens on the collector's spend log row
- [#61684](https://github.com/BerriAI/litellm/pull/61684) fix(azure_storage): keep the later turns when a cold storage sign-in takes longer than the wait
- [#61670](https://github.com/BerriAI/litellm/pull/61670) fix(responses): keep Claude turns that think after text working in web search streams and in file search
- [#61664](https://github.com/BerriAI/litellm/pull/61664) fix(guardrails): answer from a healthy deployment when Lakera rejects the guardrail key
- [#59972](https://github.com/BerriAI/litellm/pull/59972) refactor(ui): use the shared components on agent change request review and proposal
- [#61683](https://github.com/BerriAI/litellm/pull/61683) fix(guardrails): keep Lakera's error body for callbacks that read the response
- [#61561](https://github.com/BerriAI/litellm/pull/61561) fix(sagemaker): close a sync stream's response when it fails mid-generation
- [#61665](https://github.com/BerriAI/litellm/pull/61665) fix(proxy): show retirement alerts and emails for Bedrock deployments that name the region twice
- [#61680](https://github.com/BerriAI/litellm/pull/61680) fix(router): keep the request, tags and anthropic-beta header on silent_model copies of Responses and Messages calls
- [#61662](https://github.com/BerriAI/litellm/pull/61662) fix(proxy): search and memory answer again when a hook renames a tag or adds a dictionary tag
- [#61666](https://github.com/BerriAI/litellm/pull/61666) fix(mcp): log the MCP server that refused a direct tool call when two servers share a name
- [#57921](https://github.com/BerriAI/litellm/pull/57921) feat(mcp): save named accounts on servers and create keys that use them
- [#61672](https://github.com/BerriAI/litellm/pull/61672) fix(proxy): stop serving a deleted pass-through route beside a broken one and keep its settings saveable
- [#61667](https://github.com/BerriAI/litellm/pull/61667) fix(secret-managers): let overlapping chats read Vault and CyberArk secrets at the same time again
- [#61661](https://github.com/BerriAI/litellm/pull/61661) fix(datadog): send no session for refused speech, transcription and rerank calls that sent only a trace id
- [#61656](https://github.com/BerriAI/litellm/pull/61656) fix(decisions): leave a file name in a question as written when it holds an image name
- [#61658](https://github.com/BerriAI/litellm/pull/61658) fix(fal_ai): keep the built-in unit price when a registered Fal price covers only some requests
- [#61660](https://github.com/BerriAI/litellm/pull/61660) fix(proxy): memory saves keep their embedding when custom auth returns a team LiteLLM has no row for
- [#61654](https://github.com/BerriAI/litellm/pull/61654) fix(terraform): stop the first no-refresh run after an upgrade when a model's access groups cannot be read
- [#61657](https://github.com/BerriAI/litellm/pull/61657) fix(mcp): run dashboard tool calls that leave an optional JSON argument untouched
- [#61650](https://github.com/BerriAI/litellm/pull/61650) fix(terraform): keep teammates when removing a team member with an empty email
- [#61315](https://github.com/BerriAI/litellm/pull/61315) fix(proxy): keep spend from before a tag was created off the new tag's budget
- [#61659](https://github.com/BerriAI/litellm/pull/61659) fix(literal_ai): keep sync logs uploading after a failed upload and in forked workers
- [#61651](https://github.com/BerriAI/litellm/pull/61651) fix(bedrock): skip the AWS region lookup on Responses API requests with no web_search to drop
- [#61655](https://github.com/BerriAI/litellm/pull/61655) fix(compression): load the compression callback tests on Python 3.10 and 3.11
- [#61653](https://github.com/BerriAI/litellm/pull/61653) fix(terraform): apply limits added to a litellm_tag that configures its own budget_id
- [#61652](https://github.com/BerriAI/litellm/pull/61652) fix(anthropic): resolve a provider-prefixed advisor model through its alias or wildcard route again
- [#61642](https://github.com/BerriAI/litellm/pull/61642) fix(anthropic): accept follow-ups to Claude turns that think after text through a second proxy, without provider fields and after a cut stream
- [#61639](https://github.com/BerriAI/litellm/pull/61639) fix(proxy): keep JWT callers signed in after bucket config uploads that still turn JWT auth on
- [#61628](https://github.com/BerriAI/litellm/pull/61628) fix(responses): tool follow-ups on Claude 5.6 return 200 again when the request lists a remote MCP tool
- [#61455](https://github.com/BerriAI/litellm/pull/61455) fix(aws): stop one wrong-secret SageMaker or Polly call from breaking later right-secret calls
- [#61632](https://github.com/BerriAI/litellm/pull/61632) fix(roles): let role reviewers approve an MCP submission when a sign-in draft has its name
- [#61625](https://github.com/BerriAI/litellm/pull/61625) fix(proxy): bucket reload uses the file credential without store_model_in_db and retries only the rejected model
- [#61631](https://github.com/BerriAI/litellm/pull/61631) fix(logging): redact the search query in logs when message logging is off
- [#61622](https://github.com/BerriAI/litellm/pull/61622) fix(model_info): charge direct Ollama and Hugging Face price edits and keep wide Hugging Face listings fast
- [#61619](https://github.com/BerriAI/litellm/pull/61619) fix(ui): apply relative nginx paths and accept nginx commands when an operator set server_tokens

#### 🐛 New Issues
- [#61693](https://github.com/BerriAI/litellm/issues/61693) [Bug]: Admin UI: team admin editing a member's virtual key sends no max_budget; save shows success but nothing is stored `domain:ui` `priority:p2` `lift:small` 💬4
- [#61669](https://github.com/BerriAI/litellm/issues/61669) [Feature]: Allow manually regenerating a single virtual key without an enterprise license `priority:p3` `lift:small` `domain:auth` 💬3
- [#61595](https://github.com/BerriAI/litellm/issues/61595) [Bug]: TextCompletionResponse(stream=True) silently discards supplied choices `bug` `llm translation` `domain:sdk` `priority:p2` 💬3
- [#61602](https://github.com/BerriAI/litellm/issues/61602) [Feature] Route around low subscription capacity before a 429, with configurable reserves `domain:routing` `priority:p3` `lift:large` 💬2
- [#61694](https://github.com/BerriAI/litellm/issues/61694) [Bug]: acompletion raises MidStreamFallbackError with stream=True and complete_response=True `bug` `llm translation` `domain:llm-translation` `priority:p2` 💬2
- [#61599](https://github.com/BerriAI/litellm/issues/61599) [Bug]: /key/delete reports keys that do not exist as deleted `priority:p2` `lift:small` `domain:auth` 💬2
- [#61584](https://github.com/BerriAI/litellm/issues/61584) [Bug]: websearch_interception on Bedrock returns an empty answer when a turn reaches max_agentic_loops `llm translation` `domain:llm-translation` `provider:bedrock` `priority:p2` 💬2
- [#61689](https://github.com/BerriAI/litellm/issues/61689) [Bug]: `sambanova` silently drops every image in a message when one of them is not accepted `domain:llm-translation` `priority:p2` `lift:small` 💬1
- [#61673](https://github.com/BerriAI/litellm/issues/61673) [Bug]: content filter guardrail does not scan streamed /v1/responses output `llm translation` `domain:guardrails` `priority:p1` `lift:small` 💬1
- [#61601](https://github.com/BerriAI/litellm/issues/61601) [Bug]: Responses bridge returns a reasoning item with no summary and output_text content parts `llm translation` `domain:llm-translation` `priority:p2` `lift:small` 💬1
- [#61615](https://github.com/BerriAI/litellm/issues/61615) [Feature]: complexity router, a set maximum length for the current ask sent to the classifier `claude code` `domain:routing` `priority:p3` `lift:small`

#### 🔒 Closed Issues
- [#26071](https://github.com/BerriAI/litellm/issues/26071) [Feature]: Support adding skills to private repos with authentication (SSH key for local, GitHub access token for remote/private)
- [#61693](https://github.com/BerriAI/litellm/issues/61693) [Bug]: Admin UI: team admin editing a member's virtual key sends no max_budget; save shows success but nothing is stored
- [#61595](https://github.com/BerriAI/litellm/issues/61595) [Bug]: TextCompletionResponse(stream=True) silently discards supplied choices
- [#57426](https://github.com/BerriAI/litellm/issues/57426) [Bug]: Internal retrieve round in streamed /v1/messages merges two responses' thinking into one message; next turn returns 400
- [#40893](https://github.com/BerriAI/litellm/issues/40893) [Feature]: Web UI management for ChatGPT/Codex subscriptions (OAuth/Device Code), Team/Key assignment, and RBAC delegation
- [#61599](https://github.com/BerriAI/litellm/issues/61599) [Bug]: /key/delete reports keys that do not exist as deleted
- [#61524](https://github.com/BerriAI/litellm/issues/61524) [Bug]: block_code_execution turns \n into a line break in text it allows, breaking JSON
- [#61673](https://github.com/BerriAI/litellm/issues/61673) [Bug]: content filter guardrail does not scan streamed /v1/responses output

### Unsloth (`unslothai/unsloth`)

**Stars:** 85,235 · **Open issues:** 1,180 · **Last push:** <1h ago

On December 26, 2026, Unsloth saw no new releases, yet several important pull requests were merged, enhancing its functionality and performance. Notable changes include the optimization of RoPE and SwiGLU kernels, which reduce CPU time by up to 40%, and significant improvements in model training and export capabilities, such as the Gemma 4 26B now correctly handling mixed texts. Additionally, the Studio saw critical updates to chat and memory features, ensuring models recall previous thoughts during interactions. A particularly significant new issue emerged regarding the llama-server aborting under specific conditions with the Qwen3.8 MTP, garnering immediate attention from the community.

#### ✅ Merged PRs
- [#26756](https://github.com/unslothai/unsloth/pull/26756) Block compile: layers are not compiled again in the backward pass
- [#26764](https://github.com/unslothai/unsloth/pull/26764) RoPE and SwiGLU kernels: repeated launches cost up to 40% less CPU time
- [#26745](https://github.com/unslothai/unsloth/pull/26745) Gemma 4 26B trains on packed rows again: rounding no longer counts as mixed texts
- [#26735](https://github.com/unslothai/unsloth/pull/26735) GGUF export: the loaded model leaves the card faster
- [#26700](https://github.com/unslothai/unsloth/pull/26700) Studio: a restart finds the stored text encoder check again, and Qwen-Image-2.1 and LTX store it at all
- [#26757](https://github.com/unslothai/unsloth/pull/26757) Adafactor trains with FSDP2 CPU offload
- [#26754](https://github.com/unslothai/unsloth/pull/26754) Studio: Chat loads a LoRA trained on FP8, NVFP4 or MXFP4 weights in that format again
- [#26695](https://github.com/unslothai/unsloth/pull/26695) Studio: FLUX.3 klein INT8 pictures are faster on RTX 40 cards with 8 GB
- [#26763](https://github.com/unslothai/unsloth/pull/26763) Compressed exports that cannot run say what works instead
- [#26693](https://github.com/unslothai/unsloth/pull/26693) Studio: models remember what they thought earlier in the chat
- [#26712](https://github.com/unslothai/unsloth/pull/26712) RX 9000 on Linux: new installs get PyTorch for ROCm 7.14, whose matmuls were right in all our tests
- [#26720](https://github.com/unslothai/unsloth/pull/26720) Studio: text training of vision models no longer loads their vision and audio weights
- [#26765](https://github.com/unslothai/unsloth/pull/26765) CI: the new embedding dtype test runs in the Core job, not in the installer job
- [#26607](https://github.com/unslothai/unsloth/pull/26607) Four or more GPUs: expert parallel now works with tensor parallel (ep=N,tp=M)
- [#26747](https://github.com/unslothai/unsloth/pull/26747) Studio: Qwen4 on 12 GB NVIDIA cards without a desktop keeps video memory free in very long prompts
- [#26749](https://github.com/unslothai/unsloth/pull/26749) Studio: opening and closing the side panel no longer rebuilds the closed Run settings
- [#26725](https://github.com/unslothai/unsloth/pull/26725) Studio: kept thoughts cost no message with a small reply limit either, and chats without thoughts are not counted once more
- [#26553](https://github.com/unslothai/unsloth/pull/26553) GRPO with 4-bit models takes less time per step on RTX 30, RTX 50 and the T4
- [#26711](https://github.com/unslothai/unsloth/pull/26711) Studio: PCs with an engine release that was taken back return to the good one
- [#26742](https://github.com/unslothai/unsloth/pull/26742) Radeon: small models train 4 to 9% faster, repeated Triton kernel launches cost half the CPU time
- [#26746](https://github.com/unslothai/unsloth/pull/26746) Studio tests: a test posing as Windows no longer decides for later tests whether torch can compile
- [#26423](https://github.com/unslothai/unsloth/pull/26423) Unsloth Desktop: remove code that nothing runs, one reader for the on / off settings
- [#26750](https://github.com/unslothai/unsloth/pull/26750) NVFP4 and MXFP8 exports keep a light LoRA on the experts of MoE models
- [#26748](https://github.com/unslothai/unsloth/pull/26748) Studio tests: the audio update size tests describe the whole Windows PC
- [#26490](https://github.com/unslothai/unsloth/pull/26490) Studio: picking a downloaded model sends fewer requests to Hugging Face
- [#26376](https://github.com/unslothai/unsloth/pull/26376) Studio: an HTTP download goes back to parallel connections after a short CPU, RAM or network dip
- [#26417](https://github.com/unslothai/unsloth/pull/26417) Studio: list local models faster when there are many GGUF folders
- [#26464](https://github.com/unslothai/unsloth/pull/26464) Studio: scanning a model's own code can no longer stop the server, and code it cannot finish is refused
- [#26377](https://github.com/unslothai/unsloth/pull/26377) Docker: write the notebooks in one pass on the first start
- [#26422](https://github.com/unslothai/unsloth/pull/26422) Unsloth Desktop: attach to a running server without starting the unsloth command again
- [#26694](https://github.com/unslothai/unsloth/pull/26694) Studio: the 4-bit GGUF of FLUX.2 klein 9B multiplies in INT8 on NVIDIA cards
- [#26586](https://github.com/unslothai/unsloth/pull/26586) Studio: do not let an older system ROCm replace our hipBLASLt on RX 9000
- [#25733](https://github.com/unslothai/unsloth/pull/25733) Studio on Mac: gpt-oss, Gemma 3 and hybrid models stop reading the whole chat again every turn
- [#26636](https://github.com/unslothai/unsloth/pull/26636) Gemma 4: the first batch without padding no longer stops training to compile the layers again
- [#26726](https://github.com/unslothai/unsloth/pull/26726) Studio updates replace old packages that have serious security flaws
- [#26734](https://github.com/unslothai/unsloth/pull/26734) evaluate() and predict() wait less for image batches
- [#26704](https://github.com/unslothai/unsloth/pull/26704) Studio: the side panel card no longer takes 190 MB of video memory in the Linux app
- [#26707](https://github.com/unslothai/unsloth/pull/26707) GRPO no longer packs rows that see each other when the embedding is in RAM
- [#26706](https://github.com/unslothai/unsloth/pull/26706) Studio: exporting only the LoRA no longer downloads or loads the base model
- [#26724](https://github.com/unslothai/unsloth/pull/26724) Studio tests: the preserve thinking count follows the auto-compaction rule
- [#26727](https://github.com/unslothai/unsloth/pull/26727) Windows: an update from an older Studio no longer stops at PyYAML
- [#26709](https://github.com/unslothai/unsloth/pull/26709) save_pretrained works on load_in_fp8 models with Transformers 5
- [#26579](https://github.com/unslothai/unsloth/pull/26579) Studio: Inkling 2 (Vulkan) and Gemma-4-26B (ROCm on Linux) read prompts 4 to 9% faster on Strix Halo
- [#26714](https://github.com/unslothai/unsloth/pull/26714) Embedding models: full finetuning with fp16 works on cards without bfloat16 (T4, V100, RTX 20)
- [#26719](https://github.com/unslothai/unsloth/pull/26719) Studio on Windows: helpers that run on the processor no longer get the NVIDIA card
- [#26688](https://github.com/unslothai/unsloth/pull/26688) Studio on Linux: after most updates, MiniMax-H3 video loads about 9 s sooner on a Ryzen AI Max
- [#26696](https://github.com/unslothai/unsloth/pull/26696) Studio on AMD: documents and old chat turns are embedded on the processor 2 to 6 times as fast on Linux
- [#26469](https://github.com/unslothai/unsloth/pull/26469) Studio: the first answer in a very long saved chat no longer waits for the disk at every stored turn
- [#26381](https://github.com/unslothai/unsloth/pull/26381) Studio: repeated tool tags in an answer no longer hold up the server
- [#26374](https://github.com/unslothai/unsloth/pull/26374) Studio: the same call twice in one reply no longer costs a model its tools
- [#26713](https://github.com/unslothai/unsloth/pull/26713) Tests: files that pretend a GPU no longer break the other files of a run
- [#26314](https://github.com/unslothai/unsloth/pull/26314) Studio: long chats with tools try out the next compaction only when a result would be cut
- [#26653](https://github.com/unslothai/unsloth/pull/26653) Gemma 3 4B, 12B and 27B trained from a GGUF file use the right positions
- [#26265](https://github.com/unslothai/unsloth/pull/26265) Studio: a search of the chat no longer finds just the question, or fails on a made-up role
- [#26203](https://github.com/unslothai/unsloth/pull/26203) Studio: long tool chats with Gemma 4 no longer wait on the chat template
- [#26497](https://github.com/unslothai/unsloth/pull/26497) Studio: replies on NVIDIA cards are up to 1.9 times as fast when a container allows only half a CPU core
- [#26655](https://github.com/unslothai/unsloth/pull/26655) Qwen3-VL MoE FP8 repos load with the right expert weights
- [#26722](https://github.com/unslothai/unsloth/pull/26722) Tests: the DoRA float32 check no longer depends on the processor
- [#26710](https://github.com/unslothai/unsloth/pull/26710) Training on small images is no longer slowed down by the background batch thread
- [#26638](https://github.com/unslothai/unsloth/pull/26638) LoRAs trained with load_in_fp8 load on other machines and after a restart
- [#26717](https://github.com/unslothai/unsloth/pull/26717) Test: two token count tests name a chat template
- [#26661](https://github.com/unslothai/unsloth/pull/26661) Muse-Spark NVFP4 loads with its experts kept packed
- [#26458](https://github.com/unslothai/unsloth/pull/26458) Studio: short chats with Inkling 2 answer sooner on NVIDIA cards (Linux)
- [#26708](https://github.com/unslothai/unsloth/pull/26708) LoRA training works again when a 16-bit model does not fit on the GPU
- [#26625](https://github.com/unslothai/unsloth/pull/26625) Pipeline parallel trains with DPO, KTO, ORPO, GRPO and custom losses
- [#26645](https://github.com/unslothai/unsloth/pull/26645) DeepSeek-V4.1 training: batches of other lengths reuse the compiled layers
- [#26621](https://github.com/unslothai/unsloth/pull/26621) FP8 checkpoints made with torchao load per block and train a LoRA
- [#26702](https://github.com/unslothai/unsloth/pull/26702) Studio tests: follow the new settings row and LoRAs on Wan GGUF files (15 red tests on main)
- [#26698](https://github.com/unslothai/unsloth/pull/26698) Core CI: three torchao export tests pass again without torchao
- [#26654](https://github.com/unslothai/unsloth/pull/26654) Gemma 4 E4B from a GGUF file is no longer loaded as a different model
- [#26658](https://github.com/unslothai/unsloth/pull/26658) merge_and_unload keeps a light LoRA on the experts of MoE models
- [#26660](https://github.com/unslothai/unsloth/pull/26660) NVIDIA's NVFP4 MoE models no longer stop in compiled layers after a plain Transformers load
- [#26572](https://github.com/unslothai/unsloth/pull/26572) Too few training rows stop with a message instead of "0 steps" or a bare StopIteration
- [#26550](https://github.com/unslothai/unsloth/pull/26550) Dense GGUF loads: half the data comes back from the card
- [#26610](https://github.com/unslothai/unsloth/pull/26610) Gemma 3 and Gemma 4 load with load_in_fp8 and text_only
- [#26632](https://github.com/unslothai/unsloth/pull/26632) device_map = "balanced" with packed rows: layers are no longer compiled again and again
- [#26657](https://github.com/unslothai/unsloth/pull/26657) Test: two block CUDA graph tests pass where block compile is off (Windows without Triton)
- [#26663](https://github.com/unslothai/unsloth/pull/26663) Studio: MiniMax-H3 video runs with the INT8 model on 16 GB NVIDIA cards in a Linux PC with 32 GB of RAM
- [#26689](https://github.com/unslothai/unsloth/pull/26689) MiniMax-H3-Image on a Windows Ryzen AI Max: a full file cache no longer slows the pictures
- [#26699](https://github.com/unslothai/unsloth/pull/26699) Studio: the file that moves the Qwen defaults loads on Python 3.9 again
- [#26690](https://github.com/unslothai/unsloth/pull/26690) Studio tests: the PDF reader is in the list of processes that end when Studio quits
- [#26681](https://github.com/unslothai/unsloth/pull/26681) Studio: opening the model picker again no longer keeps the closed one in memory
- [#26352](https://github.com/unslothai/unsloth/pull/26352) Studio: Kimi-K2.7-Code and Inkling keep their earlier thoughts, as their chat templates want it
- [#26682](https://github.com/unslothai/unsloth/pull/26682) Studio: a blurred chat wallpaper is smooth in the Linux app instead of blocky
- [#26566](https://github.com/unslothai/unsloth/pull/26566) Studio on a Ryzen AI Max: the first picture after a new install comes 3 to 10 seconds sooner
- [#26687](https://github.com/unslothai/unsloth/pull/26687) Studio tests: a server started again after a lost port counts as one voice model load
- [#26686](https://github.com/unslothai/unsloth/pull/26686) Studio: a run goes on after a long answer that ends in a tool call
- [#26649](https://github.com/unslothai/unsloth/pull/26649) Studio on Windows: MiniMax-H3 videos on a Ryzen AI Max no longer take a third longer after a download
- [#26665](https://github.com/unslothai/unsloth/pull/26665) Studio on a CPU: the first FLUX.2 picture no longer waits for the PyTorch decoder to load
- [#24050](https://github.com/unslothai/unsloth/pull/24050) Use model-specific sampling defaults for Qwen thinking mode
- [#26680](https://github.com/unslothai/unsloth/pull/26680) Studio: a model that keeps searching and finds nothing comes to an end
- [#26641](https://github.com/unslothai/unsloth/pull/26641) Studio on Linux: the first LTX-2.5 clip on a Ryzen AI Max is ready about 11 seconds sooner
- [#26637](https://github.com/unslothai/unsloth/pull/26637) Studio: a model that draws on the processor starts at 512x512, about 3.5 times quicker than 1024x1024
- [#26633](https://github.com/unslothai/unsloth/pull/26633) Studio on Radeon: early kernel builds can no longer block the server during a load
- [#26619](https://github.com/unslothai/unsloth/pull/26619) Studio: pictures made together on a Ryzen AI Max keep the fast attention kernel
- [#26613](https://github.com/unslothai/unsloth/pull/26613) Studio: a LoRA raised above its load strength is no longer cut off on RTX 40 cards
- [#26617](https://github.com/unslothai/unsloth/pull/26617) Studio: with two different NVIDIA cards, more GGUF models and MiniMax-H3 run on the faster one
- [#26646](https://github.com/unslothai/unsloth/pull/26646) Studio on Linux: LTX-2.5 GGUF videos take 13% less time on a Radeon RX 9060 XT 16 GB
- [#26612](https://github.com/unslothai/unsloth/pull/26612) Studio on Linux: a Radeon no longer refuses a video that fits right after memory was freed
- [#24174](https://github.com/unslothai/unsloth/pull/24174) fix(studio): ignore URL queries and fragments when identifying image columns
- [#26662](https://github.com/unslothai/unsloth/pull/26662) Studio tests: fix 37 tests that fail on main on Windows, with the pinned transformers or in offline mode
- [#26600](https://github.com/unslothai/unsloth/pull/26600) Studio on Windows: Krea-2 loads 2 to 11 seconds faster on a Ryzen AI Max
- [#26598](https://github.com/unslothai/unsloth/pull/26598) Studio: LoRAs on Wan GGUF files, including the 4-step pairs for Wan 2.2 A14B
- [#26602](https://github.com/unslothai/unsloth/pull/26602) Studio: Macs decode Wan clips in 16-bit, twice as fast and with a quarter of the memory
- [#26635](https://github.com/unslothai/unsloth/pull/26635) Studio: a graphics card that only works through Vulkan now decodes the picture itself
- [#26647](https://github.com/unslothai/unsloth/pull/26647) Windows: CUDA_VISIBLE_DEVICES = "" trains on the processor, as on Linux, instead of stopping in the optimizer
- [#26656](https://github.com/unslothai/unsloth/pull/26656) Muse-Glimmer-1.5-30B NVFP4 loads and trains
- [#26643](https://github.com/unslothai/unsloth/pull/26643) UNSLOTH_PARALLEL=auto trains packed GGUF MoE models about twice as fast on two 24 GB GPUs
- [#26631](https://github.com/unslothai/unsloth/pull/26631) Loading a second model no longer breaks get_peft_model for the first one
- [#26535](https://github.com/unslothai/unsloth/pull/26535) Studio: a PDF that takes too much time or memory can no longer stop the app
- [#26595](https://github.com/unslothai/unsloth/pull/26595) Merging a LoRA on the experts of FP8 models no longer fails
- [#26629](https://github.com/unslothai/unsloth/pull/26629) Studio: the first MiniMax-H3 video load on an RTX 4070 Super or 4070 Ti Super no longer times its INT8 kernels
- [#26593](https://github.com/unslothai/unsloth/pull/26593) Studio: LTX-2.5 GGUF videos are 12% faster on Linux Ryzen AI Max PCs with 64 GB
- [#26650](https://github.com/unslothai/unsloth/pull/26650) Tests: a ModelOpt NVFP4 model with packed experts is saved in 16 bit
- [#26620](https://github.com/unslothai/unsloth/pull/26620) Windows: the NVIDIA card goes idle when Unsloth is closed during an answer
- [#26648](https://github.com/unslothai/unsloth/pull/26648) Tests: the save and resume test of every trainer takes under 3 minutes, not 10 to 15
- [#26640](https://github.com/unslothai/unsloth/pull/26640) Studio starts again on Python 3.10
- [#26628](https://github.com/unslothai/unsloth/pull/26628) load_in_fp8 models save as 16-bit, GGUF and torchao after merge_and_unload()
- [#26630](https://github.com/unslothai/unsloth/pull/26630) CI: the GRPO vision test no longer leaves a second copy of the zoo module
- [#26596](https://github.com/unslothai/unsloth/pull/26596) DoRA on 4-bit weights no longer trains with NaN when block CUDA graphs are on
- [#26601](https://github.com/unslothai/unsloth/pull/26601) Merge a LoRA into 4-bit for Gemma 3, Qwen2.5-VL and other dynamic 4-bit vision models on Transformers 5
- [#26474](https://github.com/unslothai/unsloth/pull/26474) Studio refactor: one copy of repeated settings, secret and provider code
- [#26575](https://github.com/unslothai/unsloth/pull/26575) Studio: FLUX.2 klein makes 1536 and 2048 px pictures on Windows Ryzen AI PCs with 32 GB
- [#26444](https://github.com/unslothai/unsloth/pull/26444) unsloth chat: a reply taller than the window is printed once, not once per redraw
- [#26618](https://github.com/unslothai/unsloth/pull/26618) Studio: opening a project no longer downloads every chat in it
- [#26615](https://github.com/unslothai/unsloth/pull/26615) MLX: resetting the peak memory no longer forgets the memory in use
- [#26605](https://github.com/unslothai/unsloth/pull/26605) DoRA trains on models loaded with load_in_fp8
- [#26592](https://github.com/unslothai/unsloth/pull/26592) A missing torchao stops at once and names the install command
- [#26582](https://github.com/unslothai/unsloth/pull/26582) Context parallel trains Qwen4, Qwen3.8, NemoChonk and DeepSeek-V4.1
- [#26634](https://github.com/unslothai/unsloth/pull/26634) CI: the batch prefetch test no longer depends on the speed of the machine
- [#26627](https://github.com/unslothai/unsloth/pull/26627) Studio: Qwen4 on 12 GB NVIDIA cards keeps video memory free in very long prompts
- [#26502](https://github.com/unslothai/unsloth/pull/26502) Studio: browsing models asks Hugging Face less often
- [#26624](https://github.com/unslothai/unsloth/pull/26624) Studio on Apple Silicon installs Pillow 13
- [#26623](https://github.com/unslothai/unsloth/pull/26623) Tests: the CPU checkpoint tests also run on Windows, macOS and without triton
- [#26626](https://github.com/unslothai/unsloth/pull/26626) CI: the video refusal test ignores an owed garbage collection (follow-up to #26576)
- [#26594](https://github.com/unslothai/unsloth/pull/26594) Studio: typing an image prompt no longer redraws the hidden Train panel
- [#26609](https://github.com/unslothai/unsloth/pull/26609) CI: list the card table #26434 added, with its measurement
- [#26622](https://github.com/unslothai/unsloth/pull/26622) CI: run the offload gloo test of #26569 in one shard only
- [#26551](https://github.com/unslothai/unsloth/pull/26551) Studio: with two different graphics cards, the Images and Video lists judge each model by the card it loads on
- [#26548](https://github.com/unslothai/unsloth/pull/26548) Studio: scrolling the chat list and switching pages cost less, as closed menus are no longer built
- [#26603](https://github.com/unslothai/unsloth/pull/26603) Training on the CPU: DPO, GRPO and other runs save again after a later Unsloth import
- [#26616](https://github.com/unslothai/unsloth/pull/26616) Models with NVFP4 or MXFP8 experts save as a 16-bit model that vLLM can read
- [#26588](https://github.com/unslothai/unsloth/pull/26588) NVIDIA's DeepSeek-V4-Flash and V4.1-Flash NVFP4 repos load with their own experts
- [#26604](https://github.com/unslothai/unsloth/pull/26604) Studio: typing and sliders in settings, Images, Tasks and the API page cost up to 40 % less
- [#26435](https://github.com/unslothai/unsloth/pull/26435) Studio: opening Chat no longer loads the image and video engines when none was used
- [#26573](https://github.com/unslothai/unsloth/pull/26573) Studio: the Linux app no longer freezes on its splash screen while a letter icon waits for a font
- [#26606](https://github.com/unslothai/unsloth/pull/26606) CI: fix two tests that broke with #26517 and #26492
- [#26447](https://github.com/unslothai/unsloth/pull/26447) unsloth chat: a model the running server already has loaded opens at once, without asking the Hub
- [#26608](https://github.com/unslothai/unsloth/pull/26608) Studio on Windows: closing the window of `unsloth studio` runs the shutdown cleanup
- [#26570](https://github.com/unslothai/unsloth/pull/26570) Tensor parallel: generate works when the whole model does not fit, with offload_layers
- [#26438](https://github.com/unslothai/unsloth/pull/26438) Studio: replies stop for a much shorter time when Python cleans up its memory
- [#26597](https://github.com/unslothai/unsloth/pull/26597) GRPO and RLOO show each row's tools on TRL 0.24 to 0.28 too
- [#26589](https://github.com/unslothai/unsloth/pull/26589) DeepSeek-V4.1: get_peft_model says how much memory LoRA on the experts needs
- [#26599](https://github.com/unslothai/unsloth/pull/26599) Tests: follow the loader's new adapter and kernel calls (23 red tests on main)
- [#26576](https://github.com/unslothai/unsloth/pull/26576) Studio tests: five thread-counting tests ignore threads of other work
- [#26569](https://github.com/unslothai/unsloth/pull/26569) Gemma 3n on several GPUs (DDP) and Gemma 4 E2B over pipeline stages no longer stop in the first step
- [#26538](https://github.com/unslothai/unsloth/pull/26538) Studio: the first 16-bit Wan 2.2 A14B clip on a Ryzen AI Max under Linux no longer ends with an error
- [#26555](https://github.com/unslothai/unsloth/pull/26555) Radeon: Gemma 4 and other FastModel models generate faster in GRPO, up to 3 times with GGUF
- [#26556](https://github.com/unslothai/unsloth/pull/26556) torch 2.7 to 2.9: no CheckpointError when a model runs twice before the backward pass
- [#26585](https://github.com/unslothai/unsloth/pull/26585) Nemotron-3.5-Super-VL NVFP4 repos load instead of stopping with an error
- [#26587](https://github.com/unslothai/unsloth/pull/26587) CI: the timing scan reads a deadline as the seconds it allows
- [#26578](https://github.com/unslothai/unsloth/pull/26578) Studio: GRPO and DPO are offered for vision models such as Qwen3.5 and Gemma 4
- [#26439](https://github.com/unslothai/unsloth/pull/26439) Studio: a saved chat run no longer sends the whole conversation back to the browser
- [#26558](https://github.com/unslothai/unsloth/pull/26558) Multi-GPU training stays fast after a generate() in the middle of the run
- [#26544](https://github.com/unslothai/unsloth/pull/26544) Studio: opening a model picker takes up to 30 % less work
- [#26581](https://github.com/unslothai/unsloth/pull/26581) Inkling 2: merged exports use the GPU to unpack and merge the experts
- [#24933](https://github.com/unslothai/unsloth/pull/24933) ROCm: run refused-arch math SDPA in row chunks so gfx1200 long-context training fits
- [#26567](https://github.com/unslothai/unsloth/pull/26567) Long Laya decision runs crash on Transformers 4 with KeyError 'unsloth_decision_sdpa'
- [#26577](https://github.com/unslothai/unsloth/pull/26577) SFT predict() uses mixed precision after training, and trainers no longer skip later patches
- [#26590](https://github.com/unslothai/unsloth/pull/26590) Studio: a question in other words finds the earlier turn of a compacted chat
- [#26560](https://github.com/unslothai/unsloth/pull/26560) Context parallel: the faster int8 LoRA base, as on one GPU
- [#26583](https://github.com/unslothai/unsloth/pull/26583) Test: names imported between unsloth and unsloth_zoo exist on both sides
- [#26571](https://github.com/unslothai/unsloth/pull/26571) Studio: models that keep their earlier thoughts get them over /v1/messages too
- [#26489](https://github.com/unslothai/unsloth/pull/26489) Unsloth starts 1 to 2 seconds faster: TRL trainers are built when you ask for them
- [#26512](https://github.com/unslothai/unsloth/pull/26512) Studio on Linux: Inkling 2 reads prompts 1.6 to 2.9x faster on Strix Halo and R9700
- [#26515](https://github.com/unslothai/unsloth/pull/26515) Studio: Macs hear before the download that a video model is too large
- [#26521](https://github.com/unslothai/unsloth/pull/26521) Expert LoRAs of Llama 4, Granite SWA MoE, MiniMax-M3, Step-3.7, Hy4, Muse Spark and Phi MoE export as GGUF
- [#26574](https://github.com/unslothai/unsloth/pull/26574) GRPO with 4-bit models takes about 30% less time per step on a T4 with 16 and 32 answers
- [#26415](https://github.com/unslothai/unsloth/pull/26415) Studio: remove about 3,830 lines of interface files and functions that nothing uses
- [#26568](https://github.com/unslothai/unsloth/pull/26568) Nemotron-3 NVFP4 repos load their real experts, and repos that mix NVFP4 with FP8 load
- [#26561](https://github.com/unslothai/unsloth/pull/26561) Studio: llama-server no longer crashes on a Radeon card when a hipBLASLt folder is set for PyTorch
- [#26559](https://github.com/unslothai/unsloth/pull/26559) Chat data with tool calls: gpt-oss and Llama 3 get every call, not only the first
- [#26510](https://github.com/unslothai/unsloth/pull/26510) Studio on Linux: LTX-2.5 GGUF videos are 10% faster on a Ryzen AI Max
- [#26564](https://github.com/unslothai/unsloth/pull/26564) CPU: training on several processes resumes with Transformers 4.x
- [#26397](https://github.com/unslothai/unsloth/pull/26397) Studio: typing and clicking in the Library's Chats and on the Speak and Music pages no longer redraws every row
- [#26546](https://github.com/unslothai/unsloth/pull/26546) Studio: the page does half the work while an image is made, and less for a video
- [#26495](https://github.com/unslothai/unsloth/pull/26495) NemoChonk trains faster: the work between the matrix products runs as fused kernels
- [#26429](https://github.com/unslothai/unsloth/pull/26429) Studio: adding hundreds of files at once now indexes all of them, scans included
- [#26500](https://github.com/unslothai/unsloth/pull/26500) load_in_fp8 models trained with LoRA use the faster INT8 base when Unsloth converted them
- [#26557](https://github.com/unslothai/unsloth/pull/26557) RTX 50 cards: training runs start 9 to 17 seconds sooner
- [#26563](https://github.com/unslothai/unsloth/pull/26563) Gemma 4 26B-A4B int4 (AWQ) repos load their real experts instead of random ones
- [#26552](https://github.com/unslothai/unsloth/pull/26552) GRPO with Ministral 3, Qwen3-VL and Muse Glimmer reads a prompt once for all of its answers
- [#26523](https://github.com/unslothai/unsloth/pull/26523) Studio: Qwen3.5-9B and 4B read long prompts 3 to 6% faster on one NVIDIA card
- [#26562](https://github.com/unslothai/unsloth/pull/26562) README: without a GPU the install command gave Unsloth 2024.8
- [#26492](https://github.com/unslothai/unsloth/pull/26492) Loading a model or a LoRA asks the Hub once per repo instead of 5 to 30 times
- [#26505](https://github.com/unslothai/unsloth/pull/26505) Ministral 3, Qwen3-VL and other vision models: text training no longer computes padding, and packing = True works
- [#26542](https://github.com/unslothai/unsloth/pull/26542) Gemma 4 26B-A4B FP8 repos load their real experts instead of random ones
- [#26517](https://github.com/unslothai/unsloth/pull/26517) Studio: a killed training run no longer leaves its encoded audio on disk
- [#26483](https://github.com/unslothai/unsloth/pull/26483) FastLanguageModel on packed GGUF: small LoRA updates are no longer lost to rounding
- [#26431](https://github.com/unslothai/unsloth/pull/26431) Studio: typing keeps working while an attached PDF is read
- [#26494](https://github.com/unslothai/unsloth/pull/26494) Gradient checkpointing: NemoChonk keeps the layers that fit in free GPU memory
- [#26549](https://github.com/unslothai/unsloth/pull/26549) GRPO / RLOO: a reference model kept in RAM gets there in one copy
- [#26482](https://github.com/unslothai/unsloth/pull/26482) Studio: Qwen-Image-2.1 edits with several pictures are not refused for system memory they do not need
- [#26491](https://github.com/unslothai/unsloth/pull/26491) Studio: MiniMax-H3 video switches a LoRA off and on without loading the model again
- [#26405](https://github.com/unslothai/unsloth/pull/26405) Studio: the last footnote and HTML table rows of a streamed reply are no longer cut off
- [#26525](https://github.com/unslothai/unsloth/pull/26525) Studio: the holiday themes use up to 240 MB less graphics memory
- [#26543](https://github.com/unslothai/unsloth/pull/26543) Training Nemotron-3 NVFP4 repos no longer crashes at the first Mamba layer
- [#26476](https://github.com/unslothai/unsloth/pull/26476) generate no longer fails when the inputs were not moved to the GPU (Llama, Qwen3 and other text models)
- [#26540](https://github.com/unslothai/unsloth/pull/26540) Studio: without a graphics card the image list starts with the quickest models
- [#26533](https://github.com/unslothai/unsloth/pull/26533) Linux without gcc: Unsloth builds its GPU kernels with ziglang when it is installed
- [#26530](https://github.com/unslothai/unsloth/pull/26530) Studio appearance gate: measure only after the syntax warm-up has ended
- [#26528](https://github.com/unslothai/unsloth/pull/26528) Test: every name imported between Unsloth modules exists
- [#26509](https://github.com/unslothai/unsloth/pull/26509) Loads that leave weights of the model random stop or warn on Transformers 5 too
- [#26541](https://github.com/unslothai/unsloth/pull/26541) Studio tests: GPU picker stand-ins accept what the load route passes
- [#26539](https://github.com/unslothai/unsloth/pull/26539) CI: run the pywin32 stand-in tests where their files are readable, and give llama backend tests a full host
- [#26501](https://github.com/unslothai/unsloth/pull/26501) Studio: image and video models that run on your card are no longer greyed out as "Does not fit"
- [#26526](https://github.com/unslothai/unsloth/pull/26526) Studio: a model that repeats almost the same call no longer goes on without end
- [#26434](https://github.com/unslothai/unsloth/pull/26434) Studio: a LoRA costs FLUX.3 klein INT8 pictures 6 to 8% instead of 34% on RTX 40 cards
- [#26484](https://github.com/unslothai/unsloth/pull/26484) Models loaded in 8-bit can be saved again
- [#26072](https://github.com/unslothai/unsloth/pull/26072) Studio refactor: read Word files in chat with the backend parser
- [#26437](https://github.com/unslothai/unsloth/pull/26437) Studio: streaming a reply takes about a quarter less CPU per token on the server
- [#26503](https://github.com/unslothai/unsloth/pull/26503) A trained LoRA merged into a 4-bit model can be called directly
- [#26519](https://github.com/unslothai/unsloth/pull/26519) Context parallel tests and scripts start again on the CPU
- [#26372](https://github.com/unslothai/unsloth/pull/26372) Packed GGUF training: the faster int8 base is used on smaller cards
- [#26529](https://github.com/unslothai/unsloth/pull/26529) Dependabot list: main sends it once a day, so merges no longer cancel it
- [#26508](https://github.com/unslothai/unsloth/pull/26508) Tests: four checks on main follow the launch table, trainer marking, export cancel and NPP changes
- [#26109](https://github.com/unslothai/unsloth/pull/26109) Studio: answer about the right line of an attached file
- [#26433](https://github.com/unslothai/unsloth/pull/26433) CPU training with FSDP2: packed MoE rows no longer train on their padding
- [#26473](https://github.com/unslothai/unsloth/pull/26473) NemoChonk: generate records its decode steps as CUDA graphs
- [#26531](https://github.com/unslothai/unsloth/pull/26531) Studio tests: the archive probe tests pass on Windows and macOS too
- [#26516](https://github.com/unslothai/unsloth/pull/26516) Studio: browser use shows the message it wants to send before you allow it
- [#26527](https://github.com/unslothai/unsloth/pull/26527) CI: a change to tests/pp_gloo_train.py starts the distributed tests
- [#26460](https://github.com/unslothai/unsloth/pull/26460) Studio: Ryzen AI Max PCs with 128 GB are offered the full LTX-2.5, closer to 16-bit than the GGUF
- [#26419](https://github.com/unslothai/unsloth/pull/26419) Studio: measure the loudness of an audio take about three times faster
- [#26496](https://github.com/unslothai/unsloth/pull/26496) Inkling 2: merged exports with an expert LoRA take about half the time
- [#26453](https://github.com/unslothai/unsloth/pull/26453) Studio: repeated text in a command, report or reply no longer blocks the server while it is checked
- [#26524](https://github.com/unslothai/unsloth/pull/26524) Studio tests: connector element limit check no longer reads kept text
- [#26522](https://github.com/unslothai/unsloth/pull/26522) Dependabot list: Studio no longer installs nvidia-npp, so its test passes again
- [#26392](https://github.com/unslothai/unsloth/pull/26392) Studio: a chat reopened during a fast reply keeps up with the model
- [#26445](https://github.com/unslothai/unsloth/pull/26445) Studio: MiniMax-H3 video with a LoRA loads on Linux PCs with 32 GB of RAM
- [#26511](https://github.com/unslothai/unsloth/pull/26511) Studio frontend tests: follow the speech status, sandbox and temporary chat changes
- [#26436](https://github.com/unslothai/unsloth/pull/26436) RTX 40 cards: GRPO with 4-bit models takes up to 46% less time per step
- [#26070](https://github.com/unslothai/unsloth/pull/26070) Studio refactor: read RTF, ODT and ODS files with one set of parsers
- [#26426](https://github.com/unslothai/unsloth/pull/26426) Studio: syncing a linked folder after many files changed is 5 to 8 times faster in a large knowledge base
- [#26498](https://github.com/unslothai/unsloth/pull/26498) Linux without a C compiler: the warning says what it costs and names the command that fixes it
- [#26472](https://github.com/unslothai/unsloth/pull/26472) Studio: a large old chat database is shrunk only while the chats are unused
- [#26406](https://github.com/unslothai/unsloth/pull/26406) Studio: Automatic puts image and video models on the faster of two different NVIDIA cards
- [#26391](https://github.com/unslothai/unsloth/pull/26391) Studio: a regex such as [^a-z] in code no longer slows the reply, and streamed footnotes show their whole text
- [#26504](https://github.com/unslothai/unsloth/pull/26504) Test that nothing holds a deleted model after SFT, DPO and GRPO
- [#26507](https://github.com/unslothai/unsloth/pull/26507) save_pretrained_torchao works on a merged and unloaded 4-bit or 8-bit model
- [#26427](https://github.com/unslothai/unsloth/pull/26427) Studio: no click in clips whose sound was made in 16 bits, and Python in a chat keeps the ROCm safety settings
- [#26226](https://github.com/unslothai/unsloth/pull/26226) Studio: Deep research answers in the language the question was asked in
- [#26493](https://github.com/unslothai/unsloth/pull/26493) Studio on Linux ARM64: update the CPU build of llama.cpp and say why the NVIDIA card is not used
- [#26413](https://github.com/unslothai/unsloth/pull/26413) Tensor parallel: UNSLOTH_BLOCK_CUDAGRAPHS=1 no longer stops training in the optimizer step
- [#26499](https://github.com/unslothai/unsloth/pull/26499) Studio: when Windows blocks Triton, the message says to set Precision to Auto and how to get the signed helper, and an update adds a missing helper
- [#26407](https://github.com/unslothai/unsloth/pull/26407) Context parallel trains DPO and GRPO on Gemma 4 and Muse-Glimmer
- [#26202](https://github.com/unslothai/unsloth/pull/26202) Studio: a cut edit that goes round in a circle leaves no draft
- [#26106](https://github.com/unslothai/unsloth/pull/26106) Studio: send column names with table rows found in a knowledge base
- [#26315](https://github.com/unslothai/unsloth/pull/26315) Studio: chat search reads only the chats that changed since it was last opened
- [#26470](https://github.com/unslothai/unsloth/pull/26470) DeepSeek-V4.1 writes answers 3 to 8 times faster, in generate and in GRPO
- [#26066](https://github.com/unslothai/unsloth/pull/26066) Studio refactor: read llama-server flags back in one place
- [#26075](https://github.com/unslothai/unsloth/pull/26075) Studio: let the default model see an attached photo
- [#26379](https://github.com/unslothai/unsloth/pull/26379) Tokenizer utils: remove the old SFT trainer patch and two templates that nothing calls
- [#26217](https://github.com/unslothai/unsloth/pull/26217) feat(studio): keep chat context when switching MLX chat models
- [#26323](https://github.com/unslothai/unsloth/pull/26323) Studio: the Library looks up chats without a folder in one step
- [#26207](https://github.com/unslothai/unsloth/pull/26207) Studio: keep a Compare's system prompt and settings in that Compare
- [#26382](https://github.com/unslothai/unsloth/pull/26382) Studio: Ryzen AI PCs with 64 GB under Linux load LTX-2.5, LTX-2.3 and more video models
- [#26485](https://github.com/unslothai/unsloth/pull/26485) load_in_fp8 = "block" trains in the same kernels as an FP8 repository
- [#26430](https://github.com/unslothai/unsloth/pull/26430) Studio: count the writing speed of every engine like llama.cpp does
- [#26456](https://github.com/unslothai/unsloth/pull/26456) UNSLOTH_PARALLEL=auto trains Gemma 4 and Qwen4 MoE models with expert parallel on two GPUs
- [#26475](https://github.com/unslothai/unsloth/pull/26475) Keep the running model when the picked local model was deleted, accept --temp, quieter OCR log
- [#26455](https://github.com/unslothai/unsloth/pull/26455) Studio on Windows: with a Radeon, replies stay fast while other chats are open
- [#26424](https://github.com/unslothai/unsloth/pull/26424) FastModel: models that load on flash attention replay CUDA graphs while generating
- [#26378](https://github.com/unslothai/unsloth/pull/26378) Chat templates: keep one copy of the Gemma 4 thinking template and the gpt-oss Ollama template
- [#26466](https://github.com/unslothai/unsloth/pull/26466) Context parallel: faster steps, checkpointing keeps the layers that fit
- [#26479](https://github.com/unslothai/unsloth/pull/26479) Training again in one notebook no longer keeps the deleted model's embedding table on the GPU
- [#26443](https://github.com/unslothai/unsloth/pull/26443) Studio: a small document can no longer unpack into gigabytes of memory
- [#26480](https://github.com/unslothai/unsloth/pull/26480) Merged saves of an unloaded 4-bit or 8-bit model write 16-bit weights
- [#26400](https://github.com/unslothai/unsloth/pull/26400) FSDP2: merged exports of a LoRA no longer copy the base model to the first card's process
- [#26481](https://github.com/unslothai/unsloth/pull/26481) Studio: browser clicks by x and y land where Qwen and other grid models point
- [#26411](https://github.com/unslothai/unsloth/pull/26411) Studio: image LoRA training starts without the text encoders when every caption is already cached
- [#26320](https://github.com/unslothai/unsloth/pull/26320) Studio: stop typing in a side chat from writing out its photos on every key
- [#26478](https://github.com/unslothai/unsloth/pull/26478) Studio: name the package when an engine is rejected for a missing libgomp
- [#26477](https://github.com/unslothai/unsloth/pull/26477) Studio: queued LoRA jobs train together on a full card and on GGUF models
- [#26355](https://github.com/unslothai/unsloth/pull/26355) Studio: dataset searches, model browsing and the Train picker ask the Hub only for the rows they read first
- [#26471](https://github.com/unslothai/unsloth/pull/26471) Studio: fade the chat out under its title
- [#26359](https://github.com/unslothai/unsloth/pull/26359) Studio: the Audio page is ready sooner the first time it is opened
- [#26463](https://github.com/unslothai/unsloth/pull/26463) Torch-free dataset tests: load the folder as a package instead of rewriting its imports
- [#26454](https://github.com/unslothai/unsloth/pull/26454) Studio: replies with many repeated quote, diagram or backtick markers no longer freeze the page
- [#26420](https://github.com/unslothai/unsloth/pull/26420) Studio: browser use asks for each risky button, sees more of a page and stops clicking the wrong row
- [#26452](https://github.com/unslothai/unsloth/pull/26452) offload_layers: generate is fast again when the input ids are left in RAM
- [#26442](https://github.com/unslothai/unsloth/pull/26442) Studio updates also remove nvidia-npp and pywin32
- [#26457](https://github.com/unslothai/unsloth/pull/26457) Row lengths of tokenized datasets come from the stored offsets: group_by_length no longer reads every row
- [#26399](https://github.com/unslothai/unsloth/pull/26399) Radeon: training a model loaded from a GGUF takes 12 to 13% less time per step
- [#26373](https://github.com/unslothai/unsloth/pull/26373) Studio: CUDA llama.cpp for Linux ARM64 installs without a CUDA 13 runtime
- [#26345](https://github.com/unslothai/unsloth/pull/26345) Studio: ask a custom connection's server its questions at once before a chat
- [#26398](https://github.com/unslothai/unsloth/pull/26398) Unpacked GGUF models load faster: weights are decoded in large pieces, on the card where there is one
- [#26459](https://github.com/unslothai/unsloth/pull/26459) Inkling 2: merged export with an expert LoRA no longer copies the whole LoRA for every 8 experts
- [#26366](https://github.com/unslothai/unsloth/pull/26366) Studio: cancelling an export no longer leaves a full copy of the model on disk
- [#26033](https://github.com/unslothai/unsloth/pull/26033) Text diffusion: every evaluation scores the same noise
- [#26446](https://github.com/unslothai/unsloth/pull/26446) Studio tests: record the faster tool tag scan in the refactor guard baseline
- [#26275](https://github.com/unslothai/unsloth/pull/26275) Studio: deleting a model in Settings measures only the model caches again
- [#26262](https://github.com/unslothai/unsloth/pull/26262) Studio: the first dictation and /v1/models no longer import Transformers when nothing needs it
- [#26467](https://github.com/unslothai/unsloth/pull/26467) Studio tests: the stopped reply test loads inference through the shared unsloth stub
- [#26395](https://github.com/unslothai/unsloth/pull/26395) Studio: the reward and KL charts of a long RL run draw as few points as the loss charts, and no longer crash the page
- [#26263](https://github.com/unslothai/unsloth/pull/26263) Studio Translate: long texts and subtitles finish about three times sooner on cloud models
- [#26412](https://github.com/unslothai/unsloth/pull/26412) Studio: SDXL LoRA training decodes each photo once when it prepares several crops
- [#26306](https://github.com/unslothai/unsloth/pull/26306) Studio: the first start after an update checks a large chat database several times faster
- [#26178](https://github.com/unslothai/unsloth/pull/26178) NemoChonk: generate with offloaded layers copies only the experts it needs
- [#26335](https://github.com/unslothai/unsloth/pull/26335) Studio: a Dropbox spreadsheet or Word file is parsed once, not again for every part the model reads
- [#26358](https://github.com/unslothai/unsloth/pull/26358) Studio: FLUX.2 klein 4B in INT8 no longer rounds the prompt on a T4 or when the model is offloaded
- [#26351](https://github.com/unslothai/unsloth/pull/26351) Studio: the Images and Video model lists call a file "(Slow)" only where it is slow on your card
- [#25910](https://github.com/unslothai/unsloth/pull/25910) Studio: stop studio.db growing with every reply, and stop re-reading long chats while a reply streams
- [#26448](https://github.com/unslothai/unsloth/pull/26448) Qwen4: a batch without padding no longer stops training to compile layers again
- [#26428](https://github.com/unslothai/unsloth/pull/26428) Studio, training: see a container's memory and CPU limit when /sys/fs/cgroup shows the host's tree
- [#26396](https://github.com/unslothai/unsloth/pull/26396) Studio: long Gemma 4 chats running at the same time are no longer read again when memory runs out
- [#26432](https://github.com/unslothai/unsloth/pull/26432) `unsloth studio update` works inside the Docker image: it runs the image's own updater
- [#26368](https://github.com/unslothai/unsloth/pull/26368) AMD without bitsandbytes: compiled 4-bit training takes up to 2.4 GB less memory
- [#26449](https://github.com/unslothai/unsloth/pull/26449) Studio GRPO: datasets such as AQuA-RAT that name the right option by its letter now train
- [#26260](https://github.com/unslothai/unsloth/pull/26260) Studio: read a long web document once, not again for every part
- [#26421](https://github.com/unslothai/unsloth/pull/26421) Studio: computer use types and clicks right on more keyboards and monitors, and stays in the app you allowed
- [#26451](https://github.com/unslothai/unsloth/pull/26451) Tests: isolation entries for the pull request routes, and a kernel stand-in other tests cannot replace
- [#26364](https://github.com/unslothai/unsloth/pull/26364) Studio: a Hub model saved by transformers 5 loads seconds sooner from its second load on
- [#26338](https://github.com/unslothai/unsloth/pull/26338) Pipeline parallel trains packed and padding-free SFT batches
- [#26440](https://github.com/unslothai/unsloth/pull/26440) Core tests: three failures since #26290, #26181 and #26342
- [#26332](https://github.com/unslothai/unsloth/pull/26332) Offloaded training with gradient accumulation: the check that keeps layer outputs in RAM now times whole steps
- [#26418](https://github.com/unslothai/unsloth/pull/26418) Tests: the Radeon output head test asks for a real GPU
- [#26296](https://github.com/unslothai/unsloth/pull/26296) LoRA on several GPUs with DDP: the faster int8 base, as on one GPU
- [#26425](https://github.com/unslothai/unsloth/pull/26425) Chat: say where Sandbox High is off in a project's own folder
- [#26074](https://github.com/unslothai/unsloth/pull/26074) Studio: change the project file picked with Add to chat, not a copy
- [#26408](https://github.com/unslothai/unsloth/pull/26408) CI tests: the dependency snapshot may share one slot between all triggers
- [#25230](https://github.com/unslothai/unsloth/pull/25230) Diffusion training: draw different noise on every GPU
- [#25908](https://github.com/unslothai/unsloth/pull/25908) Studio: make on and off composer pills clear in Gingerbread, Espresso, Oat Milk and Earl Grey dark
- [#26409](https://github.com/unslothai/unsloth/pull/26409) Laya decision models: training data is prepared about 4 times faster
- [#26333](https://github.com/unslothai/unsloth/pull/26333) Linux with an NVIDIA card: no more nvidia-npp (742 MB), torchcodec comes as the CPU build
- [#26416](https://github.com/unslothai/unsloth/pull/26416) Studio: quitting with a request still open runs the shutdown cleanup
- [#26389](https://github.com/unslothai/unsloth/pull/26389) Studio: Start training no longer loads Unsloth into the server first
- [#26367](https://github.com/unslothai/unsloth/pull/26367) Studio: Stop works while a MiniMax-H3-Image training preview is drawn
- [#26005](https://github.com/unslothai/unsloth/pull/26005) Fix transparent Run settings with glass enabled and the browser open
- [#26404](https://github.com/unslothai/unsloth/pull/26404) Studio: retry an empty Deep Research plan with the plan schema
- [#25819](https://github.com/unslothai/unsloth/pull/25819) Tool-calling finetunes: stop training every other tool's parameters as null
- [#26393](https://github.com/unslothai/unsloth/pull/26393) Studio speed check: read the side panel tab names from the app's strings
- [#26077](https://github.com/unslothai/unsloth/pull/26077) Studio: keep pictures made in a temporary chat out of Images and the Library
- [#26006](https://github.com/unslothai/unsloth/pull/26006) Prevent the API Monitor from crashing on incomplete poll responses
- [#26387](https://github.com/unslothai/unsloth/pull/26387) Windows with Smart App Control: pip and hf start in a chat's terminal
- [#26385](https://github.com/unslothai/unsloth/pull/26385) Loading and saving stop collecting garbage once nothing is left to free, on GPUs too
- [#26403](https://github.com/unslothai/unsloth/pull/26403) Studio: DeepSeek-OCR downloads work when an old docker run line still sets HF_HUB_ENABLE_HF_TRANSFER
- [#25989](https://github.com/unslothai/unsloth/pull/25989) Expert parallel works together with FSDP2
- [#26380](https://github.com/unslothai/unsloth/pull/26380) Studio tests: the chat test stores start from the real store's values
- [#26348](https://github.com/unslothai/unsloth/pull/26348) Studio: MiniMax-H3 no longer refuses a clip over reference frames it does not use, plus two small fixes
- [#26299](https://github.com/unslothai/unsloth/pull/26299) Studio: Qwen-Image GGUF pictures and edits are about 3 times faster on T4 and RTX 20 cards
- [#26394](https://github.com/unslothai/unsloth/pull/26394) Studio: "Train on completions" prepares large datasets about 3 times faster
- [#26145](https://github.com/unslothai/unsloth/pull/26145) Studio: a short question no longer waits behind another chat's long prompt
- [#26313](https://github.com/unslothai/unsloth/pull/26313) Studio: a reply stopped during a long prompt no longer runs on and blocks the next message
- [#26390](https://github.com/unslothai/unsloth/pull/26390) 4-bit and 8-bit models: layers in modules_to_save can be trained
- [#26384](https://github.com/unslothai/unsloth/pull/26384) Studio: a Windows 11 that only misses an update is told so first when it has no sandbox
- [#26018](https://github.com/unslothai/unsloth/pull/26018) Studio Compare: the base model answers as itself after a PiSSA fine-tune
- [#26304](https://github.com/unslothai/unsloth/pull/26304) Studio: MiniMax-H3 clips made from a reference picture are faster on Ryzen AI Max
- [#26365](https://github.com/unslothai/unsloth/pull/26365) Studio: training on photos no longer needs them all decoded in RAM
- [#26080](https://github.com/unslothai/unsloth/pull/26080) Studio: deleting a chat file in the Library removes it from every version of the question
- [#26110](https://github.com/unslothai/unsloth/pull/26110) Studio: keep a restored picture's steps and guidance when its model is loaded
- [#26347](https://github.com/unslothai/unsloth/pull/26347) Studio: the preview color table takes 740 lines instead of 4,960
- [#26247](https://github.com/unslothai/unsloth/pull/26247) Studio: a Side chat in a project uses its instructions and sources
- [#26212](https://github.com/unslothai/unsloth/pull/26212) Studio: Ryzen AI PCs with 32 GB under Windows make images with Qwen-Image-2.1, Z-Image-Turbo and FLUX.2 klein
- [#26259](https://github.com/unslothai/unsloth/pull/26259) Studio: checking a Hub dataset's format reads the dataset viewer's rows when they are the same
- [#26248](https://github.com/unslothai/unsloth/pull/26248) Studio: Enhance prompt leaves pasted text alone

#### 🐛 New Issues
- [#26547](https://github.com/unslothai/unsloth/issues/26547) [Bug] llama-server aborts in llama_draft_head_is_metal() with Qwen3.8 MTP + --split-mode tensor (b13683-mix-ca6b126) `feature request` `bug` 💬4
- [#26697](https://github.com/unslothai/unsloth/issues/26697) [Bug] Quantizations are not loading `feature request` `bug` 💬2
- [#26234](https://github.com/unslothai/unsloth/issues/26234) [Bug] MCP server toggles reset to OFF on every new chat (regression; no setting to make them stick) `feature request` `bug` 💬2
- [#26450](https://github.com/unslothai/unsloth/issues/26450) Should the gpt-oss notebook's explicit markers also train tool calls? 💬2
- [#26518](https://github.com/unslothai/unsloth/issues/26518) [Bug] New Assistant chats show the local or last-selected cloud model instead of the Assistant’s preferred model `feature request` `bug`
- [#26651](https://github.com/unslothai/unsloth/issues/26651) [Bug] Studio: approved tool call never executes when tool-confirm arrives <1 ms after the call is parsed (generation hangs) `feature request` `bug` 💬1
- [#26245](https://github.com/unslothai/unsloth/issues/26245) [UI Bug] Update prompts and 502 on local dev server 💬1
- [#26691](https://github.com/unslothai/unsloth/issues/26691) [Feature] Add an admin option for visibility into user activity, API use, etc. `feature request`
- [#26683](https://github.com/unslothai/unsloth/issues/26683) With v0.1.942-beta I can't use large folder or with forbidden files - please add option or remove restriction `feature request` `bug`
- [#26685](https://github.com/unslothai/unsloth/issues/26685) [Feature] Load/unload models of added Model Providers (e.g. a llama-swap router) from the UI
- [#26536](https://github.com/unslothai/unsloth/issues/26536) [Bug] Desktop LAN access: TCP connects succeed on LAN IP but all HTTP requests get "Empty reply from server" (backend started with -H 127.0.0.1) `feature request` `bug`
- [#26514](https://github.com/unslothai/unsloth/issues/26514) [Feature] Support Ling 3.3 flash (560B-A25B hybrid-linear MoE) `feature request`
- [#26652](https://github.com/unslothai/unsloth/issues/26652) [Bug] Studio: "Waiting for a serving slot" forever after reloading a model while a request was in flight; Eject/reload does not clear it, only a Studio restart `feature request` `bug`
- [#26659](https://github.com/unslothai/unsloth/issues/26659) Can only drag/reorder some favorited models, not all `feature request` `bug`
- [#26565](https://github.com/unslothai/unsloth/issues/26565) [Feature] Studio web_search: make the search region configurable (currently always ddgs default "us-en") `feature request`
- [#26520](https://github.com/unslothai/unsloth/issues/26520) [Bug] Project sources: infinite retry loop on oversized files causes multi-GB logs, 150s API delays, "Wait until documents are indexed" hang, and RAG search timeouts `feature request` `bug`
- [#26488](https://github.com/unslothai/unsloth/issues/26488) [Bug] generate() raises NotImplementedError from xformers when the head size is not a multiple of 8 (tests/test_decode_cuda_graphs.py fails on GPU)
- [#26487](https://github.com/unslothai/unsloth/issues/26487) [Bug] tokenizer([prompt], return_tensors="pt") raises "Incorrect image source" on Gemma 4 and Qwen3.5 (inference cell of the Alpaca notebooks)
- [#26486](https://github.com/unslothai/unsloth/issues/26486) [Bug] Running get_peft_model twice on a sequence classification model raises "Your new parameters are different" with PEFT 0.22
- [#26353](https://github.com/unslothai/unsloth/issues/26353) [Feature] Studio: Let models see when each user message was sent without breaking prompt cache reuse
- [#26344](https://github.com/unslothai/unsloth/issues/26344) [Feature] image editing capability to text ai (simply writes what to edit with its own vision when it sees what user is talking about) `feature request`
- [#26229](https://github.com/unslothai/unsloth/issues/26229) [Feature] Image Generation Model selection to have Model Config Section, similar to other LLM models. `feature request`

#### 🔒 Closed Issues
- [#21510](https://github.com/unslothai/unsloth/issues/21510) [Feature] Studio: let a Custom connection read each model's reasoning effort levels from /models
- [#16055](https://github.com/unslothai/unsloth/issues/16055) [Feature] Let me know how much memory/resource the loaded model is using!
- [#24843](https://github.com/unslothai/unsloth/issues/24843) [Bug] generate(..., past_key_values=prefix_cache) raises ValueError on Llama / Qwen3 / Mistral with transformers 5.24+ (regression of #497)
- [#24798](https://github.com/unslothai/unsloth/issues/24798) [Bug] browser_screenshot captures the chat pane instead of the browser panel when a local HTML file preview is open
- [#26245](https://github.com/unslothai/unsloth/issues/26245) [UI Bug] Update prompts and 502 on local dev server

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,274 · **Open issues:** 452 · **Last push:** 1h ago

On December 26, 2026, AIBrix saw a productive day in code enhancements with several key merged pull requests, notably including #4008, which simplifies Redis running-request tracking, and #4010, which optimizes metric emission through routing allocations. Additionally, #4011 contributed to code cleanliness by removing unused request trackers and consolidating shutdown management. Documentation efforts were also highlighted with #4021, fixing stale API references, while #4017 addressed a bug related to locking child nodes during splits. Among the newly opened issues, #4013 stands out as it reports a bug where renaming a workload's model label fails to remove the old HTTPRoute, indicating ongoing areas for improvement.

#### ✅ Merged PRs
- [#4008](https://github.com/vllm-project/aibrix/pull/4008) [Refactor][Gateway] Simplify Redis running-request tracking and reduce allocations
- [#4010](https://github.com/vllm-project/aibrix/pull/4010) [Perf][Gateway] Reduce routing allocations through pod key caching and optimize metric emission
- [#4011](https://github.com/vllm-project/aibrix/pull/4011) [Refactor][Gateway] Remove unused request tracker and consolidate shutdown handling
- [#4021](https://github.com/vllm-project/aibrix/pull/4021) [Docs] Fix stale APIs, env vars, and file paths in pkg/cache READMEs
- [#4017](https://github.com/vllm-project/aibrix/pull/4017) [Bug] Lock the child node while splitNode copies it and in the node reset methods (#4002)
- [#3999](https://github.com/vllm-project/aibrix/pull/3999) [Docs] Ask for use case and impact in bug reports

#### 🐛 New Issues
- [#4013](https://github.com/vllm-project/aibrix/issues/4013) [Bug] Renaming a workload's model label leaves the old HTTPRoute in place `kind/bug` 💬4
- [#4019](https://github.com/vllm-project/aibrix/issues/4019) [Bug] Updating podGroupSize (>1 to >1) on an existing RoleSet is silently ignored while reporting Ready `triage/accepted` `kind/misc` `area/orchestration` 💬3
- [#4022](https://github.com/vllm-project/aibrix/issues/4022) gateway-plugins `ext_proc` 500s when scaled out across nodes: `Closing: connection timed out` from the plugin gRPC server `area/gateway` `kind/misc` `area/runtime` 💬3
- [#4012](https://github.com/vllm-project/aibrix/issues/4012) [Bug] historicalNode replacement affinity blocks InPlaceIfPossible image updates for the whole role `kind/bug` `area/orchestration` 💬3
- [#4018](https://github.com/vllm-project/aibrix/issues/4018) [Docs][Sample] Add storage-agnostic shared vLLM compile cache and startup_plan reuse example for faster scale-out `triage/accepted` `kind/feature` `area/website` 💬2
- [#4014](https://github.com/vllm-project/aibrix/issues/4014) [Bug] A single NaN or Inf pod metric scrape poisons PodAutoscaler scaling windows and distorts replica recommendations `kind/bug` `area/orchestration` `bug` `triage` 💬2
- [#4016](https://github.com/vllm-project/aibrix/issues/4016) [Bug] Concurrent requests all pass a user's TPM limit: tokens are charged only when each response completes `kind/bug` `area/gateway` 💬1

#### 🔒 Closed Issues
- [#3442](https://github.com/vllm-project/aibrix/issues/3442) [RFC]: Read cross-gateway running counts from aibrix:rrq and drop the 100 ms gateway snapshot sync
- [#1014](https://github.com/vllm-project/aibrix/issues/1014) GPU optimiser replicas not scaling
- [#3697](https://github.com/vllm-project/aibrix/issues/3697) Soak the released Helm pins behind Envoy v1.39.6 / Envoy Gateway v1.9.4
- [#3908](https://github.com/vllm-project/aibrix/issues/3908) [Perf] Reduce Phase 0 performance collector streaming CPU overhead below 2% at 1K QPS
- [#3475](https://github.com/vllm-project/aibrix/issues/3475) [Bug][ModelClaim] Two claims with the same modelName share one engine
- [#3620](https://github.com/vllm-project/aibrix/issues/3620) [RFC]: Scale PD Disaggregated Routing to Large Fleets (Lock-Free Metric Precomputation & RoleSet-Aligned Candidate Stage)
- [#3494](https://github.com/vllm-project/aibrix/issues/3494) Support per-model engine environment variables in ModelClaim
- [#3915](https://github.com/vllm-project/aibrix/issues/3915) [Bug] Fix vLLM HTTP request metric mapping
- [#3682](https://github.com/vllm-project/aibrix/issues/3682) [Bug]: Batch finalize silently skips output aggregation on missing file IDs, finalizing jobs without output and permanently leaking Redis marker indexes
- [#4013](https://github.com/vllm-project/aibrix/issues/4013) [Bug] Renaming a workload's model label leaves the old HTTPRoute in place
- [#3649](https://github.com/vllm-project/aibrix/issues/3649) [Bug] Store.worker adds cumulative engine counter snapshots to Prometheus CounterVec on every scrape
- [#4002](https://github.com/vllm-project/aibrix/issues/4002) [Bug] prefix-cache-preble: a node split and the background pod sync can crash the gateway with a concurrent map write

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,932 · **Open issues:** 961 · **Last push:** <1h ago

On December 26, 2026, there were no new releases for Semantic Router. However, several notable features and fixes were merged, including the enhancement of model runtime by caching Qwen3.5's text RoPE cos/sin tables on device in PR #9908 and a new approximate fused-attention kernel slot for NPU featured in PR #9468. Additionally, the team provided documentation clarifying how batching influences Vela 3.0 span results in PR #9959 and resolved a bug in PR #8971 that distinguishes skipped primary 5xx bodies from empty replies under native failover. One hot new issue emerged, #10117, reporting a bug where a session memo is lost when the shared store fails its first write, which may impact user experience significantly.

#### ✅ Merged PRs
- [#9908](https://github.com/vllm-project/semantic-router/pull/9908) [Feature] Model runtime: cache Qwen3.5 text RoPE cos/sin tables on device
- [#9959](https://github.com/vllm-project/semantic-router/pull/9959) [Docs] Model runtime: explain how batching affects Vela 3.0 span results
- [#9468](https://github.com/vllm-project/semantic-router/pull/9468) [Feature] NPU: add a measured approximate fused-attention kernel slot
- [#8971](https://github.com/vllm-project/semantic-router/pull/8971) [Bug] Distinguish skipped primary 5xx bodies from empty replies under native failover

#### 🐛 New Issues
- [#10117](https://github.com/vllm-project/semantic-router/issues/10117) [Bug] A session memo is lost when the shared store fails its first write `accepted` `wg/agentic-context` 💬4
- [#10082](https://github.com/vllm-project/semantic-router/issues/10082) [Bug] Model runtime returns 500 for a truncated extensible WAV in an embeddings batch `accepted` `wg/router-models-inference-runtime` 💬4
- [#10102](https://github.com/vllm-project/semantic-router/issues/10102) [Bug] Dashboard Builder DSL preview diverges from saved modelRef attributes `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬4
- [#10114](https://github.com/vllm-project/semantic-router/issues/10114) [Bug] Shared guard window tests fail on a loaded machine when one Redis call takes over 50 ms `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#10101](https://github.com/vllm-project/semantic-router/issues/10101) [Bug] The Dashboard's Models editor loses the facts of a model that has a catalog entry `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬3
- [#10100](https://github.com/vllm-project/semantic-router/issues/10100) [Bug] An image placed in front of a System One state is not read where its placeholder is used again `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#10094](https://github.com/vllm-project/semantic-router/issues/10094) [Bug] identity.synthesize overrides the conversation id a client sends `accepted` `in-progress` `wg/mom-routing` 💬3
- [#10093](https://github.com/vllm-project/semantic-router/issues/10093) [Bug] The routing-memory API keeps a scan for every since it is asked for `accepted` `in-progress` `wg/agentic-context` 💬3
- [#10071](https://github.com/vllm-project/semantic-router/issues/10071) [Bug] A Gemini 3 tool loop stops with a 400 because the Router refuses extra_content `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#10039](https://github.com/vllm-project/semantic-router/issues/10039) [Bug] Router Replay leaves cache_ttl_seconds empty on semantic cache hits `accepted` `in-progress` `wg/mom-routing` 💬3
- [#10086](https://github.com/vllm-project/semantic-router/issues/10086) [Bug] Retry shared session memo renewal after a transient store failure `bug` `accepted` `in-progress` `wg/agentic-context` 💬3
- [#10120](https://github.com/vllm-project/semantic-router/issues/10120) [Bug] Config validation accepts a negative fuzzy_threshold, bm25_threshold or ngram_threshold on a keyword rule `accepted` `wg/mom-routing` 💬2
- [#10121](https://github.com/vllm-project/semantic-router/issues/10121) [Bug] Two old provider failures let every later session leave its model `accepted` `wg/agentic-context` 💬2
- [#10103](https://github.com/vllm-project/semantic-router/issues/10103) [Bug] Literal keyword matches inside a word when the next or previous character is a combining mark (Hindi matras, decomposed accents) `accepted` `wg/mom-routing` 💬2
- [#10047](https://github.com/vllm-project/semantic-router/issues/10047) [Bug] test_storage_inventory fails on main: Replay store postgres list is missing TestPostgresUpstreamAttributionIntegration `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#10098](https://github.com/vllm-project/semantic-router/issues/10098) [Bug] CI Harness fails because the Replay PostgreSQL inventory omits the upstream attribution test `bug` `wg/developer-experience-ecosystem` 💬1
- [#10033](https://github.com/vllm-project/semantic-router/issues/10033) [Bug] Data race on RequestContext in recallParallel when primary hybrid RAG backend returns first `bug` `accepted` `wg/data-plane-networking` 💬1
- [#10109](https://github.com/vllm-project/semantic-router/issues/10109) [Feature] Hand the rest of a tool loop to a cheaper model once the work is under way `enhancement` `accepted` `wg/agentic-context`
- [#10097](https://github.com/vllm-project/semantic-router/issues/10097) [Bug] Streamed Looper: the upstream span reports the tokens of all calls `needs-acceptance`
- [#10096](https://github.com/vllm-project/semantic-router/issues/10096) [Bug] Streamed Looper usage leaves out the earlier calls' cache tokens `needs-acceptance`
- [#10081](https://github.com/vllm-project/semantic-router/issues/10081) [Bug] Claude 5.6 refuses a resumed session: the thinking block is bound to a different conversation `bug` `accepted` `wg/agentic-context`
- [#10080](https://github.com/vllm-project/semantic-router/issues/10080) [Bug] A long tool loop asks the shared state store for every tool call on every request `bug` `accepted` `wg/agentic-context`
- [#10065](https://github.com/vllm-project/semantic-router/issues/10065) [Bug] A conversation over 16 MiB cannot fail over `bug` `accepted` `wg/data-plane-networking`
- [#10056](https://github.com/vllm-project/semantic-router/issues/10056) [Feature] Keep an agent's side calls on the step the agent is held on `enhancement` `accepted` `wg/agentic-context`
- [#10053](https://github.com/vllm-project/semantic-router/issues/10053) [Bug] A picture a Pi tool returns is routed as a new instruction `bug` `accepted` `wg/agentic-context`
- [#10051](https://github.com/vllm-project/semantic-router/issues/10051) [Bug] A long session's prompt cache is written again each time another Router serves it `bug` `accepted` `wg/agentic-context`
- [#10061](https://github.com/vllm-project/semantic-router/issues/10061) [Bug] The dashboard catalog cuts a model summary short when supported_models.yaml is not written in folded style `bug` `accepted` `wg/router-models-inference-runtime`

#### 🔒 Closed Issues
- [#4161](https://github.com/vllm-project/semantic-router/issues/4161) [Bug] Router Memory injects superseded facts beside later corrections
- [#9961](https://github.com/vllm-project/semantic-router/issues/9961) [Feature] Add GMI Cloud as a built-in provider
- [#9931](https://github.com/vllm-project/semantic-router/issues/9931) [Bug] Dashboard web search never enforces its 500-character query limit
- [#9414](https://github.com/vllm-project/semantic-router/issues/9414) [Bug] Model runtime: a client that disconnects while sending the body is counted as 500, not 499
- [#9782](https://github.com/vllm-project/semantic-router/issues/9782) [Bug] RSI drops verdicts on shadow models, so shadow runs never become evidence
- [#8647](https://github.com/vllm-project/semantic-router/issues/8647) [Feature] Keep state-once and cached states on each stage's GPU
- [#9993](https://github.com/vllm-project/semantic-router/issues/9993) [Bug] MOBIUS-1 fails to load in the CUDA image: the parameter check counts the skipped vision tower
- [#8970](https://github.com/vllm-project/semantic-router/issues/8970) [Bug] Native gateway retries the routed model on non-empty 5xx responses under session failover
- [#10098](https://github.com/vllm-project/semantic-router/issues/10098) [Bug] CI Harness fails because the Replay PostgreSQL inventory omits the upstream attribution test
- [#10033](https://github.com/vllm-project/semantic-router/issues/10033) [Bug] Data race on RequestContext in recallParallel when primary hybrid RAG backend returns first
- [#9267](https://github.com/vllm-project/semantic-router/issues/9267) [Docs] Show how to load the reranker used by the worker API example
- [#9265](https://github.com/vllm-project/semantic-router/issues/9265) [Docs] Correct Decision 3.0 CPU support in model guides
- [#10081](https://github.com/vllm-project/semantic-router/issues/10081) [Bug] Claude 5.6 refuses a resumed session: the thinking block is bound to a different conversation
- [#10080](https://github.com/vllm-project/semantic-router/issues/10080) [Bug] A long tool loop asks the shared state store for every tool call on every request
- [#10065](https://github.com/vllm-project/semantic-router/issues/10065) [Bug] A conversation over 16 MiB cannot fail over
- [#10056](https://github.com/vllm-project/semantic-router/issues/10056) [Feature] Keep an agent's side calls on the step the agent is held on
- [#10053](https://github.com/vllm-project/semantic-router/issues/10053) [Bug] A picture a Pi tool returns is routed as a new instruction
- [#10051](https://github.com/vllm-project/semantic-router/issues/10051) [Bug] A long session's prompt cache is written again each time another Router serves it
- [#9984](https://github.com/vllm-project/semantic-router/issues/9984) [Bug] A session that just moved up its ladder answers 503 while the decision model gives no reading
- [#9981](https://github.com/vllm-project/semantic-router/issues/9981) [Feature] Session policy: price a move on the cache that is really warm and on the loops the session really runs
- [#10061](https://github.com/vllm-project/semantic-router/issues/10061) [Bug] The dashboard catalog cuts a model summary short when supported_models.yaml is not written in folded style

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*