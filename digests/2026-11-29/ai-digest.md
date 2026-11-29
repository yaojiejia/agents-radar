# 📡 AI Ecosystem Digest — 2026-11-29

> Generated 2026-11-29 03:30 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 157,432 | 27 | 2 | 0 | 0 |
| [OpenAI Codex](https://github.com/openai/codex) | 136,715 | 19 | 4 | 3 | 0 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 109,327 | 0 | 0 | 0 | 0 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,482 | 6 | 6 | 0 | 0 |
| [OpenCode](https://github.com/anomalyco/opencode) | 229,839 | 27 | 12 | 7 | 0 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,020 | 20 | 16 | 1 | 5 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 395,410 | 112 | 123 | 151 | 1 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 266,804 | 8 | 24 | 1 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 97,781 | 16 | 3 | 20 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,172 | 18 | 18 | 47 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 136,520 | 17 | 6 | 17 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 188,430 | 11 | 1 | 1 | 1 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 64,088 | 6 | 15 | 61 | 4 |
| [Unsloth](https://github.com/unslothai/unsloth) | 80,447 | 9 | 5 | 134 | 0 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,213 | 6 | 5 | 9 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,571 | 8 | 9 | 8 | 0 |

---

## ✨ Highlights

- **Qwen Code** released multiple versions including [v0.29.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0) and [desktop-v0.29.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.0).
- **OpenClaw** published [v2026.11.11](https://github.com/openclaw/openclaw/releases/tag/v2026.11.11).
- **vLLM** merged [PR #67844](https://github.com/vllm-project/vllm/pull/67844) to enable Octave KV on RDNA4 with native HIP kernels.
- An issue in **OpenCode**, [#66944](https://github.com/anomalyco/opencode/issues/66944), regarding heap growth during plugin file reloads, received 18 comments, indicating significant community interest.
- **AIBrix** has a newly opened issue, [#3652](https://github.com/vllm-project/aibrix/issues/3652), suggesting that async video jobs are invisible to request counts, which gathered considerable attention with 9 comments.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 157,432 · **Open issues:** 16,516 · **Last push:** <1h ago

Today, there were no new releases or merged pull requests for Claude Code. However, a notable issue was raised by a long-time user expressing dissatisfaction with increased refusals, hand-offs, and an elevated error rate, potentially contemplating cancellation of their usage. Additionally, users submitted several feature requests, including enhancements for the /resume picker to display currently running sessions and the ability for users to opt-in for prompt-cache keepalive. Bug reports were also submitted regarding idle notifications in agent teams and a glitch in the Desktop app that affects responsiveness after reaching the usage limit. Overall, while there were no updates, the community appears actively engaged in discussing features and issues.

#### 🐛 New Issues
- [#112930](https://github.com/anthropics/claude-code/issues/112930) [MODEL] Long-time Claude Code user: refusals/hand-offs, credit burn, and error rate now worse than Codex — considering cancelling `bug` `platform:windows` `area:cost` `area:model` 💬3
- [#112876](https://github.com/anthropics/claude-code/issues/112876) [FEATURE] /resume picker: show which sessions are currently running, and allow a settable "done" status 💬3
- [#112845](https://github.com/anthropics/claude-code/issues/112845) [BUG] Agent teams: teammate idle notifications wake the lead on every turn, even while it's only waiting on its own background tasks `bug` `platform:windows` `area:agents` 💬1
- [#112935](https://github.com/anthropics/claude-code/issues/112935) [GitHub integration] `github-integration` 💬1
- [#112940](https://github.com/anthropics/claude-code/issues/112940) [FEATURE] User opt-in for the prompt-cache keepalive, not only the server flag `enhancement` `platform:linux` `area:cost`
- [#112939](https://github.com/anthropics/claude-code/issues/112939) [FEATURE] Granular context management in Claude Projects: archive main-thread ranges (or the whole thread) into frozen threads, plus gated irreversible deletion `enhancement` `area:desktop`
- [#112938](https://github.com/anthropics/claude-code/issues/112938) [BUG] Grep's type description refers to an undeclared include parameter in claude -p `bug` `has repro` `platform:macos` `area:tools`
- [#112937](https://github.com/anthropics/claude-code/issues/112937) [FEATURE] I recommend that Anthropic provide a link in the Opus 5.5 mode to the Interactive Mode docs page. `enhancement`
- [#112936](https://github.com/anthropics/claude-code/issues/112936) [BUG] Mods: a hook's allow runs a Bash call but leaves its allowed_domains closed
- [#112934](https://github.com/anthropics/claude-code/issues/112934) [BUG] Desktop app (Code tab) keeps responding after 5-hour usage limit is reached, while CLI sessions are blocked `bug`
- [#112933](https://github.com/anthropics/claude-code/issues/112933) Feature request: let a pre-approved task start a session later, unattended (timed wake / after usage-limit reset) `enhancement` `platform:windows` `area:claude-code-web` `area:desktop`
- [#112932](https://github.com/anthropics/claude-code/issues/112932) Skills are listed twice when a plugin bundles them and its own MCP server also serves them `bug` `has repro` `platform:macos` `area:mcp`
- [#112931](https://github.com/anthropics/claude-code/issues/112931) [FEATURE] Beyond Reasoning Effort: Declarative Per-Agent Reasoning Intent for Agentic Engineering `enhancement` `area:model` `area:agents`
- [#112929](https://github.com/anthropics/claude-code/issues/112929) [FEATURE] Auto read-aloud while streaming in Projects and Code sessions (desktop app) `enhancement` `platform:macos` `area:desktop`
- [#112928](https://github.com/anthropics/claude-code/issues/112928) [Desktop][macOS 27] Updates require permanent Background App Activity; update on launch with a user-chosen install instead `enhancement` `platform:macos` `area:desktop`
- [#112927](https://github.com/anthropics/claude-code/issues/112927) [GitHub integration] `bug` `needs-info` `github-integration`
- [#112926](https://github.com/anthropics/claude-code/issues/112926) [BUG] Desktop Code tab: thread linked to a local environment is picked up by both the cloud worker and the local environment, so they run the same prompt twice `bug` `platform:wsl` `area:desktop`
- [#112925](https://github.com/anthropics/claude-code/issues/112925) [BUG] Code Mode: MCP and mod tools set to load up front (`alwaysLoad`, `isDeferred: false`) aren't declared to the model at all `bug` `has repro` `platform:windows` `area:tools`
- [#112924](https://github.com/anthropics/claude-code/issues/112924) [FEATURE] Mods: let a mod set its tool server's `instructions`, fixed or generated at session start `enhancement` `area:tools` `area:plugins`
- [#112923](https://github.com/anthropics/claude-code/issues/112923) [GitHub integration] `bug` `platform:web` `github-integration`
- [#112922](https://github.com/anthropics/claude-code/issues/112922) [BUG] Context editing: clear_tool_uses_20250919 keeps one more old tool result when the newest tool result is very short, which breaks the prompt cache. `bug` `platform:linux` `area:api`
- [#112921](https://github.com/anthropics/claude-code/issues/112921) [FEATURE] control over a cloud session's VM lifecycle: keep it alive without a model request, and warn before it restarts or is reclaimed `enhancement` `area:claude-code-web` `platform:web`
- [#112920](https://github.com/anthropics/claude-code/issues/112920) [FEATURE] let a plugin place prompt-cache breakpoints in Claude Code's own requests `enhancement` `area:api` `area:plugins`
- [#112919](https://github.com/anthropics/claude-code/issues/112919) Claude Desktop (Code tab), Windows: computer-use overlay keeps the old display size after HDMI unplug/replug; colored frame stays after the turn ends `bug` `platform:windows` `area:desktop`
- [#112918](https://github.com/anthropics/claude-code/issues/112918) Bug report for Anthropic - Claude desktop app (Code tab): the Bash tool cannot … `bug` `platform:windows` `area:bash` `area:desktop`
- [#112917](https://github.com/anthropics/claude-code/issues/112917) Remote Control sessions exit after exactly 60 minutes idle (new since about 202… `bug` `platform:windows` `regression` `area:desktop`
- [#112916](https://github.com/anthropics/claude-code/issues/112916) I'm coming from the Team plan, where a project was a folder in the left sidebar… `enhancement` `area:ui`

#### 🔒 Closed Issues
- [#95509](https://github.com/anthropics/claude-code/issues/95509) [FEATURE] clear button for dispatch
- [#112937](https://github.com/anthropics/claude-code/issues/112937) [FEATURE] I recommend that Anthropic provide a link in the Opus 5.5 mode to the Interactive Mode docs page.

### OpenAI Codex (`openai/codex`)

**Stars:** 136,715 · **Open issues:** 28,925 · **Last push:** 2h ago

Today was relatively routine with no new releases; however, several notable merged pull requests were made, including the implementation of a filter for MCP server status tools by connector ID, the localization of MCP guardian elicitation fixtures for remote tests, and a requirement for a resolved filesystem policy prior to probing Bubblewrap. Among the new issues, the most significant is #64423, which addresses a problem where late sub-agent completion is erroneously linked to an ended parent turn, causing a phantom turn to be synthesized and resulting in transcript disarray. Despite these developments, there were no major feature updates or enhancements released on this day.

#### ✅ Merged PRs
- [#64527](https://github.com/openai/codex/pull/64527) Filter MCP server status tools by connector ID
- [#64425](https://github.com/openai/codex/pull/64425) Keep MCP guardian elicitation fixtures local in remote tests
- [#64422](https://github.com/openai/codex/pull/64422) Require a resolved filesystem policy before probing Bubblewrap

#### 🐛 New Issues
- [#64423](https://github.com/openai/codex/issues/64423) Late sub-agent completion is attributed to an ended parent turn: Desktop synthesizes a phantom turn, transcript goes out of order, and "Continuing goal…" blocks sending `bug` `windows-os` `app` `subagent` 💬4
- [#64533](https://github.com/openai/codex/issues/64533) Bug: codex exec --json silently drops SendMessage, FollowupTask, InterruptAgent, and ListAgents collab_tool_call items `bug` `exec` `CLI` `subagent` 💬2
- [#64535](https://github.com/openai/codex/issues/64535) Rebalance Five-Hour and Weekly Usage Limits and Improve Quota Transparency `enhancement` `rate-limits` 💬1
- [#64532](https://github.com/openai/codex/issues/64532) Windows MXC preparation echo fails with ACCESS_DENIED (Win32 5); operation unknown `bug` `windows-os` `sandbox` `CLI` 💬1
- [#64521](https://github.com/openai/codex/issues/64521) **Title: Repeated cybersecurity false positives during Max for Live MIDI sequencer development** `bug` `app` `safety-check` 💬1
- [#64520](https://github.com/openai/codex/issues/64520) Browser Use blocks vk.ru after site is set to Always allow `bug` `app` `browser` 💬1
- [#64539](https://github.com/openai/codex/issues/64539) Bug: spawn_agent v2 exposes parameter task_name but validation error refers to nonexistent parameter agent_name `bug` `CLI` `subagent`
- [#64538](https://github.com/openai/codex/issues/64538) Bug: codex exec --json CollabToolCallItem omits error details when status is failed `bug` `exec` `CLI` `subagent`
- [#64537](https://github.com/openai/codex/issues/64537) Bug: CodexErrorDetails::AgentLimitReached { max_threads } drops max_threads from Display and model-facing collab spawn error `bug` `CLI` `subagent`
- [#64536](https://github.com/openai/codex/issues/64536) [Windows][Networking][MXC] Repeated DNS outage during Codex-only activity; WSL absent and existing Codex connections remain alive `bug` `windows-os` `app` `connectivity`
- [#64534](https://github.com/openai/codex/issues/64534) Codex Work (durable host): ~/.codex/hooks.json command hooks never run, though [mcp_servers] from config.toml are launched on the Local Work executor `bug` `app` `hooks` `remote`
- [#64531](https://github.com/openai/codex/issues/64531) Bug: codex exec --json leaves yielded unified_exec command_execution items permanently in_progress with empty aggregated_output `bug` `exec` `CLI` `tool-calls`
- [#64530](https://github.com/openai/codex/issues/64530) Bug: request_user_input is registered in model tool definitions even when unavailable in Default mode or non-root subagent threads `bug` `exec` `CLI` `tool-calls`
- [#64526](https://github.com/openai/codex/issues/64526) Code Mode repeats MCP namespace instructions in every ALL_TOOLS description `bug` `mcp` `tool-calls` `app`
- [#64529](https://github.com/openai/codex/issues/64529) Codex App: spurious Removed/Added deferred tool namespaces during MCP startup `bug` `mcp` `app` `app-server`
- [#64528](https://github.com/openai/codex/issues/64528) Beyond Reasoning Effort: Declarative Per-Agent Reasoning Intent for Agentic Engineering `enhancement` `subagent` `config`
- [#64525](https://github.com/openai/codex/issues/64525) Bug: PTY exec_command collapses Unix signal termination into bare 128+signal exit code, indistinguishable from voluntary exit 137 `bug` `CLI` `tool-calls`
- [#64524](https://github.com/openai/codex/issues/64524) MCP tools/list pagination times out after 30s despite healthy per-page responses `bug` `mcp` `CLI`
- [#64523](https://github.com/openai/codex/issues/64523) [macOS Remote] Mac mini projects disappeared from sidebar and project picker while chats remain searchable `bug` `app` `remote`

#### 🔒 Closed Issues
- [#25431](https://github.com/openai/codex/issues/25431) Expose settings for spellchecking in app settings (Windows Desktop)
- [#14578](https://github.com/openai/codex/issues/14578) [Bug] Incorrect text rendering and alignment for RTL (Right-to-Left) languages
- [#14742](https://github.com/openai/codex/issues/14742) Automations seem unable to access their memory
- [#64532](https://github.com/openai/codex/issues/64532) Windows MXC preparation echo fails with ACCESS_DENIED (Win32 5); operation unknown

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,482 · **Open issues:** 2,195 · **Last push:** 1d ago

On November 29, 2026, there were no new releases or merged pull requests for GitHub Copilot CLI, indicating a routine maintenance day. However, several new issues were reported, with the most pressing being issue #5611, where the Microsoft Entra sign-in window on OSX is not responding to keyboard input and paste actions. Additionally, issue #5609 highlights a bug where the Windows toast "Open" command launches a blank Windows Terminal window instead of focusing on the Copilot session, which has generated user comments. Other new issues include concerns about resumable agent sessions and missing built-in plugins for headless environments, reflecting ongoing user feedback and suggestions for improvement.

#### 🐛 New Issues
- [#5609](https://github.com/github/copilot-cli/issues/5609) Windows toast “Open” launches a blank Windows Terminal window instead of focusing the Copilot session `triage` 💬1
- [#5613](https://github.com/github/copilot-cli/issues/5613) Built-in computer-use and browser-use plugins missing from native headless sessions `triage`
- [#5612](https://github.com/github/copilot-cli/issues/5612) Agent sessions killed by an interruption should be resumable from their on-disk transcript (explicit revive opt-in) `triage`
- [#5611](https://github.com/github/copilot-cli/issues/5611) On OSX, Microsoft Entra sign-in window ignores keyboard input and paste (v1.0.117) `triage`
- [#5610](https://github.com/github/copilot-cli/issues/5610) Add a way to disable clearing of prompt on pressing esc twice `triage`
- [#5608](https://github.com/github/copilot-cli/issues/5608) Feature Request: Configurable lightweight decision model for assisted approval `triage`

#### 🔒 Closed Issues
- [#1409](https://github.com/github/copilot-cli/issues/1409) add-dir flag converts dashes to underscores in paths causing permission loop for OneDrive directories
- [#4083](https://github.com/github/copilot-cli/issues/4083) Voice mode dowload fails with corporate proxy ENOTFOUND
- [#1255](https://github.com/github/copilot-cli/issues/1255) ACP: support mcp config passed session/new
- [#1997](https://github.com/github/copilot-cli/issues/1997) Every single added MCP tries to auth immediately after configuring in bulk
- [#4475](https://github.com/github/copilot-cli/issues/4475) Clarify startup message "No copilot-instructions.md found" to specify it means the repo-scoped file
- [#3285](https://github.com/github/copilot-cli/issues/3285) /rewind reports nothing to rewind in forked sessions

### OpenCode (`anomalyco/opencode`)

**Stars:** 229,839 · **Open issues:** 4,119 · **Last push:** <1h ago

In a routine maintenance day for OpenCode, there were no new releases but several important updates were merged. Notably, a fix in PR #67051 added support for name frontmatter in markdown agent files, while PR #67026 introduced hibernatable Durable Object WebSockets for improved machine links. Other critical fixes addressed various core functionalities, including better error reporting for offline machines in PR #66867 and enhancements to the read command in PR #66927. A significant issue raised today, #66944, highlighted a memory leak where the heap grows approximately 16 MiB per plugin file reload despite cleanup timeouts.

#### ✅ Merged PRs
- [#67042](https://github.com/anomalyco/opencode/pull/67042) fix(core): say when a long grep line has more matches than its preview shows
- [#67056](https://github.com/anomalyco/opencode/pull/67056) fix(sdk): skip strings line by line in the packed workerd check
- [#67051](https://github.com/anomalyco/opencode/pull/67051) feat(core): support name frontmatter in markdown agent files
- [#66867](https://github.com/anomalyco/opencode/pull/66867) fix(core): say why a refused machine is offline
- [#66927](https://github.com/anomalyco/opencode/pull/66927) fix(core): return whole lines from read
- [#67018](https://github.com/anomalyco/opencode/pull/67018) test(core): rebuild the MCP test suite around real servers, a capability contract and a lifecycle model
- [#67026](https://github.com/anomalyco/opencode/pull/67026) feat(server): support hibernatable Durable Object WebSockets for machine links

#### 🐛 New Issues
- [#66944](https://github.com/anomalyco/opencode/issues/66944) serve: heap grows ~16 MiB per plugin file reload regardless of plugin cleanup timeout `type/bug` `area/plugins` `version/v2` `platform/linux` 💬18
- [#66982](https://github.com/anomalyco/opencode/issues/66982) Problem `triaging` `type/bug` 💬9
- [#66939](https://github.com/anomalyco/opencode/issues/66939) Switching from Plan to Build in an existing session shows build, but the assistant still reports Plan mode `type/bug` `area/core` `version/v2` 💬4
- [#67030](https://github.com/anomalyco/opencode/issues/67030) Bug: OpenCode (Rune)'s `New question UI` has a text input for custom responses but doesn't accept typing `triaging` `type/bug` `area/desktop` `version/v2` 💬4
- [#67002](https://github.com/anomalyco/opencode/issues/67002) ChatGPT sign in 6.2 models are now unavailable with opencode v2.3.0 `pending close` `triaging` `type/bug` `area/providers` 💬4
- [#67044](https://github.com/anomalyco/opencode/issues/67044) mcp: 401 hides the server's diagnostic body and refresh-loops forever on a dead OAuth session `type/bug` `status/repro-simulated` `area/mcp` `version/v2` 💬3
- [#67025](https://github.com/anomalyco/opencode/issues/67025) Terminal in VSCode Switches Sessions Underneath & Tab Nav Fails Clicks `triaging` `type/bug` `area/tui` `version/v2` 💬2
- [#67008](https://github.com/anomalyco/opencode/issues/67008) generate/text returns 404 "Model not found" on cold boot before plugins load `type/bug` `status/repro-simulated` `area/sdk-api` `inference/go` 💬2
- [#67045](https://github.com/anomalyco/opencode/issues/67045) TUI: compact tab rail hover card renders behind the session column `type/bug` `status/repro-simulated` `area/tui` `version/v2` 💬2
- [#67048](https://github.com/anomalyco/opencode/issues/67048) desktop: session export saves without a .json extension `type/bug` `status/repro-plausible` `area/desktop` `version/v2` 💬2
- [#66949](https://github.com/anomalyco/opencode/issues/66949) Goal reviewer misinterprets its own review prompt as a user request to pause `type/bug` `area/plugins` `version/v2` 💬2
- [#67031](https://github.com/anomalyco/opencode/issues/67031) TUI never re-lays out when the process has no controlling terminal (Android/Termux soft keyboard leaves a stale frame) `reproduced` `type/bug` `area/tui` `version/v2` 💬2
- [#66997](https://github.com/anomalyco/opencode/issues/66997) core: idle pooled provider connections cause start-of-turn ECONNRESET on Cloudflare-fronted endpoints `type/bug` `area/network` `inference/go` `inference/free-tier` 💬2
- [#67009](https://github.com/anomalyco/opencode/issues/67009) acp: usage_update is not sent when a turn fails 💬2
- [#66987](https://github.com/anomalyco/opencode/issues/66987) opencode-go/deepseek-v4.1-flash: inter-request admission wait went from ~4s to ~64s starting Nov 26 (UTC), TTFT unchanged, no 429s `triaging` `type/bug` `area/network` `inference/go` 💬2
- [#67059](https://github.com/anomalyco/opencode/issues/67059) web: IndexedDB InvalidStateError forces page reload - 'The database connection is closing' `type/bug` `area/web` `version/v2` `platform/linux` 💬1
- [#67057](https://github.com/anomalyco/opencode/issues/67057) project: empty git repo with no origin still resolves to "global" project id (2.4.2, ref #39773) `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#67055](https://github.com/anomalyco/opencode/issues/67055) v2: shell: completed subagent/session leaves background shell job and opencode-pty child process running `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#67054](https://github.com/anomalyco/opencode/issues/67054) ios: content clipped — Server Details overflows sideways, Media sheet cuts the first row `type/bug` `version/v2` `platform/windows` `area/mobile` 💬1
- [#67049](https://github.com/anomalyco/opencode/issues/67049) v2: plan/explore still change files; project config, broken plugins, bad agent settings and session.move drop restrictions `type/bug` `status/repro-simulated` `area/core` `version/v2` 💬1
- [#67050](https://github.com/anomalyco/opencode/issues/67050) read/edit rules and managed file policies are skipped by the shell, MCP/plugin tools and --file `type/feature` `area/core` `version/v2` 💬1
- [#67046](https://github.com/anomalyco/opencode/issues/67046) xcode: mcpbridge requires unavailable device-interaction skill `type/feature` `area/mcp` `version/v2` `platform/macos` 💬1
- [#67043](https://github.com/anomalyco/opencode/issues/67043) SQLite WAL checkpoints run on the server event-loop thread; moving them to a Worker removes multi-second fsync stalls `type/feature` `area/sessions-storage` `version/v2` `platform/linux` 💬1
- [#67040](https://github.com/anomalyco/opencode/issues/67040) Plan mode moves its system-update message after turn 1, which breaks prompt caching `type/bug` `area/core` `version/v2` `platform/macos` 💬1
- [#67032](https://github.com/anomalyco/opencode/issues/67032) [FEATURE]: [V2] Deterministic acceptance checks for native /goal completion `type/feature` `area/core` `version/v2` 💬1
- [#67029](https://github.com/anomalyco/opencode/issues/67029) worktree: Windows removal leaves locked directories behind `type/bug` `area/core` `version/v2` `platform/windows` 💬1
- [#67028](https://github.com/anomalyco/opencode/issues/67028) desktop browser: type and press fail with "Browser page lost keyboard focus" inside cross-origin iframes `triaging` `type/bug` `area/desktop` `version/v2` 💬1

#### 🔒 Closed Issues
- [#66982](https://github.com/anomalyco/opencode/issues/66982) Problem
- [#66891](https://github.com/anomalyco/opencode/issues/66891) new session no model selection
- [#66939](https://github.com/anomalyco/opencode/issues/66939) Switching from Plan to Build in an existing session shows build, but the assistant still reports Plan mode
- [#67002](https://github.com/anomalyco/opencode/issues/67002) ChatGPT sign in 6.2 models are now unavailable with opencode v2.3.0
- [#67025](https://github.com/anomalyco/opencode/issues/67025) Terminal in VSCode Switches Sessions Underneath & Tab Nav Fails Clicks
- [#66997](https://github.com/anomalyco/opencode/issues/66997) core: idle pooled provider connections cause start-of-turn ECONNRESET on Cloudflare-fronted endpoints
- [#66987](https://github.com/anomalyco/opencode/issues/66987) opencode-go/deepseek-v4.1-flash: inter-request admission wait went from ~4s to ~64s starting Nov 26 (UTC), TTFT unchanged, no 429s
- [#67059](https://github.com/anomalyco/opencode/issues/67059) web: IndexedDB InvalidStateError forces page reload - 'The database connection is closing'
- [#67057](https://github.com/anomalyco/opencode/issues/67057) project: empty git repo with no origin still resolves to "global" project id (2.4.2, ref #39773)
- [#67055](https://github.com/anomalyco/opencode/issues/67055) v2: shell: completed subagent/session leaves background shell job and opencode-pty child process running
- [#67040](https://github.com/anomalyco/opencode/issues/67040) Plan mode moves its system-update message after turn 1, which breaks prompt caching
- [#67029](https://github.com/anomalyco/opencode/issues/67029) worktree: Windows removal leaves locked directories behind

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,020 · **Open issues:** 2,595 · **Last push:** <1h ago

On November 29, 2026, Qwen Code released several updates, including v0.29.0, which introduces a recovery feature for the Hosted Harness that resumes interrupted Turns after Broker failover, along with archiving for Web Shell conversations. The v0.29.0-preview.0 release also adds changes like a two-member Hosted Harness pool and fixes for Action parking issues during Harness replacements. In terms of merged pull requests, #18010 improved the managed-agent testing by executing the loop classifier decision instead of scanning it. Notably, new issues such as #18631, which addresses stalled turns and lost Harness attachments in the External Workspace, have arisen, indicating ongoing challenges within the system.

#### 🚀 New Releases
- [v0.29.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0) Release v0.29.0
- [v0.29.0-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0-preview.0) Release v0.29.0-preview.0
- [v0.29.0-nightly.20261128.c66e3b5a](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.0-nightly.20261128.c66e3b5a) Release v0.29.0-nightly.20261128.c66e3b5a
- [sdk-typescript-v0.1.40](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.40) SDK TypeScript Release v0.1.40
- [desktop-v0.29.0](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.29.0) Qwen Code Desktop v0.29.0

#### ✅ Merged PRs
- [#18010](https://github.com/QwenLM/qwen-code/pull/18010) test(managed-agent): execute the loop classifier decision instead of scanning it

#### 🐛 New Issues
- [#18631](https://github.com/QwenLM/qwen-code/issues/18631) External Workspace first file turns stall and lose the original Harness attachment `priority/P1` `type/bug` `scope/session-management` `scope/logging` 💬6
- [#18606](https://github.com/QwenLM/qwen-code/issues/18606) External Workspace deletion cannot settle an unfinished first provisioning `priority/P1` `type/bug` `need-discussion` `managed-agent-server` 💬4
- [#18629](https://github.com/QwenLM/qwen-code/issues/18629) Gemini 2.5 Pro and Flash are capped at 8K output tokens instead of 64K `priority/P2` `type/bug` `category/core` `scope/core` 💬3
- [#18627](https://github.com/QwenLM/qwen-code/issues/18627) Kimi Code's bare K3 model names get a 32K output limit instead of 128K `priority/P2` `type/bug` `scope/content-generation` `scope/token-management` 💬3
- [#18625](https://github.com/QwenLM/qwen-code/issues/18625) Managed schedule listing returns another Workspace's schedules for multibyte identities `priority/P1` `type/bug` `area: managed` 💬3
- [#18618](https://github.com/QwenLM/qwen-code/issues/18618) Follow-ups from PR #18592: work-pull candidate head-of-line blocking, poller stall, and pool-less enablement `priority/P2` `category/integration` `feature/need-help` `type/enhancement` 💬3
- [#18621](https://github.com/QwenLM/qwen-code/issues/18621) Deny rules, approvals and PreToolUse hooks can be got around in nine ways `priority/P1` `type/bug` `category/security` `scope/mcp` 💬3
- [#18603](https://github.com/QwenLM/qwen-code/issues/18603) ci(ecs-runner): hz7–hz11 lack the qwen-docker-cleanup host service — failed runs leak containers until the root disk fills `priority/P1` `type/bug` `scope/ci-cd` 💬3
- [#18601](https://github.com/QwenLM/qwen-code/issues/18601) [Arch Linux packaging] extra/qwen-code 0.25.0 pins nodejs-lts-krypton (Node 24) and conflicts with nodejs 26 — is Node 26 supported? (engines says >=22) `priority/P3` `type/support` `category/platform` `scope/linux` 💬3
- [#18600](https://github.com/QwenLM/qwen-code/issues/18600) Warm an existing external Workspace before its first Harness Session `category/core` `scope/session-management` `type/enhancement` `status/ready-for-human` 💬3
- [#18634](https://github.com/QwenLM/qwen-code/issues/18634) [Question] Approver + notification `type/question` `category/configuration` `scope/interactive` 💬2
- [#18622](https://github.com/QwenLM/qwen-code/issues/18622) MCP progress notifications render raw float values (e.g. 5.000000000000001) instead of a human-readable indicator `priority/P3` `type/bug` `category/ui` `scope/rendering` 💬2
- [#18620](https://github.com/QwenLM/qwen-code/issues/18620) MCP and skill filters set in settings do not hold in `qwen serve` and ACP sessions `priority/P2` `type/bug` `category/security` `scope/mcp` 💬2
- [#18611](https://github.com/QwenLM/qwen-code/issues/18611) Feedback for “Qwen Code overview” `type/question` `category/authentication` 💬2
- [#18595](https://github.com/QwenLM/qwen-code/issues/18595) Vim mode swallows Ctrl+X — external editor unreachable when general.vimMode is enabled `priority/P2` `type/bug` `category/core` `scope/interactive` 💬2
- [#18583](https://github.com/QwenLM/qwen-code/issues/18583) Integration testing guide lists outdated E2E workflow triggers and sandbox matrix `priority/P3` `type/documentation` `category/development` `scope/documentation` 💬2
- [#18585](https://github.com/QwenLM/qwen-code/issues/18585) Docs preview instructions omit when to rerun npm run link `priority/P3` `type/documentation` `scope/documentation` 💬2
- [#18590](https://github.com/QwenLM/qwen-code/issues/18590) Main CI failed: E2E Tests — interactive/mods-band-claude-332.test.ts > A Claude Code 2.1.332 Mod in the ink terminal `status/needs-triage` `type/bug` 💬1
- [#18587](https://github.com/QwenLM/qwen-code/issues/18587) Main CI failed: E2E Tests — cli/qwen-serve-liveness-grace.test.ts [ cli/qwen-serve-liveness-grace.test.ts ] (+13 more) `status/needs-triage` `type/bug` 💬1
- [#18588](https://github.com/QwenLM/qwen-code/issues/18588) Release Failed for v0.29.0-preview.0 on 2026-11-28 `type/bug` 💬1

#### 🔒 Closed Issues
- [#18342](https://github.com/QwenLM/qwen-code/issues/18342) Main CI failed: E2E Tests — no test identified (latest: 2026-11-28)
- [#18252](https://github.com/QwenLM/qwen-code/issues/18252) Main CI failed: E2E Tests — cli/cron-tools.test.ts > … > should have cron tools registered by default (+73 more)
- [#18288](https://github.com/QwenLM/qwen-code/issues/18288) Main CI failed: Managed Agent gate — no test identified (latest: 2026-11-28)
- [#18508](https://github.com/QwenLM/qwen-code/issues/18508) fix(web-shell): opening Artifacts should show the list, not a restored artifact preview tab
- [#18471](https://github.com/QwenLM/qwen-code/issues/18471) SDK Release Failed for v0.1.37 on 2026-11-26
- [#18600](https://github.com/QwenLM/qwen-code/issues/18600) Warm an existing external Workspace before its first Harness Session
- [#18524](https://github.com/QwenLM/qwen-code/issues/18524) Developer guide still uses npm install for repository-root setup and manual publishing
- [#18536](https://github.com/QwenLM/qwen-code/issues/18536) deflake: packages/core/src/omni/policy/tools/extract-keyframes.test.ts › OmniExtractKeyframesTool › bucketed extraction (known duration, maxFrames > 1) › threads policyTools.<tool>.runtime.timeoutMs into runFfmpeg
- [#18553](https://github.com/QwenLM/qwen-code/issues/18553) fix(web-shell): surface branch sourceWarnings even when the follow-up switch fails or aborts
- [#18567](https://github.com/QwenLM/qwen-code/issues/18567) Main CI failed: tui-parity — installed/npm-distribution.test.ts > global-ignore-scripts no-relaunch-fallback uses actual installed entry a…
- [#18485](https://github.com/QwenLM/qwen-code/issues/18485) SDK Release Failed for v0.1.38 on 2026-11-27
- [#18451](https://github.com/QwenLM/qwen-code/issues/18451) Release Failed for v0.28.7 on 2026-11-26
- [#18590](https://github.com/QwenLM/qwen-code/issues/18590) Main CI failed: E2E Tests — interactive/mods-band-claude-332.test.ts > A Claude Code 2.1.332 Mod in the ink terminal
- [#18564](https://github.com/QwenLM/qwen-code/issues/18564) Release Failed for v0.29.0 on 2026-11-27
- [#18587](https://github.com/QwenLM/qwen-code/issues/18587) Main CI failed: E2E Tests — cli/qwen-serve-liveness-grace.test.ts [ cli/qwen-serve-liveness-grace.test.ts ] (+13 more)
- [#18588](https://github.com/QwenLM/qwen-code/issues/18588) Release Failed for v0.29.0-preview.0 on 2026-11-28

### Claude Code Skills (`anthropics/skills`)

Top open skill PRs by community engagement:
- [#1742](https://github.com/anthropics/skills/pull/1742) fix(mcp-builder): support mcp>=2 streamable_http_client import and custom headers
- [#1298](https://github.com/anthropics/skills/pull/1298) fix(skill-creator): isolate trigger evals and handle Windows and runtime failures
- [#1245](https://github.com/anthropics/skills/pull/1245) Add notion-spec-to-implementation and quantitative-resume-auditor skills
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: avoid shell=True in with_server.py
- [#1792](https://github.com/anthropics/skills/pull/1792) fix(docx): report LibreOffice timeout as an error and verify the output

_Quiet today: Gemini CLI_

---

## 🦞 OpenClaw Ecosystem

### OpenClaw (`openclaw/openclaw`)

**Stars:** 395,410 · **Open issues:** 9,497 · **Last push:** <1h ago

Today, OpenClaw released version 2026.11.11, which includes significant updates such as enhancements to memory sampling during concurrent commands and various fixes that ensure application stability and seamless user experiences, particularly in session handling and report generation. Key merged pull requests addressed issues like the improvement of CPU and memory usage for large tool catalogs, fixes to avoid silent report issues, and ensuring proper functionality when interacting with the Gateway under various conditions. Notably, the new issue #207576 was opened, highlighting a potential discrepancy where the Memory Wiki tab indicates dashboards are rebuilding despite reports claiming the vault is healthy, indicating a potential area for urgent investigation.

#### 🚀 New Releases
- [v2026.11.11](https://github.com/openclaw/openclaw/releases/tag/v2026.11.11) openclaw 2026.11.11

#### ✅ Merged PRs
- [#207927](https://github.com/openclaw/openclaw/pull/207927) improve(exec): reduce memory sampler churn during concurrent commands
- [#207923](https://github.com/openclaw/openclaw/pull/207923) fix: keep Connected apps tests passing after translation updates
- [#207035](https://github.com/openclaw/openclaw/pull/207035) fix(acp): deliver bound channel replies to the pending question
- [#207044](https://github.com/openclaw/openclaw/pull/207044) fix(cron): keep required reports from going silent when nothing changes
- [#207891](https://github.com/openclaw/openclaw/pull/207891) test(sessions): assert participant queue rollback state
- [#207916](https://github.com/openclaw/openclaw/pull/207916) fix: keep transcript recall from rebuilding archived session rows
- [#207733](https://github.com/openclaw/openclaw/pull/207733) test(agents): verify complete bracketed paste payload
- [#207920](https://github.com/openclaw/openclaw/pull/207920) test: stop timing out the cron recovery settlement test on slow runners
- [#207883](https://github.com/openclaw/openclaw/pull/207883) fix: show when worktree cleanup stopped or will retry
- [#207885](https://github.com/openclaw/openclaw/pull/207885) fix: show approval destinations only when the forwarding mode uses them
- [#207884](https://github.com/openclaw/openclaw/pull/207884) fix: keep inherited tools when changing agent settings
- [#207881](https://github.com/openclaw/openclaw/pull/207881) feat: let Knowledge add someone's email or other alias to a page without rewriting it
- [#207713](https://github.com/openclaw/openclaw/pull/207713) fix: stop reporting a child worker as finished when the Gateway loses contact
- [#207847](https://github.com/openclaw/openclaw/pull/207847) fix: keep the Activity visibility test stable at midnight
- [#207900](https://github.com/openclaw/openclaw/pull/207900) improve: reduce CPU and memory for large tool catalogs
- [#207887](https://github.com/openclaw/openclaw/pull/207887) fix: show the Gateway command default beside host rules in Devices
- [#207888](https://github.com/openclaw/openclaw/pull/207888) fix: verify chat Stop recovery after dashboard pairing
- [#207859](https://github.com/openclaw/openclaw/pull/207859) fix: check Activity’s midnight refresh correctly across daylight-saving changes
- [#207861](https://github.com/openclaw/openclaw/pull/207861) test(ui): use one persisted message ID in queued-image handoff
- [#207716](https://github.com/openclaw/openclaw/pull/207716) test(agents): release configured MCP fixture resources
- [#207898](https://github.com/openclaw/openclaw/pull/207898) chore: stop the Workboard resident-owner CLI test from failing on main
- [#207858](https://github.com/openclaw/openclaw/pull/207858) fix(workboard): clear CI failures in the session filter editor
- [#207889](https://github.com/openclaw/openclaw/pull/207889) improve: reduce allocation in long OpenAI Responses streams
- [#207688](https://github.com/openclaw/openclaw/pull/207688) test(agents): isolate endpoint-based overflow classification
- [#207890](https://github.com/openclaw/openclaw/pull/207890) chore(doctor): record why the root defaultModel migration stays
- [#207781](https://github.com/openclaw/openclaw/pull/207781) feat(workboard): choose which sessions appear on a board
- [#157141](https://github.com/openclaw/openclaw/pull/157141) refactor(infra): simplify audit recovery write progress
- [#207671](https://github.com/openclaw/openclaw/pull/207671) test(infra): exercise group identity in session roundtrip
- [#207879](https://github.com/openclaw/openclaw/pull/207879) fix: show restart blockers in service logs
- [#207672](https://github.com/openclaw/openclaw/pull/207672) test(infra): exercise live owner expiry policy
- [#207698](https://github.com/openclaw/openclaw/pull/207698) test(auth): assert SecretRef plaintext is absent from storage
- [#207266](https://github.com/openclaw/openclaw/pull/207266) feat: let Knowledge learn from your Gmail through Composio
- [#207862](https://github.com/openclaw/openclaw/pull/207862) test: stop the history-worker overload test from failing CI on slow runners
- [#207865](https://github.com/openclaw/openclaw/pull/207865) chore(doctor): hold expired doctor migrations as removal-pending
- [#201280](https://github.com/openclaw/openclaw/pull/201280) fix: show ended one-time automations in History
- [#207504](https://github.com/openclaw/openclaw/pull/207504) chore(release): update appcast for 2026.11.11
- [#207756](https://github.com/openclaw/openclaw/pull/207756) fix: let updates back up deeply nested databases
- [#207684](https://github.com/openclaw/openclaw/pull/207684) fix(telegram): stop resending earlier messages to the model on every turn in DM topics
- [#207819](https://github.com/openclaw/openclaw/pull/207819) fix: acknowledge updates when the Gateway first becomes ready
- [#207837](https://github.com/openclaw/openclaw/pull/207837) chore: stop the cron recovery test from failing CI on slow runners
- [#207800](https://github.com/openclaw/openclaw/pull/207800) fix: queue follow-ups when session creation reuses an active chat
- [#191874](https://github.com/openclaw/openclaw/pull/191874) feat(clawrouter): consume qualified native memory embeddings
- [#207776](https://github.com/openclaw/openclaw/pull/207776) fix: save the account for main-session prompts and converted reminders
- [#202209](https://github.com/openclaw/openclaw/pull/202209) fix(voice): answer phone, meeting and FaceTime consults on Claude CLI agents
- [#207663](https://github.com/openclaw/openclaw/pull/207663) test(infra): measure worker Buffer storage directly
- [#207744](https://github.com/openclaw/openclaw/pull/207744) feat(workboard): hide sessions and filter subagents per board
- [#207796](https://github.com/openclaw/openclaw/pull/207796) chore(i18n): refresh native locales
- [#207705](https://github.com/openclaw/openclaw/pull/207705) fix: name safe recovery when agent schema markers disagree
- [#203750](https://github.com/openclaw/openclaw/pull/203750) improve(ui): show only setup warnings on skill pages
- [#207340](https://github.com/openclaw/openclaw/pull/207340) fix(gateway): keep Linux legacy lock recovery explicit
- [#207706](https://github.com/openclaw/openclaw/pull/207706) fix: deliver a saved child answer after a Gateway crash
- [#207305](https://github.com/openclaw/openclaw/pull/207305) fix(ui): fold background command wakes into chat activity
- [#207782](https://github.com/openclaw/openclaw/pull/207782) fix: restore the Feishu proxy transport tests
- [#207774](https://github.com/openclaw/openclaw/pull/207774) fix(gateway): activity recap fails after a plugin reload with "Plugin inventory has retired"
- [#207769](https://github.com/openclaw/openclaw/pull/207769) fix: stop the one-shot cron test from failing on a refused command exit
- [#207760](https://github.com/openclaw/openclaw/pull/207760) fix(ci): retry native checkout fetches on curl 56
- [#207768](https://github.com/openclaw/openclaw/pull/207768) fix(clawrouter): classify a catalog miss as model_not_found
- [#207740](https://github.com/openclaw/openclaw/pull/207740) fix: use round bubbles for conversation activity
- [#207743](https://github.com/openclaw/openclaw/pull/207743) fix(ios): open the saved chat reliably in gallery tests
- [#207758](https://github.com/openclaw/openclaw/pull/207758) fix: exercise the grouped Tencent sign-in in model provider E2E tests
- [#207275](https://github.com/openclaw/openclaw/pull/207275) fix: keep saved system-event automations running after an upgrade
- [#207750](https://github.com/openclaw/openclaw/pull/207750) fix: let the dashboard save automations immediately after pairing
- [#207650](https://github.com/openclaw/openclaw/pull/207650) fix: retry Telegram replies when the connection resets before sending
- [#207754](https://github.com/openclaw/openclaw/pull/207754) fix: hide attached context in the Home dock
- [#207637](https://github.com/openclaw/openclaw/pull/207637) refactor(infra): retire unused private event deferral options
- [#207759](https://github.com/openclaw/openclaw/pull/207759) test(update): assert closed-tick advice with retained post-completion steps
- [#207746](https://github.com/openclaw/openclaw/pull/207746) fix(clawrouter): use native reasoning for Gemini
- [#207589](https://github.com/openclaw/openclaw/pull/207589) test(update): move startup diagnostics to the live CLI
- [#207730](https://github.com/openclaw/openclaw/pull/207730) fix: match Workboard chat and sidebar icons
- [#207745](https://github.com/openclaw/openclaw/pull/207745) improve: reduce Gateway overhead for large worker model requests
- [#207633](https://github.com/openclaw/openclaw/pull/207633) test(infra): exercise PATH fallback and presence assertions
- [#207575](https://github.com/openclaw/openclaw/pull/207575) test(cli): move discovery budget coverage to live update caller
- [#207488](https://github.com/openclaw/openclaw/pull/207488) fix: keep your place when expanding long messages on iOS
- [#207641](https://github.com/openclaw/openclaw/pull/207641) fix(ios): keep search results in place and archived matches last
- [#207625](https://github.com/openclaw/openclaw/pull/207625) test(infra): exercise proxy constructor failure
- [#207480](https://github.com/openclaw/openclaw/pull/207480) feat(ios): show provider account details and supported actions
- [#207479](https://github.com/openclaw/openclaw/pull/207479) fix(ios): keep pinned chats from jumping in the sidebar at startup
- [#207662](https://github.com/openclaw/openclaw/pull/207662) improve(ui): show OAuth providers first in the Models catalog
- [#207622](https://github.com/openclaw/openclaw/pull/207622) test(infra): report unsupported trust-plan rows as skipped
- [#207621](https://github.com/openclaw/openclaw/pull/207621) test(infra): isolate failed heartbeat completion
- [#207626](https://github.com/openclaw/openclaw/pull/207626) fix(ios): keep sidebar sessions in place during background updates
- [#199167](https://github.com/openclaw/openclaw/pull/199167) improve(ui): remove suggested-task cards from Control UI
- [#207620](https://github.com/openclaw/openclaw/pull/207620) test(infra): expose inherited-key filtering regressions
- [#207607](https://github.com/openclaw/openclaw/pull/207607) test(exec): isolate original and resolved inline eval inputs
- [#207722](https://github.com/openclaw/openclaw/pull/207722) fix: keep saved notification agent choices on screen
- [#207611](https://github.com/openclaw/openclaw/pull/207611) test(exec): report unsupported Windows cases as skipped
- [#207540](https://github.com/openclaw/openclaw/pull/207540) test(agents): distinguish Bedrock policy selection from key collisions
- [#207604](https://github.com/openclaw/openclaw/pull/207604) test(infra): remove unused approval fixture options
- [#207654](https://github.com/openclaw/openclaw/pull/207654) fix: show the terminal an agent opens instead of an empty-looking session list
- [#207605](https://github.com/openclaw/openclaw/pull/207605) test(infra): isolate traceparent size rejection
- [#207707](https://github.com/openclaw/openclaw/pull/207707) fix: report durable command exits while other chats run commands
- [#207711](https://github.com/openclaw/openclaw/pull/207711) fix: tell the agent when SearXNG can't apply date or country filters
- [#207599](https://github.com/openclaw/openclaw/pull/207599) test(infra): remove unused private fixture defaults
- [#207600](https://github.com/openclaw/openclaw/pull/207600) test(infra): isolate persisted approval metadata rejection
- [#207712](https://github.com/openclaw/openclaw/pull/207712) fix(searxng): keep publishedDate as published in web_search results
- [#207581](https://github.com/openclaw/openclaw/pull/207581) test(update): move package ownership coverage to preparation
- [#207584](https://github.com/openclaw/openclaw/pull/207584) test(backup): consolidate empty gzip coverage
- [#207571](https://github.com/openclaw/openclaw/pull/207571) test(agents): remove unused fixture setup and return
- [#207703](https://github.com/openclaw/openclaw/pull/207703) test(update): queue the drifted file hash before the walk flushes
- [#207677](https://github.com/openclaw/openclaw/pull/207677) fix(oc-path): reject +key insertion that collides with a quoted frontmatter key
- [#207627](https://github.com/openclaw/openclaw/pull/207627) test(ui): await the locked Chat model picker import
- [#207623](https://github.com/openclaw/openclaw/pull/207623) test(ui): await the lazy Chat error notice
- [#207615](https://github.com/openclaw/openclaw/pull/207615) test(gateway): start the auth-removal Gateway under process custody like production
- [#207640](https://github.com/openclaw/openclaw/pull/207640) fix: give safe update ownership guidance and restore legacy result delivery
- [#207691](https://github.com/openclaw/openclaw/pull/207691) fix(ci): keep Android unread-row test data through roster refreshes
- [#207447](https://github.com/openclaw/openclaw/pull/207447) fix: keep off-page pins named and show the children that involve you
- [#207676](https://github.com/openclaw/openclaw/pull/207676) improve(ui): combine providers sharing a groupId in the Models catalog
- [#207573](https://github.com/openclaw/openclaw/pull/207573) test(cli): isolate private QA source admission
- [#207530](https://github.com/openclaw/openclaw/pull/207530) test(agents): consolidate delivered-reply yield coverage
- [#197676](https://github.com/openclaw/openclaw/pull/197676) feat(ui): clarify New Session project discovery and management
- [#207556](https://github.com/openclaw/openclaw/pull/207556) test(gateway): remove retired update error tests
- [#207564](https://github.com/openclaw/openclaw/pull/207564) test(agents): isolate explicit silence preference
- [#207471](https://github.com/openclaw/openclaw/pull/207471) fix(ios): show two bolts for Ultrafast in chat
- [#207598](https://github.com/openclaw/openclaw/pull/207598) fix: let pasted images attach in the terminal composer
- [#207595](https://github.com/openclaw/openclaw/pull/207595) test(codex): pin agents.enabled false after sessions_spawn became the only subagent surface
- [#207474](https://github.com/openclaw/openclaw/pull/207474) fix(ios): align unread dots and running indicators in the sidebar
- [#207669](https://github.com/openclaw/openclaw/pull/207669) fix(ci): reuse prepared modules in the Gateway watchdog test
- [#207664](https://github.com/openclaw/openclaw/pull/207664) fix(ui): make browser checks reliable for legacy comments and returning to latest
- [#207467](https://github.com/openclaw/openclaw/pull/207467) fix: restore the glass circle around the iOS chat menu
- [#196833](https://github.com/openclaw/openclaw/pull/196833) fix: agents cannot identify guests’ verified GitHub profiles
- [#207648](https://github.com/openclaw/openclaw/pull/207648) fix: restore Doctor’s archive interruption test coverage
- [#207433](https://github.com/openclaw/openclaw/pull/207433) fix: open chat actions on the first tap in mobile WebKit
- [#207545](https://github.com/openclaw/openclaw/pull/207545) test(gateway): move update admission tests to the current handler
- [#207634](https://github.com/openclaw/openclaw/pull/207634) fix: keep plugin handover tests working after repeated tool calls
- [#207656](https://github.com/openclaw/openclaw/pull/207656) fix(ci): check the current iOS Settings navigation in the screenshot guard
- [#207557](https://github.com/openclaw/openclaw/pull/207557) fix(agents): run sessions_spawn children in one-shot agent --local
- [#207587](https://github.com/openclaw/openclaw/pull/207587) fix(agent-core): keep repetition-guard work linear on streamed reasoning
- [#207534](https://github.com/openclaw/openclaw/pull/207534) fix: show provider refusals after tool work
- [#207629](https://github.com/openclaw/openclaw/pull/207629) fix(ios): restore the toast action typography token
- [#207372](https://github.com/openclaw/openclaw/pull/207372) refactor(ui): parse each Settings search once
- [#207636](https://github.com/openclaw/openclaw/pull/207636) fix(ci): remove the unused model setup test fixture
- [#207631](https://github.com/openclaw/openclaw/pull/207631) fix(ui): keep your place when scrolling older chat history
- [#201417](https://github.com/openclaw/openclaw/pull/201417) refactor(ui): remove dead navigation, Ask OpenClaw, Dashboards and Meetings text
- [#207632](https://github.com/openclaw/openclaw/pull/207632) test(projects): keep the refresh timeout case off a 60 ms budget for real Git
- [#207578](https://github.com/openclaw/openclaw/pull/207578) fix(codex): stop detached children during forced Linux shutdown
- [#207585](https://github.com/openclaw/openclaw/pull/207585) refactor(update): remove native post-activation Doctor subprocess
- [#207535](https://github.com/openclaw/openclaw/pull/207535) fix: keep an update's Doctor pass from locking itself out of the state database
- [#207579](https://github.com/openclaw/openclaw/pull/207579) test(ui): measure the identity menu after the resize settles
- [#207533](https://github.com/openclaw/openclaw/pull/207533) test(agents): isolate non-vision image rejection
- [#207591](https://github.com/openclaw/openclaw/pull/207591) improve(ui): unify first-run model setup onto the Models page
- [#171889](https://github.com/openclaw/openclaw/pull/171889) fix(models): make sign-in menus searchable with consistent provider ordering
- [#207613](https://github.com/openclaw/openclaw/pull/207613) test(ui): wait for provider config after reload in remove-offline e2e
- [#207371](https://github.com/openclaw/openclaw/pull/207371) refactor(ui): resolve agent redirect paths only when needed
- [#207524](https://github.com/openclaw/openclaw/pull/207524) test(agents): await stale auth refresh before checking rotation
- [#207367](https://github.com/openclaw/openclaw/pull/207367) refactor: prepare automation form suggestions in one place
- [#207523](https://github.com/openclaw/openclaw/pull/207523) test(gateway): verify the cron bind parameter rejection
- [#205753](https://github.com/openclaw/openclaw/pull/205753) docs: add 2026.11.11 patch release notes
- [#207606](https://github.com/openclaw/openclaw/pull/207606) test: retire the database process role between test files
- [#186141](https://github.com/openclaw/openclaw/pull/186141) fix(qa): isolate legacy node recovery from finalization load
- [#207511](https://github.com/openclaw/openclaw/pull/207511) test(agents): remove unused private fixture branches
- [#207519](https://github.com/openclaw/openclaw/pull/207519) test(agents): consolidate output-limit recovery cases

#### 🐛 New Issues
- [#207576](https://github.com/openclaw/openclaw/issues/207576) [Bug]: Memory Wiki tab says dashboards are rebuilding while wiki doctor reports the vault healthy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬7
- [#207486](https://github.com/openclaw/openclaw/issues/207486) Isolated scheduled agentTurn reports status ok despite requested exec capability being denied (2026.11.6, Windows) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬6
- [#207850](https://github.com/openclaw/openclaw/issues/207850) iMessage: each inbound DM is dispatched twice; first run is fenced and sends 'conversation changed while OpenClaw was working' to the user (2026.11.10) `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬5
- [#207555](https://github.com/openclaw/openclaw/issues/207555) [Bug]: Released 2026.11.10 rejects Telegram replies after auto-compaction at a 32K Ollama context `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬3
- [#207546](https://github.com/openclaw/openclaw/issues/207546) [Bug]: gateway send RPC reports "No delivery result" (UNAVAILABLE) when a message_sending hook suppresses the batch `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#207443](https://github.com/openclaw/openclaw/issues/207443) [Bug]: memory-core dreaming deep phase can never promote — memoryFileMaxChars (10000) contradicts the 50000-byte MEMORY.md write budget and cannot be raised by configuration `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#207397](https://github.com/openclaw/openclaw/issues/207397) [Bug]: Control UI bare-filename chat links fail to open in large workspaces (truncated search abort + depth-first starvation) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#207752](https://github.com/openclaw/openclaw/issues/207752) [Bug]: gateway suspend stays busy for up to an hour while background worktree cleanup paces itself under host IO pressure `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#207682](https://github.com/openclaw/openclaw/issues/207682) [Bug]: SearXNG web_search results drop publishedDate (no `published` field), unlike other providers `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#207569](https://github.com/openclaw/openclaw/issues/207569) [Docs]: update-troubleshooting.md lacks stop/restart safety guidance (pgrep reliability, drain window, inode overwrite) `P3` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬2
- [#207594](https://github.com/openclaw/openclaw/issues/207594) Gateway update silently rewrites skills.limits.maxSkillsPromptChars to 16000 `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:data-loss` 💬2
- [#207332](https://github.com/openclaw/openclaw/issues/207332) `devices list` hides a paired Companion device and `approve --latest` misses its pending pairing request `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#207237](https://github.com/openclaw/openclaw/issues/207237) [Bug]: google-antigravity-cli replies dropped when runtime prompt steers model to session_status (outside CLI tool cap); related picker/runtime issues `P2` `impact:message-loss` 💬2
- [#207930](https://github.com/openclaw/openclaw/issues/207930) 2026.12.1 release line lacks the startup fixes #207500 and #207502; main's version is behind published releases `P1` `clawsweeper:source-repro` `impact:crash-loop` `issue-rating: 🦞 diamond lobster` 💬1
- [#207933](https://github.com/openclaw/openclaw/issues/207933) Issue on docs-retained-ownership-meaning?_affected-party-requests-demands-true-standing-must-be-absolute(no contact) 💬1
- [#207925](https://github.com/openclaw/openclaw/issues/207925) Claude CLI runs report sdk-cli, and scheduled runs can't be labelled by config `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#207919](https://github.com/openclaw/openclaw/issues/207919) [Bug]: 2026.11.10 sandbox exec fails on every command when the workspace .openclaw dir is not writable by the sandbox user (TMPDIR mkdir prelude) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207922](https://github.com/openclaw/openclaw/issues/207922) Retire the bundled GBrain adapter `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#207914](https://github.com/openclaw/openclaw/issues/207914) [Bug]: macOS coverage scratch never expires under /var `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207907](https://github.com/openclaw/openclaw/issues/207907) Claude CLI turns answered with the message tool count as 0 tokens in session usage `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207856](https://github.com/openclaw/openclaw/issues/207856) Activity controller tests fail at midnight across New York daylight-saving changes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207902](https://github.com/openclaw/openclaw/issues/207902) feat(mobile): group sessions by project in native iOS/Android session lists `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207906](https://github.com/openclaw/openclaw/issues/207906) [Bug]: A guard plugin that cannot load is skipped with only a warning, and a read-only session can hand work to a peer agent with `sessions_send` `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#207903](https://github.com/openclaw/openclaw/issues/207903) [Bug]: Workboard Sessions board errors hide recovery `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207904](https://github.com/openclaw/openclaw/issues/207904) [Bug]: Five restrictions bind only the tool they name; exec, MCP and plugin tools get around them `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#207895](https://github.com/openclaw/openclaw/issues/207895) [Bug]: Model fallback never runs after a Code Mode program when the primary is overloaded (exec({code}) is replay-unsafe) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207899](https://github.com/openclaw/openclaw/issues/207899) [Feature]: Keep Android microphone input active until Send or Stop `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207878](https://github.com/openclaw/openclaw/issues/207878) [Bug]: macOS managed Gateway update refuses the serving LaunchAgent and leaves the prior version running `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `P0` `issue-rating: 🦪 silver shellfish` 💬1
- [#207857](https://github.com/openclaw/openclaw/issues/207857) WhatsApp: outbound inline images larger than 2048 px are always downscaled, with no option to send full resolution `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207852](https://github.com/openclaw/openclaw/issues/207852) [Bug]: 2026.9.37 session lifecycle holder never settles (47 min, abort ignored) after blocked WAL checkpoint; every later mutation for that identity queues until SIGKILL `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#207657](https://github.com/openclaw/openclaw/issues/207657) Telegram DM topics send the model each earlier message twice on every turn `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207845](https://github.com/openclaw/openclaw/issues/207845) [Docs Bug]: Official AGENTS.md template tells sandboxed agents to run the host `openclaw automations` CLI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207840](https://github.com/openclaw/openclaw/issues/207840) [Feature]: Let agents register a Markdown source in their own Memory Wiki `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207835](https://github.com/openclaw/openclaw/issues/207835) cron: one-shot deleteAfterRun chains lose reachable run history (automations runs empty after recreation; 'Automation not found' for a live job id that get resolves) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#207836](https://github.com/openclaw/openclaw/issues/207836) Chat surface shows no pending-scheduled-work signal between automation wakes — idle session looks dead outside the Details dock (per-pane card dismissal hides the saved card across turns) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207824](https://github.com/openclaw/openclaw/issues/207824) docs: add serverserv to Hosting > Linux server provider list `bug` `docs` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#207816](https://github.com/openclaw/openclaw/issues/207816) Gateway service reconcile leaves a .reconcile-<id>.bak + .receipt.bak pair beside the service definition on every run, never removed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#207725](https://github.com/openclaw/openclaw/issues/207725) [Bug]: SQLite backup exceeds session-archiving deadline with per-archive autocommit embedding `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207804](https://github.com/openclaw/openclaw/issues/207804) [Feature]: Deferred plugin summaries: admit them for the chat's current route, with a receipt `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#207778](https://github.com/openclaw/openclaw/issues/207778) Missing chunk indexes make embedding-cache eviction hold the SQLite writer for tens of seconds `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207771](https://github.com/openclaw/openclaw/issues/207771) [Bug]: Memory Dreaming Produces Unbounded Duplicate/Recursive Artifacts & Zero-Chunk Session Stubs (AIR Bloat) `bug` `bug:behavior` `P2` `impact:session-state` 💬1
- [#207642](https://github.com/openclaw/openclaw/issues/207642) [Bug]: Claude CLI chats re-cache the whole conversation when an automation or subagent result arrives before a project is chosen `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207659](https://github.com/openclaw/openclaw/issues/207659) [Bug]: Beta channel moves official ClawHub plugins down to an older beta build `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207731](https://github.com/openclaw/openclaw/issues/207731) [Bug]: Active Memory recall dispatched through the claude-cli backend loses the delegated memory audience; Knowledge recall tools fail with "no memory audience" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207721](https://github.com/openclaw/openclaw/issues/207721) [Bug]: claude-cli: a turn started by sessions_send is told its final reply is delivered automatically, but the reply is private and reaches nobody `P1` `clawsweeper:needs-live-repro` `impact:message-loss` `issue-rating: 🐚 platinum hermit` 💬1
- [#207681](https://github.com/openclaw/openclaw/issues/207681) [Bug]: web_search (SearXNG provider) silently ignores freshness and other time filters — no error, no time_range sent `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207718](https://github.com/openclaw/openclaw/issues/207718) Candidate Doctor aborts a managed update with ENOENT in a native plugin capture `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#207710](https://github.com/openclaw/openclaw/issues/207710) [Feature]: Auto-approve operator-role device pairing from a trusted CIDR (opt-in) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#207661](https://github.com/openclaw/openclaw/issues/207661) path set inserts a duplicate Markdown frontmatter key when the existing key is quoted `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207701](https://github.com/openclaw/openclaw/issues/207701) [Bug]: iOS node: location.get fails with "Node lifecycle transition in progress" after APNs wake reconnect (iOS 27.2.1, app 2026.10.50) `P2` `impact:other` 💬1
- [#207683](https://github.com/openclaw/openclaw/issues/207683) [Bug]: Nested Code Mode tool call caught by the guest's try/catch becomes lastToolError and fails a silent cron run (status=error, one-shot auto-disabled) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#207674](https://github.com/openclaw/openclaw/issues/207674) [Bug]: Windows update and Doctor cannot refresh Gateway task after Scheduler access denial `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#207427](https://github.com/openclaw/openclaw/issues/207427) Chat actions menu does not open when tapped in mobile WebKit `clawsweeper:intake:bug` 💬1
- [#207618](https://github.com/openclaw/openclaw/issues/207618) Control UI Terminal panel: agent-opened session (screen terminal_show) renders blank until the user opens a second tab `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#207597](https://github.com/openclaw/openclaw/issues/207597) [Feature]: Cache conversation history for Gemini models on OpenRouter `clawsweeper:intake:feature` 💬1
- [#207628](https://github.com/openclaw/openclaw/issues/207628) [Feature]: Standalone MCP App page for a view a paired device requested `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#207616](https://github.com/openclaw/openclaw/issues/207616) [Bug]: a turn tool that runs `openclaw message send` into its own conversation on a local-execution channel (Slack) still fails UNIQUE(transcript_events.session_id, seq) on 2026.11.10 and main; #199365 covered only Gateway-executed sends `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207612](https://github.com/openclaw/openclaw/issues/207612) [Feature]: Start a session goal from the gateway agent RPC or plugin API (orchestrator-set goals) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207610](https://github.com/openclaw/openclaw/issues/207610) [Feature]: Agent Guidance: optional selector for all agents `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207609](https://github.com/openclaw/openclaw/issues/207609) Update failure: runtime-artifact-publication (2026.11.4) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#207608](https://github.com/openclaw/openclaw/issues/207608) [Bug]: normalizeUsage double-counts cache for cache_read* keys, inflating context ratio ~2x `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬1
- [#207596](https://github.com/openclaw/openclaw/issues/207596) Usage normalization double-counts cached tokens for inclusive-input providers `P2` `impact:session-state` 💬1
- [#207437](https://github.com/openclaw/openclaw/issues/207437) Gateway restart QA times out waiting for the old resume prompt `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207590](https://github.com/openclaw/openclaw/issues/207590) Update failure: update (2026.11.5) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#207588](https://github.com/openclaw/openclaw/issues/207588) [Bug]: Zalo webhook: reply of the running turn is lost when a second message arrives (only last reply delivered) `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#207375](https://github.com/openclaw/openclaw/issues/207375) Let the managed GitHub tool add an assignee to a pull request `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:linked-pr-open` 💬1
- [#207567](https://github.com/openclaw/openclaw/issues/207567) [Bug]: Post-run work on an incognito plugin-subagent session fails with "agent input admission no longer owns this run" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207561](https://github.com/openclaw/openclaw/issues/207561) [Bug]: Discord chunker splits a short line that would fit whole in the next message `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207562](https://github.com/openclaw/openclaw/issues/207562) [Bug]: OTel gen_ai.client.token.usage input leaves out cached prompt tokens `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#207517](https://github.com/openclaw/openclaw/issues/207517) Browser Talk gated on realtime.ready even with stt-tts and local TTS/STT `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#207537](https://github.com/openclaw/openclaw/issues/207537) [Bug]: Gemini thinking tokens are missing from reasoning usage (reasoningTokens) for Gemini runs `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#207526](https://github.com/openclaw/openclaw/issues/207526) [Bug]: Linux AppImage cannot paste clipboard images into chat composer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#207428](https://github.com/openclaw/openclaw/issues/207428) Shared OpenClawKit Periphery reports nine unused declarations on unrelated changes `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207527](https://github.com/openclaw/openclaw/issues/207527) [Bug]: Ctrl+Z undo does not work in the Linux desktop app `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#207281](https://github.com/openclaw/openclaw/issues/207281) Two Control UI chat checks time out on a slow progress import or late Details docking `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#207321](https://github.com/openclaw/openclaw/issues/207321) SQLite heartbeat contention test can keep its writer locked past lease expiry `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207310](https://github.com/openclaw/openclaw/issues/207310) A timed-out native Talk test can hide the next test’s seeded user `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#207475](https://github.com/openclaw/openclaw/issues/207475) [Bug]: z.ai usage shows no quota for credit-metered Coding Plans (CREDIT_LIMIT ignored) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207456](https://github.com/openclaw/openclaw/issues/207456) [Bug]: Media store renames .xpi (and other ZIP containers) to .zip when sniffing only finds a generic ZIP `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207482](https://github.com/openclaw/openclaw/issues/207482) [Bug]: Linux trash destination is write-only — nothing lists, counts, or retires ~/.Trash entries `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#207473](https://github.com/openclaw/openclaw/issues/207473) `Cannot persist inbound messages ... EPERM: operation not permitted, fsync` — every Weixin inbound message fails to persist on Windows; account stops in a restart loop `P1` `impact:message-loss` 💬1
- [#207326](https://github.com/openclaw/openclaw/issues/207326) Upgrade-survivor rejects a completed 2026.9.6 upgrade and overrequests CPUs on small Docker daemons `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#207468](https://github.com/openclaw/openclaw/issues/207468) [Bug]: macOS credential recovery misses legacy app identity root; default Doctor succeeds but startup remains blocked `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#207423](https://github.com/openclaw/openclaw/issues/207423) The mobile sidebar filter test can fail while WebKit is still sliding the sheet closed `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#207460](https://github.com/openclaw/openclaw/issues/207460) Show usage, plan limits and agent activity natively on iPhone `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:ux-friction` 💬1
- [#207450](https://github.com/openclaw/openclaw/issues/207450) [Bug]: Control UI abandons an image send when the Gateway reconnects during attachment save `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#207444](https://github.com/openclaw/openclaw/issues/207444) Direct native macOS executable through node_exec rejected before approval in guarded session (Gateway 2026.11.7 / node 2026.11.9) `P2` `impact:ux-friction` 💬1
- [#207429](https://github.com/openclaw/openclaw/issues/207429) [Feature]: Expose model selector (configOptions / availableModels) and per-session model switching in `openclaw acp` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207419](https://github.com/openclaw/openclaw/issues/207419) Worktree base picker can offer another remote’s branch instead of origin’s `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207424](https://github.com/openclaw/openclaw/issues/207424) [Feature]: Google Chat: send standard Markdown (markupSyntax) so tables and headings render natively `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207329](https://github.com/openclaw/openclaw/issues/207329) macOS push-to-talk preference test times out when the main actor is busy `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#207246](https://github.com/openclaw/openclaw/issues/207246) Bun restart test can reject a valid SQLite clean-close seal `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207298](https://github.com/openclaw/openclaw/issues/207298) Update failure: package-permissions (2026.11.6) `P2` `impact:ux-friction` 💬1
- [#207360](https://github.com/openclaw/openclaw/issues/207360) Stdio MCP footprint is unbounded by default: idle TTL is opt-in, the 256 cap counts runtimes not servers, and startup backoff isn't shared across agents/contexts/Codex threads `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#207361](https://github.com/openclaw/openclaw/issues/207361) Heartbeat automation fails with "no recorded inference account" after upgrade to 2026.11.10 — `doctor --fix`, `doctor --lint`, and recreating the job do not record the account `bug` `regression` `P1` `impact:auth-provider` 💬1
- [#207336](https://github.com/openclaw/openclaw/issues/207336) `gateway auth-token --show` fails when the token is passed via CLI flag `P3` `impact:ux-friction` 💬1
- [#207328](https://github.com/openclaw/openclaw/issues/207328) Update failure: requested (2026.11.10) `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` `P0` 💬1
- [#207333](https://github.com/openclaw/openclaw/issues/207333) Control-UI self-update fails with `gateway-stop-unverified` for a script-started gateway `P2` `impact:ux-friction` 💬1
- [#207282](https://github.com/openclaw/openclaw/issues/207282) [Docs Bug]: advisory maintenance is still bundled with contributor skills `docs` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#207256](https://github.com/openclaw/openclaw/issues/207256) Main push CI skips the mobile protocol check while the iOS allowlist is stale `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207285](https://github.com/openclaw/openclaw/issues/207285) Update failure: package-install-omit-optional (2026.11.6) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬1
- [#207272](https://github.com/openclaw/openclaw/issues/207272) [Bug]: update status --json reports SQLite descriptor custody changed during admission on macOS (2026.11.11) `P2` `clawsweeper:needs-live-repro` `issue-rating: 🐚 platinum hermit` `impact:ux-friction` 💬1
- [#207271](https://github.com/openclaw/openclaw/issues/207271) [Feature]: let messages.ackReactionScope take a list (e.g. direct + group-mentions) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:fix-shape-clear` `clawsweeper:needs-maintainer-review` 💬1
- [#207253](https://github.com/openclaw/openclaw/issues/207253) [Bug]: `browser_prepare` reports success without attaching the existing Chrome window on macOS `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#207218](https://github.com/openclaw/openclaw/issues/207218) Opening an HTML file from chat can move the target out from under the first click `clawsweeper:intake:bug` 💬1
- [#207231](https://github.com/openclaw/openclaw/issues/207231) [Feature]: Add movable dividers between personal shortcuts in the Control UI navigation rail `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#207244](https://github.com/openclaw/openclaw/issues/207244) bug(doctor): device-pairing reports unreadable device identity while the credential store is complete (2026.11.10) `P2` `impact:ux-friction` 💬1
- [#207222](https://github.com/openclaw/openclaw/issues/207222) [Docs Bug]: contributor skill catalog still duplicates shared and private workflows `bug` `docs` `P3` `clawsweeper:source-repro` 💬1
- [#207204](https://github.com/openclaw/openclaw/issues/207204) [Docs Bug]: specialty skill procedures load for unrelated tasks `bug` `docs` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#207192](https://github.com/openclaw/openclaw/issues/207192) Skills layout test can fail before the detail page loads at 390 px `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#207198](https://github.com/openclaw/openclaw/issues/207198) Reply-session rollover hangs 15s: ownerSettlement never resolves on /stop supersede (retain leak + missing settleOwner in abortOperation) `P1` `clawsweeper:needs-info` `impact:session-state` `impact:message-loss` 💬1
- [#207614](https://github.com/openclaw/openclaw/issues/207614) Telegram: text + forward sent together split into two turns; follow-up reply sends unresolved responsePrefix

#### 🔒 Closed Issues
- [#200756](https://github.com/openclaw/openclaw/issues/200756) [fw5] Windows beta.2 → beta.4 update fails at package-swap: baseline package scan failed / rollback tree changed
- [#178373](https://github.com/openclaw/openclaw/issues/178373) Agent loop has no run-level turn/token budget, tool-loop detection is opt-in, and retained history is re-billed every turn
- [#167622](https://github.com/openclaw/openclaw/issues/167622) Native Codex execution: config get fails in SQLite read-only worker with spawnSync EPERM despite successful child execution
- [#186973](https://github.com/openclaw/openclaw/issues/186973) [Bug]: Chat /clear state check keeps rendering a stale update-history banner (weeks-old run, retired codex warning) across gateway restart and full reboot; CLI doctor renders correctly
- [#180978](https://github.com/openclaw/openclaw/issues/180978) Active Memory timeout circuit breaker never opens at chat pace: slow recall blocks every turn for the full budget
- [#180490](https://github.com/openclaw/openclaw/issues/180490) Chat hides agent narration in the Worked… fold once a run finishes (native and web)
- [#179003](https://github.com/openclaw/openclaw/issues/179003) [Bug]: Reasoning-only turn retry reports "no visible answer" for an already-delivered reply, so the agent resends it (duplicate messages)
- [#183592](https://github.com/openclaw/openclaw/issues/183592) [Bug]: Composer intermittently loses text inserted by third-party voice input tools
- [#181774](https://github.com/openclaw/openclaw/issues/181774) [Feature]: Active Memory: make the recall ceiling (MAX_TIMEOUT_MS) configurable and show recall progress while it runs
- [#181362](https://github.com/openclaw/openclaw/issues/181362) [Feature]: memory_search per-source weighting — session transcripts still outrank curated memory (re: #147433)
- [#179529](https://github.com/openclaw/openclaw/issues/179529) [Feature]: Telegram per-group/topic transcript echo override without disabling audio understanding
- [#185679](https://github.com/openclaw/openclaw/issues/185679) [Bug]: Closing the Subagents panel also dismisses adjacent Details
- [#179328](https://github.com/openclaw/openclaw/issues/179328) [Feature]: Skill Workshop — configurable sedimentation rate (temperature dial) and a procedure-shaped content gate
- [#176036](https://github.com/openclaw/openclaw/issues/176036) [Feature]: Locate repeated Markdown memory blocks without modifying files
- [#173706](https://github.com/openclaw/openclaw/issues/173706) [Feature]: Read a Markdown memory section by heading
- [#168990](https://github.com/openclaw/openclaw/issues/168990) [Feature]: Localize/configurable PENDING_DELIVERY_NOTICE (hardcoded English restart-recovery text leaks into non-English chats)
- [#167320](https://github.com/openclaw/openclaw/issues/167320) Telegram delivery silently stalls: session-admission race ('session changed before durable user-turn admission') rejects valid retries
- [#165234](https://github.com/openclaw/openclaw/issues/165234) [Feature]: Stop committing Control UI translation memory (*.tm.jsonl) to main history
- [#186613](https://github.com/openclaw/openclaw/issues/186613) [Bug]: CLI turn settle re-publishes a native session binding another writer cleared during the turn
- [#153151](https://github.com/openclaw/openclaw/issues/153151) WebUI: Profile discards an unsaved display name on reconnect
- [#198010](https://github.com/openclaw/openclaw/issues/198010) [Bug]: npm installs of 2026.11.5-beta.x: Bonjour discovery fails with ERR_MODULE_NOT_FOUND for `@homebridge/ciao/native.js`
- [#151596](https://github.com/openclaw/openclaw/issues/151596) Control UI: returning to New Session animates the restored draft downward
- [#184067](https://github.com/openclaw/openclaw/issues/184067) [Bug]: macOS bundled Bun Gateway retains 3.9–4.5 GB after tool work and config reloads
- [#183332](https://github.com/openclaw/openclaw/issues/183332) Plugin model-call hooks never fire for one-shot completions (pdf tool, TTS, image understanding, conversation labels)
- [#181965](https://github.com/openclaw/openclaw/issues/181965) [Bug]: plugins.entries.openai.config.personality "off" is ignored for GPT-5 models on non-OpenAI providers
- [#177325](https://github.com/openclaw/openclaw/issues/177325) [Feature]: Bounded batch JSON tasks in llm-task
- [#167290](https://github.com/openclaw/openclaw/issues/167290) [Bug] Durable turn advancement never settles for runs that background exec — outbox rows stuck at 'admitted', context-engine afterTurn accounting silently frozen (2026.9.6)
- [#186496](https://github.com/openclaw/openclaw/issues/186496) [Bug]: Android voice note capture fails silently — no upload, no gateway log, no error shown
- [#185940](https://github.com/openclaw/openclaw/issues/185940) [Feature]: let a plugin provide the default workspace templates (AGENTS.md / SOUL.md / IDENTITY.md) used at first seed
- [#167632](https://github.com/openclaw/openclaw/issues/167632) [Bug]: Control UI 长会话流式输出时整屏重绘/抖动（2026.9.8、2026.9.9 均复现）
- [#206808](https://github.com/openclaw/openclaw/issues/206808) [Bug]: macOS Control UI window does not move when dragging blank header
- [#187482](https://github.com/openclaw/openclaw/issues/187482) [Bug]: macOS Canvas load failures are invisible and `canvas present` still returns ok (.md/.txt/.csv/.pdf are served as application/octet-stream)
- [#150895](https://github.com/openclaw/openclaw/issues/150895) Control UI: stationary pointer overrides model-picker highlight when search clears
- [#152762](https://github.com/openclaw/openclaw/issues/152762) WebUI: rejected session rename discards input and shifts the sidebar
- [#147816](https://github.com/openclaw/openclaw/issues/147816) [Bug]: Agent Channels: "No channels found" appears while channel status is loading or has failed
- [#152982](https://github.com/openclaw/openclaw/issues/152982) WebUI: reconnect closes an already-loaded Tasks transcript and loses focus
- [#159332](https://github.com/openclaw/openclaw/issues/159332) [Bug]: Collaborator typing previews overwhelm the conversation with 30 participants
- [#172675](https://github.com/openclaw/openclaw/issues/172675) [Docs Bug]: BUG OPENCLAW 2026.10.3
- [#171956](https://github.com/openclaw/openclaw/issues/171956) [Bug]: Public Control UI session reads queued behind leaked read slots have no deadline and never resolve
- [#170739](https://github.com/openclaw/openclaw/issues/170739) [Bug]: Cron failure-alert cooldown can be bypassed when the wall clock moves backward
- [#170720](https://github.com/openclaw/openclaw/issues/170720) [Bug]: Required delivery failure resets a pre-existing execution error streak
- [#169998](https://github.com/openclaw/openclaw/issues/169998) [Bug]: A corrupt restore journal aborts the audit-recovery backup instead of degrading like the restore path
- [#202645](https://github.com/openclaw/openclaw/issues/202645) [Bug]: Cannot paste images into Codex terminal-mode chat input
- [#205683](https://github.com/openclaw/openclaw/issues/205683) Knowledge plugin: Control UI panel not registered (2026.11.10); tools need allow-list + restart
- [#206884](https://github.com/openclaw/openclaw/issues/206884) [Bug]: Cron run prompt's "record no_change" hint silences replies the job requires, and gives no input shape under Code Mode
- [#150615](https://github.com/openclaw/openclaw/issues/150615) Control UI: filtering a scrolled command menu leaves the active result out of view
- [#150614](https://github.com/openclaw/openclaw/issues/150614) Control UI: slash-menu arrow navigation differs from displayed category order
- [#151600](https://github.com/openclaw/openclaw/issues/151600) Control UI: project search jumps when the workspace option is filtered out
- [#152551](https://github.com/openclaw/openclaw/issues/152551) [Bug]: New Session command menu extends past the desktop viewport top edge
- [#151614](https://github.com/openclaw/openclaw/issues/151614) Control UI: Incognito toggle makes the mobile composer overshoot and reverse
- [#152756](https://github.com/openclaw/openclaw/issues/152756) WebUI: empty Logs poll removes truncation warning and shifts reading by 48 px
- [#147831](https://github.com/openclaw/openclaw/issues/147831) [Bug]: Channel access: no configured accounts is shown while the request inventory has failed
- [#147819](https://github.com/openclaw/openclaw/issues/147819) [Bug]: Agent Automations: No jobs assigned appears while jobs are loading or the read has failed
- [#179018](https://github.com/openclaw/openclaw/issues/179018) Show pinned sessions at the top of the Sessions sidebar
- [#150500](https://github.com/openclaw/openclaw/issues/150500) Control UI: closing an active split pane remounts its conversation in the surviving pane
- [#147809](https://github.com/openclaw/openclaw/issues/147809) [Bug]: Plugins: details have no visible loading copy while fetching
- [#152625](https://github.com/openclaw/openclaw/issues/152625) Control UI: Tasks transcript loading shifts the task list and controls
- [#150266](https://github.com/openclaw/openclaw/issues/150266) Control UI: Usage replaces its empty state with a full dashboard during refresh
- [#203976](https://github.com/openclaw/openclaw/issues/203976) Link reader: one failing check pushes the PR description out of the first screen
- [#150620](https://github.com/openclaw/openclaw/issues/150620) Control UI: stationary pointer overrides command-menu selection during layout movement
- [#153119](https://github.com/openclaw/openclaw/issues/153119) [Bug]: Revealing narrow Chat footer actions shifts the following reply by 20 px
- [#153114](https://github.com/openclaw/openclaw/issues/153114) [Bug]: Chat forgets a progress card's partial expansion when returning to the session
- [#152809](https://github.com/openclaw/openclaw/issues/152809) WebUI: entering or leaving the folder browser loses keyboard focus
- [#152660](https://github.com/openclaw/openclaw/issues/152660) Control UI: recovery reload discards unsaved Files edits
- [#152568](https://github.com/openclaw/openclaw/issues/152568) [Bug]: Agent file preview shows unread content as empty and shifts when the read completes
- [#152091](https://github.com/openclaw/openclaw/issues/152091) Control UI: Debug refresh shifts populated snapshots down and back
- [#151882](https://github.com/openclaw/openclaw/issues/151882) [Bug]: Image preview still scales when reduced motion is enabled
- [#151751](https://github.com/openclaw/openclaw/issues/151751) Tasks: closing a transcript loses the originating list position and keyboard focus
- [#152216](https://github.com/openclaw/openclaw/issues/152216) [Bug]: Hidden welcome content shifts New Session when switching agents
- [#150926](https://github.com/openclaw/openclaw/issues/150926) Control UI queued-message edit retry keeps the resolved conflict warning
- [#131747](https://github.com/openclaw/openclaw/issues/131747) fix(control-ui): bind archived deletion to agent scope
- [#128643](https://github.com/openclaw/openclaw/issues/128643) [Bug]: logs autofollow UI E2E flakes in checks-ui-e2e shard 5/12
- [#127880](https://github.com/openclaw/openclaw/issues/127880) [Bug]: Control UI hides an already-saved conversation behind the connect splash during reconnect/reopen
- [#151774](https://github.com/openclaw/openclaw/issues/151774) Tasks: initial loading shows zero counts and empty results before the snapshot arrives
- [#147814](https://github.com/openclaw/openclaw/issues/147814) [Bug]: Tasks: empty task messages appear while the task list is loading or has failed
- [#207682](https://github.com/openclaw/openclaw/issues/207682) [Bug]: SearXNG web_search results drop publishedDate (no `published` field), unlike other providers
- [#205927](https://github.com/openclaw/openclaw/issues/205927) Doctor recommends deleting retired agent directories, but Gateway maintenance recreates their SQLite stores
- [#205672](https://github.com/openclaw/openclaw/issues/205672) [Bug]: plugin policy is read by hand in three places, so the doctor scan and /tools notice disagree with what actually loads
- [#207237](https://github.com/openclaw/openclaw/issues/207237) [Bug]: google-antigravity-cli replies dropped when runtime prompt steers model to session_status (outside CLI tool cap); related picker/runtime issues
- [#207856](https://github.com/openclaw/openclaw/issues/207856) Activity controller tests fail at midnight across New York daylight-saving changes
- [#207657](https://github.com/openclaw/openclaw/issues/207657) Telegram DM topics send the model each earlier message twice on every turn
- [#207771](https://github.com/openclaw/openclaw/issues/207771) [Bug]: Memory Dreaming Produces Unbounded Duplicate/Recursive Artifacts & Zero-Chunk Session Stubs (AIR Bloat)
- [#202208](https://github.com/openclaw/openclaw/issues/202208) [Bug]: Phone, meeting and FaceTime voice consults ignore the agent's Claude CLI runtime and fail with "No API key"
- [#207681](https://github.com/openclaw/openclaw/issues/207681) [Bug]: web_search (SearXNG provider) silently ignores freshness and other time filters — no error, no time_range sent
- [#207661](https://github.com/openclaw/openclaw/issues/207661) path set inserts a duplicate Markdown frontmatter key when the existing key is quoted
- [#207701](https://github.com/openclaw/openclaw/issues/207701) [Bug]: iOS node: location.get fails with "Node lifecycle transition in progress" after APNs wake reconnect (iOS 27.2.1, app 2026.10.50)
- [#207427](https://github.com/openclaw/openclaw/issues/207427) Chat actions menu does not open when tapped in mobile WebKit
- [#207618](https://github.com/openclaw/openclaw/issues/207618) Control UI Terminal panel: agent-opened session (screen terminal_show) renders blank until the user opens a second tab
- [#207597](https://github.com/openclaw/openclaw/issues/207597) [Feature]: Cache conversation history for Gemini models on OpenRouter
- [#207437](https://github.com/openclaw/openclaw/issues/207437) Gateway restart QA times out waiting for the old resume prompt
- [#207375](https://github.com/openclaw/openclaw/issues/207375) Let the managed GitHub tool add an assignee to a pull request
- [#207517](https://github.com/openclaw/openclaw/issues/207517) Browser Talk gated on realtime.ready even with stt-tts and local TTS/STT
- [#207428](https://github.com/openclaw/openclaw/issues/207428) Shared OpenClawKit Periphery reports nine unused declarations on unrelated changes
- [#207281](https://github.com/openclaw/openclaw/issues/207281) Two Control UI chat checks time out on a slow progress import or late Details docking
- [#207321](https://github.com/openclaw/openclaw/issues/207321) SQLite heartbeat contention test can keep its writer locked past lease expiry
- [#207310](https://github.com/openclaw/openclaw/issues/207310) A timed-out native Talk test can hide the next test’s seeded user
- [#207475](https://github.com/openclaw/openclaw/issues/207475) [Bug]: z.ai usage shows no quota for credit-metered Coding Plans (CREDIT_LIMIT ignored)
- [#207456](https://github.com/openclaw/openclaw/issues/207456) [Bug]: Media store renames .xpi (and other ZIP containers) to .zip when sniffing only finds a generic ZIP
- [#207326](https://github.com/openclaw/openclaw/issues/207326) Upgrade-survivor rejects a completed 2026.9.6 upgrade and overrequests CPUs on small Docker daemons
- [#207423](https://github.com/openclaw/openclaw/issues/207423) The mobile sidebar filter test can fail while WebKit is still sliding the sheet closed
- [#207444](https://github.com/openclaw/openclaw/issues/207444) Direct native macOS executable through node_exec rejected before approval in guarded session (Gateway 2026.11.7 / node 2026.11.9)
- [#207419](https://github.com/openclaw/openclaw/issues/207419) Worktree base picker can offer another remote’s branch instead of origin’s
- [#198642](https://github.com/openclaw/openclaw/issues/198642) [Bug]: iOS chat sends thinking "off" to Claude CLI models with a reasoning opt-out, and the Gateway rejects every turn
- [#207329](https://github.com/openclaw/openclaw/issues/207329) macOS push-to-talk preference test times out when the main actor is busy
- [#207246](https://github.com/openclaw/openclaw/issues/207246) Bun restart test can reject a valid SQLite clean-close seal
- [#205427](https://github.com/openclaw/openclaw/issues/205427) [Bug]: Inline Canvas cards go blank after the sandbox iframe reloads
- [#207361](https://github.com/openclaw/openclaw/issues/207361) Heartbeat automation fails with "no recorded inference account" after upgrade to 2026.11.10 — `doctor --fix`, `doctor --lint`, and recreating the job do not record the account
- [#207333](https://github.com/openclaw/openclaw/issues/207333) Control-UI self-update fails with `gateway-stop-unverified` for a script-started gateway
- [#207282](https://github.com/openclaw/openclaw/issues/207282) [Docs Bug]: advisory maintenance is still bundled with contributor skills
- [#202461](https://github.com/openclaw/openclaw/issues/202461) [Bug]: Model setup cannot restore a small config after a failed activation ("OpenClaw blocked this config update")
- [#207042](https://github.com/openclaw/openclaw/issues/207042) Backup creation recommends retrying when no safe temp directory exists
- [#207021](https://github.com/openclaw/openclaw/issues/207021) Simplify ACP spawn and parent progress relay decisions
- [#207218](https://github.com/openclaw/openclaw/issues/207218) Opening an HTML file from chat can move the target out from under the first click
- [#207244](https://github.com/openclaw/openclaw/issues/207244) bug(doctor): device-pairing reports unreadable device identity while the credential store is complete (2026.11.10)
- [#207222](https://github.com/openclaw/openclaw/issues/207222) [Docs Bug]: contributor skill catalog still duplicates shared and private workflows
- [#203374](https://github.com/openclaw/openclaw/issues/203374) [Bug]: Chat image generation leaves the session stuck when the session model is text-only
- [#207171](https://github.com/openclaw/openclaw/issues/207171) macOS Codex specialists can fail to start through a launcher
- [#207204](https://github.com/openclaw/openclaw/issues/207204) [Docs Bug]: specialty skill procedures load for unrelated tasks
- [#207192](https://github.com/openclaw/openclaw/issues/207192) Skills layout test can fail before the detail page loads at 390 px
- [#207179](https://github.com/openclaw/openclaw/issues/207179) HiDPI HTML preview test can click the outer iframe before the summary receives input
- [#207155](https://github.com/openclaw/openclaw/issues/207155) Control UI can undo a scroll step just after older messages load
- [#206304](https://github.com/openclaw/openclaw/issues/206304) [Bug]: claude-cli: the stranded-reply retry ("[System] Your previous reply was not delivered…") is imported as an operator message and shown in Control UI as the user's own bubble
- [#207614](https://github.com/openclaw/openclaw/issues/207614) Telegram: text + forward sent together split into two turns; follow-up reply sends unresolved responsePrefix

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 266,804 · **Open issues:** 54,475 · **Last push:** <1h ago

On November 28, 2026, Hermes Agent released the canary version v0.23.5+canary.20261128T064458Z, which is available for macOS on Apple Silicon. A notable merged pull request included a fix for a confusing message related to platform background installs. Among the new issues raised, a significant concern was logged about pre-tool-call hooks being silently bypassed after a cell timeout, which could impact execution reliability. Other notable reports include a failure of the `hermes backup` function on Docker Desktop's shared folders and issues with default plugins not being clearly communicated to users.

#### 🚀 New Releases
- [canary.20261128T064458Z-v0.23.5](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261128T064458Z-v0.23.5) Hermes Agent canary canary.20261128T064458Z-v0.23.5

#### ✅ Merged PRs
- [#161354](https://github.com/NousResearch/hermes-agent/pull/161354) fix(gateway): a platform the background default install brings up says so, not 'next start'

#### 🐛 New Issues
- [#161241](https://github.com/NousResearch/hermes-agent/issues/161241) Pre-tool-call hooks silently bypassed after execute_code cell timeout (no dispatch, no log) `type/security` `comp/agent` `comp/tools` `tool/file` 💬2
- [#161352](https://github.com/NousResearch/hermes-agent/issues/161352) cron.allow_agent_scheduling: true does not enable cronjob_manage in cron runs (0.23.1) `type/bug` `comp/tools` `comp/cron` `P2` 💬1
- [#161360](https://github.com/NousResearch/hermes-agent/issues/161360) [Feature]: real-profile browsing: detect the default browser by probing it, not from a hardcoded list `type/feature` `comp/cli` `tool/browser` `tool/file` 💬1
- [#161358](https://github.com/NousResearch/hermes-agent/issues/161358) `hermes backup` (v0.23.2) fails on Docker Desktop's shared folder: the staging reclaim deletes the live archive (`FileNotFoundError … archive.partial`) `type/bug` `comp/cli` `P2` `backend/other`
- [#161356](https://github.com/NousResearch/hermes-agent/issues/161356) MCP: mcp_servers.<name>.tools.include / .exclude are not enforced (0.23.1) `type/security` `comp/tools` `tool/mcp` `area/config`
- [#161355](https://github.com/NousResearch/hermes-agent/issues/161355) Default plugins: a separate opt-out, and a notice of what was installed (v0.23.2) `type/feature` `comp/cli` `area/config` `P2`
- [#161347](https://github.com/NousResearch/hermes-agent/issues/161347) [Bug]: Context compression during bot delegation re-activates stale task because internal_notification is rejected as actionable `type/bug` `comp/agent` `tool/delegate` `P2`
- [#161346](https://github.com/NousResearch/hermes-agent/issues/161346) [Bug]: Hosted group chat follow-up loses visible prior room context due to unlinked thread_id `type/bug` `comp/gateway` `tool/file` `P2`

#### 🔒 Closed Issues
- [#18313](https://github.com/NousResearch/hermes-agent/issues/18313) [Feature]:Proposal: Rename the project to "河马"(Hippo), following the popular Lobster trend in China
- [#52766](https://github.com/NousResearch/hermes-agent/issues/52766) Discord: Add free_response_thread_channels — no @mention but keep auto-threading
- [#130757](https://github.com/NousResearch/hermes-agent/issues/130757) [Log Anomaly] New error pattern: WARNING agent.conversation_loop: API call failed (attempt 1/3) error_type=Unproc
- [#130759](https://github.com/NousResearch/hermes-agent/issues/130759) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool patch returned error (0.06s): {"success": fals
- [#55267](https://github.com/NousResearch/hermes-agent/issues/55267) Feature request: support worker-lane running→review Kanban handoff from external shell/CLI
- [#41259](https://github.com/NousResearch/hermes-agent/issues/41259) Implementeer/verifieer Pixel Tracking Systeem (PER-55)
- [#74499](https://github.com/NousResearch/hermes-agent/issues/74499) It has been pinned and cannot be permanently collapsed
- [#15470](https://github.com/NousResearch/hermes-agent/issues/15470) [Feature]: Suggestion List for Hermes Team
- [#30462](https://github.com/NousResearch/hermes-agent/issues/30462) [Architectural] 5 Production Robustness Improvements for v0.14.0
- [#51332](https://github.com/NousResearch/hermes-agent/issues/51332) Spartan should ask for a structured post-workout check-in
- [#59681](https://github.com/NousResearch/hermes-agent/issues/59681) Feature Feedback: read_terminal tool is excellent for terminal-based debugging
- [#130756](https://github.com/NousResearch/hermes-agent/issues/130756) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool terminal returned error (10.74s): {"output": "
- [#130758](https://github.com/NousResearch/hermes-agent/issues/130758) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool patch returned error (0.06s): {"success": fals
- [#130760](https://github.com/NousResearch/hermes-agent/issues/130760) [Log Anomaly] New error pattern: WARNING agent.conversation_loop: API call failed (attempt 1/3) error_type=BadReq
- [#130761](https://github.com/NousResearch/hermes-agent/issues/130761) [Log Anomaly] New error pattern: WARNING agent.conversation_loop: API call failed (attempt 1/3) error_type=APISta
- [#130762](https://github.com/NousResearch/hermes-agent/issues/130762) [Log Anomaly] New error pattern: "error": {
- [#130763](https://github.com/NousResearch/hermes-agent/issues/130763) [Log Anomaly] New error pattern: WARNING agent.conversation_loop: API call failed (attempt 1/3) error_type=NotFou
- [#130764](https://github.com/NousResearch/hermes-agent/issues/130764) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool terminal returned error (0.25s): {"output": "/
- [#130765](https://github.com/NousResearch/hermes-agent/issues/130765) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool execute_code returned error (0.00s): {"status"
- [#130766](https://github.com/NousResearch/hermes-agent/issues/130766) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool read_file returned error (0.01s): {"error": "A
- [#130767](https://github.com/NousResearch/hermes-agent/issues/130767) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool read_file returned error (0.13s): {"content":
- [#130768](https://github.com/NousResearch/hermes-agent/issues/130768) [Log Anomaly] New error pattern: WARNING agent.conversation_loop: API call failed (attempt 1/3) error_type=Unproc
- [#130769](https://github.com/NousResearch/hermes-agent/issues/130769) [Log Anomaly] New error pattern: WARNING agent.tool_executor: Tool terminal returned error (0.14s): {"output": ""
- [#130770](https://github.com/NousResearch/hermes-agent/issues/130770) [Log Anomaly] New error pattern: Traceback (most recent call last):

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 97,781 · **Open issues:** 11,297 · **Last push:** <1h ago

On November 29, 2026, there were no new releases for vLLM. However, several significant updates were merged, including the implementation of Octave KV on RDNA4 with native HIP kernels, enhancements for dynamic EPLB support with AITER MegaMoE, and a bug fix to align DeepSeek v4.1 with special token handling. Notably, a bug was addressed that prevented the server from correctly processing prompts when they exceeded a stored block-aligned token length. Additionally, a new issue was raised regarding the probabilistic drafting in DFlash2, which emitted unexpected token outputs, reflecting ongoing challenges in the system's stability.

#### ✅ Merged PRs
- [#67844](https://github.com/vllm-project/vllm/pull/67844) [ROCm] Enable Octave KV on RDNA4 with native HIP kernels
- [#70258](https://github.com/vllm-project/vllm/pull/70258) [ROCm][Perf][DSv4.1] Support dynamic EPLB with AITER MegaMoE
- [#70343](https://github.com/vllm-project/vllm/pull/70343) [ROCm][Bugfix] Gate EPLB rearrangement on per-layer rank load imbalance
- [#68468](https://github.com/vllm-project/vllm/pull/68468) [Bugfix][DeepSeek v4.1] Align with `deepseek-recipe`: treat special tokens as plain text when part of user message or content read
- [#70421](https://github.com/vllm-project/vllm/pull/70421) [Bugfix][Core] Keep the multimodal processor cache across a keep pause
- [#66352](https://github.com/vllm-project/vllm/pull/66352) [Perf][DSA] Rank BF16 prefill indexer logits with DeepSelect by default on SM100
- [#69143](https://github.com/vllm-project/vllm/pull/69143) [Bugfix] Defer Nemotron diffusion prompt logprobs until first token output
- [#68646](https://github.com/vllm-project/vllm/pull/68646) [ROCm][MiniMax] Enable UMBP KV offloading with M3 and M3.1 mono decode
- [#67943](https://github.com/vllm-project/vllm/pull/67943) [Perf][UMBP] Ask the other ranks only about objects the first rank holds
- [#62666](https://github.com/vllm-project/vllm/pull/62666) [ROCm][Perf] Extend ROCM_SEGMENTED_ATTN to D=512 for Gemma 4
- [#70185](https://github.com/vllm-project/vllm/pull/70185) [Bugfix][Model] Enable Inkling 2 expert GEMMs on Rubin (SM107)
- [#70136](https://github.com/vllm-project/vllm/pull/70136) [Performance][Multimodal] Cache interpolated get_abs_pos embeddings in vision encoders
- [#70349](https://github.com/vllm-project/vllm/pull/70349) [Perf][Qwen4Exp] Use FP8 Q for QSA attention with an FP8 KV cache
- [#69244](https://github.com/vllm-project/vllm/pull/69244) [Perf][Model] Export Bailing V2.5 linear attention prefill checkpoints
- [#70329](https://github.com/vllm-project/vllm/pull/70329) [Perf][Qwen4Exp] HC up-gate kernel restructure, early PDL trigger, SM100 down from M = 9
- [#69334](https://github.com/vllm-project/vllm/pull/69334) [Bugfix][Frontend] Reject non-integer logprobs values in CompletionRequest
- [#69889](https://github.com/vllm-project/vllm/pull/69889) [CPU] Support DeepSeekV3 routing in x86 int4/int8 MoE experts
- [#70018](https://github.com/vllm-project/vllm/pull/70018) [Bugfix][MoE] Skip non-local experts before parameter lookup during EP requantization
- [#70253](https://github.com/vllm-project/vllm/pull/70253) [Kernel][Perf] Fused GDN MTP: support 16-token verify windows
- [#64335](https://github.com/vllm-project/vllm/pull/64335) [Bugfix][RL] Destroy the previous NCCL communicator when the weight-transfer engine is re-initialized

#### 🐛 New Issues
- [#70525](https://github.com/vllm-project/vllm/issues/70525) [RFC][Tracking]: LoRA for RL post-training `RFC` 💬5
- [#70542](https://github.com/vllm-project/vllm/issues/70542) [Bug]: step3 tool parser returns HTTP 500 when tool properties is not a dict `rocm` `tool-calling` 💬4
- [#70559](https://github.com/vllm-project/vllm/issues/70559) [Bug]: ExampleConnector: a prompt one token longer than a stored block-aligned prompt takes the server down (negative matched-token count, or a load of a folder that was never stored) `bug` 💬1
- [#70538](https://github.com/vllm-project/vllm/issues/70538) [Bug]: DFlash2 probabilistic drafting emits runs of token 0 ("!!!!") on Qwen3.8-27B; 31840cf safety guards never landed 💬1
- [#70494](https://github.com/vllm-project/vllm/issues/70494) [Feature]: Topology-aware MoE data-parallel mode to avoid silent cross-DP MoE-TP degradation on non-NVLink GPUs `quantization` 💬1
- [#70490](https://github.com/vllm-project/vllm/issues/70490) [Bugfix][Anthropic] /v1/messages drops the system prompt when the billing header shares its text block `kimi` 💬1
- [#70570](https://github.com/vllm-project/vllm/issues/70570) [Bug]: hadacore `hadamard_transform_kernel`: lanes read other lanes' `cp.async` data with no `__syncwarp()` after `cp.async.wait_group` `bug` `quantization`
- [#70568](https://github.com/vllm-project/vllm/issues/70568) [Bug]: fused_a_gemm_kernel (dsv3_fused_a_gemm.cu): all 32 lanes of warp 4 run mbarrier.init on the same barriers `bug`
- [#70539](https://github.com/vllm-project/vllm/issues/70539) [RFC]: Landing QuACK kernels in vLLM `quantization`
- [#70537](https://github.com/vllm-project/vllm/issues/70537) [Bug]: Qwen3.8-Flash-Next BF16 fails to load on v0.34.0 (input_mix_weight_down_block_inject.weight.2 not initialized) `bug`
- [#70528](https://github.com/vllm-project/vllm/issues/70528) [Bug]: TP=2 + DFlash2: per-rank Inductor RMSNorm reduction blocks (#61053) make the ranks verify different drafts, and their KV lengths silently desync (garbled output)
- [#70527](https://github.com/vllm-project/vllm/issues/70527) [Bug]: [Kernel] silu_and_mul / activation kernels: out-of-slice read/write on strided views and SIGFPE on size(-1)==0
- [#70508](https://github.com/vllm-project/vllm/issues/70508) [Bug]: Missing multimodal encoder payload kills EngineCore instead of failing the request `multi-modality`
- [#70505](https://github.com/vllm-project/vllm/issues/70505) [RFC][HiSparse]: Asymmetric residency priority for index-sharing sparse-MLA models: keep the owner layer's pages resident, host-read the share layers `RFC`
- [#70492](https://github.com/vllm-project/vllm/issues/70492) [Feature]: Intel XPU batch invariant `feature request` `quantization` `batch-invariance`
- [#70470](https://github.com/vllm-project/vllm/issues/70470) [Bug]: Ripple parser executes fenced code-block tool-call examples as real tool calls `tool-calling`

#### 🔒 Closed Issues
- [#48035](https://github.com/vllm-project/vllm/issues/48035) [Performance]: Official FP8 checkpoint ~40% slower at bs=1 than runtime fp8 quant of same model (Qwen3-4B, RTX 4090, v0.24.0)
- [#70406](https://github.com/vllm-project/vllm/issues/70406) [Bug]: VLLM_BATCH_INVARIANT=1 loads tuned LoRA shrink configs since #70197
- [#54652](https://github.com/vllm-project/vllm/issues/54652) WSL2: GPUModelRunnerV2 hard-requires UVA at init_device, so default-config GPU serving fails at startup (RuntimeError: UVA is not available)

### SGLang (`sgl-project/sglang`)

**Stars:** 39,172 · **Open issues:** 7,472 · **Last push:** <1h ago

On November 29, 2026, SGLang did not introduce any new releases, but a number of important pull requests were merged. Notable updates included enhancements to the diffusion model, such as splitting the DiT across pipeline-parallel stages and further improvements in the performance of PixelUMM token RMSNorm for SM120. Additionally, the hicache library saw significant updates to its storage mechanisms and accuracy evaluations. Among the newly reported issues, a critical bug was highlighted regarding the `/v1/completions` endpoint, where requests without suffixes inadvertently insert the literal text "None" into prompts, potentially impacting user experience.

#### ✅ Merged PRs
- [#53789](https://github.com/sgl-project/sglang/pull/53789) [Fix] mem_cache: Own the Mooncake submit workaround TODO and narrow the toolchain error type
- [#53371](https://github.com/sgl-project/sglang/pull/53371) [Perf] [NVIDIA] inkling2: Fuse SM120 3-source qkvr BF16 GEMV with PDL
- [#53774](https://github.com/sgl-project/sglang/pull/53774) [Test] hicache: Migrate Qwen3.5 accuracy evaluation to sgl-eval
- [#53769](https://github.com/sgl-project/sglang/pull/53769) [Fix] hicache: Stop storage workers before releasing host buffers
- [#52699](https://github.com/sgl-project/sglang/pull/52699) [Refactor] pd: Change PP staging counts only through KV manager methods, and add a PP prefill release E2E
- [#51857](https://github.com/sgl-project/sglang/pull/51857) [Perf] diffusion: Drop FLUX.2 packed QK fusion's static arch and head-count gates
- [#51466](https://github.com/sgl-project/sglang/pull/51466) [Fix] diffusion/flux2: Size multi-reference edits from the first reference image
- [#52877](https://github.com/sgl-project/sglang/pull/52877) [Fix] mxfp4: Pad the CUTLASS MoE weight buffers to whole mxfp4 blocks
- [#45520](https://github.com/sgl-project/sglang/pull/45520) [Fix] [NVIDIA] modelopt-nvfp4: Resolve the MoE runner once per layer, on the worker's GPU
- [#46614](https://github.com/sgl-project/sglang/pull/46614) [Refactor] pd: Extract NixlTransport behind the common Transport interface
- [#52863](https://github.com/sgl-project/sglang/pull/52863) [Feat] disaggregation: Support DSA cache layer splitting with NIXL
- [#52858](https://github.com/sgl-project/sglang/pull/52858) [Feat] disaggregation: Support page-sharded DSA KV transfers with NIXL
- [#53163](https://github.com/sgl-project/sglang/pull/53163) [Fix] qsa: Keep the sparse-attention scratch that CUDA graphs were captured with alive after a larger eager batch
- [#46631](https://github.com/sgl-project/sglang/pull/46631) [Perf] [NVIDIA] qsa: Share compressed-key reads across the four verify rows of a request
- [#53222](https://github.com/sgl-project/sglang/pull/53222) [Feat] [NPU] deepseek-v4.1: Share index KV across QLI and QSLI for Ascend A5 PD
- [#45337](https://github.com/sgl-project/sglang/pull/45337) [Feat] disaggregation: Support prefill_complete with a pipeline-parallel prefill and send its Success from the transfer worker
- [#51599](https://github.com/sgl-project/sglang/pull/51599) [Fix] spec: Keep the post-verify graphs' outputs out of the shared graph pool
- [#51623](https://github.com/sgl-project/sglang/pull/51623) [Fix] minimax-m3: Give the vision tower the `device` the DP encoder reads on an empty rank
- [#53704](https://github.com/sgl-project/sglang/pull/53704) [Feat] diffusion: Split the DiT across pipeline-parallel stages
- [#22731](https://github.com/sgl-project/sglang/pull/22731) [Test] asr: Add registered streaming transcription tests and share ASR test helpers
- [#53765](https://github.com/sgl-project/sglang/pull/53765) [Perf] diffusion: Fuse PixelUMM token RMSNorm on SM120
- [#49812](https://github.com/sgl-project/sglang/pull/49812) [Fix] [AMD] deterministic: Batch-invariant mHC pre for GLM-5.3 on ROCm
- [#46397](https://github.com/sgl-project/sglang/pull/46397) [Fix] [AMD] deterministic: Batch-invariant MiniMax sparse-attention decode
- [#53247](https://github.com/sgl-project/sglang/pull/53247) [Feat] diffusion/scheduler: Support per-request batching policies
- [#48932](https://github.com/sgl-project/sglang/pull/48932) [Feat] [Apple] mps: Size the Unlimited-OCR v2 KV pool in document windows and add an opt-in warmup
- [#53781](https://github.com/sgl-project/sglang/pull/53781) [CI] hicache: Set Qwen3.5 file-backend page size explicitly
- [#53398](https://github.com/sgl-project/sglang/pull/53398) [Feat] paged-experts: runners that sum the top-k outputs themselves
- [#37449](https://github.com/sgl-project/sglang/pull/37449) [Fix] multimodal: Redact media from loader errors
- [#53586](https://github.com/sgl-project/sglang/pull/53586) [Perf] mem_cache: Lease only the restore windows on Mooncake lookups
- [#45394](https://github.com/sgl-project/sglang/pull/45394) [Feat] diffusion/disaggregation: Add declarative stage deployments
- [#53501](https://github.com/sgl-project/sglang/pull/53501) [Perf] diffusion/magi2: Run the adapters on each rank's own rows
- [#43652](https://github.com/sgl-project/sglang/pull/43652) [Fix] diffusion: Reject unservable LLaDA-Image edits at request validation
- [#51564](https://github.com/sgl-project/sglang/pull/51564) [Fix] diffusion: Block arbitrary file writes via extra_sampling_params in /rollout/generate
- [#53731](https://github.com/sgl-project/sglang/pull/53731) [Feat] [NPU] affinity: Add planned per-process P-core CPU affinity
- [#50948](https://github.com/sgl-project/sglang/pull/50948) [Fix] mooncake: Report L3 bandwidth from the bytes each call moved
- [#52304](https://github.com/sgl-project/sglang/pull/52304) [Fix] awq: Match modules_to_not_convert against a fused layer's shards
- [#51146](https://github.com/sgl-project/sglang/pull/51146) [Perf] [NVIDIA] allreduce: Stop auto-enabling FlashInfer AllReduce Fusion on SM90
- [#52305](https://github.com/sgl-project/sglang/pull/52305) [Fix] compressed-tensors: Expand fused layers in the ignore list without a packed_modules_mapping
- [#50944](https://github.com/sgl-project/sglang/pull/50944) [Refactor] multimodal_gen: Share request-size alignment across sampling params (1/5: hook + Anima)
- [#50787](https://github.com/sgl-project/sglang/pull/50787) [Fix] jit: Correctness and host-check fixes across JIT CUDA kernels
- [#52115](https://github.com/sgl-project/sglang/pull/52115) [Fix] kimi-k3: Prepare the fused KDA decode kernel only on CUDA
- [#51449](https://github.com/sgl-project/sglang/pull/51449) [Fix] attention: Read the sliding-window tree mask at the window's columns in the unified extend kernel
- [#51285](https://github.com/sgl-project/sglang/pull/51285) [Fix] mamba: Use 64-bit chunk offsets in packed prefill
- [#51435](https://github.com/sgl-project/sglang/pull/51435) [Fix] diffusion: Load Kohya/musubi Qwen-Image and Z-Image LoRAs
- [#53321](https://github.com/sgl-project/sglang/pull/53321) [Feat] sgl-router: Answer a one-token PD request on prefill alone
- [#52996](https://github.com/sgl-project/sglang/pull/52996) [Refactor] grpc: Remove the deprecated sglang.runtime.v1 bridge
- [#48648](https://github.com/sgl-project/sglang/pull/48648) [Perf] [AMD] Qwen4-Exp/HC: Fuse decode-sized hyper-connection norm and inject into FlyDSL mix

#### 🐛 New Issues
- [#53766](https://github.com/sgl-project/sglang/issues/53766) [Bug] With --completion-template, /v1/completions requests without suffix get the literal text "None" inserted into the prompt 💬2
- [#53683](https://github.com/sgl-project/sglang/issues/53683) [Bug] hy_v4 `_topk` hard-depends on flashinfer JIT (needs nvcc) and blocks decode CUDA-graph capture on non-CUDA accelerators 💬2
- [#53747](https://github.com/sgl-project/sglang/issues/53747) [Bug] Benchmark client copies the full token ID list for every prefix-only request 💬1
- [#53767](https://github.com/sgl-project/sglang/issues/53767) [Bug] Hopper tiny BF16 GEMV accepts contiguous views with misaligned data pointers 💬1
- [#53741](https://github.com/sgl-project/sglang/issues/53741) [Bug] Gemma 4 Unified fails the pipeline-parallel capability check 💬1
- [#53813](https://github.com/sgl-project/sglang/issues/53813) [Bug] P2P access check (gpu_p2p_access_check) has no timeout: a hung peer copy leaves the server stuck forever and leaks unkillable probe workers
- [#53791](https://github.com/sgl-project/sglang/issues/53791) [Feature][NPU] Support MemFabric-backed Engram host offload on Ascend A3/A5
- [#53759](https://github.com/sgl-project/sglang/issues/53759) [Perf] Python detokenize handler rechecks and copies token IDs before decoding
- [#53750](https://github.com/sgl-project/sglang/issues/53750) [Bug] Gemma 4 Triton prefill treats video frame tokens as causal
- [#53749](https://github.com/sgl-project/sglang/issues/53749) [Perf] Decode KV offload copies the full prompt before checking whether a stride is ready
- [#53748](https://github.com/sgl-project/sglang/issues/53748) [Perf] Benchmark sampler builds and encodes the same text for every prefix-only request
- [#53739](https://github.com/sgl-project/sglang/issues/53739) [Feature] AWQ: Decide fused-layer precision from the checkpoint's tensor manifest instead of `packed_modules_mapping`
- [#53738](https://github.com/sgl-project/sglang/issues/53738) [Doc] benchmark_and_profiling.mdx documents --batch for sglang.benchmark.one_batch, but argparse rejects it as ambiguous
- [#53712](https://github.com/sgl-project/sglang/issues/53712) [Perf] hicache: copy-engine transfers for MiniMax-M3.1 host pool
- [#53698](https://github.com/sgl-project/sglang/issues/53698) [PD][RFC] Versioned wire format for the PD control plane
- [#53700](https://github.com/sgl-project/sglang/issues/53700) [Bug] _create_global_tcp_store can hang in broadcast_object_list when ranks disagree on allow_dynamic_membership / master_ip
- [#53694](https://github.com/sgl-project/sglang/issues/53694) [Feature] Evaluate opt-in BF16 GEMV support on L4 for EXAONE batch-1 decode
- [#53688](https://github.com/sgl-project/sglang/issues/53688) [CI] test_rust_server_startup fails on main: No prompt fits: max_req_input_len=-2 (context_len=4) since #53454

#### 🔒 Closed Issues
- [#33636](https://github.com/sgl-project/sglang/issues/33636) [NVIDIA] DeepSeek V4 Perf Tracking
- [#41539](https://github.com/sgl-project/sglang/issues/41539) [Bug] A worker whose launcher died during startup sends SIGQUIT to PID 1
- [#39467](https://github.com/sgl-project/sglang/issues/39467) [Tracking] Upstream remaining sglang-miles changes to main
- [#51096](https://github.com/sgl-project/sglang/issues/51096) [Bug] `extend_attention_fwd_unified` reads the wrong tree-mask bits on sliding-window layers
- [#51701](https://github.com/sgl-project/sglang/issues/51701) [Bug] Unvalidated URLs in multimodal_gen /v1/videos (video_path, input_reference/image_path, control_path) lead to SSRF
- [#41617](https://github.com/sgl-project/sglang/issues/41617) [Bug] --strip-thinking-cache + retraction: release_kv_cache frees KV slots the radix tree still owns (double free)
- [#51555](https://github.com/sgl-project/sglang/issues/51555) [Bug] Arbitrary Directory Creation and File Overwrite via `extra_sampling_params` in `POST /rollout/generate`
- [#41755](https://github.com/sgl-project/sglang/issues/41755) [Bug] `/abort_request`, requests with `n > 1` cannot be aborted and `abort_all` misses them while queued
- [#41748](https://github.com/sgl-project/sglang/issues/41748) [Bug] `/tokenize` reports `max_model_len` from the tokenizer config instead of the server's context length
- [#41747](https://github.com/sgl-project/sglang/issues/41747) [Bug] gpt-oss: `tool_choice: "required"` returns raw harmony control tokens as assistant content
- [#41653](https://github.com/sgl-project/sglang/issues/41653) [Bug][Simulator] SGLang Simulator cannot load hybrid GDN (qwen3_5) models: the CPU engine requires sgl_kernel CPU ops the CUDA wheel does not ship
- [#39532](https://github.com/sgl-project/sglang/issues/39532) [Tracking] Reduce multimodal frontend overhead
- [#41606](https://github.com/sgl-project/sglang/issues/41606) [Bug] SM120: block-FP8 linears ignore scale_fmt "ue8m0" for activations (cutlass path uses FP32 amax/448 scales)
- [#52482](https://github.com/sgl-project/sglang/issues/52482) [Bug] --radix-eviction-policy priority silently degrades to LRU without --enable-priority-scheduling
- [#52209](https://github.com/sgl-project/sglang/issues/52209) [Bug] compressed-tensors: models without `packed_modules_mapping` build ignored q/k/v and gate/up layers quantized, and the server answers garbage with no error (LFM2-MoE, GLM-4.5, DeepSeek-V3-style AWQ)
- [#52208](https://github.com/sgl-project/sglang/issues/52208) [Bug] AWQ: `modules_to_not_convert` never matches a fused layer, so Qwen3.5/3.6 AWQ attention is built quantized (load error on main, wrong output on v0.5.23)
- [#51109](https://github.com/sgl-project/sglang/issues/51109) [Bug] `mamba_chunk_scan_combined`: token offsets wrap in `_chunk_state_varlen_kernel` and `_chunk_scan_fwd_kernel` for >= 2^31 elements
- [#53688](https://github.com/sgl-project/sglang/issues/53688) [CI] test_rust_server_startup fails on main: No prompt fits: max_req_input_len=-2 (context_len=4) since #53454

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 136,520 · **Open issues:** 2,684 · **Last push:** 3h ago

In the last 24 hours, the llama.cpp project released several new versions, including b12843, which improved handling of the `--chunks` option in `llama-perplexity` with `--kl-divergence`, and b12842, which sped up tokenization of Unicode. Significant merged features included support for `CONV_TRANSPOSE_1D` in WebGPU (PR #32719) and enhancements to HIP's sum reduction operator (PR #32215). However, the day was not without complications as new issues emerged, including a performance regression on Vulkan with Gemma 4 (issue #33251) and another regression affecting the `--verbose-prompt` functionality in `llama-cli` (issue #33247).

#### 🚀 New Releases
- [b12843](https://github.com/ggml-org/llama.cpp/releases/tag/b12843) b12843
- [b12842](https://github.com/ggml-org/llama.cpp/releases/tag/b12842) b12842
- [b12840](https://github.com/ggml-org/llama.cpp/releases/tag/b12840) b12840
- [b12839](https://github.com/ggml-org/llama.cpp/releases/tag/b12839) b12839
- [b12835](https://github.com/ggml-org/llama.cpp/releases/tag/b12835) b12835
- [b12833](https://github.com/ggml-org/llama.cpp/releases/tag/b12833) b12833
- [b12832](https://github.com/ggml-org/llama.cpp/releases/tag/b12832) b12832
- [b12831](https://github.com/ggml-org/llama.cpp/releases/tag/b12831) b12831
- [b12830](https://github.com/ggml-org/llama.cpp/releases/tag/b12830) b12830
- [b12828](https://github.com/ggml-org/llama.cpp/releases/tag/b12828) b12828

#### ✅ Merged PRs
- [#32257](https://github.com/ggml-org/llama.cpp/pull/32257) Honor --chunks when using llama-perplexity with --kl-divergence
- [#33164](https://github.com/ggml-org/llama.cpp/pull/33164) unicode : speed up tokenization
- [#33259](https://github.com/ggml-org/llama.cpp/pull/33259) vendor : update cpp-httplib-0.68.0
- [#33217](https://github.com/ggml-org/llama.cpp/pull/33217) metal : keep ADD chain fusion independent of batch size
- [#32215](https://github.com/ggml-org/llama.cpp/pull/32215) HIP: implement a ddp path for sum reduction operator
- [#28815](https://github.com/ggml-org/llama.cpp/pull/28815) server tests : add small-test, a 95M multimodal fixture covering toolcalls, vision and MTP
- [#33157](https://github.com/ggml-org/llama.cpp/pull/33157) agents: rework, add instruction for writing human-facing messages
- [#32224](https://github.com/ggml-org/llama.cpp/pull/32224) HIP: few-row MMQ with WMMA for RDNA3.5
- [#32983](https://github.com/ggml-org/llama.cpp/pull/32983) TP: can assign data to single device
- [#33064](https://github.com/ggml-org/llama.cpp/pull/33064) CUDA: fix dp4a MMQ compiler hint for CUDA 13
- [#32719](https://github.com/ggml-org/llama.cpp/pull/32719) webgpu : add CONV_TRANSPOSE_1D support
- [#32151](https://github.com/ggml-org/llama.cpp/pull/32151) ggml : add CONCAT backward pass
- [#32253](https://github.com/ggml-org/llama.cpp/pull/32253) ggml-cpu(s390x): optimize s390x vector intrinsic
- [#32993](https://github.com/ggml-org/llama.cpp/pull/32993) chat : Allow K2 Horizon tool call during thought
- [#33238](https://github.com/ggml-org/llama.cpp/pull/33238) Fix CI: LOOP_CTRL tolerance on Vulkan and WebGPU
- [#33186](https://github.com/ggml-org/llama.cpp/pull/33186) model : expand Inkling 2 tau after embeddings
- [#32626](https://github.com/ggml-org/llama.cpp/pull/32626) CUDA: consistent ncols2 selection for mma FA

#### 🐛 New Issues
- [#33246](https://github.com/ggml-org/llama.cpp/issues/33246) Misc. bug: Regression on Gemma 4 QAT on Vulkan `bug-unconfirmed` 💬2
- [#33263](https://github.com/ggml-org/llama.cpp/issues/33263) Eval bug: Vulkan: Gemma 4 ffn_down_exps fall back to CPU since #28898 (scaled MUL_MAT_ID unsupported), 50-70% slower 💬2
- [#33247](https://github.com/ggml-org/llama.cpp/issues/33247) Misc. bug: llama-cli: ``--verbose-prompt`` does not work `enhancement` 💬2
- [#33251](https://github.com/ggml-org/llama.cpp/issues/33251) Misc. bug: Performance regression: Vulkan benchmark slowdown between b12359 and b12774 `bug-unconfirmed` 💬1
- [#33245](https://github.com/ggml-org/llama.cpp/issues/33245) Misc. bug: [Webui] with multiple tool calls in one turn, earlier calls show "interrupted" with no output after reload/switching chats `bug-unconfirmed` 💬2
- [#33242](https://github.com/ggml-org/llama.cpp/issues/33242) Compile bug: Qwen3.8 GGUF predict stream error on Apple Silicon M5 Max `bug-unconfirmed` 💬1
- [#33249](https://github.com/ggml-org/llama.cpp/issues/33249) Eval bug: a38695013 regresses Nemotron 3.5 Bolt 74B A9B 24GB prefill (7900 XTX Vulkan) `bug-unconfirmed` 💬1
- [#33253](https://github.com/ggml-org/llama.cpp/issues/33253) Compile bug: build issue GGML_NATIVE is being ignore for most platforms `bug-unconfirmed` 💬1
- [#33277](https://github.com/ggml-org/llama.cpp/issues/33277) Eval bug: ggml-hexagon: gemma-4-E2B aborts on QCS9075 (v73) with host buffers, buffer mapping fails (out of IOVA space)
- [#33276](https://github.com/ggml-org/llama.cpp/issues/33276) Eval bug: Vulkan flash attention output overflows f16 with long KV and large V (GGML_PREC_F32)
- [#33274](https://github.com/ggml-org/llama.cpp/issues/33274) Eval bug: Qwen3.8 27B crashes on startup with MTP and --split-mode tensor `bug-unconfirmed`
- [#33273](https://github.com/ggml-org/llama.cpp/issues/33273) Eval bug: CUDA assertion 'src1->nb[0] == sizeof(float)' failed in ssm-conv.cu when 1D conv weights are BF16
- [#33270](https://github.com/ggml-org/llama.cpp/issues/33270) Vulkan: MoE decode on RDNA4 is GPU-busy but uses only ~25% of memory bandwidth
- [#33261](https://github.com/ggml-org/llama.cpp/issues/33261) RFC: Add Q2_1 (2.50 bpw min/max) quantization type for KV cache `enhancement`
- [#33250](https://github.com/ggml-org/llama.cpp/issues/33250) Misc. bug: Performance regression: Vulkan benchmark slowdown between b12359 and b12774 `bug-unconfirmed`
- [#33241](https://github.com/ggml-org/llama.cpp/issues/33241) Vulkan: prefill at depth 20-40% slower on RX 7900 XTX (Windows) since #31323 (q_in_regs)
- [#33239](https://github.com/ggml-org/llama.cpp/issues/33239) Misc. bug: Potential denial of service in llama-server's multimodal audio path from uploaded WAV `bug-unconfirmed`

#### 🔒 Closed Issues
- [#24015](https://github.com/ggml-org/llama.cpp/issues/24015) Eval bug: ggml-backend-meta.cpp:541: GGML_ASSERT(src_ss[0].axis != GGML_BACKEND_SPLIT_AXIS_0) failed
- [#32760](https://github.com/ggml-org/llama.cpp/issues/32760) Misc. bug: /v1/realtime?intent=transcription not working for Qwen3-ASR
- [#33027](https://github.com/ggml-org/llama.cpp/issues/33027) Misc. bug: [SYCL] FLASH_ATTN_EXT segmentation fault
- [#32972](https://github.com/ggml-org/llama.cpp/issues/32972) Eval bug: K2-Horizon-MoVA-36B tool-calls during reasoning are not processed
- [#32264](https://github.com/ggml-org/llama.cpp/issues/32264) Feature Request: Honor --chunks when using llama-perplexity with --kl-divergence- #32257⁠
- [#33250](https://github.com/ggml-org/llama.cpp/issues/33250) Misc. bug: Performance regression: Vulkan benchmark slowdown between b12359 and b12774

### Ollama (`ollama/ollama`)

**Stars:** 188,430 · **Open issues:** 4,831 · **Last push:** 3h ago

On November 29, 2026, Ollama released version v0.40.20, which includes a bump to llama-server by contributor @pdevine, enhancing the system's performance and capabilities. Notable merged pull request #19992 updated the Go toolchain and dependencies, ensuring the environment is up-to-date for future development. Among the new issues reported, #19967 highlights a significant problem where thinking does not terminate on certain GSM8K problems, resulting in empty content even with maximum token allowance. This combination of upgrades and critical bug reports indicates an active development phase with ongoing refinements needed for optimal functionality.

#### 🚀 New Releases
- [v0.40.20-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.20-rc0) v0.40.20

#### ✅ Merged PRs
- [#19992](https://github.com/ollama/ollama/pull/19992) go: update toolchain and dependencies

#### 🐛 New Issues
- [#19967](https://github.com/ollama/ollama/issues/19967) gemma4:12b: thinking does not terminate on some GSM8K problems; `content` empty even at max_tokens 8192 (OpenAI API) 💬4
- [#19994](https://github.com/ollama/ollama/issues/19994) MLX: long conversations lose their restore points with free memory, because retention counts the live KV cache three times 💬1
- [#19989](https://github.com/ollama/ollama/issues/19989) Windows junction (symlink) model storage 💬1
- [#19972](https://github.com/ollama/ollama/issues/19972) Manifest fetch for a large model stays stuck across dozens of client retries; only a server restart unblocks it 💬1
- [#19978](https://github.com/ollama/ollama/issues/19978) Support for GigaChat4 `feature request` 💬1
- [#19976](https://github.com/ollama/ollama/issues/19976) hf.co/…:Q2_0 pulls the PQ2_0.gguf file when both exist (substring match) 💬1
- [#19985](https://github.com/ollama/ollama/issues/19985) inkling2 with `think: false` discards the model's effort-0 thought frame, so a small `num_predict` returns empty content
- [#19982](https://github.com/ollama/ollama/issues/19982) Website: Model search on ollama.com should rank title matches above description matches `bug`
- [#19975](https://github.com/ollama/ollama/issues/19975) [Bug]: Qwen3-Coder, OLMo3 and OLMo3-Think renderers drop later system messages from the prompt
- [#19973](https://github.com/ollama/ollama/issues/19973) install.sh: NVIDIA card without its driver plus AMD integrated graphics gets the ROCm bundle and no NVIDIA driver setup
- [#19971](https://github.com/ollama/ollama/issues/19971) Fixed 30 s GPU bootstrap discovery timeout silently falls back to CPU when libraries are cold on a network filesystem

#### 🔒 Closed Issues
- [#19771](https://github.com/ollama/ollama/issues/19771) HIGH CVE vulnerabilities reported in ollama gobinary

### LiteLLM (`BerriAI/litellm`)

**Stars:** 64,088 · **Open issues:** 5,602 · **Last push:** <1h ago

On November 29, 2026, LiteLLM released several new versions, including v1.113.0-dev.2, which refactored the typing of headers in the search and rerank validate_environment methods, and v1.112.0-rc.2, which backported critical fixes from previous pull requests to ensure stability. Notable merged features included the addition of an authenticated SDK Lens callback in PR #55012 and refinements to the gateway's functionality with fixes to pricing behavior in native messages as seen in PR #54954. Additionally, a new issue was reported regarding JSON providers sending extra parameters incorrectly as a literal in PR #54996, which requires attention for resolution. Overall, the day's changes focused on enhancing existing features and addressing critical bug fixes.

#### 🚀 New Releases
- [v1.113.0-dev.2](https://github.com/BerriAI/litellm/releases/tag/v1.113.0-dev.2) v1.113.0-dev.2
- [v1.112.0-rc.2](https://github.com/BerriAI/litellm/releases/tag/v1.112.0-rc.2) v1.112.0-rc.2
- [v1.111.1](https://github.com/BerriAI/litellm/releases/tag/v1.111.1) v1.111.1
- [v1.108.21](https://github.com/BerriAI/litellm/releases/tag/v1.108.21) 1.108.21 (LTS)

#### ✅ Merged PRs
- [#55016](https://github.com/BerriAI/litellm/pull/55016) fix(lens): omit default agent query filters so /v1/traces/agents stops returning 400
- [#54989](https://github.com/BerriAI/litellm/pull/54989) fix(gateway): charge a native stream its client or provider cut short, as python does
- [#55012](https://github.com/BerriAI/litellm/pull/55012) feat(lens): add authenticated SDK Lens callback
- [#54954](https://github.com/BerriAI/litellm/pull/54954) fix(gateway): price thinking and web search on the native messages route
- [#54617](https://github.com/BerriAI/litellm/pull/54617) feat(gateway): name a key's max budget in x-litellm-key-max-budget
- [#51473](https://github.com/BerriAI/litellm/pull/51473) fix(sso): complete Claude Code gateway and lite login sign-in when SSO is SAML
- [#55007](https://github.com/BerriAI/litellm/pull/55007) fix(auth): require allowed_passthrough_routes for /watsonx and /langfuse pass-through
- [#51248](https://github.com/BerriAI/litellm/pull/51248) feat(cli): list models alphabetically in lite models list
- [#55009](https://github.com/BerriAI/litellm/pull/55009) test(router): read stream usage across a minute change in the model_info limit parity test
- [#54891](https://github.com/BerriAI/litellm/pull/54891) ci(rust): give the rust-test job 45 minutes instead of 30
- [#55008](https://github.com/BerriAI/litellm/pull/55008) chore(release): backport #54092, #54111, #54112, #54202, #52923, #54246 and #54305 to rc/1.112.0
- [#53763](https://github.com/BerriAI/litellm/pull/53763) fix(proxy): commit team creation and related rows atomically
- [#53663](https://github.com/BerriAI/litellm/pull/53663) feat(mcp): read stored profile grants with auth permissions
- [#53671](https://github.com/BerriAI/litellm/pull/53671) feat(mcp): rotate stored profile credentials with the master key
- [#54274](https://github.com/BerriAI/litellm/pull/54274) fix(proxy): send the deployment's provider file id when an image edit names a LiteLLM file
- [#55005](https://github.com/BerriAI/litellm/pull/55005) test(ci): stop the rc version reader test depending on the repo's own version (backport #55004)
- [#55001](https://github.com/BerriAI/litellm/pull/55001) feat(ui): add Responses to model connection tests
- [#55004](https://github.com/BerriAI/litellm/pull/55004) test(ci): stop the rc version reader test depending on the repo's own version
- [#54922](https://github.com/BerriAI/litellm/pull/54922) test(ui): raise the async wait ceiling for the integration vitest tier
- [#55000](https://github.com/BerriAI/litellm/pull/55000) chore: bump versions on stable/1.111.x
- [#54941](https://github.com/BerriAI/litellm/pull/54941) feat(gateway): serve a deployment that names tags and log its calls under them
- [#54940](https://github.com/BerriAI/litellm/pull/54940) fix(gateway): tag a native call's spend log with its user agent
- [#54969](https://github.com/BerriAI/litellm/pull/54969) refactor(gateway): record the deployment each attempt ran on
- [#54987](https://github.com/BerriAI/litellm/pull/54987) fix(ui): keep badge text readable inside highlighted menu items
- [#54990](https://github.com/BerriAI/litellm/pull/54990) fix(proxy): stop writing spend-log rows for requests that fail authentication (backport #54608)
- [#54993](https://github.com/BerriAI/litellm/pull/54993) fix(proxy): stop writing spend-log rows for requests that fail authentication (backport #54608)
- [#54801](https://github.com/BerriAI/litellm/pull/54801) fix(dashscope): restore rerank billing
- [#54946](https://github.com/BerriAI/litellm/pull/54946) feat(gateway): price and serve claude on the bedrock_mantle provider natively
- [#54991](https://github.com/BerriAI/litellm/pull/54991) test(integration): use the calibrated case budget for harness child process timeouts
- [#54992](https://github.com/BerriAI/litellm/pull/54992) test(integration): wait for the request span before counting file usage counter spans
- [#54988](https://github.com/BerriAI/litellm/pull/54988) chore: bump LiteLLM to 1.108.21 on LTS
- [#54986](https://github.com/BerriAI/litellm/pull/54986) fix(proxy): stop writing spend-log rows for requests that fail authentication (backport #54608)
- [#54526](https://github.com/BerriAI/litellm/pull/54526) fix(proxy): honor disable_spend_logs from db config and on redis replay
- [#54985](https://github.com/BerriAI/litellm/pull/54985) ci(fips): scan the FIPS image's venv for unreviewed native binaries on pull requests
- [#54952](https://github.com/BerriAI/litellm/pull/54952) feat(lens): forward virtual key alias and user email with Lens traces
- [#54311](https://github.com/BerriAI/litellm/pull/54311) feat(proxy): per-key and per-team model ITPM/OTPM limits in the v3 rate limiter
- [#54956](https://github.com/BerriAI/litellm/pull/54956) style(gateway): make rust-lint pass on main again
- [#54487](https://github.com/BerriAI/litellm/pull/54487) fix(mcp): cache and bound resource owner discovery on the aggregate endpoint
- [#54963](https://github.com/BerriAI/litellm/pull/54963) feat(gateway): send the response cost headers on a served call
- [#54876](https://github.com/BerriAI/litellm/pull/54876) feat(gateway): carry an end user's plain columns on its record and refuse the unserved ones in admit
- [#54875](https://github.com/BerriAI/litellm/pull/54875) feat(gateway): read a key's project natively and refuse its unserved columns in admit
- [#54874](https://github.com/BerriAI/litellm/pull/54874) feat(gateway): read a virtual key's owner natively and refuse its unserved columns in admit
- [#54873](https://github.com/BerriAI/litellm/pull/54873) feat(gateway): read a team's metadata through the key's allowlist and refuse its limits and priority in admit
- [#54869](https://github.com/BerriAI/litellm/pull/54869) feat(gateway): carry a team's plain columns on its record and refuse the unserved ones in admit
- [#54778](https://github.com/BerriAI/litellm/pull/54778) feat(gateway): read a key's team through auth-store
- [#54826](https://github.com/BerriAI/litellm/pull/54826) feat(gateway): read the end user a body names and serve an unrestricted one natively
- [#54818](https://github.com/BerriAI/litellm/pull/54818) fix(gateway): send a request that names an end user in metadata.user_id to Python
- [#54625](https://github.com/BerriAI/litellm/pull/54625) feat(gateway): serve budgeted keys on the Rust gateway
- [#54622](https://github.com/BerriAI/litellm/pull/54622) feat(gateway): check a native caller's budgets before the limiter counts it
- [#54619](https://github.com/BerriAI/litellm/pull/54619) feat(gateway): read budget counters through a spend reader with row floors
- [#54615](https://github.com/BerriAI/litellm/pull/54615) feat(gateway): accept general_settings.disable_budget_reservation
- [#54614](https://github.com/BerriAI/litellm/pull/54614) feat(gateway): stamp what a caller belongs to on its spend log
- [#54609](https://github.com/BerriAI/litellm/pull/54609) feat(gateway): plan a caller's budget counters from Belongs
- [#54605](https://github.com/BerriAI/litellm/pull/54605) feat(gateway): read the limiter's and model capacity's caller from Belongs
- [#54949](https://github.com/BerriAI/litellm/pull/54949) chore: bump litellm-enterprise 0.1.90 -> 0.1.91, litellm-proxy-extras 0.4.122 -> 0.4.123
- [#54513](https://github.com/BerriAI/litellm/pull/54513) feat(otel): group service spans by background job run
- [#54613](https://github.com/BerriAI/litellm/pull/54613) feat(gateway): serve claude on vertex ai, bedrock and mantle natively
- [#54612](https://github.com/BerriAI/litellm/pull/54612) feat(gateway): drain a bedrock invoke stream after its client leaves, as python does
- [#54611](https://github.com/BerriAI/litellm/pull/54611) feat(gateway): resolve bedrock and vertex credentials without an api key
- [#54610](https://github.com/BerriAI/litellm/pull/54610) fix(gateway): send messages models python translates to python
- [#54921](https://github.com/BerriAI/litellm/pull/54921) feat(redis-stores): flush_local on every native store so a test harness can reset a live process

#### 🐛 New Issues
- [#54996](https://github.com/BerriAI/litellm/issues/54996) [Bug]: JSON openai_like providers send embedding extra params as a literal extra_body key `llm translation` 💬1
- [#54967](https://github.com/BerriAI/litellm/issues/54967) [Bug]: nvidia_nim drops max_retries, so a failed call is sent three times `bug` `llm translation` 💬1
- [#54951](https://github.com/BerriAI/litellm/issues/54951) [Bug]: 1.111.0 proxy with DB fails to start on prisma 0.15 (No module named 'prisma.builder') — please backport #54416 to 1.111.x `bug` `llm translation` 💬1
- [#55018](https://github.com/BerriAI/litellm/issues/55018) build(docker): since v1.111.0 the "slimming" layer copies the whole /app venv — image grows 420 MB → 675 MB (compressed)
- [#54977](https://github.com/BerriAI/litellm/issues/54977) [Feature]: ollama_chat: support logprobs and top_logprobs (Ollama supports them since v0.12.11) `llm translation`
- [#54968](https://github.com/BerriAI/litellm/issues/54968) [Bug]: A model_group_alias target that is also the first fallback is called twice `bug` `llm translation`

#### 🔒 Closed Issues
- [#42689](https://github.com/BerriAI/litellm/issues/42689) [Bug]: Every failed auth with an unknown key writes its own spend rows, so an unauthenticated client decides how large the usage tables grow
- [#35789](https://github.com/BerriAI/litellm/issues/35789) [Bug]: Expired UI session tokens pollute SpendLogs — dashboard info-route 401s are recorded as failed LLM requests
- [#37987](https://github.com/BerriAI/litellm/issues/37987) [Bug]: GCP Terraform deployment fails under compute.managed.requireOsConfig without project metadata
- [#44274](https://github.com/BerriAI/litellm/issues/44274) [Bug]: Generic OTLP span events are decoded but silently dropped before ClickHouse storage
- [#37474](https://github.com/BerriAI/litellm/issues/37474) Responses API transformer strips cache_control unconditionally, unlike Chat Completions' custom-endpoint carve-out
- [#37925](https://github.com/BerriAI/litellm/issues/37925) [Bug]: Custom pass_through_endpoints prefixes for a non-default Anthropic-compatible host can never work for file uploads — no prefix satisfies both route precedence and custom_llm_provider resolution
- [#54592](https://github.com/BerriAI/litellm/issues/54592) [Bug]: Dashboard Lens sidebar tab shows installation instructions although GET /lens/service reports connected: true (v1.111.0, Lens 0.4.0)
- [#54802](https://github.com/BerriAI/litellm/issues/54802) [Bug]: Bundled Lens UI calls Lens 0.2 paths; Lens 0.3+ serves them under /lens/admin, so the dashboard gets 404s
- [#45182](https://github.com/BerriAI/litellm/issues/45182) [Feature]: Preserve and expose generic OTLP LogRecords in Lens independently of harness-specific conversation adapters
- [#37989](https://github.com/BerriAI/litellm/issues/37989) [Bug]: Vertex AI Gemini 3.7 Flash defaults to unsupported us-central1 location
- [#37990](https://github.com/BerriAI/litellm/issues/37990) [Feature]: Update GCP Terraform example to Gemini 3.7 Flash
- [#38008](https://github.com/BerriAI/litellm/issues/38008) [Bug]: OpenAI→A2A chat-completions bridge ignores the agent's registered agent type — the pydantic_ai_agents provider that would fix fasta2a/Pydantic AI agents is unreachable
- [#38026](https://github.com/BerriAI/litellm/issues/38026) Export llm_as_a_judge `eval_information` as a portable EvalPort ResultSet
- [#54730](https://github.com/BerriAI/litellm/issues/54730) [Bug]: Badge text disappears when a dropdown menu item is hovered or focused
- [#53855](https://github.com/BerriAI/litellm/issues/53855) [Feature]: Per-key and per-team model ITPM/OTPM limits (provider-shaped token accounting)

### Unsloth (`unslothai/unsloth`)

**Stars:** 80,447 · **Open issues:** 611 · **Last push:** <1h ago

On November 29, 2026, there were no new releases for Unsloth, but several important pull requests were merged, enhancing various features and fixing critical issues. Notably, PR #20218 introduced QAT + LoRA improvements for default training of merged weights, while #20234 aimed to refine the QAT fp8 process by preventing gradient rounding errors. Significant bug fixes included #20170, which ensures GGUF DiT weights remain dense on MPS when host RAM allows. Among new issues, #20237 proposed adding LaTeX support for formatted previews, highlighting ongoing efforts to enhance user functionality.

#### ✅ Merged PRs
- [#20241](https://github.com/unslothai/unsloth/pull/20241) Kaggle T4 CI: name failing payloads in the status (it said ?, ?, ?); a private inflight registry per test
- [#20218](https://github.com/unslothai/unsloth/pull/20218) QAT + LoRA: train the merged weight Q(W + s * B @ A) by default so the quantized export is the trained model
- [#20211](https://github.com/unslothai/unsloth/pull/20211) Decode graphs: drop finished rows from the decode batch of non-vLLM rollouts
- [#20239](https://github.com/unslothai/unsloth/pull/20239) lora_dtype = torch.bfloat16: keep float32 adapters on a float16 model
- [#20234](https://github.com/unslothai/unsloth/pull/20234) QAT fp8: stop the fake quantizer from rounding its gradient to float8
- [#20229](https://github.com/unslothai/unsloth/pull/20229) bf16 stochastic rounding: engage for HF Trainer adamw_torch_8bit / adamw_torch_4bit
- [#20132](https://github.com/unslothai/unsloth/pull/20132) FSDP2 QLoRA: shard the bnb 4-bit absmax with its packed bytes
- [#20230](https://github.com/unslothai/unsloth/pull/20230) offload_layers layer-major: refuse Inkling-2's block attention residuals up front instead of aborting a window
- [#20170](https://github.com/unslothai/unsloth/pull/20170) Studio Mac: keep GGUF DiT weights dense on MPS where host RAM allows (1.2-1.7x per image, bit-identical)
- [#20236](https://github.com/unslothai/unsloth/pull/20236) Tests: torchao staging test's fake PeftModel has modules() (4 IDs red on main since #20150)
- [#20235](https://github.com/unslothai/unsloth/pull/20235) Studio diffusion: re-record a resident CUDA graph after offload hooks move its weights (Qwen-2.1 16 GB warm-home crash / NaN)
- [#20189](https://github.com/unslothai/unsloth/pull/20189) MoE: keep Unsloth's offloaded gradient checkpointing until the router aux loss is requested
- [#20200](https://github.com/unslothai/unsloth/pull/20200) MoE load logger: expert parallel rank load, dead experts, raw count dump
- [#20222](https://github.com/unslothai/unsloth/pull/20222) Tests: merged QAT-LoRA NVFP4 / MXFP8 forward test skips on ROCm (gfx1151 reports capability 11.5)
- [#20226](https://github.com/unslothai/unsloth/pull/20226) Tests: CUDA build fakes also clear the +rocm version tag (13 IDs red on ROCm wheels)
- [#20233](https://github.com/unslothai/unsloth/pull/20233) Studio LTX-2.x: STG per-head gates in ltx-core order (perturbed rows return the ungated value projection)
- [#20202](https://github.com/unslothai/unsloth/pull/20202) Ulysses context parallelism: pad heads that do not split over cp (Phi-4 at cp 4 / 8, any model at cp 3 / 6)
- [#20203](https://github.com/unslothai/unsloth/pull/20203) Expert parallel: read only each rank's experts of a gguf_packed GGUF at load
- [#20228](https://github.com/unslothai/unsloth/pull/20228) bf16 stochastic rounding: pass OFFSET in the multi-tensor probe, which turned the path off on every GPU
- [#20220](https://github.com/unslothai/unsloth/pull/20220) Decode CUDA graphs: one capture stream per captured step, so dropping a batch size's graph keeps the kept graph's cuBLAS workspace
- [#20143](https://github.com/unslothai/unsloth/pull/20143) FP4 on-the-fly bases: pick the MXFP4 shared exponent by squared error, faster NVFP4 4over6 pick
- [#20221](https://github.com/unslothai/unsloth/pull/20221) Studio images: park the VAE on the host during a 16 GB Qwen-Image edit so the next text-to-image stays at warm speed
- [#20224](https://github.com/unslothai/unsloth/pull/20224) Studio ROCm: race the RDNA W8A8 int8 GEMM tile per shape on gfx1151 Linux (Qwen-Image-2.1 W8A8 1.072x, bit-identical)
- [#20158](https://github.com/unslothai/unsloth/pull/20158) offload_layers: layer-major gradient accumulation for every model (MoE, dropout, VLMs, hybrid decoders)
- [#20223](https://github.com/unslothai/unsloth/pull/20223) Studio MiniMax-H3 video: 2-step INT8 attention exact start on every card (was 4), re-gated at n=12 on L4 / A100 / RTX PRO 6000
- [#20165](https://github.com/unslothai/unsloth/pull/20165) bf16 stochastic rounding: one AdamW launch per device and gradient dtype instead of per weight
- [#20146](https://github.com/unslothai/unsloth/pull/20146) bf16 LoRA adapters: stochastic rounding coverage tests and get_peft_model(lora_dtype = torch.bfloat16)
- [#20219](https://github.com/unslothai/unsloth/pull/20219) Studio video: LTX-2.5 dev STG pass reuses the CFG call's shared prefix (0.836x clip time on A100-80)
- [#20164](https://github.com/unslothai/unsloth/pull/20164) Optimizer state offload: keep spare GPU memory's worth of state on the GPU, stage the largest weights in element ranges
- [#20215](https://github.com/unslothai/unsloth/pull/20215) Windows CPU training: keep freed step buffers committed across steps (mimalloc purge delay, set before torch loads)
- [#20212](https://github.com/unslothai/unsloth/pull/20212) Score OPD teachers from hidden states through the fused head
- [#20198](https://github.com/unslothai/unsloth/pull/20198) UNSLOTH_PARALLEL=auto: DDP + offload_layers instead of sharded FSDP2 for a LoRA load slightly over one PCIe GPU
- [#20213](https://github.com/unslothai/unsloth/pull/20213) Studio int8 tests: reset every _CUT_* dict from the module, not a hand list (TMA tests red after the defer tests since #20201)
- [#20209](https://github.com/unslothai/unsloth/pull/20209) Repo lints: 8-bit Adam constexpr comments and fp_fusion exemption (red on main since #20126)
- [#20208](https://github.com/unslothai/unsloth/pull/20208) Tests: first-update bound for the bf16 exact-clip FSDP2 check, fp32 delta rounding in the packed MoE merge check
- [#20210](https://github.com/unslothai/unsloth/pull/20210) CI guards: Distributed CPU CI triggers on the MoE export sibling; rank zygote test takes the shared rendezvous port
- [#20201](https://github.com/unslothai/unsloth/pull/20201) Studio int8: keep a CUTLASS race winner only if a sustained whole step also wins (power-capped cards)
- [#20197](https://github.com/unslothai/unsloth/pull/20197) Auto-fit armed() drops the measured norm on abort; core bnb sync patch honours UNSLOTH_BNB_OPTIMIZER_SYNC
- [#20206](https://github.com/unslothai/unsloth/pull/20206) Studio video: recalibrate MiniMax-H3's per-request memory from measured peaks (24 GB renders 1344x768x345)
- [#20205](https://github.com/unslothai/unsloth/pull/20205) Studio: credit the cached allocator pool against an idle image model's headroom when pricing a load beside it
- [#20199](https://github.com/unslothai/unsloth/pull/20199) Studio video: LTX-2.5 dev fused guidance on Auto (one 4-row DiT call per step, 1.21x on A100 resident)
- [#20204](https://github.com/unslothai/unsloth/pull/20204) RL end-of-turn stop: import the two TRL trainer modules by name (risky-loader lint red since #20181)
- [#20196](https://github.com/unslothai/unsloth/pull/20196) Studio ROCm: a gfx1151 load that will never compile runs eager instead of off when no speed mode is set
- [#20195](https://github.com/unslothai/unsloth/pull/20195) Studio images: race batch size 3, and seeded requests join at sizes measured seeded-exact
- [#20183](https://github.com/unslothai/unsloth/pull/20183) Studio LoRA: refuse files that attach nothing, load Kohya H3 / FLUX.3 / musubi Qwen-2.1 names, guard alpha
- [#20194](https://github.com/unslothai/unsloth/pull/20194) Video VAE per-tap tests: pin the torch rule each one tests (red on torch >= 2.14 since #20110)
- [#20192](https://github.com/unslothai/unsloth/pull/20192) Studio tests: per-tap VAE tests pass on torch 2.14 and 2.15
- [#20181](https://github.com/unslothai/unsloth/pull/20181) GRPO / RLOO: stop rollouts on the chat template's end-of-turn token on TRL <= 1.19
- [#20182](https://github.com/unslothai/unsloth/pull/20182) Studio tests: replay the external tester's per-card decisions and a clock-droop race model
- [#20190](https://github.com/unslothai/unsloth/pull/20190) Studio ROCm: MiniMax-H3 video VAE decode on the Triton fast path on gfx1151 (1.19x Linux, 1.14-1.32x Windows)
- [#20180](https://github.com/unslothai/unsloth/pull/20180) Tensor parallel: import-light router aux helpers, upcast bf16-stored frozen projections (CPU CI after #20160)
- [#20173](https://github.com/unslothai/unsloth/pull/20173) bf16 stochastic rounding for torchao adamw_torch_8bit / adamw_torch_4bit
- [#20188](https://github.com/unslothai/unsloth/pull/20188) Bind Unsloth's default NCCL process group to the rank's GPU on torch 2.8 to 2.14
- [#20175](https://github.com/unslothai/unsloth/pull/20175) Tensor parallel: replicated MoE output sync as a native-dtype broadcast
- [#20174](https://github.com/unslothai/unsloth/pull/20174) Expert parallel: shard gguf_packed MoE expert stacks (empty per-expert scale)
- [#20187](https://github.com/unslothai/unsloth/pull/20187) Studio video: free the replaced pipeline's memory when a load replaces a resident MiniMax-H3 (2.0x faster renders on 52 GB hosts)
- [#20178](https://github.com/unslothai/unsloth/pull/20178) Studio video: fused q/k RMSNorm + split RoPE for LTX-2.x attention (denoise -4.3% A100)
- [#20169](https://github.com/unslothai/unsloth/pull/20169) Rank zygote: re-execute a rank before its first process group, never after (gloo-ep-2 hang)
- [#20185](https://github.com/unslothai/unsloth/pull/20185) FSDP2 in-backward bf16 exact clip test: compare the first clipped update, not the amplified last loss
- [#20177](https://github.com/unslothai/unsloth/pull/20177) Ulysses DeepSeek CP: score each query chunk only against the keys it can attend to
- [#20176](https://github.com/unslothai/unsloth/pull/20176) Ulysses DeepSeek-V4 CP: read compressor positions from the step instead of a version-keyed gather cache
- [#20157](https://github.com/unslothai/unsloth/pull/20157) QAT: fake quantize packed MoE expert stacks (rounded once when frozen), count them as engaged
- [#20172](https://github.com/unslothai/unsloth/pull/20172) Auto-fit in-backward optimizer: an exception inside a step leaves the next step clean
- [#19473](https://github.com/unslothai/unsloth/pull/19473) Studio Translate: preserve cue boundaries in CR-delimited WebVTT files
- [#20168](https://github.com/unslothai/unsloth/pull/20168) auto_fit: version-gated FSDP2 tier, clip retry outside the except, fail a failed rank agreement
- [#20167](https://github.com/unslothai/unsloth/pull/20167) ROCm gates: route the remaining bare torch.version.hip reads through is_rocm_torch
- [#20126](https://github.com/unslothai/unsloth/pull/20126) bitsandbytes stand-in: real 8-bit Adam / AdamW state on Triton kernels
- [#20160](https://github.com/unslothai/unsloth/pull/20160) Tensor parallel: count the MoE router aux loss once per dp replica, not tp times
- [#17451](https://github.com/unslothai/unsloth/pull/17451) Studio: keep fine-tuned and third-party decision models out of chat
- [#20150](https://github.com/unslothai/unsloth/pull/20150) QAT-LoRA: opt-in merged mode that trains Q(W + s * B @ A) so the quantized export is the trained model
- [#20166](https://github.com/unslothai/unsloth/pull/20166) Studio video: batch the one-stage LTX-2.5 recipe on Auto like two stages
- [#20159](https://github.com/unslothai/unsloth/pull/20159) Studio: MiniMax-H3-Image picks its batched forward per card and size from a measured race (1.11x at 1024 on RTX PRO 6000, rows bit-identical)
- [#20149](https://github.com/unslothai/unsloth/pull/20149) Studio: apply unfolded diffusion LoRAs with one addmm per layer (6-9% faster per step on GGUF and bf16, matches an fp32 reference)
- [#20162](https://github.com/unslothai/unsloth/pull/20162) Studio: load the hosted FLUX.3 Klein text encoder for unsloth/flux-3-image-klein-base
- [#20163](https://github.com/unslothai/unsloth/pull/20163) Studio: price a cold load of the retired FLUX.3 Klein full copies
- [#14140](https://github.com/unslothai/unsloth/pull/14140) Studio: forward images to a Decision API connection that declares it reads them
- [#14104](https://github.com/unslothai/unsloth/pull/14104) Studio: pin custom folder, LM Studio and ./models rows in the Model Hub
- [#19614](https://github.com/unslothai/unsloth/pull/19614) Studio: offer client tools beside Unsloth tools in the GGUF tool loop
- [#14949](https://github.com/unslothai/unsloth/pull/14949) head_dim 512 attention: opt-in route on ROCm gfx906
- [#19998](https://github.com/unslothai/unsloth/pull/19998) Studio Translate: optionally keep original names next to their translation
- [#16115](https://github.com/unslothai/unsloth/pull/16115) Studio: validate streamed pre-tokenized input IDs against vocabulary
- [#19914](https://github.com/unslothai/unsloth/pull/19914) Studio: retry MCP tools/call after Mcp-Param header mismatch
- [#19855](https://github.com/unslothai/unsloth/pull/19855) Studio: make the sandbox file size limit a setting and name it when a call hits it
- [#18954](https://github.com/unslothai/unsloth/pull/18954) GGUF export: reject a bad quant name, or an IQ quant without an imatrix, before the 16-bit merge
- [#14742](https://github.com/unslothai/unsloth/pull/14742) Cross entropy: cap num_warps at 1024 threads per block on wave64 AMD
- [#19781](https://github.com/unslothai/unsloth/pull/19781) Warn that Unity, Unreal and Godot MCP run outside Studio's sandbox
- [#19595](https://github.com/unslothai/unsloth/pull/19595) Desktop: keep a restored window on screen after a resolution change
- [#20145](https://github.com/unslothai/unsloth/pull/20145) Studio images: admit cross-request batching per card from re-gated quality verdicts (FLUX.3 klein, Anima, SDXL seeded rows)
- [#15300](https://github.com/unslothai/unsloth/pull/15300) Studio: open the finished chat when a reply notification is clicked
- [#14292](https://github.com/unslothai/unsloth/pull/14292) Studio: let remote users link server source folders
- [#20156](https://github.com/unslothai/unsloth/pull/20156) CI: a crashed xdist worker fails the step and names the test instead of wedging it
- [#20142](https://github.com/unslothai/unsloth/pull/20142) Tests: one short CPU suite pinning gradient accumulation and updates under every parallel mode
- [#20147](https://github.com/unslothai/unsloth/pull/20147) Distributed CPU CI: drop the pip cache, node and ruff-unsloth steps no shard uses
- [#20154](https://github.com/unslothai/unsloth/pull/20154) Distributed CPU CI: do not install sentence-transformers
- [#20152](https://github.com/unslothai/unsloth/pull/20152) Distributed CPU CI: trigger on the sibling test module the gguf_packed gloo suite imports
- [#20148](https://github.com/unslothai/unsloth/pull/20148) Studio: FLUX.3 Klein Base keeps the shared image prefix when every offload group is resident (12 GB budget 9.3% faster per step, byte-identical)
- [#20138](https://github.com/unslothai/unsloth/pull/20138) NF4 GEMV on ROCm: one row per program above 4 decode rows
- [#20100](https://github.com/unslothai/unsloth/pull/20100) Tests: pin the packed GGUF MoE merged_16bit and GGUF export round trip
- [#20119](https://github.com/unslothai/unsloth/pull/20119) Multi-GPU with gguf_packed: balanced pipeline splits, named GGUF refusals, auto never picks a refused route
- [#20098](https://github.com/unslothai/unsloth/pull/20098) GGUF: refuse fast_inference with a gguf_file and gguf_packed on the CPU backend instead of dropping them
- [#20140](https://github.com/unslothai/unsloth/pull/20140) Studio: keep Wan2.2 T2V-A14B Auto on bf16 where the experts stay resident and fit host RAM (hosted INT8 fails the video quality bar)
- [#20144](https://github.com/unslothai/unsloth/pull/20144) Setup self-rerun Pester test: match the ASCII section marker (red on main since #19976)
- [#20134](https://github.com/unslothai/unsloth/pull/20134) Studio: Ideogram 4 fp8 loads on 53 GB hosts instead of being OOM-killed (fp8-stored DiTs when the widened load does not fit)
- [#20141](https://github.com/unslothai/unsloth/pull/20141) FSDP2 CPU thread sizing: read the sysfs SMT flag as utf-8 (red on main since #20125)
- [#20135](https://github.com/unslothai/unsloth/pull/20135) Studio: let HiDream image requests batch across users again (batched drift is batch-size numerics, not cross-row)
- [#20136](https://github.com/unslothai/unsloth/pull/20136) precision: measured gates for fp8_blockwise and mxfp8_grouped
- [#20108](https://github.com/unslothai/unsloth/pull/20108) Auto-fit full finetuning: step the optimizer inside backward under FSDP2
- [#20137](https://github.com/unslothai/unsloth/pull/20137) Images liveness test: wait for a known PNG count instead of one derived from a racy hold read
- [#20125](https://github.com/unslothai/unsloth/pull/20125) FSDP2 CPU offload: size the optimizer step's CPU threads under torchrun
- [#20133](https://github.com/unslothai/unsloth/pull/20133) bf16 stochastic rounding for trained bfloat16 weights under LoRA (embed_tokens / lm_head)
- [#20110](https://github.com/unslothai/unsloth/pull/20110) Studio video on Mac: run video VAE Conv3d as per-tap Conv2d on MPS for torch < 2.14 (3.6x Wan VAE decode)
- [#20131](https://github.com/unslothai/unsloth/pull/20131) Diffusion fast-load tests: pass on Windows and macOS (POSIX path comparisons, stand-in residency map)
- [#20130](https://github.com/unslothai/unsloth/pull/20130) Loader tests: follow the bitsandbytes stand-in checks from #20096 (44 red on main)
- [#20129](https://github.com/unslothai/unsloth/pull/20129) gguf_packed zoo-bias test: skip on has_real_cuda() (red on main since #20120)
- [#20127](https://github.com/unslothai/unsloth/pull/20127) Auto-fit BatchNorm restore test: drop the bias before BatchNorm so the comparison stops depending on CPU kernels
- [#20117](https://github.com/unslothai/unsloth/pull/20117) Studio diffusion multi-GPU: use mixed cards where each placement runs, and report every one-card fallback
- [#20116](https://github.com/unslothai/unsloth/pull/20116) Studio: start the VAE prebuild child on the process-lifetime thread so it outlives the load (first decode 4.0 to 0.4 s)
- [#20112](https://github.com/unslothai/unsloth/pull/20112) int8 LoRA base on A100 / L4: skip Triton 3.8's sm_8x prefetch split (0.2x to 1.5x bf16 GEMMs), open the sm80 / sm89 gates
- [#20099](https://github.com/unslothai/unsloth/pull/20099) Studio: fix multi-GPU dataset-map hangs and sharded full finetuning
- [#20096](https://github.com/unslothai/unsloth/pull/20096) 4bit QLoRA without bitsandbytes: Unsloth NF4 stand-in package
- [#20105](https://github.com/unslothai/unsloth/pull/20105) Studio: keep HiDream image requests out of cross-request batching until a G2c passes
- [#20120](https://github.com/unslothai/unsloth/pull/20120) gguf_packed: exports after merge_adapter() and float32 merges write the true base, recompute flag safe across threads
- [#20114](https://github.com/unslothai/unsloth/pull/20114) bf16 stochastic rounding: a bitsandbytes optimizer built before accelerate's FSDP2 prepare steps its DTensor shards
- [#20118](https://github.com/unslothai/unsloth/pull/20118) TP offload gloo test: give the fake offloader load_on_host and guard its contract (red on main since #20026)
- [#20113](https://github.com/unslothai/unsloth/pull/20113) NF4 GEMV: keep a dynamic decode batch symbolic under torch.compile
- [#20111](https://github.com/unslothai/unsloth/pull/20111) MultiLoRA MoE: grouped mode only where Zoo routes LoRA GEMMs to Triton
- [#20109](https://github.com/unslothai/unsloth/pull/20109) On-the-fly FP4 loads: save a supplied state dict as given, initialize missing weights before quantizing, finite scales for tiny tensors
- [#20107](https://github.com/unslothai/unsloth/pull/20107) Compiled blocks: a wrapped OOM in the C++ wrapper probe no longer keeps the Python wrapper for good
- [#20103](https://github.com/unslothai/unsloth/pull/20103) Studio MLX images: opt-in M5 Int8 Prefill for the Z-Image DiT (1.09x per image)
- [#20101](https://github.com/unslothai/unsloth/pull/20101) FastModel decode graphs: release the graphs and their StaticCache for the training step by default
- [#20097](https://github.com/unslothai/unsloth/pull/20097) Studio: load BF16 GGUF tensors as bfloat16 in the mapped GGUF loader
- [#20102](https://github.com/unslothai/unsloth/pull/20102) Auto-fit full finetuning: clip by the global gradient norm inside backward
- [#20094](https://github.com/unslothai/unsloth/pull/20094) Studio: live denoise preview for MiniMax-H3 video (fitted latent map, no slowdown, bit-identical output)
- [#20081](https://github.com/unslothai/unsloth/pull/20081) Studio: live denoise previews do no work unless a visible page is watching the render

#### 🐛 New Issues
- [#20237](https://github.com/unslothai/unsloth/issues/20237) [Feature] LaTeX Support for Formatted Preview `feature request` 💬1
- [#20193](https://github.com/unslothai/unsloth/issues/20193) [Feature] native desktop support for arch in the form of tar.gz or somthing `feature request` 💬1
- [#20214](https://github.com/unslothai/unsloth/issues/20214) [Feature] Role-based access control (RBAC) / granular permissions for managed accounts, including MCP `feature request` 💬1
- [#20104](https://github.com/unslothai/unsloth/issues/20104) [Bug] Xcode MCP connection failed `feature request` `bug` 💬1
- [#20240](https://github.com/unslothai/unsloth/issues/20240) [Feature] Restart button for LAN/Remote access, and refresh addresses when a VPN connects after boot `feature request`
- [#20153](https://github.com/unslothai/unsloth/issues/20153) [Feature] Backup / Move & Restore functionality `feature request`
- [#20161](https://github.com/unslothai/unsloth/issues/20161) [Feature] Let each user, including managed users, choose the folder for their chat projects `feature request`
- [#20155](https://github.com/unslothai/unsloth/issues/20155) [Bug] Native chat image swap is unreachable from the Studio UI when no image model is loaded `feature request` `bug`
- [#20106](https://github.com/unslothai/unsloth/issues/20106) [Bug] InBackwardOptimizer.step() / _step_params() leaves _done populated on exception, bricking subsequent backward passes with spurious RuntimeError

#### 🔒 Closed Issues
- [#19309](https://github.com/unslothai/unsloth/issues/19309) [Bug] Incorrect loading into unified memory on Ryzen 8700G & Radeon 780M #2
- [#19346](https://github.com/unslothai/unsloth/issues/19346) [Bug] chat banner empty
- [#19438](https://github.com/unslothai/unsloth/issues/19438) CSM-1B TTS notebook: every training clip ends with an off-distribution Mimi frame (pad audio to 1920 samples)
- [#20104](https://github.com/unslothai/unsloth/issues/20104) [Bug] Xcode MCP connection failed
- [#19472](https://github.com/unslothai/unsloth/issues/19472) [Bug] Studio Translate treats valid CR-delimited WebVTT files as plain text

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,213 · **Open issues:** 434 · **Last push:** <1h ago

Today was a typical maintenance day for AIBrix, with no new versions released. Significant developments included the merging of PR #3646, which introduces updated documentation and automation rules for agents and contributors. Additionally, various bug fixes were implemented, notably in PR #3656, which disables `ext_proc` on Envoy direct_response routes, and PR #3644, which addresses the issue of failing a ModelClaim instance that remains in an "Activating" state past a designated timeout. One noteworthy new issue raised was #3652, which proposes a discussion on asynchronous video jobs being excluded from certain metrics such as request counts and admissions.

#### ✅ Merged PRs
- [#3646](https://github.com/vllm-project/aibrix/pull/3646) [Docs] Add review and automation rules for agents and contributors
- [#3656](https://github.com/vllm-project/aibrix/pull/3656) [Bug] Disable ext_proc on Envoy direct_response routes (/healthz, catch-all)
- [#3660](https://github.com/vllm-project/aibrix/pull/3660) [Refactor] Move json_render into gateway/jsonrender
- [#3579](https://github.com/vllm-project/aibrix/pull/3579) [Bug] Cancel a rollout drain when the pod's template is current again
- [#3658](https://github.com/vllm-project/aibrix/pull/3658) [Bug] Skip inactive Pods when selecting ModelClaim bindings
- [#3578](https://github.com/vllm-project/aibrix/pull/3578) [Bug] Keep a rollout's drains within maxUnavailable
- [#3644](https://github.com/vllm-project/aibrix/pull/3644) [Bug] Fail a ModelClaim instance that stays Activating past a timeout
- [#3647](https://github.com/vllm-project/aibrix/pull/3647) [Feat] Add RoleSet-aligned two-level candidate stage for PD routing (#3620)
- [#3648](https://github.com/vllm-project/aibrix/pull/3648) [CI] Capture the failing probe's Envoy access log before dumping gateway logs

#### 🐛 New Issues
- [#3652](https://github.com/vllm-project/aibrix/issues/3652) [RFC] Async video jobs invisible to request counts, admission, drain, and RPS `help wanted` `area/gateway` `priority/important-soon` `triage/accepted` 💬9
- [#3657](https://github.com/vllm-project/aibrix/issues/3657) [Bug] Prefix-cache routing misses when chat content is sent as text parts instead of a string `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬4
- [#3662](https://github.com/vllm-project/aibrix/issues/3662) [Bug] token_load media-aware estimate ignores Responses API input_file payloads `kind/bug` `area/gateway` `priority/important-soon` `triage/accepted` 💬3
- [#3665](https://github.com/vllm-project/aibrix/issues/3665) [Bug] Batch finalize reads the whole timestamps:all set on every page when listing a job's done markers (Redis metastore) `kind/bug` `area/batch` `bug` `triage` 💬2
- [#3663](https://github.com/vllm-project/aibrix/issues/3663) [Feature] Support vLLM prefill context parallelism in ModelClaim `kind/feature` `area/website` `area/runtime` `area/orchestration` 💬2
- [#3651](https://github.com/vllm-project/aibrix/issues/3651) [RFC]: Eliminate PrefixHashTable Global Lock Serialization and O(N) LRU Eviction Stalls `area/gateway` `triage/accepted` `kind/feature` 💬2

#### 🔒 Closed Issues
- [#3463](https://github.com/vllm-project/aibrix/issues/3463) [RFC]: Remaining Redis cost after the candidate stage: inflight filter ordering and per-request counters
- [#3559](https://github.com/vllm-project/aibrix/issues/3559) Support configurable inference ports for ModelClaim
- [#3642](https://github.com/vllm-project/aibrix/issues/3642) [Bug] A ModelClaim instance can stay `activating` with no deadline, so the gateway never wakes a sleeping peer
- [#3092](https://github.com/vllm-project/aibrix/issues/3092) [Bug] token_load charges multimodal requests by their encoded body size, not their prompt tokens
- [#3624](https://github.com/vllm-project/aibrix/issues/3624) [Bug] Remaining pod-scoped gauges keep stale series after a pod is deleted or relabeled

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,571 · **Open issues:** 668 · **Last push:** <1h ago

On November 29, 2026, there were no new releases for Semantic Router, but several important bugs were addressed in merged pull requests. Notably, PR #7508 improved backend address handling by utilizing the cluster DNS domain, while PR #7564 implemented conflict returns for duplicate MCP server IDs. Other significant fixes included enhancements to validation processes, and clearer error messaging for stream issues in PR #5746. Among new issues, #7563 raised concerns about returning a 409 error for duplicate MCP server ID creations, indicating ongoing challenges in managing server configurations.

#### ✅ Merged PRs
- [#7564](https://github.com/vllm-project/semantic-router/pull/7564) [Bug] Return conflict for duplicate MCP server IDs
- [#7508](https://github.com/vllm-project/semantic-router/pull/7508) [Bug] Use cluster DNS domain for backend addresses
- [#6912](https://github.com/vllm-project/semantic-router/pull/6912) [Bug] Fix validation gaps, slow stops, silent saves and flaky tests
- [#5746](https://github.com/vllm-project/semantic-router/pull/5746) [Bug] Say what failed when the Router ends a stream or refuses content or a tool
- [#7234](https://github.com/vllm-project/semantic-router/pull/7234) [Bug] Reject updates to missing Milvus and Valkey memories
- [#7546](https://github.com/vllm-project/semantic-router/pull/7546) [Bug] Prefer IPv4 on the Envoy gateway's DNS model clusters
- [#6585](https://github.com/vllm-project/semantic-router/pull/6585) [CI/Build] Record which Router packages a change needs in core tests
- [#7518](https://github.com/vllm-project/semantic-router/pull/7518) [Bug] Score custom ground-truth samples against matched domains

#### 🐛 New Issues
- [#7561](https://github.com/vllm-project/semantic-router/issues/7561) [Bug] Preserve empty bench_refs in recipe-lab live ledger records `accepted` `in-progress` `wg/evaluation-quality` 💬3
- [#7563](https://github.com/vllm-project/semantic-router/issues/7563) [Bug] Return 409 when creating an MCP server with a duplicate ID `accepted` `wg/agentic-context` 💬3
- [#7551](https://github.com/vllm-project/semantic-router/issues/7551) [Bug] A removed backend's upstream metrics stay after `config apply` `bug` `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#7538](https://github.com/vllm-project/semantic-router/issues/7538) [Bug] PR Gate lands in a superseded Community run, so approved PRs cannot merge `accepted` `wg/developer-experience-ecosystem` 💬2
- [#7559](https://github.com/vllm-project/semantic-router/issues/7559) [Bug] v0.5 pre-release bugs in budgets, agent identity, Shadow, masking, System One, migrate and recipe-lab `bug` `accepted` `in-progress` `wg/agentic-context` 💬1
- [#7555](https://github.com/vllm-project/semantic-router/issues/7555) [Test] Expand jailbreak classifier regression coverage across protocol codecs `needs-acceptance` 💬1
- [#7553](https://github.com/vllm-project/semantic-router/issues/7553) [Bug] Keep jailbreak detection effective across long multi-step tool cycles `needs-acceptance` 💬1
- [#7554](https://github.com/vllm-project/semantic-router/issues/7554) [Feature] Add explicit input-window and token-budget policy for jailbreak classification `needs-acceptance`

#### 🔒 Closed Issues
- [#6148](https://github.com/vllm-project/semantic-router/issues/6148) [Bug] A later system or developer message moves to the top for Chat and Responses clients but stays in place for Messages clients
- [#7491](https://github.com/vllm-project/semantic-router/issues/7491) [Bug] The Envoy gateway can't reach a model with two or more `host.docker.internal` backends
- [#3373](https://github.com/vllm-project/semantic-router/issues/3373) [Feature] State which model-facing surfaces sample and which scan
- [#5491](https://github.com/vllm-project/semantic-router/issues/5491) [Feature] recipe-lab sub-issue 3: sr-bench integration, live tier, three-state verdict and guard gates
- [#5877](https://github.com/vllm-project/semantic-router/issues/5877) [Bug] Model runtime calibration can silently discard valid peak-memory measurements when a probe returns None
- [#7563](https://github.com/vllm-project/semantic-router/issues/7563) [Bug] Return 409 when creating an MCP server with a duplicate ID
- [#7516](https://github.com/vllm-project/semantic-router/issues/7516) [Bug] Custom ground-truth evaluation skips correctly matched domains
- [#7486](https://github.com/vllm-project/semantic-router/issues/7486) [Bug] Invalid `toolsDb` fields block deployment from three Operator samples
- [#7477](https://github.com/vllm-project/semantic-router/issues/7477) [Bug] Operator-generated model endpoints fail on Kubernetes clusters with a custom DNS domain

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*