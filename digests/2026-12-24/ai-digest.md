# 📡 AI Ecosystem Digest — 2026-12-24

> Generated 2026-12-24 03:01 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,265 | 9 | 0 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 139,803 | 15 | 3 | 35 | 9 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,212 | 1 | 0 | 1 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,606 | 8 | 2 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 235,709 | 33 | 15 | 7 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,547 | 22 | 20 | 7 | 0 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,686 | 135 | 114 | 147 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 275,777 | 18 | 0 | 2 | 2 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,443 | 41 | 99 | 34 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,147 | 19 | 16 | 45 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,436 | 21 | 55 | 39 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 191,220 | 7 | 1 | 4 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,626 | 31 | 38 | 166 | 3 |
| [Unsloth](https://github.com/unslothai/unsloth) | 85,063 | 33 | 12 | 305 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,267 | 3 | 5 | 5 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,883 | 25 | 14 | 5 | 0 |

---

## ✨ Highlights

- **LiteLLM** released v1.116.0-rc.1 and v1.108.35 (LTS) updates, enhancing stability and features.  
- **OpenAI Codex** had a flurry of releases with multiple alpha versions, showcasing ongoing development and improvements.  
- **Hermes Agent** celebrated the launch of v1.1.0, marking a significant update.  
- **OpenCode** triumphed with a merged PR that fixes a critical issue related to server timeouts, ensuring smoother operations.  
- **Qwen Code** saw a notable issue (#22101) gain traction with 18 comments, highlighting challenges in its CI processes.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,265 · **Open issues:** 13,051 · **Last push:** <1h ago

On December 24, 2026, Claude Code released version 2.1.357, which includes important bug fixes and reliability improvements. There were no merged pull requests in the last 24 hours, highlighting a quiet period for feature development. However, several new issues were reported, with the most notable concerning the high memory usage of about 2.5 GB across 12 processes on Windows in issue #119911. Other significant issues include a bug causing session ID changes when moving to the background (#120140) and a feature request for session notifications to Claude Duet (#120138). Overall, the day was marked by maintenance and troubleshooting efforts, with a focus on user experience and support.

#### 🚀 New Releases
- [v2.1.357](https://github.com/anthropics/claude-code/releases/tag/v2.1.357) v2.1.357

#### 🐛 New Issues
- [#119911](https://github.com/anthropics/claude-code/issues/119911) Claude Desktop + Claude Code uses ~2.5 GB RAM across 12 processes on Windows `enhancement` `platform:windows` `perf:memory` `area:desktop` 💬1
- [#120140](https://github.com/anthropics/claude-code/issues/120140) [Bug] Moving session to background with ← forks to new session ID, breaking terminal session restore
- [#120139](https://github.com/anthropics/claude-code/issues/120139) Agent incurred ~$75-100 in unapproved Google Places API billing based on stale 'free tier' assumption `bug` `platform:windows` `area:model`
- [#120138](https://github.com/anthropics/claude-code/issues/120138) [FEATURE] Let Claude Code sessions, projects and scheduled jobs push a notification to Claude Duet `enhancement` `area:agents`
- [#120137](https://github.com/anthropics/claude-code/issues/120137) Amodei sei una merda `bug` `platform:macos`
- [#120136](https://github.com/anthropics/claude-code/issues/120136) [FEATURE] Desktop: answer permission prompts from child and cloud sessions in one place `enhancement` `platform:windows` `area:permissions` `area:desktop`
- [#120135](https://github.com/anthropics/claude-code/issues/120135) Request for a list of prime numbers was stopped by a safety check `bug` `area:model`
- [#120134](https://github.com/anthropics/claude-code/issues/120134) [BUG] Claude Desktop 19.56994.1 (macOS): Browser pane renderer crashes on GitHub PR "Files changed" pages, leaving a blank pane `bug` `platform:macos` `area:desktop`
- [#120133](https://github.com/anthropics/claude-code/issues/120133) [BUG] Claude Desktop (Windows MSIX) would not launch: 0x80070002, only Reset fixed it `invalid`

### OpenAI Codex (`openai/codex`)

**Stars:** 139,803 · **Open issues:** 30,742 · **Last push:** <1h ago

On December 24, 2026, several new alpha releases of Rust were made available, including versions 0.181.0-alpha.14, 0.181.0-alpha.13, and others down to 0.181.0-alpha.4, although no specific features or fixes were highlighted for these releases. Significant merged pull requests include #70412, which adds support for multiple named OAuth sign-ins for a model gateway, and #70406, which measures rendered payload sizes by WorldState section. Additionally, a notable new issue has emerged (#70437), reporting that Codex suddenly rejects harmless prompts with a response of "invalid_prompt" on this same date. Overall, the day's activity reflects ongoing enhancements and some emerging user concerns regarding Codex's performance.

#### 🚀 New Releases
- [rust-v0.181.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.14) 0.181.0-alpha.14
- [rust-v0.181.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.9) 0.181.0-alpha.9
- [rust-v0.181.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.8) 0.181.0-alpha.8
- [rust-v0.181.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.7) 0.181.0-alpha.7
- [rust-v0.181.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.6) 0.181.0-alpha.6
- [rust-v0.181.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.5) 0.181.0-alpha.5
- [rust-v0.181.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.4) 0.181.0-alpha.4
- [rust-v0.181.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.13) 0.181.0-alpha.13
- [rust-v0.181.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.12) 0.181.0-alpha.12

#### ✅ Merged PRs
- [#70444](https://github.com/openai/codex/pull/70444) Report environment readiness on demand behind a feature flag
- [#70431](https://github.com/openai/codex/pull/70431) Let Core manage realtime handoffs for Cloud voice calls in the TUI
- [#70422](https://github.com/openai/codex/pull/70422) Remove underlines on hover for TUI transcript links
- [#70415](https://github.com/openai/codex/pull/70415) Prompt for all gateway OAuth sign-ins on reconnect after restart
- [#70413](https://github.com/openai/codex/pull/70413) Add back and forward navigation to the TUI
- [#70412](https://github.com/openai/codex/pull/70412) Support multiple named OAuth sign-ins for a model gateway
- [#70409](https://github.com/openai/codex/pull/70409) Resume imported sessions from the latest compaction summary
- [#70406](https://github.com/openai/codex/pull/70406) Measure rendered payload sizes by WorldState section
- [#70404](https://github.com/openai/codex/pull/70404) Preserve transcript link clicks when the pointer stays in one cell
- [#70403](https://github.com/openai/codex/pull/70403) Preserve short environment IDs across session resumes and forks
- [#70397](https://github.com/openai/codex/pull/70397) Distinguish declined commands from nonzero exits in the TUI
- [#70394](https://github.com/openai/codex/pull/70394) Resolve environment names in the context of the issuing step
- [#70390](https://github.com/openai/codex/pull/70390) Skip locked BitLocker volumes when building the MXC sandbox policy
- [#70388](https://github.com/openai/codex/pull/70388) Report the installed version in marketplace plugin lists and details
- [#70387](https://github.com/openai/codex/pull/70387) Reuse plugin version scans within a `thread/start` request
- [#70386](https://github.com/openai/codex/pull/70386) Resolve plugin install status when listing marketplace entries
- [#70383](https://github.com/openai/codex/pull/70383) Route local marketplace operations through the plugin provider
- [#70381](https://github.com/openai/codex/pull/70381) Preserve the thread’s Daybreak preference across model switches
- [#70380](https://github.com/openai/codex/pull/70380) Remove the batch API for user plugin config edits
- [#70377](https://github.com/openai/codex/pull/70377) Type-check the Python SDK with `ty` and handle malformed RPC error codes
- [#70373](https://github.com/openai/codex/pull/70373) Preserve OAuth discovery timeouts when loading cloud config bundles
- [#70352](https://github.com/openai/codex/pull/70352) Let hosts vouch for Guardian catalog routes for managed reviews
- [#70350](https://github.com/openai/codex/pull/70350) Raise exec-server Noise socket and relay stream limits to 256
- [#70348](https://github.com/openai/codex/pull/70348) Stop reporting audio-only checkpoints as conversation compactions
- [#70342](https://github.com/openai/codex/pull/70342) Track sender snapshots by delivery ID in Guardian reviews
- [#70337](https://github.com/openai/codex/pull/70337) Bound path resolution and metadata lookups during skill discovery
- [#70312](https://github.com/openai/codex/pull/70312) Prevent spurious reconnects in deferred Noise connection tests
- [#70271](https://github.com/openai/codex/pull/70271) Switch the TypeScript SDK from `codex exec` to `codex app-server`
- [#70272](https://github.com/openai/codex/pull/70272) Add experimental function tools to the TypeScript SDK
- [#70270](https://github.com/openai/codex/pull/70270) Add app-server launch and request helpers to the TypeScript SDK
- [#70268](https://github.com/openai/codex/pull/70268) Add TypeScript SDK adapters for app-server events and goal continuations
- [#70261](https://github.com/openai/codex/pull/70261) Add Vim’s `~` command to toggle case in the TUI composer
- [#70259](https://github.com/openai/codex/pull/70259) Support Pydantic structured output in the Python SDK
- [#70230](https://github.com/openai/codex/pull/70230) Gate local thread deletion on optional backend acknowledgment
- [#70221](https://github.com/openai/codex/pull/70221) Support multiple OAuth credentials per gateway provider

#### 🐛 New Issues
- [#70439](https://github.com/openai/codex/issues/70439) Codex Desktop ends offline regression test and follow-up with cyber_policy `bug` `app` `safety-check` 💬4
- [#70434](https://github.com/openai/codex/issues/70434) [Regression] Unified ChatGPT experience makes simple tasks unnecessarily complicated — repeated file-transfer failures `bug` `windows-os` `tool-calls` `connectivity` 💬3
- [#70232](https://github.com/openai/codex/issues/70232) Remastering Atari game from the 80's, false flagged as cyber security `bug` `windows-os` `app` `safety-check` 💬2
- [#70436](https://github.com/openai/codex/issues/70436) GPT 6.3 Astra Showing Error ,Server is busy, reconnecting,... Selected model is at capacity. Please try a different model. `bug` `windows-os` `rate-limits` `app` 💬2
- [#70445](https://github.com/openai/codex/issues/70445) Bagg `bug` `sandbox` `app` 💬1
- [#70351](https://github.com/openai/codex/issues/70351) Codex App: commit message generation fails with “Couldn’t generate a commit message” `bug` `windows-os` `app` 💬1
- [#70437](https://github.com/openai/codex/issues/70437) Codex suddenly rejects harmless prompts with invalid_prompt on December 24, 2026 `bug` `safety-check` 💬1
- [#70448](https://github.com/openai/codex/issues/70448) [VS Code] Running subagent appears inline but stays missing from the background agents panel after reopening the session `bug` `windows-os` `extension` `subagent`
- [#70447](https://github.com/openai/codex/issues/70447) Clarify source-read boundary after workspace-write denial `documentation` `sandbox`
- [#70446](https://github.com/openai/codex/issues/70446) Windows desktop: new chat stops after a BatchMode SSH probe despite documented interactive login workflow `bug` `model-behavior` `windows-os` `app`
- [#70443](https://github.com/openai/codex/issues/70443) [VS Code][macOS] Codex Audio records corrupted audio from the built-in mic on MacBook Air M5: large DC offset, full-height waveform, poor transcription `bug` `extension`
- [#70442](https://github.com/openai/codex/issues/70442) GPT-6.2 Astra at High reasoning: Scientific research summarization refused, followed by severely incomplete output `bug` `model-behavior` `CLI`
- [#70440](https://github.com/openai/codex/issues/70440) iOS Remote shows 1 of 5 Mac projects and omits a recently active multi-folder project from the new chat picker `bug` `iOS` `app` `session`
- [#70438](https://github.com/openai/codex/issues/70438) Linux desktop app - Latest GPT models missing from the Codex model picker `bug` `app`
- [#70435](https://github.com/openai/codex/issues/70435) ChatGPT Sites: TLS certificate error blocks source retrieval and updates `bug` `codex-web` `connectivity`

#### 🔒 Closed Issues
- [#59126](https://github.com/openai/codex/issues/59126) Excel attachments cannot be sent in the macOS Codex app
- [#70232](https://github.com/openai/codex/issues/70232) Remastering Atari game from the 80's, false flagged as cyber security
- [#69015](https://github.com/openai/codex/issues/69015) Account Authentication Unavailable Due to Missing Account ID and HTTP 432 Workspace Routing Error

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,212 · **Open issues:** 910 · **Last push:** 1h ago

On December 24, 2026, there were no new releases for the Gemini CLI. However, PR #31036 was merged, which implements a critical fix to prevent out-of-workspace shell file reads without user confirmation, enhancing security. Additionally, a significant new issue was raised regarding feedback on the evaluation of concurrent uses of the platform, specifically relating to verification on Papers with Code. Overall, it was a routine maintenance day with a focus on improving security and user feedback considerations.

#### ✅ Merged PRs
- [#31036](https://github.com/google-gemini/gemini-cli/pull/31036) fix(core): prevent out-of-workspace shell file reads without confirmation

#### 🐛 New Issues
- [#31039](https://github.com/google-gemini/gemini-cli/issues/31039) GeminiCLI.com Feedback: [ISSUE]Verify evals on Papers with Code · Issue #30599 · google-gemini/gemini-cli under concurrent use `status/need-triage` `area/extensions` `area/documentation` 💬1

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,606 · **Open issues:** 2,261 · **Last push:** 1d ago

On December 24, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI. The day saw the emergence of several new issues, including #5845 regarding general feedback, and #5843 highlighted concerns over the AI not performing its intended tasks. A noteworthy issue, #5848, reported a failure related to remote HTTP MCP server OAuth with version 1.0.129, which claims that saved sign-in details are not being utilized properly, while version 1.0.128 connects successfully. Other issues included difficulties with Microsoft Store package installations that prevent deployment via Intune, and a bug related to voice mode not being able to load specific model configurations due to path encoding issues. Overall, it was a routine day of maintenance with some new user-reported challenges dominating the conversation.

#### 🐛 New Issues
- [#5845](https://github.com/github/copilot-cli/issues/5845) Fi `invalid` 💬1
- [#5843](https://github.com/github/copilot-cli/issues/5843) ai not doing its job `triage` 💬1
- [#5848](https://github.com/github/copilot-cli/issues/5848) `copilot -p` (1.0.129): remote HTTP MCP server with OAuth fails with "Browser-based OAuth required" because the saved sign-in is never looked up; 1.0.128 connects `triage`
- [#5847](https://github.com/github/copilot-cli/issues/5847) Microsoft Store Package Installation Context Prevents GitHub Copilot CLI Deployment via Intune `triage`
- [#5846](https://github.com/github/copilot-cli/issues/5846) Copilot CLI repeatedly asks for MCP skill approval on unrelated tool calls `triage`
- [#5844](https://github.com/github/copilot-cli/issues/5844) GitHub App installation tokens don't get models enabled only by the default availability policy (400 model_not_supported) `triage`
- [#5842](https://github.com/github/copilot-cli/issues/5842) Noted thanks for sharing `triage`
- [#5841](https://github.com/github/copilot-cli/issues/5841) [Bug] Voice mode cannot load Nemotron 3.5 model config from non-ASCII Windows profile path `triage`

#### 🔒 Closed Issues
- [#5845](https://github.com/github/copilot-cli/issues/5845) Fi
- [#5508](https://github.com/github/copilot-cli/issues/5508) Background sub-agent `agent_idle` notification is held for 60 s while another background task runs, even when the main agent is idle

### OpenCode (`anomalyco/opencode`)

**Stars:** 235,709 · **Open issues:** 4,719 · **Last push:** <1h ago

In the last 24 hours, OpenCode released the `cli-rs-v0.1.0-preview.9` version of its new terminal client, `opencode-native`, written in Rust, which functions similarly to the existing `opencode` TUI and includes a bundled server. Key merged changes include the preservation of Drive and warm tab previews (#75754), and the introduction of a codemode shell timeout without a cap (#75726). Additionally, the subagent_join feature is now shipped by default (#75744). A notably concerning new issue is #75500, which reports that the MCP client lacks a per-request timeout, causing server restarts and leading to dead connections that can freeze in-flight tool calls indefinitely.

#### 🚀 New Releases
- [cli-rs-v0.1.0-preview.9](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9) opencode-native 0.1.0-preview.9

#### ✅ Merged PRs
- [#75754](https://github.com/anomalyco/opencode/pull/75754) fix(desktop): preserve Drive and warm tab previews
- [#75750](https://github.com/anomalyco/opencode/pull/75750) fix(desktop): skip tab hover previews while window is unfocused
- [#75726](https://github.com/anomalyco/opencode/pull/75726) feat(core): ship codemode shell timeout without cap
- [#75747](https://github.com/anomalyco/opencode/pull/75747) refactor(core): clarify ran tool calls header on script failure
- [#75746](https://github.com/anomalyco/opencode/pull/75746) fix(core): stop prompt-cache warming for archived sessions
- [#75744](https://github.com/anomalyco/opencode/pull/75744) feat(core): ship subagent_join by default
- [#75741](https://github.com/anomalyco/opencode/pull/75741) refactor(core): remove standalone webfetch tool

#### 🐛 New Issues
- [#75500](https://github.com/anomalyco/opencode/issues/75500) MCP client has no per-request timeout: server restarts and dead connections wedge sessions' in-flight tool calls forever `type/bug` `area/mcp` `version/v2` `platform/macos` 💬11
- [#75727](https://github.com/anomalyco/opencode/issues/75727) ui: user prompt disappears and error banner merges into previous assistant message when free quota exhausts `type/bug` `area/desktop` `inference/free-tier` `version/v2` 💬6
- [#75734](https://github.com/anomalyco/opencode/issues/75734) web: Missing scroll inertia in canvas build `type/bug` `area/web` `version/v2` `platform/linux` 💬4
- [#75765](https://github.com/anomalyco/opencode/issues/75765) Claude Agent reuses retained processes after account changes `type/feature` `area/providers` `version/v2` `platform/windows` 💬3
- [#75762](https://github.com/anomalyco/opencode/issues/75762) Console Usage Dashboard has over 1-hour delay, making daily budget management unreliable `pending close` `triaging` `type/bug` `version/v2` 💬3
- [#75766](https://github.com/anomalyco/opencode/issues/75766) desktop (Linux/X11): synthetic keystrokes (xdotool) render with multi-second delay in composer; GPU process repaints continuously at idle (2.6.7) `type/bug` `area/desktop` `version/v2` `platform/linux` 💬2
- [#75731](https://github.com/anomalyco/opencode/issues/75731) opencode doesn't start properly if not within a git repo `type/bug` `area/cli` `version/v2` `platform/linux` 💬2
- [#75768](https://github.com/anomalyco/opencode/issues/75768) opencode-native: `service restart` and auto-update refuse to stop their own server after a clock correction (Linux) `type/bug` `status/repro-simulated` `area/service` `version/v2` 💬2
- [#75753](https://github.com/anomalyco/opencode/issues/75753) [FEATURE]: desktop: show progress and send a notification for automatic background updates `type/feature` `area/desktop` `version/v2` 💬2
- [#75655](https://github.com/anomalyco/opencode/issues/75655) web: model picker text overlaps in Chrome on Windows 4K laptop at 250% scaling `type/bug` `area/web` `version/v2` `platform/windows` 💬2
- [#75759](https://github.com/anomalyco/opencode/issues/75759) Free message limit not resetting `type/bug` `area/providers` `inference/free-tier` `version/v2` 💬2
- [#75757](https://github.com/anomalyco/opencode/issues/75757) [Bug]: Desktop /btw intermittently disappears from slash-command suggestions until switching sessions `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#75693](https://github.com/anomalyco/opencode/issues/75693) Background-task completion can sit unconsumed in session_inbox for hours when the wake is a no-op — no retry or reconciliation `triaging` `type/bug` `area/sessions-storage` `version/v2` 💬2
- [#75722](https://github.com/anomalyco/opencode/issues/75722) opencode-pty: output after a resize overwrites the last character of a full line `reproduced` `type/bug` `area/service` `version/v2` 💬2
- [#75688](https://github.com/anomalyco/opencode/issues/75688) core: Copilot Auto fails in /goal sessions (empty prompt sent to /auto, 400) `type/bug` `area/providers` `version/v2` `platform/linux` 💬2
- [#75771](https://github.com/anomalyco/opencode/issues/75771) Messages are still sending `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#75769](https://github.com/anomalyco/opencode/issues/75769) [FEATURE]: Plugin API: pre-execution authorization hooks for all inference paths `type/feature` `area/plugins` `version/v2` 💬1
- [#75767](https://github.com/anomalyco/opencode/issues/75767) codemode: undefined inner tool result crashes the program on a field read `type/bug` `area/core` `version/v2` 💬1
- [#75763](https://github.com/anomalyco/opencode/issues/75763) [FEATURE]: desktop: show Jump to latest when any transcript line is hidden `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#75758](https://github.com/anomalyco/opencode/issues/75758) [Bug]: Desktop model picker becomes empty when window is resized to a narrow width `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#75756](https://github.com/anomalyco/opencode/issues/75756) [FEATURE]: implementing new research results from hugging face research (agent mistakes) after 150k chats `type/feature` 💬1
- [#75755](https://github.com/anomalyco/opencode/issues/75755) Free tier daily limit never resets; displayed reset time shifts forward on every retry `type/bug` `area/desktop` `inference/free-tier` `version/v2` 💬1
- [#75751](https://github.com/anomalyco/opencode/issues/75751) Session: interrupt spawns a new model turn that resumes the session's previous plan (stop button loops until session deletion) `type/bug` `area/plugins` `version/v2` `platform/linux` 💬1
- [#75748](https://github.com/anomalyco/opencode/issues/75748) Reconnect OpenCode Console to continue. `type/bug` `area/auth` 💬1
- [#75571](https://github.com/anomalyco/opencode/issues/75571) [FEATURE]: Let plugins offer one model that can run on different providers `type/feature` `area/plugins` `version/v2` 💬1
- [#75743](https://github.com/anomalyco/opencode/issues/75743) STUCK ON YOU HAVE USED TODAY'S FREE MESSAGES `type/bug` `area/desktop` `inference/free-tier` `platform/windows` 💬1
- [#75742](https://github.com/anomalyco/opencode/issues/75742) Model issue `type/bug` `area/providers` `inference/free-tier` 💬1
- [#75737](https://github.com/anomalyco/opencode/issues/75737) opencode-pty: a terminal with many hyperlinks can end the daemon and every other terminal `reproduced` `type/bug` `area/service` `version/v2` 💬1
- [#75740](https://github.com/anomalyco/opencode/issues/75740) [FEATURE]: Review changes in mobile app `type/feature` `area/mobile` 💬1
- [#75739](https://github.com/anomalyco/opencode/issues/75739) [FEATURE]: UTCP integration for external agents to orchestrate OpenCode `type/feature` `area/sdk-api` `version/v2` 💬1
- [#75738](https://github.com/anomalyco/opencode/issues/75738) Ollama on Windows: multi-step tool workflows lose task context or encounter chat-template errors `triaging` `type/bug` `area/providers` `version/v2` 💬1
- [#75736](https://github.com/anomalyco/opencode/issues/75736) [FEATURE]: Allow to config \goal timeout beyond 30min `type/feature` `area/plugins` `version/v2` 💬1
- [#75773](https://github.com/anomalyco/opencode/issues/75773) desktop: "Keep screen active" display-sleep assertion is taken at launch even when the setting is off `type/bug` `area/desktop` `version/v2` `platform/macos`

#### 🔒 Closed Issues
- [#75500](https://github.com/anomalyco/opencode/issues/75500) MCP client has no per-request timeout: server restarts and dead connections wedge sessions' in-flight tool calls forever
- [#75727](https://github.com/anomalyco/opencode/issues/75727) ui: user prompt disappears and error banner merges into previous assistant message when free quota exhausts
- [#75731](https://github.com/anomalyco/opencode/issues/75731) opencode doesn't start properly if not within a git repo
- [#75759](https://github.com/anomalyco/opencode/issues/75759) Free message limit not resetting
- [#75757](https://github.com/anomalyco/opencode/issues/75757) [Bug]: Desktop /btw intermittently disappears from slash-command suggestions until switching sessions
- [#75693](https://github.com/anomalyco/opencode/issues/75693) Background-task completion can sit unconsumed in session_inbox for hours when the wake is a no-op — no retry or reconciliation
- [#75756](https://github.com/anomalyco/opencode/issues/75756) [FEATURE]: implementing new research results from hugging face research (agent mistakes) after 150k chats
- [#75755](https://github.com/anomalyco/opencode/issues/75755) Free tier daily limit never resets; displayed reset time shifts forward on every retry
- [#75751](https://github.com/anomalyco/opencode/issues/75751) Session: interrupt spawns a new model turn that resumes the session's previous plan (stop button loops until session deletion)
- [#75748](https://github.com/anomalyco/opencode/issues/75748) Reconnect OpenCode Console to continue.
- [#65180](https://github.com/anomalyco/opencode/issues/65180) [FEATURE]: stop warming archived sessions and do not re-arm them
- [#75743](https://github.com/anomalyco/opencode/issues/75743) STUCK ON YOU HAVE USED TODAY'S FREE MESSAGES
- [#75742](https://github.com/anomalyco/opencode/issues/75742) Model issue
- [#75739](https://github.com/anomalyco/opencode/issues/75739) [FEATURE]: UTCP integration for external agents to orchestrate OpenCode
- [#75736](https://github.com/anomalyco/opencode/issues/75736) [FEATURE]: Allow to config \goal timeout beyond 30min

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,547 · **Open issues:** 2,657 · **Last push:** <1h ago

On December 24, 2026, there were no new releases for Qwen Code; however, several significant features and fixes were merged. Notably, PR #21807 introduced a managed agent with an external-workspace companion base for enhanced private owner isolation and confirmed recovery. Additionally, PR #22161 included a feature to prevent the appending of dated run logs during auto-memory extraction, improving performance related to memory management. The most significant new issue involves CI failures in the config tests, specifically noted in issue #22101, which may require urgent attention for resolution.

#### ✅ Merged PRs
- [#21807](https://github.com/QwenLM/qwen-code/pull/21807) feat(managed-agent): add external-workspace companion base with private owner isolation and confirmed recovery
- [#22133](https://github.com/QwenLM/qwen-code/pull/22133) feat(inbox): replay policy changes against a fixed set of operator decisions
- [#22164](https://github.com/QwenLM/qwen-code/pull/22164) ci: attribute mid-run triage api_error frames accurately
- [#22163](https://github.com/QwenLM/qwen-code/pull/22163) fix(core): classify length-truncated trailing nameless tool call as MAX_TOKENS
- [#22124](https://github.com/QwenLM/qwen-code/pull/22124) perf(core): compress old events of resident Hosted Sessions
- [#22115](https://github.com/QwenLM/qwen-code/pull/22115) feat(web-shell): add Goal Stages inline flow graph and 4-tab inspector
- [#22161](https://github.com/QwenLM/qwen-code/pull/22161) feat(memory): prevent append-only dated run logs during auto-memory extraction

#### 🐛 New Issues
- [#22101](https://github.com/QwenLM/qwen-code/issues/22101) Main CI failed: Qwen Code CI — src/config/config.video.test.ts > … > registers video_gen on selection without changing image_gen and disable… `status/needs-triage` `type/bug` 💬18
- [#22071](https://github.com/QwenLM/qwen-code/issues/22071) Main CI failed: Managed Agent gate — ManagedSchemaJournalMySqlIT.definitionCommitKeepsScannerOwnershipAndRearmsOnlyWhenEnabled (+11 more) `status/needs-triage` `type/bug` 💬4
- [#22193](https://github.com/QwenLM/qwen-code/issues/22193) chore(web-shell): simplify and slim down experimental Goal Stages UI surface `priority/P3` `category/ui` `scope/web-shell` `type/chore` 💬3
- [#22146](https://github.com/QwenLM/qwen-code/issues/22146) bug(serve): enabling an MCP server that is already connected removes its tools from open sessions `priority/P2` `type/bug` `category/tools` `scope/mcp` 💬3
- [#22126](https://github.com/QwenLM/qwen-code/issues/22126) Feature request: bundled repeat-call protection for stagnant tool sequences in v0.31.0 `priority/P2` `type/feature-request` `category/tools` `scope/core` 💬3
- [#22043](https://github.com/QwenLM/qwen-code/issues/22043) perf(serve): reduce Hosted Harness CPU for densely chunked model streams `priority/P2` `status/needs-triage` `type/feature-request` `category/performance` 💬3
- [#22142](https://github.com/QwenLM/qwen-code/issues/22142) PR #15924 (opt-in stable extraction window for #15493) is mergeable but blocked on workflow approval and maintainer triage `priority/P2` `type/question` `category/performance` `status/ready-for-human` 💬3
- [#22042](https://github.com/QwenLM/qwen-code/issues/22042) perf(managed-agent): reduce repeated history allocations within a Hosted Turn `priority/P2` `type/feature-request` `category/performance` `area: managed` 💬3
- [#22205](https://github.com/QwenLM/qwen-code/issues/22205) Web Shell: open a live Agent Team panel from the conversation `type/feature-request` `roadmap/multi-agent` `scope/web-shell` 💬2
- [#22198](https://github.com/QwenLM/qwen-code/issues/22198) bug(serve): session triage keeps sending queued batches to the model after workspace trust is revoked `priority/P2` `type/bug` `category/security` `daemon` 💬2
- [#22200](https://github.com/QwenLM/qwen-code/issues/22200) bug(serve): Inbox model requests fail on Anthropic-compatible proxies that need Bearer authentication `priority/P2` `type/bug` `category/authentication` 💬2
- [#22055](https://github.com/QwenLM/qwen-code/issues/22055) bug(web-shell): Loading older PR comments puts newer comments ahead of earlier reviews `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬2
- [#22169](https://github.com/QwenLM/qwen-code/issues/22169) LM Studio context overflow errors are not recognized, so compaction never runs `priority/P2` `model/long-context` `type/bug` `category/core` 💬2
- [#22085](https://github.com/QwenLM/qwen-code/issues/22085) bug(core): finish_reason="length" with trailing nameless tool-call fragment throws MALFORMED_TOOL_CALL instead of MAX_TOKENS truncation `priority/P2` `type/bug` `category/core` `scope/content-generation` 💬2
- [#22143](https://github.com/QwenLM/qwen-code/issues/22143) feat(managed-agent): support hierarchical workspace QWEN.md and AGENTS.md per working directory `priority/P2` `type/feature-request` `scope/memory` `area: managed` 💬2
- [#22208](https://github.com/QwenLM/qwen-code/issues/22208) bug(mcp): a runtime MCP add that fails also undoes another add of the same server `priority/P3` `type/bug` `category/tools` `scope/mcp` 💬1
- [#22174](https://github.com/QwenLM/qwen-code/issues/22174) Main CI failed: tui-parity — installed/npm-opentui.test.ts [ installed/npm-opentui.test.ts ] `status/needs-triage` `type/bug` 💬1
- [#22178](https://github.com/QwenLM/qwen-code/issues/22178) Release Failed for v0.31.0-nightly.20261223.ea2b7be1 on 2026-12-23 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#22170](https://github.com/QwenLM/qwen-code/issues/22170) Main CI failed: Qwen Code CI — src/session-portability/import.test.ts > … > regenerates independent IDs for legacy histories and reuses the … `status/needs-triage` `type/bug` 💬1
- [#22160](https://github.com/QwenLM/qwen-code/issues/22160) Main CI failed: Desktop Checks — Desktop Checks > … > Prepare bundled runtime (+6 more) `status/needs-triage` `type/bug`
- [#22176](https://github.com/QwenLM/qwen-code/issues/22176) Main CI failed: SDK Java — ManagedSessionLifecycleTest.completesOnceAnAbandonedWriterLeaseExpires (+3 more) `status/needs-triage` `type/bug`
- [#22177](https://github.com/QwenLM/qwen-code/issues/22177) Main CI failed: Qwen Code CI — src/hosted-package-preparation.test.ts > … > answers a link failure as such, so the preparation can run elsew… (+4 more) `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-23)
- [#22101](https://github.com/QwenLM/qwen-code/issues/22101) Main CI failed: Qwen Code CI — src/config/config.video.test.ts > … > registers video_gen on selection without changing image_gen and disable…
- [#19476](https://github.com/QwenLM/qwen-code/issues/19476) tracking(serve): move qwen serve into its own package, with no behavior change
- [#11847](https://github.com/QwenLM/qwen-code/issues/11847) Session recap (away summary) is always generated in English — no way to match the conversation language
- [#15576](https://github.com/QwenLM/qwen-code/issues/15576) bug(loop): loop_wakeup one-shot silently missed — no turn, no error, session waits indefinitely (0.26.0)
- [#22071](https://github.com/QwenLM/qwen-code/issues/22071) Main CI failed: Managed Agent gate — ManagedSchemaJournalMySqlIT.definitionCommitKeepsScannerOwnershipAndRearmsOnlyWhenEnabled (+11 more)
- [#13908](https://github.com/QwenLM/qwen-code/issues/13908) Web Shell: 4-5 split panes exhaust the per-origin HTTP/1.1 connection pool (6) - "Connection lost: Fetch is aborted" in every pane
- [#12576](https://github.com/QwenLM/qwen-code/issues/12576) Web Shell: bound scheduled-task controller sessions are absent from the session list — discoverability gap (PR #11635 closed unmerged)
- [#17054](https://github.com/QwenLM/qwen-code/issues/17054) [Feature Request] Interactive inline comments / annotations for Plan Mode and generated Markdown documents
- [#21638](https://github.com/QwenLM/qwen-code/issues/21638) feat(memory): prevent append-only dated run logs during auto-memory extraction
- [#22126](https://github.com/QwenLM/qwen-code/issues/22126) Feature request: bundled repeat-call protection for stagnant tool sequences in v0.31.0
- [#22043](https://github.com/QwenLM/qwen-code/issues/22043) perf(serve): reduce Hosted Harness CPU for densely chunked model streams
- [#22142](https://github.com/QwenLM/qwen-code/issues/22142) PR #15924 (opt-in stable extraction window for #15493) is mergeable but blocked on workflow approval and maintainer triage
- [#22042](https://github.com/QwenLM/qwen-code/issues/22042) perf(managed-agent): reduce repeated history allocations within a Hosted Turn
- [#22085](https://github.com/QwenLM/qwen-code/issues/22085) bug(core): finish_reason="length" with trailing nameless tool-call fragment throws MALFORMED_TOOL_CALL instead of MAX_TOKENS truncation
- [#22143](https://github.com/QwenLM/qwen-code/issues/22143) feat(managed-agent): support hierarchical workspace QWEN.md and AGENTS.md per working directory
- [#22174](https://github.com/QwenLM/qwen-code/issues/22174) Main CI failed: tui-parity — installed/npm-opentui.test.ts [ installed/npm-opentui.test.ts ]
- [#22178](https://github.com/QwenLM/qwen-code/issues/22178) Release Failed for v0.31.0-nightly.20261223.ea2b7be1 on 2026-12-23
- [#22170](https://github.com/QwenLM/qwen-code/issues/22170) Main CI failed: Qwen Code CI — src/session-portability/import.test.ts > … > regenerates independent IDs for legacy histories and reuses the …
- [#22160](https://github.com/QwenLM/qwen-code/issues/22160) Main CI failed: Desktop Checks — Desktop Checks > … > Prepare bundled runtime (+6 more)

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#525](https://github.com/anthropics/skills/pull/525) Add pyxel skill for retro game development
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 396,686 · **Open issues:** 9,988 · **Last push:** <1h ago

On December 24, 2026, OpenClaw released version 2026.12.21-beta.2, which features improvements that allow users to access older chats after a failed upgrade and implement automatic update cleanups that retain archived chats missing from the database. Alongside this beta release, 24 pull requests were merged, addressing various fixes including enhancements to chat draft handling, ensuring parent agents remain responsive during cleanup, and resolving error issues related to chat history retrieval. One notable bug reported involves the Android platform, where a saved Tailscale/Serve gateway entry remains disconnected for extended periods following a brief gateway restart. These updates reflect ongoing efforts to refine functionality and user experience ahead of future stable releases.

#### 🚀 New Releases
- [v2026.12.21-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.2) openclaw 2026.12.21-beta.2
- [v2026.12.19](https://github.com/openclaw/openclaw/releases/tag/v2026.12.19) openclaw 2026.12.19

#### ✅ Merged PRs
- [#231698](https://github.com/openclaw/openclaw/pull/231698) fix: keep long pastes in place when replacing text in a chat draft
- [#231703](https://github.com/openclaw/openclaw/pull/231703) fix(test): wait for failure events before reloading chat
- [#231692](https://github.com/openclaw/openclaw/pull/231692) fix: keep turns running when an agent refreshes its sign-in
- [#231492](https://github.com/openclaw/openclaw/pull/231492) fix(codex): keep worker replies when a parent waits and yields together
- [#231612](https://github.com/openclaw/openclaw/pull/231612) fix: tell a polling parent when subagent results are waiting
- [#231645](https://github.com/openclaw/openclaw/pull/231645) fix: keep large session stops from blocking channel saves
- [#231679](https://github.com/openclaw/openclaw/pull/231679) fix: remove the old error from chat after you rewind a failed message
- [#223390](https://github.com/openclaw/openclaw/pull/223390) improve: show audit backlog and uncertain write outcomes
- [#231628](https://github.com/openclaw/openclaw/pull/231628) fix: keep web text from Claude CLI chats out of trusted memory imports
- [#231685](https://github.com/openclaw/openclaw/pull/231685) fix(test): wait for independent session row work to finish
- [#214099](https://github.com/openclaw/openclaw/pull/214099) fix: bring HEARTBEAT.md back when an update fails and rolls back
- [#214099](https://github.com/openclaw/openclaw/pull/214099) fix: bring HEARTBEAT.md back when an update fails and rolls back
- [#231642](https://github.com/openclaw/openclaw/pull/231642) fix: keep parent agents responding to subagent results during cleanup
- [#195909](https://github.com/openclaw/openclaw/pull/195909) fix: avoid missing-reply errors after a delivered tool answer
- [#231678](https://github.com/openclaw/openclaw/pull/231678) perf(agents): cache deterministic absent native GitHub tokens by hosts stamp
- [#221683](https://github.com/openclaw/openclaw/pull/221683) feat(minimax): add DeepSeek-Flash to Token Plan catalog
- [#209599](https://github.com/openclaw/openclaw/pull/209599) fix: move to the fallback model when a Z.AI plan limit is hit, even without an error message
- [#231675](https://github.com/openclaw/openclaw/pull/231675) feat(abliteration): add Arlen-1 and Large Flash v2
- [#188327](https://github.com/openclaw/openclaw/pull/188327) fix(workboard): scope lifecycle hydration to linked cards
- [#231649](https://github.com/openclaw/openclaw/pull/231649) fix(subagents): keep stopped parents from waking after a restart
- [#231674](https://github.com/openclaw/openclaw/pull/231674) fix(test): stop a slow agent deletion from failing the two-operator readiness test
- [#231663](https://github.com/openclaw/openclaw/pull/231663) fix: show billing errors once in automation details
- [#231665](https://github.com/openclaw/openclaw/pull/231665) perf(knowledge): skip link parsing for plain records
- [#231661](https://github.com/openclaw/openclaw/pull/231661) fix(test): expect Google Vertex in the Google plugin's audio provider contract
- [#231654](https://github.com/openclaw/openclaw/pull/231654) fix: keep the Gateway responsive when agents look up a session by key
- [#231656](https://github.com/openclaw/openclaw/pull/231656) fix: stop the phone model picker test from failing on busy CI runners
- [#231276](https://github.com/openclaw/openclaw/pull/231276) fix(gateway): adopt the first saved authentication token
- [#228558](https://github.com/openclaw/openclaw/pull/228558) fix(web-fetch): keep escaped backticks literal in Markdown text mode
- [#231648](https://github.com/openclaw/openclaw/pull/231648) fix(update): stop update status from reporting a recovered Gateway as stopped
- [#231625](https://github.com/openclaw/openclaw/pull/231625) fix: avoid database overload when stopping a long queue
- [#231336](https://github.com/openclaw/openclaw/pull/231336) fix: keep the installed CLI when uninstalling state only
- [#231638](https://github.com/openclaw/openclaw/pull/231638) fix(ai): refresh cost breakdowns without replacing billed totals
- [#231647](https://github.com/openclaw/openclaw/pull/231647) fix(test): stop unrelated Gateway timers from failing the OpenResponses keepalive test
- [#231634](https://github.com/openclaw/openclaw/pull/231634) fix(control-ui): recover the conversation when notice content fails to load
- [#230849](https://github.com/openclaw/openclaw/pull/230849) docs: add OpenClaw 2026.12.19 patch release notes
- [#231631](https://github.com/openclaw/openclaw/pull/231631) fix: stop the dependency check on main from failing on an unused Usage export
- [#231570](https://github.com/openclaw/openclaw/pull/231570) fix: deliver the restart confirmation when an agent's database is slow to start
- [#231555](https://github.com/openclaw/openclaw/pull/231555) fix: start nothing new for a person removed from sign-in
- [#231603](https://github.com/openclaw/openclaw/pull/231603) fix(chat): show errors once in the transcript instead of above the composer
- [#231441](https://github.com/openclaw/openclaw/pull/231441) fix(ios): end collapsed long messages on a complete line
- [#231590](https://github.com/openclaw/openclaw/pull/231590) fix(usage): avoid reading unrelated archives when refreshing one chat
- [#231623](https://github.com/openclaw/openclaw/pull/231623) fix(test): let session file name searches finish on slow CI hosts
- [#199574](https://github.com/openclaw/openclaw/pull/199574) fix(sessions): sessions_list returns active sessions when archived is the string "true"
- [#231620](https://github.com/openclaw/openclaw/pull/231620) fix: prevent Gateway freezes when stopping sessions with many subagents
- [#231541](https://github.com/openclaw/openclaw/pull/231541) feat: choose where GitHub links open in the Control UI
- [#229658](https://github.com/openclaw/openclaw/pull/229658) docs: clarify when Teams thread replies are included in history
- [#231232](https://github.com/openclaw/openclaw/pull/231232) fix: start the Gateway on macOS when the profile name has a capital letter
- [#231279](https://github.com/openclaw/openclaw/pull/231279) fix: find full-width chat text in either letter case
- [#229815](https://github.com/openclaw/openclaw/pull/229815) feat(google): add google-vertex ADC audio media-understanding provider
- [#231588](https://github.com/openclaw/openclaw/pull/231588) improve: name Gateway PostgreSQL sessions after their store and process
- [#230936](https://github.com/openclaw/openclaw/pull/230936) fix: keep messages canceled by a session reset from running after restart
- [#231498](https://github.com/openclaw/openclaw/pull/231498) fix(macos): let Peekaboo click controls in apps you’ve approved
- [#231611](https://github.com/openclaw/openclaw/pull/231611) fix: keep session file checks reliable during slow lookups
- [#231473](https://github.com/openclaw/openclaw/pull/231473) fix: make an installed plugin the default for its tools however you install it
- [#211479](https://github.com/openclaw/openclaw/pull/211479) feat(minimax): add MiniMax-M4
- [#230666](https://github.com/openclaw/openclaw/pull/230666) chore(release): close out 2026.12.18 on main
- [#231518](https://github.com/openclaw/openclaw/pull/231518) feat: let admins set up OpenClaw ID v2 through Tailscale or Cloudflare Access
- [#230695](https://github.com/openclaw/openclaw/pull/230695) fix: keep shell command approvals tied to the program that runs
- [#231601](https://github.com/openclaw/openclaw/pull/231601) chore: allow catalog discovery in the Codex logout recovery test
- [#231602](https://github.com/openclaw/openclaw/pull/231602) fix: stop the MCP server details test from failing on busy CI runners
- [#231593](https://github.com/openclaw/openclaw/pull/231593) fix: keep newer Slack messages after stop
- [#231530](https://github.com/openclaw/openclaw/pull/231530) fix(chat): offer timed retry for Claude Code limits
- [#231445](https://github.com/openclaw/openclaw/pull/231445) fix: keep completed tool work when a rate limit interrupts a turn
- [#225221](https://github.com/openclaw/openclaw/pull/225221) fix: let manual setup check a provider before the first settings write
- [#231567](https://github.com/openclaw/openclaw/pull/231567) fix: keep long chats from delaying other chats when an agent pauses
- [#231595](https://github.com/openclaw/openclaw/pull/231595) fix: keep recommended choices readable in the Ask OpenClaw side panel
- [#231587](https://github.com/openclaw/openclaw/pull/231587) fix: keep deleted chats out of private recall when a conversation restarts
- [#230908](https://github.com/openclaw/openclaw/pull/230908) fix: keep sent chat images visible on slow connections
- [#231594](https://github.com/openclaw/openclaw/pull/231594) fix: keep docs runtime checks working with colored output
- [#231280](https://github.com/openclaw/openclaw/pull/231280) fix: resume an interrupted turn after a restart when access checks are not ready yet
- [#231481](https://github.com/openclaw/openclaw/pull/231481) feat: filter the Plugins page from a button beside the settings gear
- [#231509](https://github.com/openclaw/openclaw/pull/231509) improve: reduce memory use when chats keep local MCP tools open on macOS
- [#231569](https://github.com/openclaw/openclaw/pull/231569) fix: keep replying when you send another message while chat history is being repaired
- [#231428](https://github.com/openclaw/openclaw/pull/231428) fix: deliver one-time automation answers even when late
- [#230935](https://github.com/openclaw/openclaw/pull/230935) fix: stop blaming openclaw.json when OpenClaw can't access its state database
- [#231391](https://github.com/openclaw/openclaw/pull/231391) fix: avoid reporting zero unread chats when history moves between pages
- [#211574](https://github.com/openclaw/openclaw/pull/211574) fix: deliver Feishu Bitable comment notifications to the agent
- [#231574](https://github.com/openclaw/openclaw/pull/231574) fix(tui): keep queued messages when stopping the active turn
- [#231549](https://github.com/openclaw/openclaw/pull/231549) perf(gateway): keep the session search vocabulary across subagent updates
- [#231568](https://github.com/openclaw/openclaw/pull/231568) docs(update): say which nodes an explicit update can move back
- [#229670](https://github.com/openclaw/openclaw/pull/229670) fix: avoid loading large tool results when opening Files
- [#231559](https://github.com/openclaw/openclaw/pull/231559) fix: stabilize stale-chat browser checks on slow storage
- [#231556](https://github.com/openclaw/openclaw/pull/231556) fix: let you delete an idle chat while another gets a reply after an upgrade
- [#231563](https://github.com/openclaw/openclaw/pull/231563) test(ui): stop the modal tooltip Escape test waiting on animation frames
- [#231554](https://github.com/openclaw/openclaw/pull/231554) improve(test): reuse converted test files when switching between worker builds
- [#231562](https://github.com/openclaw/openclaw/pull/231562) docs: clarify which queued messages pause after Stop
- [#231529](https://github.com/openclaw/openclaw/pull/231529) fix(update): let the node run the version an explicit update installed
- [#212762](https://github.com/openclaw/openclaw/pull/212762) fix: warn when a restored backup leaves agent workspace paths pointing nowhere
- [#210381](https://github.com/openclaw/openclaw/pull/210381) fix: pass the session id to Discord slash plugin commands
- [#231545](https://github.com/openclaw/openclaw/pull/231545) fix: show where to enable extra usage when Claude CLI refuses a request
- [#231485](https://github.com/openclaw/openclaw/pull/231485) fix(whatsapp): deliver DMs from allowed numbers when WhatsApp sends only a hidden ID
- [#229819](https://github.com/openclaw/openclaw/pull/229819) feat: let plugins offer actions on individual assistant answers
- [#231542](https://github.com/openclaw/openclaw/pull/231542) refactor(update): remove checks that can no longer apply
- [#231532](https://github.com/openclaw/openclaw/pull/231532) fix(chat): open model choices from a failed reply on mobile
- [#231543](https://github.com/openclaw/openclaw/pull/231543) fix(discord): show the original file name when an attachment can't be sent
- [#231546](https://github.com/openclaw/openclaw/pull/231546) fix: keep catalog reload tests stable on busy hosts
- [#229522](https://github.com/openclaw/openclaw/pull/229522) fix(onboard): let back leave a provider's first setup question
- [#221793](https://github.com/openclaw/openclaw/pull/221793) fix(config): refuse config set replacements that drop entry-map siblings
- [#231535](https://github.com/openclaw/openclaw/pull/231535) fix: keep service-worker activation tests from blocking installation
- [#231443](https://github.com/openclaw/openclaw/pull/231443) fix(subagents): keep a yielded task open while its command still runs
- [#231540](https://github.com/openclaw/openclaw/pull/231540) fix: stop the chat preload test from failing on slow CI runners
- [#231504](https://github.com/openclaw/openclaw/pull/231504) fix: wrap long lines in text and log files on phones
- [#231534](https://github.com/openclaw/openclaw/pull/231534) fix: preserve cancellation during native model discovery
- [#231500](https://github.com/openclaw/openclaw/pull/231500) fix: restore the thinking-test dead-export check
- [#227614](https://github.com/openclaw/openclaw/pull/227614) fix(memory-wiki): recognize frontmatter after a UTF-8 BOM
- [#201577](https://github.com/openclaw/openclaw/pull/201577) fix(onboard): reject token auth under Tailscale Funnel with accurate guidance
- [#229572](https://github.com/openclaw/openclaw/pull/229572) fix: keep Signal and WhatsApp markdown tables in bullets mode by default
- [#231356](https://github.com/openclaw/openclaw/pull/231356) fix: keep long requests intact in nested Claude CLI forks
- [#201722](https://github.com/openclaw/openclaw/pull/201722) fix(tmux): report when a pane cannot be read
- [#230958](https://github.com/openclaw/openclaw/pull/230958) fix: point missing web search setup to the Plugins page
- [#231491](https://github.com/openclaw/openclaw/pull/231491) fix: keep Control UI release builds within the CSS size limit
- [#231472](https://github.com/openclaw/openclaw/pull/231472) fix: keep read-only requests read-only across Gateway restarts
- [#230289](https://github.com/openclaw/openclaw/pull/230289) fix: find skills and tools by a Chinese word inside a longer phrase
- [#231528](https://github.com/openclaw/openclaw/pull/231528) fix: stop chat archiving tests failing on a busy machine
- [#231508](https://github.com/openclaw/openclaw/pull/231508) fix: keep the right account when choosing a media model by an alias
- [#231477](https://github.com/openclaw/openclaw/pull/231477) fix: resume Codex tasks after a Gateway restart while a tool is running
- [#231393](https://github.com/openclaw/openclaw/pull/231393) improve: use less CPU when sending updates for chats with subagents
- [#231425](https://github.com/openclaw/openclaw/pull/231425) fix(gateway): keep queued messages when another restart prevents admission
- [#230921](https://github.com/openclaw/openclaw/pull/230921) fix: show how to move the Gateway service to your upgraded Node
- [#231510](https://github.com/openclaw/openclaw/pull/231510) fix: stop telling people to resend files the reply couldn't deliver
- [#225837](https://github.com/openclaw/openclaw/pull/225837) fix: refuse Nace score questions with more than 10 levels before sending them
- [#229303](https://github.com/openclaw/openclaw/pull/229303) fix: avoid false worktree stalls when Git maintenance is deferred
- [#231499](https://github.com/openclaw/openclaw/pull/231499) fix: keep other people's access requests waiting when you approve one
- [#231470](https://github.com/openclaw/openclaw/pull/231470) fix: keep automation history readable after its workspace is recreated
- [#201721](https://github.com/openclaw/openclaw/pull/201721) fix(skills): accept quoted field names when validating skills
- [#231112](https://github.com/openclaw/openclaw/pull/231112) improve: let a plugin's own board fill the session dashboard
- [#230837](https://github.com/openclaw/openclaw/pull/230837) fix: keep session counts and archiving fast on SQLite 3.55
- [#231462](https://github.com/openclaw/openclaw/pull/231462) fix: keep Skills and Plugins pages from loading chat code
- [#231501](https://github.com/openclaw/openclaw/pull/231501) fix: update the Goal access test for work that stops when a role is lowered
- [#228882](https://github.com/openclaw/openclaw/pull/228882) Don't deadlock the Gateway for 5 minutes during mixed plugin and channel hot reloads
- [#231486](https://github.com/openclaw/openclaw/pull/231486) docs: let signed-in people ask an owner or accept an invitation without signing in again
- [#230125](https://github.com/openclaw/openclaw/pull/230125) fix(cli): reject conflicting transcript export options before writing files
- [#231495](https://github.com/openclaw/openclaw/pull/231495) fix(models): keep Daybreak access when a model sets its reasoning defaults
- [#231497](https://github.com/openclaw/openclaw/pull/231497) chore(i18n): refresh native locales
- [#230929](https://github.com/openclaw/openclaw/pull/230929) fix(onboard): explain that activating a replacement key needs the Gateway stopped
- [#231379](https://github.com/openclaw/openclaw/pull/231379) fix(update): keep a terminal Gateway running in its terminal after an update
- [#231483](https://github.com/openclaw/openclaw/pull/231483) fix: show new messages sooner when you switch chats
- [#230825](https://github.com/openclaw/openclaw/pull/230825) feat: use hosted web search on Anthropic Messages routes
- [#230930](https://github.com/openclaw/openclaw/pull/230930) fix: let local Ollama chats work when `ollama-local` is set only in config
- [#231340](https://github.com/openclaw/openclaw/pull/231340) fix: give claw owners 30 minutes to approve a member's device
- [#231467](https://github.com/openclaw/openclaw/pull/231467) docs: keep new Templates on the host tool policy unless asked
- [#231442](https://github.com/openclaw/openclaw/pull/231442) fix(usage): avoid worker heap false positives, 100k checkpoint loads, and redundant pageSummary recounts
- [#231460](https://github.com/openclaw/openclaw/pull/231460) fix: keep shortened names joined to their ending
- [#230928](https://github.com/openclaw/openclaw/pull/230928) fix: stop asking signed-in users to sign in when they choose a native model
- [#231345](https://github.com/openclaw/openclaw/pull/231345) fix(telegram): keep the answer visible when the final reply has only buttons
- [#216206](https://github.com/openclaw/openclaw/pull/216206) fix: use underlined headings as wiki page titles
- [#230992](https://github.com/openclaw/openclaw/pull/230992) fix: keep microphone recordings on the approved account during retries

#### 🐛 New Issues
- [#231110](https://github.com/openclaw/openclaw/issues/231110) [Bug]: Android — saved Tailscale/Serve gateway entry stays disconnected for hours after a brief gateway restart; only a network change (airplane mode) recovers it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬8
- [#231424](https://github.com/openclaw/openclaw/issues/231424) [Bug]: Codex runtime uses ~10x the input tokens of OpenClaw Default with a large MCP catalog and no tool calls `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#230957](https://github.com/openclaw/openclaw/issues/230957) [Bug]: Block streaming: when one block reply takes over 15 s to send, later blocks are skipped and the final reply is suppressed (silent truncation) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#231159](https://github.com/openclaw/openclaw/issues/231159) [Bug]: Host read preflight can exhaust the Gateway libuv filesystem pool on a stalled external volume `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬3
- [#231392](https://github.com/openclaw/openclaw/issues/231392) Scheduled Control UI build is 2 bytes over its CSS size limit `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🧂 unranked krab` 💬3
- [#231177](https://github.com/openclaw/openclaw/issues/231177) Embedded setup-inference probe fails with RangeError "Invalid array length", which propagates to openclaw.chat as UNAVAILABLE `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬3
- [#231079](https://github.com/openclaw/openclaw/issues/231079) [Bug]: chat.history returns ERR_INVALID_STATE on Mac and iOS, and retiring a CLI history index can reproduce the same error `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬3
- [#231662](https://github.com/openclaw/openclaw/issues/231662) Cloud worker workspace reconciliation reports keep-local conflicts every turn for staged inputs and output files `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#231687](https://github.com/openclaw/openclaw/issues/231687) [Bug]: Session update burst test fails when the CI machine is busy `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬2
- [#231412](https://github.com/openclaw/openclaw/issues/231412) [Bug]: automations add silently drops blank --session-key and saves an isolated job `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#231315](https://github.com/openclaw/openclaw/issues/231315) [Bug]: State-only uninstall deletes the Linux install-cli.sh CLI and private Node `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231632](https://github.com/openclaw/openclaw/issues/231632) [Bug]: Discord Components v2 button replies deliver successfully but fail transcript mirroring under explicit multi-agent ownership `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231507](https://github.com/openclaw/openclaw/issues/231507) [Feature]: Send trace context to HTTP MCP servers `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#231246](https://github.com/openclaw/openclaw/issues/231246) Pending trial after rollback to an npm Gateway with no matching update row `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#231533](https://github.com/openclaw/openclaw/issues/231533) [Bug]: Choosing a native model during a configuration change reports a generic stale-owner error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `impact:auth-provider` 💬2
- [#231417](https://github.com/openclaw/openclaw/issues/231417) Scheduled dependency check reports an unused SSE keepalive export on main `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#231317](https://github.com/openclaw/openclaw/issues/231317) Closing several agent databases can fail with "database is locked" on slow storage `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#231370](https://github.com/openclaw/openclaw/issues/231370) [Bug]: Automatic compaction retries only the rate-limited model and ignores configured fallbacks `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#231357](https://github.com/openclaw/openclaw/issues/231357) [Bug]: Update preview with an invalid config leaves SQLite files in the state directory `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬2
- [#230978](https://github.com/openclaw/openclaw/issues/230978) [Bug]: Codex `thread/settings/updated` handler intermittently fails on new sessions: "Session currency changed while awaiting its native grant" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬2
- [#231311](https://github.com/openclaw/openclaw/issues/231311) [Bug]: Learn from Memory makes one Git commit per fact, so imports slow down and .git grows to gigabytes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231292](https://github.com/openclaw/openclaw/issues/231292) [Bug]: Custom-provider onboarding leaves new model hidden when a per-agent modelPolicy.allow exists `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231199](https://github.com/openclaw/openclaw/issues/231199) [Bug]: `openclaw update --channel extended-stable` hides the database mismatch and recommends an `npm i -g` command that leaves the Gateway unable to start `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#230990](https://github.com/openclaw/openclaw/issues/230990) [Bug]: `openclaw update` never takes effect on a machine that only runs a foreground `openclaw node run`: it prepares a release that waits for a Gateway start `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231268](https://github.com/openclaw/openclaw/issues/231268) Plugin ClawHub New workflow fails before planning because tsx is not found `P2` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#231260](https://github.com/openclaw/openclaw/issues/231260) Signal group announces always end deliveryStatus unknown: the send reports a bare group id, the target is group:<id> `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#231644](https://github.com/openclaw/openclaw/issues/231644) Android says "tool outcomes unknown" after Claude CLI runs tools in parallel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231706](https://github.com/openclaw/openclaw/issues/231706) Workboard imports Kysely without declaring it as a runtime dependency `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231700](https://github.com/openclaw/openclaw/issues/231700) [Bug]: Gateway preflight watchdog test can miss the first stalled summary `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬1
- [#231701](https://github.com/openclaw/openclaw/issues/231701) Subagent follow-up checks can inspect a dead command from a previous case `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231436](https://github.com/openclaw/openclaw/issues/231436) [Bug]: Routine OAuth token refresh on an agent-local profile retires in-flight turns with "MCP authorization was disconnected or replaced" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#231691](https://github.com/openclaw/openclaw/issues/231691) Blank tool call browser test fails intermittently on main `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231683](https://github.com/openclaw/openclaw/issues/231683) [Bug]: Changing the proxy sign-in list locks out people who keep access and switches off their automations `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#231677](https://github.com/openclaw/openclaw/issues/231677) [Bug]: Failed reply error stays in the chat after rewinding the message `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#231682](https://github.com/openclaw/openclaw/issues/231682) Bug: reply watchdog `terminal_unreleased` at `embedded-registered-resources` wedges session; follow-ups get replies=0 (2026.12.11) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#231584](https://github.com/openclaw/openclaw/issues/231584) [Bug]: Claude CLI chat turns are saved without `turnTainted` after a web tool call `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#231640](https://github.com/openclaw/openclaw/issues/231640) Cleaning up a finished subagent can interrupt another subagent’s result `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231536](https://github.com/openclaw/openclaw/issues/231536) [Bug]: A message starts a chat's saved restart work before the sender's access is checked `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#231600](https://github.com/openclaw/openclaw/issues/231600) MCP server details browser test sometimes fails after clicking Close `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231676](https://github.com/openclaw/openclaw/issues/231676) A parent agent can miss its chance to answer after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231673](https://github.com/openclaw/openclaw/issues/231673) [Bug]: Two-operator agent readiness test fails on slow CI runners when a create is deferred `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#231668](https://github.com/openclaw/openclaw/issues/231668) Strict mainline drift checks recommend a command that leaves the PR base unchanged `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231659](https://github.com/openclaw/openclaw/issues/231659) Plugin contract check fails on main because it does not expect google-vertex `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231655](https://github.com/openclaw/openclaw/issues/231655) Phone model picker browser test sometimes fails after tapping a provider `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#231599](https://github.com/openclaw/openclaw/issues/231599) Rolling a full session trace rewrites the retained history on every flush `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#231636](https://github.com/openclaw/openclaw/issues/231636) Cloud worker workspace recovery wedges session after EPERM rename and rollback patch does not apply `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#231637](https://github.com/openclaw/openclaw/issues/231637) Control UI shows “Replying to” in a one-person chat with a linked channel account `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231635](https://github.com/openclaw/openclaw/issues/231635) [Bug]: OpenResponses keepalive test fails intermittently in Gateway CI `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#231633](https://github.com/openclaw/openclaw/issues/231633) [Bug]: Chat stays on its loading placeholder when notice content fails to load `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231630](https://github.com/openclaw/openclaw/issues/231630) [Bug]: Dependency check on main fails on an unused Usage export `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231526](https://github.com/openclaw/openclaw/issues/231526) [Bug]: Gateway restart confirmation stays pending after the target agent’s database becomes ready `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231626](https://github.com/openclaw/openclaw/issues/231626) secrets configure in a non-interactive shell prints a doubled period and points at a read-only remedy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231440](https://github.com/openclaw/openclaw/issues/231440) iOS: long messages you sent are cut in the middle of a word when collapsed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231622](https://github.com/openclaw/openclaw/issues/231622) [Bug]: Session file link tests can fail on busy CI hosts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231156](https://github.com/openclaw/openclaw/issues/231156) [Bug]: On macOS, a profile name with a capital letter (such as `Work`) stops the Gateway from starting since 2026.11.5, and `openclaw update` still reports success `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231614](https://github.com/openclaw/openclaw/issues/231614) [Bug]: running doctor --fix right after an update can keep the Gateway down for over five minutes `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231616](https://github.com/openclaw/openclaw/issues/231616) [Docs Bug]: Plugin dependency remedy lists an offline-only command and misstates what the load error names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231605](https://github.com/openclaw/openclaw/issues/231605) Upgrading can switch existing scheduled jobs from ChatGPT to a paid OpenAI API key `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231506](https://github.com/openclaw/openclaw/issues/231506) [Feature]: Retention setting for Doctor's PostgreSQL server recovery captures `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231527](https://github.com/openclaw/openclaw/issues/231527) [Bug]: A delayed channel /stop can cancel newer work, including in another linked chat `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#231579](https://github.com/openclaw/openclaw/issues/231579) Ask OpenClaw wraps “Talk to my agent” almost one letter per line in the desktop side panel `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231557](https://github.com/openclaw/openclaw/issues/231557) [Bug]: Chat goes blank while scrolling a long conversation `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#231573](https://github.com/openclaw/openclaw/issues/231573) [Bug]: Private recall brings back a deleted chat when I message the same contact again `bug` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#231583](https://github.com/openclaw/openclaw/issues/231583) [Bug]: PR preparation fails on sparse checkouts containing injected skill overlays `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231581](https://github.com/openclaw/openclaw/issues/231581) [Bug]: Telegram group messages posted while the bot is answering are missing from the next mention `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#231578](https://github.com/openclaw/openclaw/issues/231578) [Bug]: Telegram creator cannot clear reauthorizationRequired by re-saving an unchanged tool cap after an operator edit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231577](https://github.com/openclaw/openclaw/issues/231577) Two quick messages to an existing chat right after the Gateway starts both disappear without a reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231551](https://github.com/openclaw/openclaw/issues/231551) fix(models): non-TTY auth refusal suggests a paste-token command that fails without --agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231548](https://github.com/openclaw/openclaw/issues/231548) [Bug]: First chat message can show “Not sent” after saving appearance preferences `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#231561](https://github.com/openclaw/openclaw/issues/231561) [Feature]: Send native file attachments from private Google Chat bots `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231544](https://github.com/openclaw/openclaw/issues/231544) [Feature]: Let agents use MCP tools that take minutes to finish `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231560](https://github.com/openclaw/openclaw/issues/231560) [Feature]: Support reversible offline agent ID renames for non-default agents `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231102](https://github.com/openclaw/openclaw/issues/231102) [Bug]: WhatsApp DM from a number in allowFrom is never delivered when it arrives with only a LID `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#231550](https://github.com/openclaw/openclaw/issues/231550) [Feature]: Let `openclaw wiki ingest` take a list of files and compile the vault once `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231539](https://github.com/openclaw/openclaw/issues/231539) Chat preload browser test fails when the saved chat copy is written slowly `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231479](https://github.com/openclaw/openclaw/issues/231479) [fw10] install.ps1 skips the Gateway refresh on Windows PowerShell 5.1 when the CLI prints a warning `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231455](https://github.com/openclaw/openclaw/issues/231455) Home sidebar messages don't tell the agent which page is open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231328](https://github.com/openclaw/openclaw/issues/231328) [Bug]: Apple Watch chat shows raw tool results as OpenClaw messages `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231520](https://github.com/openclaw/openclaw/issues/231520) [Bug]: Scheduled Security Review fails when a pull request's CI is rerun `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231515](https://github.com/openclaw/openclaw/issues/231515) [Bug]: Telegram for iOS shows a flat waveform on some voice notes from the Local CLI TTS provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231514](https://github.com/openclaw/openclaw/issues/231514) [Bug]: WebChat sends small HEIC images unchanged to OpenAI ChatGPT Responses while larger images work `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231476](https://github.com/openclaw/openclaw/issues/231476) [Bug]: Text update dry-run prints the same Node.js security advisory twice on stdout `security` `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#231502](https://github.com/openclaw/openclaw/issues/231502) [Bug]: Android chat shows Claude's internal compaction summary as a long "System" message `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231461](https://github.com/openclaw/openclaw/issues/231461) Skills and Plugins pages download the chat renderer they don't use `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#231482](https://github.com/openclaw/openclaw/issues/231482) [Bug]: Goal authority test fails on main after a role is lowered mid-turn `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231493](https://github.com/openclaw/openclaw/issues/231493) [Feature]: Trace and name the Gateway's PostgreSQL statements `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231489](https://github.com/openclaw/openclaw/issues/231489) fix: `channels remove` opens the interactive picker in a non-interactive shell `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231487](https://github.com/openclaw/openclaw/issues/231487) Offer Microsoft Web IQ search on supported Azure GPT Responses deployments `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231474](https://github.com/openclaw/openclaw/issues/231474) [Bug]: JSONL paths with a dot after the line selector fail in path resolve and set `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231459](https://github.com/openclaw/openclaw/issues/231459) Shortened names show an uneven gap after the ellipsis `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231375](https://github.com/openclaw/openclaw/issues/231375) [Bug]: Control UI GPT-Live Talk flickers: live voice captions duplicate persisted messages and reflow at finalize `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#231463](https://github.com/openclaw/openclaw/issues/231463) [Bug]: Android effort dial points left of center at Xhigh and never reaches the red end `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#231400](https://github.com/openclaw/openclaw/issues/231400) Long MCP server names look identical beside their switches `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#231401](https://github.com/openclaw/openclaw/issues/231401) Devices with similar names look identical in Systems `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#231305](https://github.com/openclaw/openclaw/issues/231305) Memory stays “unavailable” after a restarted Knowledge import finishes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231453](https://github.com/openclaw/openclaw/issues/231453) [Bug]: Built-in `fable` alias still selects Fable 5.1 after the Fable 5.2 release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231457](https://github.com/openclaw/openclaw/issues/231457) Account menu shortcut badge test fails intermittently `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231438](https://github.com/openclaw/openclaw/issues/231438) [Bug]: iOS build fails SwiftLint on main in ChatGatewayPayloadCodec `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231448](https://github.com/openclaw/openclaw/issues/231448) Agent header keeps a red 'failed' triangle for days after one usage-limit stop; automation results never clear it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231451](https://github.com/openclaw/openclaw/issues/231451) [Bug]: The Stale workflow stops its scan after posting its own notice `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231449](https://github.com/openclaw/openclaw/issues/231449) Control UI: inactive chats in split view look faded `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#231446](https://github.com/openclaw/openclaw/issues/231446) [Feature]: Trace background OpenRouter image requests to the originating tool call `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#231350](https://github.com/openclaw/openclaw/issues/231350) [fw10] Setup can print "Config last-known-good baseline advance did not settle" because the retry re-reads a cached snapshot `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231435](https://github.com/openclaw/openclaw/issues/231435) [Bug]: Prompt-cache invalidation persists in 2026.12.18 — assistant-envelope finalization and late-input content merges still break the append-only fingerprint (W1/W2) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#231432](https://github.com/openclaw/openclaw/issues/231432) [Feature]: Preflight compatibility checks and preparation before agent-driven updates stop the gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231419](https://github.com/openclaw/openclaw/issues/231419) [Bug]: Background command results are lost when all Claude CLI sessions are busy `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#231322](https://github.com/openclaw/openclaw/issues/231322) [Bug]: skills.status does not answer while files under a watched skill root keep changing (scanDirtySources waits for every source to be clean) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231421](https://github.com/openclaw/openclaw/issues/231421) Mobile composer attachment test fails when the attachment renderer loads slowly `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231399](https://github.com/openclaw/openclaw/issues/231399) Long branch names look identical in the New Session branch picker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231352](https://github.com/openclaw/openclaw/issues/231352) CI: ios-build often stalls on the hosted runner before iOS tests report a result `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:current-main-repro` 💬1
- [#231364](https://github.com/openclaw/openclaw/issues/231364) [Bug]: Compiled worker cache tests fail intermittently in main CI `bug` `P3` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` 💬1
- [#231410](https://github.com/openclaw/openclaw/issues/231410) Only one of several first messages sent together to a new chat runs `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231398](https://github.com/openclaw/openclaw/issues/231398) Desktop source IDs lose their beginning in the Desktop chooser `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231365](https://github.com/openclaw/openclaw/issues/231365) Windows CI can time out in the relocated worker archive tests `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬1
- [#231351](https://github.com/openclaw/openclaw/issues/231351) [Bug]: Notices above the iOS composer are narrower than the composer `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231402](https://github.com/openclaw/openclaw/issues/231402) Home sidebar repeats the main session and shifts the layout in split view `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231387](https://github.com/openclaw/openclaw/issues/231387) [Bug]: Automations page says "No automations yet" while disconnected `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231382](https://github.com/openclaw/openclaw/issues/231382) [Bug]: plugin install recovery hints drop the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231372](https://github.com/openclaw/openclaw/issues/231372) Chat loses the recovery instructions when a session worktree is unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231377](https://github.com/openclaw/openclaw/issues/231377) [Bug]: The branch-demand benchmark times out on a visible injected message `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230993](https://github.com/openclaw/openclaw/issues/230993) [fw10] Onboarding: after "model was not found", the terminal points to the OpenClaw app instead of the retry in the list below `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231376](https://github.com/openclaw/openclaw/issues/231376) [Bug]: Spawn broker fallback tests fail on hosts with less than 8 GiB of memory `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231164](https://github.com/openclaw/openclaw/issues/231164) [Bug] iPhone chat shows /btw question but no reply or error when Gateway rejects the side question `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231347](https://github.com/openclaw/openclaw/issues/231347) [Bug]: Git update blocks the serving Gateway during publishStaging’s synchronous directory walk `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#231339](https://github.com/openclaw/openclaw/issues/231339) [Bug]: Windows Doctor lint fails SQLite snapshot cleanup with OpenClaw and Codex 2026.12.18 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#231341](https://github.com/openclaw/openclaw/issues/231341) [Bug]: Scheduled commands fail to start when --command-cwd begins with ~/ `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231163](https://github.com/openclaw/openclaw/issues/231163) [Bug] Codex /btw rejects even a text-only side question with the built-in coding profile (2026.12.18) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231056](https://github.com/openclaw/openclaw/issues/231056) [Bug]: GitHub links followed by Chinese text open a local chat instead of GitHub `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231312](https://github.com/openclaw/openclaw/issues/231312) [Bug]: logs --port silently reads the local file when config is malformed despite explicit Gateway credentials `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231310](https://github.com/openclaw/openclaw/issues/231310) [Feature]: Import Claude.ai chat exports into Memory Wiki `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#231290](https://github.com/openclaw/openclaw/issues/231290) Update custody test times out on busy Bun runners `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#231301](https://github.com/openclaw/openclaw/issues/231301) Releases fail while ClawHub is still checking a newly published plugin `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#231125](https://github.com/openclaw/openclaw/issues/231125) [Bug]: Built Gateway shutdown test fails intermittently on main `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#231284](https://github.com/openclaw/openclaw/issues/231284) [Feature]: Expose consistent host-resolved invocation context to plugin tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#231273](https://github.com/openclaw/openclaw/issues/231273) [Feature]: Inbound WhatsApp voice calls using Gateway realtime Talk (regular account, OAuth) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1

#### 🔒 Closed Issues
- [#187811](https://github.com/openclaw/openclaw/issues/187811) [Feature]: Workboard lifecycle sweep reloads every card and all child tables every 60 s
- [#227686](https://github.com/openclaw/openclaw/issues/227686) [Docs Bug]: Google docs name gemini-4-carbon as the setup default, but stable 2026.12.17 sets up gemini-4-argon
- [#217125](https://github.com/openclaw/openclaw/issues/217125) [Bug]: OpenAI model discovery uses an audio-only API-key profile for a custom transcription endpoint and reports it as rejected
- [#209598](https://github.com/openclaw/openclaw/issues/209598) [Bug]: Z.AI plan-window 429 with no message body is retried as a short rate limit, delaying the fallback
- [#227114](https://github.com/openclaw/openclaw/issues/227114) [Docs Bug]: Exec approvals docs tell users to set `allowAlways: false`, but 2026.12.17 drops the setting and still offers Always allow
- [#221764](https://github.com/openclaw/openclaw/issues/221764) [Bug]: `config set` silently deletes sibling entries from per-agent models, channel accounts, MCP servers, and secret providers
- [#230196](https://github.com/openclaw/openclaw/issues/230196) [Docs Bug]: The pnpm install tab does not say that `openclaw@latest` can resolve to the previous release right after a release, or that `pnpm add -g` needs `pnpm setup` first
- [#229713](https://github.com/openclaw/openclaw/issues/229713) Bug: validateJsonSchemaValue rejects string-form integer/number/boolean args
- [#227678](https://github.com/openclaw/openclaw/issues/227678) [Docs Bug]: Docs tell stable users to set agents.entries.<id>.publicCard, which 2026.12.15 rejects
- [#227136](https://github.com/openclaw/openclaw/issues/227136) [Docs Bug]: Cron docs tell stable users to set cron.labelResults, which 2026.12.15 rejects
- [#211478](https://github.com/openclaw/openclaw/issues/211478) [Feature]: Support MiniMax-M4 (adaptive thinking, default effort max)
- [#223696](https://github.com/openclaw/openclaw/issues/223696) [Bug]: WebChat strips inline file:// markdown link labels and turns out-of-workspace citations into 'Delivery failed' attachment cards
- [#231392](https://github.com/openclaw/openclaw/issues/231392) Scheduled Control UI build is 2 bytes over its CSS size limit
- [#222794](https://github.com/openclaw/openclaw/issues/222794) [Bug]: Broadcast groups break `message(action=send)` on Telegram for any non-`default` accountId — "threadId must be a positive integer"
- [#224907](https://github.com/openclaw/openclaw/issues/224907) [Bug]: Linux installer rerun after `openclaw update` exits 1 and keeps the previous release serving
- [#218426](https://github.com/openclaw/openclaw/issues/218426) [Docs]: Supported handoff from a retained resident release to an already-serving global npm installation
- [#218389](https://github.com/openclaw/openclaw/issues/218389) [Bug]: Telegram media download is not retried on ECONNRESET (voice notes become "[media unavailable: download failed]")
- [#231687](https://github.com/openclaw/openclaw/issues/231687) [Bug]: Session update burst test fails when the CI machine is busy
- [#157215](https://github.com/openclaw/openclaw/issues/157215) Heartbeat `directPolicy: "block"` also suppresses exec-completion relays to the requester's own DM
- [#231412](https://github.com/openclaw/openclaw/issues/231412) [Bug]: automations add silently drops blank --session-key and saves an isolated job
- [#231315](https://github.com/openclaw/openclaw/issues/231315) [Bug]: State-only uninstall deletes the Linux install-cli.sh CLI and private Node
- [#230708](https://github.com/openclaw/openclaw/issues/230708) Cached chat reply attribution checks time out on busy runners
- [#227689](https://github.com/openclaw/openclaw/issues/227689) [Docs Bug]: Knowledge docs say weekly consolidation is scheduled automatically; 2026.12.15 schedules nothing until an administrator turns it on
- [#227692](https://github.com/openclaw/openclaw/issues/227692) [Docs Bug]: Cron page says operator.write lets owners edit jobs; 2026.12.15 requires operator.admin
- [#227688](https://github.com/openclaw/openclaw/issues/227688) [Docs Bug]: Requesty docs name requesty-free as default and requesty-oauth as sign-in, but 2026.12.15 has no requesty-oauth choice and defaults to claude-sonnet-5-5
- [#227695](https://github.com/openclaw/openclaw/issues/227695) [Docs Bug]: Telnyx noise suppression docs tell stable users to set telnyx.noiseSuppression, which 2026.12.15 rejects
- [#227137](https://github.com/openclaw/openclaw/issues/227137) [Docs Bug]: Audit docs tell stable users to set logging.audit.profileChanges, which 2026.12.15 rejects
- [#223895](https://github.com/openclaw/openclaw/issues/223895) [Bug]: computer tool silently omitted on sub-agent/worker turns (hard-coded computerTransport: null); main turn lists it but dispatcher cannot resolve it
- [#218899](https://github.com/openclaw/openclaw/issues/218899) Antigravity ACP sessions record OpenClaw MCP tool calls as generic execute, leaving sessions_history exec/files views empty
- [#229981](https://github.com/openclaw/openclaw/issues/229981) OpenClaw ID v2: a turn interrupted by a Gateway restart can be dropped instead of resumed
- [#211573](https://github.com/openclaw/openclaw/issues/211573) Feishu Bitable comment notifications are dropped before reaching the agent
- [#212761](https://github.com/openclaw/openclaw/issues/212761) [Bug]: backup restore leaves configured workspace/agentDir absolute paths dangling after relocation; doctor does not warn
- [#210374](https://github.com/openclaw/openclaw/issues/210374) Discord native plugin commands omit sessionId from PluginCommandContext
- [#231533](https://github.com/openclaw/openclaw/issues/231533) [Bug]: Choosing a native model during a configuration change reports a generic stale-owner error
- [#230252](https://github.com/openclaw/openclaw/issues/230252) [Bug]: Installed skill and MCP tool search miss Chinese words inside longer descriptions
- [#200124](https://github.com/openclaw/openclaw/issues/200124) [Bug]: transcripts path silently chooses one of conflicting artifact options
- [#227311](https://github.com/openclaw/openclaw/issues/227311) [Bug]: iOS `motion.activity` returns overlapping intervals for consecutive activity changes
- [#230732](https://github.com/openclaw/openclaw/issues/230732) [Bug]: Node-only npm update preview promises a Gateway restart when there is no local Gateway
- [#216196](https://github.com/openclaw/openclaw/issues/216196) Wiki pages with underlined level-one headings are displayed by filename
- [#231417](https://github.com/openclaw/openclaw/issues/231417) Scheduled dependency check reports an unused SSE keepalive export on main
- [#184730](https://github.com/openclaw/openclaw/issues/184730) Telegram native followup drops authenticated raw chat identity in V2 plugin tool context
- [#231357](https://github.com/openclaw/openclaw/issues/231357) [Bug]: Update preview with an invalid config leaves SQLite files in the state directory
- [#216297](https://github.com/openclaw/openclaw/issues/216297) [Feature]: voice-call: let the agent hang up a classic conversation call after its farewell
- [#230978](https://github.com/openclaw/openclaw/issues/230978) [Bug]: Codex `thread/settings/updated` handler intermittently fails on new sessions: "Session currency changed while awaiting its native grant"
- [#231199](https://github.com/openclaw/openclaw/issues/231199) [Bug]: `openclaw update --channel extended-stable` hides the database mismatch and recommends an `npm i -g` command that leaves the Gateway unable to start
- [#230990](https://github.com/openclaw/openclaw/issues/230990) [Bug]: `openclaw update` never takes effect on a machine that only runs a foreground `openclaw node run`: it prepares a release that waits for a Gateway start
- [#231268](https://github.com/openclaw/openclaw/issues/231268) Plugin ClawHub New workflow fails before planning because tsx is not found
- [#231436](https://github.com/openclaw/openclaw/issues/231436) [Bug]: Routine OAuth token refresh on an agent-local profile retires in-flight turns with "MCP authorization was disconnected or replaced"
- [#231677](https://github.com/openclaw/openclaw/issues/231677) [Bug]: Failed reply error stays in the chat after rewinding the message
- [#223301](https://github.com/openclaw/openclaw/issues/223301) Make audit backlog and uncertain writer outcomes visible to operators
- [#231584](https://github.com/openclaw/openclaw/issues/231584) [Bug]: Claude CLI chat turns are saved without `turnTainted` after a web tool call
- [#231640](https://github.com/openclaw/openclaw/issues/231640) Cleaning up a finished subagent can interrupt another subagent’s result
- [#231600](https://github.com/openclaw/openclaw/issues/231600) MCP server details browser test sometimes fails after clicking Close
- [#231673](https://github.com/openclaw/openclaw/issues/231673) [Bug]: Two-operator agent readiness test fails on slow CI runners when a create is deferred
- [#231659](https://github.com/openclaw/openclaw/issues/231659) Plugin contract check fails on main because it does not expect google-vertex
- [#231655](https://github.com/openclaw/openclaw/issues/231655) Phone model picker browser test sometimes fails after tapping a provider
- [#227098](https://github.com/openclaw/openclaw/issues/227098) web_fetch corrupts escaped backticks in Markdown text mode
- [#231635](https://github.com/openclaw/openclaw/issues/231635) [Bug]: OpenResponses keepalive test fails intermittently in Gateway CI
- [#231633](https://github.com/openclaw/openclaw/issues/231633) [Bug]: Chat stays on its loading placeholder when notice content fails to load
- [#231630](https://github.com/openclaw/openclaw/issues/231630) [Bug]: Dependency check on main fails on an unused Usage export
- [#231526](https://github.com/openclaw/openclaw/issues/231526) [Bug]: Gateway restart confirmation stays pending after the target agent’s database becomes ready
- [#231440](https://github.com/openclaw/openclaw/issues/231440) iOS: long messages you sent are cut in the middle of a word when collapsed
- [#199566](https://github.com/openclaw/openclaw/issues/199566) [Bug]: sessions_list silently treats archived: "true" (string) as false and returns active sessions
- [#231622](https://github.com/openclaw/openclaw/issues/231622) [Bug]: Session file link tests can fail on busy CI hosts
- [#229606](https://github.com/openclaw/openclaw/issues/229606) [Bug]: Teams includes replies with missing timestamps in thread history for sets of 50 or fewer
- [#231156](https://github.com/openclaw/openclaw/issues/231156) [Bug]: On macOS, a profile name with a capital letter (such as `Work`) stops the Gateway from starting since 2026.11.5, and `openclaw update` still reports success
- [#231579](https://github.com/openclaw/openclaw/issues/231579) Ask OpenClaw wraps “Talk to my agent” almost one letter per line in the desktop side panel
- [#231573](https://github.com/openclaw/openclaw/issues/231573) [Bug]: Private recall brings back a deleted chat when I message the same contact again
- [#230919](https://github.com/openclaw/openclaw/issues/230919) [Bug]: A headless node that auto-updated keeps running the beta after `openclaw update --channel stable`, and turning node auto-update off does not bring it back to the installed version
- [#231102](https://github.com/openclaw/openclaw/issues/231102) [Bug]: WhatsApp DM from a number in allowFrom is never delivered when it arrives with only a LID
- [#229674](https://github.com/openclaw/openclaw/issues/229674) [Feature]: Control UI plugin actions beneath individual assistant answers
- [#231539](https://github.com/openclaw/openclaw/issues/231539) Chat preload browser test fails when the saved chat copy is written slowly
- [#201385](https://github.com/openclaw/openclaw/issues/201385) [Bug]: onboard --tailscale funnel error suggests --gateway-auth token, which Funnel silently overrides
- [#229541](https://github.com/openclaw/openclaw/issues/229541) [Bug]: Signal and WhatsApp resolve Markdown tables to code instead of their documented bullets default
- [#230007](https://github.com/openclaw/openclaw/issues/230007) Worktree cleanup warns of a stall when 64 live leases hide deferred Git maintenance
- [#231461](https://github.com/openclaw/openclaw/issues/231461) Skills and Plugins pages download the chat renderer they don't use
- [#231482](https://github.com/openclaw/openclaw/issues/231482) [Bug]: Goal authority test fails on main after a role is lowered mid-turn
- [#228881](https://github.com/openclaw/openclaw/issues/228881) Mixed plugin and channel hot reloads deadlock the Gateway for 5 minutes when a reply is in flight
- [#231459](https://github.com/openclaw/openclaw/issues/231459) Shortened names show an uneven gap after the ellipsis
- [#231400](https://github.com/openclaw/openclaw/issues/231400) Long MCP server names look identical beside their switches
- [#231401](https://github.com/openclaw/openclaw/issues/231401) Devices with similar names look identical in Systems
- [#231305](https://github.com/openclaw/openclaw/issues/231305) Memory stays “unavailable” after a restarted Knowledge import finishes
- [#231457](https://github.com/openclaw/openclaw/issues/231457) Account menu shortcut badge test fails intermittently
- [#231438](https://github.com/openclaw/openclaw/issues/231438) [Bug]: iOS build fails SwiftLint on main in ChatGatewayPayloadCodec
- [#231451](https://github.com/openclaw/openclaw/issues/231451) [Bug]: The Stale workflow stops its scan after posting its own notice
- [#231421](https://github.com/openclaw/openclaw/issues/231421) Mobile composer attachment test fails when the attachment renderer loads slowly
- [#231399](https://github.com/openclaw/openclaw/issues/231399) Long branch names look identical in the New Session branch picker
- [#231352](https://github.com/openclaw/openclaw/issues/231352) CI: ios-build often stalls on the hosted runner before iOS tests report a result
- [#231364](https://github.com/openclaw/openclaw/issues/231364) [Bug]: Compiled worker cache tests fail intermittently in main CI
- [#231398](https://github.com/openclaw/openclaw/issues/231398) Desktop source IDs lose their beginning in the Desktop chooser
- [#230895](https://github.com/openclaw/openclaw/issues/230895) [Bug]: A second turn in the same agent closes the sandbox browser bridge of a running turn (ECONNREFUSED)
- [#231365](https://github.com/openclaw/openclaw/issues/231365) Windows CI can time out in the relocated worker archive tests
- [#220269](https://github.com/openclaw/openclaw/issues/220269) iOS chat: consecutive messages from another chat repeat the source and run together
- [#230641](https://github.com/openclaw/openclaw/issues/230641) agents add surfaces a raw EEXIST instead of rejecting a --workspace that is a file
- [#231351](https://github.com/openclaw/openclaw/issues/231351) [Bug]: Notices above the iOS composer are narrower than the composer
- [#230559](https://github.com/openclaw/openclaw/issues/230559) Online counts subagents as separate conversations in the sidebar
- [#220435](https://github.com/openclaw/openclaw/issues/220435) iOS: turned-off skills hide their turn-on action in Use a skill
- [#230993](https://github.com/openclaw/openclaw/issues/230993) [fw10] Onboarding: after "model was not found", the terminal points to the OpenClaw app instead of the retry in the list below
- [#231164](https://github.com/openclaw/openclaw/issues/231164) [Bug] iPhone chat shows /btw question but no reply or error when Gateway rejects the side question
- [#220281](https://github.com/openclaw/openclaw/issues/220281) iOS: show picked people as chips in the composer and messages
- [#160916](https://github.com/openclaw/openclaw/issues/160916) OpenResponses SSE stays silent through 120s model idle and retry chain; downstream disconnects mid-turn
- [#220165](https://github.com/openclaw/openclaw/issues/220165) [Feature]: Tree view for JSON code blocks in iOS chat
- [#221828](https://github.com/openclaw/openclaw/issues/221828) Ordinary merge stops when a cancelled report producer leaves no input
- [#227428](https://github.com/openclaw/openclaw/issues/227428) Gateway RPC dispatch spans can disagree with diagnostic timestamps
- [#230829](https://github.com/openclaw/openclaw/issues/230829) [Docs Bug]: plugin-update recovery remedies are refused while the Gateway runs
- [#229392](https://github.com/openclaw/openclaw/issues/229392) [Bug]: Reply and activity pills overlap above the iOS chat composer
- [#227088](https://github.com/openclaw/openclaw/issues/227088) [Bug]: llmman models are not bounded by the context llmman serves
- [#231163](https://github.com/openclaw/openclaw/issues/231163) [Bug] Codex /btw rejects even a text-only side question with the built-in coding profile (2026.12.18)
- [#231056](https://github.com/openclaw/openclaw/issues/231056) [Bug]: GitHub links followed by Chinese text open a local chat instead of GitHub
- [#231290](https://github.com/openclaw/openclaw/issues/231290) Update custody test times out on busy Bun runners
- [#231301](https://github.com/openclaw/openclaw/issues/231301) Releases fail while ClawHub is still checking a newly published plugin
- [#228912](https://github.com/openclaw/openclaw/issues/228912) [Bug]: iOS shows an internal Active Memory prompt as a message from the user
- [#231125](https://github.com/openclaw/openclaw/issues/231125) [Bug]: Built Gateway shutdown test fails intermittently on main
- [#230690](https://github.com/openclaw/openclaw/issues/230690) Control UI restores Home beside the selected chat on a portrait tablet

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 275,777 · **Open issues:** 58,509 · **Last push:** <1h ago

On December 23, 2026, Hermes Agent released version 1.1.0, dubbed "The Marquee Release," which includes ~9,880 commits and introduces significant new features. The update brings an enhanced video directing capability, allowing users to showcase their creations prominently. Noteworthy merged pull requests include updates to the Python plugin SDK to require Hermes v1.1.0, and acknowledgment of 15 contributors in the release notes. However, the day also saw the emergence of critical issues, particularly a bug (#175333) related to a failing Nix build of Hermes Desktop that is gaining attention.

#### 🚀 New Releases
- [v1.1.0](https://github.com/nousresearch/hermes-agent/releases/tag/v1.1.0) Hermes Agent v1.1.0 — The Marquee Release
- [canary.20261223T203905Z-v1.1.0](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261223T203905Z-v1.1.0) Hermes Agent canary canary.20261223T203905Z-v1.1.0

#### ✅ Merged PRs
- [#174827](https://github.com/NousResearch/hermes-agent/pull/174827) docs: the Python plugin SDK needs Hermes v1.1.0 or later
- [#174822](https://github.com/NousResearch/hermes-agent/pull/174822) chore: credit 15 contributors in the v1.1.0 release notes

#### 🐛 New Issues
- [#175333](https://github.com/NousResearch/hermes-agent/issues/175333) [Bug]: Failing Nix Build of Hermes Desktop `type/bug` `tool/file` `P3` `comp/desktop` 💬2
- [#175300](https://github.com/NousResearch/hermes-agent/issues/175300) [Security]: web + ui-tui lockfiles carry node-tar high advisories; venv pillow 13.0.0 carries GHSA-rr9w-vmjp-9cg9 (no fixed release yet) `type/security` `P3` `comp/desktop` `comp/dashboard` 💬2
- [#175293](https://github.com/NousResearch/hermes-agent/issues/175293) Desktop update on macOS: app stays closed while `hermes update` waits out a gateway that can never go idle `type/bug` `comp/cli` `P2` `area/install-update` 💬2
- [#175243](https://github.com/NousResearch/hermes-agent/issues/175243) Desktop/update handoff restarts gateway as bare child process, losing macOS Local Network privacy attribution (regression path of #71206) `type/bug` `comp/gateway` `P2` `comp/desktop` 💬2
- [#175127](https://github.com/NousResearch/hermes-agent/issues/175127) [Bug]: Successful update leaves never-pruned caches and build scratch in HERMES_HOME (uv 3.5 GB, pnpm 1.0 GB, desktop-inputs 800 MB, desktop build/ 693 MB, legacy venv 905 MB) `type/bug` `comp/cli` `P2` `area/install-update` 💬2
- [#175180](https://github.com/NousResearch/hermes-agent/issues/175180) Windows MSIX: Desktop migration cannot replace an admin-only scheduled task, and lock-time git fetch fails on the sealed payload (truncated cause) `type/bug` `comp/cli` `comp/cron` `P2` 💬1
- [#174984](https://github.com/NousResearch/hermes-agent/issues/174984) Group chat: open the room at the first unread message (+ unread divider) `type/feature` `P3` `comp/desktop` `desktop/chat` 💬1
- [#175029](https://github.com/NousResearch/hermes-agent/issues/175029) [Feature]: Show MCP server state in Desktop, with a notice and retry when a server is unavailable `type/feature` `tool/mcp` `P3` `comp/desktop` 💬1
- [#175178](https://github.com/NousResearch/hermes-agent/issues/175178) [Feature]: Desktop plugin SDK — supported way to render quote cards in sent user messages `type/feature` `P3` `comp/desktop` `desktop/chat` 💬1
- [#175209](https://github.com/NousResearch/hermes-agent/issues/175209) [Feature] Support SSH credentials in the built-in credential vault `type/feature` `area/auth` `P3` `comp/desktop` 💬1
- [#175247](https://github.com/NousResearch/hermes-agent/issues/175247) [Feature]: Mute routine-result cards in the desktop notification tray (global or per-routine) `type/feature` `area/config` `P3` `comp/desktop` 💬1
- [#175329](https://github.com/NousResearch/hermes-agent/issues/175329) [Feature]: Hermes Mobile (Android) — connect to a self-hosted gateway over SSH, like Desktop's SSH machines `type/feature` `P3` 💬1
- [#175443](https://github.com/NousResearch/hermes-agent/issues/175443) [Feature]: Desktop notifications option to alert even while the Hermes window is focused `type/feature` `area/config` `P3` `comp/desktop` 💬1
- [#175479](https://github.com/NousResearch/hermes-agent/issues/175479) [Feature]: status bar / speed panel should show prefill and decode speed separately, in real time (curve), with rolling average secondary `type/feature` `P3` `comp/desktop` `area/streaming` 💬1
- [#175510](https://github.com/NousResearch/hermes-agent/issues/175510) [Feature]: Add Google AI Studio API as a listed model provider in Desktop `type/feature` `tool/file` `provider/gemini` `area/auth` 💬1
- [#175549](https://github.com/NousResearch/hermes-agent/issues/175549) [Feature]: Adjustable client-side output pacing (baud-rate / typewriter speed) in Hermes Desktop `type/feature` `area/config` `P3` `comp/desktop` 💬1
- [#175522](https://github.com/NousResearch/hermes-agent/issues/175522) Desktop bootstrap silently overwrites locally-patched app bundle - stamp mismatch should warn, not stomp `type/bug` `tool/file` `P2` `comp/desktop` 💬1
- [#175565](https://github.com/NousResearch/hermes-agent/issues/175565) [Bug]: DESKTOP APP is worse now, slower, less intuitive, buttons.....webui is faster than it is `bug`

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,443 · **Open issues:** 13,951 · **Last push:** <1h ago

On December 24, 2026, there were no new releases for vLLM, but significant progress was made with several merged pull requests, including the migration of the SimpleCPUOffload and UMBP components in the BlockPool (#75614) and the unification of custom bidirectional attention ranges via ModelState (#77074). Notable bug fixes included guarding the CompressedSlotMappingKernel against writing to reserved null blocks (#73388) and addressing an issue with the Rust frontend returning Llama 3.3 tool calls incorrectly (#77210). New issues tracked today emphasize challenges with the OffloadingConnector and its handling of sliding-window chunks, highlighting ongoing concerns with performance and reliability. Overall, it appears to be a day of steady improvements and refinements rather than major overhauls.

#### ✅ Merged PRs
- [#75614](https://github.com/vllm-project/vllm/pull/75614) [Core][KVConnector] Migrate SimpleCPUOffload and UMBP off BlockPool
- [#77074](https://github.com/vllm-project/vllm/pull/77074) [Core][Model] Unify custom bidirectional attention ranges via ModelState
- [#77097](https://github.com/vllm-project/vllm/pull/77097) [Model] Pass embed_tokens prefix to VocabParallelEmbedding across models and MTP heads
- [#76311](https://github.com/vllm-project/vllm/pull/76311) [Perf][DSv4.1][PCP] Size compressor tail gathers by active segments
- [#73388](https://github.com/vllm-project/vllm/pull/73388) [Bugfix][MLA] Guard CompressedSlotMappingKernel against writing to reserved null block 0
- [#77145](https://github.com/vllm-project/vllm/pull/77145) [Bugfix][PCP][DeepSeek-V4.1] Align sparse SWA decode/prefill split with indexer under PCP
- [#77126](https://github.com/vllm-project/vllm/pull/77126) [CI][Bugfix] Pin block_size in voxtral realtime test for XPU
- [#74126](https://github.com/vllm-project/vllm/pull/74126) [Bugfix] Create sparse-MLA, HiSparse and aux streams outside torch's stream pool
- [#76176](https://github.com/vllm-project/vllm/pull/76176) [Bugfix][Utils] Detect cgroup v1 co-mounted cpu,cpuacct and mount-root CPU quotas
- [#74327](https://github.com/vllm-project/vllm/pull/74327) [ROCm][gfx1250] rocm attn wmma
- [#73431](https://github.com/vllm-project/vllm/pull/73431) [Perf] Use FlashInfer's low-latency MXFP8 GEMM for M <= 8 in the CuTe-DSL linear
- [#77311](https://github.com/vllm-project/vllm/pull/77311) [Bugfix][Spec Decode] Fix adaptive verification startup crash from stale graph rows
- [#76948](https://github.com/vllm-project/vllm/pull/76948) [Bugfix][Mistral5] Skip the fused all-reduce wide residual without a shared symmetric-memory fabric
- [#76861](https://github.com/vllm-project/vllm/pull/76861) [Perf][Mistral5] Fuse the TP all-reduce with the wide residual for BF16 streams
- [#76969](https://github.com/vllm-project/vllm/pull/76969) [Kernel][Build] Bump TileLang to 0.1.16 on CUDA
- [#70465](https://github.com/vllm-project/vllm/pull/70465) [Perf][Inkling2] Use native MXFP8 for SM12x expert GEMMs
- [#76539](https://github.com/vllm-project/vllm/pull/76539) [Feat][ROCm] Implement get_all_gpu_pci_bus_ids for ROCm platform
- [#68621](https://github.com/vllm-project/vllm/pull/68621) [MoRIIO] Transfer hybrid draft sliding-window KV in READ and WRITE modes
- [#76923](https://github.com/vllm-project/vllm/pull/76923) [Bugfix][Rust Frontend] Probe typed content in developer messages
- [#76066](https://github.com/vllm-project/vllm/pull/76066) [Perf][Mistral5] SM103 Triton tuning, fused routed-expert AR+RMSNorm, and GDP MTP verify glue
- [#77259](https://github.com/vllm-project/vllm/pull/77259) [Bugfix][ROCm] Keep batch lengths when building ROCM_ATTN capture metadata
- [#77236](https://github.com/vllm-project/vllm/pull/77236) [KV Offload] Test that manager boundary types round-trip through msgpack
- [#76928](https://github.com/vllm-project/vllm/pull/76928) [Bugfix][KV Offload] Check capacity for plans that wait on queued promotions
- [#73525](https://github.com/vllm-project/vllm/pull/73525) [Feature][Batch Invariance] Support all_reduce_batch_invariant fallback on CUDA
- [#77215](https://github.com/vllm-project/vllm/pull/77215) [ROCm][Bugfix] Fix Triton MoE warmup for NVFP4 emulation
- [#74946](https://github.com/vllm-project/vllm/pull/74946) [Bugfix][KV Offload][P2P] Give each control connection its own ZMQ routing id
- [#75909](https://github.com/vllm-project/vllm/pull/75909) [Perf][KV Offload] Skip the offload commit while GPU blocks cannot hold a readable hit
- [#74973](https://github.com/vllm-project/vllm/pull/74973) [MM][CG] Support ViT encoder CUDA Graph for Granite 4 Vision
- [#60239](https://github.com/vllm-project/vllm/pull/60239) [Test][Spec Decode] Share reference comparison across EAGLE, MTP and speculators tests
- [#71627](https://github.com/vllm-project/vllm/pull/71627) [Doc][RL] Clarify rank-local CUDA IPC updates and cross-reference GPUWorker
- [#76560](https://github.com/vllm-project/vllm/pull/76560) [Perf] Add SM100 skinny GEMM plans for Muse Spark
- [#76246](https://github.com/vllm-project/vllm/pull/76246) [Rust Frontend] Build the Muse output grammar and label Muse commentary
- [#72016](https://github.com/vllm-project/vllm/pull/72016) [Bugfix] Accept a dict logging_config in EngineArgs
- [#74817](https://github.com/vllm-project/vllm/pull/74817) [KV Connector] MoRIIO WRITE and UMBP: range loads for hybrid KV cache models

#### 🐛 New Issues
- [#77160](https://github.com/vllm-project/vllm/issues/77160) [Tracking][Help Wanted] Zero overhead for OffloadingConnector `help wanted` 💬12
- [#77119](https://github.com/vllm-project/vllm/issues/77119) [RFC]: CUDA graph lifecycle in Model Runner V2 💬2
- [#77140](https://github.com/vllm-project/vllm/issues/77140) [Bug]: DeepSeek-V4.1-Flash on 8x RTX 6000D (SM120): silent engine hang — all GPUs spinning at 100% util / ~97W, no Xid; persists across v0.34 -> v0.35 and FlashInfer 0.7.3 -> 0.7.6 `deepseek` `quantization` 💬4
- [#77210](https://github.com/vllm-project/vllm/issues/77210) [Bug]: Rust frontend returns Llama 3.3 70B tool calls as plain content with `llama3_json` `bug` `tool-calling` `llama` `rust` 💬4
- [#77139](https://github.com/vllm-project/vllm/issues/77139) [Bug][Parser]: StreamingParserEngine silently drops multi-token token_id_terminals (DeepSeekV41Parser TOOL_START / TOOL_END) `tool-calling` `deepseek` 💬3
- [#77165](https://github.com/vllm-project/vllm/issues/77165) [Bug]: throughput benchmark under-counts output tokens by a factor of --n on the async-engine path 💬3
- [#77110](https://github.com/vllm-project/vllm/issues/77110) [Bug]: MooncakeHybridConnector: non-MoE models with DP>1 bind the same handshake port, hanging startup `bug` 💬2
- [#77272](https://github.com/vllm-project/vllm/issues/77272) [Bug]: functiongemma tool parser drops streamed text that arrives in the same delta as `<start_function_call>` `tool-calling` 💬2
- [#77190](https://github.com/vllm-project/vllm/issues/77190) [Bug][KV Offload]: `OffloadingEventsTracker` hardcodes `extra_keys=None` on self-describing `BlockStored` events, dropping `cache_salt`, LoRA, MM, and `prompt_embeds` keys 💬2
- [#77321](https://github.com/vllm-project/vllm/issues/77321) [Bug]: `OffloadingConnector` still stores sliding-window chunks with missing blocks when the window is not a multiple of the chunk size (wrong output) `bug` 💬1
- [#77318](https://github.com/vllm-project/vllm/issues/77318) [Feature]: Report the KV cache bytes one max_model_len request needs in cache_config_info 💬1
- [#77297](https://github.com/vllm-project/vllm/issues/77297) [Bug]: `SimpleCPUOffloadConnector` crashes at startup when all layers use a sliding window (Mistral-7B-v0.1, Phi-3-mini, StarCoder2) `bug` `mistral` 💬1
- [#77238](https://github.com/vllm-project/vllm/issues/77238) [Bug]: `/inference/v1/abort_requests` returns 200 but does not abort the request when `--api-server-count` > 1 `bug` 💬1
- [#77226](https://github.com/vllm-project/vllm/issues/77226) [Bug][Parser]: ParserEngine streaming fails to strip slot.name, emitting whitespace-only and padded tool names that non-streaming drops or normalizes `tool-calling` 💬1
- [#77084](https://github.com/vllm-project/vllm/issues/77084) [Tracking Issue] Simplify the native extension build system `rocm` 💬1
- [#77141](https://github.com/vllm-project/vllm/issues/77141) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬1
- [#77132](https://github.com/vllm-project/vllm/issues/77132) [Bug]: GLM-5.3 (deepseek_v32 module) with PCP=2: first (cold) launch with FlashInfer autotune produces garbage output `deepseek` `glm` 💬1
- [#77109](https://github.com/vllm-project/vllm/issues/77109) [RFC]: [ROCm] Track Muse Glimmer 1.5 30B and DFlash2 enablement on RDNA 3, 3.5 and 4 `rocm` `quantization` 💬1
- [#77350](https://github.com/vllm-project/vllm/issues/77350) [Bug]: Cross-stream use-after-free in V2 warmup (_warmup_kernels and _run_step) when discarding AsyncOutput
- [#77331](https://github.com/vllm-project/vllm/issues/77331) [Bug]: minimax_m3 reasoning parser drops a `<` in streaming when the first delta ends with it, which can lose the whole tool call `tool-calling` `minimax`
- [#77328](https://github.com/vllm-project/vllm/issues/77328) [Bug]: minimax_m3 tool parser drops every argument after the first malformed element `tool-calling` `minimax`
- [#77322](https://github.com/vllm-project/vllm/issues/77322) [RFC]: Phase-dependent loop depth for looped models (separate prefill and decode loop counts) `RFC`
- [#77303](https://github.com/vllm-project/vllm/issues/77303) [Bug]: A chat request with `sanitize_control_tokens` gets HTTP 400, and a tokenizer_config.json default for it is not applied
- [#77296](https://github.com/vllm-project/vllm/issues/77296) [Bug]: seed_oss tool parser drops leading and trailing newlines from string arguments `bug` `tool-calling`
- [#77269](https://github.com/vllm-project/vllm/issues/77269) [Feature]: Support GLM-5.4 DFlash2 and DSpark speculative decoding with expanded-loop auxiliary hidden states `speculative-decoding` `quantization` `glm`
- [#77279](https://github.com/vllm-project/vllm/issues/77279) [Bug]: Gemma 4 and EmbeddingGemma 2 audio crashes when --dtype differs from the checkpoint's
- [#77268](https://github.com/vllm-project/vllm/issues/77268) [Feature]: Publish the parallel configuration as an info gauge, like vllm:cache_config_info
- [#77242](https://github.com/vllm-project/vllm/issues/77242) [Bug]: Gemma4 MTP ignores speculative_config.attention_backend, and Triton capture overwrites shared seq_lens
- [#77230](https://github.com/vllm-project/vllm/issues/77230) [Bug]: HYV3 tool parser returns the string "null" for a null argument of a nullable string parameter `bug` `tool-calling`
- [#77219](https://github.com/vllm-project/vllm/issues/77219) [Feature]: Pair more KV cache with output reservation at admission: freeing memory alone made serving 3.68% slower on A10G
- [#77186](https://github.com/vllm-project/vllm/issues/77186) [Bug][LMCache]: `LMCacheMPWorkerAdapter.get_finished` prematurely reports non-lead batched store requests as finished while store is still in-flight `kv-connector`
- [#77191](https://github.com/vllm-project/vllm/issues/77191) [Bug][KVConnector]: `ExampleConnector` builds load `slot_mapping` from token 0 instead of `num_computed_tokens`, overwriting shared read-only local prefix blocks in place on partial hits
- [#77189](https://github.com/vllm-project/vllm/issues/77189) [Bug][Anthropic]: Unhandled `AttributeError` / `TypeError` (HTTP 500) on `/v1/messages` when `tool_result` item contains explicit `null` `source` or `text`
- [#77170](https://github.com/vllm-project/vllm/issues/77170) [Feature]: GDN-2 (Gated DeltaNet-2) linear-attention layer
- [#77135](https://github.com/vllm-project/vllm/issues/77135) [Feature][Parser]: Opt-in strict token-ID mode for Qwen3Parser (removing bare <function= fallback in CONTENT, matching Qwen4Parser) `tool-calling` `qwen`
- [#77096](https://github.com/vllm-project/vllm/issues/77096) [Bug]: [Spec Decode] GDN draft model state is not rolled back after partial acceptance with `method="draft_model"` `speculative-decoding`
- [#77081](https://github.com/vllm-project/vllm/issues/77081) [Bug]: Inkling streaming adds the tool name to the content when a chunk ends inside the message header (`Let me check.get_weather`) `tool-calling` `inkling`
- [#77065](https://github.com/vllm-project/vllm/issues/77065) [Bug]: HF response templates rewrite key-like text inside JSON strings and drop tool calls `tool-calling`
- [#77064](https://github.com/vllm-project/vllm/issues/77064) [Bug]: Rust Gemma 4 tool parser turns unsigned integers above i64::MAX into strings `tool-calling` `rust`
- [#77092](https://github.com/vllm-project/vllm/issues/77092) [Bug]: MooncakeConnector bootstrap query uses request-controlled remote_bootstrap_addr without destination validation (SSRF)
- [#77087](https://github.com/vllm-project/vllm/issues/77087) [Bug]: allow_partial_updates leaves non-Linear Step5 MegaMoE experts in checkpoint layout (silent weight corruption) `bug`

#### 🔒 Closed Issues
- [#63693](https://github.com/vllm-project/vllm/issues/63693) [Bug]: P/D disaggregation (NixlConnector): decode output differs from a non-disaggregated run whenever repetition_penalty != 1.0
- [#74304](https://github.com/vllm-project/vllm/issues/74304) [RFC]: cache lookup stops at the first missing block
- [#76585](https://github.com/vllm-project/vllm/issues/76585) [Bug][Spec Decode] DFlash2 acceptance falls from ~61% to ~15% at alternating 1,088-token blocks on Qwen4-35B-A3B (single A40)
- [#58329](https://github.com/vllm-project/vllm/issues/58329) [RFC]: KVPP (KV pipeline parallel, LayerSplit) for vLLM
- [#77140](https://github.com/vllm-project/vllm/issues/77140) [Bug]: DeepSeek-V4.1-Flash on 8x RTX 6000D (SM120): silent engine hang — all GPUs spinning at 100% util / ~97W, no Xid; persists across v0.34 -> v0.35 and FlashInfer 0.7.3 -> 0.7.6
- [#77165](https://github.com/vllm-project/vllm/issues/77165) [Bug]: throughput benchmark under-counts output tokens by a factor of --n on the async-engine path
- [#45260](https://github.com/vllm-project/vllm/issues/45260) CUDA architecture coverage audit and tracking
- [#73347](https://github.com/vllm-project/vllm/issues/73347) [Bug]: DeepSeek-V4.1-Flash deterministic full-vocab Logit NaNs (129280/129280) on DP rank 1 with TP4xDP2 + EP8 on SM120 (V2 ModelRunner + Sequence Parallel)
- [#42431](https://github.com/vllm-project/vllm/issues/42431) [Build] DeepGEMM wheel integration: planned cleanups
- [#65014](https://github.com/vllm-project/vllm/issues/65014) [Feature]: Update tilelang to 0.1.15
- [#63740](https://github.com/vllm-project/vllm/issues/63740) [CI Failure]: V1 KV Offload - tests/v1/kv_offload/tiering/p2p/test_manager.py::TestBidirectionalManager::test_lookup_expiry_allows_zmq_reconnect
- [#72000](https://github.com/vllm-project/vllm/issues/72000) [Bug]: dict logging_config escapes API type validation and raises an internal logger AttributeError
- [#66364](https://github.com/vllm-project/vllm/issues/66364) [Bug][XPU]: UVA expert offload of an int4 MoE loses the device (UR_RESULT_ERROR_DEVICE_LOST) in the first decode step
- [#75984](https://github.com/vllm-project/vllm/issues/75984) [Bug]: MuseGlimmer declares no embedding_fields, so an EPD encoder/consumer pair rejects every image with 400
- [#77057](https://github.com/vllm-project/vllm/issues/77057) [Bug]: [CPU] vLLM weight_packed_linear ignores the caller output capacity
- [#76783](https://github.com/vllm-project/vllm/issues/76783) [Bug]: [CPU] SHM P2P send/recv dereference an unbounded peer rank
- [#76779](https://github.com/vllm-project/vllm/issues/76779) [Bug]: [CPU] cpu_gemm_wna16 output capacity unchecked
- [#76749](https://github.com/vllm-project/vllm/issues/76749) [Bug]: [CPU] compressor kernels divide by zero compress_ratio
- [#76744](https://github.com/vllm-project/vllm/issues/76744) [Bug]: [CPU] convert_weight_packed_scale_zp divides by zero groups
- [#76743](https://github.com/vllm-project/vllm/issues/76743) [Bug]: [CPU] gumbel_sample_cpu expanded_idx_mapping unchecked
- [#76739](https://github.com/vllm-project/vllm/issues/76739) [Bug]: [CPU] fp8_scaled_mm_cpu zero block size
- [#76685](https://github.com/vllm-project/vllm/issues/76685) [Bug]: [CPU] cpu_gemm_wna16 SIGFPE when scales has zero groups
- [#65384](https://github.com/vllm-project/vllm/issues/65384) [RFC]: Decouple Physical PCP Topology from Per-Forward Attention Layout and Draft Execution Policy
- [#77046](https://github.com/vllm-project/vllm/issues/77046) [Bug]: [CPU] quantize_fp8e4m3_vec divides by zero channels
- [#77045](https://github.com/vllm-project/vllm/issues/77045) [Bug]: [CPU] quantize_fp8e4m3_vec divides by zero on an empty row batch
- [#77056](https://github.com/vllm-project/vllm/issues/77056) [Bug]: [CPU] vLLM weight_packed_linear divides by zero K
- [#77055](https://github.com/vllm-project/vllm/issues/77055) [Bug]: [CPU] weight_packed_linear divides by zero on an empty batch
- [#77054](https://github.com/vllm-project/vllm/issues/77054) [Bug]: [CPU] shm_allreduce does not agree on element count across ranks
- [#77053](https://github.com/vllm-project/vllm/issues/77053) [Bug]: [CPU] save_partial_states_cpu divides by a zero compress ratio
- [#77052](https://github.com/vllm-project/vllm/issues/77052) [Bug]: [CPU] sample_recovered_tokens_kernel_impl output capacity unchecked
- [#77051](https://github.com/vllm-project/vllm/issues/77051) [Bug]: [CPU] rms_norm reads an empty weight vector
- [#77050](https://github.com/vllm-project/vllm/issues/77050) [Bug]: [CPU] rejection_random_sample reads an empty vocabulary
- [#77049](https://github.com/vllm-project/vllm/issues/77049) [Bug]: [CPU] rejection_random_sample_kernel_impl output/cu_num_draft_tokens unchecked
- [#77048](https://github.com/vllm-project/vllm/issues/77048) [Bug]: [CPU] rejection_greedy_sample reads an empty draft-token vector
- [#77047](https://github.com/vllm-project/vllm/issues/77047) [Bug]: [CPU] rejection_greedy_sample_kernel_impl output/cu_num_draft_tokens unchecked
- [#77044](https://github.com/vllm-project/vllm/issues/77044) [Bug]: [CPU] mla_decode_kvcache reads from an empty KV cache
- [#77043](https://github.com/vllm-project/vllm/issues/77043) [Bug]: [CPU] mamba_chunk_scan_fwd_cpu output capacity unchecked
- [#77042](https://github.com/vllm-project/vllm/issues/77042) [Bug]: [CPU] mamba_chunk_scan_fwd_cpu divides by zero on zero groups
- [#77041](https://github.com/vllm-project/vllm/issues/77041) [Bug]: [CPU] int8_scaled_mm_with_quant divides by zero on a zero-width activation
- [#77040](https://github.com/vllm-project/vllm/issues/77040) [Bug]: [CPU] int8_scaled_mm_with_quant divides by zero on an empty batch
- [#77039](https://github.com/vllm-project/vllm/issues/77039) [Bug]: [CPU] int4_scaled_mm_cpu reads an empty zero-point group tensor
- [#77038](https://github.com/vllm-project/vllm/issues/77038) [Bug]: [CPU] int4_scaled_mm_cpu divides by zero when packed weight Kc=0
- [#77037](https://github.com/vllm-project/vllm/issues/77037) [Bug]: [CPU] int4_scaled_mm_cpu divides by zero on zero scale groups
- [#77036](https://github.com/vllm-project/vllm/issues/77036) [Bug]: [CPU] init_shm_manager group_size=0 divides by zero
- [#77035](https://github.com/vllm-project/vllm/issues/77035) [Bug]: [CPU] get_scheduler_metadata zero num_heads_kv
- [#77034](https://github.com/vllm-project/vllm/issues/77034) [Bug]: [CPU] fused_sigmoid_gating_delta_rule_update_cpu divides by zero on zero heads
- [#77033](https://github.com/vllm-project/vllm/issues/77033) [Bug]: [CPU] fused_indexer_q_rope_quant_cpu indexes cos_sin_cache with an unchecked position
- [#77032](https://github.com/vllm-project/vllm/issues/77032) [Bug]: [CPU] fused_experts_cpu FP8 scale check divides by block_size_N
- [#77031](https://github.com/vllm-project/vllm/issues/77031) [Bug]: [CPU] fused_experts_cpu divides by zero on an empty token batch
- [#77030](https://github.com/vllm-project/vllm/issues/77030) [Bug]: [CPU] fused_add_rms_norm reads an empty weight vector
- [#77029](https://github.com/vllm-project/vllm/issues/77029) [Bug]: [CPU] fp8_scaled_mm_cpu divides by zero on a zero-width activation
- [#77028](https://github.com/vllm-project/vllm/issues/77028) [Bug]: [CPU] float8_linear_prepack_cpu divides by zero when scale groups exceed K
- [#77027](https://github.com/vllm-project/vllm/issues/77027) [Bug]: [CPU] extend_attention reads q at an out-of-range extend_start_loc
- [#77026](https://github.com/vllm-project/vllm/issues/77026) [Bug]: [CPU] extend_attention_cpu reads an empty KV-cache buffer
- [#77025](https://github.com/vllm-project/vllm/issues/77025) [Bug]: [CPU] extend_attention_cpu zero num_heads_kv
- [#77024](https://github.com/vllm-project/vllm/issues/77024) [Bug]: [CPU] expand_kernel_impl writes cu_num_tokens entries without bounds
- [#77023](https://github.com/vllm-project/vllm/issues/77023) [Bug]: [CPU] eagle_step_slot_mapping reads an empty block table
- [#77022](https://github.com/vllm-project/vllm/issues/77022) [Bug]: [CPU] eagle_step_slot_mapping_metadata_kernel_impl block_size=0
- [#77021](https://github.com/vllm-project/vllm/issues/77021) [Bug]: [CPU] eagle_prepare_next_token_padded output capacity unchecked
- [#77020](https://github.com/vllm-project/vllm/issues/77020) [Bug]: [CPU] eagle_prepare_inputs_padded output capacity unchecked
- [#77019](https://github.com/vllm-project/vllm/issues/77019) [Bug]: [CPU] decode_attention_cpu zero num_heads_kv
- [#77018](https://github.com/vllm-project/vllm/issues/77018) [Bug]: [CPU] cpu_gemm_wna16 divides by zero K in the L2 schedule
- [#77016](https://github.com/vllm-project/vllm/issues/77016) [Bug]: [CPU] cpu_fused_moe divides by zero on topk=0
- [#77015](https://github.com/vllm-project/vllm/issues/77015) [Bug]: [CPU] copy_and_expand_eagle_inputs_kernel_impl output capacity unchecked
- [#77014](https://github.com/vllm-project/vllm/issues/77014) [Bug]: [CPU] copy_and_expand_dflash_inputs_kernel_impl output capacity unchecked
- [#77013](https://github.com/vllm-project/vllm/issues/77013) [Bug]: [CPU] compute_slot_mapping writes past slot_mapping for a large query range
- [#77012](https://github.com/vllm-project/vllm/issues/77012) [Bug]: [CPU] compress_norm_rope_store writes into an empty state cache
- [#77011](https://github.com/vllm-project/vllm/issues/77011) [Bug]: [CPU] compress_norm_rope_store divides by a zero KV-cache block size
- [#77010](https://github.com/vllm-project/vllm/issues/77010) [Bug]: [CPU] chunk_gated_delta_rule indexes an empty state pool
- [#77008](https://github.com/vllm-project/vllm/issues/77008) [Bug]: [CPU] chunk_gated_delta_rule_cpu divides by zero on zero heads
- [#77007](https://github.com/vllm-project/vllm/issues/77007) [Bug]: [CPU] causal_conv1d_fwd_cpu dereferences an absent conv_states
- [#76781](https://github.com/vllm-project/vllm/issues/76781) [Bug]: [CPU] shm_all_gather divides by zero on empty input
- [#76778](https://github.com/vllm-project/vllm/issues/76778) [Bug]: [CPU] fused_experts_cpu output capacity unchecked
- [#76777](https://github.com/vllm-project/vllm/issues/76777) [Bug]: [CPU] cpu_fused_moe output capacity unchecked
- [#76776](https://github.com/vllm-project/vllm/issues/76776) [Bug]: [CPU] extend_attention_cpu output capacity unchecked
- [#76774](https://github.com/vllm-project/vllm/issues/76774) [Bug]: [CPU] decode_attention_cpu output capacity unchecked
- [#76773](https://github.com/vllm-project/vllm/issues/76773) [Bug]: [CPU] dynamic_scaled_int8_quant output capacity unchecked
- [#76772](https://github.com/vllm-project/vllm/issues/76772) [Bug]: [CPU] static_scaled_int8_quant output capacity unchecked
- [#76771](https://github.com/vllm-project/vllm/issues/76771) [Bug]: [CPU] bmm_cpu output third dimension unchecked
- [#76769](https://github.com/vllm-project/vllm/issues/76769) [Bug]: [CPU] vLLM CPU activation output-capacity family
- [#76762](https://github.com/vllm-project/vllm/issues/76762) [Bug]: [CPU] float8_linear_prepack_cpu divides by zero G
- [#76761](https://github.com/vllm-project/vllm/issues/76761) [Bug]: [CPU] float8_linear_prepack_cpu divides by zero K
- [#76760](https://github.com/vllm-project/vllm/issues/76760) [Bug]: [CPU] inverse_gptj_rope_o_proj_cpu uses positions without a cache bound
- [#76759](https://github.com/vllm-project/vllm/issues/76759) [Bug]: [CPU] compressor kernels use positions without a cache bound
- [#76758](https://github.com/vllm-project/vllm/issues/76758) [Bug]: [CPU] fused_qnorm_rope_kv_insert_cpu uses positions without bounds
- [#76756](https://github.com/vllm-project/vllm/issues/76756) [Bug]: [CPU] rotary_embedding uses positions as an unchecked cache row
- [#76752](https://github.com/vllm-project/vllm/issues/76752) [Bug]: [CPU] topk_transform_512_cpu reads page_tables without a width check
- [#76751](https://github.com/vllm-project/vllm/issues/76751) [Bug]: [CPU] compressor kv_slot_mapping writes the KV cache without bounds
- [#76750](https://github.com/vllm-project/vllm/issues/76750) [Bug]: [CPU] compressor gather_slots read state_cache without bounds
- [#76748](https://github.com/vllm-project/vllm/issues/76748) [Bug]: [CPU] fp8_paged_mqa_logits_cpu page_table entries unchecked
- [#76747](https://github.com/vllm-project/vllm/issues/76747) [Bug]: [CPU] fused_sigmoid_gating_delta_rule_update_cpu state index unchecked
- [#76746](https://github.com/vllm-project/vllm/issues/76746) [Bug]: [CPU] chunk_gated_delta_rule_cpu initial_state_indices unchecked
- [#76745](https://github.com/vllm-project/vllm/issues/76745) [Bug]: [CPU] selective_state_update_cpu state_batch_indices unchecked
- [#76742](https://github.com/vllm-project/vllm/issues/76742) [Bug]: [CPU] apply_logit_bias_cpu expanded_idx_mapping unchecked
- [#76741](https://github.com/vllm-project/vllm/issues/76741) [Bug]: [CPU] save_partial_states_cpu slot_mapping unchecked
- [#76740](https://github.com/vllm-project/vllm/issues/76740) [Bug]: [CPU] fused_qnorm_rope_kv_insert_cpu slot_mapping unchecked
- [#76738](https://github.com/vllm-project/vllm/issues/76738) [Bug]: [CPU] compute_slot_mapping zero block_size
- [#76724](https://github.com/vllm-project/vllm/issues/76724) [Bug]: [CPU] mla_decode_kvcache reads kv_cache with unvalidated block_tables values
- [#66131](https://github.com/vllm-project/vllm/issues/66131) [Bug][KV Connector][Kimi-K3.1-Pro] Local hybrid hit can exceed draft-attention coverage

### SGLang (`sgl-project/sglang`)

**Stars:** 40,147 · **Open issues:** 9,276 · **Last push:** <1h ago

On December 24, 2026, there were no new releases for SGLang. Key developments included several performance enhancements, such as the merging of #60904 which fused BF16 fully connected operations with SwiGLU in the diffusion/minimax-h3 model, and #60915 that introduced 2D L2-resident tiled attention for KL VAE bottlenecks in the diffusion/vae model. Notably, the documentation for GLM-5.4 was updated with new recipes for various hardware platforms in #60943. Significant issues were raised, including #60841, where the `_dcp_lse_combine_kernel` was found to propagate `NaN` from zero-weight empty shards, indicating potential critical bugs that need addressing. Overall, the day consisted primarily of development refinements and documentation updates.

#### ✅ Merged PRs
- [#60904](https://github.com/sgl-project/sglang/pull/60904) [Perf] diffusion/minimax-h3: Fuse BF16 fc1 + SwiGLU via SM10x 2-CTA CuTe-DSL epilogue
- [#60898](https://github.com/sgl-project/sglang/pull/60898) [Perf] diffusion/zimage: Fuse block-boundary norm, single-launch QK-RMSNorm+RoPE, and strided V SDPA
- [#60943](https://github.com/sgl-project/sglang/pull/60943) [Doc] cookbook: Add GLM-5.4 recipes for NVIDIA, AMD, TPU7x, and T-HEAD Zhenwu PPU
- [#61057](https://github.com/sgl-project/sglang/pull/61057) [Misc] diffusion: Revert #60903, #60906, and #60907
- [#60907](https://github.com/sgl-project/sglang/pull/60907) [Perf] diffusion/minimax-h3: Accelerate audio VAE resampling and balance multi-GPU decode tiles
- [#60906](https://github.com/sgl-project/sglang/pull/60906) [Perf] diffusion/t5: Fuse UMT5 encoder ops and batch CFG text encoding
- [#60903](https://github.com/sgl-project/sglang/pull/60903) [Perf] diffusion/ulysses: Parallelize multi-peer IPC copy streams, unify Triton gather, and serialize SM103 attention
- [#48308](https://github.com/sgl-project/sglang/pull/48308) [Feat] [Intel] Model-enabling: Enable Nemotron-H models on Xeon CPU
- [#58559](https://github.com/sgl-project/sglang/pull/58559) [Perf] multimodal/cache: Serve resent DeepSeek-V4.1 screenshots from the preprocess cache
- [#56619](https://github.com/sgl-project/sglang/pull/56619) [Fix] [AMD] aiter: Patch the MoE sort on the module aiter actually calls
- [#60044](https://github.com/sgl-project/sglang/pull/60044) [Feat] [Intel] GLM-5.3-Flash: [4/N] Add mHC CPU kernels
- [#55217](https://github.com/sgl-project/sglang/pull/55217) [Feat] [NPU] moe: Support ModelSlim Paged Experts in eager mode and full decode graphs
- [#61032](https://github.com/sgl-project/sglang/pull/61032) [CI] lint: Expand UT anti-pattern checks and add admission counterexamples
- [#61029](https://github.com/sgl-project/sglang/pull/61029) [Test] unit: Trim mock-wiring, source-scan, and low-value unit tests
- [#60833](https://github.com/sgl-project/sglang/pull/60833) [Doc] [AMD] cookbook: Add DeepSeek-V4.1-Flash MI355X DEP8 AgentX recipe
- [#60915](https://github.com/sgl-project/sglang/pull/60915) [Perf] [SM100] diffusion/vae: Add 2D L2-resident tiled attention for 512-wide KL VAE bottlenecks
- [#60905](https://github.com/sgl-project/sglang/pull/60905) [Perf] [SM120] diffusion: Enable fused cublasLt linear+GELU epilogue for large DiT token streams
- [#60902](https://github.com/sgl-project/sglang/pull/60902) [Perf] diffusion/moss-image: Fuse gated resnorm/QK-RoPE CUDA kernels and full-block paired CFG
- [#60845](https://github.com/sgl-project/sglang/pull/60845) [Refactor] kv-events: Name snapshot run fields, pass _send_pending its inputs
- [#61021](https://github.com/sgl-project/sglang/pull/61021) [CI] lint: Reject new mock-only tests and AST/source scans in tests
- [#59984](https://github.com/sgl-project/sglang/pull/59984) [CI] kimi_k31: Use breakable prefill CUDA graphs and automatic KV sizing on B300
- [#61016](https://github.com/sgl-project/sglang/pull/61016) [Fix] disaggregation: Validate aux_index bounds in AuxDataCodec.deserialize_data_to_buffer
- [#60136](https://github.com/sgl-project/sglang/pull/60136) [Fix] gdn: Fold pending ReplaySSM decode updates before mixed prefill
- [#59727](https://github.com/sgl-project/sglang/pull/59727) [Refactor] diffusion: Separate layer transfers from offload setup and hooks
- [#58853](https://github.com/sgl-project/sglang/pull/58853) [Refactor] diffusion/sana: Share dense and streaming DiT blocks and skip unused gates
- [#59296](https://github.com/sgl-project/sglang/pull/59296) [Fix] kv-events: Keep no replay history without a replay endpoint
- [#59730](https://github.com/sgl-project/sglang/pull/59730) [Refactor] diffusion: Group VLA modules and kernel backends by family
- [#58849](https://github.com/sgl-project/sglang/pull/58849) [Refactor] diffusion/loader: Share component load policies and group plain loaders
- [#58845](https://github.com/sgl-project/sglang/pull/58845) [Fix] diffusion/rollout: Preserve full replay conditioning across SP and batch splits
- [#46842](https://github.com/sgl-project/sglang/pull/46842) [Perf] glm: Overlap KDA CP input gathering with projection
- [#59537](https://github.com/sgl-project/sglang/pull/59537) [Doc] agents: Rewrite unit test admission criteria
- [#60574](https://github.com/sgl-project/sglang/pull/60574) [Perf] nemotron_decision: Share full state KV pages across FA4 reads
- [#54825](https://github.com/sgl-project/sglang/pull/54825) [Refactor] schedule_batch: Take the execution device from the caller
- [#51060](https://github.com/sgl-project/sglang/pull/51060) [Perf] hicache: park a finished request's tracking slot instead of waiting on its host-only checkpoint copy
- [#60932](https://github.com/sgl-project/sglang/pull/60932) [Refactor] disaggregation: Share KV ownership checks and prebuilt checkpoint handling
- [#60931](https://github.com/sgl-project/sglang/pull/60931) [Refactor] disaggregation: Allocate host KV receive buffers together with their window tails
- [#60930](https://github.com/sgl-project/sglang/pull/60930) [Refactor] disaggregation: Move device allocation for decode receives into the memory layer
- [#60972](https://github.com/sgl-project/sglang/pull/60972) [Fix] rust-server: Keep disconnect aborts behind queued generations
- [#60853](https://github.com/sgl-project/sglang/pull/60853) [Fix] graph: Zero the padded input_ids tail on decode CUDA graph replay
- [#60655](https://github.com/sgl-project/sglang/pull/60655) [Fix] pp: Keep the comm stream and stage-capacity exchange across init_pp_loop_state re-entry
- [#60336](https://github.com/sgl-project/sglang/pull/60336) [Fix] qwen: Pass M-RoPE positions in multimodal Qwen 3.5 and Qwen 4 MTP
- [#60929](https://github.com/sgl-project/sglang/pull/60929) [Refactor] disaggregation: Separate decode admission decisions from memory reclaim
- [#60928](https://github.com/sgl-project/sglang/pull/60928) [Refactor] disaggregation: Separate decode queue scans from memory budgets
- [#60927](https://github.com/sgl-project/sglang/pull/60927) [Refactor] disaggregation: Centralize decode preallocation demand and capacity checks
- [#60545](https://github.com/sgl-project/sglang/pull/60545) [Feat] [NPU] Indexer: Add support for MXFP4/MXFP8 quantization

#### 🐛 New Issues
- [#60841](https://github.com/sgl-project/sglang/issues/60841) [Bug] `_dcp_lse_combine_kernel` propagates `NaN` from zero-weight empty shards (`lse = -inf`) 💬3
- [#60965](https://github.com/sgl-project/sglang/issues/60965) [Bug] `--attention-backend flashinfer` with `--dcp-size 2` and NGRAM on an MLA model crashes during startup with a query shape error; the combination is not rejected 💬2
- [#60935](https://github.com/sgl-project/sglang/issues/60935) [Bug] HiCache HF3FS: a read can return another key's page as a hit if the page is evicted and reused before the read 💬2
- [#60842](https://github.com/sgl-project/sglang/issues/60842) [Bug] row_logsumexp and row_logsumexp_topk return inconsistent log_sum for multi-block rows with infinite maxima 💬2
- [#61020](https://github.com/sgl-project/sglang/issues/61020) [Bug] minimax-m2 and ernie55 tool-call parsers drop leading and trailing newlines from string arguments 💬1
- [#61007](https://github.com/sgl-project/sglang/issues/61007) [Bug] Duplicate BOS token on text-only Responses API requests to multimodal models 💬1
- [#60952](https://github.com/sgl-project/sglang/issues/60952) [Bug] [NPU] Severe performance degradation under HBM pressure with recoverable allocator OOM warnings `bug` `performance` `npu` `GLM` 💬1
- [#60934](https://github.com/sgl-project/sglang/issues/60934) Qwen4 BF16 TP8 + DFlash2 hangs in GDN/FLA extend on Hygon BW (DTK 26.04.1, sglang 0.5.23+hcu.dtk26041) 💬1
- [#60840](https://github.com/sgl-project/sglang/issues/60840) [Bug] HermesDetector batch/stream divergence: unclosed <tool_call> at EOF emits spurious tool call in streaming only 💬1
- [#60795](https://github.com/sgl-project/sglang/issues/60795) [Bug] MiniMax-H3: "Inplace update to inference tensor outside InferenceMode" during warmup when serving without --quantization convrot_int8 💬1
- [#61040](https://github.com/sgl-project/sglang/issues/61040) [Bug] SGLang v1.0.1 auto-selects incorrect reasoning parser for Qwen3.8-Flash-Next
- [#61025](https://github.com/sgl-project/sglang/issues/61025) [Bug] fused_qk_gemma_rmsnorm_cpu divides by zero when head_dim=0
- [#60941](https://github.com/sgl-project/sglang/issues/60941) Cannot join SGL slack Channel
- [#60794](https://github.com/sgl-project/sglang/issues/60794) Closed
- [#60835](https://github.com/sgl-project/sglang/issues/60835) [RFC] [Simulator] Preserve native SGLang CLI execution intent for CPU simulation and predictor consumption
- [#60804](https://github.com/sgl-project/sglang/issues/60804) [Bug] Truss benchmark counts max_tokens even when the server reports early completion
- [#60786](https://github.com/sgl-project/sglang/issues/60786) [Bug] pythonic tool-call parser returns the call as text when the tool name has a hyphen or a dot
- [#60783](https://github.com/sgl-project/sglang/issues/60783) [Bug] llama3 tool-call parser drops part of a streamed JSON answer that has a `"name"` key
- [#60760](https://github.com/sgl-project/sglang/issues/60760) [Security] HF3FS metadata server accepts unauthenticated metadata read/write requests

#### 🔒 Closed Issues
- [#43671](https://github.com/sgl-project/sglang/issues/43671) [Feature][Diffusion] Add native SANA-Sprint 0.6B support
- [#59531](https://github.com/sgl-project/sglang/issues/59531) [Doc/Test] Rewrite unit-test-admission.md to stop AI-generated slop unit tests
- [#52213](https://github.com/sgl-project/sglang/issues/52213) [Perf] hicache: unconditional _all_reduce_attn_groups in the drain collective when the linker is idle
- [#46335](https://github.com/sgl-project/sglang/issues/46335) [Bug] compressed-tensors: Untargeted layers fail with "Unable to find matching target"
- [#46326](https://github.com/sgl-project/sglang/issues/46326) [Bug] ValueError: The checkpoint you are trying to load has model type `qwen4_exp` but Transformers does not recognize this architecture.
- [#46314](https://github.com/sgl-project/sglang/issues/46314) [Bug] diffusion quantization layer: 11 correctness bugs (ModelSlim MXFP4, rowwise FP8/gfx1250, MXFP4 ROCm, KitchenW4A4, Nunchaku)
- [#46312](https://github.com/sgl-project/sglang/issues/46312) [Bug] DeepSeek AWQ checkpoints fail to load on CUDA: ModuleNotFoundError: No module named 'sglang.kernel_api_logging'
- [#46302](https://github.com/sgl-project/sglang/issues/46302) [Perf] diffusion quantization layer: fix 6 real perf/overhead bugs
- [#46297](https://github.com/sgl-project/sglang/issues/46297) [Feature] add chat and completions to the shared v1.api protos
- [#56568](https://github.com/sgl-project/sglang/issues/56568) [Bug] [sgl_kernel] topk_sigmoid, moe_sum, sgl_per_token_quant_fp8, group-quant v1, *_and_mul: empty batch leaves a sticky launch error, and offset views fault later
- [#57152](https://github.com/sgl-project/sglang/issues/57152) [Bug] [NPU] Ascend split KV fails to release pages on PD decode retraction
- [#60573](https://github.com/sgl-project/sglang/issues/60573) [Feature] Nemotron Decision: Reduce repeated state KV gathers in packed FA4 attention
- [#58262](https://github.com/sgl-project/sglang/issues/58262) [Bug] diffusion: apply_flashinfer_rope_qk_inplace dispatches FP32 inputs to 16-bit FlashInfer kernel
- [#60794](https://github.com/sgl-project/sglang/issues/60794) Closed
- [#48473](https://github.com/sgl-project/sglang/issues/48473) Feature request: in-process output sink instead of the detokenizer/tokenizer sockets
- [#48461](https://github.com/sgl-project/sglang/issues/48461) `HybridLinearKVPool` ignores `v_head_dim` for the full-attention MHA pool (hybrid linear-attention models with V head dim != K head dim)

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,436 · **Open issues:** 3,363 · **Last push:** <1h ago

On December 24, 2026, the llama.cpp project released version b13681, which introduced the ability to gather DFlash target features on the target device. This build followed closely behind several other updates, including b13680, which improved precision in the hexagon module, and b13679, which optimized CUDA instantiations by trimming unused ncols2 variants. Notably, the merged pull requests included enhancements for Jinja, allowing the support of a count argument in string replacements, and improvements in OpenCL and Vulkan support to ensure better compatibility with various graphics drivers and platforms. However, a significant new issue has emerged regarding performance degradation in Vulkan on RDNA2 GPUs, raising concerns about efficiency in decoding after recent changes.

#### 🚀 New Releases
- [b13681](https://github.com/ggml-org/llama.cpp/releases/tag/b13681) b13681
- [b13680](https://github.com/ggml-org/llama.cpp/releases/tag/b13680) b13680
- [b13679](https://github.com/ggml-org/llama.cpp/releases/tag/b13679) b13679
- [b13678](https://github.com/ggml-org/llama.cpp/releases/tag/b13678) b13678
- [b13677](https://github.com/ggml-org/llama.cpp/releases/tag/b13677) b13677
- [b13676](https://github.com/ggml-org/llama.cpp/releases/tag/b13676) b13676
- [b13675](https://github.com/ggml-org/llama.cpp/releases/tag/b13675) b13675
- [b13673](https://github.com/ggml-org/llama.cpp/releases/tag/b13673) b13673
- [b13672](https://github.com/ggml-org/llama.cpp/releases/tag/b13672) b13672
- [b13671](https://github.com/ggml-org/llama.cpp/releases/tag/b13671) b13671

#### ✅ Merged PRs
- [#35642](https://github.com/ggml-org/llama.cpp/pull/35642) llama : gather DFlash target features on the target device
- [#34902](https://github.com/ggml-org/llama.cpp/pull/34902) hexagon: improve precision of GDN F16 output path
- [#35697](https://github.com/ggml-org/llama.cpp/pull/35697) CUDA: trim unused ncols2 FA instantiations
- [#35692](https://github.com/ggml-org/llama.cpp/pull/35692) opencl: support PAD_REFLECT_1D
- [#35515](https://github.com/ggml-org/llama.cpp/pull/35515) opencl : fix startup with older Android drivers
- [#34944](https://github.com/ggml-org/llama.cpp/pull/34944) ggml : compute GLU in place
- [#35717](https://github.com/ggml-org/llama.cpp/pull/35717) vulkan: keep unused FA shared arrays 16-byte aligned (Fix CI)
- [#35652](https://github.com/ggml-org/llama.cpp/pull/35652) jinja : support count argument in string replace
- [#33732](https://github.com/ggml-org/llama.cpp/pull/33732) docs : acknowledge more projects in README
- [#35703](https://github.com/ggml-org/llama.cpp/pull/35703) webgpu: destroy every device at exit, not only the first one
- [#35668](https://github.com/ggml-org/llama.cpp/pull/35668) webgpu: Fix CI, compute F32 MUL_MAT_ID and small K MUL_MAT in f32 instead of raising the tolerance
- [#35512](https://github.com/ggml-org/llama.cpp/pull/35512) cuda : overlap MoE shared expert with in-graph cache fills
- [#35273](https://github.com/ggml-org/llama.cpp/pull/35273) server : move mtmd embeddings to llama_batch_ext directly
- [#35691](https://github.com/ggml-org/llama.cpp/pull/35691) jinja : respect case_sensitive in sort, min, max, unique and dictsort
- [#34817](https://github.com/ggml-org/llama.cpp/pull/34817) ggml-et: fix/propagate non-positive norm scale instead of early return
- [#35594](https://github.com/ggml-org/llama.cpp/pull/35594) HIP: reuse NVFP4 weight decoding across unrolled MMVQ columns
- [#35247](https://github.com/ggml-org/llama.cpp/pull/35247) ggml-cuda : use cuBLAS instead of MMQ based on ne11-analysis on sm_80
- [#35664](https://github.com/ggml-org/llama.cpp/pull/35664) webgpu : fix ADD_ID binding aliasing, mul_mat vec4 alignment and nemochonk tolerance check
- [#35000](https://github.com/ggml-org/llama.cpp/pull/35000) vulkan: use larger mul_mat_vec workgroups for 8-bit and 16-bit weights on AMD RDNA3
- [#35468](https://github.com/ggml-org/llama.cpp/pull/35468) HIP/CUDA: global memory argsort for rows wider than the shared memory
- [#35545](https://github.com/ggml-org/llama.cpp/pull/35545) CUDA: split long CUMSUM rows into segments without CUB
- [#35077](https://github.com/ggml-org/llama.cpp/pull/35077) metal : guard the bf16 tensor FA kernels with GGML_METAL_HAS_BF16
- [#35678](https://github.com/ggml-org/llama.cpp/pull/35678) scripts : accept fit_target and fit_min_ctx in compare-llama-bench.py --show
- [#35669](https://github.com/ggml-org/llama.cpp/pull/35669) scripts : fix compare-llama-bench.py crash on JSON/JSONL/CSV input without --tool
- [#35675](https://github.com/ggml-org/llama.cpp/pull/35675) ui: refine reasoning and microphone controls
- [#35135](https://github.com/ggml-org/llama.cpp/pull/35135) webgpu: fix CI, destroy the device before the driver cleans up at exit
- [#35654](https://github.com/ggml-org/llama.cpp/pull/35654) jinja : implement str.isalnum()
- [#35666](https://github.com/ggml-org/llama.cpp/pull/35666) imatrix : guard collect_imatrix against ops without sources
- [#35251](https://github.com/ggml-org/llama.cpp/pull/35251) skills : add test-backend-ops skill
- [#35571](https://github.com/ggml-org/llama.cpp/pull/35571) convert : reject duplicate tensor names across shards
- [#35665](https://github.com/ggml-org/llama.cpp/pull/35665) ui: keep the quantizer badge visible during model downloads
- [#35645](https://github.com/ggml-org/llama.cpp/pull/35645) convert : download tokenizer.jsonl for --remote models
- [#35659](https://github.com/ggml-org/llama.cpp/pull/35659) metal: Fix CI, misaligned matrix loads in mul_mm
- [#35572](https://github.com/ggml-org/llama.cpp/pull/35572) CUDA: avoid cublasSgemmBatched on misaligned OUT_PROD matrices
- [#35567](https://github.com/ggml-org/llama.cpp/pull/35567) CUDA: avoid cublasGemmBatchedEx when batch pointers are not 16-byte aligned
- [#35655](https://github.com/ggml-org/llama.cpp/pull/35655) openvino: CI fixes, multimodal, MoE and recurrent model updates.
- [#35601](https://github.com/ggml-org/llama.cpp/pull/35601) vulkan: one-warp mul_mat_id tiles for Adreno 850 with cooperative matrix
- [#35596](https://github.com/ggml-org/llama.cpp/pull/35596) vulkan: submit more often on Qualcomm to stay under the GPU timeout
- [#34531](https://github.com/ggml-org/llama.cpp/pull/34531) server : reject out-of-range id_slot in slot actions (#34510)

#### 🐛 New Issues
- [#35701](https://github.com/ggml-org/llama.cpp/issues/35701) Vulkan (RDNA2 / RX 6800 XT / RADV): codegen drops greedy DFlash2 acceptance (75.4% → 65.2%, -16.7% tok/s) while speeding up no-draft (+2.3–5.8%) 💬7
- [#35711](https://github.com/ggml-org/llama.cpp/issues/35711) Feature Request: Faster expert selection on CUDA for models with 40 experts or any not power of 2 models `enhancement` 💬4
- [#35721](https://github.com/ggml-org/llama.cpp/issues/35721) Misc. bug: Incorrect weight_scale in converted BitNet model `bug-unconfirmed` 💬3
- [#35653](https://github.com/ggml-org/llama.cpp/issues/35653) Eval bug: Muse Glimmer 1.5 + draft-dflash2 (Vulkan, Windows) changes greedy output on Japanese prose — target skips <|eot|> and generates a fake user turn; no-draft run ends normally 💬2
- [#35736](https://github.com/ggml-org/llama.cpp/issues/35736) Feature Request: nvfp4 ternary `enhancement` 💬1
- [#35715](https://github.com/ggml-org/llama.cpp/issues/35715) Misc. bug: Vulkan: Qwen4-35B-A3B decode 2.5x slower on Intel Raptor Lake iGPU since b13151, GGML_VK_DISABLE_FUSION=1 restores it `bug-unconfirmed` 💬1
- [#35725](https://github.com/ggml-org/llama.cpp/issues/35725) Tensor Split Failure and End of Graph Abort `bug-unconfirmed` 💬1
- [#35688](https://github.com/ggml-org/llama.cpp/issues/35688) Vulkan (RDNA2 / RX 6800 XT / RADV): PR #34011 graph replay regresses Qwen4-35B-A3B + DFlash2 decode by 24–41% 💬1
- [#35651](https://github.com/ggml-org/llama.cpp/issues/35651) Misc. bug: llama-imatrix segfaults when the graph has an op without sources (GGML_OP_ARANGE) 💬1
- [#35732](https://github.com/ggml-org/llama.cpp/issues/35732) Misc. bug: MiniMax-M3.1 GGUFs fail to load when indexer metadata is absent `bug-unconfirmed`
- [#35723](https://github.com/ggml-org/llama.cpp/issues/35723) Misc. bug: CUDA GROUP_NORM mixes samples and misnormalizes partial groups
- [#35712](https://github.com/ggml-org/llama.cpp/issues/35712) DeepSeek-V4.1-Flash IQ1_S/IQ1_M produce non-finite logits on GPU (b13559, CUDA, RTX 5090); CPU fine
- [#35709](https://github.com/ggml-org/llama.cpp/issues/35709) Feature Request: GLM-5.4 text support
- [#35695](https://github.com/ggml-org/llama.cpp/issues/35695) Feature Request: convert SarvamMLAForCausalLM (Sarvam-105B)
- [#35693](https://github.com/ggml-org/llama.cpp/issues/35693) Eval: CPU flash attention produces different output depending on thread count at temperature 0
- [#35685](https://github.com/ggml-org/llama.cpp/issues/35685) Eval bug: Vulkan batch-position-dependent numerical instability causes inconsistent confidence scores for identical Julia-1-Q8_0 inputs on AMD Radeon 8060S `bug-unconfirmed`
- [#35680](https://github.com/ggml-org/llama.cpp/issues/35680) Compile bug: vulkan-shaders/flash_attn_cm1.comp fails to build `bug-unconfirmed`
- [#35647](https://github.com/ggml-org/llama.cpp/issues/35647) Misc. bug: ui: Model selector pushes submit button off screen `bug-unconfirmed`
- [#35662](https://github.com/ggml-org/llama.cpp/issues/35662) gemma-4-E4B (MatFormer early-exit): greedy output diverges at the first generated token when KV state is saved/restored vs freshly prefilled
- [#35661](https://github.com/ggml-org/llama.cpp/issues/35661) ggml-vulkan: device lost (address fault) on Qwen3.8/Qwen3.5/Qwen4 hybrid-MoE models — empty output, prefill decode failed
- [#35660](https://github.com/ggml-org/llama.cpp/issues/35660) Feature Request: word level timestamps for Cohere Transcribe 2.0 `enhancement`

#### 🔒 Closed Issues
- [#29949](https://github.com/ggml-org/llama.cpp/issues/29949) Feature Request: MoE expert cache with GPU-resident LRU - cache decisions and copies run on the GPU inside the compute graph
- [#24090](https://github.com/ggml-org/llama.cpp/issues/24090) Feature Request: WebUI - Projects / Folders for Conversations
- [#21545](https://github.com/ggml-org/llama.cpp/issues/21545) server: Add model capabilities information (instruction, embedding etc.)
- [#24943](https://github.com/ggml-org/llama.cpp/issues/24943) Misc. bug: Vulkan: stable-diffusion.cpp: VAE garbles images when there is too little available VRAM
- [#27674](https://github.com/ggml-org/llama.cpp/issues/27674) Eval bug: assertion failed in launch_fattn
- [#23948](https://github.com/ggml-org/llama.cpp/issues/23948) Feature request: (server) file upload API
- [#35721](https://github.com/ggml-org/llama.cpp/issues/35721) Misc. bug: Incorrect weight_scale in converted BitNet model
- [#31700](https://github.com/ggml-org/llama.cpp/issues/31700) Misc. bug: cache_reuse disabled for multimodal models (Qwen-VL)
- [#31911](https://github.com/ggml-org/llama.cpp/issues/31911) scripts/moe-cache-tune.py: device_room() under-reports free VRAM when a draft model is loaded
- [#34999](https://github.com/ggml-org/llama.cpp/issues/34999) Feature Request: Vulkan: larger mul_mat_vec workgroups for 8-bit and 16-bit weights on AMD RDNA3
- [#35581](https://github.com/ggml-org/llama.cpp/issues/35581) Misc. bug: DFlash2 prefill is 12% slower on CUDA since #35226 if drafter is on another GPU
- [#31881](https://github.com/ggml-org/llama.cpp/issues/31881) Discussion: physics/bounds sanity checks for tool-call argument generation
- [#31889](https://github.com/ggml-org/llama.cpp/issues/31889) Eval bug: Hexagon (HTP v73, Snapdragon 8s Gen 3) produces empty / garbage output for PLaMo 3 (plamo3) Q4_0, CPU is correct
- [#31901](https://github.com/ggml-org/llama.cpp/issues/31901) Eval bug: llama.cpp auto-picks the wrong EOT token for Llama 3 GGUFs without `eot_token_id`, causing generation to never stop
- [#31920](https://github.com/ggml-org/llama.cpp/issues/31920) CUDA: dedicated mul_mat_id path for F32 activations with strided experts
- [#35651](https://github.com/ggml-org/llama.cpp/issues/35651) Misc. bug: llama-imatrix segfaults when the graph has an op without sources (GGML_OP_ARANGE)
- [#34510](https://github.com/ggml-org/llama.cpp/issues/34510) Misc. bug: Slot erase, save and restore act on a different slot when id_slot is out of range
- [#35370](https://github.com/ggml-org/llama.cpp/issues/35370) Android Snapdragon release: libggml-opencl.so hard-imports the OpenCL 3.0 symbol clCreateBufferWithProperties, so llama-server cannot start at all on pre-3.0 Adreno drivers
- [#35481](https://github.com/ggml-org/llama.cpp/issues/35481) common/jinja: string replace with a positive count is not implemented
- [#35641](https://github.com/ggml-org/llama.cpp/issues/35641) Misc. bug: starcoder2 GGUF rope.dimension_count=4
- [#35640](https://github.com/ggml-org/llama.cpp/issues/35640) Misc. bug: starcoder2 GGUF key_length=0
- [#35639](https://github.com/ggml-org/llama.cpp/issues/35639) Misc. bug: stablelm GGUF key_length=0
- [#35638](https://github.com/ggml-org/llama.cpp/issues/35638) Misc. bug: qwen3 GGUF rope.dimension_count=4 aborts in the attention graph
- [#35637](https://github.com/ggml-org/llama.cpp/issues/35637) Misc. bug: qwen2 GGUF rope.dimension_count=4 aborts in the attention graph
- [#35636](https://github.com/ggml-org/llama.cpp/issues/35636) Misc. bug: minicpm GGUF rope.dimension_count=4
- [#35635](https://github.com/ggml-org/llama.cpp/issues/35635) Misc. bug: internlm2 GGUF rope.dimension_count=4
- [#35634](https://github.com/ggml-org/llama.cpp/issues/35634) Misc. bug: internlm2 GGUF key_length=0
- [#35633](https://github.com/ggml-org/llama.cpp/issues/35633) Misc. bug: ggml_win_part divides by zero when the window size is zero
- [#35632](https://github.com/ggml-org/llama.cpp/issues/35632) Misc. bug: ggml_upscale scale_factor 0 asserts
- [#35631](https://github.com/ggml-org/llama.cpp/issues/35631) Misc. bug: ggml_tri 鈥?triangular mask on non-square tensor
- [#35630](https://github.com/ggml-org/llama.cpp/issues/35630) Misc. bug: ggml_sub 鈥?sub with zero-dim broadcast operand
- [#35629](https://github.com/ggml-org/llama.cpp/issues/35629) Misc. bug: ggml_ssm_scan aborts on K=0
- [#35628](https://github.com/ggml-org/llama.cpp/issues/35628) Misc. bug: ggml_soft_max_ext 鈥?mask width differs from logits width
- [#35627](https://github.com/ggml-org/llama.cpp/issues/35627) Misc. bug: ggml_set_rows 鈥?destination row out of range / negative
- [#35626](https://github.com/ggml-org/llama.cpp/issues/35626) Misc. bug: ggml_roll 鈥?roll on zero-width tensor
- [#35625](https://github.com/ggml-org/llama.cpp/issues/35625) Misc. bug: ggml_pool_2d stride 0 reaches a negative output-size assert
- [#35624](https://github.com/ggml-org/llama.cpp/issues/35624) Misc. bug: ggml_pool_1d 鈥?stride 0 produces negative/zero output width
- [#35623](https://github.com/ggml-org/llama.cpp/issues/35623) Misc. bug: ggml_pad_reflect_1d accepts a negative pad and asserts
- [#35622](https://github.com/ggml-org/llama.cpp/issues/35622) Misc. bug: ggml_pad 鈥?negative pad
- [#35621](https://github.com/ggml-org/llama.cpp/issues/35621) Misc. bug: ggml_out_prod 鈥?outer product with zero dim
- [#35620](https://github.com/ggml-org/llama.cpp/issues/35620) Misc. bug: ggml_mul_mat 鈥?matmul with zero K
- [#35619](https://github.com/ggml-org/llama.cpp/issues/35619) Misc. bug: ggml_mul 鈥?mul with zero-dim broadcast operand
- [#35617](https://github.com/ggml-org/llama.cpp/issues/35617) Misc. bug: ggml_im2col_3d divides by zero on zero input channels
- [#35616](https://github.com/ggml-org/llama.cpp/issues/35616) Misc. bug: ggml_group_norm 鈥?n_groups=0
- [#35615](https://github.com/ggml-org/llama.cpp/issues/35615) Misc. bug: ggml_get_rows 鈥?row index out of range / negative
- [#35614](https://github.com/ggml-org/llama.cpp/issues/35614) Misc. bug: quantized get_rows aborts on an out-of-range row index
- [#35613](https://github.com/ggml-org/llama.cpp/issues/35613) Misc. bug: ggml_div 鈥?div with zero-dim broadcast operand
- [#35612](https://github.com/ggml-org/llama.cpp/issues/35612) Misc. bug: ggml_conv_1d 鈥?zero-width kernel
- [#35611](https://github.com/ggml-org/llama.cpp/issues/35611) Misc. bug: ggml_concat 鈥?zero-dim concat passes null source to memcpy
- [#35610](https://github.com/ggml-org/llama.cpp/issues/35610) Misc. bug: ggml_add 鈥?add with zero-dim broadcast operand
- [#35609](https://github.com/ggml-org/llama.cpp/issues/35609) Misc. bug: exaone GGUF rope.dimension_count=4
- [#35608](https://github.com/ggml-org/llama.cpp/issues/35608) Misc. bug: GGUF rms_norm_epsilon=0 reaches an rms_norm kernel assertion
- [#35376](https://github.com/ggml-org/llama.cpp/issues/35376) Misc. bug: Qwen2 GGUF with attention.key_length=0 aborts on GGML_ASSERT
- [#35375](https://github.com/ggml-org/llama.cpp/issues/35375) Misc. bug: ggml_rope_ext(n_dims=0) loops indefinitely; rope.dimension_count=0 aborts at first decode
- [#35374](https://github.com/ggml-org/llama.cpp/issues/35374) Misc. bug: SIGFPE on model load from zero-valued GGUF metadata in load_arch_tensors

### Ollama (`ollama/ollama`)

**Stars:** 191,220 · **Open issues:** 5,341 · **Last push:** <1h ago

On December 24, 2026, Ollama did not release any new versions, but several notable pull requests were merged, enhancing functionality and user experience. Key changes included a rewrite of the Muse Glimmer tool calling, improvements to input rendering and text selection in the `ollama run -x` command, and enhancements for handling split escape sequences and permission colors. Additionally, a new environment variable, `OLLAMA_DRAFT_NUM_PREDICT`, was introduced to control speculative decoding depth. Among the new issues, the most significant is #20854, which highlights a parsing problem for the Qwen4-Exp model, where the entire reply is incorrectly labeled as reasoning when a special token is involved.

#### ✅ Merged PRs
- [#20855](https://github.com/ollama/ollama/pull/20855) parsers: rewrite Muse Glimmer tool calling
- [#20861](https://github.com/ollama/ollama/pull/20861) ci: skip standalone macOS MLX tests for isolated CLI changes
- [#20863](https://github.com/ollama/ollama/pull/20863) cmd: handle split escape sequences and unify permission colors in ollama run -x
- [#20860](https://github.com/ollama/ollama/pull/20860) cmd: improve input, rendering, and text selection in ollama run -x

#### 🐛 New Issues
- [#20854](https://github.com/ollama/ollama/issues/20854) Thinking not parsed for Qwen4-Exp: whole reply labelled as reasoning when </think> is a special token 💬3
- [#20858](https://github.com/ollama/ollama/issues/20858) MLX prefix cache: vision request served from cached prefix gives different (worse) structured output than fresh evaluation `bug` 💬1
- [#20848](https://github.com/ollama/ollama/issues/20848) Provenance of the official qwen3.8:27b-mlx build: source revision and conversion details
- [#20844](https://github.com/ollama/ollama/issues/20844) Add OLLAMA_DRAFT_NUM_PREDICT environment variable to control speculative decoding depth `feature request`
- [#20843](https://github.com/ollama/ollama/issues/20843) Write documentation
- [#20841](https://github.com/ollama/ollama/issues/20841) ollama cloud: Regarding the billing issue of DeepSeek Flash 1017 `bug`
- [#20837](https://github.com/ollama/ollama/issues/20837) model/parsers: proposal to guard closed <tool_call> parsing in GLM46/GLM47/GLM53 when tools are declared and functionName is undeclared

#### 🔒 Closed Issues
- [#20829](https://github.com/ollama/ollama/issues/20829) github.com/topics/android

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,626 · **Open issues:** 6,430 · **Last push:** <1h ago

On December 24, 2026, LiteLLM released version v1.116.0-rc.1, which includes the resolution of 302 issues and the addition of 91 features, marking a significant update with a total of 563 pull requests completed. Notably, features merged include the ability for roles to modify MCP server settings, as well as improvements to cost management and error handling within the proxy. Among the recent issues, a bug related to the silent drop of spend logs when the database is unavailable (#61012) garnered attention, highlighting potential impacts on logging and readiness. The release signifies continued progress in addressing user needs and enhancing system robustness.

#### 🚀 New Releases
- [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) v1.116.0-rc.1
- [v1.108.35](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) 1.108.35 (LTS)
- [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) 1.108.34 (LTS)

#### ✅ Merged PRs
- [#61273](https://github.com/BerriAI/litellm/pull/61273) fix(cost): bill the cost xAI or Perplexity stated on a custom-priced /v1/responses call that sent no price
- [#61289](https://github.com/BerriAI/litellm/pull/61289) fix(switchyard): show full spend and classification cost beside a partly compared router
- [#61268](https://github.com/BerriAI/litellm/pull/61268) fix(terraform): keep team members and their spend when /team/info cannot be read after an add
- [#61274](https://github.com/BerriAI/litellm/pull/61274) fix(proxy): stop logging and charging a client disconnect when a Gemini stream's first event is an error
- [#61267](https://github.com/BerriAI/litellm/pull/61267) fix(cost): keep the long-context and 12-hour batch cache write rates beside a custom flat cache price
- [#59523](https://github.com/BerriAI/litellm/pull/59523) fix(proxy): reject /team/member_update for a user_id that is not on the team
- [#61251](https://github.com/BerriAI/litellm/pull/61251) fix(responses): backport #60872, #60994, #61090 and #61118 to stable/1.115.x for Claude thinking replay
- [#60240](https://github.com/BerriAI/litellm/pull/60240) fix(mcp): let API-key-only callers connect to true_passthrough servers
- [#61271](https://github.com/BerriAI/litellm/pull/61271) fix(compression): resend the compressed history Claude's replayed thinking was signed after
- [#61272](https://github.com/BerriAI/litellm/pull/61272) fix(proxy): count tokens without the PDF and tools inference drops
- [#59786](https://github.com/BerriAI/litellm/pull/59786) test(mistral): pin the token limit mapping
- [#61270](https://github.com/BerriAI/litellm/pull/61270) fix(mcp): keep serving a server's instructions after it refused another caller's credential
- [#61269](https://github.com/BerriAI/litellm/pull/61269) fix(cost-map): give two Bedrock Claude rows in APAC and Japan a token counter and drop the unused one from two India rows
- [#60360](https://github.com/BerriAI/litellm/pull/60360) feat(roles): let a role change a saved MCP server's allowed tools, instructions and settings
- [#61266](https://github.com/BerriAI/litellm/pull/61266) fix(ui): load the loading-screen logo from the bundle so it resolves under a server root path
- [#59241](https://github.com/BerriAI/litellm/pull/59241) fix(ui): make alert type switches work before Slack alerting is set up
- [#61261](https://github.com/BerriAI/litellm/pull/61261) feat(azure_storage): team and key folders for Azure Data Lake logs on stable/1.115.x (backport #58748)
- [#61254](https://github.com/BerriAI/litellm/pull/61254) fix(bedrock): drop web_search with drop_params outside the regions that run it on the Responses API
- [#61237](https://github.com/BerriAI/litellm/pull/61237) test: move the e2e tests that import litellm to integration
- [#60987](https://github.com/BerriAI/litellm/pull/60987) feat(model-catalog): accept bedrock_supports_native_structured_output_by_default_v2 on cost map rows
- [#61206](https://github.com/BerriAI/litellm/pull/61206) fix(responses): log the provider request id when a streamed response breaks or the client leaves
- [#61264](https://github.com/BerriAI/litellm/pull/61264) docs(anthropic): remove the in-tree Claude subscriptions notes file
- [#60982](https://github.com/BerriAI/litellm/pull/60982) fix(safeguards): send the end user to each classifier deployment that takes it, and say why a decision flags a tool call
- [#61209](https://github.com/BerriAI/litellm/pull/61209) fix(mcp): apply the client IP rule to tools/call on the aggregate endpoint
- [#59973](https://github.com/BerriAI/litellm/pull/59973) feat(roles): let a role create, change and delete MCP toolsets from the dashboard
- [#61174](https://github.com/BerriAI/litellm/pull/61174) test(e2e): drop the Claude Code non-streaming cells that send streaming requests
- [#61244](https://github.com/BerriAI/litellm/pull/61244) fix(bedrock): backport #61118 to stable/1.114.x so Converse gets thinking and text back in the order Claude wrote them
- [#59557](https://github.com/BerriAI/litellm/pull/59557) fix(logging)!: log what a logging_only guardrail masked in the standard logging payload and spend row
- [#61240](https://github.com/BerriAI/litellm/pull/61240) fix(guardrails): keep the picker's list option out of the API schema
- [#61239](https://github.com/BerriAI/litellm/pull/61239) fix(cost-map): count tokens for six more Bedrock Claude rows in Europe, Japan, APAC, and Mantle
- [#61220](https://github.com/BerriAI/litellm/pull/61220) fix(proxy): manage stored models that set provider_affinity_header or daily_reset_time on stable/1.115.x (backport #58749)
- [#61236](https://github.com/BerriAI/litellm/pull/61236) fix(responses): backport #60872, #60994, and #61090 thinking block replay to stable/1.114.x
- [#61238](https://github.com/BerriAI/litellm/pull/61238) fix(cost-map): add fal_ai kling v4.5-preview reference-to-video, reprice Luma Ray 3.2 text-to-video, and add resolution tiers to 6 Gemini image rows
- [#61214](https://github.com/BerriAI/litellm/pull/61214) test(responses): cover a user follow-up after a text answer with thinking between its text
- [#61216](https://github.com/BerriAI/litellm/pull/61216) fix(datadog): put decision answers and confidence on LLM Observability spans
- [#60855](https://github.com/BerriAI/litellm/pull/60855) fix(proxy): let No Default Models teams through the organization model check
- [#59990](https://github.com/BerriAI/litellm/pull/59990) fix(roles): offer only guardrails that run for the person in the guardrail pickers
- [#59977](https://github.com/BerriAI/litellm/pull/59977) feat(roles): let a role read, create, change and delete MCP toolsets
- [#61221](https://github.com/BerriAI/litellm/pull/61221) fix(helm): stop appgw prefix paths from capturing MCP server routes
- [#61159](https://github.com/BerriAI/litellm/pull/61159) fix(proxy): answer 503 when Postgres says the database is not currently accepting connections
- [#59483](https://github.com/BerriAI/litellm/pull/59483) fix(terraform): set max_budget_in_team on litellm_team_member when the user is already on the team
- [#61024](https://github.com/BerriAI/litellm/pull/61024) fix(helm): add an appgw ingress controller for Azure Application Gateway
- [#61060](https://github.com/BerriAI/litellm/pull/61060) ci(test-rust-db): skip the Rust bridge build in the database queries job
- [#60952](https://github.com/BerriAI/litellm/pull/60952) fix(proxy): close the provider stream when a client hangs up on /cursor/chat/completions
- [#59532](https://github.com/BerriAI/litellm/pull/59532) feat(proxy): serve Google-native POST /v1beta/decisions through the model list
- [#60966](https://github.com/BerriAI/litellm/pull/60966) fix(guardrails): stop scanning short tag values in Claude Code's billing header on /v1/messages (lts/1.108.x)
- [#60956](https://github.com/BerriAI/litellm/pull/60956) fix(router): return the guardrail block on a fallback retry and stop 500s on retry reroutes and stream replacements
- [#60954](https://github.com/BerriAI/litellm/pull/60954) fix(proxy): keep model info pages fast when a local model server is slow or down
- [#60949](https://github.com/BerriAI/litellm/pull/60949) fix(alerting): alert on stuck LLM requests during MCP bursts and on tool calls stalled before they run
- [#60947](https://github.com/BerriAI/litellm/pull/60947) fix(guardrails): keep a Claude Code billing header with a 7 or 8 digit counter out of the guardrail scan
- [#60946](https://github.com/BerriAI/litellm/pull/60946) fix(proxy): list keys with an empty owner last when /key/list sorts by user_id
- [#60944](https://github.com/BerriAI/litellm/pull/60944) fix(fal_ai): return images for Iris360 and other Fal models without their own config
- [#60942](https://github.com/BerriAI/litellm/pull/60942) fix(bedrock_mantle): drop or refuse a reasoning effort the Mantle catalog entry turns off
- [#60941](https://github.com/BerriAI/litellm/pull/60941) fix(keys): let a newly promoted proxy admin pick the Management key type without a reload
- [#60939](https://github.com/BerriAI/litellm/pull/60939) fix(guardrails): refuse a save from a version another save replaced in the same millisecond
- [#60936](https://github.com/BerriAI/litellm/pull/60936) fix(proxy): let the failure hook answer a guardrail block on a stream retry
- [#60931](https://github.com/BerriAI/litellm/pull/60931) fix(guardrails): keep Guardrails Monitor run counts after a huge run duration or before the latency migration
- [#60930](https://github.com/BerriAI/litellm/pull/60930) fix(mcp): let new legacy sessions get list-changed notices after dropped sessions hit the key limit
- [#60928](https://github.com/BerriAI/litellm/pull/60928) fix(proxy): serve a user_config deployment with a bad weight, rpm, or tpm when its peers cannot take the request
- [#60923](https://github.com/BerriAI/litellm/pull/60923) fix(argilla): deliver every logged call to Argilla when batching
- [#60914](https://github.com/BerriAI/litellm/pull/60914) fix(openai): count bridged chat messages with null content, empty image url or function role again
- [#60911](https://github.com/BerriAI/litellm/pull/60911) fix(responses): keep a max-budget key usable while a buffer-first Responses WebSocket is open
- [#60910](https://github.com/BerriAI/litellm/pull/60910) fix(cost): bill speech on a custom-named per-second-only deployment at the catalog price its id names
- [#60903](https://github.com/BerriAI/litellm/pull/60903) fix(cost): keep the first request's cost on cache hits of priced faked Azure Responses streams
- [#60902](https://github.com/BerriAI/litellm/pull/60902) fix(anthropic): a caller's own litellm_strict_forwarded_tool_names field gets Claude's 400 again, not a 500
- [#60899](https://github.com/BerriAI/litellm/pull/60899) fix(mcp): return 200 to a sign-in that lost the client save when the primary drops and the replica has the client
- [#60897](https://github.com/BerriAI/litellm/pull/60897) fix(proxy): sort transcription models on the Models page by the per-second price the Costs column shows
- [#60896](https://github.com/BerriAI/litellm/pull/60896) fix(dashboard): keep locked MCP sections readable, stable, and matched to what a role may save
- [#60891](https://github.com/BerriAI/litellm/pull/60891) fix(router): stop one deployment's traffic from rate limiting another when its id contains a colon
- [#60888](https://github.com/BerriAI/litellm/pull/60888) fix(github-copilot): send the default client header when a configured value cannot be used
- [#60887](https://github.com/BerriAI/litellm/pull/60887) fix(router): log the 404 for a Responses API id that names no deployment
- [#60886](https://github.com/BerriAI/litellm/pull/60886) fix(bedrock/claude_platform): return a 400 when extra_body carries a workspace, AWS, or override setting that would be ignored
- [#60885](https://github.com/BerriAI/litellm/pull/60885) fix(guardrails): keep /v1/messages working when a second guardrail blanks a Claude Code system prompt
- [#60882](https://github.com/BerriAI/litellm/pull/60882) fix(streaming): end a cut-off tool call stream as stop, not tool_calls
- [#60881](https://github.com/BerriAI/litellm/pull/60881) fix(fal_ai): render Mischief video requests and bill the clip Fal makes
- [#60876](https://github.com/BerriAI/litellm/pull/60876) fix(terraform): manage models whose stored access_groups is not a list
- [#60850](https://github.com/BerriAI/litellm/pull/60850) fix(router): bill a deployment's own cache prices at their batch rate beside its own input price
- [#60754](https://github.com/BerriAI/litellm/pull/60754) fix(guardrails): apply tool_permission rules on code execution sub-tool calls to the code_execution tool
- [#60078](https://github.com/BerriAI/litellm/pull/60078) feat(ui): show who wrote and decided an agent change
- [#59102](https://github.com/BerriAI/litellm/pull/59102) feat(proxy): add the admin API for cloud agent discovery
- [#59101](https://github.com/BerriAI/litellm/pull/59101) feat(proxy): run cloud agent checks and save the results
- [#59098](https://github.com/BerriAI/litellm/pull/59098) feat(proxy): page through discovered cloud agents
- [#58912](https://github.com/BerriAI/litellm/pull/58912) feat(proxy): match cloud agents to agents registered in LiteLLM
- [#58909](https://github.com/BerriAI/litellm/pull/58909) feat(proxy): create, edit, stop and sync cloud agent sources
- [#60932](https://github.com/BerriAI/litellm/pull/60932) fix(fal_ai): run Veo videos with a plain seconds value and record their cost
- [#60920](https://github.com/BerriAI/litellm/pull/60920) fix(dashscope): bill qwencloud and qwen_ai_platform image edits and mark them supported
- [#60919](https://github.com/BerriAI/litellm/pull/60919) fix(dashboard): say why alert Save is off when settings fail to load, with a retry
- [#60961](https://github.com/BerriAI/litellm/pull/60961) fix(proxy): refuse overlapping team updates that together exceed an organization's guaranteed throughput
- [#60957](https://github.com/BerriAI/litellm/pull/60957) fix(proxy): stop listing GovCloud Bedrock deployments with the commercial retirement date
- [#60955](https://github.com/BerriAI/litellm/pull/60955) feat(providers): add CoreWeave Serverless Inference
- [#60948](https://github.com/BerriAI/litellm/pull/60948) fix(proxy): memory saves keep their embedding when the proxy requires a user, customer header or trace id
- [#60945](https://github.com/BerriAI/litellm/pull/60945) fix(mcp): keep a key's parallel request cap when sampling outlives its tool call
- [#60934](https://github.com/BerriAI/litellm/pull/60934) fix(proxy-cli): have --test move past a listed model that answers streaming requests only
- [#60933](https://github.com/BerriAI/litellm/pull/60933) fix(anthropic): keep a system block that starts with the billing prefix when it is not first on Vertex AI and Bedrock Invoke
- [#60927](https://github.com/BerriAI/litellm/pull/60927) fix(mcp): log the id of the MCP server a tool call ran on or was refused for
- [#60926](https://github.com/BerriAI/litellm/pull/60926) fix(logging): record a context window overflow as HTTP 400 in logs, Usage errors, OTel, and Datadog
- [#60918](https://github.com/BerriAI/litellm/pull/60918) fix(decisions): bill an input image once when the request text holds its name
- [#60915](https://github.com/BerriAI/litellm/pull/60915) fix(auth): a refused fine-tuning job read by provider id no longer adds the caller to a team
- [#60913](https://github.com/BerriAI/litellm/pull/60913) fix(anthropic): run the advisor on the Anthropic model the caller wrote when an alias or wildcard route matches it
- [#60912](https://github.com/BerriAI/litellm/pull/60912) fix(proxy): tagged keys can use memory and search embeddings with tag filtering on
- [#60908](https://github.com/BerriAI/litellm/pull/60908) fix(anthropic): run a native advisor on the Anthropic model its routing group or shared name serves
- [#60905](https://github.com/BerriAI/litellm/pull/60905) fix(switchyard): compare savings only on turns that recorded a baseline
- [#60901](https://github.com/BerriAI/litellm/pull/60901) fix(proxy): stop a silent Lemonade or Ollama server from freezing the proxy
- [#60900](https://github.com/BerriAI/litellm/pull/60900) fix(proxy): keep valid keys working while audit log writes are stuck
- [#60898](https://github.com/BerriAI/litellm/pull/60898) fix(mcp): keep gateway initialize inside its 10 second limit when an upstream is slow or failing
- [#60879](https://github.com/BerriAI/litellm/pull/60879) fix(literal_ai): upload leftover and failed steps on the sync path
- [#60872](https://github.com/BerriAI/litellm/pull/60872) fix(responses): replay every thinking block on client tool call turns
- [#60963](https://github.com/BerriAI/litellm/pull/60963) fix(router): stop one provider 401 on a text stream with stream_ttft_timeout from causing 429s, and log early disconnects
- [#60938](https://github.com/BerriAI/litellm/pull/60938) fix(cost): bill batch cached tokens at a deployment's own cache price when it sets no input price
- [#60916](https://github.com/BerriAI/litellm/pull/60916) fix(cost): bill a /v1/responses request's own regional uplift when the provider reports no cost
- [#60980](https://github.com/BerriAI/litellm/pull/60980) fix(responses): patch guardrail rewrites in place when the tool call cache is warm
- [#60971](https://github.com/BerriAI/litellm/pull/60971) fix(proxy): serve users whose saved max_parallel_requests is 0 or below again
- [#60965](https://github.com/BerriAI/litellm/pull/60965) fix(cost): bill each deployment at its own background discount, not a sibling deployment's
- [#60962](https://github.com/BerriAI/litellm/pull/60962) fix(guardrails): stop scanning short tag values in Claude Code's billing header on /v1/messages
- [#60937](https://github.com/BerriAI/litellm/pull/60937) fix(responses): return 200 when a team uses its own created vector store in a file_search tool
- [#60929](https://github.com/BerriAI/litellm/pull/60929) fix(mcp): make REST tool calls work again under a signer policy on a bare tool name
- [#60924](https://github.com/BerriAI/litellm/pull/60924) fix(fireworks): accept tools on ultramarine-1-flash again
- [#60921](https://github.com/BerriAI/litellm/pull/60921) fix(mistral): bill the spaces in text-to-speech input
- [#60909](https://github.com/BerriAI/litellm/pull/60909) fix(skills): keep /v1/messages working when a guardrail turns the system prompt into content blocks
- [#60907](https://github.com/BerriAI/litellm/pull/60907) fix(router): try the next fallback after a thinking binding-mismatch 400 on a fallback hop
- [#60906](https://github.com/BerriAI/litellm/pull/60906) fix(friendliai): accept prompt_cache_key on chat completions again
- [#60904](https://github.com/BerriAI/litellm/pull/60904) fix(agents): show a URL port as written in agent change reviews
- [#60895](https://github.com/BerriAI/litellm/pull/60895) fix(perplexity): stop sending storage_routing to Perplexity Responses
- [#60894](https://github.com/BerriAI/litellm/pull/60894) fix(caching): give each storage_routing key its own Responses cache entry
- [#60893](https://github.com/BerriAI/litellm/pull/60893) fix(agents): report a duplicate agent name as taken when the name reads like a lock error
- [#60892](https://github.com/BerriAI/litellm/pull/60892) fix(scim): send no content type on an empty 204 SCIM reply
- [#60889](https://github.com/BerriAI/litellm/pull/60889) fix(cli): start the lite autoroute proxy with relative config, log, and PYTHONPATH paths
- [#60880](https://github.com/BerriAI/litellm/pull/60880) fix(anthropic): answer a Claude Code request whose system prompt is only the billing header and blank lines on Bedrock
- [#60812](https://github.com/BerriAI/litellm/pull/60812) fix(router): report a cost map row with a non-string mode like one with no mode
- [#60090](https://github.com/BerriAI/litellm/pull/60090) refactor(proxy): let a route behind a switch be listed
- [#60080](https://github.com/BerriAI/litellm/pull/60080) feat(agents): send the change request alerts
- [#60038](https://github.com/BerriAI/litellm/pull/60038) fix(teams): stop concurrent team creation deadlocking on a user row it has to create
- [#58910](https://github.com/BerriAI/litellm/pull/58910) feat(proxy): run one cloud agent check at a time across replicas
- [#61194](https://github.com/BerriAI/litellm/pull/61194) feat(cli): list the proxy's models in Copilot CLI's /model picker with lite copilot
- [#58918](https://github.com/BerriAI/litellm/pull/58918) feat(guardrails): add plugins_removed to hide-secrets detect_secrets_config
- [#59975](https://github.com/BerriAI/litellm/pull/59975) fix(roles): keep testing custom guardrail code to proxy admins
- [#61119](https://github.com/BerriAI/litellm/pull/61119) feat(ui): add pause, resume and stop buttons to the discovered agents view
- [#60779](https://github.com/BerriAI/litellm/pull/60779) fix(router): scope a router alias's access groups to the caller's team
- [#61197](https://github.com/BerriAI/litellm/pull/61197) fix(proxy): list a No Default Models team's aliases for models its key holds
- [#61179](https://github.com/BerriAI/litellm/pull/61179) feat(credentials): link a personal Claude Code subscription to a LiteLLM user
- [#61190](https://github.com/BerriAI/litellm/pull/61190) fix(docker): bump PgBouncer to 1.26.2 and refresh the Wolfi base on stable/1.115.x (backport #60782, #51470, and #61154)
- [#61063](https://github.com/BerriAI/litellm/pull/61063) perf(proxy): skip the per-chunk stream hook when no callback implements it
- [#59142](https://github.com/BerriAI/litellm/pull/59142) fix(proxy): intersect key and team models in /v1/models and include unified access groups in /v2/model/info
- [#61186](https://github.com/BerriAI/litellm/pull/61186) test(integration): time the Prometheus decode-time test from the client's first chunk
- [#61189](https://github.com/BerriAI/litellm/pull/61189) fix(cost-map): add the Flex, priority, and 12 hour cache write prices Azure meters bill on 34 gpt-5.4 to gpt-6.3 rows
- [#61187](https://github.com/BerriAI/litellm/pull/61187) fix(cli): make lite opencode work in Orca chats by keeping LiteLLM models alongside Orca's config
- [#61164](https://github.com/BerriAI/litellm/pull/61164) fix(proxy): log a missing enterprise package at debug when setting up key expiry alerts
- [#61182](https://github.com/BerriAI/litellm/pull/61182) test(guardrails): expect earlier Responses tool calls in the PANW latest-only scans
- [#59988](https://github.com/BerriAI/litellm/pull/59988) feat(ui): show recent MCP tool calls
- [#61111](https://github.com/BerriAI/litellm/pull/61111) fix(responses): settle a WebSocket turn's quota only on that turn's own result
- [#61180](https://github.com/BerriAI/litellm/pull/61180) fix(responses): keep the cancel watcher's reads from opening the Redis breaker
- [#61173](https://github.com/BerriAI/litellm/pull/61173) feat(model-catalog): read the bedrock_supports_converse_ultrafast_service_tier cost map field
- [#61160](https://github.com/BerriAI/litellm/pull/61160) chore(release): backport #59339, #59721, #59819, #60755, and #59884 to stable/1.115.x and cut 1.115.1
- [#61048](https://github.com/BerriAI/litellm/pull/61048) perf(proxy): speed up model info and team daily activity at 10k models and teams
- [#61121](https://github.com/BerriAI/litellm/pull/61121) feat(cost-map): add vertex_ai/gemini-helium-cyber-permissive at the Gemini Helium rate
- [#61177](https://github.com/BerriAI/litellm/pull/61177) fix(ui): move the UI image to nginx 1.31.11 and busybox 1.37.0-r35 [lts/1.108.x]
- [#61171](https://github.com/BerriAI/litellm/pull/61171) chore: bump versions and lock dependency fixes on lts/1.108.x
- [#61126](https://github.com/BerriAI/litellm/pull/61126) fix(guardrails): scan every transcript copy a guardrail returned nothing for
- [#61101](https://github.com/BerriAI/litellm/pull/61101) fix(router): keep the provider error when the next order tier has no usable deployment
- [#61168](https://github.com/BerriAI/litellm/pull/61168) test(mcp): expect the tools route to return 404 while roles are off
- [#61143](https://github.com/BerriAI/litellm/pull/61143) fix(cost-map): rolling model metadata audit (2026-12-23)
- [#54664](https://github.com/BerriAI/litellm/pull/54664) fix(anthropic): keep earlier turns' reasoning for non-Anthropic hosts on chat completions
- [#61137](https://github.com/BerriAI/litellm/pull/61137) fix(docker): bump PgBouncer to 1.26.2 on lts/1.108.x (backport #61154)
- [#61154](https://github.com/BerriAI/litellm/pull/61154) fix(docker): bump PgBouncer to 1.26.2
- [#57988](https://github.com/BerriAI/litellm/pull/57988) feat(spend): log requests without a virtual key under a per-user session key
- [#61161](https://github.com/BerriAI/litellm/pull/61161) test(sagemaker): hold the credential refresh until the event loop runs instead of timing a stall

#### 🐛 New Issues
- [#60970](https://github.com/BerriAI/litellm/issues/60970) [Bug]: artifacts_enabled: false still lists the built-in artifacts MCP tools `bug` `priority:p2` `lift:small` `domain:mcp-gateway` 💬4
- [#60871](https://github.com/BerriAI/litellm/issues/60871) [Bug]: disabled_non_admin_personal_key_creation is role-blind: setting personal_key_generation.allowed_user_roles: ["proxy_admin"] (the documented example) also locks proxy_admin out of the Playground "Current UI Session" key source and breaks the model dropdown `priority:p2` `lift:small` `domain:auth` 💬3
- [#61012](https://github.com/BerriAI/litellm/issues/61012) With allow_requests_on_db_unavailable, the proxy drops spend logs silently and readiness alternates between connected and disconnected `priority:p1` `lift:medium` `domain:platform` 💬3
- [#61223](https://github.com/BerriAI/litellm/issues/61223) [Bug]: websearch_interception takes over a client-defined web_search tool on /v1/messages `llm translation` 💬2
- [#61135](https://github.com/BerriAI/litellm/issues/61135) [Bug]: GET /model/info with an admin key blocks the event loop for seconds with thousands of teams (health checks fail) `llm translation` `priority:p1` `lift:medium` `domain:platform` 💬2
- [#60840](https://github.com/BerriAI/litellm/issues/60840) [Bug]: Bedrock Claude is billed a web search fee when web_search_requests is 0 (tool search only) `bug` `llm translation` `provider:bedrock` `priority:p2` 💬2
- [#60858](https://github.com/BerriAI/litellm/issues/60858) [Bug]: Key editor can save a BYOK MCP server with an empty tool list, which is enforced as deny-all but displayed as unrestricted `bug` `domain:ui` `priority:p2` `lift:small` 💬2
- [#60811](https://github.com/BerriAI/litellm/issues/60811) [Bug]: /v1/messages stream that ends on an error event is logged as success `llm translation` `domain:llm-translation` `provider:anthropic` `priority:p2` 💬2
- [#60991](https://github.com/BerriAI/litellm/issues/60991) [Bug]: MCP tools from an OpenAPI spec drop false and 0 arguments `priority:p2` `lift:small` `domain:mcp-gateway` 💬2
- [#60985](https://github.com/BerriAI/litellm/issues/60985) [Bug]: Hugging Face hf-inference chat requests go to a URL with the provider name twice `domain:llm-translation` `priority:p2` `lift:small` 💬2
- [#60826](https://github.com/BerriAI/litellm/issues/60826) [Bug]: usage-based-routing-v2 lets concurrent requests exceed a deployment's tpm (TPM is counted only at completion) `llm translation` `domain:routing` `priority:p2` `lift:medium` 💬2
- [#60844](https://github.com/BerriAI/litellm/issues/60844) [Feature]: how to calculate the fee and request/respon for images/ganeration models. `enhancement` `priority:p3` `domain:spend-budgets` 💬2
- [#60890](https://github.com/BerriAI/litellm/issues/60890) [Feature]: RateLimitError `enhancement` `llm translation` `domain:unknown` `priority:p3` 💬1
- [#60853](https://github.com/BerriAI/litellm/issues/60853) [Hardening]: Hide the nginx version in componentized UI responses `priority:p3` `lift:small` `domain:platform` 💬1
- [#60990](https://github.com/BerriAI/litellm/issues/60990) [Bug]: request body params the proxy rejects (e.g. pricing_currency) return 401 auth_error instead of 400 `llm translation` `priority:p2` `lift:small` `domain:auth` 💬1
- [#61227](https://github.com/BerriAI/litellm/issues/61227) [Bug]: Vertex batch retrieval is blocked when the Google endpoint resolves to a private address `llm translation`
- [#61229](https://github.com/BerriAI/litellm/issues/61229) [Feature]: Gemini Live on /v1/realtime: support context window compression and forward goAway and toolCallCancellation `llm translation`
- [#61224](https://github.com/BerriAI/litellm/issues/61224) [Bug]: latency-based-routing records response-cache hits as near-zero latency samples `llm translation`
- [#61226](https://github.com/BerriAI/litellm/issues/61226) [Bug]: Deployment affinity stops working for a caller when the pinned deployment is recreated under a new id `llm translation`
- [#61225](https://github.com/BerriAI/litellm/issues/61225) [Bug]: websearch_interception on Bedrock chat completions does not handle web_search_options or a hosted web_search tool_choice `llm translation`
- [#61222](https://github.com/BerriAI/litellm/issues/61222) [Bug]: Gemini Live drops response.done when turnComplete arrives with audio, and loses usage sent on an audio frame `llm translation`
- [#61228](https://github.com/BerriAI/litellm/issues/61228) [Bug]: Getting, deleting or cancelling an interaction returns 500 when a guardrail converts the call type to CallTypes
- [#61208](https://github.com/BerriAI/litellm/issues/61208) [Bug]: Budget reservation for `/v1/systemone` and `/v1/decisions` is far above the real cost, so small key budgets get false `budget_exceeded` `llm translation`
- [#61183](https://github.com/BerriAI/litellm/issues/61183) [Bug]: lite opencode loads no LiteLLM models when OPENCODE_CONFIG_CONTENT is already set `bug` `llm translation` `priority:p2` `lift:small`
- [#61122](https://github.com/BerriAI/litellm/issues/61122) A2A streams that end in `failed` are logged as success `priority:p2` `lift:small` `domain:agent-gateway`
- [#61184](https://github.com/BerriAI/litellm/issues/61184) [Bug]: Weighted failover calls the primary again after both ordered deployments fail with zero retries `llm translation` `domain:routing` `priority:p2` `lift:small`
- [#61185](https://github.com/BerriAI/litellm/issues/61185) [Bug]: Ordered fallback sends the same request twice to the secondary when the primary is cooling down `llm translation` `domain:routing` `priority:p2` `lift:small`
- [#60922](https://github.com/BerriAI/litellm/issues/60922) [Feature]: Support streaming chat completions in dynamic_queue `enhancement` `llm translation` `domain:routing` `priority:p3`
- [#60981](https://github.com/BerriAI/litellm/issues/60981) [Bug]: a deployment is fully readmitted when its cooldown expires, so a still-failing deployment takes a burst of requests every cycle `llm translation` `domain:routing` `priority:p2` `lift:medium`
- [#60995](https://github.com/BerriAI/litellm/issues/60995) [Feature]: OCSF security events from the proxy request path (auth failures, guardrail blocks, budget and rate limit denials) `llm translation` `priority:p3` `lift:large` `domain:observability`
- [#60997](https://github.com/BerriAI/litellm/issues/60997) [Feature]: /v1/responses: honor model_info.force_store_false in OpenAIResponsesAPIConfig `enhancement` `llm translation` `domain:llm-translation` `priority:p3`

#### 🔒 Closed Issues
- [#50065](https://github.com/BerriAI/litellm/issues/50065) [Bug]: v1.108.0 MCP tools/list blocks 18-50 s on legacy subscription listener after notifications/initialized
- [#30081](https://github.com/BerriAI/litellm/issues/30081) [Bug]: Deployment custom pricing (`input_cost_per_token: 0`) silently ignored after model-cost-map reload; per-request pricing overwrites canonical model_cost entries
- [#60296](https://github.com/BerriAI/litellm/issues/60296) [Bug]: count_tokens 404s for Bedrock Claude Fable 5.1/5.2, Opus 5.6 and Sonnet 5.6 (no token_count_model in cost map)
- [#38823](https://github.com/BerriAI/litellm/issues/38823) [Feature]: vertex_ai Gemini embeddings silently fuse list inputs into one vector — add per-input fan-out option or warning
- [#23743](https://github.com/BerriAI/litellm/issues/23743) [Feature]: Add Cache Hit column to Request Logs UI
- [#60742](https://github.com/BerriAI/litellm/issues/60742) [Bug]: Azure Flex uses Standard rates for GPT-6 Astra Responses and GPT-6.2 Astra/Sol
- [#60746](https://github.com/BerriAI/litellm/issues/60746) [Bug]: Bedrock Runtime Chat Completions drops or rejects service_tier="ultrafast" on supported OpenAI models
- [#39722](https://github.com/BerriAI/litellm/issues/39722) [Docs]: LITELLM_JOB_ROLE is documented but not present in the current codebase
- [#40247](https://github.com/BerriAI/litellm/issues/40247) [Bug]: JSON logging repeatedly scans unchanged strings for secrets
- [#53728](https://github.com/BerriAI/litellm/issues/53728) [Bug]: With two Headroom guardrails, headroom_retrieve is claimed by the first and rejected
- [#60871](https://github.com/BerriAI/litellm/issues/60871) [Bug]: disabled_non_admin_personal_key_creation is role-blind: setting personal_key_generation.allowed_user_roles: ["proxy_admin"] (the documented example) also locks proxy_admin out of the Playground "Current UI Session" key source and breaks the model dropdown
- [#60641](https://github.com/BerriAI/litellm/issues/60641) [Bug]: Empty ordered fallback masks a provider 401 with a retryable 429
- [#53105](https://github.com/BerriAI/litellm/issues/53105) Langfuse tries to export every span batch with incomplete credentials
- [#53080](https://github.com/BerriAI/litellm/issues/53080) [Bug]: GET /auto_router/session returns 500 for callers without an api_key (lite login session)
- [#49040](https://github.com/BerriAI/litellm/issues/49040) [Bug]: A user's max_parallel_requests is stored but never enforced
- [#40044](https://github.com/BerriAI/litellm/issues/40044) /health rewrites the deployment model string, so health-check spend logs price at $0 for sub-routed bedrock models
- [#55067](https://github.com/BerriAI/litellm/issues/55067) [Bug]: 1.108 LTS still injects "[System: Empty message content sanitised to satisfy protocol]" into tool-call-only turns (backport of #34822)
- [#46564](https://github.com/BerriAI/litellm/issues/46564) [Bug]: OCR fallback resolution ignores model capability — retries waste time on non-OCR fallback models
- [#60840](https://github.com/BerriAI/litellm/issues/60840) [Bug]: Bedrock Claude is billed a web search fee when web_search_requests is 0 (tool search only)
- [#60858](https://github.com/BerriAI/litellm/issues/60858) [Bug]: Key editor can save a BYOK MCP server with an empty tool list, which is enforced as deny-all but displayed as unrestricted
- [#53152](https://github.com/BerriAI/litellm/issues/53152) Proxy callback settings convert JSON null to the literal string None
- [#60991](https://github.com/BerriAI/litellm/issues/60991) [Bug]: MCP tools from an OpenAPI spec drop false and 0 arguments
- [#41352](https://github.com/BerriAI/litellm/issues/41352) [Feature]: Small-team managed configuration — local proxy instances with a shared config authority
- [#41365](https://github.com/BerriAI/litellm/issues/41365) [Feature]: Routing Strategy I need an tokens/s(avg users)
- [#41422](https://github.com/BerriAI/litellm/issues/41422) [Feature]: Opt-in root-span I/O propagation for generic OpenTelemetry export
- [#59427](https://github.com/BerriAI/litellm/issues/59427) [Bug]: SCIM GET /Users/{id} returns a different userName than the filtered lookup, so Entra reports DuplicateTargetEntries
- [#47010](https://github.com/BerriAI/litellm/issues/47010) [Bug]: provider - litellm_tag Read never reads `model_max_budget` back, so per-model budget changes made outside Terraform go unnoticed
- [#47003](https://github.com/BerriAI/litellm/issues/47003) [Bug]: litellm_team_member / litellm_team_member_add never read the proxy: removed members stay in state, and destroying one fails with 400 "User not found in team"
- [#60853](https://github.com/BerriAI/litellm/issues/60853) [Hardening]: Hide the nginx version in componentized UI responses
- [#47007](https://github.com/BerriAI/litellm/issues/47007) [Bug]: provider: litellm_unified_access_group can't clear `description`, and destroying an already-deleted group fails on 404
- [#60108](https://github.com/BerriAI/litellm/issues/60108) [Bug]: /v1/messages: one rejected thinking block silently wipes ALL prior thinking and disables `thinking` (also on invalid signatures; no way to turn it off)
- [#60732](https://github.com/BerriAI/litellm/issues/60732) [Feature]: Backport Azure gpt-live sessions on /v1/live/sessions (#53238) to the 1.108 LTS line
- [#59463](https://github.com/BerriAI/litellm/issues/59463) [Bug]: removed model parameters return after refresh on 1.108 LTS, backport request for #48456
- [#54494](https://github.com/BerriAI/litellm/issues/54494) [Bug]: 1.108 LTS: refused deployment pick is counted against the next fallback deployment and cools it down (please backport #46183)
- [#49095](https://github.com/BerriAI/litellm/issues/49095) [Bug]: Vertex AI Gemini streams that stall before the first chunk hang until `request_timeout` on stable releases
- [#50627](https://github.com/BerriAI/litellm/issues/50627) ID-JAG assertion with an empty scope claim mints a full proxy credential
- [#59220](https://github.com/BerriAI/litellm/issues/59220) [Feature]: Routed Google-native /v1beta/decisions endpoint (google-genai client.decisions.create)
- [#61183](https://github.com/BerriAI/litellm/issues/61183) [Bug]: lite opencode loads no LiteLLM models when OPENCODE_CONFIG_CONTENT is already set

### Unsloth (`unslothai/unsloth`)

**Stars:** 85,063 · **Open issues:** 1,141 · **Last push:** <1h ago

On December 24, 2026, Unsloth released version 0.1.941-beta, introducing significant enhancements such as the ability to use Git directly within chat, a new side panel for file management, and an organized Activity view that consolidates chat information. Among the notable merged pull requests, updates improved performance in rendering with the MiniMax-H3 GGUF model on various GPUs and addressed connection stability in studio tests. Additionally, issues regarding thread leaks and model loading strategies on Windows were highlighted. A particularly contentious new issue emerged about Windows Defender flagging the 0.1.941 installers as a trojan, which has raised concerns among users.

#### 🚀 New Releases
- [v0.1.941-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.941-beta) Git in Chat + New Side Panel + Folders

#### ✅ Merged PRs
- [#25564](https://github.com/unslothai/unsloth/pull/25564) Studio: move the sd.cpp pin to the December 23 build (faster CPU and Mac renders, FLUX.3 edits reuse the reference, fixes for FLUX.3 under a VRAM cap)
- [#25685](https://github.com/unslothai/unsloth/pull/25685) Studio tests: stop the parallel download test racing a healthy chunk
- [#25673](https://github.com/unslothai/unsloth/pull/25673) studiobench: a slot opened too late to stop a reply counts as missed
- [#25613](https://github.com/unslothai/unsloth/pull/25613) Studio: MiniMax-H3 GGUF with Speed Max renders on AMD, Mac and older NVIDIA cards
- [#25672](https://github.com/unslothai/unsloth/pull/25672) Studio tests: a connection left open by one test no longer fails the next one
- [#25607](https://github.com/unslothai/unsloth/pull/25607) Studio: a GGUF image or video model that does not fit free RAM is read from disk instead of refused or killed
- [#25671](https://github.com/unslothai/unsloth/pull/25671) Pipeline parallel: finetune MoE models over two GPUs with the default settings
- [#25603](https://github.com/unslothai/unsloth/pull/25603) Studio: Krea-2-Turbo INT8 pictures are closer to 16-bit and twice as fast on the RTX Spark
- [#25604](https://github.com/unslothai/unsloth/pull/25604) Studio: a LoRA on MiniMax-H3-Image uses the int8 file you already have instead of downloading 66 GB
- [#25652](https://github.com/unslothai/unsloth/pull/25652) Studio: one request reading only the cache no longer takes a model load offline
- [#25602](https://github.com/unslothai/unsloth/pull/25602) Studio: LTX-2.5 loads on Macs with 48 GB, and needs about 11 GB less when memory is tight
- [#25655](https://github.com/unslothai/unsloth/pull/25655) ROCm: a Radeon RX 9060 XT reads Qwen4 prompts 12 to 15% faster
- [#25653](https://github.com/unslothai/unsloth/pull/25653) Studio: GGUF files from a current llama.cpp get the right memory estimate, model type and conversions
- [#25646](https://github.com/unslothai/unsloth/pull/25646) Studio tests: MiniMax-H3 tests no longer fail depending on which test file ran before them
- [#25634](https://github.com/unslothai/unsloth/pull/25634) Tests: the AppImage download test's fake backend answers lists where the real one does
- [#25539](https://github.com/unslothai/unsloth/pull/25539) Frontend CI: the model picker render check waits for the picker before answering quant reads
- [#25649](https://github.com/unslothai/unsloth/pull/25649) GRPO without vLLM no longer collapses: answers are drawn with your sampling settings, not the model's
- [#25578](https://github.com/unslothai/unsloth/pull/25578) Studio: LTX videos decode 4 to 5 times faster on T4 and RTX 20 cards
- [#25644](https://github.com/unslothai/unsloth/pull/25644) Load GGUF files quantized by a current llama.cpp
- [#25590](https://github.com/unslothai/unsloth/pull/25590) Studio: MiniMax-H3-Image reads the prompts of all waiting requests in one pass over its text encoder
- [#25643](https://github.com/unslothai/unsloth/pull/25643) Studio tests: the fake nvidia-smi runs on Windows
- [#25576](https://github.com/unslothai/unsloth/pull/25576) Studio: faster first picture after an install on AMD Strix Halo PCs
- [#25628](https://github.com/unslothai/unsloth/pull/25628) Studio: updating llama.cpp also installs whisper.cpp for dictation when it is missing
- [#25630](https://github.com/unslothai/unsloth/pull/25630) Studio tests: the media import order check follows the code instead of counting characters
- [#25629](https://github.com/unslothai/unsloth/pull/25629) Studio tests: fake model files take no disk space on Windows
- [#25631](https://github.com/unslothai/unsloth/pull/25631) Studio GRPO: questions about a text keep the text (RACE, BoolQ)
- [#25519](https://github.com/unslothai/unsloth/pull/25519) Studio: time stored kernel races at working clocks and keep only settled results
- [#25233](https://github.com/unslothai/unsloth/pull/25233) Studio: large emails in linked folders are no longer skipped, and attachment tests pass again
- [#25626](https://github.com/unslothai/unsloth/pull/25626) Resume a T4 training run on an L4, A100 or RTX card
- [#25623](https://github.com/unslothai/unsloth/pull/25623) Studio: Gemma 3 no longer brings up today's date when nobody asked
- [#25619](https://github.com/unslothai/unsloth/pull/25619) Tests: a fake unsloth left by one test file no longer breaks the offline model tests
- [#25369](https://github.com/unslothai/unsloth/pull/25369) CI: start the Studio test jobs only when a file they read changes
- [#25589](https://github.com/unslothai/unsloth/pull/25589) Studio tests: three tests no longer depend on the machine's free RAM
- [#25490](https://github.com/unslothai/unsloth/pull/25490) CPU: no random low accuracy in the first tanh, exp, log or sqrt of a process
- [#25393](https://github.com/unslothai/unsloth/pull/25393) Studio: opening Files in the chat side panel no longer costs more in a longer chat
- [#25611](https://github.com/unslothai/unsloth/pull/25611) Merged and GGUF exports find the 16-bit original of 60 more Unsloth 4-bit models
- [#25559](https://github.com/unslothai/unsloth/pull/25559) Studio: Wan 2.2 5B decodes its video 1.6x faster on 16 GB RTX cards on Windows too
- [#25601](https://github.com/unslothai/unsloth/pull/25601) Tests: the sd.cpp CPU restart tests no longer depend on which Mac runs them
- [#25569](https://github.com/unslothai/unsloth/pull/25569) Studio tests: preference runs keep the offload setting
- [#25382](https://github.com/unslothai/unsloth/pull/25382) Tests: no WSL2 pin state left by a video load, and cover files sent to characters with their own model
- [#25560](https://github.com/unslothai/unsloth/pull/25560) Studio: Ideogram 4 from the nf4-diffusers version blocks fewer harmless prompts
- [#25614](https://github.com/unslothai/unsloth/pull/25614) Studio tests: no 3 GB files in the projector check
- [#25612](https://github.com/unslothai/unsloth/pull/25612) Studio desktop: say when the antivirus blocked the update file
- [#25432](https://github.com/unslothai/unsloth/pull/25432) Studio: NemoChonk writes 1.8 to 2.3 times faster on Windows PCs with a 32 GB NVIDIA card and 64 GB of RAM
- [#25549](https://github.com/unslothai/unsloth/pull/25549) Studio: MiniMax-H3 video on a 32 GB PC is no longer refused while a chat model is still loaded
- [#25551](https://github.com/unslothai/unsloth/pull/25551) Studio: a 4-bit GGUF image model runs on the INT8 kernels on NVIDIA cards
- [#25600](https://github.com/unslothai/unsloth/pull/25600) Tests: the gpt-oss eval loss test under context parallelism passes on Transformers 4.57 too
- [#25474](https://github.com/unslothai/unsloth/pull/25474) Studio: read Qwen4 prompts faster when the model fits on one NVIDIA card
- [#25544](https://github.com/unslothai/unsloth/pull/25544) Studio: several pictures per request need 5 to 14 GB less memory on AMD Strix Halo PCs
- [#25608](https://github.com/unslothai/unsloth/pull/25608) Studio tests: two unified memory files no longer depend on a memory limit on the test run
- [#25595](https://github.com/unslothai/unsloth/pull/25595) Studio tests: free RAM falls when a server starts, and a fixture read names its encoding
- [#25540](https://github.com/unslothai/unsloth/pull/25540) Studio: MiniMax-H3 video builds its INT8 decoder on the card when the decoder is kept in RAM
- [#25567](https://github.com/unslothai/unsloth/pull/25567) Studio: LTX-2.5 no longer waits for ever on the first prompt when the temporary folder has a long path (Linux)
- [#25529](https://github.com/unslothai/unsloth/pull/25529) Studio: the first image load after a PC start is 2 to 6 s faster when its page was open before
- [#25504](https://github.com/unslothai/unsloth/pull/25504) Studio: FP8 image models are about 20% faster on RTX 50 cards under Windows
- [#25509](https://github.com/unslothai/unsloth/pull/25509) Studio: each picture of a batch appears as soon as it is finished
- [#25447](https://github.com/unslothai/unsloth/pull/25447) Tests: a leftover bitsandbytes override no longer fails the fused 8-bit AdamW tests
- [#25542](https://github.com/unslothai/unsloth/pull/25542) Studio: the model list offers MiniMax-H3 video on 12 GB NVIDIA cards
- [#25574](https://github.com/unslothai/unsloth/pull/25574) Tokenizers read from a GGUF file cut text like the original model
- [#25584](https://github.com/unslothai/unsloth/pull/25584) Studio: a model you already downloaded starts training without internet when picked by its normal name
- [#25526](https://github.com/unslothai/unsloth/pull/25526) Studio: LoRAs on MiniMax-H3-Image and on video models work at full strength
- [#25580](https://github.com/unslothai/unsloth/pull/25580) AMD: Gemma 3 fine-tuning on longer rows starts up to 3 times faster
- [#25563](https://github.com/unslothai/unsloth/pull/25563) Studio: LTX-2.5 GGUF videos multiply in INT8 on RTX 50 cards too
- [#25531](https://github.com/unslothai/unsloth/pull/25531) GRPO without vLLM on 8 GB cards: a Qwen3 8B step takes 31 s instead of 106 s
- [#25439](https://github.com/unslothai/unsloth/pull/25439) Tests: the MLX stand-in knows zoo's new attention tree and Fast Verify helpers
- [#25557](https://github.com/unslothai/unsloth/pull/25557) Tests: the ORPO and CPO chunked log-prob test uses TRL's own trainer class
- [#25558](https://github.com/unslothai/unsloth/pull/25558) LFM2: Packing and padding-free batches on Transformers 5.15 and newer
- [#25520](https://github.com/unslothai/unsloth/pull/25520) Studio: video weights load 3 times faster from a slow disk on Linux
- [#25499](https://github.com/unslothai/unsloth/pull/25499) Studio: Z-Image follows your prompt more exactly
- [#25523](https://github.com/unslothai/unsloth/pull/25523) Studio: on Windows an image model with its text encoder on the card is ready about 0.8 s sooner and needs 9 GB less RAM to load
- [#25541](https://github.com/unslothai/unsloth/pull/25541) A model finetuned from a GGUF file keeps its tokenizer when it is exported to GGUF again
- [#25565](https://github.com/unslothai/unsloth/pull/25565) Studio: say when Windows ran out of virtual memory while loading a model
- [#25554](https://github.com/unslothai/unsloth/pull/25554) Studio: Gemma 4 writes and reads faster on 8 GB NVIDIA cards
- [#25548](https://github.com/unslothai/unsloth/pull/25548) Studio: turning thinking off stops Inkling 2 Mini from thinking
- [#25392](https://github.com/unslothai/unsloth/pull/25392) Studio: Muse Glimmer writes new text up to 1.9x faster on 12 GB NVIDIA cards
- [#25525](https://github.com/unslothai/unsloth/pull/25525) Studio: read new Qwen4 prompts faster when the lookup table stays on disk
- [#25562](https://github.com/unslothai/unsloth/pull/25562) Train Qwen4 and other sparse attention models on two or more GPUs without stopping on step 2
- [#25276](https://github.com/unslothai/unsloth/pull/25276) CI: run each Studio browser check once per OS and use fewer jobs
- [#25403](https://github.com/unslothai/unsloth/pull/25403) LoRA folders of embedding models load, train on and merge again
- [#25552](https://github.com/unslothai/unsloth/pull/25552) FP8 and NVFP4 MoE models: exports without an adapter write a normal 16-bit model
- [#25555](https://github.com/unslothai/unsloth/pull/25555) Gemma 3 and Gemma 4 vision SFT: image batches without the processor's image marks train on the right attention mask
- [#25553](https://github.com/unslothai/unsloth/pull/25553) eval_loss is the mean over the trained tokens, also for padded batches
- [#25493](https://github.com/unslothai/unsloth/pull/25493) Studio: MiniMax-H3 video loads about 3 s faster on a Radeon AI PRO R9700 after the first start
- [#25545](https://github.com/unslothai/unsloth/pull/25545) RL rollouts: generate() with a dict output no longer stops on Transformers 5.26 and newer
- [#25424](https://github.com/unslothai/unsloth/pull/25424) Studio: LTX-2.5 clips are about 16% faster on a Linux PC with Ryzen AI Max
- [#25497](https://github.com/unslothai/unsloth/pull/25497) Studio: Ideogram 4 draws the right image on a T4 instead of "Image blocked by safety filter"
- [#25538](https://github.com/unslothai/unsloth/pull/25538) Tests: the CPU NF4 skip-module check works on CPUs without native bfloat16
- [#25550](https://github.com/unslothai/unsloth/pull/25550) Studio: PyTorch 2.16 on Windows gets our prebuilt flash-attn, causal-conv1d and mamba-ssm wheels
- [#25546](https://github.com/unslothai/unsloth/pull/25546) Studio: on Windows with an NVIDIA card, going back to an older chat no longer reads it again
- [#25543](https://github.com/unslothai/unsloth/pull/25543) ROCm: a Radeon AI PRO R9700 reads Qwen4 prompts almost twice as fast
- [#25488](https://github.com/unslothai/unsloth/pull/25488) Studio: MoE models that just fit the card keep their context
- [#25547](https://github.com/unslothai/unsloth/pull/25547) Studio DPO, ORPO and KTO: train models that do not fit your GPU by keeping layers in system RAM
- [#25480](https://github.com/unslothai/unsloth/pull/25480) Studio: FLUX.3 klein is about 28% faster on the RX 9070 and 9070 XT
- [#25438](https://github.com/unslothai/unsloth/pull/25438) Studio: Wan 2.2 5B decodes its video 1.6x faster on 16 GB RTX cards (Linux)
- [#25530](https://github.com/unslothai/unsloth/pull/25530) Studio: smaller Inkling 2 files keep their expert cache on 6 and 8 GB NVIDIA cards
- [#25478](https://github.com/unslothai/unsloth/pull/25478) Studio: Krea 2 Turbo is 8 to 10% faster on AMD Ryzen AI Max (Strix Halo) with Linux
- [#25534](https://github.com/unslothai/unsloth/pull/25534) ROCm: a Radeon keeps the expert cache wherever RAM holds the experts
- [#25537](https://github.com/unslothai/unsloth/pull/25537) Studio GRPO: train vision models such as Qwen3.5, Qwen3-VL, Gemma 4, Ministral 3, Mistral Small and Llama 4
- [#25437](https://github.com/unslothai/unsloth/pull/25437) Studio: LTX-2.5 and Wan 2.2 no longer download the full-size model next to the INT8 one
- [#25535](https://github.com/unslothai/unsloth/pull/25535) GRPO on RTX 30 cards: writing up to 4 answers at once takes a third less time per token
- [#25365](https://github.com/unslothai/unsloth/pull/25365) Tests: check account isolation on the project Git, app data and skill file routes
- [#25527](https://github.com/unslothai/unsloth/pull/25527) DPO and KTO on 8 GB cards: a training step no longer holds 1 to 3 GB of memory it never uses
- [#25460](https://github.com/unslothai/unsloth/pull/25460) Studio: the model list offers MiniMax-H3-Image, LTX-2.5 and Qwen-Image-2.1-Turbo on the cards they run on
- [#25514](https://github.com/unslothai/unsloth/pull/25514) Studio: ROCm servers write faster in containers with a small CPU limit
- [#25441](https://github.com/unslothai/unsloth/pull/25441) Studio: a model that fills the graphics card while loading is offloaded instead of downloaded at full size
- [#25487](https://github.com/unslothai/unsloth/pull/25487) Linux ROCm: a smaller prompt cache where RAM is short, so the GPU no longer stops
- [#25446](https://github.com/unslothai/unsloth/pull/25446) Studio: MiniMax-H3 video downloads a 5.2 GB VAE instead of 10.4 GB
- [#25464](https://github.com/unslothai/unsloth/pull/25464) Studio: 128K context for Qwen4 UD-IQ3_XXS on 12 GB NVIDIA cards
- [#25524](https://github.com/unslothai/unsloth/pull/25524) Studio: a tokenized dataset saved with the torch format trains
- [#25517](https://github.com/unslothai/unsloth/pull/25517) DPO without padding: the reference pass no longer waits for the policy pass
- [#25415](https://github.com/unslothai/unsloth/pull/25415) Studio: Krea-2 pictures take 43 s instead of 56 s on two Tesla T4 cards
- [#25349](https://github.com/unslothai/unsloth/pull/25349) Studio: the first LTX-2.5 clip after a load comes about 4.5 s sooner on cards that stream the model
- [#25341](https://github.com/unslothai/unsloth/pull/25341) CLI: recover installs that an older unsloth studio update --local left broken
- [#25479](https://github.com/unslothai/unsloth/pull/25479) Studio: a first picture no longer stops the server on a full AMD card
- [#25348](https://github.com/unslothai/unsloth/pull/25348) Tests: follow the tool round break and the new side panel shortcuts
- [#25503](https://github.com/unslothai/unsloth/pull/25503) Studio: plan the DFlash drafter for the Radeon card, not for the CPU's graphics beside it
- [#25391](https://github.com/unslothai/unsloth/pull/25391) Tests: name the installer cases so PowerShell can start, and format one test file
- [#25506](https://github.com/unslothai/unsloth/pull/25506) Tests: CPU child-process tests no longer skip when they fail
- [#25486](https://github.com/unslothai/unsloth/pull/25486) Finetuned GGUF MoE models (LFM2.5, GLM-5.3-Flash, Qwen3-MoE) export to GGUF and merged_16bit
- [#25507](https://github.com/unslothai/unsloth/pull/25507) Studio: Qwen4 keeps enough free memory on 16 GB AMD cards
- [#25492](https://github.com/unslothai/unsloth/pull/25492) Tests: two limits that float32 rounding exceeds on PyTorch 2.16
- [#25455](https://github.com/unslothai/unsloth/pull/25455) Gemma 4: finetuning on images and other padded batches takes up to 28% less time per step
- [#25502](https://github.com/unslothai/unsloth/pull/25502) Tests: the checkpoint budget check allows two reads of the physical RAM
- [#25448](https://github.com/unslothai/unsloth/pull/25448) Studio: check a repo for updates once, not once per plan and per load
- [#25495](https://github.com/unslothai/unsloth/pull/25495) Tests: the Ideogram 4.6 mask test does not need OpenCV
- [#25494](https://github.com/unslothai/unsloth/pull/25494) Studio GRPO: train on datasets with nested answers and stop runs whose answers are blank
- [#25422](https://github.com/unslothai/unsloth/pull/25422) Studio: LTX-2.5 clips take 28% less time on Macs with 128 GB of memory
- [#25489](https://github.com/unslothai/unsloth/pull/25489) Studio: Inkling 2 reads long prompts 1.8 times as fast on 8 GB NVIDIA cards
- [#25423](https://github.com/unslothai/unsloth/pull/25423) Studio: LTX-2.5 clips decode in half the time on Macs
- [#25426](https://github.com/unslothai/unsloth/pull/25426) Studio: the image download plan counts the RAM the chat or video model gives back
- [#25433](https://github.com/unslothai/unsloth/pull/25433) Studio: the first picture after a load is faster on NVIDIA cards when the prompt takes a moment
- [#25477](https://github.com/unslothai/unsloth/pull/25477) Studio: keep a long Qwen4 chat in the prompt cache across helper requests
- [#25425](https://github.com/unslothai/unsloth/pull/25425) Without a working C compiler, chat and training run on PyTorch instead of stopping
- [#25430](https://github.com/unslothai/unsloth/pull/25430) Studio: MiniMax-H3 video blends all decoder tiles at the default 864x480
- [#25371](https://github.com/unslothai/unsloth/pull/25371) Studio: FLUX.2 klein 4B follows your prompt more exactly, and reads it faster
- [#25453](https://github.com/unslothai/unsloth/pull/25453) Studio: a model larger than the RAM no longer uses up all memory on Macs and computers without a graphics card
- [#25427](https://github.com/unslothai/unsloth/pull/25427) Studio: the video download plan counts a loaded image model and the chat model on its card
- [#25467](https://github.com/unslothai/unsloth/pull/25467) Tests: pass on PyTorch 2.16 and 2.13
- [#25475](https://github.com/unslothai/unsloth/pull/25475) MLX CI: the GGUF check now fails when the exported model gives no answer
- [#25463](https://github.com/unslothai/unsloth/pull/25463) Tests: the launch report check accepts more sources of a GPU
- [#25462](https://github.com/unslothai/unsloth/pull/25462) Studio: Inkling 2 no longer crashes with three or more chats at once
- [#25451](https://github.com/unslothai/unsloth/pull/25451) Merged 16-bit and GGUF exports without an adapter are right for NVFP4 and FP8 checkpoints
- [#25405](https://github.com/unslothai/unsloth/pull/25405) Studio: LTX-2.5 clips take 16 to 22 s less on a Windows PC with Ryzen AI Max
- [#25279](https://github.com/unslothai/unsloth/pull/25279) Studio: FLUX.3 klein is about 28% faster on the RX 9060 XT
- [#25466](https://github.com/unslothai/unsloth/pull/25466) Studio: Orpheus and OuteTTS speech works on PyTorch 2.16
- [#25445](https://github.com/unslothai/unsloth/pull/25445) Studio: Rewind keeps a same-size edit made right after another one
- [#25402](https://github.com/unslothai/unsloth/pull/25402) Studio: closing a tab between two image runs no longer holds the Images queue for a minute
- [#25338](https://github.com/unslothai/unsloth/pull/25338) Studio: MOSS-Image is 18% faster on AMD Ryzen AI Max with Linux, 6% with Windows, and needs less memory
- [#25370](https://github.com/unslothai/unsloth/pull/25370) Dataset audio: refuse playlists, as Studio already does
- [#24925](https://github.com/unslothai/unsloth/pull/24925) Studio: stop the glass looks from redrawing the sidebar and the chat while nothing in them changes
- [#25450](https://github.com/unslothai/unsloth/pull/25450) load_in_fp8 loads NVIDIA FP8 checkpoints that name their format only in hf_quant_config.json
- [#25336](https://github.com/unslothai/unsloth/pull/25336) Studio: replies with many tool calls stream with about a quarter less work
- [#25436](https://github.com/unslothai/unsloth/pull/25436) Tests: fix a Muon memory measurement and an account policy test that fail by timing or test order
- [#25454](https://github.com/unslothai/unsloth/pull/25454) Load DeBERTa, GPT-BigCode, VITS and other models on PyTorch 2.16 with Transformers before 5.23
- [#25452](https://github.com/unslothai/unsloth/pull/25452) Studio: Qwen4 reads and writes faster on Windows GeForce cards
- [#25354](https://github.com/unslothai/unsloth/pull/25354) Studio: 128K context for Qwen4 on 12 GB NVIDIA cards
- [#25281](https://github.com/unslothai/unsloth/pull/25281) Studio: Ideogram 4.6 images take 3 to 6% less time on a T4
- [#25406](https://github.com/unslothai/unsloth/pull/25406) Tests: stop the tile race test failing on slow runners
- [#25383](https://github.com/unslothai/unsloth/pull/25383) Studio: a new LTX-2.5 prompt starts about 20 seconds sooner on RTX 20 cards
- [#25334](https://github.com/unslothai/unsloth/pull/25334) Studio: LTX-2.5 GGUF videos render about 1.4x faster on RTX 30 and 40 cards
- [#25356](https://github.com/unslothai/unsloth/pull/25356) Studio: keep the INT8 image model on PCs with little free RAM
- [#25416](https://github.com/unslothai/unsloth/pull/25416) Tests: fix the video memory guard and cancelled tool request tests that fail on main
- [#25173](https://github.com/unslothai/unsloth/pull/25173) Studio: plan for system RAM when the llama.cpp build has no GPU backend
- [#25357](https://github.com/unslothai/unsloth/pull/25357) Studio: an image model that runs out of memory while loading no longer downloads the full-size files
- [#25396](https://github.com/unslothai/unsloth/pull/25396) Studio: speech, restyle, reference and training clip uploads refuse playlists that read other files
- [#25428](https://github.com/unslothai/unsloth/pull/25428) AMD: Gemma 3 fine-tuning on short rows starts in seconds instead of minutes
- [#25299](https://github.com/unslothai/unsloth/pull/25299) Studio: pictures and clips still render when Triton cannot build its GPU kernels
- [#25322](https://github.com/unslothai/unsloth/pull/25322) Studio: repeated image loads on Macs and the native engine ask the Hub nothing either
- [#25347](https://github.com/unslothai/unsloth/pull/25347) Studio: loading another model after MiniMax-H3-Image counts the text encoder's RAM as free
- [#25435](https://github.com/unslothai/unsloth/pull/25435) Unsloth: full pill rows in the projects dropdown
- [#25345](https://github.com/unslothai/unsloth/pull/25345) Studio: load Ideogram 4's own 4-bit version
- [#25377](https://github.com/unslothai/unsloth/pull/25377) Studio tests: three slow test files do their repeated work once
- [#25408](https://github.com/unslothai/unsloth/pull/25408) FSDP2: 4-bit LoRA trains on CPUs without bfloat16
- [#25395](https://github.com/unslothai/unsloth/pull/25395) Studio: a broken connection ends the llama.cpp install early, and leftovers of a killed install are removed
- [#25404](https://github.com/unslothai/unsloth/pull/25404) Mistral Large 4: right gradients with compiled blocks and checkpointing
- [#25155](https://github.com/unslothai/unsloth/pull/25155) Studio: read long text aloud in full with LFM3
- [#25275](https://github.com/unslothai/unsloth/pull/25275) Studio: the first image of an INT8 model is faster on Ryzen AI Max
- [#25324](https://github.com/unslothai/unsloth/pull/25324) Studio: MOSS-Image at INT8 is 1.25x faster on a Tesla T4
- [#25315](https://github.com/unslothai/unsloth/pull/25315) Studio: Gemma 4 on 12 GB keeps the MoE cache when the KV cache grows
- [#25328](https://github.com/unslothai/unsloth/pull/25328) Tests: fix two model picker checks and the kill tree flake
- [#25320](https://github.com/unslothai/unsloth/pull/25320) Studio: clips with sound no longer pile up FFmpeg threads and memory with newer PyAV
- [#25410](https://github.com/unslothai/unsloth/pull/25410) Installers: pin unsloth>=2026.12.15 and unsloth-zoo>=2026.12.12
- [#25399](https://github.com/unslothai/unsloth/pull/25399) Backend CI: find the unsloth files the backend loads by path instead of listing them
- [#25144](https://github.com/unslothai/unsloth/pull/25144) Studio: load the last used model with its saved settings on any device
- [#25327](https://github.com/unslothai/unsloth/pull/25327) Studio: Krea-2 pictures take 12% less time on two Tesla T4 cards
- [#24980](https://github.com/unslothai/unsloth/pull/24980) Studio: render FLUX.2 Klein pictures of two users at once on two graphics cards
- [#25372](https://github.com/unslothai/unsloth/pull/25372) Tests: two encoder streaming tests keep their pinning stand-in without a GPU
- [#25394](https://github.com/unslothai/unsloth/pull/25394) Merge main into pip and add the PyTorch 2.14.1 extras
- [#25317](https://github.com/unslothai/unsloth/pull/25317) Studio: MiniMax-H3 video runs on a 24 or 32 GB NVIDIA card in a Linux PC with 32 GB of RAM
- [#25273](https://github.com/unslothai/unsloth/pull/25273) Studio: LTX-2.5 video is about 19% faster on a Radeon AI PRO R9700
- [#25307](https://github.com/unslothai/unsloth/pull/25307) Studio: MiniMax-H3 video is about 30% faster on a Radeon AI PRO R9700
- [#25024](https://github.com/unslothai/unsloth/pull/25024) Studio: share one load-response mapping across chat load paths, so the engine and load path match the loaded model
- [#25390](https://github.com/unslothai/unsloth/pull/25390) transformers 5.25 and newer: no Hub kernels unless a model needs them
- [#25267](https://github.com/unslothai/unsloth/pull/25267) Studio: project settings in one tab, with skills per project
- [#25387](https://github.com/unslothai/unsloth/pull/25387) CI: run the CPU tests of tests/saving and tests/utils, which no lane ran
- [#25298](https://github.com/unslothai/unsloth/pull/25298) torch 2.13 / 2.14: keep torch.bmm working when Triton cannot build its C helper
- [#25309](https://github.com/unslothai/unsloth/pull/25309) Studio: MiniMax-H3-Image uses the INT8 kernels on Radeon cards also when the model streams
- [#25308](https://github.com/unslothai/unsloth/pull/25308) Studio: LTX-2.5 loads with default settings on a Windows PC with Ryzen AI Max
- [#25374](https://github.com/unslothai/unsloth/pull/25374) GRPO: correct importance ratios for structured outputs and for a vLLM server with top_p or top_k
- [#25353](https://github.com/unslothai/unsloth/pull/25353) Studio: keep large MoE models from running out of RAM on NVIDIA PCs
- [#25367](https://github.com/unslothai/unsloth/pull/25367) Backend CI: a pull request that leaves studio/backend alone runs only the backend tests it can change
- [#25378](https://github.com/unslothai/unsloth/pull/25378) Studio: PyTorch 2.16 on Linux gets our prebuilt flash-attn, causal-conv1d and mamba-ssm wheels
- [#25361](https://github.com/unslothai/unsloth/pull/25361) GRPO, RLOO and distillation: image rows and text rows can share a dataset
- [#25023](https://github.com/unslothai/unsloth/pull/25023) Studio: keep one custom model folder store, so every way to add a folder refuses the same system folders
- [#25363](https://github.com/unslothai/unsloth/pull/25363) Studio: installers and updates keep PyTorch 2.15 / 2.16 instead of moving it down
- [#25373](https://github.com/unslothai/unsloth/pull/25373) Tests: the DDP compile vote cases pass on PyTorch 2.13
- [#25350](https://github.com/unslothai/unsloth/pull/25350) Studio update --local: remove the leftover package folder that hid the checkout
- [#25236](https://github.com/unslothai/unsloth/pull/25236) Studio: one place for apps, MCP servers and Skills, and ask before an app changes something
- [#25359](https://github.com/unslothai/unsloth/pull/25359) AMD: Gemma 3 4B trains instead of crashing, and Gemma 3 trains faster
- [#25366](https://github.com/unslothai/unsloth/pull/25366) PyTorch 2.16: compiled training no longer gets wrong gradients from an experimental compiler mode (seen with Gemma 3n)
- [#25360](https://github.com/unslothai/unsloth/pull/25360) Studio tests: three tests that assumed older PyTorch or Triton pass on PyTorch 2.16
- [#25358](https://github.com/unslothai/unsloth/pull/25358) QAT layers compile in one graph again on PyTorch 2.16
- [#25362](https://github.com/unslothai/unsloth/pull/25362) AMD: MoE training needs 78 MB less GPU memory in its first step
- [#25296](https://github.com/unslothai/unsloth/pull/25296) Studio: check the recorded checksums of the Qwen-Image-2.1 Turbo and Z-Image Turbo INT8 files
- [#25351](https://github.com/unslothai/unsloth/pull/25351) 4-bit models that land on the CPU as a whole say so at load, and are not sent to training
- [#25251](https://github.com/unslothai/unsloth/pull/25251) Studio: use the DFlash drafter for Muse Glimmer in Auto on Macs
- [#25344](https://github.com/unslothai/unsloth/pull/25344) Tests: gfx11 wide head tests pass on a CPU-only PyTorch
- [#25314](https://github.com/unslothai/unsloth/pull/25314) pip extras and auto-install support PyTorch 2.15 and 2.16, and CUDA 13.2, 13.4 and 13.5
- [#25288](https://github.com/unslothai/unsloth/pull/25288) Studio: LTX-2.3 video renders 14 to 18% faster on a T4, with a third of the text encoder download
- [#25310](https://github.com/unslothai/unsloth/pull/25310) Reward and classifier models: score on a T4 after training, and load 4-bit checkpoints through FastModel
- [#25313](https://github.com/unslothai/unsloth/pull/25313) Unsloth: show Git actions, commit history and Activity in the side panel intro
- [#25277](https://github.com/unslothai/unsloth/pull/25277) Studio: MiniMax-H3-Image downloads its text encoder in the load, not inside the first image
- [#25331](https://github.com/unslothai/unsloth/pull/25331) Unsloth: keep project folders connected on Docker and Colab
- [#25295](https://github.com/unslothai/unsloth/pull/25295) Tests: the DDP config guard no longer flags self.model.config
- [#25332](https://github.com/unslothai/unsloth/pull/25332) Studio: say at the VRAM budget slider that split MoE models keep 2 GB free on Windows
- [#25274](https://github.com/unslothai/unsloth/pull/25274) Studio: image models in WSL2 use the INT8 file on 8 to 16 GB NVIDIA cards (4x to 8x faster images)
- [#25340](https://github.com/unslothai/unsloth/pull/25340) Studio update on Linux: add the missing Python headers, so the GPU kernels build without root
- [#25272](https://github.com/unslothai/unsloth/pull/25272) Studio: LTX-2.5 with Precision Off no longer fails on a 32 GB Radeon
- [#25342](https://github.com/unslothai/unsloth/pull/25342) Keep the fused LoRA op under torch.compile on PyTorch 2.16
- [#25343](https://github.com/unslothai/unsloth/pull/25343) Do not report xformers as broken when PyPI ships it without kernels
- [#25346](https://github.com/unslothai/unsloth/pull/25346) Tests: the legacy optimizer.pt case passes on PyTorch 2.16
- [#25318](https://github.com/unslothai/unsloth/pull/25318) Tests: the new chat harnesses know the project a draft moves to
- [#25241](https://github.com/unslothai/unsloth/pull/25241) Studio: a LoRA on an int8 image model loads in seconds, without downloading the full model
- [#25199](https://github.com/unslothai/unsloth/pull/25199) Studio: Rewind keeps text written by hand between two of the model's edits
- [#25337](https://github.com/unslothai/unsloth/pull/25337) CI: the newest-version lanes test PyTorch 2.16
- [#24966](https://github.com/unslothai/unsloth/pull/24966) Unsloth: Git actions, commit history and an Activity sidebar in chat
- [#25204](https://github.com/unslothai/unsloth/pull/25204) Tests: ranks of twelve more gloo test files leave their group together
- [#25152](https://github.com/unslothai/unsloth/pull/25152) Studio: fix voice messages to LFM3 and to characters with their own model
- [#25300](https://github.com/unslothai/unsloth/pull/25300) Models placed on the CPU generate on a machine with a GPU
- [#25333](https://github.com/unslothai/unsloth/pull/25333) Studio GRPO: keep tool calls and tool results in the prompts
- [#25264](https://github.com/unslothai/unsloth/pull/25264) Studio: stopping a picture with Unload, or a video load that fails, gives the card's memory back at once
- [#25335](https://github.com/unslothai/unsloth/pull/25335) Tests: skip a flex attention tile size that the GPU cannot compile
- [#25323](https://github.com/unslothai/unsloth/pull/25323) Export LoRA adapters of 24 more model families to GGUF
- [#25302](https://github.com/unslothai/unsloth/pull/25302) Tests: two GPU tests skip on the recorded CUDA answer
- [#25325](https://github.com/unslothai/unsloth/pull/25325) Install hints name builds that exist for PyTorch 2.15 and 2.16
- [#25297](https://github.com/unslothai/unsloth/pull/25297) Tests: run the float32 int8 text encoder test where diffusers is installed
- [#24977](https://github.com/unslothai/unsloth/pull/24977) fix(studio): avoid blocking on unreachable network drives when probing partials
- [#25255](https://github.com/unslothai/unsloth/pull/25255) Studio: Qwen3.8-Flash-Next reads long prompts faster on 32 GB NVIDIA cards
- [#25280](https://github.com/unslothai/unsloth/pull/25280) Studio: LTX-2.5 also reads the next prompt when the graphics card is full
- [#25213](https://github.com/unslothai/unsloth/pull/25213) Studio: plan a spilled MoE the same way when its weights just fit the card
- [#25326](https://github.com/unslothai/unsloth/pull/25326) DGX Spark: keep memory free for the system during training, and leave the embedding on the GPU
- [#25319](https://github.com/unslothai/unsloth/pull/25319) Studio DPO, ORPO, KTO and GRPO: train on preference datasets that were refused, like HH-RLHF and UltraFeedback
- [#25220](https://github.com/unslothai/unsloth/pull/25220) Studio: LTX-2.5 GGUF video renders 2.5x to 2.8x faster on T4 cards
- [#25145](https://github.com/unslothai/unsloth/pull/25145) Studio: list the Python files the custom code warning is about
- [#25269](https://github.com/unslothai/unsloth/pull/25269) Tests: catch up with three recent merges (projector list, training step, Core plan guard)
- [#25259](https://github.com/unslothai/unsloth/pull/25259) Studio: a video model that runs out of memory while loading no longer downloads the full-size files
- [#25321](https://github.com/unslothai/unsloth/pull/25321) Studio tests: three LoRA load tests accept the offload plan's new argument
- [#25117](https://github.com/unslothai/unsloth/pull/25117) Studio: stop fetching healthy HTTP download chunks twice on slower connections
- [#25184](https://github.com/unslothai/unsloth/pull/25184) Studio: take video together with client tools on GGUF models
- [#25305](https://github.com/unslothai/unsloth/pull/25305) Installer: use uv's own Python on Linux, so Triton finds Python.h
- [#25240](https://github.com/unslothai/unsloth/pull/25240) ROCm: right images and Gemma 4 on Linux gfx11 cards with newer PyTorch (heads wider than 256)
- [#25205](https://github.com/unslothai/unsloth/pull/25205) Studio: close the image viewer with one Esc and return focus to the image
- [#25149](https://github.com/unslothai/unsloth/pull/25149) Stop read-only Claude workers from looping
- [#25186](https://github.com/unslothai/unsloth/pull/25186) Block CUDA graphs for MoE LoRA: long packed runs take a third less time, short runs stay as they are
- [#25291](https://github.com/unslothai/unsloth/pull/25291) DPO and KTO: skip the padding, up to 40% less time per step and 37% less peak memory
- [#25147](https://github.com/unslothai/unsloth/pull/25147) Studio: say when a model's context is too small for Claude Desktop
- [#25201](https://github.com/unslothai/unsloth/pull/25201) Studio: keep unsaved Personalization text when Settings closes
- [#25139](https://github.com/unslothai/unsloth/pull/25139) Studio: cover the earlier Inkling-2-Mini files in the expert cache guard
- [#25082](https://github.com/unslothai/unsloth/pull/25082) Studio: separate the text of each tool round for API clients
- [#25146](https://github.com/unslothai/unsloth/pull/25146) Studio: keep an open Claude Desktop working after Studio restarts
- [#25153](https://github.com/unslothai/unsloth/pull/25153) Studio: let Gemma 4 hear long recordings in full on Mac, and refuse empty ones clearly
- [#25025](https://github.com/unslothai/unsloth/pull/25025) Studio: share one download tracker across the dictation engines, so a refused download says why
- [#25196](https://github.com/unslothai/unsloth/pull/25196) Studio: ask before OpenCode runs commands or edits files in `unsloth start opencode` unless --yolo is passed
- [#25210](https://github.com/unslothai/unsloth/pull/25210) Studio: Inkling 2 with its DSpark drafter keeps all four chat slots with the next llama.cpp release
- [#25137](https://github.com/unslothai/unsloth/pull/25137) Studio: side panel fixes for missing folders, Files, the folder picker and side chats
- [#25133](https://github.com/unslothai/unsloth/pull/25133) Studio: report vision, tools and reasoning capabilities in GET /v1/models
- [#25290](https://github.com/unslothai/unsloth/pull/25290) Studio: chat with a connected model shared by a Remote Unsloth
- [#25289](https://github.com/unslothai/unsloth/pull/25289) Studio: report a lookup table read from disk apart from CPU weights
- [#25089](https://github.com/unslothai/unsloth/pull/25089) Studio: read every page of a long PDF in Dropbox
- [#25303](https://github.com/unslothai/unsloth/pull/25303) Studio GRPO: show the model the answer options and the passage
- [#25109](https://github.com/unslothai/unsloth/pull/25109) Studio: stop a base model and its INT8 repo blocking each other's delete
- [#25114](https://github.com/unslothai/unsloth/pull/25114) Studio: find Claude Desktop's MCP servers on current Windows installs
- [#25141](https://github.com/unslothai/unsloth/pull/25141) Studio: answer from the right page when a PDF is attached to a chat
- [#25242](https://github.com/unslothai/unsloth/pull/25242) Studio: HDR clips of different sizes no longer pile up FFmpeg threads
- [#25150](https://github.com/unslothai/unsloth/pull/25150) Studio: hide a repeated </think> in replies
- [#25301](https://github.com/unslothai/unsloth/pull/25301) Gemma 3 on RTX 50: training steps are 1.6 to 3.4 times as fast
- [#25222](https://github.com/unslothai/unsloth/pull/25222) Gemma 4: finetuning on two or more GPUs starts again on transformers 5
- [#25093](https://github.com/unslothai/unsloth/pull/25093) Studio: a server added or switched on from a chat is used in that chat
- [#25282](https://github.com/unslothai/unsloth/pull/25282) Studio tests: a run with hidden GPUs never opens one
- [#25232](https://github.com/unslothai/unsloth/pull/25232) Studio: the compiling-flag tests pass again with torch 2.16
- [#25198](https://github.com/unslothai/unsloth/pull/25198) Studio: read 0,7 and 16.384 as typed in the number boxes
- [#25131](https://github.com/unslothai/unsloth/pull/25131) Studio: keep dialogs open when using the title bar, toasts and update popups
- [#25169](https://github.com/unslothai/unsloth/pull/25169) Studio: a first image or video load no longer imports scikit-learn, pandas and SciPy
- [#25197](https://github.com/unslothai/unsloth/pull/25197) Studio: keep the model card already on the Hub when pushing a GGUF again
- [#25090](https://github.com/unslothai/unsloth/pull/25090) Studio: show files and photos sent in Telegram and Discord
- [#25142](https://github.com/unslothai/unsloth/pull/25142) Studio: stop API keys from turning on Full access in saved chats
- [#25063](https://github.com/unslothai/unsloth/pull/25063) Studio: show long answer options in full on question cards
- [#24995](https://github.com/unslothai/unsloth/pull/24995) Studio: preload the On Device model list and its quants for the Chat model picker
- [#25283](https://github.com/unslothai/unsloth/pull/25283) Tests: fix the pad id sync test after the sharded embedding change
- [#25200](https://github.com/unslothai/unsloth/pull/25200) Studio: Rewind keeps files the user saved while a background command was running
- [#25091](https://github.com/unslothai/unsloth/pull/25091) Studio: reconnect a chat's SSE MCP connection after it drops
- [#25097](https://github.com/unslothai/unsloth/pull/25097) Studio: Deep Research honors a project's and assistant's app limits
- [#25020](https://github.com/unslothai/unsloth/pull/25020) Studio: build the model picker's GGUF listing on the Hub's models, so no field is dropped
- [#25293](https://github.com/unslothai/unsloth/pull/25293) GRPO on 8 GB cards: rollouts stay fast when the input embedding is in host RAM
- [#25021](https://github.com/unslothai/unsloth/pull/25021) Studio: share one copy helper and copied timer across copy buttons, so connector links copy over plain HTTP

#### 🐛 New Issues
- [#25388](https://github.com/unslothai/unsloth/issues/25388) [Feature] Live theme preview on hover `feature request` 💬3
- [#25316](https://github.com/unslothai/unsloth/issues/25316) [Feature] ChatGPT subscription connection / new OAI usage limits / "instant" `feature request` 💬3
- [#25352](https://github.com/unslothai/unsloth/issues/25352) [Bug] Settings dialog stays open on Update now `feature request` `bug` 💬2
- [#25238](https://github.com/unslothai/unsloth/issues/25238) [Feature] FULL DUPLEX SUPPORT IN AUDIO PLS! `feature request` 💬1
- [#25647](https://github.com/unslothai/unsloth/issues/25647) Studio 0.1.941 forces mmap on oversized model (Windows iGPU), decode drops from ~22 to ~3 tok/s; explicit --load-mode none is overridden 💬1
- [#25444](https://github.com/unslothai/unsloth/issues/25444) [Bug] Studio on Windows: backend leaks about 11 OpenMP threads (libiomp5md.dll) per tool call, memory keeps growing 💬1
- [#25581](https://github.com/unslothai/unsloth/issues/25581) [Blocked] Defender calls the 0.1.941 Windows installers a trojan, so Smart App Control refuses them (0.1.940 is clean)
- [#25533](https://github.com/unslothai/unsloth/issues/25533) [Bug] Tool calls encounter context budget issues near the auto-compaction threshold despite sufficient remaining context `feature request` `bug` 💬1
- [#25400](https://github.com/unslothai/unsloth/issues/25400) [Feature] Live translation of model reasoning/thinking in Chat with a small local MT model (e.g. Hy-MT3), display-layer 💬1
- [#25419](https://github.com/unslothai/unsloth/issues/25419) [Bug] User Prompt Formatting Failure `feature request` `bug`
- [#25401](https://github.com/unslothai/unsloth/issues/25401) Studio: PWA manifest needs credentialed fetch behind an authenticated reverse proxy 💬1
- [#25417](https://github.com/unslothai/unsloth/issues/25417) DocLang Support for RAG `feature request`
- [#25268](https://github.com/unslothai/unsloth/issues/25268) Should the exported Ollama Modelfile follow a stock template picked with get_chat_template? (Mistral + chatml) 💬1
- [#25596](https://github.com/unslothai/unsloth/issues/25596) Unsloth llama.cpp much slower than upstream on `q4_0` KV cache (Windows Vulkan)
- [#25594](https://github.com/unslothai/unsloth/issues/25594) [Feature]I nver know where to bump up thr tokens! `feature request`
- [#25592](https://github.com/unslothai/unsloth/issues/25592) [Bug] Studio Monitor labels running GGUF requests as queued and hides partial rate coverage
- [#25585](https://github.com/unslothai/unsloth/issues/25585) [Feature] Let Unsloth Desktop add folders when it is attached to an already running Studio instance `feature request`
- [#25575](https://github.com/unslothai/unsloth/issues/25575) [Bug] Desktop floods Studio with 401s when signed out `feature request` `bug`
- [#25566](https://github.com/unslothai/unsloth/issues/25566) Support for Mistral 5 Flash 422B-A24B (MoE) GGUF with MXFP4 Expert Offloading `feature request`
- [#25491](https://github.com/unslothai/unsloth/issues/25491) GPU inference broken for DeepSeek-V4.1-Flash-1214 GSQ-RCO IQ1_S/IQ1_M after update (b13559) - non-finite logits on first token; CPU works
- [#25498](https://github.com/unslothai/unsloth/issues/25498) [Bug] Can´t install the new unsloth desktop update `feature request` `bug`
- [#25508](https://github.com/unslothai/unsloth/issues/25508) [Feature] Per quant delete option for downloaded model files `feature request`
- [#25476](https://github.com/unslothai/unsloth/issues/25476) [Bug] train_on_responses_only detects a bare newline as the user marker for GLM-4-0414, so answers are masked from their first newline token
- [#25470](https://github.com/unslothai/unsloth/issues/25470) [Bug] Studio: the Markdown validator rejects closed code fences inside list items
- [#25469](https://github.com/unslothai/unsloth/issues/25469) [Bug] Studio: one missing first image fails the whole vision dataset
- [#25468](https://github.com/unslothai/unsloth/issues/25468) [Bug] Studio: a file name in two repo folders trains the caption on the wrong image
- [#25461](https://github.com/unslothai/unsloth/issues/25461) [Bug] Changing project folder fails with UnicodeDecodeError: 'utf-8' codec can't decode byte 0x80 due to .DS_Store files in ~/.unsloth/studio `feature request` `bug`
- [#25443](https://github.com/unslothai/unsloth/issues/25443) [Bug] Enqueued prompts are not restored during update/restart of the app `feature request` `bug`
- [#25434](https://github.com/unslothai/unsloth/issues/25434) [Bug] QwenCloud connection doesn't support token-plan api keys `feature request` `bug`
- [#25420](https://github.com/unslothai/unsloth/issues/25420) [Feature] GLM 5.4 (754B looped) `feature request`
- [#25385](https://github.com/unslothai/unsloth/issues/25385) [Feature] Group tool calls into a single dropdown `feature request`
- [#25364](https://github.com/unslothai/unsloth/issues/25364) [Bug] The Enter key does not work when sending messages on macOS. `feature request` `bug`
- [#25248](https://github.com/unslothai/unsloth/issues/25248) unsloth/Qwen4-35B-A3B-GGUF 可以进行多模型lora微调吗？如何做？ `feature request` `bug`

#### 🔒 Closed Issues
- [#25316](https://github.com/unslothai/unsloth/issues/25316) [Feature] ChatGPT subscription connection / new OAI usage limits / "instant"
- [#24588](https://github.com/unslothai/unsloth/issues/24588) [Bug] Long image generations (>60s) complete but result is not displayed until queue state changes (Not #13781)
- [#24663](https://github.com/unslothai/unsloth/issues/24663) # [Bug] llama-server crashes with GGML_ASSERT(bcj.nodes[i]) in ggml-backend-meta.cpp:2291 during vision (mtmd) image decode after context-checkpoint rollback under 2-GPU tensor split (ROCm gfx1100)
- [#25016](https://github.com/unslothai/unsloth/issues/25016) [Question] UI warning leaves non-n00b user w/o clue
- [#24621](https://github.com/unslothai/unsloth/issues/24621) [Feature] Used tool: view_image - Have it scale Images in chat
- [#25352](https://github.com/unslothai/unsloth/issues/25352) [Bug] Settings dialog stays open on Update now
- [#24898](https://github.com/unslothai/unsloth/issues/24898) [Feature] Learned-memory cap is hardcoded at 2 KB per scope - make it configurable / raise the default
- [#24930](https://github.com/unslothai/unsloth/issues/24930) [Bug] Gemma 3 GGUF export on Mac (MLX) and CPU writes chat control tokens as normal tokens
- [#24844](https://github.com/unslothai/unsloth/issues/24844) [Bug] Compiled models silently ignore past_key_values in a manual decode step (Qwen3.5, Gemma 3, Granite): wrong logits, no error
- [#24805](https://github.com/unslothai/unsloth/issues/24805) [Feature] Allow starting a Temporary Chat with Characters
- [#24943](https://github.com/unslothai/unsloth/issues/24943) [Feature] count RAG searches in max tool calls `search_knowledge_base`
- [#25508](https://github.com/unslothai/unsloth/issues/25508) [Feature] Per quant delete option for downloaded model files

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,267 · **Open issues:** 454 · **Last push:** 5h ago

On December 24, 2026, there were no new releases for AIBrix, but several important changes were merged. Notable fixes included stopping the Preble eviction loop when the router manager closes in PR #3954, and requeuing RayClusterReplicaSets until their ready clusters are available in PR #3735. Documentation was improved with PR #3990, which introduced details on using /health_generate as a vLLM readiness probe. Additionally, two new issues were raised, with the most significant being #3992, highlighting a bug where the Controller RBAC does not grant metrics.k8s.io, preventing access to KPA/APA resource metrics.

#### ✅ Merged PRs
- [#3954](https://github.com/vllm-project/aibrix/pull/3954) [Bug] Stop the Preble eviction loop when the router manager closes
- [#3990](https://github.com/vllm-project/aibrix/pull/3990) [Docs] Document /health_generate as a vLLM readiness probe
- [#3967](https://github.com/vllm-project/aibrix/pull/3967) [Refactor][Gateway] Cut Redis commands and bytes on the running-request path
- [#3735](https://github.com/vllm-project/aibrix/pull/3735) [Bug] Requeue a RayClusterReplicaSet until its ready clusters are available
- [#3984](https://github.com/vllm-project/aibrix/pull/3984) [CI] Stop waiting for namespace deletion in podset e2e cleanup

#### 🐛 New Issues
- [#3992](https://github.com/vllm-project/aibrix/issues/3992) [Bug] Controller RBAC does not grant metrics.k8s.io, so KPA/APA resource metrics are forbidden `kind/bug` `area/orchestration` 💬2
- [#3995](https://github.com/vllm-project/aibrix/issues/3995) Gateway: route async video creates by active jobs per Pod, tracked through completion (iteration 1 of #3797) `area/gateway` `kind/feature` 💬2
- [#3989](https://github.com/vllm-project/aibrix/issues/3989) [Feature][Gateway] Detect vLLM pods whose engine is stuck `area/gateway` `kind/misc` 💬1

#### 🔒 Closed Issues
- [#3689](https://github.com/vllm-project/aibrix/issues/3689) [Feature]: Per-session request rate and inflight limits keyed on `x-aibrix-session-key`
- [#3657](https://github.com/vllm-project/aibrix/issues/3657) [Bug] Prefix-cache routing misses when chat content is sent as text parts instead of a string
- [#3922](https://github.com/vllm-project/aibrix/issues/3922) [Bug] Stop Preble evictionLoop goroutine on router shutdown and wire cleanup in gateway tests
- [#3618](https://github.com/vllm-project/aibrix/issues/3618) [Bug] RayClusterReplicaSet never requeues for minReadySeconds, so ready clusters stay unavailable
- [#3989](https://github.com/vllm-project/aibrix/issues/3989) [Feature][Gateway] Detect vLLM pods whose engine is stuck

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,883 · **Open issues:** 868 · **Last push:** <1h ago

On December 24, 2026, there were no new releases for Semantic Router. However, several important merged pull requests included a fix for inline header visibility during connect previews (#9697), enhancements in Helm observability across namespaces (#9602), and a documentation update concerning the MOBIUS 1.0 launch blog post along with adjustments to Netlify’s build environment (#9813). Noteworthy newly reported issues involve a bug where the selection process fails to log reasons for dropping candidates due to capability mismatches (#9781), along with concerns about the Router dropping URL citation annotations during streamed answer rebuilds (#9791). Overall, the day focused on minor bug fixes and documentation updates amid a routine maintenance period.

#### ✅ Merged PRs
- [#9697](https://github.com/vllm-project/semantic-router/pull/9697) [Bug] Hide an inline header key when a connect preview shows its line whole
- [#9813](https://github.com/vllm-project/semantic-router/pull/9813) [Docs] Add the MOBIUS 1.0 launch blog post, and give Netlify's build a 6 GB heap
- [#9602](https://github.com/vllm-project/semantic-router/pull/9602) [Bug] Resolve Helm observability targets across namespaces
- [#9551](https://github.com/vllm-project/semantic-router/pull/9551) [Bug] Re-indent a Builder recipe body without touching string literals
- [#9547](https://github.com/vllm-project/semantic-router/pull/9547) [Bug] Rescan when an ineligible candidate fills the HNSW window

#### 🐛 New Issues
- [#9781](https://github.com/vllm-project/semantic-router/issues/9781) [Bug] Selection doesn't log why a candidate was dropped for a capability mismatch `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#9812](https://github.com/vllm-project/semantic-router/issues/9812) [Blog] MOBIUS 1.0: one read, every decision `accepted` `wg/router-models-inference-runtime` `documentation` 💬2
- [#9785](https://github.com/vllm-project/semantic-router/issues/9785) [Feature] Add an observe-only model-pair escalation signal at safe agent step boundaries `needs-acceptance` 💬2
- [#9782](https://github.com/vllm-project/semantic-router/issues/9782) [Bug] RSI drops verdicts on shadow models, so shadow runs never become evidence `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#9780](https://github.com/vllm-project/semantic-router/issues/9780) [Bug] RSI's replay archive misses outcomes the Router adds after its first read `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#9791](https://github.com/vllm-project/semantic-router/issues/9791) [Bug] Router drops url_citation annotations when it rebuilds a streamed answer `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9798](https://github.com/vllm-project/semantic-router/issues/9798) [Bug] TensorRT-LLM streams break: the Router reads the empty reasoning_content in each delta as reasoning `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9797](https://github.com/vllm-project/semantic-router/issues/9797) [Bug] Codex and Responses follow-up turns fail on Fireworks, Groq and Mistral: the Router sends item ids on Chat messages `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9796](https://github.com/vllm-project/semantic-router/issues/9796) [Bug] A Chat reply with null content and nothing else gets HTTP 502 `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#9792](https://github.com/vllm-project/semantic-router/issues/9792) [Bug] Kubernetes reconciliation reorders provider models and can change the default upstream cluster `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬2
- [#9848](https://github.com/vllm-project/semantic-router/issues/9848) [Bug] A mistyped modifier is dropped silently and deleted by Format `bug` `priority/P2` `needs-acceptance` `wg/developer-experience-ecosystem` 💬1
- [#9847](https://github.com/vllm-project/semantic-router/issues/9847) [Bug] cli parse_duration disagrees with Go time.ParseDuration in both directions `bug` `priority/P2` `needs-acceptance` `wg/developer-experience-ecosystem` 💬1
- [#9846](https://github.com/vllm-project/semantic-router/issues/9846) [Bug] global.stores.vector_store is never validated when the config loads `bug` `priority/P2` `needs-acceptance` `wg/router-models-inference-runtime` 💬1
- [#9845](https://github.com/vllm-project/semantic-router/issues/9845) [Bug] A Write-role caller can retarget runtime_metrics and keep its bearer token `bug` `priority/P1` `priority/P2` `needs-acceptance` 💬1
- [#9844](https://github.com/vllm-project/semantic-router/issues/9844) [Bug] Rollback accepts a version that walks out of the backup directory `bug` `priority/P1` `priority/P2` `needs-acceptance` 💬1
- [#9818](https://github.com/vllm-project/semantic-router/issues/9818) [Feature] Report how much of the expected prompt cache each model no longer had `enhancement` `needs-acceptance` `wg/mom-routing` 💬1
- [#9834](https://github.com/vllm-project/semantic-router/issues/9834) [Bug] Dashboard reverse proxy lists the client twice in X-Forwarded-For `needs-acceptance` `wg/developer-experience-ecosystem`
- [#9830](https://github.com/vllm-project/semantic-router/issues/9830) [Bug] A web search request with tool_choice none is handled as a search `needs-acceptance` `wg/data-plane-networking`
- [#9832](https://github.com/vllm-project/semantic-router/issues/9832) [Bug] A cancelled call closes a remote deployment's breaker, and a failed hedge replaces the API's refusal `needs-acceptance` `wg/agentic-context`
- [#9831](https://github.com/vllm-project/semantic-router/issues/9831) [Bug] Two users with the same session id share one session in the fallback circuit breaker `needs-acceptance` `wg/enterprise-environment`
- [#9826](https://github.com/vllm-project/semantic-router/issues/9826) [Bug] MOBIUS-1's verify spans can mark words of the context `bug` `accepted` `wg/router-models-inference-runtime`
- [#9828](https://github.com/vllm-project/semantic-router/issues/9828) [Feature] Add Mistral 5 Nano and Mistral 5 Flash to the Model Catalog `needs-acceptance` `wg/evaluation-quality`
- [#9823](https://github.com/vllm-project/semantic-router/issues/9823) [Bug] FP8 quantize_rows reads wrong rows past 2**31 bytes after a smaller call `bug` `accepted` `wg/router-models-inference-runtime`
- [#9825](https://github.com/vllm-project/semantic-router/issues/9825) [Bug] Live CPU recipe previews time out loading vllm-sr/d3-mini on GitHub-hosted runners `bug` `ci-failure` `needs-acceptance`
- [#9802](https://github.com/vllm-project/semantic-router/issues/9802) [Feature] Serve MOBIUS-1 in the model runtime, with its Engine-mode recipe `enhancement` `accepted` `wg/router-models-inference-runtime`

#### 🔒 Closed Issues
- [#7819](https://github.com/vllm-project/semantic-router/issues/7819) [Bug] Helm namespace override separates Router and Dashboard from bundled observability Services
- [#9812](https://github.com/vllm-project/semantic-router/issues/9812) [Blog] MOBIUS 1.0: one read, every decision
- [#9544](https://github.com/vllm-project/semantic-router/issues/9544) [Bug] A Builder recipe-scope edit rewrites the content of multi-line string literals
- [#9540](https://github.com/vllm-project/semantic-router/issues/9540) [Bug] The in-memory HNSW lookup misses a valid hit when other models fill its candidate window
- [#9557](https://github.com/vllm-project/semantic-router/issues/9557) [Bug] Looper internal hops lose masking registry principal and session scope
- [#9404](https://github.com/vllm-project/semantic-router/issues/9404) [Bug] sr-bench can grade conflicting answers as correct when the final label is bold
- [#9316](https://github.com/vllm-project/semantic-router/issues/9316) [Feature] Run the llama.cpp engine on Metal
- [#8472](https://github.com/vllm-project/semantic-router/issues/8472) [Feature] Record vllm engine latency against native
- [#8471](https://github.com/vllm-project/semantic-router/issues/8471) [Feature] Record vllm engine accuracy for Decision 2.0
- [#9699](https://github.com/vllm-project/semantic-router/issues/9699) [Bug] A connect preview can print an inline header credential whole
- [#9737](https://github.com/vllm-project/semantic-router/issues/9737) [Feature] Add an observe-only next-call length and time estimator
- [#9826](https://github.com/vllm-project/semantic-router/issues/9826) [Bug] MOBIUS-1's verify spans can mark words of the context
- [#9823](https://github.com/vllm-project/semantic-router/issues/9823) [Bug] FP8 quantize_rows reads wrong rows past 2**31 bytes after a smaller call
- [#9802](https://github.com/vllm-project/semantic-router/issues/9802) [Feature] Serve MOBIUS-1 in the model runtime, with its Engine-mode recipe

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*