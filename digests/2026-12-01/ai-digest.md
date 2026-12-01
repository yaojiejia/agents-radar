# 📡 AI Ecosystem Digest — 2026-12-01

> Generated 2026-12-01 11:32 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 157,707 | 12 | 27 | 1 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 136,968 | 18 | 0 | 50 | 5 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,483 | 0 | 0 | 0 | 2 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,490 | 4 | 8 | 0 | 1 |
| [OpenCode](https://github.com/anomalyco/opencode) | 230,382 | 27 | 11 | 11 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,062 | 32 | 14 | 8 | 1 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,495 | 128 | 154 | 172 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 267,413 | 6 | 19 | 4 | 2 |
| [vLLM](https://github.com/vllm-project/vllm) | 97,953 | 39 | 16 | 33 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,252 | 24 | 27 | 19 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 136,876 | 12 | 30 | 35 | 8 |
| [Ollama](https://github.com/ollama/ollama) | 188,709 | 7 | 3 | 2 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,245 | 21 | 17 | 71 | 0 |
| [Unsloth](https://github.com/unslothai/unsloth) | 80,585 | 16 | 9 | 18 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,220 | 12 | 7 | 4 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,599 | 24 | 24 | 4 | 0 |

---

## ✨ Highlights

- **OpenAI Codex** released multiple versions: [rust-v0.174.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.14), [rust-v0.174.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.13), [rust-v0.174.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.12), [rust-v0.174.0-alpha.11](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.11), and [rust-v0.174.0-alpha.10](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.10).  
- **Gemini CLI** released [v0.73.0-nightly.20261201.g60f8082b1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261201.g60f8082b1).  
- **OpenClaw** merged PR [#209953](https://github.com/openclaw/openclaw/pull/209953) to improve CI by collecting main tooling timing measurements.  
- **OpenAI Codex** reported new issue [#64838](https://github.com/openai/codex/issues/64838) about desktop conversation failures, attracting 49 comments.  
- **Qwen Code** documented a significant CI failure in new issue [#18781](https://github.com/QwenLM/qwen-code/issues/18781) that generated 13 comments regarding Session Recovery tests.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 157,707 · **Open issues:** 15,967 · **Last push:** 4h ago

On December 1, 2026, Claude Code released version v2.1.333, which notably introduced support for REVIEW.md in local code reviews and the capability for users to stop individual running agents within workflows while allowing others to continue. The release also included a new error message indicating a spend limit has been reached and enhancements to the PowerShell parser. Among the merged pull requests, the most significant was PR #112684, which enables commenting on issues marked stale during sweeps. Additionally, several new issues were opened, with #113268 highlighting a critical bug causing excessive file creation that can delay Windows logon times significantly.

#### 🚀 New Releases
- [v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333) v2.1.333

#### ✅ Merged PRs
- [#112684](https://github.com/anthropics/claude-code/pull/112684) Comment on issues when the sweep marks them stale

#### 🐛 New Issues
- [#113276](https://github.com/anthropics/claude-code/issues/113276) [portuguese] `enhancement` 💬1
- [#113278](https://github.com/anthropics/claude-code/issues/113278) [FEATURE] Desktop: number image attachments in the composer (and expose pending attachments to plugins) `enhancement` `platform:windows` `area:plugins` `area:desktop`
- [#113277](https://github.com/anthropics/claude-code/issues/113277) Eating through usage while running background tasks and waiting for repsonse `bug` `area:cost` `needs-info`
- [#113271](https://github.com/anthropics/claude-code/issues/113271) [FEATURE] Expose API retry progress to hooks and plugins (status, attempt, max attempts) `enhancement` `area:hooks`
- [#113275](https://github.com/anthropics/claude-code/issues/113275) I can only comment on one repository PR of the project, the other repository sh… `bug` `needs-info`
- [#113274](https://github.com/anthropics/claude-code/issues/113274) Mod API: give the main loop the `lastRequest` that `$.agent.list()` gives subagents, and a compaction count `enhancement` `area:plugins`
- [#113273](https://github.com/anthropics/claude-code/issues/113273) [FEATURE] Easy to miss click on sub-agent stop button instead of side panel close button `enhancement` `area:agents` `area:desktop`
- [#113266](https://github.com/anthropics/claude-code/issues/113266) [GitHub integration] `bug` `github-integration`
- [#113272](https://github.com/anthropics/claude-code/issues/113272) [FEATURE] Pre-flight Authorisation and Prompt Preservation for Self-Hosted Environments `enhancement` `area:permissions` `area:self-hosted-environments`
- [#113270](https://github.com/anthropics/claude-code/issues/113270) [GitHub integration] `bug` `platform:android` `github-integration`
- [#113269](https://github.com/anthropics/claude-code/issues/113269) Feedback on the new Projects (coordinator + threads) experience, first day of u… `enhancement` `area:desktop`
- [#113268](https://github.com/anthropics/claude-code/issues/113268) [BUG] Windows: uncleaned %TEMP%\claude scratchpad (3.9M files / 625 GB in 2 days) makes Windows logon hang ~20 min at "Welcome" `bug` `has repro` `platform:windows` `area:core`

#### 🔒 Closed Issues
- [#102714](https://github.com/anthropics/claude-code/issues/102714) [Desktop/Windows+WSL] Parallel MCP launches wedge the WSL service
- [#104644](https://github.com/anthropics/claude-code/issues/104644) Desktop diff view: "Separate test, build and generated files" ignores linguist-generated in .gitattributes
- [#104463](https://github.com/anthropics/claude-code/issues/104463) Session became unresponsive (no output for many messages), then response stopped by safety classifier
- [#99338](https://github.com/anthropics/claude-code/issues/99338) [FEATURE] Desktop Code tab: let AskUserQuestion cards open collapsed
- [#104324](https://github.com/anthropics/claude-code/issues/104324) Session-start approval card and context window panel are covered by the prompt bar (Code tab, desktop app)
- [#103039](https://github.com/anthropics/claude-code/issues/103039) Desktop Code session ran on Sonnet 5 against my Opus 5.5 max default and produced a costly plan
- [#104801](https://github.com/anthropics/claude-code/issues/104801) [DOCS] Desktop docs contradict the v3.1623.0 release notes on disableDesktopLocalSessions ("true") and MaxSessions 1
- [#104703](https://github.com/anthropics/claude-code/issues/104703) Desktop (Code tab): let me archive a routine from the Scheduled sidebar until its next run
- [#99173](https://github.com/anthropics/claude-code/issues/99173) [BUG] Scheduled-task session is paused by CliGovernor right as a background task's completion notification arrives; the wake-up is lost and the run stalls
- [#104640](https://github.com/anthropics/claude-code/issues/104640) [BUG] Desktop Code tab: chat looks finished while Claude is still working in the background
- [#104589](https://github.com/anthropics/claude-code/issues/104589) [FEATURE] Desktop app: syntax highlighting themes for the file pane (e.g. Xcode Default)
- [#104482](https://github.com/anthropics/claude-code/issues/104482) Desktop app: prose before a show_widget call is replaced by a summary, so figures cannot be placed mid-answer
- [#104457](https://github.com/anthropics/claude-code/issues/104457) Installing a directory plugin from the desktop app has no working path (no Add button, install card doesn't appear, CLI not on PATH)
- [#104426](https://github.com/anthropics/claude-code/issues/104426) [FEATURE] Desktop Code tab: show the Allow/Deny approval card below the task list, at the bottom of the conversation
- [#104407](https://github.com/anthropics/claude-code/issues/104407) [BUG] Desktop: two cloud start_session calls in one assistant message are both refused, even with the conversation on screen
- [#103153](https://github.com/anthropics/claude-code/issues/103153) [BUG] Desktop: in "group by folder" view, "Save as environment" doesn't detect an existing environment and creates duplicates
- [#104327](https://github.com/anthropics/claude-code/issues/104327) [BUG][DESKTOP] Linux (Xfce): window cannot be restored from taskbar after minimizing – only "Unminimize" from context menu works
- [#104307](https://github.com/anthropics/claude-code/issues/104307) [Desktop] Advisor calls show no "Advising" indicator or advisor model name (Windows)
- [#94204](https://github.com/anthropics/claude-code/issues/94204) [FEATURE] @ file mention doesn't suggest files nested more than 3 folders deep (Desktop app)
- [#104299](https://github.com/anthropics/claude-code/issues/104299) Feature: Allow independent sort orders for Projects (by name) and Sessions (by last updated)
- [#104284](https://github.com/anthropics/claude-code/issues/104284) [FEATURE] Show the session name in the tab title, session list, notifications, and permission prompts
- [#104273](https://github.com/anthropics/claude-code/issues/104273) [FEATURE] Plugin API: raise ui.render for the desktop's thinking rows so mods can restyle them
- [#104261](https://github.com/anthropics/claude-code/issues/104261) [FEATURE] Let Claude end a turn with a full reply and then continue on its own
- [#99774](https://github.com/anthropics/claude-code/issues/99774) [FEATURE] Desktop: more copy/export actions in the sidebar session menu (branch, path, Markdown transcript)
- [#104175](https://github.com/anthropics/claude-code/issues/104175) [FEATURE] Disable code-block copy button until the block finishes streaming
- [#104043](https://github.com/anthropics/claude-code/issues/104043) File pane shows a markdown file only up to byte ~43,493 (file is 44,458 bytes)
- [#113266](https://github.com/anthropics/claude-code/issues/113266) [GitHub integration]

### OpenAI Codex (`openai/codex`)

**Stars:** 136,968 · **Open issues:** 29,121 · **Last push:** 1h ago

On December 1, 2026, OpenAI Codex released five new alpha versions: rust-v0.174.0-alpha.10 through rust-v0.174.0-alpha.14, each presumably incorporating incremental updates. Significant merged requests included #64960 to handle stop commands after multiple approval declines and #64939, which exposed TypeScript signatures in Code Mode's `ALL_TOOLS`, enhancing developer usability. Additionally, #64838 reported a critical issue with the Codex desktop failing to create or resume conversations due to an elastic token budget mismatch, which has garnered attention and is impacting user experience. Overall, the day involved routine maintenance with some noteworthy developments in both code and reported issues.

#### 🚀 New Releases
- [rust-v0.174.0-alpha.14](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.14) 0.174.0-alpha.14
- [rust-v0.174.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.13) 0.174.0-alpha.13
- [rust-v0.174.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.12) 0.174.0-alpha.12
- [rust-v0.174.0-alpha.11](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.11) 0.174.0-alpha.11
- [rust-v0.174.0-alpha.10](https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.10) 0.174.0-alpha.10

#### ✅ Merged PRs
- [#64960](https://github.com/openai/codex/pull/64960) Handle Stop after multiple command approval declines
- [#64942](https://github.com/openai/codex/pull/64942) Bind JWT bearer grants to HTTPS proxy hooks
- [#64939](https://github.com/openai/codex/pull/64939) Expose TypeScript signatures in Code Mode's `ALL_TOOLS`
- [#64935](https://github.com/openai/codex/pull/64935) Add critical-path snapshots for turn milestones
- [#64932](https://github.com/openai/codex/pull/64932) Recover Cloud sessions with paginated TUI history
- [#64930](https://github.com/openai/codex/pull/64930) Discover local and cloud tasks together in the agents overview
- [#64923](https://github.com/openai/codex/pull/64923) Record why Responses WebSockets fall back to HTTP
- [#64920](https://github.com/openai/codex/pull/64920) Add a crate for one-shot turn milestone watches
- [#64917](https://github.com/openai/codex/pull/64917) Trace capability discovery and cloud catalog refresh
- [#64915](https://github.com/openai/codex/pull/64915) Stabilize span assertions in spawn publication tests
- [#64899](https://github.com/openai/codex/pull/64899) Use the current MCP runtime context for skill dependency OAuth
- [#64894](https://github.com/openai/codex/pull/64894) Enable unified exec process tests on non-Unix platforms
- [#64893](https://github.com/openai/codex/pull/64893) Reject colon-containing plugin archive paths on Windows
- [#64891](https://github.com/openai/codex/pull/64891) Preserve line breaks in plugin detail descriptions
- [#64882](https://github.com/openai/codex/pull/64882) Size the transcript layout cache to the viewport
- [#64839](https://github.com/openai/codex/pull/64839) Support prepared creation of persisted threads
- [#64837](https://github.com/openai/codex/pull/64837) Allow model catalogs to omit writable-root sentences
- [#64836](https://github.com/openai/codex/pull/64836) Track whether Guardian v3 shadow verdicts are ready by v2
- [#64834](https://github.com/openai/codex/pull/64834) Add refreshable JWT bearer grants for network proxy tests
- [#64833](https://github.com/openai/codex/pull/64833) Fix cleanup when unified exec startup is canceled
- [#64829](https://github.com/openai/codex/pull/64829) Preserve read-only permissions across repeated thread resumes
- [#64828](https://github.com/openai/codex/pull/64828) Connect plugin MCP servers over launcher-provided Unix sockets
- [#64827](https://github.com/openai/codex/pull/64827) Skip host skill discovery in the remote command approval test
- [#64826](https://github.com/openai/codex/pull/64826) Add test-only JWT claim disclosure for network proxy aliases
- [#64823](https://github.com/openai/codex/pull/64823) Use `then_some` for Notes metadata in the multi-environment MCP test
- [#64822](https://github.com/openai/codex/pull/64822) Prompt before replacing an existing transcript export
- [#64821](https://github.com/openai/codex/pull/64821) Use destination app-server defaults for new TUI sessions
- [#64820](https://github.com/openai/codex/pull/64820) Preserve service tier intent when starting, resuming, and forking
- [#64819](https://github.com/openai/codex/pull/64819) Keep TUI launch model overrides independent
- [#64814](https://github.com/openai/codex/pull/64814) Expand the bundled MCP statusline authoring guide
- [#64813](https://github.com/openai/codex/pull/64813) Cancel Guardian V3 shadow reviews on interruption
- [#64812](https://github.com/openai/codex/pull/64812) Extract Guardian review evaluation from approval handling
- [#64811](https://github.com/openai/codex/pull/64811) Include direct MCP screenshots in synchronous Guardian reviews
- [#64810](https://github.com/openai/codex/pull/64810) Require fresh Guardian review after tool input rewrites
- [#64808](https://github.com/openai/codex/pull/64808) Enable mouse-wheel scrolling in the Agent command center
- [#64807](https://github.com/openai/codex/pull/64807) Make agent center help scrollable and status tabs clickable
- [#64805](https://github.com/openai/codex/pull/64805) Honor the skill installation named in an explicit mention
- [#64804](https://github.com/openai/codex/pull/64804) Record model attribution in persisted token usage
- [#64800](https://github.com/openai/codex/pull/64800) Trace MCP runtime refresh contention
- [#64799](https://github.com/openai/codex/pull/64799) Record pre-sampling overhead in turn telemetry
- [#64798](https://github.com/openai/codex/pull/64798) Reject positional arrays for TUI tree elements and props
- [#64797](https://github.com/openai/codex/pull/64797) Use an in-memory clipboard in TUI tests
- [#64796](https://github.com/openai/codex/pull/64796) Reject mid-turn service tier overrides for hosted children
- [#64795](https://github.com/openai/codex/pull/64795) Enable the Google Cloud Vertex AI setup wizard by default
- [#64791](https://github.com/openai/codex/pull/64791) Enable the gateway setup wizard by default
- [#64790](https://github.com/openai/codex/pull/64790) Select the Amazon Bedrock Runtime provider during TUI onboarding
- [#64788](https://github.com/openai/codex/pull/64788) Remove special-case instructions from the web search tool
- [#64785](https://github.com/openai/codex/pull/64785) Keep hosted agent corrections behind pending follow-up tasks
- [#64784](https://github.com/openai/codex/pull/64784) Retire Guardian V3 shadow boards when intake stops
- [#64783](https://github.com/openai/codex/pull/64783) Measure Guardian v3 shadow review outcomes and latency

#### 🐛 New Issues
- [#64838](https://github.com/openai/codex/issues/64838) Codex desktop fails to create or resume conversations: elastic token budget mismatch (126000 vs 128000) `bug` `app` `config` 💬49
- [#64959](https://github.com/openai/codex/issues/64959) [BUG] Codex CLI resolves Google Workspace HTTPS citations as workspace-relative paths `bug` `TUI` `CLI` `skills` 💬3
- [#64948](https://github.com/openai/codex/issues/64948) [Windows] Codex is completely unusable: “Peer closed MessagePort connection” on version 26.1120.6357.0 `bug` `windows-os` `app` 💬2
- [#64954](https://github.com/openai/codex/issues/64954) Selected model is at capacity. Please try a different model. `bug` `rate-limits` `app` 💬2
- [#64949](https://github.com/openai/codex/issues/64949) [Windows][Codex Desktop] MSIX child processes omit GCC runtime DLLs from PATH `bug` `windows-os` `app` 💬2
- [#64974](https://github.com/openai/codex/issues/64974) iOS 1.2026.328: Remote task list stays empty while search opens existing Windows-host conversations `bug` `windows-os` `iOS` `session` 💬1
- [#64973](https://github.com/openai/codex/issues/64973) Windows Computer Use fails to initialize Trusted RPC under shell_environment_policy.include_only `bug` `windows-os` `app` `config` 💬1
- [#64970](https://github.com/openai/codex/issues/64970) Codex completely unusable on Pro subscription: persistent model capacity errors and reconnection loops `bug` `rate-limits` `app` `connectivity` 💬1
- [#64965](https://github.com/openai/codex/issues/64965) Codex applies disproportionate production-style safeguards to routine SIT/UAT tasks, undermining autonomous execution `bug` `model-behavior` `app` 💬1
- [#64961](https://github.com/openai/codex/issues/64961) Windows: Codex desktop and native CLI repeatedly stall for ~5 minutes with capacity errors, while same account works on Ubuntu `bug` `windows-os` `app` `connectivity` 💬1
- [#64975](https://github.com/openai/codex/issues/64975) Temporary Chat closes after each answer on ChatGPT Web `bug` `session`
- [#64972](https://github.com/openai/codex/issues/64972) Linux sandbox blocks local socket shutdown, crashing Playwright Chromium at startup `bug` `sandbox` `CLI`
- [#64969](https://github.com/openai/codex/issues/64969) Windows 10 CLI: elevated sandbox fails on .sandbox-bin before command launch after setup reports success `bug` `windows-os` `sandbox` `CLI`
- [#64968](https://github.com/openai/codex/issues/64968) Windows desktop: follow-up to an unarchived automation run fails with “already has an active writer” after the chat resumes `bug` `windows-os` `app` `app-server`
- [#64967](https://github.com/openai/codex/issues/64967) macOS Computer Use: background coordinate click silently does nothing in a minimal Tk/Aqua app `bug` `app` `computer-use`
- [#64964](https://github.com/openai/codex/issues/64964) Plan lower case `bug` `app` `plan`
- [#64963](https://github.com/openai/codex/issues/64963) [Windows] Codex terminal calls stay pending after Code Mode host changes `bug` `windows-os` `tool-calls` `app`
- [#64962](https://github.com/openai/codex/issues/64962) [Plugins][iCloud Mail] Clarify the required mailbox address during setup `enhancement` `auth` `app` `skills`

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,483 · **Open issues:** 780 · **Last push:** 9h ago

On December 1, 2026, Gemini CLI released version v0.73.0-nightly.20261201.g60f8082b1, marking the latest update in its nightly build series. This version includes improvements from the previous release, v0.73.0-nightly.20261130.g60f8082b1, which featured a change to the changelog and a fix that ensures the IDE CLI command path is correctly quoted on Windows for cmd.exe. There were no merged pull requests or new issues reported in the last 24 hours, indicating a routine day of maintenance for the project. Overall, the key highlight remains the ongoing refinements in the nightly builds.

#### 🚀 New Releases
- [v0.73.0-nightly.20261201.g60f8082b1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261201.g60f8082b1) Release v0.73.0-nightly.20261201.g60f8082b1
- [v0.73.0-nightly.20261130.g60f8082b1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261130.g60f8082b1) Release v0.73.0-nightly.20261130.g60f8082b1

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,490 · **Open issues:** 2,162 · **Last push:** 9h ago

On December 1, 2026, GitHub Copilot CLI released version 1.0.118-3, introducing a default concise transcript view that folds each tool call into a single row, while the new Ctrl+O functionality allows users to cycle through collapsed, grouped, and detailed views. Additionally, a new SDK session option has been added to enable users to exclude session-owned extensions while retaining access to other extension sources, along with a way to prevent runtime by setting `COPILOT_ALLOW_PROCESS_SPAWN=0`. No pull requests were merged today, but several new issues were reported, including issue #5621, which highlights that plugin hooks have not been functioning properly on Windows since version 1.0.114.

#### 🚀 New Releases
- [v1.0.118-3](https://github.com/github/copilot-cli/releases/tag/v1.0.118-3) 1.0.118-3

#### 🐛 New Issues
- [#5622](https://github.com/github/copilot-cli/issues/5622) OTel: Subagent chat spans after write_agent lose gen_ai.usage.* attributes and report parent model name `area:agents` 💬1
- [#5624](https://github.com/github/copilot-cli/issues/5624) Cannot select left-most text; session list pane resize divider is in the way `area:input-keyboard`
- [#5623](https://github.com/github/copilot-cli/issues/5623) Windows: shell tool and git fail with "Access is denied. (os error 5)" when the CLI runs inside an AppContainer (named pipes in the global namespace) `area:platform-windows` `area:tools`
- [#5621](https://github.com/github/copilot-cli/issues/5621) Plugin hooks no longer run on Windows since 1.0.114 (still broken in 1.0.115 and 1.0.117; 1.0.112 works) `area:plugins`

#### 🔒 Closed Issues
- [#2943](https://github.com/github/copilot-cli/issues/2943) openrouter integration
- [#4606](https://github.com/github/copilot-cli/issues/4606) Google Workspace MCP OAuth fails on accounts.google.com trailing-slash issuer mismatch
- [#3904](https://github.com/github/copilot-cli/issues/3904) CloudQueryError prevents /chronicle standup despite local fallback data
- [#1482](https://github.com/github/copilot-cli/issues/1482) Documentation unclear: how to map toolName (glob/grep/view) to --allow-tool patterns
- [#4814](https://github.com/github/copilot-cli/issues/4814) Voice mode install fails — 401 Unauthorized on internal Foundry Local NuGet feed
- [#4296](https://github.com/github/copilot-cli/issues/4296) Bug: Cmd+V paste doesn't work in iTerm2
- [#4156](https://github.com/github/copilot-cli/issues/4156) DESTRUCTIVE (forced) git branch deletion is MISCLASSIFIED and requires NO PERMISSION
- [#5174](https://github.com/github/copilot-cli/issues/5174) Action Requested: App Configuration Problems Found in repo [copilot-runtime-bazel-cache]

### OpenCode (`anomalyco/opencode`)

**Stars:** 230,382 · **Open issues:** 4,182 · **Last push:** <1h ago

On December 1, 2026, there were no new releases for OpenCode; however, several significant pull requests were merged, most notably the addition of a feature allowing users to close pinned tabs via the right-click menu and an upgrade to opentui version 0.9.12. Other key fixes included improvements to the session UI and command line interface, such as resolving issues with browser note selectors and preventing scrolling in the tab rail when tabs fit properly. The team also made enhancements to the core functionality, including the ability to sign in with Google for access to the Google AI Ultra plan. Among new issues reported, a particularly noteworthy concern involves an MCP connection with three tools that are currently unregistered in the OpenCode session.

#### ✅ Merged PRs
- [#67505](https://github.com/anomalyco/opencode/pull/67505) fix(session-ui): show browser note selectors instead of repeating 'Browser annotation'
- [#67503](https://github.com/anomalyco/opencode/pull/67503) fix(cli-rs): keep long subagent rows off the status and stop the hover cursor flickering
- [#67506](https://github.com/anomalyco/opencode/pull/67506) fix(cli-rs): don't scroll the tab rail when its tabs fit
- [#64180](https://github.com/anomalyco/opencode/pull/64180) refactor(desktop): simplify deep links and open sessions by id
- [#67499](https://github.com/anomalyco/opencode/pull/67499) feat(app): close pinned tabs from their right-click menu
- [#67496](https://github.com/anomalyco/opencode/pull/67496) fix(session-ui): keep the quotes story background under every case
- [#67408](https://github.com/anomalyco/opencode/pull/67408) chore: upgrade opentui v0.9.12
- [#67442](https://github.com/anomalyco/opencode/pull/67442) fix(app): track inbox session cutoff per server
- [#67481](https://github.com/anomalyco/opencode/pull/67481) feat(cli-rs): select Gemini 4 Hydrogen after Google AI plan sign-in
- [#67447](https://github.com/anomalyco/opencode/pull/67447) feat(core): Sign in with Google to use your Google AI Ultra plan
- [#67441](https://github.com/anomalyco/opencode/pull/67441) fix(core): skip oversized catalog tools

#### 🐛 New Issues
- [#67415](https://github.com/anomalyco/opencode/issues/67415) MCP connected with 3 tools, but tools are not registered in OpenCode session (Unknown tool) `type/bug` `area/mcp` `version/v2` `platform/windows` 💬9
- [#67349](https://github.com/anomalyco/opencode/issues/67349) shell(linux): "opencode-pty request timed out" while the command keeps running, and the daemon accumulates pipe fds `type/bug` `area/service` `version/v2` `platform/linux` 💬6
- [#67430](https://github.com/anomalyco/opencode/issues/67430) The new version open failed `pending close` `triaging` `type/bug` `area/service` 💬5
- [#67486](https://github.com/anomalyco/opencode/issues/67486) codemode: phone redaction mutates Slack timestamps before evaluation `triaging` `type/bug` `version/v2` `platform/linux` 💬3
- [#67484](https://github.com/anomalyco/opencode/issues/67484) MQL5 `triaging` `type/bug` `area/model-behavior` 💬3
- [#67453](https://github.com/anomalyco/opencode/issues/67453) I can't switch from plan mode to build mode `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#67491](https://github.com/anomalyco/opencode/issues/67491) [FEATURE]: ACP: emit structured lifecycle/completion updates for background shell commands `type/feature` `area/ide-acp` `version/v2` 💬2
- [#67465](https://github.com/anomalyco/opencode/issues/67465) ACP: a turn woken by an MCP event emits no session/update `type/bug` `status/repro-simulated` `area/ide-acp` `version/v2` 💬2
- [#67471](https://github.com/anomalyco/opencode/issues/67471) OpenAI Chat: a tool call after finish_reason fails the whole step and drops earlier complete tool calls `type/bug` `area/providers` `version/v2` `platform/macos` 💬2
- [#67438](https://github.com/anomalyco/opencode/issues/67438) does not switch back to plan mode `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#67423](https://github.com/anomalyco/opencode/issues/67423) desktop: text part missing when the same message contains tool calls (v2, see #49211) `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#67510](https://github.com/anomalyco/opencode/issues/67510) docs: document the `aisdk:` package prefix for provider and model `package` `type/feature` `area/providers` `version/v2` `platform/macos` 💬1
- [#67508](https://github.com/anomalyco/opencode/issues/67508) [FEATURE]: Bump gitlab-ai-provider to 6.25.1 (adds GPT-6.2 Astra and Sol) `type/feature` `area/providers` `version/v2` 💬1
- [#67507](https://github.com/anomalyco/opencode/issues/67507) db: V1 sessions written after the one-shot v1-v2 migration gate are never imported `type/bug` `area/sessions-storage` `version/v2` `platform/linux` 💬1
- [#67504](https://github.com/anomalyco/opencode/issues/67504) console: tabs don't scroll horizontally on mobile and push the Models page off screen `type/bug` `area/web` `platform/ios` 💬1
- [#67500](https://github.com/anomalyco/opencode/issues/67500) serve: opening image-heavy session balloons RSS ~100x stored size `type/bug` `area/service` `version/v2` `platform/windows` 💬1
- [#67497](https://github.com/anomalyco/opencode/issues/67497) desktop: browser pane is blank while the Hex "Use your voice" tip toast is showing `type/bug` `area/desktop` `version/v2` `platform/macos` 💬1
- [#67495](https://github.com/anomalyco/opencode/issues/67495) [FEATURE]:Add proxy settings `type/feature` `area/network` 💬1
- [#67493](https://github.com/anomalyco/opencode/issues/67493) [FEATURE]: push: allow configuring additional notification relays `type/feature` `area/core` `version/v2` 💬1
- [#67492](https://github.com/anomalyco/opencode/issues/67492) automation: deleting the creator session silently pauses the automation with no recovery path `type/feature` `area/core` `version/v2` `platform/macos` 💬1
- [#67490](https://github.com/anomalyco/opencode/issues/67490) tui: permission prompt diff has no keyboard scrolling `type/feature` `area/tui` `version/v2` `platform/macos` 💬1
- [#67489](https://github.com/anomalyco/opencode/issues/67489) tui: pasting a clipboard image crashes the process with SIGBUS in ot_clipboard_macos_read (macOS) `type/bug` `area/tui` `version/v2` `platform/macos` 💬1
- [#67488](https://github.com/anomalyco/opencode/issues/67488) user not found error `triaging` `type/bug` 💬1
- [#67487](https://github.com/anomalyco/opencode/issues/67487) desktop: response and reasoning lag behind the TUI in the same session `triaging` `type/bug` `area/desktop` `version/v2` 💬1
- [#67473](https://github.com/anomalyco/opencode/issues/67473) Opencode travado / não gera resposta no plano Go e gratuito `triaging` `type/bug` `inference/go` `inference/free-tier` 💬1
- [#67472](https://github.com/anomalyco/opencode/issues/67472) [FEATURE]: Let an automated caller grant read access outside the working directory, or answer the "Access external directory" prompt `type/feature` `area/core` `version/v1` `platform/macos` 💬1
- [#67468](https://github.com/anomalyco/opencode/issues/67468) mobile(android): Recent session list is unscoped — mixes projects and deleted worktrees, identical titles indistinguishable `type/feature` `version/v2` `platform/macos` `area/mobile` 💬1

#### 🔒 Closed Issues
- [#67415](https://github.com/anomalyco/opencode/issues/67415) MCP connected with 3 tools, but tools are not registered in OpenCode session (Unknown tool)
- [#44167](https://github.com/anomalyco/opencode/issues/44167) Add a deep link to open a specific Desktop session
- [#67349](https://github.com/anomalyco/opencode/issues/67349) shell(linux): "opencode-pty request timed out" while the command keeps running, and the daemon accumulates pipe fds
- [#67430](https://github.com/anomalyco/opencode/issues/67430) The new version open failed
- [#67453](https://github.com/anomalyco/opencode/issues/67453) I can't switch from plan mode to build mode
- [#67438](https://github.com/anomalyco/opencode/issues/67438) does not switch back to plan mode
- [#67423](https://github.com/anomalyco/opencode/issues/67423) desktop: text part missing when the same message contains tool calls (v2, see #49211)
- [#67507](https://github.com/anomalyco/opencode/issues/67507) db: V1 sessions written after the one-shot v1-v2 migration gate are never imported
- [#67500](https://github.com/anomalyco/opencode/issues/67500) serve: opening image-heavy session balloons RSS ~100x stored size
- [#67495](https://github.com/anomalyco/opencode/issues/67495) [FEATURE]:Add proxy settings
- [#67472](https://github.com/anomalyco/opencode/issues/67472) [FEATURE]: Let an automated caller grant read access outside the working directory, or answer the "Access external directory" prompt

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,062 · **Open issues:** 2,659 · **Last push:** <1h ago

On December 1, 2026, Qwen Code released version v0.29.1-nightly.20261201.1948bd1f, which introduced a fix for routing legacy transcript renderer fetches through the proxy and exposed Session Skills in the public API. Notable merged pull requests included a feature to claim sessions for lifecycle operations in pull-only mode and fixes allowing pinned agents on external extension workers, as well as addressing various CI failures related to session handling and web shell functionality. A particularly hot new issue was the failure of the Managed Agent gate, linked to session recovery tests.

#### 🚀 New Releases
- [v0.29.1-nightly.20261201.1948bd1f](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.1948bd1f) Release v0.29.1-nightly.20261201.1948bd1f

#### ✅ Merged PRs
- [#18845](https://github.com/QwenLM/qwen-code/pull/18845) feat(managed-agent): Claim Sessions for lifecycle operations in pull-only mode (P5.2)
- [#18844](https://github.com/QwenLM/qwen-code/pull/18844) fix(managed-agent): admit pinned agents on external extension workers
- [#18824](https://github.com/QwenLM/qwen-code/pull/18824) fix(verify-pr): fix dual-stack dep-gateway fallback, shallow bundles, and guest /dev/fd
- [#18664](https://github.com/QwenLM/qwen-code/pull/18664) feat(web-shell): fold consecutive background rounds and improve shell task identity
- [#18843](https://github.com/QwenLM/qwen-code/pull/18843) test(managed-agent): cover content-only rejection and clarify mode scope
- [#18729](https://github.com/QwenLM/qwen-code/pull/18729) feat(web-shell): replace native table title attributes with shared hoverable overflow tooltips
- [#17437](https://github.com/QwenLM/qwen-code/pull/17437) feat(i18n): add Arabic support for CLI and Web Shell with RTL layout
- [#18715](https://github.com/QwenLM/qwen-code/pull/18715) fix(web-shell): align the thinking picker with /effort

#### 🐛 New Issues
- [#18781](https://github.com/QwenLM/qwen-code/issues/18781) Main CI failed: Managed Agent gate — SessionRecoveryInitialStateTest.withdrawingAnAttemptAndCancellingCannotHideALostBoundJournal(boolean)[1] (+46 more) `status/needs-triage` `type/bug` 💬13
- [#18763](https://github.com/QwenLM/qwen-code/issues/18763) Main CI failed: Qwen Code CI — scripts/tests/qwen-pr-review-workflow.test.js > … > reaps a TERM-immune inner timeout process group up to 4 h… `status/needs-triage` `type/bug` 💬6
- [#18788](https://github.com/QwenLM/qwen-code/issues/18788) Main CI failed: Qwen Code CI — scripts/tests/verify-pr-model-proxy.test.js > … > runs every round script from the trusted checkout `status/needs-triage` `type/bug` 💬4
- [#18776](https://github.com/QwenLM/qwen-code/issues/18776) Agent Collaboration: show remote sessions in the native sub-session activity indicator `priority/P3` `type/feature-request` `category/core` `roadmap/multi-agent` 💬4
- [#18841](https://github.com/QwenLM/qwen-code/issues/18841) Web Shell: GFM autolink swallows adjacent CJK prose into the URL (broken href, inconsistent with plain-text linkify) `priority/P3` `type/bug` `scope/markdown` `scope/web-shell` 💬3
- [#18831](https://github.com/QwenLM/qwen-code/issues/18831) fix(web-shell): follow-ups for session hover status dot (liveStarting gate & halo clip, #18745) `priority/P3` `type/bug` `category/ui` `scope/web-shell` 💬3
- [#18812](https://github.com/QwenLM/qwen-code/issues/18812) Fork PR safety precheck fails during checkout on Linux ECS runners `type/bug` `scope/github-actions` `scope/ci-cd` 💬3
- [#18769](https://github.com/QwenLM/qwen-code/issues/18769) bug(tui): duplicate tool-call lines and stray blank lines in the terminal output since ~v0.29.0 (session history is clean) `priority/P2` `type/bug` `category/ui` `scope/rendering` 💬3
- [#18795](https://github.com/QwenLM/qwen-code/issues/18795) Team: in-process teammates never receive MCP tools (per-agent mcpServers dropped at spawn) `priority/P2` `type/bug` `category/tools` `scope/mcp` 💬3
- [#18761](https://github.com/QwenLM/qwen-code/issues/18761) deflake: packages/cli/src/serve/hosted-harness-session.approval-parking.test.ts › idle suspension > settles a public-children Shell approval through allow after a park on the publication lane `priority/P2` `type/bug` `scope/testing` `status/ready-for-agent` 💬3
- [#18853](https://github.com/QwenLM/qwen-code/issues/18853) MCP: duplicate tool result when structuredContent and compatibility JSON text differ in escaping `priority/P2` `type/bug` `category/tools` `scope/mcp` 💬2
- [#18842](https://github.com/QwenLM/qwen-code/issues/18842) feat(scheduled-tasks): support multiple Channel delivery targets `priority/P2` `type/feature-request` `category/cli` `roadmap/background-automation` 💬2
- [#18840](https://github.com/QwenLM/qwen-code/issues/18840) test(ci): track zombie-process coverage in review and autofix cleanup tests `priority/P3` `category/development` `scope/testing` `scope/ci-cd` 💬2
- [#18833](https://github.com/QwenLM/qwen-code/issues/18833) fix(managed-agent): support pinned AgentDefinitions, shared workspace isolation, and MCP close recovery on external extension workers `type/bug` `area: managed` `managed-agent-server` 💬2
- [#18807](https://github.com/QwenLM/qwen-code/issues/18807) Managed Agent: a pull-held Session's next Turn often waits a 1 s retry before its prompt `status/need-information` `priority/P2` `type/bug` `category/performance` 💬2
- [#18826](https://github.com/QwenLM/qwen-code/issues/18826) fix(managed-agent): external Shell sessions fail Hosted Harness capability check and follow-up turns `priority/P1` `type/bug` `scope/session-management` `scope/shell` 💬2
- [#18794](https://github.com/QwenLM/qwen-code/issues/18794) [bug] ask_user_question options not rendered in JetBrains ACP UI — only Submit/Cancel shown `priority/P2` `type/bug` `category/integration` `scope/ide` 💬2
- [#18821](https://github.com/QwenLM/qwen-code/issues/18821) Web Shell: Add a Stop button to the create_sub_session task pane `priority/P2` `type/feature-request` `category/ui` `scope/session-management` 💬2
- [#18805](https://github.com/QwenLM/qwen-code/issues/18805) deflake: scripts/tests/qwen-pr-review-workflow.test.js › reaps a TERM-immune inner timeout process group up to 4 hops below attempt_pgid on supersede cede without touching concurrent runs (R1-1 / R25-1) `priority/P2` `type/bug` `scope/testing` `scope/ci-cd` 💬2
- [#18802](https://github.com/QwenLM/qwen-code/issues/18802) Allow a separate reasoning budget for cache-sharing context compression on local models `priority/P3` `type/feature-request` `category/core` `category/performance` 💬2
- [#18800](https://github.com/QwenLM/qwen-code/issues/18800) test(managed-agent): pin the external extension lane's positive paths and worker surface `priority/P3` `scope/testing` `type/enhancement` `test` 💬2
- [#18798](https://github.com/QwenLM/qwen-code/issues/18798) Suppress record_artifact reminders for read-only commands in Code Mode `priority/P3` `type/feature-request` `category/core` `scope/shell` 💬2
- [#18789](https://github.com/QwenLM/qwen-code/issues/18789) docs(providers): document Morse under OpenAI-compatible providers `priority/P3` `type/documentation` `category/integration` `scope/documentation` 💬2
- [#18793](https://github.com/QwenLM/qwen-code/issues/18793) Concurrent Sessions of one tenant deadlock the user-message queue on MySQL `priority/P2` `type/bug` `category/platform` `scope/session-management` 💬2
- [#18782](https://github.com/QwenLM/qwen-code/issues/18782) ACP on Windows: image attachments from JetBrains AI Assistant never reach the model `priority/P2` `type/bug` `category/integration` `scope/ide` 💬2
- [#18823](https://github.com/QwenLM/qwen-code/issues/18823) Release Failed for v0.29.1-nightly.20261201.1948bd1f on 2026-12-01 `type/bug` 💬1
- [#18771](https://github.com/QwenLM/qwen-code/issues/18771) Main CI failed: E2E Tests — interactive/tui-memory-manager.test.ts > Memory A: all four toggles including confirmation, hot/cold Workspac… `status/needs-triage` `type/bug` 💬1
- [#18774](https://github.com/QwenLM/qwen-code/issues/18774) Main CI failed: E2E Tests — export-artifact-contract.test.ts [ export-artifact-contract.test.ts ] (+172 more) `status/needs-triage` `type/bug` 💬1
- [#18772](https://github.com/QwenLM/qwen-code/issues/18772) Main CI failed: Qwen Code CI — src/ui/opentui/a11y-screen-reader.test.ts > … > defaults to false when unset (config resolution parity) (+788 more) `status/needs-triage` `type/bug` 💬1
- [#18773](https://github.com/QwenLM/qwen-code/issues/18773) Main CI failed: Qwen Code CI — src/nonInteractiveCliCommands.test.ts [ src/nonInteractiveCliCommands.test.ts ] (+1111 more) `status/needs-triage` `type/bug` 💬1
- [#18857](https://github.com/QwenLM/qwen-code/issues/18857) bug(core): PermissionManager.evaluateCompoundCommand re-parses full heredoc command in WASM hundreds of times, freezing ACP child until liveness SIGKILL
- [#18801](https://github.com/QwenLM/qwen-code/issues/18801) Release Failed for v0.29.1-nightly.20261130.e35f2ce0 on 2026-11-30 `type/bug` `status/ready-for-agent` `autofix/approved`

#### 🔒 Closed Issues
- [#18252](https://github.com/QwenLM/qwen-code/issues/18252) Main CI failed: E2E Tests — cli/cron-tools.test.ts > … > should have cron tools registered by default (+73 more)
- [#18763](https://github.com/QwenLM/qwen-code/issues/18763) Main CI failed: Qwen Code CI — scripts/tests/qwen-pr-review-workflow.test.js > … > reaps a TERM-immune inner timeout process group up to 4 h…
- [#18788](https://github.com/QwenLM/qwen-code/issues/18788) Main CI failed: Qwen Code CI — scripts/tests/verify-pr-model-proxy.test.js > … > runs every round script from the trusted checkout
- [#13338](https://github.com/QwenLM/qwen-code/issues/13338) contextWindowSize survives a model change when the target's registry entry declares none (inherited via { ...parentConfig })
- [#18812](https://github.com/QwenLM/qwen-code/issues/18812) Fork PR safety precheck fails during checkout on Linux ECS runners
- [#18487](https://github.com/QwenLM/qwen-code/issues/18487) Main CI failed: Qwen Code CI — src/serve/hosted-harness-session.approval-parking.test.ts > … > resumes a version-0 Shell approval with exten…
- [#18807](https://github.com/QwenLM/qwen-code/issues/18807) Managed Agent: a pull-held Session's next Turn often waits a 1 s retry before its prompt
- [#18794](https://github.com/QwenLM/qwen-code/issues/18794) [bug] ask_user_question options not rendered in JetBrains ACP UI — only Submit/Cancel shown
- [#18823](https://github.com/QwenLM/qwen-code/issues/18823) Release Failed for v0.29.1-nightly.20261201.1948bd1f on 2026-12-01
- [#18695](https://github.com/QwenLM/qwen-code/issues/18695) Main CI failed: tui-parity — interactive/tui-memory-manager.test.ts > Memory A: all four toggles including confirmation, hot/cold Workspac…
- [#18771](https://github.com/QwenLM/qwen-code/issues/18771) Main CI failed: E2E Tests — interactive/tui-memory-manager.test.ts > Memory A: all four toggles including confirmation, hot/cold Workspac…
- [#18774](https://github.com/QwenLM/qwen-code/issues/18774) Main CI failed: E2E Tests — export-artifact-contract.test.ts [ export-artifact-contract.test.ts ] (+172 more)
- [#18772](https://github.com/QwenLM/qwen-code/issues/18772) Main CI failed: Qwen Code CI — src/ui/opentui/a11y-screen-reader.test.ts > … > defaults to false when unset (config resolution parity) (+788 more)
- [#18773](https://github.com/QwenLM/qwen-code/issues/18773) Main CI failed: Qwen Code CI — src/nonInteractiveCliCommands.test.ts [ src/nonInteractiveCliCommands.test.ts ] (+1111 more)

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

**Stars:** 395,495 · **Open issues:** 9,526 · **Last push:** <1h ago

On December 1, 2026, OpenClaw released version 2026.12.1-beta.3, highlighting improvements in gateway recovery to maintain webhook deliveries during crash-loop safe modes and enhancing conversation isolation by keeping Claude forks separate from parent chats. Among the notable merged pull requests, fixes included ensuring WhatsApp remains connected when an old client version is retired, and addressing a bug where utility completions always sent "thinking" as "off". An emerging issue of concern was the WhatsApp channel facing a permanent 405 error related to a client version cutoff, drawing attention from several users.

#### 🚀 New Releases
- [v2026.12.1-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.1-beta.3) openclaw 2026.12.1-beta.3
- [v2026.11.13](https://github.com/openclaw/openclaw/releases/tag/v2026.11.13) openclaw 2026.11.13

#### ✅ Merged PRs
- [#209958](https://github.com/openclaw/openclaw/pull/209958) fix(memory): keep indexing when a file disappears
- [#207702](https://github.com/openclaw/openclaw/pull/207702) test(agents): simplify private fixture branches
- [#209953](https://github.com/openclaw/openclaw/pull/209953) fix(ci): collect main tooling timing measurements
- [#209963](https://github.com/openclaw/openclaw/pull/209963) improve(ci): skip redundant builds before rollback tests
- [#209946](https://github.com/openclaw/openclaw/pull/209946) fix(google): stop the Ultra plan sign-in at once when you cancel it
- [#208903](https://github.com/openclaw/openclaw/pull/208903) fix: turn assistant file links into downloadable attachments
- [#207717](https://github.com/openclaw/openclaw/pull/207717) test(agents): simplify runner fixture constants
- [#209947](https://github.com/openclaw/openclaw/pull/209947) fix(agents): show the requested route in fallback failure cards
- [#209945](https://github.com/openclaw/openclaw/pull/209945) chore(ci): calibrate hosted workflow test estimates
- [#209951](https://github.com/openclaw/openclaw/pull/209951) chore(ui): refresh control ui locales
- [#209928](https://github.com/openclaw/openclaw/pull/209928) fix(google): tell API-key users about billing, not the Ultra plan, when Google refuses with 402
- [#207719](https://github.com/openclaw/openclaw/pull/207719) test(agents): remove unused private helper defaults
- [#209943](https://github.com/openclaw/openclaw/pull/209943) improve(ci): skip redundant builds before migrated-update tests
- [#209906](https://github.com/openclaw/openclaw/pull/209906) fix(sessions): name the after-answer step in reply watchdog logs
- [#209941](https://github.com/openclaw/openclaw/pull/209941) fix: keep WhatsApp connected when WhatsApp retires an old client version (2026.12.1)
- [#209739](https://github.com/openclaw/openclaw/pull/209739) chore(update): keep src/update from growing
- [#209039](https://github.com/openclaw/openclaw/pull/209039) feat: notify about agent replies only in sessions involving you, and never into the conversation they came from
- [#207720](https://github.com/openclaw/openclaw/pull/207720) test(agents): remove unused delegation and chunker defaults
- [#209877](https://github.com/openclaw/openclaw/pull/209877) perf(ci): reuse workflow publication test fixtures
- [#195859](https://github.com/openclaw/openclaw/pull/195859) fix: recognize Portuguese requests to search earlier conversations
- [#209934](https://github.com/openclaw/openclaw/pull/209934) fix(ci): keep catalog page merging internal
- [#209938](https://github.com/openclaw/openclaw/pull/209938) chore(ui): refresh control ui locales
- [#209912](https://github.com/openclaw/openclaw/pull/209912) fix(ci): keep requested upgrade checks from silently disappearing
- [#207727](https://github.com/openclaw/openclaw/pull/207727) test(agents): remove unused private fixture defaults
- [#209698](https://github.com/openclaw/openclaw/pull/209698) fix(images): dedupe prompt image refs by resolved path
- [#209693](https://github.com/openclaw/openclaw/pull/209693) fix: keep WhatsApp connected when WhatsApp retires an old client version
- [#209917](https://github.com/openclaw/openclaw/pull/209917) fix(ci): avoid full builds for handoff lifecycle tests
- [#207726](https://github.com/openclaw/openclaw/pull/207726) test(agents): remove unused fixture option defaults
- [#207812](https://github.com/openclaw/openclaw/pull/207812) feat: let members link their own chat accounts with a code from their profile
- [#209916](https://github.com/openclaw/openclaw/pull/209916) fix(ci): check logged cleanup write failures
- [#207729](https://github.com/openclaw/openclaw/pull/207729) test(agents): remove unused tool fixture defaults
- [#209479](https://github.com/openclaw/openclaw/pull/209479) fix: keep pinned boards distinct when reopening Workboard
- [#207751](https://github.com/openclaw/openclaw/pull/207751) test(agents): remove redundant fixture code
- [#209903](https://github.com/openclaw/openclaw/pull/209903) fix(ci): allow slow Git package downloads
- [#209859](https://github.com/openclaw/openclaw/pull/209859) fix(ci): scan sealed worker entries from the build manifest
- [#207761](https://github.com/openclaw/openclaw/pull/207761) test(agents): remove duplicate phased-history coverage
- [#209730](https://github.com/openclaw/openclaw/pull/209730) fix: clear Linux Quick Chat drafts after a confirmed silent retry
- [#209895](https://github.com/openclaw/openclaw/pull/209895) fix(ci): keep Goal and notification helpers private
- [#209893](https://github.com/openclaw/openclaw/pull/209893) refactor(doctor): remove the gemini pilot migration
- [#209894](https://github.com/openclaw/openclaw/pull/209894) fix(ci): avoid repeated Node toolcache probes
- [#207764](https://github.com/openclaw/openclaw/pull/207764) test(agents): remove unused media fixture default
- [#209875](https://github.com/openclaw/openclaw/pull/209875) fix: count batched messages a channel drops for a Stop
- [#209887](https://github.com/openclaw/openclaw/pull/209887) fix: keep subagent cleanup running when one requester transcript is archived
- [#202834](https://github.com/openclaw/openclaw/pull/202834) improve: shorten WAL pins during cold transcript archival
- [#209886](https://github.com/openclaw/openclaw/pull/209886) fix(agents): name the source in background result replay labels
- [#209872](https://github.com/openclaw/openclaw/pull/209872) fix: keep SQLite maintenance from interrupting the placement authorization test
- [#207779](https://github.com/openclaw/openclaw/pull/207779) test(agents): remove unused search and utility fixture defaults
- [#209871](https://github.com/openclaw/openclaw/pull/209871) fix: stop new sessions hanging for hours when the worktree cap is full
- [#209881](https://github.com/openclaw/openclaw/pull/209881) fix(ci): avoid PID collisions in Doctor retention tests
- [#209870](https://github.com/openclaw/openclaw/pull/209870) fix: show SQLite statement time during transcript search and archiving
- [#207766](https://github.com/openclaw/openclaw/pull/207766) test(agents): remove unused fixture branches
- [#209869](https://github.com/openclaw/openclaw/pull/209869) fix: start turns faster in long sessions that have compacted
- [#209864](https://github.com/openclaw/openclaw/pull/209864) fix(ci): lint root JavaScript without full core fallback
- [#207811](https://github.com/openclaw/openclaw/pull/207811) test(reply): remove unused fixture outputs
- [#208573](https://github.com/openclaw/openclaw/pull/208573) feat: richer chat app and push notifications with brief summaries at Detailed
- [#208625](https://github.com/openclaw/openclaw/pull/208625) feat: open notification links on the claw OpenClaw ID address when remote access is on
- [#209866](https://github.com/openclaw/openclaw/pull/209866) chore(ci): refresh hosted test timing estimates
- [#209863](https://github.com/openclaw/openclaw/pull/209863) fix(ci): recognize shell carriers in execution fixtures
- [#209750](https://github.com/openclaw/openclaw/pull/209750) perf(ci): reuse full-volume baseline summaries
- [#207815](https://github.com/openclaw/openclaw/pull/207815) test(cli): remove unused fixture return outputs
- [#209833](https://github.com/openclaw/openclaw/pull/209833) test: expect the idle Stop reply in Telegram topics
- [#209854](https://github.com/openclaw/openclaw/pull/209854) fix(ci): reuse worker builds in the hosted cache warmer
- [#209797](https://github.com/openclaw/openclaw/pull/209797) fix(skills): keep the configured skills catalog in sandboxes and worker environments
- [#209845](https://github.com/openclaw/openclaw/pull/209845) fix(ci): restore exec approval fixture output
- [#207783](https://github.com/openclaw/openclaw/pull/207783) test(auto-reply): simplify owner allowlist fixture
- [#209824](https://github.com/openclaw/openclaw/pull/209824) fix(subagents): settle a Stop-retired result through the kernel's requester-batch rule
- [#209843](https://github.com/openclaw/openclaw/pull/209843) fix(ci): remove real-time wait from ClawRouter search test
- [#209592](https://github.com/openclaw/openclaw/pull/209592) fix: deliver the answer before an unfinished-plan follow-up turn
- [#209590](https://github.com/openclaw/openclaw/pull/209590) fix: no channel typing for an automatic turn that says nothing
- [#209801](https://github.com/openclaw/openclaw/pull/209801) fix: preserve pinned tools when warming an idle session
- [#209834](https://github.com/openclaw/openclaw/pull/209834) improve(ci): avoid repeated checks in test planning
- [#209841](https://github.com/openclaw/openclaw/pull/209841) chore(ui): refresh control ui locales
- [#207802](https://github.com/openclaw/openclaw/pull/207802) test(reply): remove unused command fixture inputs
- [#209789](https://github.com/openclaw/openclaw/pull/209789) fix: recover expired Bun downloads when building the Windows installer
- [#209830](https://github.com/openclaw/openclaw/pull/209830) fix(ci): keep chat scroll checks within the WebKit timeout
- [#209819](https://github.com/openclaw/openclaw/pull/209819) fix(config): report billing-route changes from the config commit
- [#209823](https://github.com/openclaw/openclaw/pull/209823) fix: wait for workspace restore before loading chat changes
- [#209835](https://github.com/openclaw/openclaw/pull/209835) improve(ci): reduce history benchmark worker startup
- [#207820](https://github.com/openclaw/openclaw/pull/207820) test(channels): remove entailed stderr assertions
- [#209639](https://github.com/openclaw/openclaw/pull/209639) fix: package transcript reads in sealed worker deployments
- [#209808](https://github.com/openclaw/openclaw/pull/209808) fix(ui): clear provider-wide auth.order from Models
- [#209816](https://github.com/openclaw/openclaw/pull/209816) fix(agents): keep long provider tool-call ids in nested tool activity
- [#209818](https://github.com/openclaw/openclaw/pull/209818) fix(ci): keep module-local helpers out of the export scan
- [#207785](https://github.com/openclaw/openclaw/pull/207785) test(auto-reply): remove unused fixture defaults
- [#209807](https://github.com/openclaw/openclaw/pull/209807) fix(ci): preserve hourly tooling capacity during final packing
- [#209782](https://github.com/openclaw/openclaw/pull/209782) fix(update): remove published releases when preparation fails (2026.12.1)
- [#209817](https://github.com/openclaw/openclaw/pull/209817) improve(ci): avoid full worker builds for qualified source tests
- [#209820](https://github.com/openclaw/openclaw/pull/209820) chore(ui): refresh control ui locales
- [#207788](https://github.com/openclaw/openclaw/pull/207788) test(reply): remove unused block reply fixture default
- [#209802](https://github.com/openclaw/openclaw/pull/209802) fix(sqlite): send earlier write scopes to lean shared-host carriers
- [#209771](https://github.com/openclaw/openclaw/pull/209771) fix(agents): keep declined context maintenance through the model fallback chain
- [#208525](https://github.com/openclaw/openclaw/pull/208525) feat(notifications): alert OpenClaw ID owners in Web Push and chat apps
- [#208887](https://github.com/openclaw/openclaw/pull/208887) fix: Stop stops the running turn instead of your queued message
- [#209756](https://github.com/openclaw/openclaw/pull/209756) fix(ios): stop asking for approval lists the connection cannot read
- [#209787](https://github.com/openclaw/openclaw/pull/209787) improve(ci): avoid runtime builds for locale tests
- [#208854](https://github.com/openclaw/openclaw/pull/208854) fix: stop pgrep and ps in agent commands from matching the command itself
- [#209796](https://github.com/openclaw/openclaw/pull/209796) fix(subagents): record a committed result as delivered when a Stop retires its wake
- [#209809](https://github.com/openclaw/openclaw/pull/209809) chore(ui): refresh control ui locales
- [#207794](https://github.com/openclaw/openclaw/pull/207794) test(reply): remove unused runner fixture paths
- [#209754](https://github.com/openclaw/openclaw/pull/209754) fix: repair stopped node launchers during updates
- [#209768](https://github.com/openclaw/openclaw/pull/209768) fix(ci): keep hourly test planning within capacity
- [#207797](https://github.com/openclaw/openclaw/pull/207797) test(reply): remove unused direct reply fixture default
- [#209786](https://github.com/openclaw/openclaw/pull/209786) fix(agents): price a turn's first request on the previous measured request
- [#207817](https://github.com/openclaw/openclaw/pull/207817) feat: send inbox notifications to your linked chat app DMs
- [#209699](https://github.com/openclaw/openclaw/pull/209699) fix(ios): make the app's default tint neutral ink
- [#209724](https://github.com/openclaw/openclaw/pull/209724) improve(ios): avoid rebuilding chat history as replies stream
- [#207799](https://github.com/openclaw/openclaw/pull/207799) test(reply): remove unused admission fixture default
- [#209733](https://github.com/openclaw/openclaw/pull/209733) fix: preserve file paths when adding a skill to a chat draft
- [#209718](https://github.com/openclaw/openclaw/pull/209718) fix(ios): keep the sidebar agent picker steady when sessions update
- [#209785](https://github.com/openclaw/openclaw/pull/209785) fix(test): isolate narration checks from shared-state timers
- [#208853](https://github.com/openclaw/openclaw/pull/208853) fix: keep open automations current after another client edits them
- [#208871](https://github.com/openclaw/openclaw/pull/208871) fix: let Profile usage statistics open in a new tab
- [#208867](https://github.com/openclaw/openclaw/pull/208867) fix: open skill details in a new tab without leaving the catalog
- [#209779](https://github.com/openclaw/openclaw/pull/209779) test(ci): select four page e2e tests when their pages change
- [#208870](https://github.com/openclaw/openclaw/pull/208870) fix: disable Logbook Ask until a question is entered
- [#208863](https://github.com/openclaw/openclaw/pull/208863) fix: let Models open Usage in another tab
- [#208866](https://github.com/openclaw/openclaw/pull/208866) fix: keep Sessions search text and open details after reconnect
- [#209780](https://github.com/openclaw/openclaw/pull/209780) fix(onboarding): translate saved sign-in model prompts
- [#209784](https://github.com/openclaw/openclaw/pull/209784) chore(ui): refresh control ui locales
- [#209753](https://github.com/openclaw/openclaw/pull/209753) fix(auth): stop credential saves from writing the auth order
- [#207801](https://github.com/openclaw/openclaw/pull/207801) test(reply): remove overwritten command mock defaults
- [#209658](https://github.com/openclaw/openclaw/pull/209658) feat: browse templates from the New agent dialog
- [#207803](https://github.com/openclaw/openclaw/pull/207803) test(reply): remove unused command fixture defaults
- [#209727](https://github.com/openclaw/openclaw/pull/209727) fix(ui): keep composer chips clear of the voice actions at 320px
- [#209769](https://github.com/openclaw/openclaw/pull/209769) fix(test): wait for accent colors to settle
- [#209732](https://github.com/openclaw/openclaw/pull/209732) fix: keep SQLite maintenance from interrupting the Gateway restart test
- [#209552](https://github.com/openclaw/openclaw/pull/209552) fix: let Windows Doctor and plugin lifecycle tests remove their fixtures
- [#209376](https://github.com/openclaw/openclaw/pull/209376) fix(android): keep older messages in place when refreshing a chat
- [#209086](https://github.com/openclaw/openclaw/pull/209086) fix: check that automation editors keep usable models after a refresh fails
- [#204647](https://github.com/openclaw/openclaw/pull/204647) fix: stop posting images the agent only looked at when it stays silent
- [#209757](https://github.com/openclaw/openclaw/pull/209757) fix(worktrees): speed up capacity cleanup on busy repositories
- [#209741](https://github.com/openclaw/openclaw/pull/209741) test(state): cover historical mixed-file upgrade replay
- [#207805](https://github.com/openclaw/openclaw/pull/207805) test(reply): remove unused Slack context fixture default
- [#209758](https://github.com/openclaw/openclaw/pull/209758) docs: add 2026.11.13 patch release notes
- [#209719](https://github.com/openclaw/openclaw/pull/209719) fix(update): remove published releases when preparation fails
- [#209761](https://github.com/openclaw/openclaw/pull/209761) chore(ui): refresh control ui locales
- [#209722](https://github.com/openclaw/openclaw/pull/209722) fix(feishu): keep native topic-group conversations in one session
- [#207807](https://github.com/openclaw/openclaw/pull/207807) test(reply): remove unused inline tool fixture fallback
- [#209746](https://github.com/openclaw/openclaw/pull/209746) fix(ci): isolate cached composer geometry from Talk readiness
- [#209744](https://github.com/openclaw/openclaw/pull/209744) chore(ui): refresh control ui locales
- [#209734](https://github.com/openclaw/openclaw/pull/209734) perf(ci): skip lint graphs for unshared test changes
- [#207784](https://github.com/openclaw/openclaw/pull/207784) feat: link chat accounts to people when approving DM access or setting up your operator account
- [#207777](https://github.com/openclaw/openclaw/pull/207777) feat: let channel plugins map a user ID to a direct-message target
- [#207810](https://github.com/openclaw/openclaw/pull/207810) test(reply): remove unused metadata table options
- [#209738](https://github.com/openclaw/openclaw/pull/209738) fix(knip): model abort.runtime's lazy-loaded reply dispatch consumer
- [#209736](https://github.com/openclaw/openclaw/pull/209736) improve(ci): avoid repeated test inventory scans
- [#204683](https://github.com/openclaw/openclaw/pull/204683) fix(talk): apply Talk thinking level and Fast mode to STT/TTS replies
- [#206160](https://github.com/openclaw/openclaw/pull/206160) fix: let CLI onboarding retry a saved sign-in with another model
- [#207798](https://github.com/openclaw/openclaw/pull/207798) refactor: share inbox notification content across delivery routes
- [#207814](https://github.com/openclaw/openclaw/pull/207814) test(reply): remove unused usage bar alias fixture
- [#209450](https://github.com/openclaw/openclaw/pull/209450) fix(update): refuse unidentified cross-account systemd wrappers
- [#209726](https://github.com/openclaw/openclaw/pull/209726) fix(reef): show network causes when friend reconciliation fails
- [#207818](https://github.com/openclaw/openclaw/pull/207818) test(commands): remove unused ACP fixture default
- [#209729](https://github.com/openclaw/openclaw/pull/209729) fix(ci): accept wrapped composer actions in layout checks
- [#209720](https://github.com/openclaw/openclaw/pull/209720) fix: unpin conversations moved into a sidebar group from the menu
- [#209715](https://github.com/openclaw/openclaw/pull/209715) fix(agents): attach an image named by its path and file URL once
- [#207821](https://github.com/openclaw/openclaw/pull/207821) test(doctor): remove unused bootstrap fixture default
- [#209710](https://github.com/openclaw/openclaw/pull/209710) improve(ci): speed up browser test selection
- [#207825](https://github.com/openclaw/openclaw/pull/207825) test(doctor): remove unused migration fixture default
- [#209633](https://github.com/openclaw/openclaw/pull/209633) improve: render Markdown in user question prompts
- [#207826](https://github.com/openclaw/openclaw/pull/207826) test(doctor): remove unused model fixture default
- [#209707](https://github.com/openclaw/openclaw/pull/209707) fix(crabbox): report shorter worker leases at startup
- [#209708](https://github.com/openclaw/openclaw/pull/209708) chore(i18n): refresh native locales
- [#209684](https://github.com/openclaw/openclaw/pull/209684) fix: unblock core lint for chat dictation tests
- [#209709](https://github.com/openclaw/openclaw/pull/209709) perf(ci): build each runtime test graph once
- [#209702](https://github.com/openclaw/openclaw/pull/209702) fix: keep Template previews readable in chat and on phones
- [#207831](https://github.com/openclaw/openclaw/pull/207831) test(doctor): remove unused provider fixture default
- [#209700](https://github.com/openclaw/openclaw/pull/209700) fix(ci): keep scheduled coverage checks within timeout
- [#209660](https://github.com/openclaw/openclaw/pull/209660) fix: say what a Stop actually stopped
- [#209696](https://github.com/openclaw/openclaw/pull/209696) docs: let Template examples inherit host tools
- [#209686](https://github.com/openclaw/openclaw/pull/209686) perf(ci): skip property names in database reference checks
- [#207833](https://github.com/openclaw/openclaw/pull/207833) test(doctor): remove unused proxy fixture default

#### 🐛 New Issues
- [#209690](https://github.com/openclaw/openclaw/issues/209690) [Bug]: WhatsApp channel permanently down with 405 (client_too_old) after a WhatsApp version cutoff — version is resolved from Baileys master, not web.whatsapp.com `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬9
- [#209350](https://github.com/openclaw/openclaw/issues/209350) Gateway leaks chrome-devtools-mcp child process trees under service-child-group-anchor.js (564 tasks, 10.3 GiB peak RAM) `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬8
- [#209349](https://github.com/openclaw/openclaw/issues/209349) Gateway main-thread stalls in findPluginCapturedPackage/isCapturedPathInside and 19s freeze during Google OAuth / plugin reload `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:crash-loop` 💬8
- [#209499](https://github.com/openclaw/openclaw/issues/209499) Bug: system helper hangs through Codex tool bridge (930s RPC timeout; exact config command also affected) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬6
- [#209888](https://github.com/openclaw/openclaw/issues/209888) Background automation results poison session context: `openclawModelPlacement` is never persisted, so every automation result is treated as an unplaced `pending` payload `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬5
- [#209460](https://github.com/openclaw/openclaw/issues/209460) [Bug]: openclaw update to 2026.11.12 leaves openclaw-node.service bypassing the node launcher (node auto-update unavailable) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#209461](https://github.com/openclaw/openclaw/issues/209461) [Bug]: openclaw node stop throws ERR_MODULE_NOT_FOUND in shutdown cleanup hooks after in-place npm openclaw update `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬4
- [#209212](https://github.com/openclaw/openclaw/issues/209212) [Docs Bug]: Memory provenance docs don't say which routes mark a curated-memory write untrusted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬4
- [#209694](https://github.com/openclaw/openclaw/issues/209694) [Bug]: Image token estimate (2000 x 1.2 per screenshot) makes V2 compaction fail silently and triggers false precheck overflow on ChatGPT route `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#209737](https://github.com/openclaw/openclaw/issues/209737) [Bug]: Publication Git path probes interpret `git rev-parse --git-path` results three different ways `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:not-repro-on-main` 💬3
- [#209804](https://github.com/openclaw/openclaw/issues/209804) Utility completions always send thinking "off", so a utility model without an "off" level (openai/gpt-6-luna) is refused on every call `P2` `clawsweeper:needs-info` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬3
- [#209791](https://github.com/openclaw/openclaw/issues/209791) [Bug]: models status reports missing Codex runtime auth and requires an API key while OAuth chat works `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:auth-provider` 💬3
- [#209728](https://github.com/openclaw/openclaw/issues/209728) [Bug]: Saving a Gemini API key after a Google AI Ultra plan sign-in writes a key-first auth order, and plan models then bill the key with no notice `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#209663](https://github.com/openclaw/openclaw/issues/209663) [Bug]: Codex app-server turn continues after a confirmed final message-tool source reply and posts a second reworded reply `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬3
- [#209249](https://github.com/openclaw/openclaw/issues/209249) Mid-turn context maintenance rebuilds session history and re-serializes assistant tool-call blocks, invalidating provider prompt-cache prefixes (changed id/name/arguments) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬3
- [#209231](https://github.com/openclaw/openclaw/issues/209231) [Feature]: Behaviour that builds up across several PRs never gets documented, because PR review and the Docs Agent each see one slice `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬3
- [#209621](https://github.com/openclaw/openclaw/issues/209621) [Bug]: Dashboard current-session agentTurn automation is rejected for missing physical store scope `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬2
- [#209873](https://github.com/openclaw/openclaw/issues/209873) [Bug]: Uninitialized gitlink permanently blocks managed-worktree GC `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#209705](https://github.com/openclaw/openclaw/issues/209705) [Bug]: Update to 2026.11.12 times out on Windows: validation + plugin capture exceeds budget (reproducible) `bug` `bug:crash` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬2
- [#209770](https://github.com/openclaw/openclaw/issues/209770) [Bug]: Control UI: Per-session model override disables fallbacks and aborts long tool runs after 1/8 retries on provider idle timeout `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬2
- [#209745](https://github.com/openclaw/openclaw/issues/209745) Telegram voice preflight resolves media auth in the default agent store, not the routed agent `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#209711](https://github.com/openclaw/openclaw/issues/209711) [Bug]: Sandboxed runs ignore `skills.limits.maxSkillsPromptChars` — skills catalog is rebuilt at the 18,000-char default `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#209735](https://github.com/openclaw/openclaw/issues/209735) Control UI cannot boot in 2026.11.11–2026.11.13: published tarballs omit all shared `_N…js` chunks (1299 dangling imports) 💬2
- [#209717](https://github.com/openclaw/openclaw/issues/209717) [Feature]: Read-only access to an agent's own automations on non-owner turns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#209455](https://github.com/openclaw/openclaw/issues/209455) CLI runner native Read does not record skill usage (skill_usage stays empty) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#209571](https://github.com/openclaw/openclaw/issues/209571) [Bug]: Unquoted workspace-relative MEDIA: paths still split when a directory name contains a space `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#209603](https://github.com/openclaw/openclaw/issues/209603) [Bug]: Choosing a default agent in the Control UI leaves stale legacy default markers, so the config cannot be saved `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#209601](https://github.com/openclaw/openclaw/issues/209601) [Bug]: A rebuilding transcript projection is treated as a model failure and exhausts the fallback models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#209622](https://github.com/openclaw/openclaw/issues/209622) [Tracking]: Forward-port 2026.12.1-beta.3 release-only fixes to main `P3` `issue-rating: 🌊 off-meta tidepool` `impact:other` 💬2
- [#209602](https://github.com/openclaw/openclaw/issues/209602) [Bug]: Agent throws "Agent listener invoked outside active run" for a late event from a finished run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-info` 💬2
- [#209573](https://github.com/openclaw/openclaw/issues/209573) Long-lived session accumulates tens of thousands of active transcript events; per-turn hydration latency grows and /new never reduces it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#209188](https://github.com/openclaw/openclaw/issues/209188) [Bug]: Claude CLI loopback grant drops external_user input provenance, so plugin tool factories cannot prove a direct owner turn `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#209201](https://github.com/openclaw/openclaw/issues/209201) [Bug]: Windows update status hides the active run during SQLite maintenance and tells operators to stop the live owner `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#209484](https://github.com/openclaw/openclaw/issues/209484) Path lookups and edits accept a JSONL line containing two records `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#209303](https://github.com/openclaw/openclaw/issues/209303) Update failure: gateway-recovery-verification (2026.9.8) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` 💬2
- [#209433](https://github.com/openclaw/openclaw/issues/209433) [Bug]: Control UI: Windows MSIX Upgrade Leaves Stale @openclaw/fs-safe (0.26.13) in agent-native Cache, Breaking 2026.11.12 (11085.0) `bug` `regression` `clawsweeper:needs-live-repro` `P0` 💬2
- [#209213](https://github.com/openclaw/openclaw/issues/209213) `sessions delete` reports `deleted` for cold-archived sessions but leaves the cold transcript, its archive row and the archive file behind `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#209339](https://github.com/openclaw/openclaw/issues/209339) [Bug]: MCP server questions never reach Telegram or other chat channels `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#209966](https://github.com/openclaw/openclaw/issues/209966) Discord: channel-edit should support available_tags on forum/media channels `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209968](https://github.com/openclaw/openclaw/issues/209968) [Docs] SQLite maintenance conflates prepared releases with Doctor updates `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209962](https://github.com/openclaw/openclaw/issues/209962) [Bug]: progress card refresh fails with "operator execution authority is no longer active" when the refresh run outlives the invocation authorization `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#209964](https://github.com/openclaw/openclaw/issues/209964) Sandbox maintenance retries a removing Docker registry entry forever when the host has no docker binary `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209960](https://github.com/openclaw/openclaw/issues/209960) [Bug]: progress_card_refresh internal turn rebuilds system prompt with a different tool policy, defeating provider prefix cache in long sessions `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬1
- [#209961](https://github.com/openclaw/openclaw/issues/209961) [Bug]: historyRewrite - assistant tool_call id (content[N].id) changes between consecutive requests, breaking append-only history and prompt caching `bug` `bug:behavior` `P2` `issue-rating: 🦪 silver shellfish` 💬1
- [#209932](https://github.com/openclaw/openclaw/issues/209932) Update failure: gateway-recovery-verification (2026.10.3) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#209920](https://github.com/openclaw/openclaw/issues/209920) [Feature]: Let Ask OpenClaw search the installed docs and read a relevant section `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209921](https://github.com/openclaw/openclaw/issues/209921) [Feature]: Let Ask OpenClaw think harder when it's diagnosing, not when it's chatting `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209883](https://github.com/openclaw/openclaw/issues/209883) Bump cross-spawn to 7.1.x for GHSA-ghv9-86vm-4v8m (critical) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#209748](https://github.com/openclaw/openclaw/issues/209748) [Bug]: A sub-agent’s network-sourced result doesn’t taint the parent turn, so the parent’s MEMORY.md write is recorded trusted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#209907](https://github.com/openclaw/openclaw/issues/209907) [Feature]: Gateway-served, grant-scoped encrypted Matrix room read for external plugins `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209825](https://github.com/openclaw/openclaw/issues/209825) sessions_send: requester repeats an update to the user when the target's answer arrives later `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#209899](https://github.com/openclaw/openclaw/issues/209899) [Bug]: Skill Workshop review is revoked when its source chat's transcript is rewritten (Completed-turn transcript anchor changed) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#209889](https://github.com/openclaw/openclaw/issues/209889) Tools fail with "Gateway requester authority changed" in turns started by `openclaw system event --mode now` `P2` `impact:message-loss` 💬1
- [#209882](https://github.com/openclaw/openclaw/issues/209882) [Feature]: Abort-only authorization for admitted participants in shared channel threads (stop words ignored for non-commands.allowFrom senders) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209884](https://github.com/openclaw/openclaw/issues/209884) [Bug]: Stale version-pinned child process paths break after in-place MSIX update (clawctl isolated-session helper not staged) `bug` `regression` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#209867](https://github.com/openclaw/openclaw/issues/209867) Images fail to load on later turns when the session runs in a worktree `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209855](https://github.com/openclaw/openclaw/issues/209855) docs: add a guide for installing OpenClaw on your own VPS with Hanoo `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#209759](https://github.com/openclaw/openclaw/issues/209759) [Bug]: After a Gateway restart, a chat waiting on a subagent ignores all new messages until the next restart `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#209850](https://github.com/openclaw/openclaw/issues/209850) [Bug]: Plugin WebSocket upgrade disconnects without an HTTP status when the handler throws `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#209848](https://github.com/openclaw/openclaw/issues/209848) openclaw path set: inserting into commented JSONC moves a neighbor's comment onto the new entry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209776](https://github.com/openclaw/openclaw/issues/209776) [Bug]: tool_call fails after the nested tool already ran when the provider's tool-call id exceeds 1,024 chars (parentToolCallId too_big) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209813](https://github.com/openclaw/openclaw/issues/209813) [Feature]: Plugin runtime API to cancel a subagent/ACP run in a session's own controlled subtree `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209767](https://github.com/openclaw/openclaw/issues/209767) Tracker: decide operator authority once, at admission `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:security` 💬1
- [#209810](https://github.com/openclaw/openclaw/issues/209810) fix(reload): deferred plugin reload head-of-line blocks reloadKind=none config changes (e.g. talk.transcription.provider) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#209805](https://github.com/openclaw/openclaw/issues/209805) [Bug]: voice-call restores an ended call as active after a backward clock step `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209799](https://github.com/openclaw/openclaw/issues/209799) Update failure: plugin-target-unavailable (2026.9.4) `P0` `impact:ux-release-blocker` 💬1
- [#209792](https://github.com/openclaw/openclaw/issues/209792) [Bug]: Chat shows the generic failure text while an API key is paused after a billing error `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209773](https://github.com/openclaw/openclaw/issues/209773) [Docs Bug]: Secrets on disk does not list update captures or Doctor pre-migration originals `bug` `docs` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#209755](https://github.com/openclaw/openclaw/issues/209755) [Feature]: Per-skill access control for multi-agent gateways: owner, write and read declared on the skill `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209751](https://github.com/openclaw/openclaw/issues/209751) [Bug]: Discarded web messages stay at the bottom of iOS chat as Not sent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#209747](https://github.com/openclaw/openclaw/issues/209747) [Feature]: Let an operator mark a self-hosted MCP server’s results as local, so they don’t quarantine MEMORY.md and USER.md `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209689](https://github.com/openclaw/openclaw/issues/209689) [Bug]: an image named by both its path and file:// URL is attached to the model twice `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209683](https://github.com/openclaw/openclaw/issues/209683) [Bug]: llm-task ignores its schema on local models, so structured answers come back with the wrong fields `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209703](https://github.com/openclaw/openclaw/issues/209703) `doctor` check `skill-workshop/tool-policy` always fails with "Cannot verify the installed tool authority … Repair the OpenClaw state database" on a healthy state DB (empty `template_installs`, consent snapshot `uninitialized`) `P2` `impact:ux-friction` 💬1
- [#209688](https://github.com/openclaw/openclaw/issues/209688) [Bug]: claude-cli history import duplicates prompts that carry files or images in chat.history `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209692](https://github.com/openclaw/openclaw/issues/209692) [Feature]: Do not ask for node access on desktop app `enhancement` `P3` `impact:ux-friction` 💬1
- [#209679](https://github.com/openclaw/openclaw/issues/209679) [Feature]: Managed llama.cpp runs on the CPU on Linux PCs with an NVIDIA GPU, about 24x slower `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209676](https://github.com/openclaw/openclaw/issues/209676) backup create: hardcoded 10s timeout in SQLite header probe fails on large installs `P2` `impact:other` 💬1
- [#209675](https://github.com/openclaw/openclaw/issues/209675) Expose structured cron failure information to message_sending hooks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209530](https://github.com/openclaw/openclaw/issues/209530) CLI backend multi-account failover: make rate-limit profile rotation depth configurable and classify session-limit messages as rate limits `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209388](https://github.com/openclaw/openclaw/issues/209388) [Bug]: Not installing on Android 10 `bug` `bug:crash` `P2` `impact:ux-friction` 💬1
- [#209593](https://github.com/openclaw/openclaw/issues/209593) [Bug]: Cron trigger timeout hides whether exec was waiting for approval `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209649](https://github.com/openclaw/openclaw/issues/209649) Settings → Models: show local runtimes alongside remote providers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#209642](https://github.com/openclaw/openclaw/issues/209642) Discord progress draft hidden on non-mentioned turns: progressRequiresReply drops all progress when silentReply.group=allow makes the reply optional `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209230](https://github.com/openclaw/openclaw/issues/209230) [Bug]: Reading back a memory note recorded untrusted doesn't taint the turn, so its text can be written into MEMORY.md as trusted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209623](https://github.com/openclaw/openclaw/issues/209623) [Bug]: Ollama base URL policy still allows metadata and link-local hosts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209617](https://github.com/openclaw/openclaw/issues/209617) [Bug]: Hosted model catalog refresh can reject an in-flight explicit Codex selection `P2` `clawsweeper:needs-live-repro` `impact:auth-provider` `issue-rating: 🐚 platinum hermit` 💬1
- [#209620](https://github.com/openclaw/openclaw/issues/209620) [Release]: Bind gbrain npm trusted publishing and investigate ENEEDAUTH deferral `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#209618](https://github.com/openclaw/openclaw/issues/209618) [CI]: macOS bundled-app recovery proof fails on unsupported application AX role `P2` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#209619](https://github.com/openclaw/openclaw/issues/209619) [CI]: Native session-event watcher proof saves reply markers one character short `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#209560](https://github.com/openclaw/openclaw/issues/209560) [Bug]: Control UI reprojects unchanged off-page session pins on sidebar refresh `bug` `no-stale` `regression` `P2` 💬1
- [#209610](https://github.com/openclaw/openclaw/issues/209610) logging.level hot reload only reaches the main logger instance; spawned module copies (gateway/scheduler sqlite-wal ticks) keep the startup level `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#209611](https://github.com/openclaw/openclaw/issues/209611) Cloud-to-Gateway move stays in draining after Retry move reports a disconnected worker supervisor `bug` `P1` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#209607](https://github.com/openclaw/openclaw/issues/209607) [Bug]: openclaw@2026.11.12 depends on unpublished @openclaw/ai@2026.11.12 `bug` `regression` 💬1
- [#209451](https://github.com/openclaw/openclaw/issues/209451) CLI runner MCP loopback bridge does not pass skillUsagePaths, so skill_usage is never written `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#209598](https://github.com/openclaw/openclaw/issues/209598) [Bug]: Z.AI plan-window 429 with no message body is retried as a short rate limit, delaying the fallback `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209589](https://github.com/openclaw/openclaw/issues/209589) [Bug]: Signing in again to the same account stops every automation that uses it `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#209581](https://github.com/openclaw/openclaw/issues/209581) [Bug]: An automation whose account is refused runs on a fallback model and reports success, with no alert `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#209580](https://github.com/openclaw/openclaw/issues/209580) [Bug]: Moving OpenClaw's data folder makes every automation refuse its account as "signed in again or replaced" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#209578](https://github.com/openclaw/openclaw/issues/209578) Control UI: app-sidebar batch-archive test and session group/rename identity e2e fail on main `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#209565](https://github.com/openclaw/openclaw/issues/209565) Red main: check-lint (test-ios-shell-gateway curly) and ui-chat test types `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#209561](https://github.com/openclaw/openclaw/issues/209561) cp on live SQLite databases under running gateway silently corrupts the DB and takes down the gateway — no warning, no safeguard, openclaw backup sqlite create not surfaced `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209558](https://github.com/openclaw/openclaw/issues/209558) Keep Show more scoped to its group in the My sessions sidebar `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` 💬1
- [#209562](https://github.com/openclaw/openclaw/issues/209562) Expired questions visible in Windows Companion are missing from the web chat view `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#209559](https://github.com/openclaw/openclaw/issues/209559) [Feature]: Compact automations and message tool definitions, or per-deployment action selection `P2` `impact:other` 💬1
- [#209551](https://github.com/openclaw/openclaw/issues/209551) openclaw memory rebuild blocked indefinitely by stale workspace lock with expires_at = NULL 💬1
- [#209543](https://github.com/openclaw/openclaw/issues/209543) Backport #198426 (claude-cli warm-session "Native tool authority capture" fix) to extended-stable 2026.10.x `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#209544](https://github.com/openclaw/openclaw/issues/209544) [Bug]: Cron scheduler actor silently drops all tick/refresh commands after a state-worker abort; main thread never restarts it `P1` `impact:other` 💬1
- [#209431](https://github.com/openclaw/openclaw/issues/209431) [Bug]: Claude CLI re-caches ~17.5k tokens on every message another session sends into a chat (tool definitions change) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#209495](https://github.com/openclaw/openclaw/issues/209495) [Bug]: Realtime Voice settings show Grok and provider defaults when no provider is configured `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#209487](https://github.com/openclaw/openclaw/issues/209487) command-palette-avatars e2e expects result href without the #hit fragment added in #208832 `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#209462](https://github.com/openclaw/openclaw/issues/209462) [Bug]: openclaw update failure triage suggestedCommands references a different failure JSON UUID than the saved file 💬1
- [#209444](https://github.com/openclaw/openclaw/issues/209444) [Bug]: Bundled plugin keeps a path install record into a deleted OpenClaw tree, and no command clears it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#209417](https://github.com/openclaw/openclaw/issues/209417) Update failure: update (2026.11.3) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬1
- [#209419](https://github.com/openclaw/openclaw/issues/209419) [Docs Bug]: Venice provider page shows API keys as vapi_xxxx, but Venice keys don't start with vapi_ `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209385](https://github.com/openclaw/openclaw/issues/209385) infer model run --gateway: hard-coded 120 s timeout, no --timeout flag (Gateway keeps generating after client gives up) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#209373](https://github.com/openclaw/openclaw/issues/209373) [Feature]: Wear OS launch target that starts dictation directly `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#209362](https://github.com/openclaw/openclaw/issues/209362) [Feature]: WhatsApp: expose outbound delivery/read receipts to plugins (message_status hook) `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#209352](https://github.com/openclaw/openclaw/issues/209352) [Bug]: The role summary incorrectly says administrators can’t see other people’s sessions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209354](https://github.com/openclaw/openclaw/issues/209354) [Bug]: The role summary says a read-only role can work in other people’s sessions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209299](https://github.com/openclaw/openclaw/issues/209299) [Bug]: Deleting one native-harness session makes Codex turns in other sessions fail with "Plugin state authority is unavailable" `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209300](https://github.com/openclaw/openclaw/issues/209300) [Docs Bug]: Progress-drafts guide names superseded utility models for OpenAI and Anthropic `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209268](https://github.com/openclaw/openclaw/issues/209268) Extend PostgreSQL qualification to PostgreSQL 19 and common session poolers `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#209294](https://github.com/openclaw/openclaw/issues/209294) [Bug]: `bug` `regression` `P0` `impact:ux-release-blocker` 💬1
- [#209202](https://github.com/openclaw/openclaw/issues/209202) [Bug]: Codex watchdog kills browser calls at their own timeoutMs, before the browser can return `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#209246](https://github.com/openclaw/openclaw/issues/209246) [Feature]: Let audio-capable reply models hear inbound voice notes (keep the transcript alongside) `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#209229](https://github.com/openclaw/openclaw/issues/209229) [Bug]: Provider-side web search results don't mark the turn as network content, so a memory write after them is recorded trusted `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#209187](https://github.com/openclaw/openclaw/issues/209187) Usage footer: include response time in full footer / add ms-aware duration verb (durms) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1

#### 🔒 Closed Issues
- [#209690](https://github.com/openclaw/openclaw/issues/209690) [Bug]: WhatsApp channel permanently down with 405 (client_too_old) after a WhatsApp version cutoff — version is resolved from Baileys master, not web.whatsapp.com
- [#209350](https://github.com/openclaw/openclaw/issues/209350) Gateway leaks chrome-devtools-mcp child process trees under service-child-group-anchor.js (564 tasks, 10.3 GiB peak RAM)
- [#166004](https://github.com/openclaw/openclaw/issues/166004) Windows: scheduled-task Gateway service won't start (readiness timeout / state-dir ownership); 2026.9.8 update rolls back with doctor-failed
- [#192252](https://github.com/openclaw/openclaw/issues/192252) [Bug]: Delayed model selection in a new Android app chat
- [#192882](https://github.com/openclaw/openclaw/issues/192882) update repair / doctor --fix permanently refused on macOS 15.x: new service-membership check requires ps "resource coalition" which old macOS does not support
- [#192749](https://github.com/openclaw/openclaw/issues/192749) Upgrade 2026.5.27 → 2026.10.10 fails mid-migration chain; doctor cannot create a recovery snapshot before mutating production state
- [#192593](https://github.com/openclaw/openclaw/issues/192593) [Bug]: Subagent completion delivered into a finalizing turn (tools disallowed) cannot dispatch follow-up work — orchestration chain stalls until user wakes the session
- [#192256](https://github.com/openclaw/openclaw/issues/192256) [Bug]: Android new-chat plus button opens an existing chat instead
- [#135364](https://github.com/openclaw/openclaw/issues/135364) claude-cli: raw tool-protocol leak in assistant text fails the whole turn with next=none, though the leak's boundaries are already known
- [#192175](https://github.com/openclaw/openclaw/issues/192175) [Bug]: 2026.10.10 crabbox setupEnv->setupSecrets migration impossible for OPENCLAW_* names; no supported way to deliver a Tailscale auth key to cloud workers
- [#191309](https://github.com/openclaw/openclaw/issues/191309) Control UI sidebar drops the device link after a node session is auto-titled
- [#187011](https://github.com/openclaw/openclaw/issues/187011) [Feature]: Fallback notice should name each failed model, not just the first
- [#199559](https://github.com/openclaw/openclaw/issues/199559) Update failure: doctor-failed (2026.11.5-beta.3): snapshot preflight passes, then read-only worker ENOSPC on tmpfs TMPDIR
- [#193252](https://github.com/openclaw/openclaw/issues/193252) [Bug]: Sandboxed agent file delivery fails: all four Markdown deliverables show File not found
- [#191960](https://github.com/openclaw/openclaw/issues/191960) [Bug]: tools.alsoAllow cannot enable the pdf tool: optional tool factories are gated by the bare profile policy
- [#191705](https://github.com/openclaw/openclaw/issues/191705) Slow SQLite write lock (30-43s) under database.domain.execute; logs cannot identify culprit SQL
- [#191429](https://github.com/openclaw/openclaw/issues/191429) macOS: LaunchAgent Gateway silently fails LAN connections (EHOSTUNREACH) until its node binary has Local Network permission; doctor and docs never say so
- [#190979](https://github.com/openclaw/openclaw/issues/190979) [Bug]: Android app rejects .json (and any text/plain, YAML, XML, ZIP) attachments: hardcoded document MIME allowlist
- [#188113](https://github.com/openclaw/openclaw/issues/188113) [Feature]: Discord per-channel option to ignore @everyone/@here for requireMention (fresh request after #91415)
- [#187368](https://github.com/openclaw/openclaw/issues/187368) [Feature]: Provider-neutral finite-input realtime transcription for plugins
- [#186945](https://github.com/openclaw/openclaw/issues/186945) [Feature]: Plugin-registered model providers should show their plugin icon in the model picker, provider cards and Connect a provider
- [#193171](https://github.com/openclaw/openclaw/issues/193171) [Bug]: Gateway startup fails on every host reboot when third-party tooling writes retired config keys (meta.lastTouchedAt, gateway.controlUi.allowInsecureAuth); retired-key stripping only runs in doctor, not at config load
- [#193120](https://github.com/openclaw/openclaw/issues/193120) [2026.10.10] doctor --fix hangs indefinitely after "Doctor complete" — maintenance release() never settles
- [#193113](https://github.com/openclaw/openclaw/issues/193113) [Feature]: Open the matching chat when tapping an iOS push notification
- [#192894](https://github.com/openclaw/openclaw/issues/192894) plugin-sdk: let a provider's `createStreamFn` dispatch through another provider's resolved model and stream
- [#209460](https://github.com/openclaw/openclaw/issues/209460) [Bug]: openclaw update to 2026.11.12 leaves openclaw-node.service bypassing the node launcher (node auto-update unavailable)
- [#192886](https://github.com/openclaw/openclaw/issues/192886) Proposal: durable recovery for stale Codex thread claims
- [#192860](https://github.com/openclaw/openclaw/issues/192860) Update failure: candidate-state-snapshot (2026.10.10-beta.5)
- [#192650](https://github.com/openclaw/openclaw/issues/192650) Update failure: clean-check (2026.10.10)
- [#192649](https://github.com/openclaw/openclaw/issues/192649) Fast mode can't be enabled for an Anthropic provider behind a trusted proxy (custom baseUrl); add compat.supportsFastMode opt-in
- [#192595](https://github.com/openclaw/openclaw/issues/192595) [Bug]: Subagent settle wake rejects with UNAVAILABLE during plugin replacement without a successful retry
- [#192594](https://github.com/openclaw/openclaw/issues/192594) [Bug]: 2026.10.10 gateway steady ~45% CPU — uncached safeRealpathSync readlink storm + constant V8 concurrent marking (follow-up to #119440)
- [#192523](https://github.com/openclaw/openclaw/issues/192523) [Feature]: Show Z.AI (GLM) prepaid balance and Coding Plan quota in usage surfaces
- [#192506](https://github.com/openclaw/openclaw/issues/192506) [Bug]: First Gateway boot after 2026.10.10 upgrade 400s every DeepSeek tool-call turn (reasoning_text); a later restart resolves it
- [#192322](https://github.com/openclaw/openclaw/issues/192322) [Feature]: accept prompt_cache_key on /v1/responses so per-request sessions can share prompt cache
- [#192090](https://github.com/openclaw/openclaw/issues/192090) [Perf]: Gateway cold start on a used state directory spends ~10 s in `config.auth` and ~4 s in `sessions.admission` (vs ~4.5 s / 0.1 s on fresh state)
- [#138444](https://github.com/openclaw/openclaw/issues/138444) [Bug]: A disabled auth profile makes the Claude CLI native-auth fallback unreachable — a skipped profile tier never sets priorProfileAttempted
- [#192229](https://github.com/openclaw/openclaw/issues/192229) [Bug]: Ollama thinking levels from /api/show (#168166) don't apply to explicitly configured models; High/Max/Ultra still send "high", xhigh refused (2026.10.10)
- [#192188](https://github.com/openclaw/openclaw/issues/192188) [Bug]: an unanswerable turn on /v1/responses is finalized `completed` with empty output, and the finalization line names only a redacted sessionId
- [#192120](https://github.com/openclaw/openclaw/issues/192120) cron: one-shot deleteAfterRun consumes the job even when every attempt dies on a provider transport error before the payload runs
- [#192025](https://github.com/openclaw/openclaw/issues/192025) [Bug]: Windows: PowerShell console windows flash on the desktop from console-less helpers (Scheduled Task probe, exec)
- [#191948](https://github.com/openclaw/openclaw/issues/191948) Update failure: gateway-recovery-verification (2026.10.10)
- [#191697](https://github.com/openclaw/openclaw/issues/191697) Update failure: retired-state-format (2026.10.2)
- [#191672](https://github.com/openclaw/openclaw/issues/191672) [Feature]: Dashboard widgets need stable anchoring across releases and a refresh contract (they drift/refactor with updates and never self-update)
- [#191566](https://github.com/openclaw/openclaw/issues/191566) [Bug]: inbound turns to plugin-bound conversations refused by SessionCanonicalKeyMigrationRequiredError; doctor --fix does not repair plugin-binding:* keys
- [#191497](https://github.com/openclaw/openclaw/issues/191497) iPhone HEIC converted via the ffmpeg fallback becomes the first 640×896 grid tile, stretched (model sees a tiny corner of the photo)
- [#191475](https://github.com/openclaw/openclaw/issues/191475) Realtime Talk: idle timeout for realtime relay sessions
- [#191338](https://github.com/openclaw/openclaw/issues/191338) [Feature]: Subagents window should identify the running subagent (agent, model, run) — header shows only the task label
- [#191179](https://github.com/openclaw/openclaw/issues/191179) anthropic, anthropic-vertex: configured params.topP / top_p is never sent (bedrock too)
- [#209461](https://github.com/openclaw/openclaw/issues/209461) [Bug]: openclaw node stop throws ERR_MODULE_NOT_FOUND in shutdown cleanup hooks after in-place npm openclaw update
- [#135510](https://github.com/openclaw/openclaw/issues/135510) In-process Gateway tool dispatch dies for the rest of a CLI session after a prompt-tools resume; identical call succeeds from a fresh run against the same never-restarted Gateway
- [#209212](https://github.com/openclaw/openclaw/issues/209212) [Docs Bug]: Memory provenance docs don't say which routes mark a curated-memory write untrusted
- [#193243](https://github.com/openclaw/openclaw/issues/193243) [Bug]: Zen model-access refusals suppress healthy configured siblings
- [#193221](https://github.com/openclaw/openclaw/issues/193221) [Feature]: List and read session workspace files from the CLI (sessions files)
- [#193168](https://github.com/openclaw/openclaw/issues/193168) [Feature]: Inspect the root memory selection recorded for a run
- [#193167](https://github.com/openclaw/openclaw/issues/193167) [Feature]: Forward existing Discord messages as native snapshots
- [#193140](https://github.com/openclaw/openclaw/issues/193140) [Bug]: Feishu inline quotes in ordinary groups force topic replies
- [#193087](https://github.com/openclaw/openclaw/issues/193087) Evidence request: @openclaw/discord@2026.10.1 publication manifest and bundled-code notices
- [#192987](https://github.com/openclaw/openclaw/issues/192987) [Feature]: Expose read-only command-surface diagnostics for a connected node
- [#208770](https://github.com/openclaw/openclaw/issues/208770) [Bug]: One tools.deny entry makes Codex send every OpenClaw tool inline, exceeding the request size limit
- [#209737](https://github.com/openclaw/openclaw/issues/209737) [Bug]: Publication Git path probes interpret `git rev-parse --git-path` results three different ways
- [#192891](https://github.com/openclaw/openclaw/issues/192891) Add end-of-reply chips for summarize and close
- [#192889](https://github.com/openclaw/openclaw/issues/192889) Composer ghost text cannot be accepted with Right arrow or a click at the end
- [#192878](https://github.com/openclaw/openclaw/issues/192878) [Bug]: stream schedules trim meaningful regex whitespace, causing false matches and rejecting valid patterns
- [#192864](https://github.com/openclaw/openclaw/issues/192864) [Bug]: Detailed Slack progress cards interpret literal filename characters as formatting
- [#192835](https://github.com/openclaw/openclaw/issues/192835) [Bug]: OpenRouter routing variants lose base catalog capabilities
- [#192819](https://github.com/openclaw/openclaw/issues/192819) [Feature]: Android: unify new chat button styling with web highlighted plus
- [#192785](https://github.com/openclaw/openclaw/issues/192785) [Bug]: "reaps terminal children" test fails on macOS when its writer leaves the process group
- [#192712](https://github.com/openclaw/openclaw/issues/192712) [Feature]: Explain the effective tool set for a session from the CLI (agents tools)
- [#192676](https://github.com/openclaw/openclaw/issues/192676) skill-creator skill documents retired proposal/apply workflow; skill_workshop applies immediately
- [#192657](https://github.com/openclaw/openclaw/issues/192657) [Feature]: Let the system agent report backup status (backup_status)
- [#192651](https://github.com/openclaw/openclaw/issues/192651) Bug: /update emits false no-reply warning after Gateway acknowledgement
- [#192640](https://github.com/openclaw/openclaw/issues/192640) [Feature Request]: Submit MCP Relay to the official ChatGPT Plugin Directory (including Plus access)
- [#192616](https://github.com/openclaw/openclaw/issues/192616) [Feature]: Show per-session token and cost usage from the CLI (sessions usage)
- [#192610](https://github.com/openclaw/openclaw/issues/192610) Mattermost: support thread-bound sub-agent sessions (sessions_spawn thread: true)
- [#192518](https://github.com/openclaw/openclaw/issues/192518) Subagent completion is lost for CLI-backed parents: dead-letter before execution, and blocked completions no longer reach the parent
- [#192497](https://github.com/openclaw/openclaw/issues/192497) Update failure: reconcile:abandoned (2026.10.5)
- [#192486](https://github.com/openclaw/openclaw/issues/192486) Update failure: finalize:doctor (2026.9.5)
- [#192402](https://github.com/openclaw/openclaw/issues/192402) [Bug]: Stable Docker images still can't run the SQLite NOCOW repair on btrfs (#176595 trixie fix is only on main)
- [#192330](https://github.com/openclaw/openclaw/issues/192330) [Feature]: Workboard cards have no due date and edited events carry no before/after values, so a slipped deadline cannot be reconstructed
- [#192300](https://github.com/openclaw/openclaw/issues/192300) [Bug]: Intermittent authenticated history and health stalls on 2026.9.6
- [#192268](https://github.com/openclaw/openclaw/issues/192268) [Bug]: Missing MCP tools go unreported during embedded turns when OAuth authorization is required
- [#192157](https://github.com/openclaw/openclaw/issues/192157) [Feature]: Telegram rich messages: honor `<table compact>` (Bot API 10.3 `is_compact`, smaller cell padding)
- [#192156](https://github.com/openclaw/openclaw/issues/192156) [Feature]: Telegram rich messages: send authored `<blockquote expandable>` as a Bot API 10.3 expandable quote
- [#192124](https://github.com/openclaw/openclaw/issues/192124) [Bug]: Manual /compact of a large claude-cli session is killed at the 180 s compaction window although Claude Code finishes in ~226 s (766k tokens) and emits no progress signal
- [#192105](https://github.com/openclaw/openclaw/issues/192105) Control UI: Enter never submits in composer (only the send button works)
- [#192041](https://github.com/openclaw/openclaw/issues/192041) fix(sandbox): remote-shell file paths are trimmed, addressing literal files as their siblings
- [#191987](https://github.com/openclaw/openclaw/issues/191987) Feature: support Anthropic message threads (beta message-threads-2026-08-12) in the Anthropic provider
- [#191936](https://github.com/openclaw/openclaw/issues/191936) [Feature]: Expose the inference account in the Automations model picker
- [#191889](https://github.com/openclaw/openclaw/issues/191889) config unset leaves empty parent objects in the config file
- [#191785](https://github.com/openclaw/openclaw/issues/191785) [Bug]: Channels built with the async approval factories drop nativeApprovals from the agent Runtime capabilities
- [#191730](https://github.com/openclaw/openclaw/issues/191730) Agent-initiated Discord task handoff to an ordinary thread session
- [#191679](https://github.com/openclaw/openclaw/issues/191679) [Bug]: Envelope timestamps one hour behind on America/Vancouver host after BC stopped DST (cron correct)
- [#191657](https://github.com/openclaw/openclaw/issues/191657) [Bug]: Android chat: parallel Claude CLI tool calls cannot be opened and their results appear in separate tool groups
- [#191629](https://github.com/openclaw/openclaw/issues/191629) [Bug]: Finalized Talk speech can hide an expired idle reset before the consult
- [#191605](https://github.com/openclaw/openclaw/issues/191605) [Feature]: Android Gateway-owned pending inputs and receipt-aware send recovery
- [#191596](https://github.com/openclaw/openclaw/issues/191596) [Feature]: Android cursor-aware history and stable reading position
- [#191489](https://github.com/openclaw/openclaw/issues/191489) [Feature]: iOS app icon unread badge for new agent messages
- [#191485](https://github.com/openclaw/openclaw/issues/191485) [Feature]: Keep absolute workspace paths out of the cached system-prompt prefix so agents with the same instructions can share a prompt cache
- [#191455](https://github.com/openclaw/openclaw/issues/191455) [Feature]: Owner-supported reversible model and thinking selection with native CAS
- [#191342](https://github.com/openclaw/openclaw/issues/191342) Feature: adjust answer length and wording in Control UI without changing history
- [#191299](https://github.com/openclaw/openclaw/issues/191299) [Feature]: Name the model in the connection-failure reply
- [#191163](https://github.com/openclaw/openclaw/issues/191163) [Feature]: Add Fortytwo to the external provider catalog
- [#191142](https://github.com/openclaw/openclaw/issues/191142) fix: Stop leaves guest PR base acquisition running until timeout
- [#191109](https://github.com/openclaw/openclaw/issues/191109) [Feature]: Realtime voice: let config pass transcription hints (Gemini customVocabulary, OpenAI transcription prompt)
- [#191104](https://github.com/openclaw/openclaw/issues/191104) [Bug]: Prolonged event-loop starvation during multi-agent model publication despite progressing admission
- [#191087](https://github.com/openclaw/openclaw/issues/191087) [Feature]: openclaw logs: add --level minimum-severity filter for tail output
- [#191086](https://github.com/openclaw/openclaw/issues/191086) [Feature]: nodes status/list: add --platform filter alongside --connected
- [#191085](https://github.com/openclaw/openclaw/issues/191085) [Feature]: cron runs: expose --agent and --view (gateway already supports both)
- [#191074](https://github.com/openclaw/openclaw/issues/191074) A per-turn way to remove a tool: `before_prompt_build` can only allow
- [#191040](https://github.com/openclaw/openclaw/issues/191040) [Feature]: Honor configured default agent and delivery binding in /tools/invoke
- [#191004](https://github.com/openclaw/openclaw/issues/191004) [Feature]: Android node: calendar.update and calendar.delete commands
- [#195856](https://github.com/openclaw/openclaw/issues/195856) [Bug]: claude-cli: replies to the user that aren't the run's final are never persisted and vanish when the CLI session rotates (incl. answers from failed runs)
- [#174501](https://github.com/openclaw/openclaw/issues/174501) [Bug]: Incognito session expiry cleanup retries forever at a fixed 60s with no attempt cap, backoff, or give-up signal
- [#197368](https://github.com/openclaw/openclaw/issues/197368) agents.update moves an agent to another billing route without the billingRouteWarnings that config.patch returns
- [#209735](https://github.com/openclaw/openclaw/issues/209735) Control UI cannot boot in 2026.11.11–2026.11.13: published tarballs omit all shared `_N…js` chunks (1299 dangling imports)
- [#209603](https://github.com/openclaw/openclaw/issues/209603) [Bug]: Choosing a default agent in the Control UI leaves stale legacy default markers, so the config cannot be saved
- [#209601](https://github.com/openclaw/openclaw/issues/209601) [Bug]: A rebuilding transcript projection is treated as a model failure and exhausts the fallback models
- [#209602](https://github.com/openclaw/openclaw/issues/209602) [Bug]: Agent throws "Agent listener invoked outside active run" for a late event from a finished run
- [#188084](https://github.com/openclaw/openclaw/issues/188084) [Bug]: Attachment UI tests exit on native data-URL fetch abort in Node 24.22.1
- [#209188](https://github.com/openclaw/openclaw/issues/209188) [Bug]: Claude CLI loopback grant drops external_user input provenance, so plugin tool factories cannot prove a direct owner turn
- [#209201](https://github.com/openclaw/openclaw/issues/209201) [Bug]: Windows update status hides the active run during SQLite maintenance and tells operators to stop the live owner
- [#204639](https://github.com/openclaw/openclaw/issues/204639) [Bug]: Codex harness posts images the agent only inspected, even on NO_REPLY
- [#208756](https://github.com/openclaw/openclaw/issues/208756) [Bug]: claude-cli sessions with >512 allowed tools cannot run node exec ("Session event producer tool surface exceeds the supported bound")
- [#106362](https://github.com/openclaw/openclaw/issues/106362) Control UI: concurrent custom-group creation silently loses one group
- [#187524](https://github.com/openclaw/openclaw/issues/187524) [Bug]: Parent dashboard publishing stops after subagent completion
- [#195643](https://github.com/openclaw/openclaw/issues/195643) Bug: linked WhatsApp administrators lack automation owner authority
- [#200528](https://github.com/openclaw/openclaw/issues/200528) [Bug]: stable owner dropdown resets to the top after scrolling
- [#209044](https://github.com/openclaw/openclaw/issues/209044) State admission refusals all log as StateDatabaseAccessError, hiding maintenance vs schema lock and the holder
- [#195855](https://github.com/openclaw/openclaw/issues/195855) [Bug]: Active Memory misses Portuguese conversation searches and past decisions
- [#168685](https://github.com/openclaw/openclaw/issues/168685) Agent replay: automation results carry job/run provenance that the model cannot see
- [#209889](https://github.com/openclaw/openclaw/issues/209889) Tools fail with "Gateway requester authority changed" in turns started by `openclaw system event --mode now`
- [#209776](https://github.com/openclaw/openclaw/issues/209776) [Bug]: tool_call fails after the nested tool already ran when the provider's tool-call id exceeds 1,024 chars (parentToolCallId too_big)
- [#209799](https://github.com/openclaw/openclaw/issues/209799) Update failure: plugin-target-unavailable (2026.9.4)
- [#209689](https://github.com/openclaw/openclaw/issues/209689) [Bug]: an image named by both its path and file:// URL is attached to the model twice
- [#209703](https://github.com/openclaw/openclaw/issues/209703) `doctor` check `skill-workshop/tool-policy` always fails with "Cannot verify the installed tool authority … Repair the OpenClaw state database" on a healthy state DB (empty `template_installs`, consent snapshot `uninitialized`)
- [#209692](https://github.com/openclaw/openclaw/issues/209692) [Feature]: Do not ask for node access on desktop app
- [#209676](https://github.com/openclaw/openclaw/issues/209676) backup create: hardcoded 10s timeout in SQLite header probe fails on large installs
- [#209560](https://github.com/openclaw/openclaw/issues/209560) [Bug]: Control UI reprojects unchanged off-page session pins on sidebar refresh
- [#204592](https://github.com/openclaw/openclaw/issues/204592) Browser Talk in STT/TTS mode stays silent until the full reply arrives
- [#209607](https://github.com/openclaw/openclaw/issues/209607) [Bug]: openclaw@2026.11.12 depends on unpublished @openclaw/ai@2026.11.12
- [#197995](https://github.com/openclaw/openclaw/issues/197995) [Bug]: Answered Discord history resurfaces when internal turns exhaust the reconciliation lookup
- [#209559](https://github.com/openclaw/openclaw/issues/209559) [Feature]: Compact automations and message tool definitions, or per-deployment action selection
- [#209551](https://github.com/openclaw/openclaw/issues/209551) openclaw memory rebuild blocked indefinitely by stale workspace lock with expires_at = NULL
- [#209544](https://github.com/openclaw/openclaw/issues/209544) [Bug]: Cron scheduler actor silently drops all tick/refresh commands after a state-worker abort; main thread never restarts it
- [#209462](https://github.com/openclaw/openclaw/issues/209462) [Bug]: openclaw update failure triage suggestedCommands references a different failure JSON UUID than the saved file
- [#176944](https://github.com/openclaw/openclaw/issues/176944) [Bug]: A new message waits for background context-engine maintenance that is blocked in a host LLM request
- [#197994](https://github.com/openclaw/openclaw/issues/197994) [Bug]: Recent history re-quotes answered original requests after accepted steering
- [#198189](https://github.com/openclaw/openclaw/issues/198189) [Bug]: Disallowed primary silently switches to expensive catalog model despite fallbacks: []
- [#204368](https://github.com/openclaw/openclaw/issues/204368) OpenAI-compatible speech is unavailable to streaming TTS callers
- [#209268](https://github.com/openclaw/openclaw/issues/209268) Extend PostgreSQL qualification to PostgreSQL 19 and common session poolers
- [#209294](https://github.com/openclaw/openclaw/issues/209294) [Bug]:
- [#209202](https://github.com/openclaw/openclaw/issues/209202) [Bug]: Codex watchdog kills browser calls at their own timeoutMs, before the browser can return
- [#208707](https://github.com/openclaw/openclaw/issues/208707) [Bug]: macOS app update to 2026.11.10 shows "client credentials need recovery" while bundled CLI rejects retired hooks.allowPromptInjection

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 267,413 · **Open issues:** 54,122 · **Last push:** <1h ago

On December 1, 2026, Hermes Agent released canary version v0.23.5 (canary.20261201T024413Z), showcasing improvements over the previous day's release. Noteworthy merged pull requests include a fix that notifies users when a plugin is disabled due to missing Python dependencies (#162349), and a resolution that ensures finished cron runs are recorded even if the process tree has changed (#133407). Users reported new issues, including a significant bug (#162278) where memory operations fail in multiple scenarios before deletion shapes are identified. Additionally, a bug with the WhatsApp bridge (#162378) prevents re-pairing after a sudden failure, indicating ongoing challenges with integrations.

#### 🚀 New Releases
- [canary.20261201T024413Z-v0.23.5](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261201T024413Z-v0.23.5) Hermes Agent canary canary.20261201T024413Z-v0.23.5
- [canary.20261130T232922Z-v0.23.5](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261130T232922Z-v0.23.5) Hermes Agent canary canary.20261130T232922Z-v0.23.5

#### ✅ Merged PRs
- [#162349](https://github.com/NousResearch/hermes-agent/pull/162349) fix(agent): tell the user once when a plugin is off because its Python deps are missing
- [#161835](https://github.com/NousResearch/hermes-agent/pull/161835) fix(cli): a message typed during a long summary stops the old turn and gets answered (salvage #134956)
- [#162156](https://github.com/NousResearch/hermes-agent/pull/162156) fix(backup): a restore never swaps a database out from under a process it could not rule out (salvage #157946)
- [#133407](https://github.com/NousResearch/hermes-agent/pull/133407) fix(cron): a finished run is always recorded, even when the tree moved under the process

#### 🐛 New Issues
- [#162278](https://github.com/NousResearch/hermes-agent/issues/162278) memory(operations=[{action:"patch", old_text:...}]) fails 3 ways before agents find the deletion shape `type/bug` `comp/tools` `comp/plugins` `tool/memory` 💬1
- [#162381](https://github.com/NousResearch/hermes-agent/issues/162381) [Bug]: status report: a gateway whose suspend was refused or cut short reads as asleep for up to a minute `type/bug` `comp/gateway` `P3` 💬1
- [#162378](https://github.com/NousResearch/hermes-agent/issues/162378) [Bug]: Whatsapp bridge suddenly failed and cannot re-pair `type/bug` `comp/gateway` `comp/plugins` `platform/whatsapp` 💬1
- [#161857](https://github.com/NousResearch/hermes-agent/issues/161857) [Bug]: execute_code lists web_search/web_extract as importable when they are deferred, causing ImportError `type/bug` `comp/tools` `tool/web` `tool/code-exec` 💬1
- [#162379](https://github.com/NousResearch/hermes-agent/issues/162379) [Feature]: portable MCP OAuth and safe default policy extension `type/feature` `comp/cli` `tool/mcp` `area/auth`
- [#162374](https://github.com/NousResearch/hermes-agent/issues/162374) [Bug]: Desktop shows old messages at the bottom of a long session after an app restart or `hermes update` `type/bug` `tool/terminal` `P2` `comp/desktop`

#### 🔒 Closed Issues
- [#157356](https://github.com/NousResearch/hermes-agent/issues/157356) Windows: gateway fails with service_identity_unverified because whoami.exe resolves to bundled Git's coreutils whoami
- [#82052](https://github.com/NousResearch/hermes-agent/issues/82052) [Bug]: xAI 403 unauthenticated:bad-credentials is classified non-retryable, so long-lived workers never refresh an expired OAuth access token
- [#18757](https://github.com/NousResearch/hermes-agent/issues/18757) [Bug]: resolve_api_key_provider_credentials() uses os.getenv for base_url_env_var — misses ~/.hermes/.env values
- [#145469](https://github.com/NousResearch/hermes-agent/issues/145469) [Bug]: PM picks the musl target on glibc hosts that have musl-libc installed (PT_INTERP lies past the 8 KiB probe); hermes update then fails
- [#127010](https://github.com/NousResearch/hermes-agent/issues/127010) [Bug]: Snapshot restore on macOS: post-update guard can overwrite a healthy state.db (lock read as corruption, Linux-only holder scan); /snapshot restore rolls back single-use OAuth tokens
- [#98728](https://github.com/NousResearch/hermes-agent/issues/98728) [Bug]: /v1/runs approval transport is bypassed because api_server is classified as unattended
- [#108122](https://github.com/NousResearch/hermes-agent/issues/108122) xai-oauth: stale-token 403 bad-credentials aborts gateway turns (401-gated refresh never fires; cached agent can't adopt same-account rotation)
- [#154960](https://github.com/NousResearch/hermes-agent/issues/154960) perf(tui-gateway): change watcher re-scans the sessions table 3-5x per state.db commit (115 MB/pass via TEXT PK autoindex)
- [#82877](https://github.com/NousResearch/hermes-agent/issues/82877) agent/system_prompt: steer-channel note taught to cron sessions that can never receive a real steer
- [#145759](https://github.com/NousResearch/hermes-agent/issues/145759) [Bug]: Desktop registry REST path keeps minting tickets against a stale gateway endpoint after a restart
- [#138039](https://github.com/NousResearch/hermes-agent/issues/138039) [Bug]: over-cap checkpoint store flattens every project to one snapshot, ignoring max_snapshots (silent /rollback loss; residual of #79334)
- [#162378](https://github.com/NousResearch/hermes-agent/issues/162378) [Bug]: Whatsapp bridge suddenly failed and cannot re-pair
- [#151581](https://github.com/NousResearch/hermes-agent/issues/151581) [Bug]: Windows install fails at "System prerequisites" with "pinned git extracted without git-remote-https" when the profile path has non-ASCII characters
- [#151600](https://github.com/NousResearch/hermes-agent/issues/151600) Windows installer fails with "pinned git extracted without git-remote-https" when user profile path contains non-ASCII characters
- [#140072](https://github.com/NousResearch/hermes-agent/issues/140072) Desktop: WebSocket mint timeout can be mislabeled as expired OAuth session
- [#161857](https://github.com/NousResearch/hermes-agent/issues/161857) [Bug]: execute_code lists web_search/web_extract as importable when they are deferred, causing ImportError
- [#132507](https://github.com/NousResearch/hermes-agent/issues/132507) approval: a plugin-escalated approval with no user present tells the agent to find another route and how to switch approvals to approve
- [#161417](https://github.com/NousResearch/hermes-agent/issues/161417) redact: SendGrid pattern masks Python identifiers like SG.rebound_binding_fields (agents misread code as corrupted)
- [#124782](https://github.com/NousResearch/hermes-agent/issues/124782) credential pool: numeric labels shadow index addressing in auth remove/reset/priority/refresh

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 97,953 · **Open issues:** 11,512 · **Last push:** 1h ago

On December 1, 2026, there were no new releases for vLLM, but several important merged pull requests were made. Notable updates include the addition of a deployment recipe for MiniCPM5-15B-A2.5B, improvements in the Rust frontend for handling metadata in rendering, and a bugfix that restores fp16 dispatch on VSX hardware. Additionally, there is a new request for comments on implementing per-request reproducible inference settings. Other significant issues raised today include a bug related to the API server's handling of requests after receiving a SIGTERM and a regression that causes the Qwen3.5 model to hang at startup with specific configurations.

#### ✅ Merged PRs
- [#70922](https://github.com/vllm-project/vllm/pull/70922) [MyPy] Replace `tools/pre_commit/mypy.py` with the `mirrors-mypy` hook
- [#67686](https://github.com/vllm-project/vllm/pull/67686) [Bugfix][Compile] Keep instances built before support_torch_compile decoration callable
- [#70990](https://github.com/vllm-project/vllm/pull/70990) [Recipe] Add MiniCPM5-15B-A2.5B deployment recipe
- [#68274](https://github.com/vllm-project/vllm/pull/68274) [Feature][Rust Frontend] Support mm_payload "metadata" in render and metadata-only features in generate
- [#67616](https://github.com/vllm-project/vllm/pull/67616) [Bugfix][Rust Frontend] Accept LoRA adapter IDs for tokenization
- [#70295](https://github.com/vllm-project/vllm/pull/70295) [MoE oracle][1/N] Move weight conversion onto the experts classes for the FP8 oracle
- [#68150](https://github.com/vllm-project/vllm/pull/68150) [ROCm][Quantization] Re-quantize block-FP8 MoE experts to int4 on gfx942
- [#70912](https://github.com/vllm-project/vllm/pull/70912) [Doc][Test] Add Azure Blob Storage LoRAResolver example and az:// profiler URI test
- [#62891](https://github.com/vllm-project/vllm/pull/62891) [MyPy][9/N] Parent rollups and enable `tests/`
- [#70459](https://github.com/vllm-project/vllm/pull/70459) [Bugfix][EC] Bound Mooncake control connections and evict disconnected peers
- [#70474](https://github.com/vllm-project/vllm/pull/70474) [LoRA][XPU] Select Triton automatically for batch invariance
- [#70069](https://github.com/vllm-project/vllm/pull/70069) [Bugfix][HARDWARE][POWER] Restore fp16 dispatch on VSX, block it for INT8 W8A8 MoE
- [#68632](https://github.com/vllm-project/vllm/pull/68632) [Bugfix][Quantization][Model] Apply the quantization checkpoint mapper in the DeepSeek-V3.2 MTP loaders
- [#68578](https://github.com/vllm-project/vllm/pull/68578) [RL][Weight Transfer] IPC: sync the trainer before an unpacked send on one rank
- [#70332](https://github.com/vllm-project/vllm/pull/70332) [Rust Frontend] Refuse env-only settings the Rust frontend does not implement
- [#69125](https://github.com/vllm-project/vllm/pull/69125) [Perf][Attention] Enable ShardQ for Hopper native sparse FA3
- [#70836](https://github.com/vllm-project/vllm/pull/70836) [Bugfix][CPU] Allow DeepSeekV3 routing in CPUExpertsMxfp4
- [#70837](https://github.com/vllm-project/vllm/pull/70837) [Bugfix] Include PCP rank in profiler worker names
- [#61735](https://github.com/vllm-project/vllm/pull/61735) [Bugfix] Apply the missing prefill decay step in lightning attention
- [#66041](https://github.com/vllm-project/vllm/pull/66041) [Perf][DSA] Keep ShardQ projections sequence-sharded under SP
- [#70286](https://github.com/vllm-project/vllm/pull/70286) [LoRA] Support a separate slot rank for MoE experts
- [#68320](https://github.com/vllm-project/vllm/pull/68320) [Refactor] Allow worker subclasses to override Triton validation
- [#70963](https://github.com/vllm-project/vllm/pull/70963) [CI][ROCm] Fix mypy in Muse Spark Ulysses tests
- [#70750](https://github.com/vllm-project/vllm/pull/70750) [Perf][Qwen4Exp] Fuse small-M HC up-projection and gate mix in CuTe-DSL
- [#70361](https://github.com/vllm-project/vllm/pull/70361) [Rust Frontend] Support /health_generate
- [#67380](https://github.com/vllm-project/vllm/pull/67380) [ROCm][Muse Spark] Ulysses sequence parallelism for TEP prefill
- [#70786](https://github.com/vllm-project/vllm/pull/70786) [Fast Start] Support DP-shared pinned Qwen4Exp PLE tables in preload daemon
- [#69504](https://github.com/vllm-project/vllm/pull/69504) [Perf][MoE] Cut per-layer host overhead in Humming MoE experts
- [#70662](https://github.com/vllm-project/vllm/pull/70662) [Rust Frontend] Support per-request stream_interval over gRPC
- [#64493](https://github.com/vllm-project/vllm/pull/64493) [Bugfix][Tokenizer] Honor generation controls in DeepSeek V3.2
- [#70534](https://github.com/vllm-project/vllm/pull/70534) [Preload][Refactor] Remove internal peer_cache load format in favor of load_peer_model
- [#70674](https://github.com/vllm-project/vllm/pull/70674) [Rust Frontend] Return weight-version spans over gRPC
- [#70756](https://github.com/vllm-project/vllm/pull/70756) [XPU][CI] Reenable two cases in test_derender_parity for Intel CI

#### 🐛 New Issues
- [#70917](https://github.com/vllm-project/vllm/issues/70917) [RFC]: Per-request reproducible inference (`SamplingParams(reproducible=True)`) `rocm` `quantization` 💬4
- [#70844](https://github.com/vllm-project/vllm/issues/70844) [Bug]: API server keeps accepting requests after SIGTERM and answers them with 500 until engine teardown completes `bug` 💬4
- [#70803](https://github.com/vllm-project/vllm/issues/70803) [Bug]: v0.34.0 regression: Qwen3.5 + `--kv-cache-dtype fp8` hangs at startup in breakable CUDA graph capture (FlashInfer, SM89/L4) 💬4
- [#70950](https://github.com/vllm-project/vllm/issues/70950) [Bug]: [CPU] CVT_FP8_TO_BF16_EXT decodes FP8 E4M3 ±0 as ±2^-7 × scale 💬3
- [#70840](https://github.com/vllm-project/vllm/issues/70840) [Feature]: Per-request image limits to match hosted APIs (decode budget vs --limit-mm-per-prompt, many-image dimension limit, inline size limits) `feature request` 💬3
- [#71044](https://github.com/vllm-project/vllm/issues/71044) [Performance][ROCm] No tuned fused_moe Triton config for E=512,N=2688 on AMD_Instinct_MI350_OAM (NemotronH-3-Super shape) `rocm` 💬2
- [#70927](https://github.com/vllm-project/vllm/issues/70927) [Bug]: Ripple parser: marker mentions still misparsed after #69265 + #69268 (closer or opener quoted in reasoning, call quoted in reasoning, opener on its own line, tags in arguments) `tool-calling` 💬2
- [#70945](https://github.com/vllm-project/vllm/issues/70945) [Feature]: Let callers stop and join the background checkpoint prefetch (`_prefetch_all_checkpoints`) 💬2
- [#70865](https://github.com/vllm-project/vllm/issues/70865) [Bug]: MLA prefill OOM kills the engine on 100k prompts with TP < 8 (Mistral Small 4, 16 x L4) `mistral` 💬2
- [#70953](https://github.com/vllm-project/vllm/issues/70953) [Bug]: TRITON_ATTN has no opt-out for uncalibrated E4M3 query quantization on SM89 (and fp8_e5m2 still fails at startup on main) `quantization` 💬2
- [#70952](https://github.com/vllm-project/vllm/issues/70952) [Bug]: TurboQuant KV cache silently drops ALiBi on BLOOM (and lacks __init__ guards for alibi_slopes / logits_soft_cap) 💬2
- [#70870](https://github.com/vllm-project/vllm/issues/70870) [Bug][torch.compile] Freshly AOT-compiled function keeps the per-call guard check when evaluate_guards is off `torch.compile` 💬2
- [#70817](https://github.com/vllm-project/vllm/issues/70817) [Bug]: Kimi-K3 Python renderer binds tool-result images to the wrong tool call when results arrive out of order `tool-calling` `kimi` 💬2
- [#70861](https://github.com/vllm-project/vllm/issues/70861) [Performance]: TP decode all-reduce on PCIe GPUs without peer access: NCCL picks Tree/Simple (108 us per 8 KB), Ring/LL takes 33 us 💬1
- [#71021](https://github.com/vllm-project/vllm/issues/71021) [Bug]: moe_align_block_size with block_size == 0 hangs the GPU indefinitely (device-side division by zero) `bug` 💬1
- [#71026](https://github.com/vllm-project/vllm/issues/71026) [Bug]: Qwen3.8-27B (qwen3_5, hybrid GDN) greedy decode emits constant repeated garbage on sm120; MTP acceptance stays at 0% `bug` `qwen` `quantization` 💬1
- [#71015](https://github.com/vllm-project/vllm/issues/71015) [Bug]: HYV3 tool parser crashes when tool properties are not a dict `tool-calling` 💬1
- [#70948](https://github.com/vllm-project/vllm/issues/70948) [Tracking] FlashInfer batch-invariant kernels in vLLM, with DeepSeek-V4-Flash as the first end-to-end example `documentation` `deepseek` `batch-invariance` 💬1
- [#71001](https://github.com/vllm-project/vllm/issues/71001) [Bug]: torch.ops._C.selective_scan_fwd crashes with SIGFPE when n_groups == 0 `bug` 💬1
- [#70881](https://github.com/vllm-project/vllm/issues/70881) [Bug]: DeepSeek-V4.1-Flash + DSpark adaptive verification: CUDA illegal memory access in `profile_adaptive_verification` at startup on B200 (v0.34.0) `deepseek` 💬1
- [#70841](https://github.com/vllm-project/vllm/issues/70841) [Bug]: `--enable-ep-weight-filter` skips DSpark draft experts on EP ranks > 0 (filter sized from the target's expert count) 💬1
- [#70846](https://github.com/vllm-project/vllm/issues/70846) [Doc]: wrong pre-built wheel link for ARM-based platform for v0.30.0 and later `documentation` `cpu` 💬1
- [#71047](https://github.com/vllm-project/vllm/issues/71047) [Bug]: FlexAttention direct block mask omits KV blocks needed for mm_prefix_range bidirectional attention
- [#71031](https://github.com/vllm-project/vllm/issues/71031) [Bug]: Hermes streaming tool parser fails to decode JSON-escaped function names `tool-calling`
- [#71030](https://github.com/vllm-project/vllm/issues/71030) [Bug]: FP16 Qwen3.5 / Qwen3.6 (GDN) models fail on CPU with `AssertionError` in `gather_initial_states` since v0.34.0 `bug` `qwen`
- [#71034](https://github.com/vllm-project/vllm/issues/71034) [Doc]: clarify security assumptions for client-provided sampling seeds `documentation`
- [#70885](https://github.com/vllm-project/vllm/issues/70885) [Bug]: Transformers backend breaks transformers models created earlier in the same process ('Qwen2Model' object has no attribute 'do_not_compile') `qwen`
- [#70905](https://github.com/vllm-project/vllm/issues/70905) [Feature]: Azure Blob Storage and Azure Container Registry parity with AWS and GCP
- [#71000](https://github.com/vllm-project/vllm/issues/71000) [Bug]: torch.ops._moe_C MoE ops crash with SIGFPE on empty inputs (hidden_size==0 / num_experts==0) — 4 ops, 3 files `bug`
- [#70980](https://github.com/vllm-project/vllm/issues/70980) [CI Failure]: (BMG) V1 e2e (2 GPUs) test_sharded_sampling.py / oneDNN BF16 FC nondeterminism `intel-gpu` `ci-failure` `batch-invariance`
- [#70969](https://github.com/vllm-project/vllm/issues/70969) [Bug]: Python chat derender drops requested weight_versions
- [#70943](https://github.com/vllm-project/vllm/issues/70943) [Bug]: deepseek-v4-w8a8,vllm,0.23.0,1P1D，服务接收多模态请求导致服务卡死 `bug` `deepseek` `quantization`
- [#70918](https://github.com/vllm-project/vllm/issues/70918) [Bug]: Document VLLM_V1_OUTPUT_PROC_CHUNK_SIZE=1 for the async GRPO vLLM server `bug`
- [#70904](https://github.com/vllm-project/vllm/issues/70904) [Bug]: [Kernel] fused_qk_norm_rope: sticky cudaErrorInvalidValue on empty batch and misaligned address on offset view
- [#70903](https://github.com/vllm-project/vllm/issues/70903) [Bug]: [Kernel] reshape_and_cache / reshape_and_cache_flash: leaves sticky cudaErrorInvalidValue on empty slot_mapping
- [#70892](https://github.com/vllm-project/vllm/issues/70892) [RFC]: Decouple expert-load visibility from EPLB `RFC`
- [#70877](https://github.com/vllm-project/vllm/issues/70877) [Feature]: Configurable JSON separators for `disable_any_whitespace` `structured-output`
- [#70862](https://github.com/vllm-project/vllm/issues/70862) [Bug]: Whisper returns English with HTTP 200 when a German translation is requested
- [#70802](https://github.com/vllm-project/vllm/issues/70802) [Feature]: Let Platform plugins declare non-gated MoE support (is_act_and_mul=False) `tpu` `quantization`

#### 🔒 Closed Issues
- [#49569](https://github.com/vllm-project/vllm/issues/49569) [Feature]: Plan for enabling mypy in tests directory
- [#19623](https://github.com/vllm-project/vllm/issues/19623) [Feature]: Add support for multi-lora and single lora for classification tasks
- [#26533](https://github.com/vllm-project/vllm/issues/26533) [Feature]: Fix all of the mypy check
- [#52568](https://github.com/vllm-project/vllm/issues/52568) [Bug]: Qwen3.5-9B hybrid-GDN + dynamic LoRA on H20 produces NaN output ("!" tokens) for long sequences — punica Triton kernel bug
- [#23719](https://github.com/vllm-project/vllm/issues/23719) [Usage]: CLS Fine-Tuned Model Fails to Launch with Multi-LoRA
- [#60914](https://github.com/vllm-project/vllm/issues/60914) [Bug]: compressed-tensors MXFP4 MoE (`CutlassExpertsMxfp4`) crashes with an illegal memory access on GB200 (SM100) on main
- [#51594](https://github.com/vllm-project/vllm/issues/51594) [Bug]: LoRA lm_head delta is silently dropped from prompt_logprobs
- [#55439](https://github.com/vllm-project/vllm/issues/55439) [Doc]: multi_modal_uuids / per-item uuid caching needs a multi-tenant security note
- [#61730](https://github.com/vllm-project/vllm/issues/61730) [Bug]: `lightning_attention` prefill applies one decay step too few to the stored state (tokens after position 256 wrong, and every token when continuing from a non-zero `kv_history`)
- [#70628](https://github.com/vllm-project/vllm/issues/70628) [Bug]: LoRA on NemotronH latent-MoE projections (fc1_latent_proj / fc2_latent_proj) loads silently and is never applied
- [#51429](https://github.com/vllm-project/vllm/issues/51429) [Bug]: verify_with_parallel_config rejects DCP-over-PCP topologies that ParallelConfig accepts
- [#70885](https://github.com/vllm-project/vllm/issues/70885) [Bug]: Transformers backend breaks transformers models created earlier in the same process ('Qwen2Model' object has no attribute 'do_not_compile')
- [#68273](https://github.com/vllm-project/vllm/issues/68273) [Feature][Rust Frontend]: Support mm_payload "metadata" in render and metadata-only features in generate
- [#67613](https://github.com/vllm-project/vllm/issues/67613) [Bug][Rust Frontend]: Tokenization endpoints return 404 for loaded LoRA adapters
- [#68627](https://github.com/vllm-project/vllm/issues/68627) [Bug]: KeyError loading a w4afp8 checkpoint with --speculative-config.method mtp (MTP loader skips the quantization checkpoint mapper)
- [#70420](https://github.com/vllm-project/vllm/issues/70420) [Bug]: TRITON_MLA returns its decode LSE in bf16, so the decode-context-parallel (DCP) combine loses precision (up to ~2.5% output error)

### SGLang (`sgl-project/sglang`)

**Stars:** 39,252 · **Open issues:** 7,624 · **Last push:** <1h ago

On December 1, 2026, there were no new releases for SGLang, but several significant changes were merged into the codebase. Key updates include the refactoring of NPU operators to route through sgl-kernel-npu, enhancements to the flashinfer-autotune feature that now persist multi-rank tactics, and improved support for deterministic inference on the AMD MI35x architecture. Additionally, various bugs were addressed, including the correction of activation using fused operators in dsv4 and fixing the handling of encoded media in multimodal requests. Among the new issues reported, a notable bug involves the gemma4 reasoning parser, which returns incomplete replies when certain conditions are met, highlighting the need for further investigation.

#### ✅ Merged PRs
- [#53527](https://github.com/sgl-project/sglang/pull/53527) [Refactor] [NPU] operators: Route 33 TorchNPU operators through sgl-kernel-npu
- [#54050](https://github.com/sgl-project/sglang/pull/54050) [Refactor] deepseek: Use native recipe protocol conversion
- [#53116](https://github.com/sgl-project/sglang/pull/53116) [Feat] flashinfer-autotune: Persist multi-rank tactics in per-rank managed v2 stores
- [#54165](https://github.com/sgl-project/sglang/pull/54165) [CI] health-check: Skip the fail-fast check when the API quota is exhausted
- [#54170](https://github.com/sgl-project/sglang/pull/54170) [Fix] tests: Probe the kv_events publisher port with a plain socket
- [#54393](https://github.com/sgl-project/sglang/pull/54393) [CI] [NPU] ascend: Fix multi-node e2e case-name outputs and separate router pods
- [#54044](https://github.com/sgl-project/sglang/pull/54044) [Feat] [AMD] inkling2: Support deterministic inference on MI35x
- [#52937](https://github.com/sgl-project/sglang/pull/52937) [Refactor] speculative: one VerifyStep.run call for the DFlash verify
- [#52933](https://github.com/sgl-project/sglang/pull/52933) [Refactor] speculative: one VerifyStep.run call for the tree verifies (EAGLE, NGRAM)
- [#52984](https://github.com/sgl-project/sglang/pull/52984) [Fix] multimodal: Account for encoded media across request inputs
- [#53681](https://github.com/sgl-project/sglang/pull/53681) [Fix] dsv4: Activation uses fused operators & adapt pp enable using mooncake
- [#54151](https://github.com/sgl-project/sglang/pull/54151) [Chore] [AMD] docker: Build Triton 3.9 and uTLX for gfx1250-rocm1010
- [#48842](https://github.com/sgl-project/sglang/pull/48842) [Feat] dflash: Enable FA3 draft KV rings and NIXL PD transfer
- [#54302](https://github.com/sgl-project/sglang/pull/54302) [Fix] EPD: view the RDMA landing buffer with the encoder's dtype
- [#46822](https://github.com/sgl-project/sglang/pull/46822) [Fix] [AMD] dsa: Skip the indexer on eager idle ranks
- [#54318](https://github.com/sgl-project/sglang/pull/54318) [Test] hicache: Bound the two-pass GSM8K output budget for small KV pools
- [#52633](https://github.com/sgl-project/sglang/pull/52633) [Fix] benchmark/prefill_only: Fix rerank tokenizer import
- [#51452](https://github.com/sgl-project/sglang/pull/51452) [Fix] diffusion: Load ComfyUI FLUX.2 LoRAs saved with a diffusion_model. prefix
- [#47412](https://github.com/sgl-project/sglang/pull/47412) [Fix] [AMD] deterministic: Run block-FP8 linears through Triton on ROCm

#### 🐛 New Issues
- [#54272](https://github.com/sgl-project/sglang/issues/54272) [Feature] Gumbel watermarking stops after 4096 distinct contexts 💬2
- [#54358](https://github.com/sgl-project/sglang/issues/54358) [Bug] gemma4 reasoning parser: with `enable_thinking: true`, a reply that never opens `<|channel>` is returned whole as `reasoning_content` (empty `content`, tool call not parsed) 💬2
- [#54287](https://github.com/sgl-project/sglang/issues/54287) [Bug] Empty decode CUDA graph batch-size list raises an uninformative max() error during argument resolution 💬2
- [#54291](https://github.com/sgl-project/sglang/issues/54291) [Bug] flex_attention backend silently ignores sliding_window_size, collapsing outputs past the window (Gemma-3) 💬2
- [#54114](https://github.com/sgl-project/sglang/issues/54114) [Bug] Kimi-K3: images in tool results are bound to the wrong tool call when results arrive out of call order 💬2
- [#54414](https://github.com/sgl-project/sglang/issues/54414) [Bug] DeepSeek-V4.1-Flash output differences between TP4 and TP8 💬1
- [#54350](https://github.com/sgl-project/sglang/issues/54350) [Bug] FlashInfer MLA prefill crashes on zero-width q_rope with GLM-5.3-Flash on SM89 💬1
- [#54290](https://github.com/sgl-project/sglang/issues/54290) [Bug] Baichuan2-13B-Base silently drops ALiBi on CUDA under default attention selection 💬1
- [#54117](https://github.com/sgl-project/sglang/issues/54117) [HiCache] page_first vs page_first_direct, and a kernel backend for page_first_direct 💬1
- [#54388](https://github.com/sgl-project/sglang/issues/54388) [Bug] telechat model TP2 + CP2 + DSPARK crash
- [#54376](https://github.com/sgl-project/sglang/issues/54376) [Bug] moe_align_block_size with block_size == 0 hangs the GPU indefinitely (device-side division by zero)
- [#54367](https://github.com/sgl-project/sglang/issues/54367) [Bug] DeepSeek-V4 CompressorPrefillPlan pinned host buffer use-after-free causes silent plan corruption and CUDA error: an illegal memory access
- [#54364](https://github.com/sgl-project/sglang/issues/54364) [Bug] sgl-router: Decode rejection/failure does not abort detached Prefill, leaving Prefill stuck until bootstrap timeout
- [#54348](https://github.com/sgl-project/sglang/issues/54348) deepseek_v4_hook: the two speculative allow-lists disagree (EAGLE vs DSPARK-only) and hide the real blocker
- [#54347](https://github.com/sgl-project/sglang/issues/54347) [DSV4] DeepSeekV4TokenToKVPool has no move_kv_cache: generic speculative accept-move (model-free NGRAM) dies at first verify
- [#54338](https://github.com/sgl-project/sglang/issues/54338) [Bug] diffusion: MiniMax-H3 with a LoRA fails every request at TP 1 since #52480 ('RowParallelLinearWithLoRA' object has no attribute 'tp_size')
- [#54260](https://github.com/sgl-project/sglang/issues/54260) [Bug] sglang generate --config rejects a model_path supplied only in the config
- [#54259](https://github.com/sgl-project/sglang/issues/54259) Nvidia Collaboration Roadmap (2026 Q4 / 2027 Q1)
- [#54246](https://github.com/sgl-project/sglang/issues/54246) [Bug] [sgl_kernel] fused_add_rmsnorm / rmsnorm: fails on empty batch and misaligned address on offset view
- [#54245](https://github.com/sgl-project/sglang/issues/54245) [Bug] [sgl_kernel] fused_qk_norm_rope: sticky launch error on empty batch and misaligned address on offset view
- [#54244](https://github.com/sgl-project/sglang/issues/54244) [Bug] [sgl_kernel] merge_state_v2: overwrites out-of-slice memory on strided output and fails on empty batch
- [#54232](https://github.com/sgl-project/sglang/issues/54232) [Feature / Regression] sgl-router does not support TLS encrypted communication to sglang AI inference but was supported on sgl-model-gateway
- [#54230](https://github.com/sgl-project/sglang/issues/54230) [Bug] HiCache NIXL L3: pipeline stages write the same storage keys and load each other's KV
- [#54161](https://github.com/sgl-project/sglang/issues/54161) [Bug] Device memory outside the KV/mamba pool grows monotonically on a hybrid Mamba/GDN embedding server (v0.5.23); only a restart reclaims it

#### 🔒 Closed Issues
- [#48967](https://github.com/sgl-project/sglang/issues/48967) [Bug] [AMD] decode attention: MLA-shaped Triton decode returns NaN / wrong rows on ragged batches (gfx1151)
- [#41836](https://github.com/sgl-project/sglang/issues/41836) [Bug] GLM-5.3-Flash: compressed-tensors ignore list names the forget gate self_attn.forget_gate.f_{a,b}_proj, so RedHatAI/GLM-5.3-Flash-NVFP4 fails at construction
- [#40558](https://github.com/sgl-project/sglang/issues/40558) [Bug] sm_120 - tvm.error.InternalError: Error in function 'TllmGenFmhaRunner' at sglang/lib/python3.12/site-packages/flashinfer/data/include/flashinfer/trtllm/fmha/fmhaRunner.cuh:37: Unsupported architecture
- [#42138](https://github.com/sgl-project/sglang/issues/42138) [Bug] deepseekv31 detector (streaming): greedy name regex drops a call and attaches the next call's arguments to it
- [#41938](https://github.com/sgl-project/sglang/issues/41938) Benchmark: Qwen3.8-27B FP8/BF16 on H200 with float32 SSM state (46 speed rows, 6 full GSM8K scores)
- [#53327](https://github.com/sgl-project/sglang/issues/53327) [Bug] multimodal: grayscale JPEG decoded by nvJPEG keeps 1 channel and crashes the Gemma 4 scheduler (CMYK keeps 4)
- [#42153](https://github.com/sgl-project/sglang/issues/42153) [Bug][MLX] min_new_tokens allows early EOS and stop-token termination
- [#42142](https://github.com/sgl-project/sglang/issues/42142) [Bug] `get_hf_text_config` raises AttributeError when `thinker_config` holds a dict `text_config`
- [#42141](https://github.com/sgl-project/sglang/issues/42141) [Bug] Ollama streaming endpoints mangle the output when `--incremental-streaming-output` is on
- [#42140](https://github.com/sgl-project/sglang/issues/42140) [Bug] trinity detector removes `<think>` / `</think>` from inside tool-call arguments
- [#42139](https://github.com/sgl-project/sglang/issues/42139) [Bug] hunyuan detector (streaming): control characters in string arguments produce invalid, corrupted JSON
- [#42136](https://github.com/sgl-project/sglang/issues/42136) [Bug] deepseekv31 detector (streaming) drops the text that shares a delta with the start of a tool call
- [#42135](https://github.com/sgl-project/sglang/issues/42135) [Bug] cohere_command4 detector (streaming) drops the tool call when text and the whole action block arrive in one chunk
- [#42134](https://github.com/sgl-project/sglang/issues/42134) [Bug] ChatCompletionRequest.set_json_schema mutates the caller's response_format schema (reused schemas change behaviour)
- [#42132](https://github.com/sgl-project/sglang/issues/42132) [Bug] Glm4MoeDetector streaming emits invalid JSON when a non-string parameter's value is not valid JSON
- [#42131](https://github.com/sgl-project/sglang/issues/42131) [Bug] DeepSeekV31Detector.structure_info() omits `<｜tool▁calls▁begin｜>`, so its own detect_and_parse returns no tool call
- [#42024](https://github.com/sgl-project/sglang/issues/42024) Benchmark: Qwen3.8-27B FP8 on H200 with bfloat16 SSM state (24 speed rows, 4 full GSM8K scores)
- [#41946](https://github.com/sgl-project/sglang/issues/41946) Benchmark: DeepSeek-V4.1-Flash B200/B300 TP4/EP4 (28 speed rows, 4 full GSM8K scores)
- [#41937](https://github.com/sgl-project/sglang/issues/41937) [Cookbook Benchmark] Qwen3.8-Flash-Next NVFP4 on B300 (TP1)
- [#41919](https://github.com/sgl-project/sglang/issues/41919) [Cookbook Benchmark] Qwen3.8-Flash-Next NVFP4 on B200 (TP1)
- [#42073](https://github.com/sgl-project/sglang/issues/42073) [Bug] `/send_weights_to_remote_instance` for a group that was never created kills the server (should return 400)
- [#42068](https://github.com/sgl-project/sglang/issues/42068) [Bug] `/hicache/storage-backend/clear` returns "Hierarchical cache storage backend cleared." with a 400 when it did not clear anything
- [#42063](https://github.com/sgl-project/sglang/issues/42063) [Feature] Share Ruff lint configuration with editors
- [#42052](https://github.com/sgl-project/sglang/issues/42052) [Feature] Native GPT-Neo support
- [#41995](https://github.com/sgl-project/sglang/issues/41995) [Bug] Security Report
- [#53547](https://github.com/sgl-project/sglang/issues/53547) [Bug] Qwen3.6-27B response_template loses the reasoning end token for counting and JSON Schema
- [#54056](https://github.com/sgl-project/sglang/issues/54056) [CI] test_rust_native_mm_e2e.py fails on main: Pinned media connections require a direct route (proxied 5090 runners)

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 136,876 · **Open issues:** 2,720 · **Last push:** <1h ago

In the last 24 hours, several new versions of llama.cpp were released, including b12894, which fixed large ROLL shifts in Vulkan, and b12893, which introduced a separate pipeline for GDN replay in WebGPU. Noteworthy merged features include the simplification of the PLE conv graph in the qwen4exp model, as well as the addition of GDN replay support in SYCL. On the issue tracker, a significant regression affecting Vulkan performance was reported, with the Inkling 2 Mini experiencing a CPU buffer issue that causes slow prompt processing. Overall, it was a productive day for the development team, addressing performance and functionality across several architectures.

#### 🚀 New Releases
- [b12894](https://github.com/ggml-org/llama.cpp/releases/tag/b12894) b12894
- [b12893](https://github.com/ggml-org/llama.cpp/releases/tag/b12893) b12893
- [b12892](https://github.com/ggml-org/llama.cpp/releases/tag/b12892) b12892
- [b12887](https://github.com/ggml-org/llama.cpp/releases/tag/b12887) b12887
- [b12870](https://github.com/ggml-org/llama.cpp/releases/tag/b12870) b12870
- [b12868](https://github.com/ggml-org/llama.cpp/releases/tag/b12868) b12868
- [b12867](https://github.com/ggml-org/llama.cpp/releases/tag/b12867) b12867
- [b12864](https://github.com/ggml-org/llama.cpp/releases/tag/b12864) b12864

#### ✅ Merged PRs
- [#33355](https://github.com/ggml-org/llama.cpp/pull/33355) gguf: reject keys and tensor names containing NUL bytes
- [#33380](https://github.com/ggml-org/llama.cpp/pull/33380) qwen4exp : simplify the PLE conv graph
- [#33430](https://github.com/ggml-org/llama.cpp/pull/33430) metal : keep the MUL_MAT weight scale off skipped MoE slots
- [#32880](https://github.com/ggml-org/llama.cpp/pull/32880) model : add Apertus v1.5 text support
- [#32097](https://github.com/ggml-org/llama.cpp/pull/32097) vulkan: enable split-K for GQA batches above the tile row count
- [#33419](https://github.com/ggml-org/llama.cpp/pull/33419) jinja : treat functions as truthy and give them no attributes
- [#29497](https://github.com/ggml-org/llama.cpp/pull/29497) bug: fix grammar builder crash on invalid minItems/maxItems (#29462)
- [#32876](https://github.com/ggml-org/llama.cpp/pull/32876) vulkan : fix large ROLL shifts
- [#33289](https://github.com/ggml-org/llama.cpp/pull/33289) webgpu: split the GDN replay into a separate pipeline
- [#32309](https://github.com/ggml-org/llama.cpp/pull/32309) kv-cache : reuse SWA cells shared by several sequences once masked for all of them
- [#32448](https://github.com/ggml-org/llama.cpp/pull/32448) ggml-cpu : vectorize the Mamba-2 SSM scan on RVV
- [#32520](https://github.com/ggml-org/llama.cpp/pull/32520) CUDA : read K/V through kv_rows in the vec flash attention kernel
- [#33382](https://github.com/ggml-org/llama.cpp/pull/33382) llama : budget graph nodes for KV cache rotation
- [#32944](https://github.com/ggml-org/llama.cpp/pull/32944) sycl: Add GDN Replay support
- [#33308](https://github.com/ggml-org/llama.cpp/pull/33308) webgpu: mat-vec workgroup size by row length
- [#33403](https://github.com/ggml-org/llama.cpp/pull/33403) unicode : fix \p{Lu} and \p{Ll}
- [#33410](https://github.com/ggml-org/llama.cpp/pull/33410) server : fix build
- [#33387](https://github.com/ggml-org/llama.cpp/pull/33387) llama : allow prism.hadamard folded weights for LFM3
- [#33240](https://github.com/ggml-org/llama.cpp/pull/33240) opencl: support scaled mm
- [#33378](https://github.com/ggml-org/llama.cpp/pull/33378) gguf-py: stop write amplification in gguf-new-metadata / GGUFWriter p…
- [#33367](https://github.com/ggml-org/llama.cpp/pull/33367) server: run tool commands as a job ended with everything it started
- [#29791](https://github.com/ggml-org/llama.cpp/pull/29791) vulkan: add fp8 and scaled matmul support
- [#33336](https://github.com/ggml-org/llama.cpp/pull/33336) jinja : use python semantics for the modulo operator
- [#32962](https://github.com/ggml-org/llama.cpp/pull/32962) llama: Fix the Clef-Flash model loading crash on arm cpus
- [#33187](https://github.com/ggml-org/llama.cpp/pull/33187) CUDA: one thread per row for soft_max and sum_rows on short rows
- [#32700](https://github.com/ggml-org/llama.cpp/pull/32700) ggml : add HRX backend (experimental, TinyStories-15M)
- [#33152](https://github.com/ggml-org/llama.cpp/pull/33152) ui: close the active conversation tab with Cmd+W
- [#33182](https://github.com/ggml-org/llama.cpp/pull/33182) ui: scale inline SVG previews to fit the message
- [#33364](https://github.com/ggml-org/llama.cpp/pull/33364) ui: close a code block as its opening fence is typed
- [#33232](https://github.com/ggml-org/llama.cpp/pull/33232) vulkan: handle ADD_ID with more tokens than maxComputeWorkGroupCount[1]
- [#33347](https://github.com/ggml-org/llama.cpp/pull/33347) hexagon: add support for online FWHT-32 and Quant Scales
- [#33214](https://github.com/ggml-org/llama.cpp/pull/33214) sycl : fix batched f16 mul_mat with broadcast batches and strided src1
- [#32629](https://github.com/ggml-org/llama.cpp/pull/32629) vulkan: improve CONV_2D/3D performance
- [#33370](https://github.com/ggml-org/llama.cpp/pull/33370) jinja : fix negative string indexing
- [#33314](https://github.com/ggml-org/llama.cpp/pull/33314) model: add get_yarn_attn_factor

#### 🐛 New Issues
- [#33369](https://github.com/ggml-org/llama.cpp/issues/33369) Misc. bug: (regression): Vulkan: since #28898 Inkling-2-Mini (inkling2_loop) keeps ~6.2 GiB of weights in the CPU buffer despite -ngl 99, prompt processing 5x slower `bug-unconfirmed` 💬6
- [#33401](https://github.com/ggml-org/llama.cpp/issues/33401) Eval bug: Inkling 2 Mini on Strix Halo Vulkan Performance Problems `bug-unconfirmed` 💬1
- [#33418](https://github.com/ggml-org/llama.cpp/issues/33418) Misc. Bug: CUDA: Incorrect Q8_1 correction sum in FlashAttention vec kernel 💬1
- [#33415](https://github.com/ggml-org/llama.cpp/issues/33415) Quickdraw check 07:41:44 💬1
- [#33424](https://github.com/ggml-org/llama.cpp/issues/33424) Inkling 2 Mini CUDA decode ~10% slower since #30139 (short conv fusion no longer matches) `bug-unconfirmed`
- [#33422](https://github.com/ggml-org/llama.cpp/issues/33422) Misc. bug: get_arr: no sign/range check on INT32→uint32_t narrowing when loading per-layer hparam arrays `bug-unconfirmed`
- [#33405](https://github.com/ggml-org/llama.cpp/issues/33405) prism.hadamard: model saver, export-lora and EAGLE3/DFlash drafts ignore the folded-weight rotation
- [#33396](https://github.com/ggml-org/llama.cpp/issues/33396) Misc. bug: llama-server doesnt exit on SIGTERM while a completion request is in progress `bug-unconfirmed`
- [#33399](https://github.com/ggml-org/llama.cpp/issues/33399) Eval bug: Metal prompt processing ~3% slower with --spec-type draft-dflash2 since #30139 (unchanged without draft)
- [#33397](https://github.com/ggml-org/llama.cpp/issues/33397) Misc. bug: failed prompt-cache allocation drops the cached prefix, evicts most of the cache and disables it until restart `bug-unconfirmed`
- [#33395](https://github.com/ggml-org/llama.cpp/issues/33395) Feature Request: `enhancement`
- [#33371](https://github.com/ggml-org/llama.cpp/issues/33371) Possible bug: Wrong comment in llama_backend_init() ? `bug-unconfirmed`

#### 🔒 Closed Issues
- [#27638](https://github.com/ggml-org/llama.cpp/issues/27638) [Vulkan/ANV] Flash Attention fallback to SCALAR path causes O(N²) PP degradation and device loss
- [#26616](https://github.com/ggml-org/llama.cpp/issues/26616) Feature Request: An opt-in flag on `llama-quantize` to throw error on "required fallback quantization" vs logged warning
- [#30704](https://github.com/ggml-org/llama.cpp/issues/30704) Eval bug: Mellum 8x slower on CUDA since #30584 (ffn_moe_down MUL_MAT_ID falls back to CPU)
- [#30248](https://github.com/ggml-org/llama.cpp/issues/30248) Eval bug: SYCL: performance regression on PP
- [#33246](https://github.com/ggml-org/llama.cpp/issues/33246) Misc. bug: Regression on Gemma 4 QAT on Vulkan
- [#30478](https://github.com/ggml-org/llama.cpp/issues/30478) Misc. bug: drop in performance on A770 when FFN fusion is enabled
- [#30726](https://github.com/ggml-org/llama.cpp/issues/30726) Metal: intermittent multi-minute stalls during large-context prompt processing (qwen4exp) - compute time normal, wall time balloons 10-50x
- [#33249](https://github.com/ggml-org/llama.cpp/issues/33249) Eval bug: a38695013 regresses Nemotron 3.5 Bolt 74B A9B 24GB prefill (7900 XTX Vulkan)
- [#32937](https://github.com/ggml-org/llama.cpp/issues/32937) Misc. bug: exec_shell_command on Windows mangles double quotes
- [#28280](https://github.com/ggml-org/llama.cpp/issues/28280) server: hybrid-model slot livelocks on "erasing old context checkpoint" at the same position (qwen4exp, Vulkan, b10731)
- [#30458](https://github.com/ggml-org/llama.cpp/issues/30458) rpc : a tensor with oversized ne aborts ggml-rpc-server in deserialize_tensor
- [#30653](https://github.com/ggml-org/llama.cpp/issues/30653) test-backend-ops MUL_MAT tq1_0 fails on Vulkan on both Intel Arc and Adreno 840
- [#30734](https://github.com/ggml-org/llama.cpp/issues/30734) ggml-rpc: heap OOB write via op_params/ne mismatch in 6 ops (pre-auth validation bypass)
- [#33340](https://github.com/ggml-org/llama.cpp/issues/33340) Eval bug: SYCL AOT (-DGGML_SYCL_DEVICE_ARCH=bmg-g31) fails at runtime with "No device image found for external symbol frexpf"
- [#30781](https://github.com/ggml-org/llama.cpp/issues/30781) jinja: gpt-oss template 500s ('Function is not a bool value') on array tool params without items
- [#29462](https://github.com/ggml-org/llama.cpp/issues/29462) bug: the json-schema/GBNF grammar builder does not bound the repetition count — a contradictory or huge `min*` makes it allocate unboundedly and OOM-kills the server
- [#32258](https://github.com/ggml-org/llama.cpp/issues/32258) Eval bug: iSWA + KV Unified Fails to Find Memory Slots
- [#30651](https://github.com/ggml-org/llama.cpp/issues/30651) Feature Request: update ROCm release builds 10.0.0 -> 10.1.0
- [#30700](https://github.com/ggml-org/llama.cpp/issues/30700) Feature Request: MXFP4 on CUDA Blackwell could use MXFP8 activations via the mxf8f6f4 block-scaled MMA
- [#30702](https://github.com/ggml-org/llama.cpp/issues/30702) Eval bug: Metal backend silently produces corrupted output on Intel Mac with AMD GPU (no error, no CPU fallback)
- [#30720](https://github.com/ggml-org/llama.cpp/issues/30720) Hexagon (v73): deterministic output corruption at large HTP buffer mappings on Motorola SM7550 — data corrupted regardless of op placement
- [#30724](https://github.com/ggml-org/llama.cpp/issues/30724) Misc. bug: ngram-cache drafting reads before the start of draft for inputs shorter than 4 tokens
- [#30730](https://github.com/ggml-org/llama.cpp/issues/30730) Feature Request: Optimize Attention Mask Generation for Contiguous Sequences
- [#33415](https://github.com/ggml-org/llama.cpp/issues/33415) Quickdraw check 07:41:44
- [#30583](https://github.com/ggml-org/llama.cpp/issues/30583) Eval bug: crash while loading clef-flash on arm64 CPU
- [#33365](https://github.com/ggml-org/llama.cpp/issues/33365) Gemma 4 26B-A4B on AMD Strix Halo (gfx1151, Windows 11): 3.17x ROCm slowdown with iq4_nl KV cache + 2.45x Vulkan vs ROCm decode gap
- [#33218](https://github.com/ggml-org/llama.cpp/issues/33218) Eval bug: ggml-impl.h:337 (ggml_hash_find_or_insert) abort on Phi-4 when both K and V caches are quantized (fixed by LLAMA_ATTN_ROT_DISABLE=1)
- [#33191](https://github.com/ggml-org/llama.cpp/issues/33191) Eval bug: olmo2 YaRN files with rope.scaling.attn_factor get YaRN's attention factor twice (OLMo 3 7B Think)
- [#33335](https://github.com/ggml-org/llama.cpp/issues/33335) Misc. bug: jinja: `%` operator does not follow Python semantics for negative operands
- [#33349](https://github.com/ggml-org/llama.cpp/issues/33349) Misc. bug: ADD_ID unit test failure on Intel Windows

### Ollama (`ollama/ollama`)

**Stars:** 188,709 · **Open issues:** 4,890 · **Last push:** 4h ago

On December 1, 2026, Ollama did not release any new versions, but several significant merged pull requests included improvements to the mlxrunner, specifically with the addition of fake host memory in TestAdmissionReclaimsIdleHistory and accommodations for larger declared image budgets for Gemma 4. Among new issues raised, the errror encountered with the glm-4.7-flash image on Ollama 4.19 attracted attention, as did the request for the Mistral Multimodal Embed 1B model, indicating ongoing user demand for enhanced model capabilities. Additionally, concerns regarding the MLX runner's cache inefficiencies for qwen3.8:27b-mlx have been noted, with highlighted performance issues on repeat prompts. Overall, the day was characterized by routine maintenance with these key discussions shaping future development.

#### ✅ Merged PRs
- [#20052](https://github.com/ollama/ollama/pull/20052) mlxrunner: fake host memory in TestAdmissionReclaimsIdleHistory
- [#20054](https://github.com/ollama/ollama/pull/20054) mlx: honor larger declared image budgets for Gemma 4

#### 🐛 New Issues
- [#20047](https://github.com/ollama/ollama/issues/20047) glm-4.7-flash:latest errror on Ollama 4.19 `bug` 💬3
- [#20040](https://github.com/ollama/ollama/issues/20040) Model request: Mistral Multimodal Embed 1B (Clipstral) 💬1
- [#20068](https://github.com/ollama/ollama/issues/20068) MLX runner: prefix cache never stores for qwen3.8:27b-mlx after 0.40.19 (cache miss, matched=N cached=0 on every request) — ~5x slower repeat prompts
- [#20067](https://github.com/ollama/ollama/issues/20067) Structural Analysis and Optimization of Steel Industrial Buildings with Different Roof Truss Configurations_please check which pdf is related to this topic
- [#20065](https://github.com/ollama/ollama/issues/20065) LFM2 tool-list rendering copies the growing system prompt once per tool
- [#20041](https://github.com/ollama/ollama/issues/20041) MLX runner: configurable hard limit for prompt/prefix cache memory (darwin)
- [#20042](https://github.com/ollama/ollama/issues/20042) Update Ollama's chat-completions compatibility matrix for log probabilities and keep_alive

#### 🔒 Closed Issues
- [#19851](https://github.com/ollama/ollama/issues/19851) 0.4.17 have out of memory issue
- [#20040](https://github.com/ollama/ollama/issues/20040) Model request: Mistral Multimodal Embed 1B (Clipstral)
- [#20067](https://github.com/ollama/ollama/issues/20067) Structural Analysis and Optimization of Steel Industrial Buildings with Different Roof Truss Configurations_please check which pdf is related to this topic

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,245 · **Open issues:** 5,756 · **Last push:** <1h ago

On December 1, 2026, there were no new releases for LiteLLM, but several important updates were captured in merged pull requests, including a fix to the cost map by adjusting GPT-5.6 pricing to align with OpenAI's current structure and the introduction of tag unions for logged responses to streamline type management. Additional fixes addressed OAuth credential serialization and pagination issues across different versions. A significant new issue emerged concerning the discovery of API keys being compromised from the LiteLLM Proxy version 1.94.0, raising security concerns for users. This incident is particularly notable amid ongoing discussions about system vulnerabilities and data protection in the evolving AI landscape.

#### ✅ Merged PRs
- [#55425](https://github.com/BerriAI/litellm/pull/55425) fix(cost-map): move gpt-5.6-sol to OpenAI's regular price and point 11 retiring openai rows at gpt-6.2-sol
- [#55456](https://github.com/BerriAI/litellm/pull/55456) refactor(types): give embedding, image and rerank their own arm of the logged response union
- [#55447](https://github.com/BerriAI/litellm/pull/55447) refactor(types): read the logged response through a tagged union with an extra catch-all
- [#55448](https://github.com/BerriAI/litellm/pull/55448) build(deps): defer cross-spawn 7.1.0 bump to clear osv-scan
- [#55390](https://github.com/BerriAI/litellm/pull/55390) test(e2e): add Claude Opus on Azure AI Foundry to the codex compat suite
- [#55431](https://github.com/BerriAI/litellm/pull/55431) test(integration): probe ports with SO_REUSEADDR so forked children cannot block binds
- [#55412](https://github.com/BerriAI/litellm/pull/55412) fix(proxy): refuse a duplicate strategy router before saving it
- [#54816](https://github.com/BerriAI/litellm/pull/54816) fix(mcp): serialize oauth credential revocation
- [#55237](https://github.com/BerriAI/litellm/pull/55237) refactor(typing): clear 66 basedpyright Any errors across 50 files
- [#54812](https://github.com/BerriAI/litellm/pull/54812) fix(mcp): fence dead oauth grants
- [#54810](https://github.com/BerriAI/litellm/pull/54810) fix(mcp): propagate oauth refresh failure classes
- [#55415](https://github.com/BerriAI/litellm/pull/55415) test(pass_through): seed the weighted pick in the Vertex pass-through load balancing test
- [#55350](https://github.com/BerriAI/litellm/pull/55350) fix(mcp): propagate trace context on upstream HTTP requests
- [#55384](https://github.com/BerriAI/litellm/pull/55384) fix(mcp): allow cross-IP catalog pagination on LTS 1.108
- [#55377](https://github.com/BerriAI/litellm/pull/55377) fix(mcp): allow cross-IP catalog pagination on stable 1.111
- [#54363](https://github.com/BerriAI/litellm/pull/54363) fix(responses): reject background on bridged chat completions unless the provider streams it live on lts/1.108.x
- [#54357](https://github.com/BerriAI/litellm/pull/54357) fix(responses): reject background on bridged chat completions unless the provider streams it live
- [#55383](https://github.com/BerriAI/litellm/pull/55383) refactor(types): parameterize the bare list and dict fields of StandardLoggingPayload
- [#55313](https://github.com/BerriAI/litellm/pull/55313) fix(spend): log spend when model_map_information is excluded and the spend logs ledger is off
- [#55317](https://github.com/BerriAI/litellm/pull/55317) test: stop proxy_server reloads from breaking the realtime and live session tests
- [#55260](https://github.com/BerriAI/litellm/pull/55260) fix(anthropic): log the advisor blocks drop_params drops, and skip turns with none
- [#55368](https://github.com/BerriAI/litellm/pull/55368) fix(ci): size basedpyright workers to the runner's memory so typecheck stops getting OOM-killed
- [#55308](https://github.com/BerriAI/litellm/pull/55308) test(integration): accept the poll job settling a background response before the first read
- [#54729](https://github.com/BerriAI/litellm/pull/54729) fix(rust-gateway): serve requests when require_key_mcp_access_defined is set
- [#54542](https://github.com/BerriAI/litellm/pull/54542) fix(proxy): bill full provider usage on interrupted /chat/completions streams
- [#54808](https://github.com/BerriAI/litellm/pull/54808) fix(mcp): coordinate oauth refresh through shared redis
- [#55370](https://github.com/BerriAI/litellm/pull/55370) fix(proxy): skip the performance alert run when another worker holds its row lock
- [#55291](https://github.com/BerriAI/litellm/pull/55291) test(e2e): drop the stale Vertex xfail and match Bedrock's new denial wording in the Codex web search row
- [#55341](https://github.com/BerriAI/litellm/pull/55341) chore(ui): regenerate the dashboard API types for the team daily activity key routes
- [#55232](https://github.com/BerriAI/litellm/pull/55232) fix(spend logs): sort session-grouped logs by the session total the Cost cell shows
- [#54016](https://github.com/BerriAI/litellm/pull/54016) fix(otel): keep the FastAPI server span when the proxy runs under ddtrace-run
- [#55276](https://github.com/BerriAI/litellm/pull/55276) chore(cost-map): move Gemini 4 Carbon and Argon to post-promo prices (merge on December 1)
- [#55231](https://github.com/BerriAI/litellm/pull/55231) fix(sdk): forward only completion()'s own arguments to fallbacks and model_list (lts/1.108.x)
- [#55364](https://github.com/BerriAI/litellm/pull/55364) test(gemini): expect the Gemini 3.1 Pro model group to list every reasoning effort but minimal
- [#55361](https://github.com/BerriAI/litellm/pull/55361) feat(lint_config): flag model_info capability flags that are not true or false
- [#54253](https://github.com/BerriAI/litellm/pull/54253) fix(responses): keep every input item in the logged input
- [#55227](https://github.com/BerriAI/litellm/pull/55227) fix(sdk): forward only completion()'s own arguments to fallbacks and model_list
- [#55288](https://github.com/BerriAI/litellm/pull/55288) fix(model_prices): drop removed fast mode from claude-opus-4-8
- [#55015](https://github.com/BerriAI/litellm/pull/55015) fix(router): share successful latency-routing rpm and tpm counts
- [#55354](https://github.com/BerriAI/litellm/pull/55354) feat(cost-map): add Replicate p-video-2-pro-lipsync row
- [#55332](https://github.com/BerriAI/litellm/pull/55332) fix(guardrails): scan tool call arguments in the request history with Presidio
- [#55358](https://github.com/BerriAI/litellm/pull/55358) fix(cost-map): switch Vertex Gemini 4 Argon and Carbon to regular prices
- [#55357](https://github.com/BerriAI/litellm/pull/55357) fix(cost-map): apply Dec 1 2026 prices to Gemini 4 Argon and Carbon
- [#55355](https://github.com/BerriAI/litellm/pull/55355) fix(cost-map): move runwayml/kling_4 to the list rate now that the promo has ended
- [#55353](https://github.com/BerriAI/litellm/pull/55353) test(vertex_ai): expect the Live setup frame in the realtime health check host test
- [#55316](https://github.com/BerriAI/litellm/pull/55316) fix(cli): avoid SDK import cycle in lite help
- [#54670](https://github.com/BerriAI/litellm/pull/54670) fix(elevenlabs): send list transcription params as repeated form fields on lts/1.108.x
- [#55342](https://github.com/BerriAI/litellm/pull/55342) fix(gemini): backport #54999 to lts/1.108.x
- [#55349](https://github.com/BerriAI/litellm/pull/55349) test(translation): expect string tool output in chat to Responses bridge requests
- [#54799](https://github.com/BerriAI/litellm/pull/54799) refactor(ui): move agent and MCP server create/edit forms to the form kit
- [#55158](https://github.com/BerriAI/litellm/pull/55158) fix(completions): send fields the OpenAI SDK has no keyword for in the request body
- [#54798](https://github.com/BerriAI/litellm/pull/54798) refactor(ui): migrate app settings and access forms onto form kit
- [#55264](https://github.com/BerriAI/litellm/pull/55264) fix(decisions): forward OpenAI prompt cache fields (backport #51457 to lts/1.108.x)
- [#54904](https://github.com/BerriAI/litellm/pull/54904) fix(proxy): log the caller's request on rejected decisions, systemone and responses calls
- [#54938](https://github.com/BerriAI/litellm/pull/54938) refactor(ui): migrate identity and access forms to the form kit
- [#53374](https://github.com/BerriAI/litellm/pull/53374) fix(elevenlabs): send list transcription params as repeated form fields
- [#55326](https://github.com/BerriAI/litellm/pull/55326) fix(cost-map): price Bedrock GovCloud gpt-5.6-luna, gpt-5.6-terra and gpt-5.4 from the AWS model cards
- [#54722](https://github.com/BerriAI/litellm/pull/54722) fix(anthropic): stop charging for refusals Anthropic does not bill
- [#54998](https://github.com/BerriAI/litellm/pull/54998) fix(router): let latency-routed sessions leave exhausted deployments
- [#55307](https://github.com/BerriAI/litellm/pull/55307) fix(proxy): stabilize model info pagination for deployment sorts
- [#55238](https://github.com/BerriAI/litellm/pull/55238) fix(proxy): answer 503 no_db_connection only when the database call failed
- [#55243](https://github.com/BerriAI/litellm/pull/55243) fix(proxy): stop team member key calls failing with 500 when the team has daily activity permissions
- [#55230](https://github.com/BerriAI/litellm/pull/55230) test(rust): give test threads an 8 MiB stack so the gateway admit scenarios fit in a debug build
- [#54604](https://github.com/BerriAI/litellm/pull/54604) fix(prometheus): fill routing_decision labels on auto-routed request metrics
- [#54999](https://github.com/BerriAI/litellm/pull/54999) fix(gemini): send cache_control prompts to Gemini 4 without creating a cache
- [#55166](https://github.com/BerriAI/litellm/pull/55166) fix(exceptions): relay param and the plain message from a flat backend error body
- [#55003](https://github.com/BerriAI/litellm/pull/55003) fix(proxy): return 400 for an unknown chat content part type or a wrong-typed completions prompt
- [#55229](https://github.com/BerriAI/litellm/pull/55229) fix(vertex_ai): request TEXT in the default Live setup for text-only realtime models (lts/1.108.x)
- [#54657](https://github.com/BerriAI/litellm/pull/54657) fix(vertex_ai): request TEXT in the default Live setup for text-only realtime models
- [#55239](https://github.com/BerriAI/litellm/pull/55239) fix(responses): refuse a previous_response_id follow-up whose stored turns are redacted
- [#54660](https://github.com/BerriAI/litellm/pull/54660) fix(router): cool down an OpenAI realtime deployment whose key OpenAI rejects

#### 🐛 New Issues
- [#55461](https://github.com/BerriAI/litellm/issues/55461) [Bug]: Bedrock Converse drops `null` values from tool schemas `llm translation`
- [#55188](https://github.com/BerriAI/litellm/issues/55188) [Bug]: API keys stolen from ENV of LiteLLM Proxy 1.94.0 `bug` `llm translation` 💬2
- [#55171](https://github.com/BerriAI/litellm/issues/55171) [Bug]: MCP elicitation relay fails on Streamable HTTP endpoints (`/{server}/mcp`, `/mcp`) — "Downstream client has not advertised elicitation support" although the client did 💬2
- [#55486](https://github.com/BerriAI/litellm/issues/55486) [Bug]: DB guardrails silently inactive after proxy restart when store_model_in_db is not set `bug` 💬1
- [#55476](https://github.com/BerriAI/litellm/issues/55476) [Bug]: copilot model context windows are just defaulted to 200k `bug` `llm translation` 💬1
- [#55277](https://github.com/BerriAI/litellm/issues/55277) [Feature]: Make the Helm chart's metrics sidecar probes configurable 💬1
- [#55466](https://github.com/BerriAI/litellm/issues/55466) [Bug]: encrypted_content_affinity ignores routing-group priorities on the first attempt, so a conversation never returns to priority 1 `llm translation` 💬1
- [#55443](https://github.com/BerriAI/litellm/issues/55443) Streamed OpenAI pass-through /v1/responses calls log litellm_call_id=null and stream=null in the standard logging payload `llm translation` 💬1
- [#55303](https://github.com/BerriAI/litellm/issues/55303) [Bug]: Streamed Vertex Gemini calls on /v1/messages and :streamGenerateContent log no Vertex responseId `llm translation` 💬1
- [#55177](https://github.com/BerriAI/litellm/issues/55177) [Bug]: Response-cache hits on `chatgpt/` models fail with "ChatGPT device-code login needs a human" `llm translation` 💬1
- [#55469](https://github.com/BerriAI/litellm/issues/55469) [Feature]: Opt-in MCP span parenting under params._meta.traceparent and configurable _meta session ID key
- [#55463](https://github.com/BerriAI/litellm/issues/55463) [Bug]: `/v1/responses` returns 500 instead of 4xx for a `web_search_call` missing id `bug` `llm translation`
- [#55453](https://github.com/BerriAI/litellm/issues/55453) [Bug]: Concurrent user creation can create duplicate users with the same email — no unique constraint on LiteLLM_UserTable.user_email
- [#55423](https://github.com/BerriAI/litellm/issues/55423) [Feature]: Per-key/team ranking mode for MCP tool search (mcp_tool_search)
- [#55406](https://github.com/BerriAI/litellm/issues/55406) [Bug]: custom pricing silently drops context-tier rates at undeclared thresholds `llm translation`
- [#55381](https://github.com/BerriAI/litellm/issues/55381) [Bug]: Spend ties can duplicate or omit users across /user/list pages
- [#55371](https://github.com/BerriAI/litellm/issues/55371) [Feature]: Enforce spend log retention in the standalone Rust gateway `enhancement` `llm translation` `claude code`
- [#55208](https://github.com/BerriAI/litellm/issues/55208) [Feature]: Forward the caller's session id to Vertex AI Gemini as body `session_id` (implicit-cache affinity) `llm translation` `claude code`
- [#55205](https://github.com/BerriAI/litellm/issues/55205) [Feature]: Add jamjet-guardrails as a built-in guardrail (in-process, no API key) `llm translation`
- [#55199](https://github.com/BerriAI/litellm/issues/55199) [Feature]: Skip sibling deployments of the same provider account once one has failed with a provider-wide error `enhancement` `llm translation`
- [#55172](https://github.com/BerriAI/litellm/issues/55172) [Bug]: Accounting delivery on many pods queues on the same team advisory lock and the backlog stops draining

#### 🔒 Closed Issues
- [#46499](https://github.com/BerriAI/litellm/issues/46499) [Bug]: Interrupted streaming /chat/completions logs partial spend instead of full provider-billed usage
- [#53787](https://github.com/BerriAI/litellm/issues/53787) [Bug]: Missing US and EU Data Zone prices for Azure AI Foundry Microsoft-Decision-1.1
- [#37980](https://github.com/BerriAI/litellm/issues/37980) [Bug]: Bedrock adapter rejects tool_choice="any" despite Bedrock Converse API supporting it
- [#55103](https://github.com/BerriAI/litellm/issues/55103) [Bug]: Mistral 4 large cache token price
- [#41265](https://github.com/BerriAI/litellm/issues/41265) [Bug]: Presidio guardrail never scans tool-call arguments in conversation history, on both /v1/chat/completions and /v1/messages (not covered by #40984)
- [#38070](https://github.com/BerriAI/litellm/issues/38070) [Bug]: cannot launch docker compose file
- [#38179](https://github.com/BerriAI/litellm/issues/38179) [Bug]: xAI models can't use
- [#38183](https://github.com/BerriAI/litellm/issues/38183) [Bug]: non_root image missing /app/enterprise — "Managed files hook not found" on POST /v1/files (fix exists in main, needs backport to stable)
- [#38197](https://github.com/BerriAI/litellm/issues/38197) MiniMax‑M2.7: message.content empty, usage all zero while reasoning_content has valid output, finish_reason=stop
- [#47951](https://github.com/BerriAI/litellm/issues/47951) [Bug]: /v1/completions with `response_format` returns 500 "AsyncCompletions.create() got an unexpected keyword argument 'response_format'"
- [#54436](https://github.com/BerriAI/litellm/issues/54436) [Bug]: vertex_ai Claude rows store "not sooner than" floors and wrong shutdown dates as deprecation_date
- [#38199](https://github.com/BerriAI/litellm/issues/38199) Multiple providers return HTTP200 finish_reason=stop with empty content, usage=0, no exception thrown, downstream client trigger retries
- [#53491](https://github.com/BerriAI/litellm/issues/53491) [Bug]: ElevenLabs transcription sends list params like keyterms as Python list text, so every keyterms request gets a 400
- [#54135](https://github.com/BerriAI/litellm/issues/54135) [Bug]: team member permissions offered by /team/permissions_list break /key/generate and /key/update with 'is not a valid KeyManagementRoutes'
- [#47950](https://github.com/BerriAI/litellm/issues/47950) [Bug]: A Chat message with an unknown content part type, or a Completions `prompt` of the wrong type, gets HTTP 500 APIConnectionError and is retried
- [#55371](https://github.com/BerriAI/litellm/issues/55371) [Feature]: Enforce spend log retention in the standalone Rust gateway
- [#55161](https://github.com/BerriAI/litellm/issues/55161) [Bug]: /v2/model/info pagination repeats and skips deployments across proxy replicas (no stable order, no sort tiebreak)

### Unsloth (`unslothai/unsloth`)

**Stars:** 80,585 · **Open issues:** 621 · **Last push:** <1h ago

On December 1, 2026, Unsloth released v0.1.926-beta, introducing over 200 updates focused on Memory and personalization features, allowing users to toggle Memory directly from chat and effectively manage both personal and project memory. Additional enhancements include a notable 2x improvement in MoE performance, better LRU offloading for Inkling-2 on GPUs with less than 16GB, and improved preservation of chat preferences across conversations. Significant merged features include the restoration of selected chat branches from backup and improved handling of images in prompts and system messages. Among new issues, a critical bug has been reported regarding a crash with error code 0xC0000374 on the ROCm backend, prompting immediate attention.

#### 🚀 New Releases
- [v0.1.926-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) Memory + Personalization

#### ✅ Merged PRs
- [#20334](https://github.com/unslothai/unsloth/pull/20334) Studio: list MiniMax-H3-Image GGUFs (hyvid header) as image models
- [#20491](https://github.com/unslothai/unsloth/pull/20491) Studio: list the MiniMax-H3-Image GGUF in the media catalog, drop its pipeline off CUDA
- [#20423](https://github.com/unslothai/unsloth/pull/20423) Studio: Protect existing 16-bit weights during compressed export
- [#20453](https://github.com/unslothai/unsloth/pull/20453) Studio: honor checkpoint stop tokens in safetensors chat
- [#20419](https://github.com/unslothai/unsloth/pull/20419) Studio: keep every consecutive user message in the Transformers prompt fallback
- [#20445](https://github.com/unslothai/unsloth/pull/20445) Studio API: read base64 images sent without the data: prefix
- [#20435](https://github.com/unslothai/unsloth/pull/20435) Studio: Restore the selected chat branch from backup
- [#20488](https://github.com/unslothai/unsloth/pull/20488) Studio: keep the glass lens off the Desktop shell's background in corner cards
- [#20443](https://github.com/unslothai/unsloth/pull/20443) Studio: fix 500 when the image and the question are in separate user messages
- [#20476](https://github.com/unslothai/unsloth/pull/20476) Studio: count reclaimable macOS space before downloading models
- [#20444](https://github.com/unslothai/unsloth/pull/20444) Studio API: refuse images in system messages instead of dropping them
- [#20447](https://github.com/unslothai/unsloth/pull/20447) Studio: clear error from legacy /generate/stream when a GGUF model is loaded
- [#20481](https://github.com/unslothai/unsloth/pull/20481) Studio multi-GPU: keep 512px FLUX.2 klein requests split on 2xT4 regardless of probe noise
- [#20448](https://github.com/unslothai/unsloth/pull/20448) Studio API: don't fail chats with more than 8 image URLs in history
- [#20250](https://github.com/unslothai/unsloth/pull/20250) Studio: keep imported Claude Code chats whole when a line precedes its parent
- [#20474](https://github.com/unslothai/unsloth/pull/20474) Studio multi-GPU: split smaller FLUX.2 requests on the replica the planner placed for them
- [#20454](https://github.com/unslothai/unsloth/pull/20454) Studio: host-gather FLUX.2 klein's untied token table on small hosts
- [#20440](https://github.com/unslothai/unsloth/pull/20440) Studio: keep the small-host text encoder memory-mapped, gather its token rows on the host

#### 🐛 New Issues
- [#20400](https://github.com/unslothai/unsloth/issues/20400) [Bug] bad uninstaller `feature request` `bug` 💬2
- [#20477](https://github.com/unslothai/unsloth/issues/20477) [Bug] Translation History does not migrate seamlessly when connecting to Unsloth remotely `feature request` `bug` 💬1
- [#20478](https://github.com/unslothai/unsloth/issues/20478) [Feature] Image and Video RAG input for Embeddingemma 2 on Unsloth Desktop `feature request`
- [#20432](https://github.com/unslothai/unsloth/issues/20432) [Bug] Unsloth v0.1.926-beta: llama-server crashes with 0xC0000374 (exit code 3221226356) on ROCm backend (AMD Radeon 890M) `feature request` `bug` `AMD` `windows` 💬1
- [#20411](https://github.com/unslothai/unsloth/issues/20411) [Feature] Remember the selected model per chat in Unsloth Desktop `feature request`
- [#20490](https://github.com/unslothai/unsloth/issues/20490) [Bug] Connection error of MCP server when an argument has a Leading space `feature request` `bug`
- [#20489](https://github.com/unslothai/unsloth/issues/20489) [Feature] Add project sandboxing settings `feature request`
- [#20487](https://github.com/unslothai/unsloth/issues/20487) [Feature Request] Configurable memory limits and context budgets in Unsloth Studio
- [#20475](https://github.com/unslothai/unsloth/issues/20475) [Bug] Unsloth UI on Mac miscalculates available space `feature request` `bug`
- [#20480](https://github.com/unslothai/unsloth/issues/20480) [Bug] Inkling-2-Mini-GGUF crashes llama-server on Windows/ROCm with 0xC0000409 and 0xC0000374 after ~100 tokens
- [#20471](https://github.com/unslothai/unsloth/issues/20471) [Feature] Report resolved load parameters (incl. auto/defaults) when loading a model
- [#20472](https://github.com/unslothai/unsloth/issues/20472) [Feature] Report resolved load parameters (incl. auto/defaults) when loading a model
- [#20456](https://github.com/unslothai/unsloth/issues/20456) [Bug] Studio Terminal tool on Windows: non-ASCII output from cmd and native tools comes back as U+FFFD
- [#20442](https://github.com/unslothai/unsloth/issues/20442) [Feature] Remote Unsloth connections — use remote Unsloth instances as Connections at full fidelity
- [#20426](https://github.com/unslothai/unsloth/issues/20426) [Feature] Add native EXL3 inference support through ExLlamaV3 `feature request`
- [#20412](https://github.com/unslothai/unsloth/issues/20412) [Bug] Installer hard-codes npmjs.org instead of respecting NPM_CONFIG_REGISTRY `feature request` `bug`

#### 🔒 Closed Issues
- [#17402](https://github.com/unslothai/unsloth/issues/17402) Qwen3.8-Flash-Next UD 3.1 GGUFs vs current MTP heads: draft acceptance drops ~74% -> 56-66% at production temperature (Ryzen AI Max+ 395) — are 3.1-matched heads planned?
- [#19853](https://github.com/unslothai/unsloth/issues/19853) [Bug] Can not execute a valid command because of sandbox limit
- [#19476](https://github.com/unslothai/unsloth/issues/19476) [Bug] CSV type inference reverses exact-match scores for fixed-width answers
- [#19474](https://github.com/unslothai/unsloth/issues/19474) [Bug] Local eval gives an exact indented code completion a score of zero
- [#20400](https://github.com/unslothai/unsloth/issues/20400) [Bug] bad uninstaller
- [#20307](https://github.com/unslothai/unsloth/issues/20307) [Bug] MiniMax-H3-Image GGUF is labelled image-diffusion-unsupported and absent from the Images catalog, but loads and generates on Apple Silicon
- [#20475](https://github.com/unslothai/unsloth/issues/20475) [Bug] Unsloth UI on Mac miscalculates available space
- [#20471](https://github.com/unslothai/unsloth/issues/20471) [Feature] Report resolved load parameters (incl. auto/defaults) when loading a model
- [#19795](https://github.com/unslothai/unsloth/issues/19795) [Bug] Studio: estimate-memory ignores -ot / n_cpu_moe MoE expert offload and shows false "Exceeds GPU memory" warning

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,220 · **Open issues:** 448 · **Last push:** 3h ago

On December 1, 2026, there were no new releases for AIBrix; however, several significant pull requests were merged, including important bug fixes such as #3666, which ensures done markers in lists are accurately indexed, and #3677, which allows for better estimation of input file tokens without including file payloads. Notable new issues emerged, particularly #3696, which calls for a KV-aware decode pod affinity to enhance multi-turn session handling, and #3688, proposing the integration of Kubernetes model-serving signals with AIBrix to improve operational efficiency. Other issues like #3692 and #3691 address specific load-balancing and routing concerns, highlighting ongoing efforts to improve system performance and reliability. Overall, the activity reflects a focus on enhancing the robustness of the platform rather than introducing new features.

#### ✅ Merged PRs
- [#3685](https://github.com/vllm-project/aibrix/pull/3685) [Docs] Require live-cluster verification for external PRs
- [#3666](https://github.com/vllm-project/aibrix/pull/3666) [Bug] List finalize done markers through the job's metastore index
- [#3677](https://github.com/vllm-project/aibrix/pull/3677) [Bug] Estimate Responses input_file tokens without counting file payloads (#3662)
- [#3491](https://github.com/vllm-project/aibrix/pull/3491) [Bug] Measure load-balance capacity per request so it does not follow traffic share

#### 🐛 New Issues
- [#3696](https://github.com/vllm-project/aibrix/issues/3696) [Feature] PD router: KV-aware decode pod affinity for multi-turn sessions `help wanted` `area/gateway` `priority/important-longterm` `triage/accepted` 💬6
- [#3688](https://github.com/vllm-project/aibrix/issues/3688) [Feature] Integrate Kubernetes model-serving-signals with AIBrix `area/autoscaling` `area/gateway` `triage/accepted` `kind/misc` 💬5
- [#3689](https://github.com/vllm-project/aibrix/issues/3689) [Feature]: Per-session request rate and inflight limits keyed on `x-aibrix-session-key` `kind/bug` `help wanted` `area/gateway` `priority/important-longterm` 💬5
- [#3692](https://github.com/vllm-project/aibrix/issues/3692) [Bug] The load-balance capacity warm-up counts from Ready, so a pod whose first request comes later is not covered `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬4
- [#3691](https://github.com/vllm-project/aibrix/issues/3691) [Bug] A request that is still in routing is not in the running count, so later decisions read its pod as idle `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬4
- [#3686](https://github.com/vllm-project/aibrix/issues/3686) [Bug] StormService RoleSets created after the first batch reuse roleset-index values of live RoleSets, because createRoleSet numbers each batch from 0 `kind/bug` `triage/accepted` `area/orchestration` `area/batch` 💬4
- [#3697](https://github.com/vllm-project/aibrix/issues/3697) Soak the released Helm pins behind Envoy v1.39.6 / Envoy Gateway v1.9.4 `area/gateway` `priority/important-soon` `triage/accepted` `kind/feature` 💬3
- [#3690](https://github.com/vllm-project/aibrix/issues/3690) [Feature]: Canary rollout support: route canary-marked requests only to canary model pods `help wanted` `area/gateway` `priority/important-longterm` `triage/accepted` 💬3
- [#3687](https://github.com/vllm-project/aibrix/issues/3687) ​ `kind/misc` 💬2
- [#3703](https://github.com/vllm-project/aibrix/issues/3703) [Gateway] Bodies within 14 bytes of bufferLimit get a 500 because the plugin gRPC limit equals bufferLimit `kind/bug` `area/gateway` 💬1
- [#3702](https://github.com/vllm-project/aibrix/issues/3702) [Bug] Envoy OTLP exports can stay saturated after a Collector restart `kind/bug` `area/gateway` `bug` `triage` 💬1
- [#3699](https://github.com/vllm-project/aibrix/issues/3699) [Bug] Autoscaling on gpu_cache_usage_perc fails for vLLM v0.12 and later: the registry maps it to vllm:gpu_cache_usage_perc, which vLLM removed `kind/bug` `area/gateway` `area/website` `area/kv-cache` 💬1

#### 🔒 Closed Issues
- [#3450](https://github.com/vllm-project/aibrix/issues/3450) [Bug] Auto-blended load-balance locks traffic onto one replica after a rollout: its capacity estimate follows the routed traffic share
- [#3662](https://github.com/vllm-project/aibrix/issues/3662) [Bug] token_load media-aware estimate ignores Responses API input_file payloads
- [#3566](https://github.com/vllm-project/aibrix/issues/3566) [Bug] Standalone overlays installed together route to each other's pods, because every manager uses the same selector
- [#3565](https://github.com/vllm-project/aibrix/issues/3565) [Bug] The standalone model-adapter overlay crash-loops, because its name prefix renames the webhook Secret the manager looks up
- [#3551](https://github.com/vllm-project/aibrix/issues/3551) [bug] standalone docker compose: AIBRIX_ROUTING_ALGORITHM is never read, so --pd does not enable P/D routing
- [#3489](https://github.com/vllm-project/aibrix/issues/3489) Improve MDS batch stress observability with unified offline and dashboard telemetry
- [#3687](https://github.com/vllm-project/aibrix/issues/3687) ​

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,599 · **Open issues:** 674 · **Last push:** 2h ago

On December 1, 2026, there were no new releases for Semantic Router. However, several important changes were merged, including the addition of Gemini 4 models to the model catalog (PR #7188) and updates to the documentation, such as the inclusion of DASHBOARD_ALLOWED_ORIGINS in the Chinese Docker guide (PR #7751) and the removal of non-existent knowledge-base endpoints (PR #7750). Notably, a pressing bug was raised regarding the Helm dashboard image not recognizing the `global.imageRegistry` configuration (Issue #7704), highlighting ongoing concerns with Helm installations, which have been a frequent source of issues in recent updates. Overall, today’s activity was dominated by documentation improvements and critical bug fixes, reflecting a focus on enhancing user experience and operational stability.

#### ✅ Merged PRs
- [#7774](https://github.com/vllm-project/semantic-router/pull/7774) [Community] List Steve Liu first in the Academic Track and update postdoc titles
- [#7751](https://github.com/vllm-project/semantic-router/pull/7751) [Docs] Add DASHBOARD_ALLOWED_ORIGINS to Chinese Docker guide
- [#7750](https://github.com/vllm-project/semantic-router/pull/7750) [Docs] Remove documented knowledge-base endpoints that do not exist
- [#7188](https://github.com/vllm-project/semantic-router/pull/7188) [Feature] Add Gemini 4 models to the model catalog

#### 🐛 New Issues
- [#7704](https://github.com/vllm-project/semantic-router/issues/7704) [Bug] Helm Dashboard image ignores `global.imageRegistry` `bug` `accepted` `in-progress` `wg/enterprise-environment` 💬4
- [#7719](https://github.com/vllm-project/semantic-router/issues/7719) [Docs] Chinese docker guide omits DASHBOARD_ALLOWED_ORIGINS reverse-proxy guidance `accepted` `wg/developer-experience-ecosystem` `documentation` 💬3
- [#7718](https://github.com/vllm-project/semantic-router/issues/7718) [Docs] apiserver reference documents non-existent knowledge-base endpoints `accepted` `wg/developer-experience-ecosystem` `documentation` 💬3
- [#7720](https://github.com/vllm-project/semantic-router/issues/7720) [Docs] dashboard README runtime config table omits four environment variables `accepted` `wg/developer-experience-ecosystem` `documentation` 💬3
- [#7740](https://github.com/vllm-project/semantic-router/issues/7740) [Bug] Model runtime: an image is accepted or refused depending on how the request sends it (multipart under vllm-sr/5.0, animated images) `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#7741](https://github.com/vllm-project/semantic-router/issues/7741) [Bug] Model runtime: a deeply nested JSON body answers 500 text/plain and is counted as 200 in vllm_srun_requests_total `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#7742](https://github.com/vllm-project/semantic-router/issues/7742) [Bug] Model runtime: serve options are not range-checked, so --max-request-bytes 0 starts a ready server that refuses every request `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#7743](https://github.com/vllm-project/semantic-router/issues/7743) [Bug] Model runtime: task_heads packages saved by Transformers 5 fail to load because special_tokens_map.json is required `bug` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬3
- [#7773](https://github.com/vllm-project/semantic-router/issues/7773) [Bug] Routing Preview excludes decision candidates that live routing dispatches to `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#7778](https://github.com/vllm-project/semantic-router/issues/7778) [Bug] Relative doc links 404 after Netlify's trailing-slash redirect `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#7762](https://github.com/vllm-project/semantic-router/issues/7762) [Feature] Derive contributor leaderboard release ranges from published releases `enhancement` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬2
- [#7755](https://github.com/vllm-project/semantic-router/issues/7755) [Feature] recipe-lab sub-issue 13: Choose the next routing-recipe experiment with an auditable tree-search allocator `enhancement` `accepted` `in-progress` `wg/evaluation-quality` 💬2
- [#7705](https://github.com/vllm-project/semantic-router/issues/7705) [Bug] A non-default Helm targetPort leaves the stock Dashboard unready `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬2
- [#7703](https://github.com/vllm-project/semantic-router/issues/7703) [Bug] Helm installs fail when a generated Service name exceeds 63 characters `bug` `accepted` `ready-for-dev` `wg/enterprise-environment` 💬2
- [#7707](https://github.com/vllm-project/semantic-router/issues/7707) [Bug] `vllm-sr dashboard` prints an unbracketed IPv6 ClusterIP URL `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#7706](https://github.com/vllm-project/semantic-router/issues/7706) [Bug] `vllm-sr request chat` sends HTTP to a local TLS listener `bug` `accepted` `wg/developer-experience-ecosystem` 💬2
- [#7776](https://github.com/vllm-project/semantic-router/issues/7776) [Bug] recipe-lab record-draft drafts a candidate whose final verdict failed `bug` `accepted` `in-progress` `wg/evaluation-quality` 💬1
- [#7768](https://github.com/vllm-project/semantic-router/issues/7768) [Bug] Looper hops and context recovery follow-ups drop the reasoning budget `bug` `accepted` `in-progress` `wg/mom-routing` 💬1
- [#7757](https://github.com/vllm-project/semantic-router/issues/7757) [Bug] Main CI fails because Router test selection omits the reference config dependency 💬1
- [#7781](https://github.com/vllm-project/semantic-router/issues/7781) [Bug] Helm: the bundled Prometheus never scrapes the Router metrics `bug` `needs-acceptance` `wg/mom-routing`
- [#7777](https://github.com/vllm-project/semantic-router/issues/7777) [Feature] Let operators name and version a routing config `needs-acceptance` `wg/evaluation-quality`
- [#7770](https://github.com/vllm-project/semantic-router/issues/7770) [Bug] Helm PrometheusRule replaces alert thresholds set to 0 with the chart defaults `bug` `needs-acceptance` `wg/mom-routing`
- [#7771](https://github.com/vllm-project/semantic-router/issues/7771) [Bug] Jailbreak guard never scans a tool result replayed between two parallel calls `bug` `needs-acceptance` `wg/router-models-inference-runtime`
- [#7767](https://github.com/vllm-project/semantic-router/issues/7767) [Bug] Helm PrometheusRule replaces alert thresholds set to 0 with the chart defaults

#### 🔒 Closed Issues
- [#5347](https://github.com/vllm-project/semantic-router/issues/5347) [Bug] Multi-model runtime accepts duplicate and colliding model entries when name is omitted, causing silent shadowing and health status corruption
- [#6830](https://github.com/vllm-project/semantic-router/issues/6830) [Bug] Model runtime: Vela 3.0, Vela 3.0 d3 and Decision 3.0 tokenize a long state whole before refusing it
- [#7428](https://github.com/vllm-project/semantic-router/issues/7428) [Bug] `vllm-sr serve` stops the running Router before refusing a listener on the management API port
- [#7599](https://github.com/vllm-project/semantic-router/issues/7599) [Bug] Routing preview reports no selected model when no decision matches, while the live router uses providers.defaults.model
- [#7679](https://github.com/vllm-project/semantic-router/issues/7679) [Bug] Router Contracts fails on main after adding fact_check E2E coverage
- [#6812](https://github.com/vllm-project/semantic-router/issues/6812) [Bug] Response guard omits assistant tool-call arguments from its answer inspection
- [#7614](https://github.com/vllm-project/semantic-router/issues/7614) [Bug] Reference config/config.yaml passes -validate-config but fails at startup on invalid keyword rule method
- [#7719](https://github.com/vllm-project/semantic-router/issues/7719) [Docs] Chinese docker guide omits DASHBOARD_ALLOWED_ORIGINS reverse-proxy guidance
- [#7718](https://github.com/vllm-project/semantic-router/issues/7718) [Docs] apiserver reference documents non-existent knowledge-base endpoints
- [#6639](https://github.com/vllm-project/semantic-router/issues/6639) [Bug] Operator drops startupProbe.initialDelaySeconds
- [#7590](https://github.com/vllm-project/semantic-router/issues/7590) [Bug] Vector-store ingestion can report completion before file counts update
- [#7163](https://github.com/vllm-project/semantic-router/issues/7163) [Feature] Add Gemini 4 Argon, Carbon, Hydrogen, and Neon to the Model Catalog
- [#7707](https://github.com/vllm-project/semantic-router/issues/7707) [Bug] `vllm-sr dashboard` prints an unbracketed IPv6 ClusterIP URL
- [#7333](https://github.com/vllm-project/semantic-router/issues/7333) [Bug] Operator ignores the cluster default StorageClass when `storageClassName` is omitted
- [#7329](https://github.com/vllm-project/semantic-router/issues/7329) [Bug] `vllm-sr serve` clears pending activation when a restart fails
- [#7372](https://github.com/vllm-project/semantic-router/issues/7372) [Bug] The default decision model needs 15 GiB yet is "Recommended for CPU" on a 7.7 GiB host
- [#7706](https://github.com/vllm-project/semantic-router/issues/7706) [Bug] `vllm-sr request chat` sends HTTP to a local TLS listener
- [#2831](https://github.com/vllm-project/semantic-router/issues/2831) [Dashboard] Consume exact recipe-scoped EvalTrace in Topology
- [#7757](https://github.com/vllm-project/semantic-router/issues/7757) [Bug] Main CI fails because Router test selection omits the reference config dependency
- [#7596](https://github.com/vllm-project/semantic-router/issues/7596) [Bug] Helm-deployed Dashboard cannot reach the Router’s default management listener
- [#7412](https://github.com/vllm-project/semantic-router/issues/7412) [Bug] vllm-sr serve removes the running Router before pulling replacement images
- [#7403](https://github.com/vllm-project/semantic-router/issues/7403) [Bug] invalid_tool_call misses parallel calls in a Responses turn
- [#7609](https://github.com/vllm-project/semantic-router/issues/7609) [Docs] Dashboard local development recipe omits allowed origins, admin bootstrap and Envoy target, causing 403s and login failures
- [#7767](https://github.com/vllm-project/semantic-router/issues/7767) [Bug] Helm PrometheusRule replaces alert thresholds set to 0 with the chart defaults

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*