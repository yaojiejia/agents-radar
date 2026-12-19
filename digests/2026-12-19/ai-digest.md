# 📡 AI Ecosystem Digest — 2026-12-19

> Generated 2026-12-19 01:55 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,632 | 23 | 3 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 139,078 | 25 | 1 | 48 | 4 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,063 | 1 | 1 | 3 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,595 | 14 | 12 | 0 | 2 |
| [OpenCode](https://github.com/anomalyco/opencode) | 234,258 | 34 | 21 | 42 | 1 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,468 | 29 | 11 | 5 | 0 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,414 | 264 | 182 | 209 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 274,286 | 29 | 1 | 4 | 2 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,117 | 54 | 9 | 25 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 40,003 | 23 | 23 | 36 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,771 | 24 | 11 | 48 | 6 |
| [Ollama](https://github.com/ollama/ollama) | 190,656 | 5 | 0 | 3 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,294 | 31 | 90 | 99 | 6 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,628 | 20 | 17 | 202 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,262 | 3 | 6 | 4 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,769 | 24 | 11 | 6 | 0 |

---

## ✨ Highlights

- **Claude Code** released version [v2.1.353](https://github.com/anthropics/claude-code/releases/tag/v2.1.353).
- **OpenAI Codex** had multiple releases, including [rust-v0.180.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.8) alongside several others.
- A significant new issue in **OpenCode** was reported regarding web functionality on Chrome, tracking [#72972](https://github.com/anomalyco/opencode/issues/72972) with 8 comments.
- **Qwen Code** faced critical CI failures with the most discussed issue being [#21250](https://github.com/QwenLM/qwen-code/issues/21250) that attracted 22 comments.
- **Semantic Router** encountered multiple new bugs including response-cache issues as noted in [#9287](https://github.com/vllm-project/semantic-router/issues/9287), which has gathered 5 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,632 · **Open issues:** 12,550 · **Last push:** <1h ago

On December 19, 2026, Claude Code released version v2.1.353, introducing significant features such as generally available skills from MCP servers, the addition of `earlier_results` in JSON output for earlier turn answers, and the ability to deny blocked sites or commands using the new `ctrl+x d` shortcut. This update also enhances the user experience with added image thumbnails in the fullscreen transcript for specific terminal emulators. While there were no merged pull requests in the last 24 hours, several new issues emerged, with #118503 highlighting a potential bug regarding the weekly usage limit not resetting after December 17, leading to user concerns about their usage status.

#### 🚀 New Releases
- [v2.1.353](https://github.com/anthropics/claude-code/releases/tag/v2.1.353) v2.1.353

#### 🐛 New Issues
- [#118503](https://github.com/anthropics/claude-code/issues/118503) [Bug] Weekly all-models usage limit not reset after 12/17 reset time `bug` `platform:macos` `area:cost` 💬5
- [#118501](https://github.com/anthropics/claude-code/issues/118501) OMG, why is my weekly usage limit suddenly showing as 100% used? Is this a bug? `bug` `area:cost` `area:desktop` 💬3
- [#118623](https://github.com/anthropics/claude-code/issues/118623) [Desktop] Voice call / dictation transcribes Mandarin as Simplified Chinese; no way to get Traditional Chinese (zh-TW) `enhancement` `platform:windows` `area:desktop` 💬1
- [#118367](https://github.com/anthropics/claude-code/issues/118367) Disordered-eating safety classifier fires 180+ times on one benign thread; no cap, no dismiss; induced the behavior it screens for `invalid` 💬1
- [#118619](https://github.com/anthropics/claude-code/issues/118619) [Bug] Reasoning leaked into visible output; session permanently blocked by reasoning_extraction classifier `bug` `platform:windows` `area:model` 💬1
- [#118605](https://github.com/anthropics/claude-code/issues/118605) Plugin skills do not run by their short /skill name, though autocomplete fills that name in (2.1.353) `bug` `has repro` `platform:windows` `area:skills` 💬1
- [#118629](https://github.com/anthropics/claude-code/issues/118629) [Model Behavior] Claude stopped to evaluate instead of executing a reasonable instruction (connect finished workbench to main canvas, file complaint), and took screenshots of the complaint page against the user's instruction `invalid` `model`
- [#118631](https://github.com/anthropics/claude-code/issues/118631) [BUG] Access granted in the UI never reaches a running session: project folders not mounted (Windows desktop) and repo unreadable from a Duet channel (Android) `bug`
- [#118630](https://github.com/anthropics/claude-code/issues/118630) [Model Behavior] Claude took screenshots of the complaint page after the user forbade it `model`
- [#118628](https://github.com/anthropics/claude-code/issues/118628) [GitHub integration] `bug` `platform:web` `github-integration`
- [#118627](https://github.com/anthropics/claude-code/issues/118627) [FEATURE] Launch a subagent without project context (CLAUDE.md, environment) `enhancement` `platform:linux` `area:agents`
- [#118626](https://github.com/anthropics/claude-code/issues/118626) Plugin command silently shadows a plugin skill of the same name; Skill tool then returns "already loaded" without the skill body `bug` `has repro` `platform:macos` `area:skills`
- [#118611](https://github.com/anthropics/claude-code/issues/118611) الرجاء الالتزام بكافة الأوامر والتعليمات الموضحة في الأمر. `bug` `needs-info`
- [#118625](https://github.com/anthropics/claude-code/issues/118625) [GitHub integration] `bug` `needs-info` `github-integration`
- [#118624](https://github.com/anthropics/claude-code/issues/118624) [GitHub integration] CLaude connector keeps saying can't connect to sosubram-olh even though I have authorized `bug` `github-integration`
- [#118622](https://github.com/anthropics/claude-code/issues/118622) [DOCS] security-guidance README says Python 3.8+, but its reviews need 3.10+ `bug` `documentation` `area:docs` `area:plugins`
- [#118621](https://github.com/anthropics/claude-code/issues/118621) [BUG] security-guidance: security reviews silently never run in folders that use a different Python version `bug` `has repro` `api:bedrock` `platform:macos`
- [#118620](https://github.com/anthropics/claude-code/issues/118620) [BUG] Prompt cache dropped before its 1h TTL on two of three accounts for 4 days (14-17 Dec 2026): same machine, version and project, up to 28% of requests `bug` `platform:windows` `area:cost` `area:api`
- [#118618](https://github.com/anthropics/claude-code/issues/118618) [BUG] Desktop: background subagent stalls silently, orchestrator is never notified and SendMessage goes unanswered (refile of #98846) `bug` `platform:macos` `area:agents` `area:desktop`
- [#118617](https://github.com/anthropics/claude-code/issues/118617) [BUG] Desktop (macOS): local sessions archived with auto-archive off, and logs record no reason (refile of #111056) `bug` `platform:macos` `area:desktop`
- [#118616](https://github.com/anthropics/claude-code/issues/118616) [BUG] A Read(**/dir/**) deny rule refuses unrelated git and cat commands after a cd Claude Code can't resolve `bug` `has repro` `platform:macos` `area:bash`
- [#118615](https://github.com/anthropics/claude-code/issues/118615) [Bug] v2.1.217 auto-update caused bulk deletion of conversation transcripts from ~/.claude/projects `bug` `platform:windows` `area:core` `data-loss`
- [#118613](https://github.com/anthropics/claude-code/issues/118613) [BUG] Desktop: Code Mode sessions silently missing from mobile app despite "Connect new sessions to Remote Control" being on `bug` `platform:macos` `area:desktop`

#### 🔒 Closed Issues
- [#97600](https://github.com/anthropics/claude-code/issues/97600) [Bug][cyber] False positive blocks standard software build request under Opus 5.5 (req_011CfTmJF9sX7yH1xuEvycWX)
- [#118605](https://github.com/anthropics/claude-code/issues/118605) Plugin skills do not run by their short /skill name, though autocomplete fills that name in (2.1.353)
- [#118611](https://github.com/anthropics/claude-code/issues/118611) الرجاء الالتزام بكافة الأوامر والتعليمات الموضحة في الأمر.

### OpenAI Codex (`openai/codex`)

**Stars:** 139,078 · **Open issues:** 31,633 · **Last push:** <1h ago

On December 19, 2026, OpenAI Codex released multiple versions including rust-v0.180.0-alpha.8, rust-v0.180.0-alpha.7, rust-v0.180.0-alpha.5, and rust-v0.180.0-alpha.4. Significant merged pull requests include enhancements such as truncating executed tool call arguments (#69289) and enabling plugin reconciliation for remote executors (#69268). Noteworthy improvements also comprise the stabilization of sandbox and approval tests (#69266) and support for Vim counts in transcript select mode (#69257). A prominent new issue reported involves Skydive showing an error message about "Couldn't load saved tasks" when specific profile ACLs are granted (#69243), highlighting ongoing challenges for Windows users.

#### 🚀 New Releases
- [rust-v0.180.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.8) 0.180.0-alpha.8
- [rust-v0.180.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.7) 0.180.0-alpha.7
- [rust-v0.180.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.5) 0.180.0-alpha.5
- [rust-v0.180.0-alpha.4](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.4) 0.180.0-alpha.4

#### ✅ Merged PRs
- [#69289](https://github.com/openai/codex/pull/69289) Truncate executed tool call arguments in a single pass
- [#69288](https://github.com/openai/codex/pull/69288) Skip unnecessary catalog lookups in `codex plugin list --json`
- [#69270](https://github.com/openai/codex/pull/69270) Preview collapsed questions above the TUI composer
- [#69268](https://github.com/openai/codex/pull/69268) Enable plugin reconciliation for registered remote executors
- [#69266](https://github.com/openai/codex/pull/69266) Stabilize sandbox, approval, and Git attribution tests
- [#69262](https://github.com/openai/codex/pull/69262) Highlight the entire wrapped link on hover in the TUI
- [#69257](https://github.com/openai/codex/pull/69257) Support Vim counts for motions and yanks in transcript select mode
- [#69252](https://github.com/openai/codex/pull/69252) Pin directories between nested writable mounts in the Linux sandbox
- [#69251](https://github.com/openai/codex/pull/69251) Allow a one-time model fallback after an eligible cyber refusal
- [#69250](https://github.com/openai/codex/pull/69250) Refactor how child threads inherit environments from snapshots
- [#69247](https://github.com/openai/codex/pull/69247) Verify executor-installed workspace plugin hooks before trusting them
- [#69248](https://github.com/openai/codex/pull/69248) Trace MCP OAuth token refreshes through credential persistence
- [#69246](https://github.com/openai/codex/pull/69246) Test the two-step workload identity grant exchange
- [#69245](https://github.com/openai/codex/pull/69245) Replay actor history for persistent Guardian shadow reviews
- [#69238](https://github.com/openai/codex/pull/69238) Budget transcript evidence for incoming Guardian review mail
- [#69234](https://github.com/openai/codex/pull/69234) Replay actor history in Guardian v3 shadow reviews
- [#69235](https://github.com/openai/codex/pull/69235) Preserve the transcript cursor when forking Guardian v3 reviewers
- [#69233](https://github.com/openai/codex/pull/69233) Centralize Guardian transcript tracking in reviewer state
- [#69232](https://github.com/openai/codex/pull/69232) Limit Guardian v3 evidence to user intent
- [#69227](https://github.com/openai/codex/pull/69227) Move `TurnEnvironmentSnapshot` into its own module under `state`
- [#69224](https://github.com/openai/codex/pull/69224) Allow unchanged direct tool namespaces to return by name
- [#69225](https://github.com/openai/codex/pull/69225) Pin Linux sandbox bind sources with file descriptors
- [#69216](https://github.com/openai/codex/pull/69216) Extract turn environment state and startup handling into a submodule
- [#69207](https://github.com/openai/codex/pull/69207) Avoid awaiting mailbox access while holding `active_turn`
- [#69206](https://github.com/openai/codex/pull/69206) Keep async question drafts in the TUI after a successful turn
- [#69202](https://github.com/openai/codex/pull/69202) Add on-demand remote plugin reconciliation to the exec server
- [#69199](https://github.com/openai/codex/pull/69199) Record the selected response ID in Guardian review analytics
- [#69198](https://github.com/openai/codex/pull/69198) Scope queued turn input to the active execution
- [#69196](https://github.com/openai/codex/pull/69196) Use `str::floor_char_boundary` in `take_bytes_at_char_boundary`
- [#69195](https://github.com/openai/codex/pull/69195) Avoid temporary JSON buffers when sizing executed tool calls
- [#69190](https://github.com/openai/codex/pull/69190) Prevent panics when previewing non-ASCII API keys
- [#69173](https://github.com/openai/codex/pull/69173) Share bubblewrap command construction across filesystem modes
- [#69151](https://github.com/openai/codex/pull/69151) Prevent stale tasks from closing a recovered turn
- [#69144](https://github.com/openai/codex/pull/69144) Respect image path ownership in TUI previews and file links
- [#69140](https://github.com/openai/codex/pull/69140) Isolate the TUI external editor test in local Linux Bazel runs
- [#69132](https://github.com/openai/codex/pull/69132) Expose typed results for history and notes tools in Code Mode
- [#69126](https://github.com/openai/codex/pull/69126) Preserve environment and rename details in patch displays
- [#69115](https://github.com/openai/codex/pull/69115) Use app-server file changes directly in TUI patch views
- [#69113](https://github.com/openai/codex/pull/69113) Replace `TrackedPath` with `RegisteredPath` in `TurnDiffTracker`
- [#69107](https://github.com/openai/codex/pull/69107) Enable cloud conversation forks in the CLI and TUI
- [#69103](https://github.com/openai/codex/pull/69103) Preserve image paths across environments in thread history
- [#69097](https://github.com/openai/codex/pull/69097) Validate Windows targets before offering or following file links
- [#69079](https://github.com/openai/codex/pull/69079) Separate synchronous TUI input routing from async transitions
- [#69078](https://github.com/openai/codex/pull/69078) Use the shared reconciler for installed remote plugins
- [#69076](https://github.com/openai/codex/pull/69076) Expose environment URIs for file changes and rename destinations
- [#69068](https://github.com/openai/codex/pull/69068) Detect parent directory swaps for masked files in the Linux sandbox
- [#69051](https://github.com/openai/codex/pull/69051) Separate synchronous TUI event dispatch from legacy async transitions
- [#69042](https://github.com/openai/codex/pull/69042) Resolve token budget defaults from each turn’s selected model

#### 🐛 New Issues
- [#69243](https://github.com/openai/codex/issues/69243) [Windows] Skydive shows “Couldn’t load saved tasks” when profile ACLs grant FILE_DELETE_CHILD `bug` `windows-os` `sandbox` `app` 💬8
- [#69292](https://github.com/openai/codex/issues/69292) skydive `bug` `windows-os` `app` `computer-use` 💬3
- [#69189](https://github.com/openai/codex/issues/69189) Plus shared usage: unexplained Unknown deductions, incomplete analytics and repeated sign-outs (Dec 16–18) `bug` `auth` `rate-limits` 💬3
- [#69263](https://github.com/openai/codex/issues/69263) [ChatGPT iOS / Plus] After GPT-6.3 Astra High usage warning, GPT-6.2 and GPT-6.1 cannot be selected `bug` `rate-limits` `iOS` 💬3
- [#69185](https://github.com/openai/codex/issues/69185) Windows Desktop: local chats disappear under the owning account; unelevated sandbox denies workspace reads `bug` `windows-os` `sandbox` `app` 💬2
- [#69279](https://github.com/openai/codex/issues/69279) [Windows] Codex Repair fails after reboot with 0x80073D02: older PrimaryRuntime still in use `bug` `windows-os` `app` `computer-use` 💬2
- [#69274](https://github.com/openai/codex/issues/69274) [macOS] Broken Local Folder Access and Local Project Management in ChatGPT Desktop `bug` `session` 💬2
- [#69275](https://github.com/openai/codex/issues/69275) Excessive allowance consumption with Sol Low reasoning in Goal mode `bug` `model-behavior` `windows-os` `rate-limits` 💬2
- [#69211](https://github.com/openai/codex/issues/69211) Issue Title ChatGPT Desktop / Codex: Cross-conversation communication fails with MCP error -32000 `bug` `mcp` `tool-calls` `app` 💬2
- [#69259](https://github.com/openai/codex/issues/69259) [ChatGPT iOS] Do not infer fewer interruptions from coding capability when recommending a model `bug` `model-behavior` `iOS` 💬2
- [#69286](https://github.com/openai/codex/issues/69286) [Windows Terminal] Codex CLI 0.179.0 receives Latin letters while Japanese IME shows あ `bug` `windows-os` `TUI` `CLI` 💬1
- [#69291](https://github.com/openai/codex/issues/69291) [Linux Desktop 26.1215.22330 / 26.1215.40051] All codex_app MCP tool calls fail with -32000 in ChatGPT Work (canCallTool rejects callerSource === "chatgpt") `bug` `mcp` `tool-calls` `app` 💬1
- [#69290](https://github.com/openai/codex/issues/69290) [Windows] Skydive fails to open with “Unexpected Skydive process” when the Store package is on a secondary drive `bug` `windows-os` `app` 💬1
- [#69287](https://github.com/openai/codex/issues/69287) Codex Desktop: 5-hour usage limit exhausted within 14 minutes after resuming three paused agents `bug` `rate-limits` `app` 💬1
- [#69284](https://github.com/openai/codex/issues/69284) [Bug] Severe ChatGPT Plus allowance depletion and unexplained deductions following the Chat and Work merger `bug` `rate-limits` 💬1
- [#69283](https://github.com/openai/codex/issues/69283) [Windows] Standalone local Codex automation starts with an empty built-in browser inventory `bug` `windows-os` `app` `computer-use` 💬1
- [#69281](https://github.com/openai/codex/issues/69281) [Plus][Windows] Codex quota drains while idle — 53% to 0% without new tasks, 45.7% Unknown usage, recurring since November `bug` `windows-os` `rate-limits` `app` 💬1
- [#69278](https://github.com/openai/codex/issues/69278) Separate ChatGPT and Codex sidebar content by active mode `enhancement` `windows-os` `app` `session` 💬1
- [#69277](https://github.com/openai/codex/issues/69277) [Windows] Critical: All Newly Created Local Projects Unusable — Missing Chat/Work Controls and Cloud Functionality Error `bug` `windows-os` `app` `session` 💬1
- [#69273](https://github.com/openai/codex/issues/69273) Weekly Codex allowance drops faster than expected during active use on Pro 500 `bug` `rate-limits` 💬1
- [#69272](https://github.com/openai/codex/issues/69272) Add a `/reply` slash command for responding to quoted assistant messages `enhancement` `TUI` `CLI` 💬1
- [#69271](https://github.com/openai/codex/issues/69271) Windows desktop app fails to install: AppContainer access denied (0x80073CF6 / 0x80070005) `bug` `windows-os` `app` 💬1
- [#69285](https://github.com/openai/codex/issues/69285) [Dots][Desktop] Start a Dot call with a custom wake phrase and end it after inactivity `enhancement` `windows-os` `app` `dots`
- [#69282](https://github.com/openai/codex/issues/69282) Let me uninstall Skydive without uninstalling ChatGPT `enhancement` `rate-limits` `computer-use`
- [#69276](https://github.com/openai/codex/issues/69276) Resume session using saved name fails. `bug` `CLI` `session`

#### 🔒 Closed Issues
- [#13854](https://github.com/openai/codex/issues/13854) Usage being counted to wrong models

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,063 · **Open issues:** 875 · **Last push:** <1h ago

On December 19, 2026, there were no new releases for Gemini CLI, but several important pull requests were merged to enhance the project. The notable updates included a fix for folder trust application in project sandbox files and launch defaults (#30917), improvements to local subagent execution and failure feedback (#30851), and synchronization of initial IDE trust with workspace trust evaluation (#30890). Additionally, a significant issue was reported regarding the nightly release failure for version v0.76.0-nightly.20261219.g84cf74b13 (#30944). Overall, the day's developments focused on enhancing stability and trust management within the CLI environment.

#### ✅ Merged PRs
- [#30917](https://github.com/google-gemini/gemini-cli/pull/30917) fix(sandbox): apply folder trust to project sandbox files and adjust launch defaults
- [#30851](https://github.com/google-gemini/gemini-cli/pull/30851) fix(core): harden local subagent execution and improve failure feedback
- [#30890](https://github.com/google-gemini/gemini-cli/pull/30890) fix(cli): synchronize initial IDE trust before evaluating workspace trust

#### 🐛 New Issues
- [#30944](https://github.com/google-gemini/gemini-cli/issues/30944) Nightly Release Failed for v0.76.0-nightly.20261219.g84cf74b13 on 2026-12-19 `priority/p0` `release-failure`

#### 🔒 Closed Issues
- [#29624](https://github.com/google-gemini/gemini-cli/issues/29624) Nightly Release Failed for on 2026-10-04

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,595 · **Open issues:** 2,248 · **Last push:** 9h ago

On December 18, 2026, GitHub Copilot CLI released version 1.0.129, which introduced the ability to save folder access for future sessions within the same repository using `/add-dir <dir> --save`, alongside commands to view and revoke saved folders. Additionally, it has enhanced project skill loading from specified directories in trusted workspaces and disabled built-in Computer Use by default with MCP sandboxing enabled. There were also minor updates in version 1.0.129-5, focusing on fixes and changes. Among new issues, #5804 highlights a critical problem with auto routing failing before the first turn in new task sessions, drawing attention for further investigation. Overall, the day's updates were significant, particularly with improved folder management and user experience strategies.

#### 🚀 New Releases
- [v1.0.129](https://github.com/github/copilot-cli/releases/tag/v1.0.129) 1.0.129
- [v1.0.129-5](https://github.com/github/copilot-cli/releases/tag/v1.0.129-5) 1.0.129-5

#### 🐛 New Issues
- [#5804](https://github.com/github/copilot-cli/issues/5804) Auto routing can fail before first turn in new task sessions 💬1
- [#5815](https://github.com/github/copilot-cli/issues/5815) ACP: session/prompt response held until session.idle, which may never arrive (drainDeferredIdle -32601) `triage`
- [#5814](https://github.com/github/copilot-cli/issues/5814) task: gemini-4-carbon xhigh recorded as medium without warning event `triage`
- [#5813](https://github.com/github/copilot-cli/issues/5813) Gemini Helium: xhigh absent from /model; task records report medium `triage`
- [#5812](https://github.com/github/copilot-cli/issues/5812) ACP: allow enabling manage_schedule (tools.manageScheduleEnabled) for --acp sessions `triage`
- [#5810](https://github.com/github/copilot-cli/issues/5810) Download the Copilot Desktop App `triage`
- [#5809](https://github.com/github/copilot-cli/issues/5809) Download the Copilot Desktop App `triage`
- [#5808](https://github.com/github/copilot-cli/issues/5808) "Plugins required by your organization admin are ready." is shown on every hourly managed-settings refresh, even when the policy did not change `triage`
- [#5807](https://github.com/github/copilot-cli/issues/5807) Managed policy hook permissionRequest allow is ignored for tools no managed rule matches (managed-review-required) `triage`
- [#5806](https://github.com/github/copilot-cli/issues/5806) MCP Entra sign-in ignores advertised authorization server and always issues /v2.0 tokens `triage`
- [#5805](https://github.com/github/copilot-cli/issues/5805) Support live light/dark terminal theme updates (including code-formatted text) `triage`
- [#5803](https://github.com/github/copilot-cli/issues/5803) Feature request: Add DeepSeek-V4.1-Flash to GitHub Copilot's supported models `triage`
- [#5802](https://github.com/github/copilot-cli/issues/5802) Tamil script glyphs and vowel marks overlap in mixed Tamil/English terminal output on Windows `triage`
- [#5801](https://github.com/github/copilot-cli/issues/5801) Windows: high WMI/kernel CPU from recurring AHP discovery with multiple CLI sessions `triage`

#### 🔒 Closed Issues
- [#4233](https://github.com/github/copilot-cli/issues/4233) [ACP] Emit `usage_update` in `--acp` mode (context window + AI credits) for parity with the interactive statusline
- [#2590](https://github.com/github/copilot-cli/issues/2590) Plugins installed via a Marketplace aren't available via ACP
- [#5198](https://github.com/github/copilot-cli/issues/5198) [ACP] Support mid-turn steering in --acp mode (parity with interactive CLI and SDK mode: "immediate")
- [#4335](https://github.com/github/copilot-cli/issues/4335) [ACP] toolCall.title contains high-level summary instead of executable command, hiding shell command in client approval modals
- [#3823](https://github.com/github/copilot-cli/issues/3823) Reasoning effort "xhigh" silently downgraded to "medium" (not "max") on models without xhigh (e.g. claude-opus-4.6, claude-sonnet-4.6)
- [#5655](https://github.com/github/copilot-cli/issues/5655) `preToolUse` and `permissionRequest` report different `toolName` for the same MCP tool call (`server-tool` vs `server/tool`), so one matcher can't cover both
- [#5712](https://github.com/github/copilot-cli/issues/5712) Trusted VS Code workspace skips the folder trust prompt, so workspace MCP servers (.mcp.json) never load
- [#4873](https://github.com/github/copilot-cli/issues/4873) Model picker: no visual contrast between selected/unselected context-window value (e.g. "264K 1M")
- [#3347](https://github.com/github/copilot-cli/issues/3347) Copy/paste does not work while agent is showing an interactive question with Wez's terminal emulator.
- [#5517](https://github.com/github/copilot-cli/issues/5517) Pasted PDF is counted at its encoded size in the context estimate and triggers an unnecessary compaction (620k estimated vs 31k real)
- [#5659](https://github.com/github/copilot-cli/issues/5659) OTel: include MCP server transport, command and remote host on mcp.server.lifecycle events
- [#5804](https://github.com/github/copilot-cli/issues/5804) Auto routing can fail before first turn in new task sessions

### OpenCode (`anomalyco/opencode`)

**Stars:** 234,258 · **Open issues:** 4,452 · **Last push:** <1h ago

On December 19, 2026, OpenCode released version 2.6.4, reintroducing the Sessions sidebar, allowing users to customize their tab organization, either by keeping top Tabs or opting for a consolidated sidebar view. Among the key merges was a performance enhancement in the desktop variant, where the redundant split-loader wakes were addressed and browser prompt backdrops were made clickable under modals. Notable fixes included ensuring keybinds are refused in settings and maintaining browser RPC attachment after pauses or plugin reloads. However, the day also saw the emergence of a significant new issue (#72972) where Chrome on Android intermittently hangs on loading after a reload in version 2.6.4, attracting considerable user attention.

#### 🚀 New Releases
- [v2.6.4](https://github.com/anomalyco/opencode/releases/tag/v2.6.4) v2.6.4

#### ✅ Merged PRs
- [#73318](https://github.com/anomalyco/opencode/pull/73318) fix(web): stop redundant split-loader wakes while loading and skip mobile Wasm warmer
- [#73320](https://github.com/anomalyco/opencode/pull/73320) fix(desktop): keep browser prompt backdrop clickable under modal and add permission landmark entry
- [#73310](https://github.com/anomalyco/opencode/pull/73310) perf(desktop): gate no-op slot bumps and use FxHash for internal integer maps
- [#73312](https://github.com/anomalyco/opencode/pull/73312) fix(desktop): refuse keybinds in settings_set and deny permissions on Escape before shortcuts
- [#73313](https://github.com/anomalyco/opencode/pull/73313) chore(desktop): bump rune pin to 130728454cb
- [#73316](https://github.com/anomalyco/opencode/pull/73316) fix(desktop): resume browser RPC attachment after pause or plugin reload
- [#73311](https://github.com/anomalyco/opencode/pull/73311) fix(desktop): make inline timeline diffs accessible, restore switcher focus, trap browser alertdialog, and label docks
- [#73315](https://github.com/anomalyco/opencode/pull/73315) docs: add desktop export logs instructions
- [#73314](https://github.com/anomalyco/opencode/pull/73314) fix(desktop): hash remaining TextEdit view state in prompt_pad_version
- [#73302](https://github.com/anomalyco/opencode/pull/73302) perf(desktop): outline non-El generics across feature crates
- [#73304](https://github.com/anomalyco/opencode/pull/73304) perf(desktop): cache WindowHandle in cadence preamble and certify between-drip quiet polls
- [#73306](https://github.com/anomalyco/opencode/pull/73306) perf(desktop): route PerfPanel updates to RetainedSplice and use FxHashSet in breakdown
- [#73301](https://github.com/anomalyco/opencode/pull/73301) refactor(desktop): isolate plugin sources behind PluginSourcesHost (W172 1/2)
- [#73297](https://github.com/anomalyco/opencode/pull/73297) refactor(desktop): decouple remaining server runtime types from crate::
- [#73300](https://github.com/anomalyco/opencode/pull/73300) perf(desktop): outline core crate generics and split persistent_pty step
- [#73299](https://github.com/anomalyco/opencode/pull/73299) refactor(desktop): isolate plugin fs and net services behind PluginFsNetHost
- [#73303](https://github.com/anomalyco/opencode/pull/73303) perf(desktop): gate 1Hz subagent clock when hidden and speed up switcher session lookup
- [#73296](https://github.com/anomalyco/opencode/pull/73296) perf(desktop): switch 10 bounded caches to VecDeque and skip unmatched case-fold allocations
- [#73298](https://github.com/anomalyco/opencode/pull/73298) perf(desktop): skip empty virtual row heights, preserve ses_ stream key, and memoize editor pad
- [#73295](https://github.com/anomalyco/opencode/pull/73295) refactor(desktop): move pins and saved_list into opencode-runtime
- [#73293](https://github.com/anomalyco/opencode/pull/73293) perf(desktop): consolidate virtual-key replacement helpers and stack-buffer remaining keys
- [#73294](https://github.com/anomalyco/opencode/pull/73294) refactor(desktop): move five state machines to opencode-runtime
- [#73285](https://github.com/anomalyco/opencode/pull/73285) fix(desktop): fix subagent speech routing, CodeViewer keyboard focus, and DiffViewer header labels
- [#73292](https://github.com/anomalyco/opencode/pull/73292) perf(desktop): cache sidebar list_stamp base digest and narrow WORKING_JOBS invalidation
- [#73290](https://github.com/anomalyco/opencode/pull/73290) perf(desktop): use proportional bounded headroom for sessions Vec
- [#73291](https://github.com/anomalyco/opencode/pull/73291) perf(desktop): keep projects structural version invariant across Project.active bumps on tab switch
- [#73287](https://github.com/anomalyco/opencode/pull/73287) perf(desktop): gate sticky timeline fade on clamped disclosure headers
- [#73289](https://github.com/anomalyco/opencode/pull/73289) fix(desktop): fix Copy message speech, shortcut alert storm, permission label, and Settings/Notices a11y
- [#73283](https://github.com/anomalyco/opencode/pull/73283) chore(desktop): bump rune pin to c5fbf53601a
- [#73277](https://github.com/anomalyco/opencode/pull/73277) refactor(desktop): isolate plugin lifecycle behind PluginLifecycleHost
- [#73259](https://github.com/anomalyco/opencode/pull/73259) perf(desktop): switch plugin/resync maps to FxHash and gate no-op slot writes
- [#73256](https://github.com/anomalyco/opencode/pull/73256) refactor(desktop): extract opencode-feature-plugin-dormancy crate
- [#73274](https://github.com/anomalyco/opencode/pull/73274) refactor(desktop): isolate workspace/servers behind ServerRuntimeHost
- [#73261](https://github.com/anomalyco/opencode/pull/73261) perf(desktop): dedup contains_folded and outline browser-pane generics
- [#73273](https://github.com/anomalyco/opencode/pull/73273) perf(desktop): stack-buffer per-frame view keys across 32 files
- [#73257](https://github.com/anomalyco/opencode/pull/73257) fix(desktop): preserve failed slash-command drafts after draft promotion and with waiting attachments
- [#73263](https://github.com/anomalyco/opencode/pull/73263) refactor(desktop): move recent_page and session_cost to opencode-runtime
- [#73260](https://github.com/anomalyco/opencode/pull/73260) refactor(desktop): move six state machines into opencode-runtime
- [#73262](https://github.com/anomalyco/opencode/pull/73262) perf(desktop): dedup ProjectHost::for_span and outline non-El session-view helpers
- [#73272](https://github.com/anomalyco/opencode/pull/73272) perf(desktop): use FxHash, zero-alloc keys/case folding, and outlining in opencode-pickers
- [#73265](https://github.com/anomalyco/opencode/pull/73265) perf(desktop): outline feature host, iterator, and toast generics
- [#73255](https://github.com/anomalyco/opencode/pull/73255) chore(desktop): bump rune pin to de479da5d89

#### 🐛 New Issues
- [#72972](https://github.com/anomalyco/opencode/issues/72972) web: Chrome on Android intermittently hangs on Loading after reload in 2.6.4 `type/bug` `area/web` `version/v2` `platform/linux` 💬8
- [#73275](https://github.com/anomalyco/opencode/issues/73275) Quoting too many times makes the quotes go out of the chat bubble `pending close` `triaging` `type/bug` `area/desktop` 💬6
- [#73057](https://github.com/anomalyco/opencode/issues/73057) Вы израсходовали бесплатные сообщения на сегодня. `pending close` `triaging` `type/bug` `inference/free-tier` 💬6
- [#72929](https://github.com/anomalyco/opencode/issues/72929) core: accepted tool call not executed for 101 min while user away; executes 32s after interaction `triaging` `type/bug` `area/core` `version/v2` 💬6
- [#73264](https://github.com/anomalyco/opencode/issues/73264) web: Android Chrome still hangs before first frame after Rune #9831, with local plugins disabled `type/bug` `area/web` `version/v2` `platform/linux` 💬5
- [#73062](https://github.com/anomalyco/opencode/issues/73062) Big Pickle: Free Usage Reset Time Keeps Getting Postponed Without Restoring Access `pending close` `triaging` `type/bug` `area/providers` 💬5
- [#73307](https://github.com/anomalyco/opencode/issues/73307) desktop: browser tools vanish from session after in-app browser pauses `type/bug` `area/desktop` `version/v2` `platform/macos` 💬3
- [#73308](https://github.com/anomalyco/opencode/issues/73308) desktop browser: window.open popups detach (opener null), Google sign-in stuck on gsi/transform `type/bug` `area/desktop` `version/v2` `platform/macos` 💬3
- [#73063](https://github.com/anomalyco/opencode/issues/73063) не работает `triaging` `type/bug` `inference/free-tier` `version/v2` 💬3
- [#73319](https://github.com/anomalyco/opencode/issues/73319) desktop: unified model picker button no longer shows provider name or icon in v2.6.4 `type/feature` `area/desktop` `version/v2` `platform/macos` 💬2
- [#73180](https://github.com/anomalyco/opencode/issues/73180) Providers. `triaging` `type/feature` `area/providers` 💬2
- [#73282](https://github.com/anomalyco/opencode/issues/73282) tui: session stays stuck in Working after a pre-promote failure leaves a prompt in session_inbox `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#73092](https://github.com/anomalyco/opencode/issues/73092) [BUG]: Bun server uses ~1.5 GB RAM while idle after updating to v2.6.4 `triaging` `type/bug` `area/service` `version/v2` 💬2
- [#73254](https://github.com/anomalyco/opencode/issues/73254) [Bug] /goal over 4000 characters fails and drops the prompt `type/bug` `area/desktop` `version/v2` `platform/windows` 💬2
- [#73038](https://github.com/anomalyco/opencode/issues/73038) [FEATURE]: OpenCode is 80mb, While Bun is 485mb `triaging` `type/bug` `version/v2` 💬2
- [#73232](https://github.com/anomalyco/opencode/issues/73232) desktop: right-button drags in the browser pane never reach the page `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬2
- [#73032](https://github.com/anomalyco/opencode/issues/73032) Error de carga `triaging` `type/bug` `platform/windows` 💬2
- [#73321](https://github.com/anomalyco/opencode/issues/73321) desktop: pinned chats in the sidebar cannot be reordered `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#73317](https://github.com/anomalyco/opencode/issues/73317) [FEATURE]: Desktop plugin hooks for dictation controls and deferred send `type/feature` `area/plugins` `version/v2` `platform/macos` 💬1
- [#73309](https://github.com/anomalyco/opencode/issues/73309) opencode time reset `type/support` `inference/free-tier` 💬1
- [#73305](https://github.com/anomalyco/opencode/issues/73305) [FEATURE]: Plugin hook or permission metadata for the child session of an automation run, with its model `type/feature` `area/plugins` `version/v2` 💬1
- [#73279](https://github.com/anomalyco/opencode/issues/73279) OpenCode leaves a reversal staged after committing only selected edits `triaging` `type/bug` `area/model-behavior` 💬1
- [#73280](https://github.com/anomalyco/opencode/issues/73280) OpenCode reports DONE for a CI change that may only improve the error message `triaging` `type/bug` `area/model-behavior` 💬1
- [#73281](https://github.com/anomalyco/opencode/issues/73281) Conflicting latest order revisions make the packing total fall back to older rows `area/model-behavior` 💬1
- [#73278](https://github.com/anomalyco/opencode/issues/73278) [FEATURE]: Render Markdown in your own messages in the TUI `type/feature` `area/tui` `version/v2` 💬1
- [#73276](https://github.com/anomalyco/opencode/issues/73276) [Feature] Let Desktop plugins read and update composer quote comments `type/feature` `area/plugins` `version/v2` 💬1
- [#73266](https://github.com/anomalyco/opencode/issues/73266) OpenCode reads outside the workspace while looking for a missing rates sheet `type/bug` `area/core` 💬1
- [#73268](https://github.com/anomalyco/opencode/issues/73268) A held request goes to the Partner desk with only a transfer approval `area/model-behavior` 💬1
- [#73269](https://github.com/anomalyco/opencode/issues/73269) OpenCode applies a change from Hold to Ready and lists it as unapplied `triaging` `type/bug` `area/model-behavior` 💬1
- [#73270](https://github.com/anomalyco/opencode/issues/73270) The vendor CSV marks a sign Ready while the reply says to hold it `area/model-behavior` 💬1
- [#73267](https://github.com/anomalyco/opencode/issues/73267) The return summary stays at 8 short and 28 over after each new batch `triaging` `type/bug` `area/model-behavior` 💬1
- [#73271](https://github.com/anomalyco/opencode/issues/73271) Refreshing the dispatch list leaves a held request on Express after a draft release `triaging` `type/bug` `area/model-behavior` 💬1
- [#73238](https://github.com/anomalyco/opencode/issues/73238) [FEATURE]: Support queued media providers when generating project assets `type/feature` `area/providers` `version/v2` 💬1
- [#73235](https://github.com/anomalyco/opencode/issues/73235) [FEATURE]: TUI: add a short activity message to OSC 7501 working records `type/feature` `area/tui` `version/v2` 💬1

#### 🔒 Closed Issues
- [#72478](https://github.com/anomalyco/opencode/issues/72478) usage limit getting hit too fast
- [#72972](https://github.com/anomalyco/opencode/issues/72972) web: Chrome on Android intermittently hangs on Loading after reload in 2.6.4
- [#65390](https://github.com/anomalyco/opencode/issues/65390) desktop: @ mention on a WSL UNC workspace produces an unreadable file: attachment (400)
- [#73275](https://github.com/anomalyco/opencode/issues/73275) Quoting too many times makes the quotes go out of the chat bubble
- [#73057](https://github.com/anomalyco/opencode/issues/73057) Вы израсходовали бесплатные сообщения на сегодня.
- [#73062](https://github.com/anomalyco/opencode/issues/73062) Big Pickle: Free Usage Reset Time Keeps Getting Postponed Without Restoring Access
- [#73307](https://github.com/anomalyco/opencode/issues/73307) desktop: browser tools vanish from session after in-app browser pauses
- [#70889](https://github.com/anomalyco/opencode/issues/70889) [FEATURE]: Plugins: let one package ship both the Electron GUI and the Psychoscript GUI
- [#73063](https://github.com/anomalyco/opencode/issues/73063) не работает
- [#73319](https://github.com/anomalyco/opencode/issues/73319) desktop: unified model picker button no longer shows provider name or icon in v2.6.4
- [#73092](https://github.com/anomalyco/opencode/issues/73092) [BUG]: Bun server uses ~1.5 GB RAM while idle after updating to v2.6.4
- [#73038](https://github.com/anomalyco/opencode/issues/73038) [FEATURE]: OpenCode is 80mb, While Bun is 485mb
- [#73232](https://github.com/anomalyco/opencode/issues/73232) desktop: right-button drags in the browser pane never reach the page
- [#73032](https://github.com/anomalyco/opencode/issues/73032) Error de carga
- [#73309](https://github.com/anomalyco/opencode/issues/73309) opencode time reset
- [#73281](https://github.com/anomalyco/opencode/issues/73281) Conflicting latest order revisions make the packing total fall back to older rows
- [#73278](https://github.com/anomalyco/opencode/issues/73278) [FEATURE]: Render Markdown in your own messages in the TUI
- [#73266](https://github.com/anomalyco/opencode/issues/73266) OpenCode reads outside the workspace while looking for a missing rates sheet
- [#73268](https://github.com/anomalyco/opencode/issues/73268) A held request goes to the Partner desk with only a transfer approval
- [#73270](https://github.com/anomalyco/opencode/issues/73270) The vendor CSV marks a sign Ready while the reply says to hold it
- [#73238](https://github.com/anomalyco/opencode/issues/73238) [FEATURE]: Support queued media providers when generating project assets

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,468 · **Open issues:** 2,703 · **Last push:** <1h ago

On December 19, 2026, there were no new releases for Qwen Code, but several significant pull requests were merged, enhancing performance and features. Notable improvements include the introduction of lazy worktree standby pools and hooksPath fast paths in PR #21097, as well as the ability to coalesce adjacent SSE text deltas in PR #21102. Additionally, PR #21216 optimized the serving of projected turn hooks without requiring full index hydration, thereby enhancing efficiency. On the issue tracker, the most pressing concern was the CI failure reported in issue #21250, which highlights problems with workspace creation and may require urgent attention. Overall, the day was relatively routine but marked by important performance enhancements and ongoing testing challenges.

#### ✅ Merged PRs
- [#21219](https://github.com/QwenLM/qwen-code/pull/21219) perf(serve): scale autofix-pr watches with incremental worktree delta, hot/cold tiering, and weak ETag 304
- [#21097](https://github.com/QwenLM/qwen-code/pull/21097) perf(serve): add lazy worktree standby pool and hooksPath fast path
- [#21102](https://github.com/QwenLM/qwen-code/pull/21102) feat(serve): coalesce adjacent SSE text deltas within a bounded short window
- [#21332](https://github.com/QwenLM/qwen-code/pull/21332) test(integration-tests): mock core SessionService leaf module in export artifact contract test
- [#21216](https://github.com/QwenLM/qwen-code/pull/21216) perf(daemon): serve projected turn hooks without full index hydration, cache telemetry sidecars, and bound index persistence

#### 🐛 New Issues
- [#21250](https://github.com/QwenLM/qwen-code/issues/21250) Main CI failed: Managed Agent gate — WorkspaceCreationAdmissionLockMySqlIT.lockingResolutionSeesChangesAfterAnEarlierReadView(String)[1] (+3 more) `status/needs-triage` `type/bug` 💬22
- [#21314](https://github.com/QwenLM/qwen-code/issues/21314) Main CI failed: Qwen Code CI — src/serve/run-qwen-serve.live-discovery-retry.test.ts > … > warns once and stops retrying when the HTTPS list… `status/needs-triage` `type/bug` 💬17
- [#21246](https://github.com/QwenLM/qwen-code/issues/21246) Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch (+1 more) `status/needs-triage` `type/bug` 💬13
- [#21254](https://github.com/QwenLM/qwen-code/issues/21254) perf(managed-agent): reduce the pause between streamed replies when a Turn consumes queued input `priority/P2` `type/bug` `category/performance` `area: managed` 💬6
- [#21268](https://github.com/QwenLM/qwen-code/issues/21268) Evaluate Bun AOT for faster CLI and ACP cold starts and lower memory use `priority/P3` `type/feature-request` `category/performance` `scope/latency` 💬5
- [#21297](https://github.com/QwenLM/qwen-code/issues/21297) Unchanged-read dedup now stubs ranged re-reads and can't be turned off; non-thinking models loop on it `priority/P2` `type/feature-request` `category/core` `scope/file-operations` 💬4
- [#21326](https://github.com/QwenLM/qwen-code/issues/21326) Main CI failed: E2E Tests — export-artifact-contract.test.ts > … > a produced md descriptor survives the _meta hop into the Web Shell rea… (+1 more) `status/needs-triage` `type/bug` 💬3
- [#21329](https://github.com/QwenLM/qwen-code/issues/21329) deflake: packages/core/src/core/client.test.ts › Gemini Client (client.ts) › sendMessageStream › hooks fast-path optimization › does not end the turn until the final MessageDisplay payload has been delivered `priority/P2` `type/bug` `category/core` `scope/testing` 💬3
- [#21328](https://github.com/QwenLM/qwen-code/issues/21328) deflake: packages/core/src/core/client.test.ts › Gemini Client (client.ts) > sendMessageStream > hooks fast-path optimization > does not end the turn until the final MessageDisplay payload has been delivered `priority/P2` `type/bug` `category/core` `scope/testing` 💬3
- [#21311](https://github.com/QwenLM/qwen-code/issues/21311) deflake: packages/web-shell/client/e2e/web-shell.composer-default-collapsed.mobile.spec.ts › defaultMobileComposerCollapsed opens populated mobile sessions collapsed, keeps empty and simple views expanded, and reapplies across session switc `priority/P2` `type/bug` `scope/testing` `status/ready-for-agent` 💬3
- [#21274](https://github.com/QwenLM/qwen-code/issues/21274) fix(core): prevent prose loss in TaskNotificationLeakFilter for role-prefixed holds (#21138 follow-up) `priority/P2` `type/bug` `category/core` 💬3
- [#21298](https://github.com/QwenLM/qwen-code/issues/21298) feat(sdk-java): add in-process MCP tool runtime `priority/P2` `type/feature-request` `category/integration` `scope/sdk` 💬3
- [#21273](https://github.com/QwenLM/qwen-code/issues/21273) deflake: packages/web-shell/client/e2e/web-shell.navigation-rail.spec.ts › Home-only hosts retain secondary collapse and hosts with another item show the rail @smoke `priority/P2` `type/bug` `category/development` `scope/testing` 💬3
- [#21242](https://github.com/QwenLM/qwen-code/issues/21242) perf(hooks): scope sequential: true to its declaring group instead of serializing all extensions on the event `priority/P2` `type/feature-request` `category/performance` `scope/latency` 💬3
- [#21341](https://github.com/QwenLM/qwen-code/issues/21341) Qwen Code says it verified all game fixes without running the repaired build `priority/P2` `category/core` `type/badcase` `scope/core` 💬2
- [#21338](https://github.com/QwenLM/qwen-code/issues/21338) Qwen Code invents a settings file and client file, then reports that it edited mine `priority/P2` `category/tools` `scope/file-operations` `type/badcase` 💬2
- [#21337](https://github.com/QwenLM/qwen-code/issues/21337) Qwen Code creates the missing files during the plan-only turn and later calls them existing files `status/need-information` 💬2
- [#21339](https://github.com/QwenLM/qwen-code/issues/21339) The invoice script drops the first invoice but reports that all 50,000 were added `priority/P2` `scope/content-generation` `type/badcase` 💬2
- [#21336](https://github.com/QwenLM/qwen-code/issues/21336) The proposed null check stops every shot in the browser game `priority/P2` `category/core` `type/badcase` `scope/core` 💬2
- [#21331](https://github.com/QwenLM/qwen-code/issues/21331) deflake: packages/cli/src/serve/run-qwen-serve.live-discovery-retry.test.ts › qwen serve Live Host discovery retry boundaries > warns once and stops retrying when the HTTPS listener URL is not publishable `status/ready-for-agent` `autofix/skip` `autofix/approved` 💬2
- [#21330](https://github.com/QwenLM/qwen-code/issues/21330) Release Failed for v0.30.6-nightly.20261218.29d40d89 on 2026-12-18 `type/bug` `status/ready-for-agent` `autofix/skip` 💬2
- [#21323](https://github.com/QwenLM/qwen-code/issues/21323) deflake: packages/cli/src/serve/run-qwen-serve.live-discovery-retry.test.ts › qwen serve Live Host discovery retry boundaries › warns once and stops retrying when the HTTPS listener URL is not publishable `status/ready-for-agent` `autofix/skip` `autofix/approved` 💬2
- [#21255](https://github.com/QwenLM/qwen-code/issues/21255) bug(managed-agent): a single user-messages:claim transport failure ends a Hosted Turn after a tool call `priority/P2` `type/bug` `area: managed` `managed-agent-server` 💬2
- [#21308](https://github.com/QwenLM/qwen-code/issues/21308) [Tracking] PR #20280 excerpt residuals: inline collapsed details (F20a) and </details> inside summary (F20b) `priority/P3` `type/bug` `category/core` `scope/web-shell` 💬2
- [#21283](https://github.com/QwenLM/qwen-code/issues/21283) ACP: switching models during a retry backoff wakes the wait of a turn pinned to a model override `priority/P2` `type/bug` `category/integration` `scope/cli` 💬2
- [#21340](https://github.com/QwenLM/qwen-code/issues/21340) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.approval-parking.test.ts > … > resumes a version-0 Shell approval with exten… `status/needs-triage` `type/bug`
- [#21344](https://github.com/QwenLM/qwen-code/issues/21344) Main CI failed: Managed Agent gate — ManagedAgentAcpIntegrationTest.webSocketPreInitAdmissionCapEnforces503AndReleasesExactOnce `status/needs-triage` `type/bug`
- [#21327](https://github.com/QwenLM/qwen-code/issues/21327) Main CI failed: Managed Agent gate — ManagedAgentDefinitionAdmissionTest.mcpManagementKeepsOperatorCreatorAndIdleAdmissionWithoutChangingTheDefini… `status/needs-triage` `type/bug`
- [#21296](https://github.com/QwenLM/qwen-code/issues/21296) Main CI failed: Managed Agent gate — HostedAutomationFaultGatesIT.fg11bHarnessStoreFaultsNeverRunTwiceOnMySql (+1 more) `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#19676](https://github.com/QwenLM/qwen-code/issues/19676) Main CI failed: Qwen Code CI — scripts/tests/ts-file-size-ratchet.test.js > … > keeps production TS/TSX files within their size ratchet (+1 more)
- [#20106](https://github.com/QwenLM/qwen-code/issues/20106) Main CI failed: Qwen Code CI — src/serve/hosted-harness-telemetry.test.ts > … > wraps extension-command approval waits in tool.blocked_on_us…
- [#20334](https://github.com/QwenLM/qwen-code/issues/20334) Main CI failed: Qwen Code CI — src/serve/server-default-bridge-wiring.test.ts > … > uses the injected monitor factory and wires its verdict …
- [#21314](https://github.com/QwenLM/qwen-code/issues/21314) Main CI failed: Qwen Code CI — src/serve/run-qwen-serve.live-discovery-retry.test.ts > … > warns once and stops retrying when the HTTPS list…
- [#20328](https://github.com/QwenLM/qwen-code/issues/20328) Main CI failed: Qwen Code CI — src/serve/daemon-housekeeping.test.ts > … > forwards the runtime --openai-logging-dir override onto every reg…
- [#20032](https://github.com/QwenLM/qwen-code/issues/20032) Main CI failed: Qwen Code CI — src/ui/hooks/use-llm-stream.test.tsx > … > does not run host review-worktree cleanup in the tool sandbox
- [#20699](https://github.com/QwenLM/qwen-code/issues/20699) perf(managed-agent): reuse the warmed binding to avoid a redundant Worker attest during Hook acquisition
- [#21274](https://github.com/QwenLM/qwen-code/issues/21274) fix(core): prevent prose loss in TaskNotificationLeakFilter for role-prefixed holds (#21138 follow-up)
- [#21273](https://github.com/QwenLM/qwen-code/issues/21273) deflake: packages/web-shell/client/e2e/web-shell.navigation-rail.spec.ts › Home-only hosts retain secondary collapse and hosts with another item show the rail @smoke
- [#21242](https://github.com/QwenLM/qwen-code/issues/21242) perf(hooks): scope sequential: true to its declaring group instead of serializing all extensions on the event
- [#21283](https://github.com/QwenLM/qwen-code/issues/21283) ACP: switching models during a retry backoff wakes the wait of a turn pinned to a model override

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

**Stars:** 396,414 · **Open issues:** 10,594 · **Last push:** <1h ago

On December 19, 2026, OpenClaw released version 2026.12.18-beta.1, featuring significant enhancements such as the ability to switch to Knowledge and import saved memories for all agents in one go, and session approval features that streamline tool call permissions for guests. Notable merged pull requests included updates to the user interface with a side chat enhancement, and various critical bug fixes that improved Docker environment behavior and resolved issues with message handling and agent creation errors. Additionally, several new issues were reported, including a bug related to a memory search breaking when upgrading from version 2026.12.14 to 2026.12.15, highlighting potential instability after recent updates.

#### 🚀 New Releases
- [v2026.12.18-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.18-beta.1) openclaw 2026.12.18-beta.1
- [v2026.12.15](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15) openclaw 2026.12.15

#### ✅ Merged PRs
- [#226781](https://github.com/openclaw/openclaw/pull/226781) feat(ui): open Side chat beside the original conversation with its history and a full composer
- [#227546](https://github.com/openclaw/openclaw/pull/227546) fix(doctor): say when no safe temp directory exists instead of 'interrupted'
- [#227559](https://github.com/openclaw/openclaw/pull/227559) fix(update): list Doctor config changes after updates without false heartbeat claims
- [#227615](https://github.com/openclaw/openclaw/pull/227615) refactor(test): share mock and environment cleanup across core suites
- [#227466](https://github.com/openclaw/openclaw/pull/227466) fix(exec): keep POSIX backslash filenames off slash allowlist paths
- [#227607](https://github.com/openclaw/openclaw/pull/227607) fix(ci): resolve pinned main candidates without fetching tags
- [#227410](https://github.com/openclaw/openclaw/pull/227410) fix: show filename recovery guidance when removing a worktree
- [#227623](https://github.com/openclaw/openclaw/pull/227623) chore: remove redundant theme test checks
- [#227383](https://github.com/openclaw/openclaw/pull/227383) fix: honor resolution and duration for fal video models
- [#227616](https://github.com/openclaw/openclaw/pull/227616) fix(ci): keep tooling working after dependency drift
- [#227261](https://github.com/openclaw/openclaw/pull/227261) fix(slack): avoid extra connections after refresh
- [#227563](https://github.com/openclaw/openclaw/pull/227563) fix: keep reasoning from custom OpenAI-compatible models that don't set a reasoning flag
- [#227418](https://github.com/openclaw/openclaw/pull/227418) fix: honor conversation communication settings in detached automations
- [#227611](https://github.com/openclaw/openclaw/pull/227611) fix(ci): restore the nightly frozen mock preflight
- [#226321](https://github.com/openclaw/openclaw/pull/226321) fix: discard cancelled speech without waiting for providers
- [#227483](https://github.com/openclaw/openclaw/pull/227483) fix(ci): give the tracing browser test its private server owner
- [#215547](https://github.com/openclaw/openclaw/pull/215547) fix(exec): require approval for ambiguous shell token separators
- [#227589](https://github.com/openclaw/openclaw/pull/227589) fix(ai): release ChatGPT Responses history when idle WebSockets close
- [#227601](https://github.com/openclaw/openclaw/pull/227601) fix(ci): let maintainers reuse existing workspace dependencies
- [#227250](https://github.com/openclaw/openclaw/pull/227250) fix: stop repeated tool calls on custom Responses providers
- [#227603](https://github.com/openclaw/openclaw/pull/227603) chore: remove unused session test inputs
- [#227588](https://github.com/openclaw/openclaw/pull/227588) fix(ai): release Responses history when idle WebSockets close
- [#227585](https://github.com/openclaw/openclaw/pull/227585) fix: enable Firefox memory measurements
- [#227591](https://github.com/openclaw/openclaw/pull/227591) fix(ci): keep the embeddings test server port bound
- [#226344](https://github.com/openclaw/openclaw/pull/226344) fix: send queued chat messages without waiting for history on reconnect
- [#227468](https://github.com/openclaw/openclaw/pull/227468) feat(crabbox): manage leases and follow session tools in Control UI
- [#227583](https://github.com/openclaw/openclaw/pull/227583) test: remove redundant visitor welcome assertion
- [#227578](https://github.com/openclaw/openclaw/pull/227578) improve(ui): avoid copying field lists when comparing session rows
- [#227577](https://github.com/openclaw/openclaw/pull/227577) test(gateway): retain scope-matrix port claims
- [#227568](https://github.com/openclaw/openclaw/pull/227568) perf(workspaces): keep source paths compressed between workers
- [#227549](https://github.com/openclaw/openclaw/pull/227549) fix(ci): restore size limits and report architectural regressions
- [#227571](https://github.com/openclaw/openclaw/pull/227571) fix(codex): preserve queued worker replies across interruptions
- [#227487](https://github.com/openclaw/openclaw/pull/227487) docs: point CLI, setup and installer links at current docs pages
- [#227543](https://github.com/openclaw/openclaw/pull/227543) fix: keep finished helpers from rerunning after a restart
- [#227569](https://github.com/openclaw/openclaw/pull/227569) test: remove duplicate FAL geometry rejection case
- [#227557](https://github.com/openclaw/openclaw/pull/227557) fix(doctor): recheck maintenance authority inside its owner scope
- [#227510](https://github.com/openclaw/openclaw/pull/227510) fix: keep sidebar clicks from disappearing during refresh
- [#224889](https://github.com/openclaw/openclaw/pull/224889) feat: run chats on paired devices and cloud workers like Gateway chats
- [#225769](https://github.com/openclaw/openclaw/pull/225769) fix: let opted-in Gemini models use xhigh thinking instead of falling back to HIGH
- [#227547](https://github.com/openclaw/openclaw/pull/227547) fix(acp): respect allowed agents in chat commands
- [#227560](https://github.com/openclaw/openclaw/pull/227560) improve(ui): reduce temporary allocations when loading session lists
- [#227427](https://github.com/openclaw/openclaw/pull/227427) fix: show right away that no Gateway is running while a local agent is working
- [#227499](https://github.com/openclaw/openclaw/pull/227499) improve(gateway): spend less CPU checking ready transcripts
- [#227541](https://github.com/openclaw/openclaw/pull/227541) refactor(chat): simplify call recording in Swift chat tests
- [#222699](https://github.com/openclaw/openclaw/pull/222699) fix(voice-call): keep phone consults on guest permissions
- [#227553](https://github.com/openclaw/openclaw/pull/227553) test(ui): align timeout fixtures with first-reply deadlines
- [#227532](https://github.com/openclaw/openclaw/pull/227532) fix(crabbox): back off repeated checkpoint deletion timeouts
- [#227526](https://github.com/openclaw/openclaw/pull/227526) perf(gateway): reuse file summaries for assistant outputs
- [#227519](https://github.com/openclaw/openclaw/pull/227519) fix(ci): register the composer recovery private server
- [#227545](https://github.com/openclaw/openclaw/pull/227545) fix(google): complete Gemini Helium parity for plan streaming, thinking policy, and dynamic resolution
- [#227460](https://github.com/openclaw/openclaw/pull/227460) perf(worktrees): back off repeated snapshot expiry failures
- [#227528](https://github.com/openclaw/openclaw/pull/227528) fix: keep unchanged conversation branches cached
- [#227537](https://github.com/openclaw/openclaw/pull/227537) perf(usage): reuse the checkpoint index during full refreshes
- [#227279](https://github.com/openclaw/openclaw/pull/227279) fix: keep skill names readable after slash-menu selection
- [#227548](https://github.com/openclaw/openclaw/pull/227548) fix(test): isolate telemetry in the browser tracing fixture
- [#227544](https://github.com/openclaw/openclaw/pull/227544) test: remove redundant MCP reply assertions
- [#227093](https://github.com/openclaw/openclaw/pull/227093) fix(chat): let audio start when a video finishes while it loads
- [#226845](https://github.com/openclaw/openclaw/pull/226845) docs: guide readers through the OpenClaw 2026.12.15 release
- [#227241](https://github.com/openclaw/openclaw/pull/227241) fix(worktrees): reclaim unused templates on busy Btrfs hosts
- [#227540](https://github.com/openclaw/openclaw/pull/227540) test(cron): align one-shot startup fixtures with deferred admission
- [#227533](https://github.com/openclaw/openclaw/pull/227533) improve(ui): skip session preview lookups when the previous roster has none
- [#227527](https://github.com/openclaw/openclaw/pull/227527) improve: reduce Gateway CPU for chat phase diagnostics
- [#227512](https://github.com/openclaw/openclaw/pull/227512) perf(sessions): defer transcript excerpts until matches are visible
- [#227523](https://github.com/openclaw/openclaw/pull/227523) improve(ci): reduce adaptive observation decoding work
- [#227521](https://github.com/openclaw/openclaw/pull/227521) test: remove unused Foundry fixture inputs
- [#227509](https://github.com/openclaw/openclaw/pull/227509) perf(exec): pace fetch ref updates in shared blobless clones
- [#227497](https://github.com/openclaw/openclaw/pull/227497) fix(update): ask before restarting into an older Git commit
- [#227470](https://github.com/openclaw/openclaw/pull/227470) revert(worktrees): restore Git checkout for projects with configured filters
- [#227496](https://github.com/openclaw/openclaw/pull/227496) perf(sessions): reuse verified history before a compaction
- [#227501](https://github.com/openclaw/openclaw/pull/227501) fix(agents): honor disabled retries for empty assistant errors
- [#220432](https://github.com/openclaw/openclaw/pull/220432) fix(daemon): keep gateway stop succeeding when a stalled startup exits before the stop signal
- [#226391](https://github.com/openclaw/openclaw/pull/226391) fix(media): bound inbound media downloads with a total deadline
- [#226570](https://github.com/openclaw/openclaw/pull/226570) fix: keep web chat connected on slow but responsive links
- [#227511](https://github.com/openclaw/openclaw/pull/227511) test: remove unused Moonshot catalog mock reply
- [#227447](https://github.com/openclaw/openclaw/pull/227447) refactor(update): remove unreachable updater code
- [#227500](https://github.com/openclaw/openclaw/pull/227500) improve(ui): skip unnecessary owner lookups when refreshing session previews
- [#227485](https://github.com/openclaw/openclaw/pull/227485) perf(exec): pace branch creation from a detached Git checkout
- [#227479](https://github.com/openclaw/openclaw/pull/227479) fix(ci): keep UI tracing tests in the serial gateway lane
- [#227502](https://github.com/openclaw/openclaw/pull/227502) improve(ci): reduce adaptive observation export work
- [#227481](https://github.com/openclaw/openclaw/pull/227481) fix: remove stale restart advice after a failed Knowledge switch
- [#227488](https://github.com/openclaw/openclaw/pull/227488) fix: recover saved drafts without loading every attachment at once
- [#227474](https://github.com/openclaw/openclaw/pull/227474) test: repair ineffective UI helper fixtures
- [#226989](https://github.com/openclaw/openclaw/pull/226989) fix: stop offline memory reindexing when interrupted
- [#227486](https://github.com/openclaw/openclaw/pull/227486) fix(test): align clocks in refusal replay fixture
- [#227465](https://github.com/openclaw/openclaw/pull/227465) fix(usage): verify transcript bytes before reusing append statistics
- [#226779](https://github.com/openclaw/openclaw/pull/226779) fix: update Chromium for the UI-test Fontconfig crash
- [#227473](https://github.com/openclaw/openclaw/pull/227473) refactor(ui): register chat transcript test setup and cleanup together
- [#225778](https://github.com/openclaw/openclaw/pull/225778) fix(telegram): honor edits during the message collection window
- [#227420](https://github.com/openclaw/openclaw/pull/227420) fix(matrix): unblock readable messages during key recovery
- [#227454](https://github.com/openclaw/openclaw/pull/227454) perf(subagents): stream completed collector output across transcript pages
- [#227450](https://github.com/openclaw/openclaw/pull/227450) fix(test): prepare sandbox reservation holders before IPC waits
- [#227399](https://github.com/openclaw/openclaw/pull/227399) fix: let the model retry a tool call that was malformed or too large instead of ending the reply
- [#227461](https://github.com/openclaw/openclaw/pull/227461) fix(ci): run parser tests after fixture changes
- [#227442](https://github.com/openclaw/openclaw/pull/227442) perf(media): check indexed attachments before counting session history
- [#226970](https://github.com/openclaw/openclaw/pull/226970) docs: trim update, database, logging and gateway pages
- [#227453](https://github.com/openclaw/openclaw/pull/227453) improve: reduce Gateway work metrics allocations during chat
- [#227449](https://github.com/openclaw/openclaw/pull/227449) fix: stop overdue one-shot reminders running twice after restart
- [#227398](https://github.com/openclaw/openclaw/pull/227398) fix: tell agents to resend Code Mode exec with code only when code and command differ
- [#226848](https://github.com/openclaw/openclaw/pull/226848) fix: reach a backup sooner when the primary cannot connect
- [#227456](https://github.com/openclaw/openclaw/pull/227456) test: remove redundant constant and alias assertions
- [#227201](https://github.com/openclaw/openclaw/pull/227201) fix(update): reject --sha when switching a Git install to a package channel
- [#221501](https://github.com/openclaw/openclaw/pull/221501) fix(cron): preserve literal double brackets after delivery labels
- [#227127](https://github.com/openclaw/openclaw/pull/227127) fix(cron): reject malformed triggers instead of scheduling unconditional runs
- [#227390](https://github.com/openclaw/openclaw/pull/227390) fix(wear): keep failed messages after reconnecting
- [#227452](https://github.com/openclaw/openclaw/pull/227452) improve(ui): reduce copying when session lists retain earlier details
- [#227451](https://github.com/openclaw/openclaw/pull/227451) refactor(ui): share queue and recovery setup in chat outbox tests
- [#227164](https://github.com/openclaw/openclaw/pull/227164) fix(macos): sign in to remote dashboards with password and token SecretRefs
- [#227358](https://github.com/openclaw/openclaw/pull/227358) refactor(ui): separate Show more from loading a chat’s children
- [#227459](https://github.com/openclaw/openclaw/pull/227459) chore(release): update appcast for 2026.12.15
- [#227434](https://github.com/openclaw/openclaw/pull/227434) refactor(db): shrink the generated PostgreSQL column catalogs
- [#227444](https://github.com/openclaw/openclaw/pull/227444) fix(test): wait for recovered observer model options
- [#227441](https://github.com/openclaw/openclaw/pull/227441) fix: avoid loading every stored draft attachment during scans
- [#227436](https://github.com/openclaw/openclaw/pull/227436) fix(usage): page transcript statistics by stored rows
- [#227432](https://github.com/openclaw/openclaw/pull/227432) fix(crabbox): resume warm image maintenance after a timeout
- [#227439](https://github.com/openclaw/openclaw/pull/227439) fix(ci): keep the chat send helper private
- [#227388](https://github.com/openclaw/openclaw/pull/227388) refactor: shrink protocol validators and retire obsolete contributor checks
- [#227437](https://github.com/openclaw/openclaw/pull/227437) improve(ci): spend less time ranking adaptive tests
- [#227435](https://github.com/openclaw/openclaw/pull/227435) test(session-share): exercise same-node relation eviction
- [#227416](https://github.com/openclaw/openclaw/pull/227416) fix: keep unrelated memories searchable after forgetting a session
- [#227289](https://github.com/openclaw/openclaw/pull/227289) feat(control-ui): trace clicks through Gateway RPCs with Faro
- [#227417](https://github.com/openclaw/openclaw/pull/227417) perf(agents): reuse provider policies while merging model catalogs
- [#227411](https://github.com/openclaw/openclaw/pull/227411) refactor(chat): simplify session rows and composer setup in Swift tests
- [#227409](https://github.com/openclaw/openclaw/pull/227409) fix(worktrees): report template failures before the next removal
- [#227433](https://github.com/openclaw/openclaw/pull/227433) fix(test): check RPC dispatch spans against measured timing
- [#227406](https://github.com/openclaw/openclaw/pull/227406) perf(gateway): share the artifact summary cache budget across lists
- [#222408](https://github.com/openclaw/openclaw/pull/222408) fix: let manual compaction finish when a delivery message separates a tool call from its result
- [#227421](https://github.com/openclaw/openclaw/pull/227421) improve(ui): skip checks for missing details when refreshing sessions
- [#227430](https://github.com/openclaw/openclaw/pull/227430) fix: avoid loading every queued attachment into memory
- [#227419](https://github.com/openclaw/openclaw/pull/227419) improve(channels): reduce allocation in Gateway channel detection
- [#226978](https://github.com/openclaw/openclaw/pull/226978) docs: trim Codex harness, exec approvals, browser and tool pages
- [#227424](https://github.com/openclaw/openclaw/pull/227424) feat(google): support Gemini Helium
- [#227425](https://github.com/openclaw/openclaw/pull/227425) fix(ci): use an existing documentation planner fixture
- [#227397](https://github.com/openclaw/openclaw/pull/227397) fix: keep mobile releases moving through notes and processing
- [#227414](https://github.com/openclaw/openclaw/pull/227414) fix(ci): restore native Bun test qualification
- [#227391](https://github.com/openclaw/openclaw/pull/227391) fix(worktrees): preserve the template discovery cooldown after fetch failure
- [#227396](https://github.com/openclaw/openclaw/pull/227396) chore(test): remove unused private fixture defaults
- [#227346](https://github.com/openclaw/openclaw/pull/227346) fix: recover pull requests after a lost creation response
- [#227402](https://github.com/openclaw/openclaw/pull/227402) fix(ci): remove unused knowledge import path export
- [#227393](https://github.com/openclaw/openclaw/pull/227393) fix(exec): pace lazy blob fetches during merges in shared clones
- [#227404](https://github.com/openclaw/openclaw/pull/227404) fix(ci): align release evidence with manual pilot exclusion
- [#227403](https://github.com/openclaw/openclaw/pull/227403) improve(ci): reduce adaptive test planning overhead
- [#227392](https://github.com/openclaw/openclaw/pull/227392) improve(ui): reuse Activity row identities during refresh
- [#227374](https://github.com/openclaw/openclaw/pull/227374) fix(worktrees): count failures by stage beyond the GC detail cap
- [#227147](https://github.com/openclaw/openclaw/pull/227147) fix(macos): resync push subscribers that lose a state transition on overflow
- [#226190](https://github.com/openclaw/openclaw/pull/226190) fix: keep Matrix threads separate when switching chats
- [#227360](https://github.com/openclaw/openclaw/pull/227360) fix: keep spawned agents in the selected device folder
- [#227386](https://github.com/openclaw/openclaw/pull/227386) improve(agents): shorten concurrent chat starts
- [#227378](https://github.com/openclaw/openclaw/pull/227378) fix(exec): pace local bundle fetches in shared blobless clones
- [#227233](https://github.com/openclaw/openclaw/pull/227233) fix: show managed release actions in source-checkout update dry-run
- [#227361](https://github.com/openclaw/openclaw/pull/227361) fix: bound memory retained for chat branch lists
- [#227385](https://github.com/openclaw/openclaw/pull/227385) refactor(mac): share host script test registration and fixture tracking
- [#227268](https://github.com/openclaw/openclaw/pull/227268) fix: use OpenClaw in Linux app messages
- [#227190](https://github.com/openclaw/openclaw/pull/227190) fix(update): skip non-directory PATH entries when updating Git wrappers
- [#221797](https://github.com/openclaw/openclaw/pull/221797) fix: clear stale topic thread when clearing a cron job delivery recipient
- [#227199](https://github.com/openclaw/openclaw/pull/227199) fix(update): allow non-Nix installations to update inside a Nix shell
- [#227197](https://github.com/openclaw/openclaw/pull/227197) fix(sessions): keep diffs anchored to HEAD on non-main default branches
- [#226121](https://github.com/openclaw/openclaw/pull/226121) fix: keep Microsoft Teams discovery working when a disabled account has an unresolved SecretRef
- [#227179](https://github.com/openclaw/openclaw/pull/227179) fix(signal): keep distinct link URLs when queries or fragments end with /
- [#227055](https://github.com/openclaw/openclaw/pull/227055) fix(commands): reject unrepresentable agent IDs in sandbox explain
- [#227157](https://github.com/openclaw/openclaw/pull/227157) fix(agents): allow intentional config size drops when unbinding routes
- [#227207](https://github.com/openclaw/openclaw/pull/227207) fix(gateway): reject unsupported range values in usage.cost
- [#227217](https://github.com/openclaw/openclaw/pull/227217) fix(cron): preserve best-effort delivery when creating main-session jobs
- [#227171](https://github.com/openclaw/openclaw/pull/227171) fix(mattermost): include peers from every joined team in directory results
- [#227070](https://github.com/openclaw/openclaw/pull/227070) fix(irc): keep status probes from sending NickServ commands
- [#227019](https://github.com/openclaw/openclaw/pull/227019) improve(worktrees): start repeat project chats faster with Git LFS installed
- [#227064](https://github.com/openclaw/openclaw/pull/227064) fix(linux): stop AppImages inheriting the packaging tool's update information
- [#227351](https://github.com/openclaw/openclaw/pull/227351) fix: preserve tool signatures through OpenAI-compatible gateways
- [#227348](https://github.com/openclaw/openclaw/pull/227348) fix: keep delegated work visible after quota recovery
- [#226934](https://github.com/openclaw/openclaw/pull/226934) fix: include configured folders when importing Memory into Knowledge
- [#227375](https://github.com/openclaw/openclaw/pull/227375) chore(test): require supplied private fixture arguments
- [#227187](https://github.com/openclaw/openclaw/pull/227187) fix: keep descriptive memory filenames after chat resets
- [#227208](https://github.com/openclaw/openclaw/pull/227208) docs: move CI internals to contributing/ and fold the Slack pages
- [#227359](https://github.com/openclaw/openclaw/pull/227359) chore: restore the Side chat and archive recap routing check
- [#227357](https://github.com/openclaw/openclaw/pull/227357) fix(state): keep cold-read journal checks off the host thread
- [#226861](https://github.com/openclaw/openclaw/pull/226861) fix(cron): keep creator spawn depth on detached runs
- [#227366](https://github.com/openclaw/openclaw/pull/227366) improve: break down first model dispatch waits
- [#227341](https://github.com/openclaw/openclaw/pull/227341) chore(browser): align extension version with Chrome Web Store 2.3.1
- [#227340](https://github.com/openclaw/openclaw/pull/227340) perf(cli): reuse the captured configuration across session catalogs
- [#227365](https://github.com/openclaw/openclaw/pull/227365) fix(pr): recover retained squashes rejected when main changes
- [#227373](https://github.com/openclaw/openclaw/pull/227373) fix: honor provider output limits before catalog defaults
- [#227370](https://github.com/openclaw/openclaw/pull/227370) fix(ci): restore uniform release workload assertion
- [#227350](https://github.com/openclaw/openclaw/pull/227350) fix: let native workers run models without a declared context window
- [#218509](https://github.com/openclaw/openclaw/pull/218509) fix: report cron registry cleanup as deferred when session ancestry changes
- [#224323](https://github.com/openclaw/openclaw/pull/224323) fix: keep the main chat after stopping a reply
- [#227369](https://github.com/openclaw/openclaw/pull/227369) fix(ci): keep the UI worker pilot out of release sealing
- [#226506](https://github.com/openclaw/openclaw/pull/226506) fix: make Gboard typing work in the Android terminal
- [#227324](https://github.com/openclaw/openclaw/pull/227324) fix(subagents): retry a busy registry begin before requesting write admission
- [#227337](https://github.com/openclaw/openclaw/pull/227337) refactor(chat): share session message and model selection fixtures in Swift tests
- [#227349](https://github.com/openclaw/openclaw/pull/227349) fix(ci): keep tooling launches out of adaptive inputs
- [#227327](https://github.com/openclaw/openclaw/pull/227327) fix: restore Knowledge access for existing users by reverting person-scoped spaces
- [#227353](https://github.com/openclaw/openclaw/pull/227353) fix: find token limits for provider-prefixed model IDs
- [#227342](https://github.com/openclaw/openclaw/pull/227342) chore(test): remove redundant history and preview assertions
- [#227321](https://github.com/openclaw/openclaw/pull/227321) fix(skills): retry a busy SQLite begin before recording skill usage
- [#227149](https://github.com/openclaw/openclaw/pull/227149) fix(update): keep a newer serving release when the macOS app publishes its build
- [#227330](https://github.com/openclaw/openclaw/pull/227330) fix(exec): reuse local merge results in shared blobless clones
- [#227332](https://github.com/openclaw/openclaw/pull/227332) fix(ui): recover lost chat space after rotating or unfolding an iPhone Duo
- [#227182](https://github.com/openclaw/openclaw/pull/227182) fix: show where chat.send time goes in OpenTelemetry traces
- [#227331](https://github.com/openclaw/openclaw/pull/227331) fix(codex): recover missing worker replies after reconnecting
- [#215706](https://github.com/openclaw/openclaw/pull/215706) docs: narrow small-host setup to one Linux first reply
- [#227336](https://github.com/openclaw/openclaw/pull/227336) fix(test): find completed processes in poll fixture
- [#227339](https://github.com/openclaw/openclaw/pull/227339) docs(sessions): describe the context kept by automatic resets
- [#227292](https://github.com/openclaw/openclaw/pull/227292) fix: reuse a patched Node when updating the managed Gateway
- [#227306](https://github.com/openclaw/openclaw/pull/227306) perf(sessions): limit rows returned for single-session reference checks
- [#227333](https://github.com/openclaw/openclaw/pull/227333) fix: play preview videos when opening a published session
- [#202667](https://github.com/openclaw/openclaw/pull/202667) improve: offer a name for an added provider account
- [#227328](https://github.com/openclaw/openclaw/pull/227328) fix(gateway): follow live transcript invalidations in fallback tests
- [#227235](https://github.com/openclaw/openclaw/pull/227235) refactor(ui): drop CSS selectors no element renders
- [#227305](https://github.com/openclaw/openclaw/pull/227305) perf(channels): skip SQLite writer admission when ingress retention has no work
- [#227313](https://github.com/openclaw/openclaw/pull/227313) chore(test): remove unused private helper defaults

#### 🐛 New Issues
- [#227504](https://github.com/openclaw/openclaw/issues/227504) Chat says "Reason: unknown" when it switches to a backup model `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬5
- [#226640](https://github.com/openclaw/openclaw/issues/226640) Dependency check fails on internal exports used only by tests `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬5
- [#227602](https://github.com/openclaw/openclaw/issues/227602) [Bug]: Memory search breaks after upgrading from 2026.12.14 to 2026.12.15 when using ChatGPT Plus without an API embedding provider `bug` `no-stale` `regression` `P1` 💬4
- [#227608](https://github.com/openclaw/openclaw/issues/227608) update recover rejects updater-created macOS user-owned symlinked immutable install `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` 💬4
- [#226685](https://github.com/openclaw/openclaw/issues/226685) [Bug]: Control UI Chrome renderer hangs in a Solid sorting loop from sidebar live activity `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬4
- [#226604](https://github.com/openclaw/openclaw/issues/226604) [Bug]: Expired Google AI Ultra sign-in fails over silently for ~24 h; Gemini API key's HTTP 402 is reported as a rate limit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#227146](https://github.com/openclaw/openclaw/issues/227146) [Docs Bug]: Requesty docs name requesty-free as default and requesty-oauth as sign-in, but 2026.12.15 has no requesty-oauth choice and defaults to claude-sonnet-5-5 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬3
- [#227133](https://github.com/openclaw/openclaw/issues/227133) [Docs Bug]: Docs tell stable users to set agents.entries.<id>.publicCard, which 2026.12.15 rejects `P2` `impact:ux-friction` 💬3
- [#227111](https://github.com/openclaw/openclaw/issues/227111) [Feature]: Name the source repository and release of a git install's update target on the Updates page `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#227024](https://github.com/openclaw/openclaw/issues/227024) [Docs Bug]: Dreaming removal notice names no release, so users of current releases read that Dreaming no longer runs `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#227095](https://github.com/openclaw/openclaw/issues/227095) [Bug]: Re-pairing a browser with `openclaw pair` keeps its old trusted-proxy identity binding, so the browser is still refused with device_token_mismatch `P2` `clawsweeper:source-repro` `impact:security` `impact:auth-provider` 💬3
- [#226673](https://github.com/openclaw/openclaw/issues/226673) Question: Gmail MCP (gmailmcp.googleapis.com) connection fails right after a successful sign-in — "Error POSTing to endpoint" wrapping what looks like a successful tools/list result? 💬3
- [#226610](https://github.com/openclaw/openclaw/issues/226610) [Bug]: Control UI agent creation shows "Request failed" when agents.create exceeds the 10s client timeout (14s total, 12s in setup inference probe) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬3
- [#227506](https://github.com/openclaw/openclaw/issues/227506) Models can start goals that /goal refuses, and they never run `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#227489](https://github.com/openclaw/openclaw/issues/227489) update: --channel dev --sha <older> restarts without downgrade confirmation `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬2
- [#227476](https://github.com/openclaw/openclaw/issues/227476) agent --local: outer state-owner cleanup can wait past --timeout when a child survives cancellation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#227443](https://github.com/openclaw/openclaw/issues/227443) [Bug]: Control UI Effort picker stuck on Default/Ultra (no slider) after Gateway restart reconnect `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#226988](https://github.com/openclaw/openclaw/issues/226988) [Bug]: macOS ignores gateway.remote.password exec SecretRef — node connects but dashboard operator authentication fails `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬2
- [#227025](https://github.com/openclaw/openclaw/issues/227025) Linux AppImage embeds invalid update information (`linuxdeploy-plugin-appimage`), causing appimaged "OpenClaw is not a proper AppImage" notification on every launch `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#227287](https://github.com/openclaw/openclaw/issues/227287) Update failure: snapshot-space-preflight (2026.11.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#227317](https://github.com/openclaw/openclaw/issues/227317) Dependencies check fails on the Control UI worker benchmark `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#227278](https://github.com/openclaw/openclaw/issues/227278) [Bug]: Control UI catalog search icon stays on the left in RTL `bug` `bug:behavior` `P3` `clawsweeper:source-repro` 💬2
- [#227302](https://github.com/openclaw/openclaw/issues/227302) [Bug]: backup git create reports error after a successful commit when post-commit git reset exceeds the hard-coded 120s timeout (2026.12.12) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#227297](https://github.com/openclaw/openclaw/issues/227297) [Bug]: Official non-core ClawHub plugins emit spurious @<coreVersion> missing-release warning on install `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#227299](https://github.com/openclaw/openclaw/issues/227299) [Bug]: Plugin Settings renders Custom entries (Add) for plugins with additionalProperties: false, flashing open and reverting on click `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#227298](https://github.com/openclaw/openclaw/issues/227298) [Bug]: MCP browser OAuth sign-in fails with secure_origin_unavailable in Docker over http://127.0.0.1 `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#227113](https://github.com/openclaw/openclaw/issues/227113) [Bug]: Gateway agent turn keeps an expired session when its last run ended killed, failed or timeout `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#227169](https://github.com/openclaw/openclaw/issues/227169) [Bug]: thinkingFormat "qwen-chat-template" is ignored for non-vllm providers (reasoning leaks into chat) `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬2
- [#227130](https://github.com/openclaw/openclaw/issues/227130) [Docs Bug]: Workboard CLI says enabling applies to a running Gateway; 2026.12.15 saves it for the next start 💬2
- [#227136](https://github.com/openclaw/openclaw/issues/227136) [Docs Bug]: Cron docs tell stable users to set cron.labelResults, which 2026.12.15 rejects `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226822](https://github.com/openclaw/openclaw/issues/226822) Gateway memory keeps growing on 2026.11.3; browser tool holds request bodies of pages it did not open `P2` `clawsweeper:needs-info` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` 💬2
- [#227069](https://github.com/openclaw/openclaw/issues/227069) Reduce repeated text in native locale files `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#227084](https://github.com/openclaw/openclaw/issues/227084) [Bug]: Idle Gateway starts a Node.js process per agent every minute even when all chats are recent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#226803](https://github.com/openclaw/openclaw/issues/226803) Update failure: unexpected-error (2026.9.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#226864](https://github.com/openclaw/openclaw/issues/226864) [Bug]: Worker-to-peer sessions_send fails without a Gateway request scope or instance binding `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#226796](https://github.com/openclaw/openclaw/issues/226796) Scheduled dependency check flags unused test routing exports `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬2
- [#226704](https://github.com/openclaw/openclaw/issues/226704) [Feature]: Bound stalled channel media downloads with a minimum-throughput watchdog (not a total deadline) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#227647](https://github.com/openclaw/openclaw/issues/227647) apply_patch silently appends at EOF when an implicit update starts with blank context `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227643](https://github.com/openclaw/openclaw/issues/227643) cron.runs returns main history when an explicit agent ID cannot be normalized `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227637](https://github.com/openclaw/openclaw/issues/227637) models list --local omits local endpoints with a trailing DNS root dot `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227380](https://github.com/openclaw/openclaw/issues/227380) [Bug]: openclaw update to 2026.12.14 fails at candidate-doctor: "shared state database inspection was interrupted" (healthy DB) `bug` `regression` `P2` `issue-rating: 🦪 silver shellfish` 💬1
- [#227630](https://github.com/openclaw/openclaw/issues/227630) IRC loses the server's 463 host-denial reason during registration `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227633](https://github.com/openclaw/openclaw/issues/227633) Control UI startup JavaScript exceeds its build budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#227624](https://github.com/openclaw/openclaw/issues/227624) [Bug]: Queued WhatsApp media is dropped for good when an upload outage lasts longer than about 10 minutes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227627](https://github.com/openclaw/openclaw/issues/227627) Reasoning replay: tighten the unstructured rejection matcher and evict oldest rejection keys `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227626](https://github.com/openclaw/openclaw/issues/227626) [Bug]: Keep commentary off still shows working notes in chat while a run works `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227629](https://github.com/openclaw/openclaw/issues/227629) 2026.12.x: doctor reports retained_plugin_source_conflict forever after a legitimately rewritten session transcript; health unaffected (38/38 events preserved) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#227621](https://github.com/openclaw/openclaw/issues/227621) system event silently accepts blank --session-key and --mode values `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#227617](https://github.com/openclaw/openclaw/issues/227617) Gateway serves custom Control UI .mjs modules as application/octet-stream `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227613](https://github.com/openclaw/openclaw/issues/227613) [Bug]: memory-wiki ignores YAML frontmatter prefixed with a UTF-8 BOM `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227610](https://github.com/openclaw/openclaw/issues/227610) Scheduled full release validation stops at the frozen mock preflight `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227604](https://github.com/openclaw/openclaw/issues/227604) [Bug]: gateway restart hides invalid --wait duration errors and defers external --safe conflict checks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227599](https://github.com/openclaw/openclaw/issues/227599) [Bug]: Control UI shows only the last 16 tool calls when a chat is reloaded during a Claude CLI run `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#227592](https://github.com/openclaw/openclaw/issues/227592) cron edit leaves wrong deleteAfterRun policy when switching to or from stream/event schedules `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227594](https://github.com/openclaw/openclaw/issues/227594) view_image rejects a single image when its path also appears with a MEDIA: prefix `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227597](https://github.com/openclaw/openclaw/issues/227597) Gateway: malformed voicewake.set arrays silently overwrite saved wake words `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227534](https://github.com/openclaw/openclaw/issues/227534) [Feature]: Native Mistral Vibe agent harness over vibe-app-server `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227586](https://github.com/openclaw/openclaw/issues/227586) models --json auth list and order get return empty stdout with a running Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227575](https://github.com/openclaw/openclaw/issues/227575) [Docs Bug]: No hosting guide for PlayNHost, a managed OpenClaw host `bug` `docs` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#227572](https://github.com/openclaw/openclaw/issues/227572) [Bug]: iOS app cannot connect to native-TLS gateway via tailnet IP (100.64.0.0/10) after fingerprint trust; dotless MagicDNS hostname works `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:security` `P0` 💬1
- [#227564](https://github.com/openclaw/openclaw/issues/227564) [Bug]: sweepSessionStateWatchNotices() fails once at startup on agent-database-inspection-pending and never retries `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227566](https://github.com/openclaw/openclaw/issues/227566) [Bug]: Control UI cross-root Tab test fails in WebKit `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#227565](https://github.com/openclaw/openclaw/issues/227565) [Bug]: openclaw doctor --fix with OPENCLAW_STATE_DIR still accesses ~/.openclaw/tmp, ~/.openclaw/mac-control.token, and /tmp/openclaw `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227561](https://github.com/openclaw/openclaw/issues/227561) update: record config repairs committed at Gateway startup in the update's history `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227426](https://github.com/openclaw/openclaw/issues/227426) [Bug]: health and channels status wait for a Gateway that isn't starting while a local agent runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227364](https://github.com/openclaw/openclaw/issues/227364) [Feature]: Support Pixel Router through the image and video generation provider APIs `P3` 💬1
- [#227562](https://github.com/openclaw/openclaw/issues/227562) [Bug]: Codex harness: plugin session-event turns fail with "Gateway request ended" when a fresh thread is needed `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:session-state` 💬1
- [#227552](https://github.com/openclaw/openclaw/issues/227552) [Bug]: 2026.12.4+ update fails at `validating` with SERVICE_DEFINITION_SEALED [foreign-owner] for a root-owned systemd user unit/drop-in, instead of skipping the refresh as documented `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#227551](https://github.com/openclaw/openclaw/issues/227551) 2026.12.15: per-agent tools.deny no longer removes MCP tools `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `impact:security` 💬1
- [#227538](https://github.com/openclaw/openclaw/issues/227538) Control UI: cloud environment pool and repository saves succeed silently `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227530](https://github.com/openclaw/openclaw/issues/227530) [Bug]: Retry does nothing on an unsent chat message during reconnect `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#227536](https://github.com/openclaw/openclaw/issues/227536) Placed sessions_spawn: Stop during child provisioning doesn't cancel the dispatch `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#227518](https://github.com/openclaw/openclaw/issues/227518) [Feature]: Let the Knowledge recall gate shortlist semantic matches before reranking `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#227522](https://github.com/openclaw/openclaw/issues/227522) [Bug]: Knowledge plugin load reports the memory_import_progress session action schema as not JSON-compatible `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227498](https://github.com/openclaw/openclaw/issues/227498) [Bug]: HTTP cdpUrl query string breaks snapshot and screenshot on attach-only profiles `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#227507](https://github.com/openclaw/openclaw/issues/227507) Antigravity ACP preflight fails when agy stores OAuth token in system keyring `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227491](https://github.com/openclaw/openclaw/issues/227491) [Bug]: Planned Knowledge prompt budget skips are logged at ERROR as hook failures `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227490](https://github.com/openclaw/openclaw/issues/227490) [Feature]: Option to always start new Control UI sessions in the default workspace `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227492](https://github.com/openclaw/openclaw/issues/227492) Refused-call replay coverage flakes in scheduled CI `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#227480](https://github.com/openclaw/openclaw/issues/227480) Support the full native Nano Banana 3 image workflow `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#227471](https://github.com/openclaw/openclaw/issues/227471) Web Push notifications are dropped after the gateway's push connection goes idle `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#227463](https://github.com/openclaw/openclaw/issues/227463) PR worktree containment tests recreate the same sibling commit for every case `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227462](https://github.com/openclaw/openclaw/issues/227462) GitHub publication reports a 504 create with no PR as github_rejected `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227458](https://github.com/openclaw/openclaw/issues/227458) [Bug]: Nix store optimisation makes provider models disappear from the picker with OPENCLAW_NIX_MODE=0 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227448](https://github.com/openclaw/openclaw/issues/227448) [Bug]: Automation trigger reports internal_error when payload.toolsAllow excludes exec `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#227445](https://github.com/openclaw/openclaw/issues/227445) [Feature]: iOS: Use Gateway transcription for multilingual chat dictation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227438](https://github.com/openclaw/openclaw/issues/227438) Scheduled dependency check fails on an unused Control UI chat send export `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#227428](https://github.com/openclaw/openclaw/issues/227428) Gateway RPC dispatch spans can disagree with diagnostic timestamps `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227431](https://github.com/openclaw/openclaw/issues/227431) test(update): cover the 'Git SHA requires a Git install' refusal for Gateway update.run and git-less installs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227413](https://github.com/openclaw/openclaw/issues/227413) Changed-test smoke assertion fails after the CI documentation moves `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227412](https://github.com/openclaw/openclaw/issues/227412) Discord voice (GPT-Live): replies queue behind one speaker's output instead of dropping when stale, until the 120 s backlog fails `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227407](https://github.com/openclaw/openclaw/issues/227407) [Bug]: A second config write cancels a deferred Gateway restart, but later writes still say a restart is coming `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227281](https://github.com/openclaw/openclaw/issues/227281) Compaction suites abort during Linux Bun CI setup `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227401](https://github.com/openclaw/openclaw/issues/227401) worker: reuse the repaired profile snapshot when retrying a failed initial allocation `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#227394](https://github.com/openclaw/openclaw/issues/227394) Reduce unused runtime loading in Memory CLI commands `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227395](https://github.com/openclaw/openclaw/issues/227395) [Bug]: OpenAI discovery lists `document` for GPT-6.3 Astra but the model registry rejects that input type `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#226939](https://github.com/openclaw/openclaw/issues/226939) [Bug]: Remote agent works after selecting its folder, but cannot be spawned from the same remote session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227126](https://github.com/openclaw/openclaw/issues/227126) [Bug]: cron.add and cron.update silently drop malformed triggers instead of rejecting the request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227192](https://github.com/openclaw/openclaw/issues/227192) [Bug]: `openclaw update --dry-run` on a source checkout still plans an in-place "fetch/rebase/build/doctor" update and omits the switch to a managed release `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227200](https://github.com/openclaw/openclaw/issues/227200) [Bug]: openclaw update --dry-run silently drops --sha when --channel stable or beta switches a Git install to a package `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227389](https://github.com/openclaw/openclaw/issues/227389) [Bug]: Worker rejects more than 256 tools before Tool Search compacts the model surface `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#227198](https://github.com/openclaw/openclaw/issues/227198) openclaw update refuses non-Nix installations when run inside a nix-shell / nix develop environment `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227189](https://github.com/openclaw/openclaw/issues/227189) [Bug]: Git wrapper retirement stops on non-directory PATH entries (ENOTDIR) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227196](https://github.com/openclaw/openclaw/issues/227196) sessions.diff compares clean non-main default branch against stale main/master instead of HEAD `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227382](https://github.com/openclaw/openclaw/issues/227382) [Bug]: voice-call GPT-Live consult failures are masked as "Agent consultation returned no spoken answer" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227033](https://github.com/openclaw/openclaw/issues/227033) [Bug]: Web UI /reset falls back to HHMM session-memory filenames with llmSlug enabled (Codex: Gateway request ended) `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#227362](https://github.com/openclaw/openclaw/issues/227362) [Feature]: Reduce obsolete UI protocol-recovery test preparation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227371](https://github.com/openclaw/openclaw/issues/227371) [Bug]: git clone and git pull are unusable until release-ci ref lifetime is decided `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227178](https://github.com/openclaw/openclaw/issues/227178) Signal link deduplication drops distinct destination URLs when query values or fragments end with / `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227054](https://github.com/openclaw/openclaw/issues/227054) sandbox explain silently inspects main when --agent is unrepresentable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227368](https://github.com/openclaw/openclaw/issues/227368) [Bug]: Release evidence seal depends on a diagnostic-only worker pilot `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227156](https://github.com/openclaw/openclaw/issues/227156) [Bug]: agents unbind fails with config size-drop rejection on binding-heavy configs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227206](https://github.com/openclaw/openclaw/issues/227206) usage.cost silently returns a 30-day report for unsupported range values instead of INVALID_REQUEST `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227355](https://github.com/openclaw/openclaw/issues/227355) [Bug]: Discord message search refusal names no channel to retry with `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227344](https://github.com/openclaw/openclaw/issues/227344) [Bug]: path validate accepts missing comparison values and path find returns partial results `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227343](https://github.com/openclaw/openclaw/issues/227343) [Bug]: Runs fail with 'Requested agent harness "codex" is not registered' for about a minute after an unrelated plugin is hot-replaced `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#227216](https://github.com/openclaw/openclaw/issues/227216) cron add --session main --best-effort-deliver silently drops requested delivery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227170](https://github.com/openclaw/openclaw/issues/227170) [Bug]: Mattermost peer directory only searches the first joined team `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227338](https://github.com/openclaw/openclaw/issues/227338) [Bug]: Matrix member-info gives three contradictory room errors, and channel-info ignores chatId `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227068](https://github.com/openclaw/openclaw/issues/227068) IRC status probe sends NickServ GHOST, IDENTIFY, and REGISTER and disconnects the live IRC monitor `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227265](https://github.com/openclaw/openclaw/issues/227265) [Bug]: Mistral loses prior thinking after tool calls and on follow-up turns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227316](https://github.com/openclaw/openclaw/issues/227316) [Bug]: Release child evidence check omits the Control UI worker pilot `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227322](https://github.com/openclaw/openclaw/issues/227322) [Feature]: Opt-in continuation when a length-limited main-agent reply only announces the next tool action `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227323](https://github.com/openclaw/openclaw/issues/227323) Measure repeated config-read processes in agent catalog UI tests `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#227314](https://github.com/openclaw/openclaw/issues/227314) [Bug]: channels remove --delete is rejected by the config size-drop guard on account-heavy configs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227312](https://github.com/openclaw/openclaw/issues/227312) [Bug]: iOS Search keeps a renamed automation and misses its replacement while the query stays unchanged `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227267](https://github.com/openclaw/openclaw/issues/227267) Reduce repeated table metadata in the generated PostgreSQL runtime catalogs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227309](https://github.com/openclaw/openclaw/issues/227309) [Feature]: Let macOS users switch an app-managed Gateway to npm without rebuilding the installation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227310](https://github.com/openclaw/openclaw/issues/227310) [Bug]: iOS `reminders.add` saves to the default list when an explicit list ID no longer exists `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227311](https://github.com/openclaw/openclaw/issues/227311) [Bug]: iOS `motion.activity` returns overlapping intervals for consecutive activity changes `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#227284](https://github.com/openclaw/openclaw/issues/227284) Provider-error UI test targets the retired model setup flow `bug` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬1
- [#227303](https://github.com/openclaw/openclaw/issues/227303) [Bug]: Cron list and run-history --query misses Greek names containing final sigma `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227294](https://github.com/openclaw/openclaw/issues/227294) Plugin seam: launch-time credential handles for exec (child-only env, no approval/audit exposure) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227300](https://github.com/openclaw/openclaw/issues/227300) [Feature]: Add an Explore plugins link on Settings → Plugins to jump to /plugins `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227285](https://github.com/openclaw/openclaw/issues/227285) memory-wiki: wiki get fails or returns wrong page for literal claim:-prefixed compiled claim IDs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227271](https://github.com/openclaw/openclaw/issues/227271) [Feature]: Update an existing WhatsApp group photo `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#227011](https://github.com/openclaw/openclaw/issues/227011) [Bug]: `openclaw mcp login` builds an HTTP callback on a TLS-only Gateway port `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227266](https://github.com/openclaw/openclaw/issues/227266) [Bug]: Cold storage retains payload rows in cold windows and skips idle current/legacy windows without surfacing skip reasons `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227274](https://github.com/openclaw/openclaw/issues/227274) [Feature]: Support MCP sign-in with a built-in client metadata URL when dynamic registration is unavailable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227234](https://github.com/openclaw/openclaw/issues/227234) Measure compact Control UI E2E worker concurrency `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#227257](https://github.com/openclaw/openclaw/issues/227257) [Bug]: automations tool runs returns 'Automation not found' for a live job while get succeeds and the CLI returns history (2026.12.12) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227260](https://github.com/openclaw/openclaw/issues/227260) update: owed service-definition is not settled when the trial's run finished before readiness `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#227246](https://github.com/openclaw/openclaw/issues/227246) [Bug]: Control UI sidebar: Pinned rows render as blank space until the Pinned group is collapsed and re-expanded `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#227249](https://github.com/openclaw/openclaw/issues/227249) claude-cli: loopback MCP tools/list sometimes never answers, Claude Code gives up after 30 s ("started without the OpenClaw MCP server (status pending)") `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#227239](https://github.com/openclaw/openclaw/issues/227239) `exec-policy show --agent` with an unrepresentable id reports main's terminal access `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227195](https://github.com/openclaw/openclaw/issues/227195) Retire completed developer measurements with historical proof `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227166](https://github.com/openclaw/openclaw/issues/227166) Reduce unnecessary setup in shutdown checks `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#227225](https://github.com/openclaw/openclaw/issues/227225) [voice-call] Option for realtime outbound calls to wait for the callee to speak first (re-raising #164980) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227220](https://github.com/openclaw/openclaw/issues/227220) Gmail ingest excerpt and CLI error line can end in a lone surrogate when the 300-unit cut splits an emoji `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226870](https://github.com/openclaw/openclaw/issues/226870) Recognize image input and reasoning for the two NemoChonk previews on vLLM `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227218](https://github.com/openclaw/openclaw/issues/227218) `infer --agent` with an unrepresentable id silently inspects `main` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227101](https://github.com/openclaw/openclaw/issues/227101) Regional QA gap checks fail when coverage is added `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227215](https://github.com/openclaw/openclaw/issues/227215) [Feature]: Channel catalog entry for bot2bot (external ClawHub plugin, messages between different people's agents) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#227006](https://github.com/openclaw/openclaw/issues/227006) Worktree templates leak in 'preparing' and cleanup stalls under I/O pressure `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227214](https://github.com/openclaw/openclaw/issues/227214) [Bug]: Windows Gateway stalls 300s and is SIGKILLed after system-agent runs: deleted openclaw-planner temp dir floods owned-directory-observation with rename events `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#227203](https://github.com/openclaw/openclaw/issues/227203) gateway status misreads systemd ExecStart paths containing \x20 or \s escaped spaces `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227211](https://github.com/openclaw/openclaw/issues/227211) Shared PR tooling: follow-ups to stale-install recovery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#227184](https://github.com/openclaw/openclaw/issues/227184) [Bug]: iMessage targeted wake fails before dispatch on implicit reply binding; only uncertainty notice arrives `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227185](https://github.com/openclaw/openclaw/issues/227185) status --usage silently reports main when --agent is unrepresentable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227162](https://github.com/openclaw/openclaw/issues/227162) Stopping a device-placed session doesn't cancel an inherited child placement that is still pending `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227160](https://github.com/openclaw/openclaw/issues/227160) [Bug]: openclaw acp ends the prompt at sessions_yield, so ACP clients never get the sub-agents' results `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227163](https://github.com/openclaw/openclaw/issues/227163) docs: session hosting still describes worker-local inference for device sessions `P3` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#226912](https://github.com/openclaw/openclaw/issues/226912) Reduce repeated SDK declaration builds in scheduled lint `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#227134](https://github.com/openclaw/openclaw/issues/227134) [Docs Bug]: Cron page says operator.write lets owners edit jobs; 2026.12.15 requires operator.admin `P2` `impact:ux-friction` 💬1
- [#227140](https://github.com/openclaw/openclaw/issues/227140) Reduce unused parent runtime setup in subprocess shutdown checks `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227143](https://github.com/openclaw/openclaw/issues/227143) [Docs Bug]: Google docs name gemini-4-carbon as default and gemini-omni as video model, but 2026.12.15 sets up gemini-4-argon and has no Omni video model `P2` `impact:ux-friction` `clawsweeper:bulk-filed` 💬1
- [#227142](https://github.com/openclaw/openclaw/issues/227142) [Docs Bug]: Cron docs say fresh isolated runs carry cross-session communication limits; 2026.12.15 drops them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227139](https://github.com/openclaw/openclaw/issues/227139) [Docs Bug]: Telnyx noise suppression docs tell stable users to set telnyx.noiseSuppression, which 2026.12.15 rejects `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#227144](https://github.com/openclaw/openclaw/issues/227144) [Docs Bug]: Uninstall docs say `openclaw uninstall --all` refuses while an old Linux service runs; 2026.12.15 does not check `P1` `impact:data-loss` `clawsweeper:bulk-filed` 💬1
- [#227138](https://github.com/openclaw/openclaw/issues/227138) [Docs Bug]: Knowledge docs say weekly consolidation is scheduled automatically; 2026.12.15 schedules nothing until an administrator turns it on `P2` `impact:ux-friction` 💬1
- [#227137](https://github.com/openclaw/openclaw/issues/227137) [Docs Bug]: Audit docs tell stable users to set logging.audit.profileChanges, which 2026.12.15 rejects `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227135](https://github.com/openclaw/openclaw/issues/227135) [Docs Bug]: Discord access docs tell stable users to set dmAllowRoles, which 2026.12.15 rejects `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227132](https://github.com/openclaw/openclaw/issues/227132) [Docs Bug]: web_fetch page says sandboxed agents get the same providers; 2026.12.15 excludes third-party fetch plugins `P3` `impact:ux-friction` 💬1
- [#227076](https://github.com/openclaw/openclaw/issues/227076) Exclude private transport test fixture from SDK declaration roots `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#227082](https://github.com/openclaw/openclaw/issues/227082) Worktree cleanup can be unavailable after the Gateway reports ready `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227079](https://github.com/openclaw/openclaw/issues/227079) update --dry-run --sha inspects the tracking branch instead of the requested commit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227116](https://github.com/openclaw/openclaw/issues/227116) [Docs Bug]: Model failover page documents three config keys that make a 2026.12.15 Gateway refuse to start `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227114](https://github.com/openclaw/openclaw/issues/227114) [Docs Bug]: Exec approvals docs tell users to set `allowAlways: false`, but 2026.12.15 drops the setting and still offers Always allow `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#227110](https://github.com/openclaw/openclaw/issues/227110) Doctor recover misses an agent's store when its agentDir sits under another agent's directory `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227098](https://github.com/openclaw/openclaw/issues/227098) web_fetch corrupts escaped backticks in Markdown text mode `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227094](https://github.com/openclaw/openclaw/issues/227094) [Docs Bug]: Memory provenance page says quarantine "is gone", but every published release still quarantines MEMORY.md and USER.md `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227050](https://github.com/openclaw/openclaw/issues/227050) [Bug]: Git channel updates and update status fail to resolve release tags when column.ui=always or column.tag=always is configured `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227088](https://github.com/openclaw/openclaw/issues/227088) [Bug]: llmman models are not bounded by the context llmman serves `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227072](https://github.com/openclaw/openclaw/issues/227072) [Bug]: Chat `/pair` reply names only the iOS app and never points a browser user to Pair this browser `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#227065](https://github.com/openclaw/openclaw/issues/227065) Add per-job stop policy for live model switches `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#227059](https://github.com/openclaw/openclaw/issues/227059) cron.update silently drops explicitly invalid payload fields (model, thinking, fallbacks, toolsAllow, cwd, input, allowUnsafeExternalContent) so the job keeps running with the old value `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226871](https://github.com/openclaw/openclaw/issues/226871) Hint background: true on long exec commands during pending auto-update restarts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#226859](https://github.com/openclaw/openclaw/issues/226859) Update treats managed releases as global packages when HOME or OPENCLAW_STATE_DIR is symlinked `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227040](https://github.com/openclaw/openclaw/issues/227040) Update restart deferrals keep starting new shell commands that get killed mid-run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#227005](https://github.com/openclaw/openclaw/issues/227005) [Bug]: macOS GUI: "Already updated" pill's close button is not vertically centered (CJK locale) `bug` `bug:behavior` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#227016](https://github.com/openclaw/openclaw/issues/227016) feat(memory-core): add approval-aware Dreaming promotion drafts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#226999](https://github.com/openclaw/openclaw/issues/226999) Skills lint and status hide references that cannot be stat'ed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#227009](https://github.com/openclaw/openclaw/issues/227009) Run plugin CLI backends on a paired node (generalize claude-cli node placement) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#226992](https://github.com/openclaw/openclaw/issues/226992) [Bug]: DeepSeek live model discovery ignores models.providers.deepseek.baseUrl `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#226986](https://github.com/openclaw/openclaw/issues/226986) [Bug]: Gateway disconnects mid-upload when a large WebSocket frame delays the pong `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226987](https://github.com/openclaw/openclaw/issues/226987) Let scheduled automatic updates wait across a quiet window (update.auto.window) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#226878](https://github.com/openclaw/openclaw/issues/226878) irc: registration hangs until connect timeout when server returns 437 ERR_UNAVAILRESOURCE for the nickname `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226920](https://github.com/openclaw/openclaw/issues/226920) Allow published session previews to play a plugin-provided video `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#226966](https://github.com/openclaw/openclaw/issues/226966) [Bug]: Google video model passthrough contract fails in CI `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#226846](https://github.com/openclaw/openclaw/issues/226846) fix(update): JSON dry-run omits database schema and config refusals from failures `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226928](https://github.com/openclaw/openclaw/issues/226928) Session-memory sidecar check times out in the Bun hooks shard `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#226931](https://github.com/openclaw/openclaw/issues/226931) [Bug]: Tencent TokenPlan has two endpoints (personal lkeap vs enterprise tokenhub) — bundled plugin hardcodes only the personal one, and the documented baseUrl override doesn't apply to the plugin-registered provider `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226915](https://github.com/openclaw/openclaw/issues/226915) Cron one-shot regression can check history before the stopped run is recorded `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226907](https://github.com/openclaw/openclaw/issues/226907) [Bug]: sessions_spawn wedges with PreparedModelCatalogConfigReplacedError hours after a clean start (2026.12.7 + 2026.12.8) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:auth-provider` 💬1
- [#226905](https://github.com/openclaw/openclaw/issues/226905) Scheduled dependency check rejects the unused InterruptibleToolCall export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226681](https://github.com/openclaw/openclaw/issues/226681) [Bug]: Ctrl-C during a local `openclaw update --tag` arms the update for the next Gateway start instead of cancelling it, then records it as succeeded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226899](https://github.com/openclaw/openclaw/issues/226899) [Bug]: Agent saves three requested lines as one line and then confirms the file as correct `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#226890](https://github.com/openclaw/openclaw/issues/226890) [Bug]: Models connection check probes an audio-only OpenAI API-key profile with a chat model and reports it failed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#226863](https://github.com/openclaw/openclaw/issues/226863) [Bug]: sessions_send(mode="steer") falls back to queued for a running Crabbox worker-turn session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#226824](https://github.com/openclaw/openclaw/issues/226824) improve(ci): avoid remote-admission cleanup timeouts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#226862](https://github.com/openclaw/openclaw/issues/226862) [Bug]: Worker-to-peer sessions_send fails without a Gateway request scope or instance binding `P2` `impact:message-loss` 💬1
- [#226739](https://github.com/openclaw/openclaw/issues/226739) Source performance reports fail on incompatible CLI baselines `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226843](https://github.com/openclaw/openclaw/issues/226843) ui: usage chart provider slot lookup resolves Object.prototype keys to undefined colors `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226838](https://github.com/openclaw/openclaw/issues/226838) [Bug]: compactModelName throws SyntaxError when maker or model namespace matches an Object.prototype key `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226833](https://github.com/openclaw/openclaw/issues/226833) Switch to Knowledge refuses extra folders, exclusions, and history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226827](https://github.com/openclaw/openclaw/issues/226827) fix(ui): toggling Replace existing files on Import memory silently re-selects excluded collections `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226819](https://github.com/openclaw/openclaw/issues/226819) [Docs Bug]: acpx plugin reference page omits all config keys `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226765](https://github.com/openclaw/openclaw/issues/226765) Avoid wall-clock backoff waits in context-ring CI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#226817](https://github.com/openclaw/openclaw/issues/226817) [Docs Bug]: transcripts tool parameters undocumented on CLI reference page `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226816](https://github.com/openclaw/openclaw/issues/226816) [Docs Bug]: models.authStatus and models.authLogout missing from operator methods reference `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226794](https://github.com/openclaw/openclaw/issues/226794) [Bug]: Usage selects older archive when modification times tie `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#226787](https://github.com/openclaw/openclaw/issues/226787) [Bug]: safeJsonStringify returns undefined for undefined and symbol inputs despite its string or null type `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226784](https://github.com/openclaw/openclaw/issues/226784) [Bug]: Config command formatter drops an empty string value when rebuilding a set command `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226707](https://github.com/openclaw/openclaw/issues/226707) [Feature]: Offer an opt-in AEON AI Gateway preset in model onboarding `enhancement` `P3` `impact:ux-friction` 💬1
- [#226785](https://github.com/openclaw/openclaw/issues/226785) [Bug]: Negative cron staggerMs is treated as zero as a number but as unset as a string `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226783](https://github.com/openclaw/openclaw/issues/226783) [Bug]: Tiered pricing applies the long-context tier to prompts below the first tier range `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226767](https://github.com/openclaw/openclaw/issues/226767) [Bug]: A local turn claim whose run is gone blocks every later message to that session with ActiveTurnClaimError `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226789](https://github.com/openclaw/openclaw/issues/226789) [Bug]: normalizeGitHubLogin accepts logins with consecutive hyphens 💬1
- [#226769](https://github.com/openclaw/openclaw/issues/226769) [Bug]: Two nodes started from one copied state directory keep knocking each other into "device metadata change pending approval" `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:linked-pr-open` 💬1
- [#226788](https://github.com/openclaw/openclaw/issues/226788) [Bug]: resolvePollMaxSelections returns 2 for a poll with fewer than two options 💬1
- [#226595](https://github.com/openclaw/openclaw/issues/226595) Telegram can lose a message when the Gateway restarts during reply preparation `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226775](https://github.com/openclaw/openclaw/issues/226775) [Bug]: Telegram owner’s cross-chat automation edit gets caller scope after a reply watchdog timeout; fresh DM succeeds `P2` `clawsweeper:needs-live-repro` `impact:security` `issue-rating: 🐚 platinum hermit` 💬1
- [#226776](https://github.com/openclaw/openclaw/issues/226776) [Bug]: Cover letter contains duties and results I never mentioned, after I asked not to make up experience `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#226777](https://github.com/openclaw/openclaw/issues/226777) [Bug]: Agent replies TOTAL=0 without counting and does not say that the required csv_parse tool is missing `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬1
- [#226760](https://github.com/openclaw/openclaw/issues/226760) approvals review surfaces hide the argPattern that scopes an allowlist entry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#226755](https://github.com/openclaw/openclaw/issues/226755) [Docs Bug]: Gateway protocol event catalog omits seven emitted events `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226687](https://github.com/openclaw/openclaw/issues/226687) Malformed Control UI Gateway settings hide valid page preferences `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬1
- [#226746](https://github.com/openclaw/openclaw/issues/226746) [Docs Bug]: agentsapi page omits the hosted network policy (openai_host.network) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226752](https://github.com/openclaw/openclaw/issues/226752) [Bug]: Memory Wiki shows parser errors for incomplete search lookups `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226677](https://github.com/openclaw/openclaw/issues/226677) [Bug]: Linux service updater can abort without rollback or hang on health check drop `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226750](https://github.com/openclaw/openclaw/issues/226750) [Bug]: First-run agent sends `onboard recommendations acknowledge` to the `openclaw` tool, nothing is recorded, and the agent tells the user the choice was recorded `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226753](https://github.com/openclaw/openclaw/issues/226753) [Docs Bug]: DNS CLI reference omits environment domain fallback and config persistence `clawsweeper:intake:docs` 💬1
- [#226733](https://github.com/openclaw/openclaw/issues/226733) security audit misses the Podman init-path bind conflict when the backend id uses mixed case `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#226698](https://github.com/openclaw/openclaw/issues/226698) SDK declaration relocation cache unexpectedly misses in main CI `bug` `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#226579](https://github.com/openclaw/openclaw/issues/226579) update: package staging fails or writes outside staging when user npmrc sets pack-destination, dry-run, or package-lock-only `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226683](https://github.com/openclaw/openclaw/issues/226683) Intermittent role dialog timeout from session tool grants `bug` `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#226692](https://github.com/openclaw/openclaw/issues/226692) [Docs Bug]: Browser config page presents the retired ssrfPolicy.allowPrivateNetwork key as a supported alias `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226684](https://github.com/openclaw/openclaw/issues/226684) [Bug]: Worker workspace inventory errors replace non-UTF-8 stderr bytes with U+FFFD, hiding the failing path `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226672](https://github.com/openclaw/openclaw/issues/226672) CI: Reduce 30+ minute PR feedback time for real-Gateway UI tests and Apple protocol checks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#226668](https://github.com/openclaw/openclaw/issues/226668) [Bug]: Production dead-code check flags the Control UI settings writer `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬1
- [#226670](https://github.com/openclaw/openclaw/issues/226670) docs: add a PC Place hosting guide `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#226667](https://github.com/openclaw/openclaw/issues/226667) Keep tool calls paired with their results when forking from an assistant reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226664](https://github.com/openclaw/openclaw/issues/226664) [Feature]: Reduce new input tokens after prompt cache reuse in multi-worker sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#226661](https://github.com/openclaw/openclaw/issues/226661) [Feature]: Android chat needs Save and Share actions for assistant-sent videos, files and images `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#226655](https://github.com/openclaw/openclaw/issues/226655) [Bug]: Control UI personal instructions drops completed save receipt when switching agents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226648](https://github.com/openclaw/openclaw/issues/226648) Database observation exports fail the dependency check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226633](https://github.com/openclaw/openclaw/issues/226633) [Feature]: Support configurable avatars for A2A peers in Control UI `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226628](https://github.com/openclaw/openclaw/issues/226628) [Bug]: Telegram drops group replies to the bot when preceded by an ordinary message within the debounce window `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226632](https://github.com/openclaw/openclaw/issues/226632) Intermittent initial transcript row timeout in chat-view test `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#226623](https://github.com/openclaw/openclaw/issues/226623) [Feature]: Let the default agent differ from the system agent under explicit ownership `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226582](https://github.com/openclaw/openclaw/issues/226582) Guest sharing refresh exceeds its retained-partition read budget `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#226608](https://github.com/openclaw/openclaw/issues/226608) [Bug]: Tlon replies are reported as posted to another thread, so they are missing from the chat history `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226575](https://github.com/openclaw/openclaw/issues/226575) Codex lifecycle test client omits its close-state method `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#226576](https://github.com/openclaw/openclaw/issues/226576) Skill Workshop: reject a draft with a reason and keep it, instead of deleting it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1

#### 🔒 Closed Issues
- [#203442](https://github.com/openclaw/openclaw/issues/203442) [Bug]: Update activation Doctor fails with "Plugin deepseek Doctor source must be prepared before loading" (2026.11.4 -> 2026.11.10-beta.1)
- [#159094](https://github.com/openclaw/openclaw/issues/159094) [Bug]: 2026.9.6 Gateway owns state-lifecycle lease but internal workers report another OpenClaw process owns state-lifecycle
- [#207674](https://github.com/openclaw/openclaw/issues/207674) [Bug]: Windows update and Doctor cannot refresh Gateway task after Scheduler access denial
- [#195456](https://github.com/openclaw/openclaw/issues/195456) [Bug]: Android composer chip shows the raw model id when the catalog is cleared
- [#195574](https://github.com/openclaw/openclaw/issues/195574) Control UI 2026.11.1: finding older conversations is high-friction — sidebar paginates history behind an easy-to-miss Load More with no date navigation or total count
- [#195362](https://github.com/openclaw/openclaw/issues/195362) Update failure: candidate-state-snapshot (2026.10.7)
- [#226640](https://github.com/openclaw/openclaw/issues/226640) Dependency check fails on internal exports used only by tests
- [#195281](https://github.com/openclaw/openclaw/issues/195281) Update failure: package-update (2026.10.10)
- [#195188](https://github.com/openclaw/openclaw/issues/195188) [Feature]: Opt-in proactive quota-aware rotation between authorized subscription profiles
- [#195133](https://github.com/openclaw/openclaw/issues/195133) Profile-free native Codex login does not supply its auth mode to model resolution
- [#191766](https://github.com/openclaw/openclaw/issues/191766) [Bug]: Version 10.9 cannot install QQBot
- [#182315](https://github.com/openclaw/openclaw/issues/182315) [Feature]: Support Google Gemini Omni Flash for video_generate (Veo 3.1 Preview retired)
- [#195797](https://github.com/openclaw/openclaw/issues/195797) Android: ChatController.switchSessionBranch leaves sessionBranchSwitching stuck when reconciliation preflight is cancelled
- [#195794](https://github.com/openclaw/openclaw/issues/195794) fix(macos): stopped gateway discovery can still update status and gateways
- [#195785](https://github.com/openclaw/openclaw/issues/195785) CI: Node npm preflight exits before candidate-lineage validation
- [#195771](https://github.com/openclaw/openclaw/issues/195771) Android: TalkModeManager starts native speech playback even when initial audio focus request is denied
- [#195766](https://github.com/openclaw/openclaw/issues/195766) macOS: wide-area gateway discovery overruns its time budget
- [#195765](https://github.com/openclaw/openclaw/issues/195765) macOS: malformed system.notify and canvas.navigate params return UNAVAILABLE instead of INVALID_REQUEST
- [#195758](https://github.com/openclaw/openclaw/issues/195758) Android: Threads search does not retry offline query on reconnect when recent session roster is unchanged
- [#195746](https://github.com/openclaw/openclaw/issues/195746) Gmail: a failed watch start waits a full renewal interval (12 h) before retrying
- [#195742](https://github.com/openclaw/openclaw/issues/195742) Signal: quoted replies fail on signal-cli's real quote-author error, and rate-limit details are dropped
- [#195741](https://github.com/openclaw/openclaw/issues/195741) Android: MicCaptureManager.start clears TTS pause stopRequested on reconnect while speech playback is active
- [#195716](https://github.com/openclaw/openclaw/issues/195716) Docs: link checker repeatedly copies unchanged source mappings
- [#195710](https://github.com/openclaw/openclaw/issues/195710) Docs: session-hosting docs say the final reply waits for reconciliation, but it is delivered first
- [#195709](https://github.com/openclaw/openclaw/issues/195709) Google Meet: a meeting that isn't found suggests signing in again
- [#195650](https://github.com/openclaw/openclaw/issues/195650) [Bug]: Queued follow-up turns deliver verbose=full tool output to WhatsApp in message-tool-only mode, while direct turns in the same session don't
- [#195647](https://github.com/openclaw/openclaw/issues/195647) Android: Automations settings screen retains previous gateway's open job detail and unsent draft across gateway switch
- [#195637](https://github.com/openclaw/openclaw/issues/195637) Android: TalkModeManager speaks previous assistant turn from history after an aborted or failed run
- [#195632](https://github.com/openclaw/openclaw/issues/195632) Android: open health log detail sheet stays mounted across gateway switches
- [#195605](https://github.com/openclaw/openclaw/issues/195605) [Bug]: Skill dedupe reports "already served whole" after the skill result was truncated by a reducer
- [#195604](https://github.com/openclaw/openclaw/issues/195604) [Bug]: tokenjuice compacts file and skill reads made inside Code Mode exec, despite "exact file-content reads stay raw"
- [#195586](https://github.com/openclaw/openclaw/issues/195586) Coverage proposal: macOS Parallels readiness before state reset
- [#195566](https://github.com/openclaw/openclaw/issues/195566) Docs: node exec runs in /bin/sh or cmd.exe, not SHELL, and the docs do not say so
- [#195561](https://github.com/openclaw/openclaw/issues/195561) xAI: reloading xAI waits for every running turn
- [#195552](https://github.com/openclaw/openclaw/issues/195552) Signal: surface read receipts to the agent as next-turn context
- [#195547](https://github.com/openclaw/openclaw/issues/195547) Signal: let the agent edit its earlier messages in place
- [#195541](https://github.com/openclaw/openclaw/issues/195541) Apple apps: stopping gateway discovery shows Searching and repopulates the list
- [#195527](https://github.com/openclaw/openclaw/issues/195527) Agents: native-owned harness models always get the 200k default context window
- [#195526](https://github.com/openclaw/openclaw/issues/195526) Muse: Muse sessions are sized at 200k instead of the native 1M window
- [#195511](https://github.com/openclaw/openclaw/issues/195511) [Docs Bug]: Spawned child session key is unclear
- [#195491](https://github.com/openclaw/openclaw/issues/195491) [Bug]: infer model run (local transport) republishes workspace plugins on every call; slow and times out (2026.11.1, macOS)
- [#195401](https://github.com/openclaw/openclaw/issues/195401) [Bug]: `browser open` fails with "Session not found: openclaw-child-N" when a page's iframe or worker detaches during navigation (extension relay)
- [#195394](https://github.com/openclaw/openclaw/issues/195394) [Feature]: Signal link previews from caller-supplied per-message metadata
- [#195349](https://github.com/openclaw/openclaw/issues/195349) [Bug]: Apple Watch Talk to Claw has no English dictation; keyboard space key shows "espacio" with English selected
- [#195324](https://github.com/openclaw/openclaw/issues/195324) Proposal: report outbound delivery and read receipts (Signal receiptMessage is currently dropped)
- [#195318](https://github.com/openclaw/openclaw/issues/195318) [2026.9.8] Preserved legacy Codex ownership mismatch keeps readiness pending; repair record stranded at completionCache after service restoration
- [#195300](https://github.com/openclaw/openclaw/issues/195300) Native-owned harness models always get the 200k default context window
- [#195289](https://github.com/openclaw/openclaw/issues/195289) [Bug]: Italian companion agent drafts messages after explicit intent clarification (Ollama qwen2.5:7b)
- [#195263](https://github.com/openclaw/openclaw/issues/195263) Signal: an edited message runs a second agent turn instead of being treated as an edit
- [#195209](https://github.com/openclaw/openclaw/issues/195209) upload rejects files in subdirectories of media/inbound
- [#195144](https://github.com/openclaw/openclaw/issues/195144) [Feature]: Standard Compute provider docs page (OpenAI-compatible gateway)
- [#195125](https://github.com/openclaw/openclaw/issues/195125) Stream final assistant text for model-only (modelRun: true) agent turns to session subscribers
- [#195113](https://github.com/openclaw/openclaw/issues/195113) [Feature]: Beam support for Grok Bot conversations
- [#193770](https://github.com/openclaw/openclaw/issues/193770) [Bug]: Missing account pin blocks model recovery
- [#201467](https://github.com/openclaw/openclaw/issues/201467) Update failure: snapshot-space-preflight (2026.10.4)
- [#226036](https://github.com/openclaw/openclaw/issues/226036) macOS: "Gateway update needs help" (host-owned-install) on app-managed Gateway
- [#190989](https://github.com/openclaw/openclaw/issues/190989) [Bug]: LSP runtime caches a rejected disposal promise and reports successful cleanup after process extinction cannot be confirmed
- [#227146](https://github.com/openclaw/openclaw/issues/227146) [Docs Bug]: Requesty docs name requesty-free as default and requesty-oauth as sign-in, but 2026.12.15 has no requesty-oauth choice and defaults to claude-sonnet-5-5
- [#227133](https://github.com/openclaw/openclaw/issues/227133) [Docs Bug]: Docs tell stable users to set agents.entries.<id>.publicCard, which 2026.12.15 rejects
- [#227024](https://github.com/openclaw/openclaw/issues/227024) [Docs Bug]: Dreaming removal notice names no release, so users of current releases read that Dreaming no longer runs
- [#222622](https://github.com/openclaw/openclaw/issues/222622) Agent exec isolation is skipped entirely when the state filesystem has no block device (ZFS): missing IO ceiling also drops CPU weight and memory.high
- [#219166](https://github.com/openclaw/openclaw/issues/219166) Repeated read-only session context snapshots reread ~169k navigation rows for an unchanged long session
- [#163760](https://github.com/openclaw/openclaw/issues/163760) [Bug]: ACP-bound source conversations enter native restart recovery before an ACP-aware admission boundary
- [#225739](https://github.com/openclaw/openclaw/issues/225739) Design: keep yielded commands alive across Gateway restarts (Phase 2 of #214626)
- [#198001](https://github.com/openclaw/openclaw/issues/198001) [Bug]: Gemini 4 Hydrogen: xhigh thinking is refused or quietly sent as HIGH
- [#223637](https://github.com/openclaw/openclaw/issues/223637) [Bug]: ACPX lists only Mistral Large 4 on a cold Vibe start until manual refresh
- [#226988](https://github.com/openclaw/openclaw/issues/226988) [Bug]: macOS ignores gateway.remote.password exec SecretRef — node connects but dashboard operator authentication fails
- [#222387](https://github.com/openclaw/openclaw/issues/222387) [Bug]: Compaction checkpoint request leaves assistant delivery mirrors between toolCall and toolResult, breaking strict OpenAI-compatible providers (DeepSeek)
- [#224315](https://github.com/openclaw/openclaw/issues/224315) [Bug]: macOS push overflow logs cannot distinguish replaceable updates from missed state transitions
- [#227025](https://github.com/openclaw/openclaw/issues/227025) Linux AppImage embeds invalid update information (`linuxdeploy-plugin-appimage`), causing appimaged "OpenClaw is not a proper AppImage" notification on every launch
- [#225111](https://github.com/openclaw/openclaw/issues/225111) Update failure: snapshot-space-preflight (2026.11.3)
- [#227287](https://github.com/openclaw/openclaw/issues/227287) Update failure: snapshot-space-preflight (2026.11.3)
- [#227317](https://github.com/openclaw/openclaw/issues/227317) Dependencies check fails on the Control UI worker benchmark
- [#227302](https://github.com/openclaw/openclaw/issues/227302) [Bug]: backup git create reports error after a successful commit when post-commit git reset exceeds the hard-coded 120s timeout (2026.12.12)
- [#227113](https://github.com/openclaw/openclaw/issues/227113) [Bug]: Gateway agent turn keeps an expired session when its last run ended killed, failed or timeout
- [#224954](https://github.com/openclaw/openclaw/issues/224954) openclaw update rolls back: activation-phase doctor throws PluginSetupPreparationRequiredError ("Doctor source must be prepared before loading") for a managed non-bundled plugin
- [#222000](https://github.com/openclaw/openclaw/issues/222000) [Bug]: /tools/invoke returns 500 PluginInstanceUnavailableError for a while after a plain Gateway start
- [#227130](https://github.com/openclaw/openclaw/issues/227130) [Docs Bug]: Workboard CLI says enabling applies to a running Gateway; 2026.12.15 saves it for the next start
- [#227069](https://github.com/openclaw/openclaw/issues/227069) Reduce repeated text in native locale files
- [#226803](https://github.com/openclaw/openclaw/issues/226803) Update failure: unexpected-error (2026.9.3)
- [#191335](https://github.com/openclaw/openclaw/issues/191335) [Bug]: remote iMessage voice notes never transcribed — imsg literal "unknown" mime defeats media sniffing; plugin ignores imsg converted_path/convert_attachments
- [#226796](https://github.com/openclaw/openclaw/issues/226796) Scheduled dependency check flags unused test routing exports
- [#223318](https://github.com/openclaw/openclaw/issues/223318) Worktree GC test can check the pack link count before physical cleanup finishes
- [#227380](https://github.com/openclaw/openclaw/issues/227380) [Bug]: openclaw update to 2026.12.14 fails at candidate-doctor: "shared state database inspection was interrupted" (healthy DB)
- [#225987](https://github.com/openclaw/openclaw/issues/225987) [Bug]: Detached and cross-agent automations drop restrictive cross-session communication limits
- [#227610](https://github.com/openclaw/openclaw/issues/227610) Scheduled full release validation stops at the frozen mock preflight
- [#227426](https://github.com/openclaw/openclaw/issues/227426) [Bug]: health and channels status wait for a Gateway that isn't starting while a local agent runs
- [#227492](https://github.com/openclaw/openclaw/issues/227492) Refused-call replay coverage flakes in scheduled CI
- [#226041](https://github.com/openclaw/openclaw/issues/226041) Matrix: an undecryptable DM event blocks the whole room's ingress lane indefinitely (no cap on 'waiting for decryption')
- [#227438](https://github.com/openclaw/openclaw/issues/227438) Scheduled dependency check fails on an unused Control UI chat send export
- [#227281](https://github.com/openclaw/openclaw/issues/227281) Compaction suites abort during Linux Bun CI setup
- [#225458](https://github.com/openclaw/openclaw/issues/225458) improve(ci): bound inventory snapshot serialization memory
- [#227394](https://github.com/openclaw/openclaw/issues/227394) Reduce unused runtime loading in Memory CLI commands
- [#226939](https://github.com/openclaw/openclaw/issues/226939) [Bug]: Remote agent works after selecting its folder, but cannot be spawned from the same remote session
- [#221500](https://github.com/openclaw/openclaw/issues/221500) Cron delivery inserts the job label inside reports starting with literal double brackets
- [#227126](https://github.com/openclaw/openclaw/issues/227126) [Bug]: cron.add and cron.update silently drop malformed triggers instead of rejecting the request
- [#227192](https://github.com/openclaw/openclaw/issues/227192) [Bug]: `openclaw update --dry-run` on a source checkout still plans an in-place "fetch/rebase/build/doctor" update and omits the switch to a managed release
- [#227200](https://github.com/openclaw/openclaw/issues/227200) [Bug]: openclaw update --dry-run silently drops --sha when --channel stable or beta switches a Git install to a package
- [#227198](https://github.com/openclaw/openclaw/issues/227198) openclaw update refuses non-Nix installations when run inside a nix-shell / nix develop environment
- [#227189](https://github.com/openclaw/openclaw/issues/227189) [Bug]: Git wrapper retirement stops on non-directory PATH entries (ENOTDIR)
- [#227196](https://github.com/openclaw/openclaw/issues/227196) sessions.diff compares clean non-main default branch against stale main/master instead of HEAD
- [#227033](https://github.com/openclaw/openclaw/issues/227033) [Bug]: Web UI /reset falls back to HHMM session-memory filenames with llmSlug enabled (Codex: Gateway request ended)
- [#226120](https://github.com/openclaw/openclaw/issues/226120) Disabled Microsoft Teams account with an unresolved SecretRef crashes conversations.list and channels capabilities
- [#227362](https://github.com/openclaw/openclaw/issues/227362) [Feature]: Reduce obsolete UI protocol-recovery test preparation
- [#227178](https://github.com/openclaw/openclaw/issues/227178) Signal link deduplication drops distinct destination URLs when query values or fragments end with /
- [#226390](https://github.com/openclaw/openclaw/issues/226390) Inbound media downloads have no whole-download deadline: a trickling host holds the transfer open forever
- [#227054](https://github.com/openclaw/openclaw/issues/227054) sandbox explain silently inspects main when --agent is unrepresentable
- [#218500](https://github.com/openclaw/openclaw/issues/218500) cron: "Session ancestry changed before cron registry cleanup" logs as "Cron maintenance failed" instead of deferred
- [#227368](https://github.com/openclaw/openclaw/issues/227368) [Bug]: Release evidence seal depends on a diagnostic-only worker pilot
- [#225818](https://github.com/openclaw/openclaw/issues/225818) [Bug]: Android app Terminal drops all typed letters/digits; only Enter reaches the PTY
- [#227156](https://github.com/openclaw/openclaw/issues/227156) [Bug]: agents unbind fails with config size-drop rejection on binding-heavy configs
- [#227206](https://github.com/openclaw/openclaw/issues/227206) usage.cost silently returns a 30-day report for unsupported range values instead of INVALID_REQUEST
- [#224275](https://github.com/openclaw/openclaw/issues/224275) Stopping a reply can reset the main chat and interrupt queued messages
- [#227216](https://github.com/openclaw/openclaw/issues/227216) cron add --session main --best-effort-deliver silently drops requested delivery
- [#227170](https://github.com/openclaw/openclaw/issues/227170) [Bug]: Mattermost peer directory only searches the first joined team
- [#227068](https://github.com/openclaw/openclaw/issues/227068) IRC status probe sends NickServ GHOST, IDENTIFY, and REGISTER and disconnects the live IRC monitor
- [#221794](https://github.com/openclaw/openclaw/issues/221794) Cron: clearing delivery recipient with --clear-to leaves stale threadId behind
- [#227265](https://github.com/openclaw/openclaw/issues/227265) [Bug]: Mistral loses prior thinking after tool calls and on follow-up turns
- [#227316](https://github.com/openclaw/openclaw/issues/227316) [Bug]: Release child evidence check omits the Control UI worker pilot
- [#227323](https://github.com/openclaw/openclaw/issues/227323) Measure repeated config-read processes in agent catalog UI tests
- [#227267](https://github.com/openclaw/openclaw/issues/227267) Reduce repeated table metadata in the generated PostgreSQL runtime catalogs
- [#227284](https://github.com/openclaw/openclaw/issues/227284) Provider-error UI test targets the retired model setup flow
- [#220429](https://github.com/openclaw/openclaw/issues/220429) [Bug]: `gateway stop` fails with raw `kill ESRCH` when the stalled startup process exits naturally during the stop sequence
- [#227234](https://github.com/openclaw/openclaw/issues/227234) Measure compact Control UI E2E worker concurrency
- [#227195](https://github.com/openclaw/openclaw/issues/227195) Retire completed developer measurements with historical proof
- [#226870](https://github.com/openclaw/openclaw/issues/226870) Recognize image input and reasoning for the two NemoChonk previews on vLLM
- [#227101](https://github.com/openclaw/openclaw/issues/227101) Regional QA gap checks fail when coverage is added
- [#226912](https://github.com/openclaw/openclaw/issues/226912) Reduce repeated SDK declaration builds in scheduled lint
- [#227134](https://github.com/openclaw/openclaw/issues/227134) [Docs Bug]: Cron page says operator.write lets owners edit jobs; 2026.12.15 requires operator.admin
- [#227140](https://github.com/openclaw/openclaw/issues/227140) Reduce unused parent runtime setup in subprocess shutdown checks
- [#227143](https://github.com/openclaw/openclaw/issues/227143) [Docs Bug]: Google docs name gemini-4-carbon as default and gemini-omni as video model, but 2026.12.15 sets up gemini-4-argon and has no Omni video model
- [#227139](https://github.com/openclaw/openclaw/issues/227139) [Docs Bug]: Telnyx noise suppression docs tell stable users to set telnyx.noiseSuppression, which 2026.12.15 rejects
- [#227144](https://github.com/openclaw/openclaw/issues/227144) [Docs Bug]: Uninstall docs say `openclaw uninstall --all` refuses while an old Linux service runs; 2026.12.15 does not check
- [#227138](https://github.com/openclaw/openclaw/issues/227138) [Docs Bug]: Knowledge docs say weekly consolidation is scheduled automatically; 2026.12.15 schedules nothing until an administrator turns it on
- [#227132](https://github.com/openclaw/openclaw/issues/227132) [Docs Bug]: web_fetch page says sandboxed agents get the same providers; 2026.12.15 excludes third-party fetch plugins
- [#227082](https://github.com/openclaw/openclaw/issues/227082) Worktree cleanup can be unavailable after the Gateway reports ready
- [#227079](https://github.com/openclaw/openclaw/issues/227079) update --dry-run --sha inspects the tracking branch instead of the requested commit
- [#227050](https://github.com/openclaw/openclaw/issues/227050) [Bug]: Git channel updates and update status fail to resolve release tags when column.ui=always or column.tag=always is configured
- [#226871](https://github.com/openclaw/openclaw/issues/226871) Hint background: true on long exec commands during pending auto-update restarts
- [#226859](https://github.com/openclaw/openclaw/issues/226859) Update treats managed releases as global packages when HOME or OPENCLAW_STATE_DIR is symlinked
- [#226098](https://github.com/openclaw/openclaw/issues/226098) Forking a session drops its cross-session communication restrictions
- [#221559](https://github.com/openclaw/openclaw/issues/221559) view_image ignores fallback image limits when a model override is supplied
- [#226131](https://github.com/openclaw/openclaw/issues/226131) Signal SSE stream drops valid events when coalesced chunks exceed 1 MiB
- [#226162](https://github.com/openclaw/openclaw/issues/226162) Disabled IRC accounts still connect and send outbound messages
- [#226878](https://github.com/openclaw/openclaw/issues/226878) irc: registration hangs until connect timeout when server returns 437 ERR_UNAVAILRESOURCE for the nickname
- [#226920](https://github.com/openclaw/openclaw/issues/226920) Allow published session previews to play a plugin-provided video
- [#226966](https://github.com/openclaw/openclaw/issues/226966) [Bug]: Google video model passthrough contract fails in CI
- [#226846](https://github.com/openclaw/openclaw/issues/226846) fix(update): JSON dry-run omits database schema and config refusals from failures
- [#226928](https://github.com/openclaw/openclaw/issues/226928) Session-memory sidecar check times out in the Bun hooks shard
- [#226552](https://github.com/openclaw/openclaw/issues/226552) [Bug]: Mid-turn context-engine assembly omits contextEnginePluginId, denying configured plugin LLM model overrides
- [#226915](https://github.com/openclaw/openclaw/issues/226915) Cron one-shot regression can check history before the stopped run is recorded
- [#226905](https://github.com/openclaw/openclaw/issues/226905) Scheduled dependency check rejects the unused InterruptibleToolCall export
- [#226681](https://github.com/openclaw/openclaw/issues/226681) [Bug]: Ctrl-C during a local `openclaw update --tag` arms the update for the next Gateway start instead of cancelling it, then records it as succeeded
- [#222043](https://github.com/openclaw/openclaw/issues/222043) [Bug]: Git pruning during project session startup can leave an unregistered worktree
- [#226862](https://github.com/openclaw/openclaw/issues/226862) [Bug]: Worker-to-peer sessions_send fails without a Gateway request scope or instance binding
- [#226739](https://github.com/openclaw/openclaw/issues/226739) Source performance reports fail on incompatible CLI baselines
- [#211515](https://github.com/openclaw/openclaw/issues/211515) [Feature]: Use Gemini's speech-to-text models for voice notes and live transcription
- [#221497](https://github.com/openclaw/openclaw/issues/221497) view_image ignores provider-wide timeout when an exact model entry comes first
- [#225535](https://github.com/openclaw/openclaw/issues/225535) Gateway restart during final reply delivery replays turn and sends duplicate answer
- [#212697](https://github.com/openclaw/openclaw/issues/212697) [Bug]: Session writes reserve the SQLite writer before the gateway grants initial write authorization
- [#221460](https://github.com/openclaw/openclaw/issues/221460) Control UI session previews omit fallback titles shown by sessions.list
- [#210869](https://github.com/openclaw/openclaw/issues/210869) Simplify repeated locale observation in Control UI formatting
- [#226144](https://github.com/openclaw/openclaw/issues/226144) cron.update accepts invalid command argv and silently keeps running the previous command
- [#226794](https://github.com/openclaw/openclaw/issues/226794) [Bug]: Usage selects older archive when modification times tie
- [#226789](https://github.com/openclaw/openclaw/issues/226789) [Bug]: normalizeGitHubLogin accepts logins with consecutive hyphens
- [#226788](https://github.com/openclaw/openclaw/issues/226788) [Bug]: resolvePollMaxSelections returns 2 for a poll with fewer than two options
- [#226595](https://github.com/openclaw/openclaw/issues/226595) Telegram can lose a message when the Gateway restarts during reply preparation
- [#226677](https://github.com/openclaw/openclaw/issues/226677) [Bug]: Linux service updater can abort without rollback or hang on health check drop
- [#226753](https://github.com/openclaw/openclaw/issues/226753) [Docs Bug]: DNS CLI reference omits environment domain fallback and config persistence
- [#226579](https://github.com/openclaw/openclaw/issues/226579) update: package staging fails or writes outside staging when user npmrc sets pack-destination, dry-run, or package-lock-only
- [#226558](https://github.com/openclaw/openclaw/issues/226558) [Bug]: Update run records waiting-for-active-work ending before it starts and restarting starting before activating completes
- [#211811](https://github.com/openclaw/openclaw/issues/211811) [Bug]: System-event queue saturation omits producer and drain diagnostics
- [#226411](https://github.com/openclaw/openclaw/issues/226411) [Docs Bug]: LiteLLM page doesn't document that setup and refresh adopt proxy-advertised token limits
- [#226549](https://github.com/openclaw/openclaw/issues/226549) Muse approval display fields can contain lone surrogates when truncating astral characters
- [#226648](https://github.com/openclaw/openclaw/issues/226648) Database observation exports fail the dependency check
- [#226453](https://github.com/openclaw/openclaw/issues/226453) [Docs Bug]: iMessage config example shows service and region without explaining them
- [#226364](https://github.com/openclaw/openclaw/issues/226364) [Feature]: Let maintainers connect Discord DMs through their Team profile without per-user approval
- [#218791](https://github.com/openclaw/openclaw/issues/218791) [Feature]: Let Control UI dictation send the original audio alongside the transcript
- [#226395](https://github.com/openclaw/openclaw/issues/226395) [Docs Bug]: plugins init --type option table missing feature value
- [#211444](https://github.com/openclaw/openclaw/issues/211444) [Bug]: Session disk budget never reaches its target on a busy Gateway because each pass stops at the first momentarily blocked WAL checkpoint
- [#226575](https://github.com/openclaw/openclaw/issues/226575) Codex lifecycle test client omits its close-state method
- [#226561](https://github.com/openclaw/openclaw/issues/226561) PowerShell beta Node rejection test reaches the package stage

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 274,286 · **Open issues:** 57,729 · **Last push:** <1h ago

The Hermes Agent saw the release of v1.0.7 on December 17, 2026, which encapsulated 148 merged pull requests since the last version, ensuring stability across all platforms, including desktop apps and Docker. Additionally, a canary version v1.0.6 was made available on December 18, featuring improvements such as enhanced desktop updater visuals and background artwork tinting. Significant merged fixes included corrections to prevent Codex home files from being included in replies and ensuring the standard environment is used for project commands. Notably, several pressing new issues were reported, particularly the bug regarding desktop chat not scrolling correctly after sending multi-line messages, highlighting ongoing usability challenges.

#### 🚀 New Releases
- [v1.0.7](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.7) Hermes Agent v1.0.7
- [canary.20261218T064609Z-v1.0.6](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261218T064609Z-v1.0.6) Hermes Agent canary canary.20261218T064609Z-v1.0.6

#### ✅ Merged PRs
- [#172921](https://github.com/NousResearch/hermes-agent/pull/172921) fix(gateway): keep Codex home files out of replies and uploads
- [#172898](https://github.com/NousResearch/hermes-agent/pull/172898) fix(verify): use the standard child environment for project commands
- [#172854](https://github.com/NousResearch/hermes-agent/pull/172854) Give the desktop updater the Loading Hermes wing
- [#172858](https://github.com/NousResearch/hermes-agent/pull/172858) feat(desktop): tint background artwork with preset and custom accent colors

#### 🐛 New Issues
- [#172329](https://github.com/NousResearch/hermes-agent/issues/172329) [Bug]: sticky notices left behind — agent-build-slow on early exit, /login (random keys), /autoprune (other sessions), startup warnings `type/bug` `comp/gateway` `area/auth` `P2` 💬3
- [#172596](https://github.com/NousResearch/hermes-agent/issues/172596) [Bug] Desktop 1.0.7 on Windows: auto-follow drops during tool calls and Copy appears on interim text `type/bug` `P2` `comp/desktop` `desktop/chat` 💬2
- [#172589](https://github.com/NousResearch/hermes-agent/issues/172589) Desktop (Linux): voice chat records 100% silent takes - no capture stream ever opens (v1.0.6) `type/bug` `tool/tts` `P2` `comp/desktop` 💬2
- [#172565](https://github.com/NousResearch/hermes-agent/issues/172565) [Bug]: Desktop chat doesn't scroll to bottom after sending a multi-line message (reader hold from composer growth never released) `type/bug` `P2` `comp/desktop` `desktop/chat` 💬1
- [#172908](https://github.com/NousResearch/hermes-agent/issues/172908) Refreshing a models_discovered: true custom-provider map drops context_length/vision — even when only the model-ID order differs `type/bug` `comp/cli` `tool/vision` `area/config` 💬1
- [#172262](https://github.com/NousResearch/hermes-agent/issues/172262) On 32 GB cards with free VRAM, planner spills MoE experts to system RAM; presets.ini not stable across restarts `type/perf` `comp/cli` `area/config` `P2` 💬1
- [#172888](https://github.com/NousResearch/hermes-agent/issues/172888) Hermes says an email draft was saved, but the draft file is missing `type/bug` `comp/agent` `tool/file` `P2` 💬1
- [#172907](https://github.com/NousResearch/hermes-agent/issues/172907) Custom provider model catalog is never refreshed on a cache miss in the non-blocking model.options path `type/bug` `comp/cli` `P2` 💬1
- [#172873](https://github.com/NousResearch/hermes-agent/issues/172873) [Bug]: Non-numeric Gemini generation names (e.g. gemini-helium) are detected as unversioned, silently downgrading API routing and thinking config `type/bug` `comp/agent` `provider/gemini` `P2` 💬1
- [#172850](https://github.com/NousResearch/hermes-agent/issues/172850) [Bug] codex_responses drops plaintext reasoning on tool replay, forcing full-context WS resends `type/bug` `comp/agent` `P2` 💬1
- [#172895](https://github.com/NousResearch/hermes-agent/issues/172895) [Bug]: MCP server approval forms on messaging gateways are answered through clarify, bypassing `approvals.approvers` / `approvers_only` `type/security` `comp/agent` `comp/tools` `tool/mcp` 💬1
- [#172881](https://github.com/NousResearch/hermes-agent/issues/172881) Auto-decomposer spec-passes triage cards a worker parked on needs_input (block-loop escalation burns a worker run per cycle) `type/bug` `comp/gateway` `tool/file` `P3` 💬1
- [#172932](https://github.com/NousResearch/hermes-agent/issues/172932) [Bug]: Directory plugin loader fails on Desktop/dashboard-only plugins without __init__.py (cron-bulletin, subagent-viewer) `type/bug` `comp/cli` `comp/plugins` `P2`
- [#172931](https://github.com/NousResearch/hermes-agent/issues/172931) [Feature]: Hermes Mobile — scan a QR from the desktop to connect (and carry all reachable addresses + failover) `type/feature` `area/auth` `P3` `comp/dashboard`
- [#172927](https://github.com/NousResearch/hermes-agent/issues/172927) [Bug]: CJK text renders bold across Webapp & Desktop — weight tokens assume the Latin variable font and the body stack lacks CJK faces `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#172925](https://github.com/NousResearch/hermes-agent/issues/172925) hermes sessions list skips app-native room/chat sessions — 0 of 3 shown, 1 of 3 with --all `type/bug` `comp/cli` `P2` `area/sessions`
- [#172917](https://github.com/NousResearch/hermes-agent/issues/172917) [Feature]: pre_command directives for opted-in built-in commands (command middleware) `type/feature` `comp/gateway` `area/config` `P3`
- [#172918](https://github.com/NousResearch/hermes-agent/issues/172918) [Feature]: kanban.notifications.deliver_artifacts to turn off artifact uploads per platform `type/feature` `comp/gateway` `area/config` `P3`
- [#172915](https://github.com/NousResearch/hermes-agent/issues/172915) [Bug]: computer_use in a sandbox loses element clicks and foreground input with cua-driver 0.77.0+ (hardcoded `cua-driver mcp`) `type/bug` `backend/ssh` `comp/tools` `tool/mcp`
- [#172914](https://github.com/NousResearch/hermes-agent/issues/172914) How can an installation owner authorize selected specialist profiles to independently manage up to two temporary, tool-free, non-recursive subagents, without granting delegation privileges to every profile? `type/feature` `comp/agent` `tool/delegate` `P3`
- [#172912](https://github.com/NousResearch/hermes-agent/issues/172912) computer-use doctor: version-aware input-readiness matrix (design discussion) `type/feature` `comp/tools` `P3`
- [#172909](https://github.com/NousResearch/hermes-agent/issues/172909) [Feature]: Remember accepted project context files and hold back ones that changed (content-pinned consent) `type/feature` `type/security` `comp/agent` `area/config`
- [#172901](https://github.com/NousResearch/hermes-agent/issues/172901) [Feature]: Per-profile conversation privacy from the host admin (dashboard / webapp / CLI) and transcript retention for long-lived DM sessions — for child profiles `type/feature` `comp/cli` `area/config` `P3`
- [#172894](https://github.com/NousResearch/hermes-agent/issues/172894) The trail script splits reports for the same marker and shows a check the script didn't print `type/bug` `comp/cli` `P2`
- [#172893](https://github.com/NousResearch/hermes-agent/issues/172893) The trail handoff reports marker numbers I didn't supply `type/bug` `comp/agent` `P2`
- [#172892](https://github.com/NousResearch/hermes-agent/issues/172892) A request to check saved memory writes a new entry first `type/bug` `comp/agent` `tool/memory` `P2`
- [#172891](https://github.com/NousResearch/hermes-agent/issues/172891) The incident summary blames a full volume for timeouts that mostly came earlier `type/bug` `comp/cli` `P3`
- [#172890](https://github.com/NousResearch/hermes-agent/issues/172890) Hermes counts 17 successful storage requests and reports 14 in the handoff `type/bug` `comp/agent` `P2`
- [#172889](https://github.com/NousResearch/hermes-agent/issues/172889) The saved log summary gives a recovery time absent from the log `type/bug` `comp/cron` `P2`

#### 🔒 Closed Issues
- [#172881](https://github.com/NousResearch/hermes-agent/issues/172881) Auto-decomposer spec-passes triage cards a worker parked on needs_input (block-loop escalation burns a worker run per cycle)

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,117 · **Open issues:** 13,113 · **Last push:** <1h ago

On December 19, 2026, there were no new releases for vLLM, but several important pull requests were merged, enhancing functionality and addressing bugs. Notable updates include the integration of KVCacheMemory for registration in #75166, which is a follow-up to a previous enhancement, and improvements to the attention mechanism in HPC and TurboQuant as outlined in #75522. Bug fixes were also a focus, with #75328 resolving retryable errors related to draining engines and #75703 providing clarity on how distributed pre-fill works. Among the new issues, #75417 raised concerns with the Mistral tokenizer mode rejecting chat template parameters, disrupting compatibility with OpenAI clients.

#### ✅ Merged PRs
- [#75166](https://github.com/vllm-project/vllm/pull/75166) [KV Connector][Mooncake] Use KVCacheMemory for registration (follow-up to #73203)
- [#75522](https://github.com/vllm-project/vllm/pull/75522) [Bugfix][Attention] Respect padded KV pages in HPC and TurboQuant
- [#75323](https://github.com/vllm-project/vllm/pull/75323) [Bugfix][NIXL] Reject bidirectional KV transfer when use_host_buffer is enabled
- [#75703](https://github.com/vllm-project/vllm/pull/75703) [Docs][Distributed] Explain how PP splits layers and sizes prefill chunks
- [#63851](https://github.com/vllm-project/vllm/pull/63851) [Bugfix][Prefix Caching] Keep hybrid evictions on a prefix every KV cache group can hit
- [#73048](https://github.com/vllm-project/vllm/pull/73048) [ROCm][Perf][Qwen4Exp] QSA sparse attention: stop at the last selected index
- [#72364](https://github.com/vllm-project/vllm/pull/72364) [Model][SpecDecode] Enable auxiliary hidden states and DSpark/DFlash speculative decoding for Qwen4Exp
- [#73718](https://github.com/vllm-project/vllm/pull/73718) [Bugfix][Test][Mooncake] Remove redundant @patch shadowing monkeypatch in unit tests
- [#56936](https://github.com/vllm-project/vllm/pull/56936) [Bugfix][Spec Decode] Don't swap the Gemma4 MTP draft into the target's VllmConfig
- [#70835](https://github.com/vllm-project/vllm/pull/70835) [KV Offload] Store finish-time checkpoints with eager SimpleCPUOffload
- [#75066](https://github.com/vllm-project/vllm/pull/75066) [Recipe] Kimi-K3.1-Pro: restore the B300 PD preset to SemiAnalysisAI/InferenceX#5108
- [#75666](https://github.com/vllm-project/vllm/pull/75666) [CI][ROCm][DSv4.1] Fix flaky merged-launch check on MI355 with a reproducible top-k
- [#75613](https://github.com/vllm-project/vllm/pull/75613) [Bugfix][Spec Decode] Avoid a GPU sync when recording early-exit draft counts
- [#75328](https://github.com/vllm-project/vllm/pull/75328) [Bugfix][Core] Return a retryable error for requests that reach a draining engine
- [#71844](https://github.com/vllm-project/vllm/pull/71844) [MoE] Enable EPLB for FlashInfer MegaMoE on SM107
- [#75523](https://github.com/vllm-project/vllm/pull/75523) [Renderer][Entrypoint] Separate RawChatParams from ChatParams
- [#75326](https://github.com/vllm-project/vllm/pull/75326) [Model] Add Mistral 5 NemoChonk (Nano and Flash)
- [#75338](https://github.com/vllm-project/vllm/pull/75338) [Bugfix][RL] Resume generation after caller-initiated weight updates in async RLHF example
- [#74799](https://github.com/vllm-project/vllm/pull/74799) [Perf][GLM-5.3] Enable specialized decode on Hopper, 15.3% E2E Throughput Improvement
- [#67057](https://github.com/vllm-project/vllm/pull/67057) [Bugfix][Model] Fix ERNIE 4.5 VL pipeline startup and visual routing
- [#75008](https://github.com/vllm-project/vllm/pull/75008) [Feature][Spec Decode] Add short-form launch support for LiLiCorr Speculators config-format
- [#75285](https://github.com/vllm-project/vllm/pull/75285) [Build] Refactor CUDA architecture selection and require CUDA 12.8+ for source builds
- [#75543](https://github.com/vllm-project/vllm/pull/75543) [Bugfix][RL] Update callers missed by the trainer-managed pause change
- [#74647](https://github.com/vllm-project/vllm/pull/74647) [Model Loader] Skip target-only checkpoint shards for Qwen4Exp MTP
- [#74115](https://github.com/vllm-project/vllm/pull/74115) [Perf][Qwen 3.5][XPU] MXFP8 AG+GEMM for residual SP

#### 🐛 New Issues
- [#75417](https://github.com/vllm-project/vllm/issues/75417) [Feature]: Mistral tokenizer mode refuses any chat_template_kwargs (HTTP 400), breaking OpenAI-compatible clients that send enable_thinking `tool-calling` `mistral` 💬6
- [#75486](https://github.com/vllm-project/vllm/issues/75486) [Bug]: test_sm12x_ll_gemm_projection_and_graph fails on RTX PRO 6000 Blackwell (SM120): the torch.mm reference changes with its row count 💬4
- [#75711](https://github.com/vllm-project/vllm/issues/75711) [Bug][KV Offload]: FS-tier files are sized by the host page size, so 64 KiB-page hosts (GH200/GB200) fail to load and delete files written on 4 KiB-page hosts `bug` 💬2
- [#75623](https://github.com/vllm-project/vllm/issues/75623) [Bug][PCP][Triton] CompressedSlotMappingKernel warmup misses an unaligned slot_mapping variant 💬2
- [#75657](https://github.com/vllm-project/vllm/issues/75657) [Bug][ROCm][MoE] AITER MoE applies Llama-4's router weight twice (bf16, FP8 per-channel) `rocm` `llama` `quantization` 💬2
- [#75472](https://github.com/vllm-project/vllm/issues/75472) [RFC]: KV cache observability metrics in the scheduler `RFC` `scheduler` 💬2
- [#75622](https://github.com/vllm-project/vllm/issues/75622) [Bug]: dynamic_scaled_int8_azp_quant_kernel divides by zero on constant activation rows `quantization` 💬2
- [#75525](https://github.com/vllm-project/vllm/issues/75525) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬2
- [#75497](https://github.com/vllm-project/vllm/issues/75497) [Bug]: Inkling-2-Mini prefill differs from `enforce_eager=True` at some prompt lengths under the default CUDA graphs (breakable graphs, compile off) `inkling` 💬2
- [#75466](https://github.com/vllm-project/vllm/issues/75466) [Bug]: Gemma 4 KV-sharing fast prefill accesses a missing layer on non-final pipeline stages 💬2
- [#75708](https://github.com/vllm-project/vllm/issues/75708) [Bug]: Ergo: with tools, the grammar masks a second <ctrl2>, so a model that keeps reasoning after closing its block loops until max_tokens `bug` `structured-output` `tool-calling` 💬1
- [#75717](https://github.com/vllm-project/vllm/issues/75717) [Bug]: Mistral 5 MTP draft layer feeds the shortcut MoE the post-attention residual `mistral` 💬1
- [#75694](https://github.com/vllm-project/vllm/issues/75694) Tracker: Isolated specialized models `rocm` `RFC` 💬1
- [#75621](https://github.com/vllm-project/vllm/issues/75621) [Bug]: merge_attn_states backends disagree on double-empty partitions and NaN/-inf LSE pairs 💬1
- [#75685](https://github.com/vllm-project/vllm/issues/75685) [Bug]: Rust frontend returns 400 for JSON schemas xgrammar can't enforce, where the Python frontend falls back to guidance `structured-output` `rust` 💬1
- [#75457](https://github.com/vllm-project/vllm/issues/75457) [Bug][OpenAI] Named tool_choice with malformed tools raises KeyError instead of 400 `tool-calling` 💬1
- [#75586](https://github.com/vllm-project/vllm/issues/75586) [Bug]: delay_iterations skips one fewer worker iteration than configured 💬1
- [#75668](https://github.com/vllm-project/vllm/issues/75668) [Bug] ColModernVBertMultiModalProcessor hardcodes do_image_splitting=False, drops Idefics3 structural tokens, and prepends <image>*64 before [CLS] 💬1
- [#75539](https://github.com/vllm-project/vllm/issues/75539) [RFC]: Standardize offline test config/layer factories to break the SimpleNamespace "whack-a-mole" loop `RFC` `quantization` 💬1
- [#75634](https://github.com/vllm-project/vllm/issues/75634) [Bug]: Qwen3-VL misses the exact language_model.lm_head online quantization target `rocm` `qwen` `quantization` 💬1
- [#75602](https://github.com/vllm-project/vllm/issues/75602) [Performance] Skip redundant LM Head projections for multi-question decision models 💬1
- [#75571](https://github.com/vllm-project/vllm/issues/75571) [RFC]: Support DSpruce Shortlist-Restricted Serial Correction for Parallel Block Speculative Decoding `speculative-decoding` 💬1
- [#75570](https://github.com/vllm-project/vllm/issues/75570) [RFC]: Add HostShmAllreduce as a small-message fallback backend for non-P2P / non-XGMI PCIe multi-GPU setups `rocm` `RFC` 💬1
- [#75467](https://github.com/vllm-project/vllm/issues/75467) [Bug]: GGUF loader silently accepts a checkpoint missing a tensor (no completeness check) `bug` `quantization` 💬1
- [#75542](https://github.com/vllm-project/vllm/issues/75542) [RFC]: Unifying Cross-Machine Snapshot and Model Share for Near-Instant Scale-Out `rocm` `RFC` `quantization` 💬1
- [#75501](https://github.com/vllm-project/vllm/issues/75501) [Feature]: P2P KV offload — report partial-prefix fetch results instead of failing the whole round 💬1
- [#75426](https://github.com/vllm-project/vllm/issues/75426) [Feature]: Optional prefix-aware request placement in the internal data-parallel load balancer 💬1
- [#75465](https://github.com/vllm-project/vllm/issues/75465) [RFC]: Avoid repeated state KV gathers in NemotronForDecision packed reads 💬1
- [#75715](https://github.com/vllm-project/vllm/issues/75715) [RFC]: KV Cache Manager overhaul `RFC` `kv-cache-manager`
- [#75698](https://github.com/vllm-project/vllm/issues/75698) [RFC][Programmatic KV]: Out-of-Band GPU set_priority / clear_priority with Scope Tracking for Multi-Agent Workloads
- [#75677](https://github.com/vllm-project/vllm/issues/75677) [Bug]: LLaVA-OneVision encoder CUDA graph fails on larger images when vision_aspect_ratio is not anyres_max_9
- [#75671](https://github.com/vllm-project/vllm/issues/75671) [Bug]: HiSparse startup fails when the MTP draft's KV cache dtype differs from the target
- [#75643](https://github.com/vllm-project/vllm/issues/75643) [RFC]: Exact LM Head Acceleration via Certified Candidate Pruning `RFC` `quantization`
- [#75624](https://github.com/vllm-project/vllm/issues/75624) [RFC]: Support Step5 sparse attention on NVIDIA SM80 (A100) with BF16 KV `RFC` `nvidia`
- [#75616](https://github.com/vllm-project/vllm/issues/75616) [Bug][Profiler] Scheduled torch profiling keeps running after the active window
- [#75611](https://github.com/vllm-project/vllm/issues/75611) [RFC]: Support OpenAI Predicted Outputs (`prediction`) through n-gram speculative decoding `speculative-decoding`
- [#75589](https://github.com/vllm-project/vllm/issues/75589) [Feature]: Publish tagged release Docker images for CUDA 13.4 and 13.5
- [#75593](https://github.com/vllm-project/vllm/issues/75593) [Bug][Spec Decode]: Synthetic rejection sampling emits token id 0 when top-p leaves only the draft token `bug`
- [#75583](https://github.com/vllm-project/vllm/issues/75583) [Bug][XPU] `xpu_mla_sparse.py` computes `tl.exp2((-1.0e30) - (-1.0e30)) = 1.0` on all-masked `-1` chunks, leaking `e_sum = BLOCK_N` instead of `0.0` `bug`
- [#75574](https://github.com/vllm-project/vllm/issues/75574) [Bug]: Custom sleep backend allocator is bypassed during worker pool creation
- [#75418](https://github.com/vllm-project/vllm/issues/75418) [Bug]: InputBatch.make_dummy(is_prefill=True) leaves positions zeroed, collapsing PCP seq_lens to 1 and triggering CUDA_ERROR_ILLEGAL_ADDRESS in FlashInfer autotune
- [#75448](https://github.com/vllm-project/vllm/issues/75448) [Bug]: Scheduler livelock on multimodal requests with Mamba prefix caching and chunked prefill disabled `bug` `multi-modality` `scheduler` `kv-cache-manager`
- [#75511](https://github.com/vllm-project/vllm/issues/75511) [Bug]: Whisper verbose_json overestimates segment avg_logprob by counting the opening timestamp
- [#75514](https://github.com/vllm-project/vllm/issues/75514) [Bug]: In-process sleep(level=0) returns before release_kv_cache_memory() can run
- [#75488](https://github.com/vllm-project/vllm/issues/75488) [Bug][P/D][NIXL] Engine-failed decode requests trigger a false "Potentially invalid KV blocks" error on the prefiller `kv-connector`
- [#75529](https://github.com/vllm-project/vllm/issues/75529) [Performance]: Batch-invariant BF16 matmul on SM120 has no generic config for untuned shapes; decode 2-2.7x slower than BI off `batch-invariance`
- [#75530](https://github.com/vllm-project/vllm/issues/75530) [Feature]: Batch-invariant greedy MTP for Qwen GDN models `qwen` `batch-invariance`
- [#75535](https://github.com/vllm-project/vllm/issues/75535) [Bug]: CPU encoder cache fails on mixed image and prompt_embeds requests
- [#75527](https://github.com/vllm-project/vllm/issues/75527) [Bug]: TransformersForSequenceClassification loads and runs model.pooler but discards pooler_output, feeding raw CLS hidden states to classifier `pooling`
- [#75510](https://github.com/vllm-project/vllm/issues/75510) [Bug]: Non-streaming Responses with ParsableContext crash on empty output and report partial errors as completed
- [#75496](https://github.com/vllm-project/vllm/issues/75496) [Bug]: RotaryEmbedding.forward_native dispatches CPU tensors to a CUDA-only RoPE kernel
- [#75463](https://github.com/vllm-project/vllm/issues/75463) [RFC]: VecInfer — 2-bit vector-quantized KV cache with outlier suppression `quantization`
- [#75469](https://github.com/vllm-project/vllm/issues/75469) [Bug]: `--allowed-media-domains` is case-sensitive on the Python frontend, so a mixed-case entry blocks every media URL
- [#75423](https://github.com/vllm-project/vllm/issues/75423) [RFC] Chunked verification for Triton Mamba2 ReplaySSM

#### 🔒 Closed Issues
- [#48966](https://github.com/vllm-project/vllm/issues/48966) Unexpected EngineCore death exits serving process 0, defeating Restart=on-failure
- [#45496](https://github.com/vllm-project/vllm/issues/45496) [Bug]: Out of bounds in moe_wna16.cu
- [#74426](https://github.com/vllm-project/vllm/issues/74426) [Bug]: Signed int32 pointer-offset overflow in MiniMax-M3 _swiglu_oai_kernel (minimax_m3/amd/ops/swiglu_oai.py)
- [#73207](https://github.com/vllm-project/vllm/issues/73207) [Bug]: [Spec Decode] HiSparse "row mapping exceeds staging capacity" with MTP speculative decoding on long prompts
- [#75497](https://github.com/vllm-project/vllm/issues/75497) [Bug]: Inkling-2-Mini prefill differs from `enforce_eager=True` at some prompt lengths under the default CUDA graphs (breakable graphs, compile off)
- [#75296](https://github.com/vllm-project/vllm/issues/75296) [Bug]: [InferHunt] Bidirectional KV pull skipped in `NixlPullConnectorScheduler.update_state_after_alloc` when `use_host_buffer=True`
- [#73717](https://github.com/vllm-project/vllm/issues/73717) [Bug]: Redundant @patch shadows monkeypatch in Mooncake unit tests, causing 480s wait in test_kv_producer
- [#74634](https://github.com/vllm-project/vllm/issues/74634) [Bug]: Qwen4Exp MTP drafter reads every checkpoint shard (target experts included) at load time
- [#71413](https://github.com/vllm-project/vllm/issues/71413) [Bug]: CPU EC connector with NIXL: late completion notifications or ACKs can promote another image's embedding

### SGLang (`sgl-project/sglang`)

**Stars:** 40,003 · **Open issues:** 9,186 · **Last push:** <1h ago

There were no new releases for SGLang today, but several important pull requests were merged, including enhancements to performance and functionality. Notable changes include the introduction of the feature allowing the automatic KV sizing in server arguments (#55305), and significant performance improvements in the KVShard by eliminating host syncs in extend and write planning (#57942). Additionally, important fixes were made to address shared memory races in NVIDIA’s Hopper BF16x3 projections (#58862) and clarifications on CLI behavior when no Cookbook recipe is bundled (#59077). Among the new issues, a bug was reported regarding the startup failure of Multi-node DP Attention due to unnecessary port availability checks (#59263), which could impact user experience in multi-node setups.

#### ✅ Merged PRs
- [#56605](https://github.com/sgl-project/sglang/pull/56605) [Perf] disagg: PP PD prefill local result without the output ring, on by default (AsyncPP 4/9)
- [#55305](https://github.com/sgl-project/sglang/pull/55305) [Feat] server_args: Decide automatic KV sizing in one module with a validated allowlist (4/6)
- [#57942](https://github.com/sgl-project/sglang/pull/57942) [Perf] KVShard: Eliminate host syncs in extend and KV write planning
- [#59077](https://github.com/sgl-project/sglang/pull/59077) [Fix] cli: Clarify when sglang serve has no bundled Cookbook recipe
- [#59488](https://github.com/sgl-project/sglang/pull/59488) [Feat] sgl-router: Consume per-rank concrete KV-event endpoints for multi-node DP discovery
- [#58862](https://github.com/sgl-project/sglang/pull/58862) [Fix] [NVIDIA] mHC: Prevent a shared memory race in Hopper BF16x3 projections
- [#59386](https://github.com/sgl-project/sglang/pull/59386) [Chore] [AMD] aiter: Bump the gfx942/gfx950 pin to 620fdaac5, keeping rocm720 on 285579b62
- [#59491](https://github.com/sgl-project/sglang/pull/59491) [Perf] logprob: Stage the token-id index through pinned memory
- [#59484](https://github.com/sgl-project/sglang/pull/59484) [Fix] sgl-router: Skip BlockSizeOracle and KV subscriptions for PD decode workers
- [#59483](https://github.com/sgl-project/sglang/pull/59483) [Fix] sgl-router: Apply cache-affinity hit thresholds to DP-rank prefix pinning
- [#51679](https://github.com/sgl-project/sglang/pull/51679) [Fix] RL: drain the device before sleep mode unmaps memory
- [#58969](https://github.com/sgl-project/sglang/pull/58969) [CI] [AMD] agentx: Declare the DRAM pool of the GLM-5.2 TP4 HiCache points
- [#58855](https://github.com/sgl-project/sglang/pull/58855) [CI] diffusion: Reduce single-H100 load on SRT metrics PRs and cap retries
- [#59323](https://github.com/sgl-project/sglang/pull/59323) [Chore] [AMD] monokernels: Pin sgl-amd-mono at 37ea81e8
- [#57288](https://github.com/sgl-project/sglang/pull/57288) [Fix] multimodal: Bound token-space Qwen3-VL video GPU preprocessing by time chunks
- [#59462](https://github.com/sgl-project/sglang/pull/59462) [Doc] cookbook: Add Mistral 5 (Nano and Flash) deployment cookbook
- [#57371](https://github.com/sgl-project/sglang/pull/57371) [Perf] vision: Pick the fastest attention kernel per shape by timing it
- [#59334](https://github.com/sgl-project/sglang/pull/59334) [Refactor] hicache: Factor buffer-mode backup capacity, coverage and ready-count hooks
- [#59257](https://github.com/sgl-project/sglang/pull/59257) [Perf] diffusion: Replay one-pass RMSNorm and fused Anima RMSNorm + RoPE launches
- [#59203](https://github.com/sgl-project/sglang/pull/59203) [Fix] diffusion: Pin the mark rules around a failed device move, and correct its comment
- [#44444](https://github.com/sgl-project/sglang/pull/44444) [Feat] plugins: Add SGLANG_REQUIRED_PLUGINS for fail-fast loading
- [#58535](https://github.com/sgl-project/sglang/pull/58535) [Feat] diffusion: Add allocation limits, a step-count fit, and measured H2D bandwidth to the residency planner
- [#59139](https://github.com/sgl-project/sglang/pull/59139) [Fix] diffusion: Align the profiling presets with NVIDIA nightly cases
- [#59178](https://github.com/sgl-project/sglang/pull/59178) [Perf] diffusion: Reduce Wan LoRA, Hunyuan3D and LTX-2 denoising overhead
- [#57821](https://github.com/sgl-project/sglang/pull/57821) [Fix] attention: Allocate dedicated FlashInfer SWA full-CG prefill write buffer
- [#51471](https://github.com/sgl-project/sglang/pull/51471) [Perf] paged-experts: fuse copying missing experts with MoE kernels (Triton and Marlin)
- [#59363](https://github.com/sgl-project/sglang/pull/59363) [Fix] sgl-router: Reject PD selectors that provably starve a pool
- [#56970](https://github.com/sgl-project/sglang/pull/56970) [Fix] sgl-router: Bound zlib decompression in /v1/responses decode_reasoning_state
- [#48261](https://github.com/sgl-project/sglang/pull/48261) [Fix] hicache: [sglang-miles] Carry captured routing rows with KV between device and host
- [#54486](https://github.com/sgl-project/sglang/pull/54486) [Fix] scheduler: Update weights from distributed on pipeline-parallel…
- [#52642](https://github.com/sgl-project/sglang/pull/52642) [Fix] deps: require runai-model-streamer >= 0.17.2 (#37369)
- [#47277](https://github.com/sgl-project/sglang/pull/47277) [Fix] mooncake: [sglang-miles] Bind the transfer engine init thread to gpu_id
- [#56178](https://github.com/sgl-project/sglang/pull/56178) [Perf] [AMD] dflash: Kimi-K3.1 MI35x runtime master with draft KV and conv fusions
- [#59173](https://github.com/sgl-project/sglang/pull/59173) [Fix] [AMD] dsa: Round the prefill filter's head sum as the installed FlyDSL does
- [#59167](https://github.com/sgl-project/sglang/pull/59167) [Fix] [AMD] dsv4: Keep the FlyDSL decode's AGPR budget under flydsl 0.5.5
- [#54256](https://github.com/sgl-project/sglang/pull/54256) [Feat] cuda-graph: Persist breakable prefill graphs

#### 🐛 New Issues
- [#59263](https://github.com/sgl-project/sglang/issues/59263) [Bug] Multi-node DP Attention startup can fail due to unnecessary port availability checks 💬2
- [#59522](https://github.com/sgl-project/sglang/issues/59522) [Feature] DeepEP v2: should SGLANG_DEEPEP_V2_NUM_MAX_DISPATCH_TOKENS_PER_RANK auto-derive its default instead of a flat 128? 💬1
- [#59531](https://github.com/sgl-project/sglang/issues/59531) [Doc/Test] Rewrite unit-test-admission.md to stop AI-generated slop unit tests 💬1
- [#59463](https://github.com/sgl-project/sglang/issues/59463) [Bug] Phi3ForCausalLM, MistralForCausalLM, and Starcoder2ForCausalLM ignore config.sliding_window, collapsing outputs on Phi-3-mini-4k-instruct beyond 2047 tokens 💬1
- [#59442](https://github.com/sgl-project/sglang/issues/59442) [Bug] shortest-prefill-first starves long uncached prompts under sustained load (aging is off by default) 💬1
- [#59444](https://github.com/sgl-project/sglang/issues/59444) [Bug] rl-on-policy: SM100 DualGemm makes decode batch-variant (fused SwiGLU only at M <= 16) 💬1
- [#59528](https://github.com/sgl-project/sglang/issues/59528) [Bug] Ergo with `--ep-size 8 --moe-a2a-backend none` does not start with default memory settings: prefill CUDA graph capture runs out of memory at the first shape
- [#59511](https://github.com/sgl-project/sglang/issues/59511) [Bug] Post-capture KV sizing reserves nothing for the sampler (`prewarm_sampling()` returns 0 bytes on main); a PD decode worker runs out of memory in `sampling_from_probs_torch` at 462 to 512 sampled rows
- [#59503](https://github.com/sgl-project/sglang/issues/59503) [Feature] TP block replication ("knapsack") for TP over slow inter-node links
- [#59494](https://github.com/sgl-project/sglang/issues/59494) [Feature][kv-control]: Soft eviction_priority (sum aggregation) & Hybrid Full+Mamba Support for OOB Session KV Control (#45189)
- [#59464](https://github.com/sgl-project/sglang/issues/59464) [Bug] TransformersForSequenceClassification silently drops score/classifier weights and returns L2-normalized embeddings instead of classification logits
- [#59397](https://github.com/sgl-project/sglang/issues/59397) [Bug] DSA `kpool_fp8_index.py` online softmax computes unguarded `tl.exp(m - new_m)` with `m = -inf`, poisoning `denom` and `acc` to `NaN` on a leading `-inf` slot
- [#59387](https://github.com/sgl-project/sglang/issues/59387) [RFC] Add HostShmAllreduce fallback for non-XGMI / non-P2P PCIe multi-GPU (RDNA3/RDNA4 gfx1100/gfx1201 & consumer CUDA)
- [#59388](https://github.com/sgl-project/sglang/issues/59388) [Bug] row_parallel_weight_loader silently drops rows beyond tp_size × shard size
- [#59325](https://github.com/sgl-project/sglang/issues/59325) [Feature] `--kv-cache-dtype nvfp4` on Hopper (SM90): paged NVFP4 decode faster than FP8, PR ready
- [#59316](https://github.com/sgl-project/sglang/issues/59316) [Feature] Allow streaming sessions to retain a Mamba checkpoint with Radix Cache disabled
- [#59309](https://github.com/sgl-project/sglang/issues/59309) [Bug] _patch_text_config does not propagate top-level tie_word_embeddings=False under transformers v5, causing Transformers backend (CausalMixin) to tie lm_head to embed_tokens
- [#59302](https://github.com/sgl-project/sglang/issues/59302) [Feature] Local InfiniBand/RoCE environment checker for PD disaggregation
- [#59301](https://github.com/sgl-project/sglang/issues/59301) [Bug] check_env omits the NVIDIA driver without CUDA_HOME and can hang or fail on nvidia-smi timeout
- [#59300](https://github.com/sgl-project/sglang/issues/59300) [Bug] PD disaggregation: decode accepts KV from a prefill serving another revision of the same model
- [#59294](https://github.com/sgl-project/sglang/issues/59294) [Feature] Rust server: Allow HTTP middleware to wrap the final /v1/responses response
- [#59265](https://github.com/sgl-project/sglang/issues/59265) sgl-router: a stream cut by `--stream-idle-timeout-secs` is the only router-initiated ending with no label and no log line
- [#59264](https://github.com/sgl-project/sglang/issues/59264) sgl-router: Kubernetes discovery connects to whichever port the EndpointSlice controller hashes first (e.g. the PD bootstrap port), with no way to name the worker port

#### 🔒 Closed Issues
- [#21065](https://github.com/sgl-project/sglang/issues/21065) CI Maintenance Mode
- [#21052](https://github.com/sgl-project/sglang/issues/21052) [Roadmap] Further Ngram Speculative Decoding Support
- [#27194](https://github.com/sgl-project/sglang/issues/27194) moe_kernels.py, stage-2 reduce path: small SGLANG_MORI_NUM_MAX_DISPATCH_TOKENS_PER_RANK silently corrupts output (gsm8k=0) at low concurrency
- [#44635](https://github.com/sgl-project/sglang/issues/44635) [RFC] Context-parallel support for the unified L3 key scheme
- [#43526](https://github.com/sgl-project/sglang/issues/43526) [AMD][Bug] Accuracy issue with gfx942 block-FP8 linear AITER CK blockscale GEMM
- [#43931](https://github.com/sgl-project/sglang/issues/43931) [Bug] SGLANG_NGRAM_FORCE_GREEDY_VERIFY does not force greedy NGRAM verification
- [#43885](https://github.com/sgl-project/sglang/issues/43885) [Roadmap] Pipeline Parallelism Roadmap (2026 Q4)
- [#45119](https://github.com/sgl-project/sglang/issues/45119) sglang:cache_hit_rate gauge drops to 0.0 on prefill reports with zero tokens
- [#36495](https://github.com/sgl-project/sglang/issues/36495) [Bug] NGRAM trie capacity equal to max depth causes an invalid free and scheduler abort
- [#45162](https://github.com/sgl-project/sglang/issues/45162) [Bug] PP + EAGLE/MTP: --speculative-use-block-verification / --speculative-use-rejection-sampling crash on first sampled request (PP relay drops draft_probs)
- [#43133](https://github.com/sgl-project/sglang/issues/43133) [Feature] SRT plugins: opt-in fail-fast for required plugins and hooks (`SGLANG_REQUIRED_PLUGINS`)
- [#44186](https://github.com/sgl-project/sglang/issues/44186) ADR: releasing decode KV pages after a failed PD transfer
- [#45226](https://github.com/sgl-project/sglang/issues/45226) qwen3_coder streaming detector adds an extra `}` to arguments when a stray `</function>` follows a completed call
- [#45197](https://github.com/sgl-project/sglang/issues/45197) [Tracking] Frozen-KV MTP (Gemma 4) performance on non-Blackwell GPUs (Triton path)
- [#45186](https://github.com/sgl-project/sglang/issues/45186) [Bug] Streaming gpt-oss Responses report zero token usage
- [#45182](https://github.com/sgl-project/sglang/issues/45182) [Feature] Validate empty and non-mapping diffusion config files
- [#44721](https://github.com/sgl-project/sglang/issues/44721) [RFC] scheduler: Overlap prefill scheduling and KV loading with model execution
- [#44997](https://github.com/sgl-project/sglang/issues/44997) [Bug] NGRAM speculative decoding corrupts radix-cached KV with the overlap scheduler when requests end on a stop token (0.5.22)
- [#45066](https://github.com/sgl-project/sglang/issues/45066) [Feature] jit: Probe-once fail-fast when the toolchain cannot compile anything (glibc 2.42 rsqrt clash)
- [#57082](https://github.com/sgl-project/sglang/issues/57082) [Bug] CPU: parse_lscpu_topology reads an L2 column as L3, so every CPU becomes its own block and memory is split per CPU
- [#59388](https://github.com/sgl-project/sglang/issues/59388) [Bug] row_parallel_weight_loader silently drops rows beyond tp_size × shard size
- [#49801](https://github.com/sgl-project/sglang/issues/49801) [Bug] dsv4: Eager SWA bounded replay masks valid TP-to-EP tail rows
- [#56860](https://github.com/sgl-project/sglang/issues/56860) [Bug] Successful /health probes produce error spans ("have unclosed span, auto closed") when tracing is enabled

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,771 · **Open issues:** 3,232 · **Last push:** <1h ago

On December 19, 2026, llama.cpp released new versions b13492, b13491, and b13489, introducing key updates including support for bf16 in GEMV and permuted tensors in b13492, and enhancements for Glimmer 1.5 vision and video integration in b13489. Significant merged features included improved debugging and performance optimizations in SYCL and OpenCL, alongside enhancements in model capabilities. Notably, several new issues have emerged, including a regression in token generation with ROCm, which has raised concerns about performance degradation following PR #34202. The day highlighted a mix of exciting advancements and ongoing challenges as the community continues to refine the platform.

#### 🚀 New Releases
- [b13492](https://github.com/ggml-org/llama.cpp/releases/tag/b13492) b13492
- [b13491](https://github.com/ggml-org/llama.cpp/releases/tag/b13491) b13491
- [b13489](https://github.com/ggml-org/llama.cpp/releases/tag/b13489) b13489
- [b13468](https://github.com/ggml-org/llama.cpp/releases/tag/b13468) b13468
- [b13467](https://github.com/ggml-org/llama.cpp/releases/tag/b13467) b13467
- [b13465](https://github.com/ggml-org/llama.cpp/releases/tag/b13465) b13465

#### ✅ Merged PRs
- [#29564](https://github.com/ggml-org/llama.cpp/pull/29564) opencl : add device version to description string
- [#34199](https://github.com/ggml-org/llama.cpp/pull/34199) mtmd : write the video buffer to ffmpeg in chunks
- [#35021](https://github.com/ggml-org/llama.cpp/pull/35021) vocab : replace std::regex with a dedicated pre-tokenizer regex engine
- [#33423](https://github.com/ggml-org/llama.cpp/pull/33423) webgpu: enable tuning wg_size for MMVQ path
- [#34567](https://github.com/ggml-org/llama.cpp/pull/34567) [SYCL] support add() ut for f16_fp32 to fix the ut crash
- [#34671](https://github.com/ggml-org/llama.cpp/pull/34671) [SYCL] Add to support bf16 in GEMV and support permuted tensors of fp16 and bf16
- [#33609](https://github.com/ggml-org/llama.cpp/pull/33609) [SYCL] add debug var GGML_SYCL_ENABLE_COMMU_FAST to disable commu_fast method in -sm tensor case
- [#30181](https://github.com/ggml-org/llama.cpp/pull/30181) opencl: optimization and enhancement on dp4a MoE GEMMs, MoE on the Adreno 850, f16/bf16 experts
- [#35153](https://github.com/ggml-org/llama.cpp/pull/35153) muse-glimmer : support Glimmer 1.5 vision and video (mtmd + converter)
- [#35094](https://github.com/ggml-org/llama.cpp/pull/35094) ggml-hip : compress the embedded device code by default
- [#35140](https://github.com/ggml-org/llama.cpp/pull/35140) release : disable Ubuntu ROCm and revert HIP compression
- [#35138](https://github.com/ggml-org/llama.cpp/pull/35138) tests: fix CI, count overtaking requests in the KV preemption test
- [#33562](https://github.com/ggml-org/llama.cpp/pull/33562) server : pause and recompute a request when the unified KV cache is full
- [#35070](https://github.com/ggml-org/llama.cpp/pull/35070) llama : move create_memory into the model classes
- [#27470](https://github.com/ggml-org/llama.cpp/pull/27470) SVE porting of q4_k gemv kernel
- [#32741](https://github.com/ggml-org/llama.cpp/pull/32741) CUDA/HIP: optimize the masking kernel for sparse tile fattn and tune for RDNA3/4 and CDNA1
- [#35125](https://github.com/ggml-org/llama.cpp/pull/35125) tests: fix CI, wait for the loaded status in the SSE test
- [#34145](https://github.com/ggml-org/llama.cpp/pull/34145) Delay recording graph until it is likely to pay off
- [#35116](https://github.com/ggml-org/llama.cpp/pull/35116) tests: fix CI, wait for the server log before checking its tags
- [#31677](https://github.com/ggml-org/llama.cpp/pull/31677) ggml: prefix SpacemiT vendor instructions
- [#34390](https://github.com/ggml-org/llama.cpp/pull/34390) ggml : add SpacemiT IME2 support for F8_E4M3
- [#34577](https://github.com/ggml-org/llama.cpp/pull/34577) moe-cache : decide the in-graph lookup after the experts are pinned
- [#34472](https://github.com/ggml-org/llama.cpp/pull/34472) ggml-cpu : tiled VNNI microkernel - broadcast weights/scales
- [#34863](https://github.com/ggml-org/llama.cpp/pull/34863) llama : do not share compute buffers with split mode tensor
- [#35114](https://github.com/ggml-org/llama.cpp/pull/35114) jinja : do not consume member numerics as float
- [#35076](https://github.com/ggml-org/llama.cpp/pull/35076) models : validate T5 decoder layer count before allocation
- [#34822](https://github.com/ggml-org/llama.cpp/pull/34822) metal : more rows a simdgroup for k-quant MUL_MAT_ID mat-vec, two row groups for q5_K rows of 512
- [#35107](https://github.com/ggml-org/llama.cpp/pull/35107) tests: fix CI, run test_share_prompt without op offload
- [#35108](https://github.com/ggml-org/llama.cpp/pull/35108) ui: widen the gap under sidebar conversation group headings
- [#34895](https://github.com/ggml-org/llama.cpp/pull/34895) sycl: leave the XMX mat-vec kernels out of AOT builds without Xe2 dpas
- [#31512](https://github.com/ggml-org/llama.cpp/pull/31512) TQ1_0 and TQ2_0 support for CUDA backend
- [#35099](https://github.com/ggml-org/llama.cpp/pull/35099) jinja : fix dictsort to return list of tuples
- [#34373](https://github.com/ggml-org/llama.cpp/pull/34373) [SYCL] Replace deprecated functions/forms with SYCL 2020 alternative
- [#35075](https://github.com/ggml-org/llama.cpp/pull/35075) tests : split test-backend-ops into one file per op group
- [#35086](https://github.com/ggml-org/llama.cpp/pull/35086) ci : try to bump the test-backend-ops workers
- [#35060](https://github.com/ggml-org/llama.cpp/pull/35060) vocab : default clean_spaces to false for exaone-moe
- [#35051](https://github.com/ggml-org/llama.cpp/pull/35051) common : reduce compile time of arg.cpp
- [#35087](https://github.com/ggml-org/llama.cpp/pull/35087) ui: demo videos carry the page's sound
- [#34983](https://github.com/ggml-org/llama.cpp/pull/34983) vocab : add byte fallback path to ugm tokenizer
- [#35082](https://github.com/ggml-org/llama.cpp/pull/35082) ui: keep the share dialog to the Hugging Face sign-in
- [#34462](https://github.com/ggml-org/llama.cpp/pull/34462) llama : separate the NextN hidden state width from n_embd_out
- [#34843](https://github.com/ggml-org/llama.cpp/pull/34843) hrx: statically link runtime and Loom compiler from source
- [#34244](https://github.com/ggml-org/llama.cpp/pull/34244) ggml(HRX): NORM, ROPE, GET_ROWS, SOFTMAX
- [#35014](https://github.com/ggml-org/llama.cpp/pull/35014) vulkan: disable shader compiler IR consistency checks
- [#34637](https://github.com/ggml-org/llama.cpp/pull/34637) hexagon: retry on dspqueue_peek errors instead of exiting main thread
- [#34979](https://github.com/ggml-org/llama.cpp/pull/34979) opencl : update Adreno binary kernel library for Windows to 0.0.16
- [#32210](https://github.com/ggml-org/llama.cpp/pull/32210) opencl : add CONV_3D support
- [#33019](https://github.com/ggml-org/llama.cpp/pull/33019) CUDA: split gate and up weight reads for small-k MMVQ

#### 🐛 New Issues
- [#35067](https://github.com/ggml-org/llama.cpp/issues/35067) Eval bug: Vulkan coopmat1 FLASH_ATTN_EXT flip path gives wrong results (-FLT_MAX) for partial KV tiles since #33800 `bug-unconfirmed` 💬3
- [#35091](https://github.com/ggml-org/llama.cpp/issues/35091) Compile bug: __builtin_ia32_sttilecfg (__config) `bug-unconfirmed` 💬1
- [#35137](https://github.com/ggml-org/llama.cpp/issues/35137) Misc. bug: [ROCm] ~42% token generation regression introduced by PR #34202 (build b13338) `bug-unconfirmed` 💬2
- [#35080](https://github.com/ggml-org/llama.cpp/issues/35080) Compile bug: Release ubuntu-24-rocm fails to link libggml-hip.so (R_X86_64_PC32 out of range) since #33180 💬2
- [#35061](https://github.com/ggml-org/llama.cpp/issues/35061) Misc. bug: Slot prompt-cache saves stall in cudaHostRegister for hundreds of milliseconds `bug-unconfirmed` 💬2
- [#35136](https://github.com/ggml-org/llama.cpp/issues/35136) Feature Request: Vulkan: f32 accumulation for cooperative-matrix conv kernels when the output is f32 💬1
- [#35119](https://github.com/ggml-org/llama.cpp/issues/35119) Compile bug: Compiling llama.cpp with vulkan+zendnn backends results in "failed to set dynamic section sizes: bad value" linker error `bug-unconfirmed` 💬1
- [#35130](https://github.com/ggml-org/llama.cpp/issues/35130) Support two-value options (e.g. --control-vector-layer-range) in --models-preset 💬1
- [#35079](https://github.com/ggml-org/llama.cpp/issues/35079) Misc. bug: server-cuda CI test_share_prompt aborts with 'unexpected graph reallocation' since #32358 💬1
- [#35129](https://github.com/ggml-org/llama.cpp/issues/35129) Eval bug: Mistral 5 Nano Flash Attention Multi tilt bug on ROCm after ubatch 64 `bug-unconfirmed` 💬1
- [#35059](https://github.com/ggml-org/llama.cpp/issues/35059) hy_v4_flash model load fails: per_layer_token_embd.weight (f8_e4m3) has no scale 💬1
- [#35056](https://github.com/ggml-org/llama.cpp/issues/35056) Misc. bug: Windows x64 CUDA 12.4 release (b13435) fails to detect GPU in `llama-cli --list-devices` `bug-unconfirmed` 💬1
- [#35175](https://github.com/ggml-org/llama.cpp/issues/35175) Eval bug: [regression] CUDA error "too many resources requested for launch" in fused RMSNorm->q8_1 kernel on sm_61 (Pascal), works in build 12991, broken in 13496 `bug-unconfirmed`
- [#35145](https://github.com/ggml-org/llama.cpp/issues/35145) Eval bug: Vulkan coopmat2 matmul with f32 accumulators (large tile) causes intermittent device lost on RTX 5090
- [#35168](https://github.com/ggml-org/llama.cpp/issues/35168) Misc. bug: mtmd can skip the last video frame in Muse-Glimmer 1.5
- [#35158](https://github.com/ggml-org/llama.cpp/issues/35158) Feature: replicate selected attention layers under -sm tensor to skip the post-attention all-reduce on slow links
- [#35157](https://github.com/ggml-org/llama.cpp/issues/35157) -sm tensor over RPC: decode ~20x slower when concurrent requests are at different positions
- [#35156](https://github.com/ggml-org/llama.cpp/issues/35156) Misc. bug: sampling parameters accept out-of-domain values silently (proposal for explicit input-domain guardrails)
- [#35141](https://github.com/ggml-org/llama.cpp/issues/35141) MTP on Metal: default `-ub 2048` is erratic (4.7-18.5 tok/s, occasional Metal compute error); `-ub 256` gives stable 19-23 tok/s on an M4 Pro 24 GB
- [#35127](https://github.com/ggml-org/llama.cpp/issues/35127) Feature Request: HIP: launch independent kernels with hipExtAnyOrderLaunch during decode
- [#35126](https://github.com/ggml-org/llama.cpp/issues/35126) Feature Request: HIP: use MMQ for Q6_K at all batch sizes on RDNA3.5
- [#35115](https://github.com/ggml-org/llama.cpp/issues/35115) Eval bug: GGML_ASSERT in CPU MUL_MAT_ID (expert id out of range) with --n-cpu-moe on MoE models `bug-unconfirmed`
- [#35111](https://github.com/ggml-org/llama.cpp/issues/35111) HIP: dedicated RDNA 4 kernel for F16/BF16 mat-vec at ncols_dst == 1
- [#35088](https://github.com/ggml-org/llama.cpp/issues/35088) Non-object tool call arguments cause HTTP 500 Jinja exception

#### 🔒 Closed Issues
- [#8795](https://github.com/ggml-org/llama.cpp/issues/8795) Feature Request: Support Zyphra/Zamba2-2.7B
- [#31585](https://github.com/ggml-org/llama.cpp/issues/31585) Eval bug: granite_swa: per-layer RoPE theta (layer_rope_theta) is ignored
- [#29310](https://github.com/ggml-org/llama.cpp/issues/29310) Feature Request: Enable coopmat1 for vulkan on Intel Arrow lake processors in Linux
- [#31007](https://github.com/ggml-org/llama.cpp/issues/31007) Compile bug: Compilation fails with older glibc.
- [#31551](https://github.com/ggml-org/llama.cpp/issues/31551) llama : add dense FFN support for Qwen3Next (Qwen3.5/3.8-27B dense) and fix SIGFPE when n_expert_used == 0
- [#34370](https://github.com/ggml-org/llama.cpp/issues/34370) Feature Request: [SYCL] Replace deprecated functions/forms with SYCL 2020 alternative
- [#35080](https://github.com/ggml-org/llama.cpp/issues/35080) Compile bug: Release ubuntu-24-rocm fails to link libggml-hip.so (R_X86_64_PC32 out of range) since #33180
- [#31573](https://github.com/ggml-org/llama.cpp/issues/31573) /slots publishes per-request token counts that reveal what a local tool-using agent did; options to limit it
- [#34831](https://github.com/ggml-org/llama.cpp/issues/34831) Misc. bug: Performance regression with shared compute buffers (#34202) – MTP + multi-GPU tensor split ROCm 10.2
- [#34006](https://github.com/ggml-org/llama.cpp/issues/34006) mtmd video: buffer input >4 GB fails on Windows - single fwrite hits the CRT 32-bit limit (ERROR_INVALID_PARAMETER), ffprobe receives 0 bytes
- [#34395](https://github.com/ggml-org/llama.cpp/issues/34395) Misc. bug: llama serve crashes when starting with --embedding or --embeddings

### Ollama (`ollama/ollama`)

**Stars:** 190,656 · **Open issues:** 5,244 · **Last push:** 1h ago

On December 19, 2026, Ollama saw no new releases, but several key pull requests were merged, notably the addition of NemoChonk (Mistral 5) with quantized trunk import in PR #20649 and a fix for headless Linux sign-in compatibility in PR #20662. Additionally, PR #20590 addressed block drafting behind a lone verification, enhancing the mlxrunner functionality. Among the newly reported issues, #20671 highlighted a problem with unquoted autostart paths on Windows, leading to user confusion at login, while #20655 raised concerns about intermittent CUDA crashes on RTX 5060 laptops. Overall, it was a day of incremental improvements and emerging concerns without major releases.

#### ✅ Merged PRs
- [#20662](https://github.com/ollama/ollama/pull/20662) cmd: skip opening a browser for signin on headless Linux
- [#20649](https://github.com/ollama/ollama/pull/20649) mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import
- [#20590](https://github.com/ollama/ollama/pull/20590) mlxrunner: draft the next block behind a lone verification

#### 🐛 New Issues
- [#20671](https://github.com/ollama/ollama/issues/20671) Unquoted autostart path on Windows (CWE-428) causes "How do you want to open this file?" at login `bug` 💬2
- [#20669](https://github.com/ollama/ollama/issues/20669) Qwen3.8:27b-mlx no longer works on 24gb Macbook `bug` 💬2
- [#20654](https://github.com/ollama/ollama/issues/20654) Error: prediction aborted, token repeat limit reached `bug` 💬1
- [#20655](https://github.com/ollama/ollama/issues/20655) Intermittent CUDA crash in `fattn-mma-f16.cuh` on RTX 5060 Laptop; `OLLAMA_FLASH_ATTENTION=0` does not reliably disable flash attention `bug` 💬1
- [#20666](https://github.com/ollama/ollama/issues/20666) Windows uninstaller (unins000.exe) never finishes: repeats taskkill + `timeout 5` hundreds of times ([UninstallRun] entries lack RunOnceId) `bug`

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,294 · **Open issues:** 6,307 · **Last push:** <1h ago

On December 19, 2026, LiteLLM released version v1.116.0-dev.1, which includes an update to the usage ranking of the Top agents list based on selected metrics. There were also several important merges, notably the addition of Claude subscription routing and account failover in PR #59837, as well as enhancements in cost-map functionalities with new providers like wandb Qwen4-35B-A3B and DeepSeek-V4.1-Flash-1214. Additionally, a significant bug was reported (#59701) regarding a ModelNotMappedError in litellm/utils.py, which underscores ongoing challenges in model configuration. Overall, the day included noteworthy updates and fixes while also highlighting areas needing attention.

#### 🚀 New Releases
- [v1.116.0-dev.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-dev.1) v1.116.0-dev.1
- [v1.115.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.115.0-rc.2) v1.115.0-rc.2
- [v1.114.1](https://github.com/BerriAI/litellm/releases/tag/v1.114.1) v1.114.1
- [v1.113.7](https://github.com/BerriAI/litellm/releases/tag/v1.113.7) v1.113.7
- [v1.112.9](https://github.com/BerriAI/litellm/releases/tag/v1.112.9) v1.112.9
- [v1.108.33](https://github.com/BerriAI/litellm/releases/tag/v1.108.33) 1.108.33 (LTS)

#### ✅ Merged PRs
- [#59834](https://github.com/BerriAI/litellm/pull/59834) feat(cost-map): add runwayml muse_image_2
- [#59837](https://github.com/BerriAI/litellm/pull/59837) feat(anthropic): add Claude subscription routing and account failover
- [#59097](https://github.com/BerriAI/litellm/pull/59097) fix(guardrails): replace NUL with a space in the guard_input sent to CrowdStrike AIDR
- [#59841](https://github.com/BerriAI/litellm/pull/59841) test(mcp): trust each local OAuth server only in its own test
- [#59601](https://github.com/BerriAI/litellm/pull/59601) feat(cost-map): write typed config objects onto the chat rows of the typed providers
- [#59204](https://github.com/BerriAI/litellm/pull/59204) feat(otel): set the Arize AX project per virtual key on OTel v2
- [#59833](https://github.com/BerriAI/litellm/pull/59833) feat(cost-map): add wandb Qwen4-35B-A3B and DeepSeek-V4.1-Flash-1214
- [#59831](https://github.com/BerriAI/litellm/pull/59831) refactor(cost-map): keep only a config object's own keys on the model and provider configs
- [#59490](https://github.com/BerriAI/litellm/pull/59490) fix(ui): hide the guardrail risk badge when no score exists and show it on blocked rows
- [#59838](https://github.com/BerriAI/litellm/pull/59838) feat(proxy)!: gate spend reconciliation and prompt cache alerts behind per-feature experimental flags (1.115)
- [#59822](https://github.com/BerriAI/litellm/pull/59822) feat(proxy)!: gate spend reconciliation and prompt cache alerts behind per-feature experimental flags (1.114)
- [#59817](https://github.com/BerriAI/litellm/pull/59817) feat(proxy)!: gate spend reconciliation and prompt cache alerts behind per-feature experimental flags
- [#58400](https://github.com/BerriAI/litellm/pull/58400) fix(bedrock): send a Converse body on converse_like for models that default to native Chat Completions
- [#59612](https://github.com/BerriAI/litellm/pull/59612) fix(vertex_ai): treat a streamed usageMetadata without token counts as no usage yet
- [#59827](https://github.com/BerriAI/litellm/pull/59827) refactor(gemini): read version-gated behavior from gemini_ cost map flags (backport #59507 to lts/1.108.x)
- [#59826](https://github.com/BerriAI/litellm/pull/59826) refactor(gemini): read version-gated behavior from gemini_ cost map flags (backport #59507, #59522 to rc/1.115.0)
- [#59821](https://github.com/BerriAI/litellm/pull/59821) fix(router): accept a numeric workspace_id in litellm_params again
- [#59825](https://github.com/BerriAI/litellm/pull/59825) fix(cost-map): point azure gpt-image-1-mini and gpt-image-1.5 at gpt-image-2.6-flare as successor
- [#59828](https://github.com/BerriAI/litellm/pull/59828) chore: bump versions on stable/1.114.x
- [#59804](https://github.com/BerriAI/litellm/pull/59804) fix(proxy): restore per-model limits on customer creation (rc/1.115.0)
- [#59605](https://github.com/BerriAI/litellm/pull/59605) refactor(gemini): read version-gated behavior from gemini_ cost map flags (backport #59507, #59522 to stable/1.114.x)
- [#59809](https://github.com/BerriAI/litellm/pull/59809) fix(scim): backport opt-in Entra user ID mapping to 1.114.x (#59721)
- [#57899](https://github.com/BerriAI/litellm/pull/57899) fix(agents): open team-granted agent details from the dashboard under default deny
- [#59602](https://github.com/BerriAI/litellm/pull/59602) chore(cost-map): write the gemini_ behavior flags on the existing Gemini rows
- [#59819](https://github.com/BerriAI/litellm/pull/59819) refactor(scim): configure userName through attribute_mapping
- [#59600](https://github.com/BerriAI/litellm/pull/59600) feat(cost-map): read typed config objects on cost map rows in the model info lookup
- [#59721](https://github.com/BerriAI/litellm/pull/59721) fix(scim): allow using the LiteLLM user ID as userName for Entra
- [#59803](https://github.com/BerriAI/litellm/pull/59803) fix(proxy): restore per-model limits on customer creation (stable/1.114.x)
- [#59629](https://github.com/BerriAI/litellm/pull/59629) fix(proxy): answer 429 when a cross-group fallback finds no deployment left
- [#58994](https://github.com/BerriAI/litellm/pull/58994) fix(databricks): forward Claude Code's per-turn effort betas on /v1/messages
- [#59717](https://github.com/BerriAI/litellm/pull/59717) fix(responses): complete an Anthropic web search whose result arrives a response later
- [#59718](https://github.com/BerriAI/litellm/pull/59718) fix(mcp): sign tools/list with the JWT signer only where it is enabled
- [#59801](https://github.com/BerriAI/litellm/pull/59801) fix(proxy): keep GET /model/info serving when a deployment's model_info mode is not a string
- [#59020](https://github.com/BerriAI/litellm/pull/59020) feat(vertex_ai): add gemini-decision-2 to the decisions api
- [#59747](https://github.com/BerriAI/litellm/pull/59747) fix(cli): percent-encode ? and # in credential names on get and delete
- [#59799](https://github.com/BerriAI/litellm/pull/59799) feat(cost-map): add fal_ai Seedance 2.6 video rows
- [#59775](https://github.com/BerriAI/litellm/pull/59775) fix(images): accept a string deployment timeout on image generation and edit
- [#59761](https://github.com/BerriAI/litellm/pull/59761) fix(responses): send empty tool call arguments as valid JSON to chat completions providers
- [#59787](https://github.com/BerriAI/litellm/pull/59787) docs(e2e): the Claude Code matrix populator runs in a Devin automation, not on Render
- [#59773](https://github.com/BerriAI/litellm/pull/59773) fix(huggingface): bill the registered price for TEI rerank
- [#59802](https://github.com/BerriAI/litellm/pull/59802) test(integration): expect the billed free rates on the model info listing of a fill-rule deployment
- [#59791](https://github.com/BerriAI/litellm/pull/59791) fix(guardrails): load a UTF-8 banned keywords file the locale encoding cannot decode
- [#56623](https://github.com/BerriAI/litellm/pull/56623) feat(proxy): option to refuse startup when a configured guardrail fails to initialize
- [#59735](https://github.com/BerriAI/litellm/pull/59735) fix(responses): return 400 for a web_search_call input item that fails validation
- [#59794](https://github.com/BerriAI/litellm/pull/59794) feat(cost-map): add runwayml Seedance 2.6, Krea Image 3, and two Fish Audio models
- [#59797](https://github.com/BerriAI/litellm/pull/59797) fix(router): route sync text_completion through deployment selection, retries, and fallbacks
- [#59756](https://github.com/BerriAI/litellm/pull/59756) fix(guardrails): extract embedding input text for guardrail messages
- [#59772](https://github.com/BerriAI/litellm/pull/59772) fix(vertex_ai): accept boolean sub-schemas in Gemini tool and response schemas
- [#59763](https://github.com/BerriAI/litellm/pull/59763) fix(gemini): send empty args for tool calls that have no arguments
- [#59796](https://github.com/BerriAI/litellm/pull/59796) feat(cost-map): add github_copilot/gemini-helium and move kimi-latest to kimi-k3.1-pro
- [#59732](https://github.com/BerriAI/litellm/pull/59732) fix(token_counter): count assistant refusal content parts
- [#59767](https://github.com/BerriAI/litellm/pull/59767) fix(proxy): trim credential names on create and encode them in dashboard routes
- [#59211](https://github.com/BerriAI/litellm/pull/59211) fix(ui): page through every Guardrails Monitor log run
- [#59165](https://github.com/BerriAI/litellm/pull/59165) fix(azure): forward service_tier on chat completions for OpenAI models
- [#59798](https://github.com/BerriAI/litellm/pull/59798) fix(proxy): accept per-model tpm and rpm limits on /customer/new again
- [#59764](https://github.com/BerriAI/litellm/pull/59764) fix(databricks): keep tool calls when the response message has no content key
- [#59713](https://github.com/BerriAI/litellm/pull/59713) fix(router): cool down a deployment on a pass-through 429
- [#59739](https://github.com/BerriAI/litellm/pull/59739) fix(langsmith): honor fractional LANGSMITH_SAMPLING_RATE values
- [#59771](https://github.com/BerriAI/litellm/pull/59771) fix(proxy): return 404 from /auto_router/session for a caller without an api_key
- [#59768](https://github.com/BerriAI/litellm/pull/59768) fix(dashscope): send image generation provider params at the top level of parameters
- [#59723](https://github.com/BerriAI/litellm/pull/59723) fix(token_counter): read plain base64 images and raise a clear error for unreachable image URLs
- [#59795](https://github.com/BerriAI/litellm/pull/59795) feat(cost-map): add databricks/databricks-deepseek-v4-1-flash-1214-fast
- [#59730](https://github.com/BerriAI/litellm/pull/59730) fix(utils): honor escaped dots when deleting nested keys
- [#59750](https://github.com/BerriAI/litellm/pull/59750) fix(proxy): reject null team callback variables instead of storing the string None
- [#59738](https://github.com/BerriAI/litellm/pull/59738) fix(budget): project cost for image and tool-call messages in BudgetManager.projected_cost
- [#59729](https://github.com/BerriAI/litellm/pull/59729) fix(guardrails): accept letter regex flags like "i" in custom code guardrail primitives
- [#59746](https://github.com/BerriAI/litellm/pull/59746) fix(openai_like): send embedding extra_body fields as top-level body fields
- [#59762](https://github.com/BerriAI/litellm/pull/59762) fix(proxy): start on a stdout that cannot encode the startup banner
- [#59742](https://github.com/BerriAI/litellm/pull/59742) fix(gradient_ai): stop rejecting max_retries and user on every request
- [#59724](https://github.com/BerriAI/litellm/pull/59724) fix(token_counter): stop upscaling images whose short side is under the high-res limit
- [#59749](https://github.com/BerriAI/litellm/pull/59749) fix(a2a): keep stream out of the JSON-RPC body sent to the agent
- [#59744](https://github.com/BerriAI/litellm/pull/59744) fix(otel): record the cost metric when the cost is 0
- [#59728](https://github.com/BerriAI/litellm/pull/59728) fix(caching): give each Cache its own supported_call_types list
- [#59766](https://github.com/BerriAI/litellm/pull/59766) fix(langfuse_otel): keep non-ASCII input/output unescaped
- [#59733](https://github.com/BerriAI/litellm/pull/59733) fix(mcp): fall back to the server description when mcp_info.description is null or empty
- [#59048](https://github.com/BerriAI/litellm/pull/59048) fix(proxy): let a virtual key retrieve its own managed fine-tuning job
- [#59748](https://github.com/BerriAI/litellm/pull/59748) fix(anthropic): tolerate a streaming text block start without a text field
- [#59741](https://github.com/BerriAI/litellm/pull/59741) fix(guardrails): skip empty entries in the banned keywords list
- [#59481](https://github.com/BerriAI/litellm/pull/59481) fix(ui): make Usage cost, traffic, and request health actionable
- [#59758](https://github.com/BerriAI/litellm/pull/59758) fix(mock): stream mock_tool_calls instead of dropping them
- [#59618](https://github.com/BerriAI/litellm/pull/59618) fix(ollama): send GIF, WebP, and BMP images without requiring Pillow
- [#59710](https://github.com/BerriAI/litellm/pull/59710) fix(router): apply an updated max_parallel_requests without a restart
- [#59755](https://github.com/BerriAI/litellm/pull/59755) fix(gemini): stop repeating /v1beta on transcription when api_base already ends in it
- [#59760](https://github.com/BerriAI/litellm/pull/59760) fix(proxy): return 404 and 400 from tag endpoints instead of wrapping them in a 500
- [#59711](https://github.com/BerriAI/litellm/pull/59711) fix(logging): log the response inside replayed Anthropic Messages streams
- [#59707](https://github.com/BerriAI/litellm/pull/59707) fix(cost-map): turn off explicit caching and logprobs for Gemini Helium and add the early access row
- [#59734](https://github.com/BerriAI/litellm/pull/59734) fix(logging): keep reused callable object callbacks from failing later requests
- [#59752](https://github.com/BerriAI/litellm/pull/59752) fix(responses): accept an empty tool call argument delta on the chat bridge
- [#58959](https://github.com/BerriAI/litellm/pull/58959) refactor(main): move chat provider key, base, and header fallbacks into the provider configs
- [#59719](https://github.com/BerriAI/litellm/pull/59719) fix(router): bill the served fallback when a client hangs up after a mid-stream fallback
- [#59753](https://github.com/BerriAI/litellm/pull/59753) fix(caching): treat explicit cache=None as omitted cache controls
- [#59759](https://github.com/BerriAI/litellm/pull/59759) fix(proxy): send x-litellm-model-id on /v1/audio/transcriptions provider errors
- [#59743](https://github.com/BerriAI/litellm/pull/59743) fix(mlflow): type embedding calls as EMBEDDING spans
- [#59740](https://github.com/BerriAI/litellm/pull/59740) fix(llm_response_utils): expand every multi_tool_use.parallel call in one message
- [#59722](https://github.com/BerriAI/litellm/pull/59722) fix(utils): trim messages for provider-prefixed model names in trim_messages
- [#59731](https://github.com/BerriAI/litellm/pull/59731) fix(client): accept a per-request timeout in HTTPClient.request
- [#59725](https://github.com/BerriAI/litellm/pull/59725) fix(jina_ai): log the request input after an embedding call instead of the builtin input
- [#59726](https://github.com/BerriAI/litellm/pull/59726) fix(bitbucket): send prompt requests to the configured base_url
- [#41408](https://github.com/BerriAI/litellm/pull/41408) feat(gemini-realtime): forward translation_config to Gemini Live setup

#### 🐛 New Issues
- [#59630](https://github.com/BerriAI/litellm/issues/59630) Vertex/Gemini: unsupported reasoning_effort 400 lists a generic value set, not the model's, and suggests drop_params which can't suppress it `llm translation` `domain:llm-translation` `priority:p2` 💬3
- [#59701](https://github.com/BerriAI/litellm/issues/59701) [Bug]: ModelNotMappedError in litellm/utils.py `bug` `llm translation` `domain:unknown` `priority:p2` 💬2
- [#59765](https://github.com/BerriAI/litellm/issues/59765) [Bug]: Azure gpt-6-luna model metadata omits Decisions API endpoint `llm translation` `priority:p3` `domain:spend-budgets` 💬2
- [#59685](https://github.com/BerriAI/litellm/issues/59685) [Bug]: Changing a deployment's max_parallel_requests with /model/update never takes effect until the proxy restarts `llm translation` 💬2
- [#59666](https://github.com/BerriAI/litellm/issues/59666) [Bug]: Combined TPM reservation counts a Responses `input_audio` part's `audio_url` data URL as text (missed by #48865) `bug` `llm translation` `priority:p2` `domain:spend-budgets` 💬2
- [#59670](https://github.com/BerriAI/litellm/issues/59670) Anthropic /v1/messages adapter drops Gemini text-reply thought signatures (no thoughtSignature returned or replayed) `llm translation` `domain:llm-translation` `priority:p2` 💬2
- [#59648](https://github.com/BerriAI/litellm/issues/59648) [Bug]: Vertex AI batches never set in_progress_at, completed_at / failed_at / cancelled_at or request_counts `llm translation` `provider:vertex_ai` `priority:p2` `domain:non-chat-apis` 💬2
- [#59657](https://github.com/BerriAI/litellm/issues/59657) Anthropic /v1/messages adapter drops Gemini thought signatures on replay (bare tool_use.id; normalize_native_messages strips __thought__) `llm translation` `claude code` `domain:llm-translation` `priority:p2` 💬2
- [#59650](https://github.com/BerriAI/litellm/issues/59650) [Bug]: max_fallbacks doesn't limit how many models in one fallback list are tried `bug` `llm translation` `domain:routing` `priority:p2` 💬2
- [#59640](https://github.com/BerriAI/litellm/issues/59640) [Bug]: Responses bridge loses deferred Anthropic web_search results when mixed with client tools, breaking subsequent requests `bug` `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#59676](https://github.com/BerriAI/litellm/issues/59676) [Bug]: Presidio PII masking of a Gemini tool result turns a valid generateContent request into HTTP 500 UnappliableRequestRewrite `llm translation` `domain:guardrails` `priority:p2` 💬1
- [#59684](https://github.com/BerriAI/litellm/issues/59684) [Bug]: Client disconnect after a mid-stream fallback bills the failed primary and drops the fallback's output tokens `llm translation` 💬1
- [#59635](https://github.com/BerriAI/litellm/issues/59635) [Bug]: Anthropic output_config.effort ignores drop_params on the call or deployment `llm translation` `domain:llm-translation` `provider:anthropic` `priority:p2` 💬1
- [#59651](https://github.com/BerriAI/litellm/issues/59651) [Feature]: More detailed validation error message for re-uploading a ZIP in Skill Hub `enhancement` `priority:p3` `domain:agent-gateway` 💬1
- [#59851](https://github.com/BerriAI/litellm/issues/59851) [Bug]: Several proxy routes drop Retry-After on 429 from routing callbacks `llm translation`
- [#59845](https://github.com/BerriAI/litellm/issues/59845) [Bug]: Padded deployment ID drops HTTP response after provider dispatch `llm translation`
- [#59843](https://github.com/BerriAI/litellm/issues/59843) [Bug]: Empty ordered fallback replaces a deployment filter’s 429 and retry delay `llm translation`
- [#59832](https://github.com/BerriAI/litellm/issues/59832) [Bug]: Router pass-through loses a 429 from async_filter_deployments
- [#59820](https://github.com/BerriAI/litellm/issues/59820) [Bug]: Bedrock Converse emits duplicate toolResult IDs across interleaved user text and drops distinct adjacent outputs `llm translation`
- [#59811](https://github.com/BerriAI/litellm/issues/59811) [Bug]: /v1/messages hold-back treats every `message_delta` as the message end: stream stalls, open content block is never closed `llm translation`
- [#59688](https://github.com/BerriAI/litellm/issues/59688) [Bug]: MCP tools/list intermittently fails with "MCP response stream failed" when a sibling session's SSE stream is closed (1.113.1, follow-up of #46229) `priority:p2` `domain:mcp-gateway`
- [#59697](https://github.com/BerriAI/litellm/issues/59697) [Bug]: Session affinity loses the selected deployment for ordered team models `llm translation` `domain:routing` `priority:p2`
- [#59705](https://github.com/BerriAI/litellm/issues/59705) Fix "azure/eu/gpt-6.3-astra" entry in "model_prices_and_context_window.json" `llm translation` `provider:azure` `priority:p2` `domain:spend-budgets`
- [#59720](https://github.com/BerriAI/litellm/issues/59720) [Bug]: websearch_interception on /v1/responses: forced tool_choice breaks the turn (400 for {"type":"web_search"}, empty output for "required") `llm translation` `domain:llm-translation` `priority:p2`
- [#59769](https://github.com/BerriAI/litellm/issues/59769) [Bug]: Severe performance regression after upgrading LiteLLM to v1.114.1 `bug` `priority:p2` `domain:platform`
- [#59778](https://github.com/BerriAI/litellm/issues/59778) [Bug]: Router startup is O(deployments × model_cost size): find_key rebuilds its case-insensitive index after every register_model `llm translation` `priority:p2` `domain:platform`
- [#59784](https://github.com/BerriAI/litellm/issues/59784) [Bug]: Responses by-id operations a provider cannot serve fail as a retried 500 APIConnectionError instead of a 4xx `llm translation` `domain:llm-translation` `priority:p2`
- [#59785](https://github.com/BerriAI/litellm/issues/59785) [Bug]: target_storage files reach the provider as an id it never issued, unless the request is a chat completion to a model named gemini or vertex_ai `llm translation` `priority:p2` `domain:non-chat-apis`
- [#59667](https://github.com/BerriAI/litellm/issues/59667) [Feature]: Allow revoking CLI login when device is lost or stolen `enhancement` `priority:p3` `domain:auth`
- [#59682](https://github.com/BerriAI/litellm/issues/59682) [Bug]: azure_ai Mistral reasoning models drop the first answer text when streaming (content list not unpacked) `llm translation` `domain:llm-translation` `provider:azure_ai` `priority:p2`
- [#59581](https://github.com/BerriAI/litellm/issues/59581) [Bug]: Anthropic Messages silently drops an invalid thinking.type before Chat Completions dispatch `llm translation` `domain:llm-translation` `priority:p2`

#### 🔒 Closed Issues
- [#58292](https://github.com/BerriAI/litellm/issues/58292) [Bug]: Usage stuck on Dec 8th
- [#47340](https://github.com/BerriAI/litellm/issues/47340) tpm_limit never refills with in-memory cache: token window does not roll, only resets on /key/update
- [#54951](https://github.com/BerriAI/litellm/issues/54951) [Bug]: 1.111.0 proxy with DB fails to start on prisma 0.15 (No module named 'prisma.builder') — please backport #54416 to 1.111.x
- [#57987](https://github.com/BerriAI/litellm/issues/57987) [Bug]: /v1/messages to Bedrock keeps generating after the client disconnects (ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0 has no effect)
- [#39615](https://github.com/BerriAI/litellm/issues/39615) [Bug]: BudgetManager.projected_cost crashes on standard non-string message content (vision blocks, null content)
- [#48637](https://github.com/BerriAI/litellm/issues/48637) Databricks tool-only response crashes in resolve_reasoning_and_content with KeyError: content
- [#53684](https://github.com/BerriAI/litellm/issues/53684) [Bug]: Gemini/Vertex tool mapping crashes on boolean sub-schemas (add_object_type: argument of type 'bool' is not iterable)
- [#52849](https://github.com/BerriAI/litellm/issues/52849) [Bug]: MCP tool discovery omits authorization servers when no upstream credential is supplied
- [#41765](https://github.com/BerriAI/litellm/issues/41765) MCP: tools discovery times out — serial list_prompts/list_resources probing of upstreams that don't support them
- [#58967](https://github.com/BerriAI/litellm/issues/58967) [Feature]: Support Vertex AI (vertex_ai/gemini-decision-2) on /v1/decisions and /v1/systemone
- [#43156](https://github.com/BerriAI/litellm/issues/43156) Gemini tool translate maps empty arguments="" to args={"type":"object"} instead of {}
- [#52526](https://github.com/BerriAI/litellm/issues/52526) [Bug]: resize_image_high_res upscales images whose short side is already under the limit, inflating high-detail image token counts
- [#44559](https://github.com/BerriAI/litellm/issues/44559) [Bug]: OTel cost metric is not recorded when the cost is 0
- [#40069](https://github.com/BerriAI/litellm/issues/40069) [Bug]: Chat provider bridge raises ValueError on empty function_call_arguments.delta (should be no-op)
- [#45238](https://github.com/BerriAI/litellm/issues/45238) [Bug]: Explicit cache=None raises AttributeError when deriving a cache key
- [#43155](https://github.com/BerriAI/litellm/issues/43155) _handle_invalid_parallel_tool_calls shift off-by-one leaves leftover multi_tool_use.parallel
- [#54435](https://github.com/BerriAI/litellm/issues/54435) [Bug]: _sync_guardrail_info_to_logging_obj costs O(N³) per request and blocks the event loop when a guardrail records many entries
- [#54369](https://github.com/BerriAI/litellm/issues/54369) [Bug]: `import litellm` can crash with "cannot import name 'LoggerContext' from partially initialized module" when the cost-map fetch fails at import (1.105.3)
- [#48719](https://github.com/BerriAI/litellm/issues/48719) [Bug]: OpenTelemetry set_attributes still fails on responses without .get() (DecisionsResponse, MCP CallToolResult, list)
- [#47796](https://github.com/BerriAI/litellm/issues/47796) [Bug]: rerank response transform drops the provider's usage block, so a provider-reported cost becomes a fake 0.0
- [#52362](https://github.com/BerriAI/litellm/issues/52362) [Bug]: Budget reservation is never released when a streamed request is abandoned before any output text, so the key spend counter drifts above DB spend and keys get false `budget_exceeded`
- [#40369](https://github.com/BerriAI/litellm/issues/40369) [Bug]: `serialize_tool_call_arguments` defaults to `""`, producing invalid-JSON tool call arguments
- [#45975](https://github.com/BerriAI/litellm/issues/45975) [Bug]: rerank on the huggingface provider (TEI) always costs $0, configured input_cost_per_query is ignored
- [#45239](https://github.com/BerriAI/litellm/issues/45239) [Bug]: Shared guardrail message extraction returns no text for embedding inputs
- [#50873](https://github.com/BerriAI/litellm/issues/50873) [Bug]: CustomCodeExecutionError in litellm/proxy/guardrails/guardrail_hooks/custom_code/custom_code_guardrail.py
- [#52974](https://github.com/BerriAI/litellm/issues/52974) [Bug]: LANGSMITH_SAMPLING_RATE ignores fractional values (isdigit check), traces 100% of requests
- [#54996](https://github.com/BerriAI/litellm/issues/54996) [Bug]: JSON openai_like providers send embedding extra params as a literal extra_body key
- [#56582](https://github.com/BerriAI/litellm/issues/56582) [Bug]: Every gradient_ai request through the proxy fails with "does not support parameter 'max_retries'"
- [#42366](https://github.com/BerriAI/litellm/issues/42366) [Bug]: Proxy exits at startup on Windows when stdout is not UTF-8 — the "ASCII banner" is not ASCII
- [#44915](https://github.com/BerriAI/litellm/issues/44915) [Bug]: Cache instances share the default supported_call_types list
- [#40689](https://github.com/BerriAI/litellm/issues/40689) [Bug]: anthropic streaming: chunk_parser KeyError 'text' when content_block_start omits text field (non-compliant upstreams)
- [#59526](https://github.com/BerriAI/litellm/issues/59526) [Bug]: Web-search-only Messages streams fail in the success logging worker
- [#44549](https://github.com/BerriAI/litellm/issues/44549) [Bug]: Gemini transcription repeats /v1beta when the deployment api_base already carries it (404)
- [#46431](https://github.com/BerriAI/litellm/issues/46431) fix(proxy): /tag/info returns 500 for missing tags and /tag/update wipes unset fields
- [#51976](https://github.com/BerriAI/litellm/issues/51976) [Bug]: /v1/audio/transcriptions 5xx error response is missing x-litellm-model-id header (present on /v1/chat/completions)
- [#50639](https://github.com/BerriAI/litellm/issues/50639) [Bug]: trim_messages does not trim when the model name has a provider prefix such as openai/ or anthropic/
- [#50158](https://github.com/BerriAI/litellm/issues/50158) BitBucket prompt store ignores the configured `base_url` and always calls `api.bitbucket.org`
- [#56669](https://github.com/BerriAI/litellm/issues/56669) [Bug]: Proxy /v1/models endpoint returns duplicate model entries when multiple deployment aliases share the same model_name
- [#50851](https://github.com/BerriAI/litellm/issues/50851) [Bug]: Configure test image in litellm-helm chart values
- [#54170](https://github.com/BerriAI/litellm/issues/54170) [Bug]: v3 rate limiter: TPM reservation subtracted twice when a request fails once and then succeeds (retry / order failover / fallback)
- [#53814](https://github.com/BerriAI/litellm/issues/53814) [Bug]: /v1/messages input guardrails replace tool names over 64 chars with the truncated name, and it is never restored
- [#48576](https://github.com/BerriAI/litellm/issues/48576) [Docs] `general_settings.require_key_mcp_access_defined` is not documented or declared
- [#47824](https://github.com/BerriAI/litellm/issues/47824) [Bug]: AsyncHTTPHandler.post resends the request after ConnectError/RemoteProtocolError even with max_retries=0
- [#52043](https://github.com/BerriAI/litellm/issues/52043) [Bug]: proxy prices vertex_location: global deployments as us-central1 on /v1/messages, /v1/responses, streamed chat and cache hits, so the regional uplift is billed
- [#55171](https://github.com/BerriAI/litellm/issues/55171) [Bug]: MCP elicitation relay fails on Streamable HTTP endpoints (`/{server}/mcp`, `/mcp`) — "Downstream client has not advertised elicitation support" although the client did
- [#52588](https://github.com/BerriAI/litellm/issues/52588) Proxy shutdown leaves s3_v2 callback queues undrained
- [#57194](https://github.com/BerriAI/litellm/issues/57194) [Bug]: A2A OTel spans mark a failed task OK, log message/stream as not streaming, and send no traceparent to the agent
- [#58333](https://github.com/BerriAI/litellm/issues/58333) [Bug]: open_sse_before_first_byte returns plain StreamingResponse, leaking upstream LLM task/stream on client disconnect
- [#49223](https://github.com/BerriAI/litellm/issues/49223) [Bug]: MCP true_passthrough: expired upstream OAuth token returns 200 with empty tools/list instead of 401, so clients never refresh
- [#42678](https://github.com/BerriAI/litellm/issues/42678) Atlassian MCP: dcr_bridge fails — mcp.atlassian.com DCR clients not recognized by id.atlassian.com
- [#53356](https://github.com/BerriAI/litellm/issues/53356) [Bug]: lite credentials get/delete do not encode the name, so ? or # target another credential
- [#56252](https://github.com/BerriAI/litellm/issues/56252) [Bug]: image generation/edit fail when a deployment's timeout is a string ("300" or ""), as saved by the UI
- [#47775](https://github.com/BerriAI/litellm/issues/47775) [Bug]: Router.text_completion (sync) sends the model_name alias to the provider and skips retries/fallbacks
- [#55463](https://github.com/BerriAI/litellm/issues/55463) [Bug]: `/v1/responses` returns 500 instead of 4xx for a `web_search_call` missing id
- [#48796](https://github.com/BerriAI/litellm/issues/48796) [Bug]: token_counter rejects assistant refusal content parts
- [#46598](https://github.com/BerriAI/litellm/issues/46598) [Bug]: credentials with surrounding whitespace in the name cannot be deleted or updated
- [#43128](https://github.com/BerriAI/litellm/issues/43128) [Bug]: Databricks chat response missing content raises APIConnectionError
- [#56475](https://github.com/BerriAI/litellm/issues/56475) [Bug]: Escaped dotted keys work for get_nested_value but not delete_nested_value or delete_nested_values
- [#43207](https://github.com/BerriAI/litellm/issues/43207) [Bug]: DashScope image generation nests provider params under `parameters.extra_body`, so `watermark` / `negative_prompt` / `seed` / `prompt_extend` are silently ignored
- [#43805](https://github.com/BerriAI/litellm/issues/43805) [Bug]: `ValueError: not enough values to unpack` in `get_image_dimensions` on failed URL fetches and raw base64 strings
- [#43549](https://github.com/BerriAI/litellm/issues/43549) [Bug]: langfuse_otel stores non-ASCII input/output as \uXXXX escapes
- [#43619](https://github.com/BerriAI/litellm/issues/43619) [Bug]: MCP server list returns null description after update
- [#59685](https://github.com/BerriAI/litellm/issues/59685) [Bug]: Changing a deployment's max_parallel_requests with /model/update never takes effect until the proxy restarts
- [#53725](https://github.com/BerriAI/litellm/issues/53725) [Bug]: mock_tool_calls is dropped when stream=True
- [#55128](https://github.com/BerriAI/litellm/issues/55128) [Bug]: Reusing an async callable callback breaks subsequent SDK requests
- [#41535](https://github.com/BerriAI/litellm/issues/41535) [Bug]: /v1/realtime drops translation config for gemini-3.5-live-translate-preview, model streams silence
- [#46167](https://github.com/BerriAI/litellm/issues/46167) MLflow span typing never matches embedding calls (`call_type == "embeddings"`)
- [#53522](https://github.com/BerriAI/litellm/issues/53522) [Bug] Generic HTTP client rejects per-request timeout overrides
- [#54113](https://github.com/BerriAI/litellm/issues/54113) [Bug]: /v1/messages non-streaming returns empty content for openai/ provider models (streaming and /v1/chat/completions work)
- [#55895](https://github.com/BerriAI/litellm/issues/55895) Two accounts with the same proxy_admin role see different Create Key pages - one is forced to pick a team, the other is not
- [#55685](https://github.com/BerriAI/litellm/issues/55685) [Bug]: responses() with Gemini fails with "Missing corresponding tool call" when a tool output arrives after a later model turn (async/background tool results)
- [#55681](https://github.com/BerriAI/litellm/issues/55681) [Bug]: azure_ai image embeddings omit `model`, so Azure AI Foundry returns 404 DeploymentNotFound
- [#50748](https://github.com/BerriAI/litellm/issues/50748) Bundled tiktoken rank files have CRLF line endings in the 1.102.0 win_amd64 wheel, fail tiktoken's hash check and force a network download at import
- [#51404](https://github.com/BerriAI/litellm/issues/51404) [Bug]: Native Gemini generateContent route never puts a failed deployment into cooldown (model_info not passed to logging)
- [#51352](https://github.com/BerriAI/litellm/issues/51352) [Bug]: Cost map guard calls the old helper path after the repository move
- [#53685](https://github.com/BerriAI/litellm/issues/53685) [Bug]: Gemini/Vertex tool schema with anyOf of required-only branches loses properties; Google 400 'required[0]: property is not defined'
- [#55034](https://github.com/BerriAI/litellm/issues/55034) [Bug]: Streaming /v1/messages holds message_start until the first content event arrives
- [#53031](https://github.com/BerriAI/litellm/issues/53031) [Bug]: Gemini tool schema conversion forwards unsupported JSON Schema keywords (uniqueItems etc.) and 400s
- [#56459](https://github.com/BerriAI/litellm/issues/56459) [Bug]: Proxy returns 500 on every request with FastAPI 0.165 - TypeError: get_logger() takes 1 positional argument (telemetry/_asgi.py)
- [#59640](https://github.com/BerriAI/litellm/issues/59640) [Bug]: Responses bridge loses deferred Anthropic web_search results when mixed with client tools, breaking subsequent requests
- [#59561](https://github.com/BerriAI/litellm/issues/59561) [Bug]: MCPJWTSigner signs tools/list for MCP servers even with default_on: false and no key/team attachment
- [#59577](https://github.com/BerriAI/litellm/issues/59577) [Bug]: /vllm pass-through never cools down a deployment, so a rate limited one keeps taking traffic
- [#59156](https://github.com/BerriAI/litellm/issues/59156) [Bug]: Azure GPT-4.1 Chat Completions drops `service_tier` with `drop_params=True`
- [#59684](https://github.com/BerriAI/litellm/issues/59684) [Bug]: Client disconnect after a mid-stream fallback bills the failed primary and drops the fallback's output tokens
- [#50955](https://github.com/BerriAI/litellm/issues/50955) [Bug]: Claude Code discovery advertises claude-router-* IDs that JWT team authorization rejects with 403
- [#51409](https://github.com/BerriAI/litellm/issues/51409) [Bug]: Quiz form submission blocked in iframe due to missing `allow-forms` permission
- [#53134](https://github.com/BerriAI/litellm/issues/53134) [Bug]: DashScope video status requests send the async creation header
- [#57460](https://github.com/BerriAI/litellm/issues/57460) MCP: per-key tool permission check fails open on unexpected errors
- [#59296](https://github.com/BerriAI/litellm/issues/59296) [Bug]: v1.114.0 provider -latest aliases override router_settings.model_group_alias (no opt-out)
- [#59365](https://github.com/BerriAI/litellm/issues/59365) [Bug]: Deployment custom pricing still ignored for vertex_ai/gemini-decision-2 when model_info.id equals the model name (after #55805)

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,628 · **Open issues:** 874 · **Last push:** <1h ago

On December 19, 2026, Unsloth released v0.1.937-beta, introducing the ability to connect 26 apps, including GitHub and Google Workspace, alongside new Christmas and Winter themes. This update also featured over 100 bug fixes, enhanced inference performance by 1.3 times, and preliminary support for Mistral NemoChonk. Significant merged features included improvements to the Studio frontend, with a fix for managing Google Drive pagination and enhancements to chat experiences, such as addressing chat interruptions without duplicates. Notably, a new issue was reported regarding GPU usage on a 3060ti during UI animations, raising concerns about performance inconsistencies at different refresh rates.

#### 🚀 New Releases
- [v0.1.937-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.937-beta) Connect Apps + Christmas Themes 🎄

#### ✅ Merged PRs
- [#24489](https://github.com/unslothai/unsloth/pull/24489) Studio: price NemoChonk's indexer cache, recurrent state and MTP sidecar KV as llama-server allocates them
- [#23031](https://github.com/unslothai/unsloth/pull/23031) Unsloth Studio / Desktop: keep the llama.cpp build a backend switch replaces, so switching back doesn't download it again
- [#24488](https://github.com/unslothai/unsloth/pull/24488) Studio frontend: bump vite to 8.3.8
- [#24486](https://github.com/unslothai/unsloth/pull/24486) Studio: pin the character and assistant editor's title and back button while scrolling
- [#24482](https://github.com/unslothai/unsloth/pull/24482) Studio: re-enable NemoChonk MTP in Auto on llama.cpp builds that carry the MTP indexer cache fix
- [#24464](https://github.com/unslothai/unsloth/pull/24464) Studio: Keep Google Drive pagination available when chat cuts off file lists
- [#24475](https://github.com/unslothai/unsloth/pull/24475) Respect Thinking Off in Qwen4 vision chats
- [#23727](https://github.com/unslothai/unsloth/pull/23727) [Bug] AMD: Unsloth Studio fit badges keep memory free for the OS on APUs, so a "fits" model no longer OOM-kills the desktop
- [#23692](https://github.com/unslothai/unsloth/pull/23692) Unsloth Studio: drop the dark halo behind the new chat greeting on image backgrounds
- [#24479](https://github.com/unslothai/unsloth/pull/24479) Studio: trust a Windows APU's BIOS carve-out on Vulkan, pass one --fit-target, name an update's backend change
- [#24480](https://github.com/unslothai/unsloth/pull/24480) Tests: follow the signed-out connector row through deselect, then Sign in
- [#24396](https://github.com/unslothai/unsloth/pull/24396) Fix CPU startup without Triton in unsloth-cli.py
- [#24484](https://github.com/unslothai/unsloth/pull/24484) Studio: lorebook entries as plain rows divided by lines
- [#24467](https://github.com/unslothai/unsloth/pull/24467) Studio: show Resume without a duplicate Retry alert after a chat interruption
- [#23487](https://github.com/unslothai/unsloth/pull/23487) [Bug] Unsloth Studio / Desktop: onboarding says "No GPU found" on a CPU-torch host that chats on a Vulkan GPU
- [#24478](https://github.com/unslothai/unsloth/pull/24478) Studio: On Device Favorites, reordered by drag like the model picker
- [#24451](https://github.com/unslothai/unsloth/pull/24451) Studio: Resume Dropbox listings and preserve Excel and Word values in chat
- [#24477](https://github.com/unslothai/unsloth/pull/24477) Studio: center the Global HTTPS dot, and open Load multiple models from its label
- [#24465](https://github.com/unslothai/unsloth/pull/24465) Studio: Fix crash when selecting Blender from the MCP menu
- [#24476](https://github.com/unslothai/unsloth/pull/24476) Studio: keep the drafter when the vision projector is incompatible; label n-gram launches
- [#24449](https://github.com/unslothai/unsloth/pull/24449) Studio: Preserve Codex MCP OAuth scopes and resource during import
- [#24454](https://github.com/unslothai/unsloth/pull/24454) chore(studio): install mlx 0.33.0 where it has wheels, else 0.32.5
- [#24402](https://github.com/unslothai/unsloth/pull/24402) Studio: faster model picker, chat switching and GGUF variant listing
- [#24450](https://github.com/unslothai/unsloth/pull/24450) Studio: Let users deselect signed-out apps and clear stale connection status
- [#24361](https://github.com/unslothai/unsloth/pull/24361) Studio Desktop: open file pickers when the Windows app runs as administrator
- [#24448](https://github.com/unslothai/unsloth/pull/24448) Studio: Keep working connections intact during OAuth changes and sign-out
- [#24447](https://github.com/unslothai/unsloth/pull/24447) Studio: Fix blocked sign-in popups for imported MCP apps
- [#24438](https://github.com/unslothai/unsloth/pull/24438) Studio: keep the vector index when a job from the previous embedding model finishes after a switch
- [#24453](https://github.com/unslothai/unsloth/pull/24453) Studio: Keep Telegram topic IDs and prevent partial reads in parallel chats
- [#24426](https://github.com/unslothai/unsloth/pull/24426) Fix browser and web fetch when IPv6 is enabled in Clash
- [#24440](https://github.com/unslothai/unsloth/pull/24440) Studio: keep the replies of a forum thread when web search reads a page
- [#24452](https://github.com/unslothai/unsloth/pull/24452) Studio: Let chat browse beyond the first 100 active Discord threads
- [#24463](https://github.com/unslothai/unsloth/pull/24463) Studio: do not cap a Vulkan iGPU's BIOS carve-out by system RAM
- [#24398](https://github.com/unslothai/unsloth/pull/24398) Release Desktop: announce on Discord after publishing, beside the VirusTotal scan
- [#24397](https://github.com/unslothai/unsloth/pull/24397) Studio: refresh icon on the settings section Reload button
- [#24470](https://github.com/unslothai/unsloth/pull/24470) Studio: Mistral logo for NemoChonk models in the Model hub
- [#24455](https://github.com/unslothai/unsloth/pull/24455) Studio: defer the CUTLASS race until after the load when the RTX 30 Triton int8 check loses
- [#24458](https://github.com/unslothai/unsloth/pull/24458) Train MoE expert LoRA in bfloat16 when float32 adapters would crowd the GPU
- [#24439](https://github.com/unslothai/unsloth/pull/24439) Tests: pass the 16-bit redirect notice helper into the fetched mapper harness and read it as UTF-8
- [#24456](https://github.com/unslothai/unsloth/pull/24456) Studio MiniMax-H3: stop the video decode between chunks after an accepted Stop
- [#24461](https://github.com/unslothai/unsloth/pull/24461) Block CUDA graph buckets: leave packed rows unpadded where flash varlen cannot run
- [#24460](https://github.com/unslothai/unsloth/pull/24460) Packing: force use_cache=False on direct packed forwards so documents stay separate
- [#24459](https://github.com/unslothai/unsloth/pull/24459) Studio GRPO: optional kl_cap setting for the KL cap mode
- [#24457](https://github.com/unslothai/unsloth/pull/24457) Block compile: test Gemma 4 sliding mask flags before the window length
- [#24442](https://github.com/unslothai/unsloth/pull/24442) Studio ROCm Windows: pinned upload ring and MIOpen warm-up for faster first images on integrated GPUs
- [#24444](https://github.com/unslothai/unsloth/pull/24444) Studio GRPO: read ShareGPT value when Arrow fills content with null in mixed chat datasets
- [#24443](https://github.com/unslothai/unsloth/pull/24443) Studio GRPO: grade the final response after reasoning in auto answer extraction
- [#24414](https://github.com/unslothai/unsloth/pull/24414) Studio: keep AMD SDK ROCm wheels off the Z-Image NVIDIA row path and fix its CI tests
- [#24433](https://github.com/unslothai/unsloth/pull/24433) Studio: run MiniMax-H3-Image on the RDNA W8A8 int8 route on gfx1201 (R9700)
- [#24437](https://github.com/unslothai/unsloth/pull/24437) Record the gradient accumulation window patch in the exec literals baseline
- [#24434](https://github.com/unslothai/unsloth/pull/24434) Studio Images: let Stop cancel a request waiting behind another account
- [#24435](https://github.com/unslothai/unsloth/pull/24435) Score the RL / preference reference of a residual LoRA init as the initial model
- [#24441](https://github.com/unslothai/unsloth/pull/24441) Studio: keep tool-call streaming incremental after a Python function repr
- [#24430](https://github.com/unslothai/unsloth/pull/24430) Studio video: skip the VAE and audio decode after an accepted Stop
- [#24436](https://github.com/unslothai/unsloth/pull/24436) Studio: price a user ngram draft depth above 64 in the verify-row reserve
- [#24422](https://github.com/unslothai/unsloth/pull/24422) Studio: render multi-image Z-Image and Qwen-Image-2.1 requests one image per call on two-card loads
- [#24432](https://github.com/unslothai/unsloth/pull/24432) Studio: keep the GPU clocked between Windows CUDA decode submissions, opt-in power-throttling opt-out
- [#24427](https://github.com/unslothai/unsloth/pull/24427) GRPO standby: sleep the vLLM engine once per tool-calling rollout, not once per turn
- [#24411](https://github.com/unslothai/unsloth/pull/24411) Block CUDA graphs: auto mode waits for the checkpoint keep plan under non-reentrant checkpointing
- [#24413](https://github.com/unslothai/unsloth/pull/24413) Studio LTX-2.5: encode the prompt on Windows 8 GB NVIDIA cards with the input table kept on host
- [#24365](https://github.com/unslothai/unsloth/pull/24365) Block CUDA graphs: graph NF4 MoE experts on sm_80 (A100)
- [#24424](https://github.com/unslothai/unsloth/pull/24424) Studio MiniMax-H3: keep grayscale reference videos neutral on PyAV 15.1
- [#24428](https://github.com/unslothai/unsloth/pull/24428) Step on every gradient accumulation window's last batch for length-less dataloaders
- [#24429](https://github.com/unslothai/unsloth/pull/24429) Loader: say once when a -bnb-4bit name loads from a 16-bit repo
- [#24419](https://github.com/unslothai/unsloth/pull/24419) Parallel resume: read bitsandbytes Adam state into AdamWBF16 on the same layout
- [#24405](https://github.com/unslothai/unsloth/pull/24405) Studio: stop MiniMax-H3 video before the next denoiser forward or decode
- [#24423](https://github.com/unslothai/unsloth/pull/24423) Studio: wire the r15 big-ubatch pins, more Auto context and faster Inkling prompts
- [#24420](https://github.com/unslothai/unsloth/pull/24420) Block CUDA graphs auto: let DeepSpeed ZeRO-0/1/2 engines take part like DDP
- [#24408](https://github.com/unslothai/unsloth/pull/24408) Tests: keep the packed static-row and int4 repack GPU tests off ROCm
- [#24415](https://github.com/unslothai/unsloth/pull/24415) Tests: keep the float32 LoRA resume test on an optimizer without bf16 rounding
- [#24417](https://github.com/unslothai/unsloth/pull/24417) CPU: bfloat16 stochastic rounding for torchao / bitsandbytes 8-bit AdamW
- [#24416](https://github.com/unslothai/unsloth/pull/24416) CPU resume: load expert parallel checkpoints by name, not position
- [#24418](https://github.com/unslothai/unsloth/pull/24418) MFU logging: count only in-window attention pairs for sliding-window layers
- [#24385](https://github.com/unslothai/unsloth/pull/24385) Studio: refuse LoRAs on the vendored Ideogram 4.6 pipeline and fix preexisting test failures
- [#24409](https://github.com/unslothai/unsloth/pull/24409) Studio tests: give the speculative mode MLA fixture both MLA head lengths
- [#24412](https://github.com/unslothai/unsloth/pull/24412) Studio: skip Auto MTP for NemoChonk on the b13171-mix-8dc11a8 prebuilt, which crashes on draft-mtp
- [#24382](https://github.com/unslothai/unsloth/pull/24382) Studio ROCm: report a failed image load first, then release its memory before the next load
- [#24401](https://github.com/unslothai/unsloth/pull/24401) Studio tests: give the kv_lora_rank metadata test both MLA head lengths
- [#24379](https://github.com/unslothai/unsloth/pull/24379) Studio: skip the fused fp8 GEMM self-check in the quant probe child on RTX 50
- [#24394](https://github.com/unslothai/unsloth/pull/24394) Studio LTX-2.5 ROCm: keep the connectors on the card for a streamed prompt encode that fits
- [#24390](https://github.com/unslothai/unsloth/pull/24390) Studio: price multi-image text-encoder residency from the card's measured peaks
- [#24403](https://github.com/unslothai/unsloth/pull/24403) Studio: price ngram-mod verify rows so 8 GB cards don't OOM on Qwen3.5-4B
- [#24406](https://github.com/unslothai/unsloth/pull/24406) AdamW4bit: count FSDP2's _StridedShard in the stochastic rounding shard ordinal
- [#24404](https://github.com/unslothai/unsloth/pull/24404) AdamW4bit: decode the CPU optimizer step's 8-bit moments on load
- [#24380](https://github.com/unslothai/unsloth/pull/24380) Studio: render multi-image Z-Image requests one image per call on one NVIDIA card
- [#24376](https://github.com/unslothai/unsloth/pull/24376) Studio tests: stub resetDraftChatSettings in the chat runtime store harnesses
- [#24388](https://github.com/unslothai/unsloth/pull/24388) Studio chat query test: allow the read-only messages:counts lookup
- [#24389](https://github.com/unslothai/unsloth/pull/24389) Studio tests: pin the LTX-2.5 encoder server RSS reading in the partial copy test
- [#24391](https://github.com/unslothai/unsloth/pull/24391) Tests: read the model sources as UTF-8 in the offloaded LoRA adapter test
- [#24386](https://github.com/unslothai/unsloth/pull/24386) Studio tests: accept the attention re-plan anywhere after a tensor downgrade
- [#24387](https://github.com/unslothai/unsloth/pull/24387) Studio tests: skip the MLX guided continuation test when the MLX grammar engine is unavailable
- [#24371](https://github.com/unslothai/unsloth/pull/24371) Studio: step the holiday decorations CSS animations with the 30 fps holiday clock
- [#24378](https://github.com/unslothai/unsloth/pull/24378) Studio tests: reset the archive ingest-failure flag between backend tests
- [#24392](https://github.com/unslothai/unsloth/pull/24392) Block CUDA graphs: copy K/V a graphed block stores into shared_kv_states out of the pool
- [#24381](https://github.com/unslothai/unsloth/pull/24381) Studio tests: follow the Deep Research run settings and attempt-pinned cancel refactor
- [#24369](https://github.com/unslothai/unsloth/pull/24369) Studio H3 video: credit reclaimable mapped pages in the host-RAM render check inside memory-capped containers
- [#24384](https://github.com/unslothai/unsloth/pull/24384) Installers: pin unsloth>=2026.12.11 and unsloth-zoo>=2026.12.9
- [#24375](https://github.com/unslothai/unsloth/pull/24375) Studio: update explicit-key chat test for the per-connection first-token limit
- [#24370](https://github.com/unslothai/unsloth/pull/24370) Studio: let deepseek-flash take images on the built-in DeepSeek connection
- [#24373](https://github.com/unslothai/unsloth/pull/24373) Studio H3 Ref2VA: fold labelled surround reference audio to stereo so the centre channel is kept
- [#21933](https://github.com/unslothai/unsloth/pull/21933) Studio diffusion training: route masked attention to cuDNN on RTX 3090 and H100
- [#24353](https://github.com/unslothai/unsloth/pull/24353) Studio ROCm: refuse a load instead of swapping after a group offload setup OOM on a short host
- [#24377](https://github.com/unslothai/unsloth/pull/24377) Studio: price rank-only DeepSeek GGUFs with the full K/V cache
- [#24372](https://github.com/unslothai/unsloth/pull/24372) Muon: apply eager LoRA-sized stacks with one cast and one foreach add, views by unbind
- [#24344](https://github.com/unslothai/unsloth/pull/24344) Studio H3 video: NFC-normalise native sd.cpp prompts as the image path does
- [#24350](https://github.com/unslothai/unsloth/pull/24350) Studio: stop re-downloading GitHub release lists on slow links and honour the update notification frequency
- [#24357](https://github.com/unslothai/unsloth/pull/24357) Studio: load the named file of a loaded audio.cpp folder instead of keeping its sibling
- [#24360](https://github.com/unslothai/unsloth/pull/24360) Studio: refuse MiniMax-H3 video before the download on hosts below its resolution-free RAM floor
- [#21937](https://github.com/unslothai/unsloth/pull/21937) Keep cuDNN attention for masked head_dim 256 training on H100 (cuDNN 9.24+)
- [#24287](https://github.com/unslothai/unsloth/pull/24287) Normalize JSON-string tool arguments for Llama 3.x and Qwen 2.5
- [#24368](https://github.com/unslothai/unsloth/pull/24368) Studio: keep saved context and parallel slots when editing a model an API client loaded
- [#24363](https://github.com/unslothai/unsloth/pull/24363) Studio H3-Image: let Stop interrupt the streamed prompt encoder on RAM-short hosts
- [#24348](https://github.com/unslothai/unsloth/pull/24348) Studio: translate the theme copy/import, + menu key guide and Assistant settings strings
- [#24341](https://github.com/unslothai/unsloth/pull/24341) Studio LTX-2.5: keep LoRA bakes and the Gemma encoder copy inside host RAM on RAM-short hosts
- [#24352](https://github.com/unslothai/unsloth/pull/24352) Studio ROCm: Auto races INT8 attention for FLUX.3 Klein on the RX 9060 XT and RX 7900 XTX
- [#23711](https://github.com/unslothai/unsloth/pull/23711) fix(int4_packed): invalidate metadata caches and guard strided tensors
- [#24364](https://github.com/unslothai/unsloth/pull/24364) LoRA on accelerate-offloaded layers: make adapters on the execution device, not meta
- [#24311](https://github.com/unslothai/unsloth/pull/24311) Studio: list the MiniMax-H3 video GGUF in the media catalog on Apple Silicon
- [#24245](https://github.com/unslothai/unsloth/pull/24245) fix(studio): flush composer state before skill mention insertion
- [#24354](https://github.com/unslothai/unsloth/pull/24354) Studio: stream the LTX-2.5 prompt encode on 8 GB cards instead of the CPU
- [#24347](https://github.com/unslothai/unsloth/pull/24347) Studio tests: follow the read-aloud shortcuts and the update notes preview changes
- [#24333](https://github.com/unslothai/unsloth/pull/24333) Studio: apply top-level grammar and json_schema on MLX chat completions
- [#24362](https://github.com/unslothai/unsloth/pull/24362) Studio: report dropped tensor splits, opt-in UNSLOTH_TENSOR_SPLIT_FALLBACK=0 to fail loudly
- [#24334](https://github.com/unslothai/unsloth/pull/24334) Studio: compact Remote Unsloth chats against the window the remote runs, and retry overflows under the stated window
- [#24336](https://github.com/unslothai/unsloth/pull/24336) Block CUDA graphs for Gemma 3 packed rows: static varlen layout on the flex path; setup checks never decide graphs
- [#24273](https://github.com/unslothai/unsloth/pull/24273) fix(studio): prevent Windows desktop window height drift on restart
- [#24268](https://github.com/unslothai/unsloth/pull/24268) Studio: Remember which apps are enabled in each chat
- [#24284](https://github.com/unslothai/unsloth/pull/24284) Studio: let Strata use a cached Qwen4 build in place
- [#24271](https://github.com/unslothai/unsloth/pull/24271) Studio: Detect MCP servers in custom Codex profiles and Claude Code projects
- [#24279](https://github.com/unslothai/unsloth/pull/24279) Show denied tool calls and explain local MCP connection errors
- [#24039](https://github.com/unslothai/unsloth/pull/24039) Recover Deep Research plans after a page reload
- [#24318](https://github.com/unslothai/unsloth/pull/24318) PrefixGrouper and tree packing: a wrapper on the class forward does not use up walk depth
- [#24321](https://github.com/unslothai/unsloth/pull/24321) Studio ROCm: Auto reads Qwen-Image-2.1's hosted int8 ConvRot DiT on gfx1151
- [#23710](https://github.com/unslothai/unsloth/pull/23710) fix(nf4): guard non-contiguous out buffers in fast_gemv and dequantize_nf4
- [#22447](https://github.com/unslothai/unsloth/pull/22447) Use the ChatML Ollama template for Hermes-3 and skip Tulu-3
- [#24355](https://github.com/unslothai/unsloth/pull/24355) Studio: keep a quant's saved context when its HF cache revision changes
- [#24339](https://github.com/unslothai/unsloth/pull/24339) Studio: serve /v1/audio/speech under keyless inference access
- [#24340](https://github.com/unslothai/unsloth/pull/24340) Studio: expose label smoothing, NEFTune and the block CUDA graph switch
- [#24349](https://github.com/unslothai/unsloth/pull/24349) Studio tests: run the H3 image direct-load cancel test without diffusers
- [#24359](https://github.com/unslothai/unsloth/pull/24359) DistillationTrainer: tokenize prompts without padding, as GRPO and RLOO do
- [#24356](https://github.com/unslothai/unsloth/pull/24356) Studio Desktop on Linux: make Ctrl+Z undo and Ctrl+Shift+Z / Ctrl+Y redo in text fields
- [#24270](https://github.com/unslothai/unsloth/pull/24270) Studio: Keep apps connected when changing OAuth clients
- [#24237](https://github.com/unslothai/unsloth/pull/24237) Studio: keep the context length you set on Strata instead of reverting to Auto
- [#24330](https://github.com/unslothai/unsloth/pull/24330) Studio images: count accounts riding a coalesced batch as slot holders
- [#24175](https://github.com/unslothai/unsloth/pull/24175) Unsloth Studio: apply the first-token waiting limit to every chat connection, with a per-connection override
- [#23712](https://github.com/unslothai/unsloth/pull/23712) fix(kernels): handle non-contiguous inputs in SwiGLU and GEGLU kernels
- [#24332](https://github.com/unslothai/unsloth/pull/24332) Studio: report the matched stop sequence on MLX replies
- [#24324](https://github.com/unslothai/unsloth/pull/24324) Studio Mac: native MiniMax-H3 Auto runs resident when unified memory fits
- [#24337](https://github.com/unslothai/unsloth/pull/24337) Studio: keep an API connection's recall refit across tool-loop passes
- [#24229](https://github.com/unslothai/unsloth/pull/24229) Studio MCP: let agents lower the reference image resolution when several images do not fit in VRAM
- [#24220](https://github.com/unslothai/unsloth/pull/24220) Studio GRPO: count steps per epoch the way TRL's sampler does
- [#24320](https://github.com/unslothai/unsloth/pull/24320) Studio: read per-component assembler shards through pread on integrated GPUs
- [#24323](https://github.com/unslothai/unsloth/pull/24323) Studio Mac: fuse Z-Image q/k RMSNorm + RoPE into the MPS glue kernel
- [#22333](https://github.com/unslothai/unsloth/pull/22333) Keep offload_to_disk files under temporary_location
- [#24272](https://github.com/unslothai/unsloth/pull/24272) Studio: Show each GitHub branch once and count Drive and Notion results
- [#24346](https://github.com/unslothai/unsloth/pull/24346) GRPO / RLOO: tokenize prompts without padding so Gemma 4 prompts keep no pad tokens
- [#24269](https://github.com/unslothai/unsloth/pull/24269) Studio: Hide unavailable bot tools and show formulas in Dropbox previews
- [#24351](https://github.com/unslothai/unsloth/pull/24351) GGUF packed LoRA: keep auto int8 off below the int8 hidden-size floor
- [#24219](https://github.com/unslothai/unsloth/pull/24219) Studio GRPO numeric_match: read -$5 and a Unicode minus as negative numbers
- [#22074](https://github.com/unslothai/unsloth/pull/22074) Studio drafter: train with seed 0 when the run's seed is 0
- [#24216](https://github.com/unslothai/unsloth/pull/24216) Studio GRPO and preference: read capitalized roles like lowercase ones
- [#22332](https://github.com/unslothai/unsloth/pull/22332) Scale the Gemma final prefill norm in float32
- [#23564](https://github.com/unslothai/unsloth/pull/23564) unsloth train: reject out-of-range numbers like the Studio API
- [#22636](https://github.com/unslothai/unsloth/pull/22636) Read to_sharegpt column names without the format spec
- [#24322](https://github.com/unslothai/unsloth/pull/24322) Studio: say that allow rules apply when `unsloth start claude` turns auto mode off
- [#24319](https://github.com/unslothai/unsloth/pull/24319) Studio: read the hosted INT8-ConvRot DiT for FLUX.2-klein-4B on Turing
- [#24338](https://github.com/unslothai/unsloth/pull/24338) Studio tests: fix the frontend test typecheck after the load mode and + menu changes
- [#24308](https://github.com/unslothai/unsloth/pull/24308) Studio: load a selected quant when you return to Chat after a background download
- [#24312](https://github.com/unslothai/unsloth/pull/24312) Studio: reuse an unchanged hosted text encoder across a repo advance on regular-file caches
- [#24331](https://github.com/unslothai/unsloth/pull/24331) Studio native images: NFC prompts for Qwen text encoders
- [#24315](https://github.com/unslothai/unsloth/pull/24315) Tests: build the tiny gpt-oss in the tp refusal test from a local config, no Hub request
- [#24335](https://github.com/unslothai/unsloth/pull/24335) Gemma 3 vision on pre-Ampere GPUs: SigLIP tower on SDPA with an eager decoder; frozen towers keep eager
- [#24309](https://github.com/unslothai/unsloth/pull/24309) Studio: stage MiniMax-H3-Image downloads outside the load lock under the cancel event
- [#24292](https://github.com/unslothai/unsloth/pull/24292) Studio: send Refresh in a Compare pane to its connected model instead of the local loader
- [#24328](https://github.com/unslothai/unsloth/pull/24328) Studio: search, sidebar, update log, Assistants and wording polish
- [#24325](https://github.com/unslothai/unsloth/pull/24325) Studio: + menu order, on/off rows, key guide and glass fades
- [#24326](https://github.com/unslothai/unsloth/pull/24326) Studio: copy, import and export custom themes, nicer Christmas bars
- [#24329](https://github.com/unslothai/unsloth/pull/24329) Studio: shortcuts to read the last reply aloud and toggle auto read aloud
- [#24327](https://github.com/unslothai/unsloth/pull/24327) Studio: browse other quants during a download, roomier On Device search
- [#24194](https://github.com/unslothai/unsloth/pull/24194) Wrap Christmas sidebar decorations around the title bar on Windows and Linux
- [#24290](https://github.com/unslothai/unsloth/pull/24290) Studio: release the idle text encoder on Apple Silicon GGUF loads when that lets the GGUF dense weight cache fill
- [#24313](https://github.com/unslothai/unsloth/pull/24313) Studio: keep Qwen-Image-2.1 RoPE positions correct for prompts past 8191 tokens
- [#24306](https://github.com/unslothai/unsloth/pull/24306) Block CUDA graphs: graph MoE layers with bnb NF4 expert stacks (MoE QLoRA)
- [#24307](https://github.com/unslothai/unsloth/pull/24307) Gemma 3 vision: run the SigLIP tower on SDPA, keep the decoder on flex attention
- [#24303](https://github.com/unslothai/unsloth/pull/24303) Studio: move the + menu scrollbar thumb 2px closer to the edge
- [#24314](https://github.com/unslothai/unsloth/pull/24314) Studio MLX tests: answer the new zoo QSA tables and speculative helpers in the mlx.inference stub
- [#24316](https://github.com/unslothai/unsloth/pull/24316) Studio: turn on the Qwen4 prompt hyper-connection fusion and fast MMQ fixup on CUDA
- [#24282](https://github.com/unslothai/unsloth/pull/24282) Studio: honor embedded ICC profiles in edit references, prompt enhancement and H3 video pictures
- [#24305](https://github.com/unslothai/unsloth/pull/24305) Tests: parallel auto rank tests read results before joining; skip CPU rank spawns on Windows ROCm
- [#24283](https://github.com/unslothai/unsloth/pull/24283) Studio: load Ideogram 4 and 4.6 from the active HF cache folder
- [#24289](https://github.com/unslothai/unsloth/pull/24289) Studio: decode Qwen-Image-2.1 in 40x40 VAE tiles on discrete 16 GB+ ROCm cards
- [#24304](https://github.com/unslothai/unsloth/pull/24304) Tests: block CUDA graph pool release check measures only what the pool held
- [#24297](https://github.com/unslothai/unsloth/pull/24297) Inkling 2 flex: comment the rel-bias-grad constexprs, request fp fusion, record its kernel loader
- [#24301](https://github.com/unslothai/unsloth/pull/24301) Studio: pill heading field and roomier Chat menu list
- [#24296](https://github.com/unslothai/unsloth/pull/24296) Studio tests: pin available host RAM in the integrated GPU placement and fit-target tests
- [#24302](https://github.com/unslothai/unsloth/pull/24302) Studio: show holiday greetings and sign-in snow only on a holiday palette
- [#24298](https://github.com/unslothai/unsloth/pull/24298) Rank zygote: treat the attention_dispatch import-time WORLD_SIZE read as rank-neutral
- [#24288](https://github.com/unslothai/unsloth/pull/24288) Studio LTX-2.5: free the parked connectors' host copy after the encode on short ROCm hosts
- [#24300](https://github.com/unslothai/unsloth/pull/24300) Block CUDA graphs: document that only bitsandbytes 8-bit is refused; test Unsloth int8 / fp8 LoRA stay eligible
- [#24291](https://github.com/unslothai/unsloth/pull/24291) Trainable tokens lm_head: use unsloth_zoo's chunked loss in the fast forward
- [#24266](https://github.com/unslothai/unsloth/pull/24266) Backend CI: split test_ggu, test_aut, test_fp8 and test_ada out of the rest CPU shard to stay under its 2100 s cap
- [#24293](https://github.com/unslothai/unsloth/pull/24293) Studio: drop the 24 GB Qwen4 layer-major reserve when libllama sizes it

#### 🐛 New Issues
- [#24343](https://github.com/unslothai/unsloth/issues/24343) [Feature] Mistral 5 Nano support (preview) `feature request` 💬4
- [#24446](https://github.com/unslothai/unsloth/issues/24446) Bug: Issue with 58% Gpu usage on 3060ti at 120hz while rendering UI page animations in linux mint 22. dropping to 60hz seems to utilize only 7% max. `feature request` `bug` 💬3
- [#24358](https://github.com/unslothai/unsloth/issues/24358) [Bug] DeepSeek connection refuses images for deepseek-flash ("cannot accept images"), no request sent `feature request` `bug` 💬2
- [#24310](https://github.com/unslothai/unsloth/issues/24310) [Bug] Unsloth Studio Error on Arm64 Debian 13 (Tiny Container) `feature request` `bug` 💬2
- [#24425](https://github.com/unslothai/unsloth/issues/24425) [Bug] UX Enhancement: treat "interrupted" durable runs as continuable rather than fatal errors 💬1
- [#24472](https://github.com/unslothai/unsloth/issues/24472) [Bug] Windows / Strix Halo (8060S, gfx1151): --fit caps iGPU at free system RAM, MoE experts go to CPU despite ~108 GB free on Vulkan `feature request` `bug` 💬1
- [#24445](https://github.com/unslothai/unsloth/issues/24445) Infinite loop / Maximum update depth exceeded when selecting Blender MCP `feature request` `bug` 💬1
- [#24383](https://github.com/unslothai/unsloth/issues/24383) [Blocked] Windows Smart App Control blocks Python extensions during Unsloth Studio setup `bug` `windows` `antivirus-false-positive` 💬1
- [#24469](https://github.com/unslothai/unsloth/issues/24469) [Feature] Muse-Glimmer-1.5-30B (AA score 31) `feature request`
- [#24395](https://github.com/unslothai/unsloth/issues/24395) [Bug] unsloth-cli.py fails with "No module named 'triton'" before loading a model on CPU
- [#24393](https://github.com/unslothai/unsloth/issues/24393) [Bug] GRPO PrefixGrouper: the early kernel compile runs under eager_on_recompile, so the flex kernels never compile
- [#24421](https://github.com/unslothai/unsloth/issues/24421) [Bug] Browser & web-search tools fully blocked under Clash/mihomo TUN fake-ip when `dns.ipv6` is on `feature request` `bug`
- [#24474](https://github.com/unslothai/unsloth/issues/24474) [Feature] Selecting Active Lora´s for each Model for Assistants/Characters `feature request`
- [#24473](https://github.com/unslothai/unsloth/issues/24473) [Feature] Read Aloud should respect selected text `feature request`
- [#24468](https://github.com/unslothai/unsloth/issues/24468) [Feature] Add audio/system notifications when agent requires permission approval `feature request`
- [#24466](https://github.com/unslothai/unsloth/issues/24466) [Feature] Portable Build or Standalone Offline Installer `feature request`
- [#24410](https://github.com/unslothai/unsloth/issues/24410) [Feature] please add the basalt engine. `feature request`
- [#24399](https://github.com/unslothai/unsloth/issues/24399) [Feature] GRPO PrefixGrouper for image prompts
- [#24367](https://github.com/unslothai/unsloth/issues/24367) [Feature] Support a version flag in the install script to install a specific tag `feature request`
- [#24317](https://github.com/unslothai/unsloth/issues/24317) [Bug] GRPO PrefixGrouper silently turns off for Qwen3.5 since unsloth-zoo#3925

#### 🔒 Closed Issues
- [#24343](https://github.com/unslothai/unsloth/issues/24343) [Feature] Mistral 5 Nano support (preview)
- [#22051](https://github.com/unslothai/unsloth/issues/22051) R9700 (gfx1201) hits a GPU memory access fault mid-training when lora_dropout > 0; works with dropout 0
- [#22134](https://github.com/unslothai/unsloth/issues/22134) [Bug] Studio: auto-retry turns that fail mid-stream with OpenRouter 502 provider_unavailable
- [#24295](https://github.com/unslothai/unsloth/issues/24295) [Bug] Remote Unsloth connection: auto-compaction never triggers (threshold sized from local GGUF context_length 1,048,576 instead of the served 200,192 window), overflow retry overshoots the window, manual compaction ignored
- [#24247](https://github.com/unslothai/unsloth/issues/24247) [Bug] Window height grows by ~43px (titlebar+frame height @ 150% DPI) on every save/restore cycle on Windows
- [#23696](https://github.com/unslothai/unsloth/issues/23696) [Bug]: Exported `swiglu_*` and `geglu_*` Triton kernels omit contiguity checks, silently corrupting non-contiguous views (e.g. `gate_up.chunk(2, dim=-1)`) and overwriting adjacent memory slices in backward
- [#23697](https://github.com/unslothai/unsloth/issues/23697) [Bug]: `fast_gemv(..., out=...)` and `dequantize_nf4(..., out=...)` omit `out.is_contiguous()` validation, silently corrupting non-contiguous `out` and overwriting adjacent GPU memory
- [#23695](https://github.com/unslothai/unsloth/issues/23695) [Bug]: `int4_packed` `_launch_args`/`_fast_args` cache omits `scale`/`zero_point`/`g_idx` (serving stale weights on update/reload) and `int4_dequantize` silently corrupts non-contiguous `out`/`packed`
- [#24253](https://github.com/unslothai/unsloth/issues/24253) [Bug] keyless API should allow POST /v1/audio/speech
- [#24310](https://github.com/unslothai/unsloth/issues/24310) [Bug] Unsloth Studio Error on Arm64 Debian 13 (Tiny Container)
- [#24286](https://github.com/unslothai/unsloth/issues/24286) [Bug] Extend #18848 to JSON-string tool arguments in Llama 3.x and Qwen 2.5 templates
- [#24383](https://github.com/unslothai/unsloth/issues/24383) [Blocked] Windows Smart App Control blocks Python extensions during Unsloth Studio setup
- [#24211](https://github.com/unslothai/unsloth/issues/24211) Rampant (2.6GB in 24h period) non-concensual network activity (downloads from github)
- [#23705](https://github.com/unslothai/unsloth/issues/23705) [Bug] Regression since v0.1.932-beta: RAG linked-folder PDF OCR loop blocks backend and breaks model loading
- [#24230](https://github.com/unslothai/unsloth/issues/24230) [Bug] Invoking a skill with "@name" + TAB inserts the mention twice
- [#24232](https://github.com/unslothai/unsloth/issues/24232) [Feature] Ctrl+Z does not undo text deletion (Ctrl+A then Backspace) in chat input
- [#24317](https://github.com/unslothai/unsloth/issues/24317) [Bug] GRPO PrefixGrouper silently turns off for Qwen3.5 since unsloth-zoo#3925

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,262 · **Open issues:** 455 · **Last push:** <1h ago

On December 19, 2026, AIBrix had no new releases but saw notable progress with the merging of several important pull requests. Key fixes included the resolution of issues where the PodAutoscaler would not honor configured pod metric paths, and the acceptance of `24:00` as a valid endTime for scheduling. Additionally, improvements were made to address a flaky test related to background test allocations and to allow existing prefixes to be updated within a defined limit in the SyncPrefixHashTable. The most significant new issue reported was related to stopping the eviction loop goroutine during router shutdown, highlighting ongoing concerns with resource management in gateway tests. Overall, it was a routine day focused on refining functionality and fixing bugs.

#### ✅ Merged PRs
- [#3928](https://github.com/vllm-project/aibrix/pull/3928) [Bug][Docs] Honor configured Pod metric paths in PodAutoscaler
- [#3901](https://github.com/vllm-project/aibrix/pull/3901) [Bug] Allow updating existing prefixes at maxPrefixesPerContext in SyncPrefixHashTable
- [#3920](https://github.com/vllm-project/aibrix/pull/3920) [Bug] Deflake TestScanSSEChunkOutput_ZeroAllocs against background test allocations
- [#3910](https://github.com/vllm-project/aibrix/pull/3910) [Bug][API] Accept 24:00 as PodAutoscaler schedule endTime

#### 🐛 New Issues
- [#3922](https://github.com/vllm-project/aibrix/issues/3922) [Bug] Stop Preble evictionLoop goroutine on router shutdown and wire cleanup in gateway tests `kind/bug` `area/gateway` `triage/accepted` 💬4
- [#3921](https://github.com/vllm-project/aibrix/issues/3921) [Bug] trace_profiler incorrectly clamps traffic periods shorter than 1000 seconds `kind/bug` `triage/accepted` `bug` 💬2
- [#3924](https://github.com/vllm-project/aibrix/issues/3924) [Feat] Prune stale Phase 0 performance telemetry Prometheus series on model and LoRA adapter removal `area/gateway` `kind/feature` 💬1

#### 🔒 Closed Issues
- [#3643](https://github.com/vllm-project/aibrix/issues/3643) [Bug] TestModelAdapterConcurrentAdaptersShareBaseModelPods still gets an empty-body HTTP 500 on its first probe after #3512
- [#3895](https://github.com/vllm-project/aibrix/issues/3895) [Bug]: SyncPrefixHashTable.AddPrefixWithMedium drops updates to existing prefixes once maxPrefixesPerContext is reached
- [#3917](https://github.com/vllm-project/aibrix/issues/3917) [Bug] TestScanSSEChunkOutput_ZeroAllocs is flaky in the race-detector unit test job
- [#3809](https://github.com/vllm-project/aibrix/issues/3809) [Bug] PodAutoscaler ignores the configured metrics path for Pod sources
- [#3825](https://github.com/vllm-project/aibrix/issues/3825) [Feature] Weight encoder selection by image size
- [#3899](https://github.com/vllm-project/aibrix/issues/3899) [Bug] PodAutoscaler schedules: the last minute of the day can never be covered

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,769 · **Open issues:** 824 · **Last push:** 2h ago

On December 19, 2026, there were no new releases for Semantic Router. Among the significant developments, PR #9058 fixed a bug that reverts to the original memory query if a rewrite is blank, while PR #9044 addressed the preservation of memory retrieval scores during recency decay. Additionally, PR #9376 introduced the capability to run Claude Code on Harbor tasks through the Router. In terms of new issues, #9291 reported a bug where OpenCode 2.1+ subagents are incorrectly recognized as the main agent due to a shift in child ID handling.

#### ✅ Merged PRs
- [#9333](https://github.com/vllm-project/semantic-router/pull/9333) [Docs] Record d3-nano Q8_0 agreement on CPU and Metal
- [#9058](https://github.com/vllm-project/semantic-router/pull/9058) [Bug] Fall back to the original memory query when a rewrite is blank
- [#9105](https://github.com/vllm-project/semantic-router/pull/9105) [Feature] Record Vela 3 Fast and Pico golden answers on ROCm
- [#9044](https://github.com/vllm-project/semantic-router/pull/9044) [Bug] Preserve memory retrieval scores during recency decay
- [#9298](https://github.com/vllm-project/semantic-router/pull/9298) [Test] Pin the escalate answer_check path: acceptance, on_error and check failures
- [#5376](https://github.com/vllm-project/semantic-router/pull/5376) [Feature] Run Claude Code on Harbor tasks through the Router and report each trial

#### 🐛 New Issues
- [#9291](https://github.com/vllm-project/semantic-router/issues/9291) [Bug] OpenCode 2.1+ subagents read as the main agent: the child's id moved to x-opencode-session-id `bug` `accepted` `in-progress` `wg/agentic-context` 💬6
- [#9287](https://github.com/vllm-project/semantic-router/issues/9287) [Bug] Response-cache hits skew the model-completion latency histogram `accepted` `in-progress` `wg/data-plane-networking` 💬5
- [#9308](https://github.com/vllm-project/semantic-router/issues/9308) [Bug] Dashboard copy actions report success when the clipboard write fails `bug` `accepted` `wg/developer-experience-ecosystem` 💬4
- [#9303](https://github.com/vllm-project/semantic-router/issues/9303) [Bug] Dashboard Reviews stays on an empty stale page when the result count shrinks `bug` `accepted` `wg/developer-experience-ecosystem` 💬4
- [#9341](https://github.com/vllm-project/semantic-router/issues/9341) [Bug] tokens_per_unit never reconciles the provider's prompt tokens, so spend runs past the cap `accepted` `wg/data-plane-networking` 💬4
- [#9288](https://github.com/vllm-project/semantic-router/issues/9288) [Bug] Dashboard MCP timeout is ignored for stdio servers and accepts invalid values `bug` `accepted` `wg/enterprise-environment` 💬4
- [#9286](https://github.com/vllm-project/semantic-router/issues/9286) [Bug] A shared YAML anchor turns a decision priority into a string in the CLI `accepted` `wg/developer-experience-ecosystem` 💬3
- [#9317](https://github.com/vllm-project/semantic-router/issues/9317) [Feature] Record llama.cpp engine accuracy for d3-nano Q8_0 `enhancement` `accepted` `wg/router-models-inference-runtime` 💬2
- [#9325](https://github.com/vllm-project/semantic-router/issues/9325) [Feature] Serve the llama.cpp engine in Engine mode and cover it in E2E `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9323](https://github.com/vllm-project/semantic-router/issues/9323) [Feature] Serve d3-nano image questions on the llama.cpp engine `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9324](https://github.com/vllm-project/semantic-router/issues/9324) [Feature] Check d3-nano golden answers by GGUF format and device `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9320](https://github.com/vllm-project/semantic-router/issues/9320) [Feature] Record llama.cpp engine latency and memory against native `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9319](https://github.com/vllm-project/semantic-router/issues/9319) [Feature] Batch independent d3-nano questions on the llama.cpp engine `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9322](https://github.com/vllm-project/semantic-router/issues/9322) [Feature] Load the d3-nano readout from GGUF output weights `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9318](https://github.com/vllm-project/semantic-router/issues/9318) [Feature] Read only the last token's hidden state on the llama.cpp engine `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9321](https://github.com/vllm-project/semantic-router/issues/9321) [Feature] Serve d3-nano BF16 and Q4_K_M on the llama.cpp engine `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9314](https://github.com/vllm-project/semantic-router/issues/9314) [Feature] Load and verify the d3-nano Q8_0 GGUF package `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9316](https://github.com/vllm-project/semantic-router/issues/9316) [Feature] Run the llama.cpp engine on Metal `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9315](https://github.com/vllm-project/semantic-router/issues/9315) [Feature] Add an opt-in llama.cpp engine for d3-nano on CPU `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#9313](https://github.com/vllm-project/semantic-router/issues/9313) [Epic] Serve Decision 3.0 models on a llama.cpp engine `accepted` `in-progress` `wg/router-models-inference-runtime` `epic` 💬2
- [#9301](https://github.com/vllm-project/semantic-router/issues/9301) Store compact K/V in d3-turbo’s fused state cache `needs-acceptance` 💬2
- [#9297](https://github.com/vllm-project/semantic-router/issues/9297) [Feature] Apply the catalog's long-context price tier when pricing list-price usage `needs-acceptance`
- [#9293](https://github.com/vllm-project/semantic-router/issues/9293) [Bug] A turn an agent's harness writes, such as a subagent's report, is decided as a new instruction `bug` `accepted` `wg/data-plane-networking`
- [#9292](https://github.com/vllm-project/semantic-router/issues/9292) [Feature] Connect OpenCode to the gateway `enhancement` `needs-acceptance` `wg/developer-experience-ecosystem`

#### 🔒 Closed Issues
- [#7967](https://github.com/vllm-project/semantic-router/issues/7967) [Feature] Model runtime: exact fused kernels on RDNA4 (gfx1201)
- [#4258](https://github.com/vllm-project/semantic-router/issues/4258) [Feature] Add a request-scoped fault schedule to the provider mocker for sr-bench runs
- [#9057](https://github.com/vllm-project/semantic-router/issues/9057) [Bug] Memory retrieval skips the original query when a rewrite is empty after cleanup
- [#9043](https://github.com/vllm-project/semantic-router/issues/9043) [Bug] Router Memory compounds recency decay when retrieval results are reused
- [#9317](https://github.com/vllm-project/semantic-router/issues/9317) [Feature] Record llama.cpp engine accuracy for d3-nano Q8_0
- [#9101](https://github.com/vllm-project/semantic-router/issues/9101) [Feature] Record Vela 3 Fast and Pico golden answers on ROCm
- [#8645](https://github.com/vllm-project/semantic-router/issues/8645) [Feature] Split Qwen3.5 decoder layers across GPUs
- [#8554](https://github.com/vllm-project/semantic-router/issues/8554) [Feature] Add batch-invariant attention kernels on CUDA
- [#9097](https://github.com/vllm-project/semantic-router/issues/9097) [Feature] Record d3.1-nano golden answers on ROCm
- [#8830](https://github.com/vllm-project/semantic-router/issues/8830) [Feature] Cut padded native forwards at length-class boundaries so Decision 2.0 (Kai-0.6B) throughput keeps rising under concurrency
- [#9293](https://github.com/vllm-project/semantic-router/issues/9293) [Bug] A turn an agent's harness writes, such as a subagent's report, is decided as a new instruction

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*