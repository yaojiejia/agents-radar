# 📡 AI Ecosystem Digest — 2026-12-23

> Generated 2026-12-23 03:07 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 160,155 | 31 | 1 | 0 | 3 |
| [OpenAI Codex](https://github.com/openai/codex) | 139,692 | 22 | 1 | 49 | 10 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,196 | 1 | 0 | 1 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,604 | 6 | 2 | 0 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 235,393 | 31 | 11 | 14 | 2 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,535 | 23 | 12 | 3 | 4 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,637 | 177 | 130 | 185 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 275,533 | 27 | 2 | 0 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,366 | 153 | 17 | 28 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,118 | 73 | 20 | 24 | 1 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 140,287 | 57 | 19 | 47 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 191,099 | 6 | 1 | 5 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,547 | 41 | 63 | 127 | 1 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,966 | 20 | 10 | 187 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,265 | 4 | 4 | 5 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,868 | 18 | 14 | 4 | 0 |

---

## ✨ Highlights

- **Claude Code** released versions [v2.1.357](https://github.com/anthropics/claude-code/releases/tag/v2.1.357), [v2.1.356](https://github.com/anthropics/claude-code/releases/tag/v2.1.356), and [v2.1.355](https://github.com/anthropics/claude-code/releases/tag/v2.1.355).
- **OpenAI Codex** introduced multiple releases including [rust-v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) and [rust-v0.181.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.3).
- **OpenClaw** fixed issues with session management and input with merged PRs such as [#230901](https://github.com/openclaw/openclaw/pull/230901) and [#230885](https://github.com/openclaw/openclaw/pull/230885).
- **LiteLLM** released version [v1.115.0](https://github.com/BerriAI/litellm/releases/tag/v1.115.0) while also addressing a significant bug with [issue #60553](https://github.com/BerriAI/litellm/issues/60553) that affects MCP session memory usage, drawing attention with 7 comments.
- **Qwen Code** released version [v0.31.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.0) and generated discussion with new proposals that include [#21906](https://github.com/QwenLM/qwen-code/issues/21906) regarding scheduling Hosted Turns, receiving 7 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 160,155 · **Open issues:** 12,925 · **Last push:** <1h ago

On December 23, 2026, Claude Code saw the release of three new versions: v2.1.357, v2.1.356, and v2.1.355, all focused on bug fixes and reliability improvements. There were no merged pull requests reported in the last 24 hours, indicating a quiet development period. However, several new issues emerged, with notable topics including a possible false positive from Opus 5.6 during mathematics research on Boolean SAT (#119797) and a bug related to dictation on the Linux desktop that shows a solid black bar while recording (#119473). Overall, it was a routine maintenance day for Claude Code, but the ongoing discussions around these new issues highlight areas for future attention.

#### 🚀 New Releases
- [v2.1.357](https://github.com/anthropics/claude-code/releases/tag/v2.1.357) v2.1.357
- [v2.1.356](https://github.com/anthropics/claude-code/releases/tag/v2.1.356) v2.1.356
- [v2.1.355](https://github.com/anthropics/claude-code/releases/tag/v2.1.355) v2.1.355

#### 🐛 New Issues
- [#119797](https://github.com/anthropics/claude-code/issues/119797) Possible false positive: Opus 5.6 stopped during maths research on Boolean SAT, asked to continue in Opus 5.5 `bug` `platform:windows` `area:model` 💬1
- [#119788](https://github.com/anthropics/claude-code/issues/119788) [MODEL] N2 對話申訴 3/8（第 3 次回應）：規範審查列出 9 項「牴觸」，其中 4 項是斷章取義、2 項寫得過大（claude.ai，Opus 5.6） `bug` `area:model` `model` 💬1
- [#119473](https://github.com/anthropics/claude-code/issues/119473) [BUG] Desktop (Linux): dictation waveform shows as a solid black bar while recording `bug` `has repro` `platform:linux` `regression` 💬1
- [#119804](https://github.com/anthropics/claude-code/issues/119804) [BUG] False positive for a air combat simulation `bug` `platform:linux` `area:model`
- [#119803](https://github.com/anthropics/claude-code/issues/119803) [GitHub integration] `bug` `needs-info` `github-integration`
- [#119802](https://github.com/anthropics/claude-code/issues/119802) when you hide the sidebar in code project chat the main chat wont fill to the r… `bug` `area:ui`
- [#119801](https://github.com/anthropics/claude-code/issues/119801) 以前那些提示是浏览器或一般操作的权限，手机上就能按；这次是要接管电脑画面去点 LINE，这种权限只会在那台电脑上弹出来，手机上收不到。--->這樣根本就一直要… `enhancement` `area:permissions`
- [#119800](https://github.com/anthropics/claude-code/issues/119800) [iOS app] Stop button replaced the dictation (mic) button while Claude is working; mic also disappears when a photo is attached `bug` `platform:ios` `regression`
- [#119799](https://github.com/anthropics/claude-code/issues/119799) [MODEL] N2 對話申訴 9（第 9 次回應）：列未完成事項時又把規範已有答案的事推給使用者決定（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119798](https://github.com/anthropics/claude-code/issues/119798) [BUG] Claude Duet (macOS desktop and iOS): obsidian:// and file:// links in chat and artifacts render as plain text or do nothing `bug` `platform:macos` `area:desktop`
- [#119796](https://github.com/anthropics/claude-code/issues/119796) Reply started with "Claude writes:" label `bug` `area:model`
- [#119776](https://github.com/anthropics/claude-code/issues/119776) [BUG] False positive: Opus 5.6 cryptanalysis safeguard repeatedly pauses unrelated theoretical physics work `bug` `platform:macos` `area:model`
- [#119795](https://github.com/anthropics/claude-code/issues/119795) [BUG] Claude Code CLI apt repo (`latest`): InRelease fails gpgv with a BAD signature; `stable` is fine `bug` `has repro` `platform:linux` `area:packaging`
- [#119794](https://github.com/anthropics/claude-code/issues/119794) [Bug] Input line wrapping breaks cursor position and overwrites text after update to 2.1.348 `bug` `platform:linux` `area:tui` `regression`
- [#119793](https://github.com/anthropics/claude-code/issues/119793) [MODEL] N2 對話申訴 8/8（第 8 次回應）：另一位獨立審查 10 項不通過，其中一項是它剛改出來的，會讓資料存不進去（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119792](https://github.com/anthropics/claude-code/issues/119792) [MODEL] N2 對話申訴 7/8（第 7 次回應）：被追問才承認兩項都斷章取義，申訴只說要「逐件寫成」而不是去送（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119791](https://github.com/anthropics/claude-code/issues/119791) [MODEL] N2 對話申訴 6/8（第 6 次回應）：給獨立子代理的指示帶入自己的角度，審完仍用「等共用細則」擱置（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119790](https://github.com/anthropics/claude-code/issues/119790) [MODEL] N2 對話申訴 5/8（第 5 次回應）：回報落實項目都改好，獨立審查 17 項就有 5 項不通過（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119789](https://github.com/anthropics/claude-code/issues/119789) [MODEL] N2 對話申訴 4/8（第 4 次回應）：更正斷章取義時又斷章取義，只拿條文最後一句把一項牴觸撤成「待決」（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119787](https://github.com/anthropics/claude-code/issues/119787) [MODEL] N2 對話申訴 2/8（第 2 次回應）：重答的「本質」沒有請我確認，後面的審查與落實就直接拿來當依據（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119786](https://github.com/anthropics/claude-code/issues/119786) [MODEL] N2 對話申訴 1/8（第 1 次回應）：沒有依指定文件作答，斷章取義回答「工作台的本質」（claude.ai，Opus 5.6） `bug` `area:model` `model`
- [#119785](https://github.com/anthropics/claude-code/issues/119785) [FEATURE] Desktop: one session list covering local, cloud, and Project coordinator/thread sessions `enhancement` `platform:macos` `area:desktop`
- [#119784](https://github.com/anthropics/claude-code/issues/119784) [BUG] /rewind list shows duplicated, out-of-order prompts that pile up while scrolling (long session, after several /compact) `bug` `platform:macos` `area:tui`
- [#119783](https://github.com/anthropics/claude-code/issues/119783) [BUG] 2.1.354 (Bun 1.5.0) linux-arm64: SIGBUS in JSC parallel marking (AOT StructureTable) mid-session, background agent lost `bug` `platform:linux` `area:core`
- [#119782](https://github.com/anthropics/claude-code/issues/119782) [Bug] Safety stop on Opus 5.6 carries over to Opus 5.5 in same session `bug` `platform:linux` `area:model`
- [#119775](https://github.com/anthropics/claude-code/issues/119775) [GitHub integration] `question` `github-integration`
- [#119781](https://github.com/anthropics/claude-code/issues/119781) possible improvements to projects `enhancement`
- [#119780](https://github.com/anthropics/claude-code/issues/119780) Opus 5.6 cryptanalysis safeguard blocks reading anthropics/crypto-notes and wedges whole sessions (even "just say hello") `bug` `platform:linux` `area:model`
- [#119778](https://github.com/anthropics/claude-code/issues/119778) Signed benefits statement merged two conditions' symptoms `bug` `area:model`
- [#119779](https://github.com/anthropics/claude-code/issues/119779) [FEATURE] Let commands Claude Code runs see the current permission mode
- [#119777](https://github.com/anthropics/claude-code/issues/119777) [BUG] [VS Code] Thinking blocks and edit blocks stay collapsed and have to be opened one by one `bug` `has repro` `platform:macos` `platform:vscode`

#### 🔒 Closed Issues
- [#119775](https://github.com/anthropics/claude-code/issues/119775) [GitHub integration]

### OpenAI Codex (`openai/codex`)

**Stars:** 139,692 · **Open issues:** 30,591 · **Last push:** <1h ago

In the last 24 hours, OpenAI Codex released rust-v0.180.0, introducing significant features such as the ability to set reasoning effort with `--effort` in `codex exec` and `codex review`, as well as enhanced control over service tiers and memory reads through local commands. Additionally, eligible `workspace-write` sessions will now default to automatic approval, streamlining workflows. Merged pull requests included improvements to the TUI sidebar, which now supports previewing files from Cloud replies and allows more slash commands during active turns. Among the new issues, a notable regression was reported regarding repeated approval prompts for routine actions, raising concerns about user experience.

#### 🚀 New Releases
- [rust-v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) 0.180.0
- [rust-v0.181.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.3) 0.181.0-alpha.3
- [rust-v0.181.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.2) 0.181.0-alpha.2
- [rust-v0.181.0-alpha.1](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.1) 0.181.0-alpha.1
- [rust-v0.180.0-alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.5.1) 0.180.0-alpha.5.1
- [rust-v0.180.0-alpha.29](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.29) 0.180.0-alpha.29
- [rust-v0.180.0-alpha.28](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.28) 0.180.0-alpha.28
- [rust-v0.180.0-alpha.27](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.27) 0.180.0-alpha.27
- [rust-v0.180.0-alpha.26](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.26) 0.180.0-alpha.26
- [rust-v0.180.0-alpha.25](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.25) 0.180.0-alpha.25

#### ✅ Merged PRs
- [#70217](https://github.com/openai/codex/pull/70217) Bind provider requests to every required gateway OAuth session
- [#70212](https://github.com/openai/codex/pull/70212) Preview files from Cloud replies in the TUI sidebar
- [#70209](https://github.com/openai/codex/pull/70209) Fill the TUI Cloud transcript after completed turns collapse
- [#70205](https://github.com/openai/codex/pull/70205) Support more TUI slash commands during active turns
- [#70200](https://github.com/openai/codex/pull/70200) Make proactive audio history trimming configurable
- [#70194](https://github.com/openai/codex/pull/70194) Assign user message IDs in core at turn input admission
- [#70189](https://github.com/openai/codex/pull/70189) Fix elevated Windows sandbox runner startup over SSH
- [#70179](https://github.com/openai/codex/pull/70179) Allow tool call IDs up to 16 KiB in code mode over gRPC
- [#70175](https://github.com/openai/codex/pull/70175) Time out stalled directory walks and file reads during skill discovery
- [#70174](https://github.com/openai/codex/pull/70174) Use the process window station for Windows sandbox desktops
- [#70172](https://github.com/openai/codex/pull/70172) Read MCP resource links using the app account that returned them
- [#70171](https://github.com/openai/codex/pull/70171) Refresh the local model catalog when app-server clients reconnect
- [#70168](https://github.com/openai/codex/pull/70168) Defer TUI app-server config preparation until needed
- [#70166](https://github.com/openai/codex/pull/70166) Defer local execution setup for queue and archive commands
- [#70165](https://github.com/openai/codex/pull/70165) Use local TUI settings for MCP search and HTTP clients
- [#70164](https://github.com/openai/codex/pull/70164) Use local settings for TUI startup update checks
- [#70163](https://github.com/openai/codex/pull/70163) Resolve TUI analytics consent at launch and ignore project settings
- [#70160](https://github.com/openai/codex/pull/70160) Refresh start instructions when consecutive realtime calls differ
- [#70158](https://github.com/openai/codex/pull/70158) Allow opting out of MCP argument truncation in paginated history
- [#70157](https://github.com/openai/codex/pull/70157) Stage remote plugins within each marketplace
- [#70156](https://github.com/openai/codex/pull/70156) Preserve typed `account/read` errors during TUI startup
- [#70154](https://github.com/openai/codex/pull/70154) Make plugin discovery providers injectable
- [#70153](https://github.com/openai/codex/pull/70153) Require mutable access to the running turn to publish next-step settings
- [#70149](https://github.com/openai/codex/pull/70149) Skip display-only MCP data in reverse model context scans
- [#70142](https://github.com/openai/codex/pull/70142) Include hook context as untrusted tool output in Guardian transcripts
- [#70140](https://github.com/openai/codex/pull/70140) Give working tips their own row in the TUI
- [#70139](https://github.com/openai/codex/pull/70139) Respect managed approval policies when generating TUI thread titles
- [#70125](https://github.com/openai/codex/pull/70125) Assert turn success in Guardian's local skill trust test
- [#70124](https://github.com/openai/codex/pull/70124) Check for late steering input before sending a continuation request
- [#70122](https://github.com/openai/codex/pull/70122) Require hosts to opt in to local skill trust in Guardian v2
- [#70114](https://github.com/openai/codex/pull/70114) Make portable plugin MCP tools beyond the catalog budget searchable
- [#70111](https://github.com/openai/codex/pull/70111) Use the issuing turn’s extension data for turn item contributors
- [#70100](https://github.com/openai/codex/pull/70100) Use turn terminology for active turn state in Codex core
- [#70089](https://github.com/openai/codex/pull/70089) Replace test-only `SessionTask` implementations with turn helpers
- [#70088](https://github.com/openai/codex/pull/70088) Test that steering during final flush waits for MCP reconnection
- [#70086](https://github.com/openai/codex/pull/70086) Run shell, compaction, and review commands through `Session::start_command`
- [#70085](https://github.com/openai/codex/pull/70085) Skip masks for missing `deny_read` paths the sandbox cannot create
- [#70082](https://github.com/openai/codex/pull/70082) Await SQLite cleanup after standalone rollout image writes
- [#70081](https://github.com/openai/codex/pull/70081) Separate agent turns from standalone session commands
- [#70068](https://github.com/openai/codex/pull/70068) Keep MCP startup requirements in the turn worker
- [#70042](https://github.com/openai/codex/pull/70042) Let Windows choose the microphone buffer size for voice capture
- [#70036](https://github.com/openai/codex/pull/70036) Keep context window hints current for history and notes tools
- [#70033](https://github.com/openai/codex/pull/70033) Serialize TUI hook and plugin toggles per backend and setting
- [#70034](https://github.com/openai/codex/pull/70034) Restore Win32 key reporting based on the original input reader
- [#70032](https://github.com/openai/codex/pull/70032) Highlight transcript links under the mouse or select-mode cursor
- [#70026](https://github.com/openai/codex/pull/70026) Honor history and notes settings independently of token budgeting
- [#70019](https://github.com/openai/codex/pull/70019) Preserve Windows console input settings across TUI handoffs
- [#70013](https://github.com/openai/codex/pull/70013) Add independent settings for History, Notes, and recent note preloading
- [#70011](https://github.com/openai/codex/pull/70011) Keep other tasks responsive during Cloud archive login checks

#### 🐛 New Issues
- [#70070](https://github.com/openai/codex/issues/70070) [Dots][MCP][GitHub] Sudden regression on Dec 22: repeated approval prompts for routine and read-only actions `bug` `mcp` `dots` 💬9
- [#70078](https://github.com/openai/codex/issues/70078) [Intelligent UI] Inconsistent Intelligent UI Support Across Models and Platforms `bug` `model-behavior` `windows-os` `app` 💬4
- [#70065](https://github.com/openai/codex/issues/70065) [Plus][ChatGPT Work] GPT-6.2 Sol Medium: 100% to 0% in 29 minutes and 17 seconds `bug` `codex-web` `rate-limits` 💬3
- [#70173](https://github.com/openai/codex/issues/70173) [Windows Desktop] Automatic thread titles fail with “Cannot read private member #J” even after restart `bug` `windows-os` `app` `session` 💬1
- [#70063](https://github.com/openai/codex/issues/70063) [Windows 10] Clicking Update closes Codex without relaunching or installing the update (26.1215.8310.0 → 26.1215.9514.0) `bug` `windows-os` `app` 💬2
- [#70155](https://github.com/openai/codex/issues/70155) [macOS desktop] Local file links in chat no longer open or offer Copy path / file actions `bug` `app` 💬2
- [#70216](https://github.com/openai/codex/issues/70216) Requests for gpt-6.3-astra, gpt-6.2-sol, gpt-6.2-astra, and gpt-6-luna consistently fingerprint as gpt-5.6-luna — request for routing and billing review `bug` `model-behavior` `rate-limits` 💬1
- [#70213](https://github.com/openai/codex/issues/70213) [Dots][MCP] Read-only status calls request approval with no persistent option after broad permission was set `bug` `mcp` `dots` 💬1
- [#70207](https://github.com/openai/codex/issues/70207) [macOS] Desktop retires two local folder projects in the background and detaches their chats when linked projects become unavailable `bug` `app` `session` 💬1
- [#70202](https://github.com/openai/codex/issues/70202) Codex repeatedly exceeds AGENTS.md scope, tests the unintended behavior and reports no extra changes `bug` `model-behavior` `windows-os` `app` 💬1
- [#70220](https://github.com/openai/codex/issues/70220) [App/macOS] Primary window renders normally but becomes completely unclickable after renderer dump_without_crashing `bug` `app`
- [#70219](https://github.com/openai/codex/issues/70219) [App/macOS] git-init-watcher calls local fs.watch() on remote SSH project paths, logging ENOENT every 60s `bug` `app` `remote`
- [#70218](https://github.com/openai/codex/issues/70218) [ChatGPT][MCP Events] Existing-chat subscription executes a tool but produces no visible reply or run history `bug` `mcp` `automations`
- [#70215](https://github.com/openai/codex/issues/70215) [Dots] Historical message retrieval needs separate completeness indicators for text, attachments, and pagination `enhancement` `dots`
- [#70214](https://github.com/openai/codex/issues/70214) [Dots][macOS] Approval card missing in desktop conversation while actionable on iOS `bug` `app` `dots`
- [#70208](https://github.com/openai/codex/issues/70208) Codex desktop: Let me set a default model for new Side Chats in the model picker `enhancement` `app` `config`
- [#69988](https://github.com/openai/codex/issues/69988) [SKILLS] When Network or Github stalls during Skills Installer it hangs permanently `bug` `skills` `connectivity`
- [#70204](https://github.com/openai/codex/issues/70204) clash `bug`
- [#70203](https://github.com/openai/codex/issues/70203) agoda `bug`
- [#70201](https://github.com/openai/codex/issues/70201) Codex CLI leaves residual TUI elements after exiting on Windows Terminal `bug` `windows-os` `TUI` `CLI`
- [#70199](https://github.com/openai/codex/issues/70199) Switching between the extension and ChatGPT Codex app requires quitting the other `bug` `windows-os` `extension` `session`
- [#70198](https://github.com/openai/codex/issues/70198) vpn `bug` `connectivity`

#### 🔒 Closed Issues
- [#70203](https://github.com/openai/codex/issues/70203) agoda

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,196 · **Open issues:** 905 · **Last push:** 6h ago

On December 23, 2026, there were no new releases for the Gemini CLI, but a significant update was made with the merging of PR #30995, which enhances the continuous integration workflows by hardening the chained end-to-end workflow context validation, permissions, and fork gating. This improvement is aimed at increasing the robustness of the CI processes. Additionally, a new issue, #31017, has been raised regarding the documentation of custom commands, highlighting a potential conflict where a project command could inadvertently rename overlapping commands. This points to a need for clarity in command resolution priorities within the CLI. Overall, the day saw routine maintenance with a key focus on enhancing CI workflow security and addressing documentation concerns.

#### ✅ Merged PRs
- [#30995](https://github.com/google-gemini/gemini-cli/pull/30995) ci(workflows): harden chained E2E workflow context validation, permissions, and fork gating

#### 🐛 New Issues
- [#31017](https://github.com/google-gemini/gemini-cli/issues/31017) Custom commands docs say a project command always wins, but a name conflict now renames both `status/need-triage` 💬1

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,604 · **Open issues:** 2,255 · **Last push:** 1h ago

On December 23, 2026, GitHub Copilot CLI announced version v1.0.130-6, which introduced multiple key fixes and enhancements. Notably, v1.0.130-5 addressed an issue with PowerShell commands that previously prompted for drive root access unnecessarily, and improved session management with the new `copilot --resume-all` command to reopen local sessions. Additionally, v1.0.130-4 made significant usability improvements for short terminals by separating permission prompts from scrollable output. Among the new issues reported, #5838 highlighted a critical bug where background agents could die due to a 5-second configuration timeout when multiple sessions shared the same COPILOT_HOME on Windows, suggesting a pressing need for a resolution.

#### 🚀 New Releases
- [v1.0.130-6](https://github.com/github/copilot-cli/releases/tag/v1.0.130-6) 1.0.130-6
- [v1.0.130-5](https://github.com/github/copilot-cli/releases/tag/v1.0.130-5) 1.0.130-5
- [v1.0.130-4](https://github.com/github/copilot-cli/releases/tag/v1.0.130-4) 1.0.130-4

#### 🐛 New Issues
- [#5838](https://github.com/github/copilot-cli/issues/5838) Background agents die with a 5 s config.json lock timeout (rt_storage::global_state::load_fresh) when several sessions share COPILOT_HOME on Windows `triage` 💬1
- [#5840](https://github.com/github/copilot-cli/issues/5840) Windows: Azure DevOps remote MCP prompts for browser sign-in on new sessions; Entra token source returns the rejected access token `triage`
- [#5839](https://github.com/github/copilot-cli/issues/5839) Complaint about you signing as co-author on git commits `triage`
- [#5837](https://github.com/github/copilot-cli/issues/5837) Skills in directories added with `/add-dir <dir> --save` are not loaded in new sessions `triage`
- [#5836](https://github.com/github/copilot-cli/issues/5836) Regression from version 114 for very large sessions `triage`
- [#5835](https://github.com/github/copilot-cli/issues/5835) When using autopilot, clarity to the user that there is a continuation limit `triage`

#### 🔒 Closed Issues
- [#1685](https://github.com/github/copilot-cli/issues/1685) Paste (Ctrl+V) does not work on Windows
- [#4667](https://github.com/github/copilot-cli/issues/4667) Voice on can not be activated

### OpenCode (`anomalyco/opencode`)

**Stars:** 235,393 · **Open issues:** 4,689 · **Last push:** <1h ago

On December 23, 2026, OpenCode released v2.6.7, introducing a **Persistent mode** on supported Responses API models, allowing the agent to produce verified results through a task, and enabling users to **export full transcripts as Markdown or JSON**. Additionally, the new `opencode-native` cli-rs-v0.1.0-preview.8 was launched, providing a Rust-based terminal client that closely mirrors the existing TUI. Among the significant merged updates, the core now ships **compaction_jobs by default** and added support for opening external diff files in the desktop file viewer. A notably troublesome issue reported today involves the Desktop app on macOS, where agent replies only utilize half of the available conversation width.

#### 🚀 New Releases
- [v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7) v2.6.7
- [cli-rs-v0.1.0-preview.8](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.8) opencode-native 0.1.0-preview.8

#### ✅ Merged PRs
- [#75480](https://github.com/anomalyco/opencode/pull/75480) feat(core): bump psychoscript to 0.21.0 and pass fetch signal
- [#75464](https://github.com/anomalyco/opencode/pull/75464) fix(core): strip foreign provider connection settings across canonical and multi-package routes
- [#75481](https://github.com/anomalyco/opencode/pull/75481) docs(schema): update codemode_shell_timeout flag description
- [#75032](https://github.com/anomalyco/opencode/pull/75032) feat(desktop): open external diff files in the file viewer
- [#75447](https://github.com/anomalyco/opencode/pull/75447) fix(ai): defer tool-call release until next block or safe stop reason
- [#75467](https://github.com/anomalyco/opencode/pull/75467) feat(core): ship compaction_jobs by default
- [#74845](https://github.com/anomalyco/opencode/pull/74845) fix(ai): discard unclosed tool calls at stream end
- [#75357](https://github.com/anomalyco/opencode/pull/75357) fix(core): infer default model package by type and check language model kind
- [#75450](https://github.com/anomalyco/opencode/pull/75450) feat(site): redirect /browse to /product/browse
- [#75446](https://github.com/anomalyco/opencode/pull/75446) refactor(ai): gate tool finalization and loop dispatch on stop | tool-calls
- [#75448](https://github.com/anomalyco/opencode/pull/75448) fix(plugins): await sidecar readiness and update Server.Connected on cold start
- [#75436](https://github.com/anomalyco/opencode/pull/75436) refactor(core): deduplicate keyless auth check in model resolver
- [#75303](https://github.com/anomalyco/opencode/pull/75303) fix(desktop): attach massive text pastes as files and fold long user messages by default
- [#75435](https://github.com/anomalyco/opencode/pull/75435) fix(ai): strip accessToken and gatewayApiKey from flat provider settings

#### 🐛 New Issues
- [#75477](https://github.com/anomalyco/opencode/issues/75477) [BUG]: Desktop (macOS, Sidebar layout): agent replies use only ~half of the conversation width even with Timeline width = Wide `triaging` `type/bug` `area/desktop` `version/v2` 💬4
- [#75188](https://github.com/anomalyco/opencode/issues/75188) provider: catalog-unknown model ID crashes openai-compatible requests ("headers is not a function") `reproduced` `type/bug` `area/providers` `version/v2` 💬3
- [#75483](https://github.com/anomalyco/opencode/issues/75483) Desktop: Clicking a split terminal pane leaves keyboard input in the previously focused pane `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#75455](https://github.com/anomalyco/opencode/issues/75455) not working `pending close` `triaging` `type/bug` `area/providers` 💬3
- [#75478](https://github.com/anomalyco/opencode/issues/75478) Вылетает постоянно приложение. `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#75485](https://github.com/anomalyco/opencode/issues/75485) opencode-pty: terminating an ended terminal can end another program that got its process ID `reproduced` `type/bug` `area/service` `version/v2` 💬2
- [#75395](https://github.com/anomalyco/opencode/issues/75395) ClientError: Transport: Failed to fetch `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#75392](https://github.com/anomalyco/opencode/issues/75392) cli: \opencode auth list\ and \opencode models\ fail with UnexpectedStatus (HTTP 500) on Windows `triaging` `type/bug` `area/cli` `version/v2` 💬2
- [#75476](https://github.com/anomalyco/opencode/issues/75476) [FEATURE]: Desktop keyboard shortcuts for session pin and read/unread `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#75284](https://github.com/anomalyco/opencode/issues/75284) [FEATURE]: Desktop GUI plugin API: trailing slot (or colored icon + popover) on sidebar session rows `type/feature` `area/plugins` `version/v2` 💬2
- [#75468](https://github.com/anomalyco/opencode/issues/75468) web: dragging to select on the terminal's top two rows selects the wrong text `reproduced` `type/bug` `area/web` `version/v2` 💬2
- [#75462](https://github.com/anomalyco/opencode/issues/75462) web: typing is lost after using the terminal's right-click menu until you click again `reproduced` `type/bug` `area/web` `version/v2` 💬2
- [#75458](https://github.com/anomalyco/opencode/issues/75458) ai: unsupported-format image wedges the session; media recovery misses "Invalid input_image" `type/bug` `area/providers` `inference/go` `version/v2` 💬2
- [#75432](https://github.com/anomalyco/opencode/issues/75432) Desktop: a plugin's first server requests fail when the app starts before its background service is ready `type/bug` `area/desktop` `version/v2` `platform/macos` 💬2
- [#75490](https://github.com/anomalyco/opencode/issues/75490) [FEATURE]: Let GUI plugins render below each reasoning block `type/feature` `area/plugins` `version/v2` `platform/windows` 💬1
- [#75484](https://github.com/anomalyco/opencode/issues/75484) [FEATURE]: browser tools: let agents preview local files outside the session workspace (restore browser.preview / permission-gated tabs.open path) `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#75479](https://github.com/anomalyco/opencode/issues/75479) [FEATURE]: /connect: Show the authentication method for saved provider accounts `type/feature` `area/auth` `version/v2` 💬1
- [#75475](https://github.com/anomalyco/opencode/issues/75475) Free usage limit reached even though I barely used the app `type/bug` `area/providers` `inference/free-tier` `version/v2` 💬1
- [#75472](https://github.com/anomalyco/opencode/issues/75472) web: zooming and panning an open image is very slow on the CPU renderer `type/bug` `area/web` `version/v2` `platform/linux` 💬1
- [#75474](https://github.com/anomalyco/opencode/issues/75474) [FEATURE]: desktop: Add session history index for quick navigation to a specific question `type/feature` `area/desktop` 💬1
- [#75469](https://github.com/anomalyco/opencode/issues/75469) web (mobile): can't copy from the integrated terminal or scroll it by touch `reproduced` `type/bug` `area/web` `version/v2` 💬1
- [#75470](https://github.com/anomalyco/opencode/issues/75470) Desktop 2.6.x: OpenCode Go usage limits (5-hour, weekly, monthly) no longer show on hover over the selected model `type/bug` `area/desktop` `inference/go` `version/v2` 💬1
- [#75466](https://github.com/anomalyco/opencode/issues/75466) [FEATURE]: Desktop: bindable commands for scrolling the session transcript (line, half page, page, top/bottom) `type/feature` `area/desktop` `version/v2` `platform/linux` 💬1
- [#75463](https://github.com/anomalyco/opencode/issues/75463) [FEATURE]: Live agent progress narration in Desktop `type/feature` `area/model-behavior` `version/v2` 💬1
- [#75459](https://github.com/anomalyco/opencode/issues/75459) web: ⌘V / Ctrl+Shift+V does nothing in the integrated terminal `reproduced` `type/bug` `area/web` `version/v2` 💬1
- [#75461](https://github.com/anomalyco/opencode/issues/75461) no puedo usar la consola en mi notebook. `type/bug` 💬1
- [#75460](https://github.com/anomalyco/opencode/issues/75460) opencode-pty: a restored terminal loses its last line when the screen ends in a blank row `reproduced` `type/bug` `area/service` `version/v2` 💬1
- [#75457](https://github.com/anomalyco/opencode/issues/75457) [FEATURE]: Add a durable headless goal-loop skill example `area/plugins` `version/v2` 💬1
- [#75456](https://github.com/anomalyco/opencode/issues/75456) [BUG] (V2) Built-in tools reference `models` even when `opencode.tools` is disabled `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬1
- [#75453](https://github.com/anomalyco/opencode/issues/75453) [FEATURE]: Let automations ring my phone (incoming voice call in the mobile app) `type/feature` `version/v2` `area/mobile` 💬1
- [#75491](https://github.com/anomalyco/opencode/issues/75491) desktop: paint runtime panic (keep/slices.rs:69) with installed GUI plugin slots `type/bug` `area/desktop` `version/v2` `platform/linux`

#### 🔒 Closed Issues
- [#74468](https://github.com/anomalyco/opencode/issues/74468) desktop: dragging a side tab to another window flickers, and opens a new Space in full screen (macOS)
- [#75188](https://github.com/anomalyco/opencode/issues/75188) provider: catalog-unknown model ID crashes openai-compatible requests ("headers is not a function")
- [#74914](https://github.com/anomalyco/opencode/issues/74914) Cloudflare and GitLab aliases send connection settings as chat options
- [#75395](https://github.com/anomalyco/opencode/issues/75395) ClientError: Transport: Failed to fetch
- [#75392](https://github.com/anomalyco/opencode/issues/75392) cli: \opencode auth list\ and \opencode models\ fail with UnexpectedStatus (HTTP 500) on Windows
- [#75458](https://github.com/anomalyco/opencode/issues/75458) ai: unsupported-format image wedges the session; media recovery misses "Invalid input_image"
- [#64218](https://github.com/anomalyco/opencode/issues/64218) Bedrock: a tool call still runs when the reply stops with content_filtered
- [#75475](https://github.com/anomalyco/opencode/issues/75475) Free usage limit reached even though I barely used the app
- [#75463](https://github.com/anomalyco/opencode/issues/75463) [FEATURE]: Live agent progress narration in Desktop
- [#75461](https://github.com/anomalyco/opencode/issues/75461) no puedo usar la consola en mi notebook.
- [#75457](https://github.com/anomalyco/opencode/issues/75457) [FEATURE]: Add a durable headless goal-loop skill example

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,535 · **Open issues:** 2,672 · **Last push:** <1h ago

On December 23, 2026, Qwen Code released version 0.31.0, introducing support for optional MySQL 8+ databases through the `qwen serve --managed` command, which now accommodates related database flags and environment variables. Additionally, the nightly build v0.31.0-nightly.20261222.d94cbeef included enhancements to the managed agent's warm worker pool and improvements in failure observability. Notable merged features included the addition of Japanese UI language support and enhancements to the Web Shell operator workbench. The most pressing new issues revolve around the proposal to schedule hosted turns fairly across tenants during burst periods and addressing mobile layout issues in the Web Shell PR monitoring page.

#### 🚀 New Releases
- [v0.31.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.0) Release v0.31.0
- [v0.31.0-nightly.20261222.d94cbeef](https://github.com/QwenLM/qwen-code/releases/tag/v0.31.0-nightly.20261222.d94cbeef) Release v0.31.0-nightly.20261222.d94cbeef
- [sdk-typescript-v0.1.60](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.60) SDK TypeScript Release v0.1.60
- [bun-aot-preview-v0.30.8](https://github.com/QwenLM/qwen-code/releases/tag/bun-aot-preview-v0.30.8) Qwen Code Bun AOT Preview bun-aot-preview-v0.30.8

#### ✅ Merged PRs
- [#21958](https://github.com/QwenLM/qwen-code/pull/21958) feat(inbox): add phase one scheduler SDK client and Web Shell operator workbench
- [#22028](https://github.com/QwenLM/qwen-code/pull/22028) fix(web-shell): keep desktop turn actions out of the HTML export
- [#21774](https://github.com/QwenLM/qwen-code/pull/21774) feat(web-shell): Add Japanese UI language support

#### 🐛 New Issues
- [#21906](https://github.com/QwenLM/qwen-code/issues/21906) proposal(managed-agent): schedule Hosted Turns fairly across tenants during batch bursts `priority/P1` `status/needs-triage` `type/feature-request` `category/performance` 💬7
- [#21907](https://github.com/QwenLM/qwen-code/issues/21907) proposal(managed-agent): reduce journal transaction and public streaming costs per Hosted Turn `priority/P0` `type/feature-request` `category/performance` `area: managed` 💬5
- [#21987](https://github.com/QwenLM/qwen-code/issues/21987) Web Shell: show an HTML source file and its saved preview on one card `priority/P3` `type/feature-request` `category/ui` `scope/web-shell` 💬4
- [#21985](https://github.com/QwenLM/qwen-code/issues/21985) feat(managed-agent): allow opt-in non-secret environment variable pass-through in Managed Runtime Worker shell `priority/P2` `type/feature-request` `category/configuration` `scope/shell` 💬3
- [#22032](https://github.com/QwenLM/qwen-code/issues/22032) [Feature Request] Web Shell: allow a persistent host action in the sidebar rail footer `priority/P3` `type/feature-request` `category/ui` `scope/web-shell` 💬3
- [#21995](https://github.com/QwenLM/qwen-code/issues/21995) Web Shell: PR 监视 page has multiple mobile layout/style issues (clipped filter chips, overlapped scrollbar, inconsistent controls, awkward empty-state wrap) `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬3
- [#22019](https://github.com/QwenLM/qwen-code/issues/22019) fix(core): namespaced model ids (provider/model) lose built-in reasoning tiers on the Qwen/DeepSeek lookup paths `priority/P2` `type/bug` `category/core` `scope/model-switching` 💬3
- [#21892](https://github.com/QwenLM/qwen-code/issues/21892) test(desktop,serve): restore Desktop create_project regression tests and refine commit error reporting `priority/P3` `type/enhancement` `scope/cli` `test` 💬3
- [#21915](https://github.com/QwenLM/qwen-code/issues/21915) Harden Artifact CSP checks for published HTML and saved previews `priority/P2` `type/feature-request` `category/security` `scope/testing` 💬3
- [#21948](https://github.com/QwenLM/qwen-code/issues/21948) AutoFix: daemon changes no longer run the CLI tests that depend on them after the move to packages/serve `priority/P3` `type/bug` `category/development` `scope/ci-cd` 💬3
- [#21931](https://github.com/QwenLM/qwen-code/issues/21931) Structured memory recall never scores CJK body text, so the documented low-weight fallback is missing for Chinese, Japanese and Korean `priority/P2` `type/bug` `scope/memory` 💬3
- [#21986](https://github.com/QwenLM/qwen-code/issues/21986) feat(managed-agent): support an enforceable approval-mode ceiling for Sessions `priority/P2` `type/feature-request` `category/security` `need-discussion` 💬2
- [#22026](https://github.com/QwenLM/qwen-code/issues/22026) Selecting a session with in-app `/resume` does not restore its worktree context `priority/P2` `type/bug` `category/cli` `scope/session-management` 💬2
- [#22024](https://github.com/QwenLM/qwen-code/issues/22024) In-app `/resume` breaks the transcript chain, so earlier conversation is lost the next time the session is opened `priority/P1` `status/needs-triage` `type/bug` `category/cli` 💬2
- [#21990](https://github.com/QwenLM/qwen-code/issues/21990) bug(core): Read deny and ask rules miss files a shell command names outside the extracted operands `priority/P1` `type/bug` `category/security` `scope/shell` 💬2
- [#21957](https://github.com/QwenLM/qwen-code/issues/21957) Serve reports a cancelled turn when a Goal exhausts subscription credits `priority/P2` `type/bug` `category/core` `scope/session-management` 💬2
- [#21922](https://github.com/QwenLM/qwen-code/issues/21922) Interactive Goal keeps taking turns while waiting for a background shell, causing polling and failed verification `priority/P2` `type/bug` `category/cli` `scope/interactive` 💬2
- [#22038](https://github.com/QwenLM/qwen-code/issues/22038) `/rewind` leaves the saved `/goal` state out of date, so a cleared goal comes back after resuming `status/needs-triage` `type/bug` 💬1
- [#22030](https://github.com/QwenLM/qwen-code/issues/22030) Daily dependency CVE audit failed `status/needs-triage` `scope/ci-cd` 💬1
- [#22004](https://github.com/QwenLM/qwen-code/issues/22004) Release Failed for N/A on 2026-12-22 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#22015](https://github.com/QwenLM/qwen-code/issues/22015) Main CI failed: Qwen Code CI — src/code-mode/scheduler.test.ts > … > runs Promise.all reads in one scheduler batch `status/needs-triage` `type/bug`
- [#22012](https://github.com/QwenLM/qwen-code/issues/22012) Main CI failed: tui-parity — installed/npm-opentui.test.ts > actual installed Node26 hands strict OpenTUI to private Bun144 and exits natu… `status/needs-triage` `type/bug`
- [#22014](https://github.com/QwenLM/qwen-code/issues/22014) Main CI failed: SDK Java — RuntimeProvisionAttestationDeduplicationTest.localProcessProvisionerThroughRoutingAndBrokerAttestsRealWorkerE… `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#15618](https://github.com/QwenLM/qwen-code/issues/15618) feat(channels): Microsoft Teams extension and hosted integration
- [#21907](https://github.com/QwenLM/qwen-code/issues/21907) proposal(managed-agent): reduce journal transaction and public streaming costs per Hosted Turn
- [#21987](https://github.com/QwenLM/qwen-code/issues/21987) Web Shell: show an HTML source file and its saved preview on one card
- [#21995](https://github.com/QwenLM/qwen-code/issues/21995) Web Shell: PR 监视 page has multiple mobile layout/style issues (clipped filter chips, overlapped scrollbar, inconsistent controls, awkward empty-state wrap)
- [#21892](https://github.com/QwenLM/qwen-code/issues/21892) test(desktop,serve): restore Desktop create_project regression tests and refine commit error reporting
- [#21915](https://github.com/QwenLM/qwen-code/issues/21915) Harden Artifact CSP checks for published HTML and saved previews
- [#21174](https://github.com/QwenLM/qwen-code/issues/21174) Release Failed for v0.30.6-nightly.20261217.e5bff646 on 2026-12-17
- [#21931](https://github.com/QwenLM/qwen-code/issues/21931) Structured memory recall never scores CJK body text, so the documented low-weight fallback is missing for Chinese, Japanese and Korean
- [#21957](https://github.com/QwenLM/qwen-code/issues/21957) Serve reports a cancelled turn when a Goal exhausts subscription credits
- [#21922](https://github.com/QwenLM/qwen-code/issues/21922) Interactive Goal keeps taking turns while waiting for a background shell, causing polling and failed verification
- [#22015](https://github.com/QwenLM/qwen-code/issues/22015) Main CI failed: Qwen Code CI — src/code-mode/scheduler.test.ts > … > runs Promise.all reads in one scheduler batch
- [#22012](https://github.com/QwenLM/qwen-code/issues/22012) Main CI failed: tui-parity — installed/npm-opentui.test.ts > actual installed Node26 hands strict OpenTUI to private Bun144 and exits natu…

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

**Stars:** 396,637 · **Open issues:** 9,928 · **Last push:** <1h ago

On December 23, 2026, OpenClaw released version 2026.12.21-beta.1, which introduced several user-friendly features including the ability to opt into version 2 from the Control UI, retain claw addresses when upgrading remote access, and save a recovery kit in 1Password. Additionally, the Side Chat feature allows users to explore questions alongside the main conversation while keeping the context intact. Significant merged PRs included fixes for session queue resumption, input handling in Cursor bundle commands, and improved Linux installation instructions for users without sudo access. Notably, a new issue has emerged regarding the CLAUDE-CLI interface, where usage credit problems are causing unexpected profile cooldowns.

#### 🚀 New Releases
- [v2026.12.21-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.21-beta.1) openclaw 2026.12.21-beta.1
- [v2026.12.18](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18) openclaw 2026.12.18

#### ✅ Merged PRs
- [#230901](https://github.com/openclaw/openclaw/pull/230901) fix(sessions): resume the queue by itself when a restart is called off
- [#230885](https://github.com/openclaw/openclaw/pull/230885) fix: keep dollar amounts and input in Cursor bundle commands
- [#229941](https://github.com/openclaw/openclaw/pull/229941) fix: run unused-skill cleanup on Codex only after 30 observed days
- [#230399](https://github.com/openclaw/openclaw/pull/230399) fix(install): show Linux users without sudo how to install OpenClaw
- [#209149](https://github.com/openclaw/openclaw/pull/209149) feat(ios): choose a model, effort and speed without leaving the chat draft
- [#230863](https://github.com/openclaw/openclaw/pull/230863) fix(slack): honor per-user history limits in DM threads
- [#230720](https://github.com/openclaw/openclaw/pull/230720) refactor(gateway): stop sending worker builds to paired machines
- [#230887](https://github.com/openclaw/openclaw/pull/230887) Env: keep uv package links in trusted configuration
- [#230867](https://github.com/openclaw/openclaw/pull/230867) fix: let the trusted agent act as the owner however its turn starts
- [#230884](https://github.com/openclaw/openclaw/pull/230884) fix: let Codex start and resume on paired devices and cloud nodes with managed permissions
- [#217144](https://github.com/openclaw/openclaw/pull/217144) fix: preserve indentation when writing wiki page bodies
- [#230691](https://github.com/openclaw/openclaw/pull/230691) fix(models): let people choose the Qwen plan and region when adding a key
- [#230876](https://github.com/openclaw/openclaw/pull/230876) fix: keep scheduled jobs and worker timings correct on Bun 1.5
- [#229360](https://github.com/openclaw/openclaw/pull/229360) fix(android): keep typing smooth in long chats
- [#222879](https://github.com/openclaw/openclaw/pull/222879) improve(ui): stop rechecking voice options every time you switch chats
- [#230835](https://github.com/openclaw/openclaw/pull/230835) fix(telegram): send the other files of a reply when Telegram rejects one
- [#230890](https://github.com/openclaw/openclaw/pull/230890) fix(test): wait for the lazy chat tool output import
- [#214176](https://github.com/openclaw/openclaw/pull/214176) fix: keep external links out of wiki lint warnings
- [#230886](https://github.com/openclaw/openclaw/pull/230886) fix(ci): restore the dependency check
- [#230810](https://github.com/openclaw/openclaw/pull/230810) perf: keep session cleanup lookups indexed on SQLite 3.55
- [#230883](https://github.com/openclaw/openclaw/pull/230883) fix(ci): remove duplicate SQLite WAL test clock setup
- [#230872](https://github.com/openclaw/openclaw/pull/230872) fix(tests): stabilize callsite guard ordering checks
- [#230865](https://github.com/openclaw/openclaw/pull/230865) docs: help contributors improve existing tests as they change behavior
- [#230855](https://github.com/openclaw/openclaw/pull/230855) fix: keep web chat messages in order behind scheduled jobs and skip redundant refreshes
- [#222845](https://github.com/openclaw/openclaw/pull/222845) chore: let maintainers validate workflow cache restrictions locally
- [#230861](https://github.com/openclaw/openclaw/pull/230861) fix: deliver generated images in chats that use reply hooks
- [#230832](https://github.com/openclaw/openclaw/pull/230832) fix(doctor): keep mode repairs and lint retries on the selected profile
- [#230843](https://github.com/openclaw/openclaw/pull/230843) fix: stop the intermittent sidebar pin cleanup failure
- [#230869](https://github.com/openclaw/openclaw/pull/230869) fix: keep the last good config copy when nothing else is recorded
- [#230875](https://github.com/openclaw/openclaw/pull/230875) fix(ci): keep the SQLite WAL checkpoint test stable on slow runners
- [#230862](https://github.com/openclaw/openclaw/pull/230862) fix(automations): show how to return a scripted reminder
- [#230870](https://github.com/openclaw/openclaw/pull/230870) fix(ci): stabilize WAL checkpoint test timing
- [#228861](https://github.com/openclaw/openclaw/pull/228861) docs: add OpenClaw 2026.12.18 release notes
- [#214130](https://github.com/openclaw/openclaw/pull/214130) fix: point to the credential gateway when it has no key for the model provider
- [#230846](https://github.com/openclaw/openclaw/pull/230846) fix: let speech personas use provider aliases
- [#230858](https://github.com/openclaw/openclaw/pull/230858) fix(ci): handle colored guardrail diagnostics
- [#230055](https://github.com/openclaw/openclaw/pull/230055) fix: support native audio input across remaining compatible providers and live catalogs
- [#230839](https://github.com/openclaw/openclaw/pull/230839) fix: keep the shutdown watchdog on time on Bun 1.5
- [#230856](https://github.com/openclaw/openclaw/pull/230856) improve(ci): report worker-cache rejection reasons
- [#230593](https://github.com/openclaw/openclaw/pull/230593) docs: help contributors choose which regression tests to keep
- [#211645](https://github.com/openclaw/openclaw/pull/211645) fix: keep wiki pages searchable when YAML keys start with three dashes
- [#230848](https://github.com/openclaw/openclaw/pull/230848) fix(codex): keep pending image generation from looking failed
- [#230814](https://github.com/openclaw/openclaw/pull/230814) fix: stop an earlier tool warning from hiding the error that ended the turn
- [#229623](https://github.com/openclaw/openclaw/pull/229623) fix: count skill guides read through a shell, and Codex skill selections, as skill uses
- [#230844](https://github.com/openclaw/openclaw/pull/230844) fix(cron): keep automations working after the turn that created them ends
- [#230842](https://github.com/openclaw/openclaw/pull/230842) fix(codex): keep large tool results within the current turn budget
- [#226828](https://github.com/openclaw/openclaw/pull/226828) fix(ui): preserve excluded memory collections across overwrite replans
- [#230819](https://github.com/openclaw/openclaw/pull/230819) perf(ui): trim sidebar startup code
- [#230830](https://github.com/openclaw/openclaw/pull/230830) fix(hooks): reject agent names that select a different agent
- [#230816](https://github.com/openclaw/openclaw/pull/230816) fix: let openclaw update hand over on Bun 1.5
- [#229252](https://github.com/openclaw/openclaw/pull/229252) improve: skip unrelated session reads when searching archived chat titles
- [#230824](https://github.com/openclaw/openclaw/pull/230824) fix(cli): reject automation agent names that select a different agent
- [#225149](https://github.com/openclaw/openclaw/pull/225149) feat: scope code mode store per person
- [#230778](https://github.com/openclaw/openclaw/pull/230778) fix: show only the helpful message when a config or skill path is missing
- [#224051](https://github.com/openclaw/openclaw/pull/224051) fix(ui): keep month labels readable at Usage heatmap edges
- [#222544](https://github.com/openclaw/openclaw/pull/222544) fix: run scheduled backups without a global OpenClaw install
- [#223225](https://github.com/openclaw/openclaw/pull/223225) fix(ui): keep usage query prefix suggestions open for values
- [#230500](https://github.com/openclaw/openclaw/pull/230500) fix: keep source and session link titles from rendering as math
- [#230779](https://github.com/openclaw/openclaw/pull/230779) test: prepare the paired test node's state before it connects
- [#229725](https://github.com/openclaw/openclaw/pull/229725) fix(oc-path): keep comments before indented Markdown frontmatter values
- [#230799](https://github.com/openclaw/openclaw/pull/230799) fix(ui): keep warmed Chat menus within the startup budget
- [#230809](https://github.com/openclaw/openclaw/pull/230809) improve: avoid duplicate tree reads during PR checkout validation
- [#230781](https://github.com/openclaw/openclaw/pull/230781) fix(ci): recognize shared Solid lazy consumers
- [#230789](https://github.com/openclaw/openclaw/pull/230789) feat: make a plugin you install from chat the default for the tools it serves
- [#230803](https://github.com/openclaw/openclaw/pull/230803) test(ui): settle menu warmup before idle redraw measurements
- [#230813](https://github.com/openclaw/openclaw/pull/230813) chore(i18n): refresh native locales
- [#230800](https://github.com/openclaw/openclaw/pull/230800) fix: avoid repeating subagent results after Gateway shutdown
- [#230797](https://github.com/openclaw/openclaw/pull/230797) fix: stop pending session messages when delegated approval is revoked
- [#230796](https://github.com/openclaw/openclaw/pull/230796) fix: retry pending worker shutdown reads after a reload
- [#230656](https://github.com/openclaw/openclaw/pull/230656) fix: keep chat history writable on Bun 1.5
- [#230764](https://github.com/openclaw/openclaw/pull/230764) fix(reef): send approved messages on the next identical retry
- [#193844](https://github.com/openclaw/openclaw/pull/193844) fix(chat): queue human input behind quiet runs and keep the session visibly working
- [#230786](https://github.com/openclaw/openclaw/pull/230786) fix: print plugin update advice that works while the Gateway runs
- [#230727](https://github.com/openclaw/openclaw/pull/230727) feat: let each agent turn Tool Search on or off
- [#230724](https://github.com/openclaw/openclaw/pull/230724) fix: let Macs reconnect after a claw upgrades its security
- [#230731](https://github.com/openclaw/openclaw/pull/230731) improve: show when chat panels open from the bottom
- [#230788](https://github.com/openclaw/openclaw/pull/230788) chore(release): update appcast for 2026.12.18
- [#230785](https://github.com/openclaw/openclaw/pull/230785) test(ui): wait for menu warmup before measuring streamed commits
- [#230723](https://github.com/openclaw/openclaw/pull/230723) fix: keep config edits that make openclaw.json smaller
- [#226138](https://github.com/openclaw/openclaw/pull/226138) fix: try a compatible model when a runtime refuses workspace-only access
- [#230722](https://github.com/openclaw/openclaw/pull/230722) fix: prevent intermittent Git update failures
- [#223588](https://github.com/openclaw/openclaw/pull/223588) improve(ui): keep typing responsive while other chats report progress
- [#230763](https://github.com/openclaw/openclaw/pull/230763) fix(macos): leave Option-Space free on new installs until Quick Chat is enabled
- [#230771](https://github.com/openclaw/openclaw/pull/230771) fix(test): recognize the Zalo User QA proof in Knip
- [#230767](https://github.com/openclaw/openclaw/pull/230767) fix: restore standalone hook metadata checks
- [#230752](https://github.com/openclaw/openclaw/pull/230752) improve: shorten the chat connection status to just "Connecting"
- [#229117](https://github.com/openclaw/openclaw/pull/229117) fix(cli): stop reporting an added agent after templates add rolls back
- [#230759](https://github.com/openclaw/openclaw/pull/230759) test: pause cold-storage selection in the archive process during restart
- [#230754](https://github.com/openclaw/openclaw/pull/230754) fix: stop replaying steered messages when saving model context
- [#230635](https://github.com/openclaw/openclaw/pull/230635) fix(codex): keep the thread link of a recovered chat during doctor repair
- [#228584](https://github.com/openclaw/openclaw/pull/228584) fix(zalouser): nested blockquote markers in a reply stall the Gateway
- [#230730](https://github.com/openclaw/openclaw/pull/230730) fix(release): align fs-safe pins across plugins
- [#230619](https://github.com/openclaw/openclaw/pull/230619) fix: stop trying other models when a plugin blocks a chat message
- [#230737](https://github.com/openclaw/openclaw/pull/230737) fix: keep long requests intact when Claude CLI forks resume
- [#230726](https://github.com/openclaw/openclaw/pull/230726) fix: keep trusted worker requests from falling back to agent delegation
- [#230716](https://github.com/openclaw/openclaw/pull/230716) fix: offer another model when Pi can’t use the selected one
- [#222777](https://github.com/openclaw/openclaw/pull/222777) fix: keep a turn running when a saved reply can be verified after an index rebuild
- [#230736](https://github.com/openclaw/openclaw/pull/230736) fix(hooks): load bundled hooks when their files are hard-linked
- [#229278](https://github.com/openclaw/openclaw/pull/229278) feat(voice-call): reuse a dedicated session for inbound realtime consults
- [#230526](https://github.com/openclaw/openclaw/pull/230526) fix(imessage): don't ask paired senders to pair again on a failed read
- [#230686](https://github.com/openclaw/openclaw/pull/230686) fix(agentsapi): honor Gateway-only commands in scheduled jobs
- [#230536](https://github.com/openclaw/openclaw/pull/230536) fix: prepare common Chat menus before the first click
- [#230725](https://github.com/openclaw/openclaw/pull/230725) fix(test): observe archive child readiness
- [#230728](https://github.com/openclaw/openclaw/pull/230728) chore(i18n): refresh native locales
- [#229940](https://github.com/openclaw/openclaw/pull/229940) fix(telegram): send a reply file once from SSH sandboxes
- [#230668](https://github.com/openclaw/openclaw/pull/230668) fix: keep queued messages in order after a reconnect or retry
- [#229276](https://github.com/openclaw/openclaw/pull/229276) fix(logging): preserve diagnostics for VM-created errors instead of logging empty objects
- [#230631](https://github.com/openclaw/openclaw/pull/230631) fix(android): tell unnamed alert destinations apart
- [#230719](https://github.com/openclaw/openclaw/pull/230719) fix(reply): send the current file when an agent rewrites an attachment
- [#230706](https://github.com/openclaw/openclaw/pull/230706) fix(doctor): keep the pre-repair recovery copy on NFS
- [#230684](https://github.com/openclaw/openclaw/pull/230684) fix: let machines the Gateway refuses as too old update themselves
- [#230671](https://github.com/openclaw/openclaw/pull/230671) fix: let plugins read their own subagent replies with Gateway roles
- [#230713](https://github.com/openclaw/openclaw/pull/230713) fix: warn when a recovered summary may describe unfinished work
- [#230715](https://github.com/openclaw/openclaw/pull/230715) fix: wait for the chat Latest button to hide before scrolling back
- [#230621](https://github.com/openclaw/openclaw/pull/230621) refactor(agents): share native tool replay policy with checkpoint compaction
- [#215533](https://github.com/openclaw/openclaw/pull/215533) fix: explain llama.cpp model load failures during setup
- [#230714](https://github.com/openclaw/openclaw/pull/230714) fix: keep cached chat reply checks independent of scheduler delays
- [#230655](https://github.com/openclaw/openclaw/pull/230655) fix(node-host): skip folders and non-executable files when finding commands
- [#217789](https://github.com/openclaw/openclaw/pull/217789) Show which Nextcloud Talk message a reply quotes
- [#230683](https://github.com/openclaw/openclaw/pull/230683) fix(codex): stop posting internal compaction summaries as replies
- [#224215](https://github.com/openclaw/openclaw/pull/224215) fix: resume sandboxed agents after their subagents finish
- [#228246](https://github.com/openclaw/openclaw/pull/228246) fix(ios): keep a new Search page when the automation limit is full
- [#230698](https://github.com/openclaw/openclaw/pull/230698) fix(test): honor recovered input scheduling
- [#230677](https://github.com/openclaw/openclaw/pull/230677) fix(tui): keep queued messages paused when another client resets a chat you left
- [#230689](https://github.com/openclaw/openclaw/pull/230689) test: let the publication restart test reach its local GitHub stand-in
- [#230662](https://github.com/openclaw/openclaw/pull/230662) refactor(nvidia): own degraded service classification in the bundled provider
- [#230693](https://github.com/openclaw/openclaw/pull/230693) test: wait for the chat run before flushing send timing
- [#230674](https://github.com/openclaw/openclaw/pull/230674) fix(exec): stop unexpected approval prompts for unattended commands and quoted text
- [#230648](https://github.com/openclaw/openclaw/pull/230648) fix: keep the quote when a recalled /stop restores a Web Chat draft
- [#230597](https://github.com/openclaw/openclaw/pull/230597) fix: get verified results from the session event benchmark again
- [#229113](https://github.com/openclaw/openclaw/pull/229113) fix(ui): keep Check for updates beside its result
- [#228004](https://github.com/openclaw/openclaw/pull/228004) fix(ios): refresh Search page matches when a renamed automation stops matching
- [#230676](https://github.com/openclaw/openclaw/pull/230676) fix(test): restore Memory import restart coverage
- [#229191](https://github.com/openclaw/openclaw/pull/229191) fix: keep Copy clear of long commands in shared conversations
- [#230572](https://github.com/openclaw/openclaw/pull/230572) fix: send chat messages as soon as a model change is confirmed
- [#229115](https://github.com/openclaw/openclaw/pull/229115) fix: clear the Labs save error when Retry succeeds
- [#230673](https://github.com/openclaw/openclaw/pull/230673) fix: deliver the reply after Telegram rejects its early copy
- [#230489](https://github.com/openclaw/openclaw/pull/230489) fix: let Windows users run the command owner example from doctor
- [#230594](https://github.com/openclaw/openclaw/pull/230594) fix: keep the chat runtime when reselecting the active model or runtime
- [#230622](https://github.com/openclaw/openclaw/pull/230622) fix: let connected machines update when only agent databases change
- [#230509](https://github.com/openclaw/openclaw/pull/230509) improve(ui): keep Show more in the sidebar text-only
- [#230663](https://github.com/openclaw/openclaw/pull/230663) fix(process): make Ctrl+/ undo edits in Emacs and Bash
- [#230586](https://github.com/openclaw/openclaw/pull/230586) fix: let OpenClaw start when its data is on an NFS network drive
- [#229126](https://github.com/openclaw/openclaw/pull/229126) fix: show one consistent chat archive policy in Settings
- [#230644](https://github.com/openclaw/openclaw/pull/230644) fix: keep session lists and counts out of Systems
- [#229099](https://github.com/openclaw/openclaw/pull/229099) fix: distinguish log filenames in pending Raw settings changes
- [#230488](https://github.com/openclaw/openclaw/pull/230488) fix(cli): suggest where.exe instead of which in Windows version mismatch messages
- [#229187](https://github.com/openclaw/openclaw/pull/229187) fix: keep questions and keyboard selections in view
- [#230548](https://github.com/openclaw/openclaw/pull/230548) fix(channels): keep the selected profile in the headless setup retry command
- [#230660](https://github.com/openclaw/openclaw/pull/230660) fix: keep the finished answer when a one-shot run hits its time limit
- [#225907](https://github.com/openclaw/openclaw/pull/225907) fix: recognize CGNAT addresses as local model provider URLs
- [#230647](https://github.com/openclaw/openclaw/pull/230647) refactor(mcp): share HTTP loopback rules with gateway URL validation
- [#230599](https://github.com/openclaw/openclaw/pull/230599) fix: show opted-in history warnings alongside WebChat replies
- [#230517](https://github.com/openclaw/openclaw/pull/230517) fix(plugins): keep repair commands on the selected profile or container
- [#229136](https://github.com/openclaw/openclaw/pull/229136) fix: prevent invisible skill dialogs from blocking taps on phones
- [#230611](https://github.com/openclaw/openclaw/pull/230611) improve: show where opening a chat waits in traces
- [#230649](https://github.com/openclaw/openclaw/pull/230649) fix: let automated onboarding retry with the same custom API key
- [#230653](https://github.com/openclaw/openclaw/pull/230653) fix(test): measure sidebar alignment within one frame
- [#230636](https://github.com/openclaw/openclaw/pull/230636) test: let two permission and plugin tests pass on macOS
- [#229069](https://github.com/openclaw/openclaw/pull/229069) fix: bring the meeting source editor into view on Add and Edit
- [#229055](https://github.com/openclaw/openclaw/pull/229055) fix: show Template Add errors once in a toast
- [#230614](https://github.com/openclaw/openclaw/pull/230614) fix(ollama): keep image support when downloading Gemma 4 on a new server
- [#230637](https://github.com/openclaw/openclaw/pull/230637) fix(cli): open older session links that look like short IDs
- [#230638](https://github.com/openclaw/openclaw/pull/230638) fix(build): preserve npm lock pins with peer contexts
- [#230577](https://github.com/openclaw/openclaw/pull/230577) fix(reef): let friends send after one approval of a CLI request
- [#229157](https://github.com/openclaw/openclaw/pull/229157) fix: clear Devices load warnings when each list recovers
- [#230537](https://github.com/openclaw/openclaw/pull/230537) fix: let Doctor and backups find registered databases under former agent names
- [#229027](https://github.com/openclaw/openclaw/pull/229027) fix: show recent changes in Ask OpenClaw before model setup
- [#229075](https://github.com/openclaw/openclaw/pull/229075) fix: identify iPhone and iPad settings panels in the screen reader button list
- [#229074](https://github.com/openclaw/openclaw/pull/229074) fix: show the saved OpenClaw ID when opening Profile directly
- [#229983](https://github.com/openclaw/openclaw/pull/229983) fix(feishu): reconnect when incoming messages cannot be saved
- [#229186](https://github.com/openclaw/openclaw/pull/229186) fix: clear the automation destination when switching to or from a webhook
- [#229176](https://github.com/openclaw/openclaw/pull/229176) fix: uncover Knowledge date filters when leaving search suggestions
- [#229172](https://github.com/openclaw/openclaw/pull/229172) fix: keep watcher names visible on the approval page
- [#230623](https://github.com/openclaw/openclaw/pull/230623) fix(gateway): tell the sender when its queued message is dropped at restart
- [#229220](https://github.com/openclaw/openclaw/pull/229220) fix: keep pinning chats after deleting ones you had pinned
- [#229010](https://github.com/openclaw/openclaw/pull/229010) fix: keep long Usage filters removable on phones
- [#229185](https://github.com/openclaw/openclaw/pull/229185) fix: show the first results after paging through Knowledge
- [#229095](https://github.com/openclaw/openclaw/pull/229095) fix: retry older approval history without starting over
- [#229163](https://github.com/openclaw/openclaw/pull/229163) fix: keep dates from covering column headings in Knowledge Browse
- [#228005](https://github.com/openclaw/openclaw/pull/228005) fix(ios): reject unknown reminder list IDs before saving
- [#230569](https://github.com/openclaw/openclaw/pull/230569) perf(ui): re-project only changed sidebar rows
- [#230587](https://github.com/openclaw/openclaw/pull/230587) docs: clarify fixed hybrid search weights and MMR in the memory reference
- [#229068](https://github.com/openclaw/openclaw/pull/229068) fix: bring Add account into view in Profile settings
- [#230613](https://github.com/openclaw/openclaw/pull/230613) fix: run scheduled jobs when a local model is reachable only through a proxy

#### 🐛 New Issues
- [#230286](https://github.com/openclaw/openclaw/issues/230286) [Bug]: claude-cli "<model> requires usage credits" is classified as unknown, so the whole profile is cooled down instead of only that model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬5
- [#230432](https://github.com/openclaw/openclaw/issues/230432) [Bug]: Messages sent while the agent works (steer mode, Claude CLI backend) are stored but never shown in the macOS chat window `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬4
- [#230259](https://github.com/openclaw/openclaw/issues/230259) [Bug]: macOS: `openclaw uninstall --service --state --workspace` leaves the service log in ~/Library/Logs/openclaw, and the uninstall page does not mention that folder `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#230833](https://github.com/openclaw/openclaw/issues/230833) [Bug]: Memory session sync reads every transcript archive blob to list archive names (about 1.5 GB and 0.7-1.0 s per call with 6,000 archives) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#230817](https://github.com/openclaw/openclaw/issues/230817) [Bug]: Remote model catalog apply reloads external plugins once per agent on the main thread, about 230-390 MB heap per apply `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:other` 💬3
- [#230412](https://github.com/openclaw/openclaw/issues/230412) Doctor deletes the Codex thread link for a chat recovered from an unindexed transcript `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#230404](https://github.com/openclaw/openclaw/issues/230404) [Bug]: Standalone bounded-context notices bypass the compaction notification preference (observed on Telegram) `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬3
- [#230920](https://github.com/openclaw/openclaw/issues/230920) Blank --tz is silently ignored by cron edit/add instead of rejected `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#230783](https://github.com/openclaw/openclaw/issues/230783) [Bug]: channels remove disable path prompts on non-TTY and cancels with no runnable next step `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#230896](https://github.com/openclaw/openclaw/issues/230896) Knip flags unused model input exports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬2
- [#230893](https://github.com/openclaw/openclaw/issues/230893) Bun subprocess fixtures are reported as unused by the dependency audit `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#230871](https://github.com/openclaw/openclaw/issues/230871) [Bug]: Pre-tool commentary is re-sent as a final reply when a message is steered into the run `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#230828](https://github.com/openclaw/openclaw/issues/230828) [Bug]: directory and channels capabilities print a plugin install menu into --json output `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#230770](https://github.com/openclaw/openclaw/issues/230770) Bundled hook discovery fails in the standalone metadata fixture `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#230434](https://github.com/openclaw/openclaw/issues/230434) [Bug]: macOS app turns on a global keyboard shortcut (Quick Chat, Option-Space) without the user asking; global shortcuts must be opt-in `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#230765](https://github.com/openclaw/openclaw/issues/230765) [Feature]: Expose compaction as a sessions tool action, with a consent-gated peer request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#230458](https://github.com/openclaw/openclaw/issues/230458) [Bug]: Android "Send Alerts To" menu names unnamed subagent runs "Main thread", so the alert destination cannot be picked `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#230466](https://github.com/openclaw/openclaw/issues/230466) [Bug]: Control UI follow-up waits for a separate turn and offers manual Steer despite expected auto-steering `bug` `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#230626](https://github.com/openclaw/openclaw/issues/230626) [Bug]: amazon-bedrock drops OpenAI GPT redacted reasoning on replay, so the model loses its reasoning after every tool call `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#230265](https://github.com/openclaw/openclaw/issues/230265) [Bug]: When the Gateway service install fails at the end of `openclaw onboard --install-daemon`, the error scrolls past within seconds, the first-run chat erases it from the terminal, and onboarding exits 0 `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬2
- [#230496](https://github.com/openclaw/openclaw/issues/230496) Recover session access after an uncertain write without restarting a healthy Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#230946](https://github.com/openclaw/openclaw/issues/230946) [Bug]: SQLite plugin-state expiry cleanup scans the entire table even when the target namespace has no expired rows `clawsweeper:intake:bug` 💬1
- [#230932](https://github.com/openclaw/openclaw/issues/230932) Full-access Pi chats can't start ACP helpers `P2` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#230942](https://github.com/openclaw/openclaw/issues/230942) OpenClawKit draft restoration test races the initial load `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#230918](https://github.com/openclaw/openclaw/issues/230918) [Docs]: Recommended rescue Gateway setup can block in-app updates when both Gateways share one installation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230916](https://github.com/openclaw/openclaw/issues/230916) [Feature]: Show the profile's saved chat wallpaper in the iPhone and iPad app `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230919](https://github.com/openclaw/openclaw/issues/230919) [Bug]: A headless node that auto-updated keeps running the beta after `openclaw update --channel stable`, and turning node auto-update off does not bring it back to the installed version `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230915](https://github.com/openclaw/openclaw/issues/230915) [Bug]: `openclaw models auth paste-api-key --agent <new agent>` replaces the shared API key every agent uses, with no notice, while `models auth login --agent` saves a separate one; the docs say to "sign in from that agent" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230186](https://github.com/openclaw/openclaw/issues/230186) [Bug]: After `npx openclaw@latest` is run once on Node 20, it keeps failing on a supported Node ("private Darwin creation requires native descriptor ACL inspection") because the npx cache from the first run is reused `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#230873](https://github.com/openclaw/openclaw/issues/230873) [Bug]: Deleted quoted WhatsApp contact details remain in queued model input `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230543](https://github.com/openclaw/openclaw/issues/230543) Qwen Cloud in Add provider omits plan and region and checks Standard keys against Coding Plan `P1` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#230906](https://github.com/openclaw/openclaw/issues/230906) [Bug]: Local chat accepts /model with a provider that does not exist, then every message fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230892](https://github.com/openclaw/openclaw/issues/230892) Let plugin authors declare a website, privacy policy, and terms of service `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#230802](https://github.com/openclaw/openclaw/issues/230802) Chat image stays unavailable after a temporary thumbnail failure `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230889](https://github.com/openclaw/openclaw/issues/230889) Control UI tool output selection test can fail before the view loads `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230888](https://github.com/openclaw/openclaw/issues/230888) [Bug]: Control UI Appearance: accent color swatches don't wrap at narrow widths and overlap the label `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#230895](https://github.com/openclaw/openclaw/issues/230895) [Bug]: A second turn in the same agent closes the sandbox browser bridge of a running turn (ECONNREFUSED) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230874](https://github.com/openclaw/openclaw/issues/230874) SQLite WAL checkpoint test flakes when the runner is slow `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230880](https://github.com/openclaw/openclaw/issues/230880) [Bug]: migrate claude and migrate hermes silently skip skills with Chinese names `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230688](https://github.com/openclaw/openclaw/issues/230688) [Bug]: Queued image delivery skips reply_payload_sending, blocking generated images in Fluxer DMs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230864](https://github.com/openclaw/openclaw/issues/230864) [Bug]: Android chat keeps a "needs attention" model-refresh notice that cannot be cleared; Antigravity discovery fails on Windows (symlink EPERM) `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#230866](https://github.com/openclaw/openclaw/issues/230866) [Bug]: Finished work leaves the progress card showing an active step indefinitely; main sessions get no reminder to close it `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#230853](https://github.com/openclaw/openclaw/issues/230853) [Bug]: Node host drops its file log below a trusted writable ancestor: the logger-file thread does not get OPENCLAW_NODE_TRUSTED_WRITABLE_ANCESTORS `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230857](https://github.com/openclaw/openclaw/issues/230857) [Bug]: Doctor core-check repair hints drop the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230845](https://github.com/openclaw/openclaw/issues/230845) [Bug]: Speech personas using provider aliases produce no audio `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230859](https://github.com/openclaw/openclaw/issues/230859) [Bug]: Worker placement of a finished cron run stays active after its session entry is gone, and the Gateway logs "Worker disk-space check failed" every minute `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#230769](https://github.com/openclaw/openclaw/issues/230769) [Bug]: Knip flags the Zalo User QA proof and its fixture export as unused `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230850](https://github.com/openclaw/openclaw/issues/230850) [Bug]: First-run gateway status hard-fails when a state-dir ancestor is group-writable and owned by another user, and the suggested chmod is not actionable for that user `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#230851](https://github.com/openclaw/openclaw/issues/230851) [Bug]: policy check passes tools with a Chinese name that declare no risk or owner `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230854](https://github.com/openclaw/openclaw/issues/230854) Per-fallback timeout control for the model fallback chain — a hung fallback blocks the whole turn for the full global timeout `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230838](https://github.com/openclaw/openclaw/issues/230838) [Bug]: After a container OOM kill, the new node-host supervisor keeps the dead supervisor's worker launches as running, so sessions cannot be reclaimed `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230753](https://github.com/openclaw/openclaw/issues/230753) Signal, WhatsApp and Matrix send paired users new codes and lose DMs when approval reads fail `P1` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#230823](https://github.com/openclaw/openclaw/issues/230823) Accepted sessions_send steering is lost if the Gateway restarts before consumption `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230827](https://github.com/openclaw/openclaw/issues/230827) [Bug]: Doctor plugin-registry repair hints drop the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230815](https://github.com/openclaw/openclaw/issues/230815) iOS app shows an empty chat screen for seconds after a cold open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#230829](https://github.com/openclaw/openclaw/issues/230829) [Docs Bug]: plugin-update recovery remedies are refused while the Gateway runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230820](https://github.com/openclaw/openclaw/issues/230820) [Bug]: /agent with a typo switches the TUI to an agent that does not exist `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230492](https://github.com/openclaw/openclaw/issues/230492) Control UI renders parts of source and session link titles as equations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230818](https://github.com/openclaw/openclaw/issues/230818) [Bug]: path find leaves out Markdown sections with Chinese headings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230801](https://github.com/openclaw/openclaw/issues/230801) Some plugin update advice still fails or does not name the affected plugins `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230798](https://github.com/openclaw/openclaw/issues/230798) [Bug]: Control UI Chat startup JavaScript exceeds its budget after menu warmup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#230808](https://github.com/openclaw/openclaw/issues/230808) [Bug]: TUI prints earlier answers again after a message sent while the agent is still answering `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230805](https://github.com/openclaw/openclaw/issues/230805) [Bug]: a plugin installed right after onboarding or a Gateway restart is skipped by later updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230811](https://github.com/openclaw/openclaw/issues/230811) Sandbox file-to-directory sync throws raw EEXIST and skips recovery copy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230795](https://github.com/openclaw/openclaw/issues/230795) [Feature]: Stream Anthropic thinking titles with /reasoning stream on Opus 5.6 and Sonnet 5.6 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230539](https://github.com/openclaw/openclaw/issues/230539) Reef asks for another review when you resend an approved message `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230732](https://github.com/openclaw/openclaw/issues/230732) [Bug]: Node-only npm update preview promises a Gateway restart when there is no local Gateway `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230790](https://github.com/openclaw/openclaw/issues/230790) [Bug]: openclaw tui --session <name> fails with an internal error once a second agent exists `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230776](https://github.com/openclaw/openclaw/issues/230776) [Bug]: Doctor fixHint omits --profile in 14 check emitters not covered by the formatRecoveryCommand PR series `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230775](https://github.com/openclaw/openclaw/issues/230775) Some idle subagent chats never open, however often you reload `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230768](https://github.com/openclaw/openclaw/issues/230768) [Feature]: Configure failure alerts directly when creating an automation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230766](https://github.com/openclaw/openclaw/issues/230766) [Bug]: config get/set/unset rejects compaction.keepRecentTokens — "Invalid config path" (/token$/ sensitive-path false positive on the "keepRecentToken" prefix) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#230755](https://github.com/openclaw/openclaw/issues/230755) [Bug]: Gateway restart test pauses the wrong cold-storage selection `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230758](https://github.com/openclaw/openclaw/issues/230758) [Bug]: Talk never speaks the agent's answer when you talk while it is still working `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#230690](https://github.com/openclaw/openclaw/issues/230690) Control UI restores Home beside the selected chat on a portrait tablet `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230735](https://github.com/openclaw/openclaw/issues/230735) [Bug]: Control UI offers “Use new instructions” to admins who cannot authorize a Shared owner automation `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#230729](https://github.com/openclaw/openclaw/issues/230729) Nightly release validation stops on conflicting fs-safe versions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230550](https://github.com/openclaw/openclaw/issues/230550) Chat tries a fallback model after a plugin blocks the message `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230712](https://github.com/openclaw/openclaw/issues/230712) [Bug]: Resumed Claude CLI forks lose the end of a long parent request `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230194](https://github.com/openclaw/openclaw/issues/230194) A removed person's automations and activity summaries can still use their role `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230743](https://github.com/openclaw/openclaw/issues/230743) [Feature]: Tell the agent when an exec approval box is waiting on the user's screen `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230750](https://github.com/openclaw/openclaw/issues/230750) [Bug]: Automation 'run' and 'runs' refused in the chat session but allowed from the CLI `P2` `impact:ux-friction` `clawsweeper:bulk-filed` 💬1
- [#230748](https://github.com/openclaw/openclaw/issues/230748) [Feature]: Keep recurring automation wake-ups out of the visible chat history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230749](https://github.com/openclaw/openclaw/issues/230749) [Feature]: Let exec wait longer than 2 minutes, or 'wake me when this finishes / this file changes' `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230751](https://github.com/openclaw/openclaw/issues/230751) [Feature]: 'Couldn't deliver this file' should name the setting (mediaAccess.localRoots) or offer to allow the folder `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230746](https://github.com/openclaw/openclaw/issues/230746) [Feature]: Compaction that keeps the user's recent messages word for word, plus a hand-over note `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230747](https://github.com/openclaw/openclaw/issues/230747) [Feature]: sessions_search should skip automation/timer messages (or filter by who wrote it) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230741](https://github.com/openclaw/openclaw/issues/230741) [Feature]: Option to stop email addresses becoming mailto: links in chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230740](https://github.com/openclaw/openclaw/issues/230740) [Feature]: Wrap long lines in chat code blocks (or offer a wrap toggle) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230744](https://github.com/openclaw/openclaw/issues/230744) [Feature]: Fewer approval prompts for read-only shell commands `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230742](https://github.com/openclaw/openclaw/issues/230742) [Feature]: Make agent questions to the user stand out (pinned 'waiting for your answer') `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230745](https://github.com/openclaw/openclaw/issues/230745) [Feature]: Built-in deny list for commands that change macOS system settings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230738](https://github.com/openclaw/openclaw/issues/230738) [Feature]: Keep-working mode so the agent doesn't stop between steps of a long task list `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230739](https://github.com/openclaw/openclaw/issues/230739) [Feature]: Show a timestamp on every message in the macOS chat window `P3` `impact:ux-friction` 💬1
- [#230528](https://github.com/openclaw/openclaw/issues/230528) Chat menus and composer controls can show a loading state on first open `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230665](https://github.com/openclaw/openclaw/issues/230665) Queued replies can arrive in reverse order after a reconnect or retry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230705](https://github.com/openclaw/openclaw/issues/230705) [Bug]: Doctor repairs state on NFS but discards the pre-repair recovery copy `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230485](https://github.com/openclaw/openclaw/issues/230485) Local plugins silently lose subagent replies when Gateway roles are enabled `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230709](https://github.com/openclaw/openclaw/issues/230709) The chat inline output check intermittently misses the Latest button `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#230717](https://github.com/openclaw/openclaw/issues/230717) [Bug]: doctor workspace-alias repair hints omit the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230708](https://github.com/openclaw/openclaw/issues/230708) Cached chat reply attribution checks time out on busy runners `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#230710](https://github.com/openclaw/openclaw/issues/230710) [Bug]: doctor shell-completion repair hints omit the selected profile or container `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230701](https://github.com/openclaw/openclaw/issues/230701) [Bug]: policy check passes the main agent when --agent is a name like 客服 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230617](https://github.com/openclaw/openclaw/issues/230617) [Bug]: Codex harness posts the local compaction summary as a visible reply (custom Responses providers) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230696](https://github.com/openclaw/openclaw/issues/230696) [Bug]: backup git and backup sqlite use the main agent when --agent is a name like 客服 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230694](https://github.com/openclaw/openclaw/issues/230694) [Bug]: `claude-cli-replace` agentRuntime exits in ~1.3s with `write EPIPE` after updating to 2026.12.13 (reported as a 408 timeout, triggers model fallback) `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#230661](https://github.com/openclaw/openclaw/issues/230661) TUI sends a queued message when you return to a chat reset by another client `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230672](https://github.com/openclaw/openclaw/issues/230672) Control UI interaction timing E2E intermittently misses a successful send `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230472](https://github.com/openclaw/openclaw/issues/230472) exec: ask=off + askFallback=deny still registers a human approval when the allowlist plan fails for any reason other than shell expansion, or an argument starts with << `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230179](https://github.com/openclaw/openclaw/issues/230179) [Feature]: Lean Gateway: watch memory files without keeping a dedicated worker alive `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#230634](https://github.com/openclaw/openclaw/issues/230634) Web Chat loses the quote when a recalled /stop restores a reply draft `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230682](https://github.com/openclaw/openclaw/issues/230682) [Bug] doctor --post-upgrade goes green after its suggested registry refresh, even though an enabled linked plugin is still missing `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230681](https://github.com/openclaw/openclaw/issues/230681) Update failure: requested (2026.12.1) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#230571](https://github.com/openclaw/openclaw/issues/230571) Message stays on "Applying session settings" after a model change `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230583](https://github.com/openclaw/openclaw/issues/230583) [Bug]: Opening a chat from a hidden automation run moves it out of place in the sidebar `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230675](https://github.com/openclaw/openclaw/issues/230675) Control UI update test can time out after discarding a config draft `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230590](https://github.com/openclaw/openclaw/issues/230590) [Bug]: Reselecting the active chat runtime can clear the session’s choice `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230484](https://github.com/openclaw/openclaw/issues/230484) Control UI: Sidebar pagination displays status indicators for hidden chats `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230669](https://github.com/openclaw/openclaw/issues/230669) Update failure: managed-service-preflight (2026.9.5) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#230630](https://github.com/openclaw/openclaw/issues/230630) Ctrl+/ sent through process send-keys inserts a slash instead of undoing in Emacs and Bash `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230625](https://github.com/openclaw/openclaw/issues/230625) Control UI: Systems mixes device information with session lists and inconsistent counts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#230341](https://github.com/openclaw/openclaw/issues/230341) Update rollback leaves newly imported chats inaccessible even after a successful retry `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#230516](https://github.com/openclaw/openclaw/issues/230516) Plugin registry repair command refreshes the default profile when using --profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230618](https://github.com/openclaw/openclaw/issues/230618) [Feature]: Filter sessions by device in the Control UI `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230652](https://github.com/openclaw/openclaw/issues/230652) [Bug]: New Session device folder field is misaligned and partly covered `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#230658](https://github.com/openclaw/openclaw/issues/230658) One-shot setup --message suggests onboarding the default profile when using --profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230633](https://github.com/openclaw/openclaw/issues/230633) [Bug]: Retrying automated onboarding with the same custom API key saves an inactive duplicate `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230650](https://github.com/openclaw/openclaw/issues/230650) Doctor gateway-auth lint suggests generating a Gateway token in the default profile when using --profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230639](https://github.com/openclaw/openclaw/issues/230639) Doctor sandbox warning suggests disabling sandboxing in the default profile when using --profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230641](https://github.com/openclaw/openclaw/issues/230641) agents add surfaces a raw EEXIST instead of rejecting a --workspace that is a file `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230598](https://github.com/openclaw/openclaw/issues/230598) Classic onboarding drops image input when downloading gemma4 on a new Ollama host `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230646](https://github.com/openclaw/openclaw/issues/230646) `openHarnessToolLoopback` strips node-only `exec` from ACP MCP grant (`exec is outside the tools this run's grant allows`) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230632](https://github.com/openclaw/openclaw/issues/230632) npm lock check fails when pnpm peer annotations hide the pinned ACPX SDK version `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#230534](https://github.com/openclaw/openclaw/issues/230534) Reef asks for a second approval after a friend accepts a CLI request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230464](https://github.com/openclaw/openclaw/issues/230464) [Bug]: Doctor misses sessions and backup fails when a registered database is under an old agent name `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230629](https://github.com/openclaw/openclaw/issues/230629) [Bug]: path set writes fractional values under explicit YAML integer tags `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230627](https://github.com/openclaw/openclaw/issues/230627) gateway auth-token recovery hints drop --profile and generate a token in the default profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230557](https://github.com/openclaw/openclaw/issues/230557) [Docs Bug]: Missing hybrid search weights and MMR defaults in the memory configuration reference `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230568](https://github.com/openclaw/openclaw/issues/230568) Cron skips jobs when a local model server is reachable only through a proxy `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230296](https://github.com/openclaw/openclaw/issues/230296) [Bug]: An owner who writes in their chat while a silent scheduled job runs there never gets an answer `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#230486](https://github.com/openclaw/openclaw/issues/230486) Scheduled Control UI build exceeds its fixed CSS gzip limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#230050](https://github.com/openclaw/openclaw/issues/230050) [Bug]: Archiving a session archives spawned child sessions the UI treats as out of scope `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#230602](https://github.com/openclaw/openclaw/issues/230602) Mattermost history reads make an extra channel metadata request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230600](https://github.com/openclaw/openclaw/issues/230600) macOS app: "Media" in the chat + menu opens the same unfiltered file dialog as "File" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230049](https://github.com/openclaw/openclaw/issues/230049) [Bug]: After onboarding rejects an API key, the dashboard shows the provider as "Connected", says "No new sign-in is needed", and "Test access" blames a missing model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230578](https://github.com/openclaw/openclaw/issues/230578) Early gateway config recovery ignores PostgreSQL state engine selection and first accepted config writes omit health baselines `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230579](https://github.com/openclaw/openclaw/issues/230579) agents set-identity suggests adding the missing agent to the default profile when using --profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230559](https://github.com/openclaw/openclaw/issues/230559) Online counts subagents as separate conversations in the sidebar `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230507](https://github.com/openclaw/openclaw/issues/230507) CLI recovery hints drop the active profile during onboarding and plugin enablement `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230381](https://github.com/openclaw/openclaw/issues/230381) Steering a message into an active run shows a false "Model changed" notice `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230551](https://github.com/openclaw/openclaw/issues/230551) [Feature]: Control UI: reporting a rendering gap in the Windows desktop client. `enhancement` `P3` `impact:ux-friction` 💬1
- [#230538](https://github.com/openclaw/openclaw/issues/230538) [Bug]: Config reload fails when an agent is draining during agents.delete `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230544](https://github.com/openclaw/openclaw/issues/230544) [Bug]: Model menu shows 1M context for Claude chats limited or set to 200K `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230501](https://github.com/openclaw/openclaw/issues/230501) Update status silently ignores channel, tag and other update flags `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230530](https://github.com/openclaw/openclaw/issues/230530) [Docs Bug]: installer reference omits install.ps1 -NodeVersion `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230474](https://github.com/openclaw/openclaw/issues/230474) Gateway probe suggests checking the wrong profile and port when no Gateway answers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230490](https://github.com/openclaw/openclaw/issues/230490) Onboarding silently creates a local workspace when --import-from is empty, blocking migration retries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230520](https://github.com/openclaw/openclaw/issues/230520) [Feature]: Type to jump to an agent in the New Session menu `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#230511](https://github.com/openclaw/openclaw/issues/230511) [Bug]: Clicking Steer on a queued message shows no response while a command runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230510](https://github.com/openclaw/openclaw/issues/230510) Fresh SQLite backups copy and rescan the compacted database after verification `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230231](https://github.com/openclaw/openclaw/issues/230231) Bun 1.5.0 loads the wrong target for conditional plugin imports `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#230098](https://github.com/openclaw/openclaw/issues/230098) Workboard agent tools fail to load in sandboxed sessions on PostgreSQL: synchronous session read in tool factory hits "PostgreSQL connections must run in a worker" `P1` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#230417](https://github.com/openclaw/openclaw/issues/230417) Doctor silently targets the default session store when --session-sqlite-store is empty `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230498](https://github.com/openclaw/openclaw/issues/230498) Gateway cleanup misses two kinds of killed plugin install leftovers `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230441](https://github.com/openclaw/openclaw/issues/230441) Model fallback can appear as an assistant reply to an earlier question `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230454](https://github.com/openclaw/openclaw/issues/230454) [Bug]: Ask OpenClaw and direct Apps links overlap the macOS title bar `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#230442](https://github.com/openclaw/openclaw/issues/230442) [Bug]: Chat shows a message with images twice after reloading Claude CLI history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230433](https://github.com/openclaw/openclaw/issues/230433) Claude CLI subagent misses a stopped turn’s screenshot after an earlier completed reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230478](https://github.com/openclaw/openclaw/issues/230478) [Bug]: Independent sessions created by an agent open as children of the agent's chat `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#230368](https://github.com/openclaw/openclaw/issues/230368) Test & use rejects saved Claude and GPT-6.3 Astra sign-ins after copying model defaults `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230316](https://github.com/openclaw/openclaw/issues/230316) [Bug]: a plugin update cut off by a Gateway restart leaves hundreds of MB in ~/.openclaw/extensions for good `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#230152](https://github.com/openclaw/openclaw/issues/230152) TUI sends an earlier screenshot with the next message after a disconnect `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#230435](https://github.com/openclaw/openclaw/issues/230435) [Bug]: Context handoff shows the fallback reason only after chat history refreshes `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230471](https://github.com/openclaw/openclaw/issues/230471) [Feature]: ACP bridge: run terminal and file operations on the client host `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#230455](https://github.com/openclaw/openclaw/issues/230455) [Bug]: WebChat briefly shows the speech tag and spoken-only text before audio arrives `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#230479](https://github.com/openclaw/openclaw/issues/230479) Doctor state integrity repair hints target the default profile when checking a named profile `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#230064](https://github.com/openclaw/openclaw/issues/230064) [Bug]: macOS Desktop saves a custom background but shows neither the Appearance preview nor the chat background over Tailscale Serve `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1

#### 🔒 Closed Issues
- [#211218](https://github.com/openclaw/openclaw/issues/211218) [Bug]: GitHub publication fails after 2026.12.1 upgrade: missing verified_email_json column
- [#229992](https://github.com/openclaw/openclaw/issues/229992) [Bug]: Docker Desktop (macOS) bind mounts report fsType `fakeowner`, so the cross-VM rollback-journal policy is skipped: SIGBUS and a corrupt openclaw.sqlite on 2026.12.17
- [#199216](https://github.com/openclaw/openclaw/issues/199216) [Bug]: Bundled hooks silently not loaded when the installed package files are hard-linked (hooks check: 0, internal-hooks=skipped)
- [#229544](https://github.com/openclaw/openclaw/issues/229544) [Bug]: Windows update succeeds but retries EPERM on an old .collecting-* release without reporting it in the update result
- [#230286](https://github.com/openclaw/openclaw/issues/230286) [Bug]: claude-cli "<model> requires usage credits" is classified as unknown, so the whole profile is cooled down instead of only that model
- [#194547](https://github.com/openclaw/openclaw/issues/194547) [Bug]: Codex 2026.11.1 still rejects current-turn tool output above 64 KiB (fresh #164191 repro)
- [#209804](https://github.com/openclaw/openclaw/issues/209804) Utility completions always send thinking "off", so a utility model without an "off" level (openai/gpt-6-luna) is refused on every call
- [#229746](https://github.com/openclaw/openclaw/issues/229746) fix: handle rare cancel and sign-out cases in the remote-access Sign in again step
- [#230259](https://github.com/openclaw/openclaw/issues/230259) [Bug]: macOS: `openclaw uninstall --service --state --workspace` leaves the service log in ~/Library/Logs/openclaw, and the uninstall page does not mention that folder
- [#229546](https://github.com/openclaw/openclaw/issues/229546) [Docs Bug]: Clarify rich-label precedence for denied system-agent changes with not-applied status
- [#223585](https://github.com/openclaw/openclaw/issues/223585) Stop showing “Couldn’t finish this reply” when a silent background check is cancelled
- [#228885](https://github.com/openclaw/openclaw/issues/228885) [Bug]: memory-core spins on GET /api/tags after remote Ollama recovers, piling up TIME_WAIT sockets until reload
- [#210134](https://github.com/openclaw/openclaw/issues/210134) Backup JSON progress is logged at ERROR severity on successful runs
- [#223154](https://github.com/openclaw/openclaw/issues/223154) [Bug]: Mattermost private channel automation delivery uses archived channel session instead of active group session (2026.12.11)
- [#215158](https://github.com/openclaw/openclaw/issues/215158) [Bug]: Guided `openclaw onboard` installs and starts a LaunchAgent without asking unless the Quick start lane was chosen
- [#230412](https://github.com/openclaw/openclaw/issues/230412) Doctor deletes the Codex thread link for a chat recovered from an unindexed transcript
- [#222776](https://github.com/openclaw/openclaw/issues/222776) [Bug]: A turn can stop after saving a reply while the conversation index rebuilds
- [#208489](https://github.com/openclaw/openclaw/issues/208489) path resolve exits as if no key matched when the input file is missing
- [#191457](https://github.com/openclaw/openclaw/issues/191457) [Bug]: iMessage pairing-store read failure still looks like an empty allowlist
- [#224677](https://github.com/openclaw/openclaw/issues/224677) [Bug]: automation creation plan state is lost when the agent run restarts mid-turn, orphaning declared plans
- [#193534](https://github.com/openclaw/openclaw/issues/193534) config: get/set/unset cannot address a mixed-case agents.entries key by the id agents list shows
- [#230404](https://github.com/openclaw/openclaw/issues/230404) [Bug]: Standalone bounded-context notices bypass the compaction notification preference (observed on Telegram)
- [#230920](https://github.com/openclaw/openclaw/issues/230920) Blank --tz is silently ignored by cron edit/add instead of rejected
- [#222633](https://github.com/openclaw/openclaw/issues/222633) Stop loading unused panel data on every rapid Control UI chat switch
- [#230896](https://github.com/openclaw/openclaw/issues/230896) Knip flags unused model input exports
- [#214168](https://github.com/openclaw/openclaw/issues/214168) Wiki lint reports external Markdown links and images as missing vault pages
- [#230893](https://github.com/openclaw/openclaw/issues/230893) Bun subprocess fixtures are reported as unused by the dependency audit
- [#211316](https://github.com/openclaw/openclaw/issues/211316) cron tool description omits the script payload return contract, so a bare-string reminder fails and auto-disables
- [#214890](https://github.com/openclaw/openclaw/issues/214890) [Bug]: Codex runtime posts a failure notice when a turn sends a progress message and leaves a detached image_generate running
- [#225852](https://github.com/openclaw/openclaw/issues/225852) [Bug]: Control UI shows delivery-mirror and automation-result as the model of a reply
- [#230770](https://github.com/openclaw/openclaw/issues/230770) Bundled hook discovery fails in the standalone metadata fixture
- [#226767](https://github.com/openclaw/openclaw/issues/226767) [Bug]: A local turn claim whose run is gone blocks every later message to that session with ActiveTurnClaimError
- [#230458](https://github.com/openclaw/openclaw/issues/230458) [Bug]: Android "Send Alerts To" menu names unnamed subagent runs "Main thread", so the alert destination cannot be picked
- [#228233](https://github.com/openclaw/openclaw/issues/228233) [Bug]: iOS Search can drop a new page when the automation limit is full and the query is unchanged
- [#207956](https://github.com/openclaw/openclaw/issues/207956) [Bug]: web_fetch stalls on whitespace-heavy scraped markdown
- [#227312](https://github.com/openclaw/openclaw/issues/227312) [Bug]: iOS Search keeps a renamed automation and misses its replacement while the query stays unchanged
- [#202569](https://github.com/openclaw/openclaw/issues/202569) [Bug]: Terminal commands cannot open legacy session links whose keys resemble short IDs
- [#229496](https://github.com/openclaw/openclaw/issues/229496) [Bug]: Feishu monitor does not start a second client after forced close without a terminal callback
- [#227310](https://github.com/openclaw/openclaw/issues/227310) [Bug]: iOS `reminders.add` saves to the default list when an explicit list ID no longer exists
- [#230265](https://github.com/openclaw/openclaw/issues/230265) [Bug]: When the Gateway service install fails at the end of `openclaw onboard --install-daemon`, the error scrolls past within seconds, the first-run chat erases it from the terminal, and onboarding exits 0
- [#221454](https://github.com/openclaw/openclaw/issues/221454) [Bug]: A retained dependency cache blocks unrelated PR reviews after a device change
- [#229485](https://github.com/openclaw/openclaw/issues/229485) [Bug]: Download failure alert leaves Open in your browser in the actions menu
- [#223417](https://github.com/openclaw/openclaw/issues/223417) Control UI Chat release build exceeds its JavaScript budget
- [#229112](https://github.com/openclaw/openclaw/issues/229112) Codex runtime: record skill usage for native shell reads and skill inputs so Skill Workshop counters and cleanup match the OpenClaw runtime
- [#229375](https://github.com/openclaw/openclaw/issues/229375) [Feature]: Set the model, effort and speed together in iOS chat
- [#221784](https://github.com/openclaw/openclaw/issues/221784) [Bug]: Slack DM thread sessions ignore per-user channels.slack.dms.<userId>.historyLimit
- [#217142](https://github.com/openclaw/openclaw/issues/217142) Wiki metadata edits remove the indentation of the first code line
- [#230543](https://github.com/openclaw/openclaw/issues/230543) Qwen Cloud in Add provider omits plan and region and checks Standard keys against Coding Plan
- [#229357](https://github.com/openclaw/openclaw/issues/229357) Android: typing in the chat composer recomposes the entire chat screen on every keystroke
- [#230889](https://github.com/openclaw/openclaw/issues/230889) Control UI tool output selection test can fail before the view loads
- [#230874](https://github.com/openclaw/openclaw/issues/230874) SQLite WAL checkpoint test flakes when the runner is slow
- [#230688](https://github.com/openclaw/openclaw/issues/230688) [Bug]: Queued image delivery skips reply_payload_sending, blocking generated images in Fluxer DMs
- [#230845](https://github.com/openclaw/openclaw/issues/230845) [Bug]: Speech personas using provider aliases produce no audio
- [#230769](https://github.com/openclaw/openclaw/issues/230769) [Bug]: Knip flags the Zalo User QA proof and its fixture export as unused
- [#211638](https://github.com/openclaw/openclaw/issues/211638) Wiki pages cannot be found by ID after a YAML field beginning with three dashes
- [#216129](https://github.com/openclaw/openclaw/issues/216129) Automation triggers fail with a stale plugin-runtime error after the initiating turn ends
- [#226827](https://github.com/openclaw/openclaw/issues/226827) fix(ui): toggling Replace existing files on Import memory silently re-selects excluded collections
- [#222556](https://github.com/openclaw/openclaw/issues/222556) [Bug]: hooks disable with an agent display name can stop another workspace’s startup hook
- [#222527](https://github.com/openclaw/openclaw/issues/222527) [Bug]: Adding or editing an automation with a Chinese agent display name silently assigns it to main
- [#224050](https://github.com/openclaw/openclaw/issues/224050) Control UI: Usage token activity heatmap overlaps and clips month labels at range edges
- [#222524](https://github.com/openclaw/openclaw/issues/222524) [Bug]: Scheduled Git backups fail with ENOENT when the Gateway runs from a checkout without a global CLI
- [#223215](https://github.com/openclaw/openclaw/issues/223215) Control UI: Usage query key-prefix suggestions append a trailing space, breaking autocomplete and filter queries
- [#230492](https://github.com/openclaw/openclaw/issues/230492) Control UI renders parts of source and session link titles as equations
- [#229720](https://github.com/openclaw/openclaw/issues/229720) [Bug]: path set drops comments before indented Markdown frontmatter values
- [#230798](https://github.com/openclaw/openclaw/issues/230798) [Bug]: Control UI Chat startup JavaScript exceeds its budget after menu warmup
- [#230539](https://github.com/openclaw/openclaw/issues/230539) Reef asks for another review when you resend an approved message
- [#226135](https://github.com/openclaw/openclaw/issues/226135) Fall back to a compatible model when the active runtime refuses workspace-only access
- [#198551](https://github.com/openclaw/openclaw/issues/198551) [Bug]: `templates add` prints "Added agent" when the Add failed and was rolled back
- [#230755](https://github.com/openclaw/openclaw/issues/230755) [Bug]: Gateway restart test pauses the wrong cold-storage selection
- [#230729](https://github.com/openclaw/openclaw/issues/230729) Nightly release validation stops on conflicting fs-safe versions
- [#230550](https://github.com/openclaw/openclaw/issues/230550) Chat tries a fallback model after a plugin blocks the message
- [#230712](https://github.com/openclaw/openclaw/issues/230712) [Bug]: Resumed Claude CLI forks lose the end of a long parent request
- [#230750](https://github.com/openclaw/openclaw/issues/230750) [Bug]: Automation 'run' and 'runs' refused in the chat session but allowed from the CLI
- [#230739](https://github.com/openclaw/openclaw/issues/230739) [Feature]: Show a timestamp on every message in the macOS chat window
- [#230528](https://github.com/openclaw/openclaw/issues/230528) Chat menus and composer controls can show a loading state on first open
- [#230665](https://github.com/openclaw/openclaw/issues/230665) Queued replies can arrive in reverse order after a reconnect or retry
- [#230705](https://github.com/openclaw/openclaw/issues/230705) [Bug]: Doctor repairs state on NFS but discards the pre-repair recovery copy
- [#230485](https://github.com/openclaw/openclaw/issues/230485) Local plugins silently lose subagent replies when Gateway roles are enabled
- [#230709](https://github.com/openclaw/openclaw/issues/230709) The chat inline output check intermittently misses the Latest button
- [#230708](https://github.com/openclaw/openclaw/issues/230708) Cached chat reply attribution checks time out on busy runners
- [#230617](https://github.com/openclaw/openclaw/issues/230617) [Bug]: Codex harness posts the local compaction summary as a visible reply (custom Responses providers)
- [#223801](https://github.com/openclaw/openclaw/issues/223801) [Bug]: Requester settle wake always rejected for sandboxed Codex sessions with workspaceAccess none: "cwd override is not supported for sandboxed Codex app-server runs" (2026.12.11, 2026.12.12)
- [#230661](https://github.com/openclaw/openclaw/issues/230661) TUI sends a queued message when you return to a chat reset by another client
- [#230672](https://github.com/openclaw/openclaw/issues/230672) Control UI interaction timing E2E intermittently misses a successful send
- [#230472](https://github.com/openclaw/openclaw/issues/230472) exec: ask=off + askFallback=deny still registers a human approval when the allowlist plan fails for any reason other than shell expansion, or an argument starts with <<
- [#230634](https://github.com/openclaw/openclaw/issues/230634) Web Chat loses the quote when a recalled /stop restores a reply draft
- [#222064](https://github.com/openclaw/openclaw/issues/222064) Restore the session event benchmark’s delivery and payload checks
- [#230571](https://github.com/openclaw/openclaw/issues/230571) Message stays on "Applying session settings" after a model change
- [#230583](https://github.com/openclaw/openclaw/issues/230583) [Bug]: Opening a chat from a hidden automation run moves it out of place in the sidebar
- [#230590](https://github.com/openclaw/openclaw/issues/230590) [Bug]: Reselecting the active chat runtime can clear the session’s choice
- [#230484](https://github.com/openclaw/openclaw/issues/230484) Control UI: Sidebar pagination displays status indicators for hidden chats
- [#230630](https://github.com/openclaw/openclaw/issues/230630) Ctrl+/ sent through process send-keys inserts a slash instead of undoing in Emacs and Bash
- [#230625](https://github.com/openclaw/openclaw/issues/230625) Control UI: Systems mixes device information with session lists and inconsistent counts
- [#230516](https://github.com/openclaw/openclaw/issues/230516) Plugin registry repair command refreshes the default profile when using --profile
- [#230633](https://github.com/openclaw/openclaw/issues/230633) [Bug]: Retrying automated onboarding with the same custom API key saves an inactive duplicate
- [#230598](https://github.com/openclaw/openclaw/issues/230598) Classic onboarding drops image input when downloading gemma4 on a new Ollama host
- [#230632](https://github.com/openclaw/openclaw/issues/230632) npm lock check fails when pnpm peer annotations hide the pinned ACPX SDK version
- [#230534](https://github.com/openclaw/openclaw/issues/230534) Reef asks for a second approval after a friend accepts a CLI request
- [#230464](https://github.com/openclaw/openclaw/issues/230464) [Bug]: Doctor misses sessions and backup fails when a registered database is under an old agent name
- [#229190](https://github.com/openclaw/openclaw/issues/229190) [Bug]: Deleting a session leaves its sidebar pin, and dead pins eventually block new ones
- [#230557](https://github.com/openclaw/openclaw/issues/230557) [Docs Bug]: Missing hybrid search weights and MMR defaults in the memory configuration reference
- [#230568](https://github.com/openclaw/openclaw/issues/230568) Cron skips jobs when a local model server is reachable only through a proxy
- [#230296](https://github.com/openclaw/openclaw/issues/230296) [Bug]: An owner who writes in their chat while a silent scheduled job runs there never gets an answer
- [#230486](https://github.com/openclaw/openclaw/issues/230486) Scheduled Control UI build exceeds its fixed CSS gzip limit
- [#195550](https://github.com/openclaw/openclaw/issues/195550) Signal: inbound text styles are lost before the agent sees the message
- [#230050](https://github.com/openclaw/openclaw/issues/230050) [Bug]: Archiving a session archives spawned child sessions the UI treats as out of scope
- [#212043](https://github.com/openclaw/openclaw/issues/212043) [Bug]: setup.sh hangs forever at "Waiting for gateway health" on Ubuntu 25.10+ (uutils coreutils `timeout`)
- [#230049](https://github.com/openclaw/openclaw/issues/230049) [Bug]: After onboarding rejects an API key, the dashboard shows the provider as "Connected", says "No new sign-in is needed", and "Test access" blames a missing model
- [#226129](https://github.com/openclaw/openclaw/issues/226129) [Bug]: backup restore rejects PostgreSQL backups: agent database min_reader must be a safe integer
- [#230507](https://github.com/openclaw/openclaw/issues/230507) CLI recovery hints drop the active profile during onboarding and plugin enablement
- [#195538](https://github.com/openclaw/openclaw/issues/195538) Gateway client: a backward clock step keeps dead node connections open
- [#226655](https://github.com/openclaw/openclaw/issues/226655) [Bug]: Control UI personal instructions drops completed save receipt when switching agents
- [#230501](https://github.com/openclaw/openclaw/issues/230501) Update status silently ignores channel, tag and other update flags
- [#230474](https://github.com/openclaw/openclaw/issues/230474) Gateway probe suggests checking the wrong profile and port when no Gateway answers
- [#188534](https://github.com/openclaw/openclaw/issues/188534) [Bug]: Stale apiKey in agent models.json silently overrides newer auth profile; provider usage panel shows HTTP 401
- [#230490](https://github.com/openclaw/openclaw/issues/230490) Onboarding silently creates a local workspace when --import-from is empty, blocking migration retries
- [#221555](https://github.com/openclaw/openclaw/issues/221555) [Bug]: automations show can return the wrong job for the name printed by automations list
- [#230231](https://github.com/openclaw/openclaw/issues/230231) Bun 1.5.0 loads the wrong target for conditional plugin imports
- [#230098](https://github.com/openclaw/openclaw/issues/230098) Workboard agent tools fail to load in sandboxed sessions on PostgreSQL: synchronous session read in tool factory hits "PostgreSQL connections must run in a worker"
- [#230417](https://github.com/openclaw/openclaw/issues/230417) Doctor silently targets the default session store when --session-sqlite-store is empty
- [#230441](https://github.com/openclaw/openclaw/issues/230441) Model fallback can appear as an assistant reply to an earlier question
- [#230454](https://github.com/openclaw/openclaw/issues/230454) [Bug]: Ask OpenClaw and direct Apps links overlap the macOS title bar
- [#230442](https://github.com/openclaw/openclaw/issues/230442) [Bug]: Chat shows a message with images twice after reloading Claude CLI history
- [#230433](https://github.com/openclaw/openclaw/issues/230433) Claude CLI subagent misses a stopped turn’s screenshot after an earlier completed reply
- [#230368](https://github.com/openclaw/openclaw/issues/230368) Test & use rejects saved Claude and GPT-6.3 Astra sign-ins after copying model defaults
- [#230316](https://github.com/openclaw/openclaw/issues/230316) [Bug]: a plugin update cut off by a Gateway restart leaves hundreds of MB in ~/.openclaw/extensions for good
- [#230152](https://github.com/openclaw/openclaw/issues/230152) TUI sends an earlier screenshot with the next message after a disconnect
- [#230435](https://github.com/openclaw/openclaw/issues/230435) [Bug]: Context handoff shows the fallback reason only after chat history refreshes
- [#230455](https://github.com/openclaw/openclaw/issues/230455) [Bug]: WebChat briefly shows the speech tag and spoken-only text before audio arrives
- [#230064](https://github.com/openclaw/openclaw/issues/230064) [Bug]: macOS Desktop saves a custom background but shows neither the Appearance preview nor the chat background over Tailscale Serve

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 275,533 · **Open issues:** 58,224 · **Last push:** <1h ago

On December 22, 2026, the Hermes Agent team released canary version v1.0.8 (canary.20261222T064612Z), continuing to enhance the platform. While there were no merged pull requests in the last 24 hours, several new issues were raised, including a significant bug regarding session deletion causing JSONDecodeError on a corrupt terminal admission payload (#174801) and a complaint about group chat rooms becoming unusable as their history grows (#174944). Additionally, a noteworthy bug was reported related to the A2A external drain not properly fencing new task creation or SessionAuthority admission (#174953). The ongoing influx of issues indicates active community engagement and the need for further attention to stability and usability improvements.

#### 🚀 New Releases
- [canary.20261222T064612Z-v1.0.8](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8) Hermes Agent canary canary.20261222T064612Z-v1.0.8

#### 🐛 New Issues
- [#174953](https://github.com/NousResearch/hermes-agent/issues/174953) A2A external drain does not fence new task creation or SessionAuthority admission `type/bug` `comp/gateway` `P3` 💬4
- [#174801](https://github.com/NousResearch/hermes-agent/issues/174801) [Bug]: session deletion aborts with JSONDecodeError on a corrupt terminal admission payload `type/bug` `P2` `area/sessions` 💬3
- [#174959](https://github.com/NousResearch/hermes-agent/issues/174959) profile export can emit escaping symlinks that profile import rejects `type/bug` `comp/cli` `tool/skills` `P2` 💬2
- [#174942](https://github.com/NousResearch/hermes-agent/issues/174942) Group chat room `routing: lead` works but is undiscoverable from agent/docs; no headless way to set it `type/feature` `comp/gateway` `P3` 💬2
- [#174944](https://github.com/NousResearch/hermes-agent/issues/174944) [Bug]: Group Chat rooms become unusable as history grows - multi-minute turns, silent rounds, 1830s timeouts, UI freezes (Hermes Cloud 1.0.8) `type/perf` `comp/gateway` `P2` 💬2
- [#174736](https://github.com/NousResearch/hermes-agent/issues/174736) [Bug]: Desktop file preview destroys non-UTF-8 text on save `type/bug` `tool/file` `P2` `comp/desktop` 💬2
- [#174932](https://github.com/NousResearch/hermes-agent/issues/174932) perf(web): ChatSessionList 20s poll has no hidden-tab or in-flight guard; SessionsPage re-renders on every /api/status poll `type/perf` `P2` `comp/dashboard` `area/sessions` 💬2
- [#174848](https://github.com/NousResearch/hermes-agent/issues/174848) clarify answers don't clear turn_origin - remote-write guard blocks a merge the person already approved `type/bug` `comp/tools` `tool/terminal` `tool/delegate` 💬2
- [#174894](https://github.com/NousResearch/hermes-agent/issues/174894) [bug]: secondary profile plugin host cannot import dependencies — PluginHost._env() drops the PM runtime site-packages from the child PYTHONPATH (ModuleNotFoundError: ruamel → 502) `type/bug` `comp/cli` `P2` `area/profiles` 💬2
- [#174766](https://github.com/NousResearch/hermes-agent/issues/174766) [Bug]: Loss of project context after switching from standalone Daybreak Blue to GPT-6 Sol `type/bug` `comp/agent` `provider/openai` `P2` 💬1
- [#174960](https://github.com/NousResearch/hermes-agent/issues/174960) Kanban: a heartbeat from a reclaimed attempt extends the claim of the attempt that replaced it `type/bug` `comp/cli` `comp/tools` `comp/plugins` 💬1
- [#174941](https://github.com/NousResearch/hermes-agent/issues/174941) googlecalendar connector intermittently fails with POLICY_UNAVAILABLE despite active connection `type/bug` `comp/gateway` `comp/tools` `tool/mcp` 💬1
- [#174744](https://github.com/NousResearch/hermes-agent/issues/174744) [Bug]: WhatsApp poll vote in a LID-addressed DM carries a different sender id than typed messages, so a vote that arrives mid-turn clears the turn's sender `type/bug` `comp/gateway` `platform/whatsapp` `P2` 💬1
- [#174946](https://github.com/NousResearch/hermes-agent/issues/174946) [Bug]: No way to dismiss/delete stale composer image drafts — they pile up above the input `type/feature` `P3` `comp/desktop` `desktop/chat` 💬1
- [#174889](https://github.com/NousResearch/hermes-agent/issues/174889) [Feature]: doctor has no check for retired-session residue (loop:* rows, kanban notify subs, cron origins) that drives the 5s recovery loop `type/feature` `comp/cli` `P3` `area/sessions` 💬1
- [#174924](https://github.com/NousResearch/hermes-agent/issues/174924) [Bug]: Desktop chat scrolling triggers repeated 20-35 ms forced layouts (sticky prompt clip / timeline position) `type/perf` `P2` `comp/desktop` `desktop/chat` 💬1
- [#174911](https://github.com/NousResearch/hermes-agent/issues/174911) CLI: input line display desyncs while typing (stray spaces, missing characters); the buffer is fine `type/bug` `comp/cli` `P2` 💬1
- [#174635](https://github.com/NousResearch/hermes-agent/issues/174635) [Feature]: Desktop: make all keybind actions searchable in the Ctrl+K palette and show their shortcuts `type/feature` `P3` `comp/desktop` `desktop/shell` 💬1
- [#174910](https://github.com/NousResearch/hermes-agent/issues/174910) Desktop context meter drops a profile pin on a same-window model sibling `type/bug` `comp/agent` `area/config` `P2` 💬1
- [#174978](https://github.com/NousResearch/hermes-agent/issues/174978) [Feature]: Python SDK: a platform plugin cannot limit toolsets per chat `type/feature` `comp/gateway` `P2`
- [#174976](https://github.com/NousResearch/hermes-agent/issues/174976) [Feature]: More fonts in Appearance, aging people need Thai Looped font. `type/feature` `P3` `comp/desktop` `desktop/settings`
- [#174962](https://github.com/NousResearch/hermes-agent/issues/174962) [Bug]: Android Mobile shows opaque “posted a card” reference instead of plain ctx.post_card text `type/bug` `comp/gateway` `P2`
- [#174956](https://github.com/NousResearch/hermes-agent/issues/174956) [Feature]: Desktop preview rail refuses audio files as binary — no audio player in the side rail `type/feature` `P3` `comp/desktop` `desktop/files`
- [#174954](https://github.com/NousResearch/hermes-agent/issues/174954) Feature request: voter-guide approval prompts with YES / NO / Skip buttons `type/feature` `comp/tools` `tool/terminal` `platform/telegram`
- [#174933](https://github.com/NousResearch/hermes-agent/issues/174933) [Feature]: Desktop sidebar — pin projects so active lanes stay visible `type/feature` `P3` `comp/desktop` `desktop/sessions`
- [#174927](https://github.com/NousResearch/hermes-agent/issues/174927) [Bug]: Windows Desktop cannot connect to Linux over SSH even though the remote Hermes probe succeeds `type/bug` `backend/ssh` `P2` `comp/desktop`
- [#174926](https://github.com/NousResearch/hermes-agent/issues/174926) [Bug][Mobile iOS]: App shows signed-out state after resume although the session is still valid; relaunch restores it `type/bug` `area/auth` `P2` `area/sessions`

#### 🔒 Closed Issues
- [#151742](https://github.com/NousResearch/hermes-agent/issues/151742) Other attached clients never receive a submitted prompt's text live (only the assistant stream fans out)
- [#174946](https://github.com/NousResearch/hermes-agent/issues/174946) [Bug]: No way to dismiss/delete stale composer image drafts — they pile up above the input

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,366 · **Open issues:** 13,920 · **Last push:** <1h ago

On December 23, 2026, there were no new releases for vLLM, but significant progress was made with the merging of multiple pull requests. Among the noteworthy changes, PR #75248 introduced PR-tier GPU and CPU context parallel tests, while #74223 enabled encoder CUDA Graphs for PaddleOCR-VL, enhancing performance. Bug fixes were also prominent, including the resolution of an issue in Mistral5 that could cause hangs in FlashInfer (#76945) and a fix for the `support_torch_compile` positional argument check (#76273). A particularly concerning new issue was reported (#76798), highlighting a bug with LoRA targeting that incorrectly affected kv_a_proj_with_mqa during fused_qkv_a_proj operations. Overall, it was a day of substantial maintenance and optimization efforts within the vLLM framework.

#### ✅ Merged PRs
- [#75248](https://github.com/vllm-project/vllm/pull/75248) [CI][CP] Add PR-tier GPU and CPU context parallel tests
- [#76856](https://github.com/vllm-project/vllm/pull/76856) [Spec Decode] Densify small adaptive verification CUDA graphs
- [#74223](https://github.com/vllm-project/vllm/pull/74223) [MM][Perf] Enable encoder CUDA Graphs for PaddleOCR-VL
- [#76086](https://github.com/vllm-project/vllm/pull/76086) [Perf][Model] Optimize the Muse Glimmer 1.5 decoder and enable NVFP4 on MI355X
- [#76945](https://github.com/vllm-project/vllm/pull/76945) [Bugfix][Mistral5] Replace B300 MoE tactics that can hang in FlashInfer
- [#76631](https://github.com/vllm-project/vllm/pull/76631) [Perf][Mistral5] FlashInfer MoE tactics for Flash on B200
- [#69987](https://github.com/vllm-project/vllm/pull/69987) [6/6][CI/Build][Docker] Organize the CUDA Dockerfile into five phases and drop redundant ARGs/ENVs
- [#70040](https://github.com/vllm-project/vllm/pull/70040) [Bugfix][Spec Decode] Fix packed_modules_mapping for quantized draft models
- [#76225](https://github.com/vllm-project/vllm/pull/76225) [KV Offload] Share one stored KV event builder across tiers
- [#76273](https://github.com/vllm-project/vllm/pull/76273) [Bugfix] Remove `support_torch_compile`'s positional argument check
- [#76939](https://github.com/vllm-project/vllm/pull/76939) [Recipe] Ergo: add the RedHatAI/Ergo-NVFP4 checkpoint
- [#72793](https://github.com/vllm-project/vllm/pull/72793) [Model] Remove BailingMoeForCausalLM (Ling 1.x)
- [#76641](https://github.com/vllm-project/vllm/pull/76641) [Bugfix][Transformers backend] Give each image all of its crops
- [#74615](https://github.com/vllm-project/vllm/pull/74615) [Bugfix] Fall back to the default branch when the Hub cannot resolve a revision
- [#73807](https://github.com/vllm-project/vllm/pull/73807) [Bugfix][Transformers backend] Size the M-RoPE position buffer by the model's channel count
- [#74608](https://github.com/vllm-project/vllm/pull/74608) [Perf][Spec Decode] Price adaptive verification KV reads separately from tokens
- [#76950](https://github.com/vllm-project/vllm/pull/76950) [CI][Bugfix] Fix async KV load failure test after admission change
- [#76550](https://github.com/vllm-project/vllm/pull/76550) [Frontend] Make `vllm download-kernels` work without a GPU and document it
- [#69986](https://github.com/vllm-project/vllm/pull/69986) [5/6][-181M/717M per-commit pull][CI/Build][Docker] Split the CUDA test image into four COPY --link layers
- [#74430](https://github.com/vllm-project/vllm/pull/74430) [Bugfix][Distributed] Bound FlashInfer all-reduce rows per input width
- [#75724](https://github.com/vllm-project/vllm/pull/75724) [Bugfix][Core] Unify KV admission and reservation accounting
- [#65820](https://github.com/vllm-project/vllm/pull/65820) [Bugfix] Skip padding rows in dynamic per-tensor FP8 scale (#65734)
- [#75378](https://github.com/vllm-project/vllm/pull/75378) [Spec Decode] Allow draft_lm_head_quantization with an fp32 target head
- [#76091](https://github.com/vllm-project/vllm/pull/76091) [Perf][KV Offload] Overlap preemption spills with model execution
- [#73742](https://github.com/vllm-project/vllm/pull/73742) [Model] Add EKA-1 (EkaV1ForCausalLM) support
- [#71712](https://github.com/vllm-project/vllm/pull/71712) [Bugfix][Model Loader] Don't write CPU offloaded Engram/PLE shards to GPU in fastsafetensors
- [#75598](https://github.com/vllm-project/vllm/pull/75598) [CI][ROCm] Shard the MI355 multimodal PPL group three ways
- [#75281](https://github.com/vllm-project/vllm/pull/75281) [Bugfix][Transformers backend] Fix placeholder for string-content chat templates

#### 🐛 New Issues
- [#76798](https://github.com/vllm-project/vllm/issues/76798) [Bug]: LoRA targeting only q_a_proj also applies kv_a_proj_with_mqa in fused_qkv_a_proj 💬6
- [#76676](https://github.com/vllm-project/vllm/issues/76676) [Bug]: a literal `</think>` in tool-call arguments is deleted when a reasoning parser is on (Qwen3, Qwen3.5, GLM-4.7, …) `tool-calling` `qwen` `glm` 💬4
- [#76833](https://github.com/vllm-project/vllm/issues/76833) [Bug]: `auto` content format renders string system and assistant content as a Python list for templates that unpack parts only in user turns (Python frontend) 💬2
- [#76813](https://github.com/vllm-project/vllm/issues/76813) [Bug]: [Rust Frontend]: Streaming /v1/chat/completions emits duplicate usage chunks, with prompt_tokens_details missing on the first one `bug` `rust` 💬2
- [#76753](https://github.com/vllm-project/vllm/issues/76753) [Bug]: [CPU] rotary_embedding uses positions as an unchecked cache row `bug` 💬2
- [#76677](https://github.com/vllm-project/vllm/issues/76677) [Bug]: dots tool parser strips leading indentation and trailing newlines from string arguments `tool-calling` 💬2
- [#76743](https://github.com/vllm-project/vllm/issues/76743) [Bug]: [CPU] gumbel_sample_cpu expanded_idx_mapping unchecked `bug` 💬1
- [#76739](https://github.com/vllm-project/vllm/issues/76739) [Bug]: [CPU] fp8_scaled_mm_cpu zero block size `bug` 💬1
- [#76744](https://github.com/vllm-project/vllm/issues/76744) [Bug]: [CPU] convert_weight_packed_scale_zp divides by zero groups `bug` 💬1
- [#76749](https://github.com/vllm-project/vllm/issues/76749) [Bug]: [CPU] compressor kernels divide by zero compress_ratio `bug` 💬1
- [#76978](https://github.com/vllm-project/vllm/issues/76978) [Bug]: text-only Gemma3nForCausalLM silently drops the per-layer embeddings since v0.10.1 💬1
- [#76925](https://github.com/vllm-project/vllm/issues/76925) [Bug][Rust Frontend]: `"schema": true` in `response_format` shuts down the whole server `structured-output` `rust` 💬1
- [#76846](https://github.com/vllm-project/vllm/issues/76846) [Bug]: Avoid fully masked `_copy_runs_kernel` programs for mixed-length hybrid KV cache copies 💬1
- [#76954](https://github.com/vllm-project/vllm/issues/76954) [Tracking] Share one FlashInfer all-reduce workspace again once the pin has flashinfer#11202 `quantization` 💬1
- [#76972](https://github.com/vllm-project/vllm/issues/76972) [Bug][ROCm] MI300X online FP8 returns repeated hyphens on Qwen2.5-Coder-32B with graph capture enabled (v0.33.0) `rocm` `qwen` `quantization` 💬1
- [#76947](https://github.com/vllm-project/vllm/issues/76947) [Performance]: Mistral (Tekken) tokenizers always use the slow incremental detokenizer `mistral` 💬1
- [#76910](https://github.com/vllm-project/vllm/issues/76910) [Bug]: MooncakeConnectorWorker.unregister_kv_caches() during sleep does not drain _sender_executor transfers or gate incoming pulls 💬1
- [#76920](https://github.com/vllm-project/vllm/issues/76920) [Bug]: NVFP4 MoE layers on the FlashInfer CuTeDSL backend are never garbage-collected (views of scale parameters close an uncollectable cycle) `bug` `quantization` 💬1
- [#76868](https://github.com/vllm-project/vllm/issues/76868) [Bug][KV Offload]: `async_init` background pinning fails on CUDA with a large shared region (TP8), so CPU offloading never turns on 💬1
- [#76843](https://github.com/vllm-project/vllm/issues/76843) [Bug]: KV consumer role flips enable_mm_embeds and a zero-limit (embedding-only) video modality inflates the encoder budget 4096→76800 tokens, OOM in profile_run `quantization` 💬1
- [#76899](https://github.com/vllm-project/vllm/issues/76899) [Bug][Rust Frontend]: OLMo 3 Instruct is told it has functions when the request has no tools `tool-calling` `rust` 💬1
- [#76889](https://github.com/vllm-project/vllm/issues/76889) [Bug]: `HYV3ToolParser.extract_tool_calls_streaming()` corrupts 2nd `<tool_calls>` block function name and wipes its arguments (`"{}"`) `bug` `tool-calling` 💬1
- [#76888](https://github.com/vllm-project/vllm/issues/76888) [Bug]: `ApertusToolParser._extract_streaming()` passes `tool_calls=None` to `DeltaMessage` (raising `pydantic.ValidationError` and dropping text) and leaks partial `<|tools_suffix|>` fragments into `delta.content` `bug` `tool-calling` 💬1
- [#76869](https://github.com/vllm-project/vllm/issues/76869) [Bug]: Silent bf16 accuracy loss on RTX 5090 / RTX PRO 6000 with the pinned torch 2.14.0 (pytorch/pytorch#207005) 💬1
- [#76818](https://github.com/vllm-project/vllm/issues/76818) [Bug]: Rust frontend: a `<think>` token inside the answer or a tool call moves the rest of the output into `reasoning` `tool-calling` `rust` 💬1
- [#76821](https://github.com/vllm-project/vllm/issues/76821) [Bug]: Rust frontend: Gemma 4 tool call is lost when an empty object `{}` is followed by another argument `tool-calling` `rust` 💬1
- [#76831](https://github.com/vllm-project/vllm/issues/76831) [Bug]: Mistral-Small-4-119B-2603 with `--kv-cache-dtype fp8` on Hopper selects FLASHMLA and fails: `Only head_size_k == 576 is supported` `mistral` 💬1
- [#76822](https://github.com/vllm-project/vllm/issues/76822) [Bug]: granite / llama3_json tool parsers turn an argument `null` into the string `"null"`, and `"null"` into `null` `tool-calling` `llama` 💬1
- [#76783](https://github.com/vllm-project/vllm/issues/76783) [Bug]: [CPU] SHM P2P send/recv dereference an unbounded peer rank `bug` 💬1
- [#76793](https://github.com/vllm-project/vllm/issues/76793) [Tracking] [MoE] Ensure router weights are applied exactly once across MoE backends `rocm` `quantization` 💬1
- [#76719](https://github.com/vllm-project/vllm/issues/76719) [Bug]: vllm-rs render has fixed 32 mb request-body limit with no override 💬1
- [#76779](https://github.com/vllm-project/vllm/issues/76779) [Bug]: [CPU] cpu_gemm_wna16 output capacity unchecked `bug` 💬1
- [#76784](https://github.com/vllm-project/vllm/issues/76784) [Bug]: [CPU] shm_all_gather divides by zero on empty input `bug` 💬1
- [#76736](https://github.com/vllm-project/vllm/issues/76736) [Bug]: Hy4 tool parser returns HTTP 500 for /v1/responses with function tools `tool-calling` 💬1
- [#76722](https://github.com/vllm-project/vllm/issues/76722) [Bug]: [CPU] concat_and_cache_mla_cpu performs an out-of-bounds write with unvalidated slot_mapping `bug` 💬1
- [#76696](https://github.com/vllm-project/vllm/issues/76696) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬1
- [#76685](https://github.com/vllm-project/vllm/issues/76685) [Bug]: [CPU] cpu_gemm_wna16 SIGFPE when scales has zero groups `bug` 💬1
- [#77065](https://github.com/vllm-project/vllm/issues/77065) [Bug]: HF response templates rewrite key-like text inside JSON strings and drop tool calls
- [#77064](https://github.com/vllm-project/vllm/issues/77064) [Bug]: Rust Gemma 4 tool parser turns unsigned integers above i64::MAX into strings
- [#77005](https://github.com/vllm-project/vllm/issues/77005) [Feature]: Trace structured output grammar queue and compile time on llm_request spans `structured-output`
- [#77003](https://github.com/vllm-project/vllm/issues/77003) [Bug]: hermes tool parser drops a trailing `<` when streaming, so an answer of just `<` arrives empty `tool-calling`
- [#77002](https://github.com/vllm-project/vllm/issues/77002) [Bug]: olmo3 tool parser loses calls to tools with a hyphen in the name (`get-weather`), and streaming returns an empty message `tool-calling` `quantization`
- [#77057](https://github.com/vllm-project/vllm/issues/77057) [Bug]: [CPU] vLLM weight_packed_linear ignores the caller output capacity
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
- [#77046](https://github.com/vllm-project/vllm/issues/77046) [Bug]: [CPU] quantize_fp8e4m3_vec divides by zero channels
- [#77045](https://github.com/vllm-project/vllm/issues/77045) [Bug]: [CPU] quantize_fp8e4m3_vec divides by zero on an empty row batch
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
- [#76989](https://github.com/vllm-project/vllm/issues/76989) [Doc]: Add literature references for min_p in SamplingParams
- [#76982](https://github.com/vllm-project/vllm/issues/76982) [Bug]: MooncakePullConnector prefiller sleep does not drain remote KV read leases `bug`
- [#76959](https://github.com/vllm-project/vllm/issues/76959) [RFC] Serve-time constitution (--constitution): operator-pinned policy for open models
- [#76850](https://github.com/vllm-project/vllm/issues/76850) [Bug]: v0.35.0 fails at startup on SM120 ( RTX PRO 6000 Backwell, driver 580.173.02) with "PTX was compile with an unspported toolchain" in ViT flash-attn; v0.34.0 works `bug`
- [#76926](https://github.com/vllm-project/vllm/issues/76926) [Feature]: Separate structured output grammar queue and compile latency in Prometheus `structured-output`
- [#76922](https://github.com/vllm-project/vllm/issues/76922) [Bug]: `reload_weights(is_checkpoint_format=False)` leaves NVFP4 MoE activation global scales stale (quant methods are not rerun) `bug` `quantization`
- [#76918](https://github.com/vllm-project/vllm/issues/76918) [Feature][Platform] Allow Platform to control ParallelConfig.use_sequence_parallel_moe admission
- [#76902](https://github.com/vllm-project/vllm/issues/76902) [Bug][Rust Frontend]: text-only Qwen models fall back to the Python frontend when their path contains "vl", e.g. `/data/vllm/Qwen3-8B` `qwen` `rust`
- [#76890](https://github.com/vllm-project/vllm/issues/76890) [Bug]: KVTransferConfig.has_connector() misclassifies NixlConnector with transfer_mode="push" as NixlPullConnector
- [#76848](https://github.com/vllm-project/vllm/issues/76848) [RFC]: Sparse Vocabulary Projection and Sampling for Structured Outputs `structured-output` `RFC`
- [#76884](https://github.com/vllm-project/vllm/issues/76884) [Bug]: vllm bench serve applies the chat template twice for chat-based embedding backends
- [#76883](https://github.com/vllm-project/vllm/issues/76883) [Bug]: --fault-tolerance-config silently leaves fault tolerance disabled and /v1/fault_tolerance/* routes unregistered
- [#76878](https://github.com/vllm-project/vllm/issues/76878) [Bug]: OpenTelemetry propagate_trace_to_env() leaks traceparent on concurrent exit and untraced llm_request spans inherit ambient TRACEPARENT
- [#76857](https://github.com/vllm-project/vllm/issues/76857) [CI Failure]: (B200) Distributed Preload with Mooncake Store - test_weight_cache.py::test_engine_model_share_e2e[deepseek-v4.1] `ci-failure` `deepseek`
- [#76864](https://github.com/vllm-project/vllm/issues/76864) [Bug]: /health returns 500 on engine death for apps that skip init_app_state
- [#76834](https://github.com/vllm-project/vllm/issues/76834) [Feature]: Support per-expert weight-scale suffixes in ep_weight_filter.should_skip_weight `quantization`
- [#76809](https://github.com/vllm-project/vllm/issues/76809) [Feature]: Support native HTTP/2 cleartext (h2c) alongside HTTP/1.1 in vLLM API server `feature request`
- [#76738](https://github.com/vllm-project/vllm/issues/76738) [Bug]: [CPU] compute_slot_mapping zero block_size `bug`
- [#76762](https://github.com/vllm-project/vllm/issues/76762) [Bug]: [CPU] float8_linear_prepack_cpu divides by zero G `bug`
- [#76760](https://github.com/vllm-project/vllm/issues/76760) [Bug]: [CPU] inverse_gptj_rope_o_proj_cpu uses positions without a cache bound `bug`
- [#76701](https://github.com/vllm-project/vllm/issues/76701) [RFC]: Extensible token-level KV cache compression for Model Runner V2 `RFC` `quantization`
- [#76758](https://github.com/vllm-project/vllm/issues/76758) [Bug]: [CPU] fused_qnorm_rope_kv_insert_cpu uses positions without bounds `bug`
- [#76711](https://github.com/vllm-project/vllm/issues/76711) [Bug]: Engine-initiated abort or error on a pooling request crashes OutputProcessor with AssertionError `pooling`
- [#76714](https://github.com/vllm-project/vllm/issues/76714) [Bug]: Sender multimodal cache is not invalidated when pre-submission validation or admission control rejects a rendered request `multi-modality`
- [#76756](https://github.com/vllm-project/vllm/issues/76756) [Bug]: [CPU] rotary_embedding uses positions as an unchecked cache row `bug`
- [#76730](https://github.com/vllm-project/vllm/issues/76730) [Feature]: Could /health_generate submit a one-token request through AsyncLLM and reuse DP wave coordination?
- [#76763](https://github.com/vllm-project/vllm/issues/76763) [Bug]: Isaac patch limit overrides can leave the encoder cache too small for a single image
- [#76785](https://github.com/vllm-project/vllm/issues/76785) [Performance]: Avoid repeated regex compilation and json.loads() in xLAMToolParser streaming `tool-calling`
- [#76755](https://github.com/vllm-project/vllm/issues/76755) [RFC]: Opt-in Exact Screened Greedy LM-Head Backend (CertINT4) for Large-Vocabulary Models (V >= 150K) `quantization`
- [#76781](https://github.com/vllm-project/vllm/issues/76781) [Bug]: [CPU] shm_all_gather divides by zero on empty input `bug`
- [#76778](https://github.com/vllm-project/vllm/issues/76778) [Bug]: [CPU] fused_experts_cpu output capacity unchecked `bug`
- [#76777](https://github.com/vllm-project/vllm/issues/76777) [Bug]: [CPU] cpu_fused_moe output capacity unchecked `bug`
- [#76776](https://github.com/vllm-project/vllm/issues/76776) [Bug]: [CPU] extend_attention_cpu output capacity unchecked `bug`
- [#76774](https://github.com/vllm-project/vllm/issues/76774) [Bug]: [CPU] decode_attention_cpu output capacity unchecked `bug`
- [#76773](https://github.com/vllm-project/vllm/issues/76773) [Bug]: [CPU] dynamic_scaled_int8_quant output capacity unchecked `bug`
- [#76772](https://github.com/vllm-project/vllm/issues/76772) [Bug]: [CPU] static_scaled_int8_quant output capacity unchecked `bug`
- [#76771](https://github.com/vllm-project/vllm/issues/76771) [Bug]: [CPU] bmm_cpu output third dimension unchecked `bug`
- [#76769](https://github.com/vllm-project/vllm/issues/76769) [Bug]: [CPU] vLLM CPU activation output-capacity family `bug`
- [#76761](https://github.com/vllm-project/vllm/issues/76761) [Bug]: [CPU] float8_linear_prepack_cpu divides by zero K `bug`
- [#76759](https://github.com/vllm-project/vllm/issues/76759) [Bug]: [CPU] compressor kernels use positions without a cache bound `bug`
- [#76752](https://github.com/vllm-project/vllm/issues/76752) [Bug]: [CPU] topk_transform_512_cpu reads page_tables without a width check `bug`
- [#76751](https://github.com/vllm-project/vllm/issues/76751) [Bug]: [CPU] compressor kv_slot_mapping writes the KV cache without bounds `bug`
- [#76750](https://github.com/vllm-project/vllm/issues/76750) [Bug]: [CPU] compressor gather_slots read state_cache without bounds `bug`
- [#76748](https://github.com/vllm-project/vllm/issues/76748) [Bug]: [CPU] fp8_paged_mqa_logits_cpu page_table entries unchecked `bug`
- [#76747](https://github.com/vllm-project/vllm/issues/76747) [Bug]: [CPU] fused_sigmoid_gating_delta_rule_update_cpu state index unchecked `bug`
- [#76746](https://github.com/vllm-project/vllm/issues/76746) [Bug]: [CPU] chunk_gated_delta_rule_cpu initial_state_indices unchecked `bug`
- [#76745](https://github.com/vllm-project/vllm/issues/76745) [Bug]: [CPU] selective_state_update_cpu state_batch_indices unchecked `bug`
- [#76742](https://github.com/vllm-project/vllm/issues/76742) [Bug]: [CPU] apply_logit_bias_cpu expanded_idx_mapping unchecked `bug`
- [#76741](https://github.com/vllm-project/vllm/issues/76741) [Bug]: [CPU] save_partial_states_cpu slot_mapping unchecked `bug`
- [#76740](https://github.com/vllm-project/vllm/issues/76740) [Bug]: [CPU] fused_qnorm_rope_kv_insert_cpu slot_mapping unchecked `bug`
- [#76734](https://github.com/vllm-project/vllm/issues/76734) [Bug]: Negative-offset OOB global read before kv_cache in Kimi-K3 _causal_block_merge and _dcp_causal_block_merge on padded CUDA graphs `kimi`
- [#76725](https://github.com/vllm-project/vllm/issues/76725) [Bug]: canonical_mapping and spec_certifiable ignore custom num_head_slots / state_content_bytes (nvfp4 startup crash & split-K/V miscertification) `bug`
- [#76724](https://github.com/vllm-project/vllm/issues/76724) [Bug]: [CPU] mla_decode_kvcache reads kv_cache with unvalidated block_tables values `bug`
- [#76703](https://github.com/vllm-project/vllm/issues/76703) [Feature]: [KV Connector] Support HMA models (e.g., Gemma 4) in heterogeneous GPU-CPU P/D disaggregation `feature request` `kv-connector`
- [#76709](https://github.com/vllm-project/vllm/issues/76709) [Bug]: MooncakeStoreConnector pins HiSparse host block IDs in the GPU block pool
- [#76706](https://github.com/vllm-project/vllm/issues/76706) [Compilation] Forward constructor `prefix` to `TorchCompileWithNoGuardsWrapper.__init__` for non-encoder `@support_torch_compile` modules `feature request`
- [#76671](https://github.com/vllm-project/vllm/issues/76671) [Performance]: gRPC frontend parses the whole data URI in validate_media_uri
- [#76698](https://github.com/vllm-project/vllm/issues/76698) [Bug]: FT recovery evicts HiSparse host block IDs from the GPU block pool
- [#76683](https://github.com/vllm-project/vllm/issues/76683) [Bugfix][Frontend] Responses accepts required/named/auto tool choices without a tool parser `tool-calling`
- [#76643](https://github.com/vllm-project/vllm/issues/76643) Experimental ParsableContext silently accepts non-Harmony streaming Responses requests `tool-calling` `gpt-oss`
- [#76645](https://github.com/vllm-project/vllm/issues/76645) CacheConfig.compile_factors ignores enable_prefix_caching although compiled forwards branch on it
- [#76644](https://github.com/vllm-project/vllm/issues/76644) MultiConnector finished_sending completions are delivered to the wrong sub-connector

#### 🔒 Closed Issues
- [#72892](https://github.com/vllm-project/vllm/issues/72892) [Feature]: Support EKA-1 (EkaV1ForCausalLM)
- [#55986](https://github.com/vllm-project/vllm/issues/55986) [RFC] Multi-channel target audio ignores channel_reduction in normalize_audio
- [#53116](https://github.com/vllm-project/vllm/issues/53116) [Bug]: draft model quant config never receives packed_modules_mapping — fused projections are built unquantized
- [#54596](https://github.com/vllm-project/vllm/issues/54596) [Bug]: XPU sets `use_static_cuda_launcher`, but Inductor reads `use_static_triton_launcher`
- [#69776](https://github.com/vllm-project/vllm/issues/69776) [Feature]: [KV Connector] Support for heterogeneous GPU-CPU Prefill-Decode disaggregation
- [#60202](https://github.com/vllm-project/vllm/issues/60202) [Bug]: support_torch_compile's positional type check is off by one: each argument is checked against the previous parameter's annotation
- [#65734](https://github.com/vllm-project/vllm/issues/65734) [Bug][ROCm]: Dense attention output allocated with torch.empty — CUDA-graph padding rows poison the dynamic per-tensor FP8 activation scale (garbage under concurrency)
- [#75708](https://github.com/vllm-project/vllm/issues/75708) [Bug]: Ergo: with tools, the grammar masks a second <ctrl2>, so a model that keeps reasoning after closing its block loops until max_tokens
- [#76753](https://github.com/vllm-project/vllm/issues/76753) [Bug]: [CPU] rotary_embedding uses positions as an unchecked cache row
- [#76784](https://github.com/vllm-project/vllm/issues/76784) [Bug]: [CPU] shm_all_gather divides by zero on empty input
- [#61561](https://github.com/vllm-project/vllm/issues/61561) [Bug]: `--shutdown-timeout` never drains in-flight requests when `--api-server-count > 1`: the launcher stops the API servers before the engines, so every in-flight request fails with EngineDeadError and the engines then drain for nobody
- [#76722](https://github.com/vllm-project/vllm/issues/76722) [Bug]: [CPU] concat_and_cache_mla_cpu performs an out-of-bounds write with unvalidated slot_mapping
- [#74900](https://github.com/vllm-project/vllm/issues/74900) [Bug]: Qwen3.5 classification and embedding checkpoints fail to load (architecture resolution and weight mapping)
- [#76850](https://github.com/vllm-project/vllm/issues/76850) [Bug]: v0.35.0 fails at startup on SM120 ( RTX PRO 6000 Backwell, driver 580.173.02) with "PTX was compile with an unspported toolchain" in ViT flash-attn; v0.34.0 works
- [#76857](https://github.com/vllm-project/vllm/issues/76857) [CI Failure]: (B200) Distributed Preload with Mooncake Store - test_weight_cache.py::test_engine_model_share_e2e[deepseek-v4.1]
- [#55381](https://github.com/vllm-project/vllm/issues/55381) [Bug]: Scheduler batch defaults silently fall back to smallest-GPU values inside MIG containers (NVML permission error swallowed), costing 28-53% throughput on H200 2g.35gb
- [#70100](https://github.com/vllm-project/vllm/issues/70100) [Bug]: Muse Spark rejects attention-only LoRA for its packed QKV and output gate

### SGLang (`sgl-project/sglang`)

**Stars:** 40,118 · **Open issues:** 9,612 · **Last push:** <1h ago

On December 23, 2026, SGLang released version 1.0.1, highlighting significant contributions from 485 contributors and introducing three new models: Qwen4-35B-A3B, Mistral-Large-4, and Inkling-2-Small. Key merged features included enhancements to MoE support for NVIDIA hardware, optimizations for checkpoint readers, and improvements in performance with the addition of custom mem pooling options. Fixes were also made, such as addressing issues with empty batches and pointer alignment in sgl_kernel. Notably, a new bug report (#60578) raised concerns about the regex and EBNF output truncating unexpectedly, pointing to potential challenges in stream parsing.

#### 🚀 New Releases
- [v1.0.1](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) v1.0.1

#### ✅ Merged PRs
- [#57040](https://github.com/sgl-project/sglang/pull/57040) [Fix] sgl_kernel: Guard empty batches and 16-byte pointer alignment
- [#54706](https://github.com/sgl-project/sglang/pull/54706) [Feat] kv-events: Add an optional snapshot endpoint to ZmqEventPublisher
- [#58392](https://github.com/sgl-project/sglang/pull/58392) [CI] [Intel] xpu: Install the tracing extra and fix test_standard_dispatcher on XPU hosts
- [#59729](https://github.com/sgl-project/sglang/pull/59729) [Refactor] diffusion: Group checkpoint readers and weight discovery by responsibility
- [#60632](https://github.com/sgl-project/sglang/pull/60632) [Perf] [NVIDIA] gemm: Add tuned NVIDIA B300 SXM6 AC block-FP8 GEMM configs
- [#57991](https://github.com/sgl-project/sglang/pull/57991) [Feat] [NVIDIA] moe/hpc_ops: Support SM120 W8A8 and W4A8 MoE via HPC-Ops fuse_moe_mxfp8
- [#60608](https://github.com/sgl-project/sglang/pull/60608) [Perf] pooler: Use Triton segmented mean pooling on CUDA to avoid O(N*H) cumsum
- [#60640](https://github.com/sgl-project/sglang/pull/60640) [Perf] [NVIDIA] moe: Add tuned NVIDIA B300 SXM6 AC block-FP8 Triton 3.9.0 MoE configs
- [#60438](https://github.com/sgl-project/sglang/pull/60438) [Feat] [Intel] GLM-5.3-Flash: [6/N] Support arbitrary num_experts and optimize CPU MoE top-k kernels
- [#60096](https://github.com/sgl-project/sglang/pull/60096) [Feat] [Intel] GLM-5.3-Flash: [5/N] Support KDA prefill and optimize GDN/KDA on CPU
- [#57060](https://github.com/sgl-project/sglang/pull/57060) [Feat] [NPU] GLM-5.3-Flash: Add model support and route DSA attention path on Ascend
- [#54950](https://github.com/sgl-project/sglang/pull/54950) [Feat] [Intel] GLM-5.3-Flash: [3/N] Add silu_and_mul_clamp
- [#60646](https://github.com/sgl-project/sglang/pull/60646) [Feat] scheduler: Carry a per-rank extension word through the MLP-sync gather
- [#60659](https://github.com/sgl-project/sglang/pull/60659) [Fix] mem_cache: Fix post-capture MLA backed views and enable auto KV sizing in DeepSeek-V3 FP4 MTP test
- [#60666](https://github.com/sgl-project/sglang/pull/60666) [Test] tracing: Register Perfetto converter regressions in the CPU unit suite
- [#56838](https://github.com/sgl-project/sglang/pull/56838) [Perf] [AMD] carv2: Tune for gfx1250 partition pairs and make it the default there
- [#55365](https://github.com/sgl-project/sglang/pull/55365) [Fix] tracing: Handle partial OTEL requests and missing event attributes in Perfetto conversion
- [#56935](https://github.com/sgl-project/sglang/pull/56935) [Test] scheduler: Verify session turns preserve trace context
- [#47425](https://github.com/sgl-project/sglang/pull/47425) [Feat] observability: Support tracing only the first N decode steps per request
- [#38024](https://github.com/sgl-project/sglang/pull/38024) [Feat] PD: Make option for custom mem pool generic (backend agnostic)
- [#46539](https://github.com/sgl-project/sglang/pull/46539) [Feat] xpress: Add XPress speculative decoding
- [#58905](https://github.com/sgl-project/sglang/pull/58905) [CI] [AMD] nightly-disagg: Reap containers on the real Spur nodes, and only this job's
- [#60363](https://github.com/sgl-project/sglang/pull/60363) [Feat] logprob: Carry named prompt columns from input candidate selectors to meta_info
- [#58151](https://github.com/sgl-project/sglang/pull/58151) [Refactor] attention: Remove JIT top-k v1 and route CUDA sparse-attention top-k to v2

#### 🐛 New Issues
- [#60578](https://github.com/sgl-project/sglang/issues/60578) [Bug] Regex and EBNF output can end too early: xgrammar matches the EOS token as the literal text `<|im_end|>` 💬3
- [#60683](https://github.com/sgl-project/sglang/issues/60683) [Bug] [CPU] bmm_cpu does not check the output third dimension 💬2
- [#60671](https://github.com/sgl-project/sglang/issues/60671) [Bug] [CPU] fused_experts_cpu indexes the MoE histogram with unvalidated expert ids 💬1
- [#60680](https://github.com/sgl-project/sglang/issues/60680) [Bug] [CPU] store_cache_cpu writes into a zero-page KV cache 💬1
- [#60553](https://github.com/sgl-project/sglang/issues/60553) [Roadmap] KV Transfer Optimization in PD Disaggregation 💬1
- [#60673](https://github.com/sgl-project/sglang/issues/60673) [Feature][RFC] Declare capabilities for all SGLang attention backends and make FA3 hardware-agnostic 💬1
- [#60643](https://github.com/sgl-project/sglang/issues/60643) [Bug] deterministic: FP8 Triton GEMM from #55965 isn't batch-invariant on H100 / B200 (row tile changes with batch size) 💬1
- [#60569](https://github.com/sgl-project/sglang/issues/60569) [Bug] `BaseFormatDetector.parse_streaming_increment()` silently truncates pre-tool text before `bot_token` and permanently traps post-tool text when `_buffer` starts with `tool_call_separator` (`Qwen25Detector`, `TrinityDetector`) 💬1
- [#60423](https://github.com/sgl-project/sglang/issues/60423) [Bug] dots and xing4_0 tool-call parsers strip leading indentation and trailing newlines from string arguments 💬1
- [#60421](https://github.com/sgl-project/sglang/issues/60421) [Bug] MiMo tool-call parser HTML-unescapes argument values, so `&region=` in a URL becomes `®ion=` 💬1
- [#60422](https://github.com/sgl-project/sglang/issues/60422) [Bug] LFM2 tool-call parser returns an empty reply when a tool name has a hyphen 💬1
- [#60748](https://github.com/sgl-project/sglang/issues/60748) [Bug] [CPU] fused_qk_norm_rope_cpu indexes cos_sin_cache with unvalidated position_ids
- [#60747](https://github.com/sgl-project/sglang/issues/60747) [Bug] [CPU] fused_qk_gemma_rmsnorm_with_gate_cpu divides by head_dim before checking it
- [#60745](https://github.com/sgl-project/sglang/issues/60745) [Bug] [CPU] weight_packed_linear divides by zero when K=0
- [#60744](https://github.com/sgl-project/sglang/issues/60744) [Bug] [CPU] CPU activation ops divide by a zero-width last dimension before any guard
- [#60743](https://github.com/sgl-project/sglang/issues/60743) [Bug] [CPU] shm_allgather indexes result_shape with an unvalidated dim
- [#60742](https://github.com/sgl-project/sglang/issues/60742) [Bug] [CPU] FP8 MoE scale checks divide by zero block_size_N
- [#60741](https://github.com/sgl-project/sglang/issues/60741) [Bug] [CPU] qkv_proj_with_rope_fused_weight reads an empty cos/sin cache
- [#60740](https://github.com/sgl-project/sglang/issues/60740) [Bug] [CPU] qkv_proj_with_rope_fused_weight divides by zero on q_lora_rank=0
- [#60739](https://github.com/sgl-project/sglang/issues/60739) [Bug] [CPU] qkv_proj_with_rope reads an empty cos/sin cache
- [#60738](https://github.com/sgl-project/sglang/issues/60738) [Bug] [CPU] qkv_proj_with_rope divides by a zero FP8 block size
- [#60737](https://github.com/sgl-project/sglang/issues/60737) [Bug] [CPU] mxfp4_w4a8_scaled_mm_cpu divides by zero on a zero-width activation
- [#60736](https://github.com/sgl-project/sglang/issues/60736) [Bug] [CPU] mxfp4_scaled_mm_cpu divides by zero on a zero-width activation
- [#60735](https://github.com/sgl-project/sglang/issues/60735) [Bug] [CPU] multimodal_rotary_embedding reads an empty cos/sin cache
- [#60734](https://github.com/sgl-project/sglang/issues/60734) [Bug] [CPU] int8_scaled_mm_with_quant divides by zero on K=0
- [#60733](https://github.com/sgl-project/sglang/issues/60733) [Bug] [CPU] int8_scaled_mm(_with_quant) divides by zero on a zero-width activation
- [#60732](https://github.com/sgl-project/sglang/issues/60732) [Bug] [CPU] int4_scaled_mm_cpu divides K by zero weight-metadata groups
- [#60731](https://github.com/sgl-project/sglang/issues/60731) [Bug] [CPU] convert_weight_packed_scale_zp / int4 GEMM on int4_scaled_mm scales G=0
- [#60730](https://github.com/sgl-project/sglang/issues/60730) [Bug] [CPU] fused_sigmoid_gating_delta_rule_update_cpu divides by zero on zero heads
- [#60729](https://github.com/sgl-project/sglang/issues/60729) [Bug] [CPU] fused_linear_sigmoid_mul divides by zero on zero feature width
- [#60728](https://github.com/sgl-project/sglang/issues/60728) [Bug] [CPU] fused_input_proj_cpu divides by zero K
- [#60727](https://github.com/sgl-project/sglang/issues/60727) [Bug] [CPU] fused_experts_cpu divides by zero on FP8 block_size=0
- [#60726](https://github.com/sgl-project/sglang/issues/60726) [Bug] [CPU] fp8_scaled_mm_cpu divides by zero on a zero-width block-scaled activation
- [#60725](https://github.com/sgl-project/sglang/issues/60725) [Bug] [CPU] fp8_scaled_mm_cpu divides by a zero block_size without validation
- [#60724](https://github.com/sgl-project/sglang/issues/60724) [Bug] [CPU] flash_attn_varlen_func divides by zero on num_heads_kv=0
- [#60721](https://github.com/sgl-project/sglang/issues/60721) [Bug] [CPU] extend_attention_cpu divides by zero on num_heads_kv=0
- [#60710](https://github.com/sgl-project/sglang/issues/60710) [Bug] [CPU] fp8_per_tensor_scaled_mm_cpu divides by zero on a zero-width activation
- [#60709](https://github.com/sgl-project/sglang/issues/60709) [Bug] [CPU] convert_weight_packed_scale_zp divides by zero K
- [#60708](https://github.com/sgl-project/sglang/issues/60708) [Bug] [CPU] conv3d_embed_cpu divides by zero on zero input channels
- [#60707](https://github.com/sgl-project/sglang/issues/60707) [Bug] [CPU] chunk_gated_delta_rule_cpu divides by zero on zero heads
- [#60706](https://github.com/sgl-project/sglang/issues/60706) [Bug] [CPU] build_tree_kernel_efficient_cpu divides by zero topk
- [#60705](https://github.com/sgl-project/sglang/issues/60705) [Bug] [CPU] apply_rotary_emb reads an empty cos/sin cache
- [#60704](https://github.com/sgl-project/sglang/issues/60704) [Bug] [CPU] fused_experts_cpu divides by zero on zero-width K/N dimensions
- [#60686](https://github.com/sgl-project/sglang/issues/60686) [Bug] [CPU] int4_scaled_mm_cpu accepts an empty packed weight
- [#60685](https://github.com/sgl-project/sglang/issues/60685) [Bug] [CPU] shm_allgather_into_tensor ignores the output tensor capacity
- [#60684](https://github.com/sgl-project/sglang/issues/60684) [Bug] [CPU] decode/extend attention CPU wrappers do not validate output capacity
- [#60675](https://github.com/sgl-project/sglang/issues/60675) [Bug] [CPU] RoPE CPU entry points use unvalidated positions as cache rows
- [#60674](https://github.com/sgl-project/sglang/issues/60674) [Bug] [CPU] shm_alltoall writes into an output tensor without checking its capacity
- [#60672](https://github.com/sgl-project/sglang/issues/60672) [Bug] [CPU] fused_experts_cpu indexes the MoE histogram with unvalidated expert ids
- [#60668](https://github.com/sgl-project/sglang/issues/60668) [Bug] [CPU] store_cache_cpu writes outside the KV cache for out-of-range page indices
- [#60660](https://github.com/sgl-project/sglang/issues/60660) [Tracking] SGLang Performance Optimization on RTX PRO 6000 Blackwell (SM120)
- [#60605](https://github.com/sgl-project/sglang/issues/60605) [Bug] `/v1/completions` ignores the model's `generation_config.json` defaults (`--sampling-defaults model`)
- [#60598](https://github.com/sgl-project/sglang/issues/60598) [Bug] disaggregation: PD never checks that both sides agree on the DSA index-K preshuffle layout
- [#60595](https://github.com/sgl-project/sglang/issues/60595) [Bug] HermesDetector leaks literal </tool_call> closing tags into delta.content on parallel streaming tool calls
- [#60588](https://github.com/sgl-project/sglang/issues/60588) [Bug] Native MPS server startup fails on PyTorch 2.16 when creating streams with priority
- [#60581](https://github.com/sgl-project/sglang/issues/60581) [Bug] HiCache: a running `ignore_eos` request is aborted with "Out of memory even after retracting all other requests" while a finished request's KV is still being backed up to host
- [#60580](https://github.com/sgl-project/sglang/issues/60580) [Bug] /v1/responses and /v1/messages add `"strict": false` to every tool in the prompt, /v1/chat/completions doesn't
- [#60579](https://github.com/sgl-project/sglang/issues/60579) [Bug] `response_format: structural_tag` silently ignores schema keywords that `json_schema` rejects (uniqueItems, not, contains, …)
- [#60573](https://github.com/sgl-project/sglang/issues/60573) [Feature] Nemotron Decision: Reduce repeated state KV gathers in packed FA4 attention
- [#60570](https://github.com/sgl-project/sglang/issues/60570) [Bug] `SiluAndMul` and `GeluAndMul` unaligned-shape fallback in `activation.py` routes to `sgl_kernel`, which still crashes with `ValueError: The pointers must be multiple of 16 bytes.`
- [#60567](https://github.com/sgl-project/sglang/issues/60567) [Bug] xgrammar backend silently drops multi-branch allOf JSON Schemas, accepting any JSON
- [#60542](https://github.com/sgl-project/sglang/issues/60542) [Bug] `--config` YAML files cannot set `--flag/--no-flag` options (`BooleanOptionalAction`)
- [#60540](https://github.com/sgl-project/sglang/issues/60540) [RFC] api.v1: Optional runtime ownership fencing for external controllers
- [#60513](https://github.com/sgl-project/sglang/issues/60513) [Feature] benchmark: Report goodput misses by combination of violated SLOs
- [#60512](https://github.com/sgl-project/sglang/issues/60512) [Feature] Docs: Cloud GPU deployment guide for Runcrate
- [#60482](https://github.com/sgl-project/sglang/issues/60482) [Bug] Pythonic parser misses the entire tool call list when the first keyword has a space before =
- [#60466](https://github.com/sgl-project/sglang/issues/60466) [Bug] unpad_draft_extend_output / pad_draft_extend_query writes out-of-bounds on undersized CUDA-graph buffers and corrupts non-contiguous padded_q_buffer slices
- [#60456](https://github.com/sgl-project/sglang/issues/60456) [CI] test_inkling_checkpoint_indices fails on main: 'SimpleNamespace' object has no attribute 'topk'
- [#60452](https://github.com/sgl-project/sglang/issues/60452) [Feature] speculative: DICE, seed-aware EAGLE draft trees for sampled decoding
- [#60441](https://github.com/sgl-project/sglang/issues/60441) [Bug] Static worker discovery admits a warming Prefill as Plain
- [#60415](https://github.com/sgl-project/sglang/issues/60415) [Bug] sgl-router: Worker::inherit drops per-DP-rank in-flight guards and turn cursor on worker upsert
- [#60411](https://github.com/sgl-project/sglang/issues/60411) [Bug] DSA models crash in breakable prefill-graph capture under --enable-deterministic-inference (indexer metadata is None)
- [#60406](https://github.com/sgl-project/sglang/issues/60406) [Bug] PP=2 + MLA (flashinfer) hangs after serving on a single 8xH200 node; SGLANG_ENABLE_PP_OUTPUT_RECV_AFTER_FORWARD=1 does not prevent it (last stage output relay recv)

#### 🔒 Closed Issues
- [#37742](https://github.com/sgl-project/sglang/issues/37742) [SenseNova-U1] Feature & Performance Tracking
- [#35692](https://github.com/sgl-project/sglang/issues/35692) [Bug] Anthropic endpoint: tool_reference parts in tool_result break chat templates without deferred-reference support (HTTP 500)
- [#36010](https://github.com/sgl-project/sglang/issues/36010) [Bug] NVFP4 KV cache + speculative decoding: extend_prefix_lens_cpu is None in the dequant workspace path
- [#39348](https://github.com/sgl-project/sglang/issues/39348) [Feature] [NPU] Add topology-aware CPU and NUMA affinity for Ascend worker ranks
- [#43150](https://github.com/sgl-project/sglang/issues/43150) [Bug] Qwen3CoderDetector streaming emits unterminated JSON arguments when the model omits `</function>`
- [#33783](https://github.com/sgl-project/sglang/issues/33783) [Bug] pause_generation(mode="retract") does not fully release RadixCache KV
- [#46037](https://github.com/sgl-project/sglang/issues/46037) [Bug][function_call] GLM tool-call parsers turn JSON null into the string "None"/"null"
- [#56568](https://github.com/sgl-project/sglang/issues/56568) [Bug] [sgl_kernel] topk_sigmoid, moe_sum, sgl_per_token_quant_fp8, group-quant v1, *_and_mul: empty batch leaves a sticky launch error, and offset views fault later
- [#60671](https://github.com/sgl-project/sglang/issues/60671) [Bug] [CPU] fused_experts_cpu indexes the MoE histogram with unvalidated expert ids
- [#53331](https://github.com/sgl-project/sglang/issues/53331) Reduce temporary memory for mean-pooled embedding requests on CUDA
- [#46130](https://github.com/sgl-project/sglang/issues/46130) [RFC] diffusion: LTX-2 stage-1 distilled LoRA base restore is not exact
- [#46097](https://github.com/sgl-project/sglang/issues/46097) [Feature] Semantic Prompt Hints in HiCache TreeNode for Heterogeneous L3 Storage Tiering
- [#45929](https://github.com/sgl-project/sglang/issues/45929) --enable-lmcache with a disabled radix cache crashes the scheduler at first idle (0.5.22)
- [#46067](https://github.com/sgl-project/sglang/issues/46067) [Bug] sgl-model-gateway: accepted client sockets don't get TCP_NODELAY, adds ~40 ms to TTFT on some streaming requests
- [#45418](https://github.com/sgl-project/sglang/issues/45418) observability: use underscores instead of colons in sglang_* Prometheus metric names
- [#45510](https://github.com/sgl-project/sglang/issues/45510) [Bug] --max-queued-requests 0 with priority scheduling crashes the scheduler on an empty queue
- [#57521](https://github.com/sgl-project/sglang/issues/57521) [Bug] [InferHunt] Gemma4Detector.detect_and_parse silently truncates user prose (and drops subsequent tool calls) whenever literal `<|tool_call>` appears in text
- [#55819](https://github.com/sgl-project/sglang/issues/55819) [Bug] Deterministic inference isn't batch invariant for FP8 linear layers on SM89 (L4)
- [#56323](https://github.com/sgl-project/sglang/issues/56323) [Bug] GLM tool parsers (glm/glm45/glm47/flint/ling3) stream calls to undefined tools that non-streaming drops
- [#60456](https://github.com/sgl-project/sglang/issues/60456) [CI] test_inkling_checkpoint_indices fails on main: 'SimpleNamespace' object has no attribute 'topk'

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 140,287 · **Open issues:** 3,381 · **Last push:** 1h ago

On December 23, 2026, the llama.cpp repository released several new versions, including b13638 and b13637, which introduced significant improvements such as support for depth mix in ggml-cuda and a new matrix multiplication path for very small dimensions in Vulkan. The update also included optimizations for FP8 KV Flash Attention, enhancing performance on capable hardware. Among the merged pull requests, notable features like the ability to handle non-contiguous source data in CUDA's IM2COL and the inclusion of a density gate for enhancing performance on non-coopmat2 devices were implemented. However, a significant new issue was reported regarding the Qwen4 35B model's tensor loading performance on dual 7900 XTX GPUs, raising concerns about the computational efficiency of certain configurations.

#### 🚀 New Releases
- [b13638](https://github.com/ggml-org/llama.cpp/releases/tag/b13638) b13638
- [b13637](https://github.com/ggml-org/llama.cpp/releases/tag/b13637) b13637
- [b13636](https://github.com/ggml-org/llama.cpp/releases/tag/b13636) b13636
- [b13633](https://github.com/ggml-org/llama.cpp/releases/tag/b13633) b13633
- [b13630](https://github.com/ggml-org/llama.cpp/releases/tag/b13630) b13630
- [b13628](https://github.com/ggml-org/llama.cpp/releases/tag/b13628) b13628
- [b13627](https://github.com/ggml-org/llama.cpp/releases/tag/b13627) b13627
- [b13623](https://github.com/ggml-org/llama.cpp/releases/tag/b13623) b13623
- [b13614](https://github.com/ggml-org/llama.cpp/releases/tag/b13614) b13614
- [b13611](https://github.com/ggml-org/llama.cpp/releases/tag/b13611) b13611

#### ✅ Merged PRs
- [#35030](https://github.com/ggml-org/llama.cpp/pull/35030) opencl: add CPY f32 -> q8_0/q4_0 for the KV cache shift, and 32-bit row index math in kernel_fwht
- [#35535](https://github.com/ggml-org/llama.cpp/pull/35535) opencl : make build_program_from_source_ex internal and cache remaining ops
- [#35542](https://github.com/ggml-org/llama.cpp/pull/35542) opencl: support COL2IM_1D
- [#33149](https://github.com/ggml-org/llama.cpp/pull/33149) CUDA: optimize software UE4M3 and F8_E4M3 to fp32 decode on HIP
- [#35255](https://github.com/ggml-org/llama.cpp/pull/35255) inkling: use OUT_PROD for depth mix
- [#35102](https://github.com/ggml-org/llama.cpp/pull/35102) vulkan: add a mul_mat path for very small K
- [#35377](https://github.com/ggml-org/llama.cpp/pull/35377) vulkan: Add support for FP8 KV Flash Attention, including native fp8 matrix acceleration if supported
- [#35261](https://github.com/ggml-org/llama.cpp/pull/35261) gguf-hash : check for null gguf context on load failure
- [#35565](https://github.com/ggml-org/llama.cpp/pull/35565) llama-bench : fix UTF-8 path escaping in JSON output
- [#35083](https://github.com/ggml-org/llama.cpp/pull/35083) vulkan: optimize FA for Linux Intel B70
- [#34307](https://github.com/ggml-org/llama.cpp/pull/34307) CUDA: group MMVQ mat-vecs that share src1
- [#35559](https://github.com/ggml-org/llama.cpp/pull/35559) gguf-py : reject identical input and output files in gguf-new-metadata
- [#35556](https://github.com/ggml-org/llama.cpp/pull/35556) gguf-py : honor general.license in metadata overrides
- [#34711](https://github.com/ggml-org/llama.cpp/pull/34711) ui: keep Llama Chat's settings in ~/.config/llama/ui.json
- [#35133](https://github.com/ggml-org/llama.cpp/pull/35133) vendor : update cpp-httplib-0.72.0
- [#27332](https://github.com/ggml-org/llama.cpp/pull/27332) vulkan: use density gate for MUL_MAT_VEC_ID path
- [#35322](https://github.com/ggml-org/llama.cpp/pull/35322) HIP: batch small rows into staged upload chunks
- [#35194](https://github.com/ggml-org/llama.cpp/pull/35194) common : honor JSON schema in the Kimi K2 chat parser
- [#33394](https://github.com/ggml-org/llama.cpp/pull/33394) common : implement hint injection for tools
- [#35551](https://github.com/ggml-org/llama.cpp/pull/35551) gguf-py : handle trailing slashes in Hugging Face base model URLs
- [#35352](https://github.com/ggml-org/llama.cpp/pull/35352) docs: fix dead links in build, Android and ZenDNN docs
- [#35478](https://github.com/ggml-org/llama.cpp/pull/35478) convert : use one KV head for Falcon multi_query models
- [#35044](https://github.com/ggml-org/llama.cpp/pull/35044) vulkan: Fix coopmat1 FA test failures
- [#34419](https://github.com/ggml-org/llama.cpp/pull/34419) vulkan: faster get_rows for short rows
- [#35036](https://github.com/ggml-org/llama.cpp/pull/35036) vulkan: skip spirv-opt on the NVIDIA driver
- [#35448](https://github.com/ggml-org/llama.cpp/pull/35448) vulkan: keep views before their readers when placing an epilogue
- [#35202](https://github.com/ggml-org/llama.cpp/pull/35202) vulkan: add missing copy sync
- [#33780](https://github.com/ggml-org/llama.cpp/pull/33780) convert: fix GLM-4 eps and context length on HF-format checkpoints
- [#35471](https://github.com/ggml-org/llama.cpp/pull/35471) opencl: look for the Adreno kernel library next to the backend first
- [#35463](https://github.com/ggml-org/llama.cpp/pull/35463) opencl: sparse flash attention for the n_kv_max hint (qwen4exp)
- [#30185](https://github.com/ggml-org/llama.cpp/pull/30185) opencl: one program per kernel where the compiler cannot hold several (Adreno A6x)
- [#35469](https://github.com/ggml-org/llama.cpp/pull/35469) HIP/CUDA: allow non contiguous src0 in IM2COL
- [#35486](https://github.com/ggml-org/llama.cpp/pull/35486) ggml : rotate the meta compute views of buffers only used as sources
- [#35492](https://github.com/ggml-org/llama.cpp/pull/35492) models: nemotron-h: reject ssm group_count=0 (divide-by-zero on GGUF load)
- [#35189](https://github.com/ggml-org/llama.cpp/pull/35189) fit : measure DFlash draft contexts, keep the draft ubatch in --moe-cache-fit
- [#34787](https://github.com/ggml-org/llama.cpp/pull/34787) cuda : BF16 for the gated delta net decode fusions
- [#33545](https://github.com/ggml-org/llama.cpp/pull/33545) [Arm CPU] [ggml-cpu : Add SVE i8mm path for ggml_vec_dot_q8_0_q8_0
- [#35431](https://github.com/ggml-org/llama.cpp/pull/35431) CUDA: use mma data layout for dp4a MMQ
- [#34494](https://github.com/ggml-org/llama.cpp/pull/34494) vulkan : enable multi_add fusion without RTE fp16 support
- [#35489](https://github.com/ggml-org/llama.cpp/pull/35489) models: minimax-01: reject full_attention_interval=0 (divide-by-zero on GGUF load)
- [#35519](https://github.com/ggml-org/llama.cpp/pull/35519) llama : accept ACCEL devices for CPU layers in the fused op probe
- [#35499](https://github.com/ggml-org/llama.cpp/pull/35499) gguf-py : fix Hugging Face dataset URL parsing and generation
- [#35483](https://github.com/ggml-org/llama.cpp/pull/35483) convert : download sentencepiece and tiktoken files for --remote models
- [#34423](https://github.com/ggml-org/llama.cpp/pull/34423) vulkan: enable the Xe flash attention prefill path on Alchemist dGPUs
- [#34287](https://github.com/ggml-org/llama.cpp/pull/34287) metal : remove MetalKit framework from ggml-metal
- [#34386](https://github.com/ggml-org/llama.cpp/pull/34386) cuda : tile ssm_conv_state fusion along tokens for prompt batches
- [#35477](https://github.com/ggml-org/llama.cpp/pull/35477) opencl: correct pointer casts after byte offsets in argsort

#### 🐛 New Issues
- [#35533](https://github.com/ggml-org/llama.cpp/issues/35533) Misc. bug: Qwen4 35B A3B Q6_K_XL --split-mode tensor loads extremely slowly on dual 7900 XTX (ROCm) `bug-unconfirmed` 💬2
- [#35581](https://github.com/ggml-org/llama.cpp/issues/35581) Misc. bug: DFlash2 prefill is 12% slower on CUDA since #35226 if drafter is on another GPU `bug-unconfirmed` 💬1
- [#35582](https://github.com/ggml-org/llama.cpp/issues/35582) Eval bug: Garbled output and infinite slash loop on Qwen4-35B-A3B with Vulkan (on AMD RX 5700 XT / gfx1010) `bug-unconfirmed` 💬1
- [#35599](https://github.com/ggml-org/llama.cpp/issues/35599) CUDA crash in fattn-mma-f16.cuh (cudaFuncAttributeMaxDynamicSharedMemorySize) on Blackwell sm_120 with head_dim=256 at ctx=57344 `bug-unconfirmed` 💬1
- [#35541](https://github.com/ggml-org/llama.cpp/issues/35541) Misc. bug: [SYCL] SOFT_MAX returns wrong values for some row widths, for example 496 and 1000 💬1
- [#35509](https://github.com/ggml-org/llama.cpp/issues/35509) Misc. bug: mtmd: Unbounded memory allocation (~15.86 GB) and CPU hang on crafted 48-byte GIF in wuffs-image.c `bug-unconfirmed` 💬1
- [#35506](https://github.com/ggml-org/llama.cpp/issues/35506) Misc. bug: json_schema_to_grammar drops patternProperties and sibling required in allOf `bug-unconfirmed` 💬1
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
- [#35605](https://github.com/ggml-org/llama.cpp/issues/35605) JavaCPP full Java binding for llama.cpp v1.2.0 (CUDA GPU inference, examples & stress suite) — donated to bytedeco/llama.cpp-java
- [#35600](https://github.com/ggml-org/llama.cpp/issues/35600) Feature Request: allow prompt prefix sharing between slots for bounded SWA models
- [#35564](https://github.com/ggml-org/llama.cpp/issues/35564) Misc. bug: llama-bench corrupts UTF-8 model paths in JSON/JSONL output when char is signed `bug-unconfirmed`
- [#35576](https://github.com/ggml-org/llama.cpp/issues/35576) Misc. bug: llama-server: request with n > 1 fails all running requests when the KV cache is nearly full `bug-unconfirmed`
- [#35573](https://github.com/ggml-org/llama.cpp/issues/35573) Misc. bug: CUDA argmax returns -1 for a row of NaN
- [#35562](https://github.com/ggml-org/llama.cpp/issues/35562) CUDA: flash attention output shrinks with long context and large ubatch (half precision accumulator in fattn-mma-f16)
- [#35558](https://github.com/ggml-org/llama.cpp/issues/35558) Vulkan MoE cache direct I/O falls back to mmap on ZFS due to suspected staging-buffer alignment mismatch `bug-unconfirmed`
- [#35543](https://github.com/ggml-org/llama.cpp/issues/35543) Misc. bug: [OpenCL] Adreno 750 F16 x F32 MUL_MAT at K=260: expected=267 got=743424 `bug-unconfirmed`
- [#35546](https://github.com/ggml-org/llama.cpp/issues/35546) Eval bug: Hexagon F16 lowering rounds DFlash2 draft token ids `bug-unconfirmed`
- [#35537](https://github.com/ggml-org/llama.cpp/issues/35537) Misc. bug: [SYCL] several ops abort or return wrong values on non-contiguous inputs
- [#35526](https://github.com/ggml-org/llama.cpp/issues/35526) RFC: Single-process multi-GPU tensor parallel support (TP2) with DFlash speculative decoding
- [#35494](https://github.com/ggml-org/llama.cpp/issues/35494) nemotron_h: ssm.group_count=0 in GGUF causes divide-by-zero on model load
- [#35493](https://github.com/ggml-org/llama.cpp/issues/35493) minimax-01: full_attention_interval=0 in GGUF causes divide-by-zero on model load
- [#35510](https://github.com/ggml-org/llama.cpp/issues/35510) Misc. bug: mtmd: Unbounded memory allocation (~15.86 GB) and CPU hang on crafted 48-byte GIF in wuffs-image.c `bug-unconfirmed`
- [#35501](https://github.com/ggml-org/llama.cpp/issues/35501) Feature Request: Optional full-block draft geometry for DFlash2 verify prefixes less than block_size - 1 `enhancement`
- [#35500](https://github.com/ggml-org/llama.cpp/issues/35500) Misc. bug: ggml-hexagon: multi-row HVX matmul lost weight prefetch after `bug-unconfirmed`
- [#35497](https://github.com/ggml-org/llama.cpp/issues/35497) Misc. bug: cann: `GGML_UNARY_OP_GELU_QUICK` and `ggml_cann_geglu_quick` call `aclnnGeluV2(..., 0)` (exact erf GELU) instead of QuickGELU, causing up to 77.6% error `bug-unconfirmed`

#### 🔒 Closed Issues
- [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) Eval bug: HIP flash attention gives NaN/wrong values for head size 256 with GQA 8 on RDNA3 (ROCm 7.2.1 clang 22)
- [#35054](https://github.com/ggml-org/llama.cpp/issues/35054) Compile bug: compiling vulkan fails
- [#35175](https://github.com/ggml-org/llama.cpp/issues/35175) Eval bug: [regression] CUDA error "too many resources requested for launch" in fused RMSNorm->q8_1 kernel on sm_61 (Pascal), works in build 12991, broken in 13496
- [#31960](https://github.com/ggml-org/llama.cpp/issues/31960) Eval bug: OpenCL on Adreno X2 (Windows) generation 7x slower with driver 32.0.181.0, E17 compiler trips the E17 quirks
- [#31131](https://github.com/ggml-org/llama.cpp/issues/31131) Eval bug: mtmd: server crash: `GGML_ASSERT` when encoding large images (`--image-max-tokens` not respected)
- [#35067](https://github.com/ggml-org/llama.cpp/issues/35067) Eval bug: Vulkan coopmat1 FLASH_ATTN_EXT flip path gives wrong results (-FLT_MAX) for partial KV tiles since #33800
- [#31847](https://github.com/ggml-org/llama.cpp/issues/31847) Eval bug: llama-server hangs indefinitely when loading a ~19 GB model split across TWO RPC backends (single-backend loads work)
- [#31842](https://github.com/ggml-org/llama.cpp/issues/31842) Misc. bug: Redundant casts in ggml_vec_dot_bf16 cause precision loss and performance drop
- [#35452](https://github.com/ggml-org/llama.cpp/issues/35452) Misc. bug: Muse Glimmer 1.5 + draft-dflash2 (--split-mode tensor) crashes at ~10K prefill with ggml_new_object OOM and regresses acceptance on master (50283ac)
- [#35506](https://github.com/ggml-org/llama.cpp/issues/35506) Misc. bug: json_schema_to_grammar drops patternProperties and sibling required in allOf
- [#35029](https://github.com/ggml-org/llama.cpp/issues/35029) Eval bug: OpenCL aborts on context shift with a q8_0/q4_0 K cache (no CPY f32 -> q8_0/q4_0)
- [#35236](https://github.com/ggml-org/llama.cpp/issues/35236) gguf-hash : segfault on missing, empty, or malformed GGUF files
- [#35564](https://github.com/ggml-org/llama.cpp/issues/35564) Misc. bug: llama-bench corrupts UTF-8 model paths in JSON/JSONL output when char is signed
- [#35187](https://github.com/ggml-org/llama.cpp/issues/35187) Misc. bug: llama-server: response_format json_schema silently ignored for templates routed to the Kimi K2 handler
- [#33783](https://github.com/ggml-org/llama.cpp/issues/33783) Eval bug: Falcon-7B fine-tunes saved with transformers fail to convert (num_kv_heads is used for multi_query checkpoints)
- [#33592](https://github.com/ggml-org/llama.cpp/issues/33592) Eval bug: HF-format GLM-4 conversion (GlmForCausalLM) ignores rms_norm_eps and max_position_embeddings
- [#35494](https://github.com/ggml-org/llama.cpp/issues/35494) nemotron_h: ssm.group_count=0 in GGUF causes divide-by-zero on model load
- [#35493](https://github.com/ggml-org/llama.cpp/issues/35493) minimax-01: full_attention_interval=0 in GGUF causes divide-by-zero on model load
- [#35510](https://github.com/ggml-org/llama.cpp/issues/35510) Misc. bug: mtmd: Unbounded memory allocation (~15.86 GB) and CPU hang on crafted 48-byte GIF in wuffs-image.c

### Ollama (`ollama/ollama`)

**Stars:** 191,099 · **Open issues:** 5,321 · **Last push:** <1h ago

On December 23, 2026, Ollama did not have any new releases but saw several significant updates with merged pull requests. Notable changes included the addition of a native agent runtime to Ollama (#20443), enhancements to save and load chats as JSON in the command line interface (#20819), and a fix for the macOS installer app launch path (#16640). Two new issues raised concerns about the llama.cpp runner configuration being inaccessible and the HTTP embedding APIs accepting negative dimensions (#20818 and #20796). Overall, the day's developments were routine maintenance, but the improvements to command functionality and Mac compatibility stand out as key enhancements.

#### ✅ Merged PRs
- [#20827](https://github.com/ollama/ollama/pull/20827) parsers: fix remaining Glimmer tool call leaks and stalls
- [#20784](https://github.com/ollama/ollama/pull/20784) integration: use the default temperature for Qwen 3.5 2B chat tests
- [#20819](https://github.com/ollama/ollama/pull/20819) cmd: save and load chats as JSON in ollama run -x
- [#20443](https://github.com/ollama/ollama/pull/20443) agent: add native agent runtime to Ollama
- [#16640](https://github.com/ollama/ollama/pull/16640) Fix macOS installer app launch path

#### 🐛 New Issues
- [#20818](https://github.com/ollama/ollama/issues/20818) Bug Desc: llama.cpp runner configuration inaccessible and prompt cache exceeds available system memory `bug` 💬1
- [#20796](https://github.com/ollama/ollama/issues/20796) HTTP embedding APIs accept negative dimensions as full-vector requests `bug` 💬1
- [#20829](https://github.com/ollama/ollama/issues/20829) github.com/topics/android
- [#20793](https://github.com/ollama/ollama/issues/20793) Mistral 5 cloud models `feature request`
- [#20788](https://github.com/ollama/ollama/issues/20788) Desktop app: optional local rendering for user-provided URLs in web_fetch
- [#20787](https://github.com/ollama/ollama/issues/20787) console window flashes when opening Apps tab (Windows) `bug`

#### 🔒 Closed Issues
- [#16638](https://github.com/ollama/ollama/issues/16638) Fail to install: Unable to find application named 'Ollama'

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,547 · **Open issues:** 6,432 · **Last push:** <1h ago

LiteLLM has released version v1.115.0, which includes the addition of Fal Happy Wan text-to-video and image-to-video rows, enhancing the platform's functionality. Significant merged contributions include a fix for OpenAI key transmission to other providers (#60660) and enhancements such as the ability to send resource indicators in RFC 8693 token exchanges (#60736) and improved stability for team listing pages in shared environments (#60750). A notable new issue was raised regarding the support for image edits and generation in LiteLLM-executed batches (#60583), which has gathered significant attention and feedback. The day's developments reflect a proactive approach to addressing both feature request and various bug fixes, contributing to the platform's continued evolution.

#### 🚀 New Releases
- [v1.115.0](https://github.com/BerriAI/litellm/releases/tag/v1.115.0) v1.115.0

#### ✅ Merged PRs
- [#60660](https://github.com/BerriAI/litellm/pull/60660) fix(openai): stop sending the OpenAI key to other OpenAI-compatible providers
- [#60421](https://github.com/BerriAI/litellm/pull/60421) fix(bedrock): resend without signed thinking when a model-less ARN rejects it
- [#60801](https://github.com/BerriAI/litellm/pull/60801) fix(streaming): record time to first token at the first token, not at an empty reasoning keepalive
- [#60676](https://github.com/BerriAI/litellm/pull/60676) fix(caching): apply default_redis_ttl to DualCache Redis writes
- [#60736](https://github.com/BerriAI/litellm/pull/60736) feat(mcp): send the resource indicator in RFC 8693 token exchange
- [#59914](https://github.com/BerriAI/litellm/pull/59914) feat(ui): choose who gets a catalog server
- [#60395](https://github.com/BerriAI/litellm/pull/60395) fix(guardrails): stop tool_permission failing /v1/messages streams that restart a block index
- [#59432](https://github.com/BerriAI/litellm/pull/59432) feat(mcp): load named OAuth client profiles on a configured server
- [#60686](https://github.com/BerriAI/litellm/pull/60686) fix(gradient_ai): accept tools, tool_choice, and seed on serverless inference
- [#59913](https://github.com/BerriAI/litellm/pull/59913) test(guardrails): pass the request to the guardrail details test
- [#60774](https://github.com/BerriAI/litellm/pull/60774) feat(roles): let a role change the limits and descriptions of MCP servers
- [#60767](https://github.com/BerriAI/litellm/pull/60767) feat(roles): let a user see guardrails and submissions when their role allows it
- [#60606](https://github.com/BerriAI/litellm/pull/60606) fix(proxy)!: match the sign-in email fallback to the right user (#51897)
- [#60783](https://github.com/BerriAI/litellm/pull/60783) build(docker): refresh the Wolfi base image for glibc 2.44-r39 on lts/1.108.x
- [#60766](https://github.com/BerriAI/litellm/pull/60766) feat(agents): read a proposed agent change and withdraw it
- [#58905](https://github.com/BerriAI/litellm/pull/58905) feat(db): add tables for cloud agent sources and discovered agents
- [#60785](https://github.com/BerriAI/litellm/pull/60785) build(docker): backport #60782 to rc/1.116.0
- [#60408](https://github.com/BerriAI/litellm/pull/60408) fix(ci): check the cost map a pull request would merge, not its branch copy
- [#60423](https://github.com/BerriAI/litellm/pull/60423) fix(transcription): keep deployment aws_* and vertex_* params out of the upstream request body
- [#60787](https://github.com/BerriAI/litellm/pull/60787) feat(sagemaker): support SageMaker endpoints as a /v1/rerank provider
- [#60770](https://github.com/BerriAI/litellm/pull/60770) test(http2): give the concurrent large-answer search test a write timeout
- [#60508](https://github.com/BerriAI/litellm/pull/60508) fix(guardrails): mask credentials nested in guardrail litellm_params.headers on read endpoints
- [#60768](https://github.com/BerriAI/litellm/pull/60768) feat(ui): install catalog MCP servers with one click
- [#60750](https://github.com/BerriAI/litellm/pull/60750) fix(proxy): keep team list pages stable when teams share a creation time
- [#60708](https://github.com/BerriAI/litellm/pull/60708) fix(caching): count container contents in the in-memory cache per-item size check
- [#60776](https://github.com/BerriAI/litellm/pull/60776) fix(cost-map): price databricks Unity Gateway Claude Opus 5.6, Claude Sonnet 5.6, and Gemini Helium at the published Databricks rates
- [#60782](https://github.com/BerriAI/litellm/pull/60782) build(docker): refresh the Wolfi base image for glibc 2.44-r39
- [#60714](https://github.com/BerriAI/litellm/pull/60714) fix(harness): run OpenCode 2 sessions without the removed --pure flag
- [#60784](https://github.com/BerriAI/litellm/pull/60784) fix(responses): backport #59840 to rc/1.116.0
- [#59960](https://github.com/BerriAI/litellm/pull/59960) feat(ui): let the MCP edit form save from a partial view
- [#60772](https://github.com/BerriAI/litellm/pull/60772) fix(packaging): backport #60755 and #59884 to rc/1.116.0
- [#60777](https://github.com/BerriAI/litellm/pull/60777) fix(anthropic): relay empty thinking deltas so chat completions streams stay alive while Claude thinks
- [#60775](https://github.com/BerriAI/litellm/pull/60775) fix(cost-map): count tokens for Bedrock EU, Japan, GovCloud, and Mythos Claude rows with their predecessor
- [#60771](https://github.com/BerriAI/litellm/pull/60771) feat(cost-map): add mistral DeepSeek V4.1 Flash 1214
- [#60463](https://github.com/BerriAI/litellm/pull/60463) fix(proxy): give file upload pre-call hooks the models the upload targets
- [#60765](https://github.com/BerriAI/litellm/pull/60765) fix(skills): read the user's own skill grants for lite login tokens
- [#60769](https://github.com/BerriAI/litellm/pull/60769) ci(lint): run runtime assertion checks on older PR heads
- [#60764](https://github.com/BerriAI/litellm/pull/60764) test(logging): decode brotli Sentry envelopes in the strip files logger tests
- [#59840](https://github.com/BerriAI/litellm/pull/59840) fix(responses): apply in-place guardrail edits to buffered text events
- [#60690](https://github.com/BerriAI/litellm/pull/60690) fix(datadog): deliver LLM observability spans for sync SDK calls
- [#59364](https://github.com/BerriAI/litellm/pull/59364) fix(guardrails): scan earlier MCP calls and their results on the Responses API
- [#60762](https://github.com/BerriAI/litellm/pull/60762) fix(ollama): read vision, reasoning, and tool support from the server's capabilities list
- [#60728](https://github.com/BerriAI/litellm/pull/60728) feat(secret-managers): read Hashicorp Vault references from primary_secret_name
- [#59911](https://github.com/BerriAI/litellm/pull/59911) feat(mcp): add catalog servers by name
- [#59491](https://github.com/BerriAI/litellm/pull/59491) fix(http): fail expired read timeouts before opening an aiohttp session
- [#59884](https://github.com/BerriAI/litellm/pull/59884) build(deps): clear OSV findings with dependency bumps and dated deferrals
- [#60740](https://github.com/BerriAI/litellm/pull/60740) feat(roles): let a user see every MCP server when their role allows it
- [#60647](https://github.com/BerriAI/litellm/pull/60647) feat(agents): let a team member propose an agent change
- [#59107](https://github.com/BerriAI/litellm/pull/59107) feat(ui): add the discovered agents view
- [#59111](https://github.com/BerriAI/litellm/pull/59111) feat(ui): add the discovered agents table and source status
- [#59219](https://github.com/BerriAI/litellm/pull/59219) fix(guardrails): send earlier Responses tool calls to every request guardrail
- [#60145](https://github.com/BerriAI/litellm/pull/60145) feat(secret-managers): set the Vault KV field name with HCP_VAULT_DATA_KEY
- [#59108](https://github.com/BerriAI/litellm/pull/59108) feat(ui): load, page and sync discovered agents
- [#59497](https://github.com/BerriAI/litellm/pull/59497) test(spend): use the cache clock to verify dropped connection expiry
- [#60702](https://github.com/BerriAI/litellm/pull/60702) fix(anthropic): reject malformed /v1/messages tool_choice with a 400
- [#60755](https://github.com/BerriAI/litellm/pull/60755) fix(packaging): include the Admin UI in the published wheel again
- [#60758](https://github.com/BerriAI/litellm/pull/60758) test(router): pin the clock in the explicit max_tokens OTPM reservation test
- [#56634](https://github.com/BerriAI/litellm/pull/56634) fix(bedrock): cache system prompts on native Responses deployments
- [#59110](https://github.com/BerriAI/litellm/pull/59110) feat(ui): add the texts and types for discovered agents
- [#59647](https://github.com/BerriAI/litellm/pull/59647) fix(logging): preserve provider_specific_fields in error_information, spend logs, OTel spans, and Logs UI (backport #59124 to lts/1.108.x)
- [#60751](https://github.com/BerriAI/litellm/pull/60751) fix(auth): deny a JWT request whose claimed team can't be created when the user has no single team
- [#60752](https://github.com/BerriAI/litellm/pull/60752) fix(streaming): keep a later choice's finish packed beside the first choice's token_ids
- [#59096](https://github.com/BerriAI/litellm/pull/59096) feat(proxy): read Microsoft Foundry and Vertex AI agents
- [#57893](https://github.com/BerriAI/litellm/pull/57893) feat(spend-logs): filter /spend/logs/v2 and /spend/logs/ui by project_id
- [#60705](https://github.com/BerriAI/litellm/pull/60705) fix(proxy): forward AssemblyAI pass-through uploads as raw bytes
- [#59099](https://github.com/BerriAI/litellm/pull/59099) feat(proxy): start, watch and reap a scan process
- [#59100](https://github.com/BerriAI/litellm/pull/59100) feat(proxy): run a scan in its own process within fixed limits
- [#60712](https://github.com/BerriAI/litellm/pull/60712) fix(huggingface): send rerank without api_base to the hf-inference router
- [#60737](https://github.com/BerriAI/litellm/pull/60737) fix(proxy): keep user search and SCIM pages stable when rows share a creation time
- [#60704](https://github.com/BerriAI/litellm/pull/60704) fix(proxy): include the whole end_date in /spend/logs date ranges
- [#60679](https://github.com/BerriAI/litellm/pull/60679) fix(cohere,replicate): raise on tool-calling params the provider cannot take
- [#60687](https://github.com/BerriAI/litellm/pull/60687) fix(openai): forward tool_choice for gpt-5 and gpt-6 names unless the cost map disables it
- [#60731](https://github.com/BerriAI/litellm/pull/60731) fix(proxy): leave a switched off route's path to pass-throughs
- [#60720](https://github.com/BerriAI/litellm/pull/60720) fix(responses): stream mock responses and honor mock_delay
- [#59446](https://github.com/BerriAI/litellm/pull/59446) fix(vertex_ai): send transcription keywords to Gemini transcribe models as customVocabulary
- [#58813](https://github.com/BerriAI/litellm/pull/58813) fix(azure): honor max_retries for audio transcriptions
- [#60717](https://github.com/BerriAI/litellm/pull/60717) fix(proxy): count each request once in per-user user agent analytics
- [#60666](https://github.com/BerriAI/litellm/pull/60666) fix(fallbacks): honor a top-level fallbacks argument in the fallback runners
- [#60710](https://github.com/BerriAI/litellm/pull/60710) fix(router): keep default_fallbacks active when router settings are updated
- [#60698](https://github.com/BerriAI/litellm/pull/60698) fix(gemini): send imageSize 8K for 8192x8192 on models that generate 8K
- [#60689](https://github.com/BerriAI/litellm/pull/60689) fix(ui): stop malformed JSON and duplicate header in Connection Test curl
- [#60697](https://github.com/BerriAI/litellm/pull/60697) fix(guardrails): scan pass-through fields that use more than one [*]
- [#60654](https://github.com/BerriAI/litellm/pull/60654) fix(model info): keep mixed-provider model groups on the bare base_model row
- [#60718](https://github.com/BerriAI/litellm/pull/60718) fix(timeout): honor per-call request_timeout in the async timeout decorator
- [#60719](https://github.com/BerriAI/litellm/pull/60719) fix(proxy): answer 400 for an adapter pass-through body that is not a JSON object
- [#60694](https://github.com/BerriAI/litellm/pull/60694) fix(langfuse_otel): apply langfuse_default_tags on OTel v2 spans
- [#60729](https://github.com/BerriAI/litellm/pull/60729) fix(anthropic): backport #60169 and #60189 Claude Code billing header fixes to rc/1.116.0
- [#60677](https://github.com/BerriAI/litellm/pull/60677) fix(azure_ai): raise a content policy error when FLUX.2 refuses an image
- [#60682](https://github.com/BerriAI/litellm/pull/60682) fix(router): let a new cooldown replace the deadline of a live one
- [#60670](https://github.com/BerriAI/litellm/pull/60670) fix(azure_ai): return 400 for invalid FLUX 2 image edit input
- [#60700](https://github.com/BerriAI/litellm/pull/60700) fix(langfuse): capture SystemOne answers and token usage in langfuse_otel
- [#59955](https://github.com/BerriAI/litellm/pull/59955) fix(websearch_interception): answer a /v1/responses turn that forces the web search with tool_choice
- [#60688](https://github.com/BerriAI/litellm/pull/60688) fix(token_counter): count reasoning items in message content
- [#60674](https://github.com/BerriAI/litellm/pull/60674) fix(langfuse): keep the Responses tool namespace in the Langfuse OTEL output
- [#60661](https://github.com/BerriAI/litellm/pull/60661) fix(images): log the routed deployment on custom provider image edits
- [#60693](https://github.com/BerriAI/litellm/pull/60693) fix(otel): give the GenAI histograms bucket boundaries sized for their units
- [#60629](https://github.com/BerriAI/litellm/pull/60629) fix(proxy): register alist_batches call type so GET /v1/batches works with pre-call guardrails
- [#59476](https://github.com/BerriAI/litellm/pull/59476) fix(proxy): extract snake_case function_declarations for generateContent tool allowlist
- [#59910](https://github.com/BerriAI/litellm/pull/59910) feat(mcp): add 21 hosted servers to the MCP catalog
- [#60634](https://github.com/BerriAI/litellm/pull/60634) fix(core): keep the caller's OTEL parent span on requests copied by safe_deep_copy
- [#60724](https://github.com/BerriAI/litellm/pull/60724) feat(model-catalog): read the mistral_supports_ speech flags so rows that set them pass the cost map guard
- [#60723](https://github.com/BerriAI/litellm/pull/60723) fix(ui): bring the dashboard lint budget back under its limit on main
- [#60713](https://github.com/BerriAI/litellm/pull/60713) fix(prometheus): stop replaying provider prompt-cache tokens on response-cache hits
- [#60691](https://github.com/BerriAI/litellm/pull/60691) fix(proxy): keep /user/list pages stable when users tie on the sort value
- [#60672](https://github.com/BerriAI/litellm/pull/60672) fix(terraform): stop sending max_budget_in_team as 0 when it is not set
- [#60668](https://github.com/BerriAI/litellm/pull/60668) test(http): collect earlier tests' garbage before counting finalizer close tasks
- [#60699](https://github.com/BerriAI/litellm/pull/60699) fix(fal_ai): return 400 for image edits with no image or too many images
- [#60684](https://github.com/BerriAI/litellm/pull/60684) fix(url_utils): omit the resolved address from blocked URL errors
- [#60716](https://github.com/BerriAI/litellm/pull/60716) feat(cost-map): add fal_ai Ideogram 4.6 Layerize and Mirelo SFX 2.1 video-to-video
- [#60678](https://github.com/BerriAI/litellm/pull/60678) fix(langfuse): skip span export when a credential is missing
- [#60692](https://github.com/BerriAI/litellm/pull/60692) fix(token_counter): count a single content block in Anthropic server and MCP tool results
- [#59072](https://github.com/BerriAI/litellm/pull/59072) feat(safeguards): set the decision classifier and its threshold in the Admin UI, and stop end users breaking it
- [#60680](https://github.com/BerriAI/litellm/pull/60680) fix(mcp): skip SSL configuration when the MCP client is given an explicit transport
- [#60709](https://github.com/BerriAI/litellm/pull/60709) fix(proxy): say when /reload/model_cost_map only reinstalled the bundled map
- [#60703](https://github.com/BerriAI/litellm/pull/60703) fix(langfuse_otel): keep refusals and every text part of Responses API output
- [#60667](https://github.com/BerriAI/litellm/pull/60667) fix(audio): log the transcription upload name instead of its content
- [#60664](https://github.com/BerriAI/litellm/pull/60664) fix(types): document that CostBreakdown.input_cost includes cache costs
- [#60662](https://github.com/BerriAI/litellm/pull/60662) feat(model-catalog): read the gemini_max_image_size cost map field
- [#60695](https://github.com/BerriAI/litellm/pull/60695) test(mcp): expect a failure log when a model-called MCP tool asks for URL elicitation
- [#60669](https://github.com/BerriAI/litellm/pull/60669) test(router): freeze the clock while exhausting rpm in the usage-based fallback test
- [#58112](https://github.com/BerriAI/litellm/pull/58112) fix(databricks): send logprobs and return the log probabilities the endpoint reports
- [#60658](https://github.com/BerriAI/litellm/pull/60658) fix(proxy): read an unprefixed base_model under the deployment provider in model info
- [#60656](https://github.com/BerriAI/litellm/pull/60656) feat(roles): apply a role only when its holder is signed in
- [#59266](https://github.com/BerriAI/litellm/pull/59266) fix(proxy): serve Gemini and Interactions routes under /v1 for google-genai 3.x
- [#59737](https://github.com/BerriAI/litellm/pull/59737) fix(cli): send the model id as model_info.id on lite models update
- [#60632](https://github.com/BerriAI/litellm/pull/60632) fix(proxy): keep Retry-After from a callback's LiteLLM error on the routes that dropped it
- [#59336](https://github.com/BerriAI/litellm/pull/59336) feat(proxy): resolve os.environ/ references in UI-stored credentials

#### 🐛 New Issues
- [#60583](https://github.com/BerriAI/litellm/issues/60583) [Feature]: Support image edits and generation in LiteLLM-executed batches `llm translation` `priority:p3` `domain:non-chat-apis` 💬10
- [#60553](https://github.com/BerriAI/litellm/issues/60553) [Bug]: every open /mcp session keeps deep copies of all MCP server configs in memory `claude code` `priority:p2` `domain:mcp-gateway` 💬7
- [#60573](https://github.com/BerriAI/litellm/issues/60573) [Bug]: Vertex pass-through /decisions requests are logged with 0 tokens and $0 spend `llm translation` `provider:vertex_ai` `priority:p2` `domain:spend-budgets` 💬4
- [#60746](https://github.com/BerriAI/litellm/issues/60746) [Bug]: Bedrock Runtime Chat Completions drops or rejects service_tier="ultrafast" on supported OpenAI models `llm translation` 💬3
- [#60554](https://github.com/BerriAI/litellm/issues/60554) [Bug]: Upstream relay returning spurious 'input_tokens: 0' / 'output_tokens: 0' causes valid prompt_tokens/completion_tokens to be overwritten to 0 and spend logged as $0.00 `bug` `llm translation` `priority:p2` `domain:spend-budgets` 💬3
- [#60446](https://github.com/BerriAI/litellm/issues/60446) [Bug]: Multipart transcription routing fields cause numeric type errors and HTTP 500 `llm translation` `priority:p2` `domain:non-chat-apis` 💬3
- [#60595](https://github.com/BerriAI/litellm/issues/60595) [Bug]: v1.114.2 and latest ARM64 Docker images fail to start – zero-byte /usr/bin/python3.13 binary `bug` `priority:p0` `lift:medium` `domain:platform` 💬2
- [#60721](https://github.com/BerriAI/litellm/issues/60721) [Bug]: max_parallel_requests returns 429 below the limit when two proxies share Redis `bug` `llm translation` `priority:p2` `lift:small` 💬2
- [#60455](https://github.com/BerriAI/litellm/issues/60455) [Bug]: Several proxy routes lose Retry-After on a callback’s ServiceUnavailableError `priority:p2` `domain:platform` 💬2
- [#60445](https://github.com/BerriAI/litellm/issues/60445) [Bug]: Invalid x-litellm-num-retries returns HTTP 500 before routing `llm translation` `domain:routing` `priority:p2` 💬2
- [#60454](https://github.com/BerriAI/litellm/issues/60454) [Bug]: A pre-dispatch callback refusal puts an uncontacted ordered deployment in cooldown `llm translation` `domain:routing` `priority:p2` 💬2
- [#60742](https://github.com/BerriAI/litellm/issues/60742) [Bug]: Azure Flex uses Standard rates for GPT-6 Astra Responses and GPT-6.2 Astra/Sol `llm translation` 💬1
- [#60564](https://github.com/BerriAI/litellm/issues/60564) [Bug]: OpenRouter Chat rewrites explicit reasoning_effort=max to xhigh `bug` `llm translation` `domain:llm-translation` `provider:openrouter` 💬1
- [#60521](https://github.com/BerriAI/litellm/issues/60521) [Bug]: safe_deep_copy loses both metadata buckets' OTEL spans and rewrites the caller's payload `priority:p2` `domain:observability` 💬1
- [#60641](https://github.com/BerriAI/litellm/issues/60641) [Bug]: Empty ordered fallback masks a provider 401 with a retryable 429 `llm translation` `domain:routing` `priority:p2` `lift:medium` 💬1
- [#60525](https://github.com/BerriAI/litellm/issues/60525) [Bug]: general_settings.allowed_ips rejects IPv4-mapped peers and never matches CIDR entries `priority:p1` `domain:auth` 💬1
- [#60594](https://github.com/BerriAI/litellm/issues/60594) [Bug]: Auto prompt caching never applies to Bedrock application inference profile ARNs, even with base_model set `llm translation` 💬1
- [#60519](https://github.com/BerriAI/litellm/issues/60519) [Bug]: remove_strict_from_schema deletes a user tool parameter named strict `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#60569](https://github.com/BerriAI/litellm/issues/60569) [Bug]: Gemini streaming returns an empty answer with finish_reason "stop" when the SSE stream contains a ": keep-alive" comment `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#60517](https://github.com/BerriAI/litellm/issues/60517) [Bug]: Multi-input embedding cache writes collapse to one key, so an input can read another input's embedding `priority:p2` `domain:platform` 💬1
- [#60579](https://github.com/BerriAI/litellm/issues/60579) [Bug]: Unsatisfiable required tags return 401 for a valid virtual key `llm translation` `domain:routing` `priority:p2` 💬1
- [#60584](https://github.com/BerriAI/litellm/issues/60584) [Bug]: HTTP 413 body-size error is mapped to ContextWindowExceededError `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#60457](https://github.com/BerriAI/litellm/issues/60457) [Bug]: Responses emits a second response.created after text and an in-band response.failed `llm translation` `domain:routing` `priority:p2` 💬1
- [#60516](https://github.com/BerriAI/litellm/issues/60516) [Bug]: Headroom guardrail adds headroom_retrieve to tools only on turns with CCR hashes, so the prompt cache misses from the top `llm translation` `claude code` `domain:guardrails` `priority:p2` 💬1
- [#60802](https://github.com/BerriAI/litellm/issues/60802) [Feature]: Support Tencent TokenHub WAND video models on /v1/videos
- [#60797](https://github.com/BerriAI/litellm/issues/60797) [Bug]: Responses WebSocket sends a virtual key alias to provider selection on the first frame `llm translation`
- [#60761](https://github.com/BerriAI/litellm/issues/60761) [Bug]: Spend logs can stop being written after a malformed request
- [#60738](https://github.com/BerriAI/litellm/issues/60738) [Bug]: Cooldown takes the last working deployment out when it refuses extra load with a 503 `llm translation`
- [#60735](https://github.com/BerriAI/litellm/issues/60735) [Feature]: Pass Claude thinking progress (empty thinking_delta / estimated_tokens) through chat streaming `llm translation`
- [#60732](https://github.com/BerriAI/litellm/issues/60732) [Feature]: Backport Azure gpt-live sessions on /v1/live/sessions (#53238) to the 1.108 LTS line `llm translation`
- [#60598](https://github.com/BerriAI/litellm/issues/60598) [Feature]: Preserve explicit reasoning effort across API translations and providers in strict mode `enhancement` `llm translation` `domain:llm-translation` `priority:p3`
- [#60657](https://github.com/BerriAI/litellm/issues/60657) [Bug]: Key, user and team spend is lost when the database is down during a spend flush, so budgets are under-enforced `llm translation` `priority:p2` `lift:small` `domain:spend-budgets`
- [#60568](https://github.com/BerriAI/litellm/issues/60568) [Feature]: Support Token-Based Billing and Deferred Cost Settlement for Asynchronous Video Generation `enhancement` `priority:p3` `domain:spend-budgets`
- [#60581](https://github.com/BerriAI/litellm/issues/60581) [Bug]: github_copilot/grok-4.7 is marked "chat", but GitHub Copilot serves it only on the Responses API `bug` `domain:llm-translation` `priority:p2`
- [#60578](https://github.com/BerriAI/litellm/issues/60578) [Bug]: non-streaming /v1/responses runs only one MCP tool round, so a turn that needs two calls returns an unexecuted call and the next turn fails with 400 `llm translation` `priority:p2` `domain:mcp-gateway`
- [#60576](https://github.com/BerriAI/litellm/issues/60576) [Bug]: /v1/responses forgets the MCP tools the gateway ran when the conversation continues `llm translation` `priority:p2` `domain:mcp-gateway`
- [#60577](https://github.com/BerriAI/litellm/issues/60577) [Bug]: Several routes ignore HTTPException returned by async_post_call_failure_hook `llm translation` `priority:p2` `domain:platform`
- [#60529](https://github.com/BerriAI/litellm/issues/60529) [Bug]: tool allowlist can be bypassed by tools nested in a namespace `priority:p2` `domain:auth`
- [#60531](https://github.com/BerriAI/litellm/issues/60531) [Bug]: Lakera v1 guardrail crashes on /v1/responses requests with list input `domain:guardrails` `priority:p2`
- [#60545](https://github.com/BerriAI/litellm/issues/60545) [Bug]: Non-gateway dashboard views (embedded plugins, Moyai) have no accessible navigation on mobile `llm translation` `domain:ui` `priority:p2`
- [#60550](https://github.com/BerriAI/litellm/issues/60550) [Bug]: A streamed chat completion keeps every chunk in memory until the stream ends `llm translation` `priority:p2` `domain:platform`

#### 🔒 Closed Issues
- [#49617](https://github.com/BerriAI/litellm/issues/49617) [Bug]: langfuse_otel omits SystemOne answers and token totals
- [#43187](https://github.com/BerriAI/litellm/issues/43187) [Bug]: DualCache writes Redis entries with `default_in_memory_ttl`, so a configured `default_redis_ttl` never takes effect
- [#51909](https://github.com/BerriAI/litellm/issues/51909) [Bug] Response-cache hits double-count provider prompt-cache tokens in Prometheus
- [#50835](https://github.com/BerriAI/litellm/issues/50835) [Bug]: MCP client factory requires SSL configuration even when an explicit transport is supplied
- [#59120](https://github.com/BerriAI/litellm/issues/59120) [Feature]: Support decision models as safeguards_classifier_model and set it from the Admin UI
- [#60573](https://github.com/BerriAI/litellm/issues/60573) [Bug]: Vertex pass-through /decisions requests are logged with 0 tokens and $0 spend
- [#59403](https://github.com/BerriAI/litellm/issues/59403) [Bug]: vertex_ai/gemini-transcribe-1 drops custom vocabulary, no way to pass customVocabulary via /v1/audio/transcriptions
- [#56241](https://github.com/BerriAI/litellm/issues/56241) [Bug]: POST /assemblyai/v2/upload with binary body returns 500 (UnicodeDecodeError in assemblyai_proxy_route)
- [#40216](https://github.com/BerriAI/litellm/issues/40216) [Bug]: /spend/logs reports spend: 0 for the last day of every date range
- [#56326](https://github.com/BerriAI/litellm/issues/56326) [Bug]: Per User Usage on User Agent Activity counts every request once per tag
- [#52533](https://github.com/BerriAI/litellm/issues/52533) [Bug]: FLUX 2 image edit raises bare ValueErrors instead of 400s for missing/invalid input
- [#41400](https://github.com/BerriAI/litellm/issues/41400) [Bug]: Responses tool namespaces missing from Langfuse OTEL output
- [#44558](https://github.com/BerriAI/litellm/issues/44558) [Bug]: OTel GenAI histograms use the SDK's default (millisecond) bucket boundaries; seconds-valued durations collapse into one bucket
- [#60121](https://github.com/BerriAI/litellm/issues/60121) [Bug]: /model_group/info, /v1/models, and /model/info ignore custom_llm_provider when model_info.base_model is unprefixed
- [#52525](https://github.com/BerriAI/litellm/issues/52525) [Bug]: Fal AI image edit raises a bare ValueError instead of a 400 when no image is given
- [#56215](https://github.com/BerriAI/litellm/issues/56215) [Bug]: /reload/model_cost_map says success while LITELLM_LOCAL_MODEL_COST_MAP=True makes it a no-op
- [#53355](https://github.com/BerriAI/litellm/issues/53355) [Bug]: lite models update ignores the model id, so every update fails
- [#60021](https://github.com/BerriAI/litellm/issues/60021) [Bug]: Please verify audio input metadata for Azure gpt-6.3-astra
- [#57386](https://github.com/BerriAI/litellm/issues/57386) [Bug]: AI21 chat rejects the documented top_p parameter
- [#60446](https://github.com/BerriAI/litellm/issues/60446) [Bug]: Multipart transcription routing fields cause numeric type errors and HTTP 500
- [#40129](https://github.com/BerriAI/litellm/issues/40129) [Bug]: in-memory cache max_size_per_item never rejects an oversized response
- [#55562](https://github.com/BerriAI/litellm/issues/55562) [Bug]: aagent(Harness.OPENCODE) fails with OpenCode 2.4.3: "Unrecognized flag: --pure"
- [#60595](https://github.com/BerriAI/litellm/issues/60595) [Bug]: v1.114.2 and latest ARM64 Docker images fail to start – zero-byte /usr/bin/python3.13 binary
- [#57106](https://github.com/BerriAI/litellm/issues/57106) [Bug]: Pre-call hooks on POST /v1/files never receive target_model_names or model
- [#51832](https://github.com/BerriAI/litellm/issues/51832) [Bug]: Datadog LLM Observability drops synchronous SDK completion spans
- [#37280](https://github.com/BerriAI/litellm/issues/37280) [Feature]: Derive a stable session id for chatgpt/ models when the client sends none, so multi-turn conversations hit the upstream prompt cache
- [#46179](https://github.com/BerriAI/litellm/issues/46179) [Bug]: /v1/messages adapters: typeless or unknown tool_choice raises bare KeyError/ValueError (chat adapter) or silently becomes "auto" (Responses adapter) instead of a 400
- [#59341](https://github.com/BerriAI/litellm/issues/59341) [Bug]: litellm 1.114.0 wheels on PyPI ship without the Admin UI (_experimental/out missing), /ui returns 404
- [#43613](https://github.com/BerriAI/litellm/issues/43613) [Bug]: Cohere and Replicate declare tool-calling params as supported but silently drop them (drop_params=False ignored)
- [#56207](https://github.com/BerriAI/litellm/issues/56207) [Bug]: tool_choice rejected for gpt-5/gpt-6 names missing from the cost map, model_info ignored
- [#54596](https://github.com/BerriAI/litellm/issues/54596) [Bug]: aresponses with mock_response ignores stream=True and mock_delay
- [#58623](https://github.com/BerriAI/litellm/issues/58623) [Bug]: Azure transcriptions retry 429 responses despite `num_retries=0`
- [#43794](https://github.com/BerriAI/litellm/issues/43794) [Bug]: `async_completion_with_fallbacks` ignores top-level `fallbacks` parameter
- [#43570](https://github.com/BerriAI/litellm/issues/43570) [Bug]: update_settings replaces router fallbacks without re-materializing the default_fallbacks {"*": ...} chain — periodic 30s reload silently disables default fallbacks (store_model_in_db=True)
- [#54115](https://github.com/BerriAI/litellm/issues/54115) [Bug]: Duplicate Content-Type header and malformed json body in Connection Test curl snippet
- [#46302](https://github.com/BerriAI/litellm/issues/46302) [Bug]: Pass-through guardrails on the unified apply_guardrail path are skipped when request_fields use more than one [*]
- [#43497](https://github.com/BerriAI/litellm/issues/43497) [Bug]: Async timeout decorator ignores the per-call request_timeout
- [#49844](https://github.com/BerriAI/litellm/issues/49844) [Bug]: OTel v2 langfuse_otel ignores langfuse_default_tags
- [#55518](https://github.com/BerriAI/litellm/issues/55518) [Bug]: azure_ai FLUX.2 image generation returns an empty 200 when Azure refuses the image (`stop_reason: "refusal"`)
- [#40130](https://github.com/BerriAI/litellm/issues/40130) [Bug]: Re-cooling a deployment keeps the first, shorter cooldown deadline
- [#59720](https://github.com/BerriAI/litellm/issues/59720) [Bug]: websearch_interception on /v1/responses: forced tool_choice breaks the turn (400 for {"type":"web_search"}, empty output for "required")
- [#40436](https://github.com/BerriAI/litellm/issues/40436) [Bug]: reasoning content blocks break token counting and prompt-cache eligibility checks
- [#60280](https://github.com/BerriAI/litellm/issues/60280) [Bug]: GET /v1/batches passes alist_batches to guardrails but CallTypes rejects it
- [#59558](https://github.com/BerriAI/litellm/issues/59558) [Bug]: generateContent tool allowlist ignores snake_case function_declarations
- [#55381](https://github.com/BerriAI/litellm/issues/55381) [Bug]: Spend ties can duplicate or omit users across /user/list pages
- [#49669](https://github.com/BerriAI/litellm/issues/49669) [Bug]: Terraform provider sends max_budget_in_team as 0 when it is not set
- [#46914](https://github.com/BerriAI/litellm/issues/46914) [Bug]: RAG URL validation errors reflect resolved private addresses
- [#52006](https://github.com/BerriAI/litellm/issues/52006) [Bug]: token_counter raises UnsupportedContentTypeError on Anthropic server/MCP tool result when content is a block dictionary
- [#44824](https://github.com/BerriAI/litellm/issues/44824) [Bug]: langfuse_otel drops Responses API refusals and extra content parts, and raises IndexError on an empty message content list
- [#56216](https://github.com/BerriAI/litellm/issues/56216) [Bug]: CostBreakdown.input_cost is documented as non-cached only but includes cache read/write cost
- [#57940](https://github.com/BerriAI/litellm/issues/57940) [Bug]: Databricks rejects logprobs/top_logprobs and drops returned log probabilities
- [#60455](https://github.com/BerriAI/litellm/issues/60455) [Bug]: Several proxy routes lose Retry-After on a callback’s ServiceUnavailableError
- [#60445](https://github.com/BerriAI/litellm/issues/60445) [Bug]: Invalid x-litellm-num-retries returns HTTP 500 before routing
- [#44766](https://github.com/BerriAI/litellm/issues/44766) [Bug]: /organization/member_add returns 500 whenever user_email is sent for a user_id that does not exist
- [#60521](https://github.com/BerriAI/litellm/issues/60521) [Bug]: safe_deep_copy loses both metadata buckets' OTEL spans and rewrites the caller's payload
- [#60525](https://github.com/BerriAI/litellm/issues/60525) [Bug]: general_settings.allowed_ips rejects IPv4-mapped peers and never matches CIDR entries
- [#60594](https://github.com/BerriAI/litellm/issues/60594) [Bug]: Auto prompt caching never applies to Bedrock application inference profile ARNs, even with base_model set
- [#60519](https://github.com/BerriAI/litellm/issues/60519) [Bug]: remove_strict_from_schema deletes a user tool parameter named strict
- [#60569](https://github.com/BerriAI/litellm/issues/60569) [Bug]: Gemini streaming returns an empty answer with finish_reason "stop" when the SSE stream contains a ": keep-alive" comment
- [#60517](https://github.com/BerriAI/litellm/issues/60517) [Bug]: Multi-input embedding cache writes collapse to one key, so an input can read another input's embedding
- [#59227](https://github.com/BerriAI/litellm/issues/59227) [Bug]: MCP true_passthrough: expired upstream token on tools/call returns 200 isError instead of 401, so clients never refresh
- [#59231](https://github.com/BerriAI/litellm/issues/59231) [Bug]: `acreate_realtime_client_secret` (and Realtime HTTP endpoints) trigger false `failed_tracking_spend` and Prometheus callback errors ("no standard logging payload")
- [#58628](https://github.com/BerriAI/litellm/issues/58628) [Bug]: sync Router.completion(stream=True) ignores stream_ttft_timeout

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,966 · **Open issues:** 1,092 · **Last push:** <1h ago

On December 23, 2026, there were no new releases for Unsloth; however, several important features and fixes were merged, notably including the resolution of a known issue with LTX-2.5 that prevented failures on PCs sharing memory between CPU and GPU (#25156) and enhancements to the Studio experience, such as allowing the saving of chats to only include changed messages (#25047). Additionally, multiple improvements were made to memory management, including raising the saved memory limit to 16 KB and making it configurable (#24959) and enhancements to keep more VRAM free for Qwen4 models (#25066). Among new issues, a significant bug was reported regarding the Nvidia Nemotron Transcribe on API, where prompt and diarization options were omitted (#24957).

#### ✅ Merged PRs
- [#25156](https://github.com/unslothai/unsloth/pull/25156) Studio: LTX-2.5 no longer fails after a few clips on PCs that share memory between CPU and GPU
- [#25010](https://github.com/unslothai/unsloth/pull/25010) Studio: draw only the part of a diff in view
- [#25067](https://github.com/unslothai/unsloth/pull/25067) Studio: a reply that another window finished first keeps its speed, model and tool details
- [#25026](https://github.com/unslothai/unsloth/pull/25026) Tests: follow the side panel and the decorated compiled forwards
- [#25047](https://github.com/unslothai/unsloth/pull/25047) Studio: saving a chat sends the messages that changed, not the whole chat
- [#25032](https://github.com/unslothai/unsloth/pull/25032) Studio: a streamed token wakes the message it changed, not every message in the chat
- [#25022](https://github.com/unslothai/unsloth/pull/25022) Studio: keep the Activity tab cheap while a tool-heavy reply streams
- [#25171](https://github.com/unslothai/unsloth/pull/25171) Tests: keep the real and the fake torch from reading each other's attention kernel answers
- [#24972](https://github.com/unslothai/unsloth/pull/24972) Studio: add a setting to start new chats as temporary
- [#24956](https://github.com/unslothai/unsloth/pull/24956) Studio: reopen Claude Desktop from its settings card
- [#24959](https://github.com/unslothai/unsloth/pull/24959) Studio: raise the saved memory limit to 16 KB and make it configurable
- [#24950](https://github.com/unslothai/unsloth/pull/24950) Desktop: survive a Linux display that reports no refresh rate
- [#24880](https://github.com/unslothai/unsloth/pull/24880) Studio: show thinking controls for renamed llama.cpp models
- [#24964](https://github.com/unslothai/unsloth/pull/24964) Studio: let an inference only API key switch models when opted in
- [#24973](https://github.com/unslothai/unsloth/pull/24973) Studio: temporary chats with characters
- [#24897](https://github.com/unslothai/unsloth/pull/24897) Studio RAG: skip embedded image data in OpenDocument text
- [#25128](https://github.com/unslothai/unsloth/pull/25128) Gemma 3: packed rows use flash attention in every step and compile once
- [#25107](https://github.com/unslothai/unsloth/pull/25107) Studio: images made back to back reach the fast compiled mode (about 25% faster per image)
- [#25103](https://github.com/unslothai/unsloth/pull/25103) Diffusion tests: a fake torch no longer breaks later tests at random
- [#25110](https://github.com/unslothai/unsloth/pull/25110) Studio: import the image / video stack when the Images or Video page opens
- [#25112](https://github.com/unslothai/unsloth/pull/25112) Studio: a pinned attention kernel no longer changes a setting of the whole program
- [#25105](https://github.com/unslothai/unsloth/pull/25105) Studio: GGUF image models apply a chosen LoRA instead of ignoring it (FLUX.3 Klein, MOSS-Image)
- [#25135](https://github.com/unslothai/unsloth/pull/25135) Train added tokens while the embedding table is offloaded to host RAM
- [#25066](https://github.com/unslothai/unsloth/pull/25066) Studio: keep more VRAM free for Qwen4 with MTP on 10 to 12 GB cards
- [#25106](https://github.com/unslothai/unsloth/pull/25106) Studio: MiniMax-H3-Image edits about 8 s faster when the model fills the computer's RAM
- [#25080](https://github.com/unslothai/unsloth/pull/25080) Tests: fake the Windows commit headroom in the host copy tests
- [#25134](https://github.com/unslothai/unsloth/pull/25134) Studio: start LoRA on models of 7B and more at a learning rate of 5e-4
- [#25130](https://github.com/unslothai/unsloth/pull/25130) Studio: CPU-only Qwen4 with MTP writes 11% faster on AVX2 CPUs
- [#24540](https://github.com/unslothai/unsloth/pull/24540) Studio GRPO: read scientific notation in numeric rewards
- [#25095](https://github.com/unslothai/unsloth/pull/25095) Studio: plan a Radeon card as a Radeon card when the Ryzen beside it has integrated graphics
- [#25124](https://github.com/unslothai/unsloth/pull/25124) Tests: the PiSSA / OLoRA reload tests run again
- [#25120](https://github.com/unslothai/unsloth/pull/25120) Studio DPO, ORPO, KTO and GRPO: keep reasoning stored as thinking or reasoning
- [#25116](https://github.com/unslothai/unsloth/pull/25116) Studio: gpt-oss needs 17 GB to train, not 42 GB: estimate the attention it really uses
- [#25094](https://github.com/unslothai/unsloth/pull/25094) Tests: give the scheduled run time limits room for a busy host
- [#25033](https://github.com/unslothai/unsloth/pull/25033) Studio: faster Qwen4 and Gemma 4 with MTP on RX 9000 cards under ROCm
- [#25087](https://github.com/unslothai/unsloth/pull/25087) Studio: MiniMax-H3 video loads faster and with 9 GiB less system RAM on a 24 GB card
- [#25118](https://github.com/unslothai/unsloth/pull/25118) Keep CUDA graph decoding for sliding-window models on the next transformers release
- [#25085](https://github.com/unslothai/unsloth/pull/25085) Short training runs start 12 to 40 s sooner with Unsloth's dynamic 4-bit models
- [#24585](https://github.com/unslothai/unsloth/pull/24585) Studio DPO, ORPO and KTO: keep tool calls in the pairs
- [#24953](https://github.com/unslothai/unsloth/pull/24953) Studio: Auto drafts Muse Glimmer with DFlash2 on AMD ROCm like on NVIDIA
- [#25086](https://github.com/unslothai/unsloth/pull/25086) Gemma 4 E4B trains on 8 GB cards: keep the per-layer embedding table in host RAM when it does not fit
- [#25119](https://github.com/unslothai/unsloth/pull/25119) nvfp4 / mxfp4: load with 1.1 GiB less peak memory
- [#25049](https://github.com/unslothai/unsloth/pull/25049) Windows API smoke: stop Studio without a kill from Git Bash
- [#24958](https://github.com/unslothai/unsloth/pull/24958) Studio: faster CPU-only Gemma-4-26B with three llama.cpp CPU switches
- [#25037](https://github.com/unslothai/unsloth/pull/25037) Studio: let Muse Glimmer read small print in large pictures
- [#25079](https://github.com/unslothai/unsloth/pull/25079) Studio: MOSS-Image pictures 1.7 times faster on a T4
- [#25069](https://github.com/unslothai/unsloth/pull/25069) Studio: turn CPU-computed experts off by default on ROCm
- [#25012](https://github.com/unslothai/unsloth/pull/25012) Studio: keep small Inkling-2-Mini files from reading the wrong expert weights in the expert cache
- [#25111](https://github.com/unslothai/unsloth/pull/25111) Studio: do not set LLAMA_MOE_CACHE_INGRAPH_MAPPED for Qwen4
- [#25030](https://github.com/unslothai/unsloth/pull/25030) Block CUDA graphs: short finetuning runs no longer lose time, long runs start faster
- [#24772](https://github.com/unslothai/unsloth/pull/24772) Studio: install the mslk that xFormers needs, and stop the startup warning when it is missing
- [#25046](https://github.com/unslothai/unsloth/pull/25046) Finished training no longer ends in an out of memory error on small GPUs (int8 LoRA base)
- [#24942](https://github.com/unslothai/unsloth/pull/24942) Studio GRPO: retain assistant reasoning in prompt history
- [#25070](https://github.com/unslothai/unsloth/pull/25070) Block CUDA graphs: no bucket padding where automatic graphs can never turn on
- [#25008](https://github.com/unslothai/unsloth/pull/25008) FastModel: load a LoRA that was trained on a CPU or with text_only into the full vision model
- [#25101](https://github.com/unslothai/unsloth/pull/25101) offload_layers "auto": make room for a GGUF output head decoded after the load
- [#25018](https://github.com/unslothai/unsloth/pull/25018) Linux x86_64: new installs get PyTorch 2.14.1
- [#25102](https://github.com/unslothai/unsloth/pull/25102) Fix wrong image token marks in vision GRPO (Gemma 3) and vision RLOO for the shorter prompts of a batch
- [#25042](https://github.com/unslothai/unsloth/pull/25042) Studio: train datasets that mix chat messages and plain text in prompt and completion
- [#25083](https://github.com/unslothai/unsloth/pull/25083) Studio: move the vision projector to the CPU when it would take most of the context
- [#24810](https://github.com/unslothai/unsloth/pull/24810) Studio GRPO: fix numeric rewards for fractions followed by a comma
- [#25061](https://github.com/unslothai/unsloth/pull/25061) Fix OnlineDPO, XPO and Nash-MD on transformers 5 with TRL 0.27 or older
- [#24892](https://github.com/unslothai/unsloth/pull/24892) Check every expert before reusing the stacked MoE weights
- [#24986](https://github.com/unslothai/unsloth/pull/24986) Studio: render Ideogram 4 nf4 on 12 GB cards instead of running out of memory
- [#24992](https://github.com/unslothai/unsloth/pull/24992) Studio: Stop ends an image request during prompt and reference encoding
- [#24946](https://github.com/unslothai/unsloth/pull/24946) Studio: MiniMax-H3 video asks for the system RAM it really uses when every part is on the GPU
- [#24970](https://github.com/unslothai/unsloth/pull/24970) LoRA GGUF export: give Qwen configs without an MTP layer count one
- [#25059](https://github.com/unslothai/unsloth/pull/25059) Train nvfp4 and mxfp4 with offloaded layers, and place them by their 4-bit size
- [#24960](https://github.com/unslothai/unsloth/pull/24960) Studio: FLUX.3 klein INT8 renders 8% faster on RTX 40 cards with fused kernels
- [#24991](https://github.com/unslothai/unsloth/pull/24991) Studio: Stop during the LTX-2.5 prompt encode is quick and keeps the encoder running
- [#25045](https://github.com/unslothai/unsloth/pull/25045) Studio: show library thumbnails of portrait phone clips upright
- [#24990](https://github.com/unslothai/unsloth/pull/24990) Studio: say that MiniMax-H3 GGUF does not fit in RAM before downloading 34 GB
- [#24987](https://github.com/unslothai/unsloth/pull/24987) Studio on Apple Silicon: keep the Detailer's face fix instead of dropping it
- [#24968](https://github.com/unslothai/unsloth/pull/24968) Studio GRPO: find the expected_answer column of OpenMathReasoning
- [#24961](https://github.com/unslothai/unsloth/pull/24961) Studio: tell the user when a damaged model file was refused at load
- [#25078](https://github.com/unslothai/unsloth/pull/25078) Adapters trained with trainable_token_indices on added tokens load again for Gemma 4, Ministral 3 and other vision-class models
- [#25104](https://github.com/unslothai/unsloth/pull/25104) Fix PRMTrainer losing its newline step separator
- [#24929](https://github.com/unslothai/unsloth/pull/24929) Studio: start long image and audio replies early so the browser does not send the run again
- [#25036](https://github.com/unslothai/unsloth/pull/25036) QLoRA on 8 GB cards: use the faster int8 base when it fits, on as many layers as fit
- [#25077](https://github.com/unslothai/unsloth/pull/25077) BERT classifiers: batched predictions match single ones again (right padding is kept)
- [#25029](https://github.com/unslothai/unsloth/pull/25029) Studio: 4-bit image models render 3x to 7x faster on T4 and RTX 20 cards
- [#25009](https://github.com/unslothai/unsloth/pull/25009) Studio: lend the KV tail only on launches where the decode gain pays for the growth
- [#24701](https://github.com/unslothai/unsloth/pull/24701) Studio: train human and gpt turns in chat datasets with role and content
- [#25068](https://github.com/unslothai/unsloth/pull/25068) Studio: scale the diff preview in the side panel announcement with the UI font size
- [#25074](https://github.com/unslothai/unsloth/pull/25074) Multi-GPU refusals name the nearest supported layout
- [#24974](https://github.com/unslothai/unsloth/pull/24974) Studio: treat a Radeon card as discrete on Vulkan when an integrated GPU sits beside it
- [#25084](https://github.com/unslothai/unsloth/pull/25084) Packed GGUF / MXFP4: adding a LoRA adapter works with swapped layers and decodes no base weights
- [#24998](https://github.com/unslothai/unsloth/pull/24998) Studio: keep a reasoning model on the GPU at one slot before spilling it at the 32K floor
- [#25058](https://github.com/unslothai/unsloth/pull/25058) Studio: phone HDR videos keep their brightness and colours when a model reads them
- [#24983](https://github.com/unslothai/unsloth/pull/24983) Windows Arm64 installer: stay on the newest PyTorch that has a flash-attn build
- [#24936](https://github.com/unslothai/unsloth/pull/24936) Studio: let a custom llama.cpp use the system CUDA runtime when torch's is too old for it
- [#25038](https://github.com/unslothai/unsloth/pull/25038) Studio: stop unsure MTP drafts on Mac for faster replies
- [#24700](https://github.com/unslothai/unsloth/pull/24700) Studio DPO, ORPO and KTO: keep the input column of Alpaca rows
- [#22602](https://github.com/unslothai/unsloth/pull/22602) Studio: price FLUX.3 FP8 repos beside chat on AMD APUs
- [#24834](https://github.com/unslothai/unsloth/pull/24834) Studio GRPO: compare against the first answer of QA answer lists and dicts
- [#24091](https://github.com/unslothai/unsloth/pull/24091) Llama / Qwen3 / Mistral: accept a caller's past_key_values in generate() again on transformers 5.24+ (#497), and in a manual decode step
- [#24945](https://github.com/unslothai/unsloth/pull/24945) Studio: load MiniMax-H3 video on 64 GB unified memory by reading its text encoder from the file
- [#24982](https://github.com/unslothai/unsloth/pull/24982) MoE LoRA: default targets train all expert weights on Zaya and Muse Spark
- [#25076](https://github.com/unslothai/unsloth/pull/25076) Merged Gemma 3, Ministral 3 and Qwen2.5-VL exports keep an lm_head or embedding that was trained on its own
- [#24962](https://github.com/unslothai/unsloth/pull/24962) Studio: let the MoE CPU workers move between CPUs
- [#25005](https://github.com/unslothai/unsloth/pull/25005) Studio INT8 on RTX 30 cards: one fast kernel from the first image, no timing races at the first start
- [#25056](https://github.com/unslothai/unsloth/pull/25056) Studio: a request for several GGUF pictures uses both cards
- [#25044](https://github.com/unslothai/unsloth/pull/25044) Studio: an uploaded MPEG or FLV file no longer crashes the server
- [#24938](https://github.com/unslothai/unsloth/pull/24938) Studio: do not refuse the first image when its load ends during the wait
- [#25108](https://github.com/unslothai/unsloth/pull/25108) GRPO / RLOO: one BOS for prompts already rendered with the chat template
- [#25041](https://github.com/unslothai/unsloth/pull/25041) Studio GRPO: keep the context column with the question
- [#24926](https://github.com/unslothai/unsloth/pull/24926) Studio: load 4-bit bitsandbytes image models on 12 GB and 16 GB cards
- [#24941](https://github.com/unslothai/unsloth/pull/24941) Studio MiniMax-H3: re-time a near tie between the two QK-norm kernels before storing it
- [#24979](https://github.com/unslothai/unsloth/pull/24979) Studio: use the fast int8 build of MOSS-Image on a T4 computer with 31 GB of RAM
- [#24924](https://github.com/unslothai/unsloth/pull/24924) Studio: save every video family's clips as tagged BT.709
- [#25039](https://github.com/unslothai/unsloth/pull/25039) Studio: use the ROCm llama.cpp build on a single R9700
- [#25053](https://github.com/unslothai/unsloth/pull/25053) Save LoRA on MoE experts for stock vLLM and SGLang servers
- [#24836](https://github.com/unslothai/unsloth/pull/24836) Studio: write TensorBoard logs to the chosen folder on transformers 5
- [#25014](https://github.com/unslothai/unsloth/pull/25014) Studio: the first FLUX.3 klein image after a load is 0.7 s faster
- [#25064](https://github.com/unslothai/unsloth/pull/25064) Studio: keep the ROCm download's own rocBLAS kernels on Windows
- [#25065](https://github.com/unslothai/unsloth/pull/25065) Studio: keep NemoChonk's MTP drafter on llama.cpp releases from a newer base
- [#25028](https://github.com/unslothai/unsloth/pull/25028) Studio: keep at least 1 GiB VRAM free for DFlash beside the expert cache on one CUDA card
- [#24874](https://github.com/unslothai/unsloth/pull/24874) Studio frontend: bump mammoth to 1.12.3
- [#25057](https://github.com/unslothai/unsloth/pull/25057) Transformers 5: dataset preparation 3x to 4x faster for Gemma and Qwen tokenizers
- [#25062](https://github.com/unslothai/unsloth/pull/25062) Inkling-2-Mini: 4096-token training fits a 24 GB card, 8% lower peak memory at 2048
- [#25075](https://github.com/unslothai/unsloth/pull/25075) Backend tests: two time limits no longer fail on a slow CI runner
- [#25000](https://github.com/unslothai/unsloth/pull/25000) Studio: share the code the three dictation recorders repeated
- [#24623](https://github.com/unslothai/unsloth/pull/24623) fix(int4): preserve current `_int4_dtype` in `Int4PackedLinear._apply`
- [#24939](https://github.com/unslothai/unsloth/pull/24939) Studio: Qwen-Image-2.1 reads the published INT8 file on Radeon RX 9000 cards
- [#24829](https://github.com/unslothai/unsloth/pull/24829) Fix AdamW4bit loading non-contiguous 32-bit moments and 8-bit codes
- [#24996](https://github.com/unslothai/unsloth/pull/24996) 4-bit AdamW and AdamWBF16: keep MoE expert LoRA in bfloat16, 0.9 GB less peak memory
- [#24993](https://github.com/unslothai/unsloth/pull/24993) LoRA GGUF export: support expert LoRA on Granite MoE, GLM-4 MoE and Nemotron-H
- [#24947](https://github.com/unslothai/unsloth/pull/24947) Studio: do not hang when clean-up code logs while a log lock is held
- [#24937](https://github.com/unslothai/unsloth/pull/24937) Rebuild a kept 4-bit decode launch when any quantization tensor is replaced
- [#25013](https://github.com/unslothai/unsloth/pull/25013) Tests: catch up with the import, encoding and prompt queue changes
- [#24994](https://github.com/unslothai/unsloth/pull/24994) Studio: Fix Granite 4 hybrid LoRA GGUF export on Mac with transformers 5
- [#24999](https://github.com/unslothai/unsloth/pull/24999) Backend tests: stop two checks depending on log settings and the clock
- [#24935](https://github.com/unslothai/unsloth/pull/24935) Studio: read BT.2020 and full-range clips in their own colours
- [#24863](https://github.com/unslothai/unsloth/pull/24863) chore(studio): support mlx-vlm 0.8.6 and raise the ceiling
- [#24969](https://github.com/unslothai/unsloth/pull/24969) LoRA GGUF export: write the fused-name LoRA for Qwen3.5-MoE too
- [#24944](https://github.com/unslothai/unsloth/pull/24944) Pinned-symbol tests: fetch a cut download again instead of failing
- [#24641](https://github.com/unslothai/unsloth/pull/24641) Studio: GGUF GPU picker and manual tensor split on --no-torch NVIDIA installs
- [#24965](https://github.com/unslothai/unsloth/pull/24965) Frontend CI: stop two browser checks failing on a slow runner
- [#24885](https://github.com/unslothai/unsloth/pull/24885) Studio: stop a video from holding up every other chat
- [#24884](https://github.com/unslothai/unsloth/pull/24884) Studio: describe knowledge base images with models that always think
- [#24923](https://github.com/unslothai/unsloth/pull/24923) Studio: stop the prompt queue losing or stranding prompts, and add a queue header
- [#24902](https://github.com/unslothai/unsloth/pull/24902) Studio: stop hidden recordings, keep failed dictations, and use custom spellings in Qwen3-ASR
- [#24570](https://github.com/unslothai/unsloth/pull/24570) Side panel: To-dos, Activity, Files, Edits, Side chat and Research views
- [#24850](https://github.com/unslothai/unsloth/pull/24850) Studio: let chat create images with custom models, even after the image model is unloaded
- [#24951](https://github.com/unslothai/unsloth/pull/24951) Backend tests: stop installing transformers from PyPI in the sidecar routing tests
- [#24838](https://github.com/unslothai/unsloth/pull/24838) Studio: offer sign-in for login apps imported from an MCP config file
- [#24904](https://github.com/unslothai/unsloth/pull/24904) Studio: list LoRA adapters downloaded from Model Hub in Run settings
- [#24875](https://github.com/unslothai/unsloth/pull/24875) Studio: make MCP servers imported from other apps work
- [#24857](https://github.com/unslothai/unsloth/pull/24857) Studio: ask again after an app's address or account changes
- [#24854](https://github.com/unslothai/unsloth/pull/24854) Studio: keep connected app keys out of the server log
- [#24876](https://github.com/unslothai/unsloth/pull/24876) Studio: stop API keys from reading app tokens, importing from other apps or opening sign-in windows
- [#24888](https://github.com/unslothai/unsloth/pull/24888) Studio: give a hand-picked drafter the same context as Auto
- [#24833](https://github.com/unslothai/unsloth/pull/24833) Studio: Park the native browser page behind modal dialogs
- [#24949](https://github.com/unslothai/unsloth/pull/24949) Fix OpenRouter 400 errors for Mistral 5 Nano and Flash
- [#24879](https://github.com/unslothai/unsloth/pull/24879) Studio: let API keys use selected connected models
- [#24889](https://github.com/unslothai/unsloth/pull/24889) Studio: pick default sampling from the model's name, not its folder
- [#24849](https://github.com/unslothai/unsloth/pull/24849) Studio: stop stretching tool images in chat, and open tool and generated images in the viewer
- [#24896](https://github.com/unslothai/unsloth/pull/24896) Studio chat: keep a chat's model in that chat and stop the composer jump on a model pick
- [#24886](https://github.com/unslothai/unsloth/pull/24886) Studio: keep stop strings out of thinking that cannot be turned off
- [#24887](https://github.com/unslothai/unsloth/pull/24887) Studio: apply stop strings to the answer when a client sends tools
- [#24839](https://github.com/unslothai/unsloth/pull/24839) Studio: fix the Roblox Studio switch in Connected apps
- [#24906](https://github.com/unslothai/unsloth/pull/24906) Unsloth: show what the reply is doing on the scroll to bottom button
- [#24932](https://github.com/unslothai/unsloth/pull/24932) Backend tests: stop repeating the same work in the g-l shard
- [#24869](https://github.com/unslothai/unsloth/pull/24869) Keep Studio's MCP prompt prefix stable on Strata and llama.cpp connections
- [#24927](https://github.com/unslothai/unsloth/pull/24927) Studio: open the full model list when a picker has no thinking controls
- [#24858](https://github.com/unslothai/unsloth/pull/24858) Studio: fail a scheduled task when one of its selected apps is missing
- [#24928](https://github.com/unslothai/unsloth/pull/24928) Unsloth: open long pastes in the side panel, and keep their formatting
- [#24913](https://github.com/unslothai/unsloth/pull/24913) Studio int8: start the CUTLASS race after the load when the RTX 30 Triton check wins
- [#24910](https://github.com/unslothai/unsloth/pull/24910) Studio: Stop during MiniMax-H3 prompt and reference encoding
- [#24830](https://github.com/unslothai/unsloth/pull/24830) Refresh the image gallery when generation goes idle before the POST returns
- [#24912](https://github.com/unslothai/unsloth/pull/24912) Studio: Let Cancel stop a queued MiniMax-H3 clip while its reference video is prepared
- [#24851](https://github.com/unslothai/unsloth/pull/24851) Studio: show the apps that are on past the + menu's first five
- [#24800](https://github.com/unslothai/unsloth/pull/24800) Studio: count a parallel tool batch's pending calls as one message
- [#24919](https://github.com/unslothai/unsloth/pull/24919) Studio: keep renewing saved connected-app sign-ins on fastmcp 4.2.11
- [#24911](https://github.com/unslothai/unsloth/pull/24911) Studio: Read full-range MiniMax-H3 reference videos at their tagged range
- [#24893](https://github.com/unslothai/unsloth/pull/24893) Studio: let a stopped image request leave the sd.cpp / MLX engine wait
- [#24903](https://github.com/unslothai/unsloth/pull/24903) Studio: keep an idle batch compile in flight until its result is recorded
- [#24900](https://github.com/unslothai/unsloth/pull/24900) Studio: read BT.709 clips in their own colours and keep colour tags in WebM export
- [#24914](https://github.com/unslothai/unsloth/pull/24914) RAG upload CI: install jinja2 and show why a caption came back empty
- [#18352](https://github.com/unslothai/unsloth/pull/18352) Studio: keep llama.cpp's --fit inside RAM on a paged Windows ROCm APU
- [#24908](https://github.com/unslothai/unsloth/pull/24908) Backend tests: check every context fit instead of counting call sites
- [#24895](https://github.com/unslothai/unsloth/pull/24895) Studio: stop the Working... glint from redrawing the page while a reply is pending
- [#24909](https://github.com/unslothai/unsloth/pull/24909) Studio: turn shared draft compute buffers off on launches that lend KV to the expert cache
- [#24907](https://github.com/unslothai/unsloth/pull/24907) Studio: keep New chat in the sidebar on every tab
- [#24842](https://github.com/unslothai/unsloth/pull/24842) Studio: chain ngram-mod before DFlash2 for Muse Glimmer on CUDA
- [#24890](https://github.com/unslothai/unsloth/pull/24890) Fix the guard and installer tests that are red on main
- [#24894](https://github.com/unslothai/unsloth/pull/24894) Backend tests: plan shared launches on one xdist worker

#### 🐛 New Issues
- [#25071](https://github.com/unslothai/unsloth/issues/25071) [Bug] Nemochonk nano, insufficient memory to determine whether the regular expression could match the specified character sequence `feature request` `bug` 💬1
- [#25055](https://github.com/unslothai/unsloth/issues/25055) [Bug] Desktop: Disabling Vision still triggers smaller mmproj download, blocking model startup `feature request` `bug` 💬1
- [#25031](https://github.com/unslothai/unsloth/issues/25031) [Feature] ask_user: raise 120-char option limit (and 200-char question limit), allow newlines in question `feature request`
- [#25016](https://github.com/unslothai/unsloth/issues/25016) [Question] UI warning leaves non-n00b user w/o clue `feature request` `bug` 💬1
- [#24957](https://github.com/unslothai/unsloth/issues/24957) [Bug] Nvidia Nemotron Transcribe on API: prompt and diarization options are omitted `feature request` `bug` 💬1
- [#25195](https://github.com/unslothai/unsloth/issues/25195) gfx1151 FLUX Klein VAE SDPA at head_dim=512 produces corrupted images
- [#25160](https://github.com/unslothai/unsloth/issues/25160) [Feature] Add Strata engine update `feature request`
- [#25136](https://github.com/unslothai/unsloth/issues/25136) [Bug] Auto memory planning keeps GPU-sized context after CPU-only fallback `feature request` `bug`
- [#25127](https://github.com/unslothai/unsloth/issues/25127) [Feature] Studio: limit GPU use on Macs to control heat `feature request`
- [#25096](https://github.com/unslothai/unsloth/issues/25096) [Feature] Add support and make GGUFs for London UK Lab Neuphonic NeuTTS Mini-1 + Watermarking by Meta for Safety `feature request`
- [#25043](https://github.com/unslothai/unsloth/issues/25043) [Feature] Permission rules: ask only for risky actions, and remember allowed commands per project `feature request`
- [#25040](https://github.com/unslothai/unsloth/issues/25040) [Feature] Expose model capabilities and reasoning levels in API `feature request`
- [#25011](https://github.com/unslothai/unsloth/issues/25011) Update to the Gigaam-v4-e2e-rnnt transcription model `feature request`
- [#25006](https://github.com/unslothai/unsloth/issues/25006) [Bug] Unsloth Desktop. Power outage during Python tool execution corrupts chats and hangs Desktop `feature request` `bug`
- [#24975](https://github.com/unslothai/unsloth/issues/24975) [Studio][Windows] Backend hangs at startup when a mapped network drive is unreachable (psutil.disk_partitions(all=True)) `feature request` `bug`
- [#24943](https://github.com/unslothai/unsloth/issues/24943) [Feature] count RAG searches in max tool calls `search_knowledge_base` `feature request`
- [#24930](https://github.com/unslothai/unsloth/issues/24930) [Bug] Gemma 3 GGUF export on Mac (MLX) and CPU writes chat control tokens as normal tokens
- [#24921](https://github.com/unslothai/unsloth/issues/24921) [Feature] Native video input with client-supplied tools in Unsloth Studio `feature request`
- [#24916](https://github.com/unslothai/unsloth/issues/24916) [Feature] Custom model display names in Unsloth Studio `feature request`
- [#24905](https://github.com/unslothai/unsloth/issues/24905) [Feature] Add Radiance as an Optional Inference Engine (Highly optimized engine for AMD cards) `feature request`

#### 🔒 Closed Issues
- [#20480](https://github.com/unslothai/unsloth/issues/20480) [Bug] Inkling-2-Mini-GGUF crashes llama-server on Windows/ROCm with 0xC0000409 and 0xC0000374 after ~100 tokens
- [#21257](https://github.com/unslothai/unsloth/issues/21257) [Studio] Long chats: ~60-90 s before every new message while the whole history is token-counted again
- [#24554](https://github.com/unslothai/unsloth/issues/24554) [Bug] chat completion api, system role message sent at end of lit missing and sent to the beginning
- [#24578](https://github.com/unslothai/unsloth/issues/24578) [Bug] Linux desktop: pasting a file copied in a file manager (Dolphin) silently does nothing; pasted image data works
- [#24822](https://github.com/unslothai/unsloth/issues/24822) [Bug] `fast_dequantize` and `fast_gemv` cached NF4 plans miss `offset` / `state2` / `code` / `absmax.data_ptr()` changes
- [#24825](https://github.com/unslothai/unsloth/issues/24825) [Bug] `AdamW4bit._load_dense()` keeps non-contiguous strides on `exp_avg` / `exp_avg_sq`, corrupting `step()`
- [#24824](https://github.com/unslothai/unsloth/issues/24824) [Bug] `remote_moe_shims._grouped_experts()` only checks `experts[0]` and serves stale weights if `experts[1:]` change
- [#24685](https://github.com/unslothai/unsloth/issues/24685) [Bug] Metal memory estimator overestimates memory by ~11.52 GB when attaching a 22 MB LoRA to Qwen4-35B-A3B
- [#22649](https://github.com/unslothai/unsloth/issues/22649) [Bug] Manual --tensor-split silently dropped on hosts where studio venv lacks torch, and no UI path to set it when the "GPUs" section is hidden
- [#24862](https://github.com/unslothai/unsloth/issues/24862) [Bug] External connections: per-message MCP matches are appended to the tool block, so the whole prompt is read again on a new turn

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,265 · **Open issues:** 454 · **Last push:** <1h ago

On December 23, 2026, there were no new releases for AIBrix, but several important pull requests were merged. Notable updates include a refactor in Gateway, retiring the 100 ms Redis pod snapshot sync, and a fix for multipart error content type and HTTP 413 diagnostics in the gateway. Additionally, a new feature was added to weight media URL parts in prefix-cache routing, and a build metric labels improvement was implemented. Among the newly opened issues, the most concerning is #3974, which reports that an interrupted multi-file model download is erroneously marked as complete and fails to resume.

#### ✅ Merged PRs
- [#3985](https://github.com/vllm-project/aibrix/pull/3985) [CI] Poll roleset e2e waits every 250ms and skip pod grace in cleanup
- [#3973](https://github.com/vllm-project/aibrix/pull/3973) [Misc] Build metric labels without a map and pass gauge labels through
- [#3914](https://github.com/vllm-project/aibrix/pull/3914) [Feat] Weight media URL parts in prefix-cache routing
- [#3944](https://github.com/vllm-project/aibrix/pull/3944) [Refactor][Gateway] Retire the 100 ms Redis pod snapshot sync
- [#3976](https://github.com/vllm-project/aibrix/pull/3976) [Bug] Fix multipart error content type and HTTP 413 diagnostics in the gateway

#### 🐛 New Issues
- [#3975](https://github.com/vllm-project/aibrix/issues/3975) [Feature][ModelClaim] Consider upgrading kvcached to v0.1.7 `kind/feature` `area/runtime` `area/modelclaim` 💬4
- [#3979](https://github.com/vllm-project/aibrix/issues/3979) [Bug] Gateway routing algorithms query engine metrics by LoRA adapter name instead of base model `area/gateway` `triage/accepted` `kind/misc` `area/kv-cache` 💬2
- [#3981](https://github.com/vllm-project/aibrix/issues/3981) [Bug] AIBrix cannot read vLLM’s request_success_total counter `kind/bug` `area/orchestration` 💬1
- [#3974](https://github.com/vllm-project/aibrix/issues/3974) [Bug] An interrupted multi-file model download is reported as downloaded and never resumes `kind/bug` `area/runtime` 💬1

#### 🔒 Closed Issues
- [#3911](https://github.com/vllm-project/aibrix/issues/3911) [Bug] Minor Gateway error response inconsistencies found during v0.9.0 regression testing
- [#3962](https://github.com/vllm-project/aibrix/issues/3962) [Bug] PD TokenLoadTracker ignores per-profile tokenLoadSessionTTLSeconds during session sweep
- [#3963](https://github.com/vllm-project/aibrix/issues/3963) [Bug] PodAutoscaler conflict tracking leaks stale target claims on retargeting and invalid specs
- [#3315](https://github.com/vllm-project/aibrix/issues/3315) PD routing fails for every request when one decode pod reports a NaN KV-cache usage or throughput

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,868 · **Open issues:** 852 · **Last push:** 2h ago

On December 23, 2026, there were no new releases for Semantic Router, but several significant developments took place in merged pull requests and new issues. Notably, PR #9126 introduced a positive authorization signal E2E test with setup-issued JWTs, enhancing security during integration. Meanwhile, PR #9688 addressed a bug preventing vllm-sr from connecting to caller-login gateways and OpenCode's stored keys, which should improve system stability. Among the new issues, #9719 raised a concern regarding the EvaluateCacheSwitch improperly counting cold turn writes against remaining turns, highlighting a potential flaw in the pricing logic that may need urgent attention.

#### ✅ Merged PRs
- [#9126](https://github.com/vllm-project/semantic-router/pull/9126) [Test] Add positive authz signal E2E with setup-issued JWTs
- [#9688](https://github.com/vllm-project/semantic-router/pull/9688) [Bug] vllm-sr connect: refuse caller-login gateways and OpenCode's stored key
- [#9272](https://github.com/vllm-project/semantic-router/pull/9272) [Docs] Add Vela 3.1 options to the model selection guide
- [#9379](https://github.com/vllm-project/semantic-router/pull/9379) [Research] Evaluate Vela 3 jailbreak classifier performance and robustness (#8061)

#### 🐛 New Issues
- [#9719](https://github.com/vllm-project/semantic-router/issues/9719) [Bug] EvaluateCacheSwitch prices the receipt's turn as recorded, so a cold turn's writes count against every remaining turn `bug` `accepted` `in-progress` `wg/mom-routing` 💬5
- [#9679](https://github.com/vllm-project/semantic-router/issues/9679) [Bug] Helm: the bundled Prometheus scrapes the Router under the wrong job, so Dashboard and Grafana show no Router metrics `accepted` `wg/enterprise-environment` 💬5
- [#9694](https://github.com/vllm-project/semantic-router/issues/9694) [Feature] Model runtime: fold vela3-fast's router adapter LoRA into its weights on CPU `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬4
- [#9708](https://github.com/vllm-project/semantic-router/issues/9708) [Bug] Dashboard search misses a stored non-ASCII capital from a lowercase query `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#9702](https://github.com/vllm-project/semantic-router/issues/9702) [Bug] Read route_diagnostics signal errors and learned signals in decision observations `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#9712](https://github.com/vllm-project/semantic-router/issues/9712) [Bug] ReMoM and Workflows loopers do not cancel remaining parallel calls when round_timeout_seconds is unset `accepted` `wg/mom-routing` 💬2
- [#9714](https://github.com/vllm-project/semantic-router/issues/9714) [Bug] InMemoryCache.FindExact can delete a freshly written entry after dropping RLock `accepted` `wg/data-plane-networking` 💬2
- [#9713](https://github.com/vllm-project/semantic-router/issues/9713) [Bug] FuseScores panics on nil config and hybrid search mutates caller HybridSearchConfig in place `accepted` `wg/data-plane-networking` 💬2
- [#9723](https://github.com/vllm-project/semantic-router/issues/9723) [Bug] RSI never_change misses changes that add, remove or reorder decisions `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#9674](https://github.com/vllm-project/semantic-router/issues/9674) [Test] Check the replica ejection cap when multiple replicas reach the timeout threshold concurrently `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9695](https://github.com/vllm-project/semantic-router/issues/9695) [Feature] Model runtime: let vela3 decisions hit the result cache across tool-loop steps `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬1
- [#9737](https://github.com/vllm-project/semantic-router/issues/9737) [Feature] Add an observe-only next-call length and time estimator `enhancement` `accepted` `wg/mom-routing` 💬1
- [#9699](https://github.com/vllm-project/semantic-router/issues/9699) [Bug] A connect preview can print an inline header credential whole `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬1
- [#9766](https://github.com/vllm-project/semantic-router/issues/9766) [Bug] Deprecated capture_personal_data in agent replay configs breaks Router Contracts CI `needs-acceptance` `wg/evaluation-quality`
- [#9741](https://github.com/vllm-project/semantic-router/issues/9741) [Feature] Support NVIDIA Dynamo frontend metrics for model selection `needs-acceptance` `wg/mom-routing`
- [#9718](https://github.com/vllm-project/semantic-router/issues/9718) [Perf] Decode each Chat stream chunk's content once `needs-acceptance` `wg/data-plane-networking`
- [#9706](https://github.com/vllm-project/semantic-router/issues/9706) [Feature] Export llm_signal_errors_total Prometheus counter by signal and reason `enhancement` `needs-acceptance` `wg/mom-routing`
- [#9704](https://github.com/vllm-project/semantic-router/issues/9704) [Feature] Surface outcome and per-model error reason breakdowns in Metrics `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem`

#### 🔒 Closed Issues
- [#4670](https://github.com/vllm-project/semantic-router/issues/4670) [Research] Instrument classifier bench for per-head correctness logging
- [#5476](https://github.com/vllm-project/semantic-router/issues/5476) [Bug] Operator reports success when SemanticRouter status update fails
- [#9523](https://github.com/vllm-project/semantic-router/issues/9523) [Bug] Ignore .sr-bench/ runtime artifacts in .gitignore
- [#9661](https://github.com/vllm-project/semantic-router/issues/9661) [Bug] Recipe Preview fails on every recipes/ PR: d3-mini needs 18.9 GiB on a 16 GB runner
- [#9292](https://github.com/vllm-project/semantic-router/issues/9292) [Bug] vllm-sr connect: refuse caller-login gateways and OpenCode's stored key
- [#9102](https://github.com/vllm-project/semantic-router/issues/9102) [Feature] Enable batch-invariant RMSNorm on ROCm
- [#9490](https://github.com/vllm-project/semantic-router/issues/9490) [Test] Cover least-request tie-breaking between distinct endpoints
- [#9475](https://github.com/vllm-project/semantic-router/issues/9475) [Bug] /v1/images/edits refuses the multipart requests OpenAI SDKs send
- [#9474](https://github.com/vllm-project/semantic-router/issues/9474) [Bug] A Builder or DSL replace deploy drops recipe, decision and model fields the DSL cannot state
- [#9473](https://github.com/vllm-project/semantic-router/issues/9473) [Bug] A recipe PUT with entrypoints drops each entrypoint's client_auth and other options
- [#7580](https://github.com/vllm-project/semantic-router/issues/7580) [Feature] Implement native final-stage streaming synthesis for ReMoM Looper
- [#9266](https://github.com/vllm-project/semantic-router/issues/9266) [Docs] Add Vela 3.1 options to the model selection guide
- [#9263](https://github.com/vllm-project/semantic-router/issues/9263) [Docs] Complete the catalog-backed text-to-image recipe example
- [#9664](https://github.com/vllm-project/semantic-router/issues/9664) [Bug] sr-bench fault summary order changes when the service restarts

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*