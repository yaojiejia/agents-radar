# 📡 AI Ecosystem Digest — 2026-12-18

> Generated 2026-12-18 01:57 UTC by [yaojiejia/agents-radar](https://github.com/yaojiejia/agents-radar)

## 📊 24h Snapshot

| Repo | ⭐ Stars | New Issues | Closed | Merged PRs | Releases |
|------|---------|-----------|--------|-----------|----------|
| [Claude Code](https://github.com/anthropics/claude-code) | 159,534 | 28 | 2 | 0 | 1 |
| [OpenAI Codex](https://github.com/openai/codex) | 138,955 | 18 | 3 | 49 | 4 |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110,043 | 0 | 1 | 6 | 3 |
| [GitHub Copilot CLI](https://github.com/github/copilot-cli) | 11,592 | 12 | 9 | 0 | 3 |
| [OpenCode](https://github.com/anomalyco/opencode) | 233,928 | 31 | 15 | 10 | 3 |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 31,446 | 25 | 13 | 2 | 2 |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,376 | 191 | 208 | 174 | 2 |
| [Hermes Agent](https://github.com/nousresearch/hermes-agent) | 273,949 | 23 | 1 | 5 | 1 |
| [vLLM](https://github.com/vllm-project/vllm) | 99,048 | 49 | 19 | 57 | 0 |
| [SGLang](https://github.com/sgl-project/sglang) | 39,957 | 39 | 18 | 39 | 0 |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 139,616 | 18 | 7 | 41 | 10 |
| [Ollama](https://github.com/ollama/ollama) | 190,534 | 13 | 6 | 16 | 1 |
| [LiteLLM](https://github.com/BerriAI/litellm) | 65,238 | 5 | 109 | 86 | 2 |
| [Unsloth](https://github.com/unslothai/unsloth) | 84,504 | 24 | 16 | 233 | 1 |
| [AIBrix](https://github.com/vllm-project/aibrix) | 5,262 | 10 | 4 | 3 | 0 |
| [Semantic Router](https://github.com/vllm-project/semantic-router) | 6,751 | 21 | 6 | 0 | 0 |

---

## ✨ Highlights

- **Claude Code** released version [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352), introducing enhancements for its CLI tools.
- **OpenAI Codex** rolled out multiple releases including [rust-v0.180.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.3) and [rust-v0.179.0-alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.5.1).
- **OpenClaw** deployed the new version [v2026.12.15-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.3), adding features and fixes to improve its functionalities.
- **OpenCode** saw active engagement with [#72270](https://github.com/anomalyco/opencode/issues/72270), addressing display issues that garnered 14 comments.
- **AIBrix** is facing significant interest in [#3917](https://github.com/vllm-project/aibrix/issues/3917), a bug report about flaky tests, which attracted 4 comments shortly after its submission.

---

## 🖥️ AI CLI Tools

### Claude Code (`anthropics/claude-code`)

**Stars:** 159,534 · **Open issues:** 12,526 · **Last push:** 2h ago

On December 18, 2026, Claude Code released version v2.1.352, introducing the new `/code-review --stack` command, which allows for reviewing a branch alongside those it is stacked on, with findings organized by branch. The update also added support for deny and ask rules within settings files for specific parameters of MCP tools and introduced the `pluginRedirects` managed setting for organizations. No pull requests were merged on this day, but several new issues emerged, including a notable feature request (#118323) to make the `/clear` command also clear the terminal screen and scrollback, aligning it with functionalities seen in the Codex CLI. Other issues of interest include bugs related to global settings manipulations and usage regression concerns for the Ultra plan.

#### 🚀 New Releases
- [v2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352) v2.1.352

#### 🐛 New Issues
- [#118323](https://github.com/anthropics/claude-code/issues/118323) [FEATURE] Opt-in setting: make /clear also clear the terminal screen and scrollback (like Codex CLI) `enhancement` `platform:macos` `area:tui`
- [#118269](https://github.com/anthropics/claude-code/issues/118269) Excessive usage consumption with Fable 5.2 Extra and Ultracode on the $200 Ultra plan `bug` `area:cost` 💬1
- [#118336](https://github.com/anthropics/claude-code/issues/118336) [BUG] Agent rewrote my global CLAUDE.md without asking; later sessions obey the agent-written rule as my instruction and attribute it to me `bug` `platform:macos` `area:model` `area:permissions` 💬1
- [#118329](https://github.com/anthropics/claude-code/issues/118329) [BUG] Abnormally high weekly usage on Ultra compared to Max — possible usage metering regression `bug` `platform:macos` `area:cost` `regression` 💬1
- [#118303](https://github.com/anthropics/claude-code/issues/118303) Claude Desktop: a background session shows as duplicate sidebar rows after /clear (terminal-session rows not folded into the Remote Control row) `bug` `has repro` `platform:macos` `area:desktop` 💬1
- [#118342](https://github.com/anthropics/claude-code/issues/118342) requesting a feature to set queue instead of steer on enter `enhancement` `area:desktop`
- [#118341](https://github.com/anthropics/claude-code/issues/118341) [FEATURE] VS Code new look – let assistant replies use the theme foreground `enhancement` `platform:windows` `area:ide` `platform:vscode`
- [#118340](https://github.com/anthropics/claude-code/issues/118340) [FEATURE] Mods: tell a session when another session changes $.store `enhancement` `platform:macos` `area:plugins`
- [#118339](https://github.com/anthropics/claude-code/issues/118339) メンバーを招待できない。 `bug`
- [#118338](https://github.com/anthropics/claude-code/issues/118338) [BUG] A line typed right after a numbered list is indented once the message is sent `bug` `has repro` `platform:windows` `area:tui`
- [#118337](https://github.com/anthropics/claude-code/issues/118337) [FEATURE] Agent SDK get_usage: fill rate_limits.spend.balance with the usage credits balance `enhancement` `platform:windows` `area:cost` `platform:vscode`
- [#118335](https://github.com/anthropics/claude-code/issues/118335) [GitHub integration] `bug` `area:integrations` `github-integration`
- [#118334](https://github.com/anthropics/claude-code/issues/118334) [BUG] apiKeyHelper: every 403 is retried with backoff for ~4.5 minutes, even when the helper returns the same key `bug` `has repro` `platform:macos` `area:auth`
- [#118333](https://github.com/anthropics/claude-code/issues/118333) [FEATURE] Optional detection of unfinished non-English (CJK) continuation promises on end_turn `enhancement` `platform:windows` `area:model`
- [#118332](https://github.com/anthropics/claude-code/issues/118332) ppc64le (POWER8/POWER9): no native binary and no workaround possible — reconsider #50443 `enhancement` `platform:linux` `area:packaging`
- [#118331](https://github.com/anthropics/claude-code/issues/118331) Auto-mode approved `rm -rf $VAR` with unquoted path containing a space → deleted an entire sibling repository `bug` `platform:linux` `area:bash` `area:permissions`
- [#118330](https://github.com/anthropics/claude-code/issues/118330) [FEATURE] Desktop app: drag the Claude mascot outside the window and have him parachute back `enhancement` `platform:windows` `area:desktop`
- [#118328](https://github.com/anthropics/claude-code/issues/118328) Claude refuses to edit a user-owned hook it wrote, even when the owner explicitly asks `enhancement` `platform:windows` `area:hooks` `area:permissions`
- [#118326](https://github.com/anthropics/claude-code/issues/118326) [MODEL] severe degradation of service and unchecked claims `bug` `area:model` `model`
- [#118327](https://github.com/anthropics/claude-code/issues/118327) [FEATURE] Suggest near-match tool names or ToolSearch in 'No such tool available' errors `enhancement` `area:tools`
- [#118325](https://github.com/anthropics/claude-code/issues/118325) les liens vers artwork de Design comme https://claude.ai/artifact/Led4fnVtyXQcp… `bug` `needs-info`
- [#118324](https://github.com/anthropics/claude-code/issues/118324) [FEATURE] Deduplicate parent delivery when a background subagent calls SendMessage(to: main) `enhancement` `platform:windows` `area:tools` `area:agents`
- [#118322](https://github.com/anthropics/claude-code/issues/118322) [FEATURE] Coerce nested tool_result blocks from MCP servers into text instead of failing `enhancement` `platform:windows` `area:mcp`
- [#118321](https://github.com/anthropics/claude-code/issues/118321) [Bug] Excessive guardrails blocking benign requests `bug` `platform:windows` `area:model` `needs-repro`
- [#118320](https://github.com/anthropics/claude-code/issues/118320) [BUG] Auto mode classifier ignores a user approval that arrives mid-turn as a queued message `bug` `has repro` `platform:macos` `area:permissions`
- [#118319](https://github.com/anthropics/claude-code/issues/118319) [BUG] npm global install: long-running session reinstalls the same version every 30 minutes (updater compares running version, not installed) `bug` `has repro` `platform:macos` `area:installation`
- [#118318](https://github.com/anthropics/claude-code/issues/118318) [GitHub integration] `bug` `github-integration`
- [#118317](https://github.com/anthropics/claude-code/issues/118317) [FEATURE] Strip or warn on leaked <antml:function_calls> XML in assistant text output `enhancement` `area:model` `area:core`

#### 🔒 Closed Issues
- [#111757](https://github.com/anthropics/claude-code/issues/111757) [BUG] UserPromptSubmit hooks don't receive current model state via environment
- [#118318](https://github.com/anthropics/claude-code/issues/118318) [GitHub integration]

### OpenAI Codex (`openai/codex`)

**Stars:** 138,955 · **Open issues:** 31,465 · **Last push:** <1h ago

On December 18, 2026, Rust saw the release of version 0.179.0, which introduced new features such as the ability to hide sidebars for a focused conversation experience and Vim-style motions for copying text. Additionally, the alpha release of rust-v0.180.0-alpha.3 was made available. Significant merged pull requests included #69008, which stages remote plugin bundles before activation, and #68961, enabling the sharing of tool-start history with metadata contributors. A critical regression related to a ChatGPT update from December 17 was flagged as a troubling new issue (#68990), drawing user attention due to its impact on functionality.

#### 🚀 New Releases
- [rust-v0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0) 0.179.0
- [rust-v0.180.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.3) 0.180.0-alpha.3
- [rust-v0.179.0-alpha.5.2](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.5.2) 0.179.0-alpha.5.2
- [rust-v0.179.0-alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.5.1) 0.179.0-alpha.5.1

#### ✅ Merged PRs
- [#69008](https://github.com/openai/codex/pull/69008) Stage remote plugin bundles and receipts together before activation
- [#69005](https://github.com/openai/codex/pull/69005) Make `/usage` follow the active account and provider in the TUI
- [#69001](https://github.com/openai/codex/pull/69001) Deduplicate bundled and hosted `review-agent` skills
- [#68999](https://github.com/openai/codex/pull/68999) Retry cloud reads and initial `Attach` setup on malformed gRPC status
- [#68998](https://github.com/openai/codex/pull/68998) Allow the app server to save generated images in the workspace
- [#68993](https://github.com/openai/codex/pull/68993) Unify turn input recording and centralize task execution in the worker
- [#68992](https://github.com/openai/codex/pull/68992) Retire cloud client connections on invalid gRPC status
- [#68989](https://github.com/openai/codex/pull/68989) Show a steady block cursor in Vim Normal mode in the TUI composer
- [#68987](https://github.com/openai/codex/pull/68987) Route local TUI transcript file links by file type
- [#68988](https://github.com/openai/codex/pull/68988) Hide `--worktree` from help for commands that reject it
- [#68986](https://github.com/openai/codex/pull/68986) Extend TUI transcript file links beyond Rex
- [#68980](https://github.com/openai/codex/pull/68980) Scope shared cost budgets to the root turn for native V2 workers
- [#68979](https://github.com/openai/codex/pull/68979) Use the first request as the reasoning effort baseline for new threads
- [#68976](https://github.com/openai/codex/pull/68976) Prevent TUI transcript exports from silently omitting messages
- [#68975](https://github.com/openai/codex/pull/68975) Centralize Windows sandbox filesystem override resolution
- [#68974](https://github.com/openai/codex/pull/68974) Disable Statsig gates in the packaged executor startup smoke test
- [#68972](https://github.com/openai/codex/pull/68972) Show live progress for MCP tool calls backed by tasks
- [#68970](https://github.com/openai/codex/pull/68970) Check for `.codex` directories concurrently during project discovery
- [#68969](https://github.com/openai/codex/pull/68969) Reuse Git checkout discovery for project trust
- [#68967](https://github.com/openai/codex/pull/68967) Show remaining cost units in persistent turn reminders
- [#68961](https://github.com/openai/codex/pull/68961) Share the tool-start history snapshot with MCP metadata contributors
- [#68960](https://github.com/openai/codex/pull/68960) Combine MDM and server provider allowlists for MDM-enrolled gateways
- [#68959](https://github.com/openai/codex/pull/68959) Record explicit Windows MXC opt-outs in turn analytics
- [#68953](https://github.com/openai/codex/pull/68953) Refactor realtime call setup in the TUI and app server
- [#68950](https://github.com/openai/codex/pull/68950) Always show plan history for consumer accounts in `/analytics`
- [#68947](https://github.com/openai/codex/pull/68947) Let `codex exec` control memory reads per invocation
- [#68944](https://github.com/openai/codex/pull/68944) Add `--web-search` to local `codex exec` commands
- [#68943](https://github.com/openai/codex/pull/68943) Omit cloud and executor skill paths in read-by-name catalogs
- [#68939](https://github.com/openai/codex/pull/68939) Allow session switches and settings menus during active TUI turns
- [#68935](https://github.com/openai/codex/pull/68935) Add `--approvals-reviewer` to local `codex exec` commands
- [#68933](https://github.com/openai/codex/pull/68933) Add credential masking for interleaved process output
- [#68932](https://github.com/openai/codex/pull/68932) Keep Windows microphone capture working when the endpoint clock stalls
- [#68931](https://github.com/openai/codex/pull/68931) Let hosts block app actions that require user review per thread
- [#68927](https://github.com/openai/codex/pull/68927) Keep only the latest tool call label in TUI transcript groups
- [#68926](https://github.com/openai/codex/pull/68926) Check macOS biometrics before reporting a missing credential
- [#68923](https://github.com/openai/codex/pull/68923) Route MCP widget resource reads to the account that opened the widget
- [#68921](https://github.com/openai/codex/pull/68921) Build `ApplyAnswer` messages in the WebRTC session handle
- [#68916](https://github.com/openai/codex/pull/68916) Show dismissible gateway organization announcements in the TUI
- [#68914](https://github.com/openai/codex/pull/68914) Add `--service-tier` to `codex exec` for new local conversations
- [#68908](https://github.com/openai/codex/pull/68908) Render right-to-left Markdown tables in the TUI
- [#68907](https://github.com/openai/codex/pull/68907) Preserve Linux sandbox denials across bind mounts and symlink aliases
- [#68906](https://github.com/openai/codex/pull/68906) Preserve empty annotations when replaying Bedrock Mantle commentary
- [#68905](https://github.com/openai/codex/pull/68905) Keep Codex Recap captions visible and loading responsive on slow terminals
- [#68890](https://github.com/openai/codex/pull/68890) Keep shared Linux sandbox mount points alive across concurrent runs
- [#68887](https://github.com/openai/codex/pull/68887) Prevent late agent messages from waking a session during shutdown
- [#68886](https://github.com/openai/codex/pull/68886) Fix the TUI interruption notice when the last steer is acknowledged
- [#68884](https://github.com/openai/codex/pull/68884) Default to auto review for eligible workspace-write sessions
- [#68881](https://github.com/openai/codex/pull/68881) Support custom OTLP resource attributes in Codex config
- [#68880](https://github.com/openai/codex/pull/68880) Record granular approval settings in turn analytics

#### 🐛 New Issues
- [#68860](https://github.com/openai/codex/issues/68860) [Dots] GPT-6.3 Astra is listed but native cloud subagent launch is rejected `bug` `subagent` `dots` 💬7
- [#68990](https://github.com/openai/codex/issues/68990) Critical regression — ChatGPT update, December 17, 2026 `bug` `model-behavior` `rate-limits` 💬2
- [#68731](https://github.com/openai/codex/issues/68731) Selected model is at capacity. Please try a different model `bug` `rate-limits` `app` 💬4
- [#69007](https://github.com/openai/codex/issues/69007) [Bug] Plus weekly allowance suddenly dropped from >90% to 0% despite only 0.9% recorded usage `bug` `rate-limits` 💬1
- [#68996](https://github.com/openai/codex/issues/68996) Shared ChatGPT and Codex Usage Limits: The Astonishing Degradation of Plus into a Glorified Demo Trial `enhancement` `rate-limits` 💬1
- [#68982](https://github.com/openai/codex/issues/68982) ChatGPT Error: HTTP-409 ChatGPT workspace is unavailable `bug` `windows-os` `tool-calls` `app` 💬2
- [#69003](https://github.com/openai/codex/issues/69003) False Positive Safety Issue while trying to implement fixes to SQL injection attacks `bug` `app` `safety-check` 💬1
- [#69000](https://github.com/openai/codex/issues/69000) Cybersecurity false positive when reviewing a GCC basic-block-count patch (follow-up to #68836) `bug` `code-review` `CLI` `safety-check` 💬1
- [#68997](https://github.com/openai/codex/issues/68997) [Dots] Unable to continue an existing Codex task from a Dot without manually copying instructions `enhancement` `session` `dots` 💬1
- [#68994](https://github.com/openai/codex/issues/68994) 20% of My Five-Hour Usage Allowance Gone Before the Actual Work Even Began `enhancement` `codex-web` `rate-limits` `dots` 💬1
- [#68991](https://github.com/openai/codex/issues/68991) Possible cybersecurity false positives interrupt local OS compatibility development despite remaining usage allowance `bug` `windows-os` `app` `safety-check` 💬1
- [#68787](https://github.com/openai/codex/issues/68787) [macOS CLI] Fullscreen transcript refresh blocks editing on /dev/tty opens `bug` `TUI` `CLI` `performance` 💬1
- [#68978](https://github.com/openai/codex/issues/68978) False positive cybersecurity safety block during Nintendo Wii game mod development `bug` `CLI` `safety-check` 💬1
- [#69010](https://github.com/openai/codex/issues/69010) PreToolUse hooks never see text typed into open terminal sessions (`write_stdin`) `bug` `CLI` `tool-calls` `hooks`
- [#69009](https://github.com/openai/codex/issues/69009) Windows: “Open in default browser” silently fails for local HTML files with Chinese paths `bug` `windows-os` `app`
- [#69006](https://github.com/openai/codex/issues/69006) migrate-rollouts: scoped dry run recommends an unscoped --apply that migrates unrelated threads `bug` `CLI` `session`
- [#69004](https://github.com/openai/codex/issues/69004) Allow `usage_url` on providers named "OpenAI" that use their own credentials `enhancement` `custom-model` `app` `config`
- [#68968](https://github.com/openai/codex/issues/68968) [Codex App] Expose inline MCP Apps to agent DOM inspection without manual expansion `bug` `mcp` `app` `computer-use`

#### 🔒 Closed Issues
- [#68455](https://github.com/openai/codex/issues/68455) OpenAI appears to deprioritize requests from certain Codex accounts
- [#68997](https://github.com/openai/codex/issues/68997) [Dots] Unable to continue an existing Codex task from a Dot without manually copying instructions
- [#68968](https://github.com/openai/codex/issues/68968) [Codex App] Expose inline MCP Apps to agent DOM inspection without manual expansion

### Gemini CLI (`google-gemini/gemini-cli`)

**Stars:** 110,043 · **Open issues:** 871 · **Last push:** <1h ago

On December 18, 2026, Gemini CLI released three versions: v0.76.0-nightly.20261218.gd2cc59adf, v0.75.0-preview.1, and v0.74.1, each incorporating various important fixes. The nightly release improved the handling of MCP discovery errors and ensured proper byte cap enforcement on JSON-escaped UTF-8 output. Additionally, the preview versions were patched to include changes from earlier commits, enhancing stability. Significant merged pull requests included improvements to how the CLI honors settings.json overrides for the Browser Agent and a fix for handling registry ports in sandbox container name derivation. No new issues were reported in the last 24 hours.

#### 🚀 New Releases
- [v0.76.0-nightly.20261218.gd2cc59adf](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261218.gd2cc59adf) Release v0.76.0-nightly.20261218.gd2cc59adf
- [v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.75.0-preview.1) Release v0.75.0-preview.1
- [v0.74.1](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1) Release v0.74.1

#### ✅ Merged PRs
- [#30909](https://github.com/google-gemini/gemini-cli/pull/30909) fix(cli): handle registry ports when deriving sandbox container names
- [#30894](https://github.com/google-gemini/gemini-cli/pull/30894) fix(core): honor settings.json overrides for Browser Agent
- [#30893](https://github.com/google-gemini/gemini-cli/pull/30893) fix(core): enforce tool output byte cap on JSON-escaped UTF-8 length
- [#30907](https://github.com/google-gemini/gemini-cli/pull/30907) fix(patch): cherry-pick 34a994f to release/v0.75.0-preview.0-pr-30864 to patch version v0.75.0-preview.0 and create version 0.75.0-preview.1
- [#30908](https://github.com/google-gemini/gemini-cli/pull/30908) fix(patch): cherry-pick 34a994f to release/v0.74.0-pr-30864 to patch version v0.74.0 and create version 0.74.1
- [#30835](https://github.com/google-gemini/gemini-cli/pull/30835) fix(core): fail fast on MCP discovery error and separate discovery timeout

#### 🔒 Closed Issues
- [#29623](https://github.com/google-gemini/gemini-cli/issues/29623) GeminiCLI.com Feedback: valid tagged extension missing from gallery — objekts-production-desk

### GitHub Copilot CLI (`github/copilot-cli`)

**Stars:** 11,592 · **Open issues:** 2,246 · **Last push:** 2h ago

In the latest updates for GitHub Copilot CLI, version 1.0.129-4 has been released, addressing account switching issues and updating the built-in Node.js trust store by removing the eMudhra emSign Root CA - G1 root certificate. Additionally, version 1.0.129-3 introduced features for saving folder access between sessions with the new `/add-dir <dir> --save` command, alongside improvements in the display of session lists. Notably, a new issue has been reported (#5799) regarding the resumed chat retaining the previous MCP identity after reauthentication, which may impact user experience. Other new issues include ongoing concerns with the workspace management and syntax highlighting. Overall, today's developments reflect a steady effort to improve functionality and address emerging bugs.

#### 🚀 New Releases
- [v1.0.129-4](https://github.com/github/copilot-cli/releases/tag/v1.0.129-4) 1.0.129-4
- [v1.0.129-3](https://github.com/github/copilot-cli/releases/tag/v1.0.129-3) 1.0.129-3
- [v1.0.129-2](https://github.com/github/copilot-cli/releases/tag/v1.0.129-2) 1.0.129-2

#### 🐛 New Issues
- [#5799](https://github.com/github/copilot-cli/issues/5799) [Bug] Resumed chat appears to retain the previous MCP identity after reauthentication `triage` 💬1
- [#5790](https://github.com/github/copilot-cli/issues/5790) [ACP] Emit token_usage events with resolved model IDs for routed turns 💬1
- [#5800](https://github.com/github/copilot-cli/issues/5800) Autopilot: final answer ends up only in reasoning; `task_complete` summary is a short acknowledgment, so the user sees no answer `triage`
- [#5798](https://github.com/github/copilot-cli/issues/5798) Interactive TUI pads inline code spans with U+00A0 (NBSP), causing stray whitespace when copying `triage`
- [#5797](https://github.com/github/copilot-cli/issues/5797) View and manage personal memories from the terminal `triage`
- [#5796](https://github.com/github/copilot-cli/issues/5796) Syntax-highlight code in command approval prompts `triage`
- [#5795](https://github.com/github/copilot-cli/issues/5795) tgrep: in a large repository, `tgrep serve` runs `git ls-tree -r -l --full-tree` again and again, each run takes about 5 GB and one CPU core, and the index never builds `triage`
- [#5794](https://github.com/github/copilot-cli/issues/5794) Sandbox: CA bundle contains the credential-proxy CA twice when it is OS-trusted, macOS git/curl fail with "cert already in hash table" `triage`
- [#5793](https://github.com/github/copilot-cli/issues/5793) 400 "Missing namespace for function_call" when switching to OpenAI Responses API after a non-OpenAI model called a dynamic MCP tool `triage`
- [#5792](https://github.com/github/copilot-cli/issues/5792) ask_user: requestedSchema.properties keys are sorted alphabetically, breaking intended question order `triage`
- [#5791](https://github.com/github/copilot-cli/issues/5791) [ACP] Emit token_usage events with resolved model IDs for routed turns `triage`
- [#5789](https://github.com/github/copilot-cli/issues/5789) "Windows sandbox: local test servers unreachable on 127.0.0.1/::1, directly or through the proxy" `triage`

#### 🔒 Closed Issues
- [#4773](https://github.com/github/copilot-cli/issues/4773) Repeated MCP discovery reports "Found 0 tools" for an already-loaded namespace
- [#5054](https://github.com/github/copilot-cli/issues/5054) Automatic compaction keeps timing out ("summarizer did not settle within 300s")
- [#5676](https://github.com/github/copilot-cli/issues/5676) Allow a custom redirect path for MCP OAuth with dynamic client registration
- [#5069](https://github.com/github/copilot-cli/issues/5069) tool_search_tool reports "No tools found" for tools whose MCP server has not finished registering - indistinguishable from a genuine no-match
- [#308](https://github.com/github/copilot-cli/issues/308) str_replace_editor doesn't preserve the encoding properly for non-ASCII characters.
- [#4906](https://github.com/github/copilot-cli/issues/4906) MCP OAuth: DCR sends client_name "copilot-cli", rejected with 403 by Figma's allowlist (expects "GitHub Copilot CLI")
- [#5790](https://github.com/github/copilot-cli/issues/5790) [ACP] Emit token_usage events with resolved model IDs for routed turns
- [#5292](https://github.com/github/copilot-cli/issues/5292) Automatic compaction repeatedly times out at 300s until sessions hit the hard context limit (1.0.91)
- [#294](https://github.com/github/copilot-cli/issues/294) copilot-cli promises to monitor a long job but doesn't do this

### OpenCode (`anomalyco/opencode`)

**Stars:** 233,928 · **Open issues:** 4,683 · **Last push:** <1h ago

On December 18, 2026, OpenCode released version 2.6.3, reintroducing the Home feature in the Desktop sidebar and titlebar, which organizes project sessions by day and server, while also moving settings to Home. Additionally, version 2.6.1 was made available, focusing on fixing Web UI upgrade issues, and version 2.6.0 marked a significant transition as the platform moved away from Electron to a Rust-based architecture on Rune, enhancing performance and reducing resource usage. Key merged features included fixes for session navigation from Home and improved visual elements in the Settings menu. Notably, a new issue was raised regarding text fields experiencing severe lag in the 2.6.x series on Windows, drawing significant attention from the community.

#### 🚀 New Releases
- [v2.6.3](https://github.com/anomalyco/opencode/releases/tag/v2.6.3) v2.6.3
- [v2.6.1](https://github.com/anomalyco/opencode/releases/tag/v2.6.1) v2.6.1
- [v2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0) v2.6.0

#### ✅ Merged PRs
- [#72508](https://github.com/anomalyco/opencode/pull/72508) chore(desktop): bump rune pin to e1e291112c
- [#72510](https://github.com/anomalyco/opencode/pull/72510) chore(desktop): bump rune pin to d8d0236464
- [#72502](https://github.com/anomalyco/opencode/pull/72502) fix(desktop): use tabular numerals for updater progress in Settings
- [#72496](https://github.com/anomalyco/opencode/pull/72496) fix(desktop): jump to unread sessions from Home
- [#72480](https://github.com/anomalyco/opencode/pull/72480) chore(desktop): bump rune pin to 5bbe6f82b1
- [#72476](https://github.com/anomalyco/opencode/pull/72476) fix(desktop): keep timeline top fade visible when a disclosure is expanded off the top edge
- [#72472](https://github.com/anomalyco/opencode/pull/72472) chore(desktop): bump rune pin to 5366c8c73d
- [#72468](https://github.com/anomalyco/opencode/pull/72468) fix(desktop): fetch session info and reconcile unloaded child session tabs
- [#72458](https://github.com/anomalyco/opencode/pull/72458) chore(desktop): bump rune pin to fe288ae75d
- [#72246](https://github.com/anomalyco/opencode/pull/72246) feat(desktop): reuse the last chat split in unsized sessions

#### 🐛 New Issues
- [#72270](https://github.com/anomalyco/opencode/issues/72270) Display issues `type/bug` `area/desktop` `version/v2` `platform/windows` 💬14
- [#72449](https://github.com/anomalyco/opencode/issues/72449) desktop: every digit `6` renders with a distorted glyph in code text (Windows, Cascadia Code) `type/bug` `area/desktop` `version/v2` `platform/windows` 💬11
- [#72295](https://github.com/anomalyco/opencode/issues/72295) desktop: text fields lag severely in 2.6.x (Rune build) on Windows `type/bug` `area/desktop` `version/v2` `platform/windows` 💬8
- [#72298](https://github.com/anomalyco/opencode/issues/72298) desktop: window min/max/close buttons disappear when the titlebar tab strip overflows (2.6.1, Windows) `type/bug` `area/desktop` `version/v2` `platform/windows` 💬6
- [#72478](https://github.com/anomalyco/opencode/issues/72478) usage limit getting hit too fast `pending close` `triaging` `type/bug` 💬6
- [#72501](https://github.com/anomalyco/opencode/issues/72501) desktop: Linux cursor loader ignores XDG_DATA_HOME/XDG_DATA_DIRS and system cursor theme `reproduced` `type/bug` `area/desktop` `version/v2` 💬4
- [#72327](https://github.com/anomalyco/opencode/issues/72327) In-app fetch fails with UNABLE_TO_GET_ISSUER_CERT_LOCALLY on valid public chains; system CA bundle ignored and NODE_EXTRA_CA_CERTS not controllable `triaging` `type/bug` `area/network` `version/v2` 💬3
- [#72466](https://github.com/anomalyco/opencode/issues/72466) desktop: Tabs.Open creates a separate tab for an unloaded nested session `type/bug` `status/repro-simulated` `area/desktop` `version/v2` 💬3
- [#72330](https://github.com/anomalyco/opencode/issues/72330) OpenCode's “free” models do not accept image input ("not supported for vision") again. `triaging` `type/bug` `area/providers` `inference/free-tier` 💬2
- [#72463](https://github.com/anomalyco/opencode/issues/72463) desktop: carry the selected model into a new chat in the same project `triaging` `type/bug` `area/desktop` `version/v2` 💬2
- [#72483](https://github.com/anomalyco/opencode/issues/72483) First streamed text waits 100ms before it's shown `status/repro-simulated` 💬2
- [#72484](https://github.com/anomalyco/opencode/issues/72484) CLI writes secret flag values to opencode.log `reproduced` `severity:high` 💬2
- [#72368](https://github.com/anomalyco/opencode/issues/72368) Nix desktop release builds fail: stale `cargoGit` hashes in `nix/hashes.json` on v2.6.1 and v2.6.3 `reproduced` `type/bug` `area/install-upgrade` `version/v2` 💬2
- [#72475](https://github.com/anomalyco/opencode/issues/72475) Desktop: macOS trackpad pinch over the browser pane zooms the whole window or does nothing `type/feature` `area/desktop` `version/v2` `platform/macos` 💬2
- [#72473](https://github.com/anomalyco/opencode/issues/72473) OpenCode Desktop IPC Error – Application Not Opening `triaging` `type/bug` `area/service` `version/v2` 💬2
- [#72308](https://github.com/anomalyco/opencode/issues/72308) Phantom assistant turn fires 10ms after auto-compaction with no user message — model hallucinates a user request `triaging` `type/bug` `area/core` `version/v2` 💬2
- [#72505](https://github.com/anomalyco/opencode/issues/72505) [FEATURE]: Rune desktop GUI plugins: expose navigation sidebar visibility and width (for overlays anchored beside it) `type/feature` `area/desktop` `version/v2` `platform/windows` 💬1
- [#72256](https://github.com/anomalyco/opencode/issues/72256) [FEATURE]: Psychoscript Theme service: let plugins switch light/dark appearance (Theme.SetScheme or host command) `type/feature` `area/plugins` `version/v2` `platform/macos` 💬1
- [#72211](https://github.com/anomalyco/opencode/issues/72211) [FEATURE]: desktop: live volume control for plugin audio clips (Audio.SetVolume) `type/feature` `area/desktop` `version/v2` 💬1
- [#72500](https://github.com/anomalyco/opencode/issues/72500) [FEATURE]:TRADING,GET YOUR STEALS 💬1
- [#72498](https://github.com/anomalyco/opencode/issues/72498) [FEATURE]: Follow the Omarchy theme in OpenCode Desktop `type/feature` `area/desktop` `version/v2` `platform/linux` 💬1
- [#72497](https://github.com/anomalyco/opencode/issues/72497) [FEATURE]:项目不能删除？？？ `type/support` `area/desktop` `version/v2` 💬1
- [#72494](https://github.com/anomalyco/opencode/issues/72494) Desktop: next and previous unread do nothing on Home 💬1
- [#72467](https://github.com/anomalyco/opencode/issues/72467) mobile: attachment card stuck on "Couldn't load image" after connection drop during send `type/bug` `version/v2` `platform/linux` `area/mobile` 💬1
- [#72485](https://github.com/anomalyco/opencode/issues/72485) Custom command arguments can run shell blocks `severity:high` `status/repro-simulated` 💬1
- [#72477](https://github.com/anomalyco/opencode/issues/72477) bug `type/bug` `area/auth` `inference/free-tier` 💬1
- [#72471](https://github.com/anomalyco/opencode/issues/72471) tui: RTL BiDi text renders left-to-right (Hebrew mixed with English unreadable) `type/feature` `area/tui` `version/v2` `platform/macos` 💬1
- [#72470](https://github.com/anomalyco/opencode/issues/72470) core/instructions: AGENTS.md with unresolved Git merge conflict markers is injected as an instruction diff mid-session `type/feature` `area/core` `version/v2` `platform/linux` 💬1
- [#72469](https://github.com/anomalyco/opencode/issues/72469) [FEATURE]: Web: tolerate tiny upward scrolls and show Jump to latest as soon as following pauses `type/feature` `area/web` `version/v2` `platform/linux` 💬1
- [#72515](https://github.com/anomalyco/opencode/issues/72515) Test
- [#72513](https://github.com/anomalyco/opencode/issues/72513) [FEATURE]:

#### 🔒 Closed Issues
- [#72449](https://github.com/anomalyco/opencode/issues/72449) desktop: every digit `6` renders with a distorted glyph in code text (Windows, Cascadia Code)
- [#72501](https://github.com/anomalyco/opencode/issues/72501) desktop: Linux cursor loader ignores XDG_DATA_HOME/XDG_DATA_DIRS and system cursor theme
- [#72327](https://github.com/anomalyco/opencode/issues/72327) In-app fetch fails with UNABLE_TO_GET_ISSUER_CERT_LOCALLY on valid public chains; system CA bundle ignored and NODE_EXTRA_CA_CERTS not controllable
- [#72466](https://github.com/anomalyco/opencode/issues/72466) desktop: Tabs.Open creates a separate tab for an unloaded nested session
- [#72330](https://github.com/anomalyco/opencode/issues/72330) OpenCode's “free” models do not accept image input ("not supported for vision") again.
- [#72463](https://github.com/anomalyco/opencode/issues/72463) desktop: carry the selected model into a new chat in the same project
- [#72308](https://github.com/anomalyco/opencode/issues/72308) Phantom assistant turn fires 10ms after auto-compaction with no user message — model hallucinates a user request
- [#72500](https://github.com/anomalyco/opencode/issues/72500) [FEATURE]:TRADING,GET YOUR STEALS
- [#72498](https://github.com/anomalyco/opencode/issues/72498) [FEATURE]: Follow the Omarchy theme in OpenCode Desktop
- [#72497](https://github.com/anomalyco/opencode/issues/72497) [FEATURE]:项目不能删除？？？
- [#72494](https://github.com/anomalyco/opencode/issues/72494) Desktop: next and previous unread do nothing on Home
- [#72485](https://github.com/anomalyco/opencode/issues/72485) Custom command arguments can run shell blocks
- [#72477](https://github.com/anomalyco/opencode/issues/72477) bug
- [#72515](https://github.com/anomalyco/opencode/issues/72515) Test
- [#72513](https://github.com/anomalyco/opencode/issues/72513) [FEATURE]:

### Qwen Code (`QwenLM/qwen-code`)

**Stars:** 31,446 · **Open issues:** 2,698 · **Last push:** <1h ago

On December 18, 2026, Qwen Code released version v0.30.6, introducing a toggleable pinned popover for context usage actions and added a new percentage display for context.autoCompactThreshold in settings, enhancing user interface interactions. Additionally, the TypeScript SDK was updated to version v0.1.57, bundling the latest CLI version 0.30.6. Among the merged pull requests, notable developments include #20989, which improves live retry control to mitigate double-retry amplification, and #21141, ensuring route worker fallback functionality before parser completion. A significant new issue emerged (#21163) concerning a failure in the main CI related to raw-px font-size declarations, indicating ongoing challenges in maintaining code quality.

#### 🚀 New Releases
- [v0.30.6](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.6) Release v0.30.6
- [sdk-typescript-v0.1.57](https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.57) SDK TypeScript Release v0.1.57

#### ✅ Merged PRs
- [#20989](https://github.com/QwenLM/qwen-code/pull/20989) feat(retry,web-shell): curb double-retry amplification and surface live retry controls
- [#21141](https://github.com/QwenLM/qwen-code/pull/21141) fix(serve): route worker fallback before parser finish and pin diff matrix

#### 🐛 New Issues
- [#21163](https://github.com/QwenLM/qwen-code/issues/21163) Main CI failed: Qwen Code CI — styles/raw-px-font-size-ratchet.test.ts > … > blocks new raw-px font-size declarations in all CSS files (uppe… `status/needs-triage` `type/bug` 💬10
- [#21129](https://github.com/QwenLM/qwen-code/issues/21129) proposal(managed-agent): preserve lock isolation when moving ma_session and ma_tenant_guard to auto-increment primary keys `type/feature-request` `category/performance` `need-discussion` `area: managed` 💬5
- [#21190](https://github.com/QwenLM/qwen-code/issues/21190) deflake: packages/web-shell/client/e2e/web-shell.goal.spec.ts › keeps local queue actions inline on a narrow screen @smoke `priority/P2` `type/bug` `scope/testing` `status/ready-for-agent` 💬4
- [#21067](https://github.com/QwenLM/qwen-code/issues/21067) tool_search and tool_call report tools the session turned off as not found, so the model never learns why they are missing `priority/P2` `type/bug` `category/tools` `scope/non-interactive` 💬4
- [#21173](https://github.com/QwenLM/qwen-code/issues/21173) Endless authentication loop — browser opens a new login tab every two minutes `status/need-information` `priority/P2` `type/bug` `category/authentication` 💬3
- [#21176](https://github.com/QwenLM/qwen-code/issues/21176) Injected fake '[System Instructions]' user-turns demand cancelling live CodeMode cells; never persisted in client logs (transport-layer) `status/need-information` `priority/P2` `type/bug` `category/security` 💬3
- [#21161](https://github.com/QwenLM/qwen-code/issues/21161) Release Failed for v0.30.6 on 2026-12-17 `type/bug` `autofix/skip` 💬3
- [#21135](https://github.com/QwenLM/qwen-code/issues/21135) Web Shell: compact mode hides a turn’s artifact card when history starts mid-turn `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬3
- [#21137](https://github.com/QwenLM/qwen-code/issues/21137) Ecosystem listing proposal: Memory Cloud — cloud memory shared between Qwen Code and other AI Agents `priority/P3` `type/feature-request` `category/integration` `scope/documentation` 💬3
- [#21085](https://github.com/QwenLM/qwen-code/issues/21085) tracking(serve): split packages/cli/src/serve/server.test.ts into domain-scoped suites `priority/P2` `category/development` `scope/testing` `type/enhancement` 💬3
- [#21121](https://github.com/QwenLM/qwen-code/issues/21121) Auto-compaction cannot recover on Qwen wires: cache-sharing request sends thinking_budget against a 20,000 output cap (400), single-attempt path refuses fallback, and the 0.85 ratio trigger is unreachable on 1M windows `priority/P1` `type/bug` `category/core` `scope/token-management` 💬3
- [#21095](https://github.com/QwenLM/qwen-code/issues/21095) ci: switch remaining hosted base-image consumers to GHCR mirror (Phase 2 of #21048) `priority/P2` `status/needs-triage` `type/feature-request` `category/development` 💬3
- [#21070](https://github.com/QwenLM/qwen-code/issues/21070) Tool spans on ACP's shared loop credit permission answers to the CLI and record timed-out or failed requests as user cancels `priority/P2` `type/bug` `category/telemetry` `scope/core` 💬3
- [#21091](https://github.com/QwenLM/qwen-code/issues/21091) ask_user_question shows as a Submit/Cancel permission card without question or choices `priority/P2` `type/bug` `category/integration` `scope/zed` 💬3
- [#21078](https://github.com/QwenLM/qwen-code/issues/21078) feat(web-shell): unify sidebar attention and background status colors as theme tokens `priority/P3` `category/ui` `type/enhancement` `scope/web-shell` 💬3
- [#21174](https://github.com/QwenLM/qwen-code/issues/21174) Release Failed for v0.30.6-nightly.20261217.e5bff646 on 2026-12-17 `type/bug` `status/ready-for-agent` `autofix/skip` 💬2
- [#21168](https://github.com/QwenLM/qwen-code/issues/21168) session writer lease: Android 上 fs.link() 被 SELinux 拒绝（EACCES），删除会话报 "Session write ownership could not be verified." `priority/P2` `type/bug` `category/core` `scope/session-management` 💬2
- [#21116](https://github.com/QwenLM/qwen-code/issues/21116) An ACP background result is lost when its notice fails to display, and on the shared loop this now includes results that arrive during a prompt `priority/P2` `type/bug` `category/integration` `scope/cli` 💬2
- [#21139](https://github.com/QwenLM/qwen-code/issues/21139) tracking(mcp): support MCP Events (SEP-3415) and the MCP client fixes it depends on `type/feature-request` `scope/mcp` 💬2
- [#21136](https://github.com/QwenLM/qwen-code/issues/21136) feat(acp): support standard ACP elicitation.form for ask_user_question `priority/P2` `type/feature-request` `category/integration` 💬2
- [#21132](https://github.com/QwenLM/qwen-code/issues/21132) Web Shell: composer usage reading disappears and shifts the layout during refresh and session switch `priority/P2` `type/bug` `category/ui` `scope/web-shell` 💬2
- [#21117](https://github.com/QwenLM/qwen-code/issues/21117) bug(serve): workspace MCP restart succeeds but an existing session still cannot call tools `priority/P2` `type/bug` `category/tools` `scope/mcp` 💬2
- [#21122](https://github.com/QwenLM/qwen-code/issues/21122) edit: the model is never told that an empty old_string creates a file, so it refuses to create files when write_file is off `priority/P2` `type/bug` `category/tools` `scope/file-operations` 💬2
- [#21162](https://github.com/QwenLM/qwen-code/issues/21162) Main CI failed: Desktop Checks — Desktop Checks > … > Run desktop release tests (+7 more) `status/needs-triage` `type/bug` 💬1
- [#21166](https://github.com/QwenLM/qwen-code/issues/21166) Main CI failed: Managed Agent gate — ManagedWorkspaceAdmissionTest.internalTeamLeadPinsPrivatePolicyAndSeparatesPublicReplay(boolean, String)[1] `status/needs-triage` `type/bug`

#### 🔒 Closed Issues
- [#14724](https://github.com/QwenLM/qwen-code/issues/14724) Main CI failed: Managed Agent gate — no test identified (latest: 2026-12-17)
- [#20106](https://github.com/QwenLM/qwen-code/issues/20106) Main CI failed: Qwen Code CI — src/serve/hosted-harness-telemetry.test.ts > … > wraps extension-command approval waits in tool.blocked_on_us…
- [#20334](https://github.com/QwenLM/qwen-code/issues/20334) Main CI failed: Qwen Code CI — src/serve/server-default-bridge-wiring.test.ts > … > uses the injected monitor factory and wires its verdict …
- [#20783](https://github.com/QwenLM/qwen-code/issues/20783) Main CI failed: E2E Tests — no test identified (latest: 2026-12-17)
- [#19401](https://github.com/QwenLM/qwen-code/issues/19401) perf(serve): stream and pre-filter posted-comment-attribution transcript scans (eliminate 3.2s / +903 MB RSS spike and >512 MiB truncation)
- [#21161](https://github.com/QwenLM/qwen-code/issues/21161) Release Failed for v0.30.6 on 2026-12-17
- [#21135](https://github.com/QwenLM/qwen-code/issues/21135) Web Shell: compact mode hides a turn’s artifact card when history starts mid-turn
- [#21137](https://github.com/QwenLM/qwen-code/issues/21137) Ecosystem listing proposal: Memory Cloud — cloud memory shared between Qwen Code and other AI Agents
- [#21085](https://github.com/QwenLM/qwen-code/issues/21085) tracking(serve): split packages/cli/src/serve/server.test.ts into domain-scoped suites
- [#21095](https://github.com/QwenLM/qwen-code/issues/21095) ci: switch remaining hosted base-image consumers to GHCR mirror (Phase 2 of #21048)
- [#15753](https://github.com/QwenLM/qwen-code/issues/15753) bug(mcp): mcp.excluded ["*"] silently kills the first-party channel_loop server, with no exception syntax and no operator-visible failure
- [#21070](https://github.com/QwenLM/qwen-code/issues/21070) Tool spans on ACP's shared loop credit permission answers to the CLI and record timed-out or failed requests as user cancels
- [#21078](https://github.com/QwenLM/qwen-code/issues/21078) feat(web-shell): unify sidebar attention and background status colors as theme tokens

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

**Stars:** 396,376 · **Open issues:** 10,500 · **Last push:** <1h ago

On December 18, 2026, OpenClaw released version v2026.12.15-beta.3, enhancing gateway reliability during large session stores and resolving issues with one-time watchers misfiring. Additionally, key fixes included enforcement of native chat capability for selected models and addressing false failure alerts related to scheduled tasks. However, significant new issues were reported, such as #226377, which highlights a bug in WebChat that causes retries on a busy Codex thread without an option to halt the ongoing command, indicating potential challenges for user experience. Overall, the updates reflect ongoing improvements while acknowledging persistent issues that need attention.

#### 🚀 New Releases
- [v2026.12.15-beta.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.15-beta.3) openclaw 2026.12.15-beta.3
- [v2026.12.14](https://github.com/openclaw/openclaw/releases/tag/v2026.12.14) openclaw 2026.12.14

#### ✅ Merged PRs
- [#226379](https://github.com/openclaw/openclaw/pull/226379) fix(agents): enforce native chat capability on the selected model
- [#226540](https://github.com/openclaw/openclaw/pull/226540) fix: stop false failure alerts when a scheduled task recovers from a missing tool
- [#219869](https://github.com/openclaw/openclaw/pull/219869) docs(cli): align transports, workboard and index pages with runtime behavior
- [#226530](https://github.com/openclaw/openclaw/pull/226530) fix(exec): let Mac approvals finish before timing out node commands
- [#226534](https://github.com/openclaw/openclaw/pull/226534) fix(ui): let dependency checks validate shell content styles
- [#226548](https://github.com/openclaw/openclaw/pull/226548) refactor: remove redundant and stale test checks
- [#226500](https://github.com/openclaw/openclaw/pull/226500) fix(media): honor the request prompt for video descriptions
- [#226547](https://github.com/openclaw/openclaw/pull/226547) test(doctor): pin --fix repair of a quarantined FTS-only agent index
- [#226537](https://github.com/openclaw/openclaw/pull/226537) fix: restore a short progress update before each tool batch
- [#226493](https://github.com/openclaw/openclaw/pull/226493) test(gateway): verify warm fallback prompt and tool prefixes
- [#226492](https://github.com/openclaw/openclaw/pull/226492) fix(agents-api): forward profile guidance on conversation creation
- [#226479](https://github.com/openclaw/openclaw/pull/226479) improve(cron): test overnight openings and job order across pages
- [#226522](https://github.com/openclaw/openclaw/pull/226522) perf(gateway): skip superseded sessions during yield sweeps
- [#226418](https://github.com/openclaw/openclaw/pull/226418) fix: release chat history memory when a turn ends
- [#226449](https://github.com/openclaw/openclaw/pull/226449) fix: try fallback models when a service tier is unsupported
- [#226487](https://github.com/openclaw/openclaw/pull/226487) refactor(test): share compiler lifetime tracking across plugin checks
- [#226482](https://github.com/openclaw/openclaw/pull/226482) improve(ci): verify the package passed to Telegram acceptance
- [#224948](https://github.com/openclaw/openclaw/pull/224948) docs(providers): shorten OpenAI-compatible provider pages (batch 3)
- [#226496](https://github.com/openclaw/openclaw/pull/226496) refactor(ui): remove the unused activity pulse animation
- [#226515](https://github.com/openclaw/openclaw/pull/226515) perf(sessions): avoid copying the transcript backlog on every page
- [#226528](https://github.com/openclaw/openclaw/pull/226528) refactor: remove unused script fixture inputs
- [#226499](https://github.com/openclaw/openclaw/pull/226499) refactor(perf): share heap sampling and reuse benchmark totals
- [#226481](https://github.com/openclaw/openclaw/pull/226481) improve(matrix): catch empty or incomplete nested message chunks
- [#226485](https://github.com/openclaw/openclaw/pull/226485) chore: update moved test paths and remove retired Knip entries
- [#226508](https://github.com/openclaw/openclaw/pull/226508) fix(codex): keep Ask User within the turn startup budget
- [#226498](https://github.com/openclaw/openclaw/pull/226498) improve(cli): avoid copying every row in session cleanup previews
- [#226494](https://github.com/openclaw/openclaw/pull/226494) refactor(ui): share chat Gateway client lifecycles and wait clock setup
- [#226474](https://github.com/openclaw/openclaw/pull/226474) fix(security): recommend Node 26.15.1 and 24.24.0 (CVE-2026-143945)
- [#226488](https://github.com/openclaw/openclaw/pull/226488) refactor(tests): share Gateway peer and agent fallback setup
- [#225745](https://github.com/openclaw/openclaw/pull/225745) fix(agents): preserve idle checkpoint prompts across midnight
- [#226514](https://github.com/openclaw/openclaw/pull/226514) fix(agents): keep the answered-wait message private
- [#226501](https://github.com/openclaw/openclaw/pull/226501) perf(sessions): copy context rows after applying the event limit
- [#226480](https://github.com/openclaw/openclaw/pull/226480) refactor(config): remove empty cache resets from agent cleanup and tests
- [#226511](https://github.com/openclaw/openclaw/pull/226511) fix(docs): restore the scheduled workflow word-budget check
- [#226486](https://github.com/openclaw/openclaw/pull/226486) fix(media): explain when a sign-in cannot generate media
- [#226483](https://github.com/openclaw/openclaw/pull/226483) improve(ui): avoid rechecking carried running sessions on Activity refresh
- [#226512](https://github.com/openclaw/openclaw/pull/226512) refactor: remove redundant core test assertions
- [#226060](https://github.com/openclaw/openclaw/pull/226060) fix: let idle Gateways suspend without timing out
- [#226509](https://github.com/openclaw/openclaw/pull/226509) fix: keep model tests on a live plugin cache
- [#226489](https://github.com/openclaw/openclaw/pull/226489) perf(cli): copy only visible session metadata for JSON output
- [#226477](https://github.com/openclaw/openclaw/pull/226477) refactor: remove redundant core test table inputs
- [#226342](https://github.com/openclaw/openclaw/pull/226342) fix(qa): preserve Telegram media finals during completion checks
- [#218307](https://github.com/openclaw/openclaw/pull/218307) fix(cli): report result-required NO_REPLY as a missing result, not an empty provider reply
- [#226476](https://github.com/openclaw/openclaw/pull/226476) perf(cli): release model catalogs as session rows finish
- [#216302](https://github.com/openclaw/openclaw/pull/216302) perf(ios): bound opening history without shrinking recovery windows
- [#226471](https://github.com/openclaw/openclaw/pull/226471) fix(web): let sandboxed agents use enabled search and fetch providers
- [#226475](https://github.com/openclaw/openclaw/pull/226475) fix: keep chat file-link checks from blocking the Gateway
- [#226450](https://github.com/openclaw/openclaw/pull/226450) fix: keep queued automations running after chat compaction
- [#226068](https://github.com/openclaw/openclaw/pull/226068) refactor: replace Kova performance validation with QA Lab
- [#226287](https://github.com/openclaw/openclaw/pull/226287) fix: complete QA performance profiling without readback timeouts
- [#226462](https://github.com/openclaw/openclaw/pull/226462) perf(gateway): reuse current terminal previews during session backfill
- [#226455](https://github.com/openclaw/openclaw/pull/226455) fix(infra): skip redundant fetches for locally written Git blobs
- [#225441](https://github.com/openclaw/openclaw/pull/225441) fix: close a helper's wait when its parent answers with a followup
- [#226310](https://github.com/openclaw/openclaw/pull/226310) feat(browser): mute tabs the agent opens and let you control sound from each tab
- [#226464](https://github.com/openclaw/openclaw/pull/226464) fix: keep background services running when durable execution is unavailable
- [#226469](https://github.com/openclaw/openclaw/pull/226469) fix(ci): preserve more dependency graphs in large captures
- [#226417](https://github.com/openclaw/openclaw/pull/226417) improve: help agents trace missed intent and skip routine tool narration
- [#226372](https://github.com/openclaw/openclaw/pull/226372) fix(models): keep aliases with the selected catalog entry
- [#226385](https://github.com/openclaw/openclaw/pull/226385) fix(llama-cpp): match setup and size to the selected source
- [#224945](https://github.com/openclaw/openclaw/pull/224945) docs: merge the skills pages
- [#226460](https://github.com/openclaw/openclaw/pull/226460) fix: stop the session menu export from failing the production dead-code check
- [#226429](https://github.com/openclaw/openclaw/pull/226429) fix: prevent scheduled agents from repeating writes after failure
- [#226465](https://github.com/openclaw/openclaw/pull/226465) chore(i18n): refresh native locales
- [#226433](https://github.com/openclaw/openclaw/pull/226433) fix(codex): keep registration from loading the harness runtime
- [#226457](https://github.com/openclaw/openclaw/pull/226457) refactor: remove unused script fixture variants
- [#226431](https://github.com/openclaw/openclaw/pull/226431) fix: let ready plugins reload while others are busy
- [#225802](https://github.com/openclaw/openclaw/pull/225802) fix: keep workspace .env files from changing temporary directories
- [#225872](https://github.com/openclaw/openclaw/pull/225872) fix: apply newer npm releases when rerunning the Linux installer
- [#226434](https://github.com/openclaw/openclaw/pull/226434) fix(ci): keep descriptor cleanup checks stable across inode reuse
- [#208426](https://github.com/openclaw/openclaw/pull/208426) fix: show native Talk start and send failures on the macOS orb
- [#226423](https://github.com/openclaw/openclaw/pull/226423) perf(infra): batch missing blobs for three-tree merge previews
- [#226416](https://github.com/openclaw/openclaw/pull/226416) chore: stop temporary paths from failing Doctor output tests
- [#216058](https://github.com/openclaw/openclaw/pull/216058) fix: keep the page usable when a docked panel is wide
- [#226448](https://github.com/openclaw/openclaw/pull/226448) fix(ui): cover copy in failed reply recovery tests
- [#226419](https://github.com/openclaw/openclaw/pull/226419) improve: show what Codex observed before a chat handoff timed out
- [#223471](https://github.com/openclaw/openclaw/pull/223471) fix(ui): show full MCP App confirmation content and reveal invisible characters
- [#226405](https://github.com/openclaw/openclaw/pull/226405) perf(sessions): release branch entries before replaying custom events
- [#224875](https://github.com/openclaw/openclaw/pull/224875) docs: trim Control UI offline and macOS webchat pages
- [#226014](https://github.com/openclaw/openclaw/pull/226014) feat(agents): scale default context handoff cap dynamically by destination model window
- [#226404](https://github.com/openclaw/openclaw/pull/226404) fix(update): name what a foreign recovery capture recorded
- [#226425](https://github.com/openclaw/openclaw/pull/226425) improve(ui): skip Activity footer lookups when Running adds no sessions
- [#226409](https://github.com/openclaw/openclaw/pull/226409) test(sqlite): preserve native iterator cleanup in statement counters
- [#226415](https://github.com/openclaw/openclaw/pull/226415) fix(workers): stop nodes while provider writes settle
- [#226414](https://github.com/openclaw/openclaw/pull/226414) fix: stop the first turn after a plugin reload from freezing the Gateway while it reads the plugin package
- [#224870](https://github.com/openclaw/openclaw/pull/224870) docs(providers): shorten OpenAI-compatible provider pages (batch 2)
- [#226420](https://github.com/openclaw/openclaw/pull/226420) refactor: simplify core test fixtures and assertions
- [#226382](https://github.com/openclaw/openclaw/pull/226382) fix: keep Linux Gateways responsive when Codex starts
- [#225712](https://github.com/openclaw/openclaw/pull/225712) feat: drag an existing chat under another chat or back out
- [#226123](https://github.com/openclaw/openclaw/pull/226123) fix(codex): keep other chats running when a handoff times out
- [#226238](https://github.com/openclaw/openclaw/pull/226238) fix(ios): make the saved chat header fully tappable
- [#226408](https://github.com/openclaw/openclaw/pull/226408) refactor: remove duplicate utility route cases
- [#226402](https://github.com/openclaw/openclaw/pull/226402) chore: use synthetic session links in Control UI tests and URL examples
- [#225622](https://github.com/openclaw/openclaw/pull/225622) Reserve Vertex location for trusted environment sources
- [#226400](https://github.com/openclaw/openclaw/pull/226400) fix(agents): use the managed checkout for native side question sandboxes
- [#226403](https://github.com/openclaw/openclaw/pull/226403) improve(ui): skip retained rows when collecting Running extras
- [#225955](https://github.com/openclaw/openclaw/pull/225955) fix: summarize chat history before it leaves the context window
- [#226397](https://github.com/openclaw/openclaw/pull/226397) fix(gateway): continue yield sweeps after session writer conflicts
- [#226376](https://github.com/openclaw/openclaw/pull/226376) fix: admit independent interrupted turns concurrently after a Gateway restart
- [#226399](https://github.com/openclaw/openclaw/pull/226399) fix(memory): restore the Doctor filesystem boundary check
- [#226401](https://github.com/openclaw/openclaw/pull/226401) test: remove unused script fixture inputs
- [#226387](https://github.com/openclaw/openclaw/pull/226387) fix(agents): wait for wake capacity on stored exec retries
- [#226311](https://github.com/openclaw/openclaw/pull/226311) fix: explain why custom-path Gateway service updates are refused
- [#226006](https://github.com/openclaw/openclaw/pull/226006) fix: resume interrupted scheduled work after a Gateway restart
- [#225625](https://github.com/openclaw/openclaw/pull/225625) fix(gateway): bind setup delivery retries to the current enrollment
- [#226165](https://github.com/openclaw/openclaw/pull/226165) fix(infra): share device cleanup when removing the last role
- [#226393](https://github.com/openclaw/openclaw/pull/226393) perf(cli): bound saved catalog reads in session listings
- [#226396](https://github.com/openclaw/openclaw/pull/226396) test: remove assertions implied by retained checks
- [#226381](https://github.com/openclaw/openclaw/pull/226381) fix(gateway): distinguish invalid worker tool catalogs
- [#226237](https://github.com/openclaw/openclaw/pull/226237) refactor(ios): extract inline link font selection
- [#226386](https://github.com/openclaw/openclaw/pull/226386) fix(ci): await the late picker storage rejection
- [#226378](https://github.com/openclaw/openclaw/pull/226378) fix(gateway): recheck owner contents after path verification
- [#226232](https://github.com/openclaw/openclaw/pull/226232) fix: explain when Codex is waiting to reopen a chat
- [#226375](https://github.com/openclaw/openclaw/pull/226375) fix(ci): restore dependency checks after Dreaming removal
- [#226383](https://github.com/openclaw/openclaw/pull/226383) fix(test): restore session memory sync tests after Dreaming removal
- [#224610](https://github.com/openclaw/openclaw/pull/224610) docs(updates): merge the update recovery pages into one
- [#223960](https://github.com/openclaw/openclaw/pull/223960) fix(exec): keep saved approvals scoped to the approved working directory
- [#226380](https://github.com/openclaw/openclaw/pull/226380) improve(ui): reuse the compact session field list
- [#225628](https://github.com/openclaw/openclaw/pull/225628) Warn about broad BusyBox and Toybox rules in the approvals CLI
- [#225556](https://github.com/openclaw/openclaw/pull/225556) Reserve Node compile cache settings for trusted environments
- [#225010](https://github.com/openclaw/openclaw/pull/225010) fix(infer): resolve media header-mode request.auth value SecretRefs in local CLI
- [#226363](https://github.com/openclaw/openclaw/pull/226363) perf(logging): release completed batches before the queue drains
- [#226011](https://github.com/openclaw/openclaw/pull/226011) fix: let agents edit Git worktrees while keeping Git metadata read-only
- [#226334](https://github.com/openclaw/openclaw/pull/226334) fix(ci): let native dashboard checks wait for their document
- [#226359](https://github.com/openclaw/openclaw/pull/226359) perf(plugin-state): skip the writer for known missing deletes
- [#216667](https://github.com/openclaw/openclaw/pull/216667) docs(queue-steering): align guide with the intentional Queued caption
- [#226338](https://github.com/openclaw/openclaw/pull/226338) fix(usage): keep cache coverage in detail rows and CSV exports
- [#226370](https://github.com/openclaw/openclaw/pull/226370) refactor(tests): simplify and isolate script fixtures
- [#225814](https://github.com/openclaw/openclaw/pull/225814) fix: keep disk checks working for container-hosted sessions
- [#226354](https://github.com/openclaw/openclaw/pull/226354) fix(reply): preserve a resolved model when rechecking a queued probe
- [#226358](https://github.com/openclaw/openclaw/pull/226358) fix(knowledge): identify changed vault roots behind pending publications
- [#226353](https://github.com/openclaw/openclaw/pull/226353) fix(state): report slow lease heartbeat transactions to the host
- [#226350](https://github.com/openclaw/openclaw/pull/226350) fix(agentsapi): retain cache coverage across turn reconciliation
- [#226356](https://github.com/openclaw/openclaw/pull/226356) fix: settle finished sessions before restarting interrupted turns
- [#226348](https://github.com/openclaw/openclaw/pull/226348) fix(compaction): shorten cold retries when the provider omits the token count
- [#225241](https://github.com/openclaw/openclaw/pull/225241) fix(compaction): keep user requests when large tool calls crowd out history
- [#226352](https://github.com/openclaw/openclaw/pull/226352) fix(ollama): preserve the selected namespace on custom chat routes
- [#226360](https://github.com/openclaw/openclaw/pull/226360) fix(ci): check full Meta inventory outside model search
- [#226340](https://github.com/openclaw/openclaw/pull/226340) chore: recognize successful updates in native upgrade checks
- [#226343](https://github.com/openclaw/openclaw/pull/226343) fix(agents): select idle checkpoint recovery guidance at adoption
- [#226355](https://github.com/openclaw/openclaw/pull/226355) refactor(tests): trim unused fixture setup and helper inputs
- [#226357](https://github.com/openclaw/openclaw/pull/226357) chore(i18n): refresh native locales
- [#226336](https://github.com/openclaw/openclaw/pull/226336) fix: stop 1Password reads when a turn is cancelled
- [#226326](https://github.com/openclaw/openclaw/pull/226326) fix(litellm): keep advertised deployment limits through setup and refresh
- [#219833](https://github.com/openclaw/openclaw/pull/219833) fix(ui): keep the sign-in logo still when reduced motion is requested
- [#226346](https://github.com/openclaw/openclaw/pull/226346) refactor(tests): simplify and isolate fixture data
- [#226322](https://github.com/openclaw/openclaw/pull/226322) fix: stop repeating helper results when another helper finishes before a retry
- [#224541](https://github.com/openclaw/openclaw/pull/224541) docs(platforms): remove retired and legacy sections
- [#226332](https://github.com/openclaw/openclaw/pull/226332) perf(state): batch the first periodic heartbeat after lease activation
- [#226339](https://github.com/openclaw/openclaw/pull/226339) fix: let plugins activate without waiting for unchanged plugins
- [#223961](https://github.com/openclaw/openclaw/pull/223961) fix: count tool descriptions in context breakdown
- [#222218](https://github.com/openclaw/openclaw/pull/222218) refactor(memory): remove bundled Dreaming and preserve manual session imports
- [#226324](https://github.com/openclaw/openclaw/pull/226324) perf(sessions): yield queued cold cleanup within a shared wait budget
- [#226327](https://github.com/openclaw/openclaw/pull/226327) fix(plugin-state): read observations without taking the SQLite writer
- [#226337](https://github.com/openclaw/openclaw/pull/226337) improve(ui): reuse the session row observation when merging fields
- [#225823](https://github.com/openclaw/openclaw/pull/225823) fix: keep the Gateway running when one agent's database is corrupt
- [#226325](https://github.com/openclaw/openclaw/pull/226325) fix(agents): preserve measured cache reads across empty prompts
- [#224801](https://github.com/openclaw/openclaw/pull/224801) docs(control-ui): trim settings
- [#226320](https://github.com/openclaw/openclaw/pull/226320) fix(memory): align embedding index and request model identities
- [#226333](https://github.com/openclaw/openclaw/pull/226333) refactor(tests): simplify and isolate test fixtures
- [#226331](https://github.com/openclaw/openclaw/pull/226331) feat: show plugin install steps in chat
- [#226330](https://github.com/openclaw/openclaw/pull/226330) improve: preview plugins from template details and chat
- [#225851](https://github.com/openclaw/openclaw/pull/225851) fix(sessions): apply the same visibility to both names for the main session
- [#226315](https://github.com/openclaw/openclaw/pull/226315) fix(worktrees): group interrupted creations in cleanup stall warnings
- [#218967](https://github.com/openclaw/openclaw/pull/218967) fix(agents): keep model-switch notices out of private completion history
- [#226303](https://github.com/openclaw/openclaw/pull/226303) perf(worktrees): cache checkout policy, filesystem probe, and target branch checks
- [#226318](https://github.com/openclaw/openclaw/pull/226318) perf(gateway): remove a redundant state-owner lock check
- [#226317](https://github.com/openclaw/openclaw/pull/226317) fix: show why bounded Codex app-servers start
- [#226219](https://github.com/openclaw/openclaw/pull/226219) improve: show why a Codex turn could not confirm Stop
- [#226239](https://github.com/openclaw/openclaw/pull/226239) fix(codex): resume the same chat when its shutdown notice is lost
- [#226305](https://github.com/openclaw/openclaw/pull/226305) fix(qa): restore dependency checks for QA Lab performance tools
- [#226306](https://github.com/openclaw/openclaw/pull/226306) perf(worktrees): reject retired receipt size changes before hashing
- [#226316](https://github.com/openclaw/openclaw/pull/226316) fix: remove the tooltip from automation actions in chat
- [#224791](https://github.com/openclaw/openclaw/pull/224791) docs(channels): make pairing and groups the canonical access control pages
- [#226307](https://github.com/openclaw/openclaw/pull/226307) fix(agents): preserve tool policy through compaction

#### 🐛 New Issues
- [#225697](https://github.com/openclaw/openclaw/issues/225697) agent DB schema ensure fails under container seccomp/Landlock sandbox (OpenShell): fts5 shadow-table CANTOPEN on fresh state `P2` `impact:crash-loop` `issue-rating: 🦪 silver shellfish` 💬5
- [#226377](https://github.com/openclaw/openclaw/issues/226377) [Bug]: WebChat retries a busy Codex thread for 9 minutes per send with no way to stop the surviving background command `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬4
- [#225626](https://github.com/openclaw/openclaw/issues/225626) [Bug]: Active Goal continuation collides with progress-card refresh and repeatedly hits restricted run tool surface `P2` `impact:session-state` `issue-rating: 🦪 silver shellfish` 💬4
- [#226527](https://github.com/openclaw/openclaw/issues/226527) [Bug]: `openclaw update --yes` exits 1 on malformed SQLite state without identifying the database or recovery steps `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#226031](https://github.com/openclaw/openclaw/issues/226031) Add TransRouter as a built-in OpenAI-compatible model provider `P3` `impact:auth-provider` 💬3
- [#226361](https://github.com/openclaw/openclaw/issues/226361) MCP `get_reply` keeps reporting `running` after Gateway logs show terminal authentication failure `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬3
- [#226064](https://github.com/openclaw/openclaw/issues/226064) [Bug]: `openclaw update status` shows two "Active release" rows for the same release after an update on npm installs `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬3
- [#225781](https://github.com/openclaw/openclaw/issues/225781) Config settings are removed across upgrades without telling the operator `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬3
- [#225869](https://github.com/openclaw/openclaw/issues/225869) [Bug]: Mobile WebChat cuts off long final replies with a literal "...(truncated)..." despite complete assistant context `P2` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬3
- [#226523](https://github.com/openclaw/openclaw/issues/226523) Production dead-code check flags shell content styles `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬2
- [#226491](https://github.com/openclaw/openclaw/issues/226491) Model tests reuse retired plugin metadata snapshots `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#226309](https://github.com/openclaw/openclaw/issues/226309) [Bug]: PostgreSQL store deletes a session's earlier trajectory runtime events on append (SUM() returns NUMERIC text, which is string-concatenated in prepareSqliteTrajectoryRuntimeWindow) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#225739](https://github.com/openclaw/openclaw/issues/225739) Design: keep yielded commands alive across Gateway restarts (Phase 2 of #214626) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#226451](https://github.com/openclaw/openclaw/issues/226451) [Bug]: Discord message dropped when channels.modelByChannel edit restarts the Discord provider `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬2
- [#226424](https://github.com/openclaw/openclaw/issues/226424) [Bug]: Control UI agent-rail card preview stays stale for non-default agents `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#226139](https://github.com/openclaw/openclaw/issues/226139) Gateway CI: intermittent pre-hello close in Codex model catalog test under load `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#225847](https://github.com/openclaw/openclaw/issues/225847) Prompt-cache keep-warm admits thinking-enabled Anthropic-route sessions it can never prewarm, retries the deterministic refusal 3x, and backs off the whole provider for 15 minutes `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#226298](https://github.com/openclaw/openclaw/issues/226298) feat(agents): support native plugin session forks on ACPX / AgentHarnessV2 harnesses `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#226040](https://github.com/openclaw/openclaw/issues/226040) [Bug]: `openclaw update` refused for invalid config prints `unrecognized key <key>` instead of the key name, and 2026.12.14 records it as `database-schema-preflight` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#226207](https://github.com/openclaw/openclaw/issues/226207) [Bug]: config set provider builder silently discards incompatible --provider-* flags `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#226103](https://github.com/openclaw/openclaw/issues/226103) [Feature]: Configurable bind host for the portal wildcard ingress listener (Kubernetes/Envoy fronting) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#226056](https://github.com/openclaw/openclaw/issues/226056) agent exec: post-close "Auth profile read requested an uncaptured shared owner" (runtime-read.ts:414) `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬2
- [#225884](https://github.com/openclaw/openclaw/issues/225884) memory index --force ignores SIGTERM: drainSignalExitBarriers waits for the full reindex (2018 s) and then publishes it `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#225885](https://github.com/openclaw/openclaw/issues/225885) [Feature]: progress and ETA for offline memory index --force (8018 s run with no progress output) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#226020](https://github.com/openclaw/openclaw/issues/226020) [Bug]: skills/plugins install --force permanently deletes input source directory or archive when it lies inside the install target `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬2
- [#226009](https://github.com/openclaw/openclaw/issues/226009) [Bug]: MS Teams group tool policy fallback leaks another team's channels["*"] wildcard across teams `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#226010](https://github.com/openclaw/openclaw/issues/226010) [Bug]: session.sendPolicy deny rules and fail-closed peer-shape guard are bypassed by session key casing or leading whitespace `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬2
- [#225779](https://github.com/openclaw/openclaw/issues/225779) doctor --fix during a release-line update is slow, silent and hard to tell from a hang `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬2
- [#225996](https://github.com/openclaw/openclaw/issues/225996) [Bug]: Feishu group tool and mention policies ignore per-account and defaultAccount configuration `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬2
- [#225832](https://github.com/openclaw/openclaw/issues/225832) Update failure: requested (2026.12.14) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#225959](https://github.com/openclaw/openclaw/issues/225959) Windows: exec tool hangs forever (PENDING) while gateway event loop util=1 — update custody mis-detects a recycled PID, and update activation re-scans plugins + writes full migration snapshots on every restart `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬2
- [#225868](https://github.com/openclaw/openclaw/issues/225868) [Bug]: Control UI repeatedly aborts and re-sends sidebar pull-request subscriptions before acknowledgment `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬2
- [#225585](https://github.com/openclaw/openclaw/issues/225585) [Bug]: Embedded runner: a persisted inter-session turn discards `before_prompt_build.prependContext` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬2
- [#225532](https://github.com/openclaw/openclaw/issues/225532) Update failure: outcome (2026.12.10) `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:ux-friction` 💬2
- [#226565](https://github.com/openclaw/openclaw/issues/226565) [Bug]: Intermittent shutdown persistence timeout in subagent product test `bug` `clawsweeper:intake:bug` `clawsweeper:intake:needs-repro` 💬1
- [#226561](https://github.com/openclaw/openclaw/issues/226561) PowerShell beta Node rejection test reaches the package stage `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro` 💬1
- [#226558](https://github.com/openclaw/openclaw/issues/226558) [Bug]: Update run records waiting-for-active-work ending before it starts and restarting starting before activating completes `clawsweeper:intake:bug` 💬1
- [#226559](https://github.com/openclaw/openclaw/issues/226559) [Bug]: openclaw update opens a fresh Gateway WebSocket for every progress poll (109 connections in one update) `clawsweeper:intake:bug` 💬1
- [#226549](https://github.com/openclaw/openclaw/issues/226549) Muse approval display fields can contain lone surrogates when truncating astral characters `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226552](https://github.com/openclaw/openclaw/issues/226552) [Bug]: Mid-turn context-engine assembly omits contextEnginePluginId, denying configured plugin LLM model overrides `P2` `clawsweeper:source-repro` `impact:session-state` `impact:auth-provider` 💬1
- [#226539](https://github.com/openclaw/openclaw/issues/226539) Claude CLI mid-turn session forks fall back to recap-only without cache reuse or tool visibility `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226545](https://github.com/openclaw/openclaw/issues/226545) [Feature]: Reduce JPEG payload growth when resizing images for model prompts `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226531](https://github.com/openclaw/openclaw/issues/226531) [Bug]: OpenAI memory embedding adapter omits resolveIndexIdentity, causing cold-read model mismatches for provider-prefixed models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226535](https://github.com/openclaw/openclaw/issues/226535) [Bug]: openclaw mcp show/doctor/probe crashes with TypeError when given an unconfigured Object.prototype name like constructor `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226533](https://github.com/openclaw/openclaw/issues/226533) Claude CLI turns refuse automations for a caller-scoped grant that the embedded runtime honors `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#226507](https://github.com/openclaw/openclaw/issues/226507) Native Codex Ask User can exhaust the turn startup budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `clawsweeper:needs-live-repro` 💬1
- [#226513](https://github.com/openclaw/openclaw/issues/226513) Production dead-export check flags the answered-message wait result `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226517](https://github.com/openclaw/openclaw/issues/226517) Codex transcript retention regression can time out in the hourly extension shard `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🦪 silver shellfish` 💬1
- [#225744](https://github.com/openclaw/openclaw/issues/225744) Idle compaction can put the new date after the checkpoint instruction `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226510](https://github.com/openclaw/openclaw/issues/226510) [Docs Bug]: Scheduled workflows page fails the docs budget check `bug` `docs` `P3` `clawsweeper:no-new-fix-pr` 💬1
- [#226502](https://github.com/openclaw/openclaw/issues/226502) [Bug]: DuckDuckGo web_search always fails — `html.duckduckgo.com` returns the 202 "anomaly" page for the plugin's `openclaw-duckduckgo/...` User-Agent `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226504](https://github.com/openclaw/openclaw/issues/226504) feat(exec): support bare node executables and relaxed auto-review binding `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225917](https://github.com/openclaw/openclaw/issues/225917) [Bug]: gateway suspend counts its own ws:preauth connection and never reaches idle (2026.12.6) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-info` 💬1
- [#225818](https://github.com/openclaw/openclaw/issues/225818) [Bug]: Android app Terminal drops all typed letters/digits; only Enter reaches the PTY `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226503](https://github.com/openclaw/openclaw/issues/226503) [Bug]: Node auto-reviewed exec approvals briefly flash as human approval cards in Control UI `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226505](https://github.com/openclaw/openclaw/issues/226505) [Bug]: Telegram media fetch failure can block per-chat ingress lane `impact:message-loss` 💬1
- [#225703](https://github.com/openclaw/openclaw/issues/225703) Recover source dependency evidence for compiled CI workers `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#226467](https://github.com/openclaw/openclaw/issues/226467) Production dead-code check fails on an unused app-shell export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226463](https://github.com/openclaw/openclaw/issues/226463) [Bug]: Durable services can fail to launch when falling back to ordinary execution `bug` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#226459](https://github.com/openclaw/openclaw/issues/226459) Production dead-code check fails on a stale session menu export `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226453](https://github.com/openclaw/openclaw/issues/226453) [Docs Bug]: iMessage config example shows service and region without explaining them `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226432](https://github.com/openclaw/openclaw/issues/226432) Codex registration loads the live harness runtime before a turn starts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226447](https://github.com/openclaw/openclaw/issues/226447) Real-Gateway checks fail on failed reply recovery actions `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226427](https://github.com/openclaw/openclaw/issues/226427) Model config changes capture plugin package files on the Gateway main thread during config-repair planning `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#226426](https://github.com/openclaw/openclaw/issues/226426) Gateway freezes for seconds during plugins install because the plugin report captures the package on the main thread `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226410](https://github.com/openclaw/openclaw/issues/226410) Control UI: Add Fork from here beside Add reaction on chat messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:linked-pr-open` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#226411](https://github.com/openclaw/openclaw/issues/226411) [Docs Bug]: LiteLLM page doesn't document that setup and refresh adopt proxy-advertised token limits `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226398](https://github.com/openclaw/openclaw/issues/226398) [Bug]: Memory Core Doctor fails the filesystem import boundary check `bug` `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` 💬1
- [#226364](https://github.com/openclaw/openclaw/issues/226364) [Feature]: Let maintainers connect Discord DMs through their Team profile without per-user approval `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#226392](https://github.com/openclaw/openclaw/issues/226392) [Bug]: Steering messages sent during a long tool call are rejected with tool_boundary_timeout and never reach the transcript `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `impact:message-loss` 💬1
- [#226395](https://github.com/openclaw/openclaw/issues/226395) [Docs Bug]: plugins init --type option table missing feature value `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226390](https://github.com/openclaw/openclaw/issues/226390) Inbound media downloads have no whole-download deadline: a trickling host holds the transfer open forever `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#226374](https://github.com/openclaw/openclaw/issues/226374) Scheduled dependency check reports unused exports after Dreaming removal `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226368](https://github.com/openclaw/openclaw/issues/226368) [Docs Bug]: CONTRIBUTING asks for "Allow edits by maintainers", which a PR from an organization-owned fork cannot offer `no-stale` `P3` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226369](https://github.com/openclaw/openclaw/issues/226369) [Bug]: Stale inherited loopback proxy breaks Codex routing discovery under systemd `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` 💬1
- [#226347](https://github.com/openclaw/openclaw/issues/226347) [Bug]: refused sessions_yield (already_pending) after a successful in-turn delivery posts a false "No answer was returned" notice and logs replyResolver outcome=error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226335](https://github.com/openclaw/openclaw/issues/226335) [Feature]: Give each guest one place in the queue for limited cloud workers `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#226323](https://github.com/openclaw/openclaw/issues/226323) Update failure: validating (2026.12.13) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#226304](https://github.com/openclaw/openclaw/issues/226304) QA Lab performance tools fail the main dependency check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226299](https://github.com/openclaw/openclaw/issues/226299) Abandoned cleanup hook leaves orphaned lease and deadlocks dispose()/work.drain() on retry 💬1
- [#226296](https://github.com/openclaw/openclaw/issues/226296) Scheduled plugin contract check fails for the OpenAI startup fallback `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226057](https://github.com/openclaw/openclaw/issues/226057) [Bug]: Control UI: Tried to bind to LAN for iOS app QR code broke the gateway connection `bug` `regression` `clawsweeper:needs-info` `P0` 💬1
- [#226285](https://github.com/openclaw/openclaw/issues/226285) [Feature]: Read-only monitoring of WhatsApp Channel (Newsletter) posts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#226277](https://github.com/openclaw/openclaw/issues/226277) Worktree snapshot follow-ups: reservation-aware zero-byte admission, sandbox attribute diff timing, statfs test `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226274](https://github.com/openclaw/openclaw/issues/226274) macOS pairing panel repeats for an already-paired node while node.pair.list pending is empty `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#226270](https://github.com/openclaw/openclaw/issues/226270) [Bug]: Individually backtick-quoted MEDIA: attachment lists collapse or drop files `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226220](https://github.com/openclaw/openclaw/issues/226220) Gateway install and refresh tests fail under Bun on Linux `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226244](https://github.com/openclaw/openclaw/issues/226244) [Bug]: Memory Wiki generates incorrect native links for filenames with literal percent escapes `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226251](https://github.com/openclaw/openclaw/issues/226251) Knowledge agent tool definitions exceed the context budget `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226224](https://github.com/openclaw/openclaw/issues/226224) [Bug]: `channels login` and `channels logout` accept a display name or padded --account, and a padded value clears a different account than the one printed `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:source-repro` 💬1
- [#226230](https://github.com/openclaw/openclaw/issues/226230) Session watchdog aborts the turn right after a provider-requested retry wait (semantic_stall), then stalled-turn-recovery replays tools `bug` `bug:behavior` `P1` `clawsweeper:no-new-fix-pr` 💬1
- [#226228](https://github.com/openclaw/openclaw/issues/226228) Slack socket mode: num_connections > 1 after reconnect only logs once; events lost to extra connection while channel reports healthy `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226227](https://github.com/openclaw/openclaw/issues/226227) Slack: permanent Web API errors (e.g. views.publish not_enabled) retried forever by ingress spool, blocking that user's DM lane `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226229](https://github.com/openclaw/openclaw/issues/226229) [Bug]: GitHub Copilot HTTP 400 model_not_supported ends the turn without trying the configured fallback `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226217](https://github.com/openclaw/openclaw/issues/226217) [Bug]: voice_call places an outbound call when action is missing or unrecognized `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#226212](https://github.com/openclaw/openclaw/issues/226212) Discord: let message channel-edit close/lock threads and forum posts (archived, locked) `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `maturity:stable` 💬1
- [#226203](https://github.com/openclaw/openclaw/issues/226203) Windows CI: intermittent workspace result ref serialization timeout and cleanup EPERM `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#226195](https://github.com/openclaw/openclaw/issues/226195) Update failure: requested (2026.12.1) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#226180](https://github.com/openclaw/openclaw/issues/226180) Update failure: repairing (2026.12.11) `clawsweeper:needs-info` `P0` `issue-rating: 🦪 silver shellfish` `impact:ux-release-blocker` 💬1
- [#226175](https://github.com/openclaw/openclaw/issues/226175) [Bug]: Web Terminal copies soft wraps as hard newlines `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#225783](https://github.com/openclaw/openclaw/issues/225783) Large tool results spill to /tmp, outside the agent sandbox, and are lost to the turn `P2` `clawsweeper:needs-info` `issue-rating: 🦪 silver shellfish` `impact:other` 💬1
- [#226159](https://github.com/openclaw/openclaw/issues/226159) memory forget --session silently deletes all subsequent content to EOF after a plain Session ID line `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬1
- [#226162](https://github.com/openclaw/openclaw/issues/226162) Disabled IRC accounts still connect and send outbound messages `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#226155](https://github.com/openclaw/openclaw/issues/226155) Remember the last-viewed conversation when switching agents `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226166](https://github.com/openclaw/openclaw/issues/226166) [Bug]: Default reset can erase the workspace or agent database inside the credentials directory `no-stale` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` `clawsweeper:source-repro` 💬1
- [#226157](https://github.com/openclaw/openclaw/issues/226157) [Bug]: Slack DM text /steer waits for the active turn to finish before reply resolution `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#226144](https://github.com/openclaw/openclaw/issues/226144) cron.update accepts invalid command argv and silently keeps running the previous command `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226013](https://github.com/openclaw/openclaw/issues/226013) Memory index is rebuilt for documented provider-qualified embedding models `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226135](https://github.com/openclaw/openclaw/issues/226135) Fall back to a compatible model when the active runtime refuses workspace-only access `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226131](https://github.com/openclaw/openclaw/issues/226131) Signal SSE stream drops valid events when coalesced chunks exceed 1 MiB `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226129](https://github.com/openclaw/openclaw/issues/226129) [Bug]: backup restore rejects PostgreSQL backups: agent database min_reader must be a safe integer `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225988](https://github.com/openclaw/openclaw/issues/225988) browser snapshot --limit is silently ignored on the default AI format `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226120](https://github.com/openclaw/openclaw/issues/226120) Disabled Microsoft Teams account with an unresolved SecretRef crashes conversations.list and channels capabilities `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226098](https://github.com/openclaw/openclaw/issues/226098) Forking a session drops its cross-session communication restrictions `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#226059](https://github.com/openclaw/openclaw/issues/226059) Bun CI: intermittent empty local service probe observations in provider-local-service.auth.test.ts `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#226055](https://github.com/openclaw/openclaw/issues/226055) [Feature]: Migrate OpenAI TTS to Realtime API before January 6, 2027 model shutdown `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225754](https://github.com/openclaw/openclaw/issues/225754) infer tts convert --output silently overwrites unrelated existing files when the returned audio extension differs `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225496](https://github.com/openclaw/openclaw/issues/225496) Remote worker skill uploads block the Gateway main thread re-serializing batches `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226049](https://github.com/openclaw/openclaw/issues/226049) [Bug]: Mattermost thread reply forks the full stored parent transcript, even after an in-place reset (size check uses context tokens, not stored rows) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#226041](https://github.com/openclaw/openclaw/issues/226041) Matrix: an undecryptable DM event blocks the whole room's ingress lane indefinitely (no cap on 'waiting for decryption') `P1` `impact:message-loss` 💬1
- [#226042](https://github.com/openclaw/openclaw/issues/226042) Matrix: key backup loop fails with 'fetch failed: cron delivery owner retired' `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:needs-live-repro` 💬1
- [#225676](https://github.com/openclaw/openclaw/issues/225676) [Bug]: IMAP trustedAuthservIds is matched case-sensitively and silently skips mail from the trusted boundary server `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226036](https://github.com/openclaw/openclaw/issues/226036) macOS: "Gateway update needs help" (host-owned-install) on app-managed Gateway `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-live-repro` `P0` 💬1
- [#225515](https://github.com/openclaw/openclaw/issues/225515) [Bug]: Mattermost outbound text sends without uploaded files skip chunking and fail over 16,383 chars `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225507](https://github.com/openclaw/openclaw/issues/225507) [Bug]: backup git restore/verify --store injects OpenClaw agent schema into generic SQLite stores `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225486](https://github.com/openclaw/openclaw/issues/225486) [Bug]: Bedrock Mantle Claude Opus 5.5 and Sonnet 5.5 rows report Claude 5.0 prices `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#226004](https://github.com/openclaw/openclaw/issues/226004) [Feature]: Let PDF and image tools download public files through a dedicated proxy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225990](https://github.com/openclaw/openclaw/issues/225990) Update failure: preflight-node-runtime-incompatible (2026.11.3) `P2` `impact:ux-friction` 💬1
- [#225987](https://github.com/openclaw/openclaw/issues/225987) [Bug]: Detached and cross-agent automations drop restrictive cross-session communication limits `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225978](https://github.com/openclaw/openclaw/issues/225978) [Bug]: Dashboard shows only a progress update after automatic continuation ends with stopReason="length" (2026.12.14) `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#225970](https://github.com/openclaw/openclaw/issues/225970) Event turns without a recorded conversation report chat_type direct in Message Context `P2` `clawsweeper:source-repro` `impact:session-state` `issue-rating: 🦞 diamond lobster` 💬1
- [#225960](https://github.com/openclaw/openclaw/issues/225960) [Bug]: 2026.12.5: after a clean gateway restart, every input to agent:main:main fails with SessionActorReadInvalidatedError for hours `P1` `impact:session-state` `impact:message-loss` 💬1
- [#225957](https://github.com/openclaw/openclaw/issues/225957) [Feature]: Control UI: let Cmd+K Compose select a new repository and reasoning effort `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225858](https://github.com/openclaw/openclaw/issues/225858) [Bug]: Workspace sandbox lookups decode every registered sandbox in JavaScript `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225942](https://github.com/openclaw/openclaw/issues/225942) Operator WebChat turns on a channel-bound session change the session-stable conversation block `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225932](https://github.com/openclaw/openclaw/issues/225932) [Bug]: Knowledge Scribe cannot read one message at limit=1 `bug` `bug:behavior` `P2` `clawsweeper:no-new-fix-pr` 💬1
- [#225782](https://github.com/openclaw/openclaw/issues/225782) config validate changed its output format without notice; please add a stable --json `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225938](https://github.com/openclaw/openclaw/issues/225938) [Feature]: Let personal themes load web fonts (@font-face sources) `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225924](https://github.com/openclaw/openclaw/issues/225924) Gateway stalls on the main thread when prompt workers are briefly busy `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225919](https://github.com/openclaw/openclaw/issues/225919) [Bug]: health and status wait a minute and report a healthy Gateway as unreachable when the service uses a resident wrapper `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225812](https://github.com/openclaw/openclaw/issues/225812) Copilot smoke stops before checking isolated finalization for plain-text tool results `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225852](https://github.com/openclaw/openclaw/issues/225852) [Bug]: Control UI shows delivery-mirror and automation-result as the model of a reply `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225874](https://github.com/openclaw/openclaw/issues/225874) [Bug]: Control UI stutters while streaming after indented code blocks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225706](https://github.com/openclaw/openclaw/issues/225706) Explain unavailable dependency evidence in adaptive CI captures `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:source-repro` 💬1
- [#225848](https://github.com/openclaw/openclaw/issues/225848) [Bug]: agents bind/unbind/set-identity/sessions/delete silently target a different agent when the id is partially rewritten `P1` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#225833](https://github.com/openclaw/openclaw/issues/225833) cron: restart retry starts a fresh session instead of continuing interrupted detached run `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225695](https://github.com/openclaw/openclaw/issues/225695) Avoid repeated adaptive CI restores after an oversized comparison `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225770](https://github.com/openclaw/openclaw/issues/225770) Performance report publishing can fail when report jobs finish together `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225775](https://github.com/openclaw/openclaw/issues/225775) [Bug]: Google Argon profile test fails after Gemini 4 shorthand changed `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225761](https://github.com/openclaw/openclaw/issues/225761) Codex JSON delimiters are reported as unresolved imports `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225773](https://github.com/openclaw/openclaw/issues/225773) sessions cleanup --enforce fails for rows bound by the Codex plugin: "Native session binding deletion must commit through its worker participant" `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225765](https://github.com/openclaw/openclaw/issues/225765) Chat text jumps when the viewport grows in the Control UI `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225731](https://github.com/openclaw/openclaw/issues/225731) Chat history retry can lose keyboard focus `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225756](https://github.com/openclaw/openclaw/issues/225756) [Bug]: `message` tool / `openclaw message send`: a Matrix room ID passed as `channel` is lowercased before lookup, then reported as `Unknown channel` `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225730](https://github.com/openclaw/openclaw/issues/225730) Invalidate compiled CI workers when optional locale inputs appear `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225736](https://github.com/openclaw/openclaw/issues/225736) Add a volatile MCP HTTP credential delegate for verified single-agent profiles `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225722](https://github.com/openclaw/openclaw/issues/225722) Knip reports an unused export in the Codex dynamic tool builder `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225714](https://github.com/openclaw/openclaw/issues/225714) [Bug]: Unused media output export fails the dependency check `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225732](https://github.com/openclaw/openclaw/issues/225732) [Bug]: Retiring a stdio MCP runtime during first catalog discovery deterministically poisons cleanup 💬1
- [#225699](https://github.com/openclaw/openclaw/issues/225699) [Bug]: iOS recognizes the ws default port as port 18789 `bug` `no-stale` `bug:behavior` `P2` 💬1
- [#225680](https://github.com/openclaw/openclaw/issues/225680) Google Talk does not offer Gemini Live 1 or use its Live API settings `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225651](https://github.com/openclaw/openclaw/issues/225651) Offer Nano Banana 3 and Lyria 4 in the Google media tools `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225661](https://github.com/openclaw/openclaw/issues/225661) Avoid unnecessary AST walks during package import validation `P3` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#225644](https://github.com/openclaw/openclaw/issues/225644) Gemini API key setup selects Argon, which new projects cannot call `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225681](https://github.com/openclaw/openclaw/issues/225681) [Bug]: Windows stale-owner recovery from #218187 cannot complete inside the 1000 ms inspection budget — gateway still blocks after PID reuse (2026.12.13) `no-stale` `P1` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225541](https://github.com/openclaw/openclaw/issues/225541) [Bug]: infer video generate silently overwrites unrelated existing files when --output is rewritten to a different extension or suffixed path `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` `impact:data-loss` 💬1
- [#225629](https://github.com/openclaw/openclaw/issues/225629) Avoid building archives just to validate package file lists `P2` `clawsweeper:source-repro` `issue-rating: 🦞 diamond lobster` `impact:other` 💬1
- [#225637](https://github.com/openclaw/openclaw/issues/225637) message send run=true: automatic TTS can turn the request into a media post `P2` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#225588](https://github.com/openclaw/openclaw/issues/225588) Distribute workflow-planning tests across existing CI capacity `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225621](https://github.com/openclaw/openclaw/issues/225621) Update failure: requested (2026.12.1) `P0` `impact:ux-release-blocker` 💬1
- [#225612](https://github.com/openclaw/openclaw/issues/225612) improve(gateway): report prolonged lane waits while queued `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#225608](https://github.com/openclaw/openclaw/issues/225608) [Feature]: Dependency-aware installation for plugins, skills, and agent templates `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `issue-rating: 🌊 off-meta tidepool` 💬1
- [#225598](https://github.com/openclaw/openclaw/issues/225598) message send run=true: report partial posts that throw as not_started instead of an error `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `impact:message-loss` 💬1
- [#225599](https://github.com/openclaw/openclaw/issues/225599) message send run=true: direct-session check ignores the channel's selected account `P2` `clawsweeper:needs-info` `impact:message-loss` `issue-rating: 🦪 silver shellfish` 💬1
- [#225596](https://github.com/openclaw/openclaw/issues/225596) [Feature]: Show the first failed model check when Ask OpenClaw exhausts its fallbacks `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225593](https://github.com/openclaw/openclaw/issues/225593) [Bug]: Agents file API refuses the identity document written from a supported avatar `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225577](https://github.com/openclaw/openclaw/issues/225577) WhatsApp Human Takeover and Configurable AI Reply Delays `enhancement` `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` 💬1
- [#225567](https://github.com/openclaw/openclaw/issues/225567) [Bug]: Codex command approvals close after about 9 seconds instead of waiting 2 minutes `P2` `clawsweeper:source-repro` `impact:security` `issue-rating: 🦞 diamond lobster` 💬1
- [#225563](https://github.com/openclaw/openclaw/issues/225563) Reduce repeated Node compilation in CI workflow fixtures `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `issue-rating: 🦪 silver shellfish` 💬1
- [#225564](https://github.com/openclaw/openclaw/issues/225564) sessions: allowThreadTargets does not catch Discord threads addressed as channel:<threadId> `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-security-review` `clawsweeper:source-repro` 💬1
- [#225544](https://github.com/openclaw/openclaw/issues/225544) Avoid repeated compatibility scans in CI job packing `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225549](https://github.com/openclaw/openclaw/issues/225549) [Feature]: Support temporary, revocable delegation for plugin resources `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-product-decision` `clawsweeper:needs-security-review` 💬1
- [#225548](https://github.com/openclaw/openclaw/issues/225548) [Feature]: Expose native buttons, text fields and checkboxes to Control UI plugins `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:needs-maintainer-review` `clawsweeper:needs-product-decision` 💬1
- [#225500](https://github.com/openclaw/openclaw/issues/225500) Background commands wait up to 5 seconds after exiting before waking the conversation `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225535](https://github.com/openclaw/openclaw/issues/225535) Gateway restart during final reply delivery replays turn and sends duplicate answer `P2` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225537](https://github.com/openclaw/openclaw/issues/225537) Batch file discovery when planning Windows CI shards `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225520](https://github.com/openclaw/openclaw/issues/225520) Reduce repeated compact-job checks in CI planning `P3` `clawsweeper:no-new-fix-pr` `clawsweeper:source-repro` `clawsweeper:linked-pr-open` 💬1
- [#225514](https://github.com/openclaw/openclaw/issues/225514) Group mention followed by ! is misrouted to Bash `no-stale` `P2` `clawsweeper:fix-shape-clear` `clawsweeper:queueable-fix` 💬1
- [#225533](https://github.com/openclaw/openclaw/issues/225533) Shorten repeated stripe-fact reads in CI planning `clawsweeper:intake:bug` `clawsweeper:intake:needs-environment` `clawsweeper:intake:needs-repro`
- [#225518](https://github.com/openclaw/openclaw/issues/225518) Reduce allocation overhead in adaptive CI ranking
- [#225510](https://github.com/openclaw/openclaw/issues/225510) Avoid forcing Node in timing-test GitHub fixtures

#### 🔒 Closed Issues
- [#213571](https://github.com/openclaw/openclaw/issues/213571) [Bug]: Telegram hot channel restart fails on a disabled account’s SecretRef bot token, so a one-field Telegram change restarts the whole Gateway
- [#193001](https://github.com/openclaw/openclaw/issues/193001) Update candidate Gateway startup fails; secret diagnostics truncated
- [#193025](https://github.com/openclaw/openclaw/issues/193025) [Bug]: recovery cleanup blocks historical DB originals on stale destination inode; no supported re-verification
- [#193744](https://github.com/openclaw/openclaw/issues/193744) [Bug]: Android xAI Talk closes with "no live response owner" — correlated client/gateway logs
- [#193591](https://github.com/openclaw/openclaw/issues/193591) Update failure: package-update (2026.10.10)
- [#193590](https://github.com/openclaw/openclaw/issues/193590) [Bug]: 2026.11.1 retained-session rehearsal stalls before inference; CPU dominated by admission publish
- [#224444](https://github.com/openclaw/openclaw/issues/224444) [Bug] Usage refresh timeouts leave navigation.sqlite files open on disk (macOS, 2026.12.10)
- [#193891](https://github.com/openclaw/openclaw/issues/193891) [Bug]: advisor review fork fails 100% of the time — prepared model runtime owner was not published (not fixed in 2026.11.1)
- [#193481](https://github.com/openclaw/openclaw/issues/193481) [Bug]: message tool send without final:false ends the turn under automatic visible-replies, silently dropping the final text (10.10 regression)
- [#193196](https://github.com/openclaw/openclaw/issues/193196) [Bug]: Legacy cron jobs with no stored tool cap fail scheduled channel reads with an unactionable error
- [#192725](https://github.com/openclaw/openclaw/issues/192725) [Bug]: Codex account/read timeout fails Feishu turn before reply with generic request-timeout warning (2026.10.10)
- [#225626](https://github.com/openclaw/openclaw/issues/225626) [Bug]: Active Goal continuation collides with progress-card refresh and repeatedly hits restricted run tool surface
- [#195059](https://github.com/openclaw/openclaw/issues/195059) Update failure: package-update (2026.10.10)
- [#195017](https://github.com/openclaw/openclaw/issues/195017) [Feature]: Routed Discord and Signal reaction conversations with durable reply receipts
- [#194641](https://github.com/openclaw/openclaw/issues/194641) [Bug]: Codex macOS signing fix absent from inspected stable candidate; track release inclusion/backport
- [#194555](https://github.com/openclaw/openclaw/issues/194555) DeepSeek V4.1 Flash (`deepseek-flash`) missing from reasoning_content replay id list → 400 on tool continuation
- [#194528](https://github.com/openclaw/openclaw/issues/194528) Update failure: update (2026.11.1)
- [#194447](https://github.com/openclaw/openclaw/issues/194447) Update failure: global-install-foreign-destination (2026.9.5)
- [#194366](https://github.com/openclaw/openclaw/issues/194366) MCP relay Control UI stays on connection skeleton in ChatGPT in-app browser; same grant works in Brave
- [#194202](https://github.com/openclaw/openclaw/issues/194202) Update failure: invalid-config (2026.11.1)
- [#194038](https://github.com/openclaw/openclaw/issues/194038) Update failure: runtime-artifact-publication (2026.10.10)
- [#193978](https://github.com/openclaw/openclaw/issues/193978) Update failure: update (2026.11.1)
- [#193925](https://github.com/openclaw/openclaw/issues/193925) claws remove: 'State lease worker transaction outcome is unknown', Status partial, records not removed (2026.11.1)
- [#193822](https://github.com/openclaw/openclaw/issues/193822) [Feature]: expose cron.list's sessionKey filter in the cron tool's list and openclaw cron list
- [#193845](https://github.com/openclaw/openclaw/issues/193845) Shared-state WAL warning repeats every maintenance pass when Litestream holds a reader (WAL bounded)
- [#193471](https://github.com/openclaw/openclaw/issues/193471) Windows MSIX 2026.10.9 returns approval-request-failed after recording allow-once
- [#193454](https://github.com/openclaw/openclaw/issues/193454) [Feature]: BeLive AI Hub named model-provider integration
- [#193331](https://github.com/openclaw/openclaw/issues/193331) [Feature]: Per-endpoint usage and cost tracking in the WebUI
- [#193323](https://github.com/openclaw/openclaw/issues/193323) [Feature]: Auto-discover and list available models from any configured endpoint
- [#193305](https://github.com/openclaw/openclaw/issues/193305) [Feature]: Extend gateway suspension so host supervisors can respect a maintenance window
- [#204679](https://github.com/openclaw/openclaw/issues/204679) [Bug]: `update status` labels retained update captures "unreadable" with unnamed, inconsistent reasons and a circular next action
- [#226064](https://github.com/openclaw/openclaw/issues/226064) [Bug]: `openclaw update status` shows two "Active release" rows for the same release after an update on npm installs
- [#202219](https://github.com/openclaw/openclaw/issues/202219) [Bug]: SQLite checkpointIncomplete undercounts false-returning calls during TRUNCATE-to-PASSIVE fallback
- [#195100](https://github.com/openclaw/openclaw/issues/195100) Muse delivers a cut-off partial reply as a complete answer
- [#194980](https://github.com/openclaw/openclaw/issues/194980) Native Codex oauth/token without a host profile does not forward unlisted models
- [#194979](https://github.com/openclaw/openclaw/issues/194979) Chat transcript judders during streaming on non-integer DPR (2026.11.1): virtual list follow target oscillates 24px (estimateSize mismatch)
- [#194844](https://github.com/openclaw/openclaw/issues/194844) [Bug]: Exa web_search year freshness skips Feb 28 when run on Feb 29
- [#194843](https://github.com/openclaw/openclaw/issues/194843) [Bug]: swabble ignores transcripts.maxEntries
- [#194783](https://github.com/openclaw/openclaw/issues/194783) [Bug]: Telegram durable final delivery skips the `channel-final` transcript mirror (preview path writes it)
- [#194777](https://github.com/openclaw/openclaw/issues/194777) [Feature]: Optional greeting when realtime Talk connects
- [#194776](https://github.com/openclaw/openclaw/issues/194776) [Bug]: iOS Talk: system-voice fallback keeps speaking after realtime reconnects (two voices at once)
- [#194762](https://github.com/openclaw/openclaw/issues/194762) [Bug]: sidebar child-count badge is anchored to the wrong row and expands to an empty list
- [#194666](https://github.com/openclaw/openclaw/issues/194666) [Feature]: Discord autoThread that opens the thread with the first message
- [#194665](https://github.com/openclaw/openclaw/issues/194665) [Feature]: Plan usage windows in the usage footer template
- [#194650](https://github.com/openclaw/openclaw/issues/194650) [Feature]: Extend managed llama.cpp local OCR and vision to Apple Silicon Macs
- [#194551](https://github.com/openclaw/openclaw/issues/194551) [Bug]: Replayed thinking is dropped (prefix_binding_mismatch) whenever a run's tool roster or system prompt differs from the session's normal runs (inter-session runs, isolated finalization)
- [#194470](https://github.com/openclaw/openclaw/issues/194470) [Feature]: Add HeyGen Voice as a speech provider
- [#194467](https://github.com/openclaw/openclaw/issues/194467) Plugin SDK: export `deriveSessionChatTypeFromKey` so plugin tool factories can use the host's chat type
- [#194433](https://github.com/openclaw/openclaw/issues/194433) [Feature]: Notify when a channel reaches a terminal disconnect — non-zero exit code or hook
- [#194414](https://github.com/openclaw/openclaw/issues/194414) [Docs Bug]: Workboard CLI page says to restart the Gateway after `plugins enable workboard`; the plugin pages say enablement applies to a running Gateway
- [#194394](https://github.com/openclaw/openclaw/issues/194394) [Feature]: Document Wally as a custom OpenAI-compatible provider
- [#194309](https://github.com/openclaw/openclaw/issues/194309) [Bug]: zalouser marks every inbound message as seen (before policy check, no opt-out) — personal Zalo loses unread/notifications
- [#194302](https://github.com/openclaw/openclaw/issues/194302) [Bug]: `agents.defaults.timeoutSeconds` does not bound a channel turn: each same-model retry starts a fresh budget (5 h setting, 9 h 11 min turn)
- [#194273](https://github.com/openclaw/openclaw/issues/194273) Update failure: update (2026.11.1)
- [#194248](https://github.com/openclaw/openclaw/issues/194248) [Bug]: Auto-TTS still skipped for queued follow-up replies in 2026.10.8 / 2026.11.1 (fix from #181592 not in published dist?)
- [#194109](https://github.com/openclaw/openclaw/issues/194109) [Feature]: Android Threads: sort recent activity globally instead of within groups
- [#194108](https://github.com/openclaw/openclaw/issues/194108) [Feature]: Android: rename chats and copy session references from chat list and open chat
- [#194104](https://github.com/openclaw/openclaw/issues/194104) Update failure: package-update (2026.10.10)
- [#194091](https://github.com/openclaw/openclaw/issues/194091) xAI: opt-in x-grok-conv-id sticky routing — ~1/3 of Grok prompt-cache drops are provider-side cold-server misses
- [#194073](https://github.com/openclaw/openclaw/issues/194073) [Bug]: Codex 0.164.0 policy refresh fails when retained ownership is missing (follow-up #153003)
- [#194054](https://github.com/openclaw/openclaw/issues/194054) Gateway diagnostics export prints path control characters into the human report
- [#194046](https://github.com/openclaw/openclaw/issues/194046) Unchanged channel policy invalidates active HTTP tool requests on config reload
- [#194013](https://github.com/openclaw/openclaw/issues/194013) [Feature]: List the session group catalog from the CLI (sessions groups)
- [#224905](https://github.com/openclaw/openclaw/issues/224905) [Bug]: `openclaw update` keeps updating and restarts the Gateway after Ctrl-C when a Gateway service is running
- [#193785](https://github.com/openclaw/openclaw/issues/193785) [Bug]: Windows read corrupts ANSI text when PATH omits PowerShell
- [#193766](https://github.com/openclaw/openclaw/issues/193766) Feature: WhatsApp group description is discarded before any agent or plugin can read it
- [#193753](https://github.com/openclaw/openclaw/issues/193753) memory-host-sdk: export memory-core's hybrid ranking so a memory corpus supplement can rank like memory_search
- [#193708](https://github.com/openclaw/openclaw/issues/193708) Broadcast a warning to configured channels/agents before deferred config-restart restarts fire
- [#193580](https://github.com/openclaw/openclaw/issues/193580) GitHub Copilot: Claude Opus 5.5 tool loops re-write the whole prompt cache on every request
- [#193560](https://github.com/openclaw/openclaw/issues/193560) Update failure: gateway-recovery-verification (2026.10.10)
- [#193535](https://github.com/openclaw/openclaw/issues/193535) cli: infer web search/fetch --provider rejects valid provider ids with different casing
- [#193511](https://github.com/openclaw/openclaw/issues/193511) Update failure: invalid-config (2026.11.1)
- [#193489](https://github.com/openclaw/openclaw/issues/193489) Let the model replace a junk tool result with a one-line summary (model-judged context pruning)
- [#193478](https://github.com/openclaw/openclaw/issues/193478) fix(discord): bare usernames ending in digits are never resolved via directory lookup
- [#193402](https://github.com/openclaw/openclaw/issues/193402) [Bug]: fenced IDENTITY.md examples overwrite live identity and are removed by updates
- [#193395](https://github.com/openclaw/openclaw/issues/193395) [Feature]: Stable task and attempt-completion facts in subagent listings
- [#193394](https://github.com/openclaw/openclaw/issues/193394) [Feature]: Final request-overhead budget contract for first context-engine assembly
- [#193388](https://github.com/openclaw/openclaw/issues/193388) [Feature]: Distinguish empty sessions from unobserved context usage
- [#193387](https://github.com/openclaw/openclaw/issues/193387) [Feature]: Explicit default-thinking policy for isolated plugin completions
- [#193368](https://github.com/openclaw/openclaw/issues/193368) [Feature]: List and fetch session artifacts from the CLI (sessions artifacts)
- [#193364](https://github.com/openclaw/openclaw/issues/193364) Expose explicit MCP OAuth refresh-token lifetime in operator status
- [#193333](https://github.com/openclaw/openclaw/issues/193333) [Feature]: Sidebar endpoint switcher with keyboard shortcut for quick endpoint rotation
- [#193332](https://github.com/openclaw/openclaw/issues/193332) [Feature]: Endpoint grouping by environment with bulk operations (dev/staging/prod/personal/work)
- [#193329](https://github.com/openclaw/openclaw/issues/193329) [Feature]: Import and export endpoint configurations as JSON for portability and team sharing
- [#193328](https://github.com/openclaw/openclaw/issues/193328) [Feature]: Endpoint templates with one-click presets for common self-hosted backends (Ollama, vLLM, LM Studio, Jan, LocalAI)
- [#193327](https://github.com/openclaw/openclaw/issues/193327) [Feature]: Per-conversation endpoint override without changing the global default
- [#193325](https://github.com/openclaw/openclaw/issues/193325) [Feature]: Live health probes and status indicators for every configured endpoint
- [#193322](https://github.com/openclaw/openclaw/issues/193322) [Feature]: WebUI CRUD form for adding, editing, and deleting custom API endpoints without editing config.yaml
- [#193316](https://github.com/openclaw/openclaw/issues/193316) [Feature]: WebUI CRUD form for adding, editing, and deleting custom API endpoints without editing config.yaml
- [#193282](https://github.com/openclaw/openclaw/issues/193282) [Bug]: Android large file and audio downloads fail after 20 seconds
- [#193267](https://github.com/openclaw/openclaw/issues/193267) [Bug]: Android chat: reloaded Claude CLI tool calls show under raw MCP bridge names (Mcp Openclaw Exec) and lose their command row
- [#193260](https://github.com/openclaw/openclaw/issues/193260) [Feature]: Configure chat command discovery visibility without changing authorization
- [#226523](https://github.com/openclaw/openclaw/issues/226523) Production dead-code check flags shell content styles
- [#226491](https://github.com/openclaw/openclaw/issues/226491) Model tests reuse retired plugin metadata snapshots
- [#204262](https://github.com/openclaw/openclaw/issues/204262) [Feature]: Bridge claude-cli preamble (commentary) items to Gateway chat runs and inFlightRun
- [#226040](https://github.com/openclaw/openclaw/issues/226040) [Bug]: `openclaw update` refused for invalid config prints `unrecognized key <key>` instead of the key name, and 2026.12.14 records it as `database-schema-preflight`
- [#225190](https://github.com/openclaw/openclaw/issues/225190) [Bug]: Ask OpenClaw always fails with "requires working inference" when cloudWorkers.requiredProfile is set
- [#223807](https://github.com/openclaw/openclaw/issues/223807) [Bug]: Scheduled Knowledge Scribe requeues an unchanged conversation after publishing its checkpoint
- [#225884](https://github.com/openclaw/openclaw/issues/225884) memory index --force ignores SIGTERM: drainSignalExitBarriers waits for the full reindex (2018 s) and then publishes it
- [#225885](https://github.com/openclaw/openclaw/issues/225885) [Feature]: progress and ETA for offline memory index --force (8018 s run with no progress output)
- [#223369](https://github.com/openclaw/openclaw/issues/223369) [Bug]: agents delete can remove a different agent and trash its workspace when given a display name
- [#205338](https://github.com/openclaw/openclaw/issues/205338) macOS 2026.11.9 shows credential recovery for valid 2026.11.10 migration metadata
- [#199515](https://github.com/openclaw/openclaw/issues/199515) Usage refresh holds the agent database writer for seconds while pruning deleted sessions after a small cache grows
- [#217476](https://github.com/openclaw/openclaw/issues/217476) [Bug]: Docker build fails in v2026.12.7 due to INEFFECTIVE_DYNAMIC_IMPORT in WhatsApp approval-auth.ts
- [#220945](https://github.com/openclaw/openclaw/issues/220945) [Bug]: Cron automation run marked failed (false failure alert) when a recoverable tool error is followed by a silent final reply (NO_REPLY)
- [#219864](https://github.com/openclaw/openclaw/issues/219864) [Docs Bug]: `openclaw database` command tree in the CLI index omits migration-capture, restore-session-dependencies and restore-migration-backup
- [#219863](https://github.com/openclaw/openclaw/issues/219863) [Docs Bug]: MCP transports page documents the retired `workingDirectory` alias as a valid Stdio field; the schema rejects it
- [#226507](https://github.com/openclaw/openclaw/issues/226507) Native Codex Ask User can exhaust the turn startup budget
- [#226513](https://github.com/openclaw/openclaw/issues/226513) Production dead-export check flags the answered-message wait result
- [#225744](https://github.com/openclaw/openclaw/issues/225744) Idle compaction can put the new date after the checkpoint instruction
- [#226510](https://github.com/openclaw/openclaw/issues/226510) [Docs Bug]: Scheduled workflows page fails the docs budget check
- [#225917](https://github.com/openclaw/openclaw/issues/225917) [Bug]: gateway suspend counts its own ws:preauth connection and never reaches idle (2026.12.6)
- [#226505](https://github.com/openclaw/openclaw/issues/226505) [Bug]: Telegram media fetch failure can block per-chat ingress lane
- [#218205](https://github.com/openclaw/openclaw/issues/218205) [Bug]: claude-cli reports result-required NO_REPLY as "The AI service returned an empty reply" instead of a missing result
- [#216299](https://github.com/openclaw/openclaw/issues/216299) [Bug]: iOS app is slow to open sessions with large transcripts — first chat.history page is uncapped
- [#194865](https://github.com/openclaw/openclaw/issues/194865) [Bug]: Code Mode suggests string booleans
- [#226463](https://github.com/openclaw/openclaw/issues/226463) [Bug]: Durable services can fail to launch when falling back to ordinary execution
- [#226459](https://github.com/openclaw/openclaw/issues/226459) Production dead-code check fails on a stale session menu export
- [#226432](https://github.com/openclaw/openclaw/issues/226432) Codex registration loads the live harness runtime before a turn starts
- [#226447](https://github.com/openclaw/openclaw/issues/226447) Real-Gateway checks fail on failed reply recovery actions
- [#223427](https://github.com/openclaw/openclaw/issues/223427) Control UI header still shows the old parent after "Move to top level"
- [#223734](https://github.com/openclaw/openclaw/issues/223734) [Feature]: Let me drag an existing chat under another session and move it back out in the Control UI
- [#226398](https://github.com/openclaw/openclaw/issues/226398) [Bug]: Memory Core Doctor fails the filesystem import boundary check
- [#226374](https://github.com/openclaw/openclaw/issues/226374) Scheduled dependency check reports unused exports after Dreaming removal
- [#225009](https://github.com/openclaw/openclaw/issues/225009) infer audio transcribe / video describe exits 1 with UnresolvedSecretInputError: request.auth.value for header-mode SecretRef
- [#225239](https://github.com/openclaw/openclaw/issues/225239) Compaction drops earlier user requests when tool arguments dominate the history budget
- [#219758](https://github.com/openclaw/openclaw/issues/219758) [Bug]: Control UI sign-in logo keeps repainting at ~60 Hz with reduced motion enabled
- [#218706](https://github.com/openclaw/openclaw/issues/218706) Model-fallback notice is shown on a private completion (completionTarget: "parent") turn whose reply is hidden
- [#226304](https://github.com/openclaw/openclaw/issues/226304) QA Lab performance tools fail the main dependency check
- [#226299](https://github.com/openclaw/openclaw/issues/226299) Abandoned cleanup hook leaves orphaned lease and deadlocks dispose()/work.drain() on retry
- [#226296](https://github.com/openclaw/openclaw/issues/226296) Scheduled plugin contract check fails for the OpenAI startup fallback
- [#226220](https://github.com/openclaw/openclaw/issues/226220) Gateway install and refresh tests fail under Bun on Linux
- [#226251](https://github.com/openclaw/openclaw/issues/226251) Knowledge agent tool definitions exceed the context budget
- [#225076](https://github.com/openclaw/openclaw/issues/225076) Long compacted sessions re-read the whole transcript when a cache checkpoint follows the last reply
- [#219959](https://github.com/openclaw/openclaw/issues/219959) `lobster` tool ignores the run's abort signal, so Stop and access loss don't stop a running workflow's shell steps
- [#218763](https://github.com/openclaw/openclaw/issues/218763) [Bug]: Control UI clips the ask_user panel’s focus ring on both sides and along the bottom
- [#223740](https://github.com/openclaw/openclaw/issues/223740) Usage can count one session twice or lose its cost after archiving
- [#225783](https://github.com/openclaw/openclaw/issues/225783) Large tool results spill to /tmp, outside the agent sandbox, and are lost to the turn
- [#225340](https://github.com/openclaw/openclaw/issues/225340) [Bug]: `openclaw status` and `update status` show `deps unknown` on every healthy npm global install
- [#226013](https://github.com/openclaw/openclaw/issues/226013) Memory index is rebuilt for documented provider-qualified embedding models
- [#223870](https://github.com/openclaw/openclaw/issues/223870) approvals --json failures collapse stderr to the generic "The CLI command failed." line
- [#225988](https://github.com/openclaw/openclaw/issues/225988) browser snapshot --limit is silently ignored on the default AI format
- [#219910](https://github.com/openclaw/openclaw/issues/219910) [Bug]: CLI state-store guard prints its gateway-credentials warning to stdout instead of stderr
- [#224302](https://github.com/openclaw/openclaw/issues/224302) openclaw wiki chatgpt import: a folder without conversations.json gives a bare derived-path ENOENT
- [#224201](https://github.com/openclaw/openclaw/issues/224201) openclaw wiki chatgpt import: corrupt export gives bare parser error, no file path or fix
- [#225754](https://github.com/openclaw/openclaw/issues/225754) infer tts convert --output silently overwrites unrelated existing files when the returned audio extension differs
- [#225434](https://github.com/openclaw/openclaw/issues/225434) [Bug]: apply_patch silently strips a trailing blank line from unmatched hunks and corrupts mid-file or non-matching targets
- [#225496](https://github.com/openclaw/openclaw/issues/225496) Remote worker skill uploads block the Gateway main thread re-serializing batches
- [#225352](https://github.com/openclaw/openclaw/issues/225352) web_search: Brave llm-context results lose all but the first snippet in normalizeWebSearchOutput
- [#225676](https://github.com/openclaw/openclaw/issues/225676) [Bug]: IMAP trustedAuthservIds is matched case-sensitively and silently skips mail from the trusted boundary server
- [#224990](https://github.com/openclaw/openclaw/issues/224990) [Bug]: Feishu thread-reply silently drops attachment captions
- [#222735](https://github.com/openclaw/openclaw/issues/222735) [Bug]: Control UI: Ctrl+` opens the terminal but leaves keyboard focus in chat
- [#225515](https://github.com/openclaw/openclaw/issues/225515) [Bug]: Mattermost outbound text sends without uploaded files skip chunking and fail over 16,383 chars
- [#223212](https://github.com/openclaw/openclaw/issues/223212) [Bug]: Session file browser drops subdirectories and omits truncation in folders with >250 files or symlinks
- [#225507](https://github.com/openclaw/openclaw/issues/225507) [Bug]: backup git restore/verify --store injects OpenClaw agent schema into generic SQLite stores
- [#225486](https://github.com/openclaw/openclaw/issues/225486) [Bug]: Bedrock Mantle Claude Opus 5.5 and Sonnet 5.5 rows report Claude 5.0 prices
- [#222644](https://github.com/openclaw/openclaw/issues/222644) Agent exec never enters the agent-exec cgroup: service-child relay spawn drops executionIntent, so spawnProcess treats it as gateway-internal
- [#217984](https://github.com/openclaw/openclaw/issues/217984) Session fork rejects its captured prompt checkpoint when the parent appends a message
- [#221816](https://github.com/openclaw/openclaw/issues/221816) Gateway: dashboard session title normalization saves fullwidth-colon CJK preamble lines as displayName
- [#221823](https://github.com/openclaw/openclaw/issues/221823) Matrix: audio preflight overwrites real captions when an explicit filename is present
- [#214744](https://github.com/openclaw/openclaw/issues/214744) [Bug]: Control UI side-panel PDF preview re-downloads the same file on every attachment model update
- [#225387](https://github.com/openclaw/openclaw/issues/225387) [Bug]: a MEDIA path named .CONSTRUCTOR blanks the whole chat view instead of showing the file
- [#225960](https://github.com/openclaw/openclaw/issues/225960) [Bug]: 2026.12.5: after a clean gateway restart, every input to agent:main:main fails with SessionActorReadInvalidatedError for hours
- [#219860](https://github.com/openclaw/openclaw/issues/219860) [Bug]: models auth add renders a provider picker instead of refusing when stdin is not a TTY
- [#224676](https://github.com/openclaw/openclaw/issues/224676) [Bug]: ClickClack sends to the wrong workspace when a name collides with another workspace's slug
- [#219865](https://github.com/openclaw/openclaw/issues/219865) [Docs Bug]: Matrix QA operator flow documents `OPENCLAW_QA_MATRIX_DISABLE_FORCE_EXIT`, which does not exist in the code
- [#225812](https://github.com/openclaw/openclaw/issues/225812) Copilot smoke stops before checking isolated finalization for plain-text tool results
- [#225706](https://github.com/openclaw/openclaw/issues/225706) Explain unavailable dependency evidence in adaptive CI captures
- [#225695](https://github.com/openclaw/openclaw/issues/225695) Avoid repeated adaptive CI restores after an oversized comparison
- [#218857](https://github.com/openclaw/openclaw/issues/218857) Release model auth probe database handles so repeated probes don't leak deleted SQLite files
- [#225770](https://github.com/openclaw/openclaw/issues/225770) Performance report publishing can fail when report jobs finish together
- [#225775](https://github.com/openclaw/openclaw/issues/225775) [Bug]: Google Argon profile test fails after Gemini 4 shorthand changed
- [#225761](https://github.com/openclaw/openclaw/issues/225761) Codex JSON delimiters are reported as unresolved imports
- [#225765](https://github.com/openclaw/openclaw/issues/225765) Chat text jumps when the viewport grows in the Control UI
- [#225731](https://github.com/openclaw/openclaw/issues/225731) Chat history retry can lose keyboard focus
- [#225730](https://github.com/openclaw/openclaw/issues/225730) Invalidate compiled CI workers when optional locale inputs appear
- [#225722](https://github.com/openclaw/openclaw/issues/225722) Knip reports an unused export in the Codex dynamic tool builder
- [#225452](https://github.com/openclaw/openclaw/issues/225452) [Bug]: openclaw update refuses non-root launcher conversion when an unrelated system systemd unit runs as another account
- [#225714](https://github.com/openclaw/openclaw/issues/225714) [Bug]: Unused media output export fails the dependency check
- [#225732](https://github.com/openclaw/openclaw/issues/225732) [Bug]: Retiring a stdio MCP runtime during first catalog discovery deterministically poisons cleanup
- [#224616](https://github.com/openclaw/openclaw/issues/224616) Automation bound to a conversation drops its cross-session communication limit
- [#225325](https://github.com/openclaw/openclaw/issues/225325) [Bug]: A refused `openclaw update --dry-run` is saved as a failed update and replaces the last real update in `openclaw status` and `update status`
- [#225680](https://github.com/openclaw/openclaw/issues/225680) Google Talk does not offer Gemini Live 1 or use its Live API settings
- [#225651](https://github.com/openclaw/openclaw/issues/225651) Offer Nano Banana 3 and Lyria 4 in the Google media tools
- [#225661](https://github.com/openclaw/openclaw/issues/225661) Avoid unnecessary AST walks during package import validation
- [#225644](https://github.com/openclaw/openclaw/issues/225644) Gemini API key setup selects Argon, which new projects cannot call
- [#225541](https://github.com/openclaw/openclaw/issues/225541) [Bug]: infer video generate silently overwrites unrelated existing files when --output is rewritten to a different extension or suffixed path
- [#225011](https://github.com/openclaw/openclaw/issues/225011) Feishu DM restart recovery always skipped with requester-source-unavailable on single-user token Gateway (no way to link channel identity to shared owner profile)
- [#225629](https://github.com/openclaw/openclaw/issues/225629) Avoid building archives just to validate package file lists
- [#222715](https://github.com/openclaw/openclaw/issues/222715) [Bug]: talk.catalog omits Mistral streaming transcription when only OpenAI is loaded
- [#225294](https://github.com/openclaw/openclaw/issues/225294) [Feature]: Support Gemini Decision 2 in the Decision picker
- [#225588](https://github.com/openclaw/openclaw/issues/225588) Distribute workflow-planning tests across existing CI capacity
- [#225621](https://github.com/openclaw/openclaw/issues/225621) Update failure: requested (2026.12.1)
- [#225095](https://github.com/openclaw/openclaw/issues/225095) [Bug]: Control UI Browser panel: new tab disappears / jumps back to existing tab when adding Browser tab or opening target=_blank links
- [#221838](https://github.com/openclaw/openclaw/issues/221838) [Bug]: Managed GitHub identity (tools.github) disables OpenAI hosted web_search on Codex turns
- [#219738](https://github.com/openclaw/openclaw/issues/219738) [Bug]: Control UI stalls for 171–221 ms when an older chat history page arrives after scrolling stops
- [#223530](https://github.com/openclaw/openclaw/issues/223530) [Feature]: Show ACP models alongside their provider in the chat model picker
- [#219317](https://github.com/openclaw/openclaw/issues/219317) [Bug]: Control UI clips the Take control hand in the Browser panel
- [#222717](https://github.com/openclaw/openclaw/issues/222717) [Feature]: Make Voxtral Realtime 3 selectable for Mistral dictation in the Control UI
- [#225563](https://github.com/openclaw/openclaw/issues/225563) Reduce repeated Node compilation in CI workflow fixtures
- [#224695](https://github.com/openclaw/openclaw/issues/224695) Retained permission notice is not re-checked after an idle permission mode change
- [#200862](https://github.com/openclaw/openclaw/issues/200862) [Bug]: Telegram forgets the draft preview ID after a failed delete, so cleanup cannot retry
- [#225544](https://github.com/openclaw/openclaw/issues/225544) Avoid repeated compatibility scans in CI job packing
- [#225537](https://github.com/openclaw/openclaw/issues/225537) Batch file discovery when planning Windows CI shards
- [#225520](https://github.com/openclaw/openclaw/issues/225520) Reduce repeated compact-job checks in CI planning
- [#225533](https://github.com/openclaw/openclaw/issues/225533) Shorten repeated stripe-fact reads in CI planning
- [#225518](https://github.com/openclaw/openclaw/issues/225518) Reduce allocation overhead in adaptive CI ranking
- [#225510](https://github.com/openclaw/openclaw/issues/225510) Avoid forcing Node in timing-test GitHub fixtures

### Hermes Agent (`nousresearch/hermes-agent`)

**Stars:** 273,949 · **Open issues:** 57,367 · **Last push:** <1h ago

On December 17, 2026, Hermes Agent released v1.0.6 canary version canary.20261217T064500Z, enhancing its performance with various updates. Notable merged pull requests included a fix to allow branching an active session from its last completed turn and improvements to ensure SSH file sync settings are honored in the terminal. Additionally, documentation was updated to clarify that agent-run routes now carry the agent's memory. Among the new issues, the bug regarding `trackPendingSubmission` throwing a QuotaExceededError when localStorage is full stands out as a significant concern. Overall, the day's updates primarily involved fixes and documentation improvements, with the bug related to session management being particularly noteworthy.

#### 🚀 New Releases
- [canary.20261217T064500Z-v1.0.6](https://github.com/nousresearch/hermes-agent/releases/tag/canary.20261217T064500Z-v1.0.6) Hermes Agent canary canary.20261217T064500Z-v1.0.6

#### ✅ Merged PRs
- [#172211](https://github.com/NousResearch/hermes-agent/pull/172211) fix(session,desktop): allow branching an active session from its last completed turn (HADESK-1042)
- [#172209](https://github.com/NousResearch/hermes-agent/pull/172209) fix(terminal): honor SSH file sync and environment passthrough settings
- [#172202](https://github.com/NousResearch/hermes-agent/pull/172202) docs(webhooks): note that agent-run routes carry the agent's memory
- [#172180](https://github.com/NousResearch/hermes-agent/pull/172180) fix(gateway): exclude Claude home stores from reply attachments
- [#172167](https://github.com/NousResearch/hermes-agent/pull/172167) fix(dashboard): keep the gateway health probe's bearer on the configured origin

#### 🐛 New Issues
- [#171916](https://github.com/NousResearch/hermes-agent/issues/171916) [Bug]: trackPendingSubmission throws QuotaExceededError and aborts prompt send when localStorage is full `type/bug` `P2` `comp/desktop` `desktop/chat` 💬2
- [#172130](https://github.com/NousResearch/hermes-agent/issues/172130) Desktop voice conversation: progress asides ("One moment" / "Still working") have no off switch or cadence setting `type/feature` `tool/file` `tool/tts` `area/config` 💬2
- [#172151](https://github.com/NousResearch/hermes-agent/issues/172151) skills: content digest framing is ambiguous, so different skill trees can hash the same `type/security` `comp/tools` `tool/file` `tool/skills` 💬1
- [#172145](https://github.com/NousResearch/hermes-agent/issues/172145) [Bug]: Desktop Machines page offers an Update button for SSH remotes it always refuses to update (attached host gateway / macOS remote) `type/bug` `P3` `comp/desktop` `desktop/connection` 💬1
- [#171466](https://github.com/NousResearch/hermes-agent/issues/171466) [Bug]: Cross-client read-state sync broken between Desktop and Mobile (iOS) - sessions read on Desktop stay unread on Mobile `type/bug` `comp/gateway` `P2` `comp/desktop` 💬1
- [#172166](https://github.com/NousResearch/hermes-agent/issues/172166) [Feature]: Library — clear/delete stale items (links, files, images) from old or deleted chats `type/feature` `P3` `comp/desktop`
- [#172222](https://github.com/NousResearch/hermes-agent/issues/172222) Desktop over SSH: `gateway tickets --serve` respawn loop overloads small hosts and starves the gateway `type/perf` `backend/ssh` `P2` `comp/desktop`
- [#172212](https://github.com/NousResearch/hermes-agent/issues/172212) [Bug][Mobile][Android] Conversation list shows only cron runs: /api/sessions defaults to ~97% cron rows and buries chats past rank 100 `type/bug` `comp/gateway` `P2` `area/sessions`
- [#172210](https://github.com/NousResearch/hermes-agent/issues/172210) [Setup]: is hermes agent/ nous research blocked in venezuela? `tool/web` `P2` `comp/portal`
- [#172205](https://github.com/NousResearch/hermes-agent/issues/172205) kanban: a crashed task keeps `status='running'` and its cap slot for ~1.5 h, and the orphan detector skips claimed-but-dead runs `type/bug` `comp/cli` `comp/cron` `comp/plugins`
- [#172206](https://github.com/NousResearch/hermes-agent/issues/172206) Auto-compaction re-fires seconds after a completed pass: no minimum-new-messages guard after compaction `type/perf` `comp/agent` `P2` `area/compression`
- [#172204](https://github.com/NousResearch/hermes-agent/issues/172204) Kanban workers exit 1 after prepared compaction: `_prepared_compaction_summary` is not in `SIDECAR_KEYS` `type/bug` `comp/agent` `P2` `area/sessions`
- [#172200](https://github.com/NousResearch/hermes-agent/issues/172200) [Feature][Mobile Android] Read replies aloud in typed chat (outside Live Mode) — parity with Desktop's "Read replies aloud" toggle `type/feature` `tool/tts` `area/config` `P3`
- [#172199](https://github.com/NousResearch/hermes-agent/issues/172199) [Bug]: hermes --version 显示 vunknown `type/bug` `comp/cli` `P3`
- [#172195](https://github.com/NousResearch/hermes-agent/issues/172195) [Feature]: Desktop (redesign) - pinned agents as an avatar row at the top of the Agents list, across machines `type/feature` `P3` `comp/desktop`
- [#172194](https://github.com/NousResearch/hermes-agent/issues/172194) [Bug]: [Desktop/Windows] Hovering over Maximize button does not show Windows 11 Snap Layouts `type/bug` `P2` `comp/desktop` `os/windows`
- [#172193](https://github.com/NousResearch/hermes-agent/issues/172193) [Feature][Mobile iOS] Share Extension — list Hermes in the iOS Share Sheet `type/feature` `P3`
- [#172188](https://github.com/NousResearch/hermes-agent/issues/172188) [Bug][Desktop]: inline ::preview{file="..."} widget cannot be reopened after initial use `type/bug` `P2` `comp/desktop`
- [#172185](https://github.com/NousResearch/hermes-agent/issues/172185) [Bug]: With Persistent selected, a pick of another model is sent `max`, and `/reasoning` shows a different effort `type/bug` `comp/agent` `provider/openai` `P2`
- [#172183](https://github.com/NousResearch/hermes-agent/issues/172183) [Bug]: Persistent turn budget tells the model to use `clock.curr_time`, but the Codex subscription request carries no clock tool `type/bug` `comp/agent` `provider/openai` `P2`
- [#172184](https://github.com/NousResearch/hermes-agent/issues/172184) [Bug]: Subagents, the background review and fallback requests inherit the Persistent level of the chat `type/bug` `comp/agent` `tool/delegate` `P2`
- [#172182](https://github.com/NousResearch/hermes-agent/issues/172182) [Bug]: A refused Persistent request leaves the chat on Persistent, and the next message is sent as Persistent again `type/bug` `comp/agent` `provider/openai` `P2`
- [#172156](https://github.com/NousResearch/hermes-agent/issues/172156) NeuTTS selectable in Hermes Desktop despite incompatible bundled Python 3.14 `type/bug` `tool/tts` `area/config` `P2`

#### 🔒 Closed Issues
- [#172130](https://github.com/NousResearch/hermes-agent/issues/172130) Desktop voice conversation: progress asides ("One moment" / "Still working") have no off switch or cadence setting

---

## ⚙️ AI Infrastructure

### vLLM (`vllm-project/vllm`)

**Stars:** 99,048 · **Open issues:** 12,908 · **Last push:** <1h ago

On December 18, 2026, there were no new releases for vLLM, but several important bug fixes were merged, including a resolution for a hang in the PP on XPU (#75165) and a fix for the KV cache warmup process (#72725). Notable enhancements included a performance update to support vocab-parallel top-k logprobs delivery (#75289) and a new configuration for an H20 block-FP8 fused MoE setup for improved performance in large models (#62148). The day also saw the emergence of several new issues, with #75286 highlighting a bug where the MooncakeStoreWorker failed to drain threads during sleep, and #75377 reporting a significant regression in warm throughput for Inkling2 between versions 0.34.1rc1.dev41 and 0.36.0rc1.dev288.

#### ✅ Merged PRs
- [#75336](https://github.com/vllm-project/vllm/pull/75336) [Bugfix][EC] Keep a failed Mooncake reservation from failing the rest of its batch
- [#75165](https://github.com/vllm-project/vllm/pull/75165) [Bugfix][PP][XPU] Fix PP hang on XPU by posting the sampled-token recv right away
- [#75407](https://github.com/vllm-project/vllm/pull/75407) [Recipe][ROCm] Pin Ergo MI355X AgentX to the FP32 ReduceScatter image
- [#65923](https://github.com/vllm-project/vllm/pull/65923) [ROCm][MORI IO] Moriio hybrid load failure
- [#53073](https://github.com/vllm-project/vllm/pull/53073) [Bugfix][KV Offload] Fix shared-region ownership and startup cleanup
- [#75306](https://github.com/vllm-project/vllm/pull/75306) [Bugfix][Kernel] Validate residual and weight shapes in fused_add_rms_norm
- [#63787](https://github.com/vllm-project/vllm/pull/63787) [Bugfix][NIXL] Don't fail a completed KV transfer when telemetry is unavailable
- [#75318](https://github.com/vllm-project/vllm/pull/75318) [Bugfix][CI] Re-pin h2ovl-mississippi-800m PPL reference after #70270
- [#74328](https://github.com/vllm-project/vllm/pull/74328) [ROCm] Bump AITER to v0.1.32
- [#75289](https://github.com/vllm-project/vllm/pull/75289) [RL][AuxOutput] Add vocab-parallel top-k logprobs object delivery (return_topk_logprobs)
- [#72860](https://github.com/vllm-project/vllm/pull/72860) [Bugfix] Reuse FlashInfer tuning across launch settings
- [#62148](https://github.com/vllm-project/vllm/pull/62148) [Kernel][Perf] Add H20 block-FP8 fused MoE config for E=512,N=128 (Qwen3.5-397B-A17B-FP8 TP8, up to 2.0x)
- [#75342](https://github.com/vllm-project/vllm/pull/75342) [Bugfix][Qwen4Exp] Don't read the QSA ring from the null block
- [#71158](https://github.com/vllm-project/vllm/pull/71158) [Frontend] Run EngineCore directly in run_headless for single-node DP1 under vllm-rs
- [#72725](https://github.com/vllm-project/vllm/pull/72725) [Bugfix][KV Cache] Write the KV cache sizing warmup's KV to the null block
- [#75330](https://github.com/vllm-project/vllm/pull/75330) [Spec Decode] Log the mean draft length and document draft_early_exit
- [#74832](https://github.com/vllm-project/vllm/pull/74832) [Bugfix][EC] Wake ECMooncake ControlClient poller on warm connections
- [#69985](https://github.com/vllm-project/vllm/pull/69985) [4/6][-1.7G/10.9G CI test image][CI/Build][Docker] Layer PyTorch, FlashInfer, and runtime deps in vllm-runtime-base
- [#63161](https://github.com/vllm-project/vllm/pull/63161) [Bugfix][Frontend] Memoize parser-engine drop info across requests
- [#74613](https://github.com/vllm-project/vllm/pull/74613) [ROCm][Ergo] Shard the residual stream by token across TP for large forwards
- [#60550](https://github.com/vllm-project/vllm/pull/60550) [Bugfix][Frontend] Clean up failed online beam searches
- [#75264](https://github.com/vllm-project/vllm/pull/75264) [Model] Nemotron Shortcut: declare the GDP conv state's parts for heterogeneous-TP KV transfer
- [#72761](https://github.com/vllm-project/vllm/pull/72761) [Bugfix] Preserve MoE routed_experts in non-streaming online derenderer
- [#75218](https://github.com/vllm-project/vllm/pull/75218) Fix/GitHub markdown image rendering
- [#74206](https://github.com/vllm-project/vllm/pull/74206) [Test][Frontend] Cover Matryoshka embeddings with Base64 batches
- [#68446](https://github.com/vllm-project/vllm/pull/68446) [Bugfix][Batch Invariance] Keep top logprobs independent of other requests' logprobs
- [#75374](https://github.com/vllm-project/vllm/pull/75374) [Recipe][ROCm] Ergo MI355X AgentX: add the one-hour InferenceX results of #5737
- [#67367](https://github.com/vllm-project/vllm/pull/67367) [ROCm][Perf][DSv4.1] Keep few-row gfx950 top-512 calls in one block up to 36K
- [#74627](https://github.com/vllm-project/vllm/pull/74627) [Docs] Add Qwen3.5-4B and Qwen3-VL-8B-Instruct to batch invariance tested models
- [#74760](https://github.com/vllm-project/vllm/pull/74760) [Perf][Frontend] Cache repeated label tokenization for Liquid d1
- [#68509](https://github.com/vllm-project/vllm/pull/68509) [ROCm][gfx1250] Mistral-Large-4-1T-A52B-Quark-MXFP4 enablement
- [#68960](https://github.com/vllm-project/vllm/pull/68960) [CI][ROCm] Layer math in the float64 reference (T2 of #68016)
- [#75370](https://github.com/vllm-project/vllm/pull/75370) [Recipe][ROCm] Ergo MI355X AgentX: image 601890f5, sharded prefill options, per-point retune
- [#69984](https://github.com/vllm-project/vllm/pull/69984) [3/6][CI/Build][Docker] Restructure CUDA build stages around PyTorch and source pins
- [#71629](https://github.com/vllm-project/vllm/pull/71629) [HiSparse][DBO] Support HiSparse with dual batch overlap
- [#74731](https://github.com/vllm-project/vllm/pull/74731) [CI] Recover stale multi-node Docker networks and raise 2-node timeout
- [#72669](https://github.com/vllm-project/vllm/pull/72669) [Doc] Contract for reload-safe models, layers and kernels
- [#74977](https://github.com/vllm-project/vllm/pull/74977) [CI][Tests] Give ShardQ sequence-parallel tests a fixed KV cache size
- [#75266](https://github.com/vllm-project/vllm/pull/75266) [Bugfix][Model] ZAYA: match the fused CCA projection in compressed-tensors checkpoints
- [#75090](https://github.com/vllm-project/vllm/pull/75090) [ROCm][Ergo] Fused-EP prefill MoE with MXFP8 replicated shared expert and configurable FP8-KV prefill query limit
- [#68941](https://github.com/vllm-project/vllm/pull/68941) [XPU] Enable HiSparse on XPU
- [#74677](https://github.com/vllm-project/vllm/pull/74677) [ROCm][Spec Decode] DFlash/DSpark draft fc column-parallel at TP > 1
- [#75343](https://github.com/vllm-project/vllm/pull/75343) [ROCm][CI] Stub num_heads in the merged-cache sparse MLA test
- [#60843](https://github.com/vllm-project/vllm/pull/60843) [Core] Add --kv-cache-host-pinned: host-pinned KV cache on integrated GPUs (GB10, Thor)
- [#74732](https://github.com/vllm-project/vllm/pull/74732) [Metrics] Export CUDA graph step metrics to Prometheus by default
- [#75280](https://github.com/vllm-project/vllm/pull/75280) [ROCm][CI] Lower the (MI300) PyTorch Compilation Passes timeout to 45 min
- [#74738](https://github.com/vllm-project/vllm/pull/74738) [Perf][Quantization] Resolve Humming linear forward arguments once
- [#75298](https://github.com/vllm-project/vllm/pull/75298) [Bugfix][MM] Compute the Qianfan-OCR hf_ppl on the single tile vLLM scores
- [#75221](https://github.com/vllm-project/vllm/pull/75221) [CI][ROCm] Clean up once per file instead of after every test in model_executor
- [#70270](https://github.com/vllm-project/vllm/pull/70270) [Bugfix][Multimodal] Reject text fallback matches that change special tokens
- [#74881](https://github.com/vllm-project/vllm/pull/74881) [Perf][Spec Decode] Skip unreachable dynamic draft decode CUDA graphs
- [#75270](https://github.com/vllm-project/vllm/pull/75270) [Bugfix][Model] Remove GPU<->CPU syncs in ERNIE-4.5-VL
- [#75284](https://github.com/vllm-project/vllm/pull/75284) [ROCm][CI] Run the Muse Glimmer sandwich norm fusion test on MI355
- [#75172](https://github.com/vllm-project/vllm/pull/75172) [Bugfix][KV Offload] Drop a released plan's queued promotions
- [#75262](https://github.com/vllm-project/vllm/pull/75262) [Bugfix][KV Offload] Preserve replacement chunks on request invalidation
- [#73815](https://github.com/vllm-project/vllm/pull/73815) [Bugfix][Model] Construct audio and FOPE layers under no_init_weights
- [#69444](https://github.com/vllm-project/vllm/pull/69444) [Core][Inkling2] Back only readable conv history in the KV cache

#### 🐛 New Issues
- [#75286](https://github.com/vllm-project/vllm/issues/75286) [Bug]: MooncakeStoreWorker.unregister_kv_caches() during sleep does not drain send/receive transfer threads 💬3
- [#75377](https://github.com/vllm-project/vllm/issues/75377) [Perf][Inkling2][SM120]: Warm c32 DSpark throughput regressed ~36-40% between 0.34.1rc1.dev41 and 0.36.0rc1.dev288 (despite +128% KV win from #69444) `inkling` 💬3
- [#75376](https://github.com/vllm-project/vllm/issues/75376) [Bug][Spec Decode]: RedHatAI/Inkling-2-Mini-speculator.dflash2 crashes at rejection_sampler_utils.py:1237 (assert draft_vocab_size <= vocab_size) `inkling` 💬3
- [#75275](https://github.com/vllm-project/vllm/issues/75275) [RFC]: Decouple prefix state production (--prefix-match-unit / Mamba checkpoints) from local HBM prefix caching (--enable-prefix-caching) `kv-cache-manager` 💬2
- [#75321](https://github.com/vllm-project/vllm/issues/75321) [Feature]: Support `draft_early_exit` for Gemma 4 MTP `feature request` 💬1
- [#75297](https://github.com/vllm-project/vllm/issues/75297) [Bug]: [InferHunt] `IndexError` in `LMCacheConnectorV1Impl.request_finished` when disaggregated-prefill request aborts with empty `_output_token_ids` `kv-connector` 💬2
- [#75124](https://github.com/vllm-project/vllm/issues/75124) [Performance]: Score only candidate blocks in DeepSeek-V4.1 Ampere MXFP4 indexer prefill `deepseek` 💬2
- [#75366](https://github.com/vllm-project/vllm/issues/75366) [Tracking]: Consistent handling of aborted and errored streaming requests across endpoints 💬1
- [#75380](https://github.com/vllm-project/vllm/issues/75380) [Bug]: ROCm: ROCM_ATTN ignores logits_soft_cap, so Gemma-2 runs without its attention soft cap by default `rocm` 💬1
- [#75363](https://github.com/vllm-project/vllm/issues/75363) [RFC]: Use NCCL symmetric all-to-all for the batch-sharded sampling exchange `RFC`
- [#75317](https://github.com/vllm-project/vllm/issues/75317) [Bug]: [P/D] Prefill shutdown returns HTTP 200 "abort" for a request not yet admitted; decode engine then exits on missing remote_block_ids `bug` 💬1
- [#75344](https://github.com/vllm-project/vllm/issues/75344) [Bugfix][CLI] FlexibleArgumentParser misparses negative decimal option values 💬1
- [#75292](https://github.com/vllm-project/vllm/issues/75292) [Bug]: fused_add_rms_norm misindexes 3-D tensors with non-collapsible leading strides 💬1
- [#75309](https://github.com/vllm-project/vllm/issues/75309) [Bug]: internlm tool parser: a tool call cut by `max_tokens` makes the non-streaming chat completion fail (JSONDecodeError, HTTP 400); streaming returns the content `bug` `tool-calling` 💬1
- [#75260](https://github.com/vllm-project/vllm/issues/75260) [Bug][Multimodal] A repeated identical image can return wrong content when its image span still has to be prefilled (first request is always correct) `multi-modality` 💬1
- [#75277](https://github.com/vllm-project/vllm/issues/75277) [RFC]: Automatic calibration of the CUDA graph capture/replay threshold 💬1
- [#75228](https://github.com/vllm-project/vllm/issues/75228) Bind the embedded Mooncake bootstrap server to the host it already advertises 💬1
- [#75143](https://github.com/vllm-project/vllm/issues/75143) [Bug]: step3 and internlm tool parsers stream `arguments: ""` for a tool call without arguments (non-streaming gives `"{}"`) `bug` `tool-calling` 💬1
- [#75108](https://github.com/vllm-project/vllm/issues/75108) [Usage]: Qwen4-35B-A3B-FP8 tool argument fidelity under serial and concurrent serving on RTX 4090 and 5090 `tool-calling` `qwen` 💬1
- [#75148](https://github.com/vllm-project/vllm/issues/75148) [ROCm][AMD] MiniMax-M3.1-Flash gfx950 / MI355X Performance Optimization (vLLM) `rocm` `minimax` 💬1
- [#75130](https://github.com/vllm-project/vllm/issues/75130) [Performance]: AsyncLLM used directly never freezes its startup heap, so full GC passes stop the frontend for 200-400 ms 💬1
- [#75125](https://github.com/vllm-project/vllm/issues/75125) [Bugfix][CLI] --config=path silently ignores the YAML config file 💬1
- [#75114](https://github.com/vllm-project/vllm/issues/75114) [Bug]: [ROCm] DSv4.1 --monokernel: SIGTERM to the whole process group during a decode step can leave TP workers stuck in synchronize() `rocm` `deepseek` 💬1
- [#75291](https://github.com/vllm-project/vllm/issues/75291) [Bug]: fused_add_rms_norm does not validate residual shape or weight size
- [#75408](https://github.com/vllm-project/vllm/issues/75408) [Bug]: SparseMLACommonMetadataBuilder drops pcp_partitioned and undersizes _context_lens_cpu under PCP
- [#75406](https://github.com/vllm-project/vllm/issues/75406) [Bug][XPU]: KV cache is undersized because memory profiling counts freed allocations held by the Level Zero reuse cache as consumed `bug` `intel-gpu`
- [#75404](https://github.com/vllm-project/vllm/issues/75404) [Bug]: test_dcp_a2a packed A2A reference computes LSE in fp16/bf16 instead of fp32
- [#75365](https://github.com/vllm-project/vllm/issues/75365) [Bug][Kernel] `fp8_reciprocal_scale` overflows to `inf` on subnormal `scale`, quantizing `0.0f` to `NaN` or `+448.0f` `bug` `quantization`
- [#75350](https://github.com/vllm-project/vllm/issues/75350) [Feature]: Expose logical input usage for expanded decision reads
- [#75335](https://github.com/vllm-project/vllm/issues/75335) [Bug]: Qwen3.8-Flash-Next with --linear-backend b12x and MTP intermittently returns wrong tokens `qwen` `quantization`
- [#75313](https://github.com/vllm-project/vllm/issues/75313) [Bug]: Streaming input ignores structured_outputs on later turns `structured-output`
- [#75293](https://github.com/vllm-project/vllm/issues/75293) [Bug]: rotary_embedding ignores non-collapsible batch stride with 2-D positions
- [#75296](https://github.com/vllm-project/vllm/issues/75296) [Bug]: [InferHunt] Bidirectional KV pull skipped in `NixlPullConnectorScheduler.update_state_after_alloc` when `use_host_buffer=True`
- [#75224](https://github.com/vllm-project/vllm/issues/75224) [Bug][KV Offload]: A finished request's drain can evict the prefix it reused from the CPU tier
- [#75269](https://github.com/vllm-project/vllm/issues/75269) [Bug]: Ling 3.0 KDA uses the wrong head_dim with the native transformers config
- [#75179](https://github.com/vllm-project/vllm/issues/75179) [RFC]: Hot reload for the multimodal Encoder and ECConnector in EPD serving `multi-modality`
- [#75191](https://github.com/vllm-project/vllm/issues/75191) [Bug]: `MLAAttention` ignores `sliding_window` in `--kv-cache-dtype-skip-layers`, so sliding-window MLA layers keep the quantized KV cache dtype `bug` `quantization`
- [#75208](https://github.com/vllm-project/vllm/issues/75208) [Bug]: AWQ MoE model fails to start on Hopper when Humming is auto-selected (self.stride(1) must be divisible by 4) `quantization`
- [#75232](https://github.com/vllm-project/vllm/issues/75232) [Performance]: [Hybrid Mamba/GDN] --prefix-match-unit causes 0% hit & 2.5x-3.1x TTFT regression on sibling shared-prefix prompts (even with prefix_cache_retention_interval=None) `performance`
- [#75200](https://github.com/vllm-project/vllm/issues/75200) [Bug]: Engine hangs with pipeline parallelism + PCP when a PCP rank gets no tokens `bug`
- [#75115](https://github.com/vllm-project/vllm/issues/75115) [Bug]: [Rust Frontend] XML tool calls quote large unsigned integers and round values below i64::MIN `tool-calling` `rust`
- [#75177](https://github.com/vllm-project/vllm/issues/75177) [RFC]: Hot reload for disaggregated prefill and decode (Phase 7 of #73184) `kv-connector`
- [#75149](https://github.com/vllm-project/vllm/issues/75149) [Bug]: AsyncScheduler + streaming input (resumable=True) corrupts Mamba/GDN recurrent state in-place and poisons global prefix cache `kv-cache-manager`
- [#75151](https://github.com/vllm-project/vllm/issues/75151) [Bug]: KVConnector _handle_invalid_blocks + record_blocks_for_zeroing zeroes a live shared KV block while another RUNNING request decodes from it
- [#75150](https://github.com/vllm-project/vllm/issues/75150) [Bug]: RSWAManager + streaming input (resumable=True) exposes evicted null_block gap inside Turn-2 reference prefix
- [#75146](https://github.com/vllm-project/vllm/issues/75146) [Bug]: MultiConnector: a child connector with an explicit `engine_id` gets no `_dp{rank}` suffix, so all DP ranks share one NIXL engine_id `bug` `kv-connector`
- [#75110](https://github.com/vllm-project/vllm/issues/75110) [Bug]: FLASHINFER_TS multiplies the layer `q_scale` into `softmax_scale` when the KV cache is not FP8 and the query is not quantized `bug` `quantization`
- [#75118](https://github.com/vllm-project/vllm/issues/75118) [Bug]: Qwen4-35B-A3B-FP8 visual understanding generates nonsense on L20 (Ada Lovelace) but works correctly on A800 (Ampere) `bug` `qwen`
- [#75106](https://github.com/vllm-project/vllm/issues/75106) [Bug]: top_k_per_row_decode / top_k_per_row_prefill write past the end of the indices tensor whenever numRows/topK disagree with its shape (no consistency validation) `bug`

#### 🔒 Closed Issues
- [#41820](https://github.com/vllm-project/vllm/issues/41820) [Performance]: Deepseek-V4 Support and Optimization on ROCm Backend
- [#68784](https://github.com/vllm-project/vllm/issues/68784) [Tracking] Rust frontend as default
- [#45315](https://github.com/vllm-project/vllm/issues/45315) [Feature]: Simplify ROCm whl installation by removing libmpi_cxx dependency
- [#72702](https://github.com/vllm-project/vllm/issues/72702) [Bug]: Beam under `VLLM_BATCH_INVARIANT=1`: results change once the step has 512 tokens (the fused QK norm picks its Triton tile from the token count)
- [#59382](https://github.com/vllm-project/vllm/issues/59382) [RFC]: MoRIIO WRITE failure handling and safe KV block reclamation
- [#61027](https://github.com/vllm-project/vllm/issues/61027) [Bug]: CPU MXFP4 MoE (gpt-oss) broken on AMD EPYC after AMX gate
- [#58145](https://github.com/vllm-project/vllm/issues/58145) [Bug]: Mistral's "always adjust_request" grammar path rebuilds the tool parser and compiles regex over the full vocab on the main event loop, on every request — even tool_choice="none"
- [#74865](https://github.com/vllm-project/vllm/issues/74865) [Performance]: Mixed-length Qwen4 prefills on 2× RTX 4090 — short TTFT versus long-request tail latency
- [#68282](https://github.com/vllm-project/vllm/issues/68282) [Bug][Spec Decode] DSpark initialization fails with EPLB under PCP-only expert parallelism
- [#60471](https://github.com/vllm-project/vllm/issues/60471) [Bug]: FlashInfer CUTLASS MoE OOM during serving after successful memory profiling (NVFP4, DP+EP)
- [#74718](https://github.com/vllm-project/vllm/issues/74718) [Bug]: LoRARequest accepts an empty lora_path under python -O
- [#74730](https://github.com/vllm-project/vllm/issues/74730) [Bug]: ECCPUConnector charges an aborted reader's failure to the next EPD request
- [#75291](https://github.com/vllm-project/vllm/issues/75291) [Bug]: fused_add_rms_norm does not validate residual shape or weight size
- [#75404](https://github.com/vllm-project/vllm/issues/75404) [Bug]: test_dcp_a2a packed A2A reference computes LSE in fp16/bf16 instead of fp32
- [#72737](https://github.com/vllm-project/vllm/issues/72737) [Bug]: Nonstreaming derender drops actual MoE `routed_experts`
- [#74240](https://github.com/vllm-project/vllm/issues/74240) [Bug]: DeepGEMM MoE fallback to Triton can under-allocate workspace during engine profiling
- [#75224](https://github.com/vllm-project/vllm/issues/75224) [Bug][KV Offload]: A finished request's drain can evict the prefix it reused from the CPU tier
- [#75115](https://github.com/vllm-project/vllm/issues/75115) [Bug]: [Rust Frontend] XML tool calls quote large unsigned integers and round values below i64::MIN
- [#71539](https://github.com/vllm-project/vllm/issues/71539) [Bug]: Mooncake connector applies one kernel-block split ratio to every KV cache group

### SGLang (`sgl-project/sglang`)

**Stars:** 39,957 · **Open issues:** 9,088 · **Last push:** <1h ago

On December 18, 2026, there were no new releases for SGLang; however, several significant pull requests were merged that enhanced the project's capabilities. Key features included improvements to disaggregation with features for handling SWA and draft-ring head slices on GPU (#58299), as well as enhancements to the rust-server for processing multimodal input without needing a /generate endpoint (#58887). Notable fixes addressed issues such as ensuring that the DWDPWeightManager synchronizes CUDA VMM weight buffers correctly before unmapping them (#59129) and resolving a bug where retracted requests were improperly queued (#58957). Among the new issues, the proposal to support inline MP4 video input in Messages and Responses APIs (#59117) garnered attention, signaling potential future enhancements in media handling.

#### ✅ Merged PRs
- [#58299](https://github.com/sgl-project/sglang/pull/58299) [Feat] disaggregation/mooncake: Gather SWA and draft-ring head slices on GPU for TP-up
- [#59048](https://github.com/sgl-project/sglang/pull/59048) [CI] WeightCache: Expand the weight-cache-daemon rerun group
- [#40731](https://github.com/sgl-project/sglang/pull/40731) [Fix] disaggregation: Pin a retract rebootstrap to the prefill DP rank the receiver is bound to
- [#59063](https://github.com/sgl-project/sglang/pull/59063) [Doc] [NPU] docs: fix issues found by aidd
- [#54305](https://github.com/sgl-project/sglang/pull/54305) [Test] [NPU] models: Add Cosmos3-Nano Reasoner NPU test case
- [#54880](https://github.com/sgl-project/sglang/pull/54880) [Doc] [NPU] docs: Add FAQ entries for libhccl import failure and missing python3-dev headers
- [#59228](https://github.com/sgl-project/sglang/pull/59228) [Doc] sgl-router: Update EXAMPLES.md for the affinity-load-factor default of 4
- [#56831](https://github.com/sgl-project/sglang/pull/56831) [Feat] processor: Lower DeepSeek-V4/V4.1 forced tool calls and strict tools to their xgrammar model tags
- [#59195](https://github.com/sgl-project/sglang/pull/59195) [Perf] sgl-router: Raise the default --affinity-load-factor to 4 and document tuning
- [#59135](https://github.com/sgl-project/sglang/pull/59135) [Chore] diffusion: Retire the deprecated eager benchmark flag
- [#59138](https://github.com/sgl-project/sglang/pull/59138) [Fix] diffusion: Log per-shard direct I/O retries at debug level
- [#59170](https://github.com/sgl-project/sglang/pull/59170) [Feat] model-runner: Fence shared graph-pool memory behind off-stream reader events
- [#59084](https://github.com/sgl-project/sglang/pull/59084) [Fix] entrypoints: Surface the refused request field as param on /generate errors
- [#59068](https://github.com/sgl-project/sglang/pull/59068) [Fix] scheduler: Count a LoRA as running only once its request is admitted; classify parked storage hits by bootstrap state
- [#59184](https://github.com/sgl-project/sglang/pull/59184) [Feat] scheduler: Accept an event timestamp in record_scheduler_idle
- [#59194](https://github.com/sgl-project/sglang/pull/59194) [Fix] mem_cache: Keep a leaf's Full host copy when finding host room for its SWA copy
- [#59188](https://github.com/sgl-project/sglang/pull/59188) [Refactor] pp: Overridable hooks for the output-exchange order and copy-stream fence
- [#58887](https://github.com/sgl-project/sglang/pull/58887) [Feat] rust-server: Process a request's multimodal input without a /generate
- [#58980](https://github.com/sgl-project/sglang/pull/58980) [Perf] multimodal: Skip the encoder-dtype cast for media that lies outside the current extend
- [#58966](https://github.com/sgl-project/sglang/pull/58966) [Perf] pd: Queue a last KV send's host index copies before its forward launches
- [#58880](https://github.com/sgl-project/sglang/pull/58880) [Feat] rust-server: Async multimodal offload, ingress context and status-carrying media/abort errors
- [#58949](https://github.com/sgl-project/sglang/pull/58949) [Feat] disaggregation: Report prefill bootstrap requests that decode has reserved KV for
- [#59204](https://github.com/sgl-project/sglang/pull/59204) [Doc] cookbook: Unify diffusion action policy quick starts
- [#58549](https://github.com/sgl-project/sglang/pull/58549) [Feat] metrics: Add --metrics-server-port to serve Prometheus /metrics on a dedicated port
- [#58961](https://github.com/sgl-project/sglang/pull/58961) [Perf] multimodal: Cap the parallel BLAKE3 digest at 4 threads above 2 MiB
- [#58878](https://github.com/sgl-project/sglang/pull/58878) [Feat] radix-tree: Public Rust API for extending the tree core from another crate
- [#58896](https://github.com/sgl-project/sglang/pull/58896) [Perf] mem_cache: Back up and restore a retracted request's unified KV without a host sync
- [#58889](https://github.com/sgl-project/sglang/pull/58889) [Perf] mem_cache: Pack unified-memory ends on the device around rows a network transfer still holds
- [#58879](https://github.com/sgl-project/sglang/pull/58879) [Perf] pp: Size non-first-stage prefill graph proxy buffers to per-rank rows
- [#58874](https://github.com/sgl-project/sglang/pull/58874) [Test] test: Add an eventually() helper and poll instead of sleeping in five tests
- [#58884](https://github.com/sgl-project/sglang/pull/58884) [Feat] spec: Keep decode rounds without draft proposals out of the draft acceptance statistics
- [#58876](https://github.com/sgl-project/sglang/pull/58876) [Fix] dp-attention: Fill the idle rank's dummy extend on device instead of from host lists
- [#59125](https://github.com/sgl-project/sglang/pull/59125) [CI] base-b: Move slow Nemotron and CUDA graph persistence e2e off the per-commit H100 lane
- [#59158](https://github.com/sgl-project/sglang/pull/59158) [CI] jit-kernel: Run kernel correctness tests that need no Hopper path on the 5090 shards
- [#56010](https://github.com/sgl-project/sglang/pull/56010) [Perf] dspark: Split dense top-p accept sampling across the DP-TP group
- [#58989](https://github.com/sgl-project/sglang/pull/58989) [Doc] cookbook: Deprecate legacy pickers, polish HIG layout, and clean website copy
- [#57574](https://github.com/sgl-project/sglang/pull/57574) [CI] prefetch: fetch only the Vidu S3 Mini files
- [#58899](https://github.com/sgl-project/sglang/pull/58899) [CI] disaggregation: Skip FlashInfer autotuning in the GB300 PD accuracy test
- [#59137](https://github.com/sgl-project/sglang/pull/59137) [Doc] diffusion: Document LTX and JoyEcho frame rounding

#### 🐛 New Issues
- [#59117](https://github.com/sgl-project/sglang/issues/59117) [Feature] Support inline MP4 video input in Messages and Responses APIs 💬2
- [#59234](https://github.com/sgl-project/sglang/issues/59234) [RFC] attention: Fold --dsa-*/--dsv4-*/--qsa-* kernel flags into --attention-backend / --prefill-attention-backend / --decode-attention-backend 💬1
- [#59004](https://github.com/sgl-project/sglang/issues/59004) [CI] 1-gpu-h100 PR jobs wait about 12 hours: H100 work per PR grew by a third in a week; proposals to cut it `ci` 💬1
- [#59129](https://github.com/sgl-project/sglang/issues/59129) [Bug] DWDPWeightManager.release() unmaps CUDA VMM weight buffers without synchronizing the copy stream 💬1
- [#59172](https://github.com/sgl-project/sglang/issues/59172) NetworkAddress.parse misparses bare IPv6 literals as hostname plus port 1 💬1
- [#58987](https://github.com/sgl-project/sglang/issues/58987) [Bug] HiCacheFastFile duplicate-write path races with `LRUFileEvictor._preevict_batch()` 💬1
- [#58957](https://github.com/sgl-project/sglang/issues/58957) [Bug] Under `--schedule-policy fcfs` (default), a retracted request is re-queued at the back, behind every request that arrived after it 💬1
- [#59006](https://github.com/sgl-project/sglang/issues/59006) [Bug] mamba selective_state_update raises AttributeError on default out=None and Mamba-2 dt_bias=None 💬1
- [#58941](https://github.com/sgl-project/sglang/issues/58941) [CI] Approved fork-PR workflow runs (including required Lint) sometimes stay queued with zero jobs `ci` 💬1
- [#58954](https://github.com/sgl-project/sglang/issues/58954) [Bug] Decode aborts the older request with HTTP 500 "Out of memory even after retracting all other requests" while a parked chunked prefill holds the KV; default flags 💬1
- [#58951](https://github.com/sgl-project/sglang/issues/58951) [Bug] An `ignore_eos` request at the largest `max_new_tokens` the server accepts is never scheduled on an idle server, and blocks the queue (regression from #56979) 💬1
- [#59240](https://github.com/sgl-project/sglang/issues/59240) [DeepSeek-V4.1] Prefill Indexer score tiles still OOM on long cold prompts; which fix direction is wanted?
- [#59235](https://github.com/sgl-project/sglang/issues/59235) [RFC] Partitioned unified-memory devices: quota detection and weight-aware KV sizing (follow-up to #47655)
- [#59231](https://github.com/sgl-project/sglang/issues/59231) benchmark: parse_image_resolution rejects uppercase or whitespace-padded presets
- [#59224](https://github.com/sgl-project/sglang/issues/59224) [Bug] LoRA fails on text-only Qwen3.5 checkpoints (Qwen3_5ForCausalLM): get_hidden_dim not implemented for in_proj_qkvz
- [#59189](https://github.com/sgl-project/sglang/issues/59189) [Bug] Decode HiCache returns HTTP 500 on Mamba hybrid models when a match is under-reported
- [#59187](https://github.com/sgl-project/sglang/issues/59187) server_args: honor `--config=FILE` syntax instead of silently ignoring the config file
- [#59181](https://github.com/sgl-project/sglang/issues/59181) [Bug] [Spec] MHA DFlashDraftKVRing is disabled under DP attention (--attn-dp-size > 1)
- [#58943](https://github.com/sgl-project/sglang/issues/58943) [RFC] Bootstrap a weight cache daemon from a weight snapshot
- [#59144](https://github.com/sgl-project/sglang/issues/59144) [Bug] HiCache write_back misses stored KV on Mamba hybrid models when a match is under-reported
- [#59143](https://github.com/sgl-project/sglang/issues/59143) [Bug] HiCache write_back with --enable-unified-memory crashes the scheduler: "cannot demote node"
- [#59142](https://github.com/sgl-project/sglang/issues/59142) [Bug] Deterministic inference at TP>2 is not batch-invariant: 8 pinned NCCL tree channels still reduce rows in an offset- and size-dependent order
- [#59128](https://github.com/sgl-project/sglang/issues/59128) [Bug] HiCache File startup scan charges and evicts pages from another model with an overlapping suffix
- [#59090](https://github.com/sgl-project/sglang/issues/59090) [Bug] Qwen3CoderDetector: streaming JSON corruption & structural tag issues on zero-arg / non-strict tools
- [#59083](https://github.com/sgl-project/sglang/issues/59083) Optional peer-host allowlist for disaggregated encoder destinations
- [#59079](https://github.com/sgl-project/sglang/issues/59079) [Bug] GigaChat3 tool-call parser drops calls or leaks raw markup into content
- [#59061](https://github.com/sgl-project/sglang/issues/59061) [Bug]: Ollama options.seed maps to a non-existent SamplingParams field
- [#59058](https://github.com/sgl-project/sglang/issues/59058) [Bug] disaggregation/nixl: _init_hetero_tp_prep_handle shares a singleton _slice_src dlist across decode peers with different TP sizes
- [#59037](https://github.com/sgl-project/sglang/issues/59037) [Bug] disaggregation: StaticKVStorage omits StateType.BLOCK_SCALE for HybridLinearKVPool wrapping MXFP8/FP4 full-attention KV pools
- [#59016](https://github.com/sgl-project/sglang/issues/59016) [Tracking] Unify chat rendering, tokenization, and reasoning state on sglang-processor
- [#58919](https://github.com/sgl-project/sglang/issues/58919) [Feature] [HiCache] Support buffer_only with DCP for L3 storage
- [#59010](https://github.com/sgl-project/sglang/issues/59010) [Bug] FA3 changes the last BF16 attention output between q_len 9 and 10 on H100 (head_dim=64)
- [#59009](https://github.com/sgl-project/sglang/issues/59009) [Bug] Deterministic inference returns different text across batch sizes with torch.compile on H100
- [#59005](https://github.com/sgl-project/sglang/issues/59005) [Bug] diffusion apply_rotary_embedding corrupts last-dim-strided views and fails on multi-batch CFG slices
- [#58999](https://github.com/sgl-project/sglang/issues/58999) [Feature] Reuse the text prefix across different images on Qwen4-35B-A3B
- [#58995](https://github.com/sgl-project/sglang/issues/58995) [Feature] Reduce repeated Mooncake window checks during hybrid prefix lookup
- [#58992](https://github.com/sgl-project/sglang/issues/58992) [Bug] Last PP stage next-slot communication can race with ongoing forward collectives under async output buffering
- [#58990](https://github.com/sgl-project/sglang/issues/58990) [Feature] Make the post-load distributed barrier timeout configurable
- [#58952](https://github.com/sgl-project/sglang/issues/58952) [Bug] An explicit `max_new_tokens` that fits the KV pool is still lowered by `page_size + 1` without notice (`finish_reason: length`)

#### 🔒 Closed Issues
- [#43085](https://github.com/sgl-project/sglang/issues/43085) [Bug]
- [#44932](https://github.com/sgl-project/sglang/issues/44932) [Bug] /v1/messages returns HTTP 500 for gpt-oss when the history contains a thinking block
- [#36943](https://github.com/sgl-project/sglang/issues/36943) [Bug] --enable-symm-mem: all TP schedulers deadlock silently in ncclCommWindowRegister (blocking UDS recvmsg, no timeout) when the symmetric-memory pool grows at runtime
- [#44959](https://github.com/sgl-project/sglang/issues/44959) [NPU] Please keep publishing Docker images for Ascend 910B
- [#44931](https://github.com/sgl-project/sglang/issues/44931) [Bug] gpt-oss on /v1/chat/completions drops replayed reasoning: the template reads `thinking`, SGLang only forwards `reasoning_content`
- [#59234](https://github.com/sgl-project/sglang/issues/59234) [RFC] attention: Fold --dsa-*/--dsv4-*/--qsa-* kernel flags into --attention-backend / --prefill-attention-backend / --decode-attention-backend
- [#45032](https://github.com/sgl-project/sglang/issues/45032) [Bug] InternVL with a GPT-OSS backbone fails to load weights (UnboundLocalError: stacked_params_mapping)
- [#45030](https://github.com/sgl-project/sglang/issues/45030) [Feature] Streamed restore: chunked materialization for oversized storage hits in buffer_only HiCache mode
- [#45021](https://github.com/sgl-project/sglang/issues/45021) [Bug] [model-gateway] QueueProcessor leaks a rate-limit token when a queued client disconnects
- [#45014](https://github.com/sgl-project/sglang/issues/45014) [Bug] Unauthenticated Mooncake STAGING_RSP chunk index causes Prefill scheduler OOM
- [#45012](https://github.com/sgl-project/sglang/issues/45012) [Bug] Unauthenticated Mooncake Decode registrations can exhaust Prefill memory and cause inference denial of service
- [#45011](https://github.com/sgl-project/sglang/issues/45011) [Feature] Allow DWDP with pipeline parallelism (`--pp-size > 1`)
- [#45008](https://github.com/sgl-project/sglang/issues/45008) [Bug] Client-supplied bootstrap address in Decode worker requests enables SSRF and blocks shared request processing
- [#45002](https://github.com/sgl-project/sglang/issues/45002) [Bug] Client-controlled RID prefix allows cross-request abort through disconnect cleanup
- [#44999](https://github.com/sgl-project/sglang/issues/44999) [Bug] Marlin MoE (AWQ W4A16) on SM86 intermittently returns wrong expert outputs, even for a single request; the Triton WNA16 kernel is exact
- [#44998](https://github.com/sgl-project/sglang/issues/44998) [Bug] NVFP4 Marlin fallback (SM80-SM90) garbles every output when the block scales are small (vllm-project/vllm#34577 not ported)
- [#44941](https://github.com/sgl-project/sglang/issues/44941) DeepSeek V3.2/V4/V4.1 streaming tool-call parser: pre-existing bugs found while fuzzing
- [#58566](https://github.com/sgl-project/sglang/issues/58566) [Bug] FlashInfer MegaMoE with pipeline parallelism fails startup autotuning (full WORLD process group check)

### llama.cpp (`ggml-org/llama.cpp`)

**Stars:** 139,616 · **Open issues:** 3,197 · **Last push:** <1h ago

On December 18, 2026, several updates were released for llama.cpp, including version b13435, which introduced the `--moe-cache-fit` option to select MoE cache parameters, and b13433, which added Aion Instruct model support. Noteworthy merged pull requests included enhancements for CUDA to support indexed bias in the FA MMA f16 kernel and a fix for crashes on very short voice clips related to the qwen3tts model. Additionally, issues were raised regarding a performance regression following a recent update, as well as compile bugs affecting various components. The focus on improving functionality and addressing performance concerns highlights the ongoing development efforts within the llama.cpp ecosystem.

#### 🚀 New Releases
- [b13435](https://github.com/ggml-org/llama.cpp/releases/tag/b13435) b13435
- [b13433](https://github.com/ggml-org/llama.cpp/releases/tag/b13433) b13433
- [b13432](https://github.com/ggml-org/llama.cpp/releases/tag/b13432) b13432
- [b13418](https://github.com/ggml-org/llama.cpp/releases/tag/b13418) b13418
- [b13417](https://github.com/ggml-org/llama.cpp/releases/tag/b13417) b13417
- [b13415](https://github.com/ggml-org/llama.cpp/releases/tag/b13415) b13415
- [b13414](https://github.com/ggml-org/llama.cpp/releases/tag/b13414) b13414
- [b13413](https://github.com/ggml-org/llama.cpp/releases/tag/b13413) b13413
- [b13412](https://github.com/ggml-org/llama.cpp/releases/tag/b13412) b13412
- [b13411](https://github.com/ggml-org/llama.cpp/releases/tag/b13411) b13411

#### ✅ Merged PRs
- [#35037](https://github.com/ggml-org/llama.cpp/pull/35037) model : read EXAONE 4 sliding window from GGUF
- [#35052](https://github.com/ggml-org/llama.cpp/pull/35052) model : support built-in MTP for NemoChonk
- [#35028](https://github.com/ggml-org/llama.cpp/pull/35028) model : add Mistral NemoChonk Nano and Flash support
- [#34916](https://github.com/ggml-org/llama.cpp/pull/34916) qwen4exp : reject PLE metadata with overlapping head ranges
- [#34350](https://github.com/ggml-org/llama.cpp/pull/34350) app: llama serve now uses service mode
- [#32358](https://github.com/ggml-org/llama.cpp/pull/32358) server: allow shared-prefix prompt across slots
- [#33180](https://github.com/ggml-org/llama.cpp/pull/33180) CUDA: support the indexed bias in the FA MMA f16 kernel
- [#34436](https://github.com/ggml-org/llama.cpp/pull/34436) mtmd : use BF16 accumulation in the pixtral graph
- [#34927](https://github.com/ggml-org/llama.cpp/pull/34927) chat : respect string tool arguments in the autoparser
- [#35033](https://github.com/ggml-org/llama.cpp/pull/35033) codeowners : refresh teams and maintainer PRs link
- [#34975](https://github.com/ggml-org/llama.cpp/pull/34975) ci : fix workspace ownership after HIP quality check
- [#34676](https://github.com/ggml-org/llama.cpp/pull/34676) server: realtime text deltas hold back an incomplete UTF-8 character
- [#35001](https://github.com/ggml-org/llama.cpp/pull/35001) model: merge qkv_gate and ssm_beta_alpha for qwen35moe as well
- [#34988](https://github.com/ggml-org/llama.cpp/pull/34988) vulkan: compile shaderc with optimizations even in a debug build to avoid CI slowdown
- [#34980](https://github.com/ggml-org/llama.cpp/pull/34980) convert: download chat_template.jinja for --remote models
- [#34995](https://github.com/ggml-org/llama.cpp/pull/34995) jinja : fix `in` operator when the left side is an array
- [#34318](https://github.com/ggml-org/llama.cpp/pull/34318) common : add --moe-cache-fit to pick the MoE cache arguments
- [#34205](https://github.com/ggml-org/llama.cpp/pull/34205) models: add Aion Instruct support
- [#34896](https://github.com/ggml-org/llama.cpp/pull/34896) cuda, ggml : fix compiler warnings
- [#34853](https://github.com/ggml-org/llama.cpp/pull/34853) vendor : update cpp-httplib-0.71.0
- [#35002](https://github.com/ggml-org/llama.cpp/pull/35002) ci : make CUDA and Metal server jobs use more workers
- [#33281](https://github.com/ggml-org/llama.cpp/pull/33281) webgpu : add RWKV_WKV7 support
- [#34964](https://github.com/ggml-org/llama.cpp/pull/34964) llama : size the k-pool reserve of a unified KV cache by its stream count
- [#34993](https://github.com/ggml-org/llama.cpp/pull/34993) mtmd : fix crash on very short voice clips (qwen3tts)
- [#34962](https://github.com/ggml-org/llama.cpp/pull/34962) CUDA: use the tile kernel for DKQ=576 FA with a separate V
- [#34778](https://github.com/ggml-org/llama.cpp/pull/34778) mtmd : fix the op list of the unsupported ops warning
- [#34788](https://github.com/ggml-org/llama.cpp/pull/34788) gglm-cpu: Add POWER9 VSX path for ggml_vec_dot_f16_f32
- [#33262](https://github.com/ggml-org/llama.cpp/pull/33262) ggml-zdnn: use remote zAIU capability for operations
- [#34478](https://github.com/ggml-org/llama.cpp/pull/34478) ggml-zdnn: add mmap support
- [#34524](https://github.com/ggml-org/llama.cpp/pull/34524) common : link libutil on IBM i
- [#29144](https://github.com/ggml-org/llama.cpp/pull/29144) llama : reject lora adapters with a wrong expert count (#29128)
- [#31751](https://github.com/ggml-org/llama.cpp/pull/31751) CUDA: avoid J=32 MMQ register spills on RDNA3
- [#34591](https://github.com/ggml-org/llama.cpp/pull/34591) cuda : support noncontiguous inputs for argmax and cross entropy loss
- [#34989](https://github.com/ggml-org/llama.cpp/pull/34989) ci : drop debug builds from ci/run.sh
- [#33794](https://github.com/ggml-org/llama.cpp/pull/33794) Improve the automatic type allocation with degrade-one delta-KL
- [#34985](https://github.com/ggml-org/llama.cpp/pull/34985) metal : touching memory ranges do not intersect
- [#34973](https://github.com/ggml-org/llama.cpp/pull/34973) MOE-Cache: Enable Gate/Up/Swiglu fusion
- [#34898](https://github.com/ggml-org/llama.cpp/pull/34898) ggml-alloc : don't insert zero-size blocks into the free list
- [#34957](https://github.com/ggml-org/llama.cpp/pull/34957) ggml-cpu : ignore skipped nodes in ggml_graph_plan
- [#34236](https://github.com/ggml-org/llama.cpp/pull/34236) sycl: bring scalar transpose to SYCL
- [#34569](https://github.com/ggml-org/llama.cpp/pull/34569) sycl : support ggml_internal_top_k_rows

#### 🐛 New Issues
- [#35027](https://github.com/ggml-org/llama.cpp/issues/35027) Feature Request: Support for mistralai/NemoChonk-Nano-95B-A7B-Preview (Mistral 5 Nano)
- [#34981](https://github.com/ggml-org/llama.cpp/issues/34981) Compile bug: ggml/src/ggml-cuda/internal-ops.cu `bug-unconfirmed` 💬4
- [#35042](https://github.com/ggml-org/llama.cpp/issues/35042) Misc. bug: Misc. bug: --moe-cache-fit keeps all experts on the GPU when an unrelated -ot is given, then the load fails with OOM `bug-unconfirmed` 💬1
- [#35004](https://github.com/ggml-org/llama.cpp/issues/35004) Misc. bug: Performance regression after #34202 `bug-unconfirmed` 💬1
- [#34999](https://github.com/ggml-org/llama.cpp/issues/34999) Feature Request: Vulkan: larger mul_mat_vec workgroups for 8-bit and 16-bit weights on AMD RDNA3 💬1
- [#34969](https://github.com/ggml-org/llama.cpp/issues/34969) Misc. bug: HF file names with `#` or `?` are truncated in resolve URLs `bug-unconfirmed` 💬1
- [#35054](https://github.com/ggml-org/llama.cpp/issues/35054) Compile bug: compiling vulkan fails `bug-unconfirmed`
- [#35035](https://github.com/ggml-org/llama.cpp/issues/35035) EXAONE family: cleanup, fixes and model support `enhancement`
- [#35016](https://github.com/ggml-org/llama.cpp/issues/35016) Eval bug: llama-server hangs after the first token with --moe-cache-cpu-share and --prio (CUDA) `bug-unconfirmed`
- [#35043](https://github.com/ggml-org/llama.cpp/issues/35043) Misc. bug: resolve_fused_ops: Flash Attention over K/V rows not supported, set to disabled `bug-unconfirmed`
- [#35038](https://github.com/ggml-org/llama.cpp/issues/35038) Misc. bug: Adding a system message to an existing conversation discards the message at first `bug-unconfirmed`
- [#35029](https://github.com/ggml-org/llama.cpp/issues/35029) Eval bug: OpenCL aborts on context shift with a q8_0/q4_0 K cache (no CPY f32 -> q8_0/q4_0)
- [#35022](https://github.com/ggml-org/llama.cpp/issues/35022) Misc. bug: Gemma 4 tool-call grammar silently drops an argument written out of alphabetical order
- [#35019](https://github.com/ggml-org/llama.cpp/issues/35019) Eval bug: Per-step host RAM ([heap]) and RssShmem memory leak in --split-mode tensor on ROCm `bug-unconfirmed`
- [#34976](https://github.com/ggml-org/llama.cpp/issues/34976) Misc. bug: convert_hf_to_gguf.py --remote produces GGUFs without a chat template `bug-unconfirmed`
- [#34998](https://github.com/ggml-org/llama.cpp/issues/34998) Eval bug: truncated and looping replies `bug-unconfirmed`
- [#34977](https://github.com/ggml-org/llama.cpp/issues/34977) mtmd: Kokoro speed is not the rate asked for (per-phoneme duration rounding)
- [#34966](https://github.com/ggml-org/llama.cpp/issues/34966) Misc. bug: server n_probs logprobs are a bit too high (float softmax sum)

#### 🔒 Closed Issues
- [#26669](https://github.com/ggml-org/llama.cpp/issues/26669) Feature Request: Support for Laguna S 2.1 DFlash
- [#30238](https://github.com/ggml-org/llama.cpp/issues/30238) Feature Request: Add support for configurable completion endpoints
- [#30503](https://github.com/ggml-org/llama.cpp/issues/30503) vulkan: coopmat FA silently falls back to scalar on Intel Xe2 (driver advertises only 8x16x16)
- [#31458](https://github.com/ggml-org/llama.cpp/issues/31458) Compile bug: tools/server/server-context.cpp fails to compile with Intel icx/icpx: std::setw missing <iomanip> include
- [#31565](https://github.com/ggml-org/llama.cpp/issues/31565) Misc. bug: llama web UI does NOT list some models (name issue) but /v1/models endpoint does list them
- [#31553](https://github.com/ggml-org/llama.cpp/issues/31553) Misc. bug: /v1/messages returns stop_reason "end_turn" when a stop sequence matched
- [#34976](https://github.com/ggml-org/llama.cpp/issues/34976) Misc. bug: convert_hf_to_gguf.py --remote produces GGUFs without a chat template

### Ollama (`ollama/ollama`)

**Stars:** 190,534 · **Open issues:** 5,229 · **Last push:** <1h ago

On December 18, 2026, Ollama released version v0.40.24 of its software, including support for MolmoWeb2's new open browser agents, which can read screenshots and execute tasks on websites. The update encourages users to pull the molmoweb2 model, specifically the 9B variant, to leverage these capabilities. Significant merged features included improvements to logging practices and enhanced support for MolmoWeb2 browser actions. High priority new issues emerged, such as a reported bug with the OLLAMA_HOST using uppercase schemes and an intermittent CUDA failure affecting the nemotron-3-nano model on DGX Spark.

#### 🚀 New Releases
- [v0.40.24-rc1](https://github.com/ollama/ollama/releases/tag/v0.40.24-rc1) v0.40.24

#### ✅ Merged PRs
- [#20648](https://github.com/ollama/ollama/pull/20648) llama.cpp: version bump b13448
- [#20647](https://github.com/ollama/ollama/pull/20647) docs: added descriptions to api endpoint docs
- [#20566](https://github.com/ollama/ollama/pull/20566) server: abort interrupted cloud responses after gin recovery
- [#20339](https://github.com/ollama/ollama/pull/20339) mlxrunner: Qwen4 and 3.8 flash next MXFP8 projection, connection and shared expert kernels
- [#20631](https://github.com/ollama/ollama/pull/20631) launch: prefer npm for the Ollama Pi plugin
- [#20639](https://github.com/ollama/ollama/pull/20639) server, parsers: clean up logging
- [#20390](https://github.com/ollama/ollama/pull/20390) docs: document openai audio endpoints in openapi
- [#20248](https://github.com/ollama/ollama/pull/20248) docs: refresh retired cloud model tags in the integration guides
- [#20388](https://github.com/ollama/ollama/pull/20388) docs: document openai models and embeddings in openapi
- [#20387](https://github.com/ollama/ollama/pull/20387) docs: document web search and fetch in openapi
- [#20389](https://github.com/ollama/ollama/pull/20389) docs: document openai generation endpoints in openapi
- [#20391](https://github.com/ollama/ollama/pull/20391) docs: document anthropic messages in openapi
- [#20604](https://github.com/ollama/ollama/pull/20604) model/renderers: support MolmoWeb2 browser actions
- [#20592](https://github.com/ollama/ollama/pull/20592) mlxrunner: leave a qwen4 head that is not 8-bit to the target
- [#20635](https://github.com/ollama/ollama/pull/20635) build: update Go toolchain and dependencies
- [#20602](https://github.com/ollama/ollama/pull/20602) llama.cpp: version bump b13396

#### 🐛 New Issues
- [#20612](https://github.com/ollama/ollama/issues/20612) [Bug]: OLLAMA_HOST with uppercase scheme gets the wrong default port 💬4
- [#20628](https://github.com/ollama/ollama/issues/20628) Intermittent CUDA failure running nemotron-3-nano:4b on DGX Spark `bug` 💬2
- [#20609](https://github.com/ollama/ollama/issues/20609) HIGH CVE reported in golang toolchain `bug` 💬1
- [#20608](https://github.com/ollama/ollama/issues/20608) qwen3-coder: tool call written after text, without `<tool_call>`, is returned as content 💬1
- [#20626](https://github.com/ollama/ollama/issues/20626) stb_image fails on certain progressive JPEGs from Android phones, causing HTTP 400 Failed to load image or audio file
- [#20634](https://github.com/ollama/ollama/issues/20634) Help me `bug`
- [#20637](https://github.com/ollama/ollama/issues/20637) NVFP4/FP8 GGUFs without per-tensor .scale tensors no longer load: "requires a weight scale ... re-convert the model"
- [#20636](https://github.com/ollama/ollama/issues/20636) fs/gguf: GGUFs with GGML_TYPE_F8_E4M3 (type 43) are rejected — "unsupported tensor ... size overflows"
- [#20632](https://github.com/ollama/ollama/issues/20632) Request handler hangs forever (fd leaks in CLOSED) when the client gives up while the request is queued behind another model's load
- [#20624](https://github.com/ollama/ollama/issues/20624) CPU: Generic Haswell backend uses slow PDEP for IQ1 on AMD Zen 2
- [#20619](https://github.com/ollama/ollama/issues/20619) 0.40.23: qwen3:32b fails to load on GTX 1060 (Pascal, sm_61) with "CUDA error: too many resources requested for launch"; 0.40.22 works
- [#20617](https://github.com/ollama/ollama/issues/20617) Support more types for d1-2B and d1-Omni-2B `feature request`
- [#20605](https://github.com/ollama/ollama/issues/20605) MLX: Unevaluated cache state causes Metal resource exhaustion during long DeepSeek V4.1 generation `bug`

#### 🔒 Closed Issues
- [#20363](https://github.com/ollama/ollama/issues/20363) Claude Desktop Utiliser les modèles Ollama dans Claude sur macOS. Ollama . Prise en charge de Windows bientôt disponible
- [#20609](https://github.com/ollama/ollama/issues/20609) HIGH CVE reported in golang toolchain
- [#20601](https://github.com/ollama/ollama/issues/20601) 0.40.22 / llama.cpp b13085: llama-server GPF in std::regex during --fit (intermittent, Qwen4-35B-A3B and qwen3-coder) + NULL deref in libcuda with ≥2 Qwen4 layers on GPU
- [#20626](https://github.com/ollama/ollama/issues/20626) stb_image fails on certain progressive JPEGs from Android phones, causing HTTP 400 Failed to load image or audio file
- [#20634](https://github.com/ollama/ollama/issues/20634) Help me
- [#20605](https://github.com/ollama/ollama/issues/20605) MLX: Unevaluated cache state causes Metal resource exhaustion during long DeepSeek V4.1 generation

### LiteLLM (`BerriAI/litellm`)

**Stars:** 65,238 · **Open issues:** 6,363 · **Last push:** <1h ago

On December 18, 2026, LiteLLM released two new versions: v1.113.6 and v1.112.8, with v1.113.6 introducing 23 pull requests that included significant fixes and changes. Notable updates in v1.113.6 included fixes for proxy request checks and enhancements to the user interface with a custom pricing toggle. Additionally, essential merged pull requests brought improvements like a split in the daily alert summary, better logging of billed prices in model info routes, and a resolution for stream timeout issues related to model naming. However, the day was marked by the emergence of several critical new bugs, including an infinite refresh loop when an OAuth2 credential is missing (#59504) and issues with deployment traffic management (#59577).

#### 🚀 New Releases
- [v1.113.6](https://github.com/BerriAI/litellm/releases/tag/v1.113.6) v1.113.6
- [v1.112.8](https://github.com/BerriAI/litellm/releases/tag/v1.112.8) v1.112.8

#### ✅ Merged PRs
- [#59550](https://github.com/BerriAI/litellm/pull/59550) security(proxy): align request checks, guardrail billing, spend logs and MCP sign-in (stable/1.112.x)
- [#59580](https://github.com/BerriAI/litellm/pull/59580) test: bring the #59550 unit test updates to stable/1.113.x
- [#59324](https://github.com/BerriAI/litellm/pull/59324) feat(ui): custom pricing toggle and runtime pricing view on model edit
- [#59554](https://github.com/BerriAI/litellm/pull/59554) feat(alerts): split the daily alert summary into All, Service, and Spend alerts
- [#59573](https://github.com/BerriAI/litellm/pull/59573) chore: bump versions on stable/1.114.x
- [#59572](https://github.com/BerriAI/litellm/pull/59572) chore: bump versions on stable/1.113.x
- [#59570](https://github.com/BerriAI/litellm/pull/59570) test(guardrails): build the transcription response case from TranscriptionResponse
- [#59548](https://github.com/BerriAI/litellm/pull/59548) security(proxy): align request checks, guardrail billing, spend logs and MCP sign-in (stable/1.114.x)
- [#59549](https://github.com/BerriAI/litellm/pull/59549) security(proxy): align request checks, guardrail billing, spend logs and MCP sign-in (stable/1.113.x)
- [#59566](https://github.com/BerriAI/litellm/pull/59566) security(proxy): complete request parsing, spend logging and MCP sign-in updates for 1.108
- [#59506](https://github.com/BerriAI/litellm/pull/59506) fix(proxy): show billed prices and their source on the model info routes
- [#56691](https://github.com/BerriAI/litellm/pull/56691) build(makefile): add run-proxy target for local development
- [#59002](https://github.com/BerriAI/litellm/pull/59002) fix(guardrails): apply streaming settings configured on a Zscaler AI Guard guardrail
- [#58534](https://github.com/BerriAI/litellm/pull/58534) fix(guardrails): omit tool definitions from Cisco AI Defense chat inspection
- [#59562](https://github.com/BerriAI/litellm/pull/59562) chore: bump versions on lts/1.108.x
- [#59551](https://github.com/BerriAI/litellm/pull/59551) security(proxy): align request checks, guardrail billing, spend logs and MCP sign-in (lts/1.108.x)
- [#59525](https://github.com/BerriAI/litellm/pull/59525) fix(streaming): name the model and the allowed silence when a stream times out
- [#59539](https://github.com/BerriAI/litellm/pull/59539) test(cost): expect the provider-reported total on custom priced deployments
- [#59537](https://github.com/BerriAI/litellm/pull/59537) fix(proxy): keep a price sent in model_info on the model management API so mixed prices bill per field
- [#59503](https://github.com/BerriAI/litellm/pull/59503) fix(cost): bill a custom-priced deployment's unset token rates at the cost map rate
- [#58875](https://github.com/BerriAI/litellm/pull/58875) fix(azure_ai): send max_tokens and no stream_options to Foundry Mistral models
- [#59528](https://github.com/BerriAI/litellm/pull/59528) fix(cost): bill the provider's usage block total over a base_model
- [#49776](https://github.com/BerriAI/litellm/pull/49776) feat(headroom): add an opt-in gateway turn that keeps the prompt cache warm
- [#59250](https://github.com/BerriAI/litellm/pull/59250) test(e2e): add a GitHub Copilot CLI harness and share the Codex compat plumbing
- [#58942](https://github.com/BerriAI/litellm/pull/58942) refactor(main): pick the completion() provider handler from an ordered route table
- [#59240](https://github.com/BerriAI/litellm/pull/59240) test(e2e): add the Antigravity CLI harness
- [#59450](https://github.com/BerriAI/litellm/pull/59450) fix(router): reject negative and non-finite deployment weight, rpm, and tpm in simple-shuffle
- [#59248](https://github.com/BerriAI/litellm/pull/59248) fix(text_completion): accept token-ID prompts for hosted_vllm and other OpenAI-compatible text completion providers
- [#59536](https://github.com/BerriAI/litellm/pull/59536) docs(cost): name provider specific cost map flags with the provider prefix
- [#57416](https://github.com/BerriAI/litellm/pull/57416) feat(prometheus): push operational proxy metrics over OTLP with delta temporality
- [#58449](https://github.com/BerriAI/litellm/pull/58449) feat(skills): refresh token-protected Skills Hub sources on the schedule with one token per Git host
- [#59383](https://github.com/BerriAI/litellm/pull/59383) fix(github_copilot): keep the per-user session token over caller Authorization on Responses routes
- [#59378](https://github.com/BerriAI/litellm/pull/59378) fix(github-copilot): flatten text-only tool messages
- [#59524](https://github.com/BerriAI/litellm/pull/59524) fix(router): stop billing a price that was removed from a deployment until the proxy restarts
- [#59380](https://github.com/BerriAI/litellm/pull/59380) fix(github_copilot): keep Copilot headers when client headers are forwarded
- [#59318](https://github.com/BerriAI/litellm/pull/59318) fix(bedrock): forward request metadata on embeddings
- [#59302](https://github.com/BerriAI/litellm/pull/59302) fix(openai): return a clear 401 when the api_key has a non-ASCII character
- [#59527](https://github.com/BerriAI/litellm/pull/59527) feat(cost map): add Mistral 5 Flash and Nano preview rows
- [#59347](https://github.com/BerriAI/litellm/pull/59347) fix(fireworks): backport the FireRouter response headers on /v1/messages, generateContent, and Interactions to stable/1.114.x (#59339)
- [#59346](https://github.com/BerriAI/litellm/pull/59346) fix(fireworks): backport the FireRouter response headers on /v1/messages, generateContent, and Interactions to stable/1.113.x (#59339)
- [#59345](https://github.com/BerriAI/litellm/pull/59345) fix(fireworks): backport the FireRouter response headers on /v1/messages, generateContent, and Interactions to stable/1.112.x (#59339)
- [#59505](https://github.com/BerriAI/litellm/pull/59505) fix(ui): regenerate dashboard types for POST /model/update
- [#59379](https://github.com/BerriAI/litellm/pull/59379) fix(utils): stop metadata and cost helpers from starting the Copilot and ChatGPT device login
- [#59375](https://github.com/BerriAI/litellm/pull/59375) fix(github_copilot): name the GHE.com login URL variables in the token file mount error
- [#59522](https://github.com/BerriAI/litellm/pull/59522) feat(model-catalog): read the gemini_ behavior flags so rows that set them pass the cost map guard
- [#59473](https://github.com/BerriAI/litellm/pull/59473) fix(proxy): return the requested model name after an order fallback
- [#59502](https://github.com/BerriAI/litellm/pull/59502) feat(cost-map): add meta/muse-realtime-voice-1.0
- [#58763](https://github.com/BerriAI/litellm/pull/58763) ci(lint): flag real emails, phone numbers, and keys added to API examples
- [#59472](https://github.com/BerriAI/litellm/pull/59472) refactor(proxy)!: run POST /model/update through the PATCH /model/{id}/update handler
- [#59215](https://github.com/BerriAI/litellm/pull/59215) feat(sdk): accept best_effort as an alias for drop_params in the SDK and proxy
- [#59464](https://github.com/BerriAI/litellm/pull/59464) fix(gemini): name-free capability checks, max reasoning effort, video processing mode, and streamed tool context replay
- [#59430](https://github.com/BerriAI/litellm/pull/59430) test(e2e): document why Bedrock Mantle stays on Astra 6.2 in Claude Code
- [#59469](https://github.com/BerriAI/litellm/pull/59469) test(integration): cover per token billing on PTU deployments
- [#59488](https://github.com/BerriAI/litellm/pull/59488) chore: bump versions on main
- [#59333](https://github.com/BerriAI/litellm/pull/59333) fix(proxy): apply prices sent in model_info on the model management API
- [#59376](https://github.com/BerriAI/litellm/pull/59376) fix(a2a): backport proxy startup without a2a-sdk to stable/1.114.x (#57905)
- [#59453](https://github.com/BerriAI/litellm/pull/59453) fix(gemini): return segments when segment timestamps are requested on transcriptions
- [#59454](https://github.com/BerriAI/litellm/pull/59454) fix(databricks): return the images Gemini image models generate on chat completions
- [#59327](https://github.com/BerriAI/litellm/pull/59327) fix(proxy): omit the x-litellm-model-name header when the model name is too long to send
- [#59444](https://github.com/BerriAI/litellm/pull/59444) fix(responses): route proxy file ids in video and image content parts
- [#59355](https://github.com/BerriAI/litellm/pull/59355) fix(cost): skip per token cost on PTU deployments instead of zeroing each price
- [#59441](https://github.com/BerriAI/litellm/pull/59441) fix(caching): keep other entries when rewriting a key in a full InMemoryCache
- [#59456](https://github.com/BerriAI/litellm/pull/59456) fix(cost-map): rolling model metadata and deprecation audit (2026-12-17, chatgpt/gpt-5.5 successor)
- [#59439](https://github.com/BerriAI/litellm/pull/59439) fix(proxy): match user_alias in /user/list search
- [#58106](https://github.com/BerriAI/litellm/pull/58106) fix(vertex_ai)!: return one embedding per input for gemini embedContent models
- [#59332](https://github.com/BerriAI/litellm/pull/59332) feat(cost)!: bill the provider's returned total over a deployment's custom price by default
- [#59329](https://github.com/BerriAI/litellm/pull/59329) revert: send provider response headers on bridged /v1/messages, generateContent, and Interactions (#59279)
- [#59275](https://github.com/BerriAI/litellm/pull/59275) fix(proxy): list the models of a tag held in a DB access group
- [#59351](https://github.com/BerriAI/litellm/pull/59351) feat(cost-map): add Fireworks MiniMax M4 serverless row
- [#59350](https://github.com/BerriAI/litellm/pull/59350) fix(cost-map): lower Baseten DeepSeek V4.1 Flash 1214 prices to match the Models API
- [#59349](https://github.com/BerriAI/litellm/pull/59349) refactor(cost): rename custom_pricing_overrides_provider_cost to custom_pricing_overrides_provider_returned_cost
- [#59340](https://github.com/BerriAI/litellm/pull/59340) fix(prometheus): say litellm_overhead_latency_metric is in seconds in its help text
- [#59339](https://github.com/BerriAI/litellm/pull/59339) fix(fireworks): return the FireRouter response headers on /v1/messages, generateContent, and Interactions
- [#59328](https://github.com/BerriAI/litellm/pull/59328) feat(ui): show Moyai logo in usage top agents
- [#59321](https://github.com/BerriAI/litellm/pull/59321) fix(router): keep a key's own access group when its team has other groups
- [#59312](https://github.com/BerriAI/litellm/pull/59312) fix(responses): carry encrypted_content on the streamed reasoning output_item.done
- [#59309](https://github.com/BerriAI/litellm/pull/59309) fix(access-groups): drop deleted agents and MCP servers from access groups
- [#59305](https://github.com/BerriAI/litellm/pull/59305) fix(proxy): save Admin UI settings without STORE_MODEL_IN_DB
- [#59304](https://github.com/BerriAI/litellm/pull/59304) fix(google_genai): retry a streamGenerateContent stream dropped before its first event
- [#59282](https://github.com/BerriAI/litellm/pull/59282) fix(cost-map): set Bedrock Kimi K3 max output tokens to 128000
- [#59438](https://github.com/BerriAI/litellm/pull/59438) fix(router): record the provider error type in previous_models after a stream fallback
- [#59124](https://github.com/BerriAI/litellm/pull/59124) fix(logging): preserve provider_specific_fields in error_information, spend logs, OTel spans, and Logs UI
- [#59402](https://github.com/BerriAI/litellm/pull/59402) fix(proxy): read x-litellm-spend-logs-metadata header on pass-through routes
- [#59413](https://github.com/BerriAI/litellm/pull/59413) fix(cost-map): rolling model metadata and deprecation audit (2026-12-17)
- [#59352](https://github.com/BerriAI/litellm/pull/59352) chore(cost-map): update fal_ai Happy Wan Prime 4K, H3 Max Turbo, and Muse Video 2 prices, add fireworks_ai 1214 Flex router
- [#59423](https://github.com/BerriAI/litellm/pull/59423) fix(shadow-eval): stop copying uploaded images into the guardrail request snapshot

#### 🐛 New Issues
- [#59504](https://github.com/BerriAI/litellm/issues/59504) [Bug]: MCP gateway DCR refresh_token grant returns 200 when a user's upstream OAuth2 credential is missing or revoked, causing an infinite 401 refresh loop `bug` `priority:p2` `domain:mcp-gateway` 💬1
- [#59577](https://github.com/BerriAI/litellm/issues/59577) [Bug]: /vllm pass-through never cools down a deployment, so a rate limited one keeps taking traffic
- [#59561](https://github.com/BerriAI/litellm/issues/59561) [Bug]: MCPJWTSigner signs tools/list for MCP servers even with default_on: false and no key/team attachment `bug`
- [#59558](https://github.com/BerriAI/litellm/issues/59558) [Bug]: generateContent tool allowlist ignores snake_case function_declarations `llm translation`
- [#59425](https://github.com/BerriAI/litellm/issues/59425) باکتری ایمریا `bug` `llm translation` `domain:unknown` `priority:p3`

#### 🔒 Closed Issues
- [#39057](https://github.com/BerriAI/litellm/issues/39057) Design intent: on cache hits, spend is zeroed but token columns replay the original usage — which basis should token reports aggregate?
- [#58751](https://github.com/BerriAI/litellm/issues/58751) [Bug]: litellm.Timeout APITimeoutError
- [#43165](https://github.com/BerriAI/litellm/issues/43165) [Bug]: Router fallback returns null response body after successful fallback on primary timeout (non-streaming)
- [#31555](https://github.com/BerriAI/litellm/issues/31555) [Feature]: Optional Markov-Based Routing Strategy for Adaptive Token Cost Arbitrage
- [#28164](https://github.com/BerriAI/litellm/issues/28164) [Bug]: Cannot modify the model alias of Virtual Key.
- [#36926](https://github.com/BerriAI/litellm/issues/36926) [Bug]: False BudgetExceededError under sustained load — 'Current cost' = max_budget + recent spend, no Redis, self-heals in ~2 min
- [#36358](https://github.com/BerriAI/litellm/issues/36358) MCP gateway-DCR bridge (oauth_delegate + dcr_bridge): unsealed upstream credential discarded on tool calls, upstream never receives Authorization
- [#41792](https://github.com/BerriAI/litellm/issues/41792) [Bug]: Bedrock rejects encrypted reasoning after intentional model switches
- [#49675](https://github.com/BerriAI/litellm/issues/49675) [Bug]: v3 rate limiter: TPM counter outlives its window under upstream 429s (key/team rejected below tpm_limit)
- [#29854](https://github.com/BerriAI/litellm/issues/29854) [Bug]: type=namespace tools from Responses API silently stripped when converting to Gemini format — only name preserved, description and parameters lost
- [#30139](https://github.com/BerriAI/litellm/issues/30139) [Bug]: LiteLLM Bedrock passthrough fails with Claude Code after several requests: missing model attribute on httpx.Response and h11 Content-Length error
- [#46470](https://github.com/BerriAI/litellm/issues/46470) [Bug]: gemini-4-argon has supports_prompt_caching: true in model map and ContextCachingEndpoints ignores supports_prompt_caching: false
- [#49567](https://github.com/BerriAI/litellm/issues/49567) [Bug]: Gemini image requests return 200 OK but write no SpendLogs row (silent skip; state-dependent)
- [#32142](https://github.com/BerriAI/litellm/issues/32142) Native MCP /mcp endpoint misinterprets SERVER_ROOT_PATH prefix as a scoped server name, returns 0 tools
- [#26322](https://github.com/BerriAI/litellm/issues/26322) [Bug]: azure_ai/mistral-large-3 does not support max_completion_tokens
- [#34805](https://github.com/BerriAI/litellm/issues/34805) [Bug]: in-memory spend buffers are dropped on proxy shutdown
- [#45406](https://github.com/BerriAI/litellm/issues/45406) [Bug]: Proxy emits non-Responses error frame {"error": {...}} on streaming /v1/responses failures
- [#31441](https://github.com/BerriAI/litellm/issues/31441) [Bug]: `end_user` in SpendLogs is pinned to the first request's `user` for all subsequent requests on a shared virtual key (regression in v1.87.0)
- [#29966](https://github.com/BerriAI/litellm/issues/29966) [Bug]: Componentized Helm chart images (gateway/backend/ui/migrations, etc) not on GHCR for release tags
- [#40095](https://github.com/BerriAI/litellm/issues/40095) [Bug]: Concurrent first requests for an unknown end user bypass the default budget
- [#41963](https://github.com/BerriAI/litellm/issues/41963) [Bug]: /v1/responses does not normalize a string `input` before provider dispatch
- [#26774](https://github.com/BerriAI/litellm/issues/26774) [Bug]: Unable to update budget on a virtual-key
- [#45645](https://github.com/BerriAI/litellm/issues/45645) [Bug]: Responses API mid-stream 429 can be recorded against the fallback deployment and cool it down
- [#44503](https://github.com/BerriAI/litellm/issues/44503) [Bug]: `no-log: true` skips the proxy's own spend tracking (_ProxyDBLogger) on successful requests
- [#34534](https://github.com/BerriAI/litellm/issues/34534) [Bug]: Every MCP tool call permanently leaks a max_parallel_requests slot — key wedges after N calls until proxy restart
- [#46557](https://github.com/BerriAI/litellm/issues/46557) [Bug]: Mid-stream failure on a responses-mode deployment via chat completions fires failure callbacks twice (duplicate misattributed to fallback on proxy)
- [#59217](https://github.com/BerriAI/litellm/issues/59217) [Feature]: Release support for vertex_ai/gemini-decision-2 on /v1/decisions and /v1/systemone (follow-up to #58967)
- [#49449](https://github.com/BerriAI/litellm/issues/49449) [Bug]: Anthropic streaming guardrails parse transport chunks as complete SSE frames — warning spam and silently unscanned output text
- [#49313](https://github.com/BerriAI/litellm/issues/49313) [Bug]: Exact-match cache is shared across virtual keys and teams
- [#6461](https://github.com/BerriAI/litellm/issues/6461) [Feature]: LDAP Group to Team Sync
- [#29895](https://github.com/BerriAI/litellm/issues/29895) [FEAT] Post-call receipt middleware for tamper-evident audit trails — EU AI Act Article 12
- [#39088](https://github.com/BerriAI/litellm/issues/39088) [Bug]: Vercel AI Gateway streaming drops prompt_tokens_details — cached tokens billed at full input price
- [#31837](https://github.com/BerriAI/litellm/issues/31837) [Bug]: OpenAI Responses served service_tier=default is billed as priority when requested priority
- [#33572](https://github.com/BerriAI/litellm/issues/33572) [Bug]: StandardLoggingPayload.model records the backend deployment model on success but the model-group alias on failure
- [#35657](https://github.com/BerriAI/litellm/issues/35657) [Bug]: User-level virtual keys fail to load usage & key lists after exceeding budget (Admin keys work as expected)
- [#31586](https://github.com/BerriAI/litellm/issues/31586) [Bug]: http -> https issue
- [#41976](https://github.com/BerriAI/litellm/issues/41976) Sync `responses` call_type logs response_cost=0 in StandardLoggingPayload while SpendLogs has the real cost (regression in v1.101.0-rc.1)
- [#45506](https://github.com/BerriAI/litellm/issues/45506) OpenRouter wildcard discovery loses vendor namespaces and endpoint model listing uses wrong path
- [#34295](https://github.com/BerriAI/litellm/issues/34295) UI: multi-window budgets (budget_limits) only settable on keys, not users/teams
- [#46477](https://github.com/BerriAI/litellm/issues/46477) [Bug] Auth-guard login redirect drops SERVER_ROOT_PATH prefix (single-segment) → /ui/login 404s behind a reverse proxy
- [#44919](https://github.com/BerriAI/litellm/issues/44919) [Bug]: Concurrent budget checks deliver duplicate webhook alerts for the same entity and budget event
- [#42721](https://github.com/BerriAI/litellm/issues/42721) [Feat]: Integrate Anthropic Claude Opus 5.5
- [#40297](https://github.com/BerriAI/litellm/issues/40297) [Feature]: Add "x-session-id" to list of valid session identifiers
- [#47295](https://github.com/BerriAI/litellm/issues/47295) [Bug]: Prometheus budget remaining hours gauges are off by the host's UTC offset when the proxy's TZ is not UTC
- [#45702](https://github.com/BerriAI/litellm/issues/45702) [Bug]: /v1/messages does not accumulate deployment-level tpm for native anthropic/... deployments
- [#37577](https://github.com/BerriAI/litellm/issues/37577) is the websearch tool interception intended to work this way?
- [#36361](https://github.com/BerriAI/litellm/issues/36361) [Bug]: Langfuse OTEL drops output for streaming Responses API completions
- [#39385](https://github.com/BerriAI/litellm/issues/39385) [Bug]: per-callback turn_off_message_logging is ignored when a request fails, so opted-out logging destinations receive full prompts
- [#39309](https://github.com/BerriAI/litellm/issues/39309) [Bug]: Requests rejected by max_parallel_requests still consume RPM quota
- [#41043](https://github.com/BerriAI/litellm/issues/41043) [Bug]: bedrock/converse hoists mid-conversation role:"system" messages and collapses implicit prompt caching (#32730 fix only covers Invoke); bedrock/invoke is broken for the OpenAI models
- [#41003](https://github.com/BerriAI/litellm/issues/41003) [Bug]: cache_params.supported_call_types does not disable caching for /v1/embeddings
- [#42170](https://github.com/BerriAI/litellm/issues/42170) forward_client_headers_to_llm_api has no effect on /v1/messages (Claude Code Max subscription passthrough)
- [#41810](https://github.com/BerriAI/litellm/issues/41810) [Bug]: Virtual-key model allowlist bypass on /v1/chat/completions via the `?model=` query string
- [#41552](https://github.com/BerriAI/litellm/issues/41552) regression: test_chat_completions_stream_exports_complete_trace red at 319f427c
- [#41038](https://github.com/BerriAI/litellm/issues/41038) Custom loggers with message_logging off still receive assistant audio transcript and payload
- [#43285](https://github.com/BerriAI/litellm/issues/43285) [Bug]: llm_requests_hanging false positives under sustained load — completion-marker TTL (threshold+100) shorter than tracker TTL (1.5×threshold+60) with 20-oldest scan
- [#47927](https://github.com/BerriAI/litellm/issues/47927) [Bug]: Responses WebSocket bypasses request-selected pre-call guardrails
- [#47842](https://github.com/BerriAI/litellm/issues/47842) [Bug]: v1.107.0 tag declares version 1.108.0 in pyproject.toml
- [#48090](https://github.com/BerriAI/litellm/issues/48090) [Bug]: MCP OAuth login loses return_to continuation and leaves native client callback waiting
- [#34335](https://github.com/BerriAI/litellm/issues/34335) Add "AugureAI.ca" in "model_prices_and_context_window.json"
- [#33917](https://github.com/BerriAI/litellm/issues/33917) Add "Claude — Gemma 4-e4b" in "model_prices_and_context_window.json"
- [#33916](https://github.com/BerriAI/litellm/issues/33916) Add "Claude — Gemma 4-e4n" in "model_prices_and_context_window.json"
- [#39377](https://github.com/BerriAI/litellm/issues/39377) Request for maintainer review: pinned LiteLLM 1.99.0 conformance measurements
- [#39455](https://github.com/BerriAI/litellm/issues/39455) router retries: how should consumers derive logical operations from inflated log counts?
- [#45825](https://github.com/BerriAI/litellm/issues/45825) [Bug]: Getting 500 error
- [#40761](https://github.com/BerriAI/litellm/issues/40761) [Bug]: Config-file models are evicted and never restored when litellm_params changes (store_model_in_db)
- [#44517](https://github.com/BerriAI/litellm/issues/44517) [Bug]: UI breaks after any proxy restart when SERVER_ROOT_PATH ends in /litellm (/foo/foo/litellm/.well-known/litellm-ui-config 404)
- [#44180](https://github.com/BerriAI/litellm/issues/44180) Azure route: cached client ignores max_retries, so num_retries re-attempts keep the SDK's retries (16 requests instead of 7)
- [#41097](https://github.com/BerriAI/litellm/issues/41097) Aporia guardrail: modify and rephrase verdicts forward the original content
- [#50270](https://github.com/BerriAI/litellm/issues/50270) [Feature]: Headroom guardrail should use Headroom session mode so Claude Code traffic is compressible without busting prompt cache
- [#32221](https://github.com/BerriAI/litellm/issues/32221) [Bug]: Proxy returns HTTP 200 with body "null" when upstream 422s twice with drop_params=True (implicit return None in openai handler retry loop)
- [#41712](https://github.com/BerriAI/litellm/issues/41712) [Bug]: Admin UI has no Jev classifier option and labels Jev auto routers as Heuristic
- [#41899](https://github.com/BerriAI/litellm/issues/41899) [Bug]: ui/nginx.conf never serves App Router RSC payloads under /ui, so dashboard soft navigation always falls back to a full page load
- [#41549](https://github.com/BerriAI/litellm/issues/41549) regression: test_failing_requests_do_not_grow_rss_or_stored_request red at 319f427c
- [#40119](https://github.com/BerriAI/litellm/issues/40119) [Bug]: LiteLLM_SpendLogs partitioned table breaks on every Prisma migration that touches PK — schema.prisma and partition_spend_logs.sql are incompatible
- [#56690](https://github.com/BerriAI/litellm/issues/56690) [Feature]: Add make run-proxy command for starting the local proxy
- [#44799](https://github.com/BerriAI/litellm/issues/44799) helm: migrations job pod gets picked up by the PDB, PDB goes into SyncFailed
- [#46920](https://github.com/BerriAI/litellm/issues/46920) [Bug]: Guardrails rewrite the Anthropic `advisor_20260301` tool into an empty custom tool on `/v1/messages`, so Claude Code's `/advisor` fails with "No such tool available: advisor"
- [#56036](https://github.com/BerriAI/litellm/issues/56036) Team budgets can't be capped by working hours, so local models get overloaded
- [#46517](https://github.com/BerriAI/litellm/issues/46517) [Feature]: Call gc.freeze() after proxy startup to shorten stop-the-world GC pauses
- [#49875](https://github.com/BerriAI/litellm/issues/49875) [Bug]: Groq reasoning_effort causes 400 Bad Request on reasoning models
- [#43660](https://github.com/BerriAI/litellm/issues/43660) Add "deepseek-v3" in "model_prices_and_context_window.json"
- [#37191](https://github.com/BerriAI/litellm/issues/37191) Add "Sonnet-5" in "model_prices_and_context_window.json"
- [#58205](https://github.com/BerriAI/litellm/issues/58205) [Bug]: EOL Python 3.9/3.10 floors, yanked chacha20 crate, EOL Go/Rust toolchain pins (found with eolaudit)
- [#50405](https://github.com/BerriAI/litellm/issues/50405) [Suggestion]: An HN badge might help on the Readme
- [#46952](https://github.com/BerriAI/litellm/issues/46952) [Feature]: Outbound Web Bot Auth signing hook
- [#39462](https://github.com/BerriAI/litellm/issues/39462) mid-stream fallback asymmetry: chat completions may lose partial usage, Responses API preserves it
- [#40544](https://github.com/BerriAI/litellm/issues/40544) [Feature]: Optional Little Canary pre-call prompt-injection guardrail for chat text
- [#44298](https://github.com/BerriAI/litellm/issues/44298) [Bug]: Sonnet 5.5 thinking.disabled silently drops to full adaptive thinking instead of between_tools
- [#44598](https://github.com/BerriAI/litellm/issues/44598) [Bug]: Claude structured outputs are dropped after output_config.format is rejected
- [#44539](https://github.com/BerriAI/litellm/issues/44539) [Bug]: Gemini chat completions drop `audioTranscription` parts (gemini-3.5-transcribe returns content=None)
- [#38065](https://github.com/BerriAI/litellm/issues/38065) [Bug]: /v1/responses stream=true loses usage for vercel_ai_gateway models (all-zero with structured input parts)
- [#37637](https://github.com/BerriAI/litellm/issues/37637) [Bug]: Serving a request permanently clears that model's pricing from /v2/model/info (Model Management Costs column goes blank)
- [#41714](https://github.com/BerriAI/litellm/issues/41714) [Bug]: POST /model/new with a typesafe/* model saves the row then answers 500 because typesafe is not a routable provider
- [#40153](https://github.com/BerriAI/litellm/issues/40153) [Bug]: Per-model drop_params leaks into /v1/images/edits multipart request
- [#59425](https://github.com/BerriAI/litellm/issues/59425) باکتری ایمریا
- [#46401](https://github.com/BerriAI/litellm/issues/46401) [Bug]: It frequently runs out of memory—how could I possibly charge for this?
- [#43589](https://github.com/BerriAI/litellm/issues/43589) Add "openjev" in "model_prices_and_context_window.json"
- [#56474](https://github.com/BerriAI/litellm/issues/56474) Feature request: Add a deterministic gateway retry and fallback observability recipe
- [#55205](https://github.com/BerriAI/litellm/issues/55205) [Feature]: Add jamjet-guardrails as a built-in guardrail (in-process, no API key)
- [#38365](https://github.com/BerriAI/litellm/issues/38365) Title: Bounding spend on destinations with no provider account
- [#44934](https://github.com/BerriAI/litellm/issues/44934) [Feature]: provider-neutral external source-rights evidence guardrail for MCP tool calls
- [#45872](https://github.com/BerriAI/litellm/issues/45872) Opt-in request security middleware for the proxy (IP blocklists, general rate limiting, payload screening)
- [#43508](https://github.com/BerriAI/litellm/issues/43508) Optional AgentCert / agent-trust verification via a custom auth hook — interested?
- [#43431](https://github.com/BerriAI/litellm/issues/43431) Document ScreenContextAgent as an optional context tool
- [#50614](https://github.com/BerriAI/litellm/issues/50614) Guardrail contribution offer: deterministic physics/bounds checks (no-LLM, recomputable)
- [#50621](https://github.com/BerriAI/litellm/issues/50621) Open-source MCP runtime behavior security tools available
- [#53301](https://github.com/BerriAI/litellm/issues/53301) Docs idea: Screwtape agent_fleet_compliance before paid tool/proxy spend
- [#53300](https://github.com/BerriAI/litellm/issues/53300) Budget/spend clearance for LiteLLM proxy fleets (Screwtape.ai)

### Unsloth (`unslothai/unsloth`)

**Stars:** 84,504 · **Open issues:** 909 · **Last push:** <1h ago

On December 18, 2026, Unsloth released version v0.1.936-beta, introducing the ability to connect 26 apps like GitHub, Notion, and Google Workspace, along with festive Christmas and Winter themes. Users can now @mention skills directly in chat and enjoy a performance boost of 30% for Qwen4. Significant merged features include optimizations for loading models and improving GPU performance, notably the drop of the 24 GB Qwen4 layer-major reserve, allowing for more efficient resource use. New concerns include a bug regarding voice cloning (#24149) and an issue where enabling image generation disrupts other tool functionalities (#24083).

#### 🚀 New Releases
- [v0.1.936-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta) Connect Apps + Christmas Themes 🎄

#### ✅ Merged PRs
- [#24293](https://github.com/unslothai/unsloth/pull/24293) Studio: drop the 24 GB Qwen4 layer-major reserve when libllama sizes it
- [#24281](https://github.com/unslothai/unsloth/pull/24281) Studio: read the hosted INT8-ConvRot DiT for Qwen-Image-2.1-Turbo on Turing
- [#24265](https://github.com/unslothai/unsloth/pull/24265) Studio: load kohya-layout (lora_unet_) LTX-2 / LTX-2.5 video LoRAs
- [#24264](https://github.com/unslothai/unsloth/pull/24264) Studio images: Stop cancels requests waiting for a two-card replica
- [#24285](https://github.com/unslothai/unsloth/pull/24285) Tests: parallel_env layout tests do not depend on the NCCL backend
- [#24267](https://github.com/unslothai/unsloth/pull/24267) Inkling 2 flex: split the attention backward on full-attention layers (up to 22% faster, 4.9 GiB less at 32K)
- [#24280](https://github.com/unslothai/unsloth/pull/24280) Tests: keep test_gc_skip_auto from loading a second unsloth_zoo.gradient_checkpointing
- [#24275](https://github.com/unslothai/unsloth/pull/24275) Studio: keep 2-3 MTP serving slots for Qwen3.8 when they cost under 5% of context
- [#24254](https://github.com/unslothai/unsloth/pull/24254) Studio images: stage a pinned build when refs/main still points at an older revision
- [#24259](https://github.com/unslothai/unsloth/pull/24259) Studio LTX-2.5: on ROCm, stage file-mapped weights through anonymous memory on short hosts
- [#24274](https://github.com/unslothai/unsloth/pull/24274) Studio tests: bound the gated grandchild's poll loop so a leaked one cannot run forever
- [#24277](https://github.com/unslothai/unsloth/pull/24277) Studio GRPO: keep the Alpaca instruction with its input in automatic prompts
- [#24278](https://github.com/unslothai/unsloth/pull/24278) Studio GRPO: read the mathematical minus sign in numeric rewards
- [#24255](https://github.com/unslothai/unsloth/pull/24255) Studio: keep valid M4A references within MiniMax-H3's 15 second audio limit on PyAV 15
- [#24261](https://github.com/unslothai/unsloth/pull/24261) Studio: size Auto context on shared-memory GPUs and Metal from what stays resident
- [#24257](https://github.com/unslothai/unsloth/pull/24257) Studio: use Super plus half the Performance cores for CPU experts on M5 Pro/Max
- [#24249](https://github.com/unslothai/unsloth/pull/24249) Studio: split FLUX.3 klein one-reference edits with an odd reference token count over two cards
- [#24239](https://github.com/unslothai/unsloth/pull/24239) Studio MPS: serialise the cast cache write's device reads with renders so Z-Image no longer aborts on Apple Silicon
- [#24252](https://github.com/unslothai/unsloth/pull/24252) Studio tests: count the GGUF overlap window from the first download, not from a cold load start
- [#24217](https://github.com/unslothai/unsloth/pull/24217) Studio: drop the sidebar fade :has() rules and halve the holiday per-frame restyles
- [#24258](https://github.com/unslothai/unsloth/pull/24258) Studio: price the Inkling compute buffer on Metal from the indexed-bias path
- [#24176](https://github.com/unslothai/unsloth/pull/24176) Studio i18n: translate the new assistant, holiday and connector strings so strict parity passes
- [#24256](https://github.com/unslothai/unsloth/pull/24256) Block CUDA graph buckets: no padding in auto mode where graphs can never turn on (ROCm, torch < 2.13)
- [#24240](https://github.com/unslothai/unsloth/pull/24240) Studio tests: follow a conditional split mode strip to the re-plan after its if
- [#24250](https://github.com/unslothai/unsloth/pull/24250) Studio: keep streaming strips incremental after <function placeholders and plural tool tags
- [#24226](https://github.com/unslothai/unsloth/pull/24226) Studio video Restyle: upright and flatten frame-folder images before the edge controls
- [#24244](https://github.com/unslothai/unsloth/pull/24244) Studio: prefetch the resident RDNA INT8 native build instead of dense shards
- [#24241](https://github.com/unslothai/unsloth/pull/24241) Studio images: let two-card image replicas serve models loaded with a LoRA
- [#24243](https://github.com/unslothai/unsloth/pull/24243) Studio: MiniMax-H3-Image on Linux ROCm uploads from read-only shared mappings
- [#24242](https://github.com/unslothai/unsloth/pull/24242) Tests: pass real layers to the Mistral decode graphs check; gate the onload and GGUF reload tests on a real device
- [#24248](https://github.com/unslothai/unsloth/pull/24248) Studio: keep streaming strips incremental after thinking tags, DeepSeek tokens and inactive NAME[ARGS] prose
- [#24228](https://github.com/unslothai/unsloth/pull/24228) Block compile: see through the transformers checkpointing wrapper for the ROCm stream gate; pin the MoE graph tests past the torch floor
- [#24235](https://github.com/unslothai/unsloth/pull/24235) Studio images: keep load-time LoRAs on MLX and native sd.cpp default renders
- [#24210](https://github.com/unslothai/unsloth/pull/24210) Studio images: prewarm the ConvRot probe kernels on unlisted cards during the early warm-up
- [#24236](https://github.com/unslothai/unsloth/pull/24236) Studio images: release the MLX Z-Image text encoder after encoding a prompt on Apple Silicon
- [#24201](https://github.com/unslothai/unsloth/pull/24201) Studio tests: follow the setActiveThreadId options argument and the Krackan Point Vulkan route
- [#24234](https://github.com/unslothai/unsloth/pull/24234) Block CUDA graphs: auto mode under native FSDP2 (1.4-1.7x on 2-4 GPUs; UNSLOTH_BLOCK_CUDAGRAPHS_FSDP2=0 opts out)
- [#23089](https://github.com/unslothai/unsloth/pull/23089) fix(studio): forward tensor_parallel when subtracting context in _gguf_resident_file_gb
- [#24224](https://github.com/unslothai/unsloth/pull/24224) Studio tests: run the fp8 cases of the Qwen-Image encoder snapshot test without diffusers
- [#24212](https://github.com/unslothai/unsloth/pull/24212) Studio: drop copied checkpoint pages during the background pin on RAM-short Linux hosts
- [#24231](https://github.com/unslothai/unsloth/pull/24231) Studio: reuse the running server after a tensor-parallel request is downgraded to layer split
- [#24225](https://github.com/unslothai/unsloth/pull/24225) Studio tests: check each recorded micro-batch site instead of a hard-coded count
- [#24218](https://github.com/unslothai/unsloth/pull/24218) Onload accelerate-offloaded layers for the fast decoder paths (cpu / disk device_map no longer crashes)
- [#24227](https://github.com/unslothai/unsloth/pull/24227) Studio: pick the mainline Inkling-2-Mini DSpark drafter first (UNSLOTH_INKLING_DSPARK_MAINLINE=0 restores _Old)
- [#24223](https://github.com/unslothai/unsloth/pull/24223) GGUF-base LoRA reload: rebuild add_new_tokens rows so reopened adapters give the trained logits
- [#24222](https://github.com/unslothai/unsloth/pull/24222) Block CUDA graphs: turn on under DDP by default (1.7x on 2 GPUs; FSDP2 still refused)
- [#24215](https://github.com/unslothai/unsloth/pull/24215) Tests: skip the LTX 2.5 upsampler tests without diffusers; read sources as UTF-8 in the mixed NVIDIA test
- [#24221](https://github.com/unslothai/unsloth/pull/24221) Studio: price the Qwen4 QSA pool scratch once per unified cache when libllama reserves it once
- [#24209](https://github.com/unslothai/unsloth/pull/24209) Studio images: download the hosted text encoder and VAE beside the hosted denoiser, outside the load lock and cancelable
- [#24204](https://github.com/unslothai/unsloth/pull/24204) Studio LTX-2.5: convert Start frames with an embedded color profile to sRGB
- [#23299](https://github.com/unslothai/unsloth/pull/23299) Studio: Keep supported chat attachments in mixed desktop drops
- [#24214](https://github.com/unslothai/unsloth/pull/24214) Studio: regression test for keep resident on an oversized Windows ARM64 Spark load
- [#24208](https://github.com/unslothai/unsloth/pull/24208) Studio: keep the host RAM headroom in the Apple Silicon oversized-lock check
- [#24200](https://github.com/unslothai/unsloth/pull/24200) Studio MiniMax-H3: store the video VAE decoder weights with the ROCm gfx1151 row pitch on Linux
- [#24206](https://github.com/unslothai/unsloth/pull/24206) Studio: raise the resident MoE micro-batch on a large AMD APU by default
- [#24205](https://github.com/unslothai/unsloth/pull/24205) Skip the merged LM head copy for trainable-tokens heads in the fast forward
- [#24202](https://github.com/unslothai/unsloth/pull/24202) Security lint: record the preference trainer TRL import in the risky loader baseline
- [#24195](https://github.com/unslothai/unsloth/pull/24195) Tests: lift the CPU CP refusal in the CP-GRPO gloo harness; read the krea2 quant scope from the AST
- [#24188](https://github.com/unslothai/unsloth/pull/24188) Block CUDA graphs for packed and padding-free rows; keep small NF4 expert stacks compiled under keep-base
- [#24203](https://github.com/unslothai/unsloth/pull/24203) ROCm: leave blocks that enter torch.cuda.stream out of block compile (Nemotron-H remote code)
- [#24192](https://github.com/unslothai/unsloth/pull/24192) Studio tests: pin the tensor plan ceiling test to the capped path; cover the kept context threshold
- [#24162](https://github.com/unslothai/unsloth/pull/24162) Studio: T4 / RTX 20 Z-Image-Turbo Auto reads the hosted int8 ConvRot file
- [#24180](https://github.com/unslothai/unsloth/pull/24180) CI: record the muon_apply loader and the stream named call switch; GKD test follows modules_to_save unwrap
- [#24196](https://github.com/unslothai/unsloth/pull/24196) load_in_8bit auto int8: size the 16-bit first load against the process memory fraction
- [#24199](https://github.com/unslothai/unsloth/pull/24199) Compressed-tensors decode: dequantize a module without a quantization_scheme ourselves
- [#24197](https://github.com/unslothai/unsloth/pull/24197) GRPO rollout parking: honour the process memory fraction when keeping int8 / fp8 codes on the GPU
- [#24198](https://github.com/unslothai/unsloth/pull/24198) CPU route: scope accelerate's autocast forward wrapper to train / evaluate / predict
- [#24193](https://github.com/unslothai/unsloth/pull/24193) Optimizer state offload: build bitsandbytes resume state one weight at a time
- [#24182](https://github.com/unslothai/unsloth/pull/24182) Studio LTX-2.5: keep the ROCm Gemma encoder and the latent upsampler on shared read-only mappings
- [#19342](https://github.com/unslothai/unsloth/pull/19342) ROCm bf16: judge the GPU in use, not every visible one
- [#24185](https://github.com/unslothai/unsloth/pull/24185) Keep-layers planner: budget offloaded checkpoint inputs as resident, so offload lowers peak VRAM
- [#24075](https://github.com/unslothai/unsloth/pull/24075) fix(studio): scan complete cached HF snapshots when offline (#24023)
- [#24154](https://github.com/unslothai/unsloth/pull/24154) Studio MiniMax-H3-Image: keep the text encoder's head in page cache on RAM-short Linux hosts
- [#24158](https://github.com/unslothai/unsloth/pull/24158) Studio: keep computer use working on Wayland after a python or terminal tool call
- [#24145](https://github.com/unslothai/unsloth/pull/24145) Studio: Cosmos3 Restyle and continuation keep every source frame and read the default video track
- [#24169](https://github.com/unslothai/unsloth/pull/24169) Studio tests: read the backend Qwen size gate from _default_thinking_for_identifier
- [#24120](https://github.com/unslothai/unsloth/pull/24120) Studio: Auto reads Z-Image's hosted int8 ConvRot DiT as W8A8 on gfx1151
- [#24191](https://github.com/unslothai/unsloth/pull/24191) Studio: fade the sidebar list without a solid band in the Gingerbread and Fireside themes
- [#24187](https://github.com/unslothai/unsloth/pull/24187) Muon fused apply tests: skip the NVIDIA-only kernel tests on ROCm
- [#24186](https://github.com/unslothai/unsloth/pull/24186) Studio: leave the drafter and projector to a fit-ladder llama.cpp
- [#24173](https://github.com/unslothai/unsloth/pull/24173) Block CUDA graphs: graph 16-bit MoE layers where every expert GEMM reads offsets on device
- [#24190](https://github.com/unslothai/unsloth/pull/24190) Studio: match the Google Workspace tile corners to the other app pages
- [#24144](https://github.com/unslothai/unsloth/pull/24144) Studio: reuse the cached Qwen-Image-2.1 encoder and VAE from an older snapshot after refs/main moves
- [#23694](https://github.com/unslothai/unsloth/pull/23694) [Bug] AMD: Unsloth Studio / Desktop installer still runs the venv's unsigned hipInfo.exe, so Smart App Control blocks every update
- [#24156](https://github.com/unslothai/unsloth/pull/24156) SyntheticDataKit: accept a bracketed IPv6 host
- [#24189](https://github.com/unslothai/unsloth/pull/24189) Studio: use Telegram's current logo with a white plane
- [#24146](https://github.com/unslothai/unsloth/pull/24146) Studio: keep image seeds replayable for X/Y grids and variation batches
- [#24184](https://github.com/unslothai/unsloth/pull/24184) Pipeline parallel: write the whole model's scheduler.pt, not stage 0's
- [#24168](https://github.com/unslothai/unsloth/pull/24168) GGUF packed: size an adapter's GGUF against its base for auto offload
- [#24167](https://github.com/unslothai/unsloth/pull/24167) Studio: DPO, ORPO and KTO preference training
- [#21050](https://github.com/unslothai/unsloth/pull/21050) Unsloth Studio: load and train Mamba-2 models on ROCm without the HIP SDK
- [#24166](https://github.com/unslothai/unsloth/pull/24166) Studio tests: cover the Assistants settings tab and stub the characters store in the token count harness
- [#24157](https://github.com/unslothai/unsloth/pull/24157) Studio tests: follow the deep research permission re-resolve into pillChange; scale Connections page text
- [#23918](https://github.com/unslothai/unsloth/pull/23918) Studio: keep an API connection's prompt cache warm between compactions
- [#24181](https://github.com/unslothai/unsloth/pull/24181) Studio: record a KV-write step-down's slot cut so an explicit request reloads
- [#23488](https://github.com/unslothai/unsloth/pull/23488) [Bug] AMD: import unsloth crashes on Windows when torch device 0 is a GPU the installed ROCm wheel has no kernels for
- [#24177](https://github.com/unslothai/unsloth/pull/24177) Hide the mislabelled eetq warning on bitsandbytes loads with no Linear to swap
- [#24165](https://github.com/unslothai/unsloth/pull/24165) torchao fast 8-bit GPU test: pin torchao's weight decay order in the reference
- [#24178](https://github.com/unslothai/unsloth/pull/24178) CPU route: take context parallel fields on DPO / GRPO configs, refuse CP on non-SFT trainers
- [#21366](https://github.com/unslothai/unsloth/pull/21366) Tensor parallel on XPU: Enable TP on XPU with process group and memory checks
- [#24159](https://github.com/unslothai/unsloth/pull/24159) Studio perf gate: measure the holiday palettes
- [#24150](https://github.com/unslothai/unsloth/pull/24150) Studio: run the vision projector on the CPU when a manual-mode --fit load spills
- [#24148](https://github.com/unslothai/unsloth/pull/24148) Tests: fake vLLM 0.12 only for the TRL versions that need the guided decoding patch
- [#24170](https://github.com/unslothai/unsloth/pull/24170) FSDP2 x TP: count _StridedShard splits when exporting uneven torchao moments
- [#24133](https://github.com/unslothai/unsloth/pull/24133) Studio video: reuse unchanged pinned GGUF and single-file checkpoints on no-symlink caches
- [#24155](https://github.com/unslothai/unsloth/pull/24155) Studio MiniMax-H3: decode BT.709 reference videos with the BT.709 matrix
- [#24143](https://github.com/unslothai/unsloth/pull/24143) Studio: stream fp32-norm image denoisers per shard on offloaded INT8 builds, with an opt-in on-card NVIDIA build
- [#24179](https://github.com/unslothai/unsloth/pull/24179) Installers: pin unsloth>=2026.12.10 and unsloth-zoo>=2026.12.8
- [#24138](https://github.com/unslothai/unsloth/pull/24138) Studio: show Codex subscription usage and remember Fast mode per chat
- [#22933](https://github.com/unslothai/unsloth/pull/22933) Unsloth Studio (AMD): install vLLM 0.34's ROCm 10.0 build on hosts without ROCm 7.2
- [#23760](https://github.com/unslothai/unsloth/pull/23760) [Bug] AMD: Unsloth Studio hands Strata the integrated GPU on Windows, so a GGUF cannot load on Strata
- [#24164](https://github.com/unslothai/unsloth/pull/24164) Keep Unsloth's low-bit optimizer step hooks under accelerate's GradScaler (fp16)
- [#24142](https://github.com/unslothai/unsloth/pull/24142) Studio: suggest common apps in the + menu and open their add page
- [#23486](https://github.com/unslothai/unsloth/pull/23486) [Bug] AMD: Unsloth Studio / Desktop can't pick ROCm again on Linux without rocminfo or amd-smi, though the bundle brings its own runtime
- [#24160](https://github.com/unslothai/unsloth/pull/24160) Studio: step down a KV cache write the GPU cannot cover instead of dropping to CPU
- [#24163](https://github.com/unslothai/unsloth/pull/24163) Tests: CPU gloo DDP teardown and Inkling 2 flex gradient bounds
- [#23513](https://github.com/unslothai/unsloth/pull/23513) Unsloth Studio installer (AMD/Linux): stop counting hipconfig as a ROCm version on ROCm 10, which ships HIP 7.15
- [#23964](https://github.com/unslothai/unsloth/pull/23964) Studio: stop the missing-path hint from claiming a sandbox under Full access
- [#24152](https://github.com/unslothai/unsloth/pull/24152) Muon: update each weight in one pass (fused decay and add), bit-identical
- [#24147](https://github.com/unslothai/unsloth/pull/24147) Studio tests: follow the crash reload event and cancel_id from the crashed llama-server restart
- [#23341](https://github.com/unslothai/unsloth/pull/23341) fix(studio): prevent sticky boundary erosion after cloud summary trim
- [#23917](https://github.com/unslothai/unsloth/pull/23917) Studio: keep the iGPU memory tip in Settings, with a way to show it again
- [#24151](https://github.com/unslothai/unsloth/pull/24151) Studio: keep the display scan incremental after a nameless call: {
- [#24153](https://github.com/unslothai/unsloth/pull/24153) Studio: show holiday theme textures in the theme menu
- [#24106](https://github.com/unslothai/unsloth/pull/24106) Muon: enable distributed_ns on XPU (xccl) process groups
- [#23278](https://github.com/unslothai/unsloth/pull/23278) Ollama: don't turn non-special plain-text added tokens into stop sequences
- [#24134](https://github.com/unslothai/unsloth/pull/24134) Studio tests: tool loop fixtures that fit the degenerate-output guard and the crash reload event
- [#23975](https://github.com/unslothai/unsloth/pull/23975) Studio: ignore saved llama.cpp Engram tables when loading GGUFs on Strata
- [#24139](https://github.com/unslothai/unsloth/pull/24139) Studio MLX: fetch cold base companions through the diffusion download pool
- [#23919](https://github.com/unslothai/unsloth/pull/23919) fix(studio): keep a picked .gguf resident when an API request names its folder
- [#24113](https://github.com/unslothai/unsloth/pull/24113) Studio: load LTX-2 / LTX-2.5 video LoRAs in the original Lightricks layout
- [#23924](https://github.com/unslothai/unsloth/pull/23924) Muon 8-bit momentum: use the Triton kernel and default to 8-bit on XPU
- [#24135](https://github.com/unslothai/unsloth/pull/24135) Studio: do not page-lock an oversized model when no GPU is used
- [#23715](https://github.com/unslothai/unsloth/pull/23715) Studio: price an iGPU's lookup table as on disk when the launch streams it
- [#24136](https://github.com/unslothai/unsloth/pull/24136) Studio tests: bind dropEarlierImages in the send path harness and name unbound run() locals
- [#24073](https://github.com/unslothai/unsloth/pull/24073) Studio RAG: skip explicitly hidden text runs in DOCX files
- [#24104](https://github.com/unslothai/unsloth/pull/24104) Studio: assistant settings, default assistant and per-assistant MCP servers
- [#22662](https://github.com/unslothai/unsloth/pull/22662) Studio: delete a downloaded Engram table from the Engram Table dropdown
- [#24140](https://github.com/unslothai/unsloth/pull/24140) Studio: Connectors page follows the UI font scale and the Unsloth branding
- [#24101](https://github.com/unslothai/unsloth/pull/24101) Studio: Connected apps follow-up (clearer errors, import from other apps, Telegram)
- [#24003](https://github.com/unslothai/unsloth/pull/24003) Studio: honor POSIX classes in linked-folder ignore rules
- [#23239](https://github.com/unslothai/unsloth/pull/23239) Studio: keep EPUB page numbers out of knowledge-base text
- [#24109](https://github.com/unslothai/unsloth/pull/24109) Studio video: download the hosted encoder and denoiser files side by side
- [#23493](https://github.com/unslothai/unsloth/pull/23493) Gradient checkpointing: never keep a decoder layer whose K/V later layers reuse (Gemma 3n backward crash)
- [#24087](https://github.com/unslothai/unsloth/pull/24087) Studio: Christmas and winter holiday theme
- [#24121](https://github.com/unslothai/unsloth/pull/24121) Studio: Auto runs Krea-2 as int8 W8A8 on gfx1151 once the resident build cache can serve it
- [#24002](https://github.com/unslothai/unsloth/pull/24002) Studio: train system_prompt and system_instruction columns as the system turn
- [#23617](https://github.com/unslothai/unsloth/pull/23617) fix(studio): do not let literal <think> in tool arguments swallow the next think block
- [#24130](https://github.com/unslothai/unsloth/pull/24130) Studio: keep GRPO metrics for finished runs and evaluate rewards on held-out prompts
- [#24111](https://github.com/unslothai/unsloth/pull/24111) Studio: skip cuFFT for audio.cpp bundles built without it
- [#23994](https://github.com/unslothai/unsloth/pull/23994) Studio: keep the user's Hermes memories, SOUL.md and skills in `unsloth start hermes`
- [#24119](https://github.com/unslothai/unsloth/pull/24119) Studio Desktop: keep Glass surfaces opaque when WebKitGTK is not compositing
- [#24127](https://github.com/unslothai/unsloth/pull/24127) Studio: do not page-lock an oversized model on Apple Silicon
- [#23972](https://github.com/unslothai/unsloth/pull/23972) Studio: log why the Cloudflare URL did not verify, and try IPv4 at the edge
- [#24125](https://github.com/unslothai/unsloth/pull/24125) CPU route: apply the vLLM import shims before TRL trainers are imported
- [#23622](https://github.com/unslothai/unsloth/pull/23622) fix(studio): check every target column in OXC local-callable validator
- [#23708](https://github.com/unslothai/unsloth/pull/23708) Studio audio training: honour warmup_ratio when no warmup_steps is given
- [#23645](https://github.com/unslothai/unsloth/pull/23645) Studio: Keep MathVista's choices in multiple-choice vision prompts
- [#23619](https://github.com/unslothai/unsloth/pull/23619) fix(studio): preserve new Hermes turns after consecutive earlier /undo commands
- [#23621](https://github.com/unslothai/unsloth/pull/23621) fix(studio): emit Data Recipe terminal events under self._lock to prevent cross-job leak
- [#23547](https://github.com/unslothai/unsloth/pull/23547) Studio: preserve multiple image order on LM Studio session import
- [#24037](https://github.com/unslothai/unsloth/pull/24037) Keep the selected model while Studio restarts a crashed llama-server
- [#24128](https://github.com/unslothai/unsloth/pull/24128) CPU GRPO / RLOO: resume a shuffled run at the saved epoch's prompt order
- [#24010](https://github.com/unslothai/unsloth/pull/24010) Studio diffusion: free the VAE decode's cache before re-pinning its lend (Windows shared memory growth)
- [#24107](https://github.com/unslothai/unsloth/pull/24107) Studio: format the context number without marking every blur an edit
- [#24129](https://github.com/unslothai/unsloth/pull/24129) GGUF packed experts: no 16-bit float32 warning on CPUs that compute experts in float32
- [#24061](https://github.com/unslothai/unsloth/pull/24061) Sync chat run settings across Studio tabs
- [#24126](https://github.com/unslothai/unsloth/pull/24126) Studio: cut a reply that degenerates into one repeated character and erase its slot
- [#24038](https://github.com/unslothai/unsloth/pull/24038) Reuse Studio’s loaded model by default in `unsloth chat`
- [#23618](https://github.com/unslothai/unsloth/pull/23618) fix(studio): recognize quoted keys after bare values in Gemma tool-call parser
- [#24122](https://github.com/unslothai/unsloth/pull/24122) Studio: the OOM respawn fallback never reduces an explicit context or --parallel
- [#24114](https://github.com/unslothai/unsloth/pull/24114) Score modules_to_save output heads from hidden states in preference and distillation trainers
- [#23761](https://github.com/unslothai/unsloth/pull/23761) [Bug] Unsloth Studio: training ignores the requested max_grad_norm on CUDA and has no way to set AdamW betas
- [#23589](https://github.com/unslothai/unsloth/pull/23589) Studio: Connectors page
- [#24124](https://github.com/unslothai/unsloth/pull/24124) NVFP4 on-the-fly merge: detach the INT8 base state before decoding dense weights
- [#23279](https://github.com/unslothai/unsloth/pull/23279) Ollama: drop the extra newline at the end of the Qwen3-2507, Gemma 3 270M, Codestral and Nemotron templates
- [#24062](https://github.com/unslothai/unsloth/pull/24062) Continue a vision chat after switching to a text-only model
- [#24004](https://github.com/unslothai/unsloth/pull/24004) Raw text: start tokenized chunks with BOS when the tokenizer adds one
- [#23545](https://github.com/unslothai/unsloth/pull/23545) [BUGFIX] Accept **kwargs in Cohere and Falcon-H1 fast_forward_inference
- [#23987](https://github.com/unslothai/unsloth/pull/23987) Studio: show local models how to update a file with Codex's apply_patch
- [#24118](https://github.com/unslothai/unsloth/pull/24118) Studio: turn off chunked sparse FA mask compaction on affected CUDA 12 llama.cpp prebuilts
- [#24019](https://github.com/unslothai/unsloth/pull/24019) Studio: keep repeated follow-ups from crowding out earlier instructions during compaction
- [#24117](https://github.com/unslothai/unsloth/pull/24117) Ulysses Lightning attention: split q / k / v into blocks once
- [#24116](https://github.com/unslothai/unsloth/pull/24116) Context parallel GRPO: keep the stored old logprobs across num_iterations
- [#24020](https://github.com/unslothai/unsloth/pull/24020) Studio MiniMax-H3 video: upload the whole-set-resident pipeline from shared read-only checkpoint views on ROCm
- [#24052](https://github.com/unslothai/unsloth/pull/24052) Use the full available RAM budget for GGUF recommendations
- [#24000](https://github.com/unslothai/unsloth/pull/24000) Studio: let Create image render on a loaded loose checkpoint
- [#24057](https://github.com/unslothai/unsloth/pull/24057) Show matching Unsloth GGUFs earlier in Model Hub search
- [#24054](https://github.com/unslothai/unsloth/pull/24054) Update the chat URL when Studio saves the first message
- [#24059](https://github.com/unslothai/unsloth/pull/24059) Add Copy and Download to code blocks inside lists and quotes
- [#24099](https://github.com/unslothai/unsloth/pull/24099) Studio: keep the validated Qwen-Image-2.1 cached decoder when the encoder advances the Hub ref
- [#24041](https://github.com/unslothai/unsloth/pull/24041) Respect the Think setting on the first message in Studio
- [#24108](https://github.com/unslothai/unsloth/pull/24108) Tests: resolve the CPU bf16 flag before the shared GGUF expert graph trace
- [#24071](https://github.com/unslothai/unsloth/pull/24071) Studio: keep the + menu settings button visible on WebKitGTK
- [#24048](https://github.com/unslothai/unsloth/pull/24048) Keep code copyable in Studio PDF exports
- [#24009](https://github.com/unslothai/unsloth/pull/24009) Studio: run shell commands on small context windows in `unsloth start claude` instead of auto mode refusing them
- [#23986](https://github.com/unslothai/unsloth/pull/23986) Studio: keep Codex goal threads working on /v1/responses
- [#23998](https://github.com/unslothai/unsloth/pull/23998) Studio: ask before OpenClaw runs shell commands in `unsloth start openclaw` unless --yolo is passed
- [#23698](https://github.com/unslothai/unsloth/pull/23698) Studio: let the KV step reach the weak-link expert cache share before the 0.75 fallback
- [#24001](https://github.com/unslothai/unsloth/pull/24001) Studio: raise Claude Code's first-request estimate to 23k so a 32k window offers --lean
- [#24100](https://github.com/unslothai/unsloth/pull/24100) Studio: load the project dialogs on first open, out of the startup bundle
- [#24105](https://github.com/unslothai/unsloth/pull/24105) Tests: utf-8 result file and shared rendezvous port in the FSDP2 CPU route LoRA test
- [#24088](https://github.com/unslothai/unsloth/pull/24088) Studio: seed MiniMax-H3 video loads from the pre-raced CUTLASS tables
- [#23995](https://github.com/unslothai/unsloth/pull/23995) Studio: give a loaded GGUF quant the same model id in `unsloth start` however it was named
- [#23903](https://github.com/unslothai/unsloth/pull/23903) Studio Monitor: show the engine's decode rate, and record a reply's final rate
- [#23898](https://github.com/unslothai/unsloth/pull/23898) Studio: send llama-server, vLLM and SGLang fields on Custom connections that point at them
- [#24080](https://github.com/unslothai/unsloth/pull/24080) GRPO packing: release tree wrappers before the next compile so later Qwen4 / Qwen3.5 loads keep SiLU in the causal conv
- [#23912](https://github.com/unslothai/unsloth/pull/23912) Studio: clarify Blender MCP setup wording for per-chat MCP and the preview add-on
- [#24040](https://github.com/unslothai/unsloth/pull/24040) Clean up failed GGUF downloads without removing other partial files
- [#24103](https://github.com/unslothai/unsloth/pull/24103) Tests: lift the trainer.py helpers create_optimizer reaches in the subclass optimizer gloo test
- [#24092](https://github.com/unslothai/unsloth/pull/24092) Studio: per-device fit-target growth, ROCm multi-GPU BLAS reserve and OOM respawn fallback
- [#24097](https://github.com/unslothai/unsloth/pull/24097) FSDP2 CPU offload: enable exact-size pinned host blocks before pinning shards
- [#24081](https://github.com/unslothai/unsloth/pull/24081) Full finetune reload: also restore float32 norms the load already upcast
- [#24093](https://github.com/unslothai/unsloth/pull/24093) Hide an mslk whose library does not load so import unsloth falls back to SDPA
- [#24102](https://github.com/unslothai/unsloth/pull/24102) Studio: clean top and bottom edges on the composer menu
- [#24072](https://github.com/unslothai/unsloth/pull/24072) Studio: edit a model's defaults from the Model hub
- [#24098](https://github.com/unslothai/unsloth/pull/24098) MoE LoRA: keep regex expert targets in the layers the regex selected
- [#24096](https://github.com/unslothai/unsloth/pull/24096) Shift label smoothing targets for causal VLMs on plain Trainer and Seq2SeqTrainer
- [#24082](https://github.com/unslothai/unsloth/pull/24082) Tests: read checked-in sources as utf-8 in the pretokenized dataset test
- [#24084](https://github.com/unslothai/unsloth/pull/24084) Tests: the Create image download dialog check names the encoder argument from #23554
- [#24090](https://github.com/unslothai/unsloth/pull/24090) Studio i18n: translate the search row actions, search kinds and sleep date line into zh-TW
- [#24095](https://github.com/unslothai/unsloth/pull/24095) Studio: do not page-lock a model larger than the available RAM
- [#24089](https://github.com/unslothai/unsloth/pull/24089) Native FSDP2 on the CPU route: gather in the float32 compute dtype, not bfloat16
- [#23948](https://github.com/unslothai/unsloth/pull/23948) Prevent chat sends from hanging on camera photos
- [#24094](https://github.com/unslothai/unsloth/pull/24094) Studio GRPO rewards: grade whole fractions by value, full format credit only for one ordered tag set
- [#24079](https://github.com/unslothai/unsloth/pull/24079) Studio: keep the incremental stream scan after a backticked tool tag mention
- [#24077](https://github.com/unslothai/unsloth/pull/24077) Studio video: reuse unchanged files across Hub revisions on caches without symlinks
- [#23916](https://github.com/unslothai/unsloth/pull/23916) Studio: retry a failed launch-started Cloudflare tunnel from Settings
- [#24086](https://github.com/unslothai/unsloth/pull/24086) Studio: tighter composer menu gap, no glass shadows, faded pinned headings
- [#24049](https://github.com/unslothai/unsloth/pull/24049) Studio: GRPO training with built-in rewards
- [#24076](https://github.com/unslothai/unsloth/pull/24076) Studio: ROCm input batching and Gemma-4 MoE scale reduce on by default for one RDNA3.0 / RDNA4 GPU
- [#24069](https://github.com/unslothai/unsloth/pull/24069) Studio LTX-2.5: start every Gemma 4 prompt with <bos> like the reference encoder
- [#24066](https://github.com/unslothai/unsloth/pull/24066) Do not leave accelerate's autocast forward on the model after training

#### 🐛 New Issues
- [#24149](https://github.com/unslothai/unsloth/issues/24149) [Bug] voice cloning issue `feature request` `bug` 💬2
- [#24085](https://github.com/unslothai/unsloth/issues/24085) [Bug] Vision collator crashes on NumPy / torch images, and loses a with_format("torch") image in prompt / completion rows 💬2
- [#24083](https://github.com/unslothai/unsloth/issues/24083) [Bug] Enabling image generation prevents the use of web search or other tools `feature request` `bug` 💬2
- [#24238](https://github.com/unslothai/unsloth/issues/24238) [Feature] Add Xcode MCP to connected apps `feature request` 💬1
- [#24141](https://github.com/unslothai/unsloth/issues/24141) Synthetic data kit double-brackets already bracketed IPv6 hosts 💬1
- [#24172](https://github.com/unslothai/unsloth/issues/24172) [Bug] Windows + AMD: Qwen4-35B-A3B runs at 13–34 tok/s because Unsloth Desktop never locks the experts in RAM (~79 tok/s when locked) `feature request` `bug` 💬1
- [#24132](https://github.com/unslothai/unsloth/issues/24132) [Bug] Studio Character Chat: activating an “After character” lorebook entry breaks prefix reuse in a 130k-token GGUF chat 💬1
- [#24074](https://github.com/unslothai/unsloth/issues/24074) [Feature] Unsloth Parachute: ChatGPT Skydive Alternative `feature request` 💬1
- [#24295](https://github.com/unslothai/unsloth/issues/24295) [Bug] Remote Unsloth connection: auto-compaction never triggers (threshold sized from local GGUF context_length 1,048,576 instead of the served 200,192 window), overflow retry overshoots the window, manual compaction ignored
- [#24286](https://github.com/unslothai/unsloth/issues/24286) [Bug] Extend #18848 to JSON-string tool arguments in Llama 3.x and Qwen 2.5 templates
- [#24263](https://github.com/unslothai/unsloth/issues/24263) [Feature] Studio Monitor: Live REAP Pruning Preview & MoE Expert Usage `feature request`
- [#24260](https://github.com/unslothai/unsloth/issues/24260) [Bug] Add a setting to disable fall-backs for llama.cpp loading issues `feature request` `bug`
- [#24253](https://github.com/unslothai/unsloth/issues/24253) [Bug] keyless API should allow POST /v1/audio/speech `feature request` `bug`
- [#24247](https://github.com/unslothai/unsloth/issues/24247) [Bug] Window height grows by ~43px (titlebar+frame height @ 150% DPI) on every save/restore cycle on Windows `feature request` `bug`
- [#24246](https://github.com/unslothai/unsloth/issues/24246) [Feature] add transfer speed info to "Processing prompt" `feature request`
- [#24233](https://github.com/unslothai/unsloth/issues/24233) [Bug] Images and videos cannot be attached since newest unsloth desktop update (Explorer Windows cannot be opened) `feature request` `bug`
- [#24232](https://github.com/unslothai/unsloth/issues/24232) [Feature] Ctrl+Z does not undo text deletion (Ctrl+A then Backspace) in chat input `feature request` `bug`
- [#24230](https://github.com/unslothai/unsloth/issues/24230) [Bug] Invoking a skill with "@name" + TAB inserts the mention twice `feature request` `bug`
- [#24213](https://github.com/unslothai/unsloth/issues/24213) [Bug] Inkling 2: decode attention falls back to CPU on Metal since llama.cpp b12966 (2x–5x slower generation)
- [#24211](https://github.com/unslothai/unsloth/issues/24211) Rampant (2.6GB in 24h period) non-concensual network activity (downloads from github) `feature request` `bug`
- [#24207](https://github.com/unslothai/unsloth/issues/24207) [Bug] Проблема с переключением моделей семейства audio-cpp/audio.cpp-gguf/MossFormer2-GGUF `feature request` `bug`
- [#24171](https://github.com/unslothai/unsloth/issues/24171) [Studio] Inkling 180k VRAM warning and CPU vision with bundled llama.cpp on Arc B70 `feature request` `bug`
- [#24115](https://github.com/unslothai/unsloth/issues/24115) [Bug] Studio: computer use permanently fails with portal AccessDenied "Unable to open /proc/<pid>/root" after the first python/terminal tool call (PR_SET_DUMPABLE=0 hardening) `feature request` `bug`
- [#24131](https://github.com/unslothai/unsloth/issues/24131) Does Unsloth support fine-tuning Jais-3-0.9B (K2 Horizon architecture)? `feature request`

#### 🔒 Closed Issues
- [#23595](https://github.com/unslothai/unsloth/issues/23595) [Bug] Character Voice configuration with a Custom Endpoint is confusing and not very useful
- [#24023](https://github.com/unslothai/unsloth/issues/24023) [Bug] Desktop (macOS/MLX): fully cached Qwen4-35B-A3B-MLX-4bit fails to load with "Remote code is present (auto_map) but could not be downloaded and scanned"
- [#23886](https://github.com/unslothai/unsloth/issues/23886) [Bug] Monitor Page tokens/second doesn't match the logs
- [#23811](https://github.com/unslothai/unsloth/issues/23811) [Feature] Expose HTTP port setting in Unsloth Desktop UI
- [#23920](https://github.com/unslothai/unsloth/issues/23920) [Bug] Linux Desktop: overlapping panels/popovers/dropdowns render semi-transparent on KDE Wayland + NVIDIA
- [#23830](https://github.com/unslothai/unsloth/issues/23830) [Bug] Unsloth Desktop sends text_conditioning_mode to Qwen3-TTS CustomVoice GGUF, blocking speech generation
- [#23827](https://github.com/unslothai/unsloth/issues/23827) [Feature] Add Settings toggle for Celsius and Fahrenheit
- [#24149](https://github.com/unslothai/unsloth/issues/24149) [Bug] voice cloning issue
- [#23749](https://github.com/unslothai/unsloth/issues/23749) [Bug] Strix Halo - Unable to load a modell into the npu beside a loaded chat-modell on the gpu
- [#24085](https://github.com/unslothai/unsloth/issues/24085) [Bug] Vision collator crashes on NumPy / torch images, and loses a with_format("torch") image in prompt / completion rows
- [#23656](https://github.com/unslothai/unsloth/issues/23656) [Bug] Unsloth Desktop v0.1.934-beta on Linux: built-in browser hangs as WebKitNetworkProcess crashes in libsoup
- [#24083](https://github.com/unslothai/unsloth/issues/24083) [Bug] Enabling image generation prevents the use of web search or other tools
- [#24141](https://github.com/unslothai/unsloth/issues/24141) Synthetic data kit double-brackets already bracketed IPv6 hosts
- [#21290](https://github.com/unslothai/unsloth/issues/21290) [Feature]: Add an adblocker such as Ublock Origin to the Unsloth Browser
- [#23492](https://github.com/unslothai/unsloth/issues/23492) [Bug] Gemma 3n: keeping a `store_full_length_kv` layer out of gradient checkpointing crashes the backward
- [#24132](https://github.com/unslothai/unsloth/issues/24132) [Bug] Studio Character Chat: activating an “After character” lorebook entry breaks prefix reuse in a 130k-token GGUF chat

### AIBrix (`vllm-project/aibrix`)

**Stars:** 5,262 · **Open issues:** 456 · **Last push:** <1h ago

On December 18, 2026, there were no releases for AIBrix; however, three significant pull requests were merged. Notably, PR #3903 introduced gateway-observed streaming telemetry, improved concurrency buckets, and an async JSONL sink, enhancing the system's performance monitoring capabilities. Additionally, PR #3303 addressed a bug that caused metric files of running engines to be lost during runtime restarts, while PR #3902 fixed the tokenization of KV-sync requests. Among the newly reported issues, #3911 highlights minor inconsistencies in error responses during v0.9.0 regression testing, underscoring ongoing challenges in ensuring system reliability.

#### ✅ Merged PRs
- [#3303](https://github.com/vllm-project/aibrix/pull/3303) [Bug] Keep the metric files of running engines when the runtime restarts
- [#3902](https://github.com/vllm-project/aibrix/pull/3902) [Bug] Tokenize KV-sync requests exactly as the engine prefills them
- [#3903](https://github.com/vllm-project/aibrix/pull/3903) [Feat] Add gateway-observed streaming telemetry, concurrency buckets, and async JSONL sink

#### 🐛 New Issues
- [#3917](https://github.com/vllm-project/aibrix/issues/3917) [Bug] TestScanSSEChunkOutput_ZeroAllocs is flaky in the race-detector unit test job `area/gateway` `kind/misc` `area/runtime` `area/cicd` 💬4
- [#3911](https://github.com/vllm-project/aibrix/issues/3911) [Bug] Minor Gateway error response inconsistencies found during v0.9.0 regression testing `kind/bug` `area/gateway` `bug` `triage` 💬4
- [#3912](https://github.com/vllm-project/aibrix/issues/3912) [Tracking] Validate AIBrix v0.9.0 core inference, multimodal serving and EPD on Kubernetes `kind/bug` `help wanted` `area/testing` 💬3
- [#3915](https://github.com/vllm-project/aibrix/issues/3915) [Bug] Fix vLLM HTTP request metric mapping `kind/bug` `area/gateway` `triage/accepted` `area/website` 💬3
- [#3908](https://github.com/vllm-project/aibrix/issues/3908) [Perf] Reduce Phase 0 performance collector streaming CPU overhead below 2% at 1K QPS `area/gateway` `triage/accepted` `kind/feature` 💬3
- [#3904](https://github.com/vllm-project/aibrix/issues/3904) [Bug] multipart_upload silently writes an empty object when the part count exceeds the input size in bytes `kind/bug` `area/runtime` 💬2
- [#3913](https://github.com/vllm-project/aibrix/issues/3913) [Bug] HTTP artifact download retries fail forever on a 416 once the .part file is complete `kind/bug` `area/runtime` 💬2
- [#3919](https://github.com/vllm-project/aibrix/issues/3919) [Bug] Scaling out a paused StormService mid-rollout creates more RoleSets than spec.replicas `kind/bug` `area/orchestration` 💬1
- [#3918](https://github.com/vllm-project/aibrix/issues/3918) [Bug] Changing a loaded ModelAdapter's artifactURL is ignored, so pods keep serving the old weights `kind/bug` `area/gateway` `area/orchestration` 💬1
- [#3905](https://github.com/vllm-project/aibrix/issues/3905) [Bug] PodAutoscaler NextTransition skips schedule changes during DST gaps and repeated hours `kind/bug` `area/orchestration` 💬1

#### 🔒 Closed Issues
- [#3686](https://github.com/vllm-project/aibrix/issues/3686) [Bug] StormService RoleSets created after the first batch reuse roleset-index values of live RoleSets, because createRoleSet numbers each batch from 0
- [#3301](https://github.com/vllm-project/aibrix/issues/3301) [Bug]: Restarting the ModelClaim runtime agent wipes the metrics of the engines it re-adopts
- [#3736](https://github.com/vllm-project/aibrix/issues/3736) [Bug] RayClusterFleet writes its revision annotation through the status subresource, so it is never saved
- [#3831](https://github.com/vllm-project/aibrix/issues/3831) [Bug] Helm chart's controller-manager ServiceMonitor also selects other operators' metrics Services

### Semantic Router (`vllm-project/semantic-router`)

**Stars:** 6,751 · **Open issues:** 795 · **Last push:** 10h ago

On December 18, 2026, there were no new releases for Semantic Router, but several bugs were reported and documented. Notably, issues #9259 and #9252 highlight concerns with the hosted tool executor and CLI timeout acceptance, respectively. Other significant bugs include #9251, which deals with the dropping of provider-reported charges during a two-pass structured output, and #9237, which reports failures in importing Dashboard Routing Memory on case-insensitive filesystems. Additionally, documentation improvements were made with updates to model selection guides and the inclusion of examples for using the reranker with the worker API. Overall, it was a routine maintenance day with a focus on bug reporting and documentation clarity.

#### 🐛 New Issues
- [#9259](https://github.com/vllm-project/semantic-router/issues/9259) [Bug] A hosted tool executor replaces the previous model of a stateless Responses thread `accepted` `wg/mom-routing` 💬4
- [#9252](https://github.com/vllm-project/semantic-router/issues/9252) [Bug] CLI rejects a provider timeout accepted by the Go router `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬3
- [#9251](https://github.com/vllm-project/semantic-router/issues/9251) [Bug] Two-pass structured output drops provider-reported charges `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#9255](https://github.com/vllm-project/semantic-router/issues/9255) [Bug] Dashboard Sessions hides the run-scan refresh time in filtered and dedicated views `bug` `accepted` `in-progress` `wg/mom-routing` 💬3
- [#9253](https://github.com/vllm-project/semantic-router/issues/9253) [Bug] Dashboard Playground queued prompts cannot be reordered with the keyboard `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬3
- [#9258](https://github.com/vllm-project/semantic-router/issues/9258) [Bug] E2E protocol-codec-anthropic-backend-tool-lifecycle fails: it still expects unsigned thinking `accepted` `in-progress` `wg/data-plane-networking` 💬3
- [#9249](https://github.com/vllm-project/semantic-router/issues/9249) [Bug] Dashboard Builder writes DSL numbers in unsupported scientific notation `bug` `accepted` `wg/developer-experience-ecosystem` 💬3
- [#9237](https://github.com/vllm-project/semantic-router/issues/9237) [Bug] Dashboard Routing Memory imports fail on case-insensitive filesystems `bug` `accepted` `in-progress` `wg/developer-experience-ecosystem` 💬3
- [#9215](https://github.com/vllm-project/semantic-router/issues/9215) [Feature] Surface routing signal failures in x-vsr-warnings response header `enhancement` `needs-acceptance` `needs-info` `wg/mom-routing` 💬2
- [#9268](https://github.com/vllm-project/semantic-router/issues/9268) [Docs] Qualify the NVFP4 memory comparison `accepted` `in-progress` `wg/router-models-inference-runtime` 💬1
- [#9266](https://github.com/vllm-project/semantic-router/issues/9266) [Docs] Add Vela 3.1 options to the model selection guide `accepted` `in-progress` `wg/router-models-inference-runtime` 💬1
- [#9267](https://github.com/vllm-project/semantic-router/issues/9267) [Docs] Show how to load the reranker used by the worker API example `accepted` `in-progress` `wg/router-models-inference-runtime` 💬1
- [#9265](https://github.com/vllm-project/semantic-router/issues/9265) [Docs] Correct Decision 3.0 CPU support in model guides `accepted` `in-progress` `wg/router-models-inference-runtime` 💬1
- [#9264](https://github.com/vllm-project/semantic-router/issues/9264) [Docs] Document the published d3.1-nano INT4 package `accepted` `in-progress` `wg/router-models-inference-runtime` 💬1
- [#9263](https://github.com/vllm-project/semantic-router/issues/9263) [Docs] Complete the catalog-backed text-to-image recipe example `accepted` `in-progress` `wg/mom-routing` 💬1
- [#9200](https://github.com/vllm-project/semantic-router/issues/9200) [Feature] Record Box and Track accuracy for quantized d3-turbo packages `enhancement` `accepted` `wg/router-models-inference-runtime` 💬1
- [#9202](https://github.com/vllm-project/semantic-router/issues/9202) [Bug] Model runtime contracts fail on mypy 2.5.0 in files no pull request touches `accepted` `wg/router-models-inference-runtime` 💬1
- [#9277](https://github.com/vllm-project/semantic-router/issues/9277) [Feature] Support weighted entrypoint traffic splitting with session stickiness and recipe-level RSI canary `needs-acceptance` `wg/mom-routing`
- [#9276](https://github.com/vllm-project/semantic-router/issues/9276) [Perf] Avoid quadratic copying when loading previous_response_id chains `needs-acceptance` `wg/data-plane-networking`
- [#9218](https://github.com/vllm-project/semantic-router/issues/9218) [Feature] Record an INT4 d3.1-nano package `enhancement` `accepted` `wg/router-models-inference-runtime`
- [#9240](https://github.com/vllm-project/semantic-router/issues/9240) [Bug] The request that goes on with an instruction after a Codex or Claude Code compaction is decided afresh `bug` `accepted` `wg/data-plane-networking`

#### 🔒 Closed Issues
- [#5891](https://github.com/vllm-project/semantic-router/issues/5891) [Bug] d3_runtime.py StateOnce: the cached convolution tail is a view that keeps each Gated DeltaNet layer's whole qkv projection on the GPU (state costs 16x the memory it needs)
- [#7304](https://github.com/vllm-project/semantic-router/issues/7304) [Docs] Jev Duo desktop client
- [#9249](https://github.com/vllm-project/semantic-router/issues/9249) [Bug] Dashboard Builder writes DSL numbers in unsupported scientific notation
- [#9202](https://github.com/vllm-project/semantic-router/issues/9202) [Bug] Model runtime contracts fail on mypy 2.5.0 in files no pull request touches
- [#9218](https://github.com/vllm-project/semantic-router/issues/9218) [Feature] Record an INT4 d3.1-nano package
- [#9240](https://github.com/vllm-project/semantic-router/issues/9240) [Bug] The request that goes on with an instruction after a Codex or Claude Code compaction is decided afresh

---
*This digest is auto-generated by [agents-radar](https://github.com/yaojiejia/agents-radar).*