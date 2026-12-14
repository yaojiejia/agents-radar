# 📡 AI Ecosystem Digest — 2026-12-14

> Generated 2026-12-14 10:30 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,232 | 4 | 45 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 138,398 | 22 | 0 | 19 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,963 | 0 | 0 | 0 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,570 | 5 | 5 | 0 | 1 |
| [OpenCode](https://github.com/anomalyco/opencode) | 232,958 | 21 | 30 | 22 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,371 | 9 | 21 | 3 | 3 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,141 | 217 | 195 | 140 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 271,953 | 22 | 3 | 1 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,856 | 48 | 13 | 25 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,825 | 43 | 26 | 47 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,203 | 18 | 11 | 35 | 0 |
| [Ollama](https://github.com/ollama/ollama) | 190,169 | 5 | 2 | 1 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,090 | 11 | 12 | 5 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 83,941 | 15 | 7 | 212 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,250 | 9 | 0 | 5 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,707 | 25 | 27 | 6 | 0 |

---

## ✨ Highlights

- **Gemini CLI** released [v0.75.0-nightly.20261214.g1ae374fd5](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261214.g1ae374fd5).
- **Qwen Code** had multiple releases including [v0.30.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.0), [sdk-typescript-v0.1.52](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.52), and [desktop-v0.30.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.0).
- **OpenAI Codex** merged [PR #67891](https://github.com/openai/codex/pull/67891) to test `Ctrl+D` response time separately from TUI shutdown.
- **Ollama** reported a critical new issue [#20469](https://github.com/ollama/ollama/issues/20469) regarding the inability to load models, receiving notable attention with 4 comments.
- **Unsloth** faced a significant issue with [#23301](https://github.com/unslothai/unsloth/issues/23301) where ejecting an image or video can cancel model generation, attracting 6 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,232 · **Open issues:** 11,933 · **Last push:** 1d ago

On December 14, 2026, there were no new releases or merged pull requests for Claude Code. However, several new issues were opened, with notable ones including a request for support for multiple Remote Control environments per project (#117041) and a bug report regarding a false positive safety flag on Film Production requests (#117039). Additionally, a discussion was initiated on providing context for the new Claude Projects (#117038). The addition of GitHub integration support was also brought up for consideration in issue #117040. Overall, it was a routine day with focus shifting towards addressing user feedback and enhancement suggestions.

#### 🐛 New Issues
- [#117041](https://github.com/anthropics/claude-code/issues/117041) Projects: support multiple Remote Control environments per project `enhancement` `platform:windows`
- [#117040](https://github.com/anthropics/claude-code/issues/117040) [GitHub integration] `bug` `github-integration`
- [#117039](https://github.com/anthropics/claude-code/issues/117039) [Bug] False Positive Safety Flag on Film Production Request `bug` `platform:macos` `area:model`
- [#117038](https://github.com/anthropics/claude-code/issues/117038) Context the new Claude Projects. `enhancement` `area:claude-code-web`

#### 🔒 Closed Issues
- [#95561](https://github.com/anthropics/claude-code/issues/95561) [Bug] Anthropic API: False positive `reasoning_extraction` refusals on benign content
- [#107400](https://github.com/anthropics/claude-code/issues/107400) [GitHub integration]
- [#96526](https://github.com/anthropics/claude-code/issues/96526) [BUG] modifyOtherKeys is only enabled for kitty-protocol/allowlisted terminals, so ctrl+enter can't be bound on xterm/VTE
- [#95323](https://github.com/anthropics/claude-code/issues/95323) All sessions/chats disappeared from sidebar after re-login (lost ~1 month of work)
- [#99691](https://github.com/anthropics/claude-code/issues/99691) [Desktop] Slash commands registered by mods via $.command.register show "isn't a command here" and are missing from the / menu
- [#110339](https://github.com/anthropics/claude-code/issues/110339) [Desktop/Linux] Disable middle-click paste in chat and add middle-click autoscroll
- [#97914](https://github.com/anthropics/claude-code/issues/97914) [Bug] Auto mode classifier incorrectly flags harmless read-only operations as destructive
- [#103415](https://github.com/anthropics/claude-code/issues/103415) False positive: Opus 5.5 safeguards flag normal Italian message as [reasoning_extraction]
- [#109775](https://github.com/anthropics/claude-code/issues/109775) [BUG] Non-ASCII strings inside array arguments of tool calls are stored as `\uXXXX` escapes in the model's conversation history
- [#108005](https://github.com/anthropics/claude-code/issues/108005) [FEATURE] Expose a documented, versioned app-server protocol (JSON-RPC) for driving the engine remotely
- [#109733](https://github.com/anthropics/claude-code/issues/109733) [Bug] Anthropic API Error: Safeguards False Positive (reasoning_extraction)
- [#109325](https://github.com/anthropics/claude-code/issues/109325) [BUG] Usage-limit auto-continue prompt fires after the session has already resumed on its own
- [#109222](https://github.com/anthropics/claude-code/issues/109222) [FEATURE] Allow VSCode window to be driven by terminal process
- [#93445](https://github.com/anthropics/claude-code/issues/93445) [BUG] /branch leaves the original conversation's Remote Control reconnection record pointing at the branch's session
- [#110320](https://github.com/anthropics/claude-code/issues/110320) [Feature Request] Rename "Ready for review" agent status to "Waiting" for merge-pending agents
- [#110313](https://github.com/anthropics/claude-code/issues/110313) [BUG] Desktop: get_usage tool reports plan "Pro" to agents while the UI shows Max
- [#109382](https://github.com/anthropics/claude-code/issues/109382) [BUG] Idle compaction stopped firing on Linux CLI since Nov 11 with no local change
- [#110296](https://github.com/anthropics/claude-code/issues/110296) [GitHub integration] [BUG] Cloud session linked to a Project with a synced GitHub repo starts without repo access ("access to this repository is not enabled for this session")
- [#110287](https://github.com/anthropics/claude-code/issues/110287) [FEATURE] Desktop (Linux): reload an open Code-tab session when its transcript is changed by `claude --resume` in the CLI
- [#110362](https://github.com/anthropics/claude-code/issues/110362) [Bug] API Error: Opus 4.8 Cyber Safeguards Flagging Legitimate Request
- [#110361](https://github.com/anthropics/claude-code/issues/110361) [BUG] Repeated 503 "Bedrock is unable to process" kills Opus 5.5 sessions (3 sessions lost, no recovery)
- [#110359](https://github.com/anthropics/claude-code/issues/110359) [FEATURE] Slack connector: update and delete message drafts
- [#110353](https://github.com/anthropics/claude-code/issues/110353) [Bug] Claude Code ignores direct instructions and takes unrequested actions
- [#110354](https://github.com/anthropics/claude-code/issues/110354) Let a session start a side session on a stronger model than its own
- [#110352](https://github.com/anthropics/claude-code/issues/110352) Mobile session list: idle Remote Control sessions jump to the top when their worker shuts down
- [#110348](https://github.com/anthropics/claude-code/issues/110348) [FEATURE] /feedback: tell users how to follow up after sending a report
- [#110345](https://github.com/anthropics/claude-code/issues/110345) Feature Request: `claude -c` should start a new session when there is no conversation to continue
- [#110341](https://github.com/anthropics/claude-code/issues/110341) Bug Report: Personal Claude Pro Account Suspended After Successful Identity Verification – Both Appeals Rejected, Unexpected API Organization Association, No Human Support Escalation
- [#110342](https://github.com/anthropics/claude-code/issues/110342) он не смотрит как другие треды работали на счет наших клиентов потому что для м…
- [#110340](https://github.com/anthropics/claude-code/issues/110340) [Desktop/Linux] Option to copy mouse selection to clipboard on release (like Claude Code CLI)
- [#110336](https://github.com/anthropics/claude-code/issues/110336) [Bug] False Positive Safety Block on Benign Frontend Maintenance Edits
- [#110335](https://github.com/anthropics/claude-code/issues/110335) [FEATURE] /reload-plugins should re-read the file passed with --settings
- [#110330](https://github.com/anthropics/claude-code/issues/110330) [FEATURE] Claude Desktop: dynamic, customizable layouts (like Herdr)
- [#110333](https://github.com/anthropics/claude-code/issues/110333) Desktop: Spinner drawn by a mod's ui.render hook is intermittently replaced by the default dots
- [#110326](https://github.com/anthropics/claude-code/issues/110326) [Bug] "reasoning_extraction" error raised when no extraction is occurring
- [#110323](https://github.com/anthropics/claude-code/issues/110323) [BUG] Interactive mode returns 400 “credit balance is too low” while claude -p and direct API calls with the same key succeed
- [#110317](https://github.com/anthropics/claude-code/issues/110317) [telegram plugin] Format the pairing command as code so it can be tapped to copy
- [#110316](https://github.com/anthropics/claude-code/issues/110316) [BUG] Hard to start a session with an independent local directory — and no real "Feedback" channel
- [#110312](https://github.com/anthropics/claude-code/issues/110312) [FEATURE] Claude Projects (coordinator + threads) in the VS Code extension
- [#110305](https://github.com/anthropics/claude-code/issues/110305) [FEATURE] Auto-close or provide dismiss tool for idle agent panes after they finish reporting
- [#110298](https://github.com/anthropics/claude-code/issues/110298) [MODEL] Cowork: model states machine state it never read ("rolled back", "already fixed"), against written rules — plus field notes on verifying text against a fixed corpus, and a plan we would like feedback on
- [#110297](https://github.com/anthropics/claude-code/issues/110297) [GitHub integration]
- [#110294](https://github.com/anthropics/claude-code/issues/110294) [FEATURE] Desktop Code sidebar: resizable sections (drag handles between sections)
- [#110290](https://github.com/anthropics/claude-code/issues/110290) Safety classifier stops a response while analysing network traffic of my own boiler's official app (likely false positive)
- [#110289](https://github.com/anthropics/claude-code/issues/110289) [FEATURE] Desktop: option to keep dictation on after sending a message

### OpenAI Codex (`openai/codex`)

**Stars:** 138,398 · **Open issues:** 30,796 · **Last push:** <1h ago

There were no new releases in the last 24 hours, but several important features were merged into the codebase. Notable updates include adjustments to the TUI experience, such as the addition of Vim-style yank motions for transcript selection in PR #67780 and improvements to handle system sleep during TUI calls on macOS and Linux in PRs #67745 and #67732. Issues have emerged as well, particularly with Windows desktop users reporting the absence of an intelligent UI for the chat app in issue #67690. Additionally, there are multiple concerns raised about regressions affecting chat features on macOS, as detailed in issue #67800, highlighting the ongoing challenges in maintaining cross-platform consistency.

#### ✅ Merged PRs
- [#67891](https://github.com/openai/codex/pull/67891) Test `Ctrl+D` response time separately from TUI shutdown
- [#67878](https://github.com/openai/codex/pull/67878) Show the selected model next to `/model` in the TUI slash menu
- [#67809](https://github.com/openai/codex/pull/67809) Avoid reloading project files on workspace routing cache hits
- [#67796](https://github.com/openai/codex/pull/67796) Discard superseded partial replies when reconnecting to Cloud
- [#67795](https://github.com/openai/codex/pull/67795) Default SQLite to incremental auto-vacuum on Windows
- [#67791](https://github.com/openai/codex/pull/67791) Skip empty drives and unrecognized volumes in the MXC sandbox
- [#67780](https://github.com/openai/codex/pull/67780) Add Vim-style yank motions to TUI transcript select mode
- [#67749](https://github.com/openai/codex/pull/67749) Use the same side chat archive prompt for `Ctrl+C` and `/archive`
- [#67747](https://github.com/openai/codex/pull/67747) Keep Cloud voice calls bound to their owning backend and account
- [#67745](https://github.com/openai/codex/pull/67745) Detect system sleep during TUI calls on macOS
- [#67743](https://github.com/openai/codex/pull/67743) Handle existing realtime voice calls in the Cloud app-server client
- [#67735](https://github.com/openai/codex/pull/67735) Use the live model catalog for managed Guardian reviews
- [#67732](https://github.com/openai/codex/pull/67732) Handle Linux system sleep during TUI voice sessions
- [#67700](https://github.com/openai/codex/pull/67700) Skip unnecessary Git enrichment and hide Git consoles on Windows
- [#67699](https://github.com/openai/codex/pull/67699) End active TUI voice sessions when Windows goes to sleep
- [#67680](https://github.com/openai/codex/pull/67680) Require consent to share Cloud thread history with a report
- [#67667](https://github.com/openai/codex/pull/67667) Open links with `Enter` in transcript select mode
- [#67665](https://github.com/openai/codex/pull/67665) Support pasting PNG-only clipboard images in WSL
- [#67661](https://github.com/openai/codex/pull/67661) Keep TUI model choices available during workspace routing refreshes

#### 🐛 New Issues
- [#67690](https://github.com/openai/codex/issues/67690) [Windows Chat] Intelligent UI missing on desktop (works on Web/mobile) — 26.1209.5187.0 Plus `bug` `windows-os` `app` 💬3
- [#67800](https://github.com/openai/codex/issues/67800) [macOS][Work] New Work chats also lost the permission selector, context-usage indicator, and /compact — regression beyond the missing Local/Cloud selector `bug` `sandbox` `context` `app` 💬3
- [#67675](https://github.com/openai/codex/issues/67675) Codex Long-Horizon Agent Reliability: Goal Drift, Repeated Decision Loops, Failure to Reuse Proven Workflows, and Outcome-Oriented Execution `enhancement` `model-behavior` `context` `app` 💬2
- [#67886](https://github.com/openai/codex/issues/67886) Windows desktop regression since Dec 9: only GPT-5.6 Luna appears in Work and Codex while CLI and web show Sol and Astra `bug` `windows-os` `app` 💬1
- [#67883](https://github.com/openai/codex/issues/67883) Unarchived project is missing from desktop and web `bug` `windows-os` `app` `session` 💬1
- [#67882](https://github.com/openai/codex/issues/67882) [macOS] New chats in local projects don’t show the selected mode or effective writable root before the first message `bug` `sandbox` `app` `session` 💬1
- [#67881](https://github.com/openai/codex/issues/67881) Windows Codex app: send_message_to_thread resumes an existing Full Access thread as :workspace, blocking apply_patch through a junction `bug` `windows-os` `sandbox` `app` 💬1
- [#67692](https://github.com/openai/codex/issues/67692) Feature Request: Automatic Thread Branching & Seamless Continuation `enhancement` `codex-web` `context` `session` 💬1
- [#67873](https://github.com/openai/codex/issues/67873) Safety false-positive on unreal engine weapon development `bug` `model-behavior` `CLI` `safety-check` 💬1
- [#67890](https://github.com/openai/codex/issues/67890) Sites workflow helper missing from refreshed Cloud task environment `bug` `codex-web` `auth` `skills`
- [#67889](https://github.com/openai/codex/issues/67889) Feature request: Reduce excessive baseline input-token overhead in Codex CLI `enhancement` `windows-os` `exec` `rate-limits`
- [#67888](https://github.com/openai/codex/issues/67888) Disable previous chat suggestions in Codex @ menu `enhancement` `app` `session`
- [#67887](https://github.com/openai/codex/issues/67887) Codex desktop fails on a WebM with no audio track: “audio transcript provider returned an incomplete batch”. `bug` `app`
- [#67884](https://github.com/openai/codex/issues/67884) Allow pinning Commit to the top level of the Changes menu `enhancement` `app`
- [#67885](https://github.com/openai/codex/issues/67885) [Windows] Unread chat with a scheduled task is missing from the project-grouped sidebar until assigned to a project `bug` `windows-os` `app` `session`
- [#67880](https://github.com/openai/codex/issues/67880) [App Server] History normalization splits parallel tool-call batches when repairing orphaned calls after thread/resume `bug` `CLI` `custom-model` `tool-calls`
- [#67879](https://github.com/openai/codex/issues/67879) Codex introduced unrequested authorization mechanisms, broke production functionality, and repeatedly failed to remove them `bug` `model-behavior` `app`
- [#67877](https://github.com/openai/codex/issues/67877) CLI: avoid repeating `account/read failed` in the workspace discovery timeout message `bug` `CLI` `connectivity` `app-server`
- [#67876](https://github.com/openai/codex/issues/67876) Desktop app: show effective model and reasoning effort during active turns and clarify Pause/Resume `enhancement` `agent` `app`
- [#67875](https://github.com/openai/codex/issues/67875) [Codex App] macOS: idle renderers grow to 6 GB each and pin kernel_task at 330% CPU (compression storm) `bug` `app` `performance`
- [#67874](https://github.com/openai/codex/issues/67874) Bad update UX `bug` `enhancement` `windows-os` `CLI`
- [#67872](https://github.com/openai/codex/issues/67872) Codex macOS: GPT-6.3 Astral disappears mid-task, shows “Custom,” and generates another reply after reopening `bug` `app` `session`

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,963 · **Open issues:** 851 · **Last push:** 9h ago

On December 14, 2026, Gemini CLI released version v0.75.0-nightly.20261214.g1ae374fd5, which includes a crucial fix for aligning shell comment and line-continuation parsing with bash word boundaries, contributed by @luisfelipe-alt. There were no merged PRs or new issues reported in the last 24 hours, indicating a routine maintenance day without significant disruptions or developments. However, the parsing fix is expected to enhance the overall functionality of the CLI, particularly for users working with shell scripts.

#### 🚀 New Releases
- [v0.75.0-nightly.20261214.g1ae374fd5](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261214.g1ae374fd5) Release v0.75.0-nightly.20261214.g1ae374fd5

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,570 · **Open issues:** 2,223 · **Last push:** 12h ago

On December 14, 2026, GitHub Copilot CLI released version 1.0.126-4, which includes an improved Browser Use upgrade to 0.4.0, enhancing script execution speed, navigation reliability, and preserving browser authorization across updates. The update also fixes an issue where the Copilot CLI in headless server mode could reuse MCP OAuth sign-ins across processes sharing the same COPILOT_HOME and changes how the CLI responds to account-wide request limits by prompting users to wait rather than attempting to switch accounts. Additionally, five new issues were reported, with the most notable being #5755, which highlights a failure in every sandboxed shell command on Windows since the latest build, indicating potential compatibility concerns.

#### 🚀 New Releases
- [v1.0.126-4](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4) 1.0.126-4

#### 🐛 New Issues
- [#5757](https://github.com/github/copilot-cli/issues/5757) لیییییییییی `invalid` 💬1
- [#5759](https://github.com/github/copilot-cli/issues/5759) SPN-GITHUB_MANAGED_USER_OIDC (GitHub Enterprise Managed User (OIDC) `triage`
- [#5758](https://github.com/github/copilot-cli/issues/5758) Remote/AHP: second CLI process cannot start host or list sessions while another live process owns the shared catalog `triage`
- [#5756](https://github.com/github/copilot-cli/issues/5756) Repository files undo the user's restrictions (`@` imports past `read(...)` denies, repository `disableAllHooks`, repository `deniedUrls`/`disabledSkills` ignored in `-p` and ACP) `triage:needs-human`
- [#5755](https://github.com/github/copilot-cli/issues/5755) Windows sandbox: every sandboxed shell command fails with "CreateProcessSecurityEnvironment failed (HRESULT = 0x80070005)" since Windows build 26300.10248 `area:permissions` `area:platform-windows`

#### 🔒 Closed Issues
- [#5219](https://github.com/github/copilot-cli/issues/5219) Session wedged: task subagent with unknown model id falls back to 128k default caps and fails the whole turn with 'Request exceeds the model's prompt budget'
- [#5583](https://github.com/github/copilot-cli/issues/5583) OTel file not written for BYOK -p runs without GitHub sign-in (regression in 1.0.115)
- [#5317](https://github.com/github/copilot-cli/issues/5317) The checkpoint list in the system prompt changes after /compact, so the next call writes the prompt cache again
- [#5757](https://github.com/github/copilot-cli/issues/5757) لیییییییییی
- [#5754](https://github.com/github/copilot-cli/issues/5754) Assisted Permissions judge sends unsupported minimal reasoning effort to a custom model

### OpenCode (`anomalyco/opencode`)

**Stars:** 232,958 · **Open issues:** 4,418 · **Last push:** <1h ago

On December 14, 2026, there were no new releases for OpenCode. However, a significant number of pull requests were merged, including #70909, which refactors the desktop application by widening the timeline PoseOnly overscan runway and quieting scroll actions. Notable fixes included #70898, which ensures that the Session details tooltip now renders shortcuts as keycaps, and #70860, which addresses an issue in opencode-native where session panels received an empty `PanelInput.sessionID`. Additionally, a new issue, #70825, has emerged concerning the loss of live mode/model selection in session-related commands, highlighting ongoing challenges in session management. Overall, the day reflected routine maintenance with meaningful enhancements to user experience and functionality.

#### ✅ Merged PRs
- [#70909](https://github.com/anomalyco/opencode/pull/70909) refactor(desktop): widen timeline PoseOnly overscan runway and keep scroll quiet
- [#70905](https://github.com/anomalyco/opencode/pull/70905) perf(desktop): cache Tab::uid and narrow-gate TabStrip memo hashing
- [#70901](https://github.com/anomalyco/opencode/pull/70901) chore(desktop): bump anomalyco/rune pin to 2b85dcf335 and wire pose subreasons
- [#70898](https://github.com/anomalyco/opencode/pull/70898) fix(desktop): render Session details tooltip shortcut as keycaps
- [#70874](https://github.com/anomalyco/opencode/pull/70874) fix(plugin): return the public missing-session error from Promise methods
- [#70876](https://github.com/anomalyco/opencode/pull/70876) fix(core): match canonically equivalent Unicode in patch context
- [#70879](https://github.com/anomalyco/opencode/pull/70879) fix(core): recover session sequence numbers before local writes
- [#70886](https://github.com/anomalyco/opencode/pull/70886) fix(tui): preserve stashed prompts across terminals
- [#70890](https://github.com/anomalyco/opencode/pull/70890) fix(tui): keep tabs and terminal selections separate by server
- [#70891](https://github.com/anomalyco/opencode/pull/70891) fix(core): show migrated root sessions with missing subpaths
- [#70892](https://github.com/anomalyco/opencode/pull/70892) fix(core): preserve V1 API session history during upgrades
- [#70887](https://github.com/anomalyco/opencode/pull/70887) fix(core): clamp stored token counters in session stats
- [#70872](https://github.com/anomalyco/opencode/pull/70872) fix(cli): replace a configured plugin version instead of adding a duplicate
- [#70870](https://github.com/anomalyco/opencode/pull/70870) fix(core): keep cancelled waiters from unblocking replacement jobs
- [#70881](https://github.com/anomalyco/opencode/pull/70881) refactor(desktop): drop host oxc build-dep from opencode-plugin-runtime
- [#70871](https://github.com/anomalyco/opencode/pull/70871) fix(cli): select only the baseline binary for single x64 builds
- [#70869](https://github.com/anomalyco/opencode/pull/70869) fix(core): parse complete SSE events in MCP web search
- [#70862](https://github.com/anomalyco/opencode/pull/70862) fix(desktop): close open session tabs immediately on delete
- [#70868](https://github.com/anomalyco/opencode/pull/70868) fix(core): keep remote images when trimming inline bytes
- [#70867](https://github.com/anomalyco/opencode/pull/70867) fix(core): preserve backslashes in Unix filenames returned by ripgrep
- [#70880](https://github.com/anomalyco/opencode/pull/70880) chore(desktop): bump rune pin to 763cda3f5f
- [#70866](https://github.com/anomalyco/opencode/pull/70866) fix(core): respect literal null and undefined directories in glob

#### 🐛 New Issues
- [#70825](https://github.com/anomalyco/opencode/issues/70825) fix(acp): `session/fork` and `session/load` drop live mode/model selection from `session/set_mode` and `session/set_config_option` `pending close` `triaging` `type/bug` `area/ide-acp` 💬4
- [#70860](https://github.com/anomalyco/opencode/issues/70860) opencode-native: TS session panels get an empty PanelInput.sessionID `type/bug` `status/repro-plausible` `area/plugins` `version/v2` 💬4
- [#70858](https://github.com/anomalyco/opencode/issues/70858) opencode-native: <text id> is dropped, so scrollChildIntoView does nothing `type/bug` `status/repro-plausible` `area/plugins` `version/v2` 💬4
- [#70884](https://github.com/anomalyco/opencode/issues/70884) [Bug] session stats can emit negative model token counters `type/bug` `status/repro-simulated` `area/sessions-storage` `version/v2` 💬3
- [#70904](https://github.com/anomalyco/opencode/issues/70904) acp: permission.evaluate hook message never reaches session/request_permission `type/bug` `status/repro-simulated` `area/ide-acp` `version/v2` 💬2
- [#70889](https://github.com/anomalyco/opencode/issues/70889) [FEATURE]: Plugins: let one package ship both the Electron GUI and the Psychoscript GUI `type/feature` `area/plugins` `version/v2` 💬2
- [#70828](https://github.com/anomalyco/opencode/issues/70828) opencode-go: muse-spark-1.3-contributor fails every request with Upstream returned 401 `type/bug` `area/providers` `inference/go` `version/v2` 💬2
- [#70883](https://github.com/anomalyco/opencode/issues/70883) opencode-native: session panels get an empty PanelInput.sessionID (self-contained repro) `type/bug` `status/repro-plausible` `area/plugins` `version/v2` 💬2
- [#70882](https://github.com/anomalyco/opencode/issues/70882) opencode-native: <text id> is dropped in surface trees, so scrollChildIntoView no-ops (self-contained repro) `type/bug` `status/repro-plausible` `area/plugins` `version/v2` 💬2
- [#70785](https://github.com/anomalyco/opencode/issues/70785) read: a file with one very long line fails instead of returning a truncated page `type/feature` `area/core` `version/v2` `platform/windows` 💬2
- [#70917](https://github.com/anomalyco/opencode/issues/70917) [FEATURE]: TUI: Preview local Markdown images in final assistant replies `type/feature` `area/tui` `version/v2` 💬1
- [#70915](https://github.com/anomalyco/opencode/issues/70915) [Bug] Frequent `websocket_connection_limit_reached` error with DeepSeek Flash model `type/bug` `area/providers` `inference/go` `version/v2` 💬1
- [#70912](https://github.com/anomalyco/opencode/issues/70912) Desktop: closing the right pane with ⌘⇧R skips the slide 💬1
- [#70903](https://github.com/anomalyco/opencode/issues/70903) desktop: browser `navigator.clipboard.writeText()` no longer reaches the host clipboard on Wayland `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬1
- [#70908](https://github.com/anomalyco/opencode/issues/70908) i have ECONNREFUSED: Unable to connect. Is the computer able to access the url? error no matter what `triaging` `type/bug` `area/network` 💬1
- [#70907](https://github.com/anomalyco/opencode/issues/70907) server/api: no way to archive or hide a catalog project without deleting its directory `type/feature` `area/sdk-api` `version/v2` `platform/linux` 💬1
- [#70900](https://github.com/anomalyco/opencode/issues/70900) core: inject arguments into skills ($ARGUMENTS, $1, $name) `type/feature` `area/plugins` `version/v2` 💬1
- [#70897](https://github.com/anomalyco/opencode/issues/70897) GO API: docs Privacy table "0 days" disagrees with Console #privacy for GLM, MiniMax, Hy4 and Kimi K3.1 Pro `reproduced` `type/bug` `area/sdk-api` `inference/go` 💬1
- [#70895](https://github.com/anomalyco/opencode/issues/70895) [FEATURE]: Add /disconnect (or /logout) slash command to remove a connected provider `type/feature` `area/tui` `version/v2` 💬1
- [#70888](https://github.com/anomalyco/opencode/issues/70888) Project experimental block overwrites unrelated global experimental settings instead of merging per key `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#70885](https://github.com/anomalyco/opencode/issues/70885) Runtime MCP toggle connects in the path spelling of the window that toggled; sessions at a symlink/realpath variant receive no tools `type/bug` `status/repro-simulated` `area/mcp` `version/v2` 💬1

#### 🔒 Closed Issues
- [#47998](https://github.com/anomalyco/opencode/issues/47998) tui: saved tabs are shared between local and remote servers
- [#66562](https://github.com/anomalyco/opencode/issues/66562) desktop: quoting a long passage makes the comment box lag and freeze
- [#70376](https://github.com/anomalyco/opencode/issues/70376) [FEATURE]: OpenCode Go: add GPT-6.3 Astra xhigh and Claude Fable 5.2 xhigh at Go subscription pricing
- [#62523](https://github.com/anomalyco/opencode/issues/62523) session: event_sequence starts at 0 for sessions without a counter row, then every insert fails UNIQUE(session_id, seq) (repro on 2.2.6)
- [#51144](https://github.com/anomalyco/opencode/issues/51144) v2: sessions with path=NULL (around v1's add_session_path schema change) are missing from project session lists
- [#70825](https://github.com/anomalyco/opencode/issues/70825) fix(acp): `session/fork` and `session/load` drop live mode/model selection from `session/set_mode` and `session/set_config_option`
- [#70860](https://github.com/anomalyco/opencode/issues/70860) opencode-native: TS session panels get an empty PanelInput.sessionID
- [#70858](https://github.com/anomalyco/opencode/issues/70858) opencode-native: <text id> is dropped, so scrollChildIntoView does nothing
- [#62548](https://github.com/anomalyco/opencode/issues/62548) websearch: the year in the tool description invalidates every session's prompt cache at the new year
- [#58543](https://github.com/anomalyco/opencode/issues/58543) migration: sessions created via 1.19 /api/session lose all messages on v1->v2 migration (2.1.3)
- [#54489](https://github.com/anomalyco/opencode/issues/54489) core: allow instruction files to be named after the project instead of hardcoded AGENTS.md
- [#70884](https://github.com/anomalyco/opencode/issues/70884) [Bug] session stats can emit negative model token counters
- [#45230](https://github.com/anomalyco/opencode/issues/45230) question tool: custom answer option cannot be disabled because "custom" is missing from the Prompt schema
- [#59730](https://github.com/anomalyco/opencode/issues/59730) server: integration.connect.* and integration.oauth.* return IntegrationNotFound until the location's plugins activate
- [#61391](https://github.com/anomalyco/opencode/issues/61391) core: boundImages spends its image-budget cut on remote images that carry no payload
- [#61235](https://github.com/anomalyco/opencode/issues/61235) Plugin `ctx.session.get` rejects with internal `Session.NotFoundError`, not the published `SessionNotFoundError`
- [#62247](https://github.com/anomalyco/opencode/issues/62247) [BUG] apply_patch: NFC/NFD context mismatch still reproduces closed issue 31651
- [#60693](https://github.com/anomalyco/opencode/issues/60693) tui: prompt stash isn't shared between running TUIs, and popping deletes other terminals' stashes
- [#67140](https://github.com/anomalyco/opencode/issues/67140) macOS differential updates re-download unchanged renderer fonts and document WASM
- [#69217](https://github.com/anomalyco/opencode/issues/69217) [FEATURE]: One-click "Open in default browser" button in the browser panel address bar
- [#70828](https://github.com/anomalyco/opencode/issues/70828) opencode-go: muse-spark-1.3-contributor fails every request with Upstream returned 401
- [#70785](https://github.com/anomalyco/opencode/issues/70785) read: a file with one very long line fails instead of returning a truncated page
- [#55609](https://github.com/anomalyco/opencode/issues/55609) V2 web search ignores valid SSE data fields without a space
- [#60306](https://github.com/anomalyco/opencode/issues/60306) glob: literal null and undefined directory names search the workspace root
- [#70915](https://github.com/anomalyco/opencode/issues/70915) [Bug] Frequent `websocket_connection_limit_reached` error with DeepSeek Flash model
- [#70888](https://github.com/anomalyco/opencode/issues/70888) Project experimental block overwrites unrelated global experimental settings instead of merging per key
- [#56217](https://github.com/anomalyco/opencode/issues/56217) cli: plugin add appends a second entry for an already-configured package
- [#59192](https://github.com/anomalyco/opencode/issues/59192) core: cancelled job waiter removes a same-ID replacement blocker
- [#56769](https://github.com/anomalyco/opencode/issues/56769) build: --single --baseline still builds two binaries on linux x64
- [#60307](https://github.com/anomalyco/opencode/issues/60307) core: glob and grep rewrite literal backslashes in Unix filenames

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,371 · **Open issues:** 2,662 · **Last push:** <1h ago

On December 14, 2026, Qwen Code released version v0.30.0, introducing a new AI title generation button in the Web Shell sidebar that allows real-time draft filling without overwriting current titles, alongside significant improvements to hooks with persistent disabling and session-scoped circuit breaking. The SDK TypeScript released v0.1.52, bundling the latest CLI version, while the desktop app also updated to v0.30.0, optimizing various testing and CI processes. Among the merged pull requests was a critical refactor to ensure error handling on TypeScript file sizes, aimed at improving continuous integration stability. A notable hot issue raised today involves the `session/set_model` command, which inadvertently overwrites the global settings file, potentially disrupting user sessions.

#### 🚀 New Releases
- [v0.30.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.0) Release v0.30.0
- [sdk-typescript-v0.1.52](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.52) SDK TypeScript Release v0.1.52
- [desktop-v0.30.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.0) Qwen Code Desktop v0.30.0

#### ✅ Merged PRs
- [#20461](https://github.com/QwenLM/qwen-code/pull/20461) refactor(ci): scope TypeScript file-size guard to PR diffs and remove static manifest
- [#20486](https://github.com/QwenLM/qwen-code/pull/20486) fix(web-shell): reuse cached Managed tool details when reopening a card
- [#20310](https://github.com/QwenLM/qwen-code/pull/20310) refactor(core): share one NDJSON frame machine across session-scan streams

#### 🐛 New Issues
- [#20439](https://github.com/QwenLM/qwen-code/issues/20439) [ACP] `session/set_model` overwrites global `~/.qwen/settings.json` by default and pollutes subsequent independent sessions `priority/P2` `type/bug` `category/cli` `scope/model-switching` 💬4
- [#20504](https://github.com/QwenLM/qwen-code/issues/20504) Web Shell: creating a workspace session with a non-default model selected fails — "Per-call modelServiceId is only supported for standalone session creation" `priority/P1` `type/bug` `scope/web-shell` 💬3
- [#20469](https://github.com/QwenLM/qwen-code/issues/20469) deflake: packages/web-shell/client/e2e/web-shell.workspace-sidebar.spec.ts › drag sorts, temporarily collapses and restores mixed expansion and Show more @smoke `priority/P2` `type/bug` `scope/testing` `status/ready-for-agent` 💬3
- [#20442](https://github.com/QwenLM/qwen-code/issues/20442) ci: main is red on the TS file-size ratchet — daemon/types.ts is 6854 lines against a 6846 pin, turning three required checks red on every full-profile PR `priority/P2` `type/bug` `category/development` `scope/ci-cd` 💬3
- [#20470](https://github.com/QwenLM/qwen-code/issues/20470) Managed Web Shell refetches saved tool details when a card is reopened `priority/P3` `type/bug` `scope/web-shell` `area: managed` 💬2
- [#20502](https://github.com/QwenLM/qwen-code/issues/20502) Reduce CI runner time by sharing one CLI build across Managed Agent loop modes `priority/P2` `type/feature-request` `category/development` `scope/ci-cd` 💬2
- [#20501](https://github.com/QwenLM/qwen-code/issues/20501) fix(extensions): restore prior host-local sibling slot and skill overrides when declaration write fails `priority/P2` `type/bug` `category/core` `scope/extensions` 💬2
- [#20476](https://github.com/QwenLM/qwen-code/issues/20476) SSH workspace file capability probe can fail with Broken pipe when --help exits before the stdin write `priority/P3` `type/bug` `managed-agent-server` 💬2
- [#20499](https://github.com/QwenLM/qwen-code/issues/20499) Main CI failed: SDK Java — ManagedSessionGuardConvoyIT.ordinaryAuthorizationLocksTheSessionRootBeforeTheHead (+2 more) `status/needs-triage` `type/bug` 💬1

#### 🔒 Closed Issues
- [#14957](https://github.com/QwenLM/qwen-code/issues/14957) Main CI failed: E2E Tests — no test identified (latest: 2026-12-14)
- [#15038](https://github.com/QwenLM/qwen-code/issues/15038) Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-14)
- [#19272](https://github.com/QwenLM/qwen-code/issues/19272) Sandbox startup errors print a failure but the process still exits 0
- [#20273](https://github.com/QwenLM/qwen-code/issues/20273) Main CI failed: Managed Agent gate — ManagedAgentAcpP2bIntegrationTest.shellExecutesAsynchronouslyOnBoundSessionOverHttpAndWebSocketAndMapsTimeout…
- [#11100](https://github.com/QwenLM/qwen-code/issues/11100) fix(web-shell): the transcript entry still carries the daemon hook runtime
- [#12368](https://github.com/QwenLM/qwen-code/issues/12368) Deferred review findings from PR #12362: fix(web-shell): restore mobile history navigation
- [#20442](https://github.com/QwenLM/qwen-code/issues/20442) ci: main is red on the TS file-size ratchet — daemon/types.ts is 6854 lines against a 6846 pin, turning three required checks red on every full-profile PR
- [#10573](https://github.com/QwenLM/qwen-code/issues/10573) ci: follow-ups from #10552 — runner.environment fallback, flock budget, ECS prefix scope, prettier cleanup
- [#14250](https://github.com/QwenLM/qwen-code/issues/14250) Managed Agent EventTransport: envelopes sent during a broker outage of more than a few seconds are dropped, not buffered
- [#19333](https://github.com/QwenLM/qwen-code/issues/19333) Web Shell: bound scheduled-task sessions listed while empty — zero-content rows for not-yet-fired tasks carry no information
- [#20470](https://github.com/QwenLM/qwen-code/issues/20470) Managed Web Shell refetches saved tool details when a card is reopened
- [#16392](https://github.com/QwenLM/qwen-code/issues/16392) Let the model replace a junk tool result with a one-line summary (model-judged context pruning)
- [#12133](https://github.com/QwenLM/qwen-code/issues/12133) Deferred review findings from PR #12117: fix(ci): retry the failure watcher's job-log download once (#12112)
- [#20000](https://github.com/QwenLM/qwen-code/issues/20000) 🎉 Qwen Code at 20,000: a community milestone
- [#19660](https://github.com/QwenLM/qwen-code/issues/19660) Model may keep treating image_gen as unavailable after configuring an image model mid-session
- [#19277](https://github.com/QwenLM/qwen-code/issues/19277) Honor extension skillStates defaults in Managed Agent
- [#20167](https://github.com/QwenLM/qwen-code/issues/20167) ACP shared loop: Send now that cuts a Stop-hook continuation keeps stop_hook_active and the block count
- [#18098](https://github.com/QwenLM/qwen-code/issues/18098) Reuse one touch-caret layout fingerprint per arrow-key press
- [#20258](https://github.com/QwenLM/qwen-code/issues/20258) test(managed-agent): pin the unpinned tool-details branches from #20231 and wire Web Shell cards
- [#13620](https://github.com/QwenLM/qwen-code/issues/13620) Deferred review findings from PR #13554: feat(managed-agent): Collect retired stream-capture tool outputs (#13534)
- [#11954](https://github.com/QwenLM/qwen-code/issues/11954) Fleet Shepherd Dashboard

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

**Stars:** 396,141 · **Open issues:** 10,613 · **Last push:** <1h ago

On December 14, 2026, OpenClaw released version v2026.12.12-beta.3, introducing important features such as persistent reasoning enhancements that allow GPT-6.3 Astra chats to maintain context when toggling persistent reasoning, complete tool results delivery, and better conversation management post-compaction. Additionally, the v2026.11.33 release focused on critical security updates and performance improvements. Among the merged pull requests, notable fixes include ensuring that long side questions reply after 15 minutes and addressing silent segment issues in chat responses. However, a highly significant new issue was reported regarding the GPT-6.3 Astra budget compaction failing with a CodexApiError validation error, potentially impacting user experience.

#### 🚀 New Releases
- [v2026.12.12-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.3) openclaw 2026.12.12-beta.3
- [v2026.11.33](https://github.com/openclaw/openclaw/releases/tag/v2026.11.33) openclaw 2026.11.33

#### ✅ Merged PRs
- [#222306](https://github.com/openclaw/openclaw/pull/222306) fix: let long /btw side questions reply after 15 minutes
- [#182681](https://github.com/openclaw/openclaw/pull/182681) fix(android): keep Talk replies in the selected conversation
- [#222345](https://github.com/openclaw/openclaw/pull/222345) refactor(test): remove script test comments (batch 17)
- [#222340](https://github.com/openclaw/openclaw/pull/222340) refactor(test): remove script test comments (batch 12)
- [#222335](https://github.com/openclaw/openclaw/pull/222335) refactor(test): remove script test comments (batch 7)
- [#217168](https://github.com/openclaw/openclaw/pull/217168) fix: separate ACP replies and hide silent segments in chat
- [#222358](https://github.com/openclaw/openclaw/pull/222358) refactor(test): remove Python script test comments
- [#222357](https://github.com/openclaw/openclaw/pull/222357) refactor(test): remove script test comments (batch 28)
- [#222356](https://github.com/openclaw/openclaw/pull/222356) refactor(test): remove script test comments (batch 27)
- [#222355](https://github.com/openclaw/openclaw/pull/222355) refactor(test): remove script test comments (batch 26)
- [#222354](https://github.com/openclaw/openclaw/pull/222354) refactor(test): remove script test comments (batch 25)
- [#222353](https://github.com/openclaw/openclaw/pull/222353) refactor(test): remove script test comments (batch 24)
- [#222352](https://github.com/openclaw/openclaw/pull/222352) refactor(test): remove script test comments (batch 23)
- [#222351](https://github.com/openclaw/openclaw/pull/222351) refactor(test): remove script test comments (batch 22)
- [#222350](https://github.com/openclaw/openclaw/pull/222350) refactor(test): remove script test comments (batch 21)
- [#222349](https://github.com/openclaw/openclaw/pull/222349) refactor(test): remove script test comments (batch 20)
- [#222347](https://github.com/openclaw/openclaw/pull/222347) refactor(test): remove script test comments (batch 19)
- [#222346](https://github.com/openclaw/openclaw/pull/222346) refactor(test): remove script test comments (batch 18)
- [#215217](https://github.com/openclaw/openclaw/pull/215217) fix: ask before guided onboarding installs a background Gateway service
- [#222344](https://github.com/openclaw/openclaw/pull/222344) refactor(test): remove script test comments (batch 16)
- [#222343](https://github.com/openclaw/openclaw/pull/222343) refactor(test): remove script test comments (batch 15)
- [#222342](https://github.com/openclaw/openclaw/pull/222342) refactor(test): remove script test comments (batch 14)
- [#222341](https://github.com/openclaw/openclaw/pull/222341) refactor(test): remove script test comments (batch 13)
- [#222339](https://github.com/openclaw/openclaw/pull/222339) refactor(test): remove script test comments (batch 11)
- [#222338](https://github.com/openclaw/openclaw/pull/222338) refactor(test): remove script test comments (batch 10)
- [#222337](https://github.com/openclaw/openclaw/pull/222337) refactor(test): remove script test comments (batch 9)
- [#222336](https://github.com/openclaw/openclaw/pull/222336) refactor(test): remove script test comments (batch 8)
- [#219541](https://github.com/openclaw/openclaw/pull/219541) fix: let classic ACP agents call OpenClaw tools during a turn
- [#222334](https://github.com/openclaw/openclaw/pull/222334) refactor(test): remove script test comments (batch 6)
- [#222333](https://github.com/openclaw/openclaw/pull/222333) refactor(test): remove script test comments (batch 5)
- [#222332](https://github.com/openclaw/openclaw/pull/222332) refactor(test): remove script test comments (batch 4)
- [#222330](https://github.com/openclaw/openclaw/pull/222330) refactor(test): remove script test comments (batch 3)
- [#222328](https://github.com/openclaw/openclaw/pull/222328) refactor(test): remove script test comments (batch 2)
- [#222327](https://github.com/openclaw/openclaw/pull/222327) refactor(test): remove script test comments (batch 1)
- [#222314](https://github.com/openclaw/openclaw/pull/222314) fix: isolate native lease renewal warnings in tests
- [#219495](https://github.com/openclaw/openclaw/pull/219495) docs: add OpenClaw 2026.12.11 patch release notes
- [#219384](https://github.com/openclaw/openclaw/pull/219384) fix: deliver the agent's answer when a node turn starts a background command
- [#217115](https://github.com/openclaw/openclaw/pull/217115) test(acpx): prove a failed ACP model request adds no assistant reply
- [#222264](https://github.com/openclaw/openclaw/pull/222264) fix(mistral): refresh direct API catalog and send supported reasoning efforts
- [#222303](https://github.com/openclaw/openclaw/pull/222303) perf(sessions): deduplicate and batch cold archive search authorization
- [#221839](https://github.com/openclaw/openclaw/pull/221839) fix: keep installed skill tools available under narrow tool grants
- [#221901](https://github.com/openclaw/openclaw/pull/221901) fix(line): use corrected group messages when steering an active reply
- [#222038](https://github.com/openclaw/openclaw/pull/222038) fix: keep agent workspaces when retrying a state-only uninstall
- [#222296](https://github.com/openclaw/openclaw/pull/222296) fix(acpx): bound replayed history without cutting off the current turn
- [#222308](https://github.com/openclaw/openclaw/pull/222308) fix: refresh Google models in release live tests
- [#222281](https://github.com/openclaw/openclaw/pull/222281) fix: keep your place in Activity when going back right after scrolling
- [#222172](https://github.com/openclaw/openclaw/pull/222172) fix: let steering use the active reply model
- [#222302](https://github.com/openclaw/openclaw/pull/222302) fix(agents): drop the bounded-context notice from model switch views
- [#217969](https://github.com/openclaw/openclaw/pull/217969) fix: make security audit --fix close nested open group policies
- [#217876](https://github.com/openclaw/openclaw/pull/217876) fix(security): warn when OpenClaw state or config is in iCloud Drive
- [#222145](https://github.com/openclaw/openclaw/pull/222145) fix(skill-creator): resolve output path in package test assertion
- [#222280](https://github.com/openclaw/openclaw/pull/222280) fix: account for scheduled webhooks read by CLI plugins before launch
- [#209340](https://github.com/openclaw/openclaw/pull/209340) fix: MCP server questions never reach Telegram or other chat channels
- [#221993](https://github.com/openclaw/openclaw/pull/221993) fix(imessage): use corrected group messages when answering queued questions
- [#222297](https://github.com/openclaw/openclaw/pull/222297) perf(gateway): reuse retained partitions for sessions.list includePeople
- [#222207](https://github.com/openclaw/openclaw/pull/222207) fix: let long-running channel turns reply after 24 hours
- [#213741](https://github.com/openclaw/openclaw/pull/213741) improve(ui): show sessions by agent in the sidebar
- [#222287](https://github.com/openclaw/openclaw/pull/222287) fix: keep routine legacy imports from delaying Gateway readiness
- [#216387](https://github.com/openclaw/openclaw/pull/216387) fix: keep your place in Debug when going back or forward
- [#222292](https://github.com/openclaw/openclaw/pull/222292) fix(cron): synchronize startup tests with catch-up jobs and provisioning
- [#222258](https://github.com/openclaw/openclaw/pull/222258) fix(maintainers): keep PR workflows running when owner display names change
- [#213981](https://github.com/openclaw/openclaw/pull/213981) fix(frv): retry one npm source worker and its dependent seals
- [#222236](https://github.com/openclaw/openclaw/pull/222236) fix(ui): keep saved chat history out of live reply announcements
- [#221927](https://github.com/openclaw/openclaw/pull/221927) fix(whatsapp): keep whatsapp_call listed on turns without a WhatsApp requester
- [#218894](https://github.com/openclaw/openclaw/pull/218894) fix(release): accept npm 12 exact-version JSON
- [#218196](https://github.com/openclaw/openclaw/pull/218196) fix(ci): split Knowledge tests into bounded hosted release jobs
- [#218198](https://github.com/openclaw/openclaw/pull/218198) fix(ci): give system-runtime tests a dedicated hosted release job
- [#217337](https://github.com/openclaw/openclaw/pull/217337) perf(ci): share worker preparation in split Node extension batches
- [#222211](https://github.com/openclaw/openclaw/pull/222211) fix: keep main-session reminders going to the owner when another allowed user DMs
- [#212694](https://github.com/openclaw/openclaw/pull/212694) fix(release): make npm rebuild timestamps reproducible
- [#216270](https://github.com/openclaw/openclaw/pull/216270) fix: keep your place in Logs when you go back or forward
- [#222294](https://github.com/openclaw/openclaw/pull/222294) improve: speed up serial test typechecks on 8-CPU runners
- [#218643](https://github.com/openclaw/openclaw/pull/218643) fix(install): terminate the direct probe at its deadline
- [#222291](https://github.com/openclaw/openclaw/pull/222291) fix(release): verify notes audits beyond a shallow publisher checkout
- [#219507](https://github.com/openclaw/openclaw/pull/219507) fix: keep Claude fork screenshots linked to their messages
- [#222265](https://github.com/openclaw/openclaw/pull/222265) perf(sessions): skip compacted history for unbounded context and seed reads
- [#222187](https://github.com/openclaw/openclaw/pull/222187) fix(protocol): accept update refusals without a run ID
- [#222268](https://github.com/openclaw/openclaw/pull/222268) fix(agents): keep late-resolved attachments with their admission in the history window
- [#222240](https://github.com/openclaw/openclaw/pull/222240) refactor: simplify model status auth summaries
- [#222271](https://github.com/openclaw/openclaw/pull/222271) fix: keep queued follow-up tool summaries out of the WebChat answer
- [#222267](https://github.com/openclaw/openclaw/pull/222267) fix(tlon): report actions rejected over SSE
- [#222255](https://github.com/openclaw/openclaw/pull/222255) fix: keep sent video previews and controls inside the chat column
- [#222275](https://github.com/openclaw/openclaw/pull/222275) test(ui): verify Memory Import Back restores the Settings tab
- [#222263](https://github.com/openclaw/openclaw/pull/222263) refactor(process): simplify command failure and output handling
- [#216893](https://github.com/openclaw/openclaw/pull/216893) fix: keep your place in Activity after opening a chat
- [#222138](https://github.com/openclaw/openclaw/pull/222138) fix: keep a cancelled subagent's partial reply in history
- [#222261](https://github.com/openclaw/openclaw/pull/222261) docs(subagents): note agentToAgent send grants under self visibility
- [#222226](https://github.com/openclaw/openclaw/pull/222226) fix(process): keep Windows CLI sessions alive between turns
- [#222241](https://github.com/openclaw/openclaw/pull/222241) fix(acpx): allow OpenClaw tools in contained Antigravity turns
- [#222242](https://github.com/openclaw/openclaw/pull/222242) fix(usage): keep large overviews within the worker memory limit
- [#217542](https://github.com/openclaw/openclaw/pull/217542) fix(doctor): repair legacy session entries on PostgreSQL installations
- [#222184](https://github.com/openclaw/openclaw/pull/222184) fix(models): reject unrepresentable --agent ids instead of targeting main
- [#222238](https://github.com/openclaw/openclaw/pull/222238) improve: speed up serial test typechecks on midsize workers
- [#222203](https://github.com/openclaw/openclaw/pull/222203) fix(ios): keep the chat shortcut hidden on short pulls
- [#218666](https://github.com/openclaw/openclaw/pull/218666) fix(knowledge): keep imports running when access increases
- [#219157](https://github.com/openclaw/openclaw/pull/219157) fix: refresh Linux Gateways with legacy profile unit names
- [#222237](https://github.com/openclaw/openclaw/pull/222237) perf(db,diff): log >=100ms SQL statements and parallelize uncommitted checkout diffs
- [#222239](https://github.com/openclaw/openclaw/pull/222239) fix(agents): let a blocked subagent ask and be continued
- [#222232](https://github.com/openclaw/openclaw/pull/222232) fix(acpx): pass the current message to before_prompt_build
- [#217035](https://github.com/openclaw/openclaw/pull/217035) improve(ci): skip duplicate checkout in the FRV verifier
- [#208983](https://github.com/openclaw/openclaw/pull/208983) feat(agents): bounded history for direct API model switches and fallbacks
- [#222229](https://github.com/openclaw/openclaw/pull/222229) refactor: simplify streamed replies around tool calls
- [#216663](https://github.com/openclaw/openclaw/pull/216663) fix(doctor): distinguish deferred plugin upgrades from registration failures
- [#218200](https://github.com/openclaw/openclaw/pull/218200) fix(test): avoid pooled connections in the LINE hosted-media fixture
- [#218197](https://github.com/openclaw/openclaw/pull/218197) fix(bench): retry a confirmed port collision in the Gateway benchmark
- [#222246](https://github.com/openclaw/openclaw/pull/222246) fix(test): pass changed-file lint for the PR cache deferral test
- [#217865](https://github.com/openclaw/openclaw/pull/217865) test(agents): avoid retaining hosts through rejection assertions
- [#218116](https://github.com/openclaw/openclaw/pull/218116) fix(ci): give native candidate cleanup its own budget
- [#222080](https://github.com/openclaw/openclaw/pull/222080) fix: keep agent retries running across config reloads
- [#222234](https://github.com/openclaw/openclaw/pull/222234) refactor(imessage): remove repeated decisions from inbound monitoring
- [#222197](https://github.com/openclaw/openclaw/pull/222197) fix: keep Gateway tools available after a background command finishes
- [#222120](https://github.com/openclaw/openclaw/pull/222120) fix: let cron jobs run other jobs during startup catch-up
- [#222228](https://github.com/openclaw/openclaw/pull/222228) refactor(mcp): share server discovery initialization
- [#222171](https://github.com/openclaw/openclaw/pull/222171) fix: show completed progress updates in Activity instead of the first word
- [#222231](https://github.com/openclaw/openclaw/pull/222231) fix: keep running indicators aligned in Activity
- [#218757](https://github.com/openclaw/openclaw/pull/218757) fix: stop and retry a slow Memory import from the Knowledge page
- [#222009](https://github.com/openclaw/openclaw/pull/222009) fix: keep watched-exit automations running during Run Now
- [#222227](https://github.com/openclaw/openclaw/pull/222227) fix: refuse paired-device steers that cannot reach the worker in time or size
- [#222205](https://github.com/openclaw/openclaw/pull/222205) fix(protocol): preserve required nullable Swift scalars
- [#190042](https://github.com/openclaw/openclaw/pull/190042) fix(release): verify notes against pushed branch
- [#167448](https://github.com/openclaw/openclaw/pull/167448) improve(ai): avoid model runtime imports for API key lookups
- [#167042](https://github.com/openclaw/openclaw/pull/167042) fix: preserve live test failure evidence
- [#166823](https://github.com/openclaw/openclaw/pull/166823) test(gateway): settle config before plugin cleanup RPCs
- [#166742](https://github.com/openclaw/openclaw/pull/166742) ci: bound browser and ripgrep installation steps
- [#216404](https://github.com/openclaw/openclaw/pull/216404) fix: keep your place in Portals history
- [#200362](https://github.com/openclaw/openclaw/pull/200362) fix(pr): continue corrections at the published head
- [#166269](https://github.com/openclaw/openclaw/pull/166269) fix(gateway): preserve queued abort metadata
- [#218841](https://github.com/openclaw/openclaw/pull/218841) docs(release): let Tideclaw approve automated Windows Store requests
- [#150665](https://github.com/openclaw/openclaw/pull/150665) fix(ui): approval waiting status disappears during startup
- [#220094](https://github.com/openclaw/openclaw/pull/220094) fix: keep the chat draft when choosing Stop from the slash menu
- [#222115](https://github.com/openclaw/openclaw/pull/222115) fix: reply to a message sent mid-turn before the agent waits on a worker
- [#222225](https://github.com/openclaw/openclaw/pull/222225) fix: apply the configured tool policy to ACP sessions' openclaw-tools bridge
- [#216307](https://github.com/openclaw/openclaw/pull/216307) fix: keep your place when revisiting Memory Import
- [#219205](https://github.com/openclaw/openclaw/pull/219205) fix(ios): keep streaming text still when the working indicator has its own row
- [#222186](https://github.com/openclaw/openclaw/pull/222186) chore(deps): remove four expired exceptions to the seven-day rule
- [#219497](https://github.com/openclaw/openclaw/pull/219497) fix: open your own files from sessions in a folder on a paired device
- [#222221](https://github.com/openclaw/openclaw/pull/222221) test(gateway): isolate the prepared PR retention heap check
- [#222212](https://github.com/openclaw/openclaw/pull/222212) refactor(tlon): share routing for live and approved messages
- [#222216](https://github.com/openclaw/openclaw/pull/222216) improve: speed up extension typechecks on midsize workers
- [#218694](https://github.com/openclaw/openclaw/pull/218694) fix: use corrected group history when steering an active reply

#### 🐛 New Issues
- [#221883](https://github.com/openclaw/openclaw/issues/221883) [Bug]: GPT-6.3 Astra budget compaction repeatedly fails with CodexApiError validation_error and summary_failed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬4
- [#222219](https://github.com/openclaw/openclaw/issues/222219) [Feature]: Remember and protect custom workspaces across config resets and state-only uninstalls `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#222146](https://github.com/openclaw/openclaw/issues/222146) [Bug]: Production dependency check fails on chat model provider ordering `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬3
- [#221865](https://github.com/openclaw/openclaw/issues/221865) [Bug]: Windows: 1.59 s Gateway main-thread stall during post-ready chat-handler warm-up `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬3
- [#221764](https://github.com/openclaw/openclaw/issues/221764) [Bug]: `config set` silently deletes sibling entries from per-agent models, channel accounts, MCP servers, and secret providers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#222276](https://github.com/openclaw/openclaw/issues/222276) [Bug]: Embedded Memory Import test expects the wrong page after Back `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` 💬2
- [#222252](https://github.com/openclaw/openclaw/issues/222252) Windows 11: runtime viability probe flashes console windows (success not cached, no windowsHide) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#222084](https://github.com/openclaw/openclaw/issues/222084) [Bug]: Cancelling a subagent from its parent loses the child's partial reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#222177](https://github.com/openclaw/openclaw/issues/222177) [Bug]: `openclaw update --tag ./openclaw.tgz` repacks the local archive with npm pack, about 12 s for a byte-identical file `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬2
- [#222026](https://github.com/openclaw/openclaw/issues/222026) Windows 11 RedirectionGuard crashes release launcher and update slot readers on NTFS junction `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#222152](https://github.com/openclaw/openclaw/issues/222152) progress_card: allow more than one in_progress step for parallel work `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#222109](https://github.com/openclaw/openclaw/issues/222109) Error: Invalid background result placement marker fails message dispatch intermittently on long-lived session `P2` `impact:session-state` `impact:message-loss` 💬2
- [#222030](https://github.com/openclaw/openclaw/issues/222030) [Feature]: make the web_search output character budget configurable `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#221791](https://github.com/openclaw/openclaw/issues/221791) macOS app: chat WebContent process stuck at 100% CPU, blocks clicks/typing (scroll still works), drains battery with lid closed `P1` `clawsweeper:needs-info` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` 💬2
- [#221987](https://github.com/openclaw/openclaw/issues/221987) iOS chat rebuilds finished turns when sending the next question `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#221928](https://github.com/openclaw/openclaw/issues/221928) QA Lab web search tests repeat the same tool setup `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬2
- [#221834](https://github.com/openclaw/openclaw/issues/221834) [Bug]: claude-cli session resets (`prompt-tools`) on every switch between WhatsApp turns and agent/background turns, because `whatsapp_call` and `ask_user` are added per turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#221876](https://github.com/openclaw/openclaw/issues/221876) Provide a replacement for post-compaction re-injection of AGENTS.md constraints (retired `postCompactionSections`) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#221875](https://github.com/openclaw/openclaw/issues/221875) [Bug]: A newer CLI cannot remove the config key it has itself retired — `config patch` is blocked by the retired key `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#221706](https://github.com/openclaw/openclaw/issues/221706) OpenGrep help is empty after its comment-backed usage block was removed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#221693](https://github.com/openclaw/openclaw/issues/221693) Installer network-budget check fails after generated markers were removed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#221172](https://github.com/openclaw/openclaw/issues/221172) Older session databases can fail to queue their first input `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#220768](https://github.com/openclaw/openclaw/issues/220768) Control UI config read revocation test can fail before the request starts `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬2
- [#221707](https://github.com/openclaw/openclaw/issues/221707) The SQLite reply-transfer benchmark exits before preparing its receiver. `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#221765](https://github.com/openclaw/openclaw/issues/221765) [Bug]: Matrix reply text is lost when the attachment download returns 404 `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#221552](https://github.com/openclaw/openclaw/issues/221552) Core lint fails on the redacted skill API key branch `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#222329](https://github.com/openclaw/openclaw/issues/222329) The package scripts check rejects the third macOS CI partition `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222321](https://github.com/openclaw/openclaw/issues/222321) [Bug]: Switching back to the already-serving release leaves a pending update trial armed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222325](https://github.com/openclaw/openclaw/issues/222325) Security audit flags official plugins as unpinned after gateway startup normalizes pinned install specs to bare package names `security` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#222324](https://github.com/openclaw/openclaw/issues/222324) [Feature]: `models auth login --provider openai` silently reuses the Codex CLI sign-in; offer a separate sign-in when the user keeps using Codex `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222319](https://github.com/openclaw/openclaw/issues/222319) OpenAI device-code sign-in is blocked behind fake-IP proxies, although the OAuth token request to the same host allows them `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#222058](https://github.com/openclaw/openclaw/issues/222058) Reduce the time to accept a message while other sessions are writing to the same agent database `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222315](https://github.com/openclaw/openclaw/issues/222315) [Bug]: claude-cli: computer rejects a valid frameId with "no screenshot of this computer has been taken yet" after the MCP loopback rebuilds its tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222312](https://github.com/openclaw/openclaw/issues/222312) [Bug]: Agent command reports successful delivery when only the attachment warning was sent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222311](https://github.com/openclaw/openclaw/issues/222311) Enabled command automation creation succeeds despite a sandbox-required role `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222307](https://github.com/openclaw/openclaw/issues/222307) Knowledge scribe Learn from Slack: Slackbot DM retried every run (channel_not_found) and manifests staged outside the workspace `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222304](https://github.com/openclaw/openclaw/issues/222304) [Bug]: sessions.patch sandboxMode switch mid-session leaves Code Mode unusable (exec becomes a plain shell, catalog tools unreachable) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#222305](https://github.com/openclaw/openclaw/issues/222305) [Bug]: MCP calls in Code Mode fail with "missing its owned guest projection" when the tool is denied by policy or after a plugin reloadAndResume `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222129](https://github.com/openclaw/openclaw/issues/222129) skill-creator: test_package_skill fails on macOS when TMPDIR is a symlinked path (/var vs /private/var) `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222029](https://github.com/openclaw/openclaw/issues/222029) [Bug]: Retrying uninstall --state deletes the agent workspaces the first run preserved `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#222298](https://github.com/openclaw/openclaw/issues/222298) Android: rewording a manual resource key strands all 21 locale files on the old translation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222295](https://github.com/openclaw/openclaw/issues/222295) Slack: generate session titles for thread sessions (parity with Telegram/Discord) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222288](https://github.com/openclaw/openclaw/issues/222288) [Bug]: Downgrading a plugin to a version with a stricter configSchema is rejected at runtime because the newer version's schema defaults stay in the runtime config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222282](https://github.com/openclaw/openclaw/issues/222282) [Bug]: Codex harness 'workspace routing discovery failed | -32603' during a WAN drop is recorded as errorReason unknown, not a transient network error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222270](https://github.com/openclaw/openclaw/issues/222270) Doctor skips legacy Gateway cleanup when the command path contains openclaw `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222273](https://github.com/openclaw/openclaw/issues/222273) [Bug][macOS][Release blocker requested] 2026.12.10: update relaunch repeatedly demands credential repair during offline maintenance `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#222251](https://github.com/openclaw/openclaw/issues/222251) [Bug]: Tlon reports success for actions rejected over SSE `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#222254](https://github.com/openclaw/openclaw/issues/222254) [Bug]: Sent video previews can overflow the chat column and crowd playback controls `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222272](https://github.com/openclaw/openclaw/issues/222272) [Feature]: Select iFLYTEK Spark X2.6 and X2.6-4B during OpenClaw model setup `P2` `impact:ux-friction` 💬1
- [#222269](https://github.com/openclaw/openclaw/issues/222269) Codex: rejected gateway_exec call followed by sessions_yield triggers a false Telegram failure `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#222217](https://github.com/openclaw/openclaw/issues/222217) Activity loses the selected session when returning from Chat `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#222274](https://github.com/openclaw/openclaw/issues/222274) [Bug]: message tool advertises actions the target channel does not support (download-file offered for WhatsApp), failing the whole cron run `P2` `impact:other` 💬1
- [#222253](https://github.com/openclaw/openclaw/issues/222253) [Feature]: Local per-conversation isolated desktops for computer use without cloud workers `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#222183](https://github.com/openclaw/openclaw/issues/222183) models auth logout --agent "<unrepresentable>" silently deletes main agent credentials `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#222202](https://github.com/openclaw/openclaw/issues/222202) iOS: the Sessions hint appears on a slight pull past the last chat message `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222245](https://github.com/openclaw/openclaw/issues/222245) [Bug]: Changed-file lint fails on the PR cache deferral test `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221960](https://github.com/openclaw/openclaw/issues/221960) Parent chat reports failure even after the same worker saves a successful result `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222079](https://github.com/openclaw/openclaw/issues/222079) Agent in-place retry fails when a config reload supersedes model runtime `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222243](https://github.com/openclaw/openclaw/issues/222243) Control UI flashes the default theme on reload and in new session tabs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222196](https://github.com/openclaw/openclaw/issues/222196) Gateway tools fail when a background command wakes the chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222244](https://github.com/openclaw/openclaw/issues/222244) [Bug]: ask_user appends English reply instructions to French prompts and refers to numbers missing from the interactive choices `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222248](https://github.com/openclaw/openclaw/issues/222248) [Bug]: CLI agent_end drops input provenance on inter-session relays and exec completions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222247](https://github.com/openclaw/openclaw/issues/222247) [Bug]: WhatsApp messages from "Restricted chat" conversations (<unavailable type="sender_drop"/>) are dropped silently `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#222075](https://github.com/openclaw/openclaw/issues/222075) Manual cron runs wait for startup catch-up jobs to finish `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222230](https://github.com/openclaw/openclaw/issues/222230) [Bug]: Running indicators do not line up in Activity `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#222149](https://github.com/openclaw/openclaw/issues/222149) [Bug]: Running sessions in Activity can show only the first word of a progress update `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#222008](https://github.com/openclaw/openclaw/issues/222008) [Bug]: CronService.runOnExit drops on-exit automation with already-running when racing with a concurrent run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222113](https://github.com/openclaw/openclaw/issues/222113) Steered user message gets no reply when the turn then yields for a sub-agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222222](https://github.com/openclaw/openclaw/issues/222222) openai-completions route replays MEDIA image parts as unreachable gateway URLs (provider fetch-timeout 400); string tool_choice rejected `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#222118](https://github.com/openclaw/openclaw/issues/222118) [Bug]: Copied links to earlier chat messages open the end of the conversation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222110](https://github.com/openclaw/openclaw/issues/222110) [Bug]: Isolated plugin completions skip the configured fallback after a Claude weekly limit `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222114](https://github.com/openclaw/openclaw/issues/222114) Chat shows no typing while a yielded agent waits on a steered subagent worker `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:linked-pr-open` 💬1
- [#222012](https://github.com/openclaw/openclaw/issues/222012) [Bug]: Fresh group messages are discarded when an earlier reply settles `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222163](https://github.com/openclaw/openclaw/issues/222163) [Feature]: Identify sessions with active automations before a batch CLI archive `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#222201](https://github.com/openclaw/openclaw/issues/222201) Git updates can lose activation when an older launcher is already starting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222126](https://github.com/openclaw/openclaw/issues/222126) [Bug]: CrabBox staging cannot recover after both writer owners are killed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222195](https://github.com/openclaw/openclaw/issues/222195) [Feature]: Keep the Gateway listener across an update or restart, so requests wait instead of being refused `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222088](https://github.com/openclaw/openclaw/issues/222088) Avoid reparsing the pending-input table definition for each message `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222192](https://github.com/openclaw/openclaw/issues/222192) [Feature]: Add MiniMax-M4-Highspeed to the bundled catalog `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `impact:auth-provider` 💬1
- [#222071](https://github.com/openclaw/openclaw/issues/222071) Measure message admission while SQLite startup verification is actually running `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#222066](https://github.com/openclaw/openclaw/issues/222066) Avoid rebuilding the same cleanup queries for every archived transcript in a maintenance batch `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222064](https://github.com/openclaw/openclaw/issues/222064) Restore the session event benchmark’s delivery and payload checks `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222134](https://github.com/openclaw/openclaw/issues/222134) [Bug]: Tlon reports a successful approval or block when the ship rejects the action `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#222178](https://github.com/openclaw/openclaw/issues/222178) [Bug]: idleOnly cron busy-retry backoff caps at a fixed 300 s with no jitter, phase-locking with 5-minute jobs and starving the deferred job `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222091](https://github.com/openclaw/openclaw/issues/222091) Isolated cron runs fail instead of readmitting when the model runtime refreshes before execution `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222155](https://github.com/openclaw/openclaw/issues/222155) [Bug]: Linux/WSL2 systemd gateway updates and restarts wait 5s on RestartSec=5 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222078](https://github.com/openclaw/openclaw/issues/222078) Limit protection reads when only a few transcripts are eligible for archival `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222148](https://github.com/openclaw/openclaw/issues/222148) [Bug]: Activity lists cut off rows above the bottom of the window `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221769](https://github.com/openclaw/openclaw/issues/221769) Bug: Settings → Updates reports “Up to date” on Beta while npm has a newer release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222055](https://github.com/openclaw/openclaw/issues/222055) Skip empty legacy cleanup when opening an already converted local workspace `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222050](https://github.com/openclaw/openclaw/issues/222050) Gateway waits for unrelated transcript writes before marking a finished turn complete `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222124](https://github.com/openclaw/openclaw/issues/222124) [Bug]: Tlon can mistake an earlier summary request for a new question `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#221897](https://github.com/openclaw/openclaw/issues/221897) Activity profiles take too long to show usage on a busy Gateway `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#222087](https://github.com/openclaw/openclaw/issues/222087) Bug: Unicode-equivalent filenames can block saving sandbox changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221969](https://github.com/openclaw/openclaw/issues/221969) [Bug]: Background command waits are misaligned in chat `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222106](https://github.com/openclaw/openclaw/issues/222106) iOS can restore an outdated agent selection after returning to the app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222136](https://github.com/openclaw/openclaw/issues/222136) [Bug]: Control UI dictation returns no text when audio is limited to direct chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#221739](https://github.com/openclaw/openclaw/issues/221739) iOS chat: the working subagent count changes while the same children are active `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222072](https://github.com/openclaw/openclaw/issues/222072) Telegram topic rename reports failure when the requested name already holds `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222096](https://github.com/openclaw/openclaw/issues/222096) Bug: local Telegram typing cooldown logs API errors and stops reply keepalive `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222116](https://github.com/openclaw/openclaw/issues/222116) Command palette test can fail before the transcript index is ready `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222108](https://github.com/openclaw/openclaw/issues/222108) [Feature]: one capability-scoped plugin authority for run and session control `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#221748](https://github.com/openclaw/openclaw/issues/221748) [Bug]: iOS chat cuts off the last line of a reply after a list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:current-main-repro` 💬1
- [#222085](https://github.com/openclaw/openclaw/issues/222085) `/queue debounce:0ms` is rejected although per-channel `debounceMsByChannel: 0` is valid `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222073](https://github.com/openclaw/openclaw/issues/222073) sessions_send loses requester participant attribution after its turn scope drains `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222104](https://github.com/openclaw/openclaw/issues/222104) Update failure: candidate-state-snapshot (2026.9.6) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#222103](https://github.com/openclaw/openclaw/issues/222103) [Feature]: On-device model fallback so iOS chat works without a Gateway connection `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222100](https://github.com/openclaw/openclaw/issues/222100) [Bug]: doctor --session-sqlite --session-sqlite-agent with non-ASCII or invalid id silently mutates main agent SQLite store `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222093](https://github.com/openclaw/openclaw/issues/222093) [Docs Bug]: talk.voice.get/set/complete and sessions.github.action RPCs are undocumented `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222031](https://github.com/openclaw/openclaw/issues/222031) [Docs Bug]: msteams typingIndicator and File Transfer denyPaths/maxBytes are undocumented `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222032](https://github.com/openclaw/openclaw/issues/222032) OC Path JSONL tests duplicate the edit used to check line endings `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#222083](https://github.com/openclaw/openclaw/issues/222083) [Feature]: Local realtime voice provider via gateway-relay (sentence-streaming TTS) `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#222074](https://github.com/openclaw/openclaw/issues/222074) Long Gateway benchmarks stop when the mock model request crosses 4 MiB `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222043](https://github.com/openclaw/openclaw/issues/222043) [Bug]: Git pruning during project session startup can leave an unregistered worktree `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222068](https://github.com/openclaw/openclaw/issues/222068) Measure and reduce session catalog preparation before the first usable chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222069](https://github.com/openclaw/openclaw/issues/222069) Publishing session updates repeats child visibility checks at 65 distinct recipients `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222067](https://github.com/openclaw/openclaw/issues/222067) Title-only searches wait for unrelated session details after an invalidation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#222056](https://github.com/openclaw/openclaw/issues/222056) Allow independent sandbox skill copies to make progress concurrently `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#222065](https://github.com/openclaw/openclaw/issues/222065) [Bug]: Changing a pinned system agent’s workspace in baseline setup disconnects other agents from their files `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222059](https://github.com/openclaw/openclaw/issues/222059) Reduce queued project registry reads when clients reconnect together `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#222052](https://github.com/openclaw/openclaw/issues/222052) Repeated title-only session searches rescan the same visible conversations `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222063](https://github.com/openclaw/openclaw/issues/222063) Measure local workspace preparation with the Gateway process launcher active `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#221984](https://github.com/openclaw/openclaw/issues/221984) iOS: Tool activity can delay the first words of a chat reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#221981](https://github.com/openclaw/openclaw/issues/221981) iOS shows a stale history page before the current page when scrolling stops `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221979](https://github.com/openclaw/openclaw/issues/221979) iOS chat can open the wrong conversation after switching back immediately `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222047](https://github.com/openclaw/openclaw/issues/222047) Simplify how OpenClaw checks model availability and chooses a saved login during OAuth refresh `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:linked-pr-open` 💬1
- [#222053](https://github.com/openclaw/openclaw/issues/222053) Automation changes wait for unrelated conversations before updating the affected chat `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222039](https://github.com/openclaw/openclaw/issues/222039) [Bug]: Uninstalling only a workspace deletes the project’s local Gateway state and sessions `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#222045](https://github.com/openclaw/openclaw/issues/222045) [Feature]: Receive MCP Events over push streams in the mcp-events plugin `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221760](https://github.com/openclaw/openclaw/issues/221760) [Bug]: sessions cleanup --agent with non-ASCII or invalid id silently deletes main agent sessions and transcripts `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬1
- [#222006](https://github.com/openclaw/openclaw/issues/222006) [Bug]: Repeated model fallback updates make a duplicate notice flicker above the chat composer `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222019](https://github.com/openclaw/openclaw/issues/222019) [Bug]: Changing a setting can send an unexpected restart notice to chat `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#222010](https://github.com/openclaw/openclaw/issues/222010) [Bug]: Sessions transcript search fails three browser checks for the request scope `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222014](https://github.com/openclaw/openclaw/issues/222014) [Bug]: firecrawl_search and firecrawl_scrape fail with "needs a Firecrawl API key" when the key is a file-backed SecretRef and another provider is the active web_search provider `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222016](https://github.com/openclaw/openclaw/issues/222016) openclaw update hangs until timeout and exits 0 after a rolled-back trial when Gateway stays unreachable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#222000](https://github.com/openclaw/openclaw/issues/222000) [Bug]: /tools/invoke returns 500 PluginInstanceUnavailableError for a while after a plain Gateway start `P2` `clawsweeper:needs-info` `issue-rating: 🦐 gold shrimp` `impact:other` 💬1
- [#222003](https://github.com/openclaw/openclaw/issues/222003) Update finalization process tests use the checkout instead of the temporary installation `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221998](https://github.com/openclaw/openclaw/issues/221998) [Bug]: google-meet: session stays active with no manualAction after Meet redirects the tab away from the meeting `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#222001](https://github.com/openclaw/openclaw/issues/222001) [Bug]: zoom-meetings: Cloudflare "Just a moment..." interstitial is not reported as manualAction `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#221997](https://github.com/openclaw/openclaw/issues/221997) [Bug]: google-meet: status reports micMuted false when Meet shows "Microphone not found" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#221999](https://github.com/openclaw/openclaw/issues/221999) [Bug]: Gateway and plugins install need write access to the config file's folder, so a read-only config only works inside a writable folder `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221983](https://github.com/openclaw/openclaw/issues/221983) iOS offline history can show earlier answers without their questions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221990](https://github.com/openclaw/openclaw/issues/221990) Model fallback notice shows truncated raw JSON for Google Interactions API 429 and Retry-After errors `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221982](https://github.com/openclaw/openclaw/issues/221982) iOS repeatedly decodes unchanged messages when returning to a saved chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221910](https://github.com/openclaw/openclaw/issues/221910) Telegram can lose a command when the Gateway shuts down before dispatch `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221989](https://github.com/openclaw/openclaw/issues/221989) [Bug]: Control UI stays “Waiting for a background command” after a completed handoff `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221986](https://github.com/openclaw/openclaw/issues/221986) iOS chat repeatedly assembles long replies just to check whether they are visible `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221985](https://github.com/openclaw/openclaw/issues/221985) iOS: Closing a chat can leave its history in memory `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221980](https://github.com/openclaw/openclaw/issues/221980) iOS chat and Talk can appear offline after reconnecting `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221988](https://github.com/openclaw/openclaw/issues/221988) iOS chat decodes full tool arguments just to identify a tool in the transcript `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221978](https://github.com/openclaw/openclaw/issues/221978) iOS chat rebuilds the transcript when every message is distinct `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221967](https://github.com/openclaw/openclaw/issues/221967) [Bug]: Changed-file lint fails on QA Lab quota reset diagnostics `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221964](https://github.com/openclaw/openclaw/issues/221964) Discord: let a requester provide a credential without a public Control UI link `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#221946](https://github.com/openclaw/openclaw/issues/221946) Activity reverses the person and agent avatars shown in Sessions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221952](https://github.com/openclaw/openclaw/issues/221952) Sessions shows subagents as separate conversations when the parent is absent `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221887](https://github.com/openclaw/openclaw/issues/221887) [Bug]: Activity profiles briefly show a red background and session placeholders instead of the profile `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221849](https://github.com/openclaw/openclaw/issues/221849) [Bug]: Model & Effort shows a translation key instead of Persistent `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221922](https://github.com/openclaw/openclaw/issues/221922) [Bug]: /new permanently wedged after a single reply: terminal cleanup step `embedded-registered-resources` never releases (holderObserved:false), unfixed through 2026.12.10 `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#221921](https://github.com/openclaw/openclaw/issues/221921) [Feature]: Play MP4s in Control UI Files and keep portrait videos compact in chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221918](https://github.com/openclaw/openclaw/issues/221918) [Bug]: Explicit OpenAI rows drop catalog compat on the ChatGPT route (caching, Code Mode) `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#221888](https://github.com/openclaw/openclaw/issues/221888) [Bug]: Changing the period hides the entire Activity profile `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221915](https://github.com/openclaw/openclaw/issues/221915) [Bug]: Android app ignores the TLS fingerprint in pairing setup codes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#221890](https://github.com/openclaw/openclaw/issues/221890) [Bug]: iOS chat jumps up and back down as the working indicator disappears `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` 💬1
- [#221886](https://github.com/openclaw/openclaw/issues/221886) Activity can show zero tokens and sessions when a usage report times out `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221891](https://github.com/openclaw/openclaw/issues/221891) [Bug]: iOS chat shows later bullets and headings before earlier bullet text is visible `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#221893](https://github.com/openclaw/openclaw/issues/221893) [Feature]: iOS chat should keep the start of a long reply in view regardless of keyboard state `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221892](https://github.com/openclaw/openclaw/issues/221892) [Bug]: iOS chat updates long Markdown replies in roughly one-second bursts in the simulator `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#221437](https://github.com/openclaw/openclaw/issues/221437) [Bug]: sessions_yield is exempt from the tool repeat guard (repeatable: true) — 1,451 identical nothing_pending calls in one turn `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#221884](https://github.com/openclaw/openclaw/issues/221884) Activity profiles are off-center on wide screens `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221871](https://github.com/openclaw/openclaw/issues/221871) [Bug]: App updates add automatic messages to chat history `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221832](https://github.com/openclaw/openclaw/issues/221832) macOS Git reinstall leaves a running Gateway serving the previous release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#221870](https://github.com/openclaw/openclaw/issues/221870) [Bug]: Compaction starts an MCP server that `tools.deny` excludes; `openclaw agent exec` ignores legacy `tools.exec.security` / `ask` `bug` `security` `bug:behavior` `P1` 💬1
- [#221860](https://github.com/openclaw/openclaw/issues/221860) [Bug]: A small saved photo can prevent Codex from resuming a chat `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221853](https://github.com/openclaw/openclaw/issues/221853) [Bug]: Control UI can put text in the previous chat’s draft after a sidebar switch `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#221851](https://github.com/openclaw/openclaw/issues/221851) [Bug]: Control UI: New session model picker cuts the model name although there is room to show it `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221848](https://github.com/openclaw/openclaw/issues/221848) Update failure: candidate-gateway-startup (2026.11.7) `P2` `impact:ux-friction` 💬1
- [#221841](https://github.com/openclaw/openclaw/issues/221841) [Feature]: iOS model picker ignores gateway-configured provider icons and draws a cube `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221810](https://github.com/openclaw/openclaw/issues/221810) [Bug]: iOS chat keeps the keyboard open after sending a message `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221838](https://github.com/openclaw/openclaw/issues/221838) [Bug]: Managed GitHub identity (tools.github) disables OpenAI hosted web_search on Codex turns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221830](https://github.com/openclaw/openclaw/issues/221830) Queued WebChat follow-ups can display repeated reply targets as messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221835](https://github.com/openclaw/openclaw/issues/221835) Dependency check fails on an unused cron test hook export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221750](https://github.com/openclaw/openclaw/issues/221750) Visible child sessions ignore an explicit fast mode setting `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#221828](https://github.com/openclaw/openclaw/issues/221828) Ordinary merge stops when a cancelled report producer leaves no input `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#221829](https://github.com/openclaw/openclaw/issues/221829) [Feature]: Let operators retire legacy sessions_send watches without resetting the session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221826](https://github.com/openclaw/openclaw/issues/221826) iOS: open session chats by name and offer Dashboard in session details `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#221767](https://github.com/openclaw/openclaw/issues/221767) [Bug]: Chat history isolation test times out during transcript indexing `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221824](https://github.com/openclaw/openclaw/issues/221824) [Bug]: exec heredoc corrupts UTF-8 on lines longer than ~1024 bytes (macOS) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#221823](https://github.com/openclaw/openclaw/issues/221823) Matrix: audio preflight overwrites real captions when an explicit filename is present `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221821](https://github.com/openclaw/openclaw/issues/221821) Update failure: candidate-doctor (2026.11.4) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#221816](https://github.com/openclaw/openclaw/issues/221816) Gateway: dashboard session title normalization saves fullwidth-colon CJK preamble lines as displayName `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221812](https://github.com/openclaw/openclaw/issues/221812) Control UI: editing an enabled cron job resets consecutiveErrors and scheduleErrorCount `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221814](https://github.com/openclaw/openclaw/issues/221814) web_fetch: response cache ignores readability setting changes within TTL `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221807](https://github.com/openclaw/openclaw/issues/221807) [Bug]: Gateway treats explicitly text-only microsoft-foundry and claude-cli models as image-capable `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221799](https://github.com/openclaw/openclaw/issues/221799) Discord: upload-file ignores threadId and sends attachments to parent channel `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#221708](https://github.com/openclaw/openclaw/issues/221708) Instrumented session-row refresh measurements fail when loading session-model-revision.ts. `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221801](https://github.com/openclaw/openclaw/issues/221801) [Bug]: Full backups compare ordinary files with unrelated agent roots during volatility checks `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#221796](https://github.com/openclaw/openclaw/issues/221796) Control UI: Usage Sessions CSV export ignores selected day filters `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221794](https://github.com/openclaw/openclaw/issues/221794) Cron: clearing delivery recipient with --clear-to leaves stale threadId behind `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221710](https://github.com/openclaw/openclaw/issues/221710) The GitHub action-scope benchmark cannot extract role selection in compare-role-selection mode. `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221729](https://github.com/openclaw/openclaw/issues/221729) The worktree path-resolution benchmark cannot extract its realpath canonicalizer after source-comment cleanup. `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221788](https://github.com/openclaw/openclaw/issues/221788) [Feature]: Improve per-provider proxy config (parity with channels.<channel>.proxy, direct bypass mode, and Control UI support) `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#221697](https://github.com/openclaw/openclaw/issues/221697) Channel admission benchmark fails after source-comment cleanup `good first issue` `no-stale` `P3` `clawsweeper:fix-shape-clear` 💬1
- [#221709](https://github.com/openclaw/openclaw/issues/221709) The maintenance-kick benchmark fails its instrumentation preflight before opening its fixture. `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221784](https://github.com/openclaw/openclaw/issues/221784) [Bug]: Slack DM thread sessions ignore per-user channels.slack.dms.<userId>.historyLimit `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221696](https://github.com/openclaw/openclaw/issues/221696) Provider-prompt bytes benchmark fails after source-comment cleanup `good first issue` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221782](https://github.com/openclaw/openclaw/issues/221782) Update failure: package-doctor (2026.11.1) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#221699](https://github.com/openclaw/openclaw/issues/221699) [Bug]: Non-root installer test stops before checking download failure cleanup `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#221780](https://github.com/openclaw/openclaw/issues/221780) [Bug]: MCP conversations_list returns empty or incomplete results when filtering by channel past the first session page `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221778](https://github.com/openclaw/openclaw/issues/221778) Production dead-code check flags the Gateway cooldown test helper as unused `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221776](https://github.com/openclaw/openclaw/issues/221776) [Bug]: Provider requests to loopback/LAN silently blocked by SSRF guard (generic 408), then silent fallback to another provider — `request.allowPrivateNetwork` undocumented for local providers `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬1
- [#221731](https://github.com/openclaw/openclaw/issues/221731) SQLite worker fault helper fails the changed-file lint check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221587](https://github.com/openclaw/openclaw/issues/221587) ACP: /acp cancel logs a reply_dispatch hook error ("Reply input adoption is no longer active") `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221770](https://github.com/openclaw/openclaw/issues/221770) feat(elevenlabs): forward realtime STT secondary_languages, multilang_mode, keyterms, no_verbatim, and filter_background_audio `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#221664](https://github.com/openclaw/openclaw/issues/221664) Production lint inventory expects retired suppressions in two script helpers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221762](https://github.com/openclaw/openclaw/issues/221762) Control UI update recovery test can time out while capturing the missing-file notice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#221771](https://github.com/openclaw/openclaw/issues/221771) [Bug]: Control UI sidebar uppercases custom session-group names `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#222359](https://github.com/openclaw/openclaw/issues/222359) [Bug]: Dependency checks fail on an unused cleanup path type `bug`

#### 🔒 Closed Issues
- [#137122](https://github.com/openclaw/openclaw/issues/137122) [Bug]: macOS App 2026.8.2 — embedded dashboard disconnects after ~1–2 min (code 1001) and never auto-reconnects; native WS channel never connects (0/47)
- [#217338](https://github.com/openclaw/openclaw/issues/217338) [Bug]: 2026.12.6 and 2026.12.7 updates roll back (exit 78): PostgreSQL port verification rejects agent schemas missing memory_index_chunks_vec
- [#221883](https://github.com/openclaw/openclaw/issues/221883) [Bug]: GPT-6.3 Astra budget compaction repeatedly fails with CodexApiError validation_error and summary_failed
- [#217241](https://github.com/openclaw/openclaw/issues/217241) [Feature]: Native iOS push notifications when an agent finishes
- [#198488](https://github.com/openclaw/openclaw/issues/198488) [Bug]: sessions.usage returns modelProvider: null for sessions without a session-level model — Usage page shows provider "unknown" although usage.modelUsage[].provider is present
- [#222146](https://github.com/openclaw/openclaw/issues/222146) [Bug]: Production dependency check fails on chat model provider ordering
- [#210716](https://github.com/openclaw/openclaw/issues/210716) [Bug]: Linux AppImage: "Install bundled OpenClaw" fails with "Runtime directory is unavailable or redirected: /home" when /home is a symlink (Fedora Atomic)
- [#204677](https://github.com/openclaw/openclaw/issues/204677) [Bug]: An update refused because the rescue-bot profile runs reports only “Cannot replace [redacted-path]”, not why or what to do
- [#217085](https://github.com/openclaw/openclaw/issues/217085) Managed Tailscale Serve: make scripted widgets work without a manual sandbox route
- [#209339](https://github.com/openclaw/openclaw/issues/209339) [Bug]: MCP server questions never reach Telegram or other chat channels
- [#216386](https://github.com/openclaw/openclaw/issues/216386) Debug loses its scroll position on browser Back and Forward
- [#216268](https://github.com/openclaw/openclaw/issues/216268) Control UI Logs jumps to the live tail on browser Back or Forward
- [#156179](https://github.com/openclaw/openclaw/issues/156179) Long conversations repeat settled transcript work during streaming
- [#222276](https://github.com/openclaw/openclaw/issues/222276) [Bug]: Embedded Memory Import test expects the wrong page after Back
- [#222084](https://github.com/openclaw/openclaw/issues/222084) [Bug]: Cancelling a subagent from its parent loses the child's partial reply
- [#216396](https://github.com/openclaw/openclaw/issues/216396) Portals inventory jumps to the top after Back or Forward on narrow screens
- [#216305](https://github.com/openclaw/openclaw/issues/216305) Memory Import closes the file list and loses your place on browser Back or Forward
- [#217989](https://github.com/openclaw/openclaw/issues/217989) `security audit` reports nothing for default-open Twitch and ClickClack
- [#222109](https://github.com/openclaw/openclaw/issues/222109) Error: Invalid background result placement marker fails message dispatch intermittently on long-lived session
- [#217600](https://github.com/openclaw/openclaw/issues/217600) Model picker Favorites stay unchanged while a change saves
- [#152605](https://github.com/openclaw/openclaw/issues/152605) feishu: unset groupPolicy admits unlisted groups
- [#217312](https://github.com/openclaw/openclaw/issues/217312) [Bug]: Cold transcript maintenance reports a failed pass when SQLite page reclamation is unavailable
- [#219120](https://github.com/openclaw/openclaw/issues/219120) [Bug]: Telegram callback reply over 4096 chars poisons the ingress spool and blocks the chat for ~24h
- [#221987](https://github.com/openclaw/openclaw/issues/221987) iOS chat rebuilds finished turns when sending the next question
- [#200693](https://github.com/openclaw/openclaw/issues/200693) [fw5] Onboarding fails under setgid home on HAOS: "created directory admission failed"
- [#221928](https://github.com/openclaw/openclaw/issues/221928) QA Lab web search tests repeat the same tool setup
- [#217370](https://github.com/openclaw/openclaw/issues/217370) [Bug]: Control UI rename gives no way to find the archived session that owns a label
- [#194219](https://github.com/openclaw/openclaw/issues/194219) [Bug]: Apple apps stay "connected" to a dead Gateway socket for up to two minutes because keepalive ping failures are ignored
- [#218926](https://github.com/openclaw/openclaw/issues/218926) ACP chat posts a false failed-tool error after reacting and staying quiet
- [#221706](https://github.com/openclaw/openclaw/issues/221706) OpenGrep help is empty after its comment-backed usage block was removed
- [#215178](https://github.com/openclaw/openclaw/issues/215178) Agent exec isolation: stock Ubuntu's user@.service withholds io; name the system-level fix (follow-up to #212474 / #212662)
- [#221693](https://github.com/openclaw/openclaw/issues/221693) Installer network-budget check fails after generated markers were removed
- [#221172](https://github.com/openclaw/openclaw/issues/221172) Older session databases can fail to queue their first input
- [#220768](https://github.com/openclaw/openclaw/issues/220768) Control UI config read revocation test can fail before the request starts
- [#221707](https://github.com/openclaw/openclaw/issues/221707) The SQLite reply-transfer benchmark exits before preparing its receiver.
- [#216898](https://github.com/openclaw/openclaw/issues/216898) Long plugin Settings group links spill across the desktop form
- [#221552](https://github.com/openclaw/openclaw/issues/221552) Core lint fails on the redacted skill API key branch
- [#217159](https://github.com/openclaw/openclaw/issues/217159) [Bug]: Mixed ACP replies glue sentences together or expose NO_REPLY in chat
- [#216261](https://github.com/openclaw/openclaw/issues/216261) [Bug]: ACPX plugin-tools MCP bridge lists Knowledge read tools but calls fail without session authority
- [#217940](https://github.com/openclaw/openclaw/issues/217940) `security audit --fix` leaves nested group/topic `groupPolicy: "open"` in place and doesn't say so
- [#217838](https://github.com/openclaw/openclaw/issues/217838) `security audit` `fs.synced_dir` misses the macOS iCloud Drive folder (`Mobile Documents/com~apple~CloudDocs`)
- [#222129](https://github.com/openclaw/openclaw/issues/222129) skill-creator: test_package_skill fails on macOS when TMPDIR is a symlinked path (/var vs /private/var)
- [#222029](https://github.com/openclaw/openclaw/issues/222029) [Bug]: Retrying uninstall --state deletes the agent workspaces the first run preserved
- [#219617](https://github.com/openclaw/openclaw/issues/219617) [Bug]: Mistral’s default model still uses Large 3 limits and pricing and disables Large 4 reasoning controls
- [#219417](https://github.com/openclaw/openclaw/issues/219417) Fresh Claude CLI forks lose which screenshots belong to a correction
- [#222251](https://github.com/openclaw/openclaw/issues/222251) [Bug]: Tlon reports success for actions rejected over SSE
- [#218859](https://github.com/openclaw/openclaw/issues/218859) [Bug]: Queued follow-up on an ACP session publishes tool summaries as assistant chat text
- [#222254](https://github.com/openclaw/openclaw/issues/222254) [Bug]: Sent video previews can overflow the chat column and crowd playback controls
- [#222217](https://github.com/openclaw/openclaw/issues/222217) Activity loses the selected session when returning from Chat
- [#222274](https://github.com/openclaw/openclaw/issues/222274) [Bug]: message tool advertises actions the target channel does not support (download-file offered for WhatsApp), failing the whole cron run
- [#217433](https://github.com/openclaw/openclaw/issues/217433) [Bug]: doctor session-entry-state repair always refuses on PostgreSQL state (stateFamilyBackedUp not passed)
- [#222183](https://github.com/openclaw/openclaw/issues/222183) models auth logout --agent "<unrepresentable>" silently deletes main agent credentials
- [#222202](https://github.com/openclaw/openclaw/issues/222202) iOS: the Sessions hint appears on a slight pull past the last chat message
- [#219254](https://github.com/openclaw/openclaw/issues/219254) [Bug]: Linux Gateway reinstall does not preserve a legacy profile unit name
- [#222245](https://github.com/openclaw/openclaw/issues/222245) [Bug]: Changed-file lint fails on the PR cache deferral test
- [#222079](https://github.com/openclaw/openclaw/issues/222079) Agent in-place retry fails when a config reload supersedes model runtime
- [#222196](https://github.com/openclaw/openclaw/issues/222196) Gateway tools fail when a background command wakes the chat
- [#222075](https://github.com/openclaw/openclaw/issues/222075) Manual cron runs wait for startup catch-up jobs to finish
- [#222230](https://github.com/openclaw/openclaw/issues/222230) [Bug]: Running indicators do not line up in Activity
- [#222149](https://github.com/openclaw/openclaw/issues/222149) [Bug]: Running sessions in Activity can show only the first word of a progress update
- [#222008](https://github.com/openclaw/openclaw/issues/222008) [Bug]: CronService.runOnExit drops on-exit automation with already-running when racing with a concurrent run
- [#205000](https://github.com/openclaw/openclaw/issues/205000) mcp: openclaw-tools bridge ignores tools.deny, agent tools.deny, and profile for ACP sessions
- [#222113](https://github.com/openclaw/openclaw/issues/222113) Steered user message gets no reply when the turn then yields for a sub-agent
- [#219583](https://github.com/openclaw/openclaw/issues/219583) iOS a separate working indicator can pull streaming text out of place
- [#218392](https://github.com/openclaw/openclaw/issues/218392) `gateway diagnostics export` redacts whole `tools`, `messages` and `secrets` sections and model limits in `sanitized.json`
- [#218401](https://github.com/openclaw/openclaw/issues/218401) macOS: gateway start tells you to stop the Gateway’s own startup worker after install --force
- [#218008](https://github.com/openclaw/openclaw/issues/218008) `browser.remote_cdp_http` misses per-profile `ws://` CDP URLs
- [#222118](https://github.com/openclaw/openclaw/issues/222118) [Bug]: Copied links to earlier chat messages open the end of the conversation
- [#218030](https://github.com/openclaw/openclaw/issues/218030) Custom `logging.redactPatterns` turns off header, URL and CLI-token masking the docs say always apply
- [#218003](https://github.com/openclaw/openclaw/issues/218003) `security audit` and `--fix` ignore agents with a custom `agentDir`
- [#222110](https://github.com/openclaw/openclaw/issues/222110) [Bug]: Isolated plugin completions skip the configured fallback after a Claude weekly limit
- [#217912](https://github.com/openclaw/openclaw/issues/217912) `security audit --deep` skips the default-enabled browser plugin's security checks unless it has a `plugins.entries` entry
- [#222114](https://github.com/openclaw/openclaw/issues/222114) Chat shows no typing while a yielded agent waits on a steered subagent worker
- [#218433](https://github.com/openclaw/openclaw/issues/218433) WhatsApp group owner check misses the Brazil ninth-digit fold, so the owner's `/activation` is ignored
- [#222134](https://github.com/openclaw/openclaw/issues/222134) [Bug]: Tlon reports a successful approval or block when the ship rejects the action
- [#216371](https://github.com/openclaw/openclaw/issues/216371) Gateway won't start when gateway.auth.token is an env SecretRef whose variable is missing, and the "Retry: openclaw secrets reload" hint can't work
- [#222091](https://github.com/openclaw/openclaw/issues/222091) Isolated cron runs fail instead of readmitting when the model runtime refreshes before execution
- [#222148](https://github.com/openclaw/openclaw/issues/222148) [Bug]: Activity lists cut off rows above the bottom of the window
- [#221769](https://github.com/openclaw/openclaw/issues/221769) Bug: Settings → Updates reports “Up to date” on Beta while npm has a newer release
- [#222124](https://github.com/openclaw/openclaw/issues/222124) [Bug]: Tlon can mistake an earlier summary request for a new question
- [#221897](https://github.com/openclaw/openclaw/issues/221897) Activity profiles take too long to show usage on a busy Gateway
- [#222087](https://github.com/openclaw/openclaw/issues/222087) Bug: Unicode-equivalent filenames can block saving sandbox changes
- [#221969](https://github.com/openclaw/openclaw/issues/221969) [Bug]: Background command waits are misaligned in chat
- [#222106](https://github.com/openclaw/openclaw/issues/222106) iOS can restore an outdated agent selection after returning to the app
- [#221739](https://github.com/openclaw/openclaw/issues/221739) iOS chat: the working subagent count changes while the same children are active
- [#222072](https://github.com/openclaw/openclaw/issues/222072) Telegram topic rename reports failure when the requested name already holds
- [#222096](https://github.com/openclaw/openclaw/issues/222096) Bug: local Telegram typing cooldown logs API errors and stops reply keepalive
- [#219453](https://github.com/openclaw/openclaw/issues/219453) Codex /context can credit AGENTS.md when AGENTS.override.md replaced it
- [#222116](https://github.com/openclaw/openclaw/issues/222116) Command palette test can fail before the transcript index is ready
- [#221748](https://github.com/openclaw/openclaw/issues/221748) [Bug]: iOS chat cuts off the last line of a reply after a list
- [#222073](https://github.com/openclaw/openclaw/issues/222073) sessions_send loses requester participant attribution after its turn scope drains
- [#220020](https://github.com/openclaw/openclaw/issues/220020) [Bug]: Progress messages sent when yielding a turn fail with "This agent run is no longer active"
- [#222032](https://github.com/openclaw/openclaw/issues/222032) OC Path JSONL tests duplicate the edit used to check line endings
- [#214738](https://github.com/openclaw/openclaw/issues/214738) WhatsApp newline chunk mode drops a space from inline code when a long paragraph is split inside it
- [#218709](https://github.com/openclaw/openclaw/issues/218709) [Bug]: Web search fails on built-in models when a pinned search plugin delegates to other enabled search plugins
- [#221984](https://github.com/openclaw/openclaw/issues/221984) iOS: Tool activity can delay the first words of a chat reply
- [#221981](https://github.com/openclaw/openclaw/issues/221981) iOS shows a stale history page before the current page when scrolling stops
- [#221979](https://github.com/openclaw/openclaw/issues/221979) iOS chat can open the wrong conversation after switching back immediately
- [#222047](https://github.com/openclaw/openclaw/issues/222047) Simplify how OpenClaw checks model availability and chooses a saved login during OAuth refresh
- [#219227](https://github.com/openclaw/openclaw/issues/219227) Deferred webhook skips the next paced check and waits until tomorrow
- [#221760](https://github.com/openclaw/openclaw/issues/221760) [Bug]: sessions cleanup --agent with non-ASCII or invalid id silently deletes main agent sessions and transcripts
- [#219389](https://github.com/openclaw/openclaw/issues/219389) Apple Watch hides earlier /btw answers when Chat is reopened
- [#222010](https://github.com/openclaw/openclaw/issues/222010) [Bug]: Sessions transcript search fails three browser checks for the request scope
- [#218215](https://github.com/openclaw/openclaw/issues/218215) Skip oversized workspace files instead of blocking the next sandbox turn
- [#213306](https://github.com/openclaw/openclaw/issues/213306) Completed browser evaluations keep their timeout timers
- [#222003](https://github.com/openclaw/openclaw/issues/222003) Update finalization process tests use the checkout instead of the temporary installation
- [#221983](https://github.com/openclaw/openclaw/issues/221983) iOS offline history can show earlier answers without their questions
- [#221982](https://github.com/openclaw/openclaw/issues/221982) iOS repeatedly decodes unchanged messages when returning to a saved chat
- [#221910](https://github.com/openclaw/openclaw/issues/221910) Telegram can lose a command when the Gateway shuts down before dispatch
- [#221986](https://github.com/openclaw/openclaw/issues/221986) iOS chat repeatedly assembles long replies just to check whether they are visible
- [#221985](https://github.com/openclaw/openclaw/issues/221985) iOS: Closing a chat can leave its history in memory
- [#217360](https://github.com/openclaw/openclaw/issues/217360) `secrets audit` misses plaintext `cf-aig-authorization` provider headers: `authorization` is matched only as an exact header name, not a fragment as documented
- [#221980](https://github.com/openclaw/openclaw/issues/221980) iOS chat and Talk can appear offline after reconnecting
- [#221988](https://github.com/openclaw/openclaw/issues/221988) iOS chat decodes full tool arguments just to identify a tool in the transcript
- [#221978](https://github.com/openclaw/openclaw/issues/221978) iOS chat rebuilds the transcript when every message is distinct
- [#219605](https://github.com/openclaw/openclaw/issues/219605) iOS a brief app interruption can reevaluate the entire chat transcript
- [#219653](https://github.com/openclaw/openclaw/issues/219653) iOS older pages full of links can disappear from offline chat history
- [#219797](https://github.com/openclaw/openclaw/issues/219797) iOS can retain a corrected answer in memory after it has been replaced
- [#221967](https://github.com/openclaw/openclaw/issues/221967) [Bug]: Changed-file lint fails on QA Lab quota reset diagnostics
- [#219774](https://github.com/openclaw/openclaw/issues/219774) iOS chat can lay out Markdown tables twice as they scroll into view
- [#219654](https://github.com/openclaw/openclaw/issues/219654) iOS one late delivery confirmation can rewrite the rest of the saved chat
- [#219634](https://github.com/openclaw/openclaw/issues/219634) iOS Stop can ignore a tap after switching to another running chat
- [#219776](https://github.com/openclaw/openclaw/issues/219776) iOS: VoiceOver misreports reaction totals when names are missing
- [#219618](https://github.com/openclaw/openclaw/issues/219618) iOS older messages can appear mid-scroll after reopening a conversation
- [#219570](https://github.com/openclaw/openclaw/issues/219570) iOS a failed attachment can keep a discarded conversation in memory
- [#218379](https://github.com/openclaw/openclaw/issues/218379) Windows: first gateway restart after a release update waits about four minutes and restarts twice
- [#221946](https://github.com/openclaw/openclaw/issues/221946) Activity reverses the person and agent avatars shown in Sessions
- [#221952](https://github.com/openclaw/openclaw/issues/221952) Sessions shows subagents as separate conversations when the parent is absent
- [#218403](https://github.com/openclaw/openclaw/issues/218403) Gateway-host exec denies `cd <dir> && …` before any approval request, with no hint to use `workdir`
- [#219626](https://github.com/openclaw/openclaw/issues/219626) iOS offline chat can show only queued messages and omit saved replies
- [#221887](https://github.com/openclaw/openclaw/issues/221887) [Bug]: Activity profiles briefly show a red background and session placeholders instead of the profile
- [#221849](https://github.com/openclaw/openclaw/issues/221849) [Bug]: Model & Effort shows a translation key instead of Persistent
- [#221888](https://github.com/openclaw/openclaw/issues/221888) [Bug]: Changing the period hides the entire Activity profile
- [#195544](https://github.com/openclaw/openclaw/issues/195544) macOS: wide-area discovery corrupts TXT values with quotes or backslashes
- [#195524](https://github.com/openclaw/openclaw/issues/195524) Muse: one stuck Muse turn fails every session on the same agent
- [#218345](https://github.com/openclaw/openclaw/issues/218345) Bug: npm-installed OpenClaw updates the enclosing checkout instead of its own package
- [#219773](https://github.com/openclaw/openclaw/issues/219773) iOS: Effort preview loses the selected level when options change during a drag
- [#219628](https://github.com/openclaw/openclaw/issues/219628) iOS finishing chat startup can undo the first scroll through visible messages
- [#221886](https://github.com/openclaw/openclaw/issues/221886) Activity can show zero tokens and sessions when a usage report times out
- [#221437](https://github.com/openclaw/openclaw/issues/221437) [Bug]: sessions_yield is exempt from the tool repeat guard (repeatable: true) — 1,451 identical nothing_pending calls in one turn
- [#221884](https://github.com/openclaw/openclaw/issues/221884) Activity profiles are off-center on wide screens
- [#204889](https://github.com/openclaw/openclaw/issues/204889) [Bug]: Gateway stop hangs until SIGKILL when a Claude CLI session is stuck
- [#219807](https://github.com/openclaw/openclaw/issues/219807) Editing an iOS chat suggestion can overwrite a newer draft
- [#219594](https://github.com/openclaw/openclaw/issues/219594) iOS a history reset can bring back removed chat messages while reading
- [#219587](https://github.com/openclaw/openclaw/issues/219587) iOS editing an earlier question can hide a later message with the same text
- [#219609](https://github.com/openclaw/openclaw/issues/219609) iOS a saved reply can move out of view when streaming ends
- [#204228](https://github.com/openclaw/openclaw/issues/204228) Update failure: [redacted-command] (2026.11.6)
- [#219683](https://github.com/openclaw/openclaw/issues/219683) Control UI: show Home activity above the Home dock composer
- [#219841](https://github.com/openclaw/openclaw/issues/219841) [Feature]: iOS Settings needs one native Notifications page
- [#221848](https://github.com/openclaw/openclaw/issues/221848) Update failure: candidate-gateway-startup (2026.11.7)
- [#219987](https://github.com/openclaw/openclaw/issues/219987) Gateway keeps a profile reference when shutdown interrupts session recovery
- [#217637](https://github.com/openclaw/openclaw/issues/217637) Activity: simpler home and a person profile with usage over time
- [#219793](https://github.com/openclaw/openclaw/issues/219793) iOS can show a blank gallery page after a photo is removed
- [#221810](https://github.com/openclaw/openclaw/issues/221810) [Bug]: iOS chat keeps the keyboard open after sending a message
- [#221830](https://github.com/openclaw/openclaw/issues/221830) Queued WebChat follow-ups can display repeated reply targets as messages
- [#221835](https://github.com/openclaw/openclaw/issues/221835) Dependency check fails on an unused cron test hook export
- [#219419](https://github.com/openclaw/openclaw/issues/219419) Scrolling away from a comment pin discards an unsaved edit
- [#221750](https://github.com/openclaw/openclaw/issues/221750) Visible child sessions ignore an explicit fast mode setting
- [#219566](https://github.com/openclaw/openclaw/issues/219566) iOS the first swipe away from the latest message rebuilds the chat list
- [#202263](https://github.com/openclaw/openclaw/issues/202263) # Let one parent run up to 100 ordinary subagents
- [#219600](https://github.com/openclaw/openclaw/issues/219600) iOS the reading line can jump when a progress comment moves without changing the chat height
- [#204964](https://github.com/openclaw/openclaw/issues/204964) Node exec: gateway matches the node allowlist against its own filesystem's realpath (`/bin/date` misses in a Debian container where `/bin` → `usr/bin`)
- [#221767](https://github.com/openclaw/openclaw/issues/221767) [Bug]: Chat history isolation test times out during transcript indexing
- [#219771](https://github.com/openclaw/openclaw/issues/219771) iOS repeatedly checks queued messages after a branch lookup fails
- [#219639](https://github.com/openclaw/openclaw/issues/219639) iOS queuing a recalled prompt leaves the composer blank and skips the latest entry
- [#219650](https://github.com/openclaw/openclaw/issues/219650) iOS the chat activity bar prepares finished subagents to show the working count
- [#219629](https://github.com/openclaw/openclaw/issues/219629) iOS returning to a long chat reorders earlier pages even when nothing has changed
- [#218101](https://github.com/openclaw/openclaw/issues/218101) Docs list of host-local media send types omits archives (gzip, zip, tar, 7z), which are allowed
- [#219085](https://github.com/openclaw/openclaw/issues/219085) [Bug]: PixVerse video generation omits configured provider headers
- [#221708](https://github.com/openclaw/openclaw/issues/221708) Instrumented session-row refresh measurements fail when loading session-model-revision.ts.
- [#221710](https://github.com/openclaw/openclaw/issues/221710) The GitHub action-scope benchmark cannot extract role selection in compare-role-selection mode.
- [#221729](https://github.com/openclaw/openclaw/issues/221729) The worktree path-resolution benchmark cannot extract its realpath canonicalizer after source-comment cleanup.
- [#219220](https://github.com/openclaw/openclaw/issues/219220) Control UI boot JS budget can fail when only a generated plugin revision changes
- [#221697](https://github.com/openclaw/openclaw/issues/221697) Channel admission benchmark fails after source-comment cleanup
- [#221709](https://github.com/openclaw/openclaw/issues/221709) The maintenance-kick benchmark fails its instrumentation preflight before opening its fixture.
- [#221696](https://github.com/openclaw/openclaw/issues/221696) Provider-prompt bytes benchmark fails after source-comment cleanup
- [#219784](https://github.com/openclaw/openclaw/issues/219784) iOS prepares full file edit previews just to show line counts in chat
- [#221699](https://github.com/openclaw/openclaw/issues/221699) [Bug]: Non-root installer test stops before checking download failure cleanup
- [#221778](https://github.com/openclaw/openclaw/issues/221778) Production dead-code check flags the Gateway cooldown test helper as unused
- [#221731](https://github.com/openclaw/openclaw/issues/221731) SQLite worker fault helper fails the changed-file lint check
- [#217882](https://github.com/openclaw/openclaw/issues/217882) [Bug]: Cron names an isolated agent when a named session times out before its runner starts
- [#221587](https://github.com/openclaw/openclaw/issues/221587) ACP: /acp cancel logs a reply_dispatch hook error ("Reply input adoption is no longer active")
- [#219777](https://github.com/openclaw/openclaw/issues/219777) iOS rechecks the entire conversation when appending a new reply
- [#219809](https://github.com/openclaw/openclaw/issues/219809) iOS refreshes chat controls for unchanged Swarm progress
- [#221770](https://github.com/openclaw/openclaw/issues/221770) feat(elevenlabs): forward realtime STT secondary_languages, multilang_mode, keyterms, no_verbatim, and filter_background_audio
- [#221664](https://github.com/openclaw/openclaw/issues/221664) Production lint inventory expects retired suppressions in two script helpers
- [#219559](https://github.com/openclaw/openclaw/issues/219559) iOS chat searches past turns for a saved reply that is already identified
- [#221762](https://github.com/openclaw/openclaw/issues/221762) Control UI update recovery test can time out while capturing the missing-file notice
- [#219794](https://github.com/openclaw/openclaw/issues/219794) iOS can keep waiting after a background outbox check runs out of time
- [#219610](https://github.com/openclaw/openclaw/issues/219610) iOS loading earlier messages keeps a discarded chat in memory
- [#219615](https://github.com/openclaw/openclaw/issues/219615) iOS chat formats command previews that the activity group never displays
- [#219806](https://github.com/openclaw/openclaw/issues/219806) The iOS share extension can request the same link twice
- [#219790](https://github.com/openclaw/openclaw/issues/219790) iOS resizes the same photo again for each JPEG quality attempt
- [#219651](https://github.com/openclaw/openclaw/issues/219651) iOS history refresh copies message content even when no voice duration is missing
- [#219792](https://github.com/openclaw/openclaw/issues/219792) iOS can lose newly typed text when a send fails during a prompt history preview

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 271,953 · **Open issues:** 56,019 · **Last push:** <1h ago

On December 14, 2026, Hermes Agent released version canary.20261214T070524Z-v1.0.3, marking an important update. A notable merged pull request introduced the GPT-Live feature on the Nous Portal, making it the default live-voice option after user sign-in. Among several new issues, a critical bug was reported (#169526) where the web app fails to render on any client, resulting in the React application not mounting properly. Other significant bugs include a recurring black console window issue on Windows (#169584) and a screen reader activation problem on Linux (#169728).

#### 🚀 New Releases
- [canary.20261214T070524Z-v1.0.3](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261214T070524Z-v1.0.3) Hermes Agent canary canary.20261214T070524Z-v1.0.3

#### ✅ Merged PRs
- [#169675](https://github.com/NousResearch/hermes-agent/pull/169675) feat(voice): GPT-Live on Nous Portal, the live-voice default after a Nous sign-in

#### 🐛 New Issues
- [#169526](https://github.com/NousResearch/hermes-agent/issues/169526) [Bug]: Webapp renders nothing on any client — React never mounts, silent boot, loopback included (v1.0.3 bundle) `type/bug` `tool/browser` `P2` `comp/dashboard` 💬2
- [#169584](https://github.com/NousResearch/hermes-agent/issues/169584) [Bug]: Windows cron ticks flash a black console window on every spawn (~850/day with watchdog jobs) `type/bug` `comp/cli` `comp/cron` `P3` 💬1
- [#169728](https://github.com/NousResearch/hermes-agent/issues/169728) [Bug]: computer_use on Linux COSMIC turns on the Orca screen reader: the systemd gateway hands cua-driver no XDG_CURRENT_DESKTOP `type/bug` `comp/gateway` `comp/tools` `tool/tts` 💬1
- [#169469](https://github.com/NousResearch/hermes-agent/issues/169469) voice.tts: a stop sent right after a read-aloud request misses it, and the reply is spoken anyway `type/bug` `tool/tts` `P2` `comp/tui-gateway` 💬1
- [#169352](https://github.com/NousResearch/hermes-agent/issues/169352) Let users set the spoken-reply length cap for live voice (fixed at 60 words today) `type/feature` `tool/file` `tool/tts` `area/config` 💬1
- [#169434](https://github.com/NousResearch/hermes-agent/issues/169434) Compaction re-states user turns into the session store as duplicate rows (image-carrying messages; #131104 fixes incomplete) `type/bug` `P2` `comp/desktop` `area/sessions` 💬1
- [#169687](https://github.com/NousResearch/hermes-agent/issues/169687) [Feature]: Sync profile identity (avatar/display name) to platform accounts (Telegram, Matrix) `type/feature` `comp/gateway` `comp/plugins` `platform/telegram` 💬1
- [#169754](https://github.com/NousResearch/hermes-agent/issues/169754) [Security] cryptography pinned to 50.x bundles OpenSSL 4.0.x; 51.0.1 ships OpenSSL 4.1.1 `type/security` `P3` `area/install-update`
- [#169752](https://github.com/NousResearch/hermes-agent/issues/169752) [Feature]: Let plugin rail entries show an alert dot and count `type/feature` `P3` `comp/desktop`
- [#169749](https://github.com/NousResearch/hermes-agent/issues/169749) kanban: rate_limited respawn retries forever on flat cooldown — add exponential backoff for consecutive quota hits `type/feature` `comp/cron` `comp/plugins` `P3`
- [#169750](https://github.com/NousResearch/hermes-agent/issues/169750) kanban: running cards from a previous container instantiation are never reaped (hostname rotation defeats host-local sweeps) `type/bug` `comp/cron` `comp/plugins` `P2`
- [#169745](https://github.com/NousResearch/hermes-agent/issues/169745) [Feature]: No CLI command can cancel a live turn by session ID from outside its session (cancel exists only on the editor card and as `/queue cancel` inside an attached chat) `type/feature` `comp/cli` `comp/gateway` `comp/acp`
- [#169740](https://github.com/NousResearch/hermes-agent/issues/169740) [Bug]: Authenticated local operator turns in resumed messaging sessions are silently dropped as unauthorized `type/bug` `comp/gateway` `platform/telegram` `area/auth`
- [#169735](https://github.com/NousResearch/hermes-agent/issues/169735) [Bug]: ACP adapter: shared-connection teardown fails every session's pending prompt with an ambiguous error, and its cause is unlogged at default settings `type/bug` `comp/acp` `P3`
- [#169732](https://github.com/NousResearch/hermes-agent/issues/169732) [Bug]: CLI plugin removal leaves the Desktop voice button and package-owned renderer files in place on Windows `type/bug` `comp/cli` `P2` `comp/desktop`
- [#169729](https://github.com/NousResearch/hermes-agent/issues/169729) [Bug]: Telegram observed-group `[name|id]` prefix sends raw user IDs to the LLM even with `privacy.redact_pii: true` `type/security` `comp/plugins` `platform/telegram` `P3`
- [#169724](https://github.com/NousResearch/hermes-agent/issues/169724) [Feature]: Application-layer end-to-end encryption (E2EE) between Hermes clients and remote Machines `type/security` `comp/gateway` `P3` `comp/desktop`
- [#169721](https://github.com/NousResearch/hermes-agent/issues/169721) [Feature]: Controlled Kanban intake for user-authorized requests from restricted profiles `type/feature` `comp/cron` `comp/plugins` `P3`
- [#169685](https://github.com/NousResearch/hermes-agent/issues/169685) [Bug]: hermes doctor emits "(not logged in)" warnings for unconfigured OAuth providers `type/bug` `comp/cli` `provider/nous` `provider/xai`
- [#169671](https://github.com/NousResearch/hermes-agent/issues/169671) bundled skills: `required_commands` is platform-blind (`python3` on Windows never resolves) `type/bug` `comp/tools` `tool/file` `tool/skills`
- [#169707](https://github.com/NousResearch/hermes-agent/issues/169707) CodeQL scan needs attention (2026-12-14) `type/bug` `P3`
- [#169686](https://github.com/NousResearch/hermes-agent/issues/169686) [Feature]: Desktop sidebar - make chats-per-project configurable (default 10) with a "Show more" row; today it is hard-coded 5/50 and the Portal project list is uncapped `type/feature` `area/config` `P3` `comp/desktop`

#### 🔒 Closed Issues
- [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) Canary release canary.20261213T065224Z-v1.0.3 is red (5 jobs)
- [#168365](https://github.com/NousResearch/hermes-agent/issues/168365) [Bug]: Codex Responses silently drops input_audio for GPT-6.3 Astra even though the subscription endpoint accepts it
- [#122151](https://github.com/NousResearch/hermes-agent/issues/122151) [Bug]: Title: Bot Mode group chats sync to every connected gateway, exposing personal chats on shared instances

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,856 · **Open issues:** 12,478 · **Last push:** <1h ago

On December 14, 2026, vLLM did not release any new versions, but significant developments emerged from several merged pull requests. Notable enhancements include the addition of Molmo3 multimodal model support, improvements to KV Offload by containing fatal copy-engine errors, and performance optimizations like avoiding quadratic request ID lookups in build_connector_meta. Bug fixes addressed various issues, such as rejecting unknown config keys in OffloadingConnector and ensuring correct behavior for video decode settings. A particularly interesting new issue raised is the observation that StreamingInput seems to maintain the first stream_interval in DELTA mode, prompting discussions around its implications.

#### ✅ Merged PRs
- [#72188](https://github.com/vllm-project/vllm/pull/72188) [Security] Bound nested checkpoint name matching
- [#71738](https://github.com/vllm-project/vllm/pull/71738) [Perf][Model] Nemotron Shortcut: build image prompt token IDs from the patch grid
- [#73139](https://github.com/vllm-project/vllm/pull/73139) [KV Offload] Contain fatal copy-engine errors in the worker
- [#74171](https://github.com/vllm-project/vllm/pull/74171) [Perf][UMBP] Avoid quadratic request ID lookups in build_connector_meta
- [#73256](https://github.com/vllm-project/vllm/pull/73256) [ROCm][Perf] Handle missing memory-side cache in skinny GEMM guard
- [#72056](https://github.com/vllm-project/vllm/pull/72056) [Perf][Nemotron Shortcut] Speed up NVFP4 serving
- [#73788](https://github.com/vllm-project/vllm/pull/73788) [Model] Add Molmo3 multimodal model support
- [#63747](https://github.com/vllm-project/vllm/pull/63747) [Bugfix][KV Offload] Reject unknown config keys in OffloadingConnector
- [#74150](https://github.com/vllm-project/vllm/pull/74150) [Bugfix][EC] Prevent stale filesystem encoder cache hits after reset
- [#72901](https://github.com/vllm-project/vllm/pull/72901) [Bugfix][DSv4] Size the SM120 FlashInfer workspace for split-K decode
- [#72682](https://github.com/vllm-project/vllm/pull/72682) [Bugfix][KV Offload] Assert on wrong async lookup result counts
- [#73930](https://github.com/vllm-project/vllm/pull/73930) [Bugfix] Apply the RoPE scaling factor in proportional RoPE
- [#73977](https://github.com/vllm-project/vllm/pull/73977) [Bugfix] Don't scale max_model_len by the factor of proportional RoPE
- [#73672](https://github.com/vllm-project/vllm/pull/73672) [Docker][Bugfix] Bump NCCL_VERSION to 2.32.3 for multi-segment VMM IPC fix (NCCL #2362)
- [#73784](https://github.com/vllm-project/vllm/pull/73784) [Recipe] Qwen4-35B-A3B: note the NVFP4 draft lm_head for RTX PRO 6000
- [#73980](https://github.com/vllm-project/vllm/pull/73980) [Perf][LoRA][MoE] Size MoE-LoRA kernel configs to the (lora, expert) buckets
- [#73763](https://github.com/vllm-project/vllm/pull/73763) [Bugfix] Hash video decode settings in MediaWithBytes.io_config
- [#73519](https://github.com/vllm-project/vllm/pull/73519) [Recipe] Add Qwen4 SlimQuant W8A8 support on Hygon BW1100
- [#73775](https://github.com/vllm-project/vllm/pull/73775) [Bugfix] Parse 2-D audio waveforms as one item
- [#74148](https://github.com/vllm-project/vllm/pull/74148) [Docs][KV Transfer] Clarify the block checksum formula and its detection limits
- [#72617](https://github.com/vllm-project/vllm/pull/72617) [Bugfix][Rust Frontend] Release unsent SHM mm cache handles on request failure
- [#73054](https://github.com/vllm-project/vllm/pull/73054) [XPU][CI] Increase hybrid model timeout and remove redundant installs
- [#74122](https://github.com/vllm-project/vllm/pull/74122) [Rust Frontend] Stream JSON tool names before the arguments key
- [#53981](https://github.com/vllm-project/vllm/pull/53981) [Bugfix] Route directly constructed embeddings through CPU offload
- [#61974](https://github.com/vllm-project/vllm/pull/61974) [Feature][KV Connector][Mooncake] Add MooncakePullConnector for decode-side reads

#### 🐛 New Issues
- [#74084](https://github.com/vllm-project/vllm/issues/74084) [Bug]: StreamingInput seems to keep the first stream_interval in DELTA mode `bug` `rocm` 💬4
- [#74085](https://github.com/vllm-project/vllm/issues/74085) [Bug]: vllm bench serve sends fewer probes as response time goes up `bug` `rocm` 💬4
- [#74051](https://github.com/vllm-project/vllm/issues/74051) [Bug] Qwen4-35B-A3B FP8: MTP changes greedy output on literal-output prompt `qwen` 💬4
- [#74039](https://github.com/vllm-project/vllm/issues/74039) [Bug]: Qwen3 thinking_token_budget forces a bare `</think>` mid-sentence, accuracy drops ~12 pp at small budgets `tool-calling` `qwen` 💬3
- [#74189](https://github.com/vllm-project/vllm/issues/74189) Feature request: opt-in early pre-compile of the Triton driver stub at engine startup (avoids gcc OOM/segfault on low-memory machines) 💬2
- [#74139](https://github.com/vllm-project/vllm/issues/74139) [RFC]: [KV Offload] Unified Lifecycle Contract & Parameterized Conformance Suite 💬2
- [#74195](https://github.com/vllm-project/vllm/issues/74195) [RFC]: Unify MooncakeConnector startup configuration and report effective settings `RFC` 💬2
- [#74034](https://github.com/vllm-project/vllm/issues/74034) EOL/unsupported dependency pins (found with eolaudit) 💬2
- [#74048](https://github.com/vllm-project/vllm/issues/74048) [Bug]: split_audio can emit chunks longer than max_clip_duration_s when overlap_duration_s is negative 💬2
- [#74014](https://github.com/vllm-project/vllm/issues/74014) [Bug]: VLLM_LOG_BATCHSIZE_INTERVAL triggers cudaErrorStreamCaptureUnsupported during CUDA Graph capture `bug` 💬2
- [#74114](https://github.com/vllm-project/vllm/issues/74114) [RFC]: Weight Checker Architecture & Feature Parity Roadmap for RL `RFC` `rl` `quantization` 💬1
- [#74199](https://github.com/vllm-project/vllm/issues/74199) [Bug]: compressed-tensors WNA8Int / WNA4Int layers run weight-only unless HummingLinearKernel is selected `quantization` 💬1
- [#74238](https://github.com/vllm-project/vllm/issues/74238) [RFC]: [KV Connector] Align newly allocated decode KV blocks with prefill runs for NIXL pulls `kv-connector` 💬1
- [#74137](https://github.com/vllm-project/vllm/issues/74137) [Feature] Opt-in transparent huge pages for `OffloadingConnector` CPU primary tier 💬1
- [#74152](https://github.com/vllm-project/vllm/issues/74152) [Performance]: Encoder CUDA graphs for Cohere Transcribe 2 — ~2x for short clips `performance` `cohere` 💬1
- [#74130](https://github.com/vllm-project/vllm/issues/74130) [Bug]: Signed int32 offset overflow (>= 2^31) in triton_prefill_attention, per_token_quant_int8, mxfp8_utils, and relu2_fp8_quant `quantization` 💬1
- [#74095](https://github.com/vllm-project/vllm/issues/74095) [Bug]: DeepSeekR1ReasoningParser leaks raw <think> tag into reasoning output under MTP multi-token bursts `bug` `tool-calling` `deepseek` 💬1
- [#74044](https://github.com/vllm-project/vllm/issues/74044) [Feature][KV Offload] Name the locked-memory limit when the P2P tier fails to pin its host region 💬1
- [#74245](https://github.com/vllm-project/vllm/issues/74245) [Bug]: GPUModelRunner zero-initializes unproposed draft slots instead of `-1`, corrupting padded first-step spec-decode stats and risking negative `input_ids` / phantom-zero verification `bug`
- [#74244](https://github.com/vllm-project/vllm/issues/74244) [Bug]: External-LB Elastic EP scale-up fails eager EPLB divisibility validation before startup handshake
- [#74243](https://github.com/vllm-project/vllm/issues/74243) [Bug]: Non-CUDA fallbacks in qwen3_dflash2.py compute in BF16 instead of matching Triton FP32 math `bug` `qwen`
- [#74240](https://github.com/vllm-project/vllm/issues/74240) [Bug]: DeepGEMM MoE fallback to Triton can under-allocate workspace during engine profiling `quantization`
- [#74215](https://github.com/vllm-project/vllm/issues/74215) [Bug]: torch.ops._C.gptq_shuffle: SIGFPE (exit 136) when bit == 0 — unguarded host division at q_gemm.cu:1491 `bug` `quantization`
- [#74211](https://github.com/vllm-project/vllm/issues/74211) [Bug]: https://github.com/vllm-project/vllm/issues/new?template=bug.yml `bug` `quantization`
- [#74212](https://github.com/vllm-project/vllm/issues/74212) [Bug]: torch.ops._C.situ_and_mul / situ_and_mul_quant: the num_tokens == 0 guard sits AFTER the division — cols == 0 still SIGFPEs `bug`
- [#74153](https://github.com/vllm-project/vllm/issues/74153) [Bug]: DeepSeek-V4 CuTeDSL sparse-attention compressor crashes with Misaligned Tensor data under DBO microbatch slicing `deepseek`
- [#74197](https://github.com/vllm-project/vllm/issues/74197) [RFC]: Per-Iteration Prefill & Decode Scheduler Telemetry (--scheduler-iteration-telemetry) `scheduler`
- [#74200](https://github.com/vllm-project/vllm/issues/74200) [Bug]: DynamicVideoBackend silently samples a single frame when the source fps is 0 but duration is known
- [#74196](https://github.com/vllm-project/vllm/issues/74196) [Bug]: Responses store is per API server process: with `--data-parallel-size > 1` or `--api-server-count > 1`, stored responses return 404 at random `bug`
- [#74192](https://github.com/vllm-project/vllm/issues/74192) [Bug]: Default `opencv` video decoder reads browser-recorded WebM at a wrong frame rate and samples too few frames `bug`
- [#74188](https://github.com/vllm-project/vllm/issues/74188) [RFC]: Restore Triton top-k/top-p filtering on XPU after #66792 `RFC`
- [#74160](https://github.com/vllm-project/vllm/issues/74160) [Bug]: Kimi-VL-A3B-Thinking-2506: profiling dummy image is too small, so max tokens per image is 1369 instead of over 4000 `tool-calling` `kimi`
- [#74155](https://github.com/vllm-project/vllm/issues/74155) [Bug]:Sharded-state loader silently loads a shard saved at a different TP size (warning only, rest of the weight stays uninitialized) `bug`
- [#74133](https://github.com/vllm-project/vllm/issues/74133) [Performance]: reshape_and_cache_flash_kernel launches 75-87.5% idle threads on GQA models and emits 8 IEEE divisions + 8 scalar F2FP per vector on FP8 KV cache `performance` `quantization`
- [#74145](https://github.com/vllm-project/vllm/issues/74145) [Feature]: Resolve dense EAGLE draft EP/EPLB settings in the shared MRV2 config path `speculative-decoding`
- [#74146](https://github.com/vllm-project/vllm/issues/74146) [Bug]: `false` for a boolean flag in a `vllm serve --config` YAML file is ignored (e.g. `enable-prefix-caching: false` leaves it on)
- [#74140](https://github.com/vllm-project/vllm/issues/74140) [RFC]: [KV Offload] Tree-Aware Prefix Pinning and Fast Abort Drain for Branching Agent/RL Rollouts
- [#74127](https://github.com/vllm-project/vllm/issues/74127) [Performance]: Streaming completions compute unused prompt logprobs for token ID echoes
- [#74116](https://github.com/vllm-project/vllm/issues/74116) [Bug]: Streaming /inference/v1/generate accepts prompt_logprobs but omits the scores
- [#74094](https://github.com/vllm-project/vllm/issues/74094) [Bug]: Qwen3EngineToolParser and Qwen4EngineToolParser truncate code parameter and leak residue into streaming content on embedded </parameter> `bug` `tool-calling` `qwen`
- [#74093](https://github.com/vllm-project/vllm/issues/74093) [Bug]: DeepSeekV31ToolParser drops closing '}' (or entire call) under MTP multi-token bursts `bug` `tool-calling` `deepseek`
- [#74082](https://github.com/vllm-project/vllm/issues/74082) Withdrawn
- [#74058](https://github.com/vllm-project/vllm/issues/74058) [Feature]: KV offload tiering gauge for chunks pinned by committed load plans
- [#74072](https://github.com/vllm-project/vllm/issues/74072) [Bug]: Aggregated prefix cache hit rate depends on DP report order after reset `kv-cache-manager`
- [#74056](https://github.com/vllm-project/vllm/issues/74056) [Bug]: MiniCPM5 XML tool parser truncates parameter names at apostrophes `tool-calling`
- [#74041](https://github.com/vllm-project/vllm/issues/74041) [Bug] _triton_nvfp4_quant_dequant ignores 2D input strides on non-contiguous slices in NVFP4 emulation `quantization`
- [#74031](https://github.com/vllm-project/vllm/issues/74031) [Bug]: `LLM.chat` crashes or fails with an unrelated error when `*_embeds` is a tensor
- [#74030](https://github.com/vllm-project/vllm/issues/74030) [Feature Request]: Explicit HugeTLB (2 MiB / 1 GiB) support for CPU-offloaded Engram tables `feature request`

#### 🔒 Closed Issues
- [#48848](https://github.com/vllm-project/vllm/issues/48848) [Bug]: Gemma4 MTP speculative decoding crashes at engine init on 0.25.1 — "a and b must have same reduction dim" (regression from 0.21.0)
- [#52620](https://github.com/vllm-project/vllm/issues/52620) [Bug]: `ngram_gpu` speculative decoding with xgrammar returns HTTP 500 under concurrent structured-output requests
- [#70273](https://github.com/vllm-project/vllm/issues/70273) [Bug]: Muse-Glimmer-30B-NVFP4 hangs or crashes with "illegal memory access" on RTX PRO 5000 Blackwell when another process on the same GPU is under load
- [#63006](https://github.com/vllm-project/vllm/issues/63006) [RFC]: Reduce descriptor and WR overhead to improve Mooncake KV transfer bandwidth
- [#52617](https://github.com/vllm-project/vllm/issues/52617) [Bug]: vLLM 0.26.0 LMCache P/D receiver reports a full KV-cache hit but decoding diverges from the monolithic baseline at token 0
- [#52614](https://github.com/vllm-project/vllm/issues/52614) [Bug]: lm-format-enforcer 0.11.3 integration is incompatible with vLLM 0.26.0 due to stale MistralTokenizer import path
- [#53931](https://github.com/vllm-project/vllm/issues/53931) [Bug]: --cpu-offload-params cannot reach token embeddings built outside make_layers
- [#71230](https://github.com/vllm-project/vllm/issues/71230) [CI Failure]: (L4) and (H100) steps that download gated models fail with HF 401 since 2026-12-01
- [#74199](https://github.com/vllm-project/vllm/issues/74199) [Bug]: compressed-tensors WNA8Int / WNA4Int layers run weight-only unless HummingLinearKernel is selected
- [#74005](https://github.com/vllm-project/vllm/issues/74005) [Bug]: quantize_ssm_state / dequantize_ssm_state crash on non-power-of-2 d_state and mis-index strided tensors
- [#67558](https://github.com/vllm-project/vllm/issues/67558) [Bug]: video/jpeg frame lists share cache entries across different per-request image decode options
- [#74145](https://github.com/vllm-project/vllm/issues/74145) [Feature]: Resolve dense EAGLE draft EP/EPLB settings in the shared MRV2 config path
- [#74082](https://github.com/vllm-project/vllm/issues/74082) Withdrawn

### SGLang (`sgl-project/sglang`)

**Stars:** 39,825 · **Open issues:** 8,693 · **Last push:** <1h ago

On December 14, 2026, there were no new releases for SGLang. Significant developments included the merging of several performance improvements and fixes, such as #52816, which enhances the efficiency of dense GEMMs in the muse-spark module, and #57921, which updates testing specifications for post-verify commits. Additionally, #57920 addressed issues with bad parameter rejection during sampling, preventing scheduler crashes. A notable new issue was identified in #57725, where a specific HiCache configuration limits external-storage prefix reuse, highlighting critical areas for future attention. Overall, the day's changes focused on optimizing performance and stability within the ecosystem.

#### ✅ Merged PRs
- [#52816](https://github.com/sgl-project/sglang/pull/52816) [Perf] [AMD] muse-spark: Faster dense GEMMs and less per-layer overhead in the decode / verify step
- [#52812](https://github.com/sgl-project/sglang/pull/52812) [Perf] [AMD] muse-spark: Faster prefill-width QKV/O, pooler/unpooler and BF16 expert GEMMs
- [#52811](https://github.com/sgl-project/sglang/pull/52811) [Perf] [AMD] muse-spark: Expert placement for the gfx950 MXFP4 experts
- [#42163](https://github.com/sgl-project/sglang/pull/42163) [Perf] disaggregation: Shard Mooncake transfers by bootstrap room
- [#49469](https://github.com/sgl-project/sglang/pull/49469) [Perf] SANA-Video: Compact Masked Cross Attention tokens with Dual Width BCG capture
- [#57974](https://github.com/sgl-project/sglang/pull/57974) [CI] simulator: Auto-discover simulator tests by pytest marker
- [#57570](https://github.com/sgl-project/sglang/pull/57570) [Perf] diffusion: Reuse Qwen-Image 2.1 prefix K/V across cached graph steps
- [#57637](https://github.com/sgl-project/sglang/pull/57637) [Perf] diffusion/sensenova: Replay text prefill for single-image generation
- [#56981](https://github.com/sgl-project/sglang/pull/56981) [Perf] [NVIDIA] moe: Add H20-3e Triton 3.8.0 MoE configs for Qwen4-35B-A3B (FP8 TP1/2/4, BF16 TP2/4)
- [#49530](https://github.com/sgl-project/sglang/pull/49530) [Fix] rust-server: Restore add_bos_token as the Python tokenizer does
- [#57054](https://github.com/sgl-project/sglang/pull/57054) [Fix] [AMD] deterministic: Keep the causal conv1d prefill on Triton in batch-invariant mode
- [#56186](https://github.com/sgl-project/sglang/pull/56186) [Fix] cookbook: Omit HiCache from DeepSeek V4.1 PD decode commands
- [#56252](https://github.com/sgl-project/sglang/pull/56252) [Feat] hicache: Add GPU page staging for page-unified direct-linker
- [#57921](https://github.com/sgl-project/sglang/pull/57921) [Test] spec: Give the post-verify commit test's fakes a request table after #57830
- [#57882](https://github.com/sgl-project/sglang/pull/57882) [Test] inkling: Fix the request-unit verify commit test after #57830
- [#54194](https://github.com/sgl-project/sglang/pull/54194) [Feat] sglang-processor: Render MiniMax-M3 image chats with one placeholder per image
- [#57511](https://github.com/sgl-project/sglang/pull/57511) [Perf] diffusion/anima: Fuse BF16 Q/K RMSNorm with FP32 RoPE on SM103
- [#57536](https://github.com/sgl-project/sglang/pull/57536) [Perf] diffusion/sensenova: Replay image generation for paired requests
- [#57565](https://github.com/sgl-project/sglang/pull/57565) [Perf] diffusion: Skip Vidu-S3 Editing Mini source upsampling on VAE cache hits
- [#57967](https://github.com/sgl-project/sglang/pull/57967) [Perf] simulator: Vectorize CPU paged alloc_extend at page level
- [#57867](https://github.com/sgl-project/sglang/pull/57867) [Fix] simulator: Fix HiCache L2 load-back overhead, layer-wise pipelining, and physical hooks
- [#55589](https://github.com/sgl-project/sglang/pull/55589) [Perf] [NVIDIA] diffusion: Pipeline TP2 PCIe peer partials via copy-engine push (MiniMax-H3,Qwen-Image-2.1, Z-Image)
- [#57970](https://github.com/sgl-project/sglang/pull/57970) [Feat] [Intel] xpu_kernel: update sglang-kernel-xpu to 0.8.0
- [#57918](https://github.com/sgl-project/sglang/pull/57918) [Fix] lora: Fail runtime adapter loads and unloads cleanly instead of crashing the scheduler
- [#57920](https://github.com/sgl-project/sglang/pull/57920) [Fix] sampling: Reject bad top_k / reserved custom_params per request instead of crashing the scheduler
- [#55935](https://github.com/sgl-project/sglang/pull/55935) [Perf] kv-shard: Free tree-held KV pages by their rotation phase
- [#52205](https://github.com/sgl-project/sglang/pull/52205) [Fix] multimodal: Remove unnecessary pin_memory() in CPU video decoding and preprocessing
- [#56910](https://github.com/sgl-project/sglang/pull/56910) [Fix] [Intel] deps: Pin compressed-tensors to 0.18.0 for XPU
- [#54787](https://github.com/sgl-project/sglang/pull/54787) [Feat] model/ergo: Add explicit all-reduce EP, BF16 router GEMM, and breakable prefill CUDA graphs
- [#57907](https://github.com/sgl-project/sglang/pull/57907) [Test] [NPU] kimi_k3: remove deprecated SGLANG_DSPARK_FOLDED_SAMPLING env from decode prefix case
- [#57701](https://github.com/sgl-project/sglang/pull/57701) [Perf] [Ascend] dsv4: Reduce memory use when building RoPE tables
- [#57692](https://github.com/sgl-project/sglang/pull/57692) [Fix] mem_cache: Price the prefill window lag only where retirement applies it
- [#57655](https://github.com/sgl-project/sglang/pull/57655) [Refactor] mem_cache: Give window retirement and its price one owner
- [#57687](https://github.com/sgl-project/sglang/pull/57687) [Fix] mem_cache: Credit a streaming turn only with its record's window rows
- [#57686](https://github.com/sgl-project/sglang/pull/57686) [Fix] mem_cache: Count a running request's held window rows in its decode cap
- [#57621](https://github.com/sgl-project/sglang/pull/57621) [Refactor] mem_cache: Lay out fused drafts from their declared parts
- [#57654](https://github.com/sgl-project/sglang/pull/57654) [Refactor] mem_cache: Size unified concurrency as for a plan without state
- [#57653](https://github.com/sgl-project/sglang/pull/57653) [Fix] attention: Launch linear-attention kernels with sequence-heads on grid axis 0
- [#53989](https://github.com/sgl-project/sglang/pull/53989) [Perf] vision: Prefer FA4 over the fused kernel on consumer Blackwell (SM120)
- [#51486](https://github.com/sgl-project/sglang/pull/51486) [Feat] WeightCache: snapshot/loader interface
- [#56602](https://github.com/sgl-project/sglang/pull/56602) [Feat] disagg: Free a failed or aborted prefill request's KV after its transfer drains
- [#53821](https://github.com/sgl-project/sglang/pull/53821) [Perf] disagg: Allow PP prefill early last-chunk send on MLA models
- [#57925](https://github.com/sgl-project/sglang/pull/57925) [Fix] [Intel] xeon: Run PR CI containers with HF_HUB_OFFLINE=1
- [#57830](https://github.com/sgl-project/sglang/pull/57830) [Fix] mem_cache: Keep padded verify scratch off the other sub-pools' sink rows
- [#53065](https://github.com/sgl-project/sglang/pull/53065) [Fix] function_call: Keep whitespace in DeepSeek DSML string arguments
- [#57375](https://github.com/sgl-project/sglang/pull/57375) [Perf] mm: Stage shared-memory features through pinned memory on their way to the GPU
- [#57496](https://github.com/sgl-project/sglang/pull/57496) [Feat] zaya: Add Zaya1.5 AR support, zyphra_xml parser, and cookbook

#### 🐛 New Issues
- [#57725](https://github.com/sgl-project/sglang/issues/57725) [Bug] HiCache buffer_only: grid-aligned final GDN/Mamba checkpoint can limit external-storage prefix reuse (32K: 87.5% → 99.8%) 💬2
- [#57965](https://github.com/sgl-project/sglang/issues/57965) [Bug] DeepGEMM MoE auto layout makes eager prefill output depend on free GPU memory 💬2
- [#57735](https://github.com/sgl-project/sglang/issues/57735) [Bug] grammar/bitmask_ops: ignored row strides corruption, signed int32 >2 GiB overflow (CUDA IMA), unguarded negative/OOB indices, and float64 num_warps=64 launch crash 💬2
- [#57870](https://github.com/sgl-project/sglang/issues/57870) [RFC] Use XGrammar to draft tokens for structured outputs (GaaD) 💬1
- [#57715](https://github.com/sgl-project/sglang/issues/57715) [CI] test_tbo_shared_experts_fusion.py fails on main: CUDA OOM in DeepGEMM JIT warmup after mem_fraction_static rose to 0.929 💬1
- [#57813](https://github.com/sgl-project/sglang/issues/57813) [Bug] MistralDetector silently drops the second tool call in parallel [TOOL_CALLS] arrays during streaming 💬1
- [#57734](https://github.com/sgl-project/sglang/issues/57734) [Bug] kvcache/dsv4_unified_kv_store: unguarded negative state_slot/pos OOB write, signed int32 >2 GiB overflow (CUDA IMA), ignored BF16 pool strides, and missing ring_stride validation 💬1
- [#57739](https://github.com/sgl-project/sglang/issues/57739) [Bug] quantization/awq_triton: silent ~50% weight corruption when block_size_y > group_size, ignored strides (66 memcheck OOB reads), int32 >2 GiB overflow (CUDA IMA), and gridDim.y > 65535 crash 💬1
- [#57723](https://github.com/sgl-project/sglang/issues/57723) [Feature] KV-preserving drain: move idle session KV to surviving workers before a worker shuts down 💬1
- [#57699](https://github.com/sgl-project/sglang/issues/57699) [Bug] row_parallel_weight_loader silently drops rows beyond tp_size × shard size 💬1
- [#57998](https://github.com/sgl-project/sglang/issues/57998) [RFC] EPD: Let Prefill provide the final multimodal prompt layout to Decode
- [#57919](https://github.com/sgl-project/sglang/issues/57919) [CI] test_eagle_post_verify_graphs fails on main: fake model runner has no runner_ids after #57830
- [#57881](https://github.com/sgl-project/sglang/issues/57881) [CI] test_inkling_checkpoint_indices fails on main: padded verify scratch row [1, 2, -1] != [1, 2, 0]
- [#57990](https://github.com/sgl-project/sglang/issues/57990) [Bug] Native streaming benchmarks keep only the last incremental text segment
- [#57979](https://github.com/sgl-project/sglang/issues/57979) [Bug] Radix Cache can return stale expert IDs for a recomputed prompt token
- [#57944](https://github.com/sgl-project/sglang/issues/57944) [Bug] hicache/kvcr: use-after-close race between close() and in-flight _wait
- [#57924](https://github.com/sgl-project/sglang/issues/57924) [Bug] Pi0.5 requires access to the gated google/paligemma-3b-pt-224 tokenizer even when requests carry tokens
- [#57923](https://github.com/sgl-project/sglang/issues/57923) [Bug] Pi0.5 bench_pi05_openpi.py --sglang-api python fails: config namespace 'parallel' not published
- [#57913](https://github.com/sgl-project/sglang/issues/57913) [Feature][NPU] Support local SSD placement for DeepSeek-V4.1 Engram tables on Ascend A5
- [#57902](https://github.com/sgl-project/sglang/issues/57902) [Feature/Bug] DSpark enforces speculative_num_draft_tokens == gamma + 1, blocking shorter offload-friendly draft lengths (k < 8)
- [#57895](https://github.com/sgl-project/sglang/issues/57895) [Bug] qwen4: a <tool_call> the model quotes as text (answer, written file) is returned as a real tool call
- [#57890](https://github.com/sgl-project/sglang/issues/57890) [Perf] Avoid per-token Python objects while computing GLM multimodal positions
- [#57889](https://github.com/sgl-project/sglang/issues/57889) [Feature] Accept multimodal routing labels on Chat Completions requests
- [#57888](https://github.com/sgl-project/sglang/issues/57888) [Bug] Packed precomputed image rows remain bundled after spatial merging
- [#57877](https://github.com/sgl-project/sglang/issues/57877) [Bug] prefill_attention.py: signed int32 offset overflow in context_attention_fwd on interleaved QKV tensors (>= 2^31)
- [#57845](https://github.com/sgl-project/sglang/issues/57845) [Feature] Allow per-worker GPU placement for video preprocessing across tokenizer workers
- [#57838](https://github.com/sgl-project/sglang/issues/57838) [Bug] qwen4-exp: leftover FP8 ngram_embedding.weight_scale silently scales a BF16 PLE table
- [#57812](https://github.com/sgl-project/sglang/issues/57812) [Bug] HermesDetector scales superlinearly O(n^2) during streaming (1.66s for an 8 KB tool argument)
- [#57741](https://github.com/sgl-project/sglang/issues/57741) [Bug] lora/embedding_lora_a: unguarded adapter/token/extra indices & unclamped rank_val row corruption (276 memcheck errors), int32 >2 GiB overflow (CUDA IMA), and gridDim.y > 65535 crash
- [#57740](https://github.com/sgl-project/sglang/issues/57740) [Bug] speculative/dflash_candidates: duplicate candidate IDs on -inf rows, non-pow2 TP compile crash, ignored strides (132 memcheck OOB reads), gridDim.y > 65535 crash, and int32 overflow
- [#57738](https://github.com/sgl-project/sglang/issues/57738) [Bug] (v0.5.17 and earlier): silent multimodal feature corruption via CUDA IPC pool CPU-acknowledge race — independently confirmed by dynamic analysis (fixed on main by #33949)
- [#57733](https://github.com/sgl-project/sglang/issues/57733) [Bug] lora/chunked_embedding_lora_a: unused vocab_size OOB read (CUDA IMA), unguarded negative lora_index, signed int32 >2 GiB overflow, and unclamped rank_val row corruption
- [#57732](https://github.com/sgl-project/sglang/issues/57732) [Bug] dsa/transform_index: OOB topk_indices >= width read, gridDim.y >= 65536 crash, signed int32 >2 GiB overflow (CUDA IMA), strided topk=2048 corruption, and zero-topk compile crash
- [#57730](https://github.com/sgl-project/sglang/issues/57730) [Bug] dsv4_request_window_copy: aliased overlapping copy CTA data race, negative-slot OOB read/write, ignored commit strides, and missing validation
- [#57729](https://github.com/sgl-project/sglang/issues/57729) [Bug] shuffle_5d_cache: SWA negative-slot OOB read before guard, unguarded gather sentinel, signed int32 >2 GiB overflow (CUDA IMA), and ignored head/slot strides
- [#57728](https://github.com/sgl-project/sglang/issues/57728) [Bug] dsv4_main_kv_store: signed int32 >2 GiB offset overflow (CUDA IMA), negative-slot OOB writes, empty-batch launch, and strided view rejection
- [#57711](https://github.com/sgl-project/sglang/issues/57711) EOL/unsupported dependency pins (found with eolaudit)
- [#57720](https://github.com/sgl-project/sglang/issues/57720) [Feature] disaggregation: mark KV-transfer failure aborts with an err_type
- [#57709](https://github.com/sgl-project/sglang/issues/57709) [diffusion] LTX-2.3 eval requests (rollout=False) fail with 500 at guidance_scale 1.0
- [#57695](https://github.com/sgl-project/sglang/issues/57695) [Feature] decisions: Fold single-token case and leading-space variants for yes_no scoring (fixes Qwen4 / multimodal Qwen3.8 label_mass collapse)
- [#57694](https://github.com/sgl-project/sglang/issues/57694) [Bug] HiCache D2H backup races row reuse: backup content can be silently torn (deterministic reproducer + production-config window measurements)
- [#57691](https://github.com/sgl-project/sglang/issues/57691) [Bug] `ChatCompletionRequest.set_json_schema` raises unhandled `TypeError`/`AttributeError` (HTTP 500) and mutates caller input dict when `response_format.schema.properties` is `null` or non-dict
- [#57683](https://github.com/sgl-project/sglang/issues/57683) [Bug] transformers: sglang_flash_attention_forward returns flattened 2D tensor without head dimension

#### 🔒 Closed Issues
- [#49519](https://github.com/sgl-project/sglang/issues/49519) [Bug] rust-server: /generate text prompts get no BOS when the tokenizer relies on add_bos_token
- [#38924](https://github.com/sgl-project/sglang/issues/38924) [Bug] DeepSeek V4/V3.2 DSML tool-call parser occasionally wraps arguments in a spurious "arguments"/"input" key
- [#56968](https://github.com/sgl-project/sglang/issues/56968) [Bug] Qwen4-35B-A3B on A100 (SM80): QSA sparse attention falls into FlashAttention CuTe and fails with MLIR crd2idx error
- [#42672](https://github.com/sgl-project/sglang/issues/42672) [Bug] NPU HiCache: MHATokenToKVPoolHost crashes when the device k_buffer is a single tensor (since #40326)
- [#44219](https://github.com/sgl-project/sglang/issues/44219) [Bug] Mistral streaming deletes closing brackets from ordinary text
- [#43706](https://github.com/sgl-project/sglang/issues/43706) [Bug] Ordinary --api-key authorizes ADMIN_OPTIONAL management endpoints when --admin-api-key is unset
- [#44106](https://github.com/sgl-project/sglang/issues/44106) [Bug] `--enable-symm-mem`: the 4 GiB symmetric-memory pool and NCCL buffers are not taken out of `--mem-fraction-static`, so the server runs out of memory after start-up
- [#43352](https://github.com/sgl-project/sglang/issues/43352) [Bug] runai_streamer: CPU-path tensors alias the streamer's staging buffers, so loaders that hold a tensor read overwritten bytes
- [#44284](https://github.com/sgl-project/sglang/issues/44284) Breakable prefill CUDA graph backend trips torch CachingHostAllocator assert (`use_count > 0`) when graphs are re-captured after destruction
- [#44172](https://github.com/sgl-project/sglang/issues/44172) [Feature] Could you include the sgl-model-gateway container image alongside each version release?
- [#44244](https://github.com/sgl-project/sglang/issues/44244) [Bug] deepep_v2 crashes at startup on a cold DeepGEMM cache: rank-0-only precompile exceeds ElasticBuffer's 100 s GPU timeout
- [#40155](https://github.com/sgl-project/sglang/issues/40155) [Bug] Spec-v2 workers diverge on forward_batch_generation signature — 4 of 7 missing pp_proxy_tensors the scheduler always passes
- [#44189](https://github.com/sgl-project/sglang/issues/44189) [Bug] Profiler filename components escape output_dir
- [#44099](https://github.com/sgl-project/sglang/issues/44099) Qwen4-Exp (Qwen3.8-Flash-Next) QSA MTP: draft_tokens > compress ratio and topk > 1 crash late in scheduler init instead of failing arg validation
- [#57715](https://github.com/sgl-project/sglang/issues/57715) [CI] test_tbo_shared_experts_fusion.py fails on main: CUDA OOM in DeepGEMM JIT warmup after mem_fraction_static rose to 0.929
- [#44278](https://github.com/sgl-project/sglang/issues/44278) [Bug] benchmark peak concurrency counts sequential requests as overlapping
- [#44084](https://github.com/sgl-project/sglang/issues/44084) [Feature] [diffusion] ComfyUI plugin: free the SGLD worker's GPU memory when ComfyUI unloads the model
- [#44083](https://github.com/sgl-project/sglang/issues/44083) [Bug] [diffusion] ComfyUI plugin: server-mode bugs in SGLDiffusion nodes
- [#44178](https://github.com/sgl-project/sglang/issues/44178) [Bug] DeepSeek-V4.1-Flash on SM120: historical report of NCCL initialization failure with DSPARK
- [#44171](https://github.com/sgl-project/sglang/issues/44171) [RFC] Preserve multimodal identity end to end: precomputed inputs, collision-safe KV reuse, and KV-event parity
- [#44159](https://github.com/sgl-project/sglang/issues/44159) [Feature] Accept per-item precomputed media with explicit offsets and hashes
- [#57455](https://github.com/sgl-project/sglang/issues/57455) [CI] test_graph_stream_priority.py fails on main: '_GlueBackend' object has no attribute 'requires_eager_metadata_for'
- [#57919](https://github.com/sgl-project/sglang/issues/57919) [CI] test_eagle_post_verify_graphs fails on main: fake model runner has no runner_ids after #57830
- [#57881](https://github.com/sgl-project/sglang/issues/57881) [CI] test_inkling_checkpoint_indices fails on main: padded verify scratch row [1, 2, -1] != [1, 2, 0]
- [#56817](https://github.com/sgl-project/sglang/issues/56817) [Bug] [Perf] attention: Triton grouped decode stage 1 is up to 82% slower since #47410 (FP8 KV, GB200)
- [#57548](https://github.com/sgl-project/sglang/issues/57548) [CI] simulator-test-cpu fails on main: No module named 'mooncake' in PD e2e

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,203 · **Open issues:** 3,112 · **Last push:** <1h ago

Today was relatively routine for llama.cpp, with no new releases but several significant merged pull requests. Notable updates include improved support for multi-token processing in MoE MMVQ kernels and optimizations for CUDA, such as better handling of F16 and BF16 tensors in the NCCL AllReduce. User interface enhancements were also made, including adjustments to the Llama Chat app to improve user experience on desktop windows. On the issue tracking front, a significant concern arose regarding ggml-vulkan, which exhibited a bottleneck with initial model tensor uploads on Windows Intel Arc A770, reported to be around 12-14 MB/s.

#### ✅ Merged PRs
- [#33903](https://github.com/ggml-org/llama.cpp/pull/33903) sycl : support multi-token (ne12 <= 8) in MoE MMVQ kernels
- [#34659](https://github.com/ggml-org/llama.cpp/pull/34659) CUDA: reduce F16 and BF16 tensors in their own type in the NCCL AllReduce
- [#34673](https://github.com/ggml-org/llama.cpp/pull/34673) ci: comment out musa job in build-cuda-ubuntu workflow
- [#34668](https://github.com/ggml-org/llama.cpp/pull/34668) ui: no tab fade, taller sidebar rows, and settings-width MCP and search dialogs
- [#33024](https://github.com/ggml-org/llama.cpp/pull/33024) ggml : let MUL_MAT and MUL_MAT_ID write a BF16 result (CPU, CUDA)
- [#33891](https://github.com/ggml-org/llama.cpp/pull/33891) ui: return the queued message to the chat form when a reply is stopped
- [#33388](https://github.com/ggml-org/llama.cpp/pull/33388) jinja : keep input marking through split, join and tojson
- [#34625](https://github.com/ggml-org/llama.cpp/pull/34625) CUDA: use the SIMT implicit GEMM for CONV_2D on NVIDIA without tensor cores
- [#33639](https://github.com/ggml-org/llama.cpp/pull/33639) vulkan: compile shaders on demand with shaderc
- [#31234](https://github.com/ggml-org/llama.cpp/pull/31234) CUDA: use q4_0 and q8_0 K/V in the tile kernel
- [#34024](https://github.com/ggml-org/llama.cpp/pull/34024) ui: fit Llama Chat to desktop app windows
- [#34650](https://github.com/ggml-org/llama.cpp/pull/34650) hexagon: HVX optimizations in FA and MM
- [#33922](https://github.com/ggml-org/llama.cpp/pull/33922) vulkan: disable integer dot product on Turnip Adreno 6xx
- [#33544](https://github.com/ggml-org/llama.cpp/pull/33544) sycl : support non-contiguous f32 src0 in OUT_PROD
- [#34654](https://github.com/ggml-org/llama.cpp/pull/34654) build-xcframework : link libvendor-wuffs.a into the xcframework dylib
- [#34122](https://github.com/ggml-org/llama.cpp/pull/34122) CUDA: write the q8_1 rows of RMS_NORM*w for the matmuls that read it
- [#33797](https://github.com/ggml-org/llama.cpp/pull/33797) sycl : fix GROUP_NORM for batched inputs
- [#34190](https://github.com/ggml-org/llama.cpp/pull/34190) sycl : build the ESIMD grouped GEMM per dpas width in its own device image
- [#34509](https://github.com/ggml-org/llama.cpp/pull/34509) opencl: perf optimization, reuse the xmem GEMM scratch across calls
- [#34312](https://github.com/ggml-org/llama.cpp/pull/34312) opencl : drop the unused Adreno weight-transpose buffers
- [#34518](https://github.com/ggml-org/llama.cpp/pull/34518) opencl: only fuse q4_K mv with GLU ops allowed by the kernel
- [#32510](https://github.com/ggml-org/llama.cpp/pull/32510) opencl: add A7 DP4A bin kernels for Q4_0, Q4_K, Q5_K, Q6_K and Q8_0
- [#34535](https://github.com/ggml-org/llama.cpp/pull/34535) opencl: check weight widths in fused norm and rms_norm
- [#34476](https://github.com/ggml-org/llama.cpp/pull/34476) vulkan: add bfloat16 support for conv_2d_dw
- [#34536](https://github.com/ggml-org/llama.cpp/pull/34536) convert: add MiniMind (jingyaogong/minimind-3) tokenizer to pre-tokenizer table
- [#34597](https://github.com/ggml-org/llama.cpp/pull/34597) CUDA: FA mask scan reads a mask shared by every sequence
- [#34605](https://github.com/ggml-org/llama.cpp/pull/34605) ci: add hf-buckets ccache to hexagon-stub workflow
- [#34599](https://github.com/ggml-org/llama.cpp/pull/34599) Fix CI: bump ccache-action to v1.2.28
- [#34376](https://github.com/ggml-org/llama.cpp/pull/34376) ui : route chat service requests through serverUrl()
- [#33161](https://github.com/ggml-org/llama.cpp/pull/33161) cuda : use constant V load length when head dim is unpadded
- [#34581](https://github.com/ggml-org/llama.cpp/pull/34581) CUDA : specialize mm_ids_helper for n_expert_used == 1
- [#34574](https://github.com/ggml-org/llama.cpp/pull/34574) tests : add test-backend-allreduce for multi-device AllReduce
- [#34578](https://github.com/ggml-org/llama.cpp/pull/34578) mtmd : return error instead of abort on short audio and invalid preproc tiles
- [#34439](https://github.com/ggml-org/llama.cpp/pull/34439) mtmd: add phonon tts model support
- [#34539](https://github.com/ggml-org/llama.cpp/pull/34539) server: (test) reuse the same server instance if possible

#### 🐛 New Issues
- [#34644](https://github.com/ggml-org/llama.cpp/issues/34644) Misc. bug: ggml-vulkan: ~12-14 MB/s initial model tensor upload bottleneck on Windows Intel Arc A770 (ReBAR enabled) `bug-unconfirmed` 💬1
- [#34640](https://github.com/ggml-org/llama.cpp/issues/34640) Vulkan: decode 5-10x slower on Windows (RDNA1 5700 XT and NVIDIA Turing), b10000 -> b13171 💬1
- [#34587](https://github.com/ggml-org/llama.cpp/issues/34587) Feature Request: Easy way to get local and remote model's global bpw size and tensor mix summary `enhancement` 💬1
- [#34681](https://github.com/ggml-org/llama.cpp/issues/34681) Misc. bug: CUDA Graph replay silently returns wrong F32 values after an F16/BF16 input switch `bug-unconfirmed`
- [#34680](https://github.com/ggml-org/llama.cpp/issues/34680) Misc. bug: CUDA reports support for I64 CONT and DUP but aborts on transposed or permuted inputs `bug-unconfirmed`
- [#34621](https://github.com/ggml-org/llama.cpp/issues/34621) Misc. bug: CUDA: the NCCL AllReduce reads F16 and BF16 tensors as F32
- [#34675](https://github.com/ggml-org/llama.cpp/issues/34675) Feature Request: zero-copy mmap weight import for read-only CUDA UMA iGPUs (Jetson Orin) `enhancement`
- [#34651](https://github.com/ggml-org/llama.cpp/issues/34651) [Bug/Build] NVIDIA GB10 (DGX Spark, sm_121) silently falls back to compute_90 PTX JIT when built with sm_120a but without 1210
- [#34648](https://github.com/ggml-org/llama.cpp/issues/34648) llama: process_ubatch selects batch threadpool instead of decode threadpool for multi-sequence decode `bug-unconfirmed`
- [#34632](https://github.com/ggml-org/llama.cpp/issues/34632) Misc. bug: peg-native chat parser throws std::runtime_error on valid JSON key reordering (arguments before name) and trailing text `bug-unconfirmed`
- [#34627](https://github.com/ggml-org/llama.cpp/issues/34627) Misc. bug: ggml_backend_meta_device is not thread-safe, parallel model loads with -sm tensor crash
- [#34620](https://github.com/ggml-org/llama.cpp/issues/34620) Feature Request: Vulkan: iq3_s mat-vec with 16 invocations per superblock (+5% at 4-token batches on RDNA3)
- [#34618](https://github.com/ggml-org/llama.cpp/issues/34618) Feature Request: faster AllReduce of small tensors for -sm tensor on NVIDIA GPUs with NVLink
- [#34613](https://github.com/ggml-org/llama.cpp/issues/34613) Misc. bug: llama_sampler_init_grammar leaves non-EOG LLAMA_TOKEN_TYPE_CONTROL tokens unmasked at accepting states `bug-unconfirmed`
- [#34604](https://github.com/ggml-org/llama.cpp/issues/34604) Eval bug: CUDA decode on Pascal (sm_61) is 4x slower than Vulkan and near CPU speed (zaya1)
- [#34601](https://github.com/ggml-org/llama.cpp/issues/34601) Misc. bug: CUDA supports_op rejects transposed I16 CPY, causing CPU fallback `bug-unconfirmed`
- [#34598](https://github.com/ggml-org/llama.cpp/issues/34598) Eval bug: qwen4exp with `-sm tensor` falls to ~10 t/s after #34164 (direct depthwise conv assigned to CPU)
- [#34594](https://github.com/ggml-org/llama.cpp/issues/34594) Eval bug: opencl: ggml_cl_flash_attn_prefill_bin infers is_causal on NULL-mask attention

#### 🔒 Closed Issues
- [#29350](https://github.com/ggml-org/llama.cpp/issues/29350) Misc. bug: llama-common headers not getting installed
- [#30357](https://github.com/ggml-org/llama.cpp/issues/30357) Eval bug: server: reasoning/content whitespace is not round-trippable for Qwen3.5+ chat templates → prefix-cache invalidation (full re-prefill on hybrid models) when the model emits non-canonical whitespace
- [#33494](https://github.com/ggml-org/llama.cpp/issues/33494) Eval bug: SYCL: Gemma 4 26B-A4B expert tensors placed on the CPU between b12808 and b12888 (scaled MUL_MAT_ID, #28898?), prompt processing 10x slower on Arc Pro B70
- [#31353](https://github.com/ggml-org/llama.cpp/issues/31353) Feature Request: injection at the start of the thinking process
- [#32290](https://github.com/ggml-org/llama.cpp/issues/32290) Eval bug: Vulkan/RADV ~18% tg128 regression on Radeon 890M (RDNA 3.5, UMA) between b10830 and b12387
- [#31410](https://github.com/ggml-org/llama.cpp/issues/31410) llama-server chat weird behavior not sure if model related.
- [#34418](https://github.com/ggml-org/llama.cpp/issues/34418) Misc. bug: CI [SYCL] Missing unzip.exe for windows CI build of SYCL
- [#31436](https://github.com/ggml-org/llama.cpp/issues/31436) Eval bug: realtime output modalities audio glitch or is this expected? LFM3-Audio
- [#34311](https://github.com/ggml-org/llama.cpp/issues/34311) Eval bug: OpenCL on Adreno allocates 334 MiB of transpose buffers that nothing uses since #22335
- [#32871](https://github.com/ggml-org/llama.cpp/issues/32871) Misc. bug: Prefill performance drop on A4000 (sm_86) in b12285 with gemma4 and deepseek
- [#34621](https://github.com/ggml-org/llama.cpp/issues/34621) Misc. bug: CUDA: the NCCL AllReduce reads F16 and BF16 tensors as F32

### Ollama (`ollama/ollama`)

**Stars:** 190,169 · **Open issues:** 5,136 · **Last push:** 14h ago

On December 14, 2026, there were no new releases for Ollama, but the key development came from the merged pull request #20464, which added support for the Nemotron Bolt model to the Gemma4 framework. Several new issues were reported, with #20469 being particularly notable as users are experiencing difficulties loading models, remaining stuck on a loading screen. Additionally, #20475 proposes the inclusion of an "About" section in the desktop app, which would display the current build and offer a "Check for updates" button. Other issues raised relate to CI caching, dependency management, and enhancements to the Cloud usage API. Overall, it was a day of routine updates with a focus on improving user experience and addressing specific technical challenges.

#### ✅ Merged PRs
- [#20464](https://github.com/ollama/ollama/pull/20464) gemma4: support Nemotron Bolt

#### 🐛 New Issues
- [#20469](https://github.com/ollama/ollama/issues/20469) Ollama unable to load model, it keep Loading ... `bug` 💬4
- [#20475](https://github.com/ollama/ollama/issues/20475) Add an "About" section to the desktop app showing the current build and a "Check for updates" button
- [#20474](https://github.com/ollama/ollama/issues/20474) ci: test.yaml caches are only saved on PR refs, so PRs cannot share them
- [#20470](https://github.com/ollama/ollama/issues/20470) EOL/unsupported dependency pins (found with eolaudit)
- [#20468](https://github.com/ollama/ollama/issues/20468) Cloud usage API: add per-API-key breakdown (`group_by=key`) `feature request`

#### 🔒 Closed Issues
- [#20253](https://github.com/ollama/ollama/issues/20253) KV cache is not reused when switching thinking levels ( qwen4 35b )
- [#19976](https://github.com/ollama/ollama/issues/19976) hf.co/…:Q2_0 pulls the PQ2_0.gguf file when both exist (substring match)

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,090 · **Open issues:** 6,406 · **Last push:** <1h ago

On December 14, 2026, there were no new releases for LiteLLM, but several important pull requests were merged. Notable improvements included #58490, which fixes the CI process to test the Redis cache built at proxy startup, and #57714, which adds functionality to re-read a rotated Redis password for new connections. Additionally, #58488 addressed issues with deployment slots during streaming of responses and text completions. Among the new issues reported, #58482 proposes a feature to enhance deployment routing using the vLLM GET /health endpoint without generating tokens, highlighting ongoing enhancements to system efficiency.

#### ✅ Merged PRs
- [#58490](https://github.com/BerriAI/litellm/pull/58490) fix(ci): test the Redis cache built at proxy startup
- [#58488](https://github.com/BerriAI/litellm/pull/58488) fix(router): hold deployment slots while Responses and text completions stream
- [#57714](https://github.com/BerriAI/litellm/pull/57714) feat(redis): re-read a rotated Redis password for new connections
- [#58139](https://github.com/BerriAI/litellm/pull/58139) feat(redis): add the password_refresh setting to Redis clients
- [#58483](https://github.com/BerriAI/litellm/pull/58483) fix(router): keep default_fallbacks from leaking into other routers

#### 🐛 New Issues
- [#58482](https://github.com/BerriAI/litellm/issues/58482) [Feature]: Use vLLM GET /health for deployment routing without generating tokens `llm translation` `priority:p3` `domain:platform` 💬1
- [#58486](https://github.com/BerriAI/litellm/issues/58486) [Bug]: __no_fallback__ in context_window_fallbacks / content_policy_fallbacks is ignored; 400s walk the generic fallbacks chain (regressed after 1.103.11) `llm translation` `domain:routing` `priority:p1` 💬1
- [#58485](https://github.com/BerriAI/litellm/issues/58485) [Bug]: x-litellm-attempted-fallbacks reports 1 on a multi-hop fallback chain (regressed in 1.104.0) `llm translation` `domain:routing` `priority:p1` 💬1
- [#58546](https://github.com/BerriAI/litellm/issues/58546) [Bug]: v1.113.1 proxy worker still leaks ~28-72 KiB/req anonymous RSS after fixing #58092/#58206 (anon_mmap + heap growth)
- [#58520](https://github.com/BerriAI/litellm/issues/58520) [Bug]: Gemini pairs parallel tool results with the wrong calls when they come back out of order `llm translation` `domain:llm-translation` `priority:p2`
- [#58531](https://github.com/BerriAI/litellm/issues/58531) [Bug]: Message redaction leaves rerank query and documents in spend logs and callback payloads `priority:p2` `domain:observability`
- [#58497](https://github.com/BerriAI/litellm/issues/58497) [Bug]: stream_chunk_builder silently overwrites split function.name SSE deltas instead of concatenating `bug` `llm translation` `domain:llm-translation` `priority:p2`
- [#58516](https://github.com/BerriAI/litellm/issues/58516) [Feature]: Standalone config-file mode with automatic in-memory reload (APISIX-style, no database) `priority:p3` `domain:platform`
- [#58495](https://github.com/BerriAI/litellm/issues/58495) [Feature]: Pluggable MemoryStore protocol, explicit user/team/org scopes, and pre-call recall for Gateway Memory `llm translation` `priority:p3` `domain:agent-gateway`
- [#58462](https://github.com/BerriAI/litellm/issues/58462) [Feature]: Can a marketplace provider such as MartLLM be added to the model price file `llm translation` `priority:p3` `domain:spend-budgets`
- [#58474](https://github.com/BerriAI/litellm/issues/58474) [Bug]: /v1/models lists an access group tag instead of its models when the tag is inside a DB access group `llm translation` `priority:p2` `domain:auth`

#### 🔒 Closed Issues
- [#34105](https://github.com/BerriAI/litellm/issues/34105) [Bug]: Bedrock Converse silently drops `reasoning_effort` for non-Anthropic/Nova2/GPT-OSS models (e.g. Qwen3 on Bedrock)
- [#58434](https://github.com/BerriAI/litellm/issues/58434) [Bug]: Setting default_fallbacks on one Router changes where later routers retry failed requests
- [#35879](https://github.com/BerriAI/litellm/issues/35879) [Bug]: Responses API bridge does not fire for router wildcard deployments — responses-only models 404 on chat completions
- [#40068](https://github.com/BerriAI/litellm/issues/40068) [Bug]: Headroom CCR streaming conversion leaves `stream_options` in the upstream request after setting `stream=false` (DeepSeek 400)
- [#40120](https://github.com/BerriAI/litellm/issues/40120) [Bug]: HiddenParamsAsyncIteratorWrapper hides completed_response → container ownership skipped on streaming /v1/responses
- [#58454](https://github.com/BerriAI/litellm/issues/58454) [Bug]: Streaming Responses and text completions release max_parallel_requests slots too early
- [#58423](https://github.com/BerriAI/litellm/issues/58423) [Bug]: Cache control permission check silently lets requests through if an error happens
- [#40076](https://github.com/BerriAI/litellm/issues/40076) [Feature]: Allow per-deployment client header forwarding
- [#40093](https://github.com/BerriAI/litellm/issues/40093) application-inference-profile ARN: capability lookup empty → adaptive thinking downgraded + diagnostics/context_management leak to Bedrock (400 on Claude 5 groups)
- [#40099](https://github.com/BerriAI/litellm/issues/40099) [Bug] `true_passthrough` pre-session probe cannot authenticate against servers whose identity travels in a configured extra header
- [#40104](https://github.com/BerriAI/litellm/issues/40104) [Bug]: sensitive_data_masker never masks plural secret/password/certificate field names
- [#40128](https://github.com/BerriAI/litellm/issues/40128) [Bug]: Cache key varies with request-body key order, so identical requests miss

### Unsloth (`unslothai/unsloth`)

**Stars:** 83,941 · **Open issues:** 832 · **Last push:** <1h ago

On December 14, 2026, there were no new releases for Unsloth. However, a series of impactful developments occurred as several pull requests were merged, including enhancements to the Studio MiniMax-H3-Image that significantly optimized matmul processing on ROCm, reducing encode time from 195 seconds to just 0.6 seconds on the RX 7900 XTX. Additionally, fixes were made to improve stability and performance, such as resolving a bug that caused CPU training to stop with a KeyError on chat datasets and addressing reference frame handling to improve memory efficiency. Among new issues, a notable bug was reported regarding the inability to complete model downloads, which could affect user experience significantly.

#### ✅ Merged PRs
- [#23479](https://github.com/unslothai/unsloth/pull/23479) Studio: name the missing RemoteDesktop portal interface on Hyprland and other wlroots desktops
- [#23112](https://github.com/unslothai/unsloth/pull/23112) Release Desktop: start the VirusTotal scan with the build and poll for publish
- [#23451](https://github.com/unslothai/unsloth/pull/23451) Studio MiniMax-H3-Image: run the vision patch embed as a matmul on ROCm (cold first encode 195 s to 0.6 s on RX 7900 XTX)
- [#23437](https://github.com/unslothai/unsloth/pull/23437) Studio: load the English strings of lazy surfaces with those surfaces, so startup JS is back under budget
- [#23449](https://github.com/unslothai/unsloth/pull/23449) Studio: send sd.cpp only the MiniMax-H3 reference frames it reads (CPU Ref2VA staging 2.6x faster, half the memory)
- [#23475](https://github.com/unslothai/unsloth/pull/23475) GRPO / RLOO: snapshot the in-memory policy into the default reference, like DPO / KTO
- [#23477](https://github.com/unslothai/unsloth/pull/23477) Fix TP / EP resume across quantized AdamW backends
- [#23468](https://github.com/unslothai/unsloth/pull/23468) DPO / KTO resume test: detect the sync callback from TRL's source file so it runs on TRL 1.x
- [#23467](https://github.com/unslothai/unsloth/pull/23467) Studio: a press no longer swaps the standing glass to its fill, so clicking a message stops repainting the sidebar and composer twice
- [#23470](https://github.com/unslothai/unsloth/pull/23470) Refuse use_async with fast_inference before vLLM starts
- [#23460](https://github.com/unslothai/unsloth/pull/23460) Pipeline parallel: refuse PEFT merge_and_unload / unload on a split model
- [#19551](https://github.com/unslothai/unsloth/pull/19551) [Bug] AMD: Unsloth Studio sizes a Linux Strix Halo at host RAM and ignores a large BIOS carve-out on the HIP build
- [#23472](https://github.com/unslothai/unsloth/pull/23472) Packed GGUF LoRA: merged exports add the expert delta once; unload drops the kept GGUF blocks
- [#22932](https://github.com/unslothai/unsloth/pull/22932) Unsloth Studio Images (AMD): say ROCm 10.x, not only 7.x, when the sd.cpp ROCm build has no runtime
- [#23471](https://github.com/unslothai/unsloth/pull/23471) Auto-fit: a non-finite previous norm is no clipping reference for the in-backward step
- [#23442](https://github.com/unslothai/unsloth/pull/23442) Studio: share one int8 activation rotation across FLUX.3 Klein Linears on sm89 (3% faster eager steps on L4)
- [#23466](https://github.com/unslothai/unsloth/pull/23466) Studio: keep Triton building on Windows with a stray VCINSTALLDIR or a triton outside platlib
- [#23465](https://github.com/unslothai/unsloth/pull/23465) FSDP2 / tensor parallel: refuse PEFT merge_and_unload / unload on a sharded model
- [#22275](https://github.com/unslothai/unsloth/pull/22275) Studio NPU: bump FastFlowLM to 1.0.16
- [#23361](https://github.com/unslothai/unsloth/pull/23361) Custom folder scan timeout configurable via env
- [#23462](https://github.com/unslothai/unsloth/pull/23462) Studio: turn on the Vulkan conv replay pin (#673) for R9700 Qwen4 MTP2
- [#23288](https://github.com/unslothai/unsloth/pull/23288) Studio: CPU training uses the formatted text, not a leftover prompt column
- [#23464](https://github.com/unslothai/unsloth/pull/23464) Studio: plan the thin-cache MoE CPU share only where it pays, and run it on the llama.cpp CPU expert pool
- [#23359](https://github.com/unslothai/unsloth/pull/23359) Studio: list a repo's GGUF quants when a cancelled hf --local-dir folder shares its id
- [#23463](https://github.com/unslothai/unsloth/pull/23463) Studio: turn on the CPU local MUL_MAT_ID pin (#654) for AMD Qwen4 Q4 CPU-expert launches
- [#23305](https://github.com/unslothai/unsloth/pull/23305) Studio: Guard image and video ejection by resident load ID
- [#23431](https://github.com/unslothai/unsloth/pull/23431) Studio: the API monitor honours Reduce motion, and glass area ceilings are named per area instead of a 10x wildcard
- [#23458](https://github.com/unslothai/unsloth/pull/23458) Context parallel GRPO: count each rollout once in the reward statistics, tokens seen and total batch size
- [#23461](https://github.com/unslothai/unsloth/pull/23461) Refuse AsyncGRPO / AsyncDistillation under expert or tensor parallel as vLLM trainers
- [#23447](https://github.com/unslothai/unsloth/pull/23447) Studio: turn on the Qwen3.8 allocator packing and MTP verify KV pins on spilled 12 and 16 GB CUDA cards
- [#23456](https://github.com/unslothai/unsloth/pull/23456) QAT-LoRA: restore the plain quantizer and release merged expert state on unload / merge_and_unload
- [#23440](https://github.com/unslothai/unsloth/pull/23440) Decode Unsloth Muon 8-bit momentum in portable resume
- [#23457](https://github.com/unslothai/unsloth/pull/23457) tp_clip_grad_norm_: clip over the world when gradients sit on different 1-D meshes
- [#23292](https://github.com/unslothai/unsloth/pull/23292) Studio: add GET /api/inference/cancel/{cancel_id} to confirm a cancelled request stopped
- [#23453](https://github.com/unslothai/unsloth/pull/23453) RLOO: use GRPO's stop-string aware truncation check
- [#23448](https://github.com/unslothai/unsloth/pull/23448) Ulysses DeepSeek: transformers 5.26+ V4 compressor API, plus test fixes
- [#23428](https://github.com/unslothai/unsloth/pull/23428) Studio: WebKit thread scroll visits only rows near the viewport, and the long-chat gate compares equal scroll distances
- [#23386](https://github.com/unslothai/unsloth/pull/23386) Fix relative image paths in sandbox HTML previews
- [#23455](https://github.com/unslothai/unsloth/pull/23455) Remove the New badge from Characters in the sidebar and Settings
- [#23443](https://github.com/unslothai/unsloth/pull/23443) Studio: LTX-2.5 text encoder on Windows skips the host copy when commit headroom is too low
- [#22885](https://github.com/unslothai/unsloth/pull/22885) Studio: show the model name, not the snapshot hash, in Most used models
- [#23434](https://github.com/unslothai/unsloth/pull/23434) unsloth start hermes: mount the pastes dir for the Docker terminal backend
- [#23445](https://github.com/unslothai/unsloth/pull/23445) Studio: turn on the Qwen4 MoE compact fetch CUDA pin and the down overlap pin for Qwen3.6 by default
- [#23424](https://github.com/unslothai/unsloth/pull/23424) Studio: pair separated FLUX.3 Klein prompts that share a text window on 2xT4 (19% faster alternating lists)
- [#23436](https://github.com/unslothai/unsloth/pull/23436) Fix two backend guards red on main: route matrix coverage for the assistant-template route, and a UTF-8 source read
- [#23422](https://github.com/unslothai/unsloth/pull/23422) Tests: scheduled run time limit test no longer fails on a loaded machine
- [#23439](https://github.com/unslothai/unsloth/pull/23439) Studio: last onboarding page leads into running a model, with quick links to explore
- [#23425](https://github.com/unslothai/unsloth/pull/23425) Studio: turn on Inkling down DMA and Qwen4 prompt down / up DMA CUDA pins by default
- [#23438](https://github.com/unslothai/unsloth/pull/23438) Studio Assistants: round template icons and one-line summaries in the template gallery
- [#22886](https://github.com/unslothai/unsloth/pull/22886) Studio: show why Computer use is unavailable in the browser instead of "Desktop app only"
- [#23429](https://github.com/unslothai/unsloth/pull/23429) GGUF: keep trainable-token vocab tables in packed merged exports
- [#23426](https://github.com/unslothai/unsloth/pull/23426) Studio: turn on the Qwen3.8 Q8_0 MTP verify CUDA pin by default
- [#23432](https://github.com/unslothai/unsloth/pull/23432) Studio: regroup the shortcuts page into Chat, Voice, Navigation, Browsers and Other
- [#23401](https://github.com/unslothai/unsloth/pull/23401) Studio: ship Leo as the only starter character
- [#23310](https://github.com/unslothai/unsloth/pull/23310) Studio: assistants answer from their own or preferred model
- [#23352](https://github.com/unslothai/unsloth/pull/23352) fix(studio): preserve image attachment order when importing Pi sessions
- [#23285](https://github.com/unslothai/unsloth/pull/23285) Studio: per-character model so a group chat can mix models
- [#23419](https://github.com/unslothai/unsloth/pull/23419) Studio: let --fit take one fewer prompt pass on the 6 GB Qwen4 IQ3 CPU-expert plan (UNSLOTH_QWEN4_IQ3_PASSES=0 keeps the planned ubatch)
- [#23423](https://github.com/unslothai/unsloth/pull/23423) Studio Assistants: trim comments that restate the code
- [#23418](https://github.com/unslothai/unsloth/pull/23418) Studio: two 1536-row prompt passes per batch for the 12 GB Qwen4 IQ3 MTP plan (UNSLOTH_QWEN4_PROMPT_GROUPS=0 keeps the default batch)
- [#23420](https://github.com/unslothai/unsloth/pull/23420) Ulysses DeepSeek-V3.2 indexer: score with einsum instead of a broadcast matmul that copies the keys per query row
- [#23417](https://github.com/unslothai/unsloth/pull/23417) Studio: resident KV window for spilled Qwen4 above 32K context (UNSLOTH_KV_RESIDENT=0 keeps the whole KV cache in VRAM)
- [#23421](https://github.com/unslothai/unsloth/pull/23421) Studio Assistants: trim tests to the ones that guard real behavior
- [#23256](https://github.com/unslothai/unsloth/pull/23256) Studio: Assistants, task helpers with templates, chat defaults and their own page
- [#23413](https://github.com/unslothai/unsloth/pull/23413) Studio: lend idle FLUX.3 Klein encoder layers so 1536 / 2048 renders split across 2xT4 (31-36% faster)
- [#17480](https://github.com/unslothai/unsloth/pull/17480) feat(studio): show measured transcription progress
- [#20372](https://github.com/unslothai/unsloth/pull/20372) Studio: restart LAN and Remote access, and pick up addresses that appear after start
- [#23412](https://github.com/unslothai/unsloth/pull/23412) Decode CUDA graphs: replay Qwen4 model.generate() decode (n-gram table in host RAM, no kept indexer cache)
- [#23414](https://github.com/unslothai/unsloth/pull/23414) Studio: fix the Z-Image-Turbo first-step dtype crash on Turing FP16 small hosts (memory-mapped dense route)
- [#23411](https://github.com/unslothai/unsloth/pull/23411) Studio gfx1151: Auto picks int8 for FLUX.3 Klein (cold start 92.4 to 85.4 s, 9% faster steady, 4 GiB less VRAM)
- [#23410](https://github.com/unslothai/unsloth/pull/23410) Fix two convention guards red on main: int8 dgrad constexpr comments and a UTF-8 source read
- [#23415](https://github.com/unslothai/unsloth/pull/23415) Studio: enable the measured Qwen4 Vulkan pins on a single R9700
- [#23408](https://github.com/unslothai/unsloth/pull/23408) CPU: keep the moving DPO / KTO reference across stock Trainer resume
- [#23398](https://github.com/unslothai/unsloth/pull/23398) Studio: keep the Z-Image-Turbo int8 DiT resident on 16 GB discrete RDNA cards
- [#23403](https://github.com/unslothai/unsloth/pull/23403) Studio gfx1151: build the RDNA int8 probe kernels in parallel so explicit int8 loads start 9-16 s sooner
- [#23409](https://github.com/unslothai/unsloth/pull/23409) int8 LoRA: run the fused LoRA epilogues on AMD RDNA4 (gfx12)
- [#23404](https://github.com/unslothai/unsloth/pull/23404) Studio: pin the FLUX.2 klein groups that actually stream on RX 9060 XT so new prompts encode without pageable staging
- [#23407](https://github.com/unslothai/unsloth/pull/23407) Resume optimizer state across torchao, bitsandbytes and Unsloth AdamW4bit backends, one CPU and TP
- [#23400](https://github.com/unslothai/unsloth/pull/23400) Native FSDP2: resume sharded optimizer_dcp/ into bitsandbytes / torchao low-bit optimizers
- [#23406](https://github.com/unslothai/unsloth/pull/23406) Studio: keep MiniMax-H3 Ref2VA reference pictures on the source frames for auto-trimmed WebM and Matroska clips
- [#23206](https://github.com/unslothai/unsloth/pull/23206) fix(studio): import Pi shell executions
- [#23402](https://github.com/unslothai/unsloth/pull/23402) Studio: enable the early flash attention mask placement pin for Gemma-4 Q8 MTP single-GPU CUDA launches
- [#23397](https://github.com/unslothai/unsloth/pull/23397) int8 LoRA: compute the LoRA input gradient inside the int8 dgrad epilogue
- [#23395](https://github.com/unslothai/unsloth/pull/23395) KTO: snapshot the in-memory policy into the default reference, like DPO
- [#23396](https://github.com/unslothai/unsloth/pull/23396) GGUF int8 LoRA: compile mixed-type blocks (Q4_K_M) once, not once per packed row width
- [#23390](https://github.com/unslothai/unsloth/pull/23390) Native FSDP2: resume optimizer state across the AdamW4bit embedding_bits=32 group split
- [#23394](https://github.com/unslothai/unsloth/pull/23394) Native TP / FSDP2: save the moving sync_ref_model reference in resumable checkpoints
- [#23391](https://github.com/unslothai/unsloth/pull/23391) Studio: pair distinct FLUX.3 Klein prompts with the same text window on two cards
- [#23392](https://github.com/unslothai/unsloth/pull/23392) Decode CUDA graphs: replay Qwen4 MoE GRPO rollouts without vLLM
- [#23367](https://github.com/unslothai/unsloth/pull/23367) Studio: scale int8 weights first for fp16 local single-file text encoders
- [#23393](https://github.com/unslothai/unsloth/pull/23393) Studio: enable the Gemma MoE cache down-bank overlap pin on single-GPU CUDA launches
- [#23389](https://github.com/unslothai/unsloth/pull/23389) Resume torch AdamW / AdamW4bit from TP and portable checkpoints with an FP32 embedding group
- [#23379](https://github.com/unslothai/unsloth/pull/23379) Studio: build the Z-Image BF16 cast cache instead of refusing the load on small-RAM ROCm hosts
- [#23326](https://github.com/unslothai/unsloth/pull/23326) Own 8-bit AdamW: fold the grad-clip multiply into the multi-tensor step
- [#23381](https://github.com/unslothai/unsloth/pull/23381) Resume packed AdamW4bit optimizer state with bitsandbytes 8-bit or torch AdamW across embedding groups
- [#23366](https://github.com/unslothai/unsloth/pull/23366) Studio: race INT8 attention for MiniMax-H3-Image 2048x2048 on Linux gfx1151
- [#23387](https://github.com/unslothai/unsloth/pull/23387) Studio: use the Inkling loop-experts-first fit instead of the expert cache on slow-link 16 GB cards
- [#23373](https://github.com/unslothai/unsloth/pull/23373) Native FSDP2: decode packed AdamW4bit optimizer_dcp moments when resuming into torch AdamW
- [#23382](https://github.com/unslothai/unsloth/pull/23382) int8 LoRA: compute the LoRA term inside the int8 forward GEMM epilogue
- [#23383](https://github.com/unslothai/unsloth/pull/23383) Studio: enable the CUDA Gemma Q8 split-D reserve and MoE down-bank overlap pins on single-GPU launches
- [#23371](https://github.com/unslothai/unsloth/pull/23371) Studio: release the Wan VAE causal cache when a decode fails with a non-OOM error
- [#23325](https://github.com/unslothai/unsloth/pull/23325) Expert parallel CPU: resume and save float32 LoRA of lora_dtype = bfloat16 runs exactly
- [#23375](https://github.com/unslothai/unsloth/pull/23375) Studio tests: supply the gemma MTP drop flag to the spec-mode restore harness, and fail on any unsupplied local
- [#23363](https://github.com/unslothai/unsloth/pull/23363) Studio: size the VAE decode release from usable allocator cache so queued decodes stop running out of memory
- [#23372](https://github.com/unslothai/unsloth/pull/23372) CPU pipeline parallel: upcast bf16 LoRA requests before resume restores float32 checkpoints
- [#23376](https://github.com/unslothai/unsloth/pull/23376) Studio: keep the LTX-2.5 first-frame constraint off the audio sampler
- [#23378](https://github.com/unslothai/unsloth/pull/23378) Studio: draft ubatch 128 for spilled dense Qwen3.8 embedded MTP
- [#23377](https://github.com/unslothai/unsloth/pull/23377) Muon FSDP2 owner test: compare 1-D AdamW params against torch AdamW on the same shard
- [#23353](https://github.com/unslothai/unsloth/pull/23353) Native FSDP2: align param groups when resuming a torch AdamW optimizer.pt into torchao AdamW4bit / AdamW8bit
- [#23369](https://github.com/unslothai/unsloth/pull/23369) Tests: give the compiled sync_ref_model gloo case its own 900 s timeout
- [#23364](https://github.com/unslothai/unsloth/pull/23364) Native FSDP2: resume sharded optimizer_dcp/ checkpoints across an AdamW4bit embedding_bits change
- [#23370](https://github.com/unslothai/unsloth/pull/23370) Studio: 48-row op offload floor for the 6 GB Qwen4 weak-link CPU-expert split
- [#23362](https://github.com/unslothai/unsloth/pull/23362) Studio: stream instead of whole-module offload on ROCm when host RAM cannot pin the denoiser
- [#23349](https://github.com/unslothai/unsloth/pull/23349) Inkling 2: keep flex attention on transformers 5.27.1 with kernels installed
- [#23354](https://github.com/unslothai/unsloth/pull/23354) Trainer resume: convert Adam moments when switching between torch AdamW and torchao AdamW4bit / AdamW8bit
- [#22969](https://github.com/unslothai/unsloth/pull/22969) Studio: translate the chat screen, model picker and Run settings
- [#23365](https://github.com/unslothai/unsloth/pull/23365) Tensor parallel generate: gather LoRA shards in coalesced buckets
- [#23357](https://github.com/unslothai/unsloth/pull/23357) EP / PP resume: convert AdamW state between bitsandbytes and torch on a backend switch
- [#23356](https://github.com/unslothai/unsloth/pull/23356) Tensor parallel: resume AdamW4bit rank shards across an embedding_bits change
- [#23355](https://github.com/unslothai/unsloth/pull/23355) Native FSDP2: resume AdamW4bit across an embedding_bits change between 32 and 8 / 4
- [#23347](https://github.com/unslothai/unsloth/pull/23347) Studio: accept MiniMax-H3 native gapped reference soundtracks and custom audio shifts on the Video page
- [#23343](https://github.com/unslothai/unsloth/pull/23343) Studio: drop the gemma-4 MTP sidecar when it alone keeps the expert cache off
- [#23345](https://github.com/unslothai/unsloth/pull/23345) Treat max_steps = None as -1 (no limit) in Unsloth configs
- [#23329](https://github.com/unslothai/unsloth/pull/23329) AdamW4bit: apply embedding_bits to PEFT trainable token rows
- [#23346](https://github.com/unslothai/unsloth/pull/23346) Fix the settings shortcuts smoke after the redesign, a new rendezvous port, and a watchdog test race
- [#23149](https://github.com/unslothai/unsloth/pull/23149) MoE LoRA targets: a regex scoped to shared_expert no longer enables routed-expert LoRA
- [#23322](https://github.com/unslothai/unsloth/pull/23322) Trainer resume: convert AdamW state between bitsandbytes and torch on a backend switch
- [#23344](https://github.com/unslothai/unsloth/pull/23344) Studio: compute most expert cache misses on the CPU for a thin cache on an x8-class link
- [#22925](https://github.com/unslothai/unsloth/pull/22925) Studio: let Strata load a Qwen4 build cached in another Hugging Face cache
- [#23336](https://github.com/unslothai/unsloth/pull/23336) Studio H3-Image on T4 / RTX 20: store the INT8 projection output straight from the INT32 accumulator
- [#22839](https://github.com/unslothai/unsloth/pull/22839) Fall back to PyAV when Windows blocks TorchAudio
- [#23273](https://github.com/unslothai/unsloth/pull/23273) Skip the eager torchaudio import on import unsloth when the build matches torch
- [#23332](https://github.com/unslothai/unsloth/pull/23332) Studio tests: give the response_format refusal test a managed engine, as the orchestrator always does
- [#22519](https://github.com/unslothai/unsloth/pull/22519) Studio: translate the scheduled task strings
- [#23317](https://github.com/unslothai/unsloth/pull/23317) Tensor parallel: read the function a compiled forward delegates to
- [#23313](https://github.com/unslothai/unsloth/pull/23313) Tensor / pipeline parallel Trainer: support load_best_model_at_end
- [#23312](https://github.com/unslothai/unsloth/pull/23312) Studio LTX-2.5: release each owned Gemma host buffer as its pinned chunk replaces it
- [#22967](https://github.com/unslothai/unsloth/pull/22967) Keep uncached XLSX formulas in Studio RAG text
- [#23338](https://github.com/unslothai/unsloth/pull/23338) Let checkpoint recompute stop signals pass through the CPU fused RMSNorm
- [#23333](https://github.com/unslothai/unsloth/pull/23333) 8-bit / 32-bit AdamW on ROCm: key cached launchers on HIP's 2 GiB storage specialization
- [#23324](https://github.com/unslothai/unsloth/pull/23324) Expert parallel resume: load AdamW4bit rank state across an embedding_bits change between 32 and 4 / 8
- [#23314](https://github.com/unslothai/unsloth/pull/23314) embedding_learning_rate: apply it to trainable_token_indices rows (GPU and CPU)
- [#22831](https://github.com/unslothai/unsloth/pull/22831) Studio: size Qwen3-TTS 0.6B from its own memory line so it loads on 8 GB cards
- [#23297](https://github.com/unslothai/unsloth/pull/23297) Fix two lint regressions on main (rendezvous port, UTF-8 result files) and a timer race in the web reads cancel test
- [#23307](https://github.com/unslothai/unsloth/pull/23307) Studio tests: skip the GGUF slab pin test without diffusers, keep huggingface_hub telemetry out of the image hub recorder
- [#22901](https://github.com/unslothai/unsloth/pull/22901) Studio: Enhance prompt now rewrites pasted text too
- [#17208](https://github.com/unslothai/unsloth/pull/17208) Studio: generate images in Data Recipes with an AI image block
- [#23323](https://github.com/unslothai/unsloth/pull/23323) bitsandbytes local-shard restart: resolve per-module overrides before importing state
- [#23328](https://github.com/unslothai/unsloth/pull/23328) CPU: accept muon / muon_8bit / adamw_4bit_unsloth in stock TRL DPO, KTO, ORPO, CPO, GRPO and RLOO configs
- [#22879](https://github.com/unslothai/unsloth/pull/22879) Studio: keep recalled passages in place so chats reuse the prompt cache
- [#22314](https://github.com/unslothai/unsloth/pull/22314) Studio: scheduled tasks get custom repeats, time zones and end dates, and can use Code, Skills and Computer use
- [#23268](https://github.com/unslothai/unsloth/pull/23268) Studio LTX-2.5: keep compact Gemma rows of a repeated batch in the host prompt cache
- [#23028](https://github.com/unslothai/unsloth/pull/23028) Studio: leave MathML annotations and media fallback out of knowledge base text
- [#23311](https://github.com/unslothai/unsloth/pull/23311) CPU TP / FSDP2: upcast bfloat16 LoRA for non-stochastic optimizers before sharding
- [#23315](https://github.com/unslothai/unsloth/pull/23315) Pipeline parallel: refuse trainable token rows shared by tied embeddings
- [#23296](https://github.com/unslothai/unsloth/pull/23296) Studio: build the FLUX.3 Klein token-split replica at load so edit-first sessions split on two cards
- [#23308](https://github.com/unslothai/unsloth/pull/23308) Studio: deliver LTX-2.5 Gemma replies when /dev/shm is too small
- [#23295](https://github.com/unslothai/unsloth/pull/23295) Studio composer: MCP up front, Computer use under More, and Cmd+U to attach files
- [#23290](https://github.com/unslothai/unsloth/pull/23290) Native TP / FSDP2: let TRL sync_ref_model mix a dense reference with a sharded policy
- [#23294](https://github.com/unslothai/unsloth/pull/23294) Studio: redesign the keyboard shortcuts page
- [#23277](https://github.com/unslothai/unsloth/pull/23277) Studio FLUX.3 Klein: keep per-step blocks resident ahead of edit-only blocks on 8 GB cards
- [#22841](https://github.com/unslothai/unsloth/pull/22841) fix(studio): skip inline recall on replayed summaries when search_conversation is offered
- [#23293](https://github.com/unslothai/unsloth/pull/23293) Studio: retry a model call the provider dropped before any answer
- [#22983](https://github.com/unslothai/unsloth/pull/22983) GGUF export: write the Qwen4 n-gram table in its sharded layout so the merged GGUF converts
- [#22786](https://github.com/unslothai/unsloth/pull/22786) Studio: search large MCP catalogs on Strata and other managed engines
- [#22908](https://github.com/unslothai/unsloth/pull/22908) Studio: update MXC to 1.2.0 and add opt-in FFI execution
- [#23215](https://github.com/unslothai/unsloth/pull/23215) Studio: keep the GGUF update bar from sticking at 100% on the old copy
- [#23291](https://github.com/unslothai/unsloth/pull/23291) DPO: snapshot a native TP / FSDP2 policy into the default reference
- [#23289](https://github.com/unslothai/unsloth/pull/23289) Native FSDP2: keep every shard trainable after evaluate() / predict() before train()
- [#23172](https://github.com/unslothai/unsloth/pull/23172) Studio: pick a loaded TTS model's built-in speaker for read aloud
- [#23267](https://github.com/unslothai/unsloth/pull/23267) Studio: stop splicing web-search images under prose headings
- [#23165](https://github.com/unslothai/unsloth/pull/23165) Studio: give each healed tool call a fresh id on every client path
- [#23298](https://github.com/unslothai/unsloth/pull/23298) Accept context parallel options in the CPU backend's SFTConfig
- [#23286](https://github.com/unslothai/unsloth/pull/23286) CPU resume: load float32 LoRA checkpoints of lora_dtype = bfloat16 runs exactly
- [#22763](https://github.com/unslothai/unsloth/pull/22763) Unsloth Studio: API requests honor sampling flags from Extra Arguments instead of overriding them
- [#22801](https://github.com/unslothai/unsloth/pull/22801) Studio: MTP and parallel requests settings for Strata
- [#22867](https://github.com/unslothai/unsloth/pull/22867) Keep the chat reading tint below the Windows glass title bar
- [#23282](https://github.com/unslothai/unsloth/pull/23282) AdamW4bit resume: load across an embedding_bits change between 32 and 4 / 8
- [#23274](https://github.com/unslothai/unsloth/pull/23274) DPO / KTO: key the precomputed reference cache on sharded models
- [#22960](https://github.com/unslothai/unsloth/pull/22960) Studio: check the context window before starting Mistral Vibe
- [#23276](https://github.com/unslothai/unsloth/pull/23276) Tensor parallel: count shared input tokens and the total train batch once per data replica
- [#22900](https://github.com/unslothai/unsloth/pull/22900) Studio: say when an MCP server refuses the token
- [#22712](https://github.com/unslothai/unsloth/pull/22712) Studio: let cloud models read and edit saved memory
- [#22896](https://github.com/unslothai/unsloth/pull/22896) Studio: offer to split a pasted MCP command line into arguments
- [#23272](https://github.com/unslothai/unsloth/pull/23272) Fix five lint failures merged onto main tonight (per-thread compile flag, ROCm check, rendezvous port, UTF-8 result files)
- [#23200](https://github.com/unslothai/unsloth/pull/23200) fix(studio): replay current Gemini CLI patches on import
- [#22959](https://github.com/unslothai/unsloth/pull/22959) Studio: give disk space back after chats are deleted
- [#22876](https://github.com/unslothai/unsloth/pull/22876) Studio: retry Deep research on the model loaded now
- [#22878](https://github.com/unslothai/unsloth/pull/22878) Studio: list downloaded audio.cpp speech-to-text models for dictation
- [#23257](https://github.com/unslothai/unsloth/pull/23257) Studio RDNA: INT8 attention for Qwen-Image-2.1 on RX 7900 XTX and RX 9060 XT
- [#23110](https://github.com/unslothai/unsloth/pull/23110) Fix missing server timing metrics in OpenAI-compatible streams
- [#23270](https://github.com/unslothai/unsloth/pull/23270) Studio Windows: pack background GGUF pins into slabs, keeping quant metadata
- [#23148](https://github.com/unslothai/unsloth/pull/23148) Studio: expose context length for Clef and LLM decision training
- [#22958](https://github.com/unslothai/unsloth/pull/22958) Studio: keep ruby readings out of extracted document text
- [#22877](https://github.com/unslothai/unsloth/pull/22877) Studio: keep photo-only and file-only turns in imported chats
- [#23271](https://github.com/unslothai/unsloth/pull/23271) Studio: give project AGENTS.md its own budget and make the cap configurable
- [#22887](https://github.com/unslothai/unsloth/pull/22887) Studio: offer Update instead of Partial for a GGUF downloaded before its drafter was published
- [#22875](https://github.com/unslothai/unsloth/pull/22875) Let unsloth chat and inference load repo:QUANT without Studio running
- [#23202](https://github.com/unslothai/unsloth/pull/23202) Preserve OpenDocument ruby base text in Studio RAG
- [#22962](https://github.com/unslothai/unsloth/pull/22962) Studio: show which accounts have not finished setup
- [#22898](https://github.com/unslothai/unsloth/pull/22898) Studio: table of contents links in model cards scroll to the section
- [#23265](https://github.com/unslothai/unsloth/pull/23265) GRPO / RLOO: resume after a completed epoch replays an earlier epoch's prompt order
- [#22897](https://github.com/unslothai/unsloth/pull/22897) Studio: imported ChatGPT and Claude chats keep their message times
- [#23163](https://github.com/unslothai/unsloth/pull/23163) Studio: preserve WebP attachments in chat PDF exports
- [#22874](https://github.com/unslothai/unsloth/pull/22874) Studio: fix multi-file uploads on Linux without a supported GPU
- [#23280](https://github.com/unslothai/unsloth/pull/23280) CPU tensor parallel: keep a float32 load of a bf16 checkpoint out of float16 autocast
- [#23283](https://github.com/unslothai/unsloth/pull/23283) Studio: split Muon Newton-Schulz across DDP ranks for full finetuning
- [#23196](https://github.com/unslothai/unsloth/pull/23196) Ollama Llama 3.1 template: drop stray <|eot_id|>, close tool call turns
- [#23281](https://github.com/unslothai/unsloth/pull/23281) Trainer resume: keep bfloat16 LoRA adapters (lora_dtype) as the same parameters
- [#23284](https://github.com/unslothai/unsloth/pull/23284) CPU backend: export add_new_tokens from unsloth
- [#23250](https://github.com/unslothai/unsloth/pull/23250) Studio: keep raw Metal / ROCm kernel launches out of tracing, fake tensors and torch modes, plus kernel correctness gaps (recheck follow-ups)
- [#23275](https://github.com/unslothai/unsloth/pull/23275) RL: restore eval mode after a scoring rollout so RLOO evaluation stays out of the training buffer

#### 🐛 New Issues
- [#23301](https://github.com/unslothai/unsloth/issues/23301) [Bug] Ejecting an image or video from Loaded Models can cancel a replacement model’s generation 💬6
- [#23350](https://github.com/unslothai/unsloth/issues/23350) [Bug] No GGUF quantizations found in this repository. `feature request` `bug` 💬3
- [#23405](https://github.com/unslothai/unsloth/issues/23405) [Bug] When using hermes with docker backend, the pastes directory is not mounted `feature request` `bug` 💬3
- [#23287](https://github.com/unslothai/unsloth/issues/23287) [Bug] Studio: CPU training stops with KeyError 'completion' on chat datasets 💬2
- [#23342](https://github.com/unslothai/unsloth/issues/23342) [Feature] Configurable model folder scan timeout in Unsloth Studio `feature request` 💬2
- [#23348](https://github.com/unslothai/unsloth/issues/23348) [Bug] Studio: Pi session import silently reverses multiple image attachments 💬2
- [#23318](https://github.com/unslothai/unsloth/issues/23318) [Bug] Non-stop backend updates `feature request` `bug` 💬2
- [#23441](https://github.com/unslothai/unsloth/issues/23441) [Bug] Computer Use is disabled on Hyprland Wayland despite the Hyprland portal being installed 💬1
- [#23474](https://github.com/unslothai/unsloth/issues/23474) [Bug] Unsloth not completing model download `feature request` `bug` 💬1
- [#23433](https://github.com/unslothai/unsloth/issues/23433) [Feature] Rounded Corners in Linux KDE Plasma `feature request`
- [#23320](https://github.com/unslothai/unsloth/issues/23320) [Bug] Studio mobile chat turns cancelled when tab backgrounds (legacy cancel-on-disconnect fallback)
- [#23388](https://github.com/unslothai/unsloth/issues/23388) [Bug] Every time I update anything my machine go slower and slower. PLZ HELP! `feature request` `bug`
- [#23368](https://github.com/unslothai/unsloth/issues/23368) [Feature Request][Studio/Desktop] Add a Tools dropdown in the chat composer to select individual tools per session
- [#23321](https://github.com/unslothai/unsloth/issues/23321) [Feature] Optional colour accents for Studio projects and folders
- [#23303](https://github.com/unslothai/unsloth/issues/23303) [Feature] let unsloth start harness with its unsloths default model setting + let it start with modellist / no specific model `feature request`

#### 🔒 Closed Issues
- [#23301](https://github.com/unslothai/unsloth/issues/23301) [Bug] Ejecting an image or video from Loaded Models can cancel a replacement model’s generation
- [#23164](https://github.com/unslothai/unsloth/issues/23164) [Bug] Studio: agent runs stop on the second tool call because call_0 repeats
- [#22957](https://github.com/unslothai/unsloth/issues/22957) [Bug] Studio: Japanese ruby readings are mixed into knowledge base passages
- [#23287](https://github.com/unslothai/unsloth/issues/23287) [Bug] Studio: CPU training stops with KeyError 'completion' on chat datasets
- [#20240](https://github.com/unslothai/unsloth/issues/20240) [Feature] Restart button for LAN/Remote access, and refresh addresses when a VPN connects after boot
- [#22956](https://github.com/unslothai/unsloth/issues/22956) [Feature] Allow configuring the context length in Decision Trainer
- [#23162](https://github.com/unslothai/unsloth/issues/23162) [Bug] Studio: WebP attachments are missing from chat PDF exports

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,250 · **Open issues:** 447 · **Last push:** 4h ago

On December 14, 2026, there were no new releases for AIBrix; however, a number of significant changes were merged, including the addition of a vLLM-GR OneRec serving example (#3859) and enhancements to the system’s performance with the reduction of gateway allocations and latency for large chat requests (#3870). Furthermore, new features such as Chutes production trace support for benchmarks/traces (#3852) and exporting telemetry labels for the aibrix_gateway_ready_replicas gauge (#3824) were introduced. Notably, a concerning issue has emerged, where the gateway overreports prefix cache hits for vLLM PD requests (#3873), which may impact system reliability.

#### ✅ Merged PRs
- [#3859](https://github.com/vllm-project/aibrix/pull/3859) [Docs] Add a vLLM-GR OneRec serving example
- [#3870](https://github.com/vllm-project/aibrix/pull/3870) [Bug] Reduce gateway allocations and latency for large chat requests
- [#3852](https://github.com/vllm-project/aibrix/pull/3852) [Feat] Add Chutes production trace support to benchmarks/traces
- [#3824](https://github.com/vllm-project/aibrix/pull/3824) [Feat] Export scrape-time aibrix_gateway_ready_replicas gauge and pod telemetry labels
- [#3854](https://github.com/vllm-project/aibrix/pull/3854) refactor(modelwarmup): pass effective warmup policies into job builders

#### 🐛 New Issues
- [#3873](https://github.com/vllm-project/aibrix/issues/3873) [Bug] Gateway overreports prefix cache hits for vLLM PD requests `kind/bug` `area/gateway` 💬5
- [#3867](https://github.com/vllm-project/aibrix/issues/3867) [Bug] Batch: K8sJobRuntime starts a second Job after a metadata service restart `kind/bug` `area/batch` 💬2
- [#3866](https://github.com/vllm-project/aibrix/issues/3866) [RFC]: Stop KV event sync index cleanup from stalling prefix-cache routing `area/gateway` `kind/feature` `area/kv-cache` 💬2
- [#3862](https://github.com/vllm-project/aibrix/issues/3862) [Feature]: Session affinity: configurable session-key sources, including prompt_cache_key `area/gateway` `kind/feature` 💬2
- [#3861](https://github.com/vllm-project/aibrix/issues/3861) [Feature]: KV event sync: tokenize /v1/responses requests through the chat template `area/gateway` `kind/feature` 💬2
- [#3860](https://github.com/vllm-project/aibrix/issues/3860) [Feature]: KV-sync prefix scoring: configurable CPU and storage tier weights `area/gateway` `kind/feature` 💬2
- [#3865](https://github.com/vllm-project/aibrix/issues/3865) [RFC]: Evaluating autoscaling for LLM inference workloads `triage/needs-information` `kind/feature` `area/orchestration` 💬2
- [#3858](https://github.com/vllm-project/aibrix/issues/3858) Add a vLLM-GR integration example for OneRec HTTP serving `help wanted` `triage/accepted` `kind/feature` `area/website` 💬1
- [#3868](https://github.com/vllm-project/aibrix/issues/3868) [Docs] KV event sync: the guide's gateway settings and the script's vLLM settings deliver no event `kind/bug` `area/gateway` `area/testing` `area/website` 💬1

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,707 · **Open issues:** 755 · **Last push:** <1h ago

On December 14, 2026, Semantic Router did not release any new versions, but several important features and fixes were merged, including the enhancement of remote connector capabilities with call capping per credential and jitter breaker probes (PR #8839), and improvements to the routing replay system that now displays session conversations and role-specific requests (PR #8915). Additionally, fixes addressed significant issues such as the Dashboards’ top-bar status dot bug preventing idle pages from freeing resources (PR #8860) and a critical bug in the Responses API that ensures continued attempts to connect to Redis after a failed start (PR #8835). One particularly notable new issue reported was the Router Replay incorrectly indicating that answers are "disabled or unavailable" during the startup process (#8848), highlighting an area for improvement as the integration of performance and reliability continues. Overall, the day was primarily focused on iterative enhancements and bug fixing.

#### ✅ Merged PRs
- [#8839](https://github.com/vllm-project/semantic-router/pull/8839) [Feature] Remote connector: cap calls in flight per credential, and jitter breaker probes
- [#8915](https://github.com/vllm-project/semantic-router/pull/8915) [Feature] Requests: the routing replay's strip shows each session's conversations and each request's role
- [#8911](https://github.com/vllm-project/semantic-router/pull/8911) [Feature] Memory: say once why a turn is unscored, drop the empty anatomy column, and fold a turn's Replay records into an expander
- [#8867](https://github.com/vllm-project/semantic-router/pull/8867) [Test] Dashboard e2e: give the mock admin the Playground's permissions, and run the shell navigation spec in CI
- [#8860](https://github.com/vllm-project/semantic-router/pull/8860) [Bug] Dashboard: stop the top-bar status dot from keeping an idle page busy
- [#8835](https://github.com/vllm-project/semantic-router/pull/8835) [Bug] Responses API: keep dialing Redis after a failed start, and hold /ready until the store connects

#### 🐛 New Issues
- [#8848](https://github.com/vllm-project/semantic-router/issues/8848) [Bug] Router Replay reads answer 404 "disabled or unavailable" while the Router is still starting `bug` `accepted` `wg/agentic-context` 💬3
- [#8810](https://github.com/vllm-project/semantic-router/issues/8810) [Feature] Add ERNIE 5.5 Flash Preview to the Model Catalog `enhancement` `accepted` `ready-for-dev` `wg/evaluation-quality` 💬3
- [#8874](https://github.com/vllm-project/semantic-router/issues/8874) [Bug] Response cache stats omit exact hits from hit_count and hit_ratio `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#8875](https://github.com/vllm-project/semantic-router/issues/8875) [Bug] DSL formatter drops TEST blocks declared inside a RECIPE `accepted` `in-progress` `wg/mom-routing` 💬3
- [#8889](https://github.com/vllm-project/semantic-router/issues/8889) [Bug] Confidence calibration artifact points at the removed algorithm.confidence.threshold path `accepted` `wg/mom-routing` 💬2
- [#8796](https://github.com/vllm-project/semantic-router/issues/8796) [Bug] Vector store file listing returns 200 for a nonexistent store `bug` `accepted` `wg/data-plane-networking` 💬2
- [#8832](https://github.com/vllm-project/semantic-router/issues/8832) [Bug] Review rotation lists Leads GitHub cannot request, doubling the next Lead's share `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#8803](https://github.com/vllm-project/semantic-router/issues/8803) [Feature] Add MiniMax-M4 to the Model Catalog `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8804](https://github.com/vllm-project/semantic-router/issues/8804) [Feature] Add GLM-5.4 to the Model Catalog `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8799](https://github.com/vllm-project/semantic-router/issues/8799) [Bug] Playground marks partial streamed answers as complete when the stream ends early `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#8824](https://github.com/vllm-project/semantic-router/issues/8824) [Bug] Valkey cache startup treats index permission errors as a missing index `accepted` `wg/agentic-context` 💬2
- [#8807](https://github.com/vllm-project/semantic-router/issues/8807) [Feature] Add Step 5 to the Model Catalog `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8808](https://github.com/vllm-project/semantic-router/issues/8808) [Feature] Add Ling 3.2 Flash to the Model Catalog `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8806](https://github.com/vllm-project/semantic-router/issues/8806) [Feature] Add Muse Ember 1.1 to the Model Catalog `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#8838](https://github.com/vllm-project/semantic-router/issues/8838) [Feature] Remote connector: cap calls in flight per credential, and jitter breaker probes `enhancement` `accepted` `wg/agentic-context` 💬1
- [#8920](https://github.com/vllm-project/semantic-router/issues/8920) [Feature] Expand multimodal Omni catalog beyond Qwen `needs-acceptance` `wg/evaluation-quality` `owner/maintainers` 💬1
- [#8859](https://github.com/vllm-project/semantic-router/issues/8859) [Bug] Dashboard: the top-bar status dot keeps an idle page's main thread busy `bug` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8834](https://github.com/vllm-project/semantic-router/issues/8834) [Bug] Responses API: a Router whose Redis store misses its 1 s startup ping serves 503 until restarted `bug` `accepted` `wg/agentic-context` 💬1
- [#8827](https://github.com/vllm-project/semantic-router/issues/8827) [Bug] A Responses answer whose store write failed still goes out as a completed 200 `bug` `accepted` `wg/agentic-context` 💬1
- [#8896](https://github.com/vllm-project/semantic-router/issues/8896) [Docs] Show how to give a d3 choice question an insufficient-evidence option, and what it costs `accepted` `in-progress` `wg/router-models-inference-runtime` `documentation` 💬1
- [#8830](https://github.com/vllm-project/semantic-router/issues/8830) [Feature] Cut padded native forwards at length-class boundaries so Decision 2.0 (Kai-0.6B) throughput keeps rising under concurrency `enhancement` `accepted` `wg/router-models-inference-runtime` 💬1
- [#8863](https://github.com/vllm-project/semantic-router/issues/8863) [Bug] A newer push to main cancels the Main run in progress, so a stream of merges publishes no image for hours `bug` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8843](https://github.com/vllm-project/semantic-router/issues/8843) [Bug] Routing-memory reads time out on a large Replay: scan in the background, default to the last 24 h `bug` `accepted` `wg/agentic-context` 💬1
- [#8782](https://github.com/vllm-project/semantic-router/issues/8782) [Bug] CLI storage vector-stores silently lists only the first 20 stores `bug` `accepted` `wg/developer-experience-ecosystem` 💬1
- [#8923](https://github.com/vllm-project/semantic-router/issues/8923) [Bug] Paging back from page three of vector stores returns page one `needs-acceptance` `wg/agentic-context`

#### 🔒 Closed Issues
- [#8290](https://github.com/vllm-project/semantic-router/issues/8290) [Bug] Helm: a router upgrade can deadlock with the default ReadWriteOnce models PVC (no configurable Deployment strategy)
- [#8404](https://github.com/vllm-project/semantic-router/issues/8404) [Bug] Cross-replica guard verdict test fails intermittently in CI
- [#8557](https://github.com/vllm-project/semantic-router/issues/8557) [Feature] Calibrate margin and hybrid escalate confidence in tools/calibration/tuning
- [#8306](https://github.com/vllm-project/semantic-router/issues/8306) [Bug] Gemini parallel tool-call streams fail with stream_tool_identity_mismatch
- [#5064](https://github.com/vllm-project/semantic-router/issues/5064) [Feature] Integrate ORACLE asynchronous task verification into Router Learning as an `outcome_verifier` plugin
- [#8309](https://github.com/vllm-project/semantic-router/issues/8309) [Bug] Router tracing ignores the caller's sampling decision and accepts unknown sampler and exporter settings
- [#8308](https://github.com/vllm-project/semantic-router/issues/8308) [Bug] windowed_metrics update_interval of 0s crashes the Router, and invalid time windows are dropped silently
- [#8768](https://github.com/vllm-project/semantic-router/issues/8768) [Bug] Fused classification accepts duplicate result indices within one call
- [#8414](https://github.com/vllm-project/semantic-router/issues/8414) [Bug] Appending /embeddings turns an encoded slash into a path separator
- [#8412](https://github.com/vllm-project/semantic-router/issues/8412) [Bug] SplitEndpoint loses escaped slashes in deployment URLs
- [#8796](https://github.com/vllm-project/semantic-router/issues/8796) [Bug] Vector store file listing returns 200 for a nonexistent store
- [#7858](https://github.com/vllm-project/semantic-router/issues/7858) [Bug] Chat replies from DeepSeek, Mistral and vLLM fail with invalid_chat_finish_reason
- [#8832](https://github.com/vllm-project/semantic-router/issues/8832) [Bug] Review rotation lists Leads GitHub cannot request, doubling the next Lead's share
- [#8392](https://github.com/vllm-project/semantic-router/issues/8392) [Bug] Model runtime: state-once Decision 3.0 omits input_coverage complete on require_full_input answers in requests with assets or a Box question
- [#8799](https://github.com/vllm-project/semantic-router/issues/8799) [Bug] Playground marks partial streamed answers as complete when the stream ends early
- [#8669](https://github.com/vllm-project/semantic-router/issues/8669) [Bug] Request graph vote returns the wrong answer when the first answer catches up in a tie
- [#8393](https://github.com/vllm-project/semantic-router/issues/8393) [Bug] Model runtime: private-use characters U+E000–E002 in structured question text are parsed as image markers on state-once Decision 3.0
- [#8838](https://github.com/vllm-project/semantic-router/issues/8838) [Feature] Remote connector: cap calls in flight per credential, and jitter breaker probes
- [#8859](https://github.com/vllm-project/semantic-router/issues/8859) [Bug] Dashboard: the top-bar status dot keeps an idle page's main thread busy
- [#8834](https://github.com/vllm-project/semantic-router/issues/8834) [Bug] Responses API: a Router whose Redis store misses its 1 s startup ping serves 503 until restarted
- [#8827](https://github.com/vllm-project/semantic-router/issues/8827) [Bug] A Responses answer whose store write failed still goes out as a completed 200
- [#8741](https://github.com/vllm-project/semantic-router/issues/8741) [Bug] KServe deployment preview applies and patches Services with --dry-run
- [#6082](https://github.com/vllm-project/semantic-router/issues/6082) [Feature] vSR for Codex: measure the integration designs, then build a Codex plugin
- [#8863](https://github.com/vllm-project/semantic-router/issues/8863) [Bug] A newer push to main cancels the Main run in progress, so a stream of merges publishes no image for hours
- [#8843](https://github.com/vllm-project/semantic-router/issues/8843) [Bug] Routing-memory reads time out on a large Replay: scan in the background, default to the last 24 h
- [#8750](https://github.com/vllm-project/semantic-router/issues/8750) [Bug] CLI setup-wait test can race the config unlock
- [#8782](https://github.com/vllm-project/semantic-router/issues/8782) [Bug] CLI storage vector-stores silently lists only the first 20 stores

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*