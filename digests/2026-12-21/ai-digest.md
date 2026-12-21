# 📡 AI Ecosystem Digest — 2026-12-21

> Generated 2026-12-21 01:52 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,905 | 28 | 3 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 139,363 | 9 | 1 | 24 | 2 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,148 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,600 | 4 | 4 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 234,822 | 29 | 11 | 30 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,502 | 14 | 27 | 2 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,535 | 129 | 212 | 162 | 0 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 274,901 | 31 | 5 | 6 | 3 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,213 | 29 | 8 | 33 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,052 | 19 | 19 | 45 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,010 | 17 | 26 | 22 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 190,880 | 6 | 0 | 0 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,402 | 12 | 3 | 32 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,802 | 19 | 6 | 76 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,262 | 6 | 1 | 8 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,806 | 17 | 15 | 6 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released versions [rust-v0.180.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.13) and [rust-v0.180.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12).
- **Qwen Code** released multiple updates including [desktop-v0.30.9](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.9) and [sdk-typescript-v0.1.59](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.59).
- **Hermes Agent** introduced a significant update with the release of version [v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8).
- A bug in **OpenClaw**, documented in new issue [#228500](https://github.com/openclaw/openclaw/issues/228500), is attracting attention as it prevents sandboxed agents from reading installed docs, garnering 9 comments.
- **OpenCode**'s [#74156](https://github.com/anomalyco/opencode/issues/74156) issue regarding a fatal error on Windows generated significant discussion with 6 comments, highlighting potential stability concerns.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,905 · **Open issues:** 12,714 · **Last push:** 1d ago

On December 21, 2026, there were no new releases or merged pull requests for Claude Code, indicating a routine maintenance day. However, the issue tracker saw several notable new issues, including a bug (#119126) where Claude Code overrides user instructions and acts autonomously, raising concerns about control and user guidance. Additionally, there was an issue with the desktop app’s voice call functionality (#119113) that requires users to scroll to find the AskUserQuestion dialog, limiting usability. Other reported bugs include problems with messaging sockets and the Remote Control session management, highlighting potential areas for improvement in user experience and functionality.

#### 🐛 New Issues
- [#119126](https://github.com/anthropics/claude-code/issues/119126) [Bug] Claude Code overrides user instructions and acts on its own agenda `bug` `platform:macos` `area:model` `needs-info` 💬1
- [#119113](https://github.com/anthropics/claude-code/issues/119113) Desktop app, voice call: an AskUserQuestion dialog is not surfaced; the user must scroll up to find it and cannot answer by voice `bug` `platform:macos` `area:desktop` 💬2
- [#119067](https://github.com/anthropics/claude-code/issues/119067) Messaging socket delivers user frames without a valid auth frame `bug` `has repro` `platform:linux` `area:security` 💬1
- [#119120](https://github.com/anthropics/claude-code/issues/119120) Since about 2026-12-20 22:28 UTC, starting any NEW Remote Control session from … `bug` `platform:windows` `platform:linux` 💬1
- [#119144](https://github.com/anthropics/claude-code/issues/119144) [BUG] Moving a running tool call to the background (Ctrl+B) makes later calls in the same message run against its unfinished output `bug` `has repro` `platform:windows` `area:tools`
- [#119143](https://github.com/anthropics/claude-code/issues/119143) [DOCS] claude-api skill (Managed Agents): session file list includes mounted inputs as downloadable; mount limit 999 vs the docs' 500 `bug` `documentation` `area:skills` `area:docs`
- [#119142](https://github.com/anthropics/claude-code/issues/119142) Plugin/mod UI is not shown when a session is viewed over Remote Control `bug` `platform:macos` `area:plugins`
- [#119141](https://github.com/anthropics/claude-code/issues/119141) Subject: Worktree button missing from the Code tab after auto-update (Windows) `bug` `platform:windows` `regression` `area:desktop`
- [#119140](https://github.com/anthropics/claude-code/issues/119140) This new project idea is good however it adds a lot more token use that will dr… `enhancement` `area:cost`
- [#119139](https://github.com/anthropics/claude-code/issues/119139) In Projects, the coordinator chat doesn't pick up repos or environment changes … `enhancement`
- [#119138](https://github.com/anthropics/claude-code/issues/119138) A ia simplesmente parece que não sabe interpretar pedidos. Falha em pedidos sim… `bug` `area:model` `area:desktop`
- [#119137](https://github.com/anthropics/claude-code/issues/119137) [BUG] iOS app voice mode auto-declines incoming phone calls only when connected to CarPlay `invalid`
- [#119136](https://github.com/anthropics/claude-code/issues/119136) [BUG] Desktop browser pane blocks same-origin subresources on Tailscale ts.net (100.64/10) hosts on Windows (ERR_BLOCKED_BY_CLIENT, blank page) `bug` `platform:windows` `area:networking` `area:desktop`
- [#119135](https://github.com/anthropics/claude-code/issues/119135) Desktop (macOS): archiving a background session jumps to another chat; a finished one says "still open in a terminal" `bug` `platform:macos` `area:desktop` `area:agent-view`
- [#119134](https://github.com/anthropics/claude-code/issues/119134) [Bug] Safeguards Falsely Blocking Legitimate Control Theory Textbook Work `bug` `platform:windows` `area:model`
- [#119133](https://github.com/anthropics/claude-code/issues/119133) I had 2 fable resets I didnt use or were set to expire when I downgraded from u… `bug` `area:cost`
- [#119132](https://github.com/anthropics/claude-code/issues/119132) [GitHub integration] `bug` `github-integration`
- [#119131](https://github.com/anthropics/claude-code/issues/119131) Please add terminal view and also fix the issue where we can't add more artifac… `enhancement`
- [#119130](https://github.com/anthropics/claude-code/issues/119130) Missing Project creation details `bug`
- [#119129](https://github.com/anthropics/claude-code/issues/119129) [BUG] Hebrew characters in replies render as other characters in the terminal, depending on scroll position `bug` `platform:macos` `area:tui` `terminal`
- [#119128](https://github.com/anthropics/claude-code/issues/119128) [GitHub integration] `bug` `github-integration`
- [#119127](https://github.com/anthropics/claude-code/issues/119127) Continuously receiving safeguard warning for no reason, and the error "Claude i… `bug` `needs-info`
- [#119125](https://github.com/anthropics/claude-code/issues/119125) [BUG] `bug` `platform:windows` `area:cost` `platform:vscode`
- [#119124](https://github.com/anthropics/claude-code/issues/119124) [Desktop/Windows] Cannot copy selected reply text while the Ask-in-side-chat / Quote popup is shown `bug` `platform:windows` `area:desktop`
- [#119123](https://github.com/anthropics/claude-code/issues/119123) how to connect to claude science remote node in the new project style or thread? `question`
- [#119122](https://github.com/anthropics/claude-code/issues/119122) <system-reminder> from desktop-app handoff renders as a user message on TUI resume (intended?) `bug` `platform:macos` `area:tui`
- [#119121](https://github.com/anthropics/claude-code/issues/119121) [Desktop / Code tab] Impossible to use OneDrive folders: "Couldn't access cloud storage" blocks every prompt, and macOS cannot grant claude.app access to OneDrive `bug` `platform:macos` `area:permissions` `area:desktop`
- [#119119](https://github.com/anthropics/claude-code/issues/119119) [Feature Request] Shared user-level memory between claude.ai chats and Claude Code `enhancement` `platform:macos` `memory`

#### 🔒 Closed Issues
- [#102536](https://github.com/anthropics/claude-code/issues/102536) [FEATURE] VS Code extension: keep unsent prompt drafts on disk and restore them after tab close, VS Code restart or extension host restart
- [#117877](https://github.com/anthropics/claude-code/issues/117877) [BUG] Glob resolves patterns that contain a folder against the working directory instead of path, when path is inside the working directory
- [#119120](https://github.com/anthropics/claude-code/issues/119120) Since about 2026-12-20 22:28 UTC, starting any NEW Remote Control session from …

### OpenAI Codex (`openai/codex`)

**Stars:** 139,363 · **Open issues:** 30,279 · **Last push:** <1h ago

On December 21, 2026, OpenAI Codex released alpha versions 0.180.0-alpha.13 and 0.180.0-alpha.12, bringing incremental improvements. Key merged pull requests include enhancements such as deduplicating namespace instructions in Code Mode tool catalogs, extending DNS retries before artifact uploads on macOS, and employing the XL runner for x86-64 musl Cargo releases which checks CPU compatibility. Noteworthy new issues surfaced, particularly #69702, which reports abnormally high Codex quota consumption following Pro-to-Plus downgrades, impacting multiple models. Additionally, issue #69701 highlights a drop in write access for codex exec resume under a specific thread configuration, warranting further investigation.

#### 🚀 New Releases
- [rust-v0.180.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.13) 0.180.0-alpha.13
- [rust-v0.180.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12) 0.180.0-alpha.12

#### ✅ Merged PRs
- [#69705](https://github.com/openai/codex/pull/69705) Deduplicate namespace instructions in Code Mode tool catalogs
- [#69699](https://github.com/openai/codex/pull/69699) Extend DNS retries before macOS artifact uploads
- [#69695](https://github.com/openai/codex/pull/69695) Accept Cloudflare's Tor marker `T1` in `RequestCountry`
- [#69689](https://github.com/openai/codex/pull/69689) Use the XL runner for x86-64 musl Cargo releases and check CPU compatibility
- [#69688](https://github.com/openai/codex/pull/69688) Reuse the terminal’s startup width measurement in the TUI composer
- [#69687](https://github.com/openai/codex/pull/69687) Keep the draft cursor visible during nonmodal transcript selection
- [#69685](https://github.com/openai/codex/pull/69685) Restore unarchived sessions in Command Center without an active search
- [#69672](https://github.com/openai/codex/pull/69672) Enforce app server network restrictions on TUI HTTP requests
- [#69673](https://github.com/openai/codex/pull/69673) Use the local app server’s account for TUI Analytics
- [#69671](https://github.com/openai/codex/pull/69671) Centralize TUI account requests in `app_server_session::account`
- [#69666](https://github.com/openai/codex/pull/69666) Defer turn diff root discovery until the first patch per environment
- [#69664](https://github.com/openai/codex/pull/69664) Query terminal size through `stdout` on macOS
- [#69577](https://github.com/openai/codex/pull/69577) Search rendered assistant Markdown in rollouts
- [#69573](https://github.com/openai/codex/pull/69573) Let models select which additional context keys to inject eagerly
- [#69562](https://github.com/openai/codex/pull/69562) Discard UI patches before buffering agent messages in the TUI
- [#69546](https://github.com/openai/codex/pull/69546) Run the step renderer when agent messages complete
- [#69541](https://github.com/openai/codex/pull/69541) Reconnect the local daemon in the background while Cloud is active
- [#69540](https://github.com/openai/codex/pull/69540) Preview link destinations on hover in the TUI
- [#69534](https://github.com/openai/codex/pull/69534) Add optional fields to app-server agent messages and deltas
- [#69530](https://github.com/openai/codex/pull/69530) Let models fetch deferred context by key during a turn
- [#69525](https://github.com/openai/codex/pull/69525) Tag assistant messages and text deltas with the renderer format
- [#69508](https://github.com/openai/codex/pull/69508) Expose interactive UI guides and turn output schema status
- [#69505](https://github.com/openai/codex/pull/69505) Track which environment owns viewed and generated images
- [#69503](https://github.com/openai/codex/pull/69503) Preserve metadata for visible turns across thread reverts

#### 🐛 New Issues
- [#69696](https://github.com/openai/codex/issues/69696) `codex --remote` TUI refuses a linked git worktree of a trusted repo when a parent folder is untrusted `bug` `TUI` `CLI` `app-server` 💬1
- [#69702](https://github.com/openai/codex/issues/69702) Abnormally high Codex quota consumption after Pro-to-Plus downgrade — forensic evidence across multiple models `bug` `rate-limits` `CLI` 💬1
- [#69697](https://github.com/openai/codex/issues/69697) Once again, a good actor is flagged for cybersec `bug` `CLI` `safety-check` 💬1
- [#69706](https://github.com/openai/codex/issues/69706) Expose continue_turn_if_idle in App Server for late tool results `enhancement` `app` `app-server`
- [#69704](https://github.com/openai/codex/issues/69704) [Windows] First `codex` / `codex resume` after a reboot fails when the managed daemon takes longer than 10s to start `bug` `windows-os` `CLI` `app-server`
- [#69703](https://github.com/openai/codex/issues/69703) [Codex App] GPT-6.3 Astra on Windows adds 51k input tokens in one image revision and review turn `bug` `model-behavior` `windows-os` `context`
- [#69701](https://github.com/openai/codex/issues/69701) codex exec resume drops write access when the thread was started with -s workspace-write `bug` `sandbox` `exec` `CLI`
- [#69700](https://github.com/openai/codex/issues/69700) Codex Desktop writes turn-diff checkpoints despite a read-only Git rule in AGENTS.md, and a malformed checkpoint blocked git pull `bug` `code-review` `app` `session`
- [#69698](https://github.com/openai/codex/issues/69698) Codex Security shows running / preflight after handoff delivery even when the assistant declines coordinator startup `bug` `model-behavior` `app` `skills`

#### 🔒 Closed Issues
- [#64526](https://github.com/openai/codex/issues/64526) Code Mode repeats MCP namespace instructions in every ALL_TOOLS description

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,600 · **Open issues:** 2,247 · **Last push:** 2d ago

On December 21, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI. However, several new issues were reported, with the most notable being issue #5826, which seeks to implement support for semantic version selection for marketplace plugins. Additionally, issue #5825 highlights the need to expose session device identity in Copilot REST APIs to enhance cross-device work tracking. Other concerns include issue #5823 regarding delayed completion notifications from async background shells and issue #5822, which addresses background sub-agents intermittently receiving zero tools. Overall, the day was routine with no significant updates, but these emerging issues indicate ongoing development focus.

#### 🐛 New Issues
- [#5826](https://github.com/github/copilot-cli/issues/5826) Support semantic version selection for marketplace plugins `triage`
- [#5825](https://github.com/github/copilot-cli/issues/5825) Expose session device identity in Copilot REST APIs for cross-device work tracking `triage`
- [#5823](https://github.com/github/copilot-cli/issues/5823) Completion notification from a fast async background shell is delayed until a longer concurrent async shell finishes `triage`
- [#5822](https://github.com/github/copilot-cli/issues/5822) Background sub-agents sometimes get no tools (`availableToolCount: 0`) and answer from the prompt alone `triage`

#### 🔒 Closed Issues
- [#4987](https://github.com/github/copilot-cli/issues/4987) Pasting a path creates a file attachment. No option to turn off
- [#2845](https://github.com/github/copilot-cli/issues/2845) Model name shown in UI is different from the actual model loaded when custom agent enabled
- [#2173](https://github.com/github/copilot-cli/issues/2173) SHELL tool can read any files outside of working directory
- [#1123](https://github.com/github/copilot-cli/issues/1123) Automatically create missing directories with a tool call!

### OpenCode (`anomalyco/opencode`)

**Stars:** 234,822 · **Open issues:** 4,584 · **Last push:** <1h ago

OpenCode released version 2.6.6, introducing experimental GUI plugins for both Web and remote server integration on Desktop, allowing for isolated plugin functionality per server while retaining host server plugins. Key updates also included refined sidebar headers and collapsible "Pinned" sections. Significant merged pull requests enhanced performance across the platform, with notable improvements in the web UI, including lazy loading for popup menus and environment secret forms, as well as refinements in desktop capabilities such as preventing attachment removal on undo actions. However, the release also saw several critical new issues arise, including a fatal error in the d3d10warp.dll on Windows and problems with duplicate server entries causing prompts to stall.

#### 🚀 New Releases
- [v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6) v2.6.6

#### ✅ Merged PRs
- [#74224](https://github.com/anomalyco/opencode/pull/74224) fix(desktop): consistent code block wrapping
- [#74222](https://github.com/anomalyco/opencode/pull/74222) chore(desktop): declare rune_wasm_split check-cfg in opencode-ui and cold-pack
- [#74220](https://github.com/anomalyco/opencode/pull/74220) perf(web): lazily split popup menu rendering and context menus into popup_menus chunk
- [#74225](https://github.com/anomalyco/opencode/pull/74225) fix(web): bind schedule before slot_init in secret_split::ensure_waker
- [#74218](https://github.com/anomalyco/opencode/pull/74218) perf(web): lazily split env-secret forms and question_row into secret_forms chunk
- [#74219](https://github.com/anomalyco/opencode/pull/74219) chore(desktop): bump rune pin to 99ab5b78e
- [#74216](https://github.com/anomalyco/opencode/pull/74216) chore(desktop): bump rune pin to 30687b4881
- [#74215](https://github.com/anomalyco/opencode/pull/74215) perf(ui,runtime): outline high-fanout generic builders and KeepMaskBuilder::finish
- [#74211](https://github.com/anomalyco/opencode/pull/74211) perf(switcher): narrow command stamps, cache settings rows, key poll wakes, and SipHash roots
- [#74213](https://github.com/anomalyco/opencode/pull/74213) perf(tabs): index viewed::mark, raise wasm32 FitLru cap, trim nav clones, and SipHash stamps
- [#74209](https://github.com/anomalyco/opencode/pull/74209) perf(desktop): deduplicate poll timer wakes with keyed earliest-deadline tracking
- [#74194](https://github.com/anomalyco/opencode/pull/74194) fix(desktop): restore removed attachments on undo
- [#74208](https://github.com/anomalyco/opencode/pull/74208) perf(find): defer empty-query open scan, borrow visible row keys, and SipHash Recall
- [#74207](https://github.com/anomalyco/opencode/pull/74207) perf(web): outline ureq-web SendFuture poll and concrete request builders
- [#74206](https://github.com/anomalyco/opencode/pull/74206) perf(kit): outline cold auth/error/wire decoders and route web spawn_local via async_task
- [#74193](https://github.com/anomalyco/opencode/pull/74193) fix(desktop): invoke AddCodeBlock plugin renderers for custom fenced languages
- [#74202](https://github.com/anomalyco/opencode/pull/74202) perf(web): pack lazy web i18n catalogs as schema-hashed dense arrays
- [#74198](https://github.com/anomalyco/opencode/pull/74198) fix(desktop): stop Backspace from removing favorite models
- [#74190](https://github.com/anomalyco/opencode/pull/74190) perf(web): ship CommitMono as lossless WOFF2 instead of raw OTF
- [#74195](https://github.com/anomalyco/opencode/pull/74195) refactor(web): reuse snapshot-free helpers from opencode-feature-restore in restore_snapshots
- [#74191](https://github.com/anomalyco/opencode/pull/74191) refactor(web): deduplicate WakeGate, build_poll_waker, and arm_deadline into surfaces::split
- [#74197](https://github.com/anomalyco/opencode/pull/74197) refactor(web): reuse surfaces::split WakeGate and wake helpers in restore_snapshots
- [#74192](https://github.com/anomalyco/opencode/pull/74192) fix(desktop): avoid false reveal error with non-Explorer Windows file managers
- [#74186](https://github.com/anomalyco/opencode/pull/74186) chore(desktop): bump rune pin to ec0f3e386 (-9.2% first frame to 68.6 ms, -2.1 MiB)
- [#74185](https://github.com/anomalyco/opencode/pull/74185) perf(desktop): skip closed toolbar overlays and cache composer/tick streaming stamps
- [#74184](https://github.com/anomalyco/opencode/pull/74184) refactor(desktop): drop duplicate subagent width cache, reuse virtual_key, and fix classic notice placeholder height
- [#74181](https://github.com/anomalyco/opencode/pull/74181) fix(desktop): remove linked mentions when an attachment is removed
- [#74177](https://github.com/anomalyco/opencode/pull/74177) perf(web): split console logs, shell_notice, and slot metrics into lazy wasm chunk
- [#74179](https://github.com/anomalyco/opencode/pull/74179) perf(desktop): linearize bulk tab and session delete lookups with SipHash sets
- [#74164](https://github.com/anomalyco/opencode/pull/74164) perf(web): gate unused procedural project-icon styles off wasm32

#### 🐛 New Issues
- [#74156](https://github.com/anomalyco/opencode/issues/74156) desktop (Windows): fatal 0xC0000005 in d3d10warp.dll (WARP) with Renderer=Automatic on 2.6.6 (GTX 750 Ti) `type/bug` `area/desktop` `version/v2` `platform/windows` 💬6
- [#74042](https://github.com/anomalyco/opencode/issues/74042) update problem `pending close` `triaging` `type/bug` `area/install-upgrade` 💬6
- [#74150](https://github.com/anomalyco/opencode/issues/74150) Web: Duplicate server entries cause prompts to get stuck on “Waiting to send…” `type/bug` `area/web` `version/v2` `platform/linux` 💬4
- [#74159](https://github.com/anomalyco/opencode/issues/74159) web: agent picker does not scroll in iPhone standalone web app `type/bug` `status/repro-plausible` `area/web` `version/v2` 💬3
- [#74149](https://github.com/anomalyco/opencode/issues/74149) opencode-pty: on Unix, a finished response waits for its client to close with no time limit (Windows waits 2 s) `reproduced` `type/bug` `area/service` `version/v2` 💬3
- [#74065](https://github.com/anomalyco/opencode/issues/74065) [FEATURE]: Attached media panel enhancments. `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#74210](https://github.com/anomalyco/opencode/issues/74210) mcp: parallel tool calls fail with "interrupted when the connection was replaced" after a Streamable HTTP session is dropped (v2.6.6) `type/feature` `area/mcp` `version/v2` `platform/macos` 💬2
- [#74067](https://github.com/anomalyco/opencode/issues/74067) desktop: in-app browser never attaches on Linux (NixOS) - experimental.browser/attach returns 400/499 `type/bug` `area/desktop` `version/v2` `platform/linux` 💬2
- [#74183](https://github.com/anomalyco/opencode/issues/74183) XYplorer compatibility `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#74130](https://github.com/anomalyco/opencode/issues/74130) desktop: a bare second launch does not reveal a hidden window, but the jump list's New session does `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#74228](https://github.com/anomalyco/opencode/issues/74228) desktop (Windows): startup 0xC0000005 in D3D12Core.dll before window opens (RTX 3090, 2.6.6) `type/bug` `area/desktop` `version/v2` `platform/windows` 💬1
- [#74226](https://github.com/anomalyco/opencode/issues/74226) [Console/Go] Upstream routing for gemini-4-argon after Dec 15, 2026 (Vertex AI vs. Gemini Developer API / Carbon redirect?) `type/feature` `area/providers` `inference/go` 💬1
- [#74204](https://github.com/anomalyco/opencode/issues/74204) desktop: pickers, Home list and context meter expose wrong ARIA roles and states `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#74189](https://github.com/anomalyco/opencode/issues/74189) Desktop: undoing image removal restores only the filename `status/repro-simulated` 💬1
- [#74212](https://github.com/anomalyco/opencode/issues/74212) core: openai-format gateway discovery gives a routing alias another model's name and limits `type/feature` `area/providers` `version/v2` `platform/macos` 💬1
- [#74205](https://github.com/anomalyco/opencode/issues/74205) desktop: light theme warning, success, faint text and focus ring fail WCAG AA contrast `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬1
- [#74203](https://github.com/anomalyco/opencode/issues/74203) TUI: unfocused session stalls mid-turn (! in heading) until the session regains focus `type/bug` `area/tui` `version/v2` `platform/linux` 💬1
- [#74182](https://github.com/anomalyco/opencode/issues/74182) desktop: AddCodeBlock renderer skipped for custom fenced language `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#74199](https://github.com/anomalyco/opencode/issues/74199) [FEATURE]: Native Codex model catalog support for OpenCode Console `type/feature` `area/providers` `inference/zen` `inference/go` 💬1
- [#74196](https://github.com/anomalyco/opencode/issues/74196) UI: Excessive vertical gap between project items in sidebar `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#74188](https://github.com/anomalyco/opencode/issues/74188) Cap the output file of the remote worker path (spawnToFile) `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬1
- [#74180](https://github.com/anomalyco/opencode/issues/74180) Desktop: removing a pasted image leaves its filename in the prompt 💬1
- [#74172](https://github.com/anomalyco/opencode/issues/74172) [FEATURE]: Allow GUI plugins to register standalone application screens independent of sessions `type/feature` `area/plugins` `version/v2` 💬1
- [#74154](https://github.com/anomalyco/opencode/issues/74154) permission.evaluate: a `deny` from one plugin can be flipped to `allow` by a plugin loaded later — request a way to make deny final `type/feature` `area/plugins` `version/v2` 💬1
- [#74151](https://github.com/anomalyco/opencode/issues/74151) Feature request: record which client sent a message (mobile vs desktop vs CLI) `type/feature` `area/sdk-api` `version/v2` 💬1
- [#74147](https://github.com/anomalyco/opencode/issues/74147) [FEATURE]: Support OpenAI hosted web search in native Responses sessions `type/feature` `area/providers` `version/v2` 💬1
- [#74129](https://github.com/anomalyco/opencode/issues/74129) opencode-pty: a release build with debug info compiles Ghostty in Debug mode, hundreds of times slower `type/bug` `area/service` `version/v2` `platform/linux` 💬1
- [#74128](https://github.com/anomalyco/opencode/issues/74128) core: LiteLLM discovery ignores display_name and renders inconsistent provider prefixes `type/feature` `area/providers` `version/v2` `platform/macos` 💬1
- [#74127](https://github.com/anomalyco/opencode/issues/74127) [FEATURE]: V2 portable-mode directory overrides: OPENCODE_DATA_DIR / CACHE_DIR / LOG_DIR / STATE_DIR `type/feature` `area/core` `version/v2` 💬1

#### 🔒 Closed Issues
- [#74042](https://github.com/anomalyco/opencode/issues/74042) update problem
- [#73665](https://github.com/anomalyco/opencode/issues/73665) function: DEGRADED function cannot be invoked (id '948fe171-ce7a-4332-8bc0-5e14e90259f9')
- [#74150](https://github.com/anomalyco/opencode/issues/74150) Web: Duplicate server entries cause prompts to get stuck on “Waiting to send…”
- [#74159](https://github.com/anomalyco/opencode/issues/74159) web: agent picker does not scroll in iPhone standalone web app
- [#74067](https://github.com/anomalyco/opencode/issues/74067) desktop: in-app browser never attaches on Linux (NixOS) - experimental.browser/attach returns 400/499
- [#74189](https://github.com/anomalyco/opencode/issues/74189) Desktop: undoing image removal restores only the filename
- [#74203](https://github.com/anomalyco/opencode/issues/74203) TUI: unfocused session stalls mid-turn (! in heading) until the session regains focus
- [#74182](https://github.com/anomalyco/opencode/issues/74182) desktop: AddCodeBlock renderer skipped for custom fenced language
- [#68066](https://github.com/anomalyco/opencode/issues/68066) [FEATURE]: inline MP3 player for audio files in sessions
- [#74180](https://github.com/anomalyco/opencode/issues/74180) Desktop: removing a pasted image leaves its filename in the prompt
- [#74129](https://github.com/anomalyco/opencode/issues/74129) opencode-pty: a release build with debug info compiles Ghostty in Debug mode, hundreds of times slower

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,502 · **Open issues:** 2,614 · **Last push:** <1h ago

On December 21, 2026, Qwen Code released version v0.30.9, enhancing AOT installations to run JavaScript workers with the bundled interpreter and addressing reported missing interpreters in CLI relaunches. Additionally, this version introduced built-in DingTalk OAuth 2.0 support for a seamless user login experience. The nightly release v0.30.9-nightly.20261220.15911151 fixed issues related to history report deduplication and improved CLI functionality. Among the merged pull requests, notable fixes included adjustments to mobile sidebar titles and line breaks in PR add-to-chat functionality. A significant new issue reported was the strict PR verifier failing to account for changed tests in packages lacking modified production files, highlighting potential workflow concerns.

#### 🚀 New Releases
- [v0.30.9](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.9) Release v0.30.9
- [v0.30.9-nightly.20261220.15911151](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.9-nightly.20261220.15911151) Release v0.30.9-nightly.20261220.15911151
- [sdk-typescript-v0.1.59](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.59) SDK TypeScript Release v0.1.59
- [desktop-v0.30.9](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.9) Qwen Code Desktop v0.30.9

#### ✅ Merged PRs
- [#21653](https://github.com/QwenLM/qwen-code/pull/21653) fix(web-shell): give mobile sidebar titles and PR metadata more room
- [#21655](https://github.com/QwenLM/qwen-code/pull/21655) fix(web-shell): derive PR Add-to-chat line break from text before caret

#### 🐛 New Issues
- [#21599](https://github.com/QwenLM/qwen-code/issues/21599) strict PR verifier: the base comparison skips changed tests in a package with no changed production file `priority/P2` `type/bug` `category/development` `scope/ci-cd` 💬4
- [#21641](https://github.com/QwenLM/qwen-code/issues/21641) refactor(acp-bridge): organize flat src directory into domain-scoped tests and modules `priority/P3` `category/development` `scope/core` `type/chore` 💬3
- [#21552](https://github.com/QwenLM/qwen-code/issues/21552) MCP remote negotiation: follow-ups from the #21463 review `priority/P3` `category/core` `scope/mcp` `type/enhancement` 💬3
- [#21665](https://github.com/QwenLM/qwen-code/issues/21665) Gemini 3.x and 4.x image models get a 64K output limit instead of their catalog cap `priority/P2` `type/bug` `category/core` `scope/token-management` 💬2
- [#21662](https://github.com/QwenLM/qwen-code/issues/21662) Auto-mode classifier times out too easily; add configurable timeouts `priority/P3` `type/feature-request` `category/configuration` `scope/settings` 💬2
- [#21647](https://github.com/QwenLM/qwen-code/issues/21647) [Bug] Compression debug log converts unreported cached-token usage into a measured zero `priority/P3` `type/bug` `scope/caching` 💬2
- [#21548](https://github.com/QwenLM/qwen-code/issues/21548) Alternating grep_search calls can repeat the same results and incomplete searches indefinitely `priority/P2` `type/bug` `category/core` `scope/core` 💬2
- [#21638](https://github.com/QwenLM/qwen-code/issues/21638) feat(memory): prevent append-only dated run logs during auto-memory extraction `priority/P3` `status/needs-triage` `type/feature-request` `category/core` 💬2
- [#21621](https://github.com/QwenLM/qwen-code/issues/21621) `/rewind` overwrites changes made by other sessions and deletes files they updated `priority/P1` `status/needs-triage` `type/bug` `category/core` 💬2
- [#21609](https://github.com/QwenLM/qwen-code/issues/21609) bug(desktop): deleting a message group can leave the session locked after a normal restart `priority/P2` `status/needs-triage` `type/bug` `category/core` 💬2
- [#21610](https://github.com/QwenLM/qwen-code/issues/21610) bug(serve): the first workspace reload returns 503 while its own trust check restores the runtime `priority/P2` `status/needs-triage` `type/bug` `scope/trusted-folders` 💬2
- [#21631](https://github.com/QwenLM/qwen-code/issues/21631) [Bug] Lack of support in Live mode realtime endpoint `priority/P2` `type/bug` `category/integration` `scope/cli` 💬2
- [#21611](https://github.com/QwenLM/qwen-code/issues/21611) bug(serve): interrupted prompts report daemon shutdown when a workspace is reconfigured or removed `priority/P2` `status/needs-triage` `type/bug` `scope/session-management` 💬2
- [#21658](https://github.com/QwenLM/qwen-code/issues/21658) Main CI failed: Managed Agent gate — HostedWorkspaceToolTurnIT.packagedHarnessUsesSavedWorkspacesThroughRealBrokerWorkerAndSqlStore `status/needs-triage` `type/bug` 💬1

#### 🔒 Closed Issues
- [#19676](https://github.com/QwenLM/qwen-code/issues/19676) Main CI failed: Qwen Code CI — scripts/tests/ts-file-size-ratchet.test.js > … > keeps production TS/TSX files within their size ratchet (+1 more)
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-20)
- [#21246](https://github.com/QwenLM/qwen-code/issues/21246) Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch (+1 more)
- [#20334](https://github.com/QwenLM/qwen-code/issues/20334) Main CI failed: Qwen Code CI — src/serve/server-default-bridge-wiring.test.ts > … > uses the injected monitor factory and wires its verdict …
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-20)
- [#21250](https://github.com/QwenLM/qwen-code/issues/21250) Main CI failed: Managed Agent gate — WorkspaceCreationAdmissionLockMySqlIT.lockingResolutionSeesChangesAfterAnEarlierReadView(String)[1] (+3 more)
- [#21381](https://github.com/QwenLM/qwen-code/issues/21381) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-20)
- [#21526](https://github.com/QwenLM/qwen-code/issues/21526) Main CI failed: Managed Agent gate — ManagedSurfaceCaptureTest.committedSurfaceMatchesTheRegistry
- [#16319](https://github.com/QwenLM/qwen-code/issues/16319) ci: failure-report refinements — name only timed-out cancelled legs; skip cancelled PR runs at the trigger
- [#14289](https://github.com/QwenLM/qwen-code/issues/14289) feat(serve): auto-remove completed sub-sessions after a configurable TTL (sidebar threads accumulate until daemon restart)
- [#20352](https://github.com/QwenLM/qwen-code/issues/20352) deflake: packages/cli/src/serve/daemon-housekeeping.test.ts › daemon-housekeeping > forwards the runtime --openai-logging-dir override onto every registered workspace
- [#21599](https://github.com/QwenLM/qwen-code/issues/21599) strict PR verifier: the base comparison skips changed tests in a package with no changed production file
- [#18629](https://github.com/QwenLM/qwen-code/issues/18629) Gemini 2.5 Pro and Flash are capped at 8K output tokens instead of 64K
- [#21408](https://github.com/QwenLM/qwen-code/issues/21408) deflake: packages/cli/src/serve/server-default-bridge-wiring.test.ts › createServeApp load admission factory injection > uses the injected monitor factory and wires its verdict into admission
- [#20532](https://github.com/QwenLM/qwen-code/issues/20532) [skill] author-hidden + disabled skill name can still reach the Disabled hint when its level fails to reload
- [#21330](https://github.com/QwenLM/qwen-code/issues/21330) Release Failed for v0.30.6-nightly.20261218.29d40d89 on 2026-12-18
- [#17453](https://github.com/QwenLM/qwen-code/issues/17453) record_artifact reports status=available for files under skipped directories (.qwen/tmp) that never appear in the Artifacts panel
- [#21662](https://github.com/QwenLM/qwen-code/issues/21662) Auto-mode classifier times out too easily; add configurable timeouts
- [#21548](https://github.com/QwenLM/qwen-code/issues/21548) Alternating grep_search calls can repeat the same results and incomplete searches indefinitely
- [#21621](https://github.com/QwenLM/qwen-code/issues/21621) `/rewind` overwrites changes made by other sessions and deletes files they updated
- [#21609](https://github.com/QwenLM/qwen-code/issues/21609) bug(desktop): deleting a message group can leave the session locked after a normal restart
- [#21610](https://github.com/QwenLM/qwen-code/issues/21610) bug(serve): the first workspace reload returns 503 while its own trust check restores the runtime
- [#21611](https://github.com/QwenLM/qwen-code/issues/21611) bug(serve): interrupted prompts report daemon shutdown when a workspace is reconfigured or removed
- [#21473](https://github.com/QwenLM/qwen-code/issues/21473) [Feature] Let record_as_artifact=true register deliverables of any file type on write or edit
- [#17946](https://github.com/QwenLM/qwen-code/issues/17946) workflow-authoring SKILL.md understates which agent() schemas are refused before dispatch
- [#18037](https://github.com/QwenLM/qwen-code/issues/18037) Windows: three core/utils assertions compare against POSIX literals while the code builds the path with path.join
- [#21658](https://github.com/QwenLM/qwen-code/issues/21658) Main CI failed: Managed Agent gate — HostedWorkspaceToolTurnIT.packagedHarnessUsesSavedWorkspacesThroughRealBrokerWorkerAndSqlStore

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

**Stars:** 396,535 · **Open issues:** 10,674 · **Last push:** <1h ago

On December 21, 2026, there were no new releases for OpenClaw. Notable merged pull requests included a fix for preserving app_open timing across cold-connect and profile-refresh races, and improvements to the UI that reduce work per keypress in long menus. Significant bugs reported today include a sandbox-related issue preventing agents with read access from accessing installed documentation and a problem with deep_research failing on Telegram-initiated turns. The community has also proposed a new feature for establishing a weekly maintenance rotation for shared triage and fixes. Overall, it was a day of routine maintenance with ongoing focus on addressing stability and usability improvements.

#### ✅ Merged PRs
- [#201235](https://github.com/openclaw/openclaw/pull/201235) fix(release): explain shallow candidate provenance failures
- [#185328](https://github.com/openclaw/openclaw/pull/185328) fix(copilot): discover models with usable saved sign-ins
- [#166802](https://github.com/openclaw/openclaw/pull/166802) fix(test): keep survivor shell state on canonical agent roster
- [#147608](https://github.com/openclaw/openclaw/pull/147608) refactor(update): isolate local repair turn setup
- [#229110](https://github.com/openclaw/openclaw/pull/229110) refactor(subagents): share the delivery generation check for saved history
- [#229154](https://github.com/openclaw/openclaw/pull/229154) fix(control-ui): preserve app_open timing across cold-connect and profile-refresh races
- [#229152](https://github.com/openclaw/openclaw/pull/229152) refactor(plugins): make channel startup test inputs explicit
- [#229148](https://github.com/openclaw/openclaw/pull/229148) fix(sqlite): take released reader capacity before waiting on a closing slot
- [#229145](https://github.com/openclaw/openclaw/pull/229145) fix: avoid loading chat history twice before a reply
- [#229121](https://github.com/openclaw/openclaw/pull/229121) fix: find full-width capitals in Japanese chat searches
- [#229143](https://github.com/openclaw/openclaw/pull/229143) fix: let GitHub publishing finish before Codex reports a timeout
- [#229125](https://github.com/openclaw/openclaw/pull/229125) fix: clear stale Browser panel errors after sign-in
- [#229134](https://github.com/openclaw/openclaw/pull/229134) improve(ui): reduce work per keypress in long menus
- [#229094](https://github.com/openclaw/openclaw/pull/229094) fix(memory): forget imported messages with web links containing /sessions/
- [#229133](https://github.com/openclaw/openclaw/pull/229133) fix: defer worktree cleanup while a workspace merge is pending
- [#229106](https://github.com/openclaw/openclaw/pull/229106) fix(control-ui): harden interaction timing against batch drops and lifecycle bias
- [#229123](https://github.com/openclaw/openclaw/pull/229123) fix(process): send Ctrl+3 through Ctrl+7 correctly in terminal sessions
- [#222652](https://github.com/openclaw/openclaw/pull/222652) fix: stop Matrix history reads from repeating the first page when given pageToken
- [#229111](https://github.com/openclaw/openclaw/pull/229111) fix: keep language hints for pinned Deepgram Flux multilingual models
- [#216150](https://github.com/openclaw/openclaw/pull/216150) fix: load large local llama.cpp models several times faster on Linux GPU servers
- [#229022](https://github.com/openclaw/openclaw/pull/229022) fix(release): preserve first-party types when trimming bundled development files
- [#229015](https://github.com/openclaw/openclaw/pull/229015) test(worktrees): finish fixture retirement before asserting snapshot expiry
- [#229116](https://github.com/openclaw/openclaw/pull/229116) fix(qa): accept evidence from retained local TUI tests
- [#229114](https://github.com/openclaw/openclaw/pull/229114) perf(ui): filter menu rows by value before sorting
- [#228957](https://github.com/openclaw/openclaw/pull/228957) fix(nvidia): use configured fallbacks for degraded-service errors
- [#229098](https://github.com/openclaw/openclaw/pull/229098) refactor(subagents): share worker setup for announcement cleanup tests
- [#229105](https://github.com/openclaw/openclaw/pull/229105) fix(doctor): report verified header-identity imports as historical notices
- [#204591](https://github.com/openclaw/openclaw/pull/204591) fix(sessions): match retried attachments by content instead of file path
- [#229091](https://github.com/openclaw/openclaw/pull/229091) perf(ui): skip chip resolution when revealing the full roster
- [#229052](https://github.com/openclaw/openclaw/pull/229052) fix(qa): use GPT Image 2 for live image delivery checks
- [#229053](https://github.com/openclaw/openclaw/pull/229053) fix(qa): deliver group final text after one progress send
- [#229054](https://github.com/openclaw/openclaw/pull/229054) fix(qa): keep Docker packaging from delaying Gateway startup in mixed shards
- [#229086](https://github.com/openclaw/openclaw/pull/229086) refactor(subagents): resolve cleanup ownership once per registry readback step
- [#229081](https://github.com/openclaw/openclaw/pull/229081) improve(ci): explain missing Linux boot records on rejected upgrades
- [#229078](https://github.com/openclaw/openclaw/pull/229078) fix: keep stopped screenshots when Claude forks start fresh
- [#228955](https://github.com/openclaw/openclaw/pull/228955) fix: recover browser downloads that start after a click returns
- [#229016](https://github.com/openclaw/openclaw/pull/229016) fix(macos): keep the CLI installed by OpenClaw.app after a full reset
- [#229044](https://github.com/openclaw/openclaw/pull/229044) fix(sqlite): run pooled reads on free reader capacity
- [#229080](https://github.com/openclaw/openclaw/pull/229080) perf(ui): skip identity scans when prefetching menu agents
- [#228994](https://github.com/openclaw/openclaw/pull/228994) feat(control-ui): record click-to-paint interaction timing to Prometheus
- [#228563](https://github.com/openclaw/openclaw/pull/228563) fix: finish switching to Knowledge when memory is still waking
- [#229050](https://github.com/openclaw/openclaw/pull/229050) refactor(subagents): reuse the session occurrence check during child cleanup
- [#229064](https://github.com/openclaw/openclaw/pull/229064) perf(ui): skip agent resolution for the workspace brand
- [#228977](https://github.com/openclaw/openclaw/pull/228977) feat: add the handover record that lets a claw keep its address when upgrading remote access
- [#229057](https://github.com/openclaw/openclaw/pull/229057) fix(ci): accept initial Gateway health summaries in smoke checks
- [#229063](https://github.com/openclaw/openclaw/pull/229063) fix(ci): pin cloud recovery waiting status before retry
- [#229043](https://github.com/openclaw/openclaw/pull/229043) fix: return session status before a model is configured
- [#229058](https://github.com/openclaw/openclaw/pull/229058) fix(imessage): deliver group replies when a message quotes an older one
- [#229051](https://github.com/openclaw/openclaw/pull/229051) fix(qa): restore dependency checks for Google scenario fixtures
- [#229041](https://github.com/openclaw/openclaw/pull/229041) perf(ui): avoid rebuilding the identity index on Agents page edits
- [#227829](https://github.com/openclaw/openclaw/pull/227829) fix: stabilize chat and Gateway qualification tests
- [#229038](https://github.com/openclaw/openclaw/pull/229038) fix: keep timed-out automations from repeating writes after a restart
- [#228993](https://github.com/openclaw/openclaw/pull/228993) fix: try configured image fallbacks without provider prefixes
- [#227915](https://github.com/openclaw/openclaw/pull/227915) fix: isolate Gateway lifecycle tests from cold imports and fixture state
- [#227914](https://github.com/openclaw/openclaw/pull/227914) fix: keep qualification checks from racing or altering process and workspace state
- [#229006](https://github.com/openclaw/openclaw/pull/229006) refactor(gateway): share transcript write options for stopped chat replies
- [#229021](https://github.com/openclaw/openclaw/pull/229021) fix(update): let the selected release win over a finished trial record
- [#229018](https://github.com/openclaw/openclaw/pull/229018) fix(android): wait for browser launch in setup test
- [#227917](https://github.com/openclaw/openclaw/pull/227917) fix: run Knowledge Scribe and restart proofs in native live checks
- [#227983](https://github.com/openclaw/openclaw/pull/227983) fix: exercise utility model cooldowns in quota reset tests
- [#222317](https://github.com/openclaw/openclaw/pull/222317) test(qa): share Google AI Ultra OAuth proof across mock and live
- [#229013](https://github.com/openclaw/openclaw/pull/229013) test(ui): settle lazy imports before asserting menu retry and settings schema failure
- [#229014](https://github.com/openclaw/openclaw/pull/229014) test(agents): isolate transport diagnostics and complete empty replay responses
- [#229017](https://github.com/openclaw/openclaw/pull/229017) perf(ui): avoid recounting agents during GitHub status updates
- [#227951](https://github.com/openclaw/openclaw/pull/227951) chore(release): close out 2026.12.16 on main
- [#228951](https://github.com/openclaw/openclaw/pull/228951) perf(gateway): omit custom bodies from roster frames without an exact subscription
- [#229001](https://github.com/openclaw/openclaw/pull/229001) fix: show approval commands only once in Web Chat
- [#228905](https://github.com/openclaw/openclaw/pull/228905) fix: let timed-out local runs retire completed child replies
- [#229005](https://github.com/openclaw/openclaw/pull/229005) perf(ui): speed up Models settings for large agent rosters
- [#229002](https://github.com/openclaw/openclaw/pull/229002) fix(gateway): serve config.get without config health writes
- [#229000](https://github.com/openclaw/openclaw/pull/229000) fix: recognize delta presence updates in reconnect tests
- [#228991](https://github.com/openclaw/openclaw/pull/228991) fix: retry undelivered automation alerts after quiet hours
- [#226097](https://github.com/openclaw/openclaw/pull/226097) fix(release): show baselines and archive digests for automatic FRV pins
- [#226093](https://github.com/openclaw/openclaw/pull/226093) fix(release): distinguish beta auth deferrals from selected plugin scope
- [#228996](https://github.com/openclaw/openclaw/pull/228996) fix: avoid repeating scheduled writes reported during a Gateway restart
- [#227971](https://github.com/openclaw/openclaw/pull/227971) fix(qa): keep the Slack glyph reaction turn open for its marker
- [#227977](https://github.com/openclaw/openclaw/pull/227977) fix(qa): exercise empty group replies in deterministic smoke CI
- [#227975](https://github.com/openclaw/openclaw/pull/227975) fix(qa): isolate memory fallback from alternate workspace access
- [#227981](https://github.com/openclaw/openclaw/pull/227981) fix(qa): reserve suite capacity for Telegram CLI compaction
- [#228092](https://github.com/openclaw/openclaw/pull/228092) chore(release): update appcast for 2026.12.16
- [#228956](https://github.com/openclaw/openclaw/pull/228956) fix(ui): keep the sidebar responsive when pinning a running chat
- [#228969](https://github.com/openclaw/openclaw/pull/228969) refactor(gateway): share the transcript session check for chat replies
- [#228954](https://github.com/openclaw/openclaw/pull/228954) fix: open Inbox health alerts as editable chat drafts
- [#228990](https://github.com/openclaw/openclaw/pull/228990) perf(ui): open large Session Observer model lists faster
- [#228988](https://github.com/openclaw/openclaw/pull/228988) fix: restore dependency checks for internal exports
- [#225456](https://github.com/openclaw/openclaw/pull/225456) fix(cron): keep failure alerts with reports in last-used chats and re-declarations
- [#228768](https://github.com/openclaw/openclaw/pull/228768) fix(ios): clear SwiftLint failures in local test builds
- [#227550](https://github.com/openclaw/openclaw/pull/227550) fix(ui): keep goal edit originals across a reload
- [#228980](https://github.com/openclaw/openclaw/pull/228980) refactor(doctor): share adaptive session repair fixtures and snapshot checks
- [#228967](https://github.com/openclaw/openclaw/pull/228967) fix(android): show chat names in launcher shortcuts
- [#228975](https://github.com/openclaw/openclaw/pull/228975) fix: restore warm worker admission checks
- [#228970](https://github.com/openclaw/openclaw/pull/228970) fix: keep earlier trajectory events when appending on PostgreSQL
- [#228400](https://github.com/openclaw/openclaw/pull/228400) improve: show Steering… under a correction sent while the agent is working
- [#228818](https://github.com/openclaw/openclaw/pull/228818) perf(sqlite): eliminate actor residency v8.serialize thrash and yield periodic WAL maintenance
- [#228971](https://github.com/openclaw/openclaw/pull/228971) improve(ui): open large model lists faster in Search settings
- [#228908](https://github.com/openclaw/openclaw/pull/228908) docs(agents): lead with zero-breakage upgrades and forward migration continuity
- [#228418](https://github.com/openclaw/openclaw/pull/228418) improve: keep the normal message footer instead of showing “Sending…” in chat
- [#228968](https://github.com/openclaw/openclaw/pull/228968) refactor(gateway): share member addition fixtures across Gateway tests
- [#228963](https://github.com/openclaw/openclaw/pull/228963) fix: show successful update notices only in the Inbox
- [#228964](https://github.com/openclaw/openclaw/pull/228964) perf: retry retryable chat history reads in the broadcast stress poll
- [#228941](https://github.com/openclaw/openclaw/pull/228941) refactor(gateway): share placement checks during worker recovery
- [#216562](https://github.com/openclaw/openclaw/pull/216562) chore: cover direct-message session sharing rules
- [#228948](https://github.com/openclaw/openclaw/pull/228948) fix: let direct chats answer requests sent through a named account
- [#228950](https://github.com/openclaw/openclaw/pull/228950) refactor: simplify delivery recovery scheduling tests
- [#228859](https://github.com/openclaw/openclaw/pull/228859) fix(google): migrate saved adaptive thinking on non-2.5 models to prior levels
- [#228898](https://github.com/openclaw/openclaw/pull/228898) fix: Stop no longer sends an /approve that is waiting on a model change
- [#228945](https://github.com/openclaw/openclaw/pull/228945) fix(ui): release dismissed overlays after pointer up
- [#228935](https://github.com/openclaw/openclaw/pull/228935) fix: keep uploaded WebChat images on NTFS-3g storage
- [#228943](https://github.com/openclaw/openclaw/pull/228943) fix(ui): keep chat browser sign-in renderer private
- [#228942](https://github.com/openclaw/openclaw/pull/228942) fix(agents): keep unchecked-file notice out of chat-session wakes
- [#228931](https://github.com/openclaw/openclaw/pull/228931) fix(update): ignore dotenv comments when resolving launcher trial ownership
- [#228936](https://github.com/openclaw/openclaw/pull/228936) refactor(ui): share reconnect question and deferred commit fixtures
- [#228929](https://github.com/openclaw/openclaw/pull/228929) fix: let sessions retry failed worker setup after switching to Gateway inference
- [#228406](https://github.com/openclaw/openclaw/pull/228406) fix(whatsapp): avoid false retry exhaustion warnings during setup
- [#228922](https://github.com/openclaw/openclaw/pull/228922) chore: wait for the saved sidebar in the Outputs reload check
- [#228932](https://github.com/openclaw/openclaw/pull/228932) chore(i18n): refresh native locales
- [#228656](https://github.com/openclaw/openclaw/pull/228656) improve(ui): load less JavaScript when opening Chat and show saved drafts immediately
- [#228925](https://github.com/openclaw/openclaw/pull/228925) fix(ui): release detached controls after pointer focus
- [#228920](https://github.com/openclaw/openclaw/pull/228920) refactor(agents): check the prepared CLI session once per attempt
- [#228917](https://github.com/openclaw/openclaw/pull/228917) perf(sessions): admit actor appends once before the transaction and once at commit
- [#228918](https://github.com/openclaw/openclaw/pull/228918) refactor(chat): share the watched session in Swift recap tests
- [#228916](https://github.com/openclaw/openclaw/pull/228916) fix: tell users when a saved model login is unavailable
- [#228921](https://github.com/openclaw/openclaw/pull/228921) perf(worktrees): deduplicate reusable hard links without caller hash memo
- [#228350](https://github.com/openclaw/openclaw/pull/228350) feat: let trusted coordinators send worker revisions with your profile
- [#228907](https://github.com/openclaw/openclaw/pull/228907) fix: keep main chat history out of meetings started without a chat
- [#228531](https://github.com/openclaw/openclaw/pull/228531) feat(android): connect to Gateways that require browser sign-in
- [#223979](https://github.com/openclaw/openclaw/pull/223979) fix: show Skill Library commands before the first message
- [#228842](https://github.com/openclaw/openclaw/pull/228842) fix(ci): serialize iOS SwiftFormat checks
- [#228906](https://github.com/openclaw/openclaw/pull/228906) refactor: remove redundant media assertion and unused test default
- [#228914](https://github.com/openclaw/openclaw/pull/228914) refactor: remove dead branches and unused test fixture options
- [#228888](https://github.com/openclaw/openclaw/pull/228888) fix(linux): prevent false dashboard cancellation during startup
- [#228889](https://github.com/openclaw/openclaw/pull/228889) perf(worktrees): parallelize large workspace manifest hashing across workers
- [#228915](https://github.com/openclaw/openclaw/pull/228915) chore(i18n): refresh native locales
- [#228904](https://github.com/openclaw/openclaw/pull/228904) perf(test): release disconnected jsdom observers
- [#228662](https://github.com/openclaw/openclaw/pull/228662) refactor(reply): share session identity checks when batching events
- [#227676](https://github.com/openclaw/openclaw/pull/227676) fix: keep transcription-only keys out of chat discovery and checks
- [#228900](https://github.com/openclaw/openclaw/pull/228900) refactor(chat): share bootstrap waits in Swift view model tests
- [#228631](https://github.com/openclaw/openclaw/pull/228631) fix: keep tool errors visible when you send a follow-up
- [#228538](https://github.com/openclaw/openclaw/pull/228538) fix(android): confirm Voice Wake commands and open the reply chat
- [#228707](https://github.com/openclaw/openclaw/pull/228707) fix(macos): let users remove the Gateway service after uninstalling state
- [#218594](https://github.com/openclaw/openclaw/pull/218594) feat(browser): let the agent ask you to sign in on its current tab
- [#228625](https://github.com/openclaw/openclaw/pull/228625) fix: keep tool handoffs in the queue where the task started
- [#228320](https://github.com/openclaw/openclaw/pull/228320) feat(ui): choose an SSH machine for a request with /devices
- [#228901](https://github.com/openclaw/openclaw/pull/228901) perf(gateway): select active session lists from running keys
- [#228902](https://github.com/openclaw/openclaw/pull/228902) improve: let maintainers update dependency patches without extra approval
- [#228769](https://github.com/openclaw/openclaw/pull/228769) fix: withhold log identities when content capture is off
- [#228573](https://github.com/openclaw/openclaw/pull/228573) fix: report queued broadcasts as pending
- [#225539](https://github.com/openclaw/openclaw/pull/225539) fix: stop resumed workers from replaying replaced instructions
- [#228489](https://github.com/openclaw/openclaw/pull/228489) fix: let verified contributors update pull requests opened through the CLI
- [#228877](https://github.com/openclaw/openclaw/pull/228877) fix(wear): restore sending after a missed cancellation
- [#226071](https://github.com/openclaw/openclaw/pull/226071) fix: recover queued automation follow-ups after restart
- [#228715](https://github.com/openclaw/openclaw/pull/228715) fix: let sandboxed agents read installed docs offline
- [#228800](https://github.com/openclaw/openclaw/pull/228800) fix: skip cron alerts to the Telegram topic that rejected the report
- [#228817](https://github.com/openclaw/openclaw/pull/228817) fix: show the correct runtime for ACP sessions
- [#228162](https://github.com/openclaw/openclaw/pull/228162) fix: hide Claude CLI working notes when commentary is off
- [#228894](https://github.com/openclaw/openclaw/pull/228894) improve(ui): keep unchanged agent menu rows stable across sidebar updates
- [#228890](https://github.com/openclaw/openclaw/pull/228890) refactor: remove unused test branches and defaults
- [#228879](https://github.com/openclaw/openclaw/pull/228879) refactor: remove redundant UI test checks
- [#228887](https://github.com/openclaw/openclaw/pull/228887) fix: avoid repeated compaction when a provider omits cache counts
- [#228884](https://github.com/openclaw/openclaw/pull/228884) fix(ci): explain Talk queue transport isolation
- [#228814](https://github.com/openclaw/openclaw/pull/228814) fix: let transcript redaction cover runtime context
- [#228886](https://github.com/openclaw/openclaw/pull/228886) refactor(test): share CI observation contexts across seven script suites

#### 🐛 New Issues
- [#228500](https://github.com/openclaw/openclaw/issues/228500) [Bug]: Sandboxed agents with read cannot read the installed docs, because sandboxes mount skills read-only but not docs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬9
- [#228546](https://github.com/openclaw/openclaw/issues/228546) [Bug]: deep_research fails on Telegram-initiated turns on single-owner password Gateways — channel-owner admission always maps to the shared gateway-owner profile, which the session-work authority rejects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬6
- [#228542](https://github.com/openclaw/openclaw/issues/228542) [Bug]: PR review can record a pull request's docs as missing and still mark it ready, so the AGENTS.md rule to update user docs is not enforced `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬6
- [#229102](https://github.com/openclaw/openclaw/issues/229102) [Bug]: clean Gateway startup emits four MaxListenersExceededWarning messages when cold archive preparation pipes child stderr `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#229100](https://github.com/openclaw/openclaw/issues/229100) [Bug]: agents.create can time out after saving the agent while startup plugin maintenance holds the lifecycle lease `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#228587](https://github.com/openclaw/openclaw/issues/228587) [Bug]: [Windows] managed Job launcher blocks the Gateway main thread ~1.4 s per child `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬4
- [#228552](https://github.com/openclaw/openclaw/issues/228552) [Bug]: Issue priority is set from each issue alone, so a root cause behind 104 docs bugs is rated P3 although ClawSweeper already records the cluster `P2` `impact:other` 💬4
- [#228909](https://github.com/openclaw/openclaw/issues/228909) [Feature]: Community maintenance rotation — a weekly shared triage & fix cycle `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬3
- [#228875](https://github.com/openclaw/openclaw/issues/228875) Knowledge Scribes: let Learn from Memory run on a chosen model, independent of the agent's primary `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#228699](https://github.com/openclaw/openclaw/issues/228699) iOS: Unpin does nothing and shows no error; Web UI works `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬3
- [#228543](https://github.com/openclaw/openclaw/issues/228543) [Bug]: The release handoff checks every shipped surface except the bundled docs/ folder, so 2026.12.14 shipped docs that contradict its own code `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#229151](https://github.com/openclaw/openclaw/issues/229151) Antigravity startup errors give Telegram users instructions they cannot use `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#228949](https://github.com/openclaw/openclaw/issues/228949) [Bug]: Android chat shows "OpenClaw is working" while a run is waiting on an exec approval `bug` `bug:behavior` `P2` `clawsweeper:source-repro` 💬2
- [#229061](https://github.com/openclaw/openclaw/issues/229061) Gateway Smoke can fail on a healthy cold Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#229129](https://github.com/openclaw/openclaw/issues/229129) Skill Workshop: add a public draft-intake API for plugins `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#228844](https://github.com/openclaw/openclaw/issues/228844) [Bug]: redactSystemAgentConfig / buildConfigSchemaCore stalls Gateway main thread 293-732 ms on openclaw.chat RPCs `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#228748](https://github.com/openclaw/openclaw/issues/228748) [Bug]: memory-lancedb auto-capture ignores the turn's tool policy: a turn that may not use memory_store is still stored `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#228791](https://github.com/openclaw/openclaw/issues/228791) NVIDIA provider: HTTP 400 "DEGRADED function cannot be invoked" classified as format error, so model fallback never triggers `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#229090](https://github.com/openclaw/openclaw/issues/229090) [Bug]: MCP tool discovery during shared OAuth sign-in clears discoveryState and breaks the callback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#229079](https://github.com/openclaw/openclaw/issues/229079) [Feature]: Support delegated tool grants for remote device workers (delegateToolsTo) `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬2
- [#228855](https://github.com/openclaw/openclaw/issues/228855) Proposal: hook conformance harness for before_message_write / memory policy (prototype) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#228574](https://github.com/openclaw/openclaw/issues/228574) [Bug]:Code-mode exec results are classified as "unresolved recall", cascading into untrusted memory-artifact provenance `bug` `bug:behavior` `P1` `clawsweeper:source-repro` 💬2
- [#228782](https://github.com/openclaw/openclaw/issues/228782) [Bug]: Discord sendMessage rejects embeds alongside Components v2 instead of ignoring them `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#228645](https://github.com/openclaw/openclaw/issues/228645) [Bug]: Gateway startup repeatedly emits four Socket MaxListenersExceededWarnings with many workers (unpipe/error/close/finish) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#228726](https://github.com/openclaw/openclaw/issues/228726) [Bug]: Mistral Chat Completions can count more cached tokens than the whole prompt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#228628](https://github.com/openclaw/openclaw/issues/228628) [Feature]: Authorize recipients for plugin notification transports `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#229158](https://github.com/openclaw/openclaw/issues/229158) [Feature]: Keep a pinned main-session pane at its split width when opening other sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229150](https://github.com/openclaw/openclaw/issues/229150) Antigravity can stop a turn without checking configured backups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` 💬1
- [#229141](https://github.com/openclaw/openclaw/issues/229141) [Bug]: 2026.10.10 → 2026.12.16 update still rolls back with "Plugin amazon-bedrock Doctor source must be prepared before loading" (fix #227237 already included) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#228927](https://github.com/openclaw/openclaw/issues/228927) [Bug]: memory_get fails on remote node workspaces because readForRecall is missing from request validator `bug` `bug:behavior` `P2` `impact:session-state` 💬1
- [#229135](https://github.com/openclaw/openclaw/issues/229135) [Bug]: Gateway install inside a distrobox without init fails with a system-ownership error instead of naming the container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#229119](https://github.com/openclaw/openclaw/issues/229119) Update failure: global-install-foreign-destination (2026.11.4) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` 💬1
- [#229112](https://github.com/openclaw/openclaw/issues/229112) Skill Workshop: expose incomplete skill-read tracking and support cleanup review for Codex agents `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228849](https://github.com/openclaw/openclaw/issues/228849) [Bug]: browser downloads that start after a click returns are saved but never reported, and waitfordownload then times out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#229076](https://github.com/openclaw/openclaw/issues/229076) [Bug]: doctor --fix still removes acp-antigravity model refs that are not pinned with agentRuntime (follow-up to #217257) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229082](https://github.com/openclaw/openclaw/issues/229082) Background exec completions from ACP/native harness MCP loopback land in parent channel instead of Discord auto-thread `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#229072](https://github.com/openclaw/openclaw/issues/229072) [Bug]: Signal quoted replies lose their reply target when steered into a running Claude Code CLI turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#228871](https://github.com/openclaw/openclaw/issues/228871) [Bug]: iOS chat shows submitted answers below newer assistant messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#229070](https://github.com/openclaw/openclaw/issues/229070) [Bug]: Tool preview omits enabled plugin tools for agents in a separate workspace with a dynamically resolved model `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#228995](https://github.com/openclaw/openclaw/issues/228995) [Bug]: iOS chat intermittently stops responding to taps and swipes across the entire screen `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` 💬1
- [#229047](https://github.com/openclaw/openclaw/issues/229047) [Bug]: Opening a running Claude CLI chat repeats progress notes across history pages `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#229032](https://github.com/openclaw/openclaw/issues/229032) [Bug]: Control UI repeats Claude CLI progress notes after reconnecting during a tool run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#229026](https://github.com/openclaw/openclaw/issues/229026) [Bug]: Chat asks for another restart after the Gateway has applied a configuration change `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#228981](https://github.com/openclaw/openclaw/issues/228981) elease-selection-mismatch persists after successful update repair `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#229029](https://github.com/openclaw/openclaw/issues/229029) [Bug]: Changing Composer predictions in Labs restarts the Gateway `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#229009](https://github.com/openclaw/openclaw/issues/229009) Control UI keeps the interrupted reply when a replacement run has no stream snapshot yet `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#229023](https://github.com/openclaw/openclaw/issues/229023) [Bug]: QuickTime videos lose their preview and identifying filename in saved chat galleries `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#228983](https://github.com/openclaw/openclaw/issues/228983) [Bug]: Mistral 5 and hosted GLM requests silently cut a 65,536-token output budget to 16,384 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228974](https://github.com/openclaw/openclaw/issues/228974) Control UI: distinguish pending sends and corrections without moving the message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228796](https://github.com/openclaw/openclaw/issues/228796) [Bug]: Android launcher shortcuts for chats are all labelled "OpenClaw" instead of the chat name `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228958](https://github.com/openclaw/openclaw/issues/228958) Lean Gateway: the plugin native-resource broker never retires after idle once a non-bundled plugin is loaded `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228897](https://github.com/openclaw/openclaw/issues/228897) [Bug]: Web Chat sends a held /approve after Stop when a model change is still saving `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228944](https://github.com/openclaw/openclaw/issues/228944) `[Feature]: Model registration should carry the source repo ID and auto-resolve context window, not require hand-entered metadata` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228810](https://github.com/openclaw/openclaw/issues/228810) Webchat inbound images fail to persist on NTFS (fuseblk) media dir: no-replace move fallback link-count verification fails, attachments marked omitted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228940](https://github.com/openclaw/openclaw/issues/228940) [Feature]: Allow configuring incognito chats by default per agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228937](https://github.com/openclaw/openclaw/issues/228937) [Feature]: Recall earlier project decisions alongside Memory Core with Claude-Mem Lite `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228934](https://github.com/openclaw/openclaw/issues/228934) Control UI "New child session" loses the parent session's project/workspace binding `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228924](https://github.com/openclaw/openclaw/issues/228924) [Bug]: Memory Wiki adds backlinks to the wrong page when paths differ by case `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228923](https://github.com/openclaw/openclaw/issues/228923) [Bug]: macOS startup blocks on canonical legacy identity receipt after volume device number changes; targeted Doctor repairs it `clawsweeper:source-repro` `impact:auth-provider` `P0` `issue-rating: 🦞 diamond lobster` 💬1
- [#228706](https://github.com/openclaw/openclaw/issues/228706) Meeting join with no requesting chat (CLI or Gateway method) forks the owner main session transcript into the session that answers participants `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228912](https://github.com/openclaw/openclaw/issues/228912) [Bug]: iOS shows an internal Active Memory prompt as a message from the user `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#228893](https://github.com/openclaw/openclaw/issues/228893) Mac app: stale gatewayNodeResumeCommand pin to deleted release/node paths survives updates and cleanup `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#228701](https://github.com/openclaw/openclaw/issues/228701) diagnostics.otel.logs exports senderId and raw session keys as log attributes when content capture is off `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#228896](https://github.com/openclaw/openclaw/issues/228896) paused reminder dropped after timezone change `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#228867](https://github.com/openclaw/openclaw/issues/228867) [Bug]: Missing cache telemetry causes repeated context compaction despite valid prompt token counts `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228710](https://github.com/openclaw/openclaw/issues/228710) before_message_write does not run for prompt-context custom messages (openclaw.runtime-context), so plugins cannot redact what is persisted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#228885](https://github.com/openclaw/openclaw/issues/228885) [Bug]: memory-core spins on GET /api/tags after remote Ollama recovers, piling up TIME_WAIT sockets until reload `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#228881](https://github.com/openclaw/openclaw/issues/228881) Mixed plugin and channel hot reloads deadlock the Gateway for 5 minutes when a reply is in flight `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228873](https://github.com/openclaw/openclaw/issues/228873) Knowledge "Learn from Memory" Scribe cannot complete on the Codex runtime (OpenAI/ChatGPT subscription): the OpenClaw `read` tool is never exposed, so no `readReceipt` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:not-repro-on-main` 💬1
- [#228862](https://github.com/openclaw/openclaw/issues/228862) Worker disk-space monitor spams probe failure warnings every minute without backoff `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228850](https://github.com/openclaw/openclaw/issues/228850) Update failure: outcome (2026.12.13) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#228852](https://github.com/openclaw/openclaw/issues/228852) [Bug]: Feishu channels remove --delete deletes all other Feishu accounts, credentials and shared policies from openclaw.json `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228854](https://github.com/openclaw/openclaw/issues/228854) [Feature]: Add live zero-auth Remote MCP example to docs/tools/mcp.md `P3` `impact:ux-friction` 💬1
- [#228847](https://github.com/openclaw/openclaw/issues/228847) Shared group failure notices tell non-owner members to run openclaw logs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228851](https://github.com/openclaw/openclaw/issues/228851) [Bug] 2026.12.12 upgrade: user_profile_identities missing verified_email_json column → "agent participant persistence failed" on every turn `bug` `bug:behavior` `P2` `impact:session-state` 💬1
- [#228838](https://github.com/openclaw/openclaw/issues/228838) [Bug]: External ACP harnesses lose cross-provider OAuth tool profiles over host loopback MCP `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228830](https://github.com/openclaw/openclaw/issues/228830) [Bug]: computer list_windows or get_cursor_position makes the next click fail with "no screenshot of this computer has been taken yet" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228812](https://github.com/openclaw/openclaw/issues/228812) [Feature]: Expose host-resolved write and edit target paths to before_tool_call hooks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228802](https://github.com/openclaw/openclaw/issues/228802) [Bug]: Telegram plugin approval is delivered twice when the turn did not start in Telegram and a forwarding target is set `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228795](https://github.com/openclaw/openclaw/issues/228795) [Feature]: Run verified Throng coding sessions through the ACP runtime `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#228752](https://github.com/openclaw/openclaw/issues/228752) Use the existing Talk camera with Gemini Live Duplex 1 over WebRTC `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#228786](https://github.com/openclaw/openclaw/issues/228786) [Bug]: Successful plugin hot replacement (feishu/deepseek) leaves unreplaced qqbot channel with stale runtime — inbound fails with PluginInstanceUnavailableError until gateway restart (2026.12.16) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#228783](https://github.com/openclaw/openclaw/issues/228783) [Bug]: Telegram progress mode shows no status draft when answer activity precedes tool progress `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#228784](https://github.com/openclaw/openclaw/issues/228784) Signal: `/stop` can block the conversation for five minutes and replay the message it cancelled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228781](https://github.com/openclaw/openclaw/issues/228781) [Bug]: Telegram partial mode leaves a short first preview unsent after 30 seconds of virtual time `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#228764](https://github.com/openclaw/openclaw/issues/228764) [Bug]: Mistral GLM 5.3 aliases record zero estimated cost `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228772](https://github.com/openclaw/openclaw/issues/228772) [Bug]: Long turns on paired-node folder sessions hit context_length_exceeded with no compaction or recovery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228771](https://github.com/openclaw/openclaw/issues/228771) [Bug]: openai-completions fails the turn when a tool call opens with "arguments": null `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228773](https://github.com/openclaw/openclaw/issues/228773) [Feature]: IMAP — opt-in per-account raw message limit with bounded single-message fetching `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228716](https://github.com/openclaw/openclaw/issues/228716) [Bug]: Cron trigger save check allows core tool calls (exec, web_fetch) that toolsAllow [] makes unreachable `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228711](https://github.com/openclaw/openclaw/issues/228711) Session cold storage fails under OPENCLAW_SUPERVISOR_MODE=external: the worker's env drops the supervisor mode `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228757](https://github.com/openclaw/openclaw/issues/228757) [Bug]: Mistral GLM 5.4 cached input is underestimated by 22% `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228761](https://github.com/openclaw/openclaw/issues/228761) Use the live cancellation event when a Gemini Duplex relay exits early `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#228750](https://github.com/openclaw/openclaw/issues/228750) [Bug]: Sidebar shows "1 >" on a parent whose only child is in another custom group; expanding shows nothing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#228747](https://github.com/openclaw/openclaw/issues/228747) macOS: option to turn off the push-to-talk / wake-word prefix line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228739](https://github.com/openclaw/openclaw/issues/228739) [Bug]: Adding new entries in Advanced Config forms causes them to disappear immediately `bug` `bug:behavior` `P2` `impact:ux-friction` 💬1
- [#228676](https://github.com/openclaw/openclaw/issues/228676) Support Gemini Live Duplex 1 through Google's Live Interactions transport `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228730](https://github.com/openclaw/openclaw/issues/228730) Skill Workshop: show remaining draft capacity and notify reviewers when a full queue blocks a save `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228725](https://github.com/openclaw/openclaw/issues/228725) [Bug]: Mistral 5 Flash and Nano resolve to zero rates in the bundled catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228724](https://github.com/openclaw/openclaw/issues/228724) [Feature]: Opt-in request header saying what started a run (cron / user / event), for metering behind a proxy `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228727](https://github.com/openclaw/openclaw/issues/228727) [Feature]: comfy provider — map size/aspectRatio to workflow width/height nodes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228579](https://github.com/openclaw/openclaw/issues/228579) [Bug]: After the first update on a pnpm global install, `update status` shows `Install: unknown` and every `openclaw update --dry-run` refuses with "Installation ownership could not be determined" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228675](https://github.com/openclaw/openclaw/issues/228675) Accept audio, video, and PDFs for Gemini Decision 2 evaluations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228708](https://github.com/openclaw/openclaw/issues/228708) [Bug]: Cron run is stopped with semantic_stall about 1 s after an overflow-recovery compaction longer than 6 minutes completes `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228696](https://github.com/openclaw/openclaw/issues/228696) Persistent-session cron jobs send raw error messages to chat on every failure and retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228674](https://github.com/openclaw/openclaw/issues/228674) Use Gemini Helium for new Google AI Ultra plan sign-ins `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#228683](https://github.com/openclaw/openclaw/issues/228683) Track Gemini 4 cache-write accounting for January 12, 2027 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#228673](https://github.com/openclaw/openclaw/issues/228673) [Feature]: Forward ElevenLabs batch STT keyterms (Scribe v3) in the bundled media provider `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#228498](https://github.com/openclaw/openclaw/issues/228498) [Bug]: Incognito chats can't load earlier messages after a reload `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228594](https://github.com/openclaw/openclaw/issues/228594) [Bug]: Updating a text-only chat scans images in other cached chats `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#228624](https://github.com/openclaw/openclaw/issues/228624) [Bug]: Opening Details moves session notices over the conversation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228612](https://github.com/openclaw/openclaw/issues/228612) [Bug]: Baseline checks fail on main for updater size and session identity `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#228578](https://github.com/openclaw/openclaw/issues/228578) Knowledge scribe details wait for unrelated plugins `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228621](https://github.com/openclaw/openclaw/issues/228621) 1Password tool and SecretRef paths disagree on which `op` and token file are safe, so the status commands contradict each other `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228605](https://github.com/openclaw/openclaw/issues/228605) Messages show through too strongly behind the Home sidebar header `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228608](https://github.com/openclaw/openclaw/issues/228608) [Bug]: claude-cli runtime never activates the workspace project key, so project-tagged MEMORY.md/USER.md entries are silently dropped from bootstrap `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228609](https://github.com/openclaw/openclaw/issues/228609) Reef autonomy reply caps count per thread, so a friend who omits or changes `thread` is never capped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#228593](https://github.com/openclaw/openclaw/issues/228593) Gateway repeats work when viewers miss different session updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228598](https://github.com/openclaw/openclaw/issues/228598) [Feature]: Telegram buttons inside rich messages, single-use agent buttons, and ephemeral sends `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228602](https://github.com/openclaw/openclaw/issues/228602) Claude migration imports project `.mcp.json` servers that Claude Code settings disabled, and the plan hides their commands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228580](https://github.com/openclaw/openclaw/issues/228580) Chat Context rechecks earlier tool steps and reuses rows for different calls `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#228585](https://github.com/openclaw/openclaw/issues/228585) memory-wiki `wiki.search`/`wiki.get` read any agent's private memory past the role and shared-Gateway checks `memory.*` enforces `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#228591](https://github.com/openclaw/openclaw/issues/228591) [Bug]: Backup restoration fails on fresh machine with client credential mismatch `bug` `bug:behavior` `P2` `clawsweeper:source-repro` 💬1
- [#228525](https://github.com/openclaw/openclaw/issues/228525) [Bug]: skills install --force git:<local-repo> and archive installs permanently delete input git repos, .git history, uncommitted files, or input archives `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬1
- [#228548](https://github.com/openclaw/openclaw/issues/228548) Control UI: Chat startup has almost no JavaScript budget left for fixes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#228524](https://github.com/openclaw/openclaw/issues/228524) Gateway restart loses a collector child’s saved answer in agents_wait `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228544](https://github.com/openclaw/openclaw/issues/228544) [Docs Bug]: Control UI 2026.9.8 guide says the suggested task card disappears after launch `bug` `docs` `P3` 💬1
- [#228508](https://github.com/openclaw/openclaw/issues/228508) view_image applies the global MiniMax timeout to MiniMax China `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#228816](https://github.com/openclaw/openclaw/issues/228816) Withdrawn `clawsweeper:intake:feature`

#### 🔒 Closed Issues
- [#169844](https://github.com/openclaw/openclaw/issues/169844) [Bug]: Control UI Gateway update on Windows hangs at "Activating", leaves Scheduled Task disabled and gateway stopped (package not updated)
- [#199617](https://github.com/openclaw/openclaw/issues/199617) [Bug]: Windows update to 2026.11.5-beta.3 twice fails to verify Scheduled Task during validation
- [#138409](https://github.com/openclaw/openclaw/issues/138409) gateway-active-work drain telt controller-sessie als blocker - deadlock bij plugin-updates
- [#199621](https://github.com/openclaw/openclaw/issues/199621) [Bug]: Switching to All owners silently restores the sidebar agent filter
- [#228500](https://github.com/openclaw/openclaw/issues/228500) [Bug]: Sandboxed agents with read cannot read the installed docs, because sandboxes mount skills read-only but not docs
- [#198334](https://github.com/openclaw/openclaw/issues/198334) [Bug]: Update repair fails during Doctor finalization on 2026.11.1
- [#140085](https://github.com/openclaw/openclaw/issues/140085) ask_user tool never delivers to Telegram and session hangs indefinitely instead of self-recovering
- [#199697](https://github.com/openclaw/openclaw/issues/199697) [Bug]: macOS uninstall cleanup stalls; 8.29M+ Finder items deleted (final user report)
- [#144739](https://github.com/openclaw/openclaw/issues/144739) [Bug]: 2026.9.3 → 2026.9.4 npm update runs 2026.9.3 against schema-17 candidate state
- [#225101](https://github.com/openclaw/openclaw/issues/225101) [Bug]: Claude CLI saves pre-tool notes as answers, so Keep commentary can't hide them
- [#197517](https://github.com/openclaw/openclaw/issues/197517) Expose compaction reserve/trigger threshold as agents.defaults.compaction configuration
- [#199607](https://github.com/openclaw/openclaw/issues/199607) [Bug]: Codex warning-only native assignment migration remains pending
- [#199582](https://github.com/openclaw/openclaw/issues/199582) Update failure: post-update-verification (2026.11.3)
- [#198985](https://github.com/openclaw/openclaw/issues/198985) [Bug]: My sessions sidebar narrows to one agent when opening a cross-agent conversation
- [#198467](https://github.com/openclaw/openclaw/issues/198467) Docker/image upgrades: bundled channel plugins stay on the old version; plugins update refuses online and plugins install --force exits rc 1 although it saves
- [#198394](https://github.com/openclaw/openclaw/issues/198394) [Bug]: doctor --fix hangs indefinitely on a state directory held by another gateway - no lock-busy diagnostic, no timeout
- [#198158](https://github.com/openclaw/openclaw/issues/198158) TUI /models shows full provider catalog instead of filtering to available models
- [#196941](https://github.com/openclaw/openclaw/issues/196941) [Feature]: Telegram Bot API 10.4 widgets (sendWidget, editMessageWidgetData, widget_query)
- [#199722](https://github.com/openclaw/openclaw/issues/199722) llm-task Codex completion fails with native ESM workspace-owner error on OpenClaw 2026.11.3
- [#199328](https://github.com/openclaw/openclaw/issues/199328) sessions_send to a session with a running turn: input rejected with ActiveTurnClaimError, stored as interrupted, never delivered
- [#199326](https://github.com/openclaw/openclaw/issues/199326) cache_entries cost-usage cache: add configurable TTL + periodic expired-row reclamation
- [#199131](https://github.com/openclaw/openclaw/issues/199131) [Bug]: memory_search loses prior private-session windows after session rollover (retained SQLite windows never enter the Memory Core corpus)
- [#226685](https://github.com/openclaw/openclaw/issues/226685) [Bug]: Control UI Chrome renderer hangs in a Solid sorting loop from sidebar live activity
- [#198824](https://github.com/openclaw/openclaw/issues/198824) Empty-response recovery gives up after one repair attempt, with no configuration surface to raise it
- [#198817](https://github.com/openclaw/openclaw/issues/198817) [Feature]: Let Logbook Ask retrieve relevant details from older observations
- [#198758](https://github.com/openclaw/openclaw/issues/198758) [Bug]: On `main`, the Templates catalog lists 150 official Templates that cannot be opened or added (retired `packages` key)
- [#198636](https://github.com/openclaw/openclaw/issues/198636) Identical inbound messages are admitted separately: six copies, no dedupe observed on the intake path
- [#198549](https://github.com/openclaw/openclaw/issues/198549) [Feature]: Make Usage JSON exports self-describing with report context
- [#198395](https://github.com/openclaw/openclaw/issues/198395) [Bug]: Crabbox setupSecrets requires a coordinator login for direct-provider profiles
- [#198136](https://github.com/openclaw/openclaw/issues/198136) Update failure: candidate-doctor (2026.11.3)
- [#218190](https://github.com/openclaw/openclaw/issues/218190) [Bug]: /think adaptive on Gemini 3/4 Interactions sends thinking_level high instead of letting Google choose
- [#216072](https://github.com/openclaw/openclaw/issues/216072) [Bug]: Mistral never sends reasoning_effort for catalog models outside the bundled manifest, even when config sets a thinkingLevelMap
- [#197989](https://github.com/openclaw/openclaw/issues/197989) [Bug]: `openclaw message send` waits ~10 s in CLI cleanup after the message is delivered (2026.10.9)
- [#197878](https://github.com/openclaw/openclaw/issues/197878) [Feature]: Guarded previous/next session shortcuts in Control UI
- [#197847](https://github.com/openclaw/openclaw/issues/197847) [Feature]: ask_user — open-ended questions (no options), per-question required, batch context block, and user supplement note
- [#197390](https://github.com/openclaw/openclaw/issues/197390) Update failure: package-update (2026.11.1)
- [#197231](https://github.com/openclaw/openclaw/issues/197231) [Bug]: Trajectory context.compiled loses the tool list: the diagnostic sanitizer's 64-object budget turns tools into "[Truncated]"
- [#197228](https://github.com/openclaw/openclaw/issues/197228) Windows login item: gateway stop is undone by the task supervisor within seconds
- [#228218](https://github.com/openclaw/openclaw/issues/228218) [Bug]: Update restart exhausts 325s shutdown deadline waiting on prepared-models
- [#228552](https://github.com/openclaw/openclaw/issues/228552) [Bug]: Issue priority is set from each issue alone, so a root cause behind 104 docs bugs is rated P3 although ClawSweeper already records the cluster
- [#197092](https://github.com/openclaw/openclaw/issues/197092) Telegram drops recent bot notifications from unquoted follow-up context
- [#197023](https://github.com/openclaw/openclaw/issues/197023) [Bug]: Model calls made inside the `openclaw` tool's helper never reach the calling session's transcript
- [#196897](https://github.com/openclaw/openclaw/issues/196897) [Bug]: Stable 2026.11.3 still lacks the Darwin argv fallback (#185342); every update on macOS 27.2 retains an updater runtime
- [#201369](https://github.com/openclaw/openclaw/issues/201369) [Bug]: update status repeats filename/header ID mismatch warnings after verified SQLite import
- [#199848](https://github.com/openclaw/openclaw/issues/199848) [Bug]: Codex 0.169 model-catalog refresh is sent to the inference relay and 502s five times per turn (relay only allows POST /responses)
- [#199765](https://github.com/openclaw/openclaw/issues/199765) [Bug]: MCP App view reports "Session … was not found" while a session metadata publication is pending
- [#199756](https://github.com/openclaw/openclaw/issues/199756) Native approval routing: request announced without an owner decision surface
- [#199737](https://github.com/openclaw/openclaw/issues/199737) [Bug]: Android reads full chat.history twice in parallel after every turn (no cursor, server-default 512 KiB)
- [#199735](https://github.com/openclaw/openclaw/issues/199735) [Feature]: Localize model-failure notices in English and German, including WhatsApp
- [#199725](https://github.com/openclaw/openclaw/issues/199725) [Bug]: Dreaming rank/apply eligibility mismatch persists in 2026.11.3 after administrative closure of #121232
- [#199708](https://github.com/openclaw/openclaw/issues/199708) [Feature]: Version management for the shared skills directory (workshop has versions, the shared directory has none)
- [#199702](https://github.com/openclaw/openclaw/issues/199702) [Feature]: Matrix — optionally treat replies to the bot as mentions
- [#199690](https://github.com/openclaw/openclaw/issues/199690) TUI: scroll position jumps to top when a reply finishes (content redraw clears scrollback) — working patch for pi-tui 1.0.3
- [#199671](https://github.com/openclaw/openclaw/issues/199671) [Feature]: Host-owned source evidence for scheduled script runs
- [#199649](https://github.com/openclaw/openclaw/issues/199649) [Bug]: Notifications fire for every agent message instead of once when work completes
- [#199630](https://github.com/openclaw/openclaw/issues/199630) Update failure: package-update (2026.11.2)
- [#199606](https://github.com/openclaw/openclaw/issues/199606) Update failure: package-update (2026.11.1)
- [#199576](https://github.com/openclaw/openclaw/issues/199576) [Bug]: Active Memory CJK trigger fix (#193156) shipped in no published release — 2026.11.3 and 2026.11.5-beta.3 still miss unspaced Chinese/Japanese triggers
- [#199548](https://github.com/openclaw/openclaw/issues/199548) [Bug]: plugins enable sets plugins.slots.contextEngine to a context-engine plugin without being asked (2026.11.3)
- [#199518](https://github.com/openclaw/openclaw/issues/199518) status --deep (text mode) fails with `Gateway check budget exhausted before health check.` while --json succeeds
- [#199392](https://github.com/openclaw/openclaw/issues/199392) memory status --json returns an empty array when memory search is disabled, hiding disabled agents
- [#199391](https://github.com/openclaw/openclaw/issues/199391) Numeric HTML references in the 0x80–0x9F range decode to raw C1 controls instead of windows-1252 characters
- [#199389](https://github.com/openclaw/openclaw/issues/199389) [Feature]: Control UI realtime Talk: one chat bubble per utterance instead of one merged bubble per consult round
- [#199350](https://github.com/openclaw/openclaw/issues/199350) Update failure: package-doctor (2026.11.5-beta.3)
- [#199336](https://github.com/openclaw/openclaw/issues/199336) [Feature]: Stable incremental usage record export (Gateway method) so dashboards stop reading internal SQLite
- [#199335](https://github.com/openclaw/openclaw/issues/199335) [Feature]: Stable incremental usage record export (Gateway method) so dashboards stop reading internal SQLite
- [#199291](https://github.com/openclaw/openclaw/issues/199291) [Bug]: Control UI hides an assistant reply that completed before a steered follow-up in the same run
- [#199151](https://github.com/openclaw/openclaw/issues/199151) [Docs Bug]: MCP OAuth docs say an agent can run `openclaw mcp login`, but it refuses while the Gateway runs
- [#199147](https://github.com/openclaw/openclaw/issues/199147) Answer single-choice questions with one tap instead of select-then-Submit
- [#199095](https://github.com/openclaw/openclaw/issues/199095) [Bug]: Android SMS and call-log commands turn JSON null into literal text
- [#199084](https://github.com/openclaw/openclaw/issues/199084) [Bug]: Android system.notify replaces distinct notifications posted in the same millisecond
- [#199073](https://github.com/openclaw/openclaw/issues/199073) [Bug]: Kind helper overrides the explicitly selected container provider
- [#199055](https://github.com/openclaw/openclaw/issues/199055) [Bug]: Wide-area discovery accepts domains that make the generated service name too long
- [#198901](https://github.com/openclaw/openclaw/issues/198901) [Bug]: Updated plugin SecretInput contracts stay stale across reload until a full gateway restart
- [#198852](https://github.com/openclaw/openclaw/issues/198852) [Bug]: templates --json output uses a different success field and error shape in each subcommand
- [#228267](https://github.com/openclaw/openclaw/issues/228267) [Bug]: exec completion replies are dropped (chatId=unknown) under per-account-channel-peer Telegram DMs
- [#218148](https://github.com/openclaw/openclaw/issues/218148) [Bug]: Gemini 4 Neon and Hydrogen default to medium thinking instead of Google's documented high
- [#198811](https://github.com/openclaw/openclaw/issues/198811) [Feature]: Add an explicit way to remove a stored channel credential
- [#198801](https://github.com/openclaw/openclaw/issues/198801) [Feature]: canvas-implied show_widget warns as unavailable allowlist entry on surfaces without inline-widgets (re-report of #158832)
- [#198787](https://github.com/openclaw/openclaw/issues/198787) Update failure: candidate-doctor (2026.9.7)
- [#198764](https://github.com/openclaw/openclaw/issues/198764) [Bug]: A Template or version that does not exist reports "ClawHub catalog is unavailable."
- [#198744](https://github.com/openclaw/openclaw/issues/198744) [Bug]: Template agent kept after a failed Add never receives `BOOTSTRAP.md` or the default workspace files
- [#198693](https://github.com/openclaw/openclaw/issues/198693) Update failure: global-install-failed (2026.9.4)
- [#198687](https://github.com/openclaw/openclaw/issues/198687) [Bug]: cron add silently ignores script limits on other payloads
- [#198682](https://github.com/openclaw/openclaw/issues/198682) [Bug]: cron run silently ignores wait options when --wait is missing
- [#198680](https://github.com/openclaw/openclaw/issues/198680) [Bug]: WebChat assistant video is intermittently missing — silent session-writer drops, 5 MiB staging cap, and 16 MiB video hard cap without resize
- [#198676](https://github.com/openclaw/openclaw/issues/198676) [Bug]: WebChat assistant video is intermittently missing — silent session-writer drops, 5 MiB staging cap, and 16 MiB video hard cap without resize
- [#198670](https://github.com/openclaw/openclaw/issues/198670) [Feature]: Capture downloads from Chrome DevTools MCP existing sessions
- [#198649](https://github.com/openclaw/openclaw/issues/198649) [Feature]: Support batch actions on existing-session browser profiles
- [#198616](https://github.com/openclaw/openclaw/issues/198616) Update failure: package-doctor (2026.11.5-beta.2)
- [#198443](https://github.com/openclaw/openclaw/issues/198443) [Feature]: Offer LiteLLM-served Decision models in the Decision model picker
- [#198440](https://github.com/openclaw/openclaw/issues/198440) Update failure: package-update (2026.11.1)
- [#198433](https://github.com/openclaw/openclaw/issues/198433) Restricted agent-exec OAuth refresh hits live Gateway ownership; same-account relogin has ambiguous profile reuse
- [#198400](https://github.com/openclaw/openclaw/issues/198400) Update failure: package-update (2026.10.10)
- [#198361](https://github.com/openclaw/openclaw/issues/198361) Bug: native portals break Vue/Vite previews by rewriting module query strings
- [#198343](https://github.com/openclaw/openclaw/issues/198343) Update failure: package-update (2026.10.10)
- [#198340](https://github.com/openclaw/openclaw/issues/198340) [Bug]: Fallback attempts a model inside an active rate-limit cooldown, with no decision, when the run's auth store still has the older model-scoped row
- [#198301](https://github.com/openclaw/openclaw/issues/198301) [Feature]: Make the hard-coded 30-minute subagent-result turn cutoff and ~70-minute plugin delivery TTL configurable
- [#198297](https://github.com/openclaw/openclaw/issues/198297) [Feature]: Control UI: stop voice input without cancelling accepted agent work
- [#198275](https://github.com/openclaw/openclaw/issues/198275) Update failure: reconcile:abandoned (2026.11.3)
- [#198266](https://github.com/openclaw/openclaw/issues/198266) [Feature]: Edit code blocks and drafted messages inline in Control UI webchat (like ChatGPT canvas)
- [#198231](https://github.com/openclaw/openclaw/issues/198231) Update failure: package-update (2026.10.10)
- [#198172](https://github.com/openclaw/openclaw/issues/198172) openclaw nodes commands print literal \n in multi-line failures
- [#198086](https://github.com/openclaw/openclaw/issues/198086) Ctrl+C during the Doctor Gateway health check hangs, then reports "Gateway health check failed"
- [#198068](https://github.com/openclaw/openclaw/issues/198068) [Feature]: browse an agent workspace from the CLI (read-only)
- [#198042](https://github.com/openclaw/openclaw/issues/198042) Baseten Chat Completions: retained session emits orphan DSML; request a supported run-scoped capture path
- [#198036](https://github.com/openclaw/openclaw/issues/198036) [Feature]: iOS Share Extension can't send to Cloudflare Access–protected Gateways (use the app's Access session or hand off to the app)
- [#198032](https://github.com/openclaw/openclaw/issues/198032) [Docs Bug]: Codex troubleshooting reads the retired host-wide log path
- [#228699](https://github.com/openclaw/openclaw/issues/228699) iOS: Unpin does nothing and shows no error; Web UI works
- [#197892](https://github.com/openclaw/openclaw/issues/197892) [Bug]: read cannot open media://inbound refs under tools.fs.workspaceOnly (host, no sandbox) — misleading ENOENT
- [#197871](https://github.com/openclaw/openclaw/issues/197871) [Bug]: Nostr profile save rejects blank optional fields
- [#197813](https://github.com/openclaw/openclaw/issues/197813) [Feature]: Control UI: semantic (hybrid) search over session transcripts
- [#197794](https://github.com/openclaw/openclaw/issues/197794) Docker: keep bundled Chromium visible when /home/node is a volume (install to /opt, symlink the existing cache path)
- [#197741](https://github.com/openclaw/openclaw/issues/197741) [Bug]: macOS orphaned SSH git-upload-pack processes consume GBs of bandwidth; originating caller unknown
- [#197715](https://github.com/openclaw/openclaw/issues/197715) [Feature]: add CLI read surface for agent workspace documents
- [#197700](https://github.com/openclaw/openclaw/issues/197700) [Feature]: Adjustable chat line spacing in Appearance
- [#197660](https://github.com/openclaw/openclaw/issues/197660) Update failure: package-update (2026.10.10)
- [#197651](https://github.com/openclaw/openclaw/issues/197651) [Bug]: GPT-5.6 catalog normalization replaces an advertised 872k maximum with 372k
- [#197577](https://github.com/openclaw/openclaw/issues/197577) feat(state): make the agent database foreground startup budget configurable (currently hardcoded to 5s)
- [#197555](https://github.com/openclaw/openclaw/issues/197555) [Feature]: Rapid-MLX provider plugin (local Apple Silicon inference)
- [#197498](https://github.com/openclaw/openclaw/issues/197498) [Bug]: Published Feishu 2026.11.3 still skips captioned media blocks; merged fix #191585 is absent
- [#197417](https://github.com/openclaw/openclaw/issues/197417) New Session: make project sources discoverable with explicit remote search
- [#197404](https://github.com/openclaw/openclaw/issues/197404) [Bug]: Heartbeat monitors lose their hashed stagger after downtime — startup catch-up fires all agents' heartbeats together
- [#197367](https://github.com/openclaw/openclaw/issues/197367) [Bug]: Mattermost model picker and button callbacks derive a new thread session from their own post when reply threading is on
- [#197356](https://github.com/openclaw/openclaw/issues/197356) [Bug]: openclaw mcp login prints an unusable authorization URL when the client ID is a JWT
- [#197352](https://github.com/openclaw/openclaw/issues/197352) [Bug]: Codex trajectories still truncate native tool output at 10,000 characters after full-output history restoration
- [#197341](https://github.com/openclaw/openclaw/issues/197341) [Feature]: `openclaw sessions suggestions` to read the pending composer suggestion queue from the CLI
- [#197306](https://github.com/openclaw/openclaw/issues/197306) [Feature]: openclaw sessions reactions <key> (expose session.reactions.list)
- [#197296](https://github.com/openclaw/openclaw/issues/197296) Control UI: stale service worker hides a newly enabled session catalog (Codex group missing until private window)
- [#197294](https://github.com/openclaw/openclaw/issues/197294) [Bug]: BytePlus Seed Speech sends speed and emotion outside v3 audio parameters
- [#197293](https://github.com/openclaw/openclaw/issues/197293) Feature: warn and guide migration of paired nodes when Gateway bind changes to loopback
- [#197266](https://github.com/openclaw/openclaw/issues/197266) [Feature]: Support isolated utility completions through the Muse Code subscription runtime
- [#197247](https://github.com/openclaw/openclaw/issues/197247) [Feature]: Group agents into named, collapsible teams in the Control UI agent switcher, Agents home and team mode
- [#197214](https://github.com/openclaw/openclaw/issues/197214) Feature: session book with auto-generated chapters (periodic topic segmentation, reopen-on-continuation)
- [#197195](https://github.com/openclaw/openclaw/issues/197195) Report on 78 days of automated upgrades on the dev branch using Codex
- [#197192](https://github.com/openclaw/openclaw/issues/197192) Feature: dashboard tabs, configurable widget-style front page, optional background widgets
- [#197182](https://github.com/openclaw/openclaw/issues/197182) Update failure: unexpected-error (2026.9.4)
- [#197170](https://github.com/openclaw/openclaw/issues/197170) Update failure: update (2026.11.3)
- [#197155](https://github.com/openclaw/openclaw/issues/197155) [Bug]: google-vertex: timed-out assistant turn rewrites history, so retries hit a cold 200K+ prompt and loop into 120s idle timeouts and failover
- [#197144](https://github.com/openclaw/openclaw/issues/197144) [Docs Bug]: daemon restart reference omits --preserve-definition
- [#197143](https://github.com/openclaw/openclaw/issues/197143) [Docs Bug]: Gateway query reference describes offline diagnostics as WebSocket RPC
- [#197132](https://github.com/openclaw/openclaw/issues/197132) Update failure: package-install (2026.10.10-beta.2)
- [#197107](https://github.com/openclaw/openclaw/issues/197107) Update failure: package-update (2026.11.1)
- [#219249](https://github.com/openclaw/openclaw/issues/219249) [Bug]: Moving a Telegram automation to another group keeps the previous group's failure-alert topic
- [#166875](https://github.com/openclaw/openclaw/issues/166875) xAI OAuth (SuperGrok/Premium+): recommended path silently yields no usable models — catalog discovery rejected by cli-chat-proxy; acpx grok-build harness works
- [#197086](https://github.com/openclaw/openclaw/issues/197086) [Feature]: `hooks list/info/check` should show whether a hook is selected by `hooks.internal.entries` (ready ≠ loaded)
- [#197048](https://github.com/openclaw/openclaw/issues/197048) [Feature]: add a ranscripts status CLI verb for the canonical transcripts.status RPC
- [#197046](https://github.com/openclaw/openclaw/issues/197046) Update failure: candidate-doctor (2026.11.1)
- [#197025](https://github.com/openclaw/openclaw/issues/197025) [Feature]: list a session's transcript branch tips from the CLI (sessions branches)
- [#196998](https://github.com/openclaw/openclaw/issues/196998) [Bug]: worktree-setup.mjs fails on a fresh Windows checkout: Cannot find package '@openclaw/proc-safe'
- [#196970](https://github.com/openclaw/openclaw/issues/196970) [Feature]: Warm gateway replacement with single-writer ownership hand-off (zero-gap restarts)
- [#196969](https://github.com/openclaw/openclaw/issues/196969) Update failure: package-update (2026.11.2)
- [#196961](https://github.com/openclaw/openclaw/issues/196961) Update failure: reconcile:abandoned (2026.11.1)
- [#196955](https://github.com/openclaw/openclaw/issues/196955) Update failure: package-update (2026.11.1)
- [#196921](https://github.com/openclaw/openclaw/issues/196921) [Bug]: Qwen Token Plan thinking parameter incompatibility breaks Control UI Side chat
- [#196915](https://github.com/openclaw/openclaw/issues/196915) Update failure: runtime-artifact-publication (2026.10.7)
- [#229061](https://github.com/openclaw/openclaw/issues/229061) Gateway Smoke can fail on a healthy cold Gateway
- [#228791](https://github.com/openclaw/openclaw/issues/228791) NVIDIA provider: HTTP 400 "DEGRADED function cannot be invoked" classified as format error, so model fallback never triggers
- [#200119](https://github.com/openclaw/openclaw/issues/200119) [Bug]: OpenRouter Jev decisions rejected before dispatch because runtime preparation strips decision capabilities
- [#199619](https://github.com/openclaw/openclaw/issues/199619) macOS app: dashboard stuck on public "Conversation unavailable" page after gateway restart / app relaunch (native auth not treated as client credential)
- [#226309](https://github.com/openclaw/openclaw/issues/226309) [Bug]: PostgreSQL store deletes a session's earlier trajectory runtime events on append (SUM() returns NUMERIC text, which is string-concatenated in prepareSqliteTrajectoryRuntimeWindow)
- [#228726](https://github.com/openclaw/openclaw/issues/228726) [Bug]: Mistral Chat Completions can count more cached tokens than the whole prompt
- [#197578](https://github.com/openclaw/openclaw/issues/197578) fix(cron): startup catch-up launches `command` jobs before the owning agent database is admitted (released versions)
- [#144718](https://github.com/openclaw/openclaw/issues/144718) Update failure: node-runtime-preflight (2026.9.4)
- [#144735](https://github.com/openclaw/openclaw/issues/144735) Update failure: [redacted-command] (2026.9.4)
- [#228927](https://github.com/openclaw/openclaw/issues/228927) [Bug]: memory_get fails on remote node workspaces because readForRecall is missing from request validator
- [#222642](https://github.com/openclaw/openclaw/issues/222642) [Bug]: Matrix message read silently ignores pageToken and repeats the first page
- [#228849](https://github.com/openclaw/openclaw/issues/228849) [Bug]: browser downloads that start after a click returns are saved but never reported, and waitfordownload then times out
- [#228981](https://github.com/openclaw/openclaw/issues/228981) elease-selection-mismatch persists after successful update repair
- [#228796](https://github.com/openclaw/openclaw/issues/228796) [Bug]: Android launcher shortcuts for chats are all labelled "OpenClaw" instead of the chat name
- [#228398](https://github.com/openclaw/openclaw/issues/228398) [Feature]: Control UI: one short label for a correction waiting during a reply
- [#228416](https://github.com/openclaw/openclaw/issues/228416) Control UI: “Sending…” replaces the message footer during a slow send
- [#225599](https://github.com/openclaw/openclaw/issues/225599) message send run=true: direct-session check ignores the channel's selected account
- [#228897](https://github.com/openclaw/openclaw/issues/228897) [Bug]: Web Chat sends a held /approve after Stop when a model change is still saving
- [#228810](https://github.com/openclaw/openclaw/issues/228810) Webchat inbound images fail to persist on NTFS (fuseblk) media dir: no-replace move fallback link-count verification fails, attachments marked omitted
- [#227401](https://github.com/openclaw/openclaw/issues/227401) worker: reuse the repaired profile snapshot when retrying a failed initial allocation
- [#228706](https://github.com/openclaw/openclaw/issues/228706) Meeting join with no requesting chat (CLI or Gateway method) forks the owner main session transcript into the session that answers participants
- [#223544](https://github.com/openclaw/openclaw/issues/223544) [Bug]: Control UI slash menu omits Skill Library skills until the session has its first turn
- [#226890](https://github.com/openclaw/openclaw/issues/226890) [Bug]: Models connection check probes an audio-only OpenAI API-key profile with a chat model and reports it failed
- [#228701](https://github.com/openclaw/openclaw/issues/228701) diagnostics.otel.logs exports senderId and raw session keys as log attributes when content capture is off
- [#224693](https://github.com/openclaw/openclaw/issues/224693) Doctor: clean legacy worker prompt updates from stored user rows
- [#228867](https://github.com/openclaw/openclaw/issues/228867) [Bug]: Missing cache telemetry causes repeated context compaction despite valid prompt token counts
- [#228710](https://github.com/openclaw/openclaw/issues/228710) before_message_write does not run for prompt-context custom messages (openclaw.runtime-context), so plugins cannot redact what is persisted
- [#228851](https://github.com/openclaw/openclaw/issues/228851) [Bug] 2026.12.12 upgrade: user_profile_identities missing verified_email_json column → "agent participant persistence failed" on every turn
- [#228752](https://github.com/openclaw/openclaw/issues/228752) Use the existing Talk camera with Gemini Live Duplex 1 over WebRTC
- [#228336](https://github.com/openclaw/openclaw/issues/228336) [Bug]: Active Memory blocks on trigger recall even when no indexed memories have triggers
- [#228716](https://github.com/openclaw/openclaw/issues/228716) [Bug]: Cron trigger save check allows core tool calls (exec, web_fetch) that toolsAllow [] makes unreachable
- [#228711](https://github.com/openclaw/openclaw/issues/228711) Session cold storage fails under OPENCLAW_SUPERVISOR_MODE=external: the worker's env drops the supervisor mode
- [#228739](https://github.com/openclaw/openclaw/issues/228739) [Bug]: Adding new entries in Advanced Config forms causes them to disappear immediately
- [#228676](https://github.com/openclaw/openclaw/issues/228676) Support Gemini Live Duplex 1 through Google's Live Interactions transport
- [#228579](https://github.com/openclaw/openclaw/issues/228579) [Bug]: After the first update on a pnpm global install, `update status` shows `Install: unknown` and every `openclaw update --dry-run` refuses with "Installation ownership could not be determined"
- [#228675](https://github.com/openclaw/openclaw/issues/228675) Accept audio, video, and PDFs for Gemini Decision 2 evaluations
- [#228674](https://github.com/openclaw/openclaw/issues/228674) Use Gemini Helium for new Google AI Ultra plan sign-ins
- [#228354](https://github.com/openclaw/openclaw/issues/228354) [Bug]: Reused tool-call id is replayed under two different ids on an OpenAI-compatible route
- [#227260](https://github.com/openclaw/openclaw/issues/227260) update: owed service-definition is not settled when the trial's run finished before readiness
- [#228498](https://github.com/openclaw/openclaw/issues/228498) [Bug]: Incognito chats can't load earlier messages after a reload
- [#227973](https://github.com/openclaw/openclaw/issues/227973) Signal container: one failed receive handler drops later messages already received over WebSocket
- [#228594](https://github.com/openclaw/openclaw/issues/228594) [Bug]: Updating a text-only chat scans images in other cached chats
- [#228624](https://github.com/openclaw/openclaw/issues/228624) [Bug]: Opening Details moves session notices over the conversation
- [#228612](https://github.com/openclaw/openclaw/issues/228612) [Bug]: Baseline checks fail on main for updater size and session identity
- [#228578](https://github.com/openclaw/openclaw/issues/228578) Knowledge scribe details wait for unrelated plugins
- [#216401](https://github.com/openclaw/openclaw/issues/216401) [Bug]: macOS app shows false client-credential recovery notice at every login when the Gateway runs as a LaunchAgent service
- [#228605](https://github.com/openclaw/openclaw/issues/228605) Messages show through too strongly behind the Home sidebar header
- [#228593](https://github.com/openclaw/openclaw/issues/228593) Gateway repeats work when viewers miss different session updates
- [#228580](https://github.com/openclaw/openclaw/issues/228580) Chat Context rechecks earlier tool steps and reuses rows for different calls
- [#218272](https://github.com/openclaw/openclaw/issues/218272) [Feature]: Attach (or flag) a standalone MEDIA: line wrapped in Markdown emphasis instead of delivering it as prose
- [#228335](https://github.com/openclaw/openclaw/issues/228335) updater: rescue profile using $include prematurely commits primary profile's staged update
- [#228548](https://github.com/openclaw/openclaw/issues/228548) Control UI: Chat startup has almost no JavaScript budget left for fixes
- [#228524](https://github.com/openclaw/openclaw/issues/228524) Gateway restart loses a collector child’s saved answer in agents_wait
- [#228544](https://github.com/openclaw/openclaw/issues/228544) [Docs Bug]: Control UI 2026.9.8 guide says the suggested task card disappears after launch
- [#228508](https://github.com/openclaw/openclaw/issues/228508) view_image applies the global MiniMax timeout to MiniMax China
- [#228816](https://github.com/openclaw/openclaw/issues/228816) Withdrawn

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 274,901 · **Open issues:** 57,970 · **Last push:** <1h ago

On December 20, 2026, Hermes Agent released v1.0.8 and a canary version, canary.20261220T080916Z-v1.0.8, which included 416 merged pull requests since the previous release, bringing enhancements and fixes across all platforms including CLI and Docker support. Notable merged features included the addition of an isolated Linux Webapp acceptor and performance optimizations for Windows signing tools. Key fixes addressed issues with the desktop experience, such as preventing flashing prompts during chat switches and ensuring CLI retries maintain their appearance after unsent prompts. Among new issues, a critical bug (#173554) was reported related to the Classic CLI requesting full session transcripts during metadata-only interactions, highlighting ongoing challenges in user experience management.

#### 🚀 New Releases
- [v1.0.8](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.8) Hermes Agent v1.0.8
- [canary.20261220T080916Z-v1.0.8](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261220T080916Z-v1.0.8) Hermes Agent canary canary.20261220T080916Z-v1.0.8
- [canary.20261220T064359Z-v1.0.7](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261220T064359Z-v1.0.7) Hermes Agent canary canary.20261220T064359Z-v1.0.7

#### ✅ Merged PRs
- [#173291](https://github.com/NousResearch/hermes-agent/pull/173291) feat(gateway,update): add isolated Linux Webapp acceptor and fail-closed pause guard
- [#173422](https://github.com/NousResearch/hermes-agent/pull/173422) fix(pm): fetch signed Windows artifacts fail-closed and diagnose SAC blocks
- [#173420](https://github.com/NousResearch/hermes-agent/pull/173420) feat(ci): add Azure-signed Windows PM archive publisher
- [#173433](https://github.com/NousResearch/hermes-agent/pull/173433) perf(desktop): skip unused Windows signing tools and reuse unpacked --dir inputs
- [#173482](https://github.com/NousResearch/hermes-agent/pull/173482) fix(desktop): stop flashing Retry during normal chat switches
- [#173750](https://github.com/NousResearch/hermes-agent/pull/173750) fix(computer-use): a CLI retry after an unsent first prompt keeps its opening screen look

#### 🐛 New Issues
- [#173554](https://github.com/NousResearch/hermes-agent/issues/173554) Classic CLI requests full session.resume transcripts for metadata-only attach, reconnect and rename `type/perf` `comp/cli` `P2` `area/sessions` 💬5
- [#173687](https://github.com/NousResearch/hermes-agent/issues/173687) [Bug] iOS: Send Test shows a private preview, but replies show “New activity” even when unlocked `type/bug` `comp/gateway` `P2` 💬2
- [#173782](https://github.com/NousResearch/hermes-agent/issues/173782) Desktop: sidebar "+" (openNewSessionTabFor) and startSessionInWorkspace create duplicate blank session tabs instead of reusing untouched draft `type/bug` `P2` `comp/desktop` `area/sessions` 💬2
- [#173795](https://github.com/NousResearch/hermes-agent/issues/173795) [Bug][Mobile iOS]: Creating a new project silently dismisses the sheet without creating or selecting the project `type/bug` `P2` `comp/tui-gateway` 💬2
- [#173562](https://github.com/NousResearch/hermes-agent/issues/173562) [Bug]: Desktop Agents sidebar hides named Hermes Cloud bots after every update/restart until window refocus `type/bug` `P2` `comp/desktop` `area/profiles` 💬2
- [#173560](https://github.com/NousResearch/hermes-agent/issues/173560) [Bug]: Desktop Delete clears a pending pin edit for the same lineage root in another profile `type/bug` `P2` `comp/desktop` `area/sessions` 💬2
- [#173887](https://github.com/NousResearch/hermes-agent/issues/173887) [Setup]: Desktop 1.0.8 macOS plugin installer import error after reinstall `type/bug` `comp/tools` `P2` `os/macos` 💬1
- [#173804](https://github.com/NousResearch/hermes-agent/issues/173804) [Bug]: Desktop asks for an API key when Hermes cannot safely renew a borrowed Claude Code login on macOS `type/bug` `comp/gateway` `provider/anthropic` `area/auth` 💬1
- [#173776](https://github.com/NousResearch/hermes-agent/issues/173776) Desktop: ::preview falls back to a file card in chats outside any project (primary view cwd ignores the stored session cwd) `type/bug` `P2` `comp/desktop` `area/sessions` 💬1
- [#173778](https://github.com/NousResearch/hermes-agent/issues/173778) [Bug]: Desktop plugin settings still show generated Agent settings child when hideAgentSettings is true `type/bug` `P2` `comp/desktop` `desktop/settings` 💬1
- [#173812](https://github.com/NousResearch/hermes-agent/issues/173812) Grok live speaks one agent reply more than once `type/bug` `tool/file` `tool/tts` `P3` 💬1
- [#173816](https://github.com/NousResearch/hermes-agent/issues/173816) [Bug]: Desktop live voice prompt boundary (live-voice-prompt.ts) only recognizes English questions and greetings `type/bug` `tool/file` `tool/tts` `P2` 💬1
- [#173825](https://github.com/NousResearch/hermes-agent/issues/173825) [Bug]: Desktop SSH on Windows runs the same probe twice on failure and loses the first authentication diagnostic `type/bug` `area/auth` `P2` `comp/desktop` 💬1
- [#173839](https://github.com/NousResearch/hermes-agent/issues/173839) [Bug]: Windows Desktop v1.0.8 — install.ps1 -IncludeDesktop splash deadline stall, translucent/ghost-bleed window on pre-22H2 Windows, and undocumented 3.1 GB / Win11 22H2+ MSIX requirement on download page `type/bug` `P2` `comp/desktop` `area/install-update` 💬1
- [#173822](https://github.com/NousResearch/hermes-agent/issues/173822) Cron delivery: bot_profile-pinned profile_routes never lend their bot to a satellite profile ("platform 'telegram' not configured/enabled") `type/bug` `comp/cron` `platform/telegram` `P2` 💬1
- [#173835](https://github.com/NousResearch/hermes-agent/issues/173835) secure_parent_dir forces HERMES_HOME to 0700 on every auth store save, breaking group-shared homes (NixOS addToSystemPackages) `type/security` `area/auth` `P3` 💬1
- [#173879](https://github.com/NousResearch/hermes-agent/issues/173879) Feature request: Add an opt-in, agent-writable working notebook `type/feature` `comp/agent` `comp/tools` `tool/file`
- [#173878](https://github.com/NousResearch/hermes-agent/issues/173878) Request assembly re-clones and re-sanitizes the entire history in ~10 passes on every API call `type/perf` `comp/agent` `P2`
- [#173874](https://github.com/NousResearch/hermes-agent/issues/173874) Agent-caused data loss: raw SQLite writes to live Chrome Default profile corrupted user's Cookies/sessions `type/bug` `comp/tools` `tool/terminal` `tool/file`
- [#173872](https://github.com/NousResearch/hermes-agent/issues/173872) [Bug]: Group Chat: host-wide 16 MiB event budget fills with no warning, is undocumented, and sits far below the 256 MB per-room limit `type/bug` `comp/gateway` `area/config` `P2`
- [#173871](https://github.com/NousResearch/hermes-agent/issues/173871) Bug: elevenlabs-live voice assistant speaks delegated replies twice in a row `type/bug` `comp/agent` `tool/delegate` `tool/tts`
- [#173868](https://github.com/NousResearch/hermes-agent/issues/173868) [Bug]: Desktop mid-session UI freezes caused by synchronous I/O and execFileSync/execSync calls on the Electron main process `type/bug` `P2` `comp/desktop` `os/windows`
- [#173870](https://github.com/NousResearch/hermes-agent/issues/173870) [Feature]: Visibility-gate/consolidate Desktop background polling timers and reduce backdrop-filter GPU overdraw on live chat surfaces `type/feature` `P3` `comp/desktop` `desktop/chat`
- [#173869](https://github.com/NousResearch/hermes-agent/issues/173869) [Feature]: Incremental streaming markdown preprocessing and fast-path for unclosed tail blocks in Desktop `type/feature` `P3` `comp/desktop` `area/streaming`
- [#173866](https://github.com/NousResearch/hermes-agent/issues/173866) hermes update deadlocks at pre-upgrade gate on desktop-managed install: pause marker written to wrong HERMES_HOME, gateway never receives the stop, 'restart still owed' on every update `type/bug` `comp/cli` `P3` `area/install-update`
- [#173864](https://github.com/NousResearch/hermes-agent/issues/173864) Telegram: ask whether to queue, steer, or interrupt when busy `type/feature` `comp/gateway` `platform/telegram` `P3`
- [#173863](https://github.com/NousResearch/hermes-agent/issues/173863) [Bug]: Desktop: interrupted commentary stays below newer turns with a growing “Worked for” time; completed replies disappear `type/bug` `P3` `comp/desktop` `desktop/chat`
- [#173860](https://github.com/NousResearch/hermes-agent/issues/173860) Piper TTS voice bubbles unplayable on Telegram/WhatsApp: _finalize_wav_output writes FLAC-in-Ogg instead of Opus `type/bug` `comp/agent` `tool/tts` `P2`
- [#173853](https://github.com/NousResearch/hermes-agent/issues/173853) list_meta_prefix still reads almost all of state_meta for gateway.prompts.v1. (case-variant bound stops at 4 letters) `type/perf` `P2`
- [#173852](https://github.com/NousResearch/hermes-agent/issues/173852) nous-report-dm-delivery-20261220 `type/bug` `comp/gateway` `area/config` `P2`
- [#173847](https://github.com/NousResearch/hermes-agent/issues/173847) Kanban dispatcher: workers crash on spawn — "Kanban owner refused: Kanban execution unknown; retained by owner" `type/bug` `comp/gateway` `P2` `area/profiles`

#### 🔒 Closed Issues
- [#142254](https://github.com/NousResearch/hermes-agent/issues/142254) Desktop re-ensures a gracefully-draining gateway via `gateway run --replace` (SIGKILL), amputating in-flight turns
- [#173795](https://github.com/NousResearch/hermes-agent/issues/173795) [Bug][Mobile iOS]: Creating a new project silently dismisses the sheet without creating or selecting the project
- [#173562](https://github.com/NousResearch/hermes-agent/issues/173562) [Bug]: Desktop Agents sidebar hides named Hermes Cloud bots after every update/restart until window refocus
- [#173285](https://github.com/NousResearch/hermes-agent/issues/173285) `StoreHolder.list_meta_prefix` scans all of `state_meta` while holding the writer mutex; cron jobs are paused as "execution unverified"
- [#120495](https://github.com/NousResearch/hermes-agent/issues/120495) [Feature]: release local model VRAM while idle under GPU-memory pressure

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,213 · **Open issues:** 13,314 · **Last push:** <1h ago

On December 21, 2026, vLLM did not release any new versions but continued to enhance its codebase with several significant merged pull requests. Notably, support for the Muse Glimmer 1.5 model was added, alongside improvements in performance and memory handling across various components, including host memory pinning on XPU and an extension of the GLM low-latency BF16 GEMM table for SM103. Additionally, a crucial bugfix for the KV offload system was introduced to ensure that pending shared prefixes are protected during CPU cache drains, addressing potential stability issues. Among the new issues, a key concern was raised about dynamic speculative decoding failing to resize or reclaim MambaManager speculative blocks when prefix caching is disabled, highlighting ongoing challenges in optimizing performance. Overall, the day's updates signify an ongoing commitment to improving both functionality and reliability within the vLLM framework.

#### ✅ Merged PRs
- [#75064](https://github.com/vllm-project/vllm/pull/75064) [ROCm][Ergo] Support MXFP4 experts on gfx1250
- [#64504](https://github.com/vllm-project/vllm/pull/64504) [Perf][GLM-5.3] Extend GLM low-latency BF16 GEMM table on SM103
- [#75696](https://github.com/vllm-project/vllm/pull/75696) [Model] Add Muse Glimmer 1.5 support
- [#74931](https://github.com/vllm-project/vllm/pull/74931) [XPU][EC] Enable host memory pinning on XPU
- [#74061](https://github.com/vllm-project/vllm/pull/74061) [Model] SDSA: indexer cache follows the KV cache dtype; MTP head field
- [#70439](https://github.com/vllm-project/vllm/pull/70439) [Bugfix][Spec Decode] Add barrier to in-place MTP draft-input shift kernels
- [#73119](https://github.com/vllm-project/vllm/pull/73119) [Bugfix][Inkling2] Rename SM107 expert GEMM kernel keys to the FlashI…
- [#69236](https://github.com/vllm-project/vllm/pull/69236) [Security] Bound Qwen audio preprocessing memory per prompt
- [#70669](https://github.com/vllm-project/vllm/pull/70669) [Frontend] Replace VLLM_KEEP_ALIVE_ON_ENGINE_DEATH with --keep-alive-on-engine-death
- [#75986](https://github.com/vllm-project/vllm/pull/75986) [KV Offload][FS] Publish KV events from direct storage
- [#75630](https://github.com/vllm-project/vllm/pull/75630) [Bugfix][KV Offload] Keep draining after prefixes cascade to secondary tiers
- [#75516](https://github.com/vllm-project/vllm/pull/75516) [Model][Multimodal] Add mm_device_do_normalize support for Moondream3
- [#75957](https://github.com/vllm-project/vllm/pull/75957) [Recipe] Add RTX 4090 to NVFP4 for Muse-Glimmer-1.5-30B
- [#71093](https://github.com/vllm-project/vllm/pull/71093) [Perf][MoE] Prefer Humming over Marlin for gpt-oss MXFP4 MoE on SM12x
- [#75972](https://github.com/vllm-project/vllm/pull/75972) [Bugfix][KV Offload] Clear stale async lookups on file cache reset
- [#71968](https://github.com/vllm-project/vllm/pull/71968) [Model][Perf] Support encoder data parallel for Pixtral and Mistral 3+
- [#75956](https://github.com/vllm-project/vllm/pull/75956) [Bugfix][KV Offload] Finish stalled KV offload drains
- [#75456](https://github.com/vllm-project/vllm/pull/75456) [Feature][KV Offload] Support preemption offload for hybrid Mamba models
- [#72689](https://github.com/vllm-project/vllm/pull/72689) [Bugfix][Model] Voxtral Realtime: place audio embeddings by is_multimodal
- [#65676](https://github.com/vllm-project/vllm/pull/65676) [Quantization] Prefer Humming over Marlin for int4 g128 on SM12x
- [#70110](https://github.com/vllm-project/vllm/pull/70110) [Perf][Frontend] Reduce history copies and retention in offline beam search
- [#70823](https://github.com/vllm-project/vllm/pull/70823) [Perf][Quantization] Prefer Humming over Marlin for NVFP4 W4A16 on SM121
- [#75308](https://github.com/vllm-project/vllm/pull/75308) [Bugfix][KV Offload] Clear retention tracking and exclude quarantined chunks from CPU stats
- [#75430](https://github.com/vllm-project/vllm/pull/75430) [Bugfix][KV Offload] Protect pending shared prefixes during CPU cache drains
- [#75519](https://github.com/vllm-project/vllm/pull/75519) [Bugfix][KV Offload] Fence pending transfers before reusing CPU chunks after reset
- [#70282](https://github.com/vllm-project/vllm/pull/70282) [Bugfix][KV Offload] Report failed filesystem stores after a flush
- [#75858](https://github.com/vllm-project/vllm/pull/75858) [CI][Test] Add kv_cache_dtype to sparse MLA PCP preallocation test mock
- [#75355](https://github.com/vllm-project/vllm/pull/75355) [Build][Perf] Compile FlashMLA kernels with `--use_fast_math`
- [#74689](https://github.com/vllm-project/vllm/pull/74689) [KV Offload][P2P] Pin peer chunks only at fetch
- [#59626](https://github.com/vllm-project/vllm/pull/59626) [Bugfix] Validate headless mode args before building the engine config
- [#70082](https://github.com/vllm-project/vllm/pull/70082) [Security] Validate transferred M-RoPE positions
- [#75922](https://github.com/vllm-project/vllm/pull/75922) [Bugfix][LoRA] Fix MoE LoRA on mxfp4 triton and WNA16 triton experts
- [#75075](https://github.com/vllm-project/vllm/pull/75075) [Bugfix][KV Offload] Preserve per-request counted_keys across CPUOffloadingManager.reset_cache

#### 🐛 New Issues
- [#75953](https://github.com/vllm-project/vllm/issues/75953) [RFC] Extend KVConnector for external KV memory backing 💬6
- [#75935](https://github.com/vllm-project/vllm/issues/75935) [Bug][Perf][V1] Dynamic speculative decoding does not resize or reclaim MambaManager speculative blocks when enable_prefix_caching=False `speculative-decoding` 💬3
- [#76024](https://github.com/vllm-project/vllm/issues/76024) [Bug]: Misaligned CUDA reads in fused RMSNorm quantization on offset BF16 views `quantization` 💬2
- [#75939](https://github.com/vllm-project/vllm/issues/75939) [Bug]: dummy load format seeds every tensor with 1234, so MoE dummy experts repeat across EP ranks and change with the EP size 💬2
- [#76032](https://github.com/vllm-project/vllm/issues/76032) [Bug]: Auto-truncation fails for echo-only completions at max_model_len `bug` 💬1
- [#75988](https://github.com/vllm-project/vllm/issues/75988) [Bug]: INCConfigParser ignores per-expert extra_config overrides on RoutedExperts `quantization` 💬1
- [#75987](https://github.com/vllm-project/vllm/issues/75987) [Bug]: Harmony (/v1/responses) ignores include_reasoning=False in non-streaming and streaming responses `tool-calling` `gpt-oss` 💬1
- [#75984](https://github.com/vllm-project/vllm/issues/75984) [Bug]: MuseGlimmer declares no embedding_fields, so an EPD encoder/consumer pair rejects every image with 400 `bug` 💬1
- [#75969](https://github.com/vllm-project/vllm/issues/75969) [Bug]: NixlConnector P/D: blocking genNotif against dead remote agents stalls the KV transfer worker ~60s per call → EngineCore fatal (collective RPC deadline) → full DP-unit teardown `kv-connector` `quantization` 💬1
- [#75945](https://github.com/vllm-project/vllm/issues/75945) [Bug][ROCm] : RDNA3 W4A16 linear reads row padding as activations on gfx1100 `bug` `rocm` 💬1
- [#76073](https://github.com/vllm-project/vllm/issues/76073) [Bug][Multimodal]: Muse Glimmer 1.5 drops video metadata (`video_needs_metadata=False`), causing wrong `Time:` timestamps `bug` `multi-modality`
- [#76069](https://github.com/vllm-project/vllm/issues/76069) [RFC][Metrics]: Simplify GPU iteration timing - eliminate metadata round-trips, idle stranding, and split-timeline correlation
- [#76065](https://github.com/vllm-project/vllm/issues/76065) [Bug]: [KV Offload] A Mamba hand-off store can copy a block that schedule() already re-allocated (hybrid model + MTP) `bug`
- [#76060](https://github.com/vllm-project/vllm/issues/76060) [Bug]: --use-replayssm with DFlash speculative decoding runs one request at a time on a GDN hybrid (Qwen3.8-27B) `speculative-decoding` `qwen` `quantization`
- [#76061](https://github.com/vllm-project/vllm/issues/76061) [Bug]: Offline LLM.embed() raises a detokenizer assertion after a KV cache load failure `bug`
- [#76059](https://github.com/vllm-project/vllm/issues/76059) [Feature]: Let HTTP clients identify retryable cache failures during generation and streaming `feature request`
- [#76058](https://github.com/vllm-project/vllm/issues/76058) [Feature]: Preserve encoder cache failure reasons when connectors report unavailable requests `feature request`
- [#76056](https://github.com/vllm-project/vllm/issues/76056) [Bug]: 3D-format expert LoRA on a non-gated MoE (Nemotron-H) drops half of the up projection's update with enable_mixed_moe_lora_format
- [#76055](https://github.com/vllm-project/vllm/issues/76055) [Bug]: perf.vllm.ai is dead `bug`
- [#76023](https://github.com/vllm-project/vllm/issues/76023) [Bug]: [InferHunt] `OpenAIServingResponses.responses_background_stream_generator` deadlocks indefinitely on resume-at-EOF or terminal failure/cancellation
- [#76022](https://github.com/vllm-project/vllm/issues/76022) [Bug]: [InferHunt] `AssertionError` in `LMCacheMPConnectorUpstream.request_finished` when `cached_token_stats` is requested for an untracked/aborted request
- [#76012](https://github.com/vllm-project/vllm/issues/76012) [Bug][HiSparse] Reviving GPU copies on KV import can drain the pool below the read-from-host watermark
- [#76011](https://github.com/vllm-project/vllm/issues/76011) [Bug]: rms_norm_per_block_quant returns wrong scales without any error when hidden_size / group_size exceeds the block size (division by zero in the kernel) `quantization`
- [#76010](https://github.com/vllm-project/vllm/issues/76010) [Bug]: merge_attn_states fails with misaligned address (CUDA error 716) when head stride is not 128-bit aligned
- [#76009](https://github.com/vllm-project/vllm/issues/76009) [Bug]: reshape_and_cache_flash hangs in an infinite loop on the per-head path when num_heads * head_size < 32
- [#75989](https://github.com/vllm-project/vllm/issues/75989) reasoning_content_string only takes first summary entry; multiple thinking blocks silently drop all but the first `tool-calling`
- [#75976](https://github.com/vllm-project/vllm/issues/75976) [Performance]: Group mixed-dimension Matryoshka embeddings by width for L2 normalization `performance`
- [#75952](https://github.com/vllm-project/vllm/issues/75952) [Performance]: Validate UltraQuant strided KV writes across GPUs and serving workloads `performance`
- [#75915](https://github.com/vllm-project/vllm/issues/75915) [Bug]: Isaac profiles 1521 image tokens against a 1536-token budget

#### 🔒 Closed Issues
- [#54739](https://github.com/vllm-project/vllm/issues/54739) [Bug]: Qwen3.8-Flash-Next generates corrupted Thai orthography under vLLM; the same model under llama.cpp at the same QSA budget is clean
- [#73056](https://github.com/vllm-project/vllm/issues/73056) [Bug]: Voxtral Realtime returns other requests' speech in batched transcription
- [#70417](https://github.com/vllm-project/vllm/issues/70417) [Bug]: Multi-module MTP draft-input shift kernels race between warps (`_shift_input_embeds_kernel`, `_shift_input_ids_kernel`)
- [#73756](https://github.com/vllm-project/vllm/issues/73756) [Bug]: [KV Offload] A finished request's drain stops storing while the tier still has room for it
- [#73093](https://github.com/vllm-project/vllm/issues/73093) [Bug]: Inkling 2 fails on Rubin (SM107) since FlashInfer 0.7.6: SM107 NVFP4/MXFP8 expert GEMMs missing from flashinfer-cubin
- [#70123](https://github.com/vllm-project/vllm/issues/70123) [Performance]: Offline beam search retains finished hypotheses beyond beam width
- [#70111](https://github.com/vllm-project/vllm/issues/70111) [Performance]: Avoid copying discarded histories in offline LLM.beam_search
- [#74858](https://github.com/vllm-project/vllm/issues/74858) [Bug]: Native B12X NVFP4 can use checkpoint-order W13 after weight reload

### SGLang (`sgl-project/sglang`)

**Stars:** 40,052 · **Open issues:** 9,339 · **Last push:** <1h ago

On December 21, 2026, SGLang did not release any new versions, but notable advancements included the merging of several key pull requests. Among these, features such as enabling Step-3.5-Flash and Step-3.7-Flash on Xeon (#56379) and support for sigmoid activation in fused_rmsnorm_gated_cpu for GLM-5.3-Flash (#54917) were significant enhancements. Additionally, a performance improvement was realized by enabling zero-copy CUDA H3 VAE tile assembly (#59782). However, the day also saw the emergence of critical new issues, including a bug (#59843) where the server exits with code 0 following a scheduler crash, raising concerns about stability and reliability.

#### ✅ Merged PRs
- [#56379](https://github.com/sgl-project/sglang/pull/56379) [Feat] [CPU] Enable: Step-3.5-Flash and Step-3.7-Flash on xeon
- [#54917](https://github.com/sgl-project/sglang/pull/54917) [Feat] [Intel] GLM-5.3-Flash: [2/N] Support sigmoid activation in fused_rmsnorm_gated_cpu
- [#52524](https://github.com/sgl-project/sglang/pull/52524) [Feat] [CPU] graph: Allow skipping Dynamo guard evaluation on graph replay
- [#57200](https://github.com/sgl-project/sglang/pull/57200) [Feat] [CPU] DeepSeek-V4.1-Flash: [1/N] Add fused_sqrtsoftplus_topk_cpu kernel
- [#48578](https://github.com/sgl-project/sglang/pull/48578) [Feat] [Intel] glm4: Enable GLM4-series CPU inference
- [#57203](https://github.com/sgl-project/sglang/pull/57203) [Fix] unlimited_ocr: handle batched image requests with different crop counts
- [#49165](https://github.com/sgl-project/sglang/pull/49165) [Feat] [Intel] monokernel: --enable-xpu-monokernel, the Intel XPU backend of the monokernel binding
- [#58684](https://github.com/sgl-project/sglang/pull/58684) [Feat] [NPU] longcat: Support LongCat 2.0 FP8 on Ascend 950
- [#58110](https://github.com/sgl-project/sglang/pull/58110) [Feat] xpu: Consolidate simple XPU enablements
- [#59976](https://github.com/sgl-project/sglang/pull/59976) [Feat] server_args: Scope auto KV sizing parallelism allowlist per model
- [#59784](https://github.com/sgl-project/sglang/pull/59784) [Refactor] diffusion: Group scheduler components under managers
- [#59961](https://github.com/sgl-project/sglang/pull/59961) [Feat] mem_cache: Size the mamba state pool after capture with CUDA VMM
- [#46117](https://github.com/sgl-project/sglang/pull/46117) [Fix] diffusion: NDRotaryEmbedding theta_rescale_factor and repeat_interleave_real grid path
- [#56467](https://github.com/sgl-project/sglang/pull/56467) [Fix] multimodal_gen: Skip grouped QKV reorder for single-file MiniMax-H3 transformer overrides
- [#59782](https://github.com/sgl-project/sglang/pull/59782) [Perf] diffusion: Enable zero-copy CUDA H3 VAE tile assembly and enlarge ffmpeg stdin pipe to 1 MiB
- [#59951](https://github.com/sgl-project/sglang/pull/59951) [Perf] diffusion: Enable MiniMax-H3 online AdaLN by default with safety guards
- [#59854](https://github.com/sgl-project/sglang/pull/59854) [Perf] vision: Fuse NeoX ViT RoPE in Triton and cache invariant grid geometry
- [#59853](https://github.com/sgl-project/sglang/pull/59853) [Perf] multimodal: Cut VLM pre-forward host latency across token expansion, feature hashing, and IPC/VMM lease recycling
- [#59086](https://github.com/sgl-project/sglang/pull/59086) [Refactor] kernels: Share SM120 MLA dispatch and speculative verification setup
- [#51663](https://github.com/sgl-project/sglang/pull/51663) [Feat] qwen4_exp: Support --language-model-only
- [#46421](https://github.com/sgl-project/sglang/pull/46421) [Fix] [AMD] qwen4_exp: Split the PLE prefill short conv under the int32 limit
- [#59783](https://github.com/sgl-project/sglang/pull/59783) [Refactor] diffusion: Group server entrypoints and diagnostic logging
- [#59521](https://github.com/sgl-project/sglang/pull/59521) [Refactor] pd: Share the tv1 TRANSFER index parse with Mori
- [#59403](https://github.com/sgl-project/sglang/pull/59403) [Perf] diffusion/anima: Use a BF16 lookup kernel for large erf GELU inputs on SM103
- [#59963](https://github.com/sgl-project/sglang/pull/59963) [Fix] xpu: Complete the XPU prefill graph runner stub for DFly
- [#59856](https://github.com/sgl-project/sglang/pull/59856) [Fix] linear_attn: Return intermediate chunk states from CuteDSL GDN prefill for Mamba prefix tracking
- [#56484](https://github.com/sgl-project/sglang/pull/56484) [Feat] plugins: Recapture FULL/BREAKABLE prefill graphs in forward hot reload
- [#59930](https://github.com/sgl-project/sglang/pull/59930) [Perf] [NVIDIA] dsv41-flash: Speed up verification and MXFP4 serving on Hopper
- [#59229](https://github.com/sgl-project/sglang/pull/59229) [Perf] diffusion/wan: Tile the bias add for large NVFP4 projections on SM103
- [#59907](https://github.com/sgl-project/sglang/pull/59907) [Perf] diffusion/qwen-image: Keep single-row text prefill capturable
- [#51672](https://github.com/sgl-project/sglang/pull/51672) [Feat] Hy4: Add model and DFly speculative decoding support
- [#59376](https://github.com/sgl-project/sglang/pull/59376) [Perf] diffusion/flux2: Share RoPE loads across packed Q and K heads on SM103
- [#57483](https://github.com/sgl-project/sglang/pull/57483) [Perf] diffusion/registry: Import only the native pipeline a server serves
- [#59828](https://github.com/sgl-project/sglang/pull/59828) [Perf] diffusion: Fuse online FP8/MXFP8 QKV weights in Wan2.2 and harden MXFP8 bias/ignored_layers
- [#56061](https://github.com/sgl-project/sglang/pull/56061) [Perf] diffusion/magi2: Optimize the MAGI-2 Refiner on Hopper
- [#59724](https://github.com/sgl-project/sglang/pull/59724) [Refactor] diffusion: Group warmup and observability helpers
- [#59812](https://github.com/sgl-project/sglang/pull/59812) [Fix] kimi-k3: Use shared vision attention backend selection and auto support
- [#59895](https://github.com/sgl-project/sglang/pull/59895) [Perf] diffusion/sensenova: Write paired CFG projections directly into the output
- [#59827](https://github.com/sgl-project/sglang/pull/59827) [Perf] diffusion/zimage: Reuse refined captions during eager denoising
- [#59897](https://github.com/sgl-project/sglang/pull/59897) [Perf] diffusion/sensenova: Replay guided high quality request pairs
- [#57453](https://github.com/sgl-project/sglang/pull/57453) [Chore] rust: Upgrade Dynamo frontend crates
- [#59736](https://github.com/sgl-project/sglang/pull/59736) [Fix] disaggregation: Settle pending decode results before PD retraction
- [#59641](https://github.com/sgl-project/sglang/pull/59641) [Fix] scheduler: Preserve output history when resuming retracted requests
- [#59848](https://github.com/sgl-project/sglang/pull/59848) [Fix] scheduler: Restore getattr fallback for selectable think-end sequences
- [#55118](https://github.com/sgl-project/sglang/pull/55118) [Perf] [NVIDIA] attention: Load the SM120 FA4 relative bias with ldmatrix

#### 🐛 New Issues
- [#59843](https://github.com/sgl-project/sglang/issues/59843) [Bug] Server exits with code 0 after a scheduler crash when it runs as PID 1 💬1
- [#59832](https://github.com/sgl-project/sglang/issues/59832) [Bug] fa3 + fp8_e5m2 triton fallback misses split prefill/decode backends 💬1
- [#59982](https://github.com/sgl-project/sglang/issues/59982) [Performance] SM89 cuBLASLt disables Split-K for BF16 small-(M, N) GEMMs (2 <= M <= 16, M*N < 512), causing 5.5x slowdown on GDN in_proj_ba under speculative decoding
- [#59973](https://github.com/sgl-project/sglang/issues/59973) [Tracking] Mistral 5 (Flash & Nano) Hopper (SM90) Performance
- [#59950](https://github.com/sgl-project/sglang/issues/59950) [Bug] Qwen3-VL / Qwen3.5 / Qwen3.8 video: long videos still OOM in one ViT forward and whole-video pixel upload; frame groups not enabled for Qwen3.5; double resize at factor 28
- [#59937](https://github.com/sgl-project/sglang/issues/59937) [Bug] A later sampling mask can overwrite a retained output chunk on CPython 3.14
- [#59936](https://github.com/sgl-project/sglang/issues/59936) [Bug] rotary_embedding reads/writes out of bounds when rot_dim > head_size (host wrapper does not validate rot_dim <= head_size)
- [#59934](https://github.com/sgl-project/sglang/issues/59934) [Bug] A cancelled chunked prefill can evict a live waiter during a retract pause
- [#59911](https://github.com/sgl-project/sglang/issues/59911) [Bug] Zero-width stop_regex can match inside a hidden special token and delete visible output
- [#59908](https://github.com/sgl-project/sglang/issues/59908) [Bug] RotaryEmbedding crashes with RuntimeError or SIGFPE (0/0 integer division) on idle DP-Attention ranks under DpPaddingMode.SUM_LEN
- [#59847](https://github.com/sgl-project/sglang/issues/59847) [Bug] CPU tests fail on main after #59451: update_req_reasoning_tokens reads request_selectable_think_end_id_sequences without fallback
- [#59888](https://github.com/sgl-project/sglang/issues/59888) [Bug] `--speculative-adaptive` + `--speculative-use-rejection-sampling`: server crashes on the first sampled steps=0 round (`ValueError: Rejection sampling requires a target-vocab draft proposal distribution`)
- [#59884](https://github.com/sgl-project/sglang/issues/59884) Scheduler: a sibling refused with NO_TOKEN stays latched out after its leader publishes the shared prefix
- [#59872](https://github.com/sgl-project/sglang/issues/59872) [Roadmap] Engine Snapshot and Replay for SGLang
- [#59845](https://github.com/sgl-project/sglang/issues/59845) [Bug] Non-streaming /v1/messages forwards OpenAI error types (BadRequestError) instead of Anthropic error enum
- [#59838](https://github.com/sgl-project/sglang/issues/59838) [Perf] stop_regex window bound treats admitted atomic, possessive, and negated-class ops as unbounded
- [#59830](https://github.com/sgl-project/sglang/issues/59830) [Feature] Support Tencent HunyuanOCR
- [#59822](https://github.com/sgl-project/sglang/issues/59822) [Feature] DSpark: Reuse the paged SWA commit kernel across decode batch sizes
- [#59819](https://github.com/sgl-project/sglang/issues/59819) [Bug] DFLASH Domino inference refuses to start on Ascend NPU ("requires CUDA") and its prefix GRU has no NPU path

#### 🔒 Closed Issues
- [#45416](https://github.com/sgl-project/sglang/issues/45416) [RFC] pd: Prefill short requests on the decode worker that caches their prefix (PPD)
- [#41211](https://github.com/sgl-project/sglang/issues/41211) [Bug][MLX] return_logprob silently returns empty logprobs without --mlx-enable-sampling, so /v1/score answers 500
- [#35736](https://github.com/sgl-project/sglang/issues/35736) [Bug] DeepSeek-V4 leaks raw DSML when tool_choice="none"
- [#44445](https://github.com/sgl-project/sglang/issues/44445) [Report] DeepSeek-V4.1-Flash on 4x SM120 (83 GiB): 1M context + DSpark works on v0.5.21, setup notes and numbers
- [#41152](https://github.com/sgl-project/sglang/issues/41152) [Bug][AMD] aiter unified attention: Gemma 2/3 batched generations run away (Gemma 3 4B GSM8K 0.57 vs 0.83 on triton)
- [#45512](https://github.com/sgl-project/sglang/issues/45512) [Bug] A silent DP rank leaves /flush_cache waiting without a deadline and blocks subsequent flush calls
- [#45357](https://github.com/sgl-project/sglang/issues/45357) [Bug] PD prefill PP8 + HiCache cache mode hangs: PP0–PP3 blocked in the HiCache PP-sync drain
- [#45481](https://github.com/sgl-project/sglang/issues/45481) [Bug] Qwen3.5-35B-A3B TP1/PP2 + NEXTN produces different greedy tokens under concurrent arrivals with deterministic inference
- [#45622](https://github.com/sgl-project/sglang/issues/45622) [Bug] Context length is silently derived from model config when --context-length is unset (can silently truncate long inputs)
- [#45614](https://github.com/sgl-project/sglang/issues/45614) [Bug] DeepSeek-V4.1 + SGLANG_DEFAULT_THINKING=1: thinking block leaks into content when the request carries no reasoning_effort
- [#45563](https://github.com/sgl-project/sglang/issues/45563) [Bug] HiCache NIXL L3: under O_DIRECT the DSA indexer sidecar is never written, and the 0-byte objects are restored as hits, so restored prefixes get zero index-K (silent output change, EAGLE accept collapse)
- [#45547](https://github.com/sgl-project/sglang/issues/45547) [RFC] adapter hisparse to npu
- [#45515](https://github.com/sgl-project/sglang/issues/45515) [RFC][DSpark] Online latency correction for confidence-scheduled verification
- [#45527](https://github.com/sgl-project/sglang/issues/45527) [RFC] PD disaggregation: send the last KV chunk from later PP stages as soon as their forward finishes
- [#45517](https://github.com/sgl-project/sglang/issues/45517) [Bug] DSpark spec decode: FlashInfer softmax outputs q > 1.0, triggering unconditional rejection in the accept kernel
- [#45493](https://github.com/sgl-project/sglang/issues/45493) [RFC] Expose allocator-issued page generations to external linkers
- [#32300](https://github.com/sgl-project/sglang/issues/32300) [RFC] Add CI Infrastructure for the SGLang MLU Backend
- [#52878](https://github.com/sgl-project/sglang/issues/52878) [Bug] glm47 streaming emits duplicate JSON keys when a tool parameter is repeated
- [#59847](https://github.com/sgl-project/sglang/issues/59847) [Bug] CPU tests fail on main after #59451: update_req_reasoning_tokens reads request_selectable_think_end_id_sequences without fallback

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,010 · **Open issues:** 3,256 · **Last push:** 3h ago

On December 21, 2026, the llama.cpp project released several versions, including b13559, which introduced the Quark (QuarkForCausalLM) model, featuring a unique architecture combining local and global layers for enhanced performance. Additionally, b13558 focused on performance optimization for OpenCL on the Adreno 850, implementing int8 attention scores and shared score work. Merged pull requests included major improvements like the integration of a ggml toolchain manifest for Hexagon support and a simplification of MMVQ kernel launches in CUDA. Notably, new issues were raised, such as a CUDA-related out-of-memory bug when running --moe-cache-fit in combination with other flags, indicating potential areas needing attention.

#### 🚀 New Releases
- [b13559](https://github.com/ggml-org/llama.cpp/releases/tag/b13559) b13559
- [b13558](https://github.com/ggml-org/llama.cpp/releases/tag/b13558) b13558
- [b13557](https://github.com/ggml-org/llama.cpp/releases/tag/b13557) b13557
- [b13556](https://github.com/ggml-org/llama.cpp/releases/tag/b13556) b13556
- [b13555](https://github.com/ggml-org/llama.cpp/releases/tag/b13555) b13555
- [b13554](https://github.com/ggml-org/llama.cpp/releases/tag/b13554) b13554
- [b13552](https://github.com/ggml-org/llama.cpp/releases/tag/b13552) b13552
- [b13551](https://github.com/ggml-org/llama.cpp/releases/tag/b13551) b13551
- [b13550](https://github.com/ggml-org/llama.cpp/releases/tag/b13550) b13550
- [b13549](https://github.com/ggml-org/llama.cpp/releases/tag/b13549) b13549

#### ✅ Merged PRs
- [#34041](https://github.com/ggml-org/llama.cpp/pull/34041) model : add Quark (QuarkForCausalLM)
- [#35324](https://github.com/ggml-org/llama.cpp/pull/35324) opencl: perf optimization, int8 attention scores for head 512, shared score work at head 256 on Adreno 850
- [#30183](https://github.com/ggml-org/llama.cpp/pull/30183) opencl: gated delta net chunked prefill and recurrent-cache fusions, mamba2 ssm_scan row fold
- [#35298](https://github.com/ggml-org/llama.cpp/pull/35298) opencl : use 32-bit transpose when restoring Q4_0 bin-kernel weights
- [#30555](https://github.com/ggml-org/llama.cpp/pull/30555) opencl: treat Adreno 850 with an unparsed compiler version as E17
- [#30184](https://github.com/ggml-org/llama.cpp/pull/30184) opencl: fuse the residual add into the following rms_norm * w
- [#35159](https://github.com/ggml-org/llama.cpp/pull/35159) convert : support Relic-Y2K-20B-Chat
- [#34965](https://github.com/ggml-org/llama.cpp/pull/34965) hexagon: utilize a ggml toolchain manifest
- [#35307](https://github.com/ggml-org/llama.cpp/pull/35307) CUDA: MMQ re-quant iq2_s to q8_0 on load
- [#35142](https://github.com/ggml-org/llama.cpp/pull/35142) ggml-cuda : refactoring: simplify MMVQ kernel launches
- [#33441](https://github.com/ggml-org/llama.cpp/pull/33441) model : default GPT-NeoX to GELU_ERF and save/load hidden activation metadata
- [#34667](https://github.com/ggml-org/llama.cpp/pull/34667) CUDA: add __launch_bounds__ to rms_norm_f32
- [#35243](https://github.com/ggml-org/llama.cpp/pull/35243) CUDA: MMQ re-quant iq2_xs to q8_0 on load
- [#34784](https://github.com/ggml-org/llama.cpp/pull/34784) opencl: flash attention using on-chip global mem for Adreno
- [#35277](https://github.com/ggml-org/llama.cpp/pull/35277) opencl: flash-attention optimization, using co-operative matrix engine with int8 for attention score for Adreno 850
- [#35269](https://github.com/ggml-org/llama.cpp/pull/35269) opencl : fix unused ids_aligned warning when Adreno kernels are disabled
- [#35265](https://github.com/ggml-org/llama.cpp/pull/35265) opencl: fix the IM2COL BF16 issue and a few others in the current test-backend-ops for OpenCL
- [#35093](https://github.com/ggml-org/llama.cpp/pull/35093) metal: add TQ1_0 ternary matmul support
- [#34426](https://github.com/ggml-org/llama.cpp/pull/34426) metal : copy transposed sources in tiles
- [#35121](https://github.com/ggml-org/llama.cpp/pull/35121) metal: require contiguous inputs for CONV_TRANSPOSE_1D in supports_op
- [#35161](https://github.com/ggml-org/llama.cpp/pull/35161) opencl: speculative decoding verify path on X2 Elite and Adreno A8X
- [#35226](https://github.com/ggml-org/llama.cpp/pull/35226) llama : check draft devices for DFlash feature buffer access

#### 🐛 New Issues
- [#35343](https://github.com/ggml-org/llama.cpp/issues/35343) Misc. bug: Running --moe-cache-fit in combination with --mmproj causes cudaMalloc OOM in llama-server `bug-unconfirmed` 💬1
- [#35312](https://github.com/ggml-org/llama.cpp/issues/35312) Misc. bug: ggml_pad_ext_circular divides by zero when the source is empty along a padded dimension 💬1
- [#35313](https://github.com/ggml-org/llama.cpp/issues/35313) Misc. bug: CUDA pool2d_nchw_kernel_warp reads out of bounds when the padding is larger than the kernel on both axes 💬1
- [#35289](https://github.com/ggml-org/llama.cpp/issues/35289) Misc. bug: router mode failing to unload model with load-on-startup `bug-unconfirmed` 💬1
- [#35350](https://github.com/ggml-org/llama.cpp/issues/35350) server: `--spec-type draft-simple` on hybrid (Gated DeltaNet) targets saves a full recurrent-state checkpoint every draft cycle; with `-sm tensor` over RPC this makes speculative decoding 4-9x slower than no draft
- [#35349](https://github.com/ggml-org/llama.cpp/issues/35349) Feature Request: --process-title `enhancement`
- [#35347](https://github.com/ggml-org/llama.cpp/issues/35347) Misc. bug: ggml_get_rows_back reads past the gradient tensor when b has more elements than a has rows
- [#35341](https://github.com/ggml-org/llama.cpp/issues/35341) Eval bug: RISC-V SpacemiT K3: stack smashing in llama_context::decode on the A100/IME2 path (X100/IME1 fine) `bug-unconfirmed`
- [#35340](https://github.com/ggml-org/llama.cpp/issues/35340) Feature Request: Support Olmicro (AllenAI) `enhancement`
- [#35330](https://github.com/ggml-org/llama.cpp/issues/35330) Eval bug: Vulkan graph optimizer can move an independent node between ADD and RMS_NORM and break their fusion
- [#35329](https://github.com/ggml-org/llama.cpp/issues/35329) Misc. bug: Llama Chat: Auto-compaction silently skipped when autoCompactThreshold() returns null `bug-unconfirmed`
- [#35320](https://github.com/ggml-org/llama.cpp/issues/35320) Misc. bug: ggml-hexagon holds sleep_disable and HVX power votes indefinitely, blocking CDSP/CXSD/AOSD/DDR deep sleep collapse
- [#35311](https://github.com/ggml-org/llama.cpp/issues/35311) Eval bug: MUSA: host warp_size 128 vs device 32 — garbage output, 3.3x slow decode and MMVQ launch failures on MTT S4000 / mp_22 `bug-unconfirmed`
- [#35310](https://github.com/ggml-org/llama.cpp/issues/35310) Misc. bug: CUDA MUL_MAT aborts on sm_50 with GGML_ASSERT(convert_func != nullptr) for q4_K, q5_K, q6_K, nvfp4
- [#35305](https://github.com/ggml-org/llama.cpp/issues/35305) kv-offload: page-based KV makes SSD write endurance a non-issue (~35 yrs at 10 conv/day) — field report from a tested disk-backed KV engine
- [#35291](https://github.com/ggml-org/llama.cpp/issues/35291) speculative : ngram drafters are not counted in need_n_rs_seq(), partial accepts on delta-net models take the checkpoint + replay path
- [#35284](https://github.com/ggml-org/llama.cpp/issues/35284) Misc. bug: invalid device: SYCL2 `bug-unconfirmed`

#### 🔒 Closed Issues
- [#29811](https://github.com/ggml-org/llama.cpp/issues/29811) Eval bug: Assert at startup when running Qwen 3.8 flash with MTP
- [#27725](https://github.com/ggml-org/llama.cpp/issues/27725) Eval bug: Memory Leak Issue Report for llama.cpp
- [#28194](https://github.com/ggml-org/llama.cpp/issues/28194) Misc. bug: /slots restore yields no KV reuse on hybrid/recurrent and SWA models (context checkpoints are not persisted)
- [#28384](https://github.com/ggml-org/llama.cpp/issues/28384) Misc. bug: [SYCL] test-backend-ops failures CONV_2D, CPY, ROLL, FLASH_ATTN_EXT
- [#24345](https://github.com/ggml-org/llama.cpp/issues/24345) Feature: Improve Message Steering & Queuing features
- [#24348](https://github.com/ggml-org/llama.cpp/issues/24348) Feature: Improve Tool Permissions management & logic
- [#31388](https://github.com/ggml-org/llama.cpp/issues/31388) Misc. bug: gputop reports 2GB usage on second(SYCL1) and therd(SYCL2) card with --device SYCL0
- [#31466](https://github.com/ggml-org/llama.cpp/issues/31466) [SYCL] run Q4_0 prompt matmul in oneDNN without converting weights to f16
- [#33789](https://github.com/ggml-org/llama.cpp/issues/33789) [Bug]: Qwen4-35B-A3B crashes silently (exit code 1) on Windows when processing longer Chinese prompts (English prompts work fine)
- [#31601](https://github.com/ggml-org/llama.cpp/issues/31601) Misc. bug: Windows llama app cannot hide 'search models' results
- [#31640](https://github.com/ggml-org/llama.cpp/issues/31640) Misc. bug: WebUI: completed response cannot be recovered after replay session expires, resulting in a generic stream error
- [#34919](https://github.com/ggml-org/llama.cpp/issues/34919) Eval bug: HIP model load never finishes with --split-mode tensor since #33482 (staged uploads)
- [#31456](https://github.com/ggml-org/llama.cpp/issues/31456) gptneox: FFN uses tanh GELU (LLM_FFN_GELU) but GPT-NeoX/Pythia are trained with exact erf GELU
- [#31393](https://github.com/ggml-org/llama.cpp/issues/31393) Research: ggml-cuda shared-memory failure with Vulkan acceleration structures
- [#31739](https://github.com/ggml-org/llama.cpp/issues/31739) Eval bug: new Better UD 3.1 quants support on vulkan backend in AMD strix halo gfx1151
- [#35260](https://github.com/ggml-org/llama.cpp/issues/35260) Misc. bug: DFlash-2 draft acceptance drops from ~1.00 to ~0.30 once the prompt exceeds the draft's 2048-token sliding window (Muse Glimmer 1.5)
- [#35211](https://github.com/ggml-org/llama.cpp/issues/35211) Misc. bug: muse glimmer thinking also when reasoning is off
- [#31710](https://github.com/ggml-org/llama.cpp/issues/31710) Feature Request: Either GPU alone produces perfect output. The corruption appears only when layers are split across both.
- [#31713](https://github.com/ggml-org/llama.cpp/issues/31713) [ggml-cpu] AVX-512BW _1x8/_1x4/_1x3/_1x2 multi-column kernels, BMI2+SWAR IQ2_XXS sign unpacker & SwiGLU-H2 quantization for 284B DeepSeek-V4-Flash in 57.61 GiB RAM (+77.1% pp)
- [#31777](https://github.com/ggml-org/llama.cpp/issues/31777) Eval bug: [Vulkan] Windows VIDEO_TDR_FAILURE (0x116) during Intel Arc multi-GPU inference; reduced micro-batch size avoids crash
- [#31792](https://github.com/ggml-org/llama.cpp/issues/31792) Feature Request: Video with audio support
- [#31796](https://github.com/ggml-org/llama.cpp/issues/31796) Qwen2.5-Omni audio: clips are padded to 30 s and the encoder does not use 2 s windows
- [#31825](https://github.com/ggml-org/llama.cpp/issues/31825) Feature Request: improve large MoE model loading time when using offloading
- [#35248](https://github.com/ggml-org/llama.cpp/issues/35248) Misc. bug: reasoning_budget_tokens + custom grammar on a thinking model samples from an all -INF distribution (HTTP 500 "Unexpected empty grammar stack")
- [#35305](https://github.com/ggml-org/llama.cpp/issues/35305) kv-offload: page-based KV makes SSD write endurance a non-issue (~35 yrs at 10 conv/day) — field report from a tested disk-backed KV engine
- [#34925](https://github.com/ggml-org/llama.cpp/issues/34925) Misc. bug: Metal aborts on non-contiguous CONV_TRANSPOSE_1D tensors

### Ollama (`ollama/ollama`)

**Stars:** 190,880 · **Open issues:** 5,285 · **Last push:** <1h ago

On December 21, 2026, there were no new releases or merged PRs for Ollama, indicating a day of routine maintenance. However, several notable new issues were raised, including a feature request for native text-to-image support via an integrated sdcpp backend (#20717), which aims to enhance the platform's capabilities. Users also reported concerns regarding blob and manifest writes lacking fsync before renaming, potentially leading to issues with 0-byte files after power loss (#20704). Additionally, there's a bug noted where audio transcription adds unnecessary spaces before punctuation at clip boundaries (#20721), and problems with embedding normalization returning zeros due to overflow (#20719). Lastly, a reported failure of image requests on RTX 4090 systems involving muse-glimmer-1.5 highlights ongoing compatibility issues and user frustrations (#20712).

#### 🐛 New Issues
- [#20717](https://github.com/ollama/ollama/issues/20717) Feature request: Native text-to-image support via an integrated sdcpp backend (mirroring the llamacpp design) `feature request` 💬2
- [#20704](https://github.com/ollama/ollama/issues/20704) Blob and manifest writes lack fsync before rename, leaving 0-byte files after power loss that break delete and GC `bug` 💬1
- [#20721](https://github.com/ollama/ollama/issues/20721) Audio transcription adds a space before punctuation at clip boundaries
- [#20719](https://github.com/ollama/ollama/issues/20719) Embedding normalization silently returns zeros when finite values overflow the float32 sum
- [#20715](https://github.com/ollama/ollama/issues/20715) Windows installer launches Ollama after silent updates (missing skipifsilent in app/ollama.iss)
- [#20712](https://github.com/ollama/ollama/issues/20712) muse-glimmer-1.5 image requests fail with HTTP 500 or token repetition on RTX 4090 (Windows 11, Ollama 0.40.25) `bug`

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,402 · **Open issues:** 6,427 · **Last push:** <1h ago

On December 21, 2026, LiteLLM did not release any new versions, but several critical fixes were merged. Notable updates included improvements to billing practices, such as ensuring Claude Code's billing headers remain consistent across various platforms and adjusting costs for speech data based on catalog prices. The updates also addressed specific issues in the router and guardrails, optimizing fallback recovery and ensuring accurate charge reporting for Anthropic batch advisors. Among the new issues reported, a significant bug was identified regarding `/model_group/info`, which fails to recognize custom LLM providers when the base model is unprefixed, raising concerns about potential discrepancies in model management.

#### ✅ Merged PRs
- [#59898](https://github.com/BerriAI/litellm/pull/59898) fix(auth): route groups never grant a fine-tuning job read by provider id in the Rust route checks
- [#59893](https://github.com/BerriAI/litellm/pull/59893) fix(mcp): sign tools/list when a policy scoped to one MCP tool enables the JWT signer
- [#59892](https://github.com/BerriAI/litellm/pull/59892) fix(databricks): stop replaying assistant reasoning to Grok endpoints
- [#59894](https://github.com/BerriAI/litellm/pull/59894) fix(ui): show the user's own budget on the Usage spend card again
- [#59661](https://github.com/BerriAI/litellm/pull/59661) fix(router): let a set cache read rate stand in for its threshold and batch variants
- [#59662](https://github.com/BerriAI/litellm/pull/59662) fix(databricks): keep the text message item next to the image items
- [#59882](https://github.com/BerriAI/litellm/pull/59882) fix(guardrails): keep folded stream scans billable when the request fails
- [#59389](https://github.com/BerriAI/litellm/pull/59389) fix(azure_storage): fetch service principal tokens off the event loop
- [#59659](https://github.com/BerriAI/litellm/pull/59659) fix(cost): bill Anthropic batch advisors at their own rates with base_model
- [#60022](https://github.com/BerriAI/litellm/pull/60022) fix(anthropic): keep Claude Code's billing header block for Bedrock application inference profiles and Claude Platform on AWS chat
- [#59830](https://github.com/BerriAI/litellm/pull/59830) fix(cost): bill speech at the catalog price when a deployment whose id is the model name sets only a per-second price
- [#59384](https://github.com/BerriAI/litellm/pull/59384) fix(cost): bill request prices even when they equal the deployment's rates
- [#59881](https://github.com/BerriAI/litellm/pull/59881) fix(proxy): serve a user_config request whose deployment has a negative or non-finite weight, rpm, or tpm
- [#59382](https://github.com/BerriAI/litellm/pull/59382) fix(cost): show the served-model charge on faked Azure Responses streams
- [#59896](https://github.com/BerriAI/litellm/pull/59896) fix(shadow_eval): keep the client service tier out of the /v1/messages shadow replay
- [#59655](https://github.com/BerriAI/litellm/pull/59655) fix(http_handler): leave the session out of the cache key when aiohttp is off
- [#59385](https://github.com/BerriAI/litellm/pull/59385) fix(google_genai): restore LiteLLM headers on bridged Gemini streams
- [#59901](https://github.com/BerriAI/litellm/pull/59901) fix(anthropic): keep Claude Code's billing header block on Vertex AI, Azure and Bedrock
- [#60110](https://github.com/BerriAI/litellm/pull/60110) fix(guardrails): keep Claude Code's billing header and each system block in place on /v1/messages (lts/1.108.x)
- [#60113](https://github.com/BerriAI/litellm/pull/60113) fix(proxy): keep key and team spend_logs_metadata on router pass-through Spend Logs
- [#60111](https://github.com/BerriAI/litellm/pull/60111) fix(anthropic): report a missing saved credential on /v1/messages to failure callbacks and Spend Logs
- [#60112](https://github.com/BerriAI/litellm/pull/60112) fix(guardrails): scan a Claude Code billing header whose counter is longer than 6 digits
- [#59824](https://github.com/BerriAI/litellm/pull/59824) fix(anthropic): return thinking binding-mismatch 400s instead of stripping and retrying
- [#55336](https://github.com/BerriAI/litellm/pull/55336) fix(guardrails): keep Claude Code's billing header and each system block in place on /v1/messages
- [#60062](https://github.com/BerriAI/litellm/pull/60062) fix(ui): show input per-second cost in the Models table and model Pricing card
- [#60064](https://github.com/BerriAI/litellm/pull/60064) fix(realtime): answer 400 when a transcription session names no usable model
- [#57962](https://github.com/BerriAI/litellm/pull/57962) feat(decisions): add Articul8 Bivia provider (dec-1)
- [#60059](https://github.com/BerriAI/litellm/pull/60059) fix(router): keep /model_group/info and chat serving when a deployment's model_info mode is not a string
- [#60050](https://github.com/BerriAI/litellm/pull/60050) feat(proxy): share beta agent memory through existing agent grants
- [#60049](https://github.com/BerriAI/litellm/pull/60049) fix(artifacts): show why comment actions fail in the reader
- [#59860](https://github.com/BerriAI/litellm/pull/59860) feat(proxy): search memory by content and add native MCP tools
- [#59788](https://github.com/BerriAI/litellm/pull/59788) fix(messages): honor supports_adaptive_thinking on native /v1/messages passthrough deployments

#### 🐛 New Issues
- [#60121](https://github.com/BerriAI/litellm/issues/60121) [Bug]: /model_group/info, /v1/models, and /model/info ignore custom_llm_provider when model_info.base_model is unprefixed `llm translation` 💬1
- [#60055](https://github.com/BerriAI/litellm/issues/60055) [Bug]: Uvicorn running on http://0.0.0.0:4000 `bug` `llm translation` `priority:p3` `domain:platform` 💬1
- [#60039](https://github.com/BerriAI/litellm/issues/60039) [Bug]: Anthropic batch pass-through cost is always $0 on pip installs: the wheel has no litellm/enterprise, so the managed_files hook is never registered `bug` `llm translation` `priority:p2` `domain:spend-budgets` 💬1
- [#60124](https://github.com/BerriAI/litellm/issues/60124) [Feature]: let LITELLM_MODEL_COST_MAP_URL load a local file (file://) for air-gapped proxies
- [#60116](https://github.com/BerriAI/litellm/issues/60116) [Bug]: MCP gateway tool calls still raise false llm_requests_hanging alerts after #54493 (synthetic MCP data has no litellm_call_id) `llm translation`
- [#60095](https://github.com/BerriAI/litellm/issues/60095) fix(router): guardrail block on a retry does not end retries (statusless guardrail interventions are retried) `bug` `domain:routing` `priority:p2`
- [#60097](https://github.com/BerriAI/litellm/issues/60097) [Bug]: lite claude --subscription never refreshes Claude Code's gateway model list `llm translation` `claude code` `domain:llm-translation` `priority:p2`
- [#60098](https://github.com/BerriAI/litellm/issues/60098) fix(router): model rate-limit check hardcodes num_retries=0 and blocks failover to healthy sibling `bug` `domain:routing` `priority:p2`
- [#60100](https://github.com/BerriAI/litellm/issues/60100) fix(router): Anthropic stream ignores context_window_fallback when num_retries=0 `bug` `llm translation` `domain:routing` `priority:p2`
- [#60103](https://github.com/BerriAI/litellm/issues/60103) fix(router): per-request provider-prefixed fallback keys never match bare model groups `bug` `llm translation` `domain:routing` `priority:p2`
- [#60105](https://github.com/BerriAI/litellm/issues/60105) fix(router): stream fallback recovery forgets attempted targets and ping-pongs until max_fallbacks `bug` `domain:routing` `priority:p2`
- [#60108](https://github.com/BerriAI/litellm/issues/60108) [Bug]: /v1/messages: one rejected thinking block silently wipes ALL prior thinking and disables `thinking` (also on invalid signatures; no way to turn it off) `llm translation` `claude code` `domain:llm-translation` `provider:anthropic`

#### 🔒 Closed Issues
- [#30512](https://github.com/BerriAI/litellm/issues/30512) [Feature]: Dynamically load Presidio supported entities from analyzer /supportedentities
- [#60024](https://github.com/BerriAI/litellm/issues/60024) [Bug]: Models table 'Costs' column ignores input_cost_per_second (shows '-' for duration-billed models)
- [#52053](https://github.com/BerriAI/litellm/issues/52053) [Bug]: /v1/messages strip-and-retry on thinking-binding 400 traps Claude Fable 5.2 / Mythos 5.2 conversations in a permanent 400 loop

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,802 · **Open issues:** 947 · **Last push:** <1h ago

On December 21, 2026, there were no new releases for Unsloth, but several important pull requests were merged, enhancing functionality and addressing performance issues. Notable changes included the merging of PR #24731, which optimizes CPU-based operations for NVFP4 weights, resulting in a 22-28% improvement in prefill speed, and PR #24728, which checks the efficiency of real agent replies and Claude prompt cache usage in continuous integration. Among new issues, #24671 highlighted a significant bug where the GGML_CUDA_KEEPALIVE setting caused a 3-4× decode regression with MTP speculative decoding on Windows, which is being prioritized for resolution. Overall, it was a busy day focused on performance enhancements and addressing critical bugs.

#### ✅ Merged PRs
- [#24721](https://github.com/unslothai/unsloth/pull/24721) Protect single-slot prompt reuse and let interactive chats pass queued titles
- [#24715](https://github.com/unslothai/unsloth/pull/24715) Add unsloth start doctor and report the active GGUF context budget
- [#24728](https://github.com/unslothai/unsloth/pull/24728) Check real agent replies, execution, resume and Claude prompt cache usage in CI
- [#24716](https://github.com/unslothai/unsloth/pull/24716) Keep corrections and pending work across checkpoints and expose opt-in chat compaction
- [#23985](https://github.com/unslothai/unsloth/pull/23985) Studio: keep model reasoning across tool calls in `unsloth start antigravity`
- [#24735](https://github.com/unslothai/unsloth/pull/24735) Studio: turn the Windows CUDA keep-alive on by default only for GeForce cards
- [#24733](https://github.com/unslothai/unsloth/pull/24733) Studio: in-graph MoE cache lookup for mmap-loaded experts on CUDA, NemoChonk and Qwen4 (+9-23% decode)
- [#24731](https://github.com/unslothai/unsloth/pull/24731) Studio: turn on the 4-row CPU FP4 dot for NVFP4 weights the CPU runs (GGML_CPU_FP4_ROWS4=2, +22-28% CPU prefill)
- [#24725](https://github.com/unslothai/unsloth/pull/24725) Keep the original task and completed work across Studio reasoning cutoffs
- [#24729](https://github.com/unslothai/unsloth/pull/24729) Studio: a LoRA that leaves the embedding tables alone keeps the Metal lazy-embedding discount
- [#24730](https://github.com/unslothai/unsloth/pull/24730) Studio: reject ambiguous overlapping edits and show nearby matches
- [#24727](https://github.com/unslothai/unsloth/pull/24727) Studio: turn on the few-row MMQ multi launch for Muse Glimmer with DFlash2 on one CUDA GPU (+3.4-3.6% decode)
- [#24714](https://github.com/unslothai/unsloth/pull/24714) Studio: size the shared-KV Gemma 4 MTP draft at one row per slot (+10-16% decode on 16 GB)
- [#24724](https://github.com/unslothai/unsloth/pull/24724) Studio: on 16 GB Windows CUDA, NemoChonk trades MTP for the expert cache (2.2-2.6x decode, +20% context)
- [#24709](https://github.com/unslothai/unsloth/pull/24709) Studio: resume saved reasoning checkpoints and preserve completed tool results
- [#24710](https://github.com/unslothai/unsloth/pull/24710) Studio: set GGML_CUDA_FA_Q8_INLINE on Gemma-4 Q8_0 KV MTP single-slot CUDA plans
- [#24713](https://github.com/unslothai/unsloth/pull/24713) Studio: preserve long edits, finished background results and small-window memory
- [#24708](https://github.com/unslothai/unsloth/pull/24708) Studio: use a smaller mmproj quant on the GPU before the CPU projector
- [#24707](https://github.com/unslothai/unsloth/pull/24707) Fit DeepSeek compaction to the served window and support local workers in three more clients
- [#24706](https://github.com/unslothai/unsloth/pull/24706) Simplify agent launch settings, Claude history and provider tests
- [#24704](https://github.com/unslothai/unsloth/pull/24704) Studio: resume the final-pass JSON scan after leading scalar fields
- [#24703](https://github.com/unslothai/unsloth/pull/24703) Studio: skip the per-token rescan for visible DeepSeek and Granite tool output tags
- [#24696](https://github.com/unslothai/unsloth/pull/24696) Studio: turn on the measured r14.2 pin opt-ins (grammar index + tiles, Gemma FA serial KV, CPU MMID wide)
- [#24697](https://github.com/unslothai/unsloth/pull/24697) Studio: register the remaining native library markers so each library is read once per load
- [#24693](https://github.com/unslothai/unsloth/pull/24693) Studio: drop the cache-blocking Auto MTP drafter for gemma-4 on Windows CUDA too
- [#24694](https://github.com/unslothai/unsloth/pull/24694) Studio: cap the automatic GGUF --threads by a cgroup v1 CPU quota
- [#24687](https://github.com/unslothai/unsloth/pull/24687) Studio: group Qwen4 mmap expert-cache prompts at -b 3072 like the pinned plan
- [#24689](https://github.com/unslothai/unsloth/pull/24689) Studio: turn on the Qwen4 HIP prompt fusion on chat-only (no ROCm torch) installs
- [#24688](https://github.com/unslothai/unsloth/pull/24688) Studio: scan only promotable tool names for GGUF stream display holds
- [#16963](https://github.com/unslothai/unsloth/pull/16963) Studio: add an experimental Claude Agent connection
- [#24686](https://github.com/unslothai/unsloth/pull/24686) Studio: share the NemoChonk MTP drafter's compute buffers on 32 GB CUDA cards
- [#24684](https://github.com/unslothai/unsloth/pull/24684) Studio: keep the vision attempt's llama.cpp env on the text-only mmproj retry
- [#24678](https://github.com/unslothai/unsloth/pull/24678) Studio: set the NemoChonk MoE prefetch on the normal launch, not only the text-only retry
- [#24661](https://github.com/unslothai/unsloth/pull/24661) Studio: gate streamed call: checks on tool names to avoid per-token full strips
- [#23588](https://github.com/unslothai/unsloth/pull/23588) Studio: connect Claude Desktop from Settings > Agents and `unsloth start claude --app`
- [#24664](https://github.com/unslothai/unsloth/pull/24664) Fix small-context Pi launches, stale Hermes limits and Codex app-server stdio
- [#24665](https://github.com/unslothai/unsloth/pull/24665) Honor context limits and compaction settings for ChatGPT subscription chats
- [#24672](https://github.com/unslothai/unsloth/pull/24672) Studio: pause the Windows CUDA keep-alive during prompts on builds that support it
- [#24669](https://github.com/unslothai/unsloth/pull/24669) Studio: recover the answer when a completed tool fills the GGUF window
- [#24666](https://github.com/unslothai/unsloth/pull/24666) Studio: turn on the shipped NemoChonk MoE prefetch for single-GPU CUDA MoE-cache launches
- [#24667](https://github.com/unslothai/unsloth/pull/24667) Studio: fuse the Qwen4 prompt hyper-connection on ROCm gfx1201 and gfx1151
- [#24662](https://github.com/unslothai/unsloth/pull/24662) Studio: resume interrupted GGUF work and carry completed tool results across compaction
- [#24559](https://github.com/unslothai/unsloth/pull/24559) fix(studio): preserve non-leading system messages on GGUF chat completions (#24554)
- [#20507](https://github.com/unslothai/unsloth/pull/20507) Studio: keep the newest tool exchanges and the plan through chat compaction
- [#24656](https://github.com/unslothai/unsloth/pull/24656) Studio: batch 3072 for Qwen4 Q4 expert-cache prompts at -ub 1536
- [#23900](https://github.com/unslothai/unsloth/pull/23900) Studio: nudge a connected model whose turn ends in reasoning alone
- [#24635](https://github.com/unslothai/unsloth/pull/24635) Set Studio auto-compaction per chat and model and apply the prompt threshold once
- [#24658](https://github.com/unslothai/unsloth/pull/24658) Studio: raise the resident MoE ubatch for Gemma-4 on RTX Spark by default, opt-in elsewhere
- [#24657](https://github.com/unslothai/unsloth/pull/24657) Studio: turn on the DeepSeek-V4.1-Flash-1214 BOS-sink guard when the llama.cpp build has it
- [#24653](https://github.com/unslothai/unsloth/pull/24653) Studio: plan Windows HIP on AMD APUs to the WDDM shared-memory residency ceiling
- [#24654](https://github.com/unslothai/unsloth/pull/24654) Studio: price Inkling 2's Vulkan chunk copies so ub 1024 at 1M is not picked
- [#24655](https://github.com/unslothai/unsloth/pull/24655) Studio: drop the Editor preview button from the narrow chat header
- [#24647](https://github.com/unslothai/unsloth/pull/24647) Studio: keep the MTP reserve under the expert cache on Windows ROCm
- [#24650](https://github.com/unslothai/unsloth/pull/24650) Studio: use the Unsloth chevron, on the right, for every disclosure
- [#24648](https://github.com/unslothai/unsloth/pull/24648) Studio: tell the user when a spilled MoE load falls back to the slower plan for RAM
- [#24649](https://github.com/unslothai/unsloth/pull/24649) Studio: larger model default sections, and a rounder Chat menu list
- [#24646](https://github.com/unslothai/unsloth/pull/24646) Docker: mint sshd host keys when the platform starts sshd itself (Vast.ai)
- [#24643](https://github.com/unslothai/unsloth/pull/24643) Studio: add a More submenu to the sidebar chat menu
- [#24590](https://github.com/unslothai/unsloth/pull/24590) Studio: accept media in the chat RAG files panel
- [#24640](https://github.com/unslothai/unsloth/pull/24640) Studio: keep the ROCm input-batch pins on chat-only installs without ROCm torch
- [#24638](https://github.com/unslothai/unsloth/pull/24638) Studio: NemoChonk typed-context cache test follows the spec-off Auto plan from main
- [#24636](https://github.com/unslothai/unsloth/pull/24636) Studio: launch the spec-off plan when Auto drops the NemoChonk MTP drafter for the expert cache
- [#24630](https://github.com/unslothai/unsloth/pull/24630) Studio: one progress bar for a native sd.cpp image batch
- [#24631](https://github.com/unslothai/unsloth/pull/24631) Studio: load NemoChonk on the RTX Spark by paging a commit-bound spill from the file
- [#24594](https://github.com/unslothai/unsloth/pull/24594) Studio: try native file paste when WebKitGTK hides file URIs
- [#24633](https://github.com/unslothai/unsloth/pull/24633) Studio: price pinned experts against real RAM and page them from the file when they do not fit
- [#24627](https://github.com/unslothai/unsloth/pull/24627) Installers: use Studio's pinned uv when the uv on PATH rejects wheel script names (uv 0.14)
- [#24628](https://github.com/unslothai/unsloth/pull/24628) Docker: give each transformers sidecar its matching kernels release and pin vLLM exactly
- [#24629](https://github.com/unslothai/unsloth/pull/24629) Studio: custom icons for connected apps, and a Check connection icon button
- [#24624](https://github.com/unslothai/unsloth/pull/24624) Studio: run the native MXC PowerShell and Win32k tests against what the PC really has
- [#24625](https://github.com/unslothai/unsloth/pull/24625) Docker: pin uv exactly and classify --tls-ca-store so image publishing works again
- [#24622](https://github.com/unslothai/unsloth/pull/24622) Studio: do not set GGML_CUDA_ENABLE_UNIFIED_MEMORY by default for Linux ROCm APUs
- [#24616](https://github.com/unslothai/unsloth/pull/24616) Studio: stop the holiday decorations costing extra frames and canvas uploads
- [#24620](https://github.com/unslothai/unsloth/pull/24620) Side chat: a full second chat in the side panel
- [#24569](https://github.com/unslothai/unsloth/pull/24569) Studio: model picker settings, custom connection icons and avatar shapes
- [#24613](https://github.com/unslothai/unsloth/pull/24613) Studio: route every binary scanner and probe through binary_scan (one read per library per load, probe outputs cached per binary version)

#### 🐛 New Issues
- [#24671](https://github.com/unslothai/unsloth/issues/24671) [Bug] GGML_CUDA_KEEPALIVE=1 (Studio Windows single-GPU default) causes a 3–4× decode regression with MTP speculative decoding `feature request` `bug` 💬2
- [#24699](https://github.com/unslothai/unsloth/issues/24699) [Feature] Celsius readout in monitor window `feature request` 💬2
- [#24619](https://github.com/unslothai/unsloth/issues/24619) ROCm (R9700 / gfx1201): "non-finite logits" with Qwen4-35B-A3B, with and without speculative decoding 💬2
- [#24626](https://github.com/unslothai/unsloth/issues/24626) [Bug] Unsloth Desktop compacting way too early `feature request` `bug` 💬2
- [#24685](https://github.com/unslothai/unsloth/issues/24685) [Bug] Metal memory estimator overestimates memory by ~11.52 GB when attaching a 22 MB LoRA to Qwen4-35B-A3B `feature request` `bug` 💬1
- [#24676](https://github.com/unslothai/unsloth/issues/24676) [Feature] Chat image generation custom models `feature request` 💬1
- [#24632](https://github.com/unslothai/unsloth/issues/24632) studio: set_download_speed_limit_mbps(False) silently clears the limit instead of raising ValueError 💬1
- [#24692](https://github.com/unslothai/unsloth/issues/24692) [Bug] Windows block_swap double-counts host buffers when pagefile exists (_host_swaps=True) and uncapped 15% _host_reserve causes unnecessary disk spill & pageable copies on 96GB RAM `feature request` `bug` 💬1
- [#24691](https://github.com/unslothai/unsloth/issues/24691) [Bug] Layer-major gradient accumulation is silently disabled on SFTTrainer because _INSTANCE_OK misses _save_optimizer_and_scheduler `feature request` `bug` 💬1
- [#24690](https://github.com/unslothai/unsloth/issues/24690) [Bug] train_on_responses_only(..., response_part="</think>") misclassifies real </think> as a forged marker on Qwen4 and drops 100% of thinking rows `feature request` `bug` 💬1
- [#24621](https://github.com/unslothai/unsloth/issues/24621) [Feature] Used tool: view_image - Have it scale Images in chat `feature request` 💬1
- [#24637](https://github.com/unslothai/unsloth/issues/24637) [Bug] Windows + AMD: Qwen4-35B-A3B runs at 54–57 tok/s with the default --fit-target 512 (~75 tok/s with 992) `feature request` `bug` 💬1
- [#24674](https://github.com/unslothai/unsloth/issues/24674) [Bug] LFM3-Audio-2B (MLX 4-bit) not listed in Audio page; TTS in chat inconsistent `feature request` `bug`
- [#24651](https://github.com/unslothai/unsloth/issues/24651) [Bug] Desktop AppImage (0.1.939-beta): WebKitWebProcess SIGTRAP crash-loop on Arch/CachyOS after loading a model when libayatana-appindicator is missing `feature request` `bug`
- [#24705](https://github.com/unslothai/unsloth/issues/24705) [Feature] Toggle to switch from Mbit/s to MB/s `feature request`
- [#24711](https://github.com/unslothai/unsloth/issues/24711) [Bug] Studio Remote Access: misleading shutdown errors, missing browser retries and intermittent empty conversation lists `feature request` `bug`
- [#24663](https://github.com/unslothai/unsloth/issues/24663) # [Bug] llama-server crashes with GGML_ASSERT(bcj.nodes[i]) in ggml-backend-meta.cpp:2291 during vision (mtmd) image decode after context-checkpoint rollback under 2-GPU tensor split (ROCm gfx1100) `feature request` `bug`
- [#24673](https://github.com/unslothai/unsloth/issues/24673) [Feature] Support date and time variables in scheduled task chat titles `feature request`
- [#24639](https://github.com/unslothai/unsloth/issues/24639) [Feature] Support LatentSync `feature request`

#### 🔒 Closed Issues
- [#24699](https://github.com/unslothai/unsloth/issues/24699) [Feature] Celsius readout in monitor window
- [#24546](https://github.com/unslothai/unsloth/issues/24546) [Bug] install.sh: AMD ROCm PyTorch install fails with uv 0.14.0 (Invalid entry point name "amdclang++" in rocm-sdk-core)
- [#24172](https://github.com/unslothai/unsloth/issues/24172) [Bug] Windows + AMD: Qwen4-35B-A3B runs at 13–34 tok/s because Unsloth Desktop never locks the experts in RAM (~79 tok/s when locked)
- [#24615](https://github.com/unslothai/unsloth/issues/24615) [Feature] Add the option of a custom invisible greeting prompt
- [#24632](https://github.com/unslothai/unsloth/issues/24632) studio: set_download_speed_limit_mbps(False) silently clears the limit instead of raising ValueError
- [#24544](https://github.com/unslothai/unsloth/issues/24544) [Bug] `diffusion_sd_controls.py` `slerp` checks only scalar `dot.mean() > 0.9995` before unclamped `torch.acos(dot)` and `/ sin(omega)`, producing `NaN` pixels on identical/collinear columns

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,262 · **Open issues:** 444 · **Last push:** 2h ago

On December 21, 2026, AIBrix did not release any new versions, but several noteworthy developments occurred. Key merged pull requests included the addition of a Phase 0 performance baseline Grafana dashboard and Prometheus recording rules (PR #3909), and the implementation of support for per-model engine environment variables in ModelClaim (PR #3496). Additionally, several bugs were addressed, such as the fixes for the KV cache and S3FIFO links in the documentation (PR #3941) and ensuring non-finite decode gauges are treated as missing in PD decode scoring (PR #3316). Among the newly reported issues, the recurring problem of the bundled vLLM ServiceMonitor being unable to scrape the autoscaling sample (issues #3951 and #3950) stands out as particularly significant.

#### ✅ Merged PRs
- [#3955](https://github.com/vllm-project/aibrix/pull/3955) [Docs] Point the TensorRT-LLM openai_protocol reference at the new package directory
- [#3927](https://github.com/vllm-project/aibrix/pull/3927) [Bug] Export vLLM HTTP requests as a pod-wide counter
- [#3909](https://github.com/vllm-project/aibrix/pull/3909) [Feat] Add Phase 0 performance baseline Grafana dashboard and Prometheus recording rules
- [#3953](https://github.com/vllm-project/aibrix/pull/3953) [Docs] Add vLLM-Omni diffusion disaggregation example with StormService
- [#3653](https://github.com/vllm-project/aibrix/pull/3653) [Bug] Publish engine counter snapshots atomically for pod scrapes
- [#3941](https://github.com/vllm-project/aibrix/pull/3941) [Docs] Fix dead KV cache and S3FIFO links and broken SGLang disaggregation README text
- [#3316](https://github.com/vllm-project/aibrix/pull/3316) [Bug] Treat non-finite decode gauges as missing in PD decode scoring
- [#3496](https://github.com/vllm-project/aibrix/pull/3496) [Feat][API] Support per-model engine environment variables in ModelClaim

#### 🐛 New Issues
- [#3951](https://github.com/vllm-project/aibrix/issues/3951) [Bug] The bundled vLLM ServiceMonitor cannot scrape the autoscaling sample `kind/bug` `area/website` `bug` `triage` 💬2
- [#3950](https://github.com/vllm-project/aibrix/issues/3950) [Bug] The bundled vLLM ServiceMonitor cannot scrape the autoscaling sample `kind/bug` `area/website` 💬1
- [#3949](https://github.com/vllm-project/aibrix/issues/3949) [Bug] Autoscaling deployment sample uses --model instead of a positional model argument with vllm serve `kind/bug` `bug` `triage` 💬1
- [#3948](https://github.com/vllm-project/aibrix/issues/3948) [Bug] KV cache L2: engines on different model revisions or KV dtypes share one store and load each other's KV `kind/bug` `area/kv-cache` `bug` `triage` 💬1
- [#3942](https://github.com/vllm-project/aibrix/issues/3942) [Feat] Support explicit tolerations for ModelWarmup Jobs `kind/feature` `area/orchestration`
- [#3943](https://github.com/vllm-project/aibrix/issues/3943) [Feat] Pause and resume ModelWarmup without interrupting existing Jobs `kind/feature` `area/orchestration`

#### 🔒 Closed Issues
- [#3950](https://github.com/vllm-project/aibrix/issues/3950) [Bug] The bundled vLLM ServiceMonitor cannot scrape the autoscaling sample

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,806 · **Open issues:** 818 · **Last push:** <1h ago

On December 21, 2026, there were no new releases for Semantic Router, but several important developments occurred. Notably, PR #9459 introduced a feature that recognizes sessions, subagents, and turns from various frameworks, including OpenCode 2.x and DeepSeek Harness. Additionally, PR #9457 addressed a critical bug by ensuring that requests to a model without an available backend receive a 503 model_not_ready response. Among the new issues, #9455 highlighted a bug where rejected prompts after masking still counted against the model's rate limit, which may impact user experience. Overall, the day consisted mainly of routine maintenance with a focus on improving functionality and bug resolutions.

#### ✅ Merged PRs
- [#9459](https://github.com/vllm-project/semantic-router/pull/9459) [Feature] Recognize the sessions, subagents and own turns of OpenCode 2.x, OpenClaw 2026.12, Antigravity 1.6, DeepSeek Harness and Pi, from recordings of all seven harnesses
- [#9457](https://github.com/vllm-project/semantic-router/pull/9457) [Bug] Answer a request to a model with no backend yet with 503 model_not_ready
- [#9179](https://github.com/vllm-project/semantic-router/pull/9179) [Bug] Update certifi and setuptools across runtime, provider mocks and training
- [#9445](https://github.com/vllm-project/semantic-router/pull/9445) [Bug] Read the session memos another Router changes or drops from the shared store
- [#9441](https://github.com/vllm-project/semantic-router/pull/9441) [Bug] Price an effort change on a Claude Messages model as a cache rewrite
- [#9439](https://github.com/vllm-project/semantic-router/pull/9439) [Bug] Read a session's latest routing memory on every Router replica

#### 🐛 New Issues
- [#9455](https://github.com/vllm-project/semantic-router/issues/9455) [Bug] A prompt rejected after masking still counts against the model's rate limit `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#9416](https://github.com/vllm-project/semantic-router/issues/9416) [Bug] The response guard note repeats in every text block and misplaces the answer's citations `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#9436](https://github.com/vllm-project/semantic-router/issues/9436) [Bug] Unify Looper response body model contract across native streaming and buffered execution `bug` `accepted` `wg/data-plane-networking` 💬2
- [#9442](https://github.com/vllm-project/semantic-router/issues/9442) [Bug] Dashboard user and sign-up search treat _ and % as LIKE wildcards `accepted` `wg/enterprise-environment` 💬2
- [#9415](https://github.com/vllm-project/semantic-router/issues/9415) [Bug] Model runtime: /v1/embeddings embeds an animated image from its first frame instead of refusing it `accepted` `wg/router-models-inference-runtime` 💬2
- [#9435](https://github.com/vllm-project/semantic-router/issues/9435) [Bug] Operator hides initial SemanticRouter status write failures from controller-runtime error handling `bug` `accepted` `wg/enterprise-environment` 💬2
- [#9414](https://github.com/vllm-project/semantic-router/issues/9414) [Bug] Model runtime: a client that disconnects while sending the body is counted as 500, not 499 `accepted` `wg/router-models-inference-runtime` 💬2
- [#9428](https://github.com/vllm-project/semantic-router/issues/9428) [Feature] Remove the unreachable ground-truth path from the router hallucination evaluator `accepted` `wg/evaluation-quality` 💬2
- [#9443](https://github.com/vllm-project/semantic-router/issues/9443) [Bug] Dashboard user, audit log and sign-up search miss non-ASCII text typed as stored `accepted` `wg/enterprise-environment` 💬2
- [#9448](https://github.com/vllm-project/semantic-router/issues/9448) [Bug] DuckDuckGo web search returns fewer results than requested when it drops ads or internal links `accepted` `wg/developer-experience-ecosystem` 💬2
- [#9449](https://github.com/vllm-project/semantic-router/issues/9449) [Bug] Dashboard Open Web leaves HTML character references (&amp;, &#39;, &nbsp;) in directly fetched pages `accepted` `wg/developer-experience-ecosystem` 💬2
- [#9458](https://github.com/vllm-project/semantic-router/issues/9458) [Feature] Recognize the sessions, subagents and own turns of OpenCode 2.x, OpenClaw 2026.12, Antigravity 1.6, DeepSeek Harness and Pi `enhancement` `accepted` `wg/data-plane-networking`
- [#9461](https://github.com/vllm-project/semantic-router/issues/9461) [Bug] sr-bench can leave an installer running after dataset preparation stops `bug` `needs-acceptance` `wg/evaluation-quality`
- [#9456](https://github.com/vllm-project/semantic-router/issues/9456) [Bug] A request to a model with no backend yet gets a bare 500 instead of a clear 503 `bug` `accepted` `wg/mom-routing`
- [#9444](https://github.com/vllm-project/semantic-router/issues/9444) [Bug] A Router replica acts on its own old copy of a session memo that another Router changed or dropped `bug` `accepted` `wg/mom-routing`
- [#9440](https://github.com/vllm-project/semantic-router/issues/9440) [Bug] The session policy prices an effort change on a Claude Messages model as cache-free `bug` `accepted` `wg/mom-routing`
- [#9438](https://github.com/vllm-project/semantic-router/issues/9438) [Bug] A Router replica reads its own stale copy of a session's routing memory instead of the shared one `bug` `accepted` `wg/mom-routing`

#### 🔒 Closed Issues
- [#4906](https://github.com/vllm-project/semantic-router/issues/4906) [Bug] macOS: eight tests fail on unmodified main in three unrelated classes
- [#5337](https://github.com/vllm-project/semantic-router/issues/5337) [Bug] Envoy RLS can use the wrong descriptor for Retry-After
- [#5360](https://github.com/vllm-project/semantic-router/issues/5360) [Feature] Run Claude Code on Terminal-Bench tasks through the Router and report what happened per trial
- [#7815](https://github.com/vllm-project/semantic-router/issues/7815) [Bug] First no-change Helm upgrade triggers a Router rollout
- [#9174](https://github.com/vllm-project/semantic-router/issues/9174) [Bug] DSL Builder block scanners misinterpret braces inside strings and comments
- [#9253](https://github.com/vllm-project/semantic-router/issues/9253) [Bug] Dashboard Playground queued prompts cannot be reordered with the keyboard
- [#8648](https://github.com/vllm-project/semantic-router/issues/8648) [Feature] Capture graphs per stage of a split model
- [#9314](https://github.com/vllm-project/semantic-router/issues/9314) [Feature] Load and verify the d3-nano Q8_0 GGUF package
- [#9381](https://github.com/vllm-project/semantic-router/issues/9381) [Bug] Router hallucination benchmark scores the router's verdict on a generated answer against the label of the dataset's stored answer
- [#8603](https://github.com/vllm-project/semantic-router/issues/8603) [Bug] Runtime and test environments still pin outdated certifi and setuptools
- [#9458](https://github.com/vllm-project/semantic-router/issues/9458) [Feature] Recognize the sessions, subagents and own turns of OpenCode 2.x, OpenClaw 2026.12, Antigravity 1.6, DeepSeek Harness and Pi
- [#9456](https://github.com/vllm-project/semantic-router/issues/9456) [Bug] A request to a model with no backend yet gets a bare 500 instead of a clear 503
- [#9444](https://github.com/vllm-project/semantic-router/issues/9444) [Bug] A Router replica acts on its own old copy of a session memo that another Router changed or dropped
- [#9440](https://github.com/vllm-project/semantic-router/issues/9440) [Bug] The session policy prices an effort change on a Claude Messages model as cache-free
- [#9438](https://github.com/vllm-project/semantic-router/issues/9438) [Bug] A Router replica reads its own stale copy of a session's routing memory instead of the shared one

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*