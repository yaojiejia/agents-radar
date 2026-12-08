# 📡 AI Ecosystem Digest — 2026-12-08

> Generated 2026-12-08 08:01 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 158,469 | 26 | 0 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 137,597 | 27 | 1 | 49 | 8 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,760 | 0 | 0 | 2 | 2 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,524 | 12 | 6 | 0 | 4 |
| [OpenCode](https://github.com/anomalyco/opencode) | 231,718 | 28 | 19 | 18 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,199 | 25 | 15 | 11 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,839 | 335 | 209 | 198 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 269,116 | 26 | 5 | 4 | 0 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,454 | 46 | 45 | 44 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,559 | 43 | 24 | 24 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 138,119 | 26 | 20 | 30 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 189,556 | 8 | 5 | 14 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,709 | 21 | 36 | 67 | 2 |
| [Unsloth](https://github.com/unslothai/unsloth) | 82,272 | 21 | 19 | 176 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,235 | 8 | 4 | 9 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,653 | 21 | 13 | 4 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions, including [rust-v0.176.0-alpha.39](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.39).
- **Gemini CLI** launched the [v0.73.0-nightly.20261208.g1de1add13](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261208.g1de1add13) release, marking its latest update.
- A significant issue on **Qwen Code**, [#19398](https://github.com/QwenLM/qwen-code/issues/19398), concerning a main CI failure, garnered substantial attention with 19 comments.
- The **OpenClaw** project addressed a critical bug in [#215021](https://github.com/openclaw/openclaw/issues/215021) related to request handling after a fresh-state Gateway startup, which received 5 comments.
- **GitHub Copilot CLI** faced requests to restore the classic transcript in a new issue [#5699](https://github.com/github/copilot-cli/issues/5699), highlighting user dissatisfaction with recent changes.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 158,469 · **Open issues:** 14,366 · **Last push:** 3h ago

On December 8, 2026, Claude Code released version v2.1.339, which introduced Haiku 5.5 to the `/model` on Bedrock, Vertex, and Foundry, along with a prompt that appears in the terminal before continuing a conversation on a different account or organization, offering options to exit, change login, or continue in a copy. Additionally, a "don't ask again" option was added to the account ownership dialog, enhancing user experience. No pull requests were merged during this period, but several new issues surfaced, notably #115049 regarding limits being refused despite availability and #114835, highlighting a bug where usage did not reset after a "full reset" was performed. These concerns may influence the focus of future updates as users seek solutions to these persistent problems.

#### 🚀 New Releases
- [v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339) v2.1.339

#### 🐛 New Issues
- [#115049](https://github.com/anthropics/claude-code/issues/115049) I still have limits left and it is refusing to work! `bug` `area:cost` `area:model` 💬2
- [#114835](https://github.com/anthropics/claude-code/issues/114835) [BUG] claude.ai: "Full reset" consumed but usage not restored (stays at 98%) `invalid` 💬2
- [#115063](https://github.com/anthropics/claude-code/issues/115063) [Desktop] New sessions inherit a manually set title from a previous session; auto-title never replaces it `bug` `has repro` `platform:windows` `area:desktop` 💬1
- [#115064](https://github.com/anthropics/claude-code/issues/115064) [Feature Request] Add opt-in setting for auto-merging PRs after checks pass in background jobs `enhancement` `platform:macos` `area:agents` `area:permissions` 💬1
- [#115019](https://github.com/anthropics/claude-code/issues/115019) [Bug] Benign CPU usage query incorrectly triggers safeguard `bug` `platform:windows` `area:model` 💬1
- [#115081](https://github.com/anthropics/claude-code/issues/115081) Schedules not running. `bug` `needs-info` `area:routines`
- [#115080](https://github.com/anthropics/claude-code/issues/115080) [FEATURE] Add VS Code setting to hide the Compact button or require confirmation `enhancement` `platform:vscode` `area:vscode`
- [#115079](https://github.com/anthropics/claude-code/issues/115079) [BUG] Desktop app usage stats do not include tokens from VS Code extension sessions `bug` `platform:windows` `area:cost` `platform:vscode`
- [#115078](https://github.com/anthropics/claude-code/issues/115078) [BUG] `bug` `platform:macos` `area:model` `regression`
- [#115077](https://github.com/anthropics/claude-code/issues/115077) [Bug] ArtifactData replaced by mcp__claude-artifacts__db_write denied in dontAsk mode for --bg sessions `bug` `platform:macos` `regression` `area:permissions`
- [#115076](https://github.com/anthropics/claude-code/issues/115076) Repo guidance and rules consistently ignored, not dependably factored into decisions or code `bug` `area:model` `memory`
- [#115075](https://github.com/anthropics/claude-code/issues/115075) [GitHub integration] Unable to access private repositories despite successful GitHub App installation `question` `area:mcp` `platform:web` `github-integration`
- [#115074](https://github.com/anthropics/claude-code/issues/115074) [Feature] VS Code: show an "active/running" indicator for sessions in the session list `enhancement` `area:ide` `platform:vscode`
- [#115073](https://github.com/anthropics/claude-code/issues/115073) 코디네이트 권한 연동 문제 `bug` `area:permissions` `area:chrome`
- [#115072](https://github.com/anthropics/claude-code/issues/115072) [FEATURE] Mid-run human-input primitive for dynamic workflows `enhancement` `area:agents`
- [#115071](https://github.com/anthropics/claude-code/issues/115071) [BUG] /bg changes the session UUID, and resuming the original UUID can create multiple background jobs `bug`
- [#115070](https://github.com/anthropics/claude-code/issues/115070) [Feature Request] Configurable columns and sorting/filtering for claude agents list view `enhancement` `platform:macos` `area:agent-view`
- [#115069](https://github.com/anthropics/claude-code/issues/115069) [Bug] Weekly usage jumped from ~27% to ~62% overnight while idle `bug` `platform:macos` `area:cost`
- [#115068](https://github.com/anthropics/claude-code/issues/115068) [Bug] Opening LinkedIn in browser pane loops Windows passkey prompt and freezes app `bug` `platform:windows` `area:desktop`
- [#115067](https://github.com/anthropics/claude-code/issues/115067) 以前的可以选择文本后直接回复，现在必须要复制粘贴 `bug` `regression`
- [#115066](https://github.com/anthropics/claude-code/issues/115066) It's been a very bad experience with Claude, money is wasted, putting up Claude… `invalid`
- [#115065](https://github.com/anthropics/claude-code/issues/115065) i have no free reset for my subscription? before i have 3 `question` `area:cost`
- [#115062](https://github.com/anthropics/claude-code/issues/115062) [BUG] In-app browser blocks same-origin subresources on plain HTTP corporate intranet domains with custom TLDs `bug` `platform:linux` `area:networking` `area:desktop`
- [#115061](https://github.com/anthropics/claude-code/issues/115061) Bug Report: Unclear issue, no details provided (user asked "who's responsible?") `bug` `platform:linux` `needs-info`
- [#115060](https://github.com/anthropics/claude-code/issues/115060) [BUG] Mid-turn messages already received by the model are still rendered as queued (terminal + Remote Control) `bug` `platform:macos` `area:tui`
- [#115059](https://github.com/anthropics/claude-code/issues/115059) [BUG] Cloud scheduled tasks in a Project fail instantly, no session created `bug` `platform:macos` `platform:web` `area:routines`

### OpenAI Codex (`openai/codex`)

**Stars:** 137,597 · **Open issues:** 29,786 · **Last push:** <1h ago

On December 8, 2026, the OpenAI Codex ecosystem saw the release of multiple new versions of Rust, including 0.176.0-alpha.39 and its predecessors down to 0.176.0-alpha.32, which brought incremental updates. Significant merged pull requests included support for Enterprise consumption plans, the addition of loopback HTTP for the gateway base URL, and enhancements to the TUI by streamlining Dot replies. Notably, a new issue was reported regarding various capacity errors with Codex on macOS and Windows, where users encounter a "Selected model is at capacity" message, affecting their ability to make requests. Other ongoing issues, such as the recurring cybersecurity warning on macOS, also highlight areas that need urgent attention.

#### 🚀 New Releases
- [rust-v0.176.0-alpha.39](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.39) 0.176.0-alpha.39
- [rust-v0.176.0-alpha.38](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.38) 0.176.0-alpha.38
- [rust-v0.176.0-alpha.37](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.37) 0.176.0-alpha.37
- [rust-v0.176.0-alpha.36](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.36) 0.176.0-alpha.36
- [rust-v0.176.0-alpha.35](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.35) 0.176.0-alpha.35
- [rust-v0.176.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.34) 0.176.0-alpha.34
- [rust-v0.176.0-alpha.33](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.33) 0.176.0-alpha.33
- [rust-v0.176.0-alpha.32](https://github.com/openai/codex/releases/tag/rust-v0.176.0-alpha.32) 0.176.0-alpha.32

#### ✅ Merged PRs
- [#66343](https://github.com/openai/codex/pull/66343) Render live Dot messages immediately and show inline progress
- [#66340](https://github.com/openai/codex/pull/66340) Support Enterprise consumption plans in Codex
- [#66328](https://github.com/openai/codex/pull/66328) Allow Cloud CLI connections with local execution requirements
- [#66319](https://github.com/openai/codex/pull/66319) Allow loopback HTTP for the gateway base URL
- [#66317](https://github.com/openai/codex/pull/66317) Support launcher-provided MCP named pipes on Windows
- [#66316](https://github.com/openai/codex/pull/66316) Fix exit resume hints for parent-owned sub-agents
- [#66315](https://github.com/openai/codex/pull/66315) Streamline consecutive Dot replies in the TUI
- [#66314](https://github.com/openai/codex/pull/66314) Retain delivered async messages in Guardian review history
- [#66312](https://github.com/openai/codex/pull/66312) Share local plugin manifest loading across marketplace operations
- [#66311](https://github.com/openai/codex/pull/66311) Preserve source paths for image generation inputs
- [#66310](https://github.com/openai/codex/pull/66310) Skip TUI skills refreshes while a Dot room is active
- [#66308](https://github.com/openai/codex/pull/66308) Prepare Guardian to review encrypted MCP tool calls
- [#66300](https://github.com/openai/codex/pull/66300) Stabilize exec-server, network proxy, and TUI tests
- [#66296](https://github.com/openai/codex/pull/66296) Apply required Windows sandbox read permissions before launch
- [#66295](https://github.com/openai/codex/pull/66295) Apply network proxy restrictions to NAT64 destinations
- [#66294](https://github.com/openai/codex/pull/66294) Discover OAuth scopes for configuration server sign-in
- [#66293](https://github.com/openai/codex/pull/66293) Preview local files automatically in the Codex sidebar
- [#66292](https://github.com/openai/codex/pull/66292) Honor Responses Lite and tool mode settings on Vertex AI
- [#66286](https://github.com/openai/codex/pull/66286) Support executor-only hosting for managed network proxies
- [#66285](https://github.com/openai/codex/pull/66285) Fork Guardian v3 conversations for overlapping reviews
- [#66274](https://github.com/openai/codex/pull/66274) Open archived Cloud conversations in read-only mode
- [#66270](https://github.com/openai/codex/pull/66270) Refresh the Dot reaction picker snapshot and simplify feature checks
- [#66269](https://github.com/openai/codex/pull/66269) Remember MCP tool approvals when auto review falls back to the user
- [#66268](https://github.com/openai/codex/pull/66268) Support host-provided registries for plugin script metrics
- [#66267](https://github.com/openai/codex/pull/66267) Preserve tabs and line breaks in file URIs
- [#66263](https://github.com/openai/codex/pull/66263) Make TypeScript SDK declarations independent of the MCP SDK
- [#66257](https://github.com/openai/codex/pull/66257) Let parent agents limit child execution environments
- [#66256](https://github.com/openai/codex/pull/66256) Skip host skill discovery during startup prewarm
- [#66252](https://github.com/openai/codex/pull/66252) Expose localized voice previews in account voice settings
- [#66249](https://github.com/openai/codex/pull/66249) Track access program selections on prediction source turns
- [#66248](https://github.com/openai/codex/pull/66248) Add failure reasons to Guardian shadow worker metrics
- [#66247](https://github.com/openai/codex/pull/66247) Load platform trust roots once per local managed proxy launch
- [#66242](https://github.com/openai/codex/pull/66242) Remove unused imports from app-server sleep tests
- [#66239](https://github.com/openai/codex/pull/66239) Keep TUI callbacks and pending input with their originating views
- [#66238](https://github.com/openai/codex/pull/66238) Shorten Vim mode indicators in the TUI
- [#66237](https://github.com/openai/codex/pull/66237) Skip executor capability discovery for Guardian reviewers
- [#66236](https://github.com/openai/codex/pull/66236) Expose caller-supplied turn IDs in app-server notifications and history
- [#66235](https://github.com/openai/codex/pull/66235) Gracefully stop background terminals on Unix
- [#66234](https://github.com/openai/codex/pull/66234) Preserve Guardian policy templates in scored reviews
- [#66231](https://github.com/openai/codex/pull/66231) Bind permission replies to live requests
- [#66229](https://github.com/openai/codex/pull/66229) Condense command session snapshots into one line
- [#66228](https://github.com/openai/codex/pull/66228) Add Dot conversations to the Codex TUI
- [#66227](https://github.com/openai/codex/pull/66227) Centralize filesystem sandbox read checks
- [#66223](https://github.com/openai/codex/pull/66223) Emit subagent spawn events in `codex exec --json`
- [#66219](https://github.com/openai/codex/pull/66219) Handle Unix output backpressure in `codex exec`
- [#66216](https://github.com/openai/codex/pull/66216) Fix duplicate IDs in exec web search events
- [#66215](https://github.com/openai/codex/pull/66215) Allow rollout compression to retry after interruption
- [#66210](https://github.com/openai/codex/pull/66210) Avoid replaying unchanged scrollback when streamed tables finish
- [#66206](https://github.com/openai/codex/pull/66206) Route user input replies to individual prompts

#### 🐛 New Issues
- [#66251](https://github.com/openai/codex/issues/66251) Pro 500: "Selected model is at capacity" across 3 models with 307–373 s retry delays on Windows `bug` `windows-os` `rate-limits` `CLI` 💬7
- [#66178](https://github.com/openai/codex/issues/66178) Always selected model is at capatity. Please try a dfferent model. `bug` `rate-limits` `app` `Linux` 💬4
- [#66277](https://github.com/openai/codex/issues/66277) Account-specific Codex capacity errors: ChatGPT Web and API work normally, but Codex fails after the first request on macOS and Windows `bug` `rate-limits` `app` `connectivity` 💬3
- [#66342](https://github.com/openai/codex/issues/66342) Windows desktop showed Full Access while the chat reported a different permission state `bug` `model-behavior` `windows-os` `sandbox` 💬2
- [#66279](https://github.com/openai/codex/issues/66279) Python SDK: TurnHandle.run() discards final answer carried by turn/completed summary `bug` `app-server` 💬2
- [#66306](https://github.com/openai/codex/issues/66306) Codex QA environment: Chromium local application navigation blocked by administrator policy `bug` `sandbox` `browser` 💬2
- [#66344](https://github.com/openai/codex/issues/66344) Codex Desktop: insert attachments inline and replace them when editing sent messages `enhancement` `windows-os` `app` 💬1
- [#66341](https://github.com/openai/codex/issues/66341) Possible usage accounting anomaly: Plus 5-hour allowance shows 35% remaining with 4h54m until reset (macOS) `bug` `rate-limits` `app` 💬1
- [#66336](https://github.com/openai/codex/issues/66336) Add an option to hide the Command Center sidebar after selecting a chat `enhancement` `TUI` `CLI` 💬1
- [#66338](https://github.com/openai/codex/issues/66338) [macOS] Missing Codex approval prompt blocks customer-facing work `bug` `app` `session` `automations` 💬1
- [#66337](https://github.com/openai/codex/issues/66337) CLI: Add a setting to enter a selected chat with the Command Center sidebar closed `enhancement` `TUI` `CLI` 💬1
- [#66327](https://github.com/openai/codex/issues/66327) [macOS] Cybersecurity warning repeatedly blocks routine Kafka offset code review and follow-ups `bug` `code-review` `app` `safety-check` 💬1
- [#66326](https://github.com/openai/codex/issues/66326) Selected model is at capacity on all models; turns stall ~25 min before failing `bug` `TUI` `rate-limits` `CLI` 💬1
- [#66323](https://github.com/openai/codex/issues/66323) Show per-chat quota and credit usage in the Codex desktop app `enhancement` `rate-limits` `app` 💬1
- [#66322](https://github.com/openai/codex/issues/66322) Selected model is at capacity on every tested model, with server-directed 300-373s waits (129 events, Dec 5-8) `bug` `app` `connectivity` 💬1
- [#66320](https://github.com/openai/codex/issues/66320) Windows desktop showed “Full Access” while the active chat reported different permissions `bug` `windows-os` `sandbox` `app` 💬1
- [#66339](https://github.com/openai/codex/issues/66339) Existing Codex chat titles show as “New chat” in VS Code `bug` `extension` `session`
- [#66335](https://github.com/openai/codex/issues/66335) Use MCP server display titles in Codex Desktop activity summaries `enhancement` `mcp` `app`
- [#66334](https://github.com/openai/codex/issues/66334) Add a Command Center toggle to avoid accidentally interrupting a running task `enhancement` `TUI` `CLI`
- [#66333](https://github.com/openai/codex/issues/66333) core: mid-stream retry re-captures history containing already-persisted partial OutputItemDone items from the failed attempt `bug` `CLI` `custom-model` `connectivity`
- [#66332](https://github.com/openai/codex/issues/66332) Codex opened a PR from a quoted handoff prompt before user review, triggering a paid check `bug` `model-behavior` `CLI`
- [#66331](https://github.com/openai/codex/issues/66331) Codex published an image of the wrong person and cited a failed download when asked to verify it `bug` `model-behavior` `app`
- [#66330](https://github.com/openai/codex/issues/66330) core-plugins: run_git_command_with_timeout drops Child without kill()/wait() on try_wait() error `bug` `CLI` `skills`
- [#66329](https://github.com/openai/codex/issues/66329) Require staging permissions for delegated Codex Desktop turns `enhancement` `windows-os` `sandbox` `app`
- [#66325](https://github.com/openai/codex/issues/66325) Hâhhaa `bug`
- [#66324](https://github.com/openai/codex/issues/66324) Linux desktop Codex command tool cannot enter an existing schroot with unrestricted filesystem access `bug` `sandbox` `tool-calls` `app`
- [#66321](https://github.com/openai/codex/issues/66321) Add a configurable minimum duration for chat-turn completion notifications in Codex Desktop `enhancement` `app`

#### 🔒 Closed Issues
- [#66336](https://github.com/openai/codex/issues/66336) Add an option to hide the Command Center sidebar after selecting a chat

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,760 · **Open issues:** 809 · **Last push:** 6h ago

On December 8, 2026, Gemini CLI released version v0.73.0-nightly.20261208.g1de1add13, which includes a new feature that tags superseded sandbox images with update-available lifecycle tags, enhancing image management in GCP. Additionally, version v0.72.1 was released as a patch for v0.72.0, correcting an issue with cherry-picked changes. Key merged pull requests included updates to the default sandbox image to omit global npm/npx, alongside the aforementioned GCP image tagging enhancement. No new issues were reported today, indicating a period of stability in the project.

#### 🚀 New Releases
- [v0.73.0-nightly.20261208.g1de1add13](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261208.g1de1add13) Release v0.73.0-nightly.20261208.g1de1add13
- [v0.72.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.1) Release v0.72.1

#### ✅ Merged PRs
- [#30672](https://github.com/google-gemini/gemini-cli/pull/30672) chore(docker): omit global npm/npx from default sandbox image and document opt-in
- [#30629](https://github.com/google-gemini/gemini-cli/pull/30629) chore(gcp): tag superseded sandbox images with update-available lifecycle tags

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,524 · **Open issues:** 2,206 · **Last push:** 5h ago

On December 8, 2026, GitHub Copilot CLI released three updates: v1.0.123-2 improved sandbox creation on Windows hosts and allowed for command continuation after interruptions, while v1.0.123-1 enhanced the Session Log Viewer and streamlined error messages related to content filters. Additionally, v1.0.123-0 introduced a warning for truncated skill information and allowed for programmatic tool calling in the settings. No pull requests were merged today, but several new issues were raised, notably issue #5699 regarding the reinstatement of the classic transcript feature that was removed in a previous update. Other issues included challenges with session hooks and stalled reasoning, indicating ongoing concerns about user experience and system reliability.

#### 🚀 New Releases
- [v1.0.123-2](https://github.com/github/copilot-cli/releases/tag/v1.0.123-2) 1.0.123-2
- [v1.0.123-1](https://github.com/github/copilot-cli/releases/tag/v1.0.123-1) 1.0.123-1
- [v1.0.123-0](https://github.com/github/copilot-cli/releases/tag/v1.0.123-0) 1.0.123-0
- [v1.0.122](https://github.com/github/copilot-cli/releases/tag/v1.0.122) 1.0.122

#### 🐛 New Issues
- [#5699](https://github.com/github/copilot-cli/issues/5699) Bring back the classic transcript as an opt-in (removed in 1.0.120) `area:terminal-rendering` 💬1
- [#5704](https://github.com/github/copilot-cli/issues/5704) Detect stalled or circular reasoning and let the user step in `triage`
- [#5703](https://github.com/github/copilot-cli/issues/5703) Steering is not delivered while the model is reasoning; long reasoning phases can only be stopped `triage`
- [#5702](https://github.com/github/copilot-cli/issues/5702) `sessionEnd` hook never fires when an ACP session ends `area:non-interactive` `area:plugins`
- [#5701](https://github.com/github/copilot-cli/issues/5701) Scheduled prompts: cron /every stops after macOS sleep; /after countdown resets on /restart `area:sessions`
- [#5700](https://github.com/github/copilot-cli/issues/5700) no models in unix cli with free copilot `area:permissions` `area:models`
- [#5698](https://github.com/github/copilot-cli/issues/5698) Optional PII detection for prompts and attachments (names, emails, phone numbers) before they reach the model `area:permissions`
- [#5696](https://github.com/github/copilot-cli/issues/5696) preToolUse input: include permission kind and resolved paths `area:permissions` `area:plugins`
- [#5695](https://github.com/github/copilot-cli/issues/5695) Token attribution per tool call: result size on `execute_tool` spans and in `/usage` `area:context-memory` `area:tools`
- [#5694](https://github.com/github/copilot-cli/issues/5694) Built-in supply-chain check for package installs run by the agent (malware advisories, minimum release age) `area:permissions` `area:tools`
- [#5697](https://github.com/github/copilot-cli/issues/5697) send({ mode: "immediate" }) steer backgrounds background agents' sync shells, so they finish early (regression since 1.0.86)
- [#5693](https://github.com/github/copilot-cli/issues/5693) Code-mode replay diverges after two awaited waves of concurrent MCP calls

#### 🔒 Closed Issues
- [#4378](https://github.com/github/copilot-cli/issues/4378) Cloud agent: MCP registry policy fetch fails with 401/403 on GHEC data residency, silently blocking all user-configured MCP servers
- [#5487](https://github.com/github/copilot-cli/issues/5487) Expose stable runtime turn IDs to built-in plugins
- [#5492](https://github.com/github/copilot-cli/issues/5492) 1.0.113: extensions importing @github/copilot-sdk fail with ERR_MODULE_NOT_FOUND; SDK renamed to @microsoft/copilot-sdk with no alias or release note
- [#5436](https://github.com/github/copilot-cli/issues/5436) CLI masks structured OpenAI-compatible 403 error message as authentication failure
- [#5697](https://github.com/github/copilot-cli/issues/5697) send({ mode: "immediate" }) steer backgrounds background agents' sync shells, so they finish early (regression since 1.0.86)
- [#5693](https://github.com/github/copilot-cli/issues/5693) Code-mode replay diverges after two awaited waves of concurrent MCP calls

### OpenCode (`anomalyco/opencode`)

**Stars:** 231,718 · **Open issues:** 4,214 · **Last push:** <1h ago

On December 8, 2026, OpenCode released version 2.4.6, introducing significant enhancements for audio and video file reading through the `read` tool, which now supports direct integration with Gemini native APIs, along with dedicated media budgets. Among the notable merged pull requests, the team addressed various issues, such as refusing remote access when a policy is turned off, enabling default REPL behavior in local builds, and fixes related to errors in the core, including a resolution to a deadlock issue and memory management. However, several critical new issues emerged, notably a session directory 404 error causing command list breaks and a reported case of the platform not responding, highlighting ongoing stability challenges.

#### 🚀 New Releases
- [v2.4.6](https://github.com/anomalyco/opencode/releases/tag/v2.4.6) v2.4.6

#### ✅ Merged PRs
- [#69034](https://github.com/anomalyco/opencode/pull/69034) fix(cli-rs): refuse remote access a policy turns off
- [#69035](https://github.com/anomalyco/opencode/pull/69035) test(cli-rs): wait for a plugin's dialog to draw
- [#69042](https://github.com/anomalyco/opencode/pull/69042) fix(codemode): honor redirect "manual" and "error" in fetch
- [#69038](https://github.com/anomalyco/opencode/pull/69038) chore(release): v2.4.6
- [#69037](https://github.com/anomalyco/opencode/pull/69037) feat(codemode): enable codemode_repl by default in local and dev builds
- [#69036](https://github.com/anomalyco/opencode/pull/69036) refactor(codemode): skip saving REPL snapshot on parse errors
- [#68984](https://github.com/anomalyco/opencode/pull/68984) test(cli-rs): finish the service version check
- [#69029](https://github.com/anomalyco/opencode/pull/69029) fix(cli-rs): regenerate the API for session context usage
- [#69020](https://github.com/anomalyco/opencode/pull/69020) fix(codemode): match non-ASCII words in tool search
- [#69017](https://github.com/anomalyco/opencode/pull/69017) fix(ai): send empty assistant content on Workers AI tool calls
- [#69030](https://github.com/anomalyco/opencode/pull/69030) refactor: remove tight timeouts and extra hg spawns in VCS tests
- [#69028](https://github.com/anomalyco/opencode/pull/69028) test(app): update activity capsule e2e assertions
- [#69023](https://github.com/anomalyco/opencode/pull/69023) fix(protocol): declare ProviderNotFoundError on artifacts.update
- [#67230](https://github.com/anomalyco/opencode/pull/67230) fix(core): fix home_memory deadlock, watermark retry, session bloat, and truncation
- [#68522](https://github.com/anomalyco/opencode/pull/68522) fix(core): classify OpenCode Go refusals
- [#69022](https://github.com/anomalyco/opencode/pull/69022) fix(core): skip non-array /ID entries in Pdf.needsPassword
- [#69008](https://github.com/anomalyco/opencode/pull/69008) feat(core): sniff image magic bytes and validate inline base64
- [#68429](https://github.com/anomalyco/opencode/pull/68429) feat(server): add experimental session context usage and raw endpoints

#### 🐛 New Issues
- [#68941](https://github.com/anomalyco/opencode/issues/68941) web: deleted session directory 404s every location endpoint, silently breaking the command list `type/bug` `area/web` `version/v2` `platform/windows` 💬7
- [#68981](https://github.com/anomalyco/opencode/issues/68981) core: "Missing function_call_output" wedges a session after switching to a Responses-API model `type/bug` `area/core` `inference/go` `version/v2` 💬5
- [#69013](https://github.com/anomalyco/opencode/issues/69013) desktop: session list is empty in target project after session move `type/bug` `area/desktop` `version/v2` `platform/macos` 💬4
- [#69053](https://github.com/anomalyco/opencode/issues/69053) Double voice `type/bug` `version/v2` `platform/linux` `area/mobile` 💬4
- [#69047](https://github.com/anomalyco/opencode/issues/69047) Infite "Works" `triaging` `type/bug` `area/desktop` `inference/free-tier` 💬4
- [#68983](https://github.com/anomalyco/opencode/issues/68983) service: background service restarts repeatedly at startup when multiple clients race for it (Windows) `type/bug` `area/service` `version/v2` `platform/windows` 💬4
- [#68957](https://github.com/anomalyco/opencode/issues/68957) OPENCODE NOT RESPONDING `triaging` `type/bug` 💬4
- [#69054](https://github.com/anomalyco/opencode/issues/69054) db: concurrent first starts race a pending migration; the loser exits ("table already exists") `reproduced` `type/bug` `area/sessions-storage` `version/v2` 💬2
- [#69045](https://github.com/anomalyco/opencode/issues/69045) moronic llms control `type/feature` `area/model-behavior` `inference/free-tier` `version/v2` 💬2
- [#69044](https://github.com/anomalyco/opencode/issues/69044) desktop: review panel shows an untracked folder as 0 until the diff mode changes `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#69001](https://github.com/anomalyco/opencode/issues/69001) read: reading an AGENTS.md sends the file twice (tool result + synthetic instructions) `type/bug` `area/core` `version/v2` `platform/linux` 💬2
- [#68994](https://github.com/anomalyco/opencode/issues/68994) 아니 카스퍼스키에 악성코드로 잡히는 건 예삿일이고 토큰이랑 컨텍스트도 두배로 먹는거 같은데 `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#69010](https://github.com/anomalyco/opencode/issues/69010) acp: custom slash commands collapse multiline arguments `type/bug` `status/repro-simulated` `area/ide-acp` `version/v2` 💬2
- [#69003](https://github.com/anomalyco/opencode/issues/69003) Feature request: allow a `codemode: true` tool to also be registered for traditional agent-mode invocation `type/feature` `area/plugins` `version/v2` 💬2
- [#69052](https://github.com/anomalyco/opencode/issues/69052) moronic llms control: agent wrote 5,286 files to rate-limited Google Drive instead of one .7z `type/feature` `area/model-behavior` `inference/free-tier` `version/v2` 💬1
- [#69048](https://github.com/anomalyco/opencode/issues/69048) moronic llms control: agent wrote 5,286 files to rate-limited Google Drive instead of one .7z `area/model-behavior` `inference/free-tier` `version/v2` `platform/windows` 💬1
- [#69051](https://github.com/anomalyco/opencode/issues/69051) Update Dinner Event 💬1
- [#69050](https://github.com/anomalyco/opencode/issues/69050) Update Dinner Event 💬1
- [#69040](https://github.com/anomalyco/opencode/issues/69040) shell: background subagent commands are killed at turn end without a completion notice (desktop app exited once) `type/bug` `area/core` `inference/go` `version/v2` 💬1
- [#69026](https://github.com/anomalyco/opencode/issues/69026) Windows: new .ps1 files with non-ASCII text break under Windows PowerShell 5.1 `type/feature` `area/core` `version/v2` `platform/windows` 💬1
- [#69025](https://github.com/anomalyco/opencode/issues/69025) 强烈建议模型的选择全局统一 `type/feature` `area/tui` `version/v2` 💬1
- [#69015](https://github.com/anomalyco/opencode/issues/69015) serve: AgentNotFoundError during drain for session pinned to a runtime-registered ephemeral agent `type/feature` `area/sessions-storage` `version/v2` `platform/macos` 💬1
- [#69014](https://github.com/anomalyco/opencode/issues/69014) OpenCode Windows desktop client does not update the file list in real time `type/bug` `area/desktop` `platform/windows` 💬1
- [#69009](https://github.com/anomalyco/opencode/issues/69009) TUI cannot open vscode:// links `type/feature` `area/tui` `version/v2` `platform/macos` 💬1
- [#69007](https://github.com/anomalyco/opencode/issues/69007) [FEATURE]: TUI: let a blank ctrl+r rename regenerate the session title (as /rename with no argument already does) `type/feature` `area/tui` `version/v2` 💬1
- [#69005](https://github.com/anomalyco/opencode/issues/69005) desktop: left-clicking https links does nothing in some sessions when built-in browser links are enabled `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬1
- [#69006](https://github.com/anomalyco/opencode/issues/69006) home_memory: daily maintenance reuses a single session, so cost grows every run (Windows, v0.0.0-dev-1414) `type/bug` `area/plugins` `inference/go` `platform/windows` 💬1
- [#69056](https://github.com/anomalyco/opencode/issues/69056) MCP server changes discard discovered tools

#### 🔒 Closed Issues
- [#47721](https://github.com/anomalyco/opencode/issues/47721) core: request accumulates 52 images, exceeds provider max of 50
- [#53107](https://github.com/anomalyco/opencode/issues/53107) fix(core): recover sessions after HTTP 413 payload rejections
- [#68941](https://github.com/anomalyco/opencode/issues/68941) web: deleted session directory 404s every location endpoint, silently breaking the command list
- [#61318](https://github.com/anomalyco/opencode/issues/61318) Main agent and subagents running the same model evicting each other's cache when running parallely
- [#68981](https://github.com/anomalyco/opencode/issues/68981) core: "Missing function_call_output" wedges a session after switching to a Responses-API model
- [#68983](https://github.com/anomalyco/opencode/issues/68983) service: background service restarts repeatedly at startup when multiple clients race for it (Windows)
- [#68957](https://github.com/anomalyco/opencode/issues/68957) OPENCODE NOT RESPONDING
- [#69045](https://github.com/anomalyco/opencode/issues/69045) moronic llms control
- [#69001](https://github.com/anomalyco/opencode/issues/69001) read: reading an AGENTS.md sends the file twice (tool result + synthetic instructions)
- [#68994](https://github.com/anomalyco/opencode/issues/68994) 아니 카스퍼스키에 악성코드로 잡히는 건 예삿일이고 토큰이랑 컨텍스트도 두배로 먹는거 같은데
- [#69052](https://github.com/anomalyco/opencode/issues/69052) moronic llms control: agent wrote 5,286 files to rate-limited Google Drive instead of one .7z
- [#69048](https://github.com/anomalyco/opencode/issues/69048) moronic llms control: agent wrote 5,286 files to rate-limited Google Drive instead of one .7z
- [#69051](https://github.com/anomalyco/opencode/issues/69051) Update Dinner Event
- [#69050](https://github.com/anomalyco/opencode/issues/69050) Update Dinner Event
- [#69025](https://github.com/anomalyco/opencode/issues/69025) 强烈建议模型的选择全局统一
- [#68520](https://github.com/anomalyco/opencode/issues/68520) OpenCode Go subscription refusals show as authentication errors
- [#69015](https://github.com/anomalyco/opencode/issues/69015) serve: AgentNotFoundError during drain for session pinned to a runtime-registered ephemeral agent
- [#69014](https://github.com/anomalyco/opencode/issues/69014) OpenCode Windows desktop client does not update the file list in real time
- [#69006](https://github.com/anomalyco/opencode/issues/69006) home_memory: daily maintenance reuses a single session, so cost grows every run (Windows, v0.0.0-dev-1414)

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,199 · **Open issues:** 2,577 · **Last push:** <1h ago

On December 8, 2026, Qwen Code released version 0.29.6, which introduces a notable feature allowing extension subagents to declare a compile-time-validated maxTurns limit, enhancing control over model round caps. Additionally, this release improves Hosted Harness reliability by implementing immediate closure of queued prompts from dead session holders and rejecting late replies, ensuring recovered Turns count toward limits. Among the merged pull requests, significant enhancements include optimizing HTML session exports, hardening SDK wire interop, and allowing users to select their Conversations working directory on desktop. A pressing issue emerged regarding main CI failures tied to E2E tests, highlighting some challenges with the CLI integration and model result processing. Overall, the updates reflect a strong focus on reliability and user control in the Qwen ecosystem.

#### 🚀 New Releases
- [v0.29.6](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6) Release v0.29.6
- [v0.29.6-nightly.20261207.38f7c8bf](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6-nightly.20261207.38f7c8bf) Release v0.29.6-nightly.20261207.38f7c8bf
- [sdk-typescript-v0.1.47](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.47) SDK TypeScript Release v0.1.47
- [desktop-v0.29.6](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.6) Qwen Code Desktop v0.29.6

#### ✅ Merged PRs
- [#19497](https://github.com/QwenLM/qwen-code/pull/19497) perf(managed-agent): check the Turn lease in the event ingest Turn read
- [#19468](https://github.com/QwenLM/qwen-code/pull/19468) feat(desktop): let users choose the Conversations working directory
- [#19480](https://github.com/QwenLM/qwen-code/pull/19480) fix(managed-agent): harden /acp SDK wire interop and P1 follow-ups
- [#19456](https://github.com/QwenLM/qwen-code/pull/19456) fix(serve): reap gh subprocesses across restarts and reclaim idle ACP children
- [#19483](https://github.com/QwenLM/qwen-code/pull/19483) chore(serve,web-shell): address PR #19460 review follow-ups
- [#19407](https://github.com/QwenLM/qwen-code/pull/19407) feat(web-shell): open a linked daemon's sub-session from its chip
- [#19088](https://github.com/QwenLM/qwen-code/pull/19088) fix(web-shell): reveal the matching text in conversation search
- [#19416](https://github.com/QwenLM/qwen-code/pull/19416) perf(serve): optimize HTML session export and yield event loop
- [#19457](https://github.com/QwenLM/qwen-code/pull/19457) fix(serve): eliminate main-thread sync FS stalls and enrich stall diagnostics
- [#19471](https://github.com/QwenLM/qwen-code/pull/19471) fix(web-shell): sync follow-up disabled state with composer submit guards and harden tests
- [#19482](https://github.com/QwenLM/qwen-code/pull/19482) ci(serve): check the CLI modules that serve imports

#### 🐛 New Issues
- [#19398](https://github.com/QwenLM/qwen-code/issues/19398) Main CI failed: E2E Tests — cli/tool-hook-updated-input.test.ts > … > ACP: identifies the rewritten shell execution in the model result `status/needs-triage` `type/bug` 💬19
- [#19386](https://github.com/QwenLM/qwen-code/issues/19386) tracking(managed-agent): align Managed Agent /acp protocol with Daemon /acp `status/in-progress` `type/feature-request` `area: managed` 💬6
- [#19442](https://github.com/QwenLM/qwen-code/issues/19442) perf(serve): eliminate active-workspace session catalog cache thrashing and synchronous directory stats `priority/P1` `type/bug` `category/performance` `daemon` 💬4
- [#19492](https://github.com/QwenLM/qwen-code/issues/19492) CI: native-host bridge test reds a unit shard with write EPIPE while all 21 tests pass `priority/P2` `type/bug` `category/development` `scope/testing` 💬4
- [#19401](https://github.com/QwenLM/qwen-code/issues/19401) perf(serve): stream and pre-filter posted-comment-attribution transcript scans (eliminate 3.2s / +903 MB RSS spike and >512 MiB truncation) `priority/P2` `category/cli` `category/performance` `scope/latency` 💬4
- [#19506](https://github.com/QwenLM/qwen-code/issues/19506) Manual /compress cannot recover a session after a large MCP result exceeds the provider input limit `priority/P2` `type/bug` `category/core` `scope/token-management` 💬3
- [#19428](https://github.com/QwenLM/qwen-code/issues/19428) Desktop: let macOS users choose a non-iCloud Conversations directory `priority/P3` `type/feature-request` `category/configuration` `scope/settings` 💬3
- [#19413](https://github.com/QwenLM/qwen-code/issues/19413) Project-level subagent definitions can run arbitrary commands via the executor field without confirmation `priority/P1` `type/bug` `category/security` `scope/trusted-folders` 💬3
- [#19476](https://github.com/QwenLM/qwen-code/issues/19476) tracking(serve): move qwen serve into its own package, with no behavior change `priority/P1` `type/feature-request` `category/development` `daemon` 💬2
- [#19499](https://github.com/QwenLM/qwen-code/issues/19499) fix(managed-agent): Reclaim external Shell capture channels after completion `priority/P1` `type/bug` `category/integration` `scope/web-shell` 💬2
- [#19494](https://github.com/QwenLM/qwen-code/issues/19494) Paginated read_file output mixes file text with display headers in Code Mode and REPL `type/bug` `category/tools` `status/ready-for-agent` `scope/core` 💬2
- [#19412](https://github.com/QwenLM/qwen-code/issues/19412) Support per-server includeTools in Managed Agent MCP extensions `priority/P2` `type/feature-request` `category/configuration` `scope/mcp` 💬2
- [#19470](https://github.com/QwenLM/qwen-code/issues/19470) chore(serve,web-shell): follow up PR #19460 non-blocking review suggestions `category/performance` `scope/testing` `type/enhancement` 💬2
- [#19448](https://github.com/QwenLM/qwen-code/issues/19448) perf(serve): reclaim idle ACP workspace children and fix leaked defunct gh subprocesses under the daemon `status/needs-triage` `type/bug` `category/performance` `scope/memory-usage` 💬2
- [#19484](https://github.com/QwenLM/qwen-code/issues/19484) chore(serve): PR #19416 post-merge P3 follow-ups (escaped-pipe comment wording & finalize cloning residual) `priority/P3` `category/performance` `type/enhancement` 💬2
- [#19490](https://github.com/QwenLM/qwen-code/issues/19490) Session titling: projection sessions still take the tail, so a long-running one can be named after a late follow-up `priority/P3` `type/bug` `category/core` `scope/session-management` 💬2
- [#19403](https://github.com/QwenLM/qwen-code/issues/19403) perf(serve): optimize or offload HTML session export (74 MiB session blocks daemon event loop for 8.6s) `priority/P1` `type/bug` `category/performance` `scope/core` 💬2
- [#19446](https://github.com/QwenLM/qwen-code/issues/19446) perf(serve): eliminate main-thread fsyncSync in PR watch store and residual sync FS calls causing daemon event loop stalls `priority/P2` `type/bug` `category/performance` `daemon` 💬2
- [#19466](https://github.com/QwenLM/qwen-code/issues/19466) chore(cli): clarify or remove defensive body delete in buildAvailableCommandsSnapshot `priority/P3` `category/cli` `type/enhancement` `scope/cli` 💬2
- [#19465](https://github.com/QwenLM/qwen-code/issues/19465) extension multi-version store: follow-ups deferred from #18526 `priority/P3` `status/blocked` `type/feature-request` `category/core` 💬2
- [#19475](https://github.com/QwenLM/qwen-code/issues/19475) ci(release): reconcile-failure never closes a stale release-failure issue when it is assigned or PR-linked `priority/P2` `type/bug` `category/development` `scope/github-actions` 💬2
- [#19467](https://github.com/QwenLM/qwen-code/issues/19467) chore(release): remove export-transcript-document.{js,css} from npm tarball after OSS migration `priority/P3` `category/performance` `scope/packaging` `type/enhancement` 💬2
- [#19429](https://github.com/QwenLM/qwen-code/issues/19429) VSCode IDE Companion Release Failed for 0.29.6 on 2026-12-07 💬2
- [#19447](https://github.com/QwenLM/qwen-code/issues/19447) perf(serve,web-shell): batch multi-workspace live-state polling and cache git branches and capabilities endpoints `priority/P2` `type/feature-request` `category/performance` `scope/caching` 💬2
- [#19395](https://github.com/QwenLM/qwen-code/issues/19395) generated_ui_show card stuck at 'Loading the interactive view…': 1 MB tool frame capped at 256 KB and document not persisted for replay (Web Shell 0.28.4) `priority/P2` `type/bug` `category/ui` `scope/mcp` 💬2

#### 🔒 Closed Issues
- [#18342](https://github.com/QwenLM/qwen-code/issues/18342) Main CI failed: E2E Tests — no test identified (latest: 2026-12-08)
- [#19398](https://github.com/QwenLM/qwen-code/issues/19398) Main CI failed: E2E Tests — cli/tool-hook-updated-input.test.ts > … > ACP: identifies the rewritten shell execution in the model result
- [#14288](https://github.com/QwenLM/qwen-code/issues/14288) Zombie (defunct) session child processes accumulate under long-running / suspended sessions (48-day-old zombie observed)
- [#13698](https://github.com/QwenLM/qwen-code/issues/13698) test(runtime-broker): harden retention coverage and skip diagnostics
- [#18985](https://github.com/QwenLM/qwen-code/issues/18985) Standalone auto-update: OSS mirror missing all releases after v0.28.4 (403 AccessDenied)
- [#19312](https://github.com/QwenLM/qwen-code/issues/19312) Desktop auto-update stuck at 0.28.4: OSS mirror sync failing with 403 InvalidAccessKeyId
- [#19428](https://github.com/QwenLM/qwen-code/issues/19428) Desktop: let macOS users choose a non-iCloud Conversations directory
- [#19470](https://github.com/QwenLM/qwen-code/issues/19470) chore(serve,web-shell): follow up PR #19460 non-blocking review suggestions
- [#19448](https://github.com/QwenLM/qwen-code/issues/19448) perf(serve): reclaim idle ACP workspace children and fix leaked defunct gh subprocesses under the daemon
- [#19403](https://github.com/QwenLM/qwen-code/issues/19403) perf(serve): optimize or offload HTML session export (74 MiB session blocks daemon event loop for 8.6s)
- [#19446](https://github.com/QwenLM/qwen-code/issues/19446) perf(serve): eliminate main-thread fsyncSync in PR watch store and residual sync FS calls causing daemon event loop stalls
- [#19466](https://github.com/QwenLM/qwen-code/issues/19466) chore(cli): clarify or remove defensive body delete in buildAvailableCommandsSnapshot
- [#19429](https://github.com/QwenLM/qwen-code/issues/19429) VSCode IDE Companion Release Failed for 0.29.6 on 2026-12-07
- [#19447](https://github.com/QwenLM/qwen-code/issues/19447) perf(serve,web-shell): batch multi-workspace live-state polling and cache git branches and capabilities endpoints
- [#19180](https://github.com/QwenLM/qwen-code/issues/19180) Web Shell: Channel configuration dialog shows two vertical scrollbars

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

**Stars:** 395,839 · **Open issues:** 9,783 · **Last push:** <1h ago

On December 8, 2026, OpenClaw released version 2026.12.6-beta.3, introducing improvements for more reliable sessions and installations, including complete session returns for large lists and verification for git installs. This update follows the prior version, 2026.12.6-beta.2, which enhanced the ability to preserve chats through restarts and ensured uninterrupted service during TLS certificate renewals. Among the significant merged pull requests, fixes included resolving issues with chat navigation sidebar inputs and improving the stability of Android release qualification paging. However, a hot new issue was identified (#215021), where the first turn after a fresh-state Gateway startup rejects certain request fields, highlighting a critical area for immediate attention.

#### 🚀 New Releases
- [v2026.12.6-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.3) openclaw 2026.12.6-beta.3
- [v2026.12.6-beta.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.2) openclaw 2026.12.6-beta.2

#### ✅ Merged PRs
- [#215042](https://github.com/openclaw/openclaw/pull/215042) fix: show Codex replies in Feishu streaming cards
- [#215567](https://github.com/openclaw/openclaw/pull/215567) improve: retain unchanged sidebar inputs during chat navigation
- [#215518](https://github.com/openclaw/openclaw/pull/215518) fix(test): wait for touch feedback before keyboard collapse
- [#215552](https://github.com/openclaw/openclaw/pull/215552) chore(i18n): refresh native locales
- [#215532](https://github.com/openclaw/openclaw/pull/215532) fix: reopen chats with oversized legacy messages
- [#215522](https://github.com/openclaw/openclaw/pull/215522) fix: open Linux SSH Gateways by IPv6 address
- [#215544](https://github.com/openclaw/openclaw/pull/215544) fix(ci): keep nightly core reports when restart checks time out
- [#215540](https://github.com/openclaw/openclaw/pull/215540) fix: keep prompt-cache checks working after steering
- [#215542](https://github.com/openclaw/openclaw/pull/215542) improve: speed up switching between open chats
- [#215302](https://github.com/openclaw/openclaw/pull/215302) fix: load visible plugin icons first
- [#215454](https://github.com/openclaw/openclaw/pull/215454) fix: stop a resumed coordinator from starting a coding agent without its tools
- [#215386](https://github.com/openclaw/openclaw/pull/215386) fix: stop waiting on update telemetry during Gateway shutdown
- [#215523](https://github.com/openclaw/openclaw/pull/215523) fix: keep node-service tests independent of inherited XDG paths
- [#214979](https://github.com/openclaw/openclaw/pull/214979) fix: stop Codex subscription turns from looking like billed API-key usage
- [#215129](https://github.com/openclaw/openclaw/pull/215129) fix: open watch reply notifications in their source chat
- [#215139](https://github.com/openclaw/openclaw/pull/215139) fix: show bundled plugin icons when installed files are hard-linked
- [#215507](https://github.com/openclaw/openclaw/pull/215507) fix: remove the stale package-to-Git update check
- [#189486](https://github.com/openclaw/openclaw/pull/189486) docs(telegram): document ingest and disableAudioPreflight group options
- [#215498](https://github.com/openclaw/openclaw/pull/215498) fix: stabilize Android release qualification paging
- [#215515](https://github.com/openclaw/openclaw/pull/215515) fix: skip ready outbox bodies during recovery
- [#215165](https://github.com/openclaw/openclaw/pull/215165) fix: let Claude CLI plugin forks recover after compaction
- [#215480](https://github.com/openclaw/openclaw/pull/215480) fix: deliver one-shot retries after a restart
- [#214793](https://github.com/openclaw/openclaw/pull/214793) fix: allow reinstalling the same version with Bun
- [#215350](https://github.com/openclaw/openclaw/pull/215350) Fix Telegram General-topic conversations splitting after Doctor
- [#215432](https://github.com/openclaw/openclaw/pull/215432) fix: let Linux upgrades finish while the old Gateway shuts down
- [#215493](https://github.com/openclaw/openclaw/pull/215493) fix: restore ClawHub prompt regression checks
- [#215459](https://github.com/openclaw/openclaw/pull/215459) fix: make GitHub reads and searches directly available
- [#215514](https://github.com/openclaw/openclaw/pull/215514) fix: align delegation checks with explicit Full access
- [#214775](https://github.com/openclaw/openclaw/pull/214775) fix: let Doctor find legacy services in custom Linux config directories
- [#215487](https://github.com/openclaw/openclaw/pull/215487) fix: preserve 1080p for Grok Imagine Video Lite
- [#215453](https://github.com/openclaw/openclaw/pull/215453) fix: stop update checks after a timeout or interruption
- [#215482](https://github.com/openclaw/openclaw/pull/215482) improve: load all eight priority Knowledge tools by default
- [#215513](https://github.com/openclaw/openclaw/pull/215513) fix(sessions): stop cold transcript matches after a verified hit
- [#215458](https://github.com/openclaw/openclaw/pull/215458) fix: restore the incognito memory privacy check
- [#215501](https://github.com/openclaw/openclaw/pull/215501) fix: give agents one way to wait for subagent results
- [#215488](https://github.com/openclaw/openclaw/pull/215488) fix: recover Crabbox staging after failure downloads
- [#215447](https://github.com/openclaw/openclaw/pull/215447) docs: tell operators which toggle actually serves /v1/models
- [#215362](https://github.com/openclaw/openclaw/pull/215362) docs(gateway): subscribers cannot discover system-agent approval events
- [#215448](https://github.com/openclaw/openclaw/pull/215448) fix: reveal Chat Find matches in the other JSON view
- [#215491](https://github.com/openclaw/openclaw/pull/215491) fix(workers): keep reserve preparation running across Control UI reloads
- [#215377](https://github.com/openclaw/openclaw/pull/215377) fix: keep chats waiting while their shared project clones
- [#215408](https://github.com/openclaw/openclaw/pull/215408) fix(telemetry): align TTY stderr contract with piped stdin
- [#215392](https://github.com/openclaw/openclaw/pull/215392) Fix: keep publishing accounts available after a rejected push
- [#215427](https://github.com/openclaw/openclaw/pull/215427) fix: keep Quick Chat model changes and history on the selected conversation
- [#215229](https://github.com/openclaw/openclaw/pull/215229) fix: reduce memory use while the Welcome mascot sleeps
- [#215435](https://github.com/openclaw/openclaw/pull/215435) fix: stop Workboard cards drifting after reload
- [#215089](https://github.com/openclaw/openclaw/pull/215089) fix: identify which run a background command resumes
- [#215406](https://github.com/openclaw/openclaw/pull/215406) fix: keep group activity notices when Home stays idle
- [#213378](https://github.com/openclaw/openclaw/pull/213378) test(doctor): guard the retained config import boundary before pruning
- [#215465](https://github.com/openclaw/openclaw/pull/215465) improve: reduce repeated work when switching chats
- [#215287](https://github.com/openclaw/openclaw/pull/215287) fix(discord): honor upload limits in slash replies
- [#215481](https://github.com/openclaw/openclaw/pull/215481) fix(release): reject stale notes before signing candidates
- [#214091](https://github.com/openclaw/openclaw/pull/214091) fix: switch a stopped macOS Gateway to Bun without starting it
- [#215430](https://github.com/openclaw/openclaw/pull/215430) fix: make Home and End work in tmux pagers
- [#215441](https://github.com/openclaw/openclaw/pull/215441) fix: use the editing device for changed watched commands
- [#215471](https://github.com/openclaw/openclaw/pull/215471) chore(i18n): refresh native locales
- [#215449](https://github.com/openclaw/openclaw/pull/215449) fix: keep Twilio calls answering after a Voice Call reload
- [#215451](https://github.com/openclaw/openclaw/pull/215451) fix(workers): adopt prepared reserves when continuing saved sessions
- [#215130](https://github.com/openclaw/openclaw/pull/215130) fix: recognize native-command Codex providers in model status
- [#215131](https://github.com/openclaw/openclaw/pull/215131) fix: honor group sender restrictions for WhatsApp approvals
- [#215248](https://github.com/openclaw/openclaw/pull/215248) fix: retry the backup after an idle model selection
- [#215420](https://github.com/openclaw/openclaw/pull/215420) feat(release): notify security after extended-stable publication
- [#215321](https://github.com/openclaw/openclaw/pull/215321) fix: preserve equations when chat selections start inside links
- [#215349](https://github.com/openclaw/openclaw/pull/215349) fix: repair Android qualification and scheduled release notifications
- [#215440](https://github.com/openclaw/openclaw/pull/215440) docs: clarify Gateway permissions and build credit in the 2026.12.4 patch release notes
- [#215213](https://github.com/openclaw/openclaw/pull/215213) fix: explain how to resend a watch reply when its chat is offline
- [#215353](https://github.com/openclaw/openclaw/pull/215353) improve: speed up chat switching with an expanded sidebar
- [#197702](https://github.com/openclaw/openclaw/pull/197702) fix(a2a): agent card advertises http:// behind a trusted TLS-terminating proxy
- [#215416](https://github.com/openclaw/openclaw/pull/215416) fix: make legacy refusal tests wait for the child
- [#215425](https://github.com/openclaw/openclaw/pull/215425) fix: isolate XDG config in Doctor service authority tests
- [#215417](https://github.com/openclaw/openclaw/pull/215417) chore(ui): refresh control ui locales
- [#215388](https://github.com/openclaw/openclaw/pull/215388) fix(whatsapp): preserve ad details when users reply with text
- [#215426](https://github.com/openclaw/openclaw/pull/215426) fix: stop the New Session send arrow spinning after a session starts
- [#215375](https://github.com/openclaw/openclaw/pull/215375) fix: retain success receipts for automatic upgrade checks
- [#215306](https://github.com/openclaw/openclaw/pull/215306) fix: keep session context menus beside the clicked row
- [#215371](https://github.com/openclaw/openclaw/pull/215371) fix: keep unsent drafts when chat refresh fails
- [#215173](https://github.com/openclaw/openclaw/pull/215173) fix: avoid replaying watcher events when enabling run once
- [#215419](https://github.com/openclaw/openclaw/pull/215419) Revert "fix: detect capability aliases when scanning skills"
- [#215361](https://github.com/openclaw/openclaw/pull/215361) fix: keep TUI session-picker choices across startup
- [#215387](https://github.com/openclaw/openclaw/pull/215387) fix: clone projects without downloading old file contents
- [#215072](https://github.com/openclaw/openclaw/pull/215072) fix: find rendered equation symbols in chat
- [#215311](https://github.com/openclaw/openclaw/pull/215311) fix: respect inherited memory limits when budgeting Gateway work
- [#215400](https://github.com/openclaw/openclaw/pull/215400) fix: send automation reports to newly selected Telegram topics
- [#215384](https://github.com/openclaw/openclaw/pull/215384) fix: let attached sessions steer a busy session's running turn
- [#215163](https://github.com/openclaw/openclaw/pull/215163) fix: keep saved ElevenLabs speech choices working
- [#215368](https://github.com/openclaw/openclaw/pull/215368) docs: clarify contribution counts in the 2026.12.4 patch notes
- [#215338](https://github.com/openclaw/openclaw/pull/215338) fix: keep both photos in batched Telegram cross-chat replies
- [#215365](https://github.com/openclaw/openclaw/pull/215365) fix: list ElevenLabs voices with a saved API key
- [#215367](https://github.com/openclaw/openclaw/pull/215367) fix(acp): reopen chats past legacy messages without IDs
- [#215324](https://github.com/openclaw/openclaw/pull/215324) fix: keep separate desktop installs paired with the Gateway
- [#215277](https://github.com/openclaw/openclaw/pull/215277) refactor(update): prepare the first package-to-dev switch like every other dev update
- [#215356](https://github.com/openclaw/openclaw/pull/215356) fix(workers): retire stalled reserves and cancel provisioning on destroy
- [#215390](https://github.com/openclaw/openclaw/pull/215390) fix(usage): read latency fields without returning whole transcript bodies
- [#215393](https://github.com/openclaw/openclaw/pull/215393) improve: make the community invitation Discord-only
- [#215391](https://github.com/openclaw/openclaw/pull/215391) fix(agents): retry tagged JSON tool calls written as text
- [#215376](https://github.com/openclaw/openclaw/pull/215376) fix(workers): recover finalization after node reconnect
- [#215004](https://github.com/openclaw/openclaw/pull/215004) fix: keep waited child replies available during writer handoff
- [#215312](https://github.com/openclaw/openclaw/pull/215312) fix(wear): show when an accepted notification reply fails
- [#212356](https://github.com/openclaw/openclaw/pull/212356) fix(doctor): preserve shared archive cache during scoped state runs
- [#209774](https://github.com/openclaw/openclaw/pull/209774) docs: list update captures and Doctor migration originals in Secrets on disk
- [#215336](https://github.com/openclaw/openclaw/pull/215336) fix: validate restored drawer Search in responsive tests
- [#202459](https://github.com/openclaw/openclaw/pull/202459) fix(setup): activate verified sign-ins when setup installs the provider plugin
- [#215305](https://github.com/openclaw/openclaw/pull/215305) fix: stop managed GitHub checks from leaving D-Bus daemons
- [#215322](https://github.com/openclaw/openclaw/pull/215322) fix(ios): restore the test for Gateway cookie scope
- [#215363](https://github.com/openclaw/openclaw/pull/215363) fix: honor requester access when restarting watched commands
- [#215300](https://github.com/openclaw/openclaw/pull/215300) fix(android): unblock release qualification
- [#215289](https://github.com/openclaw/openclaw/pull/215289) fix: enable local memory during managed llama.cpp setup
- [#215086](https://github.com/openclaw/openclaw/pull/215086) fix: keep requested versions and recovery guidance in Updates failures
- [#215001](https://github.com/openclaw/openclaw/pull/215001) fix: let Doctor recover after a container stops during Gateway restoration
- [#215260](https://github.com/openclaw/openclaw/pull/215260) fix: restore the session cohort CI bound check
- [#215282](https://github.com/openclaw/openclaw/pull/215282) fix: authenticate Ollama images with the default vision URL
- [#215281](https://github.com/openclaw/openclaw/pull/215281) fix: restore avatar recovery browser test coverage
- [#215267](https://github.com/openclaw/openclaw/pull/215267) fix: let Codex images retry with the agent's default chat model
- [#215211](https://github.com/openclaw/openclaw/pull/215211) fix: check edited watchers without stale busy delays
- [#215355](https://github.com/openclaw/openclaw/pull/215355) fix: align Daybreak browser checks with the recovery switch
- [#215329](https://github.com/openclaw/openclaw/pull/215329) fix(update): run CLI commands from a Git checkout before its prepared release starts
- [#215372](https://github.com/openclaw/openclaw/pull/215372) chore(ui): refresh control ui locales
- [#215270](https://github.com/openclaw/openclaw/pull/215270) fix: keep exit-triggered automations armed after Run now
- [#215244](https://github.com/openclaw/openclaw/pull/215244) fix: show why node auto-update cannot check databases
- [#215231](https://github.com/openclaw/openclaw/pull/215231) fix: keep update status working before the Gateway starts
- [#215255](https://github.com/openclaw/openclaw/pull/215255) fix: honor explicit Full access across session approvals
- [#215346](https://github.com/openclaw/openclaw/pull/215346) fix: give agents accurate tool and presentation guidance
- [#215331](https://github.com/openclaw/openclaw/pull/215331) fix(browser): let one-shot runs exit while the extension relay listens
- [#215337](https://github.com/openclaw/openclaw/pull/215337) fix: preserve literal attempt markers in model prompts
- [#215342](https://github.com/openclaw/openclaw/pull/215342) fix: let Learn from Granola list meetings again after Granola removed list_meetings
- [#215265](https://github.com/openclaw/openclaw/pull/215265) chore(release): close out 2026.12.4 on main
- [#215297](https://github.com/openclaw/openclaw/pull/215297) refactor(linux): codify packaged runtime smoke expectations
- [#215308](https://github.com/openclaw/openclaw/pull/215308) fix: honor sandbox roles for saved command automations
- [#215299](https://github.com/openclaw/openclaw/pull/215299) chore(ui): remove explanatory comments from clipboard copying
- [#215251](https://github.com/openclaw/openclaw/pull/215251) fix: reveal Chat Find matches inside table equations
- [#215313](https://github.com/openclaw/openclaw/pull/215313) chore: remove redundant comments from model usage cost tests
- [#215228](https://github.com/openclaw/openclaw/pull/215228) fix(codex): avoid failure warnings when Codex finishes a reply
- [#215225](https://github.com/openclaw/openclaw/pull/215225) fix(discord): keep slash replies with more than ten attachments
- [#215101](https://github.com/openclaw/openclaw/pull/215101) fix: keep macOS Quick Chat model changes with their conversation after reconnecting
- [#215307](https://github.com/openclaw/openclaw/pull/215307) fix: keep internal attempt markers out of model requests
- [#205652](https://github.com/openclaw/openclaw/pull/205652) fix: keep session recall working when other chats write during a search
- [#215295](https://github.com/openclaw/openclaw/pull/215295) chore(groq): remove comments covered by reasoning tests
- [#215301](https://github.com/openclaw/openclaw/pull/215301) fix: keep deferred screen guidance conditional
- [#215222](https://github.com/openclaw/openclaw/pull/215222) fix(agents): do not seed the bootstrap ritual in subagent runs or their completion wakes
- [#215137](https://github.com/openclaw/openclaw/pull/215137) fix: stop Windows Gateway startup without errors or restart delays
- [#215294](https://github.com/openclaw/openclaw/pull/215294) docs: clarify which source comments contributors must keep
- [#210044](https://github.com/openclaw/openclaw/pull/210044) fix(agents): attach SYSTEM_RUN_DENIED to immediate exec denials
- [#215197](https://github.com/openclaw/openclaw/pull/215197) fix: clear old topics when setting automation recipients
- [#215226](https://github.com/openclaw/openclaw/pull/215226) fix(agents): keep progress_card inside Code Mode so cards update with real work
- [#213041](https://github.com/openclaw/openclaw/pull/213041) fix: avoid false live model switch error after accepted session model patch
- [#215274](https://github.com/openclaw/openclaw/pull/215274) fix(workers): retire lost cloud workers during reclaim
- [#215203](https://github.com/openclaw/openclaw/pull/215203) fix: tell TUI users when to pair a disconnected device again
- [#215169](https://github.com/openclaw/openclaw/pull/215169) fix: recover stopped Quick Chat sends after reconnecting
- [#215196](https://github.com/openclaw/openclaw/pull/215196) fix(ios): correct the chat test for nested tool calls during an active turn
- [#215174](https://github.com/openclaw/openclaw/pull/215174) fix: let plugins identify completed CLI turns
- [#159478](https://github.com/openclaw/openclaw/pull/159478) feat: let agents participate selectively in group conversations
- [#215092](https://github.com/openclaw/openclaw/pull/215092) fix: keep questions from paused helpers
- [#215177](https://github.com/openclaw/openclaw/pull/215177) fix(slack): keep forwarded quotes when replying in a thread
- [#215279](https://github.com/openclaw/openclaw/pull/215279) fix: show when saving an API key moves a model to metered billing
- [#215119](https://github.com/openclaw/openclaw/pull/215119) fix(wear): stop turns started on another device before the first reply text
- [#212348](https://github.com/openclaw/openclaw/pull/212348) fix: preserve oMLX image settings and discovered model capabilities
- [#215134](https://github.com/openclaw/openclaw/pull/215134) fix: export meeting notes when the stored summary JSON is unreadable
- [#215146](https://github.com/openclaw/openclaw/pull/215146) fix: keep silent ACP replies out of chat
- [#215152](https://github.com/openclaw/openclaw/pull/215152) fix: extract text from legacy Office downloads
- [#212836](https://github.com/openclaw/openclaw/pull/212836) fix: explain unavailable model discovery without blaming the server
- [#215149](https://github.com/openclaw/openclaw/pull/215149) fix: keep Macs paired with their Gateway after a reboot
- [#212814](https://github.com/openclaw/openclaw/pull/212814) fix: preserve saved vLLM and SGLang limits when rerunning setup
- [#215166](https://github.com/openclaw/openclaw/pull/215166) fix: keep fractions intact when copying chat with the keyboard
- [#215126](https://github.com/openclaw/openclaw/pull/215126) perf(doctor): stop copying whole plugin dependency trees for Doctor contracts
- [#215259](https://github.com/openclaw/openclaw/pull/215259) perf(agents): let the attempt catalog reuse the hook wrappers tools already bound
- [#215239](https://github.com/openclaw/openclaw/pull/215239) docs: correct the PR count in the 2026.12.4 patch release notes
- [#215243](https://github.com/openclaw/openclaw/pull/215243) improve: let agents search the web without a discovery call
- [#215124](https://github.com/openclaw/openclaw/pull/215124) fix: list ElevenLabs voices in large workspaces
- [#215044](https://github.com/openclaw/openclaw/pull/215044) fix(ci): retain native stacks for Telegram worker compiler crashes
- [#215237](https://github.com/openclaw/openclaw/pull/215237) improve(codex): reduce allocations when retaining request context
- [#215241](https://github.com/openclaw/openclaw/pull/215241) fix: observe batched exec completions in process E2E tests
- [#215142](https://github.com/openclaw/openclaw/pull/215142) fix: keep ClawRouter siblings usable after a model policy denial
- [#215150](https://github.com/openclaw/openclaw/pull/215150) fix(update): let the next update replace a trial no Gateway has started
- [#215238](https://github.com/openclaw/openclaw/pull/215238) fix: isolate XDG config in Doctor platform-note tests
- [#205500](https://github.com/openclaw/openclaw/pull/205500) fix(gateway): exclude browser UI pairings from silent-prune clustering
- [#215208](https://github.com/openclaw/openclaw/pull/215208) perf(workers): connect sooner without blocking hello on turn imports
- [#215223](https://github.com/openclaw/openclaw/pull/215223) fix: restore global Search in the mobile drawer
- [#215136](https://github.com/openclaw/openclaw/pull/215136) fix: align effort slider keys and fill in right-to-left layouts
- [#215111](https://github.com/openclaw/openclaw/pull/215111) fix: keep accepted peer reports when a session yields
- [#215216](https://github.com/openclaw/openclaw/pull/215216) fix: keep large chats from blocking Knowledge learning
- [#215112](https://github.com/openclaw/openclaw/pull/215112) fix(browser): release the mouse after a failed drag
- [#215121](https://github.com/openclaw/openclaw/pull/215121) fix: make npm-installed skill tools available
- [#215108](https://github.com/openclaw/openclaw/pull/215108) fix(telegram): keep photos visible in batched replies
- [#215206](https://github.com/openclaw/openclaw/pull/215206) chore(i18n): refresh native locales
- [#215175](https://github.com/openclaw/openclaw/pull/215175) fix(cli): exit agent --local after a completion wake reopens MCP clients
- [#215204](https://github.com/openclaw/openclaw/pull/215204) improve(codex): skip unchanged rollout history between turns
- [#214439](https://github.com/openclaw/openclaw/pull/214439) chore(release): update appcast for 2026.12.4
- [#215199](https://github.com/openclaw/openclaw/pull/215199) perf(workers): warm custody anchor compile cache before launch
- [#215015](https://github.com/openclaw/openclaw/pull/215015) fix(update): keep unchanged ClawHub bundles without fresh consent and show one line per plugin
- [#214631](https://github.com/openclaw/openclaw/pull/214631) feat(worker): interactive approvals, cancellation, and parameter rewrites for placement tool admission
- [#214641](https://github.com/openclaw/openclaw/pull/214641) docs: correct two security audit reference rows that misstate severity and auto-fix
- [#215176](https://github.com/openclaw/openclaw/pull/215176) perf(sqlite): skip unchanged admission snapshots during worker operations
- [#210947](https://github.com/openclaw/openclaw/pull/210947) feat(worker): admit placement tool calls through Gateway before_tool_call hooks
- [#215057](https://github.com/openclaw/openclaw/pull/215057) fix: allow Git-to-stable previews beside another npm install
- [#215170](https://github.com/openclaw/openclaw/pull/215170) chore(ui): refresh control ui locales
- [#215155](https://github.com/openclaw/openclaw/pull/215155) improve: reduce the cost of session search
- [#215144](https://github.com/openclaw/openclaw/pull/215144) fix(update): restore the previous package when a system service does not start
- [#215019](https://github.com/openclaw/openclaw/pull/215019) fix: keep Talk ready when an inactive voice provider has an unresolved secret

#### 🐛 New Issues
- [#215021](https://github.com/openclaw/openclaw/issues/215021) [Bug]: First turn after fresh-state Gateway startup rejects supported `--thinking low` or omits request fields seen after catalog publication `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬5
- [#215202](https://github.com/openclaw/openclaw/issues/215202) [Bug]: Telemetry CLI tests expect a spinner cursor reset with piped stdin `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬4
- [#215404](https://github.com/openclaw/openclaw/issues/215404) [Feature]: Identify which timer fired when a local model request times out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬4
- [#214778](https://github.com/openclaw/openclaw/issues/214778) Android node reconnect keeps presenting a consumed setup-code bootstrap token: selectConnectAuth suppresses the stored node device token while target.bootstrapToken is still set `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `impact:auth-provider` 💬4
- [#214678](https://github.com/openclaw/openclaw/issues/214678) [Bug]: Dreaming consolidation can fall back to append-only when the session store is briefly unavailable (no model call at all) `P2` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦐 gold shrimp` 💬4
- [#214895](https://github.com/openclaw/openclaw/issues/214895) [Bug]: Native Control UI plugin can stay inactive with "Native plugin asset grant unavailable" after install `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#215485](https://github.com/openclaw/openclaw/issues/215485) [Feature]: Let each stored secret be always injected or requested per exec call, and let a call name the ones it needs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬3
- [#215412](https://github.com/openclaw/openclaw/issues/215412) Codex: a chart the agent looks at and attaches is sent twice outside WebChat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#215382](https://github.com/openclaw/openclaw/issues/215382) [Bug]: Control UI stays on the previous chat's skeleton after rapid session switching until reload `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#215125](https://github.com/openclaw/openclaw/issues/215125) [Bug]: A daemon forked by an exec command keeps the session marked "Background work running" and can't be stopped from OpenClaw `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#214996](https://github.com/openclaw/openclaw/issues/214996) [Bug]: SSH sandbox skills upload can hang forever after an abort and block every later sandbox call of the agent (2026.12.1) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#215154](https://github.com/openclaw/openclaw/issues/215154) [Bug]: Mid-turn system-prompt re-commit exceeds the 64KB worker transcript frame cap and kills the turn ("Worker transcript message exceeds the protocol payload limit.") `P1` `clawsweeper:needs-info` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬3
- [#215167](https://github.com/openclaw/openclaw/issues/215167) Knowledge: Memory import can report Done while selected files remain unfinished `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬3
- [#214961](https://github.com/openclaw/openclaw/issues/214961) Codex: a generated picture is attached two or three times when the model also looks at it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#214761](https://github.com/openclaw/openclaw/issues/214761) Pending input re-queued after source-claim failure gets a fresh idempotencyKey, bypassing dedup (one user message injected ~11x) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬3
- [#214742](https://github.com/openclaw/openclaw/issues/214742) [Bug]: Code Mode exec as a JSON function tool runs into whitespace runaways that the freeform (Codex) shape avoids on gpt-6.2-sol `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#214812](https://github.com/openclaw/openclaw/issues/214812) [Bug]: Feishu answers sent with the message tool (Codex harness) skip the streaming card and post as plain messages `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#215551](https://github.com/openclaw/openclaw/issues/215551) Chat Find misses equation symbols produced by KaTeX macros `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#215442](https://github.com/openclaw/openclaw/issues/215442) Update failure: reconcile:abandoned (2026.11.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#215546](https://github.com/openclaw/openclaw/issues/215546) [Bug]: State database stays locked on Android (Termux, native and proot), blocking channels add `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬2
- [#215215](https://github.com/openclaw/openclaw/issues/215215) Gateway child exits silently (exitCode=1) after main-thread stalls in plugin dependency-health scans on Windows `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#215418](https://github.com/openclaw/openclaw/issues/215418) [Feature]: WhatsApp durable ingress does not invoke before_channel_ingress `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬2
- [#215407](https://github.com/openclaw/openclaw/issues/215407) [Bug]: Control UI: 更新版本后显示无法完成此回复 `bug` `regression` `P2` `clawsweeper:needs-info` 💬2
- [#214874](https://github.com/openclaw/openclaw/issues/214874) Waited child reply can fail after successful execution during registry persistence `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬2
- [#215242](https://github.com/openclaw/openclaw/issues/215242) Control UI terminal fails: "failed to load Ghostty WASM | Failed to fetch WASM: 404 Not Found" (2026.12.4) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#215135](https://github.com/openclaw/openclaw/issues/215135) [Bug]: With a managed GitHub identity, gh in agent exec starts a stray D-Bus daemon via keyring lookup `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#215132](https://github.com/openclaw/openclaw/issues/215132) Windows: update status exits before a prepared release activates `P1` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬2
- [#215120](https://github.com/openclaw/openclaw/issues/215120) Managed project clones download every blob: openclaw/openclaw takes 27 min and 21 GB `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#215275](https://github.com/openclaw/openclaw/issues/215275) Update failure: gateway-stop-unverified (2026.11.9) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#215178](https://github.com/openclaw/openclaw/issues/215178) Agent exec isolation: stock Ubuntu's user@.service withholds io; name the system-level fix (follow-up to #212474 / #212662) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#215249](https://github.com/openclaw/openclaw/issues/215249) [Bug]: Tool Search answers "Unknown tool id" for a tool kept out by tools.toolSearch.exclude (direct-tool guidance from #161055 misses it) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#215263](https://github.com/openclaw/openclaw/issues/215263) [Bug]: stored session execution-settings drift mid-turn rejects owner steering ("Execution settings changed during steering preparation") `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#215227](https://github.com/openclaw/openclaw/issues/215227) [Bug]: 2026.12.4 catalog attachment timeout precedes retained-resource shutdown hang on Linux `P2` `clawsweeper:needs-live-repro` `impact:crash-loop` `issue-rating: 🐚 platinum hermit` 💬2
- [#215133](https://github.com/openclaw/openclaw/issues/215133) [Bug]: Ctrl+C copies rendered chat fractions as duplicated digits `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#215252](https://github.com/openclaw/openclaw/issues/215252) [Bug]: llama.cpp model that rejects a reasoning effort silently falls back to thinking off (Qwen4: "supported levels: low, high, xhigh") `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#214758](https://github.com/openclaw/openclaw/issues/214758) [Bug]: resolveStrandedReplyRecovery and completion-handoff fail on ACP harnesses with AgentHarnessPreflightError (toolsAllow restricts native tools) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#215246](https://github.com/openclaw/openclaw/issues/215246) [Bug]: Process E2E completion checks fail after completion debounce `P3` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#215162](https://github.com/openclaw/openclaw/issues/215162) [Bug]: Recovery inventory records two agent owners for one retained database path `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#215005](https://github.com/openclaw/openclaw/issues/215005) [Bug]: Two Gateway tests expect the old media context for text-only image uploads `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬2
- [#215158](https://github.com/openclaw/openclaw/issues/215158) [Bug]: Guided `openclaw onboard` installs and starts a LaunchAgent without asking unless the Quick start lane was chosen `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#214929](https://github.com/openclaw/openclaw/issues/214929) Windows cron integration test intermittently stalls before Gateway readiness `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#214814](https://github.com/openclaw/openclaw/issues/214814) [Feature]: Fork subscription CLI chats with --fork-session so plugin forks read the chat's prompt cache `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#215002](https://github.com/openclaw/openclaw/issues/215002) install.ps1 Git install fails on Windows PowerShell 5.1 with Node below the security patch level `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#214978](https://github.com/openclaw/openclaw/issues/214978) [Bug]: Knowledge in the sidebar opens the default agent, not the agent I have selected `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#214847](https://github.com/openclaw/openclaw/issues/214847) Context-engine compaction retry loses the active task and completed tool result `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬2
- [#214863](https://github.com/openclaw/openclaw/issues/214863) [Bug]: Update notification inconsistent with update channel `bug` `bug:behavior` `clawsweeper:source-repro` `P0` 💬2
- [#214820](https://github.com/openclaw/openclaw/issues/214820) [Bug]: Control UI shows inbound image attachment as Unavailable (404) although the agent received it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#214890](https://github.com/openclaw/openclaw/issues/214890) [Bug]: Codex runtime posts a failure notice when a turn sends a progress message and leaves a detached image_generate running `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#214680](https://github.com/openclaw/openclaw/issues/214680) Native Ollama chat ignores an explicitly configured per-model baseUrl `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬2
- [#214692](https://github.com/openclaw/openclaw/issues/214692) [Bug]: Deleting a Codex-runtime session leaves its Codex thread and rollout in codex-home forever `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#214811](https://github.com/openclaw/openclaw/issues/214811) [Bug]: iOS app: New Session composer omits the model selector until the user interacts with the screen `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#214731](https://github.com/openclaw/openclaw/issues/214731) [Bug]: Codex managed relay's per-turn instructions still cost ~1.2k uncached tokens on every warm request `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#214723](https://github.com/openclaw/openclaw/issues/214723) Update failure: gateway-recovery-verification (2026.12.3) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:security` 💬2
- [#214681](https://github.com/openclaw/openclaw/issues/214681) [Bug]: Codex runtime compaction leaves no boundary in OpenClaw's transcript, so long-lived sessions reload their whole history `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#215579](https://github.com/openclaw/openclaw/issues/215579) PostgreSQL cron restart retry conformance test times out at 210 seconds `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#215575](https://github.com/openclaw/openclaw/issues/215575) Expanded cross-session messages show a divider that is not in the original `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215569](https://github.com/openclaw/openclaw/issues/215569) [Bug]: Windows Store Gateway 2026.11.12 hangs in recursive Skills directory observation `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` `P0` 💬1
- [#215571](https://github.com/openclaw/openclaw/issues/215571) [Bug]: iOS checks device permissions for secondary Gateway connections `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215570](https://github.com/openclaw/openclaw/issues/215570) Closing one state directory can make a sibling auth-profile store appear unreadable `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#215568](https://github.com/openclaw/openclaw/issues/215568) [Bug]: Fresh dashboard chats echo inbound metadata with a small local Qwen model `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#215564](https://github.com/openclaw/openclaw/issues/215564) Whole-session Stop leaves a waiting scheduled cron occurrence queued `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214749](https://github.com/openclaw/openclaw/issues/214749) [Bug]: iOS Subagents badge counts an idle linked chat as working `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#215565](https://github.com/openclaw/openclaw/issues/215565) Claude CLI plugin forks stop when the native conversation disappears at launch `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215531](https://github.com/openclaw/openclaw/issues/215531) ACP cannot reopen saved chats containing an oversized legacy message `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215559](https://github.com/openclaw/openclaw/issues/215559) TUI forgets the remembered chat after a transient startup lookup failure `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215505](https://github.com/openclaw/openclaw/issues/215505) Nightly runtime parity loses its completed core report when restart checks time out `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215446](https://github.com/openclaw/openclaw/issues/215446) [Bug]: Queued explicit Discord auto-thread replies target a system starter `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215118](https://github.com/openclaw/openclaw/issues/215118) Control UI: plugin icons appear late on every page load `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#215555](https://github.com/openclaw/openclaw/issues/215555) Slack first thread mention misses images in earlier replies `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215468](https://github.com/openclaw/openclaw/issues/215468) [Bug]: PostgreSQL queued-final recovery tests exhaust the 90s budget under contention `bug` `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#215254](https://github.com/openclaw/openclaw/issues/215254) [Bug]: Spawn from a completion-resumed turn starts a silently read-only child instead of failing (delegateToolsTo); is the grant meant to be unavailable there? `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#215511](https://github.com/openclaw/openclaw/issues/215511) macOS Swift worker replacement test times out waiting for its cleanup PID `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#215318](https://github.com/openclaw/openclaw/issues/215318) [Bug]: Windows installer activates a deliberately disabled Gateway task `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215537](https://github.com/openclaw/openclaw/issues/215537) PostgreSQL session recall returns too few matches when new messages arrive during search `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#214915](https://github.com/openclaw/openclaw/issues/214915) [Bug]: Codex harness model.call diagnostics report openai-responses for ChatGPT subscription turns `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215128](https://github.com/openclaw/openclaw/issues/215128) [Bug]: Opening a Wear OS reply notification shows the previously selected chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215117](https://github.com/openclaw/openclaw/issues/215117) [Bug]: Bundled plugin icons and activity icons return 404 when the installed files are hard-linked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215494](https://github.com/openclaw/openclaw/issues/215494) Linux desktop cannot save or open SSH Gateways by IPv6 address `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215409](https://github.com/openclaw/openclaw/issues/215409) Historical transcript import permanently deferred: legacy sessions.json has cron parent entries without sessionId (2026.6.6 → 2026.12.4) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215379](https://github.com/openclaw/openclaw/issues/215379) Claude CLI plugin forks drop system instructions added by before_prompt_build `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215138](https://github.com/openclaw/openclaw/issues/215138) Plugin forks on Claude CLI fail when compaction removes the requested checkpoint `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#215541](https://github.com/openclaw/openclaw/issues/215541) First-hop Docker upgrade test runs without an init reaper `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215450](https://github.com/openclaw/openclaw/issues/215450) One-shot retry loses its announcement when the Gateway restarts after the provider reset `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214704](https://github.com/openclaw/openclaw/issues/214704) Bun installer exits with EEXIST when reinstalling the same OpenClaw version `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#215538](https://github.com/openclaw/openclaw/issues/215538) [Bug]: `models status --probe` leaks `openclaw-auth-probe-*` temp dir if `fs.realpath` rejects after `fs.mkdtemp` `bug` `no-stale` `bug:behavior` `P3` 💬1
- [#215148](https://github.com/openclaw/openclaw/issues/215148) Telegram General-topic stale identity recurs through session-entry identity derivation after Doctor merge `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215536](https://github.com/openclaw/openclaw/issues/215536) [Bug]: Knowledge keyword search misses Korean nouns followed by particles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215389](https://github.com/openclaw/openclaw/issues/215389) Linux shell upgrade can report that a stale Gateway failed to stop while systemd is still stopping it `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215512](https://github.com/openclaw/openclaw/issues/215512) macOS Swift tests exhaust the cold-build job budget before saving the build cache `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215394](https://github.com/openclaw/openclaw/issues/215394) [Bug]: WhatsApp ignores an edit that adds the @mention to a group message `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215525](https://github.com/openclaw/openclaw/issues/215525) [Bug]: State schema_meta.app_version is never refreshed after a release migration (the agent DB is), so newer-schema refusals name the wrong writer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215509](https://github.com/openclaw/openclaw/issues/215509) Live runtime token-efficiency report grades functionally failed pairs `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214729](https://github.com/openclaw/openclaw/issues/214729) Doctor misses legacy Gateway services in custom XDG config directories `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215528](https://github.com/openclaw/openclaw/issues/215528) [Bug]: Transcript worker lanes retired after 90 s idle add about 3.6 s before the model call on the next turn (2026.11.8) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#215519](https://github.com/openclaw/openclaw/issues/215519) [Bug]: Snoozed filter misses chats beyond the first sidebar page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#215457](https://github.com/openclaw/openclaw/issues/215457) [Feature]: Load all eight priority Knowledge tools with a 13 KB default budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#215503](https://github.com/openclaw/openclaw/issues/215503) Terminal startup hides the original load failure behind a fallback 404 `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215506](https://github.com/openclaw/openclaw/issues/215506) [Bug]: Talk Voice plugin fails with credential-store-only ElevenLabs key — the credential bridge from #215365 is CLI-local `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215492](https://github.com/openclaw/openclaw/issues/215492) [Feature]: Support NIP-FA agent grants for NIP-FI Buzz relays `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#215508](https://github.com/openclaw/openclaw/issues/215508) macOS Swift deadline snapshot can lose stacks for a late test profile `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215516](https://github.com/openclaw/openclaw/issues/215516) CI: historical package-to-Git deferred-receipt test fails on main `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215431](https://github.com/openclaw/openclaw/issues/215431) [Bug]: Chat Find retains a JSON reply but leaves its source-only match hidden `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215414](https://github.com/openclaw/openclaw/issues/215414) macOS npm installer exits 1 after upgrading with a separate Gateway config `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#215325](https://github.com/openclaw/openclaw/issues/215325) Chat messages fail while another session is cloning the same project `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215502](https://github.com/openclaw/openclaw/issues/215502) [Docs Bug]: Workboard docs say a failed worker start blocks the card, but a pre-claim refusal leaves it ready and retried every pass `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214971](https://github.com/openclaw/openclaw/issues/214971) Publish PR: publication task records the published commit as its base, so My GitHub can't publish after a failed shared attempt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#215438](https://github.com/openclaw/openclaw/issues/215438) Antigravity loses screenshots uploaded while another model is selected `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215035](https://github.com/openclaw/openclaw/issues/215035) [Bug]: Plugins cannot identify which run a background command resumes after restart `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#215423](https://github.com/openclaw/openclaw/issues/215423) Incognito memory publication privacy test expects a stale payload shape `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#215264](https://github.com/openclaw/openclaw/issues/215264) [Bug]: ambient-group watches saturate idle agent:main:main system-event queue (MAX_EVENTS=20) when dmScope="per-channel-peer" and heartbeat=null `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#215483](https://github.com/openclaw/openclaw/issues/215483) Code Mode worker defines `nodes` and `skills` globals even when those tools are not enabled for the agent `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215452](https://github.com/openclaw/openclaw/issues/215452) macOS Quick Chat runs a retried prompt twice after editing another conversation’s draft `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214806](https://github.com/openclaw/openclaw/issues/214806) [Bug]: Codex-presented tool names (exec_command, mcp__<server>__<tool>) refused in automation toolsAllow `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215286](https://github.com/openclaw/openclaw/issues/215286) [Bug]: Discord slash replies ignore mediaMaxMb for GIF attachments `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215421](https://github.com/openclaw/openclaw/issues/215421) Home and End do not navigate less in tmux-typed PTYs `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215439](https://github.com/openclaw/openclaw/issues/215439) [Bug]: Fork from here drops PDF attachments from the restored composer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215478](https://github.com/openclaw/openclaw/issues/215478) [Bug]: Windows Companion desktop pet quick-reply composer ignores IME (CJK input impossible) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#215473](https://github.com/openclaw/openclaw/issues/215473) Media: HWPX attachments are saved with a .zip extension (missing Korean office mime mappings) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215429](https://github.com/openclaw/openclaw/issues/215429) video_generate downgrades xAI Video 1.5 Lite 1080P requests to 720p `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215413](https://github.com/openclaw/openclaw/issues/215413) [Bug]: Android notifies an admin about every visible session's replies, including other users' agents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215352](https://github.com/openclaw/openclaw/issues/215352) voice-call: classic Twilio inbound transcript reaches plugin but automatic reply fails before inference `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215055](https://github.com/openclaw/openclaw/issues/215055) [Bug]: models status reports unsupported-codex-runtime-provider for a native-command custom provider that runs on Codex `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215000](https://github.com/openclaw/openclaw/issues/215000) [Bug]: WhatsApp `allowFrom: ["*"]` lets anyone in a group approve exec requests `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215330](https://github.com/openclaw/openclaw/issues/215330) [Bug]: Release validation times out during large SQLite inspection copies (fixed 180s deadline) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `P0` 💬1
- [#215220](https://github.com/openclaw/openclaw/issues/215220) Gateway fails a turn on a temporary backup-model error after an idle model pin `P2` `clawsweeper:source-repro` `impact:session-state` `impact:auth-provider` 💬1
- [#215296](https://github.com/openclaw/openclaw/issues/215296) [Bug]: Chrome link-start keyboard selection copies chat fractions as stacked digits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215445](https://github.com/openclaw/openclaw/issues/215445) llama.cpp cache refill can query an existing memory index with replacement GGUF weights `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#215172](https://github.com/openclaw/openclaw/issues/215172) Wear OS repeatedly offers to resend a notification reply while its original chat is offline `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#215434](https://github.com/openclaw/openclaw/issues/215434) Workboard card reading position drifts by 2px on each reload `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#214994](https://github.com/openclaw/openclaw/issues/214994) Plugin waitForRun times out after the Gateway records a child’s restart interruption `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#215422](https://github.com/openclaw/openclaw/issues/215422) Doctor service authority tests fail with an inherited XDG config directory `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215383](https://github.com/openclaw/openclaw/issues/215383) WhatsApp text messages lose the ad referral title, description, and URL `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#215424](https://github.com/openclaw/openclaw/issues/215424) [Bug]: Embedded prompts omit ClawHub guidance for an available message tool `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#215374](https://github.com/openclaw/openclaw/issues/215374) Successful automatic-restart upgrade checks fail to publish diagnostics `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215369](https://github.com/openclaw/openclaw/issues/215369) [Bug]: Failed chat refresh loses the unsent draft during prompt recall `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215113](https://github.com/openclaw/openclaw/issues/215113) Switching a watcher to run once replays its last observation and disables it `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215309](https://github.com/openclaw/openclaw/issues/215309) [Bug]: TUI drops a session-picker choice when startup restores the remembered chat `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#215043](https://github.com/openclaw/openclaw/issues/215043) [Bug]: Control UI Find misses symbols in rendered equations `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215271](https://github.com/openclaw/openclaw/issues/215271) [Bug]: Internal memory allowance ignores parent-only cgroup limits `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215399](https://github.com/openclaw/openclaw/issues/215399) Telegram automation keeps its old topic after selecting a new topic-qualified recipient `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215262](https://github.com/openclaw/openclaw/issues/215262) [Bug]: openclaw attach loopback MCP server-session grant omits requesterOrigin, breaking sessions_send(mode="steer") `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#215402](https://github.com/openclaw/openclaw/issues/215402) [Bug]: message tool lists every bound channel's actions without saying which channel supports which, so agents call WhatsApp read/member-info `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215145](https://github.com/openclaw/openclaw/issues/215145) ElevenLabs TTS still advertises the retired monolingual v1 model `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#215334](https://github.com/openclaw/openclaw/issues/215334) Telegram loses the second photo in batched replies from another private chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215351](https://github.com/openclaw/openclaw/issues/215351) [Bug]: ElevenLabs voice listing ignores an API key saved with models auth `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#215354](https://github.com/openclaw/openclaw/issues/215354) ACP cannot reopen a Claude CLI chat when an older history page ends at a legacy message `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#215290](https://github.com/openclaw/openclaw/issues/215290) [Bug]: native desktop app pairings still prune each other — #205500's silent-prune exclusion omits openclaw-macos/openclaw-linux `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#215397](https://github.com/openclaw/openclaw/issues/215397) [Feature]: Control UI: dedicated keyboard shortcut to move focus to the chat composer `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#215261](https://github.com/openclaw/openclaw/issues/215261) Wear OS silently drops the failure of a reply sent from a notification `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#215257](https://github.com/openclaw/openclaw/issues/215257) Android release qualification waits for pairing without confirming the connection `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215083](https://github.com/openclaw/openclaw/issues/215083) [Bug]: Updates failures lose the requested version and recovery guidance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214976](https://github.com/openclaw/openclaw/issues/214976) Doctor remains blocked after explicit lock recovery when a Gateway container stops during restoration `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215280](https://github.com/openclaw/openclaw/issues/215280) view_image omits Ollama bearer when the vision URL is inherited `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215373](https://github.com/openclaw/openclaw/issues/215373) [Bug]: parse5 8.1.1 update fails the Control UI build on duplicate dependency identities `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215268](https://github.com/openclaw/openclaw/issues/215268) Avatar recovery E2E times out after the HTTP authorization transport change `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215234](https://github.com/openclaw/openclaw/issues/215234) [Bug]: Codex image generation skips the agent's provider-derived chat model `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#215269](https://github.com/openclaw/openclaw/issues/215269) Run now deletes armed exit-triggered automations and cancels watched commands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215360](https://github.com/openclaw/openclaw/issues/215360) [Bug]: Discord channels fail to start: host SDK prewarm in plugin-sdk-native-resolver rethrows ERR_REQUIRE_ESM_RACE_CONDITION `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215358](https://github.com/openclaw/openclaw/issues/215358) Control UI: the chat transcript request waits behind off-screen calls on load `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#215219](https://github.com/openclaw/openclaw/issues/215219) Node auto-update hides database inspection errors behind a migration warning `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215051](https://github.com/openclaw/openclaw/issues/215051) [Bug]: Plugin-owned child completion notices can be delivered twice `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-info` 💬1
- [#215293](https://github.com/openclaw/openclaw/issues/215293) Deepgram proxy transcription requires an unrelated API key even with a working bearer `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215343](https://github.com/openclaw/openclaw/issues/215343) Shell installer upgrades can fail during Gateway startup maintenance `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215347](https://github.com/openclaw/openclaw/issues/215347) [Bug]: quarantined MEMORY.md/USER.md provenance cannot be reset once the recorded file hash is stale `P2` `impact:session-state` 💬1
- [#214901](https://github.com/openclaw/openclaw/issues/214901) Memory search uses another agent’s llama.cpp embedding model after it searches `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#215247](https://github.com/openclaw/openclaw/issues/215247) [Bug]: Chat Find leaves equation matches hidden inside table cells `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215060](https://github.com/openclaw/openclaw/issues/215060) [Bug]: Codex inference relay logs 'HTTP relay failed stage=response reason=aborted' on every turn when the client closes after response.completed `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215212](https://github.com/openclaw/openclaw/issues/215212) Discord slash replies lose their caption and files above 10 attachments `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214941](https://github.com/openclaw/openclaw/issues/214941) macOS Quick Chat can change the wrong conversation’s model after reconnecting `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#215233](https://github.com/openclaw/openclaw/issues/215233) Doctor platform-note tests miss Linux service fixtures `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215207](https://github.com/openclaw/openclaw/issues/215207) Editing a busy interval watcher retains its old admission retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215096](https://github.com/openclaw/openclaw/issues/215096) Windows: stopping the Gateway immediately after install fails during its own startup maintenance `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215157](https://github.com/openclaw/openclaw/issues/215157) [Bug]: Retargeting a Telegram automation with a remembered recipient keeps its old topic `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215147](https://github.com/openclaw/openclaw/issues/215147) TUI device-token mismatch hint leaves out pairing again if rotation does not restore the connection `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215106](https://github.com/openclaw/openclaw/issues/215106) [Bug]: Linux Quick Chat repeats a timeout when retrying a stopped send after losing its acknowledgment `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215292](https://github.com/openclaw/openclaw/issues/215292) Docker Compose install does not activate agent-exec CPU/IO cgroup isolation `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#215288](https://github.com/openclaw/openclaw/issues/215288) [Bug]: A corrupt retained-npm marker aborts the whole retained plugin cleanup and leaves healthy generations on disk `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#215114](https://github.com/openclaw/openclaw/issues/215114) [Bug]: agent_end plugins receive no completedTurn on CLI backends `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214990](https://github.com/openclaw/openclaw/issues/214990) [Bug]: Paused child loses its request for instructions when parent delivery is refused `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#215153](https://github.com/openclaw/openclaw/issues/215153) [Bug]: Slack loses forwarded quotes with notes in thread context `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215078](https://github.com/openclaw/openclaw/issues/215078) Wear OS: Abort run is missing before the first reply text for turns started on another device `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215037](https://github.com/openclaw/openclaw/issues/215037) [Bug]: transcripts.summary throws on a malformed summary_json and blocks the whole session export including the intact markdown `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#215063](https://github.com/openclaw/openclaw/issues/215063) [Bug]: acpx harness concatenates every assistant text segment of an ACP turn, so per-segment NO_REPLY becomes visible "NO_REPLYNO_REPLY…" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215127](https://github.com/openclaw/openclaw/issues/215127) web_fetch returns raw bytes for legacy Excel downloads served as application/x-cfb `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214869](https://github.com/openclaw/openclaw/issues/214869) macOS app creates a new device identity after reboot, forcing re-pairing every restart `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#215278](https://github.com/openclaw/openclaw/issues/215278) [Bug]: Gateway freezes when an admin agent conversation starts: inference check loads every plugin `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215272](https://github.com/openclaw/openclaw/issues/215272) Landlock-confined node workers fail on RHEL-family runtimes: OpenSSL cannot read /etc/pki/tls/openssl.cnf `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#215253](https://github.com/openclaw/openclaw/issues/215253) [Feature]: Android app: show streamed reasoning in chat (expandable, like Control UI) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#215182](https://github.com/openclaw/openclaw/issues/215182) [Bug]: Offline Doctor exits with path-based agent DB quarantine still active (a257c0f) and the version 2026.110.11 (a257c0f) `bug` `bug:crash` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#215159](https://github.com/openclaw/openclaw/issues/215159) [Bug]: Managed llama.cpp onboarding downloads the local embedding model but leaves memory search on OpenAI, and the memory step cannot select it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#215250](https://github.com/openclaw/openclaw/issues/215250) [Bug]: onepassword minimal environment omits USER, breaking op on Google OS Login/NSS-only Linux users `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215214](https://github.com/openclaw/openclaw/issues/215214) Wear OS notification cannot resend a reply after another client clears the chat queue `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#215093](https://github.com/openclaw/openclaw/issues/215093) [Bug]: Windows gateway uninstall reports success while a Startup Gateway with missing gateway.cmd keeps running `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#215105](https://github.com/openclaw/openclaw/issues/215105) [Bug]: ElevenLabs voice listing fails for workspaces with more than 500 voices `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215240](https://github.com/openclaw/openclaw/issues/215240) Process E2E tests miss batched exec completion receipts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215012](https://github.com/openclaw/openclaw/issues/215012) [Bug]: `openclaw dashboard --json` prints the shared Gateway token and plaintext password `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#214851](https://github.com/openclaw/openclaw/issues/214851) [Bug]: Control UI, macOS and Telegram exec approvals don't say which env vars the command overrides `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#215090](https://github.com/openclaw/openclaw/issues/215090) Control UI: Effort slider arrow keys oppose pointer direction in RTL `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214995](https://github.com/openclaw/openclaw/issues/214995) sessions_yield drops an accepted message from another session `bug` `P1` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#215080](https://github.com/openclaw/openclaw/issues/215080) Browser drag timeout leaves the mouse button pressed `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214857](https://github.com/openclaw/openclaw/issues/214857) [Bug]: `openclaw security audit` doesn't report delegated administration (`tools.openclaw.autoApproveChanges` / Full Access) `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#215099](https://github.com/openclaw/openclaw/issues/215099) [Bug]: Skills still show npm tools missing after a successful install `clawsweeper:source-repro` `P0` `issue-rating: 🦞 diamond lobster` `impact:ux-release-blocker` 💬1
- [#214838](https://github.com/openclaw/openclaw/issues/214838) [Bug]: `openclaw pairing approve` makes the approved sender the command owner without asking `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215103](https://github.com/openclaw/openclaw/issues/215103) Telegram drops replied-to photos when text messages are batched `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215209](https://github.com/openclaw/openclaw/issues/215209) memory-provenance: MEMORY.md/USER.md quarantine is unrecoverable after owner edits (fileHash not checked) `P2` `impact:session-state` `impact:ux-friction` 💬1
- [#215187](https://github.com/openclaw/openclaw/issues/215187) [Bug]: Subagent completion wakes make a parent post replies the user did not need `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#215194](https://github.com/openclaw/openclaw/issues/215194) [Bug]: Compaction summaries can switch to another language, and the agent's next replies follow `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `impact:session-state` 💬1
- [#215192](https://github.com/openclaw/openclaw/issues/215192) [Bug]: In a Linux sandbox that restricts signals or process visibility, local model services wedge and openclaw health times out `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215189](https://github.com/openclaw/openclaw/issues/215189) [Bug]: A waiting reply's progress-card handoff (adoptProgressDraft) is dropped on two delivery paths `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215168](https://github.com/openclaw/openclaw/issues/215168) [Bug]: Browser Realtime Talk drops the page context attached to a plugin conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215161](https://github.com/openclaw/openclaw/issues/215161) [Bug]: Listing recent messages fails for retained sessions after agent removal `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214959](https://github.com/openclaw/openclaw/issues/214959) Git-to-stable dry-run refuses an unrelated npm installation `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#214992](https://github.com/openclaw/openclaw/issues/214992) [Bug]: talk.catalog stuck on "warming" when an inactive realtime provider has an unresolved SecretRef (2026.12.4) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215061](https://github.com/openclaw/openclaw/issues/215061) Replacing a waiting reminder’s active hours can discard its required notification `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214998](https://github.com/openclaw/openclaw/issues/214998) Named Anthropic connection check rejects the configured working key `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215116](https://github.com/openclaw/openclaw/issues/215116) [Bug]: Dashboard turn marked done after stopReason="length" with only a progress announcement (2026.12.3) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#215068](https://github.com/openclaw/openclaw/issues/215068) [Bug]: A 7 MiB GIF drops an entire Discord slash-command reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214913](https://github.com/openclaw/openclaw/issues/214913) Forked ACP chats lose screenshots from earlier turns `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214952](https://github.com/openclaw/openclaw/issues/214952) Code Mode exec reaches the shell handler when restoring a direct-tool pin after restart `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214991](https://github.com/openclaw/openclaw/issues/214991) [Bug]: Voice-call `skipSignatureVerification` isn't reported by `openclaw security audit` `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#214735](https://github.com/openclaw/openclaw/issues/214735) Node auto-update never prunes ~/.openclaw/node-runtime/releases (18 releases, 11 GB on a node-only host; breaks backup create) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214781](https://github.com/openclaw/openclaw/issues/214781) [Bug]: Failed Wear OS notification replies lose the submitted text `P2` `clawsweeper:source-repro` `impact:data-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214993](https://github.com/openclaw/openclaw/issues/214993) Re-enabled one-shot reminders lose required delivery after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214966](https://github.com/openclaw/openclaw/issues/214966) Chat model picker selects an offscreen result after refining a scrolled search `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215140](https://github.com/openclaw/openclaw/issues/215140) macOS node exec rejects a standalone Python script before requesting approval `P2` `impact:ux-friction` 💬1
- [#214787](https://github.com/openclaw/openclaw/issues/214787) Control UI: queued messages lose the Steer action after Gateway handoff `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#215095](https://github.com/openclaw/openclaw/issues/215095) [Bug]: Together replies that end with finish_reason "eos" fail with "OpenClaw couldn't finish this reply" `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#214844](https://github.com/openclaw/openclaw/issues/214844) [Bug]: 2026.12.2 Feishu upgrade survivor fails at webhook migration preflight `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#215109](https://github.com/openclaw/openclaw/issues/215109) [Feature]: Add an opt-in “Use pointer cursors” setting to the Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#215104](https://github.com/openclaw/openclaw/issues/215104) Skill Workshop: bind archive requests to the revision the caller reviewed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#215102](https://github.com/openclaw/openclaw/issues/215102) [Bug]: iOS chat text shows through the session title while scrolling `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#214934](https://github.com/openclaw/openclaw/issues/214934) [Bug]: TUI replaces a chat selected before the Gateway connects `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215040](https://github.com/openclaw/openclaw/issues/215040) Windows: update staging stalls for 40+ minutes with slow filesystem operations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#215034](https://github.com/openclaw/openclaw/issues/215034) [Bug]: An approved scope upgrade locks out a device whose waitUpgrade socket dropped `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#214939](https://github.com/openclaw/openclaw/issues/214939) [Bug]: A chat refresh loses the original selected through Replying to `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#214997](https://github.com/openclaw/openclaw/issues/214997) iOS chat shows consecutive tool calls as separate rows while a reply streams `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215073](https://github.com/openclaw/openclaw/issues/215073) [Feature]: Make fast mode auto treat automation runs (cron, heartbeat, hooks) as past the cutoff `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214942](https://github.com/openclaw/openclaw/issues/214942) macOS Quick Chat loses a caption edit on quit while a screenshot send is pending `bug` `P2` `clawsweeper:source-repro` `impact:data-loss` 💬1
- [#214835](https://github.com/openclaw/openclaw/issues/214835) [Bug]: Discord and Slack exec approval cards hide the end of long commands, with no way to see the full text `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#215056](https://github.com/openclaw/openclaw/issues/215056) Codex agent_end omits an accepted mid-turn message in shared chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214649](https://github.com/openclaw/openclaw/issues/214649) Linux installer skips Doctor when the config path is set only in the runtime .env `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214949](https://github.com/openclaw/openclaw/issues/214949) [Bug]: Live model discovery ignores models.providers.<id>.request.proxy `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215027](https://github.com/openclaw/openclaw/issues/215027) [Bug]: iOS permission prompts for Contacts, Location, Calendars and Motion don't say the data goes to the Gateway and AI provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#214859](https://github.com/openclaw/openclaw/issues/214859) [Bug]: `openclaw webhooks gmail setup` prints the hooks token and push token `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215023](https://github.com/openclaw/openclaw/issues/215023) [Bug]: "Token missing" error suggests `doctor --generate-gateway-token`, which does nothing when a token exists `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#215016](https://github.com/openclaw/openclaw/issues/215016) [Bug]: Assistant-media endpoint still accepts the Gateway token as `?token=` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#215036](https://github.com/openclaw/openclaw/issues/215036) [Bug]: doctor --fix stops the reserved incognito key repair on one malformed tui.lastSession row and skips every later session repair `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#215009](https://github.com/openclaw/openclaw/issues/215009) [Bug]: `openclaw nodes pending` doesn't show which commands a node is asking for `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214842](https://github.com/openclaw/openclaw/issues/214842) Forking an unchanged Codex conversation can fail after cached metadata is evicted `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#215006](https://github.com/openclaw/openclaw/issues/215006) [Bug]: iOS and Android approval cards don't show the approval scope (standing grants, message recipients, payments) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#214887](https://github.com/openclaw/openclaw/issues/214887) Control UI: Replying to leaves an MCP App workspace without revealing the original `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214803](https://github.com/openclaw/openclaw/issues/214803) [Bug]: Replying to does not reveal the original message in split Dashboard `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214809](https://github.com/openclaw/openclaw/issues/214809) CI: catalog-retirement test expects replacement policy before publication `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214999](https://github.com/openclaw/openclaw/issues/214999) Codex harness: credentialed commands run in native shell and fail because gateway_exec's guidance is deferred `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214972](https://github.com/openclaw/openclaw/issues/214972) [Bug]: store-backed SecretRef for the web_search provider key breaks brave search with a generic provider_error (2026.12.3) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:auth-provider` 💬1
- [#214666](https://github.com/openclaw/openclaw/issues/214666) [Bug]: Codex-runtime replies that link a file as sandbox:/path never deliver the file `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214933](https://github.com/openclaw/openclaw/issues/214933) Ollama image descriptions omit the configured bearer on a separate vision endpoint `bug` `P2` `clawsweeper:source-repro` `impact:auth-provider` 💬1
- [#214755](https://github.com/openclaw/openclaw/issues/214755) Control UI: progress pill's running-status spinner badge reads as a glitch at phone size `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214937](https://github.com/openclaw/openclaw/issues/214937) Claude CLI fork loses the pasted screenshot when the parent conversation is missing `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#214917](https://github.com/openclaw/openclaw/issues/214917) Current-session reminders can announce hours late after a Gateway restart `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214634](https://github.com/openclaw/openclaw/issues/214634) Discord slash command replies longer than 2,000 characters are sent as one oversized message when `textChunkLimit` is above 2,000 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214973](https://github.com/openclaw/openclaw/issues/214973) Scheduled dependency checks report five unused exports on main `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214967](https://github.com/openclaw/openclaw/issues/214967) feat: allow human-approved exact-version custodian updates on the September release line `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#214974](https://github.com/openclaw/openclaw/issues/214974) [Feature]: Add a Built-in Agent Self-Improvement and Long-Term Memory System `enhancement` `P3` 💬1
- [#214882](https://github.com/openclaw/openclaw/issues/214882) Gateway can refuse the main agent after a crash when its workspace is unset `bug` `P1` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#214880](https://github.com/openclaw/openclaw/issues/214880) [Bug]: Queued Discord auto-thread answers reference the thread’s own starter `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214645](https://github.com/openclaw/openclaw/issues/214645) One-shot reminder is suppressed as stale after clearing its active hours `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214808](https://github.com/openclaw/openclaw/issues/214808) gateway uninstall leaves the Linux unit behind when the shell lacks the manager’s XDG_CONFIG_HOME `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214957](https://github.com/openclaw/openclaw/issues/214957) [Bug]: Discord voice hand-off on claude-cli backend never gets talk_voice (in-call voice change unavailable) `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#214953](https://github.com/openclaw/openclaw/issues/214953) [Feature]: WhatsApp: keep retrying recoverable connection failures with bounded backoff. `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#214955](https://github.com/openclaw/openclaw/issues/214955) [Feature]: Persistent warm MCP bridge daemon for ACPX plugin-tools and openclaw-tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214823](https://github.com/openclaw/openclaw/issues/214823) [Bug]: Overlapping health polls prevent reconnecting a silently stalled Gateway connection `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214931](https://github.com/openclaw/openclaw/issues/214931) iOS Files uses unnecessary CPU when previewing and sharing workspace images `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214792](https://github.com/openclaw/openclaw/issues/214792) Linux installer upgrades fail in Doctor while the replacement Gateway migrates state `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#214822](https://github.com/openclaw/openclaw/issues/214822) [Bug]: WhatsApp drops unread group context after a blocked reply `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214719](https://github.com/openclaw/openclaw/issues/214719) [Bug]: operator.cron owners cannot list or open their own automations in the Control UI without operator.read `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#214918](https://github.com/openclaw/openclaw/issues/214918) Successful post-turn maintenance logs source-claim failed during retirement `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214922](https://github.com/openclaw/openclaw/issues/214922) [Bug]: update restore cannot roll back a PostgreSQL install that never recorded an update run `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214921](https://github.com/openclaw/openclaw/issues/214921) [Bug]: update finish does not record update history when shared state is on PostgreSQL `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214919](https://github.com/openclaw/openclaw/issues/214919) [Bug]: Control UI CSS has only 192 B left below its fixed budget `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🦪 silver shellfish` 💬1
- [#214786](https://github.com/openclaw/openclaw/issues/214786) Plugin hot reload rejects a valid replacement after its manifest default changes `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214903](https://github.com/openclaw/openclaw/issues/214903) [Bug]: Browser Talk (agent-consult) persists raw internal wrapper as role=user (provenance=null) and duplicates every assistant reply in main transcript `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214904](https://github.com/openclaw/openclaw/issues/214904) [Bug]: Persistent-session agentTurn automations persist duplicate identical assistant messages (model reply + synthetic automation-result) `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#214879](https://github.com/openclaw/openclaw/issues/214879) 2026.12.1: update repair completes Doctor, fails finalize:plugins with lease loss and offline-maintenance errors; Gateway later healthy `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#214909](https://github.com/openclaw/openclaw/issues/214909) Chat and CLI usage summaries show small nonzero costs as `$0.0000` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214721](https://github.com/openclaw/openclaw/issues/214721) [Bug]: WhatsApp group reply quoting a different inbound message is delivered but not mirrored to the transcript `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214905](https://github.com/openclaw/openclaw/issues/214905) [Bug]: iOS app renders internal_system /hooks/agent completion events as centered gray plain text with raw unparsed markdown `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214802](https://github.com/openclaw/openclaw/issues/214802) [Bug]: Antigravity chats send a single uploaded image twice `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#214891](https://github.com/openclaw/openclaw/issues/214891) QA live runtime parity exhausts its 45-minute budget before restart coverage and reporting `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#214652](https://github.com/openclaw/openclaw/issues/214652) [Bug]: Recovery restart preflight loads a retired external Signal instance after failed rollback `P1` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#214893](https://github.com/openclaw/openclaw/issues/214893) PostgreSQL scheduled qualification has a long pg17 shard tail `P3` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#214892](https://github.com/openclaw/openclaw/issues/214892) macOS Swift deadline diagnostics repeat across suites and delay job completion `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬1
- [#214817](https://github.com/openclaw/openclaw/issues/214817) [Feature]: Filesystem storage locations: optional volume identity check (e.g. `expectVolumeUuid`) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214884](https://github.com/openclaw/openclaw/issues/214884) [Feature]: BytePlus catalog is missing current ModelArk models, and DeepSeek V4 rows use DeepSeek's own prices `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#214797](https://github.com/openclaw/openclaw/issues/214797) Subagent loses its staged attachment while resuming after a Gateway crash `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#214736](https://github.com/openclaw/openclaw/issues/214736) [Bug]: LINE can't send local files: replies and message sends fail with "requires a public HTTPS URL" even with gateway.publicOrigin set `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214821](https://github.com/openclaw/openclaw/issues/214821) [Bug]: Grok Imagine Video 1.5 rejects prompt-only generation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#214853](https://github.com/openclaw/openclaw/issues/214853) [Bug]: Regional native endpoints lose catalog route support and model compat across multi-region providers `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:auth-provider` 💬1
- [#214753](https://github.com/openclaw/openclaw/issues/214753) [Bug]: Forwarded Slack root images are missing from the first mentioned thread reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214839](https://github.com/openclaw/openclaw/issues/214839) [Bug]: Local model service startup diagnostics redact ports and file names `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#214810](https://github.com/openclaw/openclaw/issues/214810) [Bug]: Wear OS notification replies can go to the wrong Gateway after switching the phone `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#214728](https://github.com/openclaw/openclaw/issues/214728) TUI refuses the next prompt after queued work finishes while disconnected `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214733](https://github.com/openclaw/openclaw/issues/214733) Restart catch-up announces expired one-shot reminders more than three hours late `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214673](https://github.com/openclaw/openclaw/issues/214673) [Bug]: Rescheduling a queued automation emits misleading failure and retry instructions `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#214782](https://github.com/openclaw/openclaw/issues/214782) iOS: typing resumes late after closing the Add menu `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#214716](https://github.com/openclaw/openclaw/issues/214716) [Bug]: Linux Quick Chat cannot recover a saved reply after a long prompt `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214654](https://github.com/openclaw/openclaw/issues/214654) [Bug]: Fresh Slack DM history drops rich-text details `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#214763](https://github.com/openclaw/openclaw/issues/214763) Ollama image descriptions use the chat bearer when both models share a proxy URL `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214800](https://github.com/openclaw/openclaw/issues/214800) [Bug]: iOS Talk can lose a reply that finishes before acknowledgment `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#214780](https://github.com/openclaw/openclaw/issues/214780) [Bug]: iOS chat uses excessive memory when opening long conversations `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#214764](https://github.com/openclaw/openclaw/issues/214764) Update rollback tests inherit an unrelated XDG config directory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214700](https://github.com/openclaw/openclaw/issues/214700) [Bug]: Chat Find leaves matching labels in wide inline equations offscreen `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214756](https://github.com/openclaw/openclaw/issues/214756) [Bug]: Control UI Compose keeps defaulting to deleted device in user_preferences (new-session.v1:main) `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#214754](https://github.com/openclaw/openclaw/issues/214754) [Bug]: Session-scoped browser calls fail with "missing scope: operator.read" when the host has no detectable browser `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214629](https://github.com/openclaw/openclaw/issues/214629) [Bug]: iOS message search is slow after typing stops `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214744](https://github.com/openclaw/openclaw/issues/214744) [Bug]: Control UI side-panel PDF preview re-downloads the same file on every attachment model update `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214732](https://github.com/openclaw/openclaw/issues/214732) [Bug]: Exact automation allowlist rejects callable native Codex app read tools at creation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#214741](https://github.com/openclaw/openclaw/issues/214741) [Feature]: Support provider-hosted web search through the public SDK for custom model providers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214734](https://github.com/openclaw/openclaw/issues/214734) [Feature]: Optional fixed reply for WhatsApp DMs that dmPolicy allowlist blocks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#214691](https://github.com/openclaw/openclaw/issues/214691) Workboard clean worktree cleanup runs before the worker releases its run lease `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214738](https://github.com/openclaw/openclaw/issues/214738) WhatsApp newline chunk mode drops a space from inline code when a long paragraph is split inside it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214737](https://github.com/openclaw/openclaw/issues/214737) [Feature]: WhatsApp support deleting the bot's own sent messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#214720](https://github.com/openclaw/openclaw/issues/214720) [Bug]: Message-tool sends to another chat log "Final source reply was delivered but could not be mirrored", with no reason `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214656](https://github.com/openclaw/openclaw/issues/214656) plugins.reload reports no restart while a canonical SQLite worker URL keeps old code `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#214665](https://github.com/openclaw/openclaw/issues/214665) [Bug]: Chat Copy joins a display equation to the following paragraph `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214718](https://github.com/openclaw/openclaw/issues/214718) [Bug]: SMS replies sent with the message tool never reach chat history `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214659](https://github.com/openclaw/openclaw/issues/214659) [Bug]: Concurrent auth refresh can block agent recovery after a Gateway restart `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214708](https://github.com/openclaw/openclaw/issues/214708) [Bug]: Codex threads expose every connected ChatGPT app when codexPlugins is omitted, despite the documented opt-in default `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#214714](https://github.com/openclaw/openclaw/issues/214714) [Bug]: Latest assistant turn block renders without avatar or timestamp footer in Control UI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214643](https://github.com/openclaw/openclaw/issues/214643) Control UI loses an older search result when switching tabs during history loading `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214706](https://github.com/openclaw/openclaw/issues/214706) Codex runtime reports a nonexistent model as "needs a newer Codex" `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#214701](https://github.com/openclaw/openclaw/issues/214701) [Bug]: LINE answers on the Codex harness go out as paid pushes instead of with the event's reply token `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#214702](https://github.com/openclaw/openclaw/issues/214702) ACP reconnect omits tools that start and finish while the whole turn is offline `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#215285](https://github.com/openclaw/openclaw/issues/215285) Release tooling: review plugin npm scanner rollout blocking beta.3 artifact seal
- [#214975](https://github.com/openclaw/openclaw/issues/214975) [Bug]: Knowledge in the sidebar opens the default agent, not the agent I have selected

#### 🔒 Closed Issues
- [#128140](https://github.com/openclaw/openclaw/issues/128140) memory_search tool always times out (15s) while CLI openclaw memory search works fine
- [#138528](https://github.com/openclaw/openclaw/issues/138528) Stuck-session recovery discards the blocked_tool_call classification at abort(), so a cron run killed by the exec-approval gate reports no cause (run history: "cron isolated agent run aborted"; chat alert: "Check automation history for details.")
- [#211931](https://github.com/openclaw/openclaw/issues/211931) [Bug]: Control-UI initiated update fails with no-target ("No Git release is available for this channel") on npm installs; CLI path works
- [#164972](https://github.com/openclaw/openclaw/issues/164972) [Bug]: claude-cli multi-agent teams: end-to-end matrix under visibility agent/tree/all (clarification, follow-up and parent context all break; failures look like success)
- [#166583](https://github.com/openclaw/openclaw/issues/166583) WhatsApp DM final reply is never sent when streaming.block.enabled is false (2026.9.8): stays in pending-final custody and restart recovery replaces it with the "couldn't confirm" notice
- [#128809](https://github.com/openclaw/openclaw/issues/128809) Slack socket-mode: reconnects leak sockets up to Slack's 10-connection cap; half-open connections die silently with no reconnect and no logs
- [#152659](https://github.com/openclaw/openclaw/issues/152659) Session creation fails as 'session writer claim changed before transcript persistence' — real cause is an auth-resolution failure, masked
- [#205386](https://github.com/openclaw/openclaw/issues/205386) [Bug]: sessions_search without sessionKey fails with "Session search scope changed while reading" on a busy gateway (2026.11.7)
- [#152296](https://github.com/openclaw/openclaw/issues/152296) [Bug]: After Gateway recovery, openai/* runs with profile=- to api.openai.com (401 Missing bearer) when Codex ChatGPT auth is stale and agent has no OpenClaw OAuth profile
- [#211234](https://github.com/openclaw/openclaw/issues/211234) Update failure: requested (2026.12.1)
- [#100368](https://github.com/openclaw/openclaw/issues/100368) message_tool_only: withheld finals stay in the agent's context as normal turns, desynchronizing agent memory from what the user saw
- [#203211](https://github.com/openclaw/openclaw/issues/203211) [Bug]: @openclaw/memory-lancedb 2026.11.5 and 2026.11.6 ship only the linux-x64-gnu LanceDB binding; Doctor refuses on macOS arm64
- [#204161](https://github.com/openclaw/openclaw/issues/204161) [Bug]: openclaw update on npm installs aborts running agent turns (no drain)
- [#212285](https://github.com/openclaw/openclaw/issues/212285) Update failure: requested (2026.12.1)
- [#213138](https://github.com/openclaw/openclaw/issues/213138) Update failure: requested (2026.12.1)
- [#103846](https://github.com/openclaw/openclaw/issues/103846) Anthropic OAuth refresh silently no-ops during the intended pre-expiry margin window
- [#215412](https://github.com/openclaw/openclaw/issues/215412) Codex: a chart the agent looks at and attaches is sent twice outside WebChat
- [#215382](https://github.com/openclaw/openclaw/issues/215382) [Bug]: Control UI stays on the previous chat's skeleton after rapid session switching until reload
- [#184733](https://github.com/openclaw/openclaw/issues/184733) [Bug]: accepted idle-session model switch interrupts first continuation with LiveSessionModelSwitchError
- [#205864](https://github.com/openclaw/openclaw/issues/205864) OpenClaw skips provider compaction after a user message or tool result
- [#215154](https://github.com/openclaw/openclaw/issues/215154) [Bug]: Mid-turn system-prompt re-commit exceeds the 64KB worker transcript frame cap and kills the turn ("Worker transcript message exceeds the protocol payload limit.")
- [#212411](https://github.com/openclaw/openclaw/issues/212411) Update failure: requested (2026.12.2)
- [#211971](https://github.com/openclaw/openclaw/issues/211971) Update failure: requested (2026.12.1)
- [#214812](https://github.com/openclaw/openclaw/issues/214812) [Bug]: Feishu answers sent with the message tool (Codex harness) skip the streaming card and post as plain messages
- [#214874](https://github.com/openclaw/openclaw/issues/214874) Waited child reply can fail after successful execution during registry persistence
- [#215135](https://github.com/openclaw/openclaw/issues/215135) [Bug]: With a managed GitHub identity, gh in agent exec starts a stray D-Bus daemon via keyring lookup
- [#215132](https://github.com/openclaw/openclaw/issues/215132) Windows: update status exits before a prepared release activates
- [#198178](https://github.com/openclaw/openclaw/issues/198178) vLLM and SGLang setup run again replaces the saved model output limit with 32768
- [#215133](https://github.com/openclaw/openclaw/issues/215133) [Bug]: Ctrl+C copies rendered chat fractions as duplicated digits
- [#215246](https://github.com/openclaw/openclaw/issues/215246) [Bug]: Process E2E completion checks fail after completion debounce
- [#213569](https://github.com/openclaw/openclaw/issues/213569) openclaw update on macOS/Windows node-only installs stages a Gateway trial that never activates (hasInstalledDefinition only implemented for systemd)
- [#214422](https://github.com/openclaw/openclaw/issues/214422) [Bug]: Side chat answers non-English questions in English (or randomly mixed) because its prompt hardcodes American English
- [#213429](https://github.com/openclaw/openclaw/issues/213429) Let contributors reword prompts without breaking unrelated tests
- [#214814](https://github.com/openclaw/openclaw/issues/214814) [Feature]: Fork subscription CLI chats with --fork-session so plugin forks read the chat's prompt cache
- [#214538](https://github.com/openclaw/openclaw/issues/214538) Windows Git install keeps running the old Gateway after a prepared update
- [#214410](https://github.com/openclaw/openclaw/issues/214410) Dependency checks fail on main for an unused process registry export
- [#214610](https://github.com/openclaw/openclaw/issues/214610) Critical bug in Secret Egress Proxy — HTTPS chunked responses truncated at ~64 KiB
- [#214680](https://github.com/openclaw/openclaw/issues/214680) Native Ollama chat ignores an explicitly configured per-model baseUrl
- [#214692](https://github.com/openclaw/openclaw/issues/214692) [Bug]: Deleting a Codex-runtime session leaves its Codex thread and rollout in codex-home forever
- [#205708](https://github.com/openclaw/openclaw/issues/205708) [Bug] Feishu outbound route treats p2p chat_id (oc_ prefix) as group — dual session keys, DM replies silently dropped
- [#215531](https://github.com/openclaw/openclaw/issues/215531) ACP cannot reopen saved chats containing an oversized legacy message
- [#215505](https://github.com/openclaw/openclaw/issues/215505) Nightly runtime parity loses its completed core report when restart checks time out
- [#215118](https://github.com/openclaw/openclaw/issues/215118) Control UI: plugin icons appear late on every page load
- [#215254](https://github.com/openclaw/openclaw/issues/215254) [Bug]: Spawn from a completion-resumed turn starts a silently read-only child instead of failing (delegateToolsTo); is the grant meant to be unavailable there?
- [#214915](https://github.com/openclaw/openclaw/issues/214915) [Bug]: Codex harness model.call diagnostics report openai-responses for ChatGPT subscription turns
- [#215128](https://github.com/openclaw/openclaw/issues/215128) [Bug]: Opening a Wear OS reply notification shows the previously selected chat
- [#215117](https://github.com/openclaw/openclaw/issues/215117) [Bug]: Bundled plugin icons and activity icons return 404 when the installed files are hard-linked
- [#215138](https://github.com/openclaw/openclaw/issues/215138) Plugin forks on Claude CLI fail when compaction removes the requested checkpoint
- [#215450](https://github.com/openclaw/openclaw/issues/215450) One-shot retry loses its announcement when the Gateway restarts after the provider reset
- [#214704](https://github.com/openclaw/openclaw/issues/214704) Bun installer exits with EEXIST when reinstalling the same OpenClaw version
- [#215148](https://github.com/openclaw/openclaw/issues/215148) Telegram General-topic stale identity recurs through session-entry identity derivation after Doctor merge
- [#215389](https://github.com/openclaw/openclaw/issues/215389) Linux shell upgrade can report that a stale Gateway failed to stop while systemd is still stopping it
- [#214729](https://github.com/openclaw/openclaw/issues/214729) Doctor misses legacy Gateway services in custom XDG config directories
- [#215457](https://github.com/openclaw/openclaw/issues/215457) [Feature]: Load all eight priority Knowledge tools with a 13 KB default budget
- [#215431](https://github.com/openclaw/openclaw/issues/215431) [Bug]: Chat Find retains a JSON reply but leaves its source-only match hidden
- [#215325](https://github.com/openclaw/openclaw/issues/215325) Chat messages fail while another session is cloning the same project
- [#214971](https://github.com/openclaw/openclaw/issues/214971) Publish PR: publication task records the published commit as its base, so My GitHub can't publish after a failed shared attempt
- [#213357](https://github.com/openclaw/openclaw/issues/213357) macOS: Welcome mascot animation retains drawing buffers while the screen is locked
- [#215035](https://github.com/openclaw/openclaw/issues/215035) [Bug]: Plugins cannot identify which run a background command resumes after restart
- [#215264](https://github.com/openclaw/openclaw/issues/215264) [Bug]: ambient-group watches saturate idle agent:main:main system-event queue (MAX_EVENTS=20) when dmScope="per-channel-peer" and heartbeat=null
- [#215286](https://github.com/openclaw/openclaw/issues/215286) [Bug]: Discord slash replies ignore mediaMaxMb for GIF attachments
- [#211604](https://github.com/openclaw/openclaw/issues/211604) Release tooling: simplify stale-notes recovery for already-signed stable tags
- [#214013](https://github.com/openclaw/openclaw/issues/214013) [Bug]: A stopped macOS Gateway starts the old npm version after switching to Bun
- [#215421](https://github.com/openclaw/openclaw/issues/215421) Home and End do not navigate less in tmux-typed PTYs
- [#215352](https://github.com/openclaw/openclaw/issues/215352) voice-call: classic Twilio inbound transcript reaches plugin but automatic reply fails before inference
- [#215055](https://github.com/openclaw/openclaw/issues/215055) [Bug]: models status reports unsupported-codex-runtime-provider for a native-command custom provider that runs on Codex
- [#215000](https://github.com/openclaw/openclaw/issues/215000) [Bug]: WhatsApp `allowFrom: ["*"]` lets anyone in a group approve exec requests
- [#215220](https://github.com/openclaw/openclaw/issues/215220) Gateway fails a turn on a temporary backup-model error after an idle model pin
- [#215296](https://github.com/openclaw/openclaw/issues/215296) [Bug]: Chrome link-start keyboard selection copies chat fractions as stacked digits
- [#215172](https://github.com/openclaw/openclaw/issues/215172) Wear OS repeatedly offers to resend a notification reply while its original chat is offline
- [#215422](https://github.com/openclaw/openclaw/issues/215422) Doctor service authority tests fail with an inherited XDG config directory
- [#215383](https://github.com/openclaw/openclaw/issues/215383) WhatsApp text messages lose the ad referral title, description, and URL
- [#215374](https://github.com/openclaw/openclaw/issues/215374) Successful automatic-restart upgrade checks fail to publish diagnostics
- [#215369](https://github.com/openclaw/openclaw/issues/215369) [Bug]: Failed chat refresh loses the unsent draft during prompt recall
- [#215113](https://github.com/openclaw/openclaw/issues/215113) Switching a watcher to run once replays its last observation and disables it
- [#215309](https://github.com/openclaw/openclaw/issues/215309) [Bug]: TUI drops a session-picker choice when startup restores the remembered chat
- [#215043](https://github.com/openclaw/openclaw/issues/215043) [Bug]: Control UI Find misses symbols in rendered equations
- [#215271](https://github.com/openclaw/openclaw/issues/215271) [Bug]: Internal memory allowance ignores parent-only cgroup limits
- [#215399](https://github.com/openclaw/openclaw/issues/215399) Telegram automation keeps its old topic after selecting a new topic-qualified recipient
- [#215262](https://github.com/openclaw/openclaw/issues/215262) [Bug]: openclaw attach loopback MCP server-session grant omits requesterOrigin, breaking sessions_send(mode="steer")
- [#215145](https://github.com/openclaw/openclaw/issues/215145) ElevenLabs TTS still advertises the retired monolingual v1 model
- [#215334](https://github.com/openclaw/openclaw/issues/215334) Telegram loses the second photo in batched replies from another private chat
- [#215351](https://github.com/openclaw/openclaw/issues/215351) [Bug]: ElevenLabs voice listing ignores an API key saved with models auth
- [#215354](https://github.com/openclaw/openclaw/issues/215354) ACP cannot reopen a Claude CLI chat when an older history page ends at a legacy message
- [#215290](https://github.com/openclaw/openclaw/issues/215290) [Bug]: native desktop app pairings still prune each other — #205500's silent-prune exclusion omits openclaw-macos/openclaw-linux
- [#215261](https://github.com/openclaw/openclaw/issues/215261) Wear OS silently drops the failure of a reply sent from a notification
- [#211466](https://github.com/openclaw/openclaw/issues/211466) doctor --fix with isolated OPENCLAW_STATE_DIR deletes another gateway's session-archive-read-cache: repair resolves the host /tmp/openclaw root, not the state dir
- [#209773](https://github.com/openclaw/openclaw/issues/209773) [Docs Bug]: Secrets on disk does not list update captures or Doctor pre-migration originals
- [#202458](https://github.com/openclaw/openclaw/issues/202458) [Bug]: Setup leaves a verified sign-in inactive after installing the provider plugin ("The connection changed before credential activation")
- [#215257](https://github.com/openclaw/openclaw/issues/215257) Android release qualification waits for pairing without confirming the connection
- [#215083](https://github.com/openclaw/openclaw/issues/215083) [Bug]: Updates failures lose the requested version and recovery guidance
- [#214976](https://github.com/openclaw/openclaw/issues/214976) Doctor remains blocked after explicit lock recovery when a Gateway container stops during restoration
- [#215280](https://github.com/openclaw/openclaw/issues/215280) view_image omits Ollama bearer when the vision URL is inherited
- [#215268](https://github.com/openclaw/openclaw/issues/215268) Avatar recovery E2E times out after the HTTP authorization transport change
- [#215234](https://github.com/openclaw/openclaw/issues/215234) [Bug]: Codex image generation skips the agent's provider-derived chat model
- [#210436](https://github.com/openclaw/openclaw/issues/210436) [Feature]: Support the Alibaba Token Plan auto router end to end in the Qwen provider
- [#215269](https://github.com/openclaw/openclaw/issues/215269) Run now deletes armed exit-triggered automations and cancels watched commands
- [#215219](https://github.com/openclaw/openclaw/issues/215219) Node auto-update hides database inspection errors behind a migration warning
- [#215347](https://github.com/openclaw/openclaw/issues/215347) [Bug]: quarantined MEMORY.md/USER.md provenance cannot be reset once the recorded file hash is stale
- [#215247](https://github.com/openclaw/openclaw/issues/215247) [Bug]: Chat Find leaves equation matches hidden inside table cells
- [#215060](https://github.com/openclaw/openclaw/issues/215060) [Bug]: Codex inference relay logs 'HTTP relay failed stage=response reason=aborted' on every turn when the client closes after response.completed
- [#215212](https://github.com/openclaw/openclaw/issues/215212) Discord slash replies lose their caption and files above 10 attachments
- [#214941](https://github.com/openclaw/openclaw/issues/214941) macOS Quick Chat can change the wrong conversation’s model after reconnecting
- [#215233](https://github.com/openclaw/openclaw/issues/215233) Doctor platform-note tests miss Linux service fixtures
- [#215207](https://github.com/openclaw/openclaw/issues/215207) Editing a busy interval watcher retains its old admission retry
- [#215096](https://github.com/openclaw/openclaw/issues/215096) Windows: stopping the Gateway immediately after install fails during its own startup maintenance
- [#215157](https://github.com/openclaw/openclaw/issues/215157) [Bug]: Retargeting a Telegram automation with a remembered recipient keeps its old topic
- [#215147](https://github.com/openclaw/openclaw/issues/215147) TUI device-token mismatch hint leaves out pairing again if rotation does not restore the connection
- [#215106](https://github.com/openclaw/openclaw/issues/215106) [Bug]: Linux Quick Chat repeats a timeout when retrying a stopped send after losing its acknowledgment
- [#215114](https://github.com/openclaw/openclaw/issues/215114) [Bug]: agent_end plugins receive no completedTurn on CLI backends
- [#214990](https://github.com/openclaw/openclaw/issues/214990) [Bug]: Paused child loses its request for instructions when parent delivery is refused
- [#215153](https://github.com/openclaw/openclaw/issues/215153) [Bug]: Slack loses forwarded quotes with notes in thread context
- [#215078](https://github.com/openclaw/openclaw/issues/215078) Wear OS: Abort run is missing before the first reply text for turns started on another device
- [#212280](https://github.com/openclaw/openclaw/issues/212280) [Bug]: oMLX models listed with `model_type: "vlm"` are saved as text-only
- [#215037](https://github.com/openclaw/openclaw/issues/215037) [Bug]: transcripts.summary throws on a malformed summary_json and blocks the whole session export including the intact markdown
- [#215063](https://github.com/openclaw/openclaw/issues/215063) [Bug]: acpx harness concatenates every assistant text segment of an ACP turn, so per-segment NO_REPLY becomes visible "NO_REPLYNO_REPLY…"
- [#215127](https://github.com/openclaw/openclaw/issues/215127) web_fetch returns raw bytes for legacy Excel downloads served as application/x-cfb
- [#212820](https://github.com/openclaw/openclaw/issues/212820) [Bug]: With a local model server stopped, `models list --refresh` says to run `models list --refresh` and never names the server URL
- [#214869](https://github.com/openclaw/openclaw/issues/214869) macOS app creates a new device identity after reboot, forcing re-pairing every restart
- [#215105](https://github.com/openclaw/openclaw/issues/215105) [Bug]: ElevenLabs voice listing fails for workspaces with more than 500 voices
- [#215240](https://github.com/openclaw/openclaw/issues/215240) Process E2E tests miss batched exec completion receipts
- [#215090](https://github.com/openclaw/openclaw/issues/215090) Control UI: Effort slider arrow keys oppose pointer direction in RTL
- [#214995](https://github.com/openclaw/openclaw/issues/214995) sessions_yield drops an accepted message from another session
- [#215080](https://github.com/openclaw/openclaw/issues/215080) Browser drag timeout leaves the mouse button pressed
- [#215099](https://github.com/openclaw/openclaw/issues/215099) [Bug]: Skills still show npm tools missing after a successful install
- [#215103](https://github.com/openclaw/openclaw/issues/215103) Telegram drops replied-to photos when text messages are batched
- [#215209](https://github.com/openclaw/openclaw/issues/215209) memory-provenance: MEMORY.md/USER.md quarantine is unrecoverable after owner edits (fileHash not checked)
- [#214959](https://github.com/openclaw/openclaw/issues/214959) Git-to-stable dry-run refuses an unrelated npm installation
- [#214992](https://github.com/openclaw/openclaw/issues/214992) [Bug]: talk.catalog stuck on "warming" when an inactive realtime provider has an unresolved SecretRef (2026.12.4)
- [#215061](https://github.com/openclaw/openclaw/issues/215061) Replacing a waiting reminder’s active hours can discard its required notification
- [#214998](https://github.com/openclaw/openclaw/issues/214998) Named Anthropic connection check rejects the configured working key
- [#215068](https://github.com/openclaw/openclaw/issues/215068) [Bug]: A 7 MiB GIF drops an entire Discord slash-command reply
- [#213134](https://github.com/openclaw/openclaw/issues/213134) [Bug]: lean shared-worker-host kills unrelated in-flight turns when a >10s synchronous SQLite read delays a sibling endpoint stop ack
- [#214913](https://github.com/openclaw/openclaw/issues/214913) Forked ACP chats lose screenshots from earlier turns
- [#214952](https://github.com/openclaw/openclaw/issues/214952) Code Mode exec reaches the shell handler when restoring a direct-tool pin after restart
- [#214991](https://github.com/openclaw/openclaw/issues/214991) [Bug]: Voice-call `skipSignatureVerification` isn't reported by `openclaw security audit`
- [#214735](https://github.com/openclaw/openclaw/issues/214735) Node auto-update never prunes ~/.openclaw/node-runtime/releases (18 releases, 11 GB on a node-only host; breaks backup create)
- [#214781](https://github.com/openclaw/openclaw/issues/214781) [Bug]: Failed Wear OS notification replies lose the submitted text
- [#214993](https://github.com/openclaw/openclaw/issues/214993) Re-enabled one-shot reminders lose required delivery after a Gateway restart
- [#214966](https://github.com/openclaw/openclaw/issues/214966) Chat model picker selects an offscreen result after refining a scrolled search
- [#215140](https://github.com/openclaw/openclaw/issues/215140) macOS node exec rejects a standalone Python script before requesting approval
- [#211426](https://github.com/openclaw/openclaw/issues/211426) [Bug]: Memory status reports semantic vectors ready after the Ollama embedding check fails
- [#214844](https://github.com/openclaw/openclaw/issues/214844) [Bug]: 2026.12.2 Feishu upgrade survivor fails at webhook migration preflight
- [#214934](https://github.com/openclaw/openclaw/issues/214934) [Bug]: TUI replaces a chat selected before the Gateway connects
- [#214939](https://github.com/openclaw/openclaw/issues/214939) [Bug]: A chat refresh loses the original selected through Replying to
- [#214997](https://github.com/openclaw/openclaw/issues/214997) iOS chat shows consecutive tool calls as separate rows while a reply streams
- [#214942](https://github.com/openclaw/openclaw/issues/214942) macOS Quick Chat loses a caption edit on quit while a screenshot send is pending
- [#214649](https://github.com/openclaw/openclaw/issues/214649) Linux installer skips Doctor when the config path is set only in the runtime .env
- [#214568](https://github.com/openclaw/openclaw/issues/214568) Discord voice consult turns can't use delegated read/search: 'requires current provider and account context'
- [#214123](https://github.com/openclaw/openclaw/issues/214123) [Bug]: claude-cli: tools.fs.workspaceOnly blocks reading every non-workspace skill (Knowledge scribes silently fail); #82397 fix missing on the loopback MCP path
- [#214842](https://github.com/openclaw/openclaw/issues/214842) Forking an unchanged Codex conversation can fail after cached metadata is evicted
- [#214887](https://github.com/openclaw/openclaw/issues/214887) Control UI: Replying to leaves an MCP App workspace without revealing the original
- [#214803](https://github.com/openclaw/openclaw/issues/214803) [Bug]: Replying to does not reveal the original message in split Dashboard
- [#214809](https://github.com/openclaw/openclaw/issues/214809) CI: catalog-retirement test expects replacement policy before publication
- [#214442](https://github.com/openclaw/openclaw/issues/214442) [Bug]: models status --probe picks google/gemini-4-argon for Google OAuth profiles when no google/* default model is configured, causing false status: auth
- [#214933](https://github.com/openclaw/openclaw/issues/214933) Ollama image descriptions omit the configured bearer on a separate vision endpoint
- [#214755](https://github.com/openclaw/openclaw/issues/214755) Control UI: progress pill's running-status spinner badge reads as a glitch at phone size
- [#214937](https://github.com/openclaw/openclaw/issues/214937) Claude CLI fork loses the pasted screenshot when the parent conversation is missing
- [#214917](https://github.com/openclaw/openclaw/issues/214917) Current-session reminders can announce hours late after a Gateway restart
- [#214548](https://github.com/openclaw/openclaw/issues/214548) macOS Quick Chat sends a recent conversation’s draft to main after Escape
- [#214634](https://github.com/openclaw/openclaw/issues/214634) Discord slash command replies longer than 2,000 characters are sent as one oversized message when `textChunkLimit` is above 2,000
- [#214974](https://github.com/openclaw/openclaw/issues/214974) [Feature]: Add a Built-in Agent Self-Improvement and Long-Term Memory System
- [#214882](https://github.com/openclaw/openclaw/issues/214882) Gateway can refuse the main agent after a crash when its workspace is unset
- [#214880](https://github.com/openclaw/openclaw/issues/214880) [Bug]: Queued Discord auto-thread answers reference the thread’s own starter
- [#214645](https://github.com/openclaw/openclaw/issues/214645) One-shot reminder is suppressed as stale after clearing its active hours
- [#214808](https://github.com/openclaw/openclaw/issues/214808) gateway uninstall leaves the Linux unit behind when the shell lacks the manager’s XDG_CONFIG_HOME
- [#214823](https://github.com/openclaw/openclaw/issues/214823) [Bug]: Overlapping health polls prevent reconnecting a silently stalled Gateway connection
- [#211898](https://github.com/openclaw/openclaw/issues/211898) [Bug]: Custom local provider without an `api` field fails with "No API key found", though docs say `api` defaults to `openai-completions`
- [#214792](https://github.com/openclaw/openclaw/issues/214792) Linux installer upgrades fail in Doctor while the replacement Gateway migrates state
- [#214294](https://github.com/openclaw/openclaw/issues/214294) [Bug]: Windows npm installer exits 1 while the replacement Gateway runs SQLite startup maintenance
- [#214822](https://github.com/openclaw/openclaw/issues/214822) [Bug]: WhatsApp drops unread group context after a blocked reply
- [#214625](https://github.com/openclaw/openclaw/issues/214625) [Bug]: queued Discord answers repeat thread-create initial messages
- [#214786](https://github.com/openclaw/openclaw/issues/214786) Plugin hot reload rejects a valid replacement after its manifest default changes
- [#208280](https://github.com/openclaw/openclaw/issues/208280) Knowledge Gmail ingest corrupts non-UTF-8 mail bodies (lossy UTF-8 decode ignores part charset)
- [#214802](https://github.com/openclaw/openclaw/issues/214802) [Bug]: Antigravity chats send a single uploaded image twice
- [#214652](https://github.com/openclaw/openclaw/issues/214652) [Bug]: Recovery restart preflight loads a retired external Signal instance after failed rollback
- [#214797](https://github.com/openclaw/openclaw/issues/214797) Subagent loses its staged attachment while resuming after a Gateway crash
- [#204291](https://github.com/openclaw/openclaw/issues/204291) [Bug]: Automation turns end on a sessions_yield that has nothing to wait for, and the run is recorded ok
- [#214821](https://github.com/openclaw/openclaw/issues/214821) [Bug]: Grok Imagine Video 1.5 rejects prompt-only generation
- [#214753](https://github.com/openclaw/openclaw/issues/214753) [Bug]: Forwarded Slack root images are missing from the first mentioned thread reply
- [#214810](https://github.com/openclaw/openclaw/issues/214810) [Bug]: Wear OS notification replies can go to the wrong Gateway after switching the phone
- [#214728](https://github.com/openclaw/openclaw/issues/214728) TUI refuses the next prompt after queued work finishes while disconnected
- [#214733](https://github.com/openclaw/openclaw/issues/214733) Restart catch-up announces expired one-shot reminders more than three hours late
- [#214673](https://github.com/openclaw/openclaw/issues/214673) [Bug]: Rescheduling a queued automation emits misleading failure and retry instructions
- [#214716](https://github.com/openclaw/openclaw/issues/214716) [Bug]: Linux Quick Chat cannot recover a saved reply after a long prompt
- [#214654](https://github.com/openclaw/openclaw/issues/214654) [Bug]: Fresh Slack DM history drops rich-text details
- [#214763](https://github.com/openclaw/openclaw/issues/214763) Ollama image descriptions use the chat bearer when both models share a proxy URL
- [#214764](https://github.com/openclaw/openclaw/issues/214764) Update rollback tests inherit an unrelated XDG config directory
- [#214627](https://github.com/openclaw/openclaw/issues/214627) ACP editors keep a finished tool running after reconnecting to a timed-out turn
- [#214700](https://github.com/openclaw/openclaw/issues/214700) [Bug]: Chat Find leaves matching labels in wide inline equations offscreen
- [#214582](https://github.com/openclaw/openclaw/issues/214582) macOS Quick Chat can run an unchanged prompt twice after reconnecting
- [#214533](https://github.com/openclaw/openclaw/issues/214533) Compatible release update rolls back when the candidate version is below the config writer version
- [#214629](https://github.com/openclaw/openclaw/issues/214629) [Bug]: iOS message search is slow after typing stops
- [#214023](https://github.com/openclaw/openclaw/issues/214023) [Bug]: Control UI shows a session as idle while it waits for a background command
- [#214691](https://github.com/openclaw/openclaw/issues/214691) Workboard clean worktree cleanup runs before the worker releases its run lease
- [#214656](https://github.com/openclaw/openclaw/issues/214656) plugins.reload reports no restart while a canonical SQLite worker URL keeps old code
- [#214430](https://github.com/openclaw/openclaw/issues/214430) [Bug]: Codex Knowledge import routes knowledge_status to setup helper instead of native tools
- [#214665](https://github.com/openclaw/openclaw/issues/214665) [Bug]: Chat Copy joins a display equation to the following paragraph
- [#214494](https://github.com/openclaw/openclaw/issues/214494) Linux Quick Chat freezes a streaming reply after reconnecting
- [#214549](https://github.com/openclaw/openclaw/issues/214549) Knowledge recall can hide claims using memory text omitted from the prompt
- [#214557](https://github.com/openclaw/openclaw/issues/214557) [Bug]: Knowledge hints can hide genuine owner corrections
- [#214659](https://github.com/openclaw/openclaw/issues/214659) [Bug]: Concurrent auth refresh can block agent recovery after a Gateway restart
- [#214333](https://github.com/openclaw/openclaw/issues/214333) Automations agent deletes a newly created job after omitted toolsAllow becomes wildcard
- [#214235](https://github.com/openclaw/openclaw/issues/214235) iOS: dictated words should go into the composer field, not a separate card
- [#214643](https://github.com/openclaw/openclaw/issues/214643) Control UI loses an older search result when switching tabs during history loading
- [#214602](https://github.com/openclaw/openclaw/issues/214602) [Bug]: Android keeps Talk instead of Stop for turns started in Control UI
- [#214563](https://github.com/openclaw/openclaw/issues/214563) QA Lab web-search discovery check rejects completed tool runs
- [#215285](https://github.com/openclaw/openclaw/issues/215285) Release tooling: review plugin npm scanner rollout blocking beta.3 artifact seal
- [#214975](https://github.com/openclaw/openclaw/issues/214975) [Bug]: Knowledge in the sidebar opens the default agent, not the agent I have selected

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 269,116 · **Open issues:** 54,549 · **Last push:** <1h ago

On December 8, 2026, there were no new releases for the Hermes Agent. However, several notable changes were merged, including the addition of the browser-on-demand plugin in PR #161201, a fix for visibility issues in the closing todo updates in desktop environments, and the refactor of the Google model-provider plugin to the official catalog in PR #166039. New issues have emerged, particularly a significant bug regarding the Raft adapter in issue #166024, where the `raft agent bridge` exits prematurely due to a missing required setting that has not been documented. Additionally, users reported reliability issues with in-flight conversation recovery following power losses, as outlined in issue #166028.

#### ✅ Merged PRs
- [#161201](https://github.com/NousResearch/hermes-agent/pull/161201) feat(plugin-catalog): add browser-on-demand plugin
- [#166083](https://github.com/NousResearch/hermes-agent/pull/166083) fix(desktop): an answer beside a closing todo update stays visible under "Worked for"; core E2E follow the work-log fold and menu-less rail
- [#166039](https://github.com/NousResearch/hermes-agent/pull/166039) refactor(plugins): move google model-provider plugin to official catalog for v1.0.0
- [#165587](https://github.com/NousResearch/hermes-agent/pull/165587) plugin-catalog: bump enhance-prompt to 0.8.1

#### 🐛 New Issues
- [#166024](https://github.com/NousResearch/hermes-agent/issues/166024) [Bug]: Raft adapter: `raft agent bridge` exits immediately — `RAFT_EXPECTED_AGENT_ID` is required but never passed or documented `type/bug` `comp/plugins` `area/config` `P2` 💬1
- [#166028](https://github.com/NousResearch/hermes-agent/issues/166028) [Bug]: Power loss or unclean restart does not reliably resume in-flight conversations — work silently lost or fenced behind unusable pause gate `type/bug` `comp/gateway` `P2` `area/sessions` 💬1
- [#166029](https://github.com/NousResearch/hermes-agent/issues/166029) RFC: Remove or make configurable the unknown_execution pause gate — fence costs more than it protects on messaging platforms `type/feature` `comp/gateway` `platform/discord` `area/config` 💬1
- [#166023](https://github.com/NousResearch/hermes-agent/issues/166023) [Bug]: Multiplex gateway: bare /webhooks/<route> scripts fail with UnscopedSecretError once any env passthrough name is registered (webhook silently dropped) `type/bug` `comp/gateway` `platform/webhook` `P3` 💬1
- [#166017](https://github.com/NousResearch/hermes-agent/issues/166017) [Feature]: /reload prompt — rebuild the cached system prompt after editing SOUL.md/MEMORY.md without restarting the gateway `type/feature` `comp/agent` `comp/cli` `comp/gateway` 💬1
- [#165657](https://github.com/NousResearch/hermes-agent/issues/165657) [Bug]: The clarify card C option has no input of its own and sends the caret to the chat composer `type/bug` `P2` `comp/desktop` `desktop/chat` 💬1
- [#166088](https://github.com/NousResearch/hermes-agent/issues/166088) Text typed while a dangerous-command approval card is open is stranded (no supersede/release path; #145161 applied only to choice prompts)
- [#166072](https://github.com/NousResearch/hermes-agent/issues/166072) [Feature]: Verify plugin-governed Goal completion before saving done `type/feature` `comp/agent` `P3` `area/streaming`
- [#166041](https://github.com/NousResearch/hermes-agent/issues/166041) Telegram: guest_message updates fall into the core text/media handlers (PTB 22.8 counts them as messages) `type/security` `comp/plugins` `platform/telegram` `P3`
- [#166032](https://github.com/NousResearch/hermes-agent/issues/166032) macOS: "App build out of date" → "Get the installer" sends users to a June-era Hermes-Setup that fails at stage=desktop (npm EBADENGINE, needs node>=26) and damages the checkout venv `type/bug` `P2` `comp/desktop` `area/install-update`
- [#166037](https://github.com/NousResearch/hermes-agent/issues/166037) Local llama.cpp /v1/models: limit.output (max output tokens) misread as per-token price, causing false Expensive Model Warning `type/bug` `comp/agent` `P2` `area/billing`
- [#166035](https://github.com/NousResearch/hermes-agent/issues/166035) [Bug]: Kanban turn recovery never retries the worker session store, so a transient owner_unavailable stays sticky and the worker exits 1 `type/bug` `comp/gateway` `P2` `area/sessions`
- [#166022](https://github.com/NousResearch/hermes-agent/issues/166022) [Feature]: opt-in fallback on plan usage-window limits ("Weekly/Monthly Limit Exhausted") instead of failing until reset `type/feature` `comp/agent` `provider/zai` `area/config`
- [#166018](https://github.com/NousResearch/hermes-agent/issues/166018) [Feature]: hermes cron rerun <id> — run a terminal/missed job once without re-arming its schedule `type/feature` `comp/cli` `comp/cron` `P3`
- [#166016](https://github.com/NousResearch/hermes-agent/issues/166016) [Bug]: one failed dependency publication (unwritable profile config.yaml) makes every cron worker exit — all jobs on all profiles fail `type/bug` `comp/cron` `P2` `area/profiles`
- [#166014](https://github.com/NousResearch/hermes-agent/issues/166014) [Bug]: Desktop auto-speak reads Telegram/external replies twice after post-turn hydration `type/bug` `tool/tts` `P3` `comp/desktop`
- [#166013](https://github.com/NousResearch/hermes-agent/issues/166013) [Feature]: Expose profile-scoped reasoning levels before session creation `type/feature` `comp/agent` `provider/openai` `P3`
- [#166011](https://github.com/NousResearch/hermes-agent/issues/166011) Feature: Queue rejected slash commands instead of blocking mid-turn `type/feature` `comp/gateway` `P3` `area/sessions`
- [#166009](https://github.com/NousResearch/hermes-agent/issues/166009) Kanban: wake the configured orchestrator once when an existing card enters triage `type/feature` `comp/cron` `comp/plugins` `P3`
- [#166007](https://github.com/NousResearch/hermes-agent/issues/166007) Webapp: scope dictation, TTS and read-aloud to the open chat's profile (audio requests carry a page-level profile) `type/bug` `tool/tts` `P2` `comp/dashboard`
- [#166005](https://github.com/NousResearch/hermes-agent/issues/166005) memory tool: patch op always fails ('content is required'); add/remove work `type/bug` `comp/agent` `comp/tools` `tool/memory`
- [#165998](https://github.com/NousResearch/hermes-agent/issues/165998) Desktop: Remote gateway settings probe fails when /api/status returns a proxy 404, although /api/health works `type/bug` `area/auth` `P2` `comp/desktop`
- [#165954](https://github.com/NousResearch/hermes-agent/issues/165954) [Bug]: Desktop (redesign): Simple layout gives no sign that a background task is still running `type/bug` `tool/delegate` `P3` `comp/desktop`
- [#165987](https://github.com/NousResearch/hermes-agent/issues/165987) Plugin API needs a sanctioned cross-origin WebSocket ingress seam `type/security` `comp/cli` `comp/plugins` `area/auth`
- [#165985](https://github.com/NousResearch/hermes-agent/issues/165985) [Feature]: RoomLink rejects plain-HTTP LAN addresses — cross-machine Group Chat cannot be configured on a private network `type/feature` `comp/gateway` `area/config` `P2`
- [#165981](https://github.com/NousResearch/hermes-agent/issues/165981) [Bug]: Telegram: HEIC photo sent as File is silently dropped ("Refusing to cache non-image data as .jpg") `type/bug` `comp/gateway` `platform/telegram` `P2`

#### 🔒 Closed Issues
- [#166029](https://github.com/NousResearch/hermes-agent/issues/166029) RFC: Remove or make configurable the unknown_execution pause gate — fence costs more than it protects on messaging platforms
- [#166017](https://github.com/NousResearch/hermes-agent/issues/166017) [Feature]: /reload prompt — rebuild the cached system prompt after editing SOUL.md/MEMORY.md without restarting the gateway
- [#165657](https://github.com/NousResearch/hermes-agent/issues/165657) [Bug]: The clarify card C option has no input of its own and sends the caret to the chat composer
- [#165408](https://github.com/NousResearch/hermes-agent/issues/165408) [Bug]: Desktop (redesign): pages opened in a split land between the sidebar and the chat, and several splits get hard to manage
- [#165954](https://github.com/NousResearch/hermes-agent/issues/165954) [Bug]: Desktop (redesign): Simple layout gives no sign that a background task is still running

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,454 · **Open issues:** 12,093 · **Last push:** <1h ago

On December 8, 2026, there were no new releases for vLLM. Among the merged pull requests, significant updates included enhancements to the performance of multimodal processing through the enablement of PCP for Kimi-VL and Kimi-K2.5/K2.6, as well as improvements in the Rust frontend with the addition of a dry-run option for configuration checks. Additionally, bug fixes addressed crucial issues with the KV Offload feature and the handling of encoder CUDA graphs in multimodal contexts. A notable new issue was identified regarding startup hangs in FlashInfer attention warmup under certain configurations, signaling a potential area for investigation and improvement.

#### ✅ Merged PRs
- [#68124](https://github.com/vllm-project/vllm/pull/68124) [ROCm][Perf][DSv4.1] Mono: tuned K1/K2 for every compress ratio at TP2
- [#65687](https://github.com/vllm-project/vllm/pull/65687) [Recipe] Add Qwen recipes with IAXL KVShrink support
- [#72400](https://github.com/vllm-project/vllm/pull/72400) [Rust Frontend] Add `vllm-rs frontend --dry-run` to check whether the frontend can serve a configuration
- [#72399](https://github.com/vllm-project/vllm/pull/72399) [Rust Frontend] Name `--args-json` rejections as the user set them, and take logging out of it
- [#72419](https://github.com/vllm-project/vllm/pull/72419) [Bugfix][KV Offload] Record partial-tail and bridge event residency on HIT_PENDING
- [#72684](https://github.com/vllm-project/vllm/pull/72684) [CI] Fix ty failure on MultiModalConfig kwargs in ModelConfig
- [#72486](https://github.com/vllm-project/vllm/pull/72486) [Refactor][PCP] Replace hardcoded sparse MLA CUDA graph allowlist with layer capability
- [#71552](https://github.com/vllm-project/vllm/pull/71552) [Feature][PCP] Enable multimodal PCP for Kimi-VL and Kimi-K2.5/K2.6
- [#72360](https://github.com/vllm-project/vllm/pull/72360) [Perf][LoRA] Clear variable-slice LoRA slots once
- [#71469](https://github.com/vllm-project/vllm/pull/71469) [Kimi-Linear/K3][XPU] Isolate Kimi implementations from ROCm
- [#72066](https://github.com/vllm-project/vllm/pull/72066) [Bugfix][Multimodal][LoRA] Reject encoder CUDA graphs with tower/connector LoRA
- [#71920](https://github.com/vllm-project/vllm/pull/71920) [Perf][Inkling2] Use head-tail block distribution and _tanh_approx in _blend_rms_norm_kernel (2-3% E2E gains on Inkling2 Mini on B200)
- [#65613](https://github.com/vllm-project/vllm/pull/65613) [Feature][KV Connector][Mooncake] Add opt-in layerwise KV transfer
- [#72412](https://github.com/vllm-project/vllm/pull/72412) [Perf][Ergo] Fuse strict thinking logits processor into a single Triton kernel
- [#70829](https://github.com/vllm-project/vllm/pull/70829) [Core][Spec Decode] Allow prefill nodes to skip Mamba speculative blocks
- [#48121](https://github.com/vllm-project/vllm/pull/48121) [Frontend] Expose canonical KV cache group metadata
- [#72179](https://github.com/vllm-project/vllm/pull/72179) [XPU][CI] Add more case in Intel GPU nightly test
- [#69748](https://github.com/vllm-project/vllm/pull/69748) [Config] Skip compiler source hashing when compilation is disabled
- [#69453](https://github.com/vllm-project/vllm/pull/69453) [Bugfix][Multimodal] Treat non-positive fps as unset for video/jpeg and the GLM-GA loader
- [#72107](https://github.com/vllm-project/vllm/pull/72107) [Bugfix][Frontend] Reject `prompt_logprobs` with beam search
- [#71819](https://github.com/vllm-project/vllm/pull/71819) [LoRA][Perf] Use grouped LoRA for DeepSeek-V4 wo_a
- [#71177](https://github.com/vllm-project/vllm/pull/71177) [Bugfix][LoRA] Fix adapter initialization for packed embeddings
- [#71881](https://github.com/vllm-project/vllm/pull/71881) [Bugfix][LoRA] Fix embedding adapter routing for Transformers inputs
- [#72560](https://github.com/vllm-project/vllm/pull/72560) [Perf][Qwen4Exp] SM120 split-K plans for the fused HC down+SiLU kernel
- [#72584](https://github.com/vllm-project/vllm/pull/72584) [XPU][CI] Mock is_xpu in SM120 flattened qlen test
- [#64928](https://github.com/vllm-project/vllm/pull/64928) [ROCm][Multimodal][MiniMax-M3, M3.1-Flash] FP8 ViT attention: opt-in AITER asm path for head_dim 80 (padded to 128); single-writer scale file
- [#72322](https://github.com/vllm-project/vllm/pull/72322) [ROCm] Bump AITER to v0.1.31.post1
- [#72126](https://github.com/vllm-project/vllm/pull/72126) [Perf] FlashInferMLA: skip FlashInfer's auto dispatch in eager decode calls
- [#72080](https://github.com/vllm-project/vllm/pull/72080) [Perf][Qwen4Exp] Split-K Triton HC down+SiLU for decode batches on SM8x
- [#71717](https://github.com/vllm-project/vllm/pull/71717) [Perf][MRV2] Read grammar bitmasks over UVA
- [#72020](https://github.com/vllm-project/vllm/pull/72020) [Perf] TritonMLA: allocate decode outputs with torch.empty
- [#72543](https://github.com/vllm-project/vllm/pull/72543) [Docs] Require a Python without the frame-stack bug for performance work
- [#68559](https://github.com/vllm-project/vllm/pull/68559) [KV Connector][UMBP] Support pipeline-parallel prefill producers
- [#67863](https://github.com/vllm-project/vllm/pull/67863) [KV Connector][MoRIIO] Prefer the LBHNC KV cache layout for non-MLA models
- [#66733](https://github.com/vllm-project/vllm/pull/66733) [MORI] Run MORI EPv2 on Quark MXFP4 MoE models; stop passing the received-row count
- [#72370](https://github.com/vllm-project/vllm/pull/72370) [Perf][Model] Ergo: fuse QK-norm, RoPE and KV insert
- [#72337](https://github.com/vllm-project/vllm/pull/72337) [Bugfix][GDN] Order s_g_cu reads before the next chunk's stores in the CuteDSL O kernel
- [#71880](https://github.com/vllm-project/vllm/pull/71880) [CI] Fix flaky encoder CUDA graph check in the Mooncake EC E2E test
- [#72610](https://github.com/vllm-project/vllm/pull/72610) [Recipe] Qwen4-35B-A3B: support nightly wheels, NVFP4 K/V cache on DGX Spark
- [#72294](https://github.com/vllm-project/vllm/pull/72294) [Bugfix][MRV2] Honor DP CUDA graph agreement during redispatch
- [#71856](https://github.com/vllm-project/vllm/pull/71856) [CI] Fix silently skipped Buildkite jobs and right-size mithril-h100-pool steps
- [#72230](https://github.com/vllm-project/vllm/pull/72230) [Bugfix][ROCm] Octave KV: no scratch in RDNA decode kernels (gfx1151, ROCm 10), test it
- [#70743](https://github.com/vllm-project/vllm/pull/70743) [Bugfix][Core] Count the external-hit state block in Mamba's allocation predictor
- [#72562](https://github.com/vllm-project/vllm/pull/72562) [Docs] Note that inproc trainers can pass an iterator to update_weights directly

#### 🐛 New Issues
- [#72390](https://github.com/vllm-project/vllm/issues/72390) [Bug]: Startup hangs in FlashInfer attention warmup with TP>1 + PP>1 + speculative decoding `speculative-decoding` 💬5
- [#72538](https://github.com/vllm-project/vllm/issues/72538) [Bug]: Direct reload's _ckpt_modules snapshot keeps the MTP drafter's replaced embed_tokens and lm_head alive (+1.9 GiB on Qwen4-35B-A3B) 💬3
- [#72439](https://github.com/vllm-project/vllm/issues/72439) [Bug][Batch Invariance]: grouped_topk breaks batch invariance at num_tokens=1024->1025 and suffers (unbiased + bias) - bias cancellation in single_group_topk_warp_kernel `batch-invariance` 💬3
- [#72702](https://github.com/vllm-project/vllm/issues/72702) [Bug]: Beam under `VLLM_BATCH_INVARIANT=1`: results change once the step has 512 tokens (the fused QK norm picks its Triton tile from the token count) `bug` 💬2
- [#72414](https://github.com/vllm-project/vllm/issues/72414) [RFC]: NixlConnector — bound prefiller KV pinning so one backed-up decoder cannot stall a shared prefiller 💬2
- [#72619](https://github.com/vllm-project/vllm/issues/72619) [Bug]: `kv_cache_dtype="fp8_e5m2"` passes backend selection but fails an internal attention assertion `bug` `quantization` 💬2
- [#72622](https://github.com/vllm-project/vllm/issues/72622) [Bug]: /v1/embeddings messages and /v2/embed inputs bypass the VLLM_MAX_COMPLETION_PROMPTS item-count cap `rocm` 💬2
- [#72417](https://github.com/vllm-project/vllm/issues/72417) [Chore]: Burn down the ty baseline 💬2
- [#72552](https://github.com/vllm-project/vllm/issues/72552) [Doc][Recipe] Qwen4-35B-A3B FP8: the dense linears stay BF16, not FP8 `qwen` `quantization` 💬2
- [#72558](https://github.com/vllm-project/vllm/issues/72558) [RFC]: Development-only forward hot reload on a warm engine `rocm` 💬1
- [#72406](https://github.com/vllm-project/vllm/issues/72406) [Bug]: Qwen/Qwen4-35B-A3B , nvfp4 KV cache is not supported with MLA (Multi-head Latent Attention) backends on B200 `bug` `qwen` 💬2
- [#72704](https://github.com/vllm-project/vllm/issues/72704) [Bug]: `_ranks_kernel` counts out-of-bounds padding lanes when selected token logit is `-inf`, returning rank > `vocab_size` 💬1
- [#72482](https://github.com/vllm-project/vllm/issues/72482) [Bug]: NixlConnector over UCX TCP: engine host memory grows with large KV transfers and is not released; prefill engines OOMKilled after a peer is killed `kv-connector` 💬1
- [#72665](https://github.com/vllm-project/vllm/issues/72665) [Performance]: Repeated image requests re-run the vision encoder since block size 64 became the default 💬1
- [#72580](https://github.com/vllm-project/vllm/issues/72580) Zero-copy substrate for the Python↔C++ tensor seam (measured 27.5× on a 4MB handoff) 💬1
- [#72637](https://github.com/vllm-project/vllm/issues/72637) [Bug][Batch Invariance]: hy_v4_ihc_boundary breaks VLLM_BATCH_INVARIANT=1 via num_tokens-dependent kernel dispatch and choose_splits `quantization` `batch-invariance` 💬1
- [#72498](https://github.com/vllm-project/vllm/issues/72498) [RFC]: Qwen4-35B-A3B on Radeon RDNA4 (2x R9700): upstream plan and tracking `rocm` `RFC` `qwen` 💬1
- [#72571](https://github.com/vllm-project/vllm/issues/72571) [Bug]: HF3FS kv_cache_gather/scatter_kernel overflows int32 block offsets above 2 GiB per-layer FP8 KV cache 💬1
- [#72398](https://github.com/vllm-project/vllm/issues/72398) [Bug][Batch Invariance] Muse Spark Open is not batch-invariant under VLLM_BATCH_INVARIANT=1 `batch-invariance` 💬1
- [#72594](https://github.com/vllm-project/vllm/issues/72594) [Bug][Metrics] MFU estimated FLOPs/bytes counters lose integer precision above 2^53 `quantization` 💬1
- [#72549](https://github.com/vllm-project/vllm/issues/72549) [Bug]: Hybrid (Mamba/GDN) prefix caching: aligned split returning 0 `break`s the waiting loop, so short reads queue behind one chunk while KV usage is ~5% `kv-cache-manager` 💬1
- [#72547](https://github.com/vllm-project/vllm/issues/72547) [RFC]: [ROCm] Faster W4A16 GEMV for small-batch decode on MI300X `rocm` `RFC` 💬1
- [#72478](https://github.com/vllm-project/vllm/issues/72478) [Bug][KV Offload][P2P] ClientRole asserts on shared kv_request_id state; ownership check from #69587 can be bypassed after session-admission failure 💬1
- [#72484](https://github.com/vllm-project/vllm/issues/72484) [Bug]: DeepSeekV3ToolParser streaming truncates tool-call arguments when closing tokens arrive in a multi-token delta `bug` `tool-calling` `deepseek` 💬1
- [#72471](https://github.com/vllm-project/vllm/issues/72471) [RFC]: Direct GPU-to-GPU writes for Radeon RDNA4 `rocm` `RFC` 💬1
- [#72714](https://github.com/vllm-project/vllm/issues/72714) [Bug]: NCCL error: unhandled cuda error when serving Qwen4-35B-A3B-FP8 with TP=4 on A100 (vllm/vllm-openai:qwen4)
- [#72711](https://github.com/vllm-project/vllm/issues/72711) NCCL error: unhandled cuda error when serving Qwen4-35B-A3B-FP8 with TP=4 on A100 (vllm/vllm-openai:qwen4)
- [#72713](https://github.com/vllm-project/vllm/issues/72713) [Bug]: NixlConnector: early heartbeats during _reqs_to_process break lease-mirror soundness and pending handshakes drop initial heartbeats
- [#72705](https://github.com/vllm-project/vllm/issues/72705) [Bug]: `fused_norm_gate.py` / `kda.py` `rms_norm_gated`: `prenorm=True` overwrites `x` in place, 3D gate ignores `g.stride(1)`, and wrong default `g_stride_n`
- [#72692](https://github.com/vllm-project/vllm/issues/72692) [Installation]: vllm 0.34.0 fresh installs fail FlashInfer JIT since nvidia-cuda-nvcc 13.5.79 (humming-kernels 0.1.19 leaves nvcc unpinned)
- [#72686](https://github.com/vllm-project/vllm/issues/72686) [Feature]: Accept zstd- and Brotli-compressed JSON request bodies
- [#72658](https://github.com/vllm-project/vllm/issues/72658) [Feature]: Advertise KV routing capabilities for native gRPC workers
- [#72631](https://github.com/vllm-project/vllm/issues/72631) [Bug]: GPU KV cache ignores an explicit zero-byte budget and rejects a negative budget only after loading weights `bug`
- [#72587](https://github.com/vllm-project/vllm/issues/72587) [Feature]: SimpleCPUOffload warm occupancy + block lifetime metrics
- [#72489](https://github.com/vllm-project/vllm/issues/72489) [Bug][Batch Invariance] FLASH_ATTN_MLA picks its kernel by new tokens per step, so a prefix-cache hit differs from a cold miss `batch-invariance`
- [#72595](https://github.com/vllm-project/vllm/issues/72595) [Bug][Metrics] get_metrics_snapshot() truncates fractional Counter values to int
- [#72591](https://github.com/vllm-project/vllm/issues/72591) [RFC]: Source-conditioned EPLB traces and backend-aware counterfactual replay
- [#72569](https://github.com/vllm-project/vllm/issues/72569) [Bug]: batch_invariant bmm_kernel omits int64 cast on pid_b * stride_ab/bb/cb even when A_LARGE/B_LARGE/C_LARGE is set `batch-invariance`
- [#72551](https://github.com/vllm-project/vllm/issues/72551) [Bug][XPU] Per-channel int4 W4A16 models fail on XPU: `XPUwNa16LinearKernel` passes `group_size=-1` to `int4_gemm_w4a16` `intel-gpu` `quantization`
- [#72509](https://github.com/vllm-project/vllm/issues/72509) [Tracking]: DeepSeek-V4.1 disaggregated serving (DEP/PCP Prefill + EP32 Decode) on SM120 with RDMA `deepseek` `kv-connector`
- [#72508](https://github.com/vllm-project/vllm/issues/72508) [Bug][DSv4.1] AssertionError in _run_layers with --pipeline-parallel-size 2: SWA bounded replay leaves the second stage's layer loop empty `deepseek`
- [#72483](https://github.com/vllm-project/vllm/issues/72483) [Feature]: One-shot RoCE collectives for tensor parallelism across DGX Spark (GB10) nodes `feature request`
- [#72477](https://github.com/vllm-project/vllm/issues/72477) [Bug]: _quantize_pad_fp8_kernel overflows int32 token-stride offsets (s * stride_xs and s * stride_ys)
- [#72416](https://github.com/vllm-project/vllm/issues/72416) [RFC]: Inference re-transmit for sharded weight transfer: a worker pulls from a worker
- [#72387](https://github.com/vllm-project/vllm/issues/72387) [RFC]: Support `thinking_temperature` for separate thinking and answer sampling `RFC` `tool-calling`
- [#72415](https://github.com/vllm-project/vllm/issues/72415) [RFC] Resident Paged Block-Sparse FA4 Dispatch for DiffusionGemma on Hopper

#### 🔒 Closed Issues
- [#23497](https://github.com/vllm-project/vllm/issues/23497) [Bug]: FP4 not leverage on RTX 6000 Pro (Blackwell)
- [#30135](https://github.com/vllm-project/vllm/issues/30135) [Bug]: MXFP4 models still fall back to the Marlin kernel for RTX PRO 6000 (Blackwell SM120)
- [#31085](https://github.com/vllm-project/vllm/issues/31085) [Feature]: Add SM120 (RTX 6000/5000 Blackwell) support for native NVFP4 MoE kernels
- [#32685](https://github.com/vllm-project/vllm/issues/32685) [Feature]: Support multi-modal inputs for OpenAI Response API
- [#36627](https://github.com/vllm-project/vllm/issues/36627) [Performance]: qwen3.5 vs qwen3
- [#32653](https://github.com/vllm-project/vllm/issues/32653) [Usage]: CPU offload still results in out of VRAM error (Unsloth's DeepSeek R1)
- [#23161](https://github.com/vllm-project/vllm/issues/23161) [RFC]: Support Layer-Specific KV-Cache Dtype & Layout in V1 Engine for Hybrid Models
- [#37451](https://github.com/vllm-project/vllm/issues/37451) [Bug]: 0.17.1 - vllm serve deepseek-ai/DeepSeek-OCR-2 on H100 crashes during Capturing CUDA graphs (decode, FULL)
- [#36489](https://github.com/vllm-project/vllm/issues/36489) [Bug]: vllm 0.17.0 部署 Qwen3.5 397b-fp8版本运行过程中异常崩溃(vllm 0.17.0 crashed unexpectedly during deployment of Qwen3.5 397b-fp8 version.)
- [#34579](https://github.com/vllm-project/vllm/issues/34579) [Performance]: vLLM's throughput lags behind llama.cpp for single prompt
- [#33398](https://github.com/vllm-project/vllm/issues/33398) [RFC]: Layerwise KV cache offloading to support longer sequence length
- [#35519](https://github.com/vllm-project/vllm/issues/35519) [Bug]: Qwen3.5 NVFP4 models crash on ARM64 GB10 DGX Spark (CUDA illegal instruction during generation)
- [#63343](https://github.com/vllm-project/vllm/issues/63343) [Bug][DSv4.1][SM120] enable_adaptive_verification is rejected on SM120 — device-query-lens support is gated to SM90/SM100 only
- [#37435](https://github.com/vllm-project/vllm/issues/37435) Speculative/MTP draft config appears to drop target --hf-overrides (breaks long-context YaRN/RoPE extension)
- [#36237](https://github.com/vllm-project/vllm/issues/36237) [Bug]: Generation hangs until RAY_CGRAPH_get_timeout (300s) with Ray compiled DAG executor
- [#33099](https://github.com/vllm-project/vllm/issues/33099) [Bug]: vllm Requests stuck indefinitely
- [#28467](https://github.com/vllm-project/vllm/issues/28467) [Bug]: Persistent CPU RAM Growth and Container Restarts with QWEN2-2B on SageMaker, Unaffected by Cache Settings
- [#36432](https://github.com/vllm-project/vllm/issues/36432) [Bug]: ValueError: No user query found in messages QWEN 3.5 27B VLLM 0.16.0 NIGHTLY
- [#33142](https://github.com/vllm-project/vllm/issues/33142) [Feature]: Tequila/Sherry/BitNet and Ternary support
- [#35962](https://github.com/vllm-project/vllm/issues/35962) [RFC]: Add PPL and KLD to VLLM
- [#32116](https://github.com/vllm-project/vllm/issues/32116) [Bug]: Wen vllm engine core ready timeout because deepgemm warmup, apiserver exit,but engine core keep running
- [#31473](https://github.com/vllm-project/vllm/issues/31473) [Performance]: DeepSeek-V3.2 Performance Optimization Tracking
- [#35566](https://github.com/vllm-project/vllm/issues/35566) CUDA illegal memory access in MoE layer with MiniMax-M2.5 NVFP4 on Blackwell (SM120)
- [#36741](https://github.com/vllm-project/vllm/issues/36741) [Usage]: Not Working with latest version qwen3.5 9B AI MODEL
- [#36275](https://github.com/vllm-project/vllm/issues/36275) [Bug]: Qwen3.5 4b incompatibility
- [#35439](https://github.com/vllm-project/vllm/issues/35439) [Feature Request]: W4A8 (compressed-tensors) Kernel support for Blackwell SM100+
- [#37777](https://github.com/vllm-project/vllm/issues/37777) [Bug]: [OOM] DeepSeek-R1 Out of Memory
- [#33299](https://github.com/vllm-project/vllm/issues/33299) [Bug]: MTP does not mask embedding on position 0
- [#49480](https://github.com/vllm-project/vllm/issues/49480) [Bug]: vllm bench serve - huggingface datasets - "TypeError: string indices must be integers, not 'str'"
- [#68920](https://github.com/vllm-project/vllm/issues/68920) [Performance][ROCm] GLM-5.3 runs with no CUDA graphs on mixed steps on gfx942 since the ROCm breakable default was emptied, `VLLM_USE_BREAKABLE_CUDAGRAPH=1` wins back 3 to 9% of decode (v0.32.0 to v0.34.0)
- [#62028](https://github.com/vllm-project/vllm/issues/62028) [Bug]: EAGLE3 draft model with ModelOpt NVFP4 quantization fails to load — quant-excluded embed_tokens allocated as packed parameter
- [#61359](https://github.com/vllm-project/vllm/issues/61359) [Bug]: An explicit truncation_side drops the special tokens the tokenizer adds
- [#62510](https://github.com/vllm-project/vllm/issues/62510) [KV offload] OffloadingEventsTracker emits placeholder BlockStored for SSM-group checkpoints; routers cannot see where a hybrid prefix is reusable
- [#71730](https://github.com/vllm-project/vllm/issues/71730) [Feature]: Let the platform or model allow GQA DCP above tp_size // num_kv_heads
- [#65644](https://github.com/vllm-project/vllm/issues/65644) [Bug]: Streaming final usage chunk intermittently omits metrics.speculative_decoding while spec-decode Prometheus counters advance
- [#72406](https://github.com/vllm-project/vllm/issues/72406) [Bug]: Qwen/Qwen4-35B-A3B , nvfp4 KV cache is not supported with MLA (Multi-head Latent Attention) backends on B200
- [#72594](https://github.com/vllm-project/vllm/issues/72594) [Bug][Metrics] MFU estimated FLOPs/bytes counters lose integer precision above 2^53
- [#68424](https://github.com/vllm-project/vllm/issues/68424) [Bug]: stop strings silently ignored when no tokenizer is loaded
- [#72193](https://github.com/vllm-project/vllm/issues/72193) [Bug]: OffloadingConnector stores freed sliding-window blocks after a connector cache reset with running requests
- [#72711](https://github.com/vllm-project/vllm/issues/72711) NCCL error: unhandled cuda error when serving Qwen4-35B-A3B-FP8 with TP=4 on A100 (vllm/vllm-openai:qwen4)
- [#72658](https://github.com/vllm-project/vllm/issues/72658) [Feature]: Advertise KV routing capabilities for native gRPC workers
- [#70742](https://github.com/vllm-project/vllm/issues/70742) [Bug]: Hybrid Mamba/GDN models crash EngineCore with "Cannot get N free blocks from the pool" when a KV connector hit is loaded in the same step (MambaManager under-counts one block per group)
- [#61026](https://github.com/vllm-project/vllm/issues/61026) [Bug]: /v1/realtime drops session.update prompt and language, so Qwen3-ASR realtime always uses a fixed prompt
- [#62307](https://github.com/vllm-project/vllm/issues/62307) [Bug]: kv_transfer_params.prompt_token_ids replaces the rendered chat prompt on servers with no KV connector
- [#58273](https://github.com/vllm-project/vllm/issues/58273) [Bug]: Whisper LLM.generate has no HF generate_with_fallback (loops / empty EOT)

### SGLang (`sgl-project/sglang`)

**Stars:** 39,559 · **Open issues:** 8,133 · **Last push:** <1h ago

On December 8, 2026, there were no new releases for SGLang, but several significant pull requests were merged, enhancing performance across various components. Notably, enhancements such as the fusion of indexer head scores on SM80 in deepseek_v4 and the addition of an early-release instantiation for the decode radix top-k in minimax-m3 were implemented. Multiple performance improvements were made for AMD architectures, including fixes for DCP sparse MLA decode and optimizations in the dsv4 and dsv41 modules. Among the new issues, a critical bug was reported regarding HiCache's `DeepSeekV4PagedHostPool`, which led to massive overcounts in size metrics, prompting discussions on expert-aware decode batching.

#### ✅ Merged PRs
- [#54322](https://github.com/sgl-project/sglang/pull/54322) [Perf] [SM80] deepseek_v4: Fuse the indexer head scores into one kernel on SM80
- [#54279](https://github.com/sgl-project/sglang/pull/54279) [Perf] [SM80] deepseek_v4: Run the fused decode mHC post + combine + norm on SM80
- [#54733](https://github.com/sgl-project/sglang/pull/54733) [Perf] [NVIDIA] minimax-m3: Add an early-release instantiation of the decode radix top-k
- [#55520](https://github.com/sgl-project/sglang/pull/55520) [Fix] [AMD] dsa: Use two pipeline stages for DCP sparse MLA decode on Triton 3.9
- [#49563](https://github.com/sgl-project/sglang/pull/49563) [Perf] [AMD] dsv4: Decoder tail graphs and any-context breakable prefill graph for V4.1 on HIP
- [#56171](https://github.com/sgl-project/sglang/pull/56171) [Doc] [AMD] cookbook: Add single-GPU Qwen3.8-Flash-Next FP8 AgentX recipe on MI355X
- [#53023](https://github.com/sgl-project/sglang/pull/53023) [Perf] [AMD] dsv41: Faster prefill small kernels (SwiGLU MXFP8, indexer top-k, MXFP8 quant)
- [#52770](https://github.com/sgl-project/sglang/pull/52770) [Perf] [AMD] dsv41: Scheduler-side engram row staging on HIP
- [#51069](https://github.com/sgl-project/sglang/pull/51069) [Fix] [NPU] multimodal_gen: Fix LLaDA-Image support for NPU backend
- [#55384](https://github.com/sgl-project/sglang/pull/55384) [Perf] kv-shard: Pass the row's rotation base when a request releases
- [#51268](https://github.com/sgl-project/sglang/pull/51268) [Perf] [AMD] dsv41: Sparse attention on aiter opus for the V41_NEW KV layout (4/5)
- [#51267](https://github.com/sgl-project/sglang/pull/51267) [Perf] [AMD] dsv41: Run the gfx950 mHC boundary as one aiter FlyDSL mega-mHC launch (3/5)
- [#55987](https://github.com/sgl-project/sglang/pull/55987) [Feat] diffusion/model: support Vidu S3 Avatar and Editing
- [#55669](https://github.com/sgl-project/sglang/pull/55669) [Perf] custom-all-reduce: Retune the SM90 (H200) CARv2 table and enable 2shot_push
- [#55377](https://github.com/sgl-project/sglang/pull/55377) [Perf] [NVIDIA] qsa: Add SM120 sparse GQA prefill
- [#56221](https://github.com/sgl-project/sglang/pull/56221) [Chore] sgl-router: Bump serde_json to 1.0.157 for RUSTSEC-2026-0649/0650
- [#46786](https://github.com/sgl-project/sglang/pull/46786) [Fix] [AMD] deterministic: Use one partition in the MiniMax Gluon sparse prefill
- [#48426](https://github.com/sgl-project/sglang/pull/48426) [Fix] deterministic: Size the MQA-logits chunks without free memory
- [#50099](https://github.com/sgl-project/sglang/pull/50099) [Perf] [AMD] deterministic: Allow AITER MLA decode on gfx950 with a fixed KV split count
- [#54921](https://github.com/sgl-project/sglang/pull/54921) [Perf] [AMD] muse-spark/moe: Pick faster routed-expert MoE tiles for EP4 verify and BF16 prefill on gfx950 (Hyperloom)
- [#54375](https://github.com/sgl-project/sglang/pull/54375) [Test] elastic-ep: Register NIXL-based EP coverage in extra CI
- [#56144](https://github.com/sgl-project/sglang/pull/56144) [Deps] deepep: Bump sgl-deep-ep to 0.1.3.post2
- [#51888](https://github.com/sgl-project/sglang/pull/51888) [Perf] Inkling2: add small tiles for routed NVFP4 GEMMs
- [#56161](https://github.com/sgl-project/sglang/pull/56161) [Doc] [NPU] cookbook: add Qwen3.5 dense Atlas A3 recipes

#### 🐛 New Issues
- [#55997](https://github.com/sgl-project/sglang/issues/55997) [RFC] Expert-Aware Decode Batching for Paged-Experts 💬4
- [#56067](https://github.com/sgl-project/sglang/issues/56067) [Bug] HiCache: `DeepSeekV4PagedHostPool.size_per_token` is a per-page, per-layer size, so `load_back_bytes_total` and `hicache_backup_bytes_total` overcount 86-145x on DeepSeek-V4 💬3
- [#56197](https://github.com/sgl-project/sglang/issues/56197) [Bug] fp4_mx_block16 KV cache loses exact recall at 32k context 💬2
- [#56143](https://github.com/sgl-project/sglang/issues/56143) [Bug] EAGLE initialization calls a missing LFM2 MoE model method 💬2
- [#56029](https://github.com/sgl-project/sglang/issues/56029) [Feature] Include effective calibration and native recurrent-state representation in shared HiCache identities 💬2
- [#56136](https://github.com/sgl-project/sglang/issues/56136) [Bug] NGRAM JIT fails to compile: `size_t` is not declared in `result.h` 💬2
- [#56109](https://github.com/sgl-project/sglang/issues/56109) [Bug] HiCache storage still reloads stale KV after update_weights_from_disk(flush_cache=True) in v1.0.0 💬2
- [#56042](https://github.com/sgl-project/sglang/issues/56042) [Bug] [CI] test_disaggregation_unified_memory_swa fails on H100 since gpt-oss moved to the Marlin MXFP4 MoE on SM90 💬2
- [#56201](https://github.com/sgl-project/sglang/issues/56201) [Bug] fused_add_rmsnorm changes BF16 output across the 512-token boundary 💬1
- [#56249](https://github.com/sgl-project/sglang/issues/56249) [Bug] One `/v1/completions` request with `echo=true, logprobs=N` on a ~2.9K-token prompt OOMs in the input-logprob chunk and kills the whole server 💬1
- [#55922](https://github.com/sgl-project/sglang/issues/55922) [Feature] [RFC] Add an optional MFlashKV backend to the SGLang Unified Cache Linker
- [#56122](https://github.com/sgl-project/sglang/issues/56122) [Bug] GLM-5.3-Flash MTP + prefill CP: draft prefill extend crashes in cp_interleave_input_ids when the prompt pads to a larger prefill-graph bucket `bug` 💬1
- [#56153](https://github.com/sgl-project/sglang/issues/56153) [Bug] Engine initialization fails on LoRA paths that SGLang says it will ignore when LoRA is disabled 💬1
- [#56027](https://github.com/sgl-project/sglang/issues/56027) [Feature] Include effective calibration and native recurrent-state representation in shared HiCache identities 💬1
- [#55992](https://github.com/sgl-project/sglang/issues/55992) [Bug] DSA K-only short prefill crashes under interleave prefill CP BCG for non-bucket-aligned prompt lengths 💬1
- [#55926](https://github.com/sgl-project/sglang/issues/55926) [Feature] [RFC] Support `thinking_temperature` for separate thinking and answer sampling 💬1
- [#56267](https://github.com/sgl-project/sglang/issues/56267) [RFC] [Ascend] Establish SGLang NPU development skills
- [#56266](https://github.com/sgl-project/sglang/issues/56266) [Bug] `--enable-deterministic-inference` with fa3: on sliding-window layers a request's result changes when another request of the prefill batch is longer than the window
- [#56262](https://github.com/sgl-project/sglang/issues/56262) [Bug] `scale_shift_triton.py`: stale pre-`.contiguous()` strides passed to `select01` kernels (OOB reads for `B >= 2`) and wrong `scale_constant=0` scalar fast-path
- [#56261](https://github.com/sgl-project/sglang/issues/56261) [Bug] `lilicorr_topk_lse`: `-3e38` fill and unguarded `-inf` reductions produce `NaN` LSE, duplicate top-k IDs, and out-of-vocab IDs (`>= V`)
- [#56260](https://github.com/sgl-project/sglang/issues/56260) [Bug] `attn_residual.py`: `_mix_fused` / `_aggregate` silently drops tail columns when `H % 1024 != 0` (and writes nothing when `H < 1024`)
- [#55996](https://github.com/sgl-project/sglang/issues/55996) NPU Model Coverage & Automated Validation `npu` `diffusion`
- [#56209](https://github.com/sgl-project/sglang/issues/56209) [Cookbook / Benchmark] Qwen4-35B-A3B NVFP4 (Baseline / MTP / DFlash2) on RTX 5090 (SM120): cc=1 benchmarks and recipe feedback
- [#56189](https://github.com/sgl-project/sglang/issues/56189) [Bug] Context Parallel (attn-cp-size=2) + EAGLE on B300 with GLM-5.3 (MLA/DSA): startup assert in dense-fp8 DeepGEMM scale TMA alignment (v0.5.2x) and scheduler→detokenizer deadlock after the first CP batch (v1.0.x)
- [#56154](https://github.com/sgl-project/sglang/issues/56154) [Bug] Enabling LoRA on OPT-125M raises an AttributeError while computing the QKV buffer shape
- [#56141](https://github.com/sgl-project/sglang/issues/56141) [Bug] FP8 dummy loading reaches an unsupported Marlin tile shape
- [#56140](https://github.com/sgl-project/sglang/issues/56140) [Bug] OPT FP8 initialization fails during CUDA graph capture
- [#56139](https://github.com/sgl-project/sglang/issues/56139) [Bug] Transformers MoE model fails during CUDA graph capture on SGLang
- [#56098](https://github.com/sgl-project/sglang/issues/56098) [Feature] diffusion: Support ABot-World 0.5 Iris (realtime action-controlled world model) `new-model` `diffusion`
- [#56091](https://github.com/sgl-project/sglang/issues/56091) [Bug] batch_invariant bmm_kernel_persistent omits C_LARGE when promoting batch_idx to int64
- [#56060](https://github.com/sgl-project/sglang/issues/56060) [Feature] Ergo: support EPLB / non-contiguous expert placement — TP==EP prefill loses 10–25% to per-layer expert imbalance
- [#56058](https://github.com/sgl-project/sglang/issues/56058) [Bug] DeepGEMM does not find the pip nvcc: startup fails at deep_gemm.set_pdl without a system CUDA toolkit
- [#56049](https://github.com/sgl-project/sglang/issues/56049) [Bug] qsa: Qwen4 streaming session hits the `prefix_lens % ratio == 0` device-side assert and the server exits
- [#56048](https://github.com/sgl-project/sglang/issues/56048) [Bug] --offload-group-size (OffloaderV2) fails with TypeError for models without a submodule_accessor, e.g. Qwen2
- [#56045](https://github.com/sgl-project/sglang/issues/56045) [Bug] `wide_row_softmax_triton` (& `uno_tree._candidate_lse_partials_kernel`): all-`-inf` block NaN poisoning and hardcoded `logits` row stride
- [#56044](https://github.com/sgl-project/sglang/issues/56044) [Bug] `dcp_lse_combine_triton` stores `out_lse` using `recv_lse`'s strides, causing silent corruption / OOB writes for non-contiguous `recv_lse`
- [#56026](https://github.com/sgl-project/sglang/issues/56026) MMMU eval scores "Answer: Based on ..." / "Answer: Choice A" by the first letter of the word
- [#55994](https://github.com/sgl-project/sglang/issues/55994) bench_one_batch --prompt-filename reports throughput and input_len from --input-len, not from the prompts it ran
- [#55973](https://github.com/sgl-project/sglang/issues/55973) [RFC] Zero-patch frontier-model onboarding for out-of-tree platforms
- [#55958](https://github.com/sgl-project/sglang/issues/55958) [Feature] Keenable as an opt-in SGLANG_WEB_SEARCH_PROVIDER for built-in web search
- [#55951](https://github.com/sgl-project/sglang/issues/55951) [RFC] Resident Block-Sparse Split-KV Attention for Hopper dLLM Block Extend
- [#55941](https://github.com/sgl-project/sglang/issues/55941) [Bug] LFM2 non-streaming tool-call parsing drops text between and after tool calls
- [#55925](https://github.com/sgl-project/sglang/issues/55925) [Feature] Evaluate MFlashKV integration for SSD-backed KV caching

#### 🔒 Closed Issues
- [#38587](https://github.com/sgl-project/sglang/issues/38587) [Bug] Kimi-K3 strict tool-call grammar: additionalProperties dilutes a named property's type constraint
- [#42173](https://github.com/sgl-project/sglang/issues/42173) RFC: Capability-based device gating for CUDA-compatible OOT platforms
- [#22949](https://github.com/sgl-project/sglang/issues/22949) Development Roadmap (2026 Q2)
- [#30696](https://github.com/sgl-project/sglang/issues/30696) [RFC] RuntimeContext as the configuration API
- [#42774](https://github.com/sgl-project/sglang/issues/42774) [Bug] Falcon-H1 crashes with an illegal memory access on the first request under the default breakable prefill CUDA graph
- [#41731](https://github.com/sgl-project/sglang/issues/41731) [Bug] `/v1/messages`: a `stop_sequences` hit is reported as `end_turn` with `stop_sequence: null`
- [#53615](https://github.com/sgl-project/sglang/issues/53615) [Bug] Jet-Nemotron/JetVLM with --enable-unified-memory never write back their linear-attention state (plain @input_guard on FusedRecurrentUpdateFunction)
- [#43239](https://github.com/sgl-project/sglang/issues/43239) [HiCache] NVFP4 KV + kernel io-backend: host pool row geometry mismatch and block scales never transported (packed MTP draft silently corrupted, accept length pinned to 1.0)
- [#43196](https://github.com/sgl-project/sglang/issues/43196) [Feature] Reuse model-owned MTP weight selection before Default and RunAI shard reads
- [#43144](https://github.com/sgl-project/sglang/issues/43144) [Feature] Public, non-fatal way for a model or plugin to refuse online weight updates, also honoured by `begin_weight_update`
- [#43139](https://github.com/sgl-project/sglang/issues/43139) [Feature] Let a general plugin provide the weight offloader, with a post-load step that receives the loaded model
- [#43156](https://github.com/sgl-project/sglang/issues/43156) [Bug] HarmonyParser silently deletes streamed content that is a prefix of "commentary"
- [#43153](https://github.com/sgl-project/sglang/issues/43153) [Bug] Qwen3CoderDetector silently flips boolean parameters to `false` when the value has surrounding whitespace
- [#43148](https://github.com/sgl-project/sglang/issues/43148) [Bug] HermesDetector reorders streamed normal text across a tool call
- [#43118](https://github.com/sgl-project/sglang/issues/43118) [Bug] Kimi-K3 strict tool grammar: a free-text string argument can close itself early and smuggle in arguments the schema forbids
- [#42559](https://github.com/sgl-project/sglang/issues/42559) [Feature] Support Whisper speech translation (task="translate" / /v1/audio/translations)
- [#43087](https://github.com/sgl-project/sglang/issues/43087) [Bug] trtllm_mha: a NaN left in a reused KV page turns later requests into NaN
- [#43050](https://github.com/sgl-project/sglang/issues/43050) Idle-wake hang at _low_ratio_index_topk_dense when --sleep-on-idle is enabled (post-#40111 prefill host-sync path)
- [#43038](https://github.com/sgl-project/sglang/issues/43038) [Qwen4-Exp] aux-hidden capture at stage boundaries yields the hyper-connection-wide stream — intended width contract for consumers?
- [#56027](https://github.com/sgl-project/sglang/issues/56027) [Feature] Include effective calibration and native recurrent-state representation in shared HiCache identities
- [#54414](https://github.com/sgl-project/sglang/issues/54414) [Bug] DeepSeek-V4.1-Flash output differences between TP4 and TP8
- [#55992](https://github.com/sgl-project/sglang/issues/55992) [Bug] DSA K-only short prefill crashes under interleave prefill CP BCG for non-bucket-aligned prompt lengths
- [#54244](https://github.com/sgl-project/sglang/issues/54244) [Bug] [sgl_kernel] merge_state_v2: overwrites out-of-slice memory on strided output and fails on empty batch
- [#48837](https://github.com/sgl-project/sglang/issues/48837) [Bug] PD decode server fails to start with CUDA OOM on hybrid mamba models: mamba memory budget ignores decode extra slots and pre-allocated speculative states

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 138,119 · **Open issues:** 2,922 · **Last push:** <1h ago

Today, several new versions of llama.cpp were released, including b13069, which fixes the ROUND function in Vulkan for values below 0.5 and large odd integers, and b13068, which optimizes expert fetching with direct I/O by implementing more efficient pinning logic. Additionally, b13067 addresses issues with the adjugate experts' input and routing weights in Grovemoe. Among the new hot issues, #34033 raises concerns about a Vulkan regression causing command submission failures on RX 580 GPUs, highlighting potential memory usage problems. Overall, the day featured key optimizations and critical bug fixes contributing to the robustness of the system.

#### 🚀 New Releases
- [b13069](https://github.com/ggml-org/llama.cpp/releases/tag/b13069) b13069
- [b13068](https://github.com/ggml-org/llama.cpp/releases/tag/b13068) b13068
- [b13067](https://github.com/ggml-org/llama.cpp/releases/tag/b13067) b13067
- [b13065](https://github.com/ggml-org/llama.cpp/releases/tag/b13065) b13065
- [b13059](https://github.com/ggml-org/llama.cpp/releases/tag/b13059) b13059
- [b13056](https://github.com/ggml-org/llama.cpp/releases/tag/b13056) b13056
- [b13054](https://github.com/ggml-org/llama.cpp/releases/tag/b13054) b13054
- [b13053](https://github.com/ggml-org/llama.cpp/releases/tag/b13053) b13053
- [b13051](https://github.com/ggml-org/llama.cpp/releases/tag/b13051) b13051
- [b13050](https://github.com/ggml-org/llama.cpp/releases/tag/b13050) b13050

#### ✅ Merged PRs
- [#33868](https://github.com/ggml-org/llama.cpp/pull/33868) CUDA: fuse the GDN conv state and prologue chains
- [#33944](https://github.com/ggml-org/llama.cpp/pull/33944) docs: fix typo in CUDA-FEDORA.md (`dose` -> `does`)
- [#34005](https://github.com/ggml-org/llama.cpp/pull/34005) webgpu : use row strides in CUMSUM and index rows past one dispatch dimension
- [#34016](https://github.com/ggml-org/llama.cpp/pull/34016) hexagon: avoid qf32 branch PHI miscompile in hvx_copy_f32_f16_loop_body
- [#33385](https://github.com/ggml-org/llama.cpp/pull/33385) sycl : support weight scales in MUL_MAT and MUL_MAT_ID
- [#33835](https://github.com/ggml-org/llama.cpp/pull/33835) server: notify download progress for router clients
- [#34030](https://github.com/ggml-org/llama.cpp/pull/34030) ggml-alloc: reuse view parents in place
- [#33999](https://github.com/ggml-org/llama.cpp/pull/33999) metal : optimize F8_E4M3 dequantization
- [#34025](https://github.com/ggml-org/llama.cpp/pull/34025) metal : support kv_rows for F8_E4M3 FLASH_ATTN_EXT
- [#34000](https://github.com/ggml-org/llama.cpp/pull/34000) ui: settings dialog rework and chat form refinements
- [#33898](https://github.com/ggml-org/llama.cpp/pull/33898) ui: auto-compaction that keeps the files and tools its summary replaced
- [#33709](https://github.com/ggml-org/llama.cpp/pull/33709) ggml : skip zero-size reads in ggml_backend_tensor_get_async
- [#33978](https://github.com/ggml-org/llama.cpp/pull/33978) metal : skip FA F16 KV scratch on the sparse path
- [#33682](https://github.com/ggml-org/llama.cpp/pull/33682) CUDA: sparse flash attention decode for a q8_0 K/V cache
- [#33990](https://github.com/ggml-org/llama.cpp/pull/33990) metal : enable sparse FA path for F8_E4M3 KV cache
- [#33716](https://github.com/ggml-org/llama.cpp/pull/33716) ggml-backend: in-place op must be scheduled on a backend that can write the tensor
- [#33867](https://github.com/ggml-org/llama.cpp/pull/33867) webgpu : use Taylor series for webgpu ELU, XIELU, and EXPM1
- [#33820](https://github.com/ggml-org/llama.cpp/pull/33820) jinja : write floats as Python's str() in {{ x }}
- [#33777](https://github.com/ggml-org/llama.cpp/pull/33777) server : clear the prompt of slots aborted by a failed decode
- [#33528](https://github.com/ggml-org/llama.cpp/pull/33528) vulkan : fix ROUND for values just below 0.5 and large odd integers
- [#33966](https://github.com/ggml-org/llama.cpp/pull/33966) Don't fetch experts with direct I/O if already pinned
- [#33071](https://github.com/ggml-org/llama.cpp/pull/33071) grovemoe : fix adjugate experts input and routing weights
- [#33984](https://github.com/ggml-org/llama.cpp/pull/33984) ui: one source of truth for duplicated constants, enums and helpers
- [#33983](https://github.com/ggml-org/llama.cpp/pull/33983) ui: merge near-duplicate components and hooks
- [#33982](https://github.com/ggml-org/llama.cpp/pull/33982) ui: quiet the proxy, props and tools errors in the story logs
- [#33884](https://github.com/ggml-org/llama.cpp/pull/33884) jinja : fix value_compare ignoring op for other value pairs
- [#33964](https://github.com/ggml-org/llama.cpp/pull/33964) ui: what fills the context, and an alert before tool changes re-process it
- [#33896](https://github.com/ggml-org/llama.cpp/pull/33896) model, convert : support untied lm_head for command-r and cohere2
- [#33980](https://github.com/ggml-org/llama.cpp/pull/33980) ui: remove dead code
- [#33802](https://github.com/ggml-org/llama.cpp/pull/33802) vocab: fix the int32 overflow of the detokenized length

#### 🐛 New Issues
- [#34033](https://github.com/ggml-org/llama.cpp/issues/34033) Eval bug: Vulkan regression on RX 580: command submission failure due to increased memory usage `bug-unconfirmed` 💬2
- [#33977](https://github.com/ggml-org/llama.cpp/issues/33977) LFM3: next-token logprobs differ from transformers on long prompts (up to ~0.33 nats) 💬2
- [#34067](https://github.com/ggml-org/llama.cpp/issues/34067) [SYCL] Qwen4-35B-A3B (qwen4exp MoE) hangs in ggml_sycl_mul_mat on MoE router logits — ngl=2 works, ngl>=3 hangs (Arc Pro B70) 💬1
- [#34012](https://github.com/ggml-org/llama.cpp/issues/34012) Misc. bug: Tool-call grammar silently renames a call to an unlisted tool into a listed one `bug-unconfirmed` 💬1
- [#33969](https://github.com/ggml-org/llama.cpp/issues/33969) Eval bug: Qwen4-35B-A3B image reading regressed after 8f50b1db9 (dense table OCR 53–56/60 → 12–28/60, invented cells), still present in b13043 `bug-unconfirmed` 💬1
- [#33970](https://github.com/ggml-org/llama.cpp/issues/33970) Misc. bug: default --cache-ram evicts mmap'd --n-cpu-moe experts on RAM-tight machines, requests slow from seconds to minutes `bug-unconfirmed` 💬1
- [#34050](https://github.com/ggml-org/llama.cpp/issues/34050) Misc. bug: llama-server does not detect mid-prefill disconnect for <1s prompts when return_progress is false `bug-unconfirmed` 💬1
- [#33972](https://github.com/ggml-org/llama.cpp/issues/33972) Misc. bug: scripts/moe-cache-tune.py: ValueError: min() iterable argument is empty at line 595 after a negative time-model fit 💬1
- [#34069](https://github.com/ggml-org/llama.cpp/issues/34069) Vulkan: Qwen4-35B-A3B decode is GPU-bound on Intel Iris Xe, slower than Qwen3.6-35B-A3B at the same size
- [#34068](https://github.com/ggml-org/llama.cpp/issues/34068) Feature Request: Introduce a separate flag for the quantization of the lightning indexer `enhancement`
- [#34066](https://github.com/ggml-org/llama.cpp/issues/34066) Misc. bug: llama-server /v1/messages returns 500 for a missing messages field and 200 for a non-array one
- [#34065](https://github.com/ggml-org/llama.cpp/issues/34065) Misc. bug: llama-server: a request logit_bias drops the --ignore-eos ban, and ignore_eos: false does not lift it
- [#34063](https://github.com/ggml-org/llama.cpp/issues/34063) ggml-cpu: add ARM dotprod Q5_0 4x4 repack for MUL_MAT to close a prefill gap `enhancement`
- [#34048](https://github.com/ggml-org/llama.cpp/issues/34048) Misc. bug: Intel ARC Remaining in high power state from lingering processes after model unload. `bug-unconfirmed`
- [#34044](https://github.com/ggml-org/llama.cpp/issues/34044) Zero-copy substrate for the language↔C boundary (llama_batch_ext + llama_token_data_array)
- [#34039](https://github.com/ggml-org/llama.cpp/issues/34039) llama-graph: multi-stream attention split truncates tail token rows when n_tokens % n_stream != 0
- [#34029](https://github.com/ggml-org/llama.cpp/issues/34029) Misc. bug: ggml-backend: reading static device info initializes the device and wastes VRAM on GPUs that is not being used `bug-unconfirmed`
- [#34018](https://github.com/ggml-org/llama.cpp/issues/34018) Feature Request / RFC: hexagon, qwen4exp: TileWeave O(1) sparse QSA attention with compact I32 pool masks
- [#34017](https://github.com/ggml-org/llama.cpp/issues/34017) Eval bug: ggml-hexagon: Q6_K W8A8 HMX produces severe accuracy corruption with default GGML_HEXAGON_MM_FWHT=1
- [#34019](https://github.com/ggml-org/llama.cpp/issues/34019) convert_lora_to_gguf: support PEFT 0.22 unsloth_fused_expert_lora 3D MoE tensors on qwen4exp
- [#34007](https://github.com/ggml-org/llama.cpp/issues/34007) Feature Request: adding a static lookup tree, confidence-gated, as speculative drafter `enhancement`
- [#34006](https://github.com/ggml-org/llama.cpp/issues/34006) mtmd video: buffer input >4 GB fails on Windows - single fwrite hits the CRT 32-bit limit (ERROR_INVALID_PARAMETER), ffprobe receives 0 bytes
- [#34002](https://github.com/ggml-org/llama.cpp/issues/34002) Eval bug: Vulkan async transfer queue races with compute queue reads, copies, and allreduce
- [#33967](https://github.com/ggml-org/llama.cpp/issues/33967) Misc. bug: cudart package misses nvJitLink, CUDA backend silently falls back to CPU
- [#33979](https://github.com/ggml-org/llama.cpp/issues/33979) glm5-next: 1M context hits a 4 GiB single k-pool gather allocation on gfx1151 Vulkan
- [#33971](https://github.com/ggml-org/llama.cpp/issues/33971) Cryptographic & Post-Quantum Readiness Summary (CBOM Grade C)

#### 🔒 Closed Issues
- [#27546](https://github.com/ggml-org/llama.cpp/issues/27546) Misc. bug: OpenVINO on i5 1345u GPU throws exception
- [#31072](https://github.com/ggml-org/llama.cpp/issues/31072) Get ready for qwen4
- [#26964](https://github.com/ggml-org/llama.cpp/issues/26964) Misc. bug: Latest Windows ROCM not using GPU
- [#31043](https://github.com/ggml-org/llama.cpp/issues/31043) Feature Request: Add SOTA on-device TTS model Phonon by Gradium
- [#33369](https://github.com/ggml-org/llama.cpp/issues/33369) Misc. bug: (regression): Vulkan: since #28898 Inkling-2-Mini (inkling2_loop) keeps ~6.2 GiB of weights in the CPU buffer despite -ngl 99, prompt processing 5x slower
- [#29048](https://github.com/ggml-org/llama.cpp/issues/29048) Feature Request: Make HIP and CUDA crash compilation
- [#29783](https://github.com/ggml-org/llama.cpp/issues/29783) CUDA: Qwen3.5-122B-A10B (Gated DeltaNet) crashes at first request on sm_70 - no prefill progress, instant kernel-launch rejection
- [#29167](https://github.com/ggml-org/llama.cpp/issues/29167) [SYCL] Gated DeltaNet produces token soup on long prompts (greedy fails, dense models fine to 131K+)
- [#30973](https://github.com/ggml-org/llama.cpp/issues/30973) Misc. bug: Metal aborts on MUL_MAT with BF16 src1 at K >= 64, batch > 8 (no BF16 mul_mm kernel)
- [#30816](https://github.com/ggml-org/llama.cpp/issues/30816) Misc. bug: llama-server /v1/rerank pastes the document into a query that contains the literal text {document}
- [#31052](https://github.com/ggml-org/llama.cpp/issues/31052) Eval bug: Running Flint (by Recursive) on GPU (Intel Iris Xe, Windows) using Vulkan, shows ErrorOutOfDeviceMemory even though memory is available
- [#30349](https://github.com/ggml-org/llama.cpp/issues/30349) Misc. bug: communcation between llama-server router and instances should be authenticated
- [#31041](https://github.com/ggml-org/llama.cpp/issues/31041) Misc. bug: Llama delivered via one-line install script provided the Vulkan version instead of the CUDA version
- [#31112](https://github.com/ggml-org/llama.cpp/issues/31112) Add KailA architecture support
- [#31115](https://github.com/ggml-org/llama.cpp/issues/31115) Eval bug: Nemotron Vulkan Intel Core Ultra 5 125H
- [#31124](https://github.com/ggml-org/llama.cpp/issues/31124) Feature Request: Dflash support for odd number cards (3x3060) with sm tensor - qwen3.8-27b
- [#33833](https://github.com/ggml-org/llama.cpp/issues/33833) router: download progress is not reported
- [#33727](https://github.com/ggml-org/llama.cpp/issues/33727) Eval bug: llama-server aborts with pos_min == -1, but n_past > 0 on the request after a failed compute-buffer allocation
- [#33357](https://github.com/ggml-org/llama.cpp/issues/33357) vulkan: op_round in unary.comp misrounds 0.49999997f and odd integers in [2^23, 2^24)
- [#33859](https://github.com/ggml-org/llama.cpp/issues/33859) Eval bug: Command R / Command R7B checkpoints with an untied lm_head fail to convert (Can not map tensor 'lm_head.weight')

### Ollama (`ollama/ollama`)

**Stars:** 189,556 · **Open issues:** 5,005 · **Last push:** 3h ago

On December 8, 2026, there were no new releases for Ollama, but several important features were merged into the codebase. Noteworthy updates include the enhancement of the OpenAI integration to retain assistant text in responses with tool calls and a new functionality that allows the MLX runner to manage retained arrays within Metal's resource limits. Other significant merges involved improvements in response handling, such as ensuring message items close before reasoning streams and maintaining a consistent timestamp across response events. A new issue has emerged regarding the KV cache not being reused when switching thinking levels, which may impact performance in specific use cases.

#### ✅ Merged PRs
- [#20182](https://github.com/ollama/ollama/pull/20182) openai: keep assistant text in responses with tool calls
- [#19769](https://github.com/ollama/ollama/pull/19769) mlxrunner: batch drafting proposals and recurrent replay
- [#20257](https://github.com/ollama/ollama/pull/20257) anthropic: keep every thinking block when converting assistant messages
- [#20184](https://github.com/ollama/ollama/pull/20184) openai: close the message item before reasoning in responses streams
- [#20090](https://github.com/ollama/ollama/pull/20090) app: render chat sidebar history in batches
- [#20261](https://github.com/ollama/ollama/pull/20261) mlxrunner: keep retained arrays under MLX's Metal resource limit
- [#20156](https://github.com/ollama/ollama/pull/20156) ci: restore docker cache import, unpin buildx, harden apt mirror
- [#20186](https://github.com/ollama/ollama/pull/20186) cli: set thinking levels according to the model
- [#20260](https://github.com/ollama/ollama/pull/20260) integration: default num_predict to 8k
- [#20147](https://github.com/ollama/ollama/pull/20147) mlxrunner/molmo3: end the turn when plain chat starts a point
- [#20110](https://github.com/ollama/ollama/pull/20110) harmony: handle built-in python calls without JSON parsing
- [#19106](https://github.com/ollama/ollama/pull/19106) openai: keep one created_at across Responses stream events
- [#19110](https://github.com/ollama/ollama/pull/19110) anthropic: stream thinking after text or tool_use as a new block
- [#20183](https://github.com/ollama/ollama/pull/20183) apicompattest: test compatible endpoints with the same model outputs

#### 🐛 New Issues
- [#20253](https://github.com/ollama/ollama/issues/20253) KV cache is not reused when switching thinking levels ( qwen4 35b ) `bug` 💬8
- [#20254](https://github.com/ollama/ollama/issues/20254) Do decision models (/v1/systemone) honor OLLAMA_NUM_PARALLEL? `bug` 💬8
- [#20241](https://github.com/ollama/ollama/issues/20241) Qwen4-35B-A3B-Heretic GGUF: CUDA init crash on load, and Traditional Chinese input misread as binary/mojibake on CPU fallback 💬4
- [#20247](https://github.com/ollama/ollama/issues/20247) ollama launch deepseek-harness fails to configure `bug` 💬1
- [#20266](https://github.com/ollama/ollama/issues/20266) ministral-3:3b tool parser returns HTTP 500 ("invalid character '\t' in string literal") on tab-indented code edits
- [#20250](https://github.com/ollama/ollama/issues/20250) Littlebit 2 implementation `feature request`
- [#20246](https://github.com/ollama/ollama/issues/20246) "ollama launch deepseek" convenience shortcut `feature request`
- [#20244](https://github.com/ollama/ollama/issues/20244) ollama pull: a stalled part discards everything it downloaded in that attempt (HTTP/1.1 connections) `bug`

#### 🔒 Closed Issues
- [#20241](https://github.com/ollama/ollama/issues/20241) Qwen4-35B-A3B-Heretic GGUF: CUDA init crash on load, and Traditional Chinese input misread as binary/mojibake on CPU fallback
- [#20216](https://github.com/ollama/ollama/issues/20216) mlx runner panic: [metal::malloc] Resource limit (499000) exceeded during long agentic session (qwen4:35b-a3b-nvfp4)"
- [#20240](https://github.com/ollama/ollama/issues/20240) lib/ollama/libmtmd.so.0 has SONAME libmtmd.so.1
- [#20068](https://github.com/ollama/ollama/issues/20068) MLX runner: prefix cache never stores for qwen3.8:27b-mlx after 0.40.19 (cache miss, matched=N cached=0 on every request) — ~5x slower repeat prompts
- [#19958](https://github.com/ollama/ollama/issues/19958) /v1/responses stream: reasoning after text reuses the open message's output_index

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,709 · **Open issues:** 6,056 · **Last push:** <1h ago

Today, LiteLLM released version 1.112.3, which included five merged pull requests focused on important bug fixes and optimizations but required no action for users to upgrade. Notably, critical fixes addressed the handling of embedded dimensions, TLS key logging, and sign-in protocols for the Moyai deployment. Additionally, version 1.108.27 (LTS) is now available, offering a stable choice for users seeking long-term support. Among new issues, a significant bug was reported concerning a 500 `RuntimeError: Stream consumed` crash when using form-encoded data on the POST /v1/search endpoint, signaling a priority for developers in the upcoming patches.

#### 🚀 New Releases
- [v1.112.3](https://github.com/BerriAI/litellm/releases/tag/v1.112.3) v1.112.3
- [v1.108.27](https://github.com/BerriAI/litellm/releases/tag/v1.108.27) 1.108.27 (LTS)

#### ✅ Merged PRs
- [#57107](https://github.com/BerriAI/litellm/pull/57107) fix(gateway): accept only the connected Moyai deployment's exact sign-in callback
- [#57060](https://github.com/BerriAI/litellm/pull/57060) fix(infinity): send embedding dimensions as dimensions instead of output_dimension
- [#57065](https://github.com/BerriAI/litellm/pull/57065) fix(voyage): leave encoding_format out of embedding requests when it is "float"
- [#57087](https://github.com/BerriAI/litellm/pull/57087) fix(cli): disable TLS key logging in the Antigravity loopback forwarder
- [#56173](https://github.com/BerriAI/litellm/pull/56173) fix(httpx): keep async retry clients alive through streaming
- [#57064](https://github.com/BerriAI/litellm/pull/57064) fix(gateway): read the Moyai connection from the primary database at every sign-in decision
- [#57092](https://github.com/BerriAI/litellm/pull/57092) test(vertex_ai): speed up the batch json_schema memory tests on lts/1.108.x (backport #56420)
- [#56092](https://github.com/BerriAI/litellm/pull/56092) feat(antigravity): relay Google subscription traffic through LiteLLM with dual auth and client usage
- [#55344](https://github.com/BerriAI/litellm/pull/55344) fix(proxy): reserve TPM for each Responses WebSocket turn
- [#57066](https://github.com/BerriAI/litellm/pull/57066) test(ui): use the Add Model button in the CoralBricks test
- [#56967](https://github.com/BerriAI/litellm/pull/56967) feat(otel): let metric include_list name values inside metadata fields
- [#57069](https://github.com/BerriAI/litellm/pull/57069) docs(pr-template): clarify the internal Validation Suite
- [#52343](https://github.com/BerriAI/litellm/pull/52343) fix(mcp): keep only advertised prior-grant scopes on managed OAuth re-authorization
- [#56443](https://github.com/BerriAI/litellm/pull/56443) fix(db): honor connect_timeout on the native pool
- [#57062](https://github.com/BerriAI/litellm/pull/57062) test(vertex-ai): isolate memory measured by the BigQuery upload test
- [#56901](https://github.com/BerriAI/litellm/pull/56901) fix(runwayml): map 1792x1024 and 1024x1792 image sizes to ratios gen4_image accepts
- [#56903](https://github.com/BerriAI/litellm/pull/56903) fix(anthropic): keep thinking requests on chat completions for deployments pinned to mode chat
- [#57055](https://github.com/BerriAI/litellm/pull/57055) fix(bedrock): send pass-through calls the model id chat completions sends (lts/1.108.x)
- [#56604](https://github.com/BerriAI/litellm/pull/56604) fix(bedrock): sign for the AWS host's region and send invoke to a model_id ARN's region
- [#49818](https://github.com/BerriAI/litellm/pull/49818) test(e2e): cover switching models between turns of one codex session
- [#56892](https://github.com/BerriAI/litellm/pull/56892) fix(fireworks_ai): send rerank accounts/ model paths unchanged
- [#55972](https://github.com/BerriAI/litellm/pull/55972) fix(rust-redis-client): decrypt the Redis TLS client key with aws-lc-rs in the fips build
- [#56985](https://github.com/BerriAI/litellm/pull/56985) fix(cost-map): backport the runwayml/kling_4 4K rate to rc/1.113.0 (#56286)
- [#57003](https://github.com/BerriAI/litellm/pull/57003) fix(gateway): stop renewing Moyai sign-ins after an admin disconnects it
- [#54275](https://github.com/BerriAI/litellm/pull/54275) fix(proxy): bill a refused /v1/messages stream on one failure row with the upstream's tokens
- [#56897](https://github.com/BerriAI/litellm/pull/56897) fix(proxy): return 415 for form-encoded bodies on /v1/search
- [#57029](https://github.com/BerriAI/litellm/pull/57029) fix(docs): fix dead cosign link in SECURITY.md
- [#56916](https://github.com/BerriAI/litellm/pull/56916) fix(mcp): let stdio teardown finish when a tool call is cancelled
- [#56814](https://github.com/BerriAI/litellm/pull/56814) fix(spend): keep the proxy-stamped agent fields on every spend row
- [#56806](https://github.com/BerriAI/litellm/pull/56806) ci: warn when a breaking-change pr has no compatibility plan
- [#57019](https://github.com/BerriAI/litellm/pull/57019) test(otel): expect tags on Langfuse spans
- [#57028](https://github.com/BerriAI/litellm/pull/57028) fix(docs): fix dead docs urls in provider_endpoints_support.json
- [#57030](https://github.com/BerriAI/litellm/pull/57030) fix(gemini): backport #52212 to lts/1.108.x so thought signatures survive proxy model names without gemini
- [#56671](https://github.com/BerriAI/litellm/pull/56671) fix(gemini): keep thought signatures for tuned Vertex Gemini endpoints and cut them from tuple tool calls
- [#57027](https://github.com/BerriAI/litellm/pull/57027) chore(ui): regenerate the dashboard API types
- [#56909](https://github.com/BerriAI/litellm/pull/56909) fix(vertex_ai): keep Gemini finish reason and request IDs on malformed empty responses
- [#56888](https://github.com/BerriAI/litellm/pull/56888) fix(docs): remove dead provider docs links and fix cosign link in README
- [#56679](https://github.com/BerriAI/litellm/pull/56679) test(integration): read the auth cache through AuthObject keys in the Redis recovery probe
- [#56676](https://github.com/BerriAI/litellm/pull/56676) test(budgets): expect the scopes relation in budget info
- [#57005](https://github.com/BerriAI/litellm/pull/57005) fix(rust_forward): set tcp_nodelay on the private listener python serves
- [#57022](https://github.com/BerriAI/litellm/pull/57022) fix(bedrock): send Amazon Ergo's effort as reasoning.effort and drop sampling and stop on Converse (lts/1.108.x)
- [#57002](https://github.com/BerriAI/litellm/pull/57002) fix(bedrock): send Amazon Ergo's effort as reasoning.effort and drop sampling and stop on Converse
- [#57010](https://github.com/BerriAI/litellm/pull/57010) test(ui): use the Add Model button for federation tests
- [#57011](https://github.com/BerriAI/litellm/pull/57011) test(health-check): expect the Responses probe output cap
- [#56124](https://github.com/BerriAI/litellm/pull/56124) feat(mcp): per-key and per-team mcp_tool_search ranking
- [#56480](https://github.com/BerriAI/litellm/pull/56480) fix(mcp): count each tool request once toward RPM limits
- [#56946](https://github.com/BerriAI/litellm/pull/56946) fix(runwayml): bill gen4_image at the rate of the resolution Runway renders
- [#56737](https://github.com/BerriAI/litellm/pull/56737) perf(agents): skip the cache lease for an Entra client already known unbound
- [#56913](https://github.com/BerriAI/litellm/pull/56913) fix(minimax): report TTS errors that MiniMax returns in base_resp with HTTP 200
- [#56415](https://github.com/BerriAI/litellm/pull/56415) fix(responses)!: check reasoning mode and context on native /v1/responses like the chat bridge
- [#56963](https://github.com/BerriAI/litellm/pull/56963) fix(cohere): send strict_tools instead of per-tool strict and drop tool call index on v2 chat for lts/1.108.x
- [#56953](https://github.com/BerriAI/litellm/pull/56953) test(integration): drain earlier tests' queued logs before the stream TTFT test counts successes
- [#56930](https://github.com/BerriAI/litellm/pull/56930) fix(mistral): send transcription list params as repeated form fields and dict params as JSON
- [#56954](https://github.com/BerriAI/litellm/pull/56954) feat(terraform): add jwt_issuer to litellm_jwt_key_mapping
- [#56976](https://github.com/BerriAI/litellm/pull/56976) perf(import): load openai.resources on the first text completion
- [#56889](https://github.com/BerriAI/litellm/pull/56889) fix(perplexity): stop forwarding encoding_format float on embeddings
- [#56935](https://github.com/BerriAI/litellm/pull/56935) fix(ui): make LiteLLM Lens selectable in Chat tools
- [#56979](https://github.com/BerriAI/litellm/pull/56979) test(mcp): backport oauth refresh retry test to rc/1.113.0 (#55638)
- [#56389](https://github.com/BerriAI/litellm/pull/56389) fix(proxy): load registered Python guardrails when Terraform creates a rule
- [#56959](https://github.com/BerriAI/litellm/pull/56959) fix(cost-map): add Databricks Amazon Ergo cache rates and rebuild the bridge when the cost map changes
- [#56932](https://github.com/BerriAI/litellm/pull/56932) fix(models): keep the team model from importing the proxy when litellm is imported
- [#56931](https://github.com/BerriAI/litellm/pull/56931) chore(ui): regenerate the lazy OpenAPI snapshot and dashboard API types
- [#56973](https://github.com/BerriAI/litellm/pull/56973) refactor(ui): simplify model management navigation
- [#56907](https://github.com/BerriAI/litellm/pull/56907) fix(groq): forward timestamp_granularities on transcriptions
- [#54095](https://github.com/BerriAI/litellm/pull/54095) fix(responses): read encrypted reasoning past turn settings in thinking signatures
- [#56962](https://github.com/BerriAI/litellm/pull/56962) fix(bedrock): stream text, finish reason and usage for Bedrock Mistral chat models on bedrock/invoke (lts/1.108.x)
- [#56240](https://github.com/BerriAI/litellm/pull/56240) fix(token_counter): count custom tool calls instead of raising

#### 🐛 New Issues
- [#56821](https://github.com/BerriAI/litellm/issues/56821) [Bug]: 500 `RuntimeError: Stream consumed` crash on POST /v1/search when Content-Type is form-encoded `bug` 💬2
- [#56862](https://github.com/BerriAI/litellm/issues/56862) README: provider table links to docs pages that return 404 (palm, maritalk, pinstripes, sail) and a broken cosign link `bug` 💬2
- [#56838](https://github.com/BerriAI/litellm/issues/56838) [Bug]: an unmanaged batch is billed again on every retrieve after the cost poller has billed it `llm translation` 💬2
- [#56822](https://github.com/BerriAI/litellm/issues/56822) [Bug]: Nested total_timeout_held scopes rearm deadline while outer hold is active and mask timeout with RuntimeError 💬2
- [#56850](https://github.com/BerriAI/litellm/issues/56850) [Bug]: /v1/messages via the chat adapter (Bedrock Converse) bills a cache-blind estimate on disconnect `llm translation` 💬1
- [#56883](https://github.com/BerriAI/litellm/issues/56883) OpenAI shuts down gpt-audio on January 20, 2027 (gpt_audio_transformation.py) `llm translation` 💬1
- [#56941](https://github.com/BerriAI/litellm/issues/56941) [Bug]: /v1/messages agentic-loop follow-up is sent with max_tokens=1024 `llm translation` 💬1
- [#56969](https://github.com/BerriAI/litellm/issues/56969) [Bug]: cache_control_injection_points places a 5m mark ahead of a client 1h mark, and Anthropic rejects the request `llm translation` `claude code` 💬1
- [#56851](https://github.com/BerriAI/litellm/issues/56851) [Bug]: client disconnect before the first streamed chunk writes no spend log `llm translation` 💬1
- [#56865](https://github.com/BerriAI/litellm/issues/56865) [Bug]: OpenAI-compatible streaming emits tool-call deltas after an early finish_reason chunk `bug` `llm translation` 💬1
- [#56829](https://github.com/BerriAI/litellm/issues/56829) [Bug]: MCP SigV4 auth signs the hop-by-hop "connection" header, so the AWS MCP Server returns 401 💬1
- [#57106](https://github.com/BerriAI/litellm/issues/57106) [Bug]: Pre-call hooks on POST /v1/files never receive target_model_names or model `llm translation`
- [#57007](https://github.com/BerriAI/litellm/issues/57007) Vertex AI Claude ignores metadata.requester_metadata for billing labels, unlike Gemini on Vertex `llm translation`
- [#57071](https://github.com/BerriAI/litellm/issues/57071) [Windows ARM64] litellm 1.105.3 sdist build fails on aarch64-pc-windows-msvc: aws-lc-sys 0.43 .S assembly ignored by cl.exe (LNK1181); no win_arm64 wheel
- [#57059](https://github.com/BerriAI/litellm/issues/57059) [Bug]: Anthropic advisor_message iterations are counted as executor tokens and priced at the executor's rates `llm translation`
- [#57023](https://github.com/BerriAI/litellm/issues/57023) [Bug]: BudgetManager background saves race and can leave stale or corrupt user_cost.json
- [#57001](https://github.com/BerriAI/litellm/issues/57001) [Bug]: Vertex AI generateContent fetches a new OAuth token on every request (provider config rebuilt per call) `llm translation`
- [#56949](https://github.com/BerriAI/litellm/issues/56949) [Bug]: Responses→Chat streaming bridge emits final chunk without role when no content was streamed `llm translation`
- [#56867](https://github.com/BerriAI/litellm/issues/56867) [Bug]: DockerSandbox._docker() leaks the docker subprocess on asyncio.CancelledError `bug`
- [#56857](https://github.com/BerriAI/litellm/issues/56857) [Bug]: Streaming /v1/messages to Anthropic drops the served service_tier from usage and spend logs `llm translation` `claude code`
- [#56856](https://github.com/BerriAI/litellm/issues/56856) [Bug]: Image settings (quality, size, Gemini imageConfig) are dropped from model_parameters and ignored by the response cache key `llm translation`

#### 🔒 Closed Issues
- [#46657](https://github.com/BerriAI/litellm/issues/46657) [Bug]: MCP: cancelling a request handler during an in-flight stdio tools/call (session DELETE or notifications/cancelled) pins the proxy event loop at 100% CPU and leaks the server process (v1.104.0 through v1.105.1)
- [#26193](https://github.com/BerriAI/litellm/issues/26193) [Bug]: tiktoken.encode() on event loop blocks liveness probes, kills pods
- [#30843](https://github.com/BerriAI/litellm/issues/30843) [Bug]: Org admin user can't add internal user
- [#33969](https://github.com/BerriAI/litellm/issues/33969) [Bug]: InternalServerError: OpenAIException
- [#36929](https://github.com/BerriAI/litellm/issues/36929) [Bug]: Gemini reasoning/thinking content leaks into output_text for /responses with reasoning.effort=medium|high, breaking strict json_schema
- [#38980](https://github.com/BerriAI/litellm/issues/38980) Infinite loop in RecursiveCharacterTextSplitter._force_split() when chunk_overlap >= chunk_size
- [#56726](https://github.com/BerriAI/litellm/issues/56726) [Bug]: RunwayML image generation sends ratio 1792:1024 / 1024:1792, which Runway doesn't accept
- [#52534](https://github.com/BerriAI/litellm/issues/52534) [Bug]: Gemini (direct, non-Vertex) image edit raises a bare ValueError instead of a 400 when no image is given
- [#56720](https://github.com/BerriAI/litellm/issues/56720) [Bug]: Fireworks rerank prepends fireworks/ to deployment paths, so dedicated rerankers can't be called
- [#56821](https://github.com/BerriAI/litellm/issues/56821) [Bug]: 500 `RuntimeError: Stream consumed` crash on POST /v1/search when Content-Type is form-encoded
- [#56862](https://github.com/BerriAI/litellm/issues/56862) README: provider table links to docs pages that return 404 (palm, maritalk, pinstripes, sail) and a broken cosign link
- [#34633](https://github.com/BerriAI/litellm/issues/34633) UnicodeEncodeError: 'latin-1' codec can't encode characters when proxying requests with non-ASCII header values
- [#38987](https://github.com/BerriAI/litellm/issues/38987) [Bug]: Redis-backed model rate counters can become permanent after increment/expiry is interrupted
- [#38989](https://github.com/BerriAI/litellm/issues/38989) [Bug]: Sentinel test connection bypasses Sentinel and redis-py 8.x compatibility is not enforced
- [#39125](https://github.com/BerriAI/litellm/issues/39125) [Bug]: Vertex AI Gemini + explicit context caching - usage.prompt_tokens intermittently reports only the fresh (non-cached) token count instead of the total, when the request body is repeated identically
- [#55752](https://github.com/BerriAI/litellm/issues/55752) Bedrock Converse: Amazon Ergo's reasoning_effort is dropped or sent as an Anthropic thinking budget, so every effort level is ignored
- [#56724](https://github.com/BerriAI/litellm/issues/56724) [Bug]: MiniMax TTS auth and rate-limit errors surface as 500 "No audio data in MiniMax response"
- [#56733](https://github.com/BerriAI/litellm/issues/56733) [Bug]: Mistral transcription sends context_bias and speaker_references as Python reprs
- [#56838](https://github.com/BerriAI/litellm/issues/56838) [Bug]: an unmanaged batch is billed again on every retrieve after the cost poller has billed it
- [#56715](https://github.com/BerriAI/litellm/issues/56715) [Bug]: Perplexity embeddings forward encoding_format "float", which Perplexity does not support
- [#56700](https://github.com/BerriAI/litellm/issues/56700) [Bug]: Groq transcription rejects timestamp_granularities, so word timestamps are unavailable
- [#56822](https://github.com/BerriAI/litellm/issues/56822) [Bug]: Nested total_timeout_held scopes rearm deadline while outer hold is active and mask timeout with RuntimeError
- [#56722](https://github.com/BerriAI/litellm/issues/56722) [Bug]: Fireworks rerank silently drops instruction instead of sending it as task
- [#56713](https://github.com/BerriAI/litellm/issues/56713) [Bug]: Perplexity base64_binary embeddings are decoded as int8 and come back as garbage floats
- [#56711](https://github.com/BerriAI/litellm/issues/56711) [Bug]: Infinity embeddings ignore dimensions because LiteLLM sends it as output_dimension
- [#56707](https://github.com/BerriAI/litellm/issues/56707) [Bug]: Voyage embeddings fail with 400 when encoding_format is "float"
- [#50928](https://github.com/BerriAI/litellm/issues/50928) [Bug]: MCP managed OAuth re-authorisation requests previously granted scopes the server never advertised, locking users out (invalid_scope)
- [#56813](https://github.com/BerriAI/litellm/issues/56813) [Bug]: Preserve Vertex Gemini error metadata for non-streaming MALFORMED_FUNCTION_CALL
- [#39109](https://github.com/BerriAI/litellm/issues/39109) [Feature]: Add LITELLM_DISABLE_DOTENV opt-out for implicit .env loading
- [#39208](https://github.com/BerriAI/litellm/issues/39208) [Feature]: Route by requested `service_tier` capability within a model group
- [#56883](https://github.com/BerriAI/litellm/issues/56883) OpenAI shuts down gpt-audio on January 20, 2027 (gpt_audio_transformation.py)
- [#56941](https://github.com/BerriAI/litellm/issues/56941) [Bug]: /v1/messages agentic-loop follow-up is sent with max_tokens=1024
- [#53092](https://github.com/BerriAI/litellm/issues/53092) [Bug]: Local token counting raises on assistant custom tool call history
- [#56484](https://github.com/BerriAI/litellm/issues/56484) /v1/messages with legal event:name (no space after colon) never streams when retries/fallbacks are configured
- [#56829](https://github.com/BerriAI/litellm/issues/56829) [Bug]: MCP SigV4 auth signs the hop-by-hop "connection" header, so the AWS MCP Server returns 401
- [#55423](https://github.com/BerriAI/litellm/issues/55423) [Feature]: Per-key/team ranking mode for MCP tool search (mcp_tool_search)

### Unsloth (`unslothai/unsloth`)

**Stars:** 82,272 · **Open issues:** 762 · **Last push:** <1h ago

On December 8, 2026, Unsloth released version v0.1.930-beta, introducing significant optimizations for Qwen4, including a GGUF int8 base for faster LoRA training and improved performance on Mac, boasting up to 33% enhancements with MLX and MTP optimizations. Key merged features include updates to the Studio for better management of Deep Research reports and model card persistence, alongside improvements to the Qwen4 architecture with capabilities for sharing prompts across completions. Notably, a critical bug was reported regarding Qwen4's output corruption when using certain auto context settings on GPUs with 16GB memory, highlighting ongoing stability challenges within the platform.

#### 🚀 New Releases
- [v0.1.930-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) Qwen4 Optims + GGUF Training

#### ✅ Merged PRs
- [#22098](https://github.com/unslothai/unsloth/pull/22098) Studio: keep the rest of a Deep Research report after a Sources section
- [#22095](https://github.com/unslothai/unsloth/pull/22095) Studio: keep an edited model card when republishing to the Hub
- [#22166](https://github.com/unslothai/unsloth/pull/22166) Studio: persist the native W8A8 and int8 GEMM load-time probe verdicts per card
- [#22162](https://github.com/unslothai/unsloth/pull/22162) Studio: run the MiniMax-H3 Q/K-norm + RoPE kernel on AMD ROCm (bf16)
- [#22169](https://github.com/unslothai/unsloth/pull/22169) Studio: packed W4A8 / W6A8 single-file loads skip the full int8 decode for layers that stay packed
- [#22168](https://github.com/unslothai/unsloth/pull/22168) Studio: gate FP8 LoRA and the GGUF int8 base on Unsloth's own verdict, refuse explicit picks at start
- [#22174](https://github.com/unslothai/unsloth/pull/22174) offload_layers auto: re-plan the load-time swap for the real LoRA targets
- [#22165](https://github.com/unslothai/unsloth/pull/22165) Dequant cache: skip the optimizer step safe point inside a compiled step
- [#22163](https://github.com/unslothai/unsloth/pull/22163) GRPO PrefixGrouper: share the prompt across completions on Qwen4, Qwen4-Exp and Qwen4-MoE
- [#22149](https://github.com/unslothai/unsloth/pull/22149) Studio: pair HunyuanVideo-1.5 guidance per streamed block
- [#22147](https://github.com/unslothai/unsloth/pull/22147) Muon: 8-bit momentum by default for single-process full finetuning
- [#22141](https://github.com/unslothai/unsloth/pull/22141) Studio: opt-in full_precision_matrix_mult for single-file fp8 checkpoints (UNSLOTH_DIFFUSION_COMFY_FULL_PRECISION_MM=1)
- [#22116](https://github.com/unslothai/unsloth/pull/22116) Studio: bill a Vulkan GGUF to the card it runs on in the Live monitor VRAM bar
- [#22145](https://github.com/unslothai/unsloth/pull/22145) Docker: run the CUDA image on 550-569 host drivers (GeForce / RTX on CUDA 12.4)
- [#22144](https://github.com/unslothai/unsloth/pull/22144) Studio video: Video page, API and chat clips on the same build share a batch
- [#22135](https://github.com/unslothai/unsloth/pull/22135) Muon fused-block compile test: log graph breaks with their user frame
- [#22115](https://github.com/unslothai/unsloth/pull/22115) Studio: size and show the AMD card on a chat-only ROCm install from llama-server's own device list
- [#22126](https://github.com/unslothai/unsloth/pull/22126) Studio: install the fp8 unit-scale route for single-file fp8 checkpoints on torchao
- [#22132](https://github.com/unslothai/unsloth/pull/22132) Studio: native W8A8 TMA probe follow-ups (OOM is not a verdict, one probe case at a time, GPU test off sm_120)
- [#22125](https://github.com/unslothai/unsloth/pull/22125) Studio: replay an earlier GGUF tool turn as it was sent, so the prompt cache holds
- [#22131](https://github.com/unslothai/unsloth/pull/22131) diffusion mini: skip the verdict on a cancelled run instead of failing it as VOID
- [#22124](https://github.com/unslothai/unsloth/pull/22124) Studio: launch affected llama.cpp builds with MoE cache direct I/O off (#22062)
- [#22084](https://github.com/unslothai/unsloth/pull/22084) Studio: use the capped spill context for Qwen4 Auto placement
- [#20902](https://github.com/unslothai/unsloth/pull/20902) Studio: choose the time zone times are shown in
- [#22106](https://github.com/unslothai/unsloth/pull/22106) Studio: native W8A8 INT8 GEMM uses the TMA kernel on sm_120 where it wins
- [#22090](https://github.com/unslothai/unsloth/pull/22090) Studio ROCm: fused FLUX.3 Q/K norm + RoPE kernel on AMD gfx11 (gfx1151 -15% s/step)
- [#22110](https://github.com/unslothai/unsloth/pull/22110) Inkling 2 fast_inference: keep the training copy's experts packed
- [#22087](https://github.com/unslothai/unsloth/pull/22087) Studio multi-GPU: split FLUX.3 Klein single-reference edits across two cards
- [#22068](https://github.com/unslothai/unsloth/pull/22068) Studio: q8_0 KV for Qwen3.8-Flash-Next on the expert cache
- [#22103](https://github.com/unslothai/unsloth/pull/22103) install-kernels: accept no kernel names on Python 3.10 and 3.11
- [#22085](https://github.com/unslothai/unsloth/pull/22085) Studio: MiniMax-H3-Image batched q/k-norm RoPE in one launch, AdaLN index built once per block
- [#22099](https://github.com/unslothai/unsloth/pull/22099) Studio: move the sd.cpp pin to ub8ee94c (CUDA buffer cache within --max-vram, graph cuts for Qwen-Image-2.1 / MOSS / LTX-2.x / ERNIE)
- [#22089](https://github.com/unslothai/unsloth/pull/22089) Studio ROCm: use the fused FLUX.3 RoPE kernel on AMD gfx11 (gfx1151 -8.5% s/step)
- [#22075](https://github.com/unslothai/unsloth/pull/22075) Layer-major FSDP2: do not reduce a unit again at the end of backward after the window reduced it
- [#22072](https://github.com/unslothai/unsloth/pull/22072) Studio diffusion training: FLUX.3 Klein Base text-to-image LoRA drops the unused image_cond stream
- [#22064](https://github.com/unslothai/unsloth/pull/22064) gc load scope test: assert a caller-frozen heap gets no freeze or unfreeze, not the raw freeze count
- [#22071](https://github.com/unslothai/unsloth/pull/22071) Reload snapshot test: pin model slots and the GPU owner instead of inheriting them
- [#22063](https://github.com/unslothai/unsloth/pull/22063) Studio: q8_0 KV and embedded MTP for a spilled dense hybrid NextN model
- [#22069](https://github.com/unslothai/unsloth/pull/22069) FSDP2 fit layout: shard a frozen base whose dtype differs from param_dtype; fix stale vision gloo test
- [#22067](https://github.com/unslothai/unsloth/pull/22067) Muon: create the fused-view cache without dict.setdefault so torch 2.10 Dynamo traces the split
- [#22066](https://github.com/unslothai/unsloth/pull/22066) Studio: keep LTX-2.5's bf16 encoder embedding mapped on the float32 low-RAM route
- [#22052](https://github.com/unslothai/unsloth/pull/22052) Studio: GGUF pin checks count the default prompt cache on Windows and a lazy lookup table once on CUDA
- [#22044](https://github.com/unslothai/unsloth/pull/22044) CI: move diffusion, kaggle and test_m* files from Repo tests (CPU, rest-2) to rest-3
- [#22055](https://github.com/unslothai/unsloth/pull/22055) Studio FLUX.3: VAE-encode an edit's references once per request
- [#22048](https://github.com/unslothai/unsloth/pull/22048) Studio: price GGUF runs with the offload planner's training reserve
- [#22056](https://github.com/unslothai/unsloth/pull/22056) Muon fused-block CUDA graph test: skip on the recorded real CUDA, not the spoofable probe
- [#22054](https://github.com/unslothai/unsloth/pull/22054) FSDP2 gloo tests: read the layout agreement, not the last _agree_over_ranks call
- [#22053](https://github.com/unslothai/unsloth/pull/22053) Studio: a cached Qwen4 spill keeps MTP only from a 0.3 resident expert share
- [#22045](https://github.com/unslothai/unsloth/pull/22045) Studio: keep another quant of a loaded repo on that quant's GPUs, else replace it
- [#21480](https://github.com/unslothai/unsloth/pull/21480) Studio: tool calling for Python chat renderers on MLX (Qwen4)
- [#22050](https://github.com/unslothai/unsloth/pull/22050) Muon: keep the fused-block split traceable under torch.compile and skip stale block specs
- [#22036](https://github.com/unslothai/unsloth/pull/22036) Studio tests: desktop file-action contract follows chat import to Import & export
- [#22046](https://github.com/unslothai/unsloth/pull/22046) Studio: move the sd.cpp pin to u22b601f (FLUX.3 / FLUX.2 / Wan graph cuts, FLUX.3 Klein Base stream cache)
- [#22012](https://github.com/unslothai/unsloth/pull/22012) Studio: size Auto context to host RAM when no GPU can be enumerated
- [#20817](https://github.com/unslothai/unsloth/pull/20817) fix(dpo): apply fused DPO pair weighting out of place
- [#22035](https://github.com/unslothai/unsloth/pull/22035) ROCm gfx1151: bitsandbytes fused 4-bit GEMM up to 512 rows where bitsandbytes fuses
- [#22026](https://github.com/unslothai/unsloth/pull/22026) Studio: on Linux ROCm, Auto pins a spilled MoE when the expert cache fits
- [#22042](https://github.com/unslothai/unsloth/pull/22042) offload auto: fail fast when no plan fits, host RAM guard, optimizer-aware reserve
- [#21393](https://github.com/unslothai/unsloth/pull/21393) Studio: per-server MCP OAuth callback host, 127.0.0.1 by default
- [#22040](https://github.com/unslothai/unsloth/pull/22040) Async distillation fused JSD: keep TRL's teacher tail floor
- [#22003](https://github.com/unslothai/unsloth/pull/22003) feat(desktop): let Windows uninstall optionally delete the Hugging Face model cache
- [#22037](https://github.com/unslothai/unsloth/pull/22037) Muon: orthogonalize fused q / k / v and gate / up blocks separately
- [#22025](https://github.com/unslothai/unsloth/pull/22025) Studio: step Qwen4 KV to q8_0 past 131K on CUDA builds with fast quantized-KV decode
- [#21675](https://github.com/unslothai/unsloth/pull/21675) Studio: skip recounting dropped history when fitting long chats
- [#22039](https://github.com/unslothai/unsloth/pull/22039) Studio: warn before an overflowing run when unset offload resolves to off
- [#20734](https://github.com/unslothai/unsloth/pull/20734) gguf_packed: fix the keep-layers planner counting recompute-only weights
- [#22034](https://github.com/unslothai/unsloth/pull/22034) Studio: Auto offload reads Core's spec aliases for custom parallel layouts
- [#22028](https://github.com/unslothai/unsloth/pull/22028) Native FSDP2: zero-fill rank-conditional params in every group, replicate frozen no-dummy encoders
- [#22005](https://github.com/unslothai/unsloth/pull/22005) Studio tests: settings tab smoke drives the Import & export tab
- [#22015](https://github.com/unslothai/unsloth/pull/22015) Tests: a test that leaves studio/backend shadowing the tests package fails; the chat whitespace test restores sys.path
- [#22022](https://github.com/unslothai/unsloth/pull/22022) Studio tests: chained update progress follows the phase weights, reload phase included
- [#20467](https://github.com/unslothai/unsloth/pull/20467) fix(ollama): safely serialize custom system messages in construct_chat_template
- [#21258](https://github.com/unslothai/unsloth/pull/21258) Studio vLLM: keep the API-key guard in data parallel API server processes
- [#21424](https://github.com/unslothai/unsloth/pull/21424) Studio: count the partial accumulation window in embedding total steps
- [#19139](https://github.com/unslothai/unsloth/pull/19139) Diffusion CE: keep the loss and label gradient of confident tokens
- [#17168](https://github.com/unslothai/unsloth/pull/17168) Studio: offer constant and constant_with_warmup LR schedulers in the LLM training page
- [#15196](https://github.com/unslothai/unsloth/pull/15196) Desktop: show training progress on the taskbar and dock icon
- [#22038](https://github.com/unslothai/unsloth/pull/22038) Bump installer pins to unsloth 2026.12.4 and unsloth-zoo 2026.12.3
- [#22031](https://github.com/unslothai/unsloth/pull/22031) Studio diffusion: read the cancel event when component downloads start, not when planning
- [#21691](https://github.com/unslothai/unsloth/pull/21691) Studio: do not nudge a tool turn that ends by asking the user
- [#20433](https://github.com/unslothai/unsloth/pull/20433) Studio: render LaTeX in composer Formatted preview
- [#21664](https://github.com/unslothai/unsloth/pull/21664) Studio: detect ShareGPT image placeholders paired with an `images` column
- [#21425](https://github.com/unslothai/unsloth/pull/21425) Studio Hub: show inline data: image icons in model cards
- [#22030](https://github.com/unslothai/unsloth/pull/22030) Studio MiniMax-H3 video: use the Unsloth Vulkan sd.cpp build on Linux ROCm hosts too
- [#21348](https://github.com/unslothai/unsloth/pull/21348) Studio: batch the OuteTTS repetition penalty on device
- [#22024](https://github.com/unslothai/unsloth/pull/22024) Studio i18n: translate the Import & export page, sandbox setup and training start Hide strings
- [#22001](https://github.com/unslothai/unsloth/pull/22001) Studio: fetch one large Hub file over parallel Range connections over HTTP
- [#20852](https://github.com/unslothai/unsloth/pull/20852) CPU backend: export to_sharegpt so the Llama3 Ollama notebook imports it
- [#20497](https://github.com/unslothai/unsloth/pull/20497) Studio: allow renaming API access tokens
- [#20920](https://github.com/unslothai/unsloth/pull/20920) Studio NPU: run AMD ONNX (OGA) models, including NPU + iGPU hybrid, through Lemonade
- [#15411](https://github.com/unslothai/unsloth/pull/15411) Studio: add Nace as a Decision API provider
- [#17220](https://github.com/unslothai/unsloth/pull/17220) Studio: build coding traces from saved sessions
- [#17198](https://github.com/unslothai/unsloth/pull/17198) Studio desktop: keep the system awake while training
- [#19948](https://github.com/unslothai/unsloth/pull/19948) fix(studio): reach a live search engine when DuckDuckGo and Brave refuse (#16664)
- [#16749](https://github.com/unslothai/unsloth/pull/16749) Studio: support manual compaction for external providers
- [#21550](https://github.com/unslothai/unsloth/pull/21550) Studio: keep model load failure toasts for 30 s or until the next model loads
- [#20452](https://github.com/unslothai/unsloth/pull/20452) Show a context breakdown and per-chat memory in the chat header
- [#18957](https://github.com/unslothai/unsloth/pull/18957) REGISTRY.md: run the availability check as a module
- [#22010](https://github.com/unslothai/unsloth/pull/22010) Studio: price GGUF training runs and warn before one that overflows the card
- [#21996](https://github.com/unslothai/unsloth/pull/21996) Studio: offload layers defaults to Auto on the training page
- [#22000](https://github.com/unslothai/unsloth/pull/22000) Studio training: an unset offload_layers means Auto where Auto can run
- [#21526](https://github.com/unslothai/unsloth/pull/21526) Studio desktop: reload the window when its renderer process dies
- [#22013](https://github.com/unslothai/unsloth/pull/22013) Studio: update llama.cpp in a mounted install folder, and explain busy and kept installs
- [#17693](https://github.com/unslothai/unsloth/pull/17693) Studio: surface the existing sidebar multi-select per section
- [#21199](https://github.com/unslothai/unsloth/pull/21199) Show drafter progress during answer generation and training
- [#22009](https://github.com/unslothai/unsloth/pull/22009) Studio: opt-in UNSLOTH_GGUF_USE_ALL_GPUS for Auto GGUF placement, and log when Auto leaves GPUs idle
- [#16508](https://github.com/unslothai/unsloth/pull/16508) Studio: Inception Mercury preset with live diffusion streaming
- [#21994](https://github.com/unslothai/unsloth/pull/21994) Studio: treat a bare UNC share as a root in path containment checks
- [#15937](https://github.com/unslothai/unsloth/pull/15937) Studio: opt-in llama batch defaults, and prompt-cache fixes for Claude Desktop gateway requests
- [#16247](https://github.com/unslothai/unsloth/pull/16247) CI: route CPU test jobs through an optional LINUX_TEST_RUNNER pool
- [#22027](https://github.com/unslothai/unsloth/pull/22027) Studio diffusion: render FLUX.3 images in pairs on two cards, one image per card
- [#21992](https://github.com/unslothai/unsloth/pull/21992) Tests: XPU forced float32 gate harness takes the loader refusal env snapshot
- [#22021](https://github.com/unslothai/unsloth/pull/22021) Studio tests: Data settings smoke starts the chat history export on the Import & export page
- [#21934](https://github.com/unslothai/unsloth/pull/21934) Studio: offer search_conversation on a connection chat with Tools off
- [#20413](https://github.com/unslothai/unsloth/pull/20413) Studio MPS: fit diffusion on 4 GB Radeon GPUs
- [#20466](https://github.com/unslothai/unsloth/pull/20466) fix(chat-templates): handle empty ShareGPT datasets in to_sharegpt
- [#21466](https://github.com/unslothai/unsloth/pull/21466) Studio: guard every vLLM route on the openai/server_utils layout too
- [#20416](https://github.com/unslothai/unsloth/pull/20416) Studio MPS: add opt-in FP16 accumulation for Radeon diffusion
- [#20415](https://github.com/unslothai/unsloth/pull/20415) Studio MPS: add INT4 and INT8 diffusion text encoders for Radeon
- [#20414](https://github.com/unslothai/unsloth/pull/20414) Studio MPS: add fused GGUF projections for discrete Radeon
- [#20377](https://github.com/unslothai/unsloth/pull/20377) Device neutral kernel testing enablement
- [#20398](https://github.com/unslothai/unsloth/pull/20398) Preserve logit-shift invariance in cross entropy
- [#20528](https://github.com/unslothai/unsloth/pull/20528) fix(studio): trim leading/trailing whitespace in MCP server arguments (#20490)
- [#19535](https://github.com/unslothai/unsloth/pull/19535) i18n: migrate the run-settings advanced panel to translation keys
- [#20417](https://github.com/unslothai/unsloth/pull/20417) Studio MPS: install and preserve AMD Radeon torch on Intel Macs
- [#21509](https://github.com/unslothai/unsloth/pull/21509) Studio: preview HTML files written by chat tools
- [#22023](https://github.com/unslothai/unsloth/pull/22023) Studio gfx1151: share the FLUX.3 int8 rotate and quant on eager RDNA W8A8 loads
- [#21403](https://github.com/unslothai/unsloth/pull/21403) fix(studio): support mlx-vlm 0.8.3 in the Qwen4 MoE MLX patch and raise the ceiling
- [#21296](https://github.com/unslothai/unsloth/pull/21296) FastSentenceTransformer: keep the checkpoint's tokenizer padding side
- [#22019](https://github.com/unslothai/unsloth/pull/22019) Studio FLUX.3 Q/K kernel: explicit rn rounding in the RoPE so it stays exact on Blackwell
- [#21227](https://github.com/unslothai/unsloth/pull/21227) Studio: remember trusted link origins and ellipsize long quant chips
- [#19255](https://github.com/unslothai/unsloth/pull/19255) Confirm before stopping requests to unload a model
- [#21295](https://github.com/unslothai/unsloth/pull/21295) Compose a checkpoint's linear RoPE factor when extending past its window
- [#22018](https://github.com/unslothai/unsloth/pull/22018) Studio audio.cpp: use the CPU cores on the CPU backend instead of one thread
- [#20818](https://github.com/unslothai/unsloth/pull/20818) Portable resume: walk the tensor parallel layouts once per save or load, not once per parameter
- [#21679](https://github.com/unslothai/unsloth/pull/21679) Studio: handle NumPy arrays and multi-column targets in recipe text validators
- [#21006](https://github.com/unslothai/unsloth/pull/21006) Studio: keep the backend release-notes scanners in step with the frontend
- [#22008](https://github.com/unslothai/unsloth/pull/22008) Studio diffusion: persist the FP8 / NVFP4 / INT8 / RoPE kernel check verdicts and run the FP8 check at load
- [#21983](https://github.com/unslothai/unsloth/pull/21983) Ulysses and tensor parallel follow-ups: NCCL graph register on DPO / GRPO, sparse MLA flex fallback, NVFP4 lm_head refusal
- [#22014](https://github.com/unslothai/unsloth/pull/22014) Studio tests: area matrix tab count follows the tabs the dialog declares
- [#21998](https://github.com/unslothai/unsloth/pull/21998) Pack Qwen4 VLM SFT rows padding-free, and keep packed Qwen4 documents apart on transformers 5.26
- [#22016](https://github.com/unslothai/unsloth/pull/22016) Studio diffusion: register the Z-Image sequence parallel digests as gates
- [#21990](https://github.com/unslothai/unsloth/pull/21990) Studio: download an image model's files a few at a time
- [#21390](https://github.com/unslothai/unsloth/pull/21390) Studio: let the owner allow web origins (CORS) from Settings when Desktop blocks them
- [#21468](https://github.com/unslothai/unsloth/pull/21468) Studio: skip DSpark under Auto when Inkling 2 Mini spills experts to system RAM
- [#21991](https://github.com/unslothai/unsloth/pull/21991) Studio: show reasoning controls for Python chat renderers on MLX (Qwen4)
- [#21682](https://github.com/unslothai/unsloth/pull/21682) Studio: add Copy diagnostics button in Settings -> About
- [#21321](https://github.com/unslothai/unsloth/pull/21321) DecisionTrainer: keep ordinal loss stable across microbatches
- [#22011](https://github.com/unslothai/unsloth/pull/22011) FSDP2 chunked lm_head: reduce the head gradient when hidden states carry no grad, re-plan after sharding
- [#22006](https://github.com/unslothai/unsloth/pull/22006) Studio MiniMax-H3-Image: pack parked weights into exact pinned slabs
- [#21980](https://github.com/unslothai/unsloth/pull/21980) Int8 LoRA base on a kept FP8 checkpoint: match the post-load gates and fall back to 16 bit
- [#21957](https://github.com/unslothai/unsloth/pull/21957) Studio: Other apps importer picker and a Select items to import step
- [#21984](https://github.com/unslothai/unsloth/pull/21984) Studio: sandbox setup, /context in the ring, memory estimate, file chips and training overlay polish
- [#21373](https://github.com/unslothai/unsloth/pull/21373) Studio: keep reasoning when the MCP tool search is injected on templates that open no thought after tool results
- [#20815](https://github.com/unslothai/unsloth/pull/20815) Studio token preview: format the sample pool once per pool, not on every Shuffle
- [#22002](https://github.com/unslothai/unsloth/pull/22002) Async distillation fused JSD: exact student tail bucket
- [#21585](https://github.com/unslothai/unsloth/pull/21585) Studio i18n: localize the nine strings that exist only in en.ts
- [#21155](https://github.com/unslothai/unsloth/pull/21155) Portable FP8 export: write an all-zero weight row as zeros, not NaN
- [#21953](https://github.com/unslothai/unsloth/pull/21953) Studio: recommend MLX, FP8 and NVFP4 models where the machine can run them
- [#21988](https://github.com/unslothai/unsloth/pull/21988) bnb stand-in: read the HIP runtime torch mapped, never open a second libamdhip64
- [#21981](https://github.com/unslothai/unsloth/pull/21981) bf16 SR and Muon FSDP2 follow-ups: live AdamW moments under make_fx replay, half-Gram for rounded expert stacks
- [#21532](https://github.com/unslothai/unsloth/pull/21532) Studio: one rule for the turns kept through chat compaction
- [#22007](https://github.com/unslothai/unsloth/pull/22007) Studio gfx1151 int8: skip the unused eager probe, 8-warp rotq only on Triton 3.8
- [#20904](https://github.com/unslothai/unsloth/pull/20904) Keep project folders linked after a remount or reboot on macOS and Linux
- [#21307](https://github.com/unslothai/unsloth/pull/21307) Studio: resume diffusion runs that use the default conditioning cache
- [#21294](https://github.com/unslothai/unsloth/pull/21294) LoRA GGUF export: write GPT-2 (Conv1D) adapters in the base's orientation
- [#20853](https://github.com/unslothai/unsloth/pull/20853) unsloth eval: do not score a missing answer as the text "None"
- [#21982](https://github.com/unslothai/unsloth/pull/21982) Async GRPO server: file syncs of the live adapter load a vLLM LoRA request
- [#21977](https://github.com/unslothai/unsloth/pull/21977) CLI tests: env assertions match whole lines; the pinned quant names ANTHROPIC_MODEL
- [#16148](https://github.com/unslothai/unsloth/pull/16148) Studio: decline context-free ROCm VRAM when a KFD render node is not openable
- [#21989](https://github.com/unslothai/unsloth/pull/21989) Studio GGUF: run a finished no-argument tool call with {} when its arguments stream empty
- [#21379](https://github.com/unslothai/unsloth/pull/21379) Studio: omit presencePenalty for Gemini 3.6 Flash and 3.x Flash Lite
- [#20801](https://github.com/unslothai/unsloth/pull/20801) Studio: build the image and video model indexes from one local model scan
- [#21158](https://github.com/unslothai/unsloth/pull/21158) DPO chunked forward: LD-DPO split counts completion tokens, RPO / SFT NLL keeps token id 0
- [#21553](https://github.com/unslothai/unsloth/pull/21553) get_peft_model: `finetune_mlp_modules = False` no longer puts LoRA on the routed experts (Qwen4)
- [#21656](https://github.com/unslothai/unsloth/pull/21656) Skip default packing when UNSLOTH_GLOBAL_BATCH_SIZE is set

#### 🐛 New Issues
- [#22062](https://github.com/unslothai/unsloth/issues/22062) [Bug] v0.1.930-beta / llama.cpp b13042: Qwen4-35B-A3B outputs garbage '/////' with --moe-cache-mib auto & Auto context miscalculates huge ctx (up to 905k) on 16GB GPU 💬5
- [#22111](https://github.com/unslothai/unsloth/issues/22111) [Bug] Cannot change project working folder on Windows `feature request` `bug` 💬4
- [#22178](https://github.com/unslothai/unsloth/issues/22178) [Bug] Studio: After unload, load fails with 409 Conflict until app restart 💬2
- [#22093](https://github.com/unslothai/unsloth/issues/22093) [Bug] Unsloth Desktop doesn't see AMD GPU (gfx1201) `feature request` `bug` 💬2
- [#22100](https://github.com/unslothai/unsloth/issues/22100) [Bug] Scheduled tasks fail with "The model took too long to answer." even though same prompt works fine in a normal chat `feature request` `bug` 💬2
- [#22051](https://github.com/unslothai/unsloth/issues/22051) R9700 (gfx1201) hits a GPU memory access fault mid-training when lora_dropout > 0; works with dropout 0 💬2
- [#22180](https://github.com/unslothai/unsloth/issues/22180) [Bug] Studio 2026.12.4 injects --spec-draft-type-k q8_0, causing mid-generation 0xC0000005 crash on Strix Halo (gfx1151) Vulkan `feature request` `bug` 💬1
- [#22156](https://github.com/unslothai/unsloth/issues/22156) Installation failed: create venv (system Python) failed (exit code 2): Caused by: Permission denied (os error 13) at path `feature request` `bug` 💬1
- [#22150](https://github.com/unslothai/unsloth/issues/22150) [Feature] Cross-subsystem job queuing & prioritization: queue instead of evict, and arbitrate audio/music alongside chat, image, video, and training 💬1
- [#22078](https://github.com/unslothai/unsloth/issues/22078) [Bug] Update Failed `feature request` `bug` 💬1
- [#22104](https://github.com/unslothai/unsloth/issues/22104) [Bug] Studio: first turn after a multi-tool-call assistant message re-processes ~80% of the prompt — reconstructed history diverges at the assistant-message boundary 💬1
- [#22049](https://github.com/unslothai/unsloth/issues/22049) [Bug] Wrong VRAM estimation with VibeVoice `feature request` `bug` 💬1
- [#22043](https://github.com/unslothai/unsloth/issues/22043) [Bug] Voice Cloning With VibeVoice `feature request` `bug` 💬1
- [#22179](https://github.com/unslothai/unsloth/issues/22179) [Bug] `_grouped_gemm_dW_kernel` TMA `dY_desc` reads across expert boundaries (`NaN` contamination) and non-TMA loads omit `other=0.0`
- [#22173](https://github.com/unslothai/unsloth/issues/22173) [Feature] Add visible border to window `feature request`
- [#22160](https://github.com/unslothai/unsloth/issues/22160) [Feature] Would it be possible to integrate h3-ncnn-vulkan as an optional Vulkan backend for H3 video generation? `feature request`
- [#22134](https://github.com/unslothai/unsloth/issues/22134) [Bug] Studio: auto-retry turns that fail mid-stream with OpenRouter 502 provider_unavailable `feature request` `bug`
- [#22086](https://github.com/unslothai/unsloth/issues/22086) [Bug] Version mismatch in macOS app when comparing About Unsloth and Settings > General `feature request` `bug`
- [#22088](https://github.com/unslothai/unsloth/issues/22088) [Feature] Improve Engine Management `feature request`
- [#22041](https://github.com/unslothai/unsloth/issues/22041) [Feature] Support MFlashKV `feature request`
- [#22004](https://github.com/unslothai/unsloth/issues/22004) Cryptographic & Post-Quantum Readiness Summary (CBOM Grade C)

#### 🔒 Closed Issues
- [#21372](https://github.com/unslothai/unsloth/issues/21372) [Bug] Some Gemini 3 models: Penalty is not enabled for this model (INVALID_ARGUMENT)
- [#22111](https://github.com/unslothai/unsloth/issues/22111) [Bug] Cannot change project working folder on Windows
- [#19043](https://github.com/unslothai/unsloth/issues/19043) engram table setting
- [#20655](https://github.com/unslothai/unsloth/issues/20655) [Feature] SKILL.md: honor user-invocable: false; hide agent-only skills from the @ menu
- [#20565](https://github.com/unslothai/unsloth/issues/20565) [Bug] Incorrect/impossible PCI-E lane count detection in model loader GPUs selection
- [#21763](https://github.com/unslothai/unsloth/issues/21763) [Bug] ROCm: bnb_shim aborts in rocprofiler by opening a second libamdhip64.so
- [#21173](https://github.com/unslothai/unsloth/issues/21173) [Feature] Add one-click "Copy Info / Diagnostics" button in Settings → About
- [#21279](https://github.com/unslothai/unsloth/issues/21279) DecisionTrainer gives the ordinal loss less weight when score questions share a microbatch
- [#21519](https://github.com/unslothai/unsloth/issues/21519) [Feature] Studio: download one large Hub file over several HTTP Range connections
- [#21234](https://github.com/unslothai/unsloth/issues/21234) [Bug] Model Hub readme.md embedded image rendering problem
- [#20826](https://github.com/unslothai/unsloth/issues/20826) [Bug] Move unsloth-tmp out of the project working directory
- [#21387](https://github.com/unslothai/unsloth/issues/21387) [Bug] Project loses its linked folder on disk
- [#21973](https://github.com/unslothai/unsloth/issues/21973) [Studio Feature] Expose audio.cpp CPU thread count (--threads) via environment variable or setting
- [#21197](https://github.com/unslothai/unsloth/issues/21197) [UI/UX] Fix clipped GGUF pill badge in model selector and add "Remember my decision" for external links
- [#21976](https://github.com/unslothai/unsloth/issues/21976) [Bug] Studio refuses a no-argument tool call whose arguments stream as ""
- [#20237](https://github.com/unslothai/unsloth/issues/20237) [Feature] LaTeX Support for Formatted Preview
- [#21987](https://github.com/unslothai/unsloth/issues/21987) [Bug] Please fill in your issue title here.
- [#14523](https://github.com/unslothai/unsloth/issues/14523) [Feature] Agent Workspace tab for Multi-Agent Swarms, Sub-Agent
- [#22004](https://github.com/unslothai/unsloth/issues/22004) Cryptographic & Post-Quantum Readiness Summary (CBOM Grade C)

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,235 · **Open issues:** 431 · **Last push:** 1h ago

On December 8, 2026, AIBrix had a routine day without any new releases. Significant contributions included the merged pull request #3783, which introduced a feature to build the prefix-cache routing text based on the request shape, and #3520, which adds support for output persistence in vLLM-Omni synchronous videos. Several important bug fixes were implemented as well, such as addressing batch processing issues in pull requests #3779 and #3784, which tackled problems with stalled batch jobs and erroneous cleanup routines, respectively. Notably, a new issue emerged regarding the KubernetesJob worker not receiving output file IDs, which could lead to batch processing stalls.

#### ✅ Merged PRs
- [#3783](https://github.com/vllm-project/aibrix/pull/3783) [Feat] Build the prefix-cache routing text from the request shape
- [#3729](https://github.com/vllm-project/aibrix/pull/3729) [Docs] Note that Ginkgo v1 suites cannot be repeated with go test -count (#3710)
- [#3733](https://github.com/vllm-project/aibrix/pull/3733) [Bug] Batch: Add one-time cleanup CLI for leaked finalize markers and multipart staging
- [#3757](https://github.com/vllm-project/aibrix/pull/3757) [Bug] Batch: raise the dispatch limit when endpoint capacity grows
- [#3786](https://github.com/vllm-project/aibrix/pull/3786) [Bug] Drain Omni PodAutoscaler reconciles during test cleanup
- [#3758](https://github.com/vllm-project/aibrix/pull/3758) [Perf] Batch: prefetch request locks when reading job input
- [#3520](https://github.com/vllm-project/aibrix/pull/3520) [Feat] Support output persistence for vLLM-Omni synchronous videos
- [#3770](https://github.com/vllm-project/aibrix/pull/3770) [Bug] Point the chart's controller-manager ServiceMonitor at the metrics Service
- [#3769](https://github.com/vllm-project/aibrix/pull/3769) [Bug] Dial a LoRA pod's engine on its model.aibrix.ai/port label

#### 🐛 New Issues
- [#3779](https://github.com/vllm-project/aibrix/issues/3779) [Bug] Batch: KubernetesJob worker never receives its output file IDs, so the batch stalls `in_progress` forever `kind/bug` `area/batch` 💬4
- [#3778](https://github.com/vllm-project/aibrix/issues/3778) [Bug] Batch: `aibrix_batch_worker` never initializes batch storage, so every KubernetesJob worker crashes on its first read `kind/bug` `area/batch` 💬3
- [#3784](https://github.com/vllm-project/aibrix/issues/3784) [Bug] Autoscaling benchmark cleanup deletes every PodAutoscaler and HPA in the cluster `kind/bug` `area/testing` `area/orchestration` 💬3
- [#3785](https://github.com/vllm-project/aibrix/issues/3785) flaky test: PodAutoscaler "HPA Strategy - Create PA → HPA Created" times out right after the SGLang-Omni APA spec `area/autoscaling` `area/gateway` `kind/misc` `area/website` 💬2
- [#3777](https://github.com/vllm-project/aibrix/issues/3777) [Bug] Responses custom_tool_call, summary-only reasoning and function_call namespace are left out of the prefix-match text `kind/bug` `area/gateway` 💬2
- [#3782](https://github.com/vllm-project/aibrix/issues/3782) [Feature] Configurable delayed buffers for high-throughput batch intermediate data `kind/feature` `area/batch` 💬1
- [#3780](https://github.com/vllm-project/aibrix/issues/3780) [Feature]: Standalone compose: allow Dragonfly as the Redis-compatible metadata store `kind/feature` `area/installation` 💬1
- [#3776](https://github.com/vllm-project/aibrix/issues/3776) Expired jobs stuck in FINALIZING are silently dropped on every restart `kind/bug` `area/runtime` `area/batch`

#### 🔒 Closed Issues
- [#3728](https://github.com/vllm-project/aibrix/issues/3728) [Bug] An engine that restarts in place keeps its old prefixes in the KV-sync index until it serves a request
- [#3764](https://github.com/vllm-project/aibrix/issues/3764) [Bug] Every async POST /v1/videos returns 503 in standalone (local) mode, because static workers have no pod UID
- [#3752](https://github.com/vllm-project/aibrix/issues/3752) [RFC]: Avoid per-scorer heap churn in score normalization and multi-strategy ranking
- [#3780](https://github.com/vllm-project/aibrix/issues/3780) [Feature]: Standalone compose: allow Dragonfly as the Redis-compatible metadata store

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,653 · **Open issues:** 738 · **Last push:** <1h ago

On December 8, 2026, there were no new releases for Semantic Router; however, several significant issues were addressed through merged pull requests. Notable fixes included maintaining the saved preview context during dry runs (#8102), honoring the configured agent task success threshold (#8232), and preventing CLI success messages from failing due to stdout encoding issues (#8244). A noteworthy new issue emerged regarding a not-ready replica continuing to receive bundled work until the next readiness poll (#8269). Overall, it was a day focused on bug fixes and documentation improvements rather than new features.

#### ✅ Merged PRs
- [#8102](https://github.com/vllm-project/semantic-router/pull/8102) [Bug] Keep saved preview context when re-running a dry run
- [#8232](https://github.com/vllm-project/semantic-router/pull/8232) [Bug] honor configured agent task success threshold
- [#8244](https://github.com/vllm-project/semantic-router/pull/8244) [Bug] Keep CLI success messages from failing when stdout cannot encode the check mark
- [#8231](https://github.com/vllm-project/semantic-router/pull/8231) [Bug] Handle empty comparisons in reasoning canonical patch generation

#### 🐛 New Issues
- [#8269](https://github.com/vllm-project/semantic-router/issues/8269) [Bug] A not-ready replica keeps receiving bundled work until the next readiness poll `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬4
- [#8259](https://github.com/vllm-project/semantic-router/issues/8259) [Bug] Backend TLS system-roots tests fail on macOS `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬4
- [#8270](https://github.com/vllm-project/semantic-router/issues/8270) [Bug] Model runtime retries when --max-model-len exceeds the model limit `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8287](https://github.com/vllm-project/semantic-router/issues/8287) [Bug] Remote embedding deployments apply max_retries twice `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#8292](https://github.com/vllm-project/semantic-router/issues/8292) [Bug] Memory E2E counts echoed questions as successful retrievals `bug` `accepted` `in-progress` `wg/agentic-context` 💬3
- [#8293](https://github.com/vllm-project/semantic-router/issues/8293) [Bug] Memory E2E stops retrying when Milvus returns unrelated records `bug` `accepted` `in-progress` `wg/agentic-context` 💬3
- [#8279](https://github.com/vllm-project/semantic-router/issues/8279) [Bug] Reasoning benchmark leaves a stale canonical patch when all evaluations fail `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬3
- [#8255](https://github.com/vllm-project/semantic-router/issues/8255) [Docs] Document and verify Admit + estimates/utility compose for multi_factor `accepted` `wg/mom-routing` `documentation` 💬2
- [#8280](https://github.com/vllm-project/semantic-router/issues/8280) [Bug] LFUPolicy.Evict returns -1 with a live entry after a frequency gap over 1,000 `bug` `accepted` `ready-for-dev` `wg/data-plane-networking` 💬2
- [#8290](https://github.com/vllm-project/semantic-router/issues/8290) [Bug] Helm: a router upgrade can deadlock with the default ReadWriteOnce models PVC (no configurable Deployment strategy) `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬2
- [#8253](https://github.com/vllm-project/semantic-router/issues/8253) [Feature] Compact unreachable budget states in the offline CONCUR batch optimizer `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8252](https://github.com/vllm-project/semantic-router/issues/8252) [Bug] Grounded-fusion comparator returns KEEP_GROUNDING without the judge-solo baseline `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8257](https://github.com/vllm-project/semantic-router/issues/8257) [Bug] sr-bench drops subject-only timings and crashes on nulls `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8258](https://github.com/vllm-project/semantic-router/issues/8258) [Bug] Model runtime can close a model twice during shutdown `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8309](https://github.com/vllm-project/semantic-router/issues/8309) [Bug] Router tracing ignores the caller's sampling decision and accepts unknown sampler and exporter settings `needs-acceptance` `wg/enterprise-environment` 💬1
- [#8308](https://github.com/vllm-project/semantic-router/issues/8308) [Bug] windowed_metrics update_interval of 0s crashes the Router, and invalid time windows are dropped silently `needs-acceptance` `wg/enterprise-environment` 💬1
- [#8307](https://github.com/vllm-project/semantic-router/issues/8307) [Bug] Gemini error bodies reach clients as a generic invalid upstream error `needs-acceptance` `wg/data-plane-networking` 💬1
- [#8306](https://github.com/vllm-project/semantic-router/issues/8306) [Bug] Gemini parallel tool-call streams fail with stream_tool_identity_mismatch `needs-acceptance` `wg/data-plane-networking` 💬1
- [#8277](https://github.com/vllm-project/semantic-router/issues/8277) [Feature] Skip unnecessary scans in pkg/inflight `enhancement` `accepted` `ready-for-dev` `wg/mom-routing` 💬1
- [#8274](https://github.com/vllm-project/semantic-router/issues/8274) [Bug] CI Harness misses the standalone greetings fixture in core test selection `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬1
- [#8297](https://github.com/vllm-project/semantic-router/issues/8297) [Bug] Setup wizard says "Writes config.yaml", but activation does not change config.yaml `bug` `needs-acceptance` `wg/developer-experience-ecosystem`

#### 🔒 Closed Issues
- [#4951](https://github.com/vllm-project/semantic-router/issues/4951) [Test] Mark single-class feedback baseline runs as non-comparable
- [#8082](https://github.com/vllm-project/semantic-router/issues/8082) [Bug] metrics_delta reports negative routing decisions after Prometheus counter reset
- [#7771](https://github.com/vllm-project/semantic-router/issues/7771) [Bug] Jailbreak guard never scans a tool result replayed between two parallel calls
- [#8204](https://github.com/vllm-project/semantic-router/issues/8204) [Bug] Branch-image agent-task validation ignores configured overall success-rate threshold
- [#8198](https://github.com/vllm-project/semantic-router/issues/8198) [Bug] Handle empty comparisons in reasoning mode canonical patch generation
- [#8051](https://github.com/vllm-project/semantic-router/issues/8051) [Bug] A local rate-limit rule with an unknown `unit` is silently enforced per minute
- [#7898](https://github.com/vllm-project/semantic-router/issues/7898) [Docs] zh-Hans configuration page is missing listener and pricing fields present in English
- [#7740](https://github.com/vllm-project/semantic-router/issues/7740) [Bug] Model runtime: an image is accepted or refused depending on how the request sends it (multipart under vllm-sr/5.0, animated images)
- [#8050](https://github.com/vllm-project/semantic-router/issues/8050) [Bug] Windows CLI returns exit 1 for valid configs when stdout uses GBK
- [#8149](https://github.com/vllm-project/semantic-router/issues/8149) [Bug] discard_quality incorrectly counts median responses as below median
- [#8037](https://github.com/vllm-project/semantic-router/issues/8037) [Bug] benchmark run rejects large dataset-backed plans exported by benchmark plan
- [#8033](https://github.com/vllm-project/semantic-router/issues/8033) [Bug] Dashboard Re-run drops saved session context and sampling seed from dry runs
- [#8241](https://github.com/vllm-project/semantic-router/issues/8241) [Bug] ServeConfig accepts invalid values for threads without validation

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*