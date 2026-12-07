# 📡 AI Ecosystem Digest — 2026-12-07

> Generated 2026-12-07 04:03 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,357 | 25 | 4 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,496 | 19 | 2 | 11 | 6 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,711 | 2 | 0 | 0 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,515 | 4 | 5 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 231,450 | 30 | 13 | 6 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,172 | 12 | 30 | 13 | 5 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,747 | 223 | 284 | 224 | 1 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 268,800 | 18 | 4 | 2 | 0 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,348 | 37 | 8 | 21 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,477 | 21 | 22 | 67 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 137,968 | 24 | 5 | 18 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 189,405 | 11 | 3 | 0 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,631 | 29 | 12 | 30 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 81,741 | 19 | 3 | 167 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,232 | 6 | 0 | 1 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,648 | 18 | 12 | 5 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions from `rust-v0.176.0-alpha.24` to `rust-v0.176.0-alpha.29`.
- **Gemini CLI** released version [v0.73.0-nightly.20261207.g8ba1fdb29](https://github.com/google-gemini/gemini-cli/releases).
- **Claude Code** saw significant user engagement with new issues including [#114393](https://github.com/anthropics/claude-code/issues/114393) regarding a bug that blocks access to Amazon sites (💬13).
- **Unsloth** recorded an urgent bug in [#21790](https://github.com/unslothai/unsloth/issues/21790) following a recent update to llama.cpp, garnering 8 comments.
- In **OpenCode**, new feature requests like [#68724](https://github.com/anomalyco/opencode/issues/68724) for collapsible provider groups in the desktop model picker are receiving notable attention (💬6).

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,357 · **Open issues:** 14,738 · **Last push:** 7h ago

On December 7, 2026, there were no new releases or merged pull requests for Claude Code. The day marked a significant uptick in user feedback, highlighted by a report (#114393) of a regression issue where Claude blocks access to amazon.com, Seller Central, and Vendor Central due to safety restrictions, a problem that began on December 5. Other notable issues include a request for a mute control in the browser pane (#114384) and a reported bug where code chat ends unexpectedly (#114450). Users have also raised concerns about the retention of session memory (#114641) and the experience with automatic permissions being silently added to their settings (#114737), indicating ongoing frustrations with the platform's stability and user control.

#### 🐛 New Issues
- [#114393](https://github.com/anthropics/claude-code/issues/114393) [BUG] Claude in Chrome blocks amazon.com, Seller Central and Vendor Central: "This site is not allowed due to safety restrictions" (regression since 2026-12-05) `bug` `platform:windows` `regression` `area:chrome` 💬13
- [#114384](https://github.com/anthropics/claude-code/issues/114384) Browser pane: add a mute control (and default-mute) for agent-opened tabs `enhancement` 💬2
- [#114450](https://github.com/anthropics/claude-code/issues/114450) [BUG] Code chat ended for no reason `bug` `platform:linux` `area:model` `area:core` 💬3
- [#114332](https://github.com/anthropics/claude-code/issues/114332) Please add voice mode to Projects, so I can talk to the project coordinator and… `enhancement` 💬1
- [#114641](https://github.com/anthropics/claude-code/issues/114641) [Re-raised, still happening] Claude does not save memory before a session ends `duplicate` `area:model` `memory` 💬1
- [#114453](https://github.com/anthropics/claude-code/issues/114453) [FEATURE] Shared conversation memory between claude.ai and Claude Code, automatic and on demand `enhancement` `memory` 💬1
- [#114743](https://github.com/anthropics/claude-code/issues/114743) i burned through the majority of my usage for the week just trying to get this … `bug` `area:cost`
- [#114744](https://github.com/anthropics/claude-code/issues/114744) Desktop app update restart archives all open sessions on the Remote Control side; they stay archived after relaunch `bug` `platform:macos` `area:desktop`
- [#114742](https://github.com/anthropics/claude-code/issues/114742) your stupid app asks me download itself. and i'm a fool to download it again on… `bug` `needs-info`
- [#114741](https://github.com/anthropics/claude-code/issues/114741) [BUG] Windows: the `/tui fullscreen` command line vanishes from the screen on submit and is missing from the session transcript `bug` `platform:windows` `area:tui`
- [#114740](https://github.com/anthropics/claude-code/issues/114740) [GitHub integration] `bug` `area:claude-code-web` `github-integration`
- [#114739](https://github.com/anthropics/claude-code/issues/114739) Claude Code constantly ignores my instructions, constantly stops working, and constantly make mistakes. `bug` `area:model` `area:desktop`
- [#114738](https://github.com/anthropics/claude-code/issues/114738) [GitHub integration] チャットのGitHubコネクタから非公開リポジトリが見えない `bug` `github-integration`
- [#114737](https://github.com/anthropics/claude-code/issues/114737) [BUG] Claude Code silently adds permission rules to ~/.claude/settings.json without notifying the user, and then refuses to remove them when asked `bug` `platform:windows` `area:permissions` `area:desktop`
- [#114736](https://github.com/anthropics/claude-code/issues/114736) Computer use misclassifies a desktop app as a web browser. `bug` `platform:windows` `area:desktop`
- [#114735](https://github.com/anthropics/claude-code/issues/114735) Agent burned 16% of a weekly plan limit in one session through hundreds of tiny, redundant steps `bug` `platform:windows` `area:cost` `area:model`
- [#114734](https://github.com/anthropics/claude-code/issues/114734) 아니 도대체 뭔 생각으로 업그레이드 된 프로젝트에서 claude in chrome이나 내장 브라우저 이용을 못하게 했나요? `bug` `area:chrome`
- [#114733](https://github.com/anthropics/claude-code/issues/114733) good to have the claude as the notebook, thanks to whoever create this mode for… `enhancement`
- [#114732](https://github.com/anthropics/claude-code/issues/114732) Bug: MCP tool approval prompts can't be answered in Claude project threads. `bug` `area:mcp` `area:desktop`
- [#114731](https://github.com/anthropics/claude-code/issues/114731) 私は、この会話から、何の証拠もないけどClaudeを信頼できると思う。 `question`
- [#114730](https://github.com/anthropics/claude-code/issues/114730) allow sharing of projects `duplicate`
- [#114729](https://github.com/anthropics/claude-code/issues/114729) Code mode with project. i cant seem to connect chat of codes to same session, m… `enhancement`
- [#114728](https://github.com/anthropics/claude-code/issues/114728) Claude desktop on macOS (Darwin 27.2): the window randomly shrinks and won't zo… `bug` `platform:macos` `area:desktop`
- [#114727](https://github.com/anthropics/claude-code/issues/114727) Problem report `bug` `needs-info`
- [#114726](https://github.com/anthropics/claude-code/issues/114726) [GitHub integration] `bug` `github-integration`

#### 🔒 Closed Issues
- [#105494](https://github.com/anthropics/claude-code/issues/105494) [Bug] High CPU Usage and Thermal Throttling After Update on M3 MacBook Pro
- [#114735](https://github.com/anthropics/claude-code/issues/114735) Agent burned 16% of a weekly plan limit in one session through hundreds of tiny, redundant steps
- [#114734](https://github.com/anthropics/claude-code/issues/114734) 아니 도대체 뭔 생각으로 업그레이드 된 프로젝트에서 claude in chrome이나 내장 브라우저 이용을 못하게 했나요?
- [#114731](https://github.com/anthropics/claude-code/issues/114731) 私は、この会話から、何の証拠もないけどClaudeを信頼できると思う。

### OpenAI Codex (`openai/codex`)

**Stars:** 137,496 · **Open issues:** 29,658 · **Last push:** <1h ago

On December 7, 2026, the Rust SDK saw the release of multiple versions, culminating in rust-v0.176.0-alpha.29. Notably, six merged pull requests enhanced the TUI experience, with the addition of tab completion for shutdown commands and improvements to history pagination and image previews. Additionally, the TypeScript SDK received an update to its build, lint, and test tooling, signaling ongoing enhancements to development processes. A hot new issue emerged regarding the Python SDK, where closing a turn stream prematurely can lead to the retention of unread events, impacting user experience across platforms. Overall, the day was marked by significant updates and a focused effort on improving functionality within the Codex ecosystem.

#### 🚀 New Releases
- [rust-v0.176.0-alpha.29](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.29) 0.176.0-alpha.29
- [rust-v0.176.0-alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.28) 0.176.0-alpha.28
- [rust-v0.176.0-alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.27) 0.176.0-alpha.27
- [rust-v0.176.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.26) 0.176.0-alpha.26
- [rust-v0.176.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.25) 0.176.0-alpha.25
- [rust-v0.176.0-alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.24) 0.176.0-alpha.24

#### ✅ Merged PRs
- [#66111](https://github.com/openai/codex/pull/66111) Enable Tab completion for shutdown commands in the TUI
- [#66092](https://github.com/openai/codex/pull/66092) Fix transcript history pagination across TUI pane switches
- [#66091](https://github.com/openai/codex/pull/66091) Expose local and Cloud tasks in the TUI experimental menu
- [#66086](https://github.com/openai/codex/pull/66086) Preserve the displayed thread when the TUI detaches its event channel
- [#66071](https://github.com/openai/codex/pull/66071) Update the TypeScript SDK build, lint, and test tooling
- [#66068](https://github.com/openai/codex/pull/66068) Add on-demand lookup for subagent model choices
- [#66061](https://github.com/openai/codex/pull/66061) Coalesce queued TUI frame requests into a single draw
- [#66060](https://github.com/openai/codex/pull/66060) Reduce rendering work for TUI patch previews
- [#66037](https://github.com/openai/codex/pull/66037) Refresh TUI image previews when terminal cell size changes
- [#65973](https://github.com/openai/codex/pull/65973) Honor model-required Daybreak access in the TUI
- [#65982](https://github.com/openai/codex/pull/65982) Make the settings update example task-specific

#### 🐛 New Issues
- [#66084](https://github.com/openai/codex/issues/66084) Python SDK: closing a turn stream before its first read retains unread events `bug` `app-server` `performance` 💬3
- [#66102](https://github.com/openai/codex/issues/66102) Account-specific persistent "Selected model is at capacity" (300-374s retry loop) across Codex Desktop, CLI & ChatGPT Work despite ~10% Pro quota used `bug` `windows-os` `rate-limits` `app` 💬2
- [#66093](https://github.com/openai/codex/issues/66093) A queued mid-turn message that a UserPromptSubmit hook blocks stays in "Messages to be submitted after next tool call" forever `bug` `TUI` `CLI` `hooks` 💬2
- [#66103](https://github.com/openai/codex/issues/66103) The browser on the right can open web pages, but chat can't invoke the browser interaction tools `bug` `tool-calls` `app` `browser` 💬2
- [#66113](https://github.com/openai/codex/issues/66113) [macOS][Desktop] Built-in browser tab reads time out; web tool fallback works fine `bug` `app` `connectivity` `browser` 💬1
- [#66112](https://github.com/openai/codex/issues/66112) [macOS] Chat viewport does not auto-scroll to newly generated responses or progress updates `bug` `app` 💬1
- [#66110](https://github.com/openai/codex/issues/66110) Windows Codex App: severe slowdown and German voice input intermittently displayed in Korean script `bug` `model-behavior` `windows-os` `app` 💬1
- [#66109](https://github.com/openai/codex/issues/66109) Feature request: drag files and folders from the right sidebar into chat on Windows `enhancement` `windows-os` `app` 💬1
- [#66108](https://github.com/openai/codex/issues/66108) no-active-thread-01a24e8f-7e5e-7f82-87ed-cc020ac623f1 `bug` `auth` `app` `connectivity` 💬1
- [#66046](https://github.com/openai/codex/issues/66046) [Desktop] Keep project context visible in the Activity sidebar `enhancement` `app` `session` 💬1
- [#66107](https://github.com/openai/codex/issues/66107) /voice fails with "voice negotiation timed out": rtc-dtls 0.20.3 cannot verify ServerKeyExchange from P-384 DTLS certificate `bug` `CLI` `connectivity`
- [#66106](https://github.com/openai/codex/issues/66106) exec --json: a rejected apply_patch gets no item.started / item.completed (file_change), and PostToolUse does not fire `bug` `sandbox` `exec` `CLI`
- [#66105](https://github.com/openai/codex/issues/66105) Display pending annotation counts in the session sidebar `enhancement` `app` `session`
- [#66104](https://github.com/openai/codex/issues/66104) Prevent accidental deletion of all annotations and provide Undo `enhancement` `app`
- [#66101](https://github.com/openai/codex/issues/66101) OpenAI Support repeatedly failed to deliver promised findings on Codex reports and blocked follow-up in an existing case `bug` `model-behavior` `windows-os` `extension`
- [#66100](https://github.com/openai/codex/issues/66100) [Windows Codex] Agent ran Seedance 2.5 without approval and spent 80 Higgsfield credits `bug` `model-behavior` `windows-os` `tool-calls`
- [#66099](https://github.com/openai/codex/issues/66099) not connected with chatgpt `bug` `connectivity`
- [#66098](https://github.com/openai/codex/issues/66098) Allow opting out of turn-cost lookup while keeping OTLP logs and metrics enabled `enhancement` `CLI` `custom-model` `config`
- [#66097](https://github.com/openai/codex/issues/66097) Managed worktree deletion can discard untracked files with status.showUntrackedFiles=no `bug` `TUI` `CLI`

#### 🔒 Closed Issues
- [#60400](https://github.com/openai/codex/issues/60400) `codex exec`: MCP server elicitations are silently not accepted; the turn ends with exit code 0 and no event in `--json`
- [#60993](https://github.com/openai/codex/issues/60993) codex exec --json reports a recoverable retry as an unrecoverable error

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,711 · **Open issues:** 810 · **Last push:** 2h ago

On December 7, 2026, Gemini CLI released version v0.73.0-nightly.20261207.g8ba1fdb29, which includes various updates detailed in the full changelog. There were no merged pull requests in the last 24 hours. However, two new issues have been reported: issue #30665 highlights a problem where the `openFileInEditor` command passes file paths to cmd.exe unquoted, causing issues with paths containing spaces, while issue #30664 addresses the failure to expand `~\` paths in commands related to adding directories, permissions, and the GEMINI_SYSTEM_MD.

#### 🚀 New Releases
- [v0.73.0-nightly.20261207.g8ba1fdb29](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261207.g8ba1fdb29) Release v0.73.0-nightly.20261207.g8ba1fdb29

#### 🐛 New Issues
- [#30665](https://github.com/google-gemini/gemini-cli/issues/30665) Windows: openFileInEditor passes the file path to cmd.exe unquoted, so paths with spaces break `status/need-triage` 💬1
- [#30664](https://github.com/google-gemini/gemini-cli/issues/30664) Windows: ~\ paths are not expanded in /directory add, /permissions and GEMINI_SYSTEM_MD `status/need-triage` 💬1

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,515 · **Open issues:** 2,199 · **Last push:** 2d ago

On December 7, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI, indicating a routine maintenance day. Among the new issues, the most notable is issue #5690, which highlights a bug where objects in arrays under an additionalProperties map are incorrectly processed as null, false, or numbers, potentially disrupting user options labeled with the ask_user feature. Additionally, issue #5689 raises concerns about the `task` tool initiating a background agent with an incompatible model, leading to immediate failure. Other issues address user interface concerns, including the need for improved visibility on which model Copilot Fusion is utilizing, as mentioned in issue #5688.

#### 🐛 New Issues
- [#5690](https://github.com/github/copilot-cli/issues/5690) Gemini 4 Neon: objects in arrays under an additionalProperties map arrive as null, false or numbers (breaks ask_user labeled options) `triage`
- [#5689](https://github.com/github/copilot-cli/issues/5689) The `task` tool starts a background agent with a model that isn't in its own model list, then the agent fails at once `triage`
- [#5688](https://github.com/github/copilot-cli/issues/5688) Footer item showing which model Copilot Fusion (Auto) is currently using `triage`
- [#5687](https://github.com/github/copilot-cli/issues/5687) Working on acp mode and non acp mode , the same session title is different. `triage`

#### 🔒 Closed Issues
- [#3643](https://github.com/github/copilot-cli/issues/3643) Command "/skills reload" not always work
- [#2145](https://github.com/github/copilot-cli/issues/2145) if you have @(filename) in your chat history, when you hit to that command arrow up or down you hang
- [#2103](https://github.com/github/copilot-cli/issues/2103) ANSI escape stripping garbles output at PTY read boundaries
- [#5533](https://github.com/github/copilot-cli/issues/5533) Scrolled-up timeline jumps forward as output arrives
- [#5488](https://github.com/github/copilot-cli/issues/5488) Emit structured warning/session event when <available_skills> is truncated by SKILL_CHAR_BUDGET

### OpenCode (`anomalyco/opencode`)

**Stars:** 231,450 · **Open issues:** 4,260 · **Last push:** <1h ago

On December 7, 2026, there were no new releases for OpenCode, but several significant pull requests were merged, including enhancements to the core functionality, such as support for concurrent REPL cells with psychoscript version 0.14.3 and a speedup in session search normalization. Notable fixes included ensuring that the OSC 7577 resume token is retained from children and addressing an issue with Windows deletion locks in the CLI. Additionally, a new feature request surfaced for collapsible provider groups in the desktop model picker, which has garnered attention with six comments suggesting interest and potential importance to user experience.

#### ✅ Merged PRs
- [#68676](https://github.com/anomalyco/opencode/pull/68676) fix(cli-rs): keep the OSC 7577 resume token from children
- [#68795](https://github.com/anomalyco/opencode/pull/68795) fix(cli-rs): wait out a lock directory Windows is still deleting
- [#68817](https://github.com/anomalyco/opencode/pull/68817) feat(codemode): bump psychoscript to 0.14.4
- [#68632](https://github.com/anomalyco/opencode/pull/68632) refactor(core): speed up session search normalization and batch row decoding
- [#68804](https://github.com/anomalyco/opencode/pull/68804) feat(core): support concurrent REPL cells with psychoscript 0.14.3
- [#68802](https://github.com/anomalyco/opencode/pull/68802) refactor(core): simplify environment, machine, and sdk internals

#### 🐛 New Issues
- [#68724](https://github.com/anomalyco/opencode/issues/68724) [FEATURE]: Collapsible provider groups in desktop model picker `pending close` `triaging` `type/feature` `area/desktop` 💬6
- [#68782](https://github.com/anomalyco/opencode/issues/68782) Subagent auto-compacts before its first step, and the summary drops its prompt `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬4
- [#68725](https://github.com/anomalyco/opencode/issues/68725) Mac Native App can't add 2.4+ servers `type/bug` `area/desktop` `version/v2` `platform/macos` 💬4
- [#68745](https://github.com/anomalyco/opencode/issues/68745) tui: command palette cannot be opened while the question prompt is active (regression) `type/feature` `area/tui` `version/v2` `platform/linux` 💬4
- [#68781](https://github.com/anomalyco/opencode/issues/68781) conection problem `pending close` `triaging` `type/bug` 💬3
- [#68730](https://github.com/anomalyco/opencode/issues/68730) tui: Find in session is unusable while the question tool prompt is open `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬3
- [#68786](https://github.com/anomalyco/opencode/issues/68786) [2.2.5] File-based third-party plugin: setup runs to ready but agents never register (silent) `type/bug` `area/plugins` `version/v2` `platform/windows` 💬2
- [#68807](https://github.com/anomalyco/opencode/issues/68807) MetaProvider js error for web interface `type/bug` `area/web` `version/v2` `platform/windows` 💬2
- [#68731](https://github.com/anomalyco/opencode/issues/68731) desktop: Cannot disconnect auto-discovered local providers because they have no integration `type/bug` `status/repro-simulated` `area/providers` `version/v2` 💬2
- [#68778](https://github.com/anomalyco/opencode/issues/68778) Opencode Takes infinite time to respond on first meassage. v: 2.4.5 `triaging` `type/bug` `area/service` `inference/free-tier` 💬2
- [#68744](https://github.com/anomalyco/opencode/issues/68744) session: password-protected PDF attachment bricks session (replayed every turn, Anthropic rejects) `type/bug` `status/repro-simulated` `area/sessions-storage` `version/v2` 💬2
- [#68722](https://github.com/anomalyco/opencode/issues/68722) automation: due jobs are settled as disabled and retried hourly although automations is unset (default true) `type/bug` `area/core` `version/v2` `platform/macos` 💬2
- [#68773](https://github.com/anomalyco/opencode/issues/68773) [FEATURE]: Show Claude Agent 5-hour and weekly plan limits in the session Context tab `type/feature` `area/desktop` `version/v2` 💬2
- [#68727](https://github.com/anomalyco/opencode/issues/68727) Desktop app: clicking a path:line link in chat sometimes opens the file preview at the wrong line `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#68718](https://github.com/anomalyco/opencode/issues/68718) AI provider quota exceeded causes hard runtime restart and cancels all background tasks — request graceful degradation `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#68814](https://github.com/anomalyco/opencode/issues/68814) Review tab: diff-anchored comments don't say which side of the diff the line refers to `type/bug` `status/repro-plausible` `area/web` `version/v2` 💬1
- [#68808](https://github.com/anomalyco/opencode/issues/68808) Background service periodically unresponsive — watchdog recovery restarts all session runs (42 occurrences in 7 days, Windows desktop 2.4.5) `type/bug` `area/service` `version/v2` `platform/windows` 💬1
- [#68806](https://github.com/anomalyco/opencode/issues/68806) subq-savant-1.4-free: 400 validation_error on tool results again since 2026-12-06 (fresh sessions) - follow-up to #68376 `type/bug` `area/providers` `inference/go` `inference/free-tier` 💬1
- [#68801](https://github.com/anomalyco/opencode/issues/68801) image from a tool result is sent without 'detail', and strict providers reject every later turn `type/bug` `area/providers` `version/v2` `platform/macos` 💬1
- [#68800](https://github.com/anomalyco/opencode/issues/68800) [Legal / Refund Policy] Undisclosed "one-a-year" refund limit & AI support penalizing users for OpenCode's own duplicate-charge bug `type/support` `inference/go` 💬1
- [#68797](https://github.com/anomalyco/opencode/issues/68797) [FEATURE]: GUI plugin slot above the composer (lane for plugin text + canvas) `type/feature` `area/plugins` `version/v2` `platform/windows` 💬1
- [#68793](https://github.com/anomalyco/opencode/issues/68793) [FEATURE]: Let catalog reads on a cold Location wait for its plugins, with a bound and no 503 `type/feature` `area/sdk-api` `version/v2` 💬1
- [#68794](https://github.com/anomalyco/opencode/issues/68794) [FEATURE]: Default new sessions to the model picked last, never silently to the newest release `type/feature` `area/core` `version/v2` 💬1
- [#68791](https://github.com/anomalyco/opencode/issues/68791) desktop: Pairing Refresh produces stale links/QR codes that never connect `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#68788](https://github.com/anomalyco/opencode/issues/68788) app: permission dialog confirm button sits directly over the STOP button (mis-click hazard) `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#68779](https://github.com/anomalyco/opencode/issues/68779) ошибка `type/bug` `area/auth` 💬1
- [#68777](https://github.com/anomalyco/opencode/issues/68777) Opencode Takes infinite time to respond on first meassage. `triaging` `type/bug` `inference/free-tier` `platform/windows` 💬1
- [#68772](https://github.com/anomalyco/opencode/issues/68772) app: iOS never completes secure notification pairing, so alerts stay generic `type/bug` `version/v2` `platform/macos` `area/mobile` 💬1
- [#68765](https://github.com/anomalyco/opencode/issues/68765) ios app: group sessions by project in the sidebar (like desktop) `type/feature` `version/v2` `platform/linux` `area/mobile` 💬1
- [#68819](https://github.com/anomalyco/opencode/issues/68819) plugin: rejected Promise OAuth authorize/refresh becomes a defect instead of the plugin's error `type/bug` `area/plugins` `version/v2` `platform/linux`

#### 🔒 Closed Issues
- [#68724](https://github.com/anomalyco/opencode/issues/68724) [FEATURE]: Collapsible provider groups in desktop model picker
- [#68781](https://github.com/anomalyco/opencode/issues/68781) conection problem
- [#68786](https://github.com/anomalyco/opencode/issues/68786) [2.2.5] File-based third-party plugin: setup runs to ready but agents never register (silent)
- [#68778](https://github.com/anomalyco/opencode/issues/68778) Opencode Takes infinite time to respond on first meassage. v: 2.4.5
- [#68722](https://github.com/anomalyco/opencode/issues/68722) automation: due jobs are settled as disabled and retried hourly although automations is unset (default true)
- [#68718](https://github.com/anomalyco/opencode/issues/68718) AI provider quota exceeded causes hard runtime restart and cancels all background tasks — request graceful degradation
- [#68808](https://github.com/anomalyco/opencode/issues/68808) Background service periodically unresponsive — watchdog recovery restarts all session runs (42 occurrences in 7 days, Windows desktop 2.4.5)
- [#68806](https://github.com/anomalyco/opencode/issues/68806) subq-savant-1.4-free: 400 validation_error on tool results again since 2026-12-06 (fresh sessions) - follow-up to #68376
- [#68801](https://github.com/anomalyco/opencode/issues/68801) image from a tool result is sent without 'detail', and strict providers reject every later turn
- [#68800](https://github.com/anomalyco/opencode/issues/68800) [Legal / Refund Policy] Undisclosed "one-a-year" refund limit & AI support penalizing users for OpenCode's own duplicate-charge bug
- [#68793](https://github.com/anomalyco/opencode/issues/68793) [FEATURE]: Let catalog reads on a cold Location wait for its plugins, with a bound and no 503
- [#68779](https://github.com/anomalyco/opencode/issues/68779) ошибка
- [#68777](https://github.com/anomalyco/opencode/issues/68777) Opencode Takes infinite time to respond on first meassage.

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,172 · **Open issues:** 2,615 · **Last push:** <1h ago

On December 7, 2026, Qwen Code released version v0.29.5, which introduced a session-scoped JavaScript REPL Tool Mode that allows sharing a QuickJS runtime across calls within the same session, and a confined Shell profile for hosted agent sessions that enhances security by isolating commands. Additionally, the v0.29.5-nightly version saw enhancements in managing agent turns, enforcing maximum turns for extension subagents and optimizing prompt delivery. Among the merged pull requests, the fix for preserving unanswered questions during lifecycle interruptions and performance improvements for managed agents were noteworthy, while a hot new issue arose regarding session restore processes that rebuild the transcript index from scratch instead of reusing cached data.

#### 🚀 New Releases
- [v0.29.5](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.5) Release v0.29.5
- [v0.29.5-nightly.20261206.ca374af9](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.5-nightly.20261206.ca374af9) Release v0.29.5-nightly.20261206.ca374af9
- [v0.29.4-nightly.20261206.4ef193f0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.4-nightly.20261206.4ef193f0) Release v0.29.4-nightly.20261206.4ef193f0
- [sdk-typescript-v0.1.46](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.46) SDK TypeScript Release v0.1.46
- [desktop-v0.29.5](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.5) Qwen Code Desktop v0.29.5

#### ✅ Merged PRs
- [#19332](https://github.com/QwenLM/qwen-code/pull/19332) fix(cli): retry multi-workspace runtime-dir cleanup
- [#19298](https://github.com/QwenLM/qwen-code/pull/19298) fix(deps): clear high and critical production CVE audit findings
- [#19328](https://github.com/QwenLM/qwen-code/pull/19328) perf(managed-agent): read the Turn once per Hosted event ingest push
- [#19052](https://github.com/QwenLM/qwen-code/pull/19052) fix: preserve selected approval policy in Plan mode
- [#19107](https://github.com/QwenLM/qwen-code/pull/19107) fix(acp): preserve unanswered questions on lifecycle interruption
- [#19293](https://github.com/QwenLM/qwen-code/pull/19293) fix(vscode): run the bundled CLI under a system Node on Linux
- [#19300](https://github.com/QwenLM/qwen-code/pull/19300) fix(vscode): wrap long model names in the compact picker
- [#19324](https://github.com/QwenLM/qwen-code/pull/19324) perf(managed-agent): commit a journal transaction with fewer statements
- [#19301](https://github.com/QwenLM/qwen-code/pull/19301) fix(desktop): make the rpm dependency metadata resolvable
- [#19136](https://github.com/QwenLM/qwen-code/pull/19136) perf(verify-pr): add cached standalone PR clone helper
- [#19342](https://github.com/QwenLM/qwen-code/pull/19342) docs(design): mark rust transcript index design as implemented
- [#19247](https://github.com/QwenLM/qwen-code/pull/19247) fix(managed-agent): bound transient harness load waits to a fresh readiness window once the ordinary budget is spent
- [#19246](https://github.com/QwenLM/qwen-code/pull/19246) test(runtime-broker): recover the original binding after create timeout

#### 🐛 New Issues
- [#19337](https://github.com/QwenLM/qwen-code/issues/19337) Show weekly credit usage for Qwen Subscription login `type/feature-request` `category/cli` `scope/commands` `scope/cli` 💬5
- [#19309](https://github.com/QwenLM/qwen-code/issues/19309) Session restore rebuilds transcript index from scratch instead of reusing cached index `priority/P2` `type/bug` `category/performance` `scope/session-management` 💬5
- [#19349](https://github.com/QwenLM/qwen-code/issues/19349) chore(verify-pr): follow-up hardening for verify-pr-clone deepen checks, staging reaper, and cache depth tracking (#19136) 💬4
- [#19329](https://github.com/QwenLM/qwen-code/issues/19329) fix(vscode): bound the companion Node resolver's total probe time on the extension-host thread `priority/P2` `type/bug` `category/platform` `scope/vscode` 💬3
- [#19292](https://github.com/QwenLM/qwen-code/issues/19292) [Desktop] Invalid RPM dependency metadata prevents installation on Fedora 45 `priority/P1` `type/bug` `category/platform` `scope/installation` 💬3
- [#19363](https://github.com/QwenLM/qwen-code/issues/19363) [managed-agent] Loading a large Skill stops the turn at the Hosted Hook 60 KiB resource limit `priority/P2` `type/bug` `category/cli` `scope/session-management` 💬2
- [#19346](https://github.com/QwenLM/qwen-code/issues/19346) ci(security): complete CI/CD credential isolation across bot workflows and release pipelines `priority/P1` `category/security` `scope/credential-security` `type/enhancement` 💬2
- [#19345](https://github.com/QwenLM/qwen-code/issues/19345) test(managed-agent): add fail-closed negative tests and verify idempotency order for external expert delegation (#19249 follow-up) `priority/P2` `category/core` `scope/testing` `type/enhancement` 💬2
- [#19341](https://github.com/QwenLM/qwen-code/issues/19341) Follow-up (#19325): guard large JS-fallback delta hashing and align JS prefix-reader hardening `priority/P2` `type/bug` `category/performance` `scope/session-management` 💬2
- [#19327](https://github.com/QwenLM/qwen-code/issues/19327) test(web-shell,docs): follow-up hardening for session autofix in-place dispatch (#19296) `priority/P3` `type/documentation` `scope/testing` `scope/documentation` 💬2
- [#19334](https://github.com/QwenLM/qwen-code/issues/19334) Release Failed for v0.29.5-nightly.20261206.ca374af9 on 2026-12-06 `type/bug` `status/ready-for-agent` `autofix/approved` 💬1
- [#19331](https://github.com/QwenLM/qwen-code/issues/19331) Main CI failed: Qwen Code CI — src/serve/multi-workspace-sessions.test.ts > … > keeps rewind and shell behavior in a single-workspace daemon `status/needs-triage` `type/bug` 💬1

#### 🔒 Closed Issues
- [#11303](https://github.com/QwenLM/qwen-code/issues/11303) [Windows] qwen-cli (VS Code Companion) leaks headless conhost.exe ConPTY processes - 347 processes / ~2.8 GB after ~12h uptime
- [#18397](https://github.com/QwenLM/qwen-code/issues/18397) Daily dependency CVE audit failed
- [#2603](https://github.com/QwenLM/qwen-code/issues/2603) [FEATURE]: Allow custom session ID when starting qwen-code (e.g., --session my-project)
- [#11536](https://github.com/QwenLM/qwen-code/issues/11536) feat(core): consistent oversized-tool-result handling, plus raw-vs-injected size telemetry for every tool
- [#14262](https://github.com/QwenLM/qwen-code/issues/14262) bug(vscode): the companion keeps every conversation in one globalState key (75 MB and growing — VS Code warns to use globalStorageUri)
- [#17852](https://github.com/QwenLM/qwen-code/issues/17852) Follow up on JSONL append diagnostics and platform coverage for #17771
- [#17093](https://github.com/QwenLM/qwen-code/issues/17093) run_shell_command returns empty output with exit code 0 when several tool calls end together (non-PTY path settles on exit, not close)
- [#19230](https://github.com/QwenLM/qwen-code/issues/19230) perf(managed-agent): investigate resident Hosted Turn dispatch backlog and missing acknowledgements
- [#19019](https://github.com/QwenLM/qwen-code/issues/19019) Code Mode repeats record_artifact guidance for read-only git -C queries
- [#3173](https://github.com/QwenLM/qwen-code/issues/3173) Qwen Code 0.14.0 ACP/headless mode: read_file tool_result content missing
- [#11019](https://github.com/QwenLM/qwen-code/issues/11019) AUTO mode: user approvals never reach the classifier (blocks are unoverridable); approval mode also reverts to AUTO on session rebuild
- [#16506](https://github.com/QwenLM/qwen-code/issues/16506) feat(providers): Wally (RunAnywhere) provider preset
- [#17328](https://github.com/QwenLM/qwen-code/issues/17328) docs(providers): document HopBase under OpenAI-compatible providers
- [#16825](https://github.com/QwenLM/qwen-code/issues/16825) docs(providers): document UberLLM under OpenAI-compatible providers
- [#16058](https://github.com/QwenLM/qwen-code/issues/16058) fix(serve): session cd drops gated MCP approvals when the workspace configuration source is unchanged
- [#16368](https://github.com/QwenLM/qwen-code/issues/16368) Daemon: active /load waits on discarded transcript reads, while replay ring retains large command snapshots
- [#19035](https://github.com/QwenLM/qwen-code/issues/19035) Plan mode should respect the previously selected tool approval policy
- [#13234](https://github.com/QwenLM/qwen-code/issues/13234) TLS-stack-selective connection resets on some carrier links: extension + daemon (Electron/BoringSSL) fail while Node 24 (OpenSSL 3.5) succeeds — diagnosis + workaround
- [#16127](https://github.com/QwenLM/qwen-code/issues/16127) [Bug][Linux] VS Code Companion 0.26.5 SIGSEGV when decoding images with Sharp under Electron-as-Node
- [#19263](https://github.com/QwenLM/qwen-code/issues/19263) VSCode extension (Linux): ACP agent segfaults in sharp under Electron — "agent channel closed mid-request" crash-loop
- [#19292](https://github.com/QwenLM/qwen-code/issues/19292) [Desktop] Invalid RPM dependency metadata prevents installation on Fedora 45
- [#7209](https://github.com/QwenLM/qwen-code/issues/7209) feat(web-shell): add full Channel management with browser QR authentication
- [#18369](https://github.com/QwenLM/qwen-code/issues/18369) docs(providers): document Weflayr under OpenAI-compatible providers
- [#10711](https://github.com/QwenLM/qwen-code/issues/10711) feat(channels): support /btw side questions
- [#19105](https://github.com/QwenLM/qwen-code/issues/19105) bug(acp): lifecycle interruption cancels unanswered AskUser questions despite restoration
- [#12904](https://github.com/QwenLM/qwen-code/issues/12904) Hosted Shell: recover a Workspace lease after incomplete pipe capture
- [#17435](https://github.com/QwenLM/qwen-code/issues/17435) Cannot view the full model name when selecting a model in the VS Code extension.
- [#19334](https://github.com/QwenLM/qwen-code/issues/19334) Release Failed for v0.29.5-nightly.20261206.ca374af9 on 2026-12-06
- [#18357](https://github.com/QwenLM/qwen-code/issues/18357) Qwen Subscription: request rejected — max_completion_tokens [130270] must be greater than thinking_budget [131072] (effort high on qwen4-max)
- [#19331](https://github.com/QwenLM/qwen-code/issues/19331) Main CI failed: Qwen Code CI — src/serve/multi-workspace-sessions.test.ts > … > keeps rewind and shell behavior in a single-workspace daemon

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

**Stars:** 395,747 · **Open issues:** 9,558 · **Last push:** <1h ago

On December 7, 2026, OpenClaw released version 2026.12.4, which introduced safer restart recovery in shared chats, ensuring that if the original requester was not saved, work does not resume with unintended session owner access. The update also enhanced model permissions, extending the caller's policy to apply to talk, transcription, and media generation functionalities. Among the notable merged pull requests, fixes were made to improve the functionality of the Control UI and enhance performance, including speeding up runtime installs on older snapshots. A significant bug was reported regarding the macOS app, which fails to launch properly after updates, highlighting ongoing issues with the Gateway. Other critical bugs include failures in chat reauthorization and session visibility problems in the Control UI.

#### 🚀 New Releases
- [v2026.12.4](https://github.com/openclaw/openclaw/releases/tag/v2026.12.4) openclaw 2026.12.4

#### ✅ Merged PRs
- [#214465](https://github.com/openclaw/openclaw/pull/214465) chore(ui): refresh control ui locales
- [#213103](https://github.com/openclaw/openclaw/pull/213103) fix: apply current MCP App tool policy to launch links
- [#214446](https://github.com/openclaw/openclaw/pull/214446) fix(gateway): keep queued input on key-only sessions.abort
- [#211123](https://github.com/openclaw/openclaw/pull/211123) fix: keep cron maintenance from racing with closing or deleting agent databases
- [#214438](https://github.com/openclaw/openclaw/pull/214438) fix(pairing): list requested node permissions on approval screens
- [#214453](https://github.com/openclaw/openclaw/pull/214453) perf(workers): speed runtime installs on older snapshots
- [#214445](https://github.com/openclaw/openclaw/pull/214445) perf(workers): load fewer files before turn admission
- [#214421](https://github.com/openclaw/openclaw/pull/214421) Restore separate model and effort controls in the chat composer
- [#214436](https://github.com/openclaw/openclaw/pull/214436) fix(ci): reject vulnerable pnpm toolchains
- [#214172](https://github.com/openclaw/openclaw/pull/214172) fix: keep private Gateway files out of worker results
- [#214370](https://github.com/openclaw/openclaw/pull/214370) fix: honor stream requesters when restarting host commands
- [#214046](https://github.com/openclaw/openclaw/pull/214046) fix: apply Gateway config reloads on PostgreSQL
- [#213832](https://github.com/openclaw/openclaw/pull/213832) fix: keep blocked Slack messages from delaying other messages
- [#214047](https://github.com/openclaw/openclaw/pull/214047) fix: show the cause of Gateway configuration reload failures
- [#214052](https://github.com/openclaw/openclaw/pull/214052) fix: title Mattermost channel sessions by their display name
- [#214115](https://github.com/openclaw/openclaw/pull/214115) fix: use patched Undici for OpenClaw network requests
- [#214441](https://github.com/openclaw/openclaw/pull/214441) perf(ui): stop measuring Control UI budgets in every ui:build
- [#214397](https://github.com/openclaw/openclaw/pull/214397) fix(ui): allow mouse changes to effort in compact chat
- [#214326](https://github.com/openclaw/openclaw/pull/214326) fix: keep archived history readable during catalog refresh
- [#183395](https://github.com/openclaw/openclaw/pull/183395) feat(ui): render inline widgets during generation
- [#195077](https://github.com/openclaw/openclaw/pull/195077) fix(xai): video_generate downgrades 21:9 and 5:2 to 16:9
- [#214209](https://github.com/openclaw/openclaw/pull/214209) docs: add patch release notes for OpenClaw 2026.12.3
- [#214221](https://github.com/openclaw/openclaw/pull/214221) test: check shell installer upgrades under real Linux systemd
- [#214426](https://github.com/openclaw/openclaw/pull/214426) fix: send Google Chat DMs to the agent bound to the contact's users/<id>
- [#214360](https://github.com/openclaw/openclaw/pull/214360) fix: restore automation ownership E2E coverage
- [#214342](https://github.com/openclaw/openclaw/pull/214342) fix: keep OpenClaw helper inference within the plugin allowlist
- [#214346](https://github.com/openclaw/openclaw/pull/214346) fix: honor configured timeouts for pinned image descriptions
- [#214345](https://github.com/openclaw/openclaw/pull/214345) fix: show saved Quick Chat failures after reconnecting
- [#214337](https://github.com/openclaw/openclaw/pull/214337) fix: avoid false repo-instruction QA timeouts
- [#214118](https://github.com/openclaw/openclaw/pull/214118) fix: keep the Gateway port when rerunning the Windows installer
- [#214384](https://github.com/openclaw/openclaw/pull/214384) fix(outbound): record a same-chat message-tool send under the run session
- [#214314](https://github.com/openclaw/openclaw/pull/214314) fix: restore automation stale-save CI checks
- [#214275](https://github.com/openclaw/openclaw/pull/214275) fix(steering): offer only human ingress as a collaborative steering caller
- [#214199](https://github.com/openclaw/openclaw/pull/214199) feat(ios): comment on the open image in chat
- [#214395](https://github.com/openclaw/openclaw/pull/214395) fix(gateway): apply a role's agent list in the agent workspace and memory resolvers
- [#214281](https://github.com/openclaw/openclaw/pull/214281) fix: reject vulnerable pnpm in untrusted Crabbox builds
- [#214385](https://github.com/openclaw/openclaw/pull/214385) perf(workers): skip model-profile startup for prepared turns
- [#214382](https://github.com/openclaw/openclaw/pull/214382) fix(ui): preserve the first cloud prompt during placement startup
- [#214383](https://github.com/openclaw/openclaw/pull/214383) fix(workers): keep first turns queued during prepared claims
- [#208209](https://github.com/openclaw/openclaw/pull/208209) fix(knowledge): use saved corrections in fresh private chats
- [#214257](https://github.com/openclaw/openclaw/pull/214257) improve(ios): long chat replies are easier to scan
- [#214188](https://github.com/openclaw/openclaw/pull/214188) fix: preserve native Codex sandbox settings when resuming sessions
- [#214182](https://github.com/openclaw/openclaw/pull/214182) fix: honor file-read policy when loading media
- [#213807](https://github.com/openclaw/openclaw/pull/213807) fix(agents): show deferred tools' hard input limits before the first call
- [#214369](https://github.com/openclaw/openclaw/pull/214369) fix(auto-reply): keep model fallback notices out of non-owner direct chats
- [#214178](https://github.com/openclaw/openclaw/pull/214178) fix: keep sandboxed boot checks inside their workspace
- [#214319](https://github.com/openclaw/openclaw/pull/214319) fix: keep the child-delivery recovery test aligned with timeout retries
- [#211978](https://github.com/openclaw/openclaw/pull/211978) fix(cli): refuse non-TTY stdio for explicit chat/terminal/tui commands
- [#197288](https://github.com/openclaw/openclaw/pull/197288) fix(gateway): config commits on large agent rosters no longer rebuild every agent's model policy
- [#213896](https://github.com/openclaw/openclaw/pull/213896) fix(x): keep protected posts out of guest thread context
- [#195246](https://github.com/openclaw/openclaw/pull/195246) docs(discord): clarify archived thread listing scope
- [#214349](https://github.com/openclaw/openclaw/pull/214349) fix(code-mode): keep controller closures out of guest stack hooks and check the worker cap last
- [#214351](https://github.com/openclaw/openclaw/pull/214351) chore(i18n): refresh native locales
- [#214276](https://github.com/openclaw/openclaw/pull/214276) fix: report what each Memory import actually did
- [#214323](https://github.com/openclaw/openclaw/pull/214323) fix: keep Docker E2E CPU limits safe when discovery fails
- [#214301](https://github.com/openclaw/openclaw/pull/214301) fix(gateway): read keyed session access at request start; never wait for catalog replacement
- [#214214](https://github.com/openclaw/openclaw/pull/214214) fix: only save input after the agent-run hook approves it on error paths
- [#214096](https://github.com/openclaw/openclaw/pull/214096) fix(slack): start configured ACP sessions only for admitted messages
- [#214254](https://github.com/openclaw/openclaw/pull/214254) fix: give quick Slack DMs separate replies by default
- [#214193](https://github.com/openclaw/openclaw/pull/214193) fix: gateway service install fails when HOME and systemd spell the home directory differently
- [#214064](https://github.com/openclaw/openclaw/pull/214064) fix: isolate Docs Agent repository writes from generated files
- [#214307](https://github.com/openclaw/openclaw/pull/214307) fix(ci): let the protocol guard test run again
- [#214335](https://github.com/openclaw/openclaw/pull/214335) chore(ui): refresh control ui locales
- [#212160](https://github.com/openclaw/openclaw/pull/212160) fix: stop false update refusals on hosts with a second OpenClaw installation
- [#214273](https://github.com/openclaw/openclaw/pull/214273) fix(ui): keep typing after closing the mobile model picker
- [#213180](https://github.com/openclaw/openclaw/pull/213180) fix(agents): keep emoji whole in background-run notices
- [#213959](https://github.com/openclaw/openclaw/pull/213959) fix(android): warn when a saved Gateway loses certificate trust
- [#209821](https://github.com/openclaw/openclaw/pull/209821) fix(voice-call): keep ended calls ended when the host clock steps back
- [#213027](https://github.com/openclaw/openclaw/pull/213027) fix: list the OpenRouter video models that reject a reference image
- [#214329](https://github.com/openclaw/openclaw/pull/214329) fix(googlechat): match approval origin to its space route so cards post in the requesting space
- [#211467](https://github.com/openclaw/openclaw/pull/211467) fix(skills): reject explicitly blank --skill-id/--revision instead of widening scope
- [#211552](https://github.com/openclaw/openclaw/pull/211552) fix(memory-wiki): keep hand-written frontmatter on report pages
- [#214320](https://github.com/openclaw/openclaw/pull/214320) fix(exec): offer Allow always when auto-review defers an unbindable command
- [#214157](https://github.com/openclaw/openclaw/pull/214157) fix(voice-call): honor session permissions in classic replies
- [#214293](https://github.com/openclaw/openclaw/pull/214293) fix(workers): preserve ready claims across node maintenance
- [#205484](https://github.com/openclaw/openclaw/pull/205484) fix: show what Claude says between tool calls instead of hiding it as reasoning
- [#214207](https://github.com/openclaw/openclaw/pull/214207) fix(qa): report when JSONL replay did not run
- [#214165](https://github.com/openclaw/openclaw/pull/214165) fix: preserve session permissions when spawning ACP agents
- [#214232](https://github.com/openclaw/openclaw/pull/214232) chore: check background cron jobs in release acceptance
- [#214292](https://github.com/openclaw/openclaw/pull/214292) perf(workers): keep turn receipts moving during provider inspection
- [#214284](https://github.com/openclaw/openclaw/pull/214284) fix(gateway): preserve restart wake and custody for exec-yielded runs
- [#214299](https://github.com/openclaw/openclaw/pull/214299) chore(ui): refresh control ui locales
- [#214291](https://github.com/openclaw/openclaw/pull/214291) perf(gateway): reuse READY repository sources across machine selections
- [#214304](https://github.com/openclaw/openclaw/pull/214304) fix(code-mode): mark missing MCP argument errors as network content
- [#214305](https://github.com/openclaw/openclaw/pull/214305) chore: unblock worker-turn CI after github_publish became a deferred tool
- [#213440](https://github.com/openclaw/openclaw/pull/213440) fix: keep device pairing codes out of shared logs
- [#214296](https://github.com/openclaw/openclaw/pull/214296) docs(release): audit 2026.12.4 notes against the qualified candidate
- [#214090](https://github.com/openclaw/openclaw/pull/214090) fix(whatsapp): honor removed senders for queued messages
- [#214297](https://github.com/openclaw/openclaw/pull/214297) chore: unblock CI after a deleted sessions test stayed in a test manifest
- [#214287](https://github.com/openclaw/openclaw/pull/214287) fix: honor requester sandbox requirements in script automations
- [#214106](https://github.com/openclaw/openclaw/pull/214106) fix: keep reply attachments within the configured sandbox
- [#214249](https://github.com/openclaw/openclaw/pull/214249) fix: keep quoted text intact across compactions
- [#214160](https://github.com/openclaw/openclaw/pull/214160) fix: keep paired-device replies on their saved conversation route
- [#213908](https://github.com/openclaw/openclaw/pull/213908) fix(openshell): keep host-only files out of mirrored sandboxes
- [#214277](https://github.com/openclaw/openclaw/pull/214277) fix: restore frozen tooling fixtures for release checks
- [#214262](https://github.com/openclaw/openclaw/pull/214262) fix: clear unused-export findings blocking release validation
- [#213437](https://github.com/openclaw/openclaw/pull/213437) fix(compaction): keep goals, decisions and your messages across compactions
- [#214037](https://github.com/openclaw/openclaw/pull/214037) fix: keep message actions within the trusted channel account
- [#214100](https://github.com/openclaw/openclaw/pull/214100) fix: keep Feishu comment commands tied to their sender
- [#212801](https://github.com/openclaw/openclaw/pull/212801) fix: honor Apple Foundation Models generation timeouts
- [#209714](https://github.com/openclaw/openclaw/pull/209714) fix: reopen conversation workspaces after their registry record goes missing
- [#157641](https://github.com/openclaw/openclaw/pull/157641) fix(process): preserve Cyrillic output on CP866 Windows consoles
- [#213934](https://github.com/openclaw/openclaw/pull/213934) fix: preserve ClawHub ranking and support older plugin registries
- [#214080](https://github.com/openclaw/openclaw/pull/214080) fix: preserve sender tool limits after command approvals
- [#213377](https://github.com/openclaw/openclaw/pull/213377) fix: report when path emit cannot round-trip a file
- [#208562](https://github.com/openclaw/openclaw/pull/208562) fix: open task progress settings at the card preferences
- [#213954](https://github.com/openclaw/openclaw/pull/213954) fix(slack): keep events and commands on the bound agent
- [#213957](https://github.com/openclaw/openclaw/pull/213957) fix: show the matching label in wide chat equations
- [#214236](https://github.com/openclaw/openclaw/pull/214236) fix(test): verify Daybreak denial after credential replacement
- [#213867](https://github.com/openclaw/openclaw/pull/213867) fix(state): keep the clean-close seal across agent version migrations
- [#214017](https://github.com/openclaw/openclaw/pull/214017) fix: keep node tools from replacing agent tools
- [#214158](https://github.com/openclaw/openclaw/pull/214158) fix: stop offering Retry for stopped Android messages
- [#212804](https://github.com/openclaw/openclaw/pull/212804) fix: reuse saved custom providers when rerunning setup
- [#214246](https://github.com/openclaw/openclaw/pull/214246) fix: keep plugin replies linked to the original chat message
- [#214271](https://github.com/openclaw/openclaw/pull/214271) chore(ui): refresh control ui locales
- [#213936](https://github.com/openclaw/openclaw/pull/213936) fix: honor workspace-only policy for CLI prompt images
- [#214253](https://github.com/openclaw/openclaw/pull/214253) chore(qa): check Discord queued replies link to their prompts
- [#214230](https://github.com/openclaw/openclaw/pull/214230) chore: catch broken Bonjour installs in release QA
- [#214243](https://github.com/openclaw/openclaw/pull/214243) docs: recover Git installs blocked by the update history limit
- [#214258](https://github.com/openclaw/openclaw/pull/214258) fix: limit Usage overview partition reads to the requested sessions
- [#214234](https://github.com/openclaw/openclaw/pull/214234) fix: keep chat messages answered by plugins
- [#213985](https://github.com/openclaw/openclaw/pull/213985) fix: keep exact worktree restores within their Git directory
- [#214028](https://github.com/openclaw/openclaw/pull/214028) fix: use the selected profile for audio transcription
- [#214247](https://github.com/openclaw/openclaw/pull/214247) fix: keep script follow-ups with their requester
- [#214222](https://github.com/openclaw/openclaw/pull/214222) fix: remove two unused exports that block the full release gate
- [#214245](https://github.com/openclaw/openclaw/pull/214245) fix(gateway): check voicecall requesterSessionKey as a session target
- [#213881](https://github.com/openclaw/openclaw/pull/213881) fix: reveal chat Find matches in long JSON trees
- [#208727](https://github.com/openclaw/openclaw/pull/208727) fix: return to the selected automation after editing
- [#214233](https://github.com/openclaw/openclaw/pull/214233) chore(qa): cover tool calls missed during ACP reconnect
- [#212744](https://github.com/openclaw/openclaw/pull/212744) fix: spread hourly attachment checks to leave room for chat
- [#202253](https://github.com/openclaw/openclaw/pull/202253) fix: make automation editing show one title and a named session
- [#214032](https://github.com/openclaw/openclaw/pull/214032) fix: let Windows Git installs update when the user name is long
- [#214189](https://github.com/openclaw/openclaw/pull/214189) perf(workers): bind untouched ready workspaces without rescanning
- [#214081](https://github.com/openclaw/openclaw/pull/214081) fix: shorten the Doctor step during upgrades from older releases
- [#214191](https://github.com/openclaw/openclaw/pull/214191) fix(sessions): stop copying peer replies into the sender
- [#214250](https://github.com/openclaw/openclaw/pull/214250) refactor: consolidate media task status details
- [#214022](https://github.com/openclaw/openclaw/pull/214022) fix: choose Antigravity thinking effort before the first message
- [#214226](https://github.com/openclaw/openclaw/pull/214226) chore: check 1Password SecretRefs in managed release packages
- [#214173](https://github.com/openclaw/openclaw/pull/214173) fix: keep the prompt cache warm when an agent uses a deferred tool
- [#214242](https://github.com/openclaw/openclaw/pull/214242) fix(build): keep cloud worker bootstrap import closure complete
- [#201449](https://github.com/openclaw/openclaw/pull/201449) fix: hide redundant “Message” labels in chat replies
- [#214012](https://github.com/openclaw/openclaw/pull/214012) fix: keep mention labels from changing command behavior
- [#214146](https://github.com/openclaw/openclaw/pull/214146) fix: honor the requested timeout when describing an image
- [#214192](https://github.com/openclaw/openclaw/pull/214192) fix: keep composer email-invite validation running under Node
- [#214175](https://github.com/openclaw/openclaw/pull/214175) fix(discord): keep the reply link on queued answers in first mode
- [#214166](https://github.com/openclaw/openclaw/pull/214166) fix: keep filtered-out chats pinned when dropped onto Other
- [#214150](https://github.com/openclaw/openclaw/pull/214150) fix: show both same-named bundle commands in chat
- [#214194](https://github.com/openclaw/openclaw/pull/214194) chore(ui): refresh control ui locales
- [#213974](https://github.com/openclaw/openclaw/pull/213974) fix: keep existing-session browser actions within URL policy
- [#214229](https://github.com/openclaw/openclaw/pull/214229) chore(i18n): refresh native locales
- [#214177](https://github.com/openclaw/openclaw/pull/214177) fix: stop logging a second write for policy-refused chat turns
- [#214179](https://github.com/openclaw/openclaw/pull/214179) fix: keep worker transcript tests isolated after fixture teardown
- [#214202](https://github.com/openclaw/openclaw/pull/214202) fix: reuse the session prompt for scheduled memory saves
- [#214092](https://github.com/openclaw/openclaw/pull/214092) fix: let installer restarts wait for Gateway startup maintenance
- [#214133](https://github.com/openclaw/openclaw/pull/214133) fix: let updates continue past an exhausted audit archive
- [#214200](https://github.com/openclaw/openclaw/pull/214200) fix(plugins): read bundle MCP servers into the capability consent surface
- [#213926](https://github.com/openclaw/openclaw/pull/213926) fix: restore stopped Quick Chat replies after reconnecting
- [#214162](https://github.com/openclaw/openclaw/pull/214162) fix: keep tool summaries out of queued replies when verbosity is off
- [#214170](https://github.com/openclaw/openclaw/pull/214170) fix(ui): keep model, effort, and speed together on mobile
- [#212424](https://github.com/openclaw/openclaw/pull/212424) fix: save Apple Foundation Models as a utility model on login
- [#213882](https://github.com/openclaw/openclaw/pull/213882) fix: keep out-of-hours automation ticks out of run history
- [#213925](https://github.com/openclaw/openclaw/pull/213925) fix: keep unread WhatsApp group messages when a queued mention is dropped
- [#212738](https://github.com/openclaw/openclaw/pull/212738) fix(voice-call): use each number's TTS voice for streaming calls
- [#213958](https://github.com/openclaw/openclaw/pull/213958) fix: return to the selected message after retrying earlier history
- [#203709](https://github.com/openclaw/openclaw/pull/203709) fix: link missing coding apps to setup instructions
- [#213651](https://github.com/openclaw/openclaw/pull/213651) fix: mask known MCP credentials without changing unrelated diagnostics
- [#200274](https://github.com/openclaw/openclaw/pull/200274) feat(ui): show backups in Settings instead of Systems
- [#213903](https://github.com/openclaw/openclaw/pull/213903) fix: let readers scroll wide inline math in chat
- [#214068](https://github.com/openclaw/openclaw/pull/214068) fix: show answers to /btw questions in Android chat
- [#214186](https://github.com/openclaw/openclaw/pull/214186) fix(gateway): preserve cloud dispatch during first-turn initialization
- [#214185](https://github.com/openclaw/openclaw/pull/214185) perf(gateway): avoid repeat source lookups for ready cloud sessions
- [#197587](https://github.com/openclaw/openclaw/pull/197587) fix(ui): sidebar loads older sessions when a session list is collapsed
- [#208723](https://github.com/openclaw/openclaw/pull/208723) fix: open Saved accounts from the chat model picker
- [#213969](https://github.com/openclaw/openclaw/pull/213969) fix: distinguish command palette inventory failures from no matches
- [#213820](https://github.com/openclaw/openclaw/pull/213820) fix(gateway): keep WebChat requests responsive while session projections rebuild
- [#214025](https://github.com/openclaw/openclaw/pull/214025) fix: keep fractions intact when copying selected chat text
- [#214181](https://github.com/openclaw/openclaw/pull/214181) fix(workers): admit attested turns without provider inspection
- [#214129](https://github.com/openclaw/openclaw/pull/214129) fix: allow safe recovery of CrabBox staging after the wrapper is killed
- [#214149](https://github.com/openclaw/openclaw/pull/214149) fix(acp): show tools that ran while the editor was disconnected
- [#203303](https://github.com/openclaw/openclaw/pull/203303) fix: keep background handoffs out of chat reply errors
- [#214030](https://github.com/openclaw/openclaw/pull/214030) fix: keep MCP event automations receiving new optional fields after renewal
- [#212725](https://github.com/openclaw/openclaw/pull/212725) fix(whatsapp): explain failed media replies without logging private errors
- [#214110](https://github.com/openclaw/openclaw/pull/214110) fix: explain how to retry a foreground Gateway update
- [#214139](https://github.com/openclaw/openclaw/pull/214139) chore(ui): refresh control ui locales
- [#214000](https://github.com/openclaw/openclaw/pull/214000) fix: keep Google Live Talk open when the model speaks again after a finished response
- [#198416](https://github.com/openclaw/openclaw/pull/198416) fix(node): warn when MSIX computer control targets an isolated desktop
- [#212703](https://github.com/openclaw/openclaw/pull/212703) fix(cli): report written TTS metadata and correct the voice-note example
- [#214151](https://github.com/openclaw/openclaw/pull/214151) improve: avoid rescanning open portals in the Pages menu
- [#213353](https://github.com/openclaw/openclaw/pull/213353) fix: keep nested subagents closer to their parent
- [#213770](https://github.com/openclaw/openclaw/pull/213770) fix(agents): recover from superseded prepared model runtime publication mid-turn
- [#214015](https://github.com/openclaw/openclaw/pull/214015) fix(agents): preserve fast-mode tier and boundary cache key on settled forks
- [#214014](https://github.com/openclaw/openclaw/pull/214014) fix: keep installed ClawHub skills marked when opened from chat
- [#214116](https://github.com/openclaw/openclaw/pull/214116) fix: run Convex channel QA on Pond with protected credentials
- [#210416](https://github.com/openclaw/openclaw/pull/210416) fix(ui): open standalone ask/approve push targets in a new tab (#210406)
- [#214131](https://github.com/openclaw/openclaw/pull/214131) fix: keep loaded Workboard cards visible after starting agents
- [#212447](https://github.com/openclaw/openclaw/pull/212447) fix: keep SOUL.md inline on template detail pages
- [#214020](https://github.com/openclaw/openclaw/pull/214020) fix(usage): keep deleted spend in every usage report and sum restricted views in SQL
- [#201828](https://github.com/openclaw/openclaw/pull/201828) fix: stop warning that Fast is unavailable when it was served
- [#213941](https://github.com/openclaw/openclaw/pull/213941) fix: clarify how to reset an empty Sessions search
- [#188791](https://github.com/openclaw/openclaw/pull/188791) fix(ui): recover focused Gateway desktops when Host Desktop is off
- [#213792](https://github.com/openclaw/openclaw/pull/213792) fix: start the macOS Gateway after moving an nvm install with a pinned Node
- [#214148](https://github.com/openclaw/openclaw/pull/214148) fix(failover): classify HTTP 401 wrapping upstream 5xx/overload as transient
- [#212736](https://github.com/openclaw/openclaw/pull/212736) fix(talk): stop promising follow-up when a voice consult has no answer
- [#201007](https://github.com/openclaw/openclaw/pull/201007) fix: stop telling group members to fix the gateway's model setup
- [#214009](https://github.com/openclaw/openclaw/pull/214009) fix: run agent_end hooks for external ACP harness turns
- [#213386](https://github.com/openclaw/openclaw/pull/213386) improve: skip hidden filter counts when selecting Workboard cards
- [#213821](https://github.com/openclaw/openclaw/pull/213821) fix(ui): wait for resumed background sessions to finish
- [#214145](https://github.com/openclaw/openclaw/pull/214145) fix(agents): keep a split turn's tool progress last after mid-turn compaction
- [#213120](https://github.com/openclaw/openclaw/pull/213120) fix(auto-reply): record follow-up admission when steering fails before handoff
- [#214153](https://github.com/openclaw/openclaw/pull/214153) chore(i18n): refresh native locales
- [#213780](https://github.com/openclaw/openclaw/pull/213780) fix(gateway): defer user-turn persistence until before_agent_run passes
- [#214114](https://github.com/openclaw/openclaw/pull/214114) fix(android): keep the forked prompt when switching chats
- [#213817](https://github.com/openclaw/openclaw/pull/213817) ci: skip the unused full build in the OpenShell E2E job
- [#214134](https://github.com/openclaw/openclaw/pull/214134) feat: attribute outbound HTTP bodies in Gateway diagnostics
- [#213990](https://github.com/openclaw/openclaw/pull/213990) fix: keep child chats visible when expanding a pin in Show all agents
- [#213994](https://github.com/openclaw/openclaw/pull/213994) fix: explain how to pair a browser without forwarding a code
- [#214109](https://github.com/openclaw/openclaw/pull/214109) fix: keep a Quick Chat retry with its original agent
- [#214082](https://github.com/openclaw/openclaw/pull/214082) fix: show Move to cloud for pinned chats outside the sidebar page
- [#214072](https://github.com/openclaw/openclaw/pull/214072) fix: keep earlier user quotes across compactions
- [#213892](https://github.com/openclaw/openclaw/pull/213892) fix: explain what memory backfill rollback removes
- [#210892](https://github.com/openclaw/openclaw/pull/210892) docs: show visual PR proof in side-by-side tables
- [#214054](https://github.com/openclaw/openclaw/pull/214054) fix: show messages from other sessions in the participant bubble
- [#208008](https://github.com/openclaw/openclaw/pull/208008) fix: show agent names when a session link has multiple matches
- [#208722](https://github.com/openclaw/openclaw/pull/208722) fix: browse folders from the selected New Session project

#### 🐛 New Issues
- [#214065](https://github.com/openclaw/openclaw/issues/214065) [Feature]: Offer matching saved secrets when connecting a model or service in the Control UI `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬7
- [#213920](https://github.com/openclaw/openclaw/issues/213920) [Bug]: acpx native harness turns hit 360s reply watchdog, fail without transcript recorder on session-events, and break non-ACP fallbacks `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬6
- [#214279](https://github.com/openclaw/openclaw/issues/214279) macOS app: no menu bar icon or window after launch; startup aborts on its own pending Gateway update trial (re-seeded every launch) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `P0` 💬4
- [#214327](https://github.com/openclaw/openclaw/issues/214327) [Bug]: Owner messages sent during a subagent-completion turn in a DM are never answered; `message` is offered but refused in that turn (2026.12.2) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬3
- [#213874](https://github.com/openclaw/openclaw/issues/213874) [Bug]: Root MEMORY.md exclusion from bootstrap is unobservable (no /context field, no doctor finding, undocumented Windows log path) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬3
- [#214105](https://github.com/openclaw/openclaw/issues/214105) [Bug]: kind:command cron non-zero exit does not request its configured failureAlert (2026.11.10 regression) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#214290](https://github.com/openclaw/openclaw/issues/214290) Control UI: confirming /usage from the slash menu silently applies the first arg option (off) instead of running the bare command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-live-repro` 💬3
- [#214263](https://github.com/openclaw/openclaw/issues/214263) Update failure: update (2026.12.3) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#213783](https://github.com/openclaw/openclaw/issues/213783) Windows: OpenClaw 2026.11.12 reauthorization via Sign in with ChatGPT fails with invalid_authorize_client `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:auth-provider` `P0` 💬3
- [#214164](https://github.com/openclaw/openclaw/issues/214164) [Bug]: OpenRouter decision models lose `inference.decision` when runtime route supplies `openai-completions` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#213940](https://github.com/openclaw/openclaw/issues/213940) [Feature]: Simplify Windows onboarding and gateway setup `enhancement` `P2` `impact:ux-friction` 💬3
- [#213791](https://github.com/openclaw/openclaw/issues/213791) Feature: provider content-filter recovery — quarantine-and-retry for sessions poisoned by gateway-level content moderation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#214417](https://github.com/openclaw/openclaw/issues/214417) [Bug]: Control UI retries cron.acknowledgeFailure for a deleted automation on every connection, forever `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬2
- [#214330](https://github.com/openclaw/openclaw/issues/214330) Moonshot CN onboarding writes empty models.providers.moonshot.models[], making Kimi unresolvable `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬2
- [#214412](https://github.com/openclaw/openclaw/issues/214412) [Bug]: Live `session_state` turns are invisible to `sessions.describe` and `sessions.list` because `runInDetachedAsyncContext` drops the Gateway context resolver `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#214136](https://github.com/openclaw/openclaw/issues/214136) Talk consult fails on a Postgres-backed Gateway: talk.client.toolCall returns INVALID_REQUEST "PostgreSQL connections must run in a worker" `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#214147](https://github.com/openclaw/openclaw/issues/214147) gateway install still fails with "Managed service artifacts changed during publication" on Fedora Atomic (btrfs), 2026.12.3, no user-level drop-ins `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` 💬2
- [#214272](https://github.com/openclaw/openclaw/issues/214272) [Feature]: Trust official plugins loaded from Nix store paths with verified provenance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#214219](https://github.com/openclaw/openclaw/issues/214219) Mattermost: turns started by a button click get no progress streaming (streaming.mode: progress) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#214102](https://github.com/openclaw/openclaw/issues/214102) claude-cli backend: empty_response thrown despite exitCode=0 and 60-70KB stdout, only on image-attachment turns with a trailing tool call `P2` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬2
- [#214135](https://github.com/openclaw/openclaw/issues/214135) Starting an unloaded macOS Gateway enables login startup and respawn when the plist omits both keys `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬2
- [#214087](https://github.com/openclaw/openclaw/issues/214087) MCP loopback: capability reads after the first `await` in tool resolution fail with "Session capability metadata requires worker preparation" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬2
- [#214029](https://github.com/openclaw/openclaw/issues/214029) Update failure: runtime-artifact-publication (2026.10.5) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#214039](https://github.com/openclaw/openclaw/issues/214039) Update failure: requested (2026.12.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#213948](https://github.com/openclaw/openclaw/issues/213948) [Feature]: WhatsApp: support WhatsApp's official third-party agents feature (API key) as a connection mode `enhancement` `P3` 💬1
- [#214007](https://github.com/openclaw/openclaw/issues/214007) Isolated cron agent turns on acp-antigravity deny shell and writes despite nativeRuntimeConsent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:security` 💬2
- [#214006](https://github.com/openclaw/openclaw/issues/214006) Hidden subagent cwd is not passed to native ACP runtimes (acp-antigravity) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213750](https://github.com/openclaw/openclaw/issues/213750) [Bug]: Feishu streaming card shows the final answer twice when a hidden plan-completion-check continuation ends with NO_REPLY (2026.11.13) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#213825](https://github.com/openclaw/openclaw/issues/213825) [Bug]: agent git shim fails on macOS 12 (no realpath) — "no native Git executable found" `bug` `no-stale` `bug:behavior` `P2` 💬2
- [#213843](https://github.com/openclaw/openclaw/issues/213843) A forked Claude agent misses a screenshot sent while a built-in chat is working `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬2
- [#214466](https://github.com/openclaw/openclaw/issues/214466) [Bug]: Retry earlier messages loses the original selected through Replying to `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214294](https://github.com/openclaw/openclaw/issues/214294) [Bug]: Windows npm installer exits 1 while the replacement Gateway runs SQLite startup maintenance `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214458](https://github.com/openclaw/openclaw/issues/214458) Deepgram transcription ignores a pinned --model when provider options contain model `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#214085](https://github.com/openclaw/openclaw/issues/214085) [Feature]: Confirm or undo gesture for instantly-applied Control UI settings toggles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214459](https://github.com/openclaw/openclaw/issues/214459) SQLite `session context snapshot read` holds 1–10 s on long-lived sessions (20k–99k rows, follow-up to #181084) `P2` `impact:ux-friction` `clawsweeper:bulk-filed` 💬1
- [#214443](https://github.com/openclaw/openclaw/issues/214443) [Bug]: One-shot reminders held by quiet hours are dropped as stale when the window opens `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214456](https://github.com/openclaw/openclaw/issues/214456) Windows: local skill installs reject .\ and ..\ relative paths `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214457](https://github.com/openclaw/openclaw/issues/214457) [Bug]: 2026.12.4 gateway crash-loops on cold start: 300000 ms main-thread stall recovery SIGKILLs startup still in config source projection (large openclaw.json) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` `P0` 💬1
- [#214419](https://github.com/openclaw/openclaw/issues/214419) Restore separate model and effort controls in the mobile chat composer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#214454](https://github.com/openclaw/openclaw/issues/214454) Update failure: package-update (2026.11.2) `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#214341](https://github.com/openclaw/openclaw/issues/214341) [Bug]: gateway install leaves openclaw off PATH when HOME is a directory symlink `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#214409](https://github.com/openclaw/openclaw/issues/214409) Telegram: reactions to the bot's own text replies are dropped in forum topics and land in the base DM session in threaded private chats `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214442](https://github.com/openclaw/openclaw/issues/214442) [Bug]: models status --probe picks google/gemini-4-argon for Google OAuth profiles when no google/* default model is configured, causing false status: auth `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214352](https://github.com/openclaw/openclaw/issues/214352) Automations: offer to start the agent only when its command's output changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#214403](https://github.com/openclaw/openclaw/issues/214403) Update failure: database-schema-preflight (2026.11.2) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#214450](https://github.com/openclaw/openclaw/issues/214450) Control UI chat: LaTeX math is not rendered (no KaTeX/MathJax support) `P3` `impact:ux-friction` 💬1
- [#214431](https://github.com/openclaw/openclaw/issues/214431) [Feature]: Make the Sessions page a scannable list with bulk archive and group/person filters `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214447](https://github.com/openclaw/openclaw/issues/214447) [Bug]: A fresh Slack DM burst repeats current input as history and loses earlier context `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214407](https://github.com/openclaw/openclaw/issues/214407) [Bug]: Resuming a grandchild returns a private worker's waiting reply instead of its finished review `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214220](https://github.com/openclaw/openclaw/issues/214220) [Feature]: Avoid recomputing unchanged UI audit measurements during Git updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214396](https://github.com/openclaw/openclaw/issues/214396) Pinning an image model ignores its configured file size limit `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214340](https://github.com/openclaw/openclaw/issues/214340) Compact chat effort slider cannot be changed with the mouse `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214309](https://github.com/openclaw/openclaw/issues/214309) Archived sessions.get can report empty history while preparing a cold session row `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214398](https://github.com/openclaw/openclaw/issues/214398) Bug: queued Discord answers lose their reply link in all mode `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214344](https://github.com/openclaw/openclaw/issues/214344) Control UI inline widgets appear only after generation finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214429](https://github.com/openclaw/openclaw/issues/214429) Move a running step-by-step skill to the background and keep chatting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#214376](https://github.com/openclaw/openclaw/issues/214376) install.sh --verify reports success for a disabled Gateway after systemd exhausts restarts `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214430](https://github.com/openclaw/openclaw/issues/214430) [Bug]: Codex Knowledge import routes knowledge_status to setup helper instead of native tools `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#214321](https://github.com/openclaw/openclaw/issues/214321) Pinned image descriptions ignore configured timeouts and stop after 30 seconds `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214402](https://github.com/openclaw/openclaw/issues/214402) Mobile model picker loses draft focus after searching and switching tabs `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214316](https://github.com/openclaw/openclaw/issues/214316) Linux Quick Chat hides saved failures after reconnecting `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214117](https://github.com/openclaw/openclaw/issues/214117) Rerunning the Windows installer moves a Gateway off its custom port `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214422](https://github.com/openclaw/openclaw/issues/214422) [Bug]: Side chat answers non-English questions in English (or randomly mixed) because its prompt hardcodes American English `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#214411](https://github.com/openclaw/openclaw/issues/214411) iOS: Cached history waits for unrelated work when switching chats `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#214418](https://github.com/openclaw/openclaw/issues/214418) [Bug]: Core OpenAI-compatible speech helper has no isConfiguredAsync, so every Gateway start logs the SpeechProviderPlugin.isConfigured deprecation (OpenRouter, DeepInfra) `bug` `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#214410](https://github.com/openclaw/openclaw/issues/214410) Dependency checks fail on main for an unused process registry export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214267](https://github.com/openclaw/openclaw/issues/214267) [Bug]: OpenClaw helper rejects working OpenAI inference when implicit Codex is absent from plugins.allow `P2` `clawsweeper:needs-live-repro` `impact:auth-provider` `issue-rating: 🐚 platinum hermit` 💬1
- [#214404](https://github.com/openclaw/openclaw/issues/214404) [Feature]: pass requester into the after_tool_call hook context `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214399](https://github.com/openclaw/openclaw/issues/214399) [Bug]: Skill Workshop learning state pill overlaps hub tab labels on phones in the native apps `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214400](https://github.com/openclaw/openclaw/issues/214400) iOS cold launch blocks the main thread on EventKit and Keychain reads `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214405](https://github.com/openclaw/openclaw/issues/214405) [Feature]: message_sent hook: expose all provider message ids for a multi-part reply `P2` `impact:other` 💬1
- [#214355](https://github.com/openclaw/openclaw/issues/214355) Slack DM debouncing drops rich-text content or the preceding message `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214391](https://github.com/openclaw/openclaw/issues/214391) Mobile Models list is squeezed by the compact Effort & Speed panel height `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214356](https://github.com/openclaw/openclaw/issues/214356) ACP reconnect rejects indented Claude CLI replies as rewritten `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214361](https://github.com/openclaw/openclaw/issues/214361) Unsupported Daybreak requests become retryable connection errors `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214366](https://github.com/openclaw/openclaw/issues/214366) [Bug]: Telegram CI shard fails before collection when worker compiler exits 139 `bug` `P2` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` 💬1
- [#214387](https://github.com/openclaw/openclaw/issues/214387) Native acp-antigravity chat: every tool call needs a human allow-once, so unattended runs fail `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#214251](https://github.com/openclaw/openclaw/issues/214251) [Feature]: iOS chat: long replies need a reading rhythm `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214140](https://github.com/openclaw/openclaw/issues/214140) [Feature]: Comment on the open image in iOS chat `P2` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬1
- [#214308](https://github.com/openclaw/openclaw/issues/214308) Gateway loses restart handoff and boot outcome after npm replaces its live package `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214331](https://github.com/openclaw/openclaw/issues/214331) [Bug]: Editing a running interval watcher loses its immediate condition check `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214333](https://github.com/openclaw/openclaw/issues/214333) Automations agent deletes a newly created job after omitted toolsAllow becomes wildcard `P2` `impact:data-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#214378](https://github.com/openclaw/openclaw/issues/214378) [Feature]: Show what made the chat's context grow `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#213784](https://github.com/openclaw/openclaw/issues/213784) [Bug]: Deferred tool hints omit hard input constraints, so agents learn the rules only from rejection errors `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214357](https://github.com/openclaw/openclaw/issues/214357) Local audio transcription fails when a media model's bearer token uses a SecretRef `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#214362](https://github.com/openclaw/openclaw/issues/214362) [Feature]: Generate session titles at the same low temperature as other utility tasks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#214367](https://github.com/openclaw/openclaw/issues/214367) Automation pending-save E2E expects outdated browser history `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214195](https://github.com/openclaw/openclaw/issues/214195) macOS npm installer can restart the Gateway before package replacement finishes `P2` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#214325](https://github.com/openclaw/openclaw/issues/214325) [Bug]: Pinned chat loses its children and disclosure after a failed Involving me lookup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214348](https://github.com/openclaw/openclaw/issues/214348) [Bug]: Detached cron script plugin tool factories lack the current-invocation assertion `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214350](https://github.com/openclaw/openclaw/issues/214350) [Feature]: Reuse unchanged compressed assets in opt-in Control UI source builds `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214354](https://github.com/openclaw/openclaw/issues/214354) [Bug]: Control UI: 💬1
- [#214217](https://github.com/openclaw/openclaw/issues/214217) Knowledge: Learn from Memory repeats the first import's save counts on unchanged reruns `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#214347](https://github.com/openclaw/openclaw/issues/214347) [Bug]: At verbose `on`, tool rows show no process: `Exec` with no title in channels, no per-tool emoji on Feishu, `{}` in the TUI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#214208](https://github.com/openclaw/openclaw/issues/214208) The first of two quick Slack DMs can go unanswered when both reach one model call `P2` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#214336](https://github.com/openclaw/openclaw/issues/214336) Verify shared credential ownership and fallback for native child sessions in 2026.11.12 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#214343](https://github.com/openclaw/openclaw/issues/214343) [Feature]: Docs: list a few more hosted Mac options next to MacStadium `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214332](https://github.com/openclaw/openclaw/issues/214332) [Bug]: Session observer publishes a model-invented `planProgress` when the run has no plan `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214322](https://github.com/openclaw/openclaw/issues/214322) [Bug]: Published-driver update cell in legacy SQLite mode fails before the update on released drivers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214261](https://github.com/openclaw/openclaw/issues/214261) Chat hides user-facing Claude updates between tool calls `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214315](https://github.com/openclaw/openclaw/issues/214315) Gateway timeout-recovery E2E waits for retired compaction `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214204](https://github.com/openclaw/openclaw/issues/214204) QA Lab JSONL replay reports passes without running either runtime `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214313](https://github.com/openclaw/openclaw/issues/214313) [Bug]: Mobile model picker favorites overlap context controls `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214310](https://github.com/openclaw/openclaw/issues/214310) New Session spacing test expects the mobile model picker to close on selection `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214201](https://github.com/openclaw/openclaw/issues/214201) [Bug]: LanceDB auto-capture stores a recall question as a preference `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214300](https://github.com/openclaw/openclaw/issues/214300) Automation stale-save E2E expects the legacy URL after opening Settings `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` 💬1
- [#214298](https://github.com/openclaw/openclaw/issues/214298) Allow mobile setup codes to enroll node-only with a pre-approved command allowlist `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#214213](https://github.com/openclaw/openclaw/issues/214213) Compaction drops quoted text with CRLF or Unicode line breaks and trims verbatim whitespace `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214283](https://github.com/openclaw/openclaw/issues/214283) [Bug]: 2026.12.3 failed hot-reload rollback leaves Signal/Slack dead, and the self-restart is refused ("restart preflight failed: PluginInstanceUnavailableError: Plugin signal was reloaded or disabled") `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#214252](https://github.com/openclaw/openclaw/issues/214252) [Bug]: Tool repeat guard misses identical exec commands when only description alternates (2026.12.3) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#214274](https://github.com/openclaw/openclaw/issues/214274) Usage: one long SQLite transcript can exhaust the cost refresh worker heap `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214260](https://github.com/openclaw/openclaw/issues/214260) Chat cannot reopen a conversation workspace after its registry entry goes missing `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213913](https://github.com/openclaw/openclaw/issues/213913) Plugin search reverses ClawHub’s first result when the limit increases from 1 to 2 `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214280](https://github.com/openclaw/openclaw/issues/214280) Update failure: staging (2026.12.1) `P2` `impact:ux-friction` 💬1
- [#213938](https://github.com/openclaw/openclaw/issues/213938) Chat Find scrolls to the wrong end of a wide display equation `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214138](https://github.com/openclaw/openclaw/issues/214138) [Bug]: Android offers Retry for a message that was stopped from another client `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#214239](https://github.com/openclaw/openclaw/issues/214239) [Bug]: Plugin replies can point to an unavailable original in Control UI `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214256](https://github.com/openclaw/openclaw/issues/214256) Usage overview reads cached partition data outside the requested page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214187](https://github.com/openclaw/openclaw/issues/214187) Gateway loses the user's message when a plugin handles the reply `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214018](https://github.com/openclaw/openclaw/issues/214018) Audio transcription uses the provider-wide key instead of the profile selected for the model `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#214266](https://github.com/openclaw/openclaw/issues/214266) Make other agents discoverable from the New Session avatar `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#214265](https://github.com/openclaw/openclaw/issues/214265) The portal chooser leaves less room for desktop previews `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214264](https://github.com/openclaw/openclaw/issues/214264) Deep dreaming consolidation silently falls back to append-only when the model call exceeds the fixed 60s timeout `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#214196](https://github.com/openclaw/openclaw/issues/214196) [Bug]: Two test-only re-exports block the full release gate on main `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213846](https://github.com/openclaw/openclaw/issues/213846) Chat Find leaves matching fields offscreen in the JSON Tree `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#214031](https://github.com/openclaw/openclaw/issues/214031) Windows: updating a Git install fails when the user name is long `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#213899](https://github.com/openclaw/openclaw/issues/213899) Control UI: cannot select thinking level before the first message in a new Antigravity ACP chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#214244](https://github.com/openclaw/openclaw/issues/214244) [Bug]: Windows companion Exec Policy allowlist never matches (any pattern form) — every exec prompts unless Hub Default=Allow (2026.12.1) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#213847](https://github.com/openclaw/openclaw/issues/213847) Android sends an offline slash command after reconnect without a Retry tap `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214141](https://github.com/openclaw/openclaw/issues/214141) Image description ignores --timeout-ms when the configured model entry has a timeout `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214227](https://github.com/openclaw/openclaw/issues/214227) [Feature]: Summarize opaque SQLite warnings in backup output `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#214190](https://github.com/openclaw/openclaw/issues/214190) [Bug]: Composer email-invite test fails in the Node release gate `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#214241](https://github.com/openclaw/openclaw/issues/214241) Docker seed CI cannot pack OpenClaw: missing dist/lib/tooling-dependencies.mjs `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214235](https://github.com/openclaw/openclaw/issues/214235) iOS: dictated words should go into the composer field, not a separate card `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214163](https://github.com/openclaw/openclaw/issues/214163) Discord: queued answers in an existing thread lose their native reply link in first mode `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214152](https://github.com/openclaw/openclaw/issues/214152) Control UI: dragging a filtered-out pin onto Other removes it for group editors `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214137](https://github.com/openclaw/openclaw/issues/214137) Enabling two Cursor bundles with a triage command hides the second command from chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214215](https://github.com/openclaw/openclaw/issues/214215) Realtime voice delegation consult fails on SqliteSessionMutationConflictError (session-entry.patch) instead of re-reading and retrying `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#214161](https://github.com/openclaw/openclaw/issues/214161) A refused Gateway chat turn logs a transcript writer-claim error after saving its notice `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#213898](https://github.com/openclaw/openclaw/issues/213898) Control UI: automatic chat titles fail with Antigravity ACP while non-ACP chats are named normally `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#214034](https://github.com/openclaw/openclaw/issues/214034) Linux installer reports a failed Gateway restart after a healthy npm upgrade `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#214053](https://github.com/openclaw/openclaw/issues/214053) [Bug]: Crestodian `audit-logs` migration refuses when the sanitized companion is truncated, blocking official updates through 2026.12.3 `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214203](https://github.com/openclaw/openclaw/issues/214203) Update failure: runtime-verification-failed (2026.9.3) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#213890](https://github.com/openclaw/openclaw/issues/213890) Linux Quick Chat keeps stale text and “Interrupted” when another client stops the reply while it is offline `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214124](https://github.com/openclaw/openclaw/issues/214124) acpx + followup-turn-execution: raw ACP tool_call/shell lines leak into Control UI (even on NO_REPLY) and external channels on queued followups with verbose=off `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#213794](https://github.com/openclaw/openclaw/issues/213794) [Bug]: Active-hours automation skips are still persisted as status='failed' in task_runs because the released status vocabulary has no 'skipped' value `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213877](https://github.com/openclaw/openclaw/issues/213877) WhatsApp loses unread group context when a queued mention is evicted `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213871](https://github.com/openclaw/openclaw/issues/213871) Wide inline fractions are cut off in narrow chat replies `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214043](https://github.com/openclaw/openclaw/issues/214043) Android chat shows the /btw question but not its answer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214010](https://github.com/openclaw/openclaw/issues/214010) [Bug]: Copying a chat selection in WebKit duplicates the digits of a fraction `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214113](https://github.com/openclaw/openclaw/issues/214113) CrabBox staging cannot recover after SIGKILL even when the admitted writer tree has been reaped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#214132](https://github.com/openclaw/openclaw/issues/214132) ACP editor misses a file read and its output when the entire tool call happens while disconnected `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214184](https://github.com/openclaw/openclaw/issues/214184) Automations: let a repeating (`every` / `cron`) job end, with a deadline or run limit like plugin-command schedules have `P3` `impact:other` 💬1
- [#214024](https://github.com/openclaw/openclaw/issues/214024) MCP event automations reject a provider’s new optional field after webhook renewal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214084](https://github.com/openclaw/openclaw/issues/214084) A failed foreground Gateway upgrade gives conflicting recovery steps `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214174](https://github.com/openclaw/openclaw/issues/214174) [Bug]: 2026.9.37 Git installs cannot update to dev main when the history inventory exceeds 16 MiB `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#214168](https://github.com/openclaw/openclaw/issues/214168) Wiki lint reports external Markdown links and images as missing vault pages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214121](https://github.com/openclaw/openclaw/issues/214121) Control UI: nested subagent rows are spaced like independent runs on desktop `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214119](https://github.com/openclaw/openclaw/issues/214119) Workboard hides cards from later pages after Start agents `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214154](https://github.com/openclaw/openclaw/issues/214154) [Bug]: acpx loadModelCatalog spawns a new agy acp process and leaks a persistent conversation on every catalog probe `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#213856](https://github.com/openclaw/openclaw/issues/213856) [Feature]: Context menu for automations in the sidebar `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#213961](https://github.com/openclaw/openclaw/issues/213961) [Bug]: extensions/acpx native harness fires before_prompt_build without ever calling agent_end `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214036](https://github.com/openclaw/openclaw/issues/214036) TUI loses its saved pairing when switching between two Gateway paths over SSH `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213854](https://github.com/openclaw/openclaw/issues/213854) [Bug]: Background session completion notice appears before the task finishes `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#214123](https://github.com/openclaw/openclaw/issues/214123) [Bug]: claude-cli: tools.fs.workspaceOnly blocks reading every non-workspace skill (Knowledge scribes silently fail); #82397 fix missing on the loopback MCP path `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214097](https://github.com/openclaw/openclaw/issues/214097) Android: switching chats during “Fork from here” leaves the new chat’s composer empty `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214144](https://github.com/openclaw/openclaw/issues/214144) OpenShell E2E spends time building unused distribution artifacts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214143](https://github.com/openclaw/openclaw/issues/214143) Bug: MCP hot reload leaves cleanup unconfirmed on 2026.12.2; internal restarts do not recover `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:session-state` 💬1
- [#213979](https://github.com/openclaw/openclaw/issues/213979) [Bug]: Expanding an old pinned chat in Show all agents hides its grouped child `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214098](https://github.com/openclaw/openclaw/issues/214098) Linux Quick Chat retries a message with a different agent after losing its acknowledgment `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214078](https://github.com/openclaw/openclaw/issues/214078) Control UI: off-page pinned chat omits Move to cloud from its sidebar menu `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214069](https://github.com/openclaw/openclaw/issues/214069) Second compaction drops an earlier user quote even when it still fits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214044](https://github.com/openclaw/openclaw/issues/214044) Control UI: Chat messages from other sessions use a different bubble than participant messages `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬1
- [#214095](https://github.com/openclaw/openclaw/issues/214095) Slack drops a forwarded quote when a follow-up DM joins the same turn `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#213855](https://github.com/openclaw/openclaw/issues/213855) Assistant sidebar header doesn't match the macOS title bar `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#214086](https://github.com/openclaw/openclaw/issues/214086) Linux installer reports a successful upgrade while a disabled Gateway is crash-looping `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#214071](https://github.com/openclaw/openclaw/issues/214071) Image description fails with a per-model Authorization SecretRef unless --model is passed `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#214038](https://github.com/openclaw/openclaw/issues/214038) Fallback model uses the provider API key instead of its named account `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#214108](https://github.com/openclaw/openclaw/issues/214108) Control UI: /usage cost argument is silently ignored — local command executor drops the argument and the card never shows cost `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213823](https://github.com/openclaw/openclaw/issues/213823) ACPX state migration moves the whole <workspace>/state directory, not only ACPX sessions `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214062](https://github.com/openclaw/openclaw/issues/214062) Control UI tests leave child-roster retries running into the GuestWelcome test `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#214013](https://github.com/openclaw/openclaw/issues/214013) [Bug]: A stopped macOS Gateway starts the old npm version after switching to Bun `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#214063](https://github.com/openclaw/openclaw/issues/214063) Repairing a failed interval watcher can delay its first check by nearly an hour `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214008](https://github.com/openclaw/openclaw/issues/214008) [Bug]: Parent receives a private child’s placeholder instead of its final summary after a grandchild finishes `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#213987](https://github.com/openclaw/openclaw/issues/213987) Usage JSON reports a 95th-percentile turn latency below its minimum `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214027](https://github.com/openclaw/openclaw/issues/214027) ACP editor misses the result of a tool that finishes while disconnected `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214023](https://github.com/openclaw/openclaw/issues/214023) [Bug]: Control UI shows a session as idle while it waits for a background command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#213844](https://github.com/openclaw/openclaw/issues/213844) [Bug]: macOS app update rejects migratable single-file config before Gateway cutover `bug` `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213995](https://github.com/openclaw/openclaw/issues/213995) Tooltip Escape browser test positions the preview before its opening animation settles `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213951](https://github.com/openclaw/openclaw/issues/213951) A revoked saved Anthropic key blocks chat with a replacement provider API key `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213853](https://github.com/openclaw/openclaw/issues/213853) Control UI: Chat messages from other sessions can show more than two lines by default `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#214002](https://github.com/openclaw/openclaw/issues/214002) [Bug]: cron command/script announcements reach channel plugins without sessionKey (agentTurn passes it) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213984](https://github.com/openclaw/openclaw/issues/213984) Linux installer reports a successful upgrade while the Gateway is in a systemd restart loop `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213991](https://github.com/openclaw/openclaw/issues/213991) Paired node fails to reconnect when the same IPv6 address is written in full `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213800](https://github.com/openclaw/openclaw/issues/213800) iOS Search misses a matching chat after reconnect until the query changes `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#213949](https://github.com/openclaw/openclaw/issues/213949) Rerunning the Linux installer from a second npm prefix can leave a running Gateway stopped `P1` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` `maturity:stable` 💬1
- [#213950](https://github.com/openclaw/openclaw/issues/213950) Running Gateway skips retired plugin cleanup when npm replaces its installed package `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#213992](https://github.com/openclaw/openclaw/issues/213992) Published 9.x upgrade spends over four minutes in post-plugin Doctor on main `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#213971](https://github.com/openclaw/openclaw/issues/213971) Wear OS won’t send another message after missing a reply timeout `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213968](https://github.com/openclaw/openclaw/issues/213968) Claude CLI fork loses the pasted screenshot after the parent model falls back `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213751](https://github.com/openclaw/openclaw/issues/213751) Shell upgrade can exit while the replacement Gateway is migrating SQLite `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213901](https://github.com/openclaw/openclaw/issues/213901) ACP editors miss command approval requests raised while disconnected `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213929](https://github.com/openclaw/openclaw/issues/213929) Google decision_evaluate reports an invalid API key as unsupported input `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#213963](https://github.com/openclaw/openclaw/issues/213963) iOS: Draft avatar overlaps the history error in a new chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213942](https://github.com/openclaw/openclaw/issues/213942) A deferred system notice waits seven hours past the first one-shot reminder that can deliver it `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213928](https://github.com/openclaw/openclaw/issues/213928) Linux installer reports verification complete without checking a running, disabled Gateway `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213906](https://github.com/openclaw/openclaw/issues/213906) Gateway accepts a TLS renewal that prevents paired nodes from reconnecting `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213927](https://github.com/openclaw/openclaw/issues/213927) Control UI pairing: give remote owners a clear next step when they cannot reach the Gateway terminal `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#213777](https://github.com/openclaw/openclaw/issues/213777) Signed-in collaborator’s personal MCP tool reports “server is not connected” in a shared chat `P2` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#213923](https://github.com/openclaw/openclaw/issues/213923) Control UI: Stop /compact browser test times out before clicking Stop `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213870](https://github.com/openclaw/openclaw/issues/213870) macOS shell installer rerun starts a stopped Gateway `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213955](https://github.com/openclaw/openclaw/issues/213955) agent RPC: per-run env for exec children (allow an authenticated caller to set run-scoped env vars) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#213900](https://github.com/openclaw/openclaw/issues/213900) WhatsApp loses unread group messages when another member’s mention is refused `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#213921](https://github.com/openclaw/openclaw/issues/213921) [Bug]: GatewayLockNamespaceError after live hostnamectl rename when Linux boot_id and pidNsInode match `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#213919](https://github.com/openclaw/openclaw/issues/213919) Failed in-process restart (`OPENCLAW_NO_RESPAWN=1`) leaves a non-serving zombie Gateway process that the supervisor can never restart; stale plugin-capture root triggers unrecoverable ENOENT (non-recursive `mkdirSync` in `createCaptureDirectory`) `P1` `impact:crash-loop` 💬1
- [#213876](https://github.com/openclaw/openclaw/issues/213876) Enabling a one-shot automation after fixing a missing executable leaves it active with no next run `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#213852](https://github.com/openclaw/openclaw/issues/213852) ElevenLabs speech requests forward playback speeds the provider rejects `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#213875](https://github.com/openclaw/openclaw/issues/213875) [Bug]: Cron systemEvent wakes loop indefinitely on quota errors and unconfirmed outbound delivery, re-invoking the LLM every turn `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#213833](https://github.com/openclaw/openclaw/issues/213833) OpenClawKit’s session-switch test gives both chats the same skill catalog `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213863](https://github.com/openclaw/openclaw/issues/213863) GPT-Transcribe language hints use the wrong field through an OpenAI-compatible proxy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#213840](https://github.com/openclaw/openclaw/issues/213840) Gateway TLS renewal adopts a client-only certificate and breaks fresh verified connections `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214278](https://github.com/openclaw/openclaw/issues/214278) Task progress settings opens Appearance without focusing the progress controls
- [#214206](https://github.com/openclaw/openclaw/issues/214206) Backup health is shown under Systems instead of session storage settings

#### 🔒 Closed Issues
- [#92473](https://github.com/openclaw/openclaw/issues/92473) Model fallback notice leaks to external user-facing channels
- [#124306](https://github.com/openclaw/openclaw/issues/124306) Exec approval card annotates syntactic risks but never says the target path is a mount point
- [#179954](https://github.com/openclaw/openclaw/issues/179954) [Feature]: memory: configurable per-entry chunking paths
- [#157614](https://github.com/openclaw/openclaw/issues/157614) Feature request: independent command text limit for progress streaming
- [#114067](https://github.com/openclaw/openclaw/issues/114067) perf(cli): root help costs ~35x more when the config has a plugins key, for byte-identical output
- [#181084](https://github.com/openclaw/openclaw/issues/181084) Very large main session (35k events / 228 MB) causes multi-second SQLite snapshot reads; sessions compact fails with "admission is closed", also right after a gateway restart
- [#161378](https://github.com/openclaw/openclaw/issues/161378) Severe Gateway/SQLite regression across 2026.8→2026.9: after two months of freezes and lock failures we rolled back to 2026.7.35 LTS to get a working assistant
- [#187350](https://github.com/openclaw/openclaw/issues/187350) Plugin metadata snapshot rescans the entire plugin tree on every startup: runtimePluginMs 58s on a 6,495-file tree, 7× per-file cost on Docker/NAS
- [#181579](https://github.com/openclaw/openclaw/issues/181579) Improve progress narration grounding when follow-ups reference earlier conversation
- [#170261](https://github.com/openclaw/openclaw/issues/170261) [Feature]: Matrix — option to deliver the final reply as a new message when `streaming.mode` is `progress`/`partial`/`quiet`
- [#167696](https://github.com/openclaw/openclaw/issues/167696) [Bug]: macOS Voice Wake-triggered Talk ignores configured session route
- [#179292](https://github.com/openclaw/openclaw/issues/179292) [Feature]: Opt-in usage budget contract with per-surface cost attribution (agent / channel / cron / subagent)
- [#188593](https://github.com/openclaw/openclaw/issues/188593) [Bug]: SQLite snapshot reclamation never reclaims anything - "Unrecognized snapshot artifact" every ~15 min with an empty payload
- [#183497](https://github.com/openclaw/openclaw/issues/183497) OpenAI-compatible API: session lifecycle controls (session key echo, ephemeral mode, per-request TTL)
- [#212926](https://github.com/openclaw/openclaw/issues/212926) [Bug]: 2026.12.1 session-controller watchdog latches permanent cleanup_pending block when startup SQLite integrity check exceeds 300s
- [#183304](https://github.com/openclaw/openclaw/issues/183304) [Bug]: Android realtime Talk ignores selected chat and saves transcripts to device-scoped session
- [#212925](https://github.com/openclaw/openclaw/issues/212925) [Bug]: 2026.12.1/12.2 prepared-model-runtime buildSnapshotBatch deadlocks storeWriterQueue and leaks timed-out agentBuildCompletions while /readyz stays 200
- [#184787](https://github.com/openclaw/openclaw/issues/184787) Advisor: allow configuring the review model
- [#210119](https://github.com/openclaw/openclaw/issues/210119) [Bug]: message-tool progress send to the source conversation is recorded twice (automation-result + delivery-mirror rows), WebChat shows it twice
- [#186682](https://github.com/openclaw/openclaw/issues/186682) [Bug]: Zalo: URL-preview DMs still get no reply on 2026.10.8 — unsupported event carries no message.text (follow-up to #175421)
- [#180515](https://github.com/openclaw/openclaw/issues/180515) [Bug]: Windows 2026.10.5 isolated setup inference spends ~91s preparing, then Codex drain fails
- [#180434](https://github.com/openclaw/openclaw/issues/180434) [Bug]: Android main chat displays quiet heartbeat_respond tool cards for notify=false/no_change
- [#209735](https://github.com/openclaw/openclaw/issues/209735) Control UI cannot boot in 2026.11.11–2026.11.13: published tarballs omit all shared `_N…js` chunks (1299 dangling imports)
- [#211452](https://github.com/openclaw/openclaw/issues/211452) [Bug]: skills library silently drops an explicitly empty --skill-id/--revision, widening refresh/attach scope
- [#212905](https://github.com/openclaw/openclaw/issues/212905) [Bug]: model fallback records an overloaded (isError) run as candidate_succeeded, so the remaining fallback chain is never tried
- [#211068](https://github.com/openclaw/openclaw/issues/211068) [Bug]: Google Live Talk session ends with "no live response owner" while a consult is still running
- [#161798](https://github.com/openclaw/openclaw/issues/161798) test-audit: make completeness claims and quality gates fail closed
- [#181710](https://github.com/openclaw/openclaw/issues/181710) Android realtime Talk hangs up when a navigation prompt or notification sound plays
- [#186705](https://github.com/openclaw/openclaw/issues/186705) launchd CLI runs always log 'current Node failed runtime admission' then retry
- [#186454](https://github.com/openclaw/openclaw/issues/186454) [Bug]: Extension 2.3.0 stores malformed_response for a valid 10.7 browser-node pairing
- [#181114](https://github.com/openclaw/openclaw/issues/181114) [Bug]: Windows Store: session-host.exe blocked by Code Integrity (3033/3077), CLI exit 4551
- [#180584](https://github.com/openclaw/openclaw/issues/180584) [Bug]: Deferred session self-archive retries inside while (true) with no attempt cap or time budget and never records a failure
- [#180195](https://github.com/openclaw/openclaw/issues/180195) [Bug]: One corrupt transcript event aborts the whole cost-usage refresh and drops healthy sessions' rollups
- [#180193](https://github.com/openclaw/openclaw/issues/180193) [Bug]: Corrupt outbox payload row permanently blocks recovery of later valid turn advancements
- [#205198](https://github.com/openclaw/openclaw/issues/205198) [Bug]: pnpm update fails at activation: post-swap Doctor ENOENT on retained native admission host link (node_modules/openclaw -> versioned .pnpm path of old release)
- [#153116](https://github.com/openclaw/openclaw/issues/153116) [Bug]: Rewind confirmation stays offscreen after resizing the viewport
- [#153034](https://github.com/openclaw/openclaw/issues/153034) Chat split loses sender and session metadata when another pane switches agent
- [#152201](https://github.com/openclaw/openclaw/issues/152201) [Bug]: Page tabs shift horizontally when a scrollbar appears after loading
- [#211918](https://github.com/openclaw/openclaw/issues/211918) [Bug]: openclaw chat / terminal (tui --local) writes TUI escape codes to non-TTY stdout and exits 0 instead of refusing
- [#214147](https://github.com/openclaw/openclaw/issues/214147) gateway install still fails with "Managed service artifacts changed during publication" on Fedora Atomic (btrfs), 2026.12.3, no user-level drop-ins
- [#213178](https://github.com/openclaw/openclaw/issues/213178) [Bug]: Background-run notices truncate names and output on half-characters and store broken glyphs
- [#209825](https://github.com/openclaw/openclaw/issues/209825) sessions_send: requester repeats an update to the user when the target's answer arrives later
- [#213572](https://github.com/openclaw/openclaw/issues/213572) [Bug]: MCP “failed to start server” warning logs the server URL’s full path, although `mcp.servers.*.url` is tagged `url-secret`
- [#214135](https://github.com/openclaw/openclaw/issues/214135) Starting an unloaded macOS Gateway enables login startup and respawn when the plist omits both keys
- [#210406](https://github.com/openclaw/openclaw/issues/210406) [Bug]: Clicking a question Web Push replaces the open Control UI tab with the standalone document
- [#213610](https://github.com/openclaw/openclaw/issues/213610) [Bug]: ChatGPT 401 that says its auth service returned 503 "Too many concurrent requests" is treated as a sign-in failure and never retried
- [#206585](https://github.com/openclaw/openclaw/issues/206585) [Bug]: Voice Wake routing docs and Doctor hint describe settings that do not exist
- [#181640](https://github.com/openclaw/openclaw/issues/181640) [Bug]: Context-engine assembly failures are swallowed silently and retried on every tool-loop iteration
- [#214006](https://github.com/openclaw/openclaw/issues/214006) Hidden subagent cwd is not passed to native ACP runtimes (acp-antigravity)
- [#213750](https://github.com/openclaw/openclaw/issues/213750) [Bug]: Feishu streaming card shows the final answer twice when a hidden plan-completion-check continuation ends with NO_REPLY (2026.11.13)
- [#166580](https://github.com/openclaw/openclaw/issues/166580) test(agents): report sanitized provider errors in Gemini switch proof
- [#213825](https://github.com/openclaw/openclaw/issues/213825) [Bug]: agent git shim fails on macOS 12 (no realpath) — "no native Git executable found"
- [#186021](https://github.com/openclaw/openclaw/issues/186021) Follow-up messages leave Queue before delivery is acknowledged
- [#153127](https://github.com/openclaw/openclaw/issues/153127) WebUI: reconnect during input recall discards the reserved unsent draft
- [#213843](https://github.com/openclaw/openclaw/issues/213843) A forked Claude agent misses a screenshot sent while a built-in chat is working
- [#152920](https://github.com/openclaw/openclaw/issues/152920) WebUI: short desktop windows collapse a populated Logs stream to zero height
- [#152854](https://github.com/openclaw/openclaw/issues/152854) WebUI: reconnecting Logs expands the stream and loses the reading position
- [#152739](https://github.com/openclaw/openclaw/issues/152739) Control UI: multiline composer stays too short after editing in a resized window
- [#152666](https://github.com/openclaw/openclaw/issues/152666) Control UI: disabling Files word wrap resets the reading position
- [#152649](https://github.com/openclaw/openclaw/issues/152649) Control UI: a failed file preview hides the entire Files browser
- [#152643](https://github.com/openclaw/openclaw/issues/152643) Control UI: Files preview transitions lose keyboard focus
- [#152150](https://github.com/openclaw/openclaw/issues/152150) Control UI: Gateway charts push settings down on the first automatic refresh
- [#151843](https://github.com/openclaw/openclaw/issues/151843) [Bug]: Chat composer context lets the landscape action bar cover typed text
- [#214459](https://github.com/openclaw/openclaw/issues/214459) SQLite `session context snapshot read` holds 1–10 s on long-lived sessions (20k–99k rows, follow-up to #181084)
- [#214419](https://github.com/openclaw/openclaw/issues/214419) Restore separate model and effort controls in the mobile chat composer
- [#214352](https://github.com/openclaw/openclaw/issues/214352) Automations: offer to start the agent only when its command's output changes
- [#214450](https://github.com/openclaw/openclaw/issues/214450) Control UI chat: LaTeX math is not rendered (no KaTeX/MathJax support)
- [#214220](https://github.com/openclaw/openclaw/issues/214220) [Feature]: Avoid recomputing unchanged UI audit measurements during Git updates
- [#214340](https://github.com/openclaw/openclaw/issues/214340) Compact chat effort slider cannot be changed with the mouse
- [#214309](https://github.com/openclaw/openclaw/issues/214309) Archived sessions.get can report empty history while preparing a cold session row
- [#214344](https://github.com/openclaw/openclaw/issues/214344) Control UI inline widgets appear only after generation finishes
- [#214321](https://github.com/openclaw/openclaw/issues/214321) Pinned image descriptions ignore configured timeouts and stop after 30 seconds
- [#214316](https://github.com/openclaw/openclaw/issues/214316) Linux Quick Chat hides saved failures after reconnecting
- [#214117](https://github.com/openclaw/openclaw/issues/214117) Rerunning the Windows installer moves a Gateway off its custom port
- [#214405](https://github.com/openclaw/openclaw/issues/214405) [Feature]: message_sent hook: expose all provider message ids for a multi-part reply
- [#214251](https://github.com/openclaw/openclaw/issues/214251) [Feature]: iOS chat: long replies need a reading rhythm
- [#214140](https://github.com/openclaw/openclaw/issues/214140) [Feature]: Comment on the open image in iOS chat
- [#213784](https://github.com/openclaw/openclaw/issues/213784) [Bug]: Deferred tool hints omit hard input constraints, so agents learn the rules only from rejection errors
- [#214354](https://github.com/openclaw/openclaw/issues/214354) [Bug]: Control UI:
- [#214217](https://github.com/openclaw/openclaw/issues/214217) Knowledge: Learn from Memory repeats the first import's save counts on unchanged reruns
- [#214208](https://github.com/openclaw/openclaw/issues/214208) The first of two quick Slack DMs can go unanswered when both reach one model call
- [#212158](https://github.com/openclaw/openclaw/issues/212158) [Bug]: Update falsely refused on multi-install host: state-dir ownership derived from an unrelated default-profile systemd unit
- [#209805](https://github.com/openclaw/openclaw/issues/209805) [Bug]: voice-call restores an ended call as active after a backward clock step
- [#213026](https://github.com/openclaw/openclaw/issues/213026) [Bug]: video_generate action=list advertises image-to-video for OpenRouter models that refuse a reference image
- [#211551](https://github.com/openclaw/openclaw/issues/211551) [Bug]: openclaw wiki compile rewrites hand-written frontmatter on reports/*.md
- [#212880](https://github.com/openclaw/openclaw/issues/212880) [Bug]: Hand-authored argPattern allowlist entry never matches for node-host exec on darwin (2026.12.1)
- [#212881](https://github.com/openclaw/openclaw/issues/212881) [Bug]: Reviewer-deferred exec approval cards omit Allow always despite allowedDecisions (2026.12.1)
- [#214261](https://github.com/openclaw/openclaw/issues/214261) Chat hides user-facing Claude updates between tool calls
- [#214204](https://github.com/openclaw/openclaw/issues/214204) QA Lab JSONL replay reports passes without running either runtime
- [#214213](https://github.com/openclaw/openclaw/issues/214213) Compaction drops quoted text with CRLF or Unicode line breaks and trims verbatim whitespace
- [#212795](https://github.com/openclaw/openclaw/issues/212795) [Bug]: Apple FM ignores `timeoutSeconds`: the helper is always killed at 120 seconds
- [#214260](https://github.com/openclaw/openclaw/issues/214260) Chat cannot reopen a conversation workspace after its registry entry goes missing
- [#213913](https://github.com/openclaw/openclaw/issues/213913) Plugin search reverses ClawHub’s first result when the limit increases from 1 to 2
- [#214280](https://github.com/openclaw/openclaw/issues/214280) Update failure: staging (2026.12.1)
- [#213372](https://github.com/openclaw/openclaw/issues/213372) path emit reports a successful round-trip after changing bytes in a PowerShell-written file
- [#213938](https://github.com/openclaw/openclaw/issues/213938) Chat Find scrolls to the wrong end of a wide display equation
- [#214138](https://github.com/openclaw/openclaw/issues/214138) [Bug]: Android offers Retry for a message that was stopped from another client
- [#212794](https://github.com/openclaw/openclaw/issues/212794) [Bug]: Custom provider setup duplicates a previously configured path on the same host
- [#214239](https://github.com/openclaw/openclaw/issues/214239) [Bug]: Plugin replies can point to an unavailable original in Control UI
- [#214256](https://github.com/openclaw/openclaw/issues/214256) Usage overview reads cached partition data outside the requested page
- [#214187](https://github.com/openclaw/openclaw/issues/214187) Gateway loses the user's message when a plugin handles the reply
- [#214018](https://github.com/openclaw/openclaw/issues/214018) Audio transcription uses the provider-wide key instead of the profile selected for the model
- [#214196](https://github.com/openclaw/openclaw/issues/214196) [Bug]: Two test-only re-exports block the full release gate on main
- [#213846](https://github.com/openclaw/openclaw/issues/213846) Chat Find leaves matching fields offscreen in the JSON Tree
- [#214031](https://github.com/openclaw/openclaw/issues/214031) Windows: updating a Git install fails when the user name is long
- [#213899](https://github.com/openclaw/openclaw/issues/213899) Control UI: cannot select thinking level before the first message in a new Antigravity ACP chat
- [#214141](https://github.com/openclaw/openclaw/issues/214141) Image description ignores --timeout-ms when the configured model entry has a timeout
- [#214190](https://github.com/openclaw/openclaw/issues/214190) [Bug]: Composer email-invite test fails in the Node release gate
- [#214163](https://github.com/openclaw/openclaw/issues/214163) Discord: queued answers in an existing thread lose their native reply link in first mode
- [#214152](https://github.com/openclaw/openclaw/issues/214152) Control UI: dragging a filtered-out pin onto Other removes it for group editors
- [#214137](https://github.com/openclaw/openclaw/issues/214137) Enabling two Cursor bundles with a triage command hides the second command from chat
- [#214161](https://github.com/openclaw/openclaw/issues/214161) A refused Gateway chat turn logs a transcript writer-claim error after saving its notice
- [#214034](https://github.com/openclaw/openclaw/issues/214034) Linux installer reports a failed Gateway restart after a healthy npm upgrade
- [#214053](https://github.com/openclaw/openclaw/issues/214053) [Bug]: Crestodian `audit-logs` migration refuses when the sanitized companion is truncated, blocking official updates through 2026.12.3
- [#213890](https://github.com/openclaw/openclaw/issues/213890) Linux Quick Chat keeps stale text and “Interrupted” when another client stops the reply while it is offline
- [#214124](https://github.com/openclaw/openclaw/issues/214124) acpx + followup-turn-execution: raw ACP tool_call/shell lines leak into Control UI (even on NO_REPLY) and external channels on queued followups with verbose=off
- [#212415](https://github.com/openclaw/openclaw/issues/212415) [Bug]: `models auth login --provider apple-fm` does not save `utilityModel` and suggests making Apple FM the default model
- [#213794](https://github.com/openclaw/openclaw/issues/213794) [Bug]: Active-hours automation skips are still persisted as status='failed' in task_runs because the released status vocabulary has no 'skipped' value
- [#213877](https://github.com/openclaw/openclaw/issues/213877) WhatsApp loses unread group context when a queued mention is evicted
- [#206536](https://github.com/openclaw/openclaw/issues/206536) [Bug]: voice-call: per-number `tts` override has no effect on Twilio streaming calls
- [#213871](https://github.com/openclaw/openclaw/issues/213871) Wide inline fractions are cut off in narrow chat replies
- [#214043](https://github.com/openclaw/openclaw/issues/214043) Android chat shows the /btw question but not its answer
- [#214010](https://github.com/openclaw/openclaw/issues/214010) [Bug]: Copying a chat selection in WebKit duplicates the digits of a fraction
- [#214113](https://github.com/openclaw/openclaw/issues/214113) CrabBox staging cannot recover after SIGKILL even when the admitted writer tree has been reaped
- [#214132](https://github.com/openclaw/openclaw/issues/214132) ACP editor misses a file read and its output when the entire tool call happens while disconnected
- [#214184](https://github.com/openclaw/openclaw/issues/214184) Automations: let a repeating (`every` / `cron`) job end, with a deadline or run limit like plugin-command schedules have
- [#214024](https://github.com/openclaw/openclaw/issues/214024) MCP event automations reject a provider’s new optional field after webhook renewal
- [#206555](https://github.com/openclaw/openclaw/issues/206555) [Bug]: WhatsApp spoken-reply failure sends "Media failed." and the Gateway log omits the cause
- [#214084](https://github.com/openclaw/openclaw/issues/214084) A failed foreground Gateway upgrade gives conflicting recovery steps
- [#206612](https://github.com/openclaw/openclaw/issues/206612) [Bug]: `infer tts convert --output ./voice.opus` (the docs example) writes `./voice.ogg` instead
- [#214121](https://github.com/openclaw/openclaw/issues/214121) Control UI: nested subagent rows are spaced like independent runs on desktop
- [#214119](https://github.com/openclaw/openclaw/issues/214119) Workboard hides cards from later pages after Start agents
- [#213677](https://github.com/openclaw/openclaw/issues/213677) macOS: first gateway start times out after moving an nvm install with a pinned Node
- [#206572](https://github.com/openclaw/openclaw/issues/206572) [Bug]: Realtime voice consult with no speakable text tells the caller "I need a moment to verify" and nothing follows
- [#213961](https://github.com/openclaw/openclaw/issues/213961) [Bug]: extensions/acpx native harness fires before_prompt_build without ever calling agent_end
- [#213854](https://github.com/openclaw/openclaw/issues/213854) [Bug]: Background session completion notice appears before the task finishes
- [#212986](https://github.com/openclaw/openclaw/issues/212986) [Bug]: Steered input retained as follow-up after a pre-handoff failure has no recorded admission
- [#214097](https://github.com/openclaw/openclaw/issues/214097) Android: switching chats during “Fork from here” leaves the new chat’s composer empty
- [#214144](https://github.com/openclaw/openclaw/issues/214144) OpenShell E2E spends time building unused distribution artifacts
- [#211446](https://github.com/openclaw/openclaw/issues/211446) Gateway chat path persists the user turn before `before_agent_run`; a `block` verdict leaves the refused prompt in history and resends it on the next turn
- [#213979](https://github.com/openclaw/openclaw/issues/213979) [Bug]: Expanding an old pinned chat in Show all agents hides its grouped child
- [#214098](https://github.com/openclaw/openclaw/issues/214098) Linux Quick Chat retries a message with a different agent after losing its acknowledgment
- [#214078](https://github.com/openclaw/openclaw/issues/214078) Control UI: off-page pinned chat omits Move to cloud from its sidebar menu
- [#214069](https://github.com/openclaw/openclaw/issues/214069) Second compaction drops an earlier user quote even when it still fits
- [#214044](https://github.com/openclaw/openclaw/issues/214044) Control UI: Chat messages from other sessions use a different bubble than participant messages
- [#201001](https://github.com/openclaw/openclaw/issues/201001) [Bug]: Group members are told to fix the gateway's model setup when its provider fails
- [#206534](https://github.com/openclaw/openclaw/issues/206534) [Bug]: voice-call: outbound streaming call stops responding to the callee after a failed opening line
- [#214095](https://github.com/openclaw/openclaw/issues/214095) Slack drops a forwarded quote when a follow-up DM joins the same turn
- [#213855](https://github.com/openclaw/openclaw/issues/213855) Assistant sidebar header doesn't match the macOS title bar
- [#206079](https://github.com/openclaw/openclaw/issues/206079) [Bug]: Android native Talk overwrites reply failures ("No reply", "Chat error", "Speak failed") with "Listening" almost immediately
- [#206096](https://github.com/openclaw/openclaw/issues/206096) [Bug]: `/tts latest` always fails on replies longer than `tts.maxTextLength`, with an error that does not say why
- [#206050](https://github.com/openclaw/openclaw/issues/206050) [Bug]: On a plain-HTTP dashboard, Talk, dictation and the microphone picker fail with messages that never mention HTTPS or localhost
- [#206216](https://github.com/openclaw/openclaw/issues/206216) Claude Code "Your organization has disabled Claude subscription access" is recorded as an unknown failure
- [#214086](https://github.com/openclaw/openclaw/issues/214086) Linux installer reports a successful upgrade while a disabled Gateway is crash-looping
- [#212793](https://github.com/openclaw/openclaw/issues/212793) [Docs Bug]: models.md promises a chat model picker Refresh action and leaves out that unlikely-chat models are hidden
- [#214071](https://github.com/openclaw/openclaw/issues/214071) Image description fails with a per-model Authorization SecretRef unless --model is passed
- [#214038](https://github.com/openclaw/openclaw/issues/214038) Fallback model uses the provider API key instead of its named account
- [#213823](https://github.com/openclaw/openclaw/issues/213823) ACPX state migration moves the whole <workspace>/state directory, not only ACPX sessions
- [#214062](https://github.com/openclaw/openclaw/issues/214062) Control UI tests leave child-roster retries running into the GuestWelcome test
- [#214063](https://github.com/openclaw/openclaw/issues/214063) Repairing a failed interval watcher can delay its first check by nearly an hour
- [#202750](https://github.com/openclaw/openclaw/issues/202750) [Bug]: Rejected trusted-proxy sign-in shows "web app requires device identity" and drops the trusted_proxy reason
- [#214008](https://github.com/openclaw/openclaw/issues/214008) [Bug]: Parent receives a private child’s placeholder instead of its final summary after a grandchild finishes
- [#213987](https://github.com/openclaw/openclaw/issues/213987) Usage JSON reports a 95th-percentile turn latency below its minimum
- [#214027](https://github.com/openclaw/openclaw/issues/214027) ACP editor misses the result of a tool that finishes while disconnected
- [#213844](https://github.com/openclaw/openclaw/issues/213844) [Bug]: macOS app update rejects migratable single-file config before Gateway cutover
- [#213995](https://github.com/openclaw/openclaw/issues/213995) Tooltip Escape browser test positions the preview before its opening animation settles
- [#213680](https://github.com/openclaw/openclaw/issues/213680) Audio transcription skips audio-only WebM recordings before contacting the provider
- [#213951](https://github.com/openclaw/openclaw/issues/213951) A revoked saved Anthropic key blocks chat with a replacement provider API key
- [#213853](https://github.com/openclaw/openclaw/issues/213853) Control UI: Chat messages from other sessions can show more than two lines by default
- [#130416](https://github.com/openclaw/openclaw/issues/130416) [Bug]: Slack HTTP DMs do not coalesce with inbound debouncing enabled
- [#213984](https://github.com/openclaw/openclaw/issues/213984) Linux installer reports a successful upgrade while the Gateway is in a systemd restart loop
- [#213991](https://github.com/openclaw/openclaw/issues/213991) Paired node fails to reconnect when the same IPv6 address is written in full
- [#213800](https://github.com/openclaw/openclaw/issues/213800) iOS Search misses a matching chat after reconnect until the query changes
- [#213949](https://github.com/openclaw/openclaw/issues/213949) Rerunning the Linux installer from a second npm prefix can leave a running Gateway stopped
- [#213950](https://github.com/openclaw/openclaw/issues/213950) Running Gateway skips retired plugin cleanup when npm replaces its installed package
- [#213971](https://github.com/openclaw/openclaw/issues/213971) Wear OS won’t send another message after missing a reply timeout
- [#213968](https://github.com/openclaw/openclaw/issues/213968) Claude CLI fork loses the pasted screenshot after the parent model falls back
- [#213751](https://github.com/openclaw/openclaw/issues/213751) Shell upgrade can exit while the replacement Gateway is migrating SQLite
- [#213901](https://github.com/openclaw/openclaw/issues/213901) ACP editors miss command approval requests raised while disconnected
- [#213929](https://github.com/openclaw/openclaw/issues/213929) Google decision_evaluate reports an invalid API key as unsupported input
- [#213963](https://github.com/openclaw/openclaw/issues/213963) iOS: Draft avatar overlaps the history error in a new chat
- [#213942](https://github.com/openclaw/openclaw/issues/213942) A deferred system notice waits seven hours past the first one-shot reminder that can deliver it
- [#213928](https://github.com/openclaw/openclaw/issues/213928) Linux installer reports verification complete without checking a running, disabled Gateway
- [#213906](https://github.com/openclaw/openclaw/issues/213906) Gateway accepts a TLS renewal that prevents paired nodes from reconnecting
- [#213777](https://github.com/openclaw/openclaw/issues/213777) Signed-in collaborator’s personal MCP tool reports “server is not connected” in a shared chat
- [#213923](https://github.com/openclaw/openclaw/issues/213923) Control UI: Stop /compact browser test times out before clicking Stop
- [#213900](https://github.com/openclaw/openclaw/issues/213900) WhatsApp loses unread group messages when another member’s mention is refused
- [#204449](https://github.com/openclaw/openclaw/issues/204449) [Bug]: Tool-loop compaction test still checks the old ceiling
- [#204450](https://github.com/openclaw/openclaw/issues/204450) [Bug]: Scheduled-context test has a stale compaction check
- [#213919](https://github.com/openclaw/openclaw/issues/213919) Failed in-process restart (`OPENCLAW_NO_RESPAWN=1`) leaves a non-serving zombie Gateway process that the supervisor can never restart; stale plugin-capture root triggers unrecoverable ENOENT (non-recursive `mkdirSync` in `createCaptureDirectory`)
- [#213876](https://github.com/openclaw/openclaw/issues/213876) Enabling a one-shot automation after fixing a missing executable leaves it active with no next run
- [#213852](https://github.com/openclaw/openclaw/issues/213852) ElevenLabs speech requests forward playback speeds the provider rejects
- [#213833](https://github.com/openclaw/openclaw/issues/213833) OpenClawKit’s session-switch test gives both chats the same skill catalog
- [#204311](https://github.com/openclaw/openclaw/issues/204311) [Feature]: Add audible status cues for hands-free Talk
- [#213840](https://github.com/openclaw/openclaw/issues/213840) Gateway TLS renewal adopts a client-only certificate and breaks fresh verified connections
- [#186082](https://github.com/openclaw/openclaw/issues/186082) Align chat reactions with the opposite message edge
- [#186013](https://github.com/openclaw/openclaw/issues/186013) Control UI: identify guests in the People list and activity hovercard
- [#179107](https://github.com/openclaw/openclaw/issues/179107) Control UI: refine navigation rail surfaces, controls, and menu placement
- [#153202](https://github.com/openclaw/openclaw/issues/153202) Control UI: closing file search with Escape interrupts Page Down reading
- [#153182](https://github.com/openclaw/openclaw/issues/153182) Control UI: narrowing a fresh Chat tab row hides the selected file Close control
- [#153175](https://github.com/openclaw/openclaw/issues/153175) Control UI: warmed command palette opens over image preview and loses return focus
- [#153166](https://github.com/openclaw/openclaw/issues/153166) Control UI: Devices reconnect closes Details and loses the reading position
- [#153164](https://github.com/openclaw/openclaw/issues/153164) Control UI: repeated orientation changes drift the Review Markdown reading position
- [#153148](https://github.com/openclaw/openclaw/issues/153148) WebUI: open model popup keeps its previous responsive anchor after resize
- [#153143](https://github.com/openclaw/openclaw/issues/153143) WebUI: Raw settings editor loses keyboard focus after reconnect
- [#153139](https://github.com/openclaw/openclaw/issues/153139) WebUI: resizing a long Chat draft leaves its active line outside the visible field
- [#153120](https://github.com/openclaw/openclaw/issues/153120) [Bug]: Message context menu remains offscreen after viewport resize
- [#153104](https://github.com/openclaw/openclaw/issues/153104) [Bug]: Pasting a long annotation comment leaves its caret outside the visible textarea
- [#153082](https://github.com/openclaw/openclaw/issues/153082) [Bug]: Agents Files Preview Edit action focuses an editor below the viewport
- [#153073](https://github.com/openclaw/openclaw/issues/153073) [Bug]: Narrow Sessions search cards require horizontal panning to read excerpts
- [#153070](https://github.com/openclaw/openclaw/issues/153070) [Bug]: Browser Back clears transcript search in Sessions
- [#153018](https://github.com/openclaw/openclaw/issues/153018) WebUI: resizing across the landscape breakpoint moves a paused Logs reader
- [#153002](https://github.com/openclaw/openclaw/issues/153002) WebUI: wheel scrolling stalls over Sessions tables without vertical overflow
- [#152980](https://github.com/openclaw/openclaw/issues/152980) WebUI: reconnect discards the unsaved agent Display name and resets the editor
- [#152963](https://github.com/openclaw/openclaw/issues/152963) WebUI: reconnect closes an existing automation detail and resets reading position
- [#152950](https://github.com/openclaw/openclaw/issues/152950) WebUI: Profile jumps back to the top after reconnecting
- [#152907](https://github.com/openclaw/openclaw/issues/152907) WebUI: closing an image after reconnect loses keyboard focus
- [#152894](https://github.com/openclaw/openclaw/issues/152894) WebUI: reconnecting shifts Appearance controls when helper descriptions rewrap
- [#152887](https://github.com/openclaw/openclaw/issues/152887) WebUI: reconnect status is hidden inside inert content and can scroll out of view
- [#152838](https://github.com/openclaw/openclaw/issues/152838) WebUI: previously loaded images briefly collapse on virtual remount
- [#152819](https://github.com/openclaw/openclaw/issues/152819) WebUI: toggling Tool calls loses active and retained conversation reading positions
- [#152808](https://github.com/openclaw/openclaw/issues/152808) WebUI: loading a folder shrinks the focused path input
- [#152792](https://github.com/openclaw/openclaw/issues/152792) WebUI: repeating a transcript search collapses loaded results and shifts Sessions
- [#152789](https://github.com/openclaw/openclaw/issues/152789) WebUI: clearing a session title leaves its old derived title visible
- [#152743](https://github.com/openclaw/openclaw/issues/152743) Control UI: Settings search shifts existing results when the schema arrives
- [#152725](https://github.com/openclaw/openclaw/issues/152725) Control UI: a short horizontal split clips the multiline composer and its controls
- [#152716](https://github.com/openclaw/openclaw/issues/152716) Control UI: returning to Chat briefly collapses a retained multiline composer
- [#152702](https://github.com/openclaw/openclaw/issues/152702) Control UI: Settings takeover slides already rendered content horizontally
- [#152637](https://github.com/openclaw/openclaw/issues/152637) Control UI: Files search field jumps while an earlier search is pending
- [#152599](https://github.com/openclaw/openclaw/issues/152599) [Feature]: Show selected skills as inline composer chips
- [#152596](https://github.com/openclaw/openclaw/issues/152596) [Feature]: Show selected people as inline mention chips in the composer
- [#152560](https://github.com/openclaw/openclaw/issues/152560) [Bug]: Late command catalog response reopens New Session slash menu after Escape
- [#152556](https://github.com/openclaw/openclaw/issues/152556) Keep main-chat indicators compact in agent roster headers
- [#152253](https://github.com/openclaw/openclaw/issues/152253) [Bug]: New Session resize moves Start below the viewport
- [#152199](https://github.com/openclaw/openclaw/issues/152199) [Bug]: Automations Name field jumps on the first keystroke
- [#152151](https://github.com/openclaw/openclaw/issues/152151) Control UI: Gateway activity collapses its loading row on the first response
- [#152106](https://github.com/openclaw/openclaw/issues/152106) Control UI: reopening a scrolled picker hides its selected option
- [#152059](https://github.com/openclaw/openclaw/issues/152059) [Bug]: Canceling New group from the session menu loses keyboard focus
- [#151999](https://github.com/openclaw/openclaw/issues/151999) [Bug]: Grouped sidebar clears and rebuilds its session list during reconnect
- [#151983](https://github.com/openclaw/openclaw/issues/151983) [Bug]: Tool group summaries repeat long commands and split Exec counts
- [#151937](https://github.com/openclaw/openclaw/issues/151937) [Bug]: Chat leaves the end of the conversation behind after narrowing split view
- [#151895](https://github.com/openclaw/openclaw/issues/151895) [Bug]: Chat code blocks collapse again after scrolling away and back
- [#151850](https://github.com/openclaw/openclaw/issues/151850) [Bug]: Closing the last Chat side-panel tab loses keyboard focus
- [#151803](https://github.com/openclaw/openclaw/issues/151803) Devices: late Gateway metrics shift the visible inventory down
- [#151796](https://github.com/openclaw/openclaw/issues/151796) Profile: initial Identity loading shifts Connected accounts out of place
- [#151787](https://github.com/openclaw/openclaw/issues/151787) Agents: initial roster load shows a false selection prompt and shifts the narrow toolbar
- [#151744](https://github.com/openclaw/openclaw/issues/151744) Automations: narrow header grows when the agent selector loads
- [#151742](https://github.com/openclaw/openclaw/issues/151742) Automations: disabled scheduler banner shifts controls after initial render
- [#151716](https://github.com/openclaw/openclaw/issues/151716) WebUI: Advanced settings header shifts columns after schema loading
- [#151660](https://github.com/openclaw/openclaw/issues/151660) Control UI: Sessions tooltip events desynchronize the Filters expanded state
- [#151659](https://github.com/openclaw/openclaw/issues/151659) Control UI: changing Sessions filters collapses the loading table and resets page scroll
- [#151637](https://github.com/openclaw/openclaw/issues/151637) Control UI: command palette search status shifts results and footer by 52 px
- [#151625](https://github.com/openclaw/openclaw/issues/151625) Control UI: global command palette hides selected results below short viewports
- [#151553](https://github.com/openclaw/openclaw/issues/151553) Control UI: mobile page navigation briefly overlaps the topbar and shifts content
- [#151543](https://github.com/openclaw/openclaw/issues/151543) Control UI: New Session machine-name loading shifts the What selector
- [#151542](https://github.com/openclaw/openclaw/issues/151542) Control UI: preserve responsive and scrolling behavior across shared styles
- [#151541](https://github.com/openclaw/openclaw/issues/151541) Control UI: align shared styles with typography, theme, and density settings
- [#151540](https://github.com/openclaw/openclaw/issues/151540) Control UI: consolidate shared motion styles
- [#151539](https://github.com/openclaw/openclaw/issues/151539) Control UI: consolidate focus, hover, and disabled styles
- [#151538](https://github.com/openclaw/openclaw/issues/151538) Control UI: centralize shared color, spacing, and geometry tokens
- [#151537](https://github.com/openclaw/openclaw/issues/151537) Control UI: consolidate shared UI presentation across plugin boundaries
- [#151536](https://github.com/openclaw/openclaw/issues/151536) Control UI: consolidate Workboard widget presentation
- [#151535](https://github.com/openclaw/openclaw/issues/151535) Control UI: consolidate metric cards
- [#151534](https://github.com/openclaw/openclaw/issues/151534) Control UI: consolidate charts and sparklines
- [#151533](https://github.com/openclaw/openclaw/issues/151533) Control UI: consolidate media previews
- [#151532](https://github.com/openclaw/openclaw/issues/151532) Control UI: consolidate attachment cards
- [#151531](https://github.com/openclaw/openclaw/issues/151531) Control UI: consolidate log presentation
- [#151530](https://github.com/openclaw/openclaw/issues/151530) Control UI: consolidate file diff presentation
- [#151529](https://github.com/openclaw/openclaw/issues/151529) Control UI: consolidate code block presentation
- [#151528](https://github.com/openclaw/openclaw/issues/151528) Control UI: consolidate Markdown presentation
- [#151527](https://github.com/openclaw/openclaw/issues/151527) Control UI: consolidate separators
- [#151526](https://github.com/openclaw/openclaw/issues/151526) Control UI: consolidate keyboard shortcut labels
- [#151525](https://github.com/openclaw/openclaw/issues/151525) Control UI: consolidate text and metadata styles
- [#151524](https://github.com/openclaw/openclaw/issues/151524) Control UI: consolidate icon rendering
- [#151523](https://github.com/openclaw/openclaw/issues/151523) Control UI: consolidate avatars
- [#151522](https://github.com/openclaw/openclaw/issues/151522) Control UI: consolidate resizable panel chrome
- [#151521](https://github.com/openclaw/openclaw/issues/151521) Control UI: consolidate toolbars and filter groups
- [#151520](https://github.com/openclaw/openclaw/issues/151520) Control UI: consolidate card and panel surfaces
- [#151519](https://github.com/openclaw/openclaw/issues/151519) Control UI: consolidate list row presentation
- [#151518](https://github.com/openclaw/openclaw/issues/151518) Control UI: consolidate table presentation
- [#151517](https://github.com/openclaw/openclaw/issues/151517) Control UI: consolidate disclosure controls
- [#151516](https://github.com/openclaw/openclaw/issues/151516) Control UI: consolidate panel error states
- [#214278](https://github.com/openclaw/openclaw/issues/214278) Task progress settings opens Appearance without focusing the progress controls
- [#214206](https://github.com/openclaw/openclaw/issues/214206) Backup health is shown under Systems instead of session storage settings

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 268,800 · **Open issues:** 54,509 · **Last push:** <1h ago

December 7, 2026, saw no new releases for Hermes Agent, but notable activity occurred in merged pull requests, including updates to the documentation site canonical pointing to hermesagent.com, and a fix ensuring that fresh installs on the desktop display the welcome message correctly. Several new issues were raised, with #164871 highlighting an approval detection performance concern related to shell-parsing costs on multi-line commands, and #164875 proposing a compact page bar redesign for the agent pages to improve navigation. Additionally, various bugs related to desktop functionality, including unsaved drafts causing navigation freezes and issues with plugin loads, were reported, indicating ongoing concerns around user interface stability and performance.

#### ✅ Merged PRs
- [#164184](https://github.com/NousResearch/hermes-agent/pull/164184) docs: point the docs site's canonical at hermesagent.com
- [#165269](https://github.com/NousResearch/hermes-agent/pull/165269) fix(desktop): a fresh free-tier install's new-chat model pill reads Welcome, not Opus 4.6

#### 🐛 New Issues
- [#164871](https://github.com/NousResearch/hermes-agent/issues/164871) approval detection: ~0.3 s/kB shell-parsing cost on benign multi-line commands (~270 _scan_shell calls per line) `type/perf` `comp/tools` `tool/terminal` `P2` 💬2
- [#164875](https://github.com/NousResearch/hermes-agent/issues/164875) [Feature]: Desktop (redesign) — pin a compact page bar on the agent pages while their content scrolls `type/feature` `tool/file` `P3` `comp/desktop` 💬2
- [#165218](https://github.com/NousResearch/hermes-agent/issues/165218) hermes backup silently skips every symlink, so a backup/import round trip does not reproduce a home `type/bug` `comp/cli` `tool/file` `P2` 💬1
- [#164957](https://github.com/NousResearch/hermes-agent/issues/164957) [Bug]: Desktop (redesign): an unsaved SOUL.md draft can silently freeze all navigation on the agent page (no leave dialog, every click snaps back) `type/bug` `P2` `comp/desktop` `desktop/settings` 💬1
- [#165060](https://github.com/NousResearch/hermes-agent/issues/165060) [Bug][Desktop] Linux/Wayland: renderer keeps a stale client-requested height on tiled windows — bottom-docked composer renders off-window `type/bug` `P2` `comp/desktop` `desktop/chat` 💬1
- [#165300](https://github.com/NousResearch/hermes-agent/issues/165300) TUI WebSocket connections wedge on the shared gateway: reader parks behind a stuck serial lane, socket stays open but unread for hours (v0.23.6) `type/bug` `comp/gateway` `P2` `comp/tui-gateway`
- [#165294](https://github.com/NousResearch/hermes-agent/issues/165294) "[Bug] Multiplex secondary profiles fail to load platform plugins after weixin moved core → plugin" `type/bug` `comp/cli` `comp/plugins` `platform/wecom`
- [#165296](https://github.com/NousResearch/hermes-agent/issues/165296) Windows: `hermes gateway restart` with the Desktop attached spawns a second gateway that dies on the profile-ownership fence `type/bug` `comp/cli` `comp/gateway` `P2`
- [#165292](https://github.com/NousResearch/hermes-agent/issues/165292) [Bug]: homeassistant plugin toolset disabled by default — ha_* tools missing from desktop session until manual enable `type/bug` `comp/cli` `area/config` `P2`
- [#165277](https://github.com/NousResearch/hermes-agent/issues/165277) [Bug]: Compaction silently truncates summaries that quote the end marker `type/bug` `comp/agent` `P2` `area/compression`
- [#165286](https://github.com/NousResearch/hermes-agent/issues/165286) Conversation-context injection rendered as part of a legitimate thread (robustness/hardening) `type/security` `P3` `comp/desktop` `area/sessions`
- [#165274](https://github.com/NousResearch/hermes-agent/issues/165274) [Bug]: Desktop (redesign) docked agent-history panels keep the floating-dialog shadow (flush sheet rendered like a floating card) `type/bug` `tool/file` `P3` `comp/desktop`
- [#165273](https://github.com/NousResearch/hermes-agent/issues/165273) [Bug]: Desktop settings save sends a full config snapshot (GET includes defaults + PUT deep-merge) — concurrent external edits silently reverted `type/bug` `area/config` `P2` `comp/desktop`
- [#165271](https://github.com/NousResearch/hermes-agent/issues/165271) [Bug]: Desktop (redesign) agent history clean-up can delete pinned sessions — no pinned guard in candidates or deletes `type/bug` `P3` `comp/desktop` `area/sessions`
- [#165272](https://github.com/NousResearch/hermes-agent/issues/165272) [Bug]: Desktop (redesign) agent history search and clean-up preview fetch every page client-side (no server-side search) `type/perf` `P2` `comp/desktop` `area/sessions`
- [#165262](https://github.com/NousResearch/hermes-agent/issues/165262) [Bug]: Desktop New session ignores the selected profile when a default profile is set `type/bug` `P2` `comp/desktop` `area/sessions`
- [#165251](https://github.com/NousResearch/hermes-agent/issues/165251) [Bug]: kanban stop-guard false protocol_violation after context compression prunes the terminal handoff call `type/bug` `comp/agent` `tool/file` `P2`
- [#165247](https://github.com/NousResearch/hermes-agent/issues/165247) [Bug]: Reconnect defect class on dashboard/desktop: 40 s single-strike keepalive kills, 45 s path-loss blind window, multi-round-trip re-handshake, no 304s (measured; fix in #156305) `type/perf` `comp/cli` `comp/gateway` `P2`

#### 🔒 Closed Issues
- [#9085](https://github.com/NousResearch/hermes-agent/issues/9085) [Feature]: surface OpenAI Codex plan-limit headers in /usage (5h / 7d windows, plan, credits)
- [#142358](https://github.com/NousResearch/hermes-agent/issues/142358) Kanban worker spawned in a workspace holding a stdlib-named .py dies on import (inspect shadow)
- [#146040](https://github.com/NousResearch/hermes-agent/issues/146040) kanban: worker client imports Hermes modules from the card workspace (python -m + cwd=workspace) — crashes cards whose workspace is a Hermes checkout
- [#143583](https://github.com/NousResearch/hermes-agent/issues/143583) Kanban worker crashes with "no dependency environment is committed" when its workspace is a Hermes worktree

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,348 · **Open issues:** 11,992 · **Last push:** <1h ago

On December 7, 2026, there were no new releases for vLLM. Key merged pull requests included the implementation of the pyzes-based ZesXPUPlatform in PR #69845, which enhances auto NUMA binding, and the addition of support for Terratorch models in the v2 engine via PR #56805. Noteworthy bug fixes were made to preserve upstream status in proxy responses (PR #54140) and to ensure accurate normalization of negative-stride audio inputs (PR #72227). Among the new issues, RFC #72243 aims to add training-language metadata to speculative decoding drafts, reflecting ongoing improvements and requested features in the system.

#### ✅ Merged PRs
- [#69845](https://github.com/vllm-project/vllm/pull/69845) [XPU] Implement pyzes-based ZesXPUPlatform and enable auto NUMA binding
- [#71746](https://github.com/vllm-project/vllm/pull/71746) [MM] Support mm_device_do_normalize for Idefics3
- [#71349](https://github.com/vllm-project/vllm/pull/71349) [Rust Frontend][Test] Fix intermittent handshake-timeout and pause-wait test failures, speed up grammar replay in CI
- [#71286](https://github.com/vllm-project/vllm/pull/71286) [Rust Frontend] Add /v1/messages/render
- [#52637](https://github.com/vllm-project/vllm/pull/52637) [Quantization][ROCm] Fix symmetric GPTQ loading and optimize RDNA INT4 repacking
- [#61644](https://github.com/vllm-project/vllm/pull/61644) [Qwen3.5][XPU] Support sequence parallelism with fused all-gather/reduce-scatter GEMMs
- [#54140](https://github.com/vllm-project/vllm/pull/54140) [Bugfix][EPD] Preserve upstream status and error details in proxy responses
- [#72295](https://github.com/vllm-project/vllm/pull/72295) [CI] Size torch CPU threads in spawned test children to the CPU quota
- [#56805](https://github.com/vllm-project/vllm/pull/56805) [MRv2] Enable support for Terratorch models in v2 engine
- [#69415](https://github.com/vllm-project/vllm/pull/69415) [ROCm][Feat] Initial support for amd-kernels integration and add routes for DeepSeek-V4.1-Flash DEP8 path
- [#66535](https://github.com/vllm-project/vllm/pull/66535) [Bugfix][Frontend] Treat empty tools array as no tools in /tokenize
- [#71497](https://github.com/vllm-project/vllm/pull/71497) [Bugfix][EC] Stop the idle ECMooncake control client from busy-polling
- [#72227](https://github.com/vllm-project/vllm/pull/72227) [Bugfix][Multimodal] Normalize negative-stride audio inputs
- [#72143](https://github.com/vllm-project/vllm/pull/72143) [ROCm][Perf][Qwen4Exp] Add tuned FP8 MoE config for gfx1151
- [#70021](https://github.com/vllm-project/vllm/pull/70021) [KV Offload] Keep per-request manager state out of ReqContext
- [#70760](https://github.com/vllm-project/vllm/pull/70760) [KV Offload] Replace create_store_job with claim_hits for serving tiers
- [#72211](https://github.com/vllm-project/vllm/pull/72211) [Recipe] Qwen4-35B-A3B: verify RTX PRO 6000
- [#72187](https://github.com/vllm-project/vllm/pull/72187) [Perf][Qwen4Exp] Add SM90 TP=1 skinny GEMM plans for Qwen4-35B-A3B
- [#71808](https://github.com/vllm-project/vllm/pull/71808) [Recipe][ROCm] MiniMax-M3.1-Flash: MI355X PD with native NVFP4 MoE decode
- [#71901](https://github.com/vllm-project/vllm/pull/71901) [Perf][KV Offload] Stop the stale SWA block scan at the offload limit
- [#71166](https://github.com/vllm-project/vllm/pull/71166) [Qwen][GDN] Keep fp32 precision in GDN ReplaySSM with an fp32 SSM state

#### 🐛 New Issues
- [#72243](https://github.com/vllm-project/vllm/issues/72243) [RFC]: Add training-language metadata to speculative decoding drafts `speculative-decoding` 💬3
- [#72166](https://github.com/vllm-project/vllm/issues/72166) [Bug]: Passing boolean `false` for integer `logprobs` / `prompt_logprobs` returns HTTP 200 and silently **enables** logprobs (`0`) instead of rejecting with HTTP 400 `bug` 💬3
- [#72161](https://github.com/vllm-project/vllm/issues/72161) [Performance]: Default `max_num_seqs` (1024) ignores `max_model_len`; at 1M context it pins ~18 GiB of extra host memory and costs 15% of the KV cache 💬2
- [#72301](https://github.com/vllm-project/vllm/issues/72301) [Performance]: MLPs that keep `gate_up` alive through `down_proj` raise the eager-mode activation peak (37 models) 💬2
- [#72258](https://github.com/vllm-project/vllm/issues/72258) [Bug][KV Offload]: Direct FS offload (FSOffloadingSpec) keeps serving a missing file as a hit: failed loads are ignored and TP>=2 checks only the rank-0 file `rocm` 💬2
- [#72306](https://github.com/vllm-project/vllm/issues/72306) [Bug]: `PoolsideV1ToolParser` non-streaming (`stream: false`) silently wipes out all tool-call arguments to `"{}"` when a string `<arg_value>` contains `"</tool_call>"` `bug` `tool-calling` 💬1
- [#72149](https://github.com/vllm-project/vllm/issues/72149) [Bug]: Qwen4-35B-A3B-FP8 drops reasoning_tokens to 0 and enters infinite tool-call loop in multi-turn agentic workflows when reasoning_effort is low/high (works cleanly with reasoning_effort=none) `tool-calling` `qwen` 💬1
- [#72241](https://github.com/vllm-project/vllm/issues/72241) [Bug]: HadamardTransform skips 1 / sqrt(N) normalization on weight reload because scaled_data_ptrs is never cleared `bug` `quantization` 💬1
- [#72201](https://github.com/vllm-project/vllm/issues/72201) [Bug]: Transformers backend: modules built outside vLLM after their class is decorated skip forward hooks 💬1
- [#72193](https://github.com/vllm-project/vllm/issues/72193) [Bug]: OffloadingConnector stores freed sliding-window blocks after a connector cache reset with running requests 💬1
- [#72329](https://github.com/vllm-project/vllm/issues/72329) [RFC]: Park vLLM's local shared-memory queue waits instead of polling
- [#72315](https://github.com/vllm-project/vllm/issues/72315) [Bug]: Responses API streams vLLM's internal `{"input": ...}` JSON as a custom tool call's input when generation stops at `max_output_tokens` `tool-calling`
- [#72316](https://github.com/vllm-project/vllm/issues/72316) [Bug]: Long-audio transcription joins chunks with a doubled space (Whisper) or the wrong separator (translation)
- [#72314](https://github.com/vllm-project/vllm/issues/72314) [Bug]: chat/Responses `top_logprobs` lists the sampled token instead of the k-th most likely token when sampling picks a token outside the top k
- [#72303](https://github.com/vllm-project/vllm/issues/72303) [Bug]: Security issues in inter-process communication `bug`
- [#72305](https://github.com/vllm-project/vllm/issues/72305) [Bug]: `Ernie45ReasoningParser` streaming leaks raw `<response>...</response>` tags via `Parser.parse_delta` and slices `</response>` off-by-10 on multi-token chunks `bug` `tool-calling`
- [#72283](https://github.com/vllm-project/vllm/issues/72283) [Performance]: LoRA mapping updates can wait behind KV restores `performance`
- [#72299](https://github.com/vllm-project/vllm/issues/72299) [Doc]: deepseek_v41 specialized_decode AGENTS.md states pinned MXFP8 tactics cover 1-8 rows instead of 5-8 rows `deepseek`
- [#72298](https://github.com/vllm-project/vllm/issues/72298) [Doc]: Stale crate list, BenchError variants, and multi_turn.rs architecture in rust/AGENTS.md and rust/src/bench/AGENTS.md `rust`
- [#72297](https://github.com/vllm-project/vllm/issues/72297) [Doc]: Conflicting cargo nextest vs cargo test guidance and 32 KiB chain overflow across Rust AGENTS.md files `rust`
- [#72288](https://github.com/vllm-project/vllm/issues/72288) [Doc]: NVFP4 on SM120: the weight-only path (--linear-backend marlin --moe-backend marlin) is an accuracy knob, not only a fallback `quantization`
- [#72287](https://github.com/vllm-project/vllm/issues/72287) [Feature]: Qwen4Exp: build embed_tokens with quant_config so ModelOpt NVFP4 W4A16 embeddings load `qwen` `quantization`
- [#72284](https://github.com/vllm-project/vllm/issues/72284) [Performance]: Trace remaining MLA prefill metadata uploads during KV restores `performance`
- [#72282](https://github.com/vllm-project/vllm/issues/72282) [Performance]: Check when FlexAttention request IDs wait behind KV restores `performance`
- [#72281](https://github.com/vllm-project/vllm/issues/72281) [Performance]: FlashInfer page metadata can wait behind a KV restore `performance`
- [#72280](https://github.com/vllm-project/vllm/issues/72280) [Test] Catch sparse MLA chunks sharing a metadata staging pair
- [#72253](https://github.com/vllm-project/vllm/issues/72253) [Feature]: Restore opt-in early stopping for beam search
- [#72250](https://github.com/vllm-project/vllm/issues/72250) [Bug]: `CompressedTensorsW6A8Mxfp6` and `InputHadamardLinearMethod(rotate_weight=False)` use `del layer.*` instead of `move_parameter` / `retire_parameter`, breaking direct weight reload `bug` `quantization`
- [#72247](https://github.com/vllm-project/vllm/issues/72247) [Bug]: `ErgoResidual.process_weights_after_loading` reallocates buffer tensors out of place, leaving captured CUDA graphs with dangling pointers after weight reload `bug`
- [#72239](https://github.com/vllm-project/vllm/issues/72239) [Bug]: --moe-backend b12x crashes at startup on NVFP4 models with unquantized MTP MoE layer (Qwen4-35B-A3B-NVFP4 + MTP on SM120) `qwen` `quantization`
- [#72231](https://github.com/vllm-project/vllm/issues/72231) [RFC]: A NIXL transport for sharded weight transfer: `sharded_nixl` `kv-connector`
- [#72232](https://github.com/vllm-project/vllm/issues/72232) [Bug]: DeepSeek V3.2 tokenizer appends a second assistant header after a text prefix `deepseek`
- [#72224](https://github.com/vllm-project/vllm/issues/72224) [Bug]: Qwen2.5-Omni `use_audio_in_video` with fps < 1: prompt layout and M-RoPE positions disagree (audio tokens get video positions) `qwen`
- [#72198](https://github.com/vllm-project/vllm/issues/72198) [Bug]: NIXL sleep mode: after P and D both sleep, D can never handshake with P again (NIXL_ERR_NOT_ALLOWED, then NIXL_ERR_INVALID_PARAM) `kv-connector`
- [#72190](https://github.com/vllm-project/vllm/issues/72190) [bug]: kv event pub and replay ports collide across dp ranks when they are closer than the dp size, so a rank dies with address already in use
- [#72183](https://github.com/vllm-project/vllm/issues/72183) [Bug]: Direct weight reload on by default (#71565) adds ~0.94 GiB per GPU for serving without reloads, KV cache halved `intel-gpu` `quantization`
- [#72156](https://github.com/vllm-project/vllm/issues/72156) [Feature][ROCm]: EP fault-tolerance support (bounded all2all waits + rank masking) in a ROCm all2all backend (MoRI or ROCm DeepEP LL) `feature request` `rocm`

#### 🔒 Closed Issues
- [#50749](https://github.com/vllm-project/vllm/issues/50749) [Bug]: int8_per_token_head KV with prefix caching DISABLED corrupts the FIRST generated tokens (Gemma-4 hybrid, Triton, idle KV pool)
- [#72100](https://github.com/vllm-project/vllm/issues/72100) [Bug][Spec Decode] DFlash ignores the draft's trained block_size; num_speculative_tokens < block_size silently corrupts output
- [#72166](https://github.com/vllm-project/vllm/issues/72166) [Bug]: Passing boolean `false` for integer `logprobs` / `prompt_logprobs` returns HTTP 200 and silently **enables** logprobs (`0`) instead of rejecting with HTTP 400
- [#51420](https://github.com/vllm-project/vllm/issues/51420) [Bug]: System crash: Rust frontend aborts the process on prompt logprobs for a zero-token prompt
- [#72108](https://github.com/vllm-project/vllm/issues/72108) [Feature][Spec Decode] Record per-verify-step anchor positions for online draft co-training (Rollout Anchor Replay)
- [#57530](https://github.com/vllm-project/vllm/issues/57530) [RFC]: A failure spine for the Mooncake connectors
- [#71922](https://github.com/vllm-project/vllm/issues/71922) [Bug][KV Offload]: Aborted promotion of a leased key leaves it retained after its chunk is freed; get_stats() can fail assert retained <= resident
- [#71706](https://github.com/vllm-project/vllm/issues/71706) [Feature]: Support Sirocco-ASR-v1 main checkpoint (HybridAsrForConditionalGeneration)

### SGLang (`sgl-project/sglang`)

**Stars:** 39,477 · **Open issues:** 7,969 · **Last push:** <1h ago

No new releases were made today for SGLang. However, several significant updates were merged, including a fix for multimodal image processing to handle JPEG decoding on GPU and a retry mechanism for GPU image preprocessing after out-of-memory (OOM) errors. The documentation was also improved with mixed chunking instructions for the Qwen3-32B model and updates to NPU tutorials. Notably, a new issue was raised regarding audio parts sent to multimodal models without audio input, which are being silently dropped without error messages, highlighting a potential gap in error handling.

#### ✅ Merged PRs
- [#46123](https://github.com/sgl-project/sglang/pull/46123) [Fix] multimodal: Decode JPEGs on GPU with torchcodec and apply EXIF orientation
- [#55183](https://github.com/sgl-project/sglang/pull/55183) [Test] [NPU] dp_attn: lower the Moonlight GSM8K baseline to 0.80
- [#55647](https://github.com/sgl-project/sglang/pull/55647) [Fix] multimodal: Retry GPU image preprocessing on CPU after OOM for every processor
- [#54424](https://github.com/sgl-project/sglang/pull/54424) [Chore] deepseek: Bump sgl-deepseek-recipe to 0.2.3
- [#52617](https://github.com/sgl-project/sglang/pull/52617) [Fix] multimodal_gen: Reject diffusers_kwargs overrides of validated fields
- [#55347](https://github.com/sgl-project/sglang/pull/55347) [Doc] cookbook: Enable mixed chunking in the Qwen3-32B H200 command
- [#50621](https://github.com/sgl-project/sglang/pull/50621) [Perf] spec: DFlash2 fused candidate selection on SM100
- [#55853](https://github.com/sgl-project/sglang/pull/55853) [Doc] [Intel] Cookbook: Update the XPU&CPU Docker version to v1.0.0
- [#53285](https://github.com/sgl-project/sglang/pull/53285) [Fix] speculative: Pass int64 candidates to verify at adaptive steps=0
- [#53541](https://github.com/sgl-project/sglang/pull/53541) [Fix] scheduler: Send the timeout reason for a request aborted in chu…
- [#53728](https://github.com/sgl-project/sglang/pull/53728) [Fix] score: Reject empty items in multi-item scoring (--enable-mis)
- [#53699](https://github.com/sgl-project/sglang/pull/53699) [Perf] fused_moe: Add H200 Triton 3.8.0 configs for Hy4-Flash FP8 at TP4
- [#55604](https://github.com/sgl-project/sglang/pull/55604) [Fix] multimodal: Charge and free each cached image by its own bytes
- [#52915](https://github.com/sgl-project/sglang/pull/52915) [Perf] diffusion/kernels: Keep request sizes out of the LTX-2, Anima and Nomas RoPE constexprs
- [#53433](https://github.com/sgl-project/sglang/pull/53433) [Perf] cuda-graph: Raise the decode graph ceiling default to 128 for 20 to 35 GiB GPUs
- [#49500](https://github.com/sgl-project/sglang/pull/49500) [Fix] [AMD] dsv4: Use the gfx942 FP4 indexer kernels
- [#54196](https://github.com/sgl-project/sglang/pull/54196) [Feat] xpu: Consolidate simple XPU enablements
- [#55860](https://github.com/sgl-project/sglang/pull/55860) [Fix] [NPU] gemm: Read the device SM in fused_a_gemm only on CUDA
- [#54389](https://github.com/sgl-project/sglang/pull/54389) [Chore] deps: Bump FlashInfer to 0.7.6.post1
- [#54096](https://github.com/sgl-project/sglang/pull/54096) [Test] dsv41: Pin a quoted image placeholder rendering as text
- [#55847](https://github.com/sgl-project/sglang/pull/55847) [Refactor] aiter: Decide whether AITER is on in one use_aiter() helper
- [#55335](https://github.com/sgl-project/sglang/pull/55335) [Doc] [NPU] docs: update npu tutorials
- [#47693](https://github.com/sgl-project/sglang/pull/47693) [Fix] multi-tokenizer: Replay an abort that reaches the router before its generate
- [#55663](https://github.com/sgl-project/sglang/pull/55663) [Fix] [AMD] test_kv_checksum: Build fake CUDA tensors without touching a real device
- [#55844](https://github.com/sgl-project/sglang/pull/55844) [Fix] sgl-router: Hold PD prefill until decode's stream proves KV transfer
- [#46595](https://github.com/sgl-project/sglang/pull/46595) [Fix] openai: match tokenize and Responses reasoning effort to chat
- [#45862](https://github.com/sgl-project/sglang/pull/45862) [Perf] [NVIDIA] gemm: Add W8A16 small-M GEMM for GLM-5.2 block-FP8 decode projections
- [#54344](https://github.com/sgl-project/sglang/pull/54344) [CI] CI: Add CI permission for SYChen123
- [#51580](https://github.com/sgl-project/sglang/pull/51580) [Perf] moe: Align MXFP8 TRT-LLM expert weights as one stack
- [#51229](https://github.com/sgl-project/sglang/pull/51229) [Feat] scheduler: Allow lpm with priority scheduling
- [#53256](https://github.com/sgl-project/sglang/pull/53256) [Feat] [NVIDIA] mem_cache: Allocate the unified KV arena from the Mooncake custom memory pool
- [#53518](https://github.com/sgl-project/sglang/pull/53518) [Fix] tokenizer: Stop GLM-5.3 at a generated assistant turn marker
- [#45776](https://github.com/sgl-project/sglang/pull/45776) [Feat] attention: Block-bidirectional (prefix-LM) attention for decision models via bidir_prefix_len
- [#55842](https://github.com/sgl-project/sglang/pull/55842) [Refactor] layers: Move shared helpers out of model modules to their owners
- [#53482](https://github.com/sgl-project/sglang/pull/53482) [Perf] rust-server: Avoid cloning streamed chat responses before serialization
- [#54074](https://github.com/sgl-project/sglang/pull/54074) [Fix] linear: Run the same GEMM on every rank inside symmetric memory
- [#54082](https://github.com/sgl-project/sglang/pull/54082) [Fix] multimodal: Preserve narrow images in DeepSeek-V4.1 preprocessing
- [#54083](https://github.com/sgl-project/sglang/pull/54083) [Fix] multimodal: Reject unmatched DeepSeek-V4.1 images before loading
- [#54095](https://github.com/sgl-project/sglang/pull/54095) [Fix] dsv4: Bound the torch indexer fallback's cached arange tensors
- [#54842](https://github.com/sgl-project/sglang/pull/54842) [CI] pr-gate: Check every run in the rate-limit window instead of assuming the sixth passed
- [#54840](https://github.com/sgl-project/sglang/pull/54840) [Feat] flashinfer-autotune: Use the per-rank managed v2 stores under DP attention
- [#54533](https://github.com/sgl-project/sglang/pull/54533) [Perf] dflash: Optimize the DFlash draft step by fusing small kernels
- [#55841](https://github.com/sgl-project/sglang/pull/55841) [Refactor] deepseek: Compute borrowed device flags locally outside DeepSeek models
- [#49924](https://github.com/sgl-project/sglang/pull/49924) [Fix] disaggregation: Digest a window pool's Mamba entry at the request's state slots
- [#46472](https://github.com/sgl-project/sglang/pull/46472) [Fix] flashinfer: Read a replayed draft extend's whole sliding window
- [#46386](https://github.com/sgl-project/sglang/pull/46386) [Perf] unified-memory: Stage a fused draft's draft-extend metadata once per draft cycle
- [#46385](https://github.com/sgl-project/sglang/pull/46385) [Perf] speculative: Sample the multi-layer EAGLE draft proposal inside per-step draft-extend graphs
- [#46384](https://github.com/sgl-project/sglang/pull/46384) [Perf] unified-memory: Clear a fused draft's state block without a host sync
- [#46375](https://github.com/sgl-project/sglang/pull/46375) [Fix] mla: Attend each draft step's own tokens on flashmla and trtllm_mla
- [#45668](https://github.com/sgl-project/sglang/pull/45668) [Fix] triton: Size a captured draft extend by the runner's width
- [#53230](https://github.com/sgl-project/sglang/pull/53230) [Fix] diffusion/vae: Handle inference tensors during in-place normalization
- [#46813](https://github.com/sgl-project/sglang/pull/46813) [Perf] glm: Gather CP MoE inputs as one packed FP8 payload
- [#54417](https://github.com/sgl-project/sglang/pull/54417) [Fix] sgl-router: Abort prefill on decode failure or expiry in PD mode
- [#51685](https://github.com/sgl-project/sglang/pull/51685) [Fix] mem_cache: Bound and price hybrid SWA + Mamba window retention when checkpoints stall
- [#51682](https://github.com/sgl-project/sglang/pull/51682) [Fix] mem_cache: Carry running requests' window growth across admission passes
- [#52370](https://github.com/sgl-project/sglang/pull/52370) [Fix] multimodal_gen: Gate per-request torch profiling behind a server opt-in
- [#55506](https://github.com/sgl-project/sglang/pull/55506) [Fix] models: Import add_prefix from its new module in ModernBERT
- [#54471](https://github.com/sgl-project/sglang/pull/54471) [Test] diffusion/minimax-h3: Guard TP fallback for LoRA projections
- [#55425](https://github.com/sgl-project/sglang/pull/55425) [Fix] multimodal: Bound decoded audio and video selections
- [#55512](https://github.com/sgl-project/sglang/pull/55512) [Feat] mm: Bit-exact GPU resize for Qwen-VL image preprocessing
- [#55758](https://github.com/sgl-project/sglang/pull/55758) [CI] [AMD] nightly-benchmark: Run each model every other day
- [#55370](https://github.com/sgl-project/sglang/pull/55370) [Perf] [NVIDIA] gdn: Use 8-column value tiles for SM120 target verify
- [#55398](https://github.com/sgl-project/sglang/pull/55398) [Perf] diffusion: Convert Kandinsky 6 SR output pixels directly to FP16 on CPU
- [#55382](https://github.com/sgl-project/sglang/pull/55382) [Perf] diffusion: Reuse the first SANA-Video self-attention residual across serial CFG branches
- [#55350](https://github.com/sgl-project/sglang/pull/55350) [Perf] diffusion: Reuse conditioning at each Kandinsky 6 VSR decoder resolution
- [#55342](https://github.com/sgl-project/sglang/pull/55342) [Perf] Diffusion: reduce single-tile Hann stitching cost in Kandinsky 6 VSR
- [#55300](https://github.com/sgl-project/sglang/pull/55300) [Perf] Diffusion: capture dense cuDNN attention in FLUX.2 Klein B200 graphs

#### 🐛 New Issues
- [#55761](https://github.com/sgl-project/sglang/issues/55761) [Bug] Audio parts sent to a multimodal model without audio input are silently dropped (HTTP 200, no audio features) 💬3
- [#55769](https://github.com/sgl-project/sglang/issues/55769) [Bug] Qwen4`--mamba-ssm-dtype bfloat16` silently switches GDN prefill on SM90 from FlashInfer to Triton (no log line) 💬2
- [#55738](https://github.com/sgl-project/sglang/issues/55738) [Bug] Qwen3-VL family: concurrent large images are encoded in one ViT forward, which OOMs the scheduler and kills the server 💬2
- [#55816](https://github.com/sgl-project/sglang/issues/55816) [Feature] DeepSeek-V4.1 Prefill VPP: Upstreaming Roadmap 💬1
- [#55810](https://github.com/sgl-project/sglang/issues/55810) [Bug] `release_memory_occupation` / `resume_memory_occupation` only stashes `tp_worker` static buffers, leaving `draft_worker` buffers zeroed 💬1
- [#55814](https://github.com/sgl-project/sglang/issues/55814) [Bug] `outplace_fused_experts` and `fused_marlin_moe` return 2D `[M, D]` from `fake_impl` instead of 3D `[M, topk, D]` when `no_combine=True` 💬1
- [#55869](https://github.com/sgl-project/sglang/issues/55869) [Bug] Empty model_loader_extra_config survives normalization and crashes DefaultModelLoader
- [#55868](https://github.com/sgl-project/sglang/issues/55868) [Bug] attn_cp_size=0 passes ServerArgs validation and causes division by zero in rank derivation
- [#55809](https://github.com/sgl-project/sglang/issues/55809) [Feature] [NPU] MiniMax-H3 acceleration roadmap
- [#55833](https://github.com/sgl-project/sglang/issues/55833) [Bug] minimax-m3 tool parser returns the whole tool call as text when the model misnames a closing tag
- [#55729](https://github.com/sgl-project/sglang/issues/55729) [RFC] Landing QuACK kernels in SGLang
- [#55821](https://github.com/sgl-project/sglang/issues/55821) [Bug] Deterministic inference + `kv_cache_dtype=fp8_e4m3` on SM89: the auto-selected fa3 backend fails on the first request and the engine hangs
- [#55820](https://github.com/sgl-project/sglang/issues/55820) [Bug] Deterministic inference: dense AWQ/GPTQ (Marlin) linear layers are batch-variant on SM89, although same-order replays are identical
- [#55819](https://github.com/sgl-project/sglang/issues/55819) [Bug] Deterministic inference isn't batch invariant for FP8 linear layers on SM89 (L4)
- [#55813](https://github.com/sgl-project/sglang/issues/55813) [Bug] QSA block selection is not run-to-run deterministic: JIT fast_topk returns indices in atomic order and breaks k-th ties by arrival
- [#55799](https://github.com/sgl-project/sglang/issues/55799) [Bug] Decode CUDA graphs can count the shared expert twice on DeepSeek-V4.1-Flash-1017, causing long generations to drift
- [#55772](https://github.com/sgl-project/sglang/issues/55772) [Bug] Qwen4 (qwen4_exp): QSA prefix_lens % 4 == 0 assert triggered under ForwardMode.MIXED (--enable-mixed-chunk)
- [#55762](https://github.com/sgl-project/sglang/issues/55762) Withdrawn security report (resubmitting via private reporting)
- [#55750](https://github.com/sgl-project/sglang/issues/55750) [Bug] Attention DP with a small `--max-running-requests` fails CUDA graph capture: `AssertionError: capture_bs=[]`
- [#55744](https://github.com/sgl-project/sglang/issues/55744) [Playground] Verified cell: rtxpro6000 / 35b-a3b / fp8 / dflash2 / single
- [#55739](https://github.com/sgl-project/sglang/issues/55739) [Bug] Qwen4 (`qwen4` branch): `--kv-cache-dtype nvfp4` crashes at startup with `KeyError: 'float4_e2m1fn_x2'` instead of an argument error

#### 🔒 Closed Issues
- [#39684](https://github.com/sgl-project/sglang/issues/39684) [Bug] sgl-deep-gemm 0.2.0: SM90 weight-scale transform returns a non-owning alias (follow-up to #32188)
- [#41579](https://github.com/sgl-project/sglang/issues/41579) [Bug] Hybrid-SWA + radix cache: admission livelock when the SWA prefix lock pins a finished request's untrimmed last chunk
- [#38202](https://github.com/sgl-project/sglang/issues/38202) [Bug] DFLASH/DSPARK draft KV pool budget uses `tp_size` instead of `attn_tp_size`, causing OOM under DP attention in Kimi-K3
- [#36711](https://github.com/sgl-project/sglang/issues/36711) [Bug] GLM-5.3-Flash (glm5_next) crashes on startup with --moe-runner-backend flashinfer_trtllm: IndexError index 288 out of bounds in logical_to_all_physical
- [#41609](https://github.com/sgl-project/sglang/issues/41609) [Bug] GLM-5.3-Flash-NVFP4 teacher-forced logprobs drift vs v0.5.20 on SM100 after 2026-09-18..09-21 (suspect #39688 KDA fusion gate)
- [#42146](https://github.com/sgl-project/sglang/issues/42146) [Bug] DeepSeek-V4 on SM120: the default SGLANG_FP8_PAGED_MQA_LOGITS_TORCH=True also turns off the C4 indexer's row-chunk planner (+3.3–3.8 GiB at 128k)
- [#39271](https://github.com/sgl-project/sglang/issues/39271) [Bug] DP scheduler rank can permanently stop processing requests after a near-KV-capacity request is cancelled
- [#36653](https://github.com/sgl-project/sglang/issues/36653) [Bug] NEXTN/MTP speculative decoding fails to load MTP MoE weights under TP>1 for Glm5NextForConditionalGeneration (GLM-5.3-Flash)
- [#42544](https://github.com/sgl-project/sglang/issues/42544) [Bug] /update_weights_from_disk: is_async / keep_pause / token_step have no effect, num_paused_requests is always 0
- [#43075](https://github.com/sgl-project/sglang/issues/43075) [Bug] GPU JPEG decode can overwrite memory that queued GPU work still reads
- [#50119](https://github.com/sgl-project/sglang/issues/50119) [Bug] GLM-5.3 low/high reasoning_effort emits <|assistant|> after final answer and continues generating
- [#43007](https://github.com/sgl-project/sglang/issues/43007) MiniMax-H3: blocky moving face in pre-encode RGB at 32 steps / short_edge 768 (evidence pack; exact prompt withheld)
- [#39568](https://github.com/sgl-project/sglang/issues/39568) [Bug] Kimi-K3 cookbook image (sglang 0.5.16) hangs in the first TP16 decode step on 4 nodes x 4 GB200
- [#52353](https://github.com/sgl-project/sglang/issues/52353) [Bug] multimodal_gen: Client-controlled `profile` parameters on `/v1/images/generations` allow unbounded profiler trace writes to disk
- [#54979](https://github.com/sgl-project/sglang/issues/54979) [CI] [AMD] Runner maintenance switch for PR Test (AMD)
- [#42993](https://github.com/sgl-project/sglang/issues/42993) [Bug] [model-gateway] Removed worker gauges are overwritten by in-flight health checks and requests
- [#52543](https://github.com/sgl-project/sglang/issues/52543) [Bug] multimodal_gen: Unfiltered `diffusers_kwargs` in `POST /v1/videos` allows validation bypass and GPU OOM
- [#53271](https://github.com/sgl-project/sglang/issues/53271) [Bug] Adaptive speculative decoding crashes at steps=0 when the overlap scheduler is off
- [#54071](https://github.com/sgl-project/sglang/issues/54071) [Bug] --enable-symm-mem: RowParallelLinear's rank-0-only bias GEMM grows the symmetric pool on rank 0 alone and deadlocks window registration with PyTorch eager cuBLAS workspaces
- [#54364](https://github.com/sgl-project/sglang/issues/54364) [Bug] sgl-router: Decode rejection/failure does not abort detached Prefill, leaving Prefill stuck until bootstrap timeout
- [#53229](https://github.com/sgl-project/sglang/issues/53229) [Bug] Hy-Nomas offline generation fails with VAE CPU offload
- [#55762](https://github.com/sgl-project/sglang/issues/55762) Withdrawn security report (resubmitting via private reporting)

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 137,968 · **Open issues:** 2,897 · **Last push:** <1h ago

On December 7, 2026, llama.cpp released several new versions, including b13042, which introduced a fix for pinning host experts when the MOE cache is enabled, alongside updates like b13041 that resolved an issue with templates dropping media markers. Notable merged pull requests included enhancements for CUDA optimizations and server functionalities, particularly the addition of named tool support for Anthropics in pull request #33931. However, the day was not without its challenges, as users reported significant performance degradation in the Qwen3.8 27B model in issue #33883, and multiple evaluation bugs emerged related to CUDA and SYCL backends.

#### 🚀 New Releases
- [b13042](https://github.com/ggml-org/llama.cpp/releases/tag/b13042) b13042
- [b13041](https://github.com/ggml-org/llama.cpp/releases/tag/b13041) b13041
- [b13040](https://github.com/ggml-org/llama.cpp/releases/tag/b13040) b13040
- [b13039](https://github.com/ggml-org/llama.cpp/releases/tag/b13039) b13039
- [b13037](https://github.com/ggml-org/llama.cpp/releases/tag/b13037) b13037
- [b13036](https://github.com/ggml-org/llama.cpp/releases/tag/b13036) b13036
- [b13035](https://github.com/ggml-org/llama.cpp/releases/tag/b13035) b13035
- [b13034](https://github.com/ggml-org/llama.cpp/releases/tag/b13034) b13034
- [b13033](https://github.com/ggml-org/llama.cpp/releases/tag/b13033) b13033
- [b13032](https://github.com/ggml-org/llama.cpp/releases/tag/b13032) b13032

#### ✅ Merged PRs
- [#33612](https://github.com/ggml-org/llama.cpp/pull/33612) Pin host experts when MOE cache is enabled with -lm auto
- [#33931](https://github.com/ggml-org/llama.cpp/pull/33931) server : add named tool support for anthropic
- [#33933](https://github.com/ggml-org/llama.cpp/pull/33933) server: fix for templates dropping media marker
- [#32728](https://github.com/ggml-org/llama.cpp/pull/32728) [sycl] XMX enablement 1/4 - XMX Compat layer
- [#32457](https://github.com/ggml-org/llama.cpp/pull/32457) [SYCL] Convert the bat,ps1 script files to windows CRLF
- [#33791](https://github.com/ggml-org/llama.cpp/pull/33791) CUDA: speed up im2col when IC*KH*KW is small
- [#33707](https://github.com/ggml-org/llama.cpp/pull/33707) cuda : fuse 3-op SIGMOID -> SCALE -> DSV4_HC_POST for qwen4exp
- [#32867](https://github.com/ggml-org/llama.cpp/pull/32867) HIP: implement a dpp path for warp_prefix_inclusive_sum
- [#33811](https://github.com/ggml-org/llama.cpp/pull/33811) test-mtmd-model: Fix MSVC build
- [#33618](https://github.com/ggml-org/llama.cpp/pull/33618) CUDA: skip the slots with id -1 in MUL_MAT_ID and ADD_ID
- [#33861](https://github.com/ggml-org/llama.cpp/pull/33861) hexagon: support for mixed quant types in fused MUL_MAT_NX
- [#33563](https://github.com/ggml-org/llama.cpp/pull/33563) Docker: use absolute paths for tools.sh
- [#33533](https://github.com/ggml-org/llama.cpp/pull/33533) metal : add native F8_E4M3 support
- [#33865](https://github.com/ggml-org/llama.cpp/pull/33865) vulkan: Disable BDA for MoltenVK
- [#33887](https://github.com/ggml-org/llama.cpp/pull/33887) metal : fix FA kv_rows extra buffer sizing for quantized KV
- [#33845](https://github.com/ggml-org/llama.cpp/pull/33845) ui: keep the chat form responsive while typing in long conversations
- [#33538](https://github.com/ggml-org/llama.cpp/pull/33538) vulkan : support strided F32 inputs for OUT_PROD
- [#33796](https://github.com/ggml-org/llama.cpp/pull/33796) ui: keep a new chat's first message on screen; expand the chat form only by hand

#### 🐛 New Issues
- [#33883](https://github.com/ggml-org/llama.cpp/issues/33883) Misc. bug: Significantly degraded performance on version 1.0.0 compared to 0.9.0 in Qwen3.8 27B `bug-unconfirmed` 💬3
- [#33945](https://github.com/ggml-org/llama.cpp/issues/33945) Performance: Qwen4-35B-A3B decode falls to ~12 t/s at 100-190K context on CUDA (QSA indexer uses plain ops with 4 heads) 💬2
- [#33894](https://github.com/ggml-org/llama.cpp/issues/33894) Feature Request: Add a Kunlunxin XPU backend `enhancement` 💬2
- [#33871](https://github.com/ggml-org/llama.cpp/issues/33871) Eval bug: CUDA illegal memory access on ~20K token prefill with Qwen4-35B-A3B (qwen4exp) when -fa on, OK with -fa off `bug-unconfirmed` 💬2
- [#33929](https://github.com/ggml-org/llama.cpp/issues/33929) Vulkan: Adreno 6xx (Turnip) decode is 1.8 t/s on master vs 25 t/s with a local patch stack; which parts would you take upstream? 💬1
- [#33943](https://github.com/ggml-org/llama.cpp/issues/33943) Eval bug: Images processing for 20+ minutes, Qwen4-35B-A3B `bug-unconfirmed` 💬1
- [#33892](https://github.com/ggml-org/llama.cpp/issues/33892) Eval bug: MUSA (MTT S80 / mp_21): host warp_size=128 vs device 32 makes all quantized MMVQ matmuls produce garbage `bug-unconfirmed` 💬1
- [#33862](https://github.com/ggml-org/llama.cpp/issues/33862) Eval bug: vulkan: Qwen4-35B-A3B (qwen4exp) outputs slash (////) spam on multi-GPU Polaris10 (7x RX 580) with split-mode=layer `bug-unconfirmed` 💬1
- [#33870](https://github.com/ggml-org/llama.cpp/issues/33870) Feature Request: metal : tune the few-row MMA thresholds per GPU family (Q8_0 at 2 rows is slower on M1) 💬1
- [#33942](https://github.com/ggml-org/llama.cpp/issues/33942) Eval bug: qwen4 running only uses 3 of 6 Tesla V100(16G) GPUs `bug-unconfirmed`
- [#33941](https://github.com/ggml-org/llama.cpp/issues/33941) Eval bug: SYCL: oneDNN BF16 GEMM is not run-to-run deterministic (bit-identical inputs give different outputs); Qwen4-35B-A3B greedy outputs differ between identical runs (self-KLD 0.008)
- [#33940](https://github.com/ggml-org/llama.cpp/issues/33940) Eval bug: SYCL: BF16 batched MUL_MAT falls back to one oneDNN GEMM per slice, so ggml-org Qwen4-35B-A3B Q4_K_M decodes at ~5 t/s on Arc (UD-Q4_K_XL: ~65)
- [#33936](https://github.com/ggml-org/llama.cpp/issues/33936) Misc. bug: Metal: false memory dependencies between adjacent memory ranges `bug-unconfirmed`
- [#33934](https://github.com/ggml-org/llama.cpp/issues/33934) server: /v1/messages renders a lone text block differently from the same text as a string, so the prompt cache misses
- [#33858](https://github.com/ggml-org/llama.cpp/issues/33858) Eval bug: Phi-1/2, OLMoE and dots.llm1 checkpoints with grouped-query attention fail to load (attn_k / attn_k_norm wrong shape)
- [#33897](https://github.com/ggml-org/llama.cpp/issues/33897) Qwen tool-call grammar drops all arguments when properties and oneOf share the schema root
- [#33919](https://github.com/ggml-org/llama.cpp/issues/33919) Eval bug: --override-kv is silently ignored for metadata keys stored as GGUF arrays
- [#33914](https://github.com/ggml-org/llama.cpp/issues/33914) Feature Request: --ram-floor-mb to keep some of system RAM free in MoE models (smoother experience + longer ssd life) `enhancement`
- [#33908](https://github.com/ggml-org/llama.cpp/issues/33908) Misc. bug: -ot per_layer_token_embd=CPU fails to apply when fit=on `bug-unconfirmed`
- [#33859](https://github.com/ggml-org/llama.cpp/issues/33859) Eval bug: Command R / Command R7B checkpoints with an untied lm_head fail to convert (Can not map tensor 'lm_head.weight')
- [#33855](https://github.com/ggml-org/llama.cpp/issues/33855) json_schema: string maxLength is ignored when pattern is also present
- [#33882](https://github.com/ggml-org/llama.cpp/issues/33882) Eval bug: Garbled output on gfx1152 Qwen4-35B-A3B-Q4_K_M `bug-unconfirmed`
- [#33876](https://github.com/ggml-org/llama.cpp/issues/33876) Misc. bug: graph never reused with a unified KV cache and flash attention for K-only, DSA and MSA attention inputs
- [#33857](https://github.com/ggml-org/llama.cpp/issues/33857) Eval bug: DeepSeek-V2/V3 models without a Q LoRA fail to load unless they have 26 or 27 layers (key not found: deepseek2.attention.q_lora_rank)

#### 🔒 Closed Issues
- [#33883](https://github.com/ggml-org/llama.cpp/issues/33883) Misc. bug: Significantly degraded performance on version 1.0.0 compared to 0.9.0 in Qwen3.8 27B
- [#33274](https://github.com/ggml-org/llama.cpp/issues/33274) Eval bug: Qwen3.8 27B crashes on startup with MTP and --split-mode tensor
- [#33827](https://github.com/ggml-org/llama.cpp/issues/33827) Vulkan: gfx1151 (Strix Halo) crashes with 0xC0000409 on Qwen4-35B-A3B whenever a decode step has more than one token; `GGML_VK_DISABLE_COOPMAT=1` works around it
- [#33801](https://github.com/ggml-org/llama.cpp/issues/33801) Misc. bug: When using quantized KV cache, the metal compute buffer allocation causes out of memory crash.
- [#33855](https://github.com/ggml-org/llama.cpp/issues/33855) json_schema: string maxLength is ignored when pattern is also present

### Ollama (`ollama/ollama`)

**Stars:** 189,405 · **Open issues:** 5,001 · **Last push:** 2d ago

On December 7, 2026, Ollama experienced a routine maintenance day with no releases or merged pull requests. Among the new issues, the most notable is issue #20221, where users reported that turning thinking off had no effect, as `think: false` is dropped before reaching the `/api/chat` endpoint. Additionally, issue #20219 highlights a performance regression, indicating that cold model load times have approximately doubled from version 0.40.19 to 0.40.21. Several other concerns regarding the MLX runner and agent customization settings were also raised, reflecting a range of challenges facing users.

#### 🐛 New Issues
- [#20221](https://github.com/ollama/ollama/issues/20221) Desktop app: turning thinking off has no effect — `think: false` is dropped before it reaches `/api/chat` 💬4
- [#20223](https://github.com/ollama/ollama/issues/20223) Structured outputs: a nullable string field gets JSON punctuation (`"} , "`) instead of the value when the model prefers an unquoted number 💬3
- [#20216](https://github.com/ollama/ollama/issues/20216) mlx runner panic: [metal::malloc] Resource limit (499000) exceeded during long agentic session (qwen4:35b-a3b-nvfp4)" `bug` `mlx` 💬2
- [#20234](https://github.com/ollama/ollama/issues/20234) MLX runner: JSON schema format allows unbounded whitespace (no max_whitespace_cnt) 💬1
- [#20232](https://github.com/ollama/ollama/issues/20232) MAcOS brew installer lacks support for not MLX models `bug` 💬1
- [#20230](https://github.com/ollama/ollama/issues/20230) Qwen4: normal-EOS response without </think> is returned entirely as thinking 💬1
- [#20224](https://github.com/ollama/ollama/issues/20224) [Ollama desktop] Setting for agent customization prompt `feature request` `app` 💬1
- [#20219](https://github.com/ollama/ollama/issues/20219) Cold model load ~2x slower on 0.40.21 vs 0.40.19 (direct-IO loader, DGX Spark, 81 GB MoE model) 💬1
- [#20227](https://github.com/ollama/ollama/issues/20227) With OLLAMA_NUM_PARALLEL>1, a conversation moves between slots, and hybrid/SWA models re-process the whole prompt each time
- [#20225](https://github.com/ollama/ollama/issues/20225) macOS Desktop Web Search exceeds local model context limit and returns HTTP 400 `bug`
- [#20220](https://github.com/ollama/ollama/issues/20220) Request: Host qwen4 (qwen4:35b-a3b) on Ollama Cloud `model` `cloud`

#### 🔒 Closed Issues
- [#20221](https://github.com/ollama/ollama/issues/20221) Desktop app: turning thinking off has no effect — `think: false` is dropped before it reaches `/api/chat`
- [#20223](https://github.com/ollama/ollama/issues/20223) Structured outputs: a nullable string field gets JSON punctuation (`"} , "`) instead of the value when the model prefers an unquoted number
- [#20021](https://github.com/ollama/ollama/issues/20021) `ollama launch` context-window lookup fails for model references ending in `:latest:local`

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,631 · **Open issues:** 5,986 · **Last push:** 2h ago

On December 7, 2026, there were no new releases for LiteLLM, but several important changes were made through merged pull requests. Notable fixes included enhancements to pricing structures and billing processes, such as the backporting of scheduled pricing to the lts/1.108.x branch and improvements to handling registered flat rates during scheduled tier applications. Key updates in functionality were also implemented for model interactions, with enhancements to serve chat and completion outputs efficiently and fixes for counting tokens under specific conditions. The day saw the emergence of several new issues, particularly a bug (#56669) concerning the Proxy /v1/models endpoint, where duplicate model entries are returned due to shared model names across multiple deployment aliases, signaling potential confusion for users.

#### ✅ Merged PRs
- [#56686](https://github.com/BerriAI/litellm/pull/56686) feat(cost): backport scheduled pricing to lts/1.108.x (#55376)
- [#56688](https://github.com/BerriAI/litellm/pull/56688) fix(cost): keep registered flat rates when scheduled tiers apply
- [#56684](https://github.com/BerriAI/litellm/pull/56684) fix(cost-map): backport Fal result billing and Realtime vision to LTS
- [#55457](https://github.com/BerriAI/litellm/pull/55457) feat(gateway): serve /v1/messages deployments that set model_info.mode to chat or completion
- [#55862](https://github.com/BerriAI/litellm/pull/55862) fix(token_counter): count OpenAI input_audio content blocks instead of raising (internal copy of #40188)
- [#56670](https://github.com/BerriAI/litellm/pull/56670) fix(bedrock): stream text, finish reason and usage for Bedrock Mistral chat models on bedrock/invoke
- [#55254](https://github.com/BerriAI/litellm/pull/55254) fix(cohere): send strict_tools instead of per-tool strict and drop tool call index on v2 chat
- [#56414](https://github.com/BerriAI/litellm/pull/56414) fix(bedrock): count bedrock/mantle models on Mantle in one request
- [#56421](https://github.com/BerriAI/litellm/pull/56421) fix(responses): reject bridged messages without a role
- [#56667](https://github.com/BerriAI/litellm/pull/56667) fix(bedrock): send the OpenAI chat body to Invoke for Qwen3 and new Mistral models
- [#56664](https://github.com/BerriAI/litellm/pull/56664) fix(bedrock): send the OpenAI chat body to Invoke for Qwen3 and new Mistral models
- [#56420](https://github.com/BerriAI/litellm/pull/56420) test(vertex_ai): speed up the batch json_schema memory tests and trace 16 frames again
- [#55913](https://github.com/BerriAI/litellm/pull/55913) fix(proxy): disable use_responses_lite on Codex catalog stock GPT entries
- [#56663](https://github.com/BerriAI/litellm/pull/56663) test(migrations): make the lock-timeout retry test independent of Prisma lock order
- [#55346](https://github.com/BerriAI/litellm/pull/55346) fix(proxy): bill a refused /v1/messages stream when the client disconnects
- [#56232](https://github.com/BerriAI/litellm/pull/56232) fix(accounting): split contended retry batches by team and defer lock timeouts without an attempt
- [#56661](https://github.com/BerriAI/litellm/pull/56661) fix(proxy): count xAI grok tokens with xAI's tokenizer
- [#55735](https://github.com/BerriAI/litellm/pull/55735) feat(router): add stream_ttft_timeout to bound time to first streamed output
- [#56395](https://github.com/BerriAI/litellm/pull/56395) fix(proxy): keep an HTTPException's headers when shaping it into an OpenAI error
- [#56360](https://github.com/BerriAI/litellm/pull/56360) fix(model-catalog): let the cost map check accept web_search_tool_cost_per_query where LiteLLM bills it
- [#56651](https://github.com/BerriAI/litellm/pull/56651) fix(responses): keep one Claude thinking block per past turn so follow-ups after web search work (lts/1.108.x)
- [#56650](https://github.com/BerriAI/litellm/pull/56650) fix(anthropic): drop clear_thinking edits whenever thinking is dropped (lts/1.108.x)
- [#56613](https://github.com/BerriAI/litellm/pull/56613) test(spend): check AI tool tags on native spend rows
- [#56615](https://github.com/BerriAI/litellm/pull/56615) test(mcp): check the mapped user role returned by token exchange
- [#56599](https://github.com/BerriAI/litellm/pull/56599) test(otel): expect the AI-tool tag on Langfuse traces
- [#56614](https://github.com/BerriAI/litellm/pull/56614) test(policies): expect the AI tool tag on spend rows
- [#56625](https://github.com/BerriAI/litellm/pull/56625) build(deps): clear OSV findings in filelock, cross-spawn, and minimatch
- [#56605](https://github.com/BerriAI/litellm/pull/56605) feat(model-catalog): read bedrock_invoke_takes_openai_chat_body so the Bedrock Invoke chat body rows pass the cost map guard
- [#56622](https://github.com/BerriAI/litellm/pull/56622) fix(accounting): cap concurrent spend deliveries on rc/1.113.0
- [#56621](https://github.com/BerriAI/litellm/pull/56621) fix(accounting): cap concurrent spend deliveries on stable/1.112.x

#### 🐛 New Issues
- [#56669](https://github.com/BerriAI/litellm/issues/56669) [Bug]: Proxy /v1/models endpoint returns duplicate model entries when multiple deployment aliases share the same model_name `bug` `llm translation` 💬2
- [#56740](https://github.com/BerriAI/litellm/issues/56740) [Bug]: OVHcloud transcription drops the documented diarize field `llm translation` 💬1
- [#56738](https://github.com/BerriAI/litellm/issues/56738) [Bug]: Recraft image edit always sends strength 0.2 and drops negative_prompt / style_id `llm translation` 💬1
- [#56735](https://github.com/BerriAI/litellm/issues/56735) [Bug]: Mistral text-to-speech silently drops documented request fields (expressiveness, watermarking, ...) `llm translation` 💬1
- [#56733](https://github.com/BerriAI/litellm/issues/56733) [Bug]: Mistral transcription sends context_bias and speaker_references as Python reprs `llm translation` 💬1
- [#56731](https://github.com/BerriAI/litellm/issues/56731) [Bug]: RunwayML text-to-speech polls tasks on api.dev.runwayml.com even when api_base is set 💬1
- [#56728](https://github.com/BerriAI/litellm/issues/56728) [Bug]: RunwayML image generation polls tasks on api.dev.runwayml.com even when api_base is set 💬1
- [#56726](https://github.com/BerriAI/litellm/issues/56726) [Bug]: RunwayML image generation sends ratio 1792:1024 / 1024:1792, which Runway doesn't accept `llm translation` 💬1
- [#56724](https://github.com/BerriAI/litellm/issues/56724) [Bug]: MiniMax TTS auth and rate-limit errors surface as 500 "No audio data in MiniMax response" 💬1
- [#56722](https://github.com/BerriAI/litellm/issues/56722) [Bug]: Fireworks rerank silently drops instruction instead of sending it as task `llm translation` 💬1
- [#56720](https://github.com/BerriAI/litellm/issues/56720) [Bug]: Fireworks rerank prepends fireworks/ to deployment paths, so dedicated rerankers can't be called 💬1
- [#56717](https://github.com/BerriAI/litellm/issues/56717) [Bug]: Stability sd3.5-medium and sd3.5-large-turbo always render (and bill) as sd3.5-large 💬1
- [#56715](https://github.com/BerriAI/litellm/issues/56715) [Bug]: Perplexity embeddings forward encoding_format "float", which Perplexity does not support `llm translation` 💬1
- [#56713](https://github.com/BerriAI/litellm/issues/56713) [Bug]: Perplexity base64_binary embeddings are decoded as int8 and come back as garbage floats 💬1
- [#56711](https://github.com/BerriAI/litellm/issues/56711) [Bug]: Infinity embeddings ignore dimensions because LiteLLM sends it as output_dimension `llm translation` 💬1
- [#56709](https://github.com/BerriAI/litellm/issues/56709) [Bug]: OVHcloud embeddings reject dimensions, though OVHcloud documents it `llm translation` 💬1
- [#56707](https://github.com/BerriAI/litellm/issues/56707) [Bug]: Voyage embeddings fail with 400 when encoding_format is "float" `llm translation` 💬1
- [#56696](https://github.com/BerriAI/litellm/issues/56696) [Bug]: v1.109.1: HTTP 200 + null body when all attempts 429 (no fallback); /v1/messages crashes (NoneType choices); SpendLogs row lost (relates #43165) `llm translation` `claude code` 💬1
- [#56704](https://github.com/BerriAI/litellm/issues/56704) [Bug]: Mistral chat rejects logprobs, top_logprobs and prediction, though Mistral documents them `llm translation` 💬1
- [#56702](https://github.com/BerriAI/litellm/issues/56702) [Bug]: DeepInfra chat rejects seed and logprobs and drops user, though DeepInfra documents all three `llm translation` 💬1
- [#56700](https://github.com/BerriAI/litellm/issues/56700) [Bug]: Groq transcription rejects timestamp_granularities, so word timestamps are unavailable `llm translation` 💬1
- [#56698](https://github.com/BerriAI/litellm/issues/56698) [Bug]: Hyperbolic calls fail with 404 "endpoint has been decommissioned" because the default api_base is api.hyperbolic.xyz 💬1
- [#56672](https://github.com/BerriAI/litellm/issues/56672) [Bug]: /v1/messages to a non-Anthropic anthropic-compatible deployment forwards Claude Code tool blocks the backend rejects with 400 `llm translation` `claude code` 💬1
- [#56657](https://github.com/BerriAI/litellm/issues/56657) [Bug]: Responses response.metadata marks output started and suppresses pre-output retries `bug` 💬1
- [#56798](https://github.com/BerriAI/litellm/issues/56798) [Feature]: Add opt-in Responses agent_message conversion for hosted_vllm and custom_openai `llm translation`
- [#56794](https://github.com/BerriAI/litellm/issues/56794) [Bug]: Model Armor guardrail skips video / image generation requests ("No messages in data")
- [#56690](https://github.com/BerriAI/litellm/issues/56690) [Feature]: Add make run-proxy command for starting the local proxy
- [#56668](https://github.com/BerriAI/litellm/issues/56668) [Feature]: Support OpenCode Go and Zen Providers with the unified decision routes `enhancement` `llm translation`
- [#56626](https://github.com/BerriAI/litellm/issues/56626) [Bug]: max_budget_per_session does not charge session spend when requests carry native metadata on litellm_metadata routes (e.g. /v1/messages) `bug` `llm translation` `claude code`

#### 🔒 Closed Issues
- [#25563](https://github.com/BerriAI/litellm/issues/25563) Feature Request: support per-model SOCKS5 / outbound proxy settings in LiteLLM Proxy
- [#20727](https://github.com/BerriAI/litellm/issues/20727) [Bug]: Gemini (vertex_ai) pass-through stopped working with stable v1.81.3, was working with stable v1.81.0. Using default fallbacks wrongly
- [#32202](https://github.com/BerriAI/litellm/issues/32202) [Bug]: `pass_through_endpoints` + `forward_headers: true` contradicts the header-forwarding docs — forwards the proxy `Authorization` upstream (key leak) and does NOT strip the `x-pass-` prefix
- [#29583](https://github.com/BerriAI/litellm/issues/29583) [Bug]: OpenTelemetry error after upgrading to 1.87.0
- [#38926](https://github.com/BerriAI/litellm/issues/38926) [Bug]: `stream_options.include_usage=true` collapses streamed tool-call arguments into an end-of-stream burst
- [#50176](https://github.com/BerriAI/litellm/issues/50176) [Feature]: Configurable TTFT timeout across streaming endpoints
- [#38949](https://github.com/BerriAI/litellm/issues/38949) [Bug]: Disabled public models with no team assignment appear attached to specific teams in UI
- [#38459](https://github.com/BerriAI/litellm/issues/38459) [Bug]: token_counter raises on OpenAI `input_audio` content blocks — context-window & prompt-caching pre-call checks silently skip, /utils/token_counter 500s
- [#46630](https://github.com/BerriAI/litellm/issues/46630) [Bug]: Proxy 429 responses on /v1/messages drop the retry-after header that /v1/chat/completions preserves
- [#38965](https://github.com/BerriAI/litellm/issues/38965) Homebrew setup not complete
- [#41290](https://github.com/BerriAI/litellm/issues/41290) Cohere v2 chat: synthetic tool_call.index field leaks back into request, breaks multi-turn tool calling
- [#54421](https://github.com/BerriAI/litellm/issues/54421) [Bug]: /guardrails/apply_guardrail drops guardrail HTTPException headers (e.g. Retry-After) that /v1/chat/completions keeps

### Unsloth (`unslothai/unsloth`)

**Stars:** 81,741 · **Open issues:** 808 · **Last push:** <1h ago

On December 7, 2026, Unsloth did not release any new versions but saw significant activity with multiple merged pull requests. Notable changes included the redesign of the Live monitor in Studio, enhancements for bf16 support, and improvements to tool approvals and media handling on Linux AMD APUs. Contributions to optimize model fine-tuning and improved compatibility across various platforms were also made, such as refined memory management for Windows and increased efficiency in using MiniMax models. Meanwhile, key new issues surfaced, including a bug related to the search conversation tool and an urgent fix prompted by a recent update to llama.cpp, highlighting ongoing challenges in maintaining compatibility and performance.

#### ✅ Merged PRs
- [#21942](https://github.com/unslothai/unsloth/pull/21942) Studio: redesign the Live monitor, add swap and proportional resize, fix its CPU reading
- [#21939](https://github.com/unslothai/unsloth/pull/21939) bf16 SR: traced rounding steps work on torch that cannot record a Generator
- [#20825](https://github.com/unslothai/unsloth/pull/20825) Studio: honor remembered tool approvals in background chats
- [#20625](https://github.com/unslothai/unsloth/pull/20625) Studio: keep image and video models beside chat on Linux AMD APUs (price the GTT pool)
- [#20485](https://github.com/unslothai/unsloth/pull/20485) Studio: report tool_use when a forced tool call finishes with stop
- [#21940](https://github.com/unslothai/unsloth/pull/21940) Studio: W8A8 for FLUX.3 Klein Base int8 on gfx1151, 8-warp rotq on Triton 3.8
- [#21930](https://github.com/unslothai/unsloth/pull/21930) Unsloth Studio: retry a Windows Vulkan AMD first-request crash once with --ctx-checkpoints 0
- [#21936](https://github.com/unslothai/unsloth/pull/21936) FSDP2 chunked lm_head losses: keep the head gathered only for forwards that skip it, skip refs and head-only training
- [#21938](https://github.com/unslothai/unsloth/pull/21938) Tests: XPU vLLM gate harness runs the int8 refusal #21927 added
- [#21911](https://github.com/unslothai/unsloth/pull/21911) Block compile: opt-in compiled padding-free rows on T4 and other pre-Ampere GPUs
- [#21317](https://github.com/unslothai/unsloth/pull/21317) Studio: preserve whitespace in skill resource filenames
- [#21929](https://github.com/unslothai/unsloth/pull/21929) Studio diffusion: split FLUX.3 Klein single-image steps by tokens on two cards
- [#21926](https://github.com/unslothai/unsloth/pull/21926) MoE autotune on gfx1151: fit pretuned tiles to LDS on Triton 3.8+, shortlist only tiles that compile
- [#21927](https://github.com/unslothai/unsloth/pull/21927) INT8 full finetuning: refuse float32 training on GPUs without bfloat16
- [#21928](https://github.com/unslothai/unsloth/pull/21928) Studio: load MiniMax-H3-Image GGUF on AMD ROCm hosts with the mirror Vulkan sd.cpp build
- [#21925](https://github.com/unslothai/unsloth/pull/21925) Int8 LoRA base: convert a block FP8 checkpoint layer by layer instead of loading its 16-bit copy
- [#21923](https://github.com/unslothai/unsloth/pull/21923) Studio MiniMax-H3: keep the denoiser's fp32 layers strict (no TF32 on the default tier), compile kept
- [#21924](https://github.com/unslothai/unsloth/pull/21924) Ulysses context parallel: turn off NCCL graph buffer registration on NCCL < 2.32.3
- [#21922](https://github.com/unslothai/unsloth/pull/21922) FSDP2, optimizer state offload, routing replay: CPU-rank and default-device follow-ups
- [#21918](https://github.com/unslothai/unsloth/pull/21918) Studio: Windows path hints, a notice when a model pick replaces edited Train values, clearer load logs
- [#21908](https://github.com/unslothai/unsloth/pull/21908) Ulysses DeepSeek-V3.2: run indexer-selected attention through the zoo sparse kernels
- [#21919](https://github.com/unslothai/unsloth/pull/21919) Studio: Mac low_vram / cpu_offload sd.cpp loads encode the prompt on Metal for FLUX.2 klein and Qwen-Image 2.1
- [#21917](https://github.com/unslothai/unsloth/pull/21917) Studio tests: mtime-reader guard allows the export-folder adapter GGUF pick
- [#21895](https://github.com/unslothai/unsloth/pull/21895) bf16 SR: traced CPU AdamW takes torch's route, make_fx replays step the live weight, no bitsandbytes stand-in kernel under functorch
- [#21916](https://github.com/unslothai/unsloth/pull/21916) Studio MLX: refuse LoKr files that would apply only in part on Mac
- [#21884](https://github.com/unslothai/unsloth/pull/21884) Allow Qwen4 MoE fast_inference (vLLM rollouts)
- [#21900](https://github.com/unslothai/unsloth/pull/21900) Tensor parallel: shard packed MXFP4 and NVFP4 bases on scale block boundaries
- [#21906](https://github.com/unslothai/unsloth/pull/21906) Tests: skip the fake-CUDA bnb step test on a +cpu torch wheel
- [#21897](https://github.com/unslothai/unsloth/pull/21897) Muon FSDP2: stochastic rounding on shards, stable expert-stack locals, HSDP replica rule, unchunked state offload
- [#21912](https://github.com/unslothai/unsloth/pull/21912) Studio LTX-2.5: stream each Gemma layer once for a batched encode
- [#21910](https://github.com/unslothai/unsloth/pull/21910) Studio sd.cpp: move the prebuilt pin to udcf9aa9 and use the native Windows arm64 Vulkan bundle
- [#21905](https://github.com/unslothai/unsloth/pull/21905) Studio Chat: list the adapter GGUF of a LoRA Only export in the LoRA Adapter picker
- [#21904](https://github.com/unslothai/unsloth/pull/21904) Tests: TP oracle accepts the fp8 wording of the no-scale refusal
- [#21907](https://github.com/unslothai/unsloth/pull/21907) Studio MLX: apply LoKr adapters to Z-Image on Mac
- [#21903](https://github.com/unslothai/unsloth/pull/21903) Studio Z-Image: load LoRAs saved with fused attention.qkv / attention.out keys
- [#21896](https://github.com/unslothai/unsloth/pull/21896) auto_fit: price bitsandbytes steps per weight and custom bnb kwargs
- [#21902](https://github.com/unslothai/unsloth/pull/21902) AdamW4bit: comment the IS_BF16 constexpr of _round_store_at
- [#21898](https://github.com/unslothai/unsloth/pull/21898) Studio INT8: keep the 16384-row CUTLASS race to idle spells until it would pay for its waits
- [#21886](https://github.com/unslothai/unsloth/pull/21886) Tests: chunked GKD under FSDP2 follows the installed TRL loss layout
- [#21887](https://github.com/unslothai/unsloth/pull/21887) PP: dropped schedules keep their schedule name for the parity probe
- [#21891](https://github.com/unslothai/unsloth/pull/21891) Studio tests: VRAM estimate prices 8-bit optimizers per state
- [#21845](https://github.com/unslothai/unsloth/pull/21845) Add opt-in int8 full finetuning (float8_training = "int8")
- [#21881](https://github.com/unslothai/unsloth/pull/21881) Tests: bf16 SR default-device cases no longer leave a DeviceContext mode behind
- [#21890](https://github.com/unslothai/unsloth/pull/21890) FSDP2 chunked lm_head losses: keep the head gathered past the forward, agree across ranks, raise OOM
- [#21867](https://github.com/unslothai/unsloth/pull/21867) MoE autotune on gfx1151: measured shortlist and pretuned tiles, 58% faster cold first step
- [#21894](https://github.com/unslothai/unsloth/pull/21894) Keep torchao low-bit fast steps and the copy ring under chunked optimizer state offload
- [#21888](https://github.com/unslothai/unsloth/pull/21888) FSDP2: reset the int8 decision of replicated GGUF layers that change device, refusals included
- [#21893](https://github.com/unslothai/unsloth/pull/21893) Drop FSDP2 / TP local param views when the forward does not return
- [#21889](https://github.com/unslothai/unsloth/pull/21889) Inkling 2 flex: mark the mask interface as an eager mask builder
- [#21883](https://github.com/unslothai/unsloth/pull/21883) Tests: TP oracle follows the float8 scale-aware refusal from #21852
- [#21879](https://github.com/unslothai/unsloth/pull/21879) Block compile: stop the graphed decoder block recompiling mid run on a dim marking guard
- [#21877](https://github.com/unslothai/unsloth/pull/21877) Tensor parallel fp8: keep block_size through gathers, refuse unsupported fp8 formats
- [#21865](https://github.com/unslothai/unsloth/pull/21865) Pipeline parallel: fix torch 2.15 crash in GPipe / 1F1B steps (no PipelineStage.fwd_cache)
- [#21866](https://github.com/unslothai/unsloth/pull/21866) FSDP2: restore offloaded GGUF blocks only when gguf_packed is loaded
- [#21876](https://github.com/unslothai/unsloth/pull/21876) AdamW4bit: step float32-state weights in element ranges under optimizer state offload
- [#21870](https://github.com/unslothai/unsloth/pull/21870) DeepSeek-V4.1 fused indexer: gate ROCm with is_rocm_torch, not torch.version.hip
- [#21863](https://github.com/unslothai/unsloth/pull/21863) Studio Wan VAE: warm the cached Winograd kernels right after load on a returning process
- [#21874](https://github.com/unslothai/unsloth/pull/21874) Price bitsandbytes optimizer state per family in the memory planners
- [#21868](https://github.com/unslothai/unsloth/pull/21868) Studio: drop the dead duplicate _RS_REPLAY_ARCHS; skip the Qwen-Image-2.1 processor test without diffusers
- [#21853](https://github.com/unslothai/unsloth/pull/21853) Packed GGUF offload_layers: record the GGUF before the block swap plans its disk tier
- [#21875](https://github.com/unslothai/unsloth/pull/21875) Studio: INT8 precision for full finetuning
- [#21864](https://github.com/unslothai/unsloth/pull/21864) MultiLoRA MoE grouped mode: keep unflagged DeepSeek-V4.1 per adapter, refuse FP8 stacks, late OOM fallback
- [#21862](https://github.com/unslothai/unsloth/pull/21862) bf16 SR: no raw Triton probe or launch under any tracing mode; host scalars stay on the host under a default-device context
- [#21858](https://github.com/unslothai/unsloth/pull/21858) Muon: owner-gather Newton-Schulz for FSDP2 row shards
- [#21856](https://github.com/unslothai/unsloth/pull/21856) FSDP2: same int8 state on every rank for replicated GGUF layers that change device
- [#21837](https://github.com/unslothai/unsloth/pull/21837) FP8 block forward: cuBLASLt 1x128 x 128x128 scaled_mm on Hopper
- [#21861](https://github.com/unslothai/unsloth/pull/21861) Keep the chunked GKD and DPO-family lm_head losses on under accelerate FSDP2
- [#21859](https://github.com/unslothai/unsloth/pull/21859) Studio Chat: attach a LoRA adapter GGUF to a GGUF base from the run settings, with an attached-adapter indicator
- [#21846](https://github.com/unslothai/unsloth/pull/21846) Studio: serve Qwen4 on MLX through oMLX's fused runtime, with MTP drafting
- [#21854](https://github.com/unslothai/unsloth/pull/21854) Read /proc/cpuinfo and the loader source as utf-8 (encoding lints)
- [#21855](https://github.com/unslothai/unsloth/pull/21855) Studio compile cache: key the graph switches read after begin()
- [#21857](https://github.com/unslothai/unsloth/pull/21857) Studio: clear a stale LoRA refusal, keep Export dropdown details visible, floor the LR chart at 0, print the GGUF int8 summary once
- [#21851](https://github.com/unslothai/unsloth/pull/21851) Studio Export: size an adapter export from the run's adapter, not a fixed ~100 MB
- [#21852](https://github.com/unslothai/unsloth/pull/21852) Tensor parallel: shard float8 checkpoint weights on scale block boundaries
- [#21840](https://github.com/unslothai/unsloth/pull/21840) Studio Qwen-Image-2.1 on ROCm: send full queries to the Auto INT8 attention route instead of chunking them below its floor (gfx1151 Windows 1536 px 52% faster, 2048 px 65%)
- [#21569](https://github.com/unslothai/unsloth/pull/21569) Unsloth Studio: offer search_conversation from the first turn so a context trim doesn't re-read the whole prompt
- [#21848](https://github.com/unslothai/unsloth/pull/21848) MultiLoRA MoE: run own-gate experts (DeepSeek-V4.1, Step 3.7) in grouped mode
- [#21847](https://github.com/unslothai/unsloth/pull/21847) Comment the DeepSeek-V4.1 indexer kernel constexprs; gate the SR reduce kernel test on real CUDA
- [#21849](https://github.com/unslothai/unsloth/pull/21849) Pipeline parallel: free sent stage outputs and stale receive buffers
- [#21850](https://github.com/unslothai/unsloth/pull/21850) Studio sd.cpp: decode the offload VAE on Apple Metal when host RAM holds it
- [#21844](https://github.com/unslothai/unsloth/pull/21844) Studio video batching: key batches on the resolved frames and fps so equivalent clips batch together
- [#21565](https://github.com/unslothai/unsloth/pull/21565) Unsloth Studio: respawn a Windows HIP graphs crash with graphs off before dropping MTP
- [#21362](https://github.com/unslothai/unsloth/pull/21362) fix(studio): keep Qwen4 MoE MLX layout checks off the MTP head
- [#19776](https://github.com/unslothai/unsloth/pull/19776) Studio: count a Windows APU's BIOS carve-out in its usable GPU memory
- [#21843](https://github.com/unslothai/unsloth/pull/21843) DSV4.1 indexer kernel: stop specializing ratio, chunk offset and batch strides
- [#21842](https://github.com/unslothai/unsloth/pull/21842) FSDP2: restore offloaded replicated GGUF blocks straight to the shard device
- [#21839](https://github.com/unslothai/unsloth/pull/21839) Muon 8-bit: LoRA-sized weights keep full momentum and the CUDA graph step
- [#21826](https://github.com/unslothai/unsloth/pull/21826) Studio INT8 CUTLASS race: no give-and-restart for requests of 4 images; the 16384-row point races in idle spells or one whole shape per render
- [#21834](https://github.com/unslothai/unsloth/pull/21834) Freeze the import heap while from_pretrained runs (-15 to -20% fast_inference load time)
- [#21838](https://github.com/unslothai/unsloth/pull/21838) NVFP4 fused quant guard tests: skip torchao fake-CUDA cases on CPU-only torch
- [#21833](https://github.com/unslothai/unsloth/pull/21833) bf16 SR: a default-device context is not tracing; one-kernel bitsandbytes step declines under dispatch modes
- [#21836](https://github.com/unslothai/unsloth/pull/21836) CPU Muon: bf16 Newton-Schulz opt-in only on CPUs with native bf16 matmul
- [#21802](https://github.com/unslothai/unsloth/pull/21802) Studio: default Linux RDNA 4 cards with 24 GB or more to the Vulkan llama.cpp prebuilt
- [#21829](https://github.com/unslothai/unsloth/pull/21829) Muon CPU bf16 test: bit-exact stack vs single only where the CPU float32 kernels agree
- [#21538](https://github.com/unslothai/unsloth/pull/21538) Unsloth Studio: respawn an MTP llama-server stopped from outside as planned, and keep its context and slots on the crash reload
- [#21733](https://github.com/unslothai/unsloth/pull/21733) Studio: price a dense model's in-file MTP head at what the GPU allocates
- [#21792](https://github.com/unslothai/unsloth/pull/21792) Fused DoRA / NVFP4 kernels: request fp fusion, comment constexprs, gate GPU tests on real CUDA
- [#21831](https://github.com/unslothai/unsloth/pull/21831) CPU DoRA: keep plain Linear weights traceable, share norm cache invalidation, honor the switch before loading
- [#21824](https://github.com/unslothai/unsloth/pull/21824) Studio: warm the MoE expert cache with one prompt before a load is reported ready
- [#21830](https://github.com/unslothai/unsloth/pull/21830) Tests: expect the rank inventory in the Inkling 2 expert parallel resume test
- [#21749](https://github.com/unslothai/unsloth/pull/21749) Studio: download a switched Engram table through the download manager and show its progress
- [#21819](https://github.com/unslothai/unsloth/pull/21819) Studio: give every spilled MoE the expert cache that Qwen4 and gemma-4 get
- [#21832](https://github.com/unslothai/unsloth/pull/21832) FSDP2: clear host-RAM offload state of replicated packed GGUF blocks
- [#21795](https://github.com/unslothai/unsloth/pull/21795) Repair two checks red on main: fp8 down_proj saved layout, sd-cli abort core
- [#21828](https://github.com/unslothai/unsloth/pull/21828) Studio Wan VAE Winograd: race 1-frame depths on paired-frame cards and race a host-parked VAE on the execution device
- [#21815](https://github.com/unslothai/unsloth/pull/21815) Tests: read checked-in files as utf-8 in the core option wiring and Winograd tests
- [#21825](https://github.com/unslothai/unsloth/pull/21825) DeepSeek-V4.1: fused indexer score, no per-head fp32 intermediate under compile
- [#21818](https://github.com/unslothai/unsloth/pull/21818) Backend CI isolation guard: record the resident-compile poll deadlines as benign
- [#21806](https://github.com/unslothai/unsloth/pull/21806) Muon half-Gram DDP: dead weakref proxies, fp32 groups over the graph cap, weights first stepped later
- [#21803](https://github.com/unslothai/unsloth/pull/21803) Studio Wan video: same seed, same clip regardless of cache state
- [#21821](https://github.com/unslothai/unsloth/pull/21821) Studio video: load Wan2.2 A14B on two cards when the text encoder is parked on the second card
- [#21811](https://github.com/unslothai/unsloth/pull/21811) NVFP4: fake and traced guard for the backward and the fused quantizer, fake ordinals, bias, strided quantizer inputs
- [#21822](https://github.com/unslothai/unsloth/pull/21822) CPU backend: DoRA takes the factored row norm (2.5x faster CPU DoRA step)
- [#21823](https://github.com/unslothai/unsloth/pull/21823) AsyncGRPO tools: accept unsloth/Qwen3 chat templates in the rollout worker
- [#21820](https://github.com/unslothai/unsloth/pull/21820) bf16 SR: probe the kernel only on CUDA and outside tracing; SR reduce kernel no longer recompiles on the step seed
- [#21759](https://github.com/unslothai/unsloth/pull/21759) Studio: Qwen4 context-first Auto, and the spilled ubatch raise follows the expert cache room
- [#21816](https://github.com/unslothai/unsloth/pull/21816) GGUF int8 LoRA base: free kept codes on a FlashAttention FastModel OOM and under outer wrappers, keep the OOM redo eager
- [#21817](https://github.com/unslothai/unsloth/pull/21817) Studio: GGUF int8 base tooltip follows the host RAM move of the GGUF weights
- [#21736](https://github.com/unslothai/unsloth/pull/21736) Studio: spill-aware context ceiling for hand-set MoE contexts, and no 8192 stand-in in the Auto context editor
- [#21807](https://github.com/unslothai/unsloth/pull/21807) GRPO tool loop: keep the rank sync for wrapped or commented sync_processes
- [#21813](https://github.com/unslothai/unsloth/pull/21813) vLLM merged sync: leave quantized split MoE async refits to TRL, skip frozen split experts on the colocate path
- [#21810](https://github.com/unslothai/unsloth/pull/21810) sm120 GeForce follows bitsandbytes' fused-or-dequantize choice; down_proj out for narrow MLPs
- [#21805](https://github.com/unslothai/unsloth/pull/21805) NVFP4 fused dequant: set the scale sign as a bit; fused DoRA honors UNSLOTH_DORA_FACTORED_NORM=0
- [#21788](https://github.com/unslothai/unsloth/pull/21788) Studio diffusion LoRA: keep the T4 fp16 path eager on Windows without Triton or MSVC
- [#21785](https://github.com/unslothai/unsloth/pull/21785) Skip NVFP4 fake-CUDA op tests only on a CPU-only torch build
- [#21808](https://github.com/unslothai/unsloth/pull/21808) Generic decode graphs: skip the end unrotate when the ring never wrote
- [#21791](https://github.com/unslothai/unsloth/pull/21791) AsyncGRPO: opt-in prefix cache reuse across weight syncs
- [#21794](https://github.com/unslothai/unsloth/pull/21794) Muon: CPU bf16 NS opt-in respects explicit ns_dtype and is thread safe
- [#21804](https://github.com/unslothai/unsloth/pull/21804) Studio MiniMax-H3 bf16: keep the denoiser resident on 80 GB cards (A100-80 2.1x per clip)
- [#21782](https://github.com/unslothai/unsloth/pull/21782) FSDP2 reduce transport: opt-in stochastic rounding for float32-accumulated gradients
- [#21793](https://github.com/unslothai/unsloth/pull/21793) Studio video: record the flow shift the scheduler actually ran with
- [#21800](https://github.com/unslothai/unsloth/pull/21800) bf16 stochastic rounding: one sqrt per element in the subnormal-safe helpers, and the same guard for 4-bit AdamW
- [#21797](https://github.com/unslothai/unsloth/pull/21797) Studio H3-Image on Windows ROCm: refuse before downloading the hosted int8 file when torchao cannot run
- [#21798](https://github.com/unslothai/unsloth/pull/21798) Studio idle batch race: skip a size whose step ran under another render's stronger compile stance
- [#21789](https://github.com/unslothai/unsloth/pull/21789) Block compile: MoE warmup reads expert LoRA from the PEFT wrapper; repoint hooked Linear4bit and earlier-hooked inner forwards
- [#21799](https://github.com/unslothai/unsloth/pull/21799) Studio H3 video demote: clear stale compile marks and the resident memory reason
- [#21796](https://github.com/unslothai/unsloth/pull/21796) GGUF int8 offload: recover from restore OOMs, keep host-RAM blocks placed across moves, exports and re-plans
- [#21786](https://github.com/unslothai/unsloth/pull/21786) GGUF int8 LoRA base: free kept codes on every generate OOM, drop codes prepared before FSDP2 sharding, unwrap DDP / PPO roots
- [#21778](https://github.com/unslothai/unsloth/pull/21778) Studio VAE Winograd: detect ROCm with is_rocm_torch so AMD SDK wheels stay off the CUDA kernel
- [#21787](https://github.com/unslothai/unsloth/pull/21787) Studio Wan VAE Winograd race: price-true race input, capture-safe idle job, release the VAE
- [#21779](https://github.com/unslothai/unsloth/pull/21779) Studio LTX-2.5: batch 4 concurrent clips on resident compiled loads after an idle-time compile (1.25-1.60x clips/min)
- [#20522](https://github.com/unslothai/unsloth/pull/20522) Bump cross-spawn from 7.0.6 to 7.1.2 in /docker/jupyter/unsloth_labext in the npm_and_yarn group across 1 directory
- [#21780](https://github.com/unslothai/unsloth/pull/21780) vLLM merged sync: split fused experts unless the vLLM loader is known to take them, skip frozen split experts, leave quantized async refits to TRL
- [#21774](https://github.com/unslothai/unsloth/pull/21774) Studio frontend: bump cross-spawn to 7.1.2 in the lockfile
- [#21783](https://github.com/unslothai/unsloth/pull/21783) Studio: show Core's kept-layer checkpointing decision on the training status line
- [#21762](https://github.com/unslothai/unsloth/pull/21762) NVFP4 QAT: one-pass backward dequantize and one-read per-tensor amax (21% faster LoRA step)
- [#21720](https://github.com/unslothai/unsloth/pull/21720) Studio: step the KV cache to q8_0 before shrinking context, and keep a 32K per-slot floor for reasoning models
- [#21740](https://github.com/unslothai/unsloth/pull/21740) bf16 stochastic rounding: subnormal-safe sqrt in the one-pass kernels (full FT NaN on gfx1151)
- [#21722](https://github.com/unslothai/unsloth/pull/21722) Generic decode graphs: write a full sliding window as a ring buffer
- [#21765](https://github.com/unslothai/unsloth/pull/21765) bitsandbytes fused 4-bit decode on GeForce sm_120 up to 8 rows (RTX 5090: +6.6% at batch 8)
- [#21751](https://github.com/unslothai/unsloth/pull/21751) Studio: pin a spilled MoE on Windows CUDA when its host side fits the available RAM with headroom
- [#21781](https://github.com/unslothai/unsloth/pull/21781) GRPO tools: skip the post-tool budget cap on Unsloth's tensor parallel engine
- [#21766](https://github.com/unslothai/unsloth/pull/21766) Studio: keep ROCm off the pin-for-cache and mapped expert cache plans when torch is absent
- [#21777](https://github.com/unslothai/unsloth/pull/21777) Studio diffusion LoRA training: compile FLUX.2 klein on the T4 fp16 path (1.24x per step)
- [#21729](https://github.com/unslothai/unsloth/pull/21729) Muon half-Gram: DDP replicas agree once and keep the kernel
- [#21755](https://github.com/unslothai/unsloth/pull/21755) Tests: stub the Inkling 2 default-load helpers in the precision conflicts loader fixture
- [#21772](https://github.com/unslothai/unsloth/pull/21772) Fused DoRA in the LoRA kernels: about 2x faster eager DoRA steps at PEFT precision
- [#21776](https://github.com/unslothai/unsloth/pull/21776) Studio sd.cpp on Apple Silicon: retry H3 video and Cosmos3 restyle with the text encoder on CPU after a Metal unsupported-op abort, keep Intel Macs on CPU
- [#21773](https://github.com/unslothai/unsloth/pull/21773) Muon: CPU bf16 Newton-Schulz opt-in keeps float32 tensors with bf16 matmuls
- [#21760](https://github.com/unslothai/unsloth/pull/21760) Tests: trigger the S3 audio cancel on the sixth download so its bound holds under any scheduling
- [#21746](https://github.com/unslothai/unsloth/pull/21746) NVFP4 QAT: one-pass Triton quantizer, 1.74x faster Qwen3-1.7B step on RTX 5090
- [#21747](https://github.com/unslothai/unsloth/pull/21747) Fold the LoRA autocast availability check while tracing so compiled LoRA works on torch 2.10
- [#21771](https://github.com/unslothai/unsloth/pull/21771) NVFP4: fake and traced calls of nvfp4_linear take torch ops before any raw launch
- [#21767](https://github.com/unslothai/unsloth/pull/21767) Studio backend CI: run the INT8 CUTLASS race timing tests serially
- [#21723](https://github.com/unslothai/unsloth/pull/21723) GGUF int8 LoRA base: packed GGUF blocks to host RAM while the int8 codes serve training (-29% peak VRAM on Qwen3-4B Q4_K_M)
- [#21761](https://github.com/unslothai/unsloth/pull/21761) Block compile: MoE warmup only where Triton MoE runs, at the expert LoRA cast dtype; repoint accelerate hooks inside blocks
- [#21770](https://github.com/unslothai/unsloth/pull/21770) Studio Wan / Cosmos3 VAE decode on CUDA: spatial Winograd F(4x4, 3x3) Triton conv3d for the residual convs, raced per card (1.24-2.2x decode)

#### 🐛 New Issues
- [#21790](https://github.com/unslothai/unsloth/issues/21790) Urgent bug following a llama.cpp update `feature request` `bug` 💬8
- [#21841](https://github.com/unslothai/unsloth/issues/21841) [Feature] Implement Project-Scoped Skill and Tool Management `feature request` 💬3
- [#21920](https://github.com/unslothai/unsloth/issues/21920) [Bug] `search conversation` tool unavailable unless the UI "Tools" option is enabled `feature request` `bug` 💬1
- [#21827](https://github.com/unslothai/unsloth/issues/21827) [Feature] Enhanced Project Instructions: File Support and Variable Interpolation `feature request` 💬1
- [#21947](https://github.com/unslothai/unsloth/issues/21947) [Bug] Studio fine-tuning queue starts cancelled head job solo when batched start falls back
- [#21946](https://github.com/unslothai/unsloth/issues/21946) Unsloth Desktop's UI VRAM usage
- [#21945](https://github.com/unslothai/unsloth/issues/21945) [Bug] Windows/CUDA: llama.cpp b13029-mix shows "GPU detected but cannot be used"; b12966-mix works `feature request` `bug`
- [#21932](https://github.com/unslothai/unsloth/issues/21932) Unsloth MCP is listed on MCP ServerList
- [#21915](https://github.com/unslothai/unsloth/issues/21915) [Feature] Allow to move models between custom folders `feature request`
- [#21835](https://github.com/unslothai/unsloth/issues/21835) [Bug] Significantly degraded performance on newer version(s) in Qwen3.8 27B with llama.cpp `feature request` `bug`
- [#21892](https://github.com/unslothai/unsloth/issues/21892) [Bug] Intermittent DNS Error on web search `feature request` `bug`
- [#21869](https://github.com/unslothai/unsloth/issues/21869) [Bug] `fast_lora`: `apply_lora_qkv` overwrites shared `hidden_states` in parallel blocks (`FalconH1`), 2D `[N, D]` inputs fail in backward, and 3D slices fail `.view()` `feature request` `bug`
- [#21814](https://github.com/unslothai/unsloth/issues/21814) [Bug] Model Images Refraining From Displaying `feature request` `bug`
- [#21860](https://github.com/unslothai/unsloth/issues/21860) [Feature] Unload model while it spawns a bench, external agents, ai video tools and other vram intensive processes. `feature request`
- [#21812](https://github.com/unslothai/unsloth/issues/21812) qwen4 running only uses 3 of 6 Tesla V100(16G) GPUs
- [#21809](https://github.com/unslothai/unsloth/issues/21809) 6 v100 GPU (16g) only use 3 cards `feature request` `bug`
- [#21801](https://github.com/unslothai/unsloth/issues/21801) Unsloth Studio server repeatedly becomes unresponsive during terminal tool calls
- [#21784](https://github.com/unslothai/unsloth/issues/21784) You're optimizing for the minority case — the desktop app's cache defaults are losing your power users
- [#21775](https://github.com/unslothai/unsloth/issues/21775) [Feature] Implement Meta's Pixel Seal Watermarking Technology in Image and Video Gen `feature request`

#### 🔒 Closed Issues
- [#21711](https://github.com/unslothai/unsloth/issues/21711) [Bug] Qwen4 won't load / sits on "Finding a GPU layer split that fits in memory"
- [#21521](https://github.com/unslothai/unsloth/issues/21521) [Bug] `{{$time}}` in the system prompt forces a full prompt re-process on every message
- [#21316](https://github.com/unslothai/unsloth/issues/21316) [Bug] Studio read_skill returns the wrong file when a resource name starts with a space

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,232 · **Open issues:** 454 · **Last push:** 23h ago

On December 7, 2026, there were no new releases for AIBrix. However, a significant feature was merged with PR #3731, which adds support for async video autoscaling in vLLM-Omni, enhancing scalability for video processing tasks. Several new issues were reported, with the most critical being issue #3765, which highlights a bug in the metadata service's RBAC configuration, causing failures in every Kubernetes Job batch due to missing permissions. Additionally, issues related to the InfiniStore annotation (issue #3768) and corrupt gateway responses during traceparent sharing (issue #3762) were raised, indicating potential areas of concern for system stability and performance.

#### ✅ Merged PRs
- [#3731](https://github.com/vllm-project/aibrix/pull/3731) [Feat] Support vLLM-Omni async video autoscaling

#### 🐛 New Issues
- [#3768](https://github.com/vllm-project/aibrix/issues/3768) [Bug] InfiniStore `hint-gid-index` annotation value 0 is silently replaced with 7 `kind/bug` `area/kv-cache` `bug` `triage` 💬3
- [#3765](https://github.com/vllm-project/aibrix/issues/3765) [Bug] Metadata service RBAC lacks `jobs/status`, so every Kubernetes-Job batch fails `kind/bug` `area/batch` 💬3
- [#3762](https://github.com/vllm-project/aibrix/issues/3762) [Bug] Requests sharing a traceparent corrupt each other's gateway response buffers (follow-up to #3586) `kind/bug` `area/gateway` 💬3
- [#3752](https://github.com/vllm-project/aibrix/issues/3752) [RFC]: Avoid per-scorer heap churn in score normalization and multi-strategy ranking `area/gateway` `triage/accepted` `kind/feature` 💬2
- [#3764](https://github.com/vllm-project/aibrix/issues/3764) [Bug] Every async POST /v1/videos returns 503 in standalone (local) mode, because static workers have no pod UID `kind/bug` `area/gateway` 💬2
- [#3754](https://github.com/vllm-project/aibrix/issues/3754) [Batch] Scalability issues when running 50k-request batch jobs `area/gateway` `kind/misc` `area/runtime` `area/batch` 💬1

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,648 · **Open issues:** 729 · **Last push:** <1h ago

On December 7, 2026, there were no new releases for Semantic Router, but several notable bug fixes were merged, including a correction to ensure that the dashboard listens on the chart's target port and enhancements to preserve Matryoshka loss weight assignments during schedule sorting. Additionally, a significant fix addressed an issue that caused the listener's API prefix to mount only on the respective listener in Engine mode. Among the new issues reported, a major bug (#8196) was raised regarding fallback and shadow sends losing tool namespaces in history, indicating potential concerns about tracking and managing tool interactions. Overall, the day was routine maintenance, but the ongoing discussions surrounding these issues highlight important considerations for future updates.

#### ✅ Merged PRs
- [#7914](https://github.com/vllm-project/semantic-router/pull/7914) [Bug] Dashboard: listen on the chart's target port
- [#8142](https://github.com/vllm-project/semantic-router/pull/8142) [Bug] Preserve Matryoshka loss weight assignments when sorting schedules
- [#7879](https://github.com/vllm-project/semantic-router/pull/7879) [Bug] Read the error LM Studio sends as a string
- [#7825](https://github.com/vllm-project/semantic-router/pull/7825) [Bug] Mount a listener's API prefix only on that listener in Engine mode
- [#8038](https://github.com/vllm-project/semantic-router/pull/8038) [Bug] Protection release: accept only true/1, keep refusals out of the lossy metric, reject authz header collisions

#### 🐛 New Issues
- [#8196](https://github.com/vllm-project/semantic-router/issues/8196) [Bug] Fallback and shadow sends lose Responses tool namespaces in history `bug` `accepted` `wg/agentic-context` 💬4
- [#8204](https://github.com/vllm-project/semantic-router/issues/8204) [Bug] Branch-image agent-task validation ignores configured overall success-rate threshold `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬3
- [#8202](https://github.com/vllm-project/semantic-router/issues/8202) [Bug] Live benchmarks miss supported cached-token usage fields `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬3
- [#8198](https://github.com/vllm-project/semantic-router/issues/8198) [Bug] Handle empty comparisons in reasoning mode canonical patch generation `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬3
- [#8214](https://github.com/vllm-project/semantic-router/issues/8214) [Bug] Preserve all text blocks in Llama Stack search hits `accepted` `in-progress` `wg/agentic-context` 💬3
- [#8207](https://github.com/vllm-project/semantic-router/issues/8207) [Bug] An idle run can retain its spend after overlapping reservations settle `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#8205](https://github.com/vllm-project/semantic-router/issues/8205) [Bug] Re-encoding a buffered Chat reply replaces each alternative's finish_reason with choice 0's `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#8219](https://github.com/vllm-project/semantic-router/issues/8219) [Bug] Model runtime: a forward runs to the end after its deadline_ms passes or its client leaves `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8218](https://github.com/vllm-project/semantic-router/issues/8218) [Bug] System One fallbacks: every attempt on a local model_runtime worker ends after 1 s, whatever the rule's timeout_ms `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8228](https://github.com/vllm-project/semantic-router/issues/8228) [Bug] TestConfigWrittenAsTheServerReportsServingIsReloaded fails on macOS `bug` `needs-acceptance` `wg/developer-experience-ecosystem` 💬1
- [#8173](https://github.com/vllm-project/semantic-router/issues/8173) [Bug] A source install of main runs the v0.5.0 release images `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#8197](https://github.com/vllm-project/semantic-router/issues/8197) [Bug] Router Replay keeps Anthropic server tool output when tool results are not captured `bug` `accepted` `wg/agentic-context` 💬2
- [#8195](https://github.com/vllm-project/semantic-router/issues/8195) [Bug] The tools plugin can send an Anthropic backend tool history with no tools `bug` `accepted` `wg/agentic-context` 💬2
- [#8172](https://github.com/vllm-project/semantic-router/issues/8172) [Bug] Stale Base reads FRESH when main changes a package the PR imports `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8180](https://github.com/vllm-project/semantic-router/issues/8180) [Bug] Register original MMLU benchmark to the correct dataset implementation `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8227](https://github.com/vllm-project/semantic-router/issues/8227) [Bug] Milvus Router Memory loses concurrent updates across replicas `needs-acceptance` `wg/agentic-context`
- [#8226](https://github.com/vllm-project/semantic-router/issues/8226) [Feature] Record the routed model per turn for Codex on System Duo `needs-acceptance` `wg/developer-experience-ecosystem`
- [#8225](https://github.com/vllm-project/semantic-router/issues/8225) [Feature] Document System Duo's 8-image-per-prompt limit `needs-acceptance` `wg/developer-experience-ecosystem`

#### 🔒 Closed Issues
- [#8141](https://github.com/vllm-project/semantic-router/issues/8141) [Bug] Preserve Matryoshka loss weight assignments when sorting schedules
- [#5494](https://github.com/vllm-project/semantic-router/issues/5494) [Feature] Load the Vela 3.0 packages in the model runtime
- [#6934](https://github.com/vllm-project/semantic-router/issues/6934) [Bug] A block makes harnesses retry and refuses Claude Code's next prompt
- [#7447](https://github.com/vllm-project/semantic-router/issues/7447) [Bug] Engine mode checks a listener's API grant against the provider path, and API prefixes leak across listeners
- [#5894](https://github.com/vllm-project/semantic-router/issues/5894) [Bug] Protection release: header values, identity header collisions, lossy metric, Replay and CLI deltas
- [#8143](https://github.com/vllm-project/semantic-router/issues/8143) [Bug] SciQ benchmarks put every correct answer at option D
- [#4834](https://github.com/vllm-project/semantic-router/issues/4834) [Feature] Serve jev-index open decision models via external model families
- [#8173](https://github.com/vllm-project/semantic-router/issues/8173) [Bug] A source install of main runs the v0.5.0 release images
- [#7705](https://github.com/vllm-project/semantic-router/issues/7705) [Bug] A non-default Helm targetPort leaves the stock Dashboard unready
- [#7711](https://github.com/vllm-project/semantic-router/issues/7711) [Bug] Kubernetes `vllm-sr serve` overrides the Router image pull policy with `Always`
- [#8063](https://github.com/vllm-project/semantic-router/issues/8063) [Research] Measure jailbreak classifier decision stability across input transformations
- [#8062](https://github.com/vllm-project/semantic-router/issues/8062) [Research] Verify preprocessing and tokenizer parity for the jailbreak classifier

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*