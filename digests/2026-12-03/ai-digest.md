# 📡 AI Ecosystem Digest — 2026-12-03

> Generated 2026-12-02 18:01 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 157,883 | 27 | 2 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,116 | 22 | 8 | 50 | 10 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,521 | 0 | 0 | 3 | 4 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,494 | 14 | 4 | 0 | 6 |
| [OpenCode](https://github.com/anomalyco/opencode) | 230,631 | 35 | 15 | 13 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,094 | 27 | 19 | 6 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,572 | 146 | 97 | 202 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 267,739 | 26 | 7 | 11 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,045 | 50 | 14 | 51 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,302 | 22 | 18 | 27 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 137,032 | 22 | 17 | 33 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 188,872 | 4 | 1 | 6 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,350 | 19 | 26 | 72 | 3 |
| [Unsloth](https://github.com/unslothai/unsloth) | 80,646 | 16 | 6 | 257 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,222 | 6 | 6 | 8 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,607 | 13 | 11 | 2 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions, including [rust-v0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0) and several alpha versions up to [rust-v0.175.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.1).
- **Gemini CLI** made significant updates with the release of [v0.73.0-preview.2](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-preview.2).
- **OpenClaw** released [v2026.12.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1) alongside a beta version of the same release.
- Notably, **OpenCode** has two major new issues, including [critical data loss](https://github.com/anomalyco/opencode/issues/67586) incidents reported by users, each with a dozen comments.
- **vLLM** users reported multiple bugs, particularly related to startup hangs and device-side normalization, with [5 comments each](https://github.com/vllm-project/vllm/issues/71199) on related issues.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 157,883 · **Open issues:** 16,065 · **Last push:** <1h ago

On December 3, 2026, Claude Code released version 2.1.334, which introduced a search box on the `/model` endpoint for easier navigation of model lists exceeding 25 entries, along with new features for Windows users including the addition of `/desktop` for Arm computers. The updates also included an auto-compact window row in the `/config` command to better manage settings. Notably, new issues emerged, including documentation requests for `mcpAuthenticate` and problems with the Agent SDK where projects fail to reply to messages, highlighting potential areas for urgent attention. Other reported bugs included misleading descriptions and OAuth session expirations affecting user experience.

#### 🚀 New Releases
- [v2.1.334](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) v2.1.334

#### 🐛 New Issues
- [#113563](https://github.com/anthropics/claude-code/issues/113563) Agent SDK: document `mcpAuthenticate`, report when an MCP sign-in ends, and let `claude mcp login` run without a terminal `enhancement` `platform:macos` `area:auth` `area:mcp` 💬1
- [#113425](https://github.com/anthropics/claude-code/issues/113425) [FEATURE] Cloud environment setup script runs before the private repo is cloned, so dependency installs can never be cached `enhancement` `area:claude-code-web` `platform:web` 💬1
- [#113558](https://github.com/anthropics/claude-code/issues/113558) Projects: agent never replies to messages, no threads started, no error shown `bug` 💬1
- [#113560](https://github.com/anthropics/claude-code/issues/113560) [Bug] AskUserQuestion option description has misleading "git-free" prefix `bug` `platform:linux` `area:model` `platform:vscode` 💬1
- [#113486](https://github.com/anthropics/claude-code/issues/113486) Path-scoped rule loaded twice when a hook already injected it (no way for a hook to mark a rule as loaded) `enhancement` `platform:macos` `area:hooks` 💬1
- [#113431](https://github.com/anthropics/claude-code/issues/113431) [BUG] MCP OAuth: login succeeds and status Connected, but HTTP MCP tools fail immediately with "OAuth session expired and could not be refreshed" (Agensi) `bug` `has repro` `platform:macos` `area:auth` 💬1
- [#113543](https://github.com/anthropics/claude-code/issues/113543) [FEATURE] Let routines read claude.ai project knowledge `enhancement` `area:routines` 💬1
- [#113566](https://github.com/anthropics/claude-code/issues/113566) [GitHub integration] `bug` `platform:web` `needs-info` `github-integration`
- [#113564](https://github.com/anthropics/claude-code/issues/113564) Desktop app 18.19841: sessions started by another session can no longer edit the folder's .claude files or CLAUDE.md `enhancement` `platform:windows` `area:permissions` `area:desktop`
- [#113562](https://github.com/anthropics/claude-code/issues/113562) [Bug] Safeguards false positive blocks sequentialthinking MCP tool calls as reasoning_extraction `duplicate` `platform:macos` `area:model` `area:mcp`
- [#113561](https://github.com/anthropics/claude-code/issues/113561) [FEATURE] Native Claude Code Remote Control integration with Apple Watch `enhancement`
- [#113559](https://github.com/anthropics/claude-code/issues/113559) /goal loops unattended (~570 re-prompts, ~274M cache-read tokens) when condition is blocked by an external failure `bug` `platform:macos` `area:cost` `area:core`
- [#113557](https://github.com/anthropics/claude-code/issues/113557) message bloked keep appering please remove it `bug` `needs-info`
- [#113556](https://github.com/anthropics/claude-code/issues/113556) [BUG] Built-in grep (embedded ugrep) segfaults intermittently in 2.1.333 on Linux x64 `bug` `platform:linux` `area:tools` `regression`
- [#113555](https://github.com/anthropics/claude-code/issues/113555) [GitHub integration] `bug` `github-integration`
- [#113554](https://github.com/anthropics/claude-code/issues/113554) [FEATURE] 1Password connector: support more than one 1Password account (work and personal) `enhancement` `platform:macos` `area:mcp`
- [#113553](https://github.com/anthropics/claude-code/issues/113553) [FEATURE] Built-in browser: native tool callability at parity with Claude in Chrome (1Password fills, one-time codes, approval prompts) `enhancement` `platform:macos` `area:mcp` `area:desktop`
- [#113552](https://github.com/anthropics/claude-code/issues/113552) [BUG] Code Mode: the task panel does not open when TaskCreate or TaskUpdate runs from a REPL script `bug` `has repro` `platform:macos` `area:tui`
- [#113551](https://github.com/anthropics/claude-code/issues/113551) WTF: Over Charged on 5 Hour Limit in Claude Code `bug` `area:cost`
- [#113550](https://github.com/anthropics/claude-code/issues/113550) [GitHub integration] Cloud Claude Code session can push but cannot create pull requests `bug` `area:claude-code-web` `platform:web` `github-integration`
- [#113549](https://github.com/anthropics/claude-code/issues/113549) [BUG] security-guidance: the self-refute pass gets only the first 8,000 characters of the diff and refutes findings in later files as pre-existing `bug` `has repro` `platform:macos` `area:security`
- [#113548](https://github.com/anthropics/claude-code/issues/113548) [Bug] Auto-update fails behind Cloudflare WARP (FedRAMP Gateway): downloads.claude.ai returns 403 `bug` `platform:macos` `area:installation` `area:networking`
- [#113546](https://github.com/anthropics/claude-code/issues/113546) [FEATURE] Channels: allow a plugin synced from claude.ai (@synced) to be a channel `enhancement` `platform:linux` `area:mcp` `area:plugins`
- [#113547](https://github.com/anthropics/claude-code/issues/113547) [FEATURE] Mods API: tell a plugin-run slash command apart from a typed one `enhancement` `platform:windows` `area:mcp` `area:plugins`
- [#113545](https://github.com/anthropics/claude-code/issues/113545) [FEATURE] Expose the effective auto-compact window (and trigger point) in hook input `enhancement` `area:hooks`
- [#113544](https://github.com/anthropics/claude-code/issues/113544) Terminal fullscreen: pin the submitted prompt to the top of the screen (equivalent of VS Code claudeCode.pinPrompt) `enhancement` `platform:macos` `area:tui` `area:plugins`
- [#113542](https://github.com/anthropics/claude-code/issues/113542) [BUG] VS Code: caret jumps to an earlier line when typing multi-line Arabic (RTL) text in the message box `bug` `has repro` `platform:macos` `area:ide`

#### 🔒 Closed Issues
- [#113328](https://github.com/anthropics/claude-code/issues/113328) [BUG] [VS Code] New chat opened in an editor tab renders blank; webview never connects and the session closes after 30s
- [#113425](https://github.com/anthropics/claude-code/issues/113425) [FEATURE] Cloud environment setup script runs before the private repo is cloned, so dependency installs can never be cached

### OpenAI Codex (`openai/codex`)

**Stars:** 137,116 · **Open issues:** 29,272 · **Last push:** <1h ago

On December 3, 2026, the OpenAI Codex released version rust-v0.173.0, introducing notable features such as customizable status lines that can align items in various ways and enhanced rendering for Terminal Markdown, including multiline labels on flowchart arrows. Additionally, rust-v0.175.0-alpha had multiple alpha releases, indicating ongoing development. Significant merged pull requests included the introduction of a request type for thread messages and enhancements to the Guardian classifier for improved tracking and correlation of failure reports. A particularly concerning new issue reported is a degradation in model quality, where reasoning performance does not align with expected capabilities, highlighting potential challenges in maintaining high standards.

#### 🚀 New Releases
- [rust-v0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0) 0.173.0
- [rust-v0.175.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.9) 0.175.0-alpha.9
- [rust-v0.175.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.8) 0.175.0-alpha.8
- [rust-v0.175.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.7) 0.175.0-alpha.7
- [rust-v0.175.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.6) 0.175.0-alpha.6
- [rust-v0.175.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.5) 0.175.0-alpha.5
- [rust-v0.175.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.4) 0.175.0-alpha.4
- [rust-v0.175.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.3) 0.175.0-alpha.3
- [rust-v0.175.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.2) 0.175.0-alpha.2
- [rust-v0.175.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.1) 0.175.0-alpha.1

#### ✅ Merged PRs
- [#65299](https://github.com/openai/codex/pull/65299) Rebuild Guardian classifier history when the transcript profile changes
- [#65297](https://github.com/openai/codex/pull/65297) Introduce a request type for enqueueing thread messages
- [#65287](https://github.com/openai/codex/pull/65287) Enforce session ownership in V1 multi-agent tools
- [#65276](https://github.com/openai/codex/pull/65276) Correlate Guardian failure reports with review and response IDs
- [#65262](https://github.com/openai/codex/pull/65262) Freeze the clock in permission and skill history tests
- [#65254](https://github.com/openai/codex/pull/65254) Continue MCP callback traces into Guardian reviews
- [#65244](https://github.com/openai/codex/pull/65244) Use reported token usage for Guardian v2 soft resets
- [#65241](https://github.com/openai/codex/pull/65241) Prefetch Git attribution policy when a thread starts
- [#65238](https://github.com/openai/codex/pull/65238) Refresh TUI colors on terminal theme changes and focus regain
- [#65237](https://github.com/openai/codex/pull/65237) Resolve approval reviewers from destination thread settings
- [#65236](https://github.com/openai/codex/pull/65236) Default eligible OpenAI sessions to automatic approval review
- [#65234](https://github.com/openai/codex/pull/65234) Decouple local provider setup from `codex-core`
- [#65223](https://github.com/openai/codex/pull/65223) Describe exec-only tools in mixed Code Mode
- [#65221](https://github.com/openai/codex/pull/65221) Refresh TUI terminal colors after returning from an external editor
- [#65218](https://github.com/openai/codex/pull/65218) Support model-facing IDs in environment context
- [#65216](https://github.com/openai/codex/pull/65216) Add a configurable maximum width for TUI conversations
- [#65212](https://github.com/openai/codex/pull/65212) Add WebSocket fallback for OAuth SSH tunnels
- [#65211](https://github.com/openai/codex/pull/65211) Show staged changes in `/diff`
- [#65200](https://github.com/openai/codex/pull/65200) Require a client ID for config server OAuth discovery
- [#65193](https://github.com/openai/codex/pull/65193) Expose gateway spend in app-server account rate limits
- [#65190](https://github.com/openai/codex/pull/65190) Validate thread identity across TUI backends
- [#65188](https://github.com/openai/codex/pull/65188) Extend OAuth configuration for managed gateways
- [#65186](https://github.com/openai/codex/pull/65186) Add Cloud voice signaling and protect realtime diagnostics
- [#65185](https://github.com/openai/codex/pull/65185) Enable Responses Lite for Amazon Bedrock Runtime profiles
- [#65184](https://github.com/openai/codex/pull/65184) Inherit bundled tool capabilities on Amazon Bedrock
- [#65183](https://github.com/openai/codex/pull/65183) Send the installation ID header on authenticated Responses requests
- [#65176](https://github.com/openai/codex/pull/65176) Support Unicode characters in TUI keybindings
- [#65173](https://github.com/openai/codex/pull/65173) Remove the `codex cloud` and `codex apply` commands
- [#65168](https://github.com/openai/codex/pull/65168) Add monthly spend reads for custom model providers
- [#65167](https://github.com/openai/codex/pull/65167) Stream provisional text from `thread/sample`
- [#65164](https://github.com/openai/codex/pull/65164) Filter hosted TUI thread discovery by originator
- [#65162](https://github.com/openai/codex/pull/65162) Fix TUI Ctrl+C and Ctrl+D on non-ASCII keyboard layouts
- [#65159](https://github.com/openai/codex/pull/65159) Handle delayed terminal color replies without swallowing TUI input
- [#65158](https://github.com/openai/codex/pull/65158) Refresh workspace Git status before sending WebSocket turn frames
- [#65157](https://github.com/openai/codex/pull/65157) Reuse discovered OAuth for managed gateway inference
- [#65156](https://github.com/openai/codex/pull/65156) Reuse the transcript overlay's interaction check for its browsing footer
- [#65154](https://github.com/openai/codex/pull/65154) Scope TUI reconnect recovery to the affected backend
- [#65146](https://github.com/openai/codex/pull/65146) Preserve deferred tool declarations in prediction forks
- [#65145](https://github.com/openai/codex/pull/65145) Surface TLS failures during workload identity sign-in
- [#65142](https://github.com/openai/codex/pull/65142) Report workload identity authentication in `codex doctor`
- [#65140](https://github.com/openai/codex/pull/65140) Add session-scoped aliases for registered environment IDs
- [#65135](https://github.com/openai/codex/pull/65135) Standardize response request IDs across Codex clients
- [#65134](https://github.com/openai/codex/pull/65134) Centralize CLI config flag expansion
- [#65130](https://github.com/openai/codex/pull/65130) List account skills and Cloud-compatible plugin installations
- [#65128](https://github.com/openai/codex/pull/65128) Preserve active input context order during compaction
- [#65127](https://github.com/openai/codex/pull/65127) Avoid stale GitHub release asset redirects
- [#65126](https://github.com/openai/codex/pull/65126) Show task-opening progress inline in the Codex TUI
- [#65123](https://github.com/openai/codex/pull/65123) Measure model catalog lookups and HTTP GET attempts
- [#65120](https://github.com/openai/codex/pull/65120) Record why MCP runtimes refresh
- [#65119](https://github.com/openai/codex/pull/65119) Require a local runtime for MCP HTTP headers helpers

#### 🐛 New Issues
- [#65271](https://github.com/openai/codex/issues/65271) gpt-6.2-sol not available in Codex CLI local catalog `bug` `auth` `CLI` 💬2
- [#65291](https://github.com/openai/codex/issues/65291) Codex model quality degradation: reasoning performance does not match selected reasoning effort or expected model capability `bug` `model-behavior` 💬1
- [#65281](https://github.com/openai/codex/issues/65281) [Feature Request] Visual multi-agent R&D teams with persistent roles, project ownership, and memory `enhancement` `app` `subagent` `memory` 💬1
- [#65286](https://github.com/openai/codex/issues/65286) New App Server chats can appear under the wrong desktop project when projects share a folder `bug` `app` `app-server` 💬1
- [#65285](https://github.com/openai/codex/issues/65285) The model responds very slowly or disconnects completely. `bug` `CLI` `connectivity` `performance` 💬1
- [#65284](https://github.com/openai/codex/issues/65284) [ChatGPT / Remote MCP] Safety-check rejection of synthetic Python unit-test workflow lacks diagnostic reference `bug` `mcp` `safety-check` 💬1
- [#65282](https://github.com/openai/codex/issues/65282) Windows Codex Desktop: repeated capacity errors with 373-second retry delay `bug` `windows-os` `rate-limits` `app` 💬1
- [#65280](https://github.com/openai/codex/issues/65280) [macOS][Dots] Computer Use unavailable again on connected Mac; reselecting and a fresh Dot task don’t recover it `bug` `app` `computer-use` `dots` 💬1
- [#65278](https://github.com/openai/codex/issues/65278) Codex desktop: five-hour meter rose from 0% to 99% in five minutes after reset `bug` `rate-limits` `app` 💬1
- [#65269](https://github.com/openai/codex/issues/65269) [Windows][VS Code] Local commands hang with unelevated sandbox; desktop app works; MXC Git exits with STATUS_INVALID_HANDLE `bug` `windows-os` `extension` `sandbox` 💬1
- [#65290](https://github.com/openai/codex/issues/65290) Local Codex sessions are hidden after merging Personal workspace into Business workspace `bug` `auth` `CLI` `session`
- [#65288](https://github.com/openai/codex/issues/65288) too slow codex, help me, l want using CODEX!! `bug` `CLI` `performance`
- [#65289](https://github.com/openai/codex/issues/65289) VS Code extension: restore the status-bar usage indicator
- [#65131](https://github.com/openai/codex/issues/65131) ChatGPT and Codex Both Refuse to Assist with Validating Thread Safety in PyMuPDF Application due to "CyberSecurity" Concerns `bug` `model-behavior` `safety-check`
- [#65283](https://github.com/openai/codex/issues/65283) [Windows Desktop] Codex app-server grows to 150 GiB private commit and freezes Windows `bug` `windows-os` `app` `app-server`
- [#65279](https://github.com/openai/codex/issues/65279) app-server SIGHUP drain exits 0 before delivering turn/completed over Unix WebSocket `bug` `CLI` `connectivity` `app-server`
- [#65277](https://github.com/openai/codex/issues/65277) Codex desktop: Command-K initial chat list excludes recent chats in custom sidebar sections `bug` `app` `session`
- [#65275](https://github.com/openai/codex/issues/65275) [ChatGPT Desktop] Wrong cyber refusals while working on the cycle-collector of Mozilla Firefox `bug` `model-behavior` `safety-check`
- [#65273](https://github.com/openai/codex/issues/65273) [Windows Codex App] Request for bundled Python runtime build provenance and PDB symbols `enhancement` `windows-os` `app`
- [#65272](https://github.com/openai/codex/issues/65272) [BUG] The message shown when the reasoning is collapsed is the first answer of the model, not its final answer (ONLY when a Stop hook is triggered) `bug` `app` `hooks`
- [#65270](https://github.com/openai/codex/issues/65270) IDE connector OAuth adds encoded windowId suffix to registered MCP redirect URI `bug` `extension` `auth` `mcp`
- [#65268](https://github.com/openai/codex/issues/65268) Issue with DOT `bug` `app` `dots`

#### 🔒 Closed Issues
- [#63418](https://github.com/openai/codex/issues/63418) TUI: physical Escape does not close File path side pane, but clicking the esc hint does
- [#35599](https://github.com/openai/codex/issues/35599) Ctrl+C and Ctrl+D are not recognized with a Cyrillic layout under Kitty keyboard enhancement
- [#55688](https://github.com/openai/codex/issues/55688) Ctrl+C and other Ctrl shortcuts don't work on Windows with a non-Latin keyboard layout
- [#30989](https://github.com/openai/codex/issues/30989) Codex CLI does not recognize Shift+Enter modifyOtherKeys sequence inside GNU screen
- [#44786](https://github.com/openai/codex/issues/44786) Alt+] wedges keyboard input in legacy terminals: unterminated OSC in pinned crossterm
- [#65271](https://github.com/openai/codex/issues/65271) gpt-6.2-sol not available in Codex CLI local catalog
- [#61479](https://github.com/openai/codex/issues/61479) Linux TUI can stop reading stdin after 1,024 bytes (crossterm lost edge-triggered readiness)
- [#64485](https://github.com/openai/codex/issues/64485) TUI: focus-in between mouse press and release cancels sidebar tab clicks

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,521 · **Open issues:** 791 · **Last push:** <1h ago

On December 3, 2026, Gemini CLI released version v0.73.0-preview.2, which includes a fix to quote the IDE CLI command path on Windows for cmd.exe and a version bump to v0.73.0-nightly. Additionally, the v0.73.0-nightly.20261202.ge98c23e8a release introduced consistent support for the GOOGLE_CLOUD_PROJECT_ID fallback and implemented session closing capabilities in the ACP module. Significant merged changes include adding a time limit to web searches and ensuring retries stop on abort, along with a cherry-pick to create version v0.72.0-preview.1. No new issues were reported today, indicating a smooth operational day for the team.

#### 🚀 New Releases
- [v0.73.0-preview.2](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-preview.2) Release v0.73.0-preview.2
- [v0.73.0-nightly.20261202.ge98c23e8a](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261202.ge98c23e8a) Release v0.73.0-nightly.20261202.ge98c23e8a
- [v0.72.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0) Release v0.72.0
- [v0.72.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0-preview.1) Release v0.72.0-preview.1

#### ✅ Merged PRs
- [#30415](https://github.com/google-gemini/gemini-cli/pull/30415) fix(core): add a time limit to web search and stop retries on abort
- [#30568](https://github.com/google-gemini/gemini-cli/pull/30568) fix(acp): implement session/close and advertise capability
- [#30565](https://github.com/google-gemini/gemini-cli/pull/30565) fix(patch): cherry-pick 14459de to release/v0.72.0-preview.0-pr-30390 to patch version v0.72.0-preview.0 and create version 0.72.0-preview.1

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,494 · **Open issues:** 2,177 · **Last push:** 5h ago

On December 2, 2026, GitHub Copilot CLI released version 1.0.119, introducing the "Change session directory" tool in Settings to allow mid-session adjustments without reloading project configuration, and adding automatic resumption of saved local sessions in terminals that support the Program Resume Protocol (OSC 7577). The update also improved plugin management by accurately reporting changes and preventing unnecessary reinstalls of unchanged plugins. Significant fixes included resolving issues with shell commands that begin with `cd` and ensuring that prompts are not silently lost during session resets. Among the new issues reported, #5640 stands out, highlighting that `session/new` fails to return when an extension requires launch approval, potentially impacting user workflows.

#### 🚀 New Releases
- [v1.0.119](https://github.com/github/copilot-cli/releases/tag/v1.0.119) 1.0.119
- [v1.0.119-4](https://github.com/github/copilot-cli/releases/tag/v1.0.119-4) 1.0.119-4
- [v1.0.119-3](https://github.com/github/copilot-cli/releases/tag/v1.0.119-3) 1.0.119-3
- [v1.0.119-2](https://github.com/github/copilot-cli/releases/tag/v1.0.119-2) 1.0.119-2
- [v1.0.119-1](https://github.com/github/copilot-cli/releases/tag/v1.0.119-1) 1.0.119-1
- [v1.0.119-0](https://github.com/github/copilot-cli/releases/tag/v1.0.119-0) 1.0.119-0

#### 🐛 New Issues
- [#5640](https://github.com/github/copilot-cli/issues/5640) ACP: `session/new` never returns when an extension needs launch approval at session start 💬1
- [#5642](https://github.com/github/copilot-cli/issues/5642) Support managed configuration for OTLP metric temporality (delta) in managed settings `triage`
- [#5637](https://github.com/github/copilot-cli/issues/5637) Support the Program Resume Protocol (OSC 7577) so terminals can restore conversations after a restart `triage`
- [#5645](https://github.com/github/copilot-cli/issues/5645) Plan mode blocks read-only investigation that needs scratch space, so planning is impossible for tasks that depend on inspecting an artifact `triage`
- [#5644](https://github.com/github/copilot-cli/issues/5644) Commands authorisation are false. `triage`
- [#5643](https://github.com/github/copilot-cli/issues/5643) Rendering inlineImages in terminal with Kitty graphics is broken `triage`
- [#5641](https://github.com/github/copilot-cli/issues/5641) Thought for Ns timeline line repeatedly collapses and expands `triage`
- [#5632](https://github.com/github/copilot-cli/issues/5632) Google Workspace MCP: no way to provide a confidential OAuth client secret ("client_secret is missing" after #4606 fix) `area:mcp`
- [#5639](https://github.com/github/copilot-cli/issues/5639) Managed setting to disable --plugin-dir (or restrict it to approved paths) `triage`
- [#5638](https://github.com/github/copilot-cli/issues/5638) New Timeline expansion option "groups" is also expanding single tool calls `triage`
- [#5636](https://github.com/github/copilot-cli/issues/5636) Remote MCP (OAuth): connection is closed at access-token expiry because list-change subscription recovery gives up before the token refresh completes `triage`
- [#5635](https://github.com/github/copilot-cli/issues/5635) Allow approving a user extension's launch for all directories `area:permissions` `area:plugins`
- [#5633](https://github.com/github/copilot-cli/issues/5633) Invoking shell with ! - Copilot's CLI strips out "\" for multi-line commands `area:input-keyboard`
- [#5631](https://github.com/github/copilot-cli/issues/5631) Copilot app: "Allow for session" on a policy-managed write is refused silently and the agent hangs forever `area:permissions` `area:enterprise`

#### 🔒 Closed Issues
- [#5627](https://github.com/github/copilot-cli/issues/5627) Bundled copilot-runtime: HTTP MCP initialization does not recover after macOS VPN split-DNS reconnect
- [#2631](https://github.com/github/copilot-cli/issues/2631) Not asking for approval in plan mode
- [#5640](https://github.com/github/copilot-cli/issues/5640) ACP: `session/new` never returns when an extension needs launch approval at session start
- [#5557](https://github.com/github/copilot-cli/issues/5557) Interactive mode fails on invalid MCP output schema while noninteractive mode succeeds; blocks all turns

### OpenCode (`anomalyco/opencode`)

**Stars:** 230,631 · **Open issues:** 4,201 · **Last push:** <1h ago

On December 3, 2026, OpenCode saw several significant updates with the merging of multiple pull requests. Key features included a redesign of the theme picker now featuring swatches and live previews, as well as added navigation capabilities allowing users to navigate to sessions by ID directly from the command palette. Important fixes addressed issues with remote image path validation and improved detection of sensitive words in content-policy rejections. However, the day was not without challenges as a critical new issue emerged concerning the potential loss of over 200 GB of data due to a recursive deletion bug on Windows.

#### ✅ Merged PRs
- [#67585](https://github.com/anomalyco/opencode/pull/67585) fix(ai): treat sensitive_words_detected as a content-policy rejection
- [#67632](https://github.com/anomalyco/opencode/pull/67632) fix(core,server): harden remote image paths, join bounds, DO migrations, and sandbox rules
- [#67785](https://github.com/anomalyco/opencode/pull/67785) feat(data): share cards for benchmarks and model speed
- [#67779](https://github.com/anomalyco/opencode/pull/67779) feat: navigate to sessions by ID from the command palette
- [#67800](https://github.com/anomalyco/opencode/pull/67800) feat(gui-plugins): show the folder path before the file name in the file viewer
- [#67725](https://github.com/anomalyco/opencode/pull/67725) fix(codemode): detect host work by shape so minified builds don't break Bun, fetch and agent()
- [#67793](https://github.com/anomalyco/opencode/pull/67793) feat(app): add the New navigation experiment
- [#66876](https://github.com/anomalyco/opencode/pull/66876) chore(ci): rename the Lab workspace package
- [#67789](https://github.com/anomalyco/opencode/pull/67789) test(app): expect the new open-in-window settings command in palette e2e
- [#67752](https://github.com/anomalyco/opencode/pull/67752) feat(app): redesign theme picker with swatches and live preview
- [#67784](https://github.com/anomalyco/opencode/pull/67784) fix(app): match the Home Automations icon size to the sidebar
- [#67754](https://github.com/anomalyco/opencode/pull/67754) feat(app): support paintable drag-to-toggle for model visibility
- [#67748](https://github.com/anomalyco/opencode/pull/67748) feat(app): add Regenerate title action across session menus

#### 🐛 New Issues
- [#67591](https://github.com/anomalyco/opencode/issues/67591) open code service status command not recoginized `triaging` `type/support` `area/service` `platform/windows` 💬12
- [#67586](https://github.com/anomalyco/opencode/issues/67586) [Windows][Critical Data Loss] Recursive Deletion Resulted in the Loss of 200+ GB of Personal and Project Data `pending close` `triaging` `type/bug` `area/core` 💬12
- [#67693](https://github.com/anomalyco/opencode/issues/67693) billing: "Free usage limit reached" for MiMo-V2.6-Flash Free in one session while another session with the same model works `type/bug` `area/core` `inference/free-tier` `version/v2` 💬6
- [#67726](https://github.com/anomalyco/opencode/issues/67726) opencode show:"Invalid Token Lab API key." when use AMD Token Lab `type/bug` `area/providers` `version/v2` `platform/windows` 💬6
- [#67809](https://github.com/anomalyco/opencode/issues/67809) app: Stop takes about a second to put the prompt back in the composer `type/bug` `area/desktop` `version/v2` `platform/macos` 💬5
- [#67720](https://github.com/anomalyco/opencode/issues/67720) cli: --server from a Windows client sends local cwd, Linux server rejects every request with "Path is not absolute" `pending close` `triaging` `type/bug` `area/cli` 💬4
- [#67819](https://github.com/anomalyco/opencode/issues/67819) android: add dictation language selector for non-English speech (Hungarian) `type/feature` `version/v2` `area/mobile` `platform/android` 💬3
- [#67820](https://github.com/anomalyco/opencode/issues/67820) fanout: children can re-invoke the fanout tool, creating an unbounded self-spawning session chain that survives restarts `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#67807](https://github.com/anomalyco/opencode/issues/67807) предложение `pending close` `triaging` `inference/free-tier` 💬2
- [#67798](https://github.com/anomalyco/opencode/issues/67798) [BUG]: Code Mode minified builds break Effect-returning host functions 💬2
- [#67792](https://github.com/anomalyco/opencode/issues/67792) Card payment problem (a kind of solution) `pending close` `triaging` `type/support` `inference/go` 💬2
- [#67787](https://github.com/anomalyco/opencode/issues/67787) [FEATURE]:Adaptive development workflow and improved session continuity – miniBMS real-world case study `type/feature` `area/core` 💬2
- [#67723](https://github.com/anomalyco/opencode/issues/67723) Merge pull request #2 from Basheer-io/improve/lightweight-builds `triaging` `type/bug` `area/tui` `version/v2` 💬2
- [#67719](https://github.com/anomalyco/opencode/issues/67719) desktop: session is interrupted but the subagents panel still listing pending and in progress `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#67732](https://github.com/anomalyco/opencode/issues/67732) [FEATURE]: Filter session lists by metadata before pagination `type/feature` `area/sdk-api` `version/v2` 💬2
- [#67818](https://github.com/anomalyco/opencode/issues/67818) plugins: session.generate ignores session retry hooks `status/repro-simulated` 💬1
- [#67810](https://github.com/anomalyco/opencode/issues/67810) core: two tests fail on macOS with the stock bash 3.2 `type/bug` `area/core` `version/v2` `platform/macos` 💬1
- [#67808](https://github.com/anomalyco/opencode/issues/67808) app: Escape stops a running session only while the composer has focus `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#67805](https://github.com/anomalyco/opencode/issues/67805) app: large diff line counts in Review ignore the app language `type/bug` `status/repro-plausible` `area/web` `version/v2` 💬1
- [#67804](https://github.com/anomalyco/opencode/issues/67804) [FEATURE]: show per-session change counts (+added / −removed lines, files changed) in the Desktop sidebar `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#67803](https://github.com/anomalyco/opencode/issues/67803) desktop: built-in browser shares history, cookies and sign-ins across all sessions and projects `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#67794](https://github.com/anomalyco/opencode/issues/67794) [FEATURE]: Let desktop users hide or compact the top bars in small windows `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#67788](https://github.com/anomalyco/opencode/issues/67788) Command palette e2e tests fail after Open settings in new window was added `status/repro-simulated` 💬1
- [#67786](https://github.com/anomalyco/opencode/issues/67786) [FEATURE]: Let themes set the prompt cursor color `type/feature` `area/tui` `version/v2` 💬1
- [#67783](https://github.com/anomalyco/opencode/issues/67783) Home Automations icon is smaller than the sidebar's `status/repro-simulated` 💬1
- [#67782](https://github.com/anomalyco/opencode/issues/67782) Local Qwen 27B: Response still truncated after two output token limit continuations `type/support` `area/core` `version/v2` `platform/linux` 💬1
- [#67822](https://github.com/anomalyco/opencode/issues/67822) cli: uninstall leaves the installer's PATH line in the shell config
- [#67816](https://github.com/anomalyco/opencode/issues/67816) [BUG]: Share editor Save button changes width when you click it
- [#67813](https://github.com/anomalyco/opencode/issues/67813) Timezone of the reset time is invalid
- [#67812](https://github.com/anomalyco/opencode/issues/67812) desktop: side panel does not open for sessions created in older versions
- [#67802](https://github.com/anomalyco/opencode/issues/67802) اريد ادخل على حسابي الاخر لا اعلم كيف
- [#67801](https://github.com/anomalyco/opencode/issues/67801) Plugin contract changes fail silently: contract changes produce empty context, not errors
- [#67796](https://github.com/anomalyco/opencode/issues/67796) agent: fails to follow project workflow and clarify Git status
- [#67797](https://github.com/anomalyco/opencode/issues/67797) Code Mode execute progress is sent in full to every client: one long script loads all TUIs
- [#67790](https://github.com/anomalyco/opencode/issues/67790) tui: option to remove the assistant message indent so it lines up with the user message box

#### 🔒 Closed Issues
- [#52958](https://github.com/anomalyco/opencode/issues/52958) [Billing] OpenCode Go subscription: all payment methods declined from Italy (EU)
- [#67586](https://github.com/anomalyco/opencode/issues/67586) [Windows][Critical Data Loss] Recursive Deletion Resulted in the Loss of 200+ GB of Personal and Project Data
- [#52965](https://github.com/anomalyco/opencode/issues/52965) Duplicate MCP servers accumulate under one opencode process (5× mcp-reva, ~6GB RAM)
- [#67726](https://github.com/anomalyco/opencode/issues/67726) opencode show:"Invalid Token Lab API key." when use AMD Token Lab
- [#60051](https://github.com/anomalyco/opencode/issues/60051) Visibly selected Build/Plan mode or Reasoning level is not always what seems to be actually selected
- [#67720](https://github.com/anomalyco/opencode/issues/67720) cli: --server from a Windows client sends local cwd, Linux server rejects every request with "Path is not absolute"
- [#67798](https://github.com/anomalyco/opencode/issues/67798) [BUG]: Code Mode minified builds break Effect-returning host functions
- [#67787](https://github.com/anomalyco/opencode/issues/67787) [FEATURE]:Adaptive development workflow and improved session continuity – miniBMS real-world case study
- [#67723](https://github.com/anomalyco/opencode/issues/67723) Merge pull request #2 from Basheer-io/improve/lightweight-builds
- [#67719](https://github.com/anomalyco/opencode/issues/67719) desktop: session is interrupted but the subagents panel still listing pending and in progress
- [#67810](https://github.com/anomalyco/opencode/issues/67810) core: two tests fail on macOS with the stock bash 3.2
- [#67788](https://github.com/anomalyco/opencode/issues/67788) Command palette e2e tests fail after Open settings in new window was added
- [#67783](https://github.com/anomalyco/opencode/issues/67783) Home Automations icon is smaller than the sidebar's
- [#67782](https://github.com/anomalyco/opencode/issues/67782) Local Qwen 27B: Response still truncated after two output token limit continuations
- [#67796](https://github.com/anomalyco/opencode/issues/67796) agent: fails to follow project workflow and clarify Git status

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,094 · **Open issues:** 2,651 · **Last push:** <1h ago

On December 3, 2026, Qwen Code released sdk-typescript-v0.1.43 and CLI version v0.29.2, which includes a new read-only API for retrieving ordered names and descriptions of user-invocable Session Skills, alongside enhancements to support per-model thinking and context window defaults in web shell settings. Significant features merged today include the fix for running Turn dispatch leases on database time and improvements on external Runtime bindings across Broker replicas. Notably, a critical CI failure was reported in issue #18995 regarding markdown utilities, which may impact ongoing development. Other emerging issues include warnings related to SIMPLE_GIT_UNLISTED_CONFIG and concerns over the existence of the 'edit_file' tool.

#### 🚀 New Releases
- [sdk-typescript-v0.1.43](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.43) SDK TypeScript Release v0.1.43
- [v0.29.2](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2) Release v0.29.2
- [v0.29.2-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.2-preview.0) Release v0.29.2-preview.0
- [v0.29.1-nightly.20261201.f074366e](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.f074366e) Release v0.29.1-nightly.20261201.f074366e

#### ✅ Merged PRs
- [#18953](https://github.com/QwenLM/qwen-code/pull/18953) fix(managed-agent): Run Turn dispatch leases on database time
- [#16968](https://github.com/QwenLM/qwen-code/pull/16968) test(core): pin the CJK guard and word-like count in the Thai follow-up filter
- [#18786](https://github.com/QwenLM/qwen-code/pull/18786) feat(web-shell): list Agent Collaboration runs in the composer chip
- [#18981](https://github.com/QwenLM/qwen-code/pull/18981) fix(managed-agent): Adopt all external Runtime bindings across Broker replicas
- [#18748](https://github.com/QwenLM/qwen-code/pull/18748) fix(core): normalize side-query Gemini baseUrl and promote bare tool media
- [#18954](https://github.com/QwenLM/qwen-code/pull/18954) test: strengthen external extension lane coverage

#### 🐛 New Issues
- [#18995](https://github.com/QwenLM/qwen-code/issues/18995) Main CI failed: Qwen Code CI — src/ui/utils/markdown-utilities.test.ts > … > should not let a shorter ~~~~~ run close a ~~~ block (+4 more) `status/needs-triage` `type/bug` 💬6
- [#18938](https://github.com/QwenLM/qwen-code/issues/18938) fix(managed-agent): support cross-replica Broker adoption for external DEVELOPER_CAPABILITY_DIGEST and allow v2 neverInitialized delete on pre-warmed dedicated bindings `type/bug` `category/core` `scope/core` `area: managed` 💬4
- [#18970](https://github.com/QwenLM/qwen-code/issues/18970) bug(git): startup SIMPLE_GIT_UNLISTED_CONFIG warning for log.showSignature that Qwen injects itself `priority/P3` `type/bug` `category/core` `scope/git` 💬3
- [#18945](https://github.com/QwenLM/qwen-code/issues/18945) tracking(managed-agent): Remaining multi-replica state gaps with external Runtimes `type/bug` `scope/session-management` `scope/core` `managed-agent-server` 💬3
- [#18999](https://github.com/QwenLM/qwen-code/issues/18999) Agents keep trying to use non-existent tool 'edit_file' `priority/P2` `type/bug` `category/tools` `scope/file-operations` 💬2
- [#18998](https://github.com/QwenLM/qwen-code/issues/18998) Tracking: End-to-end CI pipeline speed, efficiency, and merge-gate optimization `priority/P2` `type/feature-request` `category/performance` `category/development` 💬2
- [#18985](https://github.com/QwenLM/qwen-code/issues/18985) Standalone auto-update: OSS mirror missing all releases after v0.28.4 (403 AccessDenied) `priority/P1` `type/bug` `category/development` `scope/ci-cd` 💬2
- [#18984](https://github.com/QwenLM/qwen-code/issues/18984) Deferred standalone update hangs: qwen-update.bat tasklist|find wait loop blocks when awaited PID is dead `priority/P2` `type/bug` `category/platform` `scope/installation` 💬2
- [#18943](https://github.com/QwenLM/qwen-code/issues/18943) feat(serve): list first-turn `create_sub_session` launches in the composer chip `priority/P2` `type/feature-request` `roadmap/multi-agent` `daemon` 💬2
- [#18961](https://github.com/QwenLM/qwen-code/issues/18961) docs: clarify when web_fetch returns Markdown without a second model call `type/documentation` `category/tools` `scope/web-search` 💬2
- [#18966](https://github.com/QwenLM/qwen-code/issues/18966) [Bug]: Mobile MCP enables PostHog telemetry when MOBILEMCP_ENABLE_TELEMETRY is 0 or false `priority/P2` `type/bug` `category/telemetry` `scope/mcp` 💬2
- [#18965](https://github.com/QwenLM/qwen-code/issues/18965) [Bug]: Harness startup telemetry ignores QWEN_USAGE_STATISTICS_ENABLED=false `priority/P1` `type/bug` `category/telemetry` `scope/data-privacy` 💬2
- [#18935](https://github.com/QwenLM/qwen-code/issues/18935) Allow activation of installed extensions across workspaces during pinned turns `priority/P2` `type/bug` `category/core` `scope/extensions` 💬2
- [#18937](https://github.com/QwenLM/qwen-code/issues/18937) Isolate workspace extension policy revisions and recover pre-admission write contention `priority/P3` `type/feature-request` `category/core` `scope/extensions` 💬2
- [#18982](https://github.com/QwenLM/qwen-code/issues/18982) fix(managed-agent): Keep Pull claims available during mixed-version Harness rollouts `status/needs-triage` `type/bug` 💬1
- [#18959](https://github.com/QwenLM/qwen-code/issues/18959) Main CI failed: Qwen Code CI — src/commands/autofix-pr/sync.test.ts > … > with --discard also returns submodules to the commits the PR recor… (+236 more) `status/needs-triage` `type/bug` 💬1
- [#18923](https://github.com/QwenLM/qwen-code/issues/18923) SDK Release Failed for v0.1.42 on 2026-12-02 💬1
- [#18949](https://github.com/QwenLM/qwen-code/issues/18949) Main CI failed: Qwen Code CI — src/serve/managed-runtime-bootstrap.process.test.ts > … > requires the exact original no-start v3 ACK before … (+31 more) `status/needs-triage` `type/bug` 💬1
- [#18944](https://github.com/QwenLM/qwen-code/issues/18944) Main CI failed: Qwen Code CI — src/config/path-freshness.test.ts [ src/config/path-freshness.test.ts ] (+248 more) `status/needs-triage` `type/bug` 💬1
- [#18946](https://github.com/QwenLM/qwen-code/issues/18946) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.extensions.test.ts > … > loads a mixed skills+hook package on the first Host… (+207 more) `status/needs-triage` `type/bug` 💬1
- [#18993](https://github.com/QwenLM/qwen-code/issues/18993) Main CI failed: E2E Tests — interactive/tui-agent-loop-parity.test.ts > … > 'a replayed call next to a fresh one' (+2 more) `status/needs-triage` `type/bug`
- [#18990](https://github.com/QwenLM/qwen-code/issues/18990) Main CI failed: E2E Tests — renderer-matrix.test.ts [ renderer-matrix.test.ts ] (+23 more) `status/needs-triage` `type/bug`
- [#18989](https://github.com/QwenLM/qwen-code/issues/18989) Main CI failed: Qwen Code CI — src/ui/hooks/useWorktreeSession.test.tsx [ src/ui/hooks/useWorktreeSession.test.tsx ] (+2 more) `status/needs-triage` `type/bug`
- [#18988](https://github.com/QwenLM/qwen-code/issues/18988) Main CI failed: Qwen Code CI — src/commands/review/revert-hunk.test.ts > … > a mistyped --diff exits 2 with the reason named — never the ref… (+1 more) `status/needs-triage` `type/bug`
- [#18987](https://github.com/QwenLM/qwen-code/issues/18987) Main CI failed: Qwen Code CI — src/commands/review/build-test.related.integration.test.ts > … > runs the importer of the changed file, acros… (+6 more) `status/needs-triage` `type/bug`
- [#18986](https://github.com/QwenLM/qwen-code/issues/18986) Main CI failed: E2E Tests — interactive/tui-memory-manager.test.ts > Memory A: all four toggles including confirmation, hot/cold Workspac… `status/needs-triage` `type/bug`
- [#18983](https://github.com/QwenLM/qwen-code/issues/18983) Update check times out at 5s although the registry is reachable (npm view startup exceeds the limit)

#### 🔒 Closed Issues
- [#18252](https://github.com/QwenLM/qwen-code/issues/18252) Main CI failed: E2E Tests — cli/cron-tools.test.ts > … > should have cron tools registered by default (+73 more)
- [#18288](https://github.com/QwenLM/qwen-code/issues/18288) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-02)
- [#18449](https://github.com/QwenLM/qwen-code/issues/18449) Main CI failed: Managed Agent loop verification — no test identified (latest: 2026-12-02)
- [#18696](https://github.com/QwenLM/qwen-code/issues/18696) deflake: packages/web-shell/client/e2e/generated-ui.retention.spec.ts › retains the actual App and Worker across virtual row unmounts @smoke
- [#18590](https://github.com/QwenLM/qwen-code/issues/18590) Main CI failed: E2E Tests — interactive/mods-band-claude-332.test.ts > A Claude Code 2.1.332 Mod in the ink terminal
- [#15697](https://github.com/QwenLM/qwen-code/issues/15697) ci(flaky): web-shell history-viewport 200-record smoke case burns its 120s budget after Scroll to bottom
- [#17791](https://github.com/QwenLM/qwen-code/issues/17791) web-shell activity E2E: priority order and unread-clear cases fail intermittently at file scope, pass in isolation
- [#18938](https://github.com/QwenLM/qwen-code/issues/18938) fix(managed-agent): support cross-replica Broker adoption for external DEVELOPER_CAPABILITY_DIGEST and allow v2 neverInitialized delete on pre-warmed dedicated bindings
- [#17666](https://github.com/QwenLM/qwen-code/issues/17666) Feature request: make the built-in image_gen tool work with Qwen subscription auth
- [#14248](https://github.com/QwenLM/qwen-code/issues/14248) Managed Agent: the Turn dispatch lease runs on the JVM clock, so a node whose clock runs ahead takes over live Turns
- [#18732](https://github.com/QwenLM/qwen-code/issues/18732) Gemini transport normalization does not cover side queries and bare Part tool media
- [#13671](https://github.com/QwenLM/qwen-code/issues/13671) Deferred review findings from PR #13621: feat(managed-agent): add opt-in production replay-floor advancement for Session
- [#17481](https://github.com/QwenLM/qwen-code/issues/17481) test(web-shell): rationale comment and narrowing assertion for the large-file smoke test
- [#18935](https://github.com/QwenLM/qwen-code/issues/18935) Allow activation of installed extensions across workspaces during pinned turns
- [#18959](https://github.com/QwenLM/qwen-code/issues/18959) Main CI failed: Qwen Code CI — src/commands/autofix-pr/sync.test.ts > … > with --discard also returns submodules to the commits the PR recor… (+236 more)
- [#18923](https://github.com/QwenLM/qwen-code/issues/18923) SDK Release Failed for v0.1.42 on 2026-12-02
- [#18949](https://github.com/QwenLM/qwen-code/issues/18949) Main CI failed: Qwen Code CI — src/serve/managed-runtime-bootstrap.process.test.ts > … > requires the exact original no-start v3 ACK before … (+31 more)
- [#18944](https://github.com/QwenLM/qwen-code/issues/18944) Main CI failed: Qwen Code CI — src/config/path-freshness.test.ts [ src/config/path-freshness.test.ts ] (+248 more)
- [#18946](https://github.com/QwenLM/qwen-code/issues/18946) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.extensions.test.ts > … > loads a mixed skills+hook package on the first Host… (+207 more)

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

**Stars:** 395,572 · **Open issues:** 9,658 · **Last push:** <1h ago

On December 3, 2026, OpenClaw released version 2026.12.1, which includes 3,466 commits and improvements such as better handling of gateway restarts and enhancements to chat history readability. Additionally, a beta version, 2026.12.1-beta.4, was also published, focusing on ensuring message queues remain intact during restarts and preventing oversized messages from disrupting chat history. Among the significant merged pull requests, notable fixes include improvements to the UI for slow config loads and enhancements to agent routing and user feedback mechanisms. However, the day also saw the emergence of a concerning bug (#210701) relating to a WhatsApp connection issue where new direct messages do not reach the adapter on version 2026.9.5, drawing attention from the community.

#### 🚀 New Releases
- [v2026.12.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1) openclaw 2026.12.1
- [v2026.12.1-beta.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.4) openclaw 2026.12.1-beta.4

#### ✅ Merged PRs
- [#210794](https://github.com/openclaw/openclaw/pull/210794) fix(ui): keep slow config loads from failing the cloud worker pool save test
- [#206886](https://github.com/openclaw/openclaw/pull/206886) fix(plugins): classify matching local archive installs as origin-path
- [#210684](https://github.com/openclaw/openclaw/pull/210684) fix: wait for the measured chat end in refresh tests
- [#210410](https://github.com/openclaw/openclaw/pull/210410) fix: show Other when dragging the last pinned chat
- [#210819](https://github.com/openclaw/openclaw/pull/210819) fix(agents): show the requested route in fallback failure cards (2026.12.2)
- [#210362](https://github.com/openclaw/openclaw/pull/210362) fix(macos): stop the Quick Chat test from pressing the wrong reset button
- [#210916](https://github.com/openclaw/openclaw/pull/210916) fix: warn when a detected LM Studio model needs more context for chat
- [#198092](https://github.com/openclaw/openclaw/pull/198092) fix(auto-reply): explicitly separate recent history from the current request
- [#210878](https://github.com/openclaw/openclaw/pull/210878) chore(models): capture Claude and Gemini CLI preparation baselines
- [#210912](https://github.com/openclaw/openclaw/pull/210912) fix(macOS): don't open the Git installer when the dashboard opens
- [#210661](https://github.com/openclaw/openclaw/pull/210661) fix: show when chat search finds nothing during a reply
- [#190359](https://github.com/openclaw/openclaw/pull/190359) fix(agents): run shell snapshot capture under the agent exec cgroup
- [#210499](https://github.com/openclaw/openclaw/pull/210499) fix: preserve Markdown characters in quoted chat selections
- [#210630](https://github.com/openclaw/openclaw/pull/210630) fix(qa): recognize pending Gateway restart checkpoints in both runtimes
- [#210590](https://github.com/openclaw/openclaw/pull/210590) fix: send Telegram formatting checks to the observed group
- [#210583](https://github.com/openclaw/openclaw/pull/210583) fix: let /model switch chat to a discovered native model
- [#210507](https://github.com/openclaw/openclaw/pull/210507) fix(test): let the live image sweep exercise fal FLUX edits
- [#210506](https://github.com/openclaw/openclaw/pull/210506) fix(test): make the live Responses recovery receipt easier to quote
- [#210408](https://github.com/openclaw/openclaw/pull/210408) fix(wear): resend or edit a message when delivery is uncertain
- [#210703](https://github.com/openclaw/openclaw/pull/210703) fix(ci): keep Discord out of the DuckDuckGo upgrade repair test
- [#210578](https://github.com/openclaw/openclaw/pull/210578) fix: use the native agent when its model is the chat default
- [#209515](https://github.com/openclaw/openclaw/pull/209515) fix(cli-runner): skill usage is not recorded for native Read of SKILL.md
- [#204672](https://github.com/openclaw/openclaw/pull/204672) fix(secrets): retry transient file provider read timeouts at startup
- [#210323](https://github.com/openclaw/openclaw/pull/210323) fix(macos): isolate accessibility reads in the onboarding test
- [#210839](https://github.com/openclaw/openclaw/pull/210839) chore(apple): remove unused session code flagged by Periphery
- [#210321](https://github.com/openclaw/openclaw/pull/210321) fix(anthropic): discover Claude Desktop sessions on Windows
- [#210540](https://github.com/openclaw/openclaw/pull/210540) fix(macos): let the named-profile chat test reopen the Thread menu
- [#210518](https://github.com/openclaw/openclaw/pull/210518) fix(sessions): keep unfinished GitHub publications active during maintenance
- [#210267](https://github.com/openclaw/openclaw/pull/210267) fix: return from `openclaw agent` after a claude-cli yield
- [#210538](https://github.com/openclaw/openclaw/pull/210538) fix(whatsapp): quote only the image when a batched reply splits its caption
- [#210889](https://github.com/openclaw/openclaw/pull/210889) docs(google): pull the Google AI Ultra plan pages for now
- [#210601](https://github.com/openclaw/openclaw/pull/210601) fix: make installed plugin reload tests work in symlinked directories
- [#210491](https://github.com/openclaw/openclaw/pull/210491) fix(cli): keep plugin load errors on one line in plugins doctor
- [#210815](https://github.com/openclaw/openclaw/pull/210815) fix(ios): keep the pending reply close to the chat composer
- [#210694](https://github.com/openclaw/openclaw/pull/210694) fix(slack): keep the bot’s opening message in long threads
- [#210840](https://github.com/openclaw/openclaw/pull/210840) fix(ios): reveal the next child chat on the first Show more tap
- [#210470](https://github.com/openclaw/openclaw/pull/210470) fix(qa): measure token efficiency with configured runtimes
- [#208840](https://github.com/openclaw/openclaw/pull/208840) fix(memory): backfill restored session messages only once
- [#210727](https://github.com/openclaw/openclaw/pull/210727) fix: prevent paid Gemini retries when the auth order is plan-only
- [#210564](https://github.com/openclaw/openclaw/pull/210564) fix(macos): ask for Local Network and notifications only when they are needed
- [#210807](https://github.com/openclaw/openclaw/pull/210807) fix: show which rate-limited account can retry first
- [#210813](https://github.com/openclaw/openclaw/pull/210813) test(update): keep the formerly-bundled Doctor proof logs in the docker-seed artifact
- [#210848](https://github.com/openclaw/openclaw/pull/210848) fix: keep AWS Linux builds off undersized CrabBox leases
- [#210334](https://github.com/openclaw/openclaw/pull/210334) improve(ui): show saved session tool choices in the composer
- [#210687](https://github.com/openclaw/openclaw/pull/210687) feat(ios): share documents and suggest agent conversations on iPhone
- [#210624](https://github.com/openclaw/openclaw/pull/210624) fix(tui): keep follow-up drafts during a session reset
- [#210565](https://github.com/openclaw/openclaw/pull/210565) fix(macos): tell a missing Claude Code login from an expired one and open its sign-in
- [#210585](https://github.com/openclaw/openclaw/pull/210585) fix: stop showing settled worker workspaces as reconciling
- [#188479](https://github.com/openclaw/openclaw/pull/188479) improve(update): reduce POSIX package backup cleanup overhead
- [#210865](https://github.com/openclaw/openclaw/pull/210865) chore(ui): refresh control ui locales
- [#210555](https://github.com/openclaw/openclaw/pull/210555) fix(ci): clear lint errors in the Gateway CPU benchmark fixture
- [#210166](https://github.com/openclaw/openclaw/pull/210166) fix: show saved MCP sign-ins in Settings
- [#210747](https://github.com/openclaw/openclaw/pull/210747) fix: check both updater version stamps in Doctor recovery tests
- [#210851](https://github.com/openclaw/openclaw/pull/210851) feat(acpx): select Google Antigravity models in native chat (2026.12.2)
- [#210414](https://github.com/openclaw/openclaw/pull/210414) fix: recover ACP replies after a second Gateway disconnect
- [#209657](https://github.com/openclaw/openclaw/pull/209657) fix(qa): strengthen quota reset lock and QA Lab verdict fixtures
- [#209609](https://github.com/openclaw/openclaw/pull/209609) fix: shorten PostgreSQL Gateway restarts without extending cron deadlines
- [#209597](https://github.com/openclaw/openclaw/pull/209597) fix(doctor): report missing bundled plugin install paths
- [#209691](https://github.com/openclaw/openclaw/pull/209691) feat(skills): lint an agent’s installed skill references
- [#210581](https://github.com/openclaw/openclaw/pull/210581) fix: show how to upgrade an older agent database in Doctor
- [#210644](https://github.com/openclaw/openclaw/pull/210644) fix: keep first-turn facts when a chat checkpoint cannot fit recent messages
- [#210335](https://github.com/openclaw/openclaw/pull/210335) improve(ci): share one WebKit install across hourly Control UI tests
- [#210186](https://github.com/openclaw/openclaw/pull/210186) fix(ci): shorten the slowest PostgreSQL conformance shard
- [#209839](https://github.com/openclaw/openclaw/pull/209839) fix(discord): keep bot replies on the standalone mention
- [#210493](https://github.com/openclaw/openclaw/pull/210493) fix: match the Sessions page title request in UI checks
- [#210536](https://github.com/openclaw/openclaw/pull/210536) fix: keep queued Discord voice replies audible
- [#209572](https://github.com/openclaw/openclaw/pull/209572) fix: choose native dropdown options in the remote Browser panel
- [#210492](https://github.com/openclaw/openclaw/pull/210492) fix(discord): quote the last message in queued reply batches
- [#210845](https://github.com/openclaw/openclaw/pull/210845) fix(ios): let short iPhone simulators finish pairing
- [#210704](https://github.com/openclaw/openclaw/pull/210704) fix(ios): apply branded fonts directly to session row controls
- [#210342](https://github.com/openclaw/openclaw/pull/210342) fix: recover complete queued ACP replies in long sessions
- [#210771](https://github.com/openclaw/openclaw/pull/210771) improve: reduce Gateway overhead for small session appends
- [#210853](https://github.com/openclaw/openclaw/pull/210853) chore(ui): refresh control ui locales
- [#208849](https://github.com/openclaw/openclaw/pull/208849) fix(knowledge): distinguish new saves from redelivered tool calls
- [#210788](https://github.com/openclaw/openclaw/pull/210788) fix: unblock Gateway settle-turnover tests when child results arrive separately
- [#210018](https://github.com/openclaw/openclaw/pull/210018) fix: keep rejected Claude drafts out of chat history
- [#210593](https://github.com/openclaw/openclaw/pull/210593) chore(release): close out 2026.12.1 on main
- [#210621](https://github.com/openclaw/openclaw/pull/210621) fix(ios): send large videos from Photos when a compressed copy fits
- [#210817](https://github.com/openclaw/openclaw/pull/210817) test(ci): retain npm lookup output for release survivor failures
- [#210392](https://github.com/openclaw/openclaw/pull/210392) fix: load teammate photos as you scroll the assignment menu
- [#210812](https://github.com/openclaw/openclaw/pull/210812) fix(ios): remove the subagent wait line from the chat transcript
- [#210842](https://github.com/openclaw/openclaw/pull/210842) test(ios): ignore users.self in chat subscription assertions
- [#210354](https://github.com/openclaw/openclaw/pull/210354) fix(fal): honor WAV requests for MiniMax Music 2.6
- [#210721](https://github.com/openclaw/openclaw/pull/210721) fix: clarify what happens to shared workspaces when deleting an agent
- [#210649](https://github.com/openclaw/openclaw/pull/210649) feat(ios): follow the active chat from the Dynamic Island and Lock Screen
- [#210614](https://github.com/openclaw/openclaw/pull/210614) fix: keep edited automations on time after a failed run
- [#205647](https://github.com/openclaw/openclaw/pull/205647) fix: report the default deep research runtime accurately
- [#210717](https://github.com/openclaw/openclaw/pull/210717) fix: keep the first local placement in session descriptions
- [#210833](https://github.com/openclaw/openclaw/pull/210833) fix: let every terminal sign-in finish by pasting the browser's address (2026.12.2)
- [#210594](https://github.com/openclaw/openclaw/pull/210594) feat(ios): browse linked pull requests without leaving the chat sheet
- [#210834](https://github.com/openclaw/openclaw/pull/210834) test(gateway): cover a provider sign-in's kept terminal result through models.authLogin (2026.12.2)
- [#210607](https://github.com/openclaw/openclaw/pull/210607) feat(ios): show the provider logo beside subagent model names
- [#210187](https://github.com/openclaw/openclaw/pull/210187) fix: keep Skill Workshop reviews when a later reply changes
- [#210669](https://github.com/openclaw/openclaw/pull/210669) fix(ios): make the sidebar agent name and session title larger at small text sizes
- [#210675](https://github.com/openclaw/openclaw/pull/210675) improve(ios): make plugins and skills easier to identify and manage
- [#210639](https://github.com/openclaw/openclaw/pull/210639) fix(macos): keep the skip link hidden until the first Tab
- [#210808](https://github.com/openclaw/openclaw/pull/210808) fix(google): price Gemini 4 Neon and Carbon at Gemini API key rates (2026.12.2)
- [#210753](https://github.com/openclaw/openclaw/pull/210753) fix(ci): remove stale iOS approval and suggestion event exceptions
- [#210562](https://github.com/openclaw/openclaw/pull/210562) fix(macos): stop listing this Mac in setup's Nearby list
- [#210561](https://github.com/openclaw/openclaw/pull/210561) fix(macos): stop showing process IDs and install paths during setup
- [#210645](https://github.com/openclaw/openclaw/pull/210645) fix(gateway): show only the caption on imported Claude CLI image messages
- [#210632](https://github.com/openclaw/openclaw/pull/210632) fix: keep pending messages when a steering target stops
- [#210566](https://github.com/openclaw/openclaw/pull/210566) fix(gateway): let agents read documents shared by paired devices
- [#210563](https://github.com/openclaw/openclaw/pull/210563) fix(gateway): stop a Mac from getting a connection alert about itself
- [#210774](https://github.com/openclaw/openclaw/pull/210774) fix(ios): stop sending live updates from other chats to the iPhone
- [#210697](https://github.com/openclaw/openclaw/pull/210697) feat(ios): review system-agent changes without leaving chat
- [#210821](https://github.com/openclaw/openclaw/pull/210821) fix: keep 1Password credentials working after managed updates (2026.12.2)
- [#210824](https://github.com/openclaw/openclaw/pull/210824) test(gateway): check the provider plugin is active across startup and reload
- [#210676](https://github.com/openclaw/openclaw/pull/210676) improve: use less CPU to decode Gateway messages in the Apple app
- [#210686](https://github.com/openclaw/openclaw/pull/210686) fix(ios): make the Chat Info test open the intended chat
- [#210637](https://github.com/openclaw/openclaw/pull/210637) feat(ios): simplify the suggestion sheet's actions
- [#210635](https://github.com/openclaw/openclaw/pull/210635) feat(ios): show the sender's avatar next to their name above chat bubbles
- [#210643](https://github.com/openclaw/openclaw/pull/210643) fix(ios): keep the Add sheet still when skills load
- [#210668](https://github.com/openclaw/openclaw/pull/210668) fix(ios): open the subagent list at full height
- [#210802](https://github.com/openclaw/openclaw/pull/210802) fix: let every terminal sign-in finish by pasting the browser's address, not only on detected remote hosts
- [#210674](https://github.com/openclaw/openclaw/pull/210674) improve(ios): avoid reloading model names in agent usage details
- [#210673](https://github.com/openclaw/openclaw/pull/210673) fix(ios): keep archived sessions when retrying message search
- [#210754](https://github.com/openclaw/openclaw/pull/210754) fix(ios): show new sidebar sessions without reloading the whole list
- [#210806](https://github.com/openclaw/openclaw/pull/210806) fix: keep 1Password credentials working after managed updates
- [#140131](https://github.com/openclaw/openclaw/pull/140131) fix(macos): preserve the selected CLI when inspecting a managed install
- [#210798](https://github.com/openclaw/openclaw/pull/210798) fix(ios): match the web session tree in the sidebar and Sessions page
- [#210691](https://github.com/openclaw/openclaw/pull/210691) test(update): read the 2026.12.1 updater's own config backup in the published-driver lane
- [#210793](https://github.com/openclaw/openclaw/pull/210793) fix(google): serve Gemini 4 Neon and Carbon with a Gemini API key (2026.12.2)
- [#210796](https://github.com/openclaw/openclaw/pull/210796) fix: name why a background result placement marker is invalid
- [#210653](https://github.com/openclaw/openclaw/pull/210653) fix(mcp): one-reply MCP sign-in as a button, without the taint gate
- [#210784](https://github.com/openclaw/openclaw/pull/210784) ci: wait for the reader-floor check before sealing release evidence
- [#210735](https://github.com/openclaw/openclaw/pull/210735) fix: stop updates when systemd pins the old Gateway
- [#210738](https://github.com/openclaw/openclaw/pull/210738) fix: let Gemini API key users run Gemini 4 Neon and Carbon again
- [#210652](https://github.com/openclaw/openclaw/pull/210652) improve: verify browser form actions stay on the addressed tab
- [#210749](https://github.com/openclaw/openclaw/pull/210749) fix(gateway): keep a provider sign-in terminal result when its reply is lost (2026.12.2)
- [#210763](https://github.com/openclaw/openclaw/pull/210763) test(gateway): cover a provider sign-in's kept terminal result through models.authLogin
- [#210755](https://github.com/openclaw/openclaw/pull/210755) test: expect config writes to keep model metadata unchanged
- [#210706](https://github.com/openclaw/openclaw/pull/210706) fix(gateway): log the run and session of a withheld settled WebChat reply
- [#210571](https://github.com/openclaw/openclaw/pull/210571) feat(ios): change a member's access level from Share
- [#210552](https://github.com/openclaw/openclaw/pull/210552) feat(ios): share a chat and invite people from the header
- [#210432](https://github.com/openclaw/openclaw/pull/210432) feat(ios): open the people in a shared chat from its header
- [#210680](https://github.com/openclaw/openclaw/pull/210680) fix(gateway): keep a provider sign-in's terminal result when its reply is lost
- [#210579](https://github.com/openclaw/openclaw/pull/210579) feat(ios): pick people to mention from the composer
- [#210741](https://github.com/openclaw/openclaw/pull/210741) fix: restore Apple chat transport test compilation
- [#210580](https://github.com/openclaw/openclaw/pull/210580) feat(ios): reply from a pill above the composer, linked to the original
- [#210440](https://github.com/openclaw/openclaw/pull/210440) feat(ios): decide a suggestion from its sheet
- [#210438](https://github.com/openclaw/openclaw/pull/210438) feat(ios): show when someone's suggestion waits for the owner
- [#210412](https://github.com/openclaw/openclaw/pull/210412) feat(ios): show whom a reply answers in shared chats
- [#210725](https://github.com/openclaw/openclaw/pull/210725) chore(ios): drop handled session.typing from the protocol event coverage allowlist
- [#210557](https://github.com/openclaw/openclaw/pull/210557) feat(ios): show when your turn waits for the session creator's approval
- [#206353](https://github.com/openclaw/openclaw/pull/206353) docs: show how to use Ardia in a managed browser profile
- [#210698](https://github.com/openclaw/openclaw/pull/210698) fix: update SQLite plugin commit tests for unstamped config
- [#210714](https://github.com/openclaw/openclaw/pull/210714) fix: restore Apple chat transport test compilation
- [#210569](https://github.com/openclaw/openclaw/pull/210569) feat(ios): show the people a message names as chips
- [#210422](https://github.com/openclaw/openclaw/pull/210422) feat(ios): show who wrote each message in shared chats
- [#210246](https://github.com/openclaw/openclaw/pull/210246) fix: a failed Claude CLI turn no longer leaves an idle process running for 10 minutes
- [#210667](https://github.com/openclaw/openclaw/pull/210667) feat(cli): agent --json carries a yielded turn's follow-up payloads
- [#209950](https://github.com/openclaw/openclaw/pull/209950) ci: fail PRs that raise a schema reader floor
- [#210671](https://github.com/openclaw/openclaw/pull/210671) fix(worktrees): defer cleanup when the repository root is missing
- [#210426](https://github.com/openclaw/openclaw/pull/210426) feat(ios): show who is typing in shared chats
- [#210656](https://github.com/openclaw/openclaw/pull/210656) fix: report when cloud workspace recovery ends before acceptance
- [#210421](https://github.com/openclaw/openclaw/pull/210421) feat(ios): say which chat you have open and read who else has it open
- [#210688](https://github.com/openclaw/openclaw/pull/210688) improve: reduce polling cost for channel-origin chat history
- [#210377](https://github.com/openclaw/openclaw/pull/210377) fix(ios): the reactions pill counts people, not emoji
- [#210683](https://github.com/openclaw/openclaw/pull/210683) fix: finish macOS setup with an OpenAI API key
- [#208976](https://github.com/openclaw/openclaw/pull/208976) refactor(ios): remove the retired offline Settings menu
- [#210606](https://github.com/openclaw/openclaw/pull/210606) feat(ios): hide merged and closed pull request pills together
- [#210105](https://github.com/openclaw/openclaw/pull/210105) fix(ios): keep Talk, Send, and Stop in one composer slot
- [#210449](https://github.com/openclaw/openclaw/pull/210449) fix: even out spacing around chat activity
- [#210609](https://github.com/openclaw/openclaw/pull/210609) fix: keep the composer responsive when opening chat in WebKit
- [#209911](https://github.com/openclaw/openclaw/pull/209911) fix(ios): keep the agent header visible before the first connection
- [#209389](https://github.com/openclaw/openclaw/pull/209389) fix: keep plugin reloads from timing out during background memory maintenance
- [#209140](https://github.com/openclaw/openclaw/pull/209140) improve(ios): show the provider logo in the composer's model control
- [#210510](https://github.com/openclaw/openclaw/pull/210510) fix(ios): offer Archive instead of Delete in chat actions
- [#210545](https://github.com/openclaw/openclaw/pull/210545) fix(agents): name the stored reason when auth profiles are in cooldown (2026.12.2)
- [#210527](https://github.com/openclaw/openclaw/pull/210527) fix(ios): keep pull request details visible when reopening the sheet
- [#210522](https://github.com/openclaw/openclaw/pull/210522) fix(ios): keep images with their captions in assistant replies
- [#202277](https://github.com/openclaw/openclaw/pull/202277) fix(state): keep shared workers serving until active leases release
- [#210589](https://github.com/openclaw/openclaw/pull/210589) fix: keep unrelated config saves from choosing a chat model
- [#210658](https://github.com/openclaw/openclaw/pull/210658) refactor(test): simplify history and session fixtures
- [#210531](https://github.com/openclaw/openclaw/pull/210531) fix(ios): fit chat photo frames to the loaded image
- [#210662](https://github.com/openclaw/openclaw/pull/210662) chore(release): update appcast for 2026.12.1
- [#210664](https://github.com/openclaw/openclaw/pull/210664) improve(ci): seed runtime workers for hosted test jobs
- [#210660](https://github.com/openclaw/openclaw/pull/210660) improve: reduce allocation during chat history catch-up
- [#210591](https://github.com/openclaw/openclaw/pull/210591) fix(ui): name the account a sign-in added or renewed when another saved account is expired
- [#210611](https://github.com/openclaw/openclaw/pull/210611) improve(test): reuse Gateway for model config patches
- [#210651](https://github.com/openclaw/openclaw/pull/210651) refactor(ui): simplify config form hint maintenance
- [#210592](https://github.com/openclaw/openclaw/pull/210592) fix(ios): keep pending questions on the session that asked
- [#207715](https://github.com/openclaw/openclaw/pull/207715) fix(workspace-files): breadth-first, per-search budget for bare-filename search
- [#210542](https://github.com/openclaw/openclaw/pull/210542) chore(ui): refresh control ui locales
- [#210663](https://github.com/openclaw/openclaw/pull/210663) fix: restore the Apple node transport CI build
- [#210647](https://github.com/openclaw/openclaw/pull/210647) refactor(test): trim unused session fixture options
- [#210640](https://github.com/openclaw/openclaw/pull/210640) docs: use the selected agent throughout the SDK example
- [#210654](https://github.com/openclaw/openclaw/pull/210654) docs: qualify signed Mac Gateway upgrades on PostgreSQL
- [#210655](https://github.com/openclaw/openclaw/pull/210655) fix(ui): wait for loaded PR chips in layout tests
- [#210650](https://github.com/openclaw/openclaw/pull/210650) improve(ci): skip output scans for stale worker caches
- [#198497](https://github.com/openclaw/openclaw/pull/198497) fix: show linked OpenClaw ID on tunnel profile pages
- [#210642](https://github.com/openclaw/openclaw/pull/210642) chore: strengthen oversized chat attachment coverage
- [#210551](https://github.com/openclaw/openclaw/pull/210551) fix(ios): show sub-sessions under their parent in the sidebar and Sessions page
- [#210638](https://github.com/openclaw/openclaw/pull/210638) chore(ci): inventory shell setup worker lifecycles
- [#204061](https://github.com/openclaw/openclaw/pull/204061) docs: reminders commands are iOS only
- [#210588](https://github.com/openclaw/openclaw/pull/210588) test(update): accept the 2026.12.1 updater's success status in the published-driver lane
- [#210620](https://github.com/openclaw/openclaw/pull/210620) perf(sessions): shorten cleanup checks for archived chats
- [#210200](https://github.com/openclaw/openclaw/pull/210200) fix(update): isolate managed Git build context
- [#210603](https://github.com/openclaw/openclaw/pull/210603) fix: deliver attachments addressed to the current WebChat
- [#210628](https://github.com/openclaw/openclaw/pull/210628) refactor(test): trim unused config fixture inputs
- [#210636](https://github.com/openclaw/openclaw/pull/210636) improve(ci): use narrow workers for manifest fixtures

#### 🐛 New Issues
- [#210701](https://github.com/openclaw/openclaw/issues/210701) [Bug]: WhatsApp connected but new direct messages do not reach the adapter on 2026.9.5 `bug` `regression` `P2` `impact:message-loss` 💬5
- [#210520](https://github.com/openclaw/openclaw/issues/210520) Update failure: outcome (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬5
- [#210736](https://github.com/openclaw/openclaw/issues/210736) [Bug]: memory-provenance: untrusted MEMORY.md/USER.md cannot be re-trusted (sticky latch, no command/config) `bug` `regression` `P2` `impact:session-state` 💬4
- [#210718](https://github.com/openclaw/openclaw/issues/210718) [Bug]: A tools.media.models entry that fails is logged only at verbose level when a later entry succeeds, so the configured order is skipped silently `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#210458](https://github.com/openclaw/openclaw/issues/210458) [Bug]: Control UI "Open desktop" for a paired macOS node does nothing on iOS (app and Safari); desktop.observe is never sent `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#210270](https://github.com/openclaw/openclaw/issues/210270) doctor --fix (2026.11.13) hangs 37 min in "legacy state migrations": quadratic new Map() copying starves the event loop; not reproducible on path-remapped copies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬3
- [#210150](https://github.com/openclaw/openclaw/issues/210150) Discord approval tap says not pending for live CLI-run request (2026.11.7) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#210218](https://github.com/openclaw/openclaw/issues/210218) Provide a supervised update path for NixOS-managed Gateways `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#210850](https://github.com/openclaw/openclaw/issues/210850) [Bug]: sessions.reset triggers unbounded concurrent acpx subprocess storm over historical one-shot mode="run" child ACP sessions `P1` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬2
- [#210854](https://github.com/openclaw/openclaw/issues/210854) [Bug]: Discord: archiving a session-bound thread reopens it, because the binding sweep posts the farewell (sendFarewell: true) into the archived thread `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#210846](https://github.com/openclaw/openclaw/issues/210846) [Bug]: Starting a session goal as the first message of a new session fails with "UNIQUE constraint failed: transcript_events.session_id, transcript_events.seq" `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#210803](https://github.com/openclaw/openclaw/issues/210803) [Bug]: Script cron job background exec no longer yields on 2026.12.1; timeout kills the launched process `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#210838](https://github.com/openclaw/openclaw/issues/210838) [Bug]: Doctor skips legacy session-entry rows in agent DBs it upgrades in the same run (2026.9.x -> 2026.11.13 / 2026.12.1 cannot complete) `bug` `no-stale` `bug:crash` `P1` 💬2
- [#210816](https://github.com/openclaw/openclaw/issues/210816) [Feature]: Build the macOS app from main via the native Dev updater `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#210831](https://github.com/openclaw/openclaw/issues/210831) [Bug]: transient retry window carried over from earlier failure: late-turn overload gets 0/8 retries after successful responses (regression of #148755) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#210832](https://github.com/openclaw/openclaw/issues/210832) memory-provenance: quarantined workspace files have no supported reset path; writes from exec child processes silently break the hash chain 💬2
- [#210280](https://github.com/openclaw/openclaw/issues/210280) Update failure: gateway-recovery-verification (2026.10.9) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#210737](https://github.com/openclaw/openclaw/issues/210737) [Feature]: Add cross-agent My sessions to the native iOS app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#210799](https://github.com/openclaw/openclaw/issues/210799) [Bug]: `openclaw update --channel stable` from a git checkout fails at package-update with `realpath ENOENT` on the not-yet-created npm package root (global-install-failed) `P2` `impact:ux-friction` 💬2
- [#210791](https://github.com/openclaw/openclaw/issues/210791) Model selection is very hard to reason about: the picker shows the wrong model, pins silently turn off fallback, and there is no single place to see the model a chat will actually use `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#210733](https://github.com/openclaw/openclaw/issues/210733) System prompt not byte-stable: usage-ranked tool-schema directory sits at the cache boundary and defeats local prefix caching `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#210453](https://github.com/openclaw/openclaw/issues/210453) macOS app 2026.11.x: 'client credentials need recovery' loop; node pairs once then disconnects `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬2
- [#210719](https://github.com/openclaw/openclaw/issues/210719) Changing the skill discovery limit switches which Agent Plugin supplies a same-named skill `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#210732](https://github.com/openclaw/openclaw/issues/210732) [Bug]: backup create fails with misleading "Private update capture marker is unreadable" on EACCES (unreadable sandbox dirs in state tree) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#210724](https://github.com/openclaw/openclaw/issues/210724) [Bug]: Ollama JSON format prevents a local model from calling tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#210700](https://github.com/openclaw/openclaw/issues/210700) Gateway exec proxy makes a configured local embedding provider appear unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#210474](https://github.com/openclaw/openclaw/issues/210474) Telegram dispatch permanently fails with "Invalid background result placement marker" after gateway restart (production, not locally reproduced) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬2
- [#210353](https://github.com/openclaw/openclaw/issues/210353) [Bug]: active-session cap archives an in-flight GitHub publication session (protected sessions exceed maxEntries; no in-flight guard; cap archives are disk-evictable) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#210478](https://github.com/openclaw/openclaw/issues/210478) [Feature]: Gateway-wide default stagger window for recurring cron jobs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#210468](https://github.com/openclaw/openclaw/issues/210468) [Bug]: gpt-6.2-sol missing from OPENAI_GPT_6_MODEL_IDS: queued, resumed and cron runs fail with "Explicit auth order for openai has no usable profiles" on ChatGPT OAuth `P1` `clawsweeper:needs-live-repro` `impact:auth-provider` `issue-rating: 🐚 platinum hermit` 💬2
- [#210385](https://github.com/openclaw/openclaw/issues/210385) [Bug]: Control UI web chat can never steer active turns: steer caller has no requester principal key (logged as tool_authority_mismatch) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#210406](https://github.com/openclaw/openclaw/issues/210406) [Bug]: Clicking a question Web Push replaces the open Control UI tab with the standalone document `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#210371](https://github.com/openclaw/openclaw/issues/210371) [Bug]: Cron run records a Twilio WhatsApp (sms) announce as delivered when Twilio later reports it undelivered (63016) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#210268](https://github.com/openclaw/openclaw/issues/210268) [Bug]: Claude session catalog ignores Claude Desktop sessions on Windows (macOS-only metadata path) `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#210236](https://github.com/openclaw/openclaw/issues/210236) [Bug]: Discord: parallel `message` sends to a `user:` target fail with "You are opening direct messages too fast" (40003) and are not retried `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#210886](https://github.com/openclaw/openclaw/issues/210886) Chat failure details lose Google Interactions `malformed_response` after tool use `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210874](https://github.com/openclaw/openclaw/issues/210874) [Bug]: macOS: EPERM on protected system processes breaks Codex execution after 2026.12.1 upgrade `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#210881](https://github.com/openclaw/openclaw/issues/210881) [Bug]: Editing a quarantined MEMORY.md/USER.md doesn't restore it on 2026.12.1, contrary to the documented restore path `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#210875](https://github.com/openclaw/openclaw/issues/210875) Update failure: gateway-recovery-verification (2026.12.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#210877](https://github.com/openclaw/openclaw/issues/210877) Update failure: package-swap (2026.11.3) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#210786](https://github.com/openclaw/openclaw/issues/210786) [Bug]: Chat reports one API key’s reset as the wait for the whole model `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#210869](https://github.com/openclaw/openclaw/issues/210869) Simplify repeated locale observation in Control UI formatting `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#210758](https://github.com/openclaw/openclaw/issues/210758) Three Control UI tests inspect chat history before its rows finish mounting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210866](https://github.com/openclaw/openclaw/issues/210866) [Bug]: iOS realtime Talk over the Gateway relay crashes on the built-in speaker when a reply starts (AVAudioPlayerNode play); works with AirPods `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬1
- [#210862](https://github.com/openclaw/openclaw/issues/210862) [Bug]: Slack button taps on agent-authored buttons reach the agent without sender identity `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#210847](https://github.com/openclaw/openclaw/issues/210847) [Bug]: Control UI: provider-review thread mismatch leaves session stuck paused after update `bug` `bug:behavior` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#210852](https://github.com/openclaw/openclaw/issues/210852) [Feature]: mobile app support harmony os `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#210860](https://github.com/openclaw/openclaw/issues/210860) [Bug]: iOS Talk cancels its own first start and retries after 2–60 s (or never) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#210859](https://github.com/openclaw/openclaw/issues/210859) Feature: supported way to rotate the macOS exec-approvals socket token `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:security` 💬1
- [#210855](https://github.com/openclaw/openclaw/issues/210855) [Feature]: Control UI layout selector or stable-layout mode to reduce relearning after updates `clawsweeper:intake:feature` 💬1
- [#210781](https://github.com/openclaw/openclaw/issues/210781) Vitest watchdog kills an active run during worker handoff and module transforms `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#210708](https://github.com/openclaw/openclaw/issues/210708) [Bug]: Agent deletion confirmation dialog states workspace moves to Trash even when shared workspaces are retained `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210837](https://github.com/openclaw/openclaw/issues/210837) CLI-backend (claude-cli) runtime double-posts replies to webchat in 2026.11.1 (partial-message projection; no config toggle) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#210810](https://github.com/openclaw/openclaw/issues/210810) [Feature]: Add Cysuo (词元所), a Baidu AI Cloud product, as a bundled model provider `enhancement` `P3` `impact:ux-friction` 💬1
- [#210811](https://github.com/openclaw/openclaw/issues/210811) [Bug]: channelIngress.prune holds the shared SQLite write transaction long enough to time out state.write on Windows `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#210782](https://github.com/openclaw/openclaw/issues/210782) [Bug]: onepassword SecretRef resolver cannot import openclaw/plugin-sdk from a managed release (git-install/releases/<id>/openclaw); every turn fails after update `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210666](https://github.com/openclaw/openclaw/issues/210666) Google: gemini-4-neon and gemini-4-carbon rejected on the Gemini API key route in 2026.12.1, although the API key serves them `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210800](https://github.com/openclaw/openclaw/issues/210800) Gateway shutdown reaches native deadline with required connection work pending and no identifiable operation owner `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#210792](https://github.com/openclaw/openclaw/issues/210792) claude-cli (managed) turns: skills_search / skills_read are never created; pass installedSkills to loopback MCP tool resolution `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#210764](https://github.com/openclaw/openclaw/issues/210764) Keep an accepted `next-heartbeat` notice with its scheduled reminder across Gateway restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#210677](https://github.com/openclaw/openclaw/issues/210677) [Bug]: Git updater stalls at restarting when a systemd ExecStart drop-in pins the old Gateway `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210696](https://github.com/openclaw/openclaw/issues/210696) [Bug]: Next update skips with unmanaged-package-install after npm release conversion `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210770](https://github.com/openclaw/openclaw/issues/210770) Published-driver upgrade test aborts before updating when a worker has private file descriptors `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210778](https://github.com/openclaw/openclaw/issues/210778) One-shot reminders with active hours refuse deferred system events `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210707](https://github.com/openclaw/openclaw/issues/210707) Scheduled-job prompt text ignores `sessionTarget: session:<key>` jobs (delivery off) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210787](https://github.com/openclaw/openclaw/issues/210787) Update failure: managed-service-preflight (2026.11.3) `P2` `impact:ux-friction` 💬1
- [#210776](https://github.com/openclaw/openclaw/issues/210776) Invalid background result placement marker: writer emits afterEntryId=undefined while validator only accepts null|string `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#210761](https://github.com/openclaw/openclaw/issues/210761) [Feature]: Let Discord guilds choose whether @everyone and @here satisfy requireMention `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210740](https://github.com/openclaw/openclaw/issues/210740) Stopping a yielded agent session leaves `openclaw agent --json` waiting for a reply that cannot arrive `P1` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#210746](https://github.com/openclaw/openclaw/issues/210746) [Bug]: 2026.12.1: all Amazon Bedrock (`auth: "aws-sdk"`) automations are refused with "Automation has no recorded inference account" `bug` `regression` `P1` `impact:auth-provider` 💬1
- [#210728](https://github.com/openclaw/openclaw/issues/210728) [Feature]: Edit paired gateway settings in the Android app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210723](https://github.com/openclaw/openclaw/issues/210723) [Bug]: Refreshing oMLX models keeps the old context limit after the server changes it `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#210726](https://github.com/openclaw/openclaw/issues/210726) sessions.describe can omit the first local placement after a store refresh `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210720](https://github.com/openclaw/openclaw/issues/210720) [Bug]: Gateway keeps deleted memory-reindex temporary databases open, leaking ~7.5 GiB of disk per day `P1` `impact:other` 💬1
- [#210716](https://github.com/openclaw/openclaw/issues/210716) [Bug]: Linux AppImage: "Install bundled OpenClaw" fails with "Runtime directory is unavailable or redirected: /home" when /home is a symlink (Fedora Atomic) `bug` `no-stale` `bug:behavior` `clawsweeper:fix-shape-clear` 💬1
- [#210705](https://github.com/openclaw/openclaw/issues/210705) [Bug]: Skill Workshop fork preparation still reads unbounded model context on 2026.11.13 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210709](https://github.com/openclaw/openclaw/issues/210709) [Bug]: Codex stdio auth cache key fallback resolves CODEX_HOME from parent process.env instead of child env `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#210711](https://github.com/openclaw/openclaw/issues/210711) [Feature]: Support socket mode for Microsoft Teams integration `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#210699](https://github.com/openclaw/openclaw/issues/210699) Browser: allow one tab temporary access to one loopback port on a paired node `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#210689](https://github.com/openclaw/openclaw/issues/210689) [Bug]: models status marks refreshable OAuth profiles 'expiring' for their whole life (Google AI Ultra 1-h tokens, xAI) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#210629](https://github.com/openclaw/openclaw/issues/210629) ACP reload skips earlier chat messages after attaching to an existing Gateway session `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210690](https://github.com/openclaw/openclaw/issues/210690) [Bug]: Control UI collapses the previous answer into "Worked for…" when a subagent completion wake produces a reply `P2` `impact:ux-friction` 💬1
- [#210670](https://github.com/openclaw/openclaw/issues/210670) [Feature]: Deliver the final answer as a new Slack thread reply while keeping native task cards `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#210679](https://github.com/openclaw/openclaw/issues/210679) [Bug]: WebChat settled-tool final reply skipped after session writer change on 2026.12.1 (Synthetic / Kimi K3.1 Pro) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#210657](https://github.com/openclaw/openclaw/issues/210657) openclaw path set: changing one YAML value rewrites the rest of the file's formatting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210646](https://github.com/openclaw/openclaw/issues/210646) [Bug]: Shared-worktree Git refusal recommends Doctor for missing local ancestry `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210634](https://github.com/openclaw/openclaw/issues/210634) [Bug]: Gateway update does not queue a retry for late ClawHub plugin releases `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210617](https://github.com/openclaw/openclaw/issues/210617) [Bug]: oMLX setup says no chat models were found when it cannot read the model catalog `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#210616](https://github.com/openclaw/openclaw/issues/210616) test(gateway): mcp.authLogin link test expects removed callback text `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#210618](https://github.com/openclaw/openclaw/issues/210618) Memory provenance quarantine not cleared by external edits (docs vs implementation mismatch in 2026.12.1) `P2` `impact:session-state` 💬1
- [#210502](https://github.com/openclaw/openclaw/issues/210502) fix: let a native agent model work as the default model `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#210553](https://github.com/openclaw/openclaw/issues/210553) CI preflight scans browser graphs for native Swift-only changes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210530](https://github.com/openclaw/openclaw/issues/210530) fix: let /model select a native agent model in chat and channels `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#210428](https://github.com/openclaw/openclaw/issues/210428) [Docs Bug]: zh-CN/ja-JP CLI and FAQ pages document a removed update/plugins flag and the removed "openclaw tasks" command `bug` `docs` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#210560](https://github.com/openclaw/openclaw/issues/210560) A2A sessions: default title "<peer>: <contextId>" instead of the bare peer name `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#210391](https://github.com/openclaw/openclaw/issues/210391) browser: tracked tabs on an unreachable browser control service are never retired ("failed to close tracked browser tab" every 5 min forever) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210437](https://github.com/openclaw/openclaw/issues/210437) Improve repeated plugin lint startup in CI `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#210519](https://github.com/openclaw/openclaw/issues/210519) Make local exec scratch placement configurable for sessions bound to existing checkouts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210515](https://github.com/openclaw/openclaw/issues/210515) Updating from 2026.12.1 rolls back with retired Memory Wiki settings `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210501](https://github.com/openclaw/openclaw/issues/210501) fix: show why a chat turn fails after a native agent is turned off `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210484](https://github.com/openclaw/openclaw/issues/210484) [Bug]: Claude CLI helpers re-cache their whole context each time a background command they started finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210311](https://github.com/openclaw/openclaw/issues/210311) [Bug]: sessions_yield reports "no continuation source" when a same-attempt background exec armed the wake `P2` `impact:ux-friction` 💬1
- [#210471](https://github.com/openclaw/openclaw/issues/210471) [Bug]: Gateway returns HTTP 200 with too few dimensions for native Ollama embeddings `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#210461](https://github.com/openclaw/openclaw/issues/210461) [Bug]: A gateway with a few hundred agents stops answering chats for minutes after a restart or a config reload (tracking) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#210454](https://github.com/openclaw/openclaw/issues/210454) [Bug]: R2 offsite backup reported as failed after a complete upload (409/412 on CompleteMultipartUpload with If-None-Match), so backup status and retention never advance `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210447](https://github.com/openclaw/openclaw/issues/210447) Crabbox staging inspection emits truncated JSON through pipes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210436](https://github.com/openclaw/openclaw/issues/210436) [Feature]: Support the Alibaba Token Plan auto router end to end in the Qwen provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210431](https://github.com/openclaw/openclaw/issues/210431) [Feature]: Reduce idle keepalive wake-ups for the Android app (ping + tick on two unaligned sockets ≈ 7 wakes/min) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210429](https://github.com/openclaw/openclaw/issues/210429) [Docs Bug]: Localized pages for removed features are still published (e.g. /zh-CN/cli/tasks) while the English routes redirect or 404 `bug` `docs` `P2` `clawsweeper:source-repro` 💬1
- [#210427](https://github.com/openclaw/openclaw/issues/210427) Docs feedback: /concepts/model-providers/control-ui-and-keys 💬1
- [#210425](https://github.com/openclaw/openclaw/issues/210425) [Bug]: Completed Codex turn leaves Telegram conversation blocked until a retained child exits (2026.11.12) `impact:session-state` `P0` `impact:ux-release-blocker` 💬1
- [#210251](https://github.com/openclaw/openclaw/issues/210251) [Bug]: `openclaw agent` waits until --timeout after a yielded turn when the model runs on claude-cli `no-stale` `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#210393](https://github.com/openclaw/openclaw/issues/210393) [Bug]: Auto-update retries blindly every 2h and fails 7 times in a row for ~14h blocked by an abandoned run's 'unfinished recovery'; failure reports misattribute the cause as service-failed `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#210394](https://github.com/openclaw/openclaw/issues/210394) Feishu: forwarded approval prompts (exec/plugin/system-agent) render Allow/Deny as plain text instead of buttons `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210388](https://github.com/openclaw/openclaw/issues/210388) Test selection probes redundant double-test siblings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210374](https://github.com/openclaw/openclaw/issues/210374) Discord native plugin commands omit sessionId from PluginCommandContext `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210375](https://github.com/openclaw/openclaw/issues/210375) [Bug]: Windows: retained v4 cancelled update custody blocks OpenClaw updates `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#210368](https://github.com/openclaw/openclaw/issues/210368) CI timing collection repeats report-only parsing `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210258](https://github.com/openclaw/openclaw/issues/210258) [Bug]: Discord-created automation saves its origin but omits the authenticated requester `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#210358](https://github.com/openclaw/openclaw/issues/210358) [Bug] Daily session reset never fires on SQLite session store: entry startedAt re-anchored to now on every turn, making sessionStartedAt < atHour unreachable `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬1
- [#210348](https://github.com/openclaw/openclaw/issues/210348) [Feature]: Skill Workshop skill diet should use the configured utility model, not always the primary `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#210352](https://github.com/openclaw/openclaw/issues/210352) [Bug]: github_publish from a channel session reports generic 'missing scope operator.admin' for a checkout outside workspace containment, with no supported scoped remediation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210345](https://github.com/openclaw/openclaw/issues/210345) ci: retry peer-cancelled GitHub timing reads `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210331](https://github.com/openclaw/openclaw/issues/210331) [Bug]: Speech-only ([[tts:text]]) assistant replies vanish from model history when a context engine (lossless-claw) assembles the context `bug` `bug:behavior` `P2` `clawsweeper:needs-live-repro` 💬1
- [#210338](https://github.com/openclaw/openclaw/issues/210338) [Bug]: Session list shows the agent default model for sessions routed by channels.modelByChannel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210326](https://github.com/openclaw/openclaw/issues/210326) ci: preserve Unicode separators in timing capture replay `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210324](https://github.com/openclaw/openclaw/issues/210324) [Showcase] OpenClaw Hardening Pack - 20 Production Fixes and 7 Deploy-Ready Skills 💬1
- [#210315](https://github.com/openclaw/openclaw/issues/210315) [Bug]: Code Mode can overwrite a large file with its first read page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#210296](https://github.com/openclaw/openclaw/issues/210296) Timing refit capture fails on large log batches `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210288](https://github.com/openclaw/openclaw/issues/210288) How should a registered provider-only plugin be updated? `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210215](https://github.com/openclaw/openclaw/issues/210215) Image-heavy sessions resize every history image again on every provider request: the 16 MiB verified-image cache thrashes at about 100 images `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210290](https://github.com/openclaw/openclaw/issues/210290) [Feature]: iOS app icon unread badge for new agent messages (still missing) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#210168](https://github.com/openclaw/openclaw/issues/210168) `sessions compact` of a CLI-backend session with an API compaction model fails: `Agent harness runtime "<cli>" is unavailable (reason=owner-plugin-not-activatable)` (OpenClaw 2026.11.13; 2026.10.3 works) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#210279](https://github.com/openclaw/openclaw/issues/210279) Timing collection aborts when filtered run counts change `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210250](https://github.com/openclaw/openclaw/issues/210250) [Feature]: transcribe voice notes with Fish Audio transcribe-1-pro `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#210217](https://github.com/openclaw/openclaw/issues/210217) [Bug]: doctor --fix leaves a plugin unavailable after an update when its saved install path goes through a symlink (e.g. a renamed home folder) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210262](https://github.com/openclaw/openclaw/issues/210262) Retain timing refit admission failure details `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210244](https://github.com/openclaw/openclaw/issues/210244) Hybrid packing admits jobs that exceed their hosted retry deadline `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210257](https://github.com/openclaw/openclaw/issues/210257) Plugin hooks: let a plugin veto stalled-turn recovery for a run it refused or cancelled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#210256](https://github.com/openclaw/openclaw/issues/210256) A Gemini 403 through ClawRouter leaves every model on the shared profile unavailable in the picker `bug` `P2` `clawsweeper:needs-info` `impact:auth-provider` 💬1
- [#210219](https://github.com/openclaw/openclaw/issues/210219) Timing refits discard completed collections when main advances `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#210227](https://github.com/openclaw/openclaw/issues/210227) [Bug]: Skill Workshop daily maintenance always fails after Gateway start ("Skill Workshop runtime is not initialized") `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#210225](https://github.com/openclaw/openclaw/issues/210225) [Bug]: Companion 2026.11.309.0 cannot finish native setup against Gateway MSIX 2026.11.11085.0 — contract check passes, credential handoff denied (UnknownListener) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬1
- [#210226](https://github.com/openclaw/openclaw/issues/210226) [Bug]: Queued Control UI turn aborted with "Restart recovery operator authority changed" is counted as a model failure and runs on the fallback model `P2` `impact:auth-provider` 💬1
- [#210888](https://github.com/openclaw/openclaw/issues/210888) [Bug]: oMLX prefill memory errors are not recognized as recoverable context pressure
- [#210876](https://github.com/openclaw/openclaw/issues/210876) Migrate to tar 8 to clear the December 2026 security advisory batch

#### 🔒 Closed Issues
- [#183479](https://github.com/openclaw/openclaw/issues/183479) [Bug]: [extended-stable 2026.9.34] update repair remains blocked by retained package recovery
- [#140455](https://github.com/openclaw/openclaw/issues/140455) google-meet 2026.9.2: agent voice broken on current Meet — circular-JSON in-call crash + audio-routing verification
- [#143973](https://github.com/openclaw/openclaw/issues/143973) [Bug]: view_image tool results persist full base64 inline in transcript_events — 1.3% of events hold 80% of store bytes
- [#139215](https://github.com/openclaw/openclaw/issues/139215) Cron scheduler silently swallows scheduled ticks since 2026.9.1 — some fires never launch (no error, no run entry)
- [#177277](https://github.com/openclaw/openclaw/issues/177277) [Regression]: Feishu tool rows lost per-tool emoji prefixes after 2026.10.5 core display refactor
- [#164533](https://github.com/openclaw/openclaw/issues/164533) sessions_send to an active subagent fails with 'session writer claim changed before transcript persistence' (2026.9.8); retry after idle succeeds
- [#186981](https://github.com/openclaw/openclaw/issues/186981) memory-core-index stop exceeds the fixed 5 s plugin replacement deadline while an index sync is running; reloads fail for minutes after any replacement
- [#184700](https://github.com/openclaw/openclaw/issues/184700) [Bug]: CLI-backend provider with working synthetic auth shows "Not configured" in Model Providers
- [#182520](https://github.com/openclaw/openclaw/issues/182520) [Bug]: managed local model service has no cross-process ownership: CLI and headless processes start or adopt the Gateway llama-server on the same port
- [#189765](https://github.com/openclaw/openclaw/issues/189765) [Bug]: Telegram final/preview and native-command replies emit no 'outbound send ok' log line
- [#192427](https://github.com/openclaw/openclaw/issues/192427) Update failure: update (2026.10.9)
- [#141959](https://github.com/openclaw/openclaw/issues/141959) [Bug]: Telegram direct replies can be lost after long 429 flood-wait; gateway restart leaves delivery unreplayed on 2026.9.1
- [#140055](https://github.com/openclaw/openclaw/issues/140055) claude-cli: config hot reload rotates loopback MCP grants but keeps the resumed CLI session → 401 on the openclaw MCP server for every later turn
- [#132758](https://github.com/openclaw/openclaw/issues/132758) [Bug] claude-cli backend: conversation history not delivered to the model — structurally with `sessionMode: "none"`, intermittently with `"always"` (phantom resume)
- [#189955](https://github.com/openclaw/openclaw/issues/189955) [Bug]: memory-lancedb auto-capture stores OpenClaw's own [System] retry turn as a user memory
- [#189042](https://github.com/openclaw/openclaw/issues/189042) Realtime STT failures lose provider and connection close codes
- [#189041](https://github.com/openclaw/openclaw/issues/189041) TTS results discard structured provider failure details
- [#195272](https://github.com/openclaw/openclaw/issues/195272) [Bug]: memory-core: adding one agent restarts standing-intent maintenance, which sweeps every agent database at once
- [#139180](https://github.com/openclaw/openclaw/issues/139180) Chrome extension connects at relay level but browser control never registers the session (Windows manual pairing)
- [#133108](https://github.com/openclaw/openclaw/issues/133108) [Feature]: Include stored session categories in sessions CLI JSON
- [#210736](https://github.com/openclaw/openclaw/issues/210736) [Bug]: memory-provenance: untrusted MEMORY.md/USER.md cannot be re-trusted (sticky latch, no command/config)
- [#188657](https://github.com/openclaw/openclaw/issues/188657) Custom openai-responses providers drop runtime-context carriers each turn (docs say they're retained), breaking prefix-cache reuse
- [#195523](https://github.com/openclaw/openclaw/issues/195523) [Bug]: an agent removed from config keeps its database open, agents.delete then refuses it, and removing its dir SIGKILLs the Gateway
- [#196730](https://github.com/openclaw/openclaw/issues/196730) Restart: a turn refused during setup (GatewayDrainingError) keeps its restartRecoveryRuns fence and is resumed on the next boot with no request
- [#196255](https://github.com/openclaw/openclaw/issues/196255) [Bug]: Agent DB idle executor cap (MAX_IDLE_EXECUTORS = 4) makes live conversations reopen their database on multi-agent gateways, especially during the standing-intent startup sweep
- [#195269](https://github.com/openclaw/openclaw/issues/195269) [Bug]: Gateway startup defers every agent when the first agent databases in target order have no clean-close seal
- [#196126](https://github.com/openclaw/openclaw/issues/196126) [Bug]: Gateway restart drain is capped at 315 s even when systemd's TimeoutStopSec is longer and the restart intent asks for more (wait_ms)
- [#195265](https://github.com/openclaw/openclaw/issues/195265) [Bug]: First config reload after a gateway start marks every agent's model runtime stale (auth snapshot captured in two shapes)
- [#142107](https://github.com/openclaw/openclaw/issues/142107) [Bug]: Telegram DM topics share inbound buffers and cancellation
- [#138770](https://github.com/openclaw/openclaw/issues/138770) [Bug]: Gateway hard-fails boot when tailscaled is missing, even with Tailscale exposure off (crash-loop w/ launchd)
- [#195202](https://github.com/openclaw/openclaw/issues/195202) [Android bug]: session long-press enters reorder mode; Archive is unavailable
- [#196273](https://github.com/openclaw/openclaw/issues/196273) [Bug]: Codex helper wake-ups force a deliberate NO_REPLY into a repeated answer, so users get the same reply 2–5 times
- [#207397](https://github.com/openclaw/openclaw/issues/207397) [Bug]: Control UI bare-filename chat links fail to open in large workspaces (truncated search abort + depth-first starvation)
- [#175292](https://github.com/openclaw/openclaw/issues/175292) [Bug]: Capability lease revoke aborts on the first throwing cleanup and blocks any retry
- [#175290](https://github.com/openclaw/openclaw/issues/175290) [Bug]: Native binding lease update() retries conflicts forever, ignoring the waitMs deadline used by transact(), and can starve timers
- [#163406](https://github.com/openclaw/openclaw/issues/163406) [copilot] Ask OpenClaw setup inference probe fails: "canonical transcript persistence requires an exact runtime session target"
- [#195270](https://github.com/openclaw/openclaw/issues/195270) [Bug]: Usage cost projection refreshes every agent at once; at a few hundred agents it overflows the refresh lane and starves agent admission
- [#195833](https://github.com/openclaw/openclaw/issues/195833) [Bug]: Config reload skills sweep publishes one skills change per evicted source; each one refreshes chat metadata for every agent
- [#195260](https://github.com/openclaw/openclaw/issues/195260) [Bug]: every config reload keeps the replaced config alive on stable 2026.11.x; request #189513 backport to 2026.11.5
- [#133295](https://github.com/openclaw/openclaw/issues/133295) Microsoft Teams agent replies drop their buttons, and a controls-only reply produces no activity
- [#210816](https://github.com/openclaw/openclaw/issues/210816) [Feature]: Build the macOS app from main via the native Dev updater
- [#209899](https://github.com/openclaw/openclaw/issues/209899) [Bug]: Skill Workshop review is revoked when its source chat's transcript is rewritten (Completed-turn transcript anchor changed)
- [#210832](https://github.com/openclaw/openclaw/issues/210832) memory-provenance: quarantined workspace files have no supported reset path; writes from exec child processes silently break the hash chain
- [#210799](https://github.com/openclaw/openclaw/issues/210799) [Bug]: `openclaw update --channel stable` from a git checkout fails at package-update with `realpath ENOENT` on the not-yet-created npm package root (global-install-failed)
- [#161875](https://github.com/openclaw/openclaw/issues/161875) memory-core: stale workspace lock is unreclaimable, permanently deadlocking memory search and reindexing
- [#113704](https://github.com/openclaw/openclaw/issues/113704) [Bug]: Context-engine post-turn hooks can hold the session lane without a host timeout
- [#198987](https://github.com/openclaw/openclaw/issues/198987) [Docs Bug]: Device command guide incorrectly lists Android reminders support
- [#194911](https://github.com/openclaw/openclaw/issues/194911) [Bug]: One agent's config change refreshes every agent's provider catalog (refreshCommittedProviderCatalogs walks all owners)
- [#195819](https://github.com/openclaw/openclaw/issues/195819) [Bug]: Config hot reload re-hashes the superseded config once per agent per catalog read, blocking the Gateway main thread
- [#196844](https://github.com/openclaw/openclaw/issues/196844) [Bug]: Every config hot reload costs the Gateway main thread ~0.5-0.7 s on a 466-agent gateway; two of the largest slices are a whole-config structuredClone and a per-agent model visibility policy rebuild
- [#200267](https://github.com/openclaw/openclaw/issues/200267) isConfiguredAgentDatabaseTarget is quadratic at gateway boot (stat + realpath per target per row)
- [#197926](https://github.com/openclaw/openclaw/issues/197926) Per-agent compaction model, or a per-agent opt-out so compaction follows the agent's own provider and auth profile
- [#196122](https://github.com/openclaw/openclaw/issues/196122) [Bug]: contextInjection "continuation-skip" removes workspace files from the model's context on embedded runs; it does not dedupe them
- [#196091](https://github.com/openclaw/openclaw/issues/196091) [Bug]: Graceful restart resumes idle main sessions that only held a run-less work admission (stable 2026.9.36 to 2026.11.2)
- [#210268](https://github.com/openclaw/openclaw/issues/210268) [Bug]: Claude session catalog ignores Claude Desktop sessions on Windows (macOS-only metadata path)
- [#194848](https://github.com/openclaw/openclaw/issues/194848) [Bug]: Deep Research adds duplicate idle conversation header controls
- [#210786](https://github.com/openclaw/openclaw/issues/210786) [Bug]: Chat reports one API key’s reset as the wait for the whole model
- [#209180](https://github.com/openclaw/openclaw/issues/209180) Browser panel: a native <select> opens its option list only on the Gateway host's screen, so a panel user can't pick an option with the mouse
- [#210708](https://github.com/openclaw/openclaw/issues/210708) [Bug]: Agent deletion confirmation dialog states workspace moves to Trash even when shared workspaces are retained
- [#197996](https://github.com/openclaw/openclaw/issues/197996) [Bug]: Discord/Codex recent-history context lacks an explicit current-request boundary
- [#205544](https://github.com/openclaw/openclaw/issues/205544) deep_research: `capabilities` reports portable runtime `direct-provider`, but default requests run on `isolated-agent-runtime`
- [#210782](https://github.com/openclaw/openclaw/issues/210782) [Bug]: onepassword SecretRef resolver cannot import openclaw/plugin-sdk from a managed release (git-install/releases/<id>/openclaw); every turn fails after update
- [#210677](https://github.com/openclaw/openclaw/issues/210677) [Bug]: Git updater stalls at restarting when a systemd ExecStart drop-in pins the old Gateway
- [#210787](https://github.com/openclaw/openclaw/issues/210787) Update failure: managed-service-preflight (2026.11.3)
- [#210746](https://github.com/openclaw/openclaw/issues/210746) [Bug]: 2026.12.1: all Amazon Bedrock (`auth: "aws-sdk"`) automations are refused with "Automation has no recorded inference account"
- [#210720](https://github.com/openclaw/openclaw/issues/210720) [Bug]: Gateway keeps deleted memory-reindex temporary databases open, leaking ~7.5 GiB of disk per day
- [#210690](https://github.com/openclaw/openclaw/issues/210690) [Bug]: Control UI collapses the previous answer into "Worked for…" when a subagent completion wake produces a reply
- [#210616](https://github.com/openclaw/openclaw/issues/210616) test(gateway): mcp.authLogin link test expects removed callback text
- [#210618](https://github.com/openclaw/openclaw/issues/210618) Memory provenance quarantine not cleared by external edits (docs vs implementation mismatch in 2026.12.1)
- [#210502](https://github.com/openclaw/openclaw/issues/210502) fix: let a native agent model work as the default model
- [#210553](https://github.com/openclaw/openclaw/issues/210553) CI preflight scans browser graphs for native Swift-only changes
- [#210530](https://github.com/openclaw/openclaw/issues/210530) fix: let /model select a native agent model in chat and channels
- [#210428](https://github.com/openclaw/openclaw/issues/210428) [Docs Bug]: zh-CN/ja-JP CLI and FAQ pages document a removed update/plugins flag and the removed "openclaw tasks" command
- [#210437](https://github.com/openclaw/openclaw/issues/210437) Improve repeated plugin lint startup in CI
- [#210311](https://github.com/openclaw/openclaw/issues/210311) [Bug]: sessions_yield reports "no continuation source" when a same-attempt background exec armed the wake
- [#210447](https://github.com/openclaw/openclaw/issues/210447) Crabbox staging inspection emits truncated JSON through pipes
- [#210427](https://github.com/openclaw/openclaw/issues/210427) Docs feedback: /concepts/model-providers/control-ui-and-keys
- [#210425](https://github.com/openclaw/openclaw/issues/210425) [Bug]: Completed Codex turn leaves Telegram conversation blocked until a retained child exits (2026.11.12)
- [#210251](https://github.com/openclaw/openclaw/issues/210251) [Bug]: `openclaw agent` waits until --timeout after a yielded turn when the model runs on claude-cli
- [#210388](https://github.com/openclaw/openclaw/issues/210388) Test selection probes redundant double-test siblings
- [#210368](https://github.com/openclaw/openclaw/issues/210368) CI timing collection repeats report-only parsing
- [#210345](https://github.com/openclaw/openclaw/issues/210345) ci: retry peer-cancelled GitHub timing reads
- [#210326](https://github.com/openclaw/openclaw/issues/210326) ci: preserve Unicode separators in timing capture replay
- [#210296](https://github.com/openclaw/openclaw/issues/210296) Timing refit capture fails on large log batches
- [#210168](https://github.com/openclaw/openclaw/issues/210168) `sessions compact` of a CLI-backend session with an API compaction model fails: `Agent harness runtime "<cli>" is unavailable (reason=owner-plugin-not-activatable)` (OpenClaw 2026.11.13; 2026.10.3 works)
- [#210279](https://github.com/openclaw/openclaw/issues/210279) Timing collection aborts when filtered run counts change
- [#209451](https://github.com/openclaw/openclaw/issues/209451) CLI runner MCP loopback bridge does not pass skillUsagePaths, so skill_usage is never written
- [#210217](https://github.com/openclaw/openclaw/issues/210217) [Bug]: doctor --fix leaves a plugin unavailable after an update when its saved install path goes through a symlink (e.g. a renamed home folder)
- [#210262](https://github.com/openclaw/openclaw/issues/210262) Retain timing refit admission failure details
- [#210244](https://github.com/openclaw/openclaw/issues/210244) Hybrid packing admits jobs that exceed their hosted retry deadline
- [#209683](https://github.com/openclaw/openclaw/issues/209683) [Bug]: llm-task ignores its schema on local models, so structured answers come back with the wrong fields
- [#209964](https://github.com/openclaw/openclaw/issues/209964) Sandbox maintenance retries a removing Docker registry entry forever when the host has no docker binary
- [#210219](https://github.com/openclaw/openclaw/issues/210219) Timing refits discard completed collections when main advances
- [#208844](https://github.com/openclaw/openclaw/issues/208844) [Bug]: Claude CLI rewrites the whole prompt cache on every message from another session (owner list drops out of the prompt)
- [#206138](https://github.com/openclaw/openclaw/issues/206138) [Bug]: pairing approve --notify sends no notice when the bot token is a SecretRef
- [#209431](https://github.com/openclaw/openclaw/issues/209431) [Bug]: Claude CLI re-caches ~17.5k tokens on every message another session sends into a chat (tool definitions change)
- [#210226](https://github.com/openclaw/openclaw/issues/210226) [Bug]: Queued Control UI turn aborted with "Restart recovery operator authority changed" is counted as a model failure and runs on the fallback model

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 267,739 · **Open issues:** 54,019 · **Last push:** <1h ago

On December 1, 2026, Hermes Agent released version v0.23.6, a patch that incorporates approximately 586 merged PRs since the last release, providing updates across the GitHub release, Microsoft Store app, Docker, and Hermes Cloud. Notable merged features include new logging for renderer boot timing in desktop environments and enhancements to the plugin catalog, such as the addition of postyard, watchfor for infrastructure monitoring, and a boost to Model Forge with v2.0.2. Among the new issues, a significant bug was reported regarding desktop group-room bindings, where the pane loses its binding after reconnecting, leading to unexpected behavior in chat functionalities. Overall, the day saw important updates and development activity, with continued improvements in performance and usability.

#### 🚀 New Releases
- [v0.23.6](https://github.com/nousresearch/hermes-agent/releases/tag/v0.23.6) Hermes Agent v0.23.6

#### ✅ Merged PRs
- [#162972](https://github.com/NousResearch/hermes-agent/pull/162972) feat(desktop): log renderer boot stage timings to desktop.log
- [#162980](https://github.com/NousResearch/hermes-agent/pull/162980) perf(persistence): serve local-policy target lookups and the boot scan from a covering index
- [#162785](https://github.com/NousResearch/hermes-agent/pull/162785) feat(plugin-catalog): add postyard
- [#161998](https://github.com/NousResearch/hermes-agent/pull/161998) feat(plugin-catalog): add watchfor (uptime and infrastructure monitoring, hosted MCP)
- [#161136](https://github.com/NousResearch/hermes-agent/pull/161136) plugin-catalog: add fodda (Fodda Market Intelligence)
- [#160903](https://github.com/NousResearch/hermes-agent/pull/160903) Add bot2bot to the community plugin catalog
- [#160874](https://github.com/NousResearch/hermes-agent/pull/160874) plugin-catalog: bump trismegistus to v0.3.3
- [#160305](https://github.com/NousResearch/hermes-agent/pull/160305) plugin-catalog: Model Forge v2.0.2 — unified package and model-forge-providers
- [#162886](https://github.com/NousResearch/hermes-agent/pull/162886) chore(plugin-catalog): re-pin pinned-folders to 0.1.18
- [#162837](https://github.com/NousResearch/hermes-agent/pull/162837) chore(plugin-catalog): update pure-language to 0.3.0
- [#162831](https://github.com/NousResearch/hermes-agent/pull/162831) plugin-catalog: bump hermes-lang-it-full to f02a07a (v0.23.6 wave)

#### 🐛 New Issues
- [#162946](https://github.com/NousResearch/hermes-agent/issues/162946) terminal: '&' background guard refuses commands where '&' only appears inside a quoted heredoc body `type/bug` `comp/tools` `tool/terminal` `backend/local` 💬1
- [#162953](https://github.com/NousResearch/hermes-agent/issues/162953) perf(persistence): gateway boot receipt scan reads and JSON-parses every local policy receipt `type/perf` `P2` `area/sessions` 💬1
- [#162830](https://github.com/NousResearch/hermes-agent/issues/162830) [Bug]: Responses reasoning content is dropped when the summary is empty `type/bug` `comp/agent` `provider/openai` `P2` 💬1
- [#162954](https://github.com/NousResearch/hermes-agent/issues/162954) [Bug]: kanban_create tool rejects triage cards without an assignee, but `hermes kanban create --triage` allows them `type/bug` `comp/tools` `comp/plugins` `P2` 💬1
- [#162934](https://github.com/NousResearch/hermes-agent/issues/162934) @-reference hard limit ignores the compression threshold: an accepted injection can be incompressible and force a compaction loop into session_reset `type/bug` `comp/agent` `P3` `area/sessions` 💬1
- [#162981](https://github.com/NousResearch/hermes-agent/issues/162981) [Bug]: Desktop group-room pane loses its room binding after reconnect — composer silently targets the last-focused private chat `type/bug` `P2` `comp/desktop` `area/sessions`
- [#162982](https://github.com/NousResearch/hermes-agent/issues/162982) [Feature]: Let a user theme supply the portal accent (opt-in custom accent slots) `type/feature` `P3` `comp/desktop` `desktop/settings`
- [#162979](https://github.com/NousResearch/hermes-agent/issues/162979) desktop: local skins lose customCSS on the boot path, so skin CSS never reaches the window `type/bug` `P2` `comp/desktop` `desktop/settings`
- [#162977](https://github.com/NousResearch/hermes-agent/issues/162977) --ignore-user-config: readers that pair the raw config.yaml with the ignored-config view disagree (Kanban caps never refresh) `type/bug` `comp/gateway` `area/config` `P2`
- [#162975](https://github.com/NousResearch/hermes-agent/issues/162975) [Feature]: Paused-turn notice after restart: auto-continue by default; ask only for outward side effects `type/feature` `comp/gateway` `P3` `area/sessions`
- [#162973](https://github.com/NousResearch/hermes-agent/issues/162973) [Bug]: Redesigned Skills & Tools header: plugin actions wrap into disconnected right-aligned rows (auto-update orphaned) `type/bug` `P3` `comp/desktop` `desktop/settings`
- [#162846](https://github.com/NousResearch/hermes-agent/issues/162846) [Feature]: Desktop: write renderer boot stages and their timings to desktop.log `type/feature` `P3` `comp/desktop`
- [#162968](https://github.com/NousResearch/hermes-agent/issues/162968) [Bug]: Redesigned interface never shows agent profile photos (always draws the color tile) `type/bug` `tool/file` `P2` `comp/desktop`
- [#162961](https://github.com/NousResearch/hermes-agent/issues/162961) [Bug]: Redesigned composer action row: + and mic sit ~8px above the trailing cluster (items-start vs items-center) `type/bug` `P3` `comp/desktop` `desktop/chat`
- [#162960](https://github.com/NousResearch/hermes-agent/issues/162960) [Bug]: OpenAI-compatible /models pricing without cache_input collapses whole session cost to unknown when cache-read tokens present `type/bug` `comp/agent` `P2` `area/billing`
- [#162955](https://github.com/NousResearch/hermes-agent/issues/162955) [Bug]: Redesigned sidebar mixes cron run sessions into each agent's chat list `type/bug` `P2` `comp/desktop` `area/sessions`
- [#162952](https://github.com/NousResearch/hermes-agent/issues/162952) Buzz adapter: WebSocket read-idle timeout tears down healthy quiet connections every 300 s `type/bug` `comp/plugins` `P2`
- [#162951](https://github.com/NousResearch/hermes-agent/issues/162951) Feature request: allow bounded approval handoff before final reply without a file edit `type/security` `comp/agent` `comp/tools` `P3`
- [#162950](https://github.com/NousResearch/hermes-agent/issues/162950) [Feature]: Feishu progress card: one updating card per turn instead of a card per tool call `type/feature` `comp/plugins` `platform/feishu` `P3`
- [#162945](https://github.com/NousResearch/hermes-agent/issues/162945) grounded-citations: verify rejects its own Sources block when a URL contains ")" `type/bug` `comp/tools` `P2`
- [#162947](https://github.com/NousResearch/hermes-agent/issues/162947) Run budget doesn't bound a hung non-streaming codex_responses call: the large-context floor is applied after the budget cap `type/bug` `comp/agent` `provider/openai` `P2`
- [#162942](https://github.com/NousResearch/hermes-agent/issues/162942) [Bug]: Desktop (redesign) - portal menu rows render uneven heights: context-menu-sub-trigger and context-menu-checkbox-item missing from shared sizing rules `type/bug` `tool/file` `P3` `comp/desktop`
- [#162941](https://github.com/NousResearch/hermes-agent/issues/162941) [Bug]: Named profiles load the default profile's plugin desktop half `type/bug` `comp/cli` `P2` `area/profiles`
- [#162940](https://github.com/NousResearch/hermes-agent/issues/162940) [Bug]: Desktop (redesign) - Pin to top never reorders the sidebar: pin saved as connectionId::profile, sidebar sort reads connectionId:profile `type/bug` `P2` `comp/desktop`
- [#162939](https://github.com/NousResearch/hermes-agent/issues/162939) [Bug]: Desktop — session Appearance picker recolours a dot that hover fades to invisible `type/bug` `tool/file` `P2` `comp/desktop`
- [#162931](https://github.com/NousResearch/hermes-agent/issues/162931) [Bug]: A profile that can't create files beside root auth.json spends the borrowed OAuth refresh token; the next refresh revokes the login `type/bug` `comp/agent` `provider/anthropic` `area/auth`

#### 🔒 Closed Issues
- [#80280](https://github.com/NousResearch/hermes-agent/issues/80280) Kanban timed-out/superseded workers leave descendant process groups alive
- [#155093](https://github.com/NousResearch/hermes-agent/issues/155093) local_lineage_index re-reads every local policy receipt (~35 KB each) on each /api/status and dashboard self-test
- [#152507](https://github.com/NousResearch/hermes-agent/issues/152507) [Bug]: local-lineage lookup re-parses every local-policy receipt on each session listing
- [#160218](https://github.com/NousResearch/hermes-agent/issues/160218) perf(persistence): cover gateway.local_policy.v1 target lookups (live_listing_facts, session_current_segments, retire_local_receipts) with a partial expression index
- [#162953](https://github.com/NousResearch/hermes-agent/issues/162953) perf(persistence): gateway boot receipt scan reads and JSON-parses every local policy receipt
- [#162954](https://github.com/NousResearch/hermes-agent/issues/162954) [Bug]: kanban_create tool rejects triage cards without an assignee, but `hermes kanban create --triage` allows them
- [#162846](https://github.com/NousResearch/hermes-agent/issues/162846) [Feature]: Desktop: write renderer boot stages and their timings to desktop.log

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,045 · **Open issues:** 11,659 · **Last push:** <1h ago

On December 3, 2026, there were no new releases for vLLM; however, several significant pull requests were merged, including #71323, which enhances the Transformers backend to infer attention layer parameters, and #67704, which adds a function for retrieving top tokens in the GLM-5.2 model on AMD ROCm. Bug fixes continued to be a focus, particularly with #69436, which ensures that the MiMo-V2.6 model applies softmax-only logit processing for ViT attention. Notably, a new issue surfaced (#71199) regarding device-side multimodal normalization discrepancies with the Hugging Face processor, which may require attention in upcoming patches. Overall, it was a day of routine maintenance with some important advancements in model functionality and bug resolution.

#### ✅ Merged PRs
- [#71323](https://github.com/vllm-project/vllm/pull/71323) [Transformers backend] Infer the attention layer of modules without `layer_idx`
- [#67704](https://github.com/vllm-project/vllm/pull/67704) [ROCm][Spec Decode] Add get_top_tokens to the GLM-5.2 / DeepSeek-V3.2 AMD MTP drafter
- [#71330](https://github.com/vllm-project/vllm/pull/71330) [CI] Send test_load's DP requests as one burst
- [#60294](https://github.com/vllm-project/vllm/pull/60294) [ROCm] gfx950: use aiter.mqa_logits for the sparse indexer prefill
- [#69436](https://github.com/vllm-project/vllm/pull/69436) [Bugfix][Model] MiMo-V2.6: apply ViT attention sink as a softmax-only logit
- [#71226](https://github.com/vllm-project/vllm/pull/71226) [Model][Muse Spark] Run online-quantized experts on TRT-LLM MoE under MegaMoE
- [#71302](https://github.com/vllm-project/vllm/pull/71302) [Bugfix][Elastic EP] Pass defer_finalize when rebuilding Triton experts on scale
- [#70345](https://github.com/vllm-project/vllm/pull/70345) [Bugfix][Transformers backend] Load quantized checkpoints of modules the converters split
- [#65510](https://github.com/vllm-project/vllm/pull/65510) [Mamba] Store ReplaySSM ring trackers in the Mamba page for Mamba2 and GDN; put the dt ring last
- [#69078](https://github.com/vllm-project/vllm/pull/69078) [Bugfix][Multimodal] Validate image file sizes before loading
- [#64621](https://github.com/vllm-project/vllm/pull/64621) [Perf][GDN] Use FlashInfer's regular prefill route for short batches
- [#67930](https://github.com/vllm-project/vllm/pull/67930) [Doc][ROCm] DeepSeek-V4.1-Flash: enable adaptive DSpark verification on MI300X, MI325X, MI350X and MI355X
- [#66993](https://github.com/vllm-project/vllm/pull/66993) [Bugfix] Fix FlashAttention DiffKV DCP output shape
- [#71029](https://github.com/vllm-project/vllm/pull/71029) [Rust Frontend] Accept metadata-only generate features with remote prefill KV
- [#71072](https://github.com/vllm-project/vllm/pull/71072) [Bugfix][Perf] Ignore non-shape EPLB config fields in FlashInfer autotune cache hash
- [#50677](https://github.com/vllm-project/vllm/pull/50677) [Bugfix][Benchmarks] Count tokens, not chunks, in peak output throughput
- [#61276](https://github.com/vllm-project/vllm/pull/61276) [Transformers backend] Run the output head of causal models
- [#71319](https://github.com/vllm-project/vllm/pull/71319) [Misc] Ignore docstring backtick reformatting in `git blame`
- [#51626](https://github.com/vllm-project/vllm/pull/51626) [Bugfix] Fix common_broadcastable_dtype returning a lossy dtype
- [#70838](https://github.com/vllm-project/vllm/pull/70838) [Core][Mamba] Retain decode states at common cache-block boundaries
- [#71250](https://github.com/vllm-project/vllm/pull/71250) [Bugfix][Multimodal] Add image/video patch features to token embeddings in Molmo2
- [#71022](https://github.com/vllm-project/vllm/pull/71022) [Refactor][OpenAI] Extract shared integer input validation helper
- [#66959](https://github.com/vllm-project/vllm/pull/66959) [Bugfix][KV Offload] Keep shared sliding-window blocks offloadable
- [#70140](https://github.com/vllm-project/vllm/pull/70140) [Bugfix][Transformers backend] Count image rows with the request's processor kwargs
- [#69357](https://github.com/vllm-project/vllm/pull/69357) [Frontend] Add multimodal options to offline pooling APIs.
- [#71137](https://github.com/vllm-project/vllm/pull/71137) [Bugfix][Tracing] Make is_tracing_available() call the backend checks
- [#68753](https://github.com/vllm-project/vllm/pull/68753) [XPU][Tests] Enable 4 new tests on XPU
- [#71242](https://github.com/vllm-project/vllm/pull/71242) [Bugfix][Qwen4Exp] Align QSA raw-key ring capacity to a power of two
- [#71088](https://github.com/vllm-project/vllm/pull/71088) [Bugfix][Mistral] Skip KV-cache quantization params in the Mistral Large 4 loader check
- [#70488](https://github.com/vllm-project/vllm/pull/70488) [XPU][BI] Enable block-wise FP8 W8A8 batch invariance
- [#70759](https://github.com/vllm-project/vllm/pull/70759) [KV Offload] Replace get_load_source with commit_hits
- [#69936](https://github.com/vllm-project/vllm/pull/69936) [Kernel][Perf] Add fused MoE FP8 config for Kimi-VL-A3B-Thinking-2506/Moonlight-16B-A3B/DeepSeek-V2-Lite/DeepSeek-OCR on Spark
- [#66621](https://github.com/vllm-project/vllm/pull/66621) [Kernel][Perf] Add fused MoE FP8 config for DeepSeek-V2-Lite on RTX 5090
- [#59573](https://github.com/vllm-project/vllm/pull/59573) [Bugfix][KV Offload] Preserve other writers temporary files on open failure
- [#69348](https://github.com/vllm-project/vllm/pull/69348) [Bugfix][KV Offloading] Size CPU offload chunks by the largest pipeline stage
- [#70583](https://github.com/vllm-project/vllm/pull/70583) [Bugfix] Keep the leading space in logprob tokens for normalizer-marked SentencePiece tokenizers
- [#69541](https://github.com/vllm-project/vllm/pull/69541) [ROCm][Perf] Skip chunked-context metadata in ROCM_AITER_FA builders whose layers are all sliding-window
- [#70974](https://github.com/vllm-project/vllm/pull/70974) [MM] Support mm_device_do_normalize for CLIP
- [#71056](https://github.com/vllm-project/vllm/pull/71056) [ROCm][Bugfix][MoRIIO] Allow circular-buffer groups without mamba in WRITE mode
- [#71257](https://github.com/vllm-project/vllm/pull/71257) [Bugfix][Multimodal] Fix MiniCPM-V 4.7 startup crash (cuda/cpu mismatch) in varlen vit_merger
- [#71061](https://github.com/vllm-project/vllm/pull/71061) [Bugfix][Frontend] Reject out-of-range top_k and stream_interval with 400, bound n in the OpenAPI schema test
- [#70109](https://github.com/vllm-project/vllm/pull/70109) [Bench] Add PrefillBenchConnector for long-prefix prefill
- [#71243](https://github.com/vllm-project/vllm/pull/71243) [Rust Frontend] Classify unfetchable media as `ErrorKind::Unprocessable`
- [#71270](https://github.com/vllm-project/vllm/pull/71270) [Rust Frontend] Generalize `Tokenizer` encoding over an added-token policy
- [#67580](https://github.com/vllm-project/vllm/pull/67580) [ROCm][Perf][Muse Spark] Add MI350P fused-MoE config for E=64,N=4096
- [#71019](https://github.com/vllm-project/vllm/pull/71019) [Rust Frontend][DeepSeek V4] Encode special-token spellings in client text as plain text
- [#65192](https://github.com/vllm-project/vllm/pull/65192) [Bugfix][Distributed] Raise a clear error when FlashInfer PCIe IPC all-reduce lacks CUDA peer access
- [#70985](https://github.com/vllm-project/vllm/pull/70985) [MM] Support mm_device_do_normalize for SigLIP
- [#71207](https://github.com/vllm-project/vllm/pull/71207) [CI][Multimodal] Re-enable the Ultravox audio comparison on Transformers v5
- [#71095](https://github.com/vllm-project/vllm/pull/71095) [Rust Frontend] Parse gpt-oss output with a Harmony unified parser and drop `oss-harmony`
- [#71094](https://github.com/vllm-project/vllm/pull/71094) [Rust Frontend] Render gpt-oss Harmony prompts with a native token writer

#### 🐛 New Issues
- [#71199](https://github.com/vllm-project/vllm/issues/71199) [Bug]: Device-side multimodal normalization can round differently from the Hugging Face processor `multi-modality` 💬5
- [#71119](https://github.com/vllm-project/vllm/issues/71119) [Bug]: Startup hangs with --enable-eplb + MTP speculative decoding + pipeline parallelism (Qwen3-Next-80B-A3B-Instruct-FP8, no error, ends in 600 s engine-ready timeout) `speculative-decoding` `qwen` `quantization` 💬5
- [#71164](https://github.com/vllm-project/vllm/issues/71164) [Bug]: With AOT compile, a warm start computes a new torch.compile cache dir for the main model: traced_files differ between the first-compile and AOT-load paths `torch.compile` 💬4
- [#71281](https://github.com/vllm-project/vllm/issues/71281) [Bug][KV Connector] Mooncake PD with one-sided MTP derives incompatible hybrid KV layouts 💬3
- [#71307](https://github.com/vllm-project/vllm/issues/71307) [Bug]: Inkling streaming tool parser drops the last argument value when an earlier top-level argument is a number or boolean `tool-calling` `inkling` 💬3
- [#71273](https://github.com/vllm-project/vllm/issues/71273) [Tracking] Context Parallelism (PCP / DCP) Feature Parity & Performance Roadmap 💬3
- [#71220](https://github.com/vllm-project/vllm/issues/71220) [Bug]: MiniMax-M3.1-Flash default image resize diverges from the checkpoint after #64111, affecting RL rollout probabilities `minimax` 💬3
- [#71332](https://github.com/vllm-project/vllm/issues/71332) [Bug]: /v1/systemone ignores the configured video decoder `bug` 💬2
- [#71338](https://github.com/vllm-project/vllm/issues/71338) [Bug]: mimo tool parser silently drops arguments written as a JSON object inside <function=…>, returning "arguments": "{}" `bug` `tool-calling` 💬2
- [#71291](https://github.com/vllm-project/vllm/issues/71291) [Bug]: gfx1250 image build skips TLS certificate verification for two bundled scripts `rocm` 💬2
- [#71268](https://github.com/vllm-project/vllm/issues/71268) [Bug]: Abrupt throughput drop and TTFT spike for Kimi-K3.1-Pro with MooncakeStore as concurrency increases `bug` `kimi` 💬1
- [#71216](https://github.com/vllm-project/vllm/issues/71216) [Bug]: Anthropic /v1/messages/count_tokens uses the generation cache for images 💬2
- [#71153](https://github.com/vllm-project/vllm/issues/71153) [RFC]: Model-based exploration of asynchronous request lifecycle invariants 💬1
- [#71342](https://github.com/vllm-project/vllm/issues/71342) [Bug]: Pixtral load_weights silently skips the projector and leaves vision q/k RoPE-permuted when reading HF-format shards (Ministral-3 reads images as noise) `mistral` 💬1
- [#71310](https://github.com/vllm-project/vllm/issues/71310) [Feature]: Fused kernel for `Mixer2RMSNormGated` with `n_groups > 1` (currently always `forward_native`; 14.6% of a NemotronH decode step on MI355X) `rocm` 💬1
- [#71297](https://github.com/vllm-project/vllm/issues/71297) [Feature]: serve a LoRA adapter under several names, like the base model `feature request` 💬1
- [#71256](https://github.com/vllm-project/vllm/issues/71256) [Bug]: MiniCPM-V 4.7 crashes on startup with RuntimeError (cuda:0 vs cpu) in minicpmv4_6.py varlen vit_merger path `rocm` 💬1
- [#71269](https://github.com/vllm-project/vllm/issues/71269) [Feature]: Silent HTTP 404 on POST /reset_prefix_cache Without VLLM_SERVER_DEV_MODE=1 Contaminates Multi-Concurrency TTFT Sweeps by 23.2%–31.1% in vLLM V1 (v0.34.0) `feature request` 💬1
- [#71262](https://github.com/vllm-project/vllm/issues/71262) [Bug]: bench sweep can benchmark an existing server after the launched process fails to bind 💬1
- [#71230](https://github.com/vllm-project/vllm/issues/71230) [CI Failure]: (L4) and (H100) steps that download gated models fail with HF 401 since 2026-12-01 `ci-failure` 💬1
- [#71157](https://github.com/vllm-project/vllm/issues/71157) [Performance]: Inkling 2 renderer loses long-prefix reuse when tool_choice changes across tool turns `tool-calling` `inkling` 💬1
- [#71165](https://github.com/vllm-project/vllm/issues/71165) [Bug]: Ray DP engine actors don't receive the platform's additional_env_vars (CoreEngineActorManager omits additional_vars) 💬1
- [#71135](https://github.com/vllm-project/vllm/issues/71135) [Bug]: DeepSeek DSML streaming sends invalid JSON when arguments are wrapped in a string="true" "arguments" parameter `deepseek` 💬1
- [#71354](https://github.com/vllm-project/vllm/issues/71354) [RFC]: Bounded quarantine and safe reclamation for unresolved KV stores
- [#71347](https://github.com/vllm-project/vllm/issues/71347) [Bug] Marlin Split-K (use_atomic_add=true): CTA 0 unlocks locks[locks_off] via relaxed store without GPU-scope release fence after zeroing global C `quantization`
- [#71346](https://github.com/vllm-project/vllm/issues/71346) [Bug] minimax_reduce_rms_kernel_lamport: OOB workspace clear via comm.update(size_q * NRanks), broken TP=16 QK fallback, and SMEM WAR race `minimax`
- [#71327](https://github.com/vllm-project/vllm/issues/71327) [Bug]: CPU split-KV changes greedy output on a prefix-cache hit
- [#71324](https://github.com/vllm-project/vllm/issues/71324) [Feature]: Machine-readable collect-env reports for benchmark artifacts
- [#71320](https://github.com/vllm-project/vllm/issues/71320) [RFC]: Bind backend-owned KV cache views when a layer receives its cache `quantization`
- [#71311](https://github.com/vllm-project/vllm/issues/71311) [Bug]: Multiproc executor hangs forever at start-up when one TP worker raises during a collective RPC
- [#71292](https://github.com/vllm-project/vllm/issues/71292) [Bug]: gRPC trace exporter sets insecure=True when an OTLP endpoint is configured
- [#71280](https://github.com/vllm-project/vllm/issues/71280) [Bug]: bench serve omits queue-inclusive E2E latency for ramp-up and timed trace replay
- [#71275](https://github.com/vllm-project/vllm/issues/71275) [Performance]: Closed-Loop Realized-τ Circuit Breaker for V1 EAGLE-3 Speculative Decoding under Non-English / Domain-Mismatched & XGrammar Structured Workloads `performance` `structured-output` `speculative-decoding` `quantization`
- [#71247](https://github.com/vllm-project/vllm/issues/71247) [Feature]: Multi-turn conversation benchmarking in vllm bench serve `feature request`
- [#71235](https://github.com/vllm-project/vllm/issues/71235) [Bug]: Repeated Ctrl+C interrupts process cleanup and leaves EngineCore holding model-download locks
- [#71222](https://github.com/vllm-project/vllm/issues/71222) [Feature]: Step5 (stepfun-ai/Step-5-Preview) DSA attention backend rejects SM120 — three gates, one of them in FlashInfer
- [#71219](https://github.com/vllm-project/vllm/issues/71219) [Bug]: MiniMax-M3.1-Flash default image resize diverges from the checkpoint after #64111, affecting RL rollout probabilities `minimax`
- [#71214](https://github.com/vllm-project/vllm/issues/71214) [Bug]: Anthropic /v1/messages/count_tokens uses the generation cache for images
- [#71213](https://github.com/vllm-project/vllm/issues/71213) [XPU] Track Ray release containing ray-project/ray#67732 (Level Zero GPU detection instead of dpctl)
- [#71198](https://github.com/vllm-project/vllm/issues/71198) Leonardo
- [#71186](https://github.com/vllm-project/vllm/issues/71186) [Bug] Pooling model hangs forever at startup on GB10 (sm_121): engine core blocked in futex_do_wait, GPU utilization 0% `pooling`
- [#71161](https://github.com/vllm-project/vllm/issues/71161) [Bug]: dots tool parser ignores `$ref` pointers outside `#/$defs/` (pydantic v1 `definitions`) `tool-calling`
- [#71160](https://github.com/vllm-project/vllm/issues/71160) [Bug]: step3 tool parser returns `$ref` arguments as strings `tool-calling`
- [#71159](https://github.com/vllm-project/vllm/issues/71159) [RFC]: GPU-side confidence-gated early stopping (DeepConf) in Model Runner V2
- [#71142](https://github.com/vllm-project/vllm/issues/71142) [Bug]: Qwen3.8-27B NVFP4 MTP3 final KV admission fails at36k on RTX5090 `qwen` `quantization`
- [#71139](https://github.com/vllm-project/vllm/issues/71139) [RFC]: [KV Offload] DmaBufOffloadingSpec: direct device <-> NVMe offloading through dma-buf `RFC`
- [#71134](https://github.com/vllm-project/vllm/issues/71134) [Performance]: MiniMax M3.1 VR & GB perf PR tracker `performance` `minimax`
- [#71127](https://github.com/vllm-project/vllm/issues/71127) [Bug]: hy_v3 tool parser returns `$ref` and `allOf` arguments as strings `tool-calling`
- [#71126](https://github.com/vllm-project/vllm/issues/71126) [Performance] Reuse pinned MRV2 sampling output buffers
- [#71122](https://github.com/vllm-project/vllm/issues/71122) [Performance] Reuse MRV2 logprob normalization scans for sampled-token ranks

#### 🔒 Closed Issues
- [#47753](https://github.com/vllm-project/vllm/issues/47753) [Rust Frontend][RFC] Anthropic Messages API: /v1/messages and /v1/messages/count_tokens
- [#50821](https://github.com/vllm-project/vllm/issues/50821) [Bug]: Native CPU offloading can compute inconsistent num_cpu_blocks across PP ranks
- [#71026](https://github.com/vllm-project/vllm/issues/71026) [Bug]: Qwen3.8-27B (qwen3_5, hybrid GDN) greedy decode emits constant repeated garbage on sm120; MTP acceptance stays at 0%
- [#61131](https://github.com/vllm-project/vllm/issues/61131) [Bug]: CPU without Triton: slot-mapping fallback has a stale signature after #57169, V1 inference fails on the first forward step
- [#66991](https://github.com/vllm-project/vllm/issues/66991) [Feature]: EC events: publish encoder cache presence and eviction from the EC connector
- [#69914](https://github.com/vllm-project/vllm/issues/69914) [CI][ROCm] Cut the ROCm image build from 7 to ~4 min with build-agent changes
- [#70578](https://github.com/vllm-project/vllm/issues/70578) [Bug]: Logprob token strings drop the leading space for Phi-3, Zephyr and LLaVA-1.5 tokenizers
- [#71256](https://github.com/vllm-project/vllm/issues/71256) [Bug]: MiniCPM-V 4.7 crashes on startup with RuntimeError (cuda:0 vs cpu) in minicpmv4_6.py varlen vit_merger path
- [#70537](https://github.com/vllm-project/vllm/issues/70537) [Bug]: Qwen3.8-Flash-Next BF16 fails to load on v0.34.0 (input_mix_weight_down_block_inject.weight.2 not initialized)
- [#60004](https://github.com/vllm-project/vllm/issues/60004) [Bug]: OffloadingConnector with LHBNC returns wrong output on CPU hits
- [#71324](https://github.com/vllm-project/vllm/issues/71324) [Feature]: Machine-readable collect-env reports for benchmark artifacts
- [#71219](https://github.com/vllm-project/vllm/issues/71219) [Bug]: MiniMax-M3.1-Flash default image resize diverges from the checkpoint after #64111, affecting RL rollout probabilities
- [#71214](https://github.com/vllm-project/vllm/issues/71214) [Bug]: Anthropic /v1/messages/count_tokens uses the generation cache for images
- [#71198](https://github.com/vllm-project/vllm/issues/71198) Leonardo

### SGLang (`sgl-project/sglang`)

**Stars:** 39,302 · **Open issues:** 7,721 · **Last push:** <1h ago

No new releases were made in SGLang over the last 24 hours. Significant development included the merging of several fixes and performance improvements such as the enhancement of the scheduler to send the last decode output before prefix-cache insertion, and the restoration of the tokenizer normalizer in the hf_transformers module following a class rebuild. Additionally, there were crucial bug fixes addressing issues with the `hicache_storage_backend` and GLM-5.3-Flash-Mix AWQ-Marlin, which experienced a weight-load failure. Notably, a new bug was reported regarding a crash when using the `hicache_storage_backend` with a plain `RadixCache`, indicating a deeper issue that may require immediate attention.

#### ✅ Merged PRs
- [#50051](https://github.com/sgl-project/sglang/pull/50051) [Perf] scheduler: Send the last decode output before the prefix-cache insert
- [#52162](https://github.com/sgl-project/sglang/pull/52162) [Fix] diffusion/flux3: Load diffusers-format FLUX.3 LoRAs
- [#52942](https://github.com/sgl-project/sglang/pull/52942) [Fix] diffusion/pi05: Validate dtype early and align core precision
- [#53168](https://github.com/sgl-project/sglang/pull/53168) [Feat] srt: Run a model's layer stack over one cache-free prefill
- [#54461](https://github.com/sgl-project/sglang/pull/54461) [Fix] diffusion/MAGI: Serve requests on a pipeline without guidance
- [#53496](https://github.com/sgl-project/sglang/pull/53496) [Fix] hf_transformers: Restore the tokenizer normalizer a v5 class rebuilds away
- [#54714](https://github.com/sgl-project/sglang/pull/54714) [Fix] dflash: Fix sparse verify after the SamplingPipeline bind_verify rename
- [#54439](https://github.com/sgl-project/sglang/pull/54439) [Fix] flashinfer-autotune: Stop discarding the autotune cache when per-rank caches differ
- [#50828](https://github.com/sgl-project/sglang/pull/50828) [Refactor] jit: Share quant helpers, drop dead code, specialize JIT modules and move host checks to TensorMatcher
- [#53996](https://github.com/sgl-project/sglang/pull/53996) [Fix] rust_extensions: Bound the Rust toolchain query so a stuck rustup cannot hang startup
- [#50244](https://github.com/sgl-project/sglang/pull/50244) [Perf] DFLASH: Verify top-k sampled batches on the all-gathered top-k support (opt-in)
- [#54636](https://github.com/sgl-project/sglang/pull/54636) [Fix] cuda-graph: Preserve request IDs in prefill replay
- [#54453](https://github.com/sgl-project/sglang/pull/54453) [Fix] tests: Read the Qwen parity dataset rows from a downloaded shard
- [#53995](https://github.com/sgl-project/sglang/pull/53995) [Fix] mem_cache: Lease the trailing windows of the cross-rank agreed restore prefix
- [#52749](https://github.com/sgl-project/sglang/pull/52749) [Fix] [AMD] kda: Use a plain step loop in the fused verify kernel on ROCm
- [#50949](https://github.com/sgl-project/sglang/pull/50949) [Fix] [AMD] mxfp4_quant_rows: Make the scale column offset rank-1 for Triton 3.9
- [#50950](https://github.com/sgl-project/sglang/pull/50950) [Fix] [AMD] gluon: Use shared_memory_descriptor.reinterpret for Triton 3.9
- [#51127](https://github.com/sgl-project/sglang/pull/51127) [Perf] [AMD] GLM-5.3-Flash: Faster DSA k-pool indexer in MTP verify on gfx950
- [#48875](https://github.com/sgl-project/sglang/pull/48875) [Fix] [AMD] GLM-5.3-Flash: Let breakable prefill graphs replay cached-prefix extends
- [#34394](https://github.com/sgl-project/sglang/pull/34394) [Perf] [AMD] dsa: Merge indexer wk and weights_proj
- [#51720](https://github.com/sgl-project/sglang/pull/51720) [Fix] pd: Agree on requested abort vs error across PP and attention CP ranks
- [#52758](https://github.com/sgl-project/sglang/pull/52758) [Fix] hf_transformers: Atomically publish cached dynamic module files
- [#50352](https://github.com/sgl-project/sglang/pull/50352) [Perf] [NVIDIA] fp8: Add Triton block-fp8 GEMM configs for RTX PRO 6000 Server Edition
- [#54597](https://github.com/sgl-project/sglang/pull/54597) [Fix] test: Use the non-speculative algorithm in the multimodal routed-expert test
- [#54612](https://github.com/sgl-project/sglang/pull/54612) [Fix] [AMD] hicache: Bound hipHostMalloc host pools by the free GTT
- [#53035](https://github.com/sgl-project/sglang/pull/53035) [Fix] connector: Handle paginated S3 object listings
- [#54619](https://github.com/sgl-project/sglang/pull/54619) [Doc] [AMD] GLM-5.2: Restore the MI355X MXFP4 Gluon recipe

#### 🐛 New Issues
- [#54694](https://github.com/sgl-project/sglang/issues/54694) [Bug] Kimi-K3 strict tool calls: string arguments with minLength/maxLength can contain <|close|>, so the <|close|>tools<|sep|> stop truncates the call 💬2
- [#54655](https://github.com/sgl-project/sglang/issues/54655) [Feature] PD disaggregation: allow prefill requests with bootstrap_room and unset bootstrap_host 💬1
- [#54725](https://github.com/sgl-project/sglang/issues/54725) [Bug] Crash when `hicache_storage_backend` is set but the tree cache is a plain `RadixCache`: `'RadixCache' object has no attribute 'hicache_storage_pass_prefix_keys'` 💬1
- [#54626](https://github.com/sgl-project/sglang/issues/54626) [Bug] With --allow-auto-truncate, an over-long multi-item /v1/score request crashes the server 💬1
- [#54570](https://github.com/sgl-project/sglang/issues/54570) [Bug] GLM-5.3-Flash-Mix AWQ-Marlin: degenerate output and weight-load failure on main 💬1
- [#54740](https://github.com/sgl-project/sglang/issues/54740) [Bug] DeepSeek-V4/V4.1: `chat_template_kwargs.enable_thinking` / `thinking_mode` are ignored
- [#54737](https://github.com/sgl-project/sglang/issues/54737) [Bug] NaN poisoning on 0-length / empty-split KV in merge_state_kernel & decode_attention.py + int32 KV-cache offset overflow >= 2^31 elements
- [#54727](https://github.com/sgl-project/sglang/issues/54727) [Bug] `speculative_algorithm="NONE"` is treated as enabled and crashes during startup or first output
- [#54724](https://github.com/sgl-project/sglang/issues/54724) [Bug] DFlashWorkerV2 and DSparkWorkerV2 capture speculative sampling masks from pre-adjust logits/sampling_info
- [#54723](https://github.com/sgl-project/sglang/issues/54723) [Bug] PyTorch top-p cutoff drops/keeps boundary tokens inconsistently with preceding CDF (sampler.py / uno_utils.py)
- [#54722](https://github.com/sgl-project/sglang/issues/54722) [Bug] `--attention-backend aiter` without aiter installed fails deep in forward with `NameError` instead of a clear startup error
- [#54711](https://github.com/sgl-project/sglang/issues/54711) [CI] test_dflash_logits.py fails on main: SamplingPipeline has no attribute plan_verify
- [#54717](https://github.com/sgl-project/sglang/issues/54717) [Feature] Move blocking video preprocessing off the asyncio event loop for Qwen-VL, ERNIE 4.5 VL, and MiMo V2
- [#54713](https://github.com/sgl-project/sglang/issues/54713) [Bug] Dense AWQ Marlin GEMM intermittently returns incorrect results on SM86
- [#54705](https://github.com/sgl-project/sglang/issues/54705) [Feature] KV events: let a subscriber ask the engine for a snapshot of its cache state
- [#54630](https://github.com/sgl-project/sglang/issues/54630) [Bug] v0.5.23: align TVM-FFI stream during FlashInfer autotuning without upgrading FlashInfer
- [#54592](https://github.com/sgl-project/sglang/issues/54592) [Bug] multimodal: Per-request media cache_salt (#47120) wipes KV prefix cache on every multi-turn image append (fixed by #54426)
- [#54545](https://github.com/sgl-project/sglang/issues/54545) [Feature] [MLX] Book KV slots on chained decode steps so answers reach the prefix cache
- [#54553](https://github.com/sgl-project/sglang/issues/54553) [Feature] RFC: Bind pre-published embedding tables in Unified Engram Storage
- [#54537](https://github.com/sgl-project/sglang/issues/54537) [Bug] [Perf] gpt-oss-120b on H100: ~12% decode regression after #49660 switched the SM90 MXFP4 default from triton_kernel to flashinfer_mxfp4 (CUTLASS W4A16)
- [#54519](https://github.com/sgl-project/sglang/issues/54519) [Bug] GDN ReplaySSM can omit accepted recurrent updates when adaptive verify widens
- [#54488](https://github.com/sgl-project/sglang/issues/54488) [Feature] Consider TileLang as an optional kernel implementation path for Metal

#### 🔒 Closed Issues
- [#35003](https://github.com/sgl-project/sglang/issues/35003) AMD Development Roadmap (2026 Q3)
- [#37633](https://github.com/sgl-project/sglang/issues/37633) [Bug] CUDA illegal memory access in QSA extend forward at 8 concurrent requests; suppressed by CUDA_LAUNCH_BLOCKING=1 and --disable-overlap-schedule (Qwen3.8-Flash-Next-FP8, H20 TP8)
- [#38695](https://github.com/sgl-project/sglang/issues/38695) [Feature] Unify the MoE router GEMM behind one gate layer
- [#40320](https://github.com/sgl-project/sglang/issues/40320) [Bug] FlashInfer autotune cache is discarded every boot under MoE expert parallelism (EP>1): per-rank shapes never agree, so the fused-MoE tactic is re-drawn each start
- [#34974](https://github.com/sgl-project/sglang/issues/34974) [Bug] --enable-eplb + --speculative-algorithm DSPARK crashes during draft CUDA graph capture: on_select_experts scatter_add_ dimension mismatch (layer_idx=None)
- [#39886](https://github.com/sgl-project/sglang/issues/39886) [Bug] Potential DSpark startup hang from an unsynchronized CUDA graph memory check
- [#42143](https://github.com/sgl-project/sglang/issues/42143) [Bug] HarmonyParser streaming: arguments of a tool call on the analysis channel are emitted as reasoning
- [#42133](https://github.com/sgl-project/sglang/issues/42133) [Bug] Glm4MoeDetector changes string-typed argument values that look like JSON ("true" → "True", "1.50" → "1.5")
- [#39351](https://github.com/sgl-project/sglang/issues/39351) [Bug] [NPU][MoE] AscendTPDispatcher downcasts FP32 routing weights to the hidden-state dtype
- [#51651](https://github.com/sgl-project/sglang/issues/51651) [Bug] Qwen3.5-9B fails to start with --enable-torch-compile: decode CUDA graph capture OOMs at bs=32 on a multi-GB allocation
- [#42237](https://github.com/sgl-project/sglang/issues/42237) [Feature] Rust mm datapath: InternVL server-pipeline processor
- [#42222](https://github.com/sgl-project/sglang/issues/42222) [Bug] expert-distribution endpoints terminate the scheduler when expert_distribution_recorder_mode is unset
- [#42000](https://github.com/sgl-project/sglang/issues/42000) [Bug] Serving benchmark includes unmeasured zero TTFTs in latency statistics
- [#42188](https://github.com/sgl-project/sglang/issues/42188) [Bug] DSv4.1: text-only batches take `vision_topk()` on CUDA, skipping recorder and EPLB remap
- [#41852](https://github.com/sgl-project/sglang/issues/41852) [AMD][Diffusion] Add a FlyDSL attention path for gfx1151
- [#54711](https://github.com/sgl-project/sglang/issues/54711) [CI] test_dflash_logits.py fails on main: SamplingPipeline has no attribute plan_verify
- [#51271](https://github.com/sgl-project/sglang/issues/51271) [Bug] gc: Long-GC warning hook walks the whole heap three times inside the GC callback
- [#51828](https://github.com/sgl-project/sglang/issues/51828) [Bug] Gemma 4 malformed vision features reach model forward and terminate the scheduler

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 137,032 · **Open issues:** 2,744 · **Last push:** <1h ago

On December 3, 2026, llama.cpp released several updates, including b12927, which fixed grid-stride loop steps in the k_get_rows CUDA implementation to optimize thread performance, and b12926, which improved server functionality by avoiding re-verifying tokens during checkpoint replay at temperature zero. Important merged features included support for Amazon-FMR/Ergo and a new jinja bitmask input marking method. Among the new issues, a critical evaluation bug was reported regarding SYCL, indicating significant performance degradation when using expert tensors on specific hardware configurations. Additionally, discrepancies in model outputs were noted in the Qwen3-ASR integration, further highlighting the day's technical challenges.

#### 🚀 New Releases
- [b12927](https://github.com/ggml-org/llama.cpp/releases/tag/b12927) b12927
- [b12926](https://github.com/ggml-org/llama.cpp/releases/tag/b12926) b12926
- [b12925](https://github.com/ggml-org/llama.cpp/releases/tag/b12925) b12925
- [b12924](https://github.com/ggml-org/llama.cpp/releases/tag/b12924) b12924
- [b12923](https://github.com/ggml-org/llama.cpp/releases/tag/b12923) b12923
- [b12921](https://github.com/ggml-org/llama.cpp/releases/tag/b12921) b12921
- [b12919](https://github.com/ggml-org/llama.cpp/releases/tag/b12919) b12919
- [b12918](https://github.com/ggml-org/llama.cpp/releases/tag/b12918) b12918
- [b12917](https://github.com/ggml-org/llama.cpp/releases/tag/b12917) b12917
- [b12916](https://github.com/ggml-org/llama.cpp/releases/tag/b12916) b12916

#### ✅ Merged PRs
- [#33553](https://github.com/ggml-org/llama.cpp/pull/33553) jinja: use bitmask for input marking
- [#33485](https://github.com/ggml-org/llama.cpp/pull/33485) model: support Amazon-FMR/Ergo
- [#33539](https://github.com/ggml-org/llama.cpp/pull/33539) ui: navigate through typed routes, and let the dev proxy reach llama-server
- [#33505](https://github.com/ggml-org/llama.cpp/pull/33505) openvino: update to OV 2026.5, CI fixes, add model support, add mtmd support
- [#33172](https://github.com/ggml-org/llama.cpp/pull/33172) vulkan: add support for kv rows to Flash Attention
- [#29256](https://github.com/ggml-org/llama.cpp/pull/29256) SVE Implementation of gemv q6 k 8x8 q8 k
- [#33452](https://github.com/ggml-org/llama.cpp/pull/33452) ci : add RPC workflow
- [#33535](https://github.com/ggml-org/llama.cpp/pull/33535) ui: keep a single history entry in the installed app, so the edge swipe opens the sidebar
- [#33504](https://github.com/ggml-org/llama.cpp/pull/33504) CUDA: allow the short conv fusion when past is the state cell
- [#33510](https://github.com/ggml-org/llama.cpp/pull/33510) convert : recognize DeepSeek-V4 FP8 block scales in the scale check
- [#33226](https://github.com/ggml-org/llama.cpp/pull/33226) metal, vulkan : use Taylor series for metal ELU, EXPM1, XIELU and vulkan ELU
- [#33519](https://github.com/ggml-org/llama.cpp/pull/33519) test: fix mistral-large4 rope test randomly fails
- [#33512](https://github.com/ggml-org/llama.cpp/pull/33512) mtmd : emit the first Drama 3 streaming audio frame immediately
- [#33515](https://github.com/ggml-org/llama.cpp/pull/33515) webgpu: skip the expert slots with id -1 in mul_mat_scale (fix CI)
- [#33514](https://github.com/ggml-org/llama.cpp/pull/33514) common : add Olala chat parser
- [#33190](https://github.com/ggml-org/llama.cpp/pull/33190) ggml : fix supports_op input type checks (CPU, CUDA)
- [#33489](https://github.com/ggml-org/llama.cpp/pull/33489) ci : add HRX self-hosted runners
- [#33431](https://github.com/ggml-org/llama.cpp/pull/33431) ggml : rename the mul_mat scale arguments after their operands
- [#32532](https://github.com/ggml-org/llama.cpp/pull/32532) rpc : add SUPPORTS_OP command
- [#32957](https://github.com/ggml-org/llama.cpp/pull/32957) vulkan: update topk_moe to handle bias rather than clamp
- [#33383](https://github.com/ggml-org/llama.cpp/pull/33383) CUDA: reject non-contiguous src in XIELU and LEAKY_RELU supports_op
- [#33384](https://github.com/ggml-org/llama.cpp/pull/33384) CUDA: do not use __restrict__ in FA vec helpers with PDL
- [#33140](https://github.com/ggml-org/llama.cpp/pull/33140) CUDA: fix grid-stride loop step in k_get_rows
- [#33373](https://github.com/ggml-org/llama.cpp/pull/33373) server : avoid re-verifying tokens on checkpoint replay at temp 0
- [#33156](https://github.com/ggml-org/llama.cpp/pull/33156) app: set distinct PDB_NAME for llama-app
- [#33497](https://github.com/ggml-org/llama.cpp/pull/33497) hexagon: F8_E4M3 scale fixes
- [#32703](https://github.com/ggml-org/llama.cpp/pull/32703) sycl: extend K-type validation to V-types for flash attention
- [#32610](https://github.com/ggml-org/llama.cpp/pull/32610) CUDA: few-row MMQ for NVFP4
- [#33305](https://github.com/ggml-org/llama.cpp/pull/33305) llama : refactor decision model api
- [#33407](https://github.com/ggml-org/llama.cpp/pull/33407) ggml-hexagon: spread IQ2_XXS grid gathers over 16 VTCM copies
- [#33354](https://github.com/ggml-org/llama.cpp/pull/33354) model: add clef-omni
- [#25479](https://github.com/ggml-org/llama.cpp/pull/25479) ggml-cuda : optimize mmvq nwarps for Pascal DP4A
- [#33461](https://github.com/ggml-org/llama.cpp/pull/33461) jinja : support Unicode whitespace and multi-byte chars in strip/trim

#### 🐛 New Issues
- [#33494](https://github.com/ggml-org/llama.cpp/issues/33494) Eval bug: SYCL: Gemma 4 26B-A4B expert tensors placed on the CPU between b12808 and b12888 (scaled MUL_MAT_ID, #28898?), prompt processing 10x slower on Arc Pro B70 `bug-unconfirmed` 💬2
- [#33526](https://github.com/ggml-org/llama.cpp/issues/33526) Qwen3-ASR (arch=qwen3) outputs garbage when input embeddings are injected via llama_batch_ext_add_embd — same weights/token sequence work correctly in transformers 💬1
- [#33508](https://github.com/ggml-org/llama.cpp/issues/33508) Misc. bug: convert_hf_to_gguf.py rejects DeepSeek-V4 / V4.1 FP8 checkpoints since #28898 `bug-unconfirmed` 💬1
- [#33517](https://github.com/ggml-org/llama.cpp/issues/33517) Misc. bug: [Webui] Clicking an image on a chat opens a different image `bug-unconfirmed` 💬1
- [#33491](https://github.com/ggml-org/llama.cpp/issues/33491) Eval bug: Loading large models locks up on ROCm machines with more VRAM than system RAM `bug-unconfirmed` 💬1
- [#33547](https://github.com/ggml-org/llama.cpp/issues/33547) Misc. bug: gguf-set-metadata cannot set a bool field to false
- [#33546](https://github.com/ggml-org/llama.cpp/issues/33546) Misc. bug: Metal: FA vec decode with head size 256 is ~2.3x slower on M4 at long context since #29075
- [#33542](https://github.com/ggml-org/llama.cpp/issues/33542) ngram-mod: slots are shared without a key check, so long prompts lose or get wrong continuations (and the result depends on the token ids)
- [#33518](https://github.com/ggml-org/llama.cpp/issues/33518) Feature Request: Allow all slots to roll back to recent tokens in SWA without using checkpoints `enhancement`
- [#33536](https://github.com/ggml-org/llama.cpp/issues/33536) Eval bug: SYCL: XMX-ESIMD multi-column path (#29864) cuts 2-slot decode throughput with draft-mtp by ~25% on Arc Pro B60
- [#33529](https://github.com/ggml-org/llama.cpp/issues/33529) Feature Request: Support MinimaLabs KLM-1.6-Chat
- [#33523](https://github.com/ggml-org/llama.cpp/issues/33523) Feature Request: download a model's new version while it's loaded `enhancement`
- [#33522](https://github.com/ggml-org/llama.cpp/issues/33522) Feature Request: separate `POST /models` errors for a gated repo, a missing repo and a missing quant `enhancement`
- [#33521](https://github.com/ggml-org/llama.cpp/issues/33521) Feature Request: download each file over parallel range requests `enhancement`
- [#33513](https://github.com/ggml-org/llama.cpp/issues/33513) Feature Request: Support /v1/extraction -> Cloudflare Clairic / Clairic-flash System-One extraction models `enhancement`
- [#33503](https://github.com/ggml-org/llama.cpp/issues/33503) CUDA: batch 2-3 slower than batch 4 on H100/GH200 (Q4_K_M) `enhancement`
- [#33501](https://github.com/ggml-org/llama.cpp/issues/33501) Eval bug: DeepSeek-V2/V3 conversion ignores topk_method, rope_interleave and the HF-native sigmoid gating; YaRN scale is applied twice without mscale keys
- [#33499](https://github.com/ggml-org/llama.cpp/issues/33499) [Vulkan] inkling2_loop multi-GPU layer split: 25 GB compute buffer allocated on first device, OOM fallback, weights pile onto one GPU
- [#33498](https://github.com/ggml-org/llama.cpp/issues/33498) Eval bug: `bug-unconfirmed`
- [#33486](https://github.com/ggml-org/llama.cpp/issues/33486) Misc. bug: convert_hf_to_gguf.py fails with "ValueError: unsupported Decision 3.0 configuration" for vllm-sr/d3-turbo `bug-unconfirmed`
- [#33480](https://github.com/ggml-org/llama.cpp/issues/33480) Eval bug: RTX 2060 Mobile (Turing): CUDA "illegal instruction" (Xid 13 on all SMs) and Vulkan hang at the first decode after a long prompt, latest master; hardware verified healthy `bug-unconfirmed`
- [#33477](https://github.com/ggml-org/llama.cpp/issues/33477) [Bug] deepseek2-ocr returns an empty message on master 945245276; same files work on fork build 8664-95cc56658

#### 🔒 Closed Issues
- [#24295](https://github.com/ggml-org/llama.cpp/issues/24295) Responses API: silently drops 'namespace' and 'web_search' tool types → Codex CLI MCP tools unreachable
- [#30784](https://github.com/ggml-org/llama.cpp/issues/30784) Misc. bug: CUDA FA stream-k block count not a multiple of ntiles_dst on RTX 5090 (170 SMs) → long-context prefill 10–13% slower than RTX 4090 (+37–40% when fixed)
- [#30735](https://github.com/ggml-org/llama.cpp/issues/30735) Eval bug: Beam-1.0-501B-A23B-GGUF outputs within thinking block
- [#33184](https://github.com/ggml-org/llama.cpp/issues/33184) Misc. bug: GGML_ASSERT at ggml-backend-meta.cpp:1171 — Qwen3.8 (GDN) model, `--split-mode tensor`, 2x Arc Pro B60, SYCL
- [#30276](https://github.com/ggml-org/llama.cpp/issues/30276) Performance cliff: c=262144 with n_parallel>=4 collapses decode throughput (~5x) while np<=2 is fine
- [#30654](https://github.com/ggml-org/llama.cpp/issues/30654) quantized MUL_MAT gives wrong results on Adreno 840 while the same cases pass on Intel Arc
- [#33526](https://github.com/ggml-org/llama.cpp/issues/33526) Qwen3-ASR (arch=qwen3) outputs garbage when input embeddings are injected via llama_batch_ext_add_embd — same weights/token sequence work correctly in transformers
- [#33508](https://github.com/ggml-org/llama.cpp/issues/33508) Misc. bug: convert_hf_to_gguf.py rejects DeepSeek-V4 / V4.1 FP8 checkpoints since #28898
- [#33126](https://github.com/ggml-org/llama.cpp/issues/33126) server: draft-mtp acceptance halved on v1.1.0 (Gemma-4 26B-A4B + MTP head, CUDA) — target output byte-identical, draft proposals diverge
- [#30667](https://github.com/ggml-org/llama.cpp/issues/30667) Misc. bug: Some browsers have web search tools, other don't have them.
- [#30771](https://github.com/ggml-org/llama.cpp/issues/30771) Eval bug: sabafallah/DeepSeek-OCR-2-GGUF
- [#32974](https://github.com/ggml-org/llama.cpp/issues/32974) Feature Request: support Cloudflare/clef-omni on /v1/systemone
- [#32479](https://github.com/ggml-org/llama.cpp/issues/32479) Misc. bug: jinja: trim / strip() only strip ASCII whitespace and match custom chars bytewise, diverging from Python Jinja2
- [#33424](https://github.com/ggml-org/llama.cpp/issues/33424) Inkling 2 Mini CUDA decode ~10% slower since #30139 (short conv fusion no longer matches)
- [#33224](https://github.com/ggml-org/llama.cpp/issues/33224) Misc. bug: On Metal, elu operation is inaccurate for small negative inputs
- [#33358](https://github.com/ggml-org/llama.cpp/issues/33358) cuda/hip: early return before __syncthreads() in topk_moe_cuda on partially filled blocks (currently only worked around for MUSA)
- [#33200](https://github.com/ggml-org/llama.cpp/issues/33200) Eval bug: CUDA supports_op returns true for non-contiguous XIELU / LEAKY_RELU views then aborts with GGML_ASSERT

### Ollama (`ollama/ollama`)

**Stars:** 188,872 · **Open issues:** 4,916 · **Last push:** <1h ago

On December 3, 2026, Ollama saw no new releases but included several significant updates through merged pull requests. Key changes were made with version bumps for MLX and llama.cpp, specifically moving to version b12910, while improvements to the ChatGPT process timeout tests and cache stability were implemented in the launch and mlxrunner components, respectively. A notable fix addressed an issue with the Gemma 4 tool calls that were missing a closing brace. Among new issues, the inkling2 parser was reported to reject tool names containing "__", which impacts all Home Assistant tools and has drawn attention from the community. Overall, the day focused on stability and incremental improvements within the platform.

#### ✅ Merged PRs
- [#20077](https://github.com/ollama/ollama/pull/20077) generate unique OpenAI completion response IDs
- [#20088](https://github.com/ollama/ollama/pull/20088) MLX: version bump
- [#20086](https://github.com/ollama/ollama/pull/20086) llama.cpp: version bump b12910
- [#20049](https://github.com/ollama/ollama/pull/20049) model/parsers: repair Gemma 4 tool calls missing a "}" in an array
- [#20073](https://github.com/ollama/ollama/pull/20073) launch: stabilize ChatGPT process timeout tests
- [#20053](https://github.com/ollama/ollama/pull/20053) mlxrunner: stabilize cache and decoder unit tests

#### 🐛 New Issues
- [#20079](https://github.com/ollama/ollama/issues/20079) inkling2 parser rejects tool names containing "__" (breaks all Home Assistant tools) `bug` 💬1
- [#20097](https://github.com/ollama/ollama/issues/20097) CLI /set nohistory still buffers prompts in memory and persists them if history is re-enabled in the same session
- [#20096](https://github.com/ollama/ollama/issues/20096) Desktop ModelPicker sends unmatched search queries and local model names to ollama.com before cloudDisabled filtering
- [#20078](https://github.com/ollama/ollama/issues/20078) [Ollama Cloud] gemma4:31b often reports zero cached tokens after a transient suffix is removed, despite a long shared prefix `bug` `cloud`

#### 🔒 Closed Issues
- [#20074](https://github.com/ollama/ollama/issues/20074) Inkling 2 Mini (GGUF, `inkling2_loop` architecture) loads but returns empty responses

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,350 · **Open issues:** 5,800 · **Last push:** <1h ago

On December 3, 2026, LiteLLM released version v1.113.0-rc.1, which includes significant updates from 665 pull requests, featuring 78 new additions and 221 fixes. Among the important merged changes are enhancements to the gateway functionality to accept new settings for response headers, as well as the implementation of vertex_ai and deepseek-ai in the cost map. Additionally, a notable bug was reported regarding the complexity router, which fails to build its semantic encoder properly, potentially impacting user queries. Other emerging issues included a bug with the bedrock models rejecting output configurations and challenges with handling blank lines in banned keyword files, causing unexpected rejections.

#### 🚀 New Releases
- [v1.113.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-rc.1) v1.113.0-rc.1
- [v1.108.22](https://github.com/BerriAI/litellm/releases/tag/v1.108.22) 1.108.22 (LTS)
- [v1.112.0](https://github.com/BerriAI/litellm/releases/tag/v1.112.0) v1.112.0

#### ✅ Merged PRs
- [#55730](https://github.com/BerriAI/litellm/pull/55730) fix(mcp): backport oauth credential refresh coordination, dead-grant fencing, and managed reauth (stable/1.112.x)
- [#55731](https://github.com/BerriAI/litellm/pull/55731) fix(mcp): backport oauth credential refresh coordination, dead-grant fencing, and managed reauth (lts/1.108.x)
- [#55392](https://github.com/BerriAI/litellm/pull/55392) test(gateway): wait for served calls' charges before reading a budgeted key's spend
- [#55747](https://github.com/BerriAI/litellm/pull/55747) feat(cost-map): add vertex_ai/deepseek-ai/deepseek-v4.1-flash-1017-maas
- [#55439](https://github.com/BerriAI/litellm/pull/55439) feat(gateway): accept the no-op return_response_headers setting
- [#55598](https://github.com/BerriAI/litellm/pull/55598) fix(bedrock): keep null values in Converse tool schemas
- [#54815](https://github.com/BerriAI/litellm/pull/54815) fix(mcp): propagate managed oauth reauthentication
- [#55708](https://github.com/BerriAI/litellm/pull/55708) fix(messages): send Claude Code's effort beside a thinking budget and default effortless adaptive thinking to high (lts/1.108.x)
- [#55707](https://github.com/BerriAI/litellm/pull/55707) fix(messages): send Claude Code's effort beside a thinking budget and default effortless adaptive thinking to high
- [#55585](https://github.com/BerriAI/litellm/pull/55585) feat(ui): attach an image in the guardrail test playground
- [#55689](https://github.com/BerriAI/litellm/pull/55689) build(deps): bump cross-spawn to 7.1.0 to clear osv-scan
- [#55688](https://github.com/BerriAI/litellm/pull/55688) refactor: clean up tech debt that landed on main in the last 24 hours (2026-12-02)
- [#55437](https://github.com/BerriAI/litellm/pull/55437) feat(gateway): serve store_prompts_in_spend_logs: false natively
- [#55666](https://github.com/BerriAI/litellm/pull/55666) chore(cost-map): move together_ai/MiniMaxAI/MiniMax-M3 removal date to 2026-11-07
- [#55663](https://github.com/BerriAI/litellm/pull/55663) test(router): pin the clock in the OTPM concurrent reservation test
- [#55661](https://github.com/BerriAI/litellm/pull/55661) test(realtime): pause the uvicorn supervisor while the worker-kill test kills its worker
- [#55590](https://github.com/BerriAI/litellm/pull/55590) feat(websearch_interception): accept "*" in enabled_providers and treat an empty list as the Bedrock default
- [#55369](https://github.com/BerriAI/litellm/pull/55369) fix(responses): answer Codex heartbeats with no call id on Claude instead of a 400
- [#55627](https://github.com/BerriAI/litellm/pull/55627) fix(openrouter): send image-only models to the Images API
- [#55226](https://github.com/BerriAI/litellm/pull/55226) feat(proxy)!: resolve provider latest aliases before auth and route them to the versioned config model
- [#55644](https://github.com/BerriAI/litellm/pull/55644) fix(gemini): backport #54999 to rc/1.113.0
- [#55643](https://github.com/BerriAI/litellm/pull/55643) fix(packaging): ship the Anthropic tokenizer in the litellm-proxy sdist on rc/1.113.0 (#55642)
- [#55642](https://github.com/BerriAI/litellm/pull/55642) fix(packaging): ship the Anthropic tokenizer in the litellm-proxy sdist
- [#55259](https://github.com/BerriAI/litellm/pull/55259) feat(spend): provider cost reconciliation for OpenAI, Bedrock, Azure and Vertex AI
- [#55363](https://github.com/BerriAI/litellm/pull/55363) test(cost): verify basic provider pricing from returned usage
- [#54094](https://github.com/BerriAI/litellm/pull/54094) fix(github-copilot): flatten text-only system messages
- [#55573](https://github.com/BerriAI/litellm/pull/55573) fix(auto-router): reject classifier and default-model writes the router cannot load
- [#55624](https://github.com/BerriAI/litellm/pull/55624) test(e2e): read the VTT transcription as the plain text the proxy returns
- [#55626](https://github.com/BerriAI/litellm/pull/55626) test(e2e): backport the Codex web search row fixes to rc/1.113.0 (#55291)
- [#55625](https://github.com/BerriAI/litellm/pull/55625) test(e2e): read the VTT transcription as plain text on rc/1.113.0
- [#55622](https://github.com/BerriAI/litellm/pull/55622) chore(cost-map): end Databricks Gemini 4 Argon, Carbon and GPT-5.6 Sol promo prices and price Gemini 4 Neon from Databricks
- [#55621](https://github.com/BerriAI/litellm/pull/55621) test(authorization): wait for the peer to see a key block before asserting nothing reaches the upstream
- [#55620](https://github.com/BerriAI/litellm/pull/55620) feat(cost-map): mark huawei_maas/deepseek-v4.1-flash-1017 as supporting structured output
- [#55273](https://github.com/BerriAI/litellm/pull/55273) feat(spend): reconcile Azure spend against Azure Cost Management
- [#55399](https://github.com/BerriAI/litellm/pull/55399) feat(spend): store the provider bills the scheduled capture-rate check reads
- [#55345](https://github.com/BerriAI/litellm/pull/55345) feat(spend): reconcile Vertex AI spend against the Cloud Billing BigQuery export
- [#55613](https://github.com/BerriAI/litellm/pull/55613) test(rust_bridge): hold the refused proxy port for the whole unreachable proxy test
- [#55610](https://github.com/BerriAI/litellm/pull/55610) test: backport stale test fixes to lts/1.108.x
- [#55583](https://github.com/BerriAI/litellm/pull/55583) feat(ui): add multi-select bulk actions to a team's keys table
- [#55608](https://github.com/BerriAI/litellm/pull/55608) chore(cost-map): move azure gpt-6.2-astra retirement date to 2027-11-17
- [#55496](https://github.com/BerriAI/litellm/pull/55496) fix(spend): write legacy spend rows when metadata is excluded from the logging payload
- [#55592](https://github.com/BerriAI/litellm/pull/55592) fix(cost): bill custom threshold rates no pricing field declares
- [#55603](https://github.com/BerriAI/litellm/pull/55603) fix(router): send /v1/messages message_start live while only a retry can take over (lts/1.108.x)
- [#55520](https://github.com/BerriAI/litellm/pull/55520) feat(proxy): add per AI tool limits for teams and members
- [#55497](https://github.com/BerriAI/litellm/pull/55497) refactor(typing): clear 42 basedpyright Any errors across 8 files
- [#55271](https://github.com/BerriAI/litellm/pull/55271) feat(spend): reconcile Bedrock spend against AWS Cost Explorer
- [#55594](https://github.com/BerriAI/litellm/pull/55594) feat(cost-map): add Daybreak Red GPT-6 Cyber on Bedrock (us, global and Mantle rows)
- [#55589](https://github.com/BerriAI/litellm/pull/55589) feat(gnani): add Timbre text to speech on /v1/audio/speech
- [#55588](https://github.com/BerriAI/litellm/pull/55588) test: backport #55409 and #55560 test fixes to rc/1.113.0
- [#55586](https://github.com/BerriAI/litellm/pull/55586) feat(gnani): add Timbre text to speech on /v1/audio/speech
- [#55577](https://github.com/BerriAI/litellm/pull/55577) fix(logging): keep the Vertex responseId in streamed /v1/messages and streamGenerateContent request logs
- [#55584](https://github.com/BerriAI/litellm/pull/55584) fix(proxy): price a cancelled or timed-out request's prompt at the deployment's model, not the model group name (lts/1.108.x)
- [#55429](https://github.com/BerriAI/litellm/pull/55429) fix(proxy): price a cancelled or timed-out request's prompt at the deployment's model, not the model group name
- [#55024](https://github.com/BerriAI/litellm/pull/55024) ci(rust): give the rust-wheel job 45 minutes instead of 30
- [#55580](https://github.com/BerriAI/litellm/pull/55580) chore: bump versions on lts/1.108.x
- [#55576](https://github.com/BerriAI/litellm/pull/55576) chore: bump litellm-proxy-extras 0.4.123 -> 0.4.124, litellm-enterprise 0.1.92 -> 0.1.93
- [#55561](https://github.com/BerriAI/litellm/pull/55561) build(deps): bump pypdf to 7.2.0 to clear the Image Scan CVEs
- [#55569](https://github.com/BerriAI/litellm/pull/55569) build(deps): bump semver, minimatch and ws to clear osv-scan advisories
- [#55575](https://github.com/BerriAI/litellm/pull/55575) chore(cost-map): date gpt-realtime-2 and gpt-live-1 for OpenAI's June 1, 2027 shutdown
- [#54099](https://github.com/BerriAI/litellm/pull/54099) fix(proxy): forward Copilot-supported anthropic-beta headers to github_copilot on /v1/messages
- [#54814](https://github.com/BerriAI/litellm/pull/54814) fix(mcp): recover rejected oauth tokens
- [#55223](https://github.com/BerriAI/litellm/pull/55223) fix(datadog): start total latency at proxy receive time so it covers overhead
- [#55528](https://github.com/BerriAI/litellm/pull/55528) test(integration): give the config update retention test its own database
- [#54813](https://github.com/BerriAI/litellm/pull/54813) refactor(mcp): add reactive oauth token stores
- [#55360](https://github.com/BerriAI/litellm/pull/55360) fix(cli): backport lite help import-cycle fix
- [#55560](https://github.com/BerriAI/litellm/pull/55560) test(budgets): allow a 31 day month in the 30d budget reset window
- [#55233](https://github.com/BerriAI/litellm/pull/55233) fix(proxy-extras): stop the invalid index repair from leaving session timeouts on pooled connections
- [#55405](https://github.com/BerriAI/litellm/pull/55405) fix(sdk): keep streamed usage.cost injection off proxy-only imports
- [#55567](https://github.com/BerriAI/litellm/pull/55567) fix(files): backport model-routed upload spend log id fix
- [#55331](https://github.com/BerriAI/litellm/pull/55331) fix(files): log a model-routed upload under the file id the caller receives
- [#55400](https://github.com/BerriAI/litellm/pull/55400) fix(proxy): keep JSON integers beyond 64 bits exact in request bodies
- [#55563](https://github.com/BerriAI/litellm/pull/55563) test(realtime): pause the worker to be killed first so it answers its health check before the kill

#### 🐛 New Issues
- [#55604](https://github.com/BerriAI/litellm/issues/55604) [Bug]: Blank lines in banned keyword files reject unrelated text 💬2
- [#55581](https://github.com/BerriAI/litellm/issues/55581) [Bug]: default_on `llm_as_a_judge` guardrail recurses on its own judge call and OOM-kills the proxy `bug` 💬2
- [#55737](https://github.com/BerriAI/litellm/issues/55737) [Bug]: Bedrock claude-opus-5 / claude-sonnet-5 reject per-message output_config; forwarded unchanged, so 5.5 → 5.0 fallbacks fail for Claude Code `llm translation` `claude code` 💬1
- [#55736](https://github.com/BerriAI/litellm/issues/55736) [Bug]: ComplexityRouter builds its semantic encoder without max_input_chars — full user ask embedded whole 💬1
- [#55734](https://github.com/BerriAI/litellm/issues/55734) [Bug]: [Bug]: /v1/ocr returns 500 `cannot pickle '_thread.lock' object` when an output guardrail runs with OpenTelemetry tracing enabled `bug` `llm translation`
- [#55700](https://github.com/BerriAI/litellm/issues/55700) [Bug]: Responses bridge drops apply_patch_call when streaming (finish_reason "stop" instead of "tool_calls") `llm translation` 💬1
- [#55692](https://github.com/BerriAI/litellm/issues/55692) [Bug]: Helm metrics sidecar crashes on start when gateway.securityContext sets readOnlyRootFilesystem 💬1
- [#55685](https://github.com/BerriAI/litellm/issues/55685) [Bug]: responses() with Gemini fails with "Missing corresponding tool call" when a tool output arrives after a later model turn (async/background tool results) `llm translation` 💬1
- [#55684](https://github.com/BerriAI/litellm/issues/55684) [Bug]: _close_dangling_otel_server_span writes to an already-ended span after post_call_failure_hook (v1 OTel) `llm translation` 💬1
- [#55681](https://github.com/BerriAI/litellm/issues/55681) [Bug]: azure_ai image embeddings omit `model`, so Azure AI Foundry returns 404 DeploymentNotFound `llm translation` 💬1
- [#55564](https://github.com/BerriAI/litellm/issues/55564) [Feature]: Hermes Agent as a harness for litellm.aagent `llm translation` `claude code` 💬1
- [#55572](https://github.com/BerriAI/litellm/issues/55572) [Bug]: Embedding pre-call check overcounts long text inputs and rejects ones within max_input_tokens `llm translation` 💬1
- [#55713](https://github.com/BerriAI/litellm/issues/55713) [Feature]: Let the call ID come from an ingress header (e.g. X-Correlation-Id) and appear on proxy log records
- [#55740](https://github.com/BerriAI/litellm/issues/55740) [Bug]: Video create spend-log rows are dropped when a status poll for the same video is logged first `llm translation`
- [#55712](https://github.com/BerriAI/litellm/issues/55712) [Feature]: Apply a request-selected list of guardrails in one standalone API call
- [#55733](https://github.com/BerriAI/litellm/issues/55733) [Bug]: Custom tool calls are returned as function calls when function and custom tools are mixed `bug` `llm translation`
- [#55699](https://github.com/BerriAI/litellm/issues/55699) [Bug]: Responses bridge raises "Input should be 'url_citation'" on file_citation annotations when not streaming `llm translation`
- [#55629](https://github.com/BerriAI/litellm/issues/55629) [Bug]: Proxy HTTP 400 messages keep exception wrappers with Router diagnostics disabled `llm translation`
- [#55562](https://github.com/BerriAI/litellm/issues/55562) [Bug]: aagent(Harness.OPENCODE) fails with OpenCode 2.4.3: "Unrecognized flag: --pure"

#### 🔒 Closed Issues
- [#55461](https://github.com/BerriAI/litellm/issues/55461) [Bug]: Bedrock Converse drops `null` values from tool schemas
- [#48589](https://github.com/BerriAI/litellm/issues/48589) [Bug]: Sync Router.completion opens a new Redis connection on every call and never closes it when a deployment has an rpm/tpm limit
- [#38329](https://github.com/BerriAI/litellm/issues/38329) [Bug]: Adding github copilot provider and models fails
- [#34378](https://github.com/BerriAI/litellm/issues/34378) Custom *_above_32k_tokens saved in UI but ignored in cost calc / spend model_map
- [#35194](https://github.com/BerriAI/litellm/issues/35194) [Bug]: Hosted vLLM rerank does not report per-query cost
- [#48568](https://github.com/BerriAI/litellm/issues/48568) [Bug]: github_copilot system messages with list-form content are passed through unflattened and ignored by the backend
- [#54776](https://github.com/BerriAI/litellm/issues/54776) [Feature]: Multi-select bulk actions on a team's keys table (UI)
- [#37670](https://github.com/BerriAI/litellm/issues/37670) [Bug]: Orphaned fallback references not cleaned up on model deletion — no warning, cascades on primary failure
- [#38322](https://github.com/BerriAI/litellm/issues/38322) Repeated health-probe reconnects cause unbounded PostgreSQL backend growth
- [#54777](https://github.com/BerriAI/litellm/issues/54777) [Feature]: Bulk key creation for team members, with key delivery by email
- [#41579](https://github.com/BerriAI/litellm/issues/41579) adaptive_router: thompson_sample has no alpha/beta floor — one persisted alpha=0 cell bricks the router with HTTP 500 (gammavariate)
- [#38239](https://github.com/BerriAI/litellm/issues/38239) [Bug]: vertex_ai rerank drops document text from response even when return_documents is true
- [#55406](https://github.com/BerriAI/litellm/issues/55406) [Bug]: custom pricing silently drops context-tier rates at undeclared thresholds
- [#55303](https://github.com/BerriAI/litellm/issues/55303) [Bug]: Streamed Vertex Gemini calls on /v1/messages and :streamGenerateContent log no Vertex responseId
- [#47947](https://github.com/BerriAI/litellm/issues/47947) [Bug]: Proxy rewrites JSON integers larger than 64 bits as floats before forwarding (e.g. a tool schema `maximum` of 12345678901234567890123 reaches the model as 1.2345678901234568e+22)
- [#55498](https://github.com/BerriAI/litellm/issues/55498) [Bug]: OpenRouter image-only models routed to `/chat/completions` instead of `/images`
- [#38321](https://github.com/BerriAI/litellm/issues/38321) Allow disabling background health-check history persistence
- [#38350](https://github.com/BerriAI/litellm/issues/38350) [Feature]: Return authoritative per-team assignment outcomes from /user/new
- [#38351](https://github.com/BerriAI/litellm/issues/38351) [Feature]: Recoverable, idempotent API-key regeneration with stable identity
- [#38352](https://github.com/BerriAI/litellm/issues/38352) [Feature]: Make vector-store management pagination authoritative
- [#38353](https://github.com/BerriAI/litellm/issues/38353) [Feature]: Add an authoritative paginated secret-free credential inventory
- [#38354](https://github.com/BerriAI/litellm/issues/38354) [Feature]: Add declarative policy-version and attachment lifecycle semantics
- [#38355](https://github.com/BerriAI/litellm/issues/38355) [Feature]: Add stable declarative lifecycle semantics for pass-through endpoints
- [#38372](https://github.com/BerriAI/litellm/issues/38372) [Bug]: Snowflake silently downgrades unrecognized tool_choice strings to "auto" instead of erroring
- [#44174](https://github.com/BerriAI/litellm/issues/44174) [Bug]: Client anthropic-beta header is not forwarded to github_copilot, so Claude Code's per-message output_config 400s
- [#55443](https://github.com/BerriAI/litellm/issues/55443) Streamed OpenAI pass-through /v1/responses calls log litellm_call_id=null and stream=null in the standard logging payload

### Unsloth (`unslothai/unsloth`)

**Stars:** 80,646 · **Open issues:** 663 · **Last push:** <1h ago

On December 3, 2026, there were no new releases for Unsloth, but several notable updates were merged, including a fix in PR #20827 addressing the sdpa_mask to improve handling of mask coordinates, and PR #20418 ensuring the Studio honors npm registry mirrors when downloading the Windows MXC runtime. Additionally, PR #20814 implemented a feature that prevents trainable replicated parameters in tensor parallel x FSDP2, enhancing model training efficiency. A significant new bug was reported in issue #20647, which indicates that the llama-server failed to start, potentially due to memory constraints or an invalid GGUF file. Overall, the day reflected routine maintenance with a focus on refining functionality and stability.

#### ✅ Merged PRs
- [#20827](https://github.com/unslothai/unsloth/pull/20827) sdpa_mask fix: read mask coordinates without a graph break on a symbolic q_length
- [#20418](https://github.com/unslothai/unsloth/pull/20418) Studio: honor npm registry mirror when downloading the Windows MXC runtime
- [#16635](https://github.com/unslothai/unsloth/pull/16635) CLI: pick a model on this device when unsloth start has none to use
- [#20822](https://github.com/unslothai/unsloth/pull/20822) Tests: stop the parallel_auto fixture leaking UNSLOTH_EP_SIZE into later tests
- [#20526](https://github.com/unslothai/unsloth/pull/20526) SFT: skip the max_length truncation map for file-backed pre-tokenized splits that already fit
- [#20523](https://github.com/unslothai/unsloth/pull/20523) Studio: download S3 speech audio clips concurrently
- [#20568](https://github.com/unslothai/unsloth/pull/20568) CPU: reload a PiSSA adapter with the init that made it
- [#20492](https://github.com/unslothai/unsloth/pull/20492) Studio: stop long tool-call scripts from freezing the Linux desktop app (#20376)
- [#20814](https://github.com/unslothai/unsloth/pull/20814) Tensor parallel x FSDP2: refuse trainable replicated parameters
- [#16851](https://github.com/unslothai/unsloth/pull/16851) Studio: put the engine's pip nvcc on PATH so vLLM can use FlashInfer
- [#20813](https://github.com/unslothai/unsloth/pull/20813) Studio: keep idle GC and the INT8 whole-step check out of back-to-back requests
- [#20821](https://github.com/unslothai/unsloth/pull/20821) gguf_packed: refuse the fp8 / int8 LoRA base before loading
- [#20811](https://github.com/unslothai/unsloth/pull/20811) Docker: ship compiled bytecode so containers stop recompiling Python on every start
- [#20483](https://github.com/unslothai/unsloth/pull/20483) Studio: share Translate history across devices by storing it on the server
- [#20562](https://github.com/unslothai/unsloth/pull/20562) CPU UnslothTrainer: keep bfloat16 stochastic rounding with embedding_learning_rate
- [#20804](https://github.com/unslothai/unsloth/pull/20804) offload_layers auto: re-plan for the trainer when the swap pool holds shared slabs
- [#20790](https://github.com/unslothai/unsloth/pull/20790) MoE dW: read the per-expert row range with scalar loads on ROCm (gfx1151 autotune crash)
- [#20807](https://github.com/unslothai/unsloth/pull/20807) test_q_galore_ddp_requant: take the rendezvous port from the shared helper
- [#20797](https://github.com/unslothai/unsloth/pull/20797) gguf_packed: decode an offloaded input embedding straight into host RAM
- [#20806](https://github.com/unslothai/unsloth/pull/20806) test_only_load_vllm_callers_are_the_two_loaders: count calls, not text in an error message
- [#20529](https://github.com/unslothai/unsloth/pull/20529) Studio: let saved memory fill larger context windows
- [#20642](https://github.com/unslothai/unsloth/pull/20642) Studio: use shortened replies in other open chat windows
- [#20735](https://github.com/unslothai/unsloth/pull/20735) Studio images: fix requests from the Images page not sharing a batched call
- [#17936](https://github.com/unslothai/unsloth/pull/17936) Studio: choose where new project folders are created
- [#20503](https://github.com/unslothai/unsloth/pull/20503) Studio: refuse tool commands that would kill Studio itself
- [#20816](https://github.com/unslothai/unsloth/pull/20816) MoE: run the ROCm fallback dW tile at 4 warps
- [#20808](https://github.com/unslothai/unsloth/pull/20808) Expert parallel planner: refuse mixed packed and fused expert checkpoints
- [#20809](https://github.com/unslothai/unsloth/pull/20809) RL: warn when routing replay is requested for RLOO or AsyncGRPO
- [#20626](https://github.com/unslothai/unsloth/pull/20626) Studio: keep a chat's sampling edits out of the next model's defaults
- [#18875](https://github.com/unslothai/unsloth/pull/18875) Full fine-tune save: cast narrowing shard tensors on the device before the host copy
- [#20810](https://github.com/unslothai/unsloth/pull/20810) Block compile: stop the false GDN unrouted warning under padding-free packing
- [#20800](https://github.com/unslothai/unsloth/pull/20800) Block compile: move 4-bit MoE experts out only where keep-base reuses them
- [#20631](https://github.com/unslothai/unsloth/pull/20631) Studio: leave room for an answer in streamed Responses replies
- [#20805](https://github.com/unslothai/unsloth/pull/20805) Refuse native FSDP2 over gloo on GPU tensors with Windows ROCm torch
- [#20794](https://github.com/unslothai/unsloth/pull/20794) DoRA: no graph breaks in compiled blocks (compiled DoRA step 1.69 s -> 0.95 s on L4, was slower than eager)
- [#20787](https://github.com/unslothai/unsloth/pull/20787) Studio: keep bf16 in Auto on B200 where int8 measured slower, bf16 text encoder whenever it fits
- [#20803](https://github.com/unslothai/unsloth/pull/20803) Repair two checks red on main: EP layout note expert floor, utf-8 on a test read
- [#20585](https://github.com/unslothai/unsloth/pull/20585) Studio API: Keep MLX text streaming when a stop sequence is set
- [#20614](https://github.com/unslothai/unsloth/pull/20614) Studio: keep attached documents when a chat backup is restored
- [#20553](https://github.com/unslothai/unsloth/pull/20553) Studio: Dock the browser beside project chats
- [#20576](https://github.com/unslothai/unsloth/pull/20576) Studio: Transcribe with cached MLX speech models without PyTorch
- [#20575](https://github.com/unslothai/unsloth/pull/20575) Support custom Qwen3 embedding dimensions in Studio
- [#20616](https://github.com/unslothai/unsloth/pull/20616) Studio: free the old GGUF after an update on Windows
- [#20633](https://github.com/unslothai/unsloth/pull/20633) Studio: return MP3 from the speech API when no format is named
- [#20570](https://github.com/unslothai/unsloth/pull/20570) Fix uv bootstrap for standalone Gemma 4 and Qwen3.6 setup
- [#20615](https://github.com/unslothai/unsloth/pull/20615) Studio: keep the backend installable on macOS 13 Apple Silicon
- [#20617](https://github.com/unslothai/unsloth/pull/20617) Studio: forget remembered composer tools when resetting preferences
- [#20613](https://github.com/unslothai/unsloth/pull/20613) Studio: install on Intel Macs without cmake again
- [#20632](https://github.com/unslothai/unsloth/pull/20632) Studio: keep merged Hub exports out of repos that hold a LoRA adapter
- [#19495](https://github.com/unslothai/unsloth/pull/19495) Studio diffusion: wait for the background U-Net compile under model offload instead of parking it
- [#20536](https://github.com/unslothai/unsloth/pull/20536) Studio: search images and videos in knowledge bases and projects with EmbeddingGemma 2
- [#20622](https://github.com/unslothai/unsloth/pull/20622) Studio: sync edits to a chat's first prompt across windows
- [#20629](https://github.com/unslothai/unsloth/pull/20629) Studio: reset evaluation and early stopping with the training recipe
- [#20634](https://github.com/unslothai/unsloth/pull/20634) Studio: keep training precision in LoRA Only exports
- [#20179](https://github.com/unslothai/unsloth/pull/20179) Studio diffusion: run cuDNN SDPA once in the head_dim probe (video on DGX Spark / GB10)
- [#20621](https://github.com/unslothai/unsloth/pull/20621) Studio: read replies aloud in the browser language by default
- [#20789](https://github.com/unslothai/unsloth/pull/20789) Send every tensor to a layerwise-reload vLLM server in the PEFT merged sync
- [#20581](https://github.com/unslothai/unsloth/pull/20581) Fix Android system bar colors in installed Studio
- [#20799](https://github.com/unslothai/unsloth/pull/20799) Tensor parallel vLLM: alias the vocab-parallel lm_head shard (phase 2)
- [#20802](https://github.com/unslothai/unsloth/pull/20802) LoRA GGUF export: name the GGUF a packed LoRA was trained on
- [#20733](https://github.com/unslothai/unsloth/pull/20733) gguf_packed: fix LoRA GGUF export, merged GGUF export and loading
- [#20574](https://github.com/unslothai/unsloth/pull/20574) Studio: Enforce the MLX context limit after image token expansion
- [#20798](https://github.com/unslothai/unsloth/pull/20798) fp8: gate the RN_CAST cast on is_rocm_torch (ROCm gate lint red on main)
- [#20795](https://github.com/unslothai/unsloth/pull/20795) MoE: fit fallback and disable-autotune configs to the ROCm LDS
- [#20793](https://github.com/unslothai/unsloth/pull/20793) Tests: DeepSeek V4.1 packed GGUF fixture uses trained-scale weights, tolerances from an fp64 oracle
- [#20395](https://github.com/unslothai/unsloth/pull/20395) Keep cleared system prompts from returning in new chats
- [#20571](https://github.com/unslothai/unsloth/pull/20571) Studio API: Return original token bytes in MLX completion logprobs
- [#20791](https://github.com/unslothai/unsloth/pull/20791) Studio: pin sd.cpp prebuilt u0c69df2 (MiniMax-H3 VAE encode speedup, GroupNorm fallback fix)
- [#20577](https://github.com/unslothai/unsloth/pull/20577) Studio: Keep downloaded MLX variants usable after changing the Models folder
- [#20782](https://github.com/unslothai/unsloth/pull/20782) gguf_packed: train LoRA on Qwen3.8-Flash-Next GGUFs
- [#20785](https://github.com/unslothai/unsloth/pull/20785) Block compile: count recompiles that fail and silently run eager
- [#20772](https://github.com/unslothai/unsloth/pull/20772) head_dim 512 attention: cache autotune results on disk (-0.38 s per later process on L4)
- [#20783](https://github.com/unslothai/unsloth/pull/20783) Tests: DeepSeek V4.1 packed GGUF reference no longer overwrites a mapped checkpoint on Windows
- [#20638](https://github.com/unslothai/unsloth/pull/20638) Studio: use the auto-loaded model's recommended sampling
- [#20781](https://github.com/unslothai/unsloth/pull/20781) Tensor parallel training over a colocated tensor parallel vLLM engine, zero-copy (phase 1)
- [#20778](https://github.com/unslothai/unsloth/pull/20778) Tests: PP quantize-on-load on transformers 4.57, DCP resume gloo ranks on Windows ROCm
- [#20784](https://github.com/unslothai/unsloth/pull/20784) int8 LoRA: refuse layers wider than the int32-safe reduction width
- [#20579](https://github.com/unslothai/unsloth/pull/20579) Studio: Keep MLX repetition sampling stable across prompt-cache hits
- [#20779](https://github.com/unslothai/unsloth/pull/20779) On-the-fly FP4: optional disk cache of the converted weights (8B nvfp4 relaunch 28 s -> 14 s on L4)
- [#20775](https://github.com/unslothai/unsloth/pull/20775) Inkling 2 fast_inference: default LoRA targets vLLM's native Inkling 2 can serve
- [#20780](https://github.com/unslothai/unsloth/pull/20780) GGUF reference dequant: decode a tensor that is a single block
- [#20776](https://github.com/unslothai/unsloth/pull/20776) DoRA: skip the base dequantize on a norm cache hit (eager QLoRA DoRA step -2.4%)
- [#20586](https://github.com/unslothai/unsloth/pull/20586) Studio: Keep the running macOS LaunchAgent when the port is invalid
- [#20531](https://github.com/unslothai/unsloth/pull/20531) Studio: let a project keep the OS sandbox on in its linked folder
- [#20774](https://github.com/unslothai/unsloth/pull/20774) Inkling 2 merged_16bit: keep the released NVFP4 / MXFP8 experts so vLLM 0.35 loads the export
- [#20777](https://github.com/unslothai/unsloth/pull/20777) float16: steps whose micro-batches drop every trainable layer no longer trip GradScaler
- [#20773](https://github.com/unslothai/unsloth/pull/20773) Tests: int8 Triton gate and tree GDN gradient tests pass on ROCm hosts
- [#20732](https://github.com/unslothai/unsloth/pull/20732) Block compile: run checkpointed 4-bit MoE experts eagerly so zoo keep-base reuses the first pass
- [#20770](https://github.com/unslothai/unsloth/pull/20770) Inkling 2 fast_inference on vLLM >= 0.35
- [#20768](https://github.com/unslothai/unsloth/pull/20768) Q-GaLore: seed the randomized SVD and stochastic requant so DDP replicas stay identical
- [#20751](https://github.com/unslothai/unsloth/pull/20751) Native FSDP2: opt-in sharding of the full fine-tuning reference model
- [#20769](https://github.com/unslothai/unsloth/pull/20769) Packed experts: UNSLOTH_MOE_EXPERTS_QUANTIZE load summary
- [#20766](https://github.com/unslothai/unsloth/pull/20766) test_torchao_chunked_step: gate the CUDA memory check on has_real_cuda
- [#20758](https://github.com/unslothai/unsloth/pull/20758) Repair two checks red on main: gloo shard for test_po* files, return-logits harness lifts vision.py helpers
- [#20767](https://github.com/unslothai/unsloth/pull/20767) OPD: skip the teacher head on tool output tokens
- [#20635](https://github.com/unslothai/unsloth/pull/20635) Studio: keep image input for imported split vision GGUFs
- [#20764](https://github.com/unslothai/unsloth/pull/20764) test_tp_moe_expert_shard_gloo: expect one real expert per rank after #20726
- [#20753](https://github.com/unslothai/unsloth/pull/20753) test_pp_cut_points_fail_closed_without_the_model_module: tolerate an entry already dropped
- [#20752](https://github.com/unslothai/unsloth/pull/20752) Block compile: run the GatedDeltaNet causal conv through Unsloth Zoo's Triton kernels inside the compiled block
- [#20671](https://github.com/unslothai/unsloth/pull/20671) FSDP2: UNSLOTH_FSDP2_CPU_OFFLOAD_UNITS=auto picks the fewest offloaded units that fit (-63.9% step vs all-offload on 2x T4)
- [#20760](https://github.com/unslothai/unsloth/pull/20760) Refuse hybrid packing when the attention mask ignores position_ids
- [#20754](https://github.com/unslothai/unsloth/pull/20754) Multi-LoRA expert export: decide the factor swap from the live stack
- [#20749](https://github.com/unslothai/unsloth/pull/20749) Repair two checks red on main: risky loader baseline and the shared rendezvous port
- [#20730](https://github.com/unslothai/unsloth/pull/20730) MXFP4 dense: bounded decode on an out of memory at any row count
- [#20750](https://github.com/unslothai/unsloth/pull/20750) Studio VAE: GroupNorm free-first decided per row; LTX-2 admission prices the pass the decode actually runs
- [#20741](https://github.com/unslothai/unsloth/pull/20741) Native FSDP2 sharded loading of pre-quantized compressed-tensors checkpoints (NVFP4 / MX / FP8)
- [#20744](https://github.com/unslothai/unsloth/pull/20744) int8 LoRA sm_75 input gradient: bound the dY codes and int32 chunk by free memory
- [#20724](https://github.com/unslothai/unsloth/pull/20724) UNSLOTH_PARALLEL=auto: charge the optimizer's own state and credit optimizer state offload
- [#20729](https://github.com/unslothai/unsloth/pull/20729) torchao low-bit AdamW: step large weights in row chunks so the optimizer step does not set the peak
- [#20726](https://github.com/unslothai/unsloth/pull/20726) Expert parallel: one real expert per rank when E == ep
- [#20637](https://github.com/unslothai/unsloth/pull/20637) Score complete answers in unsloth eval datasets
- [#20727](https://github.com/unslothai/unsloth/pull/20727) Pipeline parallel quantize-on-load: skip reading and quantizing off-stage tensors
- [#20742](https://github.com/unslothai/unsloth/pull/20742) Repair three lint checks red on main (utf-8 opens, spoofable CUDA skip guards)
- [#20618](https://github.com/unslothai/unsloth/pull/20618) Studio: show the selected split when previewing a cached dataset
- [#20746](https://github.com/unslothai/unsloth/pull/20746) fp8: comment the RN_CAST constexprs (kernel lints red since #20713)
- [#20736](https://github.com/unslothai/unsloth/pull/20736) Expert parallel vLLM: rank-local expert LoRA sync (no zero-padded global tensors)
- [#20743](https://github.com/unslothai/unsloth/pull/20743) Portable resume: keep slice maps as runs, not int64 index vectors
- [#20532](https://github.com/unslothai/unsloth/pull/20532) Studio: show the values Auto resolved to for GGUF parallel slots and batch sizes
- [#20739](https://github.com/unslothai/unsloth/pull/20739) Vision: opt-in UNSLOTH_VISION_GRADIENT_CHECKPOINTING=0 keeps the tower's activations while the decoder stays checkpointed
- [#20713](https://github.com/unslothai/unsloth/pull/20713) FP8 act_quant: round fp32 -> e4m3 once on CUDA (sm89 rounded through fp16)
- [#20737](https://github.com/unslothai/unsloth/pull/20737) QLoRA defaults: turn the NF4 dequant cache and checkpoint-skip auto off only for a loaded vLLM engine
- [#20740](https://github.com/unslothai/unsloth/pull/20740) DDP: layerdrop micro-batches that drop every trainable layer no longer break the reducer
- [#20738](https://github.com/unslothai/unsloth/pull/20738) Studio: batch race checks every A/A repeat row and alpha; Hires base cache hit honours the checkpoint pin
- [#20728](https://github.com/unslothai/unsloth/pull/20728) Rule fixes: is_rocm_torch in every kernel file plus a lint, structural reward prefix-share gate, DoRA norm cache epoch
- [#20693](https://github.com/unslothai/unsloth/pull/20693) Ulysses packed flash attention: split rows past the int32 dq_accum limit into document groups
- [#20725](https://github.com/unslothai/unsloth/pull/20725) UNSLOTH_PARALLEL=auto: size the safetensors files the load reads, also offline and in a Hub subfolder
- [#20722](https://github.com/unslothai/unsloth/pull/20722) Hygiene: VMM context release, native FSDP2 gathers for vLLM sync and routing replay, tensor sync fallback warning
- [#20721](https://github.com/unslothai/unsloth/pull/20721) CPU optimizer step: keep AdamW moments in float32 so the variance can decay
- [#20624](https://github.com/unslothai/unsloth/pull/20624) Studio: use attached files in Deep Research reports
- [#20723](https://github.com/unslothai/unsloth/pull/20723) Growable KV cache: change nothing when a growth fails to allocate
- [#20719](https://github.com/unslothai/unsloth/pull/20719) Context parallelism: Qwen2-VL / Qwen2.5-VL image and video batches under Ulysses
- [#20677](https://github.com/unslothai/unsloth/pull/20677) Preserve EPUB fallback chapters in Studio RAG
- [#20675](https://github.com/unslothai/unsloth/pull/20675) AdamWBF16: fix the Triton moment update cancelling at beta = 0, and bound the CPU SR prefix draw
- [#20701](https://github.com/unslothai/unsloth/pull/20701) Pipeline parallel: cut points fail closed when sys.modules drops the model module
- [#20717](https://github.com/unslothai/unsloth/pull/20717) Server KD: skip the vocab pass for forward KL without tail, score only label rows
- [#20716](https://github.com/unslothai/unsloth/pull/20716) Studio LTX-2: keep compiled DiT graphs past the recompile limit
- [#20715](https://github.com/unslothai/unsloth/pull/20715) Studio Hires: reuse the base image when a retry changes only refine settings
- [#20718](https://github.com/unslothai/unsloth/pull/20718) ROCm: contiguous Q/K/V for GQA SDPA calls that will backward (gfx1151 LoRA step -10% at 2k, -25 to -32% at 8k)
- [#20711](https://github.com/unslothai/unsloth/pull/20711) Block compile: route the GatedDeltaNet kernel through kernels function modules (transformers 5.25)
- [#20688](https://github.com/unslothai/unsloth/pull/20688) PrefixGrouper: LFM2 short-convolution hybrids as a depth-2 tree (opt-in)
- [#20709](https://github.com/unslothai/unsloth/pull/20709) GRPO: keep every rank in the tool loop under multi-process vLLM server mode
- [#20705](https://github.com/unslothai/unsloth/pull/20705) Hybrid decode graph test: read the cache kwarg renamed in transformers 5.24
- [#20708](https://github.com/unslothai/unsloth/pull/20708) Block compile: start the C++ block wrapper at once on a warm Inductor cache
- [#20710](https://github.com/unslothai/unsloth/pull/20710) DoRA norm cache: never serve a stale norm to traces, transforms, CUDA graph captures or FP8 scale reloads
- [#20714](https://github.com/unslothai/unsloth/pull/20714) Q-GaLore: the FSDP1 refusal no longer tells users to use native FSDP2, which refuses Q-GaLore
- [#20712](https://github.com/unslothai/unsloth/pull/20712) Decode graphs: copy the attention output when a reused segmented step's core switches route
- [#20669](https://github.com/unslothai/unsloth/pull/20669) gguf_packed: keep folded params out of the load report's MISSING list
- [#20699](https://github.com/unslothai/unsloth/pull/20699) parallel_auto: let auto pick expert parallel for block FP8, NVFP4 and MXFP8 MoE checkpoints
- [#20662](https://github.com/unslothai/unsloth/pull/20662) FSDP2 layer-major windows: compose with the split input embedding and the float16 all-gather (-33% step on 2x T4 full FT)
- [#20680](https://github.com/unslothai/unsloth/pull/20680) Expert parallel clip: 2-norm over bounded fp32 slices, no whole-grad fp32 copy
- [#20703](https://github.com/unslothai/unsloth/pull/20703) Native FSDP2: opt-in pageable CPU shards for cpu_offload
- [#20695](https://github.com/unslothai/unsloth/pull/20695) parallel_auto: count only NVLinks between the GPUs this process sees
- [#20707](https://github.com/unslothai/unsloth/pull/20707) Optimizer state offload: one failed pin leaves only that buffer pageable; O(params) gradient swaps in chunked steps
- [#20658](https://github.com/unslothai/unsloth/pull/20658) Opt-in CUDA memory snapshot on out of memory (UNSLOTH_OOM_SNAPSHOT)
- [#20663](https://github.com/unslothai/unsloth/pull/20663) bnb stand-in: read the GPU driver directly so the probe cache works
- [#20706](https://github.com/unslothai/unsloth/pull/20706) Merged QAT-LoRA expert stacks: form the delta per quantize chunk
- [#20704](https://github.com/unslothai/unsloth/pull/20704) Expert parallel vLLM: admit qwen2_moe and qwen3_vl_moe, name why mixtral / qwen3_next stay refused
- [#20683](https://github.com/unslothai/unsloth/pull/20683) Expert parallel GGUF / converter cut: decide a dict device map per experts module
- [#20698](https://github.com/unslothai/unsloth/pull/20698) DPO: read padding_free from the trainer, not args
- [#20679](https://github.com/unslothai/unsloth/pull/20679) Expert parallel resume: refuse an incomplete or mismatched rank state before any copy
- [#20694](https://github.com/unslothai/unsloth/pull/20694) packed_block_mask: build the windowed / causal mask from one bool band (14 GiB to 3 GiB at 32K)
- [#20692](https://github.com/unslothai/unsloth/pull/20692) Async GRPO vLLM server: abort a completion whose client disconnected
- [#20697](https://github.com/unslothai/unsloth/pull/20697) FSDP2: experts no rank routed get no AdamW step (MAX vote before zero fill)
- [#20696](https://github.com/unslothai/unsloth/pull/20696) Host RAM reads in the parallel planner and CPU optimizer step respect cgroup limits
- [#20691](https://github.com/unslothai/unsloth/pull/20691) AsyncGRPO fast_inference: honour TRL's stop_token_ids and stop on the chat end-of-turn token
- [#20689](https://github.com/unslothai/unsloth/pull/20689) Split an int32-overflowing flash varlen packed row into document groups
- [#20674](https://github.com/unslothai/unsloth/pull/20674) Async GRPO server: refuse NaN and +inf logprobs instead of sending JSON NaN
- [#20653](https://github.com/unslothai/unsloth/pull/20653) NVFP4: opt-in FlashInfer W4A16 forward for decode rows on sm_120
- [#20700](https://github.com/unslothai/unsloth/pull/20700) OPD scoring: take the terminal gap from the terminal ids' logits only on the hidden-state route
- [#20686](https://github.com/unslothai/unsloth/pull/20686) Expert parallel grouped experts: fall back to the per-expert loop when experts carry backward hooks, count declines per reason
- [#20670](https://github.com/unslothai/unsloth/pull/20670) mm_packing: raise the rank error before indexing trailing dimensions
- [#20685](https://github.com/unslothai/unsloth/pull/20685) int8 LoRA and skinny decode linear: sm_110 / sm_12x need Triton 3.3.1; tests on Triton 3.0 - 3.2
- [#20678](https://github.com/unslothai/unsloth/pull/20678) CI: run the context parallel tests at the floor pins (transformers 4.57.6, TRL 0.22.2)
- [#20684](https://github.com/unslothai/unsloth/pull/20684) Tensor parallel resume: record each rank's tp slice and refuse a moved one
- [#20682](https://github.com/unslothai/unsloth/pull/20682) Portable resume: refuse merged groups with different hyperparameters, remap only per-group scheduler fields
- [#20681](https://github.com/unslothai/unsloth/pull/20681) FSDP2 native units test: float32 reference on transformers 4.57 (Qwen VL red at the floor)
- [#20657](https://github.com/unslothai/unsloth/pull/20657) MoE autotune cache: key the persisted config on the GPU driver version
- [#20672](https://github.com/unslothai/unsloth/pull/20672) MoE autotune cache: atomic save, keep the file on a parse error, restore the RNG after cold tuning
- [#20673](https://github.com/unslothai/unsloth/pull/20673) Hybrid packing: recheck the varlen handshake on retry and restore per-forward boundaries on backward
- [#20690](https://github.com/unslothai/unsloth/pull/20690) Studio batch race: exact means every row of both orderings equals its solo render
- [#20687](https://github.com/unslothai/unsloth/pull/20687) PrefixGrouper layout: take real tokens from a mask when the pad id is also a real token
- [#20667](https://github.com/unslothai/unsloth/pull/20667) gguf_packed: keep offload-evicted GGUF expert stacks through detach and deepcopy
- [#20668](https://github.com/unslothai/unsloth/pull/20668) ref_offload: roll back a partial reference load on failure
- [#20666](https://github.com/unslothai/unsloth/pull/20666) Block compile: report layers that fall back to eager (compile failure, recompile limit)
- [#20646](https://github.com/unslothai/unsloth/pull/20646) Opt-in UNSLOTH_GLOBAL_BATCH_SIZE: keep the global batch when the GPU count changes
- [#20520](https://github.com/unslothai/unsloth/pull/20520) Studio image VAE: batched rows take a solo render's tiles; GroupNorm decoders free the card before tiling
- [#20654](https://github.com/unslothai/unsloth/pull/20654) Tests: keep the context parallel suites green on transformers 4.57.6 + TRL 0.22
- [#20652](https://github.com/unslothai/unsloth/pull/20652) Context parallel: keep find_unused_parameters on for models that skip layers
- [#20656](https://github.com/unslothai/unsloth/pull/20656) TP vocab-parallel CE: reject out-of-vocabulary labels like F.cross_entropy
- [#20664](https://github.com/unslothai/unsloth/pull/20664) Tests: the MLX inference stub answers the two helpers unsloth-zoo #3040 imports
- [#20607](https://github.com/unslothai/unsloth/pull/20607) int8 LoRA on T4 (sm_75): int8 input gradient with a register FWHT un-rotation
- [#20612](https://github.com/unslothai/unsloth/pull/20612) parallel_auto: streamed DDP hands block swap the reserve its fit check counted (OOM fix)
- [#20665](https://github.com/unslothai/unsloth/pull/20665) Studio: keep the Inductor compile pool alive on CPython builds with the re-fork hang
- [#20651](https://github.com/unslothai/unsloth/pull/20651) prepare_bf16_training: refuse a model already wrapped in DDP
- [#20660](https://github.com/unslothai/unsloth/pull/20660) Studio: frame-chunked LTX-2 VAE decode (decode peak 39 to 42% lower, bit-identical output)
- [#20648](https://github.com/unslothai/unsloth/pull/20648) float8_training: FP8 full finetuning on L4 / RTX 40 (sm89) with an opaque fp8 transpose, 8.9% faster than bf16
- [#20645](https://github.com/unslothai/unsloth/pull/20645) JIT checkpoint: save on SIGUSR1 (Slurm pre-timeout signal) through the rank-agreed path
- [#20639](https://github.com/unslothai/unsloth/pull/20639) Expert parallel: layout note and ep planner read every MoE block's expert count
- [#20620](https://github.com/unslothai/unsloth/pull/20620) Expert parallel: vLLM rollouts with a per-rank expert parallel engine and rank-local LoRA sync
- [#20544](https://github.com/unslothai/unsloth/pull/20544) gguf_packed: load DeepSeek-V4.1 GGUFs (deepseek41)
- [#20650](https://github.com/unslothai/unsloth/pull/20650) Studio images: run the post-load Python heap collection while idle, not inside a render
- [#20644](https://github.com/unslothai/unsloth/pull/20644) Studio images: opt-in UniPC 2M sampler for Qwen-Image-2.1
- [#20584](https://github.com/unslothai/unsloth/pull/20584) Write Trainer checkpoints in the background (UNSLOTH_ASYNC_CHECKPOINT=1)
- [#20643](https://github.com/unslothai/unsloth/pull/20643) Tests: undo the LoRA addmm patch after each test and compare int8 LoRA output to PEFT's own forward
- [#20640](https://github.com/unslothai/unsloth/pull/20640) PrefixGrouper and tree packing: follow the conv through transformers 5.25's causal_conv1d_forward helper
- [#20578](https://github.com/unslothai/unsloth/pull/20578) FSDP2: reset an abandoned gradient accumulation window so partial grads do not leak
- [#20636](https://github.com/unslothai/unsloth/pull/20636) Packed experts: keep NVFP4 / MXFP8 experts packed when the device_map offloads only an unrelated module
- [#20605](https://github.com/unslothai/unsloth/pull/20605) UNSLOTH_PARALLEL=auto: pick expert parallel for a MoE LoRA load that does not fit under DDP
- [#20641](https://github.com/unslothai/unsloth/pull/20641) Studio Windows ROCm: drain the GPU before os._exit so the backend exits after a cancelled or failed render
- [#20564](https://github.com/unslothai/unsloth/pull/20564) float8_training: opt-in cache casting each weight to fp8 once per optimizer step
- [#20606](https://github.com/unslothai/unsloth/pull/20606) RewardTrainer: optional unpadded, prompt-shared backbone forward (UNSLOTH_REWARD_PREFIX_SHARE)
- [#20623](https://github.com/unslothai/unsloth/pull/20623) UNSLOTH_PARALLEL=auto: read the ROCm GPU topology so a PCIe AMD pair can take DDP + block swap
- [#20598](https://github.com/unslothai/unsloth/pull/20598) Native FSDP2: trainable input embedding in its own unit, freed after the lookup (-6.3% peak on 2x T4)
- [#20608](https://github.com/unslothai/unsloth/pull/20608) Context parallel auto: padded Ulysses before ring when the heads do not split over cp
- [#20609](https://github.com/unslothai/unsloth/pull/20609) Expert parallel: shard unsloth_zoo's Mxfp4StackedExperts (remote MXFP4 DeepSeek / Kimi experts)
- [#20619](https://github.com/unslothai/unsloth/pull/20619) FSDP2: layer-major accumulation windows under CPU offload (-23% step on 2x T4)
- [#20597](https://github.com/unslothai/unsloth/pull/20597) Say when an FP8 compressed-tensors checkpoint trains LoRA on decompressed 16-bit weights
- [#20473](https://github.com/unslothai/unsloth/pull/20473) Studio GGUF estimate: keep the tensor placement when the NextN block is skipped (MoE on CPU on Qwen3.5 without MTP)
- [#20602](https://github.com/unslothai/unsloth/pull/20602) load_in_4bit = 'nvfp4' under FSDP2 sharded loading: whole load or refuse, never a silent 16-bit model
- [#20593](https://github.com/unslothai/unsloth/pull/20593) Rule fixes: ROCm gates via is_rocm_torch, no stack walk in the 4-bit matmul, step-keyed RMSNorm / FSDP2 shadow caches, structural TRL gates
- [#20599](https://github.com/unslothai/unsloth/pull/20599) bitsandbytes stand-in: keep 2 to 4 NF4 rows with a bias on the rows GEMV
- [#20628](https://github.com/unslothai/unsloth/pull/20628) Studio: move the sd.cpp prebuilt pin to uf22ff38 (Metal F16 LoRA merge no longer aborts)
- [#20604](https://github.com/unslothai/unsloth/pull/20604) Server distillation: send the teacher request before the student forward
- [#20590](https://github.com/unslothai/unsloth/pull/20590) Tests: CPU step, zero copy and Qwen3.5 tree tests run on ROCm hosts and transformers 5.24
- [#20591](https://github.com/unslothai/unsloth/pull/20591) GGUF: keep a bf16 model's conversion at bf16 on hosts without a bf16 GPU
- [#20393](https://github.com/unslothai/unsloth/pull/20393) Studio summary compaction: enforce the idle and total limits on Python 3.10
- [#20569](https://github.com/unslothai/unsloth/pull/20569) Studio: LoRA addmm epilogue takes pinned scales and stacked adapters in one pass
- [#20595](https://github.com/unslothai/unsloth/pull/20595) Expert parallel: assemble the 4.x per-expert loop's outputs with one copy
- [#20596](https://github.com/unslothai/unsloth/pull/20596) GRPO full finetuning: optional host-resident reference model (UNSLOTH_OFFLOAD_REF_MODEL)
- [#20572](https://github.com/unslothai/unsloth/pull/20572) Pin the GPU class in the planned float8 formats refusal test
- [#20589](https://github.com/unslothai/unsloth/pull/20589) FSDP2: opt-in partial CPU offload of the last N decoder units (-42.7% step at half)
- [#20594](https://github.com/unslothai/unsloth/pull/20594) Tests: fp fusion guard skips weakref calls and string-keyed op lookups
- [#20538](https://github.com/unslothai/unsloth/pull/20538) Studio sandbox: approved host-path calls stay in the OS sandbox, seeing only the approved paths
- [#20468](https://github.com/unslothai/unsloth/pull/20468) Studio GGUF: send a no-argument client tool call's arguments as {}, not an empty string
- [#20542](https://github.com/unslothai/unsloth/pull/20542) Server distillation: score the support ids with one vocabulary pass per token
- [#20600](https://github.com/unslothai/unsloth/pull/20600) Studio video: decode MiniMax-H3 straight into a host uint8 clip
- [#20603](https://github.com/unslothai/unsloth/pull/20603) Studio: move the sd.cpp prebuilt pin to u626b0cc (Metal KV-tail flash attention, Vulkan coopmat1 flash attention)
- [#20583](https://github.com/unslothai/unsloth/pull/20583) FSDP2: 16-bit gradient reduce transport on by default where it is exact (2 ranks, float16)
- [#20580](https://github.com/unslothai/unsloth/pull/20580) FSDP2: zero gradients for unrouted ModuleList experts (wrong reduce-scatter sums on MoE)
- [#20573](https://github.com/unslothai/unsloth/pull/20573) Tensor parallel: allow packed and padding-free rows
- [#20567](https://github.com/unslothai/unsloth/pull/20567) qat_int4: stop register spills at groups past 128 (frees the driver-held stack)
- [#20555](https://github.com/unslothai/unsloth/pull/20555) DeepSeek-V4.1: hc_post without the FP32 [b, s, hc, hc, d] temporary
- [#20515](https://github.com/unslothai/unsloth/pull/20515) int8 LoRA base on T4 (sm_75): cuBLAS torch._int_mm forward, 16-bit input gradient
- [#20550](https://github.com/unslothai/unsloth/pull/20550) Tensor parallel: skip vocab CE row compaction during CUDA graph capture
- [#20592](https://github.com/unslothai/unsloth/pull/20592) Studio diffusion: build the token-split replica at load so the first render is not slower
- [#20537](https://github.com/unslothai/unsloth/pull/20537) DDP: lazy gradient buckets by default for full finetuning with gradient accumulation
- [#20352](https://github.com/unslothai/unsloth/pull/20352) Studio: show the time zone on chat timestamps
- [#20561](https://github.com/unslothai/unsloth/pull/20561) Repair two repo-wide CI failures: raw torch.version.hip read and sub-0.1s clock bounds in the single-run guard tests
- [#20546](https://github.com/unslothai/unsloth/pull/20546) FSDP2 half gather: fall back to float32 for a Linear seen outside float16 autocast
- [#20549](https://github.com/unslothai/unsloth/pull/20549) PrefixGrouper GDN: keep plain calls fullgraph traceable, avoid the Hopper TRL backward guard, bound hook bookkeeping
- [#20533](https://github.com/unslothai/unsloth/pull/20533) bitsandbytes stand-in: add an fp16 bias before rounding in the 2 to 16 row NF4 kernel
- [#20552](https://github.com/unslothai/unsloth/pull/20552) Repair two repo-wide CI failures: Connection reasoning count on /v1/responses and the PEP 604 ratchet
- [#20551](https://github.com/unslothai/unsloth/pull/20551) Block compile ref parity GPU tests: pin the checkout and assert compiled blocks ran
- [#20535](https://github.com/unslothai/unsloth/pull/20535) GGUF: read a dense gguf_file load's config from the GGUF
- [#20534](https://github.com/unslothai/unsloth/pull/20534) TP / EP MoE: keep index_add_ / index_select off CUDA for the expert row combine
- [#20557](https://github.com/unslothai/unsloth/pull/20557) GRPO: warn that the step learns nothing when every completion is truncated and masked
- [#20554](https://github.com/unslothai/unsloth/pull/20554) DoRA: compute the factored weight norm once per optimizer step

#### 🐛 New Issues
- [#20647](https://github.com/unslothai/unsloth/issues/20647) [bug] Failed to load model: llama-server failed to start. Check that the GGUF file is valid and you have enough memory. 💬3
- [#20702](https://github.com/unslothai/unsloth/issues/20702) [Bug] Desktop app on Windows 11 ARM64 (RTX Spark N1X): GPU not detected because Smart App Control blocks NumPy's _umath_linalg .pyd `feature request` `bug` 💬2
- [#20833](https://github.com/unslothai/unsloth/issues/20833) [Bug] 'Full access' mode still runs inside a sandbox 💬1
- [#20792](https://github.com/unslothai/unsloth/issues/20792) [Bug] App closing when playing Video `feature request` `bug` 💬1
- [#20655](https://github.com/unslothai/unsloth/issues/20655) [Feature] SKILL.md: honor user-invocable: false; hide agent-only skills from the @ menu 💬1
- [#20630](https://github.com/unslothai/unsloth/issues/20630) [Bug] 'Run automatically' approval mode pauses unfocused chats at approval gates 💬1
- [#20565](https://github.com/unslothai/unsloth/issues/20565) [Bug] Incorrect/impossible PCI-E lane count detection in model loader GPUs selection `feature request` `bug` 💬1
- [#20788](https://github.com/unslothai/unsloth/issues/20788) [Bug] Project working folder is unavailable on relaunch? `feature request` `bug` 💬1
- [#20835](https://github.com/unslothai/unsloth/issues/20835) [Feature Request] Add AMD ONNX (OGA) & NPU + iGPU Hybrid execution support in Unsloth Desktop `feature request`
- [#20826](https://github.com/unslothai/unsloth/issues/20826) [Bug] Move unsloth-tmp out of the project working directory `feature request` `bug`
- [#20649](https://github.com/unslothai/unsloth/issues/20649) [Feature] Unsloth Desktop Translation Mode Improvements Part 3 `feature request`
- [#20796](https://github.com/unslothai/unsloth/issues/20796) [Feature] Bring Unsloth's MTP speedup to Macs via MTPLX `feature request`
- [#20745](https://github.com/unslothai/unsloth/issues/20745) [Feature Request][Studio][RAG] Add tool-result-driven Project Sources retrieval during multi-step agent workflows `feature request`
- [#20676](https://github.com/unslothai/unsloth/issues/20676) [Bug] Studio RAG drops EPUB chapters with supported manifest fallbacks
- [#20610](https://github.com/unslothai/unsloth/issues/20610) [Studio] Allow overriding the default project working directory
- [#20611](https://github.com/unslothai/unsloth/issues/20611) [Feature] Add settings export/import across installations

#### 🔒 Closed Issues
- [#20647](https://github.com/unslothai/unsloth/issues/20647) [bug] Failed to load model: llama-server failed to start. Check that the GGUF file is valid and you have enough memory.
- [#9735](https://github.com/unslothai/unsloth/issues/9735) [Feature] Unsloth Desktop - Custom Project Home Directory location in Settings
- [#19486](https://github.com/unslothai/unsloth/issues/19486) [Feature] Expose thinking toggle for llama.cpp connections
- [#20376](https://github.com/unslothai/unsloth/issues/20376) [Bug] freezes On the Linux desktop version
- [#20676](https://github.com/unslothai/unsloth/issues/20676) [Bug] Studio RAG drops EPUB chapters with supported manifest fallbacks
- [#20610](https://github.com/unslothai/unsloth/issues/20610) [Studio] Allow overriding the default project working directory

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,222 · **Open issues:** 448 · **Last push:** <1h ago

On December 3, 2026, there were no new releases for AIBrix; however, several important developments occurred in the codebase. Key merged pull requests included enhancements to gateway functionality with #3704, which fixed a bug in the Helm chart concerning Envoy OTLP export duration, and #3694, which improved performance by classifying prompt media shape before parsing requests. Additionally, documentation was updated with #3713 to assist in building the gateway package in KV event sync guides, while #3712 streamlined the codebase by removing unused unexported gateway helpers. Among the newly reported issues, #3718 stands out, highlighting a significant bug where a scaled-out pod fails to receive prefix-cache traffic for prompts already cached elsewhere, indicating potential performance concerns.

#### ✅ Merged PRs
- [#3694](https://github.com/vllm-project/aibrix/pull/3694) [Perf] Classify prompt media shape before parsing the request body (#3680)
- [#3704](https://github.com/vllm-project/aibrix/pull/3704) [Bug] Bound Envoy OTLP export duration in the Helm chart
- [#3713](https://github.com/vllm-project/aibrix/pull/3713) [Docs] Build the gateway package in KV event sync guides
- [#3720](https://github.com/vllm-project/aibrix/pull/3720) [Misc] Add tests for the inflight and auth gateway packages and return the ModelWakeRequester interface
- [#3716](https://github.com/vllm-project/aibrix/pull/3716) [Misc] Cover untested routing paths in gateway/algorithms
- [#3712](https://github.com/vllm-project/aibrix/pull/3712) [Misc] Remove unused unexported gateway helpers
- [#3707](https://github.com/vllm-project/aibrix/pull/3707) [Refactor] Reorganize gateway helpers and tests by source file
- [#3693](https://github.com/vllm-project/aibrix/pull/3693) [Test] Reset cached custom collectors when a test swaps the registry (#3679)

#### 🐛 New Issues
- [#3708](https://github.com/vllm-project/aibrix/issues/3708) [Refactor] Move pkg/plugins/gateway to pkg/gateway (pure move, import-path change only) `area/gateway` `triage/needs-information` `kind/feature` `area/website` 💬3
- [#3722](https://github.com/vllm-project/aibrix/issues/3722) [Bug] An async video job is deleted when it is polled while its pod is being updated, because GetPod misses the pod mid-update `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬2
- [#3719](https://github.com/vllm-project/aibrix/issues/3719) [Bug] With the default single gateway replica, a rollout fails every request for ~13 s because maxUnavailable is 1 `kind/bug` `area/gateway` 💬2
- [#3718](https://github.com/vllm-project/aibrix/issues/3718) [Bug] With the default blend, a scaled-out pod gets no prefix-cache traffic for prompts already cached elsewhere `kind/bug` `area/gateway` 💬2
- [#3710](https://github.com/vllm-project/aibrix/issues/3710) [Bug] SLO router and SLOQueue specs fail on a repeat run because package state is not reset `kind/bug` `area/gateway` `area/cicd` 💬2
- [#3706](https://github.com/vllm-project/aibrix/issues/3706) [Gateway] least-request: weight active async jobs above one request `area/gateway` `kind/misc` 💬2

#### 🔒 Closed Issues
- [#3557](https://github.com/vllm-project/aibrix/issues/3557) [RFC]: Reorganize pkg/plugins/gateway into topic files and subpackages (no behavior change)
- [#3564](https://github.com/vllm-project/aibrix/issues/3564) [Bug] prefix-cache-preble logs the full detokenized prompt
- [#3679](https://github.com/vllm-project/aibrix/issues/3679) [Bug] Histogram metrics test fails on repeat runs because the collector is cached across registries
- [#3719](https://github.com/vllm-project/aibrix/issues/3719) [Bug] With the default single gateway replica, a rollout fails every request for ~13 s because maxUnavailable is 1
- [#3718](https://github.com/vllm-project/aibrix/issues/3718) [Bug] With the default blend, a scaled-out pod gets no prefix-cache traffic for prompts already cached elsewhere
- [#3710](https://github.com/vllm-project/aibrix/issues/3710) [Bug] SLO router and SLOQueue specs fail on a repeat run because package state is not reset

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,607 · **Open issues:** 713 · **Last push:** 1h ago

On December 3, 2026, there were no new releases for Semantic Router, but multiple important developments occurred. Notably, two pull requests were merged: one that improved the run view, usage, and connect functionalities to better reflect actions taken (PR #7087), and another that optimized the CI/build process by installing the CLI once for unit tests (PR #7840). Among the new issues, the bug report regarding log probabilities in streamed chat completions (issue #7852) drew particular attention, highlighting a critical flaw that impacts functionality. Other reported issues included documentation discrepancies and various bugs affecting models and configurations, reflecting ongoing refinements and adjustments in the software.

#### ✅ Merged PRs
- [#7087](https://github.com/vllm-project/semantic-router/pull/7087) [Bug] Make the run view, usage and connect show what happened
- [#7840](https://github.com/vllm-project/semantic-router/pull/7840) [CI/Build] Install the CLI once for unit tests

#### 🐛 New Issues
- [#7852](https://github.com/vllm-project/semantic-router/issues/7852) [Bug] Request graph LogprobAtLeast returns false for streamed chat completions with token logprobs `accepted` `in-progress` `wg/mom-routing` 💬4
- [#7897](https://github.com/vllm-project/semantic-router/issues/7897) [Docs] dashboard README misstates the DASHBOARD_STATUS_DB_PATH default `accepted` `wg/developer-experience-ecosystem` `documentation` 💬2
- [#7898](https://github.com/vllm-project/semantic-router/issues/7898) [Docs] zh-Hans configuration page is missing listener and pricing fields present in English `accepted` `wg/developer-experience-ecosystem` `documentation` 💬2
- [#7899](https://github.com/vllm-project/semantic-router/issues/7899) [Bug] Bodyless upstream statuses abort the exchange when the gateway writes an empty body `bug` `accepted` `wg/data-plane-networking` 💬2
- [#7893](https://github.com/vllm-project/semantic-router/issues/7893) [Feature] Model runtime: let short Decision requests run between the layers of a long one `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#7906](https://github.com/vllm-project/semantic-router/issues/7906) [Release] Prepare v0.5.0 version contract and catalog snapshot `accepted` `owner/maintainers` 💬1
- [#7858](https://github.com/vllm-project/semantic-router/issues/7858) [Bug] Chat replies from DeepSeek, Mistral and vLLM fail with invalid_chat_finish_reason `bug` `accepted` `wg/data-plane-networking` 💬1
- [#7902](https://github.com/vllm-project/semantic-router/issues/7902) [Feature] Add a System Duo routing plugin for Magpie `needs-acceptance` 💬1
- [#7889](https://github.com/vllm-project/semantic-router/issues/7889) [Bug] Operator overwrites an externally managed HPA when autoscaling is enabled `bug` `accepted` `wg/enterprise-environment` 💬1
- [#7883](https://github.com/vllm-project/semantic-router/issues/7883) [Bug] vllm-sr connect advises Router Learning that samples the main agent's model `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬1
- [#7915](https://github.com/vllm-project/semantic-router/issues/7915) [Bug] AMD ROCm guide installs the stable CLI before validating a main-branch recipe `needs-acceptance` `wg/developer-experience-ecosystem`
- [#7913](https://github.com/vllm-project/semantic-router/issues/7913) [Bug] A retryable Looper budget 429 reports the balance from before its sibling hops settled `needs-acceptance` `wg/data-plane-networking`
- [#7912](https://github.com/vllm-project/semantic-router/issues/7912) [Bug] System One get-started pages use question fields that vllm-sr/5.0 refuses `needs-acceptance` `wg/developer-experience-ecosystem`

#### 🔒 Closed Issues
- [#7691](https://github.com/vllm-project/semantic-router/issues/7691) [Bug] Batch classification returns 500 for blank text elements
- [#7616](https://github.com/vllm-project/semantic-router/issues/7616) [Bug] Count recipe conformance signal coverage within each recipe
- [#6810](https://github.com/vllm-project/semantic-router/issues/6810) [Bug] Response-stage context rules can treat partially unreadable tool results as fully inspected
- [#7742](https://github.com/vllm-project/semantic-router/issues/7742) [Bug] Model runtime: serve options are not range-checked, so --max-request-bytes 0 starts a ready server that refuses every request
- [#7743](https://github.com/vllm-project/semantic-router/issues/7743) [Bug] Model runtime: task_heads packages saved by Transformers 5 fail to load because special_tokens_map.json is required
- [#4470](https://github.com/vllm-project/semantic-router/issues/4470) [Bug] zh-Hans docs intro link 404s into /docs/intro/overview/use-cases after Netlify case-fold redirect
- [#7172](https://github.com/vllm-project/semantic-router/issues/7172) [Feature] Add Claude Haiku 5.5 to the Model Catalog
- [#6593](https://github.com/vllm-project/semantic-router/issues/6593) [Feature] Expose turn-index and trajectory-position metadata to routing decisions for agentic requests
- [#7906](https://github.com/vllm-project/semantic-router/issues/7906) [Release] Prepare v0.5.0 version contract and catalog snapshot
- [#7788](https://github.com/vllm-project/semantic-router/issues/7788) [Bug] Standalone Router stops reloading after atomic replacement of a symlinked config target
- [#7776](https://github.com/vllm-project/semantic-router/issues/7776) [Bug] recipe-lab record-draft drafts a candidate whose final verdict failed

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*