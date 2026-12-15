# 📡 AI Ecosystem Digest — 2026-12-16

> Generated 2026-12-15 16:25 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,346 | 31 | 1 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 138,621 | 27 | 2 | 48 | 6 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,994 | 0 | 0 | 4 | 2 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,579 | 5 | 1 | 0 | 5 |
| [OpenCode](https://github.com/anomalyco/opencode) | 233,278 | 32 | 19 | 19 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,397 | 20 | 29 | 3 | 6 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,232 | 269 | 174 | 163 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 272,774 | 24 | 3 | 11 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,880 | 60 | 19 | 27 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,872 | 41 | 34 | 11 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,269 | 19 | 7 | 62 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 190,251 | 10 | 3 | 2 | 1 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,075 | 17 | 50 | 10 | 2 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,153 | 29 | 11 | 93 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,251 | 2 | 2 | 10 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,713 | 26 | 17 | 6 | 0 |

---

## ✨ Highlights

- **GitHub Copilot CLI** released [v1.0.127](https://github.com/github/copilot-cli/releases/tag/v1.0.127), featuring several incremental updates.
- **OpenAI Codex** merged [PR #68252](https://github.com/openai/codex/pull/68252) to align unified exec start times across Windows sandbox backends.
- **vLLM** merged [PR #68105](https://github.com/vllm-project/vllm/pull/68105) to enable automatic checkpoint prefetch on WekaFS.
- **Claude Code** opened new issue [#117390](https://github.com/anthropics/claude-code/issues/117390) regarding token usage reporting, accumulating 2 comments.
- **LiteLLM**'s new issue [#58751](https://github.com/BerriAI/litellm/issues/58751) about a timeout error gained significant attention with 12 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,346 · **Open issues:** 12,219 · **Last push:** 13h ago

On December 16, 2026, Claude Code released version 2.1.347, introducing the beta feature `/eval-builder` for testing the impact of `/code-review` on past pull requests for paid plans. This version also included a new prompt to permit actions blocked in auto mode and enhancements for prompts in both the VS Code extension and background sessions. Although no pull requests were merged, several critical new issues were reported, notably issue #117390, where Claude fails to report user token usage and credit balance, a long-standing request. Other significant issues included bugs related to repeated questioning in established sessions and problems with the content filter blocking safety data sheets.

#### 🚀 New Releases
- [v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347) v2.1.347

#### 🐛 New Issues
- [#117390](https://github.com/anthropics/claude-code/issues/117390) Claude cannot report the user's token usage or credit balance, despite a standing request to do so after every task 💬2
- [#117349](https://github.com/anthropics/claude-code/issues/117349) [MODEL] Rebuilds the same thing and re-asks the same question many times across sessions `bug` `area:model` `memory` 💬2
- [#117549](https://github.com/anthropics/claude-code/issues/117549) [BUG] Agent `isolation: "worktree"` asks for approval again on an already-trusted folder, and the agent reads the denial as the user's decision `bug` `platform:macos` `area:agents` `area:permissions` 💬1
- [#117536](https://github.com/anthropics/claude-code/issues/117536) Model writes a `Co-Authored-By: Claude` trailer into subagent briefs although `attribution.commit` is empty `bug` `platform:windows` `area:model` `area:agents` 💬1
- [#117284](https://github.com/anthropics/claude-code/issues/117284) [BUG] Screen reader mode: headings and quotes now spelled out (“heading level 2”), regression for braille users `enhancement` `platform:windows` `area:tui` `area:a11y` 💬1
- [#117461](https://github.com/anthropics/claude-code/issues/117461) [Bug] Content filter blocks drafting of safety data sheets (SDS) `bug` `platform:macos` `area:model` 💬1
- [#117557](https://github.com/anthropics/claude-code/issues/117557) [BUG] Animated icon when opening a fresh session in the "new look" of the VS code extension is distracting `bug` `platform:windows` `area:a11y` `area:ide`
- [#117556](https://github.com/anthropics/claude-code/issues/117556) Session migration can't be undone, and the in-chat "move to project" picker doesn't distinguish between Cowork projects and the new Claude Code projects `bug` `platform:windows` `area:cowork` `area:desktop`
- [#117555](https://github.com/anthropics/claude-code/issues/117555) [BUG] Claude keeps asking for permission/confirmation on work the user already asked for `bug` `platform:macos` `area:model` `area:permissions`
- [#117554](https://github.com/anthropics/claude-code/issues/117554) Ich hätte gerne die Möglichkeit, Ordner oder Projekte anzulegen, in denen alles… `enhancement`
- [#117553](https://github.com/anthropics/claude-code/issues/117553) [BUG] Auto mode escalates routine Bash cleanup to phone approvals: unreadable multi-KB scripts, no reason or description shown `bug` `platform:macos` `area:permissions` `area:desktop`
- [#117552](https://github.com/anthropics/claude-code/issues/117552) Problem report `bug` `needs-info`
- [#117551](https://github.com/anthropics/claude-code/issues/117551) [Bug] False positives on biology-related content in diabetes-themed video game project `bug` `platform:linux` `area:model`
- [#117550](https://github.com/anthropics/claude-code/issues/117550) Prompt typed in one project was delivered to an old background job in a different folder `bug` `platform:macos` `platform:vscode` `regression`
- [#117548](https://github.com/anthropics/claude-code/issues/117548) [BUG] [Ultra] Unused global weekly limit reset disappeared from Settings > Usage `invalid`
- [#117547](https://github.com/anthropics/claude-code/issues/117547) Add a way to open the current page in the OS default browser from the embedded Browser pane `enhancement` `area:desktop`
- [#117546](https://github.com/anthropics/claude-code/issues/117546) Project threads on a device go offline mid-task and do not resume, so work looks done but is not `bug` `platform:macos`
- [#117545](https://github.com/anthropics/claude-code/issues/117545) [GitHub integration] Safety filter breaks Dependabot commands the repo owner explicitly asked Claude to post `enhancement` `github-integration`
- [#117544](https://github.com/anthropics/claude-code/issues/117544) claude:// deep links don't work when clicked from inside Claude Code's own embedded Browser pane `enhancement` `platform:macos` `area:desktop`
- [#117543](https://github.com/anthropics/claude-code/issues/117543) [BUG] 언어 설정(korean)에도 채팅에 영어 진행 문장이 매일 나옴 — 막으려고 사용자가 사용량을 내야 함 `bug` `platform:macos` `area:model` `area:desktop`
- [#117542](https://github.com/anthropics/claude-code/issues/117542) the voice button is gone. I can no longer create projects with voice, which is … `bug`
- [#117541](https://github.com/anthropics/claude-code/issues/117541) [BUG] Windows desktop app: "Auto-continue when limits reset" does not resume Code-tab sessions at the reset; a session resumes only when I click on it, and a second session never arms the checkbox `bug` `platform:windows` `area:desktop`
- [#117540](https://github.com/anthropics/claude-code/issues/117540) [FEATURE] Settings UI to add, edit and monitor local MCP servers (no hand-edited JSON, visible errors, secrets out of plain text) `enhancement` `area:mcp` `area:cowork` `area:desktop`
- [#117539](https://github.com/anthropics/claude-code/issues/117539) [BUG] Cowork/Code shared-pool fails with "sequence item 7: expected str instance, coroutine found" on a large tools/list (Home Assistant MCP, /api/mcp) `bug` `has repro` `platform:macos` `area:mcp`
- [#117538](https://github.com/anthropics/claude-code/issues/117538) [FEATURE] Four gaps in auto memory, measured on a 449-entry store: no recall layer, no invalidation, silent index truncation, compliance only fixable by hacks `enhancement` `memory` `platform:wsl` `area:docs`
- [#117537](https://github.com/anthropics/claude-code/issues/117537) 84dcc96f-2a6c-4d4d-816a-16697ab74088 `bug`
- [#117535](https://github.com/anthropics/claude-code/issues/117535) Keep earlier messages visible after compacting. `enhancement` `area:tui`
- [#117534](https://github.com/anthropics/claude-code/issues/117534) Help! My project was converted from Classic to the new version and I cannot revert `invalid`
- [#117533](https://github.com/anthropics/claude-code/issues/117533) Automatic session names changed from kebab-case slugs to sentences in 2.1.345 (kebab only after plan approval) `bug` `platform:macos` `area:tui` `regression`
- [#117532](https://github.com/anthropics/claude-code/issues/117532) [FEATURE] Desktop app: draggable effort slider inside the model picker (Code tab) `enhancement` `platform:windows` `area:desktop`
- [#117531](https://github.com/anthropics/claude-code/issues/117531) [BUG] naver.com blocked in Claude in Chrome and built-in browser: Naver Blog posting, the user's main reason for subscribing, is impossible `duplicate` `platform:windows` `area:desktop` `area:chrome`

#### 🔒 Closed Issues
- [#112145](https://github.com/anthropics/claude-code/issues/112145) [Bug] Remote Control disconnects with HTTP 403 from server

### OpenAI Codex (`openai/codex`)

**Stars:** 138,621 · **Open issues:** 31,018 · **Last push:** <1h ago

On December 16, 2026, several new alpha versions of Rust were released, including rust-v0.179.0-alpha.3 through rust-v0.178.0-alpha.5.1, offering incremental improvements and bug fixes. Significant merged pull requests included enhancements to async scoring for Guardian v2, optimizations to reduce ID scans during real-time handoff cleanup, and various improvements aimed at logging and preserving settings across sandbox environments. Among the new issues reported, users are experiencing severe capacity problems in Codex, with a notable surge in complaints about the "Selected model is at capacity" error affecting various operating systems.

#### 🚀 New Releases
- [rust-v0.179.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.3) 0.179.0-alpha.3
- [rust-v0.179.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.2) 0.179.0-alpha.2
- [rust-v0.178.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.7) 0.178.0-alpha.7
- [rust-v0.178.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.6) 0.178.0-alpha.6
- [rust-v0.178.0-alpha.5.2](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5.2) 0.178.0-alpha.5.2
- [rust-v0.178.0-alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5.1) 0.178.0-alpha.5.1

#### ✅ Merged PRs
- [#68252](https://github.com/openai/codex/pull/68252) Align unified exec start times across Windows sandbox backends
- [#68246](https://github.com/openai/codex/pull/68246) Make Guardian v2 async scoring inherit sync budgeting by default
- [#68238](https://github.com/openai/codex/pull/68238) Avoid repeated ID scans during realtime handoff cleanup
- [#68237](https://github.com/openai/codex/pull/68237) Use `contains` to deduplicate `host_executable` paths
- [#68232](https://github.com/openai/codex/pull/68232) Honor Guardian review input limits and share one omission notice
- [#68229](https://github.com/openai/codex/pull/68229) Budget Guardian inbox evidence alongside the pending action
- [#68227](https://github.com/openai/codex/pull/68227) Deliver each Guardian v3 inbox post as a separate reviewer input
- [#68225](https://github.com/openai/codex/pull/68225) Log sandbox violations directly from denials and blocked requests
- [#68224](https://github.com/openai/codex/pull/68224) Cache thread ID strings when sorting stage 1 memory outputs
- [#68222](https://github.com/openai/codex/pull/68222) Generate the fallback thread ID only when the session ID is absent
- [#68198](https://github.com/openai/codex/pull/68198) Separate sandbox denial detection from diagnostic recording
- [#68167](https://github.com/openai/codex/pull/68167) Preserve nested `guardianv2` settings across boolean overrides
- [#68162](https://github.com/openai/codex/pull/68162) Use bracketed paste for `/quit` in the late DA1 mouse report test
- [#68147](https://github.com/openai/codex/pull/68147) Tag executor skill catalog metrics by discovery version
- [#68119](https://github.com/openai/codex/pull/68119) Preserve `--approve-for-me` when leaving the resume picker with Esc
- [#68111](https://github.com/openai/codex/pull/68111) Read subagent media attachments through the sender's executor
- [#68109](https://github.com/openai/codex/pull/68109) Queue remote Guardian checkpoints before delivering review decisions
- [#68098](https://github.com/openai/codex/pull/68098) Reuse MCP tool catalogs across turns without retaining live bindings
- [#68097](https://github.com/openai/codex/pull/68097) Tie the Linux network proxy lifetime to a policy session
- [#68094](https://github.com/openai/codex/pull/68094) Add environment-scoped credential masking for context text
- [#68091](https://github.com/openai/codex/pull/68091) Accept hex color styles on Mermaid flowchart nodes
- [#68087](https://github.com/openai/codex/pull/68087) Keep tool search available on Codex model catalog misses
- [#68082](https://github.com/openai/codex/pull/68082) Open local files and reveal them in Finder from the macOS TUI sidebar
- [#68079](https://github.com/openai/codex/pull/68079) Record the launch environment in command execution analytics
- [#68072](https://github.com/openai/codex/pull/68072) Encode local plugin mentions as links in TUI prompts
- [#68071](https://github.com/openai/codex/pull/68071) Collect Git metadata with fewer subprocesses
- [#68070](https://github.com/openai/codex/pull/68070) Support supervised startup of `codex-network-proxy`
- [#68066](https://github.com/openai/codex/pull/68066) Parse and validate workspace announcements in managed requirements
- [#68060](https://github.com/openai/codex/pull/68060) Park the hidden cursor above the approval footer to avoid IME scrolling
- [#68058](https://github.com/openai/codex/pull/68058) Remove unused Landlock filesystem enforcement from the Linux sandbox
- [#68057](https://github.com/openai/codex/pull/68057) Enable live palette notifications in iTerm2 and Herdr panes
- [#68053](https://github.com/openai/codex/pull/68053) Include `originator` in Responses API client metadata
- [#68050](https://github.com/openai/codex/pull/68050) Add an animated 2026 Codex recap to the TUI
- [#68048](https://github.com/openai/codex/pull/68048) Control environment context deferral per model
- [#68044](https://github.com/openai/codex/pull/68044) Use the current thread Daybreak setting for automatic goal turns
- [#68043](https://github.com/openai/codex/pull/68043) Let the standalone network proxy consult a Unix policy socket
- [#68042](https://github.com/openai/codex/pull/68042) Report remote plugin archive download failures separately from verification
- [#68038](https://github.com/openai/codex/pull/68038) Tag MCP discovery metrics with the session protocol flag and transport
- [#68036](https://github.com/openai/codex/pull/68036) Preserve sandbox restrictions across symlink aliases
- [#68032](https://github.com/openai/codex/pull/68032) Configure skill tool deferral and description length per model
- [#68030](https://github.com/openai/codex/pull/68030) Expose realtime history recovery status on `CodexThread`
- [#68029](https://github.com/openai/codex/pull/68029) Support device-local pins for Cloud tasks in the TUI
- [#68028](https://github.com/openai/codex/pull/68028) Reuse direct HTTP connections on macOS when trust settings match
- [#68027](https://github.com/openai/codex/pull/68027) Drain chunked SSE bodies after completion to allow connection reuse
- [#68026](https://github.com/openai/codex/pull/68026) Reuse the Responses HTTP connection pool within a turn
- [#68024](https://github.com/openai/codex/pull/68024) Keep remote plugin cache writes serialized and bound receipt reads
- [#68023](https://github.com/openai/codex/pull/68023) Skip unnecessary work when building app and code mode prompts
- [#68021](https://github.com/openai/codex/pull/68021) Preview shortcuts by holding modifiers in the TUI keyboard guide

#### 🐛 New Issues
- [#68096](https://github.com/openai/codex/issues/68096) Account-specific server_overloaded / "Selected model is at capacity" in Codex after incident resolved `bug` `app` `connectivity` 💬8
- [#68194](https://github.com/openai/codex/issues/68194) Codex unusable: "Selected model is at capacity" / server_overloaded, Sampling, reconnect and compaction failures — Windows, Linux; macOS won't launch `bug` `windows-os` `context` `app` 💬4
- [#68236](https://github.com/openai/codex/issues/68236) Sequrite error `bug` `app` `safety-check` 💬4
- [#68231](https://github.com/openai/codex/issues/68231) ChatGPT Work: inconsistent approval policies, missing "Approve for me" and Windows sandbox execution failure `bug` `windows-os` `sandbox` `app` 💬4
- [#68141](https://github.com/openai/codex/issues/68141) Potential false-positive policy block on ordinary local video preparation; request review of overblocking `bug` `windows-os` `sandbox` `app` 💬3
- [#68065](https://github.com/openai/codex/issues/68065) macOS Desktop App: Work Mode Unusable and Unable to Start New Conversations `bug` `app` `session` 💬3
- [#68137](https://github.com/openai/codex/issues/68137) Codex weekly usage after Chat/Work merge: 51% fewer tokens at 12% used despite lower Max effort share, plus early reset `bug` `rate-limits` `CLI` 💬2
- [#68245](https://github.com/openai/codex/issues/68245) Codex Cloud HTTP 403 Authorization Error `bug` `codex-web` `auth` 💬2
- [#68257](https://github.com/openai/codex/issues/68257) Codex 26.1212.21740 on Mac hits invalid_auth_step, network permission revoked repeatedly `bug` `auth` `rate-limits` `app` 💬1
- [#68250](https://github.com/openai/codex/issues/68250) Codex repeatedly blocks legitimate defensive security work in a local development project `bug` `model-behavior` `app` `safety-check` 💬1
- [#68248](https://github.com/openai/codex/issues/68248) [Windows][26.1212.32238] Physical desktop access unavailable from ChatGPT mobile conversation after update — clarify supported connection path `bug` `windows-os` `app` `computer-use` 💬1
- [#68241](https://github.com/openai/codex/issues/68241) error “Selected model is at capacity. Please try a different model.” occurs for every model `bug` `rate-limits` `app` 💬1
- [#68220](https://github.com/openai/codex/issues/68220) Possible false-positive safety blocks in Codex inter-thread communication `bug` `app` `safety-check` 💬1
- [#68235](https://github.com/openai/codex/issues/68235) ChatGPT Issues `bug` `model-behavior` `codex-web` `app` 💬1
- [#68255](https://github.com/openai/codex/issues/68255) [CLI TUI] Inspect full shell commands and recorded output inside compact tool groups `enhancement` `TUI` `CLI`
- [#68210](https://github.com/openai/codex/issues/68210) Annoying security messages `bug` `CLI` `safety-check`
- [#68254](https://github.com/openai/codex/issues/68254) Skydive Control computer repeatedly fails to start voice on macOS `bug` `app` `connectivity` `computer-use`
- [#68253](https://github.com/openai/codex/issues/68253) Codex App refuses to compose original music on one account, citing a hidden "system-level instruction" not present in the session context `bug` `model-behavior` `app`
- [#68251](https://github.com/openai/codex/issues/68251) [Windows ChatGPT desktop][26.1212.32238] Project Sources and Add sources not found on desktop; same project shows four sources on Android `bug` `windows-os`
- [#68249](https://github.com/openai/codex/issues/68249) Resuming a session recorded by 0.166.0 fails on 0.177.4: duplicates tool name 'exec' (persisted additional_tools) `bug` `CLI` `session`
- [#68247](https://github.com/openai/codex/issues/68247) [Windows][26.1212.32238] Cannot locate the Codex view after Dec 15 update; Alt+3 opens third chat `bug` `windows-os` `app`
- [#68244](https://github.com/openai/codex/issues/68244) Codex CLI is broken in windows terminal `bug` `windows-os` `TUI` `CLI`
- [#68243](https://github.com/openai/codex/issues/68243) Windows Desktop ignores integrated GPU preferences and reaches 60% dGPU utilization during chat scrolling `bug` `windows-os` `app` `performance`
- [#68242](https://github.com/openai/codex/issues/68242) [macOS][Skydive] Screen-recording permission prompt loops; ~500 ScreenCaptureKit streams/min freezes all mouse input until forced restart `bug` `app` `computer-use` `performance`
- [#68240](https://github.com/openai/codex/issues/68240) macOS Desktop: update_running_summary rejects a single short label with a misleading length error `bug` `tool-calls` `app`
- [#68239](https://github.com/openai/codex/issues/68239) Windows desktop: add a compact Computer Use indicator that keeps Esc to stop `enhancement` `windows-os` `app` `computer-use`
- [#68234](https://github.com/openai/codex/issues/68234) Redundant Full Access confirmation when switching to Ultra reasoning effort `bug` `sandbox`

#### 🔒 Closed Issues
- [#68220](https://github.com/openai/codex/issues/68220) Possible false-positive safety blocks in Codex inter-thread communication
- [#68210](https://github.com/openai/codex/issues/68210) Annoying security messages

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,994 · **Open issues:** 864 · **Last push:** 15h ago

On December 16, 2026, Gemini CLI released v0.75.0-nightly.20261215.ga637190d5, which includes significant fixes such as improved exit code or signal display in the `list_background_processes` command and validation for base64 options and paths in command safety. Additionally, v0.74.0-preview.1 was launched, incorporating a cherry-picked patch to enhance stability. Key merged pull requests featured updates to ensure bounded sanitized subagent contexts in bug reports and communication around command safety. Notably, there were no new issues reported in the last 24 hours, indicating a stable development environment.

#### 🚀 New Releases
- [v0.75.0-nightly.20261215.ga637190d5](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261215.ga637190d5) Release v0.75.0-nightly.20261215.ga637190d5
- [v0.74.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.0-preview.1) Release v0.74.0-preview.1

#### ✅ Merged PRs
- [#30836](https://github.com/google-gemini/gemini-cli/pull/30836) fix(patch): cherry-pick 35ffa2f to release/v0.74.0-preview.0-pr-30711 to patch version v0.74.0-preview.0 and create version 0.74.0-preview.1
- [#30736](https://github.com/google-gemini/gemini-cli/pull/30736) fix(core,cli): include bounded sanitized subagent context in /bug reports
- [#30738](https://github.com/google-gemini/gemini-cli/pull/30738) fix(core): validate base64 options and paths in command safety
- [#30802](https://github.com/google-gemini/gemini-cli/pull/30802) fix(core): show either exit code or signal in list_background_processes

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,579 · **Open issues:** 2,229 · **Last push:** 3h ago

On December 15, 2026, GitHub Copilot CLI released version 1.0.127, which addressed inflated context usage estimates from the hosted tool search and ensured that projects remain accessible under the same IDs after restarting `copilot --host-environment`. The update also enhanced .NET builds with SourceLink to work seamlessly in sandboxed shell commands without relying on global Git configuration. Additionally, version 1.0.127-1 fixed an issue where queued prompts would get stuck during MCP policy refreshes while a subagent was active. Among the newly reported issues, #5766 highlighted failures in auto/Fusion sessions that reverted to using the retired "gpt-5.5" model, drawing attention to potential stability concerns in the model selection process. Overall, the day's updates notably focused on refining user experience and addressing critical functionality in the Copilot CLI.

#### 🚀 New Releases
- [v1.0.127](https://github.com/github/copilot-cli/releases/tag/v1.0.127) 1.0.127
- [v1.0.127-2](https://github.com/github/copilot-cli/releases/tag/v1.0.127-2) 1.0.127-2
- [v1.0.127-1](https://github.com/github/copilot-cli/releases/tag/v1.0.127-1) 1.0.127-1
- [v1.0.127-0](https://github.com/github/copilot-cli/releases/tag/v1.0.127-0) 1.0.127-0
- [v1.0.126](https://github.com/github/copilot-cli/releases/tag/v1.0.126) 1.0.126

#### 🐛 New Issues
- [#5767](https://github.com/github/copilot-cli/issues/5767) 400 with deepseek-flash-v4.1-1214 `triage`
- [#5766](https://github.com/github/copilot-cli/issues/5766) New sessions on auto/Fusion fail first prompt: falls back to retired "gpt-5.5" ("Model \"gpt-5.5\" is not available") `triage`
- [#5765](https://github.com/github/copilot-cli/issues/5765) Copilot CLI doesn't use a web page's WebMCP tools; it clicks through the UI instead `triage`
- [#5763](https://github.com/github/copilot-cli/issues/5763) Support control-plane authentication for isolated hosted Copilot CLI workers `area:authentication` `area:non-interactive`
- [#5762](https://github.com/github/copilot-cli/issues/5762) Deduplicate instruction files after expanding @ imports (CLAUDE.md that imports AGENTS.md loads the guide twice) `area:context-memory`

#### 🔒 Closed Issues
- [#5750](https://github.com/github/copilot-cli/issues/5750) 1.0.124: Periodic managedSettings refresh races with borrowed subagent sessions, treats outcome "Superseded" as Failed, and permanently latches policy_failed: true

### OpenCode (`anomalyco/opencode`)

**Stars:** 233,278 · **Open issues:** 4,494 · **Last push:** <1h ago

On December 16, 2026, OpenCode had a routine maintenance day with no new releases, but several important updates were merged into the codebase. Key fixes included the prevention of UTF-8 panic in HTML inline style parsing (#71365) and enhancements to desktop functionality, such as preserving button state during terminal mouse drags (#71350) and improving URL hostname retention in collapsed execute calls (#71333). Notably, the AI features were advanced with the addition of queue and step progress for xai-video alongside a DELETE cancel option (#71338). Among new issues, a significant concern arose regarding SSLHandshakeException during Android pairing through the OpenTunnel relay (#71113), which has gained immediate attention from the community.

#### ✅ Merged PRs
- [#71365](https://github.com/anomalyco/opencode/pull/71365) fix(desktop): prevent UTF-8 panic in HTML inline style parsing
- [#71356](https://github.com/anomalyco/opencode/pull/71356) refactor(desktop): bump rune pin to c0f4d22069
- [#71350](https://github.com/anomalyco/opencode/pull/71350) fix(desktop): preserve button state during terminal mouse drags
- [#71333](https://github.com/anomalyco/opencode/pull/71333) fix(tui): preserve URL hostnames in collapsed execute calls
- [#71329](https://github.com/anomalyco/opencode/pull/71329) fix(desktop): honor non-Latin browser comment shortcuts
- [#71326](https://github.com/anomalyco/opencode/pull/71326) fix(desktop): show file mentions in Review line comments
- [#71322](https://github.com/anomalyco/opencode/pull/71322) fix(core): refresh worktrees before listing them
- [#71347](https://github.com/anomalyco/opencode/pull/71347) refactor(desktop): bump rune pin to 3b4c113d62
- [#71319](https://github.com/anomalyco/opencode/pull/71319) docs(core): clarify literal matching in the grep tool
- [#71341](https://github.com/anomalyco/opencode/pull/71341) fix(desktop): coalesce and pace terminal mouse motion events
- [#71338](https://github.com/anomalyco/opencode/pull/71338) feat(ai): surface xai-video queue/step progress and wire DELETE cancel
- [#71328](https://github.com/anomalyco/opencode/pull/71328) refactor(desktop): bump rune pin to b96620364d
- [#71222](https://github.com/anomalyco/opencode/pull/71222) fix(desktop): show when a provider needs company sign-in
- [#71284](https://github.com/anomalyco/opencode/pull/71284) fix(cli-rs): port shell-mode ! gate (#71150) and gateway model loading (#71258)
- [#71223](https://github.com/anomalyco/opencode/pull/71223) fix(core): let local compaction and media settings replace Console defaults
- [#71314](https://github.com/anomalyco/opencode/pull/71314) refactor(desktop): bump rune pin to 3fe137a4d0
- [#71299](https://github.com/anomalyco/opencode/pull/71299) fix(desktop): search inside configured references in mentions
- [#71305](https://github.com/anomalyco/opencode/pull/71305) fix(tui): complete nested files in configured references
- [#71312](https://github.com/anomalyco/opencode/pull/71312) fix(desktop): refresh the agent label immediately when cycling agents

#### 🐛 New Issues
- [#71113](https://github.com/anomalyco/opencode/issues/71113) mobile: Android pairing fails with SSLHandshakeException through OpenTunnel relay (iOS connects fine) `type/bug` `version/v2` `platform/windows` `area/mobile` 💬7
- [#71332](https://github.com/anomalyco/opencode/issues/71332) Live synthetic/scheduled prompt rows disappear from TUI transcript until restart `type/bug` `area/tui` `version/v2` `platform/macos` 💬4
- [#71353](https://github.com/anomalyco/opencode/issues/71353) Вечно пишет "Лимит исчерпан". `pending close` `triaging` `type/bug` `inference/free-tier` 💬4
- [#71337](https://github.com/anomalyco/opencode/issues/71337) TUI: switching agents in an existing session picks up a model chosen in another session `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬3
- [#71307](https://github.com/anomalyco/opencode/issues/71307) desktop: tabs of deleted sessions stay forever as "Unknown Session" in the tab strip `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#71357](https://github.com/anomalyco/opencode/issues/71357) [BUG]: HTML preview stays on "Loading file…" forever when an inline style has a non-ASCII character `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#71358](https://github.com/anomalyco/opencode/issues/71358) [BUG]: Command palette and Settings search do not ignore accents (pt-BR: "configuracoes" finds nothing) `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#71352](https://github.com/anomalyco/opencode/issues/71352) bug openвход `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#71327](https://github.com/anomalyco/opencode/issues/71327) tui: typed @skill-id mention doesn't attach the skill unless picked from the popup `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#71373](https://github.com/anomalyco/opencode/issues/71373) bug `type/bug` `area/service` `version/v2` 💬1
- [#71370](https://github.com/anomalyco/opencode/issues/71370) [FEATURE]: Desktop: mouse wheel over the session tab rail to switch sessions and preview them `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#71367](https://github.com/anomalyco/opencode/issues/71367) desktop: clicking a background shell doesn't show its full command, only the first ~40 characters `type/feature` `area/desktop` `version/v2` `platform/linux` 💬1
- [#71366](https://github.com/anomalyco/opencode/issues/71366) [FEATURE]: theme: add background token for inline code (markdown.codeBackground) `type/feature` `area/tui` `version/v2` `platform/macos` 💬1
- [#71361](https://github.com/anomalyco/opencode/issues/71361) it crashed and wont open `type/bug` `area/service` `version/v2` `platform/windows` 💬1
- [#71360](https://github.com/anomalyco/opencode/issues/71360) websocket_connection_limit_reached: No response.create frame arrived in time. Reconnect and send a full request. `type/bug` `area/providers` 💬1
- [#71354](https://github.com/anomalyco/opencode/issues/71354) desktop: cannot drag Rune window from narrow title pill on macOS `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#71355](https://github.com/anomalyco/opencode/issues/71355) core: concurrent sessions show the same turn diff and Undo can delete another session’s file `type/bug` `area/sessions-storage` `version/v2` `platform/linux` 💬1
- [#71351](https://github.com/anomalyco/opencode/issues/71351) desktop: pinned sessions are not sorted by status under Group by Status `type/feature` `area/desktop` `version/v2` `platform/linux` 💬1
- [#71323](https://github.com/anomalyco/opencode/issues/71323) OpenCode desktop terminal emulator: mouse handling performance problems `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬1
- [#71343](https://github.com/anomalyco/opencode/issues/71343) desktop: stale /api/project reply drops newly added project and keeps old selection `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#71345](https://github.com/anomalyco/opencode/issues/71345) Consider integrating agy-fast speed-up patterns for opencode performance improvement `type/feature` `area/core` `version/v2` 💬1
- [#71342](https://github.com/anomalyco/opencode/issues/71342) browse: unsigned browse.exe is blocked by Windows Smart App Control during install `type/bug` `area/install-upgrade` `version/v2` `platform/windows` 💬1
- [#71340](https://github.com/anomalyco/opencode/issues/71340) TUI crashes on Android 11/Termux with "Pointer exceeds safe integer range" (tagged Bionic pointers narrowed to Number) `type/feature` `area/tui` `version/v2` `platform/android` 💬1
- [#71336](https://github.com/anomalyco/opencode/issues/71336) .opencode/tool/github-pr-search.ts hardcodes state:open and omits advertised PR metadata `type/bug` `version/v2` `platform/linux` 💬1
- [#71335](https://github.com/anomalyco/opencode/issues/71335) DeepInfra provider fails with UNABLE_TO_VERIFY_LEAF_SIGNATURE for DeepSeek V4.1 Flash 1214 `type/bug` `area/providers` `version/v2` `platform/macos` 💬1
- [#71334](https://github.com/anomalyco/opencode/issues/71334) Free quota shows as reset/exhausted without any usage `type/bug` `area/desktop` `inference/free-tier` `platform/windows` 💬1
- [#71330](https://github.com/anomalyco/opencode/issues/71330) desktop: sidebar row archive button sits off the spinner's line on hover (custom row details) `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#71325](https://github.com/anomalyco/opencode/issues/71325) [FEATURE]: Terminal emulator UX problems `type/feature` `area/desktop` 💬1
- [#71324](https://github.com/anomalyco/opencode/issues/71324) Why does it say my usage is all used up when I haven’t done anything yet, other than change the settings in the macOS app? `type/bug` `area/desktop` `inference/free-tier` `version/v2` 💬1
- [#71320](https://github.com/anomalyco/opencode/issues/71320) Free daily message limit repeatedly resets incorrectly `type/bug` `area/desktop` `inference/free-tier` `version/v2` 💬1
- [#71318](https://github.com/anomalyco/opencode/issues/71318) [FEATURE]: Desktop (Rune): expose Sources in Settings → Experimental `type/feature` `area/desktop` `platform/macos` 💬1
- [#71316](https://github.com/anomalyco/opencode/issues/71316) Implicit git push / gh pr create watches from a subagent bind to the child session and wake it after it finishes `status/repro-plausible` 💬1

#### 🔒 Closed Issues
- [#34040](https://github.com/anomalyco/opencode/issues/34040) TUI autocomplete does not list files inside configured references
- [#60768](https://github.com/anomalyco/opencode/issues/60768) worktree_list: silent empty outside a repo, and its registry disagrees with git in both directions
- [#71357](https://github.com/anomalyco/opencode/issues/71357) [BUG]: HTML preview stays on "Loading file…" forever when an inline style has a non-ASCII character
- [#71373](https://github.com/anomalyco/opencode/issues/71373) bug
- [#71361](https://github.com/anomalyco/opencode/issues/71361) it crashed and wont open
- [#71360](https://github.com/anomalyco/opencode/issues/71360) websocket_connection_limit_reached: No response.create frame arrived in time. Reconnect and send a full request.
- [#71355](https://github.com/anomalyco/opencode/issues/71355) core: concurrent sessions show the same turn diff and Undo can delete another session’s file
- [#55235](https://github.com/anomalyco/opencode/issues/55235) V2 TUI: URL truncation in tool calls hides the hostname
- [#69707](https://github.com/anomalyco/opencode/issues/69707) desktop: browser page comment shortcut ignores Russian keyboard layout
- [#57526](https://github.com/anomalyco/opencode/issues/57526) desktop: review panel line comments never suggest files for @ mentions
- [#56203](https://github.com/anomalyco/opencode/issues/56203) grep: literal:true silently disables regex operators like |
- [#71323](https://github.com/anomalyco/opencode/issues/71323) OpenCode desktop terminal emulator: mouse handling performance problems
- [#71345](https://github.com/anomalyco/opencode/issues/71345) Consider integrating agy-fast speed-up patterns for opencode performance improvement
- [#71342](https://github.com/anomalyco/opencode/issues/71342) browse: unsigned browse.exe is blocked by Windows Smart App Control during install
- [#71336](https://github.com/anomalyco/opencode/issues/71336) .opencode/tool/github-pr-search.ts hardcodes state:open and omits advertised PR metadata
- [#71334](https://github.com/anomalyco/opencode/issues/71334) Free quota shows as reset/exhausted without any usage
- [#71330](https://github.com/anomalyco/opencode/issues/71330) desktop: sidebar row archive button sits off the spinner's line on hover (custom row details)
- [#71324](https://github.com/anomalyco/opencode/issues/71324) Why does it say my usage is all used up when I haven’t done anything yet, other than change the settings in the macOS app?
- [#71320](https://github.com/anomalyco/opencode/issues/71320) Free daily message limit repeatedly resets incorrectly

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,397 · **Open issues:** 2,665 · **Last push:** <1h ago

On December 16, 2026, Qwen Code released version 0.30.2, which introduced a goal verifier feature that retains feedback until the relevant model continuation is processed, ensuring rejected completions come with their reasons. It also added a new Care Mode preset with high-contrast colors for improved accessibility. Version 0.30.1 enhanced the managed agent's approval modes for consistency across various functionalities and improved the web shell's handling of PR lineage in stacked sub-sessions. Among the merged pull requests, notable changes include the refactoring of trust precedence within the settings and a fix for allowing workspace session creation with non-default models. A critical new issue emerged regarding a CI failure linked to session loading, highlighting ongoing stability challenges in the system.

#### 🚀 New Releases
- [v0.30.2](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.2) Release v0.30.2
- [v0.30.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.1) Release v0.30.1
- [v0.29.10-nightly.20261215.96f6b408](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10-nightly.20261215.96f6b408) Release v0.29.10-nightly.20261215.96f6b408
- [sdk-typescript-v0.1.54](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.54) SDK TypeScript Release v0.1.54
- [sdk-typescript-v0.1.53](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.53) SDK TypeScript Release v0.1.53
- [desktop-v0.30.1](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.1) Qwen Code Desktop v0.30.1

#### ✅ Merged PRs
- [#20797](https://github.com/QwenLM/qwen-code/pull/20797) refactor(settings): move the trust precedence to the package
- [#20800](https://github.com/QwenLM/qwen-code/pull/20800) test(cli): move the ACP scheduled-prompt cases onto the shared loop
- [#20512](https://github.com/QwenLM/qwen-code/pull/20512) fix(web-shell): allow workspace session creation with a non-default model

#### 🐛 New Issues
- [#20613](https://github.com/QwenLM/qwen-code/issues/20613) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.boot-lease.test.ts > … > recovers through a work-poll outage when new Turn d… `status/needs-triage` `type/bug` 💬27
- [#20782](https://github.com/QwenLM/qwen-code/issues/20782) Main CI failed: Qwen Code CI — components/messages/SettingsMessage.dom.test.tsx > … > counts only ordinary rows in the Model nav badge `status/needs-triage` `type/bug` 💬11
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-15) `status/needs-triage` `scope/ci-cd` 💬7
- [#20766](https://github.com/QwenLM/qwen-code/issues/20766) Release Failed for v0.30.2 on 2026-12-15 `type/bug` `autofix/skip` 💬5
- [#20646](https://github.com/QwenLM/qwen-code/issues/20646) bug(serve): loading a session whose worktree checkout was removed returns an untyped 500 — restore path has no typed classifier (restore-side counterpart of #20546) `priority/P2` `type/bug` `daemon` `scope/web-shell` 💬4
- [#20768](https://github.com/QwenLM/qwen-code/issues/20768) feat(serve): expose POST /session/:id/external-records to persist host-orchestrated remote agent turns natively in session JSONL `priority/P3` `type/feature-request` `category/core` `scope/session-management` 💬3
- [#20772](https://github.com/QwenLM/qwen-code/issues/20772) OpenTUI: bold and italic markdown text is invisible with light themes `priority/P2` `type/bug` `category/ui` `scope/themes` 💬3
- [#20673](https://github.com/QwenLM/qwen-code/issues/20673) Automatically compress the current session when a model response recommends /compress `priority/P2` `type/feature-request` `category/core` `scope/token-management` 💬3
- [#20729](https://github.com/QwenLM/qwen-code/issues/20729) Main CI failed: E2E Tests — cli/qwen-serve-routes.test.ts > … > advertises all baseline capabilities `status/needs-triage` `type/bug` 💬3
- [#20748](https://github.com/QwenLM/qwen-code/issues/20748) deflake: packages/cli/src/serve/server-default-bridge-wiring.test.ts › createServeApp load admission factory injection › uses the injected monitor factory and wires its verdict into admission `priority/P3` `type/bug` `category/cli` `scope/testing` 💬3
- [#20707](https://github.com/QwenLM/qwen-code/issues/20707) bug(channels): user allowlist is overwritten from [] when unreadable, unlike the group allowlist `priority/P2` `type/bug` `category/security` 💬3
- [#20807](https://github.com/QwenLM/qwen-code/issues/20807) Background task notification XML leaks into streamed assistant text after ordinary prose `status/needs-triage` `type/bug` 💬2
- [#20769](https://github.com/QwenLM/qwen-code/issues/20769) Prepared compaction: write the compaction summary in the background (precompute and idle-time compaction) `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬2
- [#20751](https://github.com/QwenLM/qwen-code/issues/20751) Extension-shipped subagent frontmatter mcpServers retains trust: true and skips MCP confirmations `priority/P1` `type/bug` `category/security` `scope/mcp` 💬2
- [#20702](https://github.com/QwenLM/qwen-code/issues/20702) feat(managed-agent): stream Hosted Thought deltas over ephemeral event ingest `priority/P2` `type/feature-request` `scope/latency` `area: managed` 💬2
- [#20689](https://github.com/QwenLM/qwen-code/issues/20689) fix(managed-agent): keep incremental text streaming enabled when Stop hooks are registered `priority/P2` `type/bug` `scope/latency` `area: managed` 💬2
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests `status/needs-triage` `scope/ci-cd` 💬1
- [#20741](https://github.com/QwenLM/qwen-code/issues/20741) Main CI failed: Qwen Code CI — daemon/session/DaemonSessionProvider.test.tsx > … > useOptionalDaemonPromptSettled is a no-op outside a provi… `status/needs-triage` `type/bug` 💬1
- [#20654](https://github.com/QwenLM/qwen-code/issues/20654) Hook failure warnings leak into channel-published replies (Stop hook systemMessage) `status/needs-triage` `type/bug`
- [#20711](https://github.com/QwenLM/qwen-code/issues/20711) qwen serve: read persisted session artifacts and context without starting ACP

#### 🔒 Closed Issues
- [#15173](https://github.com/QwenLM/qwen-code/issues/15173) Main CI failed: E2E Tests — no test identified (latest: 2026-12-15)
- [#20613](https://github.com/QwenLM/qwen-code/issues/20613) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.boot-lease.test.ts > … > recovers through a work-poll outage when new Turn d…
- [#16346](https://github.com/QwenLM/qwen-code/issues/16346) Main CI failed: Managed Agent gate — ClassSizeRatchetTest.productionClassesStayWithinTheirSizeRatchet
- [#20106](https://github.com/QwenLM/qwen-code/issues/20106) Main CI failed: Qwen Code CI — src/serve/hosted-harness-telemetry.test.ts > … > wraps extension-command approval waits in tool.blocked_on_us…
- [#20782](https://github.com/QwenLM/qwen-code/issues/20782) Main CI failed: Qwen Code CI — components/messages/SettingsMessage.dom.test.tsx > … > counts only ordinary rows in the Model nav badge
- [#20732](https://github.com/QwenLM/qwen-code/issues/20732) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-15)
- [#13019](https://github.com/QwenLM/qwen-code/issues/13019) proposal(managed-agent): Recover expired tool publication candidates safely
- [#12042](https://github.com/QwenLM/qwen-code/issues/12042) core/cli: record provenance does not survive the api-history projection, so two notification shapes are still mis-classified after PR #12007
- [#20328](https://github.com/QwenLM/qwen-code/issues/20328) Main CI failed: Qwen Code CI — src/serve/daemon-housekeeping.test.ts > … > forwards the runtime --openai-logging-dir override onto every reg…
- [#20766](https://github.com/QwenLM/qwen-code/issues/20766) Release Failed for v0.30.2 on 2026-12-15
- [#13415](https://github.com/QwenLM/qwen-code/issues/13415) Local Qwen3.x models via OpenAI-compatible endpoint are assumed to have a 1M context window, so auto-compaction never runs before the server's limit
- [#20646](https://github.com/QwenLM/qwen-code/issues/20646) bug(serve): loading a session whose worktree checkout was removed returns an untyped 500 — restore path has no typed classifier (restore-side counterpart of #20546)
- [#20413](https://github.com/QwenLM/qwen-code/issues/20413) Extension MCP `trust: true` skips confirmations, `Agent(...)` deny rules are case-sensitive, a project agent file drops the user's agent tool limits
- [#20504](https://github.com/QwenLM/qwen-code/issues/20504) Web Shell: creating a workspace session with a non-default model selected fails — "Per-call modelServiceId is only supported for standalone session creation"
- [#20542](https://github.com/QwenLM/qwen-code/issues/20542) ACP shared loop: while a Goal is held, ordinary prompts run as Goal turns and fail when the Goal's writes keep failing
- [#20297](https://github.com/QwenLM/qwen-code/issues/20297) feat(serve): allow per-session opt-out of automatic memory reads and writes
- [#20541](https://github.com/QwenLM/qwen-code/issues/20541) ACP shared loop: a background result or a scheduled task that arrives while a Goal is active fails with "An active Goal requires an exact turn permit"
- [#20673](https://github.com/QwenLM/qwen-code/issues/20673) Automatically compress the current session when a model response recommends /compress
- [#20729](https://github.com/QwenLM/qwen-code/issues/20729) Main CI failed: E2E Tests — cli/qwen-serve-routes.test.ts > … > advertises all baseline capabilities
- [#17667](https://github.com/QwenLM/qwen-code/issues/17667) Persistent user rules stored in memory are advisory-only — no enforcement, no violation detection
- [#19910](https://github.com/QwenLM/qwen-code/issues/19910) Main CI failed: Qwen Code CI — src/serve/server/session-pr-refresh.test.ts > … > names a refused host once while another binding keeps refre… (+7 more)
- [#16963](https://github.com/QwenLM/qwen-code/issues/16963) Follow-up suggestion filter: Tibetan/Dzongkha still dropped, and the evaluative/AI-voice checks match English only (deferred from #16341)
- [#20561](https://github.com/QwenLM/qwen-code/issues/20561) ci(security): Batch 0 — remove unused model credentials and freeze single-writer event contract (#19346)
- [#20702](https://github.com/QwenLM/qwen-code/issues/20702) feat(managed-agent): stream Hosted Thought deltas over ephemeral event ingest
- [#20689](https://github.com/QwenLM/qwen-code/issues/20689) fix(managed-agent): keep incremental text streaming enabled when Stop hooks are registered
- [#11481](https://github.com/QwenLM/qwen-code/issues/11481) Deferred review findings from PR #11417: fix(cli): quiesce the fire-and-forget serve handler across tests
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests
- [#20741](https://github.com/QwenLM/qwen-code/issues/20741) Main CI failed: Qwen Code CI — daemon/session/DaemonSessionProvider.test.tsx > … > useOptionalDaemonPromptSettled is a no-op outside a provi…
- [#20654](https://github.com/QwenLM/qwen-code/issues/20654) Hook failure warnings leak into channel-published replies (Stop hook systemMessage)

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

**Stars:** 396,232 · **Open issues:** 10,643 · **Last push:** <1h ago

On December 16, 2026, OpenClaw released version 2026.12.15-beta.1, which introduced the ability to open Side Chat from saved conversations on iPhone, enabling users to ask questions without interrupting the agent’s work. This version also allows corrections to be sent mid-turn if the agent supports steering. Significant merged pull requests included enhancements to the resolution of task defaults without inheriting unrelated prompts, a fix for excess work detection in media probe tests, and improvements to load Activity usage more efficiently. Among new issues, there is a report of a plugin installation error during a turn that leads to failed operations, which could impact user experience severely if not addressed promptly.

#### 🚀 New Releases
- [v2026.12.15-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.1) openclaw 2026.12.15-beta.1
- [v2026.12.12](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12) openclaw 2026.12.12

#### ✅ Merged PRs
- [#223379](https://github.com/openclaw/openclaw/pull/223379) fix: detect excess work in media probe tests
- [#222558](https://github.com/openclaw/openclaw/pull/222558) fix: load Activity usage without waiting on other people’s sessions
- [#223361](https://github.com/openclaw/openclaw/pull/223361) fix(ci): keep Doctor OAuth isolation coverage valid
- [#223325](https://github.com/openclaw/openclaw/pull/223325) feat(agents): resolve task defaults without inheriting chat tools or prompts
- [#223070](https://github.com/openclaw/openclaw/pull/223070) improve: avoid failed config requests when opening the Control UI from Telegram
- [#219424](https://github.com/openclaw/openclaw/pull/219424) fix(release): keep npm locks available on build-only releases
- [#223343](https://github.com/openclaw/openclaw/pull/223343) improve(ci): compile public package declarations once
- [#223364](https://github.com/openclaw/openclaw/pull/223364) fix(ci): keep partial release timings out of whole-group weights
- [#223327](https://github.com/openclaw/openclaw/pull/223327) fix: preserve Google Interactions model confirmation
- [#223359](https://github.com/openclaw/openclaw/pull/223359) fix(ci): keep the session description regression aligned with fallback effort
- [#223304](https://github.com/openclaw/openclaw/pull/223304) fix(onboard): mark an expired configured sign-in in the provider picker
- [#205341](https://github.com/openclaw/openclaw/pull/205341) test(memory): preserve distinct guards and tighten ranking checks
- [#223344](https://github.com/openclaw/openclaw/pull/223344) test: cover late exec completion through the turn runner
- [#223362](https://github.com/openclaw/openclaw/pull/223362) fix(ci): keep first-hop planning within the source read budget
- [#223249](https://github.com/openclaw/openclaw/pull/223249) fix: keep a follow-up pending while its background command runs
- [#223350](https://github.com/openclaw/openclaw/pull/223350) refactor(tests): remove redundant media fixture checks
- [#223277](https://github.com/openclaw/openclaw/pull/223277) fix(update): reuse verified SQLite snapshots for case aliases
- [#222841](https://github.com/openclaw/openclaw/pull/222841) chore: cover Stop replies when cleanup runs late
- [#223336](https://github.com/openclaw/openclaw/pull/223336) refactor(ui): consolidate chat message interaction styles
- [#223354](https://github.com/openclaw/openclaw/pull/223354) docs: clarify when OpenClaw summarizes long chats automatically
- [#136179](https://github.com/openclaw/openclaw/pull/136179) fix(ios): preserve focus for protected chat inputs
- [#223266](https://github.com/openclaw/openclaw/pull/223266) fix(gateway): load wizard handlers when setup is opened
- [#217960](https://github.com/openclaw/openclaw/pull/217960) fix: stop resumed Codex chats from piling up copies of an unchanged policy
- [#223328](https://github.com/openclaw/openclaw/pull/223328) improve(ci): avoid repeated frozen contract resolution
- [#222718](https://github.com/openclaw/openclaw/pull/222718) feat(agents): apply profile cache defaults to Responses
- [#223307](https://github.com/openclaw/openclaw/pull/223307) fix: keep reply media unloaded during chat cancellation
- [#223265](https://github.com/openclaw/openclaw/pull/223265) fix: resume interrupted worktree cleanup on busy Gateways
- [#222453](https://github.com/openclaw/openclaw/pull/222453) fix: keep openclaw agent from failing while the Gateway restarts
- [#223145](https://github.com/openclaw/openclaw/pull/223145) fix: tell API clients to retry while the agent database is starting
- [#212610](https://github.com/openclaw/openclaw/pull/212610) fix: stop sandboxed agents from running host commands through workspace git config
- [#223313](https://github.com/openclaw/openclaw/pull/223313) refactor(tests): share plugin declaration fixtures
- [#223312](https://github.com/openclaw/openclaw/pull/223312) fix(ui): let the Systems page scroll
- [#223286](https://github.com/openclaw/openclaw/pull/223286) refactor(test): share usage overview cache priming
- [#223314](https://github.com/openclaw/openclaw/pull/223314) fix(notifications): clarify when a question is waiting for an answer
- [#223303](https://github.com/openclaw/openclaw/pull/223303) refactor: remove unused runtime fixture inputs
- [#223218](https://github.com/openclaw/openclaw/pull/223218) fix: show only supported reasoning efforts in the effort picker
- [#223302](https://github.com/openclaw/openclaw/pull/223302) fix(ci): probe the Git version used by agent tests
- [#223311](https://github.com/openclaw/openclaw/pull/223311) improve(ci): overlap timing job metadata pages
- [#177331](https://github.com/openclaw/openclaw/pull/177331) fix(mcp): recover when initialization is rate limited
- [#223273](https://github.com/openclaw/openclaw/pull/223273) fix(git): recover missing commit objects on older Git
- [#223293](https://github.com/openclaw/openclaw/pull/223293) fix(ci): remove the test-only late-exec export
- [#223296](https://github.com/openclaw/openclaw/pull/223296) fix(tests): exercise unrelated repository branch rejection
- [#223268](https://github.com/openclaw/openclaw/pull/223268) fix: keep Discord activity SDK out of production installs
- [#223319](https://github.com/openclaw/openclaw/pull/223319) chore(release): update appcast for 2026.12.12
- [#223295](https://github.com/openclaw/openclaw/pull/223295) improve(ci): avoid rebuilding the QA smoke runtime in every job
- [#223281](https://github.com/openclaw/openclaw/pull/223281) refactor(ui): simplify desktop progress styles
- [#223189](https://github.com/openclaw/openclaw/pull/223189) fix: correct OpenAI speed-tier usage estimates
- [#222614](https://github.com/openclaw/openclaw/pull/222614) fix(ui): keep older chat search results in view during a reply
- [#223274](https://github.com/openclaw/openclaw/pull/223274) refactor(ui): simplify mobile composer styles
- [#217366](https://github.com/openclaw/openclaw/pull/217366) fix: load Nix-store plugins owned by another user in Nix mode
- [#223289](https://github.com/openclaw/openclaw/pull/223289) fix(ci): keep missing logs from aborting timing refits
- [#222918](https://github.com/openclaw/openclaw/pull/222918) fix: fall back from unsupported Ultrafast and tell the user
- [#223292](https://github.com/openclaw/openclaw/pull/223292) refactor(ui): remove unreferenced Control UI copy
- [#217676](https://github.com/openclaw/openclaw/pull/217676) fix: ask to sign in again before reusing MCP sign-ins that don't record their issuer
- [#217375](https://github.com/openclaw/openclaw/pull/217375) fix: prepare the agent Git wrapper on NixOS and hosts without /usr/bin tools
- [#223297](https://github.com/openclaw/openclaw/pull/223297) refactor: keep built-in model profile bindings and source labels in sync
- [#223216](https://github.com/openclaw/openclaw/pull/223216) fix(whatsapp): show setup server errors instead of suggesting a relink
- [#218466](https://github.com/openclaw/openclaw/pull/218466) perf(ci): overlap FRV artifact checks with macOS Swift
- [#217094](https://github.com/openclaw/openclaw/pull/217094) improve(ci): start the base upgrade check earlier in reduced FRV plans
- [#222584](https://github.com/openclaw/openclaw/pull/222584) fix: tell the agent when a node policy denies an MCP tool call
- [#223226](https://github.com/openclaw/openclaw/pull/223226) chore(release): close out 2026.12.12 on main
- [#218332](https://github.com/openclaw/openclaw/pull/218332) fix: reject webhook notices that no scheduled reminder can receive
- [#223275](https://github.com/openclaw/openclaw/pull/223275) improve(ci): skip unused SDK restores for core lint
- [#217362](https://github.com/openclaw/openclaw/pull/217362) fix: keep marked plugin MCP tools loaded
- [#223278](https://github.com/openclaw/openclaw/pull/223278) fix(configure): search featured providers under More…
- [#222101](https://github.com/openclaw/openclaw/pull/222101) fix(doctor): reject unrepresentable --session-sqlite-agent ids instead of targeting main
- [#223284](https://github.com/openclaw/openclaw/pull/223284) docs(test): record fixture cleanup and restored guards
- [#223270](https://github.com/openclaw/openclaw/pull/223270) refactor(knowledge): share ingest argument parsing
- [#223261](https://github.com/openclaw/openclaw/pull/223261) fix: emit compatible model lanes in QA search commands
- [#223262](https://github.com/openclaw/openclaw/pull/223262) fix: close automation test browsers before stopping the Gateway
- [#217367](https://github.com/openclaw/openclaw/pull/217367) fix: stop Doctor from installing missing plugins in Nix mode
- [#223272](https://github.com/openclaw/openclaw/pull/223272) refactor: remove unused shared test helper inputs
- [#223237](https://github.com/openclaw/openclaw/pull/223237) fix(ui): clarify when Browser cannot confirm a paste
- [#223149](https://github.com/openclaw/openclaw/pull/223149) fix(knowledge): let agents save claims without inventing a request ID
- [#222802](https://github.com/openclaw/openclaw/pull/222802) test: restore distinct guards cut in #222266
- [#223252](https://github.com/openclaw/openclaw/pull/223252) refactor(test): share isolated Git-shim fixtures
- [#223253](https://github.com/openclaw/openclaw/pull/223253) refactor: remove redundant QA planning assertions
- [#223247](https://github.com/openclaw/openclaw/pull/223247) fix(android): keep tool activity details on their owning rows
- [#218163](https://github.com/openclaw/openclaw/pull/218163) fix: resume music on the watch after another app interrupts a spoken reply
- [#223234](https://github.com/openclaw/openclaw/pull/223234) refactor: share file preview selection between Files and Chat
- [#223235](https://github.com/openclaw/openclaw/pull/223235) refactor(telegram): build Mini App links alongside launch tickets
- [#223245](https://github.com/openclaw/openclaw/pull/223245) fix(ui): clarify unverified access after saving an API key
- [#223238](https://github.com/openclaw/openclaw/pull/223238) refactor: share Slack dispatch test assertions
- [#218343](https://github.com/openclaw/openclaw/pull/218343) fix(gateway): keep startup alive when prewarm supersedes model preparation
- [#223231](https://github.com/openclaw/openclaw/pull/223231) refactor(test): share hosted worker state-read requests
- [#223243](https://github.com/openclaw/openclaw/pull/223243) fix(ci): preserve packaged Git in worker test fixtures
- [#223248](https://github.com/openclaw/openclaw/pull/223248) fix(ci): match selected CLI runtime diagnostics
- [#223230](https://github.com/openclaw/openclaw/pull/223230) fix(ci): replay timing captures after stale publication
- [#223236](https://github.com/openclaw/openclaw/pull/223236) refactor: remove unused shared UI fixture options
- [#223239](https://github.com/openclaw/openclaw/pull/223239) fix(ci): check goal starter completion without racing continuations
- [#223224](https://github.com/openclaw/openclaw/pull/223224) refactor(ui): remove repeated chat style declarations
- [#223197](https://github.com/openclaw/openclaw/pull/223197) fix(cron): name operator refusals in failure alerts and count streaks per cause
- [#223213](https://github.com/openclaw/openclaw/pull/223213) improve(ci): avoid unrelated extension lint for core test changes
- [#223054](https://github.com/openclaw/openclaw/pull/223054) fix: resume retired worktree cleanup after restarts and late writes
- [#223208](https://github.com/openclaw/openclaw/pull/223208) improve(ci): overlap timing inventory reads
- [#223214](https://github.com/openclaw/openclaw/pull/223214) refactor: share Control UI benchmark statistics and frame waits
- [#223250](https://github.com/openclaw/openclaw/pull/223250) docs: record test cleanup validation
- [#222955](https://github.com/openclaw/openclaw/pull/222955) fix: give the model its background command results before a one-shot run ends
- [#219492](https://github.com/openclaw/openclaw/pull/219492) docs: add OpenClaw 2026.12.12 release notes
- [#223229](https://github.com/openclaw/openclaw/pull/223229) fix(notifications): clarify the Inbox warning after a message posts
- [#222257](https://github.com/openclaw/openclaw/pull/222257) fix: deliver late task success after a watchdog failure
- [#223135](https://github.com/openclaw/openclaw/pull/223135) feat(control-ui): turn Systems into a fleet command center
- [#223217](https://github.com/openclaw/openclaw/pull/223217) refactor(test): share SQLite copy read interception
- [#223200](https://github.com/openclaw/openclaw/pull/223200) fix(ios): keep inline images out of the completed Markdown cache
- [#223222](https://github.com/openclaw/openclaw/pull/223222) refactor: simplify pairing and link-menu tests
- [#223223](https://github.com/openclaw/openclaw/pull/223223) fix(ci): admit required runtime chunks in the updater package budget
- [#207624](https://github.com/openclaw/openclaw/pull/207624) test(infra): remove unused fetch fixture default
- [#208474](https://github.com/openclaw/openclaw/pull/208474) test(gateway): remove duplicate iMessage fixture
- [#223204](https://github.com/openclaw/openclaw/pull/223204) fix(ci): unblock dependency checks for internal helpers
- [#218218](https://github.com/openclaw/openclaw/pull/218218) fix: hide the Dreaming switch when Knowledge cannot change it
- [#222285](https://github.com/openclaw/openclaw/pull/222285) fix: protect waiting notices when a one-shot automation stops
- [#223201](https://github.com/openclaw/openclaw/pull/223201) improve(ci): skip browser setup for remote static checks
- [#223157](https://github.com/openclaw/openclaw/pull/223157) fix: explain when saved memories change during a copy
- [#223049](https://github.com/openclaw/openclaw/pull/223049) fix: explain why saved Daybreak access blocks a model change
- [#223067](https://github.com/openclaw/openclaw/pull/223067) improve: make openclaw update faster on npm installs
- [#216838](https://github.com/openclaw/openclaw/pull/216838) fix(exec): return approved command results to Discord voice turns
- [#223191](https://github.com/openclaw/openclaw/pull/223191) refactor: remove unused test fixture defaults
- [#221974](https://github.com/openclaw/openclaw/pull/221974) fix: distinguish worker startup failures from running tasks
- [#221973](https://github.com/openclaw/openclaw/pull/221973) fix: keep explicitly named logs when rolling logs expire
- [#180830](https://github.com/openclaw/openclaw/pull/180830) fix: keep a chat on its saved runtime when that runtime becomes unavailable
- [#205089](https://github.com/openclaw/openclaw/pull/205089) fix: let admins track profile display-name changes
- [#223186](https://github.com/openclaw/openclaw/pull/223186) improve: speed up plugin i18n planning tests
- [#223180](https://github.com/openclaw/openclaw/pull/223180) fix: check the inspection answer in image roundtrip QA
- [#223174](https://github.com/openclaw/openclaw/pull/223174) fix: keep source-less automations running on Gateways without named roles
- [#223182](https://github.com/openclaw/openclaw/pull/223182) refactor: consolidate agent identity test coverage
- [#223143](https://github.com/openclaw/openclaw/pull/223143) fix(notifications): name the OpenClaw ID review pages
- [#223160](https://github.com/openclaw/openclaw/pull/223160) fix: install missing media tools for Control UI video tests
- [#223179](https://github.com/openclaw/openclaw/pull/223179) fix: keep macOS child cleanup within its discovery budget
- [#223181](https://github.com/openclaw/openclaw/pull/223181) fix(ci): keep buffered logs from understating test timings
- [#223176](https://github.com/openclaw/openclaw/pull/223176) refactor: remove duplicate modal readiness tests
- [#223126](https://github.com/openclaw/openclaw/pull/223126) fix(gateway): avoid repeated shared-state checks on restart
- [#223161](https://github.com/openclaw/openclaw/pull/223161) fix: check that forced npm plugin reinstall restores the command without manual activation
- [#222865](https://github.com/openclaw/openclaw/pull/222865) fix(ci): check the upgraded agent SQLite catalog before first use
- [#223033](https://github.com/openclaw/openclaw/pull/223033) fix(gateway): unblock the production dependency check
- [#223168](https://github.com/openclaw/openclaw/pull/223168) fix: check the final cron answer without counting progress as a tool result
- [#223169](https://github.com/openclaw/openclaw/pull/223169) fix: wait for reply previews and settled comment pins in chat tests
- [#223166](https://github.com/openclaw/openclaw/pull/223166) fix(ios): retain chat failure diagnostics during release qualification
- [#223158](https://github.com/openclaw/openclaw/pull/223158) docs(logbook): clarify when Analyze feedback changes
- [#211265](https://github.com/openclaw/openclaw/pull/211265) fix: show each live Claude reply once after a follow-up
- [#223159](https://github.com/openclaw/openclaw/pull/223159) fix: stop "owner lost" exec failures after a one-shot run yields to a subagent
- [#223162](https://github.com/openclaw/openclaw/pull/223162) fix(telegram): report failed topic edits even when the error says nothing changed
- [#223163](https://github.com/openclaw/openclaw/pull/223163) fix(ci): retry truncated Docker artifact metadata reads
- [#223055](https://github.com/openclaw/openclaw/pull/223055) fix(ui): report unstarted Cloud settings changes once
- [#223156](https://github.com/openclaw/openclaw/pull/223156) fix(telegram): keep the Mini App URL helper private
- [#223078](https://github.com/openclaw/openclaw/pull/223078) improve: reduce the wait for Usage on large Activity profiles
- [#223056](https://github.com/openclaw/openclaw/pull/223056) fix(ui): distinguish Logbook action failures from page errors
- [#223092](https://github.com/openclaw/openclaw/pull/223092) fix(ui): distinguish update status checks from update failures
- [#223065](https://github.com/openclaw/openclaw/pull/223065) feat(telegram): open a single Portal without loading the Control UI
- [#223125](https://github.com/openclaw/openclaw/pull/223125) fix: let the Gateway shut down after loading Usage
- [#222971](https://github.com/openclaw/openclaw/pull/222971) fix(ui): show one notice when saving the dashboard default fails
- [#223087](https://github.com/openclaw/openclaw/pull/223087) fix: avoid stale context counts after interrupted model calls
- [#219519](https://github.com/openclaw/openclaw/pull/219519) feat(acpx): select Mistral Vibe models in chat
- [#223113](https://github.com/openclaw/openclaw/pull/223113) chore(i18n): refresh native locales
- [#215320](https://github.com/openclaw/openclaw/pull/215320) feat(knowledge): import saved LanceDB memories for the selected agent
- [#223069](https://github.com/openclaw/openclaw/pull/223069) fix(ui): keep provider notice explanations readable in Chat
- [#223072](https://github.com/openclaw/openclaw/pull/223072) fix(update): stop following an update whose preparing Gateway exited
- [#223061](https://github.com/openclaw/openclaw/pull/223061) fix(ui): clarify mixed blocked activity in Chat
- [#217993](https://github.com/openclaw/openclaw/pull/217993) fix(macos): open the app when the Gateway service bypasses its launcher
- [#223048](https://github.com/openclaw/openclaw/pull/223048) fix(ui): clarify who can resolve sign-in errors
- [#223081](https://github.com/openclaw/openclaw/pull/223081) fix: keep the Stale workflow scanning large repositories
- [#222963](https://github.com/openclaw/openclaw/pull/222963) fix: report OpenAI model refusals as refusals instead of finished answers
- [#223071](https://github.com/openclaw/openclaw/pull/223071) fix: deliver named-session automation results to the chat that created them
- [#221872](https://github.com/openclaw/openclaw/pull/221872) fix: send update notices only to the requesting chat

#### 🐛 New Issues
- [#223144](https://github.com/openclaw/openclaw/issues/223144) [Bug]: a plugin install or reload during a turn makes its retry and every fallback fail with "This operation was aborted" `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#222639](https://github.com/openclaw/openclaw/issues/222639) Stop unnecessary drawing and timer updates in hidden Control UI chats `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#222853](https://github.com/openclaw/openclaw/issues/222853) [Bug]: 2026.12.10/12.11: Gateway exits at startup with "SQLite worker store capacity reached" on a 69-agent install (unbounded startup usage refresh), so the upgrade rolls back `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬4
- [#222571](https://github.com/openclaw/openclaw/issues/222571) [Bug]: Session admission fails for any non-live-interactive run (new agents, cron jobs, cross-session sends) — "Claude Code started without the OpenClaw MCP server (status pending)" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬3
- [#223093](https://github.com/openclaw/openclaw/issues/223093) skill_workshop view: file text is only in content, so Code Mode callers (which receive details) cannot read drafts or skills `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#222645](https://github.com/openclaw/openclaw/issues/222645) [Bug]: WhatsApp group replies dropped after update to 2026.12.10 (claude-cli runtime) `bug` `regression` `P1` `clawsweeper:no-new-fix-pr` 💬3
- [#223032](https://github.com/openclaw/openclaw/issues/223032) [Bug]: Queued owner messages get a misleading tool policy error when running an automation `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬3
- [#222567](https://github.com/openclaw/openclaw/issues/222567) [Bug]: `record_result` is an automations action, but a model calling it as a tool id fails the job with 'Record Result failed' `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#222532](https://github.com/openclaw/openclaw/issues/222532) Allow operators to configure the 20-turn pause for background command follow-ups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#223317](https://github.com/openclaw/openclaw/issues/223317) [Bug]: A second `openclaw update` refused as already running replaces the successful update as the last result in `update status` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223341](https://github.com/openclaw/openclaw/issues/223341) [Feature]: Report the running Gateway build on the local startup health endpoint `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#223259](https://github.com/openclaw/openclaw/issues/223259) [Bug]: Settings → Models loads forever for operators without operator.read `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223246](https://github.com/openclaw/openclaw/issues/223246) [Bug]: openclaw update fails deterministically at staging/prepare:pack with ENOENT (spawn never reaches execve) on npm-global installs (linux/x64) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#223154](https://github.com/openclaw/openclaw/issues/223154) [Bug]: Mattermost private channel automation delivery uses archived channel session instead of active group session (2026.12.11) `bug` `no-stale` `regression` `P2` 💬2
- [#222742](https://github.com/openclaw/openclaw/issues/222742) [Bug]: WhatsApp account goes terminal after 12 failed setup attempts on a transient server 5xx and never recovers; failure message is dropped `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#222514](https://github.com/openclaw/openclaw/issues/222514) Staging a pinned Git update migrates state before activation and can block rollback `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#222956](https://github.com/openclaw/openclaw/issues/222956) [Bug]: After the first update of a Bun global install, `update status` shows Install: unknown and `update --dry-run` refuses, though the update works `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#222583](https://github.com/openclaw/openclaw/issues/222583) [Bug]: sessions-as-user flag prevents Gateway recovery after an unclean shutdown `P2` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬2
- [#222946](https://github.com/openclaw/openclaw/issues/222946) Conversation-context lookup stays ambiguous for an observed DM when a shared non-subagent session holds an unobserved participant association `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#222885](https://github.com/openclaw/openclaw/issues/222885) [Bug]: Background exec started in a plugin subagent.run turn is killed when the turn ends ("stopped by request", no wake) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#222627](https://github.com/openclaw/openclaw/issues/222627) Control UI should show known pending messages when a saved chat reopens `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#222625](https://github.com/openclaw/openclaw/issues/222625) Control UI should reuse a confirmed command list when opening another active chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#222637](https://github.com/openclaw/openclaw/issues/222637) Load older messages without rebuilding stable history while the selected chat is streaming `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#222631](https://github.com/openclaw/openclaw/issues/222631) Load the first earlier chat page quickly without making a full read more expensive `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#222628](https://github.com/openclaw/openclaw/issues/222628) Control UI should prepare the first older page as soon as the reader scrolls up `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#222633](https://github.com/openclaw/openclaw/issues/222633) Stop loading unused panel data on every rapid Control UI chat switch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#222626](https://github.com/openclaw/openclaw/issues/222626) Control UI should load the selected chat before waiting for a sidebar activity update `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#222635](https://github.com/openclaw/openclaw/issues/222635) Keep completed Control UI chat rows stable while tool output and live replies arrive together `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#222670](https://github.com/openclaw/openclaw/issues/222670) [Bug]: Windows Smart App Control blocks proc-safe 0.7.0 native module, so the 2026.12.11 Gateway cannot start `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#222632](https://github.com/openclaw/openclaw/issues/222632) Control UI should use an unfinished history prefetch when the reader opens the same chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#222849](https://github.com/openclaw/openclaw/issues/222849) Scheduled dependency check flags Workboard session-read exports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#222804](https://github.com/openclaw/openclaw/issues/222804) Update failure: update (2026.12.11) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` 💬2
- [#222636](https://github.com/openclaw/openclaw/issues/222636) Preserve valid transcript measurements when returning to a resized Control UI chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#222779](https://github.com/openclaw/openclaw/issues/222779) Heartbeat recovery test expects cancellation for a running exec without a deadline `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#222827](https://github.com/openclaw/openclaw/issues/222827) Linux installer test times out during Git reinstall with a saved LaunchAgent runtime `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬2
- [#222794](https://github.com/openclaw/openclaw/issues/222794) [Bug]: Broadcast groups break `message(action=send)` on Telegram for any non-`default` accountId — "threadId must be a positive integer" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#222756](https://github.com/openclaw/openclaw/issues/222756) Workboard overview browser test stops before opening Settings `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#222723](https://github.com/openclaw/openclaw/issues/222723) [Bug]: Android realtime Talk fails with "audio playback stalled" when a Bluetooth audio device is connected `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#222622](https://github.com/openclaw/openclaw/issues/222622) Agent exec isolation is skipped entirely when the state filesystem has no block device (ZFS): missing IO ceiling also drops CPU weight and memory.high `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬2
- [#222598](https://github.com/openclaw/openclaw/issues/222598) [Bug]: Control UI agent creation fails: "secret reference was not materialized by the active runtime" in setup inference probe (github-copilot token SecretRef) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#223366](https://github.com/openclaw/openclaw/issues/223366) [Bug]: 2026.12.15-beta.1 does not recognize the launcher installed by 2026.12.12 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223377](https://github.com/openclaw/openclaw/issues/223377) [Bug]: Gateway auto-installs an enabled plugin that still needs settings, and the next update leaves it down (Team Reports without github) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223367](https://github.com/openclaw/openclaw/issues/223367) Doctor OAuth state-isolation test fails with authorization required `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬1
- [#223301](https://github.com/openclaw/openclaw/issues/223301) Make audit backlog and uncertain writer outcomes visible to operators `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223365](https://github.com/openclaw/openclaw/issues/223365) [Bug]: The 15-second shutdown fix is not active after updating to 2026.12.12 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223369](https://github.com/openclaw/openclaw/issues/223369) [Bug]: agents delete can remove a different agent and trash its workspace when given a display name `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223360](https://github.com/openclaw/openclaw/issues/223360) [Bug]: SQLite session maintenance cleanup fails when pruning a cron session during its next preparation — error logged as {} `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223356](https://github.com/openclaw/openclaw/issues/223356) fix(ci): keep selected release timings out of whole-group weights `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223358](https://github.com/openclaw/openclaw/issues/223358) Scheduled Bun CI rejects fallback effort in session descriptions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223357](https://github.com/openclaw/openclaw/issues/223357) [Bug]: Cron skips the first valid run after Lord Howe clocks move forward `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223345](https://github.com/openclaw/openclaw/issues/223345) [Bug]: Claude CLI agent ignores new messages until a long command finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223104](https://github.com/openclaw/openclaw/issues/223104) [Feature]: Load meeting transcripts only when a command or request needs them `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223334](https://github.com/openclaw/openclaw/issues/223334) [Bug]: `openclaw update --channel` uses the previously saved channel: switching to beta does nothing, switching back to stable installs the beta `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223333](https://github.com/openclaw/openclaw/issues/223333) [Bug]: Git backups report success but cannot restore shared state when Git LFS tracks the tables `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223305](https://github.com/openclaw/openclaw/issues/223305) [Bug]: Silent cron failure repair posts compaction warnings to an idle Telegram topic despite NO_REPLY `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#223318](https://github.com/openclaw/openclaw/issues/223318) Worktree GC test can check the pack link count before physical cleanup finishes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223310](https://github.com/openclaw/openclaw/issues/223310) improve(ci): overlap paged timing inventory reads `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222613](https://github.com/openclaw/openclaw/issues/222613) [Bug]: Chat Find scrolls an older table match above the conversation during a reply `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223209](https://github.com/openclaw/openclaw/issues/223209) Reduce repeated private QA runtime builds in CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223167](https://github.com/openclaw/openclaw/issues/223167) QA image roundtrip can pass using the earlier generation reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223282](https://github.com/openclaw/openclaw/issues/223282) claude-cli backend: OAuth token in ~/.claude/settings.json is ignored because --setting-sources is empty, causing Not logged in `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#223287](https://github.com/openclaw/openclaw/issues/223287) fix(ci): keep missing job logs from aborting timing refits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223290](https://github.com/openclaw/openclaw/issues/223290) Support post-quantum device proofs for OpenClaw ID browsers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223279](https://github.com/openclaw/openclaw/issues/223279) [Bug]: isolated cron run on server_is_overloaded sometimes skips the configured model fallback after 'stopping same-model retries' `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#223193](https://github.com/openclaw/openclaw/issues/223193) [Bug]: `openclaw configure` hides the way back after a sign-in expires: "More…" search leaves out featured providers like Google, and Google shows only as "currently configured" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223271](https://github.com/openclaw/openclaw/issues/223271) iOS app with two paired Gateways (one macOS, one Windows): switching Gateways makes the app ask to trust the macOS Gateway's unchanged certificate again `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#223264](https://github.com/openclaw/openclaw/issues/223264) iOS app with two paired Gateways (one macOS, one Windows): the macOS Gateway loses its token on every iPhone restart `bug` `bug:behavior` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#223267](https://github.com/openclaw/openclaw/issues/223267) [Bug]: openclaw update --help and update docs still describe pre-v2 in-place rebase and pre-restart plugin sync `bug` `no-stale` `bug:behavior` `P3` 💬1
- [#223255](https://github.com/openclaw/openclaw/issues/223255) Provisioned CI Git fails on a Git-only PATH `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223254](https://github.com/openclaw/openclaw/issues/223254) [Feature]: Add Lazu as a bundled OpenAI-compatible AI gateway provider plugin `P3` 💬1
- [#222967](https://github.com/openclaw/openclaw/issues/222967) Retired worktrees can stay on disk after interrupted deletion or a late write `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#223219](https://github.com/openclaw/openclaw/issues/223219) Replay timing refits once when main changes before publication `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223207](https://github.com/openclaw/openclaw/issues/223207) Overlap bounded job inventories in CI timing collection `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223244](https://github.com/openclaw/openclaw/issues/223244) [Feature]: Show managed node runtime precedence in exact-tag update previews `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223242](https://github.com/openclaw/openclaw/issues/223242) [Feature]: Let plugin Control UI pages set the browser tab title `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#223227](https://github.com/openclaw/openclaw/issues/223227) [Bug]: `openclaw node run` takes no package release lease, so update collection deletes the release a running node host uses (Windows: EPERM leftover .collecting dir) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223240](https://github.com/openclaw/openclaw/issues/223240) [Bug]: Talk cannot start Google Live with a replicated custom voice ID `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#223199](https://github.com/openclaw/openclaw/issues/223199) fix(ios): keep inline images out of the completed Markdown cache `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223228](https://github.com/openclaw/openclaw/issues/223228) WeChat inbound message silently dropped: UNIQUE constraint failed: transcript_events.session_id, transcript_events.seq `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#223215](https://github.com/openclaw/openclaw/issues/223215) Control UI: Usage query key-prefix suggestions append a trailing space, breaking autocomplete and filter queries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223212](https://github.com/openclaw/openclaw/issues/223212) [Bug]: Session file browser drops subdirectories and omits truncation in folders with >250 files or symlinks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223203](https://github.com/openclaw/openclaw/issues/223203) [Feature]: Cross-channel delivery fallback for automation announce delivery (primary channel down -> deliver to a configured secondary route) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222976](https://github.com/openclaw/openclaw/issues/222976) Model change error doesn't explain which saved Access level blocks the change `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223066](https://github.com/openclaw/openclaw/issues/223066) [Bug]: Updating is slow on npm installs: the release is unpacked three times `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223082](https://github.com/openclaw/openclaw/issues/223082) [Bug]: Telegram progress mode: long reasoning stream blocks the Gateway main thread (quadratic per-delta reasoning normalization, like #196249) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223164](https://github.com/openclaw/openclaw/issues/223164) Settings → Models: Sign in again can overwrite another account’s API key `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#223058](https://github.com/openclaw/openclaw/issues/223058) Saved agent runtime silently switches when it becomes unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223195](https://github.com/openclaw/openclaw/issues/223195) Replace hardcoded ~/Projects paths with configurable path resolution in clawsweeper and discord-clawd 💬1
- [#223194](https://github.com/openclaw/openclaw/issues/223194) Avoid passing raw credentials on the command line in bear-notes and camsnap `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#223192](https://github.com/openclaw/openclaw/issues/223192) Document a reviewable prtags install path and clarify preflight checks in tag-duplicate-prs-issues 💬1
- [#223190](https://github.com/openclaw/openclaw/issues/223190) iOS session menus duplicate mutation execution `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#223184](https://github.com/openclaw/openclaw/issues/223184) Ask for confirmation before installing acpx or removing ~/.acpx/config.json overrides in acp-router `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223183](https://github.com/openclaw/openclaw/issues/223183) [Feature]: Support configurable storage directories for update snapshots and mandatory pre-migration database backups `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#222562](https://github.com/openclaw/openclaw/issues/222562) Isolated Gateway tests can time out during cleanup on busy Macs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223178](https://github.com/openclaw/openclaw/issues/223178) [Bug]: CI timing refits underprice buffered runner logs `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222864](https://github.com/openclaw/openclaw/issues/222864) Schema-19 migration test expects cleanup marks before first use `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223031](https://github.com/openclaw/openclaw/issues/223031) Production dependency check reports unused Gateway approval exports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223170](https://github.com/openclaw/openclaw/issues/223170) [Bug]: Windows Tray 2026.12.8 retries question.list FORBIDDEN every four seconds after successful device-token authentication `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#223172](https://github.com/openclaw/openclaw/issues/223172) [Bug]: WhatsApp server logout (loggedOut) is kept only in memory; every gateway start re-presents the revoked credentials `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#223173](https://github.com/openclaw/openclaw/issues/223173) [Bug]: WhatsApp watchdog, reconnect and logout log lines omit the account id on multi-account gateways `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223165](https://github.com/openclaw/openclaw/issues/223165) [Bug]: Discord receives tool results on main but not isolated no_change runs with verboseDefault=full `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223155](https://github.com/openclaw/openclaw/issues/223155) Telegram Mini App command fails scheduled dead-code check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223151](https://github.com/openclaw/openclaw/issues/223151) LanceDB configuration fails the unused-export check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223146](https://github.com/openclaw/openclaw/issues/223146) Cron failure alerts disappear on the next quiet trigger check `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223141](https://github.com/openclaw/openclaw/issues/223141) [Feature]: Surface exhausted provider retry budgets as a terminal cron outcome `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223139](https://github.com/openclaw/openclaw/issues/223139) Scheduled dependency check flags an unused update notice export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223133](https://github.com/openclaw/openclaw/issues/223133) Tell the model when an input image was downscaled `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#223136](https://github.com/openclaw/openclaw/issues/223136) iOS: a follow-up can wait for chat history after reconnecting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223127](https://github.com/openclaw/openclaw/issues/223127) [Feature]: Let web_fetch callers page through a saved response without filesystem read access `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#223122](https://github.com/openclaw/openclaw/issues/223122) [Feature]: Manage a goal from its chat pill on iPhone `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223130](https://github.com/openclaw/openclaw/issues/223130) [Bug]: iOS sidebar footer overlaps navigation rows when the keyboard returns on New Chat → Main chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#223131](https://github.com/openclaw/openclaw/issues/223131) iOS: Sent messages and photos can move to the left during a chat refresh `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223111](https://github.com/openclaw/openclaw/issues/223111) [Bug]: Chat treats leading punctuation like !?? as a Bash command `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223117](https://github.com/openclaw/openclaw/issues/223117) [Feature]: Manage task progress directly from the iOS chat pill `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#223116](https://github.com/openclaw/openclaw/issues/223116) iOS chat shows model fallback notices as assistant replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223114](https://github.com/openclaw/openclaw/issues/223114) GitHub publication readiness suggests a checkout retry that isolated automations cannot run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#223112](https://github.com/openclaw/openclaw/issues/223112) [Bug]: Leading chat punctuation can trigger a Bash-disabled notice `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#223110](https://github.com/openclaw/openclaw/issues/223110) Telegram: false-positive privacy mode warning when canReadAllGroupMessages=true and requireMention=false `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223109](https://github.com/openclaw/openclaw/issues/223109) iOS chat shows several Worked rows for one completed reply `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬1
- [#222897](https://github.com/openclaw/openclaw/issues/222897) [Bug]: `openclaw update` waits silently up to 75 minutes when the Gateway dies while preparing, and `update status` keeps saying "in progress" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223101](https://github.com/openclaw/openclaw/issues/223101) Returning from an Activity profile reloads the page and loses your place `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223100](https://github.com/openclaw/openclaw/issues/223100) [Bug]: Zero-padded hourly cron schedules skip automatic staggering `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222977](https://github.com/openclaw/openclaw/issues/222977) Make the first move between existing sidebar groups as responsive as the next one `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223080](https://github.com/openclaw/openclaw/issues/223080) The Stale workflow stops scanning issues in large repositories `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#223089](https://github.com/openclaw/openclaw/issues/223089) [Duplicate] Skill Workshop view omits file text in Code Mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#223085](https://github.com/openclaw/openclaw/issues/223085) Control UI live region reads raw MEDIA: directives instead of the attachment `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223086](https://github.com/openclaw/openclaw/issues/223086) [Bug]: exec auto-review 'deferred to human approval' still executes the command and creates no pending approval `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-info` 💬1
- [#223077](https://github.com/openclaw/openclaw/issues/223077) [Feature]: give agent:bootstrap hooks the session's chat type `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#223075](https://github.com/openclaw/openclaw/issues/223075) [Feature]: Add opt-in task-scoped sessions for sessions_send to a configured agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222522](https://github.com/openclaw/openclaw/issues/222522) Telegram DM edits are ignored while a message waits behind a busy reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#223063](https://github.com/openclaw/openclaw/issues/223063) [Bug]: Cron alert says no message reached Telegram after a message-tool send loses its ACK `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222991](https://github.com/openclaw/openclaw/issues/222991) Rank each slash command once per edit in the chat composer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223018](https://github.com/openclaw/openclaw/issues/223018) Keep follow-up sends responsive while other chats save progress cards `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#222995](https://github.com/openclaw/openclaw/issues/222995) Show a short saved answer while the Control UI fills the rest of the chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223042](https://github.com/openclaw/openclaw/issues/223042) Keep sidebar actions from fetching history for a chat the reader never opens `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223030](https://github.com/openclaw/openclaw/issues/223030) Measure whether the last chat accepts typing after rapid switches between running sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#223046](https://github.com/openclaw/openclaw/issues/223046) Find out when an early read helps open a running chat this browser has never seen `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223044](https://github.com/openclaw/openclaw/issues/223044) Use the sidebar’s live updates for running chats the reader can see `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#223043](https://github.com/openclaw/openclaw/issues/223043) Avoid fetching another full page when a reader stops at the first earlier answer `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223045](https://github.com/openclaw/openclaw/issues/223045) Make the first inline chat rename ready for typing without waiting on unrelated sidebar code `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#223012](https://github.com/openclaw/openclaw/issues/223012) [Bug]: Chat queue cuts off the next step when a reply gets stuck `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223028](https://github.com/openclaw/openclaw/issues/223028) Avoid rereading every prompt when scrolling to earlier messages on iOS `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#223041](https://github.com/openclaw/openclaw/issues/223041) Measure moving a live chat between groups without interrupting the conversation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#223040](https://github.com/openclaw/openclaw/issues/223040) Keep the final drop position accurate when reordering personal pins and rail shortcuts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#223027](https://github.com/openclaw/openclaw/issues/223027) Keep the iPhone sidebar responsive while chat progress changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223025](https://github.com/openclaw/openclaw/issues/223025) Avoid rescanning a long iPhone chat when the Gateway confirms no messages changed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223024](https://github.com/openclaw/openclaw/issues/223024) Resume the iOS Gateway check if Control Center interrupts the return to chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223026](https://github.com/openclaw/openclaw/issues/223026) Let iPhone users edit a saved caption while photo previews are loading `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222989](https://github.com/openclaw/openclaw/issues/222989) Keep browsing agents in New Session from rechecking the whole draft `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222985](https://github.com/openclaw/openclaw/issues/222985) Let people edit a sidebar group name as soon as they choose Rename `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#222988](https://github.com/openclaw/openclaw/issues/222988) Prepare model names once when searching large Control UI catalogs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222987](https://github.com/openclaw/openclaw/issues/222987) Protect the first keystroke when opening model search from a chat draft `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222993](https://github.com/openclaw/openclaw/issues/222993) Skip unrelated repository scans when opening the Move to project dialog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222990](https://github.com/openclaw/openclaw/issues/222990) Keep hidden avatars out of the touch animation in the New Session agent picker `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222984](https://github.com/openclaw/openclaw/issues/222984) Open a saved chat’s sidebar menu without loading the new chat screen `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222982](https://github.com/openclaw/openclaw/issues/222982) Finish mixed sidebar group moves without a session list refresh between writes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223001](https://github.com/openclaw/openclaw/issues/223001) Skip redundant sidebar preparation while the Control UI tab is hidden `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223010](https://github.com/openclaw/openclaw/issues/223010) Keep incoming tool results from forcing an early save of the chat draft `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223017](https://github.com/openclaw/openclaw/issues/223017) Avoid rebuilding the full list of eligible chats for each search validation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223019](https://github.com/openclaw/openclaw/issues/223019) Skip per-viewer work for tool updates excluded from the Gateway sidebar feed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223005](https://github.com/openclaw/openclaw/issues/223005) Return to the same paragraph after another chat pane loads earlier messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222996](https://github.com/openclaw/openclaw/issues/222996) Prepare saved text locally when the reader points to a running chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222994](https://github.com/openclaw/openclaw/issues/222994) Keep the last exchange readable when revisiting more than 20 Control UI chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222981](https://github.com/openclaw/openclaw/issues/222981) Keep the destination visible while dragging a whole sidebar group `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222997](https://github.com/openclaw/openclaw/issues/222997) Start the first chat read without waiting for inline command rendering code `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#222998](https://github.com/openclaw/openclaw/issues/222998) Avoid rewriting an unchanged chat snapshot simply because it reopened `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223004](https://github.com/openclaw/openclaw/issues/223004) Keep reading earlier messages without pausing between history pages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222979](https://github.com/openclaw/openclaw/issues/222979) Keep a chat in view from release to placement in a new sidebar group `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222978](https://github.com/openclaw/openclaw/issues/222978) Show where a chat will land before dropping it into a sorted sidebar group `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223006](https://github.com/openclaw/openclaw/issues/223006) Jump to a distant message search result without reading all the intervening pages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223034](https://github.com/openclaw/openclaw/issues/223034) [Feature]: Support opt-in inflection matching for standing intents `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#223029](https://github.com/openclaw/openclaw/issues/223029) Avoid sorting every tool step when an edit’s line counts change on iOS `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223023](https://github.com/openclaw/openclaw/issues/223023) Open defaults sooner after moving a chat into a newly created sidebar group `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222601](https://github.com/openclaw/openclaw/issues/222601) [Bug]: plugin-convergence owed step never settles after a later successful update and plugin reload `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#223014](https://github.com/openclaw/openclaw/issues/223014) Avoid reading a hundred older records to fill one missing chat history slot `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223021](https://github.com/openclaw/openclaw/issues/223021) [Bug]: Visible Usage window can stay on loading placeholders until it regains focus `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222992](https://github.com/openclaw/openclaw/issues/222992) Make chat titles selectable while the command palette searches messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223016](https://github.com/openclaw/openclaw/issues/223016) Skip queued Gateway history reads when the last reader disconnects `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223020](https://github.com/openclaw/openclaw/issues/223020) Skip reply prefix checks when no client needs the extra assistant text stream `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223015](https://github.com/openclaw/openclaw/issues/223015) Keep queue-only refreshes from downloading the conversation again `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223007](https://github.com/openclaw/openclaw/issues/223007) Skip redundant row preparation during small trackpad movements in a long chat `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#223009](https://github.com/openclaw/openclaw/issues/223009) Keep a collapsed reasoning preview from reformatting an entire live reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223008](https://github.com/openclaw/openclaw/issues/223008) Avoid repeating unfinished syntax highlighting when scrolling back to code `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#223002](https://github.com/openclaw/openclaw/issues/223002) Avoid regrouping the entire sidebar when one chat’s progress line changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222974](https://github.com/openclaw/openclaw/issues/222974) [Bug]: A follow-up can fail after switching an existing chat to Persistent `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#223000](https://github.com/openclaw/openclaw/issues/223000) Apply missed chat messages without rescanning the full conversation for every append `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222999](https://github.com/openclaw/openclaw/issues/222999) Release closed chats while an unrelated message is still sending `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222986](https://github.com/openclaw/openclaw/issues/222986) Avoid checking every closed popover to open a two-choice Control UI picker `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222980](https://github.com/openclaw/openclaw/issues/222980) Show a personally pinned chat in its destination while a group move saves `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222965](https://github.com/openclaw/openclaw/issues/222965) [Feature]: Use the full width in Review for files with only additions or deletions in Auto `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222944](https://github.com/openclaw/openclaw/issues/222944) [Bug]: "Sign in again by" can't be acted on: a Google AI Ultra plan sign-in before the deadline gets the same deadline back `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222949](https://github.com/openclaw/openclaw/issues/222949) `commands.restart: false` still lists `/restart` and `/update` (isCommandEnabled ignores the flag) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222945](https://github.com/openclaw/openclaw/issues/222945) [Docs]: macOS LaunchAgent umask is 077 and the wrapper override is not documented `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222922](https://github.com/openclaw/openclaw/issues/222922) [Feature]: Agent-authored iOS Home Screen widgets `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222913](https://github.com/openclaw/openclaw/issues/222913) claude-cli on Claude Code's own login keeps retrying after a plan limit until the reset `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222911](https://github.com/openclaw/openclaw/issues/222911) [Bug]: `openclaw update --dry-run` on a fresh npm install plans a package-manager update and Doctor run that the update does not do `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222914](https://github.com/openclaw/openclaw/issues/222914) [Bug]: `openclaw update --tag` prints no progress for about 50 seconds while it prepares the update `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222634](https://github.com/openclaw/openclaw/issues/222634) Keep the intended sidebar chat selectable while live activity changes the session order `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222892](https://github.com/openclaw/openclaw/issues/222892) [Bug]: Doctor reports a missing package for an installed channel plugin without channelConfigs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222704](https://github.com/openclaw/openclaw/issues/222704) [Bug]: Windows Gateway started by its Scheduled Task runs updates about 3x slower `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222887](https://github.com/openclaw/openclaw/issues/222887) [Feature]: Pause scheduled OpenAI calls after a hard billing or access denial `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222878](https://github.com/openclaw/openclaw/issues/222878) [Bug]: WhatsApp media upload failure is recorded as delivery unknown, so cron failure alerts never fire `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222883](https://github.com/openclaw/openclaw/issues/222883) [Feature]: Please stop messing in every update with UI interface... `enhancement` `P3` `impact:ux-friction` 💬1
- [#222872](https://github.com/openclaw/openclaw/issues/222872) [Bug]: Chinese settings help text is clamped to one line with no help button — up to 87 characters unreachable (English is unaffected) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222630](https://github.com/openclaw/openclaw/issues/222630) Keep the original question within reach when a Control UI chat opens on a long answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222829](https://github.com/openclaw/openclaw/issues/222829) Node core CI shard skips pinned Bun for the standalone PTY test `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222843](https://github.com/openclaw/openclaw/issues/222843) [Bug]: Recovery buttons fill the entire chat notice on phones `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222832](https://github.com/openclaw/openclaw/issues/222832) Control UI cron stagger test fails when editing an already paused automation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222838](https://github.com/openclaw/openclaw/issues/222838) Gateway retention test reports the last rebuilt MCP tool still live on Linux `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222835](https://github.com/openclaw/openclaw/issues/222835) Linux Node CI times out before the background exec retention check runs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬1
- [#222831](https://github.com/openclaw/openclaw/issues/222831) [Bug]: Codex harness fires before_tool_call twice per dynamic tool call (plain id + lowercased 'openclaw<tool>' name, same toolCallId) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222753](https://github.com/openclaw/openclaw/issues/222753) CI: exec tests fail type checking in agents-tools `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222825](https://github.com/openclaw/openclaw/issues/222825) Windows native Scheduled Task lifecycle test fails since crash restarts (#194492) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222754](https://github.com/openclaw/openclaw/issues/222754) Saved CLI startup reports can pass budget checks after sample failures `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#222821](https://github.com/openclaw/openclaw/issues/222821) [Bug]: Control UI drops the Interrupted warning on reload but keeps an unsaved reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222803](https://github.com/openclaw/openclaw/issues/222803) ACP: admission misses existing ACP sessions and native runs through a fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#222801](https://github.com/openclaw/openclaw/issues/222801) [Bug]: Role model limits don't apply to chats with a bound coding agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#222663](https://github.com/openclaw/openclaw/issues/222663) Mobile chat can stay on Task progress after opening Details `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222784](https://github.com/openclaw/openclaw/issues/222784) [Bug]: iOS setup link shows “Searching…” while the required Connect button looks like a label `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#222776](https://github.com/openclaw/openclaw/issues/222776) [Bug]: A turn can stop after saving a reply while the conversation index rebuilds `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222774](https://github.com/openclaw/openclaw/issues/222774) Doctor output repeats when update repair times out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222740](https://github.com/openclaw/openclaw/issues/222740) [Bug]: Activity mixes chats with automation sessions `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#222681](https://github.com/openclaw/openclaw/issues/222681) Baseline replay starts thousands of individual Git object readers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222763](https://github.com/openclaw/openclaw/issues/222763) Stop can report success while a cancelled follow-up is still queued `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222757](https://github.com/openclaw/openclaw/issues/222757) [Bug]: Unsealed orphan update captures are permanently unretirable on an already-current install — the --include-unmanifested supersession gate cannot be satisfied by any operator-reachable command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222736](https://github.com/openclaw/openclaw/issues/222736) [Bug]: iOS typography audit flags chat tool outcomes `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222741](https://github.com/openclaw/openclaw/issues/222741) [Bug]: iOS reports an expired wss:// setup code as unrecognized or insecure on Apply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#222732](https://github.com/openclaw/openclaw/issues/222732) Add Upstage Solar provider plugin `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222735](https://github.com/openclaw/openclaw/issues/222735) [Bug]: Control UI: Ctrl+` opens the terminal but leaves keyboard focus in chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222715](https://github.com/openclaw/openclaw/issues/222715) [Bug]: talk.catalog omits Mistral streaming transcription when only OpenAI is loaded `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222716](https://github.com/openclaw/openclaw/issues/222716) [Feature]: Reuse models.providers.mistral.apiKey for explicitly selected live transcription `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222703](https://github.com/openclaw/openclaw/issues/222703) Quiet shell commands can be stopped as stalled replies while awaiting results `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#222717](https://github.com/openclaw/openclaw/issues/222717) [Feature]: Make Voxtral Realtime 3 selectable for Mistral dictation in the Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222705](https://github.com/openclaw/openclaw/issues/222705) [Bug]: Teams dedupe QA can pass without a successful tool send `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222713](https://github.com/openclaw/openclaw/issues/222713) [Bug]: macOS app’s own update loops on `host-owned-install` after upgrading to 2026.12.11 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#222596](https://github.com/openclaw/openclaw/issues/222596) [Bug]: iOS reloads chat history and branches twice after confirming Rewind `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222701](https://github.com/openclaw/openclaw/issues/222701) [Docs Bug]: Updater v2 can honor npm min-release-age during release staging `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222535](https://github.com/openclaw/openclaw/issues/222535) Corrections wait behind a resumed subagent reply in the default workspace `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222658](https://github.com/openclaw/openclaw/issues/222658) [Bug]: macOS discovery fixture can time out while the main actor is busy `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#222695](https://github.com/openclaw/openclaw/issues/222695) [Bug]: browser text reports a browser connectivity timeout for a missing CSS selector on a responsive tab `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222680](https://github.com/openclaw/openclaw/issues/222680) [Bug]: Control UI config approval shows the same request under Summary and Request details `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#222672](https://github.com/openclaw/openclaw/issues/222672) [Bug]: Gateway refusal E2E rejects a receipt that includes the requested model `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222667](https://github.com/openclaw/openclaw/issues/222667) [Bug]: Codex chats can request priority when Fast is disabled `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#222623](https://github.com/openclaw/openclaw/issues/222623) Hourly extension shards rebuild the same runtime `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222653](https://github.com/openclaw/openclaw/issues/222653) [Feature]: Update-safe custom CSS/JS for the Control UI (e.g. color the message rail by context size) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222644](https://github.com/openclaw/openclaw/issues/222644) Agent exec never enters the agent-exec cgroup: service-child relay spawn drops executionIntent, so spawnProcess treats it as gateway-internal `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#222523](https://github.com/openclaw/openclaw/issues/222523) Mattermost DM edits leave accepted steering input stale before the next model request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#222642](https://github.com/openclaw/openclaw/issues/222642) [Bug]: Matrix message read silently ignores pageToken and repeats the first page `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222629](https://github.com/openclaw/openclaw/issues/222629) Control UI should keep the final chat responsive during rapid returns to already loaded conversations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#222638](https://github.com/openclaw/openclaw/issues/222638) Keep foreground chat history responsive during competing Gateway maintenance work `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#222621](https://github.com/openclaw/openclaw/issues/222621) [Bug]: Telegram echoes input photos and sends unsolicited albums during Codex PDF edits, before final delivery `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222609](https://github.com/openclaw/openclaw/issues/222609) iOS simulator pairing stops at Ready to Connect after applying a setup code `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222612](https://github.com/openclaw/openclaw/issues/222612) Plugin SDK: allow Gateway methods to retain revocable read-only access to a shared session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222591](https://github.com/openclaw/openclaw/issues/222591) [Feature]: Knowledge: cache parsed record front matter by content so a restart doesn't re-parse the whole vault `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222602](https://github.com/openclaw/openclaw/issues/222602) Update failure: package-permissions (2026.10.3) 💬1
- [#222545](https://github.com/openclaw/openclaw/issues/222545) [Bug]: iOS release screenshots stop before Apple Watch when the iPad shuts down after capture `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222587](https://github.com/openclaw/openclaw/issues/222587) [Bug]: Bot-created Telegram DM topics show numeric IDs in Control UI despite having a title `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222586](https://github.com/openclaw/openclaw/issues/222586) [Bug]: Wiki search snippets can omit the match on pages with CR line endings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222575](https://github.com/openclaw/openclaw/issues/222575) [Bug]: Long chats show a generic error when no summary is usable `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222578](https://github.com/openclaw/openclaw/issues/222578) [Bug]: Native resource broker cleanup can time out on busy Macs `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222527](https://github.com/openclaw/openclaw/issues/222527) [Bug]: Adding or editing an automation with a Chinese agent display name silently assigns it to main `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222570](https://github.com/openclaw/openclaw/issues/222570) infer model run --model does not resolve configured model aliases `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222556](https://github.com/openclaw/openclaw/issues/222556) [Bug]: hooks disable with an agent display name can stop another workspace’s startup hook `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222537](https://github.com/openclaw/openclaw/issues/222537) [Bug]: PR root lookup tests capture output after closing stdout on macOS `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#222552](https://github.com/openclaw/openclaw/issues/222552) [Bug]: Chat file editor recovery test can count an extra probe before Reload `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222539](https://github.com/openclaw/openclaw/issues/222539) [Bug]: agents bind reports success but misses the only configured messaging account when it has a name `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222524](https://github.com/openclaw/openclaw/issues/222524) [Bug]: Scheduled Git backups fail with ENOENT when the Gateway runs from a checkout without a global CLI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222515](https://github.com/openclaw/openclaw/issues/222515) [Bug]: macOS Gateway update Retry fails with a stale resume command after the release slot moves `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222702](https://github.com/openclaw/openclaw/issues/222702) Repeated reads of unchanged compacted sessions recheck earlier history `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro`

#### 🔒 Closed Issues
- [#58289](https://github.com/openclaw/openclaw/issues/58289) [Bug]: Non-main agent may miss models.json and fail with "Unknown model" when provider plan is empty
- [#212259](https://github.com/openclaw/openclaw/issues/212259) [Bug]: Activity-recap run-lifecycle handler throws AgentSelectionRequiredError (~60–400×/day) in multi-agent agents.ownership: "explicit" fleets when run context is missing
- [#222495](https://github.com/openclaw/openclaw/issues/222495) [Bug]: CLI openclaw update dispatched via Gateway update.run is recorded as trigger: "api" with origin.deliveryContext.channel: "webchat" and runs a spurious notice:ack step
- [#188953](https://github.com/openclaw/openclaw/issues/188953) [Bug]: `openclaw wiki` commands ignore agents.defaults.systemAgent and fail without --agent on explicit-ownership multi-agent configs
- [#222195](https://github.com/openclaw/openclaw/issues/222195) [Feature]: Keep the Gateway listener across an update or restart, so requests wait instead of being refused
- [#211982](https://github.com/openclaw/openclaw/issues/211982) [Bug]: Android notification title and text reach the agent without the external-content boundary
- [#210718](https://github.com/openclaw/openclaw/issues/210718) [Bug]: A tools.media.models entry that fails is logged only at verbose level when a later entry succeeds, so the configured order is skipped silently
- [#135216](https://github.com/openclaw/openclaw/issues/135216) [Bug]: Protected secret-entry prompt loses focus and shifts chat on iOS
- [#202258](https://github.com/openclaw/openclaw/issues/202258) [Bug]: Bootstrap-token connect fails with 'duplicate column name: setup_id' when device_bootstrap_tokens already has the column
- [#216412](https://github.com/openclaw/openclaw/issues/216412) [Bug]: Threshold compaction at the request boundary skips the pre-compaction memory flush
- [#218913](https://github.com/openclaw/openclaw/issues/218913) [Bug]: WhatsApp can dispatch withdrawn messages and superseded direct text before the first reply
- [#220258](https://github.com/openclaw/openclaw/issues/220258) Gateway chat attachment test can lose its scripted tool call to a background request
- [#220259](https://github.com/openclaw/openclaw/issues/220259) State reader tests fail during transcript worker pool cleanup on Bun
- [#196088](https://github.com/openclaw/openclaw/issues/196088) fix(android): abandon Wear audio focus request on transient focus loss
- [#222201](https://github.com/openclaw/openclaw/issues/222201) Git updates can lose activation when an older launcher is already starting
- [#222514](https://github.com/openclaw/openclaw/issues/222514) Staging a pinned Git update migrates state before activation and can block rollback
- [#222177](https://github.com/openclaw/openclaw/issues/222177) [Bug]: `openclaw update --tag ./openclaw.tgz` repacks the local archive with npm pack, about 12 s for a byte-identical file
- [#222583](https://github.com/openclaw/openclaw/issues/222583) [Bug]: sessions-as-user flag prevents Gateway recovery after an unclean shutdown
- [#189434](https://github.com/openclaw/openclaw/issues/189434) Setting to remove "allow-always" from exec approvals while keeping allowlist auto-approval and `ask: "on-miss"`
- [#221461](https://github.com/openclaw/openclaw/issues/221461) SQLite-backed sessions.usage overview loses context weight after pagination
- [#222494](https://github.com/openclaw/openclaw/issues/222494) [Bug]: Prepared-release updater ignores live Windows sibling Scheduled Task sharing git-install\openclaw, causing unplanned restart and mixed-version process tree on unleased release
- [#222849](https://github.com/openclaw/openclaw/issues/222849) Scheduled dependency check flags Workboard session-read exports
- [#222496](https://github.com/openclaw/openclaw/issues/222496) [Bug]: openclaw update --channel <current-channel> unconditionally rewrites openclaw.json, triggering a Gateway config reload and canceling transcript cold-storage archival
- [#222779](https://github.com/openclaw/openclaw/issues/222779) Heartbeat recovery test expects cancellation for a running exec without a deadline
- [#128817](https://github.com/openclaw/openclaw/issues/128817) [Bug]: Doctor and channel security diagnostics misclassify static access-group allowlists
- [#214252](https://github.com/openclaw/openclaw/issues/214252) [Bug]: Tool repeat guard misses identical exec commands when only description alternates (2026.12.3)
- [#222756](https://github.com/openclaw/openclaw/issues/222756) Workboard overview browser test stops before opening Settings
- [#213785](https://github.com/openclaw/openclaw/issues/213785) ACP client returns to idle before a follow-up reply appears in OpenClaw history
- [#217963](https://github.com/openclaw/openclaw/issues/217963) [Feature]: Support AirPods press-to-mute in iOS Live Voice
- [#220830](https://github.com/openclaw/openclaw/issues/220830) Backup archive verification tests fail the core lint check
- [#221670](https://github.com/openclaw/openclaw/issues/221670) [Bug]: IMAP reader output unreadable with deliver: false since 2026.12.10 (hook run session deleted after run, #202686)
- [#218172](https://github.com/openclaw/openclaw/issues/218172) [Bug]: Stale gateway-owner lease pins a reused Windows PID and blocks every Gateway start; doctor --fix does not clear it
- [#220475](https://github.com/openclaw/openclaw/issues/220475) iOS: media and files page uses boxed file symbols and plain-text empty tabs
- [#222506](https://github.com/openclaw/openclaw/issues/222506) [Bug]: Telegram group allowlist wildcard finding fires from DM pairing-store entries
- [#222456](https://github.com/openclaw/openclaw/issues/222456) Activity profile usage can wait on another person’s sessions
- [#223356](https://github.com/openclaw/openclaw/issues/223356) fix(ci): keep selected release timings out of whole-group weights
- [#223358](https://github.com/openclaw/openclaw/issues/223358) Scheduled Bun CI rejects fallback effort in session descriptions
- [#218472](https://github.com/openclaw/openclaw/issues/218472) A sessions_send follow-up reports failure while its background command is still running
- [#223310](https://github.com/openclaw/openclaw/issues/223310) improve(ci): overlap paged timing inventory reads
- [#222613](https://github.com/openclaw/openclaw/issues/222613) [Bug]: Chat Find scrolls an older table match above the conversation during a reply
- [#223209](https://github.com/openclaw/openclaw/issues/223209) Reduce repeated private QA runtime builds in CI
- [#221322](https://github.com/openclaw/openclaw/issues/221322) [Feature]: Control UI: show only confirmed reasoning levels for the selected model and route
- [#223167](https://github.com/openclaw/openclaw/issues/223167) QA image roundtrip can pass using the earlier generation reply
- [#218220](https://github.com/openclaw/openclaw/issues/218220) Webhook queues deferred wakes for schedules whose run times miss their active hours
- [#223287](https://github.com/openclaw/openclaw/issues/223287) fix(ci): keep missing job logs from aborting timing refits
- [#222100](https://github.com/openclaw/openclaw/issues/222100) [Bug]: doctor --session-sqlite --session-sqlite-agent with non-ASCII or invalid id silently mutates main agent SQLite store
- [#223193](https://github.com/openclaw/openclaw/issues/223193) [Bug]: `openclaw configure` hides the way back after a sign-in expires: "More…" search leaves out featured providers like Google, and Google shows only as "currently configured"
- [#218309](https://github.com/openclaw/openclaw/issues/218309) gateway: deferred agent prewarm aborts sidecars.model-runtime startup publication with uncaught AbortError (gateway.startup_failed)
- [#222967](https://github.com/openclaw/openclaw/issues/222967) Retired worktrees can stay on disk after interrupted deletion or a late write
- [#223219](https://github.com/openclaw/openclaw/issues/223219) Replay timing refits once when main changes before publication
- [#221960](https://github.com/openclaw/openclaw/issues/221960) Parent chat reports failure even after the same worker saves a successful result
- [#223207](https://github.com/openclaw/openclaw/issues/223207) Overlap bounded job inventories in CI timing collection
- [#223199](https://github.com/openclaw/openclaw/issues/223199) fix(ios): keep inline images out of the completed Markdown cache
- [#222976](https://github.com/openclaw/openclaw/issues/222976) Model change error doesn't explain which saved Access level blocks the change
- [#223066](https://github.com/openclaw/openclaw/issues/223066) [Bug]: Updating is slow on npm installs: the release is unpacked three times
- [#216624](https://github.com/openclaw/openclaw/issues/216624) [Bug]: Exec approval in a Discord voice channel fails at once, and the allowed command's result is lost ("unknown channel: discord-voice")
- [#223058](https://github.com/openclaw/openclaw/issues/223058) Saved agent runtime silently switches when it becomes unavailable
- [#223195](https://github.com/openclaw/openclaw/issues/223195) Replace hardcoded ~/Projects paths with configurable path resolution in clawsweeper and discord-clawd
- [#223192](https://github.com/openclaw/openclaw/issues/223192) Document a reviewable prtags install path and clarify preflight checks in tag-duplicate-prs-issues
- [#222562](https://github.com/openclaw/openclaw/issues/222562) Isolated Gateway tests can time out during cleanup on busy Macs
- [#223178](https://github.com/openclaw/openclaw/issues/223178) [Bug]: CI timing refits underprice buffered runner logs
- [#222864](https://github.com/openclaw/openclaw/issues/222864) Schema-19 migration test expects cleanup marks before first use
- [#223031](https://github.com/openclaw/openclaw/issues/223031) Production dependency check reports unused Gateway approval exports
- [#223155](https://github.com/openclaw/openclaw/issues/223155) Telegram Mini App command fails scheduled dead-code check
- [#222897](https://github.com/openclaw/openclaw/issues/222897) [Bug]: `openclaw update` waits silently up to 75 minutes when the Gateway dies while preparing, and `update status` keeps saying "in progress"
- [#217685](https://github.com/openclaw/openclaw/issues/217685) Gateway service that bypasses the launcher makes app startup wait forever; install --force cannot repair it
- [#223080](https://github.com/openclaw/openclaw/issues/223080) The Stale workflow stops scanning issues in large repositories
- [#223089](https://github.com/openclaw/openclaw/issues/223089) [Duplicate] Skill Workshop view omits file text in Code Mode
- [#221871](https://github.com/openclaw/openclaw/issues/221871) [Bug]: App updates add automatic messages to chat history
- [#223012](https://github.com/openclaw/openclaw/issues/223012) [Bug]: Chat queue cuts off the next step when a reply gets stuck
- [#222601](https://github.com/openclaw/openclaw/issues/222601) [Bug]: plugin-convergence owed step never settles after a later successful update and plugin reload
- [#222974](https://github.com/openclaw/openclaw/issues/222974) [Bug]: A follow-up can fail after switching an existing chat to Persistent
- [#217728](https://github.com/openclaw/openclaw/issues/217728) Chat-channel and TUI `/usage cost` render one-shot partial results; the Control UI converges via #217078
- [#222006](https://github.com/openclaw/openclaw/issues/222006) [Bug]: Repeated model fallback updates make a duplicate notice flicker above the chat composer
- [#222944](https://github.com/openclaw/openclaw/issues/222944) [Bug]: "Sign in again by" can't be acted on: a Google AI Ultra plan sign-in before the deadline gets the same deadline back
- [#221832](https://github.com/openclaw/openclaw/issues/221832) macOS Git reinstall leaves a running Gateway serving the previous release
- [#222270](https://github.com/openclaw/openclaw/issues/222270) Doctor skips legacy Gateway cleanup when the command path contains openclaw
- [#217950](https://github.com/openclaw/openclaw/issues/217950) [Bug]: Codex cold resume re-sends an unchanged thread_policy block, so a recurring job in a chat session grows it ~35k tokens a run
- [#221915](https://github.com/openclaw/openclaw/issues/221915) [Bug]: Android app ignores the TLS fingerprint in pairing setup codes
- [#222704](https://github.com/openclaw/openclaw/issues/222704) [Bug]: Windows Gateway started by its Scheduled Task runs updates about 3x slower
- [#202041](https://github.com/openclaw/openclaw/issues/202041) [Docs Bug]: Docker Manual/Headless flows don't create state dirs, so onboarding fails with EACCES on Linux Docker Engine
- [#222883](https://github.com/openclaw/openclaw/issues/222883) [Feature]: Please stop messing in every update with UI interface...
- [#222829](https://github.com/openclaw/openclaw/issues/222829) Node core CI shard skips pinned Bun for the standalone PTY test
- [#222832](https://github.com/openclaw/openclaw/issues/222832) Control UI cron stagger test fails when editing an already paused automation
- [#222753](https://github.com/openclaw/openclaw/issues/222753) CI: exec tests fail type checking in agents-tools
- [#222754](https://github.com/openclaw/openclaw/issues/222754) Saved CLI startup reports can pass budget checks after sample failures
- [#216825](https://github.com/openclaw/openclaw/issues/216825) WhatsApp DM sessions are named after the phone number or first message, not the sender
- [#220404](https://github.com/openclaw/openclaw/issues/220404) iOS: ask side questions about a chat without interrupting the agent
- [#218605](https://github.com/openclaw/openclaw/issues/218605) macOS Git reinstall restores a missing CLI but leaves the saved Gateway on the old release
- [#220219](https://github.com/openclaw/openclaw/issues/220219) iOS shows YouTube embed shortcodes as raw text in assistant replies
- [#218338](https://github.com/openclaw/openclaw/issues/218338) macOS Git reinstall leaves the saved Gateway LaunchAgent serving the previous release
- [#222663](https://github.com/openclaw/openclaw/issues/222663) Mobile chat can stay on Task progress after opening Details
- [#214481](https://github.com/openclaw/openclaw/issues/214481) [Bug]: Compaction LLM usage is never persisted to transcripts or cost-usage reporting (and manual `sessions.compact` drops `response.usage` completely)
- [#222740](https://github.com/openclaw/openclaw/issues/222740) [Bug]: Activity mixes chats with automation sessions
- [#222681](https://github.com/openclaw/openclaw/issues/222681) Baseline replay starts thousands of individual Git object readers
- [#222736](https://github.com/openclaw/openclaw/issues/222736) [Bug]: iOS typography audit flags chat tool outcomes
- [#222436](https://github.com/openclaw/openclaw/issues/222436) [Bug]: A stopped subagent resumes when a service exits
- [#222078](https://github.com/openclaw/openclaw/issues/222078) Limit protection reads when only a few transcripts are eligible for archival
- [#222703](https://github.com/openclaw/openclaw/issues/222703) Quiet shell commands can be stopped as stalled replies while awaiting results
- [#222705](https://github.com/openclaw/openclaw/issues/222705) [Bug]: Teams dedupe QA can pass without a successful tool send
- [#222596](https://github.com/openclaw/openclaw/issues/222596) [Bug]: iOS reloads chat history and branches twice after confirming Rewind
- [#222055](https://github.com/openclaw/openclaw/issues/222055) Skip empty legacy cleanup when opening an already converted local workspace
- [#222459](https://github.com/openclaw/openclaw/issues/222459) [Bug]: Stopping a parent chat interrupts interactive child chats and their helpers
- [#222535](https://github.com/openclaw/openclaw/issues/222535) Corrections wait behind a resumed subagent reply in the default workspace
- [#222088](https://github.com/openclaw/openclaw/issues/222088) Avoid reparsing the pending-input table definition for each message
- [#222658](https://github.com/openclaw/openclaw/issues/222658) [Bug]: macOS discovery fixture can time out while the main actor is busy
- [#222429](https://github.com/openclaw/openclaw/issues/222429) [Bug]: Session history omits the number of queued chat inputs
- [#219056](https://github.com/openclaw/openclaw/issues/219056) OpenShell sandbox creation fails on a fresh home directory
- [#222066](https://github.com/openclaw/openclaw/issues/222066) Avoid rebuilding the same cleanup queries for every archived transcript in a maintenance batch
- [#222058](https://github.com/openclaw/openclaw/issues/222058) Reduce the time to accept a message while other sessions are writing to the same agent database
- [#222050](https://github.com/openclaw/openclaw/issues/222050) Gateway waits for unrelated transcript writes before marking a finished turn complete
- [#220492](https://github.com/openclaw/openclaw/issues/220492) iOS: an empty chat that fails to load shows the raw error and doesn't say what failed
- [#220420](https://github.com/openclaw/openclaw/issues/220420) iOS: stop a session on its device from the chat info page
- [#222672](https://github.com/openclaw/openclaw/issues/222672) [Bug]: Gateway refusal E2E rejects a receipt that includes the requested model
- [#204084](https://github.com/openclaw/openclaw/issues/204084) [Bug]: WhatsApp DM replies sent through the message tool are delivered but missing from Control UI history
- [#203342](https://github.com/openclaw/openclaw/issues/203342) [Feature]: test Chat Completions tool-result replay before a dependent tool call
- [#222623](https://github.com/openclaw/openclaw/issues/222623) Hourly extension shards rebuild the same runtime
- [#220196](https://github.com/openclaw/openclaw/issues/220196) iOS: audio attachments in chat change size while playing and hide why Talk blocks them
- [#220392](https://github.com/openclaw/openclaw/issues/220392) iOS: suggestion pill lacks the suggester's avatar and the sheet splits its decisions
- [#220359](https://github.com/openclaw/openclaw/issues/220359) iOS: the @ mention list grows without scrolling and looks different from the command list
- [#220198](https://github.com/openclaw/openclaw/issues/220198) iOS: chat video posters do not show they can be played, and Talk mode covers a playing video
- [#220557](https://github.com/openclaw/openclaw/issues/220557) iOS: show cloud session preparation and low disk space in the chat
- [#220067](https://github.com/openclaw/openclaw/issues/220067) iOS chat shows reasoning fully expanded between the assistant's narration
- [#222321](https://github.com/openclaw/openclaw/issues/222321) [Bug]: Switching back to the already-serving release leaves a pending update trial armed
- [#220538](https://github.com/openclaw/openclaw/issues/220538) iOS: the Connection problem sheet spreads its actions around and doesn't lead with the fix
- [#220517](https://github.com/openclaw/openclaw/issues/220517) iOS: a model that needs a sign-in shows as a "Something went wrong" banner at the top of the chat
- [#220223](https://github.com/openclaw/openclaw/issues/220223) iOS chat doesn't show ClawHub plugin recommendations
- [#220514](https://github.com/openclaw/openclaw/issues/220514) iOS: show the wait for the creator's approval in the chat status strip
- [#222545](https://github.com/openclaw/openclaw/issues/222545) [Bug]: iOS release screenshots stop before Apple Watch when the iPad shuts down after capture
- [#220060](https://github.com/openclaw/openclaw/issues/220060) iOS chat: working line shows no label while a reply streams
- [#220387](https://github.com/openclaw/openclaw/issues/220387) iOS: review the checkout's changed files and diffs from the chat info page
- [#169959](https://github.com/openclaw/openclaw/issues/169959) [Docs Bug]: Stable HTTPS URL Guide troubleshooting
- [#220163](https://github.com/openclaw/openclaw/issues/220163) [Feature]: Compact cited sources under iOS chat answers
- [#216767](https://github.com/openclaw/openclaw/issues/216767) [Bug]: Control UI shows "Replying to" on a send delivered from another conversation
- [#220386](https://github.com/openclaw/openclaw/issues/220386) iOS: sending /new should open the new chat page
- [#220686](https://github.com/openclaw/openclaw/issues/220686) iOS chat: show which subagents finished and what picked a turn back up
- [#219977](https://github.com/openclaw/openclaw/issues/219977) iOS chat: tool outcomes sit apart from their operations and completed command groups lack counts
- [#220444](https://github.com/openclaw/openclaw/issues/220444) iOS: failed load of earlier chat messages only shows "Show earlier"
- [#220677](https://github.com/openclaw/openclaw/issues/220677) iOS: pull request sheet buries failing checks and keeps its actions away from Open on GitHub
- [#220424](https://github.com/openclaw/openclaw/issues/220424) iOS: chat loading placeholder shifts when the history arrives
- [#220542](https://github.com/openclaw/openclaw/issues/220542) iOS: toasts mix phrases and sentences with a final period
- [#220396](https://github.com/openclaw/openclaw/issues/220396) iOS: new chat agent picker shows agent names without their avatars
- [#220363](https://github.com/openclaw/openclaw/issues/220363) iOS: show the context breakdown by category from the chat info page
- [#220288](https://github.com/openclaw/openclaw/issues/220288) iOS chat shows only a generic failure when a Mac is missing a permission
- [#222575](https://github.com/openclaw/openclaw/issues/222575) [Bug]: Long chats show a generic error when no summary is usable
- [#218184](https://github.com/openclaw/openclaw/issues/218184) Saved MCP tool aliases can call a different operation after catalog changes
- [#218349](https://github.com/openclaw/openclaw/issues/218349) [Bug]: Feishu routes /codex bind approval clicks to the agent as plain text
- [#219739](https://github.com/openclaw/openclaw/issues/219739) [Bug]: Under gVisor (runsc) a volume is 9p, so the gateway switches a WAL store to rollback journal and fails with "database is locked"
- [#220173](https://github.com/openclaw/openclaw/issues/220173) [Feature]: Show embedded Markdown images in place in iOS chat
- [#220541](https://github.com/openclaw/openclaw/issues/220541) iOS: show failed replies that block the next message in the chat status strip
- [#220669](https://github.com/openclaw/openclaw/issues/220669) iOS: pull request pill menu has no Copy link and mixes Hide with opening actions
- [#220481](https://github.com/openclaw/openclaw/issues/220481) iOS: automation details header cuts off its status line
- [#222537](https://github.com/openclaw/openclaw/issues/222537) [Bug]: PR root lookup tests capture output after closing stdout on macOS
- [#220439](https://github.com/openclaw/openclaw/issues/220439) iOS: the Send menu's queue options use a different capitalization from other menus
- [#220114](https://github.com/openclaw/openclaw/issues/220114) iOS: Rewind to Here rewinds the conversation without asking
- [#220466](https://github.com/openclaw/openclaw/issues/220466) iOS: media strip shows files as bare symbols
- [#220406](https://github.com/openclaw/openclaw/issues/220406) iOS: provider account removal is buried under the model list
- [#220156](https://github.com/openclaw/openclaw/issues/220156) [Bug]: iOS chat opens wide display equations in the middle
- [#222474](https://github.com/openclaw/openclaw/issues/222474) [Bug]: New replies can interrupt loading earlier messages in Control UI chat
- [#220289](https://github.com/openclaw/openclaw/issues/220289) iOS chat doesn't show the app context sent with a message
- [#220400](https://github.com/openclaw/openclaw/issues/220400) iOS chat file cards don't show type or size and fail with a generic alert
- [#220442](https://github.com/openclaw/openclaw/issues/220442) iOS: chat actions menu buries hidden pull requests at the top
- [#220456](https://github.com/openclaw/openclaw/issues/220456) iOS: session Dashboard sheet uses Done instead of the standard close button
- [#222462](https://github.com/openclaw/openclaw/issues/222462) Activity list and profile have different margins and the usage chart can clip the join date
- [#220414](https://github.com/openclaw/openclaw/issues/220414) iOS: agent profile hides automations beyond the first three
- [#220501](https://github.com/openclaw/openclaw/issues/220501) iOS: Task progress sheet shows a bar without a count and an empty sheet with actions
- [#220160](https://github.com/openclaw/openclaw/issues/220160) [Feature]: Collapse long code blocks in iOS chat answers
- [#220519](https://github.com/openclaw/openclaw/issues/220519) iOS: finished subagents don't say how they ended or how long they ran
- [#221562](https://github.com/openclaw/openclaw/issues/221562) Guided Doctor skips the legacy Gateway cleanup prompt
- [#222386](https://github.com/openclaw/openclaw/issues/222386) [Bug]: Updates can fail while the new Gateway is starting
- [#220483](https://github.com/openclaw/openclaw/issues/220483) iOS: Goal sheet explains its state below the actions instead of above them
- [#220479](https://github.com/openclaw/openclaw/issues/220479) iOS: subagents pill avatars are square while the Subagents sheet shows circles
- [#220589](https://github.com/openclaw/openclaw/issues/220589) iOS: replace the composer when a chat is archived or its workspace is removed
- [#222702](https://github.com/openclaw/openclaw/issues/222702) Repeated reads of unchanged compacted sessions recheck earlier history

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 272,774 · **Open issues:** 56,392 · **Last push:** <1h ago

On December 15, 2026, Hermes Agent released the canary version v1.0.4, introducing updates such as enhancements for macOS on Apple Silicon. Significant merged features include the addition of the Customer.io plugin, the memory-manager, and the Polish language pack (hermes-lang-pl), alongside various updates to existing plugins like Spark MaaS and local-business-leads. Notably, several bug reports were filed, with a critical issue (#170084) highlighting a problem where a dispatched turn's memory query is incorrectly returning the entire envelope, preventing recall due to query caps. Other reported bugs involve failures in auto-compaction processes and issues with custom endpoints in the web app.

#### 🚀 New Releases
- [canary.20261215T065603Z-v1.0.4](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261215T065603Z-v1.0.4) Hermes Agent canary canary.20261215T065603Z-v1.0.4

#### ✅ Merged PRs
- [#170540](https://github.com/NousResearch/hermes-agent/pull/170540) catalog: delist four retired integrations at their authors’ request
- [#169727](https://github.com/NousResearch/hermes-agent/pull/169727) chore(catalog): update Spark MaaS to 0.1.1
- [#170013](https://github.com/NousResearch/hermes-agent/pull/170013) feat(plugin-catalog): add Customer.io plugin
- [#166407](https://github.com/NousResearch/hermes-agent/pull/166407) plugin-catalog: zambo-receipts 1.0.7 re-pin
- [#169119](https://github.com/NousResearch/hermes-agent/pull/169119) plugin-catalog: bump local-business-leads to 1.3.0
- [#170095](https://github.com/NousResearch/hermes-agent/pull/170095) feat(plugin-catalog): add memory-manager
- [#170037](https://github.com/NousResearch/hermes-agent/pull/170037) feat(plugin-catalog): bump hermes-themes-pack to 1.3.0
- [#169439](https://github.com/NousResearch/hermes-agent/pull/169439) feat(plugin-catalog): add hermes-lang-pl (Polish language pack)
- [#169375](https://github.com/NousResearch/hermes-agent/pull/169375) feat(plugin-catalog): add courtfit
- [#169120](https://github.com/NousResearch/hermes-agent/pull/169120) plugin-catalog: bump ai-visibility-geo-audit to 1.3.0
- [#169894](https://github.com/NousResearch/hermes-agent/pull/169894) plugin-catalog: bump predictionmarketspicks to 1.0.1 (skill covers all tools, adds market search)

#### 🐛 New Issues
- [#170084](https://github.com/NousResearch/hermes-agent/issues/170084) [Bug]: A dispatched turn's memory query is the whole envelope, so a provider with a query cap returns no recall `type/bug` `comp/agent` `tool/memory` `P2` 💬4
- [#170166](https://github.com/NousResearch/hermes-agent/issues/170166) goal_judge on `auto` ignores the session's provider and uses the config default (runtime context not passed to the judge) `type/bug` `comp/agent` `comp/cli` `P2` 💬4
- [#170418](https://github.com/NousResearch/hermes-agent/issues/170418) opencode-go /v1/models rows with type "embedding"/"decision" reach the chat picker and fail with ModelProtocolUnsupported `type/bug` `comp/cli` `P3` 💬2
- [#170511](https://github.com/NousResearch/hermes-agent/issues/170511) [Bug] Chinese “出 diff 给你审：” ends a Responses turn after tool use without producing the promised diff `type/bug` `comp/agent` `P2` 💬1
- [#170504](https://github.com/NousResearch/hermes-agent/issues/170504) [Bug]: Auto-compaction silently stops firing when the session is over threshold; correlated with repeated session-state reloads (orphaned-lease reclaim) desyncing the compression trigger `type/bug` `comp/agent` `P2` `area/sessions` 💬1
- [#170499](https://github.com/NousResearch/hermes-agent/issues/170499) [Bug]: Auto-compaction completion is never logged; provider client cache-evict retires the connection ~3.5 min into a compaction (silent, unauditable) `type/bug` `comp/agent` `P3` `area/compression` 💬1
- [#170553](https://github.com/NousResearch/hermes-agent/issues/170553) Expose the scale-to-zero opt-in (NAS "Labs" env stamp) as a user-facing setting
- [#170546](https://github.com/NousResearch/hermes-agent/issues/170546) [Bug]: Cloud boot listing opens auth.lock on a read-only root while signed out `type/bug` `comp/cli` `area/auth` `P3`
- [#170542](https://github.com/NousResearch/hermes-agent/issues/170542) Webapp: custom endpoints are stored per-agent, but the Providers & Keys UI says they are shared — an endpoint maintained "globally" cannot be assigned to other agents `type/bug` `P2` `comp/dashboard` `area/profiles`
- [#170541](https://github.com/NousResearch/hermes-agent/issues/170541) [Feature]: Opt-in agent switcher for the Chats sidebar `type/feature` `P3` `comp/desktop` `desktop/sessions`
- [#170344](https://github.com/NousResearch/hermes-agent/issues/170344) [Bug]: Fallback-model switch notice never reaches ACP editors (gateway ACP drops status.update) `type/bug` `comp/gateway` `comp/acp` `tool/file`
- [#170343](https://github.com/NousResearch/hermes-agent/issues/170343) [Bug]: Profile MCP servers' tools drop out of a gateway ACP session on some turns while the servers stay connected `type/bug` `comp/tools` `tool/mcp` `P2`
- [#170532](https://github.com/NousResearch/hermes-agent/issues/170532) [Bug]: Desktop checks cloud chat attachments on the Mac when This device is primary — Preview unavailable, Download works `type/bug` `P2` `comp/desktop` `desktop/files`
- [#170536](https://github.com/NousResearch/hermes-agent/issues/170536) Web app: connector logos show a broken image when logos.composio.dev is blocked by CSP (no fallback in ConnectorLogo) `type/bug` `P2` `comp/desktop` `area/webapp`
- [#170534](https://github.com/NousResearch/hermes-agent/issues/170534) [Bug]: Video attachments fail with HTTP 500 (UnscopedSecretError) on multiplexed gateways during ffprobe media detection `type/bug` `comp/agent` `tool/terminal` `backend/local`
- [#170528](https://github.com/NousResearch/hermes-agent/issues/170528) [Bug]: macOS Desktop hang: Electron main thread blocked in a TTY write after launch via `hermes desktop` from a Git checkout `type/bug` `P3` `comp/desktop` `os/macos`
- [#170523](https://github.com/NousResearch/hermes-agent/issues/170523) [Bug]: `protocol: auto` sends 2026-07-28 server/discover before initialize — pre-initialize fail-fast stdio servers (rmcp 1.7.0) die with `Connection closed` (regression 60c82ecbb0, v1.0.0+) `type/bug` `tool/mcp` `P2` `comp/tui-gateway`
- [#170515](https://github.com/NousResearch/hermes-agent/issues/170515) [Bug]: image_input_mode: native ignored by _model_supports_vision(); custom-provider aliases miss supports_vision `type/perf` `comp/agent` `tool/vision` `area/config`
- [#170514](https://github.com/NousResearch/hermes-agent/issues/170514) [Feature]: Document the `MessageEvent` fields a platform plugin may set `type/docs` `comp/plugins` `P3`
- [#170506](https://github.com/NousResearch/hermes-agent/issues/170506) [Feature]: Allow /goal in Hermes Desktop to be sent with image/file attachments `type/feature` `P3` `comp/desktop` `desktop/chat`
- [#170495](https://github.com/NousResearch/hermes-agent/issues/170495) [Bug]: MCP sampling on the Anthropic OAuth auxiliary route returns tool names with the mcp__ wire prefix `type/bug` `comp/agent` `tool/mcp` `provider/anthropic`
- [#170489](https://github.com/NousResearch/hermes-agent/issues/170489) [Bug]: The v1 line fails `git fsck --strict`: zeroPaddedFilemode `type/bug` `P3`
- [#170487](https://github.com/NousResearch/hermes-agent/issues/170487) [Feature]: Desktop: narrower icon rail and tighter chat list spacing for portrait monitors `type/feature` `P3` `comp/desktop` `desktop/settings`
- [#170485](https://github.com/NousResearch/hermes-agent/issues/170485) [Bug]: 1.0.4: assistant response text swallowed by the collapsed "Worked"/"thinking" blocks `type/bug` `P2` `comp/desktop` `desktop/chat`

#### 🔒 Closed Issues
- [#170344](https://github.com/NousResearch/hermes-agent/issues/170344) [Bug]: Fallback-model switch notice never reaches ACP editors (gateway ACP drops status.update)
- [#170343](https://github.com/NousResearch/hermes-agent/issues/170343) [Bug]: Profile MCP servers' tools drop out of a gateway ACP session on some turns while the servers stay connected
- [#157260](https://github.com/NousResearch/hermes-agent/issues/157260) [Bug]: Remote preview pane strips scripts, so live-dashboard (desktop_preview) shows a blank shell; ::preview works

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,880 · **Open issues:** 12,680 · **Last push:** <1h ago

On December 16, 2026, there were no new releases for vLLM. However, significant developments included the merging of several notable pull requests, such as enabling automatic checkpoint prefetch on WekaFS and improving encoder cache reference management during zero-token steps. Key bug fixes addressed issues like the validation of EC region creation and enhancements to the Qwen4 architecture, specifically in cache management and kernel memory allocation. Among the new issues, a highlighted bug was the `draft_model` malfunction with standalone Qwen3.5 checkpoints, resulting in hidden-size mismatches. Overall, the day was marked by critical updates aimed at enhancing performance and stability across various components of the system.

#### ✅ Merged PRs
- [#68105](https://github.com/vllm-project/vllm/pull/68105) [Feature][Model Loader] Enable automatic checkpoint prefetch on WekaFS
- [#72425](https://github.com/vllm-project/vllm/pull/72425) [KV Offload] Expose ucx_backend_params on the P2P secondary tier
- [#71505](https://github.com/vllm-project/vllm/pull/71505) [ROCm][Perf][DSv4.1] Mono: TP4/TP8 decode seam mailbox, fused LM-head tail and step glue
- [#74297](https://github.com/vllm-project/vllm/pull/74297) [Refactor] Remove multiple dead code in models
- [#72409](https://github.com/vllm-project/vllm/pull/72409) [Bugfix][Scheduler] Release new encoder cache refs on zero-token running steps
- [#52869](https://github.com/vllm-project/vllm/pull/52869) [ROCm] Enable safe AITER MoE dispatch for Qwen3.6 on gfx12
- [#71549](https://github.com/vllm-project/vllm/pull/71549) [Bugfix][EC] Validate ec_cpu_bytes before creating the EC region
- [#74598](https://github.com/vllm-project/vllm/pull/74598) [Test][LoRA] Fix OLMoE base-output expectations with EP disabled
- [#74467](https://github.com/vllm-project/vllm/pull/74467) [Qwen4] Allow the NVFP4 KV cache for any Qwen4Exp architecture name
- [#73950](https://github.com/vllm-project/vllm/pull/73950) [Quantization] Support compressed-tensors MXFP6 MoE experts via Humming
- [#74292](https://github.com/vllm-project/vllm/pull/74292) [Core] Extract SparseSlidingWindowManager from DFlashSlidingWindowManager
- [#74531](https://github.com/vllm-project/vllm/pull/74531) [ROCm][Perf][DSv4.1] Let the DSpark draft MoE layers join EPLB on ROCm
- [#74492](https://github.com/vllm-project/vllm/pull/74492) [Bugfix][Qwen4Exp] Fit the QSA indexer prefill tile to shared memory
- [#74433](https://github.com/vllm-project/vllm/pull/74433) [Build] Bump vllm-flash-attn to b995998 (flash-attention#234, #230, #223) and fix the SM90 hd512 combine warmup
- [#74574](https://github.com/vllm-project/vllm/pull/74574) [Refactor] Deduplicate fused_eh_norm and sparse indexer helpers
- [#73891](https://github.com/vllm-project/vllm/pull/73891) [Bugfix][MM] Drop the trailing generation prompt from the PPL tests
- [#70436](https://github.com/vllm-project/vllm/pull/70436) [ROCm][Kernel] Migrate Octave ops to libtorch stable and remove _C on ROCm
- [#74481](https://github.com/vllm-project/vllm/pull/74481) [ROCm][Docker] Bump AMD_KERNELS_TAG to v20261214.02+a275fea
- [#66146](https://github.com/vllm-project/vllm/pull/66146) [Bugfix][EPLB] Report async EPLB worker failures to fault tolerance instead of stalling
- [#60504](https://github.com/vllm-project/vllm/pull/60504) [Perf][MoE] Add tuned Triton FusedMoE configs for Gemma 4 26B-A4B (E=128)
- [#74548](https://github.com/vllm-project/vllm/pull/74548) [Bugfix][Model] Stage SigLIP2 NaFlex cu_seqlens in pinned memory
- [#72647](https://github.com/vllm-project/vllm/pull/72647) [Qwen4Exp] cleanup qwen_sparse_attention layer type
- [#61746](https://github.com/vllm-project/vllm/pull/61746) [Feature][DSv4.1][NIXL] Enable PCP Prefill with NIXL P/D
- [#73066](https://github.com/vllm-project/vllm/pull/73066) [KV Connector][Mooncake] Support request-mode PCP on both P and D
- [#73357](https://github.com/vllm-project/vllm/pull/73357) [Bugfix][PCP] Partition MRV2 memory profile by moe_gathers_tokens
- [#73713](https://github.com/vllm-project/vllm/pull/73713) [Bugfix][MM] Exclude chat turn tokens from the Gemma PPL tests
- [#67445](https://github.com/vllm-project/vllm/pull/67445) [ROCm][RDNA] ROCM_RDNA_ATTN: gfx1150..gfx1153 and RDNA4 tables, default on gfx115x

#### 🐛 New Issues
- [#74403](https://github.com/vllm-project/vllm/issues/74403) [Bug]: draft_model with a standalone Qwen3.5 checkpoint is rewritten to Qwen3_5MTP and fails with a hidden-size mismatch `qwen` 💬6
- [#74400](https://github.com/vllm-project/vllm/issues/74400) [Bug]: NIXL push mode needs transfer_id; missing it drops KV and stalls warmup `kv-connector` 💬3
- [#74412](https://github.com/vllm-project/vllm/issues/74412) [Bug]: ZAYA1.5 single_forward on ROCm no longer defaults cudagraph_mode to FULL_DECODE_ONLY `bug` `rocm` 💬3
- [#74656](https://github.com/vllm-project/vllm/issues/74656) [RFC][Frontend] Separate client requests from trusted service operations `RFC` `frontend` 💬2
- [#74352](https://github.com/vllm-project/vllm/issues/74352) [Bug]: Filesystem KV-cache offloading can wait indefinitely when PVC I/O hangs `bug` 💬2
- [#74373](https://github.com/vllm-project/vllm/issues/74373) [Bug]: Humming `self.locks` and `zero_bias` are reallocated out-of-place on `reload_weights()`, causing GPU livelock on warm-cache CUDA Graph replay `bug` `quantization` 💬2
- [#74359](https://github.com/vllm-project/vllm/issues/74359) [Bug]: With two different GPUs in the machine, device capability is read from NVML device 0, not from the GPU the model runs on 💬2
- [#74395](https://github.com/vllm-project/vllm/issues/74395) [Bug]: Signed int32 row-offset overflow in _rmsnorm_nw_kernel (kernels/mhc/triton.py) `rocm` 💬2
- [#74426](https://github.com/vllm-project/vllm/issues/74426) [Bug]: Signed int32 pointer-offset overflow in MiniMax-M3 _swiglu_oai_kernel (minimax_m3/amd/ops/swiglu_oai.py) `rocm` `minimax` 💬2
- [#74431](https://github.com/vllm-project/vllm/issues/74431) [Bug]: Signed int32 pointer-offset overflow in Inkling _q_kernel (inkling/{nvidia,amd}/ops/qkvr_prep.py) `rocm` `nvidia` `inkling` 💬2
- [#74385](https://github.com/vllm-project/vllm/issues/74385) [Bug]: Chat templates with value-dependent ordering silently misalign prompt embeddings `bug` 💬2
- [#74673](https://github.com/vllm-project/vllm/issues/74673) [Bug]: `ZayaCCA.process_weights_after_loading()` reallocates derived weights out-of-place and never invalidates `_weight_args`, breaking weight reloads in both eager and CUDA Graph modes `bug` 💬1
- [#74664](https://github.com/vllm-project/vllm/issues/74664) [Bug]: TP2 × PP4 + `--decode-context-parallel-size 2` + `--kv-cache-dtype fp8` (FlashMLA) crashes at start-up with an illegal memory access in the dense fp8 decode kernel, on DCP rank 1 only 💬1
- [#74659](https://github.com/vllm-project/vllm/issues/74659) [Bug]: Device memory outside the KV pool ratchets up in multi-GB steps on a hybrid Qwen3.5 embedding server (v0.33.0); only a restart reclaims it `qwen` 💬1
- [#74491](https://github.com/vllm-project/vllm/issues/74491) [RFC]: Region-level PaddingSpec for Direct Reload, LoadPlan, and Randomized Weight Checker `RFC` `quantization` 💬1
- [#74610](https://github.com/vllm-project/vllm/issues/74610) [Bug]: [CPU Backend] ARM auto binding assumes no SMT and shares reserved physical cores with workers `cpu` 💬1
- [#74501](https://github.com/vllm-project/vllm/issues/74501) [Performance]: 2D M-RoPE launches 4 kernels and allocates 3 intermediate cos/sin buffers per layer instead of direct-indexing cos_sin_cache 💬1
- [#74394](https://github.com/vllm-project/vllm/issues/74394) [Bug]: Signed int32 pointer-offset overflow in batch-invariant mean_kernel (determinism/batch_invariant.py) `batch-invariance` 💬1
- [#74441](https://github.com/vllm-project/vllm/issues/74441) [RFC] Native support for Meta MobileMoE / MobileLLM-Pro / MobileLLM-R2 💬1
- [#74457](https://github.com/vllm-project/vllm/issues/74457) [RFC]: Per-stage dual batch overlap under pipeline parallelism, incl. DeepSeek-V4.1 decoder replay and Engram `rocm` `deepseek` 💬1
- [#74381](https://github.com/vllm-project/vllm/issues/74381) [Qwen4 / QSA] Uncalibrated fp8 KV degrades long-horizon coding on Ampere sm_86; add int8_per_token_head or calibrated scaling (+ cudagraph VRAM workaround) `qwen` `quantization` 💬1
- [#74329](https://github.com/vllm-project/vllm/issues/74329) [Release][Inkling2] v0.35.0 ships the #70043 same-step prefix-hit hazard on short-conv models; fixed on main by #70473, not in any release `inkling` 💬1
- [#74641](https://github.com/vllm-project/vllm/issues/74641) [Performance]: Qwen3-VL text backbone class hook, so a platform can wrap its forward `qwen`
- [#74642](https://github.com/vllm-project/vllm/issues/74642) [Performance]: Qwen3-VL vision tower class hook, so a platform can wrap its forward `qwen`
- [#74634](https://github.com/vllm-project/vllm/issues/74634) [Bug]: Qwen4Exp MTP drafter reads every checkpoint shard (target experts included) at load time `bug` `qwen`
- [#74632](https://github.com/vllm-project/vllm/issues/74632) [Bug][XPU]: pipeline parallelism hangs during engine start-up in the default graphs mode `intel-gpu`
- [#74635](https://github.com/vllm-project/vllm/issues/74635) [Bug]: /v1/realtime silently drops an utterance sent while the previous one is still decoding `bug`
- [#74630](https://github.com/vllm-project/vllm/issues/74630) [Bug]: CompressedTensorsWNA8O8Int._take_act_scale() breaks CUDA Graph pointer stability on reload_weights() `bug` `quantization`
- [#74618](https://github.com/vllm-project/vllm/issues/74618) Follow-up to #70767: structured output and BOS-sensitivity — regression and opt-in mitigation `structured-output`
- [#74455](https://github.com/vllm-project/vllm/issues/74455) [RFC]: Optimize shared-prefix generative scoring by reducing CPU and IPC overhead `RFC`
- [#74612](https://github.com/vllm-project/vllm/issues/74612) [Bug]: Mamba checkpoint missing from CPU cache after async MTP decode
- [#74605](https://github.com/vllm-project/vllm/issues/74605) [Bug]: CPU offload can miss a Mamba checkpoint produced during async MTP decode
- [#74604](https://github.com/vllm-project/vllm/issues/74604) [RFC]: Add Heterogeneous runner to vllm-ci `RFC`
- [#74596](https://github.com/vllm-project/vllm/issues/74596) [Bug]: causal_conv1d_fn() calls .resize_() on caller metadata.batch_ptr inside Triton grid(META) `bug`
- [#74584](https://github.com/vllm-project/vllm/issues/74584) [Bug]: LoRARequest(load_inplace=True) in LLM.generate / AsyncLLM.generate reloads the adapter from disk on every engine step
- [#74569](https://github.com/vllm-project/vllm/issues/74569) [Performance]: Every intra-node worker recompiles the same Triton JIT warmup keys during multi-GPU cold start
- [#74461](https://github.com/vllm-project/vllm/issues/74461) [RFC]: DeepSeek-V4.1-Flash Performance Optimization on ROCm (MI355X) (Tracker) `rocm` `RFC` `deepseek` `DSv4`
- [#74515](https://github.com/vllm-project/vllm/issues/74515) [Feature]: Support token-only /generative_scoring with --skip-tokenizer-init in Python
- [#74514](https://github.com/vllm-project/vllm/issues/74514) [Performance]: Pooling byte responses incur a worker handoff per row `pooling`
- [#74562](https://github.com/vllm-project/vllm/issues/74562) [Bug]: FlexAttention hits the dynamo recompile limit on Gemma 3 (sliding-window + full layers)
- [#74552](https://github.com/vllm-project/vllm/issues/74552) [RFC]: Expert-wise MoE offloading on NVLink-C2C coherent systems (GH200 / GB200) with NUMA-placed expert tensors `RFC` `quantization`
- [#74550](https://github.com/vllm-project/vllm/issues/74550) [RFC]: Expert-wise MoE offloading on NVLink-C2C coherent systems (GH200 / GB200) with NUMA-placed expert tensors `RFC` `quantization`
- [#74539](https://github.com/vllm-project/vllm/issues/74539) [Bug]: A late filesystem encoder-cache read miss deletes a peer's newly published entry
- [#74507](https://github.com/vllm-project/vllm/issues/74507) [Bug]: Extensible KV cache sizing drops the sampler's warmed-up buffers, so torch's cache grows by GiBs under load `bug`
- [#74388](https://github.com/vllm-project/vllm/issues/74388) [Bug]: Spec decode padding corrupts the recurrent state of a 1-token prompt on hybrid Mamba/GDN models `bug`
- [#74449](https://github.com/vllm-project/vllm/issues/74449) [RFC][Rust Frontend]: Extension composition and lifecycle for the supervised worker `rust`
- [#74425](https://github.com/vllm-project/vllm/issues/74425) [Bug]: Signed int32 pointer-offset overflow in _fused_gdn_gated_rms_norm_kernel (qwen3_5/common/fused_gdn_gated_norm.py) `qwen`
- [#74417](https://github.com/vllm-project/vllm/issues/74417) [Feature]: Reuse the CPU weight backup on level-1 sleep instead of copying the weights again (4.4x faster sleep, removes P/D KV slowdown)
- [#74405](https://github.com/vllm-project/vllm/issues/74405) [Feature] Disaggregated inference with CUDA vLLM peers (GPU ↔ Neuron) in NeuronNixlConnector `feature request` `kv-connector`
- [#74402](https://github.com/vllm-project/vllm/issues/74402) [Bug]: Signed int32 pointer-offset overflow in _post_expert_finalize_kernel and _post_expert_finalize_loop_kernel (post_expert_norm.py)
- [#74401](https://github.com/vllm-project/vllm/issues/74401) [Bug]: Signed int32 pointer-offset overflow in _reduce_partitions (flydsl_turboquant_decode.py and flydsl_ultraquant_decode.py)
- [#74378](https://github.com/vllm-project/vllm/issues/74378) [Bug]: FlashInfer CUTLASS rejects the shared FC1 scale for packed NVFP4 MoE input `bug` `nvidia` `quantization`
- [#74377](https://github.com/vllm-project/vllm/issues/74377) [Bug]: Spurious "engine core exited unexpectedly" warning on normal LLM script exit
- [#74364](https://github.com/vllm-project/vllm/issues/74364) [Performance]: Encoder CUDA-graph manager seams for static-shape backends (budget inputs, host batches, scatter)
- [#74355](https://github.com/vllm-project/vllm/issues/74355) [Performance]: Qwen3-VL processor tokenizes HF text that vLLM discards `qwen`
- [#74354](https://github.com/vllm-project/vllm/issues/74354) [Performance]: OpenCV video loader decodes each clip twice to check its frame count
- [#74346](https://github.com/vllm-project/vllm/issues/74346) [Bug]: Signed int32 token-offset overflow in minimax_rms_norm/rms_norm_tp.py Triton fallback kernels `minimax`
- [#74341](https://github.com/vllm-project/vllm/issues/74341) [Performance]: `count_expert_num_tokens` has O(E * N) redundant global memory reads for large prefill batches
- [#74337](https://github.com/vllm-project/vllm/issues/74337) [Bug]: Signed int32 offset overflow in default FLA L2Norm kernel l2norm_fwd_kernel2 (l2norm.py)
- [#74332](https://github.com/vllm-project/vllm/issues/74332) [Bug]: A free duplicate prefix block can delay admission while another copy is in use

#### 🔒 Closed Issues
- [#72840](https://github.com/vllm-project/vllm/issues/72840) [Bug]: [ROCm][RDNA4] Cold long-context prefill is ~18x slower than warm (prefix-cached) prefill on Qwen3.8-27B (GDN) — gfx1201, ~400 tok/s effective
- [#61453](https://github.com/vllm-project/vllm/issues/61453) [Bug]: DP > 1 + MoE expert LoRA: each DP replica applies its own LoRA state to tokens gathered from all replicas (dropped or cross-applied expert delta)
- [#72482](https://github.com/vllm-project/vllm/issues/72482) [Bug]: NixlConnector over UCX TCP: engine host memory grows with large KV transfers and is not released; prefill engines OOMKilled after a peer is killed
- [#70000](https://github.com/vllm-project/vllm/issues/70000) [Feature]: RowParallelLinear and RowParallelLinearWithLoRA: add the bias after the all-reduce; hook for out-of-tree LoRA layers
- [#67275](https://github.com/vllm-project/vllm/issues/67275) [RFC][Performance] Generic batch-size-aware matmul configs for untuned batch-invariant shapes
- [#59057](https://github.com/vllm-project/vllm/issues/59057) [Bug]: vllm/vllm-openai:v0.30.0-cu129 crashes on import: operator torchvision::nms does not exist
- [#63310](https://github.com/vllm-project/vllm/issues/63310) [Bug]: Responses API rejects assistant input items without "type" (output_text content)
- [#66144](https://github.com/vllm-project/vllm/issues/66144) [Bug]: With --enable-fault-tolerance, an async EPLB worker exception stalls EPLB silently instead of making the engine UNHEALTHY
- [#74271](https://github.com/vllm-project/vllm/issues/74271) [Bug][ROCm]: `import vllm` makes triton-rocm's libtriton segfault when it loads afterwards
- [#68242](https://github.com/vllm-project/vllm/issues/68242) [Installation]: ROCm 0.34.x Invalid Wheel-Version in WHEEL file: None
- [#67170](https://github.com/vllm-project/vllm/issues/67170) [Feature]:
- [#73198](https://github.com/vllm-project/vllm/issues/73198) [Bug] The amazon-fmr-ergo image ships an LMCache version whose connector can't load, which turns off the hybrid KV cache manager
- [#74501](https://github.com/vllm-project/vllm/issues/74501) [Performance]: 2D M-RoPE launches 4 kernels and allocates 3 intermediate cos/sin buffers per layer instead of direct-indexing cos_sin_cache
- [#74261](https://github.com/vllm-project/vllm/issues/74261) [Bug]: Rust frontend: `vllm-rs render` memory grows with the number of multimodal requests it prepares at once, and nothing bounds it
- [#74605](https://github.com/vllm-project/vllm/issues/74605) [Bug]: CPU offload can miss a Mamba checkpoint produced during async MTP decode
- [#74550](https://github.com/vllm-project/vllm/issues/74550) [RFC]: Expert-wise MoE offloading on NVLink-C2C coherent systems (GH200 / GB200) with NUMA-placed expert tensors
- [#74282](https://github.com/vllm-project/vllm/issues/74282) [Bug][KV Offload]: A finished request's drain is abandoned by the idle steps that wait for an in-flight store
- [#69377](https://github.com/vllm-project/vllm/issues/69377) [Bug][XPU][INC] ARK weight post-processing fragments the allocator (~9.5 GiB reserved, unused); Qwen3.6-27B-int4-AutoRound cannot boot on one 32 GB B70
- [#65131](https://github.com/vllm-project/vllm/issues/65131) [Bug]: Sync KV load-failure recovery triggers num_output_placeholders assertion on v0.29.0 and v0.32.0

### SGLang (`sgl-project/sglang`)

**Stars:** 39,872 · **Open issues:** 8,949 · **Last push:** <1h ago

On December 16, 2026, there were no new releases for SGLang, but several significant pull requests were merged. Key updates included a fix to ensure the engine respects CUDA_DEVICE_MAX_CONNECTIONS during launch, a consolidation of kernel registration and dispatch systems, and enhancements to the Amazon Ergo agentic long-context section in the documentation. Additionally, a new feature was introduced to serve Cloudflare/clef-2 on the /v1/systemone endpoint. On the issue front, multiple bugs related to signed int32 pointer-offset overflows were reported, highlighting potential stability concerns in various kernels, including _fused_scale_shift_4d_kernel and _gemma_rmsnorm_kernel.

#### ✅ Merged PRs
- [#57726](https://github.com/sgl-project/sglang/pull/57726) [Fix] ci: Give each FlashInfer version its own stable source directory
- [#58257](https://github.com/sgl-project/sglang/pull/58257) [Fix] engine: Respect CUDA_DEVICE_MAX_CONNECTIONS at launch
- [#58444](https://github.com/sgl-project/sglang/pull/58444) [Test] [NPU] HiCache: add GLM-5.3 1P1D 16P DCP dummy case
- [#58085](https://github.com/sgl-project/sglang/pull/58085) [Refactor] kernels: Consolidate registration, runtime dispatch and test matrices
- [#58086](https://github.com/sgl-project/sglang/pull/58086) [Refactor] env: Share lazy readers and device diagnostics
- [#58439](https://github.com/sgl-project/sglang/pull/58439) [Doc] cookbook: Add the Amazon Ergo agentic long-context section and refresh SemiAnalysis AgentX launches
- [#58258](https://github.com/sgl-project/sglang/pull/58258) [Test] scheduler: Build the components Scheduler stub tests exercise and drop the DFlash use_hc default
- [#58285](https://github.com/sgl-project/sglang/pull/58285) [Fix] openai: Apply --trust-request-chat-template on every route that renders a chat template
- [#58025](https://github.com/sgl-project/sglang/pull/58025) [Refactor] lora: Name the LoRA capacity flags after host and device memory
- [#44364](https://github.com/sgl-project/sglang/pull/44364) [Fix] [NPU] qwen3.5: :bug: Support ModelSlim mixed gate/up precision
- [#58277](https://github.com/sgl-project/sglang/pull/58277) [Test] [NPU] qwen3.6-27b: update GPQA sampling config and accuracy baseline

#### 🐛 New Issues
- [#58335](https://github.com/sgl-project/sglang/issues/58335) [Bug] PP: scheduler watchdog kills the server when a later stage waits on upstream past the timeout 💬1
- [#58196](https://github.com/sgl-project/sglang/issues/58196) [Bug] Signed int32 pointer-offset overflow in _fused_scale_shift_4d_kernel (scale_shift_triton.py) 💬1
- [#58193](https://github.com/sgl-project/sglang/issues/58193) [Bug] Signed int32 pointer-offset overflow in _silu_and_mul_clamp_kernel (silu_and_mul_clamp_hip.py) 💬1
- [#58192](https://github.com/sgl-project/sglang/issues/58192) [Bug] Signed int32 pointer-offset overflow in _gemma_rmsnorm_kernel and _gemma_fused_add_rmsnorm_kernel (minimax_m3_rmsnorm.py) 💬1
- [#58190](https://github.com/sgl-project/sglang/issues/58190) [Bug] Signed int32 pointer-offset overflow in _qk_norm_kernel (rocm_muse_spark/muse_qk_norm.py) 💬1
- [#58188](https://github.com/sgl-project/sglang/issues/58188) [Bug] Signed int32 pointer-offset overflow in batch-invariant mean_kernel (batch_invariant_ops.py) 💬1
- [#58187](https://github.com/sgl-project/sglang/issues/58187) [Bug] Signed int32 pointer-offset overflow in _silu_mul_add_delta_kernel (marlin_lora_temp/activation.py) 💬1
- [#58186](https://github.com/sgl-project/sglang/issues/58186) [Bug] Signed int32 pointer-offset overflow in GDN fused projection split/reshape kernels (triton_gdn_fused_proj.py) 💬1
- [#58183](https://github.com/sgl-project/sglang/issues/58183) [Bug] Signed int32 pointer-offset overflow in diffusion _rotary_embedding_kernel (rotary_triton.py) 💬1
- [#58182](https://github.com/sgl-project/sglang/issues/58182) [Bug] Signed int32 pointer-offset overflow in Gemma4 fused RMSNorm residual kernels (gemma4_fused_ops.py) 💬1
- [#58178](https://github.com/sgl-project/sglang/issues/58178) [Bug] Signed int32 pointer-offset overflow in concat_and_cast_mha_k_kernel and concat_and_cast_mha_k_pad_kernel (mla_qk_prep.py) 💬1
- [#58176](https://github.com/sgl-project/sglang/issues/58176) [Bug] Signed int32 pointer-offset overflow in _fused_qk_complex_rope_kernel (vision_rope.py) 💬1
- [#58175](https://github.com/sgl-project/sglang/issues/58175) [Bug] Signed int32 pointer-offset overflow in _rms_norm_gate_fwd_kernel (muse_spark_norm_gate.py) 💬1
- [#58174](https://github.com/sgl-project/sglang/issues/58174) [Bug] Signed int32 pointer-offset overflow in _rmsnorm_scale_shift_kernel (rmsnorm_scale_shift_triton.py) 💬1
- [#58235](https://github.com/sgl-project/sglang/issues/58235) [Feature] Serve Cloudflare/clef-2 (Qwen4-MoE + joint schema head) on /v1/systemone 💬1
- [#58221](https://github.com/sgl-project/sglang/issues/58221) [Bug] LoRA adapter weights keep adapter_model.safetensors memory-mapped after loading 💬1
- [#58194](https://github.com/sgl-project/sglang/issues/58194) [Bug] Non-streaming request keeps the start of a stop string when the stop string spans the 50-token flush boundary 💬1
- [#58157](https://github.com/sgl-project/sglang/issues/58157) [Bug] Incomplete int64 widening in subblock_sparse _score_kernel: Q/K/O offsets still overflow signed int32 💬1
- [#58142](https://github.com/sgl-project/sglang/issues/58142) [Bug] Signed int32 pointer-offset overflow in _mhc_mix_output_kernel (magi2_preview.py) 💬1
- [#58140](https://github.com/sgl-project/sglang/issues/58140) [Bug] Signed int32 pointer-offset overflow in fused QK Gemma RMSNorm Triton kernels (qk_norm.py) 💬1
- [#58139](https://github.com/sgl-project/sglang/issues/58139) [Bug] Signed int32 pointer-offset overflow in _situ_and_mul_kernel (fused_marlin_moe.py) 💬1
- [#58477](https://github.com/sgl-project/sglang/issues/58477) [Bug]: `SmallFieldCopyPlan.__call__` fast path omits `src.is_pinned()` (passing pageable CPU pointers to CUDA kernel) and `cached_small_field_copy` omits `dst` device/flag guards
- [#58473](https://github.com/sgl-project/sglang/issues/58473) [Bug]: `torch.ops.sglang.magi2_mhc_mix_output` fake implementation omits `memory_format=torch.contiguous_format`, failing `torch.library.opcheck` on non-contiguous `streams`
- [#58472](https://github.com/sgl-project/sglang/issues/58472) [Bug]: `ViduS3VideoCodec._graphed_encode_tile()` omits weight-pointer and offload guards enforced by sibling `TileEncodeGraphs`, silently reading dangling GPU pointers after CPU offload/reload
- [#58463](https://github.com/sgl-project/sglang/issues/58463) [Bug] A completed stream can abort the next request that reuses its RID
- [#58451](https://github.com/sgl-project/sglang/issues/58451) [Bug] replace_parameter() skips in-place updates for Parameter-to-Tensor reloads, risking stale CUDA Graph pointers
- [#58450](https://github.com/sgl-project/sglang/issues/58450) [Bug] UnifiedRadixCache.release_host_resources() destroys host pools without waiting for _fenced_write_acks
- [#58443](https://github.com/sgl-project/sglang/issues/58443) [Bug] get_scheduler_metadata silently accepts negative cache_seqlens at plan time
- [#58440](https://github.com/sgl-project/sglang/issues/58440) DeepSeek-V4.1-Flash-1214: BOS-sensitive short-context collapse — regression and opt-in mitigation
- [#58397](https://github.com/sgl-project/sglang/issues/58397) [RFC] Extend automatic NUMA binding to additional accelerator backends
- [#58104](https://github.com/sgl-project/sglang/issues/58104) [Bug] Tracker: Signed int32 pointer-offset overflow across Triton kernels
- [#58293](https://github.com/sgl-project/sglang/issues/58293) [Bug] ShardedStateLoader silently half-loads tensors smaller than the target parameter (wrong TP layout / truncated shard)
- [#58262](https://github.com/sgl-project/sglang/issues/58262) [Bug] diffusion: apply_flashinfer_rope_qk_inplace dispatches FP32 inputs to 16-bit FlashInfer kernel
- [#58255](https://github.com/sgl-project/sglang/issues/58255) [Bug] Rust processor loses integer precision in tool JSON schemas before tool call parsing
- [#58227](https://github.com/sgl-project/sglang/issues/58227) [CI] test_server_args fails on main: test_rejects_fp4_kv_cache regex no longer matches after #55684
- [#58229](https://github.com/sgl-project/sglang/issues/58229) [Bug] Agentic trace replay reads prompt_tokens from a skipped leading turn
- [#58152](https://github.com/sgl-project/sglang/issues/58152) [CI] test_muse_moe_tile_bounds fails on main: E=64 verify tile no longer covers 321-512 rows after #58147
- [#58181](https://github.com/sgl-project/sglang/issues/58181) [Bug] Signed int32 pointer-offset overflow in _swiglu_oai_kernel (minimax_m3_swiglu.py)
- [#58163](https://github.com/sgl-project/sglang/issues/58163) [Bug] Signed int32 pointer-offset overflow (and wrong output stride) in MiniMax-M2 serial RMSNorm Triton kernels
- [#58150](https://github.com/sgl-project/sglang/issues/58150) [Feature] Sampled KV cache residency and reuse metrics for UnifiedRadixCache
- [#58113](https://github.com/sgl-project/sglang/issues/58113) [Bug] Per-tensor FP8 linear rounds the weights of fused q/k/v and gate/up layers again to the largest projection scale

#### 🔒 Closed Issues
- [#40843](https://github.com/sgl-project/sglang/issues/40843) [Bug] Severe repetition and degenerate loops in reasoning/output when serving GLM-5.3 with DFLASH speculative decoding
- [#51628](https://github.com/sgl-project/sglang/issues/51628) [Perf] Mamba2 _chunk_scan_fwd_kernel compiles during serving on NemotronH, stalling the first large prefills
- [#39216](https://github.com/sgl-project/sglang/issues/39216) [Bug] Client disconnect during active request crashes entire engine (uncaught asyncio.CancelledError bypasses except Exception)
- [#34920](https://github.com/sgl-project/sglang/issues/34920) [Bug] Kimi K3 decode crash: DSPARK target_verify + DCP → cumsum(extend_prefix_lens=None) in layers/dcp/planner.py
- [#30770](https://github.com/sgl-project/sglang/issues/30770) [Bug] Synchronous request preprocessing blocks the API event loop and delays health endpoints
- [#37111](https://github.com/sgl-project/sglang/issues/37111) [Bug] Qwen3.8-Flash-Next QSA + NEXTN decode graph silently corrupts output on GB10 TP2
- [#41926](https://github.com/sgl-project/sglang/issues/41926) [Bug] DCP fails for GLM-5.3-NVFP4 on B300
- [#44355](https://github.com/sgl-project/sglang/issues/44355) [Bug] Hybrid attention models can fail to start with speculative decoding and --disable-radix-cache
- [#44504](https://github.com/sgl-project/sglang/issues/44504) [Bug] update_weights_from_disk reports success when Qwen3.5-VL vision weights have unknown names (no warning for .bias)
- [#44188](https://github.com/sgl-project/sglang/issues/44188) [Bug] Dumper filter eval() enables scheduler-process RCE
- [#58196](https://github.com/sgl-project/sglang/issues/58196) [Bug] Signed int32 pointer-offset overflow in _fused_scale_shift_4d_kernel (scale_shift_triton.py)
- [#58193](https://github.com/sgl-project/sglang/issues/58193) [Bug] Signed int32 pointer-offset overflow in _silu_and_mul_clamp_kernel (silu_and_mul_clamp_hip.py)
- [#58192](https://github.com/sgl-project/sglang/issues/58192) [Bug] Signed int32 pointer-offset overflow in _gemma_rmsnorm_kernel and _gemma_fused_add_rmsnorm_kernel (minimax_m3_rmsnorm.py)
- [#58190](https://github.com/sgl-project/sglang/issues/58190) [Bug] Signed int32 pointer-offset overflow in _qk_norm_kernel (rocm_muse_spark/muse_qk_norm.py)
- [#58188](https://github.com/sgl-project/sglang/issues/58188) [Bug] Signed int32 pointer-offset overflow in batch-invariant mean_kernel (batch_invariant_ops.py)
- [#58187](https://github.com/sgl-project/sglang/issues/58187) [Bug] Signed int32 pointer-offset overflow in _silu_mul_add_delta_kernel (marlin_lora_temp/activation.py)
- [#58186](https://github.com/sgl-project/sglang/issues/58186) [Bug] Signed int32 pointer-offset overflow in GDN fused projection split/reshape kernels (triton_gdn_fused_proj.py)
- [#58183](https://github.com/sgl-project/sglang/issues/58183) [Bug] Signed int32 pointer-offset overflow in diffusion _rotary_embedding_kernel (rotary_triton.py)
- [#58182](https://github.com/sgl-project/sglang/issues/58182) [Bug] Signed int32 pointer-offset overflow in Gemma4 fused RMSNorm residual kernels (gemma4_fused_ops.py)
- [#58178](https://github.com/sgl-project/sglang/issues/58178) [Bug] Signed int32 pointer-offset overflow in concat_and_cast_mha_k_kernel and concat_and_cast_mha_k_pad_kernel (mla_qk_prep.py)
- [#58176](https://github.com/sgl-project/sglang/issues/58176) [Bug] Signed int32 pointer-offset overflow in _fused_qk_complex_rope_kernel (vision_rope.py)
- [#58175](https://github.com/sgl-project/sglang/issues/58175) [Bug] Signed int32 pointer-offset overflow in _rms_norm_gate_fwd_kernel (muse_spark_norm_gate.py)
- [#58174](https://github.com/sgl-project/sglang/issues/58174) [Bug] Signed int32 pointer-offset overflow in _rmsnorm_scale_shift_kernel (rmsnorm_scale_shift_triton.py)
- [#56580](https://github.com/sgl-project/sglang/issues/56580) [Bug] Cross-session visual embedding corruption from premature EPD EmbeddingPool slot reuse under concurrent requests
- [#58056](https://github.com/sgl-project/sglang/issues/58056) [CI] test_muse_moe_tile_bounds fails on main: E=64 verify tile now covers 321-512 rows
- [#54443](https://github.com/sgl-project/sglang/issues/54443) [Bug] Qwen3.8-27B video preprocessing returns HTTP 500 on CUDA OOM in decode and resize stages (no CPU fallback)
- [#58029](https://github.com/sgl-project/sglang/issues/58029) [CI] 5090-sm2 and 5090-sm5 hosts: nvidia-smi hangs in Install dependencies, every job times out after 20 min
- [#44535](https://github.com/sgl-project/sglang/issues/44535) [Bug] Out-of-vocab `stop_token_ids` crash the server in the min_new_tokens penalizer
- [#44523](https://github.com/sgl-project/sglang/issues/44523) [Feature] [RFC] Ownership boundaries for externally orchestrated checkpoint and restore
- [#44485](https://github.com/sgl-project/sglang/issues/44485) [Feature][Spec][Ngram] Freeze external-corpus SAMs into a compact layout after finalize()
- [#44470](https://github.com/sgl-project/sglang/issues/44470) [Bug] GPU-name-only MNNVL detection rejects OEM-named GB300 devices
- [#58227](https://github.com/sgl-project/sglang/issues/58227) [CI] test_server_args fails on main: test_rejects_fp4_kv_cache regex no longer matches after #55684
- [#58152](https://github.com/sgl-project/sglang/issues/58152) [CI] test_muse_moe_tile_bounds fails on main: E=64 verify tile no longer covers 321-512 rows after #58147
- [#58083](https://github.com/sgl-project/sglang/issues/58083) [CI] test_hicache_pp_sync_drain.py fails on main: 'UnifiedRadixCache' object has no attribute 'queued_backups'

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,269 · **Open issues:** 3,131 · **Last push:** <1h ago

Today, llama.cpp saw the release of several important updates, including version b13335, which fixed a crucial issue in the Metal backend regarding the kv_rows gather for non-multiples of 16 head sizes, and version b13334, which dropped the draft sampler for Markov-context DSpark drafts. Additionally, b13333 unified implementations for activation functions like sigmoid and hardsigmoid, enhancing efficiency in the SYCL backend. Among the most significant merged requests were improvements for wider MoE MMQ tiles on Blackwell and better cache management for rpc interactions. The day was marked by notable new issues, including a bug related to Vulkan flash attention on AMD RDNA3, which has generated attention in the community.

#### 🚀 New Releases
- [b13335](https://github.com/ggml-org/llama.cpp/releases/tag/b13335) b13335
- [b13334](https://github.com/ggml-org/llama.cpp/releases/tag/b13334) b13334
- [b13333](https://github.com/ggml-org/llama.cpp/releases/tag/b13333) b13333
- [b13332](https://github.com/ggml-org/llama.cpp/releases/tag/b13332) b13332
- [b13331](https://github.com/ggml-org/llama.cpp/releases/tag/b13331) b13331
- [b13327](https://github.com/ggml-org/llama.cpp/releases/tag/b13327) b13327
- [b13304](https://github.com/ggml-org/llama.cpp/releases/tag/b13304) b13304
- [b13302](https://github.com/ggml-org/llama.cpp/releases/tag/b13302) b13302
- [b13299](https://github.com/ggml-org/llama.cpp/releases/tag/b13299) b13299
- [b13298](https://github.com/ggml-org/llama.cpp/releases/tag/b13298) b13298

#### ✅ Merged PRs
- [#34814](https://github.com/ggml-org/llama.cpp/pull/34814) ci : fix cache name clash
- [#33473](https://github.com/ggml-org/llama.cpp/pull/33473) Use large scratch space used during prefill as MOE cache during decode
- [#34813](https://github.com/ggml-org/llama.cpp/pull/34813) ci : fix cache name clash with cpu
- [#34810](https://github.com/ggml-org/llama.cpp/pull/34810) ci : migrate windows ccache to buckets
- [#34669](https://github.com/ggml-org/llama.cpp/pull/34669) rpc : erase the cached graphs on the server when a buffer is freed
- [#34807](https://github.com/ggml-org/llama.cpp/pull/34807) ui: fix the Markdown editor's svg block test timing out on CI
- [#34798](https://github.com/ggml-org/llama.cpp/pull/34798) ui: sidebar peeks as icon keys, and its rows answer the pointer at once
- [#34115](https://github.com/ggml-org/llama.cpp/pull/34115) ui: MCP servers with simpler cards and details, and Hugging Face sign-in
- [#34571](https://github.com/ggml-org/llama.cpp/pull/34571) ggml-et: fix/unary tail
- [#33830](https://github.com/ggml-org/llama.cpp/pull/33830) vulkan: add native fp8 matmul support
- [#34769](https://github.com/ggml-org/llama.cpp/pull/34769) cuda : widen MoE MMQ tiles on Blackwell
- [#34636](https://github.com/ggml-org/llama.cpp/pull/34636) tests : check pre-tokenizer splits against HF tokenizers
- [#34265](https://github.com/ggml-org/llama.cpp/pull/34265) webgpu : fix ROPE src binding aliasing and BF16 src0 overflow in MUL_MAT_ID
- [#31845](https://github.com/ggml-org/llama.cpp/pull/31845) gguf : always write all tensor dimensions
- [#33137](https://github.com/ggml-org/llama.cpp/pull/33137) cuda : faster BF16 RMS_NORM for rows of 2049-4096 values
- [#34690](https://github.com/ggml-org/llama.cpp/pull/34690) convert : mark zaya1 non-special added tokens as user-defined
- [#34202](https://github.com/ggml-org/llama.cpp/pull/34202) llama : share the compute buffers of a draft context with its target
- [#34282](https://github.com/ggml-org/llama.cpp/pull/34282) AGENTS.md: no unsolicited third-party PR reviews
- [#34790](https://github.com/ggml-org/llama.cpp/pull/34790) server : fix flaky kv idle-slot test
- [#34789](https://github.com/ggml-org/llama.cpp/pull/34789) metal : fix the FA kv_rows gather for head sizes that are not multiples of 16
- [#34340](https://github.com/ggml-org/llama.cpp/pull/34340) spec : drop the draft sampler for Markov-context DSpark drafts and the draw chain for greedy ones
- [#34459](https://github.com/ggml-org/llama.cpp/pull/34459) [SYCL]: fix sigmoid, hardsigmoid, silu, hardswish in test-backend-ops
- [#33356](https://github.com/ggml-org/llama.cpp/pull/33356) cuda : fuse a BF16 rope with its F32 cast, BF16 input for rms_norm_mul_rope
- [#34414](https://github.com/ggml-org/llama.cpp/pull/34414) rpc : add a single-op SUPPORTS_OP command
- [#34739](https://github.com/ggml-org/llama.cpp/pull/34739) ui: open a ?q= link on its conversation instead of the new-chat screen
- [#34392](https://github.com/ggml-org/llama.cpp/pull/34392) CUDA: one warp per row for BF16 mat-vecs with short rows
- [#34260](https://github.com/ggml-org/llama.cpp/pull/34260) opencl : fix tail OOB reads and barrier divergence in MoE GEMM kernels
- [#34756](https://github.com/ggml-org/llama.cpp/pull/34756) opencl : do not infer is_causal in ggml_cl_flash_attn_prefill_bin
- [#34729](https://github.com/ggml-org/llama.cpp/pull/34729) ci: add hf_xet dependency to ccache-buckets action
- [#28027](https://github.com/ggml-org/llama.cpp/pull/28027) opencl: fix missing element squaring in RMSNorm
- [#34749](https://github.com/ggml-org/llama.cpp/pull/34749) ci : disable ccache-buckets for riscv
- [#34748](https://github.com/ggml-org/llama.cpp/pull/34748) ci : revert only install/build hf_xet when required
- [#34647](https://github.com/ggml-org/llama.cpp/pull/34647) llama : enable Hadamard-folded weights for Qwen4-Exp
- [#34431](https://github.com/ggml-org/llama.cpp/pull/34431) model : use erf GELU for Spark and DFlash
- [#34746](https://github.com/ggml-org/llama.cpp/pull/34746) ci : install python for ui-publish
- [#34743](https://github.com/ggml-org/llama.cpp/pull/34743) ci : only install/build hf_xet when required
- [#34738](https://github.com/ggml-org/llama.cpp/pull/34738) mtmd: support fishaudio/fish-audio-realtime1-mini (audio in, text out)
- [#34732](https://github.com/ggml-org/llama.cpp/pull/34732) HIP: use 2 rows per block in MMVQ for RDNA2 at 2-8 columns
- [#34628](https://github.com/ggml-org/llama.cpp/pull/34628) opencl: fix static buf crash and memory leak
- [#34736](https://github.com/ggml-org/llama.cpp/pull/34736) ggml-hrx : centralize kernel registration and generate kernel inventory
- [#34725](https://github.com/ggml-org/llama.cpp/pull/34725) CUDA: split up common.cuh header
- [#33624](https://github.com/ggml-org/llama.cpp/pull/33624) ggml : fix circular pad wrap_around when padding exceeds size
- [#33343](https://github.com/ggml-org/llama.cpp/pull/33343) ggml-cpu : use AVX-VNNI in the Q4_K 8x8 repack GEMM
- [#34580](https://github.com/ggml-org/llama.cpp/pull/34580) ggml-cpu(s390x): prefetch for better tg performance
- [#34492](https://github.com/ggml-org/llama.cpp/pull/34492) ggml-cpu: set GGML_AVX512_VBMI in the MSVC branch
- [#34051](https://github.com/ggml-org/llama.cpp/pull/34051) ggml-cpu: fall back to /dev/tcm when /dev/tcm_sync_mem is unavailable
- [#34245](https://github.com/ggml-org/llama.cpp/pull/34245) Fix ZenDNN build
- [#33482](https://github.com/ggml-org/llama.cpp/pull/33482) HIP: staged uploads for mmapped weights
- [#34354](https://github.com/ggml-org/llama.cpp/pull/34354) ggml-hip : fix LLVM 21 segfault in gated-delta-net-mma
- [#34104](https://github.com/ggml-org/llama.cpp/pull/34104) vulkan : use LOAD_VEC_A=8 with packed16 dequant for IQ3_S and IQ3_XXS
- [#34421](https://github.com/ggml-org/llama.cpp/pull/34421) vulkan: support the internal op ggml_internal_top_k_rows
- [#34197](https://github.com/ggml-org/llama.cpp/pull/34197) vulkan: add n-first quantized matmul for faster AMD GCN prompt processing
- [#34726](https://github.com/ggml-org/llama.cpp/pull/34726) server : run CI jobs on HF jobs and self-hosted ARM64 Windows
- [#34207](https://github.com/ggml-org/llama.cpp/pull/34207) cuda : compute the hc_pre weights inside the hc_pre kernel
- [#34723](https://github.com/ggml-org/llama.cpp/pull/34723) build-3rd-party : run on HF jobs
- [#34674](https://github.com/ggml-org/llama.cpp/pull/34674) ci: re-enable RISC-V CI for PR triggers
- [#34243](https://github.com/ggml-org/llama.cpp/pull/34243) ggml-hrx : add elementwise ops, CONCAT and PAD
- [#34720](https://github.com/ggml-org/llama.cpp/pull/34720) ui: fix lint on master by ordering the server store's methods
- [#34046](https://github.com/ggml-org/llama.cpp/pull/34046) models: qwen35/qwen35moe: move inp_out_ids crop before wo in last layer
- [#34717](https://github.com/ggml-org/llama.cpp/pull/34717) ui : run read-only jobs on the hf-jobs-cpu-performance runners
- [#34713](https://github.com/ggml-org/llama.cpp/pull/34713) workflows : migrate ubuntu-slim jobs to HF cpu-upgrade runners
- [#34391](https://github.com/ggml-org/llama.cpp/pull/34391) sycl: fix CONV_2D_DW crash for BF16 on SYCL

#### 🐛 New Issues
- [#34760](https://github.com/ggml-org/llama.cpp/issues/34760) Eval bug: Vulkan coopmat1 flash attention on AMD RDNA3/RDNA3.5: output changes by 1 fp16 ulp when a masked KV cell's V is negative (0 × negative V = −0) 💬2
- [#34800](https://github.com/ggml-org/llama.cpp/issues/34800) Eval bug: OpenCL flash attention with f16/q8_0/q4_0 KV is disabled on Adreno A7x; the E031 compiler crash comes from one loop in q1_vec 💬2
- [#34775](https://github.com/ggml-org/llama.cpp/issues/34775) Feature Request: add a PPU backend for T-Head Zhenwu AI accelerators `enhancement`
- [#34761](https://github.com/ggml-org/llama.cpp/issues/34761) Feature Request: --embedding is using a lot of cpu even and very little cpu even if fit=off `enhancement` 💬2
- [#34755](https://github.com/ggml-org/llama.cpp/issues/34755) [Bug] llama-server crashes with stack overflow (0xc00000fd) on first request when model layers are offloaded to system RAM (regression between b13043 and b13265) `bug-unconfirmed` 💬1
- [#34801](https://github.com/ggml-org/llama.cpp/issues/34801) Refactor: move quantize logic out of libllama
- [#34797](https://github.com/ggml-org/llama.cpp/issues/34797) Misc. bug: GGUF writer checks an uninitialized tensor buffer when writing a context read from a file `bug-unconfirmed`
- [#34796](https://github.com/ggml-org/llama.cpp/issues/34796) Eval bug: HIP Flash Attention output changes when a fully masked V row is negative on gfx1103 `bug-unconfirmed`
- [#34794](https://github.com/ggml-org/llama.cpp/issues/34794) Misc. bug: common_log_flush() can hang when the log queue is full `bug-unconfirmed`
- [#34785](https://github.com/ggml-org/llama.cpp/issues/34785) Feature Request: RPC / Work with parameter to expose manual VRAM `enhancement`
- [#34780](https://github.com/ggml-org/llama.cpp/issues/34780) Eval bug: metal: direct F16/BF16 mul_mm path is slower with mmap'd weights (row alignment) and for large shapes
- [#34779](https://github.com/ggml-org/llama.cpp/issues/34779) Feature Request: Add TiDAR Support in llama.cpp for Zaya 1.5 `enhancement`
- [#34762](https://github.com/ggml-org/llama.cpp/issues/34762) Misc. bug: kv-cache : reserve graph overestimates n_pool by n_seq_max under unified KV cache `bug-unconfirmed`
- [#34767](https://github.com/ggml-org/llama.cpp/issues/34767) Eval bug: CUDA: Limite-1B-Violetto F16 repeats G tokens, first non-finite output at block 1 FFN down projection `bug-unconfirmed`
- [#34765](https://github.com/ggml-org/llama.cpp/issues/34765) Misc. bug: more remote signaling baked into build process `bug-unconfirmed`
- [#34759](https://github.com/ggml-org/llama.cpp/issues/34759) Eval bug: common: llama_memory_clear() is called before llama_synchronize() after warmup and in common_context_can_seq_rm, so in-flight decodes can write the KV cache after the clear
- [#34753](https://github.com/ggml-org/llama.cpp/issues/34753) vulkan: #34421 dequant_cache regresses Qwen4 prefill (-5% to -9%) and grows prealloc_x on AMD RDNA1 (gfx1013)
- [#34745](https://github.com/ggml-org/llama.cpp/issues/34745) Research: query-agnostic KV-cache compression (KVzip) in a llama.cpp fork
- [#34731](https://github.com/ggml-org/llama.cpp/issues/34731) ggml-cpu: SVE K-quant dot products wrong at 512+ bit vector lengths

#### 🔒 Closed Issues
- [#19482](https://github.com/ggml-org/llama.cpp/issues/19482) Misc. bug: larger model loading on ROCm hangs
- [#34689](https://github.com/ggml-org/llama.cpp/issues/34689) Misc. bug: zaya1 converter leaves added tokens as NORMAL, tool tags get split into 9 tokens
- [#34388](https://github.com/ggml-org/llama.cpp/issues/34388) Feature Request: CUDA graphs for prompt micro-batches when a model is split over several GPUs
- [#34532](https://github.com/ggml-org/llama.cpp/issues/34532) '
- [#34594](https://github.com/ggml-org/llama.cpp/issues/34594) Eval bug: opencl: ggml_cl_flash_attn_prefill_bin infers is_causal on NULL-mask attention
- [#33601](https://github.com/ggml-org/llama.cpp/issues/33601) cuda/cpu/vulkan: `wrap_around` in `ggml_pad_ext_circular` (`pad.cu`, `ops.cpp`, `pad.comp`) produces negative indices and out-of-bounds global reads when `lp > ne`
- [#32411](https://github.com/ggml-org/llama.cpp/issues/32411) RISC-V SpacemiT: K3 TCM device path mismatch causes heap fallback

### Ollama (`ollama/ollama`)

**Stars:** 190,251 · **Open issues:** 5,187 · **Last push:** <1h ago

On December 16, 2026, Ollama released version v0.40.23-rc0, which includes enhancements such as the addition of five new error types and improved context in the documentation, as well as the staging of Qwen4 and 3.8 flash next PLE rows from host files. Significant merged pull requests include the maintenance of sorted expert batches on MLX’s per-expert kernel and the introduction of a D3.1 nano prefix for bidirectional MLX scoring. Among the newly reported issues, #20531 stands out due to a conflict between response formatting and tool calls, leading to challenges for users when seeking final answers in their interactions.

#### 🚀 New Releases
- [v0.40.23-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.23-rc0) v0.40.23

#### ✅ Merged PRs
- [#20494](https://github.com/ollama/ollama/pull/20494) qwen4: keep sorted expert batches on MLX's per-expert kernel
- [#19729](https://github.com/ollama/ollama/pull/19729) Add D3.1 nano prefix bidirectional MLX scoring

#### 🐛 New Issues
- [#20531](https://github.com/ollama/ollama/issues/20531) Combining response_format with tools prevents tool calls and forces a final answer `bug` 💬3
- [#20535](https://github.com/ollama/ollama/issues/20535) Objective-C .m and .mm and C++ .cxx files rejected when uploading files `bug` 💬1
- [#20538](https://github.com/ollama/ollama/issues/20538) launch: OpenCode V1 fails with a V2 session database `bug`
- [#20532](https://github.com/ollama/ollama/issues/20532) Answer Claude Code's auto-mode safety check (safeguards / safeguard_results) with a local model
- [#20529](https://github.com/ollama/ollama/issues/20529) Claude Desktop: Connect never succeeds when cloud models are off, so the model picker never appears
- [#20528](https://github.com/ollama/ollama/issues/20528) Model request: Terminus 1 (1.7B multilingual, spark2_5)
- [#20522](https://github.com/ollama/ollama/issues/20522) cloud API Responses API returns `function_call` for a `custom` tool instead of `custom_tool_call` `bug`
- [#20517](https://github.com/ollama/ollama/issues/20517) MLX runner: DFlash2 models drop the whole prefix cache on any small rewind once the prompt passes the draft's sliding window (qwen4:35b-a3b-dflash2-nvfp4)
- [#20509](https://github.com/ollama/ollama/issues/20509) OpenAI streaming usage reports zero throughput for sub-millisecond evaluations `bug`
- [#20495](https://github.com/ollama/ollama/issues/20495) Record the upstream source of library models

#### 🔒 Closed Issues
- [#12082](https://github.com/ollama/ollama/issues/12082) Option to set a system prompt directly in the Ollama app
- [#19747](https://github.com/ollama/ollama/issues/19747) Vulkan on RX 5700 XT (RDNA1): prompt processing ~13x slower than upstream llama.cpp Vulkan (40 vs ~540 t/s)
- [#20224](https://github.com/ollama/ollama/issues/20224) [Ollama desktop] Setting for agent customization prompt

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,075 · **Open issues:** 6,442 · **Last push:** <1h ago

On December 16, 2026, LiteLLM released versions v1.113.5 and v1.112.7, with the former introducing enhancements through 13 merged pull requests, including notable fixes for model routing and response handling. Among the most significant changes, the update improved proxy functionalities, allowing teams under an organization to utilize specific models effectively while resolving multiple bugs related to message streams and API timeouts. Additionally, version v1.112.7 also incorporated 10 PRs, although specific details were not highlighted. A critical issue surfaced today regarding an APITimeoutError in the litellm.Timeout, emphasizing ongoing challenges within the system's performance. Overall, the day was marked by meaningful updates that enhance functionality and resolve pressing issues.

#### 🚀 New Releases
- [v1.113.5](https://github.com/BerriAI/litellm/releases/tag/v1.113.5) v1.113.5
- [v1.112.7](https://github.com/BerriAI/litellm/releases/tag/v1.112.7) v1.112.7

#### ✅ Merged PRs
- [#58736](https://github.com/BerriAI/litellm/pull/58736) feat(cost-map): add Fireworks DeepSeek V4.1 Flash 1214 serverless, US, and Ultra-fast rows
- [#58738](https://github.com/BerriAI/litellm/pull/58738) feat(cost-map): add nvidia_nim/qwen/qwen4-35b-a3b
- [#58755](https://github.com/BerriAI/litellm/pull/58755) feat(cost-map): add baseten/deepseek-ai/DeepSeek-V4.1-Flash-1214
- [#58771](https://github.com/BerriAI/litellm/pull/58771) fix(proxy): allow teams under an org to use concrete models from the org's model access groups
- [#55756](https://github.com/BerriAI/litellm/pull/55756) docs(proxy): use dummy emails and keys in API docstring examples
- [#57992](https://github.com/BerriAI/litellm/pull/57992) fix(auto_router): fall back to default model when cold-start route layer build fails
- [#58209](https://github.com/BerriAI/litellm/pull/58209) fix(messages): abort detached stream immediately when drain cap is exhausted
- [#57188](https://github.com/BerriAI/litellm/pull/57188) fix(proxy): check URL-bound models against key and JWT allowed model lists
- [#58590](https://github.com/BerriAI/litellm/pull/58590) fix(gemini): send parallel tool results in the order of their calls
- [#58735](https://github.com/BerriAI/litellm/pull/58735) fix(cost-map): add the 2026-12-18 removal date to 32 together_ai rows

#### 🐛 New Issues
- [#58751](https://github.com/BerriAI/litellm/issues/58751) [Bug]: litellm.Timeout APITimeoutError `bug` `llm translation` `domain:unknown` `priority:p2` 💬12
- [#58615](https://github.com/BerriAI/litellm/issues/58615) [Bug]: safeguards_classifier_model is bypassed on native Anthropic Messages routes when the backend returns an unsupported verdict `bug` `llm translation` `claude code` `domain:llm-translation`
- [#58784](https://github.com/BerriAI/litellm/issues/58784) [Bug]: ChatGPT subscription provider ignores usage limit reset timestamps when calculating deployment cooldowns `bug` `llm translation` `domain:routing` `priority:p2` 💬1
- [#58766](https://github.com/BerriAI/litellm/issues/58766) [Bug]: `/v1/messages` → Responses bridge reports a truncated stream as `end_turn` with usage 0/0 when `incomplete_details.reason` is not in the OpenAI SDK's literal `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#58775](https://github.com/BerriAI/litellm/issues/58775) [Feature]: Option to restrict redirect_uris for gateway dynamic client registration (root /register and /authorize) `priority:p3` `domain:mcp-gateway`
- [#58729](https://github.com/BerriAI/litellm/issues/58729) [Bug]: image_generation fails with int_type validation error when provider returns input_tokens_details: {} (empty object) `bug` `llm translation` `priority:p2` `domain:non-chat-apis` 💬1
- [#58623](https://github.com/BerriAI/litellm/issues/58623) [Bug]: Azure transcriptions retry 429 responses despite `num_retries=0` `llm translation` `priority:p2` `domain:non-chat-apis` 💬1
- [#58799](https://github.com/BerriAI/litellm/issues/58799) [Bug]: Cursor CLI relay returns 403 when any guardrail or policy exists, even one that would not run on the request
- [#58796](https://github.com/BerriAI/litellm/issues/58796) [Bug]: litellm.encode and litellm.decode use cl100k_base for gpt-4o and later OpenAI models, so they disagree with token_counter `llm translation`
- [#58795](https://github.com/BerriAI/litellm/issues/58795) [Feature]: Add TensorX as an OpenAI-compatible provider with cost map rows `llm translation`
- [#58782](https://github.com/BerriAI/litellm/issues/58782) [Bug]: Presidio output_parse_pii buffers the whole /v1/chat/completions stream into one chunk `llm translation` `domain:guardrails` `priority:p2`
- [#58785](https://github.com/BerriAI/litellm/issues/58785) [Bug]: validate_environment reports OR_API_KEY and VOYAGE_AI_API_KEY as missing keys even though the providers authenticate with them `llm translation` `domain:sdk` `priority:p2`
- [#58787](https://github.com/BerriAI/litellm/issues/58787) [Bug]: volcengine chat ignores ARK_API_KEY, so validate_environment passes and completion fails with AuthenticationError `domain:llm-translation` `priority:p2`
- [#58791](https://github.com/BerriAI/litellm/issues/58791) [Bug]: Client headers are not forwarded on /v1/audio/speech for OpenAI-compatible TTS models `llm translation` `priority:p2` `domain:non-chat-apis`
- [#58628](https://github.com/BerriAI/litellm/issues/58628) [Bug]: sync Router.completion(stream=True) ignores stream_ttft_timeout `llm translation` `domain:routing` `priority:p2`
- [#58644](https://github.com/BerriAI/litellm/issues/58644) [Bug]: MCP gateway drops the downstream MCP Apps UI capability on upstream initialize `priority:p2` `domain:mcp-gateway`
- [#58602](https://github.com/BerriAI/litellm/issues/58602) [Tracking] Audit provider compatibility workarounds that may be outdated or silently change request semantics `llm translation` `domain:llm-translation` `priority:p3`

#### 🔒 Closed Issues
- [#33194](https://github.com/BerriAI/litellm/issues/33194) [Bug]: Non-admin users can't assign a budget to personal keys
- [#28706](https://github.com/BerriAI/litellm/issues/28706) [Bug]: Whitespace-only system messages should be dropped for Anthropic provider
- [#37452](https://github.com/BerriAI/litellm/issues/37452) [Bug]: Responses API `reasoning: {"summary": ...}` crashes ollama_chat with `TypeError: unhashable type: 'dict'`
- [#37102](https://github.com/BerriAI/litellm/issues/37102) [Bug]: LiteLLM proxy silently returns understated token counts when Bedrock CountTokens is unsupported for a model
- [#30079](https://github.com/BerriAI/litellm/issues/30079) [Bug]: /metrics endpoint returns empty data due to 307 redirect after upgrading to 1.88.0
- [#39796](https://github.com/BerriAI/litellm/issues/39796) Streaming re-chunker drops tool_calls[].id and function.name when upstream sends a full tool_call in one delta
- [#37261](https://github.com/BerriAI/litellm/issues/37261) [Bug]: provider_budget_config reports budget_reset_at ~57 years in the future without Redis
- [#36535](https://github.com/BerriAI/litellm/issues/36535) [Bug]: sensitive_data_routing documented but not recognized as guardrail
- [#33272](https://github.com/BerriAI/litellm/issues/33272) litellm.num_retries global is permanently set to None after any completion() exception, disabling retries process-wide
- [#35564](https://github.com/BerriAI/litellm/issues/35564) [Bug]: End-user unblock does not clear the database blocked flag
- [#34728](https://github.com/BerriAI/litellm/issues/34728) [Bug]: Responses combined TPM accounting reconciles ResponseAPIUsage as zero
- [#33277](https://github.com/BerriAI/litellm/issues/33277) [Bug]: /key/update 403s non-admin requests that merely include allowed_routes or permissions, breaking key team-moves and other non-admin edits (v1.92.0 regression)
- [#26233](https://github.com/BerriAI/litellm/issues/26233) [Bug]: Redis env vars ignored when cache_params has any keys - breaks spend tracking with multiple pods
- [#34271](https://github.com/BerriAI/litellm/issues/34271) [Bug] Hanging-request Slack alert always shows empty Key Alias / Team Alias (metadata read from wrong location)
- [#33328](https://github.com/BerriAI/litellm/issues/33328) [Bug]: Replicate timestamp-derived runtime is converted from seconds as if it were milliseconds
- [#26473](https://github.com/BerriAI/litellm/issues/26473) Admin UI router settings crashes on dict-based fallback entries that runtime supports
- [#26239](https://github.com/BerriAI/litellm/issues/26239) [Bug]: Team key spend incorrectly increments user personal spend, causing false BudgetExceededError on personal key calls
- [#38660](https://github.com/BerriAI/litellm/issues/38660) [Bug]: custom_prometheus_metadata_labels are never populated on the failure and fallback metrics
- [#38927](https://github.com/BerriAI/litellm/issues/38927) [Bug]: `langfuse_tags` header crashes router retry/fallback on deployments with `litellm_credential_name` (400 instead of failover)
- [#38978](https://github.com/BerriAI/litellm/issues/38978) [Bug]: DB-less proxy returns generic 500 (not 401) for requests with no API key — unguarded import prisma in exception_handler.py
- [#37609](https://github.com/BerriAI/litellm/issues/37609) [Bug]: `sambanova` provider flattens content lists to a string, so image_url never reaches the API
- [#40217](https://github.com/BerriAI/litellm/issues/40217) [Bug]: Auth rejections disclose the key hash (401) and the key's full model allowlist (403)
- [#33622](https://github.com/BerriAI/litellm/issues/33622) [Bug]: ollama_chat streaming raises KeyError: 'message' (surfaced as APIConnectionError) when Ollama returns a structured {'error': ...} response
- [#33321](https://github.com/BerriAI/litellm/issues/33321) [Bug]: Team, end-user, and tag budgets admit requests at the exact limit
- [#34497](https://github.com/BerriAI/litellm/issues/34497) [Bug] Bedrock Invoke streaming drops cacheRead/cacheWrite token counts → cache-heavy traffic billed as fresh input
- [#35680](https://github.com/BerriAI/litellm/issues/35680) [Bug]: Removing litellm_settings.max_budget from config.yaml does not clear from default_user_id
- [#33941](https://github.com/BerriAI/litellm/issues/33941) [Bug]: /customer/update silently drops budget_duration when creating new budget for end-user without existing budget
- [#36659](https://github.com/BerriAI/litellm/issues/36659) [Bug]: OAUTH_TOKEN_INFO_ENDPOINT is under documented and doesn't exist for MSFT
- [#38759](https://github.com/BerriAI/litellm/issues/38759) [Bug]: /budget/update returns 500 for valid structured model_max_budget objects
- [#40124](https://github.com/BerriAI/litellm/issues/40124) 并发复用同一 Key 时，缓存的 UserAPIKeyAuth 会跨请求、跨模型泄漏 parent_otel_span
- [#35334](https://github.com/BerriAI/litellm/issues/35334) [Bug]: websearch interception leaks a litellm_web_search tool_use to the client on /v1/messages (forced tool_choice survives into the follow-up call)
- [#38963](https://github.com/BerriAI/litellm/issues/38963) [Bug]: gemini-3.5-transcribe-preview on Vertex AI silently fails on .webm audio (mislabeled as video/webm)
- [#37923](https://github.com/BerriAI/litellm/issues/37923) [Bug]: All streamed Vertex Anthropic requests are logged with spend = 0 (identical non-streamed request is priced correctly)
- [#38530](https://github.com/BerriAI/litellm/issues/38530) /v1/responses forwards a reasoning effort the model map marks unsupported
- [#58497](https://github.com/BerriAI/litellm/issues/58497) [Bug]: stream_chunk_builder silently overwrites split function.name SSE deltas instead of concatenating
- [#45235](https://github.com/BerriAI/litellm/issues/45235) [Bug]: Streaming drops chunks whose delta carries only `refusal` — `CustomStreamWrapper.is_chunk_non_empty` never checks `delta.refusal`
- [#51907](https://github.com/BerriAI/litellm/issues/51907) [Bug] Token-priced rerank calls calculate zero cost despite reported input tokens
- [#37482](https://github.com/BerriAI/litellm/issues/37482) [Bug]: Missing Basic credentials return 500 on /langfuse/{endpoint:path}
- [#40115](https://github.com/BerriAI/litellm/issues/40115) exceeded retry limit, last status: 429 Too Many Requests
- [#40213](https://github.com/BerriAI/litellm/issues/40213) LiteLLM / Groq model failures causing pipeline fallback to mock mode
- [#40219](https://github.com/BerriAI/litellm/issues/40219) [Bug]: PATCH /guardrails/{id} accepts the POST body shape, returns 200, and applies nothing
- [#40265](https://github.com/BerriAI/litellm/issues/40265) [Bug]: Test Connection throws 403 for internal_user
- [#40293](https://github.com/BerriAI/litellm/issues/40293) Prometheus failure metrics labeled with wrong deployment during TPM spillover (race condition)
- [#40308](https://github.com/BerriAI/litellm/issues/40308) Concern about bulk integration PRs and affiliation disclosure
- [#34731](https://github.com/BerriAI/litellm/issues/34731) [Bug]: Image and video completion costs bypass configured discounts and margins
- [#37485](https://github.com/BerriAI/litellm/issues/37485) [Bug]: vercel_ai_gateway streaming drops prompt_tokens_details (cached_tokens) — regression since v1.95, overcharges cache-heavy streaming workloads
- [#58520](https://github.com/BerriAI/litellm/issues/58520) [Bug]: Gemini pairs parallel tool results with the wrong calls when they come back out of order
- [#58573](https://github.com/BerriAI/litellm/issues/58573) [Bug]: Unable to properly display creation information
- [#58255](https://github.com/BerriAI/litellm/issues/58255) [Bug]: Issue with sorting agent usage in the dosage list
- [#57289](https://github.com/BerriAI/litellm/issues/57289) [Bug]: sync Router.completion ignores total_timeout and keeps retrying after it passes

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,153 · **Open issues:** 890 · **Last push:** <1h ago

On December 16, 2026, Unsloth released version v0.1.935-beta, which introduces support for DeepSeek-V4.1-Flash-1214, enhancing fast inference capabilities with automatic MoE and engram offloading. Additionally, the update features a redesigned composer menu that includes improved search and custom ordering, along with in-chat image generation. Noteworthy merged pull requests include enhancements to the QAT fine-tuning process and improvements to pipeline parallelism, which ensure better handling of model states across configurations. New issues reported today include a bug related to Python executions failing to set the current working directory to the temp dir, which has garnered multiple comments indicating widespread user concern.

#### 🚀 New Releases
- [v0.1.935-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) DeepSeek-V4.1-Flash-1214 + New Menu

#### ✅ Merged PRs
- [#23693](https://github.com/unslothai/unsloth/pull/23693) Tests: dump a crashed rank Python stack in the FSDP2 low-bit resume test
- [#23687](https://github.com/unslothai/unsloth/pull/23687) DPO/KTO resume restores the trainable policy adapter; RL references keep trainable token rows, resized vocab and RoPE in the score cache key
- [#23677](https://github.com/unslothai/unsloth/pull/23677) Studio: price MiniMax-H3-Image extra references by their DiT rows in the edit guard
- [#23688](https://github.com/unslothai/unsloth/pull/23688) Pipeline parallel: refuse non-NLL loss_type for every SFTConfig subclass
- [#23686](https://github.com/unslothai/unsloth/pull/23686) Own 8-bit embedding state: keep the second-moment floor in the bf16 stochastic rounding kernel, its fallback, and FSDP2 shards / resume
- [#23679](https://github.com/unslothai/unsloth/pull/23679) Pipeline parallel: accept Unsloth's non-reentrant checkpoint wrapper; auto_fit: refuse SFTConfig context parallelism
- [#23668](https://github.com/unslothai/unsloth/pull/23668) Multi-LoRA: apply FP8 base weight scales in MultiLoraLinear
- [#23682](https://github.com/unslothai/unsloth/pull/23682) QAT full finetune save: untie tied embeddings when the head or embedding is quantized
- [#23678](https://github.com/unslothai/unsloth/pull/23678) bitsandbytes AdamW: honor the requested moment precision on resume; keep FP32 embedding moments on CPU with embedding_learning_rate
- [#23669](https://github.com/unslothai/unsloth/pull/23669) Tests: stub onthefly_fp4_active in the from_pretrained precision fixture
- [#23673](https://github.com/unslothai/unsloth/pull/23673) Studio: keep context and f16 KV when the weak-link expert cache share is out of reach
- [#23649](https://github.com/unslothai/unsloth/pull/23649) Studio: re-time a lost H3 rowmod / qknorm race before pinning stock
- [#23559](https://github.com/unslothai/unsloth/pull/23559) pip: allow trl 1.20 in the base and huggingface dependencies
- [#23667](https://github.com/unslothai/unsloth/pull/23667) Studio: share llama.cpp's CUDA runtime with audio.cpp instead of installing a second copy
- [#23672](https://github.com/unslothai/unsloth/pull/23672) FSDP2 CPU offload: keep optimizer state on the host on save and resume; resume torchao state across a block size change
- [#23633](https://github.com/unslothai/unsloth/pull/23633) perf(studio): resident MLX batch rows skip unsloth-zoo's per-token logprobs
- [#23543](https://github.com/unslothai/unsloth/pull/23543) Reuse the cached BF16 decoder for Qwen Image 2.1 GGUF
- [#23671](https://github.com/unslothai/unsloth/pull/23671) GGUF export: write the active LoRA adapter, budget packed GGUF dense base, size llama-quantize by the container limit
- [#23651](https://github.com/unslothai/unsloth/pull/23651) Studio: point MXC LOCALAPPDATA at the host profile so AppContainer TEMP exists
- [#23526](https://github.com/unslothai/unsloth/pull/23526) Unsloth Studio: size ROCm cards from llama-server --list-devices when torch can't read their memory
- [#23670](https://github.com/unslothai/unsloth/pull/23670) Installers: pin unsloth>=2026.12.9 and unsloth-zoo>=2026.12.7
- [#23575](https://github.com/unslothai/unsloth/pull/23575) ChatML: start with BOS when the tokenizer prepends one, so training and chat prompts match
- [#23662](https://github.com/unslothai/unsloth/pull/23662) Studio tests: run the video batch decode-cancel tests where diffusers is installed
- [#23666](https://github.com/unslothai/unsloth/pull/23666) Studio: fix MiniMax-H3 reference video track, ordinal trim and late seek
- [#23568](https://github.com/unslothai/unsloth/pull/23568) Studio: do not nudge a tool turn that asks the user for a go-ahead
- [#22940](https://github.com/unslothai/unsloth/pull/22940) [Bug] Unsloth Studio: MTP+Ngram on a MoE with spilled experts decodes 2.6x slower than MTP alone
- [#23538](https://github.com/unslothai/unsloth/pull/23538) Studio: let Strata size its own context on Auto instead of launching it at 4,096 tokens
- [#23658](https://github.com/unslothai/unsloth/pull/23658) Tests: probe an EP receive buffer only the product holds
- [#23561](https://github.com/unslothai/unsloth/pull/23561) Studio API monitor: follow live prompt and reply tails
- [#23665](https://github.com/unslothai/unsloth/pull/23665) Portable resume: AdamW4bit embedding precision switches with an embedding LR; AdamWBF16 to and from 8-bit AdamW
- [#23600](https://github.com/unslothai/unsloth/pull/23600) Studio: report native context for unloaded GGUF models
- [#23659](https://github.com/unslothai/unsloth/pull/23659) Studio: Full access turns on Code for connections without a hosted code sandbox
- [#23661](https://github.com/unslothai/unsloth/pull/23661) FP8Linear LoRA: carry a non 128x128 block_size to the fused kernels
- [#23639](https://github.com/unslothai/unsloth/pull/23639) Studio: key the cut-reasoning recovery cache by account and thread
- [#23641](https://github.com/unslothai/unsloth/pull/23641) Loader: ignore cached index shards that are not plain repo file names
- [#23640](https://github.com/unslothai/unsloth/pull/23640) Studio export preview: refuse a managed checkpoint whose base is a network share
- [#23577](https://github.com/unslothai/unsloth/pull/23577) Studio: keep attached images in imported Hermes chats
- [#23593](https://github.com/unslothai/unsloth/pull/23593) Studio: let browser use read a whole draft, text box or field value
- [#23664](https://github.com/unslothai/unsloth/pull/23664) Coerce torchao optim_args block_size; price AdamWBF16 float32 moments in auto-fit
- [#23563](https://github.com/unslothai/unsloth/pull/23563) unsloth start: add unsloth run's GPU, slot, speculative decoding, Engram and engine options
- [#23663](https://github.com/unslothai/unsloth/pull/23663) Muon: orthogonalize GatedDeltaNet in_proj_qkv Q, K and V blocks separately
- [#23655](https://github.com/unslothai/unsloth/pull/23655) offload_layers: tail layers no longer run layers[0]'s FP4 weights; FP4 offload loads go through FastModel
- [#23580](https://github.com/unslothai/unsloth/pull/23580) Studio: let browser use read whole linked cards and long link titles
- [#23654](https://github.com/unslothai/unsloth/pull/23654) Decode graphs: keep input_ids for Qwen4 when the input embedding is offloaded to host RAM
- [#23597](https://github.com/unslothai/unsloth/pull/23597) Unsloth Studio: name the missing DiffusionGemma runner part and build the visual server on source installs
- [#23569](https://github.com/unslothai/unsloth/pull/23569) Studio: run web search for unsloth start claude
- [#23657](https://github.com/unslothai/unsloth/pull/23657) unsloth start: run Claude Code and Codex on a GGUF served by Strata
- [#23632](https://github.com/unslothai/unsloth/pull/23632) Retry transient Gemini 503s before the stream starts
- [#23624](https://github.com/unslothai/unsloth/pull/23624) fix(studio): keep scheduled skill-scoped and unattended runs local instead of relaying to remote Unsloth
- [#23571](https://github.com/unslothai/unsloth/pull/23571) Studio: send every saved memory to self-hosted connections
- [#23537](https://github.com/unslothai/unsloth/pull/23537) Studio: block known ad, pop-up and redirect hosts in the browser panel
- [#23578](https://github.com/unslothai/unsloth/pull/23578) Studio: keep images from tool results in imported Pi chats
- [#23628](https://github.com/unslothai/unsloth/pull/23628) fix(tokenizer): fix multi-role and mixed OOB special token accounting in check_tokenizer
- [#23594](https://github.com/unslothai/unsloth/pull/23594) Studio: finish MCP OAuth sign-in from a browser on another machine
- [#23562](https://github.com/unslothai/unsloth/pull/23562) Studio Characters: say what each chat setting does and where it is set
- [#23572](https://github.com/unslothai/unsloth/pull/23572) Studio: keep check marks and empty cells when browser use reads a table
- [#23647](https://github.com/unslothai/unsloth/pull/23647) Drop vulnerability tracker IDs from comments and messages
- [#23540](https://github.com/unslothai/unsloth/pull/23540) unsloth run: accept --engine strata for a GGUF quant
- [#23576](https://github.com/unslothai/unsloth/pull/23576) Studio: keep the shell commands run with ! in imported Codex chats
- [#23642](https://github.com/unslothai/unsloth/pull/23642) MTP save: refuse a private push into an existing public repo
- [#23570](https://github.com/unslothai/unsloth/pull/23570) Studio: computer use clicks where it pointed on scaled GNOME screens
- [#23650](https://github.com/unslothai/unsloth/pull/23650) Studio video batch: skip decoding clips stopped mid-denoise
- [#23592](https://github.com/unslothai/unsloth/pull/23592) Studio: keep lines apart when browser use reads text split by <br>
- [#23643](https://github.com/unslothai/unsloth/pull/23643) Studio: inference-only API keys cannot aim custom providers at loopback or LAN
- [#23579](https://github.com/unslothai/unsloth/pull/23579) Studio: name icon buttons and links for browser use by hidden labels
- [#23557](https://github.com/unslothai/unsloth/pull/23557) Fix Glass heading overlap and scrollbar clearance in the chat + menu
- [#23652](https://github.com/unslothai/unsloth/pull/23652) Studio: count the lookup table every token reads before the ROCm expert copy
- [#23648](https://github.com/unslothai/unsloth/pull/23648) Security audit: re-pin reviewed unsloth-zoo 2026.12.6 sites and baseline the trl 1.20.0 log redaction in the package scan baseline
- [#23638](https://github.com/unslothai/unsloth/pull/23638) Studio: require jinja2 3.1.6 or newer
- [#23637](https://github.com/unslothai/unsloth/pull/23637) tests: expect the TRL < 0.24 refusal in the CP GRPO rollout test at the floor pins
- [#23635](https://github.com/unslothai/unsloth/pull/23635) Desktop: bump serde_json to 1.0.157 in the Tauri lockfile
- [#23636](https://github.com/unslothai/unsloth/pull/23636) Studio: run the H3 row ops below the offload hooks on streamed uncompiled denoisers
- [#23514](https://github.com/unslothai/unsloth/pull/23514) Show all eligible sections in the Move to menu
- [#23590](https://github.com/unslothai/unsloth/pull/23590) Studio: raise Qwen4's micro-batch on one GPU and keep more expert cache behind a PCIe 3 x4 link
- [#23630](https://github.com/unslothai/unsloth/pull/23630) Studio: slim the sidebar scrollbar and keep it draggable on hover
- [#22544](https://github.com/unslothai/unsloth/pull/22544) Studio: expand <CHAR>, <GROUP> and the CCv3 comment, hidden_key and reverse macros
- [#23591](https://github.com/unslothai/unsloth/pull/23591) studiobench: normalise measured tok/s rates in the UI parity digest
- [#23586](https://github.com/unslothai/unsloth/pull/23586) Studio Hub: stop the landing page fetching variants for a model nobody opened
- [#23524](https://github.com/unslothai/unsloth/pull/23524) Keep the local chat model selected when picking Create image
- [#23584](https://github.com/unslothai/unsloth/pull/23584) Studio: fixed 2048 MiB MoE cache instead of auto when host RAM cannot hold the routed experts
- [#23560](https://github.com/unslothai/unsloth/pull/23560) Studio: register Ideogram 4.6 in the coverage gates and its prompt-length policy
- [#23582](https://github.com/unslothai/unsloth/pull/23582) Studio: keep the thin cache CPU share with an in-graph libllama
- [#23583](https://github.com/unslothai/unsloth/pull/23583) Studio: opt resident Gemma-4 MTP on sm_120 into the F32-activation Q8_0 mat-vec
- [#23556](https://github.com/unslothai/unsloth/pull/23556) Studio: race INT8 attention for resident MiniMax-H3 video on Linux gfx1151
- [#23566](https://github.com/unslothai/unsloth/pull/23566) Studio: pre-race the MiniMax-H3 video int8 GEMM tiles on gfx1151
- [#23446](https://github.com/unslothai/unsloth/pull/23446) checkpoint_skip_layers auto: plan a looped model's first step within free VRAM
- [#23541](https://github.com/unslothai/unsloth/pull/23541) tests: read loader.py as UTF-8 in the FP8 prequantized fast_inference gate test
- [#23530](https://github.com/unslothai/unsloth/pull/23530) Studio FLUX.3 Klein: lend encoder layers for any canvas above 1024x1024 on two T4s
- [#23536](https://github.com/unslothai/unsloth/pull/23536) Studio: place the MiniMax-H3-Image VAE once per lockstep decode group
- [#23534](https://github.com/unslothai/unsloth/pull/23534) Studio lever golden: record the RDNA explicit-fp8 refusal from #23450
- [#23504](https://github.com/unslothai/unsloth/pull/23504) Studio: Ideogram 4.6 dev (bf16, fp8 and nf4 repos, reference edits)
- [#22808](https://github.com/unslothai/unsloth/pull/22808) feat(studio): detect and apply updates for downloaded MLX models
- [#23535](https://github.com/unslothai/unsloth/pull/23535) Studio tests: run the H3-Image VAE decoder test in the diffusers seam guard, skip it in Backend CI

#### 🐛 New Issues
- [#23646](https://github.com/unslothai/unsloth/issues/23646) [Bug] Python executions print "warning: Failed to set cwd to temp dir" `feature request` `bug` 💬5
- [#23585](https://github.com/unslothai/unsloth/issues/23585) [Bug] qwen4-35b slow decode speed in b13171 version of llama.cpp fork `feature request` `bug` 💬4
- [#23685](https://github.com/unslothai/unsloth/issues/23685) Misc. bug: qwen4exp LIGHTNING_INDEXER aborts with "illegal instruction" on sm_86 (Windows, CUDA 12 and 13, b13146) `feature request` `bug` 💬2
- [#23644](https://github.com/unslothai/unsloth/issues/23644) [Bug] Wont save to project folder when using a custom endpoint `feature request` `bug` 💬2
- [#23596](https://github.com/unslothai/unsloth/issues/23596) [Bug] Studio /v1/models omits context_length for unloaded models, so OpenAI clients size the window wrong on a cold start 💬2
- [#23656](https://github.com/unslothai/unsloth/issues/23656) [Bug] Unsloth Desktop v0.1.934-beta on Linux: built-in browser hangs as WebKitNetworkProcess crashes in libsoup 💬1
- [#23567](https://github.com/unslothai/unsloth/issues/23567) Gemini provider intermittently returns HTTP 503 and can experience very long first-token waits `feature request` `bug` 💬1
- [#23603](https://github.com/unslothai/unsloth/issues/23603) [Bug] unsloth start claude rejects a loaded GGUF model by strata engine 💬1
- [#23612](https://github.com/unslothai/unsloth/issues/23612) [Bug] Studio: Remote Unsloth relay bypasses scheduled task skill allowlists (`_scheduled_skill_names`) and unattended execution 💬1
- [#23616](https://github.com/unslothai/unsloth/issues/23616) [Bug] `check_tokenizer` miscounts multi-role special tokens, silently corrupting unrepairable tokenizers and rejecting repairable ones 💬1
- [#23595](https://github.com/unslothai/unsloth/issues/23595) [Bug] Character Voice configuration with a Custom Endpoint is confusing and not very useful `feature request` 💬1
- [#23558](https://github.com/unslothai/unsloth/issues/23558) [Bug] The "Edit" field is unavailable when loading Qwen Image(2.1) or Qwen Image Turbo (2.1) until Qwen Image Edit (2511) has been loaded. `feature request` `bug` 💬1
- [#23697](https://github.com/unslothai/unsloth/issues/23697) [Bug]: `fast_gemv(..., out=...)` and `dequantize_nf4(..., out=...)` omit `out.is_contiguous()` validation, silently corrupting non-contiguous `out` and overwriting adjacent GPU memory `feature request` `bug`
- [#23696](https://github.com/unslothai/unsloth/issues/23696) [Bug]: Exported `swiglu_*` and `geglu_*` Triton kernels omit contiguity checks, silently corrupting non-contiguous views (e.g. `gate_up.chunk(2, dim=-1)`) and overwriting adjacent memory slices in backward `feature request` `bug`
- [#23695](https://github.com/unslothai/unsloth/issues/23695) [Bug]: `int4_packed` `_launch_args`/`_fast_args` cache omits `scale`/`zero_point`/`g_idx` (serving stale weights on update/reload) and `int4_dequantize` silently corrupts non-contiguous `out`/`packed` `feature request` `bug`
- [#23555](https://github.com/unslothai/unsloth/issues/23555) Published metadata still caps TRL at 1.19.0 after the 1.20 bump on main
- [#23602](https://github.com/unslothai/unsloth/issues/23602) [Bug] Studio checkpoint compaction silently discards user instructions and attachments during local inference `feature request` `bug`
- [#23634](https://github.com/unslothai/unsloth/issues/23634) [Feature] Studio: translate a character's settings into the UI language
- [#23614](https://github.com/unslothai/unsloth/issues/23614) [Bug] `count_attention_flops_per_pair` crashes on heterogeneous configs whose `num_attention_heads` varies per layer
- [#23613](https://github.com/unslothai/unsloth/issues/23613) [Bug] Studio: Gemma native tool-call parser swallows quoted keys after any bare value
- [#23611](https://github.com/unslothai/unsloth/issues/23611) [Bug] Studio: OXC local-callable validator silently ignores every `target_columns` entry after the first
- [#23610](https://github.com/unslothai/unsloth/issues/23610) [Bug] Studio: Multi-query conversation recall overflows `top_k`, starves the primary query, and evicts highest-priority anchor turns
- [#23609](https://github.com/unslothai/unsloth/issues/23609) [Bug] Studio: RAG ingestion failure in `store.add_chunks` commits partial chunks for a `failed` document instead of rolling back
- [#23608](https://github.com/unslothai/unsloth/issues/23608) [Bug] Studio: Scheduled task `_tool_result` drops structured image/file unpacking for `computer`, `view_image`, `python`, `terminal`, and `edit_file`
- [#23607](https://github.com/unslothai/unsloth/issues/23607) [Bug] Studio: Data Recipe `JobManager._handle_event` emits terminal events outside `self._lock`, leaking finished-job results into a successor job
- [#23606](https://github.com/unslothai/unsloth/issues/23606) [Bug] CLI: `_set_app_values` YAML splice writes duplicate keys when `config.yaml` has blank lines inside a mapping or lacks a trailing newline
- [#23605](https://github.com/unslothai/unsloth/issues/23605) [Bug] Studio: Hermes session re-import silently drops new turns after a second `/undo` targeting an earlier message
- [#23604](https://github.com/unslothai/unsloth/issues/23604) [Bug] Studio: Literal `<think>` inside a tool-call argument swallows the next `<think>...</think>` block and executes rehearsed tool calls
- [#23587](https://github.com/unslothai/unsloth/issues/23587) [Feature] Choose which GPU audio models are loaded into `feature request`

#### 🔒 Closed Issues
- [#22937](https://github.com/unslothai/unsloth/issues/22937) [Bug] Severe speed regression after installing update 11/12/2025 from 70t/s to 20. RTX3060
- [#22180](https://github.com/unslothai/unsloth/issues/22180) [Bug] Studio 2026.12.4 injects --spec-draft-type-k q8_0, causing mid-generation 0xC0000005 crash on Strix Halo (gfx1151) Vulkan
- [#21543](https://github.com/unslothai/unsloth/issues/21543) [Feature Request] Add MLX runtime support for `qwen4_moe` architecture (`unsloth/Qwen4-35B-A3B-MLX-4bit`)
- [#21945](https://github.com/unslothai/unsloth/issues/21945) [Bug] Windows/CUDA: llama.cpp b13029-mix shows "GPU detected but cannot be used"; b12966-mix works
- [#23522](https://github.com/unslothai/unsloth/issues/23522) [Bug] Mistral v0.3 ChatML notebook: training starts with <s>, chat inference does not
- [#22228](https://github.com/unslothai/unsloth/issues/22228) [Studio] Stale self._cancel_event after unload causes next Engram load to fail with 409 "Model load cancelled" (llama_cpp.py:29207)
- [#22817](https://github.com/unslothai/unsloth/issues/22817) [Bug] Conversation recall block moves to the newest user message, so every new message invalidates the prompt-prefix cache on Connections
- [#23525](https://github.com/unslothai/unsloth/issues/23525) [Bug] AMD: an empty ROCm GPU probe on Windows makes Auto size the context to host RAM (1M -> 8K on 2x R9700) since #22012
- [#23644](https://github.com/unslothai/unsloth/issues/23644) [Bug] Wont save to project folder when using a custom endpoint
- [#23558](https://github.com/unslothai/unsloth/issues/23558) [Bug] The "Edit" field is unavailable when loading Qwen Image(2.1) or Qwen Image Turbo (2.1) until Qwen Image Edit (2511) has been loaded.
- [#15532](https://github.com/unslothai/unsloth/issues/15532) [Feature] Optional Visual Computer Use for Local AI Agents

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,251 · **Open issues:** 447 · **Last push:** 1h ago

On December 16, 2026, AIBrix saw no new releases; however, several significant pull requests were merged. Notably, the addition of a Hygon HCU (HAMi) vLLM sample with a prefix-cache routing benchmark enhances documentation, while the consolidation of the pkg/cache into fewer files and the slimming down of RoutingContext aim to improve code organization and efficiency. Additionally, the feature enabling modelwarmup to filter node events based on target nodes represents an important update for model performance management. Among the new issues, a bug report (#3885) regarding the trace_profiler's inability to read its generator's own jsonl output has garnered attention, alongside a feature request (#3881) for video generation benchmarks in brixbench.

#### ✅ Merged PRs
- [#3872](https://github.com/vllm-project/aibrix/pull/3872) [Docs] Add a Hygon HCU (HAMi) vLLM sample with a prefix-cache routing benchmark
- [#3880](https://github.com/vllm-project/aibrix/pull/3880) [Misc] Consolidate pkg/cache into fewer files
- [#3879](https://github.com/vllm-project/aibrix/pull/3879) [Misc] Slim down RoutingContext
- [#3875](https://github.com/vllm-project/aibrix/pull/3875) [Feat] modelwarmup: filter node events by target nodes and selectors
- [#3877](https://github.com/vllm-project/aibrix/pull/3877) [Misc] Consolidate gateway e2e tests and speed them up
- [#3833](https://github.com/vllm-project/aibrix/pull/3833) [Bug] Mix the rendezvous-hash score so near-identical pod addresses split sessions evenly
- [#3850](https://github.com/vllm-project/aibrix/pull/3850) [Test] Retry Envoy's local reply in the concurrent ModelAdapter e2e wait
- [#3857](https://github.com/vllm-project/aibrix/pull/3857) [Docs] Add Microsoft Azure Kubernetes Service installation guide
- [#3856](https://github.com/vllm-project/aibrix/pull/3856) [Feat] Add Azure Blob Storage backend to aibrix.storage
- [#3876](https://github.com/vllm-project/aibrix/pull/3876) [Misc] Run installation manifest subtests in parallel

#### 🐛 New Issues
- [#3885](https://github.com/vllm-project/aibrix/issues/3885) [Bug] trace_profiler cannot read the generator's own jsonl output that its README lists as supported `kind/bug` 💬1
- [#3881](https://github.com/vllm-project/aibrix/issues/3881) [Feature] Support video generation benchmarks in brixbench `area/gateway` `kind/feature` `area/cicd` 💬1

#### 🔒 Closed Issues
- [#3853](https://github.com/vllm-project/aibrix/issues/3853) [RFC]: Reduce Node label event fan-out without breaking custom nodeSelector semantics
- [#3821](https://github.com/vllm-project/aibrix/issues/3821) Explore ways to shorten the slowest e2e tests

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,713 · **Open issues:** 746 · **Last push:** <1h ago

On December 16, 2026, there were no new releases for Semantic Router; however, several important bugs were addressed through merged pull requests. Notable fixes included updating the replay run logic to read only what is necessary (#9035), advertising rejection for rerank overflow in model runtime (#8940), and enhancing the dashboard sessions to efficiently manage and display run lists (#9010). Additionally, a new feature was introduced to identify Antigravity (agy) requests more effectively (#9003). Among the new issues, #9013, which pertains to the Dashboard Builder dropping critical reasoning descriptions when saving routes, has attracted particular attention.

#### ✅ Merged PRs
- [#9035](https://github.com/vllm-project/semantic-router/pull/9035) [Bug] Replay run: read only what the run reads and each call's new steps, and serve each session's tree from a background-refreshed read
- [#8940](https://github.com/vllm-project/semantic-router/pull/8940) [Bug] Model runtime: advertise only reject for rerank overflow
- [#9021](https://github.com/vllm-project/semantic-router/pull/9021) [Bug] Main: read the runs list over its fixtures' window in TestAReplayRunLinksItsRoutingMemory
- [#9030](https://github.com/vllm-project/semantic-router/pull/9030) [Bug] Responses: leave out the item ids whose encrypted reasoning the Router withholds, so Codex tool loops work behind a gateway
- [#9010](https://github.com/vllm-project/semantic-router/pull/9010) [Bug] Dashboard Sessions: send the runs list a window, look sessions up over 30 days, and show when its scan refreshed
- [#9003](https://github.com/vllm-project/semantic-router/pull/9003) [Feature] Identify Antigravity (agy) requests: harness, session and subagents from its own conversation ids

#### 🐛 New Issues
- [#9013](https://github.com/vllm-project/semantic-router/issues/9013) [Bug] Dashboard Builder drops modelRef reasoning_description and rung when saving routes `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬5
- [#8962](https://github.com/vllm-project/semantic-router/issues/8962) [Feature] Add Rapid-MLX as a built-in private runtime provider `enhancement` `accepted` `in-progress` `wg/data-plane-networking` 💬4
- [#8990](https://github.com/vllm-project/semantic-router/issues/8990) [Bug] Request graph choices aggregation changes finish_reason from length to stop `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#8951](https://github.com/vllm-project/semantic-router/issues/8951) [Bug] RRF hybrid search assigns inconsistent scores and top hits to tied candidates `bug` `accepted` `wg/data-plane-networking` 💬3
- [#8960](https://github.com/vllm-project/semantic-router/issues/8960) [Bug] Handle indexed JSON error paths and cut tool arguments on Go 1.27 `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#8958](https://github.com/vllm-project/semantic-router/issues/8958) [Bug] A buffered backend reply in several text blocks reaches a Chat client with content as an array `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#8956](https://github.com/vllm-project/semantic-router/issues/8956) [Bug] Config load accepts a global.router.config_source that is neither file nor kubernetes `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬3
- [#8957](https://github.com/vllm-project/semantic-router/issues/8957) [Bug] A recipe with its own fallback block does not inherit the global circuit_breaker.min_distinct_sessions `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#8991](https://github.com/vllm-project/semantic-router/issues/8991) [Bug] Prompt compression undercounts short sentences and can exceed max_tokens `bug` `accepted` `in-progress` `wg/agentic-context` 💬2
- [#8989](https://github.com/vllm-project/semantic-router/issues/8989) [Bug] Request graph branches can combine text from one choice with logprobs from another `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#8992](https://github.com/vllm-project/semantic-router/issues/8992) [Bug] Vector store auto chunking merges paragraphs separated by CRLF blank lines `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#8984](https://github.com/vllm-project/semantic-router/issues/8984) [Bug] Helm renders Dashboard HTTPRoute parent references with incorrect YAML types `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬2
- [#8997](https://github.com/vllm-project/semantic-router/issues/8997) [Bug] Vector store CSV ingestion fails the whole file on a row with a different field count `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#8999](https://github.com/vllm-project/semantic-router/issues/8999) [Bug] Weighted hybrid search gives the weakest BM25 match the same score as no match `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#8998](https://github.com/vllm-project/semantic-router/issues/8998) [Bug] Hybrid vector store search ignores an explicit zero bm25_k1 or bm25_b `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬2
- [#8965](https://github.com/vllm-project/semantic-router/issues/8965) [Bug] DSL silently ignores fusion grounding and analysis_overrides and drops them on decompile `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#8980](https://github.com/vllm-project/semantic-router/issues/8980) [Bug] Request graph voting lets empty answers outvote a usable answer `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#8978](https://github.com/vllm-project/semantic-router/issues/8978) [Bug] DSL round trip drops modelRef reasoning_description `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#9034](https://github.com/vllm-project/semantic-router/issues/9034) [Bug] A long session's Replay run takes 7–9 s: read only what the run reads and each call's new steps, and keep the tree `bug` `accepted` `wg/agentic-context` 💬1
- [#9020](https://github.com/vllm-project/semantic-router/issues/9020) [Bug] Main red: TestAReplayRunLinksItsRoutingMemory reads the runs list's default 24 h window over November fixtures `bug` `accepted` `wg/agentic-context` 💬1
- [#8983](https://github.com/vllm-project/semantic-router/issues/8983) [Bug] Insights keeps the previously selected session after switching to another session ID `bug` `accepted` `ready-for-dev` `wg/developer-experience-ecosystem` 💬1
- [#9001](https://github.com/vllm-project/semantic-router/issues/9001) [Feature] Identify Antigravity (agy) requests: harness, session and subagents from its own conversation ids `enhancement` `accepted` `wg/agentic-context` 💬1
- [#9009](https://github.com/vllm-project/semantic-router/issues/9009) [Bug] Dashboard Sessions: send the runs list a window, look sessions up over 30 days, and show when its scan refreshed `bug` `accepted` `wg/mom-routing` 💬1
- [#8993](https://github.com/vllm-project/semantic-router/issues/8993) [Bug] The Replay runs list (Sessions) takes 15–21 s on a large Replay: default to the last 24 h, scan in the background `bug` `accepted` `wg/agentic-context` 💬1
- [#8970](https://github.com/vllm-project/semantic-router/issues/8970) [Bug] Native gateway retries the routed model on non-empty 5xx responses under session failover `bug` `accepted` `in-progress` `wg/mom-routing` 💬1
- [#9028](https://github.com/vllm-project/semantic-router/issues/9028) [Bug] Codex tool loops fail on a Responses reasoning model behind a gateway: item ids reach it without their reasoning item `bug` `accepted` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#7450](https://github.com/vllm-project/semantic-router/issues/7450) [Feature] Add Pareto model-pool roles and configurable routing penalties
- [#8923](https://github.com/vllm-project/semantic-router/issues/8923) [Bug] Paging back from page three of vector stores returns page one
- [#8889](https://github.com/vllm-project/semantic-router/issues/8889) [Bug] Confidence calibration artifact points at the removed algorithm.confidence.threshold path
- [#8951](https://github.com/vllm-project/semantic-router/issues/8951) [Bug] RRF hybrid search assigns inconsistent scores and top hits to tied candidates
- [#8774](https://github.com/vllm-project/semantic-router/issues/8774) [Bug] A leading developer or system input item is listed twice when Responses instructions are omitted
- [#8595](https://github.com/vllm-project/semantic-router/issues/8595) [Test] Verify Helm rollback when a model upgrade fills a shared PVC
- [#8874](https://github.com/vllm-project/semantic-router/issues/8874) [Bug] Response cache stats omit exact hits from hit_count and hit_ratio
- [#8875](https://github.com/vllm-project/semantic-router/issues/8875) [Bug] DSL formatter drops TEST blocks declared inside a RECIPE
- [#8793](https://github.com/vllm-project/semantic-router/issues/8793) [Bug] Model Runtime advertises rerank `overflow: truncate` but rejects it
- [#7755](https://github.com/vllm-project/semantic-router/issues/7755) [Feature] recipe-lab sub-issue 13: Choose the next routing-recipe experiment with an auditable tree-search allocator
- [#9034](https://github.com/vllm-project/semantic-router/issues/9034) [Bug] A long session's Replay run takes 7–9 s: read only what the run reads and each call's new steps, and keep the tree
- [#9020](https://github.com/vllm-project/semantic-router/issues/9020) [Bug] Main red: TestAReplayRunLinksItsRoutingMemory reads the runs list's default 24 h window over November fixtures
- [#9001](https://github.com/vllm-project/semantic-router/issues/9001) [Feature] Identify Antigravity (agy) requests: harness, session and subagents from its own conversation ids
- [#9009](https://github.com/vllm-project/semantic-router/issues/9009) [Bug] Dashboard Sessions: send the runs list a window, look sessions up over 30 days, and show when its scan refreshed
- [#8993](https://github.com/vllm-project/semantic-router/issues/8993) [Bug] The Replay runs list (Sessions) takes 15–21 s on a large Replay: default to the last 24 h, scan in the background
- [#8606](https://github.com/vllm-project/semantic-router/issues/8606) [Bug] Vela Halu and Omni exporters still pin outdated ONNX
- [#9028](https://github.com/vllm-project/semantic-router/issues/9028) [Bug] Codex tool loops fail on a Responses reasoning model behind a gateway: item ids reach it without their reasoning item

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*