# 📡 AI Ecosystem Digest — 2026-12-12

> Generated 2026-12-12 12:11 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,042 | 18 | 13 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 138,035 | 20 | 2 | 48 | 1 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,909 | 0 | 0 | 4 | 1 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,560 | 13 | 6 | 0 | 4 |
| [OpenCode](https://github.com/anomalyco/opencode) | 232,575 | 25 | 16 | 17 | 2 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,319 | 22 | 19 | 8 | 3 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,034 | 167 | 118 | 156 | 3 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 270,837 | 23 | 14 | 5 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 98,694 | 24 | 27 | 17 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,730 | 17 | 19 | 34 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 138,897 | 10 | 11 | 29 | 0 |
| [Ollama](https://github.com/ollama/ollama) | 189,934 | 2 | 4 | 4 | 0 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,987 | 17 | 23 | 84 | 3 |
| [Unsloth](https://github.com/unslothai/unsloth) | 83,549 | 17 | 6 | 227 | 2 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,246 | 4 | 4 | 7 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,692 | 26 | 2 | 8 | 0 |

---

## ✨ Highlights

- **Claude Code** released version [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346), introducing new features and improvements.
- **OpenAI Codex** announced its [rust-v0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3) release, enhancing its capabilities further.
- **OpenClaw** deployed multiple releases, including [v2026.12.12-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.1) which features crucial updates.
- **Qwen Code** highlighted a critical issue with [Main CI failure](https://github.com/QwenLM/qwen-code/issues/20106) that gathered significant attention with 10 comments discussing the problem.
- **Unsloth** faced severe backlash with a [speed regression](https://github.com/unslothai/unsloth/issues/22937) reported after an update, receiving 4 comments reflecting user concerns.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,042 · **Open issues:** 12,589 · **Last push:** 10h ago

On December 12, 2026, Claude Code released version v2.1.346, introducing the `sandbox.allowNewRepositories` feature for macOS, which allows sandboxed commands to manage git repositories within projects. Additionally, a warning has been added to the `claude plugin uninstall` command to inform users if a plugin's saved options or secrets may remain, along with guidelines for next steps. Among the new issues, the request for an official token-saving plugin by VR Mechatronics (#116620) is generating significant discussion, reflecting ongoing interest in improving chat transitions and management features.

#### 🚀 New Releases
- [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) v2.1.346

#### 🐛 New Issues
- [#116620](https://github.com/anthropics/claude-code/issues/116620) [FEATURE] Official token-saving plugin: planned chat transitions, detached jobs, cache keep-alive (token_saver by VR Mechatronics) `enhancement` `platform:windows` `area:cost` `platform:vscode` 💬5
- [#116617](https://github.com/anthropics/claude-code/issues/116617) [FEATURE] VS Code: compact, non-red permission mode label (icon + "Bypass") `enhancement` `platform:windows` `area:ide` `platform:vscode` 💬1
- [#116605](https://github.com/anthropics/claude-code/issues/116605) Windows desktop app (MSIX): `${CLAUDE_PLUGIN_DATA}` is not expanded in plugin MCP args, so chrome-devtools-mcp fails to start `bug` `platform:windows` `area:mcp` `area:plugins` 💬1
- [#116595](https://github.com/anthropics/claude-code/issues/116595) Desktop (Windows): scheduled-task run leaves the Scheduled section after the "continue" button is pressed following a connection error `bug` `has repro` `platform:windows` `area:desktop` 💬1
- [#116622](https://github.com/anthropics/claude-code/issues/116622) [GitHub integration] `bug` `area:claude-code-web` `platform:web` `github-integration`
- [#116621](https://github.com/anthropics/claude-code/issues/116621) Outbound SSH (port 22) is refused from cloud environments, even with Full network access `enhancement` `area:claude-code-web` `area:networking`
- [#116619](https://github.com/anthropics/claude-code/issues/116619) 하이퍼링크 걸린 것 복붙하면 하이퍼링크 서식제거된채로글자만들어감 `bug` `area:tui`
- [#116618](https://github.com/anthropics/claude-code/issues/116618) no se porque no termina de conseguir lo que quiero la verdad, sigo sin entender… `bug` `area:model` `needs-info`
- [#116616](https://github.com/anthropics/claude-code/issues/116616) [BUG] Remote Control: Edit approval card shows raw "Old text / New text" fields instead of a diff when the path or the changed lines contain non-ASCII characters `bug` `has repro` `platform:linux` `platform:android`
- [#116615](https://github.com/anthropics/claude-code/issues/116615) [Desktop] The "Bypass permissions" chip looks like a warning with a close button `enhancement` `platform:macos` `area:ui` `area:desktop`
- [#116614](https://github.com/anthropics/claude-code/issues/116614) [GitHub integration] `bug` `github-integration`
- [#116613](https://github.com/anthropics/claude-code/issues/116613) I think overall, this is a great feature and a great way finally to be working … `enhancement` `area:desktop`
- [#116612](https://github.com/anthropics/claude-code/issues/116612) In claude code I can see all the detail of what claude is doing. I want this in project threads too. `invalid`
- [#116611](https://github.com/anthropics/claude-code/issues/116611) 대화가 넘어가지 않습니다. `bug` `needs-info`
- [#116609](https://github.com/anthropics/claude-code/issues/116609) [FEATURE] Claude Desktop: let Claude pause on a question it asked asynchronously `enhancement` `area:tools` `area:desktop`
- [#116606](https://github.com/anthropics/claude-code/issues/116606) [BUG] VS Code extension: "Claude's plan" link in the "Accept this plan?" prompt no longer opens the plan file `bug` `has repro` `platform:windows` `platform:vscode`
- [#116608](https://github.com/anthropics/claude-code/issues/116608) [FEATURE] Show actionable handoffs when a Skill needs user input `enhancement` `area:skills`
- [#116607](https://github.com/anthropics/claude-code/issues/116607) [GitHub integration] habibsahne-cmd/OMRANYADAK `bug` `needs-info` `github-integration`

#### 🔒 Closed Issues
- [#99407](https://github.com/anthropics/claude-code/issues/99407) [FEATURE] Shopify connector: connect several stores (development stores) at the same time
- [#102436](https://github.com/anthropics/claude-code/issues/102436) We should be able to turn on and off connectors, skills, etc per project as gen…
- [#99609](https://github.com/anthropics/claude-code/issues/99609) [FEATURE] Approve computer-use request_access ("Request Full Control") from Remote Control mobile app
- [#102390](https://github.com/anthropics/claude-code/issues/102390) Microsoft 365 connector: `read_resource` can't return binary email attachments
- [#106539](https://github.com/anthropics/claude-code/issues/106539) [BUG] Browser tool call stalled 23 min, no timeout; 761,578 tokens wasted
- [#103018](https://github.com/anthropics/claude-code/issues/103018) Desktop Code tab: the built-in ccd_turn tools (task list / end-of-turn box) count against plan limits and are missing from /usage attribution
- [#91463](https://github.com/anthropics/claude-code/issues/91463) Google Drive connector `create_file` always produces Letter-sized Google Docs, ignoring account default and content-level page-size hints
- [#101157](https://github.com/anthropics/claude-code/issues/101157) [BUG] Gmail connector stops returning mail addressed to a Workspace alias after a date; the Gmail app still shows it
- [#96832](https://github.com/anthropics/claude-code/issues/96832) Allow scheduled tasks to enable/disable connectors per run
- [#95178](https://github.com/anthropics/claude-code/issues/95178) Google Drive connector: no granular editing for Docs and Sheets
- [#103105](https://github.com/anthropics/claude-code/issues/103105) [Desktop] open_session_in target focus is refused whenever the caret rests in the chat input, breaking session handoffs
- [#103724](https://github.com/anthropics/claude-code/issues/103724) Scheduled reminder (send_later) reports SUCCEEDED but never runs when the session's OAuth token has expired
- [#108314](https://github.com/anthropics/claude-code/issues/108314) [FEATURE] Let create_session start a cloud session with several repositories, as the web UI can

### OpenAI Codex (`openai/codex`)

**Stars:** 138,035 · **Open issues:** 30,459 · **Last push:** 3h ago

On December 12, 2026, OpenAI Codex released version rust-v0.177.3, with GPT-6.3 Astra becoming the default model available on Amazon Bedrock and Google Vertex AI, along with bug fixes that hid unsupported reasoning options on these platforms. Notable merged features included improvements to the TUI, such as offering a thread-only GPT-6.3 Astra trial and the ability to keep drafts editable while connecting to the Cloud. Significant bug fixes addressed persistent mode enhancements and ensured compatibility for various operational commands. However, several new issues emerged, with one particularly highlighted being the capacity error for the selected model, which has become a recurring frustration for users in tasks executed since December 6.

#### 🚀 New Releases
- [rust-v0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3) 0.177.3

#### ✅ Merged PRs
- [#67412](https://github.com/openai/codex/pull/67412) Build sandboxed V8 with Bazel for Cargo builds of the Code Mode host
- [#67380](https://github.com/openai/codex/pull/67380) Select TUI model defaults by plan and honor upgrade opt-outs
- [#67370](https://github.com/openai/codex/pull/67370) Offer a thread-only GPT-6.3 Astra trial in the TUI
- [#67365](https://github.com/openai/codex/pull/67365) Track visible Cloud threads for Command Center subscriptions
- [#67361](https://github.com/openai/codex/pull/67361) Keep TUI drafts editable while connecting to Cloud
- [#67360](https://github.com/openai/codex/pull/67360) Page older history on demand for preloaded Cloud threads in the TUI
- [#67359](https://github.com/openai/codex/pull/67359) Upgrade `rmcp` to 3.12.1 and preserve MCP client compatibility
- [#67353](https://github.com/openai/codex/pull/67353) Place additional context before `AGENTS.md` instructions
- [#67352](https://github.com/openai/codex/pull/67352) Update when Guardian requests a rationale for scored reviews
- [#67349](https://github.com/openai/codex/pull/67349) Use current chat settings for TUI actions and reload preferences locally
- [#67350](https://github.com/openai/codex/pull/67350) Add 1.5, 3, and 5 MiB bucket boundaries to rollout size histograms
- [#67348](https://github.com/openai/codex/pull/67348) Validate app-server config overrides and preserve saved daemon toggles
- [#67347](https://github.com/openai/codex/pull/67347) Exclude parent reasoning ciphertext from Guardian history
- [#67338](https://github.com/openai/codex/pull/67338) Defer Statsig setup when account credentials have a refresh failure
- [#67337](https://github.com/openai/codex/pull/67337) Initialize `response_tasks` in `ThreadState::default()`
- [#67328](https://github.com/openai/codex/pull/67328) Keep Apps verification prompts open when users steer a turn
- [#67324](https://github.com/openai/codex/pull/67324) Preserve trailing line endings when masking whole credential files
- [#67322](https://github.com/openai/codex/pull/67322) Install and remove remote plugin bundles with their receipts
- [#67321](https://github.com/openai/codex/pull/67321) Retry macOS voice release builds on transient GitHub download failures
- [#67320](https://github.com/openai/codex/pull/67320) Replay unfinished items when clients resume a running thread
- [#67313](https://github.com/openai/codex/pull/67313) Show persistent turn status and let Tab steer in the TUI
- [#67315](https://github.com/openai/codex/pull/67315) Use persistent mode for goals in eligible new TUI chats
- [#67314](https://github.com/openai/codex/pull/67314) Enable persistent mode with `/goal` in the TUI
- [#67312](https://github.com/openai/codex/pull/67312) Add a `/persistent` toggle to the TUI
- [#67306](https://github.com/openai/codex/pull/67306) Add per-command revocation for proxy file credentials
- [#67305](https://github.com/openai/codex/pull/67305) Preload visible cloud threads without selecting them
- [#67304](https://github.com/openai/codex/pull/67304) Scope inherited Bazel skip filters to two Windows test targets
- [#67303](https://github.com/openai/codex/pull/67303) Make model-facing ID maps serializable and share allocation logic
- [#67298](https://github.com/openai/codex/pull/67298) Verify Dot room access against the selected ChatGPT account
- [#67295](https://github.com/openai/codex/pull/67295) Preserve transcript continuity when reconnecting to Cloud
- [#67294](https://github.com/openai/codex/pull/67294) Support built-in ChatGPT skills in Cloud prompts
- [#67292](https://github.com/openai/codex/pull/67292) Require recovery when a sealed realtime handoff is canceled
- [#67291](https://github.com/openai/codex/pull/67291) Keep TUI subagent navigation state with its task
- [#67290](https://github.com/openai/codex/pull/67290) Unload idle V2 child threads with only progress observers
- [#67288](https://github.com/openai/codex/pull/67288) Add an extension lifecycle hook for thread reattach
- [#67286](https://github.com/openai/codex/pull/67286) Extract plugin materialization into a dedicated crate
- [#67285](https://github.com/openai/codex/pull/67285) Track task roots per TUI thread view
- [#67284](https://github.com/openai/codex/pull/67284) Speed up package smoke builds
- [#67280](https://github.com/openai/codex/pull/67280) Group login tests by Bazel shard and split large suites across workers
- [#67279](https://github.com/openai/codex/pull/67279) Expose item revisions on experimental turn summary pages
- [#67278](https://github.com/openai/codex/pull/67278) Support fixed dynamic tool catalogs on ephemeral threads
- [#67276](https://github.com/openai/codex/pull/67276) Add GPT-6.3 Astra to the Codex model catalogs
- [#67275](https://github.com/openai/codex/pull/67275) Estimate streamed WAV audio tokens from complete frames
- [#67273](https://github.com/openai/codex/pull/67273) Resolve plugin metrics against canonical executor paths
- [#67272](https://github.com/openai/codex/pull/67272) Batch Bazel libtest shard selection for Codex CLI suites
- [#67268](https://github.com/openai/codex/pull/67268) Keep visible Cloud threads subscribed across navigation
- [#67263](https://github.com/openai/codex/pull/67263) Enable concurrent exec-server requests by default
- [#67262](https://github.com/openai/codex/pull/67262) Add opt-in Seatbelt protection for credential files

#### 🐛 New Issues
- [#67440](https://github.com/openai/codex/issues/67440) This content can’t be shown `bug` `CLI` `safety-check` 💬2
- [#67418](https://github.com/openai/codex/issues/67418) rollout flush() is userspace-only: durability contract differs from the realtime seal path, with no regression coverage `documentation` `CLI` `session` 💬2
- [#67447](https://github.com/openai/codex/issues/67447) Account-specific persistent 'Selected model is at capacity' with 306-374s server_overloaded backoff after first turn (Plus + Credits) `bug` `rate-limits` `app` `connectivity` 💬1
- [#67446](https://github.com/openai/codex/issues/67446) Model Refuses Non Harmfull work and Prompts for daybreak `bug` `model-behavior` `CLI` 💬1
- [#67445](https://github.com/openai/codex/issues/67445) MCP servers stopped working `bug` `windows-os` `mcp` `app` 💬1
- [#67443](https://github.com/openai/codex/issues/67443) Feature Request: Individual Conversation Export and Cross-Product Context Transfer `enhancement` `app` `session` 💬1
- [#67441](https://github.com/openai/codex/issues/67441) [Windows Desktop 26.1209.22210] Computer Use and local shell fail with MXC 0x8007000F on dual-boot PC `bug` `windows-os` `sandbox` `app` 💬1
- [#67438](https://github.com/openai/codex/issues/67438) [Windows] Filter the Codex sidebar by whether a project has a folder on this PC `enhancement` `windows-os` `app` 💬1
- [#67437](https://github.com/openai/codex/issues/67437) Selected model is at capacity. Please try a different model. `bug` `rate-limits` `app` `connectivity` 💬1
- [#67407](https://github.com/openai/codex/issues/67407) Codex safety reviewer incorrectly reports nonexistent files as existing, causing repeated write denials and session interruption `bug` `model-behavior` `windows-os` `mcp` 💬1
- [#67435](https://github.com/openai/codex/issues/67435) Intermittent Codex CLI capacity errors hide a 323-second retry behind “Working” despite available quota `bug` `TUI` `CLI` `connectivity` 💬1
- [#67428](https://github.com/openai/codex/issues/67428) gpt-6.3-astra: "Selected model is at capacity" 21 times in one codex exec task, 0% usage, stalls since Dec 6 `bug` `exec` `rate-limits` `CLI` 💬1
- [#67431](https://github.com/openai/codex/issues/67431) [Windows] GPT-6.3 Astra missing from model picker when using a custom API provider `bug` `windows-os` `custom-model` `app` 💬1
- [#67448](https://github.com/openai/codex/issues/67448) GitHub connector does not support GitHub Discussions `enhancement`
- [#67444](https://github.com/openai/codex/issues/67444) Same-host Remote Control project reassignment blocked by legacy workspace folder containment `bug` `app` `session` `remote`
- [#67442](https://github.com/openai/codex/issues/67442) Codex Nix flake fails on missing h3 dependency hash `bug` `CLI`
- [#67439](https://github.com/openai/codex/issues/67439) Bug: AsciiDoc content is displayed as raw markup in the ChatGPT Android app `bug`
- [#67434](https://github.com/openai/codex/issues/67434) [Windows][Dots] ChatGPT Desktop freezes for tens of seconds when switching to an existing Dot chat `bug` `windows-os` `app` `performance`
- [#67436](https://github.com/openai/codex/issues/67436) Add haptic feedback when Codex Remote connects on iPhone `enhancement` `iOS` `remote`
- [#67433](https://github.com/openai/codex/issues/67433) Assistant cannot retrieve arbitrary earlier messages from the current conversation `enhancement` `model-behavior` `context`

#### 🔒 Closed Issues
- [#33846](https://github.com/openai/codex/issues/33846) Proposal: trinity / trinity-ultra — multi-provider consensus review skills for .codex/skills
- [#53386](https://github.com/openai/codex/issues/53386) [macOS][Pets] Character intermittently disappears after waking Mac while the bar remains visible

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 109,909 · **Open issues:** 838 · **Last push:** 10h ago

On December 12, 2026, Gemini CLI released v0.75.0-nightly.20261212.g2ecf9dce4, which includes several important fixes such as stopping InvalidStream and hook-terminated turns from falling through to checkNextSpeaker, as well as recognizing symlinked agent markdown files. Other notable merged pull requests addressed issues with background PID parsing by skipping unrecognized non-numeric lines and validating the Vertex region format during workspace .env loading. There were no new issues reported in the last 24 hours, indicating a stable development environment. Overall, it was a productive day focused on refining core functionalities and enhancing usability.

#### 🚀 New Releases
- [v0.75.0-nightly.20261212.g2ecf9dce4](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-nightly.20261212.g2ecf9dce4) Release v0.75.0-nightly.20261212.g2ecf9dce4

#### ✅ Merged PRs
- [#30760](https://github.com/google-gemini/gemini-cli/pull/30760) fix(core,cli): validate Vertex region format and workspace .env loading
- [#30750](https://github.com/google-gemini/gemini-cli/pull/30750) fix(core): skip unrecognized non-numeric lines in background PID parsing
- [#30722](https://github.com/google-gemini/gemini-cli/pull/30722) fix(core): recognize symlinked agent markdown files
- [#30731](https://github.com/google-gemini/gemini-cli/pull/30731) fix(core): stop InvalidStream and hook-terminated turns from falling through to checkNextSpeaker

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,560 · **Open issues:** 2,221 · **Last push:** 10h ago

On December 12, 2026, GitHub Copilot CLI released v1.0.126-2, which fixes various issues including maintaining automatic tool approval when a required managed settings refresh fails, resolving conversation compaction failures for long argument names, and allowing users to easily revert pasted file paths. This release follows v1.0.126-1, which improved error explanations for connection failures and decreased delays after sleep, among other fixes. Notably, new issues were raised, including #5745 regarding the loading of GitHub organization custom instructions and #5750 addressing managed settings refresh conflicts with borrowed subagent sessions. Other new issues highlight challenges with managed policy applications and the Entra broker MCP sign-in. Overall, while key updates were made, ongoing concerns about policy management and plugin functionalities were prominent.

#### 🚀 New Releases
- [v1.0.126-2](https://github.com/github/copilot-cli/releases/tag/v1.0.126-2) 1.0.126-2
- [v1.0.126-1](https://github.com/github/copilot-cli/releases/tag/v1.0.126-1) 1.0.126-1
- [v1.0.126-0](https://github.com/github/copilot-cli/releases/tag/v1.0.126-0) 1.0.126-0
- [v1.0.125](https://github.com/github/copilot-cli/releases/tag/v1.0.125) 1.0.125

#### 🐛 New Issues
- [#5745](https://github.com/github/copilot-cli/issues/5745) Load GitHub organization custom instructions (org Copilot settings) in Copilot CLI (parity with IDEs) `area:enterprise` `area:context-memory`
- [#5750](https://github.com/github/copilot-cli/issues/5750) 1.0.124: Periodic managedSettings refresh races with borrowed subagent sessions, treats outcome "Superseded" as Failed, and permanently latches policy_failed: true `area:agents` `area:enterprise` `area:mcp` 💬3
- [#5743](https://github.com/github/copilot-cli/issues/5743) Entra broker MCP sign-in is not reused by later sessions; `copilot -p` fails with InteractionRequired `area:authentication` `area:mcp` 💬1
- [#5744](https://github.com/github/copilot-cli/issues/5744) Managed policy refresh fails with no policy configured and leaves queued turns paused `area:enterprise` `area:mcp` 💬1
- [#5752](https://github.com/github/copilot-cli/issues/5752) Managed MCP/plugin policy application fails ("Superseded"/"Failed") although no policy is configured; queued turns stay paused 💬1
- [#5741](https://github.com/github/copilot-cli/issues/5741) BYOK-only usage in desktop app still decreases premium request / AI Credits balance `area:models` 💬1
- [#5751](https://github.com/github/copilot-cli/issues/5751) /compact misses the prompt cache because its summary request changes the system prompt and tool_choice `area:context-memory`
- [#5749](https://github.com/github/copilot-cli/issues/5749) Copilot Fusion: no model notice for Critique-pattern turns, so the last Single-turn notice looks like the active model `area:models`
- [#5748](https://github.com/github/copilot-cli/issues/5748) Message bookmarks in GitHub Copilot CLI `area:sessions`
- [#5747](https://github.com/github/copilot-cli/issues/5747) Repeated HTTP 422 cybersecurity false positives during ordinary coding `area:models`
- [#5746](https://github.com/github/copilot-cli/issues/5746) LSP tool is too limited to stand in for grep/view/edit: add symbol ranges, code actions and diagnostics `area:tools`
- [#5742](https://github.com/github/copilot-cli/issues/5742) Recorded reasoning summary missing from interactive timeline on Windows (1.0.119) `area:models` `area:terminal-rendering`
- [#5740](https://github.com/github/copilot-cli/issues/5740) External plugin MCP server loads, but declared plugin skill is missing from /skills `area:plugins`

#### 🔒 Closed Issues
- [#4695](https://github.com/github/copilot-cli/issues/4695) MCP OAuth tokens for HTTP servers not reliably reused across sessions — duplicate cache-key entries force repeated re-auth
- [#4935](https://github.com/github/copilot-cli/issues/4935) Built-in Slack MCP integration requests full scope superset even when only read tools are exposed
- [#4923](https://github.com/github/copilot-cli/issues/4923) MCP OAuth: Figma token exchange fails with "Failed to parse server response" (distinct from #4870 / #4906)
- [#5744](https://github.com/github/copilot-cli/issues/5744) Managed policy refresh fails with no policy configured and leaves queued turns paused
- [#5665](https://github.com/github/copilot-cli/issues/5665) Recurring /every schedule silently misses trigger despite active session on macOS
- [#5752](https://github.com/github/copilot-cli/issues/5752) Managed MCP/plugin policy application fails ("Superseded"/"Failed") although no policy is configured; queued turns stay paused

### OpenCode (`anomalyco/opencode`)

**Stars:** 232,575 · **Open issues:** 4,349 · **Last push:** <1h ago

In the last 24 hours, OpenCode released process-daemon v0.6.1, along with the new terminal client opencode-native 0.1.0-preview.6, which is written in Rust and mirrors the existing `opencode` TUI experience, though it is still in preview. Noteworthy merged pull requests included documentation updates for the Console API protocol, the deprecation of the Seaglass Alpha Free console, and various fixes that improve app performance and stability, such as keeping the customized sidebar's scroll position and maintaining idle terminal sockets behind proxies. Among the newly reported issues, a significant problem was identified where pressing Esc right after sending a prompt deletes that prompt instead of interrupting it, which has garnered attention from multiple users.

#### 🚀 New Releases
- [process-daemon-v0.6.1](https://github.com/anomalyco/opencode/releases/tag/process-daemon-v0.6.1) process-daemon v0.6.1
- [cli-rs-v0.1.0-preview.6](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.6) opencode-native 0.1.0-preview.6

#### ✅ Merged PRs
- [#70377](https://github.com/anomalyco/opencode/pull/70377) docs: add Console API protocol and media guides
- [#70373](https://github.com/anomalyco/opencode/pull/70373) docs: remove DeepSeek V4.1 Flash Fast from Go
- [#70368](https://github.com/anomalyco/opencode/pull/70368) docs(console): deprecate Seaglass Alpha Free
- [#69820](https://github.com/anomalyco/opencode/pull/69820) chore: update nix node_modules hashes
- [#70329](https://github.com/anomalyco/opencode/pull/70329) test(app): wait for documents and panel focus in flaky review e2e tests
- [#70330](https://github.com/anomalyco/opencode/pull/70330) test(app): pause the clock in the sign-in bar confirmation test
- [#70334](https://github.com/anomalyco/opencode/pull/70334) test(app): wait for the add menu to return focus before navigating composer history
- [#69965](https://github.com/anomalyco/opencode/pull/69965) fix(server): fall back to loopback when network interface enumeration fails
- [#69924](https://github.com/anomalyco/opencode/pull/69924) fix(app): keep the customized sidebar's scroll position when closing a tab
- [#69952](https://github.com/anomalyco/opencode/pull/69952) fix(app): show the environment hint only for env-connected providers
- [#69978](https://github.com/anomalyco/opencode/pull/69978) fix(app): show the sidebar spinner only on the busy subagent row
- [#70313](https://github.com/anomalyco/opencode/pull/70313) fix(core): keep external model transform edits on configured canonical aliases
- [#70302](https://github.com/anomalyco/opencode/pull/70302) fix(server): keep idle persistent terminal sockets alive behind proxies
- [#69990](https://github.com/anomalyco/opencode/pull/69990) fix(core): don't restart server plugins when only a local GUI bundle changes
- [#70352](https://github.com/anomalyco/opencode/pull/70352) docs(ai): add a decisions docs region and join the embeddings imports
- [#69692](https://github.com/anomalyco/opencode/pull/69692) fix(core): send MCP tool schemas in the same key order from saved and live listings
- [#70349](https://github.com/anomalyco/opencode/pull/70349) docs(ai): simplify bash-agent hero snippet with zod and streaming loop

#### 🐛 New Issues
- [#70071](https://github.com/anomalyco/opencode/issues/70071) tui: pressing Esc right after sending a prompt reverts and deletes that prompt instead of interrupting `type/bug` `area/tui` `version/v2` `platform/macos` 💬4
- [#70315](https://github.com/anomalyco/opencode/issues/70315) app: model shortcut tests race the initial variant selection on Windows 💬3
- [#70369](https://github.com/anomalyco/opencode/issues/70369) websearch: fabricated results splice verbatim session context into fake news pages `type/bug` `area/core` `version/v2` `platform/windows` 💬3
- [#70310](https://github.com/anomalyco/opencode/issues/70310) plugin cache: a key directory whose spec is no longer configured is never reclaimed `type/bug` `status/repro-simulated` `area/plugins` `version/v2` 💬3
- [#70374](https://github.com/anomalyco/opencode/issues/70374) Background service daemon ignores OPENCODE_CONFIG/OPENCODE_CONFIG_DIR/OPENCODE_CONFIG_CONTENT; only --standalone honours them `type/feature` `area/service` `version/v2` `platform/linux` 💬2
- [#70321](https://github.com/anomalyco/opencode/issues/70321) TUI reconnect test can miss the reconnecting state and time out 💬2
- [#70318](https://github.com/anomalyco/opencode/issues/70318) app: review tests intermittently miss the Markdown tab and Review menu item `status/repro-simulated` 💬2
- [#70327](https://github.com/anomalyco/opencode/issues/70327) Sign-in import confirmation test can miss the five-second deadline on Windows `status/repro-simulated` 💬2
- [#70320](https://github.com/anomalyco/opencode/issues/70320) Composer history component test intermittently misses ArrowDown after opening the file picker `status/repro-simulated` 💬2
- [#70307](https://github.com/anomalyco/opencode/issues/70307) Configured canonical models drop headers added by external ctx.model.transform `reproduced` `type/bug` `area/plugins` `version/v2` 💬2
- [#70322](https://github.com/anomalyco/opencode/issues/70322) Windows CI reports the generated provider registry as stale on clean checkouts `reproduced` 💬2
- [#70382](https://github.com/anomalyco/opencode/issues/70382) OpenCode free usage limit reached when using Cloudflare Warp 1.1.1.1 DNS `type/bug` `area/network` `inference/free-tier` `version/v2` 💬1
- [#70268](https://github.com/anomalyco/opencode/issues/70268) Channel switch does not migrate user state (service config, TUI storage) `type/feature` `area/service` `version/v2` `platform/nix` 💬1
- [#70380](https://github.com/anomalyco/opencode/issues/70380) I already purchased but limit is not revoked `type/support` 💬1
- [#70376](https://github.com/anomalyco/opencode/issues/70376) [FEATURE]: OpenCode Go: add GPT-6.3 Astra xhigh and Claude Fable 5.2 xhigh at Go subscription pricing `type/feature` `area/core` `inference/go` `version/v2` 💬1
- [#70372](https://github.com/anomalyco/opencode/issues/70372) [FEATURE]: Setting to stop image paste from inserting an @mention `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#70371](https://github.com/anomalyco/opencode/issues/70371) OpenCode Desktop v2.5.1: Remote access tunnel times out on Windows while mobile push notifications still work `triaging` `type/bug` `area/network` `version/v2` 💬1
- [#70367](https://github.com/anomalyco/opencode/issues/70367) compaction: auto-compaction loops on gpt-6.3-astra xhigh at ~231k (ChatGPT OAuth) `type/bug` `area/core` `version/v2` `platform/wsl` 💬1
- [#70366](https://github.com/anomalyco/opencode/issues/70366) [FEATURE]: desktop: full screen for the inline video player in the session timeline `type/feature` `area/desktop` `version/v2` `platform/macos` 💬1
- [#70365](https://github.com/anomalyco/opencode/issues/70365) [FEATURE]: Optional confirmation before archiving a session `type/feature` `area/desktop` `version/v2` 💬1
- [#70363](https://github.com/anomalyco/opencode/issues/70363) browser: read-only screenshot fails with "Permission denied: edit" `type/bug` `status/repro-plausible` `area/core` `version/v2` 💬1
- [#70361](https://github.com/anomalyco/opencode/issues/70361) goal: 30-minute idle watchdog pause is hardcoded and not configurable `type/feature` `area/plugins` `version/v2` `platform/linux` 💬1
- [#70357](https://github.com/anomalyco/opencode/issues/70357) Windows CLI: `opencode session list` fails `type/bug` `area/cli` `version/v2` `platform/windows` 💬1
- [#70356](https://github.com/anomalyco/opencode/issues/70356) A single step can stream reasoning indefinitely and silently block all queued input (observed: 17m19s, 11,525 reasoning parts, 0 tool calls) `type/feature` `area/core` `version/v2` `platform/macos` 💬1
- [#70360](https://github.com/anomalyco/opencode/issues/70360) desktop: embedded browser tab crashes when switching views on macOS (renderer exit code 5)

#### 🔒 Closed Issues
- [#69999](https://github.com/anomalyco/opencode/issues/69999) PWA terminal keeps getting disconnected
- [#68430](https://github.com/anomalyco/opencode/issues/68430) [BUG] openai-compatible-responses drops response.reasoning_text.delta — reasoning from vLLM shows nothing until the end
- [#69962](https://github.com/anomalyco/opencode/issues/69962) Server /api/info returns 500 when os.networkInterfaces() throws (glibc on Android)
- [#69686](https://github.com/anomalyco/opencode/issues/69686) MCP tool schemas use a different key order on the first request of a session, breaking prefix caching on turn 2
- [#70318](https://github.com/anomalyco/opencode/issues/70318) app: review tests intermittently miss the Markdown tab and Review menu item
- [#70327](https://github.com/anomalyco/opencode/issues/70327) Sign-in import confirmation test can miss the five-second deadline on Windows
- [#70320](https://github.com/anomalyco/opencode/issues/70320) Composer history component test intermittently misses ArrowDown after opening the file picker
- [#69923](https://github.com/anomalyco/opencode/issues/69923) desktop: customized sidebar scrolls to top when closing a tab
- [#69943](https://github.com/anomalyco/opencode/issues/69943) [bug] Providers settings say "Connected from your environment variables" for providers with no environment connection
- [#69976](https://github.com/anomalyco/opencode/issues/69976) desktop: all sibling subagent rows show the spinner while only one is working
- [#70307](https://github.com/anomalyco/opencode/issues/70307) Configured canonical models drop headers added by external ctx.model.transform
- [#69988](https://github.com/anomalyco/opencode/issues/69988) session: running turn fails with ModelUnavailableError when a local plugin rebuild reloads the instance before provider plugins re-publish their models
- [#70322](https://github.com/anomalyco/opencode/issues/70322) Windows CI reports the generated provider registry as stale on clean checkouts
- [#70382](https://github.com/anomalyco/opencode/issues/70382) OpenCode free usage limit reached when using Cloudflare Warp 1.1.1.1 DNS
- [#70380](https://github.com/anomalyco/opencode/issues/70380) I already purchased but limit is not revoked
- [#69810](https://github.com/anomalyco/opencode/issues/69810) Add resumable cursor pagination to grep results

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,319 · **Open issues:** 2,646 · **Last push:** <1h ago

On December 12, 2026, Qwen Code released version v0.29.10, which introduced a feature in the Web Shell that now lists active pull requests and promotes the newest one in summary badges throughout the interface. Additionally, an SDK TypeScript version v0.1.51 and Qwen Code Desktop v0.29.10 were also made available, both bundling the CLI version 0.29.10. Significant merged features included the addition of independent Action parking idle delay and enhancements to the web-shell to show recorded autofix PR activity, alongside critical fixes addressing summary presentation and session management. Notably, a new issue was raised regarding a failure in the CI process related to hosted harness telemetry tests, indicating potential challenges in the integration process.

#### 🚀 New Releases
- [v0.29.10](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10) Release v0.29.10
- [sdk-typescript-v0.1.51](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.51) SDK TypeScript Release v0.1.51
- [desktop-v0.29.10](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.10) Qwen Code Desktop v0.29.10

#### ✅ Merged PRs
- [#20126](https://github.com/QwenLM/qwen-code/pull/20126) feat(managed-agent): Add independent Action parking idle delay
- [#20034](https://github.com/QwenLM/qwen-code/pull/20034) test(web-shell): pin the popover-layer keyCode 229 composing guard
- [#20067](https://github.com/QwenLM/qwen-code/pull/20067) feat(managed-agent): add RocketMQ EventTransport client config and Helm integration
- [#20083](https://github.com/QwenLM/qwen-code/pull/20083) feat(web-shell): show recorded autofix PR watch activity and fix outcomes
- [#19871](https://github.com/QwenLM/qwen-code/pull/19871) fix(core): address PR #19853 streaming tool dispatch review follow-ups
- [#19886](https://github.com/QwenLM/qwen-code/pull/19886) feat(web-shell): deduplicate outer SSE in Split View and multiplex multi-session SSE streams
- [#20113](https://github.com/QwenLM/qwen-code/pull/20113) refactor(serve): move live-session-source to the serve package
- [#20040](https://github.com/QwenLM/qwen-code/pull/20040) fix(core): bound annotated catalog carriage and close review follow-ups

#### 🐛 New Issues
- [#20106](https://github.com/QwenLM/qwen-code/issues/20106) Main CI failed: Qwen Code CI — src/serve/hosted-harness-telemetry.test.ts > … > wraps extension-command approval waits in tool.blocked_on_us… `status/needs-triage` `type/bug` 💬10
- [#20037](https://github.com/QwenLM/qwen-code/issues/20037) feat(managed-agent): Complete Action parking §7 rollout measurements and enablement gate `priority/P2` `type/feature-request` `category/core` `scope/session-management` 💬4
- [#20115](https://github.com/QwenLM/qwen-code/issues/20115) One oversized image makes the 400-media retry drop every image in the request, reported as "model does not support image input" `priority/P2` `type/bug` `category/core` `scope/content-generation` 💬4
- [#20136](https://github.com/QwenLM/qwen-code/issues/20136) 我优化了一下语音功能允许在当前会话进行操作，而不只是在独立的目录，而且记录了上下文 `priority/P3` `type/feature-request` `category/ui` `need-discussion` 💬3
- [#20027](https://github.com/QwenLM/qwen-code/issues/20027) ACP shared loop: PreToolUse context survives a turn cancelled while the client is told about the result `priority/P2` `type/bug` `roadmap/hooks-events` `scope/cli` 💬3
- [#20026](https://github.com/QwenLM/qwen-code/issues/20026) ACP shared loop: a lost Runtime call outcome with a socket cause fails the turn without its error kind `priority/P2` `type/bug` `daemon` `scope/cli` 💬3
- [#20025](https://github.com/QwenLM/qwen-code/issues/20025) core: a PermissionRequest hook replacement never releases the invocation it supersedes `priority/P3` `type/bug` `roadmap/hooks-events` `scope/core` 💬3
- [#20120](https://github.com/QwenLM/qwen-code/issues/20120) deflake: packages/cli/src/serve/hosted-harness-telemetry.test.ts › Hosted Harness internal trace propagation > wraps extension-command approval waits in tool.blocked_on_user for allow and park without orphan tool spans `priority/P3` `scope/testing` `status/ready-for-agent` `autofix/skip` 💬3
- [#20098](https://github.com/QwenLM/qwen-code/issues/20098) fix(serve): key mergeSummaryPrs by (number, canonicalUrl) so cross-repo same-numbered PR twins are not dropped from catalog listings `priority/P2` `type/bug` `daemon` `scope/cli` 💬3
- [#20099](https://github.com/QwenLM/qwen-code/issues/20099) deflake: packages/web-shell/client/e2e/web-shell.settings-mobile.mobile.spec.ts › mobile settings deep-link, category reorg, scroll-into-view, and Daemon cross-links @smoke `priority/P2` `type/bug` `status/ready-for-agent` `autofix/skip` 💬3
- [#20094](https://github.com/QwenLM/qwen-code/issues/20094) deflake: scripts/tests/qwen-autofix-verification-workflow.test.js › review verification gate: baseline A/B on deterministic rejection › attributes deletions, empty files, renames and octopus merges correctly `priority/P2` `type/bug` `category/development` `scope/testing` 💬3
- [#20086](https://github.com/QwenLM/qwen-code/issues/20086) deflake: packages/cli/src/serve/hosted-harness-work-poll.test.ts › Hosted Harness work poll › waits for a Session claim load before running its channel requests without blocking other Sessions `priority/P2` `type/bug` `category/cli` `scope/testing` 💬3
- [#20078](https://github.com/QwenLM/qwen-code/issues/20078) deflake: scripts/tests/release-workflow.test.js › release workflow > clamps a malformed label-release-prs concurrency knob instead of disabling the throttle `type/bug` `category/development` `scope/ci-cd` `status/ready-for-agent` 💬3
- [#20137](https://github.com/QwenLM/qwen-code/issues/20137) feat(serve): support sessionId follow-ups and POST /session/:id/sub-sessions across linked daemons `priority/P2` `type/feature-request` `daemon` 💬2
- [#20135](https://github.com/QwenLM/qwen-code/issues/20135) read_file downscales images below the vision window the endpoint advertises, and fine detail comes back hallucinated `priority/P2` `type/bug` `category/tools` `scope/file-operations` 💬2
- [#20084](https://github.com/QwenLM/qwen-code/issues/20084) ci: Approval gate stays pending after a maintainer approves a fork PR `priority/P1` `status/needs-triage` `type/bug` `scope/ci-cd` 💬2
- [#20066](https://github.com/QwenLM/qwen-code/issues/20066) Windows CI accepts real 8.3 temp paths in the short-alias check `priority/P2` `type/bug` `scope/windows` `scope/ci-cd` 💬2
- [#20092](https://github.com/QwenLM/qwen-code/issues/20092) deflake: scripts/tests/release-workflow.test.js › release workflow › clamps a malformed label-release-prs concurrency knob instead of disabling the throttle `status/ready-for-agent` `autofix/skip` 💬2
- [#20091](https://github.com/QwenLM/qwen-code/issues/20091) VSCode IDE Companion Release Failed for 0.29.10 on 2026-12-12 💬1
- [#20064](https://github.com/QwenLM/qwen-code/issues/20064) Release Failed for v0.29.9-nightly.20261211.2252cd31 on 2026-12-11 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#20060](https://github.com/QwenLM/qwen-code/issues/20060) Release Failed for v0.29.10 on 2026-12-11 `type/bug` `status/ready-for-agent` `autofix/skip` 💬1
- [#20108](https://github.com/QwenLM/qwen-code/issues/20108) Main CI failed: Managed Agent gate — WorkspaceFileUploadStoreTest.overlappingUploadProcessesShareStorageButExcludePhysicalFencing `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#18258](https://github.com/QwenLM/qwen-code/issues/18258) Main CI failed: Managed Agent gate — HostedMonitorRunFaultGatesIT.fg8cProcessCrashesNeverDuplicateOrFabricateOnMySql (+28 more)
- [#15712](https://github.com/QwenLM/qwen-code/issues/15712) Main CI failed: E2E Tests — interactive/tui-foreground-shell.test.ts > keeps PTY bytes and composer drafts with their actual input owner
- [#14957](https://github.com/QwenLM/qwen-code/issues/14957) Main CI failed: E2E Tests — no test identified (latest: 2026-12-12)
- [#20106](https://github.com/QwenLM/qwen-code/issues/20106) Main CI failed: Qwen Code CI — src/serve/hosted-harness-telemetry.test.ts > … > wraps extension-command approval waits in tool.blocked_on_us…
- [#17687](https://github.com/QwenLM/qwen-code/issues/17687) Python SDK query shutdown can leave stdout undrained after child exit
- [#18889](https://github.com/QwenLM/qwen-code/issues/18889) Python SDK ignores an explicit destination ID when forking a session
- [#19915](https://github.com/QwenLM/qwen-code/issues/19915) Release Failed for v0.29.8-nightly.20261210.7bdee4b1 on 2026-12-10
- [#18739](https://github.com/QwenLM/qwen-code/issues/18739) Web Shell “Stash changes and update” silently loses index-only changes
- [#20084](https://github.com/QwenLM/qwen-code/issues/20084) ci: Approval gate stays pending after a maintainer approves a fork PR
- [#20066](https://github.com/QwenLM/qwen-code/issues/20066) Windows CI accepts real 8.3 temp paths in the short-alias check
- [#19632](https://github.com/QwenLM/qwen-code/issues/19632) Omni media tools save a cut-off answer as a complete OCR, caption or transcript
- [#17872](https://github.com/QwenLM/qwen-code/issues/17872) Python SDK: preserve captured close errors across later control calls
- [#17493](https://github.com/QwenLM/qwen-code/issues/17493) bug(sdk-python): close can return while a concurrently starting child remains alive
- [#17596](https://github.com/QwenLM/qwen-code/issues/17596) Python SDK stops draining a long stderr line and blocks the child process
- [#17972](https://github.com/QwenLM/qwen-code/issues/17972) Python SDK accepts nonfinite deadlines and bypasses timeout validation for explicit objects
- [#19261](https://github.com/QwenLM/qwen-code/issues/19261) Main CI failed: Qwen Code CI — src/serve/server/session-list.test.ts > … > wires the 30s watched catalog cache and invalidates via real fs.w…
- [#20064](https://github.com/QwenLM/qwen-code/issues/20064) Release Failed for v0.29.9-nightly.20261211.2252cd31 on 2026-12-11
- [#20060](https://github.com/QwenLM/qwen-code/issues/20060) Release Failed for v0.29.10 on 2026-12-11
- [#18360](https://github.com/QwenLM/qwen-code/issues/18360) Web Shell uses the primary model on a locked secondary workspace welcome page

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py
- [#1975](https://github.com/anthropics/skills/pull/1975) pptx: reject --cols below 1 in thumbnail.py

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 396,034 · **Open issues:** 10,464 · **Last push:** <1h ago

On December 12, 2026, OpenClaw released v2026.12.10, introducing support for ChatGPT subscription users through the GPT-6.3 Astra model, which can now maintain reasoning across tool calls when using the Persistent option. Additionally, the v2026.12.12-beta.1 version allows knowledge acquisition from Notion pages and includes updates for Google AI Ultra subscribers to access Gemini web search without separate API keys. Significant merged pull requests addressed various fixes, including maintaining confirmed automation reports after queue errors and refining UI functionality to keep transcripts visible during scroll actions. However, several new issues arose, including a bug where cron jobs with specific session targets were silently dropping results, indicating ongoing challenges in system reliability.

#### 🚀 New Releases
- [v2026.12.10](https://github.com/openclaw/openclaw/releases/tag/v2026.12.10) openclaw 2026.12.10
- [v2026.12.12-beta.1](https://github.com/openclaw/openclaw/releases/tag/v2026.12.12-beta.1) openclaw 2026.12.12-beta.1
- [v2026.12.9](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9) openclaw 2026.12.9

#### ✅ Merged PRs
- [#218784](https://github.com/openclaw/openclaw/pull/218784) fix: keep confirmed automation reports after queue errors
- [#217902](https://github.com/openclaw/openclaw/pull/217902) fix(sandbox): stage message tool downloaded media into calling sandbox
- [#219246](https://github.com/openclaw/openclaw/pull/219246) fix(acpx): stop native chats after the final reply is delivered
- [#219257](https://github.com/openclaw/openclaw/pull/219257) docs: explain how to keep heartbeat checklists across scratch updates
- [#217760](https://github.com/openclaw/openclaw/pull/217760) fix(update): keep bundled plugin dependency links working after a git-install update
- [#218432](https://github.com/openclaw/openclaw/pull/218432) fix: explain why sandbox binds are refused
- [#218021](https://github.com/openclaw/openclaw/pull/218021) fix: let users list and approve devices offline without a token
- [#219222](https://github.com/openclaw/openclaw/pull/219222) fix(ui): keep transcript rows visible during wheel jumps
- [#219250](https://github.com/openclaw/openclaw/pull/219250) refactor: simplify web and speech mocks in capability CLI tests
- [#219216](https://github.com/openclaw/openclaw/pull/219216) fix: preserve Swarm structured results across Gateway restarts
- [#219187](https://github.com/openclaw/openclaw/pull/219187) fix(ui): start a goal from a pasted-text card
- [#219055](https://github.com/openclaw/openclaw/pull/219055) fix: let Windows installs finish when the CLI prints a warning
- [#218819](https://github.com/openclaw/openclaw/pull/218819) fix: stop repeating answered Slack DM batches in thread history
- [#219232](https://github.com/openclaw/openclaw/pull/219232) fix(doctor): stop flagging sandbox defaults as Skill Workshop failures
- [#219195](https://github.com/openclaw/openclaw/pull/219195) fix: let Git installs retry after a version refusal with a nested prefix
- [#219029](https://github.com/openclaw/openclaw/pull/219029) fix(ios): explain when a role limits access instead of asking users to pair again
- [#219221](https://github.com/openclaw/openclaw/pull/219221) test: scope synthetic report transport to the HTTP reader
- [#218733](https://github.com/openclaw/openclaw/pull/218733) fix: expose configured MCP servers in native Antigravity and ACP chats
- [#219206](https://github.com/openclaw/openclaw/pull/219206) chore: use real auth resolution in gateway run tests
- [#219219](https://github.com/openclaw/openclaw/pull/219219) fix(cron): let isolated runs start when the Gateway is busy
- [#219218](https://github.com/openclaw/openclaw/pull/219218) test: verify worktree row updates after the projection settles
- [#219217](https://github.com/openclaw/openclaw/pull/219217) fix(ci): keep type-only imports out of runtime edge scans
- [#219177](https://github.com/openclaw/openclaw/pull/219177) fix: restore chat drafts and mentions when canceling Edit goal
- [#214962](https://github.com/openclaw/openclaw/pull/214962) fix(doctor): preserve CLI runtime pins for channel and hook overrides
- [#219175](https://github.com/openclaw/openclaw/pull/219175) fix: let Runway animate larger local images
- [#219154](https://github.com/openclaw/openclaw/pull/219154) fix: stop retrying command automations when requester access is refused
- [#218682](https://github.com/openclaw/openclaw/pull/218682) fix: keep saved subagent results from repeating after a Gateway restart
- [#218516](https://github.com/openclaw/openclaw/pull/218516) fix: keep attach handoff credentials out of file logs
- [#218314](https://github.com/openclaw/openclaw/pull/218314) docs: review paired devices after Gateway auth rotation
- [#219118](https://github.com/openclaw/openclaw/pull/219118) fix(test): keep Windows worker tests within the setup deadline
- [#219186](https://github.com/openclaw/openclaw/pull/219186) fix(gateway): isolate worktree naming tests when cleanup fails
- [#219174](https://github.com/openclaw/openclaw/pull/219174) refactor(cli): simplify checks for unwanted imports during help
- [#217301](https://github.com/openclaw/openclaw/pull/217301) fix: audit mutable sender keys in global and agent tool policies
- [#219160](https://github.com/openclaw/openclaw/pull/219160) fix(wear): restore Send again when a notification reply fails while disconnected
- [#218999](https://github.com/openclaw/openclaw/pull/218999) fix: keep screenshot and text corrections in order for fresh Claude CLI forks
- [#194090](https://github.com/openclaw/openclaw/pull/194090) fix(android): keep large videos from blocking later chat messages
- [#219165](https://github.com/openclaw/openclaw/pull/219165) fix: let scheduled message tests pass the Claude CLI version check
- [#219158](https://github.com/openclaw/openclaw/pull/219158) fix(ui): keep visible chat text steady while scrolling up
- [#219147](https://github.com/openclaw/openclaw/pull/219147) perf(gateway): avoid unused live agent delivery
- [#219031](https://github.com/openclaw/openclaw/pull/219031) fix: restore local embeddings when plugins run in a child process
- [#219149](https://github.com/openclaw/openclaw/pull/219149) chore(release): update appcast for 2026.12.9
- [#219109](https://github.com/openclaw/openclaw/pull/219109) fix(node): check for updates when the Gateway reconnects
- [#218898](https://github.com/openclaw/openclaw/pull/218898) fix: stop restricted Antigravity chats calling blocked tools
- [#219132](https://github.com/openclaw/openclaw/pull/219132) chore: simplify Gateway restart notification tests
- [#219003](https://github.com/openclaw/openclaw/pull/219003) fix: let Team Reports reach configured private GitHub servers
- [#218843](https://github.com/openclaw/openclaw/pull/218843) fix(update): keep Git installs on stable after pinning a release
- [#218844](https://github.com/openclaw/openclaw/pull/218844) fix: stop queued screenshot edits from restoring or duplicating page descriptions
- [#219136](https://github.com/openclaw/openclaw/pull/219136) fix: keep CLI plugin replies in the original thread
- [#219061](https://github.com/openclaw/openclaw/pull/219061) fix(ios): show side answers on Apple Watch
- [#219064](https://github.com/openclaw/openclaw/pull/219064) fix(imessage): make the direct typing test reliable in isolation
- [#216568](https://github.com/openclaw/openclaw/pull/216568) fix(cli): load dotenv when only gateway.env fallback exists
- [#219033](https://github.com/openclaw/openclaw/pull/219033) fix: deliver reports after switching channels while an automation is muted
- [#218917](https://github.com/openclaw/openclaw/pull/218917) refactor(gateway): stop reading and writing dead publication state
- [#219089](https://github.com/openclaw/openclaw/pull/219089) fix(wear): let Dictate open after clearing an unconfirmed message
- [#219050](https://github.com/openclaw/openclaw/pull/219050) fix: keep queued follow-ups paused when you press Stop while reconnecting
- [#218832](https://github.com/openclaw/openclaw/pull/218832) fix: include selected Claude Code chats in sidebar batch actions
- [#219063](https://github.com/openclaw/openclaw/pull/219063) fix: keep recurring command automations running after a nonzero exit
- [#219123](https://github.com/openclaw/openclaw/pull/219123) fix(ci): restore the Gateway worktree title test under Workspace access
- [#219053](https://github.com/openclaw/openclaw/pull/219053) test(control-ui): distinguish owner access from session reader bootstrap
- [#219051](https://github.com/openclaw/openclaw/pull/219051) fix(update): refuse scheduled updates that cannot restart into the new release
- [#219072](https://github.com/openclaw/openclaw/pull/219072) fix: keep queued WhatsApp answers current when an edit mentions the bot
- [#219039](https://github.com/openclaw/openclaw/pull/219039) fix: fully uninstall Linux Gateways that use legacy profile names
- [#219111](https://github.com/openclaw/openclaw/pull/219111) refactor: exercise real agent config updates in Gateway tests
- [#218997](https://github.com/openclaw/openclaw/pull/218997) fix: allow runtime facts in the OpenAI live compaction recall check
- [#182428](https://github.com/openclaw/openclaw/pull/182428) fix(auth): wait for credential publication before inference
- [#218923](https://github.com/openclaw/openclaw/pull/218923) fix: exercise Matrix reconnect in split reply tests
- [#218852](https://github.com/openclaw/openclaw/pull/218852) improve: reduce repeated work in live tool policy checks
- [#218795](https://github.com/openclaw/openclaw/pull/218795) fix(acpx): apply model and thinking controls before native tool reattach
- [#219027](https://github.com/openclaw/openclaw/pull/219027) fix: keep recurring automations running after temporary file exhaustion
- [#200875](https://github.com/openclaw/openclaw/pull/200875) fix: tell the agent to answer in plain text when Telegram refuses a widget
- [#219079](https://github.com/openclaw/openclaw/pull/219079) improve: reduce pauses when compacting long chats
- [#219026](https://github.com/openclaw/openclaw/pull/219026) fix: keep your place in chat when a reply loads after scrolling up
- [#219100](https://github.com/openclaw/openclaw/pull/219100) fix: reuse unchanged skills in retained sandboxes
- [#218905](https://github.com/openclaw/openclaw/pull/218905) fix: stop repeating answered requests with mentions in Slack DM threads
- [#216734](https://github.com/openclaw/openclaw/pull/216734) fix(ui): copy the expanded chat selection instead of only the first character
- [#214745](https://github.com/openclaw/openclaw/pull/214745) fix: send files linked as sandbox:/path as attachments
- [#219095](https://github.com/openclaw/openclaw/pull/219095) fix: let users create automations as soon as the Gateway is ready
- [#219081](https://github.com/openclaw/openclaw/pull/219081) fix: keep archived transcript reads from flooding logs
- [#218973](https://github.com/openclaw/openclaw/pull/218973) fix(worker): keep the inspection script private
- [#218964](https://github.com/openclaw/openclaw/pull/218964) fix: restore CI coverage for Codex goal resume and session catalog adoption
- [#219071](https://github.com/openclaw/openclaw/pull/219071) refactor(tui): remove repeated setup from embedded chat tests
- [#219082](https://github.com/openclaw/openclaw/pull/219082) fix: keep long requests intact when fresh Claude CLI forks inherit a screenshot
- [#219080](https://github.com/openclaw/openclaw/pull/219080) test(ui): wait for the lazy refresh card before asserting
- [#218644](https://github.com/openclaw/openclaw/pull/218644) fix: let Gateway handler tests reach their assertions
- [#213815](https://github.com/openclaw/openclaw/pull/213815) fix(cli): validate and pack native plugin entries without registering them
- [#218953](https://github.com/openclaw/openclaw/pull/218953) fix: preserve configured behavior
- [#219020](https://github.com/openclaw/openclaw/pull/219020) fix: let Deepgram Flux detect languages when audio is set to multi
- [#217686](https://github.com/openclaw/openclaw/pull/217686) fix(gateway): forward nativeChannelId and turn delivery to CLI plugin tools
- [#219009](https://github.com/openclaw/openclaw/pull/219009) test(media): track the lifetime of prepared image runtimes
- [#219040](https://github.com/openclaw/openclaw/pull/219040) fix(settings): move the trajectory archive guard to Advanced
- [#176102](https://github.com/openclaw/openclaw/pull/176102) fix(android): keep completed replies visible across runs
- [#218955](https://github.com/openclaw/openclaw/pull/218955) fix(ui): keep the installed package within the updater budget
- [#218647](https://github.com/openclaw/openclaw/pull/218647) fix(ci): Gateway chat and wizard tests fail before assertions
- [#219041](https://github.com/openclaw/openclaw/pull/219041) test: use the managed Claude Code version in launcher fixtures
- [#217668](https://github.com/openclaw/openclaw/pull/217668) fix: show a saved conversation while the chat reconnects
- [#217640](https://github.com/openclaw/openclaw/pull/217640) fix: show Library skill selection while the composer saves
- [#218984](https://github.com/openclaw/openclaw/pull/218984) test(gateway): supply frames for direct system-agent requests
- [#219037](https://github.com/openclaw/openclaw/pull/219037) refactor: use real channel matching and reply handling in model switch tests
- [#217630](https://github.com/openclaw/openclaw/pull/217630) fix: show nested sessions moving to the top level while saving
- [#218937](https://github.com/openclaw/openclaw/pull/218937) test: supply Gateway frames to MCP App host-file fixtures
- [#217665](https://github.com/openclaw/openclaw/pull/217665) fix: show when a chat message is still sending
- [#218919](https://github.com/openclaw/openclaw/pull/218919) fix(agents): restore one-sentence narration before each tool batch
- [#218975](https://github.com/openclaw/openclaw/pull/218975) fix: show clear quota reset dates in the chat context panel
- [#216965](https://github.com/openclaw/openclaw/pull/216965) fix: show when CI monitoring settings are loading
- [#218864](https://github.com/openclaw/openclaw/pull/218864) docs(agents): simplify contributor guidance from design through verification
- [#218982](https://github.com/openclaw/openclaw/pull/218982) test(gateway): give direct lifecycle handler calls request frames
- [#218801](https://github.com/openclaw/openclaw/pull/218801) fix(qa): use a larger image for the top and bottom color check
- [#218354](https://github.com/openclaw/openclaw/pull/218354) fix(cron): run channel-created automations under the creator's current role
- [#218981](https://github.com/openclaw/openclaw/pull/218981) test(cron): capture authority when editing the feedback trigger
- [#218995](https://github.com/openclaw/openclaw/pull/218995) refactor: remove duplicate restart logic from Gateway monitor tests
- [#218884](https://github.com/openclaw/openclaw/pull/218884) fix(ios): group completed checks after moving a chat to a project
- [#218638](https://github.com/openclaw/openclaw/pull/218638) fix: keep sidebar sessions selected when canceling a batch archive
- [#218918](https://github.com/openclaw/openclaw/pull/218918) fix(clawrouter): keep chats running when a faster tier is unavailable
- [#218979](https://github.com/openclaw/openclaw/pull/218979) test(gateway): verify session reader plugin bootstrap
- [#218258](https://github.com/openclaw/openclaw/pull/218258) perf(ui): opt in to compact tool progress
- [#218992](https://github.com/openclaw/openclaw/pull/218992) improve: open Plugins and template file previews faster
- [#218977](https://github.com/openclaw/openclaw/pull/218977) fix(gateway): keep the catalog runtime when naming worktree chats
- [#218900](https://github.com/openclaw/openclaw/pull/218900) fix: keep a third reminder from delaying deferred system events
- [#216427](https://github.com/openclaw/openclaw/pull/216427) fix: show how to find supported channel actions in message help
- [#218976](https://github.com/openclaw/openclaw/pull/218976) test(ui): verify Daybreak credential replacement at admission
- [#218985](https://github.com/openclaw/openclaw/pull/218985) test(ui): exercise the compact chat opening before paging
- [#218059](https://github.com/openclaw/openclaw/pull/218059) fix: classify custom loopback binds correctly in security audit
- [#218895](https://github.com/openclaw/openclaw/pull/218895) fix: keep long pastes in the chat goal being edited
- [#218968](https://github.com/openclaw/openclaw/pull/218968) test(cron): verify authority captured by the receiving owner
- [#218970](https://github.com/openclaw/openclaw/pull/218970) fix(codex): check deferred question tools and restore the warm request benchmark
- [#211401](https://github.com/openclaw/openclaw/pull/211401) fix(cron): clarify operator-attention semantics for record_result outcomes
- [#218527](https://github.com/openclaw/openclaw/pull/218527) fix: let stopped ACP chats accept the next turn
- [#218969](https://github.com/openclaw/openclaw/pull/218969) fix: let users resume and fork Codex conversations with unchanged tools
- [#218963](https://github.com/openclaw/openclaw/pull/218963) test(cron): select the agent for schedule validation
- [#218958](https://github.com/openclaw/openclaw/pull/218958) fix: let the Gateway stop test reconnect after restart
- [#218925](https://github.com/openclaw/openclaw/pull/218925) test(auto-reply): remove duplicate image setup from reply tests
- [#218924](https://github.com/openclaw/openclaw/pull/218924) test(gateway): assert the enterprise identity failure reason
- [#218956](https://github.com/openclaw/openclaw/pull/218956) test(ui): await the Gateway plugin catalog before testing cookies
- [#218877](https://github.com/openclaw/openclaw/pull/218877) fix: deliver automation reports when resumed on a different channel
- [#218916](https://github.com/openclaw/openclaw/pull/218916) ci: keep credentialed release finalizers on hosted runners
- [#218946](https://github.com/openclaw/openclaw/pull/218946) fix: check installed plugins after reloading Featured results in CI
- [#218941](https://github.com/openclaw/openclaw/pull/218941) improve: start sandbox chats faster from updated Btrfs templates
- [#218932](https://github.com/openclaw/openclaw/pull/218932) fix(update): let a repeated dev switch replace its unstarted Git trial
- [#218928](https://github.com/openclaw/openclaw/pull/218928) fix: keep follow-up admission typing private
- [#218949](https://github.com/openclaw/openclaw/pull/218949) fix(skills): let administrators author shared skills on multi-profile Gateways
- [#216380](https://github.com/openclaw/openclaw/pull/216380) fix(cron): keep scheduled jobs running when the model provider uses a native plugin transport
- [#218147](https://github.com/openclaw/openclaw/pull/218147) fix(acp): keep background notices running when a session handle changes
- [#218532](https://github.com/openclaw/openclaw/pull/218532) fix: keep warm ACP models listed after renaming a model
- [#218471](https://github.com/openclaw/openclaw/pull/218471) fix(ci): preserve planner validation errors when measurement is skipped
- [#218944](https://github.com/openclaw/openclaw/pull/218944) fix(ui): keep earlier prompts visible when sending images
- [#218798](https://github.com/openclaw/openclaw/pull/218798) fix: stop run-once watchers repeating after interval and description edits
- [#218871](https://github.com/openclaw/openclaw/pull/218871) fix: recover stopped side questions in Linux Quick Chat after reconnecting
- [#218930](https://github.com/openclaw/openclaw/pull/218930) fix(ci): recognize Knowledge vault reads in the filesystem audit
- [#218854](https://github.com/openclaw/openclaw/pull/218854) chore(release): close out 2026.12.10 on main
- [#218915](https://github.com/openclaw/openclaw/pull/218915) test: exercise abort persistence with explicit stop
- [#217672](https://github.com/openclaw/openclaw/pull/217672) improve: open long chats with a smaller first history page
- [#218820](https://github.com/openclaw/openclaw/pull/218820) fix: preserve managed inputs
- [#218836](https://github.com/openclaw/openclaw/pull/218836) feat: show Google plan monthly allowance
- [#218914](https://github.com/openclaw/openclaw/pull/218914) test: verify custody of unidentified fanout deliveries
- [#218912](https://github.com/openclaw/openclaw/pull/218912) test: restore saved read-only automation coverage
- [#218835](https://github.com/openclaw/openclaw/pull/218835) improve(ios): prepare large conversation lists faster in the sidebar

#### 🐛 New Issues
- [#218961](https://github.com/openclaw/openclaw/issues/218961) [Bug]: Cron jobs with sessionTarget: "current" and delivery.mode: "none" silently drop results without writing to conversation `P3` `impact:ux-friction` 💬4
- [#218632](https://github.com/openclaw/openclaw/issues/218632) [Bug]: Discord native exec approval card is never sent (no log, no error) although the approval is created and listed by `openclaw approvals pending` (2026.10.33) `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬4
- [#219249](https://github.com/openclaw/openclaw/issues/219249) [Bug]: Moving a Telegram automation to another group keeps the previous group's failure-alert topic `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#218642](https://github.com/openclaw/openclaw/issues/218642) Prompt-cache drop telemetry cannot distinguish a prefix rewrite from provider-side eviction (72% of measured loss has no compaction cause) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#218913](https://github.com/openclaw/openclaw/issues/218913) [Bug]: WhatsApp can dispatch withdrawn messages and superseded direct text before the first reply `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#218749](https://github.com/openclaw/openclaw/issues/218749) [Bug]: Code Mode MCP calls fail with input_contract when an omitted optional parameter has `"default": null` (regression in 2026.12.x) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#219203](https://github.com/openclaw/openclaw/issues/219203) [Bug]: State database lock blocks memory and channel setup on Windows 10 (build 19045, OpenClaw 2026.12.6) `bug` `bug:behavior` `P2` `clawsweeper:needs-info` 💬2
- [#219166](https://github.com/openclaw/openclaw/issues/219166) Repeated read-only session context snapshots reread ~169k navigation rows for an unchanged long session `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#219200](https://github.com/openclaw/openclaw/issues/219200) [Bug]: forced cron.run still evaluates trigger.script and skips the run (2026.12.6) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬2
- [#219052](https://github.com/openclaw/openclaw/issues/219052) Fresh Claude CLI forks lose the end of a long request when a screenshot is attached `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬2
- [#218906](https://github.com/openclaw/openclaw/issues/218906) [Bug]: gpt-6.3-astra cannot be used with openclaw20261209 despite added into the models list `bug` `bug:behavior` `P2` `impact:auth-provider` 💬2
- [#219034](https://github.com/openclaw/openclaw/issues/219034) memory-core: one non-UTF-8 daily memory file aborts the entire dreaming pass, and the job still reports ok `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#219138](https://github.com/openclaw/openclaw/issues/219138) [Docs Bug]: Clarify scheduled occurrence identity and Feishu delivery guarantees across retries `P2` `issue-rating: 🌊 off-meta tidepool` `impact:ux-friction` 💬2
- [#218530](https://github.com/openclaw/openclaw/issues/218530) [Bug] Release launcher sends SIGKILL after 15 seconds during macOS Gateway shutdown `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#218521](https://github.com/openclaw/openclaw/issues/218521) [Bug]: Subagent sweep retries a terminal run forever; each retry loads the whole requester transcript into a 512 MB DB worker and fails concurrent writes (2026.12.5, PostgreSQL) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬2
- [#218851](https://github.com/openclaw/openclaw/issues/218851) Feature request: opt-in at-rest protection for exact Codex upstream prompt provenance `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:security` 💬2
- [#218732](https://github.com/openclaw/openclaw/issues/218732) [Bug]: System agent rejects a single env.vars key in config unset `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#219265](https://github.com/openclaw/openclaw/issues/219265) [Feature]: Control UI: show answered ask_user prompts as a conversation, not tool metadata `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219035](https://github.com/openclaw/openclaw/issues/219035) Scheduled Dreaming retries can write a second REM diary entry and leave the previous narrative running `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219268](https://github.com/openclaw/openclaw/issues/219268) Wear OS keeps showing “Reply not sent” after a retried notification reply succeeds `no-stale` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` 💬1
- [#219215](https://github.com/openclaw/openclaw/issues/219215) WhatsApp group follow-ups lose the name and numbers on a shared contact card `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#219264](https://github.com/openclaw/openclaw/issues/219264) TTS tries a later model from the primary provider before the first configured fallback `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219067](https://github.com/openclaw/openclaw/issues/219067) acpx: a confirmed final source send does not stop the active native prompt `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#219054](https://github.com/openclaw/openclaw/issues/219054) models status reports indeterminate for a working Claude CLI login `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#218416](https://github.com/openclaw/openclaw/issues/218416) Sandbox bind errors say "use a dangerous override" without naming it, and `sandbox explain`/`security audit` don't flag these binds `security` `P2` `clawsweeper:source-repro` `impact:security` 💬1
- [#219182](https://github.com/openclaw/openclaw/issues/219182) [Bug]: Swarm loses a child’s structured result after a graceful Gateway restart `bug` `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#219150](https://github.com/openclaw/openclaw/issues/219150) [Bug]: Start goal does nothing when the entire objective is a pasted-text card `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#218845](https://github.com/openclaw/openclaw/issues/218845) [Bug] openclaw update --sha fails with no-target for an older commit in a shallow Git install `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#219254](https://github.com/openclaw/openclaw/issues/219254) [Bug]: Linux Gateway reinstall does not preserve a legacy profile unit name `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219245](https://github.com/openclaw/openclaw/issues/219245) [Bug]: Blank `--tz` is treated as omitted by `openclaw automations add` and `edit` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219242](https://github.com/openclaw/openclaw/issues/219242) [Bug]: Hidden subagent follow-up leaves its command running `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218787](https://github.com/openclaw/openclaw/issues/218787) Slack DM threads repeat already answered messages when several arrive together `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219220](https://github.com/openclaw/openclaw/issues/219220) Control UI boot JS budget can fail when only a generated plugin revision changes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219108](https://github.com/openclaw/openclaw/issues/219108) [Bug]: doctor skill-workshop/tool-policy warns for sandbox mode "all" agents whose owner DMs are unsandboxed per session (no way to clear without losing learning) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#219212](https://github.com/openclaw/openclaw/issues/219212) Slack loses the opening post on the first mention after 20 thread replies `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219117](https://github.com/openclaw/openclaw/issues/219117) Git install retries stay on a rejected release when the install prefix is inside the checkout `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#219227](https://github.com/openclaw/openclaw/issues/219227) Deferred webhook skips the next paced check and waits until tomorrow `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#219238](https://github.com/openclaw/openclaw/issues/219238) [Bug]: Linux uninstall leaves clawdbot-gateway.service enabled and running `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#219236](https://github.com/openclaw/openclaw/issues/219236) Main session (Home) degrades the Control UI as it grows — reset does not help, cold storage never applies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#218728](https://github.com/openclaw/openclaw/issues/218728) [Bug]: Configured MCP servers are missing in native Antigravity and ACP chats `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219184](https://github.com/openclaw/openclaw/issues/219184) [Bug]: ClawHub legacy-filename skills install successfully but remain undiscoverable `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#219127](https://github.com/openclaw/openclaw/issues/219127) [Bug]: Canceling Edit goal loses chat drafts or selected mentions `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#219223](https://github.com/openclaw/openclaw/issues/219223) Preserve the invoking Git frontend after Gateway-delegated updates `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#219146](https://github.com/openclaw/openclaw/issues/219146) Runway Gen-4.5 rejects larger local PNGs before video generation starts `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219204](https://github.com/openclaw/openclaw/issues/219204) [Feature]: Usage footer contract: expose wall-clock time (time.*) for per-reply timestamp `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219142](https://github.com/openclaw/openclaw/issues/219142) [Bug]: Command automations keep retrying after requester access is permanently refused `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218662](https://github.com/openclaw/openclaw/issues/218662) Gateway restart can save the same subagent result twice in the parent chat `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#218491](https://github.com/openclaw/openclaw/issues/218491) attach: --print-config writes live MCP grant token to rolling file log via defaultRuntime.log `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#218893](https://github.com/openclaw/openclaw/issues/218893) Windows CI times out preparing compiled workers and fails again during teardown `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#219197](https://github.com/openclaw/openclaw/issues/219197) Gateway worktree naming tests leak the checkout spy when cleanup fails `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#219180](https://github.com/openclaw/openclaw/issues/219180) [Bug]: Wear OS sends to the notification chat after choosing the phone’s active agent `bug` `P2` `clawsweeper:source-repro` `impact:message-loss` 💬1
- [#219185](https://github.com/openclaw/openclaw/issues/219185) [Feature]: Compare an automation's latest token usage and duration with recent runs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219145](https://github.com/openclaw/openclaw/issues/219145) Wear OS loses the retry action when a notification reply fails while disconnected `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#218952](https://github.com/openclaw/openclaw/issues/218952) Fresh Claude CLI forks lose the order of screenshot captions and text corrections in plugin input `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219170](https://github.com/openclaw/openclaw/issues/219170) [Bug]: prepared-model-catalog worker grows in one isolate on 2026.12.x until ERR_WORKER_OUT_OF_MEMORY at the 512 MiB cap (15–18 h after start) `P2` `impact:other` 💬1
- [#219085](https://github.com/openclaw/openclaw/issues/219085) [Bug]: PixVerse video generation omits configured provider headers `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#219161](https://github.com/openclaw/openclaw/issues/219161) [Bug]: Claude CLI rate-limit notices appear as assistant replies before fallback `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218897](https://github.com/openclaw/openclaw/issues/218897) [Bug]: Restricted Antigravity chats try blocked built-in tools first `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219143](https://github.com/openclaw/openclaw/issues/219143) Codex 2026.12.10: loaded catalog implementation lacks closed-source handling from #157352 `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#218792](https://github.com/openclaw/openclaw/issues/218792) Git installs switch back to main on the next update after pinning a stable release `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218809](https://github.com/openclaw/openclaw/issues/218809) [Bug]: Editing a queued Browser screenshot restores or duplicates the page description `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` 💬1
- [#218929](https://github.com/openclaw/openclaw/issues/218929) Apple Watch keeps showing the previous reply after /btw or /side `bug` `P2` `clawsweeper:source-repro` `impact:message-loss` 💬1
- [#219058](https://github.com/openclaw/openclaw/issues/219058) iMessage direct typing test fails when run alone `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219022](https://github.com/openclaw/openclaw/issues/219022) Changing a muted automation from telegram: to slack: keeps the Telegram account and loses the report `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219131](https://github.com/openclaw/openclaw/issues/219131) [Feature]: Let agents.update clear an agent's emoji or avatar with null `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219013](https://github.com/openclaw/openclaw/issues/219013) [Bug]: Wear OS Dictate returns to Chat after clearing an unconfirmed message `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218966](https://github.com/openclaw/openclaw/issues/218966) Control UI sends a queued follow-up without Resume after Stop during reconnect `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#218774](https://github.com/openclaw/openclaw/issues/218774) Control UI: sidebar batch actions skip selected chats continued from Claude Code `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218962](https://github.com/openclaw/openclaw/issues/218962) Recurring command automations turn off after a nonzero exit instead of backing off `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219106](https://github.com/openclaw/openclaw/issues/219106) ClickClack plugin replies from CLI agents land in the main channel instead of the thread `P1` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#219124](https://github.com/openclaw/openclaw/issues/219124) [Bug]: A trailing space resets the selected chat in the Control UI command palette `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219110](https://github.com/openclaw/openclaw/issues/219110) [Bug]: macOS app-managed Gateway service PATH omits ~/.openclaw/bin, so plugins can't spawn openclaw `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219030](https://github.com/openclaw/openclaw/issues/219030) WhatsApp drops an edit that adds a mention while a group question is queued `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218948](https://github.com/openclaw/openclaw/issues/218948) [Bug]: Linux gateway uninstall leaves a profile’s legacy systemd service enabled `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#219093](https://github.com/openclaw/openclaw/issues/219093) Update failure: package-doctor (2026.11.6) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#219090](https://github.com/openclaw/openclaw/issues/219090) Update failure: doctor-failed (2026.9.4) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#219120](https://github.com/openclaw/openclaw/issues/219120) [Bug]: Telegram callback reply over 4096 chars poisons the ingress spool and blocks the chat for ~24h `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#218794](https://github.com/openclaw/openclaw/issues/218794) [Bug]: Native Antigravity and HTTP-MCP ACP chats spawn throwaway agent processes on model or thinking changes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219024](https://github.com/openclaw/openclaw/issues/219024) Chat jumps forward when a reply finishes loading after scrolling up `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218855](https://github.com/openclaw/openclaw/issues/218855) [Bug]: Slack DM threads repeat answered requests that mention a coworker `bug` `P2` `clawsweeper:source-repro` `impact:session-state` 💬1
- [#219105](https://github.com/openclaw/openclaw/issues/219105) [Bug]: Command palette briefly shows no results before an archived chat appears `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219097](https://github.com/openclaw/openclaw/issues/219097) acpx: unstarted secondary plugin registrations spawn competing runtimes and leak orphaned ACP processes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219101](https://github.com/openclaw/openclaw/issues/219101) Same-requester follow-up messages cannot steer visible background exec, tool handoff, plugin, task, and media completion turns `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#219084](https://github.com/openclaw/openclaw/issues/219084) [Feature]: Inspect full timestamps in Control UI Logs `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219083](https://github.com/openclaw/openclaw/issues/219083) [Feature]: Look up automation run history by exact job name `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218690](https://github.com/openclaw/openclaw/issues/218690) Incognito sessions leave `show_widget` HTML on disk in `canvas/documents` after the session is gone `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#219073](https://github.com/openclaw/openclaw/issues/219073) [Docs Bug]: Proof policy gives fork PRs no way to meet the Telegram Test Server requirement `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219069](https://github.com/openclaw/openclaw/issues/219069) [Feature]: Select the latest offsite backup before an incident for verification and restore `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#219068](https://github.com/openclaw/openclaw/issues/219068) acpx: native startTurn exposes late output and completed after the peer receives session/cancel `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#219018](https://github.com/openclaw/openclaw/issues/219018) Deepgram Flux sends the shared `multi` language setting as an unsupported hint `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219001](https://github.com/openclaw/openclaw/issues/219001) Image retry transforms fail during OpenAI service-tier lookup `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219056](https://github.com/openclaw/openclaw/issues/219056) OpenShell sandbox creation fails on a fresh home directory `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218645](https://github.com/openclaw/openclaw/issues/218645) [Bug]: Gateway system-agent tests omit the request frame `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#219049](https://github.com/openclaw/openclaw/issues/219049) Use the serving version for Git-to-package downgrade consent `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219048](https://github.com/openclaw/openclaw/issues/219048) Keep successor ownership after publishing an update trial `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218887](https://github.com/openclaw/openclaw/issues/218887) Telegram CI treats a strace PTRACE_LISTEN error as a worker compiler failure `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#219025](https://github.com/openclaw/openclaw/issues/219025) Prevent an older update restart from activating a later --no-restart release `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#218548](https://github.com/openclaw/openclaw/issues/218548) CI monitoring options look switched off while settings load `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#219012](https://github.com/openclaw/openclaw/issues/219012) context engine bootstrap() runs on every turn — please document that engines must make it idempotent `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#219011](https://github.com/openclaw/openclaw/issues/219011) UI E2E history tests retain the pre-compact opening contract `P3` `clawsweeper:not-repro-on-main` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#219015](https://github.com/openclaw/openclaw/issues/219015) [Docs Bug]: Document where automations add returns the job ID with --declaration-key `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218764](https://github.com/openclaw/openclaw/issues/218764) [Bug]: Custom openai-completions provider on private LAN is never discovered; models silently fall back to 128K contextWindow `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218947](https://github.com/openclaw/openclaw/issues/218947) Gateway reports success when retrying a failed chat message after the retry record expires `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218637](https://github.com/openclaw/openclaw/issues/218637) Canceling a batch archive clears the selected sidebar sessions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218880](https://github.com/openclaw/openclaw/issues/218880) Adding an interval reminder delays a deferred system event from 09:30 to 17:00 `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#218872](https://github.com/openclaw/openclaw/issues/218872) [Bug]: Save goal drops a long paste and leaves it in the chat draft `bug` `P2` `clawsweeper:source-repro` `impact:data-loss` 💬1
- [#218920](https://github.com/openclaw/openclaw/issues/218920) Codex rejects unchanged tools when resuming or forking saved threads with the bundled 0.177.3 CLI `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218954](https://github.com/openclaw/openclaw/issues/218954) Gateway restart stop test fails when the member reconnects `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218812](https://github.com/openclaw/openclaw/issues/218812) Re-enabling muted automation reports on a different channel keeps the old account `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218960](https://github.com/openclaw/openclaw/issues/218960) [Feature]: Let memory forget target group chats on one channel without selecting DMs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218959](https://github.com/openclaw/openclaw/issues/218959) Chat Find leaves the newest message partly hidden after closing a search with no matches `P2` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#218945](https://github.com/openclaw/openclaw/issues/218945) security audit --fix reports success after a permission repair fails `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218754](https://github.com/openclaw/openclaw/issues/218754) [Bug]: Run-once watcher executes twice after an interval and description edit `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218810](https://github.com/openclaw/openclaw/issues/218810) Linux Quick Chat gets stuck retrying a stopped /btw question after reconnecting `bug` `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` 💬1
- [#218934](https://github.com/openclaw/openclaw/issues/218934) Provenance latch + in-process exclusion: once MEMORY.md is marked untrusted, healing the store does not restore injection — the running gateway keeps dropping it until restart `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#218926](https://github.com/openclaw/openclaw/issues/218926) ACP chat posts a false failed-tool error after reacting and staying quiet `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218921](https://github.com/openclaw/openclaw/issues/218921) Keep long pull request lists compact in session Details `enhancement` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#218939](https://github.com/openclaw/openclaw/issues/218939) Codex native tool catalog parser rejects outputSchema: null that Codex 0.177.3 actually writes (follow-up to #218650) `P1` `impact:session-state` 💬1
- [#218823](https://github.com/openclaw/openclaw/issues/218823) Google AI Ultra plan: show the shared monthly allowance `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218831](https://github.com/openclaw/openclaw/issues/218831) iOS sidebar does unnecessary work for recent conversations outside the list `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218910](https://github.com/openclaw/openclaw/issues/218910) [Bug]: A retired channel can block replies through another live channel `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218744](https://github.com/openclaw/openclaw/issues/218744) [Bug]: Antigravity misses recent messages and screenshots when switching back after /compact `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218890](https://github.com/openclaw/openclaw/issues/218890) Fresh shared OpenAI OAuth shadowed by stale main-local profile after shared-store cutover; no scoped retirement operation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218738](https://github.com/openclaw/openclaw/issues/218738) Team Reports can't reach a GitHub Enterprise Server on a private network, with only a generic connectivity error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#218862](https://github.com/openclaw/openclaw/issues/218862) Update failure: outcome (2026.12.8) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#218778](https://github.com/openclaw/openclaw/issues/218778) [Bug]: Subagent image_generate(deliveryMode="review") completion wakes child with requesterIsSubagent: false and delivers its reply directly to the parent external channel `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#218602](https://github.com/openclaw/openclaw/issues/218602) [Feature]: Let a single OpenClaw session use OpenAI persistent reasoning `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218899](https://github.com/openclaw/openclaw/issues/218899) Antigravity ACP sessions record OpenClaw MCP tool calls as generic execute, leaving sessions_history exec/files views empty `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218888](https://github.com/openclaw/openclaw/issues/218888) [Bug]: cron.add rejects agent-turn jobs on managed keyless llama-cpp ('requires a stored inference account'); no profile can be created `P2` `impact:auth-provider` `issue-rating: 🦪 silver shellfish` 💬1
- [#218842](https://github.com/openclaw/openclaw/issues/218842) [Bug]: MiniMax Talk requests HD when the saved voice model is Turbo `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218837](https://github.com/openclaw/openclaw/issues/218837) [Bug]: iOS chat updates unchanged history while a reply streams `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#218826](https://github.com/openclaw/openclaw/issues/218826) [Feature]: Reduce the time iOS spends grouping large conversation lists `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#218861](https://github.com/openclaw/openclaw/issues/218861) [Feature]: Guarded mid-run steering for ACP runtimes (text and Live Voice) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#218859](https://github.com/openclaw/openclaw/issues/218859) [Bug]: Queued follow-up on an ACP session publishes tool summaries as assistant chat text `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#218860](https://github.com/openclaw/openclaw/issues/218860) [Bug]: acpx harness forwards ACP tool calls only as onToolResult text, with no structured tool events `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218857](https://github.com/openclaw/openclaw/issues/218857) Release model auth probe database handles so repeated probes don't leak deleted SQLite files `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218853](https://github.com/openclaw/openclaw/issues/218853) [Feature]: Explain empty update history in update cleanup --dry-run `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218775](https://github.com/openclaw/openclaw/issues/218775) [Bug]: ElevenLabs retries the failed reply model and skips the configured speech fallback `P2` `clawsweeper:source-repro` `impact:auth-provider` `issue-rating: 🦞 diamond lobster` 💬1
- [#218839](https://github.com/openclaw/openclaw/issues/218839) Plugin tools get no memoryAudience under Memory Core, so sub-agents can't use member-scoped tools `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218830](https://github.com/openclaw/openclaw/issues/218830) Bug: Codex startup token limit can rotate threads before native auto-compaction runs `P2` `impact:session-state` 💬1
- [#218829](https://github.com/openclaw/openclaw/issues/218829) Bug: Hook-triggered turns can drop skills_read and force unnecessary Codex thread rotation `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218796](https://github.com/openclaw/openclaw/issues/218796) Persistent stops after context compaction instead of delivering completed tool results `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#218783](https://github.com/openclaw/openclaw/issues/218783) Persistent loses the original deadline when reopening a compacted conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218818](https://github.com/openclaw/openclaw/issues/218818) Automatic /goal turns can mark work complete before the requested file exists `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:session-state` 💬1
- [#218815](https://github.com/openclaw/openclaw/issues/218815) [Bug]: Telegram sendAudio times out after 30 seconds while a 10 MB MP3 is still uploading through a slow proxy `P2` `clawsweeper:source-repro` `impact:message-loss` `issue-rating: 🦞 diamond lobster` 💬1
- [#218789](https://github.com/openclaw/openclaw/issues/218789) [Bug]: Model fallback notice overflows the Home agent sidebar `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#218740](https://github.com/openclaw/openclaw/issues/218740) [Bug]: ElevenLabs Talk overrides the voice set on each Mac when no voice is configured `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218729](https://github.com/openclaw/openclaw/issues/218729) Linux Quick Chat can send a draft twice after the local Gateway recovers `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218441](https://github.com/openclaw/openclaw/issues/218441) Heap snapshots cannot show what fills a Gateway worker's heap `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218791](https://github.com/openclaw/openclaw/issues/218791) [Feature]: Let Control UI dictation send the original audio alongside the transcript `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#218781](https://github.com/openclaw/openclaw/issues/218781) [Bug]: Workspace skills are skipped when both the state directory and the workspace cwd are symlinks `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#218763](https://github.com/openclaw/openclaw/issues/218763) [Bug]: Control UI clips the ask_user panel’s focus ring on both sides and along the bottom `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:source-repro` 💬1
- [#218772](https://github.com/openclaw/openclaw/issues/218772) Git updates ignore the requested commit on older nested release installations `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218760](https://github.com/openclaw/openclaw/issues/218760) [Bug]: ClawRouter pool UI test fails intermittently when the shell layout switch lands between its two card reads `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218765](https://github.com/openclaw/openclaw/issues/218765) [Bug]: Participant persistence reports missing verified_email_json column on 2026.12.1 `P2` `impact:session-state` 💬1
- [#218735](https://github.com/openclaw/openclaw/issues/218735) [Bug]: macOS Talk loses configured ElevenLabs voice aliases and uses the default voice `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218710](https://github.com/openclaw/openclaw/issues/218710) [Bug]: Git installer rejects a clean checkout after installing Node under a nested prefix `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#218699](https://github.com/openclaw/openclaw/issues/218699) [Bug]: macOS Talk uses the environment key even when an ElevenLabs key is configured `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218751](https://github.com/openclaw/openclaw/issues/218751) [Feature]: Control UI: fold reasoning and tool calls for non-OpenAI models without hiding replies `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218742](https://github.com/openclaw/openclaw/issues/218742) Subagent turns spawned from an owner session inherit senderIsOwner=true, bypassing memory-artifact provenance trust checks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#218547](https://github.com/openclaw/openclaw/issues/218547) Chat recovery instructions get clipped on phones `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218477](https://github.com/openclaw/openclaw/issues/218477) [Bug]: Pre-steer answer payload blocks settled-turn finalization for an unanswered follow-up `bug` `no-stale` `P2` `clawsweeper:fix-shape-clear` 💬1
- [#218712](https://github.com/openclaw/openclaw/issues/218712) [Bug]: Template Add hides an existing main session collision behind generic UNAVAILABLE `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#218711](https://github.com/openclaw/openclaw/issues/218711) [Bug]: Windows relocated OPENCLAW_HOME: gateway start/stop unusable, upgrade has no supported restart path (2026.12.9) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#218709](https://github.com/openclaw/openclaw/issues/218709) [Bug]: Web search fails on built-in models when a pinned search plugin delegates to other enabled search plugins `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#218714](https://github.com/openclaw/openclaw/issues/218714) [Bug]: Backup creation fails for files with pre-1970 fractional timestamps `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#219271](https://github.com/openclaw/openclaw/issues/219271) [Bug]: Config churn invalidates scheduled-operator authority on healthy cron automations and auto-disables them; recovery requires per-agent authenticated re-save `bug` `bug:behavior`

#### 🔒 Closed Issues
- [#210901](https://github.com/openclaw/openclaw/issues/210901) [Feature]: A turn the gateway owner did not start is recorded untrusted even when it saw no outside content, so a non-owner principal or a scheduled job can never write trusted curated memory
- [#156705](https://github.com/openclaw/openclaw/issues/156705) [Bug]: Cron agentTurn jobs created from a chat channel fail with "user profile not found" when gateway.roles is configured
- [#209747](https://github.com/openclaw/openclaw/issues/209747) [Feature]: Let an operator set per MCP server whether its results taint the turn, so a self-run server doesn’t quarantine MEMORY.md and USER.md
- [#216203](https://github.com/openclaw/openclaw/issues/216203) CLI ignores ~/.config/openclaw/gateway.env unless ~/.openclaw/.env exists
- [#210935](https://github.com/openclaw/openclaw/issues/210935) [Feature]: Tell the owner when memory provenance excludes USER.md or MEMORY.md from agent context
- [#175950](https://github.com/openclaw/openclaw/issues/175950) [Bug]: Android app replaces an already-shown assistant reply when a subagent completion arrives seconds later
- [#216232](https://github.com/openclaw/openclaw/issues/216232) [Bug]: Cron loses a completed run when state database ownership cannot be verified
- [#209229](https://github.com/openclaw/openclaw/issues/209229) [Bug]: Claude CLI native WebSearch doesn’t mark the turn as network content, so a memory write after it is recorded trusted
- [#215603](https://github.com/openclaw/openclaw/issues/215603) [Bug]: Finding a local closed-world MCP tool with tool_search or tool_describe quarantines MEMORY.md, though calling it does not
- [#217453](https://github.com/openclaw/openclaw/issues/217453) [Feature]: Let an operator turn memory provenance off for one agent
- [#208228](https://github.com/openclaw/openclaw/issues/208228) [Feature]: Honour per-server MCP tool approval on every runtime and provider, not only Codex
- [#201311](https://github.com/openclaw/openclaw/issues/201311) [Bug]: Native plugins pack requires tool/feature metadata for genuine channel plugins
- [#217986](https://github.com/openclaw/openclaw/issues/217986) `devices list`/`approve` offline fallback needs a dummy `--token` when no Gateway credentials are saved
- [#215002](https://github.com/openclaw/openclaw/issues/215002) install.ps1 Git install fails on Windows PowerShell 5.1 with Node below the security patch level
- [#216857](https://github.com/openclaw/openclaw/issues/216857) iOS: Upgrade access sends users back to pairing when their Gateway role limits access
- [#219052](https://github.com/openclaw/openclaw/issues/219052) Fresh Claude CLI forks lose the end of a long request when a screenshot is attached
- [#216287](https://github.com/openclaw/openclaw/issues/216287) Plugin packaging drops transitive deps (onnxruntime-common missing) — local embeddings broken
- [#216806](https://github.com/openclaw/openclaw/issues/216806) Codex HTTP OAuth request does not resume after a pending credential update settles
- [#216626](https://github.com/openclaw/openclaw/issues/216626) [Bug]: Mobile WebChat copies only the initially selected character after the selection is expanded
- [#200186](https://github.com/openclaw/openclaw/issues/200186) Plugin tool context lacks nativeChannelId on the MCP loopback (CLI backend) tool surface
- [#210934](https://github.com/openclaw/openclaw/issues/210934) [Bug]: Memory provenance does not track an agent’s edits to AGENTS.md, SOUL.md or TOOLS.md, although they load every session
- [#208275](https://github.com/openclaw/openclaw/issues/208275) [Bug]: message tool lets an agent send through another agent's channel account when the run has no chat
- [#217899](https://github.com/openclaw/openclaw/issues/217899) [Bug]: gateway(update.run) promises "You'll get a message here when it's done" even when lifecycle notices are skipped
- [#218530](https://github.com/openclaw/openclaw/issues/218530) [Bug] Release launcher sends SIGKILL after 15 seconds during macOS Gateway shutdown
- [#194886](https://github.com/openclaw/openclaw/issues/194886) [Docs Bug]: Muse README incorrectly says automatic selection never chooses Muse
- [#217765](https://github.com/openclaw/openclaw/issues/217765) Discord realtime voice: speech right after join is ignored while the realtime session connects
- [#217185](https://github.com/openclaw/openclaw/issues/217185) [Bug]: iOS Permissions shows a tool-load error in unsent chats
- [#217785](https://github.com/openclaw/openclaw/issues/217785) [Bug]: Slack download-file should stage into the calling session's sandbox workspace when sandbox workspaceAccess is none/ro
- [#219067](https://github.com/openclaw/openclaw/issues/219067) acpx: a confirmed final source send does not stop the active native prompt
- [#217717](https://github.com/openclaw/openclaw/issues/217717) [Bug]: git-install dist junctions to memory-lancedb @lancedb deps point at cleaned .staging, breaking the plugin after every update
- [#218416](https://github.com/openclaw/openclaw/issues/218416) Sandbox bind errors say "use a dangerous override" without naming it, and `sandbox explain`/`security audit` don't flag these binds
- [#219182](https://github.com/openclaw/openclaw/issues/219182) [Bug]: Swarm loses a child’s structured result after a graceful Gateway restart
- [#219150](https://github.com/openclaw/openclaw/issues/219150) [Bug]: Start goal does nothing when the entire objective is a pasted-text card
- [#218787](https://github.com/openclaw/openclaw/issues/218787) Slack DM threads repeat already answered messages when several arrive together
- [#219108](https://github.com/openclaw/openclaw/issues/219108) [Bug]: doctor skill-workshop/tool-policy warns for sandbox mode "all" agents whose owner DMs are unsandboxed per session (no way to clear without losing learning)
- [#219117](https://github.com/openclaw/openclaw/issues/219117) Git install retries stay on a rejected release when the install prefix is inside the checkout
- [#218728](https://github.com/openclaw/openclaw/issues/218728) [Bug]: Configured MCP servers are missing in native Antigravity and ACP chats
- [#186951](https://github.com/openclaw/openclaw/issues/186951) [Feature]: Make the isolated cron setup watchdog (CRON_AGENT_SETUP_WATCHDOG_MS) configurable: a CPU-saturated Gateway fails every isolated cron run
- [#219127](https://github.com/openclaw/openclaw/issues/219127) [Bug]: Canceling Edit goal loses chat drafts or selected mentions
- [#196607](https://github.com/openclaw/openclaw/issues/196607) [Bug]: doctor --fix moves claude-cli channel and hook model overrides to the Anthropic API route
- [#219146](https://github.com/openclaw/openclaw/issues/219146) Runway Gen-4.5 rejects larger local PNGs before video generation starts
- [#219142](https://github.com/openclaw/openclaw/issues/219142) [Bug]: Command automations keep retrying after requester access is permanently refused
- [#218662](https://github.com/openclaw/openclaw/issues/218662) Gateway restart can save the same subagent result twice in the parent chat
- [#218491](https://github.com/openclaw/openclaw/issues/218491) attach: --print-config writes live MCP grant token to rolling file log via defaultRuntime.log
- [#218100](https://github.com/openclaw/openclaw/issues/218100) Incident-response docs say to rotate Gateway auth but not to review paired devices, whose tokens survive rotation
- [#218893](https://github.com/openclaw/openclaw/issues/218893) Windows CI times out preparing compiled workers and fails again during teardown
- [#217284](https://github.com/openclaw/openclaw/issues/217284) `security audit` warns about mutable `name:`/`username:` keys only in channel `toolsBySender`, not in global or per-agent `toolsBySender`
- [#219145](https://github.com/openclaw/openclaw/issues/219145) Wear OS loses the retry action when a notification reply fails while disconnected
- [#218952](https://github.com/openclaw/openclaw/issues/218952) Fresh Claude CLI forks lose the order of screenshot captions and text corrections in plugin input
- [#193810](https://github.com/openclaw/openclaw/issues/193810) [Bug]: Android accepts video attachments that exceed its WebSocket limit and remain queued
- [#219170](https://github.com/openclaw/openclaw/issues/219170) [Bug]: prepared-model-catalog worker grows in one isolate on 2026.12.x until ERR_WORKER_OUT_OF_MEMORY at the 512 MiB cap (15–18 h after start)
- [#218897](https://github.com/openclaw/openclaw/issues/218897) [Bug]: Restricted Antigravity chats try blocked built-in tools first
- [#218792](https://github.com/openclaw/openclaw/issues/218792) Git installs switch back to main on the next update after pinning a stable release
- [#218809](https://github.com/openclaw/openclaw/issues/218809) [Bug]: Editing a queued Browser screenshot restores or duplicates the page description
- [#218929](https://github.com/openclaw/openclaw/issues/218929) Apple Watch keeps showing the previous reply after /btw or /side
- [#219058](https://github.com/openclaw/openclaw/issues/219058) iMessage direct typing test fails when run alone
- [#219022](https://github.com/openclaw/openclaw/issues/219022) Changing a muted automation from telegram: to slack: keeps the Telegram account and loses the report
- [#219013](https://github.com/openclaw/openclaw/issues/219013) [Bug]: Wear OS Dictate returns to Chat after clearing an unconfirmed message
- [#218966](https://github.com/openclaw/openclaw/issues/218966) Control UI sends a queued follow-up without Resume after Stop during reconnect
- [#218774](https://github.com/openclaw/openclaw/issues/218774) Control UI: sidebar batch actions skip selected chats continued from Claude Code
- [#218962](https://github.com/openclaw/openclaw/issues/218962) Recurring command automations turn off after a nonzero exit instead of backing off
- [#219030](https://github.com/openclaw/openclaw/issues/219030) WhatsApp drops an edit that adds a mention while a group question is queued
- [#218948](https://github.com/openclaw/openclaw/issues/218948) [Bug]: Linux gateway uninstall leaves a profile’s legacy systemd service enabled
- [#218794](https://github.com/openclaw/openclaw/issues/218794) [Bug]: Native Antigravity and HTTP-MCP ACP chats spawn throwaway agent processes on model or thinking changes
- [#200761](https://github.com/openclaw/openclaw/issues/200761) [Bug]: Telegram show_widget gives no fallback guidance on INPUT_MEDIA_WIDGET_NOT_ALLOWED
- [#219024](https://github.com/openclaw/openclaw/issues/219024) Chat jumps forward when a reply finishes loading after scrolling up
- [#218855](https://github.com/openclaw/openclaw/issues/218855) [Bug]: Slack DM threads repeat answered requests that mention a coworker
- [#214666](https://github.com/openclaw/openclaw/issues/214666) [Bug]: Codex-runtime replies that link a file as sandbox:/path never deliver the file
- [#219018](https://github.com/openclaw/openclaw/issues/219018) Deepgram Flux sends the shared `multi` language setting as an unsupported hint
- [#216251](https://github.com/openclaw/openclaw/issues/216251) claude-cli runtime: plugin tool factories missing nativeChannelId and turn-bound delivery capability (Slack DMs)
- [#219001](https://github.com/openclaw/openclaw/issues/219001) Image retry transforms fail during OpenAI service-tier lookup
- [#218645](https://github.com/openclaw/openclaw/issues/218645) [Bug]: Gateway system-agent tests omit the request frame
- [#217639](https://github.com/openclaw/openclaw/issues/217639) Composer Library skill selection stays unchanged while saving
- [#217629](https://github.com/openclaw/openclaw/issues/217629) Sidebar session stays nested while Move to top level saves
- [#218548](https://github.com/openclaw/openclaw/issues/218548) CI monitoring options look switched off while settings load
- [#217243](https://github.com/openclaw/openclaw/issues/217243) [Bug]: iOS chat leaves tool rows ungrouped after a project move
- [#218637](https://github.com/openclaw/openclaw/issues/218637) Canceling a batch archive clears the selected sidebar sessions
- [#218880](https://github.com/openclaw/openclaw/issues/218880) Adding an interval reminder delays a deferred system event from 09:30 to 17:00
- [#216332](https://github.com/openclaw/openclaw/issues/216332) [Bug]: openclaw message --help lists every channel's actions without saying which channel supports which, so agents run WhatsApp read/member info
- [#218019](https://github.com/openclaw/openclaw/issues/218019) `security audit` reports `bind: "custom"` with `customBindHost: "127.0.0.1"` as non-loopback (3 criticals)
- [#218872](https://github.com/openclaw/openclaw/issues/218872) [Bug]: Save goal drops a long paste and leaves it in the chat draft
- [#211331](https://github.com/openclaw/openclaw/issues/211331) [Bug]: record_result's blocked/needs_attention look like progress labels to the model, but the Inbox treats them as operator attention
- [#218242](https://github.com/openclaw/openclaw/issues/218242) acpx: hung session/prompt after final output wedges session in stale_session_state (observe_only recovery + chat.abort fails to release)
- [#218920](https://github.com/openclaw/openclaw/issues/218920) Codex rejects unchanged tools when resuming or forking saved threads with the bundled 0.177.3 CLI
- [#218954](https://github.com/openclaw/openclaw/issues/218954) Gateway restart stop test fails when the member reconnects
- [#218812](https://github.com/openclaw/openclaw/issues/218812) Re-enabling muted automation reports on a different channel keeps the old account
- [#216308](https://github.com/openclaw/openclaw/issues/216308) [Bug]: Cron model preflight skips jobs for plugin-transport providers with a loopback placeholder baseUrl (same row as bundled apple-fm)
- [#218125](https://github.com/openclaw/openclaw/issues/218125) [Bug]: acpx: "ACP handle no longer owns this runtime record." fails background session_state notice turns without handle refresh or retry
- [#217449](https://github.com/openclaw/openclaw/issues/217449) Keep warm ACP models in models.list during a model-alias hot reload
- [#218754](https://github.com/openclaw/openclaw/issues/218754) [Bug]: Run-once watcher executes twice after an interval and description edit
- [#218810](https://github.com/openclaw/openclaw/issues/218810) Linux Quick Chat gets stuck retrying a stopped /btw question after reconnecting
- [#218939](https://github.com/openclaw/openclaw/issues/218939) Codex native tool catalog parser rejects outputSchema: null that Codex 0.177.3 actually writes (follow-up to #218650)
- [#218823](https://github.com/openclaw/openclaw/issues/218823) Google AI Ultra plan: show the shared monthly allowance
- [#218831](https://github.com/openclaw/openclaw/issues/218831) iOS sidebar does unnecessary work for recent conversations outside the list
- [#218744](https://github.com/openclaw/openclaw/issues/218744) [Bug]: Antigravity misses recent messages and screenshots when switching back after /compact
- [#218842](https://github.com/openclaw/openclaw/issues/218842) [Bug]: MiniMax Talk requests HD when the saved voice model is Turbo
- [#218837](https://github.com/openclaw/openclaw/issues/218837) [Bug]: iOS chat updates unchanged history while a reply streams
- [#218826](https://github.com/openclaw/openclaw/issues/218826) [Feature]: Reduce the time iOS spends grouping large conversation lists
- [#218775](https://github.com/openclaw/openclaw/issues/218775) [Bug]: ElevenLabs retries the failed reply model and skips the configured speech fallback
- [#217248](https://github.com/openclaw/openclaw/issues/217248) [Bug]: Queued follow-up turn typing: none during admission/compaction, outlives a force-cleared turn, stays on when settlement throws
- [#217889](https://github.com/openclaw/openclaw/issues/217889) [Bug]: ClickClack message-tool reply to a thread reply fails: 400 quoted message is not in this channel, conversation, or thread
- [#217877](https://github.com/openclaw/openclaw/issues/217877) [Bug]: ACP child done relay is dropped when its progress burst fills the 20-slot system-event queue, wedging the parent session
- [#218830](https://github.com/openclaw/openclaw/issues/218830) Bug: Codex startup token limit can rotate threads before native auto-compaction runs
- [#218796](https://github.com/openclaw/openclaw/issues/218796) Persistent stops after context compaction instead of delivering completed tool results
- [#218783](https://github.com/openclaw/openclaw/issues/218783) Persistent loses the original deadline when reopening a compacted conversation
- [#217031](https://github.com/openclaw/openclaw/issues/217031) `security audit` advice for exec host=sandbox suggests sandbox mode "non-main", which clears the warning but leaves main-session exec failing
- [#217309](https://github.com/openclaw/openclaw/issues/217309) `security audit` warns `hooks.default_session_key_unset` for the safe isolated default; following it only serializes hook runs
- [#218789](https://github.com/openclaw/openclaw/issues/218789) [Bug]: Model fallback notice overflows the Home agent sidebar
- [#218740](https://github.com/openclaw/openclaw/issues/218740) [Bug]: ElevenLabs Talk overrides the voice set on each Mac when no voice is configured
- [#218729](https://github.com/openclaw/openclaw/issues/218729) Linux Quick Chat can send a draft twice after the local Gateway recovers
- [#218441](https://github.com/openclaw/openclaw/issues/218441) Heap snapshots cannot show what fills a Gateway worker's heap
- [#216580](https://github.com/openclaw/openclaw/issues/216580) WhatsApp queued replies use outdated group messages after an edit
- [#218765](https://github.com/openclaw/openclaw/issues/218765) [Bug]: Participant persistence reports missing verified_email_json column on 2026.12.1
- [#218735](https://github.com/openclaw/openclaw/issues/218735) [Bug]: macOS Talk loses configured ElevenLabs voice aliases and uses the default voice
- [#218710](https://github.com/openclaw/openclaw/issues/218710) [Bug]: Git installer rejects a clean checkout after installing Node under a nested prefix
- [#218699](https://github.com/openclaw/openclaw/issues/218699) [Bug]: macOS Talk uses the environment key even when an ElevenLabs key is configured
- [#218547](https://github.com/openclaw/openclaw/issues/218547) Chat recovery instructions get clipped on phones
- [#218477](https://github.com/openclaw/openclaw/issues/218477) [Bug]: Pre-steer answer payload blocks settled-turn finalization for an unanswered follow-up

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 270,837 · **Open issues:** 55,433 · **Last push:** <1h ago

On December 12, 2026, Hermes Agent released the canary version v1.0.2+canary.20261212T065149Z, bringing updates to the desktop application. Key improvements include performance enhancements for typing in long threads, more reliable sidebar list management, and updates to language pack translations in the redesigned interface. Significant bug fixes addressed issues with group chat controls and the ability to choose pet images as agent pictures in the redesign. However, a notable new issue emerged regarding a Windows bug where plugin updates fail due to locked directory ACLs, prompting concerns about plugin visibility.

#### 🚀 New Releases
- [canary.20261212T065149Z-v1.0.2](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261212T065149Z-v1.0.2) Hermes Agent canary canary.20261212T065149Z-v1.0.2

#### ✅ Merged PRs
- [#168588](https://github.com/NousResearch/hermes-agent/pull/168588) fix(desktop): typing in a long thread no longer restyles the whole transcript (35 ms -> 2.5 ms per key)
- [#168599](https://github.com/NousResearch/hermes-agent/pull/168599) fix(desktop): a sidebar list you keep open is no longer the first one dropped from the saved cache
- [#168631](https://github.com/NousResearch/hermes-agent/pull/168631) Desktop: language packs translate the redesigned interface's own wording
- [#168618](https://github.com/NousResearch/hermes-agent/pull/168618) fix(desktop): a running group chat shows a labelled Stop and stops on Escape
- [#168638](https://github.com/NousResearch/hermes-agent/pull/168638) fix(desktop): choose a pet as an agent's picture in the redesign again

#### 🐛 New Issues
- [#168540](https://github.com/NousResearch/hermes-agent/issues/168540) [Bug]: Windows: plugin update dies with WinError 5 "Could not preserve user files" when the plugin dir ACL is locked; plugin silently drops out of plugins list `type/bug` `comp/cli` `P2` `os/windows` 💬1
- [#168681](https://github.com/NousResearch/hermes-agent/issues/168681) Cron: optional per-job "wake" so a delivered result can start a turn in its local chat `type/feature` `comp/cron` `P3` `area/sessions`
- [#168657](https://github.com/NousResearch/hermes-agent/issues/168657) kanban: cards auto-moved to 'triage' after failed runs have no CLI exit (promote/unblock/complete all refuse) `type/bug` `comp/cron` `comp/plugins` `P2` 💬1
- [#168403](https://github.com/NousResearch/hermes-agent/issues/168403) [Bug]: Telegram adapter whose teardown timed out keeps polling in-process; re-served profile conflicts with it and is marked token_in_use_elsewhere `type/bug` `comp/gateway` `platform/telegram` `P2` 💬1
- [#168600](https://github.com/NousResearch/hermes-agent/issues/168600) [Bug]: Desktop re-attach evicts the cached agent without consulting the cache-edge gate — edge compaction never runs for desktop chats `type/bug` `comp/gateway` `P2` `area/sessions` 💬1
- [#168523](https://github.com/NousResearch/hermes-agent/issues/168523) [Bug]: compression silently skipped when SessionDB lacks the cooldown raw-row reader `type/bug` `comp/agent` `P2` `area/compression` 💬1
- [#168088](https://github.com/NousResearch/hermes-agent/issues/168088) delegate_task output_schema validation silently passes everything when jsonschema is not installed `type/bug` `comp/agent` `tool/delegate` `P3` 💬1
- [#168367](https://github.com/NousResearch/hermes-agent/issues/168367) [Bug]: Background subagent returning NO_REPLY is stored as normal summary and still wakes parent turn `type/bug` `comp/agent` `tool/delegate` `P2` 💬1
- [#168682](https://github.com/NousResearch/hermes-agent/issues/168682) [Bug]: Desktop drive_preview type silently drops LF line breaks in a plain textarea `type/bug` `comp/tools` `tool/browser` `P2`
- [#168679](https://github.com/NousResearch/hermes-agent/issues/168679) web_search: optional objective for providers that support it `type/feature` `comp/plugins` `tool/web` `P3`
- [#168671](https://github.com/NousResearch/hermes-agent/issues/168671) [Bug][Mobile iOS beta] Landscape rotation causes screen to shrink to half, keyboard overlap, and app freeze (regular chat interface) `type/bug` `P2`
- [#168667](https://github.com/NousResearch/hermes-agent/issues/168667) Slack: unmentioned thread replies silently dropped after a hot platform reconcile until full gateway restart `type/bug` `comp/gateway` `comp/plugins` `platform/slack`
- [#168661](https://github.com/NousResearch/hermes-agent/issues/168661) Desktop chat pane: messages render reverse-chronological and recent turns vanish after context compression `type/bug` `P2` `comp/desktop` `area/sessions`
- [#168662](https://github.com/NousResearch/hermes-agent/issues/168662) [Feature]: Desktop — setting to hide or minimise the 'Waiting for <model> · taking longer than usual' wait status `type/feature` `area/config` `P3` `comp/desktop`
- [#168653](https://github.com/NousResearch/hermes-agent/issues/168653) [Feature]: Hermes should re-use the system prompt KV `type/feature` `comp/agent` `P3`
- [#168649](https://github.com/NousResearch/hermes-agent/issues/168649) [Bug]: Chat tab in a secondary Desktop window ends on "Couldn't load this chat" after a local gateway restart `type/bug` `P2` `comp/desktop` `area/profiles`
- [#168648](https://github.com/NousResearch/hermes-agent/issues/168648) [Bug]: Group Chat stored in a non-default profile vanishes from the sidebar after a window reload, while the room stays live `type/bug` `P2` `comp/desktop` `area/profiles`
- [#168643](https://github.com/NousResearch/hermes-agent/issues/168643) [Feature]: Mobile app (iOS beta): take several photos in one camera session (and multi-select in the photo picker) — the composer attaches one image per action `type/feature` `P3`
- [#168644](https://github.com/NousResearch/hermes-agent/issues/168644) [Feature]: Desktop: Unified scheduled-job Inbox across all agents with an agent filter `type/feature` `P3` `comp/desktop`
- [#168434](https://github.com/NousResearch/hermes-agent/issues/168434) [Bug]: Desktop (redesign): routine Run history shows an outcome only for the newest run `type/bug` `P2` `comp/desktop`
- [#168642](https://github.com/NousResearch/hermes-agent/issues/168642) Desktop voice conversation stays on "listening" after the OS ends the mic track (no track-ended handling) `type/bug` `tool/tts` `P2` `comp/desktop`
- [#168641](https://github.com/NousResearch/hermes-agent/issues/168641) [Bug]: Desktop: New Worktree button missing and Ctrl+Shift+B does nothing in an active Git chat on Windows `type/bug` `P2` `comp/desktop` `desktop/chat`
- [#168640](https://github.com/NousResearch/hermes-agent/issues/168640) Disabled SubdirectoryHintTracker still reads $HOME/AGENTS.md at init; cron codex 401 test trips the home I/O guard `type/bug` `comp/agent` `P2`

#### 🔒 Closed Issues
- [#154748](https://github.com/NousResearch/hermes-agent/issues/154748) [Bug]: Desktop: every keystroke restyles the whole page (Tailwind group-has-* compiled :has() rule), 0.1-0.6 s per key
- [#166715](https://github.com/NousResearch/hermes-agent/issues/166715) [Feature]: Desktop group-chat Stop exists but is icon-only — a running room has no visible 'Stop' affordance
- [#168657](https://github.com/NousResearch/hermes-agent/issues/168657) kanban: cards auto-moved to 'triage' after failed runs have no CLI exit (promote/unblock/complete all refuse)
- [#163417](https://github.com/NousResearch/hermes-agent/issues/163417) [Bug]: Desktop (redesign) - Shift-click to pin and Option/Alt+Shift-click to archive no longer work on sidebar chats
- [#167048](https://github.com/NousResearch/hermes-agent/issues/167048) [Bug]: Desktop Redesign - Skill toggles are missing and “Show more” is barely visible in the Hermes Market.
- [#167803](https://github.com/NousResearch/hermes-agent/issues/167803) [Bug]: Desktop redesigned interface keeps its copy in per-module Record<BundledLocale> dictionaries, so language packs cannot translate it
- [#163129](https://github.com/NousResearch/hermes-agent/issues/163129) [Bug]: Desktop (redesign) - pet avatars can't be chosen, and existing ones show in some views but not the sidebar
- [#167379](https://github.com/NousResearch/hermes-agent/issues/167379) [Bug]: Desktop redesigned Connections page shows no MCP server connection status (classic shows a state dot per server)
- [#167760](https://github.com/NousResearch/hermes-agent/issues/167760) [Feature]: Desktop portal sidebar — nest branch-of-a-branch under its own parent (multi-level)
- [#167721](https://github.com/NousResearch/hermes-agent/issues/167721) desktop(redesign): Settings has no visible exit, so users close the whole app
- [#166630](https://github.com/NousResearch/hermes-agent/issues/166630) [Bug]: Desktop Review pane stays on the main chat's repo when a split session tile is focused, while Files follows the tile
- [#168434](https://github.com/NousResearch/hermes-agent/issues/168434) [Bug]: Desktop (redesign): routine Run history shows an outcome only for the newest run
- [#167925](https://github.com/NousResearch/hermes-agent/issues/167925) [Bug]: Desktop (redesign): clicking errors in the System logs enlarges the whole UI in a narrow window
- [#167922](https://github.com/NousResearch/hermes-agent/issues/167922) [Bug]: Desktop (redesign): a notification's long link or table text runs past the right edge of the toast

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 98,694 · **Open issues:** 12,291 · **Last push:** <1h ago

On December 12, 2026, there were no new releases for vLLM, but several significant merged pull requests enhanced performance and resolved bugs. Key improvements included the addition of a generic Hopper matmul fallback in PR #67376 and speed optimizations for MoE alignment and specialized decoding, yielding a 4.2% end-to-end throughput increase in PR #73101. Bug fixes addressed issues with dynamic NTK preservation and the CUDA reduce-scatter function, which was updated to be independent of destination rank. Notably, a new issue was raised concerning the Mamba2 layers, which inaccurately ignore `time_step_min` configuration parameters, highlighting ongoing challenges in model configuration management.

#### ✅ Merged PRs
- [#67376](https://github.com/vllm-project/vllm/pull/67376) [Perf][BatchInvariant] Add generic Hopper matmul fallback
- [#71803](https://github.com/vllm-project/vllm/pull/71803) [Perf][Model] Inkling 2: add the vision linear bias in the SM12x K-group kernels
- [#73712](https://github.com/vllm-project/vllm/pull/73712) [Perf][LoRA] Speed up MoE LoRA alignment and skip non-local experts under EP
- [#73101](https://github.com/vllm-project/vllm/pull/73101) [Perf][GLM-5.3-Flash] Use grouped CuTeDSL MoE for Hopper specialized decode, 4.2% E2E Throughput Improvement
- [#71073](https://github.com/vllm-project/vllm/pull/71073) [Bugfix][Core] Preserve deferred sampling before DP dummy forwards
- [#70371](https://github.com/vllm-project/vllm/pull/70371) [Bugfix][Batch Invariance] Make CUDA reduce-scatter independent of destination rank
- [#71719](https://github.com/vllm-project/vllm/pull/71719) [Bugfix][Spec Decode][PP] Keep the target input embedding on the last PP stage for drafters
- [#62372](https://github.com/vllm-project/vllm/pull/62372) [Bugfix][Model] Preserve Dynamic NTK base below the trained context length
- [#68620](https://github.com/vllm-project/vllm/pull/68620) [Spec Decode] Run bfloat16 DFlash drafts in bfloat16 next to a float16 target
- [#47362](https://github.com/vllm-project/vllm/pull/47362) [Rust Frontend] Add TLS certificate hot-reload (`--enable-ssl-refresh`)
- [#72792](https://github.com/vllm-project/vllm/pull/72792) [Rust Frontend] Export standard process metrics on /metrics
- [#73389](https://github.com/vllm-project/vllm/pull/73389) [Doc] Document peer-to-peer weight loading and RL rollout fault tolerance
- [#73681](https://github.com/vllm-project/vllm/pull/73681) [Bugfix][Transformers] Preserve EAGLE3 auxiliary hidden states
- [#71891](https://github.com/vllm-project/vllm/pull/71891) [Recipe][ROCm] DeepSeek-V4.1-Flash MI355X AgentX PD disaggregation over Mooncake (main nightly)
- [#72488](https://github.com/vllm-project/vllm/pull/72488) [Rust Frontend] Test Chat, Responses, Messages and cancellation over GrpcLlm
- [#73751](https://github.com/vllm-project/vllm/pull/73751) [Bugfix][Parser] Scan JSON-wrapped tool arguments incrementally
- [#69180](https://github.com/vllm-project/vllm/pull/69180) [Spec Decode][Mamba] GDN ReplaySSM for Qwen3.5/3.6 speculative decoding

#### 🐛 New Issues
- [#73671](https://github.com/vllm-project/vllm/issues/73671) [Bug]: Mamba2 layers ignore `time_step_min` from the model config (dt floor hardcoded to 0) `bug`
- [#73786](https://github.com/vllm-project/vllm/issues/73786) [Bug]: Duplicate tensor keys across shards are resolved silently, and the winner disagrees with weight_map `bug` 💬2
- [#73820](https://github.com/vllm-project/vllm/issues/73820) [Bug]: CuMemAllocator._trim may drop pointer metadata before CUDA MemPool teardown calls my_free 💬1
- [#73823](https://github.com/vllm-project/vllm/issues/73823) [Bug]: Qwen3.6 (GDN) with `--enable-prefix-caching --kda-prefill-backend flashinfer` kills the engine under concurrent load: `checkpoint_cu_starts must have N or N+1 elements, got M` `qwen` 💬1
- [#73826](https://github.com/vllm-project/vllm/issues/73826) [Bug]: Exporting VLLM_USE_DEEP_GEMM=1 (the default value) bypasses the per-model DeepGEMM auto-disable for FP8 MoE 💬1
- [#73756](https://github.com/vllm-project/vllm/issues/73756) [Bug]: [KV Offload] A finished request's drain stops storing while the tier still has room for it `bug` 💬1
- [#73745](https://github.com/vllm-project/vllm/issues/73745) [Bug]: MultiprocExecutor deadlocks after 11 failed all-rank collective_rpc calls (unread stale replies fill worker_response_mq) 💬1
- [#73655](https://github.com/vllm-project/vllm/issues/73655) [RFC]: Attention-Only Selective Vision KV Eviction for Hybrid (GDN/Mamba + FA) Multimodal Agents `multi-modality` 💬1
- [#73716](https://github.com/vllm-project/vllm/issues/73716) [ROCm][AMD] Amazon-FMR Ergo MXFP4 gfx950 Performance Optimization `rocm` 💬1
- [#73695](https://github.com/vllm-project/vllm/issues/73695) [Bug]: MultiConnector frees P-side blocks while another connector is still saving them (async scheduling) `rocm` 💬1
- [#73676](https://github.com/vllm-project/vllm/issues/73676) [Bug]: xgrammar can't generate emoji or other multi-token characters with Tekken Mistral tokenizers `structured-output` `mistral` 💬1
- [#73649](https://github.com/vllm-project/vllm/issues/73649) [Bug] Rank-local FlashInfer artifact probe can split TRTLLM vs native attention backends across TP workers 💬1
- [#73838](https://github.com/vllm-project/vllm/issues/73838) [Bug]: Online beam search drops cached_tokens on prefix cache hits `bug` `kv-cache-manager`
- [#73817](https://github.com/vllm-project/vllm/issues/73817) [Bug]: `--all2all-backend nixl_ep` without the `nixl_ep` package fails at model init with `NameError: name 'NixlEPPrepareAndFinalize' is not defined`
- [#73816](https://github.com/vllm-project/vllm/issues/73816) [RFC]: Add VisionWeave（a promising token reduction method in mllm） support to vLLM `RFC`
- [#73814](https://github.com/vllm-project/vllm/issues/73814) [Bug]: MooncakeStoreConnector save deduplication grants read leases even with selective leasing enabled
- [#73800](https://github.com/vllm-project/vllm/issues/73800) [Bug]: Non-streaming chat and completion `/derender` drop `ec_transfer_params`
- [#73719](https://github.com/vllm-project/vllm/issues/73719) [RFC]: FlashAttention upgrades in vLLM
- [#73679](https://github.com/vllm-project/vllm/issues/73679) [Bug]: Fused AllReduce + RMSNorm overwrites EAGLE3 auxiliary hidden states on the Transformers backend
- [#73769](https://github.com/vllm-project/vllm/issues/73769) [Bug]: MiMo-V2-Omni video token estimate returns a float if tokens_per_second is fractional
- [#73717](https://github.com/vllm-project/vllm/issues/73717) [Bug]: Redundant @patch shadows monkeypatch in Mooncake unit tests, causing 480s wait in test_kv_producer
- [#73709](https://github.com/vllm-project/vllm/issues/73709) [Bug]: Vendored flash_linear_attention: SPDX headers say Apache-2.0, bundled LICENSE is MIT `bug`
- [#73683](https://github.com/vllm-project/vllm/issues/73683) [Bug]:`vllm/vllm-openai` image has no `python` on PATH (only `python3`) `bug`
- [#73667](https://github.com/vllm-project/vllm/issues/73667) [Feature]: Enable Mixed-Length Decode Batches for FlashInfer on SM100 `feature request`

#### 🔒 Closed Issues
- [#22817](https://github.com/vllm-project/vllm/issues/22817) [RFC]: Disaggregated Everything - Token In <> Token Out API Server
- [#26946](https://github.com/vllm-project/vllm/issues/26946) [RFC]: Enable libtorch-ABI-stable vLLM cuda wheels
- [#48203](https://github.com/vllm-project/vllm/issues/48203) [RFC]: Layerwise and Sparse KV cache offloading to support longer sequence length
- [#55250](https://github.com/vllm-project/vllm/issues/55250) [Bug]: DFlash2 draft gets 0% acceptance with --dtype float16 on XPU (bf16 works) — Qwen3.8-27B + incoai/Qwen3.8-27B-DFlash2
- [#70755](https://github.com/vllm-project/vllm/issues/70755) [Bug]: EngineCore dies with RuntimeError("unexpected error") in step_with_batch_queue under PP=4 + DP=2 (DeepSeek-V2-Lite, nightly)
- [#48477](https://github.com/vllm-project/vllm/issues/48477) [Bug]: Qwen3.5-122B-A10B-FP8 serve crashes on nightly/0.25 (CUBLAS_STATUS_EXECUTION_FAILED at profile_run); no version serves FP8 hybrid GDN + DFlash together
- [#48071](https://github.com/vllm-project/vllm/issues/48071) [Bug]: H200-NVL TP=8 FlashInfer mnnvl fused allreduce crashes at CUDA graph capture; trtllm workaround is ~34x slower than disabling fusion
- [#47818](https://github.com/vllm-project/vllm/issues/47818) [Bug]: Cutlass C3X `dispatch_scaled_mm` crashes on SM120 Blackwell (RTX PRO 6000) with FP8 block-scaled model (DeepSeek-V4-Flash)
- [#44697](https://github.com/vllm-project/vllm/issues/44697) [RFC]: MTP speculative decoding under pipeline parallelism (PP>1)
- [#69928](https://github.com/vllm-project/vllm/issues/69928) [RFC]: NixlConnector: KV block metadata pool for transfer content validation
- [#48031](https://github.com/vllm-project/vllm/issues/48031) VLLM_ENGINE_READY_TIMEOUT_S default (600s) insufficient for large MoE + cold FlashInfer JIT cache on new GPU archs (GB10 / sm_121a)
- [#44788](https://github.com/vllm-project/vllm/issues/44788) [Bug] ValueError: Following weights were not initialized from checkpoint (Gemma 4 models with KV sharing)
- [#48661](https://github.com/vllm-project/vllm/issues/48661) Expose public get_layer_params(config) helper for Gemma4 per-layer attention/FFN params
- [#48495](https://github.com/vllm-project/vllm/issues/48495) [Bug][Spec Decode] Drafter attention backend auto-selection picks FlashInfer on SM90 for a sliding-window drafter, hitting the guard crash
- [#48221](https://github.com/vllm-project/vllm/issues/48221) DSpark speculative decoding incompatible with NIXL P/D disaggregation and Hopper FA3
- [#48076](https://github.com/vllm-project/vllm/issues/48076) [Performance]: Triton attention drops long-context decode from 3D split-KV to 2D at batch ≥ ~12, ~doubling ITL
- [#46619](https://github.com/vllm-project/vllm/issues/46619) [Doc]: vLLM 0.23.0 + Qwen3-VL-8B-Instruct-FP8 on RTX 5080 (Blackwell) - Engine initializes but generate() hangs silently
- [#46611](https://github.com/vllm-project/vllm/issues/46611) [Bug]: No available shared memory broadcast block found in 60 seconds. This typically happens when some processes are hanging or doing some time-consuming work (e.g. compilation, weight/kv cache quantization).
- [#70199](https://github.com/vllm-project/vllm/issues/70199) [Bug]: FA3 gives wrong output for causal sliding-window prefill at head dim 128/256 on H100
- [#48518](https://github.com/vllm-project/vllm/issues/48518) [Bug]: Performance regression caused by high-priority L2 Cache Data Persisting from Server Startup
- [#47425](https://github.com/vllm-project/vllm/issues/47425) [Performance]: Logprob divergence between vLLM and transformers on a fine-tuned Qwen3.5-VL mobile-use model
- [#52665](https://github.com/vllm-project/vllm/issues/52665) [Bug][NomicBert] Dynamic NTK corrupts RoPE cache when served length is below training length
- [#46620](https://github.com/vllm-project/vllm/issues/46620) [New Model]: meituan-longcat/LongCat-Next
- [#72692](https://github.com/vllm-project/vllm/issues/72692) [Installation]: vllm 0.34.0 fresh installs fail FlashInfer JIT since nvidia-cuda-nvcc 13.5.79 (humming-kernels 0.1.19 leaves nvcc unpinned)
- [#70780](https://github.com/vllm-project/vllm/issues/70780) [RFC] [SpecDecode]: Support Draft Temperature Calibration for Lossless Speculative Sampling
- [#73679](https://github.com/vllm-project/vllm/issues/73679) [Bug]: Fused AllReduce + RMSNorm overwrites EAGLE3 auxiliary hidden states on the Transformers backend
- [#71393](https://github.com/vllm-project/vllm/issues/71393) [Bug]: /v1/completions with echo=true returns HTTP 500 on encoder-decoder models

### SGLang (`sgl-project/sglang`)

**Stars:** 39,730 · **Open issues:** 8,483 · **Last push:** <1h ago

On December 12, 2026, SGLang had no new releases but saw several important updates through merged pull requests, including significant performance enhancements and fixes. Notable changes included the direct read-modify-write implementation in the fused_moe_lora_expand to optimize memory usage and the resolution of potential race conditions in the gemm/marlin module. Additionally, a critical bug was identified regarding the Mori PD transfer backend, which may allow unauthenticated messages, highlighting security concerns in the system's stability. Other significant issues included multiple bug reports related to KV-cache and configuration overrides, which could impact system performance and functionality.

#### ✅ Merged PRs
- [#48691](https://github.com/sgl-project/sglang/pull/48691) [Fix] routed-experts: Read DP-local rows for every A2A backend
- [#57464](https://github.com/sgl-project/sglang/pull/57464) [Test] [NPU] deepseek_v4_flash: Keep the W8A8 16P GPQA KV pool above max_tokens
- [#54709](https://github.com/sgl-project/sglang/pull/54709) [Perf] lora: Direct read-modify-write in fused_moe_lora_expand to drop b_intermediate_cache1
- [#53637](https://github.com/sgl-project/sglang/pull/53637) [Fix] kda: Launch KDA Triton kernels on contiguous storage under torch.compile
- [#52291](https://github.com/sgl-project/sglang/pull/52291) [Fix] [NVIDIA] vision: Keep padded image batches aligned with cu_seqlens in Triton and FA3
- [#50797](https://github.com/sgl-project/sglang/pull/50797) [Fix] [AMD] quark: enable MiniMax-M3.1-Flash-Quark-MXFP4 on gfx942
- [#55706](https://github.com/sgl-project/sglang/pull/55706) [Refactor] vision: Share the Qwen-VL patch layout helpers between SRT and diffusion
- [#44103](https://github.com/sgl-project/sglang/pull/44103) [Perf] [AMD] linear-attn: Add a fused FlyDSL GDN prefill backend
- [#55472](https://github.com/sgl-project/sglang/pull/55472) [Perf] engine: Start scheduler processes in parallel
- [#52589](https://github.com/sgl-project/sglang/pull/52589) [Perf] [NVIDIA] fla: Skip padded chunks in chunk_o and recompute_w_u
- [#55859](https://github.com/sgl-project/sglang/pull/55859) [Fix] gemm/marlin: Fix race on the shared group scale slot
- [#53317](https://github.com/sgl-project/sglang/pull/53317) [Fix] attention: Wait for HiCache loads before DSA KV prefetch and avoid MegaMoE deadlocks
- [#54373](https://github.com/sgl-project/sglang/pull/54373) [Fix] dsv4: Fence CompressorPrefillPlan pinned host buffer lifetime until H2D copy completes
- [#54773](https://github.com/sgl-project/sglang/pull/54773) [Fix] quantization: Reshape NVFP4 block scales in the SM90 dequantize fallback
- [#51572](https://github.com/sgl-project/sglang/pull/51572) [Fix] playground: Honor request count and index zero during dump replay
- [#51561](https://github.com/sgl-project/sglang/pull/51561) [Fix] debug_utils: Parse decode logs that end with the queue count
- [#56422](https://github.com/sgl-project/sglang/pull/56422) [Fix] deepseek_vl2: Initialize self.layers for identity projector
- [#55888](https://github.com/sgl-project/sglang/pull/55888) [Perf] startup: Read the checkpoint into the page cache during startup and slim the Qwen4 weight load
- [#56057](https://github.com/sgl-project/sglang/pull/56057) [Fix] kernels: use out_lse strides in dcp_lse_combine_triton (#56044)
- [#53575](https://github.com/sgl-project/sglang/pull/53575) [Fix] quantization: Preserve routed scaling for compressed-tensors MXFP4 MoE
- [#57399](https://github.com/sgl-project/sglang/pull/57399) [Fix] diffusion-layerwise-offload: Keep size-one-dim strides on reload
- [#46776](https://github.com/sgl-project/sglang/pull/46776) [Perf] deepgemm: Fuse SwiGLU activation and FP8 quantization
- [#57164](https://github.com/sgl-project/sglang/pull/57164) [Perf] dsa: Use four warps for Hopper BF16 TileLang prefill
- [#57461](https://github.com/sgl-project/sglang/pull/57461) [Doc] [TPU] cookbook: Match the Inkling-2-Small TPU7x recipe to sglang-torchtpu main
- [#57467](https://github.com/sgl-project/sglang/pull/57467) [Doc] [NPU] hicache: Align the A5 Mooncake Store example
- [#51732](https://github.com/sgl-project/sglang/pull/51732) [Feat] nemotron-decision: Add shared-state packing
- [#56980](https://github.com/sgl-project/sglang/pull/56980) [Doc] [NPU] hicache: Document Ascend Mooncake L3 deployment
- [#57254](https://github.com/sgl-project/sglang/pull/57254) [Perf] vision: Batch equal-length SDPA segments and skip the per-block readback
- [#57234](https://github.com/sgl-project/sglang/pull/57234) [Test] [NPU] kimi_k3: retune 128k decode prefix case to C4
- [#57245](https://github.com/sgl-project/sglang/pull/57245) [Feat] multimodal: copy embeddings the device LRU evicts to a pinned host ring (SGLANG_VLM_HOST_CACHE_SIZE_MB, default off)
- [#57264](https://github.com/sgl-project/sglang/pull/57264) [Fix] ci: Rebuild the stable FlashInfer source cache when it is missing packaged files
- [#57422](https://github.com/sgl-project/sglang/pull/57422) [Refactor] benchmark: Split server_traffic and pass its options as TrafficArgs
- [#57425](https://github.com/sgl-project/sglang/pull/57425) [CI] [NPU] nightly: Run the PR test every 12 hours and make NPU spec unit tests reachable
- [#56851](https://github.com/sgl-project/sglang/pull/56851) [Perf] mm: Tokenize the Qwen-VL image prompt while the images are prepared

#### 🐛 New Issues
- [#57333](https://github.com/sgl-project/sglang/issues/57333) [Perf] cookbook: SM120 MTP recipes omit --linear-attn-verify-backend triton, disabling lossless GDN ring (~12% KV pool) 💬2
- [#57332](https://github.com/sgl-project/sglang/issues/57332) [Bug] benchmark: --max-concurrency excludes client queueing from TTFT/E2E/goodput 💬2
- [#57486](https://github.com/sgl-project/sglang/issues/57486) [Bug] Mori PD transfer backend accepts unauthenticated REGISTER/TRANSFER control messages and unbounded memory-descriptor lists on the prefill rank socket 💬1
- [#57460](https://github.com/sgl-project/sglang/issues/57460) PD disaggregation + EAGLE speculative decoding + mamba extra_buffer silently corrupts output (hybrid GDN model) 💬1
- [#57444](https://github.com/sgl-project/sglang/issues/57444) [Bug] A duplicate tensor across shards is resolved silently, and the copy that wins is not the one in weight_map 💬1
- [#57308](https://github.com/sgl-project/sglang/issues/57308) [Bug] qwen_vl: literal <|vision_start|><|image_pad|><|vision_end|> in message text is counted as an image placeholder 💬1
- [#57310](https://github.com/sgl-project/sglang/issues/57310) [Bug] Core KV-cache Triton kernels (`cache_move.py` and `mla_buffer.py:set_mla_kv_scale_buffer_kernel`) overflow signed int32 offsets on >2 GiB per-layer KV pools and crash with CUDA illegal memory access 💬1
- [#57482](https://github.com/sgl-project/sglang/issues/57482) [Feature] Hidden states for radix-cache hits (or a per-request cache bypass) with --enable-return-aux-hidden-states
- [#57311](https://github.com/sgl-project/sglang/issues/57311) [NVIDIA] Qwen4-35B-A3B Blackwell Perf Tracking
- [#57471](https://github.com/sgl-project/sglang/issues/57471) [Feature] HiCache: Reduce sequential Mooncake probes for multi-pool L3 lookups
- [#57455](https://github.com/sgl-project/sglang/issues/57455) [CI] test_graph_stream_priority.py fails on main: '_GlueBackend' object has no attribute 'requires_eager_metadata_for'
- [#57441](https://github.com/sgl-project/sglang/issues/57441) [Bug] --json-model-override-args with a nested sub-config crashes boot on checkpoints that lack that sub-config (standalone DFlash/EAGLE draft + text_config)
- [#57431](https://github.com/sgl-project/sglang/issues/57431) # [Bug] DeepSeek-V4.1 SWA cache on H200 skips reference FP8 G32 rounding on RoPE channels
- [#57360](https://github.com/sgl-project/sglang/issues/57360) [Bug] $ref-typed tool parameters are returned as JSON strings by qwen3_coder and granite detectors
- [#57356](https://github.com/sgl-project/sglang/issues/57356) [Bug] MistralDetector drops every tool call from tekken models that emit "[TOOL_CALLS][" with no space
- [#57321](https://github.com/sgl-project/sglang/issues/57321) [Bug] fused_moe_router (`moe/router.py`): topk>2 crash, non-pow2 experts compile error, hardcoded stride OOB/corruption, -inf NaN, and int32 offset overflow
- [#57300](https://github.com/sgl-project/sglang/issues/57300) [Bug] DSV4 fused Triton sparse MLA decode kernels crash on topk_length=None, total_tokens >= 65536, empty batches, >2GB KV cache on CUDA, and perform OOB global reads on invalid indices

#### 🔒 Closed Issues
- [#42085](https://github.com/sgl-project/sglang/issues/42085) [Bug] `--bf16-gemm-backend gemv` is accepted but unquantized linear layers never use it
- [#43709](https://github.com/sgl-project/sglang/issues/43709) [Bug] Transcription multipart upload has no application-level size limit
- [#41126](https://github.com/sgl-project/sglang/issues/41126) [diffusion] Make warmup preferred preload components and headroom configurable
- [#56832](https://github.com/sgl-project/sglang/issues/56832) [Feature] observability: Offload high-frequency Prometheus /metrics scraping off the Python asyncio event loop
- [#42907](https://github.com/sgl-project/sglang/issues/42907) [Bug] trigger_cuda_user_coredump misses the default pipe: driver creates corepipe_<host>_<pid>, helper expects documented corepipe.cuda.<host>.<pid>
- [#43154](https://github.com/sgl-project/sglang/issues/43154) [Bug] `get_token_ids_logprobs` returns a plain `[]` instead of a tensor for absent entries, crashing decode logprob post-processing
- [#43912](https://github.com/sgl-project/sglang/issues/43912) [Feature] SM90 W8A16 small-M fused MoE for 128x128 block-FP8 experts
- [#43880](https://github.com/sgl-project/sglang/issues/43880) [Feature] SM90 single-token W8A16 GEMV for 128x128 block-FP8 linears
- [#43878](https://github.com/sgl-project/sglang/issues/43878) [Feature] [diffusion] ComfyUI integrated mode: support FLUX.2 and FLUX.2 Klein
- [#43810](https://github.com/sgl-project/sglang/issues/43810) CI/CD Speed Up Optimizations
- [#43761](https://github.com/sgl-project/sglang/issues/43761) [Bug] Mistral tokenizers: image prompts lose <s>/[INST]/[/INST], and "[/THINK]" encodes as 5 tokens
- [#43743](https://github.com/sgl-project/sglang/issues/43743) mhc_fused_post_pre crashes at graph capture: DeepGemm tf32_hc_prenorm_gemm API mismatch (n_splits-shaped output no longer accepted)
- [#45866](https://github.com/sgl-project/sglang/issues/45866) [Bug] FP4 KV block scales are dropped by PD transfer and cpu_tensor retraction (fp4_mx_block16 gives garbage)
- [#54367](https://github.com/sgl-project/sglang/issues/54367) [Bug] DeepSeek-V4 CompressorPrefillPlan pinned host buffer use-after-free causes silent plan corruption and CUDA error: an illegal memory access
- [#56421](https://github.com/sgl-project/sglang/issues/56421) [Bug] DeepseekVL2MlpProjector raises AttributeError when projector_type="identity"
- [#56044](https://github.com/sgl-project/sglang/issues/56044) [Bug] `dcp_lse_combine_triton` stores `out_lse` using `recv_lse`'s strides, causing silent corruption / OOB writes for non-contiguous `recv_lse`
- [#57256](https://github.com/sgl-project/sglang/issues/57256) [Bug] CI reuses incomplete FlashInfer source cache after a successful install
- [#49779](https://github.com/sgl-project/sglang/issues/49779) [Bug][DeepSeek-V4.1][SM120] candidate_topk_blocks: 0 does not disable the candidate scheme: layers 24-39 silently lose all top-k candidates
- [#57258](https://github.com/sgl-project/sglang/issues/57258) [CI] test_norm.py bitexact RMSNorm tests ([4113]) fail on main: not bit-exact with F.rms_norm under Torch 2.15

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 138,897 · **Open issues:** 3,051 · **Last push:** <1h ago

On December 12, 2026, there were no new releases for llama.cpp; however, several significant merged pull requests were completed. Notable updates included the addition of NVIDIA Nemotron 3.5 Decision 8B BF16 support and improvements in image decoding with a migration from stb to Wuffs. Other important fixes addressed issues with OpenCL performance on Adreno GPUs and CUDA memory optimization for small batch sizes. Among the new issues raised, a notable concern involves a crash on systems with 32 GB RAM and 64 GB VRAM related to the '--cpu-moe' feature, indicating potential stability issues for users with specific configurations.

#### ✅ Merged PRs
- [#33758](https://github.com/ggml-org/llama.cpp/pull/33758) llama4: read rope_pattern and fix all-RoPE layouts
- [#34445](https://github.com/ggml-org/llama.cpp/pull/34445) skills: update code-review
- [#34449](https://github.com/ggml-org/llama.cpp/pull/34449) server: rm prompt running hash
- [#34248](https://github.com/ggml-org/llama.cpp/pull/34248) ci : report HIP scratch size and occupancy regression reasons
- [#34473](https://github.com/ggml-org/llama.cpp/pull/34473) ui: open the /cwd suggestions above the chat form
- [#34446](https://github.com/ggml-org/llama.cpp/pull/34446) ui: fix text between @ mentions disappearing when punctuation follows a mention
- [#34278](https://github.com/ggml-org/llama.cpp/pull/34278) server-tools : add AIX fallback for pipe2
- [#34268](https://github.com/ggml-org/llama.cpp/pull/34268) mtmd : migrate image decoding from stb to Wuffs
- [#34348](https://github.com/ggml-org/llama.cpp/pull/34348) CUDA: use MMVF for F32 matrices of few rows at small batch sizes
- [#34448](https://github.com/ggml-org/llama.cpp/pull/34448) opencl: bug fix, make flash attention build and run on Adreno 850 GPUs with older compilers
- [#34061](https://github.com/ggml-org/llama.cpp/pull/34061) sycl : support indexed bias in FLASH_ATTN_EXT
- [#34447](https://github.com/ggml-org/llama.cpp/pull/34447) opencl: bug fixes, drop the cvt.cl printf workaround on the E17 compiler (Adreno 850 today only but will come to WoS devices)
- [#34453](https://github.com/ggml-org/llama.cpp/pull/34453) hexagon: a couple of glu/silu/sigmoid optimizations
- [#34443](https://github.com/ggml-org/llama.cpp/pull/34443) hexagon: another round of dma pipelines cleanup
- [#33620](https://github.com/ggml-org/llama.cpp/pull/33620) model : add NVIDIA Nemotron 3.5 Decision 8B BF16 support
- [#34384](https://github.com/ggml-org/llama.cpp/pull/34384) opencl: clean up backend split
- [#33222](https://github.com/ggml-org/llama.cpp/pull/33222) unicode : add non-backtracking flint pre-tokenizer handlers
- [#34398](https://github.com/ggml-org/llama.cpp/pull/34398) ggml: grow the scheduler in place instead of recreating it
- [#34339](https://github.com/ggml-org/llama.cpp/pull/34339) opencl: perf regression fix for Adreno A7x, unflatten the cpy destination index once per work item
- [#30068](https://github.com/ggml-org/llama.cpp/pull/30068) server : reject RANK pooling on /embeddings and /v1/embeddings
- [#34094](https://github.com/ggml-org/llama.cpp/pull/34094) ggml-cpu : use __riscv_v to gate RVV code in vec.cpp and vec.h
- [#34357](https://github.com/ggml-org/llama.cpp/pull/34357) DSpark: avoid using `ggml_cont_1d` for anchors input to improve perf
- [#34374](https://github.com/ggml-org/llama.cpp/pull/34374) openvino: update to OpenVINO 2026.5.1, CI fixes, GPU and NPU improvements
- [#33812](https://github.com/ggml-org/llama.cpp/pull/33812) mtmd: prevent Chatterbox heap overwrite during tensor readback
- [#34338](https://github.com/ggml-org/llama.cpp/pull/34338) opencl: compute ELU with a Taylor series near zero to pass the small input ELU test for Adreno GPUs
- [#34382](https://github.com/ggml-org/llama.cpp/pull/34382) jinja : support empty and trailing-comma tuple literals
- [#34407](https://github.com/ggml-org/llama.cpp/pull/34407) model : keep lfm2 logits in embeddings mode
- [#34408](https://github.com/ggml-org/llama.cpp/pull/34408) vocab : add bilge pre-tokenizer
- [#34349](https://github.com/ggml-org/llama.cpp/pull/34349) mtmd : hexagon : index code tables per codebook for lfm3a-gen

#### 🐛 New Issues
- [#34470](https://github.com/ggml-org/llama.cpp/issues/34470) Eval bug: --cpu-moe crashes on a system with 32gb Ram and 64gb vram (igpu on linux) `bug-unconfirmed` 💬6
- [#34437](https://github.com/ggml-org/llama.cpp/issues/34437) Misc. bug: Vulkan iGPU places CPU-assigned model weights (-cmoe, -ncmoe, -ot ...=CPU, partial -ngl) into GTT-backed Vulkan_Host, exhausting GTT and causing ErrorDeviceLost 💬2
- [#34457](https://github.com/ggml-org/llama.cpp/issues/34457) Eval bug: Qwen4-35B-A3B vision output hallucinated even for small images (256x256 solid red), not explained by the #33377 image-token cap 💬2
- [#34418](https://github.com/ggml-org/llama.cpp/issues/34418) Misc. bug: CI [SYCL] Missing unzip.exe for windows CI build of SYCL `bug-unconfirmed` 💬2
- [#34411](https://github.com/ggml-org/llama.cpp/issues/34411) Feature Request: CUDA: set a low per-thread stack limit at init (114 MiB of VRAM on an RTX 4080) 💬2
- [#34479](https://github.com/ggml-org/llama.cpp/issues/34479) Eval bug: qwen4exp with -nkvo copies the whole indexer cache to the GPU for every token
- [#34450](https://github.com/ggml-org/llama.cpp/issues/34450) Misc. bug: llama-quantize function '--tensor-type' skips calling 'llama_tensor_get_type_impl()' `bug-unconfirmed`
- [#34434](https://github.com/ggml-org/llama.cpp/issues/34434) Bug: SYCL: each tile of a multi-tile PVC card reports the memory of the whole card, so an oversized load aborts instead of being fitted or refused `bug-unconfirmed`
- [#34433](https://github.com/ggml-org/llama.cpp/issues/34433) deterministic state-save crash: QSA `compact_kpool` indexer cache serialized while `no_alloc` (Qwen4exp hybrid)
- [#34432](https://github.com/ggml-org/llama.cpp/issues/34432) Feature Request: Add support for Jibay Embedding models `enhancement`

#### 🔒 Closed Issues
- [#29466](https://github.com/ggml-org/llama.cpp/issues/29466) Eval bug: --split-mode tensor crashes with GGML_ASSERT(bcj.nodes[i]) on second request (2x/3x Tesla P100, CUDA)
- [#31220](https://github.com/ggml-org/llama.cpp/issues/31220) Misc. bug: Speculative Decode Performance Drop
- [#29054](https://github.com/ggml-org/llama.cpp/issues/29054) Vulkan: deterministic GPU hang + SIGABRT on Intel Gen9.5 iGPU (UHD 630) with q8_0 KV cache — vk::Error escapes as std::terminate
- [#32757](https://github.com/ggml-org/llama.cpp/issues/32757) Feature Request: SYCL: support the compact indexed attention bias (#32740) for Inkling 2
- [#31129](https://github.com/ggml-org/llama.cpp/issues/31129) Eval bug: OpenVINO backend (GPU, Windows): process memory grows ~35 MB per request and never levels off. Reproduces on b11869
- [#34437](https://github.com/ggml-org/llama.cpp/issues/34437) Misc. bug: Vulkan iGPU places CPU-assigned model weights (-cmoe, -ncmoe, -ot ...=CPU, partial -ngl) into GTT-backed Vulkan_Host, exhausting GTT and causing ErrorDeviceLost
- [#34369](https://github.com/ggml-org/llama.cpp/issues/34369) CUDA: ~10% decode regression on Inkling 2 (inkling2_loop) between b12973 and b13085, caused by #34030 (ggml-alloc: reuse view parents in place)
- [#34194](https://github.com/ggml-org/llama.cpp/issues/34194) Paged prefix-sharing KV engine (INT4/INT2) — T4 measurements & possible cross-pollination (HL-HexCore)
- [#33731](https://github.com/ggml-org/llama.cpp/issues/33731) Feature Request: Migrate libmtmd from stb to Wuffs
- [#33649](https://github.com/ggml-org/llama.cpp/issues/33649) Eval bug: ERNIE-4.5-MoE ignores moe_norm_min (router weight normalization)
- [#33605](https://github.com/ggml-org/llama.cpp/issues/33605) Compile bug: XTheadVector build fails as the incorrect macro is checked in ggml-cpu in vec.cpp

### Ollama (`ollama/ollama`)

**Stars:** 189,934 · **Open issues:** 5,079 · **Last push:** 1h ago

On December 12, 2026, Ollama saw no new releases but made significant strides in documentation with the merged PRs, including the addition of an Audio capability page and comprehensive Teams documentation to improve user guidance. Additionally, #16218 improved the OpenAPI specification by adding missing fields to the ChatStreamEvent, enhancing the accuracy of API interactions. Developers also optimized the mlxrunner with PR #20343, enabling staging of Qwen4 and 3.8 flash next PLE rows more efficiently. On the issue front, notable concerns were raised regarding the MLX runner, with #20402 highlighting garbled context when handling concurrent requests to the Qwen4 model, and #20398 pointing out a significant throughput drop under specific concurrent request conditions which may warrant a default configuration change.

#### ✅ Merged PRs
- [#20369](https://github.com/ollama/ollama/pull/20369) docs: adding Audio capability page
- [#20395](https://github.com/ollama/ollama/pull/20395) docs: adding Teams documentation
- [#16218](https://github.com/ollama/ollama/pull/16218) docs: add missing fields to ChatStreamEvent in openapi.yaml
- [#20343](https://github.com/ollama/ollama/pull/20343) mlxrunner: stage Qwen4 and 3.8 flash next PLE rows from host files off the MLX thread

#### 🐛 New Issues
- [#20402](https://github.com/ollama/ollama/issues/20402) MLX runner: concurrent requests to qwen4:35b-a3b-nvfp4 (OLLAMA_NUM_PARALLEL=4) see garbled context; a single request is fine `bug`
- [#20398](https://github.com/ollama/ollama/issues/20398) Decode throughput drops ~43% with 3+ concurrent requests when slots are non-contiguous; consider enabling --kv-unified by default when OLLAMA_NUM_PARALLEL > 1 `bug`

#### 🔒 Closed Issues
- [#14680](https://github.com/ollama/ollama/issues/14680) OpenAPI spec: ChatStreamEvent missing usage fields in final chunk
- [#20353](https://github.com/ollama/ollama/issues/20353) qwen2.5vl:7b doesn't work in ollama-0.40.21: error loading model: unknown model architecture: 'qwen25vl'
- [#19989](https://github.com/ollama/ollama/issues/19989) Windows junction (symlink) model storage
- [#16045](https://github.com/ollama/ollama/issues/16045) web_search/web_fetch return 200 OK with empty body when Cloud usage is exhausted

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,987 · **Open issues:** 6,329 · **Last push:** <1h ago

Today, LiteLLM released v1.113.3, introducing a slew of improvements and fixes, including the restoration of budget emails and enhanced error handling for accounting features. This version saw contributions from 23 pull requests, with significant updates such as budget threshold notifications for organizations and fixes for session state token sealing in FIPS mode. Additionally, the v1.114.0-rc.3 candidate included a fix for the output dimension rejection in Mistral embeddings, highlighting an ongoing issue with dimension handling. Among the new issues reported, a notable bug involving unbounded weak reference entries in the CustomLogger was raised, indicating potential memory management concerns. Overall, today's updates reflect active development efforts and a focus on enhancing system stability and functionality.

#### 🚀 New Releases
- [v1.113.3](https://github.com/BerriAI/litellm/releases/tag/v1.113.3) v1.113.3
- [v1.112.5](https://github.com/BerriAI/litellm/releases/tag/v1.112.5) v1.112.5
- [v1.114.0-rc.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.0-rc.3) v1.114.0-rc.3

#### ✅ Merged PRs
- [#58289](https://github.com/BerriAI/litellm/pull/58289) fix(proxy): restore budget emails with the pinned enterprise wheel
- [#57745](https://github.com/BerriAI/litellm/pull/57745) feat(proxy): email recipients when organization spend crosses budget thresholds
- [#58193](https://github.com/BerriAI/litellm/pull/58193) fix(accounting): backport the due retry index, lock contention handling and the ledger off switch to stable/1.113.x (#54530, #55601, #56057, #56232, #58203)
- [#57057](https://github.com/BerriAI/litellm/pull/57057) fix(pass-through): bill fal queue submits sent with a stream flag in the body
- [#58254](https://github.com/BerriAI/litellm/pull/58254) fix(cost-map): drop the duplicate gpt-6.3-astra row and fix the price map test import
- [#56008](https://github.com/BerriAI/litellm/pull/56008) refactor(typing): clear 42 basedpyright Any errors across 17 files
- [#58192](https://github.com/BerriAI/litellm/pull/58192) fix(bedrock): backport #53370 to stable/1.111.x, keep content-part cache breakpoints under drop_params
- [#55538](https://github.com/BerriAI/litellm/pull/55538) feat(guardrails): allow Entra ID auth for Azure Content Safety
- [#58189](https://github.com/BerriAI/litellm/pull/58189) fix(proxy): seal session and MCP state tokens with the FIPS provider in fips_mode
- [#57471](https://github.com/BerriAI/litellm/pull/57471) fix(cost-map): rolling model metadata and deprecation audit (2026-12-11)
- [#58212](https://github.com/BerriAI/litellm/pull/58212) fix(accounting): backport the due retry index, lock contention handling and the ledger off switch to stable/1.112.x (#54530, #53925, #55601, #56057, #56232, #58203)
- [#58173](https://github.com/BerriAI/litellm/pull/58173) chore: bump versions on stable/1.113.x
- [#58194](https://github.com/BerriAI/litellm/pull/58194) fix(accounting): backport the due retry index, split claim lanes and the ledger off switch to rc/1.114.0 (#54530, #58203)
- [#58239](https://github.com/BerriAI/litellm/pull/58239) fix(ci): regenerate dashboard and control plane API types
- [#58235](https://github.com/BerriAI/litellm/pull/58235) feat(artifacts)!: enable gateway artifacts from the dashboard
- [#58232](https://github.com/BerriAI/litellm/pull/58232) fix(docker): build the AWS-LC FIPS module with gcc on arm64 in the stable/1.113.x FIPS image (#58231)
- [#58241](https://github.com/BerriAI/litellm/pull/58241) feat(ui): recommend object storage for Postgres-backed artifacts
- [#58217](https://github.com/BerriAI/litellm/pull/58217) fix(docker): precompile Python bytecode in the stable/1.113.x FIPS image (#57608)
- [#58216](https://github.com/BerriAI/litellm/pull/58216) fix(fips): backport the fips_mode HMAC, SigV4 and MCP bridge fixes to stable/1.113.x (#50875, #56918, #57099, #57098, #57692, #57378, #57979)
- [#58215](https://github.com/BerriAI/litellm/pull/58215) fix(fips): backport the Rust FIPS module fixes to stable/1.113.x (#54422, #54429, #55972, #57376)
- [#58240](https://github.com/BerriAI/litellm/pull/58240) test(proxy): fix flaky peer key revocation check
- [#58211](https://github.com/BerriAI/litellm/pull/58211) fix(guardrails): preserve key-deletion detection for pre-call hooks
- [#58224](https://github.com/BerriAI/litellm/pull/58224) fix(router): drop a removed optional pre-call check from every callback list
- [#58170](https://github.com/BerriAI/litellm/pull/58170) feat(skill-hub): add refresh from source for cached skills
- [#58238](https://github.com/BerriAI/litellm/pull/58238) feat(openrouter): support openrouter on /v1/audio/speech
- [#57742](https://github.com/BerriAI/litellm/pull/57742) fix(bug): report unmanaged objects and field drift across every dataplane
- [#58168](https://github.com/BerriAI/litellm/pull/58168) fix(bedrock): report recovered provider 4xx in fallback retries
- [#58167](https://github.com/BerriAI/litellm/pull/58167) fix(skill-hub): resolve slash-containing branch refs in pasted skill import URLs
- [#58234](https://github.com/BerriAI/litellm/pull/58234) test(realtime): wait for the sideband rejoin task to finish
- [#54944](https://github.com/BerriAI/litellm/pull/54944) fix(terraform): treat an already-removed team member as deleted on destroy
- [#58233](https://github.com/BerriAI/litellm/pull/58233) fix(logging): keep vLLM prompt fields in logs on a cache hit when a logging-only guardrail masked nothing
- [#58223](https://github.com/BerriAI/litellm/pull/58223) fix(ci): regenerate dashboard fleet model API types
- [#58159](https://github.com/BerriAI/litellm/pull/58159) test(mcp): pin catalog scans for policy guardrails and long tool-name prefix lookups
- [#58158](https://github.com/BerriAI/litellm/pull/58158) perf(mcp): read permissions once per MCP tool listing
- [#58231](https://github.com/BerriAI/litellm/pull/58231) fix(docker): build the AWS-LC FIPS module with gcc on arm64
- [#58134](https://github.com/BerriAI/litellm/pull/58134) fix(guardrails): log a guardrail run once when apply_guardrail calls its parent
- [#58177](https://github.com/BerriAI/litellm/pull/58177) fix(bedrock): backport #58019 to stable/1.113.x for v1.113.3
- [#57971](https://github.com/BerriAI/litellm/pull/57971) feat(proxy): show key identity in budget alert emails
- [#58227](https://github.com/BerriAI/litellm/pull/58227) fix(ui): restyle the Artifacts Explore entry
- [#58228](https://github.com/BerriAI/litellm/pull/58228) fix(proxy): restore prefix block hashes in logging callbacks and hash the prompt before masking
- [#54073](https://github.com/BerriAI/litellm/pull/54073) feat(ui): manage dataplanes through the control plane
- [#54072](https://github.com/BerriAI/litellm/pull/54072) feat(control-plane): serve the Admin UI and advertise API mode
- [#58180](https://github.com/BerriAI/litellm/pull/58180) test(gateway-inference): stop timing the timeout precedence test with a wall clock
- [#58191](https://github.com/BerriAI/litellm/pull/58191) fix(logging): stop the logging worker left behind when the event loop changes
- [#58195](https://github.com/BerriAI/litellm/pull/58195) test(rust): keep the logger process test off the remote cost map
- [#58132](https://github.com/BerriAI/litellm/pull/58132) test(proxy): count only proxy logger errors in the view setup timeout tests
- [#53162](https://github.com/BerriAI/litellm/pull/53162) fix(mcp): log the X-Forwarded-For present-but-disabled advisory at WARNING
- [#57735](https://github.com/BerriAI/litellm/pull/57735) fix(bug): delete and release fleet teams, models, and keys across dataplanes
- [#57729](https://github.com/BerriAI/litellm/pull/57729) fix(refactor): drive fleet teams, models, and keys through one shared fleet kind adapter
- [#58111](https://github.com/BerriAI/litellm/pull/58111) fix(vertex_ai): accept WebP, BMP, HEIC, HEIF, and AVIF images for Gemini Embedding 2
- [#58174](https://github.com/BerriAI/litellm/pull/58174) chore: bump versions on stable/1.112.x
- [#55616](https://github.com/BerriAI/litellm/pull/55616) feat(control_plane): fleet-wide virtual key limits via desired state and reconciliation
- [#58221](https://github.com/BerriAI/litellm/pull/58221) fix(bedrock): forward output_config.effort to Converse Claude on /v1/messages without a thinking block
- [#58120](https://github.com/BerriAI/litellm/pull/58120) fix(router): mirror to the silent model when a tool schema field is named like an upstream setting
- [#58196](https://github.com/BerriAI/litellm/pull/58196) fix(cost-map): add the 2027-05-09 end of life date to the Bedrock Stability AI rows
- [#58113](https://github.com/BerriAI/litellm/pull/58113) fix(proxy): bill OpenRouter /alpha/extractions pass-through from the reported cost
- [#58203](https://github.com/BerriAI/litellm/pull/58203) fix(proxy)!: stop draining spend deliveries when use_spend_logs_ledger is false
- [#58117](https://github.com/BerriAI/litellm/pull/58117) fix(prometheus): skip the payloadless success event of a Responses delete
- [#58119](https://github.com/BerriAI/litellm/pull/58119) fix(router): keep the primary request's storage opt-out on silent model mirrors
- [#58114](https://github.com/BerriAI/litellm/pull/58114) fix(guardrails): record prometheus metrics for policy pipeline steps
- [#58124](https://github.com/BerriAI/litellm/pull/58124) fix(complexity_router): keep one route index build when a cold-start caller is cancelled
- [#58109](https://github.com/BerriAI/litellm/pull/58109) fix(logging): keep the secret-redaction marker off the log record
- [#58121](https://github.com/BerriAI/litellm/pull/58121) fix(custom_logger_v2): detach subscriber cache finalizers when an entry is dropped
- [#55606](https://github.com/BerriAI/litellm/pull/55606) feat(control_plane)!: fleet-wide models via desired state and reconciliation
- [#48046](https://github.com/BerriAI/litellm/pull/48046) fix(cli): serialize PKCE credential refreshes
- [#58164](https://github.com/BerriAI/litellm/pull/58164) test(e2e): run the prompt cache growth tests on gpt-6.3-astra
- [#57902](https://github.com/BerriAI/litellm/pull/57902) feat(prometheus): add litellm_guardrail_actions_total counter for guardrail outcomes
- [#58199](https://github.com/BerriAI/litellm/pull/58199) fix(anthropic): retry without thinking when an older Claude model needs the tool turn to open with thinking
- [#58198](https://github.com/BerriAI/litellm/pull/58198) fix(proxy): skip a malformed team callback_settings instead of failing the request
- [#57844](https://github.com/BerriAI/litellm/pull/57844) fix(autoroute): stop the proxy's worker processes on lite autoroute stop
- [#58161](https://github.com/BerriAI/litellm/pull/58161) fix(artifacts): honor key permissions and paginate visible results
- [#54530](https://github.com/BerriAI/litellm/pull/54530) fix(accounting): index due retries and split delivery claim lanes
- [#56996](https://github.com/BerriAI/litellm/pull/56996) feat(router): send new sessions to the least busy kubernetes pod
- [#58150](https://github.com/BerriAI/litellm/pull/58150) feat(artifacts): show document previews in the library
- [#57966](https://github.com/BerriAI/litellm/pull/57966) feat(skill-hub): cache and serve skills imported from GitLab and self-hosted Git hosts
- [#58146](https://github.com/BerriAI/litellm/pull/58146) feat(cost-map): add global.openai.gpt-6.3-astra and us.openai.gpt-6.3-astra on Bedrock
- [#57550](https://github.com/BerriAI/litellm/pull/57550) chore(release): backport #56880 to stable/1.113.x
- [#57646](https://github.com/BerriAI/litellm/pull/57646) feat(proxy): upload UI Theme logo and favicon images into the S3 logging bucket
- [#58143](https://github.com/BerriAI/litellm/pull/58143) feat(cost-map): add gpt-6.3-astra and chatgpt/gpt-6.3-astra at OpenAI's published prices
- [#57965](https://github.com/BerriAI/litellm/pull/57965) perf(mcp): backport #56880 to rc/1.114.0
- [#57231](https://github.com/BerriAI/litellm/pull/57231) feat(otel): add excluded_services_scope to apply datastore exclusions to operator exporters
- [#58019](https://github.com/BerriAI/litellm/pull/58019) fix(bedrock): allow web_search on bedrock-runtime Responses API
- [#57394](https://github.com/BerriAI/litellm/pull/57394) refactor(cost): split shared/utils.py by concern
- [#57910](https://github.com/BerriAI/litellm/pull/57910) feat(gateway): serve JWT callers in Rust with allow_requests_on_db_unavailable on

#### 🐛 New Issues
- [#58092](https://github.com/BerriAI/litellm/issues/58092) [Bug]: custom_logger_v2._cache_subscribers leaks unbounded weakref.finalize entries on long-lived CustomLogger singletons `priority:p1` `domain:platform` 💬3
- [#58204](https://github.com/BerriAI/litellm/issues/58204) [Bug]: DBLookupDeadlineExceeded in litellm/proxy/db/db_lookup_gate.py `bug` `llm translation` `priority:p2` `domain:auth` 💬2
- [#58077](https://github.com/BerriAI/litellm/issues/58077) [Feature]: Cut ~265 MB per proxy process by not importing the generated prisma/types.py at runtime (measured on v1.113.1) `priority:p3` `domain:platform` 💬1
- [#58229](https://github.com/BerriAI/litellm/issues/58229) [Bug]: Mistral embeddings reject dimensions (Mistral's output_dimension) `llm translation` `priority:p2` `domain:non-chat-apis` 💬1
- [#58104](https://github.com/BerriAI/litellm/issues/58104) opencode_go: 400 "input/N/output: must be string" on every tool-result turn for models outside the model catalog (subq-savant-1.4-free) `llm translation` `domain:llm-translation` `priority:p2` 💬1
- [#58076](https://github.com/BerriAI/litellm/issues/58076) [Bug]: reasoning_effort rejected for opencode_go/step-5, zai/glm-5.4 and zai/glm-5-turbo (missing from the model cost map) `llm translation` `priority:p2` `domain:spend-budgets` 💬1
- [#58084](https://github.com/BerriAI/litellm/issues/58084) [Bug]: OpenRouter /alpha/extractions pass-through calls bill /usr/bin/bash.00 in SpendLogs `priority:p2` `domain:spend-budgets` 💬1
- [#58074](https://github.com/BerriAI/litellm/issues/58074) [Bug]: Successful Responses DELETE emits a Prometheus callback error `llm translation` `priority:p2` `domain:observability` 💬1
- [#58072](https://github.com/BerriAI/litellm/issues/58072) [Bug]: secret-redaction marker litellm_redacted=object() leaks into OpenTelemetry log attributes (Invalid type warning + recursive logging on every line) `priority:p2` `domain:observability` 💬1
- [#58303](https://github.com/BerriAI/litellm/issues/58303) [Feature]: Discover and read MCP skills through a named gateway endpoint
- [#58255](https://github.com/BerriAI/litellm/issues/58255) [Bug]: Issue with sorting agent usage in the dosage list `bug` `domain:ui` `priority:p2`
- [#58273](https://github.com/BerriAI/litellm/issues/58273) [Bug]: Deepgram transcription drops the language param (language=multi never reaches /v1/listen) `llm translation` `priority:p2` `domain:non-chat-apis`
- [#58292](https://github.com/BerriAI/litellm/issues/58292) [Bug]: Usage stuck on Dec 8th `bug` `priority:p1` `domain:spend-budgets`
- [#58247](https://github.com/BerriAI/litellm/issues/58247) [Bug]: litellm.Router() raises ModuleNotFoundError for redis on SDK-only installs `domain:sdk` `priority:p1`
- [#58205](https://github.com/BerriAI/litellm/issues/58205) [Bug]: EOL Python 3.9/3.10 floors, yanked chacha20 crate, EOL Go/Rust toolchain pins (found with eolaudit) `domain:sdk` `priority:p3`
- [#58206](https://github.com/BerriAI/litellm/issues/58206) [Bug]: OptionalChecks.set() tears down and recreates EncryptedContentAffinityCheck on every call when enabled via model_group_affinity_config `domain:routing` `priority:p2`
- [#58130](https://github.com/BerriAI/litellm/issues/58130) [Bug]: A rerank response that reports zero search units is counted as one query `llm translation` `priority:p2` `domain:spend-budgets`

#### 🔒 Closed Issues
- [#51452](https://github.com/BerriAI/litellm/issues/51452) [Bug]: ModelNotMappedError in litellm/utils.py
- [#49829](https://github.com/BerriAI/litellm/issues/49829) [Feature]: Publish a stable release containing the opencode_go provider (#48140)
- [#42111](https://github.com/BerriAI/litellm/issues/42111) [Bug]: `/v1/audio/speech` fails for OpenRouter: "Unable to map the custom llm provider=openrouter to a known provider"
- [#58092](https://github.com/BerriAI/litellm/issues/58092) [Bug]: custom_logger_v2._cache_subscribers leaks unbounded weakref.finalize entries on long-lived CustomLogger singletons
- [#38996](https://github.com/BerriAI/litellm/issues/38996) [Bug]: POST /v1/chat/completions with model a2a/{agent} bypasses object_permission.agents scope checks
- [#39529](https://github.com/BerriAI/litellm/issues/39529) [Feature]: litellm gateway, for custom openai provider, use model info API to get the context size instead of use builtin map
- [#57752](https://github.com/BerriAI/litellm/issues/57752) [Bug]: `lite autoroute stop` signals only the master PID (`os.kill`), leaving child worker processes alive and still serving the port
- [#29627](https://github.com/BerriAI/litellm/issues/29627) [Feature]: total tokens breakdown per model
- [#39744](https://github.com/BerriAI/litellm/issues/39744) [Bug]: lowest-latency routing treats tpm=0/rpm=0 as unlimited instead of blocked (falsy-zero in or-chain)
- [#39882](https://github.com/BerriAI/litellm/issues/39882) test_logging: test_level_routing_handler_falls_back_to_stderr_when_stdout_is_unusable leaves sys.stdout on a closed capsys stream, module teardown errors
- [#39909](https://github.com/BerriAI/litellm/issues/39909) [Bug]: register_model's case-insensitive builtin merge leaks one deployment's declared max_input_tokens/supports_vision into same-model-different-case deployments — Router silently excludes the wrong deployment from mixed-capability groups
- [#39911](https://github.com/BerriAI/litellm/issues/39911) Are community PRs still being reviewed?
- [#58048](https://github.com/BerriAI/litellm/issues/58048) [Bug]: ComplexityRouter._ensure_semantic_routelayer duplicates cold-start builds on cancel (missing PR #39954 fix)
- [#58104](https://github.com/BerriAI/litellm/issues/58104) opencode_go: 400 "input/N/output: must be string" on every tool-result turn for models outside the model catalog (subq-savant-1.4-free)
- [#58076](https://github.com/BerriAI/litellm/issues/58076) [Bug]: reasoning_effort rejected for opencode_go/step-5, zai/glm-5.4 and zai/glm-5-turbo (missing from the model cost map)
- [#58060](https://github.com/BerriAI/litellm/issues/58060) [Bug]: a guardrail run is logged twice when a wrapped apply_guardrail calls the parent's
- [#39854](https://github.com/BerriAI/litellm/issues/39854) [Bug]: CodestralTextCompletionConfig.get_supported_openai_params omits min_tokens despite being mapped
- [#57998](https://github.com/BerriAI/litellm/issues/57998) [Bug]: Function schema fields can suppress silent model mirroring
- [#58084](https://github.com/BerriAI/litellm/issues/58084) [Bug]: OpenRouter /alpha/extractions pass-through calls bill /usr/bin/bash.00 in SpendLogs
- [#58074](https://github.com/BerriAI/litellm/issues/58074) [Bug]: Successful Responses DELETE emits a Prometheus callback error
- [#58059](https://github.com/BerriAI/litellm/issues/58059) [Bug]: guardrails run as policy pipeline steps are missing from the litellm_guardrail_* Prometheus metrics
- [#57999](https://github.com/BerriAI/litellm/issues/57999) [Bug]: Honor the primary deployment’s storage opt-out when mirroring
- [#58072](https://github.com/BerriAI/litellm/issues/58072) [Bug]: secret-redaction marker litellm_redacted=object() leaks into OpenTelemetry log attributes (Invalid type warning + recursive logging on every line)

### Unsloth (`unslothai/unsloth`)

**Stars:** 83,549 · **Open issues:** 815 · **Last push:** <1h ago

On December 12, 2026, Unsloth released version v0.1.934-beta, which includes important Qwen4 enhancements, performance fixes, and the introduction of a live Monitor page that tracks tokens per second, CPU, GPU usage, and memory metrics. This update also features character voices, ten new characters, and increased speed for Qwen4 on Mac systems. Among the notable merged pull requests is #23114, which integrates the FP8 block size into training requests, thereby improving performance. However, the day also saw a significant new issue (#22937) regarding a severe speed regression reported by users after the previous update, highlighting concerns about performance stability.

#### 🚀 New Releases
- [v0.1.934-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.934-beta) Qwen4 Fixes + Monitor
- [v0.1.933-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) Qwen4 GGUF training + Monitor

#### ✅ Merged PRs
- [#23109](https://github.com/unslothai/unsloth/pull/23109) Pass the FP8 block size into FP8BlockQuantLinear explicitly
- [#22980](https://github.com/unslothai/unsloth/pull/22980) GGUF stream merge: float64 LoRA delta so a row does not depend on its tile (row-tile test red on AVX2 BLAS since #22910)
- [#23108](https://github.com/unslothai/unsloth/pull/23108) Add the bias inside the NF4 rows GEMV before rounding
- [#23114](https://github.com/unslothai/unsloth/pull/23114) Studio: pass UNSLOTH_FP8_EXPERTS_KEEP_SM80 through as a training request field
- [#23098](https://github.com/unslothai/unsloth/pull/23098) TP / EP uneven expert split: build only the local padded shard
- [#23101](https://github.com/unslothai/unsloth/pull/23101) Studio: H3 video download planner checks the RDNA int8 route on the selected GPU
- [#23106](https://github.com/unslothai/unsloth/pull/23106) Studio ROCm: share mapped weights before auto tensor parallel copies the denoiser shards
- [#23105](https://github.com/unslothai/unsloth/pull/23105) Studio: roll back a resident group move that fails part way
- [#23104](https://github.com/unslothai/unsloth/pull/23104) Studio: LTX-2.5 idle batch compile honours the batch row cap and frees its input clones
- [#23103](https://github.com/unslothai/unsloth/pull/23103) Studio: seeded image batching admits only the batch size its quality verdict measured
- [#23093](https://github.com/unslothai/unsloth/pull/23093) Pipeline parallel x FSDP2: keep accumulated gradients across an eval of a new shape
- [#23096](https://github.com/unslothai/unsloth/pull/23096) QAT expert stacks: per-expert NVFP4 fallback under torch.compile on torchao < 0.18
- [#23090](https://github.com/unslothai/unsloth/pull/23090) Tests: TP / PP direct-scaling CUDA case skips on the real CUDA probe (studio lane red since #23059)
- [#23082](https://github.com/unslothai/unsloth/pull/23082) Studio: on a spilled Qwen4, trade Auto context for expert cache
- [#23099](https://github.com/unslothai/unsloth/pull/23099) Bump installer pin to unsloth 2026.12.8
- [#22966](https://github.com/unslothai/unsloth/pull/22966) Studio: shrink the prompt cache instead of skipping the ROCm expert copy
- [#23094](https://github.com/unslothai/unsloth/pull/23094) Studio: Show chat edits as a Changes view in the browser panel
- [#23087](https://github.com/unslothai/unsloth/pull/23087) Expert replica and TP data-parallel gradient sync: one foreach copy per reduced bucket
- [#23095](https://github.com/unslothai/unsloth/pull/23095) load_in_8bit auto pick: check the device_map target GPU, not the current one
- [#23097](https://github.com/unslothai/unsloth/pull/23097) LoRA GGUF export: fold expert stacks with the rank they trained at
- [#23091](https://github.com/unslothai/unsloth/pull/23091) FSDP2 8-bit optimizer export: gather each decoded moment before decoding the next
- [#23092](https://github.com/unslothai/unsloth/pull/23092) Muon 8-bit momentum: convert dense resume checkpoints in bounded tiles
- [#23084](https://github.com/unslothai/unsloth/pull/23084) Scaled GGUF experts: scale routed rows without float32 activation copies
- [#23076](https://github.com/unslothai/unsloth/pull/23076) Studio: Redesign the chat Files popover with code, HTML and text previews
- [#23083](https://github.com/unslothai/unsloth/pull/23083) Inkling 2 residual kernels follow the Triton conventions; TP / DP gather test uses the shared port (rest lane red since #23045, #23047)
- [#23085](https://github.com/unslothai/unsloth/pull/23085) GGUF dense base export: flush a full shard before copying the next weight to the host
- [#23088](https://github.com/unslothai/unsloth/pull/23088) QAT distillation: save only candidate KD gradients in the dense top-k fallback
- [#23068](https://github.com/unslothai/unsloth/pull/23068) Studio: guard launch plans on CPU runners (hardware matrix, invariants, golden table)
- [#23070](https://github.com/unslothai/unsloth/pull/23070) TP vocab entropy backward: reuse the softmax tiles in place during GRPO
- [#23079](https://github.com/unslothai/unsloth/pull/23079) Swap TinyGEMM nibbles in bytes when repacking INT4 weights
- [#23078](https://github.com/unslothai/unsloth/pull/23078) Native TP: gather vocab-parallel head rows directly for no-grad dense scoring
- [#23080](https://github.com/unslothai/unsloth/pull/23080) Check INT4 repacks in row chunks instead of two whole-weight decodes
- [#23081](https://github.com/unslothai/unsloth/pull/23081) Pack INT4 checkpoint words inside the inverse layout kernel
- [#23069](https://github.com/unslothai/unsloth/pull/23069) Risky loader baseline: record the Inkling 2 residual kernel standalone fallback (Source lint red since #23045)
- [#23055](https://github.com/unslothai/unsloth/pull/23055) Muon unbatched expert stacks: write each expert's update into the output as it finishes
- [#23060](https://github.com/unslothai/unsloth/pull/23060) Studio: keep-tail micro-batch retry stands down for a capability crash (g-l lane red since #22984)
- [#23072](https://github.com/unslothai/unsloth/pull/23072) FSDP2 8-bit optimizer export: gather packed moments only to the checkpoint writer
- [#22845](https://github.com/unslothai/unsloth/pull/22845) Release Desktop: start the Windows packager with the build matrix
- [#23074](https://github.com/unslothai/unsloth/pull/23074) vLLM LoRA weight sync: scale and add the merged product in place, cast once
- [#23063](https://github.com/unslothai/unsloth/pull/23063) Ulysses hybrid: pack mixer inputs in send order, read packed conv inputs in place, split chunked SDPA queries once
- [#23071](https://github.com/unslothai/unsloth/pull/23071) FSDP2 8-bit optimizer export: decode packed moments into the writer's CPU buffer in bounded slices
- [#23067](https://github.com/unslothai/unsloth/pull/23067) TP checkpoint save: decode low-bit optimizer shards once for both checkpoint files
- [#23066](https://github.com/unslothai/unsloth/pull/23066) CPU optimizer step: stream 8-bit moments into 4-bit slots range by range on resume
- [#23061](https://github.com/unslothai/unsloth/pull/23061) FSDP2 stochastic-rounding transport: compute row scales without a float32 magnitude copy
- [#23064](https://github.com/unslothai/unsloth/pull/23064) DeepSeek V4 sink attention backward: replay each chunk over its window keys only
- [#23062](https://github.com/unslothai/unsloth/pull/23062) DeepSeek-V3.2 Ulysses: release local QKV around the context-parallel exchange
- [#23056](https://github.com/unslothai/unsloth/pull/23056) Muon: shape-check explicit Muon groups in add_param_group before adding them
- [#23059](https://github.com/unslothai/unsloth/pull/23059) TP / PP / EP gradient clipping: scale 16-bit grads in place on CUDA with the fp32 coefficient
- [#23036](https://github.com/unslothai/unsloth/pull/23036) Context parallel RL: gather hidden shards in batch layout
- [#23047](https://github.com/unslothai/unsloth/pull/23047) TP / PP eval gathers: gather rows straight into the result tensor
- [#23057](https://github.com/unslothai/unsloth/pull/23057) Tests: CPU fused RMSNorm plan test pins the zoo layer gate step (rest-3 red by test order since #23019)
- [#23034](https://github.com/unslothai/unsloth/pull/23034) Row-sharded FSDP2 embedding: skip the padding copy on ranks at the longest length
- [#23045](https://github.com/unslothai/unsloth/pull/23045) Inkling 2: fused Triton kernel for block and message attention residuals
- [#23046](https://github.com/unslothai/unsloth/pull/23046) Tests: GRPO TP local outputs worker names UTF-8 for its report (rest-2 encoding lint red since #23003)
- [#23054](https://github.com/unslothai/unsloth/pull/23054) Colocated GRPO rollouts: ask vLLM not to detokenize when nothing reads the text
- [#23058](https://github.com/unslothai/unsloth/pull/23058) Studio card replicas: restore the original split when a replica start fails or is refused
- [#23014](https://github.com/unslothai/unsloth/pull/23014) FSDP2 sharded resume: decode whole-row 8-bit Muon momentum shards from their saved scale blocks
- [#23032](https://github.com/unslothai/unsloth/pull/23032) Portable resume: slice maps for even tp shards from the global shape, no float64 id gather
- [#23026](https://github.com/unslothai/unsloth/pull/23026) Studio Windows ROCm: keep the training worker off Studio's AMD_SERIALIZE_COPY=3 default
- [#22997](https://github.com/unslothai/unsloth/pull/22997) Native FSDP2: restore exact torchao blocks from a one-GPU positional optimizer.pt
- [#23052](https://github.com/unslothai/unsloth/pull/23052) Server distillation support shift: keep hidden rows in native precision, free each weight tile before the next
- [#23035](https://github.com/unslothai/unsloth/pull/23035) Ulysses: lay out the all-to-all rank major without stack and cat
- [#23049](https://github.com/unslothai/unsloth/pull/23049) FSDP2 sharded load: size gather slices so all ranks fit the budget, gather NCCL into one buffer
- [#23044](https://github.com/unslothai/unsloth/pull/23044) DeepSeek-V3.2 Ulysses: keep top-k positions as uint16 through sparse attention
- [#23051](https://github.com/unslothai/unsloth/pull/23051) Host-offloaded embeddings: copy each distinct row once for repetitive batches
- [#23040](https://github.com/unslothai/unsloth/pull/23040) INT8 LoRA base packing: quantize the rotated tile in place, about half the scratch
- [#22999](https://github.com/unslothai/unsloth/pull/22999) GGUF stream merge: stream rotary query / key targets in row tiles
- [#23029](https://github.com/unslothai/unsloth/pull/23029) Tensor parallel scorers: masked rows no longer leak a nonfinite logprob gradient
- [#22996](https://github.com/unslothai/unsloth/pull/22996) Native FSDP2: save torchao low-bit moments of unevenly split parameters as float32 in the full export
- [#23041](https://github.com/unslothai/unsloth/pull/23041) Fast LoRA MLP backward: release the down-projection product and activation as soon as they are used
- [#23043](https://github.com/unslothai/unsloth/pull/23043) NF4 embedding decode: one 256-entry pair lookup per packed byte
- [#23050](https://github.com/unslothai/unsloth/pull/23050) Pipeline parallel per-layer embeddings: in-place lookup and one-allocation padded projection
- [#23037](https://github.com/unslothai/unsloth/pull/23037) Ulysses: build packed position ids with one range past a few documents
- [#23033](https://github.com/unslothai/unsloth/pull/23033) FP8 MoE on A100 / RTX 30xx: opt-in to keep experts in FP8 instead of dequantizing (UNSLOTH_FP8_EXPERTS_KEEP_SM80=1)
- [#22984](https://github.com/unslothai/unsloth/pull/22984) Studio: raise the micro-batch above the MTP rollback tail on recurrent targets
- [#23042](https://github.com/unslothai/unsloth/pull/23042) Studio Windows: pack background-pinned weights into power-of-two slabs (about 5 GiB less pinned host RAM on Wan2.2 5B)
- [#23013](https://github.com/unslothai/unsloth/pull/23013) CPU optimizer step: keep the GA staging ring within the requested budget
- [#23038](https://github.com/unslothai/unsloth/pull/23038) GDN float32 on gfx11: a float32 first load keeps the fast op, callable registry only with gfx11
- [#23022](https://github.com/unslothai/unsloth/pull/23022) FP8 per-tensor weights: decode and scale in one pass
- [#23030](https://github.com/unslothai/unsloth/pull/23030) Studio two-card serving: no paired batch on the primary during a pending compile, batch requests again when no replica can serve
- [#23016](https://github.com/unslothai/unsloth/pull/23016) Tests: deferred stop check CUDA case skips on the real CUDA probe (studio lane red since #22970)
- [#23025](https://github.com/unslothai/unsloth/pull/23025) AsyncGRPO: evict a partly registered LoRA before rolling back a failed slot reload
- [#23027](https://github.com/unslothai/unsloth/pull/23027) Studio VAE idle races: no GPU work while a CUDA graph capture is open
- [#22987](https://github.com/unslothai/unsloth/pull/22987) Inkling 2 CP: support shards shorter than the short convolution history
- [#23020](https://github.com/unslothai/unsloth/pull/23020) Packed GGUF dense base: decode frozen tables in 4 MiB tiles
- [#22978](https://github.com/unslothai/unsloth/pull/22978) FSDP2 half gather: widen float16 shards straight into the parameter buffers
- [#23023](https://github.com/unslothai/unsloth/pull/23023) Tests: TP top-1 half gloo test uses the shared rendezvous port (rest lane red since #22981)
- [#23004](https://github.com/unslothai/unsloth/pull/23004) AdamW4bit: stream dense moments into 4-bit state per chunk
- [#23010](https://github.com/unslothai/unsloth/pull/23010) Packed GRPO scoring: pre-sized static indices instead of boolean-mask gathers
- [#23019](https://github.com/unslothai/unsloth/pull/23019) CPU fused RMSNorm: patch only the loaded model, keep double backward, compile once
- [#22968](https://github.com/unslothai/unsloth/pull/22968) Studio: stop defaulting the MoE cache CPU share on PCIe 3 links
- [#23012](https://github.com/unslothai/unsloth/pull/23012) Optimizer state I/O: packed AdamW4bit DCP shards, packed 8-bit export gather, tiled Q8 embedding load
- [#22995](https://github.com/unslothai/unsloth/pull/22995) FSDP2: adapter saves gather 4-bit scales only when they write a 4-bit weight
- [#23021](https://github.com/unslothai/unsloth/pull/23021) 8-bit Adam: derive the single-weight plan's chunk from the program id
- [#23003](https://github.com/unslothai/unsloth/pull/23003) GRPO colocated vLLM tensor parallel: convert only this rank's logprobs
- [#23017](https://github.com/unslothai/unsloth/pull/23017) Server distillation: score only the sampled token for pure reverse KL
- [#22979](https://github.com/unslothai/unsloth/pull/22979) AdamW4bit: own the step counter on packed restore
- [#23001](https://github.com/unslothai/unsloth/pull/23001) DeepSeek-V3.2 Ulysses: gather indexer positions as int16 up to 65,536 tokens
- [#23000](https://github.com/unslothai/unsloth/pull/23000) Ulysses: exchange uneven whole KV groups instead of zero padding
- [#23015](https://github.com/unslothai/unsloth/pull/23015) Studio UniPC 2M: keep the inner flow grid off sigma 1 (NaN images on torch 2.10 and older)
- [#23018](https://github.com/unslothai/unsloth/pull/23018) Studio idle batch race: never record block or segment CUDA graphs, skip while an INT8 refresh is pending, no race on compiled loads without set_stance
- [#23007](https://github.com/unslothai/unsloth/pull/23007) offload_layers auto: a dense load that planned no layer still lets the trainer re-plan
- [#22994](https://github.com/unslothai/unsloth/pull/22994) fp8 LoRA: refresh offloaded codes before the small-row dequantized fallback
- [#22982](https://github.com/unslothai/unsloth/pull/22982) MFU logging: report the data parallel group's rate on every rank
- [#22998](https://github.com/unslothai/unsloth/pull/22998) Optimizer state offload: running total for the pinned budget, no re-sum per admission
- [#23008](https://github.com/unslothai/unsloth/pull/23008) Studio: keep the text encoder disk-full diagnostic cache-only under local_files_only
- [#22992](https://github.com/unslothai/unsloth/pull/22992) Studio: keep the live and API monitors usable while Settings is open
- [#23005](https://github.com/unslothai/unsloth/pull/23005) FSDP2 bnb 8-bit checkpoint: smaller (de)quantization scratch
- [#22989](https://github.com/unslothai/unsloth/pull/22989) FSDP2 row-sharded embedding: raise on out-of-range token ids on every rank
- [#22986](https://github.com/unslothai/unsloth/pull/22986) GGUF stream merge: reuse one buffer for buffered export range copies
- [#23006](https://github.com/unslothai/unsloth/pull/23006) FP4 quantize: encode E2M1 ties arithmetically
- [#22988](https://github.com/unslothai/unsloth/pull/22988) Studio H3-Image LoRA: split fused qkv as contiguous thirds, refuse non-finite or negative alpha
- [#22990](https://github.com/unslothai/unsloth/pull/22990) TP / CP first-batch digest: cover shifted targets and explicit packed boundaries
- [#22985](https://github.com/unslothai/unsloth/pull/22985) GGUF CPU decode: fall back per decoder key when torch.compile refuses
- [#22991](https://github.com/unslothai/unsloth/pull/22991) AsyncGRPO resume: apply the consumed-groups record only when TRL restores its cursor
- [#22993](https://github.com/unslothai/unsloth/pull/22993) int8 LoRA: free the shared activation codes with their input
- [#22981](https://github.com/unslothai/unsloth/pull/22981) TP DPO top-1 metric: reuse the softmax all-reduce max for half-precision logits
- [#22977](https://github.com/unslothai/unsloth/pull/22977) AsyncGRPO / AsyncDistillation: cheaper merged vLLM sync from FSDP2-sharded models
- [#22976](https://github.com/unslothai/unsloth/pull/22976) INT8 rollout decode: split-K computes the shared LoRA X @ A^T partial in one extra program per split
- [#22974](https://github.com/unslothai/unsloth/pull/22974) Cached suffix SDPA: lower right causal bias in eager, in-graph mask when traced or captured
- [#22971](https://github.com/unslothai/unsloth/pull/22971) offload_layers auto: dense FastLanguageModel loads arm the trainer re-plan and host promotion
- [#22975](https://github.com/unslothai/unsloth/pull/22975) FSDP2 block CUDA graphs: plan kept weights over every parameter group, each state once
- [#22953](https://github.com/unslothai/unsloth/pull/22953) adamw_4bit_unsloth: traceable compiled step, restride-safe overlap cache, aliased weights in order, no replay after launch
- [#22972](https://github.com/unslothai/unsloth/pull/22972) Studio: price a larger token split again before it runs on the replica card
- [#22970](https://github.com/unslothai/unsloth/pull/22970) GRPO rollouts: defer the per-token stop check on CUDA
- [#22954](https://github.com/unslothai/unsloth/pull/22954) GDN on ROCm gfx11: traceable float32 route under fullgraph, per-architecture tuner restore state
- [#22964](https://github.com/unslothai/unsloth/pull/22964) Block CUDA graphs: route kept layers from the whole keep plan on the first forward; every_n_layers skips count as kept
- [#22963](https://github.com/unslothai/unsloth/pull/22963) xformers attention: keep the sliding window on square prefill and cached queries, with a T4 backward
- [#22965](https://github.com/unslothai/unsloth/pull/22965) Studio on Windows gfx1151: prefer hipBLASLt for LoRA / QLoRA on dense models of 1.7B and up
- [#22951](https://github.com/unslothai/unsloth/pull/22951) ROCm GDN fault probe uses is_rocm_torch; expert LoRA rank DDP test uses the shared rendezvous port (rest lane red since #22918, #22920)
- [#19669](https://github.com/unslothai/unsloth/pull/19669) Studio: explain context-budget admission waits
- [#22952](https://github.com/unslothai/unsloth/pull/22952) Block CUDA graphs: build int8 Hadamard and sm_75 constants outside the graph pool; report graph errors as graph errors
- [#22946](https://github.com/unslothai/unsloth/pull/22946) Tests: Triton 3.9 interpreter rejects the adamw_4bit column mask; build scalar splats in their result dtype (rest lane red since #22903)
- [#22948](https://github.com/unslothai/unsloth/pull/22948) Studio Characters: hover select with bulk delete, icon sort, longer chip fade, sideways section chevrons
- [#22943](https://github.com/unslothai/unsloth/pull/22943) offload_layers auto: pair the measured promotion peak with the batch length it covers
- [#22955](https://github.com/unslothai/unsloth/pull/22955) install-kernels: check xformers the way import unsloth does, and install mslk when it needs it
- [#22950](https://github.com/unslothai/unsloth/pull/22950) GRPO on-policy distillation: score padded heads (Inkling) over the logical vocabulary
- [#22949](https://github.com/unslothai/unsloth/pull/22949) GGUF CPU decode: keep fake traces off the table cache; one compiled decoder per output dtype and mode
- [#22938](https://github.com/unslothai/unsloth/pull/22938) Tests: GGUF requant CUDA parity case skips on the real CUDA probe (studio lane red since #22910)
- [#22945](https://github.com/unslothai/unsloth/pull/22945) INT8 rollout decode: a zero-scale LoRA adapter keeps the weight-only W8A16 base
- [#22942](https://github.com/unslothai/unsloth/pull/22942) Studio LTX-2.5: take the low-RAM route for GGUF picks on float16 cards
- [#22944](https://github.com/unslothai/unsloth/pull/22944) FSDP2: refuse a sharded optimizer save that a node cannot resume (node-local storage)
- [#22927](https://github.com/unslothai/unsloth/pull/22927) Block CUDA graphs: with a partial gradient-checkpoint keep, graph only the recomputed layers (fixes 7x slow mode and capture crash)
- [#22923](https://github.com/unslothai/unsloth/pull/22923) Attention: keep cached multi-token suffixes causal on the unmasked SDPA and xformers routes
- [#22926](https://github.com/unslothai/unsloth/pull/22926) Studio: opt-in lower expert LoRA rank under Offload Auto for MoE models
- [#22928](https://github.com/unslothai/unsloth/pull/22928) Tests: encoding lint on the FSDP2 loop prefetch read, TP KV-spread drift tolerance, adamw_4bit sqrt guard (red since #22907, #22903)
- [#22930](https://github.com/unslothai/unsloth/pull/22930) adamw_4bit_unsloth: restore subnormal sqrt rescale on CUDA Triton < 3.6, keep overlapping weights out of the batch, compile on Triton 3.2
- [#22929](https://github.com/unslothai/unsloth/pull/22929) GGUF requant: correctly rounded sqrt so Q4_K / Q5_K CPU bytes match ggml
- [#22920](https://github.com/unslothai/unsloth/pull/22920) offload_layers auto: train the MoE expert stacks at the opted-in lower LoRA rank the plan found room for
- [#22922](https://github.com/unslothai/unsloth/pull/22922) CPU training: Inductor-fused RMSNorm forward and backward once a run repays the compile
- [#22917](https://github.com/unslothai/unsloth/pull/22917) SDPA cuDNN-first route: honour explicit caller priority, read the policy at run time under compile, do not cache OOM as a decline
- [#22921](https://github.com/unslothai/unsloth/pull/22921) Packed GGUF on CPU: compiled decoders write straight into the output slice, one compiled function per quant type
- [#22912](https://github.com/unslothai/unsloth/pull/22912) GDN routing tests: follow the packed-first _gdn_op contract and check fakes against it (red since #22868, #22893)
- [#22914](https://github.com/unslothai/unsloth/pull/22914) Inkling 2 experts-only NF4: full save reloads, adapter resume keeps the base pick, revision-aware offline check, lower reader peak
- [#22844](https://github.com/unslothai/unsloth/pull/22844) Studio Monitor: fix card drag reordering, hover-only card controls, glass-friendly cards
- [#22910](https://github.com/unslothai/unsloth/pull/22910) GGUF LoRA merge: requantize Q4_0 / Q4_1 directly (about 10x faster export) and stream targets in row tiles
- [#22915](https://github.com/unslothai/unsloth/pull/22915) ROCm APU: shared-memory growth shrinks the checkpoint-skip budget instead of recomputing every layer (Windows gfx1151 about 18% faster)
- [#22847](https://github.com/unslothai/unsloth/pull/22847) Studio: stop sticky character page elements jittering while scrolling in WebKit
- [#22911](https://github.com/unslothai/unsloth/pull/22911) Kernels: comment the new constexprs and request fp fusion explicitly (Triton guards red since #22872, #22899, #22903)
- [#22916](https://github.com/unslothai/unsloth/pull/22916) ROCm gfx12 K-tail pad: read the last 64 tokens in place, copy only the smaller tail
- [#22918](https://github.com/unslothai/unsloth/pull/22918) ROCm GDN: route float32 on gfx11 like the public function; per-architecture fla autotune caches on mixed hosts
- [#22913](https://github.com/unslothai/unsloth/pull/22913) Int8 rollout decode: per-shape shared memory fallback, one flag source, graph replay with retained masters, 64-bit offsets, tracing guards
- [#22909](https://github.com/unslothai/unsloth/pull/22909) Studio video: keep the streamed DiT residency on the card on Windows and WSL2 (no shared-memory spill)
- [#22906](https://github.com/unslothai/unsloth/pull/22906) Editor preview EOF smoke: open the preview from the New tab menu on desktop (red since #22785 and #22700)
- [#22891](https://github.com/unslothai/unsloth/pull/22891) Studio Krea 2: do not arm CUDA graphs under the prefix K/V plan (they never record)
- [#22564](https://github.com/unslothai/unsloth/pull/22564) Studio: let Max Tokens reach the window a vLLM, llama.cpp or Remote Unsloth server serves
- [#22889](https://github.com/unslothai/unsloth/pull/22889) int8 decode: written-out Triton error imports instead of __import__ (risky loader lint red since #22872)
- [#22907](https://github.com/unslothai/unsloth/pull/22907) FSDP2: prefetch the next executed unit for Inkling 2 looped decoder layers
- [#22905](https://github.com/unslothai/unsloth/pull/22905) Studio: row-sharded embedding toggle for FSDP2 training
- [#22903](https://github.com/unslothai/unsloth/pull/22903) adamw_4bit_unsloth: 28% faster Triton step and one launch for float32-state weights, bitwise same results
- [#22894](https://github.com/unslothai/unsloth/pull/22894) Inkling 2: faster packed expert reader; opt-in experts-only NF4 (UNSLOTH_NF4_HYBRID_EXPERTS_ONLY=1)
- [#22893](https://github.com/unslothai/unsloth/pull/22893) GDN op: run a pending dense check while a dense call is traced; prune fla configs per launch device on ROCm
- [#22902](https://github.com/unslothai/unsloth/pull/22902) nvfp4: keep the FlashInfer W4A16 route after a cold shape during CUDA graph capture
- [#22899](https://github.com/unslothai/unsloth/pull/22899) GRPO rollout parking: reuse codes only for the master they were quantized from
- [#22895](https://github.com/unslothai/unsloth/pull/22895) No-flash cuDNN attention: read the caller's SDPA policy first, only reorder priority, fall back on cuDNN failures
- [#22892](https://github.com/unslothai/unsloth/pull/22892) bitsandbytes 0.51: keep the stand-in's nested offset dtype, version-aware float storage capacity tests
- [#22890](https://github.com/unslothai/unsloth/pull/22890) Studio: fused Wan block on AMD Radeon AI PRO R9700 (RDNA4, gfx1201)
- [#22888](https://github.com/unslothai/unsloth/pull/22888) Studio: MiniMax-H3 QKV fusion frees each block's source projections (-5 GB load peak)
- [#22883](https://github.com/unslothai/unsloth/pull/22883) offload_layers auto: size the host promotion from the measured first step peak
- [#22881](https://github.com/unslothai/unsloth/pull/22881) EP: refuse a prebuilt optimizer inside the plan vote; name the every-rank contract when the vote cannot complete
- [#22882](https://github.com/unslothai/unsloth/pull/22882) RL: accept TRL's trailing vocab_size in the fused LM head; honour an explicit reward-model token budget on unpadded batches
- [#22872](https://github.com/unslothai/unsloth/pull/22872) GRPO: opt-in int8 weight decode for the rollout (UNSLOTH_INT8_ROLLOUT_DECODE=1)
- [#22884](https://github.com/unslothai/unsloth/pull/22884) Studio export: keep the checkpoint's fp32 A_log / dt_bias when a full finetune is reloaded in 16 bit
- [#22868](https://github.com/unslothai/unsloth/pull/22868) ROCm: narrow fla autotune to the measured config on gfx115x; check the GDN op on the packed layout first
- [#22863](https://github.com/unslothai/unsloth/pull/22863) offload_layers auto: first-step host promotion for every auto plan, outside layer-major, retried per train() run
- [#22870](https://github.com/unslothai/unsloth/pull/22870) FSDP2 row-sharded embedding: zero dropped gradient rows in place before the local add
- [#22866](https://github.com/unslothai/unsloth/pull/22866) Tests: CUDA-only tests skip on the recorded probe; saving fixture binds save.py stdlib imports (red since #22849, #22850, #22855)
- [#22865](https://github.com/unslothai/unsloth/pull/22865) GGUF packed on CPU: Inductor-compiled block decoders once they repay the compile
- [#22864](https://github.com/unslothai/unsloth/pull/22864) EP export: gather expert shards into the result and portable optimizer moments onto their owner only
- [#22862](https://github.com/unslothai/unsloth/pull/22862) Studio Wan fused: the trace check reads this thread compile state, not the process-wide flag (diffusion shard red since #22832)
- [#22861](https://github.com/unslothai/unsloth/pull/22861) GRPO: reuse the int8 / fp8 LoRA base across rollouts instead of re-quantizing it
- [#22851](https://github.com/unslothai/unsloth/pull/22851) Studio tests: cover the Characters replace and Monitor delete routes, decode sysctl as UTF-8 (red since #22767 and #22788)
- [#22860](https://github.com/unslothai/unsloth/pull/22860) Studio: MPS VAE RMS norm without the fp32 activation copy (Qwen-Image / Qwen-Image-2.1 on Mac)
- [#22858](https://github.com/unslothai/unsloth/pull/22858) Studio: plan FSDP2 CPU offload for Lion / AdEMAMix like Core steps them
- [#22855](https://github.com/unslothai/unsloth/pull/22855) AsyncGRPO: bound device staging of the LoRA host snapshot
- [#22859](https://github.com/unslothai/unsloth/pull/22859) Studio: draft a spilled Qwen4 MTP at depth 2, not 3
- [#22850](https://github.com/unslothai/unsloth/pull/22850) MFU counts fused MoE experts; keep fp32 A_log / dt_bias in 16-bit full finetune saves
- [#22849](https://github.com/unslothai/unsloth/pull/22849) Run cuDNN attention for causal training on torch builds without flash (Windows), 1.27x on RTX 5090
- [#22842](https://github.com/unslothai/unsloth/pull/22842) EP: vote on the full expert plan, and refuse mixed re-entry on every rank instead of hanging
- [#22832](https://github.com/unslothai/unsloth/pull/22832) Studio: fused Wan block (FP32 LayerNorm, modulation, gated residual) on AMD Strix Halo (gfx1151)
- [#22848](https://github.com/unslothai/unsloth/pull/22848) GRPO prompt mean test: take its rendezvous port from the shared helper (port guard red since #22820)
- [#22846](https://github.com/unslothai/unsloth/pull/22846) Studio: FLUX.3 Klein Base keeps the text-stream cache on offloaded denoisers (8 GB cards)
- [#22843](https://github.com/unslothai/unsloth/pull/22843) Studio: default offload Auto on a single discrete ROCm GPU, as on NVIDIA
- [#22828](https://github.com/unslothai/unsloth/pull/22828) Studio: translate the Characters settings, character voice and Monitor strings; settings smoke opens the Characters tab
- [#22838](https://github.com/unslothai/unsloth/pull/22838) Studio Monitor: the edit-mode grid wash follows the contrast slider (contrast test red since #22788)
- [#22830](https://github.com/unslothai/unsloth/pull/22830) Studio: MiniMax-H3 video uses the per-row AdaLN kernels on an uncompiled resident denoiser
- [#22823](https://github.com/unslothai/unsloth/pull/22823) Studio tests: a DFlash2 Auto pick that misses by a little keeps the drafter
- [#22685](https://github.com/unslothai/unsloth/pull/22685) Studio: exports keep running when the Export page is reloaded or closed
- [#22819](https://github.com/unslothai/unsloth/pull/22819) offload_layers: keep first-step host promotion under the load-time max_memory cap
- [#22829](https://github.com/unslothai/unsloth/pull/22829) FSDP2 bitsandbytes AdEMAMix: layout from the stepping device, paged CPU shards, XPU fallback, fp32 fallback pricing
- [#22834](https://github.com/unslothai/unsloth/pull/22834) Bump installer pins to unsloth 2026.12.7 and unsloth-zoo 2026.12.6
- [#22833](https://github.com/unslothai/unsloth/pull/22833) Paged 8-bit shard alias test: rendezvous through a FileStore so it runs on Windows
- [#22824](https://github.com/unslothai/unsloth/pull/22824) xdist group check: stand down on pytest-xdist 3.9, which sends group names beside the node ids (fails every loadgroup job since 3.9.0)
- [#22826](https://github.com/unslothai/unsloth/pull/22826) MoE autotune: gate the CUDA stack restore on is_rocm_torch, not torch.version.hip (ROCm gate red since #22803)
- [#22821](https://github.com/unslothai/unsloth/pull/22821) MoE TP / EP: keep only the top_k router scores for checkpoint replay
- [#22820](https://github.com/unslothai/unsloth/pull/22820) GRPO: count only groups with loss tokens in the prompt mean; accept empty completions in the truncation check
- [#22827](https://github.com/unslothai/unsloth/pull/22827) Studio: train Muon adapters at the default update RMS
- [#22825](https://github.com/unslothai/unsloth/pull/22825) Model picker contracts: follow #22442 (shared configMeta, wider disabled condition)
- [#22818](https://github.com/unslothai/unsloth/pull/22818) EP MoE: do not dispatch masked expert ids
- [#22793](https://github.com/unslothai/unsloth/pull/22793) Studio: show when a chat switches models
- [#22822](https://github.com/unslothai/unsloth/pull/22822) Studio video: reuse the cached float16 text encoder on later small-host loads instead of converting it in RAM again
- [#22788](https://github.com/unslothai/unsloth/pull/22788) Studio: add a live Monitor page for hardware and model activity
- [#22697](https://github.com/unslothai/unsloth/pull/22697) Clarify explicit project memory scope precedence
- [#22725](https://github.com/unslothai/unsloth/pull/22725) Studio ExLlamaV3: install exllamav3 1.7.2 and explain an engine too old for the model
- [#22784](https://github.com/unslothai/unsloth/pull/22784) Studio: character voices
- [#22810](https://github.com/unslothai/unsloth/pull/22810) Tests: undo patch_loss_functions after the CPU cross entropy test; nonfinite loss test pins the stock loss
- [#22779](https://github.com/unslothai/unsloth/pull/22779) Studio: ten new starter characters

#### 🐛 New Issues
- [#22854](https://github.com/unslothai/unsloth/issues/22854) 1933 update issue `feature request` `bug` 💬9
- [#22937](https://github.com/unslothai/unsloth/issues/22937) [Bug] Severe speed regression after installing update 11/12/2025 from 70t/s to 20. RTX3060 `feature request` `bug` 💬4
- [#22880](https://github.com/unslothai/unsloth/issues/22880) [Bug] I Updated and everything broke `feature request` `bug` 💬2
- [#22973](https://github.com/unslothai/unsloth/issues/22973) [Bug] Qwen4-35B-A3B GGUF merged export fails on PLE/ngram embedding tensor mapping after successful AMD QLoRA training `feature request` `bug` 💬2
- [#22852](https://github.com/unslothai/unsloth/issues/22852) [Feature] More cloud model provider or enhance "custom" in connection. `feature request` 💬2
- [#22904](https://github.com/unslothai/unsloth/issues/22904) [Feature] : Add Periodic Checkpoint Saving and Resume Support to Decision Trainer `feature request` 💬2
- [#22835](https://github.com/unslothai/unsloth/issues/22835) [Bug?] Connections: per-message server timings are mostly not stored, so the speed metrics are missing with an OpenAI-compatible local server (is this intended?) `feature request` `bug` 💬2
- [#23009](https://github.com/unslothai/unsloth/issues/23009) [Feature] Cast Templates, Character References & Bot/Subagent Personas `feature request` 💬1
- [#23053](https://github.com/unslothai/unsloth/issues/23053) [Feature] Nanbeige/Nanbeige4.3-3B-GGUF `feature request` 💬1
- [#22857](https://github.com/unslothai/unsloth/issues/22857) Studio: API confirmation that a specific GGUF request has stopped after cancellation? 💬1
- [#23086](https://github.com/unslothai/unsloth/issues/23086) [Bug] Update Struck `feature request` `bug`
- [#23065](https://github.com/unslothai/unsloth/issues/23065) [Feature] Add a "3D Models" tab to download and generate 3D assets `feature request`
- [#23002](https://github.com/unslothai/unsloth/issues/23002) [Bug] GRPO crashes with `shape mismatch` in micro-batch scoring `_merge` (2026.12.x, PrefixGrouper on) — fixed by #20391
- [#22957](https://github.com/unslothai/unsloth/issues/22957) [Bug] Studio: Japanese ruby readings are mixed into knowledge base passages
- [#22956](https://github.com/unslothai/unsloth/issues/22956) [Feature] Allow configuring the context length in Decision Trainer `feature request`
- [#22947](https://github.com/unslothai/unsloth/issues/22947) Supported Studio GGUF unload and cold maintenance verification on Windows
- [#22919](https://github.com/unslothai/unsloth/issues/22919) [Feature] Add Strata config JSON `feature request`

#### 🔒 Closed Issues
- [#22251](https://github.com/unslothai/unsloth/issues/22251) [Bug] Does not list on device models already downloaded
- [#22100](https://github.com/unslothai/unsloth/issues/22100) [Bug] Scheduled tasks fail with "The model took too long to answer." even though same prompt works fine in a normal chat
- [#22585](https://github.com/unslothai/unsloth/issues/22585) [Feature] Allow for exact sampling parameter values.
- [#22716](https://github.com/unslothai/unsloth/issues/22716) [Bug] Loading an EXL3-quantized model in Unsloth Studio with the **ExLlamaV3 (tabbyapi) engine** fails
- [#22399](https://github.com/unslothai/unsloth/issues/22399) [Bug] Windows AMD: Managed Strata exits with CP932 encoding error after successfully loading Qwen4-35B-A3B
- [#22221](https://github.com/unslothai/unsloth/issues/22221) Model called `more` command with 2 files, did not interact, causing a timeout

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,246 · **Open issues:** 437 · **Last push:** 6h ago

On December 12, 2026, there were no new releases for AIBrix, but several important pull requests were merged that enhanced system performance and addressed bugs. Notably, PR #3843 improved gateway inference spans by including PD prefill and fixing latency issues with combined pod routing. Additionally, PR #3829 optimized the default runtime HTTP client to aiohttp, aiming to refresh efficiently and streamline the handling of models. A significant new issue was raised with #3837, highlighting that gateway inference spans were missing PD prefill time, and combined pods were indicating negative routing latency, indicating critical areas for future attention.

#### ✅ Merged PRs
- [#3843](https://github.com/vllm-project/aibrix/pull/3843) [Bug] Include PD prefill in gateway inference spans and fix combined pod routing latency
- [#3844](https://github.com/vllm-project/aibrix/pull/3844) [Docs] Use --kv-events-config in the KV event sync vLLM examples
- [#3839](https://github.com/vllm-project/aibrix/pull/3839) [CI] Shorten the ModelClaim controller waits in e2e tests
- [#3838](https://github.com/vllm-project/aibrix/pull/3838) [Bug] Return empty models fast if k8s disabled.
- [#3829](https://github.com/vllm-project/aibrix/pull/3829) [Perf][Bug] Batch: default runtime HTTP client to aiohttp, optimize refresh, and offload /v1/models
- [#3835](https://github.com/vllm-project/aibrix/pull/3835) [CI] Shorten the ModelClaim controller waits in unit and integration tests
- [#3832](https://github.com/vllm-project/aibrix/pull/3832) [Perf] Guard disabled klog.V(4)/V(5) calls on the scrape and request paths

#### 🐛 New Issues
- [#3837](https://github.com/vllm-project/aibrix/issues/3837) [Bug] Gateway inference spans miss PD prefill time and combined pods report negative routing latency `kind/bug` `area/gateway` `triage/accepted` `bug` 💬4
- [#3831](https://github.com/vllm-project/aibrix/issues/3831) [Bug] Helm chart's controller-manager ServiceMonitor also selects other operators' metrics Services `kind/bug` `triage/accepted` `area/installation` 💬3
- [#3845](https://github.com/vllm-project/aibrix/issues/3845) [Feature][Gateway] Use SGLang P/D watchdog stalls to temporarily exclude unresponsive decode pods `kind/bug` `area/gateway` `area/testing` 💬1
- [#3836](https://github.com/vllm-project/aibrix/issues/3836) [Bug] metadata-service /v1/models can block the event loop when Kubernetes config or RBAC is missing `kind/bug` `triage/accepted` `area/batch` `bug` 💬1

#### 🔒 Closed Issues
- [#3652](https://github.com/vllm-project/aibrix/issues/3652) [RFC] Async video jobs invisible to request counts, admission, drain, and RPS
- [#2962](https://github.com/vllm-project/aibrix/issues/2962) [RFC]: Support Encode/Prefill/Decode (EPD) Disaggregation in AIBrix Gateway
- [#3722](https://github.com/vllm-project/aibrix/issues/3722) [Bug] An async video job is deleted when it is polled while its pod is being updated, because GetPod misses the pod mid-update
- [#3837](https://github.com/vllm-project/aibrix/issues/3837) [Bug] Gateway inference spans miss PD prefill time and combined pods report negative routing latency

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,692 · **Open issues:** 754 · **Last push:** <1h ago

On December 12, 2026, Semantic Router had a routine maintenance day with no new releases. Among the recent significant merged pull requests, key features included the ability to search maintained recipes from the plan-space (#7586) and an explanation of model-pool Pareto roles and evidence gaps (#7565). Additionally, a bug fix addressed the registration of the original MMLU benchmark separately from MMLU-Pro (#8187). A notable new issue was raised regarding overdrawn local token buckets reporting negative quotas and rejecting zero-token requests (#8656), which has garnered some attention for its potential impact on system performance.

#### ✅ Merged PRs
- [#8507](https://github.com/vllm-project/semantic-router/pull/8507) [Test] Verify Copilot CLI listener rules against a live Router
- [#8187](https://github.com/vllm-project/semantic-router/pull/8187) [Bug] Register original MMLU benchmark separately from MMLU-Pro
- [#7586](https://github.com/vllm-project/semantic-router/pull/7586) [Feature] recipe-lab sub 11: Make maintained recipes searchable from plan-space
- [#7565](https://github.com/vllm-project/semantic-router/pull/7565) [Feature] Explain model-pool Pareto roles and evidence gaps
- [#8658](https://github.com/vllm-project/semantic-router/pull/8658) [Feature] Fail an agent session over by the model's publisher: one vendor's server error leaves the others behind a shared gateway alone
- [#8636](https://github.com/vllm-project/semantic-router/pull/8636) Bump uv from 0.12.5 to 0.13.4 in /tools/agent in the pip group across 1 directory
- [#8140](https://github.com/vllm-project/semantic-router/pull/8140) Bump the uv group across 3 directories with 1 update
- [#5638](https://github.com/vllm-project/semantic-router/pull/5638) build(deps): bump the pip group across 2 directories with 1 update

#### 🐛 New Issues
- [#8656](https://github.com/vllm-project/semantic-router/issues/8656) [Bug] Overdrawn local token buckets report negative quota and reject zero-token requests `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#8682](https://github.com/vllm-project/semantic-router/issues/8682) [Feature] Run vela3 span passes on the GPU fast path `enhancement` `accepted` `wg/router-models-inference-runtime` 💬3
- [#8669](https://github.com/vllm-project/semantic-router/issues/8669) [Bug] Request graph vote returns the wrong answer when the first answer catches up in a tie `bug` `accepted` `in-progress` `wg/mom-routing` 💬2
- [#8681](https://github.com/vllm-project/semantic-router/issues/8681) [Bug] TextRank can overwrite previously returned sentence scores during prompt compression `bug` `accepted` `in-progress` `wg/agentic-context` 💬2
- [#8678](https://github.com/vllm-project/semantic-router/issues/8678) [Feature] Document d3.1-nano `accepted` `in-progress` `wg/router-models-inference-runtime` `documentation` 💬2
- [#8645](https://github.com/vllm-project/semantic-router/issues/8645) [Feature] Split Qwen3.5 decoder layers across GPUs `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8644](https://github.com/vllm-project/semantic-router/issues/8644) [Feature] Place one model on several GPUs `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8647](https://github.com/vllm-project/semantic-router/issues/8647) [Feature] Keep state-once and cached states on each stage's GPU `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8648](https://github.com/vllm-project/semantic-router/issues/8648) [Feature] Capture graphs per stage of a split model `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8646](https://github.com/vllm-project/semantic-router/issues/8646) [Feature] Run the Decision 3.0 vision tower on a GPU of a split model `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8649](https://github.com/vllm-project/semantic-router/issues/8649) [Feature] Serve split models from vllm-sr serve and the Helm chart `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8650](https://github.com/vllm-project/semantic-router/issues/8650) [Feature] Run fused decoder layers per stage of a split model `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8673](https://github.com/vllm-project/semantic-router/issues/8673) [Feature] Run fused decoder layers with gated adapters on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8674](https://github.com/vllm-project/semantic-router/issues/8674) [Feature] Capture graphs per gated adapter on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8675](https://github.com/vllm-project/semantic-router/issues/8675) [Feature] Compute gated adapter updates only on gated rows `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8676](https://github.com/vllm-project/semantic-router/issues/8676) [Feature] Add d3.1-nano as a built-in Decision 3.0 model `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8677](https://github.com/vllm-project/semantic-router/issues/8677) [Feature] Record d3.1-nano golden answers on CUDA `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8683](https://github.com/vllm-project/semantic-router/issues/8683) [Feature] Run vela3-turbo replay rows on the GPU fast path `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8685](https://github.com/vllm-project/semantic-router/issues/8685) [Feature] Run several gated adapters in one forward `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8687](https://github.com/vllm-project/semantic-router/issues/8687) [Feature] Publish an FP8 d3.1-nano package `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8686](https://github.com/vllm-project/semantic-router/issues/8686) [Feature] List d3.1-nano in the router and dashboard catalogs `enhancement` `accepted` `in-progress` `wg/router-models-inference-runtime` 💬2
- [#8731](https://github.com/vllm-project/semantic-router/issues/8731) [Bug] One session's failures open the fallback circuit breaker for every user `bug` `accepted` `wg/mom-routing` 💬1
- [#8724](https://github.com/vllm-project/semantic-router/issues/8724) [Bug] Requests that set prompt_cache_retention are refused with 400 `bug` `accepted` `wg/data-plane-networking` 💬1
- [#8726](https://github.com/vllm-project/semantic-router/issues/8726) [Bug] Router Replay doesn't record why a fallback candidate was skipped `bug` `accepted` `wg/mom-routing` 💬1
- [#8705](https://github.com/vllm-project/semantic-router/issues/8705) [Bug] Milvus pending responses read fields by position and can overwrite the wrong entry `bug` `needs-acceptance` `needs-info` `wg/agentic-context` 💬1
- [#8721](https://github.com/vllm-project/semantic-router/issues/8721) [Feature] Add Baseten provider and model mappings `enhancement` `accepted` `wg/data-plane-networking` 💬1

#### 🔒 Closed Issues
- [#8180](https://github.com/vllm-project/semantic-router/issues/8180) [Bug] Register original MMLU benchmark to the correct dataset implementation
- [#7535](https://github.com/vllm-project/semantic-router/issues/7535) [Feature] Exercise the Copilot CLI plugin's listener-rules path against a live Router

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*